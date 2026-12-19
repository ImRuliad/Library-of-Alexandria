---
tags:
  - gpu-programming
  - libraries
  - optimization
  - interior-point
  - batched
  - batched-solvers
  - kkt
  - cudss
  - madnlp
  - madipm
  - linear-programming
  - quadratic-programming
  - nonlinear-programming
aliases:
  - Batched IPMs on GPUs
  - Batched KKT Solves
  - MadIPM Batch
  - Batched Optimization Solvers on GPUs
  - Condensed and Lifted KKT Systems
status: complete
sources:
  - https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf
  - https://frapac.github.io/pdf/PGMO2025.pdf
  - https://arxiv.org/html/2508.16094v2
  - https://arxiv.org/html/2405.14236v3
  - https://arxiv.org/html/2307.16830v2
  - https://arxiv.org/pdf/2608.16265
  - https://github.com/klamike/BatchQuadraticModels.jl
  - https://zenodo.org/records/20312832
  - https://arxiv.org/html/2606.26341
  - https://arxiv.org/pdf/2608.00959
  - https://arxiv.org/pdf/2610.41021
  - https://arxiv.org/html/2607.00095
  - https://ar5iv.labs.arxiv.org/html/1703.00443
  - https://docs.nvidia.com/cuopt/user-guide/latest/release-notes.html
  - https://arxiv.org/pdf/2611.41845
  - https://github.com/LearningToOptimize/BatchNLPBenchmark.jl
  - https://docs.nvidia.com/cuda/cudss/latest/release_notes.html
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Primal-Dual Interior-Point Iteration|The Primal-Dual Interior-Point Iteration]]
    - [[#The KKT System and Why Pivoting Hurts on GPUs|The KKT System and Why Pivoting Hurts on GPUs]]
    - [[#Condensed and Lifted KKT Systems|Condensed and Lifted KKT Systems]]
    - [[#Three Meanings of Batched|Three Meanings of Batched]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Batched IPM Loop|The Batched IPM Loop]]
    - [[#Data Layout and Uniform Sparsity|Data Layout and Uniform Sparsity]]
    - [[#Batched KKT Factorization|Batched KKT Factorization]]
    - [[#Per-Instance Step Length - A Kernel|Per-Instance Step Length - A Kernel]]
    - [[#Per-Instance Convergence and the Lockstep Cost|Per-Instance Convergence and the Lockstep Cost]]
    - [[#Branches Inside IPOPT - Fusing the Fallbacks|Branches Inside IPOPT - Fusing the Fallbacks]]
    - [[#Worked Example - Memory per Instance|Worked Example - Memory per Instance]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An interior-point method (IPM) solves a constrained optimization problem by taking a few dozen Newton steps, each of which needs one sparse, symmetric, indefinite linear solve. One mid-sized problem does not fill a GPU, but hundreds or thousands of problems with the same structure do. Batched IPMs run those Newton steps side by side, share one sparsity analysis, and track convergence per problem.*

- **The work per iteration:** assemble a KKT matrix, factor it, solve for the step, pick a step length that keeps variables positive, test convergence. In a batch, all five happen for every instance in one set of kernels.
- **The hard part:** KKT matrices are indefinite. CPU solvers (HSL MA27/MA57) use pivoting, which is sequential. GPU solvers either regularize so a pivot-free $LDL^\top$ works (MadIPM, CuPIQP's sparse backend) or reformulate into a positive-definite *condensed* system that Cholesky can factor (HyKKT, LiftedKKT) ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)).
- **The batch:** instances must share one KKT sparsity pattern so [[Batched Sparse Direct Solvers on GPUs|cuDSS uniform batches]] can reuse one ordering and symbolic factorization. MadIPM's batch mode, MCP.jl and jaxipm all use cuDSS batches; CuPIQP uses cuDSS for sparse QPs and batched dense Cholesky for small ones.
- **The catch:** instances finish at different iterations. A lockstep batch keeps paying for solved instances unless it masks, freezes or refills them ([[Masked and Early-Exit Batched Solvers]]).
- **Where it stands (Dec 2026):** batched IPMs win on throughput for many small, structured problems (robot QPs, NMPC, random QPs at large batch), lose to well-parallelized CPU solvers when the batch is small or instances finish unevenly, and none yet publishes a large LP benchmark with numbers rather than profile curves.

## ***The Problem***
---
*Many optimization workloads are not one big problem but the same problem solved over and over with different data. Each solve is latency-bound on a GPU; the batch is what makes it throughput-bound.*

- **Who solves many similar problems.** The 2026 JuMP-dev talk on batched solvers lists parametric programming, stochastic optimization, energy studies and neural optimization layers ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)). Robotics adds model predictive control over many sampled states and learning loops that call a QP layer per sample ([CuPIQP](https://arxiv.org/pdf/2610.41021), [jaxipm](https://arxiv.org/html/2606.26341)). Power systems add optimal power flow over load scenarios ([[GPU Power-Flow Solvers]]).
- **Why the old pattern is slow.** The usual workaround calls a CPU solver once per sample. jaxipm's authors describe the cost: the CPU becomes the bottleneck, data goes GPU to CPU to GPU, and the GPU sits idle ([jaxipm](https://arxiv.org/html/2606.26341)).
- **Why one IPM does not fill a GPU.** An IPM is sequential across iterations, and each iteration is dominated by one sparse factorization with a long dependency chain ([[Sparse Linear Algebra on GPUs]], [[Level-Scheduled Sparse LU Inside One Thread Block]]). A KKT system with a few hundred or a few thousand rows leaves most SMs idle.
- **Why batching works.** If every instance has the same constraint structure, every KKT matrix has the same pattern. The fill-reducing ordering and symbolic factorization run once; only numeric values change. The PGMO 2025 MadIPM slides list exactly this plan: same KKT sparsity across LPs, shared symbolic analysis, and rebalancing "when some systems converge earlier" because different LPs follow different central paths ([Pacaud, PGMO 2025](https://frapac.github.io/pdf/PGMO2025.pdf)).

## ***Foundations***
---
*Four ideas carry the note: what one IPM iteration does, why its linear system is hard to factor on a GPU, the condensed forms that make it easier, and the three different things people mean by a batched IPM.*

### The Primal-Dual Interior-Point Iteration

Take a linear program in standard form, the case MadIPM's batch mode handles ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)):

$$
\min_x \; c^\top x \quad \text{s.t.} \quad Ax = b,\; x \ge 0
$$

with dual variables $y$ and dual slacks $s \ge 0$. A primal-dual IPM keeps $x$ and $s$ strictly positive and drives them toward the optimal point along the *central path*, where $x_i s_i = \mu$ for every $i$. The *duality measure* is

$$
\mu = \frac{x^\top s}{n}
$$

**In plain English:** $\mu$ is the average amount by which the complementarity conditions ($x_i s_i = 0$ at the optimum) are still violated. Each iteration cuts it, typically by a large factor. Convergence is declared when $\mu$ and the primal and dual residuals fall below a tolerance. In the batch slides, each LP has its own $\mu_k$ and its own test $\mu_k < \varepsilon$ ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)).

Each iteration takes a Newton step on the perturbed optimality conditions:

$$
\begin{aligned}
A\,\Delta x &= b - Ax \\
A^\top \Delta y + \Delta s &= c - A^\top y - s \\
S\,\Delta x + X\,\Delta s &= \sigma\mu e - XSe
\end{aligned}
$$

where $X = \mathrm{diag}(x)$, $S = \mathrm{diag}(s)$, $e$ is a vector of ones and $\sigma \in (0,1)$ sets how hard to push toward smaller $\mu$. Predictor-corrector methods solve this twice per iteration with the same matrix and two right-hand sides; the batch slides list "predictor-corrector directions" in MadIPM's loop ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)).

Then a *fraction-to-boundary* rule picks the largest step that keeps everything positive, scaled back by a factor $\tau$ just below 1:

$$
\alpha = \max\{\alpha \in (0,1] : x + \alpha\Delta x \ge (1-\tau)\,x\}
$$

**In plain English:** walk along the Newton direction, but stop just short of the first variable that would hit zero. This is a minimum over all variables of one instance, which on a GPU is a reduction per instance (see [[#Per-Instance Step Length - A Kernel|the kernel below]]).

Nonlinear IPMs (IPOPT, MadNLP) follow the same pattern with a barrier parameter, a Hessian in the KKT matrix, and extra machinery: a line search with a filter, second-order corrections, inertia correction, and a feasibility-restoration phase ([jaxipm](https://arxiv.org/html/2606.26341)).

### The KKT System and Why Pivoting Hurts on GPUs

Eliminating $\Delta s$ gives the *augmented* system, symmetric and indefinite:

$$
\begin{bmatrix} -X^{-1}S - \delta_p I & A^\top \\ A & \delta_d I \end{bmatrix}
\begin{bmatrix} \Delta x \\ \Delta y \end{bmatrix}
= \begin{bmatrix} r_1 \\ r_2 \end{bmatrix}
$$

The small $\delta_p, \delta_d$ are regularization terms. With them, the matrix is *quasi-definite* (negative-definite top-left block, positive-definite bottom-right), and quasi-definite matrices have an $LDL^\top$ factorization for any symmetric ordering, so no pivoting is needed. MadIPM's appendix settings use exactly this: `cudss_algorithm = MadNLP.LDL` with `FixedRegularization(1e-8, -1e-8)` ([Montoison et al.](https://arxiv.org/html/2508.16094v2)). CuPIQP's sparse backend also factors "the quasi-definite augmented system" with cuDSS $LDL^\top$ ([CuPIQP](https://arxiv.org/pdf/2610.41021)).

For nonlinear problems the top-left block holds the Hessian $W$, and the matrix is indefinite in a way regularization cannot always fix cheaply. CPU solvers use an inertia-revealing $LBL^\top$ factorization with $2\times2$ pivots (HSL MA27, MA57), and Pacaud et al. note that this "numerical pivoting" is sequential and hard to run on GPUs; cuDSS supports Cholesky, $LDL^\top$ and LU but lacks those $2\times2$ pivots ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)).

### Condensed and Lifted KKT Systems

The MadNLP team's answer is to *condense*: eliminate the inequality blocks so the remaining matrix can be made positive definite and factored by Cholesky or pivot-free $LDL^\top$ ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)).

| Form | Matrix factored | How it becomes definite | Cost | Source |
|---|---|---|---|---|
| **Augmented ($K_2$)** | Full indefinite KKT | Pivoting ($LBL^\top$) on CPU, or regularization (quasi-definite) on GPU | Largest matrix, least fill-in | [Pacaud et al.](https://arxiv.org/html/2405.14236v3) |
| **Condensed ($K_1$)** | $K = W + \delta_w I + H^\top D_H H$ | Eliminates inequalities; still has equality rows | Fill-in from $H^\top D_H H$; dense if one inequality row is dense | same |
| **HyKKT** (Golub-Greif) | $K_\gamma = K + \gamma G^\top G$ | Positive definite for $\gamma$ above a threshold; Schur complement $G K_\gamma^{-1} G^\top$ solved by conjugate gradient | Extra CG loop; conditioning grows with $\gamma$ | same |
| **LiftedKKT** (equality relaxation) | $K_\tau = W + \delta_w I + H_\tau^\top D_H H_\tau$ | Equalities relaxed to $-\tau \le g(x) \le \tau$ with $\tau$ near the tolerance; only inequalities remain | Error of the same order as the tolerance; condition numbers above $10^{18}$ near the solution | same |

Here $W$ is the Lagrangian Hessian, $G$ and $H$ the equality and inequality Jacobians, and $D_H$ a positive diagonal from the slacks.

**In plain English:** condensing trades a big indefinite system for a smaller definite one that GPUs factor well, at the price of fill-in, worse conditioning and (for LiftedKKT) a solution that is only as accurate as the relaxation. Iterative refinement recovers usable steps despite the ill-conditioning ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)). The tolerance is the key lever: the earlier ExaModels/MadNLP OPF paper set the condensed-space relative tolerance to $10^{-4}$ ($\varepsilon_{mach}^{1/4}$) for stability ([Shin, Pacaud & Anitescu](https://arxiv.org/html/2307.16830v2)).

On one GPU and one large OPF instance (78484epigrids: 674,562 variables, 661,017 equalities), one KKT factorization-plus-solve took 1.61 s with HSL MA27 on the CPU, 0.102 s with HyKKT on cuDSS, and 0.0623 s with LiftedKKT on cuDSS, on an A100 against a 24-core EPYC 7443 ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)). That is the single-problem story; this note is about what happens when the problems are many and small.

### Three Meanings of Batched

"Batched IPM" covers three different designs, and papers rarely say which one they mean.

| Design | What is batched | Who shares what | Examples |
|---|---|---|---|
| **A. Independent instances in lockstep** | $N$ separate problems, each with its own $\mu_k$, step $\alpha_k$ and convergence test | One KKT pattern, one symbolic analysis, one kernel launch per step | MadIPM batch, jaxipm, MCP.jl, CuPIQP, qpth |
| **B. Stacked into one big problem** | $N$ problems written as one block-diagonal NLP | One central path, one barrier parameter, one step length for all | SNAP-FM's projections through MadNLP ([SNAP-FM](https://arxiv.org/html/2607.00095)) |
| **C. One coupled problem with many identical blocks** | Scenario blocks inside one KKT system, joined by shared variables | Per-block factorizations batched, then a dense Schur complement | MadNLP 0.9.2 `SchurComplementKKTSystem` for two-stage stochastic programs ([MadNLP v0.9.2](https://zenodo.org/records/20312832)); block-tridiagonal optimal-control KKT ([[Tridiagonal and Banded Solvers on GPUs]]) |

Design B is the easiest to build (any GPU NLP solver can do it), but it couples instances that are mathematically independent. *This note's reading, not a measured result:* with one shared step length, the fraction-to-boundary rule takes the minimum over every block, so one instance near its boundary shrinks every other instance's step, and the solve runs until the slowest block converges. SNAP-FM reports roughly linear runtime growth with sample count and does not describe per-sample termination ([SNAP-FM](https://arxiv.org/html/2607.00095)).

Design A is the one this note is mainly about.

## ***How We Got Here***
---
*Batched IPMs started as differentiable QP layers for deep learning, grew a sparse, pivot-free branch for power systems, and met in 2026 once cuDSS made batched sparse factorization a library call.*

```mermaid
timeline
    title Batched interior-point methods on GPUs
    2017 : qpth (OptNet) batched dense QP IPM in PyTorch with batched LU
    2022-2024 : Condensed-space IPMs for OPF on GPUs (MadNLP, ExaModels)
    2024 : cuDSS replaces HSL MA27 in MadNLP for large OPF
    2025 : MadIPM LP solver, pivot-free LDLT on cuDSS ; cuOpt barrier on cuDSS
    2026 : MadNLP 0.9.2 batched scenario blocks ; MadIPM batch, jaxipm, MCP.jl, CuPIQP
```

- **2017, qpth.** OptNet's QP layer was a GPU primal-dual IPM following Mattingley & Boyd, solving batches of QPs with batched factorizations from a custom cuBLAS extension. It used LU because cuBLAS offered batched LU (the authors noted Cholesky could be faster), pre-factorized the parts of the KKT matrix that do not change between iterations, and got gradients for the backward pass "for free" from the same factorization. The paper claims batches solve "over 100 times faster" than Gurobi or CPLEX ([Amos & Kolter](https://ar5iv.labs.arxiv.org/html/1703.00443)).
- **2022 to 2024, condensed IPMs for power systems.** Shin, Pacaud and Anitescu paired ExaModels' SIMD model evaluation with condensed-space IPMs in MadNLP and reported "an order of magnitude speedup" over CPU tools on OPF, at a $10^{-4}$ tolerance ([Shin, Pacaud & Anitescu](https://arxiv.org/html/2307.16830v2)). The HyKKT/LiftedKKT paper followed ([Pacaud et al.](https://arxiv.org/html/2405.14236v3)).
- **Nov 2024, cuDSS in MadNLP.** NVIDIA and the ExaModels/MadNLP developers replaced HSL MA27 with cuDSS for OPF (details in [[GPU Power-Flow Solvers]]).
- **2025, MadIPM.** A GPU LP IPM that factors a regularized KKT system with cuDSS $LDL^\top$. On 174 MIPLIB 2010 LP relaxations at tolerance $10^{-4}$, it solved 170 with a shifted geometric mean of 4.53 s against Gurobi barrier's 169 and 9.39 s (presolve and crossover off); at $10^{-8}$ Gurobi solved more (170 vs 158) and was slightly faster overall (9.38 s vs 10.28 s), while MadIPM still led on the 28 largest instances (33.17 s vs 76.32 s), on two Quadro GV100s ([Montoison et al.](https://arxiv.org/html/2508.16094v2)). The PGMO 2025 talk ended with "Solve LPs in batch on the GPU!" as the next step ([Pacaud, PGMO 2025](https://frapac.github.io/pdf/PGMO2025.pdf)). NVIDIA's cuOpt added a barrier method in 25.10 that "Uses cuDSS for sparse Cholesky / LDT" ([cuOpt release notes](https://docs.nvidia.com/cuopt/user-guide/latest/release-notes.html)).
- **2026, the batch arrives.** MadNLP 0.9.2 (May 20) batched per-scenario cuDSS factorizations inside one stochastic program ([MadNLP v0.9.2](https://zenodo.org/records/20312832)). The JuMP-dev talk (May 31) presented MadIPM's batch mode ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)). jaxipm (June, revised Nov 4) batched IPOPT in JAX ([jaxipm](https://arxiv.org/html/2606.26341)). MCP.jl (arXiv, Aug) batched complementarity problems on cuDSS ([MCP.jl](https://arxiv.org/pdf/2608.00959)). CuPIQP (arXiv, Oct) batched PIQP's proximal IPM across dense, sparse and multistage QPs ([CuPIQP](https://arxiv.org/pdf/2610.41021)).

## ***How It Works***
---
*A batched IPM is the ordinary IPM loop with every quantity given an instance index, three batched kernels doing most of the work (assemble, factor, step), and a per-instance mask deciding who is still running.*

### The Batched IPM Loop

MadIPM's batch pipeline, as presented in 2026: CPU pre-processing (scaling, initial point), the iteration loop on the GPU, then CPU post-processing (unscaling, recovering variables) ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)).

```mermaid
flowchart TD
    P[CPU: scale and initialize all N instances] --> S[GPU: symbolic analysis once, shared pattern]
    S --> A[Assemble N KKT value arrays]
    A --> F[Batched numeric factorization]
    F --> D[Batched solves: predictor and corrector directions]
    D --> L[Per-instance step length alpha_k]
    L --> U[Update x_k, y_k, s_k]
    U --> C{Per-instance test mu_k below tolerance?}
    C -->|some still active| M[Update active mask, optionally compact or refill]
    M --> A
    C -->|all done or iteration limit| Q[CPU: unscale and return N solutions]
```

The slides' own performance advice is short: "Preprocessing is key", "Data should be contiguous in memory", and "Leverage NVIDIA cuDSS to solve the linear KKT systems in batch". The kernels are written in KernelAbstractions.jl, whose overhead they describe as small ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)).

### Data Layout and Uniform Sparsity

MadIPM batch stores each instance's $(A_k, b_k)$ and iterates $(x_k, y_k, s_k)$ together in one contiguous device array, so the solutions form a matrix $X \in \mathbb{R}^{n\times N}$ ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)). The model side is `BatchQuadraticModels.jl`, which defines what varies across a batch ([BatchQuadraticModels.jl](https://github.com/klamike/BatchQuadraticModels.jl)):

| Type | What may differ between instances |
|---|---|
| `BatchQuadraticModel` | Values of $A$ and $H$ (structure shared), plus objective and right-hand side |
| `BatchLinearModel` | Same, with $H = 0$ (LPs) |
| `ObjRHSBatchQuadraticModel` | Only objective and right-hand side; $A$ and $H$ fixed |
| `ObjRHSBatchLinearModel` | Same, LPs |

`batch_model(qps)` picks the most specific type that fits. The distinction matters for the linear algebra. *This note's reasoning:* if only $c_k$ and $b_k$ vary, the KKT matrices still differ per instance (the diagonal $X_k^{-1}S_k$ changes every iteration), so each instance still needs its own numeric factorization, but the pattern, ordering and symbolic factorization are certainly shared, and the matrix values of $A$ need only be stored once.

### Batched KKT Factorization

Three ways appear in 2026 solvers:

| Approach | When it fits | Who uses it |
|---|---|---|
| **cuDSS uniform batch** ($LDL^\top$ on a shared sparse pattern) | Sparse KKT systems, hundreds to thousands of rows, identical pattern | MadIPM batch, MCP.jl, jaxipm, CuPIQP sparse backend ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf), [MCP.jl](https://arxiv.org/pdf/2608.00959), [jaxipm](https://arxiv.org/html/2606.26341), [CuPIQP](https://arxiv.org/pdf/2610.41021)) |
| **Batched dense Cholesky of a Schur complement** | Small dense QPs (tens to low hundreds of variables) | CuPIQP dense backend, caching $A^\top A$ and using shape-specialized kernels ([CuPIQP](https://arxiv.org/pdf/2610.41021)); see [[Batched Small-Matrix Linear Algebra]] |
| **Structure-exploiting (block tridiagonal)** | Multistage problems such as MPC over a horizon | CuPIQP multistage backend (parallel SOCU, $O(\log N)$ in the horizon) ([CuPIQP](https://arxiv.org/pdf/2610.41021)); BlockDSS ([[Tridiagonal and Banded Solvers on GPUs]]) |

The cuDSS path rests on what [[Batched Sparse Direct Solvers on GPUs]] describes: one analysis phase for the shared pattern, then batched numeric factorization and solve. Two details matter more for IPMs than for Newton solvers in physics:

- **Two solves per factorization.** Predictor-corrector methods reuse one factorization for two right-hand sides, so solve speed matters nearly as much as factorization speed.
- **Ill-conditioning grows toward the solution.** $X^{-1}S$ has entries going to 0 and to infinity as complementarity closes. jaxipm reports that iterative refinement "does not work reliably" in batch, that inaccurate directions result, and that poor conditioning in one batch element can corrupt others ([jaxipm](https://arxiv.org/html/2606.26341)).

### Per-Instance Step Length - A Kernel

Fraction-to-boundary is a minimum over each instance's variables. With one thread block per instance and the batch laid out contiguously, it is a [[Segmented Reductions and Sorts on GPUs|segmented reduction]]. This sketch is illustrative, not taken from any of the libraries above:

```cuda
__global__ void step_length(const double* x, const double* dx, const int* active,
                            double* alpha, int n, double tau) {
  int k = blockIdx.x;                              // one block per instance
  if (!active[k]) {                                // finished: whole block exits
    if (threadIdx.x == 0) alpha[k] = 0.0;
    return;
  }
  const double* xk  = x  + (size_t)k * n;          // instance k's slice
  const double* dxk = dx + (size_t)k * n;
  double a = 1.0;
  for (int i = threadIdx.x; i < n; i += blockDim.x)
    if (dxk[i] < 0.0) a = fmin(a, -tau * xk[i] / dxk[i]);
  __shared__ double s[256];                        // blockDim.x == 256
  s[threadIdx.x] = a;
  __syncthreads();
  for (int off = blockDim.x / 2; off > 0; off >>= 1) {
    if (threadIdx.x < off) s[threadIdx.x] = fmin(s[threadIdx.x], s[threadIdx.x + off]);
    __syncthreads();
  }
  if (threadIdx.x == 0) alpha[k] = s[0];
}
```

- **`int k = blockIdx.x`** gives each instance its own block, so the reduction never mixes instances.
- **`if (!active[k]) ... return`** skips finished instances. The branch is uniform across the block (every thread sees the same `k`), so no thread is left waiting at a later `__syncthreads()`.
- **`xk`, `dxk`** point into the contiguous batch layout; consecutive threads read consecutive elements, which [[Memory Coalescing|coalesces]].
- **The strided `for` loop** lets 256 threads cover any `n`. Only variables moving toward zero (`dxk[i] < 0`) limit the step, and each gives the ratio at which $x_i$ would reach $(1-\tau)x_i$ short of zero.
- **The shared-memory loop** is a tree reduction with `fmin` ([[Parallel Reduction and Scan]]); production code would use `cub::BlockReduce`.
- **Thread 0 writes `alpha[k]`**, which the update kernel then applies only to instance `k`.

Design B (one stacked problem) would instead reduce over all $N \cdot n$ variables to one $\alpha$, which is where the coupling described in [[#Three Meanings of Batched|Three Meanings of Batched]] comes from.

### Per-Instance Convergence and the Lockstep Cost

Instances in a batch need different numbers of iterations, and the batch slides put it plainly: different LPs follow different central paths ([Pacaud, PGMO 2025](https://frapac.github.io/pdf/PGMO2025.pdf)). If the batch runs until every instance is done, its efficiency is

$$
E = \frac{\sum_{k=1}^{N} I_k}{N \cdot \max_k I_k}
$$

where $I_k$ is instance $k$'s iteration count.

**In plain English:** the fraction of factorizations that did useful work. **Worked example** (illustrative numbers): $N = 128$ LPs, 96 converge in 25 iterations and 32 need 60. Useful work is $96 \cdot 25 + 32 \cdot 60 = 2{,}400 + 1{,}920 = 4{,}320$ instance-iterations; lockstep cost is $128 \cdot 60 = 7{,}680$. So $E = 4{,}320 / 7{,}680 \approx 56\%$: almost half the batched factorizations go to solved problems.

What the 2026 solvers do about it:

| Solver | Finished instances | Effect | Source |
|---|---|---|---|
| **MCP.jl (GPU)** | Frozen with a zero step but still factored: "there is no per-instance skip inside a batched factorization"; a stall limit marks failures | GPU's per-step cost beats CPU above about 2,500 unknowns per instance, but CPU wins end to end on trajectory games because its active set shrinks (T = 30: GPU 8.0 s vs CPU 4.1 s) | [MCP.jl](https://arxiv.org/pdf/2608.00959) |
| **CuPIQP** | Device-side activity flag; iterates, parameters and status frozen; loop driven by [[CUDA Graphs]] until all inactive | Keeps the loop on the GPU; still pays for frozen slots in batched kernels | [CuPIQP](https://arxiv.org/pdf/2610.41021) |
| **jaxipm** | Iteration-level batching: a converged slot gets a fresh problem next iteration | Navigation throughput 95.45 solves/s with refill vs 14.08 without, about 6.8× | [jaxipm](https://arxiv.org/html/2606.26341) |
| **MadIPM batch** | Per-instance $\mu_k < \varepsilon$ test; handling of finished instances not described in the slides | Unknown | [Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf) |

MCP.jl's "no per-instance skip" describes the cuDSS it used. cuDSS 1.0.0 now honours a per-system mask on uniform batches at both factorization and solve, and fixed a bug where the mask modified unselected systems ([cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html), [[Masked and Early-Exit Batched Solvers]]). No published batched IPM was found that reports using it yet. Refill (jaxipm's approach) is the IPM version of [[Persistent Work-Queue Kernels for Uneven Independent Problems]].

### Branches Inside IPOPT - Fusing the Fallbacks

A nonlinear IPM is full of data-dependent branches: line-search backtracking, second-order corrections, inertia correction, and feasibility restoration. In a batch, different instances want different branches at the same iteration. jaxipm's answer ([jaxipm](https://arxiv.org/html/2606.26341)):

- **Shared work once.** Function and derivative evaluation, the Newton step and fraction-to-boundary run once per iteration for the whole batch.
- **Branch-unique work for everyone, select afterwards.** Every instance computes every fallback's result, and the right one is picked per instance. This is the [[Warp Divergence and Warp-Level Primitives|predication]] trick at algorithm scale.
- **Restoration padded in.** The restoration subproblem's variables are padded so regular and restoration problems run concurrently.
- **Remaining loops synchronized.** Backtracking and second-order correction still loop, across the batch, until "all members reach their termination condition".

On quadrotor NMPC (506 to 2,024 variables per problem, batches of 75 to 500, FP64, tolerance $10^{-8}$, one L40S), jaxipm reaches 30.7% to 69.9% of the throughput of 64 IPOPT instances on a 64-core EPYC 9354, and is 34.8× faster than MadNLP on the navigation task ([jaxipm](https://arxiv.org/html/2606.26341)). **Check:** $95.45 / 310.9 \approx 0.307$, the 30.7% figure. The planned note [[Desynchronizing vmapped While-Loops]] covers the JAX side of this.

### Worked Example - Memory per Instance

The batch size a GPU can hold is set by per-instance memory. CuPIQP's whole-body-control QP for a 29-DoF humanoid has 76 variables, 47 equalities and 20 inequalities, and runs in float64 at batch sizes up to 16,384 on an RTX 5090 with 32 GB ([CuPIQP](https://arxiv.org/pdf/2610.41021)). *The storage figures below are this note's arithmetic, assuming dense float64 storage:*

| Matrix per instance | Size | Bytes | × 16,384 instances |
|---|---|---|---|
| Full KKT, $(n + p + m)^2$ | $143 \times 143$ | $143^2 \cdot 8 = 163{,}592$ | about 2.68 GB |
| $n \times n$ Schur complement | $76 \times 76$ | $76^2 \cdot 8 = 46{,}208$ | about 0.76 GB |

**Reading it:** the dense full KKT batch alone would take about 8% of the card before iterates, workspace and factor storage; condensing to the $n \times n$ system cuts that by about 3.5×. The same reasoning is why jaxipm's advantage shrinks as problem dimension grows: "fewer large problems fit in GPU memory" ([jaxipm](https://arxiv.org/html/2606.26341)).

## ***Where It Is Now***
---
*As of December 2026: batched IPMs exist for LPs, QPs, complementarity problems and general NLPs, mostly as research code in Julia and JAX on top of cuDSS. Published wins are in robotics-sized problems at large batch; the LP batch work has benchmarks only as performance-profile curves.*

| Area | State (Dec 2026) | Source |
|---|---|---|
| **MadIPM batch (LP)** | Presented May 31, 2026; profiles on 76 large MIPLIB LPs at $N = 1, 8, 128$ against cuOpt, Gurobi and HiGHS, with no numeric speedups in the slides; interface `BatchQuadraticModels` "requires advanced knowledge"; ExaModels and JuMP (BatchOptInterface.jl) interfaces planned | [Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf) |
| **MadNLP** | 0.9.2 (May 20, 2026) adds `SchurComplementKKTSystem` for two-stage stochastic programs; MadNLPGPU 0.9.0 batches per-scenario cuDSS factorizations and uses strided-batched cuBLAS for the Schur complement | [MadNLP v0.9.2](https://zenodo.org/records/20312832) |
| **ExaModels** | Paper (arXiv, Aug 2026) says batch formulations are "under active development" | [ExaModels.jl](https://arxiv.org/pdf/2608.16265) |
| **jaxipm (NLP)** | 30.7% to 69.9% of 64-core IPOPT throughput on one L40S; some instances reach different local minima than IPOPT; iteration counts barely change with difficulty, blamed on inaccurate batched linear solves | [jaxipm](https://arxiv.org/html/2606.26341) |
| **CuPIQP (QP)** | Up to 18.8× over MOREAU and 4.26× over 8-core PIQP at large batch; PIQP faster at small batch; HPIPM faster at $B = 64$ and 256, CuPIQP's multistage backend slightly faster at $B = 1024$ (2.88 s vs 3.13 s) | [CuPIQP](https://arxiv.org/pdf/2610.41021) |
| **MCP.jl (complementarity)** | GPU up to 1.8× over 32-thread CPU on random QPs at $B = 4096$, about 3× at $n_x = 128$; CPU wins on trajectory games | [MCP.jl](https://arxiv.org/pdf/2608.00959) |
| **cuOpt (single LP/QP)** | Barrier on cuDSS since 25.10; 26.10 builds the augmented system on the GPU and can reuse "the barrier ordering and symbolic factorization" across a sequence of problems with different objectives and right-hand sides; "LP batch mode is deprecated" (26.06) | [cuOpt release notes](https://docs.nvidia.com/cuopt/user-guide/latest/release-notes.html) |
| **cuDSS** | 1.0.0: per-system uniform-batch mask and uniform-batch fixes; retest batch sizes above 15 (see neighbor note) | [cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html), [[Batched Sparse Direct Solvers on GPUs]] |
| **Competition from first-order methods** | OSQP-LF hedging (Dec 1, 2026) batches instances and algorithm variants with no linear solves; on a portfolio backtest with thousands of QPs, warm starting and batching cut total time by one to two orders of magnitude relative to interior-point solvers | [Baicev et al.](https://arxiv.org/pdf/2611.41845) |

Also in the ecosystem: `BatchNLPBenchmark.jl`, from a 2025 hackathon, benchmarks cuDSS batch settings on KKT and sensitivity systems from PGLib OPF case300, with results only as figures ([BatchNLPBenchmark.jl](https://github.com/LearningToOptimize/BatchNLPBenchmark.jl)).

## ***Trade-offs & Open Problems***
---
*The batch buys throughput and costs latency, accuracy headroom and flexibility. Most open problems come from the fact that IPMs were designed around one accurate, pivoted factorization per iteration.*

- **Throughput vs latency.** Every 2026 result is about solves per second across a batch. A single small problem is still faster on a CPU (PIQP at small batch, HPIPM at $B \le 256$) ([CuPIQP](https://arxiv.org/pdf/2610.41021)).
- **Lockstep waste vs bookkeeping.** Freezing is simple but keeps paying for finished instances; masking needs library support (cuDSS 1.0 has it, no IPM paper reports using it); refill needs a queue of new problems and changes the batch every iteration ([[Masked and Early-Exit Batched Solvers]]).
- **Uniform pattern requirement.** Batches only share symbolic work if every instance has the same KKT pattern. Changing constraint sets, active-set changes in reformulated problems, or different problem sizes break the batch into groups ([[Grouped GEMM and Ragged Batches]] is the dense analogue).
- **Accuracy.** Pivot-free factorizations and condensed systems lean on regularization and refinement. MadIPM's edge over Gurobi shrinks at $10^{-8}$; LiftedKKT's error is of the order of the tolerance; jaxipm reports refinement is unreliable in batch and cross-instance contamination from one badly conditioned member ([Montoison et al.](https://arxiv.org/html/2508.16094v2), [Pacaud et al.](https://arxiv.org/html/2405.14236v3), [jaxipm](https://arxiv.org/html/2606.26341)). The 2026 batched results span tolerances from $10^{-4}$ (the QPAX baseline in CuPIQP's tests) through $10^{-6}$ (CuPIQP) to $10^{-8}$ (jaxipm), so speedups are only comparable at matched tolerance.
- **Inertia per instance.** Nonlinear IPMs need each instance's KKT inertia to decide on Hessian regularization. Whether a batched $LDL^\top$ returns per-system inertia, and how solvers use it, was not found in this run's sources.
- **Same answer as the CPU solver?** jaxipm finds some batched problems converge to different local minima than IPOPT ([jaxipm](https://arxiv.org/html/2606.26341)). For nonconvex problems a batched solver is a different solver, not a faster copy.
- **Exploiting structure across the batch.** When instances differ only in $c_k$, solutions may be low rank, and the slides pose as open how an IPM could use that ([Klamkin et al.](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf)).
- **Second-order vs first-order.** First-order batched methods (PDLP-style, OSQP-LF) skip factorization entirely and batch trivially; IPMs converge in far fewer, more accurate iterations. Where the crossover sits for batched workloads has no head-to-head benchmark yet.
- **Differentiation.** qpth got gradients "for free" from the factorization; CuPIQP is differentiable; MadIPM batch and jaxipm are aimed at solves. Batched implicit differentiation through KKT systems ties into [[Automatic Differentiation in GPU Scientific Kernels]].

## ***Resources***
---
*Primary sources first: the solver papers and slides, then the libraries they stand on.*

- Klamkin, Montoison, Shin, Pacaud, [Batched optimization solvers: a tour d'horizon](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf), JuMP-dev 2026 (May 31, 2026): MadIPM batch.
- Pacaud, Montoison, Shin, Anitescu, [MadIPM: a GPU-accelerated solver for linear programming](https://frapac.github.io/pdf/PGMO2025.pdf), PGMO Days 2025: the batch plan.
- Montoison, Pacaud, Shin, Anitescu, [GPU Implementation of Second-Order Linear and Nonlinear Programming Solvers](https://arxiv.org/html/2508.16094v2): MadIPM design and MIPLIB results.
- Pacaud, Shin, Montoison, Schanen, Anitescu, [Condensed Interior-Point Methods for Scalable Nonlinear Programming on GPUs](https://arxiv.org/html/2405.14236v3): HyKKT and LiftedKKT.
- Shin, Pacaud, Anitescu, [Accelerating Optimal Power Flow with GPUs: SIMD Abstraction of Nonlinear Programs and Condensed-Space Interior-Point Methods](https://arxiv.org/html/2307.16830v2), 2024.
- Shin, Schanen, Pacaud, Montoison, Anitescu, [ExaModels.jl: an Algebraic Modeling System for Nonlinear Programming on GPUs](https://arxiv.org/pdf/2608.16265), 2026.
- [BatchQuadraticModels.jl](https://github.com/klamike/BatchQuadraticModels.jl): batch LP/QP model types.
- [MadNLP v0.9.2 release](https://zenodo.org/records/20312832), May 20, 2026: Schur-complement KKT with batched cuDSS.
- Viljoen, Haffner, Peters, Tomizuka, Mehr, [Scaling Nonlinear Optimization: Many Problems One GPU](https://arxiv.org/html/2606.26341) (jaxipm), 2026.
- Fridovich-Keil, [MixedComplementarityProblems.jl](https://arxiv.org/pdf/2608.00959), 2026.
- Song, Schwan, Chen, Jiang, Jones, [CuPIQP: A Batched and Differentiable QP Solver on GPUs for Robot Learning and Control](https://arxiv.org/pdf/2610.41021), 2026.
- [SNAP-FM](https://arxiv.org/html/2607.00095), 2026: block-diagonal stacking through MadNLP and cuDSS.
- Amos, Kolter, [OptNet: Differentiable Optimization as a Layer in Neural Networks](https://ar5iv.labs.arxiv.org/html/1703.00443), 2017: qpth.
- NVIDIA, [cuOpt release notes](https://docs.nvidia.com/cuopt/user-guide/latest/release-notes.html): barrier on cuDSS.
- NVIDIA, [cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html): uniform-batch mask.
- Baicev, Park, McInerney, Stellato, [GPU-Accelerated Algorithm Hedging for Linear and Quadratic Programming](https://arxiv.org/pdf/2611.41845), Dec 2026: the first-order alternative.
- [BatchNLPBenchmark.jl](https://github.com/LearningToOptimize/BatchNLPBenchmark.jl): cuDSS batch settings on OPF KKT systems.

## ***Related Notes***
---
*The linear algebra under batched IPMs, the batching patterns they share with physics and power systems, and the planned notes that extend them.*

- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, the factorization under most batched IPMs.
- [[Masked and Early-Exit Batched Solvers]] — Freezing, masking and compacting instances that finish early.
- [[GPU Power-Flow Solvers]] — The batched Newton neighbor; OPF uses the IPMs described here.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Refilling slots, as jaxipm does.
- [[Batched Small-Matrix Linear Algebra]] — Batched dense Cholesky for small QPs.
- [[Dense LU and Cholesky Factorization on GPUs]] — The dense factorizations behind condensed systems.
- [[Tridiagonal and Banded Solvers on GPUs]] — Block-tridiagonal KKT systems in optimal control.
- [[Sparse Linear Algebra on GPUs]] — Sparse formats and why one factorization underfills a GPU.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — Dependency depth in a single sparse factorization.
- [[Krylov Solvers on GPUs]] — Conjugate gradient in HyKKT.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Refinement that rescues ill-conditioned KKT solves.
- [[Rounding-Error Analysis for GPU Kernels]] — Why regularized, pivot-free factorizations lose accuracy.
- [[Segmented Reductions and Sorts on GPUs]] — Per-instance step length and residual norms.
- [[Parallel Reduction and Scan]] — The block reduction in the step-length kernel.
- [[Warp Divergence and Warp-Level Primitives]] — Predication, the small-scale version of fused fallbacks.
- [[Grouped GEMM and Ragged Batches]] — Batches whose members differ in size.
- [[CUDA Graphs]] — CuPIQP's GPU-resident iteration loop.
- [[GPU-Resident Control Loops]] — Keeping convergence decisions on the device.
- [[Kernel Launch Internals and Launch Overhead]] — Why small batches lose to CPUs.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Convergence tests that flip between runs.
- [[Memory Coalescing]] — The contiguous batch layout.
- [[Desynchronizing vmapped While-Loops]] — Batched IPOPT loops in JAX (planned).
- [[Automatic Differentiation in GPU Scientific Kernels]] — Differentiating through batched solves (planned).
- [[Block Tridiagonal Solvers on GPUs]] — Optimal-control KKT systems (planned).
- [[Fill-Reducing Orderings and Elimination Tree Height]] — The ordering a batch shares (planned).
