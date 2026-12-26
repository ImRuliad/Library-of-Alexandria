---
aliases:
  - GPU Lightweight Compression
  - GPU Columnar Encodings
  - FastLanes on GPU
  - G-ALP
  - FastPair
tags:
  - gpu-programming
  - libraries
  - compression
  - encodings
  - columnar
  - databases
  - fastlanes
  - alp
  - fsst
status: complete
sources:
  - https://ir.cwi.nl/pub/33289/33289.pdf
  - https://ir.cwi.nl/pub/34260/34260.pdf
  - https://ir.cwi.nl/pub/35881/35881.pdf
  - https://ir.cwi.nl/pub/35205/35205.pdf
  - https://github.com/cwida/FastLanes
  - https://arxiv.org/pdf/2609.15034
  - https://arxiv.org/pdf/2508.02280
  - https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf
  - https://research.tudelft.nl/en/publications/gsst-parallel-string-decompression-at-191-gbs-on-gpu-2/
  - https://par.nsf.gov/biblio/10329825-tile-based-lightweight-integer-compression-gpu
  - https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L23-2-compress.pdf
  - https://www.vldb.org/pvldb/vol20/p352-boffa.pdf
  - https://www.vldb.org/pvldb/vol19/p3888-yeo.pdf
  - https://arxiv.org/html/2602.17335v3
  - https://infoq.com/presentations/vortex-columnar-file-format-gpu-streaming
  - https://iceberglakehouse.com/posts/fsst-alp-parquet-encodings/
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Lightweight Encodings vs General-Purpose Codecs|Lightweight Encodings vs General-Purpose Codecs]]
    - [[#Frame of Reference and Bit-Packing, Worked|Frame of Reference and Bit-Packing, Worked]]
    - [[#When Decode Speed Matters, Worked|When Decode Speed Matters, Worked]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Tile-Based FOR - GPU-FOR, GPU-DFOR, GPU-RFOR|Tile-Based FOR: GPU-FOR, GPU-DFOR, GPU-RFOR]]
    - [[#FastLanes - Interleaved Bit-Packing|FastLanes: Interleaved Bit-Packing]]
    - [[#Decoding a FastLanes Vector in CUDA|Decoding a FastLanes Vector in CUDA]]
    - [[#Delta Without a Prefix Sum - the Transposed Layout|Delta Without a Prefix Sum: the Transposed Layout]]
    - [[#G-ALP - Floats as Decimals|G-ALP: Floats as Decimals]]
    - [[#Strings - FSST, OnPair and FastPair|Strings: FSST, OnPair and FastPair]]
    - [[#Decode Fused into the Scan|Decode Fused into the Scan]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*GPU-native columnar encodings store integers, floats and strings so that every thread can find and decode its own values without waiting for its neighbors. Decoded straight into registers inside a query kernel, they run at hundreds of GB/s to over 1 TB/s, but that speed only pays off when the bytes arrive faster than the encodings shrink them.*

- **What they are:** *lightweight* encodings (frame of reference, bit-packing, delta, run-length, dictionary, decimal-style floats, symbol-table strings) laid out for data-parallel decoding. No sliding-window back-references, no entropy codes with variable-length boundaries ([[GPU Data Compression]] covers those).
- **The main designs:**
  - **FastLanes** packs 1024-value vectors **round-robin across 32-bit lanes**, so a warp's 32 threads each decode one lane with coalesced loads, and reorders tuples so **delta decoding needs no prefix sum** ([Afroozeh and Boncz, PVLDB 2023](https://ir.cwi.nl/pub/33289/33289.pdf); [GPU version, DaMoN '24](https://ir.cwi.nl/pub/34260/34260.pdf)).
  - **G-ALP** stores doubles as small integers plus a per-vector decimal exponent, with exceptions laid out per lane: **324.7 GB/s** decode and **856.8 GB/s** fused into a filter on a V100, vs **16.5 GB/s** for nvCOMP Zstd ([Hepkema et al., DaMoN '25](https://ir.cwi.nl/pub/35205/35205.pdf)).
  - **FastPair** decodes FSST-family string columns at **814 to 1,620 GB/s on a B300**, 2.4 to 4.2x faster than Blackwell's hardware decompression engine ([Isaacs et al., Sep 2026](https://arxiv.org/pdf/2609.15034)).
- **Why fuse:** decoding into registers inside the scan means compressed bytes are the only bytes read from HBM. FastLanes bit-packing in a compiled engine cut GPU memory 54% for about 8% runtime overhead on an A100 ([Boffa et al., PVLDB 20](https://www.vldb.org/pvldb/vol20/p352-boffa.pdf)).
- **The catch:** over NVMe, S3 or PCIe a scan is I/O-bound, so compression *ratio* matters and decode speed beyond the link rate buys nothing; Parquet+Zstd compresses about as well as FastLanes on real data ([DaMoN '26](https://arxiv.org/html/2602.17335v3), [FastLanes file format](https://ir.cwi.nl/pub/35881/35881.pdf)).
- **Late 2026:** these are still research formats on the GPU (FastLanes' CUDA reader is "coming soon"), but Parquet voted ALP in (July 2026) and has FSST in implementation, so the same ideas are heading into the format GPU readers already parse.

## ***The Problem***
---
*A GPU reads a column at terabytes per second, but only if every thread knows where its value sits. Classic compressed formats hide that position behind a serial chain, so the GPU either decompresses in a separate slow pass or stores data uncompressed and runs out of memory.*

- **Memory and links are the budget.** HBM is a few hundred GB at most; analytical tables are larger, and anything not resident crosses PCIe, NVLink-C2C or storage ([[Out-of-Core GPU Query Processing and Spilling]]). Compression multiplies both capacity and link bandwidth.
- **General codecs fight the GPU.** LZ-family codecs (Snappy, LZ4, Zstd) find output positions only by walking back-references in order; entropy coders need codeword boundaries. GPU versions split the input into independent chunks and pay with lower ratio or throughput ([[GPU Data Compression]], [[GPU Entropy Coding - Huffman and ANS Decoders]]). In G-ALP's tests, nvCOMP Zstd decoded doubles at 16.5 GB/s on a V100 whose HBM delivers about 900 GB/s.
- **Lightweight encodings are almost parallel, but not quite.** Bit-packing is position-arithmetic; but Parquet's RLE/bit-packing hybrid has variable-length run headers, its delta encoding needs a running sum, and length-prefixed strings need a prefix sum before any thread can write ([[GPU Parquet and File Decoding]]).
- **Separate decompression doubles traffic.** Decompressing a column into global memory and then scanning it reads the data three times (compressed in, decoded out, decoded in again). The point of compression inside the GPU is lost unless decoding happens where the value is used ([[Kernel Fusion]]).

## ***Foundations***
---
*Three ideas carry the note: which encodings count as lightweight, how frame of reference with bit-packing works in numbers, and a simple bound that says when decode speed matters at all.*

### Lightweight Encodings vs General-Purpose Codecs

| Encoding | Stores | Decode of value *i* | Parallel on a GPU? |
|---|---|---|---|
| Bit-packing (BP) | Each value in exactly $W$ bits | Bits $iW \ldots iW+W-1$ | Yes, pure arithmetic |
| Frame of reference (FOR) | Value minus a block minimum, then BP | Unpack, add base | Yes |
| Delta (DFOR) | Differences between neighbors, then FOR/BP | Running sum up to *i* | Needs a scan, unless the layout splits the chain |
| Run-length (RLE) | (value, run length) pairs | Find which run covers *i* | Needs a scan over run lengths |
| Dictionary (DICT) | Small integer codes into a table of distinct values | Unpack code, gather | Yes (gather is random access into a small table) |
| ALP (floats) | Decimal-scaled integer, FOR/BP, exceptions | Unpack, multiply by a power of ten, patch exceptions | Yes if exceptions are findable per thread |
| FSST / OnPair (strings) | 1- or 2-byte codes into a table of 1 to 16-byte substrings | Lookup is independent; output *position* depends on all earlier token lengths | Needs a scan for positions |
| LZ4, Snappy, Zstd | Back-references into already-decoded output (+ entropy coding for Zstd) | Depends on everything before it | Only across independent chunks |

"Lightweight" means a value can be decoded with a few integer operations and at most a small table lookup, without decoding what came before. Every GPU-native design below is about removing the last serial dependency: a header walk, a running sum, an exception list, or a string offset.

### Frame of Reference and Bit-Packing, Worked

For a block of values $x_0 \ldots x_{n-1}$, FOR stores the minimum $b = \min x_i$ once and each value as $x_i - b$ in

$$W = \left\lceil \log_2(\max x_i - \min x_i + 1) \right\rceil \text{ bits.}$$

In plain words: you only need enough bits to cover the block's range, not the type's range.

**Example.** A column of order dates stored as `int32` days since 1970. In one 1024-value block the dates run from 19,000 to 19,900. The range is 901, so $W = \lceil \log_2 901 \rceil = 10$ bits.

| | Bytes per 1024 values | Ratio |
|---|---|---|
| Plain `int32` | 4,096 | 1x |
| FOR + BP at 10 bits | 1,280 + 4 (base) + 1 (width) ≈ 1,285 | ≈ 3.2x |

Decoding value $i$ is $x_i = b + \text{bits}(iW,\ W)$: one multiply for the position, one shift, one mask, one add. That is why bit-packing decodes faster than memory can deliver it.

### When Decode Speed Matters, Worked

Let $r$ be the compression ratio (decoded bytes per stored byte), $B_{link}$ the bandwidth delivering stored bytes, and $B_{dec}$ the decode rate in decoded bytes per second. With transfer and decode overlapped, the useful (decoded) bandwidth is

$$B_{eff} = \min(r \cdot B_{link},\ B_{dec})$$

In plain words: compression multiplies the link, but only up to what the decoder can produce. The same bound appears in [[GPU Parquet and File Decoding]] and [[Roofline Model and Arithmetic Intensity]].

**Illustrative numbers.** Take G-ALP's measured doubles on a V100 ($r = 3.25$, $B_{dec} = 324.7$ GB/s) and nvCOMP Zstd on the same data ($r = 3.11$, $B_{dec} = 16.5$ GB/s), then vary the link. Links: PCIe 3 measured at 12.8 GB/s on Crystal's V100 box ([[GPU Databases and Dataframes]]), four NVMe SSDs at 6.4 GB/s each, and NVLink-C2C measured at about 413 GB/s on a GH200 ([[Coherent CPU-GPU Superchips]]). Mixing the V100 decoder with a GH200 link is only to show the shape.

| Link | Uncompressed | Zstd: $\min(3.11 B_{link}, 16.5)$ | G-ALP: $\min(3.25 B_{link}, 324.7)$ |
|---|---|---|---|
| PCIe 3, 12.8 GB/s | 12.8 GB/s | **16.5** (decode-bound) | **41.6** (link-bound) |
| 4 NVMe, 25.6 GB/s | 25.6 | **16.5** (decode-bound) | **83.2** (link-bound) |
| NVLink-C2C, ~413 GB/s | 413 | **16.5** | **324.7** (decode-bound) |

Three things to read off the table:

1. **On a slow link, ratio sets the ceiling.** G-ALP decodes 8x faster than PCIe 3 needs; any encoding with a ratio of 3.25 and a decoder above 41.6 GB/s ties it. This is the DaMoN '26 point: GPU-native decode speed "may provide limited benefit" when storage delivers tens of GB/s ([Luo, Chen, Binnig](https://arxiv.org/html/2602.17335v3)).
2. **A slow decoder can still lose on a slow link.** Old-GPU Zstd at 16.5 GB/s is the bottleneck even behind four SSDs. Hardware decompression on Blackwell moves general codecs back into the race ([[Blackwell Architecture]]).
3. **On a fast link or in HBM, decode speed is everything.** With C2C or data already resident, uncompressed reads beat a slow codec outright, and only a decoder running near memory speed keeps the capacity win without losing time.

## ***How We Got Here***
---
*The ideas came from CPU column stores and SIMD decoding, moved to GPUs through tile-based query engines, and in 2026 started flowing back into Parquet itself.*

| When | What changed | Source |
|---|---|---|
| 2020 | FSST: static 255-symbol tables of 1 to 8-byte substrings, random access to single strings, LZ4-like decode speed on CPUs | [Boncz, Neumann, Leis, PVLDB 13](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf) |
| 2020 | Crystal: tile-based GPU query kernels that keep a tile in registers and shared memory | [[GPU Databases and Dataframes]] |
| 2022 | GPU-FOR, GPU-DFOR, GPU-RFOR: lightweight integer compression decoded inside Crystal-style tiles in one pass | [Shanbhag, Yogatama, Yu, Madden, SIGMOD '22](https://par.nsf.gov/biblio/10329825-tile-based-lightweight-integer-compression-gpu) |
| 2023 | FastLanes layout: interleaved bit-packing over a virtual 1024-bit register, transposed order for delta; >100 billion integers/s on one CPU core with scalar code | [Afroozeh and Boncz, PVLDB 16](https://ir.cwi.nl/pub/33289/33289.pdf) |
| 2024 | FastLanes on GPUs: one warp per 1024-value vector; SSB Q1.1 3.2x faster than uncompressed Crystal on a V100 | [Afroozeh, Felius, Boncz, DaMoN '24](https://ir.cwi.nl/pub/34260/34260.pdf) |
| 2025 | G-ALP (floats), GSST (FSST at 191 GB/s on an A100), FastLanes file format with expression encodings, OnPair (BPE-like string dictionaries) | [DaMoN '25](https://ir.cwi.nl/pub/35205/35205.pdf), [GSST](https://research.tudelft.nl/en/publications/gsst-parallel-string-decompression-at-191-gbs-on-gpu-2/), [PVLDB 18](https://ir.cwi.nl/pub/35881/35881.pdf), [OnPair](https://arxiv.org/pdf/2508.02280) |
| 2026 | ZipFlow compiles decompression into GPU pipelines; CB2T puts tile decoding inside a compiled engine; Vortex shows S3-to-GPU scans; Parquet votes ALP in; FastPair passes 1.6 TB/s; DaMoN '26 asks whether GPUs need new formats at all | [PVLDB 19](https://www.vldb.org/pvldb/vol19/p3888-yeo.pdf), [PVLDB 20](https://www.vldb.org/pvldb/vol20/p352-boffa.pdf), [QCon 2026](https://infoq.com/presentations/vortex-columnar-file-format-gpu-streaming), [Parquet status](https://iceberglakehouse.com/posts/fsst-alp-parquet-encodings/), [FastPair](https://arxiv.org/pdf/2609.15034), [DaMoN '26](https://arxiv.org/html/2602.17335v3) |

## ***How It Works***
---
*Each design takes one serial step out of decoding and replaces it with something a thread can compute alone: a precomputed offset, an interleaved layout, a per-lane chain, a per-lane exception list, or a stored output cursor.*

### Tile-Based FOR - GPU-FOR, GPU-DFOR, GPU-RFOR

Shanbhag et al. designed integer formats for **tile-based** engines, where one [[CUDA Programming Model|thread block]] owns one tile of rows from load to result ([SIGMOD '22](https://par.nsf.gov/biblio/10329825-tile-based-lightweight-integer-compression-gpu)).

- **Format.** Data is split into **blocks**, each with a reference value (the FOR base) and split into **miniblocks**, each with its own bit width. GPU-DFOR adds delta before FOR; GPU-RFOR cascades RLE, FOR and bit-packing.
- **Decode in one pass.** A thread block loads whole blocks into [[Shared Memory and Bank Conflicts|shared memory]], then each thread computes its value's miniblock and bit offset and adds the base. The decoded tile stays on-chip for the query operators.
- **The tuning story** (UW–Madison course slides on the paper, 500M four-byte integers): decoding straight from global memory took 18 ms; loading blocks into shared memory cut it to 7 ms; reading $D{+}1 = 5$ blocks per thread block to avoid unaligned 128-byte reads cut it to 2.39 ms; precomputing miniblock offsets (a prefix sum over bit widths) reached **2.1 ms**, slightly faster than reading the data uncompressed (2.4 ms) ([slides](https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L23-2-compress.pdf)).

The cost is the per-miniblock offset computation and, for DFOR and RFOR, a block-wide [[Parallel Reduction and Scan|scan]] to undo deltas and runs.

### FastLanes - Interleaved Bit-Packing

FastLanes starts from a CPU observation: SIMD registers keep getting wider, so define a **virtual 1024-bit register** and lay data out for it ([PVLDB 2023](https://ir.cwi.nl/pub/33289/33289.pdf)).

- **Vectors of 1024 values.** For lane width $T$ (8, 16, 32 or 64 bits), the register has $S = 1024 / T$ lanes. Consecutive values go **round-robin across lanes**: value 0 to lane 0, value 1 to lane 1, and so on, wrapping every $S$ values.
- **Each lane packs its own values.** Lane $\ell$ holds values $\ell,\ \ell + S,\ \ell + 2S, \ldots$, bit-packed back to back in its own $T$-bit words. The $k$-th words of all lanes sit next to each other in memory.
- **Unpacking is identical in every lane.** The same shift and mask apply to all lanes at once, so the code is one SIMD instruction per step, or plain scalar `uint64` code the compiler auto-vectorizes ([[Vectorization]]). The authors generate 116 kernels, one per (width, lane-type) pair.

**On a GPU** ([DaMoN '24](https://ir.cwi.nl/pub/34260/34260.pdf)), with 32-bit lanes $S = 32$: exactly a warp. One warp decodes one vector, each thread one lane, each thread 32 values.

```mermaid
block-beta
  columns 5
  M0["packed[0 .. 31]: word 0 of lanes 0 to 31"]:5
  M1["packed[32 .. 63]: word 1 of lanes 0 to 31"]:5
  M2["…"]:5
  M3["packed[32(W-1) .. 32W-1]: word W-1 of lanes 0 to 31"]:5
  L0["Thread 0: rows 0, 32, 64 … 992"] L1["Thread 1: rows 1, 33 … 993"] L2["…"] L3["Thread 30"] L4["Thread 31: rows 31 … 1023"]
```

Why this suits a warp:

- **Coalesced loads.** At step $k$, thread $\ell$ reads word `k*32 + ℓ`: 32 consecutive 4-byte words, one 128-byte transaction ([[Memory Coalescing]]).
- **No divergence.** Every lane has the same bit width and the same shift pattern ([[Warp Divergence and Warp-Level Primitives]]).
- **Coalesced stores.** At step $i$ the warp emits rows `i*32 .. i*32+31`, consecutive again.

Contrast the classic horizontal layout: value $i$ starts at bit $iW$, so neighboring threads read overlapping, misaligned words, and a bit-width change per miniblock forces an offset computation.

### Decoding a FastLanes Vector in CUDA

A minimal sketch of FOR + interleaved bit-packing decode, one warp per vector, $T = 32$ (not FastLanes' generated code, which fully unrolls a separate kernel per width):

```cuda
__global__ void ffor_decode(const uint32_t* packed, const uint32_t* word_off,
                            const uint32_t* base, const uint8_t* width,
                            uint32_t* out) {
  int vec  = blockIdx.x * (blockDim.x / 32) + threadIdx.x / 32;
  int lane = threadIdx.x % 32;
  const uint32_t* in = packed + word_off[vec];   // this vector's W*32 words
  int W = width[vec];
  uint32_t b = base[vec];
  uint32_t mask = (W == 32) ? 0xFFFFFFFFu : ((1u << W) - 1);
  for (int i = 0; i < 32; ++i) {                 // 32 values per lane
    int bit = i * W, w = bit >> 5, sh = bit & 31;
    uint64_t lo = in[w * 32 + lane];
    uint64_t hi = (sh + W > 32) ? in[(w + 1) * 32 + lane] : 0;
    uint32_t v  = (uint32_t)((lo | (hi << 32)) >> sh) & mask;
    out[vec * 1024 + i * 32 + lane] = v + b;     // row i*32 + lane
  }
}
```

Line by line:

- **`vec`, `lane`**: each warp takes one 1024-value vector; each thread is one FastLanes lane.
- **`word_off[vec]`**: vectors have different bit widths, so a small per-vector offset table says where each starts. With a fixed width per column it would be `vec * 32 * W`.
- **`bit = i * W`**: value $i$ of this lane starts at bit $iW$ of the lane's own stream. No thread depends on another.
- **`in[w * 32 + lane]`**: word $w$ of lane `lane`. All 32 threads read 32 neighboring words: one coalesced load.
- **`hi`**: if the value crosses a 32-bit boundary, the next word of the same lane supplies the high bits. Because every lane has the same $W$, all threads take the same branch.
- **`>> sh` and `& mask`**: extract $W$ bits; then **`+ b`** undoes frame of reference.
- **`out[vec * 1024 + i * 32 + lane]`**: lane $\ell$'s $i$-th value is logical row $32i + \ell$, so the warp writes 32 consecutive rows per step.

A vector with $W = 0$ (all values equal the base) should skip the loads. Real kernels also keep values in registers rather than storing them, which is the fused case below. FastLanes' optimized GPU version decodes 256-value **mini-vectors** (8 values per thread at a time) to cut [[Register Pressure and Spilling|register pressure]], with 128-thread blocks on a T4 and 256-thread blocks on a V100 ([DaMoN '24](https://ir.cwi.nl/pub/34260/34260.pdf)).

**Measured** (DaMoN '24 microbenchmark, 256M values): decoding into shared memory on a T4 took 2.42 ms for FastLanes bit-packing vs 10.02 ms for GPU-FOR; global-to-global, FastLanes delta took 6.05 ms vs 12.36 ms for GPU-DFOR. On a V100, FastLanes bit-packing into shared memory took 0.44 ms, which by my arithmetic is about 580 billion 32-bit values per second.

### Delta Without a Prefix Sum - the Transposed Layout

Delta coding stores $d_i = x_i - x_{i-1}$, so decoding is a running sum: $x_i = x_0 + \sum_{j \le i} d_j$. In the plain order, every value depends on its neighbor in the next lane, which on a GPU means a warp- or block-wide [[Parallel Reduction and Scan|scan]].

FastLanes' **Unified Transposed Layout** reorders the 1024 tuples so each lane holds its **own independent chain** ([PVLDB 2023](https://ir.cwi.nl/pub/33289/33289.pdf)):

- The vector is cut into eight 8×16 tiles; each tile is transposed, and the tiles are stored in the order **0, 4, 2, 6, 1, 5, 3, 7** ("04261537"), the only order starting at 0 where each SIMD step reaches the next tile in the same lane position.
- Each lane then needs one base value per vector (S bases), about **1 bit per value** of overhead, and runs its own sequential sum in a register.
- The same tuple order is used for **every column** of a table, so all columns of a scan line up row for row, and the query never sees the permutation unless order matters.
- RLE is mapped onto DELTA plus DICT so it reuses the same kernel.

On a GPU this turns delta decoding from a scan into 32 independent register adds per thread, which is why FastLanes delta ran about 2x faster than GPU-DFOR on the T4.

### G-ALP - Floats as Decimals

Most real-world doubles were decimals once (prices, percentages, sensor readings with two digits). **ALP** (SIGMOD '24) exploits that; **G-ALP** makes it GPU-friendly ([Hepkema, Afroozeh, Felius, Boncz, Manegold, DaMoN '25](https://ir.cwi.nl/pub/35205/35205.pdf)).

**Encode** with a per-vector exponent $e$ and factor $f$:

$$d = \operatorname{round}\left(n \times 10^{e} \times 10^{-f}\right), \qquad n' = d \times 10^{f} \times 10^{-e}$$

If $n' = n$ exactly, store the integer $d$ (then FOR + bit-packing). If not, the value is an **exception**: store it raw with its position and leave a placeholder. About 1% of doubles are exceptions.

**Example.** Prices 0.01 to 999.99 with $e = 2,\ f = 0$ become integers 1 to 99,999: 17 bits instead of 64, about 3.8x before exceptions and headers. G-ALP measured 3.25x on its double columns.

**What G-ALP changes for the GPU:**

| CPU ALP | G-ALP | Why |
|---|---|---|
| One exception list per vector, patched in a sequential loop | Exceptions **grouped by lane**, with a 16-bit header per lane (10-bit offset, 5-bit count) | Each thread finds its own exceptions directly; costs 512 bits per vector, 0.5 bit per value |
| Decode a whole lane (32 values) at once | Decode **one value per call**, 32 iterations per thread | Keeps register pressure low |
| Patch after decoding | Check "is the next exception mine?" per value, with the next exception **prefetched into a register** | Hides latency; up to 25% faster |
| Output to memory | Output to **registers** for fused consumers | Feeds tile-based filters directly |

**Measured** (V100, Public BI and ALP data sets):

| Scheme | Double ratio | Decompress (GB/s) | Fused filter (GB/s) |
|---|---|---|---|
| **G-ALP** | 3.25 | **324.7** | **856.8** |
| ALP (original layout) on the GPU | 3.29 | 280.2 | 673.7 |
| nvCOMP BitcompSparse | 1.18 | 209.9 | 148.5 |
| nvCOMP LZ4 | 2.27 | 32.4 | 29.9 |
| nvCOMP Zstd | 3.11 | 16.5 | 15.8 |

The fused filter reaches 856.8 GB/s of decoded doubles while reading about a third of that from HBM. The authors note limits: the filter is a simple existence check, float results come from doubles cast to single precision, only two GPUs were tested, and G-ALP applies only to decimal-like columns (FastLanes picks another scheme otherwise).

### Strings - FSST, OnPair and FastPair

**FSST** replaces frequent substrings with 1-byte codes into a table of up to 255 symbols, each 1 to 8 bytes, with code 255 as an escape for a literal byte ([Boncz, Neumann, Leis, PVLDB 2020](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf)). The table is static per block, so any string decodes alone. **OnPair** builds a larger dictionary (up to 4,096 or 65,536 tokens of up to 16 bytes) in one BPE-like merging pass ([OnPair](https://arxiv.org/pdf/2508.02280); compare [[GPU Tokenization for LLMs]]).

Lookups are independent, but three things hurt on a GPU ([FastPair](https://arxiv.org/pdf/2609.15034)):

- **Output position** of a token depends on the lengths of all tokens before it.
- **Writes are short and unaligned:** 1 to 16 bytes at arbitrary offsets.
- **Dictionary reads are scattered,** spending L1 access capacity while moving few bytes.

GSST, an earlier GPU FSST, reached 191 GB/s on an A100 ([Vonk, Hoozemans, Al-Ars, 2025](https://research.tudelft.nl/en/publications/gsst-parallel-string-decompression-at-191-gbs-on-gpu-2/)). **FastPair** (Isaacs, Gargiulo, Boncz, Venturini, Prammer et al., Spiral, Pisa and CWI, Sep 2026) changes both format and kernel:

| Problem | FastPair's answer |
|---|---|
| Two dependent reads (offset table, then token) | **Fixed-stride dictionary**: address = code × stride. Split into a **low plane** (first 8 bytes, read for every token) and a **high plane** (rest, read only for long tokens) |
| Output positions need a global scan | A **sidecar** stores each batch's starting output cursor at compression time (about 1% extra); a **warp prefix sum** of token lengths gives local positions |
| Long tokens cause divergence | Long-token high-plane reads go to a warp queue built with ballot and rank, and the whole warp serves them |
| Short unaligned writes | Threads write into a per-block **shared-memory scratch** buffer; a drain stage copies aligned 16-byte chunks to global memory with coalesced stores |

**Measured** on a B300 (8 TB/s HBM, 148 SMs): 952 to 1,529 GB/s with OnPair-12 and **814 to 1,620 GB/s with OnPair-16** across ten real columns, **2.4 to 4.2x faster than the Blackwell Decompression Engine**. An H100 reached 1,413 GB/s on one log column, above the B300's engine. Ratios vary widely: about 6 to 6.7 on Windows logs, 1.1 to 1.3 on TPC-H addresses.

Two counter-intuitive findings: staging the dictionary in shared memory was **slower** (26% for OnPair-12, 54% for FSST-12) because the bottleneck is the **L1 pipe's access rate**, not HBM bandwidth; and regenerating the sidecar at decode time instead of storing it cost about 20%. Strings in general are covered in [[GPU String Processing]].

### Decode Fused into the Scan

The payoff comes when decoded values never touch global memory.

```mermaid
flowchart LR
  subgraph Separate["Decompress, then scan"]
    A1["HBM: compressed"] --> K1["Decode kernel"] --> A2["HBM: decoded column"] --> K2["Scan kernel"] --> R1["Result"]
  end
  subgraph Fused["Fused decode"]
    B1["HBM: compressed"] --> K3["Scan kernel:<br/>load packed words → unpack in registers<br/>→ filter / aggregate"] --> R2["Result"]
  end
```

A fused filter-and-count, continuing the decode sketch above:

```cuda
uint32_t v = ((uint32_t)((lo | (hi << 32)) >> sh) & mask) + b;  // decoded, in a register
bool hit = (v >= lo_key) && (v < hi_key);                         // the predicate
unsigned m = __ballot_sync(0xffffffffu, hit);                     // one bit per lane
if (lane == 0) warp_count += __popc(m);                           // count matches for 32 rows
```

- **`v`** never leaves the register file.
- **`__ballot_sync`** gathers the 32 predicate results into one 32-bit mask; **`__popc`** counts them, so one thread per warp keeps the running count, added to a global total once per block ([[Warp Divergence and Warp-Level Primitives]]).

Results from fused designs:

- **G-ALP**: 856.8 GB/s fused filter vs 324.7 GB/s full decompression on the same V100.
- **FastLanes in Crystal**: SSB Q1.1 in 0.335 ms vs 1.080 ms for uncompressed Crystal on a V100 ([DaMoN '24](https://ir.cwi.nl/pub/34260/34260.pdf)).
- **CB2T in a compiled engine** (Proteus, A100): a `CompressedBlockToTuples` operator decodes tiles behind two hooks (`resolve_metadata()`, `decompress_tile()`), so downstream operators are unchanged. Shared-memory placement of decoded tiles was fastest in all 16 query-codec cases ([Boffa, Gupta, Nicholson, Ailamaki, PVLDB 20](https://www.vldb.org/pvldb/vol20/p352-boffa.pdf)):

| Codec | Ratio | Decode | Memory saved / runtime cost (avg over queries) |
|---|---|---|---|
| FastLanes BP | 2.03x | ~647 GB/s | 54% less memory, ~8% slower |
| GPU-RFOR | 2.24x | ~280 GB/s | 60% less memory, ~45% slower |
| nvCOMP Cascaded (reference) | 2.15x | ~129 GB/s | not fusable: no device-side decoder |

- **ZipFlow** (KAIST, Tsinghua, Microsoft, PVLDB 19) goes the other way: a compiler classifies codecs as fully parallel, group parallel or non-parallel, fuses the fully parallel ones with neighboring operators (2.45x for dictionary + bit-packing), and schedules PCIe transfers against decompression. It reports **2.08x average end-to-end TPC-H speedup over nvCOMP** on an A100 ([Yeo et al.](https://www.vldb.org/pvldb/vol19/p3888-yeo.pdf)). Fusion like this relies on the same machinery as [[Query Compilation and JIT on GPUs]] and [[Kernel Fusion]].

## ***Where It Is Now***
---
*As of December 2026 the fastest GPU decoders are research code and new formats, while the formats GPU engines actually read are starting to adopt the same encodings.*

| What | Status (Dec 2026) | Source |
|---|---|---|
| FastLanes | File format published (PVLDB 18, 2025), C++/Python/Rust; **CUDA reader listed as "coming soon"** (repo, Nov 2026) | [GitHub](https://github.com/cwida/FastLanes) |
| FastLanes file format vs Parquet (CPU) | Public BI: Parquet+Zstd only 2% larger, Parquet+Snappy 41% larger; TPC-H: Parquet+Zstd 15.3% *smaller*. Decode about 43x faster than Parquet+Snappy on an Ice Lake core | [Afroozeh and Boncz](https://ir.cwi.nl/pub/35881/35881.pdf) |
| G-ALP | DaMoN '25 paper; strings, nested types and other schemes in the GPU reader are future work | [DaMoN '25](https://ir.cwi.nl/pub/35205/35205.pdf) |
| FastPair | Sep 2026, decode-only benchmarks; no query-engine integration yet | [arXiv](https://arxiv.org/pdf/2609.15034) |
| Vortex | GPU scans from S3 at up to 60 Gbps end-to-end; Spiral claims GPU scans about 30x faster than Parquet with similar ratios (vendor talk, Sep 2026) | [QCon London 2026](https://infoq.com/presentations/vortex-columnar-file-format-gpu-streaming) |
| Parquet ALP | Vote to add ALP **passed in late July 2026**; reference implementations under way | [Aug 2026 summary](https://iceberglakehouse.com/posts/fsst-alp-parquet-encodings/) |
| Parquet FSST | Design review done Aug 2026; Arrow Rust and C++ implementations in progress before a vote | same |
| Compiled-engine integration | CB2T (PVLDB 20) and ZipFlow (PVLDB 19) show fused decode inside real engines | above |

Numbers worth knowing:

- **~580 billion** 32-bit integers/s: FastLanes bit-unpacking into shared memory on a V100 (derived from the DaMoN '24 timing).
- **856.8 GB/s**: G-ALP doubles fused into a filter, V100.
- **1.6 TB/s**: FastPair strings on a B300, 2.5x the hardware decompression engine on the same column.
- **54% memory for 8% time**: FastLanes BP in a compiled A100 engine.
- **Up to 5,700 GB/s** in-GPU decoding cited for such schemes by DaMoN '26, alongside its warning that tens of GB/s of storage makes most of it moot.

## ***Trade-offs & Open Problems***
---
*The core tension is that GPU-native layouts win where data already sits close to the GPU, while the world's data sits in Parquet behind slow links, where ratio and ecosystem matter more than decode speed.*

- **Ratio vs decode speed.** Lightweight encodings give up the cross-value redundancy that LZ and entropy coders find. On normalized data like TPC-H, Parquet+Zstd beat FastLanes on size by 15%. Over a slow link that can outweigh a 20x faster decoder; cascading a fast general codec on top restores ratio but brings back the serial step.
- **New format vs Parquet.** FastLanes and Vortex need a rewrite pass and lose Parquet's tooling. Parquet adopting ALP and FSST is the likely route for these ideas into cuDF-style readers, but the in-file layout decides whether GPU decoders can use the per-lane tricks.
- **The 1024-value vector.** Interleaving and transposition fix the granularity of random access and of skipping; selective point lookups decode a whole vector. Transposed order must be undone if a query needs input order.
- **Exceptions and outliers.** ALP's exceptions, FOR's outliers (one big value widens the whole block) and patching all add per-thread work; G-ALP's per-lane headers cost 0.5 bit per value.
- **Hardware-specific tuning.** FastPair's best settings (tokens per thread, read width, hoisting) differ per GPU and per column; its limit is L1 access rate, not HBM. FastLanes needed mini-vectors to keep registers down. Code-size costs of one kernel per width per type are real ([[Instruction Cache and Code Size on GPUs]]).
- **Strings and nested data** remain the hard cases: variable output size needs scans or stored cursors, and no GPU-native nested layout has been published alongside these.
- **Fusion needs a compiler.** Decoding in registers means each operator pipeline must be generated per codec; nvCOMP's Cascaded decoder could not be fused in CB2T because it has no device-side entry point; nvCOMPDx offers device-side LZ4 and ANS, not the lightweight schemes ([[GPU Data Compression]]).
- **Encoding choice.** FastLanes samples three vectors per column and reports over 99% accuracy in choosing the best expression; GPU-side writers and adaptive re-encoding are open.
- **Open:** compressed execution (filtering on codes without decoding), learned or model-based encodings on GPUs, and whether hardware decompression engines grow support for lightweight schemes.

## ***Resources***
---
*Start with the FastLanes PVLDB paper for the layout idea, then the DaMoN '24 and '25 papers for the GPU versions, FastPair for strings, and DaMoN '26 for the sober counterpoint.*

**Papers**
- [The FastLanes Compression Layout: Decoding >100 Billion Integers per Second with Scalar Code](https://ir.cwi.nl/pub/33289/33289.pdf): Afroozeh and Boncz, CWI, PVLDB 16(9), 2023. Interleaving and the 04261537 order.
- [Accelerating GPU Data Processing using FastLanes Compression](https://ir.cwi.nl/pub/34260/34260.pdf): Afroozeh, Felius, Boncz, DaMoN '24. Warp-per-vector decoding, Crystal integration.
- [G-ALP: Rethinking Light-weight Encodings for GPUs](https://ir.cwi.nl/pub/35205/35205.pdf): Hepkema, Afroozeh, Felius, Boncz, Manegold, DaMoN '25.
- [The FastLanes File Format](https://ir.cwi.nl/pub/35881/35881.pdf): Afroozeh and Boncz, PVLDB 18(11), 2025. Expression encodings, ratios vs Parquet.
- [FastPair: GPU-Optimized String Decoding](https://arxiv.org/pdf/2609.15034): Isaacs, Gargiulo et al., Spiral, Pisa and CWI, Sep 2026.
- [OnPair: Short Strings Compression for Fast Random Access](https://arxiv.org/pdf/2508.02280): 2025.
- [FSST: Fast Random Access String Compression](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf): Boncz, Neumann, Leis, PVLDB 13(11), 2020.
- [GSST: Parallel String Decompression at 191 GB/s on GPU](https://research.tudelft.nl/en/publications/gsst-parallel-string-decompression-at-191-gbs-on-gpu-2/): Vonk, Hoozemans, Al-Ars, TU Delft, 2025.
- [Tile-based Lightweight Integer Compression in GPU](https://par.nsf.gov/biblio/10329825-tile-based-lightweight-integer-compression-gpu): Shanbhag, Yogatama, Yu, Madden, SIGMOD '22. GPU-FOR, GPU-DFOR, GPU-RFOR; see also [UW–Madison CS839 slides](https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L23-2-compress.pdf).
- [Tile-Based Decompression in Compiled GPU Engines](https://www.vldb.org/pvldb/vol20/p352-boffa.pdf): Boffa, Gupta, Nicholson, Ailamaki, EPFL, PVLDB 20(2), 2026. CB2T.
- [ZipFlow: a Compiler-based Framework to Unleash Compressed Data Movement for Modern GPUs](https://www.vldb.org/pvldb/vol19/p3888-yeo.pdf): Yeo et al., PVLDB 19(12), 2026.
- [Do GPUs Really Need New Tabular File Formats?](https://arxiv.org/html/2602.17335v3): Luo, Chen, Binnig, DaMoN '26.

**Code and talks**
- [FastLanes repository](https://github.com/cwida/FastLanes): CWI.
- [Vortex: columnar file format and GPU streaming](https://infoq.com/presentations/vortex-columnar-file-format-gpu-streaming): Onur Satici, SpiralDB, QCon London 2026.
- [FSST and ALP in Parquet, status summary](https://iceberglakehouse.com/posts/fsst-alp-parquet-encodings/): Aug 2026.

## ***Related Notes***
---
*The reader and codec notes are the closest neighbors; the kernel notes explain why the layouts look the way they do.*

- [[GPU Parquet and File Decoding]] — The standard-format reader these encodings compete with, and the I/O-bound counterargument.
- [[GPU Data Compression]] — General-purpose codecs, nvCOMP and the Blackwell Decompression Engine.
- [[GPU Entropy Coding - Huffman and ANS Decoders]] — The heavyweight side: finding codeword boundaries in parallel.
- [[GPU Databases and Dataframes]] — Crystal and tile-based execution, where fused decoding lives.
- [[Out-of-Core GPU Query Processing and Spilling]] — Compression as more capacity and less link traffic.
- [[GPU String Processing]] — String layouts and dictionary strings on GPUs.
- [[Query Compilation and JIT on GPUs]] — Generating fused decode-and-filter pipelines.
- [[Kernel Fusion]] — Why decoding into registers beats a separate kernel.
- [[Memory Coalescing]] — Why interleaving lanes makes loads and stores coalesce.
- [[Shared Memory and Bank Conflicts]] — Tile staging in GPU-FOR and CB2T, FastPair's write buffer.
- [[Register Pressure and Spilling]] — Why FastLanes decodes mini-vectors and G-ALP one value at a time.
- [[Warp Divergence and Warp-Level Primitives]] — Ballot and popcount in fused filters and FastPair's long-token queue.
- [[Parallel Reduction and Scan]] — The scans that delta, RLE and string offsets otherwise need.
- [[Roofline Model and Arithmetic Intensity]] — Link-bound vs decode-bound, the same ceiling reasoning.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C, where decode speed starts to matter.
- [[GPUDirect RDMA and Storage]] — The slow links where ratio matters more.
- [[Blackwell Architecture]] — The hardware decompression engine FastPair is measured against.
- [[Instruction Cache and Code Size on GPUs]] — The cost of one specialized kernel per width.
- [[GPU Tokenization for LLMs]] — BPE merges, the same idea OnPair uses to build string dictionaries.
- [[Vectorization]] — FastLanes' CPU origin: scalar code laid out so compilers vectorize it.
- [[Meshlet and Vertex Compression for GPU Kernels]] — Frame of reference and bit-packing applied to 3D positions.
