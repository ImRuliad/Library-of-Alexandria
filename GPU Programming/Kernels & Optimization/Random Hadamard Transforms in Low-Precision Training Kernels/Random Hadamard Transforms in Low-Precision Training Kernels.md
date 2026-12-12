---
tags:
  - gpu-programming
  - kernels
  - optimization
  - low-precision
  - quantization
  - nvfp4
  - mxfp4
  - hadamard
  - training
  - blackwell
  - transformer-engine
aliases:
  - RHT
  - Random Hadamard Transform
  - Randomized Hadamard Transform
  - Hadamard Rotation in Training
status: complete
sources:
  - https://arxiv.org/html/2509.25149v2
  - https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html
  - https://github.com/NVIDIA/TransformerEngine/tree/main/transformer_engine/common/hadamard_transform
  - https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/tensor/nvfp4_tensor.py
  - https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html
  - https://github.com/NVIDIA/TransformerEngine/releases
  - https://github.com/NVIDIA/TransformerEngine/issues/3967
  - https://arxiv.org/html/2502.20586v3
  - https://arxiv.org/html/2601.22813
  - https://arxiv.org/pdf/2609.02846
  - https://arxiv.org/html/2605.09825v4
  - https://arxiv.org/html/2509.23202v2
  - https://pytorch.org/blog/hadacore/
  - https://arxiv.org/abs/2412.08832
  - https://developer.nvidia.com/blog/train-models-faster-with-jax-and-maxtext-using-nvfp4-on-nvidia-blackwell/
  - https://arxiv.org/abs/2402.04396
  - https://www.cs.princeton.edu/~chazelle/pubs/stoc06.pdf
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Hadamard Matrices|Hadamard Matrices]]
    - [[#Why the Rotation Cancels Inside the GEMM|Why the Rotation Cancels Inside the GEMM]]
    - [[#What Spreading an Outlier Buys|What Spreading an Outlier Buys]]
    - [[#The Variance Argument|The Variance Argument]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where It Sits in a Training Step|Where It Sits in a Training Step]]
    - [[#Signs - A Fixed Mask, Not a Seed|Signs - A Fixed Mask, Not a Seed]]
    - [[#Building H16 in Registers|Building H16 in Registers]]
    - [[#Kernel 1 - The Post-RHT Amax|Kernel 1 - The Post-RHT Amax]]
    - [[#Kernel 2 - RHT, Quantize and Round in One Pass|Kernel 2 - RHT, Quantize and Round in One Pass]]
    - [[#Tensor Cores or a Butterfly|Tensor Cores or a Butterfly]]
    - [[#What It Costs|What It Costs]]
    - [[#Choosing the Size and the Signs|Choosing the Size and the Signs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A random Hadamard transform (RHT) multiplies each small block of a tensor by a fixed ±1 orthogonal matrix before 4-bit quantization, so one large value is spread over the whole block. Both operands of a GEMM get the same matrix, so it cancels in the product. In NVFP4 training it is applied only to the two operands of the weight-gradient GEMM, and the debate in late 2026 is whether it is worth its cost at all.*

- **What it does.** Each run of 16 values along the GEMM's reduction dimension is multiplied by $T = \tfrac{1}{4}\,\mathrm{diag}(s)\,H_{16}$, where $H_{16}$ is the 16×16 Sylvester Hadamard matrix and $s$ a vector of ±1 signs. $T T^\top = I$, so $(A T)(B T)^\top = A B^\top$ exactly before quantization ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), App. C).
- **Where.** NVIDIA's NVFP4 recipe rotates the columnwise copies of activations $X$ and output gradients $dY$, the inputs of the wgrad GEMM, and nothing else. Rotating fprop or dgrad inputs "degrades model quality" in NVIDIA's runs ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)).
- **How Transformer Engine (TE) does it.** The 16 signs are a constant written in the source, packed into a 16-bit mask; kernels build $H_{16}$ in registers from `popc(row & col)`. One kernel applies the RHT on tensor cores and takes the tensor amax of the result; a second, on Blackwell, loads tiles with TMA, multiplies them by $H_{16}$ with `tcgen05` MMA into tensor memory, and quantizes to FP4 with optional stochastic rounding in the epilogue ([TE source](https://github.com/NVIDIA/TransformerEngine/tree/main/transformer_engine/common/hadamard_transform), read at commit `92daed2`, Dec 11, 2026).
- **Cost.** The math is tiny: 16 multiply-adds per element, about 12.5 FLOP per byte moved, far below B200's ~281 FLOP/byte ridge. What costs time is that the rotated tensor's amax is not the producer's amax, so the extra amax pass cannot simply be folded into the previous kernel. A TE issue titled "the separate Hadamard-amax pass costs about 3% of a dense training step" asks for that fusion ([TE #3967](https://github.com/NVIDIA/TransformerEngine/issues/3967), title only).
- **Late 2026.** TE still enables RHT by default for NVFP4; MaxText recommends trying `te_nvfp4_no_rht` first; Graphcore's UE5M3 recipe drops it; AMD's MI355X MXFP4 study found *random* Hadamard signs failed to converge where a *fixed* Hadamard rotation worked; Quartet II rotates 128-value chunks with seeded rotations and corrects bias through the scales.

## ***The Problem***
---
*A 4-bit block format has one scale per 16 or 32 values, set by the block's largest magnitude. One outlier in a block makes the scale large and pushes every small value in that block to zero or to a coarse grid point.*

NVFP4 stores each value as E2M1 (magnitudes 0, 0.5, 1, 1.5, 2, 3, 4, 6) with one E4M3 scale per 16 values and an FP32 scale per tensor ([[Low-Precision Formats - FP8, FP4 and MX]]). The block scale maps the block's amax to 6. If a block holds one value of 8 and fifteen values near 0.2, the scale is $8/6 \approx 1.33$, the smallest nonzero code is $0.5 \times 1.33 = 0.67$, and the fifteen small values round to 0 with round-to-nearest. Their information is gone.

In the weight-gradient GEMM, $dW = dY^\top X$ sums over tokens, so the 16-element quantization blocks run along the token dimension ([[MXFP8 and NVFP4 in MoE Grouped GEMMs]], [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]]). A few tokens with very large activations or gradients are common, and each one sets the scale for its 15 neighbors. With stochastic rounding (SR) the small values are not lost on average, but their variance grows with the block's amax ([[Stochastic Rounding on GPUs]]). NVIDIA's 12B NVFP4 run saw loss worsen "after removing transformations from Wgrad" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), Sec. 4.2).

The fix has to keep the GEMM a plain block-scaled GEMM that tensor cores already run, add little memory traffic to a quantizer that is already bandwidth-bound, and stay exact in exact arithmetic. An orthogonal rotation applied to both operands meets all three.

## ***Foundations***
---
*Four pieces: what a Hadamard matrix is, why rotating both operands leaves the product unchanged, what spreading does to a block, and the theory for why it shrinks the variance of stochastic rounding.*

### Hadamard Matrices

A Hadamard matrix has entries ±1 and orthogonal rows. The Sylvester construction doubles the size each step:

$$H_1 = [1], \qquad H_{2n} = \begin{bmatrix} H_n & H_n \\ H_n & -H_n \end{bmatrix}, \qquad H_{d}[r][c] = (-1)^{\operatorname{popcount}(r \,\&\, c)}$$

In plain words: entry $(r, c)$ is $-1$ exactly when the binary forms of $r$ and $c$ share an odd number of 1 bits. Divided by $\sqrt{d}$, the matrix is orthogonal: it rotates (and reflects) vectors without changing their length. The NVFP4 paper writes the same thing recursively as $H_d = \tfrac{1}{\sqrt{2}} H_2 \otimes H_{d/2}$ ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), App. C).

The *random* Hadamard transform puts a diagonal ±1 sign matrix in front: $T = \tfrac{1}{\sqrt d}\, S\, H_d$. Without signs, a vector that happens to line up with one Hadamard row (for example a constant block) would be mapped to a single spike, the opposite of what is wanted. Random signs make that alignment unlikely for any fixed input. The idea comes from randomized linear algebra, where the "fast Johnson-Lindenstrauss transform" uses a randomized Hadamard step to spread vectors before sampling ([Ailon and Chazelle, STOC 2006](https://www.cs.princeton.edu/~chazelle/pubs/stoc06.pdf)).

A Hadamard transform of size $d$ can be done with $d \log_2 d$ additions (the fast Walsh-Hadamard butterfly) or as a dense $d \times d$ matrix multiply with $d^2$ multiply-adds. For $d = 16$ that is 64 additions versus 256 multiply-adds per 16 values. On GPUs the dense form often wins because tensor cores do it (see [[#Tensor Cores or a Butterfly|below]]).

### Why the Rotation Cancels Inside the GEMM

For the weight gradient, $dW = dY^\top X$ with $dY$ of shape $M \times N$ and $X$ of shape $M \times K$, where $M$ is the number of tokens. The sum runs over $M$. Let $\mathbf{T}$ be block-diagonal with copies of $T$ on the diagonal, one per 16 tokens. Then

$$(\mathbf{T}^\top dY)^\top (\mathbf{T}^\top X) = dY^\top \mathbf{T}\mathbf{T}^\top X = dY^\top X$$

In plain words: rotate every 16-token slice of both operands by the same $T$, and the rotations meet inside the sum and undo each other. The GEMM needs no inverse transform and no change. This only works along the reduction dimension, and only if both operands get the *same* matrix. That is also why the transform is not applied to weights: the forward GEMM reduces over a different dimension of $W$ than dgrad does, so a rotated weight would need two different rotated copies, and TE's NVFP4 recipe instead shares one 16×16 2D-quantized weight between both passes ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), Sec. 4.3; [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]]).

The cancellation is exact only before quantization. After it, the GEMM sees $Q(\mathbf{T}^\top dY)^\top Q(\mathbf{T}^\top X)$, and the rotation changes *which* errors quantization makes, not whether it makes them.

### What Spreading an Outlier Buys

A 4-element example with $H_4$ (scale $\tfrac12$, no signs) shows the mechanics:

$$x = [8,\ 0.5,\ 0.5,\ 0.5] \quad\longrightarrow\quad \tfrac12 H_4 x = [4.75,\ 3.75,\ 3.75,\ 3.75]$$

| | Before | After |
|---|---|---|
| Largest magnitude | 8 | 4.75 |
| Root mean square | $\sqrt{64.75/4} = 4.02$ | 4.02 (unchanged: rotation keeps length) |
| Max / RMS | 1.99 | 1.18 |
| E2M1 scale ($\text{amax}/6$, scale rounding ignored) | 1.33 | 0.79 |

The rotation flattened the block: the same energy, a much lower peak. That is the whole effect. Whether it lowers the error depends on the grid. E2M1 is dense near zero and coarse near 6 (spacing 2 between 4 and 6), so after rotation all four values land in the coarse part of the grid. Round-to-nearest maps $3.75/0.79 = 4.74$ to 4, an error of 0.58 on each of three values, while before rotation the three 0.5s mapped to 0.375 → 0.5 code → 0.67, an error of 0.17 each.

So for a single block with round-to-nearest, rotation can make things *worse*. The QuTLASS / MR-GPTQ paper proves this in general: modeling raw values as Laplace and rotated ones as Gaussian, Hadamard rotation is predicted to "hurt NVFP4 accuracy when coupled with standard Round-to-Nearest" at group size 16 and to help as groups grow, which is why it suits MXFP4 (group 32) better ([Egiazarian et al.](https://arxiv.org/html/2509.23202v2), Sec. 3).

A toy NumPy check for this note agrees. With NVFP4-style 16-value blocks (E4M3 block scale, no tensor scale), relative squared error per element, 512k values each:

| Data | RTN, no RHT | RTN, RHT 16 | RTN, RHT 128 | SR, no RHT | SR, RHT 16 |
|---|---|---|---|---|---|
| Gaussian | 0.0091 | 0.0090 | 0.0090 | 0.0189 | 0.0189 |
| Student-t, 3 d.o.f. | 0.0082 | 0.0096 | 0.0093 | 0.0178 | 0.0198 |
| Gaussian + one channel ×20 per 128 | 0.0083 | 0.0123 | 0.0101 | 0.0198 | 0.0235 |

The benefit reported for training is therefore not a lower per-element error at one step. It is about the tails and the variance of the gradient estimate over many steps, which is what the next section and the published training runs measure.

### The Variance Argument

Tseng, Yu and Park's MXFP4 training paper is the cleanest statement. With stochastic rounding, each quantized dot product is unbiased, and its variance without rotation is bounded by

$$\operatorname{Var} = O\!\left(b \cdot \Delta^4 \cdot \lVert A\rVert_\infty \lVert B\rVert_\infty\right)$$

and with an RHT on both operands by

$$\operatorname{Var} = O\!\left(\Delta^4 \cdot \lVert A\rVert \, \lVert B\rVert \cdot \log(2b/\epsilon)\right) \text{ with probability} \ge (1-\epsilon)^2$$

([Tseng et al., AISTATS 2025](https://arxiv.org/html/2502.20586v3), Theorem 3.2 and after). In plain words: $b$ is the block size and $\Delta$ the largest gap between neighboring FP4 values. Without rotation, the variance grows linearly with block size and is driven by the single largest entry ($\lVert\cdot\rVert_\infty$). With rotation, it grows only with the logarithm of block size and depends on the overall length of the vectors ($\lVert\cdot\rVert$, the L2 norm) instead. The key tool is a tail bound: after $HS$, each coordinate of a vector is small with high probability, $P(|e_i H S x| \ge a) \le 2\exp(-a^2 k / 2\lVert x\rVert^2)$.

That is the case for RHT *with* SR: the rotation turns a worst case set by one outlier into a typical case set by the average size. It says nothing in favor of rotation with round-to-nearest, which matches the toy table.

## ***How We Got Here***
---
*Random rotations came from randomized linear algebra into LLM weight quantization, then into low-precision attention and inference, and in 2025 into 4-bit training, where they are now being questioned.*

| Year | Step | What changed |
|---|---|---|
| 2006 | Fast Johnson-Lindenstrauss transform ([Ailon and Chazelle](https://www.cs.princeton.edu/~chazelle/pubs/stoc06.pdf)) | Randomized Hadamard as a cheap way to spread a vector's mass evenly |
| Feb 2024 | QuIP#: "Hadamard incoherence" for 2-bit weight quantization ([Tseng et al.](https://arxiv.org/abs/2402.04396)) | RHT replaces dense random orthogonal matrices in LLM quantization |
| 2024 | QuaRot rotates activations and the KV cache to 4 bits; FlashAttention-3 FP8 multiplies $Q$ and $K$ by a random-sign Hadamard ("incoherent processing") | Rotations in inference and attention ([[Quantization]], [[Low-Precision Attention]]) |
| Dec 2024 | HadaCore: Hadamard transform on FP16 tensor cores with `mma.m16n8k16`, 1.1-1.4× over Dao AI Lab's fast Hadamard kernel on A100 ([PyTorch](https://pytorch.org/blog/hadacore/)) | 16×16 chunks as tensor-core MMAs |
| Feb 2025 | Training LLMs with MXFP4: RHT ($g = 64$) + SR on both backward GEMMs; 1.3B model at 210B tokens matches BF16 loss ([Tseng et al.](https://arxiv.org/html/2502.20586v3)) | RHT enters training, justified by the variance bound |
| Sep 2025 | NVIDIA's NVFP4 pretraining recipe: 16×16 RHT on wgrad inputs only, one fixed sign vector for the whole run, 12B model on 10T tokens ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)) | The recipe TE ships |
| Sep 2025 | MR-GPTQ / QuTLASS: rotations help MXFP4 but hurt NVFP4 with RTN at group 16 ([Egiazarian et al.](https://arxiv.org/html/2509.23202v2)) | A theory for when rotation helps |
| Jan 2026 | Quartet II's MS-EDEN: RHT over 128-value chunks, RTN, then SR on the *scales* to stay unbiased ([Panferov et al.](https://arxiv.org/html/2601.22813)) | Rotation without element-wise SR |
| May 2026 | AMD + Penn State, MXFP4 on MI355X: random H16 and SR fail to converge with FP4 wgrad; deterministic H16/H32 converge ([Cim et al.](https://arxiv.org/html/2605.09825v4)) | Randomness itself questioned |
| Jun 2026 | NVIDIA's MaxText NVFP4 post lists `te_nvfp4` (with RHT) as the fallback "when the convergence under te_nvfp4_no_rht is not satisfactory" ([NVIDIA blog](https://developer.nvidia.com/blog/train-models-faster-with-jax-and-maxtext-using-nvfp4-on-nvidia-blackwell/)) | RHT becomes opt-in in a vendor framework |
| Sep 2026 | Graphcore's UE5M3 recipe omits RHT; TE 2.19 adds NVFP4 SR and "RHT split quantization" on SM120/SM121 ([Hu, Luschi and Balanca](https://arxiv.org/pdf/2609.02846), [TE releases](https://github.com/NVIDIA/TransformerEngine/releases)) | Simpler recipes on one side, wider hardware support on the other |
| Dec 2026 | TE 2.21: "Added NVFP4 Random Hadamard Transform support on SM120 and SM121 GPUs"; a fix for shared-memory reuse races in Hadamard-fusion kernels ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)) | Consumer and workstation Blackwell get the full path |

## ***How It Works***
---
*Transformer Engine's implementation is the reference: a hard-coded sign mask, a Hadamard matrix built from bit tricks, one tensor-core kernel for the rotated amax and one Blackwell kernel that rotates, scales, rounds and stores in a single pass.*

### Where It Sits in a Training Step

```mermaid
flowchart LR
    X["X (BF16)"] --> XR["rowwise copy<br/>1x16 along K<br/>no RHT"]
    X --> XC["columnwise copy<br/>16 along tokens<br/>RHT"]
    DY["dY (BF16)"] --> DR["rowwise copy<br/>no RHT, SR"]
    DY --> DC["columnwise copy<br/>16 along tokens<br/>RHT + SR"]
    W["W (BF16)"] --> WQ["16x16 2D blocks<br/>no RHT"]
    XR --> F["Fprop Y = X W^T"]
    WQ --> F
    DR --> D["Dgrad dX = dY W"]
    WQ --> D
    XC --> G["Wgrad dW = dY^T X"]
    DC --> G
```

TE's guide states that "RHT is applied to columnwise quantization of inputs and gradients, which are operands for the wgrad GEMM," that it is "supported only for BF16 inputs/gradients," that the matrix is "computed once at initialization and cached," and that "the quantization scale factor is computed from the rotated tensor." It is on by default and turned off with `NVFP4BlockScaling(disable_rht=True)` ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). Stochastic rounding, covered in [[Stochastic Rounding on GPUs]], is applied to the gradient copies and uses the same kernels' epilogue.

### Signs - A Fixed Mask, Not a Seed

The backlog for this note asked how signs are "generated from seeds". In TE they are not. `nvfp4_tensor.py` has a function `get_wgrad_sign_vector` whose docstring is "Hard-coded random signs for Hadamard transform" and links the xkcd comic about a random number chosen once by a die roll. It returns the constant

`[1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, -1, 1, -1, -1]`

and `get_sign_from_vector` packs it into an integer by setting bit $i$ when entry $i$ is $-1$. Those bits are $\{3, 5, 6, 7, 8, 9, 10, 12, 14, 15\}$, so the mask is `0xD7E8`. The kernels receive this as a `uint16_t random_sign_mask` ([TE source, nvfp4_tensor.py](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/tensor/nvfp4_tensor.py)). A quantizer built without random signs passes mask 0, which gives the plain $\tfrac14 H_{16}$.

This matches the paper's finding: "a single random sign vector that is shared across all linear layers throughout training," with "no improvements from inducing randomness at every transform instance" and "lower model quality in the absence of random sign vectors" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2), Sec. 4.2, App. E.4). A constant mask also makes the transform deterministic and free of RNG state, which keeps the kernel simple and runs reproducible ([[Deterministic and Batch-Invariant Kernels]]). The stochastic rounding in the same kernel *does* use seeds: the cast kernel reads a Philox seed and offset from an `rng_state` pointer ([[Random Number Generation on GPUs]]).

### Building H16 in Registers

No 16×16 table is loaded for the amax kernel: each thread computes the entries of its MMA fragment. A standalone version of the rule TE uses (simplified from `get_hadamard_matrix_fragment` in `hadamard_transform_utils.cuh`):

```cuda
// Entry (r, c) of T = (1/4) * diag(s) * H16, signs packed in a 16-bit mask.
__device__ __forceinline__ float rht16_entry(int r, int c, uint16_t sign_mask) {
  int parity = __popc(r & c) & 1;            // Sylvester: H16[r][c] = (-1)^popcount(r & c)
  int flip   = (sign_mask >> r) & 1;          // diag(s) multiplies row r by s_r
  return (parity ^ flip) ? -0.25f : 0.25f;    // 1/sqrt(16) = 0.25
}
```

- Line 2: `r & c` keeps the bits that the row and column share; `__popc` counts them; `& 1` keeps only odd or even.
- Line 3: the sign for row $r$ is one bit of the mask, so the whole sign vector fits in one register.
- Line 4: an odd total gives $-0.25$, an even one $+0.25$. TE writes the same thing as `copysignf(0.25f, __int_as_float(sign << 31))`, which moves the parity bit straight into the float's sign bit with no branch.

In TE's real fragment code the row and column roles swap for the non-inverse transform, because tensor cores want the reduction dimension contiguous and the fragment holds $(S H_{16})^\top$; its comment says so. The kernels also carry template flags for the inverse transform.

### Kernel 1 - The Post-RHT Amax

NVFP4 needs the tensor-wide amax before it can pick block scales ([[NVFP4 Global Scale Without an Extra Pass]]). With RHT, it needs the amax *of the rotated tensor*. TE's `hadamard_transform_amax` reads the BF16 input once and returns the pre-RHT amax (for the plain rowwise copy) and the post-RHT amax of the transposed orientation that wgrad uses; the code also has a slot for the untransposed orientation, unused in this entry point. Its inner step, from `hadamard_transform_utils.cuh`:

- `wmma.load.a ... m16n16k16 ... bf16` loads a 16×16 tile from shared memory, with a `.col` variant to get the transposed orientation for free.
- `wmma.mma.sync.aligned.row.row.m16n16k16.f32.bf16.bf16.f32` multiplies the tile by the in-register $T$ with a zero accumulator.
- `cvt.rn.bf16x2.f32` rounds the FP32 results back to packed BF16 pairs.
- Three `max.xorsign.abs.bf16x2` instructions reduce the eight values a thread holds to one packed absolute max, which is then reduced across the grid.

So the amax kernel works on the transform's results rounded to BF16, and the scale is set from those.

### Kernel 2 - RHT, Quantize and Round in One Pass

The Blackwell kernel `hadamard_transform_cast_fusion_columnwise` (in `hadamard_transform_cast_fusion.cu`) treats the RHT as a GEMM with $N = K = 16$: the tensor tile is operand A, the 16×16 BF16 matrix is operand B.

```mermaid
flowchart LR
    G[("HBM: BF16 tile")] -->|"TMA"| S["shared memory<br/>pipelined stages"]
    HM[("16x16 BF16 RHT matrix")] -->|"TMA, once"| S
    S -->|"tcgen05 MMA"| TM["tensor memory<br/>FP32 accumulators"]
    TM -->|"TMEM load"| E["epilogue warps<br/>block amax, E4M3 scale<br/>FP4 convert (RN or SR)"]
    E -->|"256-bit stores"| O[("HBM: FP4 codes + scales")]
```

Reading the source:

- It is built from CUTLASS/CuTe pieces: `PipelineTmaUmmaAsync` for the main loop, `SM100_MMA_F16BF16_SS` for the MMA, a one-SM TMEM allocator, and `SM100_TMEM_LOAD_32dp32b64x` to move accumulators to registers ([[CUTLASS and CuTe]], [[TMA and Asynchronous Copies]], [[Warp Specialization]]).
- The epilogue computes each 16-element block's scale from the rotated FP32 values and the global amax from kernel 1, and either rounds to nearest or calls `stochastic_round_fp4_e2m1x4` with random bits from a Philox4x32 generator ([[Stochastic Rounding on GPUs]]). A sibling kernel notes "No cvt.rs on this architecture (e.g. SM110): use the software rounder".
- Output goes out with `SM100_STORE_256bit_CACHE_NOALLOCATION`, wide stores that skip L1 allocation.
- The host wrapper requires the matrix to be exactly 16×16 BF16 and both tensor dimensions to be multiples of 16. It picks a K-tile size per shape from a hand-tuned table (256 to 1280; for example 512 for an 8192×5120 input, 1280 for 8192×2560), defaulting to 1024.

Variants cover the rest of training: `row_cast_col_hadamard_transform_cast_fusion.cu` produces the plain rowwise copy and the rotated columnwise copy from one read; `group_*` versions handle MoE expert groups ([[Grouped GEMM and Ragged Batches]]); `graph_safe_*` versions avoid host-side shape reads so they can be captured in [[CUDA Graphs]].

One detail worth knowing: kernel 1 takes its amax from results rounded to BF16, while kernel 2 quantizes FP32 accumulators. A BF16-rounded amax can sit slightly below the true FP32 maximum, so the largest element can map a hair above 6 and be clipped by the saturating convert, an error of at most a few tenths of a percent on that one value. This is an observation from reading the code, not something TE documents.

### Tensor Cores or a Butterfly

The 16 values of one wgrad block lie along the token dimension, which in a row-major $M \times K$ tensor means 16 *different rows*. A thread-per-row butterfly would need shuffles across 16 lanes for every stage. An MMA consumes a 16×16 tile from shared memory and does the whole transform, transposition included, in one instruction. That is why TE, HadaCore and Quartet II all use tensor cores even though the butterfly needs 4× fewer operations.

For data that is contiguous in one thread, the butterfly is short:

```cuda
// In-register fast Walsh-Hadamard transform of 16 values (no 1/4 scale, no signs).
#pragma unroll
for (int h = 1; h < 16; h <<= 1)              // 4 stages: h = 1, 2, 4, 8
  #pragma unroll
  for (int i = 0; i < 16; i += 2 * h)
    #pragma unroll
    for (int j = i; j < i + h; ++j) {
      float a = v[j], b = v[j + h];
      v[j] = a + b; v[j + h] = a - b;         // one butterfly: sum and difference
    }
```

- Line 3: four stages, each pairing elements $h$ apart.
- Lines 5-9: within each group of $2h$, combine element $j$ with element $j + h$; after four stages `v` holds $H_{16} v$.
- Applying signs first (flip the sign of `v[i]` where bit $i$ of the mask is set) and multiplying by 0.25 at the end gives the full RHT: 64 add/subtract operations per 16 values.

HadaCore reports that its tensor-core kernel beats the Dao AI Lab butterfly kernel by 1.1-1.4× on A100 and 1.0-1.3× on H100, with gains shrinking for small sizes on H100 ([PyTorch](https://pytorch.org/blog/hadacore/)).

### What It Costs

Per element, a size-$d$ dense transform is $d$ multiply-adds, $2d$ FLOPs:

$$I_{\text{RHT}} = \frac{2d}{b_{\text{read}} + b_{\text{write}}}$$

In plain words: arithmetic intensity is the FLOPs of the transform divided by the bytes the fused quantizer moves anyway. Reading BF16 is 2 bytes; writing NVFP4 is 0.5 bytes of code plus 1/16 byte of scale ([[Roofline Model and Arithmetic Intensity]]).

**Worked example (B200).** $d = 16$: $32 / (2 + 0.5625) = 12.5$ FLOP/byte. B200's dense BF16 ridge is $2.25 \times 10^{15} / 8 \times 10^{12} \approx 281$ FLOP/byte ([[Blackwell Architecture]]), so on tensor cores the transform is about 22× below the point where math would matter. Even $d = 128$ gives $256 / 2.5625 = 100$ FLOP/byte, still memory-bound.

Now put it next to the GEMM it feeds. Wgrad for a layer with $M = 8192$ tokens and $N = K = 8192$:

| Piece | Work | Time at peak |
|---|---|---|
| Wgrad NVFP4 GEMM | $2 \cdot 8192^3 = 1.10$ TFLOP | 122 µs at 9 PFLOPS dense FP4 |
| RHT math, both operands | $2 \times 32 \times 67.1\text{M} = 4.3$ GFLOP | ~2 µs at 2.25 PFLOPS BF16 |
| Columnwise quantize, both operands | $2 \times 2.5625 \times 67.1\text{M} = 344$ MB | 43 µs at 8 TB/s |
| Post-RHT amax pass, both operands | $2 \times 2 \times 67.1\text{M} = 268$ MB | 34 µs at 8 TB/s |

The rotation's own math is about 2% of the GEMM; the passes around it are not. The quantize pass is needed with or without RHT. The amax pass is needed for dynamic NVFP4 scaling anyway, but without RHT the plain amax can be computed in the producing kernel's epilogue, while the rotated amax cannot, because rotation changes which value is largest. TE's `row_cast_col` kernel and `hadamard_transform_amax` reduce the damage by serving both orientations from one read. Real GEMMs run below peak, so these shares shrink in practice.

The only published end-to-end numbers mix RHT with other changes. Graphcore measured 3,212 → 3,894 tokens/s (+21.2%) on one GB200 for removing RHT *and* moving 16 BF16 projections to FP4 together, and says the split cannot be determined ([Hu, Luschi and Balanca](https://arxiv.org/pdf/2609.02846), Sec. 7.6). On H100 with an FP8 GEMM as a stand-in, Tseng et al. measured the RHT at 9.7% overhead for a 7B-sized layer and 1.6% for a 70B-sized one, which they scale to 19.4% and 3.2% assuming FP4 is twice FP8; they used Triton kernels from `torch.compile` at $g = 64$ ([Tseng et al.](https://arxiv.org/html/2502.20586v3)). AMD measured an H16 kernel 8% faster than H32 on MI355X ([Cim et al.](https://arxiv.org/html/2605.09825v4)).

### Choosing the Size and the Signs

| Recipe | Transform size | Signs | Applied to | Rounding |
|---|---|---|---|---|
| NVIDIA NVFP4 / TE | 16 (the paper used 32 for its MXFP4 runs, to match the block) | One fixed vector for the whole run | Wgrad operands | SR on gradients |
| Tseng et al. MXFP4 | $g = 64$ ($32 \mid g$, $g \le 256$) | Sampled sign vector | Both backward GEMMs | SR |
| Quartet II (MS-EDEN) | 128 | Seeded; one rotation for all groups of a tensor in a micro-batch | Both backward GEMMs | RTN, then SR on scales |
| AMD MI355X MXFP4 | 16 or 32 | None (deterministic) | Fprop, dgrad and wgrad | Not stated (SR alone was tested as a separate option) |
| Graphcore UE5M3 | None | None | None | SR on one gradient operand |

What the ablations say about size: NVIDIA found 16 "better convergence than d=4 and similar results as d=128"; at 1.2B there was "virtually no difference in loss between 2×2, 4×4, 16×16 and 128×128"; at 12B, switching to 4×4 raised the loss and 128×128 gave "a minor benefit" ([NVFP4 paper](https://arxiv.org/html/2509.25149v2)). Tseng et al.'s sweep at 345M gave validation perplexity 12.02, 12.01, 11.98 and 11.98 for $g$ = 32, 64, 128, 256, against 11.89 for BF16. Quartet II chose 128 partly so rotations map onto `mma.m16n8k16` efficiently ([Panferov et al.](https://arxiv.org/html/2601.22813)).

What they say about signs is contradictory. NVIDIA saw worse quality with no signs and no gain from per-instance signs. AMD saw randomized H16 and SR "not converge" once wgrad was in MXFP4, while deterministic Hadamard brought the token overhead from 26-27% back to 8-9% of an FP8 baseline; the paper does not say whether its random signs were resampled each step, and it rotated all three GEMMs, not only wgrad ([Cim et al.](https://arxiv.org/html/2605.09825v4)). The setups differ in format (MXFP4 vs NVFP4), GEMMs rotated and model, so the two results do not directly contradict each other, but they do show the choice is not settled.

## ***Where It Is Now***
---
*As of December 2026, RHT is the default in NVIDIA's NVFP4 training library and has kernels for every Blackwell variant, but vendor frameworks and new recipes increasingly treat it as optional or drop it.*

- **Transformer Engine.** 2D weight quantization and RHT are "enabled by default" for `NVFP4BlockScaling`; training requires SM 10.0 or 10.3 ([TE NVFP4](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html)). TE 2.21 adds RHT on SM120/SM121 and fixes races in the Hadamard-fusion kernels ([TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html)). The `hadamard_transform` directory holds ten source files (about 8,700 lines) covering dense, grouped and graph-safe variants (read at commit `92daed2`, Dec 11, 2026).
- **Open fusion work.** TE issue #3967 is titled "Fuse the post-RHT amax into producer kernels: the separate Hadamard-amax pass costs about 3% of a dense training step" ([TE #3967](https://github.com/NVIDIA/TransformerEngine/issues/3967)). I could not read the issue body (the fetch service's rate limit, not GitHub's refusal), so the setup behind the 3% is unconfirmed.
- **MaxText.** NVIDIA's June 2026 post lists `te_nvfp4_no_rht` as "Lowest overhead" and uses it in its example; `te_nvfp4` with RHT is "Recommended when the convergence under te_nvfp4_no_rht is not satisfactory." It reports NVFP4 over FP8 speedups of 1.35× (Llama 3 8B) and 1.44× (Llama 3.1 405B) on GB200 without saying whether RHT was on ([NVIDIA blog](https://developer.nvidia.com/blog/train-models-faster-with-jax-and-maxtext-using-nvfp4-on-nvidia-blackwell/)).
- **Recipes without RHT.** Graphcore's UE5M3 recipe (Sep 2026) "omits RHT" because "RHT operators ... increase runtime work and implementation complexity"; it does *not* claim that UE5M3 scales make RHT unnecessary, and its ablation changes RHT together with other parts of the recipe. A UE5M3 run that kept TE's settings, RHT included, reached the lowest final-window training loss among its FP4 runs (2.2902 vs 2.3090 without RHT), though that run also differs in scale lifecycle ([Hu, Luschi and Balanca](https://arxiv.org/pdf/2609.02846)). Rubin's tensor cores accept UE5M3 scales ([[Vera Rubin Architecture]]).
- **Larger rotations.** Quartet II's MS-EDEN rotates 128-value chunks in both backward GEMMs and reaches more than 1.8× BF16 training throughput at 1B parameters, and 2.5× at the layer level on B200 at 22B, with custom kernels that compute the post-rotation max in the first kernel and fix the scales in a cheap second one ([Panferov et al.](https://arxiv.org/html/2601.22813)).
- **AMD.** On MI355X, MXFP4 with deterministic H16 in all three GEMMs gave +20% step throughput and +9-10% end-to-end over FP8 for Llama 3.1-8B, after 8-9% more tokens to reach the target ([Cim et al.](https://arxiv.org/html/2605.09825v4)).
- **Inference.** Block-wise Hadamard rotations fused into MXFP4 quantizers recover accuracy, with QuTLASS reporting up to 3.6× layer-wise and 2.2× end-to-end over FP16 on B200 ([Egiazarian et al.](https://arxiv.org/html/2509.23202v2)); cuDNN documents a grouped GEMM + GLU + Hadamard + quant fusion ([[Low-Precision Quantization Kernels - NVFP4 and MXFP8]]).

## ***Trade-offs & Open Problems***
---
*The rotation is cheap arithmetic wrapped around an expensive constraint: it must come before the amax, so it fights every attempt to fold quantization into the kernel that produced the tensor.*

| Choice | Gain | Cost |
|---|---|---|
| RHT on wgrad operands (NVIDIA) | Lower loss at 12B; SR variance set by vector length, not one outlier | Post-RHT amax pass; separate rotated copies; BF16 inputs only |
| No RHT (Graphcore, MaxText default example) | Simpler kernels; amax can fuse into producers | Relies on SR, wider scales or other fixes for outliers |
| Larger transform (128) | Better spreading; MXFP4-friendly | 8× more math per element; still memory-bound on tensor cores |
| Fixed signs (TE) | Deterministic; no RNG state | No fresh randomness; the theory assumes random signs |
| Seeded random rotations (Tseng et al., Quartet II) | Matches the theory | RNG and seed bookkeeping; AMD saw random rotations fail in its MXFP4 setting |
| Tensor-core RHT | Handles strided (columnwise) blocks in one MMA | Needs TMEM or fragments; extra pipeline stages |
| Butterfly RHT | 4× fewer operations | Cross-lane shuffles when the block spans rows |

Open problems:

- **No isolated measurement.** Nobody has published the RHT's own share of a fused NVFP4 wgrad quantizer on Blackwell; Graphcore's 21.2% bundles it with the BF16 exemption, and the 3% figure in TE #3967's title has no public method I could read.
- **Fusing the rotated amax.** A producer epilogue could compute the post-RHT amax if it applied $T$ to its own output tile first ([[Fused Quantization in GEMM Epilogues]]), but its tiles run along a different dimension than wgrad's token blocks. Per-row or per-block global scales, or UE5M3 scales with no tensor scale, would remove the pass instead ([[NVFP4 Global Scale Without an Extra Pass]]).
- **Random or not.** NVIDIA's "no signs is worse" and AMD's "random fails, deterministic works" come from different formats and GEMM placements. A controlled NVFP4 comparison of fixed, reseeded and no signs at the same placement is missing.
- **When it helps at all.** Theory (MR-GPTQ) says rotation hurts NVFP4 round-to-nearest at group 16; the case for it rests on SR's variance and on training dynamics at 12B. Whether that survives with UE5M3 scales or larger models is open.
- **MoE.** TE requires both tensor dimensions to be multiples of 16, and every expert's token block needs its own transform and amax, which adds work to the most fragmented kernels ([[MXFP8 and NVFP4 in MoE Grouped GEMMs]]).
- **Other vendors.** AMD's MXFP4 GEMMs run through ROCm Transformer Engine with a tiled deterministic H16; whether the rotation is fused into quantization is not documented ([Cim et al.](https://arxiv.org/html/2605.09825v4)).

## ***Resources***
---
*Read NVIDIA's paper for what the recipe does, Tseng et al. for why it should work, TE's `hadamard_transform` directory for how it is built, and the AMD and Graphcore papers for the case against.*

- [Pretraining Large Language Models with NVFP4](https://arxiv.org/html/2509.25149v2), NVIDIA, Sep 2025: Sec. 4.2 and App. C, E.4 on RHT placement, size and signs.
- [Training LLMs with MXFP4](https://arxiv.org/html/2502.20586v3), Tseng, Yu and Park, AISTATS 2025: the variance bound and RHT + SR in the backward pass.
- [Transformer Engine NVFP4 guide](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/features/low_precision_training/nvfp4/nvfp4.html): what is rotated and how to turn it off.
- [TE `hadamard_transform` sources](https://github.com/NVIDIA/TransformerEngine/tree/main/transformer_engine/common/hadamard_transform) and [`nvfp4_tensor.py`](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/tensor/nvfp4_tensor.py): the kernels and the hard-coded signs (read Dec 12, 2026).
- [TE release notes](https://docs.nvidia.com/deeplearning/transformer-engine/release_notes.html) and [releases](https://github.com/NVIDIA/TransformerEngine/releases): RHT on SM120/SM121.
- [TE issue #3967](https://github.com/NVIDIA/TransformerEngine/issues/3967): the request to fuse the post-RHT amax (title only read).
- [Quartet II](https://arxiv.org/html/2601.22813), Panferov et al., 2026: MS-EDEN and its two-kernel design.
- [Recipes for FP4 training with UE5M3 scales](https://arxiv.org/pdf/2609.02846), Hu, Luschi and Balanca, Sep 2026: a recipe without RHT and its throughput.
- [Pretraining LLMs with MXFP4 on Native FP4 Hardware](https://arxiv.org/html/2605.09825v4), Cim et al. (AMD, Penn State), 2026: deterministic vs random Hadamard on MI355X.
- [Bridging the Gap Between Promise and Performance for Microscaling FP4](https://arxiv.org/html/2509.23202v2), Egiazarian et al., ICLR 2026: why rotations help MXFP4 and hurt NVFP4 RTN; QuTLASS.
- [HadaCore](https://pytorch.org/blog/hadacore/) ([paper](https://arxiv.org/abs/2412.08832)), IBM and Meta, Dec 2024: the Hadamard transform on tensor cores.
- [JAX and MaxText NVFP4 on Blackwell](https://developer.nvidia.com/blog/train-models-faster-with-jax-and-maxtext-using-nvfp4-on-nvidia-blackwell/), NVIDIA, Jun 2026: RHT as an opt-in.
- [QuIP#](https://arxiv.org/abs/2402.04396), Tseng et al., 2024 and [Ailon and Chazelle, STOC 2006](https://www.cs.princeton.edu/~chazelle/pubs/stoc06.pdf): where random Hadamard incoherence comes from.

## ***Related Notes***
---
*The quantizer this transform lives in, the rounding it pairs with, and the formats and hardware it serves.*

- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The quantizer the RHT runs inside, and the full NVFP4 recipe.
- [[NVFP4 Global Scale Without an Extra Pass]] — The amax pass that the RHT makes harder to remove.
- [[Fused Quantization in GEMM Epilogues]] — Why a rotated amax is hard to compute in a producer epilogue.
- [[Stochastic Rounding on GPUs]] — The rounding whose variance the RHT bounds; the `cvt.rs` path in the same kernel.
- [[Random Number Generation on GPUs]] — Philox bits for SR; the signs themselves are fixed.
- [[Low-Precision Formats - FP8, FP4 and MX]] — E2M1, E4M3, UE8M0 and why one outlier costs a block.
- [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] — Per-expert RHT over ragged token groups.
- [[Tensor Cores]] — The MMAs that do the 16×16 transform.
- [[Blackwell Architecture]] — `tcgen05`, tensor memory and the B200 ridge point.
- [[Vera Rubin Architecture]] — UE5M3 scales, the alternative some recipes use instead.
- [[CUTLASS and CuTe]] — The pipeline and MMA pieces the fused kernel is built from.
- [[Roofline Model and Arithmetic Intensity]] — Why the transform is memory-bound.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed signs keep the transform reproducible.
- [[Low-Precision Training]] — The training recipes (AI & ML side).
- [[Quantization]] — Rotations in inference quantization (QuaRot, QuIP#).
- [[Low-Precision Attention]] — FlashAttention-3's random-sign Hadamard on $Q$ and $K$.
- [[Fast Kernel Methods on Lattices and Digital Nets]] — The FWHT diagonalizing Walsh kernel matrices on digital nets, in FP64.
