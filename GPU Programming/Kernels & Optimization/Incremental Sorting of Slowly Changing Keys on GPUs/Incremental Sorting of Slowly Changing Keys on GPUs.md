---
tags:
  - gpu-programming
  - kernels-and-optimization
  - sorting
  - radix-sort
  - merge
  - temporal-coherence
  - particles
  - contact
aliases:
  - Incremental Sorting on GPUs
  - Split and Merge Sorting
  - Nearly Sorted Arrays on GPUs
  - Temporal Coherence in GPU Sorting
status: complete
sources:
  - https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf
  - https://arxiv.org/pdf/2206.01784
  - https://arxiv.org/pdf/2307.06345
  - https://arxiv.org/html/2311.02206v5
  - https://arxiv.org/pdf/1707.05354
  - https://idre.ucla.edu/sites/default/files/vdecyk-adaptable-pic-gpus.pdf
  - https://arxiv.org/pdf/1310.7866
  - https://research.nvidia.com/sites/default/files/pubs/2010-06_HLBVH-Hierarchical-LBVH/HLBVH-final.pdf
  - https://arxiv.org/pdf/2511.12930
  - https://arxiv.org/pdf/2601.08277
  - https://arxiv.org/pdf/2101.12149
  - https://arxiv.org/pdf/2609.28422
  - https://arxiv.org/pdf/2611.01534
  - https://cgvr.cs.uni-bremen.de/theses/finishedtheses/adaptive_sorting/thesis_adaptive_sorting.pdf
  - https://developer.nvidia.com/blog/maximizing-performance-with-massively-parallel-hash-maps-on-gpus/
  - https://nvidia.github.io/cccl/cub/api/structcub_1_1DeviceMerge.html
  - https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceRadixSort.html
  - https://github.com/NVIDIA/cccl/releases/tag/v3.5.0
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Kinds of Nearly Sorted|Two Kinds of Nearly Sorted]]
    - [[#The Bar - What a Full Sort Costs|The Bar: What a Full Sort Costs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Split, Sort the Movers, Merge|Split, Sort the Movers, Merge]]
    - [[#When It Wins - A Byte Count|When It Wins: A Byte Count]]
    - [[#When It Wins - A Time Estimate for an A100|When It Wins: A Time Estimate for an A100]]
    - [[#One Pass When Moves Are Short|One Pass When Moves Are Short]]
    - [[#Bins with Gaps|Bins with Gaps]]
    - [[#Window Repair for Depth Orders|Window Repair for Depth Orders]]
    - [[#Contact Lists - From Key to Slot|Contact Lists: From Key to Slot]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Simulations and renderers sort almost the same keys at every step. Reusing last step's order can save most of the memory traffic, but it adds kernels, and a full radix sort is very fast. The gain is real only for large arrays, few changes and wide keys.*

- **Ask what "nearly sorted" means first.** Either *a few* keys changed and may land far away (particles in cells), or *every* key changed and nobody moved far (depth order). The two need opposite algorithms.
- **Few keys changed: split and merge.** Pull out the changed elements, sort only those, and merge them back. The untouched ones are still in order, so they need no sorting.
- **All keys drifted a little: window repair.** Sort small overlapping windows once or twice. It works for short lists and fails for long ones, because distance in the order grows with the length of the list.
- **Moves are bounded: one counting pass.** If a particle can only reach a neighbouring cell, a single pass over 9 or 27 directions gives the full order. A plasma code gained almost 4x this way ([PSC](https://arxiv.org/pdf/1310.7866)).
- **Digits decide the winner.** By this note's byte count, split and merge beats a four-pass sort of 32-bit pairs when fewer than 47% of the keys move, and never beats a two-pass sort. So first check how many key bits you need.
- **Expect about 2x, not 10x.** The 2013 GPU study reports "over 2×" when up to 10% of the keys changed ([Oliveira et al.](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf)). A 2025 GPU version of depth-order reuse cut sorting traffic by 82.8% and sorting time by only 1.54x ([Neo](https://arxiv.org/pdf/2511.12930)).
- **Below a few million elements, just sort.** Fixed launch costs eat the saving.

## ***The Problem***
---
*A radix sort does the same work whether the input is random or almost in order. If 2% of the keys changed, that looks like 98% waste. The question is whether a GPU can find and skip that waste for less than it costs.*

Some keys are sorted at every step of a program and hardly change between steps:

| Workload | Key | What happens in one step |
|---|---|---|
| Particles in a grid | Cell number | Most stay in their cell |
| BVH building | Morton code of the centre | Small moves, some code changes |
| Contact lists | (body A, body B), or (row, column) | Most pairs persist, some appear or vanish |
| Splat rendering | Distance to the camera | Every value changes, the order hardly does |
| Sweep and prune | Box end on an axis | The same as depth |

On a CPU, insertion sort handles this. Its cost follows the number of swaps, so a nearly sorted list is nearly free. That is how I-COLLIDE-style broad phases work ([[Sweep and Prune Broad Phases on GPUs]]). But insertion sort is one long chain of dependent steps, and a GPU needs thousands of independent ones.

So most GPU code sorts from scratch ([[Sorting and Hashing on GPUs]]). This note is about when that is right, and what to do when it is not.

## ***Foundations***
---
*Two numbers describe how far an array is from sorted: how many elements changed their key, and how far the furthest one has to travel. They are almost independent, and each algorithm depends on only one of them.*

### Two Kinds of Nearly Sorted

- **Changed share, $f$.** The fraction of elements whose key is not the same as last step.
- **Greatest shift, $D$.** The largest distance, in array positions, between an element's old place and its new one.

This note measured both on a CPU. The first case is 2.1 million random particles in a $64^3$ grid, sorted by cell, then moved by a small random step. The second is a list of splats sorted by depth, seen by a camera that turns.

| Case | Motion per step | $f$ | Median shift | Greatest shift $D$ |
|---|---|---|---|---|
| Particles, Morton cells | 1% of a cell | 2.4% | 26 | 1.2 million |
| Particles, Morton cells | 10% of a cell | 22% | 40 | 1.8 million |
| Depth, 1,000 splats in a screen tile | camera turns 0.5° | 100% | 0 | 2 |
| Depth, 20,000 splats in a tile | 0.5° | 100% | 1 | 12 |
| Depth, 2 million splats, one list | 0.5° | 100% | 3,844 | 15,202 |

Motion for the particles is the standard deviation along each axis. The tile lists come from a narrow strip of the view, so their depths also shift more evenly than those of the whole scene.

Read the first and third rows together:

- **Particles:** few changes, and enormous jumps. A step across one cell wall can cross half of a Morton curve, because the curve jumps there.
- **Depth:** every key is new, and almost nobody moves.

For particles, $f$ is easy to predict. The chance of leaving a cell is about the sum of the average step along each axis, in cell widths:

$$f \approx \frac{E|\delta_x| + E|\delta_y| + E|\delta_z|}{\text{cell width}}$$

In plain words: only particles within one step of a wall can cross it. With a 1% deviation per axis, the average step is 0.8%, and three axes give 2.4%, as measured.

### The Bar - What a Full Sort Costs

A Cornerstone octree paper timed Thrust's sort of 64-bit keys with an index as the value, on an A100 ([Table 1](https://arxiv.org/pdf/2307.06345)):

| Elements | Time | This note's fit: $0.34 + 0.146\,n$ ms ($n$ in millions) |
|---|---|---|
| 1 million | 0.483 ms | 0.48 |
| 32 million | 5.0 ms | 5.0 |
| 512 million | 73 ms | 75 |

Two lessons:

- **Large sorts are cheap per element,** about 0.15 nanoseconds each.
- **Small sorts are not cheap at all.** Sorting 1 million costs about 10% of sorting 32 million, for 3% of the elements. "Sort only the changed ones" pays that floor too.

The floor was there on older cards as well. On a K40c, 32,768 pairs sorted at 101 million per second and a million pairs at 664 million per second ([GPU LSM, Table II](https://arxiv.org/pdf/1707.05354), best-case rates).

**Is a radix sort really blind to order?** Nearly. Onesweep has a shortcut: if all keys in a tile share the current digit, it copies them straight out. On skewed keys this lifts 32-bit sorting from 29.4 to as much as 36 billion keys per second ([Onesweep](https://arxiv.org/pdf/2206.01784)). Sorted input has such tiles in the high digits, so starting from last step's order should help a little (this note's inference; the paper did not test sorted input).

## ***How We Got Here***
---
*Every few years someone rediscovers that the order barely changes. The idea stays the same and the competition, a full radix sort, keeps getting faster.*

- **1990s, CPU.** Collision detection keeps sorted lists and repairs them with insertion sort.
- **2010, HLBVH.** Pantaleoni and Luebke build a [[Wide BVH Construction on GPUs|BVH]] from Morton codes. Neighbours that share their high bits are packed into one item, and only the items are sorted. If the mesh is kept in last frame's order, the runs are longer. Rebuilding from sorted input cut the whole build from 43 to 32 ms for a million triangles on a GTX 280 ([Table 1](https://research.nvidia.com/sites/default/files/pubs/2010-06_HLBVH-Hierarchical-LBVH/HLBVH-final.pdf)).
- **2011, plasma codes.** Decyk and Singh keep particles ordered by moving only those that leave their cell ([paper](https://idre.ucla.edu/sites/default/files/vdecyk-adaptable-pic-gpus.pdf)). Their cost follows the movers, as the table below shows.
- **2013, split and merge.** Oliveira, Esperança and Oliveira write the general version: split off the changed elements, sort them, merge ([paper](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf)). In the same year the PSC code uses a single radix pass ([PSC](https://arxiv.org/pdf/1310.7866)).
- **2015, a warning.** A thesis on adaptive GPU sorting finds that only a handful of swaps can be allowed before Thrust's merge sort wins, and calls Thrust "very hard to compete with" ([thesis](https://cgvr.cs.uni-bremen.de/theses/finishedtheses/adaptive_sorting/thesis_adaptive_sorting.pdf)). Its repair kernel ran in one block.
- **2022, Onesweep.** One read and one write per digit. The bar rises again.
- **2025, splats.** Neo reuses depth order between frames and builds a chip for it, because the GPU version gained little ([Neo](https://arxiv.org/pdf/2511.12930)).

| Decyk and Singh, Tesla C1060 | Leave their cell per step | Reordering, ns per particle | Whole step |
|---|---|---|---|
| Cold plasma | 0% | 0.04 | 0.82 |
| Warm | 1.7% | 0.29 | 1.21 |
| Hot | 6.6% | 0.81 | 1.83 |

## ***How It Works***
---
*Five methods, each built on a different fact about what can change. Pick by asking which fact you can guarantee.*

```mermaid
flowchart TD
    A["Keys from last step,<br/>still in sorted order"] --> B{"Is this list in last<br/>step's order at all?"}
    B -- "no, rebuilt by appending" --> C["Contact lists:<br/>look up each key, or sort fully"]
    B -- yes --> D{"What changed?"}
    D -- "a few keys, any distance" --> E["Split, sort movers, merge"]
    D -- "a few keys, only to<br/>neighbouring bins" --> F["One counting pass,<br/>or bins with gaps"]
    D -- "every key, tiny shifts" --> G["Window repair"]
    D -- "many keys, any distance" --> H["Full radix sort"]
```

### Split, Sort the Movers, Merge

The key fact: **if you delete the changed elements from a sorted array, the rest is still sorted.** They kept their keys and their order.

1. **Classify.** Compute each new key and compare it with the old one.
2. **Split.** Pack unchanged elements into one array and changed ones into another, both in their old order. This is a scan and a scatter ([[Parallel Reduction and Scan]]).
3. **Sort** the changed ones.
4. **Merge** the two sorted arrays ([[Merge Path Partitioning]]).

Deleted elements are dropped in step 2. New ones are added to the changed array before step 3.

```cuda
// key[i]: new key of the element at old position i.  old[i]: its key last step.
auto pos  = thrust::counting_iterator<uint32_t>(0);
auto same = [=] __device__ (uint32_t i) { return key[i] == old[i]; };

auto ends = thrust::stable_partition_copy(pol, pos, pos + n,       // (1)
                                          keep, moved, same);
size_t m = ends.second - moved;                                    // (2)

thrust::gather(pol, moved, moved + m, key, movedKey);              // (3)
thrust::stable_sort_by_key(pol, movedKey, movedKey + m, moved);    // (4)

auto less = [=] __device__ (uint32_t a, uint32_t b) {              // (5)
  return key[a] != key[b] ? key[a] < key[b] : a < b;
};
thrust::merge(pol, keep, keep + (n - m), moved, moved + m, order, less);
```

1. **Partition old positions,** not whole elements. `keep` and `moved` hold indices. The *stable* version keeps old order inside each group, which steps 4 and 5 rely on.
2. **The count comes back to the CPU.** This is one round trip per step.
3. **Fetch the changed keys** into a packed array.
4. **Sort them.** Thrust uses a radix sort for plain integer keys.
5. **Merge, breaking ties by old position.** The result is exactly what a full stable sort would give.

This is a sketch and was not compiled. The same steps were checked on a CPU with a million elements, of which 89,275 changed. The order matched a full stable sort at every position.

**Why the tie rule matters.** With a merge that compares keys only, the keys come out sorted, but 49.6% of the positions held a different element than the stable sort gives. CUB says its own merge is "unstable" ([DeviceMerge](https://nvidia.github.io/cccl/cub/api/structcub_1_1DeviceMerge.html)). If you need the same result every run, put the old position or a unique ID in the comparison ([[Deterministic and Batch-Invariant Kernels]]).

**The comparator has a cost.** It reads `key[a]` through an index. `keep` runs through memory in order, so those reads are smooth. The changed elements jump around. Packing keys with indices before merging avoids that and moves more bytes. The byte count below assumes packed pairs.

### When It Wins - A Byte Count

Both methods are limited by memory speed, so count bytes per element. Let a key take $k$ bytes, an index 4 bytes, and let the sort need $p$ passes of 8 bits.

$$B_{\text{full}} = k + 2(k+4)\,p$$

In plain words: read the keys once to count digits, then read and write every pair once per pass.

$$B_{\text{inc}} = \underbrace{(2k + 4) + (k+4)}_{\text{split}} + \underbrace{f \cdot B_{\text{full}}}_{\text{sort movers}} + \underbrace{2(k+4)}_{\text{merge}}$$

The split reads the old key, new key and index, and writes one pair. The merge reads and writes each pair once.

| Key | Passes $p$ | Full sort | Split and merge, before movers | Wins while $f$ is below |
|---|---|---|---|---|
| 32-bit, 16 bits used | 2 | 36 B | 36 B | never |
| 32-bit, 24 bits used | 3 | 52 B | 36 B | 31% |
| 32-bit, all used | 4 | 68 B | 36 B | 47% |
| 64-bit, 40 bits used | 5 | 128 B | 56 B | 56% |
| 64-bit, all used | 8 | 200 B | 56 B | 72% |

**The most useful line is the first.** A grid of 65,536 cells needs 16 bits. Tell the sort so with `end_bit`, and it takes two passes that no split-and-merge can beat. CUB documents this bit range as a standard option ([DeviceRadixSort](https://nvidia.github.io/cccl/unstable/cub/api/structcub_1_1DeviceRadixSort.html)). Renumbering sparse IDs into a dense range does the same for contact keys. Try both before writing an incremental sort.

These are ideal limits. They ignore launches, random reads and tie-breaking. The 2013 measurements found the win at 5% to 30% changed, on two GPUs of that time ([paper](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf)).

### When It Wins - A Time Estimate for an A100

To add the fixed costs, this note combined two sets of published A100 timings:

- **Sort:** $0.34 + 0.146\,n$ ms, the fit above.
- **Merge:** a GPU Datalog paper merged tuples in 0.03 s for 1 million and 1.21 s for 500 million, as "the total time of 100 runs" ([Table 6](https://arxiv.org/html/2311.02206v5)). Per run, that fits $0.28 + 0.024\,n$ ms. Its tuple sort took 4 times as long as its merge at 1 million and 13 times at 500 million.

Scaling the merge to 12-byte pairs, and charging the split at the sort's own bytes per second, gives:

$$t_{\text{inc}} \approx 0.62 + 0.059\,n + 0.146\,f\,n \ \text{ms}$$

| Elements | Full sort | $f$ = 2% | $f$ = 10% | $f$ = 30% |
|---|---|---|---|---|
| 1 million | **0.48 ms** | 0.68 | 0.69 | 0.72 |
| 4 million | 0.92 ms | **0.86** | 0.91 | 1.03 |
| 8 million | 1.50 ms | **1.11** | **1.20** | 1.44 |
| 32 million | 5.0 ms | **2.6** | **3.0** | **3.9** |
| 512 million | 75 ms | **32** | **38** | **53** |

- **Break-even is near 3 to 4 million elements** when few keys move.
- **The best possible gain is about 2.5x.** Even with nothing to sort, every element is read, split and merged.
- **Above 60% changed, it never wins** at any size.

> **How sure is this?** It is an estimate built from other people's timings, not a benchmark. The fixed part of the split was left out, which favours the incremental side. Thrust allocates memory inside calls, so a tuned version of *either* side would have a lower floor. The merge numbers assume the paper's table really is a sum of 100 runs.

An older card tells the same story. A K40c sorted 134 million pairs in 184 ms. Adding a small sorted batch to an array of that size took 25 to 50 ms (this note's arithmetic from [GPU LSM, Table II](https://arxiv.org/pdf/1707.05354)). So merging alone was four to seven times cheaper, before paying for a split.

### One Pass When Moves Are Short

Plasma codes limit the time step so that no particle crosses more than one cell. In 2-D that leaves nine choices: stay, or go to one of eight neighbours. PSC adds a tenth, "leaves this patch", and notes that ten cases fit in 4 bits. One radix pass replaces four, and this "increases performance by almost 4×" ([Section 5.4](https://arxiv.org/pdf/1310.7866)). In 3-D there are 28 cases and 5 bits.

The paper does not spell out why one pass is enough. It works if you count per *(source cell, direction)* and not per direction alone:

1. Particles are already grouped by source cell. Count how many leave each cell in each direction.
2. A target cell receives from itself and its eight neighbours. Add up those nine counts to get its size.
3. A prefix sum over targets gives every (source, direction) group its own output range.
4. Each particle writes to its group's range.

This note checked that on a CPU: a million particles, $256 \times 256$ cells, 8.9% moving. One pass gave the same order as a full stable sort, element for element, once each cell's nine sources were visited in index order.

Every particle is still copied once. That costs nothing extra if the step rewrites all particles anyway, which PSC exploits by reordering inside the next push.

**The catch is the guarantee.** One particle that moves two cells has no direction code. You must clamp the step, fall back to a full sort, or send strays down a separate path.

### Bins with Gaps

The other way to use "most stay" is not to touch those that stay. Give each cell a block of slots with some left empty:

- **Leaving:** mark the old slot empty.
- **Arriving:** take an empty slot in the new cell.
- **No slot left:** borrow from the next bin, or rebuild.

Now the cost follows the movers alone, with no full read or copy. This is a [[Packed Memory Arrays on GPUs|packed memory array]] in which each cell owns a stretch of slots.

MatrixPIC does this with one gapped array of particle *indices* per tile, so the particles themselves stay put. It re-sorts everything only when needed: after 100 local repairs, when fewer than 15% of slots are empty, when speed drops below 80% of the starting value, or every 50 steps ([Table 4](https://arxiv.org/pdf/2601.08277)). At least 10 steps must pass between two full sorts. It runs on a CPU with matrix units, so its numbers do not carry over to GPUs. The list of triggers does.

What gaps cost:

- **Every reader skips holes.** With 60% of the slots filled, scans read 1.7 times more memory.
- **Slots are claimed with atomics,** so order inside a cell differs between runs ([[CUDA Memory Model and Atomics]]).
- **Elements are sorted by bin only,** never within a bin.

### Window Repair for Depth Orders

When every key drifts a little, "changed or not" says nothing. Use the short distance instead:

1. Cut the array into windows of $C$ elements and sort each one inside a block.
2. Shift the cuts by half a window and sort again.
3. Repeat until nothing changes.

The shift lets elements pass from one window to the next. Neo uses windows of 256 and only *one* pass per frame, with the cuts alternating between frames. Its lists are never fully sorted. That is fine for blending, where it measured less than 0.1 dB of image loss ([Neo, Section 4.3](https://arxiv.org/pdf/2511.12930)).

How many passes for an exact result? An element can advance about $C/2$ positions per pass, so:

$$\text{passes} \approx \frac{D}{C/2} + 1$$

This note's CPU runs with $C = 256$:

| List | Greatest shift $D$ | Passes needed |
|---|---|---|
| 1,000 splats, 2° turn | 4 | 1 |
| 20,000 splats, 2° turn | 32 | 2 |
| 2 million, 0.05° turn | 1,622 | 14 |
| 2 million, 0.5° turn | 15,202 | 120 |
| Particles in cells, 1% motion | 1.2 million | over 400, not finished |

One window pass moves 16 bytes per 32-bit pair. Four of them equal a full four-digit sort. So:

- **Repair works while $D$ is not much larger than $C$.** That means many short lists, such as one per screen tile. Neo measured a shift of only 31 positions at the 99th percentile.
- **One long list breaks it.** With the same small random change in depth, the greatest shift was 7 positions among 1,000 splats and 12,792 among 2 million. The shift grows with the list, because more neighbours fit into the same depth range.
- **It is hopeless for cell keys,** where a single jump can cross the whole array.

For small worlds of a few hundred items, the same idea runs inside one block's shared memory ([[Incremental GPU Broad Phases with Found and Lost Pairs#Re-Sorting from Last Order - Radix, Odd-Even or Split and Merge|repair options for sweep and prune]]).

### Contact Lists - From Key to Slot

Contacts look ideal: most pairs persist, and a pair's key never changes. But there is a trap. The search kernel appends contacts through an atomic counter, so they arrive in **random order**. Nothing about this step's list is nearly sorted, even when 99% of the pairs are old.

To use last step's order, you first need to know where each contact was. Three ways:

| Way | Cost per contact | Then |
|---|---|---|
| Binary search in last step's sorted keys | Up to $\log_2 n$ random reads | Mark the hit, sort only the misses |
| Hash table from (row, column) to slot | One or two random reads, plus upkeep | Same, or write straight into the slot |
| Keep the pair list and re-test each pair | One in-order read | Survivors are already sorted; only new pairs need sorting |

**A lookup is not cheap next to a sort.** NVIDIA measured random 64-bit reads at 141 GB/s on an A100 ([hash map post](https://developer.nvidia.com/blog/maximizing-performance-with-massively-parallel-hash-maps-on-gpus/)). That is 17.6 billion per second, or 0.057 ms per million. The full sort of 64-bit pairs above costs 0.146 ms per million.

So one random read costs about 40% of sorting that element completely, and three cost more than the sort. For plain 32-bit keys, Onesweep sorts 29.4 billion per second on the same GPU type, which is *faster than one random read per key*.

This changes when the table fits in the L2 cache, where random reads are much faster ([[GPU Memory Hierarchy]]). It also changes when the slot is what you wanted, because a hash hit skips the sort, the merge *and* the search for duplicates. No published test of these three ways on the same contacts was found.

**The third way is the cheap one.** A broad phase that reports only found and lost pairs keeps its list in order by design ([[Incremental GPU Broad Phases with Found and Lost Pairs]]). Drop the lost, sort the found, merge.

**Doing it per row** avoids global steps. The ZOZO contact solver keeps last step's columns sorted in each matrix row, finds persisting entries by bisection, and sorts only the new ones ([source](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp); details in [[Contact Matrix Assembly on GPUs]]). Short rows make the bisection short.

This note checked the lookup version on a CPU with a million 40-bit keys. With 99%, 90% and 50% persisting, the result equalled a full sort each time.

## ***Where It Is Now***
---
*As of December 2026, full sorts remain the default on GPUs. Reuse is common where moves are bounded or lists are short, and it is moving into special hardware faster than into libraries.*

- **Plasma codes are split.** WarpX's 2021 paper gives a default of one sort by cell every 4 steps. In its uniform plasma test, the best sorting setup ran about 7.5 times faster than never sorting ([paper](https://arxiv.org/pdf/2101.12149)). The 2026 GPU port of dHybridR does a full counting sort every step and lists reuse as future work: "Particle sorting could exploit the largely preserved cell ordering between timesteps" ([dHybridR](https://arxiv.org/pdf/2609.28422)).
- **Splat rendering.** Neo's GPU software version on a Jetson Orin cut traffic by 82.8% in the sort and time by 1.54x, because insertions and deletions cause "irregular memory access patterns". The whole frame gained 1.1x. Its custom chip gained far more ([Neo](https://arxiv.org/pdf/2511.12930)). On desktop GPUs, a November 2026 paper says a radix sort orders millions of splats "in well under a millisecond" ([AbacusGS](https://arxiv.org/pdf/2611.01534)), which leaves little to save.
- **Physics engines.** Newton sorts all contacts by a 64-bit key and binary-searches last step's keys to match them ([[GPU Rigid-Body Contact Manifolds and Persistence]]). PhysX starts its sweep axes from last step's order but runs a full radix sort on them.
- **Libraries.** CUB has the parts (partition, radix sort, merge) and no "update this sorted array" call. CCCL 3.5.0 (October 2026) lets `DeviceReduce` take a count that is still on the GPU, so that "a preceding kernel can produce the element count without a round trip to the host" ([release notes](https://github.com/NVIDIA/cccl/releases/tag/v3.5.0)). The notes list no such option for the radix sort. A [pull request for it](https://github.com/NVIDIA/cccl/pull/12397) turned up in a search, but its page could not be opened, so whether it has merged is not confirmed. Without it, the mover count needs one trip to the CPU per step.

## ***Trade-offs & Open Problems***
---
*Try the cheap fixes first: fewer key bits, sorting less often, and starting from last step's order. Go incremental only when a profile says that the sort matters.*

| Method | Cost follows | Needs | Exact order? | Good for |
|---|---|---|---|---|
| Full radix sort | $n \times$ digits | Nothing | Yes | Under a few million elements, short keys, big changes |
| Sort every $K$ steps | The same, divided by $K$ | Users that tolerate disorder | No, between sorts | Cache locality |
| Split and merge | $n$ + movers | Old keys kept | Yes | Large arrays, wide keys, few movers |
| One neighbour pass | $n$, once | A hard limit on motion | Yes | Particles in cells |
| Bins with gaps | Movers | Spare memory, rebuild rule | By bin only | Very few movers, large payloads |
| Window repair | $n \times D / C$ | Short lists | Only with enough passes | Per-tile depth, small worlds |

Practical rules:

- **Log $f$ and $D$ before choosing.** Both are cheap to compute from last step's order, and they rule out most methods at once.
- **Keep the full sort as a fallback.** Switch to it when $f$ passes a threshold. Resets, teleports and scene cuts move everything at once.
- **Skip the sort when nothing changed.** The classify step already tells you.
- **Mind the rest of the frame.** In the 2013 study, a sort more than twice as fast gave about 10% on whole simulations. Neo-SW's 1.54x gave 1.1x.
- **Check the result in debug builds.** One missed change leaves the array unsorted for good, since later steps trust it. A "sorted?" test is a single read of the keys.
- **Batched worlds** need a segment ID in the high key bits. One reset world then changes only its own segment.

Open questions:

- **No modern benchmark.** No source read here compares split and merge with Onesweep on a current data-centre GPU. The estimate above is a stand-in.
- **A fused version.** Classify, split and merge read the same data three times. One kernel could merge "kept" and "moved" on the fly, in the style of decoupled look-back. By this note's count, reading once would lower 36 bytes to about 20 to 24 for 32-bit pairs. None was found.
- **Payload.** All counts here cover keys and indices. If a 48-byte particle must also be moved, that copy can cost more than either sort, and only gapped bins avoid it.
- **Not read.** A pull request to ParticleMesh.jl that adds a sort "from the order of the last sort" could not be opened during this run, because of a fetch limit.

## ***Resources***
---
*Start with the 2013 paper for the general method and PSC for the bounded case. Neo is the best account of why less traffic did not mean much less time.*

- [Oliveira, Esperança and Oliveira, Exploiting Space and Time Coherence in Grid-based Sorting (SIBGRAPI 2013)](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf): split and merge in two variants. Results are charts.
- [Germaschewski et al., The Plasma Simulation Code](https://arxiv.org/pdf/1310.7866): Section 5.4, sorting in one pass.
- [Decyk and Singh, Adaptable Particle-in-Cell Algorithms](https://idre.ucla.edu/sites/default/files/vdecyk-adaptable-pic-gpus.pdf): cost against the share of particles that move.
- [Neo (2025)](https://arxiv.org/pdf/2511.12930): order statistics between frames, window repair, GPU against chip.
- [Pantaleoni and Luebke, HLBVH (2010)](https://research.nvidia.com/sites/default/files/pubs/2010-06_HLBVH-Hierarchical-LBVH/HLBVH-final.pdf): compress, sort, decompress.
- [Adinets and Merrill, Onesweep](https://arxiv.org/pdf/2206.01784): the full sort to beat.
- [Keller et al., Cornerstone](https://arxiv.org/pdf/2307.06345) and [Sun et al., Modern Datalog on the GPU](https://arxiv.org/html/2311.02206v5): the A100 sort and merge timings used in the estimate.
- [Ashkiani et al., GPU LSM](https://arxiv.org/pdf/1707.05354): keeps several sorted runs so that small batches rarely touch the big one.
- [MatrixPIC (2026)](https://arxiv.org/pdf/2601.08277): gapped bins and rules for when to rebuild.

## ***Related Notes***
---
*The building blocks, the workloads, and the structures that avoid sorting altogether.*

- [[Sorting and Hashing on GPUs]] — Radix sort, Onesweep and hash tables in detail.
- [[Merge Path Partitioning]] — How the merge step is split evenly.
- [[Parallel Reduction and Scan]] — The scan behind the split.
- [[Packed Memory Arrays on GPUs]] — Sorted arrays with gaps, for steady inserts.
- [[Segmented Reductions and Sorts on GPUs]] — Many short lists at once.
- [[Register Sorting Networks and Small Sorts]] — What sorts each window.
- [[Contact Matrix Assembly on GPUs]] — Where persisting (row, column) keys come from.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Keeping a pair list in order by design.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Matching contacts across steps with sorted keys.
- [[Sweep and Prune Broad Phases on GPUs]] — The classic nearly sorted workload.
- [[Dynamic and Streaming Graphs on GPUs]] — The same rebuild-or-update choice for edges.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Another way to reuse the last step.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repairing a tree instead of re-sorting its leaves.
- [[Deterministic and Batch-Invariant Kernels]] — Why ties need a rule.
