---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - continuous-collision
  - incremental-potential-contact
  - line-search
  - newton
aliases:
  - CCD-Filtered Line Search
  - Intersection-Aware Line Search
  - IPC Step Bound
status: complete
sources:
  - https://par.nsf.gov/servlets/purl/10190974
  - https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf
  - https://arxiv.org/pdf/2012.04457
  - https://arxiv.org/pdf/2112.06300
  - https://ipctk.xyz/python-api/ccd.html
  - https://arxiv.org/pdf/2308.09400
  - https://arxiv.org/html/2411.06224v4
  - https://arxiv.org/pdf/2605.04773
  - https://arxiv.org/html/2512.12151v2
  - https://arxiv.org/pdf/2512.12151v3
  - https://arxiv.org/pdf/2611.39802
  - https://min-tang.github.io/BVH-OR/files/eg2018.pdf
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://spirimirror.github.io/libuipc-doc/specification/scene_config/
  - https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/
  - https://github.com/spiriMirror/libuipc/pull/513
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Step Length for the Whole Mesh|One Step Length for the Whole Mesh]]
    - [[#Stopping Short of Contact|Stopping Short of Contact]]
    - [[#The ACCD Lower Bound|The ACCD Lower Bound]]
    - [[#The CFL-Inspired Bound|The CFL-Inspired Bound]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Line-Search Pipeline|The Line-Search Pipeline]]
    - [[#Swept Boxes Cover Every Shorter Step|Swept Boxes Cover Every Shorter Step]]
    - [[#One Kernel - Per-Pair Bound and Global Minimum|One Kernel: Per-Pair Bound and Global Minimum]]
    - [[#Zero and Tiny Steps|Zero and Tiny Steps]]
    - [[#Reusing the BVH Across Iterations|Reusing the BVH Across Iterations]]
    - [[#When the Step Bound Decides Termination|When the Step Bound Decides Termination]]
    - [[#Batched Environments|Batched Environments]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Incremental Potential Contact (IPC) keeps a mesh intersection-free by never taking a Newton step that continuous collision detection (CCD) has not cleared. On the GPU, that check is a per-pair time-of-impact bound reduced to one global step length, and its real cost is less the CCD kernel than how often it runs and how small it makes the step.*

- **The rule.** Each Newton iteration proposes a displacement $p$ for every vertex. CCD finds the largest $\alpha$ such that moving from $x$ to $x + \alpha p$ in a straight line crosses nothing, and the backtracking line search starts from $\min(1, \alpha)$ ([IPC, Algorithm 1](https://par.nsf.gov/servlets/purl/10190974)).
- **Stop short on purpose.** IPC's CCD targets a distance of $(1 - c)\,d_c$ with $c = 0.8$, so a pair may close at most 80% of its current gap per step ([IPC supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)); additive CCD (ACCD) stops once the gap falls to $s = 0.1$ of its starting value ([Codimensional IPC](https://arxiv.org/pdf/2012.04457)).
- **GPU shape.** Refit a BVH over boxes swept from $x$ to $x + p$, run ACCD per candidate pair in its own thread, and take the minimum with a warp shuffle and one atomic per warp. GIPC, StiffGIPC and AGIPC all follow this outline with linear BVHs ([GIPC](https://arxiv.org/pdf/2308.09400); [AGIPC](https://arxiv.org/pdf/2605.04773)).
- **What it costs.** In AGIPC's Table 1, CCD is about 3% to 19% of total time ([AGIPC](https://arxiv.org/pdf/2605.04773), shares computed from the table). The larger cost is "TOI locking": one close pair shrinks the whole mesh's step, so Newton needs many more iterations ([Zheng, Luo and Li](https://arxiv.org/html/2512.12151v2)).
- **Where it is now (Dec 2026).** The 2025 and 2026 work attacks the locking rather than the kernel: [[Per-Vertex Displacement Bounds Instead of Global CCD|per-vertex bounds]] instead of a global step (OGC), [[TOI Locking and Barrier-Free Penetration-Free Solvers|barrier-free solvers]] that call CCD less often, cumulative-step termination in libuipc, and per-environment bounds for batched robot rollouts (B-IPC, Nov 2026).

## ***The Problem***
---
*A Newton step that lowers the energy can still pass two surfaces through each other between its start and end. IPC fixes this with a line search that is also a collision check, and on a mesh with millions of primitive pairs that check runs every iteration.*

- **Plain backtracking is not enough.** A standard line search only checks the energy at the end point of a trial step. If a vertex jumps clean through a triangle, the barrier energy at the end point can look fine. The IPC authors note that standard back-tracking can accept such steps, which is why they add "a continuous, intersection-aware line search filter for 3D meshes" ([IPC, Sec. 4.4](https://par.nsf.gov/servlets/purl/10190974)).
- **It runs every Newton iteration.** "In each line search we first apply CCD to conservatively compute a large feasible step size along the descent step" ([IPC](https://par.nsf.gov/servlets/purl/10190974)). On the CPU, the exact bound over all candidates costs "generally one-third of the total timing cost in a single iteration" ([IPC supplement, Sec. 3](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)).
- **One number for the whole mesh.** The step length is a single scalar, so the closest-approaching pair anywhere sets it for every vertex. Zheng, Luo and Li call this "TOI locking": "each Newton update is truncated by the smallest time-of-impact (TOI)", "causing the earliest contact to stall the entire optimization step" ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **The GPU shape.** The candidate list is large and uneven, the per-pair work is a short loop of distance evaluations, and the answer is one minimum. That is a broad phase ([[Sweep and Prune Broad Phases on GPUs]] or a BVH), a narrow phase per pair ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]) and a [[Parallel Reduction and Scan|reduction]], all inside the Newton loop.

The question for this note: how does a GPU IPC solver compute a safe step bound fast, avoid redoing that work on every backtracking trial, and keep one close pair from stalling the whole solve?

## ***Foundations***
---
*The step bound is a minimum of per-pair times of impact along the Newton direction, computed to stop short of contact. Two cheap bounds make it fast: ACCD's distance-over-speed advance for each pair, and IPC's CFL-style bound for pairs that are already far apart.*

### One Step Length for the Whole Mesh

At Newton iteration $i$, with positions $x$ and search direction $p$, every vertex is moved along a straight line $x(\tau) = x + \tau\,p$. For each candidate pair $k$ (vertex-triangle or edge-edge), CCD returns a time $t_k \in (0, 1]$ such that the pair stays apart for $\tau \in [0, t_k]$. The line search starts from

$$\alpha_0 = \min\Big(1,\ \min_k t_k\Big)$$

and halves $\alpha$ until the energy decreases ([IPC, Algorithm 1](https://par.nsf.gov/servlets/purl/10190974); [GIPC, Algorithm 1](https://arxiv.org/pdf/2308.09400)). In plain words: take the shortest safe time over all pairs, never go past a full Newton step, then back off further if the energy rises.

Any $\alpha \le \alpha_0$ is also safe, because the straight path to $x + \alpha p$ is the first part of the path to $x + \alpha_0 p$. That is what lets backtracking skip a new CCD per trial (see [[#Swept Boxes Cover Every Shorter Step|below]]).

**Worked example (this note's numbers).** A cloth with a million candidate pairs where 999,999 pairs allow the full step and one fold allows $t = 0.01$ gives $\alpha_0 = 0.01$: every vertex moves 1% of its Newton displacement. If that fold keeps limiting the step, Newton needs on the order of a hundred iterations to cover a distance it could cover in a few. That is TOI locking in one line.

### Stopping Short of Contact

Barrier energies blow up at zero distance, so the line search must not land exactly at contact. IPC's supplement explains why it does not simply scale the TOI by a factor: rounding errors at tiny distances can still let intersections through, and a fixed factor can be overly conservative in some scenes. Instead, CCD "computes the step along $p_i$ that brings the primitives to distance $(1 - c)\,d_c$", where $d_c$ is their current distance, with ([IPC supplement, Sec. 4](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)):

| Pair type | $c$ | Closest allowed distance |
|---|---|---|
| Mesh primitive pairs | 0.8 | 20% of the current distance |
| Mesh to plane | 0.9 | 10% of the current distance |
| Large step that prevents element inversion | 0.8 | (same rule applied to inversion) |

After each accepted step, IPC also checks for edge-triangle intersections and negative tetrahedron volumes, and halves the step bound in the rare case one is found ([IPC supplement, Sec. 4](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)).

The same idea shows up under other names. Codimensional IPC writes the target as $\xi + s\,(d_{\text{cur}} - \xi)$ for thickness $\xi$, with $s$ "generally set to $s = 0.2$ or $0.1$" ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)); Scalable CCD uses a minimum separation of $0.2\,d_0$ ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)). All three say the same thing: let a pair close at most 80% to 90% of its present gap in one step.

### The ACCD Lower Bound

ACCD, from Codimensional IPC, is conservative advancement on a single primitive pair ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)). It first removes the pair's common motion by subtracting the mean displacement $\bar p$, then bounds how fast the gap can close:

$$l_p = \max_{i \in A} \lVert p_i \rVert + \max_{j \in B} \lVert p_j \rVert$$

In plain words: no point on primitive $A$ can approach any point on primitive $B$ faster than the fastest vertex of $A$ plus the fastest vertex of $B$, per unit of $\tau$. So if the gap above thickness is $d - \xi$, advancing by

$$t_l = (1 - s)\,\frac{d - \xi}{l_p}$$

cannot bring it below $s\,(d - \xi)$. The paper's loop repeats this: move by $t_l$, recompute the distance, take the next advance as $0.9\,(d - \xi)/l_p$ "for improved convergence", and stop once the gap would fall below the target $g = s\,(d_0 - \xi)$, returning the last time that keeps the gap above $g$. "We apply $s = 0.1$ in all examples", and the stopping rule "requires $s > 0$" to terminate. If the accumulated time passes the step's end, the pair does not collide in this step ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)). (The paper writes the gap as $(d_{sqr} - \xi^2)/(\sqrt{d_{sqr}} + \xi)$, which equals $d - \xi$ but avoids subtracting two nearly equal square roots.)

ACCD "does not target computing an exact TOI" but "obtains reliable, intersection-free steps towards TOI" ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)). Scalable CCD's benchmark still counted false negatives for ACCD on two scenes, which its authors put down to rounding in square roots ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300); [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).

**Worked example (this note's numbers).** A vertex 2 mm from a triangle, thickness $\xi = 0$, moving straight at it with $l_p = 0.5$ m over the full step, and $s = 0.1$. The target is $g = 0.2$ mm. The first advance is $t_l = 0.9 \times 0.002 / 0.5 = 0.0036$, after which the gap is exactly 0.2 mm. The next advance would go below $g$, so the pair returns $t = 0.0036$, about 90% of the true TOI of 0.004. Head-on motion finishes in about two passes; a vertex sliding past the triangle has $l_p$ much larger than the speed at which the gap actually closes, so it needs many small passes. The paper notes that ACCD's worst case is unbounded when displacements cannot be cancelled out ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)).

### The CFL-Inspired Bound

IPC's supplement adds a second, much cheaper bound for pairs that are not near contact ([IPC supplement, Sec. 3](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)):

- Let $\hat C$ be the pairs closer than the barrier's activation distance $\hat d$. Every other pair is at least $\hat d$ apart. Call the vertices of those other primitives $F$.
- Find the vertex $\ell \in F$ with the largest displacement $\lVert p_\ell \rVert$.
- Then $\alpha_F = \hat d / (2\,\lVert p_\ell \rVert)$ is safe for every pair outside $\hat C$: each of the two primitives moves at most $\alpha_F \lVert p_\ell \rVert = \hat d / 2$, so their gap cannot close by more than $\hat d$.
- Run conservative CCD only on $\hat C$ to get $\alpha_{\hat C}$ and start from $\alpha_0 = \min(\alpha_F, \alpha_{\hat C})$. Only when $\alpha_F < \tfrac12\,\alpha_{\hat C}$, that is when the cheap bound is much tighter than the CCD one, is the exact bound over all candidates computed.

The authors report the culling "effectively reduces CCD cost by two-orders of magnitude" for large steps and gives about a 50% speedup on all CCD costs and about 10% overall, while warning that $\alpha_F$ can be too small under fast motion ([IPC supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf); [IPC, Sec. 4.6](https://par.nsf.gov/servlets/purl/10190974)).

**Worked example (this note's numbers).** With $\hat d = 1$ mm and the fastest far-away vertex moving $\lVert p_\ell \rVert = 2$ cm over a full Newton step, $\alpha_F = 0.001 / 0.04 = 0.025$. The bound costs one max-reduction over vertices. It wins when the far-away motion is small, and it loses (forcing the exact pass) when a fast but distant object would cap the whole mesh at 2.5% of its step.

## ***How We Got Here***
---
*The CCD-filtered line search came with IPC in 2020; ACCD made the per-pair bound simple enough for GPUs in 2021; the GPU IPC solvers of 2023 to 2026 took it over almost unchanged; recent work goes after the global step itself.*

- **2018, BVH front tracking.** Wang, Tang, Manocha and Tong keep a bounding volume traversal tree (BVTT) front across frames on the GPU, refitting by default and restructuring only degenerate subtrees ([Eurographics 2018](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)). GIPC later cites it as the way BVHs "allow for efficient caching with temporal coherence".
- **2020, IPC.** Li et al. (ACM TOG 39(4)) introduce the intersection-aware line search, $\alpha \leftarrow \min(1, \text{StepSizeUpperBound}(x, p, \hat C))$, the CFL-inspired culling and conservative CCD with $c = 0.8$ ([IPC](https://par.nsf.gov/servlets/purl/10190974); [supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)).
- **2021, ACCD and Tight Inclusion.** Codimensional IPC adds thickness and ACCD ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)); Tight Inclusion gives a CCD that never misses ([[Bracketed TOI Root Finders on GPUs]]).
- **Dec 2021 to 2025, Scalable CCD.** A GPU broad and narrow phase built for exactly this query, tested inside IPC in PolyFEM ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300); [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).
- **2023 to 2024, GIPC and StiffGIPC.** GIPC (RTX 4090) "adopt[s] additive CCD (ACCD)", calls `updateBVHs()` inside each Newton iteration and sets $\alpha \leftarrow \min(1, \text{maxFeasibleStepSize})$ ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400)). StiffGIPC extends it to stiff affine-deformable bodies ([arXiv 2411.06224](https://arxiv.org/html/2411.06224v4)).
- **Aug 2025, OGC.** Offset Geometric Contact drops CCD from the solve: each vertex gets a conservative displacement bound $b_v = \gamma_p \min(d_{\min,v}, d^E_{\min,v}, d^T_{\min,v})$ with $\gamma_p = 0.45$, and a vertex that would pass it is truncated back onto it; detection reruns only once 1% of vertices hit their bounds ([OGC, ACM TOG 44(4)](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Dec 2025, barrier-free IPC.** Zheng, Luo and Li name TOI locking ([[TOI Locking and Barrier-Free Penetration-Free Solvers]]), replace the barrier with an augmented Lagrangian, and advance a separate intersection-free state by CCD; they report GIPC spending 154.66 s per time step in line search on one scene "as the BVH is reconstructed in every backtracking iteration" ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **2026, AGIPC and B-IPC.** AGIPC (SIGGRAPH 2026) uses "a stack-less BVH traversal, in contrast to the stack-based approach in StiffGIPC" ([arXiv 2605.04773](https://arxiv.org/pdf/2605.04773); [[Escape Links and Ropes - Stackless Tree Layouts]]). B-IPC (Nov 2026) batches IPC across robot environments and computes "the CCD step bound as the minimum over environment e's own pairs" ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)).

## ***How It Works***
---
*A GPU IPC line search is four kernels around a scalar: refit swept boxes, find candidates, bound each pair, reduce to the minimum. The engineering is in not repeating them, handling a zero result, and deciding what the bound means for convergence.*

### The Line-Search Pipeline

```mermaid
flowchart TD
    A["Newton direction p (after the PCG solve)"] --> B["Refit BVH over boxes swept from x to x + p, enlarged by d-hat"]
    B --> C["Traverse: candidate VF and EE pairs"]
    C --> D["Per pair: ACCD lower bound t_k (one thread per pair)"]
    D --> E["Warp min, then one atomicMin per warp"]
    E --> F["alpha = min(1, t_min)"]
    F --> G["Trial x' = x + alpha p"]
    G --> H["Find contact pairs within d-hat at x' and evaluate energy"]
    H -->|"energy rose"| I["alpha = alpha / 2"]
    I --> G
    H -->|"energy fell"| J["Accept x'; check convergence"]
    J -->|"not converged"| A
```

This follows GIPC's Algorithm 1, which updates the BVHs (enlarging bounding volumes), sets the step from ACCD, moves the state, recomputes contact pairs, and repeats while the energy has not decreased ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400)); AGIPC's Algorithm 1 has the same shape, with a BVH update before and after the line-search step and $\alpha$ halved on backtracking ([arXiv 2605.04773](https://arxiv.org/pdf/2605.04773)). Note the two kinds of collision query: a continuous one along $p$ (CCD, once per iteration) and a discrete one at each trial point (contact pairs within $\hat d$ for the barrier energy).

### Swept Boxes Cover Every Shorter Step

The broad phase for CCD bounds each primitive over its whole straight path: the box around its vertices at $x$ and at $x + p$, padded by $\hat d$ or the thickness. Because the path to $x + \alpha p$ for any $\alpha \le 1$ lies inside that box, the candidate list from the full step is valid for every shorter one (this note's reading of why one CCD per iteration suffices). The halving loop then needs only the discrete contact pairs at each trial point, not new CCD.

Where the boxes are kept matters for precision. B-IPC refits "boxes in single precision with outward rounding and confirm[s] candidate pairs with double-precision distance tests" ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)), the same split as Scalable CCD ([[Certified Floating-Point Decisions on GPUs]]).

### One Kernel - Per-Pair Bound and Global Minimum

A sketch of the narrow phase and reduction in one kernel (this note's simplified code, following the structure of ACCD; `dist`, `max_disp` and `Pair` are assumed helpers, and the displacements are taken as already centred):

```cuda
// One thread per candidate pair: ACCD bound, then a global minimum.
// t_min_bits holds the bit pattern of a non-negative double, initialised to 1.0.
__global__ void accd_step_bound(const Pair* pairs, int n,
                                const double3* x, const double3* p,
                                double xi, double s,
                                unsigned long long* t_min_bits) {
    int k = blockIdx.x * blockDim.x + threadIdx.x;
    double t = 1.0;                                       // default: full step is safe
    if (k < n) {
        Pair q = pairs[k];
        double lp = max_disp(q.a, p) + max_disp(q.b, p); // fastest the gap can close
        if (lp > 0.0) {
            double gap0 = dist(q, x, p, 0.0) - xi;       // gap above thickness now
            double g = s * gap0;                          // target: stop at 10% of it
            double tc = 0.0;
            double tl = (1.0 - s) * gap0 / lp;            // first advance: always safe
            for (int it = 0; it < MAX_IT; ++it) {
                double gap = dist(q, x, p, tc + tl) - xi; // gap after the advance
                if (tc > 0.0 && gap < g) break;           // would undershoot: keep tc
                tc += tl;                                  // accept the advance
                if (tc >= 1.0) { tc = 1.0; break; }       // no contact within this step
                tl = 0.9 * gap / lp;                       // next safe advance
            }
            t = tc;
        }
    }
    for (int o = 16; o > 0; o >>= 1)                       // warp minimum
        t = fmin(t, __shfl_down_sync(0xffffffffu, t, o));
    if ((threadIdx.x & 31) == 0)                           // one atomic per warp
        atomicMin(t_min_bits, (unsigned long long)__double_as_longlong(t));
}
```

Line by line:

- **`t = 1.0`**: threads past the end of the list, and pairs that cannot collide, contribute a full step, so they never lower the minimum.
- **`lp`**: the sum of the two primitives' largest vertex displacements, the speed bound from [[#The ACCD Lower Bound|Foundations]].
- **`g = s * gap0`**: the target gap; with $s = 0.1$ the pair may close 90% of its present gap.
- **The first `tl`**: $(1 - s)$ times gap over speed, which provably cannot bring the gap below $g$, so it is always accepted (the paper's "we always add our first lower bound step").
- **`if (tc > 0.0 && gap < g) break;`**: a later advance that would undershoot the target is rejected and the previous time is returned.
- **`tl = 0.9 * gap / lp`**: the next advance, using the new gap; the 0.9 is ACCD's convergence factor.
- **`MAX_IT`**: a cap on passes. ACCD's worst case is unbounded ([arXiv 2012.04457](https://arxiv.org/pdf/2012.04457)), and on a GPU one runaway pair holds its whole warp ([[Warp Divergence and Warp-Level Primitives]]).
- **The shuffle loop and `atomicMin`**: a [[Parallel Reduction and Scan|warp reduction]] cuts the atomics 32-fold; `atomicMin` on the 64-bit pattern works because non-negative IEEE doubles order like their bits read as unsigned integers ([[CUDA Memory Model and Atomics]]). This is this note's choice; the papers do not say how their minimum is taken.

The lanes of a warp finish at different times because pairs need different numbers of passes. Sorting or bucketing pairs by an estimate of their passes, or splitting the loop into rounds with a queue, are the usual cures ([[Persistent Work-Queue Kernels for Uneven Independent Problems]]); Scalable CCD's interval queue is the inclusion-based version of the same idea.

### Zero and Tiny Steps

A step bound of zero stalls Newton. Libraries handle it in different places:

| Where | What happens | Source |
|---|---|---|
| IPC post-step check | Halve the step bound if an intersection or inverted tetrahedron is found anyway | [IPC supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf) |
| Tight Inclusion returns $t^* = 0$ | Rerun with minimum separation 0, then scale the result by 0.8 | [Scalable CCD appendix](https://arxiv.org/pdf/2112.06300) |
| ipc-toolkit `TightInclusionCCD` | Defaults: tolerance $10^{-6}$, max iterations $10^7$, `conservative_rescaling` 0.8, plus an undocumented `SMALL_TOI` of $10^{-6}$ | [ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html) |
| ipc-toolkit `AdditiveCCD` | `conservative_rescaling` 0.9 by default, 0.99 as `COMPONENT_CONSERVATIVE_RESCALING` | [ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html) |
| ipc-toolkit `NarrowPhaseCCD.Mode` | `STANDALONE` applies "its own conservative strategy"; `COMPONENT` returns "the raw time of impact" for a piecewise driver; `COMPONENT_NO_ZERO_TOI` treats an exact zero as "unacceptable" | [ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html) |
| libuipc AL-IPC | CCD steps at or below `alpha_lower_bound` ($10^{-6}$) "do not advance the collision-free state or termination progress" | [libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/) |

ACCD's default of 0.9 in ipc-toolkit matches $1 - s$ for the paper's $s = 0.1$ (this note's reading; the docs only call it "the conservative rescaling value used to avoid taking steps exactly to impact"). ipc-toolkit's `compute_collision_free_stepsize` returns a value in $[0, 1]$, "1.0 if a full step and 0.0 is no step", and assumes the start state is intersection-free ([ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html)).

### Reusing the BVH Across Iterations

Between Newton iterations the mesh moves a little, so rebuilding the BVH from scratch wastes work:

- **Refit.** Keep the tree topology and recompute boxes bottom-up from the new swept boxes. Wang et al. call refitting "the optimal operation for BVH maintenance as long as the BVH retains its culling efficiency", and rebuild or restructure only subtrees their quality metric flags ([Eurographics 2018](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **Front tracking.** Store the BVTT front (the node pairs where the last traversal stopped) and update it by "sprouting" to children or "pruning" to a common parent, instead of traversing from the root. The catch is memory: about 900 MB for 524,288 primitives at their front-size limit ([Eurographics 2018](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **What GPU IPC papers say.** GIPC cites front tracking as an attraction of BVHs but does not say its own `updateBVHs()` refits rather than rebuilds ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400)); Zheng et al. report that GIPC reconstructs the BVH "in every backtracking iteration" ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)); AGIPC does not say ([arXiv 2605.04773](https://arxiv.org/pdf/2605.04773)). In B-IPC, link BVHs share structure through a template and are refit per environment ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)).
- **What libuipc ships (Nov 2026).** Its IPC mode keeps candidates across Newton iterations while all motion since the last detection stays inside a skin of a quarter of the smallest $\hat d$, and refits its BVH, rebuilding on every eighth request ([PR 513](https://github.com/spiriMirror/libuipc/pull/513)). The rule and its augmented Lagrangian counterpart are worked out in [[Active-Set-Aware CCD for Augmented Lagrangian Contact]].

The discrete contact query at each backtracking trial needs boxes at the trial point, not the swept ones, so a solver that rebuilds for it pays a full build per halving. Refitting a tree built once per iteration over the swept boxes, which already contain every trial point, avoids that (this note's suggestion, not benchmarked here). See [[Incremental GPU Broad Phases with Found and Lost Pairs]] for the same reuse question in rigid-body broad phases.

### When the Step Bound Decides Termination

Because the CCD bound can cap every step, solvers fold it into their stopping rules:

- **libuipc `newton/ccd_tol` (default 1.0).** "Newton convergence additionally requires the latest CCD step fraction to be at least this value": a frame cannot end normally while contact still clips the step ([libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/)).
- **libuipc cumulative-step exit.** With `newton/semi_implicit/enable` on (default), an accumulator $\beta$ updates as $\beta \leftarrow (1 - \alpha)\beta$ from iteration `K_min` = 6 on, and $\beta \le 10^{-3}$ is "an additional early-exit condition" ([libuipc Newton docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/)). In plain words: once the accepted steps have covered 99.9% of the way, stop even if a tiny step keeps recurring.
- **Barrier-free IPC.** Zheng et al. terminate when the remaining weight of the early states falls below $\varepsilon = 10^{-3}$, and adding this TOI-based termination to GIPC cut its Newton iterations about 3.3x on their animal-well scene, from 224.75 to 68.06 per step (Table 1 of [v3](https://arxiv.org/pdf/2512.12151v3), May 2026; v2 had 228.79 to 85.58, the 2.67x the text still quotes). [[Cubic Barrier and Dynamic Contact Stiffness]] uses the same running total with a much looser threshold.

**Worked example (this note's numbers).** With $\beta$ starting at 1 and every step clipped to $\alpha = 0.5$, $\beta$ halves each iteration from the sixth on, so $\beta \le 10^{-3}$ after ten clipped steps ($0.5^{10} \approx 0.00098$). With $\alpha = 0.01$ every time, it would take about 690 ($\ln 10^{-3} / \ln 0.99$), which is why locking, not the CCD kernel, dominates.

### Batched Environments

When many independent scenes run in one launch, the step bound must stay per scene: B-IPC computes "the CCD step bound as the minimum over environment e's own pairs", runs each environment's line search separately (halving up to 12 times), assigns each BVH traversal to one environment so no candidate spans two, and masks converged environments out of the active list ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)). In the kernel above, that turns the single `atomicMin` into a segmented minimum keyed by environment ([[Masked and Early-Exit Batched Solvers]]). The paper also notes the cost of lockstep: "PCG must finish the slowest active linear solve before CCD proceeds".

## ***Where It Is Now***
---
*As of December 2026, GPU IPC solvers compute the step bound with ACCD over a linear BVH, and it costs a single-digit percentage of run time in most published scenes. The active work is on reducing how much the bound slows convergence.*

- **Shipping design.** GIPC uses ACCD with a Karras-style LBVH ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400)); barrier-free IPC uses "a linear BVH" and ACCD too ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)); AGIPC's text names no CCD algorithm but uses a stack-less BVH ([arXiv 2605.04773](https://arxiv.org/pdf/2605.04773)); libuipc's default broad phase is `info_stackless_bvh` ([libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/)).
- **CCD share of time.** AGIPC's Table 1 (RTX 4090), shares computed from its CCD and total columns:

```mermaid
xychart-beta
    title "CCD share of total time in AGIPC (Table 1)"
    x-axis ["Fig 1", "Fig 15 92K", "Fig 15 174K", "Fig 13 1e4", "Fig 13 1e7", "Fig 14", "Fig 12a", "Fig 12b", "Fig 9", "Fig 10", "Fig 16"]
    y-axis "CCD share (%)" 0 --> 20
    bar [9.3, 6.0, 6.4, 8.9, 3.1, 3.7, 6.1, 3.9, 18.6, 4.6, 6.7]
```

- **GPU against CPU.** GIPC's Table 5 lists CCD at, for example, $2.08 \times 10^4$ s on the CPU against $1.19 \times 10^2$ s on the GPU for its Fig. 15 scene, about 175x ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400), as extracted from the table).
- **CCD can still dominate.** In barrier-free IPC, where Newton iterations drop sharply, "the cost of CCD surpasses the linear solver and becomes the dominating factor", 2.69x the PCG time on a stacked-cloth test ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **Avoiding the global bound.** OGC reports more than two orders of magnitude speedup, about 343x on average against GIPC on the GPU, by using per-vertex bounds instead of a global CCD step ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)); barrier-free IPC reports 26.9x to 103x per time step on its three scenes against GIPC with TOI-based or residual termination ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)). These are each paper's own comparisons on its own scenes.
- **Batched rollouts.** B-IPC (Nov 2026, H100) reports 4.9x to 10.0x over CGQIPC and 7.3x to 8.2x over libuipc for robot rollouts, without a CCD breakdown ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)).
- **CPU reference.** ipc-toolkit's `compute_collision_free_stepsize` with Tight Inclusion is the reference implementation of the bound, with Sweep and Tiniest Queue as one broad-phase option ([ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html)).

## ***Trade-offs & Open Problems***
---
*Every choice here trades safety margin against step length, or memory against rebuild time. The deep open problem is that one scalar step couples every contact in the scene.*

| Choice | Gains | Costs |
|---|---|---|
| ACCD per pair | Simple loop, little memory, no root finding | Unbounded passes when sliding; reported misses on the Scalable CCD benchmark |
| Tight Inclusion per pair | Never misses; tunable false positives | Double precision, interval queues, zero-TOI fallback |
| CFL-inspired bound for far pairs | One reduction replaces most CCD | Too small under fast distant motion, which forces the exact pass |
| Conservative target ($c = 0.8$, $s = 0.1$) | Keeps barriers finite and rounding safe | Each step closes at most 80% to 90% of a gap, so approach takes several iterations |
| One CCD per iteration, swept boxes | Backtracking needs only discrete queries | Swept boxes are larger, so more candidates |
| Rebuild BVH per backtrack | Simple | Reported as large line-search overhead in GIPC |
| Refit and front tracking | Reuses work across iterations | Quality decay; fronts cost memory |
| Per-vertex bounds (OGC; [[Per-Vertex Displacement Bounds Instead of Global CCD]]) | No global locking | Truncation changes the step; needs its own convergence argument |

Open problems:

- **Global step, local contacts.** A single $\alpha$ makes a fold in one corner slow the whole scene. Per-vertex bounds and barrier-free solvers relax it, but a barrier IPC solver with a provably safe per-region step is not in the papers read here (this note's observation).
- **Divergence in the narrow phase.** ACCD pass counts vary a lot between pairs; the papers do not report how GPU solvers schedule them. Queue-based rounds as in Scalable CCD are one answer ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).
- **Precision.** Single-precision boxes with outward rounding plus double-precision narrow phase is the common split; ACCD's misses are blamed on rounding in square roots, and a certified float ACCD is not described ([[Certified Floating-Point Decisions on GPUs]]).
- **Nonlinear motion.** Rigid and affine bodies rotate, so straight-line CCD over $x + \alpha p$ is only exact for the linearized step; ipc-toolkit's `NonlinearCCD` driver handles this piecewise on the CPU ([ipc-toolkit API](https://ipctk.xyz/python-api/ccd.html)).
- **Lockstep batches.** In batched solvers, CCD waits for the slowest environment's linear solve ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)).

## ***Resources***
---
*The IPC paper and its supplement define the line search; Codimensional IPC defines ACCD; the GPU papers show how it is run and what it costs.*

- [Li et al., Incremental Potential Contact (ACM TOG 39(4), 2020)](https://par.nsf.gov/servlets/purl/10190974) and its [technical supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf): CFL-inspired culling, conservative CCD constants.
- [Li, Kaufman and Jiang, Codimensional Incremental Potential Contact](https://arxiv.org/pdf/2012.04457): ACCD.
- [Belgrod et al., Scalable CCD](https://arxiv.org/pdf/2112.06300): GPU broad and narrow phase, zero-TOI fallback, IPC tests.
- [ipc-toolkit CCD API](https://ipctk.xyz/python-api/ccd.html): `compute_collision_free_stepsize`, defaults and modes.
- [GIPC](https://arxiv.org/pdf/2308.09400), [StiffGIPC](https://arxiv.org/html/2411.06224v4), [AGIPC](https://arxiv.org/pdf/2605.04773): GPU IPC solvers.
- [Zheng, Luo and Li, Robust and Efficient Penetration-Free Elastodynamics without Barriers](https://arxiv.org/html/2512.12151v2): TOI locking, line-search cost in GIPC.
- [Chen et al., Offset Geometric Contact](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): per-vertex bounds instead of CCD.
- [Luo et al., B-IPC](https://arxiv.org/pdf/2611.39802): per-environment step bounds.
- [Wang et al., BVH ordering and restructuring](https://min-tang.github.io/BVH-OR/files/eg2018.pdf): refit, restructure, front tracking on the GPU.
- [libuipc scene configuration](https://spirimirror.github.io/libuipc-doc/specification/scene_config/) and [Newton docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/): `ccd_tol`, cumulative-step exit.

## ***Related Notes***
---
*The CCD notes cover the per-pair query; the kernel notes cover the reduction, atomics and divergence this line search is built from.*

- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The exact, never-miss narrow and broad phase for the same query.
- [[Batched Continuous Collision Detection on GPUs]] — Conservative advancement and the wider CCD landscape.
- [[Bracketed TOI Root Finders on GPUs]] — Root finders inside each TOI query.
- [[Certified Floating-Point Decisions on GPUs]] — Error bounds for safe floating-point tests.
- [[Sweep and Prune Broad Phases on GPUs]] — The sort-based alternative to a BVH broad phase.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — How stackless BVH walks work and when they pay.
- [[8-Wide BVHs for Collision and Overlap Queries]] — A tree that is cheaper to refit, and when a refit stops paying.
- [[Leaf Size for Overlap and Contact Queries]] — Grouping edges and triangles to make the contact search cheaper.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — What to do when many refits have worn a tree out.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Avoiding that wear for layers that slide.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reusing broad-phase work across steps.
- [[Ray-Tracing-Core Collision Detection]] — RT cores as a broad phase for CCD.
- [[Parallel Reduction and Scan]] — The warp and block minimum behind the global step.
- [[CUDA Memory Model and Atomics]] — `atomicMin` on float bit patterns.
- [[Warp Divergence and Warp-Level Primitives]] — Why uneven ACCD loops waste lanes.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Queues for uneven per-pair work.
- [[Masked and Early-Exit Batched Solvers]] — Per-environment masking in batched solves.
- [[Krylov Solvers on GPUs]] — The PCG solve that produces the Newton direction.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — Vertex block descent, the solver OGC builds on.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — A bounded barrier with per-contact stiffness, and a line search checked 25% past the target.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Augmented Lagrangian contact, as in barrier-free IPC.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — Barrier-free IPC: the solver that removes TOI locking and makes CCD the main cost.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Reusing candidates and known contacts between iterations.
- [[Speculative Contacts and Contact Margins on GPUs]] — The rigid-body alternative to stopping at CCD.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the LBVHs these solvers refit.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — OGC and Divide-and-Truncate: per-vertex limits instead of one CCD step.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: OGC bounds and BVH refit for thin shells.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Finding each candidate pair once, from the cheaper side.
- [[Approximate Contact Search on GPUs]] — Why the candidate list must be complete, and when an approximate one can still help.
- [[Conservative FP32 Rejection Before FP64 Tests]] — Dropping far candidates in float32 before the FP64 swept test.
- [[Contact Matrix Assembly on GPUs]] — Building the contact part of the Newton matrix before each line search.
