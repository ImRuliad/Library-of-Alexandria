---
tags:
  - gpu-programming
  - kernels
  - optimization
  - low-precision
  - quantization
  - nvfp4
  - ue5m3
  - amax
  - blackwell
aliases:
  - NVFP4 Tensor Scale
  - NVFP4 Amax Pass
  - Per-Token NVFP4
  - Row-Scaled NVFP4
status: complete
sources:
  - https://arxiv.org/html/2509.25149v2
  - https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt
  - https://nvidia.github.io/TransformerEngine/features/low_precision_training/nvfp4/nvfp4.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html
  - https://github.com/NVIDIA/TransformerEngine/pull/2931
  - https://github.com/NVIDIA/TransformerEngine/pull/3454
  - https://github.com/NVIDIA/TransformerEngine/pull/3467
  - https://github.com/NVIDIA/TransformerEngine/pull/3649
  - https://github.com/NVIDIA/TransformerEngine/pull/3750
  - https://docs.nvidia.com/nemo/rl/latest/design-docs/te-nvfp4-per-token-rollout.html
  - https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl
  - https://docs.flashinfer.ai/generated/flashinfer.quantization.kernels.nvfp4_quantize.nvfp4_quantize_per_token_cute_dsl.html
  - https://docs.pytorch.org/ao/main/api_reference/generated/torchao.prototype.mx_formats.NVFP4DynamicActivationNVFP4WeightConfig.html
  - https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion.md
  - https://docs.nvidia.com/cudnn/operations/Matmul/gemm_fusions/gemm_amax.md
  - https://arxiv.org/html/2512.02010v3
  - https://arxiv.org/html/2603.28765
  - https://arxiv.org/html/2509.17791v1
  - https://arxiv.org/html/2601.19026v1
  - https://arxiv.org/pdf/2609.02846
  - https://github.com/vllm-project/vllm/pull/64509
  - https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Levels of Scale|Two Levels of Scale]]
    - [[#Why the Tensor Scale Exists|Why the Tensor Scale Exists]]
    - [[#Which Scales a GEMM Can Absorb|Which Scales a GEMM Can Absorb]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Route 1 - Two Passes|Route 1 - Two Passes]]
    - [[#Route 2 - Static Calibrated Scales|Route 2 - Static Calibrated Scales]]
    - [[#Route 3 - Delayed or Periodic Scales|Route 3 - Delayed or Periodic Scales]]
    - [[#Route 4 - Amax From the Producer|Route 4 - Amax From the Producer]]
    - [[#Route 5 - Per-Row Global Scales|Route 5 - Per-Row Global Scales]]
    - [[#A Per-Token Quantizer, Line by Line|A Per-Token Quantizer, Line by Line]]
    - [[#Route 6 - Wider Block Scales (UE5M3)|Route 6 - Wider Block Scales (UE5M3)]]
    - [[#Choosing a Route|Choosing a Route]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*NVFP4 multiplies every 16-element block by an E4M3 scale and the whole tensor by an FP32 scale. That FP32 scale depends on the largest value in the whole tensor, so a dynamic quantizer has to read the tensor once to find it and again to encode, and the first read can be almost half the quantizer's time.*

- **The pass.** NVIDIA's NVFP4 training paper says the dynamic tensor scale "induces an extra pass through device memory": "once to compute the global amax, and once to scale prior to conversion to FP4" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)). For a 16384×8192 BF16 activation on a B200, that first read is about 0.045 ms of a 0.102 ms quantize.
- **Six ways around it.** Take the pass (Transformer Engine's default); use a **static** scale from calibration (inference); reuse a **delayed** or periodically refreshed scale (FP8's old recipe, Graphcore's UE5M3 recipe); let the **producer** emit the amax; shrink the scope to a **per-row** (per-token) scale that one thread block can find on its own; or widen the block scale to **UE5M3** so the tensor scale is needed less often or not at all.
- **The GEMM constraint.** A per-row scale on $A$ or a per-column scale on $B$ is constant along the reduction axis, so it factors out of the dot product and the epilogue can apply it. Any scale that varies along $K$ has to be a block scale the tensor core reads.
- **Where it stands (December 2026).** Inference uses static scales or per-token scales (vLLM, FlashInfer). Transformer Engine v2.21 ships row-scaled NVFP4 for forward activations, computes row and column amaxes in one read, and has a prototype UE5M3 block-scale path. Per-token training still applies its row scales in a separate PyTorch op, not in the GEMM epilogue. IBM's PTQ study finds UE5M3 without any tensor scale matches or beats E4M3 with one; Graphcore's UE5M3 training recipe still keeps a tensor scale but refreshes it only every 50 steps.

## ***The Problem***
---
*A quantizer is a bandwidth kernel, so every extra read of the input shows up directly in its runtime. NVFP4's tensor scale forces such a read whenever the scale must reflect the current tensor.*

The [[Low-Precision Quantization Kernels - NVFP4 and MXFP8|quantization kernels note]] lays out the job: read BF16, compute block maxima, write FP4 codes and E4M3 block scales in the layout the [[Tensor Cores|tensor cores]] read. MXFP8 needs nothing beyond each 32-element block. NVFP4 needs one more number before any block can be encoded: the tensor amax $\max_i |x_i|$, which sets the FP32 scale that every block scale is divided by.

The tensor amax is a global reduction ([[Parallel Reduction and Scan]]). In a kernel that streams the tensor once, block 0 is encoded long before the last block has been read, so the kernel cannot know the max in time. For tensors gathered across ranks the reduction also crosses the network: Transformer Engine (TE) runs "amax reduction ... before quantization" for gathered tensors such as sequence-parallel inputs and gradients, so that all ranks share one scale and can all-gather in NVFP4 ([TE NVFP4 docs](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt)).

**Worked example: what the pass costs.** Take $X$ of shape $16384 \times 8192$ (134M elements, 268 MB in BF16) on a B200, with a quantizer running at 6 TB/s, the best reported rate ([fal](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)).

| Step | Bytes moved | Time at 6 TB/s |
|---|---|---|
| Amax pass: read $X$ | 268 MB | 0.045 ms |
| Quantize pass: read $X$, write FP4 codes (67 MB) and E4M3 scales (8.4 MB) | 343 MB | 0.057 ms |
| Total | 611 MB | 0.102 ms |

The amax pass is 44% of the quantizer's time. The [[Low-Precision Quantization Kernels - NVFP4 and MXFP8#What It Costs Per GEMM|cost model in the kernels note]] puts the two-pass quantizer at about 42% of the time of the NVFP4 GEMM it feeds at $N = 8192$, against 23% with the amax already known. At MoE expert widths the gap grows (see [[MXFP8 and NVFP4 in MoE Grouped GEMMs]]).

## ***Foundations***
---
*Three facts decide every design: what each scale level does, why E4M3 block scales need help, and which scales a GEMM can apply after the fact.*

### Two Levels of Scale

TE documents NVFP4 as $x = x_{\text{e2m1}} \cdot s_{\text{block}} \cdot s_{\text{global}}$ with

$$s_{\text{global}} = \frac{\text{amax}_{\text{tensor}}}{448 \cdot 6}, \qquad s_{\text{block}} = \text{round}_{\text{E4M3}}\!\left(\frac{\text{amax}_{\text{block}}/6}{s_{\text{global}}}\right)$$

where 448 and 6 are the largest E4M3 and E2M1 magnitudes ([TE NVFP4 docs](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt), [NVFP4 paper](https://arxiv.org/html/2509.25149v2) Appendix B). In plain words: the tensor scale maps the tensor's largest value onto $448 \times 6 = 2688$, the largest number an E4M3 block scale times an FP4 code can make; then each block scale, relative to that, maps its block's max onto 6. The block that holds the tensor max gets block scale exactly 448.

Block scales are local: "Block scaling factors ($s_{\text{block}}$) do not require synchronization between nodes, as each scaling factor is local to its block of 16 elements" ([TE NVFP4 docs](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt)). Only $s_{\text{global}}$ needs the whole tensor. The formats themselves are in [[Low-Precision Formats - FP8, FP4 and MX]].

### Why the Tensor Scale Exists

NVIDIA's inference post puts it plainly: the "more precise scaling factor with E4M3 results in a reduced range of scale values," and "this is counteracted by utilizing a second-level scaling factor" ([NVIDIA, Jun 2025](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference)). An E8M0 MX scale covers about 254 binades with no mantissa; E4M3 trades most of that range for three mantissa bits.

| Block-scale type | Smallest nonzero | Largest | Range (binades) | Block amax it can encode (×6) |
|---|---|---|---|---|
| E4M3 (NVFP4 today) | $2^{-9} \approx 0.00195$ | 448 | about 17.8 | about 0.0117 to 2,688 |
| UE5M3 (Rubin, prototype in TE) | $2^{-17} \approx 7.6 \times 10^{-6}$ | 61,440 | about 32.9 | about $4.6 \times 10^{-5}$ to 368,640 |

UE5M3 figures are from Graphcore's report, which notes "the maximum is about 137× larger, and the smallest nonzero value is 256× smaller" ([Hu, Luschi, Balanca, Sep 2026](https://arxiv.org/pdf/2609.02846)).

**Worked example: why E4M3 alone fails.** Without a tensor scale, $s_{\text{block}} = \text{amax}_{\text{block}}/6$ directly. A gradient block whose max is $0.004$ wants a scale of $0.00067$, which is below E4M3's smallest subnormal $2^{-9} = 0.00195$. It rounds to zero or to $2^{-9}$; IBM's study notes that if a block's maximum falls into that lowest bin, "all values in the block are rounded to zero" ([Fasoli et al., Jan 2026](https://arxiv.org/html/2601.19026v1)). With a tensor amax of, say, 0.5, $s_{\text{global}} = 0.5/2688 = 1.86 \times 10^{-4}$ and the same block gets $s_{\text{block}} = (0.004/6)/(1.86 \times 10^{-4}) = 3.58$, a normal E4M3 value with full mantissa. The tensor scale slides the whole tensor into E4M3's useful window.

IBM's numbers show how much this matters for E4M3 and how little for UE5M3 (granite-3.3-8b, block size 8, PTQ; WikiText perplexity, lower is better; GSM8K accuracy, higher is better) ([Fasoli et al.](https://arxiv.org/html/2601.19026v1) Table 1):

| Block scales | Tensor scale | WikiText ppl | GSM8K |
|---|---|---|---|
| BF16 baseline | n/a | 4.72 | 62.47 |
| UE4M3 | none | 7.43 | 32.37 |
| UE4M3 | dynamic per-tensor | 5.39 | 44.88 |
| UE5M3 | none | 5.04 | 56.17 |

### Which Scales a GEMM Can Absorb

For $Y = A W^\top$ with $Y_{mn} = \sum_k A_{mk} W_{nk}$, suppose $A_{mk} = r_m \hat{A}_{mk}$ and $W_{nk} = c_n \hat{W}_{nk}$. Then

$$Y_{mn} = r_m \, c_n \sum_k \hat{A}_{mk} \hat{W}_{nk}$$

In plain words: any scale that is constant along $K$, the axis being summed, can be pulled outside the sum and applied once per output element in the epilogue. A per-tensor scale is the special case $r_m = r$. A per-row scale on $A$ (per token) and a per-row scale on $W$ (per output channel) both qualify. A scale that changes along $K$ does not: it has to be applied inside the sum, which is exactly what hardware block scales do every 16 elements.

**Worked example.** Token 5's activations have row amax 40 and the weight's tensor amax is 2. Then $r_5 = 40/2688 = 0.01488$ and $c = 2/2688 = 7.44 \times 10^{-4}$. Whatever the tensor core accumulates for $\hat{Y}_{5,n}$ (with block scales already applied), the epilogue multiplies by $r_5 c = 1.107 \times 10^{-5}$.

The same algebra explains the transposed copies. For the weight gradient $dW = dY^\top X$, the sum runs over tokens $m$, so the columnwise copy of $X$ can take one scale per column $k$ (a channel), because $k$ is constant along $m$. That per-column amax needs every row of the tensor, which is why columnwise scales stay a whole-tensor reduction even in a "row-scaled" recipe (see [[#Route 5 - Per-Row Global Scales|Route 5]]).

## ***How We Got Here***
---
*The tensor scale is FP8's per-tensor scale carried into a two-level format. Each step since has tried to shrink the reduction behind it: to the past, to calibration, to one row, or away entirely.*

| When | What | Why it matters here |
|---|---|---|
| 2022 | Hopper FP8 in TE with **delayed scaling**: an amax history per tensor, rotated each step, reduced by "max" or "most_recent" ([TE recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html)) | Scale from past steps, so quantization takes one pass |
| Later FP8 recipes | **Current scaling**: `nvte_compute_amax` then `nvte_compute_scale_from_amax` ([TE recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html)) | Exact scale, extra pass: the model NVFP4 inherited |
| Jun 2025 | NVIDIA introduces NVFP4 for inference with a second-level FP32 scale ([NVIDIA](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference)) | Weights and calibrated activations: static scales |
| Sep 2025 | NVFP4 pretraining paper names the extra pass and suggests a global scale over "a row or block of elements," untested ([paper](https://arxiv.org/html/2509.25149v2)) | The problem statement for training |
| Sep 2025 | Graphcore's FP4 design-space study: UE5M3 "requires tensor scaling and SR in the backwards pass" in its setting ([Hu, Luschi, Balanca](https://arxiv.org/html/2509.17791v1)) | First case for wider scales |
| Dec 2025 | Four Over Six lowers the E4M3 ceiling in the tensor scale from 448 to 256 so top blocks can pick a 4-instead-of-6 target ([Cook et al.](https://arxiv.org/html/2512.02010v3)) | The tensor scale's definition is itself a tuning knob |
| Jan 2026 | IBM: UE5M3 "obviat[es] the need of global scaling operations on weights and activations" in PTQ ([Fasoli et al.](https://arxiv.org/html/2601.19026v1)) | Evidence the tensor scale can go |
| Jul 2026 | Miles (LMSYS) per-token NVFP4 RL: "one FP32 activation scale per token online" ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)) | Per-row scope in production RL |
| 2026 | TE row-scaled NVFP4 forward ([PR 2931](https://github.com/NVIDIA/TransformerEngine/pull/2931)), fused row and column amax ([PR 3454](https://github.com/NVIDIA/TransformerEngine/pull/3454)), grouped version ([PR 3467](https://github.com/NVIDIA/TransformerEngine/pull/3467)) | Per-token scales in training kernels |
| Sep 2026 | Graphcore UE5M3 recipe keeps a tensor reference but "refreshes it once every 50 optimizer steps" ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)) | Periodic scale plus wide block scale |
| Nov 13, 2026 | TE PR 3750 merged: the amax reduction writes both NVFP4 amax buffers, removing a device copy ([PR 3750](https://github.com/NVIDIA/TransformerEngine/pull/3750)) | Small cleanups on the two-pass path |
| v2.21 | TE: "single-pass row and column amax for single and grouped row-scaled NVFP4" and "prototype NVFP4 quantization with UE5M3 block scales" ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)) | Both escape routes in a shipping library |

## ***How It Works***
---
*Each route trades exactness, timing or scope of the tensor scale against one read of the input. The flowchart shows where each one gets its scale.*

```mermaid
flowchart TD
    X["BF16 tensor X"] --> Q{"Where does the scale come from?"}
    Q -->|"this tensor, all of it"| R1["Route 1: amax pass, then quantize<br/>(2 reads)"]
    Q -->|"offline calibration"| R2["Route 2: static scale<br/>(1 read)"]
    Q -->|"earlier steps"| R3["Route 3: delayed or periodic scale<br/>(1 read, may clip)"]
    Q -->|"the kernel that wrote X"| R4["Route 4: producer emits amax<br/>(1 read of X, amax for free)"]
    Q -->|"one row of X"| R5["Route 5: per-row scale<br/>(1 read rowwise; columns still need all rows)"]
    Q -->|"nowhere"| R6["Route 6: UE5M3 block scales, no or rare tensor scale<br/>(1 read)"]
    R1 --> G["Block-scaled GEMM, tensor or row scales in the epilogue"]
    R2 --> G
    R3 --> G
    R4 --> G
    R5 --> G
    R6 --> G
```

### Route 1 - Two Passes

TE's NVFP4 quantizer is the reference. A zeroing kernel clears the amax buffers, an amax kernel streams the tensor with each thread block applying an atomic max to the buffer, and the quantize kernel reads the tensor again with the scale in hand. Since PR 3750 the amax kernel writes both the rowwise and columnwise amax buffers directly, so "the device-to-device copy disappears," cutting the 1D and 2D paths from four GPU operations to three; it saved 8.6% at 1024×1024 on an RTX 5050 and about 1 µs (0.1-0.3%) at 4096×4096 and up ([PR 3750](https://github.com/NVIDIA/TransformerEngine/pull/3750)). At large shapes the cost is the read itself, not the launches.

The atomic max is safe because max is exact and order-free: any interleaving of atomics gives the same answer (see [[CUDA Memory Model and Atomics]] and [[Deterministic and Batch-Invariant Kernels]]). For gathered tensors the per-rank amaxes then go through an all-reduce with max before quantization ([TE NVFP4 docs](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt)).

### Route 2 - Static Calibrated Scales

Inference avoids the pass by fixing the activation tensor scale ahead of time. Weights are easy: their amax is known once the checkpoint is quantized. For activations, torchao's NVFP4 config shows the standard flow: a "prepare" step inserts observers, calibration data runs, and "convert" bakes the observed activation scale into the weight tensor; at inference "activation per-block scales are still computed dynamically" while the per-tensor scale is static ([torchao](https://docs.pytorch.org/ao/main/api_reference/generated/torchao.prototype.mx_formats.NVFP4DynamicActivationNVFP4WeightConfig.html)). cuDNN's standalone NVFP4 quantize op simply takes the FP32 encode scale as an input and does not compute it ([cuDNN](https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion.md)).

A static scale is what makes one-pass fusion possible: vLLM's fused norm + quantize kernels use "static FP8 or NVFP4 quantization" and measured 1.36-1.39× for post-norm + NVFP4 on GB300 ([vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509)). The cost is that the scale describes the calibration set, not the current batch. IBM's study names the risk: activation scaling needs "on-the-fly absmax computation or pre-calibrated estimates" that may not match the actual tensor ([Fasoli et al.](https://arxiv.org/html/2601.19026v1)).

### Route 3 - Delayed or Periodic Scales

Training cannot calibrate once, but it can reuse a recent scale. FP8 delayed scaling keeps an amax history and sets the scale so the tensor's max maps to $2^{-\text{margin}}$ times the format max ([TE recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html)). Graphcore's UE5M3 recipe does the same at a coarser rhythm: it "retains a tensor reference and refreshes it once every 50 optimizer steps," which limits the tensor-wide reduction to refresh steps ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)).

The danger with E4M3 block scales is growth between refreshes.

**Worked example: a stale scale clips.** The previous amax was 20, so $s_{\text{global}} = 20/2688 = 0.00744$. This step a block has max 30. It wants $s_{\text{block}} = (30/6)/0.00744 = 672$, but E4M3 saturates at 448. The effective scale is $448 \times 0.00744 = 3.33$, so the block's largest code covers $6 \times 3.33 = 20$: the value 30 is clipped to 20, a 33% error on the largest element. A margin of one bit (scale from $2 \times 20$) would have absorbed it, at the cost of one binade of E4M3 range at the bottom. UE5M3's top of 61,440 leaves about 137 times more headroom, which is why periodic refresh is far safer with it.

### Route 4 - Amax From the Producer

The kernel that writes $X$ sees every value as it writes it, so it can reduce the amax for free and hand it to the quantizer, which then reads $X$ once. cuDNN documents exactly this fusion for low-precision GEMMs on SM100+: a persistent GEMM "producing the full GEMM output `C` and global amax reduction" over M, N and L ([cuDNN GEMM + amax](https://docs.nvidia.com/cudnn/operations/Matmul/gemm_fusions/gemm_amax.md)). In MoE, cuDNN's grouped kernel emits a per-group amax for the same purpose (see [[MXFP8 and NVFP4 in MoE Grouped GEMMs#One Global Scale or One per Expert|one global scale or one per expert]]).

This removes the extra read but not the dependency: the producer must finish before the consumer can encode, so it does not let the producer itself write NVFP4 in its epilogue with a dynamic scale. That still needs Route 2, 3, 5 or 6. Inside [[Kernel Fusion|fused]] graphs the amax and the encode end up in two different kernels.

### Route 5 - Per-Row Global Scales

Shrink the scope of the "global" scale from the tensor to one row. A row of $K = 8192$ BF16 values is 16 KB, small enough for one thread block to hold in registers, so the block can find the row amax and encode the row from a single read. By the algebra in [[#Which Scales a GEMM Can Absorb|Foundations]], the per-row scale factors out of the GEMM.

- **Inference.** FlashInfer's `nvfp4_quantize_per_token_cute_dsl` scales "each row ... independently so that its largest magnitude maps to the NVFP4 dynamic range" and returns codes, E4M3 block scales and a `per_token_scale` of shape $[M]$; an optional scalar `global_scale_inv` is applied on top ([FlashInfer](https://docs.flashinfer.ai/generated/flashinfer.quantization.kernels.nvfp4_quantize.nvfp4_quantize_per_token_cute_dsl.html)). The Miles RL write-up says the scale is "produced in the same kernel call as the quantized activations," so it "does not require a separate calibration-scale pass" ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)).
- **Training.** TE's row-scaled NVFP4 recipe (`NVTE_NVFP4_ROW_SCALED_ACTIVATION=1`) is forward-only; it began as "per-token" and was renamed ([PR 2931](https://github.com/NVIDIA/TransformerEngine/pull/2931)). The row scale is applied "using pytorch code, after cublas gemm," not in the epilogue ([PR 2931](https://github.com/NVIDIA/TransformerEngine/pull/2931)); the Miles post confirms TE "applies per-token FP32 scaling as a separate PyTorch operation" and calls an epilogue-fused per-token NVFP4 GEMM not yet integrated ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)). NeMo RL's design doc runs it with backward in dequantized mode ([NeMo RL](https://docs.nvidia.com/nemo/rl/latest/design-docs/te-nvfp4-per-token-rollout.html)).
- **The columnwise catch.** Row-scaled quantization still produces a columnwise copy for the backward GEMMs, and its scales are per column, which needs every row. TE computes rowwise $[M]$ and columnwise $[K]$ amax vectors; PR 3454 fuses the two directions "into a single kernel that streams 128x128 chunks through shared memory," byte-identical to the two-kernel path, and 1.41× (4096²) to 3.63× (16384²) faster for the full quantize ([PR 3454](https://github.com/NVIDIA/TransformerEngine/pull/3454)). The grouped MoE version runs one launch for all experts, 1.5× to 15.7× faster than a per-expert loop on GB200 ([PR 3467](https://github.com/NVIDIA/TransformerEngine/pull/3467)). This is what v2.21's "single-pass row and column amax" means: one read for both amax directions, still ahead of the encode.
- **Side effects.** Per-row scales "localize activation outliers to one token," and per-tensor activation scales "can make training batch-variant," since one token's scale then depends on its batchmates ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)); see [[Deterministic and Batch-Invariant Kernels]]. Fused SwiGLU gate and up projections must "share the same FP32 scale" to stay one GEMM ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)). Row-scaled NVFP4 also falls back to the high-precision all-gather path ([TE docs, 3.1.0-dev](https://nvidia.github.io/TransformerEngine/features/low_precision_training/nvfp4/nvfp4.html)), since ranks no longer share one scale.

### A Per-Token Quantizer, Line by Line

A minimal single-read kernel: one thread block per row, one thread per 16-element block, so it handles $K = 16 \times \text{blockDim.x}$ (up to 16,384 with 1,024 threads). It extends the rowwise kernel in the [[Low-Precision Quantization Kernels - NVFP4 and MXFP8#A Rowwise NVFP4 Quantizer, Line by Line|kernels note]]. It is a sketch for reading, not a tuned or tested kernel, and writes scales row-major rather than in the swizzled GEMM layout.

```cuda
__global__ void nvfp4_quant_per_token(const __nv_bfloat16* x, uint2* q,
                                      __nv_fp8_storage_t* sf, float* row_scale, int K) {
  int row = blockIdx.x, t = threadIdx.x, nb = K / 16;
  const uint4* src = reinterpret_cast<const uint4*>(x + (size_t)row * K) + 2 * t;
  uint4 raw[2] = {src[0], src[1]};
  const __nv_bfloat162* v = reinterpret_cast<const __nv_bfloat162*>(raw);
  float bmax = 0.f;
  for (int i = 0; i < 8; ++i) {
    float2 f = __bfloat1622float2(v[i]);
    bmax = fmaxf(bmax, fmaxf(fabsf(f.x), fabsf(f.y)));
  }
  float m = bmax;
  for (int o = 16; o > 0; o >>= 1) m = fmaxf(m, __shfl_xor_sync(0xffffffffu, m, o));
  __shared__ float wmax[32];
  if ((t & 31) == 0) wmax[t >> 5] = m;
  __syncthreads();
  float rmax = 0.f;
  for (int w = 0; w < blockDim.x / 32; ++w) rmax = fmaxf(rmax, wmax[w]);
  float s_row = rmax > 0.f ? rmax / 2688.f : 1.f;
  if (t == 0) row_scale[row] = s_row;
  float s_enc = 1.f / s_row;
  __nv_fp8_e4m3 s8;
  s8.__x = __nv_cvt_float_to_fp8(bmax / 6.f * s_enc, __NV_SATFINITE, __NV_E4M3);
  sf[(size_t)row * nb + t] = s8.__x;
  float s_eff = float(s8) / s_enc;
  float inv = s_eff > 0.f ? 1.f / s_eff : 0.f;
  uint8_t out[8];
  for (int i = 0; i < 8; ++i) {
    float2 f = __bfloat1622float2(v[i]);
    out[i] = __nv_cvt_float2_to_fp4x2(make_float2(f.x * inv, f.y * inv), __NV_E2M1, cudaRoundNearest);
  }
  q[(size_t)row * nb + t] = *reinterpret_cast<uint2*>(out);
}
```

- **Lines 1-2:** inputs are the BF16 activations, the packed FP4 output (8 bytes per block), the E4M3 block scales, one FP32 scale per row, and the row length.
- **Line 3:** each thread block is one row (one token), each thread one 16-value block; `nb` is the number of blocks per row.
- **Lines 4-6:** each thread loads its 32 bytes with two 16-byte loads and keeps them in registers. This is the only read of $x$ in the kernel ([[Memory Coalescing]]).
- **Lines 7-11:** the block amax, as in the two-pass kernel.
- **Lines 12-13:** a warp-wide max with shuffles: after five steps every lane holds its warp's max ([[Warp Divergence and Warp-Level Primitives]]).
- **Lines 14-18:** one lane per warp writes its max to shared memory, the block waits, and every thread reduces the warp maxima to the row amax ([[Shared Memory and Bank Conflicts]]). This is the step a per-tensor scale cannot do inside one block.
- **Lines 19-21:** the per-row decode scale maps the row max onto $448 \times 6 = 2688$; an all-zero row gets 1 to avoid dividing by zero. Thread 0 stores it for the GEMM epilogue.
- **Lines 22-24:** the E4M3 block scale relative to the row scale, saturated and stored, exactly as before.
- **Lines 25-26:** the effective scale from the rounded E4M3 value, so encode matches decode.
- **Lines 27-32:** scale, convert pairs to packed E2M1 with round-to-nearest, and store 16 codes in one 8-byte write.

The data are still in registers when the scale is known, so the kernel moves $2 + 0.5625$ bytes per element plus 4 bytes per row: for the 16384×8192 example, 343 MB instead of 611 MB, about 0.057 ms instead of 0.102 ms at 6 TB/s. The price is one `__syncthreads` per row and a row length capped by registers; production kernels use [[TMA and Asynchronous Copies|TMA]] tiles and the swizzled scale layout. The GEMM then needs a per-row multiply in its epilogue, which CUTLASS's Epilogue Visitor Tree expresses with broadcast nodes ([[Kernel Fusion]], [[CUTLASS and CuTe]]).

### Route 6 - Wider Block Scales (UE5M3)

The tensor scale exists because E4M3 block scales cover only about 18 binades. UE5M3 reuses the sign bit as a fifth exponent bit and covers about 33 ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)); Rubin's `tcgen05.mma` takes it as a scale type (see [[Vera Rubin Architecture]]).

- **No tensor scale.** In IBM's PTQ study, UE5M3 "without per-tensor scaling achieves better or comparable performance" than E4M3 with a dynamic per-tensor scale, across block sizes and models ([Fasoli et al.](https://arxiv.org/html/2601.19026v1), Sec. 5.2 and Appendix I). The quantizer then needs nothing but block maxima: one read, fusable anywhere, like MXFP8.
- **Rare tensor scale.** Graphcore's training recipe keeps a tensor reference refreshed every 50 optimizer steps. Its final-window training loss (one seed) was 2.3090 against 2.3474 for TE's NVFP4 recipe and 2.2651 for BF16, though it also changes RHT and SR, and runs in software emulation, not native UE5M3 hardware ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)).
- **The older caution.** Graphcore's 2025 study found UE5M3 "requires tensor scaling and SR in the backwards pass" in its own setting ([Hu, Luschi, Balanca, 2025](https://arxiv.org/html/2509.17791v1)). Gradients, with the widest spread of magnitudes, are where a tensor scale is most likely to stay.

**Worked example: the gradient block again.** The block with max 0.004 wants a scale of $0.004/6 = 6.7 \times 10^{-4}$. In E4M3 with no tensor scale that is below the smallest value. In UE5M3 it is about $2^{-10.5}$, well inside the range that reaches $2^{-17}$, so it is a normal value with three mantissa bits. The tensor scale's job is done by the fifth exponent bit.

### Choosing a Route

| Route | Reads of $X$ | Scale matches current tensor? | Risk | Who uses it (Dec 2026) |
|---|---|---|---|---|
| 1. Two passes | 2 | Yes | Extra read, cross-rank reduction | TE default NVFP4 recipe |
| 2. Static calibrated | 1 | No | Out-of-distribution inputs saturate or underflow | vLLM fused norm + quant, torchao static flow |
| 3. Delayed or periodic | 1 | Approximately | Clipping when amax grows (E4M3) | FP8 delayed scaling; Graphcore UE5M3 every 50 steps |
| 4. Producer amax | 1 (plus producer's free reduction) | Yes | Producer cannot itself emit NVFP4 | cuDNN GEMM + amax, grouped per-expert amax |
| 5. Per-row | 1 rowwise; columnwise still needs all rows | Yes, per row | Row scales in epilogue; no NVFP4 all-gather | FlashInfer and vLLM per-token, TE row-scaled forward, Miles RL |
| 6. UE5M3, no tensor scale | 1 | n/a | Needs Rubin hardware or emulation; gradient range | TE prototype, research |

```mermaid
xychart-beta
    title "Bytes moved per element to quantize X to NVFP4 (rowwise)"
    x-axis ["Two passes", "Static", "Delayed", "Per-row", "UE5M3 no scale"]
    y-axis "Bytes per element" 0 --> 5
    bar [4.56, 2.56, 2.56, 2.56, 2.56]
```

## ***Where It Is Now***
---
*As of December 12, 2026, the two-pass quantizer is still the training default, inference has moved to static or per-token scales, and wider block scales have shipped in a prototype.*

- **Transformer Engine.** The NVFP4 docs still define one tensor scale from a synchronized global amax ([TE docs](https://nvidia.github.io/TransformerEngine/features/low_precision_training/nvfp4/nvfp4.html)). v2.21 adds single-pass row and column amax for single and grouped row-scaled NVFP4 and a prototype with UE5M3 block scales ([release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html), read Dec 12, 2026). A grouped row-scaled cast with a CUDA-graph-safe path, so "an MoE cast can be captured once and replayed with changed routing," was open as of October 8, 2026 ([PR 3649](https://github.com/NVIDIA/TransformerEngine/pull/3649)).
- **RL training and rollout.** NeMo RL runs Qwen3-30B-A3B with TE row-scaled forward and vLLM's `nvfp4_pertoken` rollout on GB200, measuring 1.40× rollout throughput and 1.15× end-to-end throughput over BF16, with "no static activation calibration ... required" ([NeMo RL](https://docs.nvidia.com/nemo/rl/latest/design-docs/te-nvfp4-per-token-rollout.html)). Matching scale granularity between trainer and server is part of the point.
- **Inference engines.** Fused norm + NVFP4 paths use static calibrated scales ([vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509)); per-token quantizers exist in FlashInfer ([FlashInfer](https://docs.flashinfer.ai/generated/flashinfer.quantization.kernels.nvfp4_quantize.nvfp4_quantize_per_token_cute_dsl.html)).
- **Research.** Four Over Six changes the tensor-scale constant to 256 so that "256 is the largest E4M3 that can be multiplied by 6/4 and represented without error" ([Cook et al.](https://arxiv.org/html/2512.02010v3)); MIT's later IF4 format keeps the standard $448 \times 6$ tensor scale ([Cook et al., 2026](https://arxiv.org/html/2603.28765)). UE5M3 papers from IBM and Graphcore argue the tensor scale can go or become rare.

## ***Trade-offs & Open Problems***
---
*Every route that drops the read gives something up: freshness, scope, the ability to all-gather in FP4, or hardware support. Which loss is cheapest depends on whether the tensor is a weight, an activation or a gradient.*

| Choice | Gain | Cost |
|---|---|---|
| Per-tensor dynamic | Exact, simple GEMM scalar, NVFP4 all-gather | Extra read and an amax all-reduce |
| Static | One pass, fuses into norms | Calibration drift |
| Per-row | One pass rowwise, outlier isolation, batch invariance | Epilogue vector, columnwise pass remains, high-precision all-gather |
| UE5M3 | One pass anywhere, no reduction | Rubin-only in hardware; scale encode differs from E4M3 |

- **Per-token scales in the epilogue.** TE still applies row scales after cuBLAS in a separate op; a fused per-token NVFP4 GEMM is "not yet integrated" ([LMSYS](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl)). Until it is, Route 5 trades the amax read for an extra elementwise pass over the GEMM output.
- **Backward.** Row-scaled training is forward-only in TE, and the NeMo RL setup runs backward dequantized ([NeMo RL](https://docs.nvidia.com/nemo/rl/latest/design-docs/te-nvfp4-per-token-rollout.html)). Gradients have the widest range and the most to lose from a stale or narrow scale.
- **What is single-pass.** "Single-pass amax" in TE means one read for both amax directions, not quantization without an amax read. A truly one-read dynamic NVFP4 quantizer for both orientations needs either per-row scope (columnwise still needs all rows) or UE5M3.
- **Accuracy of static versus dynamic NVFP4 scales** is rarely measured directly; the clearest published comparison is IBM's, on E4M3 with and without a dynamic tensor scale. How much a delayed scale with margin costs NVFP4 training is not reported in the sources read here.
- **Cross-rank sharing.** A shared tensor scale is what allows all-gathering in NVFP4; per-row and per-expert scales give that up or need per-row scale vectors to travel with the data.

## ***Resources***
---
*Primary sources first: the format paper, TE's docs and pull requests, and the papers that test wider scales.*

- [Pretraining LLMs with NVFP4](https://arxiv.org/html/2509.25149v2), NVIDIA, 2025: the two-level scale and the extra pass, Appendix B.
- [Introducing NVFP4 for Efficient and Accurate Low-Precision Inference](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference), NVIDIA, Jun 2025: why the second-level scale exists.
- [Transformer Engine NVFP4 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/_sources/features/low_precision_training/nvfp4/nvfp4.rst.txt) and [3.1.0-dev](https://nvidia.github.io/TransformerEngine/features/low_precision_training/nvfp4/nvfp4.html): scale formulas, amax sync, quantized all-gather.
- [Transformer Engine release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html) (v2.21) and [C recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html).
- TE pull requests: [2931 row-scaled NVFP4](https://github.com/NVIDIA/TransformerEngine/pull/2931), [3454 fused row/col amax](https://github.com/NVIDIA/TransformerEngine/pull/3454), [3467 grouped amax](https://github.com/NVIDIA/TransformerEngine/pull/3467), [3649 grouped row-scaled cast](https://github.com/NVIDIA/TransformerEngine/pull/3649), [3750 both amax outputs](https://github.com/NVIDIA/TransformerEngine/pull/3750).
- [End-to-End W4A4 NVFP4 with Per-Token vLLM Rollout](https://docs.nvidia.com/nemo/rl/latest/design-docs/te-nvfp4-per-token-rollout.html), NeMo RL docs.
- [Towards Blackwell-Native 8-bit and 4-bit RL](https://www.lmsys.org/blog/2026-07-29-mxfp8-nvfp4-rl), Ziang Li and the Miles team, Jul 2026: per-token scales, batch variance.
- [FlashInfer per-token NVFP4 quantize](https://docs.flashinfer.ai/generated/flashinfer.quantization.kernels.nvfp4_quantize.nvfp4_quantize_per_token_cute_dsl.html).
- [torchao NVFP4 config](https://docs.pytorch.org/ao/main/api_reference/generated/torchao.prototype.mx_formats.NVFP4DynamicActivationNVFP4WeightConfig.html): dynamic and static activation scales.
- cuDNN: [NVFP4 block-scale conversion](https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion.md), [GEMM + amax](https://docs.nvidia.com/cudnn/operations/Matmul/gemm_fusions/gemm_amax.md).
- [Is Finer Better? The Limits of Microscaling Formats in LLMs](https://arxiv.org/html/2601.19026v1), Fasoli et al. (IBM), Jan 2026: UE5M3 without a tensor scale.
- [UE5M3 FP4 Block Scaling for Stable Language Model Pretraining](https://arxiv.org/pdf/2609.02846), Hu, Luschi, Balanca (Graphcore), Sep 2026.
- [Elucidating the Design Space of FP4 Training](https://arxiv.org/html/2509.17791v1), Hu, Luschi, Balanca, 2025.
- [Four Over Six](https://arxiv.org/html/2512.02010v3), Cook et al., 2025/2026; [Adaptive Block-Scaled Data Types](https://arxiv.org/html/2603.28765), Cook et al., 2026.
- [vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509): static NVFP4 scales fused into norms.
- [fal: Chasing 6 TB/s](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell): the bandwidth figure used in the worked examples.

## ***Related Notes***
---
*The tensor scale sits between the formats, the quantization kernels, the GEMM epilogue and the recipes that decide where precision goes.*

- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The quantizer this note shortens, and its cost per GEMM.
- [[Low-Precision Formats - FP8, FP4 and MX]] — E4M3, E2M1 and the NVFP4 format.
- [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] — Per-expert global scales and grouped amaxes.
- [[Vera Rubin Architecture]] — UE5M3 scales in `tcgen05.mma`.
- [[Blackwell Architecture]] — Block-scaled FP4 tensor cores.
- [[Tensor Cores]] — Where block scales are applied inside the sum.
- [[Parallel Reduction and Scan]] — The amax as a reduction.
- [[CUDA Memory Model and Atomics]] — Atomic max for the amax pass.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffle reductions for the row amax.
- [[Shared Memory and Bank Conflicts]] — Cross-warp reduction and the 128×128 row/col amax tile.
- [[Kernel Fusion]] — Producer amax and epilogue scaling.
- [[CUTLASS and CuTe]] — Epilogue Visitor Tree broadcasts for row scales.
- [[Fused Quantization in GEMM Epilogues]] — Writing NVFP4 from the accumulator tile.
- [[Numerics of Normalization and Softmax Kernels]] — Norms that emit quantized outputs.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — Static-scale fused quantization at inference.
- [[Deterministic and Batch-Invariant Kernels]] — Why per-tensor activation scales make results batch-dependent.
- [[Stochastic Rounding on GPUs]] — SR on gradients, the other half of FP4 training numerics.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — The transform that runs before the amax.
- [[Rounding-Error Analysis for GPU Kernels]] — Bounding the error of saturation and scale rounding.
- [[Quantization]] — Model-side PTQ methods and calibration.
- [[Low-Precision Training]] — The recipes these choices serve.
