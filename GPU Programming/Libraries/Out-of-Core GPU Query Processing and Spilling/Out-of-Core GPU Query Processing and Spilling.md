---
aliases:
  - Out-of-Core GPU Query Processing
  - GPU Spilling
  - Larger-than-VRAM Query Processing
  - GPU Spill Tiers
tags:
  - gpu-programming
  - libraries
  - databases
  - out-of-core
  - spilling
  - memory-management
  - hash-join
status: complete
sources:
  - https://docs.nvidia.com/rapidsmpf/26.12/configuration/
  - https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/
  - https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/
  - https://pola.rs/posts/gpu-streaming-backend
  - https://arxiv.org/html/2508.05029v1
  - https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html
  - https://docs.nvidia.com/dask-cuda/26.12/spilling/
  - https://docs.nvidia.com/cudf/26.10/cudf/developer_guide/library_design/
  - https://developer.nvidia.com/blog/unified-virtual-memory-supercharges-pandas-with-rapids-cudf
  - https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf
  - https://www-live.dfki.de/fileadmin/user_upload/import/12723_Triton.pdf
  - https://arxiv.org/pdf/2502.09541
  - https://www.vldb.org/pvldb/vol18/p4653-maltenberger.pdf
  - https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf
  - https://arxiv.org/html/2508.04701v3
  - https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md
  - https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Memory Tiers|The Memory Tiers]]
    - [[#A Spill Cost Model|A Spill Cost Model]]
    - [[#Three Ways to Go Past VRAM|Three Ways to Go Past VRAM]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Chunked Streaming and Backpressure|Chunked Streaming and Backpressure]]
    - [[#Reservations Before Allocations|Reservations Before Allocations]]
    - [[#The Spill Path in CUDA|The Spill Path in CUDA]]
    - [[#RapidsMPF Buffer Resource|RapidsMPF Buffer Resource]]
    - [[#Theseus - Memory and Pre-loading Executors|Theseus: Memory and Pre-loading Executors]]
    - [[#Spark RAPIDS - Spill Store and OOM Retry|Spark RAPIDS: Spill Store and OOM Retry]]
    - [[#Larger-than-VRAM Joins|Larger-than-VRAM Joins]]
    - [[#Unified Memory as the Fallback|Unified Memory as the Fallback]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Out-of-core GPU query processing runs queries whose data and intermediate state are bigger than GPU memory, by moving idle data down a ladder of slower, larger memories (GPU, pinned host, pageable host, disk) and bringing it back just before it is needed. Whether this works well depends far more on the link between GPU and host than on the GPU itself.*

- **What it is:** an engine splits data into chunks, keeps only the chunks being worked on in GPU memory, and *spills* the rest to host memory or disk. Operators whose state does not fit (hash joins, sorts, big group-bys) are rewritten to work one partition at a time. Not to be confused with register spilling inside a kernel ([[Register Pressure and Spilling]]).
- **Why it matters:** a GPU has tens to a few hundred GB of HBM; analytical tables are terabytes. Without spilling an engine just fails: Sirius's CIDR 2026 prototype assumes the data "fits in the caching region" ([Yogatama et al.](https://arxiv.org/html/2508.04701v3)), and GPU Presto has no GPU-to-CPU spill yet ([[Distributed GPU Shuffles]]).
- **The machinery:** RapidsMPF (under Polars' GPU engine) has a buffer resource with four tiers, `DEVICE`, `PINNED_HOST`, `HOST` and `DISK`, "sorted in decreasing order of preference", and spills when device use passes a soft limit of 80% ([RapidsMPF docs](https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/)). Theseus runs a separate Memory Executor that spills and a Pre-loading Executor that brings data back early; its authors found leaning on Unified Memory "an order of magnitude slower" than their own spilling ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)).
- **Where it is now (Dec 2026):** one B200 runs the full PDS-H suite at SF1K, about 1 TB of data, 3.2× faster than a dual-socket Xeon, by streaming and spilling ([Polars, Aug 2026](https://pola.rs/posts/gpu-streaming-backend)); Sirius showed a 1 TB TPC-H Q9 on one GB300 DGX Station with spilling to host memory only ([GTC 2026 talk](https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md)).
- **The catch:** every spill and unspill crosses the CPU-GPU link. PCIe Gen5 measured about 58 GB/s, NVLink-C2C on GH200 about 413 GB/s, HBM3 3.35 TB/s ([Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)). On PCIe, a query that spills a lot is a transfer job with some compute attached.

## ***The Problem***
---
*GPU query engines are fast because HBM is fast, and HBM is small. The moment a hash table, a shuffle buffer or a sort run outgrows it, the engine must either fail, page blindly, or manage the overflow itself.*

| Where memory runs out | Why | Source |
|---|---|---|
| Hash join build side | The whole build table, plus its hash table, wants to be resident while the probe side streams past | [Lutz et al., SIGMOD 2020](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf) |
| Shuffles | Each GPU holds both the data it sends and the data it receives; skew makes one GPU's share spike | [cudf-polars memory guide](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/) |
| Shared sub-plans | Output used by several downstream operators stays in memory until all have read it (self-joins, CTEs) | [cudf-polars memory guide](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/) |
| Readers | CSV must be loaded whole before processing; Parquet can be read one column chunk at a time | [cudf-polars memory guide](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/) |
| Operator temporaries | A join holds left input, right input, working memory and output at once, so it needs about 4× the batch size | [Spark RAPIDS tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html) |

What happens without a plan:

- **Hard failure.** At TPC-H SF30, even an H200 could not run Q12 to Q22 when the dataset was copied in whole ([Kabić et al., PVLDB 18](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)).
- **A performance cliff.** Joins whose state spills over a slow link do not slow down gently; Lutz et al. describe throughput "riding over a performance cliff when the hash table is larger than the GPU's memory capacity" ([SIGMOD 2020](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf)).
- **Transfer-bound execution.** On PCIe 3.0, data transfers took 67% to over 98% of TPC-H runtime in the ETH study ([Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)).

## ***Foundations***
---
*Three ideas carry the rest of the note: memory comes in tiers whose bandwidths differ by 10× to 50×, the cost of spilling is the bytes moved divided by the slowest link, and there are only three ways to go past VRAM (page it, stream it, or partition it).*

### The Memory Tiers

```mermaid
block-beta
  columns 1
  hbm["GPU HBM: 80 to 288 GB, 3.35 to 8 TB/s"]
  pinned["Pinned host DRAM: DMA-able, needs no staging copy"]
  pageable["Pageable host DRAM: terabytes, extra copy, can be swapped"]
  disk["Local disk / NVMe: last resort"]
  hbm --> pinned
  pinned --> pageable
  pageable --> disk
```

| Tier | Capacity (typical) | Speed to the GPU | Notes |
|---|---|---|---|
| HBM | 80 GB (H100) to 288 GB (latest) | 3.35 TB/s on H100 SXM ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), 8 TB/s on B200 ([[Blackwell Architecture]]) | Where kernels run fast ([[GPU Memory Hierarchy]]) |
| Pinned host | Bounded by policy, e.g. up to 80% of per-GPU host memory in RapidsMPF ([config](https://docs.nvidia.com/rapidsmpf/26.12/configuration/)) | PCIe 5.0 measured 57.5 GB/s; NVLink-C2C (GH200) 413 GB/s of 450 ([Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)) | Page-locked, so the copy engine DMAs it directly |
| Pageable host | Terabytes | PCIe drops "to under 40% of peak" without pinning; on GH200 no significant difference ([Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)) | The driver stages it through a pinned bounce buffer; the OS can swap it |
| Disk | Many TB | Slowest | RapidsMPF and Spark RAPIDS use it only after host limits are hit |

```mermaid
xychart-beta
  title "Measured bandwidth to the GPU (GB/s, one direction)"
  x-axis ["PCIe 3.0", "PCIe 5.0", "NVLink-C2C (GH200)", "H100 HBM3"]
  y-axis "GB/s" 0 --> 3500
  bar [12.3, 57.5, 413, 3350]
```

*PCIe and C2C numbers are measured peaks from [Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf); HBM3 is NVIDIA's spec for H100 SXM.* The superchip row is why [[Coherent CPU-GPU Superchips]] change the out-of-core picture: host memory there is "only" 8× slower than HBM rather than 58×.

### A Spill Cost Model

If a query's working set is $W$ bytes and a fraction $f$ of it has to make a round trip (spill out and come back) over a link of bandwidth $B_{\text{link}}$, the added transfer time is roughly

$$
T_{\text{spill}} \approx \frac{2 f W}{B_{\text{link}}}
$$

compared with one pass over the same data in HBM, $T_{\text{HBM}} \approx W / B_{\text{HBM}}$.

*In plain English: each spilled byte crosses the link twice, and the link is what you pay for, not the GPU.*

**Worked example (my arithmetic, measured link numbers from [Kabić et al.](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)).** $W = 100$ GB on an H100, half of it spilled ($f = 0.5$):

| Link | $T_{\text{spill}}$ | vs one HBM pass (100 GB / 3.35 TB/s ≈ 30 ms) |
|---|---|---|
| PCIe 5.0 (57.5 GB/s) | 100 GB / 57.5 GB/s ≈ 1.74 s | ≈ 58× |
| NVLink-C2C (413 GB/s) | 100 GB / 413 GB/s ≈ 0.24 s | ≈ 8× |

That is why engines overlap spills with compute (separate streams and executors), compress what they spill, and pick victims that will not be needed soon. Kabić et al. put the crossover at about 137 GB/s one way: above that, TPC-H-style execution was "mostly GPU-bound".

### Three Ways to Go Past VRAM

| Approach | How | Who | Weakness |
|---|---|---|---|
| **Page it** | Allocate with CUDA managed memory and let the driver migrate pages on fault ([[Unified Memory]]) | cudf.pandas by default; GPU Presto as a fallback | The driver does not know which data is needed next; page faults and thrashing |
| **Stream it** | Split inputs into chunks that flow through the plan; idle chunks spill under pressure | Polars GPU engine on RapidsMPF, Theseus, Spark RAPIDS, Sirius (2026) | Operators that need *all* their input at once still blow up |
| **Partition it** | Rewrite stateful operators so each partition's state fits (Grace-style hash join, external sort) | Triton join, Vortex, HMG sort-merge join, Spark RAPIDS sort and join | Extra passes over the data; needs size estimates |

Real engines combine all three: stream by default, partition the operators that need it, and keep managed memory as a last resort.

## ***How We Got Here***
---
*Early GPU databases simply required the data to fit. Research on fast interconnects showed joins could degrade gracefully past VRAM; engines then built their own spill managers because driver paging was too slow; by 2026 streaming plus spilling is the default design.*

```mermaid
timeline
    title Out-of-core GPU query processing
    2020 : Pump Up the Volume (SIGMOD), hybrid GPU/CPU hash table over NVLink 2.0
    2022 : Triton join (SIGMOD), radix-partitioned join with state in CPU memory
    2023 : Spark RAPIDS 23.04 rolls back and retries instead of failing on OOM
    2024 : cudf.pandas on a managed-memory pool (Dec) : Vortex (PVLDB 18) uses other GPUs' PCIe links
    2025 : Theseus paper, own spill and pre-load executors : HMG sort-merge join and the ETH interconnect study (PVLDB 18)
    2026 : Sirius spills to host (GTC) : Polars GPU streaming on RapidsMPF (cudf-polars 26.06) : RapidsMPF 26.12 docs list a disk tier
```

- **Fit or fail (to about 2019).** GPU engines kept data resident and copied it over PCIe 3.0, which Lutz et al. called "too slow for ad hoc transfers of large data from CPU memory" ([SIGMOD 2020](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf)).
- **Fast interconnects (2020 to 2022).** On IBM's AC922 with NVLink 2.0 (about 5× PCIe 3.0, cache-coherent), *Pump Up the Volume* streamed the probe side from CPU memory and split the hash table across GPU and CPU memory, reaching up to 18× over PCIe 3.0 ([Lutz et al.](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf)). The *Triton join* added radix partitioning so the hot working set fits on the GPU, beating a no-partitioning GPU join by more than 100× ([Lutz et al., SIGMOD 2022](https://www-live.dfki.de/fileadmin/user_upload/import/12723_Triton.pdf)).
- **Engines manage their own memory (2023 to 2025).** Spark RAPIDS gained a host spill store and OOM retry ([tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html)); cuDF gained spillable buffers ([library design](https://docs.nvidia.com/cudf/26.10/cudf/developer_guide/library_design/)); Theseus built a full memory executor after finding driver paging an order of magnitude slower ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)).
- **Shared streaming runtime (2026).** RapidsMPF factored chunked streaming, shuffles and spilling out of any one engine; Polars' GPU engine moved onto it in cudf-polars 26.06 ([Polars](https://pola.rs/posts/gpu-streaming-backend)).

## ***How It Works***
---
*The common recipe: keep chunks small, ask for memory before using it, move idle buffers down the tiers on a side stream, bring them back early, and partition any operator whose state would not fit. The engines differ mostly in who decides what to spill and when.*

### Chunked Streaming and Backpressure

```mermaid
flowchart LR
  scan["Scan actor (Parquet column chunks)"] -->|bounded channel| filter["Filter / project actor"]
  filter -->|bounded channel| shuffle["Shuffle (RapidsMPF)"]
  shuffle -->|bounded channel| join["Join actor"]
  join --> out["Output"]
  subgraph spill["Spill manager"]
    idle["Idle chunks"] -->|"device above 80%"| host["Pinned / host memory"]
    host -->|"needed again"| idle
  end
  shuffle -.-> idle
  join -.-> idle
```

- **Actors and channels.** In Polars' streaming backend "each physical operation in the query plan becomes a long-lived actor coroutine", and "bounded channels provide backpressure, so a slow consumer throttles its producer" instead of growing an unbounded queue in GPU memory ([Polars](https://pola.rs/posts/gpu-streaming-backend)).
- **Chunk size.** The default target is "the lesser of 1.5 GB and 2.5% of the smallest GPU in the cluster", and it is a target, not a ceiling. Smaller chunks lower peak memory at some cost in kernel efficiency ([cudf-polars memory guide](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/)).
- **When OOM persists.** If a query still runs out of memory with spilling on, "it usually means the peak allocation within a single operation is too large"; the fixes are smaller chunks or spilling earlier (same source).

### Reservations Before Allocations

Spilling *after* an allocation fails is too late: the failing kernel may be mid-flight. Both RapidsMPF and Theseus make operators *reserve* memory first.

- **Theseus.** "Compute Executor tasks are required to reserve (not allocate) memory with the Memory Executor." If a reservation cannot be met, a Memory Executor task frees space; each operator tracks the memory its past tasks used and sizes future reservations from that ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)).
- **RapidsMPF.** `reserve()` takes a memory type, a size and an overbooking policy; `try_reserve()` walks the tiers in preference order; `reserve_device_memory_and_spill()` spills to make room ([RapidsMPF core API](https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/)). If no progress happens for `memory_reserve_timeout` (default 100 ms), the system forces progress, and with `allow_overbooking_by_default` (default true) it may overbook rather than deadlock ([config](https://docs.nvidia.com/rapidsmpf/26.12/configuration/)).

This is admission control applied to bytes: the same idea as [[Database Admission Control]] on CPU databases.

### The Spill Path in CUDA

A spill is a device-to-host copy followed by a free; an unspill is the reverse. Doing both in stream order, on a separate copy stream, keeps them off the compute stream's critical path (pattern only; not code from any engine):

```cpp
// Spill d_buf (n bytes) to a pinned host buffer
cudaEventRecord(ready, compute);                 // 1
cudaStreamWaitEvent(copy, ready);                // 2
cudaMemcpyAsync(h_pinned, d_buf, n,
                cudaMemcpyDeviceToHost, copy);   // 3
cudaFreeAsync(d_buf, copy);                      // 4

// Later: unspill before a kernel needs it
cudaMallocAsync(&d_buf, n, copy);                // 5
cudaMemcpyAsync(d_buf, h_pinned, n,
                cudaMemcpyHostToDevice, copy);   // 6
cudaEventRecord(back, copy);                     // 7
cudaStreamWaitEvent(compute, back);              // 8
```

1. Mark the point on the compute stream after which `d_buf` is no longer being written.
2. Make the copy stream wait for that point, without blocking the CPU.
3. Copy the buffer to page-locked host memory; because it is pinned, the copy engine DMAs it directly while kernels keep running.
4. Free the device memory *in stream order*: it returns to the pool only after the copy finishes, so no one reuses it early.
5. Allocate device memory again from the stream-ordered pool when the data is needed.
6. Copy it back over the link.
7. Record when the data is back.
8. Make the compute stream wait for that event before launching the kernel that reads it.

RapidsMPF wraps this in its `Buffer` type: "Buffers are stream ordered and have an associated CUDA stream" ([core API](https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/)). The stream and event mechanics are in [[Streams, Events and Async Execution]].

### RapidsMPF Buffer Resource

| Setting (26.12) | Default | What it does |
|---|---|---|
| `spill_device_limit` | 80% | "Soft, best-effort cap" on device use; exceeding it triggers spilling |
| `pinned_memory` | false in RapidsMPF (cudf-polars turns it on where supported) | Use a pinned host pool, mainly for spilling |
| `pinned_initial_pool_size` / `pinned_max_pool_size` | 10% / 80% of per-GPU host memory | Pinned pool growth bounds |
| `spill_host_limit` | unbounded | Cap on pageable host memory used for spills; past it, data goes to disk if a directory is set |
| `disk_spill_dir` | unset | Enables the disk tier; "Disk is a last resort" |
| `periodic_spill_check` | 1 ms | Background thread that spills to keep headroom in device, pinned and host memory |

*Sources: [RapidsMPF configuration](https://docs.nvidia.com/rapidsmpf/26.12/configuration/), [cudf-polars memory guide](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/).* cudf-polars uses pinned spilling by default on CUDA 12.6+ with async memory pool support, with a pool that "starts empty and grows on demand, up to 80% of host memory per GPU".

- **Tiers.** `MemoryType` is `DEVICE`, `PINNED_HOST`, `HOST`, `DISK`; spilling moves a buffer to a lower-preference tier, unspilling moves it back to `DEVICE`, invoking the spill manager if device memory is short ([core API](https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/)).
- **Shuffles that spill.** The shuffler allocates its own output buffers, "which allows spilling during a shuffle. This is what allows a shuffle to complete when the data involved exceeds device memory" ([Polars](https://pola.rs/posts/gpu-streaming-backend); details in [[Distributed GPU Shuffles]]).

Configuring it for a run is a few environment variables (names from the docs above):

```bash
export RAPIDSMPF_SPILL_DEVICE_LIMIT=70%      # start spilling earlier than the 80% default
export RAPIDSMPF_PINNED_MEMORY=true          # spill to page-locked host memory
export RAPIDSMPF_SPILL_HOST_LIMIT=50%        # cap pageable host spill...
export RAPIDSMPF_DISK_SPILL_DIR=/scratch/spill   # ...then overflow to local disk
```

Line by line: start spilling at 70% of device memory to leave more headroom for one big operator; use pinned host memory so spills run at DMA speed; cap pageable host spill at half the per-GPU host memory (the docs advise keeping it plus the pinned pool at or below 80%); and give RapidsMPF a directory so data past that cap goes to disk instead of failing.

### Theseus - Memory and Pre-loading Executors

Theseus (Voltron Data) treats data movement as first-class work with its own executors ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)):

- **Batch Holders** sit on the edges of the query DAG and "guarantee that inputs can always be stored somewhere in the system"; their data "may be moved to a larger memory (including storage) when resources are scarce".
- **Memory Executor** spills reactively (a reservation cannot be met) and proactively (consumption crosses a threshold), and checks the compute queue so it does not spill "data for which compute tasks are close to being executed".
- **Pre-loading Executor** "proactively initiates data transfers" for upcoming tasks, so compute does not stall; byte-range pre-loading fetches file ranges straight into a task's Batch Holder.
- **Fixed-size pinned pool.** Large page-locked allocations are slow and fragment, so Theseus pre-allocates "a pool of pre-allocated fixed-size page-locked buffers" at start-up and reuses them as bounce buffers for network and scans. In the paper's ablation, adding them cut a TPC-H SF30K run on 24 A100s from 837.1 s to 691.4 s.
- **Scale.** It ran SF100K (100 TB) on two nodes with 1.28 TB of total GPU memory, spilling, and going from 2 to 8 nodes sped TPC-H up 4.3×.

### Spark RAPIDS - Spill Store and OOM Retry

The cuDF plugin for Apache Spark ([tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html)):

- **Spill store.** `spark.rapids.memory.host.spillStorageSize` (default `-1`, meaning the pinned pool size plus 1 GB) is host memory for spilled GPU data "before it goes to disk"; once pinned memory runs out it "allocates and uses non-pinned memory". `spark.rapids.memory.pinnedPool.size` allocates no pinned memory by default.
- **OOM retry.** Since 23.04, "many out of memory errors result in parts of the query being rolled back and retried instead of a task failure". A `RetryOOM` frees memory and retries; a `SplitAndRetryOOM` also splits the input to make room. Metrics `gpuRetryCount` and `gpuSplitAndRetryCount` show how often it happened.
- **Out-of-core operators.** Sort and join split data larger than GPU memory into pieces and can keep "part of the data cached on the GPU in between outputting batches". Spill time shows up in `gpuSpillToHostTime` and `gpuSpillToDiskTime`.
- **Batch size rule.** `min(2 GiB − 1, (gpu_memory − 1 GiB) / gpu_concurrency / 4)`; the 4 is the join's four live batches. *Worked example (from the guide):* a 16 GiB V100 at concurrency 2 gives 1920 MiB.

Python libraries have lighter versions: cuDF's `CUDF_SPILL=on` turns buffers into `SpillableBuffer`s that move to host on demand, but a buffer whose raw device pointer has been handed out is "exposed" and cannot spill ([cuDF library design](https://docs.nvidia.com/cudf/26.10/cudf/developer_guide/library_design/)); Dask-CUDA spills whole task outputs at 80% device use by default and recommends cuDF's finer-grained spilling for ETL ([Dask-CUDA](https://docs.nvidia.com/dask-cuda/26.12/spilling/)).

### Larger-than-VRAM Joins

The hash join is the operator that most needs help, because its build-side hash table must be random-accessed. Three designs:

**1. Grace-style partitioned join (Triton join).** Radix-partition both sides so each partition pair fits:

```mermaid
flowchart LR
  R["R and S in host memory"] --> P1["Pass 1 on GPU: partition by low B1 hash bits, so a partition pair fits in ~half of GPU memory"]
  P1 --> H["Partitions written to host memory"]
  H --> P2["Pass 2 on GPU: split each partition by B2 more bits to fit on-chip scratchpad"]
  P2 --> J["Build hash table in scratchpad from R, probe with S"]
  J --> O["Results to host memory"]
```

The Triton join used B2 = 15 bits for a 2 GiB partition with a 64 KiB scratchpad, overlapped transfers and kernels on separate streams, and cached part of the partitioned state in GPU memory, interleaving GPU and CPU pages in one virtual array so the link stays busy. Throughput degraded "from 2.3 to 1.7 G tuples/s" as inputs grew, rather than falling off a cliff ([Lutz et al., SIGMOD 2022](https://www-live.dfki.de/fileadmin/user_upload/import/12723_Triton.pdf)). The partitioning kernels are the radix partitioning in [[Sorting and Hashing on GPUs]].

*Worked example (my arithmetic).* Build side $|R| = 400$ GB, probe side $|S| = 1{,}600$ GB, on an 80 GB H100 with a 40 GB budget for a partition pair. Assuming the hash table takes about 1.5× the build bytes, the partition count is

$$
P = \left\lceil \frac{1.5\,|R|}{M_{\text{budget}}} \right\rceil = \left\lceil \frac{600}{40} \right\rceil = 15 \;\rightarrow\; 16 = 2^4,
$$

so pass 1 needs $B_1 = 4$ bits. With both inputs starting in host memory, pass 1 reads them over the link and writes partitions back, and the join pass reads them again: about $3(|R|+|S|) = 6$ TB of link traffic. That is about 104 s at 57.5 GB/s (PCIe 5.0) and about 14.5 s at 413 GB/s (NVLink-C2C), before any compute. Caching some partitions in HBM, as the Triton join does, cuts the write-back.

**2. Hybrid hash table over a coherent link.** On NVLink 2.0, *Pump Up the Volume* placed part of a no-partitioning hash table in GPU memory and the rest in CPU memory under one address space; out-of-core build-side throughput dropped 85% but stayed 8 to 18× above PCIe 3.0, while in-GPU tables were still about 6.5× faster than reading over NVLink ([Lutz et al.](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf)). GH200 makes this design attractive again ([[Coherent CPU-GPU Superchips]], [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]).

**3. More links per GPU.** Vortex (PVLDB 18) computes on one GPU and uses the PCIe links and copy engines of the *other* GPUs in the box to forward data, reaching about 140 GB/s into one MI100 versus about 28 GB/s per direction for one PCIe 4.0 link; its radix-partitioned join hit 2.3 billion tuples/s, 1.3× the NVLink-based Triton join, and forwarding slowed AI jobs on the helper GPUs by 6.8% on average ([Yuan et al.](https://arxiv.org/pdf/2502.09541)).

Sort-merge joins go out of core the classic external-sort way: sort chunk sets that fit in (aggregate) GPU memory, then merge. The HMG sort-merge join does this across GPUs and finds the CPU multiway merge becomes the cliff, because it "saturates the main memory bandwidth" ([Maltenberger et al., PVLDB 18](https://www.vldb.org/pvldb/vol18/p4653-maltenberger.pdf)).

In production engines the same idea appears as plan rewrites: Sirius's 2026 out-of-core mode adds partition and concat operators so "we now no longer have to sort of like fit in the whole hash table inside a GPU memory" ([GTC 2026](https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md)).

### Unified Memory as the Fallback

[[Unified Memory]] lets an engine oversubscribe HBM with no code: cudf.pandas uses a managed-memory pool and prefetches with `cudaMemPrefetchAsync` before kernels such as hash joins, so a T4 finished a join that otherwise failed ([NVIDIA, Dec 2024](https://developer.nvidia.com/blog/unified-virtual-memory-supercharges-pandas-with-rapids-cudf)). The cost is that the driver evicts pages without knowing the plan: Theseus measured relying on "Unified Virtual Memory and driver paging" as "an order of magnitude slower than implementing our own data spilling abstractions" ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)). Engines that care about speed use managed memory as a safety net, not a strategy.

## ***Where It Is Now***
---
*As of December 2026: streaming plus explicit spilling is the standard design, RapidsMPF is the shared runtime under Polars and is growing a disk tier, Sirius spills to host only, GPU Presto still needs data to fit, and coherent superchips make host memory a usable second tier.*

| System | Out-of-core support | Status (date) | Source |
|---|---|---|---|
| RapidsMPF | Four tiers (device, pinned, host, disk), reservations, periodic spill thread | Docs 26.12 | [config](https://docs.nvidia.com/rapidsmpf/26.12/configuration/) |
| Polars GPU engine | Chunked streaming on RapidsMPF; spills to host | cudf-polars 26.06, recommended path (Aug 2026) | [Polars](https://pola.rs/posts/gpu-streaming-backend) |
| Spark RAPIDS | Host spill store then disk; OOM retry and split; out-of-core sort and join | Current docs | [tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html) |
| Theseus | Memory and pre-loading executors; GPU to host to storage | Paper Aug 2025 | [Aramburú et al.](https://arxiv.org/html/2508.05029v1) |
| Sirius (GPU DuckDB) | Spills to host via an async "downgrade executor"; disk on the roadmap; spilling "still very early" | GTC 2026 talk | [GTC 2026](https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md) |
| GPU Presto (Velox cuDF) | No GPU-to-CPU spill; managed memory as a fallback | 2026 | [[Distributed GPU Shuffles]] |
| cuDF / Dask-CUDA | `CUDF_SPILL`, Dask-CUDA 80% device limit | Docs 26.10 to 26.12 | [cuDF](https://docs.nvidia.com/cudf/26.10/cudf/developer_guide/library_design/), [Dask-CUDA](https://docs.nvidia.com/dask-cuda/26.12/spilling/) |

Numbers worth knowing:

- **One GPU, 1 TB.** PDS-H at SF1K (about 1 TB uncompressed) on a single B200: 3.2× faster than a dual-socket Xeon; PDS-DS 2.2× ([Polars, Aug 2026](https://pola.rs/posts/gpu-streaming-backend)). The B200's HBM is a fraction of that, so this is streaming and spilling at work.
- **Sirius on a DGX Station.** TPC-H Q9 at SF1000 from Parquet on one GB300 in about 2.5 s vs about 16 s for DuckDB on a $21/hour CPU instance; "a little bit of performance degradation on scale factor 1000 because there are spillings going on" ([GTC 2026](https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md)).
- **Theseus at 100 TB.** SF100K on two nodes (1.28 TB of GPU memory) completes by spilling; 2 to 8 nodes gave 4.8× on TPC-DS (5888 s to 1222 s) ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)).
- **Interconnect crossover.** Above about 137 GB/s one way, TPC-H-style execution was mostly GPU-bound; NVLink 4.0 C2C reached 413 GB/s, PCIe 5.0 57.5 GB/s ([Kabić et al., PVLDB 18, 2025](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf)).

## ***Trade-offs & Open Problems***
---
*Spilling turns a capacity problem into a bandwidth and scheduling problem. The open questions are which bytes to evict, how far ahead to bring them back, and how to plan queries knowing that some state will not fit.*

- **Link bandwidth sets the ceiling.** On PCIe, a spill-heavy query is transfer-bound no matter how fast the GPU is. On superchips host memory is about 8× slower than HBM instead of about 58×, which changes whether partitioning is even worth it ([[Coherent CPU-GPU Superchips]]).
- **Pinned memory is a shared resource.** Pinning makes spills fast but "reduces the amount of host memory available for other work" ([cudf-polars](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/)); large pinned allocations are slow and fragment, which is why Theseus uses fixed-size pools ([Aramburú et al.](https://arxiv.org/html/2508.05029v1)). See [[Memory Allocators]].
- **Victim selection.** LRU from a driver is plan-blind. Theseus reads the compute queue; RapidsMPF tracks spillable buffers; nobody has a cost-based eviction policy that knows the remaining plan. This mirrors OS reclaim ([[Page Cache and Memory Reclaim]]).
- **Single-operator peaks.** Chunking cannot help an operator whose one allocation is too large; it must be split (Spark's `SplitAndRetryOOM`) or partitioned, and size estimates before execution are often wrong.
- **Unspillable buffers.** Data handed to another library as a raw pointer (cuDF "exposed" buffers, CuPy conversion before XGBoost) cannot move, so memory can exceed the limit ([Dask-CUDA](https://docs.nvidia.com/dask-cuda/26.12/spilling/)).
- **Overbooking vs deadlock.** Strict reservations can deadlock when every task waits for memory; RapidsMPF breaks ties by overbooking after a timeout, which risks a real OOM ([config](https://docs.nvidia.com/rapidsmpf/26.12/configuration/)).
- **Compression of spilled data.** Compressing before spilling trades GPU time for link bytes, a clear win on PCIe and a likely loss on C2C ([[GPU Data Compression]]). Theseus lists format changes such as compression as an advantage of its Batch Holders over Unified Memory.
- **Disk is barely used well.** RapidsMPF's disk tier is a "last resort", Sirius does not spill to disk yet, and spilling to slow disk "can be especially expensive" in Spark ([tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html)). Direct GPU-to-NVMe spill paths ([[GPUDirect RDMA and Storage]]) are not yet common in these engines.
- **Planners are not memory-aware.** Choosing partition counts, broadcast vs shuffle, and chunk sizes with GPU memory as a constraint is still mostly manual tuning.

## ***Resources***
---
*Start with the cudf-polars memory guide and the RapidsMPF configuration page for the practical knobs, then the Theseus paper for the design, and the two Triton papers for joins past VRAM.*

**Docs**
- [Understanding Memory Use in the GPU Streaming Engine](https://docs.nvidia.com/cudf/26.12/cudf_polars/memory_errors/): cudf-polars 26.12. Chunk sizing, spill thresholds, pinned memory.
- [RapidsMPF configuration](https://docs.nvidia.com/rapidsmpf/26.12/configuration/) and [C++ core API](https://docs.nvidia.com/rapidsmpf/26.12/cpp/core/): tiers, reservations, buffer resource.
- [cuDF plugin for Spark tuning guide](https://docs.nvidia.com/cudf-spark/latest/tuning-guide.html): spill store, OOM retry, batch sizing.
- [Dask-CUDA spilling](https://docs.nvidia.com/dask-cuda/26.12/spilling/) and [cuDF library design](https://docs.nvidia.com/cudf/26.10/cudf/developer_guide/library_design/): Python-level spilling.

**Papers**
- [Theseus](https://arxiv.org/html/2508.05029v1): Aramburú et al., Voltron Data + CMU, Aug 2025. Memory and pre-loading executors, Batch Holders.
- [Pump Up the Volume](https://users.cs.utah.edu/~pandey/courses/cs6530/fall24/papers/GPU/3318464.3389705.pdf): Lutz, Breß, Zeuch, Rabl, Markl, SIGMOD 2020. Hybrid hash tables over NVLink 2.0.
- [Triton Join](https://www-live.dfki.de/fileadmin/user_upload/import/12723_Triton.pdf): Lutz et al., SIGMOD 2022. Radix-partitioned joins with state in CPU memory.
- [Vortex](https://arxiv.org/pdf/2502.09541): Yuan, Iyer, Ma, Talati, PVLDB 18(4). Borrowing other GPUs' PCIe links.
- [Efficiently Joining Large Relations on Multi-GPU Systems](https://www.vldb.org/pvldb/vol18/p4653-maltenberger.pdf): Maltenberger, Tolovski, Rabl, PVLDB 18(11), 2025.
- [Powerful GPUs or Fast Interconnects](https://www.vldb.org/pvldb/vol18/p4350-kabic.pdf): Kabić, Wu, Dann, Alonso, PVLDB 18(11), 2025. Measured PCIe vs NVLink-C2C.
- [Rethinking Analytical Processing in the GPU Era (Sirius)](https://arxiv.org/html/2508.04701v3): Yogatama et al., CIDR 2026. In-memory buffer manager and its planned spilling.

**Posts and talks**
- [GPU streaming backend for Polars](https://pola.rs/posts/gpu-streaming-backend): Polars, Aug 2026.
- [Achieving 8x Lower Cost Analytics with GPU-Accelerated DuckDB](https://www.nvidia.com/assets/nvod/md/gtc26-s81870.md): GTC 2026 talk S81870. Sirius spilling.
- [Unified Virtual Memory Supercharges pandas with RAPIDS cuDF](https://developer.nvidia.com/blog/unified-virtual-memory-supercharges-pandas-with-rapids-cudf): NVIDIA, Dec 2024.

## ***Related Notes***
---
*Read GPU Databases and Dataframes for the engines, Distributed GPU Shuffles for the exchange that spills, and Unified Memory and Coherent CPU-GPU Superchips for the hardware side.*

- [[GPU Databases and Dataframes]] — The engines (cuDF, Polars, Spark, Presto, Theseus, Sirius) and their in-memory operators.
- [[Distributed GPU Shuffles]] — The all-to-all exchange whose buffers RapidsMPF and Theseus spill.
- [[Unified Memory]] — Driver paging, the fallback that engines replace with their own spilling.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C makes host memory a fast second tier.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Using CPU memory across an NVLink domain as GPU memory.
- [[Sorting and Hashing on GPUs]] — Radix partitioning and hash tables inside out-of-core joins.
- [[GPU Parquet and File Decoding]] — Reading column chunks so scans need not load whole files.
- [[GPU Data Compression]] — Compressing data before it crosses the link.
- [[GPUDirect RDMA and Storage]] — Direct GPU to NIC and NVMe paths.
- [[Streams, Events and Async Execution]] — Overlapping spills with compute.
- [[UCX and UCXX for GPU Communication]] — The transport under RapidsMPF's spilling shuffles.
- [[GPU Memory Hierarchy]] — HBM, L2 and why capacity is the constraint.
- [[Register Pressure and Spilling]] — The other, unrelated kind of GPU spilling: registers to local memory.
- [[Memory Allocators]] — Pools and fragmentation, the reason for fixed-size pinned pools.
- [[Page Cache and Memory Reclaim]] — How an OS chooses what to evict, the same question one level down.
- [[Virtual Memory and Paging]] — The paging model that Unified Memory borrows.
- [[CXL and Memory Tiering]] — Memory tiers on CPU servers.
- [[Database Admission Control]] — Reserving resources before running work, as reservations do here.
- [[NVMe and User-Space Storage]] — The disk tier.
