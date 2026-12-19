---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - floating-point
  - reproducibility
  - determinism
  - reduction
  - numerical-analysis
status: complete
sources:
  - https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-229.html
  - https://bebop.cs.berkeley.edu/reproblas
  - https://researchr.org/publication/DemmelN13
  - https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl
  - https://nvidia.github.io/cccl/unstable/cub/determinism.html
  - https://github.com/NVIDIA/cccl/blob/main/cub/cub/detail/rfa.cuh
  - https://github.com/NVIDIA/cccl/blob/main/cub/cub/device/dispatch/dispatch_reduce_deterministic.cuh
  - https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf
  - https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf
  - https://en.wikipedia.org/wiki/Kahan_summation_algorithm
  - https://en.wikipedia.org/wiki/Pairwise_summation
  - https://docs.nvidia.com/cuda/floating-point/
  - https://www.pdc.kth.se/~riakymch/pubs/ex14.pdf
  - https://hgpu.org/?p=11467
  - https://arxiv.org/pdf/1505.05571
  - https://esploro.umontpellier.fr/esploro/outputs/conferenceProceeding/Reproducible-floating-point-atomic-addition-in-data-parallel/9936655309311
  - https://scispace.com/papers/spfp-speed-without-compromise-a-mixed-precision-model-for-3h44lt5ihb
  - https://ambermd.org/gpus14/index.htm
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC3348677
  - https://docs.openmm.org/7.6.0/developerguide/07_cuda_platform.html
  - https://par.nsf.gov/biblio/10089378
  - https://www.open-std.org/JTC1/SC22/WG14/www/docs/n2274.pdf
  - https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/obtaining-numerically-reproducible-results.html
  - https://arxiv.org/pdf/2408.05148
  - https://arxiv.org/html/2510.09180v1
  - https://nvidia.github.io/warp/v1.19/user_guide/execution_and_performance/deterministic_execution.html
  - https://arxiv.org/pdf/2603.20421
  - https://arxiv.org/html/2606.00279v2
  - https://arxiv.org/pdf/2609.25624v1
  - https://www.nvidia.com/en-eu/data-center/h200/
created: 2026-11-29
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Accurate Is Not the Same as Reproducible|Accurate Is Not the Same as Reproducible]]
    - [[#Error Bounds for the Usual Orders|Error Bounds for the Usual Orders]]
    - [[#Worked Example - A GPU Reduction Is Nearly Pairwise|Worked Example - A GPU Reduction Is Nearly Pairwise]]
    - [[#Error-Free Transformations|Error-Free Transformations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Families of Methods|Four Families of Methods]]
    - [[#Compensated Sums on a GPU|Compensated Sums on a GPU]]
    - [[#Binned Accumulators - The Demmel-Nguyen Idea|Binned Accumulators - The Demmel-Nguyen Idea]]
    - [[#Inside CCCL's RFA|Inside CCCL's RFA]]
    - [[#Worked Example - Binned vs Recursive on an Ill-Conditioned Sum|Worked Example - Binned vs Recursive on an Ill-Conditioned Sum]]
    - [[#Exact Sums - Superaccumulators|Exact Sums - Superaccumulators]]
    - [[#Fixed-Point Accumulation and Deterministic Atomics|Fixed-Point Accumulation and Deterministic Atomics]]
    - [[#Why the Cost Is Small - The Roofline View|Why the Cost Is Small - The Roofline View]]
    - [[#Choosing a Method|Choosing a Method]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A sum is reproducible when it gives the same bits however the work is split, ordered or scheduled. Fixing the order (a fixed tree) gets you reproducibility on one configuration; making the arithmetic itself order-free (binned, exact or fixed-point accumulators) gets it everywhere.*

- **The cause is rounding, not concurrency.** Every float addition rounds, and the grouping decides which roundings happen. Change the reduction tree, the grid size, the GPU model or the use of atomics and the low bits change ([NVIDIA floating-point guide](https://docs.nvidia.com/cuda/floating-point/); [[Deterministic and Batch-Invariant Kernels]]).
- **Accuracy and reproducibility are different goals.** Pairwise and compensated (Kahan, Sum2) sums are far *more accurate* than a left-to-right loop, but still order-dependent in the last bits. Only an accumulator whose result does not depend on order at all gives the same bits on every machine.
- **Binned accumulators are the practical answer.** Demmel and Nguyen split the exponent range into fixed-width bins so that adds inside a bin are exact. ReproBLAS uses a 6-word accumulator, about $9n$ flops for $n$ summands, with error at most $n \cdot 2^{-80}\max|x_j| + 7\epsilon\,|\sum x_j|$ in double ([Ahrens, Demmel and Nguyen, TOMS 2020](https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf)).
- **CCCL ships one on the GPU.** `cub::DeviceReduce` with `determinism::gpu_to_gpu` uses a Reproducible Floating-point Accumulator (RFA): 3 bins by default, bin width 40 bits for `double` and 13 for `float`, one accumulator per thread block, then a single-tile combine. On an H200 it costs 20 to 30% at large sizes ([NVIDIA, Mar 2026](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl); [rfa.cuh](https://github.com/NVIDIA/cccl/blob/main/cub/cub/detail/rfa.cuh)).
- **Exact and fixed-point routes also exist.** Superaccumulators keep the exact sum (Neal: under 2x a plain serial sum; Collange et al.: no extra cost on large GPU sums with dynamic range up to 90 orders of magnitude). Molecular dynamics codes (AMBER's SPFP, OpenMM) accumulate forces in 64-bit fixed point so that integer atomics give the same bits in any order.
- **Where it is now (Nov 2026).** Reproducible *reductions* are a solved, shipped primitive. Reproducible *matmul* across GPU models is not: tensor cores sum inside each MMA with architecture-specific fixed-point windows and truncation, so 2026 work either avoids tensor cores (ReproFuse), fixes the order in software (batch-invariant kernels, TBIK), or emulates each GPU's rounding on a CPU to verify results (Hawkeye, MLSys 2026).

## ***The Problem***
---
*A parallel sum has no single "right" order. Every split of the work is a different bracketing of the same sum, and each bracketing can give different bits. That is a problem whenever someone compares two runs.*

Take a vector of floats and sum it on a GPU. The answer depends on:

| What changes | Why the bits change |
|---|---|
| Grid size or block size | Each thread sums a different slice serially before the tree starts ([[Parallel Reduction and Scan]]) |
| Atomic adds | The order partial sums reach the counter depends on scheduling ([[CUDA Memory Model and Atomics]]) |
| GPU model or SM count | Libraries tune grid size per GPU; cuBLAS promises the same bits only on the same architecture and SM count ([[Deterministic and Batch-Invariant Kernels]]) |
| Number of GPUs or ranks | A cross-GPU reduction adds levels to the tree ([[Tensor-Parallel-Invariant Collectives]]) |
| FMA contraction | `a*b + s` as one fused op rounds once; as two ops it rounds twice ([NVIDIA floating-point guide](https://docs.nvidia.com/cuda/floating-point/)) |
| Library version | A new tuning policy changes the tree ([CCCL determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html)) |

The differences are tiny, often one unit in the last place (ulp), but they matter:

- **Testing and debugging.** A golden-output test fails on a new GPU with no bug present. A rare failure cannot be replayed.
- **Science and regulated results.** A climate or MD run that cannot be reproduced bit for bit on another machine is hard to audit. Shanmugavelu et al. (ORNL, CSCS) found that in a GraphSAGE experiment "all 1,000 models had a unique set of model weights" because of atomic-based scatter ([arXiv 2408.05148](https://arxiv.org/pdf/2408.05148)).
- **Distributed agreement.** If two GPUs must agree on a value (a convergence test, a branch, a sampled token), they must compute the same bits, or they take different branches.
- **Verification.** An auditor re-running a model's computation wants to check bit-for-bit, not "close enough" ([Hawkeye](https://arxiv.org/pdf/2603.20421)).

The question this note answers: how do you make a sum give the same bits regardless of order, and what does it cost on a GPU?

## ***Foundations***
---
*Three ideas carry the topic: accuracy and reproducibility are separate properties; each summation order has a known worst-case error; and a few "error-free" operations let you capture exactly what rounding threw away.*

### Accurate Is Not the Same as Reproducible

A float has a fixed number of significant bits ($p = 24$ for FP32, $53$ for FP64), so each add rounds to the nearest representable value. The **unit roundoff** $u = 2^{-p}$ bounds the relative error of one rounding: $2^{-24} \approx 5.96\times10^{-8}$ in FP32 and $2^{-53} \approx 1.11\times10^{-16}$ in FP64.

**Worked example in FP32.** Sum $2^{25} = 33{,}554{,}432$ ones.

- **Left to right:** the running total reaches $2^{24} = 16{,}777{,}216$. The next value, $16{,}777{,}217$, is exactly halfway between the two neighbouring FP32 numbers $16{,}777{,}216$ and $16{,}777{,}218$, and round-half-to-even picks $16{,}777{,}216$. Every later add does the same, so the loop returns $16{,}777{,}216$: **half the true answer**.
- **Pairwise (a tree):** every partial sum is a power of two, all exactly representable, so the tree returns $33{,}554{,}432$ exactly.
- **Kahan:** the compensation term catches each lost 1 and feeds it back, so it also returns the exact answer.

Here pairwise and Kahan are both *accurate*. But neither is *reproducible* in general: on random data, two different trees give answers that differ in the last bit or two, and so do Kahan sums over different orders. Reproducibility needs the result to be a function of the *set* of inputs, not of how they were visited.

| Property | Means | Example methods |
|---|---|---|
| Accurate | Close to the exact sum | Pairwise, Kahan/Neumaier, Sum2, FABsum |
| Reproducible on one configuration | Same bits run to run with the same grid, GPU and library | Any fixed tree with no atomics (CUB `run_to_run`) |
| Reproducible everywhere | Same bits for any order, partitioning and processor count | Binned accumulators, exact superaccumulators, fixed-point integer sums |
| Correctly rounded | The exact sum rounded once | Superaccumulators (Neal's `xsum`, ExBLAS) |

Correctly rounded implies reproducible everywhere, since the exact sum does not depend on order. Binned summation is reproducible everywhere without being correctly rounded: it is *deterministically* slightly wrong.

### Error Bounds for the Usual Orders

Higham-style bounds write the computed sum as $\hat s = \sum x_i(1+\mu_i)$ and bound $|\mu_i|$. To first order in $u$ ([Blanchard, Higham and Mary, 2020](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf)):

$$
\text{recursive: } |\mu_i| \le (n-1)u \qquad
\text{blocked (block } b\text{): } |\mu_i| \le \Big(b + \tfrac{n}{b} - 2\Big)u \qquad
\text{pairwise: } |\mu_i| \le \lceil \log_2 n \rceil\, u
$$

Compensated (Kahan) summation does better still, with error bounded by about $\big(2u + O(nu^2)\big)\sum|x_i|$, essentially independent of $n$ ([Wikipedia, Kahan summation](https://en.wikipedia.org/wiki/Kahan_summation_algorithm)).

**In plain English:** a serial loop can lose one unit of rounding per term, so its worst case grows linearly with $n$. A tree only passes each term through $\log_2 n$ adds. Kahan's trick catches each rounding error and adds it back, so the error stops growing with $n$ at all. The total error is the bound times $\sum|x_i|$, so cancellation (a large $\sum|x_i|$ with a small $\sum x_i$) is where all of these struggle.

**Numbers for $n = 2^{20} \approx 10^6$ in FP32** ($u = 2^{-24}$):

| Method | Bound on $\lvert\mu_i\rvert$ | Value |
|---|---|---|
| Recursive | $(n-1)u$ | $\approx 2^{20}\cdot2^{-24} = 0.0625$ (6%) |
| Blocked, $b = 1024$ | $(1024 + 1024 - 2)u$ | $\approx 1.2\times10^{-4}$ |
| Pairwise | $20u$ | $\approx 1.2\times10^{-6}$ |
| Kahan | $\approx 2u$ | $\approx 1.2\times10^{-7}$ |

These are worst cases; typical errors grow more like the square root of the bound because roundings partly cancel ([Wikipedia, pairwise summation](https://en.wikipedia.org/wiki/Pairwise_summation)).

### Worked Example - A GPU Reduction Is Nearly Pairwise

A grid-stride reduction on a GPU with 132 SMs and 1,024 threads per SM runs $132 \times 1024 = 135{,}168$ threads. For $n = 2^{20}$ inputs, each thread sums about 8 values serially, then a warp, block and grid tree combines the $135{,}168$ partials, about $\lceil\log_2 135{,}168\rceil = 18$ levels. The bound is roughly:

$$
|\mu_i| \lesssim (8 - 1 + 18)\,u = 25u \approx 1.5\times10^{-6}
$$

Read it as: a GPU reduction is almost as accurate as a pure pairwise sum, and roughly 40,000 times better than the worst case of a CPU loop. The trouble is not accuracy. It is that the "8 serially, then 18 levels" shape changes the moment the grid, the GPU or the input size changes, and with it the bits. (This is the same structure FABsum analyses: a fast inner sum per block, then a more accurate outer sum ([Blanchard, Higham and Mary](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf)).)

### Error-Free Transformations

The building block of compensated and many reproducible methods is an operation that returns a rounded result *and* its exact error ([Ogita, Rump and Oishi, SISC 2005](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)):

| Name | Computes | Cost | Condition |
|---|---|---|---|
| TwoSum (Knuth) | $x = \mathrm{fl}(a+b)$, $y$ with $a + b = x + y$ exactly | 6 flops | none |
| FastTwoSum (Dekker) | the same | 3 flops | needs $\lvert a\rvert \ge \lvert b\rvert$ |
| TwoProduct with FMA | $x = \mathrm{fl}(ab)$, $y = \mathrm{FMA}(a, b, -x)$, $ab = x + y$ | 2 flops | no underflow |

TwoSum's formulas are $x = \mathrm{fl}(a+b)$, $z = \mathrm{fl}(x-a)$, $y = \mathrm{fl}\big((a-(x-z)) + (b-z)\big)$. The pair $(x, y)$ is an exact representation of $a + b$ in two floats.

**Sum2** cascades TwoSum through the vector, accumulates the error terms in an ordinary sum and adds them at the end. Its bound is

$$
|\mathrm{res} - s| \le \epsilon|s| + \gamma_{n-1}^2 \sum|p_i|, \qquad \gamma_m = \frac{m\epsilon}{1-m\epsilon}
$$

which the authors read as "as if computed in doubled working precision and rounded to working precision", for $7(n-1)$ flops. **SumK** repeats the cascade $K-1$ times for "K-fold precision" ([Ogita, Rump and Oishi](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)).

IEEE 754-2019 standardised these as optional *augmented* operations (augmentedAddition, augmentedMultiplication) with a new rounding direction, roundTiesToZero, so that results do not depend on the current rounding mode. Riedy and Demmel argued that hardware support "can provide at least a 33 % speed improvements in reproducible dot product", bringing it "almost within a factor of two of common dot product" ([ARITH 2018](https://par.nsf.gov/biblio/10089378); [C binding proposal](https://www.open-std.org/JTC1/SC22/WG14/www/docs/n2274.pdf)). See [[Floating-Point Semantics]] for the language side.

## ***How We Got Here***
---
*Compensated summation is from 1965; order-independent summation became an HPC research topic around 2013; GPU codes in molecular dynamics went to fixed point for their own reasons; and in 2025 to 2026 GPU libraries started shipping reproducible reductions as a switch.*

```mermaid
timeline
    title Reproducible summation
    1965 : Kahan compensated summation
    1969-1974 : Knuth TwoSum, Dekker FastTwoSum, Neumaier's improved Kahan-Babuska
    1980s : Kulisch long accumulator (4288 bits for products of doubles)
    2005 : Ogita, Rump, Oishi - Sum2, SumK, Dot2
    2012-2013 : AMBER GPU code, SPFP fixed-point force accumulation
    2013 : Demmel and Nguyen - binned reproducible summation (ARITH)
    2014-2015 : ExBLAS superaccumulators on GPUs; reproducible atomics; Neal's xsum
    2018-2019 : ReproBLAS; IEEE 754-2019 augmented operations
    2020 : Ahrens, Demmel, Nguyen (TOMS); FABsum
    2024-2025 : ORNL non-associativity study; RepDL; CCCL RFA
    2026 : CCCL gpu_to_gpu documented; Hawkeye; cross-GPU LLM kernels
```

| Period | What changed | Source |
|---|---|---|
| 1965 to 1974 | Kahan's compensated summation (CACM, Jan 1965) keeps a running correction; Neumaier's version also handles a next term larger than the running sum. On Peters' example in double, "Kahan's algorithm yields 0.0, whereas Neumaier's algorithm yields the correct value 2.0" | [Wikipedia, Kahan summation](https://en.wikipedia.org/wiki/Kahan_summation_algorithm) |
| 1980s | Kulisch proposes an exact fixed-point "long accumulator" of 4288 bits for dot products of doubles: no rounding until the end | [Collange et al.](https://www.pdc.kth.se/~riakymch/pubs/ex14.pdf) |
| 2005 | Ogita, Rump and Oishi formalise error-free transformations and give Sum2/SumK with rigorous bounds | [SISC 2005](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf) |
| 2012 to 2013 | AMBER's GPU code makes simulations "bit-wise identical" on the same GPU model by avoiding atomics; then SPFP "replaces double precision arithmetic with fixed point integer arithmetic" for force accumulation, the default in AMBER 14 | [Götz et al. 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3348677); [Le Grand et al. 2013](https://scispace.com/papers/spfp-speed-without-compromise-a-mixed-precision-model-for-3h44lt5ihb); [AMBER 14 GPU page](https://ambermd.org/gpus14/index.htm) |
| 2013 | Demmel and Nguyen present fast reproducible summation at ARITH 21: fixed bins, one read pass, one reduction | [ARITH 2013](https://researchr.org/publication/DemmelN13) |
| 2014 to 2015 | Collange, Defour, Graillat and Iakymchuk build multi-level superaccumulators on CPUs, Xeon Phi and AMD/NVIDIA GPUs; Defour and Collange propose reproducible float atomics by work reassignment or fixed-point long accumulators; Neal publishes `xsum` | [hal-00949355](https://hgpu.org/?p=11467); [FedCSIS 2015](https://esploro.umontpellier.fr/esploro/outputs/conferenceProceeding/Reproducible-floating-point-atomic-addition-in-data-parallel/9936655309311); [Neal](https://arxiv.org/pdf/1505.05571) |
| 2015 to 2020 | ReproBLAS (last updated Aug 2018) and the TOMS paper settle the binned format: 6 words, at least 80 bits, $\approx 9n$ flops | [ReproBLAS](https://bebop.cs.berkeley.edu/reproblas); [TOMS 2020](https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf) |
| 2010s to 2024 | Intel MKL adds Conditional Numerical Reproducibility (run to run, fixed thread count; GPU level-3 BLAS from oneMKL 2024.1) at 10 to 20% cost | [oneMKL guide](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/obtaining-numerically-reproducible-results.html) |
| 2024 to 2026 | Deep learning makes determinism mainstream; NVIDIA's CCCL adds an RFA-backed `gpu_to_gpu` level to `DeviceReduce`, described in March 2026 | [NVIDIA](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl) |

## ***How It Works***
---
*There are two ways to get the same bits: fix the order, or remove order from the problem. Fixing the order is cheap but ties you to one configuration. Removing order needs arithmetic in which addition is exact, which means bins, a giant fixed-point accumulator or integers.*

### Four Families of Methods

| Family | Idea | Same bits across configurations? | Accuracy | Cost per element | State per accumulator |
|---|---|---|---|---|---|
| Fixed tree | Always the same bracketing | Only same grid, GPU, version | $\approx \log_2 n\cdot u$ | 1 add | 1 float |
| Compensated (Kahan, Neumaier, Sum2) | Track the rounding error too | No (better, not identical) | $\approx 2u$, or doubled precision | 4 to 7 flops | 2 floats |
| Binned (ReproBLAS, CCCL RFA) | Fixed exponent bins, exact adds inside a bin | Yes | $\approx 2^{-80}$ per input plus a few ulps (double) | $\approx 9$ to 12 flops + bit ops | 6 floats (K = 3) |
| Exact (superaccumulators, Kulisch) | Keep every bit in fixed point, round once | Yes, and correctly rounded | Exact, then one rounding | $< 2\times$ a plain sum (serial, Neal) | ~2,100+ bits |
| Fixed-point integer (SPFP-style) | Convert each term to a scaled int64, add integers | Yes | Absolute resolution set by the scale | 1 convert + 1 integer add | 1 int64 |

### Compensated Sums on a GPU

Compensated summation fits naturally into a GPU reduction: each thread keeps a pair (sum, correction), and the tree combines pairs with TwoSum. A sketch for one warp:

```cuda
struct CSum { float s, c; };                    // running sum and accumulated error

__device__ CSum two_sum(float a, float b) {     // a + b == s + e exactly
  float s  = __fadd_rn(a, b);
  float bb = __fadd_rn(s, -a);
  float e  = __fadd_rn(__fadd_rn(a, -__fadd_rn(s, -bb)), __fadd_rn(b, -bb));
  return {s, e};
}

__device__ CSum merge(CSum x, CSum y) {         // combine two partial results
  CSum t = two_sum(x.s, y.s);
  return {t.s, x.c + y.c + t.c};               // error terms summed plainly (Sum2 style)
}

__device__ float warp_csum(CSum v) {
  for (int off = 16; off > 0; off >>= 1) {     // fixed shuffle tree: 5 levels
    CSum o{__shfl_down_sync(0xffffffffu, v.s, off),
           __shfl_down_sync(0xffffffffu, v.c, off)};
    v = merge(v, o);
  }
  return v.s + v.c;                            // lane 0 holds the result
}
```

Line by line:

- `CSum` holds the main sum `s` and a small number `c` that collects everything rounding threw away.
- `two_sum` is Knuth's TwoSum: `s` is the rounded sum, `bb` recovers how much of `b` actually made it into `s`, and `e` is the exact leftover. Six adds, no branches.
- `__fadd_rn` is a single round-to-nearest add written as an intrinsic. NVIDIA's guide says operations written as intrinsics "are guaranteed to remain independent" and "will not be merged into fused multiply-add instructions", which makes the intent explicit to the compiler ([NVIDIA floating-point guide](https://docs.nvidia.com/cuda/floating-point/)).
- `merge` adds the two main sums exactly (via TwoSum) and lumps all error terms into `c`. This is Sum2's structure laid along a tree.
- `warp_csum` runs the usual shuffle-down tree ([[Warp Divergence and Warp-Level Primitives]]), moving both halves of each pair.
- The final `v.s + v.c` folds the correction in once.

Three cautions:

- **This is accurate, not reproducible.** A different tree changes which errors are caught where, and the final rounding can differ by an ulp. Use it when you want a better answer, and pair it with a fixed tree when you also want run-to-run stability.
- **Compilers can delete it.** Under value-unsafe optimisations, $(t - s) - y$ simplifies to $0$ and Kahan becomes a plain sum; the vault's measurement of this is in [[Floating-Point Semantics]]. NVCC does not reassociate float adds by default, but host-compiled code under `-ffast-math` will.
- **It costs registers and flops, not bandwidth.** Two floats per thread and about 4 to 7 flops per element on a memory-bound kernel, which is usually free (see [[#Why the Cost Is Small - The Roofline View|the roofline view]]).

### Binned Accumulators - The Demmel-Nguyen Idea

The trick is to make addition exact by restricting *where* bits may land.

1. **Fixed bins.** "We break the range of floating point exponents into fixed bins all of some width $W$." The bins are a property of the format, not the data: bin $k$ always covers the same exponent range on every machine ([TOMS 2020](https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf)).
2. **Slices.** Each input is cut into slices, one per bin. Inside a bin, all slices are integer multiples of the same power of two, so adding them is exact, like adding integers. Exact means order-independent.
3. **Keep only the top $K$ bins.** Bins far below the largest input contribute less than the dropped error budget. With $K = 3$ and $W = 40$ in double, at least $(K-1)W = 80$ bits are kept (the top bin may be partly empty), which is where ReproBLAS's "at least 80 bits of precision" comes from ([ReproBLAS](https://bebop.cs.berkeley.edu/reproblas)).
4. **Which bins are "top" is set by the max.** The accumulator tracks the largest magnitude seen. If a bigger input arrives, it shifts to higher bins and drops low ones. Because the bin grid is absolute, the final state depends only on the set of inputs.
5. **Carries.** Each bin has a *primary* float and a *carry* count. Before the primary can overflow its exact range, *renormalisation* moves the excess into the carry. This is needed only after at most $2^{p-W-2}$ deposits.
6. **Conversion.** At the end, the bins are summed into one float in a fixed order.

**How a slice is extracted with ordinary float adds.** The primary field of bin $k$ is held near a large anchor $M_k$ (CCCL uses $0.75 \times 2^{e_k}$). Adding $x$ to $M_k$ rounds $x$ to the grid of $M_k$'s last bit, which is exactly bin $k$'s grid. Subtracting gives back exactly what was absorbed; the remainder goes to the next bin. No bit manipulation is needed beyond one trick: setting the last bit of the incoming value so that rounding never hits a tie, which makes the extracted slice depend only on $x$, not on what the bin already holds.

```mermaid
flowchart LR
    X["input x"] --> B0
    subgraph ACC["Binned accumulator, K = 3"]
        B0["bin 0: primary near M0, carry"] -->|"remainder (exact)"| B1["bin 1: primary near M1, carry"]
        B1 -->|"remainder (exact)"| B2["bin 2: primary near M2, carry"]
    end
    B2 -->|"rest below bin 2 dropped"| D["error at most 2^-80 per input (double)"]
    ACC -->|"fixed-order conversion"| R["one float result"]
```

**Cost and accuracy.** "Summing n words with a 6-word reproducible accumulator requires approximately 9n floating point operations (arithmetic, comparison, and absolute value) and approximately 3n bitwise operations." The error bound, with $\epsilon = 2^{-53}$, is

$$
\Big|S - \sum x_j\Big| < n\cdot 2^{-80}\max|x_j| + 7\epsilon\,\Big|\sum x_j\Big|
$$

compared with $n\epsilon\sum|x_j| \le n^2\epsilon\max|x_j|$ for recursive summation ([TOMS 2020](https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf)). Read it as: a vanishing term from the dropped low bins, plus seven units of rounding *relative to the true sum*, not to $\sum|x_j|$. That last point is why binned sums shine on cancellation-heavy data.

Measured on CPUs: a 4,096-element dot product was 4x slower than MKL on one Core i7-2600 core; summing $10^6$ doubles on more than 512 cores was under 1.2x slower than a non-reproducible sum, because communication dominates and the binned accumulator still needs only one reduction ([EECS-2015-229](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-229.html); [ReproBLAS](https://bebop.cs.berkeley.edu/reproblas)).

### Inside CCCL's RFA

CUB's `ReproducibleFloatingAccumulator` (in `cub/detail/rfa.cuh`, NVIDIA copyright 2025) is a direct GPU implementation of this design. Reading the source:

| Parameter | `float` | `double` |
|---|---|---|
| Bin width $W$ | 13 bits | 40 bits |
| Fold $K$ (bins kept) | 3 (template parameter) | 3 |
| State | `2 * Fold` values: 3 primaries + 3 carries | the same, 48 bytes |
| Bits kept, $(K-1)W$ | at least 26 (FP32 has 24) | at least 80 |
| Deposits before renormalisation, $2^{p-W-2}$ | $2^{24-13-2} = 512$ | $2^{53-40-2} = 2048$ |

The deposit loop, lightly simplified from the source:

```cuda
for (int i = 0; i < Fold - 1; i++) {
  ftype M  = primary(i);      // bin i's value, anchored so its last bit is bin i's grid
  ftype qd = x;
  bits(qd) |= 1;              // force the last bit to 1: the add below can never tie
  qd += M;                    // rounds x onto bin i's grid and adds it, in one float add
  primary(i) = qd;
  M -= qd;                    // minus the part of x that bin i absorbed (exact)
  x += M;                     // the exact remainder moves on to the next bin
}
bits(x) |= 1;
primary(Fold - 1) += x;       // the last bin takes what is left
```

- `primary(i)` is bin $i$'s float. It sits near $0.75 \times 2^{e_i}$, so its least significant bit is worth exactly bin $i$'s grid spacing.
- `bits(qd) |= 1` reinterprets the float's bits and sets the lowest one. With that bit set, `qd + M` is never exactly halfway between two candidates, so the rounding is fixed by $x$ alone.
- `qd += M` is the extraction: one hardware add both rounds $x$ to the bin's grid and deposits it.
- `M -= qd` and `x += M` are exact float operations that compute what was not absorbed. Nothing is lost; it is passed down.
- The last bin absorbs the remainder with one rounding; that is the $2^{-80}$-per-input term in double.

After each add, `binned_renorm()` reads two bits of each primary, adds them to the carry and resets the primary into its safe range. The bin anchors are computed once and kept in a `__shared__` table. The dispatch code launches a multi-block kernel in which each block produces one privatised accumulator in temporary storage, then a single-tile kernel combines them; accumulators combine with each other exactly like scalars ([dispatch_reduce_deterministic.cuh](https://github.com/NVIDIA/cccl/blob/main/cub/cub/device/dispatch/dispatch_reduce_deterministic.cuh)).

Using it:

```cpp
auto env = cuda::execution::require(cuda::execution::determinism::gpu_to_gpu);
auto err = cub::DeviceReduce::Sum(d_in, d_out, num_items, env);
```

- The environment object carries a *requirement*; CUB picks the RFA path because only it meets `gpu_to_gpu`.
- The same call with `run_to_run` (the default) uses a fixed tree; `not_guaranteed` allows atomics.

NVIDIA says this level "guarantees that the summation value is identical for every invocation, regardless of which GPU executes the reduction", that more bins give "greater accuracy, but also increase the number of intermediate summations", that the default three bins give "tighter error bounds than the standard pairwise summation", and that it costs "20% to 30% for large problem sizes" on an H200 ([NVIDIA, Mar 2026](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl)). Coverage is narrow: `DeviceReduce` for some type and operator combinations; scans and segmented reductions do not reach `gpu_to_gpu` ([CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html)).

### Worked Example - Binned vs Recursive on an Ill-Conditioned Sum

Take $n = 2^{20}$ doubles with $\max|x_j| = 1$, $\sum|x_j| \approx 10^6$ and heavy cancellation, so the true sum is $\sum x_j = 1$.

- **Recursive bound:** $n\epsilon\sum|x_j| \approx 2^{20}\cdot 2^{-53}\cdot 10^6 \approx 1.2\times10^{-10}\cdot10^6 \approx 1.2\times10^{-4}$. The answer could be wrong in the fourth decimal.
- **Pairwise bound:** $20\epsilon\cdot10^6 \approx 2.2\times10^{-9}$.
- **Binned bound:** $2^{20}\cdot2^{-80}\cdot 1 + 7\cdot2^{-53}\cdot 1 = 2^{-60} + 7\cdot2^{-53} \approx 8.7\times10^{-19} + 7.8\times10^{-16} \approx 7.8\times10^{-16}$.

Read it as: on this data the binned accumulator is guaranteed about eleven orders of magnitude tighter than a serial loop and six tighter than a tree, *and* it returns the same bits on any GPU, grid or rank count. The general lesson: the binned error is relative to the answer, the others are relative to $\sum|x_j|$.

### Exact Sums - Superaccumulators

If you are willing to keep *every* bit, addition becomes exact integer arithmetic on a very wide fixed-point number, and the final rounding is correct.

- **How wide.** Doubles span from $2^{-1074}$ (the smallest subnormal) to just under $2^{1024}$, about 2,100 bits, plus headroom for carries. Neal's "small superaccumulator" uses 67 signed 64-bit chunks overlapping by 32 bits, with value $\sum c_i\, 2^{32i-1075}$, holding sums of up to $2^{45}$ terms with carry propagation at least every 2,047 adds ([Neal 2015](https://arxiv.org/pdf/1505.05571)).
- **How fast.** Neal's "large superaccumulator" (4,096 chunks, one per sign-and-exponent pattern) makes exact summation take "less than twice the time of simple, inexact, ordered summation" serially, then rounds to nearest even.
- **On GPUs.** Collange, Defour, Graillat and Iakymchuk (ExBLAS) use a hierarchy: fast floating-point *expansions* per thread (a few floats that hold the sum exactly while the dynamic range is small), spilling to per-thread or per-processor superaccumulators kept in local memory with atomics, then a global one, then one rounding. They report bit-perfect results "at no additional cost for large sums" with dynamic ranges up to 90 orders of magnitude, because a memory-bound reduction leaves arithmetic units idle ([Collange et al. 2014](https://www.pdc.kth.se/~riakymch/pubs/ex14.pdf); [hal-00949355](https://hgpu.org/?p=11467)).

The trade against binned: superaccumulators give the *correctly rounded* answer and need no knowledge of the max, but their state is large (hundreds of bytes), so they live in shared or local memory, not registers, and combining two of them across ranks moves far more data than a 6-word binned accumulator.

### Fixed-Point Accumulation and Deterministic Atomics

Integer addition is associative, and two's-complement wrap-around is associative even when intermediate sums overflow, as long as the final value fits. So if every term is converted to a scaled integer *first*, a sum built with integer atomics gives identical bits in any order.

```cuda
constexpr double SCALE = 4294967296.0;              // 2^32: Q31.32 fixed point

__device__ void det_add(unsigned long long* acc, float v) {
  long long q = __double2ll_rn((double)v * SCALE);  // one deterministic rounding per term
  atomicAdd(acc, (unsigned long long)q);            // integer add: order cannot matter
}
// host: double sum = (double)(long long)h_acc / SCALE;
```

- `SCALE` puts 32 bits after the binary point: resolution $2^{-32} \approx 2.3\times10^{-10}$, range $\pm 2^{31} \approx \pm2.1\times10^9$.
- `__double2ll_rn` rounds the scaled value to the nearest integer. Each term is rounded exactly once, and the rounding depends only on that term.
- `atomicAdd` on a 64-bit integer has no rounding, so the accumulator's final bits are the same whatever order threads arrive in.
- The host reinterprets the bits as signed and scales back.

**Worked numbers.** With $10^6$ terms, each conversion errs by at most $2^{-33} \approx 1.16\times10^{-10}$, so the total absolute error is at most $\approx 1.2\times10^{-4}$, the same every run. The cost is an *absolute* precision floor and an overflow ceiling you must choose up front.

This is how GPU molecular dynamics got determinism early. AMBER's SPFP (the default since AMBER 14) uses single precision for forces and "fixed (integer) precision for accumulation", is described as "bitwise reproducible", and warns that "force can be truncated if they overflow the fixed precision representation", for example in early minimisation ([AMBER 14 GPU page](https://ambermd.org/gpus14/index.htm); [Le Grand et al., CPC 2013](https://scispace.com/papers/spfp-speed-without-compromise-a-mixed-precision-model-for-3h44lt5ihb)). OpenMM's CUDA platform "uses *only* the fixed point buffer (represented by the CUDA type `long long`)" for forces ([OpenMM developer guide](https://docs.openmm.org/7.6.0/developerguide/07_cuda_platform.html)). Defour and Collange (2015) generalised the idea: "Fixed-point accumulation consists in avoiding rounding error performed at each operation thanks to a long accumulator that leads to strong reproducibility", versus "work reassignment" that fixes the order for weak reproducibility ([FedCSIS 2015](https://esploro.umontpellier.fr/esploro/outputs/conferenceProceeding/Reproducible-floating-point-atomic-addition-in-data-parallel/9936655309311)).

The alternative for scatter-style accumulation is to stop using atomics: record (destination, value) pairs, sort them stably, and reduce each segment in a fixed order. NVIDIA Warp's deterministic mode does exactly this, with a `RUN_TO_RUN` path on CUB radix sort and reduce and a `GPU_TO_GPU` path that walks each destination in thread-index order ([Warp 1.19 docs](https://nvidia.github.io/warp/v1.19/user_guide/execution_and_performance/deterministic_execution.html)). See [[Sorting and Hashing on GPUs]].

### Why the Cost Is Small - The Roofline View

A reduction reads each element once and does almost nothing with it, so it is bound by memory bandwidth ([[Roofline Model and Arithmetic Intensity]]). On an H200 SXM (4.8 TB/s HBM3e, 67 TFLOPS FP32, 34 TFLOPS FP64 on CUDA cores ([NVIDIA](https://www.nvidia.com/en-eu/data-center/h200/))):

$$
\text{FP32: } \frac{67\times10^{12}\ \text{flop/s}}{4.8\times10^{12}/4\ \text{elem/s}} \approx 56\ \text{flops/element}
\qquad
\text{FP64: } \frac{34\times10^{12}}{4.8\times10^{12}/8} \approx 57\ \text{flops/element}
$$

Read it as: the GPU can spend about 56 arithmetic operations on each element before the arithmetic, not the memory, becomes the limit. Kahan (4 flops), Sum2 (7) and a binned deposit (about 9 to 12 flops plus a few bit operations) all fit under that line, which is consistent with Collange et al.'s "no additional cost" claim. CCCL's measured 20 to 30% overhead must then come from elsewhere; plausible causes (this is my inference, not NVIDIA's statement) are the six-register state per thread lowering occupancy, the renormalisation after every add, reads of the shared-memory bin table and the extra combine step.

### Choosing a Method

```mermaid
flowchart TD
    A["Need the same bits?"] -->|"No, just accuracy"| B["Pairwise / fixed tree, or Kahan-Sum2 for hard data"]
    A -->|"Yes, same GPU and grid"| C["Fixed tree, no atomics (CUB run_to_run)"]
    A -->|"Yes, any GPU, grid or rank count"| D{"Known magnitude range?"}
    D -->|"Yes, bounded and absolute error OK"| E["Fixed-point int64 accumulation"]
    D -->|"No"| F{"Need correct rounding?"}
    F -->|"No"| G["Binned accumulator (CCCL gpu_to_gpu, ReproBLAS)"]
    F -->|"Yes"| H["Superaccumulator (ExBLAS, xsum)"]
```

## ***Where It Is Now***
---
*As of November 2026, a reproducible GPU reduction is one argument away in CCCL, and molecular dynamics has used fixed point for a decade. The frontier is everything that is not a plain reduction: tensor-core matmul, scans, scatters and low precision.*

- **CCCL is the reference GPU implementation.** `cub::DeviceReduce` offers `not_guaranteed`, `run_to_run` (default) and `gpu_to_gpu` (RFA) since the environment-based API of CCCL 3.1; NVIDIA's March 2026 post measured the RFA path at 20 to 30% extra on an H200 and the RFA source supports `float` and `double` ([NVIDIA](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl); [rfa.cuh](https://github.com/NVIDIA/cccl/blob/main/cub/cub/detail/rfa.cuh)). Other CUB algorithms mostly stop at `run_to_run` or below ([CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html)).
- **Deterministic scatter is sort-based.** Warp (v1.19 docs) replaces float atomics with scatter, stable sort and segmented reduce; its own RTX 4090 benchmark shows it *faster* under heavy contention (0.13x to 0.76x the time when all writes hit one output) and 10x to 24x slower with 65,536 sparse outputs ([Warp docs](https://nvidia.github.io/warp/v1.19/user_guide/execution_and_performance/deterministic_execution.html)). PyTorch's deterministic `index_add` took 161 µs versus 12.8 µs on an H100 in the ORNL study, while deterministic tree sums cost only 0.2 to 0.5% on a V100 and about 7 to 8% on a GH200; the authors conclude "there is no reason to calculate a parallel sum using nondeterministic atomicAdd operations" ([arXiv 2408.05148](https://arxiv.org/pdf/2408.05148)).
- **Deep learning chose fixed order over order-free arithmetic.** Microsoft's RepDL (Oct 2025) gets bit-level reproducibility across CPUs and GPUs from correct rounding plus "order invariance", defaulting to sequential summation per output and rejecting order-independent summation as "too inefficient for deep learning tasks"; it is FP32-only for now ([RepDL](https://arxiv.org/html/2510.09180v1)). LLM stacks likewise fix the tree per op (batch-invariant kernels, TBIK) rather than use binned accumulators ([[Deterministic and Batch-Invariant Kernels]]; [[Tensor-Parallel-Invariant Collectives]]).
- **Tensor cores are the hard part.** An MMA instruction sums its products internally in hardware, not in IEEE order. Hawkeye (Stanford and Pearl Research Labs, MLSys 2026) reverse-engineered FP16 tensor cores: Ampere sums the accumulator and the first eight products, then the last eight, with a 24-bit internal significand and rounding toward zero; Hopper sums all sixteen products and the accumulator in one stage with 25 bits ([Hawkeye](https://arxiv.org/pdf/2603.20421)). Cankaya (MIRI, Jun 2026) models products "aligned to a maximum exponent within a fixed-point window (e.g., 26 bits for the A100" and notes "Software decides the reduction order at every level above the MMA" ([arXiv 2606.00279](https://arxiv.org/html/2606.00279v2)). Different generations therefore give different bits even with an identical software order. See [[Tensor Core Accumulation Numerics]] and [[Tensor Cores]].
- **Two responses to tensor cores.** ReproFuse (Georgia Tech and UC Merced, 2026) avoids them: fused BF16-to-FP32 upcast, IEEE FMAs on CUDA cores, pinned configs and a split-K whose order "is therefore a pure function of the problem shape", giving bitwise-identical linear layers on A100, L40S and H100, but 2.4x to 5.6x slower than TF32 kernels at median shapes ([arXiv 2609.25624](https://arxiv.org/pdf/2609.25624v1)). Hawkeye and Cankaya instead accept the hardware's rounding and *emulate* it on a CPU to verify a GPU's output bit for bit. A third route, exact integer emulation of matmul with the Ozaki scheme, gives answers that are exact up to a final rounding and is covered in [[Floating-Point Emulation on Tensor Cores]].
- **HPC libraries are steady.** ReproBLAS's site was last updated in August 2018 and lists only single-core BLAS plus binned MPI operators ([ReproBLAS](https://bebop.cs.berkeley.edu/reproblas)). Intel's oneMKL CNR gives run-to-run reproducibility with fixed thread counts, a strict mode for some routines, and GPU level-3 BLAS reproducibility on the same GPU from 2024.1, at 10 to 20% cost and sometimes more than half ([oneMKL](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/obtaining-numerically-reproducible-results.html)).

## ***Trade-offs & Open Problems***
---
*Each method buys reproducibility with something different: speed, generality, state size or precision. What is still open is reproducibility for the operations that are not simple sums.*

| Method | Gains | Costs | Fails when |
|---|---|---|---|
| Fixed tree | Free; most accurate cheap option | Bits change with grid, GPU, version, rank count | You move to another GPU or change sizes |
| Kahan / Sum2 | Near doubled precision | 2 registers, 4 to 7 flops; compiler can delete it | You need identical bits |
| Binned (RFA) | Same bits everywhere; error relative to the answer | 20 to 30% on H200; 48-byte state; reductions only | You need a scan, a segmented reduction or a matmul, which it does not cover |
| Superaccumulator | Correctly rounded, needs no max | Large state in shared or local memory; heavy to communicate | Many independent small sums (state per sum too big) |
| Fixed-point int64 | Cheapest order-free method; works with atomics | Absolute precision floor; overflow ceiling chosen up front | Data range unknown or huge (early MD minimisation) |
| Sort-then-reduce | Deterministic scatter without new arithmetic | 10x to 24x slower on sparse scatters (Warp) | Low contention, many destinations |

Open problems:

- **Reproducible matmul across GPU generations.** Tensor-core internal accumulation differs by generation and is undocumented in detail; only avoiding tensor cores, exact emulation, or CPU-side re-emulation give cross-GPU bit equality today.
- **Scans and segmented operations.** CUB's `DeviceScan` defaults to `not_guaranteed` and only partly supports stronger levels. A binned scan needs a full accumulator per prefix, which multiplies state and bandwidth.
- **Low precision.** Binned formats are defined for FP32 and FP64 inputs. For BF16 and FP8 the usual practice is to accumulate in FP32 and make *that* sum reproducible; nothing standard yet covers reproducible accumulation inside FP8 tensor-core pipelines ([[Low-Precision Formats - FP8, FP4 and MX]]).
- **Hardware support.** The IEEE 754-2019 augmented operations would cut binned and compensated costs, but I found no evidence of a GPU ISA exposing them as single instructions (unconfirmed; worth a check against the current PTX ISA).
- **Collectives.** Binned accumulators make all-reduce independent of the tree, but each value becomes 6 words on the wire. Whether in-switch reductions (NVLink SHARP) could carry them is unexplored ([[Tensor-Parallel-Invariant Collectives]]).
- **Determinism is not correctness.** A reproducible sum can be reproducibly wrong (binned drops low bins; fixed point truncates). Tests must still check accuracy against a reference ([[Correctness Checking for Generated Kernels]]; [[Benchmarking GPU Kernels Correctly]]).

## ***Resources***
---
*Start with the TOMS paper for the binned algorithm, the CCCL post and source for the GPU version, and Ogita-Rump-Oishi for compensated sums.*

- [Algorithms for Efficient Reproducible Floating Point Summation](https://ieeemilestones.ethw.org/w/images/a/ae/Demmel_algors_efficient_reproducible_summation.pdf): Ahrens, Demmel and Nguyen, ACM TOMS 46(3), July 2020. The binned format, error bounds and operation counts.
- [Efficient Reproducible Floating Point Summation and BLAS](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-229.html): Berkeley tech report, 2015. Benchmarks against MKL.
- [ReproBLAS](https://bebop.cs.berkeley.edu/reproblas): reference implementation and binned MPI operators.
- [Fast Reproducible Floating-Point Summation](https://researchr.org/publication/DemmelN13): Demmel and Nguyen, ARITH 2013.
- [Controlling Floating-Point Determinism in NVIDIA CCCL](https://developer.nvidia.com/blog/controlling-floating-point-determinism-in-nvidia-cccl): Al Awar and Singanaboina, NVIDIA, Mar 2026.
- [CUB determinism](https://nvidia.github.io/cccl/unstable/cub/determinism.html) and the [rfa.cuh](https://github.com/NVIDIA/cccl/blob/main/cub/cub/detail/rfa.cuh) / [dispatch_reduce_deterministic.cuh](https://github.com/NVIDIA/cccl/blob/main/cub/cub/device/dispatch/dispatch_reduce_deterministic.cuh) sources.
- [Accurate Sum and Dot Product](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf): Ogita, Rump and Oishi, SISC 2005. TwoSum, TwoProduct, Sum2, SumK.
- [A Class of Fast and Accurate Summation Algorithms](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf): Blanchard, Higham and Mary, 2020. Bounds for recursive, blocked, pairwise and FABsum.
- [Floating Point and IEEE 754 Compliance for NVIDIA GPUs](https://docs.nvidia.com/cuda/floating-point/): FMA, intrinsics and order effects.
- [A Reproducible Accurate Summation Algorithm for HPC](https://www.pdc.kth.se/~riakymch/pubs/ex14.pdf) and [Full-Speed Deterministic Bit-Accurate Parallel Floating-Point Summation](https://hgpu.org/?p=11467): Collange, Defour, Graillat and Iakymchuk, 2014 (ExBLAS).
- [Fast Exact Summation Using Small and Large Superaccumulators](https://arxiv.org/pdf/1505.05571): Neal, 2015.
- [Reproducible floating-point atomic addition in data-parallel environment](https://esploro.umontpellier.fr/esploro/outputs/conferenceProceeding/Reproducible-floating-point-atomic-addition-in-data-parallel/9936655309311): Defour and Collange, FedCSIS 2015.
- [SPFP: Speed without compromise](https://scispace.com/papers/spfp-speed-without-compromise-a-mixed-precision-model-for-3h44lt5ihb): Le Grand, Götz and Walker, CPC 2013; [AMBER 14 GPU notes](https://ambermd.org/gpus14/index.htm); [OpenMM CUDA platform](https://docs.openmm.org/7.6.0/developerguide/07_cuda_platform.html).
- [Augmented Arithmetic Operations Proposed for IEEE-754 2018](https://par.nsf.gov/biblio/10089378): Riedy and Demmel, ARITH 2018.
- [Impacts of floating-point non-associativity on reproducibility for HPC and deep learning](https://arxiv.org/pdf/2408.05148): Shanmugavelu et al., 2024.
- [RepDL](https://arxiv.org/html/2510.09180v1): Xie, Zhang and Chen, Microsoft Research, Oct 2025.
- [Warp deterministic execution](https://nvidia.github.io/warp/v1.19/user_guide/execution_and_performance/deterministic_execution.html): sort-based deterministic atomics.
- [Hawkeye](https://arxiv.org/pdf/2603.20421): Badash, Boneh, Komargodski and Srivastava, MLSys 2026. Tensor-core accumulation reverse-engineered.
- [Bit-Exact AI Inference Verification Without Performance Tradeoffs](https://arxiv.org/html/2606.00279v2): Cankaya, Jun 2026.
- [ReproFuse](https://arxiv.org/pdf/2609.25624v1): Cooper, Jeong, Young, Kim and Jeon, 2026. Cross-architecture deterministic GEMM in Triton.
- [Kahan summation](https://en.wikipedia.org/wiki/Kahan_summation_algorithm) and [Pairwise summation](https://en.wikipedia.org/wiki/Pairwise_summation): Wikipedia overviews with the classic bounds.

## ***Related Notes***
---
*Where the reduction tree comes from, where determinism matters, and the numerics this builds on.*

- [[Parallel Reduction and Scan]] — The warp, block and grid trees whose shape decides the bits.
- [[Deterministic and Batch-Invariant Kernels]] — The four strengths of determinism and the LLM-serving problem.
- [[Tensor-Parallel-Invariant Collectives]] — Making the cross-GPU part of a sum order-fixed.
- [[CUDA Memory Model and Atomics]] — Why float atomics are order-dependent and integer atomics are not.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles used in the compensated warp sum.
- [[Roofline Model and Arithmetic Intensity]] — Why extra flops in a reduction are nearly free.
- [[Tensor Cores]] — MMA instructions with their own internal accumulation order.
- [[Tensor Core Accumulation Numerics]] — Internal accumulator width and truncation by generation (planned).
- [[Floating-Point Emulation on Tensor Cores]] — Ozaki-scheme exact products, another route to exactness.
- [[Stochastic Rounding on GPUs]] — The other way to keep small updates from vanishing, and Kahan as its deterministic alternative.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Why low precision makes order effects larger.
- [[Sorting and Hashing on GPUs]] — The sort behind sort-then-reduce deterministic scatter.
- [[Correctness Checking for Generated Kernels]] — Checking accuracy, not just determinism.
- [[Benchmarking GPU Kernels Correctly]] — What "same answer" means when comparing kernels.
- [[Floating-Point Semantics]] — Language rules on reassociation and contraction, and fast-math deleting Kahan.
- [[Correctly Rounded Math Libraries]] — Correct rounding as the other half of cross-platform reproducibility.
- [[Collective Communication]] — All-reduce algorithms, where binned operators would ride.
- [[Rounding-Error Analysis for GPU Kernels]] — The error bounds behind each summation order, derived and applied to GEMMs.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Why reproducible sums matter most when they feed a comparison, and certified decisions as a cheaper alternative.
- [[Group-By Aggregation Kernels on GPUs]] — Float SUM and MEAN by key, where atomics make results order-dependent.
- [[Certified Floating-Point Decisions on GPUs]] — Filters that decide a sum's sign without a reproducible sum, falling back to one only when too close to call.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Fixing the order of scatter-adds by scheduling instead of order-free arithmetic.
