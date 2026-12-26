---
tags:
  - gpu-programming
  - kernels
  - recursion
  - adaptive-algorithms
  - trees
  - quicksort
  - octree
  - adaptive-mesh-refinement
  - irregular-workloads
status: complete
sources:
  - https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf
  - https://www.doi.org/10.1007/978-3-540-87744-8_21
  - https://research.chalmers.se/en/publication/96344
  - https://turing.une.edu.au/~cosc330/lectures/cuda_samples_old/samples/0_Simple/cdpSimpleQuicksort/cdpSimpleQuicksort.cu
  - https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html
  - https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees
  - https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/
  - https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu
  - https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf
  - https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf
  - https://engineering.purdue.edu/~milind/docs/sc13.pdf
  - https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf
  - https://arxiv.org/pdf/2104.06494
  - https://arxiv.org/pdf/2009.12009
  - https://arxiv.org/pdf/2202.12309
  - https://ar5iv.labs.arxiv.org/html/2202.12309
  - https://arxiv.org/html/2509.19701v1
  - https://arxiv.org/pdf/2607.20704
  - https://arxiv.org/pdf/2605.26388
  - https://arxiv.org/html/2308.08085v3
  - https://arxiv.org/abs/2604.05982
  - https://arxiv.org/abs/2612.09389
  - https://arxivlens.com/explained/andes-efficient-dynamic-tasking-on-gpus-8355-3885747
  - https://rocm.docs.amd.com/projects/HIP/en/docs-7.2.2/how-to/hip_runtime_api/call_stack.html
  - https://forums.developer.nvidia.com/t/maximum-stack-size/286444
  - https://docs.nvidia.com/cuda/archive/11.8.0/cuda-runtime-api/group__CUDART__DEVICE.html
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Recursion Meets SIMT|Recursion Meets SIMT]]
- [[#Foundations|Foundations]]
    - [[#Depth-First vs Breadth-First|Depth-First vs Breadth-First]]
    - [[#Where a Recursion's State Lives|Where a Recursion's State Lives]]
    - [[#The Six Ways to Run Recursion on a GPU|The Six Ways to Run Recursion on a GPU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Native Recursion and the Call Stack|Native Recursion and the Call Stack]]
    - [[#Explicit Stacks - Per Thread and Per Warp|Explicit Stacks - Per Thread and Per Warp]]
    - [[#Level-Synchronous Breadth-First - Flag, Scan, Split|Level-Synchronous Breadth-First - Flag, Scan, Split]]
    - [[#Case Study - GPU Quicksort|Case Study - GPU Quicksort]]
    - [[#Case Study - Building Trees Without Recursion|Case Study - Building Trees Without Recursion]]
    - [[#Case Study - Adaptive Integration|Case Study - Adaptive Integration]]
    - [[#Case Study - Adaptive Mesh Refinement|Case Study - Adaptive Mesh Refinement]]
    - [[#Choosing a Strategy|Choosing a Strategy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Recursive and adaptive algorithms create their work as they run, which clashes with a GPU's fixed grids and lockstep warps. The fast GPU versions almost never recurse the way the textbook does: they keep an explicit stack, expand the recursion tree one level at a time with prefix sums, or reformulate the problem so every node can be built at once.*

- **The clash:** recursion is depth-first, data-dependent and uneven. A GPU wants thousands of similar items at once, coalesced memory and warps that take the same branch ([[Warp Divergence and Warp-Level Primitives]]).
- **Six ways to run it:** (1) native recursive `__device__` calls on a per-thread call stack, (2) an explicit stack per thread or per warp, (3) level-synchronous breadth-first expansion with flag, scan and compact ([[Parallel Reduction and Scan]]), (4) child grids with [[CUDA Dynamic Parallelism and Device Graph Launch|dynamic parallelism]], (5) a persistent kernel with task queues or fork-join ([[GPU-Resident Task Schedulers]]), (6) a non-recursive reformulation, like Karras's radix tree where all $N-1$ internal nodes are built in parallel.
- **What the record shows:** Karras's iterative BVH traversal ran in 0.91 ms against 3.8 ms for the recursive one, and his fully parallel tree build was 50× faster than a level-by-level one ([NVIDIA blog, Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/); [Part III](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu)). Burtscher and Pingali's Barnes-Hut replaced recursion with a warp-shared stack and was 74× faster than a serial CPU ([GPU Computing Gems, 2011](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf)).
- **Adaptive refinement:** adaptive integration (PAGANI) and adaptive mesh refinement (AMReX, Parthenon, RAMSES-GPU) expand all active regions breadth-first each step, prune finished ones, and batch many small blocks into one kernel to dodge launch overhead.
- **Where it is now (Dec 2026):** AMR codes are moving the mesh bookkeeping onto the GPU itself (RAMSES-GPU, MARUT), because studies show CPU-side bookkeeping can dominate GPU AMR runs; general GPU fork-join runtimes (GTaP, Andes) are the new research front for truly recursive code; dynamic parallelism stays niche.

## ***The Problem***
---
*A kernel's shape is fixed at launch, but a recursive algorithm only learns how much work it has as it goes, and different branches get very different amounts. Mapping that onto warps of 32 lanes that should do the same thing at the same time is the whole difficulty.*

Many important algorithms are recursive or adaptive:

| Algorithm | What recursion or adaptivity looks like | Why it matters on GPUs |
|---|---|---|
| Quicksort | Partition, then sort each side | Classic divide and conquer; sides have random sizes |
| Quadtree, octree, k-d tree, BVH build | Split space or objects until leaves are small | Collision detection, ray tracing, N-body, nearest neighbours |
| Tree traversal | Visit a node, recurse into children that pass a test | Each query visits a different subset |
| Barnes-Hut N-body | Treat far groups as one mass, recurse into near ones | $O(n \log n)$ instead of $O(n^2)$ |
| Adaptive integration | Split regions whose error estimate is too large | Error lives in small parts of the domain |
| Adaptive mesh refinement (AMR) | Refine the grid only where the solution is steep | Orders of magnitude fewer cells than a uniform grid |

### Recursion Meets SIMT

Three properties make recursion awkward on a GPU:

1. **Unknown work.** A kernel's grid is set by the host before it runs. A recursion discovers its subproblems while running, so either the host is asked again, the kernel launches more work itself, or the kernel carries its own scheduler ([[CUDA Dynamic Parallelism and Device Graph Launch]] covers the trade).
2. **Divergence.** Threads in a warp share an instruction stream. If one thread recurses ten levels and its neighbours stop at two, the warp pays for ten, and each branch point splits the warp further ([[Warp Divergence and Warp-Level Primitives]]).
3. **Uneven, small pieces.** The bottom of a recursion tree is many tiny subproblems; the top is one huge one. Neither fits "thousands of similar items". Karras's example: a top-down tree build starts at "0.006% occupancy" because only one thread has work at the root ([NVIDIA blog, Part III](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu)).

The lesson that repeats through this note, in Karras's words from the traversal post: parallel performance depends more on whether work diverges than on how much work is done ([NVIDIA blog, Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).

## ***Foundations***
---
*Every GPU recursion strategy is a choice of traversal order (depth-first or breadth-first) and of where the pending work lives (call stack, explicit stack, a global frontier array, the launch queue, or a task queue). Those two choices decide memory use, divergence and how much parallelism exists at each moment.*

### Depth-First vs Breadth-First

A recursion tree can be walked in two orders, and they have opposite GPU properties:

| | Depth-first (stack) | Breadth-first (frontier, one level at a time) |
|---|---|---|
| Pending work held in | A stack, one per thread or warp | A global array of all nodes at the current level |
| Memory | $O(\text{depth})$ per worker | $O(\text{width of the widest level})$ in total |
| Parallelism | One worker per independent query or subtree | Every node of a level at once |
| Synchronization | None between workers | A grid-wide step between levels (a new launch, or a grid sync) |
| Early levels | Fine if there are many independent queries | Starved: the first level has one node |
| Fits | Many independent traversals (rays, queries, bodies) | One big recursion (one sort, one tree build, one integral) |

The practical rule: **many independent recursions** (a million rays each walking a tree) map one per thread or warp with a depth-first stack; **one big recursion** (one array to sort, one domain to refine) is expanded breadth-first until there are enough pieces, then each piece goes depth-first to a block. GPU-Quicksort does exactly this switch ([Cederman and Tsigas](https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf)).

### Where a Recursion's State Lives

| Holder | Lives in | Who manages it | Cost |
|---|---|---|---|
| Call stack (native recursion) | Per-thread local memory, cached in L1/L2 | Compiler and driver | Device-wide stack reservation; frames spill registers ([[Register Pressure and Spilling]]) |
| Explicit stack array | Registers if small and indexed statically, otherwise local or shared memory | Programmer | Bounded size chosen in code |
| Warp-shared stack | Shared memory, one per warp | Programmer; one lane pushes and pops | 32× fewer stacks and node loads ([Burtscher and Pingali](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf)) |
| Frontier arrays | Global memory, double-buffered | Programmer plus scan and compaction | Must fit the widest level |
| Pending child grids | The device runtime's launch pool | CUDA runtime | Microseconds per launch, 2048 pending slots by default ([[CUDA Dynamic Parallelism and Device Graph Launch]]) |
| Task queue or deques | Global memory, preallocated | A persistent scheduler | Atomics, termination detection, forward-progress care ([[Forward Progress and Inter-Block Synchronization]]) |

### The Six Ways to Run Recursion on a GPU

```mermaid
flowchart TD
    A[Recursive or adaptive algorithm] --> B{Many independent<br/>recursions?}
    B -- yes, e.g. rays, queries, bodies --> C[One thread or warp each<br/>explicit stack<br/>sort inputs for coherence]
    B -- no, one big recursion --> D{Can the tree be<br/>computed directly?}
    D -- yes, e.g. sorted Morton codes --> E[Non-recursive reformulation<br/>all nodes in parallel]
    D -- no --> F{Work per level<br/>predictable?}
    F -- yes --> G[Level-synchronous BFS<br/>flag, scan, split per level]
    F -- no, very skewed --> H{Need it simple<br/>and NVIDIA-only?}
    H -- yes --> I[Dynamic parallelism<br/>child grids, with thresholds]
    H -- no --> J[Persistent kernel<br/>task queue or fork-join runtime]
    G --> K[Switch to per-block<br/>depth-first when pieces are small]
```

1. **Native recursion.** Write the textbook recursive `__device__` function. It works, but each thread carries its own call stack and the warp diverges freely.
2. **Explicit stack.** Turn recursion into a loop that pushes and pops node ids. Same order, but you control the stack's size and location, and every thread runs the same loop body.
3. **Level-synchronous breadth-first.** Process every node of the current level in parallel, decide which split, use a prefix sum to place the children, launch again for the next level.
4. **Child grids.** Let a thread launch a grid for its subproblem ([[CUDA Dynamic Parallelism and Device Graph Launch]]).
5. **Persistent scheduler.** One long-running kernel pulls tasks from queues; tasks can push new tasks ([[Work Stealing and Dynamic Load Balancing]], [[GPU-Resident Task Schedulers]]).
6. **Reformulation.** Find a definition of the result that does not need recursion at all, like a radix tree defined by sorted keys ([Karras, HPG 2012](https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees)).

## ***How We Got Here***
---
*The first GPU recursive algorithms (2008-2011) already used today's recipes: hybrid breadth-then-depth quicksort, explicit stacks, persistent threads and warp-shared traversal. 2012 brought both dynamic parallelism and the fully parallel tree build that made it unnecessary for trees. Since then, adaptive algorithms have scaled to supercomputers and moved their bookkeeping onto the GPU.*

```mermaid
timeline
    title Recursive and adaptive algorithms on GPUs
    2008 : GPU-Quicksort, two phases with explicit stacks
    2009 : Aila and Laine persistent-thread ray traversal
    2011 : Burtscher and Pingali Barnes-Hut, warp-shared stacks
    2012 : Kepler dynamic parallelism, cdpQuadtree sample : Karras fully parallel radix trees
    2013 : Autoropes, compiler turns recursive traversals into stack loops
    2016 : KLAP aggregates child launches
    2020-2022 : AMReX and Parthenon run AMR at scale on GPUs : PAGANI adaptive integration
    2025-2026 : Parthenon-VIBE finds CPU bookkeeping dominating : RAMSES-GPU and MARUT move AMR onto the GPU : GTaP and Andes GPU tasking
```

- **2008, GPU-Quicksort.** Cederman and Tsigas (Chalmers) split quicksort into two phases: many thread blocks cooperate on each large sequence until there are enough subsequences, then each block sorts its own sequence alone with an explicit stack. Write positions come from prefix sums in shared memory, and an auxiliary buffer replaces in-place swaps so reads and writes coalesce. It was up to 8× faster than the CPU STL introsort on an 8800 GTX and "the best performance or among the best" against the GPU sorts of the time ([technical report](https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf); [ESA 2008](https://www.doi.org/10.1007/978-3-540-87744-8_21); journal version [ACM JEA](https://research.chalmers.se/en/publication/96344)).
- **2009, persistent threads.** Aila and Laine kept a per-ray stack in local memory and found that hardware work distribution, not memory bandwidth, was the bottleneck for uneven traversals. Persistent threads fetching rays from an atomic pool in batches of 96 made packet traversal 1.5-2.2× faster, within 10-20% of their simulated upper bound ([HPG 2009](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf); [[Persistent Kernels and Stream-K]]).
- **2011, Barnes-Hut.** Burtscher and Pingali built the octree with atomic locks on child pointers and traversed it with an explicit stack controlled by one thread per warp, after sorting bodies so warps traverse similar paths. 5 million bodies took 5.2 s per step on a Quadro FX 5800, "74 times faster" than an optimized serial Xeon code ([GPU Computing Gems Emerald Edition](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf)).
- **2012, two answers.** Kepler shipped dynamic parallelism, with `cdpSimpleQuicksort`, `cdpAdvancedQuicksort` and `cdpQuadtree` as its showcase samples ([CUDA Samples](https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html)). The same year Karras showed that BVHs, octrees and k-d trees over sorted Morton codes can be built with all nodes in parallel, no recursion at all ([HPG 2012](https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees)).
- **2013, compilers.** Goldfarb, Jo and Kulkarni's *autoropes* turned recursive tree traversals into stack-based loops automatically, plus lockstep warp traversal for sorted inputs, reaching up to 38× over 32-thread CPU versions ([SC13](https://engineering.purdue.edu/~milind/docs/sc13.pdf)).
- **2016, fixing child grids.** KLAP aggregated many small child launches into one; its quadtree benchmark is the one the paper calls recursive ([MICRO 2016](https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf)).
- **2020-2022, AMR at scale.** AMReX ported its block-structured AMR framework to GPUs with one `ParallelFor` source for CUDA, HIP and SYCL ([Zhang et al.](https://arxiv.org/pdf/2009.12009)); Parthenon packed many mesh blocks into each kernel and later ran at 92% parallel efficiency from 1 to 9,216 Frontier nodes ([Grete et al.](https://arxiv.org/pdf/2202.12309)); PAGANI made adaptive multidimensional integration breadth-first ([SC 2021](https://arxiv.org/pdf/2104.06494)).
- **2025-2026, the bookkeeping moves.** Parthenon-VIBE measured CPU-side serial AMR work swamping GPU kernel time in small-block runs ([arXiv 2509.19701](https://arxiv.org/html/2509.19701v1)); RAMSES-GPU and MARUT moved refinement itself into GPU kernels ([RAMSES-GPU](https://arxiv.org/pdf/2607.20704); [MARUT](https://arxiv.org/pdf/2605.26388)); GTaP and Andes brought general fork-join and dynamic tasking into persistent GPU kernels ([GTaP](https://arxiv.org/abs/2604.05982); [Andes](https://arxiv.org/abs/2612.09389)).

## ***How It Works***
---
*Four techniques carry nearly all practical GPU recursion: explicit stacks for many independent traversals, flag-scan-split loops for one big expansion, hybrids that switch from breadth-first to per-block depth-first, and reformulations that skip recursion. The case studies show each one in a real algorithm.*

### Native Recursion and the Call Stack

CUDA and HIP both accept recursive `__device__` functions ([HIP call stack docs](https://rocm.docs.amd.com/projects/HIP/en/docs-7.2.2/how-to/hip_runtime_api/call_stack.html); Karras's recursive BVH traversal is a plain `__device__` function, [Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)):

```cuda
__device__ int countNodes(const Node* nodes, int i) {
    if (i < 0) return 0;                       // empty child
    return 1 + countNodes(nodes, nodes[i].left)
             + countNodes(nodes, nodes[i].right);
}
```

- **Line 1:** an ordinary device function; nothing marks it as special.
- **Line 2:** the base case, reached at a missing child.
- **Lines 3-4:** two recursive calls. Because the function calls itself, the compiler cannot inline it, so every call pushes a real stack frame (return address, saved registers, locals) into the thread's **local memory**, which lives in device memory and is cached in L1 and L2.

The stack is sized per thread by `cudaLimitStackSize` ("the stack size in bytes of each GPU thread", [CUDA Runtime API](https://docs.nvidia.com/cuda/archive/11.8.0/cuda-runtime-api/group__CUDART__DEVICE.html)) or `hipLimitStackSize` on AMD. Overflow is a kernel failure: "If a thread or warp exceeds its stack size, a stack overflow occurs, causing kernel failure" ([HIP docs](https://rocm.docs.amd.com/projects/HIP/en/docs-7.2.2/how-to/hip_runtime_api/call_stack.html)).

**Why the limit is small.** The driver reserves stack for every thread the GPU could hold, not just the ones your kernel launches. Posters on NVIDIA's forums give the reservation as

$$
M_{\text{stack}} = N_{\text{SM}} \times T_{\text{max per SM}} \times S_{\text{per thread}}
$$

and a reply in the same thread confirmed it does not depend on the launch configuration ([NVIDIA forums](https://forums.developer.nvidia.com/t/maximum-stack-size/286444)). AMD's HIP docs do the same arithmetic for an MI300X: "304 · 2048 · 1024 bytes = 608 MiB for the call stack by default", which implies 1 KiB per thread, the default users also report on CUDA.

**In plain words:** every possible resident thread gets the full stack, so stack size multiplies by hundreds of thousands.

**Worked example (H100 SXM: 132 SMs, 2,048 threads per SM).**

$$
132 \times 2048 \times 1024\ \text{B} = 276{,}824{,}064\ \text{B} \approx 264\ \text{MiB}
$$

Raise the limit to 64 KiB per thread for a deep recursion and the reservation becomes $132 \times 2048 \times 65{,}536\ \text{B} \approx 16.5\ \text{GiB}$, a fifth of an 80 GB card, before a single byte of data. That is why native recursion is fine for shallow, bounded depth and wrong for anything else.

Native recursion also leaves divergence unmanaged: each thread decides independently where to go, so a warp drifts apart. Karras measured the cost: recursive BVH traversal took 3.8 ms, an explicit-stack loop 0.91 ms, for 12,486 objects on a GTX 690 ([Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).

### Explicit Stacks - Per Thread and Per Warp

The standard rewrite keeps the depth-first order but makes the stack an array you own:

```cuda
__device__ int queryTree(const Node* nodes, float3 p, float r, int* out) {
    int stack[32];                    // enough for trees up to depth 31
    int sp = 0, n = 0;
    stack[sp++] = 0;                  // push the root
    while (sp > 0) {
        const Node nd = nodes[stack[--sp]];         // pop
        if (!overlaps(nd.box, p, r)) continue;     // prune this subtree
        if (nd.leaf) { out[n++] = nd.item; continue; }
        stack[sp++] = nd.right;       // push right first...
        stack[sp++] = nd.left;        // ...so left is popped next
    }
    return n;
}
```

- **Line 2:** a fixed-size array. Pushing both children per pop keeps at most depth + 1 entries, so 32 entries cover depth 31. Because `sp` varies, the compiler places this array in local memory, not registers ([[Register Pressure and Spilling]]).
- **Line 4:** start with the root.
- **Lines 5-6:** one loop for the whole traversal. Every thread in the warp runs the same loop body each iteration, even when they are at different nodes, which keeps them in step far better than recursive calls do.
- **Line 7:** the test that makes it adaptive: skip a whole subtree when it cannot matter.
- **Line 8:** leaves produce results.
- **Lines 9-10:** recursion becomes two pushes. Pushing in reverse keeps the original visiting order.

Autoropes is this same transformation done by a compiler, with the extra rule that children are pushed in reverse and early returns become `continue` ([Goldfarb et al., SC13](https://engineering.purdue.edu/~milind/docs/sc13.pdf)).

**Per-warp stacks.** When nearby threads walk similar paths, a warp can share one stack:

| Technique | How | Measured effect |
|---|---|---|
| Warp-shared stack | One lane per warp pushes and pops; the stack lives in shared memory | Small enough for shared memory ([Burtscher and Pingali](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf)) |
| Warp-wide vote | Descend unless *all* lanes can stop (`__all_sync`) | The warp traverses the union of its threads' paths |
| One load per node | One lane reads a node and shares it | Main memory accesses fall "by a factor of 32" |
| Sort inputs first | Order bodies or queries so warp neighbours are spatially close | Sorting "accelerates kernel 5 by an order of magnitude" |
| Lockstep with masks | Lanes that would stop are masked, not removed (autoropes) | Wins on sorted inputs even though it visits more nodes |

The trade is **work expansion**: each lane visits nodes it alone would have skipped. On sorted inputs it is small (autoropes measured an average of 1.33 for sorted Barnes-Hut on Plummer), on unsorted ones it can explode (1,479 for unsorted k-nearest-neighbour on one input) ([SC13](https://engineering.purdue.edu/~milind/docs/sc13.pdf)). Sorting the queries is therefore part of the algorithm, not an optimisation ([[Sorting and Hashing on GPUs]]).

**No stack at all.** If every query visits children in the same fixed order, the next node after a subtree can be stored in the tree itself, as a rope or escape link. The walk then carries one integer. This suits overlap queries; nearest and first-hit queries still want a stack, because they gain from visiting the near child first ([[Escape Links and Ropes - Stackless Tree Layouts]]).

### Level-Synchronous Breadth-First - Flag, Scan, Split

For one big recursion, process a whole level at a time:

```cuda
while (numActive > 0) {
    evaluate<<<blocks(numActive), 256>>>(cur, numActive, flags);
    cub::DeviceScan::ExclusiveSum(tmp, tmpBytes, flags, offsets, numActive);
    split<<<blocks(numActive), 256>>>(cur, flags, offsets, next, numActive);
    numActive = readLastOffsetPlusFlag(offsets, flags, numActive) * 2;
    std::swap(cur, next);
}
```

- **Line 1:** the host loop runs once per level of the recursion tree.
- **Line 2:** one thread (or warp) per active item decides whether to split it, writing `flags[i] = 1` or `0`. This is where adaptivity lives: an error estimate, a size threshold, a refinement criterion.
- **Line 3:** an exclusive prefix sum turns flags into output positions: item $i$'s children go to slots `2*offsets[i]` and `2*offsets[i]+1` ([[Parallel Reduction and Scan]]).
- **Line 4:** write the children into the next level's array; finished items are dropped or written to a results list (stream compaction).
- **Line 5:** the next level's size. Reading it on the host costs a device-to-host copy and a sync per level; a CUDA Graph with a conditional WHILE node or a device-launched tail graph removes that round trip ([[GPU-Resident Control Loops]], [[CUDA Graphs]]).
- **Line 6:** double buffering: the two arrays swap roles.

Every step is a regular, coalesced, data-parallel kernel, which is why this pattern dominates in practice. Its weaknesses are the first few levels (too little work), the per-level launch and sync, and memory: the frontier must hold the widest level.

**Worked example: why pruning is mandatory (illustrative numbers).** Start an 8-dimensional adaptive integration with $R_0 = 4{,}096$ regions, each stored as 16 doubles of bounds plus an estimate and an error, 144 bytes. If every region split every iteration,

$$
R_k = R_0 \cdot 2^k, \qquad R_{20} = 4096 \cdot 2^{20} \approx 4.29 \times 10^9\ \text{regions} \approx 618\ \text{GB}
$$

far beyond any GPU's memory after 20 levels. Breadth-first adaptive codes therefore delete finished regions every iteration and, when memory still runs short, raise the bar for what counts as finished. PAGANI does both ([PAGANI](https://arxiv.org/pdf/2104.06494); see the case study below).

### Case Study - GPU Quicksort

Quicksort is the standard example, and three GPU designs show three strategies:

| Design | Strategy | Notes |
|---|---|---|
| `cdpSimpleQuicksort` (CUDA sample) | One thread partitions; each side is a `<<<1, 1>>>` child grid in its own non-blocking stream | Falls back to selection sort below 32 elements or at depth 16 (`MAX_DEPTH 16`, `INSERTION_SORT 32`). A teaching sample, not a fast sort ([sample source](https://turing.une.edu.au/~cosc330/lectures/cuda_samples_old/samples/0_Simple/cdpSimpleQuicksort/cdpSimpleQuicksort.cu)) |
| GPU-Quicksort (Cederman and Tsigas) | Breadth-first phase across blocks, then per-block depth-first with an explicit stack | Recurses "on the smallest subsequence" first so the stack stays at most $\log_2 n$ deep; bitonic sort under 1,024 elements on the 8800 GTX ([report](https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf)) |
| Radix and merge sorts | Not recursive at all | What libraries actually ship ([[Sorting and Hashing on GPUs]]) |

GPU-Quicksort's partition step is the flag-scan-scatter pattern inside a block: each thread counts its elements below and above the pivot, a shared-memory prefix sum gives each thread its write offset, and elements are scattered into the auxiliary buffer, which then swaps with the primary one. Each partition pass reads the data twice, once to count and once to scatter ([Cederman and Tsigas](https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf)).

**Worked example: the stack bound.** Sorting $n = 2^{28}$ keys (268 million), always pushing the larger side and continuing with the smaller keeps the stack at most $\log_2 n = 28$ entries. Each entry is a (start, end) pair of 32-bit ints, 8 bytes, so a block's stack needs at most $28 \times 8 = 224$ bytes of shared memory. Recursing on the larger side first instead allows a stack as deep as $n$ in the worst case.

### Case Study - Building Trees Without Recursion

The textbook octree or BVH build is recursive: split the root's objects, recurse on each half. On a GPU, the winning approach removed the recursion entirely ([Karras, HPG 2012](https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees); walkthrough in [Part III](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu)):

```mermaid
flowchart LR
    A[Object centroids] --> B[Morton codes<br/>10 bits per axis, 30 bits]
    B --> C[Radix sort the codes]
    C --> D[Build all N-1 internal nodes<br/>in parallel: range and split<br/>from common-prefix length]
    D --> E[Bounding boxes bottom-up<br/>atomic flag per node:<br/>second arriving thread continues]
    E --> F[Traverse with explicit stacks]
```

- **Morton codes** interleave the bits of quantized x, y and z, so sorting them orders objects along a Z-order curve.
- **The key insight:** in a binary radix tree over sorted keys, each internal node's key range and split point are fully determined by the keys themselves. Node $i$ finds its range with two binary searches and its split where the highest differing bit changes, using `__clz` on `firstCode ^ lastCode`. No node depends on its parent, so all $N-1$ nodes are built at once.
- **Bottom-up boxes:** threads start at leaves and walk up; an atomic flag per node stops the first thread to arrive, so the second, which knows both children are done, continues.

Karras's timings for 12,486 objects on a GTX 690: Morton codes 0.02 ms, radix sort 0.18 ms, hierarchy 0.02 ms, boxes 0.06 ms. The level-by-level top-down build took 1.04 ms against 0.02 ms for the parallel hierarchy step, "a 50x improvement", at about 75% occupancy instead of starting at 0.006% ([Part III](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu)).

Burtscher and Pingali's Barnes-Hut octree took the other route, concurrent insertion: each thread walks from the root and locks a child pointer with an atomic compare-and-swap (writing a placeholder), retries on failure, and uses a memory fence before publishing a new cell ([GPU Computing Gems](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf); [[CUDA Memory Model and Atomics]]). It is iterative rather than recursive, but contended; the parallel radix-tree route has no locks.

### Case Study - Adaptive Integration

PAGANI (Sakiotis et al., SC 2021) is a clean example of breadth-first adaptivity ([arXiv 2104.06494](https://arxiv.org/pdf/2104.06494)):

1. Evaluate every active region in parallel, with a one-to-one mapping of processors to regions in each iteration, producing an estimate, an error and the axis to split.
2. Classify regions: those with small enough relative error are finished; their contributions are added and they are removed from memory.
3. If memory is about to run out, or the integral has converged but the error is still too high, search for an error threshold that discards at least half the regions without exceeding the remaining error budget.
4. Split every remaining region in two along its chosen axis, roughly doubling the list.
5. Repeat until the global error target is met, or return the best estimate flagged as not converged when memory is exhausted.

Compared with sequential Cuhre, which refines only the single worst region per iteration, PAGANI expands the whole width of the tree each step and checks global accuracy every iteration. On a V100 against a Xeon Gold 6130 it was "as little as 15 times faster" at 3-6 digits of precision, with speedups "in the order of thousands" at higher precision; for simple or low-dimensional integrands the GPU overhead can outweigh the gain ([PAGANI](https://arxiv.org/pdf/2104.06494)). [[Quasi-Monte Carlo on GPUs]] covers the non-adaptive alternative, and [[VEGAS and Adaptive Monte Carlo Integration on GPUs]] the adaptive Monte Carlo one.

### Case Study - Adaptive Mesh Refinement

AMR puts fine cells only where the solution needs them. Three families exist, and they map to GPUs differently:

| Family | Mesh structure | GPU work unit | Examples |
|---|---|---|---|
| Block-structured (patch-based) | Nested rectangular boxes per level | One box or a pack of boxes per kernel | AMReX ([Zhang et al.](https://arxiv.org/pdf/2009.12009)) |
| Block-based octree | Equal-sized mesh blocks at the leaves of an octree | A *MeshBlockPack* of many blocks per kernel | Parthenon, AthenaK ([Grete et al.](https://arxiv.org/pdf/2202.12309)) |
| Cell-based octree ("oct" per cell) | Each refined cell splits into $2^3$ children | Octs in flat arrays, found by hashing | RAMSES-GPU ([arXiv 2607.20704](https://arxiv.org/pdf/2607.20704)) |
| Forest of octrees | Many octrees, one per coarse element | Elements in flat GPU arrays | MARUT on p4est ([arXiv 2605.26388](https://arxiv.org/pdf/2605.26388)); GPU-native LBM AMR ([Jaber et al.](https://arxiv.org/html/2308.08085v3)) |

Two problems dominate GPU AMR:

- **Many small kernels.** A mesh block is small (for example $16^3$ cells), and naive code launches one kernel per block per operation. Parthenon reports that with 4,096 blocks on Summit, the kernel launch overhead "(≈5-7 μs on Summit)" was "longer than the kernel runtime itself", making the run about 82× slower than a single-block mesh. Filling all ghost-cell buffers in one kernel cut that to about 13×, and also handling all mesh blocks in one kernel to about 3.5×, "on par with the CPU result" ([Parthenon, Sec. 5.1](https://ar5iv.labs.arxiv.org/html/2202.12309)). AMReX likewise fuses its many small ghost-cell copy kernels into one ([Zhang et al.](https://arxiv.org/pdf/2009.12009)). This is [[Kernel Fusion]] applied to irregular work.
- **Tree bookkeeping.** Flagging, regridding, neighbour finding and buffer setup are tree operations that classic codes run on the CPU. RAMSES-GPU replaced its pointer-based tree with octs in a contiguous array, a GPU hash table (FNV-64, linear probing) mapping (i, j, k, level) to array slots, a prefix-sum bucket sort by level and a CUB radix sort along a Hilbert curve within each level. On an H200 its Sedov AMR run took 416 s against 4,994 s for the CPU run in the same table, about 12×, with the flag step 101× faster but refinement only 3.7× faster; the authors estimate AMR itself costs about a factor of 2 over a uniform grid ([RAMSES-GPU](https://arxiv.org/pdf/2607.20704)).

Note that AMR's time-stepping is itself recursive (each finer level takes several smaller steps per coarse step), which RAMSES-GPU's particle pusher still follows ([RAMSES-GPU](https://arxiv.org/pdf/2607.20704)).

### Choosing a Strategy

| Situation | Use | Why |
|---|---|---|
| Millions of independent queries on one tree | Thread or warp per query, explicit stack, sorted queries | Coherent loops, bounded memory |
| One tree to build from points | Morton sort plus parallel radix tree | No recursion, full occupancy |
| One big divide-and-conquer (sort, partition) | Breadth-first across blocks, then per-block stacks; or a non-recursive algorithm | Enough parallelism at every stage |
| Adaptive refinement of a domain | Level-synchronous flag-scan-split, with pruning | Regular kernels, global accuracy checks |
| Grids of small blocks (AMR) | Pack many blocks per kernel; keep tree on GPU | Launch overhead and host round trips dominate otherwise |
| Rare, large, data-sized subproblems | Child grids with a size threshold | Simple code; only pays above a few hundred items ([[CUDA Dynamic Parallelism and Device Graph Launch]]) |
| Truly irregular fork-join (search, branch and bound) | Persistent kernel with task queues | Dynamic balance without launches ([[GPU-Resident Task Schedulers]]) |
| Shallow, bounded recursion | Native recursion | Simplest; check the stack frame size |

## ***Where It Is Now***
---
*As of December 2026, production GPU code mostly avoids literal recursion. The live work is in keeping adaptive mesh bookkeeping on the GPU, and in general-purpose tasking runtimes that let recursive programs run inside one persistent kernel.*

- **AMR bookkeeping is the bottleneck, and it is moving to the GPU.** A University of Michigan and Los Alamos characterization of Parthenon-VIBE found that in a 1-GPU, 1-rank run with 8³ blocks and 3 levels, the serial CPU part took 2,659 of 2,782 seconds while GPU kernels took 122; GPU time rose 2.1× at two AMR levels and 6.0× at three while CPU time stayed nearly flat; and shrinking blocks from 32³ to 8³ made one GPU run 31× slower (97.6 s to 3,023 s) ([arXiv 2509.19701, Sep 2025](https://arxiv.org/html/2509.19701v1)). The 2026 answer is GPU-resident meshes: RAMSES-GPU (Teyssier et al., Jul 2026) refines, sorts and hashes its octs on the GPU ([arXiv 2607.20704](https://arxiv.org/pdf/2607.20704)), and MARUT (WPI, May 2026) builds its p4est forest once on the CPU, mirrors it to a GPU structure, and runs flagging, 2:1 balancing, solution transfer and connectivity rebuild as GPU kernels, with only a per-boundary index download per cycle ([arXiv 2605.26388](https://arxiv.org/pdf/2605.26388)).
- **AMR runs at exascale.** Parthenon reached 1.7 × 10¹³ zone-cycles per second at 92% parallel efficiency on 9,216 Frontier nodes ([Grete et al.](https://arxiv.org/pdf/2202.12309)); RAMSES-GPU reports about 29× over the CPU code for a cosmological zoom-in run on an H200 ([arXiv 2607.20704](https://arxiv.org/pdf/2607.20704)). The table in the paper (23,234 s vs 802 s) and its text (23,083 s vs 803 s, "approximately 28.7×") disagree slightly.
- **General recursion is getting runtimes.** GTaP (Maeda and Taura, University of Tokyo, Apr 2026, revised Aug 2026) compiles OpenMP-style fork and join pragmas into a persistent kernel with GPU-resident work stealing, in block mode (one block per task) or thread mode (one thread per task), and reports up to 1.6× over a hand-written fast multipole dual-tree traversal and 5.2× over a specialised k-clique counting kernel under skew ([arXiv 2604.05982](https://arxiv.org/abs/2604.05982); detail in [[GPU-Resident Task Schedulers]]). Andes (McCoy and Pandey, Dec 2026) batches tasks created at runtime so the GPU can launch them together, and reports 4.0× over the fastest competing framework on single-source shortest paths and 6.4-24.3× over GPUExplore 3.0 for model checking on an RTX PRO 6000 Blackwell ([arXiv 2612.09389](https://arxiv.org/abs/2612.09389); figures from a [summary of the abstract](https://arxivlens.com/explained/andes-efficient-dynamic-tasking-on-gpus-8355-3885747), not yet checked against the paper).
- **Dynamic parallelism remains niche.** CDP2 (CUDA 12.0+) removed the parent's ability to wait on its children, so recursions that combine results on the way back up must be rewritten as tail launches, and HIP has no equivalent ([[CUDA Dynamic Parallelism and Device Graph Launch]]). Quicksort and quadtree samples remain its showcase, not production code.
- **Trees are built non-recursively.** Morton-sort plus radix-tree construction (and its refinements) is the standard GPU recipe for BVHs, octrees and k-d trees; [[Approximate Nearest Neighbor Search on GPUs]] and [[Graph Analytics on GPUs]] show related irregular traversals in libraries.

## ***Trade-offs & Open Problems***
---
*Each strategy buys parallelism with memory, synchronization or scheduler complexity. The open problems are host bookkeeping in adaptive codes, memory blow-up in breadth-first expansion, divergence on unsorted inputs, and portability of device-side scheduling.*

| Strategy | Gains | Costs |
|---|---|---|
| Native recursion | Simplest code | Device-wide stack reservation, unmanaged divergence, local-memory traffic |
| Explicit stack per thread | Same order, bounded memory, coherent loop | Stack in local memory; divergence across lanes remains |
| Warp-shared stack and voting | 32× fewer node loads; shared-memory stack | Work expansion when lanes disagree; needs sorted inputs |
| Level-synchronous BFS | Regular kernels, perfect balance per level | Sync and launch per level; frontier memory; starved first levels |
| Breadth-then-depth hybrid | Parallelism at every stage | Two code paths and a switching threshold to tune |
| Child grids (CDP2) | Expresses data-sized recursion directly | µs per launch, pending-launch pool, no parent wait, NVIDIA only |
| Persistent task queues / fork-join | Dynamic balance, no launches | Preallocated memory, termination detection, forward-progress assumptions |
| Non-recursive reformulation | Best performance, no stacks or queues | Needs a clever, problem-specific insight |

- **Host-side bookkeeping in AMR.** Parthenon-VIBE's measurements show CPU serial work and buffer-cache rebuilds can dominate a GPU AMR run; fully GPU-resident refinement (RAMSES-GPU, MARUT, Jaber et al.) is newer and less battle-tested than CPU-managed meshes ([arXiv 2509.19701](https://arxiv.org/html/2509.19701v1)).
- **Small blocks vs launch overhead.** Smaller AMR blocks track features better but multiply launches and ghost-cell communication; packing helps, but Parthenon-VIBE still measured block size as the dominant performance knob on GPUs.
- **Memory of breadth-first expansion.** Frontiers double per level; codes need pruning, thresholds or a switch to depth-first, and still fail when the problem simply has too many active regions (PAGANI returns an unconverged estimate when memory runs out).
- **Divergence on unsorted inputs.** Lockstep and warp-shared traversals rely on spatially sorted queries; with unsorted inputs work expansion can reach hundreds or thousands of times, and autoropes found GPU versions slower than the CPU on one low-dimensional dataset ([SC13](https://engineering.purdue.edu/~milind/docs/sc13.pdf)).
- **Determinism.** Lock-based concurrent tree insertion builds different tree layouts from run to run; Morton-sorted radix trees are deterministic for a given input ([[Deterministic and Batch-Invariant Kernels]]).
- **Combining on the way up.** Recursions that combine children's results (merge sort, tree reductions) need a second pass or a bottom-up sweep with arrival counters, as in Karras's bounding boxes; CDP2's lack of a parent wait forces the same restructuring.
- **Portability.** Explicit stacks and level-synchronous loops port everywhere; device-side launch does not exist in HIP, and fork-join runtimes depend on forward-progress behaviour that CUDA only guarantees under cooperative launch ([[Forward Progress and Inter-Block Synchronization]]; [[ROCm and HIP]]).

## ***Resources***
---
*Read Karras's two Thinking Parallel posts first for the core intuition, then Cederman and Tsigas for the breadth-then-depth hybrid, Burtscher and Pingali for warp-level traversal, and the AMR papers for how adaptivity scales.*

**Recursion, trees and traversal**
- [A Practical Quicksort Algorithm for Graphics Processors](https://www.cse.chalmers.se/research/group/dcs/TechReports/gpuqsort.pdf): Cederman and Tsigas, Chalmers tech report 2008; [ESA 2008](https://www.doi.org/10.1007/978-3-540-87744-8_21); journal version [GPU-Quicksort, ACM JEA](https://research.chalmers.se/en/publication/96344).
- [Thinking Parallel, Part II: Tree Traversal on the GPU](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/): Karras, NVIDIA blog, Nov 2012. Recursive vs iterative traversal, measured.
- [Thinking Parallel, Part III: Tree Construction on the GPU](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu): Karras, NVIDIA blog, Dec 2012.
- [Maximizing Parallelism in the Construction of BVHs, Octrees, and k-d Trees](https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees): Karras, HPG 2012.
- [An Efficient CUDA Implementation of the Tree-Based Barnes Hut n-Body Algorithm](https://userweb.cs.txstate.edu/~mb92/papers/gcg11.pdf): Burtscher and Pingali, GPU Computing Gems Emerald Edition, 2011.
- [Understanding the Efficiency of Ray Traversal on GPUs](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf): Aila and Laine, HPG 2009.
- [General Transformations for GPU Execution of Tree Traversals](https://engineering.purdue.edu/~milind/docs/sc13.pdf): Goldfarb, Jo and Kulkarni, SC13. Autoropes and lockstep traversal.
- [KLAP: Kernel Launch Aggregation and Promotion](https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf): El Hajj et al., MICRO 2016.
- [cdpSimpleQuicksort source](https://turing.une.edu.au/~cosc330/lectures/cuda_samples_old/samples/0_Simple/cdpSimpleQuicksort/cdpSimpleQuicksort.cu) and the [CUDA Samples listing](https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html).

**Stacks and limits**
- [HIP call stack](https://rocm.docs.amd.com/projects/HIP/en/docs-7.2.2/how-to/hip_runtime_api/call_stack.html): AMD ROCm docs. Recursion, stack size, overflow.
- [CUDA Runtime API, device management](https://docs.nvidia.com/cuda/archive/11.8.0/cuda-runtime-api/group__CUDART__DEVICE.html): `cudaLimitStackSize`.
- [Maximum stack size?](https://forums.developer.nvidia.com/t/maximum-stack-size/286444): NVIDIA forums. How stack reservation scales.

**Adaptive algorithms**
- [PAGANI: A Parallel Adaptive GPU Algorithm for Numerical Integration](https://arxiv.org/pdf/2104.06494): Sakiotis et al., SC 2021.
- [AMReX: Block-Structured Adaptive Mesh Refinement for Multiphysics Applications](https://arxiv.org/pdf/2009.12009): Zhang, Myers, Gott, Almgren and Bell (LBNL).
- [Parthenon: a performance portable block-structured AMR framework](https://arxiv.org/pdf/2202.12309): Grete et al., IJHPCA ([HTML](https://ar5iv.labs.arxiv.org/html/2202.12309)).
- [Characterizing AMR on Heterogeneous Platforms with Parthenon-VIBE](https://arxiv.org/html/2509.19701v1): Poptani et al., 2025.
- [RAMSES-GPU: Cell-by-Cell AMR on GPUs](https://arxiv.org/pdf/2607.20704): Teyssier et al., 2026.
- [MARUT: Exascale-Ready GPU CFD with AMR](https://arxiv.org/pdf/2605.26388): Mondal and Jagtap, 2026.
- [GPU-Native Adaptive Mesh Refinement for Lattice Boltzmann](https://arxiv.org/html/2308.08085v3): Jaber, Essel and Sullivan, Computer Physics Communications.

**Tasking runtimes**
- [GTaP: GPU-Resident Fork-Join Task Parallelism](https://arxiv.org/abs/2604.05982): Maeda and Taura, 2026.
- [Andes: Efficient Dynamic Tasking on GPUs](https://arxiv.org/abs/2612.09389): McCoy and Pandey, Dec 2026.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Child grids, CDP2's tail launches, and the thresholding and aggregation that make device launch pay.
- [[Work Stealing and Dynamic Load Balancing]] — Queues, stealing and static balancing by prefix sum for generated work.
- [[GPU-Resident Task Schedulers]] — Persistent schedulers, including GTaP's fork-join, in detail.
- [[Persistent Kernels and Stream-K]] — Aila and Laine's persistent threads and their descendants.
- [[Megakernels]] — Whole programs as one persistent kernel with task queues.
- [[Parallel Reduction and Scan]] — The prefix sums behind flag-scan-split and quicksort partitioning.
- [[Sorting and Hashing on GPUs]] — Radix and merge sorts that replace quicksort; Morton-code sorting.
- [[Warp Divergence and Warp-Level Primitives]] — Why recursion diverges, and the votes and shuffles used in warp traversal.
- [[Register Pressure and Spilling]] — Local memory, stack frames and how to read them in ptxas output.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — Shrinking the explicit stack until it fits in shared memory, and 8-wide trees.
- [[Wide BVH Construction on GPUs]] — A top-down tree conversion done in one launch instead of one per level.
- [[8-Wide BVHs for Collision and Overlap Queries]] — A tree walk whose whole stack fits in one register.
- [[Occupancy and Latency Hiding]] — Why the first levels of a top-down build starve the GPU.
- [[CUDA Memory Model and Atomics]] — Locks, fences and arrival counters in concurrent tree builds.
- [[Forward Progress and Inter-Block Synchronization]] — What persistent recursive schedulers may and may not assume.
- [[CUDA Graphs]] — Capturing per-level loops, and conditional nodes that keep them on the GPU.
- [[GPU-Resident Control Loops]] — Running "until the frontier is empty" without the host.
- [[Kernel Fusion]] — Packing many small AMR blocks and buffers into one launch.
- [[Memory Coalescing]] — Why GPU-Quicksort scatters into an auxiliary buffer instead of swapping in place.
- [[Shared Memory and Bank Conflicts]] — Where per-block and per-warp stacks live.
- [[Deterministic and Batch-Invariant Kernels]] — Run-to-run stability of trees and adaptive results.
- [[Approximate Nearest Neighbor Search on GPUs]] — Graph and tree searches with per-query traversal.
- [[Graph Analytics on GPUs]] — Frontier-based breadth-first expansion at scale.
- [[Quasi-Monte Carlo on GPUs]] — Non-adaptive integration, the alternative to PAGANI-style refinement.
- [[VEGAS and Adaptive Monte Carlo Integration on GPUs]] — Adaptive Monte Carlo integration, the stochastic counterpart to PAGANI.
- [[Algebraic Multigrid on GPUs]] — Hierarchies of grids built on the GPU, the solver cousin of AMR.
- [[Debugging with compute-sanitizer and cuda-gdb]] — Finding stack overflows and out-of-bounds stack pushes.
- [[ROCm and HIP]] — Per-warp call stacks on AMD and no device-side launch.
- [[Register Sorting Networks and Small Sorts]] — The small network sorts that finish quicksort partitions today.
- [[Tail Recursion Modulo Cons]] — The compiler view of turning recursion into loops (Compilers area).
- [[Batched Adaptive ODE Solvers on GPUs]] — Adaptive step-size loops per instance, and why regrouping unfinished instances is still open.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Stackless walks that skip the duplicate half and split across a warp's lanes.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Storing the next node in the tree instead of a stack.
