---
tags:
  - gpu-programming
  - libraries
  - power-flow
  - power-systems
  - newton
  - batched
  - batched-solvers
  - sparse-lu
  - cudss
  - exapf
  - mixed-precision
  - contingency-analysis
aliases:
  - Batched Power Flow on GPUs
  - GPU Load Flow
  - Batched Newton-Raphson Power Flow
  - gpusim2grid
  - SABLE
status: complete
sources:
  - https://ar5iv.arxiv.org/html/2101.02270
  - https://arxiv.org/pdf/1804.06742
  - https://www.gerad.ca/fr/papers/2836.pdf
  - https://docs.juliahub.com/General/ExaPF/stable/
  - https://exanauts.github.io/ExaPF.jl/dev/tutorials/batch_evaluation
  - https://arxiv.org/html/2606.07099v1
  - https://arxiv.org/pdf/2610.27930
  - https://arxiv.org/html/2605.14103v1
  - https://arxiv.org/pdf/2611.03012
  - https://scholarsmine.mst.edu/ele_comeng_facwork/2662
  - https://scholarsmine.mst.edu/ele_comeng_facwork/2663
  - https://developer.nvidia.com/blog/nvidia-cudss-library-removes-barriers-to-optimizing-the-us-power-grid
  - https://arxiv.org/pdf/2510.12897v2
  - https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Power-Flow Equations|The Power-Flow Equations]]
    - [[#Newton-Raphson and the Jacobian|Newton-Raphson and the Jacobian]]
    - [[#Why Batches and Not One Big Grid|Why Batches and Not One Big Grid]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Batched Newton Loop|The Batched Newton Loop]]
    - [[#Mismatch Kernel - One Thread per Bus and Scenario|Mismatch Kernel - One Thread per Bus and Scenario]]
    - [[#Jacobian Assembly|Jacobian Assembly]]
    - [[#Five Ways to Solve the Linear Systems|Five Ways to Solve the Linear Systems]]
    - [[#FP32 Solves with FP64 Residuals|FP32 Solves with FP64 Residuals]]
    - [[#Stopping - Tolerance or Fixed Iteration Count|Stopping - Tolerance or Fixed Iteration Count]]
    - [[#Worked Example - Why Small Batches and Small Grids Starve the GPU|Worked Example - Why Small Batches and Small Grids Starve the GPU]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A power flow finds the voltages on every bus of an electric grid for one set of loads and generation. Grid operators need thousands to millions of them (load scenarios, outage studies, training data for learned models), all on the same network. GPUs win by solving many power flows at once as a batch of Newton iterations that share one sparsity pattern; they lose on small grids, on changing topologies, and wherever a well-parallelized CPU solver is the real baseline.*

- **The math:** AC power flow is a nonlinear system with one or two equations per bus. Newton-Raphson solves it in about 3 to 6 iterations, each one a sparse Jacobian assembly and a sparse linear solve.
- **The GPU shape:** one grid gives a sparse system of a few hundred to about 140,000 unknowns, too small to fill a GPU alone. Many scenarios on the same grid give a batch of systems with an identical pattern, which is what GPUs and [[Batched Sparse Direct Solvers on GPUs]] are good at.
- **Main designs (2017 to 2026):** batch QR and batch LU (Zhou et al., 2017); one-thread-per-case left-looking LU refactorization (Wang et al., 2021); Krylov with block-Jacobi preconditioning (ExaPF, 2020); block-diagonal stacking into cuDSS (ExaPF's `BlockPolarForm`, SABLE, gpusim2grid, 2024 to 2026); and a shared reference inverse with low-rank outage corrections (Hunkemöller et al., 2026).
- **Mixed precision:** SABLE keeps Jacobian values, mismatches and the convergence test in FP64 and runs the sparse LU solves in FP32, with no change in iteration count beyond one ([SABLE](https://arxiv.org/html/2606.07099v1)).
- **Where it stands (Dec 2026):** the largest open benchmark (14 to 70,000 buses) finds the cuDSS-based gpusim2grid "tracks lightsim2grid", a multi-core CPU solver, matching it on the largest grids and trailing it on the four or five smallest, and finds no evidence that GNN surrogates are yet competitive for power flow ([Donnot et al.](https://arxiv.org/pdf/2610.27930)).

## ***The Problem***
---
*One power flow is cheap and sequential; the work that matters is a very large number of them on one network. That turns a latency problem into a throughput problem, which is the kind GPUs can win, but only if the batch is big enough and every system really does share one structure.*

- **What operators ask for.** Probabilistic power flow over load and renewable scenarios, N-1 and N-2 contingency screening (drop one or two lines, re-solve), quasi-static time series over a year of hours, and, since 2024, data generation and differentiable layers for machine-learned grid models. Wang et al. list these (probabilistic power flow, N-1 analysis, time series) as the cases with no dependencies between power flows ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).
- **Why one grid does not fill a GPU.** The Jacobian of the 9,241-bus PEGASE case has 17,036 rows ([Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf)). Its LU factorization is a chain of small sparse updates with a long dependency path, the same shape that keeps single sparse factorizations underused on GPUs ([[Sparse Linear Algebra on GPUs]], [[Level-Scheduled Sparse LU Inside One Thread Block]]).
- **Why batching works.** All scenarios on one network share the admittance matrix's pattern, so they share the Jacobian's pattern, the fill-reducing ordering, the pivot sequence and the LU pattern. Wang et al. build the whole method on this: "sparse indexing, static lookups, and working memory" are set up once and reused for every case ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).
- **The catch.** The batch only stays uniform while topology stays fixed. Each N-1 outage changes the admittance matrix, and some outages (a generator, an island) change which buses are PV or PQ, which changes the Jacobian's shape.

## ***Foundations***
---
*Three ideas carry the note: the power-flow equations themselves, Newton's method with its block-structured Jacobian, and why the parallelism comes from the batch rather than from one large grid.*

### The Power-Flow Equations

Each bus $i$ has a complex voltage $V_i = |V_i| e^{j\theta_i}$. The network is described by the sparse admittance matrix $Y = G + jB$ (one nonzero per line end plus the diagonal). The power injected at bus $i$ is:

$$
P_i = |V_i| \sum_{k} |V_k| \left(G_{ik}\cos\theta_{ik} + B_{ik}\sin\theta_{ik}\right), \qquad
Q_i = |V_i| \sum_{k} |V_k| \left(G_{ik}\sin\theta_{ik} - B_{ik}\cos\theta_{ik}\right)
$$

where $\theta_{ik} = \theta_i - \theta_k$ and the sum runs over the nonzeros of row $i$ of $Y$ ([Schäfer & Braun](https://arxiv.org/pdf/1804.06742)).

**In plain English:** the power leaving a bus depends on its own voltage, its neighbors' voltages, and the angle differences across the lines that join them. Because each sum touches only a bus's neighbors, the equations are as sparse as the grid.

Buses come in three kinds, which decide what is known and what is solved for:

| Bus type | Known | Unknown | Equations kept |
|---|---|---|---|
| **Slack** (one per island) | $|V|$, $\theta$ | $P$, $Q$ | None |
| **PV** (generator) | $P$, $|V|$ | $\theta$, $Q$ | $\Delta P$ |
| **PQ** (load) | $P$, $Q$ | $|V|$, $\theta$ | $\Delta P$, $\Delta Q$ |

The solver drives the mismatches $\Delta P_i = P_i(V) - P_i^{sched}$ and $\Delta Q_i = Q_i(V) - Q_i^{sched}$ to zero at every non-slack bus ([Schäfer & Braun](https://arxiv.org/pdf/1804.06742)).

### Newton-Raphson and the Jacobian

Each Newton iteration linearizes the mismatches and solves:

$$
\begin{bmatrix} \partial P/\partial\theta & \partial P/\partial |V| \\ \partial Q/\partial\theta & \partial Q/\partial |V| \end{bmatrix}
\begin{bmatrix} \Delta\theta \\ \Delta |V| \end{bmatrix} = -\begin{bmatrix} \Delta P \\ \Delta Q \end{bmatrix}
$$

The angle columns and the $P$ rows cover PV and PQ buses; the magnitude columns and the $Q$ rows cover PQ buses only. So the Jacobian is square of size $n_{pv} + 2n_{pq}$, and every block has the pattern of $Y$ restricted to those buses ([Schäfer & Braun](https://arxiv.org/pdf/1804.06742)).

**Worked size check.** PEGASE 9241 has 9,241 buses, so $n_{pv} + n_{pq} = 9{,}240$ non-slack buses. ExaPF reports a 17,036-row Jacobian ([Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf)), so $n_{pq} = 17{,}036 - 9{,}240 = 7{,}796$ load buses and $n_{pv} = 1{,}444$ generator buses. *(This split is this note's arithmetic from the reported dimension.)*

**Convergence.** From a flat or warm start, Newton converges quadratically on well-conditioned grids. Wang et al. use a mismatch tolerance of $10^{-8}$ p.u. (per unit, the normalized power scale) ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)); ExaPF's PEGASE run took 6 Newton iterations and its GO2 30,000-bus run 4 ([Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf)).

### Why Batches and Not One Big Grid

| Parallelism | Size | GPU fit |
|---|---|---|
| Inside one mismatch or Jacobian evaluation | One thread per bus or nonzero | Good, but a grid's few thousand to 140,000 rows run in microseconds |
| Inside one sparse LU | Levels of independent columns | Poor: long elimination trees, few columns per level |
| Across scenarios | Hundreds to tens of thousands | Good: identical patterns, no communication |

The batch axis is the only one big enough to fill a GPU. This is the same conclusion reached for chemistry Jacobians ([[Batched Stiff Chemistry Integration on GPUs]]) and batched optimization ([[Batched Interior-Point Methods on GPUs]]).

## ***How We Got Here***
---
*GPU power flow went from single-case acceleration that rarely beat CPUs, to batched solvers built on one shared pattern, to general batched sparse libraries (cuDSS) that most 2026 codes now share. The benchmarks became more honest along the way.*

```mermaid
timeline
    title GPU power flow, 2017 to 2026
    2017 : Zhou et al. batch QR for N-1 ACPF on a K20C ; Zhou et al. batch LU, up to 76x vs KLU
    2020 : ExaPF.jl - Newton fully on GPU, AD Jacobian, BiCGSTAB + block-Jacobi
    2021 : Wang et al. one-thread-per-case LU refactorization, over 100x vs pandapower
    2024 : cuDSS factors ACOPF KKT systems (MadNLP), 30x on factorization
    2026 : JAX vmap + GMRES (May) ; SABLE FP32 LU in cuDSS (Jun) ; gpusim2grid benchmark (Oct) ; low-rank N-1 on H100
```

- **2017, batching across contingencies.** Zhou et al. solved N-1 AC power flows as a batch, with GPU Jacobian generation and a batch-QR solver that packs many QR tasks into one larger problem for parallelism and coalesced access. On a K20C and an 8,503-bus system they reported up to 57.6× over single-CPU UMFPACK and about 4× over multi-core KLU ([Zhou et al., IEEE TSG 2017](https://scholarsmine.mst.edu/ele_comeng_facwork/2662)). A companion letter the same year did the same with LU, grouping many factorizations "into one larger problem", up to 76× faster than KLU ([Zhou et al., IEEE TPWRS 2017](https://scholarsmine.mst.edu/ele_comeng_facwork/2663)); [[Level-Scheduled Sparse LU Inside One Thread Block]] places it in the history of fixed-pattern GPU LU.
- **2020, ExaPF.jl.** An Argonne-led team ran Newton fully on the GPU in Julia, with residuals written in KernelAbstractions.jl, the Jacobian from ForwardDiff.jl compressed by graph coloring, and BiCGSTAB from Krylov.jl with a METIS-partitioned block-Jacobi preconditioner (blocks near 64 × 64, inverted with batched cuBLAS). CPU UMFPACK was still fastest on all four test cases; BiCGSTAB took about 80% of the GPU runtime ([Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf)).
- **2021, one pattern, one pivot order.** Wang, Wende-von Berg and Braun (Fraunhofer IEE, pandapower) refactored many Jacobians with a left-looking Gilbert-Peierls LU, using AMD ordering and pivoting chosen once, then reused for every case. They report "a speed-up of over x100" against pandapower, on CPU and GPU ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).
- **2024, cuDSS arrives for grid optimization.** NVIDIA and the ExaModels and MadNLP developers replaced HSL MA27 with cuDSS inside MadNLP for AC optimal power flow on the ~70,000-node Eastern Interconnection: factorization and solve 30× faster, the whole solve "more than a 10x speedup" over an EPYC 7443 implementation ([NVIDIA blog, Nov 2024](https://developer.nvidia.com/blog/nvidia-cudss-library-removes-barriers-to-optimizing-the-us-power-grid)).
- **2026, batched libraries and fair benchmarks.** A JAX letter batched Newton with `vmap` and GMRES (May) ([Zhou, Cope, Foerster & Morstyn](https://arxiv.org/html/2605.14103v1)); SABLE stacked batches into cuDSS with FP32 solves (June) ([SABLE](https://arxiv.org/html/2606.07099v1)); Donnot et al., from the lightsim2grid side, released gpusim2grid with a 15-grid, 12-solver benchmark (October) ([Donnot et al.](https://arxiv.org/pdf/2610.27930)); and Hunkemöller et al. replaced per-outage factorizations with one shared inverse plus low-rank corrections ([Hunkemöller et al.](https://arxiv.org/pdf/2611.03012)).

## ***How It Works***
---
*Every design has the same loop: compute mismatches, assemble Jacobian values, solve, update voltages, test. They differ in how they lay out the batch, how they get Jacobian values, and above all how they solve the linear systems.*

### The Batched Newton Loop

```mermaid
flowchart TD
    A["Setup once per topology:<br/>Ybus pattern, PV/PQ index lists,<br/>Jacobian pattern, ordering, symbolic LU"] --> B["Upload B scenarios<br/>(loads, generation, setpoints)"]
    B --> C["Mismatch kernel<br/>ΔP, ΔQ for every bus × scenario (FP64)"]
    C --> D{"Converged?<br/>(per scenario or fixed count)"}
    D -- no --> E["Jacobian values kernel<br/>same pattern, new values"]
    E --> F["Batched numeric refactorization<br/>+ triangular solves"]
    F --> G["Voltage update<br/>θ += Δθ, |V| += Δ|V|"]
    G --> C
    D -- yes --> H["Copy results back<br/>(or keep on GPU for learning)"]
```

The expensive part, everything inside the box labeled "setup", runs once. Wang et al. keep it in pandapower ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)); SABLE runs it "only once per topology and batch size" ([SABLE](https://arxiv.org/html/2606.07099v1)); gpusim2grid uploads a converged grid once and stacks exactly $B$ copies of $Y$, $J$ and $v$, with "no CPU-GPU transfer during computation" ([Donnot et al.](https://arxiv.org/pdf/2610.27930)).

### Mismatch Kernel - One Thread per Bus and Scenario

Wang et al.'s mismatch kernel uses the block's y index for the matrix row and the x index for the batch, and stores scenario data "contiguously, aligned by element within the batch", which gives coalesced loads when the batch is a multiple of 32 ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270), [[Memory Coalescing]]). A minimal version of that layout:

```cuda
// Layout: value for bus i, scenario b lives at [i * B + b] (scenario index fastest).
__global__ void mismatch(int B, const int* rowptr, const int* col,
                         const double* G, const double* Bm,       // Ybus values, shared by all scenarios
                         const double* Vm, const double* Va,      // [nbus][B]
                         const double* Psch, const double* Qsch,  // [nbus][B]
                         double* dP, double* dQ) {
  int b = blockIdx.x * blockDim.x + threadIdx.x;  // which scenario
  int i = blockIdx.y;                             // which bus (row of Ybus)
  if (b >= B) return;
  double vi = Vm[i * B + b], ai = Va[i * B + b];
  double p = 0.0, q = 0.0;
  for (int k = rowptr[i]; k < rowptr[i + 1]; ++k) {
    int j = col[k];
    double vj = Vm[j * B + b];
    double s, c;
    sincos(ai - Va[j * B + b], &s, &c);
    p += vj * (G[k] * c + Bm[k] * s);
    q += vj * (G[k] * s - Bm[k] * c);
  }
  dP[i * B + b] = vi * p - Psch[i * B + b];
  dQ[i * B + b] = vi * q - Qsch[i * B + b];
}
```

Line by line:

- **Signature.** The admittance values `G` and `Bm` and the CSR arrays `rowptr`, `col` are stored once, because every scenario shares the network. Only voltages and schedules have a batch dimension.
- **`b` and `i`.** Each thread owns one bus of one scenario. Neighboring threads in a warp are neighboring scenarios of the same bus.
- **`vi`, `ai`.** Loads of `Vm[i*B + b]` by 32 consecutive `b` hit 32 consecutive doubles, one coalesced 256-byte access.
- **The loop.** Every thread in the warp walks the same row of $Y$, so `rowptr`, `col`, `G`, `Bm` are the same address for all lanes (a broadcast) and there is no divergence: the trip count depends on the bus, not the scenario.
- **`Vm[j*B + b]`.** The neighbor's voltage, again coalesced across the warp.
- **`sincos`.** One call for both terms of the angle difference; in FP64 this is a software sequence, which matters on consumer GPUs (see below).
- **Last two lines.** Mismatch = computed injection minus scheduled injection, written back coalesced.

**Launch note.** A grid of `(ceil(B/256), nbus)` blocks breaks on grids above 65,535 buses, because CUDA caps `gridDim.y` at 65,535; for ACTIVSg70k the bus index has to move to `gridDim.x` or be looped. The kernel is also short (a few microseconds), so on small grids its launch cost matters as much as its runtime ([[Kernel Launch Internals and Launch Overhead]], [[CUDA Graphs]]).

### Jacobian Assembly

The Jacobian's pattern is fixed by $Y$, so assembly only rewrites a value array. There are three ways to get the values:

| Method | How | Used by |
|---|---|---|
| **Closed-form per nonzero** | $\partial S/\partial|V| = \mathrm{diag}(V)\,(Y\,\mathrm{diag}(V/|V|))^* + \mathrm{diag}(I)^*\,\mathrm{diag}(V/|V|)$ and $\partial S/\partial\theta = j\,\mathrm{diag}(V)\,(\mathrm{diag}(I) - Y\mathrm{diag}(V))^*$ with $I = YV$, evaluated per nonzero of $Y$; the four blocks are real and imaginary parts restricted to PV/PQ rows and columns | pandapower ([Schäfer & Braun](https://arxiv.org/pdf/1804.06742)), Wang et al., gpusim2grid ("computed in closed form from Y, s, and the voltage vector") |
| **Forward-mode AD with coloring** | Seed dual numbers along groups of columns that share no row; one residual evaluation per color gives all columns in that group | ExaPF: 8 colors for IEEE 300, 28 for PEGASE 9241, AD under 10% of runtime ([Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf)), [[Parallel Graph Coloring, MIS and Matching on GPUs]], [[Automatic Differentiation in GPU Scientific Kernels]] |
| **In-place value kernel with cached metadata** | One thread per (batch, entry) pair; each entry carries its value position, block label, bus pair and $G/B$ coefficients; writes ordered for coalescing; transposed blocks read through position maps | SABLE: 8.47× to 33.19× faster Jacobian construction than ExaPF at $N = 64$, e.g. 67.7 ms to 2.04 ms on PEGASE 9241 ([SABLE](https://arxiv.org/html/2606.07099v1)) |

SABLE's breakdown is a useful warning: most of its gain over ExaPF comes from assembly, and its linear solves are only 1.58× to 3.60× faster ([SABLE](https://arxiv.org/html/2606.07099v1)). Generic AD carries the cost of dual numbers in registers and memory ([[Register Pressure and Spilling]]); a hand-written value kernel that knows the pattern does not.

### Five Ways to Solve the Linear Systems

| Approach | Batch layout | Precision | Strength | Weakness | Example |
|---|---|---|---|---|---|
| **Batch QR or batch LU** | Many factorization tasks packed into one problem | Not stated on the abstract pages | Higher parallelism and coalesced access | QR costs more flops than LU | Zhou et al. 2017 (TSG, TPWRS) |
| **One thread per case, G-P LU refactorization** | Values interleaved across the batch; pivot order fixed by a first KLU factorization | FP64 ("numerical stability needed in LU refactorization") | No divergence; fully static index tables | Needs large batches to fill the GPU; topology change means new setup; KLU fallback for failures | Wang et al. 2021 |
| **Krylov + preconditioner** | One big or many small systems; SpMV and dot products | FP64 | No factorization, low memory, portable (the JAX authors chose GMRES because "JAX's sparse support is less mature") | Iteration counts depend on conditioning; the PEGASE cases were "artificially created" and hard | ExaPF 2020 (BiCGSTAB + block-Jacobi), JAX 2026 (GMRES + fast-decoupled preconditioner) |
| **Block-diagonal stack into cuDSS** | $B$ Jacobians on the diagonal of one $BN \times BN$ matrix; symbolic analysis once | FP64, or FP32 factor + FP64 residual | Reuses a production supernodal solver; zero-copy with PyTorch/CuPy | CUDA only; batch-size cliffs and silent failures reported in 2026 | ExaPF `BlockPolarForm`, SABLE, gpusim2grid |
| **Shared reference inverse + low-rank outages** | Dense $J_0^{-1}$ once; each line outage is a rank-4 Woodbury update; inner Neumann or BiCGSTAB | FP32 inverse with TF32 Tensor Core GEMMs; FP64 Newton and correction | No per-outage factorization; dense GEMMs instead of sparse triangular solves | $O(N^2)$ memory (about 1 GB in FP32 for PEGASE 9241); Neumann diverges on about 10% of outages | Hunkemöller et al. 2026 |

Sources: [Zhou et al.](https://scholarsmine.mst.edu/ele_comeng_facwork/2662), [Zhou et al. LU](https://scholarsmine.mst.edu/ele_comeng_facwork/2663), [Wang et al.](https://ar5iv.arxiv.org/html/2101.02270), [Schanen et al.](https://www.gerad.ca/fr/papers/2836.pdf), [Zhou, Cope, Foerster & Morstyn](https://arxiv.org/html/2605.14103v1), [ExaPF batch tutorial](https://exanauts.github.io/ExaPF.jl/dev/tutorials/batch_evaluation), [SABLE](https://arxiv.org/html/2606.07099v1), [Donnot et al.](https://arxiv.org/pdf/2610.27930), [Hunkemöller et al.](https://arxiv.org/pdf/2611.03012).

Notes on each:

- **G-P refactorization.** Wang et al. schedule columns by a dependency graph in levels, then finish leftover columns with element-wise and "N-element-wise" vector multiply-adds, which helps when the batch is too small to fill the GPU; at batch 2048 on PEGASE 9241 they report 0.138 ms per refactorization with the multi-stage method against 0.238 ms for the plain batched version ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)). This is the same idea as [[Level-Scheduled Sparse LU Inside One Thread Block]], with the batch in the thread index instead of the block. Ordering choice controls both fill and tree depth ([[Fill-Reducing Orderings and Elimination Tree Height]]).
- **Krylov.** Block-Jacobi preconditioning maps well to batched dense inversion ([[Batched Small-Matrix Linear Algebra]], [[Incomplete Factorization Preconditioners on GPUs]], [[Krylov Solvers on GPUs]]). ExaPF's current documentation describes an overlapping Schwarz preconditioner for its Krylov path ([ExaPF docs](https://docs.juliahub.com/General/ExaPF/stable/)).
- **Block-diagonal stacking.** The elimination tree of a block-diagonal matrix is $B$ disjoint subtrees, which a supernodal solver already runs in parallel; [[Batched Sparse Direct Solvers on GPUs]] covers stacking against cuDSS's native uniform-batch mode. ExaPF's batch tutorial shows the resulting "block diagonal matrix" (140 × 140 for 10 scenarios of a 14-equation case) and solves it with cuDSS ([ExaPF batch tutorial](https://exanauts.github.io/ExaPF.jl/dev/tutorials/batch_evaluation)).
- **Low-rank outages.** Hunkemöller et al. argue that "dense products outperform sparse triangular solves on GPUs" for this problem; their Woodbury correction is 1 to 2% of runtime, and Jacobian assembly 4 to 9% ([Hunkemöller et al.](https://arxiv.org/pdf/2611.03012), [[Sparse Triangular Solve Kernels]], [[Tensor Cores]]).

### FP32 Solves with FP64 Residuals

Newton tolerates an inexact linear solve: the step only has to point downhill enough to keep convergence fast, while the residual decides when the answer is right. SABLE uses this split ([SABLE](https://arxiv.org/html/2606.07099v1)):

| Stage | Precision |
|---|---|
| Jacobian value update, state and mismatch updates | FP64 |
| Sparse LU forward and backward solves (cuDSS) | FP32 |
| Convergence test (tolerance $10^{-8}$) | FP64 |

Iteration counts stayed equal to FP64 or within one iteration, and the maximum absolute Jacobian error was $5.60 \times 10^{-9}$ on the 25k-bus case ([SABLE](https://arxiv.org/html/2606.07099v1)). This is inexact Newton, the nonlinear cousin of [[Mixed-Precision Iterative Refinement and HPL-MxP]]: the low-precision solve only has to be accurate enough to contract the error, because the FP64 residual is recomputed every step. Wang et al. made the opposite choice in 2021 and stayed in FP64 because their refactorization reuses pivots without checking them ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).

**Worked example (this note's estimate) - why FP32 matters on a GeForce card.** The RTX 4090 that SABLE used peaks at 82.6 TFLOPS FP32, its "FP64 TFLOP rate is 1/64th the TFLOP rate of FP32", about 1.3 TFLOPS, and it has 1,008 GB/s of memory bandwidth ([NVIDIA Ada whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf)). The ridge points of the [[Roofline Model and Arithmetic Intensity]] are:

$$
I^*_{FP32} = \frac{82.6 \times 10^{12}}{1.008 \times 10^{12}} \approx 82 \ \text{flop/byte}, \qquad
I^*_{FP64} = \frac{1.3 \times 10^{12}}{1.008 \times 10^{12}} \approx 1.3 \ \text{flop/byte}
$$

A scattered sparse update does one multiply-add (2 flops) per value read; with an 8-byte FP64 value and a 4-byte index that is $2 / 12 \approx 0.17$ flop/byte, under both ridges. So for the sparse parts, FP32 saves at most the bytes, roughly 1.5× to 2×. But supernodal solvers like cuDSS turn fill into small dense blocks, whose intensity is well above 1.3 flop/byte; there FP64 on a GeForce card hits the compute ceiling, and FP32 can be many times faster. On data-center GPUs with full-rate FP64 the gap shrinks to the memory ratio. *(Ridge arithmetic from the whitepaper figures; the split between sparse and dense work inside cuDSS is not published.)* [[Floating-Point Emulation on Tensor Cores]] is the other way out on low-FP64 parts.

### Stopping - Tolerance or Fixed Iteration Count

Batched Newton has the usual problem of scenarios converging at different iterations ([[Masked and Early-Exit Batched Solvers]]). Two published answers:

- **Per-scenario tolerance with a fallback.** Wang et al. test the mismatch against $10^{-8}$ p.u. per case and retry a case that fails in refactorization with a full KLU factorization ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).
- **Fixed iteration count.** gpusim2grid runs a fixed number of iterations (0 to 7 tested) with no convergence test. Over 9,000 scenarios per grid, 5 iterations gave a mean mismatch of $8.91 \times 10^{-14}$ and a worst case of $2.31 \times 10^{-10}$, while 4 iterations left a worst case of $1.16 \times 10^{-4}$, so 5 is the smallest budget that meets $10^{-8}$ ([Donnot et al.](https://arxiv.org/pdf/2610.27930)).

The fixed count makes the GPU loop branch-free and keeps it on the device ([[GPU-Resident Control Loops]]), at the price of extra iterations for easy scenarios and no warning for a scenario that is not converging. That second cost is real: gpusim2grid's cuDSS solves sometimes return a wrong step while reporting success, and later iterations overflow to NaN ([Donnot et al.](https://arxiv.org/pdf/2610.27930)). A cheap FP64 mismatch check after the last iteration catches both.

### Worked Example - Why Small Batches and Small Grids Starve the GPU

**One thread per case (Wang et al.'s own example).** A GTX 1080 has 20 SMs with 128 FP32 cores each. A batch of 512 cases with one thread per case is $512 / 32 = 16$ warps, fewer than one warp per SM. A Pascal SM has four warp schedulers, so one resident warp can use at most a quarter of it, and the paper estimates "about 75%" of the cores idle without extra parallelism ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270), [[Occupancy and Latency Hiding]]). On a 2026 GPU with 132 to 148 SMs, the same scheme needs batches of tens of thousands before every scheduler has several warps to hide memory latency.

**Throughput per scenario (SABLE's numbers).** On PEGASE 1354 with $N = 256$, SABLE took 22.3 ms and pandapower 5,650.5 ms ([SABLE](https://arxiv.org/html/2606.07099v1)):

$$
\frac{256}{22.3\ \text{ms}} \approx 11{,}500\ \text{power flows/s}, \qquad \frac{256}{5{,}650.5\ \text{ms}} \approx 45\ \text{power flows/s}
$$

That is the paper's 253.4×. But the baseline matters. In Donnot et al.'s benchmark, pandapower on a 32-core machine reaches 4,700 power flows per second on the much smaller IEEE 118 case, lightsim2grid on all cores is on average 16× faster than on one core, and CPU solver throughput varies by "roughly 2.5-3 orders of magnitude" across seven open-source tools ([Donnot et al.](https://arxiv.org/pdf/2610.27930)). A speedup against a slow or single-threaded baseline says little about whether the GPU beats the best CPU code.

**Small grids.** ExaPF's batch tutorial solves 10 scenarios of a 14-equation case in 0.0350 s on CPU and 0.6550 s on GPU, both in 4 iterations, with only 0.0353 s of the GPU time in the linear solver ([ExaPF batch tutorial](https://exanauts.github.io/ExaPF.jl/dev/tutorials/batch_evaluation)). For tiny problems the fixed costs (launches, library calls, first-use compilation) are the whole runtime.

## ***Where It Is Now***
---
*As of December 2026, cuDSS-based batched Newton is the common GPU design, a GPU roughly matches a well-parallelized CPU solver on large grids rather than beating it by orders of magnitude, and learned surrogates have not yet displaced Newton for power flow itself.*

| Area | State (Dec 2026) | Source |
|---|---|---|
| **Benchmarks** | 15 grids from 14 to 70,000 buses, 12 solvers, about 630 million power flows and 4,700 CPU-hours; gpusim2grid "tracks lightsim2grid", matches it on the largest grids, trails CPU baselines on the 4 or 5 smallest | [Donnot et al.](https://arxiv.org/pdf/2610.27930) (NeurIPS 2026) |
| **ML surrogates** | Newton solvers are "over 1000×" more accurate than the best GNN surrogate on IEEE 118; "we find no evidence that these GNN-style surrogates are yet competitive for PF specifically" (surrogates not retrained; OPF and state estimation gains reported elsewhere) | [Donnot et al.](https://arxiv.org/pdf/2610.27930) |
| **Differentiable power flow for learning** | SABLE as an implicit layer in DC3 and DeepLDE training: training throughput up to 206.7× and trainable batch up to 64× larger, by reusing transposed Newton Jacobians for the backward pass | [SABLE](https://arxiv.org/html/2606.07099v1) |
| **Contingency analysis** | Shared FP32 inverse with low-rank corrections on one H100: 0.092 to 0.155 ms per N-1 case; about 2.2× faster than 80-core lightsim2grid on PEGASE 1354 but slower on PEGASE 2869; authors call the GPU "comparable" to 80 cores | [Hunkemöller et al.](https://arxiv.org/pdf/2611.03012) |
| **Python and JAX** | `vmap` + GMRES in double precision: 14.3× on a 2,224-node GB network at batch 1,000 on an H200 vs the fastest CPU run; slower than CPU on a consumer RTX PRO 5000 for the largest distribution case because of FP64 throughput | [Zhou, Cope, Foerster & Morstyn](https://arxiv.org/html/2605.14103v1) |
| **Library state** | ExaPF supports CUDA and ROCm through KernelAbstractions and batches through `BlockPolarForm` with cuDSS; cuDSS itself is CUDA-only, so gpusim2grid does not run on AMD | [ExaPF docs](https://docs.juliahub.com/General/ExaPF/stable/), [Donnot et al.](https://arxiv.org/pdf/2610.27930) |
| **Neighbor: optimal power flow** | ExaModelsPower with MadNLP and cuDSS: up to two orders of magnitude on OPF problems above 20,000 variables; batched OPF listed as future work | [Johnson, Lauinger, Shin & Pacaud](https://arxiv.org/pdf/2510.12897v2), [[Batched Interior-Point Methods on GPUs]] |

**Reliability reports.** exapf-GPU failed at batch sizes of 512 and above on IEEE 30 on every test machine, and at 256 on one of them, though not from memory (it handled 16,384 scenarios on case500); the authors suspect cuDSS ([Donnot et al.](https://arxiv.org/pdf/2610.27930)). Together with the cuDSS uniform-batch issues listed in [[Batched Sparse Direct Solvers on GPUs]], the practical advice in late 2026 is to validate every batch with an independent FP64 mismatch check.

## ***Trade-offs & Open Problems***
---
*The GPU's advantage depends on batch size, grid size, topology variety and the quality of the CPU baseline. Most open problems are about keeping the batch uniform when the grid changes, and about trusting the answers.*

| Choice | Gains | Costs |
|---|---|---|
| Batched GPU Newton vs multi-core CPU | Higher throughput on large grids and large batches; results can stay on the GPU for training | Loses on small grids; needs a shared pattern; transfers count if data starts on the host |
| Fixed iteration count | Branch-free, graph-capturable loop | Wasted iterations; silent non-convergence unless checked |
| FP32 linear solves | Large win on low-FP64 GPUs; half the memory | Ill-conditioned grids may need more iterations or fail |
| Block-diagonal stacking | Reuses a production solver | Memory grows with $B$; ExaPF ran out of memory at PEGASE 9241 with $N = 256$ where SABLE did not |
| Low-rank outage updates | No refactorization per contingency | Dense $O(N^2)$ inverse; convergence not guaranteed; only branch outages so far |

- **Topology changes break the batch.** Wang et al. need "a new, costly initialization for each topology" and external logic for tap changers and shunts ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)). gpusim2grid batches line outages but not generator outages or islands, so generator contingencies run one pattern at a time and are much slower on small grids ([Donnot et al.](https://arxiv.org/pdf/2610.27930)). Sorting scenarios by pattern and running one uniform batch per pattern is the obvious fix and is not yet standard.
- **Discrete controls.** Reactive-power limits that switch PV buses to PQ change the Jacobian's shape mid-solve. None of the GPU papers read here batches that switching inside the loop.
- **Trust.** Silent wrong steps (gpusim2grid), batch-size cliffs (exapf-GPU) and NaN in some batches all appeared in 2026 reports. An independent Kirchhoff's-current-law evaluator caught configuration errors across seven CPU solvers in the same benchmark ([Donnot et al.](https://arxiv.org/pdf/2610.27930)), see also [[Certified Floating-Point Decisions on GPUs]].
- **Portability.** The batched direct path depends on cuDSS, and rocSOLVER had no batched sparse direct solver as of this vault's last check ([[ROCm and HIP]], [[Batched Sparse Direct Solvers on GPUs]]).
- **Fair comparisons.** Single-core or Python-loop baselines can inflate speedups by an order of magnitude or more; the 2026 benchmarks compare against multi-core C++ solvers and find the GPU at parity or a few times faster.
- **Learning in the loop.** Differentiable power flow (SABLE, JAX) moves the question from "how fast is one power flow" to "how fast is forward plus backward through thousands"; implicit differentiation reuses the factorized Jacobian's transpose, so solver choice and precision now also affect training ([[Automatic Differentiation in GPU Scientific Kernels]]).

## ***Resources***
---
*Primary papers for each design, the 2026 benchmark, and the formulation references.*

- Wang, Wende-von Berg, Braun, [Fast Parallel Newton-Raphson Power Flow Solver for Large Number of System Calculations with CPU and GPU](https://ar5iv.arxiv.org/html/2101.02270), 2021: one thread per case, G-P refactorization, interleaved layout.
- Schäfer, Braun, [An efficient open-source implementation to compute the Jacobian matrix for the Newton-Raphson power flow algorithm](https://arxiv.org/pdf/1804.06742), 2018: the formulation and vectorized $\partial S/\partial V$.
- Schanen et al., [Julia as a portable high-level language for numerical solvers of power flow equations on GPU architectures](https://www.gerad.ca/fr/papers/2836.pdf), GERAD G-2020-74: ExaPF.jl.
- [ExaPF.jl documentation](https://docs.juliahub.com/General/ExaPF/stable/) and [batch power flow tutorial](https://exanauts.github.io/ExaPF.jl/dev/tutorials/batch_evaluation).
- Park, Song, Kim, [SABLE: GPU-Based Power Flow Accelerator for Sparsity-Aware Batched Learning](https://arxiv.org/html/2606.07099v1), Jun 2026.
- Donnot et al., [Benchmarking CPU, GPU, and ML Power-Flow Solvers from 14 to 70,000 Buses](https://arxiv.org/pdf/2610.27930), Oct 2026: gpusim2grid and the benchmark suite.
- Zhou, Cope, Foerster, Morstyn, [JAX-Based Batched AC Power Flow for GPU Acceleration and AI Ecosystem Integration](https://arxiv.org/html/2605.14103v1), May 2026.
- Hunkemöller, Westerbeck, van Dijk, Schewe, Witthaut, [Low-rank corrections to a shared reference Jacobian for GPU-parallel AC N-1 contingency analysis](https://arxiv.org/pdf/2611.03012), 2026.
- Zhou et al., [GPU-Accelerated Batch-ACPF Solution for N-1 Static Security Analysis](https://scholarsmine.mst.edu/ele_comeng_facwork/2662), IEEE Trans. Smart Grid, 2017.
- Zhou et al., [GPU-based Batch LU-Factorization Solver for Concurrent Analysis of Massive Power Flows](https://scholarsmine.mst.edu/ele_comeng_facwork/2663), IEEE Trans. Power Systems, 2017.
- NVIDIA, [NVIDIA cuDSS Library Removes Barriers to Optimizing the US Power Grid](https://developer.nvidia.com/blog/nvidia-cudss-library-removes-barriers-to-optimizing-the-us-power-grid), Nov 2024.
- Johnson, Lauinger, Shin, Pacaud, [ExaModelsPower.jl](https://arxiv.org/pdf/2510.12897v2): GPU OPF modeling on MadNLP and cuDSS.
- NVIDIA, [Ada GPU Architecture whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf): RTX 4090 FP32 and FP64 rates.

## ***Related Notes***
---
*The solvers power flow is built from, the batching patterns it shares with chemistry and optimization, and the planned notes that extend it.*

- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, stacking, refactorization; the solver under most 2026 power-flow codes.
- [[Masked and Early-Exit Batched Solvers]] — Scenarios that converge at different iterations.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — Level scheduling of a fixed-pattern LU.
- [[Sparse Linear Algebra on GPUs]] — Sparse formats, SpMV and cuSPARSE.
- [[Sparse Triangular Solve Kernels]] — Why triangular solves are hard to parallelize.
- [[Krylov Solvers on GPUs]] — BiCGSTAB and GMRES, used by ExaPF and the JAX solver.
- [[Incomplete Factorization Preconditioners on GPUs]] — Preconditioners for the Krylov path.
- [[Batched Small-Matrix Linear Algebra]] — Batched dense inversion for block-Jacobi blocks.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — The linear-system version of FP32 solves with FP64 residuals.
- [[Floating-Point Emulation on Tensor Cores]] — FP64 on GPUs with weak FP64 units.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Coloring that compresses AD Jacobians.
- [[Batched Stiff Chemistry Integration on GPUs]] — The same batched Newton shape in chemistry.
- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — Portable batched solver kernels.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Refilling the batch as scenarios finish.
- [[GPU-Resident Control Loops]] — Keeping the Newton loop on the GPU.
- [[CUDA Graphs]] — Capturing a fixed-count Newton loop.
- [[Kernel Launch Internals and Launch Overhead]] — Why small grids lose.
- [[Memory Coalescing]] — The interleaved batch layout.
- [[Occupancy and Latency Hiding]] — Why small batches starve SMs.
- [[Roofline Model and Arithmetic Intensity]] — The FP32 vs FP64 worked example.
- [[Certified Floating-Point Decisions on GPUs]] — Trusting convergence decisions.
- [[ROCm and HIP]] — The AMD side, where batched sparse direct solvers are missing.
- [[Batched Interior-Point Methods on GPUs]] — Optimal power flow and batched KKT solves (planned).
- [[Fill-Reducing Orderings and Elimination Tree Height]] — AMD ordering and tree depth (planned).
- [[Sync-Free Sparse LU Factorization on GPUs]] — Dependency counters instead of levels (planned).
- [[Automatic Differentiation in GPU Scientific Kernels]] — ForwardDiff and implicit layers (planned).
