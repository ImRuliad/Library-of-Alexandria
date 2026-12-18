---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - determinism
  - reproducibility
  - floating-point
  - reduction
  - iterative-solvers
  - control-flow
status: complete
sources:
  - https://riunet.upv.es/bitstream/10251/170081/1/IakymchukBarredaWiesenberger%20-%20Reproducibility%20strategies%20for%20parallel%20preconditioned%20Conjugate%20G....pdf
  - https://arxiv.org/abs/2005.07282
  - https://arxiv.org/html/2408.05148v3
  - https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400a170/555400a170.pdf
  - https://www.cs.cmu.edu/~quake/robust.html
  - https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes
  - https://rocm.docs.amd.com/projects/rccl/en/develop/userguide/source/usage/determinism.html
  - https://www.mpi-forum.org/docs/mpi-5.0/mpi50-report/node132.htm
  - https://docs.nvidia.com/cuda/cusolver/index.html
  - https://docs.nvidia.com/megatron/deterministic-training
  - https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/
  - https://arxiv.org/pdf/2210.12375
  - https://docs.kidger.site/diffrax/api/stepsize_controller/
  - https://docs.pytorch.org/2.2/_modules/torch/cuda/amp/grad_scaler.html
  - https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl
  - https://nvidia.github.io/cccl/unstable/cub/determinism.html
  - https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
created: 2026-12-12
updated: 2026-12-18
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Decision Is a Step Function|A Decision Is a Step Function]]
    - [[#Two Amplifiers - the Comparison and the Trajectory|Two Amplifiers - the Comparison and the Trajectory]]
    - [[#Worked Example - How Often Does an Iteration Count Flip|Worked Example - How Often Does an Iteration Count Flip]]
    - [[#Four Properties a Decision Can Have|Four Properties a Decision Can Have]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Rule 1 - Everyone Who Decides Reads the Same Bits|Rule 1 - Everyone Who Decides Reads the Same Bits]]
    - [[#Rule 2 - Make the Inputs to the Decision Reproducible|Rule 2 - Make the Inputs to the Decision Reproducible]]
    - [[#Rule 3 - Certify One-Shot Decisions with an Error Bound|Rule 3 - Certify One-Shot Decisions with an Error Bound]]
    - [[#Worked Example - When Does the Filter Fall Back|Worked Example - When Does the Filter Fall Back]]
    - [[#Rule 4 - Keep Instances in a Batch from Steering Each Other|Rule 4 - Keep Instances in a Batch from Steering Each Other]]
    - [[#Rule 5 - Break Ties by Index, Not by Arrival|Rule 5 - Break Ties by Index, Not by Arrival]]
    - [[#What Does Not Work - Looser Tolerances and Hysteresis|What Does Not Work - Looser Tolerances and Hysteresis]]
    - [[#Choosing an Approach|Choosing an Approach]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A reduction that varies in its last bits is usually harmless until a program compares it with a threshold. Then a rounding-sized difference becomes a different branch, a different iteration count or a different token, and everything after it differs by far more than rounding.*

- **What it is.** Many GPU programs take decisions on the result of a floating-point reduction: stop a [[Krylov Solvers on GPUs|Krylov solver]] when the residual norm drops below a tolerance, accept or reject an ODE step when an error norm is at most one, split an integration region when its error estimate is too large, skip an optimizer step when a gradient overflowed, pick the largest logit. If the reduction's order changes between runs ([[Parallel Reduction and Scan|atomics]], a different grid, a different GPU), the decision can change.
- **Why it matters more than the rounding itself.** A flipped decision turns a difference of one unit in the last place into a difference the size of the tolerance or larger: one more CG iteration, a different accepted step sequence, a different generated text. Thinking Machines got 80 different completions from 1,000 temperature-0 runs of one prompt ([Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/); [[Deterministic and Batch-Invariant Kernels]]).
- **Two separate failures.** *Disagreement*: threads, blocks or ranks that share one loop read different values and take different branches, which can hang a [[Cooperative Groups|grid sync]] or a collective. *Irreproducibility*: all agree within a run, but the run differs from yesterday's. The first is a bug; the second is a cost/benefit choice.
- **The fixes, in order of strength.** (1) Compute each global decision once and broadcast it. (2) Feed decisions from run-to-run or GPU-to-GPU reproducible reductions ([[Reproducible Floating-Point Summation]]). (3) For one-shot decisions, certify the comparison with a rounding-error bound and recompute exactly only when it is too close to call, Shewchuk's floating-point filter idea ([Shewchuk 1997](https://www.cs.cmu.edu/~quake/robust.html)). (4) Give each instance in a batch its own error norm and step control ([Lienen and Günnemann, torchode](https://arxiv.org/pdf/2210.12375)). (5) Break ties by index.
- **Where it is now (Dec 2026).** The building blocks exist and are cheap: CCCL's `run_to_run` and `gpu_to_gpu` reductions, NCCL's documented same-plan repeatability with identical result bits on every rank, cuSOLVER deterministic by default, and Megatron-Core bitwise-deterministic pretraining at about 1.5 to 2% cost on thousands of GPUs (NVIDIA, Oct 2026). What is still rare is treating *control flow* as the thing to make reproducible, rather than individual kernels.

## ***The Problem***
---
*Floating-point reductions are not associative, so their last bits depend on the order of additions. Most consumers of a reduction are continuous and shrug that off. Consumers that compare it with something are discontinuous, and they do not.*

Where reductions steer control flow:

| Workload | Reduction | Decision | What a flip changes |
|---|---|---|---|
| CG, GMRES, BiCGStab | $\lVert r\rVert_2$, dot products | Stop when $\lVert r\rVert < \tau$; breakdown and restart tests | Iteration count, final solution at the tolerance level ([[Krylov Solvers on GPUs]]) |
| Mixed-precision iterative refinement | Residual norm | Stop refining, or fall back to higher precision | Number of refinement steps, sometimes the precision used ([[Mixed-Precision Iterative Refinement and HPL-MxP]]) |
| Adaptive ODE solvers | RMS of scaled error, `norm(error / (atol + rtol * y))` | Accept the step if the norm is about one or less, then choose the next step size | The whole later step sequence ([Diffrax](https://docs.kidger.site/diffrax/api/stepsize_controller/)) |
| Adaptive integration, AMR | Per-region error estimate; global error sum | Split the region; stop when the total is small enough | Which regions are refined, number of passes ([[Recursive and Adaptive Algorithms on GPUs]], [[VEGAS and Adaptive Monte Carlo Integration on GPUs]]) |
| Monte Carlo and QMC stopping rules | Mean, variance, error bar | Stop at the first $n$ with error bar below tolerance | Sample count, reported estimate ([[Bayesian Cubature and Probabilistic Error Bars for QMC]]) |
| Mixed-precision training | Is any gradient inf or NaN | Skip the optimizer step and halve the loss scale | Which steps update the weights ([PyTorch GradScaler](https://docs.pytorch.org/2.2/_modules/torch/cuda/amp/grad_scaler.html)) |
| LLM decoding | Logits from matmuls and softmax | Greedy argmax, top-k, speculative acceptance | Every later token ([[Top-k and Sampling Kernels]], [[Speculative Decoding Kernels and Verification]]) |
| MoE routing | Router logits | Top-k experts per token | Which experts run; NVIDIA lists routing maps as order-sensitive ([NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/); [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]) |
| Tests and CI | Error versus a reference | Pass or fail | Flaky tests. ORNL measured FP64 sum differences up to about $4.3\times10^{-13}$ between atomic and deterministic GPU sums of $10^6$ values, larger than some application tolerances ([Shanmugavelu et al., SC-W 2024](https://arxiv.org/html/2408.05148v3)) |

Two things make this a GPU problem in particular:

- **The fast reduction is often the irreproducible one.** Float `atomicAdd` makes the order depend on which block arrives first, and library defaults have historically allowed that ([[Parallel Reduction and Scan]], [[CUDA Memory Model and Atomics]]). The order also changes with the grid size, the GPU model and the library version.
- **The decision is often taken on the device.** A [[Persistent Kernels and Stream-K|persistent kernel]] or a [[CUDA Graphs|CUDA graph]] WHILE node loops on a flag a kernel writes, with no host in between to serialize the decision ([[GPU-Resident Control Loops]]). If different blocks read different values, they take different paths inside one kernel.

## ***Foundations***
---
*A comparison is a step function, so its output changes completely when its input crosses the threshold by any amount. Whether that happens depends on how close the value lands to the threshold and on how far two runs have drifted apart by then.*

### A Decision Is a Step Function

Write the decision as

$$d = \mathbf{1}\left[\hat s < \tau\right]$$

where $\hat s$ is the computed reduction (say a residual norm) and $\tau$ the tolerance.

- **Plain reading:** $d$ is 1 when the computed value is below the threshold and 0 otherwise.
- **Why it is fragile:** suppose two runs compute $\hat s_1$ and $\hat s_2$ that differ by a relative amount $\delta$. The decisions differ exactly when $\tau$ lies between them, however small $\delta$ is.
- **Continuous consumers are safe.** Gradient clipping by global norm multiplies by $\min(1, c/\lVert g\rVert)$, a continuous function: a one-ulp change in the norm makes a one-ulp-sized change in the scale. A step function has no such bound at the threshold.

### Two Amplifiers - the Comparison and the Trajectory

| Amplifier | What it does | Example |
|---|---|---|
| **The comparison** | Turns a rounding-sized difference in its input into a different branch | CG stops at iteration 47 in one run and 48 in the other, so the returned solutions differ by about one iteration's update, which is tolerance-sized |
| **The trajectory** | Lets earlier rounding differences grow before the comparison happens | Iterative methods feed each step's rounded result into the next, so the inputs to later decisions drift far more than one ulp |

The second amplifier is easy to underestimate. Iakymchuk et al. ran the same preconditioned CG on 1 and 48 MPI processes and compared against an MPFR reference. The initial residuals agreed to the last bit or one ulp; by iteration 47 the 1-process residual differed from the reference by about $7\times10^{-9}$ relative and the 48-process one by about $7\times10^{-10}$, in double precision (computed from their hex values, Table 3), and the direct errors diverged from iteration 31 on ([Iakymchuk, Barreda, Wiesenberger et al., JCAM 2020](https://riunet.upv.es/bitstream/10251/170081/1/IakymchukBarredaWiesenberger%20-%20Reproducibility%20strategies%20for%20parallel%20preconditioned%20Conjugate%20G....pdf)). Seven orders of magnitude of growth from the unit roundoff $u \approx 1.1\times10^{-16}$.

In that test all four versions still converged in 47 iterations. That is the typical case: the drift is real but a single crossing rarely lands inside it. The next example puts numbers on "rarely".

### Worked Example - How Often Does an Iteration Count Flip

Assume a solver whose residual shrinks by a factor $\rho$ per iteration, and two runs whose residuals differ by a relative $\delta$ at the iteration where they cross $\tau$. On a log scale the iterates are evenly spaced by $\ln(1/\rho)$, and the two runs disagree only if $\ln \tau$ falls in a gap of width about $\delta$. If the threshold's position is effectively random relative to the iterates:

$$p_{\text{flip}} \approx \frac{\delta}{\ln(1/\rho)}$$

- **Plain reading:** the chance that two runs stop at different iterations is the drift divided by the log-spacing between iterates.
- **Numbers (double precision):** take $\delta = 10^{-8}$ (the order of the CG drift above) and $\rho = 0.5$. Then $p \approx 10^{-8}/0.69 \approx 1.4\times10^{-8}$ per solve.
- **One solve:** essentially never flips.
- **A batch of $10^6$ small solves per run** ([[Batched Small-Matrix Linear Algebra]]): about $0.014$ flipped instances per run, so one differing instance every 70 or so runs. A nightly CI job that compares bitwise outputs will hit it within a few months.
- **Single precision:** the unit roundoff is $2^{29}$ times larger. If the drift grew by a similar factor (my extrapolation, not a measurement), $\delta$ would be near order one and differing iteration counts would be routine.

This model is mine, built from the measured drift; it ignores correlations, stagnation (where $\rho \to 1$ and $\ln(1/\rho) \to 0$, so flips become far more likely) and solvers that test more than one quantity.

### Four Properties a Decision Can Have

| Property | Meaning | Who needs it | Cost |
|---|---|---|---|
| **Agreement** | Every thread, block and rank that acts on the decision sees the same bits in this run | Everyone. Without it, a loop can deadlock | Almost free: compute once, broadcast |
| **Run-to-run reproducibility** | Same decision on the same GPU, grid and software every run | Debugging, CI, regulated workloads, RL with matched sampler and trainer | Small: fixed-order trees instead of atomics |
| **Portability** | Same decision across GPU models, grid sizes, process counts, library versions | Cross-cluster replay, certification, comparing runs across sites | Larger: binned accumulators or exact arithmetic for every reduction on the path |
| **Correctness** | The decision equals the one exact arithmetic would take on the same inputs | Geometric predicates, convergence claims | Certified filters with exact fallback |

They are independent. A fixed-order tree is reproducible but not portable or correct near the threshold. A certified decision is correct and portable *given its inputs*, but if the inputs drifted (the trajectory amplifier), it faithfully reports a different answer.

## ***How We Got Here***
---
*Computational geometry solved "decisions on rounded values" first, with filters and exact fallbacks. HPC then met it as irreproducible iteration counts on many-core machines, and deep learning made it mainstream through nondeterministic text generation and training runs that could not be replayed.*

```mermaid
timeline
    1997 : Shewchuk - adaptive floating-point filters for robust predicates
    2009 : Villa et al. - non-associativity on massively multithreaded machines (Cray XMT)
    2013-2015 : Demmel-Nguyen reproducible summation, ReproBLAS
    2020 : Reproducible PCG (JCAM) - same iterations and residuals on any process count
    2022 : torchode - per-instance step control for batched ODEs on GPU
    2024 : CUDA 12.4 conditional nodes - loops decided on the GPU
         : ORNL - atomic vs deterministic sums at SC-W
    2025 : Batch-invariant LLM inference
    2026 : CCCL gpu_to_gpu reductions, Megatron bitwise-deterministic pretraining
```

| Year | Step | Source |
|---|---|---|
| 1997 | Shewchuk's adaptive predicates do "only as much work as necessary to guarantee a correct result": the sign of a determinant is usually clear from a fast floating-point evaluation "unless the determinant is close to zero", and only then is more precision spent | [Shewchuk, DCG 1997](https://www.cs.cmu.edu/~quake/robust.html) |
| 2009 | Villa et al. report that order-dependent floating-point errors in CG on a multithreaded machine "can approach or exceed 20% after six or seven iterations" in double precision (as summarized by the ORNL paper) | [Shanmugavelu et al.](https://arxiv.org/html/2408.05148v3) citing Villa et al., CUG 2009 |
| 2013 to 2015 | Binned reproducible summation and ReproBLAS make portable sums affordable | [[Reproducible Floating-Point Summation]] |
| 2020 | Iakymchuk et al. secure only the non-associative parts of PCG and get "reproducible number of iterations, residuals, direct errors, and vector-solutions"; overhead 29% (ExBLAS) or 4% (lightweight FPE version) on 768 cores | [JCAM 2020](https://riunet.upv.es/bitstream/10251/170081/1/IakymchukBarredaWiesenberger%20-%20Reproducibility%20strategies%20for%20parallel%20preconditioned%20Conjugate%20G....pdf); [arXiv 2005.07282](https://arxiv.org/abs/2005.07282) |
| 2022 | torchode gives every instance in a batch its own step size and accept/reject, after showing joint solvers take "up to 4 times as many steps" when instances differ in stiffness | [Lienen and Günnemann](https://arxiv.org/pdf/2210.12375) |
| 2024 | CUDA 12.4 adds IF and WHILE conditional graph nodes set by `cudaGraphSetConditional` from a kernel; 12.8 adds IF/ELSE and SWITCH | [NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| 2024 | ORNL: a deterministic single-pass tree sum, where the last block to finish does the final reduction, cost 0.2% (V100) to 7.8% (GH200) more than the same kernel finishing with atomics; "no reason to calculate a parallel sum using nondeterministic atomicAdd" | [SC-W 2024](https://arxiv.org/html/2408.05148v3) |
| 2025 | Batch-invariant kernels make greedy LLM decoding reproducible | [[Deterministic and Batch-Invariant Kernels]] |
| 2026 | CCCL documents `run_to_run` and `gpu_to_gpu`; NVIDIA reports bitwise-deterministic trillion-parameter pretraining | [CCCL blog](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl); [NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/) |

## ***How It Works***
---
*Five rules cover nearly every case: decide once and broadcast, make the decision's inputs reproducible, certify one-shot comparisons, keep batched instances independent, and break ties by index. Looser tolerances do not help.*

### Rule 1 - Everyone Who Decides Reads the Same Bits

This is the rule that prevents hangs, and it applies even when you do not care about reproducibility.

**Inside one kernel.** A persistent CG kernel that loops over iterations with a grid-wide barrier must have every block leave the loop on the same iteration. If each block computes its own copy of the global norm, or reads a sum that other blocks are still adding to with atomics, some blocks may see $\hat s < \tau$ and exit while the rest wait at the next `grid.sync()` forever ([[Forward Progress and Inter-Block Synchronization]]).

```cuda
namespace cg = cooperative_groups;

__global__ void pcg_persistent(/* ... */ double* partial, int* done,
                               double tol2, int max_it) {
  cg::grid_group grid = cg::this_grid();
  for (int it = 0; it < max_it; ++it) {
    /* ... this block updates its rows of x and r ... */
    double s = block_sum_squares_fixed_order(r_local);   // fixed tree inside the block
    if (threadIdx.x == 0) partial[blockIdx.x] = s;
    grid.sync();                                          // all partials written
    if (blockIdx.x == 0) {                                // one block decides
      double t = block_reduce_fixed_order(partial, gridDim.x);
      if (threadIdx.x == 0) *done = (t < tol2);
    }
    grid.sync();                                          // decision visible to all
    if (*done) break;                                     // same value in every block
  }
}
```

Line by line (a sketch; the two `block_*` helpers stand for ordinary fixed-order block reductions):

- **`block_sum_squares_fixed_order`**: each block sums its own squared residuals with a tree whose shape depends only on the block size, so the partial is the same every run.
- **`partial[blockIdx.x] = s`**: each block writes its partial to its own slot instead of `atomicAdd`ing into one total. No ordering race.
- **First `grid.sync()`**: waits until every partial is written ([[Cooperative Groups]]).
- **`if (blockIdx.x == 0)`**: a single block reduces the partials in index order and writes the flag. Nobody else computes the decision.
- **Second `grid.sync()`**: the barrier also orders memory, so every block now reads the flag block 0 wrote.
- **`if (*done) break`**: every thread in every block reads the same value, so they leave together.

The same pattern works without a cooperative launch: a kernel finalizes the reduction and calls `cudaGraphSetConditional` on a WHILE node's handle, so the graph itself loops until the flag clears ([NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes); [[GPU-Resident Control Loops]]).

**Across GPUs.** Use the allreduced value for the decision, not a local recomputation. NCCL's determinism page states that "All ranks of an AllReduce receive the same result bits for a given element in a given execution" ([NCCL reductions determinism](https://rocm.docs.amd.com/projects/rccl/en/develop/userguide/source/usage/determinism.html)). MPI only *recommends* that reduce give "the same result ... whenever the function is applied on the same arguments, appearing in the same order" ([MPI 5.0, 7.9.1](https://www.mpi-forum.org/docs/mpi-5.0/mpi50-report/node132.htm)), so with MPI the safe pattern is reduce on one rank, then broadcast the *decision*, an integer, which cannot round differently. In tensor parallelism, where each rank recomputes some replicated quantity, see [[Tensor-Parallel-Invariant Collectives]].

### Rule 2 - Make the Inputs to the Decision Reproducible

Agreement does not make today's run match yesterday's. For that, every reduction on the path to the decision must be reproducible at the level you need, and in an iterative method that means every reduction in the loop, because of the trajectory amplifier.

| Level | Tool (2026) | What it guarantees |
|---|---|---|
| Run to run, same GPU and config | CUB `DeviceReduce` with `determinism::run_to_run` (the default for reduce); PyTorch `torch.use_deterministic_algorithms`; Megatron `--deterministic-mode` | Same bits every run with the same grid, GPU and software ([CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html); [Megatron](https://docs.nvidia.com/megatron/deterministic-training)) |
| Same plan across processes | NCCL with unchanged version, topology, rank mapping and configuration | "same-plan repeatability", also across restarts ([NCCL determinism](https://rocm.docs.amd.com/projects/rccl/en/develop/userguide/source/usage/determinism.html)) |
| Across GPUs and grid sizes | CUB `determinism::gpu_to_gpu` (binned RFA), ReproBLAS-style binned sums, exact or fixed-point accumulation | Same bits on any GPU, at 20 to 30% extra on large sums on an H200 ([NVIDIA CCCL blog](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl)) |
| Dense factorizations | cuSOLVER `CUSOLVER_DETERMINISTIC_RESULTS` (default), opt-out with `cusolverDnSetDeterministicMode` | Affects `geqrf`, `syevd`, `syevdx`, `gesvd` (m > n), `gesvdj` and 64-bit variants ([cuSOLVER docs](https://docs.nvidia.com/cuda/cusolver/index.html); [[Dense QR and Eigensolvers on GPUs]]) |

The details of each method are in [[Reproducible Floating-Point Summation]] and [[Deterministic and Batch-Invariant Kernels]]; what matters here is coverage. A loop is only as reproducible as its least reproducible reduction: a deterministic norm is wasted if the $\alpha = r^\top z / p^\top A p$ dot products before it used atomics, or if the SpMV inside it uses a load-balanced schedule whose split depends on the grid ([[Segmented Reductions and Sorts on GPUs]]). Iakymchuk et al. made PCG reproducible by securing exactly the non-associative pieces, the dot products, norm and reductions inside SpMV, and leaving the rest alone ([arXiv 2005.07282](https://arxiv.org/abs/2005.07282)).

### Rule 3 - Certify One-Shot Decisions with an Error Bound

Some decisions are taken once on a value whose inputs are already fixed: a final stopping test, a predicate in a geometry kernel, a breakdown check, a top-k boundary. For these, borrow Shewchuk's idea: compute fast, bound the rounding error, and only recompute when the result is too close to the threshold to call ([Shewchuk 1997](https://www.cs.cmu.edu/~quake/robust.html)). The full treatment, including geometric predicates and the GPU fallback pattern, is in [[Certified Floating-Point Decisions on GPUs]].

For a sum computed by a tree of depth $h$, the classical bound is

$$\lvert \hat s - s \rvert \le \gamma_h \sum_i \lvert x_i \rvert, \qquad \gamma_h = \frac{h u}{1 - h u}$$

- **Plain reading:** the computed sum is off from the true sum by at most about $h$ unit roundoffs times the sum of the absolute values. For a GPU tree reduction $h \approx \log_2 n$ ([[Rounding-Error Analysis for GPU Kernels]]).
- **Consequence:** if $\hat s$ is further than that bound from $\tau$, every possible summation order of depth at most $h$, on any GPU, takes the same decision as exact arithmetic would.

```cuda
// s = computed sum, a = computed sum of |terms|, h = depth of the tree.
// Returns 1 if certainly s < tau, 0 if certainly not, -1 if too close.
__device__ int certified_less(double s, double a, int h, double tau) {
  const double u = 0x1p-53;                  // unit roundoff of double
  double gamma = (h * u) / (1.0 - h * u);    // gamma_h
  double bound = 2.0 * gamma * a;            // factor 2: slack for rounding in a and here
  if (s + bound < tau)  return 1;            // below, whatever the order
  if (s - bound >= tau) return 0;            // not below, whatever the order
  return -1;                                 // ambiguous: recompute exactly
}
```

- **`a`**: the sum of absolute values, computed in the same pass as `s`; for a sum of squares it equals `s`.
- **`gamma`**: the textbook constant for depth `h`. For a dot product, use `h + 1` to cover the rounded products.
- **`2.0 * gamma * a`**: deliberately loose, to absorb rounding in `a` and in this arithmetic; tighter versions need the careful accounting in the rounding-error note.
- **The two `if`s**: the decision is certain when the whole uncertainty interval lies on one side of `tau`.
- **`return -1`**: the rare case. The caller recomputes this one value with a binned or exact sum and decides on that, which is portable.

```mermaid
flowchart LR
    A["Fast reduction:<br/>s and sum of abs"] --> B{"Is s more than<br/>the bound from tau?"}
    B -->|"Yes (almost always)"| C["Decide on s<br/>same answer as exact arithmetic"]
    B -->|"No"| D["Recompute exactly<br/>(binned or exact sum)"]
    D --> E["Decide on exact value"]
```

### Worked Example - When Does the Filter Fall Back

Take a CG stopping test on $\lVert r \rVert^2$ for $n = 2^{24}$ (about 16.8 million unknowns), so $h = 24$, with residuals shrinking by $\rho^2 = 0.81$ per iteration in the squared norm. All terms are squares, so $a = \hat s$ and the band is relative.

| Precision | $u$ | $\gamma_{24}$ | Band $2\gamma_{24}$ | Fallback chance per solve, $\approx 2 \cdot \text{band} / \ln(1/0.81)$ |
|---|---|---|---|---|
| FP64 | $1.1\times10^{-16}$ | $2.7\times10^{-15}$ | $5.3\times10^{-15}$ | $\approx 5\times10^{-14}$ |
| FP32 | $6.0\times10^{-8}$ | $1.4\times10^{-6}$ | $2.9\times10^{-6}$ | $\approx 2.7\times10^{-5}$ |

- **Plain reading:** only the test nearest the threshold can be ambiguous, so this is a chance per solve, not per test. For a norm, the exact fallback essentially never runs in double and runs about once in 37,000 solves in single. The filter costs one extra comparison almost always.
- **Where it falls back more:** sums with heavy cancellation, where $\sum\lvert x_i\rvert \gg \lvert s\rvert$. Examples are a curvature test $p^\top A p \approx 0$ in an indefinite problem, a determinant sign, or a logit gap between two nearly tied tokens. These are exactly the decisions most likely to flip, so that is where the exact path earns its keep.
- **What it does not fix:** the filter certifies the decision *on the vector this run computed*. If earlier non-reproducible reductions moved the vector, the certified decision moves with it. Use it for one-shot decisions, and Rule 2 for loops.

### Rule 4 - Keep Instances in a Batch from Steering Each Other

Batching many small problems into one launch quietly adds a reduction *across instances* if the control flow is shared. A joint ODE solver computes one error norm over the whole batch, accepts or rejects every instance together, and uses roughly the minimum step size of the batch ([Lienen and Günnemann](https://arxiv.org/pdf/2210.12375)). That makes each instance's step sequence, and so its answer, depend on what else is in the batch: the control-flow version of batch variance ([[Deterministic and Batch-Invariant Kernels]]).

| Design | Control flow | Batch-invariant | Cost |
|---|---|---|---|
| Joint norm, shared step | One decision per batch | No | Up to 4x more steps when stiffness varies across instances (torchode's Van der Pol test) |
| Per-instance norm and step (torchode; Diffrax in torchode's benchmarks) | One decision per instance | Yes, if each instance's own reductions are | Lanes in a warp take different branches and finish at different times ([[Warp Divergence and Warp-Level Primitives]]); torchode's per-instance adjoint backward pass took 58.1 ms against 7.4 ms for torchdiffeq and 2.38 ms for its own joint-adjoint variant, which it offers for that reason ([[Batched Adaptive ODE Solvers on GPUs]]) |

The same applies to per-replicate stopping rules in Monte Carlo and per-row convergence tests in batched solvers: compute each instance's test with a [[Segmented Reductions and Sorts on GPUs|segmented reduction]] whose order depends only on that segment, never on how segments were packed into blocks.

### Rule 5 - Break Ties by Index, Not by Arrival

Argmax, top-k and "first element to satisfy a test" are decisions too. Two rules make them reproducible once their inputs are:

- **Total order on equal keys.** Break ties by the smallest index, never by which thread wrote last or which atomic won ([[Top-k and Sampling Kernels]]).
- **Search order independent of the schedule.** "Find any $i$ with $x_i > \tau$" returns whichever block got there first. If the result is used (rather than just its existence), reduce with `min` over indices instead.

For random decisions, such as sampling a token or [[Stochastic Rounding on GPUs|stochastic rounding]], seed counter-based generators by logical position (token index, element index), not by thread id or launch order ([[Random Number Generation on GPUs]]).

### What Does Not Work - Looser Tolerances and Hysteresis

- **A looser tolerance just moves the threshold.** Any comparison has a boundary, and a value near the new boundary flips exactly as before. The flip *probability* in the model above does not depend on $\tau$ at all.
- **Rounding the input before comparing** (say, to 3 significant digits) replaces one boundary with the rounding grid's boundaries. Same problem.
- **Hysteresis** (stop at $\tau$, resume only above $2\tau$) prevents oscillation within one run but does nothing across runs: the first crossing can still land on either side.
- **Comparing results with a tolerance in tests** helps only if a flipped decision changes the result by less than the tolerance. A CG solve that stops one iteration later differs at the solver-tolerance level, so a test tolerance tighter than that will still flake ([[Correctness Checking for Generated Kernels]]).

The only real fixes are reproducible inputs (Rule 2) or certified decisions (Rule 3).

### Choosing an Approach

| Situation | Do this |
|---|---|
| Blocks or ranks share a loop | Rule 1, always |
| You need replays on the same machine (debugging, CI) | Rule 1 + run-to-run reductions everywhere in the loop |
| You need the same results across GPU models or cluster sizes | Rule 1 + GPU-to-GPU (binned) reductions everywhere in the loop, fixed NCCL plan |
| One decision on fixed inputs (predicate, final test, top-k boundary) | Rule 3 filter with exact fallback |
| Many independent instances in a batch | Rule 4: per-instance tests via segmented reductions |
| Argmax, top-k, "first match" | Rule 5 |

## ***Where It Is Now***
---
*As of December 2026 the reproducible building blocks are in the main NVIDIA libraries and cost a few percent at scale. Control-flow reproducibility is mostly a consequence of using them everywhere, not a feature any library names.*

- **Reductions.** CCCL's `cub::DeviceReduce` offers `not_guaranteed`, `run_to_run` (default) and `gpu_to_gpu`; the last uses a binned reproducible accumulator at about 20 to 30% extra on large sums on an H200, and scans and segmented reductions do not reach it ([NVIDIA, Mar 2026](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl); [CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html)). So a portable per-row stopping test still needs hand-written binned sums.
- **Collectives.** NCCL documents same-plan repeatability (identical bits for identical inputs and an unchanged execution plan, across restarts) and cross-rank identity for AllReduce, and lists what changes the plan: rank count, algorithm, protocol, channel count, topology, rank order and software versions ([NCCL determinism](https://rocm.docs.amd.com/projects/rccl/en/develop/userguide/source/usage/determinism.html)). Megatron's deterministic mode defaults `NCCL_ALGO` to `Ring`, excludes `Tree`, and rejects NVLS on Hopper ([Megatron docs](https://docs.nvidia.com/megatron/deterministic-training)).
- **Training at scale.** NVIDIA reported bitwise-deterministic pretraining of a trillion-parameter hybrid Mamba-Transformer Nemotron model, with the "determinism tax" cut from about 17% to 1.5% at 3,072 GPUs, and bitwise determinism held over 800 steps on 2,432 GPUs on a CuTeDSL path at about 2%. Their example run matched through step 376 and then differed at 377 in loss, gradient norm and parameter norm, and they warn that "visible loss divergence can occur long after the first differing bit" ([NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/)). For MoE, routing maps are order-sensitive, and their runs diverged only when a fused auxiliary loss with an unfixed reduction order was enabled.
- **Dense solvers.** cuSOLVER computes deterministic results by default and lets users opt out "for improved performance" ([cuSOLVER docs](https://docs.nvidia.com/cuda/cusolver/index.html)).
- **Device-side loops.** CUDA conditional nodes (IF and WHILE since 12.4, IF/ELSE and SWITCH since 12.8) let a kernel set the loop condition, which pairs naturally with Rule 1 ([NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes); [[CUDA Graphs]]).
- **Batched ODEs.** torchode solves each instance with its own step control, and its benchmarks show Diffrax behaving the same way, while torchdiffeq and TorchDyn solved batches jointly as of that paper ([torchode](https://arxiv.org/pdf/2210.12375)). The 2026 per-thread libraries (gradsolve, Modax, KROME-X) also give each instance its own step control ([[Batched Adaptive ODE Solvers on GPUs]]).
- **Cost evidence.** ORNL's measurements make atomics hard to justify for plain sums: a deterministic single-pass tree sum (the last block to finish does the final reduction) was within 0.2% (V100) to 7.8% (GH200) of the same kernel finishing with `atomicAdd`, and adding every element with `atomicAdd` was over 100x slower than either ([Shanmugavelu et al.](https://arxiv.org/html/2408.05148v3)). The "last block finishes" pattern is also a cheap way to satisfy Rule 1 without a grid barrier.
- **Gap.** In the GPU Krylov and adaptive-integration libraries this run looked at, none advertised reproducible iteration counts as a feature; reproducibility there depends on how each reduction inside is implemented. This is a gap in what was checked, not a survey.

## ***Trade-offs & Open Problems***
---
*Reproducible control flow is cheap for sums and norms and expensive for anything with tensor cores or load-balanced schedules inside the loop. Reproducible also does not mean right, and the trajectory amplifier means a single non-deterministic reduction anywhere in a loop undoes the rest.*

| Trade-off | Detail |
|---|---|
| **Coverage, not cost, is the hard part** | One atomic SpMV, one split-K GEMM or one grid-dependent load balance inside the loop breaks reproducibility of every later decision |
| **Portability costs more than run-to-run** | Binned sums at 20 to 30% on large reductions; tensor cores' internal rounding is not specified across GPU generations, so portable decisions after a tensor-core GEMM need either fixed hardware or a different kernel ([[Deterministic and Batch-Invariant Kernels]]) |
| **Reproducible is not correct** | A fixed-order sum takes the same wrong-side decision every time near the threshold. Only certified filters or exact arithmetic give the exact-arithmetic decision |
| **Certified filters need cheap, tight bounds** | Easy for sums and dot products; much harder for whole iterations, so filters stay a tool for one-shot decisions |
| **Per-instance control costs divergence** | Independent step sizes give batch invariance but uneven lanes and more complex kernels |
| **Chaotic dynamics** | In training and long simulations, small differences grow anyway, so reproducibility requires every step to be bitwise identical; there is no "nearly reproducible" |

Open problems:

- **Cheap portable segmented reductions.** Per-row and per-replicate decisions need GPU-to-GPU reproducibility at segment granularity, which CUB does not offer as of CCCL 3.5.
- **Reproducible load-balanced kernels.** Merge-path and Stream-K style splits depend on the grid; making their carry fix-ups order-independent without losing balance is open work ([[Persistent Kernels and Stream-K]]).
- **Decision-level testing.** Tools could log every data-dependent branch taken on a reduction (stopping iteration, accepted steps, routing choices) and diff them between runs, which localizes nondeterminism faster than diffing outputs. NVIDIA's row- and chunk-level fingerprinting of MoE routing maps is a step in this direction ([NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/)).
- **Error-aware stopping rules.** A stopping test could carry its own rounding bound and report "converged, certified" versus "converged within rounding", which no common library does.

## ***Resources***
---
*Primary sources first, then the measurements this note relies on.*

- [Reproducibility Strategies for Parallel Preconditioned Conjugate Gradient](https://riunet.upv.es/bitstream/10251/170081/1/IakymchukBarredaWiesenberger%20-%20Reproducibility%20strategies%20for%20parallel%20preconditioned%20Conjugate%20G....pdf): Iakymchuk et al., J. Computational and Applied Mathematics 371, 2020. Residual drift on 1 vs 48 processes, overheads.
- [Iakymchuk, Barreda, Graillat, Aliaga, Quintana-Ortí, arXiv 2005.07282](https://arxiv.org/abs/2005.07282): reproducible PCG on MPI + OpenMP tasks, under 37.7% overhead on 768 cores.
- [Shewchuk, Adaptive Precision Floating-Point Arithmetic and Fast Robust Geometric Predicates](https://www.cs.cmu.edu/~quake/robust.html): Discrete & Computational Geometry 18, 1997. The filter-then-exact pattern.
- [Shanmugavelu et al., Impacts of floating-point non-associativity on reproducibility for HPC and deep learning applications](https://arxiv.org/html/2408.05148v3): SC-W 2024 ([proceedings PDF](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400a170/555400a170.pdf)).
- [Dynamic Control Flow in CUDA Graphs with Conditional Nodes](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes): NVIDIA, May 2024, updated Feb 2025.
- [Determinism of NCCL Reductions](https://rocm.docs.amd.com/projects/rccl/en/develop/userguide/source/usage/determinism.html): same-plan repeatability and cross-rank identity.
- [MPI 5.0, Reduce](https://www.mpi-forum.org/docs/mpi-5.0/mpi50-report/node132.htm): the advice to implementors on reproducible reductions.
- [cuSOLVER deterministic results](https://docs.nvidia.com/cuda/cusolver/index.html): section 2.1.9 and `cusolverDnSetDeterministicMode`.
- [Megatron deterministic training](https://docs.nvidia.com/megatron/deterministic-training) and [Scale Bitwise-Deterministic Pretraining with NVIDIA Megatron-Core](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/): NVIDIA, Oct 2026.
- [torchode: A Parallel ODE Solver for PyTorch](https://arxiv.org/pdf/2210.12375): Lienen and Günnemann, 2022. Per-instance vs joint step control.
- [Diffrax step size controllers](https://docs.kidger.site/diffrax/api/stepsize_controller/): the scaled RMS error norm that step acceptance is based on.
- [PyTorch GradScaler source](https://docs.pytorch.org/2.2/_modules/torch/cuda/amp/grad_scaler.html): skips the optimizer step when infs or NaNs are found.
- [Controlling Floating-Point Determinism in NVIDIA CCCL](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl) and [CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html).
- [Defeating Nondeterminism in LLM Inference](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/): Thinking Machines, 2025.

## ***Related Notes***
---
*Where the building blocks and the affected algorithms live.*

- [[Reproducible Floating-Point Summation]] — Binned and exact sums that make decision inputs portable.
- [[Deterministic and Batch-Invariant Kernels]] — Run-to-run and batch-invariant kernels; argmax flips in LLM decoding.
- [[Parallel Reduction and Scan]] — Tree reductions, atomics and where order comes from.
- [[Segmented Reductions and Sorts on GPUs]] — Per-instance tests in one launch.
- [[Rounding-Error Analysis for GPU Kernels]] — The $\gamma_h$ bounds behind certified decisions.
- [[Krylov Solvers on GPUs]] — Stopping tests, breakdown checks and atomic dot products.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Refinement loops that stop on a residual.
- [[Recursive and Adaptive Algorithms on GPUs]] — Adaptive integration and mesh refinement decided by error estimates.
- [[VEGAS and Adaptive Monte Carlo Integration on GPUs]] — Adaptive grids driven by per-iteration variance estimates.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Stopping rules on error bars.
- [[Batched Small-Matrix Linear Algebra]] — Many small solves where rare flips become routine.
- [[Top-k and Sampling Kernels]] — Tie-breaking and reproducible selection.
- [[Speculative Decoding Kernels and Verification]] — Acceptance tests on probabilities.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Order-sensitive routing.
- [[Cooperative Groups]] — Grid-wide barriers for persistent loops.
- [[Forward Progress and Inter-Block Synchronization]] — Why disagreeing blocks hang.
- [[CUDA Memory Model and Atomics]] — Visibility of the decision flag.
- [[CUDA Graphs]] — WHILE and IF conditional nodes.
- [[GPU-Resident Control Loops]] — Loops decided on the device.
- [[Persistent Kernels and Stream-K]] — Persistent loops and grid-dependent splits.
- [[Warp Divergence and Warp-Level Primitives]] — The SIMT cost of per-instance control flow.
- [[Tensor-Parallel-Invariant Collectives]] — Keeping ranks' replicated values identical.
- [[Multi-GPU Communication - NVLink and NCCL]] — Collectives behind global decisions.
- [[Random Number Generation on GPUs]] — Seeding random decisions by logical position.
- [[Stochastic Rounding on GPUs]] — Random rounding as another source of divergent decisions.
- [[Dense QR and Eigensolvers on GPUs]] — cuSOLVER's deterministic mode.
- [[Correctness Checking for Generated Kernels]] — Tolerance-based tests and why they flake.
- [[Determinism in ML Compilers]] — Determinism at the compiler level (Compilers area).
- [[Deterministic Simulation Testing]] — Replaying whole systems deterministically (Distributed Systems area).
- [[Group-By Aggregation Kernels on GPUs]] — Determinism of float aggregates in hash and sort group-by.
- [[Certified Floating-Point Decisions on GPUs]] — Filters, error bounds and exact fallbacks for signs and threshold tests, and how GPUs split the fallback into its own kernel.
- [[Batched Adaptive ODE Solvers on GPUs]] — Joint, lockstep and per-thread batching of adaptive solvers, with their costs and batch invariance.
