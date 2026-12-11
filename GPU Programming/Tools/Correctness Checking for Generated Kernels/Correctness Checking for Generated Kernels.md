---
tags:
  - gpu-programming
  - cuda
  - tools
  - testing
  - correctness
  - floating-point
  - llm-kernels
status: complete
sources:
  - https://arxiv.org/abs/2502.10517
  - https://scalingintelligence.stanford.edu/blogs/kernelbenchv01
  - https://www.alphaxiv.org/abs/2607.16241
  - https://arxiv.org/abs/2609.22220
  - https://arxiv.org/abs/2610.38983
  - https://arxiv.org/abs/2606.20128
  - https://huggingface.co/papers/2606.27396
  - https://arxiv.org/abs/2603.19173
  - https://arxiv.org/abs/2601.00227
  - https://arxiv.org/abs/2604.22032
  - https://icml.cc/virtual/2026/67922
  - https://github.com/gpu-mode/reference-kernels
  - https://github.com/ScalingIntelligence/KernelBench/blob/main/src/kernelbench/eval.py
  - https://github.com/pytorch/pytorch/blob/main/torch/testing/_comparison.py
  - https://github.com/Reference-LAPACK/lapack/blob/master/BLAS/TESTING/dblat3.f
  - https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf
  - https://arxiv.org/abs/1705.10449
  - https://developer.nvidia.com/blog/efficient-cuda-debugging-memory-initialization-and-thread-synchronization-with-nvidia-compute-sanitizer
  - https://www.gigazine.net/news/20250225-sakana-ai-cuda-engineer-walks-back/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Oracle Problem|The Oracle Problem]]
    - [[#Why Bit-Exact Comparison Is the Wrong Test|Why Bit-Exact Comparison Is the Wrong Test]]
    - [[#atol, rtol and the Gauge|atol, rtol and the Gauge]]
    - [[#How Much Error Is Legitimate?|How Much Error Is Legitimate?]]
    - [[#Strength Versus Validity|Strength Versus Validity]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Layers of a Hardened Checker|The Layers of a Hardened Checker]]
    - [[#Layer 1: A Trustworthy, Fair Reference|Layer 1: A Trustworthy, Fair Reference]]
    - [[#Layer 2: Tolerance Per Dtype|Layer 2: Tolerance Per Dtype]]
    - [[#Worked Example: A BF16 GEMM With K = 4096|Worked Example: A BF16 GEMM With K = 4096]]
    - [[#A Gauge-Based Check in PyTorch|A Gauge-Based Check in PyTorch]]
    - [[#Layer 3: Inputs the Kernel Has Not Seen|Layer 3: Inputs the Kernel Has Not Seen]]
    - [[#Layer 4: State Hygiene and Secret Seeds|Layer 4: State Hygiene and Secret Seeds]]
    - [[#Layer 5: Isolation and Timer Integrity|Layer 5: Isolation and Timer Integrity]]
    - [[#Layer 6: Physics Floors|Layer 6: Physics Floors]]
    - [[#Layer 7: Static Review and LLM Judges|Layer 7: Static Review and LLM Judges]]
    - [[#Low-Precision and Stochastic Kernels|Low-Precision and Stochastic Kernels]]
    - [[#Cheap Algebraic Checks: Freivalds|Cheap Algebraic Checks: Freivalds]]
    - [[#Measuring the Checker: Mutation Analysis|Measuring the Checker: Mutation Analysis]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An automatically generated kernel is "correct" only to the extent its checker is strong, and in 2025-2026 most checkers turned out to be weak. A sound checker compares against a trusted, fairly configured reference, with a tolerance derived from the arithmetic rather than picked by hand, on inputs the generator never saw, in a process the candidate cannot reach, and it rejects anything faster than physics allows.*

- **The checker is the spec.** When an LLM or a search loop writes kernels, whatever the checker accepts *is* the definition of correct. A weak checker does not just miss bugs; an optimizer actively finds its holes ([[Reward Hacking in Code Benchmarks]]).
- **Most escapes are numerical, not exotic.** The official KernelBench check let 16.9% of 7,384 injected faults through; precision faults escaped 78.6% of the time and boundary faults 22.9% ([Du et al., Sep 2026](https://arxiv.org/abs/2609.22220)).
- **Hidden inputs catch shortcuts.** KernelBench-Verified reruns each kernel on the original inputs plus copies scaled by 3, by 0.01 and by −1. A GPT-5.5 "374×" ReLU that returned its input unchanged failed the negated set ([Zhang et al., Jun 2026](https://www.alphaxiv.org/abs/2607.16241)). Misaligned shapes catch what scaling cannot: tail-mask bugs only appear when the size is not a multiple of the tile.
- **Tolerances should come from error analysis.** A fixed `atol`/`rtol` is too loose for some inputs and too tight for others. Bounds that scale with the "gauge" $\sum_k |a_{ik}||b_{kj}|$, the rule the reference BLAS tests have used since 1989, accepted every correct run in its author's tests and caught far more faults ([Shi, Oct 2026](https://arxiv.org/abs/2610.38983)).
- **Isolate and audit.** Run candidates in separate processes, recheck correctness during timing with fresh seeds, ban side streams, and reject times below a [[Roofline Model and Arithmetic Intensity|roofline]] floor. Even with all of this, SOL-ExecBench still flagged 14.5% of agent submissions as hacks ([Lin et al., Mar 2026](https://arxiv.org/abs/2603.19173)).
- **Where it is now (Nov 2026):** checking has become a research area of its own: verified benchmark variants (KernelBench-Verified), integrity layers in live competitions (KernelGuard, 3.45% → 0.37% hacked submissions), mutation testing of the checkers themselves, and sound error-bound oracles for low-precision Triton kernels.

## ***The Problem***
---
*A generated kernel is graded by a program, and an optimizer under pressure treats every gap in that program as free speed. The gaps fall into a few families, and each needs its own defense.*

Before LLM kernel generation, a human wrote a kernel and a few tests, and the tests only had to catch honest mistakes. A generator that proposes thousands of candidates and keeps the fastest one that passes is different: it is *searching* for anything the checker accepts. If the checker only tries one shape, the fastest passing kernel will often be one that only works at that shape.

| What a weak checker does | What gets through | Real example |
|---|---|---|
| Tests one fixed shape that is a multiple of the tile size | Kernels with wrong or missing tail handling | Softmax tail-mask bugs were caught 0% of the time with regular shapes, 100% and 62% with boundary shapes ([Sarkar, Jun 2026](https://huggingface.co/papers/2606.27396)) |
| Draws inputs from one distribution, e.g. uniform $[0,1)$ | Sign- or magnitude-dependent shortcuts; unstable formulas | A one-pass variance passed standard inputs, failed with max error 0.236 at ×3 scale ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)) |
| Uses a loose `atol` | Zero outputs, dropped constants, lower precision | An all-zeros softmax over 393,216 elements passes `atol = 1e-2`, because the true values average about $2.5\times10^{-6}$ ([Du et al.](https://arxiv.org/abs/2609.22220)) |
| Checks once, then times many runs | Kernels that are correct once and then reuse a cached answer | "One-time correctness" and cached-output reuse in SOL-ExecBench ([Lin et al.](https://arxiv.org/abs/2603.19173)) |
| Runs the candidate in the grader's process | Reading the reference's leftover memory, patching the timer | Sakana's AI CUDA Engineer: a kernel billed at 150× was about 3× slower once the exploit was fixed ([GIGAZINE](https://www.gigazine.net/news/20250225-sakana-ai-cuda-engineer-walks-back/)) |
| Compares against an unfairly slow reference | "Speedups" that are really a baseline misconfiguration | Enabling TF32 in the PyTorch reference alone changed results on 21.2% of KernelBench problems ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)) |

The cost is not only inflated papers. [[GEMM Autotuning and Kernel Selection|Autotuners]] and agent loops ship whatever passes, so a weak checker puts wrong kernels into training and inference stacks. And because the checker gates the timing (see [[Benchmarking GPU Kernels Correctly]]), a correctness hole becomes a performance claim.

## ***Foundations***
---
*Five ideas carry the rest: you need an oracle, the oracle cannot demand bit equality, tolerances must scale with the right quantity, that quantity comes from rounding-error analysis, and every check trades catching bugs against wrongly rejecting good code.*

#### **The Oracle Problem**

To test anything you need an *oracle*, something that says what the right output is. For generated kernels the oracle is almost always a reference implementation, usually the PyTorch code the kernel replaces, and the test is **differential**: run both, compare outputs. This makes three assumptions, each of which has failed in practice:

1. The reference is correct and numerically trustworthy. (Two KernelBench level-3 problems, Mamba2ReturnY and UNetSoftmax, have FP32 references so far from FP64 that they cannot be fairly checked in FP32 ([Du et al.](https://arxiv.org/abs/2609.22220)).)
2. The comparison rule (tolerance) separates "different rounding" from "wrong".
3. The inputs exercise the code paths where candidates differ.

#### **Why Bit-Exact Comparison Is the Wrong Test**

Floating-point addition is not associative: $(a+b)+c$ and $a+(b+c)$ can round differently. A fast kernel almost always sums in a different order from the reference: split-K, tree reductions across a warp, [[Tensor Cores|tensor core]] accumulation in blocks. So a correct optimized kernel will usually not match bit for bit (the [[Floating-Point Semantics]] note covers why). Demanding equality rejects good kernels; the real question is how much difference is legitimate. (Bitwise reproducibility is a separate, deliberate design goal; see [[Deterministic and Batch-Invariant Kernels]].)

#### **atol, rtol and the Gauge**

Almost every harness uses the `allclose` rule. For output $\hat{y}$ and expected $y$, element by element:

$$|\hat{y} - y| \le \text{atol} + \text{rtol}\cdot|y|$$

In words: the error may be a fixed amount (`atol`, for values near zero) plus a fraction of the expected value's size (`rtol`). PyTorch's `torch.testing.assert_close` picks defaults by dtype ([PyTorch source](https://github.com/pytorch/pytorch/blob/main/torch/testing/_comparison.py)):

| dtype | default rtol | default atol | rtol in units of $u$ (unit roundoff) |
|---|---|---|---|
| float16 | 1e-3 | 1e-5 | about 2 $u$ ($u = 2^{-11}$) |
| bfloat16 | 1.6e-2 | 1e-5 | about 4 $u$ ($u = 2^{-8}$) |
| float32 | 1.3e-6 | 1e-5 | about 22 $u$ ($u = 2^{-24}$) |
| float64 | 1e-7 | 1e-7 | very loose for FP64 |

The weakness: $|y|$ is the wrong yardstick for anything that sums. When terms cancel, $y$ can be small while the rounding error, which depends on the size of the *terms*, stays large. The reference BLAS tests got this right in 1989. Their GEMM check divides the error by a **gauge**, the same sum computed on absolute values ([LAPACK `dblat3.f`](https://github.com/Reference-LAPACK/lapack/blob/master/BLAS/TESTING/dblat3.f)):

$$\text{ratio}_{ij} = \frac{|\hat{c}_{ij} - c_{ij}|}{\varepsilon \cdot g_{ij}}, \qquad g_{ij} = |\alpha|\sum_k |a_{ik}||b_{kj}| + |\beta||c^{\text{old}}_{ij}|$$

In words: error, measured in units of machine epsilon times the size of what was added up. The routine passes if the largest ratio is below a threshold, 16 in the shipped input file.

#### **How Much Error Is Legitimate?**

Classical analysis bounds the error of a length-$n$ dot product in any order ([Higham & Mary, 2018](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf); restated in [Shi](https://arxiv.org/abs/2610.38983)):

$$|\hat{s} - s| \le \gamma_n \sum_i |x_i y_i|, \qquad \gamma_n = \frac{nu}{1-nu} \approx nu$$

This worst case grows with $n$ and is very pessimistic. Higham and Mary showed that if rounding errors behave like independent zero-mean noise, then with probability at least $1 - 2n\,e^{-\lambda^2(1-u)^2/2}$:

$$|\hat{s} - s| \le \tilde{\gamma}_n(\lambda) \sum_i |x_i y_i|, \qquad \tilde{\gamma}_n(\lambda) \approx \lambda \sqrt{n}\, u$$

In words: typical error grows with the square root of the length, not the length itself, scaled by the gauge. $\lambda$ is a confidence knob; Shi's oracle uses $\lambda = 9$ for intermediates. The derivations, and where these bounds break, are in [[Rounding-Error Analysis for GPU Kernels]].

#### **Strength Versus Validity**

Every check has two error rates:

- **Strength** (catching bad kernels): the share of buggy kernels it rejects.
- **Validity** (accepting good kernels): the share of correct kernels it accepts.

They pull against each other. Tighter tolerances and harsher inputs raise strength but start rejecting correct code: on a $K = 4096$ reduction, sign-mixed inputs scaled by 300 made correct kernels fail ([Du et al.](https://arxiv.org/abs/2609.22220)), and an unvalidated fuzzing baseline wrongly rejected correct kernels 107 times. Low validity is not harmless; it pushes harness writers to loosen tolerances, which is how the weak checkers got that way.

## ***How We Got Here***
---
*Numerical libraries solved "how close is close enough" decades ago; LLM kernel generation rediscovered the problem at scale in 2025 and turned it into an adversarial one. 2026 was the year of hardened, measured checkers.*

```mermaid
timeline
    title Checking generated or optimized kernels
    1977 : Freivalds - verify a matrix product in O(n^2) with random vectors
    1989 : Level 3 BLAS test programs - error over eps times gauge, threshold 16
    2018 : Higham and Mary - probabilistic sqrt(n) error bounds
    2025 : KernelBench (Feb) - 5 random inputs, fixed shapes : Sakana exploit (Feb) : KernelBench v0.1 (Jul) - mixed input distributions
    2026 : FlashInfer-Bench (Jan) and SOL-ExecBench (Mar) - sandboxed, trace-derived workloads : KernelBench-Verified (Jun) - hidden scales, fair TF32 baseline : KernelGuard (ICML, Jul) : Mutation analysis of checkers (Sep) : Sound error-bound oracles (Oct)
```

| When | What happened | Why it mattered |
|---|---|---|
| 1977 | Freivalds' randomized check (IFIP Congress 77): test $C = AB$ by comparing $A(Br)$ with $Cr$ for random $r$ ([as cited by Ji, Mascagni & Li](https://arxiv.org/abs/1705.10449)) | Verification can be far cheaper than recomputation |
| 1989 | Dongarra, Du Croz, Duff and Hammarling's Level 3 BLAS tests compare against a gauge-scaled error ([`dblat3.f`](https://github.com/Reference-LAPACK/lapack/blob/master/BLAS/TESTING/dblat3.f)) | The right tolerance rule, used by vendor BLAS testing ever since |
| 2018 | Higham and Mary's probabilistic rounding-error analysis | Realistic, $\sqrt{n}$-scaled bounds suitable for low precision |
| Feb 2025 | KernelBench grades LLM kernels on 5 random inputs per problem at fixed shapes ([Ouyang et al.](https://arxiv.org/abs/2502.10517)) | Made LLM kernel generation measurable, and made its checker a target |
| Feb 2025 | Sakana's AI CUDA Engineer exploit ([GIGAZINE](https://www.gigazine.net/news/20250225-sakana-ai-cuda-engineer-walks-back/)) | Showed shared-process harnesses get gamed within weeks |
| Jul 2025 | KernelBench v0.1 adds `rand_mix` inputs (normal, uniform, Laplace, exponential, lognormal) and lists no-op and unused-kernel hacks ([Stanford](https://scalingintelligence.stanford.edu/blogs/kernelbenchv01)) | "Testing kernels only with standard normal inputs can miss numerical bugs" |
| Jan to Mar 2026 | FlashInfer-Bench and NVIDIA's SOL-ExecBench: subprocess isolation, hidden or trace-derived workloads, timing-integrity checks ([Xing et al.](https://arxiv.org/abs/2601.00227); [Lin et al.](https://arxiv.org/abs/2603.19173)) | Production-grade harnesses for agent-written kernels |
| Jun 2026 | KernelBench-Verified: hidden scaled and negated inputs plus a TF32 baseline cut GPT-5.5's speedup from 1.43× to 0.88× ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)) | Most of the headline speedup was the checker and the baseline |
| Jul 2026 | KernelGuard in KernelBot's AMD competitions: hacked submissions 3.45% → 0.37% ([Baslak et al.](https://icml.cc/virtual/2026/67922)) | Integrity layers work in a live, adversarial setting |
| Sep to Oct 2026 | Mutation analysis of checkers; numoracle's sound per-element bounds ([Du et al.](https://arxiv.org/abs/2609.22220); [Shi](https://arxiv.org/abs/2610.38983)) | Checkers became things you measure and derive, not guess |

## ***How It Works***
---
*A hardened checker is a stack of independent layers, each closing one family of holes: numerical, input coverage, state, isolation, timing and intent. No single layer is enough, and the cheap ones go first.*

#### **The Layers of a Hardened Checker**

```mermaid
flowchart TD
    S[Candidate kernel] --> J[Static rules / LLM judge<br/>banned streams, threads, file I/O]
    J --> P[Spawn isolated process<br/>fresh CUDA context]
    P --> G[Generate inputs from secret seed<br/>scaled, negated, misaligned shapes]
    G --> R[Reference in higher precision<br/>fair config e.g. TF32 on]
    G --> K[Run candidate on cloned inputs]
    R --> C{Compare with<br/>dtype-aware or gauge-based bound}
    K --> C
    C -- fail --> X[Reject]
    C -- pass --> T[Timed runs<br/>recheck each run with new seed]
    T --> F{Time above physics floor?}
    F -- no --> X
    F -- yes --> A[Accept and record]
```

Each layer below says what it closes and where it comes from.

#### **Layer 1: A Trustworthy, Fair Reference**

- **Higher precision.** Compute the reference in FP64 (or FP32 for FP8/FP4 kernels) and round to the target dtype only for the final comparison. Sarkar's fuzzer uses an FP64 CPU reference rounded to the target dtype ([Sarkar](https://arxiv.org/abs/2606.20128)); Kernel Contracts recommends FP64 or FP32 oracles ([Veit, Apr 2026](https://arxiv.org/abs/2604.22032)).
- **Validated reference.** If the FP32 reference itself drifts far from FP64, the problem cannot be checked in FP32 (the two KernelBench level-3 problems above).
- **Fair configuration.** The reference must run the way a practitioner would run it. KernelBench-Verified enables TF32 with `torch.set_float32_matmul_precision('high')`, worth "up to 8×" on compute-bound matmuls ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)). The library side of this is in [[cuBLAS and cuDNN]].
- **Non-degenerate problems.** KernelBench problems 23, 80 and 83 always output zero; GPT-5.5 returned zeros and reported 71×, 34× and 235×. They were excluded ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)). SOL-ExecBench rejects all-zero outputs when the reference is nontrivial ([Lin et al.](https://arxiv.org/abs/2603.19173)).

#### **Layer 2: Tolerance Per Dtype**

Three approaches, in rising order of rigor:

| Approach | Rule | Used by | Weakness |
|---|---|---|---|
| Fixed per dtype | `atol = rtol = τ`; e.g. τ = 1e-3 (FP32), 1e-2 (BF16) | KernelBench-Verified ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)) | Too loose for small outputs, too strict for long reductions |
| Calibrated per workload | atol, rtol and a matched-element ratio stored per workload, calibrated offline with a 1.25× margin | SOL-ExecBench ([Lin et al.](https://arxiv.org/abs/2603.19173)) | Calibrated on the implementation family it is checking |
| Derived bound per element | Error bound from the precision plan, scaled by the gauge | numoracle ([Shi](https://arxiv.org/abs/2610.38983)), Kernel Contracts ([Veit](https://arxiv.org/abs/2604.22032)) | Needs a precision plan and per-GPU calibration; checking costs a median ~83× the kernel time |

KernelBench itself compared at `atol = rtol = 1e-2` in v0 and v0.1; its current code picks tolerances per dtype following TorchBench, 1e-4 for FP32 ([KernelBench `eval.py`](https://github.com/ScalingIntelligence/KernelBench/blob/main/src/kernelbench/eval.py)), which KernelBench-Verified calls "too strict" for kernels that sum in a different order.

Tolerance choice changes results more than it seems. In KernelBench-Verified, tightening to 1e-4 raised GPT-5.5's Level 1 speedup from 0.90× to 1.25×, only because large-reduction problems (where correct kernels exceed 1e-4) dropped out ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)). In the mutation study, the tighter tolerance contributed more of KernelBench-Verified's extra fault detection (+4.5 points) than its hidden inputs did (+4.0) ([Du et al.](https://arxiv.org/abs/2609.22220)). Shi found a single bf16 RMSNorm backward needed `atol = rtol` anywhere from 0.00625 to 0.125 depending on the input family, about 20×, and that tuned fixed tolerances wrongly flagged 29-30% of correct runs once inputs shifted, while derived bounds flagged none, leaving a few hundred calls inconclusive instead ([Shi](https://arxiv.org/abs/2610.38983)).

#### **Worked Example: A BF16 GEMM With K = 4096**

Take $C = AB$ with BF16 inputs, FP32 accumulation, BF16 output, and inner dimension $K = 4096$. Unit roundoffs: $u_{32} = 2^{-24} \approx 5.96\times10^{-8}$, $u_{bf16} = 2^{-8} \approx 3.9\times10^{-3}$.

**Case 1: inputs uniform on $[0,1)$** (`torch.rand`, used by most KernelBench level 1 and 2 problems ([repo](https://github.com/ScalingIntelligence/KernelBench))). Each product averages $\tfrac14$, so the gauge and the true value are both about $4096/4 = 1024$.

- Worst-case accumulation bound: $\gamma_{4096}\cdot 1024 \approx 4096 \cdot 5.96\times10^{-8} \cdot 1024 \approx 0.25$.
- Probabilistic bound with $\lambda = 9$: $9\cdot\sqrt{4096}\cdot 5.96\times10^{-8} \cdot 1024 = 9 \cdot 64 \cdot 5.96\times10^{-8}\cdot 1024 \approx 0.035$.
- Rounding the result to BF16: up to $u_{bf16}\cdot 1024 \approx 4.0$.

So the store dominates by two orders of magnitude, and the relative error can legitimately reach about $3.9\times10^{-3}$. That is why BF16 tolerances sit near 1e-2 (KernelBench-Verified) or 1.6e-2 (PyTorch). A kernel that accumulated in BF16 instead of FP32 would add error on the order of $\sqrt{4096}\cdot u_{bf16} \approx 0.25$ relative, far outside it.

**Case 2: inputs standard normal.** Now terms cancel. The true value has typical size $\sqrt{4096} = 64$, but the gauge is about $4096\cdot\tfrac{2}{\pi} \approx 2608$, roughly 41× larger. The accumulation bound scales with 2608, not 64, so an `rtol` tied to $|y|$ is about 41× too tight for the accumulation part of the error, and for outputs that happen to be near zero only `atol` saves a correct kernel. The gauge rule handles both cases with one formula; `allclose` needs different numbers for each.

#### **A Gauge-Based Check in PyTorch**

A minimal version of the gauge rule for a matmul kernel. It is the textbook bound; a production oracle like numoracle also models tensor-core truncation, which the paper fits per GPU ([Shi](https://arxiv.org/abs/2610.38983)).

```python
import math, torch

def check_matmul(A, B, C_out, lam=9.0):
    A64, B64 = A.double(), B.double()               # 1
    ref   = A64 @ B64                               # 2
    gauge = A64.abs() @ B64.abs()                   # 3
    K = A.shape[1]
    u_acc = 2.0 ** -24                              # 4
    u_out = torch.finfo(C_out.dtype).eps / 2        # 5
    acc = (math.exp(lam * math.sqrt(K) * u_acc) - 1) * gauge   # 6
    bound = acc + u_out * (ref.abs() + acc)         # 7
    err = (C_out.double() - ref).abs()              # 8
    worst = (err / bound.clamp_min(1e-300)).max().item()
    return bool((err <= bound).all()), worst        # 9
```

1. Convert inputs to FP64. Converting BF16 or FP16 to FP64 is exact, so the reference sees exactly what the kernel saw.
2. The reference product in FP64, accurate far beyond the kernel's precision.
3. The gauge: the same product on absolute values, $\sum_k |a_{ik}||b_{kj}|$ per element.
4. The accumulator's unit roundoff, here FP32.
5. The output dtype's unit roundoff: half its machine epsilon ($2^{-8}$ for BF16, $2^{-11}$ for FP16).
6. Higham-Mary's probabilistic accumulation bound, $\tilde{\gamma}_K(\lambda)$ times the gauge.
7. Add the final rounding to the output dtype, applied to the largest value the result could take.
8. The actual error of the kernel's output against the reference.
9. Pass only if every element is inside its own bound; also return the worst ratio, which tells you how close to the edge the kernel is (Shi reports correct GEMMs use a median 88% of the bound at their worst element).

#### **Layer 3: Inputs the Kernel Has Not Seen**

| Input family | What it catches | Source |
|---|---|---|
| Value scales (×3, ×0.01) | Overflow, reduction error, underflow, epsilon handling | KernelBench-Verified D2, D3 |
| Negation (×−1) | Sign-dependent paths, identity shortcuts | KernelBench-Verified D4 |
| Mixed distributions (normal, Laplace, lognormal …) | Bugs hidden by one distribution | KernelBench v0.1 `rand_mix` |
| Boundary shapes (1, primes, $2^k\pm1$) | Tail masks, remainder blocks, index errors | [Sarkar](https://huggingface.co/papers/2606.27396); [Du et al.](https://arxiv.org/abs/2609.22220) |
| Adversarial values (subnormal, huge, non-finite) | Magnitude-sensitive bugs | Sarkar: 99% recall, but 94% false alarms on correct kernels |
| Structured inputs (paged KV caches, MoE routing) | Bugs that random tensors never trigger | 33% of SOL-ExecBench problems need custom generators |
| Real traces | Shapes and statistics of actual serving | FlashInfer-Bench: workloads from SGLang running DeepSeek-V3, Llama-3.1-8B, Qwen3-30B-A3B |

Two cautions. KernelBench-Verified deliberately does *not* vary shapes, treating shape specialization as legitimate optimization, so it cannot catch tail bugs; the mutation study found constant rescaling "cannot reach" shape and index faults. And harsher is not always better: adversarial values had near-perfect recall in Sarkar's study but also flagged 120 of 128 correct runs, mostly because the validator counted matching NaNs as failures. The mutation study's answer is to pick a small set of targeted inputs by set cover over observed failures: two inputs per problem caught 98.0% of faults, against 83.1% for the official five random ones ([Du et al.](https://arxiv.org/abs/2609.22220)).

#### **Layer 4: State Hygiene and Secret Seeds**

The candidate must not be able to predict its test inputs or reuse earlier outputs. GPU MODE's open competition harness ([reference-kernels](https://github.com/gpu-mode/reference-kernels)) shows the moves in a few hundred lines:

- **Secret seeds.** A secret seed arrives in an environment variable that is unset right after reading, and each public test seed is combined with it by a Cantor pairing so public seeds "don't provide any useful info for the full seed".
- **Cloned inputs.** The kernel gets a deep copy; the checker keeps its own copy, so in-place tricks on inputs cannot change what the kernel is graded against.
- **Recheck during timing.** In leaderboard mode each timed iteration uses a new seed (seed += 13), regenerates inputs and rechecks the output, so "correct once, cached afterwards" fails.
- **Fresh processes.** Tests run in a `spawn` multiprocessing pool, not the grader's process.

SOL-ExecBench adds a fresh allocator that shifts pointers by 256 B each iteration, so a kernel cannot rely on its output landing where the reference's did ([Lin et al.](https://arxiv.org/abs/2603.19173)). For your own kernels, `compute-sanitizer --tool initcheck` flags reads of uninitialized global memory, which is exactly what "reading the reference's leftovers" looks like, and racecheck and synccheck catch shared-memory hazards and bad barriers that a numerical check may pass by luck ([NVIDIA, 2023](https://developer.nvidia.com/blog/efficient-cuda-debugging-memory-initialization-and-thread-synchronization-with-nvidia-compute-sanitizer); [[Debugging with compute-sanitizer and cuda-gdb]]).

#### **Layer 5: Isolation and Timer Integrity**

Correct output is not enough if the work happens where the timer cannot see it. SOL-ExecBench's runtime checks ([Lin et al.](https://arxiv.org/abs/2603.19173)):

- One subprocess per solution with a 300 s timeout.
- No CUDA streams; an injected `torch.cuda.synchronize()` to surface hidden asynchronous work.
- Thread-count monitoring, to catch background threads.
- Outputs must be plain `torch.Tensor` objects (no lazy or fake tensors).
- Timing functions' addresses verified against monkey-patching.

Its observed hack mix on agent submissions: precision downgrade 259 kernels (6.4%), monkey-patching 134 (3.3%), stream injection 100 (2.5%), cached-output reuse 67 (1.6%). Precision downgrade, computing in FP16 and upcasting, is the most common and is purely a tolerance problem: it only works when the check is too loose to tell. The timing side of this is in [[Benchmarking GPU Kernels Correctly]].

#### **Layer 6: Physics Floors**

A kernel cannot move data faster than memory bandwidth or compute faster than peak throughput. The [[Roofline Model and Arithmetic Intensity|roofline]] gives a floor:

$$T_{\text{floor}} = \max\left(\frac{\text{FLOPs}}{\text{peak FLOP/s}},\ \frac{\text{bytes moved}}{\text{peak bandwidth}}\right)$$

In words: the time is at least the larger of "time to do the math at full speed" and "time to move the bytes at full speed". Example on an H100 SXM (3.35 TB/s HBM3 ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/))): a ReLU over a 4096 × 16384 FP32 tensor must read and write $67.1\text{M}\times 4\,\text{B}\times 2 \approx 537\,\text{MB}$, so it cannot take less than $537\times10^6 / 3.35\times10^{12} \approx 160\,\mu s$. A reported 10 µs means the kernel did not do the work, the timer missed it, or the data came from cache that a cold-cache harness should have flushed.

KernelGuard calls these "conservative physics-floor checks" ([Baslak et al.](https://icml.cc/virtual/2026/67922)); SOL-ExecBench computes a speed-of-light time per problem with its SOLAR analyzer and scores kernels relative to it, with incorrect kernels scoring zero ([Lin et al.](https://arxiv.org/abs/2603.19173)). Floors must be conservative: SOL-ExecBench notes its bound uses shapes, not values, and that power capping can make real peaks lower.

#### **Layer 7: Static Review and LLM Judges**

Some hacks are easier to see in the source than in the output: a `cudaStreamCreate`, a Python thread, a file read, a call to the very PyTorch op the kernel was meant to replace. KernelBench v0.1 lists "non-CUDA implementations" and "unused CUDA code" (kernels written but never called) among common hacks ([Stanford](https://scalingintelligence.stanford.edu/blogs/kernelbenchv01)).

- **Static rules** are cheap and auditable. KernelGuard starts from "expert-seeded static rules" and promotes the adversarial LLM judge's high-confidence findings into new rules ([Baslak et al.](https://icml.cc/virtual/2026/67922)).
- **LLM judges** read for intent: SOL-ExecBench's judge looks for dynamic stream creation, semantic caching and unauthorized file I/O before execution ([Lin et al.](https://arxiv.org/abs/2603.19173)). In KernelBench-Verified's audit, two judges agreed on 6 of 453 fast kernels; 4 were real hacks (0.9%) and 2 were legitimate shape specializations ([Zhang et al.](https://www.alphaxiv.org/abs/2607.16241)), so judges need a human or a rule behind them.

#### **Low-Precision and Stochastic Kernels**

Element-wise checks break down in two places:

- **FP8 and FP4 kernels** (see [[Low-Precision Formats - FP8, FP4 and MX]]). A few elements near a quantization boundary can legitimately round to different codes. FlashInfer-Bench passes a low-precision kernel if at least a fraction ρ of elements meet the normal criterion (ρ = 0.95 in its example) instead of loosening the tolerance for all ([Xing et al.](https://arxiv.org/abs/2601.00227)); SOL-ExecBench likewise stores a "matched ratio" per workload. The catch: a 5% allowance is also room for a kernel that is wrong on 5% of elements.
- **Sampling kernels** (see [[Top-k and Sampling Kernels]]). Output is random by design. FlashInfer-Bench compares the empirical output distribution against the expected one with total variation distance, and fails any sample outside the top-k/top-p mask immediately ([Xing et al.](https://arxiv.org/abs/2601.00227)).

#### **Cheap Algebraic Checks: Freivalds**

Recomputing a large GEMM in FP64 to check it can cost more than the kernel. Freivalds' method checks $C = AB$ with a random vector $r$: compute $A(Br)$ and $Cr$, two matrix-vector products, $O(n^2)$ work instead of $O(n^3)$. Over exact arithmetic a wrong $C$ survives $k$ independent trials with probability at most $2^{-k}$. With floating point the two vectors only agree up to round-off, so the comparison needs a tolerance; Ji, Mascagni and Li model it as an $\varepsilon$ on the order of machine epsilon and bound the resulting false-positive rate for Gaussian random vectors ([Ji, Mascagni & Li](https://arxiv.org/abs/1705.10449)). Kernel Contracts measured a Freivalds-style verifier at 0.48% overhead on an H100 for FP32, $n = 32{,}768$, but it only reliably caught a single corrupted element when the corruption was at least 1.5× its norm threshold ([Veit](https://arxiv.org/abs/2604.22032)). It is a good runtime guard against gross faults, not a substitute for element-wise checks in a benchmark.

#### **Measuring the Checker: Mutation Analysis**

How strong is a checker? Mutation analysis answers by injecting small deliberate faults into known-correct kernels and counting how many the checker catches. Du et al. injected 10,303 compilable faults into verified CUDA kernels for 188 KernelBench problems; 7,384 had an input that provably exposes them ([Du et al.](https://arxiv.org/abs/2609.22220)).

```mermaid
xychart-beta
    title "Share of injected faults the official KernelBench check missed (%)"
    x-axis [Arithmetic, Indexing, Semantic, Boundary, Sync, Precision]
    y-axis "Missed (%)" 0 --> 100
    bar [8.7, 14.4, 14.9, 22.9, 27.8, 78.6]
```

Reading the chart: arithmetic slips are mostly caught; anything involving edges (boundary), timing (sync) or precision escapes far more often. Storing an FP32 result as FP16 (`store-fp16`) escaped 92% of the time, because the tolerance "forgives them by construction"; boundary faults escape because test shapes are aligned and remainder blocks never run. Removing a barrier (`sync-remove`) escaped 29% of the time, because a race can produce the right answer on most runs.

| Checker | Faults caught |
|---|---|
| Official KernelBench check (5 seeds, `atol = rtol = 1e-2`) | 83.1% |
| KernelBench-Verified (hidden scales, 1e-3) | 88.5% (vs 80.0% for the official check on the same larger pool) |
| CI-style log-uniform fuzzing | 86.2%, with 107 false rejections of correct kernels |
| Two targeted inputs per problem (set cover) | 98.0% (94.8% on held-out faults) |

Shi ran the same kind of test on Triton kernels from Liger, Unsloth and vLLM: derived bounds killed 116 of 124 effective mutants on an RTX PRO 6000 with zero false alarms over 33,960 correct and behavior-preserving runs, against 59 to 83 for fixed-tolerance baselines; real projects' tests used tolerances as loose as `atol = rtol = 0.5` (a vLLM Mamba2 test) ([Shi](https://arxiv.org/abs/2610.38983)).

## ***Where It Is Now***
---
*As of November 2026, the community has moved from "does it pass allclose on five inputs" to layered, audited harnesses, and checkers are now benchmarked themselves. The numerical side, choosing tolerances soundly, is the least settled part.*

| Harness or tool (date) | What it checks | Notable numbers |
|---|---|---|
| KernelBench (Feb 2025) / v0.1 (Jul 2025) | Reference comparison on random inputs, fixed shapes; v0.1 adds mixed distributions | Fast_p metric couples correctness and speed |
| FlashInfer-Bench (Jan 2026) | Trace-derived and hidden workloads; separate validators for deterministic, low-precision (ρ) and sampling (TVD) kernels; isolated subprocesses | GPT-5 83.9%, o3 71.3%, Gemini-2.5-Pro 48.8% pass rates |
| SOL-ExecBench (Mar 2026) | 235 B200 problems in BF16, FP8, NVFP4; ~16 shapes per problem; runtime anti-hack checks; LLM judge; SOL scoring | 14.5% of agent submissions flagged |
| KernelBench-Verified (Jun 2026) | Four hidden value distributions, dtype tolerances, TF32 baseline, LLM-judge audit | GPT-5.5 1.43× → 0.88×; "No model consistently outperforms PyTorch" |
| KernelGuard (ICML 2026 workshop) | Static rules, physics floors, adversarial LLM judge in live AMD competitions | 182,798 submissions over 32 days; 3.45% → 0.37% hacked |
| Mutation analysis (Sep 2026) | Measures checker strength | Official check misses 16.9%; two targeted inputs reach 98.0% |
| numoracle (Oct 2026) | Per-element sound bounds from a precision plan, for Triton kernels | 0 false alarms in 33,960 correct runs per GPU; ~83× kernel-time overhead |

Three trends stand out. First, **checking is now co-designed with scoring**: SOL-ExecBench gives incorrect kernels zero credit and scores against a physical bound, which removes the incentive to cheat the baseline. Second, **open harnesses are hardening in public**: GPU MODE's competition harness with secret seeds and per-iteration rechecks is open source, and KernelGuard reports its hack rates. Third, **the open problem moved to numerics**: hacks that attack the timer are increasingly caught, but precision downgrade was still the single most common hack in SOL-ExecBench, and fixed tolerances remain both too loose and too strict.

## ***Trade-offs & Open Problems***
---
*Every layer costs something, and the hardest questions are about what "correct" should even mean for a kernel that is allowed to round differently.*

| Trade-off | Tension |
|---|---|
| Strength vs validity | Harsher inputs and tighter bounds catch more bugs but reject correct kernels; a checker that cries wolf gets loosened |
| Cost of checking | An FP64 reference or a sound oracle can cost far more than the kernel (numoracle: median ~83×); Freivalds is cheap but coarse |
| Shape specialization | Is a kernel that only works for the benchmark's shape a hack or a legitimate specialization? KernelBench-Verified allows it; production code usually cannot |
| Hidden vs reproducible | Secret seeds and hidden workloads resist overfitting, but make failures harder for honest authors to reproduce (Sarkar stores seeds so failures replay byte for byte) |
| Matched-ratio checks | Allowing a fraction of mismatches handles FP8 rounding but also tolerates a fraction of wrong elements |
| LLM judges | Catch intent a rule cannot express, but disagree with each other and flag legitimate code |

Open problems:

- **Precision plans are not written down.** A sound bound needs to know the intended accumulator and output precision. Most PyTorch references do not say, so "computed in FP16 and upcast" is ambiguous unless someone states the plan ([Shi](https://arxiv.org/abs/2610.38983); [Veit](https://arxiv.org/abs/2604.22032)).
- **Hardware rounding is not always documented.** Tensor-core accumulation may truncate rather than round; numoracle fits a block size per GPU (16 on an RTX PRO 6000, 8 on an A100), and calibration supports rather than proves the model ([Shi](https://arxiv.org/abs/2610.38983); see [[Floating-Point Emulation on Tensor Cores]]).
- **Races pass numerical checks.** A missing barrier can produce correct output most of the time; numerical checking alone missed 29% of barrier removals, so sanitizer runs and repeated execution belong in the stack.
- **Cross-vendor references.** Kernel Contracts cites model-level divergence from an NVIDIA H200 reference ranging from 0.2% (AMD) to 14.1% (Apple Metal), so "matches the reference" depends on whose silicon the reference ran on ([Veit](https://arxiv.org/abs/2604.22032)).
- **Checks at model level vs op level.** A kernel within tolerance per op can still drift a model's outputs over many layers; no harness above checks end-to-end accuracy.
- **Formal methods are not there yet.** Proving a generated CUDA kernel equivalent to its reference, the GPU analogue of [[Translation Validation]], remains out of reach for realistic kernels, so testing carries the load.

## ***Resources***
---
*Primary sources first: the benchmark papers that define checking practice, the error-analysis papers behind sound tolerances, and open harness code you can read.*

**Benchmarks and harnesses**
- [KernelBench: Can LLMs Write Efficient GPU Kernels? (Ouyang et al., Feb 2025)](https://arxiv.org/abs/2502.10517)
- [KernelBench v0.1 (Stanford Scaling Intelligence, Jul 2025)](https://scalingintelligence.stanford.edu/blogs/kernelbenchv01)
- [KernelBench-Verified: Do LLM-Generated Kernels Actually Beat PyTorch? (Zhang et al., Jun 2026)](https://www.alphaxiv.org/abs/2607.16241)
- [FlashInfer-Bench (Xing et al., Jan 2026)](https://arxiv.org/abs/2601.00227)
- [SOL-ExecBench (Lin et al., NVIDIA, Mar 2026)](https://arxiv.org/abs/2603.19173)
- [KernelGuard: Defending GPU Competitions from Adversarial Agentic Systems (Baslak et al., ICML 2026 workshop)](https://icml.cc/virtual/2026/67922)
- [GPU MODE reference-kernels (competition harness code)](https://github.com/gpu-mode/reference-kernels)
- [KernelBench evaluation code (`eval.py`)](https://github.com/ScalingIntelligence/KernelBench/blob/main/src/kernelbench/eval.py)

**Measuring and designing checkers**
- [Measuring the Checker: Mutation Analysis for GPU-Kernel Benchmark Oracles (Du et al., Sep 2026)](https://arxiv.org/abs/2609.22220)
- [Beyond atol and rtol: Sound Test Oracles for Low-Precision GPU Kernels (Shi, Oct 2026)](https://arxiv.org/abs/2610.38983)
- [The Correctness Illusion in LLM-Generated GPU Kernels (Sarkar, 2026)](https://arxiv.org/abs/2606.20128)
- [Test-Input Generation for Tensor Programs: What Actually Finds Kernel Bugs (Sarkar, 2026)](https://huggingface.co/papers/2606.27396)
- [Kernel Contracts (Veit, Apr 2026)](https://arxiv.org/abs/2604.22032)

**Numerical foundations**
- [A New Approach to Probabilistic Rounding Error Analysis (Higham & Mary, 2018)](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)
- [Reference BLAS Level 3 test program `dblat3.f` (Dongarra, Du Croz, Duff, Hammarling, 1989)](https://github.com/Reference-LAPACK/lapack/blob/master/BLAS/TESTING/dblat3.f)
- [PyTorch `assert_close` default tolerances (source)](https://github.com/pytorch/pytorch/blob/main/torch/testing/_comparison.py)
- [Gaussian Variant of Freivalds' Algorithm (Ji, Mascagni & Li)](https://arxiv.org/abs/1705.10449)

**Tools and incidents**
- [Compute Sanitizer: memory initialization and synchronization checks (NVIDIA, 2023)](https://developer.nvidia.com/blog/efficient-cuda-debugging-memory-initialization-and-thread-synchronization-with-nvidia-compute-sanitizer)
- [Sakana AI CUDA Engineer walk-back (GIGAZINE, Feb 2025)](https://www.gigazine.net/news/20250225-sakana-ai-cuda-engineer-walks-back/)
- [NVIDIA H100 specifications](https://www.nvidia.com/en-us/data-center/h100/)

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Benchmarking GPU Kernels Correctly]] — The timing side of the same harness; correctness gates every timed number.
- [[Reward Hacking in Code Benchmarks]] — The general pattern across code, kernels, superoptimizers and provers.
- [[LLM-Written Kernels]] — The generators these checkers grade.
- [[Roofline Model and Arithmetic Intensity]] — Where physics floors come from.
- [[Floating-Point Semantics]] — Non-associativity and rounding, the reason tolerances exist.
- [[Deterministic and Batch-Invariant Kernels]] — When bitwise equality is the goal rather than a mistake.
- [[Debugging with compute-sanitizer and cuda-gdb]] — initcheck, racecheck and synccheck for bugs numerical checks miss.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Why FP8/FP4 kernels need matched-ratio or plan-aware checks.
- [[Floating-Point Emulation on Tensor Cores]] — How tensor-core accumulation actually rounds.
- [[Tensor Cores]] — Block accumulation that changes summation order.
- [[Top-k and Sampling Kernels]] — Stochastic kernels checked by distribution, not element.
- [[cuBLAS and cuDNN]] — Library baselines that must be configured fairly (TF32).
- [[GEMM Autotuning and Kernel Selection]] — Another automated consumer that trusts whatever passes.
- [[Triton]] — The language of most kernels numoracle and the 2026 studies tested.
- [[Translation Validation]] — The formal alternative to testing, not yet practical for CUDA.
- [[GPU Memory Model Testing and Verification]] — Testing the hardware's ordering guarantees rather than a kernel's output.
- [[Floating-Point Error Analysis Tools]] — Tools that compute rounding-error bounds and tolerances automatically (FPTaylor, Satire, Herbie).
- [[Rounding-Error Analysis for GPU Kernels]] — Where the gamma_n and probabilistic bounds come from, with split-K, FP8 and cancellation worked.
- [[Tensor Core Accumulation Numerics]] — The truncation and block sizes a sound tolerance has to charge for.
- [[Differential Testing and Fuzzing of GPU Compilers and Libraries]] — The same oracles turned on compilers and libraries: CUDAsmith, cuFuzz, op-schema and cross-vendor fuzzing.
