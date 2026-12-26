---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - broad-phase
  - sweep-and-prune
  - temporal-coherence
  - physx
aliases:
  - Found and Lost Pairs
  - Incremental Broad Phase on GPUs
  - PhysX GPU Broad Phase
  - Incremental SAP on GPUs
  - Pair Set Diffing
status: complete
sources:
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgCudaBroadPhaseSap.cpp
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgAABBManager.cpp
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/simulationcontroller/src/ScPipeline.cpp
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxSceneDesc.h
  - https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md
  - https://github.com/NVIDIA-Omniverse/PhysX/issues/581
  - https://www.cgchannel.com/2025/04/nvidia-open-sources-physxs-gpu-simulation-code
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html
  - https://github.com/erincatto/box2d/blob/main/src/broad_phase.c
  - https://github.com/erincatto/box2d/blob/main/src/physics_world.c
  - https://github.com/erincatto/box2d/blob/main/src/solver.c
  - https://github.com/erincatto/box2d/blob/main/include/box2d/constants.h
  - https://github.com/Genesis-Embodied-AI/Genesis/blob/main/genesis/engine/solvers/rigid/collider/broadphase.py
  - https://github.com/bulletphysics/bullet3/blob/master/src/Bullet3OpenCL/BroadphaseCollision/b3GpuSapBroadphase.cpp
  - https://jrouwe.github.io/JoltPhysics/class_contact_constraint_manager.html
  - https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf
  - https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf
  - https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Outputs - Pair Lists and Pair Events|Two Outputs: Pair Lists and Pair Events]]
    - [[#Why Only Crossings Change Overlaps|Why Only Crossings Change Overlaps]]
    - [[#Hysteresis - Fat Boxes Stop Flicker|Hysteresis: Fat Boxes Stop Flicker]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#PhysX eGPU - The Pipeline|PhysX eGPU: The Pipeline]]
    - [[#Getting Last Step's Order for Free - Ranks from the Radix Sort|Getting Last Step's Order for Free: Ranks from the Radix Sort]]
    - [[#Turning Crossings into Found and Lost Pairs|Turning Crossings into Found and Lost Pairs]]
    - [[#Load Balancing the Crossings|Load Balancing the Crossings]]
    - [[#New, Removed and Teleported Objects|New, Removed and Teleported Objects]]
    - [[#From Events to Per-Pair State|From Events to Per-Pair State]]
    - [[#The Other Way - Diffing Two Sorted Pair Lists|The Other Way: Diffing Two Sorted Pair Lists]]
    - [[#Cheaper Lost Pairs - Recheck Last Step's List|Cheaper Lost Pairs: Recheck Last Step's List]]
    - [[#Re-Sorting from Last Order - Radix, Odd-Even or Split and Merge|Re-Sorting from Last Order: Radix, Odd-Even or Split and Merge]]
    - [[#Worked Example - 100,000 Boxes|Worked Example: 100,000 Boxes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An incremental broad phase reports only what changed since the last step: pairs whose boxes started overlapping (found) and pairs that stopped (lost). That keeps per-pair state alive between steps and makes the cost depend on motion instead of on the total number of overlaps.*

- **Two kinds of output.** A stateless broad phase hands the narrow phase the full list of overlapping pairs every step ([[Sweep and Prune Broad Phases on GPUs|MuJoCo Warp, Newton]]). An incremental one hands it events: found and lost pairs. The pair set in between is kept by whoever consumes the events.
- **Why it works.** On one axis, the overlap of two intervals can only change when a start point and an end point swap order. Counting those swaps from last step's order to this step's order gives exactly the candidate changes ([I-COLLIDE, 1995](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).
- **PhysX `eGPU`, the shipped GPU version.** Its source has been public since PhysX 5.6 (April 2025, BSD-3; [CG Channel](https://www.cgchannel.com/2025/04/nvidia-open-sources-physxs-gpu-simulation-code)). Each step it radix-sorts the endpoints of all three axes starting from last step's order, so the sort's ranks say where every endpoint was. A load-balanced kernel then walks each endpoint's crossings and writes found and lost pairs ([broadphase.cu](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu)).
- **The alternatives.** Diff this step's sorted pair keys against last step's (binary search or merge), recheck last step's pairs for "lost" like Box2D and Genesis do, or skip events entirely and match per-pair state by sorted keys ([[GPU Rigid-Body Contact Manifolds and Persistence]]).
- **The catch.** Incremental work scales with motion, so a mass teleport (thousands of RL environments reset at once) is the worst case. PhysX's changelog on main (heading v5.13.0, Nov 2026) fixes a 32-bit counter overflow in exactly that case ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md); [issue 581](https://github.com/NVIDIA-Omniverse/PhysX/issues/581)).

---

## ***The Problem***

---

*Most pairs that overlap this step also overlapped last step. A broad phase that rebuilds the full pair list each step repeats that work, and it also throws away the identity of each pair, which the narrow phase and the solver want to keep.*

A rigid-body step needs two things from the broad phase:

- **The candidate pairs**, so the narrow phase can test them ([[Sweep and Prune Broad Phases on GPUs]]).
- **A stable identity for each pair**, so per-pair state can live across steps: cached contact manifolds and warm-start impulses ([[GPU Rigid-Body Contact Manifolds and Persistence]]), friction anchors, "touch found / persists / lost" events for game logic, and a slot in a GPU buffer.

A stateless GPU broad phase gives the first and not the second. Pair $(i, j)$ lands at a different array slot each step, because the sweep writes pairs with atomics. Engines then rebuild identity by sorting pair keys and searching last step's keys, which costs a sort per step but needs no events.

An incremental broad phase gives both: it only reports changes, and a pair object created on "found" lives until "lost". On a CPU this was the classic design. On a GPU it raises three questions this note answers:

1. **How to find changes in parallel**, when the CPU version repairs a sorted list one swap at a time.
2. **How big the change lists can get**, since GPU buffers are fixed in size ([PxGpuDynamicsMemoryConfig](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html)).
3. **What happens when "small change" is false**: resets, teleports, objects spawned in bulk.

---

## ***Foundations***

---

*Three ideas carry the whole note: the difference between a pair list and pair events, the fact that one-axis overlaps only change when endpoints swap, and the margin that stops pairs from flickering on and off.*

### Two Outputs - Pair Lists and Pair Events

Let $\mathcal{P}_t$ be the set of overlapping box pairs at step $t$. Then

$$\text{found}_t = \mathcal{P}_t \setminus \mathcal{P}_{t-1}, \qquad \text{lost}_t = \mathcal{P}_{t-1} \setminus \mathcal{P}_t .$$

In plain words: found pairs are new this step, lost pairs were there last step and are gone now. Pairs in both sets "persist" and need no report. If 78,000 pairs overlap and 800 change per step, the event lists are about 1% the size of the full list.

| | Full pair list | Found and lost events |
| --- | --- | --- |
| Output size | $\lvert\mathcal{P}_t\rvert$ every step | $\lvert\text{found}_t\rvert + \lvert\text{lost}_t\rvert$ |
| State kept by the broad phase | None | Last step's sorted endpoints and boxes |
| Pair identity | Rebuilt by the consumer (sort keys, hash) | Implicit: create on found, destroy on lost |
| Bad case | Many overlaps (dense piles) | Many changes (teleports, explosions) |
| Who uses it (Dec 2026) | MuJoCo Warp, Newton, Genesis | PhysX (`eGPU`, and its CPU broad phases through the same `PxBroadPhaseResults`), Box2D |

### Why Only Crossings Change Overlaps

Project each box onto an axis as an interval $[\ell_i, h_i]$ and sort all $2n$ endpoints. Two intervals overlap on that axis exactly when each starts before the other ends: $\ell_i \le h_j$ and $\ell_j \le h_i$.

Now move the boxes a little. The truth value of "$\ell_i \le h_j$" can only change if the start point of $i$ and the end point of $j$ swap places in the sorted order. Start-start or end-end swaps change nothing. So:

- **A one-axis overlap appears** when a start point moves below an end point it was above.
- **It disappears** when a start point moves above an end point it was below.

This is what I-COLLIDE did on the CPU: keep the three sorted endpoint lists, repair them with insertion sort, and at every start/end swap update the overlap status of that pair ([Cohen et al. 1995](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)). A pair is in $\mathcal{P}$ when it overlaps on all three axes, so a swap on one axis is only a candidate; the other two axes decide.

The cost is $O(n + s)$, where $s$ is the number of swaps, which is small when objects move a little relative to their spacing. Insertion sort's repair is sequential within a list, which is why GPU engines needed another way to find the swaps.

### Hysteresis - Fat Boxes Stop Flicker

Two boxes resting on each other sit exactly at the overlap boundary. Floating-point noise makes them overlap one step and not the next, so found/lost events would fire every step and per-pair state would be thrown away and rebuilt. Every incremental broad phase adds slack:

- **Box2D v3.3 (main, Dec 2026):** each shape has a "fat" box, grown by a margin of up to 5 cm and at most 12.5% of the shape's size. The fat box only changes when the tight box leaves it, and only then is the shape queried for new pairs ([constants.h](https://github.com/erincatto/box2d/blob/main/include/box2d/constants.h); [solver.c](https://github.com/erincatto/box2d/blob/main/src/solver.c)).
- **PhysX `eGPU`:** bounds are converted to integers and right-shifted by 4 bits per axis by default, a "snap to grid" that "makes the bounds a bit larger, which avoids losing and recreating overlaps over and over when two objects are just touching" ([PxBroadPhase.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h), `PxGpuBroadPhaseDesc`).

The margin trades more false pairs (more narrow-phase work) for fewer events and steadier state. Box2D's comment says a smaller margin "improves performance by reducing the number of contacts" ([constants.h](https://github.com/erincatto/box2d/blob/main/include/box2d/constants.h)).

---

## ***How We Got Here***

---

*Incremental sweep and prune is a 1990s CPU idea. GPU engines first dropped it for full re-sorts, and PhysX brought it back by getting the swap information out of a parallel radix sort.*

```mermaid
timeline
    title Incremental broad phases, CPU to GPU
    1995 : I-COLLIDE - three sorted endpoint lists repaired by insertion sort, pair status updated at each swap
    2000s : CPU engines keep pair managers fed by add and remove events from their broad phases
    2009 : Tracy, Buss and Woods - large-scale SAP with insertion and removal, subdivided
    2010-2013 : GPU SAPs (gSaP and others) re-sort fully each step and rebuild pairs
    2013 : Split and merge sorting reuses last frame's order on the GPU for grids
    2010s : Bullet 3 OpenCL - an incremental 3-axis path written but left switched off
    2017 : PhysX 3.4 adds the GPU broad phase, eGPU
    2022 : PhysX 5.1 adds GPU aggregate broad phase
    2024-2025 : PhysX 5.5 and 5.6 add environment IDs and PxGpuBroadPhaseDesc for co-located RL
    April 2025 : PhysX 5.6 GPU source opened under BSD-3
    2026 : PhysX main fixes teleport overflow and duplicate reports; Warp-based sims stay stateless
```

- **I-COLLIDE (1995)** set the pattern: exploit "temporal coherence" so the per-step cost tracks motion ([paper](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).
- **Tracy, Buss and Woods (2009)** made CPU SAP scale with subdivision and fast batch insertion and removal ([paper](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)).
- **GPU SAPs of the early 2010s** re-sorted with radix sort and regenerated the pair list every step, because a radix sort costs the same whether or not the input is nearly sorted ([[Sweep and Prune Broad Phases on GPUs]]).
- **Oliveira, Esperança and Oliveira (SIBGRAPI 2013)** showed that reusing last frame's order pays on GPUs for grid sorts: sort only the elements that changed cell and merge them into the rest. Their GPU versions beat a radix or bitonic reference when 5% to 30% of elements changed, and improved whole simulations by "roughly 10%" ([PDF](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf)).
- **Bullet 3's OpenCL SAP** keeps previous sorted axes, `m_addedHostPairsGPU` and `m_removedHostPairsGPU` buffers and a `calculateOverlappingPairsHostIncremental3Sap` path, but the calls to it and to `init3dSap()` are commented out on master ([b3GpuSapBroadphase.cpp](https://github.com/bulletphysics/bullet3/blob/master/src/Bullet3OpenCL/BroadphaseCollision/b3GpuSapBroadphase.cpp)).
- **PhysX's `eGPU`** arrived in PhysX 3.4 ("Introduced a new GPU-accelerated broad phase"), GPU aggregates followed in 5.1, and environment-ID filtering and `PxGpuBroadPhaseDesc` in 5.5 and 5.6 ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md)). It is documented as "a GPU implementation of the incremental sweep and prune approach" with "ABP-style initial pair generation" for inserted shapes ([PxBroadPhaseType](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html)). When the GPU code was opened in April 2025, its internals became readable; the rest of this note's PhysX detail comes from that source on main (commit of Nov 26, 2026).

---

## ***How It Works***

---

*PhysX's design is the one to understand: full radix sorts that start from last step's order, ranks that say how far each endpoint moved, and a load-balanced kernel that tests only the crossings. The other designs are simpler and fit other workloads.*

### PhysX eGPU - The Pipeline

The host function `PxgCudaBroadPhaseSap::update` launches these stages in order ([PxgCudaBroadPhaseSap.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgCudaBroadPhaseSap.cpp)):

```mermaid
flowchart TD
    A["Float boxes to integer boxes<br/>(translateAABBs, snap to grid)"] --> B["Mark removed boxes in last step's endpoint lists"]
    B --> C["Write this step's coordinates into the endpoint arrays,<br/>still in last step's order (markUpdatedPairs)"]
    C --> D["Radix sort endpoints on x, y, z;<br/>ranks start as 0,1,2,... so they record old positions"]
    D --> E["Prefix sums of start and end points<br/>(end-point histograms)"]
    E --> F["Count crossings per endpoint, scan<br/>(incremental comparison histograms)"]
    F --> G["performIncrementalSAP: one work item per crossing,<br/>3D box test, write found or lost pair"]
    G --> H["Insert new boxes: region histograms,<br/>box pruning against everything (found pairs)"]
    H --> I["Swap old and new integer boxes;<br/>split actor vs aggregate pairs; copy reports to host"]
    I --> J["Host: sort found and lost lists, remove duplicates,<br/>create or destroy shape interactions"]
```

All three axes are handled in the same launches, with `blockIdx.y` picking the axis. So unlike the one-axis GPU SAPs in MuJoCo Warp and Newton, this is a three-axis SAP.

### Getting Last Step's Order for Free - Ranks from the Radix Sort

The CPU trick was "repair last step's order". PhysX gets the same information from a full sort:

1. The endpoint arrays stay in last step's sorted order between steps.
2. A kernel writes this step's coordinate into each endpoint, in place, so the array is now nearly sorted.
3. `initializeRadixRanks` sets the rank array to $0, 1, 2, \dots$.
4. The radix sort reorders keys and ranks together. After it, `rank[k]` is the position that the endpoint now at position $k$ had last step ([broadphase.cu](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu), `initializeRadixRanks`, `updateHandles`).

So the sort is not incremental: it is a normal multi-block radix sort with the same cost for any input. What is incremental is everything after it: $\lvert k - \text{rank}[k]\rvert$ says how far each endpoint moved in the order, and only endpoints that moved can have crossed anything.

### Turning Crossings into Found and Lost Pairs

For an endpoint now at position $k$ that was at position $r = \text{rank}[k]$:

- **It moved down** ($r > k$) or **up** ($r < k$). The kernel calls these down-passes and up-passes.
- **It can only change overlaps with endpoints of the other kind.** A start point checks end points, and an end point checks start points. The number of those in its swept range is the difference of two prefix sums: one array counts start points up to each position, one counts end points.
- **Down-passes look in this step's order, up-passes in last step's.** The source says: "Up sweeps sweep against the previous sorted handle list. Down-sweeps sweep against the new sorted handle list. This avoids missing any pairs." Two endpoints that pass each other while both move are then seen from at least one side.

For each crossing between box $a$ (the moving endpoint's box) and box $b$, the kernel decides with the 3D boxes, old and new. For a crossing that can create overlap on axis $x_k$:

$$\text{found} \iff \underbrace{B^{\text{new}}_a \cap B^{\text{new}}_b \neq \emptyset}_{\text{overlap now, all axes}} \;\wedge\; \underbrace{\neg\,\text{ov}_{k}(B^{\text{old}}_a, B^{\text{old}}_b)}_{\text{separated on this axis before}} \;\wedge\; \underbrace{\forall k' < k:\ \text{ov}_{k'}(B^{\text{old}}_a, B^{\text{old}}_b)}_{\text{overlapped on earlier axes before}}$$

In plain words: the pair overlaps in 3D now, it did not overlap on this axis last step, and it did overlap on every axis before this one in the order $x, y, z$. The last condition means that if a pair was separated on both $x$ and $y$ last step, only the $x$ pass reports it, so one pair is not found three times. A lost pair uses the same test with old and new boxes swapped (`isSeparatedBeforeAxis` and the `willFindPair` flip in `performIncrementalSAP`).

A short sketch of that decision, in the source's spirit (names shortened; the real kernel also applies group and environment filters, see [[Contact Filtering on GPUs]]):

```cuda
// ov(a, b, k): 1D overlap of two integer boxes on axis k.
__device__ bool separatedBefore(int axis, const IBox& a, const IBox& b) {
  for (int k = 0; k < axis; ++k)
    if (!ov(a, b, k)) return true;          // an earlier axis already separates them
  return false;
}
// Called once per start/end crossing on 'axis'. 'finds' is true when the crossing
// can create an overlap; then (cur, prev) = (new, old) boxes, else (old, new).
__device__ bool reportCrossing(int axis, bool finds, const IBox* nb, const IBox* ob, int a, int b) {
  const IBox* cur  = finds ? nb : ob;
  const IBox* prev = finds ? ob : nb;
  return intersects3D(cur[a], cur[b])        // overlapping on the 'after' side
      && !ov(prev[a], prev[b], axis)         // not overlapping on this axis on the 'before' side
      && !separatedBefore(axis, prev[a], prev[b]);  // report on the first separating axis only
}
```

- **`cur` and `prev`.** For a lost pair, "after" is last step and "before" is this step, so the same three tests detect the reverse change.
- **`intersects3D`.** All three axes, which is why a crossing on one axis is only a candidate.
- **`separatedBefore`.** The de-duplication rule across axes described above.

Duplicates can still arise. PhysX's host code sorts both lists by $(a, b)$ with a two-pass radix sort and drops adjacent repeats before using them (`purgeDuplicateFoundPairs`, `purgeDuplicateLostPairs` in [PxgAABBManager.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgAABBManager.cpp)). The Nov 2026 changelog also fixes a case where `eGPU` "could report the same pair twice ... when both objects of the pair moved a long distance in the same update" ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md)).

### Load Balancing the Crossings

An endpoint that did not move has zero crossings; one that moved across a crowded region may have thousands. One thread per endpoint would leave most lanes idle ([[Warp Divergence and Warp-Level Primitives]]). PhysX uses the count-scan-search pattern also seen in [[Sweep and Prune Broad Phases on GPUs|count-scan-expand sweeps]] and [[Merge Path Partitioning]]:

1. **Count.** For each endpoint and axis, crossings $c_k$ = difference of prefix sums over its swept range (`computeIncrementalComparisonHistograms_Stage1`).
2. **Scan.** Exclusive prefix sum $C_k = \sum_{j<k} c_j$, stored in two levels: a 64-bit base per warp and 32-bit offsets inside the warp, because the total "can exceed 32 bits" ([broadphase.cu](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu), `findIncrementalProjection`).
3. **Search.** Work item $w$ binary-searches the warp bases, then the offsets, to find its endpoint $k$ and its offset $w - C_k$ inside that endpoint's range.
4. **Write.** Each block counts found and lost results with warp scans, reserves space with one `atomicAdd` per kind, and writes pairs, dropping any past the capacity ([[Parallel Reduction and Scan]]; [[CUDA Memory Model and Atomics]]).

The kernel is launched with `__launch_bounds__(256, 6)`: six resident 256-thread blocks per SM (four on `sm_75`), because "the kernel needs the occupancy to hide its memory latency". The v5.13.0 changelog says its grid is now "sized to the GPU, all resident at the same time", a [[Persistent Kernels and Stream-K|persistent-kernel]] style loop over work blocks ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md); [[Occupancy and Latency Hiding]]).

### New, Removed and Teleported Objects

- **Removed boxes.** Their handles in last step's lists are cleared and their old bounds set empty; the counting kernel gives deleted projections zero crossings, and their projections are then set to `0xFFFFFFFF` so a second sort moves them to the end (`markRemovedPairsLaunch`, `markRemovedPairsProjectionsLaunch`). This note did not trace where their remaining pairs are torn down.
- **New boxes.** They have no old position, so crossing logic does not apply. PhysX inserts them with a second sort and a region-based "box pruning" pass that tests new boxes against all boxes, the "ABP-style initial pair generation" that "avoid[s] large spikes when inserting shapes" ([PxBroadPhase.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h); `generateFoundPairsForNewBoundsRegion`).
- **Teleports.** A box moved across the scene keeps its handle, so it goes through the crossing pass and crosses nearly every endpoint on the way. That is the expensive case; see the worked example below and [[#Where It Is Now|Where It Is Now]].
- **Co-located RL environments.** Many environments placed at the same coordinates overlap each other's boxes on every axis. PhysX can filter by environment ID and can write environment-ID bits into the high bits of the integer bounds, "virtually spreading the bounds over 3D space, which reduces the number of internal overlaps" ([PxBroadPhase.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h)). It is the same trick as a segment ID in the high bits of a sort key ([[Segmented Reductions and Sorts on GPUs]]).

### From Events to Per-Pair State

Found and lost lists go to host-mapped memory. On the CPU, the AABB manager turns them into created and destroyed overlaps, and the scene turns created overlaps into shape interactions with preallocated contact managers and destroyed ones into removals found through `findInteraction` ([PxgAABBManager.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgAABBManager.cpp); [ScPipeline.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/simulationcontroller/src/ScPipeline.cpp)). So in PhysX the pair objects that hold per-pair state are created and destroyed on the host, even when the broad phase, narrow phase and solver run on the GPU.

Buffers are fixed: `foundLostPairsCapacity` defaults to 256 × 1024 (262,144) found or lost pairs per step ([PxSceneDesc.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxSceneDesc.h)). On overflow PhysX warns that "the application needs to increase PxGpuDynamicsMemoryConfig::foundLostPairsCapacity ... otherwise, the simulation will miss interactions" ([PxgCudaBroadPhaseSap.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgCudaBroadPhaseSap.cpp)). An event lost is worse than a pair lost in a stateless design: a missed found pair stays missing until the boxes separate and meet again, and a missed lost pair keeps a stale interaction. A filter that drops a pair when it is found has the same effect if the rule changes later ([[Changing Contact Filters While a Simulation Runs]]).

### The Other Way - Diffing Two Sorted Pair Lists

Without a stateful sweep, found and lost pairs come from comparing two full pair lists. Encode each pair as a 64-bit key, smaller ID in the high bits, sort both lists, and search each in the other:

```cuda
// key = ((u64)min(i,j) << 32) | max(i,j); cur and prev sorted ascending, no repeats.
__device__ int find(const unsigned long long* a, int n, unsigned long long k) {
  int lo = 0, hi = n;
  while (lo < hi) { int m = (lo + hi) >> 1; if (a[m] < k) lo = m + 1; else hi = m; }
  return (lo < n && a[lo] == k) ? lo : -1;          // slot in a, or -1 if absent
}
__global__ void diff_pairs(const unsigned long long* cur, int n_cur,
                           const unsigned long long* prev, int n_prev,
                           int* prev_slot, int* cur_slot) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < n_cur)  prev_slot[i] = find(prev, n_prev, cur[i]);   // -1 means found this step
  if (i < n_prev) cur_slot[i]  = find(cur,  n_cur,  prev[i]);  // -1 means lost this step
}
```

- **The key.** Putting the smaller ID first makes $(i, j)$ and $(j, i)$ the same key; sorting by it groups one pair's entries and gives a canonical order ([[Deterministic and Batch-Invariant Kernels]]).
- **`find`.** A lower-bound binary search; about $\log_2 n$ probes, which stay in L2 for lists of a few hundred thousand keys.
- **`prev_slot`.** Not just a flag: for a persisting pair it is the old slot, so per-pair state can be gathered from last step's arrays. That is how found/lost and state carrying become one pass.
- **After the kernel.** A [[Parallel Reduction and Scan|scan]] over `prev_slot == -1` and `cur_slot == -1` compacts the found and lost lists.

A merge of the two sorted lists ([[Merge Path Partitioning]]) does the same in linear work; binary search is simpler and fast enough when lists are small. This is the stateless design plus one extra sort and search, and it is what Newton does at contact level rather than pair level ([[GPU Rigid-Body Contact Manifolds and Persistence]]). Bullet 3's switched-off incremental path did the host-side version: sort added and removed pairs, then binary-search them in the sorted pair array ([b3GpuSapBroadphase.cpp](https://github.com/bulletphysics/bullet3/blob/master/src/Bullet3OpenCL/BroadphaseCollision/b3GpuSapBroadphase.cpp)).

### Cheaper Lost Pairs - Recheck Last Step's List

Lost pairs are easier than found pairs: they are a subset of last step's list, so testing each old pair's boxes again finds them all, one thread per pair and no sort.

- **Box2D v3.3.** Each contact checks whether its two fat boxes still overlap and, if not, sets `b2_simDisjoint`; a later serial pass destroys those contacts. Found pairs come only from shapes whose fat box changed: they are queried against the tree and existing pairs are culled with a hash set of pair keys ([physics_world.c](https://github.com/erincatto/box2d/blob/main/src/physics_world.c); [broad_phase.c](https://github.com/erincatto/box2d/blob/main/src/broad_phase.c)).
- **Genesis (main, Dec 19, 2026).** Before rebuilding its pair list, each environment walks last step's pairs; for each pair whose boxes no longer overlap it zeroes that pair's slot in a contact cache indexed by a precomputed `geom_pair_idx[i_ga, i_gb]` table. The cache holds normals and depth bounds that warm-start the next detection ([broadphase.py](https://github.com/Genesis-Embodied-AI/Genesis/blob/main/genesis/engine/solvers/rigid/collider/broadphase.py)).
- **Jolt (CPU).** No found/lost lists from the broad phase. The contact cache is a hash map filled during this update; after "finalizing the contact cache, the contact removed callbacks will be called" for cached pairs not seen again ([ContactConstraintManager](https://jrouwe.github.io/JoltPhysics/class_contact_constraint_manager.html)).

A dense table like Genesis's works because each environment has few geoms, so all possible pairs fit; its memory grows with the number of geom pairs, not with the number of overlaps.

### Re-Sorting from Last Order - Radix, Odd-Even or Split and Merge

The backlog asked whether a GPU should keep last step's order with a parallel insertion-style sort instead of a full radix sort. The options:

| Method | Work | Passes / launches | Notes |
| --- | --- | --- | --- |
| Full radix sort, ranks from identity (PhysX) | $O(n \cdot \text{key bits} / \text{digit bits})$, any input | A few fixed passes | Old positions come free from the ranks |
| Odd-even transposition from last order | $O(n \cdot D)$, $D$ = largest move in the order | $D$ passes, each needs a grid-wide sync | Cheap only if every endpoint moves very few places |
| Insertion sort per world (Genesis) | $O(n + s)$ per world, sequential | One thread per environment | Good for many small worlds; serial inside a world |
| Split and merge (SIBGRAPI 2013) | Sort the $m$ moved keys, merge with $n - m$ unmoved | Sort + one merge | Won for 5% to 30% moved; needs a "did it move" test |

Odd-even transposition finishes in at most $D$ passes because each pass can move an element one place. In this note's simulation below, $D$ was 45 positions (1% motion) and 166 (5% motion) for 200,000 endpoints, so 45 to 166 grid-wide passes. A radix sort of 200,000 32-bit keys needs a handful of passes. The estimate (this note's, untested) is that odd-even only wins inside one block's shared memory, for small worlds, where a pass needs only `__syncthreads()`. Sorting overlapping windows of $C$ elements instead of swapping neighbours needs only about $D/(C/2) + 1$ passes, so one or two when $D$ is below $C$ ([[Incremental Sorting of Slowly Changing Keys on GPUs#Window Repair for Depth Orders|window repair]]). PhysX's choice, a full sort that records old positions, gets the crossing information without depending on how far things moved.

### Worked Example - 100,000 Boxes

This note's NumPy simulation (not a GPU benchmark): $n = 100{,}000$ unit cubes, uniformly random in a cube of side 79.4, so density 0.2 boxes per unit volume. Each box moves a fixed distance in a random direction. Numbers for the $x$ axis only:

| Quantity | 1% of box size per step | 5% per step |
| --- | --- | --- |
| Overlapping pairs $\lvert\mathcal{P}\rvert$ | 78,492 | 78,492 |
| Found + lost pairs | 794 + 757 | 3,884 + 3,838 |
| One-axis candidates, full sweep (no subdivision) | 125,228,873 | 125,228,873 |
| Start/end crossings, incremental | 827,035 | 4,141,913 |
| Mean / max move in the order (positions) | 12.7 / 45 | 62.7 / 166 |

So the incremental pass tests about 150 times fewer candidates than a full one-axis sweep at 1% motion, and about 30 times fewer at 5%. A box of size 1 m moving 1 m/s at 60 Hz moves 1.7% of its size per step, inside this range. The events are about 2% (1%) to 10% (5%) of the full pair list.

**The teleport case.** Take 4,096 environments of 50 shapes each: $n = 204{,}800$ boxes, 409,600 endpoints per axis. If a reset moves every box far enough to pass every other endpoint, each endpoint crosses up to about 409,600 others:

$$409{,}600 \times 409{,}600 \approx 1.7 \times 10^{11} \gg 2^{32} \approx 4.3 \times 10^{9}.$$

A 32-bit crossing counter overflows by a factor of about 40. That matches the failure the changelog describes: "the number of comparisons of the incremental sweep-and-prune on one axis could exceed 2^32 and overflowed", so created and deleted pairs were missed when "thousands of environments were reset by teleporting their objects" ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md); [issue 581](https://github.com/NVIDIA-Omniverse/PhysX/issues/581)). The fix was 64-bit totals with 32-bit offsets per warp, the two-level scan above. Even when it no longer overflows, a mass teleport makes the incremental pass do far more work than a fresh sweep, which this note's reading takes as the main reason batched RL simulators stay stateless.

```mermaid
xychart-beta
    title "x-axis tests per step, 100,000 boxes (millions; this note's simulation)"
    x-axis ["Full sweep", "Incremental, 5%", "Incremental, 1%"]
    y-axis "millions of tests" 0 --> 130
    bar [125.2, 4.14, 0.83]
```

---

## ***Where It Is Now***

---

*As of December 2026, PhysX is the one widely used GPU engine with an incremental broad phase, and its open source shows it still being hardened for RL-scale resets. The Warp-based simulators rebuild pair lists every step and recover pair identity by sorting.*

- **PhysX main (commit Nov 26, 2026; changelog heading v5.13.0).** Fixes for missed pairs when per-axis crossings exceeded $2^{32}$ after mass teleports ([issue 581](https://github.com/NVIDIA-Omniverse/PhysX/issues/581)), for duplicate created/deleted reports when both objects moved far, and for broad-phase corruption when poses are set through the direct GPU API; faster host-side sorting of the reported pairs; and a GPU-sized, all-resident grid for the incremental SAP kernel ([CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md)). Earlier entries in the same file added environment IDs for built-in filtering and `PxGpuBroadPhaseDesc` for "colocated reinforcement learning cases".
- **MuJoCo Warp and Newton.** Stateless: full sorts and full pair lists every step, with Newton matching contacts by sorted 64-bit keys ([[Sweep and Prune Broad Phases on GPUs]]; [[GPU Rigid-Body Contact Manifolds and Persistence]]).
- **Genesis.** Keeps each environment's endpoint order between calls ("so the insertion sort runs in near linear time"), rebuilds the pair list each step, and clears a dense per-pair cache for pairs that stopped overlapping ([broadphase.py](https://github.com/Genesis-Embodied-AI/Genesis/blob/main/genesis/engine/solvers/rigid/collider/broadphase.py)).
- **Box2D v3.3 (CPU, main Dec 2026).** Event-style: moved fat boxes find new pairs through a tree and a hash set; contacts detect their own loss. Its margin comment says the broad phase "now uses a two-phase refit and rebuild setup similar to Jolt" ([constants.h](https://github.com/erincatto/box2d/blob/main/include/box2d/constants.h)).
- **Bullet 3 OpenCL.** The incremental 3-axis path is present but switched off ([source](https://github.com/bulletphysics/bullet3/blob/master/src/Bullet3OpenCL/BroadphaseCollision/b3GpuSapBroadphase.cpp)).

---

## ***Trade-offs & Open Problems***

---

*Found and lost events save work and keep identities when motion is small, and cost the most exactly when an RL trainer resets everything. Sorting pair keys gives identity without events, at the price of rebuilding all pairs each step.*

| Design | Wins when | Loses when |
| --- | --- | --- |
| Incremental 3-axis SAP from radix ranks (PhysX `eGPU`) | One big world, smooth motion, many sleeping or slow bodies; per-pair objects that should live long | Mass teleports and resets; many shapes projecting to the same values ("can become a performance bottleneck", [PxBroadPhase.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h)); fixed event capacity |
| Full pair list + sorted-key diff | Batched small worlds; teleports are free; deterministic order | Full candidate generation every step; one extra sort of pair keys |
| Full list + recheck old pairs for loss (Box2D, Genesis) | Lost pairs in one parallel pass, no sort | Found pairs still need a query or a full rebuild |
| Dense per-pair table (Genesis) | Few geoms per world; $O(1)$ lookup | Memory grows with possible pairs, $O(g^2)$ per world |
| Hash map of pairs (Box2D pair set, Jolt cache) | Sparse pairs, CPU | GPU hash tables need sizing, probing and clearing of stale entries |

**Open problems.**

- **Resets.** An incremental pass costs more than a fresh one after a mass teleport. A switch to "treat teleported boxes as removed and re-inserted" would route them through the insertion path instead; this note did not find whether PhysX does that for poses set through the direct GPU API.
- **Host round trip.** PhysX creates and destroys pair objects on the CPU from the GPU's reports, and its latest changelog still tunes "the CPU cost of sorting the pairs that the GPU broadphase reports". A GPU-resident pair table updated straight from found/lost lists is the obvious next step; this note found no engine that ships one.
- **Capacity.** Event buffers have a fixed size; an overflow silently loses interactions until the next warning. Stateless designs also cap outputs, but a dropped pair there comes back next step.
- **Per-world batching.** PhysX runs one global SAP with environment-ID filtering and bit packing; the Warp simulators run one small SAP per world. A per-world incremental SAP with block-local odd-even re-sorting is untested ([[Per-World Sweep Directions for Batched Simulators]]).
- **Determinism.** Event order depends on atomics; PhysX sorts on the host. GPU pipelines that want bitwise repeatable state need that canonical sort too ([[Deterministic and Batch-Invariant Kernels]]).
- **Choosing per world.** When to use NxN, SAP or a BVH per world is open, and an incremental option adds a fourth choice (backlog: Choosing NxN, SAP or BVH Per World).

---

## ***Resources***

---

*The PhysX GPU broad-phase source is the main primary source; Box2D and Genesis show the simpler designs in readable code.*

**Code (read Dec 19, 2026)**

- PhysX GPU broad phase: [broadphase.cu](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu) (`performIncrementalSAP`, `computeIncrementalComparisonHistograms_Stage1`, `initializeRadixRanks`), [PxgCudaBroadPhaseSap.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgCudaBroadPhaseSap.cpp) (pipeline, duplicate purge), [PxgAABBManager.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/gpubroadphase/src/PxgAABBManager.cpp), [ScPipeline.cpp](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/source/simulationcontroller/src/ScPipeline.cpp).
- PhysX headers: [PxBroadPhase.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxBroadPhase.h) (`eGPU`, `PxGpuBroadPhaseDesc`), [PxSceneDesc.h](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/include/PxSceneDesc.h) (`foundLostPairsCapacity`).
- PhysX [CHANGELOG](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/CHANGELOG.md) and [issue 581](https://github.com/NVIDIA-Omniverse/PhysX/issues/581).
- Box2D: [broad_phase.c](https://github.com/erincatto/box2d/blob/main/src/broad_phase.c), [physics_world.c](https://github.com/erincatto/box2d/blob/main/src/physics_world.c), [solver.c](https://github.com/erincatto/box2d/blob/main/src/solver.c), [constants.h](https://github.com/erincatto/box2d/blob/main/include/box2d/constants.h).
- Genesis: [broadphase.py](https://github.com/Genesis-Embodied-AI/Genesis/blob/main/genesis/engine/solvers/rigid/collider/broadphase.py).
- Bullet 3: [b3GpuSapBroadphase.cpp](https://github.com/bulletphysics/bullet3/blob/master/src/Bullet3OpenCL/BroadphaseCollision/b3GpuSapBroadphase.cpp).

**Docs**

- PhysX 5.5.1 [PxBroadPhaseType](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html) and [PxGpuDynamicsMemoryConfig](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html).
- Jolt [ContactConstraintManager](https://jrouwe.github.io/JoltPhysics/class_contact_constraint_manager.html).
- "NVIDIA open-sources PhysX's GPU simulation code", CG Channel, April 22, 2025 ([article](https://www.cgchannel.com/2025/04/nvidia-open-sources-physxs-gpu-simulation-code)).

**Papers**

- Cohen, Lin, Manocha, Ponamgi, "I-COLLIDE", I3D 1995 ([PDF](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).
- Tracy, Buss, Woods, "Efficient Large-Scale Sweep and Prune Methods with AABB Insertion and Removal", 2009 ([PDF](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)).
- Oliveira, Esperança, Oliveira, "Exploiting Space and Time Coherence in Grid-based Sorting", SIBGRAPI 2013 ([PDF](https://www.lcg.ufrj.br/publications/pdfs/silvaoliveira-sibgrapi2013.pdf)).

---

## ***Related Notes***

---

*The broad-phase notes this one extends, the state it keeps alive, and the scan and sort kernels it is built from.*

- [[Sweep and Prune Broad Phases on GPUs]] — The stateless SAP this note compares against.
- [[Per-World Sweep Directions for Batched Simulators]] — Why a direction change forces a rebuild of incremental lists.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — The per-pair state that found and lost pairs keep alive, and Newton's sorted-key matching.
- [[Speculative Contacts and Contact Margins on GPUs]] — Margins that widen broad-phase boxes, the same slack that stops flicker.
- [[Batched Continuous Collision Detection on GPUs]] — Swept boxes, where large motion makes crossings expensive.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — Another SAP variant (STQ) that re-sorts every call.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Reuse between solver iterations with a skin instead of found and lost lists.
- [[Sorting and Hashing on GPUs]] — Radix sort under the pipeline, and GPU hash tables for pair sets.
- [[Segmented Reductions and Sorts on GPUs]] — IDs in the high bits of sort keys.
- [[Merge Path Partitioning]] — Load-balanced search over prefix sums, and merging two sorted lists.
- [[Parallel Reduction and Scan]] — The scans that count crossings and compact found/lost lists.
- [[Persistent Kernels and Stream-K]] — The all-resident grid of PhysX's crossing kernel.
- [[Occupancy and Latency Hiding]] — Why the kernel asks for six blocks per SM.
- [[Warp Divergence and Warp-Level Primitives]] — Uneven work per endpoint; warp scans for output slots.
- [[CUDA Memory Model and Atomics]] — Reserving output space with one atomic per block.
- [[Deterministic and Batch-Invariant Kernels]] — Canonical order for event lists.
- [[Ray-Tracing-Core Collision Detection]] — RT-core broad phases as another option; they keep no state between steps.
- [[Approximate Contact Search on GPUs]] — Reusing old pairs for cloth, at the risk of missing new ones.
- [[Contact Filtering on GPUs]] — Filter groups, environment ids and the host-side filter shader.
- [[Changing Contact Filters While a Simulation Runs]] — Why a pair ignored when found stays missing after the rule changes.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Split and merge, window repair and their break-even points.
