---
aliases:
  - RT-Core Collision Detection
  - RT Cores for Collision Detection
  - Mochi
  - RT-DCD
  - RT-CCD
  - Collision Detection with OptiX
tags:
  - gpu-programming
  - hardware
  - rt-cores
  - optix
  - collision-detection
  - broad-phase
  - bvh
  - physics-simulation
status: complete
sources:
  - https://arxiv.org/abs/2402.14801v1
  - https://arxiv.org/html/2402.14801v4
  - https://arxiv.org/html/2402.14801v3
  - https://arxiv.org/abs/2604.23520
  - https://engineering.purdue.edu/~milind/publications/ics2026/
  - https://github.com/MDurgaKeerthi/Mochi-DCD-on-RT
  - https://arxiv.org/abs/2201.01366v2
  - https://arxiv.org/pdf/2305.18356
  - https://arxiv.org/html/2409.09918v2
  - https://jzhao.people.ust.hk/home/PDFs/2023-CMAME-RTDEM.pdf
  - https://arxiv.org/abs/2601.15633v2
  - https://arxiv.org/html/2601.15633v1
  - https://arxiv.org/html/2603.01517
  - https://raytracing-docs.nvidia.com/optix8/guide/optix_guide.241022.A4.pdf
  - https://forums.developer.nvidia.com/t/optix-9-0-release/322842
  - https://developer.nvidia.com/blog/render-path-traced-hair-in-real-time-with-nvidia-geforce-rtx-50-series-gpus
  - https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry
  - https://www.nvidia.com/en-eu/data-center/l40s.md
  - https://gpuopen.com/hiprt/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an RT Core Actually Does|What an RT Core Actually Does]]
    - [[#The OptiX Programs a Query Runs Through|The OptiX Programs a Query Runs Through]]
    - [[#Build, Refit and Who Does the Work|Build, Refit and Who Does the Work]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Reduction 1 - Point Rays into Proxy Boxes|Reduction 1: Point Rays into Proxy Boxes]]
    - [[#Why One Ray per Particle Is Enough - The Symmetry Argument|Why One Ray per Particle Is Enough: The Symmetry Argument]]
    - [[#A Sketch in OptiX|A Sketch in OptiX]]
    - [[#Reduction 2 - Edge Rays for Boxes and Triangles|Reduction 2: Edge Rays for Boxes and Triangles]]
    - [[#Vertex Rays for Arbitrary Shapes - RTDEM|Vertex Rays for Arbitrary Shapes: RTDEM]]
    - [[#Swept Spheres as Curves - RT-CCD|Swept Spheres as Curves: RT-CCD]]
    - [[#When to Refit and When to Rebuild|When to Refit and When to Rebuild]]
    - [[#Worked Example - How Much Box Inflation Costs|Worked Example: How Much Box Inflation Costs]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Where RT Cores Beat LBVH, SAP and Grids|Where RT Cores Beat LBVH, SAP and Grids]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*RT cores are fixed-function units that walk a bounding volume hierarchy and test rays against boxes and triangles. Collision detection can borrow them by turning "which objects overlap?" into "which boxes does this short ray touch?", and on the right workloads that beats a hand-written GPU BVH by 2x to 25x.*

- **The trick.** Collision detection needs a broad phase (find candidate pairs) and a narrow phase (test them exactly). An RT core already does the hard part of a BVH broad phase, the irregular tree walk, in hardware. You only have to express each query as a ray ([[Sweep and Prune Broad Phases on GPUs]] and [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] are the software alternatives).
- **Spheres: one point ray each.** Mochi gives every sphere a proxy box twice its radius and fires a near-zero-length ray from each center. Because a collision only has to be found from *one* side, one ray per particle is provably enough even when radii differ ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520), ICS 2026).
- **Meshes and general shapes: edge or vertex rays.** Trace rays along triangle edges (Mochi's first version, RT-DCD for robots) or from surface vertices inward (RTDEM). The ray-triangle unit then does part of the narrow phase too ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2); [RTDEM](https://jzhao.people.ust.hk/home/PDFs/2023-CMAME-RTDEM.pdf)).
- **Measured wins.** Mochi (ICS 2026 version) reports up to 23.11x over the Oibvh GPU BVH for build plus detection at 1M particles, and 60x to 255x faster detection than Taichi's grid at 1M to 5M particles on an RTX 4070 Ti ([arXiv 2402.14801v3](https://arxiv.org/html/2402.14801v3)). RT-DCD is up to 3x faster than cuRobo for batched robot poses.
- **Where they lose.** Cell lists win when cells are balanced and radii are large; sphere-only robots are faster in simple scenes; continuous detection on curves was software until Blackwell; and NVIDIA's data-center training GPUs have no RT cores at all ([arXiv 2601.15633](https://arxiv.org/html/2601.15633v1)).
- **As of December 2026** this is research code (Mochi's is public on GitHub), not something PhysX, MuJoCo Warp or Newton ship. A University of British Columbia proposal (RoboGPU, 2026) argues the hardware should grow a dedicated collision unit next to the ray-tracing one.

---

## ***The Problem***

---

*A GPU BVH broad phase spends most of its time on an irregular, divergent tree walk, which is exactly the kind of code SIMT hardware runs worst. RT cores exist to run that walk, but only for rays, so the question is how to phrase collisions as rays without losing exactness.*

- **Collision detection is a BVH query.** For $N$ objects, testing all pairs is $O(N^2)$. Real engines build a spatial index, usually a BVH, and for each object walk the tree to find boxes that overlap its box. The walk is $O(\log N)$ per object on average, but every thread takes a different path ([[Recursive and Adaptive Algorithms on GPUs]]).
- **Divergence is the cost.** In a warp, 32 lanes walk 32 different branches of the tree. Lanes that finish early sit idle, and node loads are scattered ([[Warp Divergence and Warp-Level Primitives]]). RoboGPU's authors measured SIMT efficiency on an RTX 2080 Ti for motivation, and found that Mochi's RT-core version "hides the divergence better than CUDA" ([arXiv 2603.01517](https://arxiv.org/html/2603.01517)).
- **RT cores are idle in a physics step.** A consumer or workstation NVIDIA GPU since Turing has RT cores, and a simulation that does not render leaves them unused. An L40S, for example, has 142 third-generation RT cores rated at 212 "RT Core TFLOPS" ([NVIDIA L40S](https://www.nvidia.com/en-eu/data-center/l40s.md)).
- **But the interface is narrow.** The hardware tests a ray against boxes and triangles. You cannot ask it "which boxes overlap this box?", and you cannot read or edit the BVH it built: Mochi's first paper notes "RT cores can construct BVH only on triangles or AABBS as the nodes" ([v1](https://arxiv.org/html/2402.14801v4)).
- **Exactness matters.** A broad phase that misses one pair lets objects pass through each other. So every reduction to rays needs an argument that no true collision is missed, and the papers below spend most of their effort on that argument.

---

## ***Foundations***

---

*Three pieces matter: what the RT core does in hardware, which OptiX programs run on the normal SM cores around it, and who builds and updates the tree.*

### What an RT Core Actually Does

- **Traversal and box tests.** Given a ray (origin, direction, interval $[t_\text{min}, t_\text{max}]$) and an acceleration structure, the RT core walks the BVH and tests the ray against node boxes. This replaces the software loop of [[GPU Tree Construction - LBVH, Radix Trees and Octrees|an LBVH traversal]].
- **Built-in primitive tests.** Ray-triangle tests run in hardware on every generation. Custom primitives are just AABBs whose exact shape is decided by a user intersection program, and using AABBs "prevents the use of hardware intersection routines" ([OptiX guide](https://raytracing-docs.nvidia.com/optix8/guide/optix_guide.241022.A4.pdf)).
- **Blackwell adds round primitives.** RTX 50-series GPUs add hardware ray tracing for linear swept spheres (LSS), "a thick, round 3D line with varying radii", and the same hardware "also supports spheres directly". Earlier GPUs run them in software ([NVIDIA blog, Feb 2025](https://developer.nvidia.com/blog/render-path-traced-hair-in-real-time-with-nvidia-geforce-rtx-50-series-gpus); [[Blackwell Architecture]]).
- **Precision.** All of this is FP32. RT-DCD measured a 0.07% false-negative rate from single precision and suggests slight mesh inflation ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2)).

### The OptiX Programs a Query Runs Through

| Program | Runs on | What collision codes use it for |
|---|---|---|
| Ray generation (`__raygen__`) | SM | One thread per object; builds and launches its rays |
| Intersection (`__intersection__`) | SM, called by the RT core on a box hit | Custom-primitive test; Mochi and RTNN do the distance check here |
| Any-hit (`__anyhit__`) | SM | Called on every accepted hit; can ignore the hit so traversal goes on |
| Closest-hit / miss | SM | Rarely useful: collision wants *all* hits, not the nearest |

The key habit: never terminate on the first hit. A collision query needs every overlapping box, so the program records the pair and lets traversal continue. Every hand-off from the RT core back to an SM program costs time, and RoboGPU blames exactly these "redundant handoffs to non-accelerated intersection shaders" for much of the lost speed ([arXiv 2603.01517](https://arxiv.org/html/2603.01517)).

### Build, Refit and Who Does the Work

- **Builds run on the SMs, not the RT cores.** OptiX builds the BVH in driver code on the shader cores; the RT cores only traverse it ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520)). You choose `PREFER_FAST_TRACE` or `PREFER_FAST_BUILD`, which are mutually exclusive ([OptiX guide](https://raytracing-docs.nvidia.com/optix8/guide/optix_guide.241022.A4.pdf)).
- **Refit is the moving-objects path.** Build with `OPTIX_BUILD_FLAG_ALLOW_UPDATE`, then run `OPTIX_BUILD_OPERATION_UPDATE` with new box or vertex data. The guide says updating "is generally much faster than rebuilding", but "the quality of the acceleration structure may degrade if the data changes too much" and the result "may result in slower traversal performance". Counts and types cannot change.
- **The tree is a black box.** You cannot read the BVH, reuse its nodes for something else, or control the split heuristic. Mochi's ICS paper lists "opaque OptiX BVH structures that require empirically tuned rebuild/refit heuristics" as a limitation ([summary of 2604.23520](https://arxiv.org/abs/2604.23520)).

---

## ***How We Got Here***

---

*RT cores arrived for graphics in 2018. Database and neighbor-search researchers showed by 2022 that they speed up non-graphics tree queries; collision detection followed from 2023, first for particles and robots, then with proofs that the reductions are exact.*

```mermaid
timeline
    title RT cores outside rendering
    2022 : RTNN - fixed-radius neighbor search as short rays
    2023 : RTDEM - vertex rays for arbitrary-shape DEM particles (CMAME)
         : RT-kNNS Unbound - unrestricted kNN on RT cores
    2024 : Mochi v1 - broad and narrow phase on RT cores, spheres and meshes
         : RT-DCD and RT-CCD - robot collision checking with OptiX
    2025 : OptiX 9 - hardware linear swept spheres on Blackwell, cluster BVHs
         : Mochi v3 - spheres only, proxy spheres and symmetry
    2026 : ORCS - neighbor-list-free RT FRNN and a refit/rebuild optimizer
         : RoboGPU - proposed collision unit beside the RT unit
         : Mochi at ICS 2026 - provably sound for non-uniform spheres
```

- **2022, RTNN.** Zhu's RTNN turns fixed-radius neighbor search into ray tracing: each data point gets an AABB of width $2r$ and each query point casts a very short ray. The naive mapping wastes the hardware, so RTNN adds query scheduling and partitioning, and reports 2.2x to 65.0x over GPU neighbor-search libraries ([arXiv 2201.01366](https://arxiv.org/abs/2201.01366v2)). This is the reduction every later sphere method starts from ([[Approximate Nearest Neighbor Search on GPUs]] covers the high-dimensional cousin).
- **2023, RTDEM.** Zhao and Zhao run discrete element method (DEM) granular simulation with arbitrarily shaped, even concave, mesh particles on an RTX 2080 Ti, using the RT box unit as broad phase and the ray-triangle unit as part of the narrow phase ([CMAME 416, 116370](https://jzhao.people.ust.hk/home/PDFs/2023-CMAME-RTDEM.pdf)).
- **Feb 2024, Mochi v1 ("Fast & Exact Collision Detection").** Mandarapu, James and Kulkarni at Purdue put both phases on RT cores for spheres, equation-defined objects and triangle meshes. On a 30-RT-core RTX 2060 against Oibvh they report 520x to 28x for uniform spheres, and 5.28x to 28.83x on four real mesh scenes ([v1 abstract](https://arxiv.org/abs/2402.14801v1); [v1 text](https://arxiv.org/html/2402.14801v4)).
- **Sep 2024, RT-DCD and RT-CCD.** Sui, Sentis (UT Austin) and Bylard (Dexterity) check robot meshes and swept spheres against obstacle meshes with OptiX, against cuRobo and FCL ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2); [[Batched Continuous Collision Detection on GPUs]]).
- **Feb to Apr 2025, OptiX 9.** Adds Blackwell support, "Hardware-accelerated linear curves (LSS) on Blackwell GPUs", cooperative vectors, and a Clusters API (RTX Mega Geometry) that replaces the deprecated displaced micro-mesh API ([release post](https://forums.developer.nvidia.com/t/optix-9-0-release/322842); [Mega Geometry blog](https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry)).
- **May 2025, Mochi v3.** The arXiv entry is retitled "Mochi: Collision Detection for Spherical Particles using GPU Ray Tracing", drops meshes, adds two co-authors, and moves to an RTX 4070 Ti with a full DEM loop ([v3](https://arxiv.org/html/2402.14801v3)).
- **2026.** ORCS (Jan) removes the neighbor list from RT-core neighbor search; RoboGPU (Mar, v2 Sep) proposes a collision unit built on the ray-tracing accelerator; Mochi appears at ICS 2026 (Jun) as "Rethinking Collision Detection on GPU Ray Tracing Architecture" ([arXiv 2601.15633](https://arxiv.org/abs/2601.15633v2); [arXiv 2603.01517](https://arxiv.org/html/2603.01517); [ICS 2026 page](https://engineering.purdue.edu/~milind/publications/ics2026/)).

---

## ***How It Works***

---

*Every method here does the same three things: decide what goes in the BVH, decide which rays to fire so that every true collision is hit by at least one ray, and filter the hits in a cheap SM-side test.*

```mermaid
flowchart LR
    subgraph Step["One simulation step"]
        A["Update positions<br/>(CUDA kernel)"] --> B{"Rebuild or refit?"}
        B -- refit --> C["optixAccelBuild<br/>UPDATE"]
        B -- rebuild --> D["optixAccelBuild<br/>BUILD"]
        C --> E["optixLaunch<br/>one or more rays per object"]
        D --> E
        E --> F["RT core: BVH walk,<br/>ray-box / ray-triangle"]
        F --> G["SM: intersection or any-hit<br/>exact test, record pair"]
        G --> F
        G --> H["Collision response<br/>(CUDA kernel)"]
    end
```

### Reduction 1: Point Rays into Proxy Boxes

For spheres with centers $c_i$ and radii $r_i$:

1. **Put proxies in the BVH.** Each sphere gets a co-centered proxy of radius $2r_i$. Only its AABB (side $4r_i$) is stored, as a custom primitive ([v3](https://arxiv.org/html/2402.14801v3)).
2. **Fire one point ray per sphere.** A near-zero-length ray starts at each center. A box hit means the other center might be within twice the other sphere's radius.
3. **Narrow phase on the SM.** Check $\lVert c_i - c_j \rVert \le r_i + r_j$ and record the pair.
4. **Remove duplicates.** If both spheres' rays find the pair, only the ray from the smaller ID resolves it; if only one finds it, that one does. Ray IDs, box IDs and particle IDs are the same numbers, so this needs no extra lookup.

Before Mochi, RTNN-style reductions handled different radii by giving every box the *largest* search radius. The ICS abstract says this is where the old approach "fails": boxes get large, duplicates multiply and performance drops ([ICS 2026](https://engineering.purdue.edu/~milind/publications/ics2026/)).

### Why One Ray per Particle Is Enough: The Symmetry Argument

Two spheres touch when

$$\lVert c_i - c_j \rVert \le r_i + r_j \le 2\max(r_i, r_j).$$

**In plain words:** the distance between centers is at most the sum of radii, and that sum is at most twice the bigger radius. So if sphere $j$ is the bigger one, the center $c_i$ lies inside $j$'s proxy sphere of radius $2r_j$, and therefore inside its proxy box. The ray fired from $c_i$ starts inside that box and hits it. The bigger sphere's ray may miss the small one's small proxy, and that is fine, because a collision only needs to be found from one side. The ICS paper states Mochi "is provably sound and guarantees that all true collisions are detected" ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520)).

**Example.** $r_i = 1$, $r_j = 5$, centers 5.5 apart. They touch ($5.5 \le 6$). $j$'s proxy box spans $\pm 10$ around $c_j$, so $c_i$ is inside and $i$'s ray finds $j$. $i$'s proxy box spans only $\pm 2$, so $j$'s ray misses $i$. One hit, one recorded pair.

### A Sketch in OptiX

This is a sketch in the style of RTNN and Mochi, not their code. Vector helpers come from the OptiX SDK; `record_pair` is an atomic bit-set or append.

```cpp
extern "C" __global__ void __raygen__collide() {
    const unsigned i = optixGetLaunchIndex().x;           // one thread per sphere
    const float3 c = params.centers[i];
    optixTrace(params.handle, c, make_float3(1.f, 0.f, 0.f),
               0.f, 1e-16f, 0.f,                          // tmin, tmax: a near-zero-length ray
               OptixVisibilityMask(255), OPTIX_RAY_FLAG_NONE,
               0, 1, 0,                                   // SBT offset, stride, miss index
               i);                                        // payload 0 = my particle ID
}

extern "C" __global__ void __intersection__proxy() {
    const unsigned i = optixGetPayload_0();               // who fired the ray
    const unsigned j = optixGetPrimitiveIndex();          // whose proxy box was hit
    if (i == j) return;                                   // my own proxy
    const float3 d = params.centers[i] - params.centers[j];
    const float  s = params.radius[i] + params.radius[j];
    if (dot(d, d) > s * s) return;                        // box hit, spheres apart
    const float h = 2.f * params.radius[i];               // half-side of MY proxy box
    const bool both = fabsf(d.x) <= h && fabsf(d.y) <= h && fabsf(d.z) <= h;
    if (both && j < i) return;                            // j's ray hits my box too: smaller ID wins
    record_pair(i, j);
    // No optixReportIntersection: the RT core keeps walking to every other box.
}
```

- **Lines 2 to 8:** each launch thread is one sphere; its ray starts at the center and is almost zero long, so it only "hits" boxes that contain the center.
- **Lines 12 to 13:** the payload carries the shooter's ID; the primitive index is the other sphere, because box $j$ was built from sphere $j$.
- **Lines 14 to 17:** skip my own box, then the exact sphere-sphere test (narrow phase) on the SM.
- **Lines 18 to 20:** the duplicate rule. $j$'s ray also hits this pair exactly when $c_j$ lies in my proxy box, so both sides compute the same box test, and only the smaller ID records the pair.
- **Line 22:** never reporting an intersection means traversal never stops early, which is what a collision query needs and a renderer usually does not.

### Reduction 2: Edge Rays for Boxes and Triangles

Mochi v1 handled shapes that are not spheres ([v1 text](https://arxiv.org/html/2402.14801v4)):

| Object | What goes in the BVH | Rays per object | Hit means |
|---|---|---|---|
| Non-uniform spheres (v1 method) | Sphere AABBs | 12 in 3D, along the AABB's edges | Candidate pair; distance test on SM |
| Equation-defined convex objects | Tight AABB | 12 edge rays | Hit point tested with `isInside` |
| Triangle meshes (incl. self-collision) | Each triangle plus 3 auxiliary triangles, one per edge, standing at $\pm\varepsilon N$ | 3, along the triangle's edges | Hit on original triangle = candidate; hit on auxiliary triangle counts only on the original edge |

- **Why edges.** If two convex shapes overlap, an edge of one passes through the other. Tracing every edge as a ray segment ($t \in [0, \text{edge length}]$) catches it.
- **Why auxiliary triangles.** Ray-triangle behaviour is undefined when the ray is coplanar with the triangle, so two triangles lying in one plane could be missed. The upright helper triangles give the coplanar case something to hit.
- **Duplicates are allowed.** Several edges may find the same pair; writes go to a bit array (one byte per 8 pairs) and are idempotent, so the race is harmless.
- **The catch.** v1's exactness argument relies on convexity, and it was not carried to the sphere-only v3 and ICS versions, which dropped meshes.

**RT-DCD** (robots) uses the same idea: trace obstacle-mesh edges against robot links, robot edges against obstacles, or both, after an oriented-bounding-box filter removes links and rays that cannot collide. It is exact for penetrating collisions but deliberately does not report mere surface touching ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2)).

### Vertex Rays for Arbitrary Shapes: RTDEM

RTDEM handles concave mesh particles (sand grains, a nut and bolt) differently ([RTDEM](https://jzhao.people.ust.hk/home/PDFs/2023-CMAME-RTDEM.pdf)):

- A ray is "cast along the opposite direction of the normal at a vertex", with length taken from the bounding-box half-size.
- Only hits on a facet's inward side count, which avoids failures with thin or long particles.
- A two-level BVH (instances of particle meshes) lets the box unit act as broad phase, and "the ray-triangle intersection evaluator is a narrow phase of contact detection" that also returns the penetration distance used for the contact force.
- Which particle of a pair should cast rays "is still an open question": casting from both was safe but in the nut test casting from the nut alone gave 15,813 steps/s against 9,724.

### Swept Spheres as Curves: RT-CCD

For [[Batched Continuous Collision Detection on GPUs|continuous detection]] along a robot path, RT-CCD fits each link sphere's path with piecewise-linear or quadratic B-spline control points and builds OptiX curves from them, since "OptiX curves with a constant radius and a sphere at each endpoint are equivalent to the swept volume". Obstacle mesh edges are then traced against the curves, oriented so vertices are caught too ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2)).

- It is conservative, not exact: about 85% precision, about 99.9% recall with enough control points, and large triangles can hide penetrations because only edges are traced.
- It was slower than RT-DCD on the paper's RTX 3070 because "curve intersection is not hardware-accelerated" there, curve BVHs are rebuilt on the critical path, and swept spheres make large boxes.
- **This note's reading:** Blackwell's hardware linear swept spheres remove the first of those three costs for the piecewise-linear case. No published measurement of RT-CCD on Blackwell was found in this run ([[Swept-Volume Collision Checking for Robot Trajectories]] is planned to follow up).

### When to Refit and When to Rebuild

Refit is cheap but degrades the tree, so query time creeps up until a rebuild resets it. ORCS models this and picks the number of refits $k$ between rebuilds at run time ([arXiv 2601.15633](https://arxiv.org/html/2601.15633v1)):

$$k_u^{\text{opt}} = -1 + \sqrt{1 - \frac{2\,(t_u - t_r)}{\Delta q}}$$

**In plain words:** $t_r$ is the rebuild time, $t_u$ the refit time, and $\Delta q$ how much query time grows per refit step. The bigger the gap between rebuild and refit cost, the more refits are worth doing; the faster the tree degrades, the fewer.

**Worked example (illustrative numbers, not from the paper).** $t_r = 2.0$ ms, $t_u = 0.4$ ms, $\Delta q = 0.02$ ms per step: $k = -1 + \sqrt{1 + 3.2/0.02} = -1 + \sqrt{161} \approx 11.7$, so rebuild about every 12 steps. If particles move twice as fast and $\Delta q$ doubles to 0.04 ms, $k \approx -1 + \sqrt{81} = 8$. ORCS reports its optimizer 1.16x to 3.4x faster than fixed policies for small radii, and up to 10.8x faster than a fixed 200-step policy on clustered particles. Mochi v3 likewise shows times rising when rebuilds are too rare ([v3](https://arxiv.org/html/2402.14801v3)).

### Worked Example: How Much Box Inflation Costs

Uniform spheres of radius $r$: the true "touching" region for another center is a ball of radius $2r$, volume $\tfrac{4}{3}\pi(2r)^3 \approx 33.5\,r^3$. The proxy box has side $4r$, volume $64\,r^3$. So a random box hit is a true contact about $33.5/64 \approx 52\%$ of the time, and each true pair is hit from both sides: roughly 4 SM-side tests per real contact.

Now mixed radii from $1$ to $10$ with the old "largest radius for everyone" rule: a radius-1 particle's box grows from side 4 to side 40, which is $10^3 = 1000\times$ the volume and so roughly 1000x the candidate hits around small particles in a dense pack. Mochi's per-particle proxies keep each box at $4r_i$; that is why its gain over other RT-core baselines grows with radius spread, from 1.04x to 4.33x ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520)).

---

## ***Where It Is Now***

---

*As of December 2026, RT-core collision detection is a strong research result with public code, a published ICS paper and a hardware proposal, but no shipped physics engine uses it, and the GPUs most simulation clusters buy for training have no RT cores.*

- **Mochi (ICS 2026, June).** Sphere-only, FP32, OptiX on NVIDIA; BVH build on SMs, traversal on RT cores; 1.04x to 4.33x over RT-core baselines, up to 23.11x over Oibvh (about 26.3x faster build, about 2x faster detection), DEM runs with millions of particles "up to an order of magnitude" faster than Taichi's CUDA pipelines, and performance holding at 5 million particles ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520)). Code: [Mochi-DCD-on-RT](https://github.com/MDurgaKeerthi/Mochi-DCD-on-RT).
- **Mochi v3 phase numbers (RTX 4070 Ti, freefall).** Detection 60.22x faster than Taichi at 1M particles, rising to 255.16x at 5M; but whole-step speedup only 3.25x to 6.51x, because build (1.68x to 6.74x) and the update kernel (about 1.13x) do not speed up much ([v3](https://arxiv.org/html/2402.14801v3)). This is Amdahl's law in action: once detection is nearly free, the rest of the step dominates.
- **Neighbor search (Jan 2026).** ORCS on an RTX PRO 6000 Blackwell Server Edition beats cell lists at small radius, but "GPU-CELL is highly competitive when the grid cells are balanced in size", is least hurt by extreme interaction counts, and is the most energy efficient in the lattice case ([arXiv 2601.15633](https://arxiv.org/html/2601.15633v1)).
- **Robots (2024 paper, still the reference).** RT-DCD checks 4,096 poses against a scene of more than 190k triangles in 8 ms, up to 3x faster than cuRobo and 14x faster than FCL; cuRobo is still faster in simple scenes ([arXiv 2409.09918](https://arxiv.org/html/2409.09918v2)).
- **Hardware proposals (Sep 2026).** RoboGPU's RoboCore reuses the RT unit's traversal hardware but swaps in separating-axis test units for OBB-vs-AABB tests over octrees, with early exit. In cycle-level simulation it is 13.3x faster than a CUDA baseline and 2.8x faster than Mochi with 48% less energy, at about 2% more area than the RT units. The authors say Mochi "suffers from many unnecessary collision checks" and has no early exit ([arXiv 2603.01517](https://arxiv.org/html/2603.01517)).
- **What engines ship.** MuJoCo Warp and Newton use NxN or SAP broad phases, PhysX uses GPU SAP, and GPU IPC and AVBD use software BVHs ([[Sweep and Prune Broad Phases on GPUs]]; [[Incremental GPU Broad Phases with Found and Lost Pairs]]). None of the docs read for those notes mentions RT cores.
- **Hardware you can buy.** L40S (142 RT cores) and RTX PRO Blackwell cards have them ([L40S](https://www.nvidia.com/en-eu/data-center/l40s.md); [ORCS setup](https://arxiv.org/html/2601.15633v1)). H100 and B200, which most training clusters run, do not (this note's statement; not checked against a spec sheet in this run). On AMD, HIP RT 3.2 (Dec 2026) offers hardware ray tracing on RDNA 2 and newer, with custom primitives, but no collision work on it was found ([HIP RT](https://gpuopen.com/hiprt/)).

### Where RT Cores Beat LBVH, SAP and Grids

| Workload | Likely winner | Why | Evidence |
|---|---|---|---|
| Millions of spheres, mixed radii, one big scene | RT cores (Mochi) | Hardware walk hides divergence; per-particle proxies keep boxes tight | 23.11x vs Oibvh; 60x to 255x detection vs Taichi grid |
| Uniform particles, large radius, even density | Cell list / uniform grid | Balanced cells make the grid walk regular and cheap | ORCS lattice results |
| Batched robot learning: thousands of small worlds | SAP or NxN per world | Block-per-world sorts in shared memory, no tree to build; this note's reading is that per-world acceleration structures and launches would cost more than they save | [[Sweep and Prune Broad Phases on GPUs]] |
| Persistent contacts and pair events | Incremental SAP | RT queries keep no state between steps, so found/lost pairs need a separate diff | [[Incremental GPU Broad Phases with Found and Lost Pairs]] |
| Many robot poses vs a large static mesh | RT cores (RT-DCD) | Static obstacle BVH built once; ray-triangle in hardware | 3x vs cuRobo, 14x vs FCL at 190k triangles |
| Simple scenes, sphere-approximated robots | Sphere/SDF methods (cuRobo) | Far fewer primitives, lower startup cost | RT-DCD paper's own finding |
| Deformable meshes with CCD (cloth, IPC) | Software BVH (LBVH) with refit and front caching | Needs exact primitive-level CCD; RT curves are conservative; topology-fixed refit is cheap | [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] |
| Any GPU without RT cores | LBVH, SAP or grid | No choice | Spec sheets |

---

## ***Trade-offs & Open Problems***

---

*The hardware is fast but closed and narrow: you cannot see the tree, cannot stop early on a condition, and cannot run collisions on the GPUs most people train on.*

- **Opaque BVH.** No control over build quality or split rules, and refit/rebuild timing must be tuned by measurement ([[GPU Tree Construction - LBVH, Radix Trees and Octrees]] gives full control in software).
- **Hand-offs to the SM.** Custom primitives call an intersection program on every box hit, so the RT core keeps stopping to wait for shader code. RoboGPU found predication an "ineffective early termination option" and argues for conditional returns or dedicated test units in hardware ([arXiv 2603.01517](https://arxiv.org/html/2603.01517)).
- **Build and update dominate.** With detection 60x to 255x faster, Mochi's full-step gain falls to 3x to 7x. Cluster BVHs (OptiX 9 Clusters API) promise "the speed of a refit" with most of a rebuild's quality for meshes with stable topology, but no collision paper measured them yet ([Mega Geometry blog](https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry)).
- **Exactness by argument, not by construction.** Point rays are provably sound for spheres. Edge rays need convexity; vertex rays in RTDEM need a mesh fine enough, and the authors say the critical vertex count "has no theoretical basis yet". FP32 adds rare misses (0.07% in RT-DCD).
- **Memory for pairs.** Storing all pairs limits scale; Mochi v1 notes it "can handle millions of objects if we do not need to store the collisions", and ORCS avoids neighbor lists by accumulating forces inside the ray payload or with atomics.
- **No continuous detection yet in hardware terms.** RT-CCD is conservative and was software-bound; Blackwell's linear swept spheres may change that, unmeasured so far.
- **Portability.** Everything published is NVIDIA OptiX. HIP RT and Vulkan/DirectX ray queries exist but no collision study on them was found.
- **Which side casts.** Symmetry lets you cast from one side, but choosing the side well (fewer rays, smaller boxes) for meshes is open; RTDEM calls it "still an open question".

---

## ***Resources***

---

*Primary papers first, then the API documents the methods depend on.*

- Mandarapu, Fuksman, Pelenitsyn, Bernstein, Kulkarni, [Rethinking Collision Detection on GPU Ray Tracing Architecture](https://engineering.purdue.edu/~milind/publications/ics2026/), ICS 2026 ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520); [code](https://github.com/MDurgaKeerthi/Mochi-DCD-on-RT)).
- Mochi v3: [Collision Detection for Spherical Particles using GPU Ray Tracing](https://arxiv.org/html/2402.14801v3), May 2025.
- Mochi v1: Mandarapu, James, Kulkarni, [Fast & Exact Collision Detection](https://arxiv.org/abs/2402.14801v1), Feb 2024 ([full text](https://arxiv.org/html/2402.14801v4)).
- Zhu, [RTNN: Accelerating Neighbor Search Using Hardware Ray Tracing](https://arxiv.org/abs/2201.01366v2), 2022.
- [RT-kNNS Unbound: Using RT Cores to Accelerate Unrestricted Neighbor Search](https://arxiv.org/pdf/2305.18356), 2023.
- Sui, Bylard, Sentis, [Hardware-Accelerated Ray Tracing for Discrete and Continuous Collision Detection on GPUs](https://arxiv.org/html/2409.09918v2).
- Zhao and Zhao, [High-performance ray tracing DEM for arbitrarily-shaped particles](https://jzhao.people.ust.hk/home/PDFs/2023-CMAME-RTDEM.pdf), CMAME 2023.
- Meneses et al., [Advancing RT Core-Accelerated Fixed-Radius Nearest Neighbor Search](https://arxiv.org/abs/2601.15633v2), Jan 2026.
- Liu et al. (Aamodt group), [RoboGPU: Accelerating GPU Collision Detection for Robotics](https://arxiv.org/html/2603.01517), 2026.
- [NVIDIA OptiX 8 Programming Guide](https://raytracing-docs.nvidia.com/optix8/guide/optix_guide.241022.A4.pdf): custom primitives, build flags, updates.
- [OptiX 9.0 release notes](https://forums.developer.nvidia.com/t/optix-9-0-release/322842); [Linear swept spheres on RTX 50](https://developer.nvidia.com/blog/render-path-traced-hair-in-real-time-with-nvidia-geforce-rtx-50-series-gpus); [OptiX 9 and RTX Mega Geometry](https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry).
- [AMD HIP RT](https://gpuopen.com/hiprt/).

---

## ***Related Notes***

---

*The software broad phases this competes with, the CCD notes it could feed, and the hardware notes for the GPUs it runs on.*

- [[Sweep and Prune Broad Phases on GPUs]] — The sort-based broad phase that batched simulators ship.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — PhysX's GPU SAP and pair events, which RT queries do not give you.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the software BVH that RT cores replace.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The software walk over that BVH, with and without a stack.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The software version of what an RT core does: wide compressed nodes and a small stack.
- [[8-Wide BVHs for Collision and Overlap Queries]] — A software wide tree for collision, and how fast it goes stale under refits.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — The software option between refit and rebuild, which the driver does not offer.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Merge or separate overlapping objects, and a rebuild rule that needs no tuning.
- [[Wide BVH Construction on GPUs]] — What a driver has to do to build a wide tree, seen in open code.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — What drivers store in the leaves of these trees, and bytes per triangle by vendor.
- [[Leaf Size for Overlap and Contact Queries]] — Choosing the leaf size yourself in a software collision tree.
- [[Choosing NxN, SAP or BVH Per World]] — Planned: picking a broad phase per world.
- [[Batched Continuous Collision Detection on GPUs]] — Where RT-CCD sits among CCD methods.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — Exact mesh CCD in software.
- [[Swept-Volume Collision Checking for Robot Trajectories]] — Planned: cuRobo swept spheres and RT-CCD in depth.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: BVH refit vs rebuild for deformables.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — What happens after a pair is found.
- [[Recursive and Adaptive Algorithms on GPUs]] — Why tree walks are irregular on SIMT hardware.
- [[Warp Divergence and Warp-Level Primitives]] — The divergence RT cores hide.
- [[Approximate Nearest Neighbor Search on GPUs]] — High-dimensional neighbor search, the other branch of RTNN's family.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Choosing the first radius when the hardware cannot shrink it.
- [[Megakernels]] — OptiX's own history as a megakernel.
- [[Blackwell Architecture]] — The generation that adds hardware swept spheres.
- [[CUDA Memory Model and Atomics]] — Recording pairs and accumulating forces from many rays.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — The software versions of the duplicate rule and of sharing a walk between lanes.
- [[Meshlet and Vertex Compression for GPU Kernels]] — The compressed triangle formats that ray tracing interfaces are starting to accept.
- [[Contact Filtering on GPUs]] — Visibility masks next to the filters of software broad phases.
- [[Biclique Covers and Bit-Mask Compilation]] — What a fixed number of mask bits can express.
- [[Changing Contact Filters While a Simulation Runs]] — Masks, updates and rebuilds when a rule changes.
