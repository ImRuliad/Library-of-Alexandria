---
tags:
  - gpu-programming
  - kernels
  - compression
  - lossless
  - bf16
  - entropy-coding
  - ans
  - huffman
  - llm-inference
  - llm-training
  - cuda
aliases:
  - Lossless LLM Compression
  - Lossless Weight Compression
  - BF16 Exponent Coding
  - DFloat11
  - ZipServ
  - ZipGEMM
status: complete
sources:
  - https://arxiv.org/html/2504.11651v3
  - https://neurips.cc/virtual/2025/poster/115225
  - https://pypi.org/project/dfloat11/
  - https://pypi.org/project/vllm-df11/
  - https://arxiv.org/html/2603.17435
  - https://www.cse.ust.hk/~weiwa/papers/zipserv-asplos26.pdf
  - https://arxiv.org/pdf/2606.15789
  - https://arxiv.org/html/2411.05239v2
  - https://arxiv.org/html/2410.20650v1
  - https://arxiv.org/html/2508.19263v1
  - https://arxiv.org/pdf/2604.27844
  - https://arxiv.org/pdf/2604.17172
  - https://arxiv.org/html/2605.01708
  - https://arxiv.org/html/2610.22179
  - https://arxiv.org/html/2610.38210
  - https://arxiv.org/html/2611.09424
  - https://developer.nvidia.com/blog/cut-checkpoint-costs-with-about-30-lines-of-python-and-nvidia-nvcomp/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Redundancy Lives in a BF16 Number|Where the Redundancy Lives in a BF16 Number]]
    - [[#Worked Example - Exponent Entropy of a Gaussian Weight|Worked Example: Exponent Entropy of a Gaussian Weight]]
    - [[#Variable-Length vs Fixed-Length Codes|Variable-Length vs Fixed-Length Codes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Decoupled Decode - DFloat11|Decoupled Decode: DFloat11]]
    - [[#ANS Decode Fused Into GEMM Tiles|ANS Decode Fused Into GEMM Tiles]]
    - [[#Tensor-Core-Aware Fixed Codes - ZipServ|Tensor-Core-Aware Fixed Codes: ZipServ]]
    - [[#Decoding a Tile in CUDA|Decoding a Tile in CUDA]]
    - [[#Worked Example - The Speedup Ceiling in Decode|Worked Example: The Speedup Ceiling in Decode]]
    - [[#Training - Activations, Weights and Optimizer State|Training: Activations, Weights and Optimizer State]]
    - [[#Compressed Collectives - ZipCCL and UCCL-Zip|Compressed Collectives: ZipCCL and UCCL-Zip]]
    - [[#Why FP8 and FP4 Leave Little to Win|Why FP8 and FP4 Leave Little to Win]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A BF16 weight spends 8 bits on its exponent, but the exponent carries only about 2.5 to 2.6 bits of information. Coding just that field shrinks LLM weights, activations and gradients to about 68 to 72% of their size with every bit preserved, and the GPU problem is decoding it fast enough that the saved bandwidth is not spent on the decoder.*

- **The one idea.** Sign and mantissa bits look random; the exponent is heavily skewed because trained tensors are roughly bell-shaped. DFloat11 measured "only about 2.6 bits of actual information" in the 8-bit exponent and about 40 of 256 values in use ([DFloat11](https://arxiv.org/html/2504.11651v3)). Entropy-code the exponent, keep the other 8 bits raw, and BF16 drops to about 10.8 to 11.3 bits per value.
- **Three kernel designs.** (1) **Decoupled:** decompress a whole transformer block to HBM, then run normal GEMMs (DFloat11). (2) **Fused variable-length:** decode per-tile ANS streams into shared memory inside the GEMM (Tan et al., Jun 2026). (3) **Fused fixed-length:** a 3-bit code per exponent, laid out in tensor-core fragment shapes so decode is bit tricks and `popc` (ZipServ, ASPLOS '26).
- **When it pays.** Batch-1 decode is memory-bound, so fewer bytes per weight is up to $16/b$ faster if decode hides under the load; ZipServ's fused kernel averaged 1.31× over cuBLAS on RTX 4090 and 1.36× on L40S, while decoupled designs ran at 0.17 to 0.34× of cuBLAS ([ZipServ](https://arxiv.org/html/2603.17435)). Prefill is compute-bound: compression only buys capacity there. Freed memory turns into bigger batches: Mixtral-176B on 4 A100s went from batch 20 to 95 and 241 to 391 tokens/s ([Tan et al.](https://arxiv.org/pdf/2606.15789)).
- **Beyond weights.** The same exponent trick compresses activations kept for backward (LCT: 24.6% lower peak memory for 7.2% step time) and bytes on the wire in collectives (ZipCCL: up to 1.35× faster communication, 1.16 to 1.18× end-to-end training) ([LCT](https://arxiv.org/html/2610.22179), [ZipCCL](https://arxiv.org/pdf/2604.27844)).
- **The ceiling.** Lossless savings come from unused exponent range, so they shrink with fewer exponent bits: about 1.45 to 1.5× for BF16, about 1.1 to 1.3× for FP8, and essentially nothing for FP4 values ([Heilper & Singer](https://arxiv.org/html/2508.19263v1), [NVIDIA](https://developer.nvidia.com/blog/cut-checkpoint-costs-with-about-30-lines-of-python-and-nvidia-nvcomp/)). Parent note for codecs and nvCOMP: [[GPU Data Compression]].

## ***The Problem***

---

*Serving and training LLMs is limited by bytes: HBM capacity sets how big a model and batch fit, and HBM or network bandwidth sets how fast weights and tensors move. Lossy quantization attacks both but changes the model; lossless compression attacks both and changes nothing, if the decoder is fast.*

- **Decode is a bandwidth problem.** Generating one token at batch 1 reads every weight once and does about 2 FLOPs per weight, far below the [[Roofline Model and Arithmetic Intensity|ridge point]]. Time per token is roughly model bytes divided by HBM bandwidth, so cutting bytes cuts time almost one for one.
- **Capacity is a hard wall.** Llama 3.1 405B in BF16 is 811.71 GB, more than one 8×80 GB node; DFloat11 shrinks it to 551.22 GB so it runs on one node ([DFloat11](https://arxiv.org/html/2504.11651v3)). Below the wall, every freed gigabyte becomes [[KV Cache]] and batch size.
- **Training is a memory and network problem.** Activations saved for the backward pass, optimizer state and gradients dominate memory; all-to-all, all-gather and reduce-scatter traffic dominate multi-node step time (see [[Distributed Training]]).
- **Lossy fixes have a price.** [[Quantization]] to FP8 or FP4 changes values, so it needs calibration and evaluation, and some workloads (reference serving, RL weight sync, reproducible research, training itself) want bit-exact tensors.
- **General codecs don't fit.** Byte-oriented Zstd or LZ4 find few repeats in float tensors; ZipNN found "the random repetitions found by the LZ phase are naturally short" and chose to "forgo the LZ compression part" ([ZipNN](https://arxiv.org/html/2411.05239v2)). And a decoder that runs at a fraction of HBM bandwidth makes a memory-bound kernel slower, not faster.

## ***Foundations***

---

*Everything rests on two facts: only the exponent field is compressible, and how you code it (variable-length near the entropy, or fixed-length for random access) decides how the GPU decodes it.*

### Where the Redundancy Lives in a BF16 Number

BF16 is 1 sign bit, 8 exponent bits and 7 mantissa bits; it keeps FP32's range with less precision (see [[Low-Precision Formats - FP8, FP4 and MX]]).

| Field | Bits | Information in LLM weights | What lossless codecs do |
|---|---|---|---|
| Sign | 1 | ~1 bit, "incompressible" | Store raw |
| Mantissa | 7 | Close to 7 bits | Store raw |
| Exponent | 8 | About 2.6 bits; ~40 of 256 values appear | Entropy-code |

Sources: [DFloat11](https://arxiv.org/html/2504.11651v3), [NeuZip](https://arxiv.org/html/2410.20650v1).

Why is the exponent skewed? The exponent is $\lfloor \log_2 |w| \rfloor$, the "power-of-two bucket" (binade) a value falls in. Trained weights, activations and gradients cluster around zero with a scale $\sigma$, so most values land in a handful of binades just below $\sigma$, and binades far away are almost empty. ZipCCL leans on exactly this: assuming $w \sim \mathcal{N}(0, \sigma^2)$, it derives the best starting exponent for an 8-wide window as $x_{\text{opt}} \approx \log_2 \sigma - 5.35$, from `torch.std` alone ([ZipCCL](https://arxiv.org/pdf/2604.27844)).

The bound comes from Shannon entropy. If exponent value $e$ occurs with probability $p_e$,

$$H(E) = -\sum_e p_e \log_2 p_e, \qquad b_{\min} = 1 + 7 + H(E), \qquad r_{\max} = \frac{16}{b_{\min}}$$

In plain words: $H(E)$ is the average number of bits a perfect code needs per exponent; add the 8 raw bits to get the fewest bits per BF16 value any lossless code can reach; 16 divided by that is the best possible ratio.

### Worked Example - Exponent Entropy of a Gaussian Weight

Take $w \sim \mathcal{N}(0, 1)$ (the scale does not matter; it only shifts which binades are used). The probability of binade $k$ is $P(2^k \le |w| < 2^{k+1})$. Computing it directly (this note's own calculation):

| Binade $k$ | Range of $\|w\|$ | Probability |
|---|---|---|
| −1 | [0.5, 1) | 0.300 |
| 0 | [1, 2) | 0.272 |
| −2 | [0.25, 0.5) | 0.186 |
| −3 | [0.125, 0.25) | 0.098 |
| −4 | [0.0625, 0.125) | 0.050 |
| 1 | [2, 4) | 0.045 |
| −5 | [0.031, 0.0625) | 0.025 |
| All others | | 0.025 |

- **Entropy.** $H(E) \approx 2.54$ bits, so $b_{\min} \approx 10.54$ bits and $r_{\max} \approx 1.52$×. Real LLM weights measure close to this: DFloat11 reports about 2.6 bits, and ZipServ quotes a bound of about 10.6 bits per element, "about 1.51×" ([ZipServ](https://arxiv.org/html/2603.17435)).
- **Top 7 binades** hold 97.5% of values, and they are consecutive. That is why a fixed 3-bit code (7 values plus an escape) works.
- **Top 15 binades** hold 99.98%. That is why 4-bit codes (SplitZip) almost never escape.

### Variable-Length vs Fixed-Length Codes

| | Variable-length (Huffman, ANS) | Fixed-length window (3-bit or 4-bit) |
|---|---|---|
| Bits per BF16 | Within 0.01 to 0.2 bits of $b_{\min}$ | $8 + k + (1 - c_k)\cdot 8$ for a $k$-bit code covering fraction $c_k$ |
| Gaussian example | ~10.6 to 10.8 | 3-bit: $11 + 0.025 \times 8 \approx 11.2$; 4-bit: ~12.0 |
| Random access | No: element $i$'s position depends on all earlier code lengths | Yes: element $i$ is at bit $i \cdot k$, escapes found by `popc` |
| GPU decode | Needs interleaved streams, gap arrays or per-tile substreams | Bitwise ops, no tables, warp-uniform |
| Used by | DFloat11 (Huffman), NeuZip, Tan et al., MINE (ANS), LCT (bounded Huffman) | ZipServ, ZipCCL (3-bit), SplitZip (4-bit), GAAC (3/4-bit modes) |

The ~0.6-bit gap (11.2 vs 10.6) is the price of random access. Most 2026 inference kernels pay it, because the decoder has to keep up with tensor cores. How Huffman and ANS decoders are parallelized is the subject of [[GPU Entropy Coding - Huffman and ANS Decoders]].

## ***How We Got Here***

---

*Exponent coding for floats is old (nvCOMP's typed ANS, DietGPU). What changed in 2024 to 2026 is the target: from files and checkpoints to weights in HBM, then into the GEMM itself, then into training memory and collectives.*

```mermaid
timeline
    title Lossless LLM tensor compression on GPUs
    2024 : NeuZip (Oct) ANS on exponents for training memory : ZipNN (Nov) exponent Huffman for model files
    2025 : DFloat11 (Apr) Huffman weights decoded on GPU per block : vllm-df11 plugin (Sep) : Heilper and Singer (Aug) FP8 and FP4 analysis : DFloat11 at NeurIPS 2025
    2026 : ZipServ at ASPLOS (Mar) fused 3-bit decode-GEMM : ZipCCL and UCCL-Zip (Apr) compressed collectives : SplitZip (May) 4-bit KV transfer : Tan et al (Jun) ANS fused into GEMM tiles : LCT and GAAC (Oct) training tensors and KV : MINE (Nov) entropy-coded quantized weights
```

- **Model files (2024).** ZipNN (IBM) separated the exponent stream and Huffman-coded it alone, reaching about 66% of size for BF16 models and 83% for FP32, with 1.15 GB/s compression and 1.65 GB/s decompression on one CPU thread and up to 80 GB/s decompression on 16 Xeon workers. All results are on CPUs; the paper notes its small independent chunks would suit GPUs but does not evaluate one ([ZipNN](https://arxiv.org/html/2411.05239v2)).
- **Training memory (2024).** NeuZip ANS-coded exponents and kept weights compressed, decompressing one layer at a time ("the entire network is never fully decompressed at any point in time"). With LOMO it cut Llama-3 8B training from 30.97 GiB to 15.25 GiB, but speed fell from 0.78 to 0.45 iterations/s ([NeuZip](https://arxiv.org/html/2410.20650v1)). That throughput cost is the theme every later paper attacks.
- **Weights on the GPU (2025).** DFloat11 made BF16 exponent decoding fast enough for inference with shared-memory lookup tables and block-level batching, published at NeurIPS 2025 ([poster](https://neurips.cc/virtual/2025/poster/115225)), with a pip package (0.5.0, Aug 24, 2025, which added the compression tool) and a vLLM plugin (`vllm-df11` 0.0.1, Sep 12, 2025) ([PyPI](https://pypi.org/project/dfloat11/), [vllm-df11](https://pypi.org/project/vllm-df11/)).
- **Into the GEMM (2026).** ZipServ argued any decoupled design loses to plain cuBLAS in the memory-bound regime, and fused a fixed 3-bit code into the GEMM; Tan et al. fused variable-length ANS instead. Both never write decompressed weights to HBM, the [[Kernel Fusion]] argument applied to decompression.
- **Activations and the wire (2026).** ZipCCL and UCCL-Zip compressed collective traffic; SplitZip and GAAC applied fixed codes to the KV cache; LCT brought GPU-friendly coding to activations and optimizer state during training.

## ***How It Works***

---

*Each design answers one question differently: where does the decompressed weight live (HBM, shared memory or registers), and how does a thread find its bits in a variable-length stream?*

### Decoupled Decode - DFloat11

DFloat11 Huffman-codes exponents and leaves sign and mantissa as raw bytes ([DFloat11](https://arxiv.org/html/2504.11651v3)).

- **Lookup tables that fit in SRAM.** Huffman codes reach 24 to 32 bits, which would need a $2^{32}$-entry table. DFloat11 cuts the code tree into subtrees of height 8, each a 256-entry table; 4 to 8 tables fit in at most $(8+1)\times 256$ bytes of [[Shared Memory and Bank Conflicts|shared memory]]. Unused exponent values 240 to 255 act as pointers to the next table.
- **Finding your start.** Each thread decodes 8 bytes of the bit stream. A 5-bit-per-thread "gap array" stores where the first full code begins in that thread's bytes, solving the variable-length problem with a little metadata.
- **Two phases.** Phase 1 decodes and only counts how many values each thread produced; a Blelloch [[Parallel Reduction and Scan|prefix sum]] turns counts into output positions. Phase 2 decodes again and writes through a shared-memory buffer for [[Memory Coalescing|coalesced]] HBM stores. Decoding twice is cheaper than storing per-value positions.
- **Block-level batching.** All matrices in a transformer block are decompressed in one launch just before that block runs, because a single small matrix cannot fill the GPU.

**Results.** 67.6 to 69.5% of original size (10.8 to 11.1 bits per weight), outputs bit-identical (same MMLU, perplexity, and pixel-identical diffusion images), 2.3 to 46.2× higher throughput than CPU offloading, decompression up to 20.97× faster than nvCOMP's ANS, and 5.70 to 14.86× longer generation in a fixed memory budget. The cost: a full BF16 copy of one block is materialized in HBM each step, so the kernel reads the compressed weights, writes them out decompressed, then the GEMM reads them again.

### ANS Decode Fused Into GEMM Tiles

Tan, Chen, Alonso, Wong and He (arXiv, Jun 14, 2026) keep the near-entropy rate of ANS but decode inside the GEMM ([arXiv 2606.15789](https://arxiv.org/pdf/2606.15789)).

```mermaid
flowchart LR
    subgraph HBM
        A["Per-tile rANS bitstreams<br/>+ tile offset table"]
    end
    subgraph SM["One SM (thread block)"]
        T["Decode table<br/>(shared memory, per layer)"]
        P["Warp 0: producer<br/>32 lanes, 32 rANS states"]
        R["4-stage shared-memory<br/>ring of decoded BF16 tiles"]
        C["Warps 1..N: consumers<br/>tensor-core MMA"]
    end
    A -->|"coalesced renorm reads"| P
    T --> P
    P -->|"tile k"| R
    R -->|"tile k-1"| C
    C --> O["Output tile to HBM"]
```

*The decoded weights only ever exist in shared memory; HBM sees compressed bytes going in and results coming out.*

- **Tile-aligned streams.** Each weight matrix is split into tiles matching the GEMM tile; each tile is an independent rANS bitstream with its own start state, sharing one codebook per layer, plus an offset table. Metadata costs 0.0024 to 0.0173 bits per weight.
- **Warp specialization.** Warp 0 decodes tile $k$ while the other warps run tensor-core MMAs on tile $k-1$, synchronized by shared-memory atomic flags (the [[Warp Specialization]] pattern, with a decoder in place of a TMA producer). Inside a tile, each of the 32 lanes runs its own rANS state over a substream.
- **Rate.** The coder lands "typically within 0.01–0.05 bits" of the entropy bound, BF16 being the worst case at 0.1 to 0.2 bits above.
- **Speed.** On A100, "within about 1.0×–1.1× of CUTLASS at larger batch sizes"; on H200 "up to about 1.2×" faster, and about 6 to 7× DFloat11's throughput. At small batches the decoder is the bottleneck.
- **End to end (SGLang, A100).** Qwen-14B throughput 548 → 651 tokens/s at sequence length 2048; Mixtral-176B on four A100s, batch 20 → 95 and 241 → 391 tokens/s at length 1024, while per-token latency (TPOT) rose from 110 to 170 ms. The win is capacity turned into batch, paid for in latency.

### Tensor-Core-Aware Fixed Codes - ZipServ

ZipServ (Fan et al., HKUST, ASPLOS '26) gives up about 0.7 bits per weight to make decoding look like tensor-core operand loading ([ZipServ](https://arxiv.org/html/2603.17435)).

**The TCA-TBE format** (Tensor-Core-Aware Triple Bitmap Encoding):

- **3-bit code per weight.** The 7 most frequent exponents in a layer are numerically consecutive in 99.6% of studied matrices, so codes 001 to 111 mean "BaseExp + code". Code 000 means fallback: that weight is stored as a full BF16 value in a separate buffer.
- **Three bitmaps per 8×8 tile.** One 64-bit bitmap per bit-plane of the code, plus a packed sign-mantissa byte buffer for in-range weights and the fallback buffer.
- **Tile hierarchy matching hardware.** 8×8 FragTiles, 16×16 TensorCoreTiles (matching `mma.m16n8k16`), 64×64 BlockTiles, with fragments stored in the register layout the [[Tensor Cores]] expect, so a decoded value is already where the MMA wants it.
- **Rate.** "An average of 11.3 bits per element", against a bound of $8 + 2.6 = 10.6$ bits. Measured weight footprints: 72.4% (Llama-3.1-8B, 14.96 → 10.83 GB), 71.3% (Mistral-24B), 71.1% (Llama-3.1-70B, 131.56 → 93.52 GB).

**ZipGEMM.** "Load-compressed, compute-decompressed": [[TMA and Asynchronous Copies|async copies]] bring compressed tiles into shared memory, each thread decodes its fragment into registers, and the values feed `mma` directly; decompressed weights never reach global memory. A two-level pipeline (tile-level double buffering plus slice-level interleaving) overlaps decode with tensor-core work, with split-K tiling for skinny decode GEMMs.

**Stage-aware serving.** Decode (memory-bound) uses ZipGEMM. Prefill (compute-bound) decompresses to global memory and calls cuBLAS, costing "~4%/2% of the GEMM time at N = 8192/16384".

| Kernel vs cuBLAS (average) | RTX 4090 | L40S |
|---|---|---|
| ZipGEMM | **1.31×** (peak 1.71×) | **1.36×** (peak 2.21×) |
| DFloat11 decompress + GEMM | 0.28× | 0.34× |
| nvCOMP + GEMM | 0.19× | 0.23× |
| DietGPU + GEMM | 0.17× | 0.20× |

End to end it averaged 1.22× vLLM's throughput with 17.6% lower latency. Two caveats from the paper itself: DFloat11's compressor was not available, so its numbers were scaled from block latency; and on A100 and H800, whose tensor cores are much faster relative to bandwidth, ZipGEMM "may not always match the highly optimized cuBLAS baseline".

### Decoding a Tile in CUDA

A simplified sketch of decoding one TCA-TBE-style 8×8 tile, one warp per tile, two weights per lane. It illustrates the technique ZipServ describes (bitmaps, base exponent, `popc` for offsets); it is not ZipServ's code.

```cpp
#include <cuda_bf16.h>

// One warp decodes one 8x8 tile (64 BF16 weights); each lane rebuilds 2 of them.
__device__ void decode_tile(const uint64_t bm[3],       // bit-planes of the 3-bit codes
                            const uint8_t*  signmant,   // sign+mantissa bytes of in-range weights
                            const uint16_t* fallback,   // full BF16 bits of code-000 weights
                            uint8_t base_exp,           // exponent just below the 7-value window
                            __nv_bfloat16 out[2]) {
  int lane = threadIdx.x & 31;
  uint64_t inrange = bm[0] | bm[1] | bm[2];             // bit set where code != 000
  for (int j = 0; j < 2; ++j) {
    int i = lane * 2 + j;                               // this element's index in the tile
    uint32_t code = ((bm[0] >> i) & 1) | (((bm[1] >> i) & 1) << 1) | (((bm[2] >> i) & 1) << 2);
    uint64_t before = (i == 0) ? 0 : (~0ull >> (64 - i));   // mask of elements 0..i-1
    uint16_t bits;
    if (code) {
      uint8_t sm = signmant[__popcll(inrange & before)];    // my rank among in-range weights
      uint16_t e = base_exp + code;                         // exponent rebuilt by addition
      bits = ((sm & 0x80) << 8) | (e << 7) | (sm & 0x7F);   // sign | exponent | mantissa
    } else {
      bits = fallback[__popcll(~inrange & before)];         // my rank among fallbacks
    }
    out[j] = __ushort_as_bfloat16(bits);
  }
}
```

- **`bm[3]`:** bit $i$ of plane $p$ is bit $p$ of element $i$'s code, so three 64-bit words describe all 64 codes; every lane reads the same three words (a broadcast).
- **`inrange`:** OR of the planes is 1 wherever the code is non-zero, i.e. the exponent is in the window.
- **`code = ...`:** pull this element's three code bits out of the three planes.
- **`before`:** a mask of the elements ahead of $i$ in the tile; for $i = 0$ it is empty.
- **`__popcll(inrange & before)`:** counts in-range elements before $i$, which is exactly $i$'s slot in the packed sign-mantissa buffer. This is the random-access trick a variable-length code lacks: one population count replaces a scan.
- **`e = base_exp + code`:** no lookup table, just an add, because the 7 exponents are consecutive.
- **`bits = ...`:** reassemble BF16 as sign (bit 15), exponent (bits 7 to 14), mantissa (bits 0 to 6).
- **`fallback[...]`:** rare out-of-window weights come back whole, located by counting earlier fallbacks.
- **The `if`.** Written as a branch for readability; it is short enough to compile to predicated selects, and ZipServ describes its real decoder as branch-free and warp-uniform. In a real kernel the outputs go straight into MMA fragment registers instead of an array (see [[Warp Divergence and Warp-Level Primitives]] for `popc` and ballot patterns).

### Worked Example - The Speedup Ceiling in Decode

At batch 1, time per token is about $t \approx \text{bytes}/B_{\text{HBM}}$. With compression and a perfectly hidden decoder,

$$\text{speedup}_{\max} = \frac{\text{bytes}_{\text{BF16}}}{\text{bytes}_{\text{comp}}} = \frac{16}{b}$$

In plain words: if the decoder costs nothing visible, a memory-bound layer speeds up by the compression ratio and no more.

Llama-3.1-8B weights, ZipServ's measured sizes, on an H100 SXM at 3.35 TB/s ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)):

| | Weight bytes | Floor time per token | Speedup |
|---|---|---|---|
| BF16 | 14.96 GB | $14.96 / 3350 \approx 4.47$ ms | 1.00× |
| TCA-TBE (3-bit) | 10.83 GB | $10.83 / 3350 \approx 3.23$ ms | 1.38× ceiling |
| Entropy bound (10.6 bits) | ≈ 9.9 GB | ≈ 2.96 ms | 1.51× ceiling |

ZipServ's measured 1.31× kernel average on RTX 4090 is close to the 1.38× ceiling, which says its decoder is mostly hidden. DFloat11's decoupled path cannot approach the ceiling: it reads 10.8-bit data, writes 16-bit data and reads it again, about $10.8 + 16 + 16 = 42.8$ bits of traffic per weight against 16 for plain BF16, which is why ZipServ measured it at 0.28 to 0.34× of cuBLAS. Decoupled decode is a capacity tool, not a speed tool.

### Training - Activations, Weights and Optimizer State

LCT (Losslessly Compressed Tensors; Zhu, Sun, Liò and Yu, Cambridge and Oxford, Oct 2026) applies exponent coding to everything that sits in memory during training ([LCT](https://arxiv.org/html/2610.22179)).

- **What it compresses.** Weights between uses, activations cached for backward (compressed in forward, rebuilt in backward), and optimizer momentum (SGD-M, Adam, Muon). Gradients are not listed.
- **Code.** Exponent byte entropy-coded with bounded Huffman (prefixes capped at 8 bits, escape plus 8-bit literal for rare exponents), sign-fraction byte raw. Codebooks are precomputed from a chosen distribution (Gaussian, Laplace, power-law or Gamma) and shifted at runtime by a sampled exponent center, so no per-tensor histogram is built. Blocks are split into 256 parallel streams; Triton kernels encode and decode.
- **Fused optimizer steps.** Compute then encode in one kernel, cutting an SGD update's traffic from about $16N$ to about $8N$ bytes, and 1.64 to 2.56× faster for compressed-output operations than decompress-compute-compress.
- **Results.** NanoGPT (162M, RTX 3090): activation compression cut peak memory from 16,058 to 12,103 MiB (24.6%) for 7.2% more step time, with validation loss 3.27978 vs 3.27981. Qwen3-4B full fine-tuning: 22 to 24% lower peak memory for 6.7 to 8.0% more step time, and 3.5× the longest sequence before out-of-memory. Effective ratio with activations, weights and momentum compressed: 1.342×. Codec: 1 GiB encoded in 2.454 ms, peak 395.5 GiB/s.

This is a cheaper alternative to activation recomputation: instead of re-running forward work, you pay a codec pass and keep every bit. NeuZip did the same for weights in 2024, but at a 42% speed loss ([NeuZip](https://arxiv.org/html/2410.20650v1)).

### Compressed Collectives - ZipCCL and UCCL-Zip

Activations, gradients and parameters crossing the network are BF16 tensors too, so the exponent trick shrinks collective traffic (see [[Multi-GPU Communication - NVLink and NCCL]]).

| | ZipCCL (Lin et al., Apr 2026) | UCCL-Zip (Ma et al., 2026) |
|---|---|---|
| Code | Fixed 3-bit exponent code, window chosen from $\sigma$ | ANS on 8-bit exponent symbols (extends DietGPU); FP8 by packing two values |
| Fusion | Custom CUDA kernels in a drop-in NCCL-compatible library; column-major shared layout cuts bank conflicts from 32-way to 4-way | Compression writes straight into NCCL's FIFO buffer; per-block frequency tables; one global-memory pass instead of three (costs ~4.5% ratio) |
| Collectives | All-to-all (MoE expert parallelism), all-gather (FSDP); reduce-scatter as zipped all-to-all plus local reduce | P2P, send/recv, all-to-all, two-shot all-reduce |
| Ratio | Original volume 1.33× the compressed (Qwen3 MoE) | BF16 activations 0.679, weights 0.675, FP32 gradients 0.848 (GLM4-9B) |
| Speedups | Up to 1.35× faster communication; 1.16 to 1.18× end-to-end training (64 RTX A6000, 200 Gb/s); 1.13× on 16 H800 | Up to 52.9% on 1 GB P2P over EFA (H200); all-to-all ~18% above 32 MB; up to 47.5% RL weight sync; KV transfer latency −30.1% |
| Loses when | Native reduce-scatter was faster on their platform | NVLink ("negative gains"); ring all-reduce (compress-decompress at every hop) |

Sources: [ZipCCL](https://arxiv.org/pdf/2604.27844), [UCCL-Zip](https://arxiv.org/pdf/2604.17172). The pattern matches the parent note's rule $\min(B_{\text{comp}}, rB_{\text{link}}, B_{\text{dec}})$: compression helps on 200 to 400 Gb/s NICs and loses on NVLink, where the codec is slower than the wire. ZipCCL and ZipServ share authors (Pan, Fan, Chu), and both use the same 3-bit window idea for weights and for traffic.

### Why FP8 and FP4 Leave Little to Win

The only compressible field is the exponent, and the saving is at most (exponent bits − exponent entropy). With $e$ exponent bits out of a $w$-bit format:

$$r_{\max} \approx \frac{w}{w - (e - H(E))}$$

In plain words: narrower formats have fewer wasted exponent bits to recover, and quantization scales them to use their range, so $H(E)$ rises toward $e$.

| Format | $w$ / $e$ | Rough ceiling ($H \approx 2.5$) | Measured lossless |
|---|---|---|---|
| BF16 | 16 / 8 | $16/10.5 \approx 1.52$× | ~1.44 to 1.48× (DFloat11 67.6 to 69.5%; nvCOMP gANS 1.46 to 1.48×) |
| FP8 E5M2 | 8 / 5 | $8/5.5 \approx 1.45$× | ~1.43× (UCCL-Zip 70%); KV 1.25 to 1.30× (GAAC) |
| FP8 E4M3 | 8 / 4 | $8/6.5 \approx 1.23$× | ~1.30× (UCCL-Zip 77%); KV 1.09 to 1.14× (GAAC); SplitZip's top-8 code expands it |
| FP4 E2M1 (MXFP4, NVFP4) | 4 / 2 | ≤ 1.0 to 1.1× | Values "close to uniformly random": stored uncompressed; NVFP4 FP8 scale factors do compress |

Sources: [DFloat11](https://arxiv.org/html/2504.11651v3), [NVIDIA checkpoint blog](https://developer.nvidia.com/blog/cut-checkpoint-costs-with-about-30-lines-of-python-and-nvidia-nvcomp/), [UCCL-Zip](https://arxiv.org/pdf/2604.17172), [GAAC](https://arxiv.org/html/2610.38210), [SplitZip](https://arxiv.org/html/2605.01708), [Heilper & Singer](https://arxiv.org/html/2508.19263v1). The ceiling column is this note's back-of-envelope estimate using the Gaussian entropy from the worked example; UCCL-Zip's E4M3 figure beats it because its data was not range-scaled like quantized weights. NVIDIA's summary: FP8 training lowers ratios, and at NVFP4 "lossless compression adds negligible benefit".

**A contested exception: entropy-coding quantized integers.** Integer quantization (int4, AWQ) has no exponent, but its code values can still be skewed. Tan et al. claim int4 retains "only 0.6–1.0 bits of true entropy" and that "up to a 10× footprint reduction is theoretically achievable", while elsewhere putting AWQ-4 at only 1.1 to 1.3× above its bound ([arXiv 2606.15789](https://arxiv.org/pdf/2606.15789)); the paper does not reconcile these. MINE (ETH Zurich, Nov 2026) is a concrete data point: a tabled-ANS decoder fused into batch-1 matrix-vector products, running a 2.1-bit EntQuant Llama 3.1 8B at 2.24 (RTX 4060 Ti) and 3.43 (RTX 5090) effective bits per weight, 2.52× and 1.48× faster than the fastest baseline ([MINE](https://arxiv.org/html/2611.09424)). The lossless step there sits on top of a lossy one.

## ***Where It Is Now***

---

*As of late November 2026: lossless BF16 compression is a solved coding problem (about 1.45× is all there is) and an active kernel problem. Fused decode-GEMM kernels beat cuBLAS on bandwidth-starved GPUs, collectives gain on NICs but not NVLink, and the frontier has moved to training tensors and to entropy-coding already-quantized models.*

- **Shipping software.** DFloat11 (NeurIPS 2025) is the most packaged: `dfloat11` 0.5.0 (Aug 24, 2025) with a compressor and pre-compressed Qwen 3, Gemma 3, Llama 3.1, FLUX.1 and Wan2.1 models, and `vllm-df11` 0.0.1 (Sep 12, 2025) for vLLM ≥ 0.9.0 ([PyPI](https://pypi.org/project/dfloat11/), [vllm-df11](https://pypi.org/project/vllm-df11/)). Neither package has had a newer release listed on PyPI since. MINE ships as an open-source vLLM plugin (Nov 2026). As far as this run found, all of them are plugins or research code, not built-in features of vLLM, SGLang, cuBLAS or CUTLASS.
- **Fused inference kernels (2026).** ZipServ (ASPLOS '26, Mar) for consumer and inference GPUs (RTX 4090, L40S, RTX 5090: 1.34× on Llama-3.1-8B); Tan et al. (Jun 2026) for A100 and H200 with near-entropy ANS. Gains shrink on data-center GPUs: ZipServ says ZipGEMM "may not always match the highly optimized cuBLAS baseline" on A100 and H800, and Tan et al. reach 1.0 to 1.2× of CUTLASS on A100 and H200, because fast tensor cores leave the decoder less time to hide.
- **NVIDIA's own tooling** covers lossless BF16 for checkpoints, not for weights in a live GEMM: nvCOMP's ANS `<f2` mode gives 1.46 to 1.48× on BF16 weights (Apr 2026), with nvCOMP 6.0 and nvCOMPDx 0.2.0 adding float8 and float32 modes. See [[GPU Data Compression]] for the library side.
- **Training (Oct 2026).** LCT shows 22 to 25% lower peak memory for 7 to 8% slower steps on RTX 3090-class GPUs, BF16 only, without GEMM fusion yet.
- **Communication (Apr 2026).** ZipCCL and UCCL-Zip give 1.1 to 1.5× on NIC-bound transfers and nothing or worse on NVLink.
- **KV cache (May to Nov 2026).** SplitZip decodes at 2,181.8 GB/s on H200 (2,607.4 on B200) with a 4-bit exponent code, 1.32× ratio; GAAC decodes inside attention on DGX Spark at 1.41×. KV-specific detail belongs in [[KV Cache]].
- **Low precision is eating the win.** With NVFP4 the default headline format on Blackwell and Rubin (see [[Low-Precision Formats - FP8, FP4 and MX]]), BF16-specific lossless tricks matter mostly for BF16 serving on memory-poor GPUs, for training state, and for anything that must stay bit-exact.

## ***Trade-offs & Open Problems***

---

*The core trade is rate against decode speed: every bit closer to the entropy costs serial work. The open questions are whether decoders can keep up with Blackwell-class tensor cores and whether anything is left once models ship in FP4.*

| Choice | Option A | Option B |
|---|---|---|
| Code | Variable-length (Huffman, ANS): ~10.6 to 10.8 bits, needs offsets or substreams | Fixed 3- or 4-bit window: ~11.2 to 12 bits, random access by `popc` |
| Where decoded data lives | HBM (decoupled): simple, any GEMM, extra traffic, a capacity tool | Shared memory or registers (fused): speed win, custom GEMM per arch and shape |
| Codebook | Per-tensor histogram: best rate, a pass over data | Calibrated or analytic (σ-based, distribution-based): no histogram, small rate loss |
| Phase | Decode (memory-bound): speed and capacity | Prefill and training GEMMs (compute-bound): capacity only, decode must be nearly free |
| Link | NIC-bound (100 to 400 Gb/s): compression wins | NVLink-class: codec becomes the bottleneck |

- **Decoder vs tensor cores.** Fused decode hides only while MMA time per tile exceeds decode time. Each generation raises tensor throughput faster than bandwidth, so the window narrows; ZipServ already concedes A100 and H800, and no paper yet reports a fused BF16 decode-GEMM on Blackwell B200 or Rubin.
- **Latency vs throughput.** Capacity gains turn into bigger batches, which raise throughput but also per-token latency (Mixtral-176B TPOT 110 → 170 ms in Tan et al.). For latency-bound serving, only the bandwidth term helps.
- **Integration cost.** Every design needs its own GEMM, its own format and its own engine plugin; ZipServ falls back to cuBLAS for prefill, LCT does not fuse into GEMMs, and none is in a mainline library.
- **Evaluation hygiene.** Papers compare against each other's kernels under different assumptions: ZipServ scaled DFloat11's numbers because its compressor was unavailable and wrote its own BF16 path for nvCOMP; Tan et al.'s abstract, text and table disagree on Qwen-14B gains. Treat cross-paper speedups as rough.
- **Open: lossless on top of lossy.** Whether entropy coding of int4 and 2-bit codes reaches the large ratios Tan et al. claim, or the modest ones MINE measures, is unsettled.
- **Open: hardware.** Blackwell's Decompression Engine handles LZ4, Snappy and Deflate, not exponent-split floats, and NVIDIA's Rubin material mentions only "adaptive compression" in the Transformer Engine for NVFP4 (see [[GPU Data Compression]]). A hardware exponent decoder in the load path would remove the decoder-vs-tensor-core race; nobody has announced one.

## ***Resources***

---

*Read DFloat11 for the core observation and the classic two-phase decoder, ZipServ for the fused fixed-code design, Tan et al. for fused ANS, then LCT and ZipCCL for training. Heilper and Singer is the reference for why FP8 and FP4 gain little.*

**Weights for inference**
- Zhang, Hariri, Zhong, Chaudhary, Sui, Hu & Shrivastava, [70% Size, 100% Accuracy: DFloat11](https://arxiv.org/html/2504.11651v3) (NeurIPS 2025; [poster](https://neurips.cc/virtual/2025/poster/115225)); [dfloat11 on PyPI](https://pypi.org/project/dfloat11/), [vllm-df11](https://pypi.org/project/vllm-df11/).
- Fan, Yu, Pan, Li, Luo, Wang, Wang & Chu, [ZipServ: Fast and Memory-Efficient LLM Inference with Hardware-Aware Lossless Compression](https://arxiv.org/html/2603.17435) (ASPLOS '26; [PDF](https://www.cse.ust.hk/~weiwa/papers/zipserv-asplos26.pdf)).
- Tan, Chen, Alonso, Wong & He, [Approaching Shannon Bound with Lossless LLM Weight Compression](https://arxiv.org/pdf/2606.15789) (Jun 2026).
- Schätzle & Püschel, [MINE: Entropy-coded Memory-efficient Inference for Large Language Models](https://arxiv.org/html/2611.09424) (Nov 2026).

**Model files and formats**
- Hershcovitch et al., [ZipNN: Lossless Compression for AI Models](https://arxiv.org/html/2411.05239v2) (IBM, 2024 to 2025).
- Heilper & Singer, [Lossless Compression of Neural Network Components: Weights, Checkpoints, and K/V Caches in Low-Precision Formats](https://arxiv.org/html/2508.19263v1) (Intel, Aug 2025).
- Glantz, Zhidkov & Taghavi, [Cut Checkpoint Costs with About 30 Lines of Python and NVIDIA nvCOMP](https://developer.nvidia.com/blog/cut-checkpoint-costs-with-about-30-lines-of-python-and-nvidia-nvcomp/) (Apr 2026).

**Training and communication**
- Hao, Cao & Mou, [NeuZip: Memory-Efficient Training and Inference with Dynamic Compression of Neural Networks](https://arxiv.org/html/2410.20650v1) (Oct 2024).
- Zhu, Sun, Liò & Yu, [LCT: Losslessly Compressed Tensors with GPU Friendly Execution for Training](https://arxiv.org/html/2610.22179) (Oct 2026).
- Lin, Pan, Fan, Shi & Chu, [ZipCCL: Lossless Compressed Communication Collectives for LLM Training](https://arxiv.org/pdf/2604.27844) (Apr 2026).
- Ma et al., [UCCL-Zip](https://arxiv.org/pdf/2604.17172) (2026).

**KV cache (adjacent)**
- Guo & Joshi, [SplitZip: Ultra Fast Lossless KV Compression for Disaggregated LLM Serving](https://arxiv.org/html/2605.01708) (2026).
- Guo, George & Joshi, [GAAC: Lossless KV Compression for Bandwidth-Efficient LLM Inference on Personal Devices](https://arxiv.org/html/2610.38210) (2026).

**Hardware numbers**
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) (3.35 TB/s HBM3 on SXM).

## ***Related Notes***

---

*Lossless tensor compression sits between the number formats, the GEMM kernels that consume weights and the links that move tensors.*

- [[GPU Data Compression]] — Parent note: nvCOMP, nvCOMPDx, the Blackwell Decompression Engine, and the codec-vs-link formula.
- [[GPU Entropy Coding - Huffman and ANS Decoders]] — How interleaved rANS, self-synchronizing Huffman and gap-array decoders run on GPUs.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The bit layouts that set how much exponent redundancy exists.
- [[Quantization]] — The lossy alternative, and the step lossless coding increasingly sits on top of.
- [[Tiled Matrix Multiplication (GEMM)]] — The kernel fused decoders live inside.
- [[CUTLASS and CuTe]] — The baseline Tan et al. measure against and build on.
- [[cuBLAS and cuDNN]] — ZipServ's baseline and its prefill fallback.
- [[Tensor Cores]] — Fragment layouts ZipServ's format mirrors.
- [[Warp Specialization]] — Producer warp decodes, consumer warps multiply.
- [[TMA and Asynchronous Copies]] — Loading compressed tiles into shared memory asynchronously.
- [[Kernel Fusion]] — Why decoding inside the consumer beats a separate decompress kernel.
- [[Shared Memory and Bank Conflicts]] — Where decode tables and decoded tiles live.
- [[Warp Divergence and Warp-Level Primitives]] — `popc` and ballot, the core of fixed-code decoding.
- [[Parallel Reduction and Scan]] — DFloat11's prefix sum for output positions.
- [[Memory Coalescing]] — Coalesced bit-stream reads and decoded-tile writes.
- [[Roofline Model and Arithmetic Intensity]] — Why batch-1 decode is memory-bound and gains from fewer bytes.
- [[Multi-GPU Communication - NVLink and NCCL]] — The collectives ZipCCL and UCCL-Zip compress.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Expert-parallel all-to-all, ZipCCL's main target.
- [[KV Cache]] — SplitZip and GAAC apply the same exponent codes to KV.
- [[LLM Serving]] — Where capacity becomes batch size and throughput.
- [[Distributed Training]] — Activation memory and collective traffic in training.
- [[Low-Precision Training]] — FP8 and FP4 training, which shrinks what lossless codecs can save.
