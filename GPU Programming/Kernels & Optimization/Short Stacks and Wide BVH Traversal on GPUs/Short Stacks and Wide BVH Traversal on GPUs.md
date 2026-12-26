---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - tree-traversal
  - ray-tracing
  - data-layout
  - shared-memory
aliases:
  - Short Stack
  - Restart Trail
  - Wide BVH
  - BVH8
  - Compressed Wide BVH
  - CWBVH
  - Traversal Stack
status: complete
sources:
  - https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf
  - https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf
  - https://www.intel.com/content/www/us/en/developer/articles/technical/wide-bvh-traversal-with-a-short-stack.html
  - https://diglib7.eg.org/bitstream/handle/10.2312/hpg20191190/015-019.pdf
  - https://filedn.com/luEeJVCCazShDlU4ibloXvu/publication/gpu_ray_ispass25/gpu_ray_ispass25.pdf
  - https://arxiv.org/pdf/2610.31630
  - https://gpuopen.com/download/HIPRT-paper.pdf
  - https://arxiv.org/pdf/2603.00292
  - https://old.chipsandcheese.com/?p=35892
  - https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/15030
  - https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf
  - https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h
  - https://ankachan.github.io/reports/bvh-query-perf-walkthrough/
  - https://github.com/jbikker/tinybvh/blob/main/README.md
  - https://github.com/NVIDIA/cuBQL
  - https://diglib.eg.org/handle/10.1111/v33i1pp129-140
  - https://hgpu.org/?p=12447
  - https://patents.google.com/patent/US10235338
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Goes on the Stack|What Goes on the Stack]]
    - [[#Two Ways to Survive a Full Stack|Two Ways to Survive a Full Stack]]
    - [[#Why Wider Nodes|Why Wider Nodes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Restart Trail Is a Counter|The Restart Trail Is a Counter]]
    - [[#The Culled Sibling Trap|The Culled Sibling Trap]]
    - [[#Trails for Wide Trees|Trails for Wide Trees]]
    - [[#An 80-Byte Node for Eight Children|An 80-Byte Node for Eight Children]]
    - [[#One Stack Entry per Level|One Stack Entry per Level]]
    - [[#The Loop in CUDA|The Loop in CUDA]]
    - [[#Spilling - Which End Leaves|Spilling: Which End Leaves]]
    - [[#A Small Test - Depth, Restarts and Bytes|A Small Test: Depth, Restarts and Bytes]]
    - [[#Why Ray Tracers Kept a Stack|Why Ray Tracers Kept a Stack]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A tree walk needs a list of subtrees to come back to. Two tricks shrink that list until it fits on the chip: keep only its newest few entries, and use wide nodes whose leftover children pack into one entry.*

- **Short stack.** Keep only the last few entries. When older ones are lost, start again from the root, and use a few bits per tree level to skip what is already done. Those bits are the **restart trail**.
- **Five entries are nearly enough.** On a 6-wide tree, a five-entry stack plus trail takes 1% to 10% more steps than a full stack to find the closest hit, and needs 44 bytes per ray instead of 136 ([Vaidyanathan, Woop and Benthin, 2019](https://diglib7.eg.org/bitstream/handle/10.2312/hpg20191190/015-019.pdf)).
- **Wide compressed nodes.** Eight children with 8-bit boxes fit in 80 bytes. The walk reads fewer nodes and fewer bytes. On a 2017 Titan X (Pascal) this was 2.4 to 2.7 times faster than the older binary-tree kernel for scattered rays ([Ylitie, Karras and Laine](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).
- **One entry per level, not per child.** "Which of these eight children are still waiting" is an 8-bit mask. In this note's test that cut the deepest stack from 29 entries to 10.
- **Where the stack lives matters as much as its size.** Keeping the first 12 entries in shared memory instead of off-chip made the same kernel 1.4 times faster for scattered rays.
- **Ray tracers kept a stack because order matters to them.** The nearest hit is found sooner if near children go first, and that order differs per ray. Overlap queries need every hit anyway, so they can use the fixed links in [[Escape Links and Ropes - Stackless Tree Layouts]].

## ***The Problem***
---
*Each thread's stack is small. Thousands of them together compete with the tree for the fastest memory on the chip.*

A **bounding volume hierarchy (BVH)** is a tree of boxes around objects. A query tests a node's children, goes into one that it hits, and must remember the others. That list of waiting subtrees is the **traversal stack** ([[Recursive and Adaptive Algorithms on GPUs]]).

A stack needs a variable index, so it cannot sit in registers ([[Register Pressure and Spilling]]). That leaves two places:

- **Local memory.** Large, but it is device memory behind the caches. Ylitie and others say the caches in GPUs are "too small to capture the stack traffic" ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).
- **Shared memory.** Fast and on the chip, but every byte is multiplied by the number of threads on the streaming multiprocessor (SM).

**Worked example: one H100 SM.** It holds 2,048 threads and 256 KB of combined L1 and shared memory ([[GPU Memory Hierarchy]]):

| Stack design | Bytes per thread | For 2,048 threads |
|---|---|---|
| 64 entries of 4 bytes | 256 | 512 KB |
| 32 entries of 4 bytes (NVIDIA Warp) | 128 | 256 KB |
| 12 entries of 8 bytes (Ylitie and others) | 96 | 192 KB |
| 5 entries of 4 bytes plus trail and root (Vaidyanathan and others) | 44 | 88 KB |

In plain words: a 32-entry stack in shared memory would take the entire 256 KB if the SM were full of threads. So either fewer blocks run at once ([[Occupancy and Latency Hiding]]), or the stack has to shrink.

## ***Foundations***
---
*Three ideas carry the rest: what an entry is, what to do when the stack is full, and why a node might have eight children.*

### What Goes on the Stack

Suppose a ray hits three of a node's children. The walk enters the nearest and saves the other two. There are two ways to save them:

- **One entry per child.** Two entries, one for each waiting node.
- **One entry per parent.** A single entry that says "from this parent, children 2 and 5 are still waiting".

For a binary tree these are the same thing, since at most one child waits. For wide trees the second form is much smaller, as long as the children sit next to each other in memory, so that one base address reaches all of them.

### Two Ways to Survive a Full Stack

A walk almost never needs its deepest stack. Most rays use a few entries, and rare ones use many. So size the fast stack for the common case and handle the rest:

| Method | When the fast stack is full | When it runs empty too early |
|---|---|---|
| **Spill** | Move an entry to slower memory | Read it back |
| **Restart** | Drop the oldest entry | Go back to the root and walk down again, skipping finished parts |

Spilling costs memory traffic for the entry. Restarting costs extra node visits, but needs no backing memory at all.

### Why Wider Nodes

A binary tree over a million objects is at least 20 levels deep. With eight children per node, 7 levels can be enough, because $8^7 \approx 2$ million.

Each level is a **dependent read**: the next address is unknown until the current node has been tested. Guthe's 2014 study found ray tracing on GPUs of the time to be "latency limited" ([abstract](https://hgpu.org/?p=12447)). A wide node waits once and then tests eight boxes, which "amortizes the memory fetch latencies over 8 bounding box intersection tests" ([Ylitie and others](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).

The price is that some of those boxes would never have been tested in a binary tree, and that an uncompressed 8-wide node is large.

## ***How We Got Here***
---
*Stackless methods promised to save memory and kept losing on speed. The winning design kept the stack and made it tiny.*

- **2010, restart trail.** Laine keeps one bit per level for binary trees. With no stack at all it visits 2.2 to 2.4 times as many nodes. With one entry the factor is 1.3 to 1.4, and with three entries the excess is 5% to 8%. On the GPUs of that year (G80, GT200) the saved bandwidth did "not quite outweigh" the restarts, the extra divergence and the extra instructions. He suggests hardware traversal units as a better home, since the trail and a small stack fit in registers ([paper](https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf)).
- **2014, wide and stackless.** Áfra and Szirmay-Kalos replace the stack with "a small bitmask" for trees with more than two children per node, and still visit near children first ([abstract](https://diglib.eg.org/handle/10.1111/v33i1pp129-140)).
- **2014, a short-stack patent.** Laine and Aila file one for NVIDIA. When the stack is full, the oldest entries drop out. When it runs empty, the walk climbs through parent links until it finds an unfinished child ([patent](https://patents.google.com/patent/US10235338)).
- **2017, compressed wide BVH (CWBVH).** Ylitie, Karras and Laine combine eight children, 8-bit boxes, one stack entry per level and shared memory ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)). Its 80-byte node is still in use, for example in tinybvh and in the 2025 builder described below.
- **2019, short stack for wide trees.** Vaidyanathan, Woop and Benthin at Intel extend the restart trail to any width ([paper](https://diglib7.eg.org/bitstream/handle/10.2312/hpg20191190/015-019.pdf)).
- **2025, wide nodes in more hardware.** AMD's RDNA 4 moves from 4-wide to 8-wide nodes and compresses the boxes so that the node stays at 128 bytes ([Chips and Cheese](https://old.chipsandcheese.com/?p=35892)).

## ***How It Works***
---
*First the trail, which makes a dropped entry harmless. Then the wide node and its mask, which make drops rare.*

### The Restart Trail Is a Counter

Keep one bit per level. A **0** means "the near child here is unfinished or unvisited". A **1** means "only one child is left here, and we are in it".

When a subtree finishes, set the current level's bit. If it is already 1, clear it and move up a level. That is exactly how adding 1 carries in binary, so the whole step is ordinary integer arithmetic. The register `level` has a single bit set, marking the current level:

```cuda
trail &= -level;                      // forget everything below this level
trail += level;                       // add 1 here; full levels carry upward
uint32_t t = trail >> 1;
level = ((t - 1) ^ t) + 1;            // the lowest set bit is where we resume
```

- **Line 1** clears bits of deeper levels, since those subtrees are gone.
- **Line 2** marks the near child done, or carries up if both were done.
- **Lines 3-4** find the level that received the carry.

If the carry reaches the bit above the root, the walk is finished. The instructions are from [Laine's paper](https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf).

**Trace it by hand.** Root R has near child A and far child B, which is a leaf. A has leaves A1 and A2. The ray hits all of them, and there is no stack:

| Pass | Trail (R, A) | Walk from the root | After the leaf |
|---|---|---|---|
| 1 | 0 0 | R, A, A1 | Add 1 at A's level: 0 1 |
| 2 | 0 1 | R, A, A2 | A is full, so it carries: 1 0 |
| 3 | 1 0 | R, B | Carries out of the top: done |

That is 8 visits against 5 with a stack. A one-entry stack would have saved A2 and gone straight to it.

**What it demands.** The order of the children at a node must come out the same on every pass. Children may disappear, because a closer hit has been found, but none may be added.

### The Culled Sibling Trap

Suppose pass 1 found a hit inside A, closer than B. Now R has one child left to visit, and it is A again. A naive walk reads the trail bit 1 as "go into the only child" and searches A a second time.

Laine's fix is one extra variable, `popLevel`, the level where the last restart should resume. If only one child is hit at that level, the far child must have been culled, so the walk moves on instead of going back in.

It is easy to leave out, because the answers stay correct. In this note's model, a binary tree with a 3-entry stack visited 17% to 20% more nodes than a full stack with the fix, and 38% to 46% more without it.

### Trails for Wide Trees

For $N$ children, one bit per level becomes a small counter from 0 to $N-1$: how many children, in near-to-far order, are finished. The value $N-1$ is reserved for "in the last child", whatever the number of hits ([Vaidyanathan and others](https://diglib7.eg.org/bitstream/handle/10.2312/hpg20191190/015-019.pdf)).

- **On the way down:** sort the hit children by distance, skip the first $k$, enter the next, push the rest.
- **On the way up:** find the nearest level whose counter is not $N-1$ and add 1.
- **Each stack entry carries one extra bit,** "I am the last child", so the counter can jump to $N-1$ when that entry is popped.

**Bits needed.** Counters up to 5 or 7 need 3 bits. For 32 levels:

$$32 \times 3\ \text{bits} = 96\ \text{bits} = 12\ \text{bytes}$$

This matches the paper's budget of three 32-bit words. Five 4-byte entries, the trail, the current node, a depth counter and a 64-bit root pointer come to just under 44 bytes. A full stack of 32 entries with the root is 136.

**Their results on a 6-wide tree, five entries:**

| | Closest hit | Any hit |
|---|---|---|
| Extra steps against a full stack | 1% to 10% | 0% to 5% |

With one entry the overhead reaches about 90%, and with four it is about 16%. These are counts from a CPU renderer (pbrt), not GPU timings.

### An 80-Byte Node for Eight Children

Eight boxes at full precision need $8 \times 32 = 256$ bytes with their links. Ylitie and others fit them in 80 by storing child boxes on a coarse grid inside the parent box:

| Field | Bytes | What it holds |
|---|---|---|
| Grid origin | 12 | Three 32-bit floats |
| Grid step | 3 | One 8-bit exponent per axis, so steps are powers of two |
| Internal-child mask | 1 | Which of the eight slots are internal nodes |
| Child base index | 4 | Where the child nodes start |
| Triangle base index | 4 | Where the triangles start |
| Per-child info | 8 | One byte each: empty, internal or leaf, and which triangles |
| Child boxes | 48 | Six 8-bit planes for each of eight children |

**Worked example: the grid.** A parent box 10 m wide has 255 steps to cover it. The exact step would be 0.039 m, and the next power of two is 0.0625 m. Each child's lower side is rounded down and its upper side up, so a box can only grow, by less than one step (6.25 cm) per side. Nothing is ever missed. The authors measured 3.4% more box and triangle tests from this rounding.

**Finding a child** needs only the base index and the mask. The address is the base plus the number of internal children in lower slots, which is one population count.

**Order without sorting.** Sorting eight distances per node is slow. Instead the builder places each child in the slot that matches its corner of the parent box. At run time the ray's direction signs give a 3-bit number, the **octant**. XOR-ing the slot number with it yields a visiting order that is roughly near to far. This costs a few more visits than true distance order (14.7 to 15.0 nodes per ray against 13.4 to 14.0), but random order costs far more (17.5 to 18.6).

### One Stack Entry per Level

All waiting children of one node fit in 8 bytes, called a **node group**:

```mermaid
packet-beta
title Node group, 64 bits
0-31: "Child base index"
32-39: "Hits still to visit"
40-55: "Unused"
56-63: "Internal-child mask"
```

The hit bits are arranged by visiting order, so "which child is next" means "find the highest set bit". Triangles waiting to be tested get a similar entry with a 24-bit mask.

- **At most one node group per level,** plus possibly one triangle group. With one entry per child it could be seven per level.
- **Twelve entries were enough almost always.** That is 96 bytes per thread, the most they could use without lowering the number of resident threads on that GPU.

### The Loop in CUDA

A simplified version. `testChildren` stands for the eight box tests:

```cuda
struct Group { uint32_t base, bits; };      // bits 31-24: hits left, bits 7-0: internal mask
__shared__ Group top[SHORT * BLOCK];        // the fast part, SHORT = 12 per thread
Group rest[32 - SHORT];                     // overflow, in local memory
int sp = 0;
Group g = testChildren(0, ray);            // start by testing the root's children

while (true) {
  if (g.bits >> 24) {                       // children left in this group
    int p = 31 - __clz(g.bits);             // highest bit = next in visiting order
    g.bits &= ~(1u << p);                   // mark it taken
    if (g.bits >> 24) {                     // siblings remain: save them all at once
      if (sp < SHORT) top[sp * BLOCK + tid] = g; else rest[sp - SHORT] = g;
      sp++;
    }
    int slot = (p - 24) ^ octInv;           // undo the ordering to get the real slot
    uint32_t below = (g.bits & 0xFF) & ~(~0u << slot);
    uint32_t child = g.base + __popc(below);
    g = testChildren(child, ray);           // one node read, eight box tests
  } else if (sp > 0) {
    sp--;
    g = (sp < SHORT) ? top[sp * BLOCK + tid] : rest[sp - SHORT];
  } else break;
}
```

- **`Group`** is the 8-byte entry above.
- **`__clz`** counts leading zeros, so `31 - __clz` is the position of the highest set bit.
- **One push covers up to seven siblings.** A per-child stack would push each separately.
- **`sp * BLOCK + tid`** puts the same stack level of all threads side by side, so threads at the same depth touch different banks of shared memory. NVIDIA Warp uses the same striding.
- **`__popc`** counts how many internal children come before this one.

**Two more tricks in the real kernel** matter about as much as the stack. If under 20% of the active threads in a warp have triangles to test, the test is postponed by pushing it. Finished threads fetch a new ray before the warp empties. Without either one, speed falls to between 75% and 83% ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf); [[Warp Divergence and Warp-Level Primitives]]).

### Spilling - Which End Leaves

The loop above keeps the **bottom** of the stack in shared memory and sends later entries to local memory. The alternative keeps the **top** on the chip, as a ring buffer, and pushes the oldest entry out:

| | Bottom stays (Ylitie and others) | Top stays (HIPRT, hardware proposals) |
|---|---|---|
| Push or pop when deep | Always goes off-chip | Stays on-chip |
| Cost at the boundary | None | Moves an entry each time it is crossed |
| Code | One comparison | Ring index and a spill path |

If the fast part is large enough that spills are rare, the simple form is fine. If it is tiny, keeping the top is better, because the next entries needed are the newest. A short stack with restarts also keeps the top, and just throws the rest away.

**How large is large enough?** Ylitie and others sweep the size. These figures are for the fourth bounce, where rays are scattered:

```mermaid
xychart-beta
    title "Speed by number of stack entries in shared memory (12 entries = 100%)"
    x-axis "Entries in shared memory" ["0", "2", "4", "6", "8", "12", "16"]
    y-axis "Relative speed (%)" 60 --> 105
    bar [71.5, 80.3, 90.5, 97.9, 99.8, 100, 93.6]
```

Going from 0 to 12 is $1/0.715 \approx 1.4$ times faster. At 16 the speed drops, because shared memory then limits how many threads fit. Camera rays hardly care: with no shared-memory stack at all they keep 97.5% of full speed. Neighboring rays take similar paths, so the caches cope.

### A Small Test - Depth, Restarts and Bytes

This note built trees on the CPU and counted work. There are two scenes: 120 bumpy spheres in a room (232,000 triangles) and a cloud of small leaf-like triangles (300,000). Each got 100,000 rays starting on surfaces in random directions. Binary trees were built with the surface area heuristic and one triangle per leaf, then collapsed to 4 or 8 children. Every variant returned the same hits. These are counts, not GPU timings.

**How deep does the stack get?** Peak entries per ray, spheres and leaves:

| Tree and entry type | Average | 99% of rays stay within | Deepest |
|---|---|---|---|
| Binary | 5.9 and 6.2 | 11 and 11 | 17 and 16 |
| 8-wide, one entry per child | 8.1 and 7.1 | 17 and 14 | 29 and 23 |
| 8-wide, one entry per parent | **3.4 and 3.9** | **6 and 6** | **10 and 7** |

Going wide makes a per-child stack *deeper*, because each level leaves more siblings behind. The mask reverses that.

**What do restarts cost?** Extra node visits with a short per-child stack and a trail, spheres scene:

```mermaid
xychart-beta
    title "Extra node visits against a full stack, % (bars: binary, line: 8-wide)"
    x-axis "Short stack entries" ["1", "2", "3", "4", "5", "6", "8"]
    y-axis "Extra visits (%)" 0 --> 100
    bar [94, 40, 20, 10, 5, 2.5, 0.5]
    line [95, 46, 24, 14, 7.5, 4, 1]
```

- **With no stack at all,** the walk visits 2.7 to 3.8 times as many nodes.
- **At five entries** the excess is 4% to 8% across both scenes and all widths, in line with the published 1% to 10%.
- **At three entries** it is 14% to 24%, clearly worse than Laine's 5% to 8% for binary trees. The scenes, trees and rays differ, so size the stack on your own data.

**What does the wide node save?** Average per ray, spheres scene:

| Tree | Node reads | Bytes per node | Node bytes read |
|---|---|---|---|
| Binary, both child boxes in one node | 50.0 | 64 | 3,203 |
| 8-wide, uncompressed, distance order | 18.2 | 256 | 4,662 |
| 8-wide, compressed, octant order | 20.3 | 80 | **1,624** |

- **Width alone reads fewer nodes but more bytes.** Compression is what turns it into a saving, here 49%. Ylitie and others measured nearly the same drop, from 2,281 to 1,176 bytes per primary ray.
- **The cheap order and the coarse boxes cost little:** 20.3 visits against 18.2. Rounding accounts for about 2% of that.

**Overlap queries on the same trees.** Each of 100,000 triangles' boxes looks for all boxes it touches:

| Tree | Node reads | Boxes tested | Node bytes | Peak stack, average and deepest |
|---|---|---|---|---|
| Spheres, binary | 56.5 | 113 | 3,617 | 3.9 and 9 |
| Spheres, 8-wide compressed | 18.5 | 112 | 1,478 | 3.1 and 6 |
| Leaves, binary | 30.6 | 61 | 1,955 | 1.7 and 6 |
| Leaves, 8-wide compressed | 10.8 | 79 | 862 | 1.4 and 5 |

So wide nodes should help overlap searches too: about a third of the dependent reads and under half the bytes, for up to 29% more box tests. A rope walk needs roughly twice as many reads as the binary stack ($2I+1$ for $I$ internal nodes), so 114 and 62 here.

### Why Ray Tracers Kept a Stack

1. **Near-first order pays.** The first hit shortens the ray and removes most of what is left. Ropes freeze one order for every query. [[Escape Links and Ropes - Stackless Tree Layouts]] measured 19 to 65 times more box tests for nearest-neighbor searches without a good first guess.
2. **A rope cannot say "children 2 and 5".** Wide nodes need to remember a subset, so some per-query state returns anyway.
3. **The stack stopped being expensive.** With masks and shared memory, Ylitie and others remove "practically all" stack traffic. Against the same baseline on Pascal, the stackless method of Binder and Keller reached 1.24 to 1.32 times, while theirs reached 1.36 to 2.70 times.
4. **Restarts repeat work.** Every restart walks down through nodes that were already read.

Overlap searches lack the first reason, so the choice there is open.

### Choosing

```mermaid
flowchart TD
    A["BVH query on a GPU"] --> B{"Rays, on a GPU<br/>with RT hardware?"}
    B -- "yes" --> C["Use the hardware through<br/>OptiX, Vulkan or HIPRT"]
    B -- "no" --> D{"Does visiting order<br/>change the work?"}
    D -- "yes: nearest, first hit" --> E["8-wide compressed nodes,<br/>mask entries, 8 to 12<br/>in shared memory"]
    D -- "no: all overlaps" --> F{"Tree rebuilt or<br/>refit every step?"}
    F -- "yes" --> G["Binary tree with ropes<br/>or a small shared stack"]
    F -- "no" --> H["Measure 8-wide<br/>against binary"]
```

The rebuild question matters because collapsing and compressing adds build work that a short-lived tree may not earn back. How the build works, and how many searches repay it, is in [[Wide BVH Construction on GPUs]].

## ***Where It Is Now***
---
*As of December 2026, 8-wide compressed nodes are common in software ray tracing and have reached AMD's hardware. How to store the stack is still being researched, now mostly for the ray tracing units themselves.*

| System | Node width | Stack |
|---|---|---|
| OptiX on an RTX 5090 (one profiled program) | Not public | 64 bytes of shared memory per thread in all. [Pan and others](https://arxiv.org/pdf/2610.31630) read this as room for a short stack |
| AMD RDNA 3 | 4 | Instructions that push and pop in on-chip local data share (LDS) |
| AMD RDNA 4 | 8 | New versions that push eight children and pop one or two ([Chips and Cheese](https://old.chipsandcheese.com/?p=35892)) |
| HIPRT | 4 in the 2024 paper | Shared-memory ring for the top, global memory below. The authors call it "the most efficient type" ([paper](https://gpuopen.com/download/HIPRT-paper.pdf)) |
| tinybvh 1.9.2 | 2, 4 or 8 | Offers the 80-byte node for GPUs ([README](https://github.com/jbikker/tinybvh/blob/main/README.md)) |
| cuBQL | 2, or any fixed width | Builds binary trees and can collapse them ([README](https://github.com/NVIDIA/cuBQL)) |
| NVIDIA Warp (main) | 2 | 32 entries per thread in shared memory by default ([header](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h)) |

- **Real rays need few entries.** Jung and others simulate 16 scenes and find average and median depths between 4 and 5, a maximum near 30, and 81% of pushes and pops at depth 8 or less ([ISPASS 2025](https://filedn.com/luEeJVCCazShDlU4ibloXvu/publication/gpu_ray_ispass25/gpu_ray_ispass25.pdf)).
- **Shared memory as a second level.** Their design backs an 8-entry hardware stack with 8 more entries in shared memory and lets threads of a warp borrow idle space. It runs 23.2% faster than the 8-entry stack alone. An unlimited on-chip stack would give 25.3%. This is a simulated mobile-class GPU.
- **A driver found the same thing.** Mesa's RADV driver for AMD GPUs moved from an all-LDS stack to a mix of LDS and scratch memory. On an RX 6800, Control went from 27 to 46 frames per second and Quake II RTX from 51 to 83. In the affected shaders, LDS use fell 68%, so more waves fit ([merge request](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/15030)).
- **Shared memory still wins in simulation libraries.** A report on tuning Warp's queries found a per-thread local array 2.7 times slower than the shared-memory stack on an L40, even with more threads resident. Visiting the nearer child without pushing it, storing distances with entries, and other changes together cut overlap query time by 21% to 42% ([report](https://ankachan.github.io/reports/bvh-query-perf-walkthrough/)). Warp's main branch still pushed both children when read on Dec 25, 2026.
- **Building wide trees is getting cheap.** Barbier and Paulin emit compressed wide nodes directly while clustering. A 10-million-triangle scene takes 15.1 ms on an RTX 3090, against 22.9 ms for building a binary tree and collapsing it. Tracing the result is slower, by 22% on average for 8-wide trees. Their worst case is 39%, for a 4-wide tree ([2025 paper](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf)).

## ***Trade-offs & Open Problems***
---
*Every method moves cost between node reads, stack traffic, on-chip memory and instructions. Which one is scarce decides the design.*

| Design | State per query | Extra node reads | Off-chip stack traffic | Best when |
|---|---|---|---|---|
| Full stack in local memory | 128 to 256 bytes | None | High | Prototyping, few threads |
| Full stack in shared memory | 128 bytes | None | None | Small blocks, light kernels |
| Masks, 8 to 12 entries, rare spill | 64 to 96 bytes | None | Almost none | General software traversal |
| Short stack with trail | About 44 bytes | Up to about 10% | None | Hardware units, very tight memory |
| Trail only | 4 to 12 bytes | 2 to 4 times | None | Rarely |
| Ropes | 4 bytes | None, but a fixed order | None | All-overlap queries |

- **Masks and trails overlap.** With one entry per parent, stacks are already so shallow that restarts have little left to save. No published comparison of the two on the same recent GPU turned up.
- **Overflow has to be a decision.** Warp's query code writes past its 32-entry array without checking, and leaves it to tree depth to stay within bounds. A trail can never overflow the stack, only the depth it was sized for.
- **Restarts need a stable order.** If a query changes its child order between passes, the counters point at the wrong child and hits can be lost.
- **Moving objects.** Refitting a compressed node means recomputing its grid and all eight boxes, and slots chosen for good ordering go stale. This follows from the layout. Counts of refit cost, and of how fast a refit wide tree goes stale, are in [[8-Wide BVHs for Collision and Overlap Queries]].
- **Wide trees for collision.** This note's counts suggest a clear win in reads and bytes, but counts ignore decoding cost and divergence. An open-source project reports an 8-wide self-collision search 6.2 times faster than its Newton/Warp reference on a Tesla T4, though the two differ in more than width. See [[8-Wide BVHs for Collision and Overlap Queries]].
- **Sizing by the average is risky.** A few rays go much deeper, and one slow lane holds its warp.

## ***Resources***
---
*Read Ylitie and others first. It explains the node, the mask, the ordering and the stack in one place, with measurements of each.*

- [Ylitie, Karras and Laine, Efficient Incoherent Ray Traversal on GPUs Through Compressed Wide BVHs](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf) (HPG 2017): node layout, stack entries, shared-memory sweep.
- [Laine, Restart Trail for Stackless BVH Traversal](https://research.nvidia.com/sites/default/files/pubs/2010-06_Restart-Trail-for/laine2010hpg_paper.pdf) (HPG 2010): the binary trail, `popLevel` and the bit tricks.
- [Vaidyanathan, Woop and Benthin, Wide BVH Traversal with a Short Stack](https://diglib7.eg.org/bitstream/handle/10.2312/hpg20191190/015-019.pdf) (HPG 2019), with [Intel's summary](https://www.intel.com/content/www/us/en/developer/articles/technical/wide-bvh-traversal-with-a-short-stack.html): counters for any width.
- [Jung and others, Hierarchical Traversal Stack Design Using Shared Memory for GPU Ray Tracing](https://filedn.com/luEeJVCCazShDlU4ibloXvu/publication/gpu_ray_ispass25/gpu_ray_ispass25.pdf) (ISPASS 2025): depth statistics and spilling between levels.
- [Pan and others, Ray-by-Ray](https://arxiv.org/pdf/2610.31630) (MICRO 2026): the RTX 5090 shared-memory observation, and stacks owned by rays instead of threads.
- [HIPRT paper](https://gpuopen.com/download/HIPRT-paper.pdf) and [Ray Tracing using HIP](https://arxiv.org/pdf/2603.00292): private, global and dynamic stacks as an API choice.
- [Chips and Cheese, RDNA 4's Raytracing Improvements](https://old.chipsandcheese.com/?p=35892) (Apr 2025): 8-wide hardware nodes and stack instructions.
- [Barbier and Paulin, Fused Collapsing for Wide BVH Construction](https://wbrbr.org/publications/FusedCollapsing/data/paper.pdf) (2025): fast wide builds.
- [Warp BVH header](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/bvh.h) and the [query tuning walkthrough](https://ankachan.github.io/reports/bvh-query-perf-walkthrough/): a shared-memory stack in a simulation library, with step-by-step timings.
- [Mesa RADV merge request 15030](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/15030): the driver change and its frame rates.
- [Áfra and Szirmay-Kalos](https://diglib.eg.org/handle/10.1111/v33i1pp129-140) (2014, abstract), [Guthe](https://hgpu.org/?p=12447) (2014, abstract) and the [NVIDIA short-stack patent](https://patents.google.com/patent/US10235338): background.
- The counts in the test section come from this note's own CPU model in C++, with synthetic scenes. Read them as counts of work, not timings.

## ***Related Notes***
---
*The stack-free alternative, the hardware that does this walk for you, and the memory limits behind the design.*

- [[Escape Links and Ropes - Stackless Tree Layouts]] — The other answer: fix the order and store the next node in the tree.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Why a near-first walk gains little from a good first guess.
- [[Recursive and Adaptive Algorithms on GPUs]] — Explicit stacks per thread and per warp.
- [[Ray-Tracing-Core Collision Detection]] — Letting fixed-function units do the walk.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Overlap queries that find each pair once.
- [[Wide BVH Construction on GPUs]] — How the wide nodes are built, and which slot each child gets.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — How many triangles a leaf should hold, and how to store them in fewer bytes.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repairing a decayed tree piece by piece instead of rebuilding it.
- [[8-Wide BVHs for Collision and Overlap Queries]] — The same idea for collision queries: nodes without links, refit cost and measured times.
- [[Batched Continuous Collision Detection on GPUs]] — Where BVH broad phases are used.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: how the binary trees are built.
- [[Occupancy and Latency Hiding]] — Why per-thread bytes decide how many threads fit.
- [[GPU Memory Hierarchy]] — Shared memory, L1 and local memory.
- [[Register Pressure and Spilling]] — Why a stack array leaves the registers.
- [[Warp Divergence and Warp-Level Primitives]] — Postponed tests and refilled lanes.
- [[Meshlet and Vertex Compression for GPU Kernels]] — The same anchor-and-offset packing for triangle corners.
