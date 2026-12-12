---
tags:
  - gpu-programming
  - kernels
  - optimization
  - numerics
  - floating-point
  - normalization
  - softmax
  - welford
  - low-precision
aliases:
  - Normalization Kernel Numerics
  - Softmax Numerics
  - Welford in LayerNorm
  - Online Softmax Numerics
status: complete
sources:
  - https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf
  - https://arxiv.org/pdf/1805.02867
  - https://arxiv.org/pdf/1909.03469
  - https://arxiv.org/abs/2307.08691
  - https://arxiv.org/pdf/2407.08608
  - https://arxiv.org/html/2603.05451v1
  - https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf
  - https://arxiv.org/pdf/2510.04212
  - https://www.iclr.cc/virtual/2026/oral/10011904
  - https://arxiv.org/pdf/2610.31642
  - https://arxiv.org/pdf/2611.09225
  - https://arxiv.org/html/2410.10989v1
  - https://github.com/linkedin/Liger-Kernel
  - https://github.com/NVIDIA/apex/blob/master/csrc/layer_norm_cuda_kernel.cu
  - https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/layer_norm_kernel.cu
  - https://github.com/triton-lang/triton/blob/main/python/tutorials/05-layer-norm.py
  - https://pytorch.org/blog/sota-normalization-performance-with-torch-compile/
  - https://docs.nvidia.com/deeplearning/transformer-engine/api/c/normalization.html
  - https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/layernorm/
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Variance Three Ways|Variance Three Ways]]
    - [[#The Condition Number Decides|The Condition Number Decides]]
    - [[#Safe Softmax and Its Error|Safe Softmax and Its Error]]
    - [[#Online Softmax, Worked|Online Softmax, Worked]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Fused LayerNorm Kernel|Anatomy of a Fused LayerNorm Kernel]]
    - [[#Welford Per Thread, Chan Across Threads|Welford Per Thread, Chan Across Threads]]
    - [[#When Two-Pass Is Free|When Two-Pass Is Free]]
    - [[#Measured - Five Variance Methods in FP32|Measured: Five Variance Methods in FP32]]
    - [[#RMSNorm - Overflow and Casting Order|RMSNorm: Overflow and Casting Order]]
    - [[#Online Softmax in Practice|Online Softmax in Practice]]
    - [[#Inside Attention - Rescaling, Skipped Rescaling and the BF16 Bias|Inside Attention: Rescaling, Skipped Rescaling and the BF16 Bias]]
    - [[#Backward Passes Cancel Too|Backward Passes Cancel Too]]
    - [[#What Each Library Does|What Each Library Does]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Normalization and softmax are short row reductions, but each hides a classic numerical trap: variance by $E[x^2]-E[x]^2$ cancels catastrophically, and softmax overflows unless you subtract the row maximum. Fused kernels avoid both with FP32 statistics, Welford or two-pass variance, and online max tracking, and the remaining errors now come from low-precision I/O, approximate exponentials and backward-pass cancellation.*

- **Variance.** The one-pass formula has error growing like $N\kappa^2 u$, where $\kappa$ is roughly mean over standard deviation; two-pass and Welford grow like $N\kappa u$ or better ([Chan, Golub & LeVeque](https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf)). In FP32, a row of 8,192 values with mean 300 and standard deviation 0.5 gave a **161% error** one-pass and $7 \times 10^{-8}$ with per-thread Welford plus tree merges (this note's experiment).
- **Parallel Welford.** Each thread runs Welford over its slice; threads merge $(n, \bar x, M_2)$ triples with Chan's formula through warp shuffles and shared memory. Apex and PyTorch's LayerNorm kernels do exactly this, in FP32 even for FP16 and BF16 inputs.
- **Softmax.** Subtracting the max "does not lessen the accuracy" and prevents overflow ([Blanchard, Higham & Mary](https://arxiv.org/pdf/1909.03469)). Online softmax computes max and sum in one pass by rescaling the running sum, and its merge is associative, which is what makes [[FlashAttention]] and [[Attention State Merging and Cascade Attention]] possible ([Milakov & Gimelshein](https://arxiv.org/pdf/1805.02867)).
- **The live problems (Dec 2026).** BF16 rounding in attention's $\bar P V$ is biased when $\bar P = 1$ and has derailed training ([Qiu & Yao](https://arxiv.org/pdf/2510.04212)); softmax and cross-entropy gradients cancel to zero once the top probability rounds to 1 ([Barron et al.](https://arxiv.org/pdf/2610.31642)); and Blackwell kernels now replace hardware `exp` with polynomials or one-line bit tricks to keep up with tensor cores ([FlashAttention-4](https://arxiv.org/html/2603.05451v1); [AMD Fused-Softmax](https://arxiv.org/pdf/2611.09225)).

## ***The Problem***
---
*Normalization and softmax run on every token of every layer, read BF16 or FP8, and feed tensor cores. They are memory-bound, so kernel writers want one pass over HBM; but the obvious one-pass formulas are the numerically worst ones.*

| Kernel | What it computes per row | Naive trap |
|---|---|---|
| LayerNorm | $y = \dfrac{x - \bar x}{\sqrt{\sigma^2 + \epsilon}} \gamma + \beta$ | $\sigma^2 = \overline{x^2} - \bar x^2$ cancels when the mean is large relative to the spread |
| RMSNorm | $y = \dfrac{x}{\sqrt{\overline{x^2} + \epsilon}} \gamma$ | $\sum x_i^2$ overflows FP16 (max 65,504) once $\lvert x \rvert > 256$, or sooner over a long row |
| Softmax | $y_i = e^{x_i} / \sum_j e^{x_j}$ | $e^{x}$ overflows FP32 for $x > 88.7$ and FP16 for $x > 11.1$ |
| Cross-entropy | $-\log y_t$ and gradient $y - \text{onehot}(t)$ | The target's gradient rounds to 0 when $y_t$ rounds to 1 |
| Attention | Softmax over a row split across tiles | The max is not known until the whole row is seen |

Why this matters beyond a few ulps:

- **These ops sit on the residual path.** Every transformer layer normalizes its input; an error in the statistics scales the whole row ([[Residual Stream and Normalization]]).
- **Low precision makes it worse.** The input is BF16 or FP8 and the output may be FP8 for the next GEMM ([[Low-Precision Formats - FP8, FP4 and MX]]), so the statistics are the only place precision can be kept.
- **Training compounds bias.** A rounding error that always points the same way does not average out over steps. That is how a BF16 softmax-times-V detail broke GPT-2 training ([Qiu & Yao](https://arxiv.org/pdf/2510.04212)).
- **Parallel order changes results.** How a row is split across threads, warps and blocks changes the rounding, which matters for [[Deterministic and Batch-Invariant Kernels]].

## ***Foundations***
---
*Four ideas: the three ways to compute a variance, the condition number that predicts which one fails, why shifting softmax by the max is safe, and how online softmax rescales a running sum.*

### Variance Three Ways

For a row $x_1, \dots, x_N$ with mean $\bar x$, the quantity needed is $S = \sum_i (x_i - \bar x)^2$ (then $\sigma^2 = S/N$).

| Method | Passes over data | Formula | Error bound ([Chan, Golub & LeVeque](https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf), Table 1) |
|---|---|---|---|
| Textbook one-pass | 1 | $S = \sum x_i^2 - \frac{1}{N}(\sum x_i)^2$ | $N\kappa^2 u$ |
| Two-pass | 2 | mean first, then $\sum (x_i - \bar x)^2$ | $Nu + N^2\kappa^2u^2$ |
| Welford (updating) | 1 | update $\bar x$ and $S$ per element | $N\kappa u$ |
| Pairwise (Chan) | 1, tree-shaped | merge partial $(n, T, S)$ triples | $\kappa u \log_2 N$ (the authors call it a conjecture) |

Welford's update for a new value $x$ with count $n$, mean $\bar x$ and sum of squares $M_2$:

$$
n \leftarrow n + 1,\quad \delta = x - \bar x,\quad \bar x \leftarrow \bar x + \frac{\delta}{n},\quad M_2 \leftarrow M_2 + \delta\,(x - \bar x_{\text{new}})
$$

Plain reading: move the mean a fraction $1/n$ of the way toward the new value, and add the product of the distances to the old and new mean. Nothing large is ever subtracted from anything large.

Chan's merge of two partial results $A$ and $B$:

$$
n = n_A + n_B,\quad \delta = \bar x_B - \bar x_A,\quad \bar x = \bar x_A + \delta\frac{n_B}{n},\quad M_2 = M_{2,A} + M_{2,B} + \delta^2 \frac{n_A n_B}{n}
$$

Plain reading: two groups' spreads add, plus a term for how far apart their means are. This is what makes variance a parallel reduction ([[Parallel Reduction and Scan]]).

### The Condition Number Decides

The condition number of the variance problem is

$$
\kappa = \frac{\lVert x \rVert_2}{\sqrt{S}} \approx \sqrt{1 + \frac{\bar x^2}{\sigma^2}}
$$

Plain reading: $\kappa$ is about the mean divided by the standard deviation, so data that is far from zero compared with its spread is badly conditioned ([Chan, Golub & LeVeque](https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf)).

Worked, FP32 ($u = 2^{-24} \approx 6 \times 10^{-8}$), $N = 8192$, mean 300, standard deviation 0.5:

- $\kappa \approx 300/0.5 = 600$, so $\kappa^2 u \approx 3.6\times10^5 \times 6\times10^{-8} \approx 0.021$.
- Textbook bound: $N\kappa^2u \approx 176$, i.e. no correct digits promised.
- Welford bound: $N\kappa u \approx 0.29$; pairwise conjecture: $\kappa u \log_2 N \approx 4.7 \times 10^{-4}$.

Bounds are worst cases; the measured errors below are much smaller for the good methods, but the one-pass formula really does fail. Real activations have outlier channels and large means after residual adds, so $\kappa$ in the hundreds is not exotic. The same cancellation, worked with a mean of 1000, is in [[Rounding-Error Analysis for GPU Kernels#Cancellation in a Normalization Kernel, Worked|Rounding-Error Analysis]].

### Safe Softmax and Its Error

Softmax is shift-invariant: $\text{softmax}(x) = \text{softmax}(x - a)$ for any $a$. Choosing $a = \max_i x_i$ makes every exponent $\le 0$, so nothing overflows and the largest term is exactly 1.

Blanchard, Higham and Mary bound the shifted algorithm's normwise relative error by about $(n + 2 + 2(x_{\max} - x_{\min}))\,u$ and conclude that "shifting by the largest element of the input vector does not lessen the accuracy". In their FP16 tests the unshifted formula overflowed on 475 of 2,500 vectors ([arXiv 1909.03469](https://arxiv.org/pdf/1909.03469)).

They also compare two ways to form the output:

| Form | Expression | Verdict |
|---|---|---|
| Divide | $y_i = e^{x_i - a} / \sum_j e^{x_j - a}$ | Recommended |
| Division-free | $y_i = e^{x_i - \text{LSE}(x)}$ | Larger bound, "typically less accurate" in experiments |

The division-free form is what an attention backward pass uses when it recomputes probabilities from a saved log-sum-exp, a cheap choice whose extra error is usually invisible next to BF16 inputs ([FlashAttention-2](https://arxiv.org/abs/2307.08691)).

### Online Softmax, Worked

Safe softmax needs three passes: max, sum, then output. Milakov and Gimelshein fused the first two by keeping a running max $m$ and a running sum $d$ measured relative to it ([arXiv 1805.02867](https://arxiv.org/pdf/1805.02867)):

$$
m_j = \max(m_{j-1}, x_j),\qquad d_j = d_{j-1}\, e^{m_{j-1} - m_j} + e^{x_j - m_j}
$$

Plain reading: when a new maximum appears, shrink the old sum to the new reference point, then add the new term.

Worked, a row split into two tiles $[2, 1]$ and $[5, 3]$:

| Step | $m$ | $d$ |
|---|---|---|
| Tile 1 | 2 | $e^0 + e^{-1} = 1.3679$ |
| Tile 2 arrives, rescale | 5 | $1.3679 \times e^{2-5} = 0.0681$ |
| Add tile 2 | 5 | $0.0681 + e^{0} + e^{-2} = 1.2034$ |

The exact sum, $e^{-3} + e^{-4} + 1 + e^{-2} = 1.2034$, matches. The pairs $(m, d)$ merge with the same rule, and the merge is associative and commutative, so tiles, warps and blocks can combine in any tree. The paper notes $1 \le d_j \le j$, so the sum cannot overflow FP32 for any practical row length, and memory traffic falls from 4 to 3 accesses per element.

## ***How We Got Here***
---
*The mathematics is from statistics in the 1960s to 1980s and numerical analysis around 2019; GPU kernels adopted it as normalization and attention became memory-bound, and low-precision training in 2024 to 2026 exposed the next layer of problems.*

```mermaid
timeline
    title Numerics of normalization and softmax kernels
    1962 : Welford's updating formula for variance
    1979-83 : Chan, Golub and LeVeque - pairwise merge, error bounds
    2017-18 : Apex fused LayerNorm with Welford and Chan merges
           : Milakov and Gimelshein - online softmax
    2019 : Blanchard, Higham and Mary - error analysis of shifted softmax
    2022-24 : FlashAttention 1 to 3 - online softmax across tiles, FP8 attention
    2024 : Liger Kernel - Triton RMSNorm casting modes, online-softmax cross-entropy
    2025 : Qiu and Yao - biased BF16 rounding in attention breaks training
    2026 : FlashAttention-4 - polynomial exp2, skipped rescaling
         : Barron et al. - softmax collapse in gradients
         : AMD Fused-Softmax - exponent folded into the GEMM
```

| When | What happened | Why it mattered |
|---|---|---|
| 1962 to 1983 | Welford's update; Chan, Golub and LeVeque analyse all variance algorithms and give the pairwise merge ([paper](https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf)) | The parallel-merge formula every GPU kernel uses |
| ~2018 | NVIDIA Apex ships `cuWelfordOnlineSum` and `cuChanOnlineSum`, with FP32 accumulation for half inputs ([source](https://github.com/NVIDIA/apex/blob/master/csrc/layer_norm_cuda_kernel.cu)) | The template later copied into PyTorch and Megatron |
| May 2018 | Online softmax: 1.3x faster softmax and up to 5x faster softmax plus top-k on a V100 ([arXiv 1805.02867](https://arxiv.org/pdf/1805.02867)) | The rescaling recurrence later used by FlashAttention |
| 2019 | Shifted log-sum-exp and softmax analysed; shifting shown harmless ([arXiv 1909.03469](https://arxiv.org/pdf/1909.03469)) | The theory behind "subtract the max" |
| 2022 to 2024 | [[FlashAttention]] tiles attention with online softmax; FlashAttention-3 adds FP8 with block scales and Hadamard rotations, 2.6x lower error than plain FP8 ([arXiv 2407.08608](https://arxiv.org/pdf/2407.08608)) | Softmax statistics in FP32 while matmuls go low-precision |
| Oct 2024 | Liger Kernel: fused Triton RMSNorm and LayerNorm, online-softmax cross-entropy that computes gradients in the forward pass ([arXiv 2410.10989](https://arxiv.org/html/2410.10989v1)) | Made the casting order a visible, per-model choice |
| Oct 2025 | Qiu and Yao: BF16 accumulation of $\bar P V$ is biased when $\bar P = 1$, causing GPT-2 training to fail; fix by changing the max ([arXiv 2510.04212](https://arxiv.org/pdf/2510.04212)); later an ICLR 2026 oral ([ICLR](https://www.iclr.cc/virtual/2026/oral/10011904)) | First mechanistic link from softmax rounding to a training failure |
| Mar 2026 | FlashAttention-4 on B200: software `exp2` on part of each row, rescaling only when the max jumps by more than 8 in log2 units ([arXiv 2603.05451](https://arxiv.org/html/2603.05451v1)) | Accuracy traded explicitly for exponential throughput |
| Oct 2026 | Barron, Gnanapragasam and Tschannen: softmax and cross-entropy gradients lose the target entry once its probability rounds to 1 ([arXiv 2610.31642](https://arxiv.org/pdf/2610.31642)); Liger adopts a correction | Backward-pass cancellation becomes a kernel concern |
| Nov 2026 | AMD Fused-Softmax on MI355X: Schraudolph exponential folded into the score GEMM, 1.77% RMS error, within the MXFP quantization floor ([arXiv 2611.09225](https://arxiv.org/pdf/2611.09225)) | Approximate softmax for block-scaled attention |

## ***How It Works***
---
*A production normalization kernel keeps one row on chip, accumulates FP32 statistics with Welford or two passes over registers, merges across threads with Chan's formula, and casts only at the output. Softmax kernels do the same with $(m, d)$ pairs. The details below are where libraries differ.*

### Anatomy of a Fused LayerNorm Kernel

```mermaid
flowchart LR
    A["Load row slice<br/>BF16 or FP16 from HBM"] --> B["Upcast to FP32<br/>in registers"]
    B --> C["Per-thread Welford<br/>(n, mean, M2)"]
    C --> D["Warp merge<br/>Chan via __shfl"]
    D --> E["Cross-warp merge<br/>Chan via shared memory"]
    E --> F["mean, rstd = rsqrt(M2/N + eps)<br/>FP32"]
    F --> G["y = (x - mean) * rstd * gamma + beta<br/>FP32"]
    G --> H["Cast and store y<br/>BF16, or FP8 with a scale"]
    F --> I["Store mean, rstd<br/>FP32, for backward"]
```

Every arrow after the first stays on chip. The only HBM traffic is the row in, the row out, and two FP32 numbers per row saved for the backward pass, which is why the kernel runs at memory bandwidth ([[Kernel Fusion]]; [[Roofline Model and Arithmetic Intensity]]).

### Welford Per Thread, Chan Across Threads

Apex's merge, as it appears in its CUDA source ([layer_norm_cuda_kernel.cu](https://github.com/NVIDIA/apex/blob/master/csrc/layer_norm_cuda_kernel.cu)), with `U` = `float` for half inputs:

```cuda
template <typename U>
__device__ void cuChanOnlineSum(const U muB, const U sigma2B, const U countB,
                                U& mu, U& sigma2, U& count) {
  U delta = muB - mu;
  U nA = count, nB = countB;
  count = count + countB;
  U nX = count;
  if (nX > U(0)) {
    nA = nA / nX;  nB = nB / nX;
    mu = nA * mu + nB * muB;
    sigma2 = sigma2 + sigma2B + delta * delta * nA * nB * nX;
  } else { mu = U(0); sigma2 = U(0); }
}
```

Line by line:

- `delta = muB - mu`: how far apart the two partial means are.
- `count = count + countB`: the merged element count.
- `nA = nA / nX; nB = nB / nX`: each side's share of the elements.
- `mu = nA * mu + nB * muB`: the merged mean as a weighted average.
- `sigma2 = ... + delta * delta * nA * nB * nX`: Chan's correction term $\delta^2 n_A n_B / n$, written with the shares.
- The `else` branch handles two empty partials (threads past the end of a short row).

The caller loads a partner's triple with `WARP_SHFL` at halving offsets, then repeats through shared memory across warps, exactly the shape of a tree reduction.

PyTorch's own LayerNorm kernel (main branch, read Dec 11, 2026) changed one line in its copy. Its merge computes $\bar x = \bar x_A + \delta \cdot n_B/n$, with the comment that this is a "Welford increment, not a weighted average of the two means: the rounding of nA and nB does not guarantee nA+nB == 1, even with an exact reciprocal" ([layer_norm_kernel.cu](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/layer_norm_kernel.cu)). Plain reading: if the two rounded shares sum to $1 + \varepsilon$, a weighted average of two equal means comes out slightly wrong; the increment form returns the mean exactly when $\delta = 0$. The same file replaces the per-element division by multiplication with a reciprocal, commented "proper division is slow, this is less accurate but noticeably faster".

### When Two-Pass Is Free

Welford costs a division (or reciprocal) per element and an extra count register. If the whole row fits in registers or shared memory, the second pass of the two-pass method reads on-chip data, not HBM, so it costs a few FLOPs and no bandwidth.

- **Liger's LayerNorm** loads the row once, upcasts to FP32, computes `mean = tl.sum(X_f32) / n_cols`, then `var = tl.sum(X_centered * X_centered) / n_cols` on the same registers ([Liger source](https://github.com/linkedin/Liger-Kernel)).
- **Triton's LayerNorm tutorial** loops over the row in `BLOCK_SIZE` chunks three times (mean, variance, normalize), relying on L2 to keep the second and third reads cheap ([tutorial](https://github.com/triton-lang/triton/blob/main/python/tutorials/05-layer-norm.py)).
- **Welford earns its cost** when a row is streamed once and not kept, or when the row is split across blocks or across a [[Thread Block Clusters and Distributed Shared Memory|cluster]], because then partial results must be merged and Chan's formula is the merge.

Each partial accumulates in FP32 in every library examined. Accumulating in BF16 would give $u = 2^{-8}$, so even the two-pass method would carry percent-level error on a long row ([[Rounding-Error Analysis for GPU Kernels]]).

### Measured: Five Variance Methods in FP32

This note's experiment: NumPy with every operation rounded to FP32, rows of $N = 8192$ normal values with standard deviation 0.5, error relative to an FP64 reference. "Tree" means 256 lanes each accumulate a strided slice, then merge pairwise, the shape of a block reduction.

| Method | Mean 0 ($\kappa \approx 1$) | Mean 30 ($\kappa \approx 60$) | Mean 300 ($\kappa \approx 600$) |
|---|---|---|---|
| One-pass, sequential | $1.3\times10^{-6}$ | $1.7\times10^{-2}$ | $1.6$ (161%) |
| One-pass, tree | $5.2\times10^{-8}$ | $3.0\times10^{-6}$ | $5.7\times10^{-2}$ |
| Two-pass, sequential | $2.2\times10^{-6}$ | $1.8\times10^{-6}$ | $4.6\times10^{-6}$ |
| Welford, sequential | $1.1\times10^{-6}$ | $1.2\times10^{-6}$ | $6.1\times10^{-6}$ |
| Welford per lane + Chan tree | $5.2\times10^{-8}$ | $1.8\times10^{-7}$ | $7.2\times10^{-8}$ |

What it shows:

- The one-pass formula's error grows with $\kappa^2$ exactly as the bound predicts, and a tree only buys a constant factor.
- Two-pass and Welford are flat in $\kappa$.
- The GPU-shaped Welford tree is the most accurate of all, because short per-lane sums and a $\log_2$-depth merge both limit error growth. Parallelism helps here, it does not hurt.

### RMSNorm: Overflow and Casting Order

RMSNorm needs only $\overline{x^2}$, so there is no cancellation, but there is range. In this note's experiment, summing the squares of 4,096 FP16 values with standard deviation 8 overflows to `inf` (the true sum is 266,143; FP16 tops out at 65,504). A single $\lvert x \rvert > 256$ overflows its own square. FP32 accumulation is therefore not optional, even though RMSNorm is "easy".

Where to cast back to BF16 is a model-specific choice, and kernels must match the reference model bit for bit to be drop-in. Liger exposes it as `casting_mode` ([Liger source](https://github.com/linkedin/Liger-Kernel)):

| Mode | Statistics | Weight multiply | Matches |
|---|---|---|---|
| `llama` | FP32 $\overline{x^2}$ and `rstd` | Cast $x \cdot \text{rstd}$ back to input dtype, then multiply by $\gamma$ in BF16 | Llama-style models |
| `gemma` | FP32 | Everything in FP32, $x \cdot \text{rstd} \cdot (\text{offset} + \gamma)$, cast once at the end | Gemma |
| `none` | No upcast; `eps` and `offset` cast to the input dtype | Input dtype | Keeps the input dtype throughout |

vLLM's `GemmaRMSNorm` documents the same two differences: it uses $x(1 + w)$ instead of $xw$, and casts after the multiply, `(x * w).to(orig_dtype)`, rather than before ([vLLM docs](https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/layernorm/)).

Why $1 + w$ must be formed in FP32, worked: BF16 has 7 stored mantissa bits, so the spacing of numbers just above 1 is $2^{-7} = 0.0078$. A learned $w = 0.003$ gives $1 + w = 1.003$, which rounds to **exactly 1.0** in BF16, and the weight has no effect. Transformer Engine's zero-centered gamma has the same issue and a switch, `nvte_enable_zero_centered_gamma_in_weight_dtype`, controlling whether `gamma += 1.0` happens in the weight dtype or the compute dtype ([TE 2.21 docs](https://docs.nvidia.com/deeplearning/transformer-engine/api/c/normalization.html)).

Liger also pins `eps` and `offset` to FP32 inside the kernel, with a comment that `torch.compile` otherwise specializes them to FP64 and "silently promotes mean_square, rsqrt and the weight multiply to float64, roughly halving throughput". Precision leaks can go up as well as down.

### Online Softmax in Practice

Liger's multi-block softmax forward is the recurrence verbatim ([Liger source](https://github.com/linkedin/Liger-Kernel)):

```python
m = float("-inf")
d = 0.0
for start in tl.range(0, n_cols, BLOCK_SIZE):
    idx = start + offs
    mask = idx < n_cols
    xblk = tl.load(X_ptr + row_id * X_row_stride + idx, mask=mask, other=-float("inf"))
    blk_max = tl.max(xblk, axis=0)
    new_m = tl.maximum(m, blk_max)
    d = d * tl.exp(m - new_m) + tl.sum(tl.exp(xblk - new_m), axis=0)
    m = new_m
```

Line by line (cache hints dropped):

- `m`, `d`: the running max starts at $-\infty$ and the running sum at 0, both scalars (FP32).
- `idx`, `mask`: the columns of this chunk, and which of them exist.
- Load one chunk, padding the tail with $-\infty$ so it contributes $e^{-\infty} = 0$.
- `blk_max`: the chunk's maximum.
- `new_m`: the row maximum so far.
- `d * tl.exp(m - new_m)`: shrink the old sum to the new reference; the factor is 1 when the max did not move.
- `+ tl.sum(tl.exp(xblk - new_m))`: add the chunk, summed as a tree inside the block.

How much accuracy does online softmax cost? This note's FP32 experiment, $N = 32{,}768$ normal logits, relative error of the normalizer:

| Row | Three-pass, sequential sum | Online, per element | Online, tiles of 128 |
|---|---|---|---|
| Random order, scale 3 | $2.9\times10^{-5}$ (12 rescales) | $2.8\times10^{-5}$ | $3.2\times10^{-7}$ (7 rescales) |
| Sorted ascending, scale 3 | $1.4\times10^{-7}$ | $9.2\times10^{-7}$ (32,762 rescales) | $1.2\times10^{-8}$ (256 rescales) |

Plain reading: rescaling adds error only when the max changes thousands of times (sorted input, worst case), and even then stays below $10^{-6}$. The summation order matters far more: tiled kernels sum each tile as a tree, which is why they beat the sequential three-pass loop. Online softmax is safe; long sequential accumulators are not.

### Inside Attention: Rescaling, Skipped Rescaling and the BF16 Bias

In [[FlashAttention]] the online recurrence carries a third quantity, the output accumulator $O$, which must be rescaled by the same factor $e^{m_{\text{old}} - m_{\text{new}}}$ whenever the max moves. Three numerical choices sit in that loop.

**Statistics in FP32, probabilities in low precision.** FlashAttention-3 attributes its lower FP16 error to intermediate softmax results "kept in FP32". For FP8 it adds per-block scales and multiplies $Q$ and $K$ by a random Hadamard rotation before quantizing; on inputs with 0.1% outliers, RMSE fell from $2.4\times10^{-2}$ (plain FP8) to $9.1\times10^{-3}$, and the rotation did nearly all the work (without it: $2.4\times10^{-2}$) ([arXiv 2407.08608](https://arxiv.org/pdf/2407.08608), Table 3).

**Skipped rescaling.** On B200, a tensor core does 8,192 BF16 MMA operations per clock per SM but the special function unit does 16 exponentials ([arXiv 2603.05451](https://arxiv.org/html/2603.05451v1)), so every `exp` and rescale is expensive. FlashAttention-4 rescales only when the running max rises by more than $\tau$, "typically set to log2(256)=8.0, corresponding to a rescaling factor of 256.0"; otherwise it keeps the stale max and lets probabilities exceed 1 by up to 256, which BF16 and FP32 hold easily. The true denominator is recovered at the end. In this note's simulation with $\tau = 8$ in log2 units, rescales on the sorted row dropped from 256 to 4 and the normalizer error stayed at $6.5\times10^{-8}$.

**Approximate exponentials.** FlashAttention-4 computes $2^x$ with Cody-Waite range reduction and a polynomial on the FMA units for 10 to 25% of each row, leaving the rest on `MUFU.EX2`. A degree-3 polynomial has a max FP32 relative error of $8.77\times10^{-5}$ (versus $1.41\times10^{-7}$ for the hardware), but "matches hardware to within 1 BF16 ULP on 99% of inputs", which suffices because $P$ is consumed in BF16 ([arXiv 2603.05451](https://arxiv.org/html/2603.05451v1)).

**The $\bar P = 1$ bias.** Qiu and Yao traced a GPT-2 training failure on A100s with BF16 [[FlashAttention]] to the forward product $\bar P V$. When a row's max is repeated, several entries of $\bar P = e^{S - \text{rowmax}(S)}$ equal exactly 1, so the products are just values of $V$ (mostly negative in the failing head); adding same-sign values with sticky bits set rounds asymmetrically, giving a consistently negative error in $O$ that a low-rank pattern in the weights then accumulates ([arXiv 2510.04212](https://arxiv.org/pdf/2510.04212)). Their fix keeps every $\bar P < 1$:

$$
m = \begin{cases} \beta \cdot \text{rowmax}(S) & \text{max repeated and positive},\ \beta \in [2, 8] \\ 0 & \text{max repeated and negative} \\ \text{rowmax}(S) & \text{otherwise} \end{cases}
$$

Plain reading: shift by a bit more than the max so no probability is exactly 1. It is exact in real arithmetic because softmax is shift-invariant, and they rejected a fixed offset because it "would cause the computed values of $\bar P$ to be consistently rounded in one direction". This is a different source of bias from tensor-core truncation ([[Tensor Core Accumulation Numerics]]), and both push errors the same way on every step.

### Backward Passes Cancel Too

The backward formulas contain their own subtractions:

| Op | Gradient | Where it cancels |
|---|---|---|
| Softmax | $\nabla x = y \odot (\nabla y - \langle \nabla y, y \rangle)$ | At the argmax $k$, once $y_k$ rounds to 1, $\nabla y_k - \langle \nabla y, y\rangle \approx 0$ |
| Cross-entropy | $y - \text{onehot}(t)$ | $y_t - 1$ rounds to 0 for margins above about 5.5 (BF16), 16.6 (FP32), 36.7 (FP64) |
| LayerNorm | $\text{rstd}\,(g - \bar g - \hat x\,\overline{g\hat x})$ with $g = \nabla y \odot \gamma$ | When $g$ is nearly constant along the row |

Barron, Gnanapragasam and Tschannen call the cross-entropy case softmax collapse: "the target gradient rounds to 0.0 while the non-target gradients do not", so the gradients no longer sum to zero. Their fix computes the target probability from the margin $m = -\text{LSE}_{j\ne t}(z_j - z_t)$ without ever forming $1 + e^{-m}$ in a way that rounds, and they report it removes "slingshot" loss spikes in their grokking experiments; they also note such margins "are uncommon in standard large-scale training" ([arXiv 2610.31642](https://arxiv.org/pdf/2610.31642)). Liger's softmax backward now applies the same idea at the argmax, using $1 - y_k = \sum_{j\ne k} y_j$ so that $\nabla x_k = y_k \sum_{j\ne k} y_j(\nabla y_k - \nabla y_j)$ "doesn't cancel" ([Liger source](https://github.com/linkedin/Liger-Kernel)).

For LayerNorm and RMSNorm backward, the reduction over the batch for $\nabla\gamma$ and $\nabla\beta$ is the other numerics question. Liger adopted a two-stage reduction over atomics ([arXiv 2410.10989](https://arxiv.org/html/2410.10989v1)), and the PyTorch team notes that the Triton tutorial's lock-and-atomics approach "leads to numerical inconsistencies", which Inductor's split reduction into a workspace avoids ([PyTorch blog](https://pytorch.org/blog/sota-normalization-performance-with-torch-compile/)). See [[Deterministic and Batch-Invariant Kernels]] for why fixed reduction trees matter.

### What Each Library Does

| Library (as read Dec 2026) | Variance | Accumulator | Notes |
|---|---|---|---|
| NVIDIA Apex fused LayerNorm/RMSNorm | Welford per thread, Chan merge across lanes and warps | FP32 for half inputs | RMS path sums squares only ([source](https://github.com/NVIDIA/apex/blob/master/csrc/layer_norm_cuda_kernel.cu)) |
| PyTorch eager LayerNorm (CUDA) | Welford with reciprocal-multiply; Welford-increment merge | `acc_type` (FP32 for half) | ROCm gfx90a path avoids the fast reciprocal for accuracy ([source](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/layer_norm_kernel.cu)) |
| Triton tutorial LayerNorm | Two-pass over HBM chunks | FP32 | Teaching code; backward uses locks and atomics ([tutorial](https://github.com/triton-lang/triton/blob/main/python/tutorials/05-layer-norm.py)) |
| Liger Kernel | Two-pass on registers (LayerNorm); FP32 mean square (RMSNorm) | FP32 | `casting_mode` per model; argmax correction in softmax backward ([repo](https://github.com/linkedin/Liger-Kernel)) |
| torch.compile (Inductor) | Persistent reduction under about 1,024 columns, looped above | FP32 | At parity with Quack on H100 and B200 for most shapes, April 2026 ([PyTorch blog](https://pytorch.org/blog/sota-normalization-performance-with-torch-compile/)) |
| Transformer Engine 2.21 | Not documented on the API page | Saves `mu` and `rsigma` | Zero-centered gamma, choice of dtype for `gamma + 1` ([docs](https://docs.nvidia.com/deeplearning/transformer-engine/api/c/normalization.html)) |
| FlashAttention-3/4 | Online softmax per tile | FP32 statistics | FP8 block scales and Hadamard (FA3); polynomial `exp2`, $\tau = 8$ skipped rescale (FA4) |

## ***Where It Is Now***
---
*As of December 11, 2026: the statistics side is settled (FP32, Welford or on-chip two-pass, Chan merges), and the research has moved to what happens around it: approximate exponentials to keep up with tensor cores, low-precision probabilities, and rounding bias that only shows up over many training steps.*

- **Normalization kernels are a solved bandwidth problem.** PyTorch's April 2026 post reports `torch.compile` at parity with Quack for most LayerNorm and RMSNorm shapes on H100 and B200, and RMSNorm backward 1.45x faster than Liger and 1.34x faster than Quack on a B200 ([PyTorch blog](https://pytorch.org/blog/sota-normalization-performance-with-torch-compile/)). Numerics are the same across them: FP32 statistics.
- **Library code is still being tightened.** PyTorch's merge now uses the Welford increment form with an explicit comment about rounded shares, and Liger pinned scalar arguments to FP32 after finding FP64 promotion under `torch.compile` (both read on main, Dec 11, 2026).
- **Softmax exponentials are the bottleneck on Blackwell.** FlashAttention-4 reached up to 1,613 TFLOPS (71% utilization) in BF16 on B200 partly by emulating `exp2` and skipping rescales; it notes that B300/GB300 double the exponential rate to 32 per clock per SM, which reduces the need for emulation ([arXiv 2603.05451](https://arxiv.org/html/2603.05451v1)). FA4 appeared at MLSys 2026 ([proceedings](https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf)).
- **Approximate softmax for MX formats.** AMD's Fused-Softmax (Nov 2026) folds a Schraudolph exponential into the score GEMM, raises a "frozen" max only when a tile overflows (rollback gate $2^{32}$, triggered on 0.063% of tiles), and computes the row sum as a GEMM. The approximation's own 1.770% RMS error "no width removes", yet total error stays "below the error floor set by quantizing the GEMM operands"; it ships in AMD's AITER library and reached 3.0, 4.0 and 4.6 PFLOP/s in MXFP8, MXFP6 and MXFP4 on MI355X ([arXiv 2611.09225](https://arxiv.org/pdf/2611.09225)).
- **Bias, not variance, is the training risk.** The $\bar P = 1$ finding (ICLR 2026 oral) and softmax collapse (Oct 2026) both describe errors that always point the same way. Each comes with a fix that is exact in real arithmetic; neither fix is yet the default in the major attention or loss kernels, except Liger's softmax backward.

## ***Trade-offs & Open Problems***
---
*Each choice trades a few instructions or registers for accuracy, and the trade shifts as tensor cores outgrow the vector units. The open questions are about bias, approximate math, and statistics for quantized outputs.*

| Choice | Gain | Cost |
|---|---|---|
| Welford per element | One pass, $N\kappa u$ error, mergeable | A division or reciprocal per element, one more register |
| Two-pass on chip | Simple, accurate, no divisions | Needs the row in registers or SMEM; long rows spill or reread |
| One-pass $E[x^2] - E[x]^2$ | Fewest instructions, two independent sums | Error $\propto \kappa^2$; unsafe for LayerNorm, fine for RMSNorm |
| Reciprocal-multiply instead of divide | Faster | Slightly less accurate; PyTorch avoids the fast AMD reciprocal on gfx90a |
| Online softmax | One fewer pass over HBM | Extra `exp` per rescale; tiny extra error |
| Skipped rescaling ($\tau = 8$) | Fewer rescales and `exp` calls | Probabilities up to 256; needs FP32 or BF16 range headroom |
| Polynomial or Schraudolph `exp` | Frees the special function unit | Up to 1 BF16 ULP (polynomial) or 1.77% RMS (Schraudolph) |
| Shift away from $\bar P = 1$ | Removes a rounding bias | Extra compare and count per row; $\beta$ too large underflows |

Open problems:

- **No error bound for modern online softmax.** Milakov and Gimelshein give no rounding analysis; Blanchard et al. analyse the three-pass form. Nobody has published a bound covering tiled rescaling with skipped rescales and approximate `exp`.
- **Statistics for FP8 and FP4 outputs.** A norm that outputs FP8 or MX for the next GEMM needs a scale from the row's or block's absolute maximum, a second reduction alongside the variance. How to fuse it without a second pass, and how its rounding interacts with the norm's, is under-documented; see [[Fused AllReduce and Norm Kernels for TP Inference]] for the inference side.
- **Bias detection.** Both training-breaking errors here are biased, not noisy. Standard kernel tests compare against FP32 with a tolerance and would pass them ([[Correctness Checking for Generated Kernels]]). Tests that check the sign of the error over many calls are rare.
- **Reproducibility of split rows.** When long rows are split across blocks or a cluster, the Chan merge order sets the bits. Batch-invariant kernels fix the split; ordinary kernels do not ([[Deterministic and Batch-Invariant Kernels]]).
- **Stochastic rounding for $P$.** Rounding $P$ or $O$ stochastically would remove bias by construction but costs random bits in the hottest loop ([[Stochastic Rounding on GPUs]]); no production attention kernel does it.

## ***Resources***
---
*Read Chan, Golub and LeVeque for variance and Milakov and Gimelshein for online softmax, then Apex's 40-line Welford/Chan code; for the frontier, Qiu and Yao and the FlashAttention-4 softmax section.*

- Chan, Golub and LeVeque, [Algorithms for Computing the Sample Variance: Analysis and Recommendations](https://www.math.pku.edu.cn/teachers/litj/notes/numer_anal/AmerStat_37_242_Chan_Variance.pdf) (American Statistician, 1983): Table 1 bounds, the pairwise formula, the condition number $\kappa$.
- Milakov and Gimelshein (NVIDIA), [Online normalizer calculation for softmax](https://arxiv.org/pdf/1805.02867) (2018): the recurrence, the merge operator, V100 speedups.
- Blanchard, Higham and Mary, [Accurate Computation of the Log-Sum-Exp and Softmax Functions](https://arxiv.org/pdf/1909.03469) (IMA J. Numer. Anal., 2021): why the shift is safe, and divide versus division-free softmax.
- Dao, [FlashAttention-2](https://arxiv.org/abs/2307.08691) (2023): the log-sum-exp saved for the backward pass.
- Shah et al., [FlashAttention-3](https://arxiv.org/pdf/2407.08608) (NeurIPS 2024): FP32 softmax intermediates, FP8 block quantization, incoherent processing, Table 3 errors.
- Zadouri, Hoehnerbach, Shah, Thakkar, Dao et al., [FlashAttention-4](https://arxiv.org/html/2603.05451v1) (arXiv Mar 2026; [MLSys 2026](https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf)): polynomial `exp2`, skipped rescaling with $\tau = 8$.
- Qiu and Yao, [Why Low-Precision Transformer Training Fails: An Analysis on Flash Attention](https://arxiv.org/pdf/2510.04212) (ICLR 2026 [oral](https://www.iclr.cc/virtual/2026/oral/10011904)): the $\bar P = 1$ bias and the modified max.
- Barron, Gnanapragasam and Tschannen, [A Fix for Softmax and Cross-Entropy](https://arxiv.org/pdf/2610.31642) (Oct 2026): softmax collapse, precision cliffs, stable gradients.
- Wu, Korhonen and Carabano Bravo (AMD), [Fused-Softmax for efficient quantized attention](https://arxiv.org/pdf/2611.09225) (Nov 2026): Schraudolph exponential in the GEMM, frozen max with rollback.
- Hsu et al. (LinkedIn), [Liger Kernel: Efficient Triton Kernels for LLM Training](https://arxiv.org/html/2410.10989v1) (2024) and the [repository](https://github.com/linkedin/Liger-Kernel): `rms_norm.py` casting modes, `layer_norm.py`, `softmax.py`.
- NVIDIA Apex, [layer_norm_cuda_kernel.cu](https://github.com/NVIDIA/apex/blob/master/csrc/layer_norm_cuda_kernel.cu): `cuWelfordOnlineSum`, `cuChanOnlineSum`, warp and block merges.
- PyTorch, [layer_norm_kernel.cu](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/layer_norm_kernel.cu): `cuWelfordCombine` and its comments on rounding.
- Triton, [Layer Normalization tutorial](https://github.com/triton-lang/triton/blob/main/python/tutorials/05-layer-norm.py): readable two-pass forward and lock-based backward.
- Zhang, Zhang, Ellison et al., [SOTA Normalization Performance with torch.compile](https://pytorch.org/blog/sota-normalization-performance-with-torch-compile/) (PyTorch blog, Apr 2026): persistent and split reductions, comparisons with Quack and Liger.
- NVIDIA, [Transformer Engine normalization API](https://docs.nvidia.com/deeplearning/transformer-engine/api/c/normalization.html) (2.21): zero-centered gamma and its dtype switch.
- vLLM, [layernorm module docs](https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/layernorm/): `GemmaRMSNorm` versus `RMSNorm` casting.

## ***Related Notes***
---
*Normalization and softmax numerics connect reductions, error analysis, attention, low-precision formats and determinism.*

- [[Rounding-Error Analysis for GPU Kernels]] — The general method; its worked LayerNorm cancellation example.
- [[Tensor Core Accumulation Numerics]] — The other biased error source in attention and GEMMs.
- [[Parallel Reduction and Scan]] — The tree shape that Chan merges and online softmax use.
- [[Warp Divergence and Warp-Level Primitives]] — `__shfl` merges inside a warp.
- [[Kernel Fusion]] — Why norms and softmax are fused, and how.
- [[FlashAttention]] — Online softmax across tiles, from the model side.
- [[Low-Precision Attention]] — FP8 and FP4 attention recipes.
- [[Residual Stream and Normalization]] — Where LayerNorm and RMSNorm sit in a transformer.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Output formats that need scales from the norm.
- [[Low-Precision Training]] — Training recipes these errors can break.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed reduction trees for norms and softmax.
- [[Reproducible Floating-Point Summation]] — Order-independent sums.
- [[Stochastic Rounding on GPUs]] — An unbiased alternative rounding mode.
- [[Correctness Checking for Generated Kernels]] — Tolerances, and why biased errors slip through.
- [[Top-k and Sampling Kernels]] — Softmax over the vocabulary at decode time.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — RMSNorm fused with the TP all-reduce, residual add and quantization.
- [[Triton]] — The language of Liger and the tutorial kernels.
- [[Thread Block Clusters and Distributed Shared Memory]] — Splitting long rows across blocks.
- [[Roofline Model and Arithmetic Intensity]] — Why these kernels are memory-bound.
- [[Floating-Point Semantics]] — IEEE rounding, overflow and the FP16 range.
- [[Attention State Merging and Cascade Attention]] — Merging softmax states across kernels, and what BF16 intermediates cost.
- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — Norm kernels that emit MXFP8 or NVFP4 outputs with swizzled scales.
