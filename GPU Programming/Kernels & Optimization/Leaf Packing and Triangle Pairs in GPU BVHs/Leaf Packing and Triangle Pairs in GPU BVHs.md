---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - ray-tracing
  - data-layout
  - compression
aliases:
  - Triangle Pairs
  - Triangle Pairing
  - Quadification
  - Primitive Node
  - Primitive Block
  - Leaf Size
  - Multi-Triangle Leaves
status: complete
sources:
  - https://gpuopen.com/download/publications/HPLOC.pdf
  - https://gpuopen.com/download/HIPRT-paper.pdf
  - https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf
  - https://www.sci.utah.edu/~wald/Publications/2018/clbvh/clbvh.pdf
  - https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf
  - https://gpuopen.com/download/DGF.pdf
  - https://zeux.io/2025/03/31/measuring-acceleration-structures/
  - https://old.chipsandcheese.com/?p=35892
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/README.md
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.h
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp
  - https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/radv_acceleration_structure.c
  - https://docs.mesa3d.org/relnotes/26.0.0.html
  - https://www.phoronix.com/news/RADV-RDNA4-Tri-Pair-Compress
  - https://arxiv.org/pdf/cs/0405036
  - https://patents.justia.com/patent/20240428503
  - https://arxiv.org/pdf/2506.22849
  - https://devblogs.microsoft.com/directx/clas-ptlas-preview/
  - https://gpuopen.com/learn/introducing-amd-dgf-supercompression
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Shared Corners|Shared Corners]]
    - [[#How Many Triangles Can Be Paired|How Many Triangles Can Be Paired]]
    - [[#Two Ways to Price a Leaf|Two Ways to Price a Leaf]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Pairing Before the Build|Pairing Before the Build]]
    - [[#A Pairing Kernel|A Pairing Kernel]]
    - [[#Pairing While Collapsing|Pairing While Collapsing]]
    - [[#Inside a 128-Byte Block|Inside a 128-Byte Block]]
    - [[#Filling the Block|Filling the Block]]
    - [[#Sharing a Block Between Leaves|Sharing a Block Between Leaves]]
    - [[#A Small Test - Six Leaf Designs|A Small Test: Six Leaf Designs]]
    - [[#How Big Should a Leaf Be|How Big Should a Leaf Be]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most work on search trees is about the inner nodes. Once those are compressed, the triangles at the bottom take most of the memory. This note is about storing them well.*

- **Two triangles that share an edge need four corners, not six.** Pairing them first also gives the tree builder 20% to 50% fewer items ([Benthin and others, 2024](https://gpuopen.com/download/publications/HPLOC.pdf)).
- **Half is the limit.** On a closed mesh every triangle can find a partner in theory. In this note's test, a search inside each warp of 32 triangles paired 88% to 96% of them.
- **Pairing depends on order.** With the same mesh in shuffled order, the same search found almost no pairs. Sorting along a space-filling curve first fixed that.
- **Larger blocks go further.** AMD's RDNA 4 can hold up to 16 triangles in one 128-byte node, with shared corners stored once.
- **Whether big leaves pay depends on how you count.** If each triangle costs its own bytes, two per leaf was best in the test. If a leaf is one fixed-size read, fuller was better, at the price of four times as many triangle tests.
- **Loose triangles gain little.** For slivers with no shared edges, fuller blocks saved memory but made every ray read slightly more.

## ***The Problem***
---
*A good inner node now costs about 8 bytes per triangle. A plainly stored triangle costs 48. So the leaves are where the memory is.*

A **bounding volume hierarchy (BVH)** is a tree of boxes around objects. Its inner nodes hold boxes. Its **leaves** hold triangles, or point to them.

[[Short Stacks and Wide BVH Traversal on GPUs]] describes an 80-byte node with eight compressed boxes. Its authors list the size of the nodes for San Miguel, a scene with 10.5 million triangles, as 8.1 bytes per triangle. The triangles come on top, as three corners in 32-bit floats, padded to 48 bytes each ([Ylitie and others, 2017](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).

**Worked example.** For 10.5 million triangles:

| Part | Bytes per triangle | Total | Share |
|---|---|---|---|
| Inner nodes | 8.1 | 85 MB | 14% |
| Triangles | 48 | 504 MB | 86% |

In plain words: even a perfect inner node could save only 14% now.

There are two things to improve:

1. **Bytes per triangle.** Neighboring triangles share corners, so storing each corner once saves space.
2. **Triangles per leaf.** More triangles per leaf means fewer leaves, and so fewer inner nodes. But a ray that reaches a leaf must test everything in it.

## ***Foundations***
---
*Three ideas are enough: how corners are shared, how many partners a mesh has to offer, and how to judge the cost of a leaf.*

### Shared Corners

Take a connected patch of $T$ triangles without holes, with $B$ edges on its outer border. It has

$$V = \frac{T + B}{2} + 1$$

corners. This follows from Euler's formula for flat graphs. At 12 bytes per corner:

| Patch | $T$ | $B$ | Corners $V$ | Bytes per triangle |
|---|---|---|---|---|
| One triangle | 1 | 3 | 3 | 36 |
| Pair sharing an edge | 2 | 4 | 4 | 24 |
| Closed fan around one corner | 6 | 6 | 7 | 14 |
| Compact patch | 16 | 10 | 14 | 10.5 |
| Very large patch | large | small next to $T$ | about $T/2$ | 6 |

The first step, from one to two, saves a third. Later steps save less each time, and a compact patch does better than a long strip.

### How Many Triangles Can Be Paired

Draw a dot for each triangle and a line for each shared edge. Pairing triangles means choosing lines so that no dot is used twice. This is a **matching** ([[Parallel Graph Coloring, MIS and Matching on GPUs]]).

On a closed surface every triangle has exactly three neighbors. A theorem by Petersen from 1891 says that such a graph always has a **perfect matching**, one that leaves nobody out. Gopi and Eppstein use this to turn meshes into a single strip ([paper](https://arxiv.org/pdf/cs/0405036)).

So the best possible result is $N/2$ pairs from $N$ triangles. That is why no pairing step can remove more than 50% of the items. Real meshes with borders, seams and loose parts do worse.

### Two Ways to Price a Leaf

The **surface area heuristic (SAH)** estimates the cost of a tree. A ray that enters the whole scene also enters a box $n$ with a chance of about $\text{area}(n) / \text{area}(\text{root})$. For leaves there are two versions:

**Pay per triangle.** With $c$ for one triangle test, measured in node visits, and $T_n$ triangles in leaf $n$:

$$\text{cost}(n) = \text{area}(n) \cdot c \cdot T_n$$

**Pay per block.** If triangles come in fixed blocks of $s$ bytes, the ray reads the whole block however full it is. With $B_n$ blocks in the leaf:

$$\text{cost}(n) = \text{area}(n) \cdot s \cdot B_n$$

The second form is the memory-based SAH from a 2026 paper. It argues that the cost of visiting a block "is not directly proportional to the number of triangles it contains" ([Merged Nodes](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf)).

**The two disagree.** Take a binary node with area $A$ and two leaves with areas $A_1$ and $A_2$, whose triangles would fit in one block. Let nodes and blocks both be 128 bytes:

- **Keep it split:** $128A + 128A_1 + 128A_2$
- **Merge into one leaf:** $128A$

Merging always wins. Per triangle it might not, because the merged leaf tests all triangles for every ray that enters $A$.

## ***How We Got Here***
---
*Leaves grew and shrank with the hardware. CPUs liked four triangles, early GPU code liked one or two, and ray tracing units brought fixed-size blocks.*

- **CPU vector units.** Intel's Embree library by default aims for four triangles per leaf in its 8-wide trees, stored so that one vector instruction can test all four ([Benthin and others, 2018](https://www.sci.utah.edu/~wald/Publications/2018/clbvh/clbvh.pdf)).
- **2017, small leaves on GPUs.** Ylitie and others allow up to three triangles per leaf and average 1.56. Their older baseline averaged 3.48. The smaller leaves meant 1.15 to 1.34 times fewer triangle tests ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).
- **Pairs in hardware.** AMD's RDNA 2 and RDNA 3 have a 64-byte triangle node that holds two triangles if they share an edge ([Chips and Cheese](https://old.chipsandcheese.com/?p=35892)). Intel's hardware has the same idea under the name QuadLeaf ([zeux.io](https://zeux.io/2025/03/31/measuring-acceleration-structures/)).
- **2024, pairing as a build phase.** H-PLOC's authors call it **quadification** and run it before the sort. HIPRT, AMD's ray tracing library, does it inside a warp ([paper](https://gpuopen.com/download/HIPRT-paper.pdf)).
- **2024, dense blocks.** AMD publishes DGF, a format with up to 64 triangles and 64 corners in 128 bytes ([paper](https://gpuopen.com/download/DGF.pdf)).
- **2025, RDNA 4.** Its 128-byte **primitive node** holds a variable number of pairs, at most eight.
- **2026, filling the blocks.** The Merged Nodes paper observes that a common design holds only 1.25 to 1.33 triangles per block, and builds trees around full blocks instead.

## ***How It Works***
---
*There are three moments to group triangles: before the tree is built, while it is made wide, or at the end when blocks are written. They can be combined.*

```mermaid
flowchart LR
    A["Triangles"] --> B["Pair neighbors<br/>inside a warp"]
    B --> C["Sort and build<br/>a binary tree"]
    C --> D["Make it wide,<br/>pair leaves that meet<br/>in one node"]
    D --> E["Pack leaves into<br/>128-byte blocks"]
```

### Pairing Before the Build

Every later phase works on items. With pairs, there are fewer items to sort, cluster and collapse.

In the H-PLOC paper's words, pairing cuts the number of items "by 20-50%", and the build time after that step by typically 10% to 60%, depending on the builder. The step has a price too. On a Radeon 7900 XT ([Table 1](https://gpuopen.com/download/publications/HPLOC.pdf)):

| Scene | Triangles | Pairing | Whole H-PLOC build | Share |
|---|---|---|---|---|
| Sponza | 0.3 million | 0.19 ms | 0.74 ms | 26% |
| Hairball | 2.9 million | 0.6 ms | 2.65 ms | 23% |
| Bistro | 3.8 million | 1.3 ms | 4.38 ms | 30% |
| San Miguel | 10 million | 2.3 ms | 11.45 ms | 20% |
| Powerplant | 12.7 million | 2.5 ms | 12.71 ms | 20% |

HIPRT looks for partners only among the triangles in one warp. That works if "the order of triangles is not completely random". It reports about 30% fewer items on average ([paper](https://gpuopen.com/download/HIPRT-paper.pdf)).

**Finding partners in the whole mesh** is a sorting problem. Write each triangle's three edges as keys, sort them, and equal keys end up side by side ([[Sorting and Hashing on GPUs]]). A 2024 patent application sorts edges by the size of their box, largest first, and pairs triangles greedily when the same edge appears twice within a small window ([text](https://patents.justia.com/patent/20240428503)). It handles any input order, but sorts three keys per triangle.

### A Pairing Kernel

One lane holds one triangle. The rule is **mutual best choice**:

1. Each free triangle looks at the other 31 and picks the free one that shares an edge and gives the smallest joint box.
2. If two triangles pick each other, they become a pair.
3. Repeat for the ones left over.

```cuda
int lane = threadIdx.x & 31, partner = -1;            // tri: corner ids and positions
for (int round = 0; round < 3; round++) {
  float bestArea = INFINITY; int best = -1;
  for (int k = 1; k < 32; k++) {
    int j = (lane + k) & 31;
    Tri o   = shuffleTri(tri, j);                     // twelve 4-byte __shfl_sync calls
    int  op = __shfl_sync(~0u, partner, j);           // is lane j already taken?
    if (partner < 0 && op < 0 && sharesEdge(tri, o)) {
      float a = jointBoxArea(tri, o);
      if (a < bestArea || (a == bestArea && keyOf(lane, j) < keyOf(lane, best)))
        { bestArea = a; best = j; }
    }
  }
  int back = __shfl_sync(~0u, best, best < 0 ? lane : best);   // whom did my choice choose?
  if (best >= 0 && back == lane) partner = best;
}
bool keep = partner < 0 || lane < partner;            // the lower lane writes the pair
```

- **The inner loop** lets every lane see every other lane without touching memory ([[Warp Divergence and Warp-Level Primitives]]).
- **`sharesEdge`** is true if two of the three corner ids are equal.
- **`keyOf(a, b)`** is any number that is the same for both orders and differs between pairs, like $32 \cdot \min + \max$. It breaks ties the same way for both sides. Without it, equal areas can form a ring in which nobody is chosen back.
- **`back`** makes the choice mutual. No atomics are needed, because each lane writes only its own `partner`.
- **`keep`** marks one lane per pair. A prefix sum over these flags then compacts the list ([[Parallel Reduction and Scan]]).

**A cheaper version.** Each round sends about 13 values to 31 lanes, or 403 shuffles. In a clean mesh a triangle has at most three edge neighbors. So send only the three ids first, remember the matches in a 32-bit mask, and fetch the rest just for those lanes.

This kernel was not compiled or run on a GPU. The note ran the same rule on a CPU, on 120 bumpy spheres (221,772 triangles):

| Where partners are sought | Paired after round 1 | Round 2 | Round 3 | Until nothing changes | Items removed |
|---|---|---|---|---|---|
| Warp of 32, mesh order | 83% | 93% | 96% | 96% | 48% |
| Warp of 32, sorted along a curve | 78% | 86% | 88% | 88% | 44% |
| Warp of 32, shuffled order | 0% | 0% | 0% | 0% | 0% |
| Whole mesh | 82% | 93% | 96% | 97% | 48% |

- **Three rounds are enough.** More rounds add at most one point.
- **Good mesh order is as good as a global search.** Exported meshes often have it, but nothing guarantees it.
- **Bad order is a silent failure.** The tree is still correct, just larger and slower. Sorting first costs a few points against good mesh order but protects from that.
- **A greedy rule does not reach the perfect matching.** It stops at 97%, because some triangles end up with all neighbors taken.

### Pairing While Collapsing

A wide builder replaces a node by its children until eight slots are filled ([[Wide BVH Construction on GPUs]]). Leaves that end up in the same wide node are close together, so they can be paired there. A 2025 paper names both options: pairing beforehand, or "during the BVH widening phase by merging two leaf nodes enclosed by a single interior node" ([DOBB-BVH](https://arxiv.org/pdf/2506.22849)).

Mesa's driver for RDNA 4 does it this way, in two steps ([source](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp)):

1. When a binary node is opened and both its children are triangles, they stay together in one slot.
2. At the end, triangles in the node that are still alone are joined with another one, if there is one.

**It asks for no shared edge.** Any two triangles may form a pair. So it also works on loose triangles. But the binary builder has already handled every triangle separately, so nothing is saved in the earlier phases.

**It is switched off for trees that will be updated.** The driver skips pairing if the application allowed refits ([source](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/radv_acceleration_structure.c)). No reason is given there. One effect is easy to see, though: two triangles without a common edge can drift apart, and their joint box then grows.

### Inside a 128-Byte Block

RDNA 4's primitive node packs fields bit by bit. The layout is documented in [Mesa's notes](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/README.md):

| Part | Bits | Meaning |
|---|---|---|
| Header | 52 | Widths of all other fields, number of pairs |
| Prefixes | varies | Leading bits that all x values share, same for y and z |
| Corners | $V \times (b_x + b_y + b_z)$ | Only the bits that differ |
| Triangle and geometry ids | varies | First one in full, later ones may store only their low bits |
| Pair descriptions | 29 each | Three 4-bit corner numbers per triangle, and flags |

**Two kinds of bits are dropped.** Nearby corners have equal sign, exponent and leading digits. These go into the prefix once. And if coordinates were rounded to a grid, they end in zeros, which are not stored at all. For one axis,

$$b_x = 32 - \text{shared leading bits} - \text{common trailing zeros}$$

Corner numbers have four bits, so a node can name at most 16 corners.

**Worked example.** A closed fan of six triangles with seven corners, full 32-bit coordinates, and nothing saved by prefixes. Take 20 bits for the first id and 6 for each of the other five:

$$52 + 7 \cdot 96 + (20 + 5 \cdot 6) + 3 \cdot 29 = 861 \text{ bits}$$

A node has 1,024, so it fits, at 21 bytes per triangle. Now add two triangles and two corners:

$$52 + 9 \cdot 96 + (20 + 7 \cdot 6) + 4 \cdot 29 = 1{,}094 \text{ bits}$$

That is 70 too many. If the corners share just three leading bits on each axis, the prefix saves $3 \cdot 3 \cdot 8 = 72$ bits, and it fits after all. For 16 triangles with 14 corners, each axis has to come down to about 14 bits.

**Decoding is awkward.** Nothing sits at a fixed place, so the hardware must read the header before it knows where the rest begins ([Chips and Cheese](https://old.chipsandcheese.com/?p=35892)). In a CUDA kernel the same layout would cost many shifts per triangle.

### Filling the Block

The simplest builder rule goes from the leaves up:

1. Every triangle, or pair, starts as a leaf.
2. If both children of a binary node are leaves and their triangles together fit in one block, make the node a leaf.
3. Then collapse what is left into wide nodes as usual.

"Fit" has to be computed: count distinct corners, find the shared bits, add up the fields. The Merged Nodes paper does the same check, and gives a subtree that does not fit an infinite cost as a leaf ([paper](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf)).

**It pays to clean up coordinates first.** In this note's test, only the coordinates changed from row to row:

| Coordinates of the spheres | Triangles per block | Total bytes per triangle |
|---|---|---|
| Full 32-bit floats | 6.6 | 25.5 |
| Rounded to 1/1024 m | 9.8 | 17.1 |
| Converted to 16-bit floats | 10.7 | 15.6 |

Rounding must happen once, for the whole mesh. If each block rounded on its own, two blocks could place the same corner differently and open a crack. [[Meshlet and Vertex Compression for GPU Kernels]] shows how often that happens.

### Sharing a Block Between Leaves

Large leaves have large boxes. The alternative is to keep small leaves with tight boxes, and let several of them live in the same block:

```mermaid
flowchart TB
    subgraph S1["One leaf, one block"]
      N1["Wide node"] --> L1["Box around<br/>6 triangles"] --> K1["Block: 6 triangles"]
    end
    subgraph S2["Three leaves, one block"]
      N2["Wide node"] --> P1["Box, pair 1"] --> K2["Block: 3 pairs"]
      N2 --> P2["Box, pair 2"] --> K2
      N2 --> P3["Box, pair 3"] --> K2
    end
```

On the right, a ray that enters only the box of pair 2 reads the block but tests two triangles, not six.

The Merged Nodes paper goes a step further. When two leaves of a node are merged, one block holds the triangles of both, while "the merging operation preserves the bounding boxes of the original nodes". If a ray hits both boxes, it keeps only the nearer entry, so the block is read once.

RDNA 4 has a flag called `prim_range_stop` in each pair description. It suggests that one node can hold several separate runs of pairs. That is this note's reading of the name, and the notes linked above do not spell it out.

### A Small Test - Six Leaf Designs

This note built trees on the CPU and counted work. There are two scenes: the 120 spheres in a room from above, and 300 clouds of thin slivers that share no edges (210,000 triangles). Binary trees were built with the SAH and collapsed to 8-wide nodes of 128 bytes. Each scene got 100,000 rays that start on surfaces in random directions. Coordinates are full 32-bit floats. All designs returned the same hits. These are counts, not GPU timings.

**Spheres:**

| Leaf design | Triangles per leaf | Bytes per triangle: nodes + leaves | Total | Nodes per ray | Triangle tests per ray | Bytes read per ray |
|---|---|---|---|---|---|---|
| One triangle, 64 bytes | 1.0 | 40.7 + 64.0 | 104.7 | 15.1 | **7.4** | 2,407 |
| Paired before the build in a warp, 64 bytes | 1.8 | 23.1 + 35.9 | 59.0 | 13.9 | 9.1 | 2,086 |
| Paired before the build, whole mesh, 64 bytes | 1.9 | 21.5 + 33.1 | 54.5 | 13.7 | 9.2 | 2,058 |
| Paired while collapsing, 128 bytes per pair | 1.9 | 23.1 + 68.3 | 91.3 | 14.0 | 9.3 | 2,411 |
| The same pairs, blocks shared in a node | 1.9 | 23.1 + 24.7 | 47.8 | 14.0 | 9.3 | 2,284 |
| Blocks filled, up to 16 | 6.6 | 6.1 + 19.5 | **25.5** | **10.3** | 30.7 | **1,913** |

**Slivers:**

| Leaf design | Triangles per leaf | Total bytes per triangle | Nodes per ray | Triangle tests per ray | Bytes read per ray |
|---|---|---|---|---|---|
| One triangle, 64 bytes | 1.0 | 104.5 | 26.9 | **3.2** | **3,650** |
| Paired by shared edge | 1.0 | 104.5 | 26.9 | **3.2** | **3,650** |
| Paired while collapsing, 128 bytes per pair | 1.8 | 91.9 | 25.3 | 11.8 | 4,016 |
| The same pairs, blocks shared in a node | 1.8 | 61.3 | 25.3 | 11.8 | 3,981 |
| Blocks filled, up to 16 | 3.0 | **56.9** | **23.8** | 23.3 | 3,967 |

- **Pairing pays twice.** Leaves shrink, and so does the tree above them. On the spheres the total fell by 44% to 48%, and rays read 13% to 15% fewer bytes.
- **The format decides as much as the tree.** The same pairs cost 91.3 bytes per triangle in blocks of their own and 47.8 in shared ones.
- **Full blocks quadruple the triangle tests.** They still read the fewest bytes on the spheres. Whether that is faster depends on how cheap a triangle test is.
- **On slivers every kind of grouping made rays read 9% to 10% more.** Two slivers without a shared edge make a joint box that is mostly empty. Grouping there buys memory and nothing else.

### How Big Should a Leaf Be

The same spheres, with the largest allowed leaf varied. The rising line charges 48 bytes per triangle. The falling line charges one 128-byte block per leaf:

```mermaid
xychart-beta
    title "Bytes read per ray, spheres"
    x-axis "Most triangles allowed per leaf" [1, 2, 4, 8, 16]
    y-axis "Bytes" 1500 --> 3700
    line [2288, 2219, 2336, 2699, 3500]
    line [2883, 2404, 2142, 1949, 1913]
```

- **Loose triangles:** two per leaf is best, and the curve is flat from one to four. This fits the finding by Ylitie and others that an average of 1.56 is a good spot.
- **Blocks:** bigger is better up to what fits. From 8 to 16 almost nothing changes, because full-precision blocks are full at about seven triangles.

On the slivers, neither line ever falls. One triangle per leaf reads the least in both cases.

### Choosing

```mermaid
flowchart TD
    A["Which leaf?"] --> B{"Driver or RT hardware<br/>builds the tree?"}
    B -- "yes" --> C["You cannot choose. Give it<br/>indexed meshes in a good order"]
    B -- "no" --> D{"Triangles share edges?"}
    D -- "no" --> E["One triangle per leaf"]
    D -- "yes" --> F{"What limits you?"}
    F -- "arithmetic" --> G["Pairs"]
    F -- "memory or bandwidth" --> H["Small blocks,<br/>rounded coordinates"]
```

For a tree in your own CUDA kernel, pairs are the safe first step. They need no bit packing: four corners and a few ids fit in 64 bytes, and the pairing kernel is short.

## ***Where It Is Now***
---
*As of December 2026, pairs are standard, larger blocks exist in hardware, and public drivers are only starting to fill them.*

**Bytes per triangle for one scene.** Zeux measured the same 1.75-million-triangle version of Bistro in March 2025, with 16-bit coordinates and compacted trees ([post](https://zeux.io/2025/03/31/measuring-acceleration-structures/)):

| GPU | Bytes per triangle, whole tree |
|---|---|
| NVIDIA RTX 5070 | 18.8 |
| NVIDIA RTX 4090, RTX 3050 | 25.7 |
| NVIDIA RTX 2080 | 26.5 |
| Intel Arc B580 | 45.0 |
| AMD Radeon 9070 (RDNA 4) | 47.9 |
| Apple M4 | 53.0 |
| AMD Radeon 7900 GRE (RDNA 3), AMD's driver | 57.0 |
| The same card, open RADV driver, one triangle per 64-byte leaf | 137.4 |

- **The last two rows are the same hardware.** Pairs are one reason for the gap. Smaller 16-bit boxes are another.
- **NVIDIA's format is not public,** so nobody outside can say why it is so small.
- **RDNA 4 was far from full.** The format could reach about 8 bytes per triangle for dense meshes, by the author's estimate. The author suspects that the driver limits triangles per leaf. Chips and Cheese often saw "more than two triangle pairs" per node, with an efficiency that "varies wildly" from game to game ([article](https://old.chipsandcheese.com/?p=35892)).

**Mesa's RADV driver is catching up.**

- Pairing for RDNA 4 arrived in August 2025, without published numbers ([Phoronix](https://www.phoronix.com/news/RADV-RDNA4-Tri-Pair-Compress)).
- The code read for this note writes one or two triangles into each 128-byte node, with six separate corners even if some are equal ([source](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.h)). That is at least 64 bytes per triangle, the fourth row of the test above.
- The release notes of Mesa 26.0 (February 11, 2026) also list "Pair compress triangles in more cases" and "Emit compressed primitive nodes on GFX12" ([notes](https://docs.mesa3d.org/relnotes/26.0.0.html)). The second may mean fuller nodes. The copy of the source read here does not show it and may be older.

**Merged Nodes, in simulation.** Compared with a 6-wide tree with one pair per 64-byte block ([Tables 1 and 2](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf)):

| Scene | Triangles per block: before, after | Bytes per triangle: before, after | Secondary rays, million per second: before, after |
|---|---|---|---|
| Bistro | 1.26, 4.33 | 62.3, 33.1 | 687, 1,105 |
| San Miguel | 1.27, 4.70 | 61.8, 30.5 | 779, 1,142 |

Their blocks hold at most 8 triangles and 9 full-precision corners. The paper notes that shading and texture traffic is left out.

**Dense formats are next.** DGF needs about 3 to 5.4 bytes per triangle at 16 bits per axis. In its authors' test, an ordinary DirectX tree used 32 to 36 bytes per triangle in its leaves alone ([paper](https://gpuopen.com/download/DGF.pdf)). With 64-byte leaves, that would mean 1.8 to 2 triangles in each, so nearly everything was paired.

- **The tree above matters again.** With DGF blocks and two triangles per leaf, San Miguel still needs 45 bytes per triangle. With whole blocks as leaves it needs 5.
- **Without hardware support it is slow.** Tracing DGF blocks in software took 1.9 and 2.4 times as long as the reference in their two test scenes.
- **It is still a promise.** In May 2026 AMD described DGF as "supported by future GPU architectures" ([post](https://gpuopen.com/learn/introducing-amd-dgf-supercompression)).

**Clusters go the same way from the other side.** A DirectX preview from October 2026 lets applications hand over ready-made groups of up to 256 triangles ([Microsoft](https://devblogs.microsoft.com/directx/clas-ptlas-preview/)). See [[Cluster Acceleration Structures for Dynamic Geometry]].

## ***Trade-offs & Open Problems***
---
*Fuller leaves always save memory. Everything else depends on the mesh and on what your hardware finds cheap.*

| Design | Memory | Triangle tests | Needs shared edges | Catch |
|---|---|---|---|---|
| One triangle | Highest | Fewest | No | Largest tree |
| Pair before the build | Low | Slightly more | Yes | Sensitive to triangle order |
| Pair while collapsing | Low, if the format is compact | Slightly more | No | Early build phases stay slow |
| Leaves sharing a block | Lower | Slightly more | Helps | More complex pointers |
| Full blocks | Lowest | Four to seven times | Helps | Bit packing, large boxes |

- **Bytes are not time.** Fewer bytes per ray helped in the simulator of the Merged Nodes paper. On a software tracer, 31 triangle tests instead of 7 may cost more than the saved reads. This note has no GPU timing for either.
- **Refits.** Pairs that share an edge stay together when a mesh deforms. Prefixes do not survive so easily: if a corner moves, the shared bits can change and the block may no longer fit. A format for moving meshes needs spare room. [[Meshlet and Vertex Compression for GPU Kernels]] measures how much.
- **Overlap queries.** [[8-Wide BVHs for Collision and Overlap Queries|Collision trees]] in research code often keep one triangle per leaf, while some libraries default to about four for meshes. With pairs, each hit stands for two triangles, and the exact test has to sort out which one it was. [[Leaf Size for Overlap and Contact Queries]] counts the effect: pairs that share an edge add few candidates, loose pairs add many.
- **Which partner is best?** The smallest joint box is the obvious choice. A better rule might also look at how the pair fits its neighbors. No comparison on GPUs was found.
- **Fast builds for full blocks.** The Merged Nodes build times come from one CPU thread. Checking the fit needs a small set of distinct corners per candidate, which is an awkward job for a warp.

## ***Resources***
---
*Start with zeux.io for the numbers and the formats, then read the Merged Nodes paper for how to build around full blocks.*

- [Zeux, Measuring acceleration structures](https://zeux.io/2025/03/31/measuring-acceleration-structures/) (March 2025): bytes per triangle by vendor, with clear explanations of AMD's formats.
- [Merged Nodes](https://graphics.cs.utah.edu/research/projects/bvh-merged-nodes/Memory_Efficient_Bounding_Volume_Hierarchies_with_Merged_Nodes-HPG_2026.pdf) (HPG 2026): the memory-based cost, shared blocks, fill numbers.
- [Benthin and others, H-PLOC](https://gpuopen.com/download/publications/HPLOC.pdf) (2024): pairing as a build phase, with timings.
- [HIPRT](https://gpuopen.com/download/HIPRT-paper.pdf) (2024): pairing within a warp.
- [Ylitie, Karras and Laine](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf) (HPG 2017): leaf size sweeps and node memory for software tracing.
- [Benthin and others, Compressed-Leaf BVHs](https://www.sci.utah.edu/~wald/Publications/2018/clbvh/clbvh.pdf) (HPG 2018): compress only the nodes just above the leaves, on CPUs.
- [DGF](https://gpuopen.com/download/DGF.pdf) (2024) and [DGF SuperCompression](https://gpuopen.com/learn/introducing-amd-dgf-supercompression) (May 2026): 64-triangle blocks.
- [Chips and Cheese on RDNA 4](https://old.chipsandcheese.com/?p=35892): what the hardware nodes look like in games.
- Mesa: [node layout](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/README.md), [encoder](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode.h), [wide builder](https://fuchsia.googlesource.com/third_party/mesa/+/main/src/amd/vulkan/bvh/encode_gfx12.comp) and [26.0 release notes](https://docs.mesa3d.org/relnotes/26.0.0.html). The source was read from Google's copy, which may lag behind.
- [Gopi and Eppstein](https://arxiv.org/pdf/cs/0405036) (2004): why closed meshes can be fully paired.
- [Triangle pairing patent application](https://patents.justia.com/patent/20240428503) (published December 2024): pairing by sorted edges.
- **Not read:** Mesa's own merge requests for RDNA 4 pairing, Intel's leaf source code, and the text of AMD's leaf compression patents. The sites refused the request or returned no text.
- The counts come from this note's own CPU model in C++, with synthetic scenes. Its block sizes follow the RDNA 4 bit layout but leave out geometry ids, and its trees come from a careful CPU builder and not from a fast GPU one.

## ***Related Notes***
---
*How the tree above the leaves is built and searched, and the parallel tools used here.*

- [[Wide BVH Construction on GPUs]] — The builder that pairing feeds, and why its nodes stay half empty.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The compressed node that made triangles the larger part.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Trees with one triangle per leaf, and grouping by eight.
- [[Leaf Size for Overlap and Contact Queries]] — The same question for contact queries on moving meshes.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Improving the tree after it is built.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Binary trees with one item per leaf.
- [[Ray-Tracing-Core Collision Detection]] — Trees whose leaves the driver controls.
- [[Cluster Acceleration Structures for Dynamic Geometry]] — Planned: groups of up to 256 triangles.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the binary stage in detail.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Pairing as a matching problem.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles, which the pairing kernel is made of.
- [[Sorting and Hashing on GPUs]] — Sorting triangles or edges to find partners.
- [[Parallel Reduction and Scan]] — Compacting the list of pairs.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Another way to avoid repeating work for shared corners.
- [[Meshlet and Vertex Compression for GPU Kernels]] — How 128-byte triangle blocks are packed and decoded, with sizes, cost and moving meshes.
