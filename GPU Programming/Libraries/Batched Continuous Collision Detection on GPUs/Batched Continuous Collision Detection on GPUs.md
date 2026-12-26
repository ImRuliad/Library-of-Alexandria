---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - rigid-bodies
  - collision-detection
  - continuous-collision
  - time-of-impact
aliases:
  - Batched CCD
  - GPU Continuous Collision Detection
  - GPU Time of Impact
  - Conservative Advancement on GPUs
status: complete
sources:
  - https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c
  - https://box2d.org/documentation_v3/constants_8h.html
  - https://box2d.org/posts/2024/08/releasing-box2d-3.0
  - https://jrouwe.github.io/JoltPhysics
  - https://jrouwe.github.io/JoltPhysics/_motion_quality_8h.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html
  - https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html
  - https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html
  - https://arxiv.org/abs/2112.06300
  - https://continuous-collision-detection.github.io/scalable_ccd
  - https://arxiv.org/abs/2012.04457
  - https://arxiv.org/abs/2411.06224
  - https://rabbit-hu.github.io/files/2025-C5D.pdf
  - https://arxiv.org/abs/2409.09918
  - https://arxiv.org/abs/2310.17274
  - https://arxiv.org/abs/2211.04045
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Time of Impact as a Root-Finding Problem|Time of Impact as a Root-Finding Problem]]
    - [[#Conservative Advancement|Conservative Advancement]]
    - [[#Worked Example - Why Grazing Hits Take Longer|Worked Example: Why Grazing Hits Take Longer]]
    - [[#Who Counts as Fast|Who Counts as Fast]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Stage After the Solve|The Stage After the Solve]]
    - [[#Why the Fast Bodies Are Independent|Why the Fast Bodies Are Independent]]
    - [[#A Warp per Fast Body|A Warp per Fast Body]]
    - [[#Taming Divergence in the Root Finder|Taming Divergence in the Root Finder]]
    - [[#Primitive-Level CCD for Meshes and Deformables|Primitive-Level CCD for Meshes and Deformables]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Continuous collision detection (CCD) finds when, inside a step, a fast body first touches something, then stops it there. Rigid-body engines run it as a separate stage after the main solve, only for the few bodies that move far in one step, which makes it a small, uneven, independent batch: a good GPU shape that no major GPU rigid-body engine ships as of December 2026.*

- **The job.** For each fast body, sweep its shape from the start pose to the end pose of the step, find the earliest time of impact (TOI) against everything it could hit, and move it back to that time. Box2D v3 does exactly this in a "continuous collision stage" after the solver ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)).
- **Why it batches.** Box2D sweeps ordinary fast bodies only against static geometry and bullets only against non-bullets, so no two sweeps depend on each other; the source says "This is deterministic because the order of TOI sweeps doesn't matter" ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)). Each fast body is one independent job.
- **Why it is awkward on a GPU.** The TOI loop runs a data-dependent number of iterations. With conservative advancement, "If d1 is divided by 2, then the number of iterations required doubles!" ([Catto 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)), so lanes in a warp finish at very different times ([[Warp Divergence and Warp-Level Primitives]]).
- **Where it is now (Dec 2026).** PhysX says "CCD and triggers are not GPU accelerated and are still processed on the CPU" ([GPU Rigid Bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)); Isaac Lab forces CCD off on GPU; Newton 1.9 offers speculative contacts and an experimental collision scheduler that it calls "not continuous collision detection" ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)). Batched GPU CCD does exist in research and robotics: Scalable CCD for meshes (up to 20x over the best CPU combination), GPU IPC solvers, and cuRobo's swept-sphere checks.

## ***The Problem***
---
*A discrete step only checks positions at the end of the step, so a body that moves farther than an obstacle's thickness can skip it. [[Speculative Contacts and Contact Margins on GPUs|Speculative contacts]] catch most of these on GPUs, but not bodies faster than the margin allows.*

- **Margins run out.** With a fixed 2 cm detection distance at 60 Hz, the no-overlap guarantee holds only up to $0.02 \times 60 = 1.2$ m/s ([[Speculative Contacts and Contact Margins on GPUs]]). Speed-scaled margins raise the limit to a cap; above the cap, bodies still tunnel. Newton's guide says plainly that when collision is skipped between substeps, "sufficiently fast bodies can travel beyond that extension and tunnel" ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)).
- **The real fix is a sweep.** A sweep asks where along the motion the body first touches something. That gives a guarantee for one body against static geometry, which margins cannot.
- **Sweeps are expensive and uneven.** A sweep is an iterative root-finding loop per body and per candidate, and the number of iterations depends on the geometry. Catto: stopping at TOI "can lead to a visual hitch", and "Sub-stepping eliminates hitching but it can become quite CPU intensive" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).
- **So GPU engines skip it.** PhysX's GPU pipeline keeps CCD on the CPU, and Isaac Lab states "CCD is not supported with GPU dynamics; Isaac Lab forces it off" ([solver tuning](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html)). Robot-learning workloads, with thousands of environments on one GPU, therefore get no sweep at all and depend on margins and small time steps.

The question for this note: can the sweep stage itself be batched on the GPU, after the main solve, for the few bodies that need it?

## ***Foundations***
---
*TOI is a one-dimensional root-finding problem: find the first time the distance between two moving shapes reaches a small target. Conservative advancement solves it by taking safe steps from one side; root finders with brackets solve it faster.*

### Time of Impact as a Root-Finding Problem

Let a body move from pose $x_0$ to pose $x_1$ during a step, with $t \in [0, 1]$ the fraction of the step, and let $d(t)$ be the distance between its shape and an obstacle at fraction $t$. The time of impact is

$$t^{*} = \min \{\, t \in [0, 1] : d(t) \le \delta \,\}$$

where $\delta$ is a small target distance. In plain words: the first moment the gap shrinks to the target. Box2D's TOI uses $\delta$ = `b2MaxFloat( b2_linearSlop, totalRadius - b2_linearSlop )` and accepts a hit within `0.25f * b2_linearSlop` of it ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)). Stopping slightly before contact, not at contact, leaves room for the next step's contact solve.

Three things make it hard:

- **Rotation makes $d(t)$ nonlinear.** Between poses, a rotating body's closest features change, so $d(t)$ has no simple formula.
- **Only the first root counts.** A body can touch, pass a corner and separate within one step; a method that finds any root may skip the first.
- **The result for a body is a minimum over candidates.** A fast body may sweep past many obstacles, and its stop time is the smallest TOI among them.

### Conservative Advancement

Conservative advancement (CA) takes steps that cannot overshoot. If $\mu$ bounds how fast the distance can shrink, measured per whole step, then from fraction $t_k$ with distance $d_k$ the next safe fraction is

$$t_{k+1} = t_k + \frac{d_k - \delta}{\mu}.$$

For a rigid body sweeping against a static obstacle, a simple (loose) bound is

$$\mu = \lVert \Delta c \rVert + \lvert \Delta\theta \rvert \, r_{\max}$$

where $\Delta c$ is how far the centre of mass moves in the step, $\Delta\theta$ how far the body turns, and $r_{\max}$ the farthest point of the shape from its centre of mass. In plain words: no point of the body can move farther than the centre's travel plus the arc swept by its farthest point, so stepping by "distance over that bound" can never pass through the obstacle. Catto's slide states the same: "the maximal motion along the distance vector must be less than the distance between the shapes" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).

CA is safe and simple, and it is the core of the Additive CCD (ACCD) method used in Codimensional IPC, which "monotonically approaches times of impact without error-prone, direct root-finding" and which the authors call "exceedingly simple and so easy to implement" ([Li, Kaufman and Jiang](https://arxiv.org/abs/2012.04457)). ACCD advances each pair by at most $(1 - s)$ of its gap over a speed bound and stops once the gap falls to $s$ times its starting value, with $s = 0.1$ ("we apply s = 0.1 in all examples") and notes that its stopping criterion "requires s > 0" to terminate. Its weakness is speed near contact: Catto again, "the time step is proportional to the closest distance, d1. But d1 can be arbitrarily small making the time steps arbitrarily small."

Box2D v3 avoids CA's slow tail. Its `b2TimeOfImpact` uses "the local separating axis method", which "seeks progression by computing the largest time at which separation is maintained", and solves each sub-problem with a bracketed root finder that alternates "Secant rule to improve convergence" and "Bisection to guarantee progress", capped at 50 root iterations and 20 outer iterations ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)). Catto's slides give the reason: CA "tries to solve a root finding problem from one side", while "If we can somehow let the distance go negative, we can easily beat worst-case CA with simple bi-section".

### Worked Example - Why Grazing Hits Take Longer

Take a body moving in a straight line, without rotation, toward a flat wall at angle $\theta$ from the wall's normal, with the loose bound $\mu = \lVert \Delta c \rVert$. Each CA step closes only the normal part of the motion, so the remaining gap shrinks by a constant factor:

$$d_{k+1} - \delta = (d_k - \delta)(1 - \cos\theta) \quad\Longrightarrow\quad k \approx \frac{\ln(\varepsilon / d_0)}{\ln(1 - \cos\theta)}$$

with $\varepsilon$ the accepted tolerance. Using Box2D's tolerance $0.25 \times 0.005 = 0.00125$ m and a start gap $d_0 = 1$ m (this note's numbers):

| Angle to normal | Factor per step | Iterations |
|---|---|---|
| 0° (head-on) | 0 | 1 |
| 60° | 0.5 | about 10 |
| 85° (grazing) | 0.913 | about 73 |

A bound that projects the velocity on the contact normal fixes the pure-translation case, but rotation brings the same slow shrinkage back. On a GPU this means a warp of 32 fast bodies runs as long as its slowest lane: with 31 head-on or 60° hits at about 10 iterations and one grazing hit at 73, the warp does useful work in about $(31 \times 10 + 73) / (32 \times 73) \approx 16\%$ of its lane-iterations (this note's illustration).

### Who Counts as Fast

Box2D v3 routes a dynamic body to the continuous stage only when `maxVelocity * timeStep > saftetyFactor * sim->minExtent`, with `saftetyFactor = 0.5f` ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)). In plain words: a body is fast if, in one step, it moves more than half of its thinnest size.

Worked numbers (this note's, taking 5 cm as the smallest extent of a 10 cm box): at 60 Hz the threshold is $0.5 \times 0.05 \times 60 = 1.5$ m/s. A box dropped from 1 m lands at $\sqrt{2 \cdot 9.81 \cdot 1} \approx 4.4$ m/s, well above it. So "few fast bodies" holds for a settled scene, but in a scene where many things are falling or thrown, a large share of bodies can be fast in the same step, and a GPU implementation has to size its fast list for that.

## ***How We Got Here***
---
*TOI-based CCD grew up in CPU game engines, where a serial loop over a few fast bodies was cheap. GPU rigid-body engines kept the discrete solver on the GPU and either left CCD on the CPU or dropped it for margins. Batched GPU CCD grew up separately, in deformable simulation and robot motion planning.*

- **CA and TOI in CPU engines.** Catto's 2013 survey walks through conservative advancement, its slow tail and the bracketed root finder that Box2D uses ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).
- **PhysX: sweep CCD on the CPU.** PhysX's CCD is a "best-effort conservative advancement scheme" that by default runs one pass in which "all objects are attempted to be updated to the time of impact (TOI) of their first contact"; `ccdMaxPasses` permits more passes at higher cost, and CCD needs a scene flag, a per-pair `eDETECT_CCD_CONTACT` filter flag and a per-body flag ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html)). The GPU pipeline does not accelerate it ([GPU Rigid Bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)).
- **Jolt: per-body LinearCast.** "When stepping the body, its collision shape is cast from start to destination using the starting rotation", and the body is "placed back to where the collision occurred and will remain there until the next time step". Jolt chose this because "back stepping the entire simulation, is computationally heavy so was not implemented" ([Jolt docs](https://jrouwe.github.io/JoltPhysics); [EMotionQuality](https://jrouwe.github.io/JoltPhysics/_motion_quality_8h.html)).
- **2021, ACCD and Tight Inclusion.** IPC-style deformable solvers need CCD on every line-search step, for every vertex-triangle and edge-edge pair. ACCD (2021) made primitive-level CA simple and robust ([arXiv 2012.04457](https://arxiv.org/abs/2012.04457)).
- **2023, Scalable CCD.** Belgrod et al. redesigned the interval-based Tight Inclusion root finder "for massively parallel hardware" and paired it with a sweep-along-one-axis broad phase, reporting up to 20x over the best prior CPU combination on large scenes ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300); [project page](https://continuous-collision-detection.github.io/scalable_ccd)).
- **2023, cuRobo.** NVIDIA's motion generator checks swept spheres between trajectory waypoints with only point-query signed distances, batched over many trajectories and seeds on the GPU ([arXiv 2310.17274](https://arxiv.org/abs/2310.17274)).
- **2024, Box2D 3.0.** A "hybrid speculative and time of impact approach" that "seems to prevent almost all dynamic versus static tunneling", with bullets for fast dynamic-versus-dynamic cases ([release post](https://box2d.org/posts/2024/08/releasing-box2d-3.0)). Its continuous stage runs as parallel tasks over fast bodies and then over bullets ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)).
- **2024 to 2025, GPU IPC and RT cores.** GIPC and StiffGIPC run IPC on the GPU and "use Continuous Collision Detection (CCD) to filter the search direction and prevent penetration" ([StiffGIPC](https://arxiv.org/abs/2411.06224)); RT-CCD builds swept-sphere curves for OptiX and traces mesh edges against them ([arXiv 2409.09918](https://arxiv.org/abs/2409.09918); [[Ray-Tracing-Core Collision Detection]]); C5D (TOG 2025) went the other way, a fast sequential CPU CCD for affine bodies ([C5D](https://rabbit-hu.github.io/files/2025-C5D.pdf)).
- **Dec 2026, Newton 1.9.** Speculative contacts and an experimental `CollisionSubstepScheduler`, no TOI ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)).

## ***How It Works***
---
*A batched CCD stage has four parts: pick the fast bodies, find their candidates with a swept bound, compute each body's earliest TOI, and move the body back. Box2D v3 is the cleanest reference design; the GPU version below is this note's mapping of it.*

### The Stage After the Solve

```mermaid
flowchart TD
    A["Integrate velocities and solve contacts (speculative rows included)"] --> B["Finalize bodies: test v*h > 0.5 * min extent"]
    B -->|slow| C["Accept end pose"]
    B -->|fast, not bullet| D["Append to fast list (atomic counter)"]
    B -->|fast bullet| E["Append to bullet list (atomic counter)"]
    D --> F["Fast pass: sweep each body against static shapes only"]
    F --> G["Move each body to its earliest TOI, recompute AABBs"]
    G --> H["Bullet pass: sweep each bullet against static, kinematic and dynamic non-bullets"]
    E --> H
    H --> I["Move bullets back, recompute AABBs, enlarge broad-phase proxies"]
```

How Box2D v3 does each box ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)):

- **Classify.** In `b2FinalizeBodiesTask`, a fast bullet goes to `bulletBodies` through `atomic_fetch_add( &stepContext->bulletBodyCount, 1 )`; other fast bodies go to `fastBodies`; slow bodies are "safe to advance". This is already a GPU-style stream compaction ([[Parallel Reduction and Scan]]).
- **Sweep.** `b2SolveContinuous` builds a sweep for the body and queries the static tree; bullets also query the kinematic and dynamic trees. For every candidate it calls `b2TimeOfImpact` with `input.tMax = continuousContext->fraction`, so the search never looks past the best TOI found so far, and keeps a result only if `0.0f < output.t && output.t < continuousContext->fraction`.
- **Filter.** The query callback skips the same body, sensors, other bullets, shapes and bodies that the filters say should not collide, and anything a custom user filter rejects. It also carries a guard to "Prevent pausing on chain segment junctions".
- **Fall back.** If the shape starts the sweep already touching (TOI of zero), it retries with "a small circle around the fast shape centroid" of radius `b2_speculativeDistance`, so the body is not frozen in place.
- **Move back.** The pose at the TOI is interpolated (`b2NLerp` for rotation, `b2Lerp` for the centre), and the AABBs are recomputed: "Must recompute aabb at the interpolated transform".

Velocity is not changed. The body simply loses the rest of the step, and the next step's contact solve, which now starts with the obstacle inside the speculative distance, handles the impact. PhysX describes the same loss as dropping "any remaining time", and Jolt notes that the body "will appear to go slower when it collides with high velocity" ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html); [EMotionQuality](https://jrouwe.github.io/JoltPhysics/_motion_quality_8h.html)).

### Why the Fast Bodies Are Independent

A general CCD stage is a sequential problem: moving body A back changes where body B can hit A. Box2D's split removes that coupling (this note's reading of the code):

| Pass | Sweeps against | Can its result change another sweep in the same pass? |
|---|---|---|
| Fast bodies | Static shapes only | No: static shapes do not move |
| Bullets | Static, kinematic and dynamic non-bullets, whose poses are final after the fast pass | No: bullets skip other bullets |

So each pass is a set of independent jobs, which is what a GPU needs. The price is coverage: two ordinary fast dynamic bodies can still pass through each other, which is why Box2D's release post says bullet-versus-dynamic handling "is not as robust" ([release post](https://box2d.org/posts/2024/08/releasing-box2d-3.0)). Jolt reports the opposite trade: its casts between moving bodies can raise contact callbacks "of contacts that may in the end not happen" when hits at different times interact ([EMotionQuality](https://jrouwe.github.io/JoltPhysics/_motion_quality_8h.html)).

### A Warp per Fast Body

A body usually has a handful to a few dozen candidates. Giving each fast body one warp, with candidates spread over lanes, keeps the per-body minimum inside the warp. A sketch (this note's code, mirroring Box2D's structure):

```cuda
__global__ void fast_body_toi(const int* fast_ids, const int* fast_count,
                              const int* cand_begin, const int* cand,
                              const Shape* statics, Body* bodies) {
    int w    = (blockIdx.x * blockDim.x + threadIdx.x) >> 5;
    int lane = threadIdx.x & 31;
    if (w >= *fast_count) return;                 // whole warp leaves together
    int b = fast_ids[w];
    Sweep sw = make_sweep(bodies[b]);              // start and end pose of this step
    float best = 1.0f;
    for (int k = cand_begin[w] + lane; k < cand_begin[w + 1]; k += 32)
        best = fminf(best, time_of_impact(sw, statics[cand[k]], best));
    unsigned bits = __reduce_min_sync(0xffffffffu, __float_as_uint(best));
    if (lane == 0) move_to_fraction(bodies[b], sw, __uint_as_float(bits));
}
```

Line by line:

- **`w`, `lane`**: one warp per fast body, 32 lanes per warp.
- **`if (w >= *fast_count) return;`**: the fast list's length is only known on the device, so the grid is launched for the worst case and surplus warps exit at once. Because `w` is the same for all 32 lanes, the warp leaves as a whole.
- **`make_sweep`**: the centre and rotation at the start and end of the step, the same data as Box2D's `b2MakeSweep`.
- **The loop**: each lane takes every 32nd candidate (from a swept-AABB query of the static BVH, done before this kernel) and runs a TOI query, passing `best` as the upper limit, like Box2D's `tMax`, so later queries stop early once they cannot beat it.
- **`__reduce_min_sync`**: a warp-wide minimum in hardware (compute capability 8.0 and later). Non-negative floats keep their order when their bits are read as unsigned integers, so the minimum of the bit patterns is the minimum TOI ([[Warp Divergence and Warp-Level Primitives]]).
- **`move_to_fraction`**: lane 0 interpolates the pose to the TOI and, in a full version, recomputes the body's AABB.

Lanes only share `best` at the end in this sketch. Sharing it mid-loop (a periodic warp minimum) lets slow lanes stop sooner, at the cost of extra shuffles.

The candidate list for each body comes from a swept bound: the union of the start and end AABBs, inflated for rotation, queried against the static [[GPU Tree Construction - LBVH, Radix Trees and Octrees|BVH]]. That is the same query a GPU broad phase already runs, with a bigger box.

### Taming Divergence in the Root Finder

The TOI loop is the part that diverges: per the worked example, a grazing or rotating hit can take seven times as many iterations as a head-on one. Batched-solver techniques from other vault notes apply directly (this note's mapping):

- **Bracketed root finding instead of plain CA.** Box2D's mix of false position (commented "Secant rule" in the code, though it uses the bracket ends) and bisection bounds the work at 50 root iterations per axis instead of letting CA crawl ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)); see [[Bracketed TOI Root Finders on GPUs]].
- **Iteration caps with a safe answer.** Box2D's TOI reports a failed state at 20 outer iterations; a batched version can stop at the current lower bound, which is always safe to move to, and leave the rest to the next step's contacts ([[Masked and Early-Exit Batched Solvers]]).
- **Work queues for the tail.** Put (body, candidate) pairs in a queue and let warps pull new pairs as lanes finish, as in [[Persistent Work-Queue Kernels for Uneven Independent Problems]], then reduce TOIs per body with an atomic minimum on the float bits ([[CUDA Memory Model and Atomics]]).
- **Regroup the stragglers.** After a few iterations, compact the unfinished queries into full warps ([[Lane Compaction Inside a Persistent Block]]) or hand the last few to a slower, simpler path ([[Thin-Tail Handoff in Batched Solvers]]).
- **Keep it inside the frame's graph.** The fast count changes every step. A captured [[CUDA Graphs|CUDA graph]] can launch for the worst case and exit early, or use a conditional node to skip the stage when the count is zero; Newton already records "a conditional branch for each possible horizon" for its collision scheduler ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)).

### Primitive-Level CCD for Meshes and Deformables

For cloth, soft bodies and IPC-style solvers, CCD runs between mesh primitives (vertex-triangle and edge-edge) whose vertices move linearly, and there can be millions of pairs. Scalable CCD is the reference GPU design ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)); [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] covers it in depth:

| Part | What it does |
|---|---|
| Broad phase, "Sweep and Tiniest Queue" | Built on [[Sweep and Prune Broad Phases on GPUs|sweep and prune]]: pick the axis along which box centres vary most, sort along it, queue pairs that overlap on that axis, test the other two axes; blocks of 32 queries use shared memory, and queues are preallocated |
| Narrow phase, GPU Tight Inclusion | Interval-based root finding that parallelizes "over interval splits instead of queries"; intervals go through alternating input and output queues, appended with `atomicAdd`, with a mutex updating the global TOI |
| Overflow | If the broad-phase output does not fit, split the boxes into two batches and restart; if the narrow-phase queue overflows, rerun "using half of the pairs" |
| Safety | Both phases are conservative: false positives allowed, no misses; a minimum separation of 0.2 times the starting distance avoids zero TOI |

The authors report the narrow phase "up to 80 times faster than CPU" and the whole pipeline up to 20x faster than a BVH with parallel CPU Tight Inclusion, on an RTX 3080 Ti ([paper](https://arxiv.org/abs/2112.06300)). Parallelizing over interval splits rather than over queries is the same divergence fix as the work queue above: easy queries finish and free their lanes, hard queries spread out.

Not every GPU solver uses exact CCD. Wang et al.'s two-way GPU cloth solver replaces it with a distance-based safe step, where each vertex moves at most half its nearest proximity distance; it reports the whole scheme about 5x faster at $\Delta t = 1/100$ s and 7x at $1/20$ s, at the cost of "10 to 20 percent more steps" ([arXiv 2211.04045](https://arxiv.org/abs/2211.04045)).

## ***Where It Is Now***
---
*As of December 2026, the GPU rigid-body engines used for robotics and games do not run TOI sweeps on the GPU. Batched GPU CCD is real but lives in deformable and IPC solvers and in robot motion planning.*

- **PhysX 5 (GPU pipeline).** CCD runs on the CPU ([GPU Rigid Bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)); Isaac Lab turns it off for GPU dynamics ([solver tuning](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html)). Speculative CCD, which inflates offsets inside the discrete step, is the remaining option ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html)).
- **Newton 1.9.0 (Dec 10, 2026).** Speculative contacts "do not compute a time of impact or advance bodies to impact". The experimental `CollisionSubstepScheduler` varies how often collision runs within a frame, adding passes when a conservative speed bound uses up the speculative distance, and its overflow flag "is not a continuous collision detection guarantee" ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)).
- **Box2D 3.x and Jolt.** Multithreaded CPU TOI stages for fast bodies ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c); [Jolt docs](https://jrouwe.github.io/JoltPhysics)).
- **IPC on the GPU.** GIPC and StiffGIPC run CCD on the GPU to filter every line-search step; in StiffGIPC's tables CCD is a small share of total time, for example 112 s of 2722 s (about 4%) in one of its runs ([StiffGIPC](https://arxiv.org/abs/2411.06224), share computed from its Table 3).
- **Robotics planning.** cuRobo checks swept spheres between waypoints with point-query signed distances and reports collision checking at about 10 ns per query at a batch of 100k ([arXiv 2310.17274](https://arxiv.org/abs/2310.17274)); RT-CCD puts swept spheres into OptiX curves, uses RT cores for traversal and reports up to 9x over cuRobo, with the caveat that it is "not exact" ([arXiv 2409.09918](https://arxiv.org/abs/2409.09918)).
- **CPU still wins for some shapes.** C5D (TOG, Aug 2025) is a sequential cone-casting CCD for convex affine bodies, about 10x faster than primitive-level ACCD inside affine body dynamics, and parallel across scenes rather than within one ([C5D](https://rabbit-hu.github.io/files/2025-C5D.pdf)).

Why PhysX keeps CCD on the CPU is not explained in its docs. Likely reasons, from what the docs list (this note's analysis): multi-pass CCD with resweeps, which is sequential by design; CCD contact modification through a user callback, `PxCCDContactModifyCallback`, which runs user CPU code; and small, uneven workloads that fit the GPU badly next to a large discrete solve.

## ***Trade-offs & Open Problems***
---
*A batched CCD stage buys a guarantee against static geometry for a small cost, but it loses time, misses fast-versus-fast cases and has to live with divergent root finding.*

| Choice | Gains | Costs |
|---|---|---|
| Speculative margins only (GPU default) | No extra stage, no divergence | Tunnels above the margin's speed limit |
| Collision substep scheduling (Newton) | More collision passes only when needed | Not CCD; thin geometry can still be crossed within a substep |
| Fast-vs-static TOI stage | Guarantee against static geometry; independent jobs | Lost time ("hitch"); divergent iterations; extra kernels |
| Plus bullets vs dynamic | Covers projectiles | Bullets skip bullets; weaker for dynamic pairs |
| Full sequential TOI with resweeps | Best coverage | Serial; the reason it stays on CPUs |
| Primitive-level GPU CCD (Scalable CCD) | Conservative, scales to millions of pairs | Memory for queues; overflow restarts |

Open problems:

- **A shipped GPU rigid-body TOI stage.** None of the GPU engines checked runs one; the Box2D split shows it can be made of independent jobs (this note's observation).
- **Divergence budget.** How many root-finder iterations to allow before stopping at the safe lower bound, and how to regroup lanes cheaply, is open; the answer depends on how many hits are grazing or rotating.
- **Fast-versus-fast dynamic pairs.** Box2D, Jolt and PhysX each give up something here: robustness, exact callbacks or parallelism.
- **Rotation.** Jolt's LinearCast uses the starting rotation, so "the blue object rotates through the green object in a single time step"; cuRobo assumes linear motion between waypoints, which it notes is not true for revolute joints ([Jolt docs](https://jrouwe.github.io/JoltPhysics); [cuRobo](https://arxiv.org/abs/2310.17274)).
- **Determinism.** Box2D's passes are order-independent, but a GPU version that reduces TOIs with atomics must make sure ties produce the same pose every run; a minimum is order-independent, which helps ([[Deterministic Control Flow from Floating-Point Reductions]]).
- **Ghosts from the move-back.** Stopping at a TOI against a corner a body would have slid past is the sweep-side version of a ghost collision; see [[Ghost Collisions and Internal-Edge Handling]].

## ***Resources***
---
*Catto's slides explain the algorithms; Box2D v3's source is the cleanest parallel design; the Scalable CCD paper is the GPU reference for meshes.*

- [Catto, Continuous Collision (GDC 2013)](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf): CA, its slow tail, bracketed root finding, hitching.
- [Box2D v3 solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c) and [distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c): fast and bullet lists, continuous stage, `b2TimeOfImpact`. [Constants](https://box2d.org/documentation_v3/constants_8h.html), [Releasing Box2D 3.0](https://box2d.org/posts/2024/08/releasing-box2d-3.0).
- [Jolt Physics docs](https://jrouwe.github.io/JoltPhysics) and [EMotionQuality](https://jrouwe.github.io/JoltPhysics/_motion_quality_8h.html): LinearCast and its limits.
- [PhysX advanced collision detection](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html) and [GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html); [Isaac Lab solver tuning](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html).
- [Newton collisions guide 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html): speculative contacts and `CollisionSubstepScheduler`.
- [Belgrod et al., Time of Impact Dataset and a Scalable Conservative Algorithm](https://arxiv.org/abs/2112.06300) and [Scalable CCD project](https://continuous-collision-detection.github.io/scalable_ccd).
- [Li, Kaufman and Jiang, Codimensional Incremental Potential Contact (ACCD)](https://arxiv.org/abs/2012.04457); [StiffGIPC](https://arxiv.org/abs/2411.06224); [C5D](https://rabbit-hu.github.io/files/2025-C5D.pdf).
- [cuRobo](https://arxiv.org/abs/2310.17274); [RT-CCD with hardware ray tracing](https://arxiv.org/abs/2409.09918); [Fast GPU-Based Two-Way Continuous Collision Handling](https://arxiv.org/abs/2211.04045).

## ***Related Notes***
---
*The contact notes cover what this stage backs up; the batched-solver and warp notes cover how to keep divergent TOI loops efficient.*

- [[Speculative Contacts and Contact Margins on GPUs]] — The GPU's first line of defence, and its speed limit.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — The contacts the next step builds after a body is moved back.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The main solve this stage runs after.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Another solver that relies on contacts, not sweeps.
- [[Warp Divergence and Warp-Level Primitives]] — Why grazing hits slow a whole warp, and warp-wide minimums.
- [[Bracketed TOI Root Finders on GPUs]] — The root finder inside each TOI query, caps and best-TOI sharing.
- [[Masked and Early-Exit Batched Solvers]] — Iteration caps and finished lanes in batched loops.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — How a BVH broad phase walks its tree on the GPU.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — Stack size and node width for the same walk.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Node width, refit bytes and rebuild intervals for collision trees.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Pulling (body, candidate) pairs from a queue.
- [[Parallel Reduction and Scan]] — Compacting the fast-body list.
- [[CUDA Memory Model and Atomics]] — Atomic append and atomic minimum on float bits.
- [[CUDA Graphs]] — A data-dependent stage inside a captured step.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Keeping data-dependent stops reproducible.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the BVH that swept queries walk.
- [[Lane Compaction Inside a Persistent Block]] — Planned: regrouping unfinished TOI queries.
- [[Thin-Tail Handoff in Batched Solvers]] — Planned: handing the last stragglers to another path.
- [[Ghost Collisions and Internal-Edge Handling]] — Planned: stops against corners a body would have passed.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The GPU mesh CCD pipeline: STQ broad phase, interval-split narrow phase, overflow reruns.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: primitive-level contact queries for thin shells.
- [[Sweep and Prune Broad Phases on GPUs]] — Sort-along-one-axis broad phases, and why long swept intervals are the hard case.
- [[Ray-Tracing-Core Collision Detection]] — RT-DCD and RT-CCD on OptiX, and Blackwell's hardware swept spheres.
- [[Collision-Free Line Searches in GPU IPC]] — The CCD-filtered Newton line search in GPU IPC solvers.
- [[Contact Filtering on GPUs]] — The rules behind "these two bodies should not collide".
- [[Conservative FP32 Rejection Before FP64 Tests]] — A cheap test in front of ACCD that must not change its answer.
