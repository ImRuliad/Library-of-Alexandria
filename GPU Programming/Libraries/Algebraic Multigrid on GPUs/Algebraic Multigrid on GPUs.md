---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - sparse
  - multigrid
  - amg
  - preconditioning
  - spgemm
  - hypre
  - amgx
aliases:
  - AMG on GPUs
  - GPU Algebraic Multigrid
  - BoomerAMG on GPUs
  - AmgX
status: complete
sources:
  - https://arxiv.org/pdf/1611.01917
  - https://portal.mardi4nfdi.de/wiki/Publication:1913345
  - https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html
  - https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf
  - https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative
  - https://github.com/NVIDIA/AMGX
  - https://github.com/NVIDIA/AMGX/releases
  - https://ar5iv.labs.arxiv.org/html/1403.1649
  - https://www.exascaleproject.org/highlight/a-new-approach-in-the-hypre-library-brings-performant-gpu-based-algebraic-multigrid-to-exascale-supercomputers-and-the-general-hpc-community/
  - https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf
  - https://arxiv.org/pdf/2204.02934
  - https://ar5iv.labs.arxiv.org/html/2303.02352
  - https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf
  - https://zenodo.org/records/12581722
  - https://icl.utk.edu/node/1766
  - https://www.cisl.ucar.edu/opensky-publications/articles:42433/efficient-gmresamg-on-gpus-composite-smoothers-and-mixed-v-cycles
  - https://arxiv.org/pdf/2407.09848
  - https://computing.llnl.gov/about/newsroom/hypre-v3
  - https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf
  - https://arxiv.org/pdf/2606.24748
  - https://arxiv.org/pdf/2607.28891
  - https://zenodo.org/records/19649488
  - https://arxiv.org/abs/2511.21268
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://ginkgo-test.readthedocs.io/latest/doxygen/html/classgko_1_1multigrid_1_1Pgm.html
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Smooth Error and the Two-Grid Idea|Smooth Error and the Two-Grid Idea]]
    - [[#Classical vs Aggregation AMG|Classical vs Aggregation AMG]]
    - [[#Worked Example - What One V-Cycle Costs on an H100|Worked Example - What One V-Cycle Costs on an H100]]
    - [[#Worked Example - Where the Coarse Levels Stop Paying|Worked Example - Where the Coarse Levels Stop Paying]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Setup Pipeline|The Setup Pipeline]]
    - [[#Parallel Coarsening - PMIS, MIS-2 and Matching|Parallel Coarsening - PMIS, MIS-2 and Matching]]
    - [[#Interpolation as Matrix Products|Interpolation as Matrix Products]]
    - [[#The Galerkin Product - SpGEMM Dominates Setup|The Galerkin Product - SpGEMM Dominates Setup]]
    - [[#Smoothers That Suit a GPU|Smoothers That Suit a GPU]]
    - [[#Coarse Levels - Latency, Agglomeration and the Coarsest Solve|Coarse Levels - Latency, Agglomeration and the Coarsest Solve]]
    - [[#AMG as a Krylov Preconditioner|AMG as a Krylov Preconditioner]]
    - [[#Libraries|Libraries]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Algebraic multigrid (AMG) is the preconditioner that makes elliptic PDE solves take about the same number of iterations no matter how fine the mesh. On a GPU its solve phase is a stack of SpMVs that run well on fine levels and badly on coarse ones, and its setup phase is dominated by sparse matrix-matrix products.*

- **What it is.** AMG builds a hierarchy of ever-smaller versions of a sparse matrix $A$ from the matrix alone (no mesh needed). Each cycle smooths the error on the fine level, moves what is left to a coarser level where it is cheap to fix, and interpolates the fix back. Used as a [[Krylov Solvers on GPUs|Krylov]] preconditioner, it keeps CG or GMRES iteration counts nearly flat as the problem grows.
- **Two phases, two bottlenecks.** *Setup* picks coarse points, builds interpolation $P$ and forms each coarse matrix with the Galerkin triple product $A_c = P^TAP$; on an H100, SpGEMM was about 59% of setup time on average across 16 matrices ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf)). *Solve* is smoothers, residuals and transfers, all SpMV-shaped; SpMV was about 80% of solve time in the same profile.
- **What had to change for GPUs.** Sequential coarsening (Ruge-Stüben) became parallel independent-set coarsening (PMIS, MIS-2) or graph matching; Gauss-Seidel smoothers gave way to $\ell_1$-Jacobi, Chebyshev and other "matvec-shaped" smoothers; hypre rewrote interpolation as matrix-matrix products to avoid branchy per-row code ([ECP](https://www.exascaleproject.org/highlight/a-new-approach-in-the-hypre-library-brings-performant-gpu-based-algebraic-multigrid-to-exascale-supercomputers-and-the-general-hpc-community/)).
- **The hard part.** Coarse levels have too few rows to fill a GPU, so they run at kernel-launch and network latency, not bandwidth. Libraries keep the hierarchy shallow (aggressive coarsening), solve or iterate the coarsest level cheaply, and still hand-tune where to stop.
- **Libraries.** hypre BoomerAMG (CUDA, HIP, SYCL), NVIDIA AmgX, PETSc GAMG, Trilinos MueLu, Ginkgo, and AMG4PSBLAS/BootCMatchGX.
- **Where it is now (Nov 2026).** hypre v3 (Mar 2026) adds runtime mixed precision ([LLNL](https://computing.llnl.gov/about/newsroom/hypre-v3)); BoomerAMG-PCG solved 100.7 billion unknowns on 768 MI300A nodes of Tuolumne with about 50% weak-scaling efficiency ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf)); PETSc's 2026 GPU work cut the block Galerkin product 1.8 to 2.9x ([Adams](https://arxiv.org/pdf/2607.28891)); and tensor-core SpGEMM for AMG setup is an active line (AmgT at SC24, ACC-AMG artifact in Apr 2026).

## ***The Problem***
---
*Elliptic problems (pressure, diffusion, elasticity, electrostatics) couple every unknown to every other through long chains of neighbors. Simple iterative methods fix nearby errors fast and distant ones almost never, so their iteration counts grow with the mesh; multigrid is the standard fix.*

Where AMG shows up: the pressure Poisson solve in incompressible CFD (the composite-smoother work below targets Navier-Stokes pressure projection), reservoir simulation (an AmgX target domain), implicit solid mechanics and geomechanics (GEOS on Frontier), cardiac electrophysiology, plasma and electrostatics, and any time-stepping code that solves a new elliptic system every step.

Why a plain [[Krylov Solvers on GPUs|Krylov]] solver is not enough. For a 3D Poisson problem, unpreconditioned CG needs more iterations every time the mesh is refined, because the condition number grows with resolution. A one-level preconditioner (Jacobi, block-Jacobi, ILU) only fixes errors that vary quickly between neighbors. Errors that vary slowly across the domain survive. Multigrid attacks them on a coarser grid where they look fast again.

Why *algebraic* multigrid. Geometric multigrid needs a hierarchy of meshes. Many real problems (unstructured meshes, jumping coefficients, coupled systems) don't come with one. AMG builds the coarse "grids" from the matrix entries, which is why it is a library component you can drop under any code that assembles $A$.

What makes it awkward on a GPU:

| Ingredient | What it costs | Why it hurts on a GPU |
|---|---|---|
| Choosing coarse points | A graph algorithm on the strength graph | Classical Ruge-Stüben is sequential; parallel versions change the hierarchy |
| Building interpolation $P$ | Per-row formulas with many cases | Branchy, irregular rows cause [[Warp Divergence and Warp-Level Primitives\|divergence]] |
| Galerkin product $P^TAP$ | Two SpGEMMs per level | Unknown output size, irregular memory; the setup's main cost |
| Smoothing | Gauss-Seidel is a sequential sweep | Needs coloring or a different smoother |
| Coarse levels | Thousands of rows instead of millions | Kernel-launch and network latency dominate |
| Setup reuse | Setup can cost more than the solve | Only pays off when one hierarchy serves many solves |

## ***Foundations***
---
*Why smoothing plus a coarse correction works, how classical and aggregation AMG build the coarse level differently, and two worked examples. The examples show that a V-cycle is a few passes over memory, and that below about a hundred thousand rows a level costs launch latency rather than bandwidth.*

### Smooth Error and the Two-Grid Idea

A two-level method has three pieces: a smoother $R$ (for example Jacobi, $R = \omega D^{-1}$), an interpolation (prolongation) $P$ from coarse to fine, and a coarse solver. Its error after one cycle is multiplied by

$$E = (I - RA)\,(I - P A_c^{-1} P^T A), \qquad A_c = P^T A P$$

([Xu and Zikatanov, Acta Numerica](https://arxiv.org/pdf/1611.01917)).

Plain reading, right to left: first the coarse-grid correction removes every error component that $P$ can represent (it is an $A$-orthogonal projection), then the smoother damps what is left. The method works when the two halves are complementary: errors the smoother cannot damp (Xu and Zikatanov call them *algebraically smooth*, meaning $\lVert v\rVert_A$ is small relative to their size) must be well approximated on the coarse level. Applying the same idea recursively to $A_c$ gives a multigrid **V-cycle**.

$A_c = P^TAP$ is the **Galerkin** coarse operator. It is what makes AMG algebraic: once you have $P$, the coarse matrix follows with no geometry. It is also the most expensive part of setup, because it is two sparse-sparse products per level.

Two numbers describe a hierarchy's cost:

$$C_{op} = \frac{\sum_{\ell} \operatorname{nnz}(A_\ell)}{\operatorname{nnz}(A_0)}, \qquad C_{grid} = \frac{\sum_\ell n_\ell}{n_0}.$$

Plain reading: **operator complexity** $C_{op}$ is how many times more nonzeros the whole hierarchy stores than the fine matrix, so it is a proxy for memory and for the cost of one V-cycle. The ATPESC 2026 hypre lab's aggressive-coarsening example on an $80^3$ Poisson problem cut $C_{op}$ from 3.25 to 1.37 with one aggressive level, at the cost of iterations rising from 7 to 12 ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf)).

### Classical vs Aggregation AMG

Both families start from the **strength graph**: unknown $i$ strongly depends on $j$ when $|a_{ij}|$ is large relative to the rest of row $i$. In the classical (Ruge-Stüben) form, for an M-matrix,

$$-a_{ij} \ \ge\ \theta \max_{k \ne i} (-a_{ik}),$$

and hypre's default threshold is $\theta = 0.25$, "a good choice for diffusion problems", while "elasticity problems often require a larger strength threshold" ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)).

| | Classical (Ruge-Stüben, C/F splitting) | Aggregation (unsmoothed or smoothed) |
|---|---|---|
| Coarse level | A subset of fine unknowns (C-points); the rest are F-points | Groups of fine unknowns (aggregates) become one coarse unknown each |
| Coarse selection | Independent set on the strength graph (PMIS, HMIS on CPUs) | MIS-2 roots plus neighbors, or pairwise graph matching |
| Interpolation $P$ | Each F-point interpolates from strong C-neighbors; many formulas (direct, extended+i, multipass) | Tentative $T$ has one nonzero per row (piecewise constant); smoothed aggregation uses $P = (I - \omega D^{-1}A)T$ ([Bell et al.](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf)) |
| Coarsening speed | Slower; higher complexity unless aggressive | Faster |
| Robustness | Strong for scalar elliptic problems | Unsmoothed: weaker, needs K-cycles or Krylov; smoothed: robust for elasticity with near-null-space vectors |
| Setup cost on GPU | Interpolation is the branchy part | Cheap $P$; Galerkin product still dominates |
| Libraries | hypre BoomerAMG, AmgX classical | AmgX aggregation, PETSc GAMG, MueLu, Ginkgo, AMG4PSBLAS |

Gandham, Esler and Zhang note the smoothed-aggregation trade-off from the GPU side: smoothing $P$ makes coarse matrices much denser, which makes every coarse SpMV more expensive; their unsmoothed scheme keeps exactly one nonzero per row of $P$ and recovers convergence with K-cycles on the top two levels ([Gandham et al.](https://ar5iv.labs.arxiv.org/html/1403.1649)).

### Worked Example - What One V-Cycle Costs on an H100

Take a 7-point Laplacian on a $192^3$ grid, preconditioning CG with a V-cycle that does one pre-smoothing and one post-smoothing Jacobi sweep per level. Assumptions are marked.

- **Fine matrix.** $n = 192^3 = 7{,}077{,}888$ unknowns and about $7n \approx 49.5$M nonzeros. In CSR with FP64 values and 32-bit column indices that is about 12 bytes per nonzero, so $A_0$ is about **594 MB**.
- **Hierarchy (assumed).** Operator complexity $C_{op} = 2.0$, between the 3.25 and 1.37 of the ATPESC example above.
- **Passes per level.** Pre-smooth, residual and post-smooth each read $A_\ell$ once: about 3 passes. Restriction and interpolation read $P$ and $P^T$, which are smaller; ignore them here.

$$\text{bytes per V-cycle} \approx 3 \times C_{op} \times 594\ \text{MB} \approx 3.6\ \text{GB}.$$

At the H100 SXM's 3.35 TB/s that is at least **about 1.1 ms per V-cycle**, plus vector traffic: each of the roughly ten vector reads and writes per fine level is $7.08\text{M} \times 8\ \text{B} = 57$ MB, which adds about 0.2 ms. Each matrix pass does 2 flops per 12 bytes, $\tfrac{1}{6}$ flop/byte, so FP64 compute (67 TFLOP/s on H100 SXM Tensor Cores, [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)) is irrelevant: the cycle is pure [[Roofline Model and Arithmetic Intensity|bandwidth]].

With 15 PCG iterations (the A100 lab run at $192^3$ in the ATPESC deck took 15) the solve floor is about **20 ms**. The deck's measured warm setup-plus-solve on one A100 (1.6 to 2 TB/s depending on the model) was 285 ms; its stencil isn't stated, so treat this as a rough comparison, but it points the same way as hypre's 2022 data: setup, not the cycle, is most of the time. On 4 A100s with a 7-point Laplacian on $200^3$, setup was 80% of the total before optimization and still 53% after (0.156 s setup, 0.137 s solve) ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)).

### Worked Example - Where the Coarse Levels Stop Paying

Each level of a V-cycle launches several kernels: smoother sweeps, a residual, a restriction, an interpolation and a few vector updates, plus a halo exchange on multiple GPUs. Assume 8 kernels per level and about 4 µs from one launch to the next when kernels are tiny (an assumption; measure it on your system with [[Profiling with Nsight Compute and Nsight Systems|Nsight Systems]]).

- **Launch floor.** With 8 levels, $8 \times 8 \times 4\ \mu s \approx 0.26$ ms per V-cycle, about a fifth of the 1.3 ms bandwidth floor above, spent doing almost nothing.
- **Crossover.** A coarse level with 100,000 rows and (coarse rows are denser) about 27 nonzeros per row holds 2.7M nonzeros, about 32 MB. Reading it at 3.35 TB/s takes about 10 µs, the same order as the launch overhead of the few kernels that touch it. Below this size a level costs launches, not bytes.

Hypre's developers name the causes: "GPU utilization deteriorates with smaller problems and coarser levels", from synchronizations, host-device copies, small kernels and MPI ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)). Bell, Dalton and Olson saw the same thing in 2011: the GPU won on fine levels while the CPU won on the coarsest, and they warned that F- and W-cycles, which visit coarse levels more often, may lose the GPU's advantage ([Bell et al.](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf)). [[CUDA Graphs]] remove launch gaps but not the small-kernel inefficiency.

## ***How We Got Here***
---
*AMG is a 1980s idea that GPUs forced into a new shape. The 2011 to 2015 papers proved that setup could run on a GPU at all; the exascale project years rebuilt hypre's setup around matrix products; the current front is mixed precision and tensor-core sparse products.*

```mermaid
timeline
    title Algebraic multigrid, from serial to GPU-resident
    1982 : Brandt, McCormick and Ruge - first AMG algorithm
    1987 : Ruge and Stüben - classical AMG
    1996 : Vaněk, Mandel and Brezina - smoothed aggregation
    2011 : Bell, Dalton, Olson - smoothed aggregation on GPU from parallel primitives (Cusp)
    2014 : Gandham, Esler, Zhang - unsmoothed aggregation AMG on GPU
    2015 : AmgX in SIAM SISC - classical and aggregation AMG, 2-5x over CPU
    2021 : hypre BoomerAMG on GPUs - interpolation rewritten as matrix products
    2022 : Kokkos Kernels MIS-2 coarsening - V100 and MI100
    2024 : AmgT (SC24) - tensor-core SpGEMM and SpMV in hypre
    2026 : hypre v3 runtime precision - PETSc device-resident block AMG
```

- **1982 to 1996, the algorithms.** Brandt, McCormick and Ruge developed the first AMG algorithm (1982), and Ruge and Stüben's 1987 paper defined classical AMG ([Xu and Zikatanov](https://arxiv.org/pdf/1611.01917)); BoomerAMG cites it as the method it implements ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)). Vaněk, Mandel and Brezina published smoothed aggregation in *Computing* in 1996 ([MaRDI record](https://portal.mardi4nfdi.de/wiki/Publication:1913345)). hypre itself dates from 1998 ([LLNL](https://computing.llnl.gov/about/newsroom/hypre-v3)).
- **2011, the first GPU setup.** Bell, Dalton and Olson built smoothed-aggregation AMG almost entirely from data-parallel primitives in Thrust and Cusp: Luby-style MIS(2) for aggregate roots, and SpGEMM by expanding products into COO, sorting and reducing by key ([[Sorting and Hashing on GPUs]]). On a Tesla C2050 against a Core i7 950, setup averaged 1.89x faster and the solve about 6x per iteration; the Galerkin product was the most expensive setup step in every test ([NVIDIA tech report](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf)).
- **2014 to 2015, production libraries.** Gandham, Esler and Zhang's unsmoothed aggregation reported GPU setup "almost three times faster than classical AMG setup" ([arXiv 1403.1649](https://ar5iv.labs.arxiv.org/html/1403.1649)). NVIDIA's AmgX paper (Naumov et al., SIAM SISC, Oct 2015) shipped classical and aggregation AMG with graph-matching aggregation and coloring-based smoothers, reporting 2 to 5x on one GPU over a competitive CPU implementation ([NVIDIA Research](https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative)).
- **2021 to 2022, exascale hypre.** The ECP team split BoomerAMG into smaller kernels and created interpolation that avoids nested conditionals, expressed as matrix-matrix and matrix-vector operations; on a coupled 3D Poisson problem the GPU was 1.6 and 3.2x faster than 640 Power9 cores, with solve phases up to 7.1 and 8.1x ([ECP, Apr 2021](https://www.exascaleproject.org/highlight/a-new-approach-in-the-hypre-library-brings-performant-gpu-based-algebraic-multigrid-to-exascale-supercomputers-and-the-general-hpc-community/)). Kelley and Rajamanickam's portable MIS-2 aggregation in Kokkos Kernels ran 5 to 7x faster than Cusp and 3 to 8x faster than ViennaCL on a V100, and 22x faster than MueLu's serial aggregation ([arXiv 2204.02934](https://arxiv.org/pdf/2204.02934)).
- **2023 to 2024, precision and tensor cores.** Tsai, Beams and Anzt ran AMG with double, single and half precision on different levels, portable across AMD, Intel and NVIDIA GPUs (FGCS 2023) ([ICL](https://icl.utk.edu/node/1766)). AmgT put SpGEMM and SpMV on Tensor Cores inside hypre (SC24) ([paper](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf)).

## ***How It Works***
---
*The setup is a pipeline of graph and sparse-matrix kernels run once per level; the solve is a recursive cycle of SpMV-shaped kernels. Each GPU library makes the same five choices: how to coarsen, how to interpolate, how to form $P^TAP$, which smoother, and what to do at the bottom.*

### The Setup Pipeline

```mermaid
flowchart TB
    A["A_l (fine matrix on level l)"] --> S["Strength graph<br/>threshold test per row"]
    S --> C["Coarsening<br/>PMIS / MIS-2 / matching"]
    C --> P["Interpolation P<br/>(matrix products)"]
    P --> G["Galerkin product<br/>A_l+1 = P^T A_l P<br/>(two SpGEMMs)"]
    G --> Q{"A_l+1 small enough?"}
    Q -- no --> A
    Q -- yes --> Z["Coarsest solve setup<br/>direct, or many Jacobi sweeps"]
    G -.-> K["Also per level: smoother data<br/>(l1 norms, Chebyshev bounds)<br/>and keep P^T explicitly"]
```

hypre's GPU sample configuration shows the choices as switches: PMIS coarsening (`CoarsenType 8`), GPU-capable interpolation (`InterpType` 3, 6, 14, 15, 18), matvec-style relaxation, `KeepTranspose TRUE` "to avoid SpMTV" (multiplying by $P^T$ without storing it), and `SetSpGemmUseVendor(FALSE)` to use hypre's own SpGEMM ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)).

### Parallel Coarsening - PMIS, MIS-2 and Matching

Classical Ruge-Stüben coarsening picks C-points one at a time by a greedy measure, which is inherently sequential. GPU libraries use randomized independent sets instead (the algorithms themselves are in [[Parallel Graph Coloring, MIS and Matching on GPUs]]):

- **PMIS** (classical AMG). A randomized independent-set algorithm: in each round, points that win a random-weighted comparison against all their strong neighbors become C-points, their strong neighbors become F-points, and the rest go to the next round. hypre's GPU builds default to PMIS and its CPU builds to HMIS, and PMIS is the only GPU-supported coarsening listed ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)); hypre's GPU sample also turns on `SetUseGpuRand`. Aggressive coarsening runs a second PMIS stage on the squared strength graph ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)).
- **MIS-2** (aggregation). Pick roots so that no two are within distance 2, then each root plus its neighbors forms an aggregate; a second MIS-2 pass on leftovers and a final "join the most strongly coupled aggregate" pass finish the job. Kelley and Rajamanickam's version is deterministic and got 8.97x over the Bell et al. baseline on a V100 from worklists, packed status bits, SIMD and random priorities ([arXiv 2204.02934](https://arxiv.org/pdf/2204.02934)).
- **Graph matching** (pairwise aggregation). AmgX aggregates with parallel graph matching ([NVIDIA Research](https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative)); BootCMatchG pairs unknowns by maximum weight matchings, and its multi-GPU version aggregates each rank's rows independently, with no communication, accepting irregular aggregates at rank boundaries ([Bernaschi et al.](https://ar5iv.labs.arxiv.org/html/2303.02352)).

The price of parallel coarsening is a different, usually less regular hierarchy. Bell et al. needed more iterations on structured problems because MIS(2) aggregates are less regular than sequential ones.

### Interpolation as Matrix Products

In classical AMG each F-point's row of $P$ comes from a formula over its strong C-neighbors and, for "extended" interpolation, its neighbors' C-neighbors. Written per row, that is a nest of conditionals over neighbor types, which the ECP article says severely degrades SIMD/SIMT performance. Hypre's answer was to express extended interpolation (MM-ext) and multipass interpolation as sparse matrix-matrix products over the C/F blocks of $A$ ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)). Sketch of the idea, with unknowns ordered F-points first:

$$A = \begin{bmatrix} A_{FF} & A_{FC} \\ A_{CF} & A_{CC} \end{bmatrix}, \qquad P = \begin{bmatrix} W \\ I \end{bmatrix}.$$

Plain reading: C-points interpolate to themselves (the identity block), and the F-point weights $W$ are built from $A_{FC}$ (direct couplings to C-points) and, for extended interpolation, from paths that pass through a neighboring F-point, which is a product of $A_{FF}$-type and $A_{FC}$-type blocks, with diagonal scalings. Once written this way, $W$ is a few sparse products and scalings that reuse the same tuned SpGEMM as the Galerkin product, instead of a per-row case analysis. The exact formulas differ per interpolation type and are in the slides. The article notes the same rewrite also helps CPUs use vector instructions.

Aggregation AMG avoids this step entirely: the tentative $T$ is a 0/1 matrix with one nonzero per row, built with a scan over aggregate labels, and smoothed aggregation adds one SpGEMM, $(I-\omega D^{-1}A)\,T$.

### The Galerkin Product - SpGEMM Dominates Setup

Forming $A_c = P^T A P$ takes sparse-sparse products: hypre's slides show it as a triple product (with $(RA)P$ variants), and a `RAP2` option, off by default, splits it into two separate multiplications ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)). The output size of a sparse product isn't known in advance, so GPU kernels run a symbolic pass (count each row's nonzeros) and a numeric pass (fill them). Hypre's kernel uses hash-based accumulators with unsorted rows, sizes memory by a row upper bound or a stochastic estimate (Cohen's method), and bins rows by nonzero count for load balance ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)). The general algorithm is in [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] and [[Sparse Linear Algebra on GPUs#SpMM, SpGEMM and SDDMM|Sparse Linear Algebra on GPUs]]; the hashing in [[Sorting and Hashing on GPUs]].

Three things make the AMG case special:

1. **It dominates setup.** About 59% of hypre setup time on an H100 was SpGEMM, averaged over 16 matrices ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf)); Bell et al. found the Galerkin product the most expensive setup step in every test.
2. **The pattern can be reused.** In time stepping or Newton iterations, $A$'s values change but often not its pattern, so the symbolic pass and $P$ can be kept and only the numeric product redone. PETSc's 2026 GPU path gates that recompute on object state and serves the prolongator side from cache, cutting the block PtAP on 8 GPUs from 31.8 ms to 10.2 ms ([Adams, arXiv 2606.24748](https://arxiv.org/pdf/2606.24748)).
3. **Systems of PDEs are blocks.** For 3D elasticity the fine operator has $3\times3$ blocks, $P$ has $3\times6$ blocks (six rigid-body modes per aggregate) and the coarse operator $6\times6$. Adams reports that vendor libraries don't support that rectangular-block product (cuSPARSE BSR is square-only), so PETSc wrote its own; a tile-sorted, column-split kernel ran 1.73x faster on the fine-level numeric product, and filtering small blocks out of $P$ cut hot PtAP time from 0.230 s to 0.079 s with the iteration count unchanged at 19 ([Adams, arXiv 2607.28891](https://arxiv.org/pdf/2607.28891)). He also notes that numeric PtAP is bandwidth-bound in L2, so FP64 Tensor Cores would not help these block contractions.

Tensor-core SpGEMM is the opposing bet: **AmgT** stores matrices as dense $4\times4$ tiles with a 16-bit occupancy bitmap (mBSR), sends tiles with at least 10 nonzeros to Tensor Cores and sparser ones to CUDA cores, and uses the one format for both SpGEMM and SpMV so the hierarchy is never converted ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf)). It can only use Tensor Cores where tiles are dense enough; see [[Tensor Cores]] and [[#Where It Is Now|Where It Is Now]] for the numbers.

### Smoothers That Suit a GPU

The best CPU smoothers (Gauss-Seidel, SOR) update unknowns in order. On a GPU the choices are:

| Smoother | Parallelism | Convergence | Notes |
|---|---|---|---|
| Damped Jacobi, $x \leftarrow x + \omega D^{-1}(b - Ax)$ | Fully parallel | Needs a good $\omega$ | One SpMV per sweep |
| $\ell_1$-Jacobi | Fully parallel | Scaled to be safe without tuning; "always convergent" for SPD ([Bernaschi et al.](https://ar5iv.labs.arxiv.org/html/2303.02352)) | hypre's GPU-build default ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf)) |
| Chebyshev polynomial | Fully parallel, $k$ SpMVs | Strong; needs an eigenvalue bound | "strong and GPU friendly" (ATPESC 2026) |
| Hybrid / two-stage Gauss-Seidel | Parallel within a rank or by inner Jacobi sweeps | Closer to Gauss-Seidel | hypre relax types 3, 4, 6, 11, 12 on GPU |
| Multicolor Gauss-Seidel | Parallel within each color | Depends on coloring; can need more iterations | AmgX uses coloring; Gandham et al. found it adds setup cost and processor-count dependence |
| ILU(0) | Triangular solves | Strong | Composite with $\ell_1$-Jacobi on GPUs (below); see [[Incomplete Factorization Preconditioners on GPUs]] |

ATPESC's one-line rule: "on GPUs, prefer matvec-shaped smoothers." A Jacobi-type sweep in CUDA, one thread per row of a CSR matrix:

```cuda
__global__ void jacobi_sweep(int n, const int* rowptr, const int* col,
                             const double* val, const double* dinv,
                             const double* b, const double* x_old,
                             double* x_new) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;   // one row per thread
  if (i >= n) return;
  double r = b[i];
  for (int k = rowptr[i]; k < rowptr[i + 1]; ++k)  // walk row i's nonzeros
    r -= val[k] * x_old[col[k]];                   // r = b_i - (A x)_i
  x_new[i] = x_old[i] + dinv[i] * r;               // scaled correction
}
```

- **Line 1 to 4.** The kernel takes the CSR arrays, a per-row scale `dinv`, the right-hand side and two copies of $x$; writing to a separate `x_new` is what makes it Jacobi (every row reads the *old* values), and therefore fully parallel.
- **`int i = ...`.** Each thread owns one row. Real libraries use a warp or a group of threads per row, or merge-based SpMV, to balance rows of different length ([[Sparse Linear Algebra on GPUs]]).
- **The loop.** Computes row $i$ of the residual, $b_i - \sum_j a_{ij} x_j$. The `x_old[col[k]]` reads are scattered, which is why SpMV is bandwidth-bound and gathers matter ([[Memory Coalescing]]).
- **Last line.** Adds the scaled residual. For damped Jacobi `dinv[i]` is $\omega / a_{ii}$; for $\ell_1$-Jacobi the setup computes a larger, always-safe scale from the absolute values in the row. Either way it is precomputed once per level during setup.

Two recent refinements keep the parallelism and claw back convergence:

- **Polynomial smoothers.** D'Ambra, Durastante, Filippone, Massei and Thomas derive first-kind Chebyshev smoothers on $[a^*, 1]$ where $a^*$ depends only on the degree, so no eigenvalue estimate is needed; a fused vector-update kernel makes a degree-$k$ sweep cost about $k$ $\ell_1$-Jacobi sweeps. On up to 1,024 A100s of Leonardo (Poisson, about 6M unknowns per GPU) solve time fell roughly 18 to 35% at the largest size ([arXiv 2407.09848](https://arxiv.org/pdf/2407.09848)).
- **Composite smoothers.** Thomas and Baker mix ILU(0) and $\ell_1$-Jacobi across a V-cycle for Navier-Stokes pressure solves on MI250X and report a 30 to 50% reduction in GPU compute time (SIAM SISC 2024) ([UCAR record](https://www.cisl.ucar.edu/opensky-publications/articles:42433/efficient-gmresamg-on-gpus-composite-smoothers-and-mixed-v-cycles)).

### Coarse Levels - Latency, Agglomeration and the Coarsest Solve

The [[#Worked Example - Where the Coarse Levels Stop Paying|worked example]] shows why the bottom of the hierarchy is a latency problem. The tools:

- **Fewer, smaller coarse levels.** Aggressive coarsening lowers operator complexity and level count; hypre says one or two aggressive levels often give "additional reduction in complexity and increased scalability" ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)).
- **A cheap coarsest solve.** Gandham et al. solve the coarsest system with SuperLU on one CPU thread and keep it near 600 unknowns for GPU runs. BootCMatchGX avoids a direct solver and runs a fixed number of distributed Jacobi sweeps instead, because GPU triangular solves parallelize poorly and small direct solves become communication-bound ([Bernaschi et al.](https://ar5iv.labs.arxiv.org/html/2303.02352)). AmgX 2.3 added an `exact_coarse_solve` option ([releases](https://github.com/NVIDIA/AMGX/releases)). ATPESC 2026's advice is to tune the coarsest solve last.
- **Cycle shape.** K-cycles help unsmoothed aggregation converge, but their coarse-grid visits grow exponentially with depth; Gandham et al. use K-cycles only on the top two levels and V-cycles below, trading slightly more iterations for less runtime.
- **Agglomeration.** On many GPUs, coarse levels can be gathered onto fewer ranks so each GPU has enough rows and the halo exchanges shrink. Which level to start at is still a tuning knob, not something the libraries choose well on their own (see [[#Trade-offs & Open Problems|open problems]]).
- **Launch overhead.** hypre replaced Thrust calls that synchronized with custom kernels and added stream-ordered allocation; in one 4-A100 test, switching the memory allocator alone (MallocAsync or Umpire) gave setup times of 0.190 and 0.177 s, against 0.877 s for the old version ([Li, ECP 2022](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf)). AmgX 2.4 switched its custom memory pool to `cudaMallocAsync` and added a single-kernel CSR SpMV for small matrices ([releases](https://github.com/NVIDIA/AMGX/releases)). [[CUDA Graphs]] and [[Programmatic Dependent Launch]] attack the remaining gaps.

### AMG as a Krylov Preconditioner

AMG is almost always applied as one V-cycle per [[Krylov Solvers on GPUs|Krylov]] iteration: $z = M^{-1}r$ in preconditioned CG (SPD problems) or GMRES (nonsymmetric). Two GPU-specific points:

- **Symmetry.** CG needs a symmetric preconditioner, so pre- and post-smoothing must mirror each other (Xu and Zikatanov's symmetrized smoother $\bar R = R + R^T - R^TAR$ makes this precise). Jacobi-type sweeps are symmetric; a forward-only Gauss-Seidel sweep is not.
- **Iteration count vs cycle cost.** GPU-friendly choices (PMIS, Jacobi smoothing, aggressive coarsening) often cost iterations. In the Tuolumne weak-scaling run below, iterations rose from 22 to 33 while problem size grew by about three orders of magnitude, and the solve still scaled at 52% efficiency. On a CPU the same problem would typically use stronger, less parallel components.
- **Inside GMRES.** Thomas and Baker pair GMRES with AMG on MI250X and rebuild the Gram-Schmidt projector to read less memory, a 25% gain in computational efficiency on top of the smoother savings.

### Libraries

| Library | AMG flavors | GPU backends | Smoothers on GPU | Notes |
|---|---|---|---|---|
| **hypre BoomerAMG** (LLNL) | Classical: PMIS, aggressive coarsening, direct/extended/multipass interpolation | CUDA, HIP, SYCL | Jacobi, $\ell_1$-Jacobi, hybrid and two-stage GS, Chebyshev | Also SSAMG (semi-structured) and structured PFMG; v3 runtime precision ([docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html), [LLNL](https://computing.llnl.gov/about/newsroom/hypre-v3)) |
| **AmgX** (NVIDIA, open source) | Classical (Ruge-Stüben) and unsmoothed aggregation | CUDA | Jacobi, Gauss-Seidel, ILU, Chebyshev | JSON-configured nested solvers; v2.5.0 added Blackwell and CUDA 13, min SM70 ([GitHub](https://github.com/NVIDIA/AMGX), [releases](https://github.com/NVIDIA/AMGX/releases)) |
| **PETSc GAMG** | Smoothed aggregation | Kokkos (2026 device path) | SpMV-based smoothers | 2026: device MIS coarsener, native block types, cached Galerkin recompute ([arXiv 2606.24748](https://arxiv.org/pdf/2606.24748)) |
| **Trilinos MueLu** | Smoothed aggregation | Kokkos | — | Kokkos Kernels MIS-2 aggregation evaluated as a MueLu option ([arXiv 2204.02934](https://arxiv.org/pdf/2204.02934)) |
| **AMG4PSBLAS / BootCMatchGX** | Matching-based aggregation | CUDA, multi-GPU | $\ell_1$-Jacobi, polynomial | Solve 1.6 to 2.0x faster than AmgX, setup slower ([Bernaschi et al.](https://ar5iv.labs.arxiv.org/html/2303.02352)); IgA studies in PSCToolkit ([arXiv 2511.21268](https://arxiv.org/abs/2511.21268)) |
| **Ginkgo** | Parallel graph match (PGM) aggregation ([docs](https://ginkgo-test.readthedocs.io/latest/doxygen/html/classgko_1_1multigrid_1_1Pgm.html)), per-level precision | AMD, Intel and NVIDIA GPUs | — | Three-precision AMG work ([ICL](https://icl.utk.edu/node/1766)) |

## ***Where It Is Now***
---
*As of late November 2026: hypre is the reference at exascale and has just gained runtime precision control, PETSc is moving its whole AMG pipeline onto the device, and research is split between tensor-core sparse products and plain data-movement cuts. Iteration counts, not kernels, set the pace for most users.*

**Scale (2026).**

| Run | Hardware | Size | Result |
|---|---|---|---|
| BoomerAMG-PCG, 27-pt 3D Poisson, weak scaling ([ATPESC Jul 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf)) | Tuolumne (El Capitan class), one rank per [[AMD MI300A and APU Programming\|MI300A]], 768 nodes | 100.7 billion unknowns | Setup time x2.1, solve x1.9, iterations 22 to 33; 49% and 52% efficiency |
| GEOS mechanics, hypre inside each Newton step (same deck) | Frontier, 8 to 32,768 GPUs | 20.7M to 81.3B DOFs | hypre setup 0.9 to 2.2 s, solve 0.7 to 3.1 s; "∼3,900× more DOFs at ∼2.2× the time per Newton iteration" |
| PCG + BoomerAMG vs 32 CPU ranks (same deck) | Polaris, one A100 | $128^3$ and $192^3$ | 4.5x and 6.0x faster (99 ms vs 445 ms; 285 ms vs 1,715 ms) |

**Libraries (2026).**

- **hypre v3 (March 9, 2026).** Runtime multi-precision and mixed-precision without recompiling, a large rewrite, and the SSAMG semi-structured solver, which "outperforms BoomerAMG in many test cases". Per-level precision and GPU refinements for mixed-precision solvers are still in progress ([LLNL](https://computing.llnl.gov/about/newsroom/hypre-v3)). Structure still pays: on one A100, structured PFMG-CG set up 12.4x faster than BoomerAMG (14.87 ms vs 184.0 ms) because it skips building the strength graph, $P$ and RAP ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf)).
- **PETSc GAMG (2026 preprints, Mark Adams).** A Kokkos block matrix type, a device MIS coarsener and device-resident Galerkin recompute; on 64 A100s of Perlmutter the block PtAP was 2.27x faster than the scalar cuSPARSE path, and at $128^3$ on 8 GPUs the scalar cuSPARSE path ran out of memory in the first coarse product while the block path fit ([arXiv 2606.24748](https://arxiv.org/pdf/2606.24748)). The companion paper's merge-path block SpMV lifted DRAM utilization from about 48% to 78% of the roof and the hot solve by 1.22 to 1.42x; weak scaling to 64 GPUs held 57% per-iteration solve efficiency ([arXiv 2607.28891](https://arxiv.org/pdf/2607.28891)).
- **AmgX.** v2.5.0 added Blackwell (B200, GB200, RTX Pro 6000) and CUDA 13 support, raised the minimum to CUDA 12.0 and Volta, and removed mixed-precision cuSPARSE support ([releases](https://github.com/NVIDIA/AMGX/releases)). The releases page shows "21 Dec" without a year; CUDA 13 support suggests December 2025 (inferred). Its feature list still advertises "fp32, fp64 and mixed precision solve".

**Tensor cores and precision.**

AmgT's speedups over hypre 2.31 with vendor sparse libraries, FP64, geometric mean (max) ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf)):

| GPU | Setup | Solve | Total |
|---|---|---|---|
| A100 | 1.57x (2.20x) | 1.24x (1.89x) | 1.46x (2.10x) |
| H100 | 1.53x (3.02x) | 1.13x (1.64x) | 1.32x (2.06x) |
| MI210 | 1.78x (2.05x) | 2.42x (4.53x) | 2.24x (3.67x) |

Two readings. Setup gains more than solve, because SpGEMM on dense-ish coarse tiles has real arithmetic for Tensor Cores while SpMV stays bandwidth-bound. And mixed precision per level (FP64 fine, FP32 second, FP16 below) added only about 2 to 4% on NVIDIA GPUs (1.02x on A100, 1.04x on H100), likely because the levels it shrinks are the coarse, latency-bound ones, where bytes were not the bottleneck (our reading, not the paper's claim). ACC-AMG, whose artifact was posted in April 2026 under an SC26 file name, extends the idea with a performance model that routes each block of the SpGEMM to Tensor Cores or CUDA cores, integrated into hypre ([Zenodo](https://zenodo.org/records/19649488)); its paper's numbers weren't available to check.

## ***Trade-offs & Open Problems***
---
*Every GPU-friendly substitution in AMG trades convergence for parallelism, and the bill comes due in setup and on the coarse levels. The open questions are about amortizing setup and making the bottom of the hierarchy cheap automatically.*

| Choice | Buys | Costs |
|---|---|---|
| Classical (PMIS + extended interpolation) | Robust on scalar elliptic problems | Branchy interpolation, higher complexity |
| Aggregation (MIS-2 or matching) | Cheap, parallel setup | Weaker convergence unless smoothed or K-cycled |
| Smoothed aggregation | Robust for elasticity with near-null-space modes | Denser coarse matrices, one more SpGEMM |
| Aggressive coarsening | Fewer levels, lower memory, less latency | More iterations (7 to 12 in the ATPESC example) |
| $\ell_1$-Jacobi / Chebyshev smoothing | Fully parallel, SpMV-shaped | Weaker than Gauss-Seidel per sweep |
| Reusing setup across solves | Setup amortized over many right-hand sides | Hierarchy may degrade as the matrix drifts |
| Tensor-core SpGEMM (AmgT) | 1.3 to 1.6x setup over hypre on NVIDIA | Block format, only helps where tiles are dense |
| Lower precision on coarse levels | Less memory | Little speed so far (2 to 4% in AmgT on NVIDIA) |

Open problems:

- **Setup is still the expensive half.** Even after hypre's 2022 work, setup was 53% of total time in the A100 test; applications that set up once per time step pay it every step. Pattern reuse (PETSc's state-gated PtAP) helps only when the sparsity pattern is fixed.
- **Coarse levels and agglomeration.** Below roughly $10^5$ rows a level costs launches and messages, not bytes. When to stop coarsening, when to gather onto fewer GPUs and how to solve the bottom are still per-application tuning, as the [[Krylov Solvers on GPUs]] note also flags.
- **Rectangular blocks and vendor libraries.** Systems of PDEs need block SpGEMM shapes that cuSPARSE, rocSPARSE and Kokkos Kernels don't provide, so each solver library writes its own ([Adams](https://arxiv.org/pdf/2607.28891)).
- **Parallel coarsening changes the method.** PMIS and MIS-2 give irregular hierarchies that converge differently from the sequential originals; results depend on random seeds and rank counts unless made deterministic ([[Deterministic and Batch-Invariant Kernels]]).
- **Strength of connection for hard problems.** The threshold $\theta$ is a heuristic; anisotropic, elasticity and coupled multiphysics problems need different values or different strength measures, and hypre's docs only say elasticity "often" needs a larger one.
- **Precision per level.** hypre v3 has the plumbing for per-level precision but not yet the GPU tuning; whether FP32 or FP16 coarse levels pay anywhere other than memory is open.

## ***Resources***
---
*Theory first, then the papers that made AMG run on GPUs, then the library documentation and the 2026 measurements.*

**Theory**
- [Algebraic Multigrid Methods](https://arxiv.org/pdf/1611.01917), Xu and Zikatanov, Acta Numerica 2017: two-level theory, smoothers, coarse spaces.
- [Algebraic multigrid by smoothed aggregation for second and fourth order elliptic problems](https://portal.mardi4nfdi.de/wiki/Publication:1913345), Vaněk, Mandel, Brezina, Computing 56, 1996.

**GPU algorithms**
- [Exposing Fine-Grained Parallelism in Algebraic Multigrid Methods](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf), Bell, Dalton, Olson, NVIDIA technical report 2011.
- [A GPU Accelerated Aggregation Algebraic Multigrid Method](https://ar5iv.labs.arxiv.org/html/1403.1649), Gandham, Esler, Zhang, 2014.
- [AmgX: A Library for GPU Accelerated Algebraic Multigrid and Preconditioned Iterative Methods](https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative), Naumov et al., SIAM SISC 2015.
- [Parallel, Portable Algorithms for Distance-2 Maximal Independent Set and Graph Coarsening](https://arxiv.org/pdf/2204.02934), Kelley and Rajamanickam, 2022.
- [Multi-GPU aggregation-based AMG preconditioner for iterative linear solvers](https://ar5iv.labs.arxiv.org/html/2303.02352), Bernaschi, Celestini, D'Ambra, Vella, 2023.
- [AmgT: Algebraic Multigrid Solver on Tensor Cores](https://www.ssslab.cn/assets/papers/2024-lu-AmgT.pdf), Lu et al., SC24 (pre-final PDF; [artifact](https://zenodo.org/records/12581722)).
- [Three-precision algebraic multigrid on GPUs](https://icl.utk.edu/node/1766), Tsai, Beams, Anzt, FGCS 2023.
- [Optimal Polynomial Smoothers for Parallel AMG](https://arxiv.org/pdf/2407.09848), D'Ambra, Durastante, Filippone, Massei, Thomas.
- [Efficient GMRES+AMG on GPUs: Composite smoothers and mixed V-cycles](https://www.cisl.ucar.edu/opensky-publications/articles:42433/efficient-gmresamg-on-gpus-composite-smoothers-and-mixed-v-cycles), Thomas and Baker, SIAM SISC 2024.

**hypre**
- [BoomerAMG documentation](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html): GPU-supported options and sample settings.
- [ECP: GPU-based algebraic multigrid in hypre](https://www.exascaleproject.org/highlight/a-new-approach-in-the-hypre-library-brings-performant-gpu-based-algebraic-multigrid-to-exascale-supercomputers-and-the-general-hpc-community/), April 2021, and [Ruipeng Li's ECP 2022 slides](https://www.exascaleproject.org/wp-content/uploads/2022/06/LiRuipengBofSlides.pdf) (PMIS, MM-ext interpolation, hash SpGEMM).
- [hypre v3 announcement](https://computing.llnl.gov/about/newsroom/hypre-v3), LLNL, March 2026.
- [hypre at ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/hypre.pdf): GPU guidance and Tuolumne, Frontier and Polaris numbers.

**Other libraries and 2026 work**
- [AmgX on GitHub](https://github.com/NVIDIA/AMGX) and its [releases](https://github.com/NVIDIA/AMGX/releases).
- [A Natively Blocked, Device-Resident Algebraic Multigrid GPU Path in PETSc](https://arxiv.org/pdf/2606.24748) and [Reducing Data Movement in the Galerkin Product of Block Algebraic Multigrid on GPUs](https://arxiv.org/pdf/2607.28891), Mark Adams, 2026.
- [ACC-AMG artifact](https://zenodo.org/records/19649488), April 2026.
- [Parallel matching-based AMG preconditioners for elliptic equations discretized by IgA](https://arxiv.org/abs/2511.21268), D'Ambra, Durastante, Filippone, 2025/2026.

## ***Related Notes***
---
*AMG is a consumer of sparse kernels and a supplier of preconditioners; these are the notes on either side of it.*

- [[Krylov Solvers on GPUs]] — The CG and GMRES loops that AMG preconditions, and their synchronization costs.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — How the Galerkin product's SpGEMMs are sized, accumulated and balanced.
- [[Sparse Linear Algebra on GPUs]] — SpMV, SpGEMM and cuSPARSE: the kernels inside every AMG level.
- [[Incomplete Factorization Preconditioners on GPUs]] — ILU smoothers and the triangular-solve problem.
- [[HPCG and HPG-MxP Optimization]] — Geometric multigrid with Gauss-Seidel, the benchmark cousin of AMG.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — MIS, coloring and matching, the graph kernels behind parallel coarsening.
- [[Graph Analytics on GPUs]] — Frontier-based traversal and the load-balancing tricks these graph kernels share.
- [[Sorting and Hashing on GPUs]] — Hash accumulators and sort-based SpGEMM.
- [[Tensor Cores]] — Where AmgT and ACC-AMG run dense SpGEMM tiles.
- [[Roofline Model and Arithmetic Intensity]] — Why a V-cycle is a bandwidth problem.
- [[CUDA Graphs]] — Removing launch gaps on coarse levels.
- [[Programmatic Dependent Launch]] — Overlapping the tails of back-to-back small kernels.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Precision mixing in the outer solver.
- [[Tridiagonal and Banded Solvers on GPUs]] — Line relaxation inside multigrid for anisotropic problems.
- [[AMD MI300A and APU Programming]] — The APU behind the Tuolumne and El Capitan runs.
- [[Multi-GPU Communication - NVLink and NCCL]] — Halo exchanges that dominate coarse levels at scale.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — A contact solver whose block-Jacobi PCG diverges at large stiffness contrasts and now offers multigrid.
