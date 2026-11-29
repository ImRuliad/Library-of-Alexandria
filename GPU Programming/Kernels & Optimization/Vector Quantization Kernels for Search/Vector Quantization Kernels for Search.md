---
tags:
  - gpu-programming
  - kernels
  - cuda
  - vector-search
  - ann
  - product-quantization
  - binary-quantization
  - rabitq
  - cuvs
status: complete
sources:
  - https://arxiv.org/abs/2602.23999
  - https://arxiv.org/html/2602.23999
  - https://arxiv.org/html/2405.12497v1
  - https://arxiv.org/html/2409.09913v1
  - https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content
  - https://ar5iv.labs.arxiv.org/html/1702.08734
  - https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/
  - https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2
  - https://faiss.ai/cpp_api/struct/structfaiss_1_1gpu_1_1GpuIndexIVFPQConfig.html
  - https://github.com/facebookresearch/faiss/wiki/Faiss-on-the-GPU/bfe4a39c4b9d4c30e3879769af9c8d25e124f6dd
  - https://docs.nvidia.com/cuvs/user-guide/api-guides/preprocessing-guide/binary-quantizer.md
  - https://docs.nvidia.com/cuvs/api-reference/cpp-api-neighbors-ivf-binary
  - https://docs.nvidia.com/cuvs/api-reference/cpp-api-preprocessing-quantize-bbq.md
  - https://docs.nvidia.com/cuvs/api-reference/java-api-com-nvidia-cuvs-cagracompressionparams.md
  - https://www.github.com/rapidsai/cuvs/releases
  - https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch
  - https://arxiv.org/pdf/1712.02912
  - https://arxiv.org/pdf/2409.16576
  - https://arxiv.org/pdf/2605.16007
  - https://arxiv.org/pdf/2610.02652
  - https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra.md
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Get a Distance From a Code|Three Ways to Get a Distance From a Code]]
    - [[#Worked Example: Bytes per Vector|Worked Example: Bytes per Vector]]
    - [[#Estimate, Then Refine|Estimate, Then Refine]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#PQ Lookup-Table Scans|PQ Lookup-Table Scans]]
    - [[#Small Tables: 4-Bit Codes and Fast Scan|Small Tables: 4-Bit Codes and Fast Scan]]
    - [[#Binary Codes and Hamming Popcount|Binary Codes and Hamming Popcount]]
    - [[#RaBitQ: An Estimator With an Error Bound|RaBitQ: An Estimator With an Error Bound]]
    - [[#Worked Example: How Tight Is the Bound?|Worked Example: How Tight Is the Bound?]]
    - [[#Computing RaBitQ Inner Products on a GPU|Computing RaBitQ Inner Products on a GPU]]
    - [[#Worked Example: Table or Popcount?|Worked Example: Table or Popcount?]]
    - [[#The Fused IVF-RaBitQ Search Kernel|The Fused IVF-RaBitQ Search Kernel]]
    - [[#What Refinement Costs|What Refinement Costs]]
    - [[#Worked Example: The Bandwidth Ceiling of a Scan|Worked Example: The Bandwidth Ceiling of a Scan]]
    - [[#Choosing a Code|Choosing a Code]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Compressed vector search spends nearly all its time in one inner loop: turning a few bytes of code into an approximate distance, millions of times per query batch. How that loop is written (table lookups, bit tricks or dequantize-and-multiply) decides throughput, and how good the estimate is decides how much expensive refinement follows.*

- **The kernel's job.** An IVF or graph index decides *which* vectors to look at; a quantization kernel decides *how cheaply* each look costs. Codes shrink each vector 4x to 32x, so more of the dataset fits in HBM and each distance reads fewer bytes. The parent note [[Approximate Nearest Neighbor Search on GPUs]] covers the indexes; this note covers the scan kernels.
- **Three code families, three inner loops.** **Product quantization (PQ)** turns a distance into `pq_dim` lookups in a per-query table held in [[Shared Memory and Bank Conflicts|shared memory]]. **Binary codes** turn it into XOR or AND plus `popc` on 32-bit words. **RaBitQ** stores about one bit per dimension (plus optional extra bits) and computes an *unbiased* estimate with a *known error bound*, using either small 16-entry tables or bit-plane popcounts ([RaBitQ](https://arxiv.org/html/2405.12497v1), [IVF-RaBitQ GPU](https://arxiv.org/html/2602.23999)).
- **Refinement is the hidden cost.** PQ estimates are biased and carry no bound, so libraries over-fetch and re-rank with raw vectors: in cuVS, fetching $2k$ candidates and re-ranking reached 0.99 recall at about 25% QPS cost, with raw vectors left in host memory ([cuVS IVF-PQ part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)). RaBitQ's bound lets a kernel prune with a lower bound and refine from its own extra bits instead.
- **Where it is now (Nov 2026).** The GPU-native **IVF-RaBitQ** (Shi et al., PVLDB vol. 19) fuses scan, prune, refine and top-k into one kernel; at recall about 0.95 it reported 3.0x the QPS of CAGRA and over 4.5x the throughput of IVF-PQ without touching raw vectors ([arXiv 2602.23999](https://arxiv.org/abs/2602.23999)). It shipped in **cuVS 26.08** (Aug 2026), and **cuVS 26.10** (Oct 2026) added BBQ-compressed data to CAGRA and NN-Descent ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)).
- **The rule of thumb.** PQ when memory is the binding limit and a refine step is acceptable; binary codes plus heavy over-sampling when speed matters most and dimensions are high; RaBitQ-style codes when you want high recall without raw vectors on the GPU.

## ***The Problem***
---
*A vector index is only as fast as the bytes it reads per candidate. Full-precision vectors are too big to keep in HBM at scale and too slow to scan; compressed codes fix both but turn an exact distance into an estimate.*

A 1024-dimension fp32 embedding is 4 KB. Ten million of them is 41 GB; a billion is 4 TB, against 80 GB of HBM on an H100 ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)). Even when the data fits, an IVF search that probes 1% of 10M vectors reads 100,000 vectors per query, and that scan is [[Roofline Model and Arithmetic Intensity|bandwidth-bound]]: each byte is used for one or two operations.

Compression attacks both. But it creates three new problems that are kernel problems, not index problems:

| Problem | What it means in the kernel |
|---|---|
| Decode cost | The code must become a distance without fully decompressing it; any per-element decode competes with the memory savings. |
| Small working set | PQ needs a per-query table; RaBitQ needs a rotated, quantized query. Both must sit in shared memory or registers for the scan to be fast. |
| Estimate quality | A compressed distance is approximate. A poor estimate needs more candidates re-ranked with exact vectors, which may live in host memory. |

The design space is how to trade these three against each other on GPU hardware, where gathers into shared memory, integer bit operations and [[Tensor Cores|tensor-core]] matrix math each have very different costs.

## ***Foundations***
---
*Three ideas carry the rest of the note: the three ways a kernel turns codes into distances, how many bytes each code costs, and the estimate-then-refine pattern that every compressed index uses.*

### Three Ways to Get a Distance From a Code

| Method | Inner loop | Used by | Bottleneck |
|---|---|---|---|
| **Table lookup (ADC)** | Precompute distances from each query piece to every codebook entry, then sum `pq_dim` table entries per vector | PQ in Faiss and cuVS; RaBitQ with 4-bit groups | Table size vs shared memory; random gathers can hit bank conflicts |
| **Bitwise** | XOR (Hamming) or AND (inner product with a bit-plane query), then `popc` | Binary codes; RaBitQ bitwise path; BBQ | Integer throughput; precision of the query bit planes |
| **Dequantize and multiply** | Expand int8, fp8 or fp16 codes and use FMA or a GEMM | Scalar quantization; IVF-Flat in fp16; coarse-cluster distances | Arithmetic and dequantization overhead |

The first two never reconstruct the vector; that is what makes them cheap. The third reuses the same machinery as [[Tiled Matrix Multiplication (GEMM)|GEMM]] and is what brute force and coarse-cluster selection use ([Faiss paper](https://ar5iv.labs.arxiv.org/html/1702.08734)).

### Worked Example: Bytes per Vector

Take $D = 1024$ dimensions, a common embedding size.

| Code | Bytes per vector | Compression vs fp32 |
|---|---|---|
| fp32 | $1024 \times 4 = 4096$ | 1x |
| fp16 | 2048 | 2x |
| int8 scalar | 1024 | 4x |
| PQ, `pq_dim = 128`, 8-bit | 128 | 32x |
| PQ, `pq_dim = 256`, 4-bit | 128 | 32x |
| Binary, 1 bit per dimension | $1024 / 8 = 128$ | 32x |
| RaBitQ, 1 bit per dimension | 128 plus a few floats of per-vector factors | about 30x |
| Extended RaBitQ, 8 bits per dimension | 1024 plus factors | about 4x |

*In plain English: at 128 bytes, PQ, binary and 1-bit RaBitQ all cost the same memory. They differ in how good the estimate is and how cheap the inner loop is, which is the rest of this note.* Per-vector IDs (4 or 8 bytes) come on top; the Faiss paper notes they make very short codes pointless ([Faiss paper](https://ar5iv.labs.arxiv.org/html/1702.08734)). Elastic's BBQ, a RaBitQ relative, stores 2 correction floats per vector for Euclidean and 3 for dot product ([Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)).

### Estimate, Then Refine

Every compressed search runs the same two-stage pattern:

```mermaid
flowchart LR
    Q["Query batch"] --> C["Coarse step<br/>(pick IVF lists or walk a graph)"]
    C --> S["Scan codes:<br/>approximate distance per candidate"]
    S --> K["Keep top k x ratio<br/>(or every candidate whose lower bound beats the threshold)"]
    K --> R["Refine: exact or higher-precision<br/>distance for survivors"]
    R --> T["Final top-k"]
```

The scan touches many candidates with cheap math; refinement touches few candidates with expensive math (raw vectors, or extra code bits). How many reach refinement depends on estimate quality: a biased estimate with no bound forces a fixed over-fetch ratio, while a bounded estimate lets the kernel drop a candidate as soon as its lower bound is worse than the current $k$-th best ([Extended RaBitQ](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content)). Both stages end in a [[Top-k and Sampling Kernels|top-k selection]].

## ***How We Got Here***
---
*Quantized search kernels moved from CPU register-resident tables (2016), to GPU shared-memory tables (2017 to 2024), to estimators with error bounds that let one fused GPU kernel prune and refine without raw data (2024 to 2026).*

```mermaid
timeline
    title Quantization kernels for vector search
    2016 : PQ Fast Scan and Quick ADC (CPU SIMD shuffles)
    2017 : Faiss GPU IVFADC, tables in shared memory
    2023 : RAFT IVF-PQ with fp16 and 8-bit tables
    2024 : RaBitQ (May), Extended RaBitQ (Sep), BBQ in Lucene (Nov)
    2026 : IVF-RaBitQ GPU (Feb), cuVS 26.08 (Aug), BBQ in CAGRA (Oct)
```

| When | What changed | Source |
|---|---|---|
| 2016: fast scan on CPUs | André's PQ Fast Scan and Quick ADC shrink PQ tables to 16 entries of 8 bits so they fit in SIMD registers and use `pshufb` shuffles instead of cache lookups: 4 to 6x faster than conventional ADC. Quick ADC uses 4-bit sub-quantizers and works with any inverted index | [André thesis](https://arxiv.org/pdf/1712.02912) |
| 2017: Faiss GPU | IVFADC (IVF plus PQ on residuals) on GPUs; codes of 1 to 96 bytes; tables in shared memory, which limited long codes to fp16 tables; k-selection fused in registers | [Faiss paper](https://ar5iv.labs.arxiv.org/html/1702.08734), [Faiss GPU wiki](https://github.com/facebookresearch/faiss/wiki/Faiss-on-the-GPU/bfe4a39c4b9d4c30e3879769af9c8d25e124f6dd) |
| 2023 to 2024: RAFT, then cuVS IVF-PQ | `lut_dtype` (fp32, fp16, a custom 8-bit float), `pq_bits` from 4 to 8, 16-byte record layout, top-k fused into the scan for $k \le 128$ | [cuVS IVF-PQ part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/) |
| 2024: RaBitQ | Gao and Long (SIGMOD 2024): random rotation plus a $\pm 1/\sqrt{D}$ codebook, an unbiased estimator with a sharp error bound; about 3x faster than table-based PQ at equal accuracy in their single-vector tests | [RaBitQ](https://arxiv.org/html/2405.12497v1) |
| 2024 to 2025: Extended RaBitQ | $B$ bits per dimension; the most significant bits form the 1-bit RaBitQ code, so a scan can estimate first and refine incrementally; SIGMOD 2025 | [Extended RaBitQ](https://arxiv.org/html/2409.09913v1), [SIGMOD 2025 version](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content) |
| Nov 2024: BBQ | Elastic's Better Binary Quantization in Elasticsearch 8.16 and Lucene: RaBitQ ideas with one centroid and no random rotation, int4 queries, bitwise scoring | [Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch) |
| 2026: GPU-native RaBitQ | IVF-RaBitQ (GPU): GPU quantization at build time, two inner-product schemes, a fused search kernel; merged into cuVS 26.08; BBQ data added to CAGRA and NN-Descent in cuVS 26.10 | [IVF-RaBitQ](https://arxiv.org/abs/2602.23999), [cuVS releases](https://www.github.com/rapidsai/cuvs/releases) |

## ***How It Works***
---
*The kernels differ in what sits in fast memory (a table, a bit-plane query), what the inner loop executes (gathers, popcounts, FMAs) and how they decide which candidates deserve a second look.*

### PQ Lookup-Table Scans

PQ splits a vector into `pq_dim` subvectors and stores each as the index of its nearest centroid in a codebook of $2^{\text{pq\_bits}}$ entries. The scan uses asymmetric distance computation, with the formula and the basic inner loop in [[Approximate Nearest Neighbor Search on GPUs#IVF-Flat and IVF-PQ on the GPU|the ANN note]]. What makes it a GPU kernel problem:

**1. The table is per (query, probe).** IVF-PQ encodes the *residual* $r = x - c$ (vector minus its list's center), so the table depends on the probed list. The Faiss paper's decomposition for L2 shows what can be shared:

$$\|q - c - r\|^2 = \underbrace{\|q - c\|^2}_{\text{per probe}} + \underbrace{\|r\|^2 + 2\langle c, r\rangle}_{\text{query-independent}} - \underbrace{2\langle q, r\rangle}_{\text{per query}}$$

*In plain English: one term depends on which list you probe, one depends only on the database and can be precomputed per list and codebook entry, and one depends only on the query.* Faiss's "precomputed tables" option stores the middle term ahead of time and trades memory for less per-probe table building; the Faiss GPU docs warn it "can substantially increase the memory requirement" ([Faiss config](https://faiss.ai/cpp_api/struct/structfaiss_1_1gpu_1_1GpuIndexIVFPQConfig.html)). cuVS builds the table per query and probed list; depending on list sizes and parameters, table building takes 10% to 50% of fine-search time ([cuVS IVF-PQ part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/)).

**2. The table must fit in shared memory.** Its size is `sizeof(lut_dtype) x pq_dim x 2^pq_bits`. In Faiss, fp16 tables are required once `subQuantizers x 2^bitsPerCode` exceeds 16,384 entries ([Faiss config](https://faiss.ai/cpp_api/struct/structfaiss_1_1gpu_1_1GpuIndexIVFPQConfig.html)). In cuVS, a table that spills to global memory takes a slower code path; keeping it in shared memory makes search "2-5x faster", and on DEEP-1B raising `pq_dim` to 512 or more pushed it out for "another 4x slowdown" ([cuVS IVF-PQ part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)). The ANN note works through the fp32, fp16 and 8-bit table sizes for DEEP.

**3. Codes are laid out for vector loads.** cuVS stores each list in 16-byte aligned chunks, $\text{record\_size} = 16 \lceil \text{pq\_dim} / \text{pq\_chunk} \rceil$ with $\text{pq\_chunk} = \lfloor 128 / \text{pq\_bits} \rfloor$, so a thread fetches whole 16-byte words ([cuVS IVF-PQ part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/)). This is [[Memory Coalescing]] applied to codes.

**4. Top-k is fused into the scan.** For all but tiny work sizes, cuVS selects candidates inside the distance kernel, which shrinks output and lets the kernel discard candidates mid-scan; fusion is limited to $k \le 128$ ([cuVS IVF-PQ part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/)). See [[Kernel Fusion]].

**5. Table precision is a search-time knob.** Lowering `lut_dtype` from 32 to 16 or 8 bits halves or quarters the table without rebuilding. On DEEP-100M (`pq_dim = 96`, `pq_bits = 8`, batch 10), 16-bit tables did not visibly reduce recall while raising QPS; 8-bit tables cost noticeable recall ([cuVS IVF-PQ part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)). cuVS's 8-bit table format is a custom float used only for storage, converted to and from fp16 and fp32 ([part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/)); compare the standard formats in [[Low-Precision Formats - FP8, FP4 and MX]].

The same PQ machinery compresses graph indexes too. CAGRA-Q stores the dataset as VPQ codes (a coarse VQ step plus PQ, `pq_bits` 4 to 8) so the raw data can stay in host memory ([cuVS compression params](https://docs.nvidia.com/cuvs/api-reference/java-api-com-nvidia-cuvs-cagracompressionparams.md), [cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra.md)); cuVS 26.08 sped CAGRA-Q up and added `PQ_LEN = 8` ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)).

### Small Tables: 4-Bit Codes and Fast Scan

Halving `pq_bits` from 8 to 4 halves the index and shrinks each subspace's table from 256 entries to 16 ([cuVS IVF-PQ part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)). On CPUs this is what made **fast scan** possible: a 16-entry table of 8-bit values fits in one SIMD register, so the lookup becomes an in-register shuffle. With an inverted index and OPQ, Quick ADC cut search time from 0.52 ms to 0.17 ms while recall fell from 0.963 to 0.949 ([André thesis](https://arxiv.org/pdf/1712.02912)).

GPUs have no `pshufb`, but the same idea transfers to shared memory: a table with 16 entries per group is small enough to keep many groups resident and to reuse across a whole list. The GPU IVF-RaBitQ kernel's table path is exactly this shape: groups of $U = 4$ bits, each with a 16-entry table of precomputed partial inner products ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)).

### Binary Codes and Hamming Popcount

Binary quantization keeps one bit per dimension: 1 if the value is above a threshold, else 0. cuVS's binary quantizer offers a zero threshold, a learned per-dimension mean (default) or a sampled median, and packs eight dimensions per byte, so a vector costs $\lceil D/8 \rceil$ bytes ([cuVS binary quantizer](https://docs.nvidia.com/cuvs/user-guide/api-guides/preprocessing-guide/binary-quantizer.md)). The distance is the Hamming distance, the number of differing bits:

$$d_H(a, b) = \sum_{w} \operatorname{popc}(a_w \oplus b_w)$$

*In plain English: XOR the two codes word by word, so each differing bit becomes a 1, and count the 1s.* For $D = 1024$ that is 32 XORs and 32 popcounts per pair, all in registers. cuVS has an IVF index over such codes whose search returns "the number of differing bits"; its cluster centers can be updated by majority vote per bit as vectors are added ([cuVS IVF binary](https://docs.nvidia.com/cuvs/api-reference/cpp-api-neighbors-ivf-binary)).

The catch is accuracy. A 1-bit symmetric code throws away every magnitude, and cuVS's own guide says: "Avoid binary quantization when vector magnitude or fine-grained distance information is important" ([cuVS binary quantizer](https://docs.nvidia.com/cuvs/user-guide/api-guides/preprocessing-guide/binary-quantizer.md)). Two fixes, both used in production by late 2026:

- **Asymmetric queries.** Keep the query at 4 bits and the data at 1 bit. The inner product becomes "the summation of the query components where the stored vector bits are 1", computed by AND-ing each of the query's bit planes with the data bits and summing shifted popcounts ([Elastic BBQ](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)).
- **Per-vector corrections plus over-sampling.** Store a few floats per vector to correct the estimate, fetch extra candidates and rescore. Elastic reported above 90% recall on CohereV3 (1M x 1024) with 1-bit codes and 3x over-sampling, with memory falling from 4,162 MB to 208 MB ([Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)).

### RaBitQ: An Estimator With an Error Bound

RaBitQ makes binary codes principled. For a data vector $o_r$, query $q_r$ and cluster centroid $c$:

1. **Normalize** around the centroid: $o = (o_r - c)/\|o_r - c\|$, and the same for $q$. Then
$$\|o_r - q_r\|^2 = \|o_r - c\|^2 + \|q_r - c\|^2 - 2\,\|o_r - c\|\,\|q_r - c\|\,\langle q, o \rangle$$
so the whole problem is estimating the inner product of two unit vectors.
2. **Rotate and snap.** The codebook is every vector in $\{+1/\sqrt{D}, -1/\sqrt{D}\}^D$, multiplied by one random orthogonal matrix $P$. The code is the nearest codebook vector, stored as a $D$-bit string $x_b$ ([RaBitQ](https://arxiv.org/html/2405.12497v1)).
3. **Estimate.** With $\bar{o}$ the quantized vector, the estimator is
$$\langle o, q \rangle \approx \frac{\langle \bar{o}, q \rangle}{\langle \bar{o}, o \rangle}$$
which is unbiased; $\langle \bar{o}, o\rangle$ depends only on the data vector and is stored at build time ([Extended RaBitQ](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content)).
4. **Bound.** With probability at least $1 - e^{-c_0 \varepsilon_0^2}$,
$$\left| \frac{\langle \bar{o}, q \rangle}{\langle \bar{o}, o \rangle} - \langle o, q \rangle \right| \le \sqrt{\frac{1 - \langle \bar{o}, o \rangle^2}{\langle \bar{o}, o \rangle^2}} \cdot \frac{\varepsilon_0}{\sqrt{D - 1}}$$
where $c_0$ is a constant and $\varepsilon_0$ sets the failure probability ([Extended RaBitQ, Lemma 2.1](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content)).

*In plain English: after a random rotation, snapping each coordinate to its sign loses information in a statistically predictable way, so you can correct for it on average and say how far off any single estimate is likely to be.* That bound is what PQ lacks: the RaBitQ paper reports PQ with "more than 50% of average relative error" on the MSong dataset and no recall above 60% even with re-ranking there ([RaBitQ](https://arxiv.org/html/2405.12497v1)).

**Extended RaBitQ** stores $B$ bits per dimension ($B = 4$ and 8 give 8x and 4x compression). The most significant bit of every dimension is exactly the 1-bit RaBitQ code, so a scan can estimate from that bit alone and read the remaining bits only for candidates it cannot rule out. At about 6.4x and 4.5x compression the authors report over 95% and 99% recall without re-ranking on raw vectors ([Extended RaBitQ](https://arxiv.org/html/2409.09913v1)).

### Worked Example: How Tight Is the Bound?

The SIGMOD 2025 paper says $\langle \bar{o}, o\rangle$ is "highly concentrated around 0.8" for 1-bit codes ([Extended RaBitQ](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content)). Take $\varepsilon_0 = 2$ as an illustrative setting.

$$\sqrt{\frac{1 - 0.8^2}{0.8^2}} = \sqrt{\frac{0.36}{0.64}} = 0.75$$

| Dimension $D$ | Bound $0.75 \times 2 / \sqrt{D - 1}$ | Reading |
|---|---|---|
| 128 (SIFT) | $1.5 / 11.27 = 0.133$ | The inner product of two unit vectors is known to about $\pm 0.13$ |
| 1024 | $1.5 / 31.98 = 0.047$ | About $\pm 0.05$ |
| 3072 | $1.5 / 55.42 = 0.027$ | About $\pm 0.03$ |

*In plain English: the error shrinks like $1/\sqrt{D}$, so 1-bit codes get better as embeddings get wider.* That is my reading of the formula, and it is consistent with the GPU paper finding CAGRA "slightly faster" only on SIFT ($D = 128$) while IVF-RaBitQ won at higher dimensions ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)); the paper does not attribute the SIFT result to this. Translated to an L2 distance through step 1, the error is $2\,\|o_r - c\|\,\|q_r - c\|$ times the bound, so vectors far from their centroid have looser bounds.

### Computing RaBitQ Inner Products on a GPU

The quantized vector is $\bar{o} = P\bar{x}$ with $\bar{x} = (2x_b - \mathbf{1})/\sqrt{D}$. Rotating the query once, $q' = P^{\top} q$, gives

$$\langle \bar{o}, q \rangle = \langle \bar{x}, q' \rangle = \frac{2\langle x_b, q' \rangle - \sum_i q'_i}{\sqrt{D}}$$

so the per-vector work is $\langle x_b, q'\rangle$: the sum of query coordinates where the code bit is 1. The GPU paper computes it two ways ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)):

| Scheme | In shared memory | Per-vector work | Paper's note |
|---|---|---|---|
| **LUT** | Groups of $U = 4$ dimensions, each with a 16-entry table of partial sums of $q'$; 8 KB in fp16 at $D = 1024$ | $D/4$ table lookups and adds | Bounded by shared-memory capacity at high $D$ |
| **Bitwise** | The query quantized once to $B_q$-bit signed integers and split into bit planes; 0.5 KB at $D = 1024$, $B_q = 4$ | Weighted AND plus popcount per plane per 32-bit word; sign bit handled separately | Small footprint, more integer arithmetic |

Both beat an unfused baseline by more than 5x at recall above 0.95 in the paper's ablation. The bitwise idea in its simplest (unsigned) form, as in the original RaBitQ, quantizes the query to $q_u$ with $q' \approx \Delta\, q_u + v_l$, so $\langle x_b, q'\rangle \approx \Delta \langle x_b, q_u\rangle + v_l \operatorname{popc}(x_b)$, and:

```cuda
// x:  one vector's 1-bit code, W = D/32 words
// qp: query bit planes, qp[j][w] holds bit j of each 4-bit query coordinate
__device__ int and_popc_ip(const uint32_t* x, const uint32_t qp[4][32], int W) {
    int acc = 0;
    for (int w = 0; w < W; ++w) {
        uint32_t xb = x[w];
        #pragma unroll
        for (int j = 0; j < 4; ++j)
            acc += __popc(xb & qp[j][w]) << j;
    }
    return acc;   // equals <x_b, q_u>
}
```

- The function takes one vector's packed bits and the query's four bit planes, which sit in shared memory for the whole list.
- `acc` will hold $\langle x_b, q_u\rangle$, an integer, so no floating point is needed in the loop.
- The outer loop walks the 32-bit words of the code; at $D = 1024$ that is 32 iterations.
- `xb & qp[j][w]` keeps only the dimensions where the code bit is 1 and bit $j$ of the query coordinate is 1; `__popc` counts them.
- Shifting by $j$ weights bit plane $j$ by $2^j$, so the four planes add up to the full 4-bit query values.
- The caller turns `acc` into a distance with the stored per-vector factors ($\|o_r - c\|$, $\langle \bar{o}, o\rangle$, $\operatorname{popc}(x_b)$) and the per-query scalars.

This is the same AND-and-popcount trick Elastic describes for BBQ, whose worked example reproduces the direct dot product exactly ([Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)). [[Warp Divergence and Warp-Level Primitives]] covers `__popc` and the other bit intrinsics.

### Worked Example: Table or Popcount?

At $D = 1024$, per vector:

| | LUT ($U = 4$, fp16) | Bitwise ($B_q = 4$) |
|---|---|---|
| Code bytes read | 128 | 128 |
| Fast-memory working set | $256 \times 16 \times 2 = 8{,}192$ B | $4 \times 1024 / 8 = 512$ B |
| Inner-loop ops | 256 shared-memory gathers plus 256 adds | $32 \times 4 = 128$ AND, popcount, shift and add groups |

At $D = 3072$ the table grows to 24 KB per block versus 1.5 KB of bit planes. With an H100's 228 KB of shared memory per SM, 24 KB tables cap residency at nine blocks per SM before counting any top-k buffers, while the bitwise path leaves room for many more ([[Occupancy and Latency Hiding]]). The paper notes the gap between the schemes on OpenAI-3072-1M but publishes no per-scheme timing ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)). Table gathers with data-dependent indices can also collide on [[Shared Memory and Bank Conflicts|banks]]; when the threads of a warp handle different vectors at the same word index, they all read the same bit-plane word, which shared memory serves as a broadcast.

### The Fused IVF-RaBitQ Search Kernel

```mermaid
flowchart TB
    subgraph Batch["Per batch"]
        R["Rotate queries<br/>(GEMM with P)"] --> G["Query-to-centroid distances<br/>(one GEMM)"]
        G --> P["Top n_probe clusters per query"]
        P --> S["Sort (query, cluster) pairs<br/>by cluster ID"]
    end
    subgraph Block["One thread block per (query, cluster) pair"]
        L["Load LUT or bit-plane query<br/>into shared memory"] --> B["Scan 1-bit codes:<br/>estimate + lower bound"]
        B --> X{"Lower bound<br/>> current k-th best?"}
        X -->|yes| D["Drop"]
        X -->|no| E["Refine with extra code bits<br/>(threads of a warp share one candidate)"]
        E --> T["In-block top-k"]
        T --> A["Write local top-k,<br/>update query threshold atomically"]
    end
    S --> L
    A --> M["Merge per-query results<br/>(GPU top-k)"]
```

The design points, all from the paper ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)):

- **Layout.** Each list stores 1-bit codes, extra-bit codes, short factors (for the 1-bit estimate), long factors (for the refined one) and IDs in separate arrays under one offset table. 1-bit codes are interleaved so that for each 32-dimension group the words of consecutive vectors are adjacent, and a warp's loads coalesce into 128-byte transactions ([[Memory Coalescing]]).
- **Pruning inside the scan.** The 1-bit estimate comes with a lower bound; a candidate whose lower bound is already worse than the query's current $k$-th distance never reaches refinement. Survivors are "a small fraction of the cluster size".
- **Refinement without raw vectors.** Main results use 8 bits per dimension; the extra 7 bits per dimension serve as the refinement data, so the raw vectors are never read.
- **Sharing a threshold across blocks.** Several blocks work on one query (one per probed cluster). Each updates the query's threshold atomically, so a good result found in one cluster tightens pruning in the others ([[CUDA Memory Model and Atomics]]).
- **Cluster-sorted scheduling.** Sorting pairs by cluster ID makes blocks that read the same list run close in time, so the list is served from L2 instead of HBM.
- **Buffer reuse.** The table region is reused for refinement's intermediate products, and earlier stages' buffers become the top-k sort buffer, which keeps peak shared memory low.

At build time, quantization runs one block per vector, and a two-phase grid search (64 coarse, then 32 fine candidates by default) replaces the CPU library's incremental search for the best rescaling factor. Build was 14.7x faster than CAGRA and 4.2x faster than IVF-PQ on average (L40S GPU, CUDA 13.1).

### What Refinement Costs

| Index | What refinement reads | Where it runs | Cost reported |
|---|---|---|---|
| cuVS IVF-PQ | Raw vectors for $k \times \text{ratio}$ candidates | CPU when the dataset stays in host memory | Ratio 2 reached 0.99 recall at about 25% QPS cost; ratio 4 raised maximum recall but cost QPS at low recall ([part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)) |
| BBQ (Lucene, Elasticsearch) | Raw fp32 vectors for an over-sampled set | CPU | 3x over-sampling for above 90% recall on CohereV3 ([Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)) |
| IVF-RaBitQ (GPU) | Extra code bits, already in HBM | Same kernel | None beyond the fused stage; on DEEP-150M the index is 18.0 GB versus 73.3 GB for IVF-PQ with refinement data, at 1.58x to 1.70x the QPS ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)) |
| FusionANNS (CPU+GPU+SSD) | Raw vectors on SSD | CPU, in mini-batches | Stops re-ranking once the top-k heap stops changing: up to 30% fewer I/Os ([FusionANNS](https://arxiv.org/pdf/2409.16576)) |

A rough sense of scale, my own arithmetic: with $D = 1024$ fp32 vectors, $k = 10$ and ratio 4, each query re-reads $40 \times 4096 = 163{,}840$ bytes. A 10,000-query batch needs 1.64 GB of scattered rows. If those rows had to cross PCIe 5.0 x16 (about 64 GB/s per direction, nominal) that is roughly 26 ms of transfer alone, which is why libraries refine on the CPU next to the data, or avoid raw vectors entirely.

### Worked Example: The Bandwidth Ceiling of a Scan

Data: $N = 10^7$ vectors, $D = 1024$, `n_lists` = 10,000 (1,000 vectors per list on average), `n_probes` = 100. Each query scans $100 \times 1{,}000 = 10^5$ vectors. GPU: H100 SXM, 3.35 TB/s HBM ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)). Assume every (query, list) pair reads its list from HBM, with no cache reuse.

$$\text{QPS}_{\max} = \frac{\text{bandwidth}}{\text{vectors per query} \times \text{bytes per vector}}$$

| Code | Bytes per query | Ceiling |
|---|---|---|
| fp32 (IVF-Flat) | $10^5 \times 4096 = 409.6$ MB | $3.35 \times 10^{12} / 4.096 \times 10^8 \approx 8{,}200$ QPS |
| 128-byte PQ, binary or 1-bit RaBitQ | $10^5 \times 128 = 12.8$ MB | $\approx 262{,}000$ QPS |

*In plain English: shrinking each vector 32x raises the bandwidth ceiling 32x, as long as the inner loop is cheap enough to keep up.* At 262,000 QPS the GPU must also do $2.6 \times 10^{10}$ candidate evaluations per second, which at 128 AND-popcount groups each is over $3 \times 10^{12}$ groups per second (my arithmetic). At that rate the inner loop, not memory, can become the limit, which is why IVF-RaBitQ prunes most candidates after the cheap 1-bit pass. The ceiling rises further when pairs are sorted by cluster: in a 10,000-query batch each list is probed about 100 times on average, and a 128 KB list fits easily in the H100's L2.

### Choosing a Code

| Situation | Pick | Why |
|---|---|---|
| Billion-scale, memory is the hard limit, raw data in host RAM | IVF-PQ (cuVS or Faiss) with CPU refine, or CAGRA-Q | Smallest index; refine recovers recall |
| High-dimensional embeddings, need very high QPS, moderate recall | Binary or BBQ-style 1-bit codes with over-sampling | Cheapest inner loop; error shrinks with $D$ |
| High recall without raw vectors on the GPU | IVF-RaBitQ (cuVS 26.08+) | Bounded estimates; refinement from extra bits |
| Low dimension ($D \le 128$), recall-critical, small batch | CAGRA on raw or fp16 vectors | 1-bit bounds are loose at low $D$; graphs win there ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)) |
| Graph index too big for HBM | CAGRA-Q (VPQ) or CAGRA with BBQ data (cuVS 26.10) | Compressed traversal data, raw data on host |

## ***Where It Is Now***
---
*As of late November 2026, RaBitQ-family codes have moved from a CPU research library into NVIDIA's cuVS, Elastic and Lucene's BBQ, an NPU port and SSD-resident designs, while IVF-PQ remains the most widely deployed GPU code.*

- **cuVS 26.08 (Aug 5, 2026)** added IVF-RaBitQ, sped up CAGRA-Q and added `PQ_LEN = 8`, and fixed an IVF-PQ fp16 overflow by switching to fp32 automatically. **26.06 (Jun 2026)** moved CAGRA-Q and ScaNN onto a shared PQ API and added JIT-LTO compute-similarity for IVF-PQ. **26.10 (Oct 8, 2026)** added BBQ-compressed datasets to NN-Descent and CAGRA, iterative CAGRA-Q, and fixes letting IVF-RaBitQ search right after build ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)). cuVS's BBQ uses a single shared centroid, no rotation and OSQ codes at 1, 2, 4, 7 or 8 bits per dimension, with 4-bit transposed queries ([cuVS BBQ](https://docs.nvidia.com/cuvs/api-reference/cpp-api-preprocessing-quantize-bbq.md)).
- **IVF-RaBitQ (GPU)** (Shi, Gao, Xia, Fehér and Long; v1 Feb 27, v2 Aug 28, 2026; PVLDB vol. 19): at recall 0.9, 0.95 and 0.99@10, average QPS 2.9x, 3.3x and 4.0x CAGRA's; versus IVF-PQ at 0.95 recall, 2.4x to 58.3x without refinement and 1.4x to 10.0x with it; 16.8x the QPS of the CPU RaBitQ library on GIST at 0.95 recall ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)).
- **Beyond NVIDIA GPUs.** **Ascend-RaBitQ** (Huawei, v2 Jun 15, 2026) runs 1-bit FastScan-style table gathers on Ascend NPU vector cores, reporting up to 11.7x the fastest CPU baseline on SIFT1B, with CPU re-ranking becoming the bottleneck at 8 NPUs ([Ascend-RaBitQ](https://arxiv.org/pdf/2605.16007)). **RaBitQ-SSD** (NTU, ETH Zurich and Meta) keeps only a prefix of each code in DRAM and uses the bound to cancel SSD reads, serving 10B vectors on one machine at about 3,210 QPS at 90% recall; it is CPU-only ([RaBitQ-SSD](https://arxiv.org/pdf/2610.02652)).
- **Practice.** Elastic shipped BBQ in Elasticsearch 8.16 (Nov 2024), with RaBitQ-style corrections but rescoring by over-sampling rather than by error bound ([Elastic](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch)). On GPUs, IVF-PQ remains the long-standing default in Faiss and cuVS integrations (see [[Approximate Nearest Neighbor Search on GPUs#Where It Is Now|the ANN note]]).

## ***Trade-offs & Open Problems***
---
*Every code trades memory, inner-loop cost and estimate quality; the open questions are about where the remaining time goes once the scan is cheap.*

| Code | Strength | Weakness |
|---|---|---|
| PQ (8-bit) | Smallest index for a given recall at low $D$; mature GPU kernels | Biased estimate, no bound; per-probe table building; large tables spill out of shared memory |
| PQ (4-bit) | Half the size; tiny tables | Lower recall; more reliance on refinement |
| Binary (symmetric) | Cheapest loop: XOR plus popcount | Discards magnitude; heavy over-sampling |
| BBQ / OSQ | Asymmetric 4-bit queries, per-vector corrections | Rescoring set by a fixed over-sample, not by a bound |
| RaBitQ (1-bit plus extra bits) | Unbiased, bounded; refines from its own bits | Random rotation per query batch; looser at low $D$; newest, least production mileage |

Open problems:

- **Table building versus scanning.** For IVF-PQ the table can take up to half of fine-search time ([part 1](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/)); small batches with many probes pay it repeatedly. RaBitQ's per-query rotation and quantization are one GEMM per batch, which shifts the cost but does not remove it.
- **Tensor cores sit idle.** The scan kernels here run on integer and load/store pipes; tensor cores do only the coarse GEMMs. The IVF-RaBitQ paper does not use them for the scan ([IVF-RaBitQ](https://arxiv.org/html/2602.23999)). Whether a bit-plane inner product can be recast as a low-precision matrix multiply that beats popcount on Hopper and Blackwell is, as far as these sources show, unexplored in published GPU vector search.
- **Refinement placement.** Moving refinement next to the data (CPU or SSD) or replacing it with extra code bits are both live designs; Ascend-RaBitQ's multi-device scaling was limited by CPU re-ranking ([Ascend-RaBitQ](https://arxiv.org/pdf/2605.16007)).
- **Composition with graphs and filters.** Compressed codes inside graph traversal (CAGRA-Q, BBQ in CAGRA) and inside filtered search ([[Filtered and Streaming Vector Search on GPUs]]) change which candidates are visited, so bounds and over-sampling ratios tuned for IVF do not transfer directly.
- **Tuning.** `pq_dim`, `pq_bits`, `lut_dtype`, refine ratio, bits per dimension and query bits all move the recall/QPS curve, and the best point shifts with batch size and GPU ([part 2](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2)), the same problem [[GEMM Autotuning and Kernel Selection]] faces.

## ***Resources***
---
*Start with the cuVS IVF-PQ deep dive for table-based scans, then the RaBitQ and Extended RaBitQ papers for the estimator, then the IVF-RaBitQ GPU paper for how a fused kernel uses the bound.*

**Papers**
- [GPU-Native Approximate Nearest Neighbor Search with IVF-RaBitQ](https://arxiv.org/abs/2602.23999): Shi, Gao, Xia, Fehér and Long, 2026 ([HTML](https://arxiv.org/html/2602.23999)). The fused kernel, both inner-product schemes, and the benchmarks.
- [RaBitQ: Quantizing High-Dimensional Vectors with a Theoretical Error Bound for Approximate Nearest Neighbor Search](https://arxiv.org/html/2405.12497v1): Jianyang Gao and Cheng Long, SIGMOD 2024.
- [Practical and Asymptotically Optimal Quantization of High-Dimensional Vectors in Euclidean Space for Approximate Nearest Neighbor Search (Extended RaBitQ)](https://arxiv.org/html/2409.09913v1): Gao, Yang, Gou, Long, Xu and Wong, arXiv Sep 2024; [SIGMOD 2025 version](https://dr.ntu.edu.sg/server/api/core/bitstreams/ddb26b06-7437-4d9d-aca0-f1fd3fdef52d/content).
- [Billion-Scale Similarity Search with GPUs](https://ar5iv.labs.arxiv.org/html/1702.08734): Johnson, Douze and Jégou, 2017. Faiss GPU and IVFADC.
- [Exploiting Modern Hardware for High-Dimensional Nearest Neighbor Search](https://arxiv.org/pdf/1712.02912): André, PhD thesis, 2016. PQ Fast Scan and Quick ADC.
- [FusionANNS](https://arxiv.org/pdf/2409.16576): CPU/GPU cooperative billion-scale search with heuristic re-ranking, 2024.
- [Ascend-RaBitQ](https://arxiv.org/pdf/2605.16007): RaBitQ on Ascend NPUs, 2026.
- [RaBitQ-SSD](https://arxiv.org/pdf/2610.02652): split codes for SSD-resident search, 2026.

**Docs and engineering posts**
- [cuVS IVF-PQ Part 1, Deep Dive](https://developer.nvidia.com/blog/accelerating-vector-search-nvidia-cuvs-ivf-pq-deep-dive-part-1/) and [Part 2, Performance Tuning](https://developer.nvidia.com/blog/accelerating-vector-search-rapids-cuvs-ivf-pq-performance-tuning-part-2): NVIDIA, 2024.
- [cuVS binary quantizer](https://docs.nvidia.com/cuvs/user-guide/api-guides/preprocessing-guide/binary-quantizer.md), [IVF binary index](https://docs.nvidia.com/cuvs/api-reference/cpp-api-neighbors-ivf-binary), [BBQ quantizer](https://docs.nvidia.com/cuvs/api-reference/cpp-api-preprocessing-quantize-bbq.md), [CAGRA compression parameters](https://docs.nvidia.com/cuvs/api-reference/java-api-com-nvidia-cuvs-cagracompressionparams.md), [release notes](https://www.github.com/rapidsai/cuvs/releases).
- [Faiss GpuIndexIVFPQConfig](https://faiss.ai/cpp_api/struct/structfaiss_1_1gpu_1_1GpuIndexIVFPQConfig.html) and the [Faiss on the GPU wiki](https://github.com/facebookresearch/faiss/wiki/Faiss-on-the-GPU/bfe4a39c4b9d4c30e3879769af9c8d25e124f6dd).
- [Better Binary Quantization (BBQ) in Lucene and Elasticsearch](https://www.elastic.co/search-labs/blog/better-binary-quantization-lucene-elasticsearch): Trent, Elastic, Nov 2024.
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/): bandwidth and memory figures used in the worked examples.

## ***Related Notes***
---
*The index-level notes this kernel note serves, and the GPU techniques its scans are built from.*

- [[Approximate Nearest Neighbor Search on GPUs]] — The parent note: brute force, IVF-PQ, CAGRA and the libraries.
- [[Filtered and Streaming Vector Search on GPUs]] — Filters and updates on top of these compressed scans.
- [[Top-k and Sampling Kernels]] — The selection fused into every scan.
- [[Shared Memory and Bank Conflicts]] — Where lookup tables and bit-plane queries live, and why gathers collide.
- [[Memory Coalescing]] — Interleaved code layouts for warp-wide loads.
- [[Kernel Fusion]] — Scan, prune, refine and top-k in one kernel.
- [[Occupancy and Latency Hiding]] — How table size limits resident blocks.
- [[Warp Divergence and Warp-Level Primitives]] — `__popc` and the bit intrinsics.
- [[CUDA Memory Model and Atomics]] — The shared per-query threshold.
- [[Roofline Model and Arithmetic Intensity]] — Why scans are bandwidth-bound and codes raise the ceiling.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Standard low-precision formats, versus cuVS's storage-only 8-bit tables.
- [[Tiled Matrix Multiplication (GEMM)]] — The coarse distance and rotation GEMMs.
- [[GEMM Autotuning and Kernel Selection]] — The same parameter-search problem for quantization knobs.
- [[GPU Data Compression]] — Lossless compression on GPUs, the other side of storing fewer bytes.
- [[Quantization]] — Quantizing model weights and activations, a different goal (matmul accuracy) with shared tools.
