---
tags:
  - gpu-programming
  - libraries
  - collision-detection
  - broad-phase
  - bvh
  - physics-simulation
  - robotics
aliases:
  - Collision Filtering
  - Collision Groups and Masks
  - Exclusion Lists
  - Collision Filter Pairs
  - Contact Masks
status: complete
sources:
  - https://newton-physics.github.io/newton/latest/concepts/collisions.html
  - https://newton-physics.github.io/newton/latest/solvers/mujoco.html
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_common.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_nxn.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md
  - https://github.com/newton-physics/newton/issues/4217
  - https://github.com/newton-physics/newton/issues/4228
  - https://github.com/isaac-sim/IsaacLab/pull/7505
  - https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/io.html
  - https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/classPxActor.html
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/lowlevelaabb/include/BpFiltering.h
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp
  - https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md
  - https://arxiv.org/pdf/2611.39802
  - https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html
  - https://nvidia.github.io/warp/v1.20/language_reference/_generated/warp.bvh_get_group_root.html
  - https://raw.githubusercontent.com/erincatto/box2d/main/src/dynamic_tree.c
  - https://jrouwe.github.io/JoltPhysics/class_object_layer_pair_filter_mask.html
  - https://cs.utexas.edu/~dsb/cs386d/Readings/QueryProcessing/PredicateMigration.pdf
  - https://forums.developer.nvidia.com/t/is-it-possible-to-choose-some-triangles-in-a-bvh-to-test-the-intesection-while-ignore-other-triangles/236565
  - https://arxiv.org/html/2602.19873v1
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Kinds of Rule|Four Kinds of Rule]]
    - [[#Five Places to Apply a Rule|Five Places to Apply a Rule]]
    - [[#Which Test Goes First|Which Test Goes First]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Group Rules and Bit Masks|Group Rules and Bit Masks]]
    - [[#When Masks Run Out of Bits|When Masks Run Out of Bits]]
    - [[#Exclusion Lists|Exclusion Lists]]
    - [[#Filters Inside the Tree|Filters Inside the Tree]]
    - [[#A Small Test of Tree Filters|A Small Test of Tree Filters]]
    - [[#Four Engines Side by Side|Four Engines Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most pairs that are close together in a simulation are not supposed to collide. Contact filtering is how the engine says so, and on a GPU both the storage of the rule and the moment it is applied decide what it costs.*

- **Rules come in four shapes.** Identity (same body, same world), group numbers or bit masks, a table over groups, and explicit lists of excluded pairs. The first three are a few loads per pair. The last can grow with the square of the shape count.
- **Earlier is cheaper.** A rule can be applied when the model is built, in the sort key, inside the tree, on each candidate pair, or on the CPU after the broad phase. PhysX uses three of these and calls its last stage, the CPU callback, "the slowest" ([docs](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html)).
- **Order depends on the broad phase.** Run first the test that rejects most per unit of cost. That is why PhysX tests world ids before boxes, while Newton's sweep tests boxes before its same-body rule and exclusion list.
- **Exclusion lists are the usual memory problem.** One Newton scene asked for 92.2 GiB to list pairs of shapes on the same body ([issue 4217](https://github.com/newton-physics/newton/issues/4217)). A one-line "same body?" test replaced that list.
- **Tree nodes can carry the rule.** If all primitives under a node share a group, one lookup rejects the subtree. In this note's count test that saves 6% to 33% of node visits when groups are separate in space, and nothing when 256 worlds sit on top of each other. There, giving each world its own root cut visits from 465 to 11 per query.
- **32 mask bits cannot express every rule set.** Turning a list of allowed pairs into masks is a biclique-cover problem, which is NP-hard. Newton solves it exactly for up to 33 shapes. If larger scenes do not fit, its last fallback is an approximation that "may allow extra contacts" ([docs](https://newton-physics.github.io/newton/latest/solvers/mujoco.html); [[Biclique Covers and Bit-Mask Compilation]]).

## ***The Problem***
---
*A broad phase finds pairs that are near each other. Being near is not the same as being allowed to touch, and in robot scenes the two differ for almost every pair.*

Three situations produce nearby pairs that must not collide:

- **Neighboring robot links.** A forearm and an upper arm overlap at the elbow on purpose. A contact there would fight the joint.
- **Compound bodies.** One link is often built from dozens of convex pieces that overlap each other and never move apart.
- **Stacked worlds.** Reinforcement learning runs thousands of copies of a scene, often at the same coordinates.

The last one is extreme. Take 4,096 worlds, each with 50 shapes and 100 overlapping pairs. If the worlds are exact copies in the same place, any two worlds also overlap each other: every shape meets its own copy (50 pairs), and each of the 100 pairs appears twice more across the two worlds. That is 250 false pairs per pair of worlds:

$$\binom{4096}{2} \times 250 = 8{,}386{,}560 \times 250 \approx 2.1 \times 10^{9} \quad \text{against} \quad 4096 \times 100 = 409{,}600 \text{ wanted pairs}$$

In plain words: 5,000 useless overlaps for each useful one. An engine that finds them all and filters afterwards has already lost.

**Why this is a GPU topic.** On a CPU, a user callback can decide pair by pair. On a GPU, a rule has to be data that a kernel can read in a few loads, without branching into user code, and small enough to exist once per model and not once per world.

## ***Foundations***
---
*Three ideas carry the rest of the note: what kinds of rule exist, where in the pipeline each can run, and how to order two tests on the same pair.*

### Four Kinds of Rule

| Rule | Example | Data per shape | Can express |
|---|---|---|---|
| **Identity** | Same body, same world, both static | One integer each | "Never inside this set" |
| **Group number or mask** | Collision group 3; category and mask bits | One or two integers | Simple class rules |
| **Table over groups** | "Garment may touch body: yes" | One group id, plus a $G \times G$ table | Any symmetric rule between groups |
| **Excluded pairs** | "Not shape 17 with shape 21" | None; the list is separate | Anything, at a cost |

The kinds get more expressive and more expensive going down. Good engines use the highest row that fits and keep the last one for true exceptions.

### Five Places to Apply a Rule

```mermaid
flowchart TD
    A["Stage 1: Model build<br/>list only allowed pairs"] --> B["Stage 2: Sort key or box coordinates<br/>keep worlds apart"]
    B --> C["Stage 3: Tree nodes<br/>reject whole subtrees"]
    C --> D["Stage 4: Candidate pair<br/>test in the broad-phase kernel"]
    D --> E["Stage 5: After the broad phase<br/>host code, user callback"]
```

- **Early** stages remove work before it happens, but the rule must be known early and stay fixed.
- **Late** stages can use anything, including user code. By then the pair has been found, stored and perhaps copied to the host.

### Which Test Goes First

Say a candidate pair faces two tests, a filter and a box overlap. Both must pass. Databases solved this ordering problem long ago: apply predicates in ascending order of

$$\text{rank} = \frac{\text{selectivity} - 1}{\text{cost per item}}$$

where selectivity is the share of items that pass ([Hellerstein and Stonebraker, 1993](https://cs.utexas.edu/~dsb/cs386d/Readings/QueryProcessing/PredicateMigration.pdf), Lemma 1). In plain words: run first the test that rejects the most per unit of cost.

**Worked example (this note's numbers).** Give the box test cost 1.

| Scene | Filter rejects, cost | Box rejects | Filter first | Box first |
|---|---|---|---|---|
| Stacked worlds, group check | 99.98%, cost 1 | 50% | $1 + 0.0002 = 1.00$ | $1 + 0.5 = 1.50$ |
| One world, list lookup | 10%, cost 3 | 95% | $3 + 0.9 = 3.90$ | $1 + 0.05 \times 3 = 1.15$ |

**On a GPU the gain shrinks.** A warp runs the second test if any of its 32 lanes needs it. If a share $s$ of lanes passes the first test independently, the warp pays for the second with probability

$$1 - (1 - s)^{32}$$

At $s = 5\%$ that is 81%, not 5%. Only a very selective first test (at $s = 0.02\%$ it is 0.6%) skips the second one for whole warps. Otherwise the kernel has to compact survivors before an expensive test ([[Warp Divergence and Warp-Level Primitives]]).

## ***How We Got Here***
---
*Filters began as small integers and callbacks in CPU engines. GPU pipelines turned the callbacks into data, and batched robot training made the world index the most important filter of all.*

- **Masks and layers.** Box-style category and mask bits became the common interface. Jolt's version reads: "Two layers can collide if Object1.Group & Object2.Mask is non-zero and Object2.Group & Object1.Mask is non-zero" ([docs](https://jrouwe.github.io/JoltPhysics/class_object_layer_pair_filter_mask.html)).
- **Shaders with GPUs in mind.** PhysX replaced free-form callbacks by a filter shader, a pure function of small data blocks. Its guide explains: "In theory such a shader can run on the GPU and thus it should not reference any memory other than arguments of the function" ([docs](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html)). In the open source the call still sits in host C++ ([ScFiltering.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp)).
- **World ids.** PhysX 5.5 documents an environment id per actor, "an extra built-in filter group for the GPU broadphase" ([PxActor](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/classPxActor.html)). Its source says these ids are "for RL-specific scenarios, and only used in the GPU BP" ([broadphase.cu](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu)).
- **2026, lists replaced by rules.** Newton 1.4 (July 2026) moved filtering of static and kinematic pairs into the broad phase as an option and cut the time and memory of large replicated filter lists ([changelog](https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md)). Same-body filtering followed.
- **2026, one root per world.** A batched contact solver for robot rollouts gives each environment its own tree root, so "no candidate pair can therefore span two environments" ([Luo et al.](https://arxiv.org/pdf/2611.39802)).

## ***How It Works***
---
*Start with the cheapest rule, the group test. Then see where masks fail, how exclusion lists are stored and searched, and what happens when the rule moves into the tree.*

### Group Rules and Bit Masks

**Newton's signed groups** need one integer per shape ([docs](https://newton-physics.github.io/newton/latest/concepts/collisions.html)):

```cuda
__device__ bool groupsCollide(int a, int b) {
  if (a == 0 || b == 0) return false;   // group 0: collisions off
  if (a > 0 && b > 0) return a == b;    // positive: only with its own kind...
  return a != b;                        // ...or with any negative group
}
```

- **Zero** switches a shape off.
- **Two positive groups** collide only if they are equal. This is "robot 1 with itself, not with robot 2".
- **A negative group** collides with everything except itself. This is "debris that ignores other debris".

A separate world index is tested first. Shapes of different worlds never collide, unless one has world $-1$, which means shared by all, like a ground plane.

**MuJoCo's masks** use two 32-bit integers per geom. A pair passes if `(contype1 & conaffinity2) | (contype2 & conaffinity1)` is nonzero ([io.py, 3.11](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/io.html)). Note the **or**: one direction is enough. Jolt uses **and**: both sides must agree. So does the PhysX guide's sample shader, for its contact callback. The same numbers mean different things in different engines.

### When Masks Run Out of Bits

What can 32 bits express? Look at one bit. All shapes with it in `contype` collide with all shapes that have it in `conaffinity`. That is a complete two-sided block of pairs, called a **biclique**. So a set of masks can describe an allowed-pair graph only if at most 32 bicliques cover exactly its edges.

**A good case: $n$ groups that all collide with each other but not with themselves.** Number the groups in binary. Put the number in `contype` and its complement in `conaffinity`. Two different numbers differ in some bit, so that bit fires. Two equal numbers never do. This takes $\lceil \log_2 n \rceil$ bits, so 1,024 groups need 10 bits. (Newton's compiler lists the same code among its candidates. This note checked it for all pairs with 5, 8, 100 and 1,024 groups.)

**A bad case: irregular exceptions.** This note's greedy search on random graphs, where each pair is allowed with probability one half, used 12 bits for 20 shapes, 23 bits for 34 and 48 bits for 60. A 60-link chain where only neighbors are excluded needed just 7. These are upper bounds from a heuristic (the true minimum for that chain is at most 6). They show the pattern: structure is cheap and exceptions are not. [[Biclique Covers and Bit-Mask Compilation]] has the theory, a direct code for chains, and counts for real robots: 5 bits for a humanoid.

**What Newton does.** Its MuJoCo solver has to translate groups and exclusions into masks. The [source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py) names this a biclique-cover problem and notes that the minimum is NP-hard to find. It runs a greedy cover from safe building blocks:

- One star per shape always works, which needs at most $n - 1$ bits. That is why up to 33 shapes are guaranteed.
- Above 256 shapes or 1,024 excluded pairs the search is skipped.
- If the search is skipped or does not fit, the solver first tries masks for the groups alone and leaves the excluded pairs to body-wide excludes. That is exact when every excluded pair is covered by one.
- Only if that fails too does it use "the established legacy graph-color approximation, which may allow extra contacts" ([docs](https://newton-physics.github.io/newton/latest/solvers/mujoco.html)).

The safe way out is to let Newton's own collision pipeline produce the contacts (`use_mujoco_contacts=False`), which applies groups and pairs directly.

### Exclusion Lists

**Cost of storage.** For $n$ shapes on one body, "not with each other" written as pairs is $n(n-1)/2$ entries. Copy that for $W$ worlds and it multiplies again:

| Shapes per world | Pairs per world | × 4,096 worlds | As 8-byte pairs | One shared template |
|---|---|---|---|---|
| 28 | 378 | 1,548,288 | 12.4 MB | 3 KB |
| 50 | 1,225 | 5,017,600 | 40 MB | 9.8 KB |
| 1,739 | 1,511,191 | 6,189,838,336 | 49.5 GB | 12 MB |

The first and last rows are the control and the failing case of [Newton issue 4217](https://github.com/newton-physics/newton/issues/4217); a temporary array with 16 bytes per pair is what asked for 92.2 GiB. The size columns are this note's arithmetic.

**Cost of lookup.** Newton keeps the pairs sorted and searches them:

| Method | Loads per lookup, 28-shape case | Notes |
|---|---|---|
| Binary search over all pairs | about 21 | $\log_2 1{,}548{,}288 = 20.6$ |
| Offsets per first shape, then search | 2 + up to 5 | A shape has at most 27 entries |
| Bit matrix over local ids | 1, plus the ids | 28 × 4 B = 112 bytes for all worlds |

Newton has both of the first two: `is_pair_excluded` is a plain binary search, and `exclusion_range` narrows it with an offset array ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_common.py)). The third is this note's sketch, for worlds that are copies of one template:

```cuda
__device__ bool excluded(int a, int b, const int* world, const int* firstShape,
                         const unsigned* bits, int words) {
  if (world[a] != world[b]) return false;        // the world test handles this pair
  int la = a - firstShape[world[a]];             // index inside the template
  int lb = b - firstShape[world[b]];
  return (bits[la * words + (lb >> 5)] >> (lb & 31)) & 1u;
}
```

- **`la`, `lb`** turn global shape numbers into template numbers, so one small table serves every world.
- **`bits`** holds one row per shape and one bit per partner. `lb >> 5` picks the word and `lb & 31` the bit.
- **Limit:** the matrix takes $n^2/8$ bytes. That is 125 KB at 1,000 shapes, still fine, and 12.5 MB at 10,000.

Molecular dynamics uses a similar layout: GROMACS stores exclusion bit masks beside its lists of atom clusters ([neighbor-list paper](https://arxiv.org/html/2602.19873v1)).

The function gave the same answers as a set lookup on 5 million pairs, compiled as C++ on the CPU. It was not run on a GPU.

**Better than a faster list: no list.** "Same body" needs one comparison of two body ids. Newton's maintainers proposed exactly this, because the list was "growing the size of the filter pair list quadratically in the number of colliders attached to any one body" ([issue 4228](https://github.com/newton-physics/newton/issues/4228)). The current docs say that built-in broad phases reject same-body and static-static pairs themselves and that these are no longer stored.

**Precomputing the allowed pairs instead.** With few shapes, list what may collide and test only that. MuJoCo Warp does this once per model: it walks all geom pairs, drops same-body, parent-child, excluded and mask-rejected ones, and keeps the rest in `nxn_geom_pair_filtered` ([io.py](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/io.html)). All worlds share the list, and the all-pairs kernel then has no filter test left.

### Filters Inside the Tree

A tree walk can stop at a node if nothing below it may touch the query. Three ways to know that:

| Node stores | Combine children by | Rejects when |
|---|---|---|
| **Uniform id** | Same id, or $-1$ if they differ | The one id below is not allowed |
| **Group mask** | Bitwise OR | No group below is allowed |
| **Id range** (tree sorted by group) | Min and max | My group is outside the range |

libuipc uses the first. Each node has a body id `bid` and a contact id `cid`, and refit applies `left.cid == right.cid ? left.cid : invalid` ([BVH source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl)). A combined version:

```cuda
struct NodeInfo { int body, contact; unsigned below; };   // -1: mixed; below: OR of group bits

__device__ bool mayContain(const NodeInfo& n, int qBody, int qContact, unsigned qMask,
                           const unsigned char* table, int C, const unsigned char* selfOk) {
  if ((qMask & n.below) == 0) return false;                       // no allowed group below
  if (n.body >= 0 && n.body == qBody && !selfOk[qBody]) return false;     // my own body
  if (n.contact >= 0 && !table[qContact * C + n.contact]) return false;   // one group, not allowed
  return true;                                                    // go down
}
```

- **Line 1** is one AND on a register. With more than 32 groups, use bit `group & 31`. Several groups then share a bit, so the test may pass wrongly but never reject wrongly.
- **Line 2** handles "a body never touches itself". An OR mask cannot express that, because all other bodies are allowed.
- **Line 3** reads the contact table once. It only works where the subtree is uniform.
- **The leaf still needs the full test.** libuipc's header says why: when an internal node "has bid/cid == -1 (spans multiple bodies/contacts) NodePred cannot cull it" ([header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h)).

Line 1 is this note's addition. Lines 2 and 3 follow libuipc's node predicate ([filter source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)). In 2 million random cases on the CPU it never rejected a subtree that held an allowed leaf.

**The opposite choice.** Box2D keeps category bits out of its tree nodes, next to the leaf data, because "it is faster than having category bits in the nodes because of the cache line friendly node size" ([source](https://raw.githubusercontent.com/erincatto/box2d/main/src/dynamic_tree.c)). Extra fields in a node are paid for on every visit, including the ones where they reject nothing.

**Splitting the tree by group.** Put the group number above the Morton code in the sort key. Each group then fills one contiguous stretch of leaves, with one subtree on top. If a query knows its stretch it can start there:

- **Newton's tree broad phase** sorts leaves "by world first, so each world owns a contiguous run of leaf slots" and skips subtrees outside the query's run ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py)).
- **NVIDIA Warp** takes a `groups` array when building a [Bvh](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html), and `bvh_get_group_root` returns where to start. One trap: for a group that does not exist it returns $-1$, which means the global root, so the query silently searches everything ([docs](https://nvidia.github.io/warp/v1.20/language_reference/_generated/warp.bvh_get_group_root.html)).
- **PhysX** has no tree here but does the same to its sweep: it can write environment-id bits into the top bits of the integer box coordinates, so different worlds land in different places ([[Incremental GPU Broad Phases with Found and Lost Pairs]]).

### A Small Test of Tree Filters

No engine publishes counts for these choices, so this note measured node visits with a CPU model: a binary Morton tree, self-join with the order rule from [[Vertex Covers and Symmetric Self-Collision Queries]], one box per primitive. All variants of a scene returned the same pairs. Numbers are average node visits per query.

| Scene | Filter at leaf only | Uniform id in nodes | OR mask in nodes | Group in sort key, uniform id |
|---|---|---|---|---|
| Garment on body, body ignores itself (90,000 boxes) | 67.1 | 61.1 | 61.1 | **59.5** |
| Body and 3 cloth layers, only neighbors touch (100,000) | 85.6 | 80.2 | 76.5 | **56.7** |
| 400 compound bodies of 100 shapes, no same-body (40,000) | 41.0 | **27.4** | 41.0 | 140.4 |
| 16 groups mixed in space, half of them passive (60,000) | 58.6 | 58.5 | **57.3** | 210.3 |
| 16 groups mixed in space, own group only (60,000) | 58.4 | 58.1 | 41.6 | **39.3** |

And worlds of 50 shapes stacked in the same place, own world only:

| Worlds | Leaf only | Uniform id | OR mask (32 bits) | Sort key + uniform id | Sort key + range | Own root |
|---|---|---|---|---|---|---|
| 16 | 47 | 47 | 27 | 28 | 17 | **11** |
| 64 | 134 | 134 | 43 | 77 | 20 | **11** |
| 256 | 465 | 465 | 106 | 270 | 23 | **11** |
| 1,024 | 1,765 | 1,765 | 340 | 1,039 | 26 | **11** |

What it shows:

- **Uniform ids need separation in space.** They help for compound bodies, a little for layered cloth, and not at all for stacked worlds, where almost every subtree above the leaves is mixed.
- **Masks help when groups mix and few are allowed.** With 1,024 worlds sharing 32 bits, each bit stands for 32 worlds, so visits still grow with the number of worlds.
- **Sorting by group is a bet.** It pays when a query may touch few groups. When it may touch many, it walks one overlapping subtree per group, and visits grew by 3.4 to 3.6 times.
- **Never sort by group and forget the filter.** In the 256-world scene, a group-sorted tree with only a leaf test took 2,504 visits, five times more than the plain Morton tree.
- **For worlds, start at the right root.** The cost stays flat however many worlds there are.

These are counts of work, not GPU times. The model ignores the node's extra bytes, which is Box2D's argument, and the scenes are synthetic.

### Four Engines Side by Side

| | PhysX (GPU) | MuJoCo Warp | Newton | libuipc |
|---|---|---|---|---|
| **World rule** | Environment id, also in box bits | Separate arrays per world | World index, runs in the tree | Subscene ids and masks |
| **Group rule** | Filter group: equal means no pair | `contype` / `conaffinity`, build time | Signed groups | Contact table, per element pair |
| **Exceptions** | Filter shader, joints, articulation flags | `<exclude>`, `<pair>` | Sorted pair list | Row with `enable=False` |
| **Where** | Sweep kernel, then host | Model build; table lookup in the sweep | Broad-phase kernel | Tree nodes, then leaf |
| **Can change while running** | Shape filter data; killed pairs need a reset | No documented way; pair table by hand | Groups in sweep and tree modes; excluded pairs need a new model | No documented way |

**PhysX.** The GPU kernel compares filter groups and environment ids before the boxes ([broadphase.cu](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu)). Static shapes share group 0, and each dynamic rigid body gets its own number, so one integer covers both "static against static" and "same body" ([BpFiltering.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/lowlevelaabb/include/BpFiltering.h)). New pairs then go to the host, which checks kinematic pairs, joints and articulation links before it calls the filter shader ("reasonably fast and flexible") and, only if the shader asks, the user's callback ([ScFiltering.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp)). This runs only when boxes start to overlap, not every step, which is what makes host code affordable. For a ragdoll or robot that never touches itself, the guide advises an aggregate with self-collision off: "much more efficient than using the scene filtering mechanism, as it bypasses all internal filtering logic" ([docs](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html)).

**MuJoCo Warp.** The static result is stored per geom pair: $-2$ for excluded, $-1$ for allowed, or the number of an explicit pair. The sweep reads this triangular table before its box tests ([collision_driver.py](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html)). At 8 bytes per pair (this note's arithmetic for two 4-byte ids) that is 4 MB for 1,000 geoms and 400 MB for 10,000, once per model. The count of surviving pairs also picks the broad phase: under 250,000 it stays with all pairs ([[Sweep and Prune Broad Phases on GPUs]]).

**Newton** shows the ordering rule at work. Its kernels run the same tests in different orders:

| Kernel | Order after the world and group test |
|---|---|
| [All pairs](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_nxn.py) | Same body, both immovable, box, excluded list |
| [Sweep](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py) | Box, same body, both immovable, excluded list |
| Tree | Same body, both immovable, excluded list, box |

The sweep's comment gives the reason: "Most sweep intervals separate on another axis. Tree candidates already overlap, so they keep the cheaper filters first." The binary search comes last in both box-based kernels.

**libuipc.** Contact and subscene masks are checked per primitive, with vertex-sharing and self-collision tests, before any distance is computed. Pairs kept from an earlier step skip these checks, since they "depend only on ids and the tabular" ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)). The table does more than reject: it also decides which side has to search at all ([[Vertex Covers and Symmetric Self-Collision Queries]]).

## ***Where It Is Now***
---
*As of December 2026, filters are moving from lists to rules and from candidate tests to tree roots. World isolation is the best served case; irregular exceptions are the worst.*

- **Newton** (docs 1.10.0.dev0, read Dec 26, 2026). The default broad phase tests a precomputed list of allowed pairs. Setup warns when the list tops 100 million pairs and the busiest world has at least 20,000 of them ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_nxn.py)). The tree broad phase is marked experimental.
- **Filter lists still cause trouble downstream.** An Isaac Lab fix (open when last cached, Sept 27, 2026) removes filter pairs from a model that is only drawn. The review found that clearing the filters alone made things worse: every pair became allowed, and 1,024 worlds of 48 shapes produced 1,155,072 contact pairs. Setting the collision group to 0 as well gave none ([PR 7505](https://github.com/isaac-sim/IsaacLab/pull/7505)).
- **MuJoCo Warp 3.11** filters at model build and keeps the per-pair table for its sweeps.
- **PhysX** has world filtering on the GPU and user filtering on the CPU. Environment ids are "not available for CPU broadphases" and "cannot change while the actor is in the scene" ([PxActor, 5.5.1](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/classPxActor.html)).
- **Ray-tracing cores** offer 8 mask bits per instance, tested against the ray's mask. They cannot act as a counter for 256 groups. Rejecting single triangles needs an any-hit program, which interrupts hardware traversal for each triangle hit. A separate structure per group is the fastest option ([NVIDIA forum](https://forums.developer.nvidia.com/t/is-it-possible-to-choose-some-triangles-in-a-bvh-to-test-the-intesection-while-ignore-other-triangles/236565); [[Ray-Tracing-Core Collision Detection]]).

**The mask fallback has bug reports.** Three Newton issue titles name the cases: filter pairs between static shapes and bodies are dropped when the mask compiler falls back to coloring ([5326](https://github.com/newton-physics/newton/issues/5326)), USD collision groups expand into so many shape pairs that larger models lose their filtering ([5415](https://github.com/newton-physics/newton/issues/5415)), and shapes in different positive groups may collide ([5530](https://github.com/newton-physics/newton/issues/5530)). All three concern MuJoCo's own contacts.

**Not confirmed here.** Only the titles of those three issues were read, from search results on Dec 26, 2026. Their pages, their current state and pull requests 5531 and 5840 hit a fetch limit in two runs. The release that first shipped Newton's same-body test was not found. Several source files were read as cached copies from September to November 2026, so details may have moved since.

## ***Trade-offs & Open Problems***
---
*Use identity rules where you can, groups where you must and lists for exceptions. Then check that filters remove work and not only results.*

| Choice | Good for | Watch out for |
|---|---|---|
| Identity test | Same body, same world, static pairs | Only covers "never inside this set" |
| Signed groups | A few classes of object | Cannot say "3 with 5 but not with 7" |
| 32-bit masks | Regular rules, fast node tests | Bit budget; engines differ on *and* / *or* |
| Contact table | Any rule between groups | Size $G^2$; one load per test |
| Excluded pairs | True exceptions | Quadratic growth, copies per world |
| Allowed pairs | Under about a hundred shapes per world | Quadratic; all are tested every step |
| Own root per world | Batched training | Shared shapes need a second query |

**A checklist.**

1. Give each compound link one body, and let the same-body rule work.
2. Switch off self-collision for a whole robot before you list its link pairs.
3. Put worlds in the world index, never in collision groups.
4. Give things that never move or never touch themselves their own group. This also shrinks the set that has to search.
5. When you remove a filter, count the pairs before and after. An empty filter list means everything may collide.

**Open problems.**

- **No timings.** This note found no published GPU measurement of filter placement in any of the four engines. The counts above are a first guess.
- **Filters that change.** Picking up an object often means switching off contact between hand and object. Switching it on again is the harder half, because stale nodes and pair lists hide the pair ([[Changing Contact Filters While a Simulation Runs]]).
- **Different rules per world.** MuJoCo Warp's pair list belongs to the model. Newton's MuJoCo solver raises an error when worlds disagree on groups or exclusions and native contacts are used ([docs](https://newton-physics.github.io/newton/latest/solvers/mujoco.html)). Randomizing geometry in training pushes against this.
- **Hiding real problems.** A filter that removes a jittering contact also removes the evidence that two parts overlap. Filtered pairs deserve an occasional check with filters off.
- **Mask compilation.** Two robot models with 36 and 38 shapes each fit in 5 bits with better candidate blocks ([[Biclique Covers and Bit-Mask Compilation]]). A larger survey of real models is missing.

## ***Resources***
---
*Newton's docs are the best introduction, its mask compiler the most surprising read, and the PhysX guide the clearest account of filtering in stages.*

- [Newton, Collisions](https://newton-physics.github.io/newton/latest/concepts/collisions.html): worlds, groups, filter pairs, broad-phase modes.
- Newton source: [shared filter functions](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_common.py), [all pairs](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_nxn.py), [sweep](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py), [tree](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py), [mask compiler](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py).
- Newton issues [4217](https://github.com/newton-physics/newton/issues/4217) (92 GiB of filter pairs) and [4228](https://github.com/newton-physics/newton/issues/4228) (the same-body rule).
- MuJoCo Warp 3.11: [io.py](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/io.html) (pair list), [collision_driver.py](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html) (kernels).
- PhysX: [Rigid Body Collision guide](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html), [GPU kernels](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/gpubroadphase/src/CUDA/broadphase.cu), [host filtering](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp).
- libuipc: [contact settings](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact), [filter source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu), [backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md).
- [Hellerstein and Stonebraker, Predicate Migration](https://cs.utexas.edu/~dsb/cs386d/Readings/QueryProcessing/PredicateMigration.pdf): why the order of tests has a formula.
- [Luo et al., Sharing Structure, Not Decisions](https://arxiv.org/pdf/2611.39802): one tree root per environment.

## ***Related Notes***
---
*Filtering touches every broad phase, so these notes cover the machinery that the rules plug into.*

- [[Changing Contact Filters While a Simulation Runs]] — What breaks when a rule changes, and how to repair it.
- [[Biclique Covers and Bit-Mask Compilation]] — How a list of allowed pairs becomes 32-bit masks, and when it cannot.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Using the contact table to decide who searches.
- [[Sweep and Prune Broad Phases on GPUs]] — The sweeps that produce the candidates filtered here.
- [[Per-World Sweep Directions for Batched Simulators]] — Batched worlds in a sweep.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — PhysX's sweep, environment bits and host events.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — What happens to a pair that passes.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Splitting trees by component for motion, not rules.
- [[Leaf Size for Overlap and Contact Queries]] — Why grouped leaves need uniform rules.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The tree walks that node filters shorten.
- [[Approximate Contact Search on GPUs]] — Slots wasted on pairs that should not count.
- [[Ray-Tracing-Core Collision Detection]] — Visibility masks and any-hit filtering.
- [[Segmented Reductions and Sorts on GPUs]] — World ids in the high bits of a sort key.
- [[Warp Divergence and Warp-Level Primitives]] — Why early exits save less than expected.
