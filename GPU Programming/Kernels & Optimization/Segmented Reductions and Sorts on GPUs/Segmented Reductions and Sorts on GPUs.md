---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - cub
  - reduction
  - sorting
  - load-balancing
  - irregular-parallelism
status: complete
sources:
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1SegmentedReducePolicy.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1SegmentedReduceWarpReducePolicy.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedSort.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedScan.html
  - https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpReduce.html
  - https://nvidia.github.io/cccl/unstable/python/coop_cutlass/visualizations/reduce-batched.html
  - https://github.com/NVIDIA/cccl/releases
  - https://newreleases.io/project/github/NVIDIA/cccl/release/v3.5.0
  - https://newreleases.io/project/github/NVIDIA/cccl/release/v3.4.0
  - https://github.com/NVIDIA/cub/releases/tag/1.15.0
  - https://github.com/NVIDIA/cub/issues/357
  - https://www.eecis.udel.edu/~cavazos//cisc879/papers/ScanPrimitives.pdf
  - https://research.nvidia.com/sites/default/files/publications/nvr-2008-003.pdf
  - http://www.cs.cmu.edu/~guyb/papers/Ble93.pdf
  - https://moderngpu.github.io/segreduce.html
  - https://github.com/dumerrill/merge-spmv
  - https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf
  - https://kaixih.github.io/assets/slides/ics'17-segsort-slides.pdf
  - https://github.com/Funatiq/bb_segsort
  - https://ieee-hpec.org/2023/ieee-hpec.org/2019/2019Program/program_htm_files/01-2019-hpec-lrb-scheduling.pdf
  - https://arxiv.org/pdf/2212.08964
  - https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_csr.html
  - https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_coo.html
  - https://rocm.docs.amd.com/projects/hipCUB/en/docs-7.14.0/doxygen/html/device__segmented__reduce_8hpp_source.html
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Describe Segments|Three Ways to Describe Segments]]
    - [[#Segmented Scan as an Ordinary Scan|Segmented Scan as an Ordinary Scan]]
    - [[#The Mapping Question - Who Owns a Segment|The Mapping Question - Who Owns a Segment]]
    - [[#Worked Example - The Roofline for a Segmented Sum|Worked Example - The Roofline for a Segmented Sum]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Fixed-Size Segments - Rows and Replicates|Fixed-Size Segments - Rows and Replicates]]
    - [[#Sub-Warp and Warp Reductions per Segment|Sub-Warp and Warp Reductions per Segment]]
    - [[#Worked Example - Why One Block per Tiny Segment Starves the GPU|Worked Example - Why One Block per Tiny Segment Starves the GPU]]
    - [[#Uneven Segments - Binning by Length|Uneven Segments - Binning by Length]]
    - [[#Uneven Segments - Merge Path and Carry Fix-Up|Uneven Segments - Merge Path and Carry Fix-Up]]
    - [[#Segmented Sort Strategies|Segmented Sort Strategies]]
    - [[#Using CUB|Using CUB]]
    - [[#Choosing a Strategy|Choosing a Strategy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A segmented reduction or sort does the same operation independently on many sub-arrays packed into one buffer. The hard part is not the arithmetic but deciding how many threads own each segment when segment lengths vary by orders of magnitude.*

- **What it is.** Given values and segment boundaries (offsets, head flags or keys), produce one result per segment (sum, min, argmax, a sorted run). It is the GPU's answer to "do this for every row, group, query or replicate" in one launch instead of thousands ([CUB DeviceSegmentedReduce](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html)).
- **It is memory-bound.** A segmented sum does about one add per 4-byte load, roughly 0.2 FLOP/byte once offsets and outputs are counted, so the target is peak HBM bandwidth, not FLOPs ([[Roofline Model and Arithmetic Intensity]]).
- **The real problem is mapping.** One thread, sub-warp, warp, block or several blocks per segment each win for a different length range. A fixed mapping wastes lanes on short segments or leaves one huge segment as a straggler.
- **Two families of fixes.** *Binning* sorts segments into length classes and runs a specialized kernel per class (CUB `DeviceSegmentedSort`, bb_segsort, LRB). *Work-oriented* splitting gives every thread the same number of elements regardless of boundaries and repairs split segments with a carry fix-up (ModernGPU segreduce, merge-path SpMV) ([Osama 2022](https://arxiv.org/pdf/2212.08964)).
- **Where it is now (Dec 2026).** CUB in CCCL 3.5.0 (Oct 2026) has segmented reduce (with offset and fixed-size forms, small/medium/large policies), segmented sort, segmented radix sort, segmented scan and a new batched top-k, all with public tuning APIs ([CCCL releases](https://github.com/NVIDIA/cccl/releases)). Segmented reduce `Sum` is run-to-run deterministic by default; cross-GPU determinism is rejected at compile time.

## ***The Problem***
---
*Most real data comes in groups of different sizes. A GPU wants identical work per thread, so the length distribution of the groups decides whether a kernel runs at 90% of bandwidth or 2%.*

Where segmented operations show up:

| Workload | Segments are | Operation | Typical lengths |
|---|---|---|---|
| Sparse matrix-vector product | CSR rows | Sum of products | Power-law in graphs, near-constant in FEM ([[Sparse Linear Algebra on GPUs]]) |
| Row-wise softmax, LayerNorm, RMSNorm | Rows of a tensor | Max, sum, sum of squares | All equal ([[Numerics of Normalization and Softmax Kernels]]) |
| GNN aggregation | A node's incoming edges | Sum, mean, max | Power-law ([[GNN Message-Passing Kernels]]) |
| Group-by in a dataframe | Rows sharing a key after sorting | Sum, count, min | Anything ([[GPU Databases and Dataframes]]) |
| Monte Carlo and QMC replicates | One replicate's $n$ samples | Mean, variance | All equal ([[Bayesian Cubature and Probabilistic Error Bars for QMC]]) |
| SpGEMM accumulation, suffix arrays | Rows of partial products | Sort, then merge duplicates | Skewed ([[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]]) |
| Per-query top-k, beam search | One query's candidates | Select / sort | Equal or bounded ([[Top-k and Sampling Kernels]]) |
| MoE routing | Tokens routed to one expert | Count, sort, gather | Uneven by expert ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]) |

The naive options both fail:

- **One kernel launch per segment** pays launch overhead per segment, thousands of times ([[Kernel Launch Internals and Launch Overhead]]).
- **One fixed owner per segment** (say, one block) is fine when every segment is long and similar, and terrible when most are short: a 256-thread block summing 8 numbers leaves 248 threads idle and still pays to launch, schedule and retire the block. Hou et al. call this the cost of "one-size-fits-all" designs and measured up to 86.1x speedups over CUB's then one-block-per-segment segmented sort on power-law lengths ([Hou et al. ICS 2017](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).

## ***Foundations***
---
*Segments can be described three ways, segmented scan reduces to ordinary scan with a modified operator, and every implementation is really an answer to "how many threads per segment". The roofline sets the target.*

### Three Ways to Describe Segments

| Representation | Example for segments `[a b c] [] [d e]` | Used by | Notes |
|---|---|---|---|
| **Offsets** (CSR `indptr`) | `0 3 3 5` | CUB `DeviceSegmented*`, `torch_scatter.segment_csr` | Empty segments are free to express. CUB takes separate begin and end iterators, and a single `num_segments + 1` array "can be aliased" for both when segments are contiguous ([CUB docs](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html)). |
| **Head (or tail) flags** | `1 0 0 1 0` | Classic segmented scan, `cub::WarpReduce::HeadSegmentedReduce` | One bit per element; cannot express an empty segment ([Sengupta et al. 2008](https://research.nvidia.com/sites/default/files/publications/nvr-2008-003.pdf)). |
| **Keys** (run of equal keys) | `k0 k0 k0 k2 k2` | `thrust::reduce_by_key`, `cub::DeviceReduce::ReduceByKey`, `segment_coo` | Segment boundary is wherever the key changes; data must be grouped (sorted) by key. |
| **Fixed size** | `segment_size = 3` | CUB fixed-size overloads (CCCL 3.2+) | No metadata at all: segment $i$ starts at $i \cdot L$. |

Converting between them is itself a parallel primitive: offsets to flags is a scatter, flags to offsets is a stream compaction (a scan), keys to flags is an adjacent-difference ([[Parallel Reduction and Scan]]).

### Segmented Scan as an Ordinary Scan

Blelloch's vector model made segmented scan a first-class primitive in 1990 ([Blelloch](http://www.cs.cmu.edu/~guyb/papers/Ble93.pdf)). The trick that makes it cheap on a GPU: "segmented scan can be implemented in terms of (unsegmented) scan by a transformation of the given operator" ([Sengupta, Harris and Garland 2008](https://research.nvidia.com/sites/default/files/publications/nvr-2008-003.pdf)). Work on pairs (flag, value):

$$
(f_1, v_1) \oplus_s (f_2, v_2) = \bigl(f_1 \lor f_2,\; f_2 \,?\, v_2 : v_1 \oplus v_2\bigr)
$$

*In words:* the combined pair is "inside a segment that started somewhere" if either side started one, and if the right side starts a new segment, its value restarts instead of adding the left side's total.

$\oplus_s$ is associative whenever $\oplus$ is, so every work-efficient scan (Blelloch, decoupled look-back) runs unchanged. A segmented *reduction* is then the scan's value at each segment's last element. Sengupta et al. measured their direct warp segmented scan "up to 29% faster" than the older reduce/downsweep scan on a GTX 280, and noted performance stays roughly constant whatever the segmentation, which is exactly the load-balance property later work exploits.

```cuda
struct SegPair { int head; float v; };
__device__ SegPair seg_op(SegPair a, SegPair b) {
  return { a.head | b.head,
           b.head ? b.v : a.v + b.v };
}
```

- `SegPair` carries a head flag and a running value.
- `a.head | b.head`: the result begins a segment if either input did.
- `b.head ? b.v : a.v + b.v`: if the right operand starts a segment, discard the left total; otherwise add as usual.
- Pass `seg_op` to `cub::BlockScan` or `cub::DeviceScan` as the scan operator and you have a segmented scan.

### The Mapping Question - Who Owns a Segment

Every design picks a granularity. The UC Davis load-balancing taxonomy names them ([Osama 2022](https://arxiv.org/pdf/2212.08964)):

| Mapping | Owner of a segment | Good for | Breaks when |
|---|---|---|---|
| Thread-mapped | One thread | Many short, similar segments | Variance is large: "not recommended for tile sets where the variance between work tile size is large" |
| Group-mapped | Sub-warp, warp or block | Moderately regular lengths | One group gets a huge segment |
| Binning | Owner chosen per length class | Lengths cluster into classes | Extra pass to build bins; many kernels |
| Work-oriented (nonzero split, merge path) | No owner: equal elements per thread | Highly skewed lengths | Overhead on very regular data: merge path "tends to be less performant than other low-overhead methods" there |

### Worked Example - The Roofline for a Segmented Sum

Sum $N = 2^{28}$ FP32 values (1 GiB) into $S = 2^{25}$ segments (average length 8) on an H100 SXM, 3.35 TB/s HBM3 ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)).

$$
\text{bytes} = \underbrace{4N}_{\text{values}} + \underbrace{4(S+1)}_{\text{int32 offsets}} + \underbrace{4S}_{\text{outputs}}
= 1{,}073{,}741{,}824 + 134{,}217{,}732 + 134{,}217{,}728 \approx 1.342\ \text{GB}
$$

$$
t_{\min} = \frac{1.342 \times 10^9\ \text{B}}{3.35 \times 10^{12}\ \text{B/s}} \approx 0.401\ \text{ms},
\qquad I = \frac{N\ \text{adds}}{1.342 \times 10^9\ \text{B}} \approx 0.20\ \text{FLOP/B}
$$

*In words:* the best possible time is about 0.4 ms, and the kernel does one add per five bytes moved, so it is purely bandwidth-bound.

Two lessons fall out:

- **Metadata is not free.** With 8-element segments the offsets are 10% of all traffic. If the segments are equal-sized, the fixed-size overload drops them: $(4N + 4S) / 3.35\ \text{TB/s} \approx 0.361$ ms, a 10% lower floor.
- **Any lane that idles costs bandwidth.** At 0.2 FLOP/B there is no compute to hide behind, so the design must keep enough loads in flight. Little's law says the GPU needs roughly $\text{bandwidth} \times \text{latency}$ bytes outstanding; with an assumed ~600 ns DRAM latency that is about 2 MB across the chip (this note's own estimate; see [[Occupancy and Latency Hiding]]).

## ***How We Got Here***
---
*Segmented primitives came from 1990s vector models, reached GPUs with the first scan papers in 2007, and spent the 2010s on load balancing. The 2020s turned them into tunable library calls.*

```mermaid
timeline
    title Segmented reductions and sorts on GPUs
    1990 : Blelloch vector model makes segmented scan a primitive
    2007-2008 : Sengupta et al. GPU segmented scan, operator transformation
    ~2013 : ModernGPU segreduce - fixed tiles, carry fix-up
    2016 : Merge-based SpMV (Merrill and Garland, SC16)
    2017 : Fast segmented sort (Hou et al., ICS) - length bins
    2019 : Logarithmic Radix Binning (HPEC)
    2021 : CUB 1.15 DeviceSegmentedSort - size groups
    2026 : CCCL 3.2 to 3.5 - fixed-size reduce, segmented scan, batched top-k, tuning APIs
```

- **1990, vector models.** Blelloch's survey of prefix sums treats segmented scan as a basic vector operation: many independent scans run as one ([Blelloch](http://www.cs.cmu.edu/~guyb/papers/Ble93.pdf)).
- **2007-2008, first GPU versions.** Sengupta, Harris, Zhang and Owens built segmented scan in CUDA and used it for quicksort and sparse matrix-vector products ([Sengupta et al. 2007](https://www.eecis.udel.edu/~cavazos//cisc879/papers/ScanPrimitives.pdf)); the 2008 NVIDIA report added warp-level segmented scan and the operator transformation ([NVR-2008-003](https://research.nvidia.com/sites/default/files/publications/nvr-2008-003.pdf)).
- **Early 2010s, ModernGPU.** Sean Baxter's segreduce made the work-oriented design concrete: fixed tiles that ignore segment boundaries and "a special streaming kernel" that fixes up carries ([ModernGPU](https://moderngpu.github.io/segreduce.html)).
- **2016, merge path.** Merrill and Garland framed CSR SpMV as a merge of row offsets with nonzero indices, giving each thread an equal diagonal of the merge path; performance became "substantially uncorrelated to the distribution of nonzeros among rows" ([merge-spmv](https://github.com/dumerrill/merge-spmv)). That code shipped in CUB as `DeviceSpmv`.
- **2017, binned segmented sort.** Hou, Liu, Wang and Feng binned segments into unit, warp, block and grid classes, sorted short ones in registers with bitonic networks and merged longer ones in shared memory; "up to 86.1x, 16.5x, and 3.8x" over CUB, CUSP and ModernGPU on power-law lengths ([ICS 2017](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).
- **2019, LRB.** Fox, Tripathy and Green's logarithmic radix binning put each task in bin $\lfloor \log_2 \text{size} \rfloor$ with four O(N) loops; their LRB segmented sort ran soc-LiveJournal1 in 13.06 ms against CUB's 1923 ms at the time ([HPEC 2019](https://ieee-hpec.org/2023/ieee-hpec.org/2019/2019Program/program_htm_files/01-2019-hpec-lrb-scheduling.pdf)).
- **2021, CUB `DeviceSegmentedSort`.** CUB 1.15.0 partitioned segments "into size groups" with a new warp-scope merge sort for small ones, reporting "up to 5000x speedup" over `DeviceSegmentedRadixSort` ([CUB 1.15.0](https://github.com/NVIDIA/cub/releases/tag/1.15.0)). The design replaced a non-deterministic LRB partition with a deterministic three-way partition, and early versions compiled about six times slower ([CUB #357](https://github.com/NVIDIA/cub/issues/357)).
- **2026, productized.** CCCL 3.2 added fixed-size segmented reduce, 3.3 `DeviceSegmentedScan`, 3.4 single-call environment overloads and `cub::WarpReduceBatched`, and 3.5 `DeviceBatchedTopK` plus public tuning for every segmented algorithm (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*Equal-sized segments map cleanly onto threads, sub-warps, warps or blocks. Uneven segments need binning or work-oriented splitting. Sorting follows the same pattern, with register sorting networks for tiny segments and radix sort for huge ones.*

### Fixed-Size Segments - Rows and Replicates

When every segment has length $L$, segment $i$ is `in[i*L .. i*L+L)`. No offsets are read, the owner can be chosen once from $L$, and loads are perfectly regular. This is the case for:

- row reductions in softmax, LayerNorm and RMSNorm (one warp or one block per row, see [[Numerics of Normalization and Softmax Kernels]]);
- per-replicate means and variances in randomized QMC and Monte Carlo ([[Quasi-Monte Carlo on GPUs]]);
- per-query statistics in batched search ([[Approximate Nearest Neighbor Search on GPUs]]).

Rule of thumb for the owner: pick the smallest power-of-two group $G$ (1, 2, 4, 8, 16 or 32 lanes, or a whole block) such that $L / G$ gives each lane a handful of elements, enough for vector loads (`float4`) and a few loads in flight. CUB exposes exactly this split: `SegmentedReducePolicy` holds a `large_reduce` policy ("one block per segment"), a `medium_reduce` policy ("one warp per segment") and a `small_reduce` policy ("one thread per segment") ([CUB SegmentedReducePolicy](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1SegmentedReducePolicy.html)).

### Sub-Warp and Warp Reductions per Segment

A sub-warp of $G$ lanes owns one segment; a warp handles $32/G$ segments at once.

```cuda
template <int G>                       // lanes per segment: 1,2,4,8,16,32
__global__ void seg_sum_fixed(const float* in, float* out,
                              long num_segments, int L) {
  long gtid = blockIdx.x * (long)blockDim.x + threadIdx.x;
  long seg  = gtid / G;                // which segment this lane serves
  int  lane = threadIdx.x % G;         // position inside its sub-warp
  float acc = 0.f;
  if (seg < num_segments)
    for (int j = lane; j < L; j += G)  // strided walk over the segment
      acc += in[seg * L + j];
  for (int off = G / 2; off > 0; off /= 2)
    acc += __shfl_down_sync(0xffffffff, acc, off, G);
  if (seg < num_segments && lane == 0) out[seg] = acc;
}
```

- `G` is a compile-time sub-warp width, so the shuffle loop unrolls.
- `seg` and `lane`: consecutive groups of `G` threads share one segment.
- The `for (j = lane; ...)` loop makes each sub-warp read $G$ adjacent floats per step. A warp's 32 lanes therefore read $32/G$ runs of $G$ floats spaced $L$ apart: one contiguous 128-byte line when $L = G$, several partial lines when $L > G$, with later steps hitting the same lines in L1 ([[Memory Coalescing]]).
- `__shfl_down_sync(..., off, G)`: the `width` argument confines the shuffle tree to each sub-warp, so 32/G independent trees run in one warp ([[Warp Divergence and Warp-Level Primitives]]).
- Lanes past the last segment still execute the shuffles with `acc = 0` because the full mask requires every lane to participate.
- Lane 0 of each sub-warp writes the result.

CUB has two warp tools for this. `cub::WarpReduce<T, LogicalWarpThreads>` with a power-of-two logical size "partition[s] each hardware warp into independent groups", and its `HeadSegmentedReduce` / `TailSegmentedReduce` take one flag per lane for arbitrary boundaries inside a warp, with each result "returned to the first lane in that segment" ([CUB WarpReduce](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpReduce.html)). New in CCCL 3.4, `cub::WarpReduceBatched` reduces $B$ independent batches where "item 0 of every lane belongs to batch 0, item 1 to batch 1", entirely in registers, returning $\lceil B/W \rceil$ results per lane in striped or blocked layout ([cuda.coop batched reduction](https://nvidia.github.io/cccl/unstable/python/coop_cutlass/visualizations/reduce-batched.html)). That is the shape of "each thread holds one value from each of $B$ rows".

### Worked Example - Why One Block per Tiny Segment Starves the GPU

Take the example above ($2^{25}$ segments of 8 floats) on an H100 SXM: 132 SMs, 2048 threads per SM, at most 32 resident blocks per SM ([Hopper in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

| Mapping | Lanes that load | Segments resident at once | Bytes of segment data in flight |
|---|---|---|---|
| 128-thread block per segment | 8 of 128 (6%) | $132 \times 16 = 2{,}112$ blocks | $2{,}112 \times 32\ \text{B} \approx 68\ \text{KB}$ |
| Warp per segment | 8 of 32 (25%) | $132 \times 64 = 8{,}448$ warps | $\approx 270\ \text{KB}$ |
| 8-lane sub-warp per segment | 8 of 8 (100%) | $33{,}792$ | $\approx 1.08\ \text{MB}$ |
| Thread per segment (2 x `float4` each) | 32 of 32 | $132 \times 2048 = 270{,}336$ | $\approx 8.65\ \text{MB}$ |

*Reading the table:* the block-per-segment version needs $2^{25} / 2{,}112 \approx 15{,}888$ waves of blocks, each moving only 68 KB. If one block's life (launch, a DRAM round trip, reduce, write, retire) takes about 1 µs, the kernel moves 68 KB per µs, roughly 68 GB/s or 2% of the 3.35 TB/s peak. The thread-per-segment version has about four times the ~2 MB that Little's law asks for in flight. The 1 µs and 600 ns latency figures are this note's own round-number assumptions, not measurements; the ratios between rows are what matter.

The flip side: thread-per-segment with $L = 100{,}000$ gives one thread 400 KB to read serially while its warp-mates sit idle, which is why the owner must follow the length.

### Uneven Segments - Binning by Length

When lengths vary, sort the *segments* (not the data) into length classes, then launch one specialized kernel per class.

```mermaid
flowchart LR
    A[Segment offsets] --> B[Length histogram<br/>bin = floor log2 length]
    B --> C[Exclusive scan<br/>of bin counts]
    C --> D[Scatter segment IDs<br/>into bins]
    D --> E1[Tiny: thread or<br/>sub-warp kernel]
    D --> E2[Medium: warp kernel]
    D --> E3[Large: block kernel]
    D --> E4[Huge: multi-block<br/>or device-wide]
    E1 & E2 & E3 & E4 --> F[Results written<br/>by segment ID]
```

- **The binning pass** is a histogram, a scan and a scatter over $S$ segment IDs, so it costs $O(S)$ rather than $O(N)$; LRB does it in four simple loops with $O(N/P + B \log P)$ parallel time for $B$ bins ([LRB](https://ieee-hpec.org/2023/ieee-hpec.org/2019/2019Program/program_htm_files/01-2019-hpec-lrb-scheduling.pdf)). With $\lfloor \log_2 L \rfloor$ binning, lengths up to $2^{20}$ need only 21 bins, and every segment in a bin is within 2x of its neighbours.
- **Each class gets an owner sized to it**, so lanes stay busy and no segment is much bigger than its owner's capacity.
- **Cost:** the extra pass, an indirection (segments are processed in bin order, so outputs are scattered), and one kernel per class. CUB's segmented sort notes that it "consists of multiple kernels," with longer compile times and larger binaries ([CUB DeviceSegmentedSort](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedSort.html)).

Binning pays off most for sorts, where per-segment work is superlinear and on-chip sorting is far faster than global passes. For a plain reduction, which reads each element once, the binning pass is a bigger fraction of the total.

### Uneven Segments - Merge Path and Carry Fix-Up

The alternative ignores segment boundaries when assigning work. ModernGPU's segreduce gives each CTA a tile of `NT × VT` elements and each thread `VT` consecutive elements; a thread accumulates until it hits a segment end, writes a partial, and resets ([ModernGPU](https://moderngpu.github.io/segreduce.html)):

1. **Find local segment ends.** For keys, compare neighbours; for CSR offsets, a per-tile binary search then a linear march expands offsets into local segment indices.
2. **Thread-local reduce.** Each thread sums runs within its `VT` elements.
3. **Intra-CTA carry.** A warp segmented scan over the threads' carry-outs gives each thread its carry-in (ModernGPU finds the nearest segment-ending neighbour with `__ballot` and `__clz`).
4. **Inter-CTA fix-up.** Each tile emits one carry-out; "a special streaming kernel scans carry-out values and redistributes them into the destination reductions."

[[Merge Path Partitioning|Merge path]] generalizes the split to CSR: treat the row-end offsets ($S$ items) and the nonzero indices ($N$ items) as two sorted lists to merge, and give each of $P$ threads an equal slice of the merged path ([merge-spmv](https://github.com/dumerrill/merge-spmv)):

$$
\text{items per thread} = \frac{N + S}{P}
$$

*In words:* every thread consumes the same number of "steps", where a step is either one element of data or one segment boundary, so an empty segment and a long segment both cost exactly what they contain.

*Worked numbers:* with $N = 2^{28}$, $S = 2^{25}$ and every H100 SXM thread resident ($P = 132 \times 2048 = 270{,}336$), each thread gets $\approx 1{,}117$ steps whether the segments are all 8 long or one segment holds half the data. A thread finds its start with a binary search along its diagonal, $O(\log(N+S))$ work, then walks sequentially. Rows split across threads produce partials "aggregated in a subsequent reduce-value-by-key 'fix-up' pass."

Trade-off: the fix-up is a second pass and, for floating point, makes the summation order depend on where tile boundaries fall, i.e. on the tile size. With a fixed tile size and grid, and no float atomics in the fix-up, the order is fixed, so results are run-to-run reproducible ([[Reproducible Floating-Point Summation]]).

### Segmented Sort Strategies

| Strategy | Idea | Wins when | Costs |
|---|---|---|---|
| **Global sort with segment ID as the high key** | Sort `(segment_id, key)` pairs with one device radix sort | Few key bits, very many tiny segments | Sorts all $N$ with $\log_2 S$ extra key bits per pass; ignores that segments are independent |
| **Two stable sorts** | Stable-sort by key, then stable-sort by segment ID | Any comparator | Two full device sorts |
| **One block per segment** | Each block radix-sorts its segment (classic `DeviceSegmentedRadixSort`) | Few, large segments | Idle lanes and launch waves for short segments |
| **Size groups** (CUB `DeviceSegmentedSort`) | Three-way partition by length: sub-warp merge sort for small and medium, radix sort for large | Many segments of mixed size | Multiple kernels, auxiliary memory "approximately `num_items + 2 * num_segments`" |
| **Fine bins** (bb_segsort, LRB) | 13 or more length bins; register bitonic networks for tiny, shared-memory merge for mid, grid-level merges for long | Power-law lengths | More kernels and tuning; older GPUs in the papers |
| **Batched top-k** (CCCL 3.5) | Select $K$ per segment instead of sorting | Only the best $K$ needed, segments fit in one block | Unordered, non-deterministic output; 48 KiB shared-memory limit |

Details worth knowing:

- **Register sorting networks** ([[Register Sorting Networks and Small Sorts]]). For segments of a few dozen keys, Hou et al.'s reg-sort runs a bitonic network across lanes with shuffles, supporting "N-to-M data-thread binding," and uses in-register transposes so the final writes are coalesced ([ICS 2017](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)). They found 13 bins covered all segment sizes.
- **Warp merge sort.** CUB's small-segment path uses a warp-scope merge sort, which "outperformed warp bitonic and single-thread odd-even sorts in most tested cases" in the original PR; when there are too few segments to justify partitioning, CUB falls back to one CTA per segment ([CUB #357](https://github.com/NVIDIA/cub/issues/357)).
- **Stability and algorithm are unspecified.** CUB's `DeviceSegmentedSort` says "the underlying sorting algorithm is undefined," `SortKeys` "is not guaranteed to be stable," and `StableSortKeys` is the stable variant. Its tuning example sets `partitioning_threshold = 300` without documenting what it controls ([CUB DeviceSegmentedSort](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedSort.html)).
- **Radix vs merge by length.** CUB's `DeviceSegmentedRadixSort` "is optimized for significantly large segments"; a reviewer test with 1 to 256 segments of 120,000 items showed no significant gain from the size-group design ([CUB #357](https://github.com/NVIDIA/cub/issues/357)). Full radix and merge background is in [[Sorting and Hashing on GPUs]].

### Using CUB

Variable segments with offsets, the classic two-phase call:

```cuda
#include <cub/device/device_segmented_reduce.cuh>
// d_offsets has num_segments + 1 entries: segment i is [d_offsets[i], d_offsets[i+1])
void*  d_temp = nullptr;  size_t temp_bytes = 0;
cub::DeviceSegmentedReduce::Sum(d_temp, temp_bytes, d_in, d_out,
                                num_segments, d_offsets, d_offsets + 1);
cudaMalloc(&d_temp, temp_bytes);
cub::DeviceSegmentedReduce::Sum(d_temp, temp_bytes, d_in, d_out,
                                num_segments, d_offsets, d_offsets + 1);
```

- First call with `d_temp == nullptr` only reports `temp_bytes`; no kernel runs.
- `d_offsets` and `d_offsets + 1` alias one array as begin and end offsets, which CUB allows for contiguous segments.
- Second call runs the reduction. A segment whose end equals its begin is empty and gets the initial value (0 for `Sum`, the type's maximum for `Min`).

Fixed-size segments in CCCL 3.4+, one call, no offsets, no temporary-storage query:

```cuda
cuda::stream_ref stream{s};
cub::DeviceSegmentedReduce::Sum(d_in, d_out, num_segments, segment_size, stream);
```

- `segment_size` is an `int`; `num_segments` is a 64-bit count.
- The environment overload allocates temporary storage itself from the stream's memory resource ([CUB docs](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html)).

Semantics to watch:

| Call | Empty segment gives | Output type | Determinism |
|---|---|---|---|
| `Sum` | `0` | `T` | `run_to_run` (default) or `not_guaranteed`; `gpu_to_gpu` "is not supported and is rejected at compile time" |
| `Min` | `numeric_limits<T>::max()` | `T` | same |
| `ArgMin` (offsets) | key 1, value `max()` | `cub::KeyValuePair<int, T>` (index in `.key`) | same |
| `ArgMin` (fixed size, 3.2+) | same `{1, max}` | `cuda::std::pair<int, T>` (index in `.first`) | same |
| `DeviceSegmentedScan` | n/a | `T` per element | floating-point results "may vary from run to run" |

The `ArgMin` output type differs between the offset and fixed-size overloads, an easy source of compile errors when switching. `Reduce` is "run-to-run" deterministic "for pseudo-associative reduction" on the same device, but results may differ across GPUs with different compute capabilities ([CUB docs](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html); [[Deterministic and Batch-Invariant Kernels]]).

### Choosing a Strategy

```mermaid
flowchart TD
    A{All segments<br/>the same length L?} -->|yes| B{L small<br/>under ~32?}
    B -->|yes| B1[Thread or sub-warp per segment,<br/>or fixed-size CUB overload]
    B -->|no| B2{L under a few<br/>thousand?}
    B2 -->|yes| B3[Warp per segment]
    B2 -->|no| B4[Block per segment,<br/>or multi-block if few segments]
    A -->|no| C{Sort or reduce?}
    C -->|reduce| D{Lengths heavily<br/>skewed?}
    D -->|yes| D1[Merge path or<br/>tile + carry fix-up]
    D -->|no| D2[CUB DeviceSegmentedReduce<br/>small/medium/large policies]
    C -->|sort| E{Need only top K?}
    E -->|yes| E1[DeviceBatchedTopK<br/>or per-segment radix select]
    E -->|no| E2{Few, huge segments?}
    E2 -->|yes| E3[DeviceSegmentedRadixSort]
    E2 -->|no| E4[DeviceSegmentedSort<br/>or a binned segsort]
```

The thresholds are illustrative; the right cut points depend on the GPU and element size, which is why CCCL 3.5 made the policies publicly tunable ([[GEMM Autotuning and Kernel Selection]] discusses the same autotuning problem for GEMM).

## ***Where It Is Now***
---
*As of December 2026, segmented reduce, scan, sort and top-k are all first-class, tunable CUB calls, AMD mirrors them in hipCUB and rocPRIM, and framework code mostly calls them through scatter/segment APIs.*

- **CUB in CCCL 3.5.0 (Oct 7, 2026).** Added `cub::DeviceBatchedTopK`, which "selects the smallest or largest K items independently from many segments"; its `MinKeys`, `MaxKeys`, `MinPairs` and `MaxPairs` "support fixed or variable segment sizes," need a compile-time upper bound on segment size, and run each segment in one thread block within 48 KiB of shared memory. The same release made the tuning APIs public for `DeviceSegmentedReduce` (`SegmentedReducePolicy`), `DeviceSegmentedSort` (`SegmentedSortPolicy`), `DeviceSegmentedRadixSort` and `DeviceSegmentedScan` ([CCCL 3.5.0 notes](https://newreleases.io/project/github/NVIDIA/cccl/release/v3.5.0); [CCCL releases](https://github.com/NVIDIA/cccl/releases)). For non-segmented top-k see [[Top-k and Sampling Kernels]].
- **CCCL 3.4.0 (Jul 16, 2026).** Single-call environment overloads, which "remove the need to manually split a CUB call into a temporary-storage query phase," for the segmented algorithms (first in CUDA 13.4), and the new `cub::WarpReduceBatched` warp primitive ([CCCL 3.4.0 notes](https://newreleases.io/project/github/NVIDIA/cccl/release/v3.4.0)).
- **CCCL 3.3.0 and 3.2.0.** `DeviceSegmentedScan` (exclusive and inclusive sums and scans per segment, with separate output offsets in 3.4) arrived in 3.3.0; fixed-size `Reduce`, `Sum`, `Min`, `ArgMin` and friends arrived in 3.2.0, first in CUDA 13.2 ([CUB DeviceSegmentedScan](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedScan.html); [CUB DeviceSegmentedReduce](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html)).
- **AMD.** hipCUB exposes the same `DeviceSegmentedReduce` interface over rocPRIM ([hipCUB source](https://rocm.docs.amd.com/projects/hipCUB/en/docs-7.14.0/doxygen/html/device__segmented__reduce_8hpp_source.html); [[ROCm and HIP]]).
- **Frameworks.** PyG's `torch_scatter` shows the design split in user-facing form: `segment_csr` takes CSR `indptr`, is "the fastest method to apply for grouped reductions" and is "fully-deterministic," while `segment_coo` takes sorted indices and "is implemented via atomic operations on the GPU and is therefore non-deterministic" ([segment_csr](https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_csr.html); [segment_coo](https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_coo.html)). Sort-based group-by in cuDF is a sort followed by a segmented reduction ([[GPU Databases and Dataframes]]).
- **Research focus.** Segment-level load balancing for known lengths is treated as settled (bins or merge path, see [[Work Stealing and Dynamic Load Balancing]]); recent work is on reusable balancing abstractions, fusing the segmented step into its producer ([[Kernel Fusion]]), and determinism of the results across configurations.

## ***Trade-offs & Open Problems***
---
*Every strategy trades a balancing pass, extra kernels or a fix-up step for lane utilization. Determinism, empty-segment semantics and choosing a strategy without a host round trip remain the rough edges.*

| Trade-off | Detail |
|---|---|
| Binning pass vs idle lanes | Binning costs a histogram, scan and scatter over segments plus an output indirection; worth it for sorts and skewed lengths, often not for a single-pass reduce on regular data. |
| Kernel count vs compile time | Specializing per size class multiplies kernels: early `DeviceSegmentedSort` compiled about six times slower and produced binaries about five times larger before policies were trimmed ([CUB #357](https://github.com/NVIDIA/cub/issues/357); [[Instruction Cache and Code Size on GPUs]]). |
| Fix-up pass vs balance | Merge path and tile carry methods balance perfectly but add a second pass and make the summation order depend on tile size. |
| Metadata traffic | Offsets can be 10% or more of the bytes for short segments; fixed-size forms and fusing offset generation into the producer remove them. |
| Determinism | CUB segmented `Sum` gives run-to-run determinism, not cross-GPU; segmented scan on floats is not run-to-run deterministic; atomics-based scatter is never deterministic ([[Reproducible Floating-Point Summation]]). |
| Stability | `DeviceSegmentedSort::SortKeys` is not stable; use `StableSortKeys` when ties carry meaning. |

Open problems:

- **Choosing without a sync.** Segment lengths often live only on the device, so a host-side choice between strategies needs a copy back. Device-side dispatch, [[CUDA Graphs]] with conditional nodes, or a single kernel that bins internally avoid it ([[CUDA Dynamic Parallelism and Device Graph Launch]]).
- **Empty-segment semantics differ by library.** CUB returns the initial value (and `{1, max}` for `ArgMin`); ModernGPU's core kernels "do not directly support empty segments" and need a prepass ([ModernGPU](https://moderngpu.github.io/segreduce.html)). Code that moves between libraries must check.
- **Decisions that depend on a segmented result.** Per-replicate stopping rules, per-row convergence tests and adaptive branches inherit the reduction's order sensitivity ([[Deterministic Control Flow from Floating-Point Reductions]]).
- **Very large segment counts with tiny segments** still pay per-segment metadata and output writes; fusing the segmented reduction into the kernel that produced the values ([[Kernel Fusion]]) is usually the bigger win than a faster standalone kernel.
- **Top-k limits.** `DeviceBatchedTopK` requires segments that fit one block and returns unordered output; larger segments still need per-segment radix select or a full segmented sort.

## ***Resources***
---
*Primary docs first, then the papers that defined the strategies, then practitioner write-ups.*

**Library documentation**
- [cub::DeviceSegmentedReduce](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedReduce.html), [SegmentedReducePolicy](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1SegmentedReducePolicy.html) and [SegmentedReduceWarpReducePolicy](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1SegmentedReduceWarpReducePolicy.html).
- [cub::DeviceSegmentedSort](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedSort.html) and [cub::DeviceSegmentedScan](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceSegmentedScan.html).
- [cub::WarpReduce](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpReduce.html) (head/tail segmented reduce) and [batched warp reduction](https://nvidia.github.io/cccl/unstable/python/coop_cutlass/visualizations/reduce-batched.html).
- [CCCL releases](https://github.com/NVIDIA/cccl/releases), with [3.5.0](https://newreleases.io/project/github/NVIDIA/cccl/release/v3.5.0) and [3.4.0](https://newreleases.io/project/github/NVIDIA/cccl/release/v3.4.0) notes; [CUB 1.15.0](https://github.com/NVIDIA/cub/releases/tag/1.15.0) and [CUB #357](https://github.com/NVIDIA/cub/issues/357) for the size-group design.
- [hipCUB DeviceSegmentedReduce](https://rocm.docs.amd.com/projects/hipCUB/en/docs-7.14.0/doxygen/html/device__segmented__reduce_8hpp_source.html).
- [torch_scatter segment_csr](https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_csr.html) and [segment_coo](https://pytorch-scatter.readthedocs.io/en/latest/functions/segment_coo.html).

**Papers and talks**
- Blelloch, [Prefix Sums and Their Applications](http://www.cs.cmu.edu/~guyb/papers/Ble93.pdf) (1990).
- Sengupta, Harris, Zhang and Owens, [Scan Primitives for GPU Computing](https://www.eecis.udel.edu/~cavazos//cisc879/papers/ScanPrimitives.pdf) (2007); Sengupta, Harris and Garland, [Efficient Parallel Scan Algorithms for GPUs](https://research.nvidia.com/sites/default/files/publications/nvr-2008-003.pdf) (NVR-2008-003).
- Merrill and Garland, [Merge-based SpMV](https://github.com/dumerrill/merge-spmv) (SC16).
- Hou, Liu, Wang and Feng, [Fast Segmented Sort on GPUs](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf) (ICS 2017), [slides](https://kaixih.github.io/assets/slides/ics'17-segsort-slides.pdf), [bb_segsort code](https://github.com/Funatiq/bb_segsort).
- Fox, Tripathy and Green, [Logarithmic Radix Binning](https://ieee-hpec.org/2023/ieee-hpec.org/2019/2019Program/program_htm_files/01-2019-hpec-lrb-scheduling.pdf) (HPEC 2019).
- Osama, [GPU Load Balancing](https://arxiv.org/pdf/2212.08964) (UC Davis dissertation, 2022), the taxonomy used above.

**Practitioner write-ups**
- Sean Baxter, [ModernGPU segmented reduction](https://moderngpu.github.io/segreduce.html).

**Hardware figures**
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) (3.35 TB/s SXM) and [Hopper architecture in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/) (132 SMs, 2048 threads and 32 blocks per SM).

## ***Related Notes***
---
*The unsegmented primitives this builds on, the load-balancing ideas it uses, and the workloads that call it.*

- [[Parallel Reduction and Scan]] — The warp, block and grid trees and the decoupled look-back scan underneath.
- [[Sorting and Hashing on GPUs]] — Radix and merge sort, and the overview of segmented sort and top-k.
- [[Top-k and Sampling Kernels]] — Radix select and per-row top-k for sampling.
- [[Work Stealing and Dynamic Load Balancing]] — Static (merge path, binning) versus dynamic balancing.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles with a `width` argument for sub-warp segments.
- [[Memory Coalescing]] — Why segment layout and owner size decide load efficiency.
- [[Occupancy and Latency Hiding]] — Little's law and bytes in flight.
- [[Roofline Model and Arithmetic Intensity]] — Why a segmented sum is bandwidth-bound.
- [[Reproducible Floating-Point Summation]] — Order sensitivity of fix-up passes and atomics.
- [[Deterministic and Batch-Invariant Kernels]] — Run-to-run versus cross-GPU determinism.
- [[Sparse Linear Algebra on GPUs]] — CSR SpMV, the classic segmented reduction.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — Segmented sort as a per-row accumulator.
- [[GNN Message-Passing Kernels]] — Neighbour aggregation as segmented reduce over power-law degrees.
- [[Graph Analytics on GPUs]] — Gunrock's TWC binning and merge-based LB.
- [[GPU Databases and Dataframes]] — Sort-based group-by.
- [[Numerics of Normalization and Softmax Kernels]] — Fixed-size row reductions.
- [[Quasi-Monte Carlo on GPUs]] — Per-replicate statistics as fixed-size segments.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Where the per-replicate reduction question came from.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Grouping tokens by expert.
- [[Grouped GEMM and Ragged Batches]] — The same "uneven segments" problem for matrix multiplies.
- [[Kernel Fusion]] — Folding the segmented step into its producer.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Decisions taken on segmented results.
- [[Merge Path Partitioning]] — The diagonal search and carry fix-up behind work-oriented segmented reduce.
- [[Register Sorting Networks and Small Sorts]] — reg-sort, warp merge sort and in-register transposes for the short-segment tier.
- [[Group-By Aggregation Kernels on GPUs]] — Sort-then-segmented-reduce group-by versus hash and partition strategies.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — Overlapping segments: summing reaction rates into species by scatter, gather or matrix product.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Conflict-free rounds versus gather and sort-then-reduce for deterministic scatter-adds.
- [[Contact Matrix Assembly on GPUs]] — Sorting 64-bit block keys and summing $3 \times 3$ matrices per run.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Reusing order between steps instead of sorting every segment again.
- [[Vector Atomics and Multi-Float Reductions]] — The scatter alternative with fewer, wider atomics.
