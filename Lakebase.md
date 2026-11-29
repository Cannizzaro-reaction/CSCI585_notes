# Lakebase: Serverless Postgres over Open Lake Storage

> Week 9: [Lakebase: Serverless Postgres over Open Lake Storage](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)



## Architecture

<img src="week9_assets/architecture.png" alt="architecture" width="550">

* **Lakebase Manager**: Control plane that manages the fleet of PostgreSQL computes and keeps a warm pool of ready VMs, enabling sub-second compute startup.

* **Compute (PostgreSQL)**: One primary plus optional read replicas per instance, running PostgreSQL with a custom SMGR.
  - Reads hit the local SSD cache and fall back to the Pageserver on a miss. Writes only update the cache, because **durability relies solely on WAL**, which the built-in WAL proposer streams to a Safekeeper quorum.
  - Startup uses a Pageserver basebackup instead of checkpoint replay, so there is no crash recovery.
  - Replicas share the primary’s storage and stream WAL; static replicas are pinned at an LSN for time travel.
  
* **Non-PostgreSQL Compute (Lakehouse)**: External engines access the open-format shared storage directly, bypassing PostgreSQL. Spark writes PG-compliant pages for Postgres to consume, and Lakehouse//RT reads committed-snapshot pages for zero-copy, interference-free analytics.

* **Multi-tenant Storage**: One tenant per project, holding multiple timelines. The project starts from a root timeline, and each branch or PITR (point-in-time restore) creates a new one. A tenant’s timelines are co-located on the same Pageservers for efficient copy-on-write ancestor reads, but may use different Safekeepers. Each primary gets 3 Safekeepers and initially 1 Pageserver, sharding across more as it grows.

  > **PITR window**: the period of history the Pageserver retains, so the database can be restored or branched to any point within it; history outside the window is removed by GC.

* **Safekeeper**: Stores WAL durably using Raft-like replication, with the primary as proposer and SKs as acceptors. A record commits once a quorum flushes it to disk, and a monotonic term number ensures only one leader, preventing split-brain. SKs stream WAL to replicas and Pageservers and upload committed segments to object storage.

  > **Raft-like protocol**: The protocol runs between the compute and the SKs. The compute's WAL proposer is the leader, and the SKs are acceptors.

* **Pageserver**: Ingests WAL from Safekeepers and organizes delta WAL records plus materialized page images in an LSM-like structure. It serves GetPage@LSN, which finds the latest image before the LSN and replays deltas up to it (WAL redo is offloaded here from compute), and GetBaseBackup. It snapshots to object storage for fast recovery and keeps a hot standby per timeline for quick failover.

* **Storage Controller**: Manages all SKs and PSs. It places new timelines on the most idle nodes with AZ (availability zone) affinity and rebalances in the background, monitors health with liveness pings (re-replicating on SK failure, promoting the hot standby on PS failure), and shards large timelines across PSs with zero downtime.

* **Cloud Object Storage**: The durable **source of truth** for all data, including WAL, kept in open PostgreSQL page format. It is cheap and offers 11 nines of durability, cross-AZ replication, tiering and versioning. Because it is too slow for OLTP on its own, it sits behind the Pageserver and compute caches, and it enables Lakehouse integration through forward ETL, reverse ETL and direct reads.



## WAL and LSNs

<img src="week9_assets/LSN.png" alt="architecture" width="450">

- **Compute**: ① **Current** (where WAL is appended) → ② **Commit** (durable on an SK quorum; crash recovery restores up to here). A replica reads up to its ③ **replay LSN**; a static replica is pinned at ④.
- **Safekeeper**: ⑤ **Flush** (SK flushes received WAL to disk) → ⑥ **Commit** (from the primary; only WAL below it goes to PSs) → ⑦ **Backup** (uploaded to object storage; local segments below it are deleted).
- **Pageserver**: ⑧ **Last record** (ingested in memory) → ⑨ **Flush** (on local disk; crash recovery starts here) → ⑩ **Remote consistent** (uploaded to object storage; used if the local disk is lost).
- **Branch**: ⑪ **Branch LSN**. The child shares history with its parent up to this point, then diverges.

 

## Branching

- **O(1), zero-copy**: Creating a branch writes a single metadata file. The child only records the **parent timeline ID** and the **branch LSN**, and shares the parent's physical storage up to that point.
- **Reads**: A `GetPage` request on the child recurses into the parent for any history not available on the child.
- Branch LSN: It must be within the parent's  PITR window, so that every page can still be reconstructed at that LSN.
- **Uncommitted transactions**: Transactions not committed at the branch LSN are treated like in-flight transactions in crash recovery. They are aborted and invisible on the child.
- **Detach**: An instant metadata operation. The PS asynchronously copies the ancestors' data, so the branch no longer depends on its parent.
- **No merge**: Reconciling divergent physical data is not well-defined and needs the application to resolve conflicts.



## Pageserver Storage Organization

<img src="week9_assets/pageserver_storage.png" alt="architecture" width="450">

- **Format**: All data is stored in **standard PostgreSQL page format** on object storage, readable by other engines without Lakebase compute. The PS organizes it in an **LSM-tree-inspired structure along two dimensions: key (page) × LSN**.
- **Delta layer**: Incoming WAL goes to an in-memory buffer, which is flushed to local disk and uploaded as a delta layer, a file of **raw WAL records** covering a range of keys and LSNs. There is **no redo on ingestion**, so the format is write-optimized.
- **Image layer**: Background **compaction replays delta WAL onto existing images** to produce **full page images for a key range at one LSN**. It is triggered when the number of delta layers above the latest image exceeds a threshold. This trades **write amplification** against **read latency**.
- **GetPage@LSN (Fig. 5)**: ① Find the **latest image of key k at LSN < l**. ② Collect all **WAL records touching k** from that image up to l. ③ Replay them and return the page.
- **Storage & caching**: **Object storage is the source of truth**, local SSD acts as a cache with LRU eviction, and an **index file** lists all layer files.
- **Branching & GC**: On a miss, the PS **recursively searches the parent timeline’s layers**, so **deep branches hurt reads**. GC removes layers that are outside the PITR window and unneeded for future replays, so data a child still needs at its branch LSN is kept.
- Amplification (§4.3.1)
  - **Write amplification is O(1)**, plus O(1/I) for image creation and O(1/R) for GC compaction. Unlike a standard LSM, it uses a **constant number of levels**, tuned for predictability.
  - **A read costs O(I) layer visits**. Range scans are not supported.
  - The compute cache hit rate is **>98.5%**.



## Reads

<img src="week9_assets/read_path.png" alt="read_path" width="550">

- The compute first checks its LFC (local file cache) on local SSD; a hit returns the page immediately.
- On a miss, it sends a GetPage@LSN request to the Pageserver.
  - Requesting at the current LSN is slow, because the Pageserver must wait until it has ingested WAL up to that LSN.
  - Each request carries two LSNs: the request LSN (which version to fetch) and the not-modified-since LSN (the page is unchanged since then), so the Pageserver only needs to ingest up to the latter.
  - The LwLSN cache maps each page to its last-written LSN, used as the not-modified-since LSN; on a miss, the global last-written LSN is used.
- The Pageserver uses layer files on its local disk, and downloads them from object storage only if they are missing.
- The compute writes the returned page into the LFC and updates the LwLSN cache.



## Writes

<img src="week9_assets/write_path.png" alt="write_path" width="350">

- Leader election: at startup, the WAL proposer proposes a new term and starts appending WAL only after a quorum of SKs acknowledges it.
- The proposer sends WAL to all 3 SKs; each SK appends it to a local segment file, flushes to disk, and returns its flush LSN.
- Commit: commit LSN = **quorum flush LSN**, i.e. a transaction commits once 2 of 3 SKs have flushed its WAL to disk. It does not wait for object storage or Pageservers.
- A lagging SK is detected by the proposer and backfilled from the most advanced replica.
- SKs gossip their commit LSNs and deterministically elect one **upload leader** per timeline, which uploads committed WAL segments to object storage.
- Backpressure: the PS reports its ingested, flushed and uploaded LSNs via SKs; if any lags the commit LSN beyond a threshold, the proposer throttles writes. The threshold trades write throughput against read latency and recovery time.
- SKs route each WAL record only to the Pageserver shards whose pages it touches; metadata updates go to Shard-0.
- A Pageserver prefers ingesting from the same-AZ SK with the highest commit LSN.
- AZ+1 outages: data stays durable because the PS also holds the most recent data, and only a few unuploaded 16 MB segments need recovery.



## Compute Autoscaling

- Each compute is its own NeonVM (QEMU/KVM) virtual machine, which supports in-place vertical scaling of CPU, memory and disk without restarts. VMs are used instead of containers for stronger isolation and faster provisioning.
- An autoscaler-agent fetches metrics every 5 s, estimates **CPU, cache and memory** targets independently, and sets the VM size to their maximum, in units of 1 GiB RAM plus a proportional share of CPU.
- CPU target: uses the **1-minute load average** when it differs substantially from the **5-minute** one (for reactivity), and the 5-minute average otherwise (to reduce volatility).
- Cache target: estimates the working set with a modified **HyperLogLog** that counts the **unique pages accessed over the past 1 to 60 minutes**.
- Memory target: keeps allocated memory plus the cache's page cache below 90% of VM memory, and allocated memory alone below 75%. A fast path also scales memory up immediately under memory pressure (polled every 100 ms).
- Scale to zero: a compute is shut down after 5 minutes without queries by default, and only state in storage is kept.
- Wake-up: the proxy holds the connection while a VM from a **warm pool** downloads the basebackup and starts Postgres, giving a median cold start under 500 ms. The pool size is predicted by an ML model.



## Integration with Lakehouse

- Because data is stored in open Postgres page format on object storage, external engines can read and write Lakebase storage directly, bypassing Postgres compute.

- Unified governance: Databricks identities map to Postgres roles via OAuth, grants issued in Unity Catalog are applied to Postgres synchronously, and catalog metadata is read live from Postgres system tables, so there is no ACL drift.

- **Synced Tables** (Lakehouse to Lakebase): a standard path streams the Delta change feed into Postgres; for large snapshot loads, **Direct-to-Storage** lets Spark build Postgres page files and write them to object storage, with only metadata going through the compute.

- Direct-to-Storage is atomic per table: pages are uploaded first, then a metadata-only relation swap commits in one transaction. New rows use frozen visibility metadata, and concurrent DML on the table is rejected.

- **wal2delta** (Lakebase to Lakehouse): a logical decoding extension appends Postgres changes to a Delta table in SCD Type 2 format, preserving row history.

- **Direct Access**: Spark and Lakehouse//RT read Postgres pages at a target LSN from shared storage, with SIMD parsing, a simplified MVCC checker and cached Arrow batches; a modified-blocks bitmap refreshes only changed pages. This avoids contention with OLTP and needs no separate columnar copy.

  > Choose a target LSN → read pages at that LSN from storage → parse with SIMD → filter visible rows with the MVCC checker → convert to Arrow columnar batches and cache them → run the query with vectorized execution
  >
  > When data changes: use the modified-blocks bitmap to find changed pages → refresh only those pages in the cache

