---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - tree-traversal
  - collision-detection
  - ray-tracing
  - data-layout
aliases:
  - Escape Links
  - Escape Index
  - Ropes
  - Skip Pointers
  - Skip Links
  - Stackless Traversal
  - Stackless BVH
status: complete
sources:
  - https://arxiv.org/html/2402.00665v2
  - https://arxiv.org/pdf/2409.10743
  - https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp
  - https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_HalfTraversal.hpp
  - https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_Node.hpp
  - https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeConstruction.hpp
  - https://raw.githubusercontent.com/arborx/ArborX/master/CHANGELOG.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl
  - https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h
  - https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Bvh.html
  - https://www.cse.chalmers.se/edu/course.2018/TDA361/EfficiencyIssuesForRayTracing.pdf
  - https://pdfs.semanticscholar.org/a611/c7479118e82bbb9e100ccaf6454ccc71ac42.pdf
  - https://dcgi.fel.cvut.cz/~havran/ARTICLES/sccg2011.pdf
  - https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf
  - https://research.nvidia.com/publication/2016-06_efficient-stackless-hierarchy-traversal-gpus-backtracking-constant-time
  - https://patents.google.com/patent/US10706608
  - https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf
  - https://www.intel.com/content/www/us/en/developer/articles/technical/wide-bvh-traversal-with-a-short-stack.html
  - https://min-tang.github.io/BVH-OR/files/eg2018.pdf
  - https://ar5iv.labs.arxiv.org/html/2210.12859
  - https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/structbtQuantizedBvhNode.html
  - https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btQuantizedBvh_8cpp_source.html
  - https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/
  - https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu
  - https://docs.vulkan.org/tutorial/latest/Advanced_Vulkan_Compute/06_Advanced_Data_Structures/02_gpu_resident_trees.html
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where Do I Go Next|Where Do I Go Next]]
    - [[#A Rope Tree You Can Trace by Hand|A Rope Tree You Can Trace by Hand]]
    - [[#One Idea, Many Names|One Idea, Many Names]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Walk|The Walk]]
    - [[#Building Ropes in Parallel|Building Ropes in Parallel]]
    - [[#Starting at the Leaf|Starting at the Leaf]]
    - [[#A Subtree Is a Range|A Subtree Is a Range]]
    - [[#Bytes per Node|Bytes per Node]]
    - [[#What a Stack Buys|What a Stack Buys]]
    - [[#A Small Test - Ropes Against a Stack|A Small Test: Ropes Against a Stack]]
    - [[#Node Order in Memory|Node Order in Memory]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A tree walk needs to know where to go after it finishes a subtree. A stack remembers that at run time. A rope writes the answer into the tree once, so each query carries a single integer.*

- **The idea.** Every node stores its left child and a **rope** (also called an escape link or skip pointer): the next node to visit when this subtree is done or rejected. The walk is then a loop over one integer.
- **It costs no extra pointers in internal nodes.** The rope replaces the right child, because "Right child is the rope of the left child" ([ArborX source](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_Node.hpp)). Only leaves grow, by 4 bytes.
- **Ropes come almost free at build time.** A node covering sorted leaves up to position $r$ always escapes to something that starts at $r+1$. One comparison decides whether that is a leaf or an internal node ([Prokopenko and Lebrun-Grandié](https://arxiv.org/html/2402.00665v2)).
- **They fit "find everything that overlaps" best.** There the visiting order does not matter. A walk can also start at the query's own leaf, which finds each pair once and cut node visits by 28% to 61% against the root-started version in this note's test.
- **They fit "find the closest" badly.** The order is frozen into the tree. In this note's test a rope walk needed 19 to 65 times more box tests than a near-first stack. Starting with a good guess shrank that to about 5% to 10% more.
- **The usual argument is weaker than it sounds.** Stacks in overlap queries stay shallow, about 1 to 4 entries here. A typical stack layout also reads both child boxes in one step, which halves the number of dependent reads. No published head-to-head of ropes against a stack on a recent GPU turned up.

## ***The Problem***
---
*A GPU runs thousands of tree walks at once. Any memory each walk needs is multiplied by the number of threads, and any branch a walk takes can split a warp.*

A **bounding volume hierarchy (BVH)** is a tree of boxes. Each leaf holds one object, and each internal node's box encloses its children. To find what overlaps a query box, start at the root and skip every subtree whose box misses.

Written as recursion, the call stack remembers which siblings are still waiting. GPUs handle deep call stacks poorly, so the usual fix is an explicit stack ([[Recursive and Adaptive Algorithms on GPUs]]). Karras's well-known version declares `NodePtr stack[64]` per thread ([NVIDIA blog](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).

**Worked example: the reservation.** 64 entries of 4 bytes are 256 bytes per thread. An H100 can hold $132 \text{ SMs} \times 2{,}048 = 270{,}336$ threads:

$$270{,}336 \times 256\ \text{B} \approx 69\ \text{MB on the chip}, \qquad 2{,}048 \times 256\ \text{B} = 512\ \text{KB per SM}$$

In plain words: 69 MB of an 80 GB card is small, but 512 KB is twice the 256 KB of L1 and shared memory in one SM ([[GPU Memory Hierarchy]]). If every thread filled its stack, the stacks alone would push the tree out of the cache.

The array has a variable index, so it cannot live in registers. It goes to local memory, which sits in device memory behind the caches ([[Register Pressure and Spilling]]). The ArborX team gives the same reason for avoiding it: per-thread stacks raise the memory demand of each thread and can lower occupancy ([ArborX paper](https://arxiv.org/pdf/2409.10743); [[Occupancy and Latency Hiding]]).

So the question is whether the walk can do without a stack, and what it gives up.

## ***Foundations***
---
*Everything here follows from one fact: in a fixed depth-first order, the node after a subtree does not depend on the query. That makes it something the builder can compute once.*

### Where Do I Go Next

At each node a walk makes one of two moves:

| Situation | Move | Depends on the query? |
|---|---|---|
| Box hit, internal node | Down to the left child | No, given the hit |
| Box missed, or leaf finished | To the next subtree that is still waiting | Only if children are ordered per query |

A stack stores the second move for each query. If every query visits left before right, the answer is the same for all of them:

> The rope of a node is the right child of the nearest ancestor that has this node in its left subtree.

If there is no such ancestor, the node lies on the right-most path and its rope is an end marker, the **sentinel** ([Prokopenko and Lebrun-Grandié](https://arxiv.org/html/2402.00665v2)).

### A Rope Tree You Can Trace by Hand

Five objects with sorted 4-bit keys 0001, 0010, 0100, 0101 and 1001. Solid lines are left children, dotted lines are ropes. `I` marks internal nodes, `L` leaves:

```mermaid
flowchart TD
    I0["I0 (root)<br/>leaves 0-4"] --> I3["I3<br/>leaves 0-3"]
    I3 --> I1["I1<br/>leaves 0-1"]
    I1 --> L0["L0"]
    I2["I2<br/>leaves 2-3"] --> L2["L2"]
    L0 -.-> L1["L1"]
    L1 -.-> I2
    I1 -.-> I2
    L2 -.-> L3["L3"]
    L3 -.-> L4["L4"]
    I2 -.-> L4
    I3 -.-> L4
    L4 -.-> E(["end"])
    I0 -.-> E
```

There are no right-child arrows. `I2` is the right child of `I3`, and the walk reaches it through the rope of `I1`.

**Trace a query that overlaps only L2:**

| Step | Node | Box test | Next |
|---|---|---|---|
| 1 | I0 | Hit | Left child I3 |
| 2 | I3 | Hit | Left child I1 |
| 3 | I1 | Miss | Rope to I2 (skips L0 and L1) |
| 4 | I2 | Hit | Left child L2 |
| 5 | L2 | Hit, report it | Rope to L3 |
| 6 | L3 | Miss | Rope to L4 |
| 7 | L4 | Miss | Rope to the end |

The only thing remembered between steps is the current node.

### One Idea, Many Names

| Name | Used by | Meaning |
|---|---|---|
| Rope | ArborX, k-d tree ray tracing | A link to the next node. In k-d trees, one link per face of a cell |
| Escape index, escape link | Bullet, libuipc | Next node, stored as an absolute index or as a distance to jump |
| Skip pointer, skip node | Smits, the Vulkan tutorial | Same thing |
| Threaded tree | Data-structure textbooks | The older general term for links that replace a stack |

The word *rope* also has an unrelated meaning. Goldfarb's **autoropes** is a compiler technique that turns recursion into an explicit *stack* ([[Recursive and Adaptive Algorithms on GPUs]]).

**Stackless is the wider family.** Ropes are one way to drop the stack. The others keep a small amount of state per query instead of links in the tree:

| Method | State per query | Order can depend on the query? | Cost |
|---|---|---|---|
| Ropes | Current node | No | Fixed order |
| Parent pointers with a state machine | Current node and a 2-bit state | Yes | Walks back up through nodes already seen |
| Restart trail | One bit per tree level | Yes | Restarts from the root |
| Bit trail with hashing | Node number and one bit per level | Yes | A hash table from node numbers to addresses |

## ***How We Got Here***
---
*Skip pointers began as a CPU caching trick. Ray tracers spent a decade trying to drop the stack on GPUs and mostly went back to stacks. Overlap searches, where order does not matter, are where ropes stayed.*

- **1998, skip pointers.** Smits notes that a ray tracer can precompute "the node we go to when we skip this subtree and store this skip node in each node". He then stores nodes in depth-first order, so the left child is simply the next array element. The array version ran 1.27 to 1.41 times faster than linked skip pointers in seven of nine test scenes, 1.1 times in one, and slightly slower in one (this note's ratios from his [Table 1](https://www.cse.chalmers.se/edu/course.2018/TDA361/EfficiencyIssuesForRayTracing.pdf)).
- **2007, ropes on the GPU.** Popov, Günther, Seidel and Slusallek link each leaf cell of a k-d tree to its neighbors through its six faces. Rays step from cell to cell and "can start directly at a leaf". This saved up to two thirds of the downward steps and reached 16 million rays per second on a GeForce 8800 GTX. Extra memory was the main drawback ([paper](https://pdfs.semanticscholar.org/a611/c7479118e82bbb9e100ccaf6454ccc71ac42.pdf)).
- **2010, restart trail.** Laine keeps one bit per level and restarts from the root. Without any stack this visits 2.2 to 2.4 times as many nodes. A 3-entry **short stack** cuts the excess to 5% to 8% ([paper](https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf)).
- **2011, parent pointers.** Hapala and others walk back up through parents. Traversal steps rise by 133% to 139% and speed falls by 28% to 36% against a stack, on Tesla and Fermi GPUs ([paper](https://dcgi.fel.cvut.cz/~havran/ARTICLES/sccg2011.pdf)). They conclude that the stack is faster on GPUs of the time.
- **2016, constant-time backtracking.** Binder and Keller compute the next node from a bit trail and look it up in a hash table. Their abstract says it outperforms the fastest stack-based GPU methods ([abstract](https://research.nvidia.com/publication/2016-06_efficient-stackless-hierarchy-traversal-gpus-backtracking-constant-time)).
- **2018, ordered layouts for collision.** Wang, Tang, Manocha and Tong use escape indices in a GPU collision pipeline and reorder nodes depth-first after the build. They report a considerable speedup from ordering alone ([paper](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **2020 to 2024, ArborX.** The library added ropes in its first 1.0 release candidate (Oct 2020) and used stackless spatial traversal on every backend from 1.3 (Oct 2022) ([changelog](https://raw.githubusercontent.com/arborx/ArborX/master/CHANGELOG.md)). In 2024 its authors published how to set ropes during a single bottom-up build pass ([paper](https://arxiv.org/html/2402.00665v2)).

## ***How It Works***
---
*A short loop, a one-comparison build rule, and three tricks that only work because the visiting order is fixed. After that comes the price of fixing it.*

### The Walk

```cuda
// left[i] : left child of internal node i.   rope[i] : next node after i's subtree.
// Internal nodes are 0..n-2, leaf k is n-1+k, and -1 is the sentinel.
int node = 0;                                    // start at the root
while (node != -1) {
  if (!overlap(box[node], query)) {              // miss: jump over the subtree
    node = rope[node];
  } else if (node >= n - 1) {                    // hit a leaf: report, move on
    emit(node - (n - 1));
    node = rope[node];
  } else {                                       // hit an internal node: go down
    node = left[node];
  }
}
```

- **One integer of state.** There is no array and no overflow to handle.
- **One small body.** The only choice is `left` or `rope`, so it compiles to a select. Lanes at different depths still run the same instructions. The leaf work is the exception, and it can be postponed or batched ([[Warp Divergence and Warp-Level Primitives]]).
- **Lanes still finish at different times.** Ropes do nothing about uneven walks.

ArborX's loop is the same, with early exit through a callback ([source](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp)).

**Bullet's variant drops the left child too.** With nodes in depth-first order, the left child is `node + 1`, and the escape index is the size of the subtree. A miss does `curIndex += escapeIndex`; a hit does `curIndex++` ([source](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btQuantizedBvh_8cpp_source.html)).

### Building Ropes in Parallel

GPU trees are usually built over objects sorted along a Morton curve ([[Sorting and Hashing on GPUs]]). Each node then covers a contiguous range of sorted leaves. Two builders matter here:

| | Karras 2012 | Apetrei 2014 |
|---|---|---|
| Direction | All internal nodes at once, then boxes bottom-up | One bottom-up pass does both |
| Node index | One end of its range. Root is node 0 | The split position inside its range |
| Children of a split at $\gamma$ | Nodes $\gamma$ and $\gamma+1$, side by side | Can be far apart |
| Speed | Two passes | Faster, and the reason ArborX switched ([paper](https://arxiv.org/pdf/2409.10743)) |

**The rope rule.** Let a node's last leaf be $r$. The walk must continue at the subtree that starts at leaf $r+1$. In Karras numbering only two nodes can be that right child: leaf $r+1$, or internal node $r+1$. Define the difference between neighboring sorted keys as

$$\delta(i) = \text{key}_i \oplus \text{key}_{i+1}$$

Here $\oplus$ is XOR, so a larger $\delta$ means the neighbors separate higher in the tree. Then:

$$\text{rope} = \begin{cases} \text{end} & r = n-1 \\ \text{leaf } r+1 & \delta(r) < \delta(r+1) \\ \text{internal } r+1 & \text{otherwise} \end{cases}$$

In plain words: look at leaf $r+1$ and its two neighbors. If it is closer to the left one, it joins us directly as a leaf. If it is closer to the right one, it is already the first leaf of a larger subtree.

**Worked example** with the tree above. Leaf L1 has $r = 1$. $\delta(1) = 0010 \oplus 0100 = 0110$ (6) and $\delta(2) = 0100 \oplus 0101 = 0001$ (1). Since $6 > 1$, the rope goes to internal node I2, as drawn. Node I3 has $r = 3$. $\delta(3) = 0101 \oplus 1001 = 1100$ (12), and $\delta(4)$ is past the end, so it counts as infinite. The rope goes to leaf L4.

```cuda
// r = last leaf covered by this node, deltaR = delta(r)
void setRope(int node, int r, Key deltaR) {
  if (r == n - 1)              rope[node] = -1;                 // right-most path
  else if (deltaR < delta(r+1)) rope[node] = (n - 1) + (r + 1); // a leaf
  else                          rope[node] = r + 1;             // an internal node
}
```

- **No tree walk is needed.** The rule reads two key differences, so every thread can apply it alone.
- **Equal keys need a tie-break,** such as appending the index. Otherwise the $\delta$ values are equal and the rule has nothing to compare.

**Fitting this into Apetrei's pass.** The rule needs Karras numbering, which Apetrei's pass does not produce. The 2024 paper restores it. Two threads climb into each parent. An atomic compare-and-swap stops the first. The second now knows the full range, so it can compute the Karras index and write the parent there, along with its children, box and rope ([paper](https://arxiv.org/html/2402.00665v2)).

This note reimplemented the rule on the CPU, with threads arriving in random order. Every rope matched a recursive reference on five trees of up to 2 million nodes.

**Refitting leaves ropes alone.** If objects move and only the boxes are updated, the tree's shape is unchanged, so every rope stays valid. A rebuild must set them again.

### Starting at the Leaf

To find all touching pairs in one set, each object queries the tree it belongs to. The plain walk finds every pair twice. With ropes there is a simple fix: start object $i$ at the rope of its own leaf.

```cuda
int node = rope[(n - 1) + i];     // everything from here on comes after leaf i
while (node != -1) { /* same loop as before */ }
```

ArborX's `HalfTraversal` begins exactly this way ([source](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_HalfTraversal.hpp)).

- **Correct by order.** The rope chain visits only leaves after $i$, so the pair $(i, j)$ is found from $i$ when $i < j$ and never from $j$.
- **It skips the descent.** Starting from the root, a walk tests every ancestor of leaf $i$. All of them contain the query, so those tests are wasted.
- **It skips the skipping.** The root-started order rule must still visit and reject each earlier subtree on its way down ([[Vertex Covers and Symmetric Self-Collision Queries]]).
- **It only works for self-joins.** A point querying a tree of triangles has no leaf of its own there.
- **It makes work less even.** The first object may search the whole tree and the last one does nothing. Neighbors in a warp mostly have similar ranges, but see the test below.

### A Subtree Is a Range

Because the order is fixed, any part of the walk can be named by two integers: "from `node` until the walk reaches `end`". Three uses:

1. **Share work inside a warp.** libuipc's shared queries give away the right half of a walk as a (query, node, end) task ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl); details in [[Vertex Covers and Symmetric Self-Collision Queries]]).
2. **Stop and resume.** If the output buffer fills up, save one integer per query, empty the buffer and continue. With a stack, the whole stack must be saved.
3. **Restrict a query to a subtree.** Start at its root and stop at its rope.

Uses 2 and 3 follow from the layout; they are this note's observations and not features of a named library.

### Bytes per Node

| Layout | Contents | Bytes | For 1M objects |
|---|---|---|---|
| Bullet, quantized rope tree | 6 × 16-bit box, one 32-bit escape or triangle index | 16 per node | 32 MB |
| ArborX, points with an index | Internal: box, left, rope. Leaf: rope, point, index | 32 and 20 | 52 MB |
| Warp, stack | Two half-nodes, each three floats and a packed index | 32 per node | 64 MB |
| Aila-Laine, stack | Both children's boxes and links together | 64 per internal node | 64 MB |
| libuipc, rope tree | Box, left, escape, body id, contact id | 40 per node | 80 MB |

Sizes come from the struct fields in the [Bullet](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/structbtQuantizedBvhNode.html), [ArborX](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_Node.hpp), [Warp](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h) and [libuipc](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h) sources and from the [2009 paper](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf). The totals are this note's arithmetic, assuming 32-bit floats, one object per leaf and no padding.

So ropes do not make a tree bigger than its stack-based rivals. The k-d tree ropes of 2007 did, because they needed six links per leaf cell.

**Bullet's trick for 4 bytes.** A leaf needs an object index but no jump distance, since its rope is just the next node. An internal node needs the reverse. One integer serves both, and its sign tells them apart: leaves use the "non-negative range".

### What a Stack Buys

**1. Half as many dependent reads.** A common stack layout stores both children's boxes in the parent and tests them together, as Aila and Laine did ("always fetched and tested together", [2009](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf)). A rope walk reads one node, tests one box, and only then knows the next address. If $I$ internal nodes are hit, then

$$\text{rope visits} = 2I + 1, \qquad \text{stack reads} = I$$

In plain words: both walks test the same boxes, but the rope walk makes about twice as many round trips to memory, each waiting for the last. Bytes read are about the same: 32 per rope node against 64 per pair.

**2. Freedom to choose the order.** For "closest object" or "first hit along a ray", visiting the near child first shrinks the search radius early, and most of the tree is then rejected. A rope tree always goes left first, whether or not left is nearer.

### A Small Test - Ropes Against a Stack

This note built Morton-ordered trees on the CPU and counted work for every object querying its own set. "Stack" tests both children per read. All methods returned the same pairs. These are counts, not GPU timings.

**Overlap queries, average per query:**

| Scene (objects, overlaps per object) | Rope from root, all pairs | Rope from root, order rule | Rope from own leaf | Stack reads, all pairs | Deepest stack, average |
|---|---|---|---|---|---|
| Uniform, sparse (200k, 0.8) | 52.0 | 42.4 | **16.5** | 25.5 | 1.3 |
| Uniform, dense (200k, 21) | 156.1 | 94.5 | **68.5** | 77.5 | 4.1 |
| Clustered (200k, 11) | 107.7 | 76.8 | **41.1** | 53.3 | 2.3 |
| Bumpy sphere surface (200k, 6.7) | 68.7 | 52.5 | **24.0** | 33.9 | 2.2 |
| Uniform, sparse (1M, 1.0) | 59.3 | 48.4 | **19.0** | 29.1 | 1.4 |

- **The $2I+1$ rule holds:** $2 \times 25.5 + 1 = 52$.
- **Starting at the leaf helps most when overlaps are rare,** because then the descent is most of the walk: 61% fewer visits in sparse scenes, 28% in the dense one.
- **Part of the gain is lost to idle lanes.** In the sparse 200k scene, warps of 32 neighbors were 59% busy with the order rule and 35% busy when starting at leaves. Counted in warp steps, the saving drops from 61% to 35%.
- **Stacks stay shallow.** The deepest any query went was 9 entries, in the clustered scene. A 64-entry array is mostly insurance, and the "512 KB per SM" above is a worst case that overlap queries do not approach.
- **A stack with the order rule is competitive.** Applying $V = 2I + 1$ to the dense scene gives $(94.5 - 1)/2 \approx 47$ paired reads, fewer than the 68.5 single reads of the leaf start. In the sparse scene it is about 21 against 16.5.

**Nearest neighbor, box tests per query:**

| Scene | Rope, no first guess | Rope, first guess from two neighbors in Morton order | Stack, near child first |
|---|---|---|---|
| Uniform (200k) | 2,128 | 63.5 | 57.6 |
| Clustered (200k) | 1,343 | 77.8 | 71.4 |
| Surface (200k) | 2,245 | 49.9 | 47.6 |
| Uniform (1M) | 4,077 | 69.2 | 63.2 |

- **Without a guess, ropes are hopeless.** Every query starts at the left end of the tree and creeps toward its neighborhood, improving its best distance a little at a time.
- **Two cheap distance checks repair most of it.** Neighbors in sorted order are usually near in space, so the search starts with a tight radius. What remains is 5% to 10% more box tests, and still twice the dependent reads.
- **The guess needs a query from the same set,** or one that can be placed in the sorted order. Other sources, such as last step's answer, are compared in [[Seeding Nearest-Neighbor Searches on GPUs]].

ArborX makes the matching choice: ropes for spatial (overlap) queries, and an `int stack[64]` for nearest queries ([source](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp)).

### Node Order in Memory

A rope walk moves forward through depth-first order, so storing nodes in that order should help the cache. The same model counted distinct 128-byte lines touched by a warp of 32 neighboring queries, with 32-byte nodes:

```mermaid
xychart-beta
    title "Distinct 128-byte lines per warp (bars: Apetrei split order, line: Karras order)"
    x-axis ["Uniform sparse", "Uniform dense", "Clustered", "Surface"]
    y-axis "Lines" 0 --> 360
    bar [162, 341, 185, 129]
    line [125, 289, 160, 107]
```

- **Karras numbering touches 14% to 23% fewer lines than Apetrei's split numbering.** That is a second reason to restore it, beside making the rope rule work.
- **Full depth-first order added almost nothing on top.** It stayed within 4% of Karras order either way, for warps of neighboring queries.
- **Coherence comes first.** This assumes queries are sorted. Karras's own blog cut traversal from 0.91 ms to 0.43 ms just by launching queries in leaf order ([blog](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).

This fits the 2018 result: Wang and others started from an Apetrei-style tree, where reordering has something to fix.

### Choosing

```mermaid
flowchart TD
    A["Tree query on a GPU"] --> B{"Does visiting order<br/>change the work?"}
    B -- "no: all overlaps, counts" --> C{"A set against<br/>its own tree?"}
    C -- "yes" --> D["Ropes, starting<br/>at the own leaf"]
    C -- "no" --> E["Ropes or stack:<br/>measure both"]
    B -- "yes: nearest, first hit" --> F{"Good first guess<br/>available?"}
    F -- "yes" --> G["Stack is safer,<br/>ropes come close"]
    F -- "no" --> H["Stack, near child first"]
```

## ***Where It Is Now***
---
*As of December 2026, ropes are the default for overlap searches in some simulation and data-analysis libraries, while ray tracing and general-purpose toolkits keep a stack.*

| System | Overlap queries | Nearest or ray queries |
|---|---|---|
| ArborX 2.1.0 (Apr 2026) | Ropes on every backend | Stack of 64 for nearest |
| libuipc (main, Dec 2026) | Escape links, warp-shared by default | Not covered here |
| NVIDIA Warp (1.22 dev docs) | Stack of 32 per thread, kept in shared memory by default | Same stack |

Sources: [ArborX changelog](https://raw.githubusercontent.com/arborx/ArborX/master/CHANGELOG.md) and [traversal code](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp), [libuipc header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h), [Warp header](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h) and [docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Bvh.html).

- **ArborX's evidence is a bundle.** Its authors name stackless traversal, 64-bit Morton codes and pair traversal as the largest contributors to a 9.2x speedup of their clustering benchmark on an A100. They give no separate figure for ropes ([paper](https://arxiv.org/pdf/2409.10743)).
- **A fixed stack can overflow.** Warp's docs warn that a walk from the global root "is not guaranteed to fit the query stack for deep grouped trees". A rope walk has no such limit.
- **GPU IPC solvers use both.** AGIPC describes a stackless BVH in contrast to StiffGIPC's stack ([[Collision-Free Line Searches in GPU IPC]]).
- **Wide trees went another way.** Ray tracers use nodes with several children and a **short stack**. Intel's five-entry version takes about as many steps as a full stack and fits in on-chip memory ([Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/wide-bvh-traversal-with-a-short-stack.html); [[Short Stacks and Wide BVH Traversal on GPUs]]). See [[Ray-Tracing-Core Collision Detection]] for the hardware side.
- **Implicit trees need no links at all.** Wald's walk over a left-balanced k-d tree stores no pointers and keeps two integers per query. He makes "no claims" that it beats a stack ([paper](https://ar5iv.labs.arxiv.org/html/2210.12859)).
- **It is now tutorial material.** The Vulkan compute tutorial presents skip pointers as an option for shaders, where private memory is limited and recursion is often forbidden ([Vulkan docs](https://docs.vulkan.org/tutorial/latest/Advanced_Vulkan_Compute/06_Advanced_Data_Structures/02_gpu_resident_trees.html)).

## ***Trade-offs & Open Problems***
---
*Ropes trade adaptivity for simplicity. The trade is good when a query must see everything in its box anyway, and its size on current GPUs has not been published.*

| | Ropes | Stack |
|---|---|---|
| State per query | One integer | An array, usually shallow in use |
| Visiting order | Fixed at build | Chosen per query |
| Boxes per read | One | Two or more in common layouts |
| Overflow | Impossible | Must be sized for the deepest tree |
| Split, pause or resume a walk | Two integers, or one | Copy the stack |
| Start at a leaf | Natural | Possible, but the waiting siblings must be found first |
| Build | One extra rule; needs suitable numbering | Nothing extra |

- **No clean measurement.** This run found no rope-against-stack comparison with everything else equal on a recent GPU. The published losses for "stackless" methods (Hapala, Laine) come from other algorithms that revisit nodes, and should not be read as results about ropes.
- **Reads against state.** The rope walk's extra round trips can be hidden if enough warps are resident, and small per-thread state is what allows many warps ([[Occupancy and Latency Hiding]]). Which side wins depends on the GPU, the tree's size against L2, and how heavy the leaf test is.
- **Wide nodes.** With 4 or 8 children per node, one fixed next node no longer describes "children 2 and 5 were hit". Wide-tree methods bring back a few bits of state per level ([[Short Stacks and Wide BVH Traversal on GPUs]]).
- **Leaf starts and warps.** Less total work with lanes less busy suggests pairing the leaf start with warp-shared walks. No measurement of that combination was found.
- **Changing trees.** A local rebuild must also fix ropes that point into the rebuilt part. If the subtree's root keeps its index, those ropes stay valid (this note's reasoning).

## ***Resources***
---
*Start with the ArborX papers for the method, then read its traversal and node files, which are short.*

- [Prokopenko and Lebrun-Grandié, Revising Apetrei's BVH construction algorithm to allow stackless traversal](https://arxiv.org/html/2402.00665v2) (2024): the rope rule and the modified build.
- [Advances in ArborX to support exascale applications](https://arxiv.org/pdf/2409.10743): why the library moved to ropes, pair traversal and the clustering benchmark.
- ArborX source on master, read Dec 25, 2026: [traversal](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp), [half traversal](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_HalfTraversal.hpp), [nodes](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_Node.hpp), [construction](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeConstruction.hpp), [changelog](https://raw.githubusercontent.com/arborx/ArborX/master/CHANGELOG.md).
- libuipc source on main: [header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h) and [kernels](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl): escape links with node ids and shared walks.
- [NVIDIA Warp BVH header](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h) and [Bvh docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Bvh.html): the stack-based counterpart.
- [Smits, Efficiency Issues for Ray Tracing](https://www.cse.chalmers.se/edu/course.2018/TDA361/EfficiencyIssuesForRayTracing.pdf) (1998): skip pointers and the depth-first array.
- [Bullet 2.82 quantized BVH source](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btQuantizedBvh_8cpp_source.html): a compact CPU version in a few lines.
- [Popov et al., Stackless KD-Tree Traversal](https://pdfs.semanticscholar.org/a611/c7479118e82bbb9e100ccaf6454ccc71ac42.pdf) (2007), [Laine, Restart Trail](https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf) (2010), [Hapala et al.](https://dcgi.fel.cvut.cz/~havran/ARTICLES/sccg2011.pdf) (2011): the ray-tracing alternatives, with numbers.
- [Binder and Keller, constant-time backtracking](https://research.nvidia.com/publication/2016-06_efficient-stackless-hierarchy-traversal-gpus-backtracking-constant-time) (2016, abstract) and the related [patent text](https://patents.google.com/patent/US10706608): bit trail and hashing. The paper itself could not be opened for this note.
- [Wang et al., Efficient BVH-based Collision Detection with Ordering and Restructuring](https://min-tang.github.io/BVH-OR/files/eg2018.pdf) (2018): depth-first node order on the GPU.
- Karras, Thinking Parallel, [Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/) and [Part III](https://developer.nvidia.com/blog/thinking-parallel-part-iii-tree-construction-gpu): the stack version and the parallel build.
- The counts in the test sections come from this note's own CPU model in C++ (synthetic scenes, 200,000 to 1 million boxes, 63-bit Morton codes). Read them as counts of work, not timings.

## ***Related Notes***
---
*Where rope trees are used, and the ideas they lean on.*

- [[Vertex Covers and Symmetric Self-Collision Queries]] — Who should ask, the order rule, and sharing a walk inside a warp.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: how the trees themselves are built.
- [[Recursive and Adaptive Algorithms on GPUs]] — Call stacks, explicit stacks and other ways to run recursion.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The other way to shrink per-thread state: a few entries, a restart trail and masks for 8-wide nodes.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Where the first guess comes from, and what it saves for each kind of walk.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repair rewires nodes, so the links in a repaired patch must be set again.
- [[8-Wide BVHs for Collision and Overlap Queries]] — A wide tree with no links at all, whose walk keeps one 64-bit integer.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Subtrees per garment, which a walk can start from directly.
- [[Wide BVH Construction on GPUs]] — The extra step that a binary rope tree avoids.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — Putting more than one triangle in a leaf, which removes tree nodes.
- [[Leaf Size for Overlap and Contact Queries]] — What bigger leaves do to overlap walks, in reads and false candidates.
- [[Collision-Free Line Searches in GPU IPC]] — A solver step that walks these trees every iteration.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Avoiding the walk by reusing its results.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — What happens to the pairs a walk finds.
- [[Batched Continuous Collision Detection on GPUs]] — The wider collision picture.
- [[Ray-Tracing-Core Collision Detection]] — The same walks in fixed-function hardware.
- [[Sweep and Prune Broad Phases on GPUs]] — Finding overlaps by sorting instead.
- [[Sorting and Hashing on GPUs]] — The Morton sort under every tree here.
- [[Occupancy and Latency Hiding]] — Why small per-thread state matters.
- [[GPU Memory Hierarchy]] — Where stacks and nodes live.
- [[Register Pressure and Spilling]] — Why a stack array ends up in local memory.
- [[Warp Divergence and Warp-Level Primitives]] — Lanes that finish early.
- [[Contact Filtering on GPUs]] — Group ids and masks in nodes that let a walk skip a subtree early.
- [[Changing Contact Filters While a Simulation Runs]] — Keeping the ids in tree nodes correct when groups change.
