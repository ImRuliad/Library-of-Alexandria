---
tags:
  - gpu-programming
  - kernels
  - optimization
  - low-precision
  - quantization
  - nvfp4
  - mxfp8
  - blackwell
aliases:
  - "Low-Precision Quantization Kernels: NVFP4 and MXFP8"
  - NVFP4 Quantization Kernels
  - MXFP8 Quantization Kernels
  - Block-Scale Quantization Kernels
status: complete
sources:
  - https://arxiv.org/html/2601.19026v1
  - https://github.com/NVIDIA/TransformerEngine/pull/3454
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html
  - https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html
  - https://github.com/NVIDIA/TransformerEngine/releases
  - https://nvidia.github.io/cudnn-frontend/mxfp8-scale-factor-128x4-layout/
  - https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion
  - https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html
  - https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html
  - https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP4__MISC.html
  - https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP8__MISC.html
  - https://docs.modular.com/api/mojo/linalg/fp4_utils/cast_fp32_to_fp4e2m1/
  - https://lists.llvm.org/pipermail/mlir-commits/2025-May/107419.html
  - https://arxiv.org/html/2509.25149v2
  - https://arxiv.org/html/2506.08027v2
  - https://arxiv.org/abs/2412.19437
  - https://arxiv.org/html/2509.23202v2
  - https://arxiv.org/pdf/2609.02846
  - https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell
  - https://pytorch.org/blog/accelerating-2k-scale-pre-training-up-to-1-28x-with-torchao-mxfp8-and-torchtitan-on-crusoe-b200-cluster/
  - https://github.com/vllm-project/vllm/pull/64509
  - https://averne.github.io/posts/260415_amd-contest/mm-contest.html
  - https://rocm.blogs.amd.com/software-tools-optimization/matrix-cores-cdna/README.html
  - https://www.nvidia.com/en-us/data-center/dgx-b200/
  - https://docs.nvidia.com/cudnn/operations/Matmul/gemm_fusions/grouped_gemm_glu_hadamard_quant.md
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Quantization Kernel Produces|What a Quantization Kernel Produces]]
    - [[#Scale Rules: MXFP8 and NVFP4|Scale Rules: MXFP8 and NVFP4]]
    - [[#Which Copies Each GEMM Needs|Which Copies Each GEMM Needs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Rowwise NVFP4 Quantizer, Line by Line|A Rowwise NVFP4 Quantizer, Line by Line]]
    - [[#The 128x4 Swizzled Scale Layout|The 128x4 Swizzled Scale Layout]]
    - [[#Transpose-and-Quantize for Wgrad|Transpose-and-Quantize for Wgrad]]
    - [[#Where Stochastic Rounding and RHT Sit|Where Stochastic Rounding and RHT Sit]]
    - [[#Fusing Quantize Into the Previous Op|Fusing Quantize Into the Previous Op]]
    - [[#What It Costs Per GEMM|What It Costs Per GEMM]]
    - [[#AMD CDNA 4: Scales in Registers|AMD CDNA 4: Scales in Registers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A block-scaled GEMM is only as fast as the kernels that feed it. Every BF16 tensor has to be turned into small elements plus block scales, in the exact layout the tensor cores read, and often in two orientations; done naively this costs a large share of the GEMM it serves.*

- **The job.** A quantization kernel reads a BF16 tensor, finds the largest magnitude (amax) of each 16- or 32-element block, turns it into a scale (UE8M0 for MXFP8, E4M3 for NVFP4), divides, rounds to FP8 or FP4, and writes packed elements plus scales. The formats themselves are in [[Low-Precision Formats - FP8, FP4 and MX]].
- **Scale rules.** MXFP8 in Transformer Engine (TE) rounds the power-of-two scale **up** so no value overflows, unlike the OCP v1.0 rule that rounds down ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html), [MXFP8 recipes](https://arxiv.org/html/2506.08027v2)). NVFP4 needs a tensor-wide amax first, which by default "induces an extra pass through device memory" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)).
- **Layout.** Blackwell's `tcgen05` block-scaled MMAs want scales in 512-byte tiles of 128 rows by 4 scale columns, rows interleaved by 32 ([cuDNN frontend](https://nvidia.github.io/cudnn-frontend/mxfp8-scale-factor-128x4-layout/)). Writing that "swizzled" layout directly from the quantizer saves a repack pass.
- **Two copies.** Training needs each tensor quantized along both axes, because fprop, dgrad and wgrad reduce over different dimensions, and a columnwise copy "cannot be computed from rowwise quantized ones" ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html)). A good kernel reads BF16 once and writes both.
- **Cost.** On a B200 a standalone NVFP4 quantize with its amax pass costs about 40% of the NVFP4 GEMM it feeds for an 8192-wide layer; fusing it into the previous op's epilogue removes most of that. As of December 2026 the best standalone MXFP8 quantizer reported is 6+ TB/s on B200 ([fal, Jan 2026](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)), and libraries are moving quantization into norms, epilogues and grouped GEMMs.

## ***The Problem***
---
*Tensor cores got 2 to 4 times faster when inputs went from BF16 to FP8 and FP4, but quantizing the inputs is a memory-bound pass whose cost did not shrink. The faster the GEMM, the larger the share eaten by the kernels around it.*

A linear layer in low precision is three steps, not one:

```mermaid
flowchart LR
    X["BF16 activations X"] --> Q1["Quantize X<br/>(amax, scale, round, pack, swizzle)"]
    W["BF16 master weights W"] --> Q2["Quantize W<br/>(once per optimizer step)"]
    Q1 --> G["Block-scaled GEMM<br/>tcgen05.mma ... block_scale"]
    Q2 --> G
    G --> Y["BF16 or FP32 output Y"]
```

The GEMM does $2MNK$ floating-point operations on $MK + NK$ inputs, so its arithmetic intensity grows with the matrix sizes. The quantizer does a handful of operations per element and is bound by bytes ([[Roofline Model and Arithmetic Intensity]]). Halving the element width doubles the GEMM rate but leaves the quantizer's BF16 read untouched. NVIDIA's own numbers make the squeeze plain: NVFP4 GEMMs run 4× BF16 on GB200 and 6× on GB300 ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), Table 1), while the quantizer still reads 2 bytes per element.

Three things make the kernel harder than "divide and round":

| Difficulty | Why | Where it is handled |
|---|---|---|
| Tensor-wide amax (NVFP4) | The per-tensor FP32 scale needs the max over the whole tensor before any block can be encoded | [[#Scale Rules: MXFP8 and NVFP4|Scale rules]] |
| Hardware scale layout | Scales must sit in 128×4 tiles that the tensor cores read in one go | [[#The 128x4 Swizzled Scale Layout|Swizzled layout]] |
| Two orientations | Backward GEMMs reduce over a different axis, so the blocks run the other way | [[#Transpose-and-Quantize for Wgrad|Transpose-and-quantize]] |

## ***Foundations***
---
*A quantizer turns each block into small codes and one scale. What the scale is, how it is rounded, and which axis the blocks run along are fixed by the format and by the GEMM that will consume the result.*

### What a Quantization Kernel Produces

For a BF16 matrix of shape $[A, B]$ with blocks of 16 or 32 along the last dimension:

| Output | MXFP8 (1×32) | NVFP4 (1×16) |
|---|---|---|
| Element codes | E4M3 (or E5M2), 1 byte each, $[A, B]$ | E2M1, two per byte, $[A, B/2]$ |
| Block scales | UE8M0 (power of two), $[A, B/32]$ | E4M3, $[A, B/16]$ |
| Tensor scale | None | One FP32 per tensor |
| Bytes per element written | $1 + 1/32 = 1.03$ | $0.5 + 1/16 = 0.5625$ |
| Scale padding | Rows to 128, scale columns to 4 | Same |

Padding comes from the tile shape below ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). In plain words: every value costs 2 bytes to read, and the kernel writes back about half (MXFP8) or a quarter (NVFP4) of that.

### Scale Rules: MXFP8 and NVFP4

**MXFP8 (TE and the MXFP8 recipes paper).** For each 32-element block,

$$e = \left\lceil \log_2 \frac{\text{amax}_{\text{block}}}{448} \right\rceil, \qquad s_{\text{block}} = 2^{e}, \qquad q_i = \text{round}_{\text{E4M3}}\!\left(\frac{x_i}{s_{\text{block}}}\right)$$

TE computes this by taking the FP32 exponent of $\text{amax}/448$ and "rounding up if the mantissa is non-zero" ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html)). Rounding the scale up guarantees $|x_i|/s_{\text{block}} \le 448$, so nothing saturates. The OCP v1.0 rule "effectively rounds down the scale factor", which can push the block maximum past 448 and clamp it; the MXFP8 recipes paper hypothesizes this caused the training issues it saw with the OCP rule, and uses E4M3 for weights, activations and gradients alike ([MXFP8 recipes](https://arxiv.org/html/2506.08027v2)).

**Worked example.** A block with amax 3.2: $3.2/448 = 0.00714$, $\log_2 0.00714 = -7.13$, so the rounded-up exponent is $-7$ and $s = 2^{-7} = 0.0078125$. Then $3.2/s = 409.6$, inside E4M3's 448. The OCP floor rule from [[Low-Precision Formats - FP8, FP4 and MX#Quantizing a Block by Hand|the formats note]] would give $2^{\lfloor \log_2 3.2 \rfloor - 8} = 2^{-7}$ here too; the two rules differ when the block maximum's mantissa is large, for example amax 3.9 gives $3.9/2^{-7} = 499$, which the floor rule clamps to 448 while the ceiling rule picks $2^{-6}$.

On Blackwell the hardware can do the rounding: PTX has a conversion from `f32x2` (or `bf16x2`) to `ue8m0x2` that accepts only round-toward-zero or round-toward-plus-infinity (`.rz` or `.rp`) ([LLVM MLIR PR 137781](https://lists.llvm.org/pipermail/mlir-commits/2025-May/107419.html)), and CUDA exposes `__nv_cvt_float_to_e8m0(x, saturate, rounding)` ([CUDA Math API, FP8](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP8__MISC.html)). Round-up is the `.rp` form.

**NVFP4 (two-level).** TE defines ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)):

$$s_{\text{global}} = \frac{\text{amax}_{\text{tensor}}}{448 \cdot 6}, \qquad s_{\text{block}} = \text{round}_{\text{E4M3}}\!\left(\frac{\text{amax}_{\text{block}} / 6}{s_{\text{global}}}\right), \qquad x \approx q \cdot s_{\text{block}} \cdot s_{\text{global}}$$

In plain words: the tensor scale maps the tensor's largest value to the largest product an E4M3 scale times an E2M1 code can make (448 × 6 = 2688); each block scale, stored in E4M3, then maps that block's maximum to FP4's top value 6. Block scales are local and need no communication; the tensor amax needs a reduction across the whole tensor, and across ranks for gathered tensors, before any block is encoded. That is the extra pass: "once to compute the global amax, and once to scale prior to conversion to FP4" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), which suggests a finer-grained global scale as a possible fix but does not test it).

**Worked example.** A tensor with amax 20 gives $s_{\text{global}} = 20/2688 = 0.00744$. A block with amax 3.2 wants $s_{\text{block}} = (3.2/6)/0.00744 = 71.7$, which E4M3 rounds to 72 (E4M3 has 3 mantissa bits, so near 64 its steps are 8). The block's effective scale is $72 \times 0.00744 = 0.536$, and its maximum encodes as $3.2/0.536 = 5.97 \to 6$. Compare the MXFP4 example in the formats note, where the power-of-two scale clipped the same 3.2 to 3.0.

### Which Copies Each GEMM Needs

For a layer $Y = XW^\top$ with $X$ of shape $[M, K]$ and $W$ of shape $[N, K]$, each GEMM reduces over a different index, and block scales must run along the reduction axis:

| GEMM | Computes | Reduces over | Quantized inputs needed |
|---|---|---|---|
| Fprop | $Y = XW^\top$ | $K$ | $X$ in 1×$b$ blocks along $K$ (rowwise); $W$ along $K$ |
| Dgrad | $dX = dY\,W$ | $N$ | $dY$ along $N$ (rowwise); $W$ along $N$ (columnwise) |
| Wgrad | $dW = dY^\top X$ | $M$ | $dY$ along $M$ (columnwise); $X$ along $M$ (columnwise) |

So $X$ and $dY$ each need a rowwise and a columnwise copy, and $W$ needs both unless its blocks are square. The MXFP8 recipes paper's framework "keeps two copies of each tensor, each copy is quantized along the axes of dot-product reduction" ([MXFP8 recipes](https://arxiv.org/html/2506.08027v2)). NVFP4 uses 16×16 2D blocks for weights so that rowwise and columnwise weight copies are numerically the same; otherwise "the same tensor can have two distinct quantized representations, effectively breaking the chain rule" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), [TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). Activations and gradients stay at 1×16.

```mermaid
flowchart TB
    X["X (BF16)"] --> XR["X rowwise<br/>1x16 along K"]
    X --> XC["X columnwise<br/>1x16 along M, RHT"]
    W["W (BF16)"] --> W2["W 16x16 blocks<br/>(serves both)"]
    DY["dY (BF16)"] --> DR["dY rowwise<br/>along N, SR"]
    DY --> DC["dY columnwise<br/>along M, RHT + SR"]
    XR --> F["Fprop"]
    W2 --> F
    DR --> D["Dgrad"]
    W2 --> D
    DC --> G["Wgrad"]
    XC --> G
```

The diagram is TE's NVFP4 recipe; SR (stochastic rounding) and RHT (random Hadamard transform) placements are explained [[#Where Stochastic Rounding and RHT Sit|below]].

## ***How We Got Here***
---
*Quantization moved from a per-tensor scalar that a framework kept in FP32 to fine-grained block scales that kernels compute on the fly and hardware consumes. Each step made the quantizer more of a kernel-engineering problem.*

| When | Step | What it meant for quantizers |
|---|---|---|
| 2022 | Hopper FP8 with per-tensor (delayed) scaling | Quantize is a cheap scale-and-cast; amax from earlier steps |
| Dec 2024 | DeepSeek-V3 FP8 training with 1×128 activation tiles and 128×128 weight blocks ([report](https://arxiv.org/abs/2412.19437)) | Per-tile amax inside the quantizer; FP32 scales handled in software |
| 2025 | Blackwell block-scaled `tcgen05.mma` for MXFP8/6/4 and NVFP4; CUTLASS `Sm1xxBlockScaledConfig` ([CUTLASS](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html)) | Scales must be in the hardware's 128×4 layout |
| Jun 2025 | MXFP8 recipes: round scales up, keep two copies ([paper](https://arxiv.org/html/2506.08027v2)) | Defines the rule every MXFP8 quantizer now uses |
| Sep 2025 | NVFP4 pretraining recipe: 2D weight blocks, RHT on wgrad, SR on gradients ([paper](https://arxiv.org/html/2509.25149v2)); torchao MXFP8 at 1,856 B200s, 1.22-1.28× over BF16, after speeding up "dim1" casting ([PyTorch](https://pytorch.org/blog/accelerating-2k-scale-pre-training-up-to-1-28x-with-torchao-mxfp8-and-torchtitan-on-crusoe-b200-cluster/)) | Columnwise (strided) quantization becomes a named bottleneck |
| Jan 2026 | fal's MXFP8 quantizer reaches 6+ TB/s on B200 ([fal](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)) | Bulk TMA loads and writing packed scales directly |
| 2026 | Fused quantize into norms, epilogues and grouped GEMMs (cuDNN, TE, vLLM, FlashInfer) | The standalone pass starts to disappear |

## ***How It Works***
---
*A quantizer is a bandwidth kernel with a reduction in the middle: load a block, find its max, compute a scale, convert, and store codes plus scales. The engineering is in loading once, storing scales in the right order, and doing both orientations from one read.*

### A Rowwise NVFP4 Quantizer, Line by Line

A minimal kernel, one thread per 16-element block, given the tensor encode scale $s_{\text{enc}} = 1/s_{\text{global}}$ from an amax pass. It writes scales row-major for clarity; a real kernel writes them in the swizzled layout of the next section.

```cuda
#include <cuda_bf16.h>
#include <cuda_fp8.h>
#include <cuda_fp4.h>

__global__ void nvfp4_quant_rowwise(const __nv_bfloat16* x, uint2* q,
                                    __nv_fp8_storage_t* sf, float s_enc, int n_blocks) {
  int b = blockIdx.x * blockDim.x + threadIdx.x;
  if (b >= n_blocks) return;
  const uint4* src = reinterpret_cast<const uint4*>(x) + 2 * b;
  uint4 raw[2] = {src[0], src[1]};
  const __nv_bfloat162* v = reinterpret_cast<const __nv_bfloat162*>(raw);
  float amax = 0.f;
  for (int i = 0; i < 8; ++i) {
    float2 f = __bfloat1622float2(v[i]);
    amax = fmaxf(amax, fmaxf(fabsf(f.x), fabsf(f.y)));
  }
  __nv_fp8_e4m3 s8;
  s8.__x = __nv_cvt_float_to_fp8(amax / 6.f * s_enc, __NV_SATFINITE, __NV_E4M3);
  sf[b] = s8.__x;
  float s_eff = float(s8) / s_enc;
  float inv = s_eff > 0.f ? 1.f / s_eff : 0.f;
  uint8_t out[8];
  for (int i = 0; i < 8; ++i) {
    float2 f = __bfloat1622float2(v[i]);
    out[i] = __nv_cvt_float2_to_fp4x2(make_float2(f.x * inv, f.y * inv),
                                      __NV_E2M1, cudaRoundNearest);
  }
  q[b] = *reinterpret_cast<uint2*>(out);
}
```

- **Lines 5-6:** inputs are the BF16 tensor, the packed FP4 output (8 bytes per block, one `uint2`), the E4M3 scale array, the tensor encode scale and the number of blocks.
- **Lines 7-8:** one thread per block; extra threads exit.
- **Lines 9-11:** load the block's 32 bytes as two 16-byte vector loads, then view them as 8 BF16 pairs. Wide loads matter: this kernel is pure bandwidth ([[Memory Coalescing]]).
- **Lines 12-16:** the block amax, a 16-value max done in registers. Wider blocks or warp-per-row layouts use shuffles instead ([[Warp Divergence and Warp-Level Primitives]], [[Parallel Reduction and Scan]]).
- **Lines 17-19:** the block scale $(\text{amax}/6)\cdot s_{\text{enc}}$, converted to E4M3 with saturation and stored. `__nv_cvt_float_to_fp8` takes a value, a saturation mode and the FP8 kind ([CUDA Math API, FP8](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP8__MISC.html)).
- **Lines 20-21:** decode the *rounded* scale back to FP32 and form the reciprocal of the effective scale. Using the stored scale, not the exact one, keeps encode and decode consistent; if E4M3 rounded the scale down, the block max lands slightly above 6 and saturates.
- **Lines 22-27:** scale each pair and convert two FP32 values to two packed E2M1 codes with round-to-nearest. Out-of-range values "saturate to MAXNORM of the same sign" ([CUDA Math API, FP4](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP4__MISC.html)); on Blackwell this lowers to `cvt.rn.satfinite.e2m1x2.f32` ([Modular](https://docs.modular.com/api/mojo/linalg/fp4_utils/cast_fp32_to_fp4e2m1/)).
- **Line 28:** one 8-byte store of 16 FP4 codes.

What production kernels add: a tile per CTA loaded with one bulk [[TMA and Asynchronous Copies|TMA]] copy, both orientations from that tile, scales written in GEMM order, stochastic rounding for gradients, and packed scale stores. fal's write-up shows why the last one matters: per-byte scale stores (`STG.E.U8`) "spray partially-used 32B sectors", so they pack four scale bytes into one 32-bit store ([fal](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)).

### The 128x4 Swizzled Scale Layout

Blackwell's block-scaled MMA works on 128-row tiles and reads the scales for one tile and four K-blocks as one 512-byte chunk ([cuDNN frontend](https://nvidia.github.io/cudnn-frontend/mxfp8-scale-factor-128x4-layout/), [CUTLASS](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html): "Each block contains 128 M/N dimension and 4 scale factors (SF) along the K dimension"). For MXFP8 one tile covers 128×128 data elements; for NVFP4, 128×64. Inside a tile, rows are interleaved with stride 32:

$$\text{offset}(r, c) = 512\left(\left\lfloor \tfrac{r}{128} \right\rfloor T_c + \left\lfloor \tfrac{c}{4} \right\rfloor\right) + 16\,(r \bmod 32) + 4\left\lfloor \tfrac{r \bmod 128}{32} \right\rfloor + (c \bmod 4)$$

where $r$ is the data row, $c$ the scale column (block index along K) and $T_c$ the number of 4-column tiles per row of tiles. In plain words: tiles are laid out row-major; inside a tile, the 16 bytes at offset $16j$ hold rows $j$, $j+32$, $j+64$ and $j+96$, four scales each.

```cuda
__host__ __device__ size_t sf_offset(int r, int c, int tiles_per_row) {
  size_t tile = size_t(r / 128) * tiles_per_row + c / 4;
  int rr = r % 128;
  return tile * 512 + (rr % 32) * 16 + (rr / 32) * 4 + (c % 4);
}
```

- **Line 2:** which 512-byte tile the scale belongs to.
- **Line 3:** row within the tile.
- **Line 4:** 16 bytes per group of four rows spaced 32 apart, 4 bytes per row within the group, then the scale column.

**Worked example.** Row 1, column 0 lands at offset 16 and row 33, column 2 at $16 + 4 + 2 = 22$, matching the cuDNN page's "Offsets 16–19 then hold row 1". For a $[16384, 8192]$ NVFP4 tensor there are $8192/16 = 512$ scale columns, so 128 tiles per row of tiles and $16384/128 = 128$ tile rows: 16,384 tiles of 512 bytes, or 8 MiB of scales next to 64 MiB of FP4 codes.

Two practical rules follow from the docs:

- **Swizzle late if scales travel.** "Swizzled scales cannot be communicated across devices", so TE swizzles after an all-gather, just before the GEMM; "when no communication is needed, swizzling can be fused with quantization" ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html)).
- **No transposing scales.** The layout "isn't transposition-invariant": changing orientation means recomputing scales from the data ([cuDNN frontend](https://nvidia.github.io/cudnn-frontend/mxfp8-scale-factor-128x4-layout/)).

Libraries name this layout differently: cuDNN's `F8_128x4` reordering ([cuDNN NVFP4 conversion](https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion)), CUTLASS's `Sm1xxBlockScaledConfig` layouts, TE's "GEMM-swizzled" scales. Inside the kernel, the GEMM copies these scales from shared memory into Tensor Memory next to the accumulator ([[Tensor Cores]], [[Blackwell Architecture]]).

### Transpose-and-Quantize for Wgrad

A columnwise copy needs blocks of 16 or 32 running down the rows of a row-major tensor. Reading those blocks directly is strided access; torchao named this "dim1 casting (quantizing the usual k-dimension but now k is column-oriented, resulting in strided memory access)" and listed it as one of the kernels it had to speed up ([PyTorch, Sep 2025](https://pytorch.org/blog/accelerating-2k-scale-pre-training-up-to-1-28x-with-torchao-mxfp8-and-torchtitan-on-crusoe-b200-cluster/)).

The standard fix is the shared-memory transpose pattern ([[Shared Memory and Bank Conflicts]]):

1. A CTA loads a tile, say 128×128 BF16 (32 KiB), with coalesced or TMA loads.
2. **Rowwise pass:** each warp reduces along the tile's rows to produce 1×32 (or 1×16) blocks and writes codes and scales.
3. **Columnwise pass:** threads read the same tile down its columns from shared memory (padded or swizzled to avoid bank conflicts), compute column-block amaxes, and write codes transposed so the output is contiguous along the new reduction axis.
4. Both outputs go out in the scale layout the GEMM wants.

One BF16 read now serves both copies. TE stores NVFP4 columnwise data transposed, as $[B, A]$ with scales $[B, A/16]$ ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). For MXFP8 an explicit transpose is not needed because Blackwell's FP8 GEMMs accept TN, NT and NN layouts, but the columnwise copy must still be quantized separately from BF16 ([TE MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html)).

### Where Stochastic Rounding and RHT Sit

TE's NVFP4 recipe adds two steps inside the quantizer, not the GEMM ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html), [NVFP4 paper](https://arxiv.org/html/2509.25149v2)):

| Step | Applied to | Where in the kernel | Cost |
|---|---|---|---|
| Random Hadamard transform (16×16) | Columnwise copies of $X$ and $dY$, the wgrad operands | After the load, before amax: multiply each 16-element group by $H = \tfrac{1}{\sqrt{16}} S\,H_{16}$ | About $m k d$ multiply-adds for a $d \times d$ transform; one sign vector shared by all layers for the whole run |
| Stochastic rounding | Gradient copies feeding dgrad and wgrad | In the final convert: `cvt` with `.rs` and 32 random bits per four FP4 values | Counter-based RNG in registers; issue slots, not bandwidth |

Why these placements: the paper found RHT helped only wgrad and that applying it to weights breaks forward/backward consistency, and that SR "must be applied to gradients going into both Dgrad and Wgrad" but hurts forward tensors. The RHT must precede the amax, because the transform changes the values whose max sets the scale. Both are covered in depth elsewhere: the convert instruction and RNG in [[Stochastic Rounding on GPUs]] and [[Random Number Generation on GPUs]], the transform in [[Random Hadamard Transforms in Low-Precision Training Kernels]]. Graphcore's September 2026 UE5M3 recipe drops RHT and keeps SR on one gradient operand only, which simplifies exactly these kernels ([Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)).

### Fusing Quantize Into the Previous Op

The quantizer's BF16 read exists only because the previous op wrote BF16. Fusing the quantize into that op's epilogue removes the write and the read together ([[Kernel Fusion]]; the GEMM case in depth is [[Fused Quantization in GEMM Epilogues]]):

| Producer | Fused form | Example |
|---|---|---|
| GEMM | Epilogue computes block amax from the accumulator tile, writes FP4/FP8 codes and scales | CUTLASS `LinCombBlockScaleFactor` with `SFDVectorSize = 16` and `ElementD = float_e2m1_t` ([CUTLASS](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html)) |
| Grouped GEMM (MoE) | Per-row gating, then row and column quantization with scale outputs | cuDNN Grouped GEMM + Quant for FC2 and dFC1 ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)); see [[Grouped GEMM and Ragged Batches]] and [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] |
| RMSNorm / LayerNorm | Normalize, then quantize the row before writing | TE v2.21's RMSNorm with MXFP8 output "that writes compact or GEMM-swizzled scaling factors directly" ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)); see [[Numerics of Normalization and Softmax Kernels]] |
| All-reduce + norm | Reduce, normalize and quantize in one kernel | See [[Fused AllReduce and Norm Kernels for TP Inference]] |
| Activation (SwiGLU) | Quantize the gated output for the down projection | cuDNN also documents a [GLU + Hadamard + quant grouped-GEMM fusion](https://docs.nvidia.com/cudnn/operations/Matmul/gemm_fusions/grouped_gemm_glu_hadamard_quant.md) |

Block scales fuse easily because a block lives inside one tile row. Two things do not:

- **The NVFP4 tensor amax.** A one-pass epilogue cannot know the tensor max before writing. Inference sidesteps it with a calibrated static scale: vLLM's October 2026 Qwen3.5 PR fuses "static FP8 or NVFP4 quantization" into the norms and measured 1.36-1.39× for post-norm + NVFP4 on GB300, and a 2.8-6.8% lower time per output token end to end on B300 ([vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509), open as of its last read). Training kernels either take the extra pass or shrink the scale's scope: TE v2.21's "single-pass row and column amax for single and grouped row-scaled NVFP4" computes per-row and per-column amaxes in one read, still ahead of the encode, for its per-token (row-scaled) recipe ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html), [TE PR 3454](https://github.com/NVIDIA/TransformerEngine/pull/3454)). The routes around the pass are in [[NVFP4 Global Scale Without an Extra Pass]].
- **The columnwise copy.** An epilogue tile holds 128 rows, so column blocks of 16 or 32 fit inside it, but the transposed write pattern competes with the main store for bandwidth and registers ([[Register Pressure and Spilling]]).

### What It Costs Per GEMM

Let a quantizer move $b$ bytes per input element at effective bandwidth $BW$, feeding a GEMM with $N$ outputs per input row at rate $F$. Per input element, the quantizer takes $b/BW$ seconds and the GEMM does $2N$ operations, so

$$\text{overhead} = \frac{t_{\text{quant}}}{t_{\text{GEMM}}} = \frac{b \cdot F}{2 \cdot BW \cdot N}$$

In plain words: the quantizer's share shrinks as the layer gets wider and grows as the tensor cores get faster.

**Worked example (B200, forward, $M = 16384$, $K = N = 8192$).** B200 peaks are 9 PFLOPS dense FP4 and 4.5 PFLOPS dense FP8 per GPU (DGX B200's 144 and 72 PFLOPS sparse across 8 GPUs, halved for dense) ([NVIDIA](https://www.nvidia.com/en-us/data-center/dgx-b200/)); take $BW = 6$ TB/s, the best reported quantizer rate ([fal](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)). The GEMM is $2 \cdot 16384 \cdot 8192^2 = 2.2$ TFLOP: 0.244 ms in NVFP4, 0.489 ms in MXFP8.

| Quantizing $X$ ($134$M elements) | $b$ (bytes/elem) | Time | Share of its GEMM |
|---|---|---|---|
| NVFP4 rowwise, amax pass + quantize pass | 2 + 2 + 0.5625 = 4.56 | 0.102 ms | 42% |
| NVFP4 rowwise, amax known (static or single pass) | 2.56 | 0.057 ms | 23% |
| MXFP8 rowwise | 2 + 1.03 = 3.03 | 0.068 ms | 14% |
| MXFP8 rowwise + columnwise from one read | 2 + 2.06 = 4.06 | 0.091 ms | 19% (of the fprop GEMM) |
| Fused into the producer's epilogue | about −1.4 (saves a 2-byte BF16 write, adds 0.56 of FP4) | ≈ 0 | Net saving |

These are bounds from peak rates; real GEMMs run below peak, which lowers the share. The pattern holds: unfused NVFP4 quantization can cost more than a third of the 4-bit GEMM it feeds at this width, twice the relative cost of MXFP8, because the GEMM got twice as fast and the quantizer did not. At $N = 2048$ (an MoE expert's projection), the unfused NVFP4 share would exceed 160%. Weights are cheaper: quantized once per optimizer step and reused across micro-batches, or once offline for inference.

```mermaid
xychart-beta
    title "Unfused NVFP4 quantize (amax + quantize) as % of NVFP4 GEMM, B200 bound"
    x-axis "Layer width N" [2048, 4096, 8192, 16384]
    y-axis "Overhead (%)" 0 --> 180
    bar [167, 84, 42, 21]
```

### AMD CDNA 4: Scales in Registers

CDNA 4 (MI355X) block-scaled MFMAs take E8M0 scales as instruction operands rather than from a separate memory: the LLVM builtin `__builtin_amdgcn_mfma_scale_f32_32x32x64_f8f6f4` takes `scale_a` and `scale_b`, applies them "after the normal dot product and prior to output/accumulation", and selects FP8, FP6 or FP4 per operand ([AMD ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/matrix-cores-cdna/README.html)). With one 32-element block per lane, a GEMM can quantize its own BF16 input in the main loop: an April 2026 MI355X contest kernel loads A to LDS, has each lane compute its block amax with `v_pk_maximum3_f16`, derive the E8M0 scale from the exponent, pack with `v_cvt_scalef32_pk_fp4_bf16`, and feed the MFMA directly, passing B's scales as dwords with the instruction's opsel field picking the byte ([averne, Apr 2026](https://averne.github.io/posts/260415_amd-contest/mm-contest.html)). No swizzled scale tensor is needed for the operand quantized in-loop, but the scheme works only for power-of-two MX scales; NVFP4's tensor amax does not fit it. See [[ROCm and HIP]].

## ***Where It Is Now***
---
*As of December 2026, quantization kernels are a mature but moving part of the low-precision stack: standalone quantizers run near HBM bandwidth, libraries emit swizzled scales directly, and the trend is to fold quantization into whatever op came before.*

- **Standalone speed.** fal's MXFP8 quantizer sustains 6+ TB/s on B200; the steps were splitting K across the grid (about 1.3 to 3.3 TB/s), then single bulk TMA loads per tile past `cp.async`'s 3.4-3.6 TB/s plateau, and writing packed tcgen05 scales directly instead of TE's dense layout plus a repack ([fal, Jan 2026](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)). B200's HBM3e peak is 8 TB/s (64 TB/s across a DGX B200's 8 GPUs, [NVIDIA](https://www.nvidia.com/en-us/data-center/dgx-b200/)).
- **Transformer Engine.** v2.19 (Sep 11, 2026) added NVFP4 stochastic rounding and RHT split quantization on SM120/SM121 ([TE releases](https://github.com/NVIDIA/TransformerEngine/releases)). v2.21 (release notes read Dec 12, 2026) adds a prototype NVFP4 with UE5M3 block scales, NVFP4 RHT on SM120/121, an RMSNorm forward with MXFP8 output and swizzled scales, 128×128-tile grouped MXFP8 requantization, MXFP8 scale swizzling and single-pass row and column amax for row-scaled NVFP4, and a fix for wrong columnwise scales in grouped MXFP8 quantization ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)). CUDA's FP8 header now documents `ue5m3` targets in its saturation rules ([CUDA Math API, FP8](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP8__MISC.html)); the format is in [[Vera Rubin Architecture]].
- **cuDNN.** Standalone NVFP4 quantize and dequantize ops (experimental, SM100+, $M$ divisible by 128 and $K$ by 64) output scales in `F8_128x4` order and are "intentionally separate from GEMM" so one quantized activation can feed several projections ([cuDNN](https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion)); grouped GEMM + quant fusions cover MoE ([cuDNN](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html)).
- **Inference engines.** vLLM and FlashInfer fuse NVFP4 activation quantization into add-RMSNorm and all-reduce + norm paths; the fused kernels use static global scales from calibration ([vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509)). Low-precision attention has its own quantizers; see [[Low-Precision Attention]].
- **Rotations.** For inference, block-wise Hadamard rotations fused into the quantizer let MXFP4 recover accuracy; QuTLASS reports up to 3.6× layer-wise and 2.2× end-to-end over FP16 on B200 with MXFP4/NVFP4 kernels ([QuTLASS paper, ICLR 2026](https://arxiv.org/html/2509.23202v2)).

## ***Trade-offs & Open Problems***
---
*Every way to make the quantizer cheaper either moves work into another kernel, ties the data to one layout or one device, or changes the numerics. The open questions are how to get the NVFP4 tensor scale without a pass and how to avoid storing two copies.*

| Choice | Gain | Cost |
|---|---|---|
| Standalone quantizer | One kernel, reusable output, scales swizzled after communication | Extra BF16 read; 14-42% of the GEMM in the example above |
| Fused into producer epilogue | No BF16 round trip | Epilogue register and bandwidth pressure; tensor amax unknown |
| Static (calibrated) NVFP4 tensor scale | Single pass, fusable | Fixed scale can clip or waste range as activations drift; inference only |
| Two-pass dynamic NVFP4 amax | Exact tensor scale | Extra full read of the tensor |
| Swizzle at quantize time | No repack kernel | Cannot communicate swizzled scales; layout tied to Blackwell's MMA |
| Rowwise + columnwise copies | Correct blocks for all three GEMMs | Twice the quantized memory; "two-copy storage overhead" is listed as future work ([MXFP8 recipes](https://arxiv.org/html/2506.08027v2)) |
| 2D 16×16 weight blocks | One weight quantization serves both directions | Coarser blocks along one axis; activations and gradients cannot use it without hurting accuracy |

Open problems:

- **The tensor amax.** The NVFP4 paper suggests a per-row or per-block global scale to avoid the round trip but does not test it. UE5M3 block scales have five exponent bits against E4M3's four, so they cover far more range on their own; IBM's PTQ study found UE5M3 without a tensor scale matches or beats E4M3 with a dynamic one, while Graphcore's training recipe keeps a tensor scale refreshed every 50 steps ([Fasoli et al.](https://arxiv.org/html/2601.19026v1), [Hu, Luschi, Balanca](https://arxiv.org/pdf/2609.02846)); see [[NVFP4 Global Scale Without an Extra Pass]].
- **Small and ragged GEMMs.** In decode and MoE experts $N$ and $M$ are small, so the overhead formula above makes standalone quantization dominate; grouped fusions help but each producer needs its own variant.
- **Portability.** NVIDIA's swizzled tensor-memory scales and AMD's per-lane register scales need different quantizer outputs, and NVFP4 has no AMD hardware path, so a single quantizer cannot serve both vendors.
- **Determinism.** SR makes outputs depend on the RNG counter; reproducible runs need element-indexed random bits ([[Deterministic and Batch-Invariant Kernels]]).
- **Unmeasured costs.** No public microbenchmark yet isolates the RHT + SR share of a fused NVFP4 wgrad quantizer on Blackwell.

## ***Resources***
---
*Start with TE's MXFP8 and NVFP4 pages for the rules, the cuDNN frontend page for the scale layout, and fal's write-up for how a fast quantizer is actually built.*

**Rules and layouts**
- [Transformer Engine: MXFP8](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/mxfp8/mxfp8.html) and [NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html), NVIDIA.
- [MXFP8 scale factor 128x4 layout](https://nvidia.github.io/cudnn-frontend/mxfp8-scale-factor-128x4-layout/), cuDNN frontend: offsets, padding and reference code.
- [CUTLASS Blackwell SM100 GEMMs](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html): `Sm1xxBlockScaledConfig`, block-scaled kinds, `LinCombBlockScaleFactor` epilogue.
- [CUDA Math API FP4](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP4__MISC.html) and [FP8](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__FP8__MISC.html) conversions.

**Recipes**
- [Pretraining LLMs with NVFP4](https://arxiv.org/html/2509.25149v2), NVIDIA, 2025: 2D weight blocks, RHT, SR, the extra amax pass.
- [Recipes for Pre-training LLMs with MXFP8](https://arxiv.org/html/2506.08027v2), 2025: round-up scales and two copies.
- [UE5M3 recipe](https://arxiv.org/pdf/2609.02846), Hu, Luschi, Balanca, Sep 2026.

**Kernels**
- [Chasing 6+ TB/s: an MXFP8 quantizer on Blackwell](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell), fal, Jan 2026.
- [Accelerating 2K-scale pre-training with TorchAO MXFP8](https://pytorch.org/blog/accelerating-2k-scale-pre-training-up-to-1-28x-with-torchao-mxfp8-and-torchtitan-on-crusoe-b200-cluster/), PyTorch, Sep 2025.
- [cuDNN NVFP4 block scale conversion](https://docs.nvidia.com/cudnn/operations/BlockScaling/nvfp4_block_scale_conversion) and [Grouped GEMM + Quant](https://docs.nvidia.com/deeplearning/cudnn/latest/fe-oss-apis/gemm_fusions/grouped_gemm_quant.html).
- [vLLM PR 64509](https://github.com/vllm-project/vllm/pull/64509): fused norm + static FP8/NVFP4 quant, with GB300 and B300 numbers.
- [Fused MXFP4 quantization and matmul on MI355X](https://averne.github.io/posts/260415_amd-contest/mm-contest.html), Apr 2026, and [AMD's matrix-core guide for CDNA 3 and 4](https://rocm.blogs.amd.com/software-tools-optimization/matrix-cores-cdna/README.html).
- [Bridging the Gap for Microscaling FP4 (QuTLASS)](https://arxiv.org/html/2509.23202v2), ICLR 2026.

## ***Related Notes***
---
*Quantization kernels sit between the formats, the tensor cores that consume them, the fused kernels that produce them and the training recipes that set their rules.*

- [[Low-Precision Formats - FP8, FP4 and MX]] — The formats, scale types and block-scaled MMA this note's kernels feed.
- [[Stochastic Rounding on GPUs]] — The `.rs` converts and which tensors get SR.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — The 16×16 transform on wgrad operands, in depth.
- [[Random Number Generation on GPUs]] — Counter-based bits for SR inside the quantizer.
- [[Tensor Core Accumulation Numerics]] — What happens to the codes after the MMA.
- [[Tensor Cores]] — Block-scaled MMAs and Tensor Memory.
- [[Blackwell Architecture]] — The 128×4 scale layout's home.
- [[Vera Rubin Architecture]] — UE5M3 scales.
- [[TMA and Asynchronous Copies]] — Bulk tile loads in fast quantizers.
- [[Kernel Fusion]] — Folding quantization into producers.
- [[Grouped GEMM and Ragged Batches]] — MoE GEMMs with fused quantized outputs.
- [[Numerics of Normalization and Softmax Kernels]] — Norm kernels that now emit quantized outputs.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — All-reduce, norm and quantize in one kernel.
- [[Shared Memory and Bank Conflicts]] — The transpose pattern behind columnwise quantization.
- [[Memory Coalescing]] — Why rowwise is easy and columnwise is strided.
- [[Parallel Reduction and Scan]] — Block and tensor amax reductions.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffle reductions for block amax.
- [[Register Pressure and Spilling]] — The cost of fusing quantization into epilogues.
- [[Roofline Model and Arithmetic Intensity]] — Why the quantizer is bandwidth-bound.
- [[CUTLASS and CuTe]] — Block-scale-factor epilogues.
- [[Fused Quantization in GEMM Epilogues]] — Writing quantized outputs and swizzled scales from the GEMM accumulator.
- [[cuBLAS and cuDNN]] — Vendor quantize ops and fused GEMMs.
- [[ROCm and HIP]] — CDNA 4 scaled MFMAs.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducible SR.
- [[Quantization]] — Model-side methods (PTQ, QAT, rotations).
- [[Low-Precision Training]] — The recipes these kernels implement.
- [[Low-Precision Attention]] — FP8 and FP4 attention quantizers.
- [[NVFP4 Global Scale Without an Extra Pass]] — Static, delayed, per-row and UE5M3 routes around the tensor amax pass.
- [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] — The same quantizers applied per expert: ragged scale atoms, token padding for wgrad, dispatch in FP8 or NVFP4.
