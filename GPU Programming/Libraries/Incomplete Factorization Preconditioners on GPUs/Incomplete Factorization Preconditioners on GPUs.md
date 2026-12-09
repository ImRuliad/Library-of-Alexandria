---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - sparse
  - preconditioning
  - ilu
  - incomplete-cholesky
  - triangular-solve
  - krylov
aliases:
  - ILU on GPUs
  - Incomplete LU on GPUs
  - Incomplete Cholesky on GPUs
  - ParILU
  - ParILUT
  - ISAI
status: complete
sources:
  - https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf
  - https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf
  - https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf
  - https://hgpu.org/?p=12082
  - https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf
  - https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf
  - https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf
  - https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf
  - https://icl.utk.edu/files/publications/2018/icl-utk-1343-2018.pdf
  - https://arxiv.org/pdf/2611.00552
  - https://docs.nvidia.com/cuda/cusparse/legacy-api/preconditioners-reference.html
  - https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support
  - https://rocmdocs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__scsritilu0__compute.html
  - https://kokkos.org/kokkos-kernels/docs/API/sparse/par_ilut.html
  - https://arxiv.org/html/2506.05793v2
  - https://hypre.readthedocs.io/en/latest/solvers-ilu.html
  - https://arxiv.org/pdf/2303.08881
  - https://arxiv.org/html/2309.11488v2
  - https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/
  - https://link.springer.com/doi/10.1007/BF01932738
  - https://arxiv.org/html/2401.17957v2
  - https://arxiv.org/html/2403.13123v4
  - https://arxiv.org/abs/2305.16368v3
  - https://arxiv.org/html/2611.16106v1
  - https://github.com/NVIDIA/AMGX
  - https://icl.utk.edu/files/print//ginkgo-sc25.pdf
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#ILU(0), ILU(k), ILUT and IC in One Table|ILU(0), ILU(k), ILUT and IC in One Table]]
    - [[#Two Sequential Phases - Factor and Solve|Two Sequential Phases - Factor and Solve]]
    - [[#Worked Example - Level Sets on a 3D Poisson Matrix|Worked Example - Level Sets on a 3D Poisson Matrix]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Exact Route 1 - Level Scheduling|Exact Route 1 - Level Scheduling]]
    - [[#Exact Route 2 - Reordering and Multicoloring|Exact Route 2 - Reordering and Multicoloring]]
    - [[#Iterative Factorization - ParILU as a Fixed Point|Iterative Factorization - ParILU as a Fixed Point]]
    - [[#Threshold ILU on a GPU - ParILUT|Threshold ILU on a GPU - ParILUT]]
    - [[#Iterative Triangular Solves - Jacobi Sweeps|Iterative Triangular Solves - Jacobi Sweeps]]
    - [[#Approximate Inverses of the Factors - ISAI|Approximate Inverses of the Factors - ISAI]]
    - [[#Block, Domain-Decomposition and Diagonal Variants|Block, Domain-Decomposition and Diagonal Variants]]
    - [[#Low Precision Factors|Low Precision Factors]]
    - [[#Libraries|Libraries]]
    - [[#Choosing an Approach|Choosing an Approach]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Incomplete LU (ILU) and incomplete Cholesky (IC) are the classic general-purpose preconditioners for [[Krylov Solvers on GPUs|Krylov solvers]], and both of their phases, building the factors and applying them with two triangular solves, are sequential by nature. GPU practice is a menu of ways to buy parallelism: schedule the dependencies, reorder them away, or replace exact steps with a few cheap parallel sweeps.*

- **What it is.** Factor $A \approx LU$ but keep only the nonzeros in a chosen pattern (ILU(0): the pattern of $A$; ILU($k$): fill up to level $k$; ILUT: drop by size). Applying $M^{-1} = (LU)^{-1}$ means a forward solve with $L$ and a backward solve with $U$. IC is the symmetric version, $A \approx LL^T$ ([Saad, ch. 10](https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf)).
- **Why GPUs find it hard.** Row $i$ of a triangular solve needs every earlier row it touches, so parallelism is limited to independent "level sets". A median ILU(0) factor in a 91-matrix study has 529 of them, each a synchronization ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)). A 3D Poisson matrix in natural order has 298 levels of at most about 7,500 rows on a GPU that holds 270,000 threads ([[#Worked Example - Level Sets on a 3D Poisson Matrix|worked example]]).
- **Exact but scheduled.** Level scheduling (cuSPARSE `SpSV`, rocSPARSE, hipSPARSE) or reordering with multicoloring, which exposes more parallelism but changes the preconditioner and often its iteration count.
- **Iterative factorization.** Chow and Patel's fine-grained ILU (ParILU) treats each factor entry as an unknown in a fixed-point equation and updates all of them in parallel; a few sweeps match the exact factor's quality. On a K40 this was 2.0x to 28.9x faster than cuSPARSE's level-scheduled IC ([Chow, Anzt, Dongarra](https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf)). ParILUT adds threshold dropping and runs on GPUs ([Anzt et al., IPDPS 2019](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf)).
- **Iterative triangular solves.** Replace each exact solve with a few Jacobi sweeps (one SpMV each) or with an incomplete sparse approximate inverse (ISAI) applied as an SpMV. ISAI gave the largest median speedups, 4.5x (ILU(0)) and 6.8x (ILU(1)) over hipSPARSE's exact solve, but every approximate method diverges on some matrices ([Dargaville and Pain, Nov 2026](https://arxiv.org/pdf/2611.00552)).
- **Where it is now (Dec 2026).** NVIDIA keeps improving the exact path (CUDA 13.5's `SpSV` ALG2 is 2.7x faster by geomean than ALG1; [NVIDIA, Nov 4 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)) while its old `csrilu02`/`csric02` routines are deprecated. Iterative ILU ships in Ginkgo, Kokkos Kernels, rocSPARSE and hypre, and the open question is robustness, not speed.

## ***The Problem***
---
*ILU is what people reach for when a matrix is too irregular for multigrid and too big to factor exactly. Its strength, capturing the coupling between unknowns, is exactly what makes it sequential.*

Where ILU and IC are the default: reservoir simulation (OPM Flow ships ILU(0) and DILU; [SPE J. 2025](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/)), circuit and power-grid matrices, convection-dominated CFD, Helmholtz and other indefinite problems, the subdomain solver inside domain decomposition ([hypre ILU](https://hypre.readthedocs.io/en/latest/solvers-ilu.html)), and smoothers inside [[Algebraic Multigrid on GPUs|multigrid]] for hard problems. Diagonal (Jacobi) preconditioning is fully parallel but weak; multigrid is excellent on elliptic PDEs but needs structure ILU does not.

The cost is two sequential phases:

| Phase | What it does | When it runs | Sequential because |
|---|---|---|---|
| Symbolic setup | Decide the pattern (fill levels or thresholds), find level sets | Once per sparsity pattern | Fill depends on earlier elimination steps |
| Numeric factorization | Compute values of $L$, $U$ | Once per matrix (every Newton step or time step) | Row $i$ is eliminated using rows $k < i$ |
| Apply $M^{-1}r$ | Solve $Ly = r$, then $Uz = y$ | Every Krylov iteration | Each $y_i$ needs the $y_j$ it depends on |

The apply phase runs in every iteration, so its cost multiplies by the iteration count. In a well-tuned GPU Krylov loop the SpMV and vector updates run near [[Roofline Model and Arithmetic Intensity|bandwidth peak]]; if the two triangular solves run at a few percent of bandwidth, they dominate the solve. Naumov's 2011 report for NVIDIA noted that the solve runs many times per preconditioned solve and that "the parallelism available during the solve phase depends highly on the sparsity pattern"; it also found MKL beat cuSPARSE on a single solve, with the GPU winning only once the analysis was amortized over many solves ([Naumov 2011](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf)).

## ***Foundations***
---
*What the variants of ILU are, why both phases are sequential, and a worked example that shows how little of a GPU a level-scheduled triangular solve can use.*

### ILU(0), ILU(k), ILUT and IC in One Table

Gaussian elimination on a sparse matrix creates **fill-in**: zeros of $A$ that become nonzeros of $L$ and $U$. An incomplete factorization keeps only fill in an allowed set $S$ and throws the rest away, so $A = LU - R$ with a residual $R$ that is zero on $S$ ([Saad, ch. 10](https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf)).

| Variant | Pattern $S$ | Memory | Quality | GPU notes |
|---|---|---|---|---|
| ILU(0) / IC(0) | Pattern of $A$ | Same as $A$ | Weakest of the family | The only variant in cuSPARSE's legacy API (`csrilu02`, `csric02`) |
| ILU($k$) / IC($k$) | Fill whose "level" (length of the elimination path that created it) is at most $k$ | Grows fast with $k$ | Better with $k$ | Symbolic phase on the CPU in most libraries; hypre, Kokkos Kernels SPILUK |
| ILUT($\tau$, $p$) / ICT | Keep entries larger than $\tau$, at most $p$ per row | Chosen by $p$ | Adapts to values, best for hard matrices | Selection of large entries is a sort or [[Top-k and Sampling Kernels\|top-$k$]] problem; ParILUT on GPUs |
| DILU | Off-diagonals of $L$, $U$ equal to $A$'s; only a modified diagonal is computed | One extra vector | Below ILU(0), often close | Cheap to store; OPM Flow found it matched ILU(0) with much less memory ([SPE J. 2025](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/)) |

IC needs a symmetric positive definite (SPD) matrix and can still break down: a pivot can come out negative or zero even when $A$ is SPD, which libraries patch with diagonal shifts or "boost" values (cuSPARSE's `csrilu02_numericBoost`; [cuSPARSE](https://docs.nvidia.com/cuda/cusparse/legacy-api/preconditioners-reference.html)).

### Two Sequential Phases - Factor and Solve

The ILU(0) factorization in its row-by-row (IKJ) form:

```text
for i = 2..n:                       # rows in order
  for k < i with (i,k) in S:        # earlier rows that row i touches
    a[i,k] = a[i,k] / a[k,k]        # multiplier l_ik
    for j > k with (i,j) in S:
      a[i,j] -= a[i,k] * a[k,j]     # update the rest of row i, inside the pattern only
```

Line by line: row $i$ is eliminated using rows $k < i$ that are already finished; the multiplier is stored in place as $l_{ik}$; the update touches only positions inside $S$, which is what makes it "incomplete". The dependency is the outer loop: row $i$ cannot start until every row $k$ it references is done.

The apply phase has the same shape. Forward substitution with unit-diagonal $L$:

$$y_i = r_i - \sum_{j < i,\ (i,j) \in S} l_{ij}\, y_j .$$

Plain reading: $y_i$ needs every earlier $y_j$ in its row. Draw an arrow $j \to i$ for each nonzero $l_{ij}$; the result is a directed acyclic graph, and the rows at the same depth in it (the **level sets**) can be solved in parallel. The number of levels is the length of the longest dependency chain, and each level costs at least one synchronization ([[Sparse Linear Algebra on GPUs#Sparse Triangular Solve|SpTRSV]]).

### Worked Example - Level Sets on a 3D Poisson Matrix

Take the 7-point Laplacian on a $100 \times 100 \times 100$ grid in natural ($x$ fastest) order: $n = 10^6$ unknowns. ILU(0) keeps $A$'s pattern, so each interior row of $L$ has 3 off-diagonal entries (the neighbors at $i-1$, $j-1$, $k-1$).

**Levels.** Unknown $(i, j, k)$ depends on its three "earlier" neighbors, so its level is $i + j + k$. Levels run from 0 to 297: **298 level sets**, averaging $10^6 / 298 \approx 3{,}400$ rows. The largest is the middle diagonal plane, about $\tfrac{3}{4} \times 100^2 = 7{,}500$ rows.

**Parallelism available.** An H100 SXM has 132 SMs with up to 2,048 resident threads each, about 270,000 threads. The widest level fills under **3%** of them; most levels fill about 1%.

**Bytes.** Per row of $L$: 3 values (24 B) + 3 column indices (12 B) + row pointer (4 B) + read $r_i$ (8 B) + write $y_i$ (8 B) = 56 B, with neighbor $y_j$ reads served from cache. At 3.35 TB/s ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)) the whole forward solve could take

$$t_{\text{bandwidth}} = \frac{10^6 \times 56\ \text{B}}{3.35\ \text{TB/s}} \approx 17\ \mu\text{s}.$$

**Synchronizations.** Level scheduling needs a barrier (a kernel boundary or a grid-wide sync) after each level. Assume about 2 µs per level, an illustrative figure for a launch or [[Forward Progress and Inter-Block Synchronization|grid barrier]]:

$$t_{\text{levels}} \approx 298 \times 2\ \mu\text{s} \approx 600\ \mu\text{s}.$$

So the forward solve is about **35 times slower** than its bandwidth bound, and the backward solve with $U$ is the same again: about 1.2 ms per preconditioner apply. For comparison, the SpMV with $A$ (7 values, 7 indices, row pointer, read and write: about 104 B per row) takes about 31 µs. **The preconditioner costs as much as roughly 38 SpMVs.**

Three ways out, each covered below, with the same back-of-envelope model:

| Approach | Syncs per $L$ solve | Time per $L$ solve (model) | What you give up |
|---|---|---|---|
| Level-scheduled exact solve | 298 | ≈ 600 µs | Nothing numerically |
| Red-black reordering, exact solve | 2 (all red rows have no lower neighbors; black rows depend only on red) | ≈ 17 µs + 2 syncs ≈ 21 µs | A different, usually weaker ILU(0) |
| 3 Jacobi sweeps instead of the solve | 3 (one SpMV-like pass each, ≈ 64 B per row) | ≈ 3 × 19 µs ≈ 57 µs | Exactness: the solve becomes approximate |

```mermaid
xychart-beta
    title "Modelled forward-solve time, 1M-row 3D Poisson ILU(0), H100 (µs)"
    x-axis ["Level-scheduled", "Red-black exact", "3 Jacobi sweeps", "SpMV with A"]
    y-axis "µs" 0 --> 650
    bar [600, 21, 57, 31]
```

Plain reading: the exact natural-order solve is latency-bound, not bandwidth-bound; every faster option either changes the preconditioner (ordering) or approximates its application (sweeps). Which loses fewer Krylov iterations depends on the matrix, which is why the rest of this note exists.

## ***How We Got Here***
---
*ILU is a 1970s CPU idea. GPU work first tried to schedule its dependencies (2011 to 2012), then, from 2015, gave up exactness and replaced both phases with parallel fixed-point sweeps. The 2020s are about robustness, threshold variants and vendor support.*

```mermaid
timeline
    title Incomplete factorization on GPUs
    1977 : Meijerink and van der Vorst - IC preconditioned CG
    1989 : Duff and Meurant - ordering changes PCG iteration counts significantly
    1994 : Saad - ILUT dual-threshold factorization
    2011-2012 : Naumov (NVIDIA) - level-scheduled triangular solve and ILU0/IC0 in cuSPARSE
    2015 : Chow and Patel - fine-grained parallel ILU : GPU version, 2-29x over cuSPARSE IC : Jacobi sweeps for ILU triangular solves
    2016 : Synchronization-free SpTRSV (Liu et al)
    2018 : ISAI : ParILUT on multicore
    2019 : ParILUT on GPUs (K40, P100, V100)
    2023 : hypre two-level GPU ILU with Schur complement
    2024 : Scott and Tuma - IC in half precision
    2025 : OPM Flow GPU ILU0 and DILU, up to 2.92x per linear solve : FastILU on H100 in ShyLU-node
    2026 : Dargaville and Pain - ISAI vs Jacobi vs polynomials vs AIRG on MI250X : CUDA 13.5 SpSV ALG2
```

- **1977 to 1994, the method.** Incomplete Cholesky as a CG preconditioner (Meijerink and van der Vorst), ILU($k$) by levels of fill, and Saad's dual-threshold ILUT; Saad's book is the standard account ([Saad, ch. 10](https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf)). Already in 1989 Duff and Meurant showed that the ordering of the unknowns, which is the main lever for parallelism, changes PCG iteration counts "significantly" ([BIT 29(4)](https://link.springer.com/doi/10.1007/BF01932738)).
- **2011 to 2012, schedule the dependencies.** Naumov's NVIDIA reports built the level-set analysis that cuSPARSE still uses: an analysis phase groups independent rows into levels, reused by both the factorization and the triangular solves. On a Tesla C2050 the factorization averaged "more than 2.8×" over 4-thread MKL and the whole preconditioned solver about 2x, but whole-solver speedups ranged from 0.52x to 4.16x, the analysis sometimes cost more than the factorization, and IC ran about 30% slower than ILU on the GPU ([Naumov 2012](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf)).
- **2015, give up exactness.** Chow and Patel showed that "all nonzeros in the incomplete factors can be computed in parallel and asynchronously", and that unlike earlier parallel ILUs the method "does not depend on reordering the matrix" ([Chow and Patel](https://hgpu.org/?p=12082), SIAM J. Sci. Comput. 37(2), 2015). The GPU version followed at ISC 2015 ([Chow, Anzt, Dongarra](https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf)), and Jacobi sweeps for the triangular solves at Euro-Par 2015 ([Anzt, Chow, Dongarra](https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf)).
- **2016 to 2019, more parallel pieces.** Synchronization-free SpTRSV made the exact solve faster ([[Sparse Linear Algebra on GPUs#Sparse Triangular Solve|SpTRSV]]); ISAI replaced the solves with SpMVs ([Anzt et al., Parallel Computing 71, 2018](https://icl.utk.edu/files/publications/2018/icl-utk-1343-2018.pdf)); ParILUT brought threshold ILU onto the fixed-point engine ([SISC 2018](https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf)) and then onto GPUs ([IPDPS 2019](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf)).
- **2023 to 2026, production and robustness.** hypre's GPU ILU inside domain decomposition ([arXiv 2303.08881](https://arxiv.org/pdf/2303.08881)), OPM Flow's GPU ILU(0)/DILU ([SPE J. 2025](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/)), Kokkos FastILU on H100 ([ShyLU-node](https://arxiv.org/html/2506.05793v2)), low-precision IC ([Scott and Tůma](https://arxiv.org/html/2401.17957v2)), and the first broad comparison of iterative triangular solves on a GPU ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)).

## ***How It Works***
---
*Two exact routes (schedule the dependencies, or reorder to shorten them) and four approximate ones (iterate the factorization, iterate the solves, invert the factors approximately, or drop coupling between blocks). Most production codes combine one choice for the factorization with another for the solve.*

### Exact Route 1 - Level Scheduling

The default in cuSPARSE, rocSPARSE and hipSPARSE; the kernels themselves are covered in [[Sparse Triangular Solve Kernels]]. An analysis pass computes the level of each row (a breadth-first traversal of the dependency graph), then the solve launches one parallel step per level ([Naumov 2012](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf)). Refinements:

- **Chaining small levels.** Naumov's implementation groups levels into "chains", running small levels with a single-block kernel and large ones with a multi-block kernel ([Naumov 2012](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf)). The benefit, as I read it, is that a run of tiny levels can then synchronize inside one block instead of paying a launch per level.
- **Synchronization-free.** Each row waits on an in-degree counter that its predecessors decrement with atomics, so there are no global barriers, only fine-grained waiting ([[Sparse Linear Algebra on GPUs#Sparse Triangular Solve|SpTRSV]], [[CUDA Memory Model and Atomics]]). This removes the per-level launch cost but not the dependency chain itself.
- **Reusing the analysis.** cuSPARSE splits `SpSV` into analysis and solve calls; the analysis is done once per pattern and the solve runs every iteration. The old `csrsv2`/`csrilu02` API had the same split, and its example code is annotated "replace with cusparseSpSV" ([cuSPARSE](https://docs.nvidia.com/cuda/cusparse/legacy-api/preconditioners-reference.html)).

The numeric ILU(0) factorization uses the same levels: rows in a level are eliminated in parallel, one level after another ([Naumov 2012](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf)). The [[#Worked Example - Level Sets on a 3D Poisson Matrix|worked example]] shows the ceiling: the time is set by the number of levels times the per-level latency, not by the bytes.

### Exact Route 2 - Reordering and Multicoloring

Instead of living with the dependency graph, change it. A **coloring** assigns each unknown a color so that no two coupled unknowns share one; numbering all unknowns of color 1 first, then color 2, and so on, makes each color's block of $L$ diagonal, so a triangular solve takes as many steps as there are colors. The 7-point stencil is 2-colorable (red-black), which turns the 298 levels of the worked example into 2. Computing a good coloring on the GPU is itself a parallel-graph problem ([[Parallel Graph Coloring, MIS and Matching on GPUs]]).

The catch is that ILU of a reordered matrix is a different preconditioner. The dropped fill depends on the order, and orderings that expose parallelism tend to drop the coupling that made ILU effective:

- Duff and Meurant found that iteration counts "can" differ significantly between orderings, including red-black ([BIT 1989](https://link.springer.com/doi/10.1007/BF01932738)).
- OPM Flow measured it directly on the NORNE reservoir model on a V100: graph-coloring ILU(0) needed **40,863** linear iterations against **22,626** for level scheduling, almost double, yet finished slightly faster (510 s vs 559 s) because each iteration was cheaper ([OPM Flow GPU study](https://arxiv.org/html/2309.11488v2)).

Multicoloring is also how Gauss-Seidel smoothers are made parallel, as in HPCG's multigrid ([[HPCG and HPG-MxP Optimization]], [[Algebraic Multigrid on GPUs]]). The general lesson: on a GPU a weaker preconditioner applied fast often beats a stronger one applied slowly, but only the iteration count on your matrix tells you which.

### Iterative Factorization - ParILU as a Fixed Point

Chow and Patel's idea: instead of eliminating row by row, treat every factor entry as an unknown and require that $LU$ matches $A$ on the pattern $S$:

$$(LU)_{ij} = \sum_{k=1}^{\min(i,j)} l_{ik}\, u_{kj} = a_{ij} \quad \text{for all } (i,j) \in S, \qquad l_{ii} = 1.$$

That is one nonlinear equation per nonzero. Solving each for "its own" unknown gives a fixed-point map ([Chow, Anzt, Dongarra](https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf)):

$$l_{ij} = \frac{1}{u_{jj}}\Big(a_{ij} - \sum_{k<j} l_{ik} u_{kj}\Big) \ \ (i > j), \qquad u_{ij} = a_{ij} - \sum_{k<i} l_{ik} u_{kj} \ \ (i \le j).$$

Plain reading: each entry is "$a_{ij}$ minus what the other entries already contribute". A **sweep** recomputes every entry from the current values of the others. All entries can be updated at once, one thread per nonzero, and no ordering is needed. The initial guess is the lower and upper triangle of $A$ after scaling to unit diagonal.

Tiny example: scale $A = \begin{bmatrix} 4 & -1 \\ -1 & 4 \end{bmatrix}$ to $\begin{bmatrix} 1 & -0.25 \\ -0.25 & 1 \end{bmatrix}$. Start from $u_{11} = 1$, $u_{12} = -0.25$, $l_{21} = -0.25$, $u_{22} = 1$. One sweep gives $u_{11} = 1$, $u_{12} = -0.25$, $l_{21} = -0.25 / 1 = -0.25$, $u_{22} = 1 - (-0.25)(-0.25) = 0.9375$, which is the exact factorization. In general an entry depends only on entries earlier in the elimination order, so a synchronous sweep makes the "earliest" entries exact first and fills in the rest wave by wave; the point is that a few sweeps already give a usable preconditioner (this wave reasoning is mine, from the equations).

One sweep in CUDA, one thread per nonzero, $L$ stored by rows and $U$ by columns so the sum is a merge of two sorted lists:

```cuda
__global__ void parilu_sweep(int nnz,
    const int* row, const int* col, const double* a,  // pattern S and values of A (COO)
    const int* l_ptr, const int* l_col, double* l_val, // strict lower L by rows (CSR), unit diagonal implied
    const int* u_ptr, const int* u_row, double* u_val, // upper U by columns (CSC), diagonal last in each column
    const int* slot)                                   // where entry t lives in l_val (i>j) or u_val (i<=j)
{
  int t = blockIdx.x * blockDim.x + threadIdx.x;
  if (t >= nnz) return;
  int i = row[t], j = col[t], m = min(i, j);
  double s = 0.0;
  int p = l_ptr[i], pe = l_ptr[i + 1];               // row i of L
  int q = u_ptr[j], qe = u_ptr[j + 1];               // column j of U
  while (p < pe && q < qe) {                         // sparse dot product over k < min(i,j)
    int kl = l_col[p], ku = u_row[q];
    if (kl == ku) { if (kl < m) s += l_val[p] * u_val[q]; ++p; ++q; }
    else if (kl < ku) ++p; else ++q;
  }
  if (i > j) l_val[slot[t]] = (a[t] - s) / u_val[u_ptr[j + 1] - 1]; // divide by u_jj
  else       u_val[slot[t]] = a[t] - s;
}
```

In plain words:

- **`int t = ...`**: thread $t$ owns nonzero $t$ of the pattern. Parallelism is the number of nonzeros (millions), regardless of the sparsity structure, which is the whole point.
- **The two pointers `p` and `q`**: walk row $i$ of $L$ and column $j$ of $U$, both sorted, like the merge step of merge sort, and multiply where the indices meet.
- **`if (kl < m)`**: only $k < \min(i, j)$ counts; this excludes the term that involves the entry being computed.
- **Last two lines**: the two fixed-point formulas. `u_val[u_ptr[j+1]-1]` is $u_{jj}$, the last entry of column $j$.
- **Reads and writes in place**: a thread may read a neighbor's old or new value depending on timing. That makes the sweep **asynchronous** (Gauss-Seidel-like where blocks run in order, Jacobi-like within a block). The method tolerates it and the ISC paper ran it this way; the price is that results are not bitwise reproducible. A synchronous variant writes to a second copy.

How well it works ([Chow, Anzt, Dongarra, ISC 2015](https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf); Tesla K40c, double precision, RCM-ordered SPD matrices, IC variant):

| Matrix | PCG iterations, exact IC | After 1 / 3 / 5 sweeps | cuSPARSE IC time | 5 sweeps time | Speedup |
|---|---|---|---|---|---|
| eco | 1,705 | 1,765 / 1,708 / 1,706 | 107 ms | 6.7 ms | 16.0x |
| thm | 1,398 | 1,613 / 1,341 / 1,403 | 454 ms | 15.7 ms | 28.9x |
| par | 393 | 636 / 494 / 435 | 131 ms | 6.1 ms | 21.6x |
| l3d (27-pt Laplacian, $64^3$) | 35 | 37 / 35 / 35 | 94 ms | 47.5 ms | 2.0x |

Plain reading: after about three sweeps the preconditioner is as good as the exact one on most matrices (par needs more), and the factorization is an order of magnitude faster. The smallest gain is on the regular 3D Laplacian, whose level sets are already wide. The asynchronous version usually converges faster than the synchronous one ([ParILUT paper](https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf)).

### Threshold ILU on a GPU - ParILUT

ILUT keeps the largest entries rather than a fixed pattern, which matters for hard, nonsymmetric matrices. ParILUT runs the fixed-point engine on a pattern that it keeps adapting ([Anzt, Chow, Dongarra, SISC 2018](https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf)):

```mermaid
flowchart LR
    I[Start: L, U = lower and upper of scaled A] --> C[Candidates: nonzeros of A and LU<br/>outside the current pattern]
    C --> A1[Add candidates,<br/>initial value = ILU residual r_ij]
    A1 --> S1[One fixed-point sweep]
    S1 --> T[Select threshold:<br/>drop the smallest entries<br/>to keep nnz fixed]
    T --> S2[Second sweep]
    S2 -->|repeat a few times| C
```

- **Candidates** are found with a product $L \cdot U$, an SpGEMM-shaped operation; the GPU version uses a two-pass count-scan-fill procedure ([[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]], [[Parallel Reduction and Scan]]).
- **Threshold selection** is a $k$-th largest element problem over all entries. The GPU version uses a sample-select (sample sort ideas with quickselect-style pruning, shared-memory atomics), and an approximate variant that skips the exact final step gave "only negligible quality differences", so it became the default ([IPDPS 2019](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf); see [[Top-k and Sampling Kernels]] and [[Sorting and Hashing on GPUs]]).
- **Results.** On K40, P100 and V100 the GPU ParILUT and the multicore one "outperform SuperLU's ILUT for all problems and all configurations"; moving from K40 to P100 gave 2 to 3x and V100 another 10 to 30%. Candidate search dominated the time, and for two matrices the GPU was slower than a 68-core KNL because of it ([IPDPS 2019](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf)). The SPD variant ParICT computes only $L$, saving up to half the work, and succeeded on some matrices where classical ICT broke down ([SISC 2018](https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf)).

Kokkos Kernels' `par_ilut` exposes the same algorithm with a `fill_in_limit` (a multiple of ILU(0)'s nonzero count) instead of a numeric threshold, and warns that `async_update` "makes the algorithm non-deterministic" ([Kokkos Kernels](https://kokkos.org/kokkos-kernels/docs/API/sparse/par_ilut.html)).

### Iterative Triangular Solves - Jacobi Sweeps

Fast factors do not help if the apply is still level-scheduled. The matching trick for the solve: approximate $Ly = r$ with a few Jacobi iterations ([Anzt, Chow, Dongarra, Euro-Par 2015](https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf)). For unit-diagonal $L$:

$$y^{(k+1)} = r + (I - L)\, y^{(k)}, \qquad y^{(0)} = r .$$

Plain reading: each sweep is one SpMV with the strictly lower part of $L$ plus a vector add, fully parallel. The iteration matrix $I - L$ is strictly lower triangular, so its spectral radius is zero and the iteration converges for any triangular system; in exact arithmetic it is exact after as many sweeps as there are level sets (my reading of the nilpotency, not a claim from the paper). Preconditioning only needs a rough solve, so 1 to 5 sweeps are typical.

Two warnings from the same paper: triangular factors are non-normal, so "the Jacobi method may diverge and cause overflow before converging" even though it converges asymptotically; and because the approximate solve is not a fixed linear operator when run asynchronously, the outer solver should be flexible (FGMRES) ([Euro-Par 2015](https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf)).

Measured on a K40: one Jacobi sweep took 0.10 ms against 7.84 ms for cuSPARSE's exact $L$ solve on matrix chp (about 78x), 0.66 vs 12.13 ms on a 3D Laplacian (about 18x), but 26.57 vs 4.65 ms on the $U$ factor of matrix dc, where very uneven row lengths unbalanced the SpMV ([Euro-Par 2015](https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf)). The SpMV kernel matters as much as the idea ([[Sparse Linear Algebra on GPUs]], [[Work Stealing and Dynamic Load Balancing]]).

Robustness at scale: across 91 matrices on an MI250X, Jacobi sweeps failed to solve 21 of the ILU(0) factor systems and 22 of the ILU(1) ones, the worst of the four methods compared ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)).

### Approximate Inverses of the Factors - ISAI

An **incomplete sparse approximate inverse** builds $M_L \approx L^{-1}$ with a prescribed sparse pattern, then applies the preconditioner as two SpMVs, $z = M_U (M_L r)$ ([Anzt, Huckle, Bräckle, Dongarra](https://icl.utk.edu/files/publications/2018/icl-utk-1343-2018.pdf)):

- **Definition.** Require $(I - L M_L)_{ij} = 0$ on the pattern $S$, usually the pattern of $L$ or of $|L|^k$. Each column $j$ of $M_L$ is then the solution of a small dense triangular system $L(J, J)\, m_j(J) = e_j(J)$, where $J$ is that column's pattern. With $S$ = diagonal, ISAI is Jacobi; with blocks, it is block-Jacobi.
- **GPU setup.** All those small systems are independent: a [[Batched Small-Matrix Linear Algebra|batched]] small triangular solve. The original GPU code capped each system at 32 entries, one warp, and generation fails for longer columns (67 of 316 SuiteSparse matrices with $S(|L|)$).
- **Apply.** Two SpMVs, or a few "relaxation steps" $y^{(s+1)} = r + (I - L M_L)\, y^{(s)}$ that converge faster than Jacobi.
- **Results.** On matrix tmt with ILU(0) and BiCGSTAB on a K80: exact solves took 98.53 s (1,490 iterations), ISAI with pattern $|L|^3$ took 12.79 s (1,719 iterations, 0.66 s setup), about 7.7x faster; 3-step Jacobi took 32.82 s. Where both worked, ISAI was "almost exclusively better" than Jacobi ([Parallel Computing 71, 2018](https://icl.utk.edu/files/publications/2018/icl-utk-1343-2018.pdf)).

The 2026 comparison on an AMD MI250X (one GCD, PETSc with the PFLARE library, hipSPARSE as the exact baseline, 91 matrices) puts these numbers in context ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)):

| Replacement for the exact solve | Median speedup, ILU(0) all / $n \ge 10^5$ | Median speedup, ILU(1) | Factor solves that failed, ILU(0) | Median setup, ILU(0) |
|---|---|---|---|---|
| Jacobi sweeps | 2.6x / 2.2x | 3.2x / 2.2x | 21 of 91 | none |
| GMRES polynomial (6th order) | 3.1x / 2.4x | 5.0x / 2.0x | 11 | 2.0 ms |
| ISAI | **4.5x / 2.7x** | **6.8x / 2.6x** | 3 | 7.2 ms |
| AIRG (reduction multigrid on the factor) | 1.3x / 1.2x | 2.2x / 2.2x | 2 | 185 ms |

Plain reading: the big speedups come from small problems, where the exact solve's hundreds of levels (median 529 for ILU(0), 828 for ILU(1)) are pure latency; on large problems everything lands around 2 to 2.7x. Robustness ranks the other way: AIRG was the only method whose iteration counts stayed flat under mesh refinement on Helmholtz and anisotropic problems, and ISAI diverged on most ILU(1) advection-diffusion factors. The authors' verdict: "which method is best therefore depends on whether robustness, solve time or memory use matters most".

### Block, Domain-Decomposition and Diagonal Variants

Two other ways to create parallelism, both by dropping coupling on purpose:

- **Block-Jacobi ILU.** Split the matrix into blocks, drop the couplings between them, and run an independent ILU in each. This is how most MPI codes already work (one block per rank), and on a GPU more blocks mean more parallel triangular solves. OPM Flow's 150-block variant beat the unblocked one on medium models (cuSPARSE on A100: 807 s vs 1,025 s on NORNE refined), but on the largest model the 150-block variant was slower than none ([OPM Flow GPU study](https://arxiv.org/html/2309.11488v2)).
- **Two-level (Schur complement) ILU.** hypre eliminates each subdomain's interior with ILU(0) and solves the interface (Schur complement) system approximately with a few GMRES steps, recovering global coupling that block-Jacobi drops. On a 3D Poisson problem it cut iterations from 229 (block-Jacobi ILU) to 175, and GPU versions were 1.2x to 3.4x faster than the CPU versions on P100 and V100 nodes; the authors found V100 triangular solves "considerably slower" than on P100, suspecting the factors were too small to fill the larger GPU ([arXiv 2303.08881](https://arxiv.org/pdf/2303.08881)).
- **DILU.** Keep $A$'s off-diagonals and compute only a modified diagonal $D$, so the preconditioner is $(D + L_A) D^{-1} (D + U_A)$ and costs one extra vector. OPM Flow's GPU ILU(0) and DILU (level sets, reordering, mixed precision, autotuning) performed similarly, with DILU using much less memory; the triangular solve reached up to 5.25x and the whole linear solver 2.92x over hipSPARSE or cuSPARSE references ([SPE J. 30(12), 2025](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/)).

### Low Precision Factors

The preconditioner only needs to be approximate, so storing and even computing it in low precision is natural, as with [[Krylov Solvers on GPUs#Mixed Precision Inside the Solver|block-Jacobi in FP16]]. The trap is breakdown: in FP16 an incomplete factorization can fail from small pivots and also from overflow in scaling and updates. Scott and Tůma's fixes are prescaling (in FP64), safe overflow checks and a global diagonal shift that is doubled after each breakdown; with those, "for well-conditioned problems, using fp16 arithmetic to compute the IC(0) factorization is often as good as using fp64 arithmetic", used inside CG-IR or GMRES-IR to recover FP64 accuracy ([Scott and Tůma, arXiv 2401.17957](https://arxiv.org/html/2401.17957v2); follow-up with look-ahead for ill-conditioned problems, [arXiv 2403.13123](https://arxiv.org/html/2403.13123v4)). Both are CPU studies; on a GPU the payoff would be halved bytes in a bandwidth-bound apply, the same logic as [[Mixed-Precision Iterative Refinement and HPL-MxP]].

### Libraries

| Library | Exact ILU / IC | Iterative or approximate variants | Notes |
|---|---|---|---|
| cuSPARSE (NVIDIA) | `csrilu02`, `csric02`, `bsrilu02` (ILU(0)/IC(0), level-scheduled), all marked [DEPRECATED] in the 13.4 docs, "will be removed in the next major release" | None; `SpSV`/`SpSM` for exact solves | CUDA 13.5 adds `SpSV` ALG2 (2.7x geomean over ALG1) and 2.79x faster analysis ([cuSPARSE docs](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html), [CUDA 13.5 blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)) |
| rocSPARSE / hipSPARSE (AMD) | `csrilu0`, `csric0` with level scheduling | `csritilu0`: "computes iteratively the incomplete LU factorization with 0 fill-ins", with tolerance and iteration cap ([rocSPARSE](https://rocmdocs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__scsritilu0__compute.html)) | The only vendor library with a fixed-point ILU built in ([[ROCm and HIP]]) |
| Ginkgo | ILU/IC | ParILU/ParIC, ParILUT/ParICT, ISAI | CUDA, HIP, SYCL backends; the Anzt group's own codes ([Ginkgo flyer](https://icl.utk.edu/files/print//ginkgo-sc25.pdf)) |
| Kokkos Kernels / Trilinos | SPILUK (level-set ILU($k$)) | `par_ilut`; FastILU and FastSpTRSV (Chow-Patel sweeps) in ShyLU-node | FastILU on an H100 factored 6.7x faster than standard ILU at level 4 on a small 3D elasticity problem, at the cost of 12 vs 6 GMRES iterations ([ShyLU-node](https://arxiv.org/html/2506.05793v2)) |
| hypre | ILU($k$), ILUT, Schur-complement and RAS variants | Iterative (Jacobi) triangular solves: "option zero refers to the iterative approach, which leads to good performance in GPUs" | Only BJ-ILU0 and GMRES-ILU0 run setup and solve fully on CUDA/HIP; other variants use host setup with factors in [[Unified Memory]] ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-ilu.html)) |
| PETSc + PFLARE | Through cuSPARSE, hipSPARSE, Kokkos | Jacobi, ISAI, GMRES polynomial and AIRG factor solves | The 2026 comparison's code ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)) |
| AMGX | ILU among its smoothers | | "Jacobi, Gauss-Seidel, Incomplete LU, Chebyshev Polynomial" ([AMGX](https://github.com/NVIDIA/AMGX)); uses coloring for parallel smoothers ([[Algebraic Multigrid on GPUs]]) |

### Choosing an Approach

```mermaid
flowchart TD
    Q1{Is the matrix elliptic-PDE-like?} -->|yes| AMG[Try AMG first<br/>Algebraic Multigrid on GPUs]
    Q1 -->|no, or AMG fails| Q2{Few level sets<br/>and many solves per setup?}
    Q2 -->|yes| EX[Exact ILU0 + level-scheduled SpSV]
    Q2 -->|no| Q3{Is robustness critical?}
    Q3 -->|yes| RB[Exact or multicolor ILU,<br/>or AIRG on the factors]
    Q3 -->|no, speed first| IT[ParILU / ParILUT factors<br/>+ ISAI or Jacobi solves, FGMRES]
    IT --> CHK{Iterations blow up<br/>or diverge?}
    CHK -->|yes| RB
```

Rules of thumb drawn from the sources above:

- **Count the levels first.** If an exact solve has tens of levels, level scheduling is fine and simplest; with hundreds or thousands on a small problem, the approximate methods win big ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)).
- **Refactor often? Iterate the factorization.** Newton and time-stepping codes refactor every step with the same pattern; ParILU warm-starts from the previous factors and needs only a sweep or two (Kokkos's `reuse_numeric_pattern` and hypre's setup reuse exist for this).
- **Always use a flexible outer solver** with asynchronous or iterative inner pieces, and watch for overflow in Jacobi sweeps.

## ***Where It Is Now***
---
*As of December 2026 the exact path is still getting faster from NVIDIA's side, the iterative path is packaged in every major open-source stack, and the research has moved from "can it be fast" to "when does it fail and what is robust".*

- **Vendor exact solves.** CUDA 13.5 (announced Nov 4, 2026) brought cuSPARSE `SpSV` ALG2, "2.7x faster solve performance than ALG1, measured by geometric mean", a 2.79x faster analysis phase and lower memory use ([NVIDIA blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)). NVIDIA has not published how ALG2 works. Meanwhile the legacy `csrilu02`/`csric02` factorizations are deprecated with removal promised in the next major release, and cuSPARSE's policy is that for deprecated APIs "performance issues are not always ensured" ([cuSPARSE 13.4](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html)). Code that factors with cuSPARSE should plan for another source of the ILU(0) factorization (its own kernel, Ginkgo, Kokkos Kernels, or an iterative one).
- **AMD ships the iterative factorization.** rocSPARSE's `csritilu0` makes Chow-Patel-style ILU(0) a vendor routine ([rocSPARSE](https://rocmdocs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__scsritilu0__compute.html)).
- **The best current map.** Dargaville and Pain (arXiv 2611.00552, Nov 2026) is the broadest measured comparison of iterative replacements for ILU triangular solves on a GPU; its headline numbers are in the [[#Approximate Inverses of the Factors - ISAI|ISAI section]].
- **Production codes.** OPM Flow's GPU ILU(0)/DILU reached up to 2.92x per linear solve, and up to 5.12x per linear solve against a 16-core CPU running a CPR preconditioner on the SPE11 Case C benchmark, while using about half of HPC-GPU bandwidth ([SPE J. 2025](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/)). hypre's GPU ILU is a supported smoother for BoomerAMG and MGR, with iterative triangular solves recommended on GPUs ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-ilu.html)); composite ILU(0) plus $\ell_1$-Jacobi smoothers in AMG are covered in [[Algebraic Multigrid on GPUs]].
- **Learned corrections.** NeuralIF trains a graph neural network to output an incomplete factorization for CG ([Häusner, Öktem, Sjölund](https://arxiv.org/abs/2305.16368v3)), and a Nov 2026 study trains networks to correct ILU(0) for hard Helmholtz-like gravity problems, reporting 2 to 15x fewer GMRES iterations than basic ILU on the hardest cases; it ran on a laptop CPU and lists GPU inference as future work ([Osburn and Vu](https://arxiv.org/html/2611.16106v1)). These are promising for iteration counts but have not yet been shown fast on GPUs.

## ***Trade-offs & Open Problems***
---
*Every GPU ILU strategy buys parallelism with something: setup time, preconditioner quality, robustness, determinism or memory. The right trade depends on the matrix, so the honest default is to measure iteration counts as well as time per iteration.*

| Choice | You gain | You pay |
|---|---|---|
| Level-scheduled exact solve | Exact preconditioner, vendor-supported | Latency of every level; analysis cost; small problems underuse the GPU |
| Multicolor reordering | Few levels, exact solve of the reordered factors | Weaker preconditioner (OPM: about 2x iterations); coloring setup |
| ParILU / ParILUT factorization | Parallelism ∝ nonzeros; cheap refactorization | Approximate factors; asynchronous versions not reproducible; candidate search dominates ParILUT |
| Jacobi sweeps for solves | No setup, no extra memory, one SpMV per sweep | Least robust; can overflow; needs flexible Krylov |
| ISAI | Biggest median speedups; apply = 2 SpMVs | Extra matrix per factor; generation fails on long columns; diverges on some convection problems |
| AIRG on the factors | Most robust, flat iterations under refinement | Largest setup time and memory |
| Block-Jacobi / Schur ILU | Parallelism matches MPI layout | Drops or approximates inter-block coupling |
| Low-precision factors | Half the bytes in the apply | Breakdown risk in FP16; needs scaling and shifts |

Open problems:

- **Predicting failure.** None of the approximate solves comes with a cheap a-priori test; failure appears as divergence or stagnation, and the 2026 study tuned inner iteration counts per problem ([Dargaville and Pain](https://arxiv.org/pdf/2611.00552)).
- **ParILUT's candidate search.** It dominates the time and is SpGEMM-shaped; the authors pointed to randomized or learned pattern selection as future work ([IPDPS 2019](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf)).
- **Exact SpTRSV on big GPUs.** Larger GPUs make the latency problem worse (hypre saw V100 triangular solves underperform P100), and NVIDIA's ALG2 suggests the vendor still sees headroom; how it compares with ISAI on the same matrices is not yet measured.
- **Reproducibility.** Asynchronous sweeps and atomics-based sync-free solves give run-to-run differences in iteration counts, which conflicts with codes that need bitwise reproducibility ([[Deterministic and Batch-Invariant Kernels]]).
- **Multiple right-hand sides.** Naumov already noted that solving many right-hand sides at once exposes more parallelism ([Naumov 2012](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf)); block Krylov methods could use `SpSM`, but this is little explored for ILU.

## ***Resources***
---
*The two NVIDIA reports and the Chow-Anzt-Dongarra line of papers are the core; the 2025 and 2026 items show where practice stands.*

**Foundations**
- [Iterative Methods for Sparse Linear Systems, 2nd ed.](https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf), Yousef Saad, ch. 10 (ILU, ILU($k$), ILUT).
- [The effect of ordering on preconditioned conjugate gradients](https://link.springer.com/doi/10.1007/BF01932738), Duff and Meurant, BIT 29(4), 1989.

**Exact GPU ILU and triangular solves**
- [Parallel Solution of Sparse Triangular Linear Systems in the Preconditioned Iterative Methods on the GPU](https://research.nvidia.com/sites/default/files/publications/nvr-2011-001.pdf), Naumov, NVIDIA NVR-2011-001.
- [Parallel Incomplete-LU and Cholesky Factorization in the Preconditioned Iterative Methods on the GPU](https://research.nvidia.com/sites/default/files/publications/nvr-2012-003.pdf), Naumov, NVIDIA NVR-2012-003.
- [cuSPARSE preconditioners reference](https://docs.nvidia.com/cuda/cusparse/legacy-api/preconditioners-reference.html) and [cuSPARSE 13.4 docs](https://docs.nvidia.com/cuda/archive/13.4.2/cusparse/index.html); [CUDA 13.5 announcement](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support).

**Iterative and approximate ILU**
- [Fine-Grained Parallel Incomplete LU Factorization](https://hgpu.org/?p=12082), Chow and Patel, SIAM J. Sci. Comput. 37(2), 2015.
- [Asynchronous Iterative Algorithm for Computing Incomplete Factorizations on GPUs](https://faculty.cc.gatech.edu/~echow/pubs/isc-2015.pdf), Chow, Anzt, Dongarra, ISC 2015.
- [Iterative Sparse Triangular Solves for Preconditioning](https://faculty.cc.gatech.edu/~echow/pubs/europar-2015.pdf), Anzt, Chow, Dongarra, Euro-Par 2015.
- [ParILUT - A New Parallel Threshold ILU Factorization](https://faculty.cc.gatech.edu/~echow/pubs/parilut.pdf), Anzt, Chow, Dongarra, SISC 2018.
- [ParILUT - A Parallel Threshold ILU for GPUs](https://faculty.cc.gatech.edu/~echow/pubs/anzt-ipdps19.pdf), Anzt, Ribizel, Flegar, Chow, Dongarra, IPDPS 2019.
- [Incomplete Sparse Approximate Inverses for Parallel Preconditioning](https://icl.utk.edu/files/publications/2018/icl-utk-1343-2018.pdf), Anzt, Huckle, Bräckle, Dongarra, Parallel Computing 71, 2018.
- [A Comparison of Parallel Iterative Methods for ILU Triangular Solves](https://arxiv.org/pdf/2611.00552), Dargaville and Pain, Nov 2026.

**Production and libraries**
- [A Two-level GPU-Accelerated Incomplete LU Preconditioner for General Sparse Linear Systems](https://arxiv.org/pdf/2303.08881) (hypre) and [hypre ILU docs](https://hypre.readthedocs.io/en/latest/solvers-ilu.html).
- [An Evaluation and Comparison of GPU Hardware and Solver Libraries for Accelerating the OPM Flow Reservoir Simulator](https://arxiv.org/html/2309.11488v2) and [GPU-Accelerated Incomplete LU Preconditioners for Reservoir Simulation](https://www.sintef.no/en/publications/publication/019a24f93a25-dfeaa105-d1b9-41fa-a6a4-009fdb4d170a/), SPE J. 30(12), 2025.
- [ShyLU-node: On-node Scalable Solvers and Preconditioners](https://arxiv.org/html/2506.05793v2) (FastILU on H100), [Kokkos Kernels par_ilut](https://kokkos.org/kokkos-kernels/docs/API/sparse/par_ilut.html), [rocSPARSE csritilu0](https://rocmdocs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__scsritilu0__compute.html), [Ginkgo](https://icl.utk.edu/files/print//ginkgo-sc25.pdf), [AMGX](https://github.com/NVIDIA/AMGX).

**Low precision and learned preconditioners**
- [Avoiding breakdown in incomplete factorizations in low precision arithmetic](https://arxiv.org/html/2401.17957v2) and [Developing robust incomplete Cholesky factorizations in half precision arithmetic](https://arxiv.org/html/2403.13123v4), Scott and Tůma.
- [Neural incomplete factorization](https://arxiv.org/abs/2305.16368v3), Häusner, Öktem, Sjölund; [Neural preconditioners for computational gravity](https://arxiv.org/html/2611.16106v1), Osburn and Vu, Nov 2026.

## ***Related Notes***
---
*ILU sits between the sparse kernels it is built from and the Krylov and multigrid solvers that use it.*

- [[Krylov Solvers on GPUs]] — The solvers ILU preconditions, and the iteration-count vs time-per-iteration trade.
- [[Sparse Linear Algebra on GPUs]] — SpMV and SpTRSV kernels, cuSPARSE `SpSV`, sync-free triangular solves.
- [[Algebraic Multigrid on GPUs]] — The alternative preconditioner, and ILU as a smoother inside it.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — The product behind ParILUT's candidate search.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Colorings for multicolor ILU and Gauss-Seidel.
- [[HPCG and HPG-MxP Optimization]] — Multicolored Gauss-Seidel in the benchmark's multigrid preconditioner.
- [[Batched Small-Matrix Linear Algebra]] — The many small triangular systems inside ISAI setup.
- [[Top-k and Sampling Kernels]] — Selection, as in ParILUT's threshold search.
- [[Sorting and Hashing on GPUs]] — Sample sort ideas behind sample-select.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Low-precision preconditioners inside refinement.
- [[Dense LU and Cholesky Factorization on GPUs]] — The complete factorization ILU approximates.
- [[Tridiagonal and Banded Solvers on GPUs]] — Another family of triangular-dependency solvers made parallel by reformulation.
- [[CUDA Memory Model and Atomics]] — Counters in sync-free solves and benign races in asynchronous sweeps.
- [[Forward Progress and Inter-Block Synchronization]] — Why spinning on other blocks' results is delicate.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducibility vs asynchronous updates.
- [[Work Stealing and Dynamic Load Balancing]] — Uneven row lengths that unbalance sweep kernels.
- [[Roofline Model and Arithmetic Intensity]] — Why the level-scheduled solve misses the bandwidth bound.
- [[ROCm and HIP]] — rocSPARSE and hipSPARSE on AMD GPUs.
- [[Unified Memory]] — hypre's host-setup ILU variants.
- [[Sparse Triangular Solve Kernels]] — The exact solve in depth: level sets and chains, sync-free kernels, blocked and supernodal SpTRSV, SpSM.
