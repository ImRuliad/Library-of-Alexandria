---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - sorting
  - sorting-networks
  - warp-shuffle
  - top-k
  - cub
status: complete
sources:
  - https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf
  - https://arxiv.org/pdf/1702.08734
  - https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpMergeSort.html
  - https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1BlockMergeSortStrategy.html
  - https://github.com/NVIDIA/cub/issues/357
  - https://rocm.docs.amd.com/projects/rocPRIM/en/docs-7.2.3/warp_ops/sort.html
  - https://en.wikipedia.org/wiki/Sorting_network
  - https://en.wikipedia.org/wiki/Bitonic_sorter
  - https://math.mit.edu/%7Eshor/18.310/batcher.pdf
  - https://arxiv.org/html/2511.04107v2
  - https://nvidia.github.io/TensorRT-Edge-LLM/0.11.1/cpp_api/kernels/moeTopkSoftmaxKernels.html
  - https://docs.flashinfer.ai/generated/flashinfer.fused_moe.fused_topk_deepseek.html
  - https://docs.modular.com/max/api/kernels/nn/topk_bitonic/
  - https://triton-lang.org/main/python-api/generated/triton.language.topk.html
  - https://arxiv.org/abs/2412.19437
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
created: 2026-12-13
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Compare-Exchange and Sorting Networks|Compare-Exchange and Sorting Networks]]
    - [[#Bitonic and Odd-Even Merge Networks|Bitonic and Odd-Even Merge Networks]]
    - [[#How Close to Optimal Small Networks Are|How Close to Optimal Small Networks Are]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Key per Lane - A 32-Key Bitonic Sort with Shuffles|One Key per Lane - A 32-Key Bitonic Sort with Shuffles]]
    - [[#Many Keys per Lane - N-to-M Data-Thread Binding|Many Keys per Lane - N-to-M Data-Thread Binding]]
    - [[#Blocked vs Striped Layouts and the In-Register Transpose|Blocked vs Striped Layouts and the In-Register Transpose]]
    - [[#Warp Merge Sort|Warp Merge Sort]]
    - [[#Odd-Size Merging Networks for Top-k|Odd-Size Merging Networks for Top-k]]
    - [[#Worked Example - 256 Expert Scores, Sort or Select|Worked Example - 256 Expert Scores, Sort or Select]]
    - [[#Worked Example - What 1024 Keys per Warp Costs in Registers|Worked Example - What 1024 Keys per Warp Costs in Registers]]
    - [[#Where Small Sorts Show Up|Where Small Sorts Show Up]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When a GPU has to sort a few dozen to a few thousand keys at a time, it keeps them in registers and sorts them with a fixed network of compare-exchange steps passed between lanes by warp shuffles. Knowing how these small sorts work explains the base case of every big GPU sort and the core of most top-k kernels.*

- **What it is.** A sorting network is a fixed list of compare-exchange steps that sorts any input. Because the list never depends on the data, every lane of a warp runs the same instruction at the same time, so there is no [[Warp Divergence and Warp-Level Primitives|divergence]].
- **How GPUs run it.** Keys live in registers. A compare-exchange between two lanes is one `__shfl_xor_sync` plus a min or max; a compare-exchange inside one lane is a plain register swap. A 32-key bitonic sort with one key per lane takes 15 shuffle stages.
- **Many keys per lane.** Hou et al.'s reg-sort (ICS 2017) binds N keys to M threads ("N-to-M data-thread binding"), mixing in-lane swaps with shuffles, and adds an in-register transpose so the sorted result is written to global memory with coalesced stores ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).
- **Library forms.** CUB's `WarpMergeSort` and `BlockMergeSort` sort arbitrary types with any comparator and offer a stable variant ([CUB](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpMergeSort.html)); AMD's `rocprim::warp_sort` "currently implements parallel bitonic sort" and is not stable ([rocPRIM](https://rocm.docs.amd.com/projects/rocPRIM/en/docs-7.2.3/warp_ops/sort.html)).
- **Where they are used.** The small-segment tier of [[Segmented Reductions and Sorts on GPUs|segmented sort]], the tile sort that [[Merge Path Partitioning|merge-sort]] rounds start from, Faiss-style [[Top-k and Sampling Kernels|top-k]] (WarpSelect), the top-M lists in [[Approximate Nearest Neighbor Search on GPUs|graph ANN search]], and sparse-attention indexers. MoE routers with small $k$ usually skip sorting and run $k$ rounds of warp argmax instead.
- **The cost.** Bitonic networks do $O(n \log^2 n)$ compare-exchanges, and a shuffle-based compare-exchange is done twice (once on each lane of the pair). That is cheap on chip for small $n$ and the reason [[Sorting and Hashing on GPUs|radix sort]] wins for big inputs.

## ***The Problem***
---
*Big GPU sorts are radix sorts, but a lot of real sorting work comes in pieces too small for that. These pieces need a sort that runs inside one warp or one block, from registers, without branches that depend on the data.*

A device-wide [[Sorting and Hashing on GPUs|radix sort]] is the fastest way to sort millions of keys, but it is built from several kernel launches, global histograms and scans. Its fixed overheads are far larger than the work when the job is:

- **Many tiny independent sorts.** A CSR matrix with a million rows of 20 nonzeros each, a suffix-array step with many short buckets, a batch of candidate lists in [[Approximate Nearest Neighbor Search on GPUs|vector search]]. Hou et al. built their segmented sort for exactly this: sorting segments one launch per segment or with a device-wide sort wastes most of the GPU ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).
- **The base case of a bigger sort.** [[Merge Path Partitioning|Merge sort]] starts from tiles that are already sorted, and those tiles are sorted on chip first.
- **Keeping the best few.** [[Top-k and Sampling Kernels|Top-k]] kernels keep a running sorted list of the best $k$ items in registers and merge new candidates into it.
- **Sorting with an arbitrary comparator.** Strings, tuples or a user lambda rule out radix sort, so comparison sorts are the only option.

A general-purpose comparison sort like quicksort is a poor fit inside a warp: its control flow depends on the data, so lanes [[Warp Divergence and Warp-Level Primitives|diverge]], and its memory access is irregular. Sorting networks fix both problems by making the sequence of comparisons fixed ahead of time.

## ***Foundations***
---
*A sorting network is a fixed wiring of compare-exchange operations. Its two costs are size (how many compare-exchanges) and depth (how many rounds when independent ones run in parallel), and GPUs care mostly about depth and regularity.*

### Compare-Exchange and Sorting Networks

A compare-exchange on positions $(i, j)$ with $i < j$ puts the smaller key in position $i$ and the larger in position $j$:

$$
(a_i, a_j) \leftarrow (\min(a_i, a_j),\ \max(a_i, a_j))
$$

A sorting network for $n$ inputs is a sequence of such comparators that sorts every possible input. Comparators that touch disjoint positions can run at the same time; grouping them gives **layers**. The **size** is the number of comparators and the **depth** is the number of layers ([Wikipedia: Sorting network](https://en.wikipedia.org/wiki/Sorting_network)).

Plain reading: size is total work, depth is the number of steps if you have enough workers. On a warp, each layer becomes one round of shuffles plus min/max, so depth sets the latency and the number of shuffle instructions.

A useful check is the **0-1 principle**: a network sorts every input if and only if it sorts every input made of 0s and 1s. It turns proofs about networks into proofs about bit patterns, and it is what modern searches for optimal networks rely on.

### Bitonic and Odd-Even Merge Networks

Ken Batcher gave both practical families in 1968 ([Batcher, AFIPS 1968](https://en.wikipedia.org/wiki/Bitonic_sorter)).

- **Bitonic sort.** A bitonic sequence rises then falls (or can be rotated to do so). One layer of compare-exchanges between element $i$ and $i + n/2$ splits it into two bitonic halves with every element of the first half no larger than any in the second; recursing sorts it. Building bitonic sequences from sorted halves and merging them gives a full sort (the [[Sorting and Hashing on GPUs#Sorting Networks and Bitonic Sort|Sorting and Hashing]] note walks through it).
- **Odd-even merge sort.** Merge two sorted halves by recursively merging their odd-indexed and even-indexed elements, then fixing neighbours with one final layer.

For $n = 2^p$ inputs both have depth

$$
D(n) = \frac{p(p+1)}{2}
$$

([Shor, MIT 18.310 notes](https://math.mit.edu/%7Eshor/18.310/batcher.pdf)). Bitonic sort uses exactly $n/2$ comparators in every layer, so its size is $\frac{n}{2} \cdot \frac{p(p+1)}{2}$. Odd-even merge sort leaves some lanes idle in later layers and comes in under $\frac{n}{4}p^2$ ([Shor](https://math.mit.edu/%7Eshor/18.310/batcher.pdf)); solving its recurrence $S(n) = 2S(n/2) + M(n)$, $M(n) = 2M(n/2) + n/2 - 1$ gives $(p^2 - p + 4)\,2^{p-2} - 1$.

| $n$ | Depth | Bitonic size | Odd-even merge size | Best known size |
|---|---|---|---|---|
| 8 | 6 | 24 | 19 | 19 (optimal) |
| 16 | 10 | 80 | 63 | 60 |
| 32 | 15 | 240 | 191 | (not settled) |
| 256 | 36 | 4,608 | 3,839 | (not settled) |

The "best known" column is from the [Wikipedia table](https://en.wikipedia.org/wiki/Sorting_network); the other numbers follow from the formulas above. Worked check for $n = 32$: $p = 5$, depth $5 \cdot 6/2 = 15$, bitonic size $16 \cdot 15 = 240$, odd-even size $(25 - 5 + 4) \cdot 8 - 1 = 191$.

Why GPUs still mostly use **bitonic** despite its extra comparators: every layer has the same shape (each element pairs with the one whose index differs in one bit), which maps to a single `__shfl_xor_sync` with a constant lane mask. Odd-even merge has irregular layers where some lanes sit out, which on a SIMT machine still costs the full instruction.

### How Close to Optimal Small Networks Are

The optimal size and depth of a sorting network are known only for small $n$ ([Wikipedia](https://en.wikipedia.org/wiki/Sorting_network)):

- **Depth** is settled for $n \le 16$: Floyd and Knuth for $n \le 8$ in the 1960s, Parberry for 9 and 10 in 1991, Bundala and Závodný for 11 to 16 in 2014. For 16 inputs the optimum is 9 layers against bitonic's 10.
- **Size** is settled for $n \le 12$: Codish et al. proved 9 and 10 in 2014, Harder proved 11 and 12 in 2020. For 13 to 17 only bounds are known (for example 60 comparators is the best known for 16, with a lower bound of 55).
- **Recent progress** uses SAT solvers on networks too large to search directly. A 2025 arXiv paper builds a reflection-symmetric 28-channel network from "high-quality prefixes of 16- and 12-channel networks" and lowers the best known depth for 27 and 28 channels from 14 to 13 ([Wang, arXiv 2511.04107](https://arxiv.org/html/2511.04107v2)).

For GPU kernels this mostly matters for the in-lane part: a thread sorting its own 8 or 16 registers can use a best-known network (19 compare-exchanges for 8 instead of bitonic's 24) because irregular wiring costs nothing when no shuffle is involved.

## ***How We Got Here***
---
*Sorting networks are older than GPUs and were the first way GPUs sorted at all. Warp shuffles, then register-level designs like WarpSelect and reg-sort, moved them from shared memory into registers, and libraries turned them into reusable warp and block primitives.*

```mermaid
timeline
    1968 : Batcher's bitonic and odd-even merge networks
    1983 : AKS network, O(log n) depth, impractical constants
    2004-2006 : Bitonic sort in graphics shaders
    2012 : Kepler adds warp shuffle
    2014 : Depth optimality settled for n up to 16
    2017 : Faiss WarpSelect and reg-sort keep sorts in registers
    2020 : Size optimality settled for n up to 12
    2020s : CUB WarpMergeSort and rocPRIM warp_sort in libraries
```

- **1968, Batcher.** Bitonic and odd-even merge networks, built for hardware switching ([Wikipedia](https://en.wikipedia.org/wiki/Bitonic_sorter)).
- **1983, AKS.** Ajtai, Komlós and Szemerédi showed depth $O(\log n)$ and size $O(n \log n)$ are possible, but its constants are so large that it has very limited practical use ([Wikipedia](https://en.wikipedia.org/wiki/Sorting_network)).
- **Graphics era.** Before CUDA, GPU sorts were bitonic networks written as fragment programs (see [[Sorting and Hashing on GPUs#How We Got Here|Sorting and Hashing on GPUs]]). Early CUDA sorts such as GPU-Quicksort still finished small partitions with a bitonic sort in shared memory ([[Recursive and Adaptive Algorithms on GPUs]]).
- **2012, warp shuffle.** Kepler (compute capability 3.0) let lanes read each other's registers directly ([[Warp Divergence and Warp-Level Primitives]]), so a compare-exchange no longer needed a shared-memory round trip.
- **2017, registers become the sort buffer.** Faiss's WarpSelect kept per-lane queues and a warp-wide queue in registers and merged them with "odd-size merging networks", implementing compare-swap "using warp shuffles on a lane-stride register array" ([Johnson et al.](https://arxiv.org/pdf/1702.08734)). The same year Hou et al.'s reg-sort sorted segments up to 512 pairs entirely in registers ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).
- **Libraries.** CUB added warp-scope merge sort for its segmented sort; in the original pull request it "outperformed warp bitonic and single-thread odd-even sorts in most tested cases" ([CUB #357](https://github.com/NVIDIA/cub/issues/357)). AMD's rocPRIM ships `warp_sort` as a bitonic network ([rocPRIM](https://rocm.docs.amd.com/projects/rocPRIM/en/docs-7.2.3/warp_ops/sort.html)).

## ***How It Works***
---
*A register sort is a bitonic (or merge) network laid over a warp's registers: strides smaller than the warp become shuffles, strides inside a lane become register swaps. Most of the design is about how keys are spread across lanes and how they get back to memory coalesced.*

### One Key per Lane - A 32-Key Bitonic Sort with Shuffles

The simplest case: 32 keys, one per lane, sorted ascending by lane.

```cuda
__device__ float warp_bitonic_sort(float x) {
    const int lane = threadIdx.x & 31;
    for (int k = 2; k <= 32; k <<= 1) {          // length of the sorted runs being built
        for (int j = k >> 1; j > 0; j >>= 1) {   // distance to the partner lane
            float y = __shfl_xor_sync(0xffffffffu, x, j);
            bool ascending = (lane & k) == 0;    // which way this run should end up
            bool lower     = (lane & j) == 0;    // am I the lower index of the pair?
            x = (lower == ascending) ? fminf(x, y) : fmaxf(x, y);
        }
    }
    return x;
}
```

Line by line:

- **`lane`** is this thread's position 0 to 31 in the warp; it is also the key's position in the sequence.
- **Outer loop `k`** doubles the length of sorted runs: pairs, then 4s, 8s, 16s and finally the whole 32.
- **Inner loop `j`** is the bitonic merge for runs of length `k`: compare at distance `k/2`, then `k/4`, down to 1.
- **`__shfl_xor_sync(..., j)`** fetches the key of lane `lane ^ j`, the partner whose index differs in bit `j`. Every lane does this at once, so one instruction serves all 16 compare-exchanges of the layer.
- **`ascending`** flips direction for alternate runs so that two neighbouring runs together form a bitonic sequence. On the last pass (`k = 32`) `lane & 32` is always 0, so everything ends ascending.
- **`lower`** decides which side of the comparator this lane is: the lower lane of an ascending pair keeps the minimum, the upper keeps the maximum, and the reverse for a descending pair.
- **The select** compiles to a min or max plus a predicated move, with no branch.

The loops run $1 + 2 + 3 + 4 + 5 = 15$ times, matching depth $D(32) = 15$. Both lanes of a pair compute the same comparison and each keeps one side, so the warp performs 32 min/max per layer for 16 comparators: the doubled work that Hou et al. point to when they say binding one element per thread "wastes resources" ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)).

Two practical notes:

- **Key-value pairs.** Sorting `(score, index)` pairs needs a second shuffle for the payload, and the choice must use the same comparison for both, for example `bool take_y = lower == ascending ? y < x : y > x;` then select both key and value with `take_y`.
- **NaNs.** `fminf` and `fmaxf` return the non-NaN operand, so a NaN can vanish and the other key can appear twice. Sorting floats safely needs a total order, for example comparing the bit patterns mapped to unsigned integers, which is what radix sorts do ([[Numerics of Normalization and Softmax Kernels]] covers why non-finite scores show up).

### Many Keys per Lane - N-to-M Data-Thread Binding

One key per lane wastes half the comparisons and caps the sort at 32 keys. Reg-sort generalises to $N$ keys on $M$ threads, each thread holding $t = N/M$ keys in registers, with $M$ up to 32 ("M is set up to 32, which is the warp size") ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)). Their experiments vary $M \in \{2, 4, 8, 16, 32\}$ and $t \in \{1, 2, 4, 8, 16\}$, giving segments of 2 to 512 keys.

The network is the same; what changes is where each comparator's two keys live. Reg-sort uses three primitives:

| Primitive | When | Cost |
|---|---|---|
| `exch_local` | Both keys in the same thread's registers | One min and one max, no communication |
| `exch_intxn` | Partners in different threads, pattern that crosses ("intersect") | Shuffle, local compare-swap, conditional swap, shuffle back |
| `exch_paral` | Partners in different threads, parallel pattern | Same four-step shape with a different pairing |

The paper describes its exchange primitive as four steps: shuffle, compare and swap locally, conditionally swap, then shuffle again ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)). With $t$ keys per thread, each thread does real work on all $t$ keys at every layer, so the doubled-comparison waste of the one-key-per-lane version goes away for the in-thread layers.

The limit is the register file: "if N is too large, the occupancy is degraded" ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)). In their 13-bin segmented sort, "The first 8 and 9 bins use reg-sort to handle up to 256 pairs on Kepler GPU and 512 on Pascal respectively", then a shared-memory merge up to 2,048, then a grid-level path.

### Blocked vs Striped Layouts and the In-Register Transpose

Where key number $e$ of the warp's $N$ sits decides which strides are cheap:

- **Blocked:** thread $\ell$ holds keys $e = \ell t, \ldots, \ell t + t - 1$. Small strides ($j < t$) stay inside a thread; large strides are shuffles. Loading is easy if each thread reads $t$ consecutive keys, but those loads and stores are not [[Memory Coalescing|coalesced]] across the warp.
- **Striped (lane-stride):** register $r$ of lane $\ell$ holds key $e = 32r + \ell$. Strides below 32 are shuffles, and strides that are multiples of 32 stay in one lane. This is Faiss's layout: "swaps with a stride that is a multiple of 32" happen within a lane ([Johnson et al.](https://arxiv.org/pdf/1702.08734)). A striped store writes 32 consecutive keys per instruction, which is coalesced.

Reg-sort sorts in a blocked-style binding, then fixes the write pattern with an in-register transpose: shuffles with strides 1, 2, 4, 8, 16 ($\log_2 32 = 5$ rounds for a full warp) rearrange keys so that "the successive threads can write data to global memory in a cyclic manner for coalesced memory access." The paper finds this "striped write" pays off most when each thread holds more than 4 pairs ([Hou et al.](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf)). CUB solves the same problem with its `WarpExchange` and `BlockExchange` helpers, which go through shared memory ([[Shared Memory and Bank Conflicts]]).

### Warp Merge Sort

CUB's `WarpMergeSort<KeyT, ItemsPerThread, LogicalWarpThreads, ValueT>` sorts `ItemsPerThread` keys held by each thread of a logical warp whose size "Must be a power of two", using "a merge sorting method" with any less-than comparator. `Sort` is not stable; `StableSort` keeps equal keys in input order. Input is in a blocked arrangement, and a `TempStorage` object in shared memory carries the cross-thread traffic ([CUB WarpMergeSort](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpMergeSort.html)). Warp and block merge sort share one implementation that "differ[s] only in how they compute thread index and how they synchronize threads" ([BlockMergeSortStrategy](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1BlockMergeSortStrategy.html)).

```cuda
using WarpSort = cub::WarpMergeSort<float, 8, 32, int>;      // 8 keys + 8 values per lane
__shared__ typename WarpSort::TempStorage tmp[WARPS_PER_BLOCK];

float keys[8];  int vals[8];                                  // this lane's blocked slice
// ... load 256 keys of one segment, 8 per lane ...
WarpSort(tmp[warp_id]).StableSort(keys, vals, cuda::std::less<float>{});
```

- **The template line** fixes the shape at compile time: float keys, 8 per lane, 32 lanes, int payloads, so the warp sorts 256 pairs.
- **`tmp`** gives each warp its own slice of shared memory for the merge steps.
- **`keys`, `vals`** are register arrays; the compiler keeps them in registers only because every index into them is a compile-time constant after unrolling ([[Register Pressure and Spilling]]).
- **`StableSort`** sorts all 256 and leaves the result blocked: lane 0 holds the 8 smallest.

The design choice against a pure shuffle network: a merge does $O(n \log n)$ comparisons and its merge steps read from shared memory, while a bitonic network does $O(n \log^2 n)$ but never leaves registers. CUB's measurements for its segmented sort favoured merge sort ([CUB #357](https://github.com/NVIDIA/cub/issues/357)); a register-only network wins when shared memory is the scarcer resource or the sort is fused into a kernel that already uses it all.

### Odd-Size Merging Networks for Top-k

Top-k is where register networks do the most work today. Faiss's WarpSelect ([Johnson et al.](https://arxiv.org/pdf/1702.08734)):

1. Each lane keeps a small sorted **thread queue** of $t$ keys in registers ($t = 2$ for $k \le 32$, 3 for $k \le 128$, 4 for $k \le 256$, 8 for $k \le 1024$). A new key no smaller than the lane's worst queued key is rejected at once.
2. The warp keeps a **warp queue** of the best $k$ seen so far, striped across lanes and sorted.
3. When any lane's queue has a key better than the warp queue's worst, the warp sorts the thread queues and merges them into the warp queue with an **odd-size bitonic merge**: Batcher's network modified to take lengths that are not powers of two, by treating missing elements as dummies whose comparisons are skipped. "If some input data is already sorted, we can modify the network to avoid merging steps."

The register file caps it at $k \le 1024$. On a Titan X it ran at 55% of peak memory bandwidth at $k = 100$ and 16% at $k = 1000$, because larger queues mean larger merge networks ([Johnson et al.](https://arxiv.org/pdf/1702.08734)). That gap is why radix-select methods take over for large $k$ ([[Top-k and Sampling Kernels]]).

### Worked Example - 256 Expert Scores, Sort or Select

DeepSeek-V3 has 256 routed experts per MoE layer and activates 8 per token ([DeepSeek-V3 report](https://arxiv.org/abs/2412.19437)). Ignoring its group-limited step, one warp handles one token's 256 scores, 8 per lane in striped layout. Should it sort them?

**Full bitonic sort of 256.** $p = 8$, depth $8 \cdot 9 / 2 = 36$ layers. In striped layout, a layer with stride $j < 32$ is a shuffle layer and $j \in \{32, 64, 128\}$ is in-lane. Count the shuffle layers: runs of length 2 to 32 contribute $1 + 2 + 3 + 4 + 5 = 15$; runs of 64, 128 and 256 each have 5 strides below 32, adding 15. So 30 shuffle layers and 6 in-lane layers. With 8 keys per lane and a payload index, each shuffle layer is 16 shuffles per lane:

$$
30 \times 8 \times 2 = 480 \text{ shuffles per lane}
$$

plus 36 layers of 8 compare-selects.

**Eight rounds of warp argmax.** Each lane finds its best of 8 locally (7 compares), then a butterfly over 32 lanes takes $\log_2 32 = 5$ shuffle steps on (score, index), and the winner is masked out before the next round:

$$
8 \times 5 \times 2 = 80 \text{ shuffles per lane}
$$

Plain reading: for $k = 8$ out of 256, repeated selection needs about a sixth of the shuffles of a full sort, which is why routing kernels use warp reductions. NVIDIA's TensorRT-Edge-LLM router describes "Fused softmax and top-k selection in a single kernel pass" with "Warp-level butterfly reductions (no shared memory needed)" for power-of-two expert counts up to 256 ([TensorRT-Edge-LLM](https://nvidia.github.io/TensorRT-Edge-LLM/0.11.1/cpp_api/kernels/moeTopkSoftmaxKernels.html)). FlashInfer's fused DeepSeek router limits a group to at most 32 experts and requires `topk <= 8` on both branches, sizes that fit one warp ([FlashInfer](https://docs.flashinfer.ai/generated/flashinfer.fused_moe.fused_topk_deepseek.html)). The sort becomes the better deal as $k$ grows toward $n$; Modular's block-wide bitonic top-k replaced a two-stage sequential-extraction approach that did poorly "when k is close to N", for an indexer with $k = N = 2048$ ([Modular](https://docs.modular.com/max/api/kernels/nn/topk_bitonic/)). By this note's own count (not a measurement), selection costs about $10k$ shuffles per lane against 480 for the sort, so for 256 keys the crossover is a $k$ in the dozens, not 8.

### Worked Example - What 1024 Keys per Warp Costs in Registers

An NVIDIA SM from compute capability 7.5 to 12.x has 65,536 32-bit registers and allows at most 255 per thread ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), see [[Register Pressure and Spilling]]).

Sorting 1,024 float keys with int payloads per warp means $1024 / 32 = 32$ keys and 32 payloads per lane: 64 registers just for data. With addressing, loop state and temporaries, say 96 registers per thread. Then

$$
\text{resident warps per SM} = \left\lfloor \frac{65{,}536}{96 \times 32} \right\rfloor = 21
$$

and on an H100, which holds at most 64 warps per SM, that is $21/64 \approx 33\%$ occupancy, before block-size rounding. Doubling to 2,048 keys per warp pushes data alone to 128 registers and leaves about 10 to 13 warps. Plain reading: register sorts trade occupancy for zero shared-memory traffic, which is fine when each warp has a lot of independent compare-select work to hide latency with ([[Occupancy and Latency Hiding]]), and why reg-sort stops at 256 to 512 pairs and hands bigger segments to a shared-memory merge.

### Where Small Sorts Show Up

```mermaid
flowchart LR
    A[How many keys per independent sort?] --> B{up to ~16}
    A --> C{~32 to ~512}
    A --> D{~512 to a few thousand}
    A --> E{much larger}
    B --> B1[One thread: best-known network in registers]
    C --> C1[One warp: bitonic over shuffles or warp merge sort]
    D --> D1[One block: register tiles + shared-memory merge]
    E --> E1[Device: radix sort or merge sort with Merge Path]
```

| Use | What gets sorted | Typical method | Note |
|---|---|---|---|
| Segmented sort, short segments | Rows of a sparse matrix, short buckets | reg-sort bins, CUB warp merge sort | [[Segmented Reductions and Sorts on GPUs]] |
| Merge sort base case | Per-block tiles before merge rounds | `BlockMergeSort`, register networks per thread | [[Merge Path Partitioning]] |
| Top-k with small $k$ | Running best-$k$ lists | WarpSelect, odd-size merge networks | [[Top-k and Sampling Kernels]] |
| Graph ANN candidate lists | Top-M buffers per query | Single-warp bitonic up to 512, block radix above | [[Approximate Nearest Neighbor Search on GPUs]] |
| MoE routing | Expert scores per token | Usually $k$ rounds of warp argmax, not a sort | [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] |
| Sparse-attention indexers | Token scores per query, $k$ near $n$ | Block-wide bitonic top-k | Modular `topk_bitonic` |
| SpGEMM | Column indices of each output row | Segmented sort tiers | [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] |

## ***Where It Is Now***
---
*As of December 2026 register sorts are a mature building block hidden inside libraries; the active work is in top-k for LLM serving and in tighter networks found by SAT search.*

- **NVIDIA CCCL.** `cub::WarpMergeSort` and `cub::BlockMergeSort` are the supported warp and block sorts, with `Sort`, `StableSort`, key-value overloads and partial-tile overloads; the `valid_items`-only overloads that need no out-of-bounds sentinel were added in version 3.6 ([CUB docs](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpMergeSort.html)). The CUB warp-wide primitives page lists `WarpMergeSort` as its only warp sort ([CUB warp-wide](https://nvidia.github.io/cccl/unstable/cub/warp_wide.html)). A CCCL pull request titled "`WarpShuffleSort`" exists (#12361); this run could not read it, so its design and status are unconfirmed.
- **AMD.** `rocprim::warp_sort` "currently implements parallel bitonic sort", is not stable, and works on power-of-two virtual wave sizes up to the hardware wavefront ([rocPRIM](https://rocm.docs.amd.com/projects/rocPRIM/en/docs-7.2.3/warp_ops/sort.html)); on a 64-lane wavefront a one-key-per-lane sort needs $6 \cdot 7/2 = 21$ layers instead of 15 ([[ROCm and HIP]]).
- **Triton.** `tl.sort` and `tl.topk` work on register tiles; `tl.topk` needs $k$ to be "a positive power of two no larger than the selected dimension", supports only the last dimension, and returns results "in sorted order (largest first)" ([Triton docs](https://triton-lang.org/main/python-api/generated/triton.language.topk.html)). See [[Triton]].
- **LLM serving.** Top-k in routers, samplers and sparse-attention indexers is the main new consumer. Small-$k$ routers rely on warp reductions ([TensorRT-Edge-LLM](https://nvidia.github.io/TensorRT-Edge-LLM/0.11.1/cpp_api/kernels/moeTopkSoftmaxKernels.html), [FlashInfer](https://docs.flashinfer.ai/generated/flashinfer.fused_moe.fused_topk_deepseek.html)); indexers that keep thousands of tokens use block-wide bitonic sorts, as in Modular's `topk_bitonic` for "the DeepSeek-V3 / MiniMax-M3 indexer config" with $N$ up to 2,048 ([Modular](https://docs.modular.com/max/api/kernels/nn/topk_bitonic/)).
- **Network theory.** Optimal depth is known up to 16 inputs and optimal size up to 12; SAT-assisted constructions keep lowering upper bounds for larger $n$, most recently depth 13 for 27 and 28 channels (arXiv, November 2025) ([Wang](https://arxiv.org/html/2511.04107v2)). These improve in-lane sorts and fixed-size kernels; warp-level code still prefers bitonic for its uniform shuffle pattern.

## ***Trade-offs & Open Problems***
---
*Register sorts buy branch-free, memory-free sorting with extra comparisons and register pressure. Choosing between network, merge and selection depends on n, k, payload size and what else the kernel needs its registers and shared memory for.*

| Choice | Wins when | Costs |
|---|---|---|
| Bitonic over shuffles | $n \le$ a few hundred per warp, shared memory busy, fused into a larger kernel | $O(n \log^2 n)$ work; each cross-lane comparator done on both lanes |
| Odd-even or best-known network | Inside one thread, where irregular wiring is free | Irregular across lanes; idle lanes still cost instructions |
| Warp or block merge sort | Larger $n$, arbitrary comparators, stability needed | Shared memory traffic and barriers |
| Repeated warp argmax | Small $k$ out of a few hundred (MoE routers) | Cost grows linearly with $k$ |
| Radix sort or radix select | Large $n$ or large $k$, fixed-width keys | Multi-pass, global memory, no custom comparator |

Open problems and sharp edges:

- **Stability.** Bitonic networks are not stable; rocPRIM's warp sort says so explicitly. Stable small sorts need either a merge-based design (CUB `StableSort`) or the original index folded into the key, which costs payload registers.
- **Register ceiling.** Data registers grow linearly with keys per lane, and payloads double them; beyond roughly 512 pairs per warp occupancy falls fast (see the worked example). Packing two 16-bit keys into one 32-bit register halves the shuffle count but complicates the compare.
- **NaN and total order.** Min/max-based compare-exchange is not a permutation when NaNs are present; production code compares order-preserving integer encodings.
- **Determinism of ties.** Equal keys may end in different payload order across implementations or warp sizes, which matters for reproducible top-k and routing ([[Deterministic and Batch-Invariant Kernels]]).
- **Warp size portability.** Code written for 32 lanes needs an extra layer and different masks on 64-lane AMD wavefronts.
- **Where the crossover sits.** Between selection, network sort and radix select the best choice depends on $n$, $k$, data distribution and hardware; libraries such as cuVS default to an automatic choice ("Start with `SelectAlgo::kAuto`") rather than a fixed rule ([cuVS k-selection](https://docs.nvidia.com/cuvs/user-guide/api-guides/other-ap-is/k-selection)).

## ***Resources***
---
*Start with Hou et al. for the register-level mechanics, Johnson et al. for odd-size merge networks in top-k, and the CUB and rocPRIM docs for what you can call today.*

- [Fast Segmented Sort on GPUs](https://synergy.cs.vt.edu/pubs/papers/hou-fast-segment-ics17.pdf): Hou, Liu, Wang and Feng, ICS 2017. reg-sort, N-to-M binding, exchange primitives, striped writes, 13-bin segmented sort.
- [Billion-scale similarity search with GPUs](https://arxiv.org/pdf/1702.08734): Johnson, Douze and Jégou, 2017. WarpSelect, odd-size merging networks over lane-stride registers.
- [CUB WarpMergeSort](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1WarpMergeSort.html) and [BlockMergeSortStrategy](https://nvidia.github.io/cccl/unstable/cub/api/classcub_1_1BlockMergeSortStrategy.html): current API.
- [CUB #357](https://github.com/NVIDIA/cub/issues/357): segmented sort design, warp merge sort vs warp bitonic.
- [rocPRIM warp sort](https://rocm.docs.amd.com/projects/rocPRIM/en/docs-7.2.3/warp_ops/sort.html): AMD's bitonic warp sort.
- [Sorting network (Wikipedia)](https://en.wikipedia.org/wiki/Sorting_network): optimal size and depth tables and who proved them.
- [Batcher's networks, MIT 18.310 notes](https://math.mit.edu/%7Eshor/18.310/batcher.pdf): Shor. Odd-even merge sort recurrences and depth.
- [Depth-13 Sorting Networks for 28 Channels](https://arxiv.org/html/2511.04107v2): Wang, arXiv 2025. SAT-assisted network construction.
- [TensorRT-Edge-LLM MoE top-k softmax](https://nvidia.github.io/TensorRT-Edge-LLM/0.11.1/cpp_api/kernels/moeTopkSoftmaxKernels.html), [FlashInfer fused DeepSeek top-k](https://docs.flashinfer.ai/generated/flashinfer.fused_moe.fused_topk_deepseek.html): router kernels.
- [Modular topk_bitonic](https://docs.modular.com/max/api/kernels/nn/topk_bitonic/): block-wide bitonic top-k for sparse-attention indexers.
- [Triton tl.topk](https://triton-lang.org/main/python-api/generated/triton.language.topk.html): tile-level top-k.

## ***Related Notes***
---
*Register sorts are the bottom tier of GPU sorting and the core of top-k; these notes cover the tiers above and the hardware below.*

- [[Sorting and Hashing on GPUs]] — Device-wide radix and merge sorts, and the bitonic basics.
- [[Segmented Reductions and Sorts on GPUs]] — Size-binned segmented sort that uses register networks for short segments.
- [[Merge Path Partitioning]] — How merge-sort rounds split work after tiles are sorted.
- [[Top-k and Sampling Kernels]] — WarpSelect, radix select and sampling built on small sorts.
- [[Approximate Nearest Neighbor Search on GPUs]] — Top-M candidate buffers sorted in registers.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Where router top-k sits in an MoE layer.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles, masks and why fixed control flow matters.
- [[Register Pressure and Spilling]] — The register budget that caps keys per lane.
- [[Occupancy and Latency Hiding]] — What the register cost does to resident warps.
- [[Memory Coalescing]] — Why sorted results are transposed before they are stored.
- [[Shared Memory and Bank Conflicts]] — The alternative staging area for merges and exchanges.
- [[Parallel Reduction and Scan]] — Butterfly reductions behind warp argmax.
- [[Deterministic and Batch-Invariant Kernels]] — Tie order and reproducible top-k.
- [[Recursive and Adaptive Algorithms on GPUs]] — Quicksort variants that finish with small network sorts.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — Per-row index sorting in sparse products.
- [[Group-By Aggregation Kernels on GPUs]] — Sort-then-reduce aggregation over small groups.
- [[ROCm and HIP]] — 64-lane wavefronts and rocPRIM.
- [[Triton]] — Tile-level sort and top-k.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Overlapping windows, each sorted in one block, as a repair for nearly sorted lists.
