---
tags:
  - gpu-programming
  - libraries
  - ode
  - stiff-solvers
  - chemical-kinetics
  - combustion
  - astrochemistry
  - bdf
  - batched
  - sparse-lu
  - sundials
aliases:
  - GPU Chemistry Integration
  - Stiff Chemistry on GPUs
  - Batched Chemical Kinetics on GPUs
  - Operator-Split Chemistry on GPUs
  - KROME-X
  - Batched CVODE
status: complete
sources:
  - https://arxiv.org/pdf/2610.28917
  - https://arxiv.org/html/2405.01713v1
  - https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf
  - https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk
  - https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html
  - https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html
  - https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/
  - https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf
  - https://docs.nvidia.com/cuda/cudss/latest/index.html
  - https://exanauts.github.io/CUDSS.jl/dev/uniform_batch
  - https://ar5iv.labs.arxiv.org/html/1309.2710
  - https://ar5iv.labs.arxiv.org/html/1607.03884
  - https://ar5iv.arxiv.org/html/1605.03262
  - https://www.osti.gov/servlets/purl/1881665/
  - https://arxiv.org/html/2510.23993v2
  - https://www.sciencedirect.com/science/article/abs/pii/S0016236125033538
  - https://arxiv.org/html/2411.02640v2
  - https://arxiv.org/html/1809.01029
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Cell Is a Small Stiff ODE|One Cell Is a Small Stiff ODE]]
    - [[#BDF, the Newton Matrix and When It Is Rebuilt|BDF, the Newton Matrix and When It Is Rebuilt]]
    - [[#What One Factorization Costs|What One Factorization Costs]]
    - [[#CY vs YC Layouts|CY vs YC Layouts]]
    - [[#Static-Pivot Sparse LU|Static-Pivot Sparse LU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Operator-Split Step|The Operator-Split Step]]
    - [[#Design 1 - Host-Driven Lockstep CVODE (Pele, Nyx)|Design 1: Host-Driven Lockstep CVODE (Pele, Nyx)]]
    - [[#The Batched Linear Solvers|The Batched Linear Solvers]]
    - [[#Design 2 - Per-Cell BDF in One Thread (KROME-X)|Design 2: Per-Cell BDF in One Thread (KROME-X)]]
    - [[#Design 3 - Explicit, Stabilized and One-Step Implicit Kernels|Design 3: Explicit, Stabilized and One-Step Implicit Kernels]]
    - [[#Worked Example - Lockstep vs Per-Cell on a Long-Tailed Batch|Worked Example: Lockstep vs Per-Cell on a Long-Tailed Batch]]
    - [[#Failures, Fallback and GPU-CPU Agreement|Failures, Fallback and GPU-CPU Agreement]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Reacting-flow and astrophysics codes split chemistry off the flow, which leaves one small, stiff ODE per grid cell, millions of them per step. On GPUs the field has two answers: keep a mature integrator on the host and advance whole batches of cells in lockstep with batched linear solves, or put a full implicit integrator in every GPU thread so each cell picks its own steps.*

- **The workload.** After operator splitting, each cell is a zero-dimensional reactor with tens to hundreds of species. Chemistry can take "more than 70%" of Pele's resources ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). The systems are stiff, so solvers are implicit (BDF) and every step factors a Newton matrix $M = I - \gamma J$ ([CVODE math](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html)).
- **Lockstep (Pele, Nyx).** SUNDIALS CVODE runs on the host over a batch of cells, vector operations run on the GPU, and the block-diagonal Jacobian is factored with MAGMA batched LU, "1.5 to 10 times faster than its cuSPARSE counterpart". The catch: "the overall effort to advance a block of cells is determined by the most difficult ones in the set" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Per-cell (KROME-X, Oct 2026).** A C++ port of CVODE's BDF runs one cell per thread, "with its own step sizes, order, Newton matrix, and error control"; it was 2.5× faster than SUNDIALS+MAGMA on $10^4$ differing cells, and reached 5 to 30× the throughput of the A100's share of the node at $10^5$ cells ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **The linear algebra decides the layout.** Batched direct solvers need each cell's components adjacent (CY order); coalesced per-thread loads need each component's cells adjacent (YC order). Sparse LU with a fixed pivot order makes the factorization branch-free and identical across threads ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Memory Coalescing]]).
- **The limits.** Warp divergence makes heterogeneous cells cost 1.7–2.7× uniform ones on the GPU; memory, not arithmetic, caps large mechanisms (a 655-species network fits only about $1.5\times10^4$ cells on a 64 GB A100 and still loses to eight CPU cores) ([KROME-X](https://arxiv.org/pdf/2610.28917)).

## ***The Problem***
---
*Chemistry turns a fluid code into millions of independent, stiff, uneven ODE solves per time step. They are too small to fill a GPU one at a time and too uneven to batch without waste.*

- **Where the ODEs come from.** Reacting-flow codes advance transport and chemistry separately (operator splitting). During the chemistry substep each cell is a closed reactor: species mass fractions $Y_k$ and temperature $T$ change only through reactions. In Pele, operator splitting yields an independent ODE for the reaction term in each mesh cell ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf)). Nyx's heating-cooling solve is the same pattern with one scalar ODE per cell ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **It dominates the cost.** Pele integration can take "more than 70%" of resources and Nyx's heating-cooling "as much as 30%" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)); combustion papers commonly cite chemistry at "over 90%" of the cost with detailed mechanisms ([Carreon et al.](https://arxiv.org/html/2510.23993v2)).
- **It is stiff.** Reaction timescales span many orders of magnitude, so explicit methods need tiny steps. In Pele's dodecane case mass fractions span $10^{-10}$ to 1 and temperatures 450 K to over 2400 K; an explicit ARKODE method took 196.3 steps on average against 4.9 for implicit CVODE ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **It is uneven.** An igniting cell and an inert one need wildly different work: "some cells finish time integration in a few steps, while other cells require hundreds to thousands of steps" ([Carreon et al.](https://arxiv.org/html/2510.23993v2)). Any batching that shares control flow pays for the hardest cell; any that splits it pays in [[Warp Divergence and Warp-Level Primitives|warp divergence]].
- **And each cell is medium-sized.** With $n$ species the Newton matrix is $(n+1)^2$ (species plus temperature). At $n = 53$ that is 23 KB in FP64, far beyond a thread's registers, so a per-thread implicit solver keeps its matrix in local or global memory ([[Register Pressure and Spilling]]). At $n = 655$ the per-cell state is megabytes ([KROME-X](https://arxiv.org/pdf/2610.28917)).

This note is the chemistry-specific companion to [[Batched Adaptive ODE Solvers on GPUs]], which covers the general batching models (joint, lockstep, per-thread) and their costs.

## ***Foundations***
---
*Five pieces explain every design below: the shape of the per-cell ODE, CVODE's BDF and its reuse rules, the cost of one factorization, the two memory layouts, and why a fixed pivot order suits SIMT hardware.*

### One Cell Is a Small Stiff ODE

For a constant-volume reactor (PelePhysics' "CV" reactor keeps density fixed and integrates energy ([PelePhysics docs](https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html))):

$$\frac{dY_k}{dt} = \frac{W_k\,\dot\omega_k(Y, T)}{\rho}, \quad k = 1,\dots,n, \qquad \frac{dT}{dt} = -\frac{1}{\rho\,c_v}\sum_{k} e_k W_k \dot\omega_k .$$

*In words: each species changes at its molar production rate $\dot\omega_k$ times its molecular weight $W_k$, per unit density; temperature changes because reactions convert chemical energy into heat ($e_k$ is species $k$'s internal energy per unit mass, $c_v$ the mixture heat capacity). This is the textbook form; codes may integrate energy instead of $T$.* The rates $\dot\omega_k$ are sums of Arrhenius terms over hundreds to thousands of reactions, each with an `exp` and a power, which is why rate evaluation is expensive and why code generators (CEPTR in PelePhysics, pyJac, KinetiX, KROME-X's `.knet` generator) emit mechanism-specific code for rates and, except KinetiX, analytic Jacobians; pyJac-v2 went back from fully unrolled code to generated loops because unrolling caused large files and compiler failures ([[Chemical Kinetics Code Generation for GPUs]], [pyJac-v2](https://arxiv.org/html/1809.01029), [PelePhysics docs](https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html), [pyJac](https://ar5iv.arxiv.org/html/1605.03262), [KinetiX](https://arxiv.org/html/2411.02640v2), [KROME-X](https://arxiv.org/pdf/2610.28917)).

**Analytic vs finite-difference Jacobians.** A finite-difference Jacobian costs $n+1$ extra rate evaluations and branches on per-component perturbation sizes. pyJac's generated analytic Jacobians beat first-order finite differences by 3 to 7.5× ([pyJac](https://ar5iv.arxiv.org/html/1605.03262)); KROME-X's symbolic Jacobian cuts the rate evaluations per Jacobian for a 655-species network from about 1300 to about 4 ([KROME-X](https://arxiv.org/pdf/2610.28917)); in Pele "the analytical Jacobian is consistently faster than the numerical Jacobian" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). On GPUs finite differences are worse still: they "greatly decreased integrator performance due to thread divergence" ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)).

### BDF, the Newton Matrix and When It Is Rebuilt

CVODE's BDF methods (orders 1 to 5) solve a nonlinear system each step by a modified Newton iteration with

$$M \approx I - \gamma J, \qquad J = \frac{\partial f}{\partial y}, \qquad \gamma = h_n\,\beta_{n,0},$$

and measure every error in the weighted RMS norm with weights $W_i = 1/(\mathrm{rtol}\,|y_i| + \mathrm{atol}_i)$ ([CVODE math](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html)).

*In words: each step solves "where must the state be so the BDF formula balances", using a matrix that blends the identity with the step size times the Jacobian. The norm divides each component's error by what that component is allowed.*

CVODE saves work by not rebuilding $M$ every step. It updates $M$ when "more than 20 steps have been taken since the last update", when $|\gamma/\bar\gamma - 1| > 0.3$, or after a convergence or error-test failure; it re-evaluates $J$ itself after "more than 50 steps"; and it allows "at most 3" Newton iterations per attempt, with a convergence test $R\|\delta_m\| < 0.1\,\epsilon$ ([CVODE math](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html)). Every one of these is a data-dependent branch. In a per-cell solver, each thread takes them differently; in a lockstep batch, the whole batch takes them together.

### What One Factorization Costs

Dense LU of an $m \times m$ matrix costs about $\tfrac{2}{3}m^3$ flops and $8m^2$ bytes in FP64.

| Mechanism | $m$ (species + T) | Flops per dense LU | Bytes per matrix |
|---|---|---|---|
| Hydrogen, 9 species ([Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1309.2710)) | 10 | ≈ 670 | 800 B |
| n-dodecane DOD53 ([SUNDIALS](https://arxiv.org/html/2405.01713v1)) | 54 | ≈ $1.05\times10^5$ | 23 KB |
| Ethylene, 111 species ([Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1309.2710)) | 112 | ≈ $9.4\times10^5$ | 100 KB |
| DarkCloud, 655 equations ([KROME-X](https://arxiv.org/pdf/2610.28917)) | 655 | ≈ $1.9\times10^8$ | 3.4 MB |

*Worked example (DOD53): $\tfrac{2}{3}\cdot 54^3 = \tfrac{2}{3}\cdot 157{,}464 \approx 105{,}000$ flops and $54^2 \cdot 8 = 23{,}328$ bytes.* A thread holds at most 255 32-bit registers, about 1 KB, so even the dodecane matrix lives in memory, and per-thread solvers live or die on how that memory is laid out ([[Register Pressure and Spilling]], [[GPU Memory Hierarchy]]).

*Worked example (memory cap): KROME-X reports about 7 MB per cell for the dense 655-equation case, which is about two 3.4 MB matrices (our reading: a saved Jacobian plus the Newton matrix, as CVODE keeps both). A 64 GB A100 then holds roughly $64\times10^9 / 7\times10^6 \approx 9{,}000$ cells; at the sparse version's 4 MB per cell, $64\times10^9 / 4\times10^6 = 16{,}000$, matching the paper's estimate of roughly $1.5\times10^4$ ([KROME-X](https://arxiv.org/pdf/2610.28917)).*

### CY vs YC Layouts

A batch of $N_{\text{cell}}$ cells with $m$ components each can be stored two ways:

| Layout | Index of component $i$ of cell $c$ | Good for | Bad for |
|---|---|---|---|
| **CY** (cell-major: all components of one cell adjacent) | $c \cdot m + i$ | Block-diagonal Jacobian with one dense block per cell, which batched direct solvers need | One-thread-per-cell loads: neighbouring threads are $8m$ bytes apart |
| **YC** (component-major: all cells of one component adjacent) | $i \cdot N_{\text{cell}} + c$ | Coalesced per-thread loads; matrix-free GMRES | "incompatible with the use of so-called 'batched linear solvers'" |

The trade-off and the quoted phrase are from the SUNDIALS paper, which makes YC the default for matrix-free approaches and CY for assembled-Jacobian approaches ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). KROME-X stores arrays "contiguously per cell or interleaved across cells" (element $i$ of cell $c$ at $c + i \cdot N_{\text{cell}}$, its YC), and picks "contiguous if the cells fit within the device's resident threads, or interleaved above" ([KROME-X](https://arxiv.org/pdf/2610.28917)).

*Worked example (DOD53, $m = 54$, CY, one thread per cell): a warp reading component $i$ touches 32 addresses $54 \cdot 8 = 432$ bytes apart, so each 8-byte value pulls its own 32-byte sector: 25% of the fetched bytes are used. In YC the 32 values are consecutive, 256 bytes in eight sectors, 100% used* ([[Memory Coalescing]]).

### Static-Pivot Sparse LU

Chemistry Jacobians are sparse because each species takes part in a minority of reactions. A sparse LU with *partial pivoting* chooses row swaps from the numbers, so the fill pattern and the instruction stream change from cell to cell. A *static-pivot* LU fixes the elimination order once (from a fill-reducing ordering) and reuses it for every cell and every step:

- **Same code for every thread.** With a fixed order and fixed fill, the factorization is straight-line code over a fixed list of nonzeros; a generator can emit it per mechanism. Only the values differ between threads, so a warp runs it without divergence.
- **Same symbolic analysis for the whole batch.** Library batched sparse solvers exploit the same idea: cuDSS's uniform batch solves "multiple systems with the same sparsity pattern", doing the symbolic analysis once and storing values for the whole batch in one strided array ([cuDSS docs](https://docs.nvidia.com/cuda/cudss/latest/index.html), [CUDSS.jl](https://exanauts.github.io/CUDSS.jl/dev/uniform_batch)).
- **A zero pivot becomes a failed step.** Without pivoting, a tiny pivot can appear. KROME-X counts a zero pivot as a failed step, so the integrator retries with a smaller $h$, which makes $M = I - \gamma J$ closer to the identity ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **When it pays.** KROME-X switches to sparse static-pivot LU automatically when it "needs less than 10% of the floating-point operations of the dense LU", orders species by minimum degree and eliminates $T$ as a dense border. On the 655-species Semenov network the factors fill 11% of the matrix, a factorization takes 73× fewer operations, and the run is 2.2× faster than LAPACK on one core ([KROME-X](https://arxiv.org/pdf/2610.28917)).

## ***How We Got Here***
---
*GPU chemistry started with explicit per-thread solvers in the early 2010s because implicit ones diverged and spilled; exascale codes then made host-driven batched CVODE the production standard, and 2026 brought full per-cell BDF into GPU threads.*

```mermaid
timeline
    title Stiff chemistry integration on GPUs
    Before 2013 : Stone and Davis - per-thread vs per-block integration, GPU CVODE port
    2013 : Niemeyer and Sung - RKC stabilized explicit solver for moderately stiff chemistry
    2014 : Singe - warp-specialized DSL compiler for combustion chemistry
    2016 : pyJac - generated analytic Jacobians in C and CUDA
    2017 : Curtis et al. - per-thread Radau-IIA and exponential integrators
    2021 : TChem v2 on Kokkos - batched kinetics, TrBDF2 : Ginkgo batched iterative solvers on PeleLM matrices
    2024 : SUNDIALS batched CVODE and ARKODE for Pele and Nyx at exascale
    2025 : SUNDIALS 7.5 Ginkgo batched linear solver : Carreon et al. bulk-sparse explicit chemistry on H100
    2026 : SD-SEULEX in Fuel : KROME-X per-cell BDF in threads
```

| Year | Milestone | Source |
|---|---|---|
| Before 2013 | Stone and Davis compare one thread per ODE with one block per ODE and find per-thread better for roughly $10^4$ or more ODEs; their GPU CVODE port "performed only slightly better than a multi-core CPU version would" | Cited in [Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884) and [Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1309.2710) |
| 2013 | Niemeyer and Sung use the stabilized explicit RKC method for moderately stiff chemistry: more than 65× over one core and up to 57× over six-core VODE for methane at large batches, but at best 2.5× *slower* than six-core VODE for ethylene with a large step | [Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1309.2710) |
| 2014 | Singe splits chemistry kernels across warps with named barriers, "up to 3.75X faster" than data-parallel kernels | [[Warp Specialization]] |
| 2016 | pyJac generates analytic Jacobians for C and CUDA, 3 to 7.5× faster than finite differences | [pyJac](https://ar5iv.arxiv.org/html/1605.03262) |
| 2017 | Curtis, Niemeyer and Sung: per-thread Radau-IIA is "the most efficient GPU algorithm in all cases", equal to CVODE on 12–38 Xeon cores at a $10^{-6}$ s step but only about three cores for methane at $10^{-4}$ s | [Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884) |
| 2020–21 | Sandia's TChem v2 adds batched, Kokkos-based kinetics with a TrBDF2 integrator and AD Jacobians; Aggarwal et al. benchmark Ginkgo's batched iterative solvers on PeleLM matrices with a per-system stopping test | [TChem](https://www.osti.gov/servlets/purl/1881665/), [ScalA 2021](https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/) |
| 2024 | Balos et al. describe SUNDIALS for "many independent ODE systems" in Pele and Nyx on Summit, Frontier and Perlmutter | [SUNDIALS](https://arxiv.org/html/2405.01713v1) |
| Sep 2025 | SUNDIALS v7.5.0 adds `SUNLINEARSOLVER_GINKGOBATCH` and `SUNMATRIX_GINKGOBATCH` to solve batched or block linear systems with Ginkgo | [Release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk) |
| Oct 2025 | Carreon et al. run explicit adaptive chemistry on H100s with a "bulk-sparse" scheme that re-launches on the unfinished cells | [Carreon et al.](https://arxiv.org/html/2510.23993v2) |
| Nov 2025 | SD-SEULEX with generated analytic sparse Jacobians in *Fuel* (2026 issue) | [Cai et al.](https://www.sciencedirect.com/science/article/abs/pii/S0016236125033538) |
| Oct 2026 | KROME-X: a CVODE-BDF port in one thread per cell, with host fallback | [KROME-X](https://arxiv.org/pdf/2610.28917) |

## ***How It Works***
---
*Every design wraps the same per-cell solve in a different execution model. Where the integrator's control flow runs (host or thread) decides the layout, the linear solver, the cost of uneven cells and what happens when a cell fails.*

### The Operator-Split Step

```mermaid
flowchart LR
    A["Transport half step<br/>(advection, diffusion)"] --> B["Gather cells into batches<br/>(box, patch or ODE-grid)"]
    B --> C{"Chemistry over dt<br/>per cell, implicit"}
    C --> D["Scatter new Y, T back"]
    D --> E["Transport half step"]
    subgraph C1["Inside the chemistry substep"]
        F["Rates and analytic Jacobian<br/>(generated code)"] --> G["Factor M = I - gamma J<br/>(when stale)"]
        G --> H["Newton iterations<br/>(at most 3)"]
        H --> I{"Error test<br/>WRMS at most 1?"}
        I -- reject --> F
        I -- accept --> J["Next substep"]
    end
    C -.-> C1
```

Pele batches "all the cells in a given patch", and the application chooses the batch size, large enough to amortize launches and small enough to fit in memory; Pele's tests ran batches of 512 to 262,144 cells ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). To balance the chemistry load separately from the flow, PeleLMeX distributes "a second auxiliary set of grid patches (called the 'ODE-grid')", rebuilt at each AMR regrid, which "alone provided a 10% to 15% reduction of the overall PeleLMeX compute time" on Frontier ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). Carreon et al.'s split is the classic Strang form, with the flow held fixed during the local chemistry integration ([Carreon et al.](https://arxiv.org/html/2510.23993v2)).

### Design 1 - Host-Driven Lockstep CVODE (Pele, Nyx)

One CVODE instance integrates the whole batch as one big ODE. On GPU, the docs describe $n$ cells solved together in one CVODE instance with one thread per cell for the right-hand side, and a block-sparse Jacobian for the group ([PelePhysics docs](https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html)). The integrator logic (step size, order, Newton loop, error test) runs on the CPU; each vector operation, rate evaluation and linear solve is a GPU kernel.

```mermaid
sequenceDiagram
    participant H as Host (CVODE logic)
    participant G as GPU
    H->>G: rates and RHS for all cells (one thread per cell)
    H->>G: analytic Jacobian blocks (if stale)
    H->>G: batched getrf on all blocks (if M is stale)
    loop Newton, at most 3 iterations
        H->>G: residual vector ops
        H->>G: batched getrs (one triangular pair per cell)
        G-->>H: WRMS norm (reduction)
    end
    G-->>H: error-test norm (reduction)
    Note over H: accept or reject one shared step h for the whole batch
```

Key properties, all from the SUNDIALS paper unless marked:

- **One step size for everyone.** "Within each batch, all cells are integrated in lock-step with subcycled time steps", and $dt_{\text{chem}}$ is "typically constrained by the stiffest cell in the batch". Subcycling and "even local nonlinear solves will be dictated by the most difficult cells in the batch" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **CPU tricks that stop working.** On the CPU, sharing one Jacobian among similar cells cuts integration effort "by factors of 4-10 or more" and caching Arrhenius terms across neighbouring cells by "another factor of 2-3"; neither applies to the GPU path because "all cells within each batch are integrated in lockstep" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Jacobian memory.** Storage is needed "across all cells at once, and this dramatically increases the memory required" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Tolerances by typical value.** Pele sets $\mathrm{atol}_i = \eta\,\tilde y_i$ with $\tilde y_i$ the mid-range of species $i$ over the domain and $\eta = 10^{-10}$; this cut PeleC run time about 25%, mainly by reducing GMRES iterations about 30% ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Kernel-level gains.** Fusing CVODE vector operations gave "approximately 7% to 8%" on Nyx, the SUNMemory API "approximately 2×" over managed memory, and a shared-memory reduction was "approximately four times faster than using atomic operations" on an MI100 ([SUNDIALS](https://arxiv.org/html/2405.01713v1), [[Kernel Fusion]], [[Parallel Reduction and Scan]]).
- **Scale.** Nyx kept 76% of throughput from 2 to 8,192 Frontier nodes ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).

Because control stays on the host, each Newton iteration costs several launches and a device-to-host norm; this is why the design wants large batches ([[Kernel Launch Internals and Launch Overhead]], [[CUDA Graphs]]).

### The Batched Linear Solvers

| Solver | How it works | Evidence |
|---|---|---|
| **MAGMA batched dense LU** (CY layout) | `getrf` on every block only when the Jacobian updates, `getrs` at each Newton iteration ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf)) | "1.5 to 10 times faster than its cuSPARSE counterpart"; for larger mechanisms "significantly faster" than matrix-free GMRES; modified Newton with dense direct solves was at least an order of magnitude faster than Newton-Krylov in the PeleLMeX regime ([SUNDIALS](https://arxiv.org/html/2405.01713v1)) |
| **Matrix-free GMRES** (YC layout) | Jacobian-vector products only, no assembled matrix | Still the more efficient choice in most cases for the small DRM21 mechanism ([SUNDIALS](https://arxiv.org/html/2405.01713v1)) |
| **cuSolverSp batched QR** (deprecated since CUDA 13.0 in favor of cuDSS) | Sparse QR on the shared pattern; PelePhysics option `cvode.solve_type = 5` with an analytic Jacobian | Listed in the (older) PelePhysics GPU docs alongside a generated Gauss-Jordan solver and GMRES ([PelePhysics docs](https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html)) |
| **Ginkgo batched iterative** (Richardson, BiCGSTAB, GMRES) | One matrix block per GPU thread block, data kept on the GPU, three launches (scale, solve, unscale); each system has its own stopping test | In SUNDIALS since v7.5.0; LLNL reports batched linear solvers give "as much as 10x speedup over non-batched in Pele" ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf), [release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk), [ScalA 2021](https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/)) |
| **cuDSS uniform batch** | Sparse direct with one symbolic analysis for all matrices of a pattern | cuDSS 1.0 lists uniform and non-uniform batching and hybrid host/device modes ([cuDSS docs](https://docs.nvidia.com/cuda/cudss/latest/index.html)); no published chemistry benchmark found this run; see [[Batched Sparse Direct Solvers on GPUs]] |

Batched iterative solvers have a structural edge over batched sparse QR: in a related (fusion-plasma, not chemistry) batch of 992-row matrices, Ginkgo's batched BiCGSTAB was "approximately 10 to 30 times faster" than cuSOLVER's batched sparse QR ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). The batched-dense side is covered in [[Batched Small-Matrix Linear Algebra]]; the iterative side in [[Krylov Solvers on GPUs]].

### Design 2 - Per-Cell BDF in One Thread (KROME-X)

KROME-X generates a mechanism-specific core (rates, right-hand side, analytic Jacobian, thermal terms) and runs it under "a C++ port of the CVODE BDF method of SUNDIALS 7.9", which reproduces CVODE bitwise on its benchmark problems. Device code is C++17 "in a C-like style" (no exceptions, virtual functions or dynamic containers), compiled for CUDA and HIP through [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar|Kokkos]], with "one kernel" running "one thread per cell" ([KROME-X](https://arxiv.org/pdf/2610.28917)).

The shape of such a kernel (illustrative, not KROME-X's code):

```cuda
// One thread integrates one cell over the split step dt.
// State is interleaved (YC): component i of cell c lives at y[i * ncell + c].
__global__ void react(double* y, int ncell, double dt, int* status) {
  int c = blockIdx.x * blockDim.x + threadIdx.x;
  if (c >= ncell) return;
  CellView cell{y + c, ncell};       // cell.y(i) reads y[c + i * ncell]
  BdfState s = bdf_init(cell, dt);   // own h, order q, history, saved J and M
  double t = 0.0;
  while (t < dt) {                   // trip count differs per cell
    if (!bdf_step(cell, s, dt - t)) {  // Newton + LU + error test
      status[c] = CELL_FAILED;         // keep input; host re-solves it
      return;
    }
    t += s.h_used;
  }
  status[c] = CELL_OK;
}
```

- **Line 5:** one thread is one reactor; there is no inter-thread communication at all.
- **Line 7:** the view hides the interleaved indexing, so warp loads of component $i$ are coalesced.
- **Line 8:** each thread owns a complete CVODE state, including its own Jacobian and Newton matrix in global memory.
- **Lines 10–15:** the step loop, Newton loop and accept/reject are per thread, so easy cells finish early and idle their lanes; that is the divergence cost.
- **Line 12:** a failed cell does not abort the kernel; it records a flag and returns.

Inside `bdf_step`, the factorization for a sparse mechanism is generated straight-line code with a fixed pivot order (again illustrative):

```cuda
// Generated for one mechanism: elimination order and fill fixed offline.
// a[k] is the k-th stored nonzero of M = I - gamma*J for this cell.
__device__ bool lu_static(double* a) {
  if (a[0] == 0.0) return false;  // zero pivot: report a failed step
  a[3] /= a[0];                   // L(1,0) = M(1,0) / U(0,0)
  a[4] -= a[3] * a[1];            // U(1,1) -= L(1,0) * U(0,1)
  a[5] -= a[3] * a[2];            // fill-in slot reserved by the analysis
  /* ... one line per nonzero update, the same for every thread ... */
  return true;
}
```

- **Line 4:** the only branch is the zero-pivot test; there are no row swaps.
- **Lines 5–7:** every thread executes the same instructions on its own values, so the factorization itself does not diverge; only how often each cell refactors does.

Measured on one A100 against eight Xeon cores (that GPU's share of a 32-core node), time per cell in μs on heterogeneous cells ([KROME-X](https://arxiv.org/pdf/2610.28917)):

| Network (equations) | 1 core | 8 cores | A100, $10^4$ cells | A100, $10^5$ | A100, $10^6$ |
|---|---|---|---|---|---|
| Collapse-Metals (28) | 127 | 18.4 | 9.08 | 2.84 | 1.81 |
| Photo-RT (44) | 323 | 43.1 | 34.0 | 10.7 | 6.65 |
| DustEvol (55) | $2.1\times10^5$ | $2.9\times10^4$ | 4987 | 864 | — |
| DarkCloud (655) | $3.8\times10^4$ | 5956 | 9720 (at $1.2\times10^4$ cells) | — | — |

```mermaid
xychart-beta
    title "KROME-X Collapse-Metals: microseconds per cell (lower is better)"
    x-axis ["8 CPU cores", "A100 1e4 cells", "A100 1e5 cells", "A100 1e6 cells"]
    y-axis "us per cell" 0 --> 20
    bar [18.4, 9.08, 2.84, 1.81]
```

*Reading the table: for Collapse-Metals the GPU's advantage grows from $18.4/9.08 \approx 2.0\times$ at $10^4$ cells to $18.4/1.81 \approx 10.2\times$ at $10^6$, because more cells hide more latency ([[Occupancy and Latency Hiding]]). DarkCloud never gets there: it runs at 0.61× the eight-core throughput, the time per cell falls as $N^{-0.7}$, about $2.5\times10^4$ cells would be needed to match eight cores, and only about $1.5\times10^4$ fit. "The GPU memory, not the arithmetic, sets the limit", and the paper concludes that networks of hundreds of species are still best run on CPUs* ([KROME-X](https://arxiv.org/pdf/2610.28917)).

Large calls are split into chunks (by default within 80% of free device memory), and device buffers persist between calls so the fluid code does not reallocate each step ([KROME-X](https://arxiv.org/pdf/2610.28917)).

### Design 3 - Explicit, Stabilized and One-Step Implicit Kernels

Before per-cell BDF was practical, GPU codes avoided its variable Newton loop:

| Method | Why it fits a thread | Where it breaks |
|---|---|---|
| **RKC** (stabilized explicit, 2nd order) | No linear algebra; reversible reactions rewritten as irreversible pairs to avoid "the conditional statements that may cause thread divergence" | Severe stiffness: ethylene with a large step was 2.5× *slower* than six-core VODE ([Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1309.2710)) |
| **Radau-IIA** (implicit RK, 5th order) | Fixed stage structure; best GPU solver of its study | Degrades sharply with stiffness; "thread divergence and memory traffic were identified as the main limiters" ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)) |
| **Rosenbrock** (linearly implicit) | One factorization and a fixed number of solves per step | Covered in [[Batched Adaptive ODE Solvers on GPUs]] (DiffEqGPU, Modax) |
| **Explicit adaptive, bulk-sparse** | Run all cells for a few substeps, then only the unfinished ones once fewer than $10^4$ remain | Explicit stability limits; accepts some warp divergence in exchange for fewer launches; up to 6× on the chemistry routine over earlier GPU versions on H100 ([Carreon et al.](https://arxiv.org/html/2510.23993v2)) |
| **SD-SEULEX** (extrapolated linearly implicit Euler) | Analytic sparse Jacobians from a pre-stored interpreter | 75–180× over one CPU core in reactor tests; 6.32–8.53× globally inside OpenFOAM with one GPU serving 8 CPU ranks ([Cai et al.](https://www.sciencedirect.com/science/article/abs/pii/S0016236125033538)) |

The bulk-sparse idea is a lightweight form of the lane compaction discussed in [[Recursive and Adaptive Algorithms on GPUs]] and [[Work Stealing and Dynamic Load Balancing]]; [[Persistent Work-Queue Kernels for Uneven Independent Problems]] compares it with persistent cell queues and lane refill.

### Worked Example - Lockstep vs Per-Cell on a Long-Tailed Batch

*Illustrative numbers, not a measured case.* Take 4,096 cells (128 warps). 95% are near equilibrium and need 5 substeps; 5% (about 205 cells) are igniting and need 200. Count lane-substeps (one cell doing one substep):

| Design | Rule | Lane-substeps | Relative |
|---|---|---|---|
| Lockstep batch | Everyone takes the stiffest cell's 200 | $4096 \times 200 = 819{,}200$ | 1.0 |
| Per-thread, cells in mesh order | Each warp runs to its slowest lane; $P(\text{no igniting cell in a warp}) = 0.95^{32} \approx 0.19$ | $128 \times 32 \times (0.19\cdot5 + 0.81\cdot200) \approx 664{,}000$ | 0.81 |
| Per-thread, cells sorted by stiffness | 7 warps of igniting cells at 200, 121 warps at 5 | $32 \times (7\cdot200 + 121\cdot5) \approx 64{,}000$ | 0.08 |

*In words: if the hard cells are scattered, nearly every warp contains one and per-thread control saves only about 20%; if they are grouped, it saves over 90%.* Real meshes sit between: igniting cells cluster spatially (flame fronts), which helps, and this is the mechanism behind KROME-X's measured 1.7–2.7× heterogeneous penalty, "the price of divergence within a warp" ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Warp Divergence and Warp-Level Primitives]]). Grouping cells by a stiffness proxy (temperature, last step count) before launch is the obvious fix; this run found no production chemistry code that does it.

### Failures, Fallback and GPU-CPU Agreement

- **Host fallback.** In KROME-X "a failed cell keeps its input and returns a named flag"; on the device, failed cells are re-solved on the host, so only true failures are reported. No cell failed in its benchmarks ([KROME-X](https://arxiv.org/pdf/2610.28917)). This keeps rare, hard cells from forcing robustness machinery into every thread.
- **Tight tolerances.** KROME-X defaults to $\mathrm{rtol} = 10^{-8}$ and $\mathrm{atol} = 10^{-20}$ ([KROME-X](https://arxiv.org/pdf/2610.28917)); Pele's study held $\mathrm{rtol} = 10^{-7}$ ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). Both stay in FP64 ([[Rounding-Error Analysis for GPU Kernels]]).
- **Agreement.** GPU and CPU final states differ by $2$–$4\times10^{-3}$ on heterogeneous batches and $10^{-11}$ to $1.4\times10^{-3}$ on uniform ones ([KROME-X](https://arxiv.org/pdf/2610.28917)). Each answer is within tolerance; they differ because different floating-point paths flip accept/reject decisions, after which the step sequences diverge ([[Deterministic Control Flow from Floating-Point Reductions]], [[Certified Floating-Point Decisions on GPUs]]).
- **Coupling in lockstep.** A batch-wide error test makes one cell's step sequence depend on its batch mates, so results can change with the batch decomposition (and with the ODE-grid). The SUNDIALS paper defines the WRMS norm over the whole vector and does not discuss per-cell norms ([SUNDIALS](https://arxiv.org/html/2405.01713v1), [[Deterministic and Batch-Invariant Kernels]]).

## ***Where It Is Now***
---
*As of December 2026, production exascale combustion runs host-driven batched CVODE with MAGMA or Ginkgo batched solvers, while new libraries put whole BDF integrators in GPU threads for small and medium networks and leave large networks on CPUs.*

- **Exascale combustion stays lockstep.** Pele's documented path is SUNDIALS with batched linear solvers on Frontier and Perlmutter ([SUNDIALS](https://arxiv.org/html/2405.01713v1)), and SUNDIALS v7.5.0 (announced Sep 29, 2025) added a Ginkgo batched solver and matrix type to make that path iterative as well as direct ([release notes](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk)). LLNL's Mar 2025 talk puts batched over non-batched at "as much as 10x" in Pele ([CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf)).
- **Per-cell BDF arrived.** KROME-X (Oct 2026) is the first published full variable-order BDF per thread with host fallback, built against SUNDIALS 7.9's CVODE; it beats eight cores by up to 33× (DustEvol, uniform cells higher) and SUNDIALS+MAGMA by 2.5× on $10^4$ differing cells, but SUNDIALS+MAGMA is still faster on nearly identical cells ([KROME-X](https://arxiv.org/pdf/2610.28917)). Its HIP build was compiled but not run on AMD hardware ([KROME-X](https://arxiv.org/pdf/2610.28917), [[ROCm and HIP]]).
- **Engineering CFD uses GPUs as chemistry co-processors.** The 2026 *Fuel* paper's preJacGPUFoam keeps OpenFOAM on CPUs and sends chemistry to GPUs (one GPU per 8 ranks) for 6.32–8.53× overall ([Cai et al.](https://www.sciencedirect.com/science/article/abs/pii/S0016236125033538)).
- **Rate kernels are being regenerated for portability.** KinetiX (ETH, Feb 2025 version) generates rate, thermodynamic and transport kernels compiled through OCCA for CUDA (H100) and HIP (MI250X), up to 1.7× over CEPTR on GPU, but no Jacobian yet ([KinetiX](https://arxiv.org/html/2411.02640v2), [[Chemical Kinetics Code Generation for GPUs]]).
- **Library sparse direct batching matured.** cuDSS reached v1.0 with uniform and non-uniform batching ([cuDSS docs](https://docs.nvidia.com/cuda/cudss/latest/index.html)); no chemistry integrator benchmark using it was found this run.

## ***Trade-offs & Open Problems***
---
*The choice is between one robust shared control flow that pays for the hardest cell and many private control flows that pay in divergence and memory. Mechanism size, cell heterogeneity and how much CPU code you can afford to rewrite decide it.*

| Situation | Better fit | Why |
|---|---|---|
| Large AMR code, existing CVODE setup, cells similar within a patch | Host-driven lockstep with MAGMA or Ginkgo batched solves | Reuses a tested integrator; scales to whole machines |
| Many cells with very different stiffness (ignition fronts, shocks, astrophysical collapse) | Per-cell BDF in threads | Easy cells stop early; 2.5× over lockstep on differing cells |
| Small mechanism (tens of species), moderate stiffness | Per-thread Rosenbrock, Radau or stabilized explicit | No variable Newton loop; small state |
| Hundreds of species | CPU, or lockstep with sparse or iterative batched solves | Per-thread memory caps the batch below break-even |
| Results must not depend on batch layout | Per-cell control | Each cell's decisions come from its own norm |

**Open problems**

- **Memory for large mechanisms.** Per-thread dense matrices cost megabytes per cell; even sparse ones leave a 655-species network below break-even. Sharing one Jacobian across similar cells (the CPU's 4–10× trick) has no GPU equivalent yet ([KROME-X](https://arxiv.org/pdf/2610.28917), [SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Grouping by stiffness.** Both lockstep batches and warps pay for their hardest member; sorting cells by a stiffness proxy, or compacting unfinished cells as the bulk-sparse scheme does, is not yet standard in BDF codes ([Carreon et al.](https://arxiv.org/html/2510.23993v2), [[Segmented Reductions and Sorts on GPUs]]).
- **Middle-sized cells.** Between "fits in a thread" and "needs a batched library" (roughly 50 to 200 species) a warp- or block-per-cell integrator with the Newton matrix in shared memory is the natural design. Per-block implicit chemistry integrators have been built (Stone and Davis around 2013; Sewerin and Rigopoulos's per-block Radau5, 2015) but lost to per-thread codes and CPUs on that era's GPUs, Ginkgo's one-block-per-system solvers cover the linear solve, and Tines/TChem run a team-level Newton and TrBDF2 per problem; no Hopper-era benchmark of a block-per-cell BDF was found ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884), [CSE25 talk](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf), [[Block-per-Cell Implicit Integrators on GPUs]]).
- **Pivoting vs uniformity.** Static pivots buy branch-free factorization at the risk of tiny pivots; KROME-X handles this by failing the step. How often that costs extra steps on real ignition problems is not reported ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Lower precision.** Everything here runs FP64 with tolerances down to $10^{-20}$; FP32 factorization inside FP64 Newton (as in [[Mixed-Precision Iterative Refinement and HPL-MxP]]) is untested for chemistry in the sources found.
- **Reproducibility.** GPU-CPU differences of $10^{-3}$ are within tolerance but make debugging and regression testing hard; bitwise agreement needs identical step decisions ([[Localizing Nondeterminism in GPU Runs]]).

## ***Resources***
---
*Read the SUNDIALS paper for the production lockstep design and KROME-X for the per-cell alternative; the 2013–2017 Niemeyer, Curtis and Sung papers explain why early GPU chemistry avoided implicit solvers.*

**Production lockstep integration**
- Balos et al., "SUNDIALS Time Integrators for Exascale Applications with Many Independent ODE Systems", 2024 ([arXiv 2405.01713](https://arxiv.org/html/2405.01713v1)).
- Balos, Gardner, Reynolds, Roberts, Woodward, "GPU Accelerated Linear Solvers for Implicit Time Integrators in the SUNDIALS Library", SIAM CSE25, Mar 2025 ([slides](https://computing.llnl.gov/sites/default/files/2025-03/2025-CSE25-LinearSolvers-4-TimeIntegration.pdf)).
- [SUNDIALS v7.5.0 release announcement](https://groups.google.com/g/sundials-users/c/p2GYVlDuOBk) (Ginkgo batched solver) and [CVODE mathematical considerations](https://sundials.readthedocs.io/en/v7.8.0/cvode/Mathematics_link.html).
- [CVODE implementation in PelePhysics](https://pelephysics.readthedocs.io/en/latest/CvodeInPP.html) (older docs page; numeric solver options).

**Per-cell GPU integrators**
- Lupi, Grassi, Bovino, "KROME-X: a GPU-ready library for chemistry and microphysics in astrophysical simulations", Oct 2026 ([arXiv 2610.28917](https://arxiv.org/pdf/2610.28917)).
- Niemeyer, Sung, "Accelerating moderately stiff chemical kinetics in reactive-flow simulations using GPUs", J. Comput. Phys. ([arXiv 1309.2710](https://ar5iv.labs.arxiv.org/html/1309.2710)).
- Curtis, Niemeyer, Sung, "An investigation of GPU-based stiff chemical kinetics integration methods", Combust. Flame ([arXiv 1607.03884](https://ar5iv.labs.arxiv.org/html/1607.03884)).
- Carreon, Singh, Sharma, Zhang, Raman, "A GPU-based Compressible Combustion Solver for Applications Exhibiting Disparate Space and Time Scales", 2025 ([arXiv 2510.23993](https://arxiv.org/html/2510.23993v2)).
- Cai et al., "A GPU-accelerated stiff ODE solver for combustion CFD with fully analytical chemical kinetics and heterogeneous CPU/GPU integration", *Fuel* 408, 2026 ([ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0016236125033538)).

**Kinetics code generation**
- Niemeyer, Curtis, Sung, "pyJac: analytical Jacobian generator for chemical kinetics", Comput. Phys. Commun. ([arXiv 1605.03262](https://ar5iv.arxiv.org/html/1605.03262)).
- Diaz-Ibarra, Kim, Najm, Safta, "TChem: An Open Source Computational Chemistry Software Library for Heterogeneous Computing Platforms" ([OSTI](https://www.osti.gov/servlets/purl/1881665/)).
- Danciu, Frouzakis, "KinetiX: A performance portable code generator for chemical kinetics and transport properties" ([arXiv 2411.02640](https://arxiv.org/html/2411.02640v2)).

**Batched linear solvers**
- Aggarwal, Kashi, Nayak, Balos, Woodward, Anzt, "Batched Sparse Iterative Solvers for Computational Chemistry Simulations on GPUs", ScalA 2021 ([ORNL record](https://impact.ornl.gov/en/publications/batched-sparse-iterative-solvers-for-computational-chemistry-simu/)); not fetched in full this run.
- Kashi, Nayak, Kulkarni, Scheinberg, Lin, Anzt, "Batched sparse iterative solvers on GPU for the collision operator for fusion plasma simulations", IPDPS 2022 ([PDF](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)).
- [NVIDIA cuDSS documentation](https://docs.nvidia.com/cuda/cudss/latest/index.html) and [CUDSS.jl uniform batch guide](https://exanauts.github.io/CUDSS.jl/dev/uniform_batch).

## ***Related Notes***
---
*The general batching models live in the ODE note; the linear algebra, divergence and determinism notes explain the costs each design pays.*

- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — How TChem and Tines map cells to Kokkos teams, and the H100 and MI250X tuning.
- [[Batched Adaptive ODE Solvers on GPUs]] — Joint vs lockstep vs per-thread batching for any ODE, including stiff Rosenbrock kernels.
- [[Batched Small-Matrix Linear Algebra]] — MAGMA and cuBLAS batched LU behind the lockstep design.
- [[Sparse Linear Algebra on GPUs]] — Sparse formats and direct solvers for chemistry Jacobians.
- [[Krylov Solvers on GPUs]] — GMRES and BiCGSTAB inside Newton, batched or matrix-free.
- [[Dense LU and Cholesky Factorization on GPUs]] — Pivoting and blocking for the dense case.
- [[Incomplete Factorization Preconditioners on GPUs]] — Preconditioning the Newton-Krylov path.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Low-precision factorizations with FP64 correction.
- [[Warp Divergence and Warp-Level Primitives]] — Why heterogeneous cells cost more per thread.
- [[Memory Coalescing]] — CY vs YC and interleaved per-thread state.
- [[Register Pressure and Spilling]] — Why per-thread Newton matrices live in memory.
- [[GPU Memory Hierarchy]] — Where per-cell Jacobians actually sit.
- [[Occupancy and Latency Hiding]] — Why time per cell keeps falling with batch size.
- [[Shared Memory and Bank Conflicts]] — The home for a block-per-cell design.
- [[Kernel Fusion]] — Fused vector operations in host-driven integrators.
- [[Kernel Launch Internals and Launch Overhead]] — The per-iteration launch cost of lockstep.
- [[CUDA Graphs]] — Capturing per-step launch sequences.
- [[Parallel Reduction and Scan]] — WRMS norms over a batch.
- [[Warp Specialization]] — Singe, the 2014 warp-specialized chemistry compiler.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — KROME-X's and TChem's device path.
- [[ROCm and HIP]] — AMD builds of Pele and KROME-X.
- [[Recursive and Adaptive Algorithms on GPUs]] — Compacting unfinished work.
- [[Work Stealing and Dynamic Load Balancing]] — Balancing uneven per-cell work.
- [[Segmented Reductions and Sorts on GPUs]] — Sorting cells by a stiffness key.
- [[Rounding-Error Analysis for GPU Kernels]] — FP64 and tight absolute tolerances.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Why accept/reject decisions differ between devices.
- [[Deterministic and Batch-Invariant Kernels]] — Batch-dependent results from shared norms.
- [[Certified Floating-Point Decisions on GPUs]] — Certifying near-threshold accept/reject tests.
- [[Localizing Nondeterminism in GPU Runs]] — Planned: finding the first differing step between runs.
- [[Discrete Adjoints and Gradient Replay for ODE Ensembles]] — Planned: gradients through batched solves.
- [[Block-per-Cell Implicit Integrators on GPUs]] — Warp- and block-per-cell integrators with shared-memory Newton matrices for 50 to 200 species.
- [[Chemical Kinetics Code Generation for GPUs]] — CEPTR, pyJac, KinetiX, ChemGen, Pyrometheus and KROME-X: generated rates and Jacobians, and their register and code-size limits.
- [[Register-Aware Scheduling of Generated Straight-Line Code]] — Keeping generated rate code inside a thread's registers.
- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, cuSolverSp/Rf deprecation and the direct-vs-iterative choice for Newton matrices.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Persistent cell queues, lane refill and bulk-sparse relaunch, with a toy model of what each saves.
- [[Masked and Early-Exit Batched Solvers]] — Masking and compaction for cells that converge at different times.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — When one thread per cell stops paying for the rate function, and what a warp per cell costs.
