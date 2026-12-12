---
tags:
  - gpu-programming
  - kernels
  - optimization
  - kernel-fusion
  - epilogue
  - low-precision
  - quantization
  - nvfp4
  - mxfp8
  - cutlass
  - blackwell
aliases:
  - Epilogue Quantization
  - GEMM Output Quantization
  - Block Scale Factor Epilogue
  - LinCombBlockScaleFactor
status: complete
sources:
  - https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/operations.hpp
  - https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp
  - https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_callbacks_tma_warpspecialized.hpp
  - https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm90_callbacks_tma_warpspecialized.hpp
  - https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/detail/sm100_blockscaled_layout.hpp
  - https://github.com/NVIDIA/cutlass/blob/main/examples/72_blackwell_narrow_precision_gemm/72b_blackwell_nvfp4_nvfp4_gemm.cu
  - https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md
  - https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html
  - https://developer.nvidia.com/blog/boosting-matrix-multiplication-speed-and-flexibility-with-nvidia-cublas-12-9
  - https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md
  - https://github.com/flashinfer-ai/flashinfer/pull/5529
  - https://github.com/kekzl/imp/pull/3024
  - https://github.com/sgl-project/sglang/pull/46776
  - https://arxiv.org/html/2610.00053
  - https://arxiv.org/html/2605.19269
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html
  - https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Epilogue Is|What an Epilogue Is]]
    - [[#What the Next GEMM Needs|What the Next GEMM Needs]]
    - [[#The Bytes Saved|The Bytes Saved]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Recipe in CUTLASS|The Recipe in CUTLASS]]
    - [[#Row Scales - Everything in One Thread|Row Scales - Everything in One Thread]]
    - [[#Column Scales - Reducing Across Lanes|Column Scales - Reducing Across Lanes]]
    - [[#Writing Swizzled Scales|Writing Swizzled Scales]]
    - [[#A Block Quantizer in an Epilogue, Line by Line|A Block Quantizer in an Epilogue, Line by Line]]
    - [[#Register and Store Pressure|Register and Store Pressure]]
    - [[#Other Libraries|Other Libraries]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A GEMM whose output feeds another low-precision GEMM can quantize that output itself, in the epilogue, while the values are still in registers. It writes 4-bit or 8-bit codes plus their block scales instead of BF16, and the separate quantize kernel disappears.*

- **What it is.** The epilogue of a [[Tiled Matrix Multiplication (GEMM)|GEMM]] takes the finished accumulator tile, finds the largest magnitude in each 16- or 32-element block, turns it into a block scale, divides the block by that scale, converts to [[Low-Precision Formats - FP8, FP4 and MX|FP4 or FP8]], and stores codes and scales in the exact layout the next block-scaled GEMM reads.
- **Why it pays.** Unfused, the output makes a round trip: write BF16 (2 bytes per element), read it back (2), write codes and scales (0.5625 for NVFP4). Fused, only the last write remains. For a 16384×8192 output that is 537 MB of traffic saved, about 67 µs at B200's 8 TB/s, against a 0.244 ms NVFP4 GEMM at peak.
- **The standard tool.** CUTLASS's `LinCombBlockScaleFactor` family (since CUTLASS 3.8, January 2025) builds this from Epilogue Visitor Tree nodes: block amax, scale, convert, and a store of the scale factors into Blackwell's 128×4 swizzled layout ([CUTLASS source](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp)).
- **What it cannot do alone.** It needs the NVFP4 tensor-wide scale before the epilogue runs ([[NVFP4 Global Scale Without an Extra Pass]]), and in CUTLASS one output gets either row or column scales, not both. cuDNN's grouped GEMM + quant emits both copies from one kernel ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)).
- **Measured (2026).** Removing a standalone SwiGLU + NVFP4 quantize kernel by moving it into the up-projection's epilogue made the GEMM 2.1% slower but cut total kernel time 5.9% on Qwen3-8B prefill ([imp PR 3024](https://github.com/kekzl/imp/pull/3024)). Folding norm, RoPE and the NVFP4 pack into a QKV GEMM epilogue gave 1.35× geomean on B200 over the separate-kernel route ([FlashInfer PR 5529](https://github.com/flashinfer-ai/flashinfer/pull/5529)).

## ***The Problem***
---
*Block-scaled tensor cores made the matmul cheap enough that preparing its inputs became a large share of the time. The cheapest input to prepare is one that was never written in high precision at all.*

On Blackwell a 4-bit GEMM runs about twice as fast as an 8-bit one, but the [[Low-Precision Quantization Kernels - NVFP4 and MXFP8|quantize kernel]] that feeds it is bandwidth-bound and did not get faster. The earlier note's cost model put an unfused dynamic NVFP4 quantize at about 42% of the 4-bit GEMM it feeds for an 8192-wide layer on B200, and over 160% at width 2048.

Most activations that need quantizing are produced by another GEMM, or by a GEMM followed by something small: a bias, an activation, a gate. In a transformer block, the up-projection's output goes through SwiGLU and straight into the down-projection; in an MoE, the expert FC1 output does the same; in training, the backward pass produces gradients that the next GEMM consumes. The producer already holds every output value in registers at the end of its K loop. Writing them out in BF16 only so another kernel can read them back and shrink them is pure waste ([[Kernel Fusion]]).

So the question is not whether to fuse, but what the epilogue must do to produce an output the next GEMM accepts as-is, and what that costs the producer.

## ***Foundations***
---
*Three facts set the shape of the problem: what an epilogue is, what a block-scaled GEMM expects as input, and how many bytes the fusion saves.*

### What an Epilogue Is

A tiled GEMM has two phases ([[CUTLASS and CuTe]]). The **mainloop** streams tiles of $A$ and $B$ through [[Shared Memory and Bank Conflicts|shared memory]] and accumulates $\sum_k A_{mk} B_{kn}$ in FP32. On Blackwell the accumulators sit in tensor memory (TMEM), not registers ([[Blackwell Architecture]], [[Tensor Cores]]). The **epilogue** runs once the K loop ends: epilogue warps load accumulators into registers, apply the output operation ($\alpha \cdot acc + \beta C$, bias, activation), convert, and store, usually through shared memory and a [[TMA and Asynchronous Copies|TMA]] store.

In a [[Warp Specialization|warp-specialized]] [[Persistent Kernels and Stream-K|persistent]] kernel, the epilogue of tile $i$ overlaps the mainloop of tile $i+1$, so extra epilogue work is free until it becomes the longer of the two.

### What the Next GEMM Needs

A block-scaled GEMM reads, for each operand, low-precision codes and one scale per block along K ([[Low-Precision Formats - FP8, FP4 and MX]]):

| Format | Element | Block size | Block scale | Extra scale |
|---|---|---|---|---|
| MXFP8 | E4M3 or E5M2 | 32 | UE8M0 (power of two) | None |
| MXFP4 | E2M1 | 32 | UE8M0 | None |
| NVFP4 | E2M1 | 16 | UE4M3 | FP32 per tensor (or per row) |

Two things follow for a producer:

1. **The block runs along the consumer's K.** If the output $D$ ($M \times N$) is the next GEMM's left operand, its K is $N$, so blocks run along rows: *row scales*. If $D$ is consumed transposed (a weight gradient multiplies $X^\top$ by $dY$), blocks run along columns: *column scales*. Training needs both copies of many tensors ([[MXFP8 and NVFP4 in MoE Grouped GEMMs]]).
2. **The scales must be in the consumer's layout.** Blackwell's tensor cores read scales from a 128-row × 4-scale-column swizzled atom, not a plain matrix ([[#Writing Swizzled Scales|below]]).

### The Bytes Saved

Per output element, with an NVFP4 consumer (0.5 bytes of code plus 1 byte of scale per 16 elements, so 0.5625 bytes):

| Pipeline | Producer writes | Quantizer reads | Quantizer writes | Total |
|---|---|---|---|---|
| GEMM → BF16 → dynamic quantize (amax pass + encode pass) | 2 | 2 + 2 | 0.5625 | 6.5625 |
| GEMM → BF16 → quantize with known tensor scale | 2 | 2 | 0.5625 | 4.5625 |
| Quantize fused in the epilogue | 0.5625 | 0 | 0 | 0.5625 |

$$t_{\text{saved}} = \frac{\Delta b \cdot M \cdot N}{BW}$$

In plain words: the time saved is the bytes no longer moved per element, times the number of output elements, divided by memory bandwidth.

**Worked example (B200).** Output $16384 \times 8192 = 134.2$M elements, known tensor scale, so $\Delta b = 4.5625 - 0.5625 = 4$ bytes. Saved traffic: $4 \times 134.2\text{M} = 537$ MB, or $537 / 8000 = 0.067$ ms at B200's 8 TB/s. The GEMM that produced it with $K = 8192$ is $2 \cdot 16384 \cdot 8192^2 = 2.2$ TFLOP, 0.244 ms at the 9 PFLOPS dense FP4 peak used in [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]]. Measured against the best public standalone quantizer (fal's 6+ TB/s MXFP8 kernel, [fal](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell)), the quantize alone would take $343 / 6000 = 0.057$ ms. Either way, the fusion removes work worth about a quarter of the GEMM. Real GEMMs run below peak, so the share is smaller in practice.

```mermaid
xychart-beta
    title "Bytes moved per output element, NVFP4 consumer"
    x-axis ["Unfused, dynamic", "Unfused, known scale", "Fused epilogue"]
    y-axis "Bytes per element" 0 --> 7
    bar [6.5625, 4.5625, 0.5625]
```

## ***How We Got Here***
---
*Output quantization in the epilogue started as a per-tensor FP8 multiply on Hopper, became block-scale generation on Blackwell, and is now spreading into grouped, gated and multi-op epilogues.*

| Year | Step | What changed |
|---|---|---|
| 2017-2023 | Epilogue fusion of bias, activation and conversion; CUTLASS 3.x Epilogue Visitor Trees | Elementwise work after a GEMM costs no extra kernel ([[Kernel Fusion]]) |
| 2022-2024 | Hopper FP8: `D = scale_d * activation(Z)` with an `amax_d` reduction in the epilogue | Per-tensor FP8 output; the amax feeds TE's **delayed scaling**, which uses past steps' amax so the epilogue knows its scale ahead of time ([CUTLASS SM90 callbacks](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm90_callbacks_tma_warpspecialized.hpp), [TE recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html)) |
| Jan 2025 | CUTLASS 3.8: Blackwell SM100, block-scaled data types, example 72b "NVFP4 inputs with NVFP4 output" | First public epilogue that computes per-block scales from the accumulator tile ([CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md)) |
| Apr 2025 | CUTLASS 3.9: GeForce Blackwell (SM120) NVFP4 output with scale factor generation (example 79b) | Scale generation on consumer Blackwell too ([CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md)) |
| 2025 | cuBLAS 12.9 block scaling: "cuBLAS matmul kernels can compute scaling factors for the D tensor ... when the output is FP4 or FP8" | The black-box library does it too ([NVIDIA blog](https://developer.nvidia.com/blog/boosting-matrix-multiplication-speed-and-flexibility-with-nvidia-cublas-12-9)) |
| 2025-2026 | cuDNN grouped GEMM + quant for MoE FC2 and dFC1, with row and column outputs | Both orientations from one grouped kernel ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)) |
| May 2026 | CODA rewrites whole transformer blocks as "GEMM-epilogue programs" | Epilogues as the main place for non-matmul work ([Guo et al.](https://arxiv.org/html/2605.19269)) |
| Sep-Nov 2026 | Format-aware FP4 pretraining; FlashInfer QKV epilogue; imp SwiGLU + NVFP4 epilogue | Measured gains from epilogue quantization in training and serving |
| Dec 2026 | CUTLASS 4.9: CuTe DSL Epilogue Fusion Configuration with gated activations on one MMA and MXFP8 operands | Gated activation fused before the store, in Python ([CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md)) |

## ***How It Works***
---
*The epilogue computes a block amax, turns it into a scale with the tensor's global scale, divides the block by its rounded scale, converts, and stores codes and scales. Row scales need no cross-thread work; column scales need warp reductions.*

```mermaid
flowchart LR
    subgraph Unfused
        G1["GEMM 1 epilogue<br/>FP32 acc → BF16"] -->|"write 2 B/elem"| H[("HBM: BF16 D")]
        H -->|"read 2 B/elem"| Q["Quantize kernel<br/>amax, scale, encode"]
        Q -->|"write 0.5625 B/elem"| H2[("HBM: FP4 + scales")]
    end
    subgraph Fused
        G2["GEMM 1 epilogue<br/>FP32 acc → block amax → scale → FP4"] -->|"write 0.5625 B/elem"| H3[("HBM: FP4 + scales")]
    end
    H2 --> C["GEMM 2 (block-scaled)"]
    H3 --> C
```

### The Recipe in CUTLASS

CUTLASS's fusion operations name the recipe in the type ([operations.hpp](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/operations.hpp)):

| Operation | Output math before quantizing |
|---|---|
| `LinCombBlockScaleFactor` | $\alpha \cdot acc + \beta C$ |
| `LinCombEltActBlockScaleFactor` | $\text{act}(\alpha \cdot acc + \beta C)$ |
| `LinCombPerRowBiasBlockScaleFactor`, `...PerColBias...` | plus a per-row or per-column bias |
| `LinCombPerRowBiasEltActBlockScaleFactor`, `...PerColBiasEltAct...` | bias, then activation |

Each takes `SFVecSize` (16 or 32, and 64 for column scales), the output element type, the scale element type (`float_ue8m0_t` or `float_ue4m3_t`) and `GmemLayoutTagScalefactor`, which picks row scales (`RowMajor`, the default) or column scales (`ColumnMajor`). The SM100 callbacks map the first to an EVT node `Sm100BlockScaleFactorRowStore` and the second to `Sm100BlockScaleFactorColStore` ([sm100 callbacks](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_callbacks_tma_warpspecialized.hpp)). The SM120 (GeForce Blackwell) path has its own `Sm120BlockScaleFactorRowStore` and `ColStore` nodes.

The math, read from the row-store source and the host reference ([store visitor](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp)):

$$SF_b = Q_{sf}\!\left(\max_{i \in b} |x_i| \cdot \frac{s}{q_{\max}}\right), \qquad \hat{x}_i = \text{cvt}\!\left(x_i \cdot \frac{s}{SF_b}\right)$$

In plain words: $s$ is the "norm constant" passed by pointer (for NVFP4, the tensor-wide encode scale), $q_{\max}$ is the output format's largest value (6 for E2M1, 448 for E4M3), and $Q_{sf}$ rounds to the scale format. The block is then divided by the *rounded* scale, so encode and decode use the same number. The code computes $s / q_{\max}$ once per tile, takes the reciprocal of each scale with a fast approximate reciprocal (for UE8M0 by integer subtraction on the exponent), clamps an infinite multiplier to FP32 max, and converts. The next GEMM decodes with $x \approx \hat{x} \cdot SF_b / s$, folding $1/s$ into its $\alpha$. FlashInfer's fused QKV path does exactly this with `alpha = 1 / (x_global_scale * w_global_scale)` fixed at preparation ([FlashInfer PR 5529](https://github.com/flashinfer-ai/flashinfer/pull/5529)).

**Worked example (NVFP4).** Tensor amax 20, so $s = 448 \cdot 6 / 20 = 134.4$. A block with amax 3.2 gets $3.2 \times 134.4 / 6 = 71.68$, which rounds to 72 in E4M3 (representable neighbors 64, 72, 80). The largest element encodes to $3.2 \times 134.4 / 72 = 5.97 \to 6$ and decodes to $6 \times 72 / 134.4 = 3.21$. A block with amax 3.0 gets $67.2 \to 64$; now its largest element maps to $3.0 \times 134.4 / 64 = 6.3$, which the saturating convert clips to 6, decoding to $2.86$, a 4.8% error on that one value. This follows from rounding the scale to nearest; a quantizer that rounded the scale up would avoid the clip at the cost of a coarser grid.

Two details in CUTLASS's own example 72b are worth knowing: it takes NVFP4 inputs but writes E2M1 output with `float_ue8m0_t` scales per 16 elements, and its norm constant is simply 2 ([72b source](https://github.com/NVIDIA/cutlass/blob/main/examples/72_blackwell_narrow_precision_gemm/72b_blackwell_nvfp4_nvfp4_gemm.cu)). Real NVFP4 output needs `ElementSFD = float_ue4m3_t` and a real tensor scale.

### Row Scales - Everything in One Thread

Blackwell epilogue warps read accumulators from TMEM with a 32-lane, 32-bit pattern in which each thread gets one row of the tile and a run of consecutive columns ([[Blackwell Architecture]]). For row scales that is ideal: a 16-element block is 16 registers of one thread, so the amax is a local loop and no thread talks to another. CUTLASS asserts the epilogue subtile's N width is a power of two and 1, 2, 4 or 8 blocks wide, and that the problem's N is a multiple of the block size ([store visitor](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp)).

### Column Scales - Reducing Across Lanes

For column scales, a block is 16 or 32 *rows* of one column, and those rows live in 16 or 32 different threads. The column-store node reduces across lanes: its comments say "For VS16, t0~t15 would generate an amax, and t16~t31 would generate another one. For VS32, t0~t31 should generate an amax." It uses warp-wide abs-max reductions; for 64-row blocks it also crosses warps through 16 bytes of shared memory and a named barrier ([store visitor](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp), [[Warp Divergence and Warp-Level Primitives]]). The same reduction written with shuffles:

```cuda
float m = fabsf(v);                                  // this lane's value in column n
#pragma unroll
for (int off = 8; off > 0; off >>= 1)                 // xor 8,4,2,1 stays inside each half-warp
    m = fmaxf(m, __shfl_xor_sync(0xffffffffu, m, off));
// lanes 0-15 now hold the amax of rows 0-15, lanes 16-31 of rows 16-31
```

- Line 1: each thread holds one row's value for this column.
- Lines 2-4: four butterfly steps combine values whose lane numbers differ in bits 3, 2, 1, 0. Bit 4 is never touched, so the two halves of the warp stay separate: two 16-row blocks per warp.
- The result is one amax per 16 rows, already in every lane that needs it to encode.

A CUTLASS GEMM writes one output $D$, so it produces one orientation. A training step that needs both the rowwise copy (next fprop or dgrad) and the columnwise copy (wgrad) either runs a second quantizer over BF16 or uses a kernel built for two outputs, like cuDNN's grouped GEMM + quant, which returns `D`, `D_col`, `SFD_row` and `SFD_col` ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)).

### Writing Swizzled Scales

Blackwell block-scaled GEMMs read scales in a fixed atom of 128 rows × 4 scale columns, 512 bytes. CUTLASS defines it as `Layout<Shape<Shape<_32,_4>, Shape<SFVecSize,_4>>, Stride<Stride<_16,_4>, Stride<_0,_1>>>` ([layout header](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/detail/sm100_blockscaled_layout.hpp)):

$$\text{offset}(r, c) = 16 \cdot (r \bmod 32) + 4 \cdot \lfloor r / 32 \rfloor + c, \qquad 0 \le r < 128,\ 0 \le c < 4$$

In plain words: inside each 512-byte atom, rows 0, 32, 64 and 96 sit next to each other, then rows 1, 33, 65, 97, and so on; each row contributes 4 adjacent scale bytes. The stride-0 inner mode says all `SFVecSize` elements of a block share one scale.

**Worked example.** Row 70, scale column 2: $16 \cdot (70 \bmod 32) + 4 \cdot 2 + 2 = 16 \cdot 6 + 8 + 2 = 106$. The epilogue thread that owns row 70 writes its scale to byte 106 of its atom. Because each thread owns one row, a thread's scales for 4 consecutive blocks are 4 adjacent bytes, and CUTLASS packs up to 4 scales into one vector store. The cost is padding: $M$ rounds up to a multiple of 128 and the scale columns to a multiple of 4, which cuDNN's shapes show as `(32, 4, ceil(M/128), 4, ceil(ceil(N/sf_vec)/4))` ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)).

### A Block Quantizer in an Epilogue, Line by Line

A sketch of the per-thread step for row scales with NVFP4 output (untested; production kernels use CUTLASS's nodes):

```cuda
#include <cuda_fp4.h>
#include <cuda_fp8.h>
__device__ void quant_block16(const float acc[16], float alpha, float s,
                              __nv_fp4x2_storage_t out[8], __nv_fp8_storage_t* sf_out) {
  float v[16], amax = 0.f;
  #pragma unroll
  for (int i = 0; i < 16; ++i) { v[i] = alpha * acc[i]; amax = fmaxf(amax, fabsf(v[i])); }
  __nv_fp8_e4m3 sf(amax * s * (1.f / 6.f));                 // block scale, rounded to E4M3
  float enc = fminf(s / float(sf), 3.4e38f);                // multiplier from the rounded scale
  #pragma unroll
  for (int i = 0; i < 8; ++i)
    out[i] = __nv_cvt_float2_to_fp4x2(make_float2(v[2*i] * enc, v[2*i+1] * enc),
                                      __NV_E2M1, cudaRoundNearest);
  *sf_out = sf.__x;                                         // goes to the swizzled offset
}
```

- Lines 3-4: `acc` is this thread's 16 consecutive FP32 accumulators from one row; `s` is the tensor encode scale (the norm constant); `out` and `sf_out` receive 8 bytes of packed codes and 1 scale byte.
- Lines 5-7: apply the output op (here only $\alpha$) and track the block's largest magnitude in the same loop.
- Line 8: the scale maps the block max to 6, the E2M1 maximum, after the tensor scale; the constructor rounds it to E4M3.
- Line 9: divide by the rounded scale, not the exact one, so decoding is consistent. An all-zero block gives scale 0 and an infinite multiplier, which the clamp turns into FP32 max; zeros still encode as zero.
- Lines 10-13: pack pairs of values into 4-bit E2M1 codes, rounding to nearest and saturating at ±6.
- Line 14: one scale byte per 16 elements, written at the offset from the previous section.

Stochastic rounding for gradient outputs would replace the convert with the `.rs` form and a random word per four values ([[Stochastic Rounding on GPUs]]).

### Register and Store Pressure

The fused epilogue holds more live values than a BF16 one: the FP32 subtile, per-block amaxes, scales, packed codes and the scale-tile coordinates and predicates. CUTLASS keeps it small by working on one epilogue subtile at a time, and its 4.9 release shortened accumulator live ranges in the no-shared-memory SM100 epilogue by computing predicates next to their copies ([CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md)). As an illustration, a 64-column subtile of FP32 is 64 registers per thread, plus 4 scales, plus 8 registers of packed FP4: the codes are small, but the FP32 inputs dominate. If the epilogue spills ([[Register Pressure and Spilling]]), the saving can vanish.

The store side is two streams instead of one: dense codes through shared memory and TMA, and small scattered scale writes straight to global memory with up to 4-byte vector stores in CUTLASS's row node. Scale bytes are 1/32 of the BF16 bytes they replace, so bandwidth is not the issue; transaction count and the extra address math are.

The measured price is small. In imp's Qwen3-8B NVFP4 prefill (pp4096), moving SwiGLU + NVFP4 quantize into the up-projection epilogue raised the GEMM kernel's time from 101.03 ms to 103.16 ms (+2.1%) and removed a 13.31 ms quantize kernel; total kernel time fell from 187.46 to 176.41 ms, and prefill throughput rose 6.68% (5.53% at pp8192), with byte-identical packed codes and scales against the unfused path ([imp PR 3024](https://github.com/kekzl/imp/pull/3024), a single-developer engine, GPU not stated).

### Other Libraries

| Library | What it emits | Notes |
|---|---|---|
| CUTLASS C++ (SM100, SM120) | Codes + row or column scales; optional bias, activation | EVT nodes above; grouped/ptr-array variants index scales and norm constant per group |
| CUTLASS SM90 | FP8 with per-tensor `scale_d`, `amax_d`, optional FP8 aux output with its own amax | The delayed-scaling building block |
| cuBLAS 12.9+ | FP4 or FP8 D with computed block scales; second-level scale for FP4 | "removes the need to estimate the scaling factor or make additional passes" ([NVIDIA](https://developer.nvidia.com/blog/boosting-matrix-multiplication-speed-and-flexibility-with-nvidia-cublas-12-9)) |
| cuDNN grouped GEMM + quant (SM100+) | Per-row gated output, row and column quantized copies, `SFD_row`, `SFD_col`; amax only for BF16/FP16 outputs | Experimental; FP8 or FP4 output from MXFP8 inputs; SFD formula `norm_const · amax / q_max` ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)) |
| FlashInfer (PR 5529) | QKV GEMM epilogue applies Q/K RMSNorm, RoPE and the E2M1 + swizzled E4M3 pack from TMEM | Static scales fixed at preparation |

Fusing into a *standalone* follow-up kernel is the other route. SGLang's open PR 46776 fuses SwiGLU, FP8 quantization and scale layout into one separate kernel after DeepGEMM: 2.8-3.1× at the operator level on H200 but about 2% end to end ([SGLang PR 46776](https://github.com/sgl-project/sglang/pull/46776)). That still pays the BF16 round trip the epilogue route removes. Static-scale quantize fused into norms and all-reduces is covered in [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] and [[Fused AllReduce and Norm Kernels for TP Inference]].

## ***Where It Is Now***
---
*As of December 2026, epilogue quantization is standard in libraries and inference engines with static scales, and spreading in training through grouped MoE kernels and custom recipes. The dynamic NVFP4 tensor scale and the dual-orientation copy are what keep the standalone quantizer alive.*

- **Libraries.** CUTLASS ships six `...BlockScaleFactor` epilogue operations, backed by row- and column-scale store nodes for both SM100 and SM120; CUTLASS 4.9 (Dec 1, 2026) added CuTe DSL Epilogue Fusion Configuration with SwiGLU, GeGLU and ReGLU computed from an N-interleaved split of one accumulator, MXFP8 block-scaled operands and Rubin (SM107) variants ([CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md)). cuBLAS computes D scales for FP4 and FP8 output. cuDNN's dense grouped GEMM + quant is marked legacy in favor of a "unified" grouped GEMM + quant API ([cuDNN](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md)).
- **Inference.** Serving uses calibrated static global scales, which is what makes one-pass epilogue quantization possible. FlashInfer's MiniMax-H3 QKV path measured 1.346× geomean on B200 and 1.294× on B300 over the segmented route, bitwise-equal outputs, with the PR still under review when read ([FlashInfer PR 5529](https://github.com/flashinfer-ai/flashinfer/pull/5529)).
- **Training.** The September 2026 "Format-Aware Fusion for Fast FP4 Pretraining" study has each producer finish the scale for its outputs and emit the layouts its consumer needs; its CTA-local NVFP4 route uses per-row-tile and per-column-tile FP32 factors that are constant along K and applied in the consumer's epilogue. Its fastest route ran 37.9K tokens/s/GPU vs 27.6K for TE-native NVFP4 and 18.8K for BF16 on Llama-3 8B, though its MXFP4 route's final loss was 2.11% above BF16 vs 1.34% for TE ([Hu, 2026](https://arxiv.org/html/2610.00053)). Transformer Engine's per-token NVFP4 still applies row scales after cuBLAS in a separate op ([[NVFP4 Global Scale Without an Extra Pass]]).
- **MoE.** Grouped GEMMs quantize FC1 and FC2 outputs with per-expert scales in the epilogue ([[MXFP8 and NVFP4 in MoE Grouped GEMMs]], [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).

## ***Trade-offs & Open Problems***
---
*The fusion is close to free when the scale is known and one orientation is needed. It gets hard when the scale depends on the whole output, when two layouts are needed, or when kernel count explodes.*

| Issue | Why it bites | What people do |
|---|---|---|
| Tensor-wide NVFP4 scale | The epilogue of one tile cannot see the other tiles' max | Static or delayed scales, per-row or CTA-local scales, UE5M3 block scales ([[NVFP4 Global Scale Without an Extra Pass]]) |
| One orientation per output | Wgrad needs columnwise blocks; CUTLASS's node writes one | Two-output kernels (cuDNN), a separate columnwise quantizer, or producers that emit both layouts (Format-Aware Fusion) |
| Columnwise reduction | Cross-lane shuffles, and barriers for 64-row blocks | Use 16- or 32-row blocks inside a warp |
| Epilogue becomes the critical path | Extra ALU and stores lengthen the epilogue; free only while hidden behind the next tile's mainloop | Persistent ping-pong schedules; measured +2.1% GEMM time in imp |
| Split-K and Stream-K | Partial sums cannot be quantized; only the tile that finishes the reduction can compute block amaxes (inference from the math, not a documented rule) | Quantize in the fixup tile ([[Persistent Kernels and Stream-K]]) |
| Layout coupling | Scales must match the consumer's 128×4 swizzle and padding; a layout change breaks the pair | Libraries own both sides; FlashInfer fixes the pair at preparation |
| Scale rounding | Rounding a scale down clips the block max to 6 (up to about 6% error on that value) | Round-up scales, UE5M3 scales, or accept it |
| Kernel explosion | Every activation × format × orientation × architecture is a new kernel; CUTLASS already builds "tens of thousands" | DSL code generation (CuTe DSL EFC, Triton), autotuning ([[GEMM Autotuning and Kernel Selection]]) |
| Testing | Fused and unfused must agree bit for bit | Byte-equality tests on codes and scales (imp, FlashInfer) ([[Correctness Checking for Generated Kernels]]) |

Open problems: a dynamic per-tensor NVFP4 scale without a second pass; cheap dual-orientation output for training; whether Rubin's UE5M3 scales let epilogues drop the tensor scale entirely ([[Vera Rubin Architecture]]); and fusing the [[Random Hadamard Transforms in Low-Precision Training Kernels|Hadamard transform]] that wgrad operands need before their amax.

## ***Resources***
---
*Start with CUTLASS's store visitor source for the exact math, then cuDNN's grouped GEMM + quant for the two-output case, then the measured PRs.*

- [CUTLASS `sm100_visitor_store_tma_warpspecialized.hpp`](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm100_visitor_store_tma_warpspecialized.hpp): `Sm100BlockScaleFactorRowStore` and `ColStore`, amax, scale and quantize code.
- [CUTLASS `operations.hpp`](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/operations.hpp): the `...BlockScaleFactor` fusion operations.
- [CUTLASS `sm100_blockscaled_layout.hpp`](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/detail/sm100_blockscaled_layout.hpp): the 128×4 scale atom and `Sm1xxBlockScaledOutputConfig`.
- [CUTLASS example 72b](https://github.com/NVIDIA/cutlass/blob/main/examples/72_blackwell_narrow_precision_gemm/72b_blackwell_nvfp4_nvfp4_gemm.cu) and [Blackwell SM100 GEMMs docs](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/blackwell_functionality.html): building an FP4-output kernel.
- [CUTLASS SM90 callbacks](https://github.com/NVIDIA/cutlass/blob/main/include/cutlass/epilogue/fusion/sm90_callbacks_tma_warpspecialized.hpp): Hopper FP8 scaled output with amax.
- [CUTLASS CHANGELOG](https://github.com/NVIDIA/cutlass/blob/main/CHANGELOG.md): 3.8, 3.9 and 4.9 entries.
- [cuDNN Grouped GEMM + Quant](https://docs.nvidia.com/cudnn/latest/operations/Matmul/gemm_fusions/grouped_gemm_quant.md): two-orientation quantized outputs and scale shapes.
- [NVIDIA, cuBLAS 12.9](https://developer.nvidia.com/blog/boosting-matrix-multiplication-speed-and-flexibility-with-nvidia-cublas-12-9): computed D scales.
- [FlashInfer PR 5529](https://github.com/flashinfer-ai/flashinfer/pull/5529), [imp PR 3024](https://github.com/kekzl/imp/pull/3024), [SGLang PR 46776](https://github.com/sgl-project/sglang/pull/46776): measured fusions.
- [Hu, Format-Aware Fusion for Fast FP4 Pretraining (2026)](https://arxiv.org/html/2610.00053) and [Guo et al., CODA (2026)](https://arxiv.org/html/2605.19269).
- [TE recipe API](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/api/c/recipe.html): delayed scaling. [fal, 6+ TB/s MXFP8 quantizer](https://blog.fal.ai/chasing-6-tb-s-an-mxfp8-quantizer-on-blackwell): the standalone baseline.

## ***Related Notes***
---
*The formats, the standalone quantizers this replaces, the scale problem it inherits, and the library machinery it runs on.*

- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The standalone quantizer and its cost model.
- [[NVFP4 Global Scale Without an Extra Pass]] — The tensor scale the epilogue must know in advance.
- [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] — Grouped epilogues with per-expert scales.
- [[Low-Precision Formats - FP8, FP4 and MX]] — E2M1, E4M3, UE8M0 and block sizes.
- [[CUTLASS and CuTe]] — Epilogue Visitor Trees and the SM100 epilogue.
- [[Kernel Fusion]] — The general case.
- [[Tiled Matrix Multiplication (GEMM)]] — Mainloop and epilogue.
- [[Blackwell Architecture]] — TMEM and block-scaled tensor cores.
- [[Tensor Cores]] — How the next GEMM reads codes and scales.
- [[Register Pressure and Spilling]] — The epilogue's register budget.
- [[Warp Specialization]] — Overlapping the epilogue with the next tile.
- [[Persistent Kernels and Stream-K]] — Where split reductions meet quantization.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles for column amaxes.
- [[TMA and Asynchronous Copies]] — Storing the codes.
- [[Stochastic Rounding on GPUs]] — Rounding gradient outputs.
- [[Tensor Core Accumulation Numerics]] — What the FP32 accumulator holds before quantizing.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — Quantize fused into collectives and norms.
- [[Numerics of Normalization and Softmax Kernels]] — Quantize fused into norms.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — MoE pipelines that use quantized epilogues.
- [[cuBLAS and cuDNN]] — Library epilogues with computed scales.
- [[GEMM Autotuning and Kernel Selection]] — Choosing among the many fused variants.
- [[Correctness Checking for Generated Kernels]] — Bitwise tests for fused paths.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — A transform that must precede the amax.
- [[Quantization]] — The AI & ML view of quantization.
