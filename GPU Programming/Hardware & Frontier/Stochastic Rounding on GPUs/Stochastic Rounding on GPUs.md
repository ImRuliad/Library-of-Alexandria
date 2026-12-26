---
tags:
  - gpu-programming
  - hardware
  - numerics
  - stochastic-rounding
  - low-precision
  - nvfp4
  - blackwell
  - ptx
aliases:
  - Stochastic Rounding
  - SR
  - cvt.rs
  - Hardware Stochastic Rounding
status: complete
sources:
  - https://arxiv.org/pdf/2603.06060
  - https://arxiv.org/abs/1502.02551
  - https://arxiv.org/pdf/2010.06192
  - https://arxiv.org/pdf/2502.20566
  - https://arxiv.org/html/2504.20634v1
  - https://arxiv.org/html/2509.25149v2
  - https://arxiv.org/pdf/2609.02846
  - https://arxiv.org/pdf/2610.41074
  - https://arxiv.org/pdf/2611.13545
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html
  - https://lists.llvm.org/pipermail/mlir-commits/2025-October/138807.html
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20251103/261033.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250922/1740988.html
  - https://lists.llvm.org/pipermail/mlir-commits/2025-November/141347.html
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2024-November/043870.html
  - https://docs.nvidia.com/cuda/parallel-thread-execution/index.html
  - https://cloud.google.com/blog/topics/developers-practitioners/why-stochastic-rounding-is-essential-for-modern-generative-ai
  - https://docs.nvidia.com/cuda/curand/device-api-overview.html
  - https://www.graphcore.ai/posts/introducing-second-generation-ipu-systems-for-ai-at-scale
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Definition and the Unbiased Property|Definition and the Unbiased Property]]
    - [[#Bias vs Variance, Worked|Bias vs Variance, Worked]]
    - [[#Error Growth Over Many Operations|Error Growth Over Many Operations]]
    - [[#Random Bits - How Many and How They Are Used|Random Bits: How Many and How They Are Used]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Carry Trick|The Carry Trick]]
    - [[#Blackwell cvt with .rs|Blackwell cvt with .rs]]
    - [[#Where the Bits Come From in an NVFP4 Quantization Kernel|Where the Bits Come From in an NVFP4 Quantization Kernel]]
    - [[#Emulating It on Older GPUs|Emulating It on Older GPUs]]
    - [[#Other Vendors|Other Vendors]]
    - [[#Which Tensors Get SR|Which Tensors Get SR]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Stochastic rounding (SR) rounds a number up or down at random, with the odds set by how close it is to each neighbour, so the rounded value is right on average. That one property is what lets tiny gradient and weight updates survive in BF16, FP8 and FP4, and data-center Blackwell now does it in a single convert instruction, provided your kernel brings the random bits.*

- **The idea.** Round-to-nearest (RN) always sends 1.0001 to 1.0 in BF16, so a small update vanishes every time. SR sends it up with probability equal to the fraction of the gap it covers, so $\mathbb{E}[\mathrm{SR}(x)] = x$ ([El Arar, Fasi, Filip, Mikaitis survey, 2026](https://arxiv.org/pdf/2603.06060)).
- **The cost of being unbiased is variance.** Per conversion, SR's mean squared error is never smaller than RN's (see [[#Bias vs Variance, Worked|the worked example]]). SR wins when many roundings add up (gradients, weight updates), and loses when each value is used once (forward-pass weights and activations).
- **Hardware.** On sm_100a and sm_103a (B200/B300), PTX `cvt` has a `.rs` rounding modifier that takes a 32-bit `rbits` operand of caller-supplied random bits, for f32→f16x2/bf16x2 and f32x4→FP8/FP6/FP4 ([LLVM NVVM PR 165736](https://lists.llvm.org/pipermail/mlir-commits/2025-October/138807.html), [survey](https://arxiv.org/pdf/2603.06060)). It adds the random bits to the bits being dropped and keeps the carry.
- **Where it is used.** NVIDIA's NVFP4 recipe uses SR "only for gradients", hardware-accelerated on Blackwell ([Transformer Engine NVFP4 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)); the 12B/10T-token NVFP4 run found it "essential for convergence" and harmful on forward tensors ([NVIDIA, 2025](https://arxiv.org/html/2509.25149v2)).
- **The bits are your job.** The instruction rounds; the quantization kernel generates `rbits`, typically from a counter-based generator in registers ([[Random Number Generation on GPUs]]). On older GPUs the same carry trick is three integer instructions on the FP32 bit pattern.

## ***The Problem***
---
*Low-precision formats have big gaps between neighbouring values. Round-to-nearest is the most accurate choice for one number, but it pushes every value in the same direction, and in training those same-direction errors add up into lost learning.*

A BF16 number has 8 significand bits (7 stored), so between 1 and 2 its values are $2^{-7} = 0.0078125$ apart. FP4 E2M1 can only hold ±{0, 0.5, 1, 1.5, 2, 3, 4, 6} before scaling ([[Low-Precision Formats - FP8, FP4 and MX]]). Three things go wrong with RN in training:

| Failure | What happens | Who documented it |
|---|---|---|
| **Weight sticking** | An update smaller than half a gap rounds back to the old weight, every step. Near the optimum, progress stops. | [Zamirai et al., Revisiting BFloat16 Training](https://arxiv.org/pdf/2010.06192): BF16 nearest rounding gave 67.10% on ResNet-50 vs 75.70% in FP32; SR recovered 75.45%. |
| **Biased gradients** | Gradients quantized to FP4 with RN are consistently off in the same direction; the bias compounds through the backward pass. | [NVIDIA NVFP4 pretraining](https://arxiv.org/html/2509.25149v2), §4.4: bias "typically more pronounced in gradient tensors". |
| **Error growth in long sums** | RN's worst-case error over $n$ operations grows like $nu$ (unit roundoff $u$). | [Survey](https://arxiv.org/pdf/2603.06060), §4. |

The same issue shows up outside ML: RL post-training at learning rates near $10^{-6}$ changed only 1.16% of BF16 weights in the first step vs 9.21% in FP16, because most updates rounded away ([Nazemi et al., NVIDIA, 2026](https://arxiv.org/pdf/2611.13545)).

## ***Foundations***
---
*Four things carry the rest of the note: the definition and why it is unbiased, the bias-vs-variance trade with real numbers, how errors grow over many operations, and how many random bits a hardware implementation actually uses.*

### Definition and the Unbiased Property

Let $x$ lie between two neighbouring representable values $\lfloor x \rfloor$ and $\lceil x \rceil$, with gap $\Delta = \lceil x \rceil - \lfloor x \rfloor$ and fraction $p = (x - \lfloor x \rfloor)/\Delta$. Then

$$
\mathrm{SR}(x) =
\begin{cases}
\lceil x \rceil & \text{with probability } p \\
\lfloor x \rfloor & \text{with probability } 1-p
\end{cases}
\qquad
\mathbb{E}[\mathrm{SR}(x)] = \lfloor x \rfloor + p\Delta = x .
$$

*In words: the closer $x$ is to the upper neighbour, the more often it goes there, in exactly the right proportion, so the average of many roundings is the true value.*

The variance is $\mathrm{Var}[\mathrm{SR}(x)] = p(1-p)\Delta^2$, largest ($\Delta^2/4$) when $x$ sits exactly halfway ([Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/why-stochastic-rounding-is-essential-for-modern-generative-ai) gives the same formula with $\Delta = 1$).

### Bias vs Variance, Worked

**One value, FP4.** Take a scaled value $x = 2.6$ going to E2M1, whose neighbours are 2 and 3, so $p = 0.6$.

| Rounding | Result | Mean | Squared error (expected) |
|---|---|---|---|
| RN | always 3 | 3.0 (bias +0.4) | $0.4^2 = 0.16$ |
| SR | 3 with 60%, 2 with 40% | 2.6 (bias 0) | $p(1-p) = 0.24$ |

In general SR's expected squared error $p(1-p)\Delta^2$ is never below RN's $\min(p,1-p)^2\Delta^2$, because $p(1-p) = \min \cdot \max \ge \min^2$. This is why SR on forward-pass tensors "amplifies quantization error relative to nearest rounding" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), §4.4).

**Many updates, BF16.** A weight $w = 1.0$ gets an update of $+10^{-4}$ for 1,000 steps. The true answer is 1.1. The BF16 gap is $0.0078125$, so $p = 10^{-4}/0.0078125 = 0.0128$.

| Rounding | After 1,000 steps |
|---|---|
| RN | 1.0, every run: each $+10^{-4}$ rounds back down |
| SR | Mean $1.0 + 1000 \times 0.0128 \times 0.0078125 = 1.1$; standard deviation $\sqrt{1000 \times 0.0128 \times 0.9872} \times 0.0078125 \approx 0.028$ |

*In words: per value, SR is noisier; over many values, RN is wrong and SR is right on average with noise that shrinks relative to the signal. Training sums millions of updates, so it wants SR exactly where values accumulate.*

### Error Growth Over Many Operations

For a sum or dot product of length $n$ with unit roundoff $u$ ($2^{-8}$ for BF16), the classical worst-case bound is $O(nu)$. With SR, the errors are zero-mean and (under mild conditions) behave like a martingale, giving probabilistic bounds of order $O(\sqrt{n}\,u)$ ([survey](https://arxiv.org/pdf/2603.06060), §4). Worked: for $n = 4096$ in BF16, $nu = 16$ (a useless bound) while $\sqrt{n}\,u = 0.25$. The deeper version of this analysis belongs in [[Rounding-Error Analysis for GPU Kernels]].

### Random Bits: How Many and How They Are Used

Exact SR from a $q$-bit-wide input needs as many random bits as there are bits being dropped. Hardware uses fewer and gets *limited-precision SR*:

- **Bits used per conversion** ([survey](https://arxiv.org/pdf/2603.06060), Table 1): NVIDIA Blackwell uses 13 bits for FP32→FP16 and 16 bits for FP32→FP8 (up to 16 for 4- and 3-bit significands); AMD MI300 uses 20 (FP32→E4M3) and 21 (FP32→E5M2); Graphcore's IPU uses 13 to 24. Both NVIDIA and AMD take a 32-bit random operand but use different effective precisions, so the same random input does not give the same result on both.
- **Bias from too few bits.** With $N$ random bits and $D$ dropped bits, the natural "add and carry" implementation is unbiased only when $N = D$; for very precise inputs its bias is $-2^{-(N+1)}$ of a gap. Fitzgibbon and Felix (Graphcore) measured that bias making a small nanoGPT diverge with 3 random bits, and proposed rounding the input to $P+N$ bits first ("SRC") to remove it ([On Stochastic Rounding with Few Random Bits](https://arxiv.org/html/2504.20634v1)).
- **How many is enough?** El Arar et al.'s analysis suggests $r \approx \lceil \log_2(n)/2 \rceil$ random bits for sums of length $n$ ([survey](https://arxiv.org/pdf/2603.06060)); a 2026 scaling-law study finds the needed backward precision grows "at least logarithmically with width" ([Wang and Mahoney](https://arxiv.org/pdf/2610.41074)).

## ***How We Got Here***
---
*SR is a 1950s numerical-analysis idea that sat in simulators until deep learning made low precision worth the trouble. It moved into silicon first on AI-specific chips, then on GPUs as FP8 and FP4 training arrived.*

```mermaid
timeline
    title Stochastic rounding, from paper to instruction
    1950s : Proposed in early numerical analysis
    2015 : Gupta et al. train with 16-bit fixed point and SR
    2020 : Graphcore's Colossus IPUs advertise hardware SR
         : Zamirai et al. show SR rescues pure BF16 training
    2024 : AMD MI300 ISA has FP32 to FP8 SR converts
         : LLVM adds gfx950 scaled SR converts
    2025 : Blackwell PTX cvt gains .rs with rbits
         : NVFP4 12B, 10T tokens, SR on gradients
    2026 : SR survey, few-bit bias results, scaling laws
         : BF16 plus SR for RL post-training
```

| Year | Step | Why it mattered |
|---|---|---|
| 2015 | [Gupta, Agrawal, Gopalakrishnan, Narayanan](https://arxiv.org/abs/1502.02551) (ICML) | Showed deep networks train in 16-bit fixed point with SR at little or no accuracy loss, and that the rounding scheme decides the outcome; the paper that put SR into ML. |
| 2020 | Graphcore's second-generation IPU launch: Colossus IPUs "unique in having support for Stochastic Rounding" ([Graphcore, July 2020](https://www.graphcore.ai/posts/introducing-second-generation-ipu-systems-for-ai-at-scale)) | First widely available AI chip with SR as an instruction rounding mode. |
| 2020–21 | [Zamirai, Zhang, Aberger, De Sa](https://arxiv.org/pdf/2010.06192) | Pinned the BF16 accuracy gap on weight-update rounding; SR or Kahan summation closes it (simulated, not on hardware). |
| 2024 | AMD MI300 `CVT_SR_FP8_F32` ([survey](https://arxiv.org/pdf/2603.06060)); LLVM support for gfx950's `v_cvt_scalef32_sr_*` ([LLVM PR 117797](https://lists.llvm.org/pipermail/llvm-branch-commits/2024-November/043870.html)) | First GPU vendor with SR in the ISA. |
| 2025 | Blackwell `cvt .rs` on sm_100a/sm_103a; LLVM builtins and NVVM ops ([PR 160494](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250922/1740988.html), [PR 165736](https://lists.llvm.org/pipermail/mlir-commits/2025-October/138807.html)) | SR for FP16/BF16/FP8/FP6/FP4 targets at convert speed. |
| 2025 | [NVFP4 pretraining](https://arxiv.org/html/2509.25149v2): 12B hybrid Mamba-Transformer, 10T tokens | SR on gradients became a production recipe ingredient, not a research option. |
| 2025 | [AWS (Ozkara, Yu, Park)](https://arxiv.org/pdf/2502.20566), AISTATS | BF16 AdamW with SR on the update beat O1 mixed precision on throughput (up to 1.54×) at similar or better perplexity. |

## ***How It Works***
---
*Every implementation, hardware or software, does the same thing: add random bits below the last kept bit and let the carry decide. What differs is where the random bits come from, how many there are, and which tensors get the treatment.*

### The Carry Trick

For a binary float, rounding off the low $D$ bits with SR is integer arithmetic on the bit pattern: add an $N$-bit uniform random integer to the dropped field, then truncate. A carry into the kept field happens with probability (dropped value)/$2^D$, which is exactly $p$ when $N = D$. The survey describes `.rs` in exactly these terms: it "performs SR by adding random bits to the bits to be rounded off, and using the carry to choose a rounding direction", the same scheme as Graphcore's and AMD's ([survey](https://arxiv.org/pdf/2603.06060)).

For FP32→BF16 the dropped field is the low 16 bits:

```mermaid
packet-beta
  0-15: "Dropped mantissa bits (add 16 random bits here)"
  16-22: "Kept mantissa (7 bits)"
  23-30: "Exponent (8 bits)"
  31: "S"
```

Because floats are sign-magnitude and the exponent sits above the mantissa, the carry correctly moves a value to the next binade (1.99… → 2.0) and works the same for negative numbers (it rounds the magnitude away from zero with probability $p$).

### Blackwell cvt with .rs

What is documented as of November 2026:

| Property | Detail | Source |
|---|---|---|
| Targets | sm_100a and sm_103a (B200, B300); LLVM's NVVM ops require these family-specific targets and its builtin tests guard on PTX 8.7+ | [PR 165736](https://lists.llvm.org/pipermail/mlir-commits/2025-October/138807.html), [PR 160494](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250922/1740988.html), [survey](https://arxiv.org/pdf/2603.06060) |
| Conversions | f32x2 → f16x2, bf16x2 (optional relu, satfinite); f32x4 → E4M3x4, E5M2x4 (FP8), E2M3x4, E3M2x4 (FP6), E2M1x4 (FP4) | [LLVM commit](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20251103/261033.html) |
| Random operand | One 32-bit `rbits` per instruction ("randomness provided via an rbits parameter") | Same |
| Bits used | 13 for FP16 targets, 16 for FP8, up to 16 for FP6/FP4 | [Survey](https://arxiv.org/pdf/2603.06060), Table 1 |
| Not specified | How the 32 bits are split between the two (or four) packed values | Survey notes this gap for the two-value forms |

From CUDA C++ with clang, the FP16 form is a builtin (NVCC users reach the same instruction through inline PTX; see [[PTX and SASS]]):

```cuda
// sm_100a or sm_103a; LLVM's tests guard this builtin on PTX >= 8.7.
__device__ __half2 sr_pack_f16x2(float a, float b, unsigned rbits) {
    return __nvvm_ff2f16x2_rs(a, b, rbits);
}
```

- **Line 2:** two FP32 inputs and one 32-bit word of random bits come in.
- **Line 3:** one instruction converts both values to FP16 with stochastic rounding and packs them; the hardware uses some of the 32 bits for each value. The builtin name and arguments are from LLVM's own test (`__nvvm_ff2f16x2_rs(1.0f, 1.0f, 0)`) ([PR 160494](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250922/1740988.html)).

Two consequences for kernel writers:

- **Reproducibility is in your hands.** Same inputs plus same `rbits` give the same output, so SR is deterministic if the bits are (see [[Deterministic and Batch-Invariant Kernels]]).
- **Portability is not.** The `.rs` forms are on the family-specific `a` targets, and NVIDIA's and AMD's bit usage differ, so a kernel's SR results are not reproducible across vendors ([survey](https://arxiv.org/pdf/2603.06060)).

### Where the Bits Come From in an NVFP4 Quantization Kernel

The convert takes bits; it does not make them. A gradient-quantization kernel (BF16 gradient in, NVFP4 values plus E4M3 block scales out) therefore runs a generator next to the convert:

```mermaid
flowchart LR
    G[BF16 gradient tile] --> A[Block amax over 16 values]
    A --> S[Compute E4M3 block scale]
    S --> X[Scale values to FP4 range]
    R["Counter-based RNG<br/>(seed, step, element index)"] --> RB[32-bit rbits per 4 values]
    X --> C["cvt .rs f32x4 to e2m1x4"]
    RB --> C
    C --> P[Packed FP4 plus scales to HBM]
```

- **One 32-bit word per four FP4 outputs** (from the instruction's shape above). One Philox4x32-10 call yields four 32-bit words ([cuRAND device API](https://docs.nvidia.com/cuda/curand/device-api-overview.html)), enough for 16 FP4 values: one call per NVFP4 block of 16.
- **Address the bits by element, not by thread.** Deriving the counter from (step, tensor, element index) makes the rounding independent of the launch configuration, the same seed-plus-offset discipline as dropout ([[Random Number Generation on GPUs]]).
- **The cost is issue slots, not bandwidth.** Bits born in registers never touch HBM, so the extra work is integer multiplies competing with the quantization math, which is why RNG in fused kernels is a real cost ([[Kernel Fusion]], [[Register Pressure and Spilling]]).
- **What TE documents.** Transformer Engine says SR is "hardware-accelerated using native GPU instructions introduced with the Blackwell architecture", is "enabled only for gradients", and can be turned off with `disable_stochastic_rounding=True` in the recipe ([TE NVFP4 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). Its user guide does not name the generator it uses.

### Emulating It on Older GPUs

On Hopper, Ampere or consumer GPUs, the carry trick in software is exact SR for FP32→BF16 ($N = D = 16$):

```cuda
#include <cuda_bf16.h>

__device__ __nv_bfloat16 sr_bf16(float x, unsigned r) {
    if (isnan(x)) return __float2bfloat16(x);   // keep NaN a NaN
    unsigned u = __float_as_uint(x);
    u += (r & 0xFFFFu);                         // add 16 random bits below the cut
    return __ushort_as_bfloat16((unsigned short)(u >> 16));  // truncate
}
```

- **Line 4:** a NaN whose payload sits only in the low 16 bits would truncate to infinity, so it is passed through the normal convert.
- **Line 5:** reinterpret the float's 32 bits as an integer; no conversion happens.
- **Line 6:** add a uniform 16-bit random number to the 16 bits BF16 will drop. If the dropped value is $f$, a carry into bit 16 happens with probability $f/65536 = p$.
- **Line 7:** keep the top 16 bits, which is the BF16 value; the carry has already rounded it up or not.

Notes: subnormals and binade crossings work because BF16 shares FP32's exponent field. A value just below FP32's largest finite number can carry into infinity, which is the correct SR result for BF16's identical range. One 32-bit random word covers two BF16 values. For FP8 or FP4 targets on GPUs without `.rs`, the same idea works but the dropped field depends on the exponent, so the kernel adds random bits scaled to the target's gap rather than a fixed mask. This is the approach AWS describes for its BF16+SR optimizer step: add uniform noise to the mantissa bits in FP32 and truncate, with "nearly no overhead on throughput" because it runs once per optimizer step ([Ozkara, Yu, Park](https://arxiv.org/pdf/2502.20566)).

### Other Vendors

| Platform | What it has | Source |
|---|---|---|
| AMD MI300 (CDNA 3) | `CVT_SR_FP8_F32` (20 random bits) and the BF8 (E5M2) form (21 bits), each taking a 32-bit random input | [Survey](https://arxiv.org/pdf/2603.06060) |
| AMD gfx950 (CDNA 4) | Scaled SR converts `v_cvt_scalef32_sr_{bf8,fp8}_{f16,bf16,f32}` | [LLVM PR 117797](https://lists.llvm.org/pipermail/llvm-branch-commits/2024-November/043870.html) |
| Graphcore IPU | SR as a rounding mode on a subset of instructions, 13 to 24 bits, after an initial RN to FP32 (so not exact SR) | [Survey](https://arxiv.org/pdf/2603.06060) |
| Google TPU | SR in the matrix unit (MXU); Qwix exposes `bwd_stochastic_rounding` for INT8/INT4/FP8 training | [Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/why-stochastic-rounding-is-essential-for-modern-generative-ai) |
| AWS Trainium | Hardware SR, which the AWS paper emulates on GPUs | [Ozkara, Yu, Park](https://arxiv.org/pdf/2502.20566) |

See [[ROCm and HIP]] for the AMD programming side.

### Which Tensors Get SR

| Tensor | Rounding in current recipes | Evidence |
|---|---|---|
| Gradients into Dgrad and Wgrad (FP4) | **SR** | "applying stochastic rounding to gradient tensors is essential for convergence in the 12B model" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), §4.4, E.3) |
| Weights, activations (forward) | RN | SR on these caused divergence at 1.2B (same, E.3) |
| Other backward tensors | RN | Little gain over gradients-only SR (same) |
| FP32 master weights → BF16 copy | SR (optional) | Matches FP32 or FP16 convergence in BF16 training ([Zamirai et al.](https://arxiv.org/pdf/2010.06192), [Nazemi et al.](https://arxiv.org/pdf/2611.13545)) |
| Inference | RN | Non-determinism is unwanted at serving time ([Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/why-stochastic-rounding-is-essential-for-modern-generative-ai)) |

Graphcore's UE5M3 recipe narrows it further: SR "only for the upstream-gradient operand in the two backward GEMMs", deterministic rounding for weights, saved activations and scale codes ([Hu, Luschi, Balanca, 2026](https://arxiv.org/pdf/2609.02846)). The model-side recipes are covered in [[Low-Precision Training]] and [[Quantization]].

## ***Where It Is Now***
---
*As of November 2026: SR is a standard part of 4-bit training recipes and has hardware support on NVIDIA, AMD, Google and AWS chips, but bit counts, APIs and random sources are vendor-specific, and the research is moving from "use SR" to "how many bits, where, and with what bias".*

- **NVIDIA.** `.rs` converts on sm_100a/sm_103a, exposed in LLVM as clang builtins and NVVM dialect ops (Sept to Nov 2025; RN and RZ variants of the same f32x2 ops followed in [PR 169005](https://lists.llvm.org/pipermail/mlir-commits/2025-November/141347.html)). Transformer Engine's NVFP4 recipe applies hardware SR to gradients by default ([TE guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). The current PTX ISA is 9.4 ([PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)).
- **Recipes.** Every published NVFP4 recipe keeps SR on gradients; the debate is about the other ingredients. Graphcore's UE5M3 (Sept 2026) keeps SR on one gradient operand and drops [[Random Hadamard Transforms in Low-Precision Training Kernels|random Hadamard transforms]]; their 21.2% throughput gain (3,212 → 3,894 tokens/s, 8B model body on one GB200) comes from removing RHT and the BF16 exemption together, not from SR ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)). See [[Low-Precision Formats - FP8, FP4 and MX]].
- **Beyond 4-bit pretraining.** NVIDIA (Nov 2026) applies SR once per optimizer step when casting FP32 shadow weights to BF16 for RL post-training; BF16+SR matches FP16's convergence on 1.5B to 30B-A3B models without loss scaling ([Nazemi et al.](https://arxiv.org/pdf/2611.13545)).
- **Theory catching up.** The survey (v2, July 2026) consolidates error bounds and hardware bit counts ([El Arar et al.](https://arxiv.org/pdf/2603.06060)); Graphcore's few-bit work shows the common implementation is biased when $N < D$ ([Fitzgibbon and Felix](https://arxiv.org/html/2504.20634v1)); Wang and Mahoney (Oct 2026) give scaling laws for where forward vs backward SR bits matter ([paper](https://arxiv.org/pdf/2610.41074)).
- **Standards.** IEEE P3109's draft defines three SR variants (StochasticA, B, C) but "does not specify the number of random bits to be used, or any features of the random number generator" ([survey](https://arxiv.org/pdf/2603.06060), §3).

## ***Trade-offs & Open Problems***
---
*SR trades a bigger per-value error for zero bias, and trades determinism and portability for a cheap instruction whose randomness you must supply and manage.*

| Choice | Option A | Option B |
|---|---|---|
| Rounding | RN: lowest error per value, biased | SR: unbiased, higher variance per value |
| Where | Gradients only (current consensus) | All backward tensors (little gain) or forward (diverges) |
| Bits | Hardware `.rs` (13–16 bits, one instruction) | Software carry trick (any $N$ up to $D$, a few integer ops, any GPU) |
| Random source | Counter-based per element (reproducible, layout-independent) | Per-thread stateful stream (cheaper per draw, tied to launch layout) |
| Alternative to SR for weights | SR on the BF16 copy (no extra memory) | Kahan compensation buffer (deterministic, about 2× weight memory) ([Zamirai et al.](https://arxiv.org/pdf/2010.06192)) |

- **Few-bit bias.** Hardware that uses fewer random bits than dropped bits can be biased; Fitzgibbon and Felix saw a GPT-2 350M run finish at loss 4.06 with the biased form vs 3.14 with corrected forms ([paper](https://arxiv.org/html/2504.20634v1)). Whether 13–16 bits is always enough for long FP32 → FP4 cascades is not settled.
- **Cross-vendor reproducibility.** Different bit counts and unspecified bit-splitting mean the same seed gives different results on NVIDIA and AMD ([survey](https://arxiv.org/pdf/2603.06060)).
- **RNG cost.** Every SR quantization kernel runs a generator; in warp-specialized or epilogue-fused kernels that is issue-slot pressure ([[Warp Specialization]], [[Random Number Generation on GPUs]]). No public microbenchmark yet isolates `.rs` plus Philox cost inside an NVFP4 kernel.
- **Accumulation is a separate problem.** SR applies to converts; how tensor cores round inside the MMA accumulation is fixed by hardware ([[Tensor Core Accumulation Numerics]]).
- **Open question:** whether future GPUs add a hardware random source next to the converter, so kernels stop paying for Philox, and whether SR moves inside the MMA as it has on TPUs.

## ***Resources***
---
*Start with the 2026 survey for theory and the hardware table, the NVFP4 paper for why gradients get SR, and the few-bits paper before trusting any short-random-bit implementation.*

- El Arar, Fasi, Filip, Mikaitis, [What is New in Stochastic Rounding: a Survey on Theory, Hardware, and Applications](https://arxiv.org/pdf/2603.06060) (v2, July 2026): definitions, bounds, Table 1 of hardware bit counts, PTX `.rs`.
- Gupta et al., [Deep Learning with Limited Numerical Precision](https://arxiv.org/abs/1502.02551) (ICML 2015).
- Zamirai et al., [Revisiting BFloat16 Training](https://arxiv.org/pdf/2010.06192): weight-update rounding, SR vs Kahan.
- Fitzgibbon and Felix, [On Stochastic Rounding with Few Random Bits](https://arxiv.org/html/2504.20634v1): SRFF/SRF/SRC and measured bias.
- NVIDIA, [Pretraining Large Language Models with NVFP4](https://arxiv.org/html/2509.25149v2) and the [Transformer Engine NVFP4 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html).
- Hu, Luschi, Balanca, [UE5M3 FP4 Block Scaling](https://arxiv.org/pdf/2609.02846) (Sept 2026).
- Ozkara, Yu, Park, [Stochastic Rounding for LLM Training: Theory and Practice](https://arxiv.org/pdf/2502.20566) (AISTATS 2025).
- Nazemi et al., [Closing the BF16-FP16 Convergence Speed Gap in RL Post-Training with Stochastic Rounding](https://arxiv.org/pdf/2611.13545) (NVIDIA, 2026).
- Wang and Mahoney, [Where, When, and How Many Bits? Scaling Laws for SGD with Stochastic Rounding](https://arxiv.org/pdf/2610.41074) (2026).
- LLVM: [NVVM rs-rounding convert ops (PR 165736)](https://lists.llvm.org/pipermail/mlir-commits/2025-October/138807.html), [commit summary](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20251103/261033.html), [clang builtins (PR 160494)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250922/1740988.html), [AMD gfx950 SR converts (PR 117797)](https://lists.llvm.org/pipermail/llvm-branch-commits/2024-November/043870.html).
- [PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html), `cvt` section, for the authoritative instruction forms.
- Google Cloud, [Why Stochastic Rounding is Essential for Modern Generative AI](https://cloud.google.com/blog/topics/developers-practitioners/why-stochastic-rounding-is-essential-for-modern-generative-ai) (Dec 2025): plain-English intro, TPU and A4X usage.

## ***Related Notes***
---
*SR sits between number formats, random numbers and training recipes.*

- [[Reproducible Floating-Point Summation]] — Kahan and compensated sums, the deterministic way to keep small addends.
- [[Random Number Generation on GPUs]] — Where `rbits` come from: Philox, counters and reproducible offsets.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The FP8/FP6/FP4 formats the `.rs` converts target, and NVFP4 recipes.
- [[Blackwell Architecture]] — The GPU generation that added `.rs`.
- [[Tensor Cores]] — The units that consume the low-precision operands SR produces.
- [[PTX and SASS]] — Reaching `cvt .rs` through inline PTX and family-specific targets.
- [[Deterministic and Batch-Invariant Kernels]] — Keeping SR reproducible run to run.
- [[Kernel Fusion]] — Fusing RNG, scaling and conversion into one quantization pass.
- [[Register Pressure and Spilling]] — The register cost of an in-kernel generator.
- [[Warp Specialization]] — Keeping RNG off the critical path of fused kernels.
- [[Floating-Point Emulation on Tensor Cores]] — Another place where rounding behaviour of low-precision hardware decides accuracy.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Low-precision arithmetic with high-precision answers by a different route.
- [[ROCm and HIP]] — AMD's SR converts on MI300 and CDNA 4.
- [[Rounding-Error Analysis for GPU Kernels]] — Deterministic vs probabilistic error bounds in depth.
- [[Tensor Core Accumulation Numerics]] — Rounding inside the MMA, which SR does not touch.
- [[Floating-Point Semantics]] — IEEE rounding modes and what compilers may change.
- [[Low-Precision Training]] — FP8 and FP4 training recipes that use SR on gradients.
- [[Quantization]] — Formats and model-side quantization methods.
- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The full quantizer around the `.rs` convert: amax, scales, swizzled layout and the columnwise wgrad copies.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — The rotation that bounds SR's variance on wgrad operands, run in the same fused kernel.
- [[Floating-Point Error Analysis Tools]] — Sound and probabilistic error-bound tools, including ProbTaylor's concentration-inequality bounds.
- [[Meshlet and Vertex Compression for GPU Kernels]] — What rounding does to positions in a physics solver.
