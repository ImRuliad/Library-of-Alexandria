---
tags:
  - gpu-programming
  - kernels
  - optimization
  - low-precision
  - quantization
  - mxfp8
  - nvfp4
  - mixture-of-experts
  - grouped-gemm
  - blackwell
aliases:
  - MoE Low-Precision Grouped GEMMs
  - MXFP8 MoE Training
  - NVFP4 MoE Grouped GEMM
  - Block-Scaled MoE Grouped GEMM
status: complete
sources:
  - https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/
  - https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html
  - https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html
  - https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html
  - https://docs.nvidia.com/megatron/moe
  - https://arxiv.org/abs/2412.19437
  - https://arxiv.org/html/2511.02302v1
  - https://arxiv.org/html/2604.12374
  - https://arxiv.org/html/2509.25149v2
  - https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1
  - https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-code-in-mxfp4-on-amd-gpus.html
  - https://github.com/deepseek-ai/DeepGEMM
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Six GEMMs of an Expert MLP|The Six GEMMs of an Expert MLP]]
    - [[#Three Kinds of Padding|Three Kinds of Padding]]
    - [[#One Global Scale or One per Expert|One Global Scale or One per Expert]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Low-Precision MoE Pipeline|The Low-Precision MoE Pipeline]]
    - [[#Per-Expert Scale Offsets on the Device|Per-Expert Scale Offsets on the Device]]
    - [[#Wgrad - Blocks Along the Ragged Axis|Wgrad - Blocks Along the Ragged Axis]]
    - [[#Requantization and the Double Quantization Error|Requantization and the Double Quantization Error]]
    - [[#Quantizing in the Grouped GEMM Epilogue|Quantizing in the Grouped GEMM Epilogue]]
    - [[#Dispatch Precision|Dispatch Precision]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A Mixture-of-Experts layer is a set of grouped GEMMs whose row counts change every step. Block-scaled formats add rules about where blocks and scale tiles may sit, and those rules collide with the ragged expert boundaries.*

- **The setting.** Each expert's MLP is a GEMM over a variable number of tokens $m_g$; one launch runs all of them as a [[Grouped GEMM and Ragged Batches|grouped GEMM]]. Moving those GEMMs to MXFP8 (1×32 blocks, power-of-two scales) or NVFP4 (1×16 blocks, E4M3 scales plus an FP32 global scale) needs the [[Low-Precision Quantization Kernels - NVFP4 and MXFP8|quantization kernels]] to respect expert boundaries.
- **Scale tiles stop at experts.** Blackwell reads scales in 128-row by 4-column tiles. CUTLASS's rule: "Pad each expert, arrange that expert in atom order, then concatenate", because "each expert must independently occupy whole atoms" ([CUTLASS MoE tutorial](https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html)). The data itself can stay tightly packed.
- **Wgrad blocks run along tokens.** The weight-gradient GEMM sums over each expert's tokens, so its 32- or 16-token blocks must not straddle two experts. Libraries pad each expert's tokens: torchao to 32 ([torchao EP tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)), Megatron's router padding to 16 or 32 ([Megatron MoE](https://docs.nvidia.com/megatron/moe)), cuDNN's fused kernel to 256 ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)).
- **Quantize before you send.** DeepSeek-V3 quantized activations to FP8 before the expert-parallel dispatch and kept combine in BF16 ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)); torchao now dispatches in MXFP8 and vLLM in NVFP4. Scales must then be swizzled per expert after the all-to-all.
- **Where it is now (Dec 2026).** torchao's MXFP8 MoE training gives 1.3× end to end over BF16 on 256 GB200s for Llama 4 Scout ([PyTorch, Mar 2026](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)); Nemotron 3 Super pretrained in NVFP4 for 25T tokens ([NVIDIA](https://arxiv.org/html/2604.12374)); CUTLASS, cuDNN and Transformer Engine (TE) ship grouped block-scaled GEMMs with fused quantization. Many recipes still run the weight gradient in BF16.

## ***The Problem***
---
*A dense layer has one GEMM shape per step and two quantized copies per tensor. An MoE layer has dozens of shapes that change every step, quantized copies per expert, and an all-to-all in the middle. Every block-scaling rule has to be checked against the ragged boundaries.*

Low precision pays off most in MoE, because expert GEMMs are most of the FLOPs and dispatch is most of the network bytes ([[Mixture of Experts]], [[Expert Parallelism and MoE Serving]]). But the grouped GEMM brings four complications a dense layer does not have:

| Complication | Dense layer | MoE grouped GEMM |
|---|---|---|
| Scale-tile boundaries | One tensor, pad rows to 128 once | Every expert's scales padded to 128 rows separately |
| Wgrad reduction axis | Sum over all tokens; blocks never cross anything | Sum over each expert's tokens; blocks must not cross experts |
| Row counts | Known at launch | Known only on the device after routing ([[CUDA Graphs]] forbid a host sync) |
| Where quantization happens | Before the GEMM | Before an all-to-all, so scales travel between GPUs |

There is also a cost problem. FP8-Flow-MoE counts "up to twelve" quantize or dequantize operations in one forward and backward pass of a DeepSeek-V3-style FP8 MoE layer, and reduces them to two ([Wang et al., Nov 2025](https://arxiv.org/html/2511.02302v1)). Each one is a memory-bound pass over activations that the faster GEMM no longer hides.

## ***Foundations***
---
*Three facts drive every design below: which axis each expert GEMM reduces over, how much each kind of padding costs, and whether NVFP4's global scale is shared across experts.*

### The Six GEMMs of an Expert MLP

Take one expert's linear layer $Y_g = X_g W_g^\top$, with $X_g$ of shape $[m_g, K]$ (the tokens routed to expert $g$) and $W_g$ of shape $[N, K]$. Stack all experts' tokens into one $[\sum_g m_g, K]$ matrix with an offsets array. Then ([PyTorch, Mar 2026](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)):

| GEMM | Shape | Grouped along | Reduces over | Block scales run along |
|---|---|---|---|---|
| Fprop $Y_g = X_g W_g^\top$ | 2D activations × 3D weights | $M$ (tokens) | $K$ | $K$, for $X$ and each $W_g$ |
| Dgrad $dX_g = dY_g W_g$ | 2D × 3D | $M$ | $N$ | $N$; $W_g$ needs a second, columnwise copy |
| Wgrad $dW_g = dY_g^\top X_g$ | 2D × 2D | $K$ = tokens | $m_g$ | Tokens, inside each expert |

torchao describes the third as a GEMM where "the groups are now along the contracting dimension", with shapes "(N, total_M) @ (total_M, K)". An expert MLP has two or three such layers (gate/up and down projections), so a training step runs six to nine grouped GEMMs per MoE layer, each with its own quantized inputs ([[Grouped GEMM and Ragged Batches#The Backward Pass - Varlen-K|varlen-K backward]]).

### Three Kinds of Padding

"Padding" means three different things in a block-scaled MoE layer:

| Padding | Unit | Why | Who does it |
|---|---|---|---|
| Scale atoms | 128 rows of scales per expert | `tcgen05` block-scaled MMAs read 128×4 scale tiles | CUTLASS pads scale tensors only; data stays packed ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html)) |
| Token blocks | 32 (MXFP8) or 16 (NVFP4) tokens per expert | Wgrad blocks run along tokens | torchao pads to 32; Megatron's `--moe-router-padding-for-fp8` pads "routing map (not tokens) to align M dimension to 16/32" ([Megatron](https://docs.nvidia.com/megatron/moe)) |
| GEMM tiles | 128 or 256 rows per expert | A CTA tile must not span two experts | cuDNN's `m_aligned` is "fixed at 256" ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)); DeepGEMM's contiguous layout aligns each expert to its M tile ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)) |

**Scale-atom cost.** CUTLASS gives the bound on the padded scale extent:

$$\sum_{g=1}^{G} \left\lceil \frac{m_g}{128} \right\rceil 128 \;\le\; \left\lceil \frac{\textstyle\sum_g m_g}{128} \right\rceil 128 + (G-1)\cdot 128$$

In plain words: each expert wastes less than one 128-row atom of scales. For MXFP8 with $K = 7168$ there are $7168/32 = 224$ scale bytes per row, so even a worst case of 127 padded rows costs 28 KiB per expert, against 117 MB of FP8 data for 16,384 rows. Scale padding is free; the work is in the indexing.

**Token-padding cost.** Padding data rows is not free, because padded rows are real GEMM work and memory. With $T$ routed rows spread over $E$ local experts and alignment $a$, each expert wastes on average about $a/2$ rows, so the overhead is roughly $\tfrac{E a}{2T}$. A simulation of 16,384 routed rows spread uniformly at random over 32 experts (this note's own calculation):

```mermaid
xychart-beta
    title "Extra rows from per-expert alignment (16,384 rows, 32 experts)"
    x-axis ["16", "32", "128", "256"]
    y-axis "Extra rows (%)" 0 --> 26
    bar [1.5, 3.0, 12.0, 24.6]
```

Alignment to 16 or 32 costs a few percent; alignment to a 256-row GEMM tile costs a quarter of the work at this size. That is why the MoE-specific kernels pad scales or tokens to the block size, not to the GEMM tile, and why token rounding and padding-free descriptors are active research ([[Grouped GEMM and Ragged Batches#Tile Quantization and Padding|tile quantization]]).

### One Global Scale or One per Expert

NVFP4 has a second-level FP32 scale computed from an amax ([[Low-Precision Quantization Kernels - NVFP4 and MXFP8#Scale Rules: MXFP8 and NVFP4|scale rules]]). In a grouped GEMM, CUTLASS makes it per expert and per operand: "NVFP4 uses one FP32 global scale per operand per group", passed as `global_scale_a` and `global_scale_b` of shape $(G,)$, with

$$\text{out}[\text{start}_g:\text{end}_g] = \big(A[\text{start}_g:\text{end}_g]\, B_g\big)\cdot s^{A}_{g}\cdot s^{B}_{g}$$

and it is "required for NVFP4 and rejected for the MX formats" ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html)). cuDNN's fused kernel likewise emits a per-group amax of shape $(L, 1)$ ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)).

**Why per expert.** E4M3 block scales span from 448 down to the smallest subnormal $2^{-9} \approx 0.00195$. A global scale maps the largest value to the top of that range. Suppose expert 7's activations peak 1,000 times lower than the busiest expert's and the global scale is shared. Expert 7's largest block then gets a block scale of $448/1000 = 0.448$, about ten binades below the top, and any of its blocks that are another 256 times smaller need $0.448/256 = 0.00175$, below the smallest E4M3 value: they flush to zero. With a per-expert global scale, expert 7's largest block is back at 448 and the same block keeps its value. The cost is one amax per expert, which a fused kernel can compute per group in the epilogue.

## ***How We Got Here***
---
*MoE low precision went from FP8 tiles managed in software on Hopper, to hardware block scales on Blackwell, to fused grouped kernels that quantize, swizzle and gate in one pass.*

| When | Step | What changed for MoE kernels |
|---|---|---|
| Dec 2024 | DeepSeek-V3: 1×128 activation tiles, 128×128 weight blocks, FP8 before dispatch, BF16 combine ([report](https://arxiv.org/abs/2412.19437)) | Quantization moves ahead of the all-to-all |
| 2025 | DeepGEMM contiguous and masked FP8 grouped GEMMs ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)); Megatron router padding for FP8 | Per-expert alignment becomes a router concern |
| Nov 2025 | FP8-Flow-MoE: 12 casts to 2, scaling-aware transpose, fused permute and pad ([paper](https://arxiv.org/html/2511.02302v1)) | Double quantization error named and avoided |
| Feb 2026 | vLLM WideEP on GB200 with NVFP4 dispatch ([vLLM](https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1)) | 4-bit tokens on the wire for inference |
| Mar 2026 | torchao MXFP8 MoE training, 1.3× on Llama 4 Scout ([PyTorch](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)) | Device-side per-group scale swizzle, dynamic strides for wgrad |
| Apr 2026 | Nemotron 3 Super: NVFP4 pretraining of a LatentMoE hybrid for 25T tokens ([report](https://arxiv.org/html/2604.12374)) | NVFP4 experts at production scale |
| Jul 2026 | AMD: Kimi K2.x in A4W4 MXFP4 on MI355X with fused SwiGLU and quantize ([AMD](https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-code-in-mxfp4-on-amd-gpus.html)) | Same pattern on CDNA 4 |
| Oct 2026 | torchao MXFP8 expert-parallel dispatch ([tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)) | MXFP8 tokens on the wire for training |
| 2026 | cuDNN Grouped GEMM + Quant, TE grouped MXFP8 SwiGLU, CUTLASS 4.9 MoE operator API | Quantization folds into the grouped GEMMs |

## ***How It Works***
---
*The work splits into what happens to tokens (quantize, send, permute, pad), what happens to scales (swizzle per expert after the network), and what happens to outputs (gate and requantize in the epilogue). The backward pass repeats it with the reduction axis on the ragged side.*

### The Low-Precision MoE Pipeline

A forward pass in torchao's MXFP8 expert-parallel recipe, with the precision at each step ([torchao EP tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)):

```mermaid
flowchart LR
    R["Router top-k<br/>(BF16)"] --> Q["Quantize tokens<br/>1x32, E8M0 scales"]
    Q --> D["All-to-all dispatch<br/>(MXFP8 + scales)"]
    D --> P["Permute by expert,<br/>pad each to 32 rows"]
    P --> S["Swizzle scales<br/>per expert to 128x4"]
    S --> G1["Grouped GEMM FC1<br/>2D x 3D"]
    G1 --> A["SwiGLU<br/>(+ quantize)"]
    A --> G2["Grouped GEMM FC2"]
    G2 --> U["Unpermute (BF16)"]
    U --> C["All-to-all combine<br/>(BF16)"]
```

The tutorial lists the choices: dispatch forward in MXFP8, expert GEMMs in MXFP8 "except weight gradient in BF16", permute, unpermute and combine forward in BF16, and the combine's backward quantized to MXFP8 before its all-to-all, "numerically equivalent, and much faster due to low precision comms". Two kernels quantize: a "dim-0" (rowwise) cast in Triton and a "dim-1" (columnwise) cast in CUDA.

### Per-Expert Scale Offsets on the Device

Expert counts exist only on the GPU after routing. torchao notes that "we need to do this layout conversion on each individual group separately" and that, with sizes on the device only, "we must design a custom kernel that can perform this task purely on the device side" ([PyTorch](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)). The first step is a prefix sum of padded counts:

```cuda
// Launch with one block of 1024 threads; requires G <= 1024 experts.
__global__ void moe_scale_row_starts(const int* counts, int* sf_row_start,
                                     int* total_sf_rows, int G) {
  __shared__ int s[1024];
  int g = threadIdx.x;
  int padded = (g < G) ? ((counts[g] + 127) / 128) * 128 : 0;
  s[g] = padded;
  __syncthreads();
  for (int d = 1; d < blockDim.x; d <<= 1) {
    int v = (g >= d) ? s[g - d] : 0;
    __syncthreads();
    s[g] += v;
    __syncthreads();
  }
  if (g < G) sf_row_start[g] = s[g] - padded;
  if (g == G - 1) *total_sf_rows = s[g];
}
```

- **Lines 2-3:** input is each expert's token count; outputs are where each expert's scale rows begin and the padded total.
- **Line 4:** a shared-memory buffer for the scan, one slot per thread.
- **Lines 5-6:** one thread per expert rounds its count up to a whole 128-row scale atom; spare threads contribute zero.
- **Lines 7-14:** an inclusive Hillis-Steele scan: at each step every thread adds the value $d$ slots to its left; the first barrier makes sure all reads happen before any write ([[Parallel Reduction and Scan]]).
- **Line 15:** subtracting the thread's own value turns the inclusive sum into an exclusive start offset, always a multiple of 128.
- **Line 16:** the last expert's inclusive sum is the size to allocate. A graph-safe version allocates the bound from [[#Three Kinds of Padding|above]] instead of reading this back on the host.

A quantizer then writes the scale for token row $r$ of expert $g$ (local row $r - \text{tok\_start}_g$) at `sf_offset(sf_row_start[g] + (r - tok_start[g]), c, tiles_per_row)`, the 128×4 swizzle from [[Low-Precision Quantization Kernels - NVFP4 and MXFP8#The 128x4 Swizzled Scale Layout|the quantization kernels note]]. Because every start is a multiple of 128, no atom holds two experts. This is CUTLASS's "pad each expert ... then concatenate" in code; concatenating first and padding the total "is incorrect" ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html)).

**Worked example.** Counts $(300, 0, 129, 512)$ pad to $(384, 0, 256, 512)$, so starts are $(0, 384, 384, 640)$ and the total is 1,152 scale rows for 941 tokens. Expert 2's local row 0 sits at scale row 384, the first row of atom 3, even though its data row is 300.

### Wgrad - Blocks Along the Ragged Axis

For $dW_g = dY_g^\top X_g$ the reduction runs over expert $g$'s tokens, so $dY$ and $X$ need columnwise copies whose 32- or 16-element blocks run down the token axis. Two consequences:

- **Blocks cannot cross experts.** A block holding the last 10 tokens of expert 3 and the first 22 of expert 4 would feed two different GEMMs with one scale. Padding each expert to the block size (32 for MXFP8, 16 for NVFP4) fixes this. In torchao's words: "Padding to ensure token counts are multiples of MXFP8 block size (32)" ([torchao EP tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)).
- **Strides become per group.** In the 2D×2D wgrad GEMM, scales are blocked along $K$ (tokens), and "slicing the tensor up into groups along column boundaries fundamentally changes the strides and makes the strides dynamic per group": the kernel computes "the number of 128×4 tiles along each row in the group" and scales the stride by it ([PyTorch](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)). CUTLASS's 2D×2D mode gives each expert "its own share of K columns" for the same reason.

Because this path is awkward and numerically sensitive, torchao's EP recipe runs wgrad in BF16 (`wgrad_with_hp=True`): reusing the rowwise MXFP8 activations "would require dequantizing and requantizing along dim 1, which adds overhead and may affect numerics" ([torchao EP tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)). Fprop and dgrad, the two GEMMs grouped along $M$, stay in MXFP8.

For NVFP4 weights the 16×16 2D blocks used in dense training ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)) apply per expert: each $W_g$ is a separate $[N, K]$ matrix, so its rowwise and columnwise copies are the same and dgrad needs no second weight quantization. Activations and gradients keep 1×16 blocks, which is where the token padding comes in.

### Requantization and the Double Quantization Error

If the only copy that survives the dispatch is rowwise FP8, the columnwise copy for wgrad has to come from it. The naive route, "dequantize, transpose, requantize", applies two roundings, and FP8-Flow-MoE defines the resulting error as

$$E = Q_{\text{col}}\big(D(Q_{\text{row}}(X))\big) - Q_{\text{col}}(X)$$

which is the "double quantization error": "tensors quantized along different dimensions ... accumulate inconsistent scaling factors" ([FP8-Flow-MoE](https://arxiv.org/html/2511.02302v1)). In plain words: the columnwise copy should be quantized from the original BF16, and anything else adds a second rounding.

Three ways out, as of December 2026:

| Approach | How | Cost |
|---|---|---|
| Keep BF16 until both copies are made | Quantize rowwise and columnwise from one BF16 read ([[Low-Precision Quantization Kernels - NVFP4 and MXFP8#Transpose-and-Quantize for Wgrad|transpose-and-quantize]]) | BF16 must be stored or recomputed for backward; dispatch in BF16 or send twice |
| Scaling-aware transpose | Align the scales of each 128×128 block to the block maximum so row and column scales agree, then convert by "adjusting exponent bits" with "no dequantization or requantization" | 2-3× faster than the naive conversion ([FP8-Flow-MoE](https://arxiv.org/html/2511.02302v1)); works because power-of-two scales change only exponents, except where a value drops into the subnormal range |
| Do wgrad in BF16 | Skip the columnwise low-precision copy | Gives up the low-precision speedup on one GEMM in three (torchao default) |

FP8-Flow-MoE also fuses permute with padding to a multiple of 16 (up to 1.7× forward, 6.6× for the backward unpermute) and SwiGLU with quantization, and reports +6% to +16% throughput over BF16 for DeepSeek-V3 on Hopper as expert parallelism grows from 8 to 32, with BF16-like loss on a 16B model.

### Quantizing in the Grouped GEMM Epilogue

The cheapest quantizer is none: the GEMM that produces a tensor writes it already quantized ([[Kernel Fusion]]). cuDNN's Grouped GEMM + Quant for SM100 is built for exactly the MoE spots where this pays, "FC2 (forward down-projection) and dFC1 (backward FC1 GEMMs)" ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)):

| Part | What it does |
|---|---|
| Inputs | FP8 (MXFP8) or FP4 (NVFP4) operands, one expert weight tensor of shape $(N, K, L)$, `padded_offsets` that are multiples of 256 |
| Math | $D[m,n] = \text{prob}[m] \cdot \alpha_g \sum_k A B$: the router probability is applied per row in the epilogue |
| Row output | $\text{SFD}_{\text{row}} = \text{norm\_const}\cdot \max|D| / q_{\max}$ with $q_{\max} = 448$ for E4M3; $D$ divided by it |
| Column output | A second, column-quantized $D_{\text{col}}$ with its own scales, optionally "grouped by expert tiles" (`discrete_col_sfd`) |
| Per-group amax | Shape $(L, 1)$ for BF16 outputs, the input to a later NVFP4 global scale |

So one kernel produces both the rowwise copy for the next fprop or dgrad and the columnwise copy for wgrad, with expert-local scales. The same idea appears at the SwiGLU between FC1 and FC2: TE v2.20 "added fused grouped MXFP8 paths for weighted SwiGLU and clamped-SwiGLU activation with columnwise quantization" ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)), and AMD's Kimi K2.x MoE uses "a single kernel [that] fuses the SwiGLU gate activation, the elementwise multiply, the MXFP4 quantization" and writes E8M0 scales in the layout the second GEMM expects ([AMD, Jul 2026](https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-code-in-mxfp4-on-amd-gpus.html)). The general epilogue technique is the subject of [[Fused Quantization in GEMM Epilogues]].

### Dispatch Precision

The dispatch all-to-all sends each routed token's hidden vector. For hidden size $h = 7168$ (DeepSeek-V3), the bytes per token per destination, scales included:

| Dispatch format | Element bytes | Scale bytes | Total | vs BF16 |
|---|---|---|---|---|
| BF16 | 14,336 | 0 | 14,336 | 1.00 |
| FP8, 1×128 FP32 scales (DeepSeek-V3) | 7,168 | 56 × 4 = 224 | 7,392 | 0.52 |
| MXFP8, 1×32 E8M0 scales | 7,168 | 224 | 7,392 | 0.52 |
| NVFP4, 1×16 E4M3 scales | 3,584 | 448 | 4,032 | 0.28 |

In plain words: FP8 roughly halves dispatch and NVFP4 cuts it to just over a quarter; scales add 3% to MXFP8 and 12.5% to NVFP4. vLLM's figure of "4x compared to FP16 dispatch" for NVFP4 matches the element bytes alone, before scales ([vLLM](https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1)).

Rules that follow:

- **Dispatch the format the first GEMM eats.** DeepSeek-V3 quantizes "the activation before MoE up-projections into FP8 and then appl[ies] dispatch components, which is compatible with FP8 Fprop" ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)). The tokens then go into FC1 with no second cast.
- **Swizzle after the network.** Scales sent in compact row-major form are reordered per expert at the receiver, because "swizzled scales cannot be communicated across devices" ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html)) and the receiver alone knows its expert counts.
- **Combine stays wide.** DeepSeek-V3: "For both the forward and backward combine components, we retain them in BF16"; torchao keeps forward combine in BF16 but quantizes the backward combine. The combine is a weighted sum of up to $k$ expert outputs, so its precision affects the residual stream directly.
- **Rowwise only.** A dispatched rowwise copy cannot serve wgrad without the [[#Requantization and the Double Quantization Error|double-quantization problem]]; recipes either send BF16 too, transpose in the scale domain, or do wgrad in BF16.

The communication side (DeepEP, NCCL EP, Hybrid-EP and fused dispatch kernels) is in [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]].

## ***Where It Is Now***
---
*As of December 2026, MXFP8 MoE training is a supported path in PyTorch and NVIDIA's stacks, NVFP4 MoE has one public production pretraining run, and inference dispatches 4-bit tokens. The weight gradient and the global scale are the parts still in flux.*

- **torchao / TorchTitan (prototype).** `_to_mxfp8_then_scaled_grouped_mm` is a differentiable MXFP8 grouped GEMM; on Llama 4 Scout it is "~1.8x faster than compiled bf16" for these shapes, the MoE layer 1.43× faster, and training 1.3× faster on 256 GB200s (6,921 vs 5,317 tokens/s), about 81% of the 1.37× roofline, with "virtually identical" loss over 3k steps ([PyTorch, Mar 2026](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/)). The October 2026 EP path adds MXFP8 dispatch: 1.22-1.43× over an all-BF16 layer in microbenchmarks and "+25% tokens/second" multi-node on B200 with InfiniBand ([torchao EP tutorial](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html)).
- **Megatron and TE.** Megatron documents blockwise FP8 (Hopper) and MXFP8 (Blackwell) for MoE with `TEGroupedMLP`, router padding to 16/32 and FP8 dispatch for "50% EP dispatch volume reduction"; NVFP4 is not listed on its MoE page ([Megatron MoE](https://docs.nvidia.com/megatron/moe)). TE v2.20 adds grouped MXFP8 SwiGLU with columnwise quantization and lists a known issue: "cuBLAS 13.7.0 through 13.8.0 may silently leave grouped-GEMM output tiles unwritten on Blackwell and Rubin" ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)).
- **NVFP4 at scale.** Nemotron 3 Super pretrained with NVFP4 for all linear layers by default (BF16 for the final 15% of the network, latent projections, attention and MTP; MXFP8 for the Mamba output projection) over 25T tokens. The routed experts were where the authors looked for trouble: zero-valued weight gradients in FC1 and FC2, "mainly from underflows in dgrad of FC2 and fprop of FC1", reached 7% of parameters by the end ([Nemotron 3 Super](https://arxiv.org/html/2604.12374)).
- **Kernels.** cuDNN's Grouped GEMM + Quant (experimental, SM100+) and CUTLASS's MoE operator API with per-group NVFP4 global scales (docs version 4.9) are the vendor building blocks; DeepGEMM covers FP8 contiguous and masked grouped GEMMs and FP8×FP4 in Mega MoE ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).
- **Inference.** vLLM on GB200 dispatches NVFP4 and runs FlashInfer's TRTLLM-Gen FP4 expert GEMMs ([vLLM, Feb 2026](https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1)). AMD runs Kimi K2.x MoE as full A4W4 MXFP4 on MI355X, with the gate/up and down projections as "two FlyDSL grouped GEMMs" and BF16-to-MXFP4 conversion in the first GEMM's prologue for small decode batches ([AMD, Jul 2026](https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-code-in-mxfp4-on-amd-gpus.html); [[ROCm and HIP]]).

## ***Trade-offs & Open Problems***
---
*Most of the remaining cost sits at the edges: the wgrad GEMM, the padding, the global scales and the many small kernels between the GEMMs. Each fix trades bytes, numerics or generality.*

| Trade-off | One side | Other side |
|---|---|---|
| Wgrad precision | Low precision: full speedup, needs columnwise per-expert copies | BF16: simpler and safer (torchao default), one GEMM in three stays slow |
| Alignment | Block-size padding (16/32): a few percent extra rows | Tile padding (256): simpler kernels, about a quarter extra rows at moderate token counts |
| NVFP4 global scale | Per expert: protects quiet experts' range | Shared: one amax, but quiet experts lose binades |
| Dispatch format | FP8/NVFP4: half or a quarter the bytes | BF16: both quantized copies can be made at the receiver without double rounding |
| Fusion depth | Quantize in epilogues and SwiGLU kernels: fewer passes | Each fused kernel is specific to one activation, format and architecture |

Open problems:

- **Low-precision wgrad over ragged tokens.** The 2D×2D grouped GEMM with per-group dynamic strides works, but the main open-source recipe still runs it in BF16. A scale-domain transpose exists for 128×128 FP8 blocks; whether the same trick holds for 1×32 MXFP8 or two-level NVFP4 without loss had no public measurement that this note's research found, as of December 2026.
- **Global scales without a pass.** A per-expert NVFP4 global scale needs a per-expert amax before encoding; fused kernels emit amaxes for the next step, calibrated scales work for inference, and the general fix is the subject of [[NVFP4 Global Scale Without an Extra Pass]].
- **Underflow in experts.** Nemotron 3 Super's 7% zero weight gradients in FC1 and FC2 suggest MoE expert GEMMs are where FP4 loses information first; the report's MXFP8 switch at 19T tokens "improved the loss trajectory" but "yielded no gains in downstream task accuracy".
- **Hadamard and stochastic rounding per expert.** NVFP4 dense training applies RHT and stochastic rounding to wgrad operands ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)); doing that per expert over padded token blocks adds work to the most fragmented kernels ([[Random Hadamard Transforms in Low-Precision Training Kernels]], [[Stochastic Rounding on GPUs]]).
- **Correctness of young kernels.** Grouped block-scaled GEMMs are new, and their release notes still carry silent-wrong-result issues (TE's cuBLAS 13.7-13.8 note above; [[Grouped GEMM and Ragged Batches#Where It Is Now|cuBLASLt grouped GEMM history]]). Testing against a per-expert reference loop is cheap insurance ([[Differential Testing and Fuzzing of GPU Compilers and Libraries]]).

## ***Resources***
---
*Start with the torchao blog for the whole forward and backward picture, then CUTLASS and cuDNN for the kernel contracts, then FP8-Flow-MoE for the cost of casts.*

- [MXFP8 Training for MoEs](https://pytorch.org/blog/mxfp8-training-for-moes-1-3x-training-speedup-vs-bf16-for-llama4-scout-on-gb200-cluster-using-torchao-and-torchtitan/): PyTorch, Mar 2026. Per-group scale swizzle, wgrad strides, Llama 4 Scout results.
- [MXFP8 Expert Parallel Training](https://docs.pytorch.org/ao/main/eager_tutorials/mxfp8_expert_parallel_training.html): torchao, Oct 2026. Precision of each MoE step, MXFP8 dispatch.
- [CUTLASS MoE Grouped GEMM tutorial](https://docs.nvidia.com/cutlass/latest/media/docs/operators/tutorials/010_moe_grouped_gemm.html): per-expert scale atoms, offsets divisibility, per-group NVFP4 global scales.
- [cuDNN Grouped GEMM + Quant (SM100)](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html): row and column quantized outputs, per-group amax, router gating.
- [Transformer Engine release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html) and [TE MXFP8 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html).
- [Megatron Core MoE guide](https://docs.nvidia.com/megatron/moe): FP8 recipes and router padding flags.
- [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437): FP8 dispatch and fine-grained tiles.
- [FP8-Flow-MoE](https://arxiv.org/html/2511.02302v1): Wang et al., Zhejiang Lab. Double quantization error and casting-free FP8 MoE.
- [Nemotron 3 Super](https://arxiv.org/html/2604.12374): NVIDIA, 2026. NVFP4 pretraining of an MoE hybrid.
- [Pretraining LLMs with NVFP4](https://arxiv.org/html/2509.25149v2): NVIDIA, 2025. The dense NVFP4 recipe this builds on.
- [vLLM WideEP on GB200, Part I](https://vllm.ai/blog/2026-02-03-dsr1-gb200-part1): NVFP4 dispatch.
- [Kimi K2.x in MXFP4 on MI355X](https://www.amd.com/en/developer/resources/technical-articles/2026/kimi-code-in-mxfp4-on-amd-gpus.html): AMD, Jul 2026. Fused SwiGLU and MXFP4 quantization.
- [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM): FP8 grouped GEMMs, contiguous and masked layouts.

## ***Related Notes***
---
*The kernels, formats and systems this note sits between.*

- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The dense quantizer, scale rules and 128×4 layout this note applies per expert.
- [[Grouped GEMM and Ragged Batches]] — Layouts, scheduling and padding of the grouped GEMMs themselves.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Dispatch and combine kernels and whole-layer megakernels.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The formats: E4M3, E2M1, E8M0 and MX blocks.
- [[Fused Quantization in GEMM Epilogues]] — Writing quantized outputs and scales from the accumulator.
- [[NVFP4 Global Scale Without an Extra Pass]] — Avoiding the amax pass, per tensor or per expert.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — The RHT on wgrad operands.
- [[Stochastic Rounding on GPUs]] — Rounding gradients to FP4 without bias.
- [[Tensor Cores]] — Block-scaled MMA instructions on Blackwell.
- [[Blackwell Architecture]] — `tcgen05` and the B200/GB200 numbers.
- [[CUTLASS and CuTe]] — Grouped block-scaled kernels and the MoE operator API.
- [[cuBLAS and cuDNN]] — cuBLASLt grouped GEMM and cuDNN's grouped fusions.
- [[Kernel Fusion]] — Why folding quantization into neighbours pays.
- [[Parallel Reduction and Scan]] — The prefix sums behind expert offsets.
- [[CUDA Graphs]] — Why expert counts must stay on the device.
- [[Multi-GPU Communication - NVLink and NCCL]] — The links the dispatch bytes cross.
- [[ROCm and HIP]] — AMD's MXFP4 MoE stack.
- [[Mixture of Experts]] — The architecture.
- [[Expert Parallelism and MoE Serving]] — EP layouts and serving systems.
- [[Low-Precision Training]] — Training recipes in FP8 and FP4.
- [[Quantization]] — Inference quantization of weights and activations.
