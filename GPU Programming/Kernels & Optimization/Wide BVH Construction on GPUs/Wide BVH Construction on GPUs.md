---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - ray-tracing
  - parallel-construction
aliases:
  - Wide BVH Builder
  - BVH Collapsing
  - BVH Collapse
  - Fused Collapsing
  - H-PLOC
  - Binary-to-Wide Conversion
status: complete
sources:
  - https://gpuopen.com/download/publications/HPLOC.pdf
  - https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf
  - https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf
  - https://meistdan.github.io/publications/bvh_star/paper.pdf
  - https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf
  - https://raw.githubusercontent.com/NVIDIA/cuBQL/main/cuBQL/builder/cuda/wide_gpu_builder.h
  - https://github.com/NVIDIA/cuBQL
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.comp
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp
  - https://www.phoronix.com/news/RADV-Vulkan-Driver-HPLOC-Valve
  - https://github.com/aurora-silicon/mesa/pull/870
  - https://meistdan.github.io/publications/hiprt/slides.pdf
  - https://arxiv.org/pdf/2603.00292
  - https://gpuopen.com/hiprt/
  - https://arxiv.org/pdf/2506.22849
  - https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf
  - https://theses.fr/2026UTLSS039/abes
  - https://zeux.io/2025/03/31/measuring-acceleration-structures/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Collapsing Means|What Collapsing Means]]
    - [[#One Equation for Node Count|One Equation for Node Count]]
    - [[#Judging a Tree Before Using It|Judging a Tree Before Using It]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Step 1 - A Good Binary Tree, Fast|Step 1: A Good Binary Tree, Fast]]
    - [[#Step 2 - Collapse From the Top|Step 2: Collapse From the Top]]
    - [[#One Launch Instead of One per Level|One Launch Instead of One per Level]]
    - [[#Why Half the Slots Stay Empty|Why Half the Slots Stay Empty]]
    - [[#Collapse From the Bottom|Collapse From the Bottom]]
    - [[#Fused - Never Write the Binary Tree|Fused: Never Write the Binary Tree]]
    - [[#The Best Possible Collapse|The Best Possible Collapse]]
    - [[#Which Slot Each Child Gets|Which Slot Each Child Gets]]
    - [[#A Small Test - Six Ways to Build|A Small Test: Six Ways to Build]]
    - [[#When a Faster Build Pays|When a Faster Build Pays]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Wide trees are quick to search, but GPUs usually build a binary tree first and convert it. As binary builders got faster, the conversion became one of the largest costs, so newer work attacks that step.*

- **Collapsing** turns a binary tree into a wide one by removing inner nodes and handing their children to the parent.
- **It is no longer cheap.** With the H-PLOC builder on a Radeon 7900 XT, conversion to four children per node takes 25% to 42% of the whole build ([Benthin and others, 2024](https://gpuopen.com/download/publications/HPLOC.pdf)).
- **One launch is enough.** A work queue that starts with the root and grows as nodes are written converts the whole tree in a single kernel, with exactly one thread per triangle.
- **Top-down gives better trees, bottom-up gives faster builds.** Merging the collapse into the binary build cuts total build time by about a third. For 8-wide trees, tracing then takes 22% longer on average ([Barbier and Paulin, 2025](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf)).
- **Break-even is near one ray per triangle.** From that paper's tables, the fast build wins below roughly 1 to 2 rays per triangle per rebuild, and the better tree wins above.
- **Greedy collapsing leaves half the slots empty.** In this note's test, over 40% of its nodes held just two children. An optimal collapse of the same tree needed 21% to 39% fewer nodes.

## ***The Problem***
---
*A moving scene may need a new tree every frame. The tree has to be wide to be searched quickly, and nothing about sorting triangles gives you a good wide tree directly.*

A **bounding volume hierarchy (BVH)** is a tree of boxes around objects. [[Short Stacks and Wide BVH Traversal on GPUs]] explains why nodes with eight children suit GPUs: fewer dependent reads, and a smaller stack. This note is about where such trees come from.

The fast GPU builders are **binary**. They sort triangles along a space-filling curve and join neighbors in pairs ([[GPU Tree Construction - LBVH, Radix Trees and Octrees]]). So the usual route has two stages:

1. Build a binary tree.
2. Walk it again and collapse it into wide nodes.

Stage 2 reads the binary tree from the root down, so each level waits for the one above. Barbier and Paulin say that in practice it "is often more expensive than the binary hierarchy construction with a fast build algorithm" ([paper](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf)).

**Where the time goes.** H-PLOC on a Radeon 7900 XT, including [[Leaf Packing and Triangle Pairs in GPU BVHs|triangle pairing]] and sorting ([paper](https://gpuopen.com/download/publications/HPLOC.pdf)):

| Scene | Triangles | Whole build | Conversion to 4-wide | Share |
|---|---|---|---|---|
| Sponza | 0.3 million | 0.74 ms | 0.20 ms | 26% |
| Hairball | 2.9 million | 2.65 ms | 0.90 ms | 35% |
| Bistro | 3.8 million | 4.38 ms | 1.35 ms | 31% |
| San Miguel | 10 million | 11.45 ms | 4.74 ms | 41% |
| Powerplant | 12.7 million | 12.71 ms | 5.39 ms | 42% |

In plain words: at 60 frames per second a frame lasts 16.7 ms. San Miguel would spend 4.7 of those only on changing the shape of a tree that already exists.

## ***Foundations***
---
*Three small ideas make the rest easy: what a collapse does, why children per node fixes the node count, and how to score a tree without timing it.*

### What Collapsing Means

Take a binary node with children A and B. If A is an inner node, delete it and give its two children to the parent. The parent now has three children. Repeat until it has eight or only triangles are left.

Nothing becomes wrong. Every remaining box still encloses everything below it. The only question is *which* inner nodes to delete.

### One Equation for Node Count

A binary tree over $N$ leaves has $N-1$ inner nodes. A wide node with $c$ children replaces $c-1$ of them. So if the average number of children is $f$ (the **fill**), the number of wide nodes is

$$M = \frac{N-1}{f-1}$$

**Worked example, one million triangles, 80-byte nodes:**

| Average children $f$ | Wide nodes | Memory |
|---|---|---|
| 4.1 | 322,581 | 25.8 MB |
| 6.4 | 185,185 | 14.8 MB |
| 8 (full) | 142,857 | 11.4 MB |

Going from 4.1 to 6.4 children removes 43% of the nodes. These two values are the averages that Barbier and Paulin measured for the two main methods below, and they report 56% of the nodes remaining, which fits.

### Judging a Tree Before Using It

The **surface area heuristic (SAH)** estimates search cost. A random ray that enters a big convex box also enters a smaller one inside it with probability equal to the ratio of their surface areas. So the expected number of nodes visited is roughly

$$\text{SAH} \approx \sum_{\text{nodes } n} \frac{\text{area}(n)}{\text{area}(\text{root})}$$

plus a similar term for triangles. In plain words: big boxes are expensive, and most of the big boxes are near the top. A collapse should therefore delete large nodes first.

It is only an estimate. A survey notes that the cost "may not correlate perfectly with the actual time" ([Meister and others](https://meistdan.github.io/publications/bvh_star/paper.pdf)).

## ***How We Got Here***
---
*Collapsing was invented for CPU vector units, refined for quality on GPUs, and only recently treated as a speed problem of its own.*

- **2008, three groups at once.** Wald and others, Ernst and Greiner, and Dammertz and others propose similar ways to widen binary trees for CPU vector instructions ([survey](https://meistdan.github.io/publications/bvh_star/paper.pdf)). Opening the child with the largest surface area became the standard rule.
- **2010, optimal collapsing.** Pinto uses dynamic programming to find the cheapest wide tree inside a given binary one (same survey).
- **2017, quality first.** Ylitie, Karras and Laine optimize inner nodes and leaves together, and also choose which slot each child sits in. Their builder runs offline on a CPU and takes about 6 minutes for 10 million triangles. They call a fast GPU version non-trivial and a research topic of its own ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).
- **2024, one launch per level.** Slides on HIPRT, AMD's ray tracing library, describe a top-down conversion to 4-wide nodes with one kernel launch per tree level ([slides](https://meistdan.github.io/publications/hiprt/slides.pdf)).
- **2024, one launch in all.** In the same year, H-PLOC does the binary build in one kernel and the conversion in another. The authors note that this "mostly shifts the bottleneck from BVH2 construction to the conversion phase" ([paper](https://gpuopen.com/download/publications/HPLOC.pdf)).
- **2025, no separate step.** Barbier and Paulin emit wide nodes while the binary tree is being formed, and never store the binary tree ([paper](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf)).

## ***How It Works***
---
*Three routes lead from sorted triangles to wide nodes. They differ in when the wide nodes are decided: after the binary tree from the top, after it from the bottom, or during its construction.*

```mermaid
flowchart LR
    S["Triangles sorted<br/>along a curve"] --> B["Binary builder<br/>LBVH or H-PLOC"]
    B --> T["Collapse from the top<br/>open the largest child"]
    B --> D["Optimal collapse<br/>costs up, choices down"]
    S --> F["Fused builder<br/>closes wide nodes<br/>while merging"]
    T --> W["Wide nodes:<br/>slots, 8-bit boxes"]
    D --> W
    F --> W
```

### Step 1 - A Good Binary Tree, Fast

**LBVH** splits the sorted list wherever the highest differing bit of the sort key changes. It is the fastest builder and ignores box sizes.

**PLOC** starts with every triangle as its own **cluster**. Each cluster looks at a few neighbors on each side in the sorted list and picks the one that gives the smallest joint box. If two clusters pick each other, they merge. This repeats until one is left. The trees are better, but every round needs its own launches.

**H-PLOC** gets PLOC's quality in one launch, by using the LBVH as a schedule:

1. One thread starts at each leaf and climbs the LBVH. Of the two that reach a parent, only the second continues.
2. The parent's cluster list is its children's lists joined together.
3. If the list is longer than 16, the whole warp works on it and does PLOC rounds until at most 16 remain. The search looks 8 neighbors far.
4. At the root, merge down to one.

Because a list never holds more than 32 clusters, it fits a 32-lane warp exactly. The threshold is half the warp size by design. The result is within about 15% of LBVH's total build time ([paper](https://gpuopen.com/download/publications/HPLOC.pdf)).

### Step 2 - Collapse From the Top

The greedy rule for one wide node:

1. Start with the binary node's two children.
2. Find the inner child with the largest surface area. Replace it by its two children.
3. Stop at eight children, or when all are leaves.

Each remaining inner child then becomes a wide node of its own, by the same rule.

**In CUDA,** with `K = 8`:

```cuda
int c[K] = { left[n], right[n] }, m = 2;
while (m < K) {
  int big = -1; float best = -1;
  for (int j = 0; j < m; j++)               // look at the children found so far
    if (!isLeaf(c[j]) && area(c[j]) > best) { best = area(c[j]); big = j; }
  if (big < 0) break;                        // only triangles left
  int opened = c[big];
  c[big] = left[opened];                     // one grandchild takes its place
  c[m++] = right[opened];                    // the other is added at the end
}
```

- **`c`** is the growing child list and `m` its length.
- **The inner loop** picks the largest child that can still be opened.
- **The last two lines** swap one child for two, so `m` grows by one each time.

Mesa's driver for AMD GPUs does this without an inner loop for 8-wide nodes. Eight lanes form a team, each lane holds one child, and a team-wide maximum finds the largest box ([source](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp)). It is a neat use of [[Warp Divergence and Warp-Level Primitives|warp-level primitives]]: a 32-lane warp could process four nodes at once.

### One Launch Instead of One per Level

A thread cannot convert a node until it knows where the node goes, and only the parent's thread decides that. Launching once per level solves this with a barrier. H-PLOC's authors use a queue instead.

**The queue** is an array of pairs: *binary node to convert, wide slot to write it to*. It starts with one valid entry, the root. Every other entry is marked empty. Each thread owns one position and waits for it to become valid.

```cuda
uint32_t me = atomicAdd(&ticket, 1);         // my position in the queue
while (true) {
  uint64_t e = atomicLoad(&queue[me]);
  if (e == EMPTY) continue;                  // not filled yet: look again
  uint32_t n = e >> 32, dst = (uint32_t)e;
  if (isLeaf(n)) break;                      // a triangle: this position is done
  int c[8], m = openLargest(n, c);           // the greedy rule above
  uint32_t inner = countInner(c, m);
  uint32_t slot  = atomicAdd(&wideCount, inner);   // siblings side by side
  uint32_t at    = atomicAdd(&queueTail, m - 1);   // room for all but one child
  writeWideNode(dst, c, m, slot);
  for (int j = 0; j < m; j++) {
    uint64_t pair = ((uint64_t)c[j] << 32) | (isLeaf(c[j]) ? 0 : slot++);
    atomicStore(&queue[j == 0 ? me : at + j - 1], pair);
  }
}
```

- **`ticket`** hands out positions in the order in which threads really start.
- **`continue`** checks once per turn. Lanes of a warp are scheduled independently on every GPU that CUDA 13 supports, so a waiting lane does not block one with work ([[Warp Divergence and Warp-Level Primitives]]).
- **`slot`** reserves neighboring places for the inner children, so the node needs one base address for all of them.
- **The first child reuses the thread's own position.** The other `m - 1` go to the end of the queue.
- **One 64-bit store** publishes both halves of the pair together, so no reader sees half an entry ([[CUDA Memory Model and Atomics]]).

**Why exactly N threads.** A node with $c$ children turns one entry into $c$. The queue ends up holding one entry per leaf, so $N$ triangles in single-triangle leaves need exactly $N$ positions and $N$ threads. No separate "are we done" counter is needed. This stops being true if leaves can hold several triangles. Then fewer entries appear than there are threads, and the leftover threads need another way to stop.

**Why the ticket matters.** The first value at position $i$ always comes from a thread at a lower position. If threads with high positions filled the GPU first, they would wait for one that has not started, and CUDA promises no launch order ([[Forward Progress and Inter-Block Synchronization]]). The paper says work groups "must start execution in order", or that an atomic counter must number them as they start.

**Check.** This note ran the scheme on a CPU, with 512 emulated lanes on 8 operating-system threads. In 20 runs over two scenes it always produced the same set of nodes as a serial collapse, and the queue ended at exactly $N$. It was not run on a GPU. A related pattern, with its own ways to deadlock, is in [[GPU-Resident Task Schedulers]].

**What waiting costs.** The number of wide levels still sets a floor. For 221,772 triangles the test tree had ten:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Nodes | 1 | 8 | 16 | 128 | 1,024 | 7,992 | 36,982 | 22,601 | 3,372 | 22 |

For the first four or five levels almost every thread has nothing to do. In an idealized model where all threads act in lockstep, 4,096 resident threads spend 21% of their checks on empty entries, and 262,144 threads spend 96%. The larger number still finishes in fewer rounds (11 against 78).

### Why Half the Slots Stay Empty

Greedy fills the top nodes completely. Whatever is left ends at the bottom, in nodes with few triangles.

**By hand.** Eight triangles in a balanced binary tree, four children per node:

- **From the top:** the root opens both children and gets four, each a pair of triangles. That makes 5 nodes with 4, 2, 2, 2 and 2 children. Average 2.4.
- **From the bottom** (next section)**:** two nodes with four triangles each, and a root with two children. That makes 3 nodes, average 3.3.

The bottom holds most of the nodes, so its slack dominates the count. In the larger test, 41% to 42% of greedy nodes had just two children, and only 21% were full.

### Collapse From the Bottom

Barbier and Paulin turn the direction around. Every node carries a short list of **references**, the things that its future wide parent will have to point to. The list holds at most half of $K$, so 4 for 8-wide trees.

1. A triangle's list is itself.
2. At an inner node, join the lists of both children.
3. **If the joined list has at most 4 entries,** pass it up. This node disappears.
4. **If it has more,** write a wide node with these entries as children. The list passed up is now one entry: the new node.
5. At the root, always write a node.

**Why it guarantees fuller nodes.** Two lists of at most 4 that together exceed 4 hold between 5 and 8. So every wide node except the root has at least five children.

**What it gives up.** It never looks at box sizes. Greedy spends its freedom near the root, where boxes are large and every search passes. This method spends it at the bottom, and its nodes near the root may be half empty.

### Fused - Never Write the Binary Tree

The bottom-up rule only needs the two things being merged. That is exactly what a PLOC-style builder has in hand. So the fused builder lets each *cluster* carry its reference list. When two clusters merge, it joins the lists and writes a wide node if needed. A cluster that used to store two child indices now stores four references.

**A nudge toward full nodes.** Merging lists of 2 and 2 gives 4, which can later pair up to a full 8. Merging 3 and 1 also gives 4, but 3 and 2 closes a node early with five. So the builder multiplies the distance between clusters with different list lengths by 1.3. For 4-wide trees this cuts trace time by 12%, for 8-wide trees by about 1%.

**Finishing up.** The fused kernel leaves topology only. A second pass reserves neighboring places for each node's children, and a third writes the 80-byte nodes with 8-bit boxes. The pass that numbers the nodes uses atomic counters, so the order in memory changes from run to run.

**Order in memory matters.** The authors also place the top levels in breadth-first order, using one thread block with a queue in shared memory. It costs about 1% of the build and speeds tracing by up to 19% for 4-wide and 10% for 8-wide trees.

**Results on an RTX 3090, 8-wide** ([Table 1 of the paper](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf)). Trace is one bounce ray per pixel at 1920 × 1080:

| Scene | Triangles | Build: H-PLOC, then top-down | Build: fused | Trace: top-down | Trace: fused |
|---|---|---|---|---|---|
| Bistro Exterior | 2.8 million | 6.8 ms | **4.7 ms** | **7.8 ms** | 9.4 ms |
| Hairball | 2.9 million | 7.0 ms | **4.5 ms** | 8.9 ms | **8.6 ms** |
| Rungholt | 5.8 million | 12.5 ms | **8.7 ms** | **2.1 ms** | 2.7 ms |
| San Miguel | 10 million | 22.9 ms | **15.1 ms** | **5.3 ms** | 6.8 ms |
| Powerplant | 12.8 million | 28.0 ms | **17.6 ms** | **10.0 ms** | 11.6 ms |
| Moore Lane House | 15.2 million | 35.2 ms | **22.8 ms** | **4.1 ms** | 5.1 ms |

### The Best Possible Collapse

Given one binary tree, dynamic programming finds the wide tree with the lowest SAH. For every binary node $n$ and every $i$ from 1 to 7, store $C(n, i)$: the lowest cost of covering everything below $n$ with at most $i$ wide subtrees. Then

$$C(n, 1) = \min\big(\text{one leaf},\ \ \text{area}(n) + D(n, 8)\big)$$

$$C(n, i) = \min\big(D(n, i),\ C(n, i-1)\big), \qquad D(n, j) = \min_{0<k<j} \big[ C(n_L, k) + C(n_R, j-k) \big]$$

In plain words: $D$ tries every way to share $j$ slots between the left and right child. A node that becomes a wide node pays its own area and gets eight slots to hand out. The formulas are from [Ylitie and others](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf), written here with a node cost of 1. The "one leaf" option allows up to three triangles.

One pass from the leaves up fills the table, and one from the root down reads off the choices. Compared with simpler collapses of the same trees, theirs averaged 7.5 children per node, traced 1% to 10% faster, and used 1.38 to 1.54 times less memory.

**Could it run on a GPU?** The upward pass has the same shape as a refit: a node waits for both children, then does a small fixed amount of arithmetic. So nothing seems to forbid it, but it stores seven costs and their choices per binary node. None of the sources read for this note times one on a GPU.

### Which Slot Each Child Gets

Compressed 8-wide nodes save the per-ray sort by putting each child in the slot that matches its corner of the parent box. The builder has to choose those slots. For child center $\mathbf{c}$, parent center $\mathbf{p}$ and slot $s$ with corner direction $\mathbf{d}_s = (\pm1, \pm1, \pm1)$:

$$\text{cost}(c, s) = (\mathbf{c} - \mathbf{p}) \cdot \mathbf{d}_s$$

Pick the assignment with the smallest total. Trying all $8! = 40{,}320$ orders is too slow, so there are two practical ways:

- **Auction algorithm:** finds the optimum. Ylitie and others use it.
- **Greedy:** take the cheapest cell of the 8 × 8 table, cross out its row and column, repeat.

They measured greedy at 98.8% to 99.8% of the auction's speed, and random slots at 72% to 79%. So a GPU builder can use greedy and lose almost nothing.

Barbier and Paulin skip slots and sort children by distance during the search. They found that faster in their tracer. Overlap queries need no order at all, so [[8-Wide BVHs for Collision and Overlap Queries|a collision tree]] can leave this step out.

### A Small Test - Six Ways to Build

This note built both kinds of tree on the CPU and counted work. The scenes are 120 bumpy spheres in a room (221,772 triangles) and 300 clouds of thin, randomly turned slivers (300,000). Each got 100,000 rays that start on surfaces in random directions, and box-overlap searches for every third triangle. Leaves hold one triangle, children are visited in distance order, and boxes are uncompressed. All trees returned the same hits. These are counts, not GPU timings.

**Spheres:**

| Builder | Wide nodes | Average children | Levels | Nodes per ray | Nodes per overlap search |
|---|---|---|---|---|---|
| LBVH, greedy | 68,271 | 4.3 | 10 | 18.2 | 17.5 |
| H-PLOC, every third level | 74,289 | 4.0 | 12 | 17.3 | 17.8 |
| H-PLOC, greedy | 72,146 | 4.1 | 10 | **15.9** | 16.3 |
| H-PLOC, optimal | 44,007 | 6.0 | 12 | **15.9** | **15.3** |
| Fused, no nudge | 44,308 | 6.0 | 18 | 20.8 | 19.2 |
| Fused, 1.3 nudge | **40,277** | **6.5** | 14 | 20.1 | 17.7 |

**Slivers:**

| Builder | Wide nodes | Average children | Levels | Nodes per ray | Nodes per overlap search |
|---|---|---|---|---|---|
| LBVH, greedy | 92,425 | 4.3 | 9 | **37.6** | **8.6** |
| H-PLOC, every third level | 100,331 | 4.0 | 9 | 40.0 | 9.6 |
| H-PLOC, greedy | 97,195 | 4.1 | 9 | 39.1 | 9.3 |
| H-PLOC, optimal | 77,132 | 4.9 | 10 | 38.0 | 9.2 |
| Fused, no nudge | 63,374 | 5.7 | 15 | 50.8 | 12.2 |
| Fused, 1.3 nudge | **55,829** | **6.4** | 14 | 50.4 | 12.3 |

- **Fill matches the published trees.** Barbier and Paulin report 4.1 for top-down and 6.4 for their method.
- **Fuller is not faster.** The fused trees have the fewest nodes and the most visits: 26% to 29% more per ray than greedy, and 8% to 32% more per overlap search.
- **Optimal mostly saves memory.** Visits barely change, but the tree shrinks by 21% to 39%.
- **Cutting every third level is a poor deal.** It ignores box sizes and costs 2% to 9% more visits than greedy.
- **On thin slivers LBVH was as good as H-PLOC.** The likely reason is that the boxes of turned slivers overlap whatever you do.

**Slots,** on the greedy H-PLOC trees, nodes per ray:

| Order | Spheres | Slivers |
|---|---|---|
| Sorted by distance | 15.9 | 39.1 |
| Slots, best assignment | 17.9 | 40.0 |
| Slots, greedy assignment | 18.3 | 40.2 |
| Slots, order left by the collapse | 21.2 | 43.5 |
| Slots, random | 22.7 | 46.4 |

### When a Faster Build Pays

Compare two builders by build time plus search time. The better tree catches up after

$$R^{*} = \frac{\Delta T_\text{build}}{\Delta t_\text{ray}}$$

rays per rebuild, where $\Delta T_\text{build}$ is the time the fast builder saves and $\Delta t_\text{ray}$ is the extra time per ray on its tree. This is the same idea as Karras and Aila's plots, which add the build to the time for a given number of rays per frame ([paper](https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf)).

**Worked example, San Miguel.** The fused build saves $22.9 - 15.1 = 7.8$ ms. Each batch of 2.07 million rays then takes $6.8 - 5.3 = 1.5$ ms longer. The saving lasts for $7.8 / 1.5 = 5.2$ batches, or 10.8 million rays, about one per triangle.

This note's arithmetic for the others, from the rounded table above:

| Scene | Break-even rays | Per triangle |
|---|---|---|
| Bistro Exterior | 2.7 million | 1.0 |
| Rungholt | 13 million | 2.3 |
| San Miguel | 10.8 million | 1.1 |
| Powerplant | 13.5 million | 1.1 |
| Moore Lane House | 26 million | 1.7 |
| Hairball | None: the fused tree was also faster to trace | |

So one bounce per pixel favors the fused build. The authors report the same trend: still ahead at four rays per pixel except on Bistro, and at eight only on large scenes.

**The same logic favors LBVH at low ray counts.** With top-down collapsing in both cases, LBVH had the lower build-plus-trace time in five of the six scenes at one ray per pixel.

**Is collapsing worth it at all?** Count bytes for the greedy tree. Conversion reads each 64-byte binary node once, writes the 80-byte wide nodes, and touches the queue. That is about 106 bytes per triangle in both test scenes. A single ray or overlap search on the spheres then reads about 2,070 bytes less than on the binary tree. In bytes, the conversion is repaid after one search per 20 triangles, and on the slivers one overlap search per 10. Self-collision does one search per triangle or more. What this leaves out is waiting, launches, decoding and the few extra visits from 8-bit boxes, so treat it as a reason to measure and not as a result.

### Choosing

```mermaid
flowchart TD
    A["Need a wide BVH"] --> B{"Rebuilt how often?"}
    B -- "once, or rarely" --> C["Best binary tree you can afford,<br/>optimal collapse"]
    B -- "every few frames or more" --> D{"More than about 2 rays<br/>per triangle per rebuild?"}
    D -- "yes" --> E["H-PLOC, then<br/>greedy top-down"]
    D -- "no" --> F["Fused builder, or<br/>LBVH plus top-down"]
    B -- "every step, same mesh" --> G["Refit, and rebuild<br/>when it goes stale"]
```

Two shortcuts skip collapsing altogether:

- **Group the sorted list in eights.** No links, no binary tree, and a trivial build. [[8-Wide BVHs for Collision and Overlap Queries]] measured about 1.5 times the node reads of a collapsed tree.
- **Let the driver do it.** With ray tracing hardware the node format is fixed and often secret, so you call the vendor's builder ([[Ray-Tracing-Core Collision Detection]]).

## ***Where It Is Now***
---
*As of December 2026, H-PLOC with a greedy top-down conversion is the common recipe in public code. Fused building is published but did not turn up in any of the libraries checked here.*

| System | Binary stage | How it gets wide nodes |
|---|---|---|
| Mesa RADV (Vulkan driver for AMD) | H-PLOC for scene-level trees, merged Jan 18, 2026 ([Phoronix](https://www.phoronix.com/news/RADV-Vulkan-Driver-HPLOC-Valve)) | Greedy by surface area. Threads wait for their parent to publish an address. 4-wide, or 8-wide on RDNA 4 with teams of eight lanes ([4-wide](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.comp), [8-wide](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp)) |
| HIPRT (AMD) | H-PLOC as the "balanced" option ([2026 report](https://arxiv.org/pdf/2603.00292)) | Converted afterwards; one launch per level in the 2024 slides |
| cuBQL (NVIDIA) | Spatial median, sorted-key or SAH builders ([README](https://github.com/NVIDIA/cuBQL)) | Every $\log_2 K$-th binary level becomes a wide node. No surface areas involved ([source](https://raw.githubusercontent.com/NVIDIA/cuBQL/main/cuBQL/builder/cuda/wide_gpu_builder.h)) |
| OptiX, vendor drivers | Not public | Not public |

- **Scene-level trees gained most in games.** The RADV change saves roughly 1 ms per frame and is reported to make Cyberpunk 2077 about 5% faster, a tree that games usually rebuild every frame.
- **Small builds are now about overhead.** A November 2026 change in a Mesa fork for Apple GPUs merges the steps for trees of up to 256 leaves into one launch. It gained about 12% at that size and nothing at 65,536 ([pull request](https://github.com/aurora-silicon/mesa/pull/870)). See [[Kernel Launch Internals and Launch Overhead]].
- **Rotated boxes as a last pass.** An AMD team builds an 8-wide tree with H-PLOC and top-down widening, then lets each node pick one of 104 rotations for its children's boxes. On an RX 9070 XT the build takes 8% to 18% longer. Bounce rays trace 32% faster on average ([2025 paper](https://arxiv.org/pdf/2506.22849)).
- **Merged nodes.** A 2026 paper lets several half-empty nodes share one memory block. With a greedy collapse into blocks for seven children, that raises the average from about 4.0 to 5.2. Its trace results come from a simulator and its build times from a CPU ([paper](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf)).
- **Repair instead of rebuild.** Barbier's thesis (March 2026) adds a method that restructures a sampled set of small subtrees of a wide tree in parallel. Only its introduction could be read here, so no numbers ([thesis record](https://theses.fr/2026UTLSS039/abes)). The idea, and a test of it against periodic rebuilds, is in [[Treelet Restructuring and Partial BVH Repair on GPUs]].
- **Memory still varies widely.** For the same 1.75-million-triangle scene, one test in March 2025 found 18.8 bytes per triangle on an RTX 5070 and 47.9 on a Radeon 9070 ([zeux.io](https://zeux.io/2025/03/31/measuring-acceleration-structures/)). Triangle storage is part of that, not only node fill ([[Leaf Packing and Triangle Pairs in GPU BVHs]]).

## ***Trade-offs & Open Problems***
---
*A builder can be fast, make compact trees, or make trees that are quick to search. None of these methods manages all three.*

| Method | Build speed | Memory | Search speed | Catch |
|---|---|---|---|---|
| Greedy from the top | Medium | High | Good | Reads the binary tree again, level by level |
| Every $k$-th level | Medium | High | Fair | Ignores box sizes |
| Optimal | Slow in published form | Low | Best | Table per node; no GPU timing found |
| Bottom-up, fused | Fast | Low | 22% slower on average (8-wide) | Half-empty nodes near the root |
| Groups of eight | Fastest | Lowest | Worst | Quality depends on the sort alone |

- **Can the top be fixed cheaply?** The fused method loses because of its first few levels, which hold few nodes. Rebuilding only those from the top looks attractive. This is this note's suggestion, and no test of it was found.
- **Run-to-run differences.** Atomic counters hand out addresses in arrival order. The tree is the same, but its layout is not, and any query that reports hits in visiting order can change with it ([[Deterministic and Batch-Invariant Kernels]]). A prefix sum per level gives fixed addresses at the price of more launches ([[Parallel Reduction and Scan]]).
- **Waiting threads take space.** Idle lanes hold registers and slots that other kernels could use. Teams of eight lanes per node waste less than one thread per triangle, but make every small node occupy a full team.
- **Break-evens move.** The figures above are for software tracing on one 2020 GPU. Faster search, as with ray tracing hardware, makes the build a larger share and pushes the break-even toward faster builds.
- **Refitting undoes some of the work.** Slots and boxes were chosen for the first frame. How quickly a refit wide tree goes stale is measured in [[8-Wide BVHs for Collision and Overlap Queries]].

## ***Resources***
---
*Read the H-PLOC paper first for the binary stage and the queue, then Barbier and Paulin for the argument against a separate collapse.*

- [Benthin and others, H-PLOC](https://gpuopen.com/download/publications/HPLOC.pdf) (PACMCGIT, July 2024): the single-launch binary builder, the conversion queue, time per phase.
- [Barbier and Paulin, Fused Collapsing for Wide BVH Construction](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf) (HPG 2025): bottom-up collapsing, the fused builder and all RTX 3090 timings used here.
- [Ylitie, Karras and Laine](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf) (HPG 2017): optimal collapse, slot assignment, comparison of collapse methods.
- [Meister and others, A Survey on Bounding Volume Hierarchies for Ray Tracing](https://meistdan.github.io/publications/bvh_star/paper.pdf) (2021): history of collapsing methods.
- [Karras and Aila, Fast Parallel Construction of High-Quality BVHs](https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf) (HPG 2013): judging builders by build plus trace time.
- [Mesa's 4-wide](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.comp) and [8-wide encoders](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp): short, readable production shaders. Read from Google's copy of the Mesa tree, which may lag behind.
- [cuBQL's wide builder](https://raw.githubusercontent.com/NVIDIA/cuBQL/main/cuBQL/builder/cuda/wide_gpu_builder.h): the simplest collapse, in CUDA.
- [HIPRT slides](https://meistdan.github.io/publications/hiprt/slides.pdf), [2026 HIP ray tracing report](https://arxiv.org/pdf/2603.00292) and [HIPRT page](https://gpuopen.com/hiprt/): AMD's library. The page dates version 3.2.0 to December 2026, although [Phoronix](https://phoronix.com/news/AMD-HIPRT-3.2) reported its release on October 21. It says nothing about the conversion step.
- [DOBB-BVH](https://arxiv.org/pdf/2506.22849) (2025) and [Merged Nodes](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf) (HPG 2026): two extra passes on finished wide trees.
- [Phoronix on RADV and H-PLOC](https://www.phoronix.com/news/RADV-Vulkan-Driver-HPLOC-Valve), the [small-build pull request](https://github.com/aurora-silicon/mesa/pull/870) and [zeux.io on memory](https://zeux.io/2025/03/31/measuring-acceleration-structures/): practice in drivers.
- **Not read:** the full text of [Barbier's thesis](https://theses.fr/2026UTLSS039/abes), because its host refused the download.
- The counts in the test section and the queue check come from this note's own CPU model in C++, with synthetic scenes. Its H-PLOC runs one step at a time, so ties may fall differently than on a GPU.

## ***Related Notes***
---
*How these trees are searched, where they are used, and the parallel patterns the builders rely on.*

- [[Short Stacks and Wide BVH Traversal on GPUs]] — The 80-byte node and the search that this builder feeds.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Wide trees without links, and refit cost.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Changing the sort key so that layers separate at a chosen level.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — The older way to a good tree, now a way to repair one.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — What sits in the leaves, and how pairing shrinks the input of every build phase.
- [[Leaf Size for Overlap and Contact Queries]] — Turning small subtrees into leaves for contact queries.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The binary alternative that needs no collapse.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the binary stage in detail.
- [[Ray-Tracing-Core Collision Detection]] — Trees built by the driver, and when to rebuild them.
- [[GPU-Resident Task Schedulers]] — Work queues that grow while a kernel runs.
- [[Recursive and Adaptive Algorithms on GPUs]] — Level-by-level launches against queues.
- [[Forward Progress and Inter-Block Synchronization]] — Why waiting on another thread is only safe with a ticket.
- [[CUDA Memory Model and Atomics]] — Publishing an entry safely to a waiting thread.
- [[Warp Divergence and Warp-Level Primitives]] — One warp working on one cluster list.
- [[Sorting and Hashing on GPUs]] — The sort that every fast builder starts with.
- [[Parallel Reduction and Scan]] — Fixed addresses instead of atomic counters.
- [[Kernel Launch Internals and Launch Overhead]] — Why fewer launches help small trees.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Overlap searches that run on these trees.
- [[Meshlet and Vertex Compression for GPU Kernels]] — How to store the triangles below the tree in 3 to 8 bytes each.
