# A case for redundant arrays of inexpensive disks (RAID)

> Week 14: [A case for redundant arrays of inexpensive disks (RAID) | ACM SIGMOD Record](https://dl.acm.org/doi/10.1145/971701.50214)



## Background

### XOR & Parity

XOR truth table (A & B same -> 0, different -> 1)

| A    | B    | A ⊕ B |
| ---- | ---- | ----- |
| 0    | 0    | 0     |
| 0    | 1    | 1     |
| 1    | 0    | 1     |
| 1    | 1    | 0     |

> Memory trick: XOR is **bitwise addition without carry**. For example, 1 + 1 = `10` in binary; drop the carry and keep the LSB, so the result is 0.

**Properties**

- Commutative: a ⊕ b = b ⊕ a
- Associative: (a ⊕ b) ⊕ c = a ⊕ (b ⊕ c)
- Self-inverse: x ⊕ x = 0
- Identity: x ⊕ 0 = x

**Key property:** given A and Q = A ⊕ B, you can recover B = A ⊕ Q

> Proof: A ⊕ Q = A ⊕ (A ⊕ B) = (A ⊕ A) ⊕ B = 0 ⊕ B = B

**Application to RAID parity**

- Parity: P = D1 ⊕ D2 ⊕ D3 ⊕ D4
- If D3 fails: **D3 = D1 ⊕ D2 ⊕ D4 ⊕ P**. Example: 0 ⊕ 1 ⊕ 1 ⊕ 0 = **0**. These are Disk 1, Disk 2, Disk 4 and Parity, giving the missing bit on Disk 3.
- One parity disk tolerates only one failure per group. With two disks lost, you only get D3 ⊕ D4 and cannot separate them.



### Disk I/O Granularity

**Disk vs. DRAM**

|                      | DRAM                                  | Disk (HDD / SSD)      |
| -------------------- | ------------------------------------- | --------------------- |
| Addressing           | **Byte-addressable**                  | **Block-addressable** |
| Min. read/write unit | 1 byte                                | 1 sector (512 B)      |
| Volatility           | **Volatile** (data lost on power-off) | **Non-volatile**      |

- To change 1 byte on disk: read the whole sector into DRAM, modify it, write it back. This is a **read-modify-write**.

**Sector**

- The **unit of transfer** of a disk: **512 bytes**, unchanged for decades.

**Block**

- A **logical** unit defined by the OS, file system or DBMS (a DBMS calls it a "page").
- Always a **multiple of a sector**: 4 KB block = **8 consecutive sectors**.

**Why it matters for RAID**

- RAID 3 interleaves data at the **bit** level, so even a small read touches every disk in the group.
- RAID 4/5 interleave at the **sector/block** level, so a small read touches only one disk.
- Paper assumption (Section 6): the minimum user request is **one sector**.



### Amdhal's Law

$$S = \frac{1}{(1 - f) + \dfrac{f}{k}}$$

* S: Observed (effective) speedup of the whole system
* f: Fraction of work that gets sped up (1-f: Fraction that is not sped up)
* k: Speedup of that fraction

* Upper bound: As k → ∞, S → 1 / (1 − f). The part you don't improve caps the overall speedup.

> Example: Cache-Augmented MySQL
>
> 10% of time in I/O, 90% in cache retrieval. Only the cache is sped up (f = 0.9).
>
> | Cache speedup (k) | I/O  | Cache | Total time | Observed speedup           |
> | ----------------- | ---- | ----- | ---------- | -------------------------- |
> | 1X                | 10%  | 90%   | 100%       | —                          |
> | 2X                | 10%  | 45%   | 55%        | 100/55 ≈ **1.8X** (not 2X) |
> | 4X                | 10%  | 22.5% | 32.5%      | 100/32.5 ≈ **3X** (not 4X) |
> | 10X               | 10%  | 9%    | 19%        | 100/19 ≈ **5X** (not 10X)  |
> | ∞                 | 10%  | 0%    | 10%        | **10X max**                |



### Motivation for RAID

* CPU and memory speed grow exponentially, but disk performance barely improves.
* I/O will become the bottleneck, so I/O performance must improve too. -> Why RAID: Improve I/O performance so it keeps pace with the CPU.

**Two options:**

|               | **SLED** (Single Large Expensive Disk)      | **RAID** (Redundant Array of Inexpensive Disks) |
| ------------- | ------------------------------------------- | ----------------------------------------------- |
| Idea          | One big, fast, expensive disk               | Many cheap PC disks used in parallel            |
| Scaling style | **Vertical scaling**                        | **Horizontal scaling**                          |
| Outcome       | Lost in the market and no longer sold today | Won                                             |

**Problem: Reliability**

$$MTTF_{array} = \frac{MTTF_{single\ disk}}{\text{Number of disks}}$$

- More disks means more failures. Without fault tolerance, a large array is useless.
- Solution: add **redundancy**, i.e., extra check disks holding redundant information (parity or mirrors) so lost data can be rebuilt. This is the "R" in RAID.



### Target Workload

> Different grading criteria for RAID 1~5.

|                           | Scientific / Supercomputer           | OLTP (Transaction Processing)                 |
| ------------------------- | ------------------------------------ | --------------------------------------------- |
| Request size              | Large (MB–GB)                        | Small (4 KB blocks: index pages, etc.)        |
| Service time dominated by | Transfer time                        | Seek + rotational delay (number of disk arms) |
| Needs                     | **High data rate (bandwidth)**       | **High I/O rate (requests/sec)**              |
| Example                   | MapReduce                            | Oracle, MySQL                                 |
| How disks work            | All disks in a group act as one unit | Each disk serves requests independently       |



## RAID

### General metrics

| Metric           | Definition                                 |
| ---------------- | ------------------------------------------ |
| Service time     | S(B) = seek + rotational latency + B / tfr |
| Response time    | Service time + queuing delay               |
| **Throughput** ⭐ | Requests completed per unit of time        |

> * B / tfr: the transfer time of a file with size B, tfr - transfer rate

**Three assumptions** behind every number in the paper:

1. Throughput, not latency. The paper measures how many requests complete per unit of time, not how long an individual request takes.
2. The queue is always full. Thousands of requests are waiting, so every disk is always busy. Don't think about request arrival order.
3. Every number is relative to ONE disk. "2D" means 2D times the throughput of a single disk.

**Notations:**

| Symbol      | Meaning                                      |
| ----------- | -------------------------------------------- |
| D           | Number of data disks (excluding check disks) |
| G           | Data disks per group                         |
| C           | Check disks per group                        |
| n_G = D / G | Number of groups                             |
| Total disks | D + C · n_G                                  |

**Slowdown Factor (S):**

* Definition: S = (average time for a *group* of disks to finish one parallel access) / (average time for *one* disk to finish one access).
* Used only when many disks must finish together. Not for small requests (1–2 disks), where the slowdown is negligible.



### RAID1 - Disk Mirroring

**G = 1, C = 1**

#### Architecture

<img src="week14_assets/raid1_architecture.png" alt="architecture" width="350">

- Two disks with identical contents: the data is replicated.
- Two controllers, each connected to both disks, giving redundant paths. The system tolerates **one controller failure plus one disk failure**.
- **Write**: goes to **both** disks. It is acknowledged only after both writes finish.
- **Read**: goes to **either** disk. The two disks can serve different reads at the same time.



#### Throughput Derivations (vs. 1 disk)

**Small reads → 2D**

- Don't split a small read across disks: both would pay seek + rotation and waste bandwidth.
- Each read goes to one disk, but each of the 2D disks can **serve a different read at the same time**. Both copies hold all the data.

**Small writes → D**

- Each write occupies **both** disks of a pair. (Need to be written to disk 1 + disk 2)
- One pair = same write throughput as one disk (no gain).
- **D pairs** hold different data, so they serve D different writes in parallel: 2D disks ÷ 2 disks per write = **D**.

**Small R-M-W → 4D/3**

- One R-M-W = 1 read + 1 write. The modify step happens in the CPU and is negligible.
- 1 disk: read = 1 unit, write = 1 unit → 2 units per R-M-W.
- 1 mirrored pair:
  - Read: either disk can serve it, so 2 reads run in parallel → ½ unit per read.
  - Write: must go to both disks, so there is no gain → 1 unit per write.
  - Total: ½ + 1 = 1.5 units per R-M-W.
- Speedup = 4/3 per pair; with D pairs, **4D/3**.

**Large reads → 2D/S**

- Option 1, read all of A (data you need to read) from one disk: slow, and it delays writes (after the read request). A write must finish on both disks, so it waits for the busy disk.
- Option 2, read half from each disk (A1 from Disk 1, A2 from Disk 2) in parallel: the load is balanced and queuing delay is minimized.
- Slowdown factor: A large request is split across many disks and finishes only when the slowest one does. Disk arms are not synchronized, so the max of their seek + rotation times is larger than the average. Since the worst case is about twice the average access time, **1 ≤ S ≤ 2**.
- 2 disks working means 2X per pair, so **2D**, divided by S → **2D/S**.

**Large writes → D/S**

* Same as small writes, plus the slowdown.

**Large R-M-W → 4D/3S**



#### Summary

|              | Full RAID | Efficiency per disk (÷ 2D) |
| ------------ | --------- | -------------------------- |
| Large Reads  | 2D/S      | 1.00/S                     |
| Large Writes | D/S       | 0.50/S                     |
| Large R-M-W  | 4D/3S     | 0.67/S                     |
| Small Reads  | 2D        | 1.00                       |
| Small Writes | D         | 0.50                       |
| Small R-M-W  | 4D/3      | 0.67                       |

| Property                | Value                      |
| ----------------------- | -------------------------- |
| Total disks             | 2D                         |
| Overhead cost           | 100%                       |
| Usable storage capacity | 50%                        |
| MTTF                    | 4,500,000 hr (> 500 years) |

> * **Efficiency per disk** = full-RAID throughput ÷ total disks. This is the cost/performance measure, "the bottom line for a RAID."
> * **Overhead cost**: how many extra disks you need for redundancy, as a percentage of the data disks. RAID 1 needs one extra disk for every data disk, so the overhead is 100%.
> * **Usable storage capacity**: the share of all your disks' space that actually stores data. In RAID 1, half the space holds copies, so only 50% is usable.
> * **MTTF (Mean Time To Failure)**: the average time until data is lost, meaning a second disk in the same group fails before the first is repaired. For RAID 1 this far exceeds the useful lifetime of a disk.

**RAID 1 is excellent for reads, gives no write gain and wastes 50% of capacity, so it is the most expensive option.**



#### Disk Failure & Repair

If Disk 2 fails, Disk 1 serves all reads and writes.

Repair = (1) replace the disk + (2) copy the data from Disk 1 to the new disk.

MTTR (Mean Time To Repair) = the time for both steps.

**Two methods:**

|      | **Lazy**                                                     | **Eager**                                                    |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| How  | While serving normal reads from Disk 1, also write those blocks to the new disk | Actively read blocks from Disk 1 and copy them over          |
| Pro  | Piggybacks on existing reads, so no extra I/O                | Finishes quickly, so lower MTTR                              |
| Con  | Skewed access means some blocks are never read, so the copy never finishes | Extra reads compete with application requests and slow them down |

- In practice: **start lazy, then switch to eager once lazy copying stalls, to finish the rebuild**.
- During the rebuild, RAID 1 can be slower than one disk, because Disk 1 serves the application and feeds the copy.

**[Ignore RAID 2]**



### RAID3 - Bit-Interleaved Parity

#### General Rules for RAID 3–5

- Data on disk is stored in 512-byte sectors, and **a sector is the smallest unit a disk can read or write**.
- The disk controller can already detect which disk has failed. So the check disks only need to recover the lost data, not locate it, and one parity disk per group (C = 1) is enough.
- Parity = XOR of the corresponding data on all data disks in a group. A lost disk is rebuilt by XOR-ing all surviving disks, including the parity.
- One parity disk can tolerate only one failure **per group**. If two disks in the same group fail, the data is lost.
- Notation: n_G = D / G groups. Total disks = D + C · n_G.
  - Example: D = 12, G = 4 → 3 groups, 5 disks per group, 15 disks in total.



#### Architecture & Layout

**[Bit-interleaving]**

<img src="week14_assets/bit_interleaving.png" alt="architecture" width="550">

> - If Disk 3 fails: 0 ⊕ 1 ⊕ 1 ⊕ 0 = 0, which recovers the missing bit.
> - If the parity disk fails: read all the data disks and recompute the parity.

- Data is split into individual bits, which are dealt round-robin across the G data disks. Bit 1 goes to Disk 1, bit 2 to Disk 2, …, bit 5 back to Disk 1.
- Each disk holds every G-th bit, so no single disk holds a meaningful piece of data on its own.
- The parity disk stores the XOR of each row of bits.
- Any piece of data has its bits spread across all G disks. Each disk must read or write at least a full sector, so even a 1-sector request needs one sector from each of the G disks. One group therefore behaves like a single disk for small requests.



#### Throughput Derivations

**Large reads → D/S**

* A reference to a large block activates all 4 data disks in a group, reads all the bits and assembles all bits to re-construct the block.
* When compared with one disk, throughput with D data disks is D times higher.

**Small reads → D/SG**

* Number of groups: D / G
* Every small read needs all G disks in a group (the data's bits are spread across all of them), so one group can serve only one small read at a time, the same as a single disk.
* Different groups hold different data and can serve different reads at the same time. With D/G groups, that gives D/G times one disk. Divide by S because each read waits for the slowest of the G disks.

**Small writes → D/2SG**

- A user's sector is spread across G disks and fills only 1/G of each disk's sector. **The rest of each sector belongs to neighboring data and must be kept** (so we must read the whole sector, instead of just write and replace this sector). So the group must:
  1. read the whole group,
  2. merge in the new data and recompute the parity,
  3. write the whole group back.
- Baseline: one disk writes a sector directly, without reading, because the whole sector is replaced. That costs 1 time unit.
- RAID 3 group: 1 read + 1 write = 2 time units, so half a disk's throughput.
- Result: (D/G) × ½ = D/2G, divided by S.

**Small R-M-W → D/SG**

- The baseline disk also has to read first (1 read + 1 write), so the group's read is not extra work. The "2" cancels out.
- Result: D/G, divided by S.

**Large writes / R-M-W → D/S**

* The same as large reads.
* For large writes, do not need to read before write.



#### Summary

|                 | G = 10     | G = 25     |
| --------------- | ---------- | ---------- |
| Total disks     | 1.10D      | 1.04D      |
| Overhead cost   | 10%        | 4%         |
| Usable capacity | 91%        | 96%        |
| MTTF            | 820,000 hr | 346,000 hr |

|              | Full RAID | Per disk vs. RAID 1 (G = 10) |
| ------------ | --------- | ---------------------------- |
| Large Reads  | D/S       | 91%                          |
| Large Writes | D/S       | 182%                         |
| Large R-M-W  | D/S       | 136%                         |
| Small Reads  | D/S**G**  | 9%                           |
| Small Writes | **D/2SG** | 8%                           |
| Small R-M-W  | D/S**G**  | 11%                          |

- The overhead is just the parity disk: 1/10 = 10%, 1/25 = 4%.
- Compared with RAID 1:
  - RAID 3 is better for large writes, because RAID 1 writes every byte twice, while RAID 3 writes only one extra parity disk.
  - RAID 1 is slightly better for large reads, because its mirror copies can serve reads while RAID 3's parity disk cannot.
  - RAID 3 is very poor for all small operations.
- Conclusion: RAID 3 suits **large transfers** (scientific/MapReduce) but not OLTP. RAID 4 and 5 aim to fix small operations.

**[Choosing the right group size]**

- Larger G: lower overhead and more usable capacity.
- Smaller G: more groups, so more small operations can run in parallel and failures are more likely to land in different groups. That means a higher MTTF.



### RAID4 - Block-Interleaved Parity

#### Motivation

- RAID 3 is great for large transfers but poor for small ones. Because data is bit-interleaved, every block is spread across all G disks, so even a small read or write ties up the whole group. A group then behaves like a single disk (small reads only reach D/SG).
- RAID 4 keeps the same disks and the same XOR parity but changes the interleaving unit from a bit to **a sector or block**. Each block now sits whole on one disk, so a small read touches only that disk, and different disks can serve different requests at the same time.



#### Architecture & Layout

<img src="week14_assets/block_interleaving.png" alt="architecture" width="650">

* Data is interleaved by **transfer unit** (a sector, or a block that is a multiple of sectors) instead of by bit.
* Each block sits whole on one disk. The parity disk stores ECC (Error Correcting Code) = XOR of the blocks in the same row. The ECC uses the same XOR parity as RAID 3, applied bit by bit across whole blocks.
* Because a block is no longer spread across the group, a small request touches only one data disk.



#### Throughput Derivations

**Small reads → D**

- Each read goes to the one disk that holds the block, so different disks serve different reads in parallel.
- All D data disks contribute; the parity disk holds no user data, so it does not help.
- No S, because only one disk is involved.

**Small writes → D/2G**

- Steps to write block b:
  1. Read old b and old ECC1.
  2. Compute **new ECC1 = old b ⊕ new b ⊕ old ECC1**.
  3. Write new b and new ECC1.
- That is 4 I/Os (2 reads + 2 writes) on only 2 disks. Unlike RAID 3, there is no need to read the whole group.
- Bottleneck: every write in a group must read and write the same parity disk. That is 2 time units per write, so one group completes only ½ write per unit, no matter how many data disks it has.
- With D/G groups: (D/G) × ½ = D/2G.
- The **parity disk becomes the bottleneck**: every write in the group must read and write it, so writes queue up there while the data disks sit idle most of the time.
- No S: only 2 disks are involved, so the paper ignores the slowdown.

**Small R-M-W → D/G**

- Reading the data block is part of R-M-W anyway (the baseline disk also reads), so that read is free.
- The parity disk still does 1 read + 1 write = 2 units per R-M-W, the same as one disk doing an R-M-W (read + write). So one group = one disk.
- With D/G groups: D/G.

**Large reads / writes / R-M-W → D/S**

* Same as RAID 3

- A large request covers every data disk in the group, so all D data disks transfer in parallel.
- Divide by S because each request waits for the slowest disk in the group.



#### Failures

- If a data disk fails (e.g., Disk 2), reading block b means reading a, c, d and ECC1 and XOR-ing them. That ties up **the whole group**, so the group’s throughput drops to one disk.
- If the parity disk fails, data reads are unaffected. Rebuild the parity from the data disks.
- Rebuild on the replacement disk works like RAID 1: start lazy (write blocks as they are reconstructed for requests), then switch to eager when lazy copying goes silent, to keep MTTR short. A second failure in the group before the repair finishes means data loss.



#### Summary

|                 | G = 10     | G = 25     |
| --------------- | ---------- | ---------- |
| Total disks     | 1.10D      | 1.04D      |
| Overhead cost   | 10%        | 4%         |
| Usable capacity | 91%        | 96%        |
| MTTF            | 820,000 hr | 346,000 hr |

|              | Full RAID | vs. RAID 3 (G = 10) | vs. RAID 1 (G = 10) |
| ------------ | --------- | ------------------- | ------------------- |
| Large Reads  | D/S       | 100%                | 91%                 |
| Large Writes | D/S       | 100%                | 182%                |
| Large R-M-W  | D/S       | 100%                | 136%                |
| Small Reads  | D         | 1200%               | 91%                 |
| Small Writes | D/2G      | 120%                | 9%                  |
| Small R-M-W  | D/G       | 120%                | 14%                 |

- Disk count, overhead and capacity are the same as RAID 3, since only the layout changed.
- Large operations are unchanged from RAID 3.
- Small reads improve hugely (D vs. D/SG) and come close to RAID 1.
- Small writes / R-M-W improve only by dropping S. The parity-disk bottleneck remains, so they are still far worse than RAID 1.
- Conclusion: **RAID 4 fixes small reads but not small writes.** RAID 5 removes the parity bottleneck.



### RAID5 - Block-Interleaved Distributed Parity

#### Motivation

- In RAID 4, every write in a group must read and write the same parity disk. Writes queue up there while the data disks sit idle, so small writes stay at D/2G.
- RAID 5 removes the dedicated parity disk by spreading the parity blocks across all disks. Writes that touch different disks can now run in parallel, and every disk, including the former parity disk, can also serve reads.



#### Architecture & Layout

<img src="week14_assets/raid5_architecture.png" alt="architecture" width="650">

- Each row still has G data blocks plus one parity block (ECC1 = a⊕b⊕c⊕d). The parity's position rotates round-robin from row to row.
- Disk count, overhead and capacity are the same as RAID 3/4. Only the location of the parity changes.



#### Throughput Derivations

There is no bottleneck disk: all (1 + C/G)D disks (D data + CD/G former parity disks) share the work, so together they complete (1 + C/G)D I/Os per unit of time.

**Throughput vs. 1 disk**

= (total I/Os of all disks per unit time ÷ I/Os per request on RAID 5) ÷ (requests 1 disk completes per unit time)

= (requests RAID 5 completes per unit time) ÷ (requests 1 disk completes per unit time)

= (1 + C/G)D × (I/Os per request on 1 disk) ÷ (I/Os per request on RAID 5)

No S for small operations, since each involves only 1–2 disks.



**Small reads → (1 + C/G)D**

- One disk: 1 I/O per read. RAID 5: also 1 I/O, served by whichever disk holds the block.
- The former parity disks now hold data too, so every disk serves reads: (1 + C/G)D ÷ 1.
- Compared with RAID 4 (D), the extra CD/G term is **those former parity disks**. Example: D = 12, G = 4 gives 15 instead of 12.

**Small writes → (1 + C/G)D / 4**

- One disk: 1 I/O (just write). RAID 5: 4 I/Os, as in RAID 4: read old block, read old parity, compute new parity = old block ⊕ new block ⊕ old parity, write new block, write new parity.
- The difference from RAID 4 is that these I/Os are spread across disks. Writing A uses Disk 1 + Disk 5 (ECC1); writing J uses Disk 2 + Disk 3 (ECC3). The disks don't overlap, so both writes run in parallel. In RAID 4 both would have queued on the single parity disk. (Two writes that happen to share a disk still queue.)
- Each write costs 4 times the work, shared by all disks: (1 + C/G)D ÷ 4.

**Small R-M-W → (1 + C/G)D / 2**

- One disk: 2 I/Os (read + write). RAID 5: 4 I/Os, the same steps as a write.
- The data read is "free" because the baseline disk reads too; the extra cost is reading and writing the parity.
- 4 ÷ 2 = 2 times the work: (1 + C/G)D ÷ 2.

**Large reads / writes / R-M-W → D/S**

* Same as RAID 3/4.

- A large request covers a whole row, so all data blocks transfer in parallel, and the parity is computed from the new data alone.
- Divide by S because each request waits for the slowest disk.



#### Failures

- Recovery works as in RAID 4: XOR the surviving blocks of the row to rebuild the missing one, with a lazy-then-eager rebuild to keep MTTR short.
- A rebuild ties up all the disks in the group, while RAID 1 ties up only the one mirror disk.



#### Summary

|                 | G = 10     | G = 25     |
| --------------- | ---------- | ---------- |
| Total disks     | 1.10D      | 1.04D      |
| Overhead cost   | 10%        | 4%         |
| Usable capacity | 91%        | 96%        |
| MTTF            | 820,000 hr | 346,000 hr |

|              | Full RAID    | Efficiency per disk | vs. RAID 4 (G = 10) | vs. RAID 1 |
| ------------ | ------------ | ------------------- | ------------------- | ---------- |
| Large Reads  | D/S          | .91/S               | 100%                | 91%        |
| Large Writes | D/S          | .91/S               | 100%                | 182%       |
| Large R-M-W  | D/S          | .91/S               | 100%                | 136%       |
| Small Reads  | (1 + C/G)D   | 1.00                | 110%                | 100%       |
| Small Writes | (1 + C/G)D/4 | .25                 | 550%                | 50%        |
| Small R-M-W  | (1 + C/G)D/2 | .50                 | 550%                | 75%        |

- Efficiency per disk = full RAID ÷ total disks (1 + C/G)D, so the small operations come out to 1, 1/4 and 1/2, independent of G.
- Large operations are unchanged from RAID 3/4.
- Small reads match RAID 1. Small writes are 50% of RAID 1 and small R-M-W 75%, so **RAID 1 is still better for small writes**.
- Conclusion: RAID 5 is near "the best of both worlds". It still matches RAID 3/4 on large transfers (D/S) and usable capacity (91–96%), while greatly improving small operations. Its small R-M-W per disk comes close to RAID 1.



### Overall Comparison

- Small I/O (OLTP): RAID 1 is best (67% per disk for small R-M-W). RAID 3 and 4 are very poor (8–9%). RAID 5 gets close (50%).
- Large I/O (scientific/MapReduce): RAID 3, 4 and 5 are best (76% per disk); RAID 1 lags (56%) because every write goes to two copies.
- Capacity: RAID 3, 4 and 5 use 91% of disk space; RAID 1 only 50%.
- RAID 1's strength and weakness both come from duplicating data instead of computing parity: copies speed up reads but cost capacity and write performance.
- Verdict: choose RAID 1 for transaction processing that uses no more than 50% of capacity. Choose RAID 5 for large transfers, mixed workloads, or when more than 50% of capacity is needed. A higher RAID number is not automatically better.
- Availability: during a rebuild RAID 1 ties up only the mirror disk, while RAID 5 ties up the whole group.

<img src="week14_assets/overall_table.png" alt="architecture" width="800">