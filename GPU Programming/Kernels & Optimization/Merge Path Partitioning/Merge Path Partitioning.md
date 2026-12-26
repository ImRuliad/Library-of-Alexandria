---
tags:
  - gpu-programming
  - kernels-and-optimization
  - cuda
  - cub
  - merge
  - load-balancing
  - sparse
  - irregular-parallelism
status: complete
sources:
  - https://arxiv.org/pdf/1406.2628
  - https://birk.net.technion.ac.il/files/2021/01/OdehGreenMwassiShmueliBirk-MergePath-ParallelMergingMadeSimple-IPDPS_Workshops2012.pdf
  - https://www.cs.ucdavis.edu/~amenta/f15/GPUmp.pdf
  - https://arxiv.org/abs/1303.4312
  - https://github.com/dumerrill/merge-spmv
  - https://moderngpu.github.io/merge.html
  - https://moderngpu.github.io/loadbalance.html
  - https://moderngpu.github.io/sets.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceMerge.html
  - https://nvidia.github.io/cccl/unstable/cub/api/namespacecub_1a1b6e2aaf857cfd72861cf2499bf9acb3.html
  - https://nvidia.github.io/cccl/unstable/cccl/3.0_migration_guide.html
  - https://rocm.docs.amd.com/projects/hipCUB/en/docs-7.14.0/doxygen/html/device__merge_8hpp_source.html
  - https://arxiv.org/pdf/1803.08601
  - https://experts.umn.edu/en/publications/mergepath-spmm-parallel-sparse-matrix-matrix-algorithm-for-graph-/
  - https://arxiv.org/pdf/2301.04792
  - https://arxiv.org/pdf/2212.08964
  - https://arxiv.org/pdf/2605.07391
  - https://ar5iv.labs.arxiv.org/html/2301.03598
created: 2026-12-13
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Merge Grid and Its Path|The Merge Grid and Its Path]]
    - [[#Cross Diagonals and the Binary Search|Cross Diagonals and the Binary Search]]
    - [[#Worked Example - Two Workers, Eight Keys|Worked Example - Two Workers, Eight Keys]]
    - [[#Cost of the Split|Cost of the Split]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Diagonal Search in CUDA|The Diagonal Search in CUDA]]
    - [[#Two-Level Partitioning on a GPU|Two-Level Partitioning on a GPU]]
    - [[#Worked Example - What the Partition Pass Costs on an H100|Worked Example - What the Partition Pass Costs on an H100]]
    - [[#Beyond Merging - Load-Balancing Search|Beyond Merging - Load-Balancing Search]]
    - [[#Merge-Based CSR SpMV and the Carry Fix-Up|Merge-Based CSR SpMV and the Carry Fix-Up]]
    - [[#Duplicates, Stability and Balanced Path|Duplicates, Stability and Balanced Path]]
    - [[#Relation to Stream-K|Relation to Stream-K]]
    - [[#Using It Today|Using It Today]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Merge Path splits the merge of two sorted lists into equal pieces by binary-searching evenly spaced cross diagonals of a grid. The same trick gives every GPU thread exactly the same number of steps on any problem that can be phrased as "walk two sorted lists together", which is why it shows up in merge sort, sparse matrix kernels, graph traversal and segmented reductions.*

- **The idea.** Merging $A$ and $B$ traces a staircase path through an $|A| \times |B|$ grid. The $k$-th output sits on cross diagonal $i + j = k$, and where the path crosses that diagonal can be found by binary search without merging anything first ([Green, Odeh and Birk](https://arxiv.org/pdf/1406.2628)).
- **The payoff.** Search the diagonals $k = 0, n/p, 2n/p, \ldots$ and each of $p$ workers gets exactly $n/p$ outputs and merges its slice alone, with "no communication ... required among the cores" and time $O(n/p + \log n)$.
- **On GPUs** it is done in two levels: a small kernel finds one split per tile in global memory, then each thread finds its own split inside the tile in shared memory and merges a fixed `VT` items in registers ([ModernGPU](https://moderngpu.github.io/merge.html); [GPU Merge Path](https://www.cs.ucdavis.edu/~amenta/f15/GPUmp.pdf)).
- **The generalization.** Merging a prefix sum of item sizes with the natural numbers 0, 1, 2, ... gives *load-balancing search*: every thread gets the same number of (item boundaries + work units). Merge-based CSR SpMV is this with row ends and nonzero indices, and partial rows are repaired by a carry fix-up ([merge-spmv](https://github.com/dumerrill/merge-spmv)).
- **Where it is now (Dec 2026).** CUB ships `cub::MergePath` and `cub::DeviceMerge` (unstable merge, tunable); CUB's merge-path `DeviceSpmv` was removed in CCCL 3.0 in favour of cuSPARSE; research keeps it as the default split for irregular sparse work (MERBIT, arXiv May 2026), while it still loses to plain row-per-thread schedules on regular, high-degree matrices.

## ***The Problem***
---
*A GPU wants identical work per thread, but merging and most sparse work don't come in identical pieces. Cutting by input position gives some threads far more output than others; Merge Path cuts by output position instead.*

The naive split cuts $A$ into $p$ equal chunks and binary-searches each cut point in $B$. That balances $A$ but not $B$: if most of $B$ falls between two cut points of $A$, one worker merges most of the data. The Merge Path authors note that in Shiloach and Vishkin's classic scheme a processor may get up to $2N/p$ elements, and "such a load imbalance can cause a 2X increase in latency!" ([Green, Odeh and Birk](https://arxiv.org/pdf/1406.2628)).

The same shape of problem appears whenever work is "a list of items of uneven size":

| Workload | List $A$ | List $B$ | Imbalance without Merge Path |
|---|---|---|---|
| Merge two sorted arrays ([[Sorting and Hashing on GPUs]]) | Keys of $A$ | Keys of $B$ | A cut in $A$ can own most of $B$ |
| Merge sort rounds | Left run | Right run | Same, every round |
| CSR SpMV ([[Sparse Linear Algebra on GPUs]]) | Row end offsets | Nonzero indices 0..nnz-1 | One long row stalls its warp or block |
| Graph advance ([[Graph Analytics on GPUs]]) | Prefix sum of frontier degrees | Edge indices | Hubs with millions of edges |
| Segmented reduce ([[Segmented Reductions and Sorts on GPUs]]) | Segment ends | Element indices | Power-law segment lengths |
| Sort-merge join ([[GPU Databases and Dataframes]]) | Left keys | Right keys | Skewed key ranges |

The goal is a split that depends only on $|A| + |B|$, not on how the values are distributed, found cheaply and in parallel, with no atomics and no communication between workers.

## ***Foundations***
---
*Three facts make it work: a merge is a monotone path through a grid, every cross diagonal crosses that path exactly once, and the crossing point can be found by comparing one element of each list per step.*

### The Merge Grid and Its Path

Lay $A$ along one axis and $B$ along the other. Define the merge matrix $M[i, j] = 1$ if $A[i] > B[j]$, else 0. The merge path starts at the top-left corner and at each point $(i, j)$ steps one way if $A[i] > B[j]$ (output $B[j]$) and the other way otherwise (output $A[i]$), until it reaches the far corner ([Green, Odeh and Birk](https://arxiv.org/pdf/1406.2628)).

- Walking the path *is* the merge: each step emits one output element.
- Any stretch of the path consumes a contiguous run of $A$ and a contiguous run of $B$, and non-overlapping stretches consume disjoint elements (the paper's Lemmas 2 and 3). So a stretch is a self-contained sub-merge.

### Cross Diagonals and the Binary Search

Cross diagonal $k$ is the set of grid points with $i + j = k$. Every step moves from diagonal $k$ to diagonal $k + 1$, so the $k$-th point of the path lies on the $k$-th diagonal (Lemma 8), and splitting the path into $p$ equal parts is the same as finding where it crosses $p - 1$ equally spaced diagonals (Theorem 9).

Along any cross diagonal, the values of $M$ are "a monotonically non-increasing sequence", ones then zeros, so there is a single transition and the path crosses at that transition (Corollary 12, Theorem 14). Finding a transition in a sorted 0/1 sequence is a binary search, and each probe compares one element of $A$ with one element of $B$; "neither the matrix nor the path" has to be built.

The split for output rank $k$ is the number $i$ of elements taken from $A$ (the rest, $j = k - i$, come from $B$). With the stable rule "on a tie, $A$ goes first", $i$ is valid when

$$
A[i-1] \le B[k-i] \quad\text{and}\quad B[k-i-1] < A[i]
$$

*In words:* the last $A$ element taken is no larger than the first $B$ element left behind, and the last $B$ element taken is strictly smaller than the first $A$ element left behind (strict, because an equal $A$ element should have come first). Out-of-range indices count as $-\infty$ or $+\infty$. The search runs over $i \in [\max(0, k - |B|),\ \min(k, |A|)]$, at most $\lceil \log_2(\min(|A|, |B|) + 1) \rceil$ probes. Siebert and Träff call the pair $(i, j)$ the *co-ranks* of output rank $k$ and give the same $O(\log \min(m, n))$ bound ([Siebert and Träff](https://arxiv.org/abs/1303.4312)).

### Worked Example - Two Workers, Eight Keys

$A = [1, 4, 6, 9]$, $B = [2, 3, 7, 8]$. The full path, one row per output:

| Diagonal $k$ | Point $(i, j)$ before step | Compare | Output | From |
|---|---|---|---|---|
| 0 | (0, 0) | 1 vs 2 | 1 | A |
| 1 | (1, 0) | 4 vs 2 | 2 | B |
| 2 | (1, 1) | 4 vs 3 | 3 | B |
| 3 | (1, 2) | 4 vs 7 | 4 | A |
| 4 | (2, 2) | 6 vs 7 | 6 | A |
| 5 | (3, 2) | 9 vs 7 | 7 | B |
| 6 | (3, 3) | 9 vs 8 | 8 | B |
| 7 | (3, 4) | 9 vs end | 9 | A |

With two workers, worker 1 searches diagonal 4. Range $i \in [0, 4]$: probe $i = 2$: is $A[2] = 6 \le B[1] = 3$? No, so fewer than 3 come from $A$: hi becomes 2. Probe $i = 1$: $A[1] = 4 \le B[2] = 7$? Yes, so take at least 2 from $A$: lo becomes 2. Result $i = 2$, $j = 2$: worker 0 merges $[1, 4]$ with $[2, 3]$, worker 1 merges $[6, 9]$ with $[7, 8]$. Two probes, no communication, and the table's row $k = 4$ confirms the point $(2, 2)$. (The same split is worked from the other side in [[Sorting and Hashing on GPUs#Merge Sort and Merge Path|Sorting and Hashing on GPUs]].)

### Cost of the Split

For $N = |A| + |B|$ outputs and $p$ workers ([Green, Odeh and Birk](https://arxiv.org/pdf/1406.2628)):

$$
T_{\text{parallel}} = O\!\left(\frac{N}{p} + \log N\right), \qquad W = O(N + p \log N)
$$

*In words:* each worker does one binary search ($\log N$) and then its $N/p$ sequential steps; total work is the merge itself plus one search per worker. That is work-optimal while $p \log N \lesssim N$, which the paper states as $p < N / \log N$.

*Numbers:* merging two arrays of $2^{28}$ keys ($N = 2^{29}$) over 270,336 threads (every resident thread on an H100 SXM, 132 SMs × 2,048) gives each thread 1,986 outputs and one search of at most 29 probes, so searching is about 1.5% of each thread's steps. The catch on a GPU is not the count but the kind of access: the merge's own loads are coalesced, the search probes are scattered (see the H100 example below).

## ***How We Got Here***
---
*Balanced parallel merging is a 1980s PRAM problem; Merge Path made it simple enough to implement in a page of code, and GPU libraries turned "merge two lists" into a general recipe for irregular work.*

```mermaid
timeline
    title Merge Path from PRAM theory to GPU libraries
    1981 : Shiloach and Vishkin parallel merge, up to 2N/p per processor
    2012 : Merge Path (Odeh, Green, Mwassi, Shmueli, Birk, IPDPS workshops)
         : GPU Merge Path (Green, McColl, Bader, ICS 12)
    2013 : Co-ranking, stable and synchronization-free (Siebert and Traff)
    2014 : Extended Merge Path paper with segmented, cache-aware variant
    2016 : Merge-based CSR SpMV (Merrill and Garland, SC16), shipped in CUB
    2018 : Merge-based SpMM (Yang, Buluc, Owens, Euro-Par)
    2023 : Stream-K for GEMM, loops abstraction, MergePath-SpMM for GNNs
    CCCL 2.7 to 3.4 : cub DeviceMerge added, cub DeviceSpmv removed in 3.0, env overloads in 3.4
    2026 : MERBIT precomputed merge-path SpMV
```

- **2012, two papers in one year.** Odeh, Green, Mwassi, Shmueli and Birk introduced Merge Path for multicore CPUs at an IPDPS workshop; Green, McColl and Bader built the GPU version for ICS '12 on a Tesla C1060 and a Fermi M2070. On Fermi, a partition kernel split the merge across 112 blocks of 128 threads and a second kernel merged through shared-memory windows; it was "10X faster than the fast parallel merge supplied in the CUDA Thrust library" at the time and averaged 20× (integers) and 50× (floats) over a serial x86 merge ([GPU Merge Path](https://www.cs.ucdavis.edu/~amenta/f15/GPUmp.pdf)).
- **2013 to 2014, theory tidied.** Siebert and Träff's co-ranking gave a "perfectly load-balanced, stable, parallel merge" usable on shared and distributed memory ([arXiv 1303.4312](https://arxiv.org/abs/1303.4312)). The extended Merge Path paper added a *segmented* variant that merges cache-sized windows one after another and showed that "3-way associativity suffices to guarantee collision freedom"; on 40 Xeon cores it reached 28× to 32× at 50M elements ([arXiv 1406.2628](https://arxiv.org/pdf/1406.2628)).
- **ModernGPU.** Sean Baxter's library made the GPU pattern concrete: a coarse `MergePathPartitions` search per tile, a fine per-thread search in shared memory, exactly `VT` serial steps per thread, and the generalization to *load-balancing search* and *Balanced Path* for set operations ([ModernGPU merge](https://moderngpu.github.io/merge.html); [load balance](https://moderngpu.github.io/loadbalance.html); [sets](https://moderngpu.github.io/sets.html)).
- **2016, sparse kernels.** Merrill and Garland treated CSR SpMV as a merge of row offsets with nonzero indices, getting "predictable performance that is substantially uncorrelated to the distribution of nonzeros among rows". On a K40m the `circuit5M` matrix took 6.92 ms with merge-based SpMV versus 316.8 ms with cuSPARSE CsrMV of the time ([merge-spmv](https://github.com/dumerrill/merge-spmv)).
- **2018 to 2023, spread.** Merge-based splits moved into SpMM ([Yang, Buluç and Owens](https://arxiv.org/pdf/1803.08601)), GNN SpMM ([MergePath-SpMM, ISPASS 2023](https://experts.umn.edu/en/publications/mergepath-spmm-parallel-sparse-matrix-matrix-algorithm-for-graph-/)), graph advance ([[Graph Analytics on GPUs]]) and, as the same "equal work, fix up partials" idea, dense GEMM with Stream-K ([[Persistent Kernels and Stream-K]]). Osama, Porumbescu and Owens's `loops` separated the schedule from the work, writing merge-path SpMV in 36 lines instead of CUB's 503 ([arXiv 2301.04792](https://arxiv.org/pdf/2301.04792)).

## ***How It Works***
---
*A GPU merge-path kernel is a search followed by a fixed-length serial loop. The search is done twice, once per tile in global memory and once per thread in shared memory, so every thread ends up with the same `VT` steps and the loop can be fully unrolled into registers.*

### The Diagonal Search in CUDA

```cuda
// Returns i = how many of the first `diag` outputs come from A.
// Ties go to A (stable). B supplies the remaining diag - i.
template <typename T>
__device__ int merge_path(const T* A, int a_len, const T* B, int b_len, int diag) {
    int lo = max(0, diag - b_len);        // can't take more than b_len from B
    int hi = min(diag, a_len);            // can't take more than a_len from A
    while (lo < hi) {
        int mid = (lo + hi) >> 1;
        if (A[mid] <= B[diag - 1 - mid])  // A[mid] belongs before B[diag-1-mid]
            lo = mid + 1;                 // so the split takes more from A
        else
            hi = mid;                     // otherwise fewer from A
    }
    return lo;
}
```

Line by line:

- `lo` and `hi` bound the answer: a diagonal near the start or end of the grid can't take more items from a list than it has.
- Each probe pairs $A[\text{mid}]$ with the $B$ element on the same diagonal, $B[\text{diag} - 1 - \text{mid}]$. That pairing is what keeps the search on the diagonal.
- `<=` encodes the tie rule. Using `<` instead would send ties to $B$ first; both are correct merges, but every thread must use the same rule or slices overlap or leave gaps.
- The loop runs at most $\lceil \log_2(\min(|A|, |B|) + 1) \rceil$ times; on the eight-key example it ran twice and returned 2.

CUB exposes the same function as `cub::MergePath(keys1, keys2, keys1_count, keys2_count, diag, binary_pred)`, which "computes the intersection of the diagonal `diag` with the merge path" and returns the count taken from the first sequence ([CUB docs](https://nvidia.github.io/cccl/unstable/cub/api/namespacecub_1a1b6e2aaf857cfd72861cf2499bf9acb3.html)). I checked the search and the tie rule against a reference stable merge with a script over 2,000 random inputs with many duplicates.

### Two-Level Partitioning on a GPU

```mermaid
flowchart LR
    P["Partition kernel:<br/>one search per tile<br/>diagonal = t * NT * VT"] --> G["Global array of<br/>tile split points"]
    G --> L["Merge kernel, block t:<br/>load A and B slices<br/>into shared memory"]
    L --> S["Each thread searches<br/>diagonal = tid * VT<br/>in shared memory"]
    S --> M["Serial merge:<br/>exactly VT steps,<br/>unrolled, in registers"]
    M --> W["Write VT outputs<br/>(transpose via smem<br/>for coalesced stores)"]
```

1. **Coarse split.** A small kernel (or the first part of the merge kernel) searches the diagonals $t \cdot NT \cdot VT$ for every tile $t$, where $NT$ is threads per block and $VT$ items per thread. ModernGPU describes this as "a coarse-grained search over the inputs in global memory [that] breaks the problem into tiles with workloads of constant size" ([ModernGPU merge](https://moderngpu.github.io/merge.html)).
2. **Load the tile.** Block $t$ loads $A[a_t : a_{t+1}]$ and $B[b_t : b_{t+1}]$, together exactly $NT \cdot VT$ keys, into shared memory with coalesced loads ([[Memory Coalescing]]). ModernGPU stores "A's contributions in (0, aCount) and B's contributions in (aCount, aCount + bCount)" and pads one slot because the next key is prefetched.
3. **Fine split.** Every thread runs the same search on diagonal $\text{tid} \cdot VT$ within the tile. The diagonal is short (at most $NT \cdot VT$) and in shared memory, so it is fast; watch for bank conflicts from the scattered probes ([[Shared Memory and Bank Conflicts]]).
4. **Serial merge.** "Each thread performs exactly VT iterations, consuming VT input and emitting VT output." Because the count is a compile-time constant, the loop unrolls and the outputs stay in registers ([[Register Pressure and Spilling]]).
5. **Store.** Outputs go back through shared memory so the global store is coalesced.

ModernGPU's example uses $NT = 128$, $VT = 11$: 1,408 outputs per tile, and its merge "achieves throughputs greater than half peak bandwidth" ([ModernGPU merge](https://moderngpu.github.io/merge.html)). The original GPU paper used a sliding window instead of one big tile: "take a window consisting of the Z largest elements of each of the partitions and place them in local shared memory", then slide ([GPU Merge Path](https://www.cs.ucdavis.edu/~amenta/f15/GPUmp.pdf)).

### Worked Example - What the Partition Pass Costs on an H100

Merge two arrays of $2^{28}$ 32-bit keys on an H100 SXM (3.35 TB/s HBM3, see [[Roofline Model and Arithmetic Intensity]]).

- **The merge itself** reads $2^{29} \times 4$ B and writes the same: 4.29 GB, so at best about **1.28 ms**. It does about one comparison per 8 bytes moved, so it is purely bandwidth-bound.
- **The coarse search** with 1,408-output tiles needs $\lceil 2^{29} / 1408 \rceil = 381{,}301$ searches of at most 29 probes, each probe reading one key from each list: about **22.1 million** loads, 4% as many as the 537 million keys the merge reads.
- **But in bytes**, each scattered probe pulls a whole 32-byte sector for 4 useful bytes. If every probe missed in cache that would be about **0.71 GB**, a sixth of the merge's own traffic, and latency-bound rather than streaming. In practice the last few probes of each search land in the same sector and many land in L2, so the real cost is lower; this upper bound is my own estimate, not a measured number.

*What it tells you:* bigger tiles (larger $VT$ or $NT$) cut the number of global searches in proportion, which is one reason merge kernels push $VT$ as high as registers allow; and the fine searches, which are in shared memory, cost almost nothing by comparison ($\log_2 1408 \approx 11$ probes per thread).

### Beyond Merging - Load-Balancing Search

Many irregular kernels have this shape: item $r$ produces $c_r$ units of work (edges of a vertex, nonzeros of a row, outputs of an expand). Take the exclusive prefix sum $s$ of the counts and "merge" it with the natural numbers $0, 1, 2, \ldots$ (one per work unit). The merge path then tells each unit which item made it, and every thread gets the same number of steps. ModernGPU calls this **load-balancing search**: "An upper-bound `MergePath` search divides input arrays A (the natural numbers) and B (the scan of counts)", and describes it as "kind of scan inverse" ([ModernGPU](https://moderngpu.github.io/loadbalance.html)).

The steps per thread are

$$
\text{steps per thread} = \frac{U + R}{P}
$$

*In words:* $U$ work units plus $R$ item boundaries, divided evenly over $P$ threads; an item with no work still costs one step, and a huge item is simply spread over many threads.

*Numbers:* a graph frontier with $R = 10^6$ vertices and $U = 2 \times 10^7$ edges, where one hub owns $2 \times 10^6$ edges. With one warp per vertex, the hub's warp needs $2 \times 10^6 / 32 = 62{,}500$ iterations while the average vertex needs one. With load-balancing search over $P = 270{,}336$ H100 threads, every thread takes $\approx 78$ steps, hub or not. This is the "LB" schedule in Gunrock and the static half of [[Work Stealing and Dynamic Load Balancing]].

### Merge-Based CSR SpMV and the Carry Fix-Up

Merrill and Garland merge "(A) the CSR row-offsets" with "(B) the natural numbers ℕ that index the CSR nonzero values". Walking the path, a step that consumes a nonzero accumulates $a_{ij} x_j$; a step that consumes a row end writes the accumulator to $y$ and resets it. Each thread finds its start with the diagonal search and walks a fixed number of steps; "the partial sums from rows that span multiple threads can be aggregated in a subsequent reduce-value-by-key 'fix-up' pass" ([merge-spmv](https://github.com/dumerrill/merge-spmv)).

```cuda
// One thread's walk. row_end[i] = CSR row_ptr[i+1].
// (i, j) = start found by merge_path on row_end vs 0..nnz-1.
float acc = 0.f;
for (int s = 0; s < STEPS; ++s) {
    if (i < num_rows && j >= row_end[i]) {   // reached the end of row i
        y[i] = acc;  acc = 0.f;  ++i;        // flush and move to the next row
    } else {
        acc += val[j] * x[col[j]];           // consume nonzero j
        ++j;
    }
}
carry_row[tid] = i;  carry_val[tid] = acc;   // unfinished row, fixed up later
```

- The `if` is the merge comparison: row end $i$ comes before nonzero $j$ once $j$ has reached it.
- An empty row costs one step and writes 0, so empty rows can't break the balance.
- The last two lines save the open row and its partial; the fix-up pass adds each carry into $y[\text{carry\_row}]$. Production kernels do the walk per tile in shared memory and the carry with a block-wide segmented scan ([[Parallel Reduction and Scan]], [[Segmented Reductions and Sorts on GPUs]]).

*Tiny example* (checked with a script): rows of length 2, 0, 3, 1, so `row_end = [2, 2, 5, 6]` and values $1..6$ (take $x = 1$). Ten path steps, two threads, five each. Thread 0 starts at $(0, 0)$: nz0, nz1, flush row 0 = 3, flush row 1 = 0, nz2, carry row 2 = 3. Thread 1's search on diagonal 5 returns row 2, nonzero 3: nz3, nz4, flush row 2 = 9, nz5, flush row 3 = 6. The fix-up adds the carry: row 2 = 9 + 3 = 12, which is $3 + 4 + 5$.

### Duplicates, Stability and Balanced Path

- **Stable merge** needs one consistent tie rule everywhere (ties to $A$ above). ModernGPU's merge is stable that way: "If !comp(b, a), then a is placed before b in the output" ([ModernGPU](https://moderngpu.github.io/merge.html)). `cub::DeviceMerge` is documented as **unstable**: "any two equivalent values" may be written in any order ([CUB DeviceMerge](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceMerge.html)).
- **Set operations** (intersection, difference) need both members of a matched pair of equal keys in the same thread, and plain Merge Path doesn't guarantee that: it "follows all four 6 keys from A before pursuing any of the 6 keys from B". **Balanced Path** pairs keys by key-rank and "stars" a diagonal that would split a pair, moving one element across; partitions then "deviate from the target grain size by only ±1", at the price of extra search depth ("23 levels of depth" in ModernGPU's example) and the assumption that duplicate runs are short ([ModernGPU sets](https://moderngpu.github.io/sets.html)). These are the kernels behind sort-merge joins and group-bys ([[GPU Databases and Dataframes]], [[Group-By Aggregation Kernels on GPUs]]).

### Relation to Stream-K

Stream-K applies the same thinking to GEMM: linearize all (tile, k-iteration) MAC steps and give every CTA an equal contiguous range, crossing tile boundaries where needed; a tile split across CTAs is combined through a workspace, with "each output tile in C ... written by the CTA that performed that tile's k=0 MAC-loop iteration" ([Stream-K](https://ar5iv.labs.arxiv.org/html/2301.03598)). The mapping is direct:

| Merge-based SpMV | Stream-K GEMM |
|---|---|
| Path step = one nonzero or one row end | Step = one MAC-loop iteration of one tile |
| Equal steps per thread | Equal iterations per CTA |
| Row split across threads | Tile split across CTAs |
| Reduce-by-key fix-up pass | Partial-tile workspace and flag-based fix-up |

The difference is that GEMM tiles are all the same size, so Stream-K needs no search: the split points are arithmetic. Merge Path is what you need when item sizes vary and you only know them through a prefix sum. See [[Persistent Kernels and Stream-K]].

### Using It Today

```cuda
#include <cub/device/device_merge.cuh>
// Two-phase call: first query temp storage, then run.
void*  d_temp = nullptr;  size_t temp_bytes = 0;
cub::DeviceMerge::MergeKeys(d_temp, temp_bytes,
                            d_a, num_a, d_b, num_b, d_out);   // default less-than
cudaMalloc(&d_temp, temp_bytes);
cub::DeviceMerge::MergeKeys(d_temp, temp_bytes,
                            d_a, num_a, d_b, num_b, d_out);
```

- The first call only fills `temp_bytes`; "if `d_temp_storage` is `nullptr`, the required size is written to `temp_storage_bytes`".
- `MergePairs` carries values alongside keys; a custom comparator must be a strict weak ordering. Since CCCL 3.4.0 there are overloads without temp storage that take the stream and memory resource from an environment argument, and "all algorithms in DeviceMerge can be tuned by passing a custom policy selector" ([CUB DeviceMerge](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceMerge.html)).
- On AMD, hipCUB's `DeviceMerge` delegates to rocPRIM's merge ([hipCUB source](https://rocm.docs.amd.com/projects/hipCUB/en/docs-7.14.0/doxygen/html/device__merge_8hpp_source.html)).
- For your own kernels (an SpMV variant, a custom expand), call `cub::MergePath` per tile and per thread as above.

## ***Where It Is Now***
---
*As of December 2026, Merge Path is a stable building block: in CUB for merging, in research and graph libraries for irregular sparse work, and as a design pattern behind Stream-K. What moved is where the merge-path SpMV lives and how much of its setup gets reused across calls.*

- **CUB (CCCL 3.x).** `cub::MergePath` and `cub::DeviceMerge::MergeKeys/MergePairs` (added in 2.7.0, environment overloads in 3.4.0) are the supported merge primitives; merge is unstable and tunable ([CUB DeviceMerge](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceMerge.html)). CCCL 3.0 *removed* `cub::DeviceSpmv`, the merge-based SpMV, with the note "Use cuSPARSE instead" ([CCCL 3.0 migration guide](https://nvidia.github.io/cccl/unstable/cccl/3.0_migration_guide.html)). Code that relied on it now uses cuSPARSE, the original [merge-spmv](https://github.com/dumerrill/merge-spmv) code, or its own merge-path kernel.
- **SpMV research (2026).** MERBIT (Zhang, Yao, Jiang and Zhang, Sun Yat-sen University, arXiv May 2026) keeps merge-path partitioning but precomputes tile and lane descriptors once (1.29× the cost of one SpMV, versus 3.17× for CSR5) and packs each lane's offsets into a 32-bit field, aimed at repeated SpMV such as PageRank. On an RTX 4090 over 50 SuiteSparse matrices it averaged 1.27× (FP32) and 1.25× (FP64) over cuSPARSE COO, but cuSPARSE CSR beat it on high-degree matrices (6 datasets in FP32, 13 in FP64), and the authors say merge-path tiling "primarily pays off by reducing the irregularity-induced overhead" ([arXiv 2605.07391](https://arxiv.org/pdf/2605.07391)).
- **Reusable schedules.** The `loops` abstraction's merge-path SpMV ran within 2.5% (geomean) of CUB's hand-written one in 36 lines ([arXiv 2301.04792](https://arxiv.org/pdf/2301.04792)); Osama's dissertation classes merge path as the work-oriented end of a spectrum running from thread-mapped to binned schedules ([arXiv 2212.08964](https://arxiv.org/pdf/2212.08964)). Graph libraries use it as the LB advance for high-degree frontiers ([[Graph Analytics on GPUs]]).
- **Picking it is still a heuristic.** For SpMM, Yang, Buluç and Owens use merge-based "on datasets whose mean row length is less than 9.35, and row split otherwise", a rule that matched the oracle 99.3% of the time on a K40c ([arXiv 1803.08601](https://arxiv.org/pdf/1803.08601)). Similar thresholds (Gunrock's average degree of 5) are rough guides, not laws.
- **Same pattern elsewhere.** Stream-K and its data-parallel hybrids are CUTLASS schedules for GEMM shapes that don't fill the GPU evenly ([[Persistent Kernels and Stream-K]]); merge-based splits appear in GNN SpMM ([[GNN Message-Passing Kernels]]) and segmented reductions ([[Segmented Reductions and Sorts on GPUs]]).

## ***Trade-offs & Open Problems***
---
*Merge Path buys perfect balance with a search, an extra pass and a fixed summation order tied to tile size. On data that is already regular, those costs are pure overhead.*

| Aspect | Merge Path | Simpler alternative |
|---|---|---|
| Balance | Exact: every thread gets $(U + R)/P$ steps | Row- or warp-per-item: perfect only if items are similar |
| Setup | One global search per tile, scattered loads | None |
| Inner loop | A branch per step (row end or nonzero), so some divergence inside the warp | Straight loop over one row |
| Partials | Carry fix-up pass or block scan | Each item finished by its owner |
| Regular data | Overhead with nothing to fix; loses to CSR row-split on high-degree matrices ([MERBIT](https://arxiv.org/pdf/2605.07391)) | Wins |
| Skewed data | Runtime independent of the skew ([merge-spmv](https://github.com/dumerrill/merge-spmv)) | One long item sets the runtime |

Open problems and sharp edges:

- **When to switch.** No cheap, reliable rule chooses between merge path, binning and row-split per input; thresholds like "mean row length < 9.35" are fitted to one GPU and one library ([[GEMM Autotuning and Kernel Selection]] has the same problem for GEMM).
- **Amortizing the search.** Iterative solvers and PageRank call SpMV with the same matrix hundreds of times; precomputing the partition (MERBIT) or caching it is cheap to do but not offered by mainstream libraries.
- **Reproducibility.** The fix-up makes floating-point summation order depend on tile size and grid; fixed config means run-to-run reproducible, a different GPU or tuning means different bits ([[Reproducible Floating-Point Summation]], [[Deterministic Control Flow from Floating-Point Reductions]], [[Deterministic and Batch-Invariant Kernels]]).
- **Stability vs speed.** CUB's merge is unstable; stable merges and set operations need a fixed tie rule or Balanced Path, which costs extra search depth and assumes short duplicate runs ([ModernGPU sets](https://moderngpu.github.io/sets.html)).
- **Beyond two lists.** Multiway merges and multi-GPU merges need splitters across $k$ lists; the clean single-search property of two-way Merge Path does not carry over directly, and none of the sources above gives a GPU answer ([[Sorting and Hashing on GPUs]] covers the two-way rounds used today).
- **Memory-system cost.** The serial walk is cache- and coalescing-friendly only inside a tile; the global search is latency-bound, and the original paper's segmented, cache-sized windows are one answer for CPUs that GPUs approximate with shared-memory tiles ([arXiv 1406.2628](https://arxiv.org/pdf/1406.2628)).

## ***Resources***
---
*Start with the extended Merge Path paper for the geometry, ModernGPU for the GPU kernel structure, and Merrill and Garland for the jump to sparse work.*

- [Merge Path - A Visually Intuitive Approach to Parallel Merging](https://arxiv.org/pdf/1406.2628): Green, Odeh and Birk, extended version (arXiv 2014) of the IPDPS-workshop paper. Grid, diagonals, proofs, segmented variant, CPU results.
- [Merge Path - Parallel Merging Made Simple](https://birk.net.technion.ac.il/files/2021/01/OdehGreenMwassiShmueliBirk-MergePath-ParallelMergingMadeSimple-IPDPS_Workshops2012.pdf): Odeh, Green, Mwassi, Shmueli and Birk, IPDPS Workshops 2012. The original.
- [GPU Merge Path](https://www.cs.ucdavis.edu/~amenta/f15/GPUmp.pdf): Green, McColl and Bader, ICS 2012. First GPU implementation, two-level partitioning, comparison with Thrust.
- [Perfectly load-balanced, optimal, stable, parallel merge](https://arxiv.org/abs/1303.4312): Siebert and Träff, 2013. Co-ranking.
- [ModernGPU: merge](https://moderngpu.github.io/merge.html), [load-balancing search](https://moderngpu.github.io/loadbalance.html), [set operations and Balanced Path](https://moderngpu.github.io/sets.html): Sean Baxter's practitioner write-ups and code.
- [merge-spmv](https://github.com/dumerrill/merge-spmv): Merrill and Garland, "Merge-based Parallel Sparse Matrix-Vector Multiplication", SC16. Code and README results.
- [CUB DeviceMerge](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceMerge.html) and [cub::MergePath](https://nvidia.github.io/cccl/unstable/cub/api/namespacecub_1a1b6e2aaf857cfd72861cf2499bf9acb3.html): current API.
- [CCCL 2.x to 3.0 migration guide](https://nvidia.github.io/cccl/unstable/cccl/3.0_migration_guide.html): removal of `cub::DeviceSpmv`.
- [Design Principles for Sparse Matrix Multiplication on the GPU](https://arxiv.org/pdf/1803.08601): Yang, Buluç and Owens, Euro-Par 2018. Merge-based vs row-split SpMM.
- [A Programming Model for GPU Load Balancing](https://arxiv.org/pdf/2301.04792) (Osama, Porumbescu, Owens, PPoPP 2023) and [GPU Load Balancing](https://arxiv.org/pdf/2212.08964) (Osama, dissertation 2022).
- [MERBIT](https://arxiv.org/pdf/2605.07391): Zhang et al., arXiv 2026. Precomputed merge-path SpMV for iterative workloads.
- [MergePath-SpMM](https://experts.umn.edu/en/publications/mergepath-spmm-parallel-sparse-matrix-matrix-algorithm-for-graph-/): Shan et al., ISPASS 2023. Merge-path SpMM for GNNs.
- [Stream-K](https://ar5iv.labs.arxiv.org/html/2301.03598): Osama et al., PPoPP 2023. The same split for GEMM.

## ***Related Notes***
---
*Merge Path sits between sorting, sparse kernels and load balancing; these notes cover each neighbour.*

- [[Sorting and Hashing on GPUs]] — Merge sort rounds that use Merge Path, and radix sort for comparison.
- [[Segmented Reductions and Sorts on GPUs]] — Merge path and carry fix-up for segmented reduce, against binning.
- [[Work Stealing and Dynamic Load Balancing]] — Merge path as the static end of load balancing.
- [[Persistent Kernels and Stream-K]] — The same equal-work split with fix-up, for GEMM.
- [[Sparse Linear Algebra on GPUs]] — Merge-based CSR SpMV and its alternatives.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — Row-length imbalance in sparse products.
- [[Graph Analytics on GPUs]] — LB advance, the load-balancing search in graph traversal.
- [[GNN Message-Passing Kernels]] — Nonzero splitting for GNN aggregation.
- [[GPU Databases and Dataframes]] — Sort-merge joins built on Merge Path.
- [[Group-By Aggregation Kernels on GPUs]] — Sort-then-segmented-reduce aggregation.
- [[Register Sorting Networks and Small Sorts]] — In-register sorts for the tiles that merge rounds start from.
- [[Parallel Reduction and Scan]] — The prefix sum behind load-balancing search and the carry scan.
- [[Shared Memory and Bank Conflicts]] — Where the per-thread search and tile staging live.
- [[Memory Coalescing]] — Why tiles are loaded and stored through shared memory.
- [[Warp Divergence and Warp-Level Primitives]] — The per-step branch and warp-level carry scans.
- [[Reproducible Floating-Point Summation]] — Why fix-up order matters for floating-point results.
- [[Roofline Model and Arithmetic Intensity]] — Merge is bandwidth-bound; the bound used above.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Merging a few changed keys back into last step's sorted array.
