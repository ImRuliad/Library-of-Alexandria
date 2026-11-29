---
tags:
  - gpu-programming
  - kernels
  - compression
  - lossless
  - entropy-coding
  - huffman
  - ans
  - rans
  - tans
  - cuda
aliases:
  - GPU Huffman Decoding
  - GPU ANS Decoding
  - Parallel Huffman Decoding
  - Interleaved rANS
  - Self-Synchronizing Huffman
  - Gap Arrays
status: complete
sources:
  - https://arxiv.org/pdf/1311.2540
  - https://arxiv.org/pdf/1402.3392
  - https://ar5iv.labs.arxiv.org/html/1606.00519
  - https://dl.acm.org/doi/10.1145/3225058.3225076
  - https://researchr.org/publication/WeissenbergerS19/bibtex
  - https://github.imc.re/weissenberger/multians
  - https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf
  - https://arxiv.org/pdf/2010.10039
  - https://arxiv.org/pdf/2201.09118
  - https://ar5iv.labs.arxiv.org/html/2111.09219
  - https://arxiv.org/pdf/2306.12141
  - https://arxiv.org/pdf/2304.12557
  - https://github.com/RPrenger/dietgpu
  - https://arxiv.org/html/2504.11651v3
  - https://arxiv.org/html/2603.01915
  - https://arxiv.org/pdf/2606.15789
  - https://www.rfc-editor.org/rfc/rfc8878
  - https://docs.nvidia.com/cuda/nvcomp/release_notes.html
  - https://docs.nvidia.com/cuda/nvcomp/decompression_engine_faq.html
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Entropy, Huffman and ANS in Numbers|Entropy, Huffman and ANS in Numbers]]
    - [[#Canonical Huffman and Table Decoding|Canonical Huffman and Table Decoding]]
    - [[#tANS and rANS|tANS and rANS]]
    - [[#The Boundary Problem|The Boundary Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Five Ways to Find Where Work Starts|Five Ways to Find Where Work Starts]]
    - [[#Interleaved rANS and Recoil's Split Metadata|Interleaved rANS and Recoil's Split Metadata]]
    - [[#Self-Synchronizing Huffman Decoding|Self-Synchronizing Huffman Decoding]]
    - [[#Gap Arrays|Gap Arrays]]
    - [[#Lookup-Table Decoders in Shared Memory|Lookup-Table Decoders in Shared Memory]]
    - [[#Writing the Output - Count, Scan, Write|Writing the Output: Count, Scan, Write]]
    - [[#tANS on GPUs - multians and dtANS|tANS on GPUs: multians and dtANS]]
    - [[#Worked Example - How Fast Must the Decoder Be|Worked Example: How Fast Must the Decoder Be]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An entropy coder gives frequent symbols short codes, so its output is a bit stream where no symbol starts at a known place. Every GPU entropy decoder is, at heart, a trick for telling thousands of threads where their work begins without decoding everything before it.*

- **What it is.** The entropy stage of almost every compressor: Huffman (Deflate, JPEG, Zstd literals, cuSZ, DFloat11) and asymmetric numeral systems, ANS (nvCOMP's ANS, DietGPU, Zstd's FSE, Recoil). Huffman uses whole-bit codes; ANS reaches fractional bits per symbol at Huffman-like speed ([Duda](https://arxiv.org/pdf/1311.2540)).
- **The core difficulty.** A thread cannot know where codeword number 1,000,000 starts without the lengths of the 999,999 before it. The decoder is serial by construction.
- **The five fixes.** (1) Cut data into independent chunks (simple, costs ratio). (2) **Interleave** many coder states into one stream so a warp decodes 32 at once ([Giesen](https://arxiv.org/pdf/1402.3392)). (3) **Self-synchronize**: start anywhere, decode garbage briefly, and lock on ([Weißenberger & Schmidt](https://dl.acm.org/doi/10.1145/3225058.3225076)). (4) **Gap arrays / split metadata**: the encoder writes a few bits per segment saying where the first codeword starts ([Yamamoto et al.](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf), [Recoil](https://arxiv.org/pdf/2306.12141)). (5) Count, prefix-sum, then write, to place variable-count outputs.
- **The inner loop.** A table lookup in [[Shared Memory and Bank Conflicts|shared memory]] per symbol, a shift to advance the bit cursor, and warp ballots to share one [[Memory Coalescing|coalesced]] input stream.
- **Where it is now (Nov 2026).** Interleaved rANS is the throughput leader (nvCOMP 6.0 sped up ANS decode by up to 30% more on top of 5.3's up-to-2×). Huffman with gap arrays is what DFloat11 ships for LLM weights. Fixed-length codes are displacing both inside GEMM kernels, and tANS is back for decode inside sparse kernels.

---

## ***The Problem***

---

*Compression only helps a GPU if decompression is faster than the link it saves. Entropy decoding is the slowest, most serial stage of most codecs, so it decides whether compression pays at all.*

- **Huffman is the bottleneck in practice.** In cuSZ (error-bounded lossy compression for scientific data), Huffman decoding took over 83% of decompression time on the HACC dataset, and the original decoder ran at only about 24 to 59 GB/s on a V100 ([Rivera et al.](https://arxiv.org/pdf/2201.09118)).
- **The coarse fix starves the GPU.** cuSZ's first decoder split data into chunks of thousands of codewords, one thread per chunk. That gives few threads; making chunks smaller wastes space and hurts ratio (same paper).
- **Encoding is easier than decoding.** Encoding is a lookup per symbol plus a prefix sum of code lengths to find each output bit position, which parallelizes cleanly: cuSZ's revised encoder hit 314.6 GB/s on a V100 ([Tian et al.](https://arxiv.org/pdf/2010.10039)). Decoding has no such shortcut, because lengths are only known after decoding.
- **Parallelism fixed at encode time is wasteful.** If the encoder cuts the stream into 2,176 independent pieces for a GPU, a 16-core CPU client still pays that partition overhead; Recoil measured up to 23.54% larger files for the GPU-sized split ([Recoil](https://arxiv.org/pdf/2306.12141)).
- **Some practitioners give up on entropy coding.** FZ-GPU dropped cuSZ's Huffman stage because it has "substantial data dependencies" and "irregular memory access", replacing it with bitshuffle plus a zero-block encoder, for 4.2× average compression speedup over cuSZ on A100 ([FZ-GPU, HPDC '23](https://arxiv.org/pdf/2304.12557)). The same choice shows up in LLM kernels ([[Lossless Compression of LLM Weights and Activations]]).

---

## ***Foundations***

---

*Three ideas carry the whole note: why skewed data compresses, how a Huffman or ANS decoder turns bits back into symbols with one table lookup, and why nobody knows where a symbol starts.*

### Entropy, Huffman and ANS in Numbers

Shannon entropy is the floor on average bits per symbol for a source with probabilities $p_s$:

$$H = -\sum_s p_s \log_2 p_s$$

In plain words: a symbol with probability $p$ "deserves" $-\log_2 p$ bits. Huffman must round each code to a whole number of bits (at least 1); arithmetic coding and ANS can spend fractions.

**Worked example.** Two symbols with $p = 0.9$ and $0.1$ (think: "zero quantization code" vs "anything else").

| | Bits per symbol | Ratio vs raw 1 bit |
|---|---|---|
| Entropy $H = 0.9 \cdot 0.152 + 0.1 \cdot 3.322$ | 0.469 | 2.13× smaller |
| Huffman (codes `0` and `1`) | 1.000 | 1.00× (no gain) |
| ANS | ≈ 0.47 plus small overhead | ≈ 2.1× smaller |

Huffman gains nothing here, and ANS gets almost all of the 2.13× (arithmetic from the formula; the "fractional bits at Huffman speed" claim is the title of [Duda's ANS paper](https://arxiv.org/pdf/1311.2540)). With larger, flatter alphabets the gap shrinks: on BF16 exponents Huffman lands within about 0.01 to 0.2 bits of the floor ([[Lossless Compression of LLM Weights and Activations]]). This is why ANS dominates very skewed data and Huffman remains fine for byte-like alphabets.

### Canonical Huffman and Table Decoding

- **Tree decoding is slow.** Walking a binary tree one bit at a time is a dependent branch per bit, terrible for a [[Warp Divergence and Warp-Level Primitives|warp]].
- **Canonical codes.** If codes of each length are assigned consecutive values in symbol order, the codebook is fully described by the list of code lengths, and decoding needs no tree. cuSZ's GPU encoder builds a canonical codebook (plus "First" and "Entry" arrays) for exactly this reason ([Tian et al.](https://arxiv.org/pdf/2010.10039)).
- **Lookup tables.** If the longest code is $K$ bits, peek at the next $K$ bits and index a $2^K$-entry table that returns (symbol, length). One load decodes one symbol. This only works if $K$ is small: Zstd caps Huffman codes at 11 bits ([RFC 8878 §4.2.1](https://www.rfc-editor.org/rfc/rfc8878)), so its table has 2,048 entries.
- **Long codes need hierarchy.** LLM exponent codes reach 24 to 32 bits, so DFloat11 splits the tree into height-8 subtrees, each a 256-entry table, 4 to 8 of them in at most $(8+1)\times 256$ bytes of shared memory ([DFloat11](https://arxiv.org/html/2504.11651v3)).

### tANS and rANS

Both ANS variants keep the whole message in one integer **state** $x$ that the decoder carries from symbol to symbol ([RFC 8878 §4.1](https://www.rfc-editor.org/rfc/rfc8878) describes Zstd's FSE as "an entropy codec based on [ANS]" with "a state that is carried over between symbols").

| | rANS (range ANS) | tANS (tabled ANS, FSE) |
|---|---|---|
| Decode step | slot $= x \bmod M$, find symbol $s$, $x \leftarrow f_s \lfloor x/M \rfloor + \text{slot} - c_s$, then read bits if $x$ is too small | look up `T[x]` → (symbol, `nbits`, `base`); $x \leftarrow \text{base} + \text{read}(\text{nbits})$ |
| Work per symbol | one multiply, shift, small table | one table load, no multiply |
| Table size | slot-to-symbol, $M$ entries ($M = 2^{9..14}$) | one entry per state, often 1,024 to 4,096 |
| Used by | nvCOMP ANS, DietGPU, Recoil | Zstd sequences (FSE), multians, dtANS |

The rANS formulas are worked through in [[GPU Data Compression]]. In plain words: tANS precomputes the whole decode step into a table indexed by state, trading memory for arithmetic; rANS computes it, which keeps tables tiny and makes adaptive probabilities easier ([Recoil](https://arxiv.org/pdf/2306.12141) lists tANS's need for precomputed tables and its less cache-friendly access as reasons to prefer rANS).

### The Boundary Problem

Picture a 1 GB Huffman stream and 100,000 threads. Thread 50,000 is handed bit offset 4,000,000,000. Is that the first bit of a codeword, or bit 3 of a 7-bit codeword that started earlier? It cannot tell without decoding from the start. Every technique in How It Works answers that question differently:

- **Make it not matter:** cut the input into independently coded chunks.
- **Avoid it:** have many coders share one stream in a fixed round-robin order (interleaving), so the read position of every coder is computable from the previous step.
- **Detect it after the fact:** start anywhere and rely on the code resynchronizing.
- **Record it:** spend a few bits of metadata per segment saying where the first full codeword starts.

---

## ***How We Got Here***

---

*Huffman is from 1952 and was decoded serially for sixty years. GPU decoding became practical in 2014 to 2020 as three ideas arrived: interleaved ANS, self-synchronization, and gap arrays.*

```mermaid
timeline
    title Parallel entropy decoding on GPUs
    2013 : Duda's ANS paper (arXiv 1311.2540)
    2014 : Giesen - interleaved entropy coders
    2016 : Gompresso - sub-block offsets and length-limited Huffman on GPUs
    2018 : Weissenberger and Schmidt - self-synchronizing Huffman (CUHD)
    2019 : multians - self-synchronizing tANS
    2020 : Yamamoto et al. - gap arrays : cuSZ-era GPU Huffman encoder
    2021 : GPU JPEG decoding via self-synchronization
    2022 : Rivera et al. - optimized self-sync and gap-array decoders
    2023 : Recoil - split metadata for rANS : FZ-GPU drops Huffman
    2025 : DFloat11 - hierarchical-LUT Huffman for LLM weights
    2026 : nvCOMP 5.3 and 6.0 ANS speedups : ANS fused into GEMM : dtANS inside SpMV
```

- **ANS (2013 to 2014).** Duda's ANS gave "the speed of Huffman coding with compression rate of arithmetic coding" ([arXiv 1311.2540](https://arxiv.org/pdf/1311.2540)). Giesen showed many ANS coders could share one bitstream "without any additional metadata", which "enables use of SIMD instructions or even performing entropy coding on a GPU"; his paper sketches a GPU decoder using ballot plus prefix sum but benchmarks only CPU SIMD (2.15 to 2.79× over serial with 8-way SSE 4.1) ([Giesen, Feb 2014](https://arxiv.org/pdf/1402.3392)).
- **Chunking and offsets (2016).** Gompresso (Sitaridi et al., ICPP 2016) compressed blocks independently, then split each block's Huffman-coded token stream into sub-blocks of 16 sequences whose sizes are stored in the file header, so each thread computes its own start offset. It also limited Huffman codes to 10 bits so per-block decode tables fit on chip, at about 9% ratio cost on its matrix dataset. Both ideas, recorded offsets and length-limited tables, recur in every later decoder ([Gompresso](https://ar5iv.labs.arxiv.org/html/1606.00519)).
- **Self-synchronization (2018 to 2021).** Klein and Wiseman had observed that Huffman decoders started at the wrong bit realign, on average within fewer than 72 bits on practical data. Weißenberger and Schmidt turned this into a massively parallel decoder at ICPP 2018, then into tANS (multians, ICPP 2019) and full JPEG decoding, beating nvJPEG by up to 8.0× on A100 ([Rivera et al. summary](https://arxiv.org/pdf/2201.09118), [multians](https://researchr.org/publication/WeissenbergerS19/bibtex), [JPEG](https://ar5iv.labs.arxiv.org/html/2111.09219)).
- **Gap arrays (2020).** Yamamoto et al. (ICPP 2020) let the encoder record where codewords start, trading under 1.5% size for speedups of 2.45 to 5.96× over self-sync ([slides](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf)).
- **Engineering (2021 to 2023).** cuSZ's team rebuilt the GPU Huffman encoder (2021) and decoder (Rivera et al., 2022, gap arrays at 84.7 to 123.9 GB/s on V100). Recoil (ICPP 2023) generalized gap arrays to rANS with decoder-chosen parallelism. FZ-GPU (HPDC 2023) concluded Huffman was not worth it for its pipeline.
- **LLMs (2025 to 2026).** DFloat11 brought hierarchical-LUT Huffman with gap arrays to BF16 weights; 2026 papers fused ANS into GEMM tiles or swapped to fixed codes (see [[Lossless Compression of LLM Weights and Activations]]).

---

## ***How It Works***

---

*Each technique below answers "where does my work start?" and then runs the same inner loop: peek bits, look up a table, advance. The art is in keeping the warp in lockstep and the memory traffic coalesced.*

### Five Ways to Find Where Work Starts

| Technique | Who knows the boundaries | Extra bits | Decode passes | Weakness | Examples |
|---|---|---|---|---|---|
| **Independent chunks** | Chunk headers or stored sub-block sizes | Per-chunk flush and header | 1 | Ratio loss grows with chunk count; parallelism fixed at encode | cuSZ (original), nvCOMP chunked batches, Gompresso |
| **Interleaved states** | The fixed round-robin order | Final state per lane (32 × 4 B per chunk) | 1 | Needs one stream per warp-sized group; parallelism fixed at encode | nvCOMP ANS, DietGPU |
| **Split metadata** | Encoder, at chosen renormalization points | ~16-bit state + index per split | 1 + short sync | Slower encode | Recoil |
| **Self-synchronization** | Nobody; found at decode time | None | 2 or more (sync, then decode) | Worst case can be catastrophic on adversarial data | CUHD, multians, GPU JPEG |
| **Gap arrays** | Encoder, per fixed-size segment | 4 to 5 bits per segment | 2 (count, then write) | Needs a cooperating encoder | Yamamoto et al., Rivera et al., DFloat11 |

Sources: [Recoil](https://arxiv.org/pdf/2306.12141), [Rivera et al.](https://arxiv.org/pdf/2201.09118), [Yamamoto slides](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf), [DFloat11](https://arxiv.org/html/2504.11651v3).

### Interleaved rANS and Recoil's Split Metadata

**Interleaving.** The encoder runs 32 rANS states round-robin: symbol $i$ goes to state $i \bmod 32$, and all states write their renormalization words into one shared stream in the order the decoder will want them. The decoder is a warp: lane $\ell$ owns symbols $\ell, \ell+32, \ldots$; after each step, lanes that need input do a `__ballot_sync`, count lower-numbered requesters with `__popc`, and read consecutive words, so the warp's 32 reads are packed and coalesced ([Giesen](https://arxiv.org/pdf/1402.3392)). The full kernel, line by line, is in [[GPU Data Compression]]. Giesen's condition for vectorization is at most one renormalization per symbol, which with 32-bit states means reading 16 bits at a time with 12 to 14 bits of probability precision.

**Why throughput is high.** Per symbol: one shared-memory lookup, one multiply, one shift, one ballot. DietGPU's byte-oriented rANS runs at "around 250-410 GB/s" on an A100, with 9 to 11 bits of probability precision and 4 KiB segments per warp; its float codec, which rANS-codes only exponents, reaches 250 to 600 GB/s ([DietGPU README](https://github.com/RPrenger/dietgpu)).

**Recoil (ICPP 2023).** Interleaving fixes parallelism at encode time. Recoil keeps one 32-way interleaved stream but records, at chosen renormalization points, each lane's intermediate state and symbol index; because states are bounded by $L = 2^{16}$ they fit in 16 bits. A decoder starts at any recorded split after a short synchronization phase. Crucially, splits can be **dropped** without re-encoding: a server keeps every other entry, or every $\lceil N/M \rceil$-th, to match a client with $M$ decoders ([Recoil](https://arxiv.org/pdf/2306.12141)).

| | Conventional partitioning | Recoil |
|---|---|---|
| Throughput, RTX 2080 Ti | 90+ GB/s | 90+ GB/s |
| Throughput, 16-core Xeon (AVX-512) | 11+ GB/s | 11+ GB/s |
| Overhead, 16 splits | ≤ 0.14% | ≤ 0.13% (~1.1 to 1.2 KB per file) |
| One file serves GPU and CPU? | No, re-encode per target | Yes, drop metadata entries |

### Self-Synchronizing Huffman Decoding

The observation: a Huffman decoder started at a wrong bit emits a few wrong symbols, then usually lands on a true codeword boundary and stays aligned. Klein and Wiseman measured realignment within fewer than 72 bits on average for practical data ([Rivera et al.](https://arxiv.org/pdf/2201.09118)). Weißenberger and Schmidt's decoder uses it in four phases (a **sequence** is one thread block's share, a **subsequence** one thread's, a **unit** a 32-bit word):

```mermaid
flowchart TD
    A[Split bit stream into equal subsequences, one per thread] --> B[Intra-sequence sync: each thread decodes from its raw start into the next subsequence, records where it lands on a boundary]
    B --> C[Inter-sequence sync: check each thread's landing point against its neighbour's; keep decoding until they agree]
    C --> D[Count valid symbols per subsequence, exclusive prefix sum gives each thread its output index]
    D --> E[Decode again from the synchronization point and write symbols at that index]
```

- **Why it works without metadata.** Two decoders, one started at the true boundary and one started at a wrong bit, will eventually both be at the start of the same codeword; from then on they produce identical output. Thread $t$ keeps decoding into subsequence $t+1$ until its position matches where thread $t+1$ believes a codeword starts.
- **The cost.** Phase 1 may decode data several times. On average each thread decodes two subsequences, but some decode up to 125 ([Rivera et al.](https://arxiv.org/pdf/2201.09118)).
- **The worst case.** Codes can be built that never resynchronize quickly. Yamamoto et al.'s "malicious" test file took 106,000 ms with the self-sync decoder (CUHD) versus 9.30 ms with gap arrays, an 11,400× gap ([Yamamoto slides](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf)). Any decoder fed untrusted data needs a fallback.
- **Rivera et al.'s fixes (2022).** An early exit using `__all_sync` so a kernel stops when every thread has synchronized (11% faster sync on average, up to 34%), and decoding into a block-local shared-memory buffer so global writes are in order and coalesced.

The same "start anywhere, converge" idea underlies speculative parallel automata matching; see [[GPU Regex and Automata Matching]].

### Gap Arrays

Instead of discovering boundaries, the encoder writes them down. The stream is cut into fixed segments; for each, a tiny entry says how many bits into the segment the first complete codeword starts ([Yamamoto slides](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf)).

**Worked example: what the metadata costs.**

| Design | Entry | Segment | Overhead on the coded stream |
|---|---|---|---|
| Yamamoto et al. | 4 bits | 256 bits | $4/256 = 1.56\%$ by arithmetic; measured file growth +0.39% to +1.47% |
| DFloat11 | 5 bits (offsets 0 to 31, since codes are ≤ 32 bits) | 8 bytes = 64 bits per thread | $5/64 \approx 7.8\%$ by arithmetic, plus one 32-bit output index per thread block |

In plain words: DFloat11 gives each thread only 8 bytes, so its metadata is relatively larger, but the exponent stream is about 2.6 bits per weight, so 7.8% of it is roughly 0.2 bits per weight. The entry size follows from the longest code: the first full codeword must start within one maximum code length of the segment's start, so 4 bits covers codes up to 16 bits and DFloat11's codes of up to 32 bits need 5 (the 16-bit bound is this note's inference from the entry size). Encoding time grew 3.97% to 18.35% in Yamamoto et al.'s measurements.

**Results.** On V100, Rivera et al.'s optimized gap-array decoder ran 84.7 to 123.9 GB/s versus 63.1 to 101.9 GB/s for their optimized self-sync decoder and 23.7 to 59.2 GB/s for the original cuSZ decoder, averaging 3.64× and 2.74× over cuSZ respectively ([Rivera et al.](https://arxiv.org/pdf/2201.09118)). The trade: gap arrays need the encoder's cooperation; self-sync decodes any standard Huffman stream (JPEG, Deflate) as-is.

### Lookup-Table Decoders in Shared Memory

Once a thread knows its start bit, it runs this loop. A single-level table sketch, for codes of at most `K` bits (e.g. Zstd's 11):

```cuda
// 32 bits of the stream starting at bit 'pos' (stream stored as MSB-first 32-bit words)
__device__ uint32_t peek32(const uint32_t* w, uint64_t pos) {
  uint32_t i = pos >> 5, off = pos & 31;
  return __funnelshift_l(w[i + 1], w[i], off);   // upper 32 bits of (w[i]:w[i+1]) << off
}

// Decode every codeword that STARTS inside [start, end). Returns how many it decoded.
__device__ int decode_segment(const uint32_t* w, uint64_t start, uint64_t end,
                              const uint16_t* lut,   // 2^K entries in shared memory: (len << 8) | sym
                              uint8_t* out, bool write) {
  uint64_t pos = start;                       // first full codeword, from the gap array
  int n = 0;
  while (pos < end) {                         // a codeword that starts in my segment is mine
    uint16_t e = lut[peek32(w, pos) >> (32 - K)];  // next K bits index the table
    if (write) out[n] = e & 0xFF;             // low byte: the symbol
    n++;
    pos += e >> 8;                            // high byte: this codeword's true length
  }
  return n;
}
```

Line by line, in plain words:
- **`peek32`:** the bit cursor rarely sits on a word boundary, so read two adjacent 32-bit words and use the funnel-shift instruction to slide the window so the next unread bit is at the top.
- **`>> (32 - K)`:** keep only the top `K` bits. Every code of length $\ell \le K$ fills $2^{K-\ell}$ table entries, so whatever bits follow it, the lookup lands on that code.
- **`lut[...]`:** one shared-memory load returns symbol and length together. Skewed data helps here: when many lanes look up the same entry, shared memory broadcasts it instead of serializing ([[Shared Memory and Bank Conflicts]]).
- **`pos += e >> 8`:** advance by the code's real length, which is the serial dependency; the next lookup cannot start until this one finishes, so latency is hidden by having many independent threads ([[Occupancy and Latency Hiding]]).
- **`write` flag:** the same function serves both passes of the count-scan-write scheme below.

**Longer codes.** The table doubles with every extra bit of $K$: 2,048 two-byte entries is 4 KB, but $2^{16}$ is 128 KB, a large share of an SM's shared memory, and $2^{32}$ is impossible (arithmetic). Options: length-limit the code at encode time (Zstd's 11 bits; Gompresso's 10 bits cost about 9% ratio on one dataset, per [Gompresso](https://ar5iv.labs.arxiv.org/html/1606.00519)), or use hierarchical tables where some entries point to a second table, as DFloat11 does with height-8 subtrees and unused exponent values 240 to 255 as pointers ([DFloat11](https://arxiv.org/html/2504.11651v3)).

### Writing the Output - Count, Scan, Write

A segment of fixed bit length yields a variable number of symbols, so no thread knows where to write. All the decoders above solve it the same way:

1. **Count.** Each thread decodes its segment without writing and records its symbol count.
2. **Scan.** An exclusive [[Parallel Reduction and Scan|prefix sum]] over counts gives each thread its first output index. DFloat11 stores only one output position per thread block and scans within the block, to save metadata ([DFloat11](https://arxiv.org/html/2504.11651v3)); Yamamoto et al. use a single-kernel soft-synchronization scheme across blocks ([Rivera et al.](https://arxiv.org/pdf/2201.09118)).
3. **Write.** Decode again, staging symbols in a shared-memory buffer, then flush the buffer to global memory as one contiguous, coalesced write ([[Memory Coalescing]]).

Decoding twice sounds wasteful, but it is compute on data already in cache; storing a position per symbol would cost far more bytes than it saves. Rivera et al. also tune the shared-memory buffer size per group of sequences, because high-ratio data produces many symbols per thread: grouping by ratio and launching per-group kernels on separate streams avoided an average 23.1% penalty for about 220 µs of tuning ([Rivera et al.](https://arxiv.org/pdf/2201.09118)).

### tANS on GPUs - multians and dtANS

- **multians (ICPP 2019).** tANS decoders, like Huffman, tend to self-synchronize from a wrong state, so Weißenberger and Schmidt decoded unpartitioned tANS streams on GPUs with no metadata (single table, up to 256 symbols) ([repo](https://github.imc.re/weissenberger/multians)). Recoil found its sync overhead grew badly at high probability precision: at $n = 16$ (16-bit quantization) multians "fails to output symbols at a usable throughput", and its 1,024-state range caps probability precision ([Recoil](https://arxiv.org/pdf/2306.12141)).
- **dtANS (ETH Zurich, 2026).** "Decoupled tANS" entropy-codes delta-encoded CSR column indices and decodes them inside sparse matrix-vector multiply, one row per thread with streams interleaved for coalesced reads and a 4,096-slot table in shared memory. On an RTX 5090 it shrank matrices up to 11.77× (64-bit) and sped SpMV up to 3.48× over the best cuSPARSE format; the authors argue Huffman and arithmetic coding are unsuited to on-the-fly GPU decode ([Schätzle, Pegolotti, Püschel](https://arxiv.org/html/2603.01915)). See [[Sparse Linear Algebra on GPUs]].

### Worked Example - How Fast Must the Decoder Be

From [[GPU Data Compression]], a pipelined transfer delivers uncompressed data at

$$R = \min(r \cdot B_{\text{link}},\ B_{\text{dec}})$$

where $r$ is the compression ratio. Take BF16 weights at $r = 1.45$ (exponent-only coding).

- **Over PCIe.** An H100 has PCIe Gen5 at 128 GB/s bidirectional ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)), about 64 GB/s each way. Then $r \cdot B = 1.45 \times 64 \approx 93$ GB/s. Rivera et al.'s gap-array Huffman decoder (85 to 124 GB/s on V100) is borderline; DietGPU's float codec (250 to 600 GB/s on A100) has headroom. The decoder is not the bottleneck on PCIe.
- **From HBM.** The same H100 SXM reads HBM at 3.35 TB/s. A decoder that writes decompressed weights back to HBM moves $1/r + 1 + 1 \approx 2.69$ bytes of traffic per uncompressed byte (read compressed, write full, GEMM reads full) instead of 1. It can only ever win on **capacity**, never on bandwidth (arithmetic from the formula above).
- **The conclusion.** Inside the GPU, entropy decoding has to happen in registers or shared memory, inside the consuming kernel ([[Kernel Fusion]]), and at a rate above $1.45 \times 3.35 \approx 4.9$ TB/s of output across all SMs. That is why 2026 work either fuses ANS into GEMM tiles or abandons variable-length codes for fixed ones ([[Lossless Compression of LLM Weights and Activations]]).

---

## ***Where It Is Now***

---

*As of late November 2026: interleaved rANS is the default for throughput in NVIDIA's library, Huffman with gap arrays is what ships for LLM weights, fixed-length codes are winning inside GEMMs, and fixed-function hardware decodes Huffman only as part of Deflate.*

- **nvCOMP.** 5.3.0 improved ANS throughput "on average by up to 2X" and added a float8 (e4m3) mode; 6.0.0 improved ANS "compression throughput by up to 50%, and decompression throughput by up to 30%", added a float32 mode and a `states_per_lane` compression option, and broke the ANS chunk format so 6.0 streams cannot be read by earlier releases ([nvCOMP release notes](https://docs.nvidia.com/cuda/nvcomp/release_notes.html)). 6.0.0 also sped up entropy-only GDeflate compression by up to 80%. nvCOMP's ANS kernels are closed source; details beyond the notes are not public.
- **Hardware.** Blackwell's Decompression Engine handles LZ4, Snappy and Deflate/Gzip, so it decodes Huffman inside Deflate in fixed function, on B200, B300, GB200 and GB300; the FAQ lists no ANS or Zstd support ([DE FAQ](https://docs.nvidia.com/cuda/nvcomp/decompression_engine_faq.html); see [[Blackwell Architecture]]).
- **LLM weights.** DFloat11 (NeurIPS 2025) is the packaged Huffman decoder (hierarchical LUTs, 5-bit gap arrays, count-scan-write), reporting up to 20.97× faster decompression than nvCOMP's ANS in its own tests; Tan et al. (Jun 2026) fuse ANS decode into GEMM tiles on A100 and H200 ([arXiv 2606.15789](https://arxiv.org/pdf/2606.15789)); ZipServ and others use fixed 3- or 4-bit codes instead. Details in [[Lossless Compression of LLM Weights and Activations]].
- **Scientific data.** The cuSZ line kept Huffman with faster decoders, while FZ-GPU (2023) removed it for speed; the field is split on whether entropy coding is worth its latency.
- **Sparse kernels.** dtANS (2026) shows tANS decoding inside SpMV on an RTX 5090, a sign entropy coding is moving from "decompress, then compute" into compute kernels.
- **Evidence gap.** Most published Huffman and ANS decoder numbers are from V100, A100 and RTX 2080 Ti class GPUs (2018 to 2023). This run found no peer-reviewed Huffman decoder benchmarks on H100 or B200; current-GPU numbers come mainly from nvCOMP release notes and LLM papers.

---

## ***Trade-offs & Open Problems***

---

*Every design trades compression ratio, metadata, encoder cooperation and worst-case behaviour against throughput. None wins on all four.*

| Choice | Gains | Costs |
|---|---|---|
| Huffman vs ANS | Huffman: standard formats (JPEG, Deflate) and self-sync for free | Whole-bit codes waste up to ~1 bit per symbol on skewed data |
| rANS vs tANS | rANS: tiny tables, adaptive models, high precision | A multiply per symbol; tANS has none but needs a table per state |
| More parallel splits | More threads busy | Ratio loss (Recoil measured up to 23.54% for 2,176 partitions) |
| Self-sync | No encoder changes, decodes standard streams | Unbounded worst case (11,400× slower on a crafted file) |
| Gap arrays / split metadata | Fast, predictable decode | 0.4 to 8% metadata, a custom encoder |
| Length-limited codes | Single-level table fits in shared memory | Ratio loss (about 9% for Gompresso's 10-bit limit on one dataset) |
| Fixed-length codes instead | Random access, no tables, tensor-core friendly | ~0.6 bits per BF16 value above Huffman |

**Open problems.**
- **Random access.** Variable-length streams cannot jump to element $i$; kernels that need a tile at a time must carry per-tile offsets or switch to fixed codes.
- **Adversarial inputs.** Self-synchronizing decoders need a bounded fallback for crafted streams, especially for decoding untrusted files (images, network data).
- **Decoder-adaptive formats.** Recoil showed one stream can serve many decoder widths; standard formats (Zstd, nvCOMP) still fix parallelism at encode time.
- **Feeding tensor cores.** Decode must keep pace with multi-TB/s HBM and tensor cores; whether ANS can be hidden under GEMM on B200-class GPUs, rather than A100 and H200, is not yet shown in public work.
- **Encoding speed.** Gap arrays and split metadata make encoders slower (up to 18% in Yamamoto et al.); for checkpoints and KV transfer, encode speed matters as much as decode.

---

## ***Resources***

---

*Primary papers first, then libraries.*

**Foundations**
- Jarek Duda, [Asymmetric numeral systems: entropy coding combining speed of Huffman coding with compression rate of arithmetic coding](https://arxiv.org/pdf/1311.2540) (arXiv 1311.2540).
- Fabian Giesen, [Interleaved entropy coders](https://arxiv.org/pdf/1402.3392) (Feb 2014): the basis of every warp-interleaved rANS decoder.
- [RFC 8878, Zstandard](https://www.rfc-editor.org/rfc/rfc8878): FSE (tANS) and length-limited Huffman literals.

**GPU Huffman**
- Sitaridi et al., [Massively-Parallel Lossless Data Decompression (Gompresso)](https://ar5iv.labs.arxiv.org/html/1606.00519) (ICPP 2016): sub-block offsets and length-limited Huffman tables.
- Weißenberger & Schmidt, [Massively Parallel Huffman Decoding on GPUs](https://dl.acm.org/doi/10.1145/3225058.3225076) (ICPP 2018): self-synchronization.
- Yamamoto et al., [Huffman Coding with Gap Arrays for GPU Acceleration](https://jnamaral.github.io/icpp20/slides/Yamamoto_Huffman.pdf) (ICPP 2020 slides).
- Tian et al., [Revisiting Huffman Coding: Toward Extreme Performance on Modern GPU Architectures](https://arxiv.org/pdf/2010.10039): the parallel encoder and canonical codebook.
- Rivera et al., [Optimizing Huffman Decoding for Error-Bounded Lossy Compression on GPUs](https://arxiv.org/pdf/2201.09118): the clearest side-by-side of self-sync and gap arrays.
- Weißenberger & Schmidt, [Accelerating JPEG Decompression on GPUs](https://ar5iv.labs.arxiv.org/html/2111.09219).
- [DFloat11](https://arxiv.org/html/2504.11651v3): hierarchical LUTs and gap arrays for LLM weights.

**GPU ANS**
- Lin et al., [Recoil: Parallel rANS Decoding with Decoder-Adaptive Scalability](https://arxiv.org/pdf/2306.12141) (ICPP 2023).
- Weißenberger & Schmidt, Massively Parallel ANS Decoding on GPUs (ICPP 2019; [bibtex](https://researchr.org/publication/WeissenbergerS19/bibtex), [code](https://github.imc.re/weissenberger/multians)).
- Schätzle, Pegolotti, Püschel, [Fast Entropy Decoding for Sparse MVM on GPUs](https://arxiv.org/html/2603.01915) (2026).
- [DietGPU](https://github.com/RPrenger/dietgpu): open-source rANS and float codec (mirror of Meta's repository).

**Libraries and hardware**
- [nvCOMP release notes](https://docs.nvidia.com/cuda/nvcomp/release_notes.html) and [Decompression Engine FAQ](https://docs.nvidia.com/cuda/nvcomp/decompression_engine_faq.html).
- [FZ-GPU (HPDC '23)](https://arxiv.org/pdf/2304.12557): the case for dropping Huffman.

---

## ***Related Notes***

---

*Entropy decoding sits under the compression libraries and leans on the warp, shared-memory and scan primitives.*

- [[GPU Data Compression]] — Parent note: nvCOMP, the rANS formulas and a full warp-interleaved decode kernel.
- [[Lossless Compression of LLM Weights and Activations]] — DFloat11, ANS fused into GEMM, and the fixed-code alternative.
- [[GPU Parquet and File Decoding]] — Snappy, Zstd and Gzip pages decoded through nvCOMP.
- [[GPU Databases and Dataframes]] — Where compressed columns are decoded.
- [[Sparse Linear Algebra on GPUs]] — dtANS decodes compressed indices inside SpMV.
- [[Shared Memory and Bank Conflicts]] — Where decode tables and output buffers live.
- [[Warp Divergence and Warp-Level Primitives]] — Ballot and popcount that keep interleaved lanes in lockstep.
- [[Parallel Reduction and Scan]] — The prefix sum that places variable-count output.
- [[Memory Coalescing]] — Packed stream reads and buffered writes.
- [[Occupancy and Latency Hiding]] — Hiding the dependent lookup-then-advance chain.
- [[Kernel Fusion]] — Why decode belongs inside the consuming kernel.
- [[GPU Regex and Automata Matching]] — The same start-anywhere-and-converge idea for automata.
- [[Blackwell Architecture]] — The Decompression Engine that decodes Deflate's Huffman in hardware.
- [[Roofline Model and Arithmetic Intensity]] — Why fewer bytes help memory-bound kernels.
