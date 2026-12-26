---
tags:
  - gpu-programming
  - kernels-and-optimization
  - collision-detection
  - continuous-collision
  - floating-point
  - mixed-precision
  - error-analysis
  - warp-divergence
aliases:
  - FP32 Rejection
  - Conservative Float32 Rejection
  - Swept Distance Lower Bound
  - Single-Precision Prefilter
status: complete
sources:
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/float_lower_bound.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32_certain.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/accd_parameters.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/float_contact_lower_bound.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/swept_lower_bound_f32_certain.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md
  - https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html
  - https://docs.nvidia.com/cuda/floating-point/
  - https://techpowerup.com/gpu-specs/rtx-pro-5000-blackwell.c4276
  - https://par.nsf.gov/servlets/purl/10514505
  - https://www.sci.utah.edu/~thiago/papers/robustBVH-v1.pdf
  - http://gamma-web.iacs.umd.edu/BSC/TightCCD.pdf
  - https://pbr-book.org/4ed/Shapes/Managing_Rounding_Error.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One-Sided Tests|One-Sided Tests]]
    - [[#Any Direction Gives a Lower Bound|Any Direction Gives a Lower Bound]]
    - [[#From a Moment to a Whole Step|From a Moment to a Whole Step]]
    - [[#Where the Rounding Comes From|Where the Rounding Comes From]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Test in CUDA|The Test in CUDA]]
    - [[#Two Conditions, Not One|Two Conditions, Not One]]
    - [[#A Worked Margin|A Worked Margin]]
    - [[#Stored-Pair Checks Instead of Re-traversal|Stored-Pair Checks Instead of Re-traversal]]
    - [[#When Two Copies of One Test Disagree|When Two Copies of One Test Disagree]]
    - [[#Compact Before the FP64 Stage|Compact Before the FP64 Stage]]
    - [[#How libuipc Tests the Bounds|How libuipc Tests the Bounds]]
    - [[#A Small Test of the Margins|A Small Test of the Margins]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most candidate pairs in collision detection are far apart, and proving "far apart" does not need double precision. A float32 test with a safety margin throws those pairs out first, so only the close calls pay for float64.*

- **The idea.** Compute a *lower bound* on the distance in float32 (FP32). If even the bound exceeds the contact distance plus a margin larger than any rounding error, drop the pair. Otherwise run the float64 (FP64) test as before.
- **Why it pays.** Workstation and consumer GPUs run FP64 at a small fraction of FP32 speed: 1/64 on the RTX PRO 5000 Blackwell ([TechPowerUp](https://techpowerup.com/gpu-specs/rtx-pro-5000-blackwell.c4276)).
- **Why it is safe.** Projecting two shapes onto *any* direction can only underestimate their distance. A sloppy FP32 direction makes the bound weaker, never wrong. Only the projection and the inputs need an error margin.
- **For moving shapes.** Add the largest relative motion of the two primitives to the distance you demand. A pair that clears the sum cannot touch at any time in the step.
- **The surprise.** The compiler may fuse a multiply and an add in one kernel and not in another. libuipc found that two compiled copies of the same FP32 test disagree "on a few pairs per billion" ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)). Both copies are safe, but their pair lists differ. Its fix is a stricter test that holds however the code is compiled.
- **The limit.** The margin grows with distance from the origin. In this note's test it kept 11% of the far pairs at 1 km, against 0.04% at 1 m.

## ***The Problem***
---
*A contact solver that promises no penetration does its geometry in FP64. The broad phase hands it mostly pairs that will never touch, and each one costs the slow kind of arithmetic.*

Solvers based on incremental potential contact (IPC) must never miss a contact, so [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion|continuous collision detection]] (CCD) usually works on FP64 positions. The broad phase finds pairs whose *boxes* overlap. Boxes are loose, so most of those pairs are nowhere near contact.

The hardware makes that expensive. The RTX PRO 5000 Blackwell, the card used for libuipc's benchmarks, is rated at 73.69 TFLOPS in FP32 and 1.15 TFLOPS in FP64, a 64 to 1 ratio ([TechPowerUp](https://techpowerup.com/gpu-specs/rtx-pro-5000-blackwell.c4276)). Data-center parts with full FP64 units have less to gain.

Simply switching the test to FP32 is not an answer. Coordinates round, distances shift, and a pair that truly touches can be thrown away. In IPC one lost pair can leave the mesh tangled for good.

RayJoin, a spatial join on ray-tracing cores (which work in FP32), measured the damage on real map data. With plain FP32 it missed 745 of 1,251,343 line intersections, about 0.06% ([RayJoin](https://par.nsf.gov/servlets/purl/10514505)). That is rare enough to pass a casual test, and still 745 wrong answers.

So the FP32 test may only be used to say **no**, and only when it is sure.

## ***Foundations***
---
*Three facts carry the method: a one-sided test can be wrong in only one direction, a projection can never overstate a distance, and rounding error has a size you can write down.*

### One-Sided Tests

A distance test can fail two ways:

| Mistake | What happens | Cost |
|---|---|---|
| Keep a far pair | The FP64 test rejects it later | A little time |
| Drop a near pair | The solver never sees the contact | Penetration |

A **conservative** test allows only the first mistake. It answers "surely far" or "not sure", never "surely near". With a computed lower bound $\hat L$, an error allowance $B$ and a required distance $d$:

$$\hat L > d + B \;\Rightarrow\; \text{true distance} > d$$

In plain words: if the bound clears the target by more than everything that could have gone wrong, the pair is safe to drop.

[[Certified Floating-Point Decisions on GPUs]] covers the two-sided cousin, where the sign must be right both ways and the fallback is exact arithmetic. Here the fallback is just the FP64 code that ran before, so results stay the same.

### Any Direction Gives a Lower Bound

Pick a unit vector $u$. Project both primitives onto it, which gives two intervals on a line. The gap between the intervals satisfies

$$\text{gap}(u) \le \text{distance}(A, B) \quad \text{for every unit } u$$

In plain words: shadows on a line can be closer together than the objects, but never farther apart. If $u$ points along the true closest direction, the two are equal.

This is why FP32 is good enough. libuipc's comment on its version says "Any unit axis gives a lower bound of the distance; a poor w only loosens it" ([swept_lower_bound.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound.h)). The hard part of the closest-point problem, with its divisions and near-parallel cases, needs no error analysis at all. Only the few dot products after it do.

How much does a bad direction cost? This note tried one million random pairs of 10 mm edges with a 1 mm contact distance, tilting the ideal direction on purpose:

| Direction off by | Far pairs still rejected | Near pairs wrongly dropped |
|---|---|---|
| 0° | 100% | 0 |
| 1° | 99.4% | 0 |
| 5° | 97.3% | 0 |
| 15° | 92.0% | 0 |
| 60° | 48.1% | 0 |

### From a Moment to a Whole Step

In CCD each vertex moves in a straight line, $x(t) = x + t\,dx$ for $t \in [0, 1]$. Let

$$M = \max_{i,j} \lVert dx_{a_i} - dx_{b_j} \rVert$$

be the largest difference between a vertex displacement of A and one of B. Every point of a primitive is a weighted average of its vertices, so no two points approach by more than $M$ during the step. If the starting distance exceeds $d + M$, the pair stays farther than $d$ throughout.

In plain words: start distance minus the most they could close is still too far to matter.

Only *relative* motion counts. Two parts riding the same conveyor have $M$ near zero, however fast the belt runs.

### Where the Rounding Comes From

Write $u = 2^{-24} \approx 6 \times 10^{-8}$ for the FP32 unit roundoff, and an **ulp** for the spacing between neighboring floats. Three sources need cover ([[Rounding-Error Analysis for GPU Kernels]]):

| Source | Size | libuipc's allowance |
|---|---|---|
| Arithmetic on the required distance | A few $u$, relative | 0.1% of the distance |
| Projection arithmetic | About $10^{-6}$ of the pair's local size | $10^{-4}$ of the local size |
| Rounding absolute positions to FP32 | Grows with distance from the origin | $2^{-20}$ of the largest coordinate |

The third is the one people forget. If the largest coordinate is $X$:

- Rounding two positions and subtracting them moves each relative coordinate by at most 2 ulp of $X$. (Half an ulp per position and at most one for the subtraction, by this note's count.)
- That is $2\sqrt3$ ulp per vertex in space, and $4\sqrt3$ ulp for the distance between two primitives.
- Since $4\sqrt3 \approx 6.9$ and one ulp is at most $2^{-23}X$, the total is below $2^{-20}X$ ([swept_lower_bound_f32.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32.h)).

You can avoid this term by subtracting in FP64 and rounding afterward, because differences between nearby vertices are small. That costs a few FP64 operations per pair:

| Where to round | FP64 work per rejected pair | Coordinate term |
|---|---|---|
| Subtract in FP64, then cast | A few subtractions | None |
| Cast each vertex once, subtract in FP32 | None | $2^{-20}X$ |

libuipc uses the first for its static distance test and the second for its swept test.

## ***How We Got Here***
---
*Padding a float test so it errs on the safe side is old. What changed in 2026 is where it sits: in front of the FP64 leaf tests of a penetration-free GPU solver.*

- **2013, ray tracing.** Ize showed that FP32 ray-box tests can miss boxes when entry and exit are within about 2 ulp. Pushing them two ulp apart fixes it at almost no cost: 78.0 s became 79.6 s on one scene. FP64 made misses rarer without removing them ([Robust BVH Ray Traversal](https://www.sci.utah.edu/~thiago/papers/robustBVH-v1.pdf)). The PBRT book scales the exit distance for the same reason ([PBRT](https://pbr-book.org/4ed/Shapes/Managing_Rounding_Error.html)).
- **2015, CCD.** TightCCD derived tight error bounds for the elementary tests and reports a collision whenever a sign is in doubt. False positives fell by 90 to 95% against an earlier safe method. It ran in FP64 throughout ([TightCCD](http://gamma-web.iacs.umd.edu/BSC/TightCCD.pdf)).
- **2024, spatial joins.** RayJoin widens FP32 boxes by two mantissa units each way, then checks hits with exact integers. Its output then matched the FP64 program on every dataset tested ([RayJoin](https://par.nsf.gov/servlets/purl/10514505)).
- **Oct 27, 2026, libuipc.** Static and swept tests gain FP32 distance bounds ahead of the FP64 work ([roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md)).
- **Nov 2026, libuipc.** The swept test moves to FP32 *inputs*, and later detections re-judge stored pairs instead of walking the tree ([performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md)).

## ***How It Works***
---
*Round the vertices once, bound the distance in FP32, demand enough room for motion and rounding, and send what is left to the old FP64 path in full warps.*

```mermaid
flowchart TD
    A["Vertices in FP64"] --> B["Round once per detection:<br/>FP32 positions and steps"]
    B --> C{"Boxes overlap?"}
    C -- no --> X["Drop"]
    C -- yes --> D{"FP32 bound 1:<br/>plane and edge gaps<br/>clear need + margin?"}
    D -- yes --> X
    D -- no --> E{"FP32 bound 2:<br/>gap along closest direction<br/>clears it?"}
    E -- yes --> X
    E -- no --> F["FP64 rejection, then<br/>FP64 swept box test"]
    F --> G["Candidate list for ACCD"]
```

### The Test in CUDA

A simplified edge-edge version (this note's sketch, built on libuipc's margins):

```cuda
// True only if segments a0a1 and b0b1 surely stay farther apart than `dist`.
__device__ bool ee_far_f32(float3 a0, float3 a1, float3 b0, float3 b1,
                           float3 w,        // rough closest direction, FP32
                           float dist,
                           float motion,    // >= max |dx_a - dx_b|
                           float X)         // largest |coordinate| of the pair
{
  float3 p = a1 - a0, q0 = b0 - a0, q1 = b1 - a0;
  float ww = dot(w, w);
  if (!(ww > 0.0f)) return false;                       // no direction: not sure
  float3 u = w * (1.0f / sqrtf(ww));
  float pa = dot(p, u), p0 = dot(q0, u), p1 = dot(q1, u);
  float gap = fmaxf(fminf(p0, p1) - fmaxf(0.0f, pa),
                    fminf(0.0f, pa) - fmaxf(p0, p1));
  gap *= 1.0f - 1e-5f;                                  // |u| is not exactly 1
  float scale = fmaxf(maxabs(p), fmaxf(maxabs(q0), maxabs(q1)));
  float need  = dist + motion;
  return gap > need * 1.001f + 1e-4f * scale + 0x1p-20f * X;
}
```

- **`p, q0, q1`** are measured from `a0`, so later arithmetic works on small numbers.
- **`if (!(ww > 0.0f))`** also catches NaN, because every comparison with NaN is false. Doubtful input means "keep".
- **`pa, p0, p1`** are the shadows on `u`; `a0` itself lands at 0.
- **`gap`** is the space between the shadows, whichever one comes first. It is negative if they overlap, and then the test fails.
- **The last line** adds the three allowances from the table above. The sketch covers only the first of the two conditions in the next section.

libuipc runs a closed-form bound first and this kind of projection second. The first bound skips slivers, tiny edges and, for its cross-product part, edges within about 6° of parallel. The projection covers those ([float_lower_bound.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/float_lower_bound.h); [swept_lower_bound.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound.h)).

### Two Conditions, Not One

Dropping a pair must change nothing downstream. In libuipc two consumers read the list, so the required distance is the larger of two:

$$\text{need} = \max\big(\hat d + \xi + M,\;\; \xi + k_{\text{ACCD}}\, D\big)$$

- **First term.** The pair never comes within contact distance $\hat d$ plus thickness $\xi$, so it cannot become an active contact.
- **Second term.** Additive CCD (ACCD) would have reported "no hit". $D$ is its own motion bound, measured relative to the pair's mean motion. ACCD gives up at once if its first safe step, $(1 - \eta)(d_0 - \xi)/D$, already passes the initial time of impact.

With an initial value of 1.1 and the larger $\eta$ of 0.1 ([accd_parameters.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/accd_parameters.h)):

$$k_{\text{ACCD}} = \frac{1.1}{1 - 0.1} \times 1.005 = 1.228$$

The 1.005 covers rounding, and a compile-time check ties the constant to the solver's settings. In plain words: the shortcut has to respect not only the geometry but also the exact stopping rule of the code it skips.

The second term matters only for fast pairs. In this note's test below it set the limit for practically none of the pairs with up to 2 mm of relative motion, and for 77% of those with up to 8 mm.

### A Worked Margin

Take $\hat d = 1$ mm, no thickness, relative motion $M = 0.5$ mm, a pair about 10 mm across, 2 m from the origin.

| Part | Value (mm) |
|---|---|
| Need: $1 + 0.5$ | 1.5000 |
| 0.1% of need | 0.0015 |
| $10^{-4} \times 10$ | 0.0010 |
| $2^{-20} \times 2000$ | 0.0019 |
| **Threshold** | **1.5044** |

Only pairs whose bound falls between 1.5000 and 1.5044 mm go to FP64 because of rounding, a 0.3% band. Move the scene 1 km away and the last term becomes 0.95 mm, almost as large as the contact distance.

### Stored-Pair Checks Instead of Re-traversal

A Newton solver detects many times per frame on positions that barely change. Walking the tree each time finds nearly the same pairs. libuipc's default filter does this instead ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)):

1. **Refresh.** Grow every box by a skin, build or refit the trees on the grown boxes, and store every overlapping pair that the contact rules allow.
2. **Check.** On a later detection, test that each current box still lies inside its grown copy. If all do, no pair can be missing from the store.
3. **Judge.** Run each stored pair through the current box test, then the FP32 and FP64 tests. No tree is touched.
4. **Escape.** If any box left its grown copy, throw the judged lists away and refresh.

| | Tree walk | Stored-pair judge |
|---|---|---|
| Work per item | Unpredictable node visits | One pair, fixed data |
| Memory access | Pointer chasing | Linear read of a pair list |
| Divergence | High ([[Short Stacks and Wide BVH Traversal on GPUs]]) | Only where tests differ |
| Extra cost | None | List memory, and the skin adds pairs |

This is where cheap rejection matters most. The skin deliberately stores pairs that are not close, so most judged pairs should fail, and fail fast.

The skin can differ per primitive. With libuipc's [[Vertex Covers and Symmetric Self-Collision Queries|vertex cover]], cover primitives get $\hat d$ (or $2\hat d$ after an escape) and the rest get $0.01\,\hat d$. This is separate from the $0.25\,\hat d$ candidate skin in [[Active-Set-Aware CCD for Augmented Lagrangian Contact]], which skips a whole detection when motion is small. Stored pairs make the detections that still run cheaper.

### When Two Copies of One Test Disagree

`nvcc` fuses `a*b + c` into one instruction by default (`--fmad=true`, [nvcc docs](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html)). A fused multiply-add rounds once instead of twice, so the last bit can change. Which products get fused is the compiler's choice, and it can differ between two kernels that inline the same function.

The margin already covers this: whichever way the code is compiled, a rejected pair really is far. So fusing is **not a safety problem**. It is an *agreement* problem.

libuipc wants a fast screening kernel to produce the same kept-pair flags as the full predicate. A separately compiled copy gave a different answer "on a few pairs per billion" ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)). Every such pair makes two runs that should match produce different lists.

Two ways out:

- **Pin the rounding.** Write each step as `__fmul_rn`, `__fadd_rn` or `__fmaf_rn`. NVIDIA guarantees that operations written as intrinsics "remain independent" ([floating-point guide](https://docs.nvidia.com/cuda/floating-point/)). All copies then agree, but the code is harder to read and loses some fusing.
- **Ask for certainty.** Write a second, stricter test that is true only if the original would reject under *every* way of fusing. If the strict test fires, skip the original. If not, call the one compiled copy of the original.

libuipc chose the second. Its header follows the error through each step: squared norms, roots, motion, need, and finally the threshold, which any evaluation gets within $10.5u$ of the real value. The strict test then uses a relative slack of $4 \times 10^{-6}$, just over $64u$ ([swept_lower_bound_f32_certain.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32_certain.h)). It also requires sizes between $2^{-16}$ and $2^{16}$, so nothing overflows and underflow stays negligible.

So there are three levels of "far":

| Level | Claim | Used for |
|---|---|---|
| Certain | The FP32 test rejects however it is compiled | Skipping the FP32 predicate |
| FP32 reject | The pair is truly far | Skipping FP64 |
| FP64 reject | The original answer | Building the list |

### Compact Before the FP64 Stage

A warp of 32 threads takes a branch if *any* lane needs it. If each pair survives the FP32 test with probability $k$, independently, a warp goes on to FP64 with probability $1 - (1 - k)^{32}$:

| Pairs that survive | Warps that run FP64 |
|---|---|
| 0.1% | 3% |
| 1% | 28% |
| 5% | 81% |
| 1 in 7 (14%) | 99% |

In plain words: rejecting six pairs in seven saves almost nothing if the survivors stay scattered.

The cost model makes the point. Count the FP32 test as 1 unit and an FP64 test of the same length as 64. With one pair in seven surviving:

- **Scattered:** $1 + 0.99 \times 64 \approx 64.5$ units per pair.
- **Packed into full warps:** $1 + 64/7 \approx 10.1$ units per pair, 6.4 times less.

(This note's arithmetic. It ignores memory traffic and packing cost, and real FP32 and FP64 tests differ in length.)

One in seven is a real figure. libuipc's edge-edge judge runs as three launches, and its source says "about one in seven" of the overlapping pairs remain after the first ([trajectory filter source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)):

1. **Screen.** One 128-pair tile per block. Box test plus the certain form of the first bound. Survivors go to a queue.
2. **Gap.** The certain form of the second bound, on whole warps from the queue.
3. **Finish.** The full predicate, FP64 included, again on whole warps. Pairs are queued by call site, so that all lanes in a warp call the same compiled copy.

This is the same split that exact-geometry codes use for their slow path ([[Warp Divergence and Warp-Level Primitives]]; [[Certified Floating-Point Decisions on GPUs]]).

### How libuipc Tests the Bounds

A bound that fails once in a billion will not show up in a demo scene. The tests go looking for trouble ([bounds test](https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/float_contact_lower_bound.cu); [certain-form test](https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/swept_lower_bound_f32_certain.cu)):

| What is checked | How |
|---|---|
| No near pair is dropped | 400,000 static and 200,000 swept cases per primitive type, on the device, against FP64 |
| ACCD's answer is unchanged | Every swept rejection compared with FP64 broad phase plus ACCD, for both $\eta$ values |
| Awkward shapes | Slivers, near-parallel and collinear edges, near-contact points |
| Scale and position | Sizes from about $10^{-4}$ to 1, offsets up to 1,000 |
| The test is not useless | More than 50% of far-apart swept pairs must be rejected |
| Collapsed shapes | Fully coincident points must never be rejected |
| Every way of fusing | 524,288 cases, each evaluated 16 ways with explicit `__*_rn` intrinsics |

Two habits are worth copying:

- **Require a minimum rejection rate.** A test that never rejects is perfectly safe and passes every correctness check. Only a usefulness check catches it.
- **Require that the hard cases are hard.** The fusing test fails unless some of its 16 evaluations actually disagree. Otherwise it would be testing easy pairs and proving nothing.

### A Small Test of the Margins

This note ran its own version on a CPU (C++, FP32 against FP64). Each pair is two 10 mm edges with a gap drawn evenly from 0 to 10 mm, and the contact distance is 1 mm. Each row has 40 million pairs.

| Distance from origin | Plain FP32: near pairs lost, per million | With margins: near pairs lost | With margins: far pairs rejected |
|---|---|---|---|
| At the origin | 0 | 0 | 99.98% |
| 1 m | 17 | 0 | 99.96% |
| 10 m | 134 | 0 | 99.86% |
| 100 m | 1,263 | 0 | 98.86% |
| 1,000 m | 11,133 | 0 | 89.13% |

"Plain FP32" computes the closest distance from rounded positions and compares it with 1 mm directly. "Lost" counts pairs that FP64 puts within 1 mm.

- **Plain FP32 errors grow in step with distance**, about tenfold per row.
- **The margin trades errors for work.** At 1 km it loses no near pair and sends about 1 in 9 far pairs to FP64.

**Fusing.** At 1 m, 400 million pairs were judged twice, once with plain operations and once with fused ones. The version with margins disagreed with itself on 80 of them, or 200 per billion. The count depends on how many pairs sit near the threshold, so it is not comparable with libuipc's figure. The point is that it is never zero.

**Motion.** Two million pairs per row, starting gaps up to 20 mm, random displacements. The FP64 reference is the closest approach over 65 sampled times.

| Relative motion up to | Shared motion | Far pairs rejected | Near pairs lost |
|---|---|---|---|
| 0.5 mm | 0 | 97.8% | 0 |
| 2 mm | 0 | 91.7% | 0 |
| 8 mm | 0 | 67.6% | 0 |
| 0.5 mm | 1 m | 97.7% | 0 |

A shared motion of a full meter changes nothing. Relative motion close to the size of the edges hurts, since the bound assumes the worst case, that all of it closes the gap.

These are checks of the logic. They say nothing about GPU speed, and real scenes have a different mix of pairs.

## ***Where It Is Now***
---
*As of December 2026 the full recipe ships in one open solver. Its gain has not been measured on its own.*

- **libuipc.** On trajectory detections, both FP32 bounds run before any FP64 work on a pair. Kept pairs then follow the older FP64 path ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)). Static detections use the bound with FP64 subtraction.
- **The numbers.** The November change that includes FP32 rejection, stored pairs, candidate reuse and leaner launches sped up four of five scenes by 1.17x to 1.33x. The record "has no stage timing", so it does not split the gain ([performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md)).
- **Only edge-edge pairs get the three-launch treatment.** The point-triangle list goes through the ordinary judge, and the source gives no reason.
- **Ray-tracing hardware.** RayJoin's widened boxes remain the pattern for FP64 data on FP32 units. [[Ray-Tracing-Core Collision Detection]] covers what else that route costs.
- **A different answer.** Newton's certified separating planes stay in FP32 the whole way and freeze what they cannot certify, with no FP64 stage to fall back on ([[Certified Separating Planes in Float32]]).

## ***Trade-offs & Open Problems***
---
*The method is cheap insurance when FP64 is slow, scenes sit near the origin and motion is small. Each of those can fail.*

| Choice | Gains | Costs |
|---|---|---|
| FP32 inputs, rounded once | No FP64 for far pairs | Margin grows with distance from the origin |
| FP64 subtraction first | No coordinate term | A few FP64 operations on every pair |
| Two bounds in a row | Covers slivers and parallel edges | More code and branches |
| Certain form | Kernels agree without pinned rounding | A second error analysis to maintain |
| Three launches | Full warps in FP64 | Queues, and two more launches |
| Large skin | Fewer refreshes | More pairs to judge |

- **Far from the origin.** At 1 km the coordinate term is about 1 mm. Shifting coordinates to a local origin before rounding would shrink it ([[Floating Origins and Coordinate Recentering for Float32 Physics]], planned).
- **Fast motion.** The bound ignores direction, so a pair sliding past or moving apart is treated as closing. A tighter test must still be provably safe. libuipc's roadmap calls an exact swept-distance test more delicate and leaves it open ([roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md)).
- **Hand-picked constants.** 0.1% and $10^{-4}$ are far above what the arithmetic needs. That is safe and simple, but the constants rest on tests as well as proof.
- **Full-rate FP64 GPUs.** Where FP64 runs at half the FP32 rate, the extra test and queues may not pay. No measurement was found.
- **Hidden coupling.** The bound encodes ACCD's stopping rule. Swap in another CCD method and it must be derived again. A compile-time check, as libuipc has, is the least you should do.
- **Unit choice.** The certain form only works for sizes from about $1.5 \times 10^{-5}$ to 65,536 units. A scene in unusual units falls back to the full predicate: correct, but slower.

## ***Resources***
---
*libuipc's headers and tests are the main source; the older papers show the same idea in ray tracing, CCD and spatial joins.*

- libuipc source on main, read Dec 26, 2026: [float_lower_bound.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/float_lower_bound.h) (static), [swept_lower_bound.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound.h) (swept), [swept_lower_bound_f32.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32.h) (FP32 inputs), [swept_lower_bound_f32_certain.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/swept_lower_bound_f32_certain.h) (certain form), [accd_parameters.h](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/utils/distance/accd_parameters.h).
- libuipc tests: [float_contact_lower_bound.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/float_contact_lower_bound.cu) and [swept_lower_bound_f32_certain.cu](https://raw.githubusercontent.com/spiriMirror/libuipc/main/apps/tests/backends/cuda/swept_lower_bound_f32_certain.cu).
- [Trajectory filter source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu), [backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md), [roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md) and [performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md): stored pairs, the three launches and the benchmarks.
- [RayJoin](https://par.nsf.gov/servlets/purl/10514505): what plain FP32 loses on real data, and boxes that fix it.
- [Ize, Robust BVH Ray Traversal](https://www.sci.utah.edu/~thiago/papers/robustBVH-v1.pdf): the clearest short example of padding by ulps.
- [TightCCD](http://gamma-web.iacs.umd.edu/BSC/TightCCD.pdf): error bounds for elementary CCD tests.
- [PBRT, Managing Rounding Error](https://pbr-book.org/4ed/Shapes/Managing_Rounding_Error.html): how to derive such bounds.
- [NVIDIA floating-point guide](https://docs.nvidia.com/cuda/floating-point/) and [nvcc manual](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html): fused multiply-add and how to stop it.

## ***Related Notes***
---
*The error analysis behind the margin, the solvers that use it, and the detection stages on either side.*

- [[Certified Floating-Point Decisions on GPUs]] — Two-sided certificates with an exact fallback.
- [[Rounding-Error Analysis for GPU Kernels]] — Where bounds like $10.5u$ come from.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Skipping whole detections with a candidate skin.
- [[Collision-Free Line Searches in GPU IPC]] — The step bound that these candidates feed.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The narrow phase, with its own FP64 error bound.
- [[Batched Continuous Collision Detection on GPUs]] — ACCD and conservative advancement.
- [[Certified Separating Planes in Float32]] — Staying in FP32 with no FP64 stage.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Fewer queries, and the cover that sets each skin.
- [[Contact Filtering on GPUs]] — Rules that drop pairs before any geometry.
- [[Changing Contact Filters While a Simulation Runs]] — Why stored pairs go stale when rules change.
- [[Leaf Size for Overlap and Contact Queries]] — How many loose pairs the tree hands over.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The tree walk that stored pairs avoid.
- [[Ray-Tracing-Core Collision Detection]] — FP32 hardware in front of exact tests.
- [[Warp Divergence and Warp-Level Primitives]] — Why survivors must be packed.
- [[Parallel Reduction and Scan]] — The compaction step.
- [[Deterministic and Batch-Invariant Kernels]] — Other ways one computation gives two answers.
- [[Blackwell Architecture]] — The hardware behind the 1 to 64 ratio.
