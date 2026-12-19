---
tags:
  - gpu-programming
  - libraries
  - ode
  - stiff-solvers
  - chemical-kinetics
  - batched
  - shared-memory
  - occupancy
  - dense-lu
  - batched-iterative
aliases:
  - Block-per-Cell Integrators
  - Warp-per-Cell Integrators
  - Per-Block ODE Integration
  - One Block per System
  - Team-Level ODE Integration
status: complete
sources:
  - https://ar5iv.labs.arxiv.org/html/1607.03884
  - https://spiral.imperial.ac.uk/handle/10044/1/18757
  - https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf
  - https://ar5iv.labs.arxiv.org/html/2308.08417
  - https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/
  - https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf
  - https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk
  - https://arxiv.org/html/2405.17363v1
  - https://github.com/sandialabs/tines
  - https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf
  - https://hpcg.icl.utk.edu/files/publications/2018/icl-utk-1237-2018.pdf
  - https://arxiv.org/pdf/2609.15217
  - https://docs.nvidia.com/cuda/cusolverdx
  - https://arxiv.org/pdf/2610.28917
  - https://arxiv.org/html/2405.01713v1
  - https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
  - https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf
  - https://www.osti.gov/servlets/purl/2224192
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Granularities|Four Granularities]]
    - [[#The Per-SM Budget|The Per-SM Budget]]
    - [[#Why a Per-Thread Newton Matrix Misses Cache|Why a Per-Thread Newton Matrix Misses Cache]]
    - [[#Parallelism Inside One Factorization|Parallelism Inside One Factorization]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Block-per-Cell BDF Kernel|Anatomy of a Block-per-Cell BDF Kernel]]
    - [[#Dense LU in Shared Memory, Line by Line|Dense LU in Shared Memory, Line by Line]]
    - [[#Worked Example - How Many Cells Fit on an H100 SM|Worked Example: How Many Cells Fit on an H100 SM]]
    - [[#The Iterative Variant - Ginkgo's One Block per System|The Iterative Variant: Ginkgo's One Block per System]]
    - [[#Warp-per-Cell and Several Cells per Block|Warp-per-Cell and Several Cells per Block]]
    - [[#Team-Level Integrators in Kokkos (TChem and Tines)|Team-Level Integrators in Kokkos (TChem and Tines)]]
    - [[#Scheduling Uneven Cells|Scheduling Uneven Cells]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A block-per-cell integrator gives each stiff ODE system (one grid cell's chemistry) a whole warp or thread block, with the Newton matrix in shared memory and the step-size logic run once per cell. It removes the two costs that hurt the other designs, warp divergence and Newton matrices spilled to global memory, and pays instead in barriers, idle threads and how few cells fit on an SM.*

- **The gap it fills.** One thread per cell works when a cell's state fits in registers; host-driven lockstep batches work for any size but every cell in a batch follows the stiffest one. In between, roughly 50 to 200 species, a dense FP64 Newton matrix is 23 KB to 320 KB: far too big for a thread, small enough for one block's 227 KB of shared memory on Hopper ([[Batched Stiff Chemistry Integration on GPUs]], [Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)).
- **Old idea, mixed record.** Stone and Davis found a per-block integrator peaked near $10^3$ independent problems while per-thread won from about $10^4$; Sewerin and Rigopoulos's 2015 per-block Radau5 handled mechanisms "of up to about 200 species without losing occupancy" but was at best slower than a 16-thread CPU on the hardware of the day ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884), [Sewerin & Rigopoulos](https://spiral.imperial.ac.uk/handle/10044/1/18757)).
- **The linear-solver half is now standard.** Ginkgo's batched iterative solvers map "one batch entry to one thread block", run the whole solve in one kernel, keep the matrix in global memory and put the most-used vectors in shared memory; they are in SUNDIALS since v7.5.0 ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf), [release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk)). An atmospheric-chemistry BiCG with one cell per block ran 35× a single CPU core and beat 40 MPI ranks ([Guzman et al.](https://arxiv.org/html/2405.17363v1)).
- **The full integrator exists in Kokkos.** Sandia's Tines and TChem run a team-parallel Newton solver and TrBDF2 integrator per problem, with each Kokkos team becoming one CUDA block (vector lanes on `threadIdx.x`, team threads on `threadIdx.y`); on an H100 a team of 16 threads with vector length 32 was best ([Tines](https://github.com/sandialabs/tines), [TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf), [Gayatri et al.](https://www.osti.gov/servlets/purl/2224192), [[Kokkos Hierarchical Parallelism for Batched Solvers]]).
- **The arithmetic that decides it.** On an H100 SM, a 54-equation FP64 cell needs about 29 KB of shared memory, so 7 cells (14 warps, 22% occupancy) fit; a 112-equation cell fits only 2. Between barriers each thread does only about 15 flops of a 54 × 54 LU, so latency, not arithmetic, sets the speed (worked below).

## ***The Problem***
---
*Mid-sized stiff systems fit badly into both established GPU designs. A per-thread solver stores its Newton matrix in memory that misses cache; a lockstep batch makes easy cells wait for hard ones. Block-per-cell trades both problems for a smaller one: low occupancy.*

- **Each cell is a small stiff ODE.** After operator splitting, a reacting-flow code integrates one zero-dimensional reactor per grid cell, with an implicit method whose Newton iteration needs $M = I - \gamma J$ factored or solved every few steps ([CVODE math](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html), [[Batched Stiff Chemistry Integration on GPUs]]).
- **Per-thread runs out of room.** KROME-X runs a full CVODE-style BDF "one thread per cell", each "with its own step sizes, order, Newton matrix, and error control"; for a 655-species network that is about 7 MB per cell dense or 4 MB sparse, and "a GPU can hold too few cells to fill it" ([KROME-X](https://arxiv.org/pdf/2610.28917)). Even at 54 equations the matrix is 23 KB per thread, which lives in local (global) memory ([[Register Pressure and Spilling]]).
- **Per-thread also diverges.** "All threads in a warp are executed even if any thread in the warp is unfinished" ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)); KROME-X calls the excess cost of differing cells "the price of divergence within a warp" ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Warp Divergence and Warp-Level Primitives]]).
- **Lockstep waits for the hardest cell.** Host-driven batched CVODE (Pele, Nyx) shares one step size across a batch, which is "typically constrained by the stiffest cell in the batch" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)); KROME-X was 2.5× faster than it on $10^4$ cells that differ ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **What block-per-cell offers.** All threads of a block work on one cell, so they take every step-size, Newton and pivot decision together: no divergence inside a cell, and an easy cell's block simply exits early and frees its SM slot. The matrix sits in shared memory, the one on-chip store a block can address and size explicitly ([[Shared Memory and Bank Conflicts]]).

The same gap appears for any ODE ensemble with medium-sized states, which [[Batched Adaptive ODE Solvers on GPUs]] flags between "fits in registers" ($d \lesssim 64$) and "vector operations over thousands of components".

## ***Foundations***
---
*Four ideas carry the rest: the granularities you can map a cell to, the hardware budget per SM, why per-thread matrices thrash the cache, and how much parallelism one small factorization really has.*

### Four Granularities

| Granularity | Where the Newton matrix lives | Divergence between cells | Synchronization | Natural size range |
|---|---|---|---|---|
| **Thread per cell** | Registers if tiny, else local/global memory | Yes, inside each warp | None | $m \lesssim 32$ in registers; larger spills |
| **Warp per cell** | Registers spread over 32 lanes, or a shared-memory slice | None inside a cell; warps are independent | `__syncwarp`, shuffles | $m \lesssim 64$ (one or two rows per lane) |
| **Block per cell** | Shared memory | None inside a cell; blocks are independent | `__syncthreads` | $m$ up to about 160 in FP64 on Hopper (worked below) |
| **Cluster per cell** (SM90+) | Distributed shared memory across 2 to 8 SMs | None inside a cell | Cluster barriers | Matrices "too large for a single thread block's shared memory" ([[Thread Block Clusters and Distributed Shared Memory]]) |
| **Lockstep batch** (library) | Global memory, whole batch | None, but every cell waits for the slowest | Kernel boundaries, host decisions | Any size |

$m$ here is the number of unknowns per cell, species plus temperature. The thread, block and cluster rows match the execution contexts cuSolverDx offers for small dense factorizations: a `Thread` operator, a `Block` operator with several matrices per block (`BatchesPerBlock`), and experimental cluster execution ([cuSolverDx](https://docs.nvidia.com/cuda/cusolverdx), [[Device-Side Math Libraries (MathDx)]]).

### The Per-SM Budget

On compute capability 9.0 (H100) an SM has 64K 32-bit registers, up to 228 KB of shared memory (227 KB per block, with 1 KB per block reserved by the system), at most 2,048 resident threads (64 warps) and at most 32 resident blocks ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [[GPU Memory Hierarchy]]). A block-per-cell kernel is limited by whichever runs out first:

$$\text{cells per SM} = \min\left(32,\ \left\lfloor\frac{228\ \text{KB}}{S_{\text{cell}} + 1\ \text{KB}}\right\rfloor,\ \left\lfloor\frac{2048}{T}\right\rfloor,\ \left\lfloor\frac{65536}{T \cdot R}\right\rfloor\right)$$

*In words: count how many blocks fit by block slots, by shared memory ($S_{\text{cell}}$ bytes per cell), by thread slots ($T$ threads per block) and by registers ($R$ per thread); the smallest wins.* For chemistry-sized cells the shared-memory term is almost always the smallest, which is why this note's worked examples are about bytes per cell ([[Occupancy and Latency Hiding]]).

### Why a Per-Thread Newton Matrix Misses Cache

*Worked example (54 unknowns, FP64, H100):* one Newton matrix is $54^2 \times 8 = 23{,}328$ bytes. A warp of 32 per-thread cells touches $32 \times 23{,}328 = 746{,}496$ bytes, about 729 KB, against an SM's 256 KB of combined L1 and shared memory. A fully occupied SM (2,048 threads) would have $2048 \times 23{,}328 \approx 47.8$ MB of Newton matrices in flight, about the size of the whole GPU's 50 MB L2 ([[GPU Memory Hierarchy]]). So every LU sweep in a per-thread solver streams from L2 or HBM. The same 54 × 54 matrix in a block-per-cell design is read and written in shared memory, with HBM touched only to load the cell's state at the start and store it at the end.

The other side of the ledger: "A per-block approach also offers significantly more local cache memory and available registers", but "optimizing use of these resources requires significant manual tuning", which makes it harder to generalize across mechanisms ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)).

### Parallelism Inside One Factorization

Right-looking LU of an $m \times m$ matrix has $m - 1$ elimination steps. Step $k$ finds a pivot in column $k$, swaps two rows, scales the column below the diagonal and applies a rank-1 update to the $(m-k-1)^2$ trailing entries. Total work is about $\tfrac{2}{3}m^3$ flops ([[Dense LU and Cholesky Factorization on GPUs]]).

*Worked example (54 unknowns, 64 threads per block):* $\tfrac{2}{3} \cdot 54^3 \approx 105{,}000$ flops across 53 steps with about two barriers each, so roughly 106 barriers. That is about $105{,}000 / 106 \approx 990$ flops between barriers, or about **15 flops per thread**. The work is also lopsided: step 0 updates $53^2 = 2{,}809$ entries (44 per thread), while step 50 updates $3^2 = 9$ and leaves 55 of 64 threads idle. A block-per-cell LU is therefore latency-bound: its speed comes from having several cells' blocks on each SM to overlap their barriers, not from FLOP rate. The triangular solves at every Newton iteration are worse, with a sequential depth of $m$ for $m^2$ work ([[Sparse Triangular Solve Kernels]]).

This is also why tiny systems prefer one thread each: for $n \le 32$, MAGMA's fastest batched LU keeps the whole matrix "fully cached throughout the whole factorization process" in registers ([Abdelfattah et al.](https://hpcg.icl.utk.edu/files/publications/2018/icl-utk-1237-2018.pdf)), and a 2026 CEA study found a per-thread tiled solver up to 17.7× faster than MAGMA at $n = 12$ on an H100 ([Chenaille et al.](https://arxiv.org/pdf/2609.15217), [[Batched Small-Matrix Linear Algebra]]).

## ***How We Got Here***
---
*Per-block chemistry integrators were tried first and lost to per-thread ones and to CPUs around 2013–2017. The idea came back through batched linear solvers, one block per system, and through portable team-level libraries.*

```mermaid
timeline
    title Warp- and block-per-system stiff integration on GPUs
    Around 2013 : Stone and Davis - per-block vs per-thread VODE
    2015 : Sewerin and Rigopoulos - per-block Radau5 in OpenCL, up to about 200 species
    2017 : Curtis et al. - per-thread Radau-IIA wins on Kepler-era GPUs
    2018 : MAGMA register-resident batched LU for n up to 32
    2021-2022 : Ginkgo batched iterative solvers, one system per thread block
    2024 : CAMP Block-cells(1) - one atmospheric cell per block
    2025 : SUNDIALS 7.5 adds Ginkgo batched solver
    2026 : TChem-atm v2 team-level TrBDF2 on H100 and MI250X : KROME-X per-thread BDF : CEA tiny per-thread solvers
```

| Year | Milestone | Source |
|---|---|---|
| Around 2013 | Stone and Davis compare one thread per ODE with one block per ODE for VODE-style integration. With identical initial conditions (no divergence) per-thread wins from roughly $10^4$ problems; the per-block version reached its maximum speedup at about $10^3$ | Summarized in [Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884) |
| 2015 | Sewerin and Rigopoulos port Radau5 (3-stage, 5th-order implicit Runge-Kutta) to OpenCL, on a per-block basis, for Chemkin mechanisms "of up to about 200 species without losing occupancy"; speedup saturates at about 500 ODE systems. Curtis et al. report the high-end GPU was at best slower than a 16-thread workstation CPU | [Sewerin & Rigopoulos](https://spiral.imperial.ac.uk/handle/10044/1/18757), [Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884) |
| 2017 | Curtis, Niemeyer and Sung choose per-thread Radau-IIA and exponential methods, with 64 threads per block | [Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884) |
| 2018 | MAGMA's progressively optimized batched LU, with a register-resident path "only for sizes less than or equal to a warp (i.e., 32)", runs 1.78–7.22× faster than cuBLAS in FP64 on a V100 | [Abdelfattah et al.](https://hpcg.icl.utk.edu/files/publications/2018/icl-utk-1237-2018.pdf) |
| 2021 | Aggarwal et al. benchmark Ginkgo's batched sparse iterative solvers on matrices extracted from PeleLM | [ScalA 2021](https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/) |
| 2022 | Kashi et al. describe the design: one system per thread block, one kernel, vectors in shared memory by priority, per-system stopping | [Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf) |
| 2023 | The SYCL port runs PeleLM systems of 22 to 144 unknowns on Intel PVC, A100 and H100 | [SYCL port](https://ar5iv.labs.arxiv.org/html/2308.08417) |
| May 2024 | Guzman et al.: in the CAMP atmospheric chemistry framework, putting each cell's linear solve in one block (Block-cells(1)) is fastest | [Guzman et al.](https://arxiv.org/html/2405.17363v1) |
| Sep 2025 | SUNDIALS v7.5.0 adds `SUNLINEARSOLVER_GINKGOBATCH` and `SUNMATRIX_GINKGOBATCH` | [Release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk) |
| Feb 2026 | TChem-atm v2.0.0 runs Tines TrBDF2 and CVODE with Kokkos team and vector parallelism on H100 and MI250X | [TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf) |
| Sep–Oct 2026 | CEA's tiny-system study ($n \le 32$) and KROME-X's per-thread BDF both push the thread-per-system end | [Chenaille et al.](https://arxiv.org/pdf/2609.15217), [KROME-X](https://arxiv.org/pdf/2610.28917) |

## ***How It Works***
---
*A block-per-cell integrator is an ordinary BDF or Rosenbrock loop in which every vector operation is split across the block's threads and every decision is made once and broadcast. The design questions are what goes in shared memory, how many threads per cell, and how to schedule uneven cells.*

### Anatomy of a Block-per-Cell BDF Kernel

```mermaid
flowchart TD
    A["Block c loads cell c's Y, T from global memory<br/>(coalesced: threads read consecutive components)"] --> B["Rates: threads split the reactions,<br/>accumulate production rates in shared memory"]
    B --> C{"Newton matrix stale?<br/>(decided by thread 0, broadcast)"}
    C -- yes --> D["Analytic Jacobian, threads split the nonzeros<br/>M = I - gamma J in shared memory"]
    D --> E["Block LU: pivot by block argmax,<br/>row swap, rank-1 update, barrier per step"]
    C -- no --> F
    E --> F["Newton iteration: residual,<br/>two triangular solves, block WRMS norm"]
    F --> G{"Converged within 3 iterations?"}
    G -- no --> C
    G -- yes --> H{"Local error test,<br/>WRMS norm at most 1?"}
    H -- reject --> I["Shrink h, maybe lower order"] --> B
    H -- accept --> J{"t reached dt?"}
    J -- no --> B
    J -- yes --> K["Store Y, T and status; block exits,<br/>SM slot goes to the next cell"]
```

Every diamond is a block-uniform branch: one thread (or a block reduction) computes the deciding number and puts it in shared memory, a barrier follows, and all threads read the same value. That is the whole trick for removing divergence; the CVODE rules being executed (rebuild $M$ after 20 steps or when $\gamma$ changes by more than 30%, at most 3 Newton iterations, WRMS error test) are unchanged ([CVODE math](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html)).

What goes where, for a dense-LU design:

| Data | Size (FP64) | Home | Why |
|---|---|---|---|
| Newton matrix $M$, overwritten by its LU factors | $8m^2$ | Shared memory | Read and written $m$ times per factorization, and twice per Newton iteration in the solves |
| Saved Jacobian $J$ (to rebuild $M$ when only $\gamma$ changed) | $8m^2$ | Global memory, or recompute | Touched only at rebuilds; keeping it in shared would halve the cells per SM |
| History array (Nordsieck, up to order 5) | $6 \times 8m$ | Shared memory | Read every step |
| State, right-hand side, weights, Newton correction, scratch | about $6 \times 8m$ | Shared memory | Read every Newton iteration |
| Pivot indices | $4m$ | Shared memory | Read by every triangular solve |
| Rate constants, mechanism tables | Mechanism-sized | Constant memory or read-only cache | Same for every cell ([[Read-Only Data Cache and Load Cache Hints]]) |

The rates loop is the most parallel part: a mechanism has hundreds to thousands of reactions, so threads split the reactions, each computes its rate of progress, and contributions are summed into per-species production rates in shared memory, by shared-memory atomics or by a pre-sorted segmented reduction ([[Segmented Reductions and Sorts on GPUs]], [[Parallel Reduction and Scan]]).

### Dense LU in Shared Memory, Line by Line

An illustrative block-level LU with partial pivoting (not from a specific library). The matrix is column-major, entry $(i, j)$ at `a[j * m + i]`, and thread $i$ owns row $i$, so the block needs at least $m$ threads.

```cuda
__device__ bool block_lu(double* a, int* piv, int m) {   // a, piv in shared memory
  __shared__ int    p;                       // pivot row for this step
  __shared__ double pval;                    // pivot value
  const int i = threadIdx.x;                 // this thread's row
  for (int k = 0; k < m; ++k) {
    double v = (i >= k && i < m) ? fabs(a[k * m + i]) : -1.0;
    int r = block_argmax(v);                 // warp shuffles, then one slot per warp
    if (i == 0) { p = r; pval = a[k * m + r]; piv[k] = r; }
    __syncthreads();
    if (pval == 0.0) return false;           // every thread sees the same value
    for (int j = i; j < m; j += blockDim.x) {  // swap rows k and p, one column per thread
      double t = a[j * m + k]; a[j * m + k] = a[j * m + p]; a[j * m + p] = t;
    }
    __syncthreads();
    double l = 0.0;
    if (i > k && i < m) { l = a[k * m + i] / pval; a[k * m + i] = l; }
    for (int j = k + 1; j < m; ++j)          // rank-1 update of my row
      if (i > k && i < m) a[j * m + i] -= l * a[j * m + k];
    __syncthreads();
  }
  return true;
}
```

- **Lines 2–3:** two broadcast slots; whatever thread 0 writes, every thread reads after the next barrier.
- **Line 6:** each thread offers its row's candidate pivot; rows above $k$, and spare threads beyond $m$, offer $-1$ so they never win.
- **Line 7:** a block-wide argmax: a warp-level shuffle reduction, then the warp winners compared through shared memory. It contains its own barrier, so all threads must call it ([[Warp Divergence and Warp-Level Primitives]]).
- **Lines 8–9:** thread 0 records the winner, then a barrier publishes it.
- **Line 10:** a zero pivot ends the factorization in every thread at once. In an integrator this becomes a failed step and a smaller $h$, as in KROME-X's static-pivot solver ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Lines 11–13:** the row swap is done column by column, so here threads index columns, not rows.
- **Lines 15–16:** thread $i$ computes its multiplier $l_{ik} = a_{ik}/a_{kk}$ and stores it in place (the L factor).
- **Lines 17–18:** thread $i$ subtracts $l_{ik}$ times row $k$ from its own row. All threads read the same `a[j * m + k]` at once, which shared memory serves as a broadcast without bank conflicts; writes go to consecutive addresses in column $j$ ([[Shared Memory and Bank Conflicts]]).
- **Line 19:** the barrier that makes step $k$'s updates visible before step $k+1$ reads them.

A mechanism-specific generator can replace this with work over the fixed nonzero pattern and a fixed pivot order, either as straight-line code or as constant index tables (KROME-X does the latter, one thread per cell); inside a block the same work is split into one phase per elimination level of the sparse factorization, which cuts both flops and barriers ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Level-Scheduled Sparse LU Inside One Thread Block]], [[Sparse Triangular Solve Kernels]]).

### Worked Example - How Many Cells Fit on an H100 SM

Take $S_{\text{cell}} \approx 8(m^2 + 12m)$ bytes (the matrix plus about 12 vectors of length $m$, as in the table above), one thread per row rounded up to whole warps, 228 KB of shared memory and 1 KB reserved per block ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)).

| $m$ | Example mechanism | $S_{\text{cell}}$ | Cells per SM | Warps per SM | Occupancy |
|---|---|---|---|---|---|
| 20 | Small hydrogen or syngas | 5.0 KB | 32 (block-slot limit) | 32 | 50% |
| 54 | GRI-Mech 3.0 or DOD53 (53 species + T) | 27.8 KB | 7 | 14 | 22% |
| 80 | — | 57.5 KB | 3 | 9 | 14% |
| 112 | Ethylene, 111 species + T | 108.5 KB | 2 | 8 | 12.5% |
| 160 | — | 215 KB | 1 | 5 | 8% |

*Worked example ($m = 54$): $54^2 + 12 \cdot 54 = 2{,}916 + 648 = 3{,}564$ doubles, $\times 8 = 28{,}512$ bytes $\approx 27.8$ KB. Add the 1 KB reserve: 28.8 KB. $228 / 28.8 = 7.9$, so 7 blocks. Each block has 64 threads (54 rounded up to two warps), so $7 \times 2 = 14$ warps of a possible 64.*

```mermaid
xychart-beta
    title "Cells resident per H100 SM, block-per-cell, FP64 dense LU"
    x-axis "unknowns per cell (m)" [20, 54, 80, 112, 160]
    y-axis "cells per SM" 0 --> 32
    bar [32, 7, 3, 2, 1]
```

The limit for one block in FP64 is where $8(m^2 + 12m)$ reaches 227 KB: $m^2 + 12m \le 29{,}056$ gives $m \le 164$. Storing the factors in FP32 while keeping the vectors in FP64 ($4m^2 + 96m \le 232{,}448$ bytes) raises it to $m \le 229$, enough for a 200-species mechanism in one block; a 2-SM cluster doubles the budget instead ([[Thread Block Clusters and Distributed Shared Memory]], [[Mixed-Precision Iterative Refinement and HPL-MxP]]).

Sewerin and Rigopoulos's claim of "up to about 200 species without losing occupancy" was for their own (pre-Hopper, OpenCL) setup ([Sewerin & Rigopoulos](https://spiral.imperial.ac.uk/handle/10044/1/18757)); the table shows why the answer is hardware-specific. On consumer Blackwell (CC 12.x, at most 100 KB shared per block) every row above drops by half or more ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)).

### The Iterative Variant - Ginkgo's One Block per System

Ginkgo's batched solvers take the opposite memory decision: the matrix stays in global memory and only the solver's vectors use shared memory.

- **Mapping.** "it is efficient to assign the solution of one batch entry to one thread block"; the solver runs as a single kernel with the iteration loop inside, and solver, SpMV and preconditioner are templated so the compiler inlines them ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)).
- **Memory priority.** "we always allocate the matrix and right-hand side in global memory" (cached in L1); vectors used by the SpMV get shared memory first, then other work vectors, and the rest spill to global. For BiCGSTAB's nine vectors on a V100, six went to shared memory ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). The SYCL port decides "at runtime how many vectors can be allocated" from the matrix size and the device's capacity ([SYCL port](https://ar5iv.labs.arxiv.org/html/2308.08417)).
- **Formats and warps.** BatchCsr gives each row a warp; BatchEll gives each row a thread and stores values column-major for coalescing. Average warp utilization was 98.2% for ELL against 75.1% for CSR on a V100 ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)).
- **Per-system stopping.** Each system stops at its own tolerance; running until "the 'worst' system has converged" is what the design avoids ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)).
- **Numbers.** On 992-row fusion-plasma matrices, BatchCsr BiCGSTAB was "approximately 10 to 30 times faster" than cuSOLVER's batched sparse QR ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). On PeleLM matrices of 22, 33, 54 and 144 unknowns, the SYCL version on Intel's Max 1550 beat the CUDA version on H100 by 2.4× on average ([SYCL port](https://ar5iv.labs.arxiv.org/html/2308.08417)). In Pele, batched linear solvers give "as much as 10x speedup over non-batched" ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf)).

*Why the matrix stays global:* BiCGSTAB's nine vectors at $m = 144$ take $9 \times 144 \times 8 = 10{,}368$ bytes, about 10 KB, so many systems' vectors fit on one SM; the dense matrix would be $144^2 \times 8 = 165{,}888$ bytes, 162 KB, one system per SM. A sparse matrix read once per SpMV from L1 or L2 is the better use of the space. In SUNDIALS today this block-per-system solve sits under a host-driven lockstep integrator, so the per-system stopping applies to the linear solve, not to the time steps ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf), [[Krylov Solvers on GPUs]]).

**The CAMP experiment.** Guzman et al. moved CAMP's atmospheric chemistry linear solve (about 156 species per cell, a BiCG solver) to a V100 and compared mappings. "One-cell" (a launch per cell) was about 2× *slower* than CPU KLU; "Multi-cells" (all cells in one system, convergence checked on the CPU) reached 17×; "Block-cells (N)" (as many whole cells per block as fit, 6 cells in 924 threads) 27×; and "Block-cells (1)", "the number of threads per block corresponds to the number of species", 35× over one core and up to 50% faster than 40 MPI ranks. "the speedup decreases linearly as the block size increases": grouping cells in a block makes them share a convergence test, so iterations rise, a small-scale version of the lockstep penalty ([Guzman et al.](https://arxiv.org/html/2405.17363v1)).

### Warp-per-Cell and Several Cells per Block

For small $m$, a whole block per cell wastes threads (the $m = 20$ row above uses 20 of 32 lanes and hits the 32-block limit). Two variants pack better:

- **Warp per cell.** Lane $i$ owns row $i$ (or rows $i$ and $i+32$), kept in registers; pivot search is a shuffle reduction and the only synchronization is the warp itself. MAGMA's tiny-LU path is register-resident up to $n = 32$ ([Abdelfattah et al.](https://hpcg.icl.utk.edu/files/publications/2018/icl-utk-1237-2018.pdf)). A 32 × 32 FP64 row is 64 registers per lane before any other state, which caps residency through the register term of the budget ([[Register Pressure and Spilling]]).
- **Several cells per warp or block.** MAGMA-custom in the CEA study packs $\lfloor 32/T \rfloor$ systems per warp with $T$ threads each: "For n = 12, a warp solves two systems and wastes only 8 lanes" ([Chenaille et al.](https://arxiv.org/pdf/2609.15217)). cuSolverDx's `BatchesPerBlock` does the same at block level ([cuSolverDx](https://docs.nvidia.com/cuda/cusolverdx)). For integrators the catch is control flow: cells packed into one warp diverge again when their step decisions differ, so packing suits the linear-algebra kernel more than the whole integrator.

### Team-Level Integrators in Kokkos (TChem and Tines)

Sandia's Tines provides batch parallelism over many samples and "Kokkos nested team-level parallelism to solve a single instance of the problem", including "A team-parallel Newton solver" and an L-stable TrBDF2 integrator in which "each sample can adjust its own time step size" ([Tines](https://github.com/sandialabs/tines)). Jacobians are forward differences by default or analytic through Sacado automatic differentiation ([Tines](https://github.com/sandialabs/tines)).

On GPUs a team is a block. TChem-atm describes the team size and vector size as "cast as the x and y dimension of each CUDA block", but in the Kokkos backend itself vector lanes are `threadIdx.x` and team threads `threadIdx.y` ([Gayatri et al.](https://www.osti.gov/servlets/purl/2224192)), so a team of 16 with vector length 32 is a 512-thread block of 16 full warps ([[Kokkos Hierarchical Parallelism for Batched Solvers]]). TChem-atm v2.0.0 found a team size of 16 and vector length of 32 best on an H100 and team 64 × vector 16 on an MI250X (CVODE-GMRES, 1,000 particles), with the best H100 setting "within a factor of 2 faster than the Kokkos:AUTO configuration"; right-hand-side evaluation at $10^6$ particles ran 2.3× (H100) and 5× (MI250X) faster than an EPYC 7763 node ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf), [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]]). The paper reports no shared-memory layout for the Newton matrix and lists "improved memory layout" as future work.

### Scheduling Uneven Cells

Block-per-cell turns per-lane divergence into per-block imbalance, which the hardware scheduler handles well: a finished block's slot is refilled by the next waiting block. Two effects remain:

- **The tail.** When the last few stiff cells run, most SMs sit idle. Launching the expected-hardest cells first (sort by a stiffness proxy such as last step's Newton count or temperature) shortens the tail ([[Segmented Reductions and Sorts on GPUs]]).
- **Persistent blocks.** A grid sized to the resident limit, with blocks pulling cell indices from an atomic counter, avoids re-launch costs and lets a block keep mechanism tables in shared memory across cells ([[Persistent Kernels and Stream-K]], [[Work Stealing and Dynamic Load Balancing]], [[Persistent Work-Queue Kernels for Uneven Independent Problems]]).

Stone and Davis's crossover is the same effect seen from the other side: with few cells (around $10^3$) a per-block design fills the GPU and per-thread cannot; with many (above about $10^4$) per-thread has enough cells to hide its latency ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)).

## ***Where It Is Now***
---
*As of December 2026, one-block-per-system batched linear solvers are in production through Ginkgo and SUNDIALS, and team-level integrators ship in Kokkos libraries. A full BDF integrator per CUDA block with a shared-memory Newton matrix, benchmarked on Hopper-class GPUs, was not found.*

- **Linear solves, yes.** SUNDIALS v7.5.0 (announced Sep 29, 2025) ships the Ginkgo batched solver and matrix types ([release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk)); the integrator around them is still host-driven lockstep ([[Batched Stiff Chemistry Integration on GPUs]]).
- **Team-level integrators, yes.** TChem-atm v2.0.0 (GMD, Feb 11, 2026) runs Tines TrBDF2 and CVODE variants with Kokkos teams mapped to CUDA and HIP blocks on DeltaAI (H100) and Frontier (MI250X), but its benchmarks are "based on a single-cell configuration" and do not yet "fully exploit the parallelism" ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)).
- **The newest full integrator went per-thread.** KROME-X (Oct 2026) chose one thread per cell for its BDF and found GPU memory, not arithmetic, limited large networks ([KROME-X](https://arxiv.org/pdf/2610.28917)). It does not discuss warp- or block-per-cell alternatives.
- **Device libraries make the pieces easy.** cuSolverDx factors small dense matrices inside a user kernel with thread, block and (experimental) cluster contexts, which is the LU half of a block-per-cell integrator ([cuSolverDx](https://docs.nvidia.com/cuda/cusolverdx), [[Device-Side Math Libraries (MathDx)]]).
- **Lower precision is arriving per-thread first.** A 2026 EMAC/MEDINA preprint runs KPP Rosenbrock chemistry kernels in FP32 on A100s: 42–45% faster kernels, about 30% faster chemistry in production, species mass differences below 0.004% ([Sophocleous et al.](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf)). In a block-per-cell design FP32 factors would also double how many cells fit (worked above).

## ***Trade-offs & Open Problems***
---
*Block-per-cell wins when cells are uneven and medium-sized and there are only thousands of them; it loses when cells are tiny (per-thread is better) or huge (the matrix no longer fits). Its real limit is low occupancy from big shared-memory footprints.*

| Situation | Better fit | Why |
|---|---|---|
| $m \lesssim 32$, many cells | Thread per cell, matrix in registers | No barriers; MAGMA and CEA results favour register-resident per-thread solves |
| $32 < m \lesssim 160$ (FP64, Hopper), uneven stiffness | Block per cell, dense LU in shared memory | No divergence; matrix stays on chip |
| Same range, sparse Jacobian, many cells | Block per system iterative (Ginkgo style) | Small shared footprint, many systems per SM |
| $10^3$ cells or fewer | Block per cell | Per-thread cannot fill the GPU (Stone and Davis) |
| $m \gtrsim 200$, or identical cells | Lockstep batched library or CPU | Matrix exceeds one block; lockstep loses nothing when cells agree |

**Open problems**

- **Occupancy vs footprint.** At $m = 54$ only 22% of warp slots are filled, and each block spends most of its time at barriers. Whether that hides enough latency against a per-thread solver with 100% occupancy but L2-bound matrices has not been measured on Hopper in any source found.
- **No modern head-to-head.** The per-block vs per-thread comparisons (Stone and Davis, Sewerin and Rigopoulos, Curtis et al.) predate Volta's independent thread scheduling, large shared memory and clusters. A benchmark of all four granularities on one mechanism set would settle the middle range.
- **Sparse block LU.** Chemistry Jacobians are sparse; a level-scheduled static-pivot LU per block would cut both flops and barriers, but its depth depends on the mechanism's elimination tree ([[Level-Scheduled Sparse LU Inside One Thread Block]], [[Sparse Triangular Solve Kernels]]).
- **Keeping $J$ on chip.** CVODE rebuilds $M$ from a saved $J$ when only $\gamma$ changes; keeping $J$ in shared memory halves residency, while keeping it in global memory adds traffic at every rebuild. The right split is mechanism-dependent.
- **Packing vs divergence.** Several cells per block raise utilization for small $m$ but share control flow again; CAMP saw iterations rise as cells per block grew ([Guzman et al.](https://arxiv.org/html/2405.17363v1)). Lane compaction between steps is one way out ([[Desynchronizing vmapped While-Loops]]).
- **Portability.** Shared memory per block ranges from 227 KB (Hopper, data-center Blackwell) to 100 KB (consumer Blackwell), and AMD GPUs have their own LDS limits, so a design tuned for one GPU's $m$ limit can lose half its residency or more on another ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [[ROCm and HIP]]).

## ***Resources***
---
*Start with Curtis et al.'s survey section for the per-block history, then Kashi et al. for the block-per-system solver design, then Guzman et al. and TChem-atm for recent block and team mappings.*

- [Curtis, Niemeyer & Sung, GPU-based stiff chemical kinetics integration methods (arXiv 1607.03884)](https://ar5iv.labs.arxiv.org/html/1607.03884): per-block vs per-thread, Stone and Davis, Sewerin and Rigopoulos.
- [Sewerin & Rigopoulos, A methodology for the integration of stiff chemical kinetics on GPUs (Combust. Flame 2015)](https://spiral.imperial.ac.uk/handle/10044/1/18757): per-block Radau5 in OpenCL.
- [Kashi et al., Batched sparse iterative solvers on GPU for fusion plasma (2022)](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf): Ginkgo's one-block-per-system design.
- [Ginkgo batched solvers on Intel GPUs with SYCL (arXiv 2308.08417)](https://ar5iv.labs.arxiv.org/html/2308.08417): PeleLM matrices, shared-memory vector allocation.
- [Aggarwal et al., Batched sparse iterative solvers for computational chemistry (ScalA 2021)](https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/).
- [LLNL CSE25 talk on SUNDIALS linear solvers](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf) and [SUNDIALS v7.5.0 release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk).
- [Guzman et al., Optimized thread-block arrangement for atmospheric chemistry (arXiv 2405.17363)](https://arxiv.org/html/2405.17363v1): Block-cells(1) vs Block-cells(N).
- [Tines](https://github.com/sandialabs/tines) and [TChem-atm v2.0.0 (GMD 2026)](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf): team-level Newton and TrBDF2.
- [Abdelfattah, Tomov & Dongarra, Progressive optimization of batched LU (2018)](https://hpcg.icl.utk.edu/files/publications/2018/icl-utk-1237-2018.pdf): register-resident tiny LU.
- [Chenaille et al., Many tiny general linear systems on GPUs (arXiv 2609.15217)](https://arxiv.org/pdf/2609.15217): thread vs warp vs block mappings for $n \le 32$ on H100.
- [cuSolverDx documentation](https://docs.nvidia.com/cuda/cusolverdx): block-level LU inside your kernel.
- [KROME-X (arXiv 2610.28917)](https://arxiv.org/pdf/2610.28917) and [SUNDIALS for many independent ODEs (arXiv 2405.01713)](https://arxiv.org/html/2405.01713v1): the per-thread and lockstep reference points.
- [CUDA Programming Guide, Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html): the per-SM limits used in the worked examples.
- [Sophocleous et al., FP32 chemical kinetics in EMAC (EGUsphere 2026)](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf).

## ***Related Notes***
---
*The chemistry and ODE notes give the context; the hardware notes explain the budget this design lives inside.*

- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — Team size, vector length and scratch levels for team-per-cell solvers.
- [[Batched Stiff Chemistry Integration on GPUs]] — Lockstep CVODE vs per-thread BDF for reacting flows; this note fills its middle-size gap.
- [[Batched Adaptive ODE Solvers on GPUs]] — Joint, lockstep and per-thread batching for any ODE.
- [[Batched Small-Matrix Linear Algebra]] — Per-thread, per-block and blocked batched factorizations.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx thread, block and cluster solvers.
- [[Dense LU and Cholesky Factorization on GPUs]] — Pivoting and right-looking LU.
- [[Krylov Solvers on GPUs]] — BiCGSTAB and GMRES behind Ginkgo's batched solvers.
- [[Sparse Triangular Solve Kernels]] — Level scheduling for sparse factors and solves.
- [[Shared Memory and Bank Conflicts]] — Where the Newton matrix lives.
- [[Occupancy and Latency Hiding]] — Why 22% occupancy can still be enough, or not.
- [[Register Pressure and Spilling]] — Why per-thread Newton matrices leave registers.
- [[GPU Memory Hierarchy]] — L1, shared memory and L2 sizes used above.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles for pivot search; divergence this design avoids.
- [[Cooperative Groups]] — Block and warp tiles as explicit synchronization scopes.
- [[Thread Block Clusters and Distributed Shared Memory]] — One cell across several SMs.
- [[Parallel Reduction and Scan]] — Block WRMS norms and argmax.
- [[Segmented Reductions and Sorts on GPUs]] — Summing reaction rates by species; sorting cells by stiffness.
- [[Persistent Kernels and Stream-K]] — Persistent blocks pulling cells from a queue.
- [[Work Stealing and Dynamic Load Balancing]] — Balancing uneven cells.
- [[Memory Coalescing]] — Loading cell state into a block.
- [[Read-Only Data Cache and Load Cache Hints]] — Mechanism tables shared by all cells.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — Kokkos teams in Tines and TChem.
- [[ROCm and HIP]] — Smaller LDS budgets on AMD.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — FP32 factors with FP64 correction.
- [[Chemical Kinetics Code Generation for GPUs]] — Generated rates, Jacobians and static-pivot LU; all assume one cell per thread today.
- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, refactorization and generated static-pivot LU; the library alternative to a per-block factorization.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — The sparse, static-pivot replacement for the dense block LU above.
- [[Desynchronizing vmapped While-Loops]] — Planned: regrouping lanes with different trip counts.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Atomic cell counters, longest-first ordering by a stiffness proxy and relaunch-on-unfinished, compared.
- [[Masked and Early-Exit Batched Solvers]] — Why one block per system makes early exit free.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — The rate function on a warp per cell: reaction rounds, reduction into species, cells needed to fill a GPU.
