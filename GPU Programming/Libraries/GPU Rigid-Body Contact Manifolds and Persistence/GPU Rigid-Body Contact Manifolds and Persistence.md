---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - rigid-bodies
  - contact
  - collision-detection
  - warm-starting
  - determinism
aliases:
  - Contact Persistence on GPUs
  - Persistent Contact Manifolds
  - Contact Matching for Warm Starting
  - Contact Manifolds
status: complete
sources:
  - https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf
  - https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf
  - https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf
  - https://box2d.org/documentation_v3/manifold_8h_source.html
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/manifold.c
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact.c
  - https://box2d.org/documentation3d/md_collision.html
  - https://box2d.org/posts/2024/08/simd-matters/
  - https://box2d.org/posts/2026/07/simd-for-collision/
  - https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btPersistentManifold_8cpp_source.html
  - https://grok.dragonflybsd.org/xref/dports/devel/py-bullet3/bullet3-3.21/src/Bullet3OpenCL/NarrowphaseCollision/b3ContactCache.h
  - https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html
  - https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/structPxGpuDynamicsMemoryConfig.html
  - https://forums.developer.nvidia.com/t/how-to-resolve-this-error-patch-buffer-overflow-detected/276511
  - https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html
  - https://newton-physics.github.io/newton/concepts/collisions.html
  - https://newton-physics.github.io/newton/1.1.0/concepts/collisions.html
  - https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html
  - https://github.com/newton-physics/newton/releases
  - https://newton-physics.github.io/newton/1.2.1/api/_generated/newton.CollisionPipeline.html
  - https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.CollisionPipeline.html
  - https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.Contacts.html
  - https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html
  - https://mujoco.readthedocs.io/en/stable/mjwarp/
  - https://genesis-world.readthedocs.io/en/v0.4.3/_sources/user_guide/advanced_topics/collision_contacts_forces.md.txt
  - https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf
  - https://github.com/sbobyn/three-avbd/wiki
  - https://arxiv.org/abs/1509.04042
  - https://arxiv.org/html/2604.17538
  - https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Contact Manifold Is|What a Contact Manifold Is]]
    - [[#Why Persistence Matters - Warm Starting|Why Persistence Matters: Warm Starting]]
    - [[#Two Ways to Say Same Contact - Feature IDs and Proximity|Two Ways to Say "Same Contact": Feature IDs and Proximity]]
    - [[#Worked Example - How Fast Can a Contact Slide Before It Breaks|Worked Example: How Fast Can a Contact Slide Before It Breaks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Per-Step Pipeline on a GPU|The Per-Step Pipeline on a GPU]]
    - [[#Three Ways to Find Last Step's Contact|Three Ways to Find Last Step's Contact]]
    - [[#A Matching Kernel - Sorted Keys and Binary Search|A Matching Kernel: Sorted Keys and Binary Search]]
    - [[#Carrying State Forward - Impulses, Multipliers and Sticky Anchors|Carrying State Forward: Impulses, Multipliers and Sticky Anchors]]
    - [[#How Many Points per Pair - Reduction|How Many Points per Pair: Reduction]]
    - [[#Fixed Buffers and Overflow|Fixed Buffers and Overflow]]
    - [[#Worked Example - What Persistence Costs for a 110,000-Body Pile|Worked Example: What Persistence Costs for a 110,000-Body Pile]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A contact manifold is the small set of points where two bodies touch, sharing one normal. Iterative rigid-body solvers converge in few iterations only if each point starts the step with last step's force, so the collision pipeline must say which of this step's points is which of last step's. On a GPU, where contacts come out of atomics in a different order every step, that identity has to be rebuilt by keys, sorting or hashing.*

- **What is kept.** Per contact point: the accumulated normal and friction impulse (sequential impulse, Box2D, Jolt, PhysX) or the multiplier $\lambda$ and penalty $k$ (AVBD, Newton's `SolverVBD`). Reusing them is *warm starting*; for granular piles it sped up projected Gauss-Seidel by 2 to 5 times ([Wang, Servin & Berglund 2015](https://arxiv.org/abs/1509.04042)).
- **How a point is recognized.** Either by a *feature ID*, the pair of edge or vertex indices that produced it during clipping (Catto's "Contact ID", Box2D's 16-bit `B2_MAKE_ID(a, b)`), or by *proximity*: the nearest old point within a threshold (Bullet's contact-breaking threshold, Jolt's 1 cm, Newton's 0.5 mm midpoint distance plus a normal check).
- **How many points.** Usually 4 per normal in 3D and 2 in 2D, chosen to maximize contact area ([Gregorius 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf); Bullet and Box3D cap at 4). GPU engines vary: up to 5 in Genesis, 8 in three-avbd, and a default of 10 in one copy of Newton's guide.
- **The GPU part.** Narrow phases append contacts with atomics, so slot $i$ this step is unrelated to slot $i$ last step. Newton radix-sorts all contacts by a 64-bit `(shape_a, shape_b, sub_key)` key and binary-searches last step's sorted keys; three-avbd uses a hash table; per-pair slot caches (Bullet3's `b3ContactCache`) keep state with the broad-phase pair.
- **Where it is now (Dec 2026).** Newton 1.2 added `contact_matching` (`"latest"`, and an experimental `"sticky"` that replays last step's anchors) and `rigid_contact_history` for VBD warm starts, both off by default; PhysX GPU contact generation requires its persistent contact manifold (PCM); MuJoCo Warp keeps no per-contact history and warm-starts accelerations instead. Every GPU engine uses fixed-size contact buffers, and overflow drops contacts or is undefined.

## ***The Problem***
---
*Collision detection runs from scratch every step, but solvers want continuity. Without a link between steps, every resting contact starts at zero force, stacks sag and jitter, and a solver with a fixed iteration budget never catches up.*

- **Iterative solvers carry little information per iteration.** A box at the bottom of a 40-box stack must hold the weight of 39 boxes. Sequential impulse, XPBD or AVBD move that weight down one contact layer per iteration or color pass ([[Colored Gauss-Seidel in GPU Physics Solvers#Convergence and the Number of Colors|propagation per sweep]]). Starting from last step's answer means the solver only has to fix this step's change, which is small for resting contact.
- **Warm starting needs identity.** Catto's 2007 talk puts it plainly: reusing the old solution reduces iterations and improves stability, but only if old and new contacts can be matched ([GDC 2007](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf)). A wrong match is worse than none: an old impulse applied at the wrong place adds energy.
- **Contact points are noisy.** Clipping, GJK/EPA and SDF queries return slightly different points each step even for a box at rest. Gregorius: "The solver likes coherent contact points as this improves stability" ([GDC 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf)). Newton describes its sticky mode as being for "stacking scenarios where small frame-to-frame geometric jitter on persistent contacts degrades stability" ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).
- **The GPU makes order arbitrary.** A CPU engine keeps a contact object per body pair and updates it in place. A GPU narrow phase runs one thread or warp per candidate pair and appends results with an atomic counter, so the output order depends on scheduling: "GPU thread scheduling is non-deterministic, so the order in which contacts are written" can vary between runs ([Newton](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)). Matching must therefore be by content, not by position in an array.
- **Memory is fixed up front.** GPU pipelines preallocate contact arrays, often inside a [[CUDA Graphs|captured CUDA graph]], so a pile that produces more contacts than planned loses some of them.

## ***Foundations***
---
*Three ideas carry the whole topic: a manifold is a few points sharing a normal; warm starting reuses each point's last force; and a point is "the same" either because the same features made it or because it is close to where it was.*

### What a Contact Manifold Is

Gregorius defines it as "a set of contact points that share a common normal" ([GDC 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf)). Catto describes the ideal shape: for convex polyhedra the true contact region is a point, a segment or a convex polygon, approximated by a few points ([GDC 2007](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf)).

| Field | Meaning | Example source |
|---|---|---|
| Normal | Unit direction from shape A to shape B, shared by all points | Box3D `b3Manifold.normal` |
| Point or anchors | Where the bodies touch; often stored as offsets in each body's frame | Box2D `point`, `anchorA`/`anchorB`; Newton `point0`/`point1` |
| Separation | Signed distance; negative if penetrating, positive for speculative points | Box2D `separation`; Newton `depth` |
| ID | What made this point, for matching | Box2D `id`; Bullet none (proximity) |
| Persisted state | Accumulated impulses, or $\lambda$ and $k$ | Box2D `normalImpulse`, `tangentImpulse`; Newton VBD history |
| Persisted flag | Did this point exist last step | Box2D `persisted` |

Box2D v3's manifold point fields read: `id` "uniquely identifies a contact point between two shapes" and `persisted`: "did this contact point exist the previous step?" ([manifold.h](https://box2d.org/documentation_v3/manifold_8h_source.html)). Box3D stores up to `B3_MAX_MANIFOLD_POINTS` (4) points per manifold with "separation, impulses, and feature ids", plus per-manifold friction, twist and rolling impulses ([Box3D collision docs](https://box2d.org/documentation3d/md_collision.html)).

Two ways to build one:

| Approach | How | Strength | Weakness |
|---|---|---|---|
| Incremental (persistent) | Find one point per step (GJK/EPA), add it to a cache of up to 4, drop stale ones | Cheap per step; works for any convex shape | Needs several steps to fill: until "the center of mass projects inside the manifold" the body can tip, which takes "at least four frames" |
| One-shot | SAT finds the touching features, clipping makes all points at once | Full manifold "at frame 1 when the two shapes start touching" | Needs polyhedral features; more work per step |

Both quotes are from [Gregorius 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf). PhysX's PCM is a hybrid: it "generates a full manifold of contacts when two shapes first come into contact", then "recycles and updates the existing contacts from the previous frame", adding a point when the shapes move "more than a threshold amount" and rerunning full generation if too many drop out ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html)).

### Why Persistence Matters - Warm Starting

For a sequential-impulse solver each contact row $j$ keeps an accumulated impulse $P_j$, clamped to $P_j \ge 0$ for the normal and to the friction cone for tangents ([Catto 2006](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf)). Warm starting sets the first iterate to last step's value:

$$
P_j^{(0)} = \begin{cases} P_{m(j)}^{t-1} & \text{if new contact } j \text{ matched old contact } m(j) \\ 0 & \text{otherwise} \end{cases}
$$

*In words: if this contact existed last step, begin with the impulse it ended with; if it is new, begin with nothing.* For a box resting on the ground, the right impulse is $m g h$ per step every step, so a matched contact starts already correct and the iterations only fix small changes.

Primal-dual solvers do the same with their own state. AVBD scales last step's values, $\lambda^{(0)} = \alpha\gamma\lambda^{t-1}$ and $k^{(0)} = \max(\gamma k^{t-1}, k_{\text{start}})$, and says the narrow phase must persist "the constraint force and stiffness variables for warm-starting purposes" ([Giles et al. 2025](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf); see [[Augmented Lagrangian Rigid-Body Solvers on GPUs#Error Correction and Warm Starting|AVBD warm starting]]).

### Two Ways to Say Same Contact - Feature IDs and Proximity

| | Feature IDs | Proximity (nearest point) |
|---|---|---|
| Key | Which vertex, edge or face of each shape produced the point | Position, sometimes plus normal |
| Survives sliding | Yes, while the same features stay in contact | Only up to the distance threshold per step |
| Needs | Polyhedral features with stable numbering (boxes, hulls, polygons) | Nothing beyond the point; works for spheres, capsules, SDFs, meshes |
| Breaks when | The touching feature changes (box tips onto another face) | The point moves more than the threshold, or two points are closer than it |
| Used by | Catto 2007, Box2D, Box3D | Bullet `btPersistentManifold`, Jolt; Newton combines a pair and sub-feature key with a proximity check |

**Feature IDs.** In box-box clipping each output point lies where an edge of one box crosses a side plane from the other; Catto's rule: "Store the two edge numbers with each contact point – this is the Contact ID" ([GDC 2007](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf)). Box2D v3 packs the two indices into 16 bits, `#define B2_MAKE_ID( A, B ) ( (uint8_t)( A ) << 8 | (uint8_t)( B ) )`, setting `cp->id = B2_MAKE_ID( i11, i22 )` in polygon clipping and `0` for circles, which have one point ([manifold.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/manifold.c)). Matching is then an exact comparison: for each new point, find the old point with the same `id`, copy `normalImpulse` and `tangentImpulse`, and set `persisted = true` ([contact.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact.c)). The 8-bit fields limit each shape to 256 features, which suits Box2D's small polygons (this note's reading of the cast).

**Proximity.** Bullet's `getCacheEntry` compares a new point's position in body A's frame with each cached point and takes the nearest within the squared *contact breaking threshold*; `refreshContactPoints` drops a cached point when its separation along the normal exceeds the margin or when "relative movement orthogonal to normal exceeds margin" ([btPersistentManifold.cpp](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btPersistentManifold_8cpp_source.html)). Jolt keeps contact forces for warm starting when old and new points are within `mContactPointPreserveLambdaMaxDistSq` = $(0.01\ \text{m})^2$ ([PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html)). Newton 1.2 measures "the world-space contact midpoint `0.5 * (world(point0) + world(point1))`", so "swapping the two shapes of a pair does not change whether a contact matches", and "pure changes in penetration depth register as motion on both sides of the contact" ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).

### Worked Example - How Fast Can a Contact Slide Before It Breaks

*A proximity threshold is really a speed limit: a point that moves farther than the threshold in one step counts as new and loses its warm start. The numbers are the engines' defaults; the arithmetic is this note's.*

$$
v_{\text{break}} = \frac{d_{\text{threshold}}}{h}
$$

*In words: the fastest a contact point can slide and still be recognized is the threshold distance divided by the time step.*

| Engine default | $d_{\text{threshold}}$ | $h$ | $v_{\text{break}}$ |
|---|---|---|---|
| Newton `contact_matching_pos_threshold` | 0.0005 m | 1/60 s | $0.0005 \times 60 = 0.03$ m/s |
| Jolt `mContactPointPreserveLambdaMaxDistSq` | 0.01 m | 1/60 s | $0.01 \times 60 = 0.6$ m/s |
| Newton, with 4 substeps | 0.0005 m | 1/240 s | 0.12 m/s |

So with Newton's default, a box sliding at 3 cm/s, about a thirtieth of walking pace, loses its contact history every step, while a box at rest keeps it. That is the intended trade: Newton's matcher targets resting stacks, where a tight threshold avoids wrongly inheriting forces. A sliding contact's friction is at the cone limit anyway, so its normal force matters more than its history. Feature IDs have no such limit: a box sliding across a floor keeps the same face-against-face features and the same IDs at any speed. Catto listed persistence for sliding contacts as an open issue ([GDC 2007](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf)).

## ***How We Got Here***
---
*Persistent manifolds started in CPU game engines in the 2000s, where a contact object per body pair kept its state in place. GPU engines had to replace that object with keys, because their contacts are rebuilt in parallel and in arbitrary order each step.*

```mermaid
timeline
    title Contact manifolds and persistence
    2000s : Bullet persistent manifold, 4 points, breaking threshold
    2006 : Sequential impulses with accumulated, warm-started impulses (Catto)
    2007 : Contact IDs from clipping features (Catto, GDC)
    2010s : Bullet3 OpenCL GPU pipeline keeps a 4-point b3ContactCache
    2015 : One-shot vs incremental manifolds (Gregorius, GDC) : warm-started PGS for granular matter, 2 to 5x
    2024 : Box2D v3 with persisted flag and anchors : persistent graph colors
    2025 : AVBD persists lambda and k per contact : three-avbd hash table, 8 points per pair
    2026 : Newton 1.2 contact matching (latest, sticky) and VBD contact history : Box3D 0.1, 4-point manifolds : MJWarp fixed buffers
```

- **2006 to 2007, Box2D's lineage.** Catto's sequential-impulse talk made accumulated, clamped impulses the standard, which only pays off with warm starting ([2006](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf)); his manifold talk added contact IDs and the advice to keep "the minimum number of contact points for a stable simulation", for example 4, rejecting new points too close to existing ones ([2007](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf)).
- **Bullet's incremental cache.** `btPersistentManifold` holds `MANIFOLD_CACHE_SIZE` 4 points; when full, `sortCachedPoints` keeps the deepest point and replaces the one whose removal leaves the largest area ([source](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btPersistentManifold_8cpp_source.html)). Its OpenCL successor kept the same 4-point cache, described as "a contact point cache, it stays persistent as long as objects are overlapping in the broadphase" ([b3ContactCache.h](https://grok.dragonflybsd.org/xref/dports/devel/py-bullet3/bullet3-3.21/src/Bullet3OpenCL/NarrowphaseCollision/b3ContactCache.h)).
- **2015, the one-shot argument.** Gregorius showed that incremental manifolds cause an artificial torque from the first single point and in the worst case lets objects rotate out of the world, and argued for SAT plus clipping, reduction to the 4 points of largest area, and caching last step's separating axis and features for "a speed-up by an order of magnitude or more" ([GDC 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf)). The same year, Wang, Servin and Berglund measured a 2 to 5 times speedup from warm-starting projected Gauss-Seidel in granular simulation ([arXiv](https://arxiv.org/abs/1509.04042)).
- **PhysX on the GPU.** PCM became PhysX's default ("PCM is now the default collision detection method"), and GPU contact generation requires it: "PxSceneFlag::eENABLE_PCM must be enabled for GPU contact generation to be performed" ([advanced collision](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html); [GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)).
- **2024 to 2026, Box2D v3 and Box3D.** Box2D v3 stores per-point anchors, IDs and a `persisted` flag, and also keeps its graph colors persistent across steps ([manifold.h](https://box2d.org/documentation_v3/manifold_8h_source.html); [SIMD Matters](https://box2d.org/posts/2024/08/simd-matters/)). Box3D 0.1 (2026) uses 4-point manifolds with feature IDs ([Box3D docs](https://box2d.org/documentation3d/md_collision.html)).
- **2025, AVBD.** The AVBD paper persists $\lambda$ and $k$ per contact and freezes contact points along the tangent plane while static friction holds, but does not say how contacts are matched ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). three-avbd fills that in with "contact persistence through a hash table (warm-started penalties and multipliers)" and "up to eight contacts per pair" ([wiki](https://github.com/sbobyn/three-avbd/wiki)).
- **2026, Newton.** Newton 1.0's `CollisionPipeline` had no matching option; the 1.1 collisions guide has no matching section; by 1.2 it offers `contact_matching` modes, contact reports and VBD contact history ([1.0 API](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.CollisionPipeline.html); [1.1 guide](https://newton-physics.github.io/newton/1.1.0/concepts/collisions.html); [1.2 guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).

## ***How It Works***
---
*A GPU step finds candidate pairs, generates and reduces contact points per pair in parallel, puts the points into a canonical order, matches them against last step's, copies state across, solves, and saves this step's keys and state for the next step.*

### The Per-Step Pipeline on a GPU

```mermaid
flowchart TD
    A["Broad phase: candidate shape pairs<br/>(BVH, SAP or explicit list)"] --> B["Narrow phase: one thread or warp per pair<br/>generates points, atomic append"]
    B --> C["Reduce to a few points per pair or per normal bin"]
    C --> D["Radix sort all contacts by key<br/>(shape_a, shape_b, sub_key)"]
    D --> E["Match: binary search in last step's sorted keys,<br/>check distance and normal"]
    E --> F["Optional sticky replay:<br/>reuse last step's anchors and normal"]
    F --> G["Warm start: copy impulses or lambda, k<br/>from the matched old contact"]
    G --> H["Solver iterations"]
    H --> I["Save keys, midpoints, normals and<br/>solver state as 'previous'"]
    I -. next step .-> A
```

This is the shape of Newton 1.2's pipeline: sorting "all contact arrays are reordered by a 64-bit key encoding `(shape_a, shape_b, sub_key)`" through "a radix sort + gather pass", after which "the matcher binary-searches the current contacts against the previous frame's sorted keys, then verifies candidates against a world-space distance threshold and a normal dot-product threshold"; "Replay of the matched previous-frame geometry happens after the deterministic sort" ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)). The sort itself is the [[Sorting and Hashing on GPUs|GPU radix sort]]; Newton notes it is "fully CUDA-graph-capturable" and that any matching mode "implies `deterministic=True`".

### Three Ways to Find Last Step's Contact

| Design | Where state lives | Lookup | Who | GPU cost and catch |
|---|---|---|---|---|
| Per-pair slots | In the broad-phase pair record, a fixed array of up to $K$ points | Direct: the pair's slot; inside it, by ID or nearest point | Bullet3 OpenCL; likely PhysX GPU (this note's reading of its found/lost pair buffers) | Pair records must be stable across steps, so the broad phase must report found and lost pairs instead of a fresh list |
| Sort and search | In flat arrays sorted by key each step | Binary search in last step's sorted keys | Newton 1.2 | One radix sort per step; deterministic order for free |
| Hash table | In a table keyed by pair and feature | Hash probe | three-avbd | No sort, but table sizing, probing and clearing stale entries |

PhysX's GPU memory config has `foundLostPairsCapacity` for "found/lost pair reports in the broad phase", which is how per-pair state can survive while the pair stays overlapping ([PxGpuDynamicsMemoryConfig](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/structPxGpuDynamicsMemoryConfig.html)); how those reports are produced is in [[Incremental GPU Broad Phases with Found and Lost Pairs]]. The sort-and-search design has a useful side effect: the sorted order is a canonical order, so it doubles as the fix for nondeterministic atomic append ([[Deterministic and Batch-Invariant Kernels]]).

### A Matching Kernel - Sorted Keys and Binary Search

*A sketch of the sort-and-search match, one thread per current contact. The layout, names and the nearest-wins rule are this note's; Newton's own kernel is not documented at this level.*

```cuda
// Current and previous contacts are each sorted by 64-bit key = (shape_a, shape_b, sub_key).
__global__ void match_contacts(int n, const unsigned long long* key,
                               const float3* mid, const float3* nrm,
                               int n_prev, const unsigned long long* prev_key,
                               const float3* prev_mid, const float3* prev_nrm,
                               float pos_thr2, float dot_thr, int* match) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n) return;
  unsigned long long k = key[i];
  int lo = 0, hi = n_prev;                       // lower_bound(prev_key, k)
  while (lo < hi) { int m = (lo + hi) >> 1; if (prev_key[m] < k) lo = m + 1; else hi = m; }
  int best = -1; float best_d2 = pos_thr2; bool key_seen = false;
  for (int j = lo; j < n_prev && prev_key[j] == k; ++j) {   // all old contacts with this key
    key_seen = true;
    float3 d = sub(mid[i], prev_mid[j]);
    float d2 = dot(d, d);
    if (d2 <= best_d2 && dot(nrm[i], prev_nrm[j]) >= dot_thr) { best = j; best_d2 = d2; }
  }
  match[i] = best >= 0 ? best : (key_seen ? -2 : -1);       // -1 new, -2 broken
}
```

Line by line, in plain words:

- **Sorted inputs.** Both steps' contacts were sorted by the same key, so all contacts of one shape pair (and one sub-feature) sit next to each other. `sub`/`dot` are the usual small vector helpers.
- **Binary search.** `lo` ends at the first old contact whose key is not smaller than this one: about $\log_2 n_{\text{prev}}$ reads, about 20 for a million contacts. Neighboring threads search for neighboring keys, so their probes hit the same cache lines.
- **Candidate loop.** Every old contact with the same key is a candidate. With a fine `sub_key` (a triangle or feature index) there is usually one.
- **Two checks.** The midpoint must have moved less than the threshold and the normal must have turned less than the dot-product limit; Newton's defaults are 0.0005 m and 0.995, about 5.7 degrees ([CollisionPipeline 1.2.1](https://newton-physics.github.io/newton/1.2.1/api/_generated/newton.CollisionPipeline.html)).
- **Three outcomes.** The matched old index, `-1` for "new contact (no match found)", or `-2` for "key matched but position/normal thresholds exceeded (broken)": the same codes as Newton's `rigid_contact_match_index` ([Contacts](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.Contacts.html)).

One gap in this sketch: two new contacts can match the same old one, and both would inherit its full force, doubling it. A second pass that keeps only the nearest claimant per old contact (for example `atomicMin` on a packed distance-and-index word per old slot) removes that (this note's observation; see [[CUDA Memory Model and Atomics]]).

### Carrying State Forward - Impulses, Multipliers and Sticky Anchors

What gets copied depends on the solver:

| Solver | State per contact | Copied as | Source |
|---|---|---|---|
| Sequential impulse (Box2D) | Normal and tangent impulse | Exactly, on ID match | [contact.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact.c) |
| Jolt | Contact impulses | When points are within 1 cm | [PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html) |
| AVBD paper | $\lambda$, $k$ | Scaled: $\alpha\gamma\lambda$, $\max(\gamma k, k_{\text{start}})$ with $\alpha = 0.95$, $\gamma = 0.99$ | [Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf) |
| Newton `SolverVBD`, hard contacts | $\lambda$, $k$, sticky anchors; $C_0$ recomputed | Via `rigid_contact_match_index`, $\gamma = 0.999$ default | [SolverVBD 1.2](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html) |
| Newton `SolverVBD`, soft contacts | $k$ only | Restored penalty "useful with ramping" | same |
| MuJoCo Warp | Nothing per contact | Warm start from `qacc_warmstart`, the previous accelerations | [MJWarp docs](https://mujoco.readthedocs.io/en/stable/mjwarp/) |

**Anchors.** Storing each point as an offset in each body's frame (Box2D's `anchorA`, Newton's `point0`/`point1`) lets the solver recompute the gap as bodies move without rerunning collision. *Sticky* anchors go further: a matched contact keeps last step's anchors instead of the freshly generated ones, so a resting contact does not wander by collision noise. AVBD does this for static friction: when the previous step stayed inside the friction cone, "we do not allow the contact points to move along the tangent directions" ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). Newton's `"sticky"` mode will "overwrite each matched contact's body-frame contact points (`point0`/`point1`)", offsets and normal with saved values, while unmatched contacts "pass through with their fresh narrow-phase geometry"; it is marked experimental ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).

A short warm-start kernel after matching, for an AVBD-style solver (this note's sketch):

```cuda
__global__ void warm_start(int n, const int* match, const float3* prev_lam, const float3* prev_k,
                           float alpha, float gamma, float k_start, float3* lam, float3* k) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n) return;
  int j = match[i];
  if (j >= 0) {                                   // matched: decay last step's values
    lam[i] = scale(prev_lam[j], alpha * gamma);   // normal and two tangent rows
    k[i]   = fmax3(scale(prev_k[j], gamma), k_start);
  } else {                                        // new or broken: cold start
    lam[i] = make_float3(0.f, 0.f, 0.f);
    k[i]   = make_float3(k_start, k_start, k_start);
  }
}
```

- **One thread per contact, no conflicts.** Each thread writes only its own row, so this is a plain gather from last step's arrays through `match`.
- **Decay.** Multiplying by $\alpha\gamma \approx 0.94$ (paper values) keeps old force from carrying penetration correction into the next step; see [[Augmented Lagrangian Rigid-Body Solvers on GPUs#Error Correction and Warm Starting|why α scales λ]].
- **Cold start is the fallback.** A broken contact (`-2`) gets the same treatment as a new one in this sketch. A gentler choice would keep $k$ but drop $\lambda$, since stiffness is about the pair and force is about the point (this note's suggestion, untested).

### How Many Points per Pair - Reduction

*More points per pair cost memory, matching work and solver rows; fewer points make stacks tip. Engines settle on 4 per normal in 3D, chosen for area, with more for mesh and SDF contacts that have several normals.*

- **Choose for area.** Gregorius's recipe: start from a coherent point (a support point in a fixed direction, or the deepest point), add the farthest point, then the one maximizing triangle area, then the one adding most area outside an edge: "Maximize area, not distance!" Picking extreme points along two fixed axes is simpler, but "the result is now dependent on the choice of your axes!" ([GDC 2015](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf)).
- **Bullet's rule when full.** Keep the deepest point, replace the one whose removal leaves the largest area ([source](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btPersistentManifold_8cpp_source.html)).
- **Normal bins for meshes and SDFs.** Newton's reduction: "Contacts are binned by normal direction (polyhedron face directions)", "scored by spatial distribution and penetration depth", and representatives "selected to preserve coverage and depth cues"; options can rotate normals to the aggregate force or add "an anchor contact at the center of pressure for each normal bin" ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)). For determinism, contacts carry "a geometry-derived fingerprint (triangle/edge index)" used as a tiebreaker in the `atomic_max` reduction, which is also what makes them matchable.
- **Fixed caps per pair.** Genesis stores "at most five contacts" per pair and builds multi-contact for convex pairs by "small pose perturbations around the first contact normal" ([Genesis docs](https://genesis-world.readthedocs.io/en/v0.4.3/_sources/user_guide/advanced_topics/collision_contacts_forces.md.txt)); three-avbd allows eight ([wiki](https://github.com/sbobyn/three-avbd/wiki)); an undated copy of Newton's unversioned collisions guide gives `rigid_contact_max_per_pair` a default of 10, a setting the versioned 1.2 guide does not mention ([Newton guide, unversioned](https://newton-physics.github.io/newton/concepts/collisions.html)).
- **Coherence across steps.** For one-shot manifolds, Gregorius biases the choice toward face contacts over edge contacts and toward one face axis over another, so the same features win each step and points stay matchable.

### Fixed Buffers and Overflow

*Every GPU engine sizes contact arrays in advance. When a scene needs more, the engines warn and drop, or the behavior is undefined; none grows the main contact buffer mid-step.*

| Engine | Buffer | On overflow | Source |
|---|---|---|---|
| PhysX GPU | `maxRigidContactCount`, `maxRigidPatchCount` (double-buffered, pinned host), found/lost pair capacities | "issue warnings and discard overflowing objects like contacts/constraints/pairs"; statistics report the size needed next run | [GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html); [config](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/structPxGpuDynamicsMemoryConfig.html) |
| Newton collision | `rigid_contact_max` (estimated from the model), `shape_pairs_max`, `max_triangle_pairs` | `verify_buffers` launches a one-thread kernel that "prints warnings on any intermediate candidate-pair or final rigid contact buffer overflow" | [CollisionPipeline 1.2.1](https://newton-physics.github.io/newton/1.2.1/api/_generated/newton.CollisionPipeline.html) |
| Newton `SolverVBD` | Per-body lists: 64 body-body, 256 body-particle contacts per body | "fixed and will not be dynamically resized"; too small means "contact overflow" | [SolverVBD 1.2](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html) |
| MuJoCo Warp | `nconmax`/`naconmax` contacts, `njmax` constraints per world | "undefined behavior"; with `warn_overflow` kernels print a warning and set bits in `Data.overflow` | [MJWarp docs](https://mujoco.readthedocs.io/en/stable/mjwarp/) |
| three-avbd SDF path | Contact capacity | "automatic capacity growth" (experimental 0.4 SDF collisions) | [wiki](https://github.com/sbobyn/three-avbd/wiki) |

Users meet these limits as messages like "Patch buffer overflow detected, please increase its size to at least 272000 in the scene desc!" from PhysX in Isaac Sim ([NVIDIA forum, Dec 2023](https://forums.developer.nvidia.com/t/how-to-resolve-this-error-patch-buffer-overflow-detected/276511)). Overflow also interacts with persistence: a contact dropped this step has no record next step, so it comes back cold, and since drop order follows the atomic append order, which contacts survive can vary between runs (this note's reasoning). Newton's per-body lists fit a primal solver, which gathers by body, not by contact ([[Augmented Lagrangian Rigid-Body Solvers on GPUs#The Primal Pass - One 6x6 Solve per Body|AVBD primal pass]]): each body needs the indices of the contacts that touch it, a CSR-like structure built with a scan or a fixed-width slot array ([[Parallel Reduction and Scan]]; this note's reading of why the lists exist).

### Worked Example - What Persistence Costs for a 110,000-Body Pile

*Persistence is bookkeeping, not math, so its cost is memory traffic. The pile size and solve time are AVBD's; the contact counts, record layout and sort cost are this note's assumptions and arithmetic.*

**Assumptions.** 110,000 bodies, each touching 3 neighbors counted once ($3.3 \times 10^5$ pairs), 4 points per pair: $n = 1.32 \times 10^6$ contacts. Per contact we persist an 8-byte key, a 12-byte midpoint, a 12-byte normal, 12 bytes of $\lambda$ and 12 of $k$ (three rows each) and 24 bytes of body-frame anchors:

$$
\text{state} = 1.32 \times 10^6 \times (8 + 12 + 12 + 12 + 12 + 24)\ \text{B} = 1.32 \times 10^6 \times 80\ \text{B} \approx 106\ \text{MB}
$$

*In words: about a tenth of a gigabyte for last step's contacts, and the same again for this step's.*

**Sort.** A least-significant-digit radix sort of 64-bit keys with a 4-byte payload, 8 bits per pass, makes 8 passes, each reading and writing 12 bytes per element:

$$
\text{traffic} \approx 8 \times 2 \times 12\ \text{B} \times 1.32 \times 10^6 \approx 253\ \text{MB}, \qquad
\frac{253\ \text{MB}}{1{,}008\ \text{GB/s}} \approx 0.25\ \text{ms}
$$

*In words: on an RTX 4090 at its 1,008 GB/s peak ([Ada whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf)), sorting the keys costs about a quarter of a millisecond at best.* Packing shape indices into fewer bits cuts passes: two 17-bit shape indices and a few bits of sub-key fit in 40 bits, five 8-bit passes. Then the gather that reorders the 80-byte records reads and writes about $2 \times 106 = 212$ MB, another 0.2 ms.

**Match and warm start.** Binary search adds about $\log_2(1.32 \times 10^6) \approx 20$ dependent reads per contact, mostly cache hits because sorted neighbors search for neighboring keys; the warm-start gather reads 24 bytes of $\lambda$ and $k$ per matched contact.

**Compared with the solve.** AVBD reported 3.5 ms for the solver and 9.8 ms with collision detection for this pile ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). Roughly half a millisecond of sort, gather and match is about 5% of the frame, and it is what lets the solver get away with 4 iterations (in the paper's stiffness-ratio test, the $\gamma = 0$ run "fails to accumulate tension"). Persistence is cheap next to what it saves, as long as it is done with bandwidth-bound passes ([[Roofline Model and Arithmetic Intensity]], [[Memory Coalescing]]).

## ***Where It Is Now***
---
*As of December 2026, contact persistence on GPUs is shipping but optional: Newton made it a pipeline feature in 1.2, PhysX bakes it into PCM, and several GPU engines skip per-contact history altogether.*

- **Newton 1.2 (docs read Dec 2026).** `contact_matching` is `"disabled"` by default; `"latest"` fills `rigid_contact_match_index` and keeps fresh geometry; `"sticky"` (experimental) replays last step's anchors and normal for matched contacts; `contact_report=True` gives index lists of new and broken contacts. The replay buffers are "only allocated when the mode is `"sticky"`"; `"latest"` and `"disabled"` "pay zero additional memory and launch no additional kernels" for replay. On the solver side, `SolverVBD`'s `rigid_contact_history` defaults to `False`; turned on, it restores $\lambda$, $k$ and sticky anchors for hard contacts and needs `CollisionPipeline(contact_matching="latest")` ([collisions guide](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html); [SolverVBD 1.2](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)). Hydroelastic contacts "are not yet covered by deterministic ordering", so they cannot be matched this way yet.
- **Newton 1.9.0 (Dec 10, 2026).** The latest release's collisions guide still offers `contact_matching` (`"latest"`, `"sticky"`) and adds opt-in, velocity-driven speculative contacts for rigid, non-hydroelastic pairs; how those interact with matching is covered in [[Speculative Contacts and Contact Margins on GPUs#Margins and Contact Matching|Speculative Contacts and Contact Margins on GPUs]] ([1.9 guide](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html); [releases](https://github.com/newton-physics/newton/releases)).
- **PhysX 5.** GPU contact generation runs only with PCM; pairs that request contact modification fall back to the CPU, as do hulls over 64 vertices or 32 vertices per face; overflowing contacts, patches and pairs are discarded with a warning ([GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)).
- **MuJoCo Warp.** No per-contact persistence is documented; the solver warm-starts from `qacc_warmstart`, and contact and constraint buffers are fixed, with overflow leading to "undefined behavior" and no automatic reset of unstable worlds ([MJWarp docs](https://mujoco.readthedocs.io/en/stable/mjwarp/)).
- **Genesis.** Caches per pair only collision-search hints ("the ID of the previously deepest vertex" and the last separating normal, cleared when the pair separates) and keeps contacts of hibernated bodies without re-evaluating them ([Genesis docs](https://genesis-world.readthedocs.io/en/v0.4.3/_sources/user_guide/advanced_topics/collision_contacts_forces.md.txt)).
- **Box2D and Box3D (CPU).** Box3D 0.1 (2026) keeps 4-point manifolds with feature IDs; Catto's July 2026 post vectorizes SAT edge tests with SSE2/AVX2 for hulls (Box3D has a "hard 128 edge limit") and reports the convex pile running over twice as fast as scalar ([SIMD for collision](https://box2d.org/posts/2026/07/simd-for-collision/)). These are the reference designs that GPU engines adapt.
- **Differentiable simulation pushes the other way.** A 2026 ICRA workshop paper builds manifolds from scratch every step for smooth gradients, noting that "maintaining a buffer couples gradients across timesteps which is unsuitable for optimal control", and reports an order of magnitude faster narrow phase than MJX ([Beker et al.](https://arxiv.org/html/2604.17538)).

## ***Trade-offs & Open Problems***
---
*Persistence buys iterations with memory and determinism. The open questions are how to keep identity for sliding, mesh and SDF contacts, how to avoid double-claiming, and how persistence fits with differentiable and batched simulation.*

| Choice | Gains | Costs |
|---|---|---|
| Feature IDs | Exact; survives sliding | Needs polyhedral features with stable numbering; changes when the touching feature changes |
| Proximity matching | Works for any shape | Speed limit of threshold over step; two close points can swap |
| Tight threshold (Newton 0.5 mm) | Rarely inherits the wrong force | Sliding contacts start cold every step |
| Sticky anchors | Quiet stacks, better static friction | Anchors drift from true geometry until the match breaks; experimental in Newton |
| Sort and search | Canonical order, determinism, no hash tuning | One radix sort and gather per step |
| Hash table | No sort | Sizing, probing, stale entries; order still nondeterministic |
| Per-pair slots | Direct lookup | Needs stable pair records from the broad phase |
| 4 points per normal | Small, stable, cheap to solve | Too few for meshes and SDF contacts with many normals |
| Fixed buffers | Graph-capturable, no allocation in the step | Overflow drops contacts or is undefined |

Open problems:

- **Sliding and rolling.** Proximity matching loses history above a few cm/s at default thresholds (see the worked example), and feature IDs do not exist for spheres, capsules and SDFs. A match predicted from the bodies' velocities, comparing against where the old point would be now, is an obvious fix that this run did not find documented in a GPU engine.
- **Double claims.** Nearest-old-point matching can give two new points the same old force; engines do not document how they resolve this.
- **Mesh and SDF contacts.** Newton keys mesh contacts by triangle or edge index, which changes as a body slides across a tessellated surface; hydroelastic contacts are not yet in deterministic order at all.
- **Differentiability.** Warm starts and caches make each step depend on the last through discrete matching decisions; Beker et al. avoid buffers for that reason ([arXiv](https://arxiv.org/html/2604.17538)).
- **Buffer sizing.** Every engine asks the user to size buffers by trial; PhysX reports the needed size after a run and MJWarp has `--measure_alloc`. Growth inside a captured [[CUDA Graphs|CUDA graph]] needs a memory pool; Newton's `SolverVBD` raises an error advising you to pre-size before capture otherwise.
- **Persistence and coloring together.** Box2D keeps both contact state and graph colors across steps; AVBD recolors every step. Reusing the matched contact list to repair colors only near new and broken contacts ([[Incremental Recoloring for Changing Scatter Patterns]]) would tie the two together; Newton's new/broken index lists are exactly that input.

## ***Resources***
---
*Catto and Gregorius explain manifolds and IDs; the Box2D, Bullet and Jolt sources show the CPU designs; the Newton, PhysX and MuJoCo Warp docs show what GPU engines ship.*

- [Catto, Contact Manifolds (GDC 2007)](https://box2d.org/files/ErinCatto_ContactManifolds_GDC2007.pdf): clipping, contact IDs, warm starting.
- [Catto, Fast and Simple Physics using Sequential Impulses (GDC 2006)](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf): accumulated impulses.
- [Gregorius, Robust Contact Creation for Physics Simulations (GDC 2015)](https://media.steampowered.com/apps/valve/2015/DirkGregorius_Contacts.pdf): one-shot vs incremental, reduction, caching.
- [Box2D v3 manifold.h](https://box2d.org/documentation_v3/manifold_8h_source.html), [manifold.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/manifold.c) and [contact.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact.c): IDs and matching in code.
- [Box3D collision docs](https://box2d.org/documentation3d/md_collision.html) and [SIMD for Collision (2026)](https://box2d.org/posts/2026/07/simd-for-collision/).
- [Bullet btPersistentManifold](https://www.staff.city.ac.uk/~andrey/INM377/bullet-2.82-html/html/btPersistentManifold_8cpp_source.html) and [Bullet3 OpenCL b3ContactCache](https://grok.dragonflybsd.org/xref/dports/devel/py-bullet3/bullet3-3.21/src/Bullet3OpenCL/NarrowphaseCollision/b3ContactCache.h): the 4-point proximity cache.
- [Jolt PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html): preservation and body-pair cache thresholds.
- [Newton collisions guide 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html), [CollisionPipeline 1.2.1](https://newton-physics.github.io/newton/1.2.1/api/_generated/newton.CollisionPipeline.html), [Contacts](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.Contacts.html) and [SolverVBD 1.2](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html): matching, sticky contacts, buffers, VBD history.
- [PhysX GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html), [advanced collision (PCM)](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html) and [PxGpuDynamicsMemoryConfig](https://nvidia-omniverse.github.io/PhysX/physx/latest/_api_build/structPxGpuDynamicsMemoryConfig.html).
- [MuJoCo Warp docs](https://mujoco.readthedocs.io/en/stable/mjwarp/): fixed buffers and overflow.
- [Genesis collision, contacts and forces](https://genesis-world.readthedocs.io/en/v0.4.3/_sources/user_guide/advanced_topics/collision_contacts_forces.md.txt): perturbation multi-contact, 5 per pair.
- [Giles, Diaz & Yuksel, AVBD (SIGGRAPH 2025)](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf) and [three-avbd](https://github.com/sbobyn/three-avbd/wiki): persisted $\lambda$, $k$ and a GPU hash table.
- [Wang, Servin & Berglund, Warm starting PGS for granular matter (2015)](https://arxiv.org/abs/1509.04042): measured 2 to 5x.
- [Beker et al., Differentiable and vectorizable contact manifolds (2026)](https://arxiv.org/html/2604.17538): the case against buffers.

## ***Related Notes***
---
*The AVBD and colored Gauss-Seidel notes are the solvers that consume persisted state; the sorting, atomics and determinism notes are the GPU machinery that matching is built from.*

- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD, which warm-starts $\lambda$ and $k$ from matched contacts.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The sweep whose iteration count warm starting cuts.
- [[Sorting and Hashing on GPUs]] — Radix sort and hash tables behind matching.
- [[Segmented Reductions and Sorts on GPUs]] — Per-pair and per-bin reduction of contact points.
- [[Parallel Reduction and Scan]] — Building per-body contact lists.
- [[CUDA Memory Model and Atomics]] — Atomic append, and resolving double claims.
- [[Deterministic and Batch-Invariant Kernels]] — Canonical contact order.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Order-independent force accumulation.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Using new and broken contacts to repair colors.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Coloring the contact graph each step.
- [[CUDA Graphs]] — Capturing a step with fixed buffers.
- [[Memory Coalescing]] — Why sorted contact arrays read efficiently.
- [[Roofline Model and Arithmetic Intensity]] — Why persistence costs bandwidth, not FLOPs.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: broad and narrow phase for deformables.
- [[Speculative Contacts and Contact Margins on GPUs]] — Points with positive separation, margins, and how they interact with matching.
- [[Patch Friction and Friction Anchors]] — Planned: friction per manifold instead of per point.
- [[Velocity-Predicted Contact Matching for Sliding Contacts]] — Planned: matching against where the old point would be now.
- [[Sweep and Prune Broad Phases on GPUs]] — The broad phase that hands pairs to the narrow phase, and PhysX's incremental GPU SAP with found and lost pairs.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — How PhysX's GPU broad phase produces found and lost pairs, and the sorted-key diff alternative.
- [[Approximate Contact Search on GPUs]] — Carrying contacts from step to step for cloth.
- [[Contact Filtering on GPUs]] — Which pairs never get a manifold.
- [[Changing Contact Filters While a Simulation Runs]] — When a filter reset throws the stored contact history away.
- [[Contact Matrix Assembly on GPUs]] — Persistence used for matrix slots instead of warm starts.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — What a lookup per contact costs next to a full sort.
