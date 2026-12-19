---
tags:
  - gpu-programming
  - libraries
  - sparse
  - direct-solvers
  - batched
  - sparse-lu
  - refactorization
  - cudss
  - power-flow
  - chemical-kinetics
aliases:
  - Batched Sparse LU
  - Batched Sparse Factorization
  - cuDSS Uniform Batch
  - Sparse Refactorization on GPUs
  - Many Small Sparse Systems
status: complete
sources:
  - https://docs.nvidia.com/cuda/cudss/latest/release_notes.html
  - https://docs.nvidia.com/cuda/cudss/0.8.0/types.html
  - https://docs.nvidia.com/cuda/cudss/1.0.0/advanced_features.html
  - https://exanauts.github.io/CUDSS.jl/dev/uniform_batch
  - https://developer.nvidia.com/blog/nvidia-cudss-advances-solver-technologies-for-engineering-and-scientific-computing
  - https://forums.developer.nvidia.com/t/surprising-behaviour-for-cudss-uniform-batch-mode/382920
  - https://forums.developer.nvidia.com/t/cudss-0-8-0-uniform-batch-ubatch-size-160-nan-solutions-depending-on-the-content-of-unrelated-device-memory/384903
  - https://docs.nvidia.com/cuda/archive/13.2.0/cuda-toolkit-release-notes/index.html
  - https://docs.nvidia.com/cuda/cusolver/contents.html
  - https://rocm.docs.amd.com/projects/rocSOLVER/en/latest/reference/refact.html
  - https://arxiv.org/pdf/2306.14337
  - https://ar5iv.labs.arxiv.org/html/1908.00204
  - https://ar5iv.arxiv.org/html/2101.02270
  - https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf
  - https://hartwiganzt.github.io/slides/AnztBatchedIterative2025.pdf
  - https://arxiv.org/pdf/2602.14289
  - https://arxiv.org/pdf/2610.27930
  - https://arxiv.org/html/2606.07099v1
  - https://arxiv.org/pdf/2608.00959
  - https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf
  - https://arxiv.org/pdf/2610.28917
  - https://arxiv.org/pdf/2509.03015v3
  - https://forums.developer.nvidia.com/t/feature-request-support-many-distributed-small-systems-in-cudss/372404
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Phases and What Each Batch Shares|Three Phases and What Each Batch Shares]]
    - [[#Uniform vs Non-Uniform Batches|Uniform vs Non-Uniform Batches]]
    - [[#Pivoting When the Pattern Is Frozen|Pivoting When the Pattern Is Frozen]]
    - [[#Four Ways to Map a Batch onto a GPU|Four Ways to Map a Batch onto a GPU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#cuDSS Uniform Batch, Line by Line|cuDSS Uniform Batch, Line by Line]]
    - [[#cuDSS Non-Uniform Batch and the Mask|cuDSS Non-Uniform Batch and the Mask]]
    - [[#Refactorization - KLU First, GPU After|Refactorization: KLU First, GPU After]]
    - [[#Batch-Interleaved Refactorization (One Thread per System)|Batch-Interleaved Refactorization (One Thread per System)]]
    - [[#Generated Static-Pivot LU|Generated Static-Pivot LU]]
    - [[#Stacking a Batch into One Block-Diagonal Matrix|Stacking a Batch into One Block-Diagonal Matrix]]
    - [[#Heterogeneous Batches in SuperLU_DIST and STRUMPACK|Heterogeneous Batches in SuperLU_DIST and STRUMPACK]]
    - [[#Worked Example - Direct vs Iterative on a 992-Row Batch|Worked Example: Direct vs Iterative on a 992-Row Batch]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A batched sparse direct solver factors thousands of small or medium sparse matrices at once, usually matrices that share one sparsity pattern. The win comes from doing the expensive symbolic work (ordering, fill, task tree) once for the whole batch and only the numbers per system; the risk is that pivoting, convergence and failure handling are per system while the GPU wants them uniform.*

- **The workloads.** Newton iterations inside implicit ODE integrators (one Jacobian per grid cell, [[Batched Stiff Chemistry Integration on GPUs]]), power flow over thousands of grid scenarios ([[GPU Power-Flow Solvers]]), batched interior-point optimization ([[Batched Interior-Point Methods on GPUs]]), fusion collision operators. Each system is tens to tens of thousands of unknowns, too small to fill a GPU alone, and there are hundreds to tens of thousands of them.
- **cuDSS is now the library answer on NVIDIA.** It added *non-uniform* batches (different matrices) in v0.4.0, *uniform* batches (one pattern, values stored back to back) in v0.6.0, a per-system mask in v0.8.0 and faster uniform solves for up to 16 right-hand sides in v1.0.0 ([cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)). The older paths, cuSolverSp's batched QR and cuSolverRf's batched refactorization, are "fully deprecated" since CUDA 13.0, which names cuDSS as the replacement ([CUDA 13.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-toolkit-release-notes/index.html)).
- **It is young.** In autumn 2026 users reported a 40× slowdown going from a uniform batch of 15 to 16 and silent NaN results above about 160 systems in cuDSS 0.8.0; NVIDIA confirmed both and gave "UBATCH_SIZE <= 15" as the safe workaround until the next release ([forum, Sep 2026](https://forums.developer.nvidia.com/t/surprising-behaviour-for-cudss-uniform-batch-mode/382920), [forum, Oct 2026](https://forums.developer.nvidia.com/t/cudss-0-8-0-uniform-batch-ubatch-size-160-nan-solutions-depending-on-the-content-of-unrelated-device-memory/384903)).
- **Iterative often wins when systems are well conditioned.** On 992-row fusion matrices, Ginkgo's batched BiCGSTAB was "approximately 10 to 30 times faster" than cuSOLVER's batched sparse QR ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)); direct wins when systems are ill conditioned, need many right-hand sides per factorization, or are reused across many Newton steps.
- **The fastest special cases are generated.** When the pattern and pivot order are fixed, the factorization becomes straight-line code over a list of nonzeros, one system per thread with no divergence, which is what chemistry generators and batched power-flow codes do ([[Chemical Kinetics Code Generation for GPUs]], [Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).

## ***The Problem***
---
*A single small sparse factorization cannot keep a GPU busy: its elimination tree has a long serial tail, and its dense blocks are too small for Tensor Cores. Batching fixes the occupancy problem, but only if the solver can share work across systems instead of repeating it.*

A sparse LU of a matrix with $n$ unknowns has three costs:

| Cost | What it is | Depends on | For one small system on a GPU |
|---|---|---|---|
| **Symbolic** | Fill-reducing ordering (AMD, COLAMD, nested dissection), symbolic factorization, elimination tree, supernodes | Pattern only | Mostly serial graph work; often run on the CPU |
| **Numeric factorization** | Arithmetic on the factor nonzeros | Values and pattern | A few levels of the elimination tree are wide; the top is a chain of dependent steps |
| **Solve** | Two triangular solves, plus permutations and refinement | Factors | Even more serial ([[Sparse Triangular Solve Kernels]]) |

For a 100-unknown Jacobian the numeric factorization is tens of thousands of flops. An H100 does that in nanoseconds of peak time, but a kernel launch costs microseconds ([[Kernel Launch Internals and Launch Overhead]]) and the elimination tree's top levels leave all but a handful of threads idle. NVIDIA's own hybrid execute mode exists because "really small matrices" factor faster on the CPU ([NVIDIA blog, Feb 2025](https://developer.nvidia.com/blog/nvidia-cudss-advances-solver-technologies-for-engineering-and-scientific-computing)).

Batching turns $B$ independent small problems into one large parallel one. Three questions decide whether it works:

- **What is shared?** If every system has the same pattern (one mechanism, one grid, one KKT structure), the symbolic phase runs once. If not, each system needs its own.
- **What diverges?** Pivoting by value, per-system convergence and per-system failures all make systems behave differently, which a SIMT machine executes poorly ([[Warp Divergence and Warp-Level Primitives]]).
- **What is the memory cost?** Factors fill in. $B$ copies of the factors can be many times larger than $B$ copies of the matrix.

## ***Foundations***
---
*Four ideas carry the whole topic: what the three solver phases depend on, the difference between uniform and non-uniform batches, how pivoting survives a frozen pattern, and the four granularities at which a batch can be mapped to threads.*

### Three Phases and What Each Batch Shares

cuDSS's phases name the split cleanly ([cuDSS types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)):

| Phase | cuDSS description | Run how often in a Newton loop |
|---|---|---|
| `CUDSS_PHASE_ANALYSIS` | "Reordering and symbolic factorization combined" | Once per pattern |
| `CUDSS_PHASE_FACTORIZATION` | "Numerical factorization" | First time values exist |
| `CUDSS_PHASE_REFACTORIZATION` | "Numerical re-factorization"; distinct only for the `BTF_COLAMD` and `COLAMD` orderings, "Otherwise, it is the same as FACTORIZATION phase" | Every Jacobian update |
| `CUDSS_PHASE_SOLVE` | Permute, forward, diagonal, backward, unpermute, optional iterative refinement | Every Newton iteration |

The amortized cost per solve over a run with $K$ Jacobian updates and $S$ solves per update is

$$
\bar T = \frac{T_{\text{analysis}}}{K S} + \frac{T_{\text{refact}}}{S} + T_{\text{solve}}
$$

*In words: analysis cost shrinks with every reuse, factorization cost shrinks with every solve that reuses the factors, and the solve is paid every time. A modified-Newton integrator that keeps a Jacobian for, say, $S = 5$ iterations and reuses one pattern for $K = 10^4$ updates spends almost nothing on analysis, a fifth of a factorization per solve, and the full solve each time.* This is why batched solvers care so much about reusing analysis and refactorization, and why a slow solve phase matters more than a slow analysis.

### Uniform vs Non-Uniform Batches

| | Uniform batch | Non-uniform batch |
|---|---|---|
| **Systems share** | Size and sparsity pattern; values differ | Nothing: "do not impose restrictions on the dimensions or sparsity patterns" ([NVIDIA blog](https://developer.nvidia.com/blog/nvidia-cudss-advances-solver-technologies-for-engineering-and-scientific-computing)) |
| **Symbolic work** | Once for the batch | Once per system |
| **Data layout** | One CSR pattern; values array of length $\text{nnz} \cdot B$, system $i$'s values contiguous ([CUDSS.jl](https://exanauts.github.io/CUDSS.jl/dev/uniform_batch)) | Arrays of pointers to per-system CSR matrices (`cudssMatrixCreateBatchCsr`) |
| **cuDSS since** | v0.6.0 (`CUDSS_CONFIG_UBATCH_SIZE`) | v0.4.0 |
| **Typical source** | Same mechanism in every cell; same grid in every scenario; same KKT structure | Different meshes or models; adaptive problems |

Most scientific batches are uniform: a chemistry mechanism or a power grid fixes the pattern, and only temperatures, loads or step sizes change the values.

### Pivoting When the Pattern Is Frozen

Partial pivoting picks the row with the largest entry, so the fill pattern and the instruction stream can differ between two systems with the same input pattern. Batched solvers avoid that in four ways:

| Strategy | How it works | Used by |
|---|---|---|
| **Static pivoting with perturbation** | Fix the order up front; replace a tiny pivot with a small value and repair accuracy with iterative refinement | cuDSS `CUDSS_CONFIG_PIVOT_EPSILON`: "the absolute value to test and replace small diagonal elements", default $10^{-13}$ in FP64 ([cuDSS types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)) |
| **Reuse the first system's pivots** | Factor one system with full pivoting (often KLU on the CPU), then refactor the rest with the same pivot sequence | cuSolverRf, cuSolverGLU, rocSOLVER `csrrf_*`, Ginkgo ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)) |
| **No pivoting, failure means a smaller step** | Factor without pivoting; a zero pivot rejects the integrator step, which makes $I - \gamma J$ closer to the identity | KROME-X ([Lupi et al.](https://arxiv.org/pdf/2610.28917)) |
| **Pivot only inside small dense blocks** | Supernodal or multifrontal codes pivot within a frontal matrix but keep the tree fixed | cuDSS nested-dissection path ("partial 1x1 pivoting") ([cuDSS types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)) |

Static pivoting has a real accuracy cost. Świrydowicz et al. found that static pivoting in the CPU solver MA57 cut its time by about 30%, but "the solution quality deteriorated so much that even with up to 100 iterative refinement iterations" the KKT systems of optimal power flow could not be recovered; reusing a pivot sequence chosen by a full-pivoting first factorization, plus refinement, worked ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)). See [[Mixed-Precision Iterative Refinement and HPL-MxP]] for why refinement can rescue a slightly wrong factorization and [[Rounding-Error Analysis for GPU Kernels]] for the growth-factor argument behind pivoting.

### Four Ways to Map a Batch onto a GPU

| Granularity | One system gets | Good when | Example |
|---|---|---|---|
| **Thread per system** | One thread; values interleaved across the batch | Small fixed pattern; generated index tables or straight-line code | Wang et al. power flow; KROME-X chemistry |
| **Block (or warp) per system** | A thread block; factors in shared memory | Mid-size systems that fit in shared memory | [[Block-per-Cell Implicit Integrators on GPUs]]; [[Level-Scheduled Sparse LU Inside One Thread Block]] |
| **Library batch** | Whatever the library schedules across the batch | General patterns, little tuning time | cuDSS uniform and non-uniform batches |
| **Stack into one matrix** | A diagonal block of one big sparse matrix | Reusing a non-batched solver | SABLE ([Park et al.](https://arxiv.org/html/2606.07099v1)) |

## ***How We Got Here***
---
*GPU sparse direct solvers began as single large factorizations (supernodal and multifrontal codes offloading dense blocks). Refactorization for repeated same-pattern systems came from circuit simulation and power systems; batches of many small systems only got a general library interface in cuDSS in 2024 and 2025.*

```mermaid
timeline
    title Batched sparse direct solves on GPUs
    2010s : cuSolverRf and cuSolverSp batched QR (same-pattern refactorization and QR)
          : GLU 1.0-3.0 for circuit simulation (levelized right-looking LU)
    2019 : GLU3.0 relaxed dependency detection, 6.7x geomean over GLU2.0
    2021 : Batched G-P refactorization for power flow, one thread per case
    2022 : Ginkgo batched iterative beats cuSOLVER batched sparse QR 10-30x (XGC)
    2023 : KLU on CPU then GPU refactorization for optimal power flow
    By Feb 2025 : cuDSS 0.4 non-uniform batch
    2025 : CUDA 13.0 deprecates cuSolverSp and cuSolverRf in favor of cuDSS
    2025-26 : cuDSS 0.6 uniform batch
    2026 : cuDSS 0.8 mask, 1.0 faster large uniform batches; SuperLU_DIST heterogeneous batch
```

- **Single-matrix GPU direct solvers (2010s).** Supernodal (SuperLU_DIST) and multifrontal (STRUMPACK) codes moved their dense blocks to the GPU first; on 4 Summit nodes the GPU multifrontal code was "10× faster when using all 24 V100 GPUs" than on the 168 POWER9 cores ([Li & Liu](https://arxiv.org/pdf/2602.14289)). The background is in [[Sparse Linear Algebra on GPUs]] and [[Dense LU and Cholesky Factorization on GPUs]].
- **Refactorization from circuit simulation.** SPICE-style simulators solve the same circuit matrix thousands of times. KLU, the CPU standard, factors with left-looking Gilbert-Peierls LU ([Peng & Tan](https://ar5iv.labs.arxiv.org/html/1908.00204)); GPU work followed it with *levelization*, grouping columns with no mutual dependencies so a level runs in parallel. GLU3.0 (2019) added a relaxed dependency check "2-3 orders of magnitude" faster than GLU2.0's, and was "13.0 × (arithmetic mean) or 6.7 × (geometric mean)" faster than GLU2.0 overall ([GLU3.0](https://ar5iv.labs.arxiv.org/html/1908.00204)).
- **cuSOLVER's sparse batch routines.** cuSolverSp offered `cusolverSpXcsrqrBatched` (sparse QR on a shared pattern) and cuSolverRf offered a batch refactorization family (`BatchSetupHost`, `BatchAnalyze`, `BatchRefactor`, `BatchSolve`, `BatchZeroPivot`), both listed in the cuSOLVER docs ([cuSOLVER 13.4 contents](https://docs.nvidia.com/cuda/cusolver/contents.html)). PelePhysics exposed cuSolverSp batched QR as a chemistry option ([[Batched Stiff Chemistry Integration on GPUs]]).
- **Power systems pushed refactorization (2021-2023).** Wang et al. built a batched left-looking refactorization with one thread per power-flow case and "a speed-up of over x100" against pandapower ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)); the ExaSGD team ran KLU on the CPU for the first optimal-power-flow KKT system and cuSolverRf, cuSolverGLU or Ginkgo for the rest ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)).
- **The iterative challenge (2022).** For XGC's collision operator, batched sparse iterative solvers clearly beat the batched sparse direct option ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)), and Ginkgo's batched solvers later entered SUNDIALS ([[Block-per-Cell Implicit Integrators on GPUs]]).
- **cuDSS takes over (2024-2026).** cuDSS grew from a single-GPU preview to v1.0.0, adding non-uniform batches in v0.4.0, uniform batches in v0.6.0, a uniform-batch mask in v0.8.0 and large-uniform-batch solve improvements in v1.0.0 ([cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)). CUDA 13.0 declared "cuSOLVERSp and cuSOLVERRf are fully deprecated and may be removed in an upcoming major release", encouraging users "to use the cuDSS library for better performance and ongoing support" ([CUDA 13.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-toolkit-release-notes/index.html)).

## ***How It Works***
---
*Seven designs are in use: the cuDSS uniform and non-uniform batch APIs, CPU-first refactorization, batch-interleaved one-thread-per-system refactorization, generated static-pivot code, block-diagonal stacking, and heterogeneous batches in research solvers. The worked example at the end shows why an iterative solver can beat all of them.*

### cuDSS Uniform Batch, Line by Line

A uniform batch is one cuDSS problem with a batch-size setting. A sketch in C (argument lists shortened; check the [cuDSS docs](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html) for exact signatures):

```c
int B = 512;                                   // systems in the batch
cudssConfigSet(cfg, CUDSS_CONFIG_UBATCH_SIZE, &B, sizeof(B));
// One pattern (rowPtr, colInd), values for all B systems back to back
cudssMatrixCreateCsr(&A, n, n, nnz, d_rowPtr, NULL, d_colInd,
                     d_vals /* nnz * B */, CUDA_R_32I, CUDA_R_64F,
                     CUDSS_MTYPE_GENERAL, CUDSS_MVIEW_FULL, CUDSS_BASE_ZERO);
cudssMatrixCreateDn(&b, n, 1, n, d_b /* n * B */, CUDA_R_64F, CUDSS_LAYOUT_COL_MAJOR);
cudssMatrixCreateDn(&x, n, 1, n, d_x /* n * B */, CUDA_R_64F, CUDSS_LAYOUT_COL_MAJOR);

cudssExecute(h, CUDSS_PHASE_ANALYSIS,      cfg, data, A, x, b); // once
cudssExecute(h, CUDSS_PHASE_FACTORIZATION, cfg, data, A, x, b); // first values
for (;;) {                                                      // Newton loop
    cudssExecute(h, CUDSS_PHASE_SOLVE, cfg, data, A, x, b);
    /* ... update d_vals in place when the Jacobians change ... */
    cudssExecute(h, CUDSS_PHASE_REFACTORIZATION, cfg, data, A, x, b);
}
```

- **Line 2** sets the batch size; the docs say it must be set before analysis, and dense buffers must hold "`nrows * ncols * CUDSS_CONFIG_UBATCH_SIZE` elements" ([cuDSS types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)).
- **Lines 4-6** describe one $n \times n$ pattern but a values array $B$ times longer: system $i$ owns entries $i \cdot \text{nnz}$ to $(i+1) \cdot \text{nnz} - 1$, the layout the CUDSS.jl guide spells out with `nzVal` of length `nnz * nbatch` ([CUDSS.jl](https://exanauts.github.io/CUDSS.jl/dev/uniform_batch)).
- **Lines 7-8** do the same for right-hand side and solution: $n \cdot B$ entries, system by system.
- **Line 10** runs ordering and symbolic factorization once for all $B$ systems: this is the whole point of the uniform batch.
- **Lines 11-16** factor, then alternate solves and refactorizations. Only the values change, so the analysis is never repeated.

Two configuration knobs make it more than a plain loop. `CUDSS_CONFIG_UBATCH_INDEX` is "-1 or a 0-based index of matrix in a uniform batch which will be processed during factorization or solve phase", so one system can be redone alone; `CUDSS_DATA_UBATCH_MASK` is "A bitmask specifying the subset of problems to be factorized or solved" ([cuDSS 0.8.0 types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)), held in one host `int64_t`. v1.0.0 redefines it as an array with "one `int` per problem in the batch" ([latest types](https://docs.nvidia.com/cuda/cudss/latest/types.html)), adds that the mask "must be set before analysis or the first factorization" and that uniform-batch solves "now honor" it, "leaving unselected solution entries unchanged" ([release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)).

What a uniform batch cannot do in cuDSS 1.0 ([advanced features](https://docs.nvidia.com/cuda/cudss/1.0.0/advanced_features.html)):

- **No multi-GPU.** MG and MGMN modes "do not support matrix batches".
- **No hybrid execute mode** when "Uniform batch options are enabled" (hybrid execute runs small factorizations on the host).
- **No Schur complement** export for uniform or non-uniform batches.
- **No deterministic mode** for uniform batches larger than one system: v1.0.0 makes this return "not supported" instead of hanging ([release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)); see [[Deterministic and Batch-Invariant Kernels]].

### cuDSS Non-Uniform Batch and the Mask

A non-uniform batch is created with `cudssMatrixCreateBatchCsr` (or `...BatchDn` for right-hand sides), each system with its own size and pattern ([NVIDIA blog](https://developer.nvidia.com/blog/nvidia-cudss-advances-solver-technologies-for-engineering-and-scientific-computing)). It removes the "same pattern" requirement but pays for a symbolic analysis per system. v1.0.0 "Improved analysis and factorization performance for non-uniform batches with reordering disabled", which suits callers that already supply a good order, and rejects Bunch-Kaufman pivoting for non-uniform batches ([release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html), [advanced features](https://docs.nvidia.com/cuda/cudss/1.0.0/advanced_features.html)).

The mask matters for iterative algorithms whose systems finish at different times. Without it, a batched Newton or interior-point loop keeps factoring systems that have already converged. Fridovich-Keil's batched complementarity solver factors and solves "all B instances, converged and failed ones included" each round on the GPU, while its CPU version factors only active ones: at 3,500 unknowns the GPU's 1.3× per-step advantage with 1,024 active instances became an 8× disadvantage with 32 active ([MCP.jl, arXiv Aug 2026](https://arxiv.org/pdf/2608.00959)). The paper says there is "no per-instance skip inside a batched factorization" and lists compacting active instances before each cuDSS call as future work; it does not mention the mask, which was added for exactly this. [[Masked and Early-Exit Batched Solvers]] compares masking, compaction and refill. See [[Batched Adaptive ODE Solvers on GPUs]] for the same "lockstep pays for the slowest" problem in ODE batches.

### Refactorization: KLU First, GPU After

When the pattern and a safe pivot order are known, a refactorization skips all search and recomputes values along a fixed schedule. The usual pipeline, from the optimal-power-flow work ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)):

```mermaid
flowchart LR
    A[First matrix] --> B[KLU on CPU: AMD ordering, partial pivoting]
    B --> C[Extract permutations P, Q and the L and U patterns]
    C --> D[GPU analysis: levels and schedule]
    D --> E[Refactor on GPU with fixed pivots]
    E --> F[Solve + iterative refinement]
    F -->|next Newton or interior-point step| E
```

- **cuSolverRf** took the CPU factors and permutations and refactored on the GPU; the study ran flexible GMRES refinement (CGS2, at most 20 iterations, tolerance $10^{-14}$) on top ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)).
- **cuSolverGLU** was the fastest factorization in that study, but "does not provide access to the triangular factors", has built-in refinement users cannot tune, and its triangular solves were about 40% slower than MA57's.
- **Ginkgo** (v1.6.0) implemented the same idea portably, with MC64 scaling, AMD ordering and a "sync-free" up-looking factorization with a warp per row.
- **Results on real grids:** on a V100 the whole optimization ran 1.3× faster than MA57 on one CPU core (152 s vs 116 s with cuSolverGLU, 114 s with Ginkgo); on an MI250X Ginkgo reached 1.8× to 2.4×. Modest, because refactorization speeds up only the linear-algebra share of the run.
- **On AMD**, rocSOLVER 3.38 (ROCm 10.2.0) keeps the same model: `csrrf_analysis`, `csrrf_refactlu`, `csrrf_refactchol` and `csrrf_solve` take a matrix "previously factorized" plus `pivP`, `pivQ` and the bundled factors $T = (L - I) + U$ from `csrrf_sumlu`; no batched variants are listed ([rocSOLVER](https://rocm.docs.amd.com/projects/rocSOLVER/en/latest/reference/refact.html), [[ROCm and HIP]]).
- **In cuDSS**, the `REFACTORIZATION` phase is distinct only for the `BTF_COLAMD` and `COLAMD` orderings, the KLU-style path with global pivoting; with nested dissection it is the same as a factorization ([cuDSS types](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html)).

### Batch-Interleaved Refactorization (One Thread per System)

When every system has the same small pattern, the opposite mapping works: one thread per system, all threads running the same left-looking refactorization over the same column schedule. Wang et al. store each nonzero "contiguously per element across the batch", so thread $k$ reads entry $j$ of system $k$ at address $j \cdot B + k$; consecutive threads touch consecutive addresses, which coalesces and avoids divergence "as long as the batch has a size of multiply of the default warp size (32 for CUDA)" ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)). AMD ordering runs once; thread blocks cover the columns of one elimination level at a time, and a finer element-wise update handles the narrow tail so cores are not left idle ([[Memory Coalescing]]).

This is the same "component-major" layout the chemistry note calls YC ([[Batched Stiff Chemistry Integration on GPUs]]), and the same reason a cuDSS uniform batch (system-major values) is not interchangeable with it: converting between the two layouts is a transpose of the whole batch.

### Generated Static-Pivot LU

If the order and the fill are fixed, the factorization is a known list of multiply-subtract operations on known positions, so a generator can emit it as code. For a 4 × 4 arrow matrix (dense last row and column, diagonal elsewhere) with values interleaved across $B$ systems:

```c
__global__ void lu_arrow4(double* v, int B) {        // v: 10 nonzeros x B systems
    int s = blockIdx.x * blockDim.x + threadIdx.x;   // one system per thread
    if (s >= B) return;
    #define V(j) v[(j) * B + s]                       // entry j of system s
    // 0:a00 1:a03 2:a11 3:a13 4:a22 5:a23 6:a30 7:a31 8:a32 9:a33
    double l30 = V(6) / V(0);                         // eliminate column 0
    double l31 = V(7) / V(2);                         // column 1
    double l32 = V(8) / V(4);                         // column 2
    V(6) = l30; V(7) = l31; V(8) = l32;               // store multipliers in place
    V(9) -= l30 * V(1) + l31 * V(3) + l32 * V(5);     // update the last pivot
    #undef V
}
```

- **Line 2** gives each thread its own system, so the batch provides all the parallelism.
- **Line 4** is the interleaved address: neighbouring threads read neighbouring words.
- **Line 5** is the fixed list of nonzeros the generator knows ahead of time; there is no index array to read.
- **Lines 6-8** are the only divisions; there is no pivot search, so every thread runs identical instructions.
- **Line 9** stores the multipliers of $L$ where the eliminated entries were.
- **Line 10** is the only update to the remaining matrix. An arrow ordered with the dense row last has no fill outside it, which is what minimum-degree orderings try to achieve.

KROME-X applies the same idea to chemistry, though its generator writes the factor structure as constant tables that the integrator loops over rather than straight-line code ("its structure being fixed when the code is generated"), and switches to it when it needs "less than 10% of the floating-point operations" of dense LU; on a 655-species network the factors fill 11% of the matrix and need 73× fewer operations ([Lupi et al.](https://arxiv.org/pdf/2610.28917), [[Chemical Kinetics Code Generation for GPUs]]). The limits are code size and registers: a large pattern produces thousands of lines per thread ([[Instruction Cache and Code Size on GPUs]], [[Register Pressure and Spilling]]). Splitting the same schedule across a block instead of a thread is [[Level-Scheduled Sparse LU Inside One Thread Block]].

### Stacking a Batch into One Block-Diagonal Matrix

The simplest trick needs no batch API: place the $B$ Jacobians on the diagonal of one $Bn \times Bn$ sparse matrix and give it to a non-batched solver. Its elimination tree is $B$ independent subtrees, which a supernodal or multifrontal solver already schedules in parallel. SABLE does this with cuDSS, runs the symbolic setup "only once for a shared topology and batch size", refactors each Newton iteration, and solves in FP32 with FP64 residuals; on an RTX 4090 it was up to 253.4× faster than pandapower and 5.7× faster than ExaPF at batch 128 on a 9,241-bus case (119.9 ms vs 686.6 ms) ([Park et al., arXiv Jun 2026](https://arxiv.org/html/2606.07099v1)). The cost: one big analysis per batch size, no per-system masking, and a pivot problem in any one block can affect the whole call. Anzt's group argues the same against block-diagonal batching for iterative solvers, where it "converges at the pace of the hardest problem" with global synchronization points ([Anzt slides, 2025](https://hartwiganzt.github.io/slides/AnztBatchedIterative2025.pdf)).

### Heterogeneous Batches in SuperLU_DIST and STRUMPACK

Research solvers go further than one pattern. SuperLU_DIST's batched interface accepts a heterogeneous batch in which each system "can differ in size, sparsity pattern, and numerical properties", with its own equilibration and reordering; in combustion and fusion applications it can be "an order of magnitude faster than the batched banded solver or the batched dense solver in MAGMA" ([Li & Liu, May 2026](https://arxiv.org/pdf/2602.14289)). Inside a single factorization, STRUMPACK's GPU version batches the independent dense LU, TRSM and GEMM calls of each tree level; MAGMA's irregular batched routines gave it "over 6× speedup" on an MI100 ([Li & Liu](https://arxiv.org/pdf/2602.14289), [[Batched Small-Matrix Linear Algebra]], [[Grouped GEMM and Ragged Batches]]).

### Worked Example: Direct vs Iterative on a 992-Row Batch

*This example is this note's own estimate, built on the XGC matrix shape reported by Kashi et al.* XGC's collision matrices have 992 rows and 9 nonzeros per row from a nine-point stencil ([Kashi et al.](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf)). Assume a $32 \times 31$ grid in natural order, so the half-bandwidth is $p = 33$.

- **Direct (banded LU, no pivoting).** Fill stays in the band: $\text{nnz}(L+U) \approx n(2p+1) = 992 \cdot 67 \approx 66{,}500$. Flops $\approx 2np^2 = 2 \cdot 992 \cdot 33^2 \approx 2.16$ million, plus about $2 \cdot 66{,}500 \approx 0.13$ million per solve. Storage: $66{,}500 \cdot 8 \approx 532$ KB of factors per system, against about 110 KB for the matrix in CSR (8,900 FP64 values, 8,900 int32 column indices, 993 row pointers).
- **Iterative (BiCGSTAB).** Each iteration does two SpMVs ($2 \cdot 2 \cdot 8{,}900 \approx 36$ thousand flops) and about ten dot products and vector updates at 2 flops per entry ($\approx 10 \cdot 2 \cdot 992 \approx 20$ thousand), about 56 thousand flops. With warm starts the paper reports 12 iterations for electrons and 2 for ions: about 0.67 million and 0.11 million flops.

$$
\frac{F_{\text{direct}}}{F_{\text{iter}}} \approx \frac{2.16 + 0.13}{0.67} \approx 3.4 \;(\text{electrons}), \qquad \frac{2.29}{0.11} \approx 21 \;(\text{ions})
$$

*In words: the iterative solver does 3 to 21 times less arithmetic and keeps 5× less data per system, because these matrices are well conditioned and the previous solution is a good starting guess. A sparse QR does more work than LU, so the measured 10-30× gap over cuSOLVER's batched QR is in line.* For a batch of 1,000 systems the direct factors alone take about 532 MB, which also limits how large the batch can be. The balance flips when a factorization is reused for many solves ($S$ large in the cost formula above), when the matrices are ill conditioned (a Krylov method needs many iterations or a good preconditioner, [[Krylov Solvers on GPUs]], [[Incomplete Factorization Preconditioners on GPUs]]), or when accuracy must not depend on a convergence test.

## ***Where It Is Now***
---
*As of December 2026, cuDSS 1.0 is the default batched sparse direct solver on NVIDIA GPUs, the cuSOLVER alternatives are deprecated, and the published users are mostly power-flow and batched-optimization codes. Field reports show that uniform batches still have sharp performance and correctness edges.*

| Area | State (Dec 2026) | Source |
|---|---|---|
| **cuDSS 1.0.0** | Faster solves "for eligible large uniform batches with up to 16 right-hand sides"; lower workspace for specialized uniform-batch factorization; NVRTC runtime kernel compilation now required at load time; opt-in FP64 emulation for factorization | [Release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html), [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]], [[Floating-Point Emulation on Tensor Cores]] |
| **cuSOLVER** | cuSolverSp (incl. `csrqrBatched`) and cuSolverRf (incl. all batch functions) still documented, all tagged DEPRECATED in cuSOLVER 13.4 docs (Oct 12, 2026) | [cuSOLVER](https://docs.nvidia.com/cuda/cusolver/contents.html) |
| **AMD** | rocSOLVER 3.38 refactorization and `csrrf_solve`, no batch API; no cuDSS-style batched direct solver found this run | [rocSOLVER](https://rocm.docs.amd.com/projects/rocSOLVER/en/latest/reference/refact.html) |
| **Power flow** | RTE's gpusim2grid (cuDSS batched Newton) "tracks lightsim2grid", the multi-core CPU solver, matching its throughput on the largest grids, but trails CPU baselines on the 4 or 5 smallest grids, and some batches return NaN ("the sparse linear solver sometimes fails silently"); the authors call cuDSS "the most mature batched sparse direct-solver library currently available for GPU" | [Donnot et al., arXiv Oct 2026](https://arxiv.org/pdf/2610.27930) |
| **Batched optimization** | MadIPM factors batched KKT systems with cuDSS each interior-point iteration ([[Batched Interior-Point Methods on GPUs]]); MCP.jl uses cuDSS batches, with a GPU crossover near 2,500 unknowns per instance | [JuMP-dev 2026 slides](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf), [MCP.jl](https://arxiv.org/pdf/2608.00959) |
| **Chemistry** | Production codes use batched dense LU or batched iterative solvers; generated static-pivot LU lives inside per-thread integrators; no published chemistry benchmark of cuDSS batches found | [[Batched Stiff Chemistry Integration on GPUs]], [[Chemical Kinetics Code Generation for GPUs]] |
| **Block-tridiagonal** | BlockDSS beats cuDSS for large blocks (83 ms vs 180 ms) but loses for $n \le 128$ because of launch overhead | [Jin, Montoison, Shin](https://arxiv.org/pdf/2509.03015v3), [[Tridiagonal and Banded Solvers on GPUs]] |

**Known uniform-batch problems reported in 2026:**

- **The 15-to-16 cliff.** On T4, L20 and RTX 6000 GPUs, every grid size slowed sharply between `UBATCH_SIZE=8` and `16`; on about 10,000 grids with 16k × 16k Jacobians, batches of 15 took about 5.2 s in total and batches of 16 about 200 s, roughly 40× slower. NVIDIA called it "a known issue with a sub-optimal kernel dispatch for uniform batches", fixed for "the next release (the one after cudss 0.8.0)" ([forum, Sep 10, 2026](https://forums.developer.nvidia.com/t/surprising-behaviour-for-cudss-uniform-batch-mode/382920)).
- **NaN above about 160 systems.** With identical 100 × 100 tridiagonal systems on an RTX PRO 6000 Blackwell (cuDSS 0.8.0, CUDA 13.2), batches of 256 and 512 returned some NaN solutions depending on the contents of unrelated device memory; NVIDIA traced it to shared-memory access, said the fix would ship in the next release, and gave "UBATCH_SIZE <= 15" as the reliable workaround, saying 128 was not safe ([forum, Oct 2026](https://forums.developer.nvidia.com/t/cudss-0-8-0-uniform-batch-ubatch-size-160-nan-solutions-depending-on-the-content-of-unrelated-device-memory/384903)).
- **What 1.0.0 says.** Its notes list uniform-batch fixes ("incorrect uniform-batch factorization results caused by overlapping workspace", a solve-phase hang with superpanels, the mask modifying unselected systems) but do not name these two reports, so a 1.0 user should retest batch sizes above 15 rather than assume ([release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html)).

## ***Trade-offs & Open Problems***
---
*The choice is between generality (library batches), speed for one fixed pattern (generated or interleaved code), and robustness on easy systems (iterative). None of today's options handles per-system pivoting, early exit and multi-GPU batches at once.*

```mermaid
flowchart TD
    A[Many sparse systems] --> B{Same pattern?}
    B -- no --> C[Non-uniform batch: cuDSS or SuperLU_DIST]
    B -- yes --> D{Well conditioned, few right-hand sides?}
    D -- yes --> E[Batched iterative: Ginkgo, warm start, per-system stop]
    D -- no --> F{Pattern small and known ahead of time?}
    F -- yes --> G[Generated static-pivot LU, one thread or block per system]
    F -- no --> H[cuDSS uniform batch with refactorization]
```

| Choice | Gains | Costs |
|---|---|---|
| **Uniform vs non-uniform** | Uniform shares the analysis and uses one strided values array | Any change in pattern forces a new analysis for the whole batch |
| **Library batch vs generated code** | Library handles any pattern, ordering and pivoting | Generated code has no pivot search, no launch overhead per phase and no workspace, but must be regenerated per pattern and can bloat the instruction cache |
| **Direct vs iterative** | Direct: robust, accuracy independent of conditioning, cheap repeated solves | Fill-in memory ($\approx 5\times$ the matrix in the worked example), wasted work on easy systems |
| **Static vs reused vs partial pivots** | Static and reused pivots keep all systems on one schedule | Accuracy can collapse on ill-conditioned systems; refinement may not recover it ([Świrydowicz et al.](https://arxiv.org/pdf/2306.14337)) |
| **Full batch vs masked** | Full batch keeps the kernel uniform | Converged systems are re-factored; the mask fixes this only for uniform batches |
| **Batch vs stacked block-diagonal** | Stacking reuses a non-batched solver and its multi-GPU modes | No per-system control; one bad block affects the call |

**Open problems:**

- **Multi-GPU batches.** cuDSS MG and MGMN modes do not take batches ([advanced features](https://docs.nvidia.com/cuda/cudss/1.0.0/advanced_features.html)); a batch larger than one GPU's memory must be split by hand, and a forum thread is titled "Feature request: support many distributed small systems in cuDSS" ([forum](https://forums.developer.nvidia.com/t/feature-request-support-many-distributed-small-systems-in-cudss/372404)).
- **Small-batch and small-matrix efficiency.** GPU batched direct solvers lose to multithreaded CPU KLU on very sparse, small systems ([MCP.jl](https://arxiv.org/pdf/2608.00959), [Donnot et al.](https://arxiv.org/pdf/2610.27930)). Hybrid execute mode, which runs small factorizations on the host, does not work with batches.
- **Silent failures.** A failed pivot or NaN in one system should be reported per system and handled by the caller (a smaller time step, a regularization), not discovered as a NaN in the output.
- **Layout mismatch.** Libraries want system-major values; one-thread-per-system kernels and per-thread ODE integrators want component-major. Converting costs a full transpose per Newton iteration ([[Batched Stiff Chemistry Integration on GPUs]]).
- **Determinism.** cuDSS's deterministic mode is not supported for uniform batches larger than one, which matters for reproducible simulations ([[Deterministic and Batch-Invariant Kernels]]).
- **Portability.** cuDSS is NVIDIA only. AMD has refactorization without batching; portable options are Ginkgo's refactorization and batched iterative solvers, and SuperLU_DIST's batch interface.

## ***Resources***
---
*Primary documentation first, then the papers that measured each design, then the field reports that show where cuDSS batches stand today.*

**Documentation**

- [cuDSS release notes](https://docs.nvidia.com/cuda/cudss/latest/release_notes.html): batch features by version (0.4.0 non-uniform, 0.6.0 uniform, 0.8.0 mask, 1.0.0).
- [cuDSS data types (0.8.0)](https://docs.nvidia.com/cuda/cudss/0.8.0/types.html): phases, `UBATCH_SIZE`, `UBATCH_INDEX`, mask, orderings, pivot epsilon.
- [cuDSS advanced features (1.0.0)](https://docs.nvidia.com/cuda/cudss/1.0.0/advanced_features.html): what batches cannot combine with.
- [CUDSS.jl uniform batch guide](https://exanauts.github.io/CUDSS.jl/dev/uniform_batch): the strided values layout with worked examples.
- [NVIDIA blog: cuDSS advances (Feb 2025)](https://developer.nvidia.com/blog/nvidia-cudss-advances-solver-technologies-for-engineering-and-scientific-computing): non-uniform batch API, hybrid modes.
- [CUDA 13.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-toolkit-release-notes/index.html) and [cuSOLVER 13.4 contents](https://docs.nvidia.com/cuda/cusolver/contents.html): deprecation of cuSolverSp and cuSolverRf.
- [rocSOLVER refactorization](https://rocm.docs.amd.com/projects/rocSOLVER/en/latest/reference/refact.html): AMD's `csrrf_*` routines.

**Papers**

- [Świrydowicz et al., GPU-Resident Sparse Direct Linear Solvers for ACOPF (2023)](https://arxiv.org/pdf/2306.14337): KLU then cuSolverRf, cuSolverGLU or Ginkgo refactorization.
- [Peng & Tan, GLU3.0 (2019)](https://ar5iv.labs.arxiv.org/html/1908.00204): levelized right-looking sparse LU for circuits.
- [Wang, Wende-von Berg & Braun, batched Newton-Raphson power flow (2021)](https://ar5iv.arxiv.org/html/2101.02270): one thread per case, interleaved layout.
- [Kashi et al., batched sparse iterative solvers for XGC (2022)](https://hpcg.icl.utk.edu/files/publications/2022/icl-utk-1608-2022.pdf): the 10-30× comparison against batched sparse QR.
- [Anzt, batched iterative solvers slides (2025)](https://hartwiganzt.github.io/slides/AnztBatchedIterative2025.pdf): why per-system iteration beats block-diagonal stacking.
- [Li & Liu, Parallel Sparse and Data-Sparse Factorization-Based Linear Solvers (May 2026)](https://arxiv.org/pdf/2602.14289): SuperLU_DIST heterogeneous batches, STRUMPACK batched levels.
- [Lupi et al., KROME-X (2026)](https://arxiv.org/pdf/2610.28917): generated static-pivot sparse LU for chemistry.
- [Jin, Montoison & Shin, BlockDSS](https://arxiv.org/pdf/2509.03015v3): batched-dense block-tridiagonal solver against cuDSS.

**Field reports and users (2026)**

- [Donnot et al., Benchmarking CPU, GPU, and ML Power-Flow Solvers](https://arxiv.org/pdf/2610.27930): gpusim2grid on cuDSS.
- [Park, Song & Kim, SABLE](https://arxiv.org/html/2606.07099v1): block-diagonal stacking with cuDSS for learning-based power flow.
- [Fridovich-Keil, MixedComplementarityProblems.jl](https://arxiv.org/pdf/2608.00959): cuDSS batches vs per-thread KLU, the active-set effect.
- [Klamkin, Montoison, Shin & Pacaud, Batched optimization solvers (JuMP-dev 2026)](https://jump.dev/assets/jump-dev-workshops/2026/slides_francois.pdf): MadIPM batched KKT factorizations.
- NVIDIA forum threads on the [15-to-16 slowdown](https://forums.developer.nvidia.com/t/surprising-behaviour-for-cudss-uniform-batch-mode/382920) and [NaN above ~160](https://forums.developer.nvidia.com/t/cudss-0-8-0-uniform-batch-ubatch-size-160-nan-solutions-depending-on-the-content-of-unrelated-device-memory/384903).

## ***Related Notes***
---
*The sparse notes explain the single-matrix machinery; the batched and chemistry notes show where these solvers are used and what competes with them.*

- [[Sparse Linear Algebra on GPUs]] — cuDSS's phases and history, SpMV, cuSPARSE.
- [[Sparse Triangular Solve Kernels]] — Level scheduling for the solve phase.
- [[Batched Small-Matrix Linear Algebra]] — Batched dense LU, the main alternative for small Jacobians.
- [[Dense LU and Cholesky Factorization on GPUs]] — Pivoting and the dense kernels inside supernodes.
- [[Krylov Solvers on GPUs]] — BiCGSTAB and GMRES behind batched iterative solvers.
- [[Incomplete Factorization Preconditioners on GPUs]] — When an iterative method needs help.
- [[Algebraic Multigrid on GPUs]] — The other iterative route for large single systems.
- [[Tridiagonal and Banded Solvers on GPUs]] — Banded structure and BlockDSS.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Refinement that rescues static pivots and FP32 factors.
- [[Rounding-Error Analysis for GPU Kernels]] — Why pivoting matters for accuracy.
- [[Batched Stiff Chemistry Integration on GPUs]] — Newton matrices per cell, cuSolverSp batched QR in PelePhysics.
- [[Block-per-Cell Implicit Integrators on GPUs]] — One block per system with the factors in shared memory.
- [[Chemical Kinetics Code Generation for GPUs]] — Generated static-pivot LU.
- [[Batched Adaptive ODE Solvers on GPUs]] — Lockstep batches that pay for the slowest system.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx factorizations inside your own kernel.
- [[Grouped GEMM and Ragged Batches]] — Variable-size batches of dense blocks.
- [[Memory Coalescing]] — Interleaved vs system-major value layouts.
- [[Warp Divergence and Warp-Level Primitives]] — Why per-system pivoting hurts SIMT.
- [[Instruction Cache and Code Size on GPUs]] — The cost of large generated factorizations.
- [[Register Pressure and Spilling]] — Per-thread factorizations and registers.
- [[Kernel Launch Internals and Launch Overhead]] — Why small systems lose to the CPU.
- [[Deterministic and Batch-Invariant Kernels]] — cuDSS deterministic mode and batches.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — cuDSS 1.0's NVRTC dependency.
- [[Floating-Point Emulation on Tensor Cores]] — cuDSS 1.0's opt-in FP64 emulation.
- [[ROCm and HIP]] — rocSOLVER's refactorization on AMD.
- [[Task-Based Runtimes for Dense Linear Algebra]] — Tree-level scheduling in multifrontal solvers.
- [[Sparse Direct Solvers on GPUs]] — Planned: single large factorizations, supernodal vs multifrontal on GPUs.
- [[Block Tridiagonal Solvers on GPUs]] — Planned: BlockDSS and block cyclic reduction against cuDSS.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — A fixed sparse schedule split across one block, level by level.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Balancing systems that finish at different times.
- [[Masked and Early-Exit Batched Solvers]] — Masking, compaction and refill for systems that converge at different times.
- [[GPU Power-Flow Solvers]] — The main users of uniform batches: batched Newton power flow with cuDSS, SABLE and gpusim2grid.
- [[Batched Interior-Point Methods on GPUs]] — MadIPM batch, jaxipm, CuPIQP and MCP.jl factoring KKT batches.
