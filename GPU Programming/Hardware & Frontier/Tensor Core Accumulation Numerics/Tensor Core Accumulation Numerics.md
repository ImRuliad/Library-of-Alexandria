---
tags:
  - gpu-programming
  - hardware
  - numerics
  - tensor-cores
  - floating-point
  - fp8
  - low-precision
  - reproducibility
aliases:
  - Tensor Core Accumulation
  - MMA Accumulation Precision
  - FP8 Accumulation Precision
  - Fused Dot-Add
  - FP22 Accumulator
status: complete
sources:
  - https://arxiv.org/html/2512.07004v3
  - https://arxiv.org/html/2512.07004v1
  - https://arxiv.org/html/2511.10909v1
  - https://arxiv.org/pdf/2502.15999
  - https://peerj.com/articles/cs-330
  - https://arxiv.org/pdf/2412.19437v2
  - https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/
  - https://arxiv.org/html/2603.20421v1
  - https://arxiv.org/html/2606.00279v2
  - https://arxiv.org/pdf/2610.38983v2
  - https://arxiv.org/pdf/2609.37693
  - https://discuss.pytorch.org/t/what-does-the-use-fast-accum-option-do-in-torch-scaled-mm/208719
  - https://triton-lang.org/main/gluon/api/generated/triton.experimental.gluon.language.nvidia.hopper.warpgroup_mma.html
  - https://rocm.blogs.amd.com/software-tools-optimization/cdna4-gemm-kernels/README.html
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What One MMA Instruction Computes|What One MMA Instruction Computes]]
    - [[#The Fused Dot-Add Model|The Fused Dot-Add Model]]
    - [[#One Product, Worked|One Product, Worked]]
    - [[#Why Truncation Hurts More Than Rounding|Why Truncation Hurts More Than Rounding]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Per-Generation Parameters|Per-Generation Parameters]]
    - [[#The Hopper FP8 Story - One Input Type, Two Datapaths|The Hopper FP8 Story: One Input Type, Two Datapaths]]
    - [[#Blackwell and Block-Scaled Formats|Blackwell and Block-Scaled Formats]]
    - [[#AMD Matrix Cores|AMD Matrix Cores]]
    - [[#Order Inside and Across Instructions|Order Inside and Across Instructions]]
    - [[#Promotion - Getting FP32 Back in Software|Promotion: Getting FP32 Back in Software]]
    - [[#A Toy Simulator|A Toy Simulator]]
    - [[#Reconciling the Published Numbers|Reconciling the Published Numbers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*"FP32 accumulate" on a tensor core is a label, not an IEEE guarantee. Inside each MMA instruction the hardware aligns a block of products to the largest exponent, keeps a fixed number of bits, throws the rest away by truncation, and only then rounds; the block size and bit count change with every GPU generation and sometimes with the instruction you pick.*

- **The model.** Every NVIDIA tensor core measured so far does a *fused dot-add*: it multiplies a block of $N$ input pairs exactly, lines all of them (plus the incoming accumulator) up against the largest exponent, keeps $F$ fractional bits, adds them as integers, and truncates the result ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3); [MMA-Sim](https://arxiv.org/html/2511.10909v1)).
- **The numbers.** For FP16/BF16 inputs, $F$ went from 23 (V100) to 24 (A100, Ada) to 25 (H100, B200), and $N$ from 4 to 8 to 16. For FP8, Ada and Hopper keep only **13 fractional bits** (DeepSeek's "around 14 bits"); Blackwell keeps 25.
- **The catch.** Truncation is biased toward zero, so errors add up linearly instead of cancelling. On long FP8 reductions that cost DeepSeek-V3 nearly 2% maximum relative error at $K = 4096$ on H800, until they copied partial sums to FP32 on the CUDA cores every 128 elements ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)).
- **Why you care.** It decides FP8 training accuracy, whether two GPUs give bit-identical answers ([[Reproducible Floating-Point Summation]]), how wide a kernel test's tolerance must be ([[Correctness Checking for Generated Kernels]]), and whether FP64 emulation on low-precision units is exact ([[Floating-Point Emulation on Tensor Cores]]).
- **Now (Dec 2026).** Bit-exact software models exist for V100 through B200 and AMD MI250X/MI300X; Blackwell fixed the FP8 width; Rubin and AMD CDNA 4 have no published bit-level measurement yet.

## ***The Problem***
---
*NVIDIA documents which types go in and come out of a tensor core, but not how the sum inside is formed. Every serious use of low precision (training recipes, error bounds, verification, emulation) needs exactly that missing detail, so the community has had to reverse-engineer it.*

| Who needs the internals | What breaks without them |
|---|---|
| FP8 training | Long-K GEMMs lose accuracy silently; DeepSeek measured nearly 2% max relative error at $K = 4096$ ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)) |
| Kernel authors | A Triton or CUTLASS kernel with `BLOCK_K = 128` on Hopper has a different error than the same kernel with promotion; IBM researchers saw 13 effective mantissa bits from FP8 `tl.dot` ([PyTorch blog](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/)) |
| Error analysis | Textbook bounds assume round-to-nearest with zero-mean errors; truncation violates that ([[Rounding-Error Analysis for GPU Kernels]]) |
| Test oracles | A sound tolerance has to charge for truncation per block; numoracle fits the block size per GPU ([Shi](https://arxiv.org/pdf/2610.38983v2)) |
| Verification and audit | Reproducing a GPU's output on a CPU bit for bit needs the exact alignment, width and order ([Hawkeye](https://arxiv.org/html/2603.20421v1); [Cankaya](https://arxiv.org/html/2606.00279v2)) |
| FP64 emulation | Ozaki-style schemes need the accumulator to add integers exactly; Mazumder, Calotoiu and Hoefler note that this "may rely on undocumented accumulation behavior" ([arXiv 2609.37693](https://arxiv.org/pdf/2609.37693)) |
| Error-free transformations | Valpey et al. used an SMT solver to find inputs where the Ootomo-Yokota FP32-on-FP16 correction is *less* accurate than the older Markidis method, because the tensor core never normalizes mid-sum ([Valpey et al.](https://arxiv.org/pdf/2502.15999)) |

## ***Foundations***
---
*Four ideas carry the whole note: what an MMA instruction computes, the fused dot-add model with its parameters $N$ and $F$, what one truncation costs, and why biased truncation grows faster than rounding.*

### What One MMA Instruction Computes

A [[Tensor Cores|tensor core]] instruction computes $D = A \times B + C$ on small tiles. Each output element is a short dot product plus the old accumulator value:

$$
d = c + \sum_{i=1}^{K_{\text{instr}}} a_i b_i
$$

Plain reading: one element of the output is the incoming partial sum $c$ plus $K_{\text{instr}}$ products, where $K_{\text{instr}}$ is the instruction's K dimension (16 for an FP16 `mma.m16n8k16`, 32 for an FP8 `wgmma` with k32). A full GEMM with $K = 4096$ chains many such instructions, each feeding its $d$ into the next one's $c$ ([[Tiled Matrix Multiplication (GEMM)]]).

IEEE arithmetic would do this as a chain of fused multiply-adds, each rounded to nearest. Tensor cores do not, except for FP64 ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3)).

### The Fused Dot-Add Model

Every NVIDIA path measured so far fits one algorithm, which MMA-Sim calls FDA (fused dot-add) ([MMA-Sim](https://arxiv.org/html/2511.10909v1)):

1. Multiply each of $N$ input pairs **exactly** (an FP16 or FP8 product fits easily in the hardware's width).
2. Find the largest exponent $e_{\max}$ among the $N$ products and $c$.
3. Shift every term right so they share $e_{\max}$, keeping $F$ bits after the binary point. **Bits shifted past that are dropped** (truncation, i.e. round toward zero).
4. Add the aligned terms exactly as integers. A couple of extra integer bits absorb the carries.
5. Normalize once and **truncate** to the output format (FP32), or round to nearest for an FP16 output.

The two parameters that matter:

| Symbol | Meaning | Range seen on NVIDIA |
|---|---|---|
| $N$ | Products fused into one alignment (Khattak and Mikaitis call it $N_{\text{FMA}}$) | 4 (V100 FP16) to 32 (Hopper/Blackwell FP8) |
| $F$ | Fractional bits kept after aligning to $e_{\max}$ | 13 (Ada/Hopper FP8) to 25 (Hopper/Blackwell FP16 and Blackwell FP8) |

Each aligned term loses less than one unit of its last kept place, so one fused block is wrong by at most

$$
|\Delta_{\text{block}}| < (N + 1)\, 2^{\,e_{\max} - F} \;+\; 2^{\,e_{\text{out}} - F_{\text{out}}}
$$

Plain reading: $N$ products plus $c$ each lose less than one step of the grid $2^{e_{\max} - F}$, and the final truncation loses less than one step of the output grid. The grid is set by the **largest** term, so once the running sum $c$ grows big, every small product is measured with a coarse ruler. (This is the bound shape numoracle charges per block, with $u$ in place of the explicit grid ([Shi](https://arxiv.org/pdf/2610.38983v2)).)

FP32 itself has 23 fractional bits, so $F = 24$ or $25$ is slightly *wider* than FP32 inside one block. $F = 13$ is far narrower: it is roughly an FP22 (8-bit exponent, 13-bit mantissa) format, which is the name the IBM team gave it ([PyTorch blog](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/)).

### One Product, Worked

Take two FP8 E4M3 values, $a = 1.3125$ and $b = 1.375$. Their exact product is $1.8046875 = 231/128$, which needs bits down to $2^{-7}$.

| Situation | $e_{\max}$ | Grid $2^{e_{\max}-F}$ | Product after alignment | Lost |
|---|---|---|---|---|
| H100 FP8, running sum $c \approx 3000$ | 11 | $2^{11-13} = 0.25$ | 1.75 | 0.0547 (3.0%) |
| H100 FP8, partial sum $c \approx 200$ (promotion keeps it small) | 7 | $2^{7-13} = 2^{-6}$ | 1.796875 | 0.0078 (0.43%) |
| B200 FP8, running sum $c \approx 3000$ | 11 | $2^{11-25} = 2^{-14}$ | 1.8046875 | 0 |

Plain reading: on Hopper, once the accumulator reaches a few thousand, each new FP8 product keeps only two bits after the binary point. Keeping the partial sum small, which is what promotion does, makes the grid finer. Blackwell's 12 extra bits make the same product exact.

### Why Truncation Hurts More Than Rounding

Round-to-nearest errors are roughly symmetric, so over $n$ operations they partly cancel and typically grow like $\sqrt{n}\,u$. Truncation always moves toward zero, so its errors share a sign and grow like $n\,u$ ([[Rounding-Error Analysis for GPU Kernels]]). For a sum of positive terms, every truncation makes the result smaller, and the shortfall accumulates.

For $K = 4096$ on H100 FP8, the worst case is $K \cdot 2^{-13} = 0.5$ of the gauge $\sum |a_i b_i|$; the zero-mean estimate would be $\sqrt{4096} \cdot 2^{-13} \approx 7.8 \times 10^{-3}$. DeepSeek's measured 2% sits between the two ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)). numoracle's calibration found `tl.dot` "biased toward zero" on both the A100 and the RTX PRO 6000, "with no positive bias" ([Shi](https://arxiv.org/pdf/2610.38983v2)).

## ***How We Got Here***
---
*The internals were found in public, one test-vector paper at a time: first that tensor cores truncate, then that FP8 on Hopper is narrow, then exact per-generation models that reproduce hardware bit for bit.*

```mermaid
timeline
    title Tensor core accumulation, from guesswork to bit-exact models
    2017 : Volta V100 - first tensor cores, FP16 in, FP32 accumulate
    2021 : Fasi et al. - V100, T4, A100 truncate and never normalize mid-sum
    2024 : DeepSeek-V3 - Hopper FP8 keeps about 14 bits, promote every 128
    2025 : Valpey et al. SMT models of 3 generations
         : MMA-Sim - bit-exact models of 7 NVIDIA and 2 AMD GPUs
         : Khattak and Mikaitis - V100 to B200 models
    2026 : IBM FP22 finding on PyTorch blog
         : Hawkeye and Cankaya - CPU replay of GPU matmul
         : numoracle fits block size per GPU for test oracles
```

| When | What happened | Why it mattered |
|---|---|---|
| 2017 | Volta's tensor cores: FP16 inputs, FP32 accumulation, 4x4x4 per clock ([[Tensor Cores]]) | "FP32 accumulate" entered the vocabulary with no rounding spec |
| 2021 | Fasi, Higham, Mikaitis and Pranesh probed V100, T4 and A100: exact products, round-toward-zero additions, no normalization of partial sums, non-monotonic results ([PeerJ CS](https://peerj.com/articles/cs-330)) | First proof the hardware is not IEEE |
| Dec 2024 | DeepSeek-V3: H800 FP8 GEMM keeps "around 14 bits"; after aligning 32 products it keeps "the highest 14 bits of each mantissa product"; fix by promoting every 128 elements; "Future chips need to adopt higher precision" ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)) | Made accumulation width a training-recipe concern |
| Feb 2025 | Valpey, Li, Pai and Gopalakrishnan encoded candidate designs in SMT (cvc5, Z3) for Volta, Turing and Ampere: truncation, 3 carry bits, no normalization, Ampere keeps one shifted bit and fuses 8 products plus $c$ ([arXiv 2502.15999](https://arxiv.org/pdf/2502.15999)) | Solver-generated test inputs instead of hand-built ones |
| Nov 2025 | MMA-Sim (Microsoft Research): bit-accurate models of V100, T4, A100, RTX 4090, H100, B200, RTX PRO 6000, MI250X and MI300X, checked on over a million random inputs per instruction ([MMA-Sim](https://arxiv.org/html/2511.10909v1)) | First cross-vendor reference model |
| Dec 2025 | Khattak and Mikaitis (Leeds): models of V100, A2, A30, A100, L40S, Ada RTX 1000, H100, H200 and B200, released as a MATLAB toolbox; v3 corrected Hopper FP8 to 13 bits ([v1](https://arxiv.org/html/2512.07004v1), [v3](https://arxiv.org/html/2512.07004v3)) | Per-GPU block sizes and widths to plug into error bounds |
| Feb 2026 | IBM researchers on the PyTorch blog: zeroing up to 10 low bits of H100 FP8 output changed nothing, so the accumulator is effectively "FP22 (e8m13)" ([PyTorch blog](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/)) | Brought the issue to Triton kernel writers |
| 2026 | Hawkeye (MLSys 2026) and Cankaya replay GPU matmul on a CPU bit for bit for inference verification ([Hawkeye](https://arxiv.org/html/2603.20421v1); [Cankaya](https://arxiv.org/html/2606.00279v2)) | Accumulation models became an audit tool |
| Oct to Nov 2026 | numoracle charges truncation per block in sound test tolerances, with block size fitted per GPU ([Shi](https://arxiv.org/pdf/2610.38983v2)) | Accumulation models became a testing tool |

## ***How It Works***
---
*The parameters below are measured, not documented, and they depend on GPU, input type and instruction. Read the table for your hardware, learn the Hopper FP8 trap, then see how promotion buys precision back in software.*

### Per-Generation Parameters

From Khattak and Mikaitis v3 Table 4 (for $F$, $N$ and output rounding) and MMA-Sim (for instruction names). "(2, F)" means 2 integer bits and $F$ fractional bits in the aligned sum. All non-FP64 paths truncate when producing an FP32 output.

| GPU | Input | Instruction (SASS) | $N$ | $F$ | FP32 output | FP16 output |
|---|---|---|---|---|---|---|
| V100 | FP16 | HMMA.884 | 4 | 23 | Truncate | RNE |
| A100, A2, A30 | FP16, BF16 | HMMA.16816 | 8 | 24 | Truncate | RNE |
| A100, A2, A30 | TF32 | HMMA | 4 | 24 | Truncate | n/a |
| L40S, Ada RTX 1000 | FP16, BF16 | HMMA | 8 | 24 | Truncate | RNE |
| L40S, Ada RTX 1000 | FP8 | QMMA | 16 | **13** | Truncate | RNE |
| H100, H200 | FP16, BF16 | HGMMA | 16 | 25 | Truncate | n/a |
| H100, H200 | FP8 | QGMMA (`wgmma`) | 32 | **13** | Truncate | RNE |
| B200 | FP16, BF16 | UTCHMMA (`tcgen05.mma`) | 16 | 25 | Truncate | n/a |
| B200 | FP8 | UTCQMMA (`tcgen05.mma`) | 32 | **25** | Truncate | RNE |
| A100, H100, H200, B200 | FP64 | DMMA | 1 | IEEE | All 4 IEEE modes | n/a |

Sources: [Khattak & Mikaitis v3](https://arxiv.org/html/2512.07004v3), [MMA-Sim](https://arxiv.org/html/2511.10909v1). MMA-Sim gives Turing (T4) FP16 $F = 24$ and the RTX PRO 6000 (RTX Blackwell) $F = 25$ for FP16, BF16, TF32 and FP8 through FP4 `QMMA`. Volta and Turing behave identically apart from width ([Valpey et al.](https://arxiv.org/pdf/2502.15999)). Both papers report subnormal inputs and outputs supported on NVIDIA paths, and MMA-Sim notes that TF32 treats the 13 low bits of its FP32 container as zero, so a NaN like `0x7F800001` becomes infinity.

Three trends:

- **$N$ grows** each generation (4, 8, 16, 32), because one bigger alignment is cheaper than many small ones. Bigger $N$ means each block's truncation error is set by a larger $e_{\max}$.
- **$F$ grows slowly** for 16-bit inputs (23, 24, 25): just enough guard bits to stay at least as wide as FP32.
- **FP8 was the exception** on Ada and Hopper, at 13 bits, and Blackwell fixed it.

### The Hopper FP8 Story - One Input Type, Two Datapaths

On H100 the same FP8 inputs give different numerics depending on the instruction:

| PTX you write | What runs (SASS) | Width |
|---|---|---|
| `wgmma.mma_async ... .e4m3.e4m3` (warpgroup, k32) | QGMMA | 13 fractional bits, $N = 32$ |
| `mma.sync.m16n8k32 ... .e4m3` (warp-level) | FP8 converted to FP16, then HMMA m16n8k16 | The FP16 path's width |

Khattak and Mikaitis v3 report both: for `mma.sync`, "fp8 inputs are first converted to fp16, after which the HMMA instruction is invoked", while `wgmma` maps to QGMMA with "13 fractional bits and $N_{\rm FMA}=32$" ([v3](https://arxiv.org/html/2512.07004v3)). Their v1 tested FP8 only through warp-level MMA and listed H100 FP8 at 25 bits ([v1](https://arxiv.org/html/2512.07004v1)); v3 changed the table to 13 for H100 and H200. High-throughput Hopper FP8 GEMMs are built on `wgmma` (DeepSeek describes its kernels in WGMMAs, and IBM's `ncu` check found Triton's FP8 `tl.dot` running QGMMA ([PyTorch blog](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/))), so 13 bits is the number that matters in practice. The lesson for anyone measuring: check the SASS with `cuobjdump` before trusting a result ([[PTX and SASS]]).

DeepSeek's description matches the QGMMA row: align 32 products to the largest exponent, keep the top 14 bits (one leading bit plus 13 fractional), truncate the rest ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)).

### Blackwell and Block-Scaled Formats

On B200 the FP8 path `tcgen05.mma` keeps 25 fractional bits, the same as FP16 ([Khattak & Mikaitis v3](https://arxiv.org/html/2512.07004v3); [MMA-Sim](https://arxiv.org/html/2511.10909v1)). That is the hardware answer to DeepSeek's request: within one instruction, an FP8 GEMM on Blackwell is now at least as precise as FP32 accumulation, though still truncating.

The block-scaled kinds ([[Low-Precision Formats - FP8, FP4 and MX]]) work as follows, per MMA-Sim:

- **MXFP8 (`QMMA.SF`, `UTCQMMA`).** A UE8M0 scale per 32-element block is applied by adding to the product's exponent, so scaling is exact; a NaN scale gives NaN. Accumulation follows the FDA path with $F = 25$.
- **MXFP4 and NVFP4 (`OMMA.SF`, `UTCOMMA`).** A different algorithm MMA-Sim calls GDFS: products are summed in groups of 16 as fixed point with $F = 35$ fractional bits, then normalized to FP32. Scale blocks are 32 elements (E8 scales) or 16 (NVFP4's UE4M3 scales).

The PTX ISA's own promise is weaker than the measurements. Mazumder, Calotoiu and Hoefler read it as stating that Hopper's `wgmma` FP8 accumulation is "above half and below single precision", promising at least single precision for the RTX PRO 6000's `mma`, and saying "nothing for the tcgen05 instructions of B200 and B300". They therefore checked B200 bitwise for E4M3 at $K = 2^{14}$ through CUTLASS before relying on it ([arXiv 2609.37693](https://arxiv.org/pdf/2609.37693)).

### AMD Matrix Cores

AMD's MFMA units use different algorithms, per MMA-Sim ([MMA-Sim](https://arxiv.org/html/2511.10909v1)):

| GPU | Path | Behaviour |
|---|---|---|
| MI250X (CDNA 2) | FP16, BF16 | Not fixed point: FP32 multiply and add in groups of 4 (2 for legacy BF16), with subnormals flushed to zero |
| MI300X (CDNA 3) | TF32, FP16, BF16 | Fixed point with $F = 24$, truncated alignment, then the dot product rounded **down** (toward $-\infty$) at bit 31 and $c$ rounded down at bit 24; final FP32 conversion RNE |
| MI300X (CDNA 3) | FP8 | Groups of 16 products, even and odd groups aligned separately with RZ, then combined with round-down; a check on $c$'s exponent avoids the round-down bias |
| Both | FP64, FP32 | IEEE FMA sequences |

Round-down is biased toward $-\infty$ rather than toward zero, so on signed data it does not cancel either; MMA-Sim shows a CDNA 3 FP16 case with an absolute error of 0.249999 where RZ or RNE gave 0. CDNA 3 also overflows intermediate products at $2^{128}$, which NVIDIA's FDA does not. For CDNA 4 (MI350/MI355X), AMD's own GEMM guide says only that "the accumulation is performed in FP32 precision" ([ROCm blog, Mar 2026](https://rocm.blogs.amd.com/software-tools-optimization/cdna4-gemm-kernels/README.html)); no bit-level measurement has been published ([[ROCm and HIP]]).

### Order Inside and Across Instructions

- **Inside one fused block, order does not matter.** The aligned sum is exact integer addition, so permuting the $N$ products gives the same answer ([MMA-Sim](https://arxiv.org/html/2511.10909v1); [Valpey et al.](https://arxiv.org/pdf/2502.15999)).
- **Blocks inside one instruction can chain.** Ampere's FP16 `HMMA.16816` has $K = 16$ but $N = 8$, so it does two fused steps: $c$ plus the first eight products, then that result plus the last eight. Hawkeye found exactly this two-stage structure and "no evidence of dynamic sorting or reordering" ([Hawkeye](https://arxiv.org/html/2603.20421v1)); numoracle independently fitted $b = 8$ on the A100 and $b = 16$ on the RTX PRO 6000 ([Shi](https://arxiv.org/pdf/2610.38983v2)).
- **Across instructions, the kernel decides.** The order of MMAs along K, split-K and the epilogue reduction are software choices, so two kernels with the same tensor core can still disagree bit for bit ([[Deterministic and Batch-Invariant Kernels]], [[Persistent Kernels and Stream-K]]).
- **Because the alignment depends on the largest term, results can be non-monotonic**: making one input larger can make the output smaller ([Fasi et al.](https://peerj.com/articles/cs-330)).

### Promotion - Getting FP32 Back in Software

Promotion keeps the tensor-core accumulator short-lived. Run a few MMAs into a fresh accumulator, then add that partial sum into a true FP32 register with an ordinary CUDA-core add (round to nearest), and start again.

```mermaid
flowchart LR
    subgraph TC["Tensor core, 13-bit FP8 accumulate"]
        M1["wgmma k32"] --> M2["wgmma k32"] --> M3["wgmma k32"] --> M4["wgmma k32"]
    end
    M4 -->|"partial sum of 128 products"| S["x block scales<br/>(CUDA cores)"]
    S --> F["FP32 add, RNE<br/>(CUDA cores)"]
    F -->|"next 128 elements"| TC
    F --> E["Epilogue"]
```

DeepSeek-V3's recipe on H800 ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)):

- Promote every **128 elements, "equivalent to 4 WGMMAs"**, the smallest interval that "meaningfully improves precision".
- Multiply in the per-block dequantization scales at the same moment, since that work is on the CUDA cores anyway.
- Hide the cost with two warpgroups: "while one warpgroup performs the promotion operation, the other is able to execute the MMA operation" ([[Warp Specialization]]).

In a Triton kernel the same idea is one line. With `BLOCK_K = 128`:

```python
acc = tl.zeros((BLOCK_M, BLOCK_N), dtype=tl.float32)
for k in range(0, tl.cdiv(K, BLOCK_K)):
    a = tl.load(a_ptrs)                       # FP8 E4M3 tile, BLOCK_M x 128
    b = tl.load(b_ptrs)                       # FP8 E4M3 tile, 128 x BLOCK_N
    acc += tl.dot(a, b) * (sa * sb)           # promoted: fresh MMA chain, then FP32 add
    # acc = tl.dot(a, b, acc)                 # fast: tensor core keeps accumulating
    a_ptrs += BLOCK_K * stride_ak
    b_ptrs += BLOCK_K * stride_bk
```

Line by line:

- `acc` is the outer FP32 sum; it lives in registers and is only ever added to with normal FP32 adds.
- `tl.dot(a, b)` with no accumulator starts from zero, so on Hopper it compiles to four chained k32 `wgmma`s whose partial sum never exceeds 128 products. That keeps $e_{\max}$ small, which keeps the truncation grid fine (see the worked example above).
- `* (sa * sb)` applies the tile's dequantization scales on the CUDA cores, as DeepSeek does.
- The commented line is the fast form: passing `acc` into `tl.dot` lets the tensor core keep accumulating across all of K at 13 bits.

This snippet is illustrative and untested here. Two cautions: compilers may fold `acc += dot(a, b)` back into the fast form, so check the SASS; and Triton's Gluon `warpgroup_mma` exposes the choice directly as `max_num_imprecise_acc`, which "determines how many accumulation are done in limited precision" for FP8 to FP32 dots, where `None` "means no upcasting is done" ([Triton docs](https://triton-lang.org/main/gluon/api/generated/triton.experimental.gluon.language.nvidia.hopper.warpgroup_mma.html)).

Library switches:

| Switch | Effect |
|---|---|
| cuBLASLt `CUBLASLT_MATMUL_DESC_FAST_ACCUM` | When set, intermediate results "will not periodically be promoted to a higher precision", which "might be faster but at the cost of lower accuracy" (cuBLAS docs as quoted on the [PyTorch forum](https://discuss.pytorch.org/t/what-does-the-use-fast-accum-option-do-in-torch-scaled-mm/208719)) |
| PyTorch `torch._scaled_mm(..., use_fast_accum=True)` | Turns that cuBLASLt flag on ([same thread](https://discuss.pytorch.org/t/what-does-the-use-fast-accum-option-do-in-torch-scaled-mm/208719)) |
| Triton `BLOCK_K` | IBM suggests starting at 256 or 512 and reducing toward 128, DeepSeek's setting, if accuracy suffers ([PyTorch blog](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/)) |

### A Toy Simulator

To make the numbers concrete, this note's run wrote a short Python model of FDA (tested here; CPU only, not checked against a GPU). It quantizes inputs to E4M3, aligns each block of 32 products plus $c$ to the largest exponent, truncates to $F$ bits, and chains blocks along $K = 4096$.

```python
def trunc_to_grid(x, lsb_exp):            # drop bits below 2**lsb_exp, toward zero
    step = math.ldexp(1.0, lsb_exp)
    return math.trunc(x / step) * step

def trunc_sig(x, frac_bits):              # keep frac_bits after the leading bit
    return 0.0 if x == 0 else trunc_to_grid(x, math.frexp(x)[1] - 1 - frac_bits)

def fda(a, b, c, F, F_out):
    terms = [x * y for x, y in zip(a, b)] + [c]
    emax = max(math.frexp(t)[1] - 1 for t in terms if t != 0)
    s = sum(trunc_to_grid(t, emax - F) for t in terms)
    return trunc_sig(s, F_out)
```

- `terms` holds the exact products and the incoming accumulator (Python floats hold FP8 products exactly).
- `emax` is the exponent of the largest term; `frexp` returns it plus one.
- `trunc_to_grid` divides by the grid step, chops toward zero and multiplies back, so `trunc_to_grid(t, emax - F)` drops every bit of `t` below $2^{e_{\max}-F}$, rounding toward zero.
- The sum of aligned terms is exact, and `trunc_sig` truncates the result to `F_out` fractional bits, like the final FP32 (or 13-bit) output.

Error relative to the gauge $\sum|a_ib_i|$, mean and max over 50 random trials, $K = 4096$:

| Model | Positive inputs (uniform 0.5 to 2) | Zero-mean inputs (normal) |
|---|---|---|
| H100 FP8, $F = 13$, no promotion | mean $7.6\times10^{-2}$, max $7.8\times10^{-2}$ | mean $2.0\times10^{-5}$, max $1.0\times10^{-4}$ |
| H100 FP8, promote every 128 | mean $2.5\times10^{-4}$, max $2.9\times10^{-4}$ | mean $1.8\times10^{-6}$, max $6.6\times10^{-6}$ |
| B200 FP8, $F = 25$ | 0 | mean $3.8\times10^{-9}$, max $1.3\times10^{-8}$ |

Plain reading: with all-positive inputs the running sum grows steadily, the alignment grid coarsens, and biased truncation drops about 7.6% of the total, the worst case. Zero-mean data keeps the running sum small, so the same hardware loses far less; real activations sit somewhere between. Promotion every 128 cuts the error by roughly 300x on positive data. On B200 the 25-bit window holds every FP8 product of this run exactly. The 2% DeepSeek measured on H800 is between these two input extremes ([DeepSeek-V3](https://arxiv.org/pdf/2412.19437v2)).

### Reconciling the Published Numbers

| Claim | Source | How it fits |
|---|---|---|
| Hopper FP8 keeps "around 14 bits" | DeepSeek-V3 | 1 leading bit + 13 fractional bits |
| Hopper FP8 has 13 effective mantissa bits, an "FP22 (e8m13)" accumulator | IBM, PyTorch blog | Same 13 fractional bits, seen from the output |
| H100 FP8 keeps 25 bits | Khattak & Mikaitis v1 | Tested warp-level `mma.sync`, which runs FP16 HMMA; v3 lists 13 for H100 and H200 |
| Ampere FP16 has a "24-bit significand" | Hawkeye | Counts the leading bit |
| Ampere uses a 26-bit fixed-point window | Cankaya (as quoted in [[Reproducible Floating-Point Summation]]) | Khattak & Mikaitis' (2, 24): 2 integer + 24 fractional bits = 26 |
| Ampere keeps one bit beyond FP32 | Valpey et al.; Khattak & Mikaitis ("1 extra alignment bit") | 23 + 1 = 24 fractional bits |

The Hawkeye and Khattak-Mikaitis Ampere figures differ by one bit (24 significant bits including the leading one, vs 24 fractional bits). The likeliest reading is that Hawkeye's test counted differently or did not exercise the extra alignment bit Valpey et al. and Khattak-Mikaitis found; this is this note's inference, not something either paper states.

## ***Where It Is Now***
---
*As of December 11, 2026: per-instruction models are mature for NVIDIA V100 through B200 and AMD MI250X/MI300X, Blackwell has removed the FP8 width problem inside each instruction, and the open edges are newer GPUs, undocumented guarantees, and turning the models into everyday tools.*

- **Models you can run.** MMA-Sim covers seven NVIDIA and two AMD GPUs with nine algorithms ([MMA-Sim](https://arxiv.org/html/2511.10909v1)); Khattak and Mikaitis ship a MATLAB toolbox and test vectors for V100 to B200 ([v3](https://arxiv.org/html/2512.07004v3)); Hawkeye's simulator reproduces 4096x4096 matmuls on a CPU with "100% success rate" ([Hawkeye](https://arxiv.org/html/2603.20421v1)).
- **Blackwell FP8 is wide.** B200 FP8 keeps 25 fractional bits per instruction, so DeepSeek-style promotion is no longer needed for the instruction's own width. Truncation remains, so across a very long K a kernel still accumulates a one-sided error, only about $2^{12}$ times smaller.
- **Hopper and Ada still need care.** On those GPUs, promotion or a short `BLOCK_K` is still the difference between a 13-bit accumulator and an FP32 one, and cuBLASLt's `FAST_ACCUM` flag and PyTorch's `use_fast_accum` remain the switch between them.
- **Guarantees lag measurements.** Per Mazumder et al.'s reading, the PTX ISA says nothing about `tcgen05` accumulation precision, so exactness arguments for FP64 emulation on B200 and B300 rest on measurement ([arXiv 2609.37693](https://arxiv.org/pdf/2609.37693); [[Floating-Point Emulation on Tensor Cores]]).
- **Models are entering tools.** numoracle uses a truncation-per-block model with a fitted block size to build test tolerances, and says plainly that "calibration is evidence ... not a proof" ([Shi](https://arxiv.org/pdf/2610.38983v2)). Verification work treats rounding as "an auditable signature of the software and hardware setup" ([Cankaya](https://arxiv.org/html/2606.00279v2)).
- **Not yet measured in public:** Vera Rubin ([[Vera Rubin Architecture]]), B300 beyond Mazumder et al.'s single CUTLASS check, and AMD CDNA 4.

## ***Trade-offs & Open Problems***
---
*Narrow, truncating accumulators save area and power, and the cost lands on whoever needs accuracy, reproducibility or proofs. Most of the open problems are about knowing what the hardware does without being told.*

| Trade-off | Gain | Cost |
|---|---|---|
| Fixed-point alignment with truncation | No per-product normalize and round, so cheaper and faster MMAs | Biased error, linear growth, non-monotonic results |
| Larger $N$ per alignment | Fewer alignment steps per instruction | Each block's error set by a larger $e_{\max}$ |
| 13-bit FP8 accumulation (Ada, Hopper) | Smaller, denser FP8 datapath | Up to percent-level error on long K without promotion |
| Promotion every 128 | Near-FP32 accuracy on Hopper FP8 | CUDA-core adds and registers; needs a second warpgroup to hide |
| `FAST_ACCUM` / no promotion | Peak FP8 throughput | Accuracy depends on K and data sign |
| Avoiding tensor cores (IEEE FMAs) | Portable, reproducible bits | Several times slower ([[Reproducible Floating-Point Summation]]) |

Open problems:

- **Undocumented hardware.** Every number here came from test vectors or solvers. A new GPU, a new instruction or even a new SASS lowering can change them, as Hopper's `mma.sync` versus `wgmma` shows.
- **Models as evidence, not proof.** A model that matched a million random inputs can still miss a corner case; Valpey et al.'s SMT approach aims at that gap but timed out after 6 hours on Ampere's 9-term accumulator ([Valpey et al.](https://arxiv.org/pdf/2502.15999)).
- **Cross-vendor reproducibility.** NVIDIA truncates toward zero, CDNA 3 rounds down, CDNA 2 does sequential FP32: bit-identical results across vendors need software summation.
- **Bias-aware error bounds.** Probabilistic $\sqrt{n}$ bounds assume zero-mean errors; bounds that model truncation bias per block exist in numoracle but are not standard ([[Rounding-Error Analysis for GPU Kernels]]).
- **Interaction with stochastic rounding.** Hardware SR on Blackwell applies to conversions, not to the MMA's internal sum ([[Stochastic Rounding on GPUs]]).

## ***Resources***
---
*Start with DeepSeek-V3 section 3.3 for why it matters, then Khattak and Mikaitis v3 Table 4 or MMA-Sim for the numbers on your GPU, then the IBM PyTorch post for a Triton-level experiment.*

- Khattak and Mikaitis, [Accurate Models of NVIDIA Tensor Cores](https://arxiv.org/html/2512.07004v3) (v3): Table 4 has $N$, $F$ and rounding for V100 to B200; explains `mma.sync` vs `wgmma` for FP8. [v1](https://arxiv.org/html/2512.07004v1) shows the earlier H100 FP8 figure.
- Xie, Wang, Yang and Yang (Microsoft Research), [MMA-Sim: Bit-Accurate Reference Model of Tensor Cores and Matrix Cores](https://arxiv.org/html/2511.10909v1) (Nov 2025): nine algorithms covering NVIDIA and AMD, including block-scaled FP4.
- Valpey, Li, Pai and Gopalakrishnan, [An SMT Formalization of Mixed-Precision Matrix Multiplication](https://arxiv.org/pdf/2502.15999) (Feb 2025): truncation vs RZ, carry bits, solver-found counterexamples.
- Fasi, Higham, Mikaitis and Pranesh, [Numerical Behavior of NVIDIA Tensor Cores](https://peerj.com/articles/cs-330) (PeerJ CS 2021): the first systematic probe.
- DeepSeek-AI, [DeepSeek-V3 Technical Report](https://arxiv.org/pdf/2412.19437v2), sections 3.3.2 and 3.5.2: the 14-bit finding and the promotion recipe.
- Liu, Kar, Wang, Ganti and Srivatsa (IBM), [Some Matrix Multiplication Engines Are Not As Accurate As We Thought](https://pytorch.org/blog/some-matrix-multiplication-engines-are-not-as-accurate-as-we-thought/) (PyTorch blog, Feb 2026): FP22 accumulator, Triton experiment.
- Badash, Boneh, Komargodski and Srivastava, [Hawkeye: Reproducing GPU-Level Non-Determinism](https://arxiv.org/html/2603.20421v1) (MLSys 2026): accumulation order and CPU replay.
- Cankaya, [Bit-Exact AI Inference Verification Without Performance Tradeoffs](https://arxiv.org/html/2606.00279v2) (Jun 2026).
- Shi, [Beyond atol and rtol: Sound Test Oracles for Low-Precision GPU Kernels (numoracle)](https://arxiv.org/pdf/2610.38983v2) (Nov 2026): truncation charge and per-GPU block fit.
- Mazumder, Calotoiu and Hoefler, [FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have](https://arxiv.org/pdf/2609.37693) (Sep 2026): what exact emulation needs from the accumulator.
- [Triton Gluon `warpgroup_mma`](https://triton-lang.org/main/gluon/api/generated/triton.experimental.gluon.language.nvidia.hopper.warpgroup_mma.html): `max_num_imprecise_acc`.
- [PyTorch forum: `use_fast_accum` in `torch._scaled_mm`](https://discuss.pytorch.org/t/what-does-the-use-fast-accum-option-do-in-torch-scaled-mm/208719): the cuBLASLt flag explained.
- AMD, [FP8 GEMM Optimization on CDNA 4](https://rocm.blogs.amd.com/software-tools-optimization/cdna4-gemm-kernels/README.html) (Mar 2026): FP32 accumulation on MI355X, no bit-level detail.

## ***Related Notes***
---
*Accumulation numerics sits between the tensor-core hardware, number formats, error analysis and reproducibility.*

- [[Tensor Cores]] — The units themselves: shapes, generations, `wgmma` and `tcgen05`.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The input formats and block scales whose sums this note is about.
- [[Rounding-Error Analysis for GPU Kernels]] — Turning $N$, $F$ and truncation into error bounds.
- [[Reproducible Floating-Point Summation]] — Why fixed-point windows break cross-GPU bit reproducibility.
- [[Deterministic and Batch-Invariant Kernels]] — Fixing the order across MMAs in software.
- [[Floating-Point Emulation on Tensor Cores]] — Ozaki schemes that depend on exact accumulation.
- [[Stochastic Rounding on GPUs]] — Unbiased rounding for conversions, not for the MMA's sum.
- [[Correctness Checking for Generated Kernels]] — Tolerances that must charge for truncation.
- [[Blackwell Architecture]] — The generation that widened FP8 accumulation.
- [[Vera Rubin Architecture]] — The next generation, not yet measured.
- [[Warp Specialization]] — Hiding promotion work behind MMA warpgroups.
- [[Tiled Matrix Multiplication (GEMM)]] — How MMAs chain along K.
- [[Persistent Kernels and Stream-K]] — Split-K and its effect on summation order.
- [[Triton]] — Where `BLOCK_K` and `tl.dot` decide promotion.
- [[CUTLASS and CuTe]] — Production FP8 GEMMs with promotion.
- [[cuBLAS and cuDNN]] — `FAST_ACCUM` and library defaults.
- [[PTX and SASS]] — Checking which instruction you really got.
- [[ROCm and HIP]] — AMD's MFMA units, with different rounding.
- [[GPU Microbenchmarking]] — The test-vector style of reverse engineering.
- [[Low-Precision Training]] — FP8 training recipes that depend on promotion.
- [[Quantization]] — Model-side low-precision formats.
- [[Floating-Point Semantics]] — IEEE rounding modes for contrast.
- [[Floating-Point Error Analysis Tools]] — Sound and probabilistic error-bound tools.
- [[Numerics of Normalization and Softmax Kernels]] — The other biased error in attention: BF16 rounding of the softmax-times-V product.
