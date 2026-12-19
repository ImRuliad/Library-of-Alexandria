---
tags:
  - gpu-programming
  - libraries
  - ode
  - numerical-integration
  - runge-kutta
  - stiff-solvers
  - ensembles
  - adjoint
  - warp-divergence
  - batch-invariance
aliases:
  - Batched ODE Solvers on GPUs
  - ODE Ensembles on GPUs
  - GPU ODE Ensembles
  - Per-Instance Step Size Control
  - DiffEqGPU
  - torchode
  - MPGOS
status: complete
sources:
  - https://arxiv.org/pdf/2210.12375
  - https://github.com/sandialabs/tines
  - https://torchode.readthedocs.io/en/latest/comparison/
  - https://arxiv.org/pdf/2304.06835.pdf
  - https://github.com/SciML/DiffEqGPU.jl
  - https://ar5iv.labs.arxiv.org/html/1810.03931
  - https://arxiv.org/pdf/2011.01740
  - https://arxiv.org/html/2405.01713v1
  - https://arxiv.org/pdf/2610.28917
  - https://arxiv.org/pdf/2609.28458
  - https://arxiv.org/pdf/2609.02876
  - https://arxiv.org/pdf/2609.35661
  - https://arxiv.org/pdf/2503.17405
  - https://docs.kidger.site/diffrax/api/stepsize_controller/
  - https://www.github.com/patrick-kidger/diffrax/releases
  - https://docs.jax.dev/en/latest/_autosummary/jax.lax.while_loop.html
  - https://sciml.ai/news/2019/05/09/GPU
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Embedded Pairs and the Error Norm|Embedded Pairs and the Error Norm]]
    - [[#Choosing the Next Step|Choosing the Next Step]]
    - [[#Three Ways to Batch an Adaptive Solver|Three Ways to Batch an Adaptive Solver]]
    - [[#Worked Example - 256 Van der Pol Oscillators|Worked Example: 256 Van der Pol Oscillators]]
    - [[#Batch Invariance|Batch Invariance]]
    - [[#Stiff Problems - Rosenbrock vs BDF on a GPU|Stiff Problems: Rosenbrock vs BDF on a GPU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Three Execution Models|The Three Execution Models]]
    - [[#A Per-Thread Adaptive Kernel|A Per-Thread Adaptive Kernel]]
    - [[#What Divergence Costs|What Divergence Costs]]
    - [[#Why Fused Kernels Win - A Bandwidth Estimate|Why Fused Kernels Win: A Bandwidth Estimate]]
    - [[#Stiff Batches - Three Designs|Stiff Batches: Three Designs]]
    - [[#Gradients Through Batched Solves|Gradients Through Batched Solves]]
    - [[#The Libraries Side by Side|The Libraries Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Solving thousands to millions of small, independent ODEs (parameter sweeps, ensembles, neural ODE batches, per-cell chemistry) is a natural GPU job, but an adaptive solver's step-size loop is data-dependent control flow. How a library batches that loop decides its speed, how much work it wastes, and whether one instance's answer depends on its batch mates.*

- **Three ways to batch.** (1) **Joint:** stack the batch into one big ODE with one error norm and one step size, as torchdiffeq and TorchDyn do and DiffEqGPU's `EnsembleGPUArray` does; every instance takes the step size the hardest one needs ([torchode](https://arxiv.org/pdf/2210.12375), [DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)). (2) **Lockstep per-instance:** each instance keeps its own step size and accept/reject, but one loop runs until the last instance finishes (torchode; Diffrax under `jax.vmap`) ([Modax](https://arxiv.org/pdf/2609.35661)). (3) **Per-thread kernel:** one GPU thread runs one instance's whole adaptive loop in registers (MPGOS, DiffEqGPU's `EnsembleGPUKernel`, gradsolve, Modax, KROME-X) ([MPGOS](https://ar5iv.labs.arxiv.org/html/1810.03931)).
- **Costs.** Joint solvers take "up to 4 times as many steps" when stiffness varies across the batch ([torchode](https://arxiv.org/pdf/2210.12375)). Lockstep loops cost the *largest* step count times the batch size. Per-thread kernels cost, per warp of 32, the largest step count in that warp, and keep the state on chip.
- **Measured gaps.** Per-thread kernels beat vmapped Diffrax by 4.2–18× on an H200 ([gradsolve](https://arxiv.org/pdf/2609.28458)), about 30× on Lorenz and about 770× on stiff Robertson kinetics on an RTX 4070 SUPER ([Modax](https://arxiv.org/pdf/2609.35661)), and DiffEqGPU's `EnsembleGPUKernel` beat its own `EnsembleGPUArray` by a mean 48× with adaptive non-stiff solvers and 180× with adaptive stiff ones ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)).
- **Stiff problems.** Per-thread solvers prefer Rosenbrock methods, which do a fixed number of linear solves per step instead of a data-dependent Newton loop ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)). Production combustion and cosmology codes instead run SUNDIALS CVODE on the host in lockstep over batches of cells, with MAGMA batched direct solves on the GPU ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).
- **Where it is now (Dec 2026).** Three 2026 libraries (gradsolve, Modax, KROME-X) all moved to one-thread-per-instance kernels with their own step control, and two add in-kernel gradients. Diffrax (v0.7.2 is the newest release listed) and torchdiffeq keep their batching models ([Diffrax releases](https://www.github.com/patrick-kidger/diffrax/releases)).

## ***The Problem***
---
*An adaptive ODE solver is a loop whose length and branches depend on the data. Batching many such loops on SIMT hardware forces a choice between sharing the control flow, which wastes steps and couples instances, and splitting it, which costs divergence and limits problem size.*

- **The workload.** Fit a model by solving it at 10⁶ parameter points; propagate uncertainty through an ensemble of initial conditions; run a neural ODE over a minibatch; advance chemistry in every cell of a fluid simulation. Each instance is small (2 to a few hundred unknowns) and independent. One instance is too little work for a GPU, a million is plenty. MPGOS's author notes that "usually several thousands of systems have to be solved simultaneously" to fill a GPU ([MPGOS](https://ar5iv.labs.arxiv.org/html/1810.03931)).
- **Adaptivity is the point.** Instances differ in difficulty. A Van der Pol oscillator with damping $\mu = 30$ needs many more steps than one with $\mu = 0.1$; one combustion cell is igniting while its neighbour is inert. A fixed step small enough for the hardest instance wastes work on all the others, so solvers pick each step from an error estimate.
- **But adaptivity is control flow.** Each step computes an error norm (a small reduction), compares it to 1, and either accepts the step or retries with a smaller one. The number of steps and which branch each step takes differ between instances. On a GPU, the 32 lanes of a warp share one instruction stream, so different decisions mean idle lanes ([[Warp Divergence and Warp-Level Primitives]]).
- **And sharing the control flow changes the answers.** If the library computes *one* norm over the whole batch, it adds a reduction across instances. Each instance's step sequence, and so its rounding error and its answer, then depends on what else is in the batch ([[Deterministic Control Flow from Floating-Point Reductions]], [[Deterministic and Batch-Invariant Kernels]]).
- **Gradients make it worse.** Training a neural ODE or fitting parameters needs derivatives through the solve. Reverse mode has to store or recompute the forward trajectory, whose length varies per instance, and `jax.lax.while_loop` "is not reverse-mode differentiable because XLA computations require static bounds on memory requirements" ([JAX docs](https://docs.jax.dev/en/latest/_autosummary/jax.lax.while_loop.html)).

## ***Foundations***
---
*Three pieces of numerical analysis explain everything below: an embedded Runge–Kutta pair gives a free error estimate, a controller turns that estimate into the next step size, and the place where the norm is reduced decides whether instances are coupled.*

### Embedded Pairs and the Error Norm

An explicit Runge–Kutta method evaluates the right-hand side $f$ at $s$ stage points and combines the stage values $k_1, \dots, k_s$ into the new state. An **embedded pair** uses the same stages to form two answers of different orders, $p$ and $\hat p$ (for example 5 and 4 in Dormand–Prince "dopri5" and Tsitouras "tsit5", the two solvers torchode ships) ([torchode](https://arxiv.org/pdf/2210.12375)). Their difference is an error estimate that costs no extra evaluations:

$$e = y_{n+1} - \hat y_{n+1} = h \sum_{j=1}^{s} (b_j - \hat b_j)\, k_j .$$

The error is scaled per component and reduced to one number. Diffrax's controller chooses steps "so that `norm(error / (atol + rtol * y))` is approximately one", with the root-mean-square norm as the default ([Diffrax](https://docs.kidger.site/diffrax/api/stepsize_controller/)):

$$\mathrm{err} = \sqrt{\frac{1}{d}\sum_{c=1}^{d} \left(\frac{e_c}{\mathrm{atol} + \mathrm{rtol}\,\max(|y_{n,c}|, |y_{n+1,c}|)}\right)^{2}} .$$

*In words: divide each component's error by the error you are willing to accept for that component, then take the RMS over the $d$ components. If the result is at most 1, accept the step.*

The sum over $c$ is the reduction that matters for batching. Summed over one instance's $d$ components, it is private to that instance. Summed over all $B \cdot d$ components of a stacked batch, it is a reduction across instances.

### Choosing the Next Step

The standard "integral" controller (the one torchode recommends by default and torchdiffeq uses ([torchode](https://arxiv.org/pdf/2210.12375))) sets

$$h_{\text{new}} = h \cdot \min\!\Big(f_{\max},\ \max\!\big(f_{\min},\ \mathrm{safety}\cdot \mathrm{err}^{-1/(q+1)}\big)\Big),$$

where $q$ is the lower order of the pair, so the exponent is $-1/5$ for a 5(4) pair. This is the textbook form from Hairer, Nørsett and Wanner's *Solving Ordinary Differential Equations I*; Diffrax exposes the same knobs as `safety`, `factormin`, `factormax` and adds proportional and derivative terms (`pcoeff`, `icoeff`, `dcoeff`) for a PID controller ([Diffrax](https://docs.kidger.site/diffrax/api/stepsize_controller/)).

**Worked example (5(4) pair, safety 0.9).**

| Step result | $\mathrm{err}$ | $\mathrm{err}^{-1/5}$ | Factor $0.9\cdot\mathrm{err}^{-1/5}$ | Outcome |
|---|---|---|---|---|
| Comfortable | 0.5 | 1.149 | 1.034 | Accept, grow $h$ by 3% |
| Too large | 4.0 | 0.758 | 0.682 | Reject, retry with $0.68h$ |
| Tiny error | 0.001 | 3.98 | 3.58 | Accept, grow $h$ by 3.6× (inside a typical $f_{\max}$ of 5 to 10) |

*In words: halving the error buys only about 15% more step length, because a 4th-order error estimate scales like $h^5$. A rejected step throws away all $s$ stage evaluations.*

torchode measured the PID controller saving "3–5%" of steps when $\mu > 25$ on Van der Pol but taking more steps when $\mu < 15$, and suggests trying it once a solve exceeds about 100 steps ([torchode](https://arxiv.org/pdf/2210.12375)).

### Three Ways to Batch an Adaptive Solver

Let instance $j$ in a batch of $B$ need $N_j$ right-hand-side evaluations on its own. The three designs cost, in "lane-evaluations" (one instance evaluating $f$ once):

| Design | Who decides each step | Cost in lane-evaluations | Coupled? |
|---|---|---|---|
| **Joint** (stacked system) | One norm over the whole batch | $B \cdot N_{\text{joint}}$, with $N_{\text{joint}} \ge \max_j N_j$ | Yes |
| **Lockstep per-instance** (masked loop) | Each instance, but the loop runs while any instance is unfinished | $B \cdot \max_j N_j$ | No |
| **Per-thread kernel** | Each thread, independently | $32 \sum_{w} \max_{j \in w} N_j$ over warps $w$ | No |

The lockstep row is what `jax.vmap` does to a `while_loop` with a batched condition: it "will execute the body of this loop for all chains until all termination conditions are met", masking out finished members ([Dance et al.](https://arxiv.org/pdf/2503.17405)). For repeated loops the bound is

$$C_{\text{vmap}} \lesssim \sum_{i} \max_{j \le B} N_{i,j} \qquad\text{vs.}\qquad C_{\text{desync}} \approx \max_{j \le B} \sum_i N_{i,j},$$

*In words: in lockstep you pay the slowest member at every round; desynchronized, you pay only the member with the largest total* ([Dance et al.](https://arxiv.org/pdf/2503.17405)).

The joint row can be *worse* than the slowest instance alone. With one RMS norm over everything, the controller tends toward roughly the minimum step size across the batch at every moment, and different instances are hardest at different times ([torchode](https://arxiv.org/pdf/2210.12375)).

### Worked Example - 256 Van der Pol Oscillators

Numbers computed for this note with SciPy's `solve_ivp` (RK45, a Dormand–Prince 5(4) pair with an RMS error norm), $\mathrm{rtol} = \mathrm{atol} = 10^{-6}$, $t \in [0, 20]$, $y_0 = (2, 0)$, $B = 256$ oscillators $\ddot x = \mu(1 - x^2)\dot x - x$. Lane utilization is useful evaluations $\sum_j N_j$ divided by lane-evaluations paid.

| Quantity | $\mu$ uniform in [0.5, 10] | $\mu$ log-uniform in [0.1, 30] |
|---|---|---|
| Per-instance accepted steps (min / mean / max) | 107 / 219 / 250 | 79 / 187 / 369 |
| Per-instance evaluations (mean / max) | 1,513 / 1,688 | 1,315 / 2,540 |
| Joint stacked solve: steps / evaluations | 731 / 4,430 | 1,016 / 6,842 |
| Utilization, joint | 34% | **19%** |
| Utilization, lockstep per-instance | 90% | **52%** |
| Utilization, per-thread, warps in random order | 91% | **56%** |
| Utilization, per-thread, warps sorted by difficulty | 95% | **88%** |

What it shows:

- **The joint solver takes more steps than any single instance.** 1,016 steps against a worst single instance of 369: 2.8×, and 5.4× the average. Every instance paid that.
- **Lockstep waste grows with the spread.** With a narrow range of $\mu$, waiting for the slowest member costs 10%; with a 300× range it costs half the machine.
- **Per-thread kernels with 8 warps barely beat lockstep**, because each warp of 32 random instances almost always contains a hard one. Sorting by difficulty helps a lot, but needs to know difficulty in advance; Modax tested exactly this pre-sort and calls it an "oracle-style" sort that is infeasible in practice ([Modax](https://arxiv.org/pdf/2609.35661)).
- **This is lane accounting only.** It ignores what makes per-thread kernels fast in practice: state in registers instead of GPU memory, and one launch instead of one per step (next sections).

### Batch Invariance

A solver is **batch-invariant** if an instance gets the same steps and the same bits whatever else is in its batch. torchode's docs put the property plainly: "the error that your model makes on one sample does not influence the solver on another sample", and a sample gets the same steps, error and gradient whether or not it is batched ([torchode docs](https://torchode.readthedocs.io/en/latest/comparison/)).

- **Joint solvers are not batch-invariant.** In torchdiffeq and TorchDyn, "the solver tolerances for a certain initial value problem vary depending on the behavior of the other problems in the batch" ([torchode](https://arxiv.org/pdf/2210.12375)). Adding one stiff sample to a batch changes every other sample's trajectory.
- **Lockstep and per-thread solvers are batch-invariant in their decisions** as long as each instance's norm is reduced in a fixed order over its own components. Their *cost* still depends on the batch.
- This is the same idea as batch-invariant matrix multiplication in LLM inference, applied to control flow instead of arithmetic ([[Deterministic and Batch-Invariant Kernels]], [[Deterministic Control Flow from Floating-Point Reductions]]).

### Stiff Problems - Rosenbrock vs BDF on a GPU

Stiff systems (chemistry, Robertson kinetics, strongly damped oscillators) need implicit methods, which solve a linear system each step. Two families compete on GPUs:

| Family | Per-step work | GPU fit |
|---|---|---|
| **Rosenbrock (linearly implicit)**, e.g. Rodas4, Rodas5P, Rosenbrock23 | One Jacobian, one LU factorization, a fixed number of triangular solves | Good: no data-dependent inner loop. DiffEqGPU computes the Jacobian with forward-mode AD inside the kernel ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)) |
| **BDF / implicit RK with Newton**, e.g. CVODE, Kvaerno5 | Newton iterations until converged; reuse old Jacobians when possible | Harder: the iteration count varies per instance, and "branching in a warp forces every concurrent solve to run the same number of iterations" ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)) |

CPU codes also save a lot by reusing work across similar cells: SUNDIALS reports that sharing one Jacobian among similar cells cuts integration effort "by factors of 4-10 or more" and caching Arrhenius terms across neighbouring cells by "another factor of 2-3", but neither applies to the GPU path, where "all cells within each batch are integrated in lockstep" ([SUNDIALS](https://arxiv.org/html/2405.01713v1), [[Batched Stiff Chemistry Integration on GPUs]]).

## ***How We Got Here***
---
*GPU ODE ensembles started as hand-written one-thread-per-system CUDA for physics parameter sweeps, went through a lockstep phase driven by deep-learning frameworks, and in 2026 came back to per-thread kernels generated from high-level code.*

```mermaid
timeline
    title Batched adaptive ODE solving on GPUs
    2010s : ODEINT with Thrust and VexCL - lockstep vector backends
    2018 : Neural ODEs and torchdiffeq - joint batched solves in PyTorch
         : MPGOS preprint - one thread per system, adaptive RKCK45, events
    2019 : DifferentialEquations.jl GPU ensembles
    2020 : MPGOS vs ODEINT vs Julia benchmark - per-thread up to 325x
    2022 : torchode - per-instance step control, joint vs independent adjoint
    2023 : DiffEqGPU EnsembleGPUKernel - generated per-thread kernels, 4 vendors
    2024 : SUNDIALS batched CVODE and ARKODE for Pele and Nyx at exascale
    2026 : gradsolve, Modax, KROME-X - per-thread kernels with gradients and BDF
```

| Year | Development | Source |
|---|---|---|
| 2010s | ODEINT runs ensembles on GPUs through Thrust as one big lockstep system; for the adaptive Keller–Miksis problem these GPU versions were "orders of magnitude slower" than its CPU versions, and the VexCL monolithic-kernel route "only supports embarrassingly parallel problems" without data-dependent loops | [Nagy et al. comparison](https://arxiv.org/pdf/2011.01740) |
| 2018 | Hegedűs's MPGOS preprint: "each independent ODE system is assigned to one GPU thread", adaptive Runge–Kutta–Cash–Karp and fixed RK4, event detection for impacts, user device functions that keep only extrema instead of whole trajectories | [MPGOS](https://ar5iv.labs.arxiv.org/html/1810.03931) |
| 2018 | Chen et al.'s Neural ODEs ship torchdiffeq, which treats a minibatch as one large ODE system | [arXiv 1806.07366](https://arxiv.org/abs/1806.07366) (not fetched this run); [torchode docs](https://torchode.readthedocs.io/en/latest/comparison/) |
| 2019 | DifferentialEquations.jl v6.4.0 announces GPU ODE ensembles | [SciML news](https://sciml.ai/news/2019/05/09/GPU) |
| 2020 | Comparison on a Titan Black in double precision: MPGOS 325× faster than DiffEqGPU v1.6.0 and 299× faster than ODEINT on the adaptive Keller–Miksis frequency sweep | [Nagy et al.](https://arxiv.org/pdf/2011.01740) |
| 2022 | torchode (NeurIPS workshop) gives every instance its own step size and accept/reject, shows joint solvers take "up to 4 times as many steps", and is "up to 4.3 times faster per step" than other PyTorch solvers | [torchode](https://arxiv.org/pdf/2210.12375) |
| 2023 | Utkarsh et al.: DiffEqGPU's `EnsembleGPUKernel` generates one kernel per model from Julia code, runs on NVIDIA, AMD, Intel and Apple GPUs, adds stiff Rosenbrock kernels; published in CMAME 2024 | [DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf) |
| 2024 | Balos et al. describe SUNDIALS CVODE/ARKODE for "many independent ODE systems" in Pele (combustion) and Nyx (cosmology) on Summit, Frontier and Perlmutter | [SUNDIALS](https://arxiv.org/html/2405.01713v1) |
| 2025 | Dance et al. quantify vmap's lockstep cost for while-loops and desynchronize them with a finite-state-machine rewrite | [Dance et al.](https://arxiv.org/pdf/2503.17405) |
| Sep 2026 | gradsolve: per-thread kernels generated from JAX right-hand sides, with forward sensitivities in-kernel and a discrete adjoint by replay | [gradsolve](https://arxiv.org/pdf/2609.28458), [GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876) |
| Sep 2026 | Modax: per-thread Tsit5 and Rodas5P via Numba-CUDA-MLIR, JAX-compatible | [Modax](https://arxiv.org/pdf/2609.35661) |
| Oct 2026 | KROME-X: astrophysical chemistry with a per-thread port of CVODE's BDF, one thread per cell | [KROME-X](https://arxiv.org/pdf/2610.28917) |

## ***How It Works***
---
*The execution model decides where the state lives, how many kernels launch per step and what a stiff linear solve looks like. Gradients and stiff solves then push each model to its limits.*

### The Three Execution Models

```mermaid
flowchart LR
    subgraph J["Joint (torchdiffeq, EnsembleGPUArray)"]
        J1["Stage kernels over B x d array"] --> J2["One RMS norm over the whole batch"]
        J2 --> J3{"err <= 1?"}
        J3 -- "accept/reject everyone" --> J1
    end
    subgraph L["Lockstep per-instance (torchode, vmapped Diffrax)"]
        L1["Stage kernels over B x d array"] --> L2["B norms, one per instance"]
        L2 --> L3["Masked update: each instance accepts or rejects"]
        L3 -- "loop while any instance unfinished" --> L1
    end
    subgraph P["Per-thread kernel (MPGOS, EnsembleGPUKernel, gradsolve, Modax, KROME-X)"]
        P1["Thread j: state in registers"] --> P2["Own stages, own norm, own step"]
        P2 -- "loop until thread j reaches T" --> P2
        P2 --> P3["Write final state or saved points"]
    end
```

| | Joint | Lockstep per-instance | Per-thread kernel |
|---|---|---|---|
| Where the state lives | GPU memory, re-read every stage | GPU memory, re-read every stage | Registers (spilling to local memory if large) |
| Kernel launches | Several per step, from the host | Several per step (XLA fuses some) | One for the whole solve |
| Step size | One for the batch | One per instance | One per instance |
| Waits for | The batch's hardest moment at every step | The slowest instance overall | The slowest instance in each warp |
| State size limit | Large (vector ops) | Large | Small: registers per thread |
| Writing new models | Any framework code | Any framework code | Needs a code generator (see [[Chemical Kinetics Code Generation for GPUs]]) or hand-written device code |

Per-thread kernels pay for their speed in generality. DiffEqGPU's kernel path avoids heap allocation by keeping intermediate arrays on the stack, "which limits it to low-dimensional problems" ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)); gradsolve uses fused kernels for state dimension $d \le 64$, and a kernel compiled at $d = 316$ "failed at launch" ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876)); Modax reports `EnsembleGPUKernel` failing above $D = 16$ on a Van der Pol lattice ([Modax](https://arxiv.org/pdf/2609.35661)). See [[Register Pressure and Spilling]] and [[Occupancy and Latency Hiding]].

### A Per-Thread Adaptive Kernel

A minimal CUDA version of the per-thread model, using the smallest embedded pair (Euler inside Heun, orders 1 and 2) so the whole loop fits on screen. Real libraries use 5(4) or higher pairs, dense output and event handling, but the control flow is the same.

```cuda
__device__ void vdp(double mu, const double y[2], double dy[2]) {
  dy[0] = y[1];
  dy[1] = mu * (1.0 - y[0] * y[0]) * y[1] - y[0];
}

__global__ void vdp_heun_euler(const double* __restrict__ mu,
                               double* x, double* v, int* steps_out,
                               int n, double T, double rtol, double atol,
                               int max_attempts) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n) return;
  double y[2] = {x[i], v[i]};            // load own state: SoA, coalesced
  double m = mu[i], t = 0.0, h = 1e-3;
  double k1[2], k2[2], ye[2];
  int steps = 0, attempts = 0;
  while (t < T && attempts++ < max_attempts) {
    h = fmin(h, T - t);
    vdp(m, y, k1);
    for (int c = 0; c < 2; ++c) ye[c] = y[c] + h * k1[c];       // Euler, order 1
    vdp(m, ye, k2);
    double err = 0.0, yh[2];
    for (int c = 0; c < 2; ++c) {
      yh[c] = y[c] + 0.5 * h * (k1[c] + k2[c]);                  // Heun, order 2
      double sc = atol + rtol * fmax(fabs(y[c]), fabs(yh[c]));
      double e  = (yh[c] - ye[c]) / sc;
      err += e * e;
    }
    err = sqrt(err / 2.0);                                       // this instance only
    if (err <= 1.0) { t += h; y[0] = yh[0]; y[1] = yh[1]; ++steps; }
    h *= fmin(5.0, fmax(0.2, 0.9 * rsqrt(fmax(err, 1e-12))));   // err^(-1/2)
  }
  x[i] = y[0]; v[i] = y[1]; steps_out[i] = steps;
}
```

Line by line:

- **`vdp`** is the right-hand side, inlined into the kernel. Generated libraries produce this function from Julia (DiffEqGPU), JAX (gradsolve) or Python (Modax) code.
- **`int i = ...`** gives each thread one instance. There is no cooperation between threads at all.
- **`double y[2] = {x[i], v[i]}`** loads the state once. Storing each component as its own array (structure of arrays) makes neighbouring threads read neighbouring addresses ([[Memory Coalescing]]); after this line the state lives in registers until the end.
- **`while (t < T && attempts++ < max_attempts)`** is the data-dependent loop. Each thread leaves it at a different iteration. The attempt cap stops a pathological instance from hanging the kernel.
- **The two `vdp` calls** are the stages. `ye` is the order-1 answer and `yh` the order-2 answer from the same two evaluations.
- **The `err` loop** is the scaled RMS norm from the Foundations section, summed over this instance's own two components in a fixed order: the decision is private and repeatable.
- **`if (err <= 1.0)`** is the accept branch. Within a warp, some lanes accept and others reject; the hardware masks the losers for those two instructions ([[Warp Divergence and Warp-Level Primitives]]).
- **`h *= ...`** is the integral controller with exponent $-1/(q+1) = -1/2$ for an order-1 estimate, clamped to a factor between 0.2 and 5. `rsqrt` is the fast reciprocal square root.
- **The final stores** write only the end state and a step count. MPGOS goes further and lets user functions keep only extrema and their times, so trajectories never leave the chip ([MPGOS](https://ar5iv.labs.arxiv.org/html/1810.03931)).

The divergence inside the loop body is mild, because both branches are a few instructions. The real cost is at the loop exit: a warp stays resident until its last lane finishes, as gradsolve puts it, "a warp stays occupied until its slowest member finishes" ([gradsolve](https://arxiv.org/pdf/2609.28458)). When it does finish, the scheduler starts a waiting warp in the freed slot, so a long ensemble behaves like the per-warp-maximum row of the cost table.

### What Divergence Costs

Per-thread utilization within one warp is

$$U_w = \frac{\sum_{j \in w} N_j}{32 \cdot \max_{j \in w} N_j}.$$

*In words: the fraction of lane-slots doing useful work is the warp's average step count divided by its maximum.*

Measured on real kernels:

- **MPGOS** found the effect limited because threads are independent and "conditionals are automatically masked in a warp"; divergence was confined to corrected (rejected) steps and the impact law ([Nagy et al.](https://arxiv.org/pdf/2011.01740)).
- **KROME-X** measured heterogeneous chemistry cells costing "1.7–2.7 times as much as the uniform ones on the GPU at 10⁵ cells", against 1.03–1.8 on the CPU, and attributes the excess to "the price of divergence within a warp" ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Modax** reduced divergence by pre-sorting trajectories by step count so similar ones share a warp, but notes that the sort needs the answer in advance; physical heuristics might stand in ([Modax](https://arxiv.org/pdf/2609.35661)).

### Why Fused Kernels Win - A Bandwidth Estimate

A rough estimate of why per-thread kernels beat lockstep framework code by 10× or more, for the Lorenz system ($d = 3$) in FP64 with a 7-stage 5(4) pair on an H100 SXM (3.35 TB/s HBM3, 34 TFLOPS FP64 vector, per NVIDIA's [H100 page](https://www.nvidia.com/en-us/data-center/h100/)). The model and numbers are this note's own estimate, not a measurement.

- **Lockstep framework loop.** Assume each step reads and writes about 10 batch-sized arrays of length $3B$ (state, 7 stages, error, new state) in GPU memory: $10 \times 3 \times 8 \times 2 = 480$ bytes per instance per step. At $B = 10^6$ that is 480 MB per step, or $480\text{ MB} / 3.35\text{ TB/s} \approx 0.14$ ms per step, before launch overheads.
- **Per-thread kernel.** The state stays in registers. A Lorenz evaluation is about 10 FLOPs; with 7 stages plus the combinations, call it 150 FLOPs per instance per step: $1.5\times10^{8}$ FLOPs per step at $B = 10^6$, or $1.5\times10^8 / 3.4\times10^{13} \approx 4.4\ \mu$s.

$$\frac{0.14\ \text{ms}}{4.4\ \mu\text{s}} \approx 32\times .$$

*In words: a tiny ODE has almost no arithmetic per byte, so any design that round-trips the state through GPU memory every stage is bandwidth-bound by a wide margin* ([[Roofline Model and Arithmetic Intensity]], [[Kernel Fusion]]). gradsolve makes the same point about vmapped Diffrax: "each step also reads and writes the whole batch's state in GPU main memory" ([gradsolve](https://arxiv.org/pdf/2609.28458)). Measured gaps of 11–18× (gradsolve, H200) and about 30–40× on Lorenz (Modax) are in this range ([Modax](https://arxiv.org/pdf/2609.35661)).

### Stiff Batches - Three Designs

| Design | Example | How the linear algebra runs | Trade-off |
|---|---|---|---|
| **Per-thread Rosenbrock** | DiffEqGPU `GPURodas5P`, Modax Rodas5P | Each thread factors its own small Jacobian; Modax does the factorization and triangular solves in FP32 and uses Jacobian sparsity via graph colouring and AMD ordering | Best throughput for small systems; Modax about 770× over Diffrax Kvaerno5 on Robertson at $N = 1000$ and about 6× over `EnsembleGPUKernel` ([Modax](https://arxiv.org/pdf/2609.35661)) |
| **Per-thread BDF** | KROME-X (C++ port of CVODE's variable-order BDF, SUNDIALS 7.9) | Each thread has "its own step sizes, order, Newton matrix, and error control"; dense LU by default, sparse LU with static pivots when it needs under 10% of dense LU's FLOPs; cells that fail are re-solved on the host | Keeps CVODE's robustness; a SUNDIALS+MAGMA lockstep alternative was "2.5 times slower on 10⁴ cells that differ" ([KROME-X](https://arxiv.org/pdf/2610.28917)) |
| **Host-driven lockstep with batched solves** | SUNDIALS CVODE in Pele and Nyx | Integrator logic on the CPU, vector kernels on the GPU; block-diagonal Jacobian (components of a cell adjacent) solved with MAGMA batched LU, "1.5 to 10 times faster than its cuSPARSE counterpart"; GMRES for the smallest mechanism | Reuses a mature integrator unchanged and scales to whole machines; "the overall effort to advance a block of cells is determined by the most difficult ones in the set" ([SUNDIALS](https://arxiv.org/html/2405.01713v1)) |

The batched-solve design leans on [[Batched Small-Matrix Linear Algebra]] (many tiny LUs in one launch); [[Batched Stiff Chemistry Integration on GPUs]] goes deeper on chemistry layouts, batched solvers and host fallback. Its weakness is lockstep; its strength is that the integrator stays one tested CPU code, and it holds up at scale: Nyx keeps 76% of its 2-node throughput out to 8,192 Frontier nodes ([SUNDIALS](https://arxiv.org/html/2405.01713v1)).

### Gradients Through Batched Solves

| Approach | Memory | Exact for the computed solution? | Batch-invariant? | Example |
|---|---|---|---|---|
| **Forward sensitivities in the kernel** | Extra $d \times m$ values per thread, nothing stored between steps | Yes | Yes | gradsolve at about $(1 + m)$ times the solve cost for $m$ parameters ([gradsolve](https://arxiv.org/pdf/2609.28458)); Modax ([Modax](https://arxiv.org/pdf/2609.35661)) |
| **Discrete adjoint by replay** | Record of accepted steps, then a fixed-length chain | Yes: "the exact discrete adjoint of those steps" | Yes | GRADSOLVE ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876)) |
| **Checkpointed discrete adjoint** | Some states stored, the rest recomputed | Yes | Per instance under vmap | Diffrax default ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876)) |
| **Continuous adjoint, joint** | $bf + p$ adjoint variables for batch $b$ | No: a different ODE solved backwards | No | torchdiffeq `odeint_adjoint` ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876), [torchode](https://arxiv.org/pdf/2210.12375)) |
| **Continuous adjoint, per instance** | $b(f + p)$: parameters copied per instance | No | Yes | torchode default ([torchode](https://arxiv.org/pdf/2210.12375)) |

The per-instance continuous adjoint is the expensive corner. In torchode's CNF benchmark its backward loop took 58.1 ms, against 7.4 ms for torchdiffeq and 2.38 ms for torchode's own joint-adjoint variant, which the paper added for that reason ([torchode](https://arxiv.org/pdf/2210.12375)). The replay approach sidesteps the problem: gradsolve reports reverse-mode gradients 5.6–14.1× faster than Diffrax's checkpointed adjoint across A100, H100 and RTX 4090, and a per-orbit gradient cost of 0.22 µs against 3.1 µs at $n = 10^6$ ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876), [gradsolve](https://arxiv.org/pdf/2609.28458)). Its stated limit: the gradient "does not include the mesh-shift term" when a recorded step sequence is reused after the parameters change.

### The Libraries Side by Side

| Library | Language | Batching model | Stiff solvers | Gradients | Notes |
|---|---|---|---|---|---|
| torchdiffeq | PyTorch | Joint | "Many low- to medium-order explicit solvers" ([torchode](https://arxiv.org/pdf/2210.12375)) | Continuous adjoint | Host-driven loop |
| torchode | PyTorch | Lockstep per-instance | No (dopri5, tsit5) | Continuous adjoint, per-instance or joint | Works with `torch.compile` ([docs](https://torchode.readthedocs.io/en/latest/comparison/)) |
| Diffrax | JAX | Per-instance under `vmap`, lockstep loop | Kvaerno and others | Checkpointed discrete adjoint | v0.7.2 newest listed release ([releases](https://www.github.com/patrick-kidger/diffrax/releases)) |
| DiffEqGPU `EnsembleGPUArray` | Julia | Joint | Yes (benchmarked with Kvaerno5) | Not stated in the paper | One shared time step |
| DiffEqGPU `EnsembleGPUKernel` | Julia | Per-thread | Rosenbrock23, Rodas4, Rodas5P | Forward and reverse in kernels | CUDA, ROCm, oneAPI, Metal, OpenCL backends ([GitHub](https://github.com/SciML/DiffEqGPU.jl)) |
| MPGOS | CUDA C++ | Per-thread | No | No | Events and impacts, on-chip extrema |
| gradsolve | JAX front end | Per-thread | Rosenbrock | Forward in kernel, discrete adjoint by replay | `pip install gradsolve` ([gradsolve](https://arxiv.org/pdf/2609.28458)) |
| Modax | Python (Numba-CUDA-MLIR), JAX-compatible | Per-thread | Rodas5P, FP32 factorization | Forward sensitivities | ([Modax](https://arxiv.org/pdf/2609.35661)) |
| KROME-X | C++17, CUDA/HIP via Kokkos | Per-thread | Variable-order BDF | No | Host fallback for failed cells ([KROME-X](https://arxiv.org/pdf/2610.28917)) |
| SUNDIALS CVODE/ARKODE | C, host-driven | Lockstep over cell batches | BDF, IMEX | Separate sensitivity packages | MAGMA batched direct solves ([SUNDIALS](https://arxiv.org/html/2405.01713v1)) |

## ***Where It Is Now***
---
*As of December 2026 the field has split: per-thread kernels generated from Python, JAX or Julia code win on small ensembles by an order of magnitude or more, while large production codes keep host-driven lockstep integrators for robustness and machine-scale runs.*

- **2026's new libraries all went per-thread.** gradsolve (Sep 23, 2026; H200 NVL, FP64) is 11–18× faster than the fastest accepted Diffrax configuration on stellar orbits and dark-energy distances, and 4.2–11× on spin precession, at $10^6$ ensemble members ([gradsolve](https://arxiv.org/pdf/2609.28458)). Modax reports about 30× over Diffrax on Lorenz and about 770× on Robertson, plus 3× and 6× over DiffEqGPU's `EnsembleGPUKernel` ([Modax](https://arxiv.org/pdf/2609.35661)). GRADSOLVE's forward kernel is 2.8× faster than DiffEqGPU's in double precision and 1.95× in single on an A100 at $n = 1.05\times10^6$ ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876)).
- **Stiff chemistry moved into threads too.** KROME-X (Oct 2026) runs a full variable-order BDF per thread on an A100 and reports 5 to 30× over 8 CPU cores at $10^5$–$10^6$ cells, with "the GPU memory, not the arithmetic" setting the limit. Its 655-equation DarkCloud network loses to 8 cores at every batch that fits: matching them would need about $2.5\times10^4$ cells, but only about $1.5\times10^4$ fit on a 64 GB A100 ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Batched Stiff Chemistry Integration on GPUs]]).
- **Framework solvers are where they were.** Diffrax's newest listed release is v0.7.2, whose notes cover implicit-solver compatibility with Optimistix and error messages, not batching ([releases](https://www.github.com/patrick-kidger/diffrax/releases)). torchode remains the per-instance option in PyTorch with `torch.compile` support ([docs](https://torchode.readthedocs.io/en/latest/comparison/)). In GRADSOLVE's Lorenz benchmark, torchode under `torch.compile` was 26–29× slower and torchdiffeq 83–99× slower than its replay gradients ([GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876)).
- **DiffEqGPU is the multi-vendor option.** Its README (Nov 2026) lists CUDA, ROCm, oneAPI, Metal and OpenCL backends ([GitHub](https://github.com/SciML/DiffEqGPU.jl)). Its paper measured the CPU/GPU crossover at roughly 100–1,000 Lorenz trajectories ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)).
- **Exascale chemistry stays lockstep.** Pele and Nyx run SUNDIALS on Frontier and Perlmutter with MAGMA batched solvers; the 2024 paper's measured gains came from batching linear solves, fusing vector kernels (7–8%) and the SUNMemory API (about 2× on Nyx), not from per-cell control ([SUNDIALS](https://arxiv.org/html/2405.01713v1)). KROME-X's 2.5× advantage over SUNDIALS+MAGMA on heterogeneous cells is the clearest 2026 data point that per-cell control matters for chemistry ([KROME-X](https://arxiv.org/pdf/2610.28917)).

## ***Trade-offs & Open Problems***
---
*Each batching model fails somewhere: joint solvers on heterogeneous batches, lockstep loops on long-tailed step counts, per-thread kernels on large states and on warps with one hard lane.*

| Situation | Best model | Why |
|---|---|---|
| Neural ODE training, large state ($d$ in the thousands), similar instances | Joint or lockstep in the framework | State too big for registers; the network dominates; little spread in step counts |
| Parameter sweeps of small models ($d \le 64$), wide spread of difficulty | Per-thread kernel | State in registers; per-warp waiting instead of whole-batch waiting |
| Stiff chemistry, many cells, robustness critical | Host-driven CVODE with batched solves, or per-thread BDF with host fallback | Mature error control; KROME-X shows per-cell control pays when cells differ |
| Results must not depend on batch composition | Lockstep per-instance or per-thread | Each instance's decisions come from its own norm |
| Need gradients for many parameters | Discrete adjoint by replay, or checkpointed adjoint | Forward sensitivities cost $(1 + m)\times$ |

**Open problems**

- **Regrouping lanes.** Nobody has a cheap online way to keep similar instances in the same warp. Modax's sort is an oracle; a periodic compaction of unfinished instances (as [[Recursive and Adaptive Algorithms on GPUs|breadth-first adaptive codes]] do for regions) would break the "one thread owns one instance" simplicity ([Modax](https://arxiv.org/pdf/2609.35661)).
- **Medium-size states.** Between $d \approx 64$ (register limit) and $d$ in the thousands (vector-op territory) neither model fits well; a warp- or block-per-instance design with shared-memory state is the obvious middle. Sandia's Tines offers it for stiff systems (a team-level Newton solver and TrBDF2 per problem, with Kokkos teams mapped to CUDA blocks), and Ginkgo's batched solvers do the linear solve one system per block, but general ODE-ensemble libraries do not ([Tines](https://github.com/sandialabs/tines), [GRADSOLVE gradients](https://arxiv.org/pdf/2609.02876), [[Block-per-Cell Implicit Integrators on GPUs]], [[Thread Block Clusters and Distributed Shared Memory]]).
- **Newton loops in threads.** Rosenbrock avoids variable Newton iterations, but BDF's robustness on very stiff problems is why KROME-X ported it anyway, accepting divergence. Bounding Newton iteration counts without losing robustness is open ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf), [KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Precision.** DiffEqGPU's GPU runs use Float32 and its README says "Float32 is better on GPUs!"; Modax factors in FP32; gradsolve and KROME-X stay in FP64. Where FP32 stages plus FP64 accumulation is safe, and how it interacts with tight tolerances such as KROME-X's $\mathrm{atol} = 10^{-20}$, is case by case ([GitHub](https://github.com/SciML/DiffEqGPU.jl), [KROME-X](https://arxiv.org/pdf/2610.28917), [[Rounding-Error Analysis for GPU Kernels]]).
- **GPU vs CPU agreement.** KROME-X's GPU and CPU final states agree only to $2$–$4\times10^{-3}$ on heterogeneous batches: different step sequences, all within tolerance, give different answers. Bitwise reproducibility across devices needs identical step decisions ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Certified Floating-Point Decisions on GPUs]]).
- **Events and output.** MPGOS and DiffEqGPU support event handling in kernels, but DiffEqGPU calls its version "experimental" and some callbacks generate GPU-incompatible code ([DiffEqGPU](https://arxiv.org/pdf/2304.06835.pdf)).

## ***Resources***
---
*Start with torchode for the batching problem stated cleanly, DiffEqGPU for the per-thread design, and the 2026 gradsolve and Modax papers for the current numbers.*

**Batching and step control**
- Lienen and Günnemann, "torchode: A Parallel ODE Solver for PyTorch", NeurIPS 2022 workshop ([arXiv 2210.12375](https://arxiv.org/pdf/2210.12375)); [torchode comparison page](https://torchode.readthedocs.io/en/latest/comparison/).
- Diffrax [step-size controller docs](https://docs.kidger.site/diffrax/api/stepsize_controller/) and [releases](https://www.github.com/patrick-kidger/diffrax/releases).
- Dance, Glaser, Orbanz, Adams, "Efficiently Vectorized MCMC on Modern Accelerators", 2025 ([arXiv 2503.17405](https://arxiv.org/pdf/2503.17405)): the cost of vmapped while-loops.
- [JAX `while_loop` docs](https://docs.jax.dev/en/latest/_autosummary/jax.lax.while_loop.html).
- Hairer, Nørsett, Wanner, *Solving Ordinary Differential Equations I*: embedded pairs and step-size control (textbook, not fetched this run).

**Per-thread solvers**
- Hegedűs, "Modular, general purpose ODE integration package to solve large number of independent ODE systems on GPUs" (MPGOS), Computer Physics Communications ([arXiv 1810.03931](https://ar5iv.labs.arxiv.org/html/1810.03931)).
- "Solving large number of non-stiff, low-dimensional ordinary differential equation systems on GPUs and CPUs: performance comparisons of MPGOS, ODEINT and DifferentialEquations.jl" ([arXiv 2011.01740](https://arxiv.org/pdf/2011.01740)).
- Utkarsh et al., "Automated Translation and Accelerated Solving of Differential Equations on Multiple GPU Platforms", CMAME 2024 ([arXiv 2304.06835](https://arxiv.org/pdf/2304.06835.pdf)); [DiffEqGPU.jl on GitHub](https://github.com/SciML/DiffEqGPU.jl).
- Spurio Mancini, "Differentiable astrophysics at scale: solving and differentiating ODE ensembles on the GPU", Sep 2026 ([arXiv 2609.28458](https://arxiv.org/pdf/2609.28458)), and "GRADSOLVE: fast exact gradients for ODE ensembles on GPUs" ([arXiv 2609.02876](https://arxiv.org/pdf/2609.02876)).
- Berry, Handley, Hahn, Schöneberg, "Accelerating massive ensembles of ordinary differential equations" (Modax), 2026 ([arXiv 2609.35661](https://arxiv.org/pdf/2609.35661)).

**Stiff and production codes**
- Balos et al., "SUNDIALS Time Integrators for Exascale Applications with Many Independent ODE Systems", 2024 ([arXiv 2405.01713](https://arxiv.org/html/2405.01713v1)).
- "KROME-X: a GPU-ready library for chemistry and microphysics in astrophysical simulations", Oct 2026 ([arXiv 2610.28917](https://arxiv.org/pdf/2610.28917)).

**Hardware figures**
- NVIDIA [H100 product page](https://www.nvidia.com/en-us/data-center/h100/) for the bandwidth estimate.

## ***Related Notes***
---
*The neighbours are the notes on divergence and batch invariance that explain the costs, the batched linear algebra that stiff solvers lean on, and the other adaptive and Monte Carlo methods in this area.*

- [[Deterministic Control Flow from Floating-Point Reductions]] — Why a shared error norm makes step sequences depend on the batch, and the fixes.
- [[Deterministic and Batch-Invariant Kernels]] — Batch invariance for arithmetic, the same idea applied here to control flow.
- [[Certified Floating-Point Decisions on GPUs]] — Certifying accept/reject comparisons that sit close to the threshold.
- [[Warp Divergence and Warp-Level Primitives]] — What happens when lanes accept and reject differently.
- [[Register Pressure and Spilling]] — Why per-thread kernels stop at small state sizes.
- [[Occupancy and Latency Hiding]] — How many per-thread solvers can be resident at once.
- [[Memory Coalescing]] — Structure-of-arrays layout for per-thread state loads.
- [[Roofline Model and Arithmetic Intensity]] — Why lockstep framework loops are bandwidth-bound.
- [[Kernel Fusion]] — The general case of keeping a whole loop in one kernel.
- [[Batched Small-Matrix Linear Algebra]] — Batched LU for stiff solvers' Jacobians.
- [[Sparse Linear Algebra on GPUs]] — Sparse Jacobians in large chemistry networks.
- [[Krylov Solvers on GPUs]] — GMRES inside Newton for small mechanisms.
- [[Recursive and Adaptive Algorithms on GPUs]] — Breadth-first adaptive refinement and work compaction.
- [[Work Stealing and Dynamic Load Balancing]] — Rebalancing uneven per-instance work.
- [[GPU-Resident Control Loops]] — Loops decided on the device instead of the host.
- [[CUDA Graphs]] — Capturing per-step launch sequences for host-driven solvers.
- [[Numba and CuPy]] — Python routes to per-thread kernels (Modax builds on Numba CUDA).
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — KROME-X's device path.
- [[ROCm and HIP]] — AMD backends for DiffEqGPU and KROME-X.
- [[Rounding-Error Analysis for GPU Kernels]] — FP32 vs FP64 stages and tolerances.
- [[VEGAS and Adaptive Monte Carlo Integration on GPUs]] — Another adaptive method whose decisions come from reductions.
- [[Random Number Generation on GPUs]] — Per-thread streams for SDE ensembles.
- [[Localizing Nondeterminism in GPU Runs]] — Planned: diffing accepted-step sequences between runs.
- [[Batched Stiff Chemistry Integration on GPUs]] — Per-cell BDF vs lockstep CVODE in combustion and astrochemistry, layouts and batched solvers.
- [[Discrete Adjoints and Gradient Replay for ODE Ensembles]] — Planned: replaying recorded meshes for exact gradients.
- [[Block-per-Cell Implicit Integrators on GPUs]] — Warp- and block-per-instance stiff integrators with shared-memory Newton matrices.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Scheduling instances of uneven cost: refill, longest-first by a proxy, relaunch with compaction.
- [[Masked and Early-Exit Batched Solvers]] — The same lockstep cost in batched linear and nonlinear solvers.
