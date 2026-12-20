---
tags:
  - gpu-programming
  - libraries
  - batched
  - batched-solvers
  - early-exit
  - masking
  - compaction
  - convergence
  - cudss
  - ginkgo
  - magma
  - newton
  - interior-point
aliases:
  - Per-System Stopping in Batched Solvers
  - Batched Solver Masks
  - Active-Set Compaction for Batched Solvers
  - cuDSS UBATCH_MASK
status: complete
sources:
  - https://docs.nvidia.com/cuda/cudss/latest/release_notes.html
  - https://docs.nvidia.com/cuda/cudss/latest/types.html
  - https://docs.nvidia.com/cuda/cudss/0.8.0/types.html
  - https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf
  - https://ginkgo-project.github.io/ginkgo-generated-documentation/doc/master/classgko_1_1batch_1_1solver_1_1BatchSolver.html
  - https://www.osti.gov/servlets/purl/2001799
  - https://arxiv.org/pdf/2601.17979
  - https://arxiv.org/pdf/2608.00959
  - https://arxiv.org/pdf/2611.24807
  - https://arxiv.org/pdf/2610.41021
  - https://arxiv.org/pdf/2611.39802
  - https://arxiv.org/pdf/2611.41845
  - https://arxiv.org/pdf/2609.15217
  - https://arxiv.org/html/2503.17405v2
  - https://netlib.org/utk/people/JackDongarra/PAPERS/on-the-development.pdf
  - https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where a Finished System Can Sit|Where a Finished System Can Sit]]
    - [[#The Lockstep Tax in One Formula|The Lockstep Tax in One Formula]]
    - [[#Who Decides When to Stop|Who Decides When to Stop]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Five Strategies|Five Strategies]]
    - [[#Masking a Library Call - cuDSS Uniform Batches|Masking a Library Call - cuDSS Uniform Batches]]
    - [[#Early Exit Inside a Kernel - One Block per System|Early Exit Inside a Kernel - One Block per System]]
    - [[#Compaction and Repacking|Compaction and Repacking]]
    - [[#Refill - Finished Systems Rejoin|Refill - Finished Systems Rejoin]]
    - [[#Where the Stop Test Runs|Where the Stop Test Runs]]
    - [[#Worked Example - What Each Strategy Wastes|Worked Example - What Each Strategy Wastes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A batched iterative solver (Newton, interior point, Krylov, Jacobi SVD, SCF) works on thousands of independent problems that finish after different numbers of iterations. If the batch keeps computing until the last one is done, most of the GPU's work goes to problems that are already solved. Masking, early exit, compaction and refill are the four ways to stop paying for finished problems, and each has a cost of its own.*

- **The tax.** Run everything until the slowest finishes and you do $B \cdot \max_j N_j$ units of work for $\sum_j N_j$ useful ones. In a toy batch of 1,024 problems with a heavy-tailed iteration count (median 20, max 257), that is **10.7%** useful work ([[#Worked Example - What Each Strategy Wastes|worked below]]).
- **It flips real results.** MCP.jl factors all $B$ instances on the GPU every round, "converged and failed ones included"; at 3,500 unknowns the GPU's 1.3× per-step lead with 1,024 active instances "inverts to an 8× disadvantage once only 32 remain active" ([Fridovich-Keil, arXiv Aug 2026](https://arxiv.org/pdf/2608.00959)).
- **Masking** keeps finished problems in place and skips their work. cuDSS uniform batches take a per-system mask (`CUDSS_DATA_UBATCH_MASK`, v0.8.0; reshaped in v1.0.0 to one `int` per system on the host); MAGMA's batch SVD masks converged matrices for up to 14% (GH200) and 18% (MI300A) on top of its other gains ([cuDSS types](https://docs.nvidia.com/cuda/cudss/latest/types.html), [Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
- **Early exit** at block granularity is free: with one thread block per system, a converged block just leaves and the SM takes the next one (Ginkgo's batched solvers, [Kashi et al., IPDPS 2022](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). At lane granularity it is not: a warp stays until its slowest lane is done ([[Warp Divergence and Warp-Level Primitives]]).
- **Compaction** packs the survivors into a smaller batch. It wins in the tail but costs data movement and, for libraries, new setup; MAGMA rejected it as likely "a slowdown rather than a performance gain", while xTBloom, B-IPC and the LP/QP hedging solver use it with thresholds such as "half of its value at the previous repack" ([xTBloom](https://arxiv.org/pdf/2611.24807), [B-IPC](https://arxiv.org/pdf/2611.39802), [hedging](https://arxiv.org/pdf/2611.41845)).
- **Refill** lets a finished slot take a *new* problem at the next round, so no one waits for anyone; B-IPC measured lockstep at 1.21 to 1.67× slower than refill ([B-IPC](https://arxiv.org/pdf/2611.39802)).
- **The rule of thumb (Dec 2026).** Make the stop test per system, always. Then pick: masking when iteration counts are tightly clustered, compaction or refill when they are heavy-tailed, and watch the fixed per-round cost, which is what dominates once few systems remain.

## ***The Problem***
---
*Batching turns many small problems into one big launch, which is the only way small problems fill a GPU. But iterative methods have data-dependent iteration counts, and a batch is only as fast as its slowest member unless something removes the finished ones.*

Where batched iterative solvers show up, and how uneven they are:

| Workload | One problem | What varies | Spread reported | Source |
|---|---|---|---|---|
| Game-theoretic trajectory planning, random QPs (MCP.jl) | Interior-point Newton on a mixed complementarity problem | Outer rounds to converge, some fail | "a real solve spends most of its steps with a small group of active instances" | [MCP.jl](https://arxiv.org/pdf/2608.00959) |
| Semi-empirical quantum chemistry (xTBloom) | SCF on one molecule | SCC iterations | Up to 95 iterations in a diagnostic run; a "long SCC tail" | [xTBloom](https://arxiv.org/pdf/2611.24807) |
| Robot contact simulation (B-IPC) | Newton + PCG + line search per environment | Newton rounds, PCG iterations, backtracking | A scene-wide Newton test needed 3.1× to 8.4× the per-environment count | [B-IPC](https://arxiv.org/pdf/2611.39802) |
| Batched Jacobi SVD (MAGMA) | One small matrix | Sweeps to orthogonality | Not reported per batch | [Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979) |
| Fusion collision operator (XGC) | Sparse BiCGSTAB per mesh node | Krylov iterations | Electrons need about 35 from a zero guess, ions far fewer | [Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf) |
| Constitutive laws in solid mechanics | Newton per integration point | Newton iterations | Very tight: "2.1 iterations on average, 3 at most" | [Chenaille et al.](https://arxiv.org/pdf/2609.15217) |
| ODE ensembles | One trajectory | Accepted and rejected steps | Covered in [[Batched Adaptive ODE Solvers on GPUs]] | — |

What goes wrong with a plain lockstep batch:

- **Wasted arithmetic.** Converged problems keep being factored, multiplied and updated. In the MAGMA SVD baseline, converged matrices keep getting sweeps whose Gram matrices are already diagonal, so their eigensolver returns identity rotations ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
- **A long, thin tail.** Near the end only a handful of problems are active but every round still pays a full kernel launch, a reduction and often a host check. That fixed cost is why the CPU, which pays per active instance, overtook the GPU in MCP.jl ([MCP.jl](https://arxiv.org/pdf/2608.00959)).
- **Wrong answers, not just slow ones.** A single batch-wide residual test "can either oversolve easy environments or accept unconverged hard ones" ([B-IPC](https://arxiv.org/pdf/2611.39802)). Continuing to update a converged system can also underflow; Kokkos Kernels' batched GMRES stops updating converged systems "to avoid underflow" ([Liegeois et al., SIAM PP 2022](https://www.osti.gov/servlets/purl/2001799)).
- **Failures poison the batch.** One non-converging member keeps the loop alive until the iteration cap unless it is marked failed and removed.

## ***Foundations***
---
*Three ideas carry the rest of the note: the granularity at which a finished problem can actually stop consuming hardware, a one-line cost model for lockstep waste, and the difference between a per-system and a batch-wide stopping test.*

### Where a Finished System Can Sit

How much a finished problem still costs depends on what unit of hardware it is mapped to:

| Mapping | Finished problem... | Cost after it finishes | Typical code |
|---|---|---|---|
| **One lane (thread) per problem** | Is masked off inside its warp | The warp issues until its slowest lane is done; the lane's slot is idle | Per-thread ODE and Newton kernels, [[Batched Adaptive ODE Solvers on GPUs]] |
| **Several problems per team or warp** | Shares loops with its neighbours | Runs until the team's slowest member converges | Kokkos Kernels batched Krylov with $m$ systems per team, [[Kokkos Hierarchical Parallelism for Batched Solvers]] |
| **One thread block per problem** | Its block returns | Nothing: the SM schedules the next block | Ginkgo batched solvers, [[Block-per-Cell Implicit Integrators on GPUs]] |
| **One slot in a host-driven batch call** | Stays in the arrays the library processes | Full cost every round unless the library takes a mask | cuDSS, MAGMA, cuBLAS batched routines in a host Newton loop |

The finer the mapping, the more it costs to leave early. A thread block is the natural unit of early exit on a GPU because blocks are scheduled independently; lanes are not ([[Warp Divergence and Warp-Level Primitives]], [[CUDA Programming Model]]).

### The Lockstep Tax in One Formula

Let problem $j$ need $N_j$ iterations, $B$ problems in the batch, and let each round cost a fixed overhead $c_0$ (launch, reductions, host check) plus $c_1$ per problem processed.

$$
T_{\text{lockstep}} = R\,(c_0 + c_1 B), \qquad R = \max_j N_j
$$

$$
T_{\text{ideal masked}} = R\,c_0 + c_1 \sum_j N_j, \qquad \eta = \frac{\sum_j N_j}{B \cdot \max_j N_j}
$$

*In words: lockstep pays every problem for as many rounds as the slowest one needs; an ideal mask pays each problem only for its own rounds, but still pays the per-round overhead for every round until the last problem finishes. The efficiency $\eta$ is the share of lockstep work that was useful.*

Example with real numbers from the toy batch below: $B = 1024$, $\sum N_j = 28{,}221$, $\max N_j = 257$, so $\eta = 28{,}221 / (1024 \times 257) = 28{,}221 / 263{,}168 = 10.7\%$. Nine of every ten problem-rounds were spent on problems that had already stopped.

The overhead term is why masking alone does not rescue a heavy tail. In that toy batch, 166 of the 257 rounds have 32 or fewer active problems. If $c_0$ costs as much as processing 64 problems, an ideal mask still spends about 26% of its time in those near-empty rounds, mostly on overhead. A CPU that loops only over active problems has no such floor, which is the MCP.jl result in miniature.

At lane granularity, replace $\max_j N_j$ by the maximum within each warp:

$$
W_{\text{lanes}} = \sum_{w} 32 \cdot \max_{j \in w} N_j
$$

Random placement makes almost every warp contain one slow problem, so this is close to the lockstep cost (24.5% efficient in the toy batch); sorting problems by cost first gets it to 83%, but needs to know costs in advance ([[Persistent Work-Queue Kernels for Uneven Independent Problems]] measures how good a cost proxy has to be).

### Who Decides When to Stop

Two separate decisions hide inside "early exit":

1. **The stopping test.** Per system (each problem checks its own residual against its own tolerance) or batch-wide (one norm over everything). Per-system tests are what make results independent of what else is in the batch. Ginkgo states its design as each system "monitored individually allowing independent termination and logging for each linear system in the batch", using a relative reduction factor and an absolute threshold ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). B-IPC found that swapping per-environment Newton termination for a scene-wide test cut throughput to 0.145×, 0.040× and even 0.0063× of its default on three benchmarks ([B-IPC](https://arxiv.org/pdf/2611.39802)).
2. **What happens to a finished system.** It can keep running (wasted work, but simplest), be masked, be removed by compaction, or be replaced by new work. This is the scheduling decision, and it is where the strategies below differ.

A per-system test with lockstep scheduling is still correct, just slow. A batch-wide test is wrong in both directions no matter how it is scheduled. See [[Deterministic Control Flow from Floating-Point Reductions]] for why the test itself must also be computed in a fixed order.

## ***How We Got Here***
---
*Masking started as a detail inside batched dense kernels, became a design principle for batched sparse iterative solvers around 2022, and in 2026 reached vendor libraries and a wave of application papers that measured exactly how much lockstep costs.*

```mermaid
timeline
    title Per-system stopping in batched GPU solvers
    2016 : MAGMA variable-size batched Cholesky - early termination for idle blocks
    2022 : Ginkgo batched Krylov - one block per system, independent termination
         : Kokkos Kernels batched GMRES stops updating converged systems
    2024 : CUDA 12.4 conditional WHILE nodes - convergence loops inside a graph
    2025 : Dance et al. - cost of vmapped while-loops in lockstep
    2026 : cuDSS 0.8 uniform-batch bitmask, 1.0 per-system int mask
         : MAGMA batch SVD masks converged matrices
         : MCP.jl, xTBloom, CuPIQP, B-IPC, LP/QP hedging measure the tax
```

| Year | Step | Source |
|---|---|---|
| 2016 | Variable-size batched Cholesky sizes every kernel for the largest matrix and lets idle blocks terminate early; "up to 3x faster" than padding | [Abdelfattah et al., IPDPSW 2016](https://netlib.org/utk/people/JackDongarra/PAPERS/on-the-development.pdf) |
| 2022 | Ginkgo's batched BiCGSTAB for XGC: "Forcing all the systems to iterate until the 'worst' system has converged in a SIMD fashion is inefficient"; one thread block per system, per-system stopping and logging | [Kashi et al., IPDPS 2022](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf) |
| 2022 | Kokkos Kernels batched GMRES iterates while any system is unconverged and stops updating converged ones | [Liegeois et al.](https://www.osti.gov/servlets/purl/2001799) |
| 2024 | CUDA 12.4 conditional nodes: a WHILE node whose condition a kernel sets on the GPU, so a convergence loop needs no host round trip | [NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| 2025 | Dance et al. show that `jax.vmap` of a while-loop "will execute the body of this loop for all chains until all termination conditions are met", and desynchronize it with a state-machine rewrite | [Dance et al.](https://arxiv.org/html/2503.17405v2) |
| 2026 | cuDSS 0.8.0 adds "selectively processing matrices within a uniform batch via CUDSS_DATA_UBATCH_MASK" (a 64-bit host bitmask); 1.0.0 makes solves honour it and redefines it as one `int` per system | [cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html) |
| 2026 | MAGMA's batch SVD (MAGMA 2.10) masks matrices whose inner eigensolver converged after one sweep; compaction considered and rejected | [Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979) |
| Aug-Dec 2026 | Application papers measure the tax: MCP.jl (GPU loses in the tail), constitutive laws (light tails make it cheap), CuPIQP (device-side flags, graph loop), xTBloom (masking plus selective compaction), B-IPC (refill), LP/QP hedging (repack at halving) | Sources in [[#Where It Is Now|Where It Is Now]] |

## ***How It Works***
---
*There are five things a batched solver can do with a problem that has finished. Each one moves the waste somewhere else: into idle lanes, into fixed per-round overhead, into data movement, or into scheduling complexity.*

### Five Strategies

| Strategy | What happens to a finished problem | Waste that remains | Who uses it |
|---|---|---|---|
| **Run all** | Keeps being computed (results often frozen or discarded) | All of it: $B \cdot \max N_j$ | MCP.jl's GPU path, batched constitutive laws, cuDSS without a mask |
| **Mask** | Stays in place; its work is skipped | Idle slots at lane or warp granularity; per-round overhead until the last finishes | cuDSS `UBATCH_MASK`, MAGMA batch SVD, CuPIQP, xTBloom's default path |
| **Early exit (block)** | Its thread block returns | Only the tail of the kernel (SMs idle while the last blocks run) | Ginkgo batched solvers, block-per-cell integrators |
| **Compact / repack** | Removed; survivors packed into a smaller batch | The repack itself (scan + gather), new library setup if the batch size is baked in | xTBloom (small closed-shell), B-IPC's PCG, LP/QP hedging |
| **Refill** | Its slot takes the next problem from a queue | Queue management; harder to share structure across a round | B-IPC Newton rounds, [[Persistent Work-Queue Kernels for Uneven Independent Problems]] |

### Masking a Library Call - cuDSS Uniform Batches

cuDSS's uniform batch stores $B$ matrices with one sparsity pattern back to back ([[Batched Sparse Direct Solvers on GPUs]]). Two knobs select a subset:

- `CUDSS_CONFIG_UBATCH_INDEX`: "-1 or a 0-based index of matrix in a uniform batch which will be processed during factorization or solve phase" — one system at a time ([cuDSS types](https://docs.nvidia.com/cuda/cudss/latest/types.html)).
- `CUDSS_DATA_UBATCH_MASK`: in cuDSS 0.8.0 an `int64_t` host value, "A bitmask specifying the subset of problems to be factorized or solved", one bit per matrix ([0.8.0 types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)). In 1.0.0 it is "An array specifying the subset of problems to be processed in the uniform batch case, at factorization and at solve alike", holding "one `int` per problem", where "a non-zero element includes the problem" ([latest types](https://docs.nvidia.com/cuda/cudss/latest/types.html)). As a single 64-bit value the old mask could name at most 64 systems; the array form has no such ceiling.

The 1.0.0 rules that shape a Newton loop, from the same page and the [release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html):

- The mask "must be set before analysis or the first factorization", because its device storage is allocated then; adding one after an unmasked factorization is not supported.
- Excluded systems keep their previous factors; uniform-batch solves "now honor" the mask, "leaving unselected solution entries unchanged".
- Masks accumulate across factorizations since analysis, so you can factor in chunks and solve once; solving a never-factored system returns `CUDSS_STATUS_NOT_SUPPORTED`.
- It lives in **host** memory and is not supported for non-uniform batches, hybrid modes, multi-GPU modes or the BTF/COLAMD reordering.

A sketch of a masked batched Newton loop (error handling and assembly omitted):

```cpp
std::vector<int> active(B, 1);                                     // 1 = still iterating
cudssDataSet(handle, data, CUDSS_DATA_UBATCH_MASK,
             active.data(), B * sizeof(int));                      // before analysis
cudssExecute(handle, CUDSS_PHASE_ANALYSIS, cfg, data, A, dx, r);
for (int it = 0; it < max_it && n_active > 0; ++it) {
  assemble<<<grid, block, 0, s>>>(A_vals, r, x, d_active);         // skip inactive systems
  cudssDataSet(handle, data, CUDSS_DATA_UBATCH_MASK,
               active.data(), B * sizeof(int));
  cudssExecute(handle, CUDSS_PHASE_REFACTORIZATION, cfg, data, A, dx, r);
  cudssExecute(handle, CUDSS_PHASE_SOLVE, cfg, data, A, dx, r);
  update_and_test<<<grid, block, 0, s>>>(x, dx, r, tol, d_active, d_n_active);
  cudaMemcpyAsync(active.data(), d_active, B * sizeof(int), cudaMemcpyDeviceToHost, s);
  cudaMemcpyAsync(&n_active, d_n_active, sizeof(int), cudaMemcpyDeviceToHost, s);
  cudaStreamSynchronize(s);                                        // host needs the mask
}
```

Line by line:

- **`active(B, 1)` and the first `cudssDataSet`** register a mask before analysis, as 1.0.0 requires; all ones means "everyone".
- **`ANALYSIS` once** does the ordering and symbolic factorization for the shared pattern. Changing the batch size would mean redoing this, which is why masking, not shrinking the batch, is the natural fit for cuDSS.
- **`assemble`** writes new Jacobian values and residuals; it reads the device copy of the flags so finished systems are left alone.
- **Second `cudssDataSet`** updates which systems the next factorization and solve touch.
- **`REFACTORIZATION` and `SOLVE`** reuse the symbolic analysis; unselected systems keep old factors and their `dx` entries are left unchanged.
- **`update_and_test`** applies the Newton step and runs a *per-system* convergence test, clearing `d_active[j]` and counting survivors.
- **The two copies and the sync** exist because the mask lives on the host. That is one device-to-host round trip per Newton iteration, the same per-round overhead $c_0$ that dominates the tail. CuPIQP notes that its sparse backend needs a host-side continuation check between iterations because of cuDSS limitations, while its dense path keeps the loop on the device ([CuPIQP](https://arxiv.org/pdf/2610.41021)).

What the mask does *not* tell you is how much faster a masked factorization is than a full one; NVIDIA's notes give no numbers, and none of the 2026 application papers above report using it. MCP.jl, which would benefit most, says only that there is "no per-instance skip inside a batched factorization" and proposes compacting active instances before each cuDSS call as future work ([MCP.jl](https://arxiv.org/pdf/2608.00959)).

### Early Exit Inside a Kernel - One Block per System

When the whole solver runs inside one kernel with a block per system, early exit is a `break`:

```cuda
__global__ void batched_cg(const Csr* A, const double* b, double* x,
                           int* iters, double tol, int max_it) {
  const int sys = blockIdx.x;                 // one system per block
  // ... load b, init r = b - A x, p = r into shared memory ...
  double rr = block_dot(r, r);                // same value in every thread
  const double stop = tol * tol * block_dot(b, b);
  int it = 0;
  for (; it < max_it && rr > stop; ++it) {    // per-system test, uniform in the block
    block_spmv(A[sys], p, Ap);
    double alpha = rr / block_dot(p, Ap);
    block_axpy(alpha, p, x);  block_axpy(-alpha, Ap, r);
    double rr_new = block_dot(r, r);
    block_xpay(r, rr_new / rr, p);            // p = r + beta p
    rr = rr_new;
  }
  if (threadIdx.x == 0) iters[sys] = it;      // per-system log
}
```

- **`sys = blockIdx.x`**: each block owns one system; blocks never talk to each other ([[Forward Progress and Inter-Block Synchronization]]).
- **`block_dot` returns the same value in every thread** (a block reduction plus broadcast, [[Parallel Reduction and Scan]]), so the loop condition is *uniform* within the block and the whole block leaves together. No divergence, no masking.
- **`rr > stop`** is the per-system relative test. A converged block exits; its SM slot goes to a waiting block at once.
- **`iters[sys]`** is the per-system log; Ginkgo's batch logger records each system's iteration count and residual norm in the same spirit ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)).

The remaining waste is the **kernel tail**: once fewer blocks remain than the GPU can hold, SMs sit idle until the slowest system finishes. With many more systems than resident blocks, early finishers are replaced and the tail is short; with a batch about the size of the GPU, the tail is the whole cost of the slowest system. Ordering hardest-first or a [[Persistent Work-Queue Kernels for Uneven Independent Problems|work queue]] trims it.

Packing several systems into one block or team (to fill threads when systems are tiny) brings lockstep back inside the block: Kokkos Kernels' $m$-systems-per-team Krylov runs each team until its slowest member converges ([[Kokkos Hierarchical Parallelism for Batched Solvers]]).

### Compaction and Repacking

Compaction moves the survivors to the front so later rounds process a dense, smaller batch:

```cpp
// d_ids[i]: original index of the system in packed slot i; d_flag[i] = 1 if still active
cub::DeviceSelect::Flagged(d_tmp, tmp_bytes, d_ids, d_flag, d_ids_out, d_n_out, n_packed, s);
gather_state<<<...>>>(d_ids_out, d_n_out, state_in, state_out);  // move per-system state
```

- **`DeviceSelect::Flagged`** is a stream compaction: a prefix sum over the flags gives each survivor its new slot ([[Parallel Reduction and Scan]]). Its cost is linear in the *current* packed size.
- **`gather_state`** moves each survivor's iterate, residual, history and matrix values. This is the real cost: for a Newton system it can be the whole Jacobian.
- **`d_ids_out`** keeps the map back to original indices, so results land where the caller expects.

The policy question is *when* to repack. Published rules from 2026:

| Solver | Trigger | Notes |
|---|---|---|
| LP/QP hedging (Baicev et al.) | "once the number of unconverged instances has fallen to half of its value at the previous repack" | Freed columns are reused as extra algorithm variants for the remaining instances ([hedging](https://arxiv.org/pdf/2611.41845)) |
| B-IPC PCG | Batches of at least 256, "once at most max(64, B/4) are still active" | Applied to the inner PCG only; Newton rounds use refill ([B-IPC](https://arxiv.org/pdf/2611.39802)) |
| xTBloom | Only "eligible closed-shell batches with small AO dimensions" | Larger batches mask instead and run "until its last active member finishes SCC" ([xTBloom](https://arxiv.org/pdf/2611.24807)) |
| MAGMA batch SVD | Never | Compaction "could introduce an overhead that yields a slowdown rather than a performance gain" ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)) |

The halving rule has a neat property: the number of repacks is about $\log_2 B$ (10 for $B = 1024$), and between repacks at least half the processed slots are useful, so efficiency never drops below 50% *per round* while there are enough survivors. It does nothing for the fixed per-round overhead, which still dominates the last few rounds.

xTBloom also shows that smaller is not always faster: at $B = 32$ dispatching only active members helped (time ratios 1.29 with half active, 1.53 with a quarter active), but at $B = 128$ and $B = 1$ the ratios were 0.95 and 0.96, i.e. slightly slower than the fixed-capacity CUDA Graph ([xTBloom](https://arxiv.org/pdf/2611.24807)). A fixed-shape batch can be captured once in a [[CUDA Graphs|CUDA graph]]; a shrinking one cannot without re-capture or graph updates.

### Refill - Finished Systems Rejoin

Masking and compaction still share a *common step boundary*: the next outer step (time step, frame, outer iteration) starts when the whole batch is done. B-IPC's point is that "Merely masking converged environments would still impose a common step boundary: every environment would wait for the slowest one." Instead, "a finished environment rejoins the batch at the next Newton round", starting its *next* time step while others are still solving the current one ([B-IPC](https://arxiv.org/pdf/2611.39802)).

- **What it bought:** the lockstep path was 1.21 to 1.67× slower than refill, and forcing a lockstep barrier into the same kernel cost 1.22×, 1.72× and 1.27× on three benchmarks.
- **What it costs:** each round now mixes problems at different stages, so shared work (one pooled collision-detection pass, one structure-shared matrix pattern) must tolerate that. B-IPC still has barriers inside a round: "PCG must finish the slowest active linear solve before CCD proceeds, and line search waits for environments that backtrack."
- **When it applies:** only when there is *more work behind each slot* (more time steps, more queued problems). A one-shot batch of independent solves has nothing to refill with; then the choice is between mask, early exit and compaction.

The thread-level version of refill (lanes grabbing new problems with a warp-aggregated atomic) is in [[Persistent Work-Queue Kernels for Uneven Independent Problems]]; the compiler-level version for `vmap`ped loops is Dance et al.'s state-machine rewrite ([Dance et al.](https://arxiv.org/html/2503.17405v2), planned note [[Desynchronizing vmapped While-Loops]]).

### Where the Stop Test Runs

Every round needs "is anyone still active?" Where that answer is computed sets the floor $c_0$:

```mermaid
flowchart LR
    subgraph H["Host-driven loop"]
        H1["Launch round kernels"] --> H2["Per-system test on GPU"] --> H3["Copy flag or mask to host<br/>(sync)"] --> H4{"Any active?"}
        H4 -- yes --> H1
    end
    subgraph D["Device-driven loop"]
        D1["Round kernels"] --> D2["Per-system test,<br/>reduce flags to one word"] --> D3{"WHILE node<br/>reads the word"}
        D3 -- yes --> D1
    end
```

- **Host-driven.** Simple, works with any library, but each round costs a device-to-host copy and synchronization. The batched constitutive-law solver "pays a host-device synchronization per iteration for the global convergence flag check" ([Chenaille et al.](https://arxiv.org/pdf/2609.15217)); cuDSS's host-side mask forces the same.
- **Device-driven.** CuPIQP keeps a device flag $a_j$ per problem, reduces them on the device into one flag, and captures an iteration once in a graph whose conditional node decides whether to continue; the loop ends "when this flag is false, or the prescribed iteration limit is reached" ([CuPIQP](https://arxiv.org/pdf/2610.41021)). See [[CUDA Graphs]] and [[GPU-Resident Control Loops]].
- **Inside the kernel.** Block-per-system solvers have no round boundary at all; each block tests itself ([[#Early Exit Inside a Kernel - One Block per System]]).

### Worked Example - What Each Strategy Wastes

*A toy simulation, not a benchmark: it counts problem-rounds processed, so it shows the shape of the waste, not real timings.* $B = 1024$ problems. Two iteration-count distributions: a light tail like a Newton solve ($2 + \text{Poisson}(1.5)$: mean 3.5, max 9) and a heavy tail (lognormal, median 20, 90th percentile 55, max 257). Strategies: lockstep; lanes masked with problems in random order; lanes masked with problems sorted by true cost (an oracle); repack at halving; perfect (only useful work).

| Strategy | Light tail: processed | Light tail: efficiency | Heavy tail: processed | Heavy tail: efficiency |
|---|---|---|---|---|
| Lockstep (run all) | 9,216 | 39.3% | 263,168 | **10.7%** |
| Masked lanes, random order | 6,816 | 53.2% | 115,008 | 24.5% |
| Masked lanes, sorted (oracle) | 3,776 | 96.0% | 33,824 | 83.4% |
| Repack at halving | 3,839 | 94.5% | 36,622 | 77.1% |
| Perfect | 3,626 | 100% | 28,221 | 100% |

How the heavy-tailed batch drains:

```mermaid
xychart-beta
    title "Active problems per round (heavy tail, B = 1024)"
    x-axis "Round" [1, 10, 20, 30, 40, 60, 80, 100, 120, 160, 200, 257]
    y-axis "Active problems" 0 --> 1100
    line [1024, 837, 530, 317, 205, 89, 45, 25, 12, 6, 2, 1]
```

Reading it:

- **Light tails make lockstep tolerable** (39% here; the constitutive-law benchmark with at most 3 iterations is even tighter), which is why Chenaille et al. call the waste acceptable for "light-tailed" distributions and CuPIQP saw "tightly clustered iteration counts" ([Chenaille et al.](https://arxiv.org/pdf/2609.15217), [CuPIQP](https://arxiv.org/pdf/2610.41021)).
- **Heavy tails make lockstep hopeless** (11%), and lane masking alone recovers little (25%) because a random warp of 32 almost always holds one slow problem.
- **Repacking at halving gets within 30% of perfect without knowing costs in advance**, using 9 repacks. Sorting does slightly better but needs an oracle.
- **The tail is long and thin**: after round 80 fewer than 45 problems remain, yet 177 more rounds follow. With a per-round overhead equal to processing 64 problems, the total time model gives lockstep 279,616, repack 53,070 and an ideal mask 44,669 units; even the ideal mask spends about a quarter of its time in rounds with at most 32 active problems. That is the regime where a CPU, or handing the stragglers to a different solver, wins.

## ***Where It Is Now***
---
*As of December 2026: one vendor sparse library has a per-system mask, MAGMA masks inside its own batch SVD, Ginkgo and Kokkos stop systems individually inside their kernels, and most application papers still build their own active sets because the libraries they call do not.*

- **cuDSS 1.0.0.** The uniform-batch mask is now one `int` per system, honoured at both factorization and solve, accumulating across factorizations, host-resident, uniform batches only ([cuDSS types](https://docs.nvidia.com/cuda/cudss/latest/types.html), [release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)). 1.0.0 also fixed the mask "modifying factors of unselected systems" and wrong results when `UBATCH_INDEX` changed between factorization and solve, so masked results from 0.8.x deserve a recheck.
- **Ginkgo.** Its batched Krylov solvers run one block per system with per-system stopping; tolerance, tolerance type and maximum iterations are solver-level settings applied to each system ([Ginkgo BatchSolver docs](https://ginkgo-project.github.io/ginkgo-generated-documentation/doc/master/classgko_1_1batch_1_1solver_1_1BatchSolver.html), [Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). SUNDIALS uses them for batched implicit integration ([[Block-per-Cell Implicit Integrators on GPUs]]).
- **MAGMA.** The batch SVD masks converged matrices in its own eigensolver and update kernels, but "Existing batch BLAS interfaces do not support masks", so the vendor Gram-matrix GEMMs still run for every matrix ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979), [[Batched Eigenvalue and SVD Solvers on GPUs]]).
- **Batched optimization.** MCP.jl's GPU path factors everything every round and loses end-to-end on trajectory games (8.0 s vs 4.1 s at $T = 30$), while winning up to 1.8× on random QPs at $B = 4096$ ([MCP.jl](https://arxiv.org/pdf/2608.00959)). CuPIQP freezes finished instances and keeps the loop on the GPU ([CuPIQP](https://arxiv.org/pdf/2610.41021)). The LP/QP hedging solver repacks at halving and reuses freed columns for extra variants ([hedging, Dec 2026](https://arxiv.org/pdf/2611.41845)). [[Batched Interior-Point Methods on GPUs]] covers the solvers themselves.
- **Chemistry and physics.** xTBloom keeps a separate "electronic state, mixing history, iteration count, and termination state for each system", masks by default, compacts small closed-shell batches, and returns NaN with a per-system status for SCF failures so healthy members keep their results ([xTBloom](https://arxiv.org/pdf/2611.24807)). B-IPC makes every Newton, line-search and PCG decision per environment and uses refill ([B-IPC](https://arxiv.org/pdf/2611.39802)).
- **Not yet anywhere:** a mask argument in cuBLAS or cuSOLVER batched routines, a mask for cuDSS non-uniform batches, or a library that compacts for you.

## ***Trade-offs & Open Problems***
---
*Each strategy trades lockstep waste for another cost. The right one depends on how spread out the iteration counts are, how big each problem's state is, and whether a library sits in the loop.*

| Choice | Gains | Costs |
|---|---|---|
| Run all | Fixed shapes, one CUDA graph, no bookkeeping | $1/\eta$ more work; tail rounds at full cost |
| Mask (library) | No data movement; factors and shapes stay put | Lane/warp-level slots stay idle; per-round overhead remains; host round trip for cuDSS's mask |
| Early exit (block per system) | Free exit; no masks needed | Needs a whole solver in one kernel; low occupancy for big systems; kernel tail |
| Compact | Dense rounds; GPU stays busy | Gather of per-system state; library re-setup if batch size is fixed at analysis; breaks graph capture |
| Refill | No common step boundary at all | Only with more work queued; mixes stages in a round; more complex scheduling |
| Per-system stop test | Results independent of batch-mates; no oversolving | Per-system norms and flags; must be computed in a fixed order to be reproducible |

Open problems:

- **No mask in batched BLAS and LAPACK interfaces.** Vendor batched routines take none, and MAGMA notes this is why part of its SVD cannot be masked ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979), [[Batched Small-Matrix Linear Algebra]]).
- **What a mask saves inside cuDSS is unmeasured.** No public benchmark yet shows masked vs full refactorization time against the active fraction.
- **When to compact is tuned by hand.** "Half since last repack", "max(64, B/4)", "small AO dimensions only" and "never" are all in use; none is derived from a cost model of gather vs saved work.
- **The thin tail.** Even ideal masking pays per-round overhead for every straggler. Handing the last few problems to the CPU, or to a slower but more robust solver, is a natural hybrid that no library offers.
- **Determinism.** Masking and block-per-system early exit leave each system's arithmetic unchanged. Compaction can change results if systems share blocks or reductions after repacking; keep per-system reductions in a fixed order ([[Deterministic and Batch-Invariant Kernels]]).
- **Failure handling.** Iteration caps, stall detection (MCP.jl marks an instance failed after "a maximum number (e.g., 5) of consecutive outer iterations" without progress), and per-system status codes are reinvented in every code.

## ***Resources***
---
*Library documentation first, then the 2022 design papers, then the 2026 application papers that measured the tax.*

- [cuDSS data types (latest, 1.0.0)](https://docs.nvidia.com/cuda/cudss/latest/types.html) and [(0.8.0)](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html): `UBATCH_SIZE`, `UBATCH_INDEX`, `UBATCH_MASK` and their rules.
- [cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html): mask added in 0.8.0, reworked and fixed in 1.0.0.
- Kashi, Nayak, Kulkarni, Scheinberg, Lin, Anzt, [Batched sparse iterative solvers on GPU for the collision operator for fusion plasma simulations](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf), IPDPS 2022: the Ginkgo design with per-system stopping.
- [Ginkgo BatchSolver API](https://ginkgo-project.github.io/ginkgo-generated-documentation/doc/master/classgko_1_1batch_1_1solver_1_1BatchSolver.html): tolerance, tolerance type, iteration cap.
- Liegeois, Rajamanickam, Berger-Vergiat, [Kokkos Kernels batched sparse solvers, SIAM PP 2022](https://www.osti.gov/servlets/purl/2001799).
- Abdelfattah, Fasi, [An Efficient Batch Solver for the Singular Value Decomposition on GPUs](https://arxiv.org/pdf/2601.17979), 2026: masking vs compaction in MAGMA.
- Fridovich-Keil, [MixedComplementarityProblems.jl](https://arxiv.org/pdf/2608.00959), Aug 2026: the active-set penalty on GPU vs CPU.
- Lu, Xu, Zhu, Gu, Zeng, [xTBloom: GPU Batching for High-Throughput GFN-xTB Calculations](https://arxiv.org/pdf/2611.24807), 2026: masking, selective compaction, per-system failure status.
- Song, Schwan, Chen, Jiang, Jones, [CuPIQP](https://arxiv.org/pdf/2610.41021), 2026: device-resident activity flags and a graph-captured loop.
- Luo et al., [Sharing Structure, Not Decisions: Batched Incremental Potential Contact](https://arxiv.org/pdf/2611.39802), 2026: per-environment decisions, refill, compaction thresholds, measured lockstep costs.
- Baicev, Park, McInerney, Stellato, [GPU-Accelerated Algorithm Hedging for Linear and Quadratic Programming](https://arxiv.org/pdf/2611.41845), Dec 2026: repack at halving.
- Chenaille, Cuteri, Prat, Latu, Helfer, [Accelerating the Solving of Many Tiny General Linear Systems on GPUs](https://arxiv.org/pdf/2609.15217), Sep 2026: when lockstep is acceptable.
- Dance et al., [Efficiently Vectorized MCMC on Modern Accelerators](https://arxiv.org/html/2503.17405v2), ICML 2025: the vmap while-loop cost and its rewrite.
- Abdelfattah, Haidar, Tomov, Dongarra, [variable-size batched computation](https://netlib.org/utk/people/JackDongarra/PAPERS/on-the-development.pdf), IPDPSW 2016.
- NVIDIA, [Dynamic Control Flow in CUDA Graphs with Conditional Nodes](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes).

## ***Related Notes***
---
*The batched solvers that need per-system stopping, the kernel patterns that implement it, and the planned notes that build on it.*

- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform and non-uniform batches; where the mask lives.
- [[Krylov Solvers on GPUs]] — CG, GMRES, BiCGSTAB, and Ginkgo's batched versions.
- [[Batched Small-Matrix Linear Algebra]] — Batched dense routines, which have no masks.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — MAGMA's masked batch Jacobi SVD.
- [[Batched Adaptive ODE Solvers on GPUs]] — Joint, lockstep and per-thread ODE batches.
- [[Batched Stiff Chemistry Integration on GPUs]] — Lockstep CVODE batches and the stiffest-cell problem.
- [[Block-per-Cell Implicit Integrators on GPUs]] — One block per system: early exit by design.
- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — Several systems per team, and why they wait for each other.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Refill, compaction and cost proxies at thread and block level.
- [[Warp Divergence and Warp-Level Primitives]] — Why masked lanes still cost a warp's time.
- [[Parallel Reduction and Scan]] — Block reductions for the stop test; scans for compaction.
- [[CUDA Graphs]] — Conditional WHILE nodes for device-side convergence loops.
- [[GPU-Resident Control Loops]] — Keeping the iteration loop on the GPU.
- [[Kernel Launch Internals and Launch Overhead]] — The fixed per-round cost that dominates the tail.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Stop tests that change with reduction order.
- [[Deterministic and Batch-Invariant Kernels]] — Keeping results independent of batch-mates.
- [[Forward Progress and Inter-Block Synchronization]] — Why blocks can exit but not wait on each other.
- [[Desynchronizing vmapped While-Loops]] — Compiler rewrites of lockstep loops (planned).
- [[Batched Interior-Point Methods on GPUs]] — Batched KKT solves with per-instance convergence.
- [[GPU Power-Flow Solvers]] — Batched Newton-Raphson on power grids; gpusim2grid's fixed iteration count.
- [[Batched Continuous Collision Detection on GPUs]] — Time-of-impact root finders, another batched loop with uneven iteration counts.
- [[Bracketed TOI Root Finders on GPUs]] — Bracketed finders that cap the iteration tail and stop at a safe lower bound.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — MuJoCo Warp's WHILE node over a count of unsolved worlds, and OGC's re-detection counter as an IF node.
