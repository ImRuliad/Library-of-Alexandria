---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - broad-phase
  - bvh
  - augmented-lagrangian
  - incremental-potential-contact
aliases:
  - Active-Set-Aware CCD
  - Collision Candidate Reuse
  - Candidate Skin
  - Trajectory Candidate Reuse
status: complete
sources:
  - https://arxiv.org/pdf/2512.12151v3
  - https://arxiv.org/html/2512.12151v2
  - https://github.com/spiriMirror/libuipc/pull/513
  - https://github.com/spiriMirror/libuipc/pull/517
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_al.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_ipc.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/global_trajectory_filter.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/global_trajectory_filter.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/active_set_system/global_active_set_manager.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md
  - https://pypi.org/project/pyuipc/
  - https://min-tang.github.io/home/ICloth/files/icloth.pdf
  - https://min-tang.github.io/BVH-OR/files/eg2018.pdf
  - https://orbilu.uni.lu/bitstream/10993/42706/1/202208%20-%20Author%20Preprint%20ArXiv.pdf
  - https://ipctk.xyz/about/release_notes.html
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Questions, One Segment|Two Questions, One Segment]]
    - [[#Active Set, Colliding Pairs, Candidates|Active Set, Colliding Pairs, Candidates]]
    - [[#Why the Active Set Cannot Replace Detection|Why the Active Set Cannot Replace Detection]]
    - [[#The Skin|The Skin]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Lever 1 - Detect Once, Use Twice|Lever 1: Detect Once, Use Twice]]
    - [[#Lever 2 - Keep Candidates While the Segment Stays Close|Lever 2: Keep Candidates While the Segment Stays Close]]
    - [[#Lever 3 - Re-query Only the Vertices That Moved|Lever 3: Re-query Only the Vertices That Moved]]
    - [[#Lever 4 - Let Known Contacts Prune the Narrow Phase|Lever 4: Let Known Contacts Prune the Narrow Phase]]
    - [[#Refit or Rebuild|Refit or Rebuild]]
    - [[#A Small Test of the Reuse Rules|A Small Test of the Reuse Rules]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Barrier-free contact solvers made the linear solve cheap, which left collision detection as the biggest cost. The solver already knows most of its contacts from the last iteration, but it searches the whole scene again anyway. That knowledge can safely cut the search, though never replace it.*

- **The stated gap.** In barrier-free IPC, most of the continuous collision detection (CCD) cost is broad-phase BVH queries, which "currently do not exploit information from the active constraint set" ([Zheng, Luo and Li, v3](https://arxiv.org/pdf/2512.12151v3)).
- **What cannot be done.** Testing only the active constraints is unsafe. The no-penetration promise covers every pair in the scene, so a contact that has never been seen must still be found.
- **What can be done.** (1) Run one detection for both CCD questions in an iteration. (2) Keep the candidate list while nothing has moved more than a safety margin, the *skin*. (3) Re-query only the vertices that moved too far. (4) Use known times of impact to skip narrow-phase work.
- **What ships.** libuipc's augmented Lagrangian mode already does (1). Its plain IPC mode gained (2) in November 2026, as part of a change worth 1.17x to 1.33x per frame on four of five scenes ([PR 513](https://github.com/spiriMirror/libuipc/pull/513)). The augmented Lagrangian mode does not use (2) yet.
- **The catch.** In this note's small test, libuipc's skin of a quarter of the contact distance almost never allowed reuse in an augmented Lagrangian loop. A skin of 1 to 2 contact distances cut detections to about 54% and 34%, at the price of far longer candidate lists.

## ***The Problem***
---
*Once a solver needs only 10 to 30 cheap iterations per step, whatever each iteration does to the whole scene sets the speed. For barrier-free contact that is collision detection, and it starts from zero every time.*

[[TOI Locking and Barrier-Free Penetration-Free Solvers]] explains the method: an iterate $\hat x$ that may penetrate, a safe state $x$ that follows it as far as CCD allows, and a list of active contact constraints. Its CCD cost per time step, on an RTX 4090 ([v3](https://arxiv.org/pdf/2512.12151v3), Table 1; the last two columns are this note's arithmetic):

| Scene (v3 figure) | Newton iterations | PCG (s) | CCD (s) | Total (s) | CCD share | Speedup if CCD were free |
|---|---|---|---|---|---|---|
| Squishy balls (Fig. 1) | 30.09 | 1.229 | 3.124 | 5.367 | 58% | 2.4x |
| Chain rings (Fig. 3) | 16.13 | 0.114 | 0.499 | 0.657 | 76% | 4.2x |
| Animal well (Fig. 4) | 19.23 | 0.534 | 0.446 | 1.300 | 34% | 1.5x |
| Trapped squishy balls (Fig. 23) | 11.80 | 0.212 | 0.216 | 0.580 | 37% | 1.6x |
| Stacked cloth, easy (Fig. 25) | 23.26 | 0.312 | 0.839 | 1.598 | 53% | 2.1x |
| Stacked cloth, hard (Fig. 25) | 11.84 | 0.808 | 0.667 | 1.683 | 40% | 1.7x |

The last column is the ceiling from Amdahl's law, $1 / (1 - f)$ with $f$ the CCD share. In plain words: better detection can at most double or triple the speed of these scenes, and it takes most of that only if nearly all detection work goes away.

The authors call a "more efficient CCD scheme optimized for our constraint set expansion" a promising direction ([v3](https://arxiv.org/pdf/2512.12151v3)). They do not propose one. This note collects what exists and works out what a safe version has to look like.

## ***Foundations***
---
*Three lists are easy to confuse: contacts being enforced, pairs that collide on this segment, and pairs that might. Only the last one is expensive, and the skin is the tool for keeping it.*

### Two Questions, One Segment

Each outer iteration asks CCD two things about the straight segment from the safe state $x$ to the new iterate $\hat x$ ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2), Algorithms 1 and 3):

1. **`UpdateActiveSet`:** which pairs collide along the segment, and which new pair hits each vertex first? Those become constraints.
2. **`MaxStepSize`:** how far along the segment can the safe state go before the first hit anywhere?

The first needs a time of impact (TOI) for every colliding pair. The second needs only the smallest. Same segment, same pairs.

### Active Set, Colliding Pairs, Candidates

| List | Contents | Typical size | Cost to get |
|---|---|---|---|
| Active set | Pairs with a constraint and a multiplier $\lambda$ | Smallest that works | Kept from the last iteration |
| Colliding pairs | Pairs with TOI < 1 on this segment | Similar order | Narrow phase: one ACCD per candidate |
| Candidates | Pairs whose swept boxes come close | Much larger | Broad phase: BVH traversal over the whole mesh |

Constraints outlive collisions. In the paper an inactive constraint fades by a factor of 0.9 per iteration and is dropped below 0.01, so a pair stays listed for about 44 iterations after it separates. The active set is therefore a good guess at where contact will happen next, and only a guess.

### Why the Active Set Cannot Replace Detection

The safe state's guarantee is a statement about all pairs: no two primitives cross on the way from $x$ to $x + \alpha(\hat x - x)$. If the solver skips a pair because it is not in the active set, and that pair collides, the mesh tangles and stays tangled.

New contacts appear exactly where the active set has nothing to say: a fold closing for the first time, a fast object arriving. So "query only near the active constraints" is wrong as stated (this note's reading). Active-set information may do three things:

- **Reuse** a complete candidate list, when a bound proves it is still complete.
- **Order** the work, so likely contacts are tested first.
- **Prune** tests whose answer can no longer matter.

[[Per-Vertex Displacement Bounds Instead of Global CCD]] rests on the same principle: skip detection only while a distance bound covers what was not checked.

### The Skin

Molecular dynamics and granular codes have long used this trick, the Verlet list: collect neighbors out to a radius slightly larger than needed, then keep the list until something has moved far enough to matter. The extra radius is the **skin**.

A discrete element study gives each particle its own skin, $K\, v_p\, \Delta t$ for particle speed $v_p$ and $K$ skipped steps, and keeps the list valid while no particle has moved further than its skin. On CPU nodes it cut total run time by 38% to 70% over seven cases ([Local Verlet buffer](https://orbilu.uni.lu/bitstream/10993/42706/1/202208%20-%20Author%20Preprint%20ArXiv.pdf)). It also shows the trade-off: a larger skin means fewer searches and more pairs to test, so total time has a minimum.

For CCD the thing that moves is a whole segment, not a point. That changes the test, as shown below.

## ***How We Got Here***
---
*Reuse came to collision detection long before augmented Lagrangian contact did. Cloth solvers reused trees and skipped unmoved triangles in 2018; penetration-free GPU solvers picked the idea up in late 2026.*

- **2018, BVH ordering and restructuring.** Wang, Tang, Manocha and Tong keep the traversal front between frames. Rebuilding trees and fronts is "about one order of magnitude slower" than preserving them ([Eurographics 2018](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **2018, I-Cloth.** Between passes of its collision solver only vertices in colliding pairs move. I-Cloth splits triangles into a dynamic set and a static set and skips every static-static pair, since two unmoved triangles cannot newly collide. One frame needed 3.68x fewer box tests ([I-Cloth](https://min-tang.github.io/home/ICloth/files/icloth.pdf)).
- **Dec 2025, barrier-free IPC.** CCD becomes the main cost, and the authors name the missing link to the active set ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **Mar 2026, libuipc AL-IPC.** Genesis AI contributes the augmented Lagrangian pipeline ([pyuipc news](https://pypi.org/project/pyuipc/)).
- **Nov 2026, libuipc's reuse work.** A six-part CUDA series (PRs 512 to 517), which the project credits to NVIDIA ([pyuipc news](https://pypi.org/project/pyuipc/)). Part 2 adds the candidate skin, refits and stored-pair checks to the Newton loop ([PR 513](https://github.com/spiriMirror/libuipc/pull/513), merged Nov 25).

## ***How It Works***
---
*Four levers, from free to fiddly. The first shares one search between two questions, the second and third keep an old search alive, and the fourth trims the tests that follow.*

```mermaid
flowchart TD
    A["New iterate x_hat, safe state x"] --> B{"Has any vertex's segment shifted<br/>past the skin budget?"}
    B -- "no" --> E["Keep held candidates"]
    B -- "a few vertices" --> C["Refit, re-query only those<br/>against reference boxes"]
    B -- "many" --> D["Full detection with skin"]
    C --> E
    D --> E
    E --> F["One ACCD per candidate: TOI list"]
    F --> G["Global min: alpha for the safe state"]
    F --> H["Per-vertex min over new pairs:<br/>active set update"]
```

### Lever 1 - Detect Once, Use Twice

Both questions share a segment, so one broad phase and one narrow phase can answer both. The paper's pseudocode lists two separate CCD calls and does not say whether its code shares them. libuipc's AL loop does share them ([advance_al.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_al.cu), read Dec 25, 2026). Condensed:

```cpp
update_lambda();                       // multipliers from the full Newton step
prepare_ccd();                         // CCD segment: safe state -> iterate
detect_trajectory_candidates(1.0);     // ONE broad phase over the segment
alpha = filter_toi(1.0);               // TOI per candidate, and the global minimum
update_active_set();                   // per-vertex earliest pair, from the same TOIs
advance_non_penetrate_positions(alpha);
```

- **`detect_trajectory_candidates`** is the expensive line, and it appears once.
- **`filter_toi`** computes the narrow phase. Its per-candidate TOIs are kept, not thrown away after the minimum.
- **`update_active_set`** reads those stored TOIs and runs no detection of its own ([global_active_set_manager.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/active_set_system/global_active_set_manager.cu)).

libuipc also skips detection when the inner line search had to backtrack: that iteration goes straight back to the same subproblem, because only a full step updates the multipliers. So there is at most one detection per iteration, and sometimes none.

**What it saves.** If a solver ran two equal CCD passes, sharing would halve the CCD time. On the squishy balls that would take $5.367 - 1.562 = 3.805$ s, a 1.41x speedup (this note's estimate; it does not apply if the authors' code already shares).

### Lever 2 - Keep Candidates While the Segment Stays Close

**libuipc's rule for plain IPC.** A detection adds a skin $s = 0.25 \min \hat d$ to every leaf test, where $\hat d$ is the contact distance. Later Newton iterations keep the list while ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)):

$$2\sqrt{3}\,\big(\text{drift} + \max|dx_k|\big) \le s$$

Here $\max|dx_k|$ is the largest movement along any axis in the current step, and drift adds up the accepted steps since the last detection. In plain words: moving $m$ along each axis is at most $\sqrt3\, m$ in space, and two primitives can both move, hence the factor $2\sqrt3$. With $\hat d = 1$ mm the skin is 0.25 mm, so reuse needs drift plus step below $0.25 / 3.46 = 0.072$ mm.

The source comment states the payoff: held and fresh candidates give "the same minimum TOI and the same active-set multisets; only the pair order may differ" ([global_trajectory_filter.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/global_trajectory_filter.cu)). A debug switch, `UIPC_CHECK_ACTIVE_SET_REUSE=1`, checks a related shortcut at the start of each frame by running the skipped pass and comparing the active sets.

**The augmented Lagrangian version (this note's derivation).** In IPC the solver walks one path in small steps. In the AL loop both ends of the segment jump: the safe state moves up to $\hat x$, and $\hat x$ is a fresh solve. For vertex $v$, define its shift since the last detection as

$$\sigma_v = \max\big(\lVert x_v - x_v^{\text{ref}} \rVert,\ \lVert \hat x_v - \hat x_v^{\text{ref}} \rVert\big)$$

Both segments are straight, so at every time $t$ the vertex is within $\sigma_v$ of where it was on the reference segment. A pair's distance therefore changes by at most $\sigma_A + \sigma_B$, taking each primitive's largest vertex shift. ACCD also stops early, at a fraction $\eta$ of the pair's starting gap, and that target moves too. The list stays complete while

$$2\,(1 + \eta)\,\max_v \sigma_v \le s$$

In plain words: if no segment end has moved more than a bit under half the skin, no missing pair can have become a hit. With $\eta = 0.1$ and a skin of 1 mm, the limit is $1 / 2.2 = 0.45$ mm.

### Lever 3 - Re-query Only the Vertices That Moved

A global rule fails if one vertex moves too far. But a pair can only be missing if at least one side used up its half of the skin. So split the vertices:

- **Quiet:** $2(1 + \eta)\,\sigma_v \le s$. Two quiet primitives cannot form a missed pair.
- **Loud:** everything else. Only loud primitives need a new query, against all primitives.

This is I-Cloth's static-static argument with "did not move" relaxed to "did not move much" (this note's extension, not found in the papers read here). A sketch of the marking kernel:

```cuda
// Mark vertices whose segment left its budget, and move their reference.
__global__ void markLoud(int n, float budget,                 // s / (2 * (1 + eta))
                         const float3* x, const float3* xh,   // current segment ends
                         float3* xRef, float3* xhRef,         // ends at last query
                         unsigned char* loud) {
  int v = blockIdx.x * blockDim.x + threadIdx.x;
  if (v >= n) return;
  float a = length(x[v]  - xRef[v]);
  float b = length(xh[v] - xhRef[v]);
  bool L = !(fmaxf(a, b) <= budget);     // NaN counts as loud
  loud[v] = L;
  if (L) { xRef[v] = x[v]; xhRef[v] = xh[v]; }
}
```

- **`budget`** is the per-vertex share of the skin. Round it down a little so float32 error cannot hide a loud vertex ([[Certified Floating-Point Decisions on GPUs]]).
- **`!(... <= budget)`** instead of `>` makes a broken vertex trigger a query instead of silently passing.
- **The reference moves only for loud vertices**, so quiet ones keep accumulating shift against their old reference.

Then: any edge or triangle with a loud vertex is loud; drop held pairs that touch a loud primitive; refit the tree; query loud primitives against it; append the results with a scan or an atomic counter ([[Parallel Reduction and Scan]]).

**The trap.** Tree boxes must bound the *reference* segments, not the current ones. Take a skin of 1 mm and ignore $\eta$. Quiet B sits 0.5 mm to the right of its reference when A queries it. B later moves to 0.5 mm left of its reference, still quiet, but 1 mm from where A saw it. If A also moves 0.5 mm, the pair closed by 1.5 mm against a 1 mm skin, and a hit can be missed. Measured against B's reference, each side's movement stays within its half.

### Lever 4 - Let Known Contacts Prune the Narrow Phase

After the broad phase, known contacts can shorten the ACCD loops.

- **For $\alpha$: seed the minimum.** Test the active constraints first. Their smallest TOI caps $\alpha$, and any pair whose lower bound passes that cap can stop. ipc-toolkit's 2.0 alpha exposes this as `initial_earliest_toi`: "queries that cannot beat it stop early" ([release notes](https://ipctk.xyz/about/release_notes.html)).
- **For the active set: prune per vertex.** The global cap is wrong here, because a pair that hits late may still be the first hit for its own vertices. A new pair can be dropped only once its lower bound passes the best new TOI at *every* one of its vertices (this note's rule).

If one pass serves both questions, as in Lever 1, only the weaker per-vertex prune is valid for new pairs. The global cap still applies to pairs already in the active set, whose TOIs matter only for $\alpha$. Sharing the pass is worth more, since the broad phase dominates.

libuipc does the per-vertex filter with a 64-bit compare-and-swap minimum. It leaves existing pairs out of each vertex's minimum, finds them by binary search in a sorted key list, and merges new pairs with a stable radix sort so that an old pair keeps its multiplier over a duplicate ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md); [[Sorting and Hashing on GPUs]]).

### Refit or Rebuild

A refit keeps the tree's shape and recomputes boxes bottom-up. It is cheaper than a rebuild and gives the same candidates, because any tree with correct boxes finds every overlap. What suffers is traversal speed, as neighbors in the tree drift apart in space.

| Situation | Better choice | Why |
|---|---|---|
| One shared detection per iteration | Refit, rebuild now and then | Shape changes slowly between iterations |
| Two detections on the same segment | Neither: share the first | The second has identical boxes |
| Loud-only re-query | Refit | Few boxes change |
| Start of a time step, after big motion | Rebuild | Old order may be poor |

libuipc's default BVH honors only every eighth rebuild request and refits otherwise. Every AL-IPC detection asks for a rebuild, so in practice it gets one in eight ([PR 517](https://github.com/spiriMirror/libuipc/pull/517)). See [[Collision-Free Line Searches in GPU IPC]] for swept boxes and front tracking, and [[Incremental GPU Broad Phases with Found and Lost Pairs]] for sort-based reuse.

### A Small Test of the Reuse Rules

How often would Levers 2 and 3 fire in an AL loop? No paper read here measures it, so this note ran a toy (NumPy, float64, CPU):

- **Scene.** Ten elastic sheets of 40 nodes, stacked 1.3 mm apart, moving only vertically. A heavier patch of the top sheet starts downward at 1.5 m/s. 60 steps of 10 ms.
- **Solver.** The paper's outer loop with $\delta = 1$ mm, $\mu = 0.1 \max H_{ii}$, decay 0.9, earliest new pair per vertex and $K_{\min} = 2$. It took 6.8 outer iterations per step.
- **Reuse.** Lists start fresh each time step. "Vertices queried" for the global rule is the share of iterations that ran a full detection.

| Skin | Global rule: detections run | Per-vertex rule: vertices queried | Candidates held per iteration (global) |
|---|---|---|---|
| 0.25 $\delta$ | 100% | 76% | 113 |
| 0.5 $\delta$ | 82% | 50% | 425 |
| 1 $\delta$ | 54% | 33% | 950 |
| 2 $\delta$ | 34% | 22% | 1,671 |
| 4 $\delta$ | 18% | 15% | 2,135 |

On average 24.5 pairs truly collided per iteration, out of 2,200 possible. Neither rule missed a colliding pair in any run, including runs with no impact and with a 5 m/s impact.

```mermaid
xychart-beta
    title "Detection work left (%), bars: global rule, line: per-vertex rule"
    x-axis "Skin (multiples of contact distance)" ["0.25", "0.5", "1", "2", "4"]
    y-axis "Share of full detection" 0 --> 100
    bar [100, 82, 54, 34, 18]
    line [76, 50, 33, 22, 15]
```

What it shows:

- **A quarter-distance skin is too thin here.** It allows a shift of $0.25/2.2 = 0.11\,\delta$. The iterate's median shift was $0.58\,\delta$ at the second iteration and still $0.21\,\delta$ at the fifth.
- **The iterate limits reuse, not the safe state.** From the second to the fifth iteration the safe state's median shift stayed below $0.01\,\delta$.
- **Per-vertex helps most at small skins**, where the lists are still short.
- **There is a floor.** One fresh detection per step is $1/6.8 = 15\%$ of the work, and both rules reach it. Going lower needs reuse across time steps.

Read this as a check of the logic and a rough guide to the skin, not as a performance prediction. The toy has no triangles or edges and no GPU timing. Its ten layers also saturate: at $4\,\delta$ nearly every possible pair is already on the list.

## ***Where It Is Now***
---
*As of December 2026, candidate reuse ships in one open GPU solver's barrier mode, and the augmented Lagrangian mode of that solver shares its detection but repeats it every iteration.*

- **libuipc, plain IPC.** On an RTX PRO 5000 Blackwell, PR 513 as a whole cut frame time as follows. The skin, refits, [[Conservative FP32 Rejection Before FP64 Tests|float32 rejection and stored pairs]] and leaner kernels (including [[Vertex Covers and Symmetric Self-Collision Queries|fewer edge and point queries]]) were not timed separately ([performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md)):

| Scene | Before (ms/frame) | After (ms/frame) | Speedup |
|---|---|---|---|
| anisotropic-cloth-small | 9.28 | 9.27 | 1.00x |
| rigid-wrecking-balls | 143.08 | 119.58 | 1.20x |
| stiff-gipc-case2 | 226.03 | 169.53 | 1.33x |
| mas-bunny | 67.95 | 57.83 | 1.17x |
| cube-wall-cloth | 123.92 | 98.20 | 1.26x |

- **libuipc, AL-IPC.** The AL loop calls `detect(alpha)` with the default `reusable = false`, which sets the skin to zero, and never asks whether old candidates still hold ([advance_al.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_al.cu); [header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/global_trajectory_filter.h)). It still benefits from the periodic refit. None of the five benchmark scenes is named as an AL-IPC run.
- **Measuring it.** `frame_stats()` now reports `trajectory_reuses`, the number of iterations that kept their candidates ([PR 513](https://github.com/spiriMirror/libuipc/pull/513)). No hit rates are published in the record.
- **ipc-toolkit.** The 2.0 alpha adds a CUDA LBVH, device-side additive CCD, per-vertex inflation for broad-phase boxes, and the `initial_earliest_toi` seed ([release notes](https://ipctk.xyz/about/release_notes.html)). Per-vertex inflation is the hook a per-vertex skin would need (this note's reading).
- **Barrier-free IPC.** v3 (May 2026) still lists active-set-aware CCD as future work.

## ***Trade-offs & Open Problems***
---
*Every form of reuse swaps searching for testing. Whether that pays depends on how crowded the scene is and how settled the iterate is.*

| Choice | Gains | Costs |
|---|---|---|
| One shared detection | Removes a whole broad phase | Must store a TOI per candidate |
| Global skin | One max-reduction decides; simple proof | One fast vertex cancels it |
| Per-vertex re-query | Local motion stays local | Reference copies, list surgery, harder proof |
| Larger skin | Fewer searches | More ACCD calls, more memory |
| Refit | Cheap and exact | Slower traversal as the tree ages |
| Seeded TOI | Shorter ACCD loops | Little help when the broad phase dominates |

- **What the skin should scale with.** libuipc ties it to $\hat d$, which suits IPC's shrinking Newton steps. For AL loops the natural scale is how far $\hat x$ moves between solves, which depends on $\mu$ and the time step. A skin that adapts per iteration is untested here.
- **Thin layers.** In cloth stacks the gap between layers is close to $\delta$, so a skin of $1\,\delta$ already reaches the next layer. These are the scenes where CCD hurts most.
- **Order and determinism.** Reuse keeps the set of pairs but not their order, so floating-point sums can differ in the last bits ([[Reproducible Floating-Point Summation]]).
- **Reuse across time steps.** The reference segment of the last iteration is a poor match for the next step's first one, which starts from a new prediction. Shifting the references by the predicted motion is one idea (this note's, untested).
- **Control flow.** Choosing between keep, re-query and full detection is a data-dependent branch each iteration. libuipc's graph replay is limited to its IPC mode; AL-IPC with graph capture crashed in its tests, cause unknown ([roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md); [[Keeping Solver Control Decisions in One CUDA Graph]]).
- **No published AL measurement.** Nobody has reported how much of the paper's CCD time these levers would recover on its own scenes.

## ***Resources***
---
*The paper states the problem; libuipc's source and pull requests show the current answer; the older cloth and particle papers hold the ideas behind it.*

- [Zheng, Luo and Li, Robust and Efficient Penetration-Free Elastodynamics without Barriers, v3](https://arxiv.org/pdf/2512.12151v3) ([v2 in HTML](https://arxiv.org/html/2512.12151v2)): the algorithm, Table 1 timings and the stated limitation.
- [libuipc PR 513](https://github.com/spiriMirror/libuipc/pull/513) and its [performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md): candidate reuse, refits and benchmarks. [PR 517](https://github.com/spiriMirror/libuipc/pull/517): how AL-IPC detections use the tree.
- libuipc source on main, read Dec 25, 2026: [advance_al.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_al.cu), [advance_ipc.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/engine/advance_ipc.cu), [global_trajectory_filter.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/global_trajectory_filter.cu), [global_active_set_manager.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/active_set_system/global_active_set_manager.cu).
- [libuipc CUDA backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md) and [roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md): the skin rule, the refit period and open items.
- [Tang et al., I-Cloth](https://min-tang.github.io/home/ICloth/files/icloth.pdf): incremental CCD with static and dynamic triangles.
- [Wang et al., Efficient BVH-based Collision Detection Scheme with Ordering and Restructuring](https://min-tang.github.io/BVH-OR/files/eg2018.pdf): refit, restructure and front reuse on GPUs.
- [Local Verlet buffer approach for broad-phase interaction detection in DEM](https://orbilu.uni.lu/bitstream/10993/42706/1/202208%20-%20Author%20Preprint%20ArXiv.pdf): per-particle skins and the search-versus-test trade-off.
- [ipc-toolkit release notes](https://ipctk.xyz/about/release_notes.html): the 2.0 alpha's GPU broad phase and seeded step size.

## ***Related Notes***
---
*The solver this serves, the detection kernels it calls, and other ways to avoid repeating a search.*

- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — The solver whose CCD cost this note is about.
- [[Collision-Free Line Searches in GPU IPC]] — Swept boxes, step bounds and BVH reuse in barrier solvers.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The narrow phase run on each candidate.
- [[Batched Continuous Collision Detection on GPUs]] — Conservative advancement and the wider CCD landscape.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — Limiting motion so that an old detection stays valid.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Direction-aware versions of those limits.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reuse between steps in rigid-body engines.
- [[Sweep and Prune Broad Phases on GPUs]] — The sort-based alternative to a BVH.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The tree walk that each detection runs.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: how these trees are built and refit.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — The barrier solver benchmarked in the same paper.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Multipliers and warm starts for rigid contact.
- [[Certified Floating-Point Decisions on GPUs]] — Rounding the skin test safely.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — Running the keep-or-search decision on the device.
- [[Parallel Reduction and Scan]] — The maximum shift and the list compaction.
- [[Sorting and Hashing on GPUs]] — Merging new pairs without losing old multipliers.
- [[Reproducible Floating-Point Summation]] — Why pair order changes the last bits.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Shrinking each search instead of reusing it.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repairing worn parts of the search tree instead of rebuilding.
- [[Conservative FP32 Rejection Before FP64 Tests]] — Making the detections that still run cheaper: stored pairs and a float32 test first.
