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
  - Runtime Collision Filtering
  - Dynamic Collision Filters
  - Refiltering
  - resetFiltering
status: complete
sources:
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxScene.h
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxFiltering.h
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxShape.h
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxRigidBody.h
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScShapeSimBase.cpp
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp
  - https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScNPhaseCore.cpp
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/classPxActor.html
  - https://newton-physics.github.io/newton/latest/concepts/collisions.html
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/sim/collide.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md
  - https://github.com/newton-physics/newton/pull/4959
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/collision_driver.py
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/types.py
  - https://mujoco.readthedocs.io/en/latest/mjwarp/
  - https://mujoco.readthedocs.io/en/3.11.0/computation/index.html
  - https://mujocolab.github.io/mjlab/main/source/entity/per_world_mesh.html
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl
  - https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact
  - https://raw.githubusercontent.com/erincatto/box2d/main/include/box2d/box2d.h
  - https://raw.githubusercontent.com/erincatto/box2d/main/src/shape.c
  - https://jrouwe.github.io/JoltPhysics/class_body_interface.html
  - https://nvlabs.github.io/curobo/v0.7.6/get_started/2c_world_collision.html
  - https://nvlabs.github.io/curobo/latest/api/curobo.scene.html
  - https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html
  - https://docs.vulkan.org/spec/latest/chapters/accelstructures.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Copies of a Rule|Copies of a Rule]]
    - [[#Stricter Is Easy, Looser Is Hard|Stricter Is Easy, Looser Is Hard]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Rules Stored in Tree Nodes|Rules Stored in Tree Nodes]]
    - [[#Rules Baked into Stored Pairs|Rules Baked into Stored Pairs]]
    - [[#What PhysX Does|What PhysX Does]]
    - [[#What the Batched Simulators Allow|What the Batched Simulators Allow]]
    - [[#One Small Rule per World|One Small Rule per World]]
    - [[#Letting Go Without an Explosion|Letting Go Without an Explosion]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A contact filter says which objects may touch. Changing it mid-run looks like flipping one flag, but the old answer may be copied into tree nodes, pair lists and sort orders. This note is about finding and fixing those copies.*

- **Stricter is easy, looser is hard.** Forbidding a pair leaves some extra work behind, and a last check removes it. Allowing a pair again can fail silently, because an earlier stage already threw the pair away.
- **The failure is large.** In this note's test, 4,096 worlds each released a held object while the tree still carried the old group numbers. The search lost 63,029 of 68,493 contact pairs, 92%.
- **Refitting usually fixes trees for free.** Engines recompute node boxes every step anyway, and the group data can go along. The danger is a tree or pair list that is reused.
- **PhysX has a cheap path and an expensive one.** Changing a shape's filter data asks the rule again for pairs it kept track of. `resetFiltering` takes the shape out of the broad phase and puts it back, and its contacts lose their history.
- **Batched simulators mostly fix rules at build time.** Newton reads group numbers on every launch in three of its four broad phases, but its excluded pairs need a new model. MuJoCo Warp filters geom pairs once, for all worlds together.
- **For grasping, store one ignored pair per world.** It costs 16 bytes, needs no rebuild, and can expire by itself once the two objects have moved apart.

## ***The Problem***
---
*A robot that picks something up often needs contact off, and one that puts it down needs contact on again. The second switch is where simulations go wrong.*

Typical reasons to change a rule in the middle of a run:

- **Grasping by attachment.** A suction cup or simple gripper is modeled by welding the object to the hand. The two overlap a little, and contact would fight the weld.
- **Release.** The weld goes away and contact has to come back.
- **Reset.** In [[Per-World Sweep Directions for Batched Simulators|batched training]], some worlds restart with another object while the others carry on.
- **Phases of a task.** A peg may pass through a guide only after a latch opens.

On a CPU with a callback per pair, this is one `if`. A GPU pipeline avoids that callback by turning the rule into data and applying it early ([[Contact Filtering on GPUs]]). Every early stage then keeps its own copy of the answer.

**What must hold after a change.** Let $A_t$ be the allowed pairs at step $t$ and $O_t$ the pairs whose boxes overlap. The narrow phase has to receive

$$C_t = O_t \cap A_t$$

In plain words: exactly the overlapping pairs that are allowed *now*, not those allowed when some buffer was filled.

## ***Foundations***
---
*Two ideas are enough. Know where copies of the rule live, and know in which direction a stale copy is harmless.*

### Copies of a Rule

| Copy | Example | Goes stale when |
|---|---|---|
| **The rule itself** | Group number per shape, group table | Never: it is the source |
| **Tree nodes** | "All leaves below are in group 3" | A leaf changes group |
| **Sort order** | Leaves sorted by group, one root per group | A leaf changes group |
| **List of allowed pairs** | All pairs that may ever collide | Any rule changes |
| **List of live pairs** | Pairs found in earlier steps and still overlapping | Any rule changes |
| **Search plan** | Which side of a pair searches | The group table changes |

The last row comes from [[Vertex Covers and Symmetric Self-Collision Queries]]: if only cloth looks for contacts, a new body-body rule finds nobody searching.

### Stricter Is Easy, Looser Is Hard

A search tree is allowed to be wrong in one direction. If a node says "maybe" where the truth is "no", the search does extra work and the last check at the leaf rejects the pair. If a node says "no" where the truth is "yes", the pair is gone.

```mermaid
flowchart TD
    A["A rule changes"] --> B{"Which way?"}
    B -->|"allowed to ignored"| C["Search still finds the pair"]
    C --> D["Leaf test rejects it"]
    D --> E["Live pairs: scan the list<br/>and drop the pair"]
    B -->|"ignored to allowed"| F["Search may skip the pair"]
    F --> G["Repair nodes, order<br/>and search plan first"]
    G --> H["Boxes already overlap:<br/>search again for changed shapes"]
```

- **Left branch (grasp).** Nothing is lost. The list of live pairs still needs one pass, or the old contact lives on.
- **Right branch (release).** Two repairs are needed: the search structure, and the pairs that began to overlap while the rule said no.

This is the same argument as for boxes. A box that is too big is safe, and one that is too small is a bug.

## ***How We Got Here***
---
*Older engines treat a filter change as removing an object and adding it again. That is correct and simple, and GPU engines inherited it.*

- **Box2D** says of `b2Shape_SetFilter`: "This is almost as expensive as recreating the shape" ([header](https://raw.githubusercontent.com/erincatto/box2d/main/include/box2d/box2d.h)). It destroys all contacts of the shape. If the category bits changed, it also removes the shape from the tree and inserts it again, since those bits affect how the tree is sorted ([source](https://raw.githubusercontent.com/erincatto/box2d/main/src/shape.c)).
- **PhysX** offers `resetFiltering`, with the warning "This is an expensive operation, don't use it if you don't have to" ([PxScene.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxScene.h)).
- **Jolt** lets the user mark one body so that "the collision cache is invalid for any body pair involving that body until the next physics step" ([docs](https://jrouwe.github.io/JoltPhysics/class_body_interface.html)).
- **Batched simulators** compile the rule once and share it between thousands of worlds. That removed the per-step cost and, for a while, the ability to change it.
- **Motion planners went the other way.** cuRobo keeps an enable flag per obstacle, "used inside the collision kernels". A grasped object can be switched off as an obstacle without new memory, "not breaking any CUDAGraphs already built" ([docs](https://nvlabs.github.io/curobo/v0.7.6/get_started/2c_world_collision.html)). Today's call takes an environment index ([API](https://nvlabs.github.io/curobo/latest/api/curobo.scene.html)).

## ***How It Works***
---
*First the two kinds of stale copy, with a test of each. Then what real engines do, and a small design for the most common case.*

### Rules Stored in Tree Nodes

Say each node holds a 32-bit mask with one bit per group that occurs below it. A query skips the node if none of those groups may touch it.

**The test.** 4,096 worlds of 50 shapes, sorted by world: 16 hand shapes, 4 shapes that form one object, 30 fixtures. A held object gets its own group, which ignores the hand but still touches fixtures. The model is a CPU program with a binary Morton tree and a one-sided search, where each pair is found by its lower-numbered shape. It counts work and is not a GPU timing.

| State of the nodes | Correct pairs | Lost, group mask | Lost, single group id |
|---|---|---|---|
| Free object, fresh tree | 68,493 | 0 | 0 |
| **Grasp**, nodes not updated | 5,241 | 0 | 0 |
| **Release**, nodes not updated | 68,493 | **63,029** | **9,987** |
| Release, nodes refitted or repaired | 68,493 | 0 | 0 |

"Single group id" is the other common layout: a node stores the group if all leaves agree and $-1$ if they differ. It loses less because most nodes above the object's four leaves are already mixed.

The grasp row shows the asymmetry. The old nodes say "object", fixtures may touch objects, and the leaf test knows better. After the release the nodes still say "held". The hand may not touch held things, so it skips the subtree.

**Repair 1: refit.** If boxes are recomputed every step, recompute the ids in the same pass. libuipc's refit takes new body and contact ids along with new boxes and rebuilds the inner ids from the children, with no new tree ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl)). Then the only mistake left is changing a rule *between* the refit and the search.

**Repair 2: raise bits upward.** When the tree is not refitted, for example one over static scenery, add the new bit along the path to the root:

```cuda
__device__ void raiseMask(Node* n, int leaf, unsigned bit) {
  for (int i = leaf; i >= 0; i = n[i].parent)       // the root's parent is -1
    if (atomicOr(&n[i].mask, bit) & bit) break;     // bit was already there: stop
}
```

- **`atomicOr`** sets the bit and returns the old mask, so many threads can raise paths at once.
- **Stopping early is safe** if the tree was correct before: a node that already had the bit has ancestors that have it, or another thread is on its way to them. The search has to run in a later kernel, after all threads are done.
- **The old bit stays.** That is the harmless direction. The next refit cleans it up.

For single ids, write $-1$ upward and stop at the first node that already holds $-1$.

| Repair after 16,384 of 204,800 shapes change group | Node writes | Share of all 409,599 nodes |
|---|---|---|
| Full refit | 409,599 | 100% |
| Raise group bits | 101,961 | 25% |
| Raise "mixed" ids | 34,338 | 8% |

For one changed shape, the path has 21 inner nodes. A multithreaded C++ version of `raiseMask` gave the same masks as a full recompute on 300 random cases. It was not run on a GPU.

**Refit or rebuild?** A group change moves nothing in space, so the tree is as good as before ([[Treelet Restructuring and Partial BVH Repair on GPUs]]). Rebuild only if the group is part of the **sort key**. A leaf then sits in its old group's stretch, and a search that starts at the new group's root never sees it. NVIDIA Warp's `Bvh` takes `groups` in the constructor, while the text for `refit` and `rebuild` names only the box arrays ([docs](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html)). Until the docs say more, build a new one.

### Rules Baked into Stored Pairs

An [[Incremental GPU Broad Phases with Found and Lost Pairs|incremental broad phase]] reports a pair once, when its boxes *start* to overlap. If the filter drops the pair at that moment, nobody asks again.

**The test.** 8,000 drifting boxes, about 6,000 overlapping pairs, 1% of a box size of motion per step. A fifth of the boxes ignore each other until step 30 and may touch afterwards. This is a CPU model with NumPy.

| Steps after the change | Pairs that should exist | Missing if dropped when found |
|---|---|---|
| 0 | 6,064 | 265 |
| 10 | 6,099 | 236 |
| 60 | 5,938 | 142 |
| 200 | 5,475 | 31 |

The error heals only as pairs drift apart. Two objects at rest on each other never do. Three ways out:

| Way | Cost while ignored | Cost at the change |
|---|---|---|
| **Keep a marker** for each ignored pair | One small record per overlapping ignored pair (about 267 here) | Ask the rule again for the marked pairs |
| **Search again** for the changed shapes | None | One query per changed shape |
| **Keep no state** | None | None, but the full search runs every step |

In the tree test, searching again for just the 16,384 object shapes visited 1.08 million nodes. The full search took 9.19 million. It found all 63,252 pairs that the release brought back.

**A list of allowed pairs made at build time** is the strictest case. A pair that was left out cannot return without a new list.

### What PhysX Does

PhysX keeps per-pair objects on the CPU, and the filter's answer decides which kind it makes ([PxFiltering.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxFiltering.h)):

| Answer | What is stored | How it can come back |
|---|---|---|
| **Accept** | A contact pair | Already there |
| **Suppress** (`eSUPPRESS`) | A marker | New filter data on one of the shapes |
| **Kill** (`eKILL`) | Nothing | Boxes separate and meet again, or `resetFiltering` |

**The cheap path.** `setSimulationFilterData` marks the shape's filterable pairs as dirty ([ScShapeSimBase.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScShapeSimBase.cpp)). Dirty pairs go through a list once per step. The rule runs again, and a pair whose kind changed is converted: the old object is released and a new one made ([ScFiltering.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScFiltering.cpp), [ScNPhaseCore.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScNPhaseCore.cpp)). The work grows with the pairs of that shape. If a suppressed pair becomes active, the actor is woken ([PxShape.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxShape.h)).

**The expensive path.** `resetFiltering` reaches killed pairs too. In the source, each shape is taken out of the broad phase, unregistered from the GPU shape store and the narrow phase, given a new element id, and registered again. The header lists what follows:

- Stored contact state is lost, so lasting contacts count as new. [[GPU Rigid-Body Contact Manifolds and Persistence|Warm starting]] begins from zero for them (this note's conclusion).
- Lost-touch events are sent if they were requested, and the actor wakes up.
- It cannot be called while a step is running.

A version for single shapes exists, so a gripper can reset its fingertips and leave the arm alone.

**Choosing the answer.** Use *suppress* for pairs that may come back, and *kill* for pairs that never will. Markers cost memory and *kill* costs nothing until you need the pair. Two more limits: data shared by the whole scene (`setFilterShaderData`) is not applied to existing pairs until they are filtered again, and an environment id "cannot change while the actor is in the scene" ([PxActor](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/classPxActor.html)).

### What the Batched Simulators Allow

| Engine | Can change between steps | Fixed at build |
|---|---|---|
| **Newton**, sweep and tree modes | Group number per shape (read on each launch) | World ids, collide flag, excluded pairs |
| **Newton**, explicit mode (default) | Nothing | The list of allowed pairs |
| **MuJoCo Warp** | Pair-table entries, by hand and for all worlds at once | Which pairs are in the filtered list |
| **libuipc** | Ids are re-read at refit; no documented user call | Contact table, set up with the scene |
| **cuRobo** (planning, not contact) | Enable flag per obstacle and environment | Buffer sizes |

**Newton.** The tree's source is plain: "World IDs and shape flags come from the constructor. Recreate the tree if either changes" ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py)). Groups are an argument of `launch()` and are not stored in nodes, and the tree is rebuilt on every launch, so no stale copy exists. The [sweep](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py) has the same split. Excluded pairs have to be edited before `finalize()`, and in the default mode "editing model arrays does not change" the pairs ([docs](https://newton-physics.github.io/newton/latest/concepts/collisions.html)). Version 1.4 deprecated changing the filter set on a finished model ([changelog](https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md)).

So with a sweep or tree, a held object can be switched by its group number alone. Say the hand is group 1, the object $-1$ and the fixtures $-2$. Positive groups touch every negative group, so the hand touches both. Set the object to group 2 and it still touches the fixtures but not the hand. Setting it back to $-1$ is the release. This follows from Newton's group rule and was not run.

**MuJoCo Warp.** `put_model` tests `contype`, `conaffinity`, parents and `<exclude>` once and stores the result ([io.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py)). The collision driver has no mask test, so writing to `geom_contype` later should change nothing. The two broad phases then differ ([driver](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/collision_driver.py)):

- **The sweep** looks up the full table `nxn_pairid` for every candidate. An entry of $-2$ means skip and $-1$ means test, so writing either should switch a pair both ways.
- **All pairs** walks `nxn_geom_pair_filtered`. A pair can be switched off there, but one that was dropped at build time has no row to switch on.

Both points are this note's reading of the source and were not run. They are not a documented interface. CPU MuJoCo runs these filters as part of each collision pass ([docs](https://mujoco.readthedocs.io/en/3.11.0/computation/index.html)), so scripts that change masks there may quietly stop working on the GPU.

**Per world.** In MuJoCo Warp the masks are one array for all worlds. Mesh ids do vary per world, and $-1$ makes a mesh geom absent in that world. mjlab uses this to give each world its own object ([docs](https://mujocolab.github.io/mjlab/main/source/entity/per_world_mesh.html)). It is a switch for a whole mesh geom and not for one pair.

### One Small Rule per World

Full freedom would mean a pair table per world. For 50 shapes and 4,096 worlds:

| Storage | Per world | All worlds |
|---|---|---|
| Pair table with 8-byte entries | 1,225 × 8 = 9.8 KB | 40 MB |
| One bit per pair | 156 bytes | 639 KB |
| **One ignored pair of bodies** | 16 bytes | 66 KB |

A gripper usually holds one thing, so the last row is enough. Keep the shared rule fixed and test the exception last, where nothing caches it:

```cuda
struct Hold { int a, b, releasing; };               // a = -1: slot is empty
// Call only for pairs of world w whose boxes overlap.
__device__ bool held(int w, int bodyI, int bodyJ, const Hold* h, int* seen, int step) {
  Hold s = h[w];
  bool match = (bodyI == s.a && bodyJ == s.b) || (bodyI == s.b && bodyJ == s.a);
  if (s.a < 0 || !match) return false;
  seen[w] = step;                                   // still overlapping this step
  return true;                                      // reject the pair
}
__global__ void expire(Hold* h, const int* seen, int worlds, int step) {
  int w = blockIdx.x * blockDim.x + threadIdx.x;
  if (w < worlds && h[w].releasing && seen[w] != step) h[w].a = -1;
}
```

- **Grasp:** write the two body ids into the world's slot. No tree or list changes.
- **`held`** rejects the pair and notes that the boxes still overlap. Several threads may write `seen[w]`, but they all write the same number.
- **Release:** set `releasing = 1`. The rule stays on for now.
- **`expire`** runs after the broad phase. If no overlap of the pair was seen in this step, the objects are apart and the rule goes away.

This needs a broad phase that lists all overlapping pairs each step. With found and lost events, use the pair's *lost* event instead of `expire`. A C++ version behaved correctly in 1,000 simulated releases: no contact before the first separation, and normal contact when the object came back. It was not run on a GPU.

### Letting Go Without an Explosion

If contact returns while two objects overlap by depth $d$, the solver pushes them apart. Removing a share $\beta$ of the overlap in one step of length $h$ takes a speed of

$$v = \frac{\beta\, d}{h}$$

**Worked example.** A fingertip sits 5 mm inside the object and the step is 1/120 s. With $\beta = 1$ that is 0.6 m/s, enough to throw the object 18 mm up. With $\beta = 0.2$ it is 0.12 m/s. An overlap of 10 cm would give 12 m/s at $\beta = 1$.

| Remedy | Effect | Drawback |
|---|---|---|
| **Wait until apart** (the `expire` rule) | No push at all | Hand and object pass through each other meanwhile |
| **Cap the push speed** | Slow, bounded separation | The overlap stays visible for a while |
| **Move the object first** | Clean start | Needs free space and a separate query |

PhysX has the cap as `setMaxDepenetrationVelocity`, which limits "how much velocity the solver can introduce to correct for penetrations in contacts" ([PxRigidBody.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxRigidBody.h)). Solvers that never allow overlap have no such option. A barrier method needs a free start, so a pair may only be allowed again once it is apart ([[TOI Locking and Barrier-Free Penetration-Free Solvers]]).

## ***Where It Is Now***
---
*As of December 2026, changing what a world contains at reset is getting real support. Changing which pairs may touch is still mostly left to the user.*

- **Newton** merged per-world body variants in November 2026. A call on the device picks one of several assets per world at reset, and it can be recorded in a [[CUDA Graphs|CUDA graph]]. On an L4 GPU, picking new assets for 205 of 2,048 worlds took 0.08 ms in a graph and 0.52 ms without one ([PR 4959](https://github.com/newton-physics/newton/pull/4959), author's numbers). Group and excluded pairs stay with the slot, so all variants share them.
- **The same rule of direction shows up there.** Newton's pipeline tests whether a slot can *ever* collide over all its variants, "since a selection can change its flags after construction" ([collide.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/sim/collide.py)). That is a "maybe" instead of a "no".
- **MuJoCo Warp** batches many model fields per world, but not the contact masks ([types.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/types.py)). Its docs suggest building the model for the largest number of geoms and disabling unused slots ([docs](https://mujoco.readthedocs.io/en/latest/mjwarp/)).
- **PhysX** still refilters on the CPU, one pair at a time in the code read here.
- **Ray-tracing hardware.** Vulkan lets an update change "instance definitions, transform matrices, and vertex or AABB positions". Switching an instance between active and inactive needs a full rebuild ([spec](https://docs.vulkan.org/spec/latest/chapters/accelstructures.html)). The mask is part of the instance record, so changing it should count as an update, though the text read here does not name it ([[Ray-Tracing-Core Collision Detection]]).

**Not confirmed here.** No published timing of a filter change was found for any of these engines. Newton's `collide()` body was cut off in the copy read, so passing live groups to the sweep and tree is inferred from their `launch()` arguments. Whether libuipc lets a user edit the contact table during a run is not documented. Several source files were cached copies from October to December 2026.

## ***Trade-offs & Open Problems***
---
*Put rules that change late in the pipeline and rules that never change early. Most of the trouble comes from mixing the two.*

| Where the rule lives | Speed while fixed | Price of a change |
|---|---|---|
| List of allowed pairs | Best for few shapes | New list, perhaps a new graph capture |
| Sort key, root per group | Best for many groups | New sort and tree |
| Tree nodes | Good if groups are separate in space | Refit, or raise bits |
| Test per candidate pair | A few loads per pair | One write |

**A checklist.**

1. Split the rules: permanent ones early, changing ones in the last test.
2. Change rules at one fixed point in the step, before the refit.
3. After loosening a rule, compare the pair count with a brute-force count once.
4. In PhysX, suppress what may come back and kill only what never will.
5. Release while overlapping only with a wait rule or a speed cap.

**Open problems.**

- **No standard interface.** Each batched simulator has another set of things that can change, and it is mostly visible only in source code.
- **Several held objects.** One slot per world stops working for two hands or a stack on a tray. A short list per world is the next step, and then the search cost returns.
- **Learning from it.** A policy trained with contact off during a grasp never feels the object slip. The filter hides the physics that matters most.
- **Search plans.** Whether to recompute the set of searching groups at each change, or to keep a larger safe set, has no published answer.

## ***Resources***
---
*PhysX's headers give the clearest account of what a filter change means. Newton's tree source shows a design with no stale copies.*

- PhysX: [PxFiltering.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxFiltering.h) (suppress and kill), [PxScene.h](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/include/PxScene.h) (`resetFiltering`), [ScShapeSimBase.cpp](https://raw.githubusercontent.com/NVIDIA-Omniverse/PhysX/main/physx/source/simulationcontroller/src/ScShapeSimBase.cpp) (what a reset does), [collision guide](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/RigidBodyCollision.html).
- Newton: [collision docs](https://newton-physics.github.io/newton/latest/concepts/collisions.html), [tree](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_tree.py), [sweep](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/broad_phase_sap.py), [per-world variants](https://github.com/newton-physics/newton/pull/4959).
- MuJoCo Warp: [io.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py) (rules compiled once), [collision_driver.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/collision_driver.py) (where the result is read), [batched fields](https://mujoco.readthedocs.io/en/latest/mjwarp/).
- [mjlab, heterogeneous worlds](https://mujocolab.github.io/mjlab/main/source/entity/per_world_mesh.html): padding slots and the absent-mesh value.
- [Box2D shape.c](https://raw.githubusercontent.com/erincatto/box2d/main/src/shape.c): a short, readable filter change on the CPU.
- [cuRobo, collision world](https://nvlabs.github.io/curobo/v0.7.6/get_started/2c_world_collision.html): enable flags and fixed caches.

## ***Related Notes***
---
*Filtering itself comes first. The others cover the structures that hold copies of a rule.*

- [[Contact Filtering on GPUs]] — The kinds of rule and where each can be applied.
- [[Biclique Covers and Bit-Mask Compilation]] — How the masks are computed, and why one new exclusion can change all of them.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Why an ignored pair is never reported again.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — The contact history that a reset throws away.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repairing a tree when shapes move instead of rules.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — A search plan computed from the contact table.
- [[Sweep and Prune Broad Phases on GPUs]] — The stateless sweeps that need no repair.
- [[Per-World Sweep Directions for Batched Simulators]] — Other data that differs per world.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The trees whose nodes carry the ids.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — Solvers that cannot start from an overlap.
- [[Ray-Tracing-Core Collision Detection]] — Masks and updates in hardware trees.
- [[CUDA Memory Model and Atomics]] — Why the raised bits are read in a later kernel.
- [[CUDA Graphs]] — Recorded steps that fix buffer addresses.
- [[Conservative FP32 Rejection Before FP64 Tests]] — How libuipc re-judges stored pairs, which skip the contact rules after the first pass.
