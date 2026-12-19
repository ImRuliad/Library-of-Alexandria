---
tags:
  - gpu-programming
  - kernels-and-optimization
  - physics-simulation
  - collision-detection
  - continuous-collision
  - time-of-impact
  - root-finding
  - warp-divergence
aliases:
  - TOI Root Finders
  - Bracketed Time of Impact
  - Bilateral Advancement
  - Secant-Bisection TOI
status: complete
sources:
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c
  - https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf
  - https://en.wikipedia.org/wiki/Regula_falsi
  - https://en.wikipedia.org/wiki/Secant_method
  - https://en.wikipedia.org/wiki/ITP_method
  - https://cran.r-project.org/web/packages/itp/vignettes/itp-vignette.html
  - https://arxiv.org/pdf/2009.13349
  - https://continuous-collision-detection.github.io/tight_inclusion
  - https://arxiv.org/abs/2112.06300
  - https://arxiv.org/abs/2012.04457
  - https://idanarye.github.io/bevy-tnua/parry2d/query/fn.cast_shapes_nonlinear.html
  - https://box2d.org/posts/2026/06/announcing-box3d/
  - https://github.com/erincatto/box3d
  - https://newreleases.io/project/github/erincatto/box2d/release/v3.2.0
  - https://docs.rs/crate/wgrapier3d/0.2.0
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html
  - https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Separation as a Function of Time|Separation as a Function of Time]]
    - [[#One-Sided vs Bracketed|One-Sided vs Bracketed]]
    - [[#The Bracketed Family|The Bracketed Family]]
    - [[#Worked Example - How Many Bisection Steps|Worked Example: How Many Bisection Steps]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Box2D's Local Separating Axis Loop|Box2D's Local Separating Axis Loop]]
    - [[#The Root Finder Inside It|The Root Finder Inside It]]
    - [[#A Small Experiment - Iterations and the Wrong Root|A Small Experiment: Iterations and the Wrong Root]]
    - [[#Mapping to a Warp|Mapping to a Warp]]
    - [[#Caps With a Safe Lower Bound|Caps With a Safe Lower Bound]]
    - [[#Sharing the Best TOI Mid-Loop|Sharing the Best TOI Mid-Loop]]
    - [[#Primitive-Level Root Finders|Primitive-Level Root Finders]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A time-of-impact (TOI) query is a one-dimensional root-finding problem on a separation function. Conservative advancement creeps up on the root from one side and can take hundreds of steps; bracketed finders (bisection mixed with false position) close in from both sides with a bounded step count, which is the property a GPU warp needs.*

- **The query.** Find the first fraction $t \in [0, 1]$ of a step at which the gap between two moving shapes shrinks to a small target. [[Batched Continuous Collision Detection on GPUs]] covers the stage that runs these queries; this note is about the loop inside one query.
- **Two families.** Conservative advancement (CA) only takes steps that cannot overshoot, so it is safe but slow near grazing contact: "If d1 is divided by 2, then the number of iterations required doubles!" ([Catto 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). Bracketed finders keep one time known to be clear and one known to be too close, and shrink the gap between them.
- **Box2D's design.** `b2TimeOfImpact` alternates a false-position step ("Secant rule to improve convergence") with a bisection step ("Bisection to guarantee progress"), capped at 50 root iterations, inside an outer loop over separating axes capped at 20 ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)).
- **The GPU angle.** A warp runs as long as its slowest lane ([[Warp Divergence and Warp-Level Primitives]]). Bracketing caps that tail, a cap can always return a safe lower bound, and lanes working for the same body can share the best TOI found so far so that hopeless queries quit early.
- **The catch.** A bracket over the whole step finds *a* root, not necessarily the *first*. In this note's experiment, every bracketed method missed a fast-spinning corner's first touch at $t = 0.076$ and returned $0.978$, while CA found it. Real designs combine a safe one-sided advance with a bracket on a short interval.

## ***The Problem***
---
*A GPU batch of TOI queries is only as fast as its slowest query, and plain conservative advancement has a long, data-dependent tail. The root finder decides both the average cost and the worst case.*

- **Uneven iteration counts.** Head-on hits converge in one or two steps; glancing or rotating hits take many more. Catto: "I found many cases where CA would need hundreds of iterations to converge" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). In a warp, the 31 easy lanes wait for the hard one ([[Masked and Early-Exit Batched Solvers]]).
- **Safety is one-sided.** Stopping a body too early costs a little lost motion; stopping it too late lets it tunnel. Any answer the finder returns, including one forced by an iteration cap, has to be early, never late.
- **The first root matters.** Rotation makes the separation curve wiggle. A finder that converges to a later root silently misses the real first contact.
- **Many queries per body.** A fast body is swept against several candidates, and only the smallest TOI counts. Work spent on a candidate whose TOI cannot beat the best one found is wasted.

So the design question is: which root finder gives a bounded worst case, never returns a late answer, finds the first root, and lets the lanes of a warp cooperate on the minimum?

## ***Foundations***
---
*TOI root finding works on a scalar separation function along an axis. One-sided methods advance by a safe bound; bracketed methods hold an interval that must contain the root and shrink it. Their convergence orders and worst cases differ, and the worst case is what a warp pays.*

### Separation as a Function of Time

Let shape A and shape B move during a step, with $t \in [0, 1]$ the fraction of the step. For a fixed axis $\mathbf{n}$ and a point $\mathbf{p}_B(t)$ on B, Catto's point-versus-plane separation is

$$s(t) = \mathbf{n}(t) \cdot \mathbf{p}(t) - w(t)$$

where $\mathbf{n}(t)$ and $w(t)$ describe A's face plane at time $t$. In plain words: the signed height of B's point above A's face, which "begins positive and goes negative" as they approach ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). The TOI is the first $t$ with

$$s(t) = \delta$$

for a small target $\delta$. Box2D sets $\delta$ = `b2MaxFloat( b2_linearSlop, totalRadius - b2_linearSlop )` and accepts $|s - \delta| <$ `0.25f * b2_linearSlop` ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)). With `b2_linearSlop` at 0.005 m, that is a tolerance of 1.25 mm. A separation along any single axis can only underestimate the true distance between convex shapes, so a time at which the axis separation is still above target is safe on that axis.

### One-Sided vs Bracketed

**Conservative advancement.** If $\mu$ bounds how fast the separation can shrink over a whole step, then from $t_k$ with $s_k$ the next safe time is

$$t_{k+1} = t_k + \frac{s_k - \delta}{\mu}.$$

For a body moving with centre displacement $\Delta c$ and rotation $\Delta\theta$ per step, with farthest point $r_{\max}$ from its centre, $\mu = \lVert \Delta c \rVert + |\Delta\theta|\, r_{\max}$ is a valid (loose) bound. In plain words: no point can move farther than the centre's travel plus its arc, so the step never overshoots. Every iterate is a time that is still clear, which is CA's great property: stop at any iteration and you have a safe answer. Catto's criticism is that CA "tries to solve a root finding problem from one side" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).

**Bracketing.** Keep two times $a < b$ with $s(a) > \delta$ and $s(b) < \delta$. By continuity a root lies between them. Each step evaluates $s$ at some $t \in (a, b)$ and replaces whichever end has the same sign. Catto's rules: "The root must always be bracketed and each iteration must reduce the bracket size", and "If we can somehow let the distance go negative, we can easily beat worst-case CA with simple bi-section" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). The left end $a$ plays the same role as CA's iterate: it is always clear, so it is always a safe answer.

### The Bracketed Family

| Method | Next point | Order of convergence | Worst case on $[a, b]$ |
|---|---|---|---|
| Bisection | $t = \tfrac{1}{2}(a + b)$ | Linear (halves the bracket) | $\lceil \log_2 ((b - a)/\varepsilon_t) \rceil$ steps, fixed |
| False position (regula falsi) | Line through the two bracket ends | Can drop to linear when one end never moves | Can stall: "the width of the bracket does not tend to zero" ([Regula falsi](https://en.wikipedia.org/wiki/Regula_falsi)) |
| Illinois | False position, but halve the kept end's value when the same end is kept twice | 1.442 ([Regula falsi](https://en.wikipedia.org/wiki/Regula_falsi)) | Usually fast, no clean bound |
| Secant (unbracketed) | Line through the two most recent points | Golden ratio, about 1.618 ([Secant method](https://en.wikipedia.org/wiki/Secant_method)) | "there is no guarantee that the secant method converges at all" |
| Alternate false position and bisection (Box2D) | Odd steps false position, even steps midpoint | Between the two | At most about twice bisection's count |
| ITP (2020) | False position, truncated toward the midpoint, projected into a window around it | Superlinear for smooth simple roots | Never more than bisection's count plus a small user-set slack $n_0$, so minmax optimal like bisection ([ITP method](https://en.wikipedia.org/wiki/ITP_method)) |

The false-position step is

$$t = a + (\delta - s_a)\,\frac{b - a}{s_b - s_a}.$$

In plain words: draw a straight line between the two bracket ends and take where it crosses the target. Box2D's code comments this as the "Secant rule", but because $a$ and $b$ are the bracket ends rather than the two most recent points, it is false position. Catto's slides call it that: "The false position method works when the function is close to linear in the region of the root", while "bisection can handle everything you throw at it" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).

ITP (Interpolate, Truncate, Project; Oliveira and Takahashi, ACM TOMS 2020) is the formal version of Box2D's trick: it is described as "the first root-finding algorithm that achieves the superlinear convergence of the secant method while retaining the optimal" worst case of bisection ([ITP method](https://en.wikipedia.org/wiki/ITP_method)). The R `itp` package uses defaults $\kappa_1 = 0.2/(b - a)$, $\kappa_2 = 2$, $n_0 = 1$, and on its repeated-root test needs 36 iterations where R's `uniroot` needs 65 ([itp vignette](https://cran.r-project.org/web/packages/itp/vignettes/itp-vignette.html)).

### Worked Example - How Many Bisection Steps

Box2D's tolerance is on distance, but bisection shrinks time. Near the root, $s(t) \approx \delta + s'(t^{*})(t - t^{*})$, so a distance tolerance $\varepsilon_d$ becomes a time tolerance $\varepsilon_t = \varepsilon_d / |s'|$, where $|s'|$ is the closing speed measured per step. Bisection then needs

$$n = \left\lceil \log_2 \frac{1}{\varepsilon_t} \right\rceil = \left\lceil \log_2 \frac{|s'|}{\varepsilon_d} \right\rceil.$$

Numbers (this note's), with $\varepsilon_d = 1.25$ mm at 60 Hz:

| Closing speed | Per step $\lvert s' \rvert$ | $\varepsilon_t$ | Bisection steps |
|---|---|---|---|
| 3 m/s | 0.05 m | 0.025 | 6 |
| 30 m/s | 0.5 m | 0.0025 | 9 |
| 300 m/s (a bullet) | 5 m | 0.00025 | 12 |

A hundredfold speed costs bisection only six more steps, and the count does not depend on the angle of approach. Single precision is enough: near $t = 1$, float values are spaced about $6 \times 10^{-8}$ apart, far below these tolerances. This fixed, small, shape-independent count is what makes bisection attractive in lockstep on a GPU, while CA's count depends on the geometry.

## ***How We Got Here***
---
*TOI root finding moved from CA in the 1990s, to bracketed finders in game engines, to inclusion-based and GPU-parallel finders for meshes.*

- **CA.** The one-sided safe step became the standard for rigid bodies, and later the core of Additive CCD (ACCD) for IPC, which "monotonically approaches times of impact without error-prone, direct root-finding" ([Li, Kaufman and Jiang](https://arxiv.org/abs/2012.04457)).
- **Box2D and bilateral advancement.** Catto's 2013 GDC talk explained why CA crawls and replaced it with a separating-axis loop around a bracketed false-position and bisection finder; in "failure cases I just revert to discrete collision" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). The same `b2TimeOfImpact` structure carries into Box2D v3 ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)).
- **2020, ITP.** A bracketed finder with bisection's worst case and secant-like speed, published for general use ([ITP method](https://en.wikipedia.org/wiki/ITP_method)). No physics engine checked for this note uses it.
- **2021, Tight Inclusion.** For mesh primitives, Wang et al. replaced the cubic-equation approach with inclusion-based bisection over time and the two surface parameters, conservative in floating point ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349); [project](https://continuous-collision-detection.github.io/tight_inclusion)).
- **2023, Scalable CCD.** The GPU version of that finder parallelizes "over interval splits instead of queries" ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)).
- **2026.** Box3D (alpha, June 30, 2026) lists "Continuous collision detection" and "Continuous physics for fast translations and rotations" without describing the method; Box2D v3.2.0 adds "Tunable continuous collision per body (safety factor)" ([Box3D post](https://box2d.org/posts/2026/06/announcing-box3d/); [Box3D repo](https://github.com/erincatto/box3d); [v3.2.0 notes](https://newreleases.io/project/github/erincatto/box2d/release/v3.2.0)).

## ***How It Works***
---
*Box2D's TOI is a two-level loop: an outer loop that picks a separating axis from the closest features, and an inner push-back loop that brackets and solves along that axis. A GPU mapping keeps that structure, runs one query per lane, caps iterations at a safe time, and shares the best TOI across a body's lanes.*

### Box2D's Local Separating Axis Loop

```mermaid
flowchart TD
    A["t1 = 0, t2 = tMax"] --> B["GJK distance at t1"]
    B -->|"distance <= 0"| O["Overlapped, t = 0"]
    B -->|"distance < target + tol"| H["Hit, t = t1"]
    B -->|otherwise| C["Build separation function from closest features at t1"]
    C --> D["Deepest point at t2: s2"]
    D -->|"s2 > target + tol"| S["Separated, t = tMax"]
    D -->|"s2 within tol"| E["t1 = t2, next outer iteration"]
    D -->|"s2 < target - tol"| F["Root finder on [t1, t2] for that point"]
    F --> G["t2 = root, push back: find new deepest point"]
    G --> D
    E --> B
    B -->|"20 outer iterations"| X["Failed, t = t1 (safe)"]
```

What each piece does ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)):

- **Separation function.** `b2MakeSeparationFunction` builds one of three types from the GJK cache: points (axis from `pointB - pointA`), faceA or faceB (the face normal of one shape, flipped if the separation is negative). `b2FindMinSeparation` searches the support point that is deepest along the axis at time $t$, an $O(n)$ scan over vertices; `b2EvaluateSeparation` re-evaluates a fixed pair of points in $O(1)$.
- **Push-back.** The root finder moves $t_2$ back to where the current deepest point reaches the target. Then the deepest point at the new $t_2$ is searched again, since another vertex may now be deeper. This repeats up to `b2_maxPolygonVertices` times. Catto: the polygon is moved to that time and the process repeats until no point is below the plane ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).
- **Advance.** When the deepest point at $t_2$ is within tolerance, `t1 = t2` ("Advance the sweeps") and the outer loop computes a fresh GJK distance there. $t_1$ is assigned nowhere else, so it only moves to times already checked.
- **Exits.** Overlapped at $t = 0$; hit at $t_1$; separated at `tMax`; failed if $s_1$ is already below target minus tolerance; and at 20 outer iterations, failed with $t = t_1$, commented "Root finder got stuck. Semi-victory."

### The Root Finder Inside It

The inner loop brackets with `a1 = t1`, `a2 = t2` and, for at most 50 iterations, picks the next time by parity: `t = a1 + ( target - s1 ) * ( a2 - a1 ) / ( s2 - s1 );` on odd iterations and `t = 0.5f * ( a1 + a2 );` on even ones. It evaluates $s$ with the cheap fixed-point function, stops when $|s - \delta| <$ tolerance (setting `t2 = t`), and otherwise moves `a1` up if $s > \delta$ or `a2` down if not ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)).

Why alternate instead of using Illinois or Brent's method (this note's reading): it is two lines, it needs no extra state, and the bisection half guarantees the bracket at least halves every two steps, so the 50-iteration cap should rarely bind: 25 bisection halvings shrink $[0, 1]$ to $2^{-25} \approx 3 \times 10^{-8}$, below float spacing near $t = 1$.

For a GPU the useful split is:

| Loop | Work per iteration | Bound |
|---|---|---|
| Outer (GJK, new axis) | GJK with cache plus support search, $O(n)$ | 20 |
| Push-back (new deepest point) | Support search, $O(n)$ | `b2_maxPolygonVertices` |
| Root (fixed point pair) | Two transforms and a dot product, $O(1)$ | 50 |

The innermost loop is uniform, cheap arithmetic that diverges only in its trip count; the outer loops carry the heavy, branchy GJK work.

### A Small Experiment - Iterations and the Wrong Root

To compare the finders on curves like those rotation produces, this note's script (Python, not from any source) models the lowest corner of a spinning, falling box above a floor, $h(t) = c + v t + r \sin(\theta_0 + \omega t)$ with $v$ and $\omega$ per step, target 5 mm and tolerance 1.25 mm as in Box2D, bracket $[0, 1]$, and CA with $\mu = |v| + r|\omega|$. Iterations to converge:

| Case ($c$, $v$, $r$, $\theta_0$, $\omega$) | Bisection | False position | Illinois | Box2D alternating | ITP | CA |
|---|---|---|---|---|---|---|
| Head-on: 1, -2, 0, 0, 0 | 9 | 1 | 1 | 1 | 3 | 2 |
| Spin 1 rad/step: 1, -2, 0.5, -1.2, -1 | 10 | 3 | 4 | 3 | 4 | 5 |
| Spin 3 rad/step: 1, -1.6, 0.5, -0.2, -3 | 10 | 6 | 5 | 5 | 4 | 6 |
| Whirl: 0.3, -0.2, 0.3, -0.75, -6 | 9 | 3 | 4 | 5 | 4 | 7 |

All methods agree on the TOI in the first three rows. The whirl row is the warning: the corner dips through the floor at $t \approx 0.076$, comes back up at $0.237$, and the whole box sinks below target only near $0.978$. Every bracketed method, started on $[0, 1]$, returned about $0.978$, a tunnel; CA returned $0.074$, just before the first touch. A bracket proves *some* root lies inside, and here three do.

Box2D's design sidesteps most of this: the push-back loop only brackets between $t_1$ and the time at which the currently deepest point reaches the target, and re-searches the deepest point every time. Catto still accepts some glancing misses, where a corner rotates in and out within a step ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). The general recipe (this note's) is to bracket only an interval on which the separation cannot have an earlier root: a CA step certifies that $[t_k,\, t_k + (s_k - \delta)/\mu]$ is root-free, and an inclusion test (below) certifies whole boxes.

### Mapping to a Warp

The natural mapping, as in [[Batched Continuous Collision Detection on GPUs#A Warp per Fast Body|A Warp per Fast Body]], is one fast body per warp and one candidate per lane. The root-finder choice then sets the warp's cost:

| Strategy | Warp time | Divergence | Notes |
|---|---|---|---|
| CA | Slowest lane's step count, unbounded in principle | High | Safe at every step |
| Fixed-count bisection (e.g. 12 steps) | Exactly 12 evaluations | None | Deterministic; wastes steps on easy lanes |
| Box2D alternating, early exit | Slowest lane, at most about 2x bisection | Moderate | Easy lanes finish in 1 to 3 steps |
| ITP, early exit | Slowest lane, at most bisection plus $n_0$ | Moderate | Same bound, fewer steps on average |

Fixed-count bisection is the lockstep option: each lane does the same arithmetic, so the warp never splits, at the cost of always paying the worst case. The adaptive options pay only the slowest lane, which bracketing caps. Which wins depends on the mix of easy and hard lanes; an adaptive finder with a cap close to the bisection count is rarely much worse than lockstep and usually much better (this note's reasoning, not a measured result).

### Caps With a Safe Lower Bound

Because the left end of every bracket, like every CA iterate, is a time with separation still above target, the finder can stop at any iteration and return it. Box2D does this at its outer cap (`t = t1`, "Semi-victory"); Tight Inclusion does it at its check limit, returning the earliest colliding interval it has, so the result stays conservative while "our algorithm will not respect the user specified accuracy when it terminates early" ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)).

On a GPU this turns a hard divergence problem into a budget: run at most $K$ rounds, then every unfinished lane reports its lower bound. The body stops a little early, which the next step's speculative contacts absorb ([[Speculative Contacts and Contact Margins on GPUs]]). The cost is lost motion for that body in that step, the "hitch" CCD always has.

### Sharing the Best TOI Mid-Loop

Box2D's continuous stage queries a body's candidates one after another and passes the best TOI so far as the next query's `tMax`, keeping a result only if it is smaller ([[Batched Continuous Collision Detection on GPUs]]). In a warp, the candidates run at once, so the sequential `tMax` trick becomes a periodic warp minimum. A sketch (this note's code):

```cuda
__device__ float body_toi(ToiQuery q, bool has_q, int rounds_cap) {
    const unsigned FULL = 0xffffffffu;
    bool  active = has_q;
    float best   = 1.0f;
    for (int r = 0; r < rounds_cap && __any_sync(FULL, active); ++r) {
        for (int i = 0; i < 4 && active; ++i)
            active = toi_iterate(q);                 // one bracket update
        float mine = (has_q && !active && q.hit) ? q.toi : 1.0f;
        best = fminf(best, __uint_as_float(
                   __reduce_min_sync(FULL, __float_as_uint(mine))));
        if (active && q.t_lo >= best) { active = false; q.hit = false; }
    }
    float tail = active ? q.t_lo : 1.0f;             // capped lanes: safe bound
    return fminf(best, __uint_as_float(
               __reduce_min_sync(FULL, __float_as_uint(tail))));
}
```

Line by line:

- **`active`, `best`**: whether this lane's query is still running, and the smallest TOI any lane has finished with.
- **Outer `for`**: a round of up to 4 root iterations per lane. `__any_sync(FULL, active)` is evaluated by all 32 lanes, so every lane agrees whether to run another round and all reach the reductions together.
- **`toi_iterate(q)`**: one step of the bracketed finder (false position or bisection), returning false when the query has hit, separated or overlapped. Lanes that finish early skip the rest of the inner loop.
- **`mine`**: finished lanes that found a hit offer their TOI; everyone else offers 1.0.
- **`__reduce_min_sync` on float bits**: non-negative floats keep their order when read as unsigned integers, so the hardware integer minimum (compute capability 8.0 and later) gives the float minimum ([[Warp Divergence and Warp-Level Primitives]]).
- **`q.t_lo >= best`**: this query's safe lower bound has passed the best hit, so whatever it finds cannot win. It stops.
- **`tail`**: after the cap, unfinished lanes contribute their safe lower bounds, so the returned time is never later than the true first contact on any candidate.

Two properties follow (this note's reasoning). The early stop never changes the answer, because a lane only stops when its true TOI is at least its lower bound, which is at least `best`. And the result is deterministic run to run: the minimum does not depend on order, and the rounds are fixed, so the same lanes stop at the same round ([[Deterministic Control Flow from Floating-Point Reductions]]). The price is one shuffle-reduction per round; 4 iterations per round trades that overhead against how quickly hopeless lanes learn they can quit. When candidates are queued across warps instead ([[Persistent Work-Queue Kernels for Uneven Independent Problems]]), the same role is played by an atomic minimum on a per-body word that each query reads before each round ([[CUDA Memory Model and Atomics]]).

### Primitive-Level Root Finders

For meshes and deformables, vertices move linearly within the step, and a vertex-face or edge-edge pair is coplanar at the roots of a cubic in $t$. Provot's classic approach solves that cubic, then checks whether the point is actually inside the face; Wang et al. found that this filtering of "spurious roots" is the main difficulty for such methods ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)). Their Tight Inclusion method instead asks whether a function $F(t, u, v)$, the gap between the point and the face at surface parameters $(u, v)$, has a root in the domain:

- **Inclusion function.** The tightest axis-aligned box that contains $F$ over a sub-box comes from $F$ at the sub-box's eight corners; if the origin is outside that box, the sub-box has no root.
- **Breadth-first bisection.** Sub-boxes are kept in a priority queue by time, and the split dimension is chosen by its estimated effect on the result. Ordering by time is what makes it find the earliest root, the property plain bracketing lacked in the experiment above.
- **Conservative in floating point.** Each test uses a forward error bound; "If this condition does not hold, we conservatively assume that the zero is contained in the interval", which is where its few false positives come from.
- **Defaults and cost.** Tolerance $\delta = 10^{-6}$ and a cap of $10^6$ checks; about 0.74 µs per vertex-face query on simulation data, "only 3× slower on average than the fastest inaccurate CCD algorithm" ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)).

Scalable CCD runs this finder on the GPU by making each interval split, not each query, a unit of work ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)); [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] covers its queues. ACCD takes the opposite route, CA with a primitive-level bound and a step shrink of $s = 0.1$ ([arXiv 2012.04457](https://arxiv.org/abs/2012.04457)).

## ***Where It Is Now***
---
*As of December 2026, bracketed TOI finders ship in CPU engines (Box2D) and inclusion-based finders ship in GPU mesh CCD research code. No GPU rigid-body engine checked runs a TOI root finder.*

- **Box2D v3.** `b2TimeOfImpact` keeps the 2013 structure: separation functions, push-back, alternating false position and bisection, caps of 50 and 20 ([distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c)). v3.2.0 adds a per-body continuous safety factor, a separate continuous pre-solve callback, and continuous sensor events where "Fast shapes are swept against static sensors, and bullets against all non-bullet sensors" ([v3.2.0 notes](https://newreleases.io/project/github/erincatto/box2d/release/v3.2.0)).
- **Box3D (alpha, June 2026).** Lists continuous collision for fast translations and rotations, a wide SIMD contact solver and cross-platform determinism; its TOI method is not described in the announcement, and GPU is not mentioned ([Box3D post](https://box2d.org/posts/2026/06/announcing-box3d/)).
- **Parry (Rapier's collision library).** `cast_shapes_nonlinear` "solves a complex nonlinear root-finding problem" for shapes with translation and rotation, using "conservative root-finding algorithms" that guarantee "no false negatives" ([docs](https://idanarye.github.io/bevy-tnua/parry2d/query/fn.cast_shapes_nonlinear.html)). Its GPU sibling wgrapier3d is early (0.2.0, Nov 2024) and says it "aims (but it isn't there yet) to be a GPU rigid-body physics engine" ([docs.rs](https://docs.rs/crate/wgrapier3d/0.2.0)).
- **GPU rigid-body engines.** PhysX keeps CCD on the CPU ([GPU Rigid Bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)); Newton 1.9's speculative contacts "do not compute a time of impact" ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)). See [[Batched Continuous Collision Detection on GPUs]].
- **GPU mesh CCD.** Scalable CCD's GPU Tight Inclusion and ACCD-based GPU IPC solvers are where TOI root finders actually run on GPUs today ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)).
- **ITP.** Available as a general root finder (for example the R `itp` package) but not used by any engine checked for this note.

## ***Trade-offs & Open Problems***
---
*Every TOI finder trades speed, a bounded worst case, and the first-root guarantee against each other. On a GPU the worst case is what the warp pays, so bounding it matters more than on a CPU.*

| Finder | First root | Worst case | Average speed | Safe stop at any iteration |
|---|---|---|---|---|
| CA | Yes (with a valid bound) | Unbounded near grazing contact | Slow when close | Yes |
| Bisection | Only if the bracket has one root | $\log_2(1/\varepsilon_t)$ | Slow | Yes (left end) |
| False position | Same | Can stall | Fast when near-linear | Yes |
| Box2D alternating | Same, helped by push-back | About 2x bisection | Fast | Yes |
| ITP | Same | Bisection plus $n_0$ | Fast | Yes |
| Inclusion bisection (Tight Inclusion) | Yes, earliest box first | Capped by check count | Fast on real data | Yes |

Open problems:

- **Certified first-root brackets for rotating rigid bodies.** CA certifies root-free prefixes and inclusion certifies boxes; combining a CA prefix with a bracketed finish, and choosing when to switch, is not settled for GPU batches (this note's observation).
- **Round size for best-TOI sharing.** How many iterations between warp minimums, and whether to share across warps through atomics, depends on candidate counts and hit rates; no published measurement for rigid-body TOI was found.
- **Outer-loop divergence.** The root loop is cheap and uniform; GJK and support searches in the outer loop are where branchy, shape-dependent work sits. Splitting the outer and inner loops into separate kernels or queues is unexplored for rigid bodies.
- **Precision.** Float is enough for times on $[0, 1]$, but separation values on large worlds lose precision far from the origin; Tight Inclusion's error bounds show the cost of making that rigorous.
- **Glancing misses.** Catto accepts some, CA does not have them, and bracketed finders started on the whole step can miss the first root entirely; how much of this matters at game rates is an engineering judgment, not a measured fact.

## ***Resources***
---
*Box2D's distance.c and Catto's slides are the practical reference; the regula falsi, secant and ITP pages cover the numerical background; Tight Inclusion is the reference for certified finders.*

- [Box2D v3 distance.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/distance.c): `b2TimeOfImpact`, separation functions, caps and exit states.
- [Catto, Continuous Collision (GDC 2013)](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf): CA's slow tail, bilateral advancement, false position plus bisection.
- [Regula falsi](https://en.wikipedia.org/wiki/Regula_falsi), [Secant method](https://en.wikipedia.org/wiki/Secant_method), [ITP method](https://en.wikipedia.org/wiki/ITP_method) and the [itp package vignette](https://cran.r-project.org/web/packages/itp/vignettes/itp-vignette.html).
- [Wang et al., A Large Scale Benchmark and an Inclusion-Based Algorithm for CCD](https://arxiv.org/pdf/2009.13349) and [Tight Inclusion project](https://continuous-collision-detection.github.io/tight_inclusion).
- [Belgrod et al., Scalable CCD](https://arxiv.org/abs/2112.06300); [Li, Kaufman and Jiang, ACCD](https://arxiv.org/abs/2012.04457).
- [Parry cast_shapes_nonlinear](https://idanarye.github.io/bevy-tnua/parry2d/query/fn.cast_shapes_nonlinear.html); [Box3D announcement](https://box2d.org/posts/2026/06/announcing-box3d/); [Box2D v3.2.0 notes](https://newreleases.io/project/github/erincatto/box2d/release/v3.2.0).

## ***Related Notes***
---
*The CCD and contact notes cover the stage around this loop; the batched-solver notes cover how to keep a warp busy while its lanes converge at different speeds.*

- [[Batched Continuous Collision Detection on GPUs]] — The stage that runs these queries, and the warp-per-body mapping.
- [[Speculative Contacts and Contact Margins on GPUs]] — What absorbs an early, capped TOI in the next step.
- [[Warp Divergence and Warp-Level Primitives]] — Why the slowest lane sets the cost, and warp minimums.
- [[Masked and Early-Exit Batched Solvers]] — Masks and caps for lanes that converge at different times.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Queueing queries across warps instead of one body per warp.
- [[CUDA Memory Model and Atomics]] — Atomic minimum on float bits for cross-warp sharing.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Keeping data-dependent stops reproducible.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The GPU inclusion finder and its queues.
- [[Swept-Volume Collision Checking for Robot Trajectories]] — Planned: swept spheres instead of root finding.
- [[Lane Compaction Inside a Persistent Block]] — Planned: regrouping unfinished queries.
- [[Thin-Tail Handoff in Batched Solvers]] — Planned: handing the last slow queries to another path.
- [[Collision-Free Line Searches in GPU IPC]] — Where TOI bounds cap every Newton step in IPC.
