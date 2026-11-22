# MapReduce: Simplified Data Processing on Large Clusters

> Week 13: [rfeet.qrk](https://pdos.csail.mit.edu/6.824/papers/mapreduce.pdf)



## Background

### Data shipping v.s. function shipping

**Data Shipping**

- Client retrieves data from the node over the network
- Client performs computation locally
- Limitations:
  - Treats servers as “dumb” storage, so the node’s CPU sits idle
  - Consumes limited network bandwidth (raw data can be large)

**Function Shipping**

- Client ships the function f(x) to the node that holds the data
- Node computes f(x) locally on its own data
- Only the output of f(x) is sent back to the client
- Assumption: f(x) produces less data than the original data
- Benefit: minimizes demand for network bandwidth

|                   | Data Shipping | Function Shipping |
| ----------------- | ------------- | ----------------- |
| Sent over network | Raw data      | Function + result |
| Who computes      | Client        | Data node         |
| Network cost      | High          | Low               |

**Where MapReduce uses function shipping**

- Locality optimization: the master schedules a map task **on (or near) a machine holding a replica** of its input split
- Combiner: partially merges map output locally (e.g., 55 × `(Jim, 1)` → `(Jim, 55)`) before sending it to reducers
- Evidence (Sort experiment): the input rate is much higher than the shuffle and output rates, because map tasks read from local disk and bypass the network



### GFS

A distributed file system on thousands of commodity servers. Node failures are the norm, not the exception. It is the building block of MapReduce.

Architecture: One master holds the metadata (namespace, file → chunk mapping, chunk locations). Many chunk servers store the data. Clients ask the master for chunk locations, then read and write chunk servers directly.

**Key features**

- Files are split into fixed-size 64MB chunks
- Each chunk is replicated on d nodes (default 3), which tolerates node failures
- Record append: many clients append to the same file concurrently; each append is atomic
- Optimized for large files (multi-GB) and high bandwidth, not low latency, because its users are programs (crawlers, MapReduce), not humans

**How MapReduce relies on GFS**

- Replication: MapReduce doesn’t handle data fault tolerance itself; GFS does
- Locality: map tasks are scheduled on a machine holding a replica of their input chunk
- Reduce output goes to GFS, so it is replicated and a completed reduce task is not re-executed if its worker fails
- Map output stays on local disk (no replication), so a completed map task is re-executed if its worker fails
- Atomic rename: each reduce task writes a temp file, then renames it to the final name. Duplicate reduce executions leave only one result, with no locks needed.



### MapReduce Overview

A programming model to make parallelism transparent to a programmer.

**Programmer** specifies:

- a map function that processes a key/value pair to generate a set of intermediate key/value pairs.
  - Divides the problem into smaller “intermediate key/value” sub-problems.
- a reduce function to merge all intermediate values associated with the same intermediate key.
  - Solve each sub-problem.
- Final results might be stored across R files.

**Run-time system** takes care of:

- Partitioning the input data across nodes,
- Scheduling the program’s execution,
- Node failures,
- Coordination among multiple nodes.



#### Examples

**Word Count**

- Map: for each word w, emit `(w, 1)`
- System: group by key → `Jim → [1, 1, 1]`
- Reduce: sum the values → `(Jim, 3)`

**Distributed Grep**

- Map: emit a line if it matches the pattern
- System: group by key
- Reduce: identity (copy to output)

**Count of URL Accesses**

- Map: for each log entry, emit `(URL, 1)`
- System: group by key → `URL → [1, 1, …]`
- Reduce: sum the values → `(URL, total count)`

**Reverse Web-Link Graph**

- Map: for each link in page src pointing to tgt, emit `(tgt, src)`
- System: group by key → `tgt → [src1, src2, …]`
- Reduce: concatenate → `(tgt, list(src))`

**Inverted Index**

- Map: for each word in a document, emit `(word, doc_ID)`
- System: group by key → `word → [doc_ID1, doc_ID2, …]`
- Reduce: sort the doc_IDs → `(word, list(doc_ID))`

**Pattern: Map picks the key you want to group by. Reduce aggregates all values for the same key (sum, build a list, or nothing).**

vs. Gamma: Gamma hides parallelism with SQL and uses pipelining (dataflow). MapReduce hides it with map/reduce and is stop-and-go: all maps finish and write files before reduce starts (not dataflow).



```
map    (k1, v1)        → list(k2, v2)
reduce (k2, list(v2))  → list(v2)
```

> The input keys and values are drawn from a different domain than the output keys and values. The intermediate keys and values are from the same domain as the output keys and values.



## Implementation

### Execution flow

<img src="week13_assets/execution.png" alt="architecture" width="600">

1. **fork:** The user program starts the master and the workers.
2. **assign:** The master assigns map tasks and reduce tasks to idle workers.
3. **read:** Each map worker reads its input split from **GFS** (locality: the master schedules it on, or near, a replica).
4. **local write:** Map output is partitioned into **R files** on the mapper's **local disk**. The mapper tells the master where they are, and the master forwards those locations to the reducers.
5. **remote read:** Each reducer pulls **its partition from all M mappers** (via RPC), then **sorts by key** so identical keys are grouped together.
6. **write:** The reducer calls reduce() for each key and writes to a **temp file in GFS**, then **atomically renames** it to the final output file.
7. When all tasks are done, the master wakes up the user program.



- **Stop-and-go:** a mapper must fully finish before reducers can take its files (no pipelining, unlike Gamma).
- **Key rule:** the same key always goes to the **same reducer**, from every mapper.
- **Master bookkeeping:**
  - Tracks each map and reduce task's **state** (**idle / in-progress / completed**) and **which worker** runs it.
  - For each completed map task, stores the **locations and sizes of its R intermediate files**, and pushes them **incrementally** to in-progress reducers.
  - **Ignores duplicate completion messages** for a map task that is already completed.
  - **Termination:** the job is done when **all map and reduce tasks are completed**.



**Where data lives?**

| Data                                | Location                | Replicated? |
| ----------------------------------- | ----------------------- | ----------- |
| Input splits                        | GFS                     | ✅           |
| Intermediate files (M × R in total) | Mapper's **local disk** | ❌           |
| Final output (R files)              | **GFS**                 | ✅           |



### Failure handling

- **Detection:** the master pings workers (**heartbeat**). No reply → the worker is marked failed.
- **Map worker fails:** its tasks, **even completed ones**, are reset to idle and **re-executed** on another worker, because its output was on the dead machine's **local disk**. Reducers are told to read from the new worker.
- **Reduce worker fails:** in-progress tasks are re-executed. **Completed tasks are not**, because their output is safe in GFS.
- **Dead worker comes back:** the master **kills it** and deletes its intermediate files.
- **Master fails:** abort and retry the job, or enable a new instance to resume from the last **checkpoint state**.
- Re-execution recovers **only the failed part**, not the whole job (unlike Gamma).



### Race condition (duplicate reduce tasks)

- **Cause:** the same reduce task runs on several workers, either through a heartbeat false alarm / a revived worker, or through **backup tasks** for stragglers.
- **Problem:** they write the same output file. Concurrent writes corrupt it, and atomic append would duplicate results.
- **Solution:** each instance writes its **own temp file**, then **atomically renames** it to the final name. **The last rename wins.** No locks are needed.
- This is **idempotent**: the outputs are the same, so an extra rename does no harm.
- Mappers have no such race, since each one writes to its **own local disk**.



**[Map vs. Reduce]**

|                                   | Map                         | Reduce                          |
| --------------------------------- | --------------------------- | ------------------------------- |
| Reads from                        | GFS (locally if possible)   | All M mappers' local disks      |
| Output                            | R intermediate files        | 1 final output file             |
| Output location                   | Local disk (not replicated) | GFS (replicated)                |
| Completed task re-run on failure? | ✅ Yes (output lost)         | ❌ No (output in GFS)            |
| Race condition?                   | No                          | Yes → temp file + atomic rename |



### Semantics with Failures (Determinism)

**Q:** Is a parallel execution with failures the same as a sequential execution? **It depends on the application.**

**Deterministic map/reduce → same output as a non-faulting sequential execution**

- Atomic commits:

   each task writes 

  private temp files

  , and only 

  one execution per task

   gets committed.

  - **Map:** a mapper commits by sending the master a completion message (with its R file names). The master **accepts the first one and ignores duplicates**.
  - **Reduce:** a reducer commits by **atomic rename** (see Race condition).

- Since the functions are deterministic, re-execution produces the same output, so the result equals "each task ran exactly once".

**Non-deterministic map/reduce → weaker semantics**

- Example: a random number generator, such as a **heuristic search** to pick ads for a word Google has never seen.
- If map task M runs twice with different outputs, R1 may read the output of execution 1 and R2 the output of execution 2.
- Each reduce output equals *some* sequential execution, but different reducers may match *different* executions.



### Refinements

#### Load Balancing (Task Granularity)

- Like HRPS, M and R ≫ number of workers:
  - Better **dynamic load balancing**
  - **Faster recovery**: a failed worker's many tasks are spread across all other workers
- Cost: the master makes **O(M+R)** scheduling decisions and keeps **O(M×R)** state in memory (about 1 byte per map/reduce pair).
- Guidelines:
  - **M**: each task gets **16–64MB** of input, which matches GFS chunks so locality works best
  - **R**: a **small multiple of #workers** (e.g., 2,000 workers → R = 5,000). It is limited because each reduce produces a separate output file.



#### Stragglers & Backup Tasks

- **Straggler:** one of the last few map/reduce tasks that takes an unusually long time. Causes include a bad disk, competing tasks on the same machine, or load imbalance.
- **Fix:** when the job is **close to completion**, the master schedules **backup executions** of the remaining in-progress tasks. **Whichever finishes first** (primary or backup) marks the task completed.
- **Result:** only a few % extra resources, and **sort is 44% slower without backups**.
- This is another source of duplicate execution, handled by atomic commits.



#### Combiner (Function Shipping)

- **Partially merges map output locally** before the shuffle, e.g., 55 × `(Jim, 1)` → `(Jim, 55)`. This reduces network traffic.
- It usually uses the **same code as reduce** (ship the reduce function to mapping workers), which must be **commutative and associative**.



#### User experience

**[Debugging]**

- A **single-machine sequential mode** lets you test map/reduce locally first.
- **Skip bad records:** in an optional mode, records that cause **deterministic crashes** are skipped and logged by the master for later analysis. This is acceptable because IR tolerates incomplete results.

**[Monitoring]**

- The master runs an **HTTP server with status pages**: progress, byte counts, stderr/stdout links, and **which workers failed** and what they were running.
- It is used to estimate completion time, decide whether to add resources, and diagnose bugs.



## Performance

### Grep task: startup overhead

Grep: Scan 1TB of records for a rare 3-character pattern. It extracts a small amount of data from a large dataset.

- Startup overhead (~1 min):
  - Propagating the program to all workers
  - Opening the input files in GFS
  - Getting the information needed for locality optimization: the master asks GFS which machines hold replicas of each input split, so it can schedule each map task on (or near) one of them.
- After startup, the input rate rises as workers are assigned, then drops as map tasks finish.



### Sort task: execution comparison

Sort: Sort 1TB of records by a 10-byte key. It shuffles data from one representation to another.

> Reduce is identity: the framework already sorts keys within each reducer, and range partitioning orders the reducers, so reduce just outputs the data as is.

<img src="week13_assets/sort_comparison.png" alt="architecture" width="750">

**(a) Normal execution**

- **Input > shuffle:** locality means maps read from local disk and bypass the network.
- **Shuffle > output:** output writes **2 replicas** to GFS.

**(b) No backup tasks (no backup tasks for straggling tasks)**

- Same flow as (a), but with a **long tail at the end**: a few straggling reduce tasks delay the whole job.
- **Much slower**, which shows backup tasks fix stragglers.

**(c) 200 tasks killed**

- **Negative input rate:** completed map work on the killed workers is lost (it was on local disk) and must be **re-executed**.
- **Only slightly slower than (a)**: only the failed tasks are redone, spread across many workers, with no job restart -> highly resilient framework