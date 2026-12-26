---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - group-by
  - aggregation
  - hashing
  - atomics
  - databases
  - determinism
status: complete
sources:
  - https://arxiv.org/html/2312.00720v2
  - https://arxiv.org/pdf/2607.04489
  - https://jazracherif.github.io/database/gpu/nvidia/rapids/libcudf/2026/05/13/libcudf-technical-deep-dive.html
  - https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation
  - https://docs.rapids.ai/api/libcudf/nightly/groupby_8hpp_source
  - https://docs.nvidia.com/cudf/latest/cudf/groupby/
  - https://pypi.org/project/cudf-cu13/
  - https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00
  - https://link.springer.com/content/pdf/10.1007/s10619-023-07424-2.pdf
  - https://www-live.dfki.de/fileadmin/user_upload/import/10514_a8-Rosenfeld.pdf
  - https://developer.nvidia.com/blog/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/
  - https://developer.nvidia.com/blog/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell
  - https://arxiv.org/pdf/2503.17893
  - https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/cooperative-groups.html
  - https://icyveins7.github.io/ghpage-blog/blog/atomicminfloat-overloading-integer-only-atomics-CUDA
  - https://nvidia.github.io/cccl/unstable/cub/determinism.html
  - https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl
  - https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md
  - https://www.Wikipedia.org/wiki/Algorithms_for_calculating_variance
  - https://arxiv.org/pdf/2505.04153
  - https://pola.rs/posts/gpu-streaming-backend
created: 2026-12-13
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Group|Three Ways to Group]]
    - [[#Which Aggregates Merge Cheaply|Which Aggregates Merge Cheaply]]
    - [[#Atomics, Contention and Collisions|Atomics, Contention and Collisions]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Hash Group-By with Shared-Memory Pre-Aggregation|Hash Group-By with Shared-Memory Pre-Aggregation]]
    - [[#Worked Example - When Pre-Aggregation Stops Paying|Worked Example - When Pre-Aggregation Stops Paying]]
    - [[#Inside libcudf's Single-Pass Hash Path|Inside libcudf's Single-Pass Hash Path]]
    - [[#Worked Example - The Cost of a Worst-Case Table|Worked Example - The Cost of a Worst-Case Table]]
    - [[#Skewed Keys and Warp-Level Pre-Aggregation|Skewed Keys and Warp-Level Pre-Aggregation]]
    - [[#Sort Then Segmented Reduce|Sort Then Segmented Reduce]]
    - [[#Partitioned Group-By for High Cardinality|Partitioned Group-By for High Cardinality]]
    - [[#Aggregates Atomics Can't Do Directly|Aggregates Atomics Can't Do Directly]]
    - [[#Determinism of Floating-Point Aggregates|Determinism of Floating-Point Aggregates]]
    - [[#Choosing at Runtime|Choosing at Runtime]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A GPU group-by turns "for each distinct key, combine its values" into one of three kernel shapes: hash with atomics, sort then segmented reduce, or partition then aggregate locally. Which one wins depends almost entirely on how many distinct keys there are and how unevenly rows are spread over them.*

- **What it is.** `SELECT key, SUM(x), COUNT(*) ... GROUP BY key` in SQL, `df.groupby("key").agg(...)` in dataframes, `scatter_add` / `index_add` in PyTorch, a histogram when the keys are bin numbers. The kernel has to find each row's group and fold its value into that group's running result.
- **Three strategies.** **Hash**: give each key a slot in a table and update the slot with atomics, ideally first in a per-block table in [[Shared Memory and Bank Conflicts|shared memory]]. **Sort**: [[Sorting and Hashing on GPUs|radix-sort]] by key so each group is a contiguous run, then do a [[Segmented Reductions and Sorts on GPUs|segmented reduction]]. **Partition**: radix-partition rows by key hash so each block owns a slice of the key space and aggregates it in shared memory ([Wu et al., PACMMOD 2025](https://arxiv.org/html/2312.00720v2)).
- **Cardinality decides.** On an A100 with $2^{28}$ rows, Wu et al.'s optimized hash group-by led up to about $2^{18}$ groups and the partitioned one above that; Eiger (Jul 2026) put the crossovers for 4-byte keys at hash up to $2^{14}$ groups and partition above $2^{20}$ on both A100 and GH200 ([Eiger](https://arxiv.org/pdf/2607.04489)).
- **The two failure modes.** Too *few* groups: thousands of threads update the same slot and atomics serialize. Too *many*: per-block tables overflow shared memory, the global table overflows L2, and every update is a random DRAM access.
- **Determinism.** Float `SUM` through atomics depends on the order threads arrive, so results can differ run to run; a sort-based group-by with a fixed reduction tree does not. Integer sums, counts, min and max give the same values either way, but a hash group-by's *output order* is not fixed (cuDF: `sort=False` "does not guarantee any particular group order", [cuDF docs](https://docs.nvidia.com/cudf/latest/cudf/groupby/)).
- **Where it is now (Dec 2026).** libcudf (cuDF 26.12.0, Dec 10 2026) still picks hash whenever every requested aggregate can be done with atomics and falls back to sort otherwise ([DeepWiki](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)); research libraries choose per query from a HyperLogLog++ estimate of the group count.

## ***The Problem***
---
*Group-by looks like a reduction, but each row goes to a different accumulator chosen by data. That makes it a scatter with conflicts, and GPUs are bad at both halves: random writes and many threads writing the same place.*

A plain [[Parallel Reduction and Scan|reduction]] has one output, so the GPU can combine values in a fixed tree. A group-by has $K$ outputs, and which one a row feeds is only known once the row's key is read. That creates three problems at once:

| Problem | What happens | Worst when |
|---|---|---|
| **Finding the group** | A key has to be mapped to a slot: a hash probe or a sort | Keys are strings or multi-column ([[GPU String Processing]]) |
| **Random access** | Updates land on accumulators scattered across memory; Wu et al. found random accesses take up to 75% of GPU join and group-by time ([PACMMOD 2025](https://arxiv.org/html/2312.00720v2)) | $K$ is large, so the accumulators don't fit on chip |
| **Write conflicts** | Two threads updating one group must not lose an update, so updates are atomic and serialize ([[CUDA Memory Model and Atomics]]) | $K$ is small or one key dominates (skew) |

The second and third pull in opposite directions. Few groups means great locality but heavy conflicts; many groups means few conflicts but no locality. No single kernel is good across the whole range, which is why every serious implementation has at least two paths.

It also shows up outside databases:

- **Dataframes** (cuDF, Polars GPU engine, Spark RAPIDS) run group-by constantly ([[GPU Databases and Dataframes]]).
- **Deep learning** has the same shape in `scatter_add_`, `index_add` and `segment_*` ops: GNN message aggregation ([[GNN Message-Passing Kernels]]), MoE un-permute with atomic adds ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]), embedding gradients ([[Embedding Tables and Recommender Data Loading on GPUs]]).
- **Histograms** are a group-by where the key is already a small integer, so the "find the group" step is free.

## ***Foundations***
---
*Three pieces of background: the three algorithm shapes, which aggregates can be split into partial results and merged, and what atomics really cost when threads collide.*

### Three Ways to Group

| Strategy | Steps | Memory traffic | Good at | Bad at |
|---|---|---|---|---|
| **Hash** | Probe a table for each row's key, atomically update that key's accumulators | One pass over input plus random table updates | Few to moderate groups; no sort needed | Contention at very low $K$; random DRAM traffic at high $K$ |
| **Sort** | Radix-sort (key, row id or payload), find run boundaries, segmented reduce | Several passes (one per radix digit) | Ordered output; any aggregate (median, collect, string concat); deterministic floats | Pays the full sort even for 3 groups |
| **Partition** | Radix-partition by key hash into $P$ buckets, then one block per bucket aggregates in shared memory | Two passes | Very high $K$ | Few groups (few busy blocks); skew makes some buckets huge |

The sort and partition strategies also choose how payload columns move. Wu et al. call these **GFUR** (move only keys and row ids, then gather payloads by id, which is a random read) and **GFTR** (move payloads with the keys, so the final aggregation reads them in order). For sort-based group-by, GFTR gave up to 1.7× over GFUR, though GFUR still won below about $2^4$ groups ([Wu et al.](https://arxiv.org/html/2312.00720v2)).

### Which Aggregates Merge Cheaply

Every parallel group-by computes **partial** aggregates (per thread, warp or block) and **merges** them. That only works if the aggregate has a small partial state and a merge rule:

| Aggregate | Partial state | Merge | One hardware atomic? |
|---|---|---|---|
| `COUNT` | count | add | Yes (integer add) |
| `SUM` (int) | sum | add | Yes |
| `SUM` (float, double) | sum | add | Yes (float add), but order-dependent rounding |
| `MIN` / `MAX` (int) | value | min / max | Yes |
| `MIN` / `MAX` (float) | value | min / max | No native C++ float overload; use an integer trick or a CAS loop (see below) |
| `MEAN` | (sum, count) | add both | Two atomics, divide at the end |
| `VAR` / `STD` | (count, mean, $M_2$) | Chan's formula | No; needs all three fields updated together |
| `ARGMIN` | (value, row) | compare then keep pair | No; 64-bit packed CAS or two passes |
| `MEDIAN`, `QUANTILE`, `COLLECT`, `NUNIQUE` | the whole group | none cheap | No: needs the group's values together, so sort |

This table is why libcudf's hash path accepts `SUM`, `SUM_OF_SQUARES`, `PRODUCT`, `MIN`, `MAX` and the counts as single-pass aggregates, builds `MEAN`, `M2`, `VARIANCE`, `STD`, `ARGMIN` and `ARGMAX` as compound aggregates from those, and sends everything else (and any value type without atomic support, and nested types) down the sort path ([DeepWiki on libcudf groupby](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)).

### Atomics, Contention and Collisions

An atomic is cheap when its address is uncontended and expensive when many threads hit one address, because the memory system serializes them.

- **Global atomics vs plain arithmetic.** Gurumurthy et al. measured local atomics at 2.0 to 2.6× slower than plain arithmetic, and global atomics up to 77× slower on an RTX 2080 Ti; A100 narrowed the gap. Atomic throughput to a few target addresses peaked at a small number of concurrent threads (about 16 on GTX 1050 Ti and RTX 2080 Ti, 128 on V100, 256 on A100) and could fall beyond that ([DAPD 2023](https://link.springer.com/content/pdf/10.1007/s10619-023-07424-2.pdf)).
- **Shared-memory atomics.** Kepler emulated them in software, so high-collision histograms "suffer from serialization issues"; Maxwell added native shared-memory atomics, and a shared-memory privatized histogram became almost 2× faster than the global-atomics version and stable across inputs ([NVIDIA, Mar 2015](https://developer.nvidia.com/blog/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell)).
- **Collisions inside a warp.** When lanes of one warp-instruction hit the same address they serialize. Dong and Pai model this with $e$, the number of lanes active per atomic: a solid-color image (all lanes hit one bin) gives $e = 32$, random colors average $e \approx 3$. On a Titan V the shared-atomic unit saturates on solid images; on an A6000 the compiler's `ATOMS.POPC.INC` form cut unit utilization to about 50% ([Dong & Pai, Mar 2025](https://arxiv.org/pdf/2503.17893)).
- **Warp aggregation.** If a warp's lanes all add to one counter, one lane can do one atomic for the whole warp. NVCC does this automatically for simple patterns (post-Kepler GPUs from CUDA 7.5, Kepler from CUDA 9), and NVIDIA reported the compiler's version was faster than hand-written warp aggregation ([NVIDIA, 2014, updated 2017](https://developer.nvidia.com/blog/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/)). For a group-by the lanes usually hold *different* keys, which the compiler cannot see, so the kernel has to group lanes by key itself ([[#Skewed Keys and Warp-Level Pre-Aggregation|below]]).

## ***How We Got Here***
---
*GPU group-by went from "sort everything" to hash tables with on-chip pre-aggregation as atomics got faster, then to choosing among several algorithms at runtime once it was clear none wins everywhere.*

```mermaid
timeline
    title GPU group-by and aggregation
    2008-2009 : Sort-based relational operators on GPUs (He et al.)
    2014-2015 : Warp-aggregated atomics; native shared-memory atomics on Maxwell
    2015 : Karnagel et al. hash aggregation with on-chip pre-aggregation
    2017 : Volta independent thread scheduling, __match_any_sync
    2018 : HorseQC shared-memory pre-aggregation in compiled queries
    2019 : Rosenfeld et al. show best hash-aggregation config is GPU-specific
    2023 : Gurumurthy et al. revisit sort-based group-by with fewer atomics
    2025 : Wu, Koutsoukos, Alonso study hash, sort, partition group-by (PACMMOD)
    2026 : CCCL determinism levels (Mar); libcudf hash path dissected (May); Eiger adaptive choice (Jul); libcudf streaming_groupby (nightly)
```

- **Sort first.** Early GPU database work implemented group-by by sorting, then reducing runs; Wu et al. list He et al.'s sort-based design alongside cuDF's as the existing sort-based baseline ([Wu et al.](https://arxiv.org/html/2312.00720v2)).
- **Atomics get usable (2014 to 2015).** Native shared-memory atomics on Maxwell made per-block privatized tables practical ([NVIDIA](https://developer.nvidia.com/blog/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell)); compiler warp aggregation cut contention on single counters ([NVIDIA](https://developer.nvidia.com/blog/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/)). Karnagel et al.'s hash aggregation pre-aggregated in on-chip memory for up to 5,120 groups and used a global hash table above that (as summarized in [Gurumurthy et al.](https://link.springer.com/content/pdf/10.1007/s10619-023-07424-2.pdf)).
- **Warp-level grouping (2017).** Volta's `__match_any_sync` returns the mask of lanes holding the same value ([NVIDIA](https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/)), which lets a warp combine equal keys before touching memory.
- **Compiled queries (2018).** HorseQC's shared-memory pre-aggregation before global hash inserts gave up to 126× for small group counts ([[Query Compilation and JIT on GPUs]]).
- **No universal configuration (2019).** Rosenfeld et al. compared a shared global table, per-thread tables and per-work-group tables on six GPUs. Per-work-group tables won while they fit in local memory, the global table won beyond that and dropped steeply once it outgrew L2, and a configuration tuned on one GPU was up to 21× slower on another ([DaMoN 2019](https://www-live.dfki.de/fileadmin/user_upload/import/10514_a8-Rosenfeld.pdf)).
- **Sort-based strikes back (2023).** Gurumurthy et al. argued sort-based group-by looked worse mainly because of atomic synchronization; with at most two atomics per thread their variants beat hashing by 1.2 to 2× for most group sizes, though sorting was about 80% of their runtime ([DAPD 2023](https://link.springer.com/content/pdf/10.1007/s10619-023-07424-2.pdf)).
- **A systematic map (2025).** Wu, Koutsoukos and Alonso's PACMMOD paper measured all three strategies on an A100, introduced dense group ids for hash group-by and a partition-based group-by, and gave cost models and a decision tree ([arXiv 2312.00720](https://arxiv.org/html/2312.00720v2)).
- **Runtime choice (2026).** The same group's Eiger library estimates group cardinality with HyperLogLog++ and picks the algorithm per query ([Eiger](https://arxiv.org/pdf/2607.04489)).

## ***How It Works***
---
*The hash path with block-level pre-aggregation is the workhorse; the sort and partition paths cover what it can't. Around them sit the details that decide real performance: skew, table sizing, aggregates without native atomics, and determinism.*

### Hash Group-By with Shared-Memory Pre-Aggregation

The core idea is **privatization**: each block keeps its own small table of accumulators in shared memory, folds its rows into it with cheap shared-memory atomics, then flushes one update per distinct key to the global result. The simplest version is when keys are already dense integers $0..K-1$ (dictionary codes, bin numbers, expert ids):

```cuda
template <int K>
__global__ void groupby_sum_dense(const int* key, const float* val,
                                  float* out, int n) {
  __shared__ float acc[K];                                   // 1
  for (int g = threadIdx.x; g < K; g += blockDim.x) acc[g] = 0.f;
  __syncthreads();                                           // 2
  for (int i = blockIdx.x * blockDim.x + threadIdx.x; i < n;
       i += gridDim.x * blockDim.x)
    atomicAdd(&acc[key[i]], val[i]);                         // 3
  __syncthreads();                                           // 4
  for (int g = threadIdx.x; g < K; g += blockDim.x)
    if (acc[g] != 0.f) atomicAdd(&out[g], acc[g]);           // 5
}
```

1. Each block gets a private array of $K$ float accumulators in shared memory, zeroed by its threads.
2. Wait until every accumulator is zero before anyone adds to it.
3. A grid-stride loop reads each row once, coalesced ([[Memory Coalescing]]), and adds its value to its group's slot with a shared-memory atomic. Collisions only happen between threads of the same block.
4. Wait until the block has folded in all its rows.
5. Each thread flushes some groups to global memory: at most $K$ global atomics per block instead of one per row. Skipping zero slots saves atomics for groups the block never saw.

For arbitrary keys (64-bit ids, strings, several columns) the dense array becomes a small hash table in shared memory, and the flush first needs a global key-to-slot mapping. Wu et al.'s optimized hash group-by does exactly that: it first gives each tuple a **dense group id** via a global hash table, so the aggregates can live in dense arrays; when those arrays fit in shared memory, each block aggregates locally and merges, otherwise it falls back to global memory. That gave up to 19.4× over cuDF 23.12's hash group-by and beat it up to $2^{14}$ groups ([Wu et al.](https://arxiv.org/html/2312.00720v2)).

**How many groups fit?** With $S$ bytes of shared memory per block and $A$ aggregates of $s$ bytes each, a dense table holds at most

$$K_{\max} = \frac{S}{A \cdot s}$$

groups. In words: shared memory divided by the bytes one group's accumulators take. On an H100, with 228 KB of shared memory per SM given to one block and a `SUM(double)` plus an 8-byte `COUNT` (16 bytes per group), that is $228 \times 1024 / 16 = 14{,}592$ groups. A hash table needs the keys too and runs at about half full, so with a 4-byte key per slot it is closer to $228 \times 1024 / 40 \approx 5{,}800$ (this note's arithmetic). Using all of shared memory also means one block per SM, which hurts [[Occupancy and Latency Hiding|latency hiding]]. That is the same order as the measured crossover where pre-aggregation stops winning ($2^{14}$ groups in Wu et al. and Eiger).

```mermaid
flowchart LR
    A["Rows: key, value<br/>(coalesced reads)"] --> B["Warp: group equal keys<br/>(optional)"]
    B --> C["Block: shared-memory<br/>table, shared atomics"]
    C -->|"fits"| D["Flush: one global atomic<br/>per key per block"]
    C -->|"too many keys<br/>in this block"| E["Fallback: global table,<br/>one atomic per row"]
    D --> F["Global result"]
    E --> F
```

### Worked Example - When Pre-Aggregation Stops Paying

Take $N = 2^{28}$ rows (268 million) with keys spread uniformly over $K$ groups, and blocks that each process $R = 4096$ rows, so $B = 2^{16} = 65{,}536$ blocks. The number of global atomics after pre-aggregation is $B$ times the number of distinct keys a block sees. For uniform keys that expected count is

$$E[\text{distinct per block}] = K\left(1 - \left(1 - \tfrac{1}{K}\right)^{R}\right).$$

In words: each of the $K$ groups is missed by all $R$ rows with probability $(1 - 1/K)^R$; one minus that is the chance the block sees it.

| $K$ | Distinct keys per block | Global atomics | Reduction vs one per row |
|---|---|---|---|
| 16 | 16 | 1,048,576 | 256× |
| $2^{14} = 16{,}384$ | about 3,624 | about 237 million | about 1.13× |

(This note's arithmetic.) With 16 groups, pre-aggregation removes 255 of every 256 global atomics. With 16,384 groups, almost every row in a 4,096-row block has a key the block hasn't seen yet, so the block-local table saves almost nothing and only adds work. That is why the shared-memory path is a *low-cardinality* optimization, and why giving each block more rows (a persistent grid, [[Persistent Kernels and Stream-K]]) raises the cardinality at which it still pays.

### Inside libcudf's Single-Pass Hash Path

A May 2026 walk-through of RAPIDS v26.02 on a GB10 (DGX Spark) traced `GROUP BY o_orderstatus` with `SUM(o_totalprice)` over 100M TPC-H rows (3 groups) kernel by kernel ([libcudf deep dive](https://jazracherif.github.io/database/gpu/nvidia/rapids/libcudf/2026/05/13/libcudf-technical-deep-dive.html)):

| Phase | What runs | Notes |
|---|---|---|
| 1. Init | Fill every slot of a global `cuco::static_set` with a sentinel | Table stores `int32` **row indices**, not keys; capacity $2N$ (worst case: every key distinct), load factor 0.5, linear probing |
| 2. Mapping | `mapping_indices_kernel`: probe a 128-slot shared-memory set per block to give each new key a block-local rank 0 to 127; for each new key, `insert_and_find` in the global set, where CAS elects one representative row per key | If any block sees more than 128 distinct keys, a flag switches to `run_aggs_by_global_mem_kernel` |
| 3. Remap | `retrieve_all` compacts the global set; a scatter maps representative rows to dense output ids $0..K-1$ | Costs a scan of all $2N$ slots even when $K = 3$ |
| 4. Aggregate | `single_pass_shmem_aggs_kernel`: shared-memory atomic adds per row, `block.sync()`, then one global atomic add per distinct key per block | "at most one atomic add per distinct key per block, not one per row" |
| 5. Keys | Gather output keys by the representative row ids; string keys use a prefix scan over offsets first | |

Two design choices stand out. Storing **row indices** in the table means one table works for any key type, at the price of hashing and comparing through a row comparator that reads the key columns. And sizing for the **worst case** avoids a cardinality estimate but costs a full table initialization and scan, which dominated this low-cardinality query.

### Worked Example - The Cost of a Worst-Case Table

On the GB10, the 100M-row table has $2 \times 10^8$ four-byte slots, 800 MB. At the platform's quoted 273 to 301 GB/s, just writing it takes $800 / 301 \approx 2.7$ ms to $800 / 273 \approx 2.9$ ms; the measured initialization was 4.1 ms, about 23.5% of all group-by kernel time, and the later scan another 3.4 ms ([deep dive](https://jazracherif.github.io/database/gpu/nvidia/rapids/libcudf/2026/05/13/libcudf-technical-deep-dive.html)).

Scale it to an H100 SXM (3.35 TB/s) with $2^{28}$ rows of a 4-byte key and 4-byte value. Reading the input is $2^{28} \times 8$ bytes $= 2.15$ GB, about 0.64 ms at full bandwidth. A $2N$ table of 4-byte slots is the same 2.15 GB, so initializing it and scanning it once cost about 0.64 ms each (this note's arithmetic). For 3 groups the table work is twice the input read, though a table for 3 groups needs only a few bytes. This is the headroom Eiger goes after by sizing the table from a cardinality estimate ([Eiger](https://arxiv.org/pdf/2607.04489)).

### Skewed Keys and Warp-Level Pre-Aggregation

Skew means a few keys hold most rows (a "heavy hitter", or Zipf-distributed keys). Then even shared-memory atomics serialize, because the lanes of a warp all hit one address ($e$ near 32 in Dong and Pai's model). Measured effects ([Wu et al.](https://arxiv.org/html/2312.00720v2)):

- **Sort-based** variants stayed stable under skew; the GFUR one even improved, because gathers concentrate on few cache lines.
- **Hash** with dense ids stayed robust at $2^{12}$ groups but degraded under high skew at $2^{16}$ groups from global-memory contention.
- **Partition-based** dropped substantially as skew grew, because a few huge partitions overload a few blocks while the rest idle ([[Work Stealing and Dynamic Load Balancing]]).

The GPU-specific fix is to combine equal keys **inside the warp** before any atomic. Cooperative Groups' `labeled_partition` "divides parent group into one-dimensional subgroups based on a conditional label, which can be any integral type" ([CUDA Programming Guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/cooperative-groups.html)), which does at the level of groups what `__match_any_sync` does with lane masks. A sketch for an integer `COUNT`/`SUM` with dense keys:

```cuda
namespace cg = cooperative_groups;
auto warp  = cg::tiled_partition<32>(cg::this_thread_block());
auto peers = cg::labeled_partition(warp, k);            // 1
int  total = cg::reduce(peers, v, cg::plus<int>());     // 2
if (peers.thread_rank() == 0)
  atomicAdd(&acc[k], total);                            // 3
```

1. Split the warp into groups of lanes that hold the same key `k` (all 32 lanes in a heavy-hitter warp, many groups of one for uniform keys).
2. Sum the values inside each group. The guide notes `reduce` is hardware-accelerated on compute capability 8.0+ for 4-byte types, with a software fallback elsewhere.
3. One lane per distinct key issues the atomic: a heavy-hitter warp does 1 atomic instead of 32.

The catch: partitioning by label costs instructions on every warp, and with uniform, high-cardinality keys almost every group has one lane, so it is pure overhead. It pays only when collisions are common, which a kernel can check cheaply (for example by the size of the first group it forms) or a planner can predict from a sample.

On CPUs the same trade-off holds: Xue and Marcus found thread-local pre-aggregation works well at low cardinality and under skew, while atomic updates to one global table work well without heavy skew but degrade with heavy hitters ([arXiv 2505.04153](https://arxiv.org/pdf/2505.04153)).

### Sort Then Segmented Reduce

When the aggregate needs the group's values together (median, quantiles, `collect_list`, string concat), when output must be ordered, or when the keys arrive sorted, the group-by becomes: sort, find run boundaries, reduce each run.

```cpp
thrust::sort_by_key(thrust::device, keys, keys + n, vals);     // 1
auto ends = thrust::reduce_by_key(thrust::device,
                                  keys, keys + n, vals,        // 2
                                  out_keys, out_vals);
int num_groups = ends.first - out_keys;                        // 3
```

1. Sort the keys and carry the values along (GFTR in Wu et al.'s terms). Under the hood this is a [[Sorting and Hashing on GPUs|radix sort]] with one pass per digit.
2. `reduce_by_key` scans the sorted keys, marks where a run of equal keys ends, and sums each run: a segmented reduction ([[Segmented Reductions and Sorts on GPUs]]).
3. The returned end iterators say how many distinct keys there were.

libcudf's sort path does this with a `sort_groupby_helper` that sorts keys, computes and caches group offsets, and runs segmented reductions; it handles every type and aggregate, including nested types, and is reused when keys are pre-sorted or a sort is already cached ([DeepWiki](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)). Two refinements from Wu et al.: **dictionary encoding** of keys shrinks them to $\lceil \log_2 g \rceil$ bits so the radix sort needs fewer passes (their experiments measured up to 28% for 4-byte and 65% for 8-byte keys over the non-encoded sort; the paper's introduction states the technique's gain as up to 2.63×), and GFTR so the final reduction reads payloads in order.

The sort costs the same whether there are 3 groups or 300 million, which is why it loses at low cardinality and wins on robustness: no contention, no table to size, stable under skew.

### Partitioned Group-By for High Cardinality

Once groups number in the millions, no per-block table helps and a global table spills out of L2, so every update is a DRAM round trip. Partitioning restores locality: radix-partition rows (keys and payloads) by a hash of the key into enough partitions that each fits in shared memory, then let one block aggregate each partition with a shared-memory hash table. Wu et al.'s version inserts a partition's keys first so it knows the group count, then uses a block-wide reduction for one group, shared-memory aggregation for few, or global memory otherwise. Moving payloads with the keys (PGB-TR) was up to 2.2× faster than gathering them later, and partitioning beat the hash group-by above $2^{18}$ groups on the A100 ([Wu et al.](https://arxiv.org/html/2312.00720v2)). Eiger hashes keys before partitioning so partitions come out even ([Eiger](https://arxiv.org/pdf/2607.04489)).

The same shape scales out: a multi-GPU group-by shuffles rows so each key lands on one GPU ([[Distributed GPU Shuffles]]), which is a partition step across GPUs, and engines that run out of memory spill partitions ([[Out-of-Core GPU Query Processing and Spilling]]).

### Aggregates Atomics Can't Do Directly

**Float min and max.** CUDA's C++ `atomicMin`/`atomicMax` come only in integer forms. One trick reinterprets the float's bits as an integer, choosing signed or unsigned comparison from the sign of the new value ([icyveins7](https://icyveins7.github.io/ghpage-blog/blog/atomicminfloat-overloading-integer-only-atomics-CUDA)):

```cuda
__device__ void atomicMinFloat(float* addr, float v) {
  if (!signbit(v)) atomicMin((int*)addr, __float_as_int(v));       // 1
  else             atomicMax((unsigned*)addr, __float_as_uint(v)); // 2
}
```

1. For $v \ge 0$, positive floats order exactly like their bit patterns read as signed ints, and any negative float already stored reads as a negative int, so a signed integer min gives the right answer.
2. For negative $v$, a more negative float has a larger bit pattern read as unsigned, and any non-negative stored value reads as a smaller unsigned, so an unsigned integer *max* gives the float min.

`signbit` rather than `v >= 0` puts $-0.0$ in the right branch. The slot must start at $+\infty$, and NaN inputs need separate handling. Types with no matching integer atomic (16-byte decimals, packed (value, row) pairs for `ARGMIN`) fall back to an `atomicCAS` loop: read, compute, try to swap, retry on failure. CAS loops degrade badly under contention, which is another reason heavy-hitter keys hurt.

**Variance.** A hash path that only has atomic adds can carry `COUNT`, `SUM` and `SUM_OF_SQUARES` and compute $M_2 = \sum x^2 - (\sum x)^2 / n$ at the end, but that formula cancels catastrophically when the mean is large compared with the spread. The stable alternative keeps $(n, \bar{x}, M_2)$ per partial and merges two partials $A$ and $B$ with Chan et al.'s rule ([Wikipedia](https://www.Wikipedia.org/wiki/Algorithms_for_calculating_variance)):

$$\delta = \bar{x}_B - \bar{x}_A,\quad n = n_A + n_B,\quad \bar{x} = \bar{x}_A + \delta\frac{n_B}{n},\quad M_2 = M_{2,A} + M_{2,B} + \delta^2\frac{n_A n_B}{n}.$$

In words: the combined spread is both groups' own spread plus a term for how far apart their means are. All three fields change together, which no single atomic can do, so the stable merge happens in a block-level tree or a sort-based segmented pass, not with per-row atomics. Worked example: partial $A$ has $n_A = 2$ values $\{1, 3\}$ ($\bar{x}_A = 2$, $M_{2,A} = 2$), partial $B$ has $\{5, 7\}$ ($\bar{x}_B = 6$, $M_{2,B} = 2$). Then $\delta = 4$, $n = 4$, $\bar{x} = 4$, $M_2 = 2 + 2 + 16 \cdot 4/4 = 20$, which matches $\sum (x - 4)^2 = 9 + 1 + 1 + 9 = 20$. libcudf lists `M2`, `VARIANCE` and `STD` as compound aggregates on its hash path ([DeepWiki](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)); which formula it uses there was not confirmed for this note.

### Determinism of Floating-Point Aggregates

Float addition is not associative, so a float `SUM` or `MEAN` computed with atomics depends on the order in which threads happen to arrive ([[Reproducible Floating-Point Summation]], [[Deterministic and Batch-Invariant Kernels]]). What is and isn't stable:

| Part of the result | Hash with atomics | Sort + fixed segmented reduce |
|---|---|---|
| Integer `SUM`, `COUNT`, `MIN`, `MAX`, float `MIN`/`MAX` | Same every run | Same every run |
| Float `SUM` / `MEAN` / `VAR` | Can differ in the last bits run to run | Same run to run on one GPU |
| Order of output groups | Depends on which threads won CAS races; cuDF promises no order with `sort=False` | Sorted by key |
| `ARGMIN` ties, "first" row | Whichever thread won | Defined by sort stability |

Ways to make a hash group-by deterministic:

- **Sort after hashing.** Use the hash table only to assign group ids, then sort rows by group id and run a fixed segmented reduction. CUB's `DeviceSegmentedReduce` defaults to `run_to_run` determinism, though it does not offer `gpu_to_gpu` ([CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html)).
- **Make the accumulator exact.** Integer or fixed-point accumulators, or a reproducible accumulator that bins by exponent, make addition order-independent, so atomics become safe. CCCL's `gpu_to_gpu` reduce uses such a Reproducible Floating-point Accumulator with three exponent bins by default and costs 20% to 30% more time on large inputs ([NVIDIA, Mar 2026](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl)).
- **Sort the output keys** at the end, which fixes order but not the last bits of float sums.

Frameworks expose this as a switch: with `torch.use_deterministic_algorithms(True)`, PyTorch 2.15 lists `index_add` and `scatter_add_` on CUDA as deterministic, and `histc` and weighted `bincount` on CUDA as throwing an error ([PyTorch docs](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)). The same page lists `scatter_reduce` both as deterministic for `sum`/`mean` and as throwing on CUDA, so check it before relying on it.

### Choosing at Runtime

```mermaid
flowchart TD
    A["Group-by request"] --> B{"Every aggregate<br/>has an atomic form?"}
    B -->|no| S["Sort + segmented reduce"]
    B -->|yes| C{"Output must be sorted,<br/>or keys pre-sorted?"}
    C -->|yes| S
    C -->|no| D{"Estimated groups<br/>(HyperLogLog++)"}
    D -->|"up to ~2^14"| H["Hash with shared-memory<br/>pre-aggregation"]
    D -->|"~2^14 to ~2^20"| M["Hash on global table,<br/>or sort (measure)"]
    D -->|"above ~2^20"| P["Partition, then<br/>shared-memory hash"]
```

libcudf implements the top of this tree: it uses sort if a sort helper is already cached or the keys are pre-sorted, hash if every request can use the hash path, and sort otherwise ([DeepWiki](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)). Wu et al.'s decision tree adds the cardinality branches, and Eiger automates them: building a HyperLogLog++ sketch of $2^{28}$ keys took about 1 ms on a GH200, and the "Auto" mode "almost always" found the best algorithm including that cost ([Eiger](https://arxiv.org/pdf/2607.04489)). The thresholds in the diagram are Eiger's 4-byte-key crossovers; for 8-byte keys on the A100, hash stayed best up to $2^{18}$ groups.

## ***Where It Is Now***
---
*As of December 2026: libcudf ships one hash path with a 128-key shared-memory fast path and a sort fallback, a streaming group-by is in its nightly headers, and research libraries have shown about 2× on whole TPC-H by choosing the algorithm per query.*

**Production libraries**

- **cuDF 26.12.0** was released December 10, 2026 ([PyPI](https://pypi.org/project/cudf-cu13/)). In Python, `groupby` defaults to `sort=False` for speed and "does not guarantee any particular group order"; `sort=True` gives pandas-like output "with some performance penalty" ([cuDF docs](https://docs.nvidia.com/cudf/latest/cudf/groupby/)).
- **libcudf internals.** Hash is chosen when every aggregate is hash-compatible, the value type supports atomics and no value column is nested; otherwise sort ([DeepWiki](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation)). As of v26.02 the hash path pre-aggregates in a 128-key shared-memory set per block and sizes its global table for $2N$ row indices ([deep dive, May 2026](https://jazracherif.github.io/database/gpu/nvidia/rapids/libcudf/2026/05/13/libcudf-technical-deep-dive.html)).
- **Streaming group-by.** libcudf's nightly `groupby.hpp` declares a `streaming_groupby` class, a "Stateful streaming groupby that accumulates partial aggregates across batches", with `aggregate`, `merge` and `finalize` methods, a `max_distinct_keys` constructor argument and an `is_streaming_groupby_supported(type, kind)` check ([libcudf nightly](https://docs.rapids.ai/api/libcudf/nightly/groupby_8hpp_source)). This is the partial-then-merge structure of this note, exposed across chunks for larger-than-memory data. Which aggregates it supports was not listed on the page.
- **Correctness work continues.** cuDF 26.08's changelog includes a fix for "incorrect DECIMAL128 groupby sums on Blackwell with CUDA 13.0" (#23229) and adds `SUM_OVERFLOW` to the sort group-by (#22832) ([release notes](https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00)). Wide types are exactly the ones that need CAS loops or multi-word atomics.
- **Multi-GPU dataframes.** Polars' GPU streaming engine (Aug 2026) routes high-cardinality group-bys through a RapidsMPF all-to-all shuffle so matching keys meet on one GPU ([Polars](https://pola.rs/posts/gpu-streaming-backend)); see [[Distributed GPU Shuffles]].
- **Determinism controls.** CCCL 3.1 added determinism levels (`not_guaranteed`, `run_to_run`, `gpu_to_gpu`) to CUB's single-phase reduce API ([NVIDIA, Mar 2026](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl)); the support matrix covers `DeviceReduce`, `DeviceScan` and `DeviceSegmentedReduce` and says the list is "expanding over time" ([CUB](https://nvidia.github.io/cccl/unstable/cub/determinism.html)). No by-key or histogram entry was listed.

**Research**

- **Eiger** (Wu, Kabić, Hepkema, Mageirakos, Kozyrakis, Alonso, Jul 2026): adaptive hash/sort/partition group-by and joins. Against cuDF on a GH200, TPC-H total runtime was 1.7× faster at SF10 and 1.8× at SF30 and SF100; Q16, where Eiger hashes a count-distinct that cuDF does with a merge sort, was 3.3× to 6.1× faster ([arXiv 2607.04489](https://arxiv.org/pdf/2607.04489)). Some of the total comes from joins and expressions, not group-by alone.
- **The 2025 map** (Wu, Koutsoukos, Alonso, PACMMOD): up to 19.4× from dense-id hash group-by and a partition-based group-by for $> 2^{18}$ groups ([arXiv 2312.00720](https://arxiv.org/html/2312.00720v2)).
- **CPU contrast** (Xue & Marcus, Sep 2025): on 48-core CPUs a well-built global hash table matched or beat partitioned aggregation, with thread-local pre-aggregation 1.78× faster at low cardinality ([arXiv 2505.04153](https://arxiv.org/pdf/2505.04153)). GPUs mirror the pattern: privatize when groups are few, share one table when they are many.

## ***Trade-offs & Open Problems***
---
*Every choice here trades contention against locality or speed against reproducibility, and the right one depends on a number (the group count) you don't know until you've looked at the data.*

- **You need the cardinality before you can pick.** A HyperLogLog++ sketch costs about 1 ms for $2^{28}$ keys ([Eiger](https://arxiv.org/pdf/2607.04489)); a wrong guess can cost far more. Skew, which also changes the answer, is not captured by a distinct count.
- **Worst-case tables waste bandwidth; estimated tables can overflow.** libcudf's $2N$ table needs no estimate but made initialization and scanning dominate a 3-group query; a smaller table needs a resize or fallback path when the estimate is low ([[Sorting and Hashing on GPUs]] covers resizable tables).
- **Shared memory caps the fast path.** About $10^4$ groups at best per block on an H100 (this note's arithmetic). [[Thread Block Clusters and Distributed Shared Memory|Distributed shared memory]] could in principle spread one table over a cluster's SMs; none of the sources read here measured that for group-by.
- **Speed, skew-robustness and determinism rarely come together.** Hash with float atomics is fastest at low $K$ but nondeterministic; sort is deterministic and skew-proof but pays a full sort; exact accumulators restore determinism at a cost (20% to 30% for CCCL's `gpu_to_gpu` reduce).
- **Compound aggregates hide numerics.** Variance from sums of squares is fast with atomics and numerically fragile; the stable merge needs a tree or a sort ([[Rounding-Error Analysis for GPU Kernels]]).
- **Tuning doesn't travel.** Rosenfeld et al. saw up to 21× between a configuration tuned on one GPU and the best on another ([DaMoN 2019](https://www-live.dfki.de/fileadmin/user_upload/import/10514_a8-Rosenfeld.pdf)); thresholds like "128 keys per block" or "$2^{14}$ groups" are per-GPU, per-key-width facts, not constants.
- **String and multi-column keys.** Hashing and comparing through row comparators is slow; dictionary encoding turns them into small integers so the dense or radix paths apply ([[GPU String Processing]], [[GPU-Native Columnar Encodings]]).

## ***Resources***
---
*Start with Wu et al. for the algorithm map and the libcudf deep dive for what a production kernel actually does; the atomics papers explain the contention numbers.*

**Papers**
- [Efficiently Processing Joins and Grouped Aggregations on GPUs](https://arxiv.org/html/2312.00720v2): Wu, Koutsoukos, Alonso, PACMMOD 2025. Hash, sort and partition group-by on an A100; GFUR vs GFTR; skew; decision tree.
- [Eiger: An Efficient Library for GPU-based Data Analytics](https://arxiv.org/pdf/2607.04489): Wu et al., Jul 2026. HyperLogLog++-driven algorithm choice and crossovers on A100 and GH200.
- [Novel insights on atomic synchronization for sort-based group-by on GPUs](https://link.springer.com/content/pdf/10.1007/s10619-023-07424-2.pdf): Gurumurthy, Broneske, Schäler, Pionteck, Saake, DAPD 2023. Atomic costs across four GPU generations.
- [Performance Analysis and Automatic Tuning of Hash Aggregation on GPUs](https://www-live.dfki.de/fileadmin/user_upload/import/10514_a8-Rosenfeld.pdf): Rosenfeld, Breß, Zeuch, Rabl, Markl, DaMoN 2019. Shared vs per-thread vs per-work-group tables on six GPUs.
- [Modeling Utilization to Identify Shared-memory Atomic Bottlenecks](https://arxiv.org/pdf/2503.17893): Dong & Pai, Mar 2025. Why same-address shared atomics saturate.
- [Global Hash Tables Strike Back!](https://arxiv.org/pdf/2505.04153): Xue & Marcus, 2025. The CPU version of the same trade-offs.

**Production code and docs**
- [Inside RAPIDS libcudf: a deep dive into a simple GroupBy aggregation](https://jazracherif.github.io/database/gpu/nvidia/rapids/libcudf/2026/05/13/libcudf-technical-deep-dive.html): May 2026. Kernel-by-kernel trace on a GB10.
- [libcudf groupby and aggregation (DeepWiki)](https://deepwiki.com/rapidsai/cudf/3.2-groupby-and-aggregation): hash vs sort dispatch and the hash-compatible aggregate list, with source line references.
- [libcudf groupby.hpp (nightly)](https://docs.rapids.ai/api/libcudf/nightly/groupby_8hpp_source): includes `streaming_groupby`.
- [cuDF groupby user guide](https://docs.nvidia.com/cudf/latest/cudf/groupby/): supported aggregations and the `sort=False` ordering caveat.
- [CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html) and [Controlling Floating-Point Determinism in NVIDIA CCCL](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl).

**Techniques**
- [CUDA Pro Tip: Optimized Filtering with Warp-Aggregated Atomics](https://developer.nvidia.com/blog/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/): Adinets, NVIDIA.
- [GPU Pro Tip: Fast Histograms Using Shared Atomics on Maxwell](https://developer.nvidia.com/blog/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell): Sakharnykh, NVIDIA, 2015. Privatized two-phase histograms.
- [Using CUDA Warp-Level Primitives](https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/): `__match_any_sync` and friends.
- [Algorithms for calculating variance](https://www.Wikipedia.org/wiki/Algorithms_for_calculating_variance): Chan et al.'s parallel merge.

## ***Related Notes***
---
*Group-by sits on top of hashing, sorting and segmented reduction, and underneath dataframes, query engines and several deep learning scatter ops.*

- [[GPU Databases and Dataframes]] — The engines that call these kernels, and the join side of the same study.
- [[Sorting and Hashing on GPUs]] — cuCollections tables, probing, load factors and radix sort.
- [[Segmented Reductions and Sorts on GPUs]] — The reduce step of sort-based group-by.
- [[Merge Path Partitioning]] — Load-balanced reduce-by-key and merges over sorted runs.
- [[Register Sorting Networks and Small Sorts]] — Sorting small groups in registers.
- [[Parallel Reduction and Scan]] — Block and warp reductions behind every merge.
- [[CUDA Memory Model and Atomics]] — Atomic semantics, CAS loops and scopes.
- [[Shared Memory and Bank Conflicts]] — Where per-block tables live.
- [[Warp Divergence and Warp-Level Primitives]] — `__match_any_sync`, ballots and shuffles.
- [[Cooperative Groups]] — `labeled_partition` and group reductions.
- [[Reproducible Floating-Point Summation]] — Exact and binned accumulators.
- [[Deterministic and Batch-Invariant Kernels]] — Why atomic float sums break reproducibility.
- [[Deterministic Control Flow from Floating-Point Reductions]] — When aggregate bits change downstream decisions.
- [[Query Compilation and JIT on GPUs]] — Fused pipelines with shared-memory pre-aggregation.
- [[Distributed GPU Shuffles]] — Partitioning a group-by across GPUs.
- [[Out-of-Core GPU Query Processing and Spilling]] — Partitioned group-by when state doesn't fit.
- [[GPU String Processing]] — String keys and dictionary encoding.
- [[GPU-Native Columnar Encodings]] — Dictionary codes as dense group ids.
- [[GNN Message-Passing Kernels]] — Scatter-add aggregation over graph edges.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Counting-sort dispatch and atomic combine by expert.
- [[Work Stealing and Dynamic Load Balancing]] — Fixing skewed partitions.
- [[Persistent Kernels and Stream-K]] — More rows per block makes pre-aggregation pay.
- [[Thread Block Clusters and Distributed Shared Memory]] — Larger on-chip tables across a cluster.
- [[Rounding-Error Analysis for GPU Kernels]] — Error bounds for float aggregates.
- [[Mixture of Experts]] — Token routing as a group-by on expert id.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Deterministic scatter-adds by coloring, gather or sorting when the key pattern is fixed.
- [[Contact Matrix Assembly on GPUs]] — The same group-and-sum problem with matrix blocks as values and last step's keys as a hint.
- [[Vector Atomics and Multi-Float Reductions]] — Updating several adjacent accumulators, such as a sum and a count in FP32, with one atomic.
