---
tags:
  - gpu-programming
  - kernels
  - sparse
  - linear-algebra
  - triangular-solve
  - sptrsv
  - synchronization
aliases:
  - SpTRSV
  - SpTRSV Kernels
  - Sparse Triangular Solve
  - SpSV and SpSM
  - Sync-free SpTRSV
status: complete
sources:
  - https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf
  - https://ftp.math.utah.edu/pub/tex/bib/idx/ijhsc/1/z/73-96.html
  - https://www.ssslab.cn/assets/papers/2016-liu-sptrsv.pdf
  - https://github.com/bhSPARSE/Benchmark_SpTRSV_using_CSC
  - https://www.pnnl.gov/publications/fast-synchronization-free-algorithms-parallel-sparse-triangular-solves-multiple-right
  - https://www.osti.gov/pages/biblio/1398070
  - https://ar5iv.arxiv.org/html/1710.04985
  - https://johnwickerson.github.io/papers/solving_HiPC.pdf
  - https://synergy.cs.vt.edu/pubs/papers/helal-sparse-solvers-pact19.pdf
  - https://www.ssslab.cn/assets/papers/2020-su-capellinisptrsv.pdf
  - https://github.com/JiyaSu/CapelliniSpTRSV
  - https://www.ssslab.cn/assets/papers/2020-lu-sptrsv.pdf
  - https://unpaywall.org/10.1007%2FS42514-023-00151-1
  - https://api.openalex.org/works/doi:10.1145%2F3674911
  - https://arxiv.org/pdf/2103.11991.pdf
  - https://sandia.gov/ccr/publications/details/performance-portable-supernode-based-sparse-triangular-solver-for-manycore-2020-08-17
  - https://arxiv.org/pdf/2012.06959
  - https://CRD.lbl.gov/assets/Uploads/SC23_3DSpTRSV_final.pdf
  - https://www.osti.gov/biblio/2438981
  - https://arxiv.org/html/2508.04917v1
  - https://ar5iv.arxiv.org/html/2103.11445
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support
  - https://rocm.docs.amd.com/projects/HIPIFY/en/latest/_sources/reference/tables/CUSPARSE_API_supported_by_ROC.md
  - https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spsv.html
  - https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html
  - https://arxiv.org/pdf/2611.00552
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://arxiv.org/html/2406.10511v3
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Dependency Graph|The Dependency Graph]]
    - [[#Worked Example - Levels vs Counters on Eight Rows|Worked Example - Levels vs Counters on Eight Rows]]
    - [[#What Limits the Speed|What Limits the Speed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Level Scheduling and Chained Small Levels|Level Scheduling and Chained Small Levels]]
    - [[#Synchronization-Free Solves - In-Degree Counters|Synchronization-Free Solves - In-Degree Counters]]
    - [[#A Sync-Free CSR Kernel, Line by Line|A Sync-Free CSR Kernel, Line by Line]]
    - [[#Thread, Warp or Block per Row|Thread, Warp or Block per Row]]
    - [[#Blocked, Recursive and Tiled SpTRSV|Blocked, Recursive and Tiled SpTRSV]]
    - [[#Supernodal SpTRSV|Supernodal SpTRSV]]
    - [[#Multiple Right-Hand Sides - SpSM|Multiple Right-Hand Sides - SpSM]]
    - [[#Multi-GPU SpTRSV|Multi-GPU SpTRSV]]
    - [[#Vendor Libraries - cuSPARSE SpSV and rocSPARSE|Vendor Libraries - cuSPARSE SpSV and rocSPARSE]]
    - [[#Choosing a Kernel|Choosing a Kernel]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A sparse triangular solve (SpTRSV) computes $x$ from $Lx = b$ one row after another in principle, and every GPU kernel for it is a way of running independent rows at once while paying as little as possible to wait for the dependent ones. The exact solve is latency-bound, not bandwidth-bound, and the best kernel depends on the shape of the matrix's dependency graph.*

- **What it is.** Forward substitution $x_i = (b_i - \sum_{j<i} l_{ij} x_j)/l_{ii}$ on a sparse lower-triangular $L$ (backward substitution for upper $U$). It is the apply step of every ILU/IC preconditioner ([[Incomplete Factorization Preconditioners on GPUs]]) and the solve phase of sparse direct solvers.
- **Why it's hard.** Row $i$ cannot finish before every row it references. The rows form a directed acyclic graph (DAG); its depth sets a floor on time no matter how many threads there are, and its width sets how much of the GPU each step can use.
- **Two classic kernels.** **Level scheduling** groups rows into levels and puts a barrier between levels (cuSPARSE's original design, [Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)). **Synchronization-free** solves give each row an in-degree counter that its predecessors decrement with atomics, so rows start the moment their inputs are ready and there are no global barriers ([Liu et al., Euro-Par 2016](https://www.ssslab.cn/assets/papers/2016-liu-sptrsv.pdf)); its preprocessing was 43.7x faster than cuSPARSE's analysis on average.
- **Refinements.** Match the work unit to the matrix (thread per row: CapelliniSpTRSV, 4.74x over cuSPARSE on average on 245 high-parallelism matrices), cut the matrix into triangular and square blocks so most work becomes SpMV (recursive block: 4.72x over cuSPARSE on 159 large matrices), group columns into dense supernodes, solve many right-hand sides at once (`SpSM`), or let an autotuner pick (AG-SpTRSV, 2.12x to 3.99x geomean).
- **Where it is now (Dec 2026).** CUDA 13.5 (Nov 4, 2026) added cuSPARSE `SpSV` ALG2, "2.7x faster solve performance than ALG1, measured by geometric mean", with a 2.79x faster analysis and less memory; NVIDIA has not said how it works ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)). Multi-GPU SpTRSV now uses GPU-initiated communication (NVSHMEM) and scales to 256 GPUs in SuperLU_DIST ([SC23](https://CRD.lbl.gov/assets/Uploads/SC23_3DSpTRSV_final.pdf)).

## ***The Problem***
---
*A triangular solve has the same bytes and flops as an SpMV with the same matrix, yet it routinely runs many times slower, because its rows must wait for one another. When it sits inside a Krylov loop, that gap is paid every iteration.*

Where SpTRSV runs:

| Caller | How often | What matters | Vault note |
|---|---|---|---|
| ILU / IC preconditioner apply | Two solves per Krylov iteration, hundreds of iterations | Solve time; analysis is amortized | [[Incomplete Factorization Preconditioners on GPUs]], [[Krylov Solvers on GPUs]] |
| Gauss-Seidel and SOR smoothers | Every multigrid smoothing step | Same dependency structure as a triangular solve | [[Algebraic Multigrid on GPUs]], [[HPCG and HPG-MxP Optimization]] |
| Sparse direct solver solve phase | Once per right-hand side after a factorization | Often many right-hand sides; supernodal structure | [[Sparse Linear Algebra on GPUs#Sparse Solvers, cuDSS and AMGX\|cuDSS and direct solvers]] |
| Optimization and control (interior point, MPC) | Every solver step | Small, structured, latency-critical | [[Tridiagonal and Banded Solvers on GPUs]] |

The cost of getting it wrong is concrete. In a BiCGSTAB solve from the OPM Flow reservoir simulator on an AMD MI210, "over 90% of runtime" went to rocSPARSE triangular-solve kernels ([Gondhalekar et al. 2025](https://arxiv.org/html/2508.04917v1)). In Naumov's original cuSPARSE study, the GPU solve beat MKL's single CPU solve on 14 of 17 factors, but with the analysis phase included the GPU was slower than MKL on all 17, by about 2.5x to 13x; the GPU only wins when the analysis is reused across many solves ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)). And the structure of the matrix decides everything: "the parallelism available during the solve phase depends highly on the sparsity pattern of the triangular matrix at hand" (same source).

## ***Foundations***
---
*Draw the matrix as a graph of "who needs whom", and every SpTRSV kernel becomes a way of walking that graph. Its depth and width, not its byte count, predict the run time.*

### The Dependency Graph

Forward substitution for lower-triangular $L$:

$$x_i = \frac{1}{l_{ii}}\Big(b_i - \sum_{j < i,\ l_{ij} \neq 0} l_{ij}\, x_j\Big).$$

Plain reading: to finish row $i$ you need $x_j$ for every nonzero $l_{ij}$ left of the diagonal. Draw an arrow $j \to i$ for each such nonzero. Because arrows only go from lower to higher indices, the graph has no cycles: it is a DAG.

Three numbers describe it:

| Quantity | Meaning | Effect on a GPU |
|---|---|---|
| **Depth** (number of levels) | Length of the longest dependency chain, plus one | Lower bound on sequential steps; each costs a synchronization in level scheduling |
| **Width** (rows per level) | How many rows can run at once at that step | Narrow levels leave most of the GPU idle |
| **Row length** (nonzeros per row) | Work per row | Short rows waste lanes if a whole warp owns a row; long rows unbalance thread-per-row kernels |

The **level** of a row is one more than the highest level among its predecessors (rows with no predecessors are level 0). Computing levels is a topological sort, the same breadth-first traversal as in [[Graph Analytics on GPUs]].

Upper-triangular (backward) solves are the mirror image: walk from the last row up. Solving with the transpose $L^T$ turns a row-oriented (CSR) traversal into a column-oriented (CSC) one, which is why libraries treat transpose solves as a separate case.

### Worked Example - Levels vs Counters on Eight Rows

Take an 8-row lower-triangular $L$ whose off-diagonal nonzeros give these dependencies:

| Row | Needs | Level | In-degree |
|---|---|---|---|
| 0 | none | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 2 | none | 0 | 0 |
| 3 | 1, 2 | 2 | 2 |
| 4 | 2 | 1 | 1 |
| 5 | 3 | 3 | 1 |
| 6 | 4 | 2 | 1 |
| 7 | 5, 6 | 4 | 2 |

```mermaid
flowchart LR
    subgraph L0[Level 0]
        r0((0))
        r2((2))
    end
    subgraph L1[Level 1]
        r1((1))
        r4((4))
    end
    subgraph L2[Level 2]
        r3((3))
        r6((6))
    end
    subgraph L3[Level 3]
        r5((5))
    end
    subgraph L4[Level 4]
        r7((7))
    end
    r0 --> r1
    r1 --> r3
    r2 --> r3
    r2 --> r4
    r4 --> r6
    r3 --> r5
    r5 --> r7
    r6 --> r7
```

**Level scheduling** runs five steps, {0, 2}, {1, 4}, {3, 6}, {5}, {7}, with a barrier after each. Row 6 needs only row 4, but it also waits for row 1, because row 1 is in the same level as row 4. Row 7 is alone in its level, so one thread does the work while the rest of the GPU waits on two barriers for it.

**Synchronization-free** starts every row at once. Rows 0 and 2 have in-degree 0 and finish immediately; each finished row decrements the counters of the rows that need it (row 2 decrements rows 3 and 4). Row 6 starts as soon as row 4's decrement lands, regardless of row 1. The critical path is still 0 → 1 → 3 → 5 → 7, five rows long, so the ideal time is the same five "hops". What changes is the cost of a hop: a flag or counter handed from one SM to another through L2, instead of a grid-wide barrier or a new kernel launch.

The lesson: sync-free does not shorten the critical path; it removes the barrier cost and lets off-path rows overlap. If the DAG is deep and narrow, both methods are bound by the chain; if it is shallow and wide, both do well.

### What Limits the Speed

A simple model of an exact solve with $D$ levels:

$$t \approx \sum_{\ell=1}^{D} \max\big(t_{\text{sync}},\ t_{\text{work}}(\ell)\big),$$

where $t_{\text{sync}}$ is the cost of one level boundary and $t_{\text{work}}(\ell)$ is the bandwidth time for level $\ell$'s rows. Plain reading: every level costs at least one synchronization, and only levels big enough to keep the memory system busy are bandwidth-bound.

Worked numbers on an H100 SXM (3.35 TB/s HBM3, [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), with assumptions labeled as mine:

- **Matrix.** $n = 10^6$ rows, 4 nonzeros per row of $L$ (3 off-diagonal plus diagonal), FP64 values, 32-bit indices. Matrix bytes: $4 \times 10^6 \times 12$ B $+ 4$ MB of row pointers $= 52$ MB. Vector bytes: read $b$, write $x$, $16$ MB, with the $x_j$ gathers served from cache.
- **Bandwidth bound.** $68\ \text{MB} / 3.35\ \text{TB/s} \approx 20\ \mu$s.
- **Latency bound.** Assume 500 levels and $t_{\text{sync}} \approx 2\ \mu$s per level boundary (an illustrative figure for a kernel launch or [[Forward Progress and Inter-Block Synchronization|grid barrier]]): $500 \times 2 = 1{,}000\ \mu$s.

So the solve sits about **50x above** its bandwidth bound, and the same matrix's SpMV (about 20 µs) is the right yardstick for what "fast" would be. This is the gap every technique below tries to close: fewer or cheaper synchronizations (sync-free, chaining, blocking), more work per synchronization (multiple right-hand sides), or fewer levels (reordering, which changes a preconditioner, see [[Incomplete Factorization Preconditioners on GPUs#Exact Route 2 - Reordering and Multicoloring|reordering]]). The ILU note's [[Incomplete Factorization Preconditioners on GPUs#Worked Example - Level Sets on a 3D Poisson Matrix|3D Poisson example]] counts the levels of a real stencil matrix the same way.

## ***How We Got Here***
---
*Level scheduling is a 1980s idea for parallel computers that cuSPARSE carried onto GPUs in 2011. From 2016 the research line removed the barriers (sync-free), then tuned the granularity, then blocked and tiled the matrix; vendors kept the two-phase analysis/solve API throughout.*

```mermaid
timeline
    title Sparse triangular solve on GPUs
    1989 : Anderson and Saad - level scheduling for sparse triangular systems
    2011 : Naumov (NVIDIA) - level sets and chains in cuSPARSE csrsv
    2016 : Liu et al - synchronization-free SpTRSV with in-degree counters
    2017 : Liu et al - sync-free SpTRSM for multiple right-hand sides : Li - self-scheduling in level order
    2019 : Helal et al - adaptive task aggregation on AMD GPUs
    2020 : CapelliniSpTRSV - thread per row : Recursive block SpTRSV : Kokkos Kernels supernodal SpTRSV : NVSHMEM multi-GPU SpTRSV
    2021 : cuSPARSE SpSV and SpSM generic API (CUDA 11.3)
    2023 : TileSpTRSV : SuperLU_DIST 3D GPU SpTRSV scales to 256 GPUs
    2024 : AG-SpTRSV autotuning framework
    2025 : Fine-grained domain decomposition for ILU solves on MI210
    2026 : cuSPARSE SpSV ALG2 in CUDA 13.5
```

- **1989, levels.** Anderson and Saad's "Solving sparse triangular systems on parallel computers" set out level scheduling for the parallel machines of the day ([IJHSC 1, pp. 73-96](https://ftp.math.utah.edu/pub/tex/bib/idx/ijhsc/1/z/73-96.html)).
- **2011, levels on a GPU.** Naumov's NVIDIA report built the analysis/solve split that cuSPARSE still has: an analysis phase finds levels, groups runs of small levels into "chains" run in one kernel, and the solve walks levels in order. It used a C2050 and CUSPARSE 4.0 ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)).
- **2016, no barriers.** Liu, Li, Hogg, Duff and Vinter's sync-free algorithm replaced level sets with per-row counters and cut preprocessing to one atomic pass; it ran on NVIDIA and AMD GPUs ([Euro-Par 2016](https://www.ssslab.cn/assets/papers/2016-liu-sptrsv.pdf), [code](https://github.com/bhSPARSE/Benchmark_SpTRSV_using_CSC)). A 2017 journal version extended it to many right-hand sides ([CCPE 29(21)](https://www.pnnl.gov/publications/fast-synchronization-free-algorithms-parallel-sparse-triangular-solves-multiple-right)), and Ruipeng Li (LLNL) compared level scheduling with "self-scheduling" counters and mapped warps to rows in level order to cut waiting ([arXiv 1710.04985](https://ar5iv.arxiv.org/html/1710.04985)). Picciau et al. took the opposite tack, partitioning the DAG into sub-graphs that fit in local memory ([Imperial College](https://johnwickerson.github.io/papers/solving_HiPC.pdf)).
- **2019 to 2020, granularity and blocking.** Adaptive task aggregation grouped fine-grained row tasks into larger ones on AMD GPUs ([PACT 2019](https://synergy.cs.vt.edu/pubs/papers/helal-sparse-solvers-pact19.pdf)); CapelliniSpTRSV (ICPP 2020) went to one thread per row ([paper](https://www.ssslab.cn/assets/papers/2020-su-capellinisptrsv.pdf)); recursive blocking turned most of the solve into SpMV ([Lu et al. 2020](https://www.ssslab.cn/assets/papers/2020-lu-sptrsv.pdf)); Sandia brought supernodal SpTRSV to GPUs in Kokkos Kernels ([ICPP 2020](https://sandia.gov/ccr/publications/details/performance-portable-supernode-based-sparse-triangular-solver-for-manycore-2020-08-17)); and NVSHMEM made multi-GPU sync-free solves practical ([Xie et al.](https://arxiv.org/pdf/2012.06959)).
- **2021 to 2026, libraries and tuning.** cuSPARSE's generic `SpSV`/`SpSM` appeared in CUDA 11.3 and gained in-place matrix updates in 12.1 and 12.4 ([HIPIFY tables](https://rocm.docs.amd.com/projects/HIPIFY/en/latest/_sources/reference/tables/CUSPARSE_API_supported_by_ROC.md)); TileSpTRSV ([CCF THPC 2023](https://unpaywall.org/10.1007%2FS42514-023-00151-1)) and AG-SpTRSV ([ACM TACO 2024](https://api.openalex.org/works/doi:10.1145%2F3674911)) pushed blocking and autotuning; CUDA 13.5 shipped ALG2.

## ***How It Works***
---
*Every kernel answers three questions: when may a row start (after a barrier, or when its counter hits zero), who computes it (a thread, a warp, a block, a dense tile), and how much analysis is paid up front to make the solve cheap.*

### Level Scheduling and Chained Small Levels

**Analysis.** Find each row's level with a topological sort, then sort rows by level so each level is a contiguous list ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)). Li computes the levels on the GPU with Kahn's algorithm: warps take rows from the current level, decrement their successors' counters and enqueue rows that reach zero; he notes this slows as the number of levels grows, because each level needs a kernel restart and a copy back to the host ([arXiv 1710.04985](https://ar5iv.arxiv.org/html/1710.04985)).

**Solve.** For each level, run all its rows in parallel; a level boundary is a synchronization.

**Chains.** Most real matrices have many small levels. Naumov groups runs of consecutive levels that each fit in one thread block into a **chain**, run as one single-block kernel with `__syncthreads()` between levels; only the boundaries between chains go through the host as a new launch. Big levels run as multi-block kernels, one launch per level. On matrix atmosmodd the ratio of levels to chains was 7.76 for the lower factor but 1.05 for the upper, so chaining helps some factors far more than others ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)).

Plain reading: a block barrier costs far less than a kernel launch, so wherever a level is small enough for one block, keep going inside the block. Today the same idea can be pushed further with [[CUDA Graphs]] (cheaper launches) or a persistent kernel with a grid barrier ([[Cooperative Groups]], [[Persistent Kernels and Stream-K]]).

### Synchronization-Free Solves - In-Degree Counters

Liu et al.'s algorithm ([Euro-Par 2016](https://www.ssslab.cn/assets/papers/2016-liu-sptrsv.pdf)) has two phases:

1. **Preprocessing.** One pass over the nonzeros: each nonzero atomically increments `in_degree[row]`. No levels, no sorting.
2. **Solve.** One warp per component (a column of $L$ in CSC). The warp spins until its counter shows all predecessors are done, computes $x_i$, then "pushes": for each nonzero below the diagonal in column $i$ it atomically adds $l_{ki} x_i$ into `left_sum[k]` and decrements `in_degree[k]`.

Details that matter:

- **Two copies of the counters.** Each of `left_sum` and `in_degree` exists in shared memory (for dependents in the same block) and in global memory (for other blocks), so most updates stay on-chip.
- **Deadlock.** A spinning warp waits on earlier components only. The paper relies on thread blocks being dispatched in ascending order and calls `clock()` in the wait loop to encourage the scheduler to switch warps. CUDA does not promise block dispatch order; the robust fix is to take a row range from an atomic ticket when the block starts, so a block can only wait on blocks that are already running ([[Forward Progress and Inter-Block Synchronization#Fix 1 - Ticket IDs Instead of blockIdx|ticket IDs]]).
- **Results.** On a GTX Titan X, 2.3x (single) and 2.14x (double) faster than cuSPARSE on average over 11 matrices, maxima 5.95x and 3.65x; preprocessing averaged 43.7x faster than cuSPARSE's analysis (0.13 ms vs 5.71 ms harmonic mean). The paper also notes that a level-set baseline's preprocessing took 4.39x to 12.65x as long as one solve.

**Push vs pull.** Liu's CSC version *pushes* contributions to dependents with atomic adds. A CSR version *pulls*: row $i$ reads each $x_j$ it needs, waiting on a ready flag per $j$. Pull needs no atomic adds on values (only flags), and its sum order is fixed, so results are reproducible; push has more parallel atomics and its floating-point sum order varies run to run ([[Deterministic and Batch-Invariant Kernels]]). Li's self-scheduling solvers come in both row (SLFR) and column (SLFC) forms ([arXiv 1710.04985](https://ar5iv.arxiv.org/html/1710.04985)), and rocSPARSE's solve is described as synchronization-free with spin loops ([Gondhalekar et al.](https://arxiv.org/html/2508.04917v1)).

### A Sync-Free CSR Kernel, Line by Line

A minimal pull-style kernel: one warp per row, rows handed out by ticket, a ready flag per row. Rows are sorted by column with the diagonal last.

```cuda
#include <cuda/atomic>

__global__ void sptrsv_csr_syncfree(int n, const int* rowptr, const int* colidx,
                                    const double* val, const double* b, double* x,
                                    int* ready, int* ticket)
{
  __shared__ int first_row;
  int warps_per_block = blockDim.x / 32;
  if (threadIdx.x == 0) first_row = atomicAdd(ticket, warps_per_block);
  __syncthreads();

  int lane = threadIdx.x % 32;
  int row  = first_row + threadIdx.x / 32;           // one warp per row
  if (row >= n) return;

  int start = rowptr[row], diag = rowptr[row + 1] - 1;
  double sum = 0.0;
  for (int p = start + lane; p < diag; p += 32) {     // lanes split the row
    int j = colidx[p];
    cuda::atomic_ref<int, cuda::thread_scope_device> flag(ready[j]);
    while (flag.load(cuda::memory_order_acquire) == 0) __nanosleep(32);
    sum += val[p] * x[j];
  }
  for (int off = 16; off > 0; off >>= 1)              // warp reduction
    sum += __shfl_down_sync(0xffffffff, sum, off);

  if (lane == 0) {
    x[row] = (b[row] - sum) / val[diag];
    cuda::atomic_ref<int, cuda::thread_scope_device>(ready[row])
        .store(1, cuda::memory_order_release);
  }
}
```

In plain words:

- **`first_row = atomicAdd(ticket, ...)`**: the block's rows are chosen when it actually starts, not by `blockIdx`. Every row a warp waits on belongs to a block that took its ticket earlier, so it is running or done; this is what makes the spin safe ([[Forward Progress and Inter-Block Synchronization]]).
- **`row = first_row + threadIdx.x / 32`**: one warp per row, the granularity of Liu et al. Short rows waste most of the 32 lanes (see the next section).
- **`diag = rowptr[row+1] - 1`**: with columns sorted, the diagonal is the last entry of a lower-triangular row.
- **The `for` loop**: each lane takes every 32nd off-diagonal entry, waits until $x_j$ is published, and accumulates $l_{ij} x_j$. Lanes of one warp may wait on different rows; independent thread scheduling (Volta and later) lets them diverge ([[Warp Divergence and Warp-Level Primitives]]).
- **`load(acquire)` / `store(release)`**: the release store of the flag happens after the write of `x[row]`, and the acquire load guarantees that a reader who sees the flag also sees that value ([[CUDA Memory Model and Atomics]]). A plain `volatile` flag without fences is the classic bug here.
- **`__nanosleep(32)`**: backs off while spinning, so waiting warps steal fewer issue slots from the warps they wait for.
- **`__shfl_down_sync` loop**: sums the 32 partial sums in registers ([[Parallel Reduction and Scan]]).
- **`ready` and `ticket`** must be zeroed before every solve, which is the whole "analysis" this kernel needs.

What it leaves out, and what production kernels add: shared-memory caching of `x` and flags for dependents in the same block (Liu's on-chip copies), a different work unit per row length, and level-ordered row mapping so warps launched together rarely wait on each other ([Li](https://ar5iv.arxiv.org/html/1710.04985)).

### Thread, Warp or Block per Row

The work unit is a trade between wasted lanes and wasted waiting.

| Work unit | Good for | Bad for | Example |
|---|---|---|---|
| Thread per row | Wide levels, short rows (2 to 8 nonzeros) | Long rows (one thread walks them serially), uncoalesced reads | CapelliniSpTRSV ([paper](https://www.ssslab.cn/assets/papers/2020-su-capellinisptrsv.pdf)) |
| Warp per row | Medium rows; the classic default | Short rows: a row with 4 nonzeros uses 4 of 32 lanes | Liu et al. 2016; Li's self-scheduling |
| Block or team per row or supernode | Long rows, dense supernodes | Small rows; deep, narrow DAGs | Supernodal solvers |
| Adaptive per row set | Mixed matrices | Needs analysis to classify rows | AG-SpTRSV; recursive block |

**CapelliniSpTRSV** measured the problem with a "parallel granularity" metric (high when levels are wide and rows are short) and found warp-level solvers underuse the GPU there. Its thread-level "Writing-First" kernel never makes a thread block on another thread in its own warp: each thread accumulates the terms whose inputs are ready and finishes when it reaches the diagonal. On 245 SuiteSparse matrices with high granularity (out of 873 downloaded), on Pascal, Volta and Turing GPUs, it averaged **4.97x over Liu's sync-free** and **4.74x over cuSPARSE**, and was the fastest on 87.28% of them. The authors suggest a hybrid that picks thread or warp per row set, which needs preprocessing ([CapelliniSpTRSV](https://www.ssslab.cn/assets/papers/2020-su-capellinisptrsv.pdf), [code](https://github.com/JiyaSu/CapelliniSpTRSV)).

**Task aggregation** goes the other way: group many tiny row tasks into "adaptive tasks", run dependencies between them at kernel level and inside them with lock-free eager scheduling. On AMD Vega and R9 Nano GPUs this gave 3.0x to 3.7x geomean for the triangular solve and 4.4x for a whole PCG solve over level-set versions ([Helal et al., PACT 2019](https://synergy.cs.vt.edu/pubs/papers/helal-sparse-solvers-pact19.pdf)). The general form of this idea, a DAG of tasks run by an in-GPU scheduler, is [[GPU-Resident Task Schedulers]].

### Blocked, Recursive and Tiled SpTRSV

Split $L$ into blocks and most of the solve stops being a triangular solve:

$$\begin{bmatrix} L_{11} & 0 \\ L_{21} & L_{22} \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \end{bmatrix} \ \Rightarrow\ L_{11} x_1 = b_1,\quad L_{22} x_2 = b_2 - L_{21} x_1 .$$

Plain reading: solve the top triangle, update the right-hand side of the bottom part with one SpMV, then solve the bottom triangle. The square block $L_{21}$ has no internal dependencies, so it runs at SpMV speed ([[Sparse Linear Algebra on GPUs]]). Applied recursively, a large fraction of the nonzeros moves into SpMVs.

```mermaid
flowchart LR
    A[L11: triangular<br/>SpTRSV kernel] --> B[L21: square<br/>SpMV, b2 -= L21 x1]
    B --> C[L22: triangular<br/>split again]
    C --> D[...]
```

- **Recursive block SpTRSV** (Lu, Niu, Liu, 2020) reorders rows by level, splits recursively into two triangles and a square, and then picks a kernel per block from about 374,000 measurements: diagonal-only blocks run fully parallel, shallow triangles use level sets, triangles with more than 20,000 levels use cuSPARSE, and most others use sync-free; squares use scalar or vector CSR or DCSR depending on nonzeros per row and empty rows. On 159 large SuiteSparse matrices (at least 500,000 rows) on a Titan RTX it averaged **4.72x over cuSPARSE** (up to 72.03x) and **9.95x over sync-free**; preprocessing cost about 9.16 solves, so it pays off only with reuse ([paper](https://www.ssslab.cn/assets/papers/2020-lu-sptrsv.pdf)).
- **TileSpTRSV** (Lu and Liu, 2023) stores the matrix as 2D tiles and builds level-set and sync-free versions on top; on 16 matrices the level-set version averaged 5.29x over cuSPARSE, 5.33x over sync-free and 2.62x over recursive block ([CCF THPC 5](https://unpaywall.org/10.1007%2FS42514-023-00151-1)).
- **AG-SpTRSV** (Hu et al., 2024) treats the whole design space (partitioning, mapping, code variants) as a search, with graph transformations and a learned cost model to prune it. On an A100 and an RTX 3080 Ti it reported 2.12x to 3.99x geometric-mean speedups over the state of the art, with preprocessing of 3.4 to 245 solve times ([ACM TACO 21(4)](https://api.openalex.org/works/doi:10.1145%2F3674911)). This is the same autotuning move as [[GEMM Autotuning and Kernel Selection]], made harder by the dependency graph.
- **Fewer levels by algebra.** A row's equation can be rewritten by substituting a predecessor's equation, moving the row to an earlier level at the price of more flops. On matrix lung2 this cut levels from 478 to 66 (86% fewer barriers) for about 10% more flops, in a CPU code-generation prototype that did not yet measure a parallel speedup ([Yılmaz](https://ar5iv.arxiv.org/html/2103.11445)).

### Supernodal SpTRSV

Factors from sparse direct solvers have **supernodes**: runs of consecutive columns with (nearly) the same sparsity pattern. Stored as dense blocks, a supernode's solve becomes dense BLAS ([Kokkos Kernels, arXiv 2103.11991](https://arxiv.org/pdf/2103.11991.pdf)):

1. Solve the dense diagonal block with a small TRSM.
2. Update the rows below it with a GEMV (or GEMM with many right-hand sides).
3. Schedule supernodes, not rows, by level sets: one launch per level, a team of threads per supernode.

Two refinements trade setup for solve speed: invert the diagonal blocks during the numeric factorization (batched TRTRI) so the solve uses GEMV instead of TRSM, and merge the two GEMVs per block into one (a partitioned-inverse form). On a P100, Kokkos Kernels' supernodal solve was about 2x to 4.8x faster than cuSPARSE for lower plus upper solves on four matrices (tmt_sym, af_shell7, ecology2, thermal2) ([arXiv 2103.11991](https://arxiv.org/pdf/2103.11991.pdf), Table 2; ratios mine). The dense pieces are [[Batched Small-Matrix Linear Algebra]] problems, and the approach only makes sense where supernodes exist, which is true of complete factors from [[Dense LU and Cholesky Factorization on GPUs|LU/Cholesky]]-style direct solvers and rarely of ILU(0).

### Multiple Right-Hand Sides - SpSM

Solving $LX = B$ for $k$ right-hand sides at once (SpTRSM, cuSPARSE `SpSM`) uses the same DAG, so the same number of synchronizations now covers $k$ times the work. Extend the model from [[#What Limits the Speed|What Limits the Speed]] (52 MB of matrix, 16 MB of vectors per right-hand side, 500 levels at 2 µs):

| $k$ | Bytes | Bandwidth time | + 1,000 µs of level syncs | Time per right-hand side |
|---|---|---|---|---|
| 1 | 68 MB | 20 µs | ≈ 1,020 µs | 1,020 µs |
| 8 | 180 MB | 54 µs | ≈ 1,054 µs | 132 µs |
| 32 | 564 MB | 168 µs | ≈ 1,168 µs | **37 µs** |

Arithmetic intensity also rises, because the matrix is read once for all $k$ columns. With about 8 flops per row per right-hand side:

$$\text{AI}(k) \approx \frac{8k}{52 + 16k}\ \text{FLOP/byte}: \quad 0.12 \text{ at } k = 1,\quad 0.45 \text{ at } k = 32,\quad \to 0.5 .$$

Plain reading: a latency-bound kernel gets almost free throughput from batching, about 28x per right-hand side here. Liu et al.'s sync-free SpTRSM reported up to about 10x over the vendor library on 20 matrices, against more than 2x for a single right-hand side, with preprocessing up to about 100x faster ([CCPE 2017](https://www.osti.gov/pages/biblio/1398070)). Layout matters: storing $B$ row-major lets a warp read a row's $k$ values with one coalesced load ([[Memory Coalescing]]). Callers with one right-hand side at a time (a Krylov loop) cannot batch, which is why block Krylov methods and multiple simultaneous solves are attractive ([[Krylov Solvers on GPUs]]).

### Multi-GPU SpTRSV

Spreading one triangular solve over several GPUs adds communication to every dependency that crosses a device.

- **Single node, NVSHMEM.** Xie et al. first tried sharing counters in [[Unified Memory]] and got page thrashing that often made 8 GPUs slower than 2. Their fix keeps per-GPU copies of the dependency arrays on the NVSHMEM symmetric heap and reads remote values with one-sided gets, and deals rows out round-robin as tasks (8 per GPU) for balance. On 4 V100s it averaged 3.53x (DGX-1) and 3.66x (DGX-2) over the Unified Memory design, up to about 9.9x ([arXiv 2012.06959](https://arxiv.org/pdf/2012.06959); [[GPU-Initiated Communication with NVSHMEM]]).
- **Many nodes, supernodal.** SuperLU_DIST's 3D SpTRSV replicates some computation so the $L$ and $U$ solves need only one synchronization between process grids, uses binary broadcast and reduction trees, and runs the GPU solve in kernels with NVSHMEM for GPU-initiated messages, one thread block per supernode column with counters and flags. It scaled to 256 GPUs on Perlmutter (A100), against 4 GPUs for the earlier 2D version, and ran up to 6.5x faster than the CPU 3D version ([SC23](https://CRD.lbl.gov/assets/Uploads/SC23_3DSpTRSV_final.pdf), [OSTI](https://www.osti.gov/biblio/2438981)). On AMD MI250X only a restricted layout ran, because ROC-SHMEM lacked MPI subcommunicator support.
- **Changing the problem instead.** For preconditioners, the cheapest multi-GPU solve drops the couplings between subdomains: Gondhalekar et al. cut the matrix into subdomains that fit one thread block's shared memory (8,192 FP64 rows on an MI210), so every dependency stays inside a block. The fused lower-diagonal-upper ILU apply was 10.7x faster by geomean than rocSPARSE's ILU(0), and BiCGSTAB 3.2x faster (excluding partitioning setup) despite about 1.6x more iterations, with near-linear scaling to 8 MI210s on large problems ([arXiv 2508.04917](https://arxiv.org/html/2508.04917v1)). This is block-Jacobi ILU in kernel form; see [[Incomplete Factorization Preconditioners on GPUs#Block, Domain-Decomposition and Diagonal Variants|block variants]].

### Vendor Libraries - cuSPARSE SpSV and rocSPARSE

Both vendors use a three-step pattern: size a buffer, analyze once per sparsity pattern, solve many times.

| | cuSPARSE (NVIDIA) | rocSPARSE (AMD) |
|---|---|---|
| Single right-hand side | `cusparseSpSV_bufferSize`, `_analysis`, `_solve` (CUDA 11.3+) | `rocsparse_spsv` with stages `buffer_size`, `preprocess`, `compute` |
| Many right-hand sides | `cusparseSpSM_*` (11.3+) | `rocsparse_spsm` |
| Change values without re-analysis | `cusparseSpSV_updateMatrix` (12.1+) and `cusparseSpSM_updateMatrix` (12.4+), with `UPDATE_GENERAL` and `UPDATE_DIAGONAL` modes | None listed |
| Algorithms | `CUSPARSE_SPSV_ALG_DEFAULT`; ALG2 added in CUDA 13.5 | `rocsparse_spsv_alg_default` |
| Formats | CSR as the main path; CSC added to SpSV/SpSM in 13.3 and SELL in SpSV, per the version table in [[Sparse Linear Algebra on GPUs#Where It Is Now\|Sparse Linear Algebra]] | COO, CSR, CSC, ELL (ELL non-transposed only) |
| Host behavior | Analysis and solve are separate calls; most routines can be captured in [[CUDA Graphs]] ([cuSPARSE docs](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html)) | Preprocess "is blocking with respect to the host"; only buffer-size and compute support hipGraph |

Sources: [HIPIFY cuSPARSE-to-ROC table](https://rocm.docs.amd.com/projects/HIPIFY/en/latest/_sources/reference/tables/CUSPARSE_API_supported_by_ROC.md), [rocsparse_spsv](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spsv.html).

**`updateMatrix` matters for Newton and time-stepping codes**: the pattern stays fixed while values change every step, and a diagonal-only update covers shifted systems. Re-running the analysis every step would throw away the main reason the GPU wins ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)).

**What is known of ALG2.** NVIDIA's CUDA 13.5 announcement (Nov 4, 2026) says three things: the solve is "2.7x faster" than ALG1 by geometric mean, the analysis has a "2.79x geometric-mean speedup", and the memory footprint is lower ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)). It names neither the GPUs nor the matrices, and NVIDIA has published nothing on the algorithm. A faster *and* cheaper analysis with less memory would fit a move away from heavy level-set analysis toward counter-based or blocked schemes, but that is my inference, not a statement from NVIDIA. Until independent measurements appear, treat 2.7x as NVIDIA's average on its own test set; the research kernels above reported similar or larger averages over older cuSPARSE versions.

The legacy `csrsv2` family (and `bsrsm2`, with its `USE_LEVEL` / `NO_LEVEL` solve policies) still appears in the docs but is deprecated in favor of the generic API ([cuSPARSE docs](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html)).

### Choosing a Kernel

```mermaid
flowchart TD
    Q0{Exact solve required?} -->|no, it is a preconditioner| APX[Consider Jacobi sweeps, ISAI or<br/>domain decomposition<br/>see Incomplete Factorization note]
    Q0 -->|yes| Q1{Many right-hand sides?}
    Q1 -->|yes| SM[SpSM: batch them]
    Q1 -->|no| Q2{Supernodes from a<br/>direct factorization?}
    Q2 -->|yes| SN[Supernodal: TRSM/GEMV per supernode]
    Q2 -->|no| Q3{Few levels, wide?}
    Q3 -->|yes| LV[Level sets or vendor SpSV]
    Q3 -->|no, deep or mixed| Q4{Solves per analysis?}
    Q4 -->|few| SF[Sync-free: cheapest analysis]
    Q4 -->|many| BL[Vendor ALG2, blocked or<br/>autotuned kernels]
```

Rules of thumb from the sources above:

- **Count levels and solves before choosing.** Analysis cost ranges from a fraction of one solve (sync-free) to about 9 solves (recursive block) to hundreds (AG-SpTRSV's search); it only pays if amortized.
- **Short rows want threads, long rows want warps or blocks.** Mixed matrices want a per-row-set choice.
- **Measure against the current library.** Most published speedups are over cuSPARSE versions before ALG2.
- **For preconditioners, question exactness.** An approximate solve that is 3x faster but needs 1.6x more iterations is still a win ([Gondhalekar et al.](https://arxiv.org/html/2508.04917v1)); the [[Incomplete Factorization Preconditioners on GPUs|ILU note]] has the full comparison, including which approximations diverge.

## ***Where It Is Now***
---
*As of December 2026 the vendors still ship exact level-based or counter-based solvers behind a stable analysis/solve API, NVIDIA has just made its solver much faster without saying how, and research has moved to autotuning, multi-GPU communication and deciding when not to solve exactly.*

- **NVIDIA.** CUDA 13.5 (Nov 4, 2026) brought `SpSV` ALG2: 2.7x faster solves and 2.79x faster analysis than ALG1 by geomean, with less memory ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)). The same release extended 64-bit offsets with 32-bit indices to SpSV on SELL ([[Sparse Linear Algebra on GPUs#Where It Is Now|Sparse Linear Algebra]]). No public paper or benchmark set yet.
- **AMD.** rocSPARSE exposes `spsv`/`spsm` with a single default algorithm and a host-blocking preprocess ([rocsparse_spsv](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spsv.html)). In the 2026 ILU comparison on an MI250X, the exact hipSPARSE solve was the baseline that approximate methods beat by a median 2.6x to 6.8x, mostly on small problems with hundreds of levels ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)).
- **Research.** The best published single-GPU averages over pre-ALG2 cuSPARSE are around 4.7x to 5.3x (CapelliniSpTRSV, recursive block, TileSpTRSV), with AG-SpTRSV automating the choice. None of these research kernels is in a vendor library as far as I could find.
- **Scale-out.** GPU-initiated, one-sided communication is now the standard way to run SpTRSV across GPUs: NVSHMEM in SuperLU_DIST's 3D solver (256 GPUs on Perlmutter), with AMD support limited by ROC-SHMEM ([SC23](https://CRD.lbl.gov/assets/Uploads/SC23_3DSpTRSV_final.pdf)).
- **Kokkos Kernels** keeps both a supernodal SpTRSV for direct-solver factors and Chow-Patel-style iterative solves (FastSpTRSV in ShyLU-node) for preconditioners ([arXiv 2103.11991](https://arxiv.org/pdf/2103.11991.pdf); [[Incomplete Factorization Preconditioners on GPUs#Libraries|ILU libraries]]).

## ***Trade-offs & Open Problems***
---
*SpTRSV trades analysis time for solve time, exactness for parallelism, and determinism for fewer barriers. Bigger GPUs make it relatively worse, because they add width a deep DAG cannot use.*

| Trade | One side | Other side |
|---|---|---|
| Analysis vs solve | Sync-free: one atomic pass, slower solves on some matrices | Blocked or autotuned: 9 to 245 solves of setup, fastest solves |
| Granularity | Thread per row: no wasted lanes, poor on long rows | Warp per row: robust, wastes lanes on short rows |
| Barriers vs spinning | Level sets: deterministic, pays a barrier per level | Sync-free: no barriers, relies on forward progress and atomics |
| Exact vs approximate | Same answer as a CPU solve | Jacobi, ISAI or dropped coupling: faster, can diverge or cost iterations |
| Determinism | Pull (CSR) with flags: fixed sum order | Push (CSC) with atomic adds: run-to-run rounding differences |

Open problems:

- **Bigger GPUs, same DAG.** An H100 holds about 270,000 resident threads; a matrix with a few thousand rows per level uses a few percent of it whatever the kernel. hypre saw V100 triangular solves slower than P100 ([[Incomplete Factorization Preconditioners on GPUs#Where It Is Now|ILU note]]). Running several independent solves concurrently ([[Green Contexts and SM Partitioning]], streams) or batching right-hand sides is the only way to fill the machine.
- **Forward progress.** Spin-based kernels depend on co-residency guarantees that CUDA gives only to cooperative launches; ticket-based row assignment is the portable fix, and research codes do not always use it ([[Forward Progress and Inter-Block Synchronization]]).
- **Choosing automatically.** AG-SpTRSV shows the gain from tuning per matrix, but its search can cost hundreds of solves; a cheap, reliable selector is still missing, the same problem as in [[Analytical GPU Performance Models]].
- **ALG2's coverage.** Whether NVIDIA's new algorithm closes the gap to the research kernels, and on which matrix shapes, is not yet measured in public.
- **Mixed precision.** FP32 or FP16 factors halve the bytes, but the solve is latency-bound, so the gain is small unless the matrix is large and shallow; low precision also risks overflow in long dependency chains (see the ILU note's low-precision section).
- **Hardware support.** Fine-grained dataflow accelerators for SpTRSV are an active research topic ([arXiv 2406.10511](https://arxiv.org/html/2406.10511v3)), which says something about how poorly the operation fits SIMT hardware.

## ***Resources***
---
*Read Naumov for the vendor design, Liu et al. for sync-free, CapelliniSpTRSV and the recursive block paper for the two main refinements, and the SC23 paper for scale-out.*

**Foundations and vendor design**
- [Solving sparse triangular systems on parallel computers](https://ftp.math.utah.edu/pub/tex/bib/idx/ijhsc/1/z/73-96.html), Anderson and Saad, IJHSC 1, pp. 73-96, 1989.
- [Parallel Solution of Sparse Triangular Linear Systems in the Preconditioned Iterative Methods on the GPU](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf), Naumov, NVIDIA NVR-2011-001.
- [On Parallel Solution of Sparse Triangular Linear Systems in CUDA](https://ar5iv.arxiv.org/html/1710.04985), Ruipeng Li, arXiv 1710.04985 (level vs self-scheduling, GPU level computation).

**Synchronization-free and granularity**
- [A Synchronization-Free Algorithm for Parallel Sparse Triangular Solves](https://www.ssslab.cn/assets/papers/2016-liu-sptrsv.pdf), Liu, Li, Hogg, Duff, Vinter, Euro-Par 2016 ([code](https://github.com/bhSPARSE/Benchmark_SpTRSV_using_CSC)).
- [Fast synchronization-free algorithms for parallel sparse triangular solves with multiple right-hand sides](https://www.pnnl.gov/publications/fast-synchronization-free-algorithms-parallel-sparse-triangular-solves-multiple-right), Liu et al., CCPE 29(21), 2017.
- [CapelliniSpTRSV: A Thread-Level Synchronization-Free Sparse Triangular Solve on GPUs](https://www.ssslab.cn/assets/papers/2020-su-capellinisptrsv.pdf), Su, Zhang, Liu, He, Wu, Du, Wang, ICPP 2020 ([code](https://github.com/JiyaSu/CapelliniSpTRSV)).
- [Adaptive Task Aggregation for High-Performance Sparse Solvers on GPUs](https://synergy.cs.vt.edu/pubs/papers/helal-sparse-solvers-pact19.pdf), Helal et al., PACT 2019.
- [Balancing locality and concurrency: solving sparse triangular systems on GPUs](https://johnwickerson.github.io/papers/solving_HiPC.pdf), Picciau et al.

**Blocking, tiling and tuning**
- [Efficient Block Algorithms for Parallel Sparse Triangular Solve](https://www.ssslab.cn/assets/papers/2020-lu-sptrsv.pdf), Lu, Niu, Liu, 2020.
- [TileSpTRSV: a tiled algorithm for parallel sparse triangular solve on GPUs](https://unpaywall.org/10.1007%2FS42514-023-00151-1), Lu and Liu, CCF THPC 5, 2023.
- [AG-SpTRSV: An Automatic Framework to Optimize Sparse Triangular Solve on GPUs](https://api.openalex.org/works/doi:10.1145%2F3674911), Hu, Sun, Li, Sun, ACM TACO 21(4), 2024.
- [Graph Transformation and Specialized Code Generation For SpTRSV](https://ar5iv.arxiv.org/html/2103.11445), Yılmaz.

**Supernodal and multi-GPU**
- [Kokkos Kernels: Performance Portable Sparse/Dense Linear Algebra and Graph Kernels](https://arxiv.org/pdf/2103.11991.pdf) (supernodal SpTRSV, sec. 2.4.2) and [Performance portable supernode-based sparse triangular solver for manycore architectures](https://sandia.gov/ccr/publications/details/performance-portable-supernode-based-sparse-triangular-solver-for-manycore-2020-08-17), Yamazaki et al., ICPP 2020.
- [Fast and Scalable Sparse Triangular Solver for Multi-GPU Based HPC Architectures](https://arxiv.org/pdf/2012.06959), Xie et al.
- [SC23 3D SpTRSV](https://CRD.lbl.gov/assets/Uploads/SC23_3DSpTRSV_final.pdf), Liu, Ding, Sao, Williams, Li, and [OSTI record](https://www.osti.gov/biblio/2438981).
- [Mapping Sparse Triangular Solves to GPUs via Fine-grained Domain Decomposition](https://arxiv.org/html/2508.04917v1), Gondhalekar, Haugen, Gibson, Feng, 2025.

**Libraries and current state**
- [NVIDIA CUDA 13.5 announcement](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support) (SpSV ALG2), [cuSPARSE 13.4 docs](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html), [HIPIFY cuSPARSE-to-ROC table](https://rocm.docs.amd.com/projects/HIPIFY/en/latest/_sources/reference/tables/CUSPARSE_API_supported_by_ROC.md), [rocsparse_spsv](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spsv.html).
- [A Comparison of Parallel Iterative Methods for ILU Triangular Solves](https://arxiv.org/pdf/2611.00552), Dargaville and Pain, Nov 2026.

## ***Related Notes***
---
*SpTRSV is a sparse kernel with a scheduling problem inside it, so it connects to the sparse libraries that call it and to the synchronization machinery it depends on.*

- [[Sparse Linear Algebra on GPUs]] — SpMV, formats and cuSPARSE; the overview this note deepens.
- [[Incomplete Factorization Preconditioners on GPUs]] — The main caller, and the approximate alternatives (Jacobi sweeps, ISAI, reordering).
- [[Krylov Solvers on GPUs]] — Where the solve runs every iteration.
- [[Algebraic Multigrid on GPUs]] — Gauss-Seidel smoothers with the same dependency structure.
- [[HPCG and HPG-MxP Optimization]] — Symmetric Gauss-Seidel and how vendor HPCG codes reorder it.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Colorings that cut the number of levels.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — The same level sets applied to a whole static-pivot factorization inside one block.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — The other irregular sparse kernel with a symbolic/numeric split.
- [[GPU-Resident Task Schedulers]] — Sync-free SpTRSV as the smallest in-GPU DAG scheduler.
- [[Forward Progress and Inter-Block Synchronization]] — Why spinning on other blocks needs ticket IDs or co-residency.
- [[CUDA Memory Model and Atomics]] — Acquire/release flags and atomic counters.
- [[Warp Divergence and Warp-Level Primitives]] — Lanes that wait on different rows; shuffle reductions.
- [[Batched Small-Matrix Linear Algebra]] — Dense TRSM, TRTRI and GEMV inside supernodal solves.
- [[Dense LU and Cholesky Factorization on GPUs]] — Dense triangular solves and the factorizations whose sparse cousins produce supernodes.
- [[Tridiagonal and Banded Solvers on GPUs]] — Another recurrence made parallel by reformulation.
- [[GPU-Initiated Communication with NVSHMEM]] — One-sided gets and flags for multi-GPU solves.
- [[Unified Memory]] — Why shared counters thrash across GPUs.
- [[CUDA Graphs]] — Cheaper launches for level-by-level solves.
- [[Cooperative Groups]] — Grid-wide barriers for persistent level-set kernels.
- [[Deterministic and Batch-Invariant Kernels]] — Push-style atomics and run-to-run differences.
- [[GEMM Autotuning and Kernel Selection]] — Per-input kernel choice, as in AG-SpTRSV.
- [[Roofline Model and Arithmetic Intensity]] — Why the exact solve misses its bandwidth bound.
- [[Graph Analytics on GPUs]] — Topological sort and BFS for level computation.
- [[ROCm and HIP]] — rocSPARSE and hipSPARSE on AMD GPUs.
