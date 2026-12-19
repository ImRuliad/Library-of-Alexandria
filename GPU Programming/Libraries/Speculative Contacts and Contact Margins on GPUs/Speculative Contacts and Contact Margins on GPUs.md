---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - rigid-bodies
  - contact
  - collision-detection
  - continuous-collision
aliases:
  - Speculative Contacts
  - Contact Margins
  - Speculative CCD
  - Contact Offset and Rest Offset
status: complete
sources:
  - https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf
  - https://box2d.org/documentation
  - https://box2d.org/documentation_v3/constants_8h.html
  - https://box2d.org/documentation3d/constants_8h_source.html
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.c
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.h
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c
  - https://docs.rs/crate/boxdd/0.2.0/source/src/tuning.rs
  - https://box2d.org/posts/2024/08/releasing-box2d-3.0
  - https://box2d.org/posts/2024/02/solver2d/
  - https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.3.1/docs/RigidBodyCollision.html
  - https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html
  - https://isaac-sim.github.io/IsaacLab/main/source/api/lab_physx/isaaclab_physx.physics.html
  - https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html
  - https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html
  - https://github.com/newton-physics/newton/releases
  - https://mujoco.readthedocs.io/en/latest/computation/
  - https://github.com/bepu/bepuphysics2/blob/master/Documentation/ContinuousCollisionDetection.md
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Distances - Where, When and How Far Ahead|Three Distances: Where, When and How Far Ahead]]
    - [[#The Speculative Constraint|The Speculative Constraint]]
    - [[#Worked Example - How Fast Can a Body Arrive Before It Sinks In|Worked Example: How Fast Can a Body Arrive Before It Sinks In]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Same Idea Under Five Names|The Same Idea Under Five Names]]
    - [[#One Branch-Free Contact Row|One Branch-Free Contact Row]]
    - [[#Velocity-Scaled Margins|Velocity-Scaled Margins]]
    - [[#Ghost Collisions|Ghost Collisions]]
    - [[#Margins and Contact Matching|Margins and Contact Matching]]
    - [[#What Margins Cost on a GPU|What Margins Cost on a GPU]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A speculative contact is a contact made before two bodies touch. The solver lets them close the gap during the step but not cross it, which stops jitter and most tunneling without any time-of-impact search. On GPUs it matters more than on CPUs, because the serial, sweep-based kind of continuous collision is usually not available there.*

- **The rule.** For a contact with gap $s > 0$, the normal velocity may approach at most $s/h$ per step of length $h$. Box2D v3 writes it as one line: `if ( s > 0.0f ) { // speculative bias  velocityBias = s * inv_h; }` ([contact_solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.c)).
- **Two distances, many names.** A *margin* or *offset* says where surfaces sit (Newton `margin`, PhysX `restOffset`); a *detection distance* says how far apart a contact is still made (Newton `gap`, PhysX `contactOffset`, Jolt `mSpeculativeContactDistance`, Box2D `b2_speculativeDistance`). Box2D, Box3D and Jolt all default the detection distance to 2 cm.
- **Velocity-scaled margins.** A fixed distance cannot catch a body that moves farther than it in one step. bepu, PhysX speculative CCD and, since Newton 1.9 (Dec 2026), Newton's opt-in `speculative_contact_gap_max` grow the distance with closing speed, up to a cap.
- **The cost.** Too large a distance gives *ghost collisions*, where a body hits "an invisible wall" ([Catto 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)), and on a GPU it multiplies candidate pairs and contacts that must fit in buffers sized up front.
- **Where it is now (Dec 2026).** PhysX's GPU pipeline does not accelerate CCD and Isaac Lab forces CCD off on GPU, so offsets carry the load; Newton 1.9 adds velocity-driven speculative contacts for rigid, non-hydroelastic pairs; MuJoCo keeps a `margin`/`gap` pair where contacts inside the gap band are listed but get no force.

## ***The Problem***
---
*A discrete simulator only looks at positions once per step, so anything that happens between two looks is invisible. Bodies either sink in and get pushed back out (jitter) or skip a thin wall entirely (tunneling).*

- **Contacts that appear late cause jitter.** If a contact is made only once bodies overlap, a falling box first sinks in, then gets pushed out by position correction, then falls again. A small detection distance lets the solver see the floor one step early and arrive without overlap. Box2D's own description of the constant is that speculative distance "reduces jitter with limited speculative collision" ([boxdd tuning notes](https://docs.rs/crate/boxdd/0.2.0/source/src/tuning.rs)).
- **Fast bodies tunnel.** "The solver advances bodies in time using discrete time steps. Without intervention this can lead to tunneling" ([Box2D docs](https://box2d.org/documentation)). A bullet that moves farther than a wall's thickness in one step is on the far side at the next look.
- **The classic fix does not suit GPUs.** Time-of-impact (TOI) CCD sweeps each fast body, stops it at first contact and sub-steps. Catto: stopping at TOI causes a visual hitch, and sub-stepping "can become quite CPU intensive" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). It is a per-body, data-dependent loop that does not batch well. PhysX's GPU guide says plainly that "Features such as joint projection, CCD and triggers are not GPU accelerated and are still processed on the CPU" ([GPU Rigid Bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)), and Isaac Lab states "CCD is not supported with GPU dynamics; Isaac Lab forces it off" ([solver tuning](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html)).
- **So the margin is the GPU's main defence.** A speculative contact is just one more row in the same contact solve, which a GPU already runs in parallel ([[Colored Gauss-Seidel in GPU Physics Solvers]]). The design question becomes how big the margin should be, and that choice trades tunneling against ghost hits and memory.

## ***Foundations***
---
*Engines use two or three distances around each shape. One says where the surface effectively is, one says how far away a contact is still created, and an optional third grows the second with speed.*

### Three Distances - Where, When and How Far Ahead

Newton's collision guide puts the split most clearly: "**Where contacts are placed** is controlled by `margin`" and "**When contacts are generated** is controlled by `gap`" ([Newton 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).

| Distance | What it does | Newton | PhysX | Jolt | Box2D v3 / Box3D | MuJoCo |
|---|---|---|---|---|---|---|
| Surface offset ("where") | Moves the effective surface out; bodies rest this far apart | `margin`, additive $m_a + m_b$, default 0 | `restOffset`: "how close a shape gets to others at rest" | Penetration slop instead: bodies may sink 0.02 m | Linear slop 0.005 m tolerance | `margin`: force starts below it |
| Detection distance ("when") | Contacts created up to this separation | `gap`, additive $g_a + g_b$, builder default `rigid_gap` = 0.1 | `contactOffset`, default 0.02 with metric scale | `mSpeculativeContactDistance` = 0.02 m | `4 * linearSlop` = 0.02 m | `gap`: listed but inactive band |
| Speed-scaled extension | Grows detection with closing speed, up to a cap | `speculative_contact_gap_max` (1.9, opt-in) | `eENABLE_SPECULATIVE_CCD` "inflating contact offsets based on object motion" | LinearCast motion quality (a sweep, not a margin) | TOI continuous stage for fast bodies | none |

Sources: [Newton 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html), [Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html), [PhysX advanced collision](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html), [Jolt PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html), [Box2D constants](https://box2d.org/documentation_v3/constants_8h.html), [Box3D constants](https://box2d.org/documentation3d/constants_8h_source.html), [MuJoCo computation](https://mujoco.readthedocs.io/en/latest/computation/).

Newton's formula ties the first two together. With $s$ the true surface distance and $m = m_a + m_b$, it works with

$$d = s - m, \qquad \text{contact generated if } d \le g, \qquad \text{solver enforces } d \ge 0$$

so "objects at rest settle with surfaces separated by `margin_a + margin_b`", and the broad phase "expands each shape AABB by `(margin + gap)` per shape" ([Newton 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html); [1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)). In plain words: margin moves the wall, gap decides how early the wall is noticed.

MuJoCo uses the same two words differently. "Contacts are detected when the distance is below `margin + gap`", but "contact forces are generated when the distance is below `margin`"; contacts in the band between are kept "as inactive contacts" with no force, for uses such as adhesion actuators, and "the constraint impedance function is applied to the quantity `distance - margin`" ([MuJoCo computation](https://mujoco.readthedocs.io/en/latest/computation/)). So in MuJoCo the band of early contacts does no solving at all, while in Box2D, Jolt and Newton the early contacts are real constraints with a speculative limit.

### The Speculative Constraint

Let $n$ point from body A to body B, let $v_n$ be the relative normal velocity at the contact (positive means separating), and let $s$ be the current gap. A normal contact says "do not overlap at the end of the step". If the bodies keep their velocity for one step of length $h$, the gap at the end is $s + h\,v_n$, so the non-overlap condition is

$$s + h\,v_n \ge 0 \quad\Longleftrightarrow\quad v_n \ge -\frac{s}{h}.$$

In plain words: the bodies may approach, but only fast enough to close the gap exactly. A sequential-impulse solver writes this as a velocity target with bias $s/h$ and clamps the accumulated impulse to be non-negative, exactly like a touching contact. Three consequences follow.

1. **A speculative contact usually does nothing.** If the bodies are separating or approaching slowly, $v_n \ge -s/h$ already holds and the impulse clamps to zero. bepu: speculative contacts "don't apply any forces unless the velocity is high enough" ([bepu CCD docs](https://github.com/bepu/bepuphysics2/blob/master/Documentation/ContinuousCollisionDetection.md)).
2. **It is the same row as a real contact.** Only the bias differs: penetrating contacts get a push-out bias, separated ones get $s/h$. No new constraint type, no new kernel.
3. **It removes the bounce.** The body arrives with zero normal velocity, so restitution needs special handling; Catto lists this as the first downside: the ball's velocity is zero when it reaches the floor ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). Box2D v3 keeps a per-point `relativeVelocity` and `maxNormalImpulse` alongside the impulses, fields a restitution pass can use after the solve ([contact_solver.h](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.h)).

### Worked Example - How Fast Can a Body Arrive Before It Sinks In

Take a fixed detection distance $d_s$ and a step $h$. A body just outside the distance makes no contact this step; if it moves $v h$ toward the floor, it ends the step overlapping by up to

$$p_{\max} = \max(0,\; v h - d_s).$$

The no-overlap guarantee holds only while $v \le d_s / h$.

- **Defaults.** With the 2 cm shared by Box2D, Box3D and Jolt and a single 60 Hz step ($h = 1/60$ s): $v \le 0.02 \times 60 = 1.2$ m/s.
- **A dropped box.** Falling from 1 m: $v = \sqrt{2 \cdot 9.81 \cdot 1} \approx 4.4$ m/s, so $vh \approx 7.4$ cm per step and $p_{\max} \approx 5.4$ cm. That is far beyond Jolt's 2 cm penetration slop, so the position solver, with Baumgarte factor 0.2 and at most 0.2 m corrected per iteration, pushes it back out over several steps ([Jolt PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html)). This is why Box2D also routes fast bodies to a TOI stage and Jolt offers LinearCast.
- **Speed-scaled.** Let the distance grow to $\min(v h, e_{\max})$ with cap $e_{\max} = 5$ cm. At 4.4 m/s the distance becomes 5 cm and $p_{\max} \approx 2.4$ cm; below 3 m/s, $p_{\max} = 0$.

These are this note's worst-case numbers for constant velocity and one collision update per step. Sub-stepping the solver without rerunning collision does not change them, because the contact set is fixed for the whole step.

```mermaid
xychart-beta
    title "Worst-case overlap after one 60 Hz step (cm)"
    x-axis "Closing speed (m/s)" [0, 1, 2, 3, 4, 5, 6]
    y-axis "Overlap (cm)" 0 --> 9
    line "Fixed 2 cm distance" [0, 0, 1.3, 3.0, 4.7, 6.3, 8.0]
    line "Speed-scaled, 5 cm cap" [0, 0, 0, 0, 1.7, 3.3, 5.0]
```

## ***How We Got Here***
---
*Speculative contacts came from game physics around 2011 to 2013 as a cheap alternative to TOI. GPU engines inherited them because they fit a batched solver, and in 2026 the open-source GPU engines made the margin settings explicit and added speed-scaled versions.*

- **Before: TOI and conservative advancement.** Box2D v2 and similar engines swept fast bodies and sub-stepped to the time of impact, costly and serial ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).
- **2013, Catto's survey.** Speculative contacts are "a recent development in physics engine technology" that "looks for potential contact points in the future"; they "may be invalid and cause ghost collisions" but the method "works well in practice". The slides credit Jitter's write-up ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)).
- **PhysX: two offsets plus speculative CCD.** PhysX separates `contactOffset` from `restOffset` and adds a cheaper mode that "operates entirely as part of the discrete simulation by inflating contact offsets based on object motion", which "can catch missed contacts generated by fast angular motions" but can "fail to ensure objects do not pass through each-other" ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html)).
- **bepu v2: velocity-sized margins by default.** Each body's margin comes from its velocity, clamped by minimum and maximum bounds; the default `Passive` mode is called "a high performance and high quality option" ([bepu docs](https://github.com/bepu/bepuphysics2/blob/master/Documentation/ContinuousCollisionDetection.md)).
- **2024, Box2D 3.0: hybrid.** "It uses a hybrid speculative and time of impact approach" that "seems to prevent almost all dynamic versus static tunneling"; for bullets versus dynamic bodies "it is not as robust" ([release post](https://box2d.org/posts/2024/08/releasing-box2d-3.0)). The speculative distance is `4.0f * b2_linearSlop` = 2 cm, and Box3D copies it as `B3_SPECULATIVE_DISTANCE` ([Box2D](https://box2d.org/documentation_v3/constants_8h.html); [Box3D](https://box2d.org/documentation3d/constants_8h_source.html)).
- **2026, Newton.** The 1.2 guide defines `margin` and `gap` and `margin_contact_area`; 1.6.0 (Sep 2026) moved hydroelastic contacts to "margin for interaction distance and gap for detection slack" and deprecated older names in favour of `soft_contact_gap` and similar; 1.9.0 (Dec 10, 2026) documents opt-in speculative contacts, and its Kamino solver's defaults keep "speculative contacts that can close within the step" ([releases](https://github.com/newton-physics/newton/releases); [1.9 guide](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)).

## ***How It Works***
---
*Every engine below does the same three things: inflate shapes for the broad phase, keep narrow-phase results up to some separation, and give separated contacts a velocity limit instead of a push. They differ in names, defaults and whether the distance grows with speed.*

### The Same Idea Under Five Names

```mermaid
flowchart LR
    S["Surface distance s"] --> D["d = s - margin"]
    D --> Q1{"d > effective gap?"}
    Q1 -- yes --> N["No contact"]
    Q1 -- no --> Q2{"d > 0?"}
    Q2 -- yes --> SP["Speculative row: allow closing d/h, no push"]
    Q2 -- no --> PE["Penetrating row: soft push-out, capped speed"]
```

- **Box2D v3 / Box3D.** Shape AABBs are grown by the speculative distance every step (`aabb.lowerBound.x -= speculativeDistance;`) and separately fattened in the tree by `b2_aabbMargin` = 0.1 m so small moves don't trigger tree updates. Bodies whose `maxVelocity * timeStep` exceeds a safety factor times their smallest extent go to a "fast array for the continuous collision stage" ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)).
- **Jolt.** `mSpeculativeContactDistance` (0.02 m) is the "radius around objects inside which speculative contact points will be detected" ([PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html)). Fast bodies use LinearCast once they move more than `mLinearCastThreshold` = 0.75 of their inner radius in a step.
- **PhysX.** `contactOffset` must be non-negative and larger than `restOffset`; PhysX advises making "the difference between the two as small as possible that still effectively avoids jitter" ([PhysX 5.4](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html)). "Larger contact offsets allow the solver to react a bit earlier", but "Too large contact offsets will slow down the collision detection performance" ([PhysX 5.3.1](https://nvidia-omniverse.github.io/PhysX/physx/5.3.1/docs/RigidBodyCollision.html)).
- **Newton.** `margin` and `gap` per shape as above. For contact models whose force scales with area, `margin_contact_area` (default 0.01) is a floor, because "contacts within the contact margin that are not yet penetrating (speculative contacts) have zero geometric area" and would otherwise push with no force. The SDF built for a shape should have a margin of "at least the sum of the shape's" margin and gap so the field covers the whole detection range ([Newton 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)).
- **MuJoCo.** `margin` and `gap` as described in Foundations: an inactive listing band, not a speculative velocity limit ([MuJoCo computation](https://mujoco.readthedocs.io/en/latest/computation/)).

### One Branch-Free Contact Row

Box2D v3's SIMD solver shows the GPU-friendly form. It computes the current gap from the anchors and a stored base separation, computes both biases, and blends them with a mask instead of branching ([contact_solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.c)):

```c
// Apply speculative bias if separation is greater than zero, otherwise apply soft constraint bias
b2FloatW mask = b2GreaterThanW( s, b2ZeroW() );
b2FloatW specBias = b2MulW( s, inv_h );
b2FloatW softBias = b2MaxW( b2MulW( biasRate, s ), minBiasVel );
b2FloatW bias = b2BlendW( softBias, specBias, mask );
```

A CUDA version for one contact point per thread looks like this (this note's sketch, following Box2D's scalar path, where the speculative branch also sets the mass scale to 1 and the impulse scale to 0):

```cuda
__device__ void solve_normal(ContactPoint& c, BodyVel& A, BodyVel& B,
                             float inv_h, Softness soft, float max_push) {
    float s = dot(B.dp - A.dp + rot(B.dq, c.rB) - rot(A.dq, c.rA), c.n) + c.base_sep;
    bool  spec = s > 0.0f;
    float bias = spec ? s * inv_h : fmaxf(soft.bias_rate * s, -max_push);
    float ms   = spec ? 1.0f : soft.mass_scale;
    float is   = spec ? 0.0f : soft.impulse_scale;
    float vn   = dot(B.v + cross(B.w, c.rB) - A.v - cross(A.w, c.rA), c.n);
    float dl   = -c.normal_mass * ms * (vn + bias) - is * c.impulse;
    float nl   = fmaxf(c.impulse + dl, 0.0f);
    dl = nl - c.impulse;  c.impulse = nl;
    apply_impulse(A, B, c, dl);
}
```

Line by line:

- **`s = ...`**: the gap now, from how far each body has moved this step (`dp`, `dq`) projected on the normal plus the gap at the start (`base_sep`). Box2D sets the base as `mp->separation - b2Dot( b2Sub( rB, rA ), normal )`, so collision runs once per step and substeps just update $s$.
- **`spec`**: whether this point is currently separated.
- **`bias`**: separated points get $s/h$, the speculative limit; overlapping points get a soft push-out, capped at `max_push` so deep overlaps do not explode.
- **`ms`, `is`**: the soft-constraint mass and impulse scales apply only when overlapping. A speculative point is a hard limit: it must not let the bodies cross.
- **`vn`**: the relative normal velocity at the point.
- **`dl`, `nl`**: the usual sequential-impulse update, clamped so the total impulse never pulls.
- **`apply_impulse`**: in a GPU solver this is the scatter that needs [[Colored Gauss-Seidel in GPU Physics Solvers|coloring]] or [[Deterministic Scatter-Adds by Conflict-Free Scheduling|conflict-free scheduling]].

The ternaries compile to selects, so a warp holding a mix of speculative and touching points does not diverge ([[Warp Divergence and Warp-Level Primitives]]). Because $s$ is recomputed each substep, a point can switch between speculative and penetrating inside one step without any new collision query.

### Velocity-Scaled Margins

A fixed distance has to be small (to avoid ghosts) and large (to catch fast bodies) at once. Scaling it by speed lets slow bodies keep a small one.

Newton 1.9 keeps a separated candidate when its current separation is at or below an effective gap

$$g_{\text{eff}} = \max\big(g,\; \min(v_{\text{close}}\,T,\; e_{\max})\big)$$

where $g$ is the authored gap, $v_{\text{close}}$ is "computed from relative linear and angular velocity at the contact points" with only normal-directed closing speed counting, $T$ is the time until the next collision update, and $e_{\max}$ is `speculative_contact_gap_max` ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)). The guide lists what it does not do: it is opt-in and "currently appl[ies] to rigid, non-hydroelastic contacts"; it does not "compute a time of impact or advance bodies to impact"; the cap is "one limit for the shape pair, not a per-shape distance to add twice"; and if collision is skipped between substeps, "sufficiently fast bodies can travel beyond that extension and tunnel". It also notes that mesh, heightfield and SDF routes "can retain seven additional predictive contacts" when the feature is on, which matters for buffer sizing.

Plain reading: the contact is made early enough that, at the current closing speed, the bodies could not reach each other before collision runs again, unless they are faster than the cap allows. bepu does the same per body with minimum and maximum bounds, and warns that "a smaller maximum margin reduces ghost collisions" but means "you can miss high velocity non-ghost collisions" ([bepu docs](https://github.com/bepu/bepuphysics2/blob/master/Documentation/ContinuousCollisionDetection.md)).

### Ghost Collisions

A speculative contact is built from the closest points at the start of the step and treated as a plane. If the body would have passed beside the obstacle, the plane still stops it. Catto: the body "may appear to hit an invisible wall" ([GDC 2013](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf)). Jolt's warning on its setting says the same: "if this is too big you will get ghost collisions as speculative contacts are based on the closest points during the collision detection step which may not be the actual closest points by the time the two objects hit" ([PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html)). bepu: the solver treats a contact as an unlimited plane, so it "can fail when objects are moving very quickly past each other"; the fix offered is "shrinking the maximum speculative margin on the involved bodies".

Typical cases (this note's summary): a fast body skimming past a box corner, a wheel crossing the seam between two floor tiles, and a body sliding along a wall past a doorway. Each is worst when the margin is large relative to the step's motion, which is exactly when speed-scaled margins are large. Box2D's TOI code carries a guard to "Prevent pausing on chain segment junctions" ([solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c)), the TOI-side version of the seam problem.

### Margins and Contact Matching

[[GPU Rigid-Body Contact Manifolds and Persistence|Warm starting]] matches this step's contacts to last step's. Margins change what those contacts look like, and three effects follow (this note's analysis from the cited definitions).

- **Approaching speculative contacts rarely match by distance.** Newton matches on the world-space midpoint of `point0` and `point1` with a 0.0005 m default threshold, and "pure changes in penetration depth register as motion on both sides of the contact" ([Newton 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html)). A body closing on a static floor moves the midpoint by half its closing distance, so at 60 Hz any closing speed above $2 \times 0.0005 \times 60 = 0.06$ m/s breaks the match. Little is lost: a speculative contact's stored impulse is almost always zero.
- **Resting contacts match fine.** At rest the solver holds $d = 0$, so the midpoint sits still, offset by the margins; a larger margin moves where the points are but not whether they persist. Jolt's 1 cm preserve distance and Box2D's feature IDs are both insensitive to the margin.
- **The first touching step gets no warm start.** The contact that finally carries load was, one step earlier, a speculative contact with zero impulse. Even when matched, it brings nothing forward, so a heavy landing starts from zero impulse whatever the matching method. That is one reason a stack settles over a few steps rather than instantly.
- **Velocity-predicted matching helps sliding, not approaching.** The planned [[Velocity-Predicted Contact Matching for Sliding Contacts]] note covers predicting where an old point should be now.

### What Margins Cost on a GPU

A GPU narrow phase preallocates candidate-pair and contact arrays, often inside a [[CUDA Graphs|captured graph]]. PhysX's GPU path "is unable to dynamically grow all the buffers", so sizes are set through `gpu_*` parameters ([Isaac Lab PhysX config](https://isaac-sim.github.io/IsaacLab/main/source/api/lab_physx/isaaclab_physx.physics.html)). Every centimetre of detection distance adds candidate pairs and contacts.

For a dilute set of spheres of radius $R$, the expected number of neighbours within centre distance $r$ grows like $r^3$, so inflating by a pair gap $g$ scales candidate pairs by about

$$\left(\frac{2R + g}{2R}\right)^3 .$$

Worked numbers for $R = 5$ cm (this note's estimate, dilute systems only; dense piles are already in contact and change less):

| Setting | Pair gap $g$ | Factor |
|---|---|---|
| Box2D / Jolt / PhysX default (about 2 cm) | 0.02 m | $(0.12/0.10)^3 \approx 1.7$ |
| Newton default `rigid_gap` 0.1 per shape, additive | 0.2 m | $(0.30/0.10)^3 = 27$ |
| Speed-scaled, cap 5 cm on top of a small gap | up to about 0.07 m | up to about 4.9 |

The 27x line is why the Newton default is worth checking for scenes of many small, sparse bodies, and why a speed-scaled cap is gentler: only bodies that are actually closing pay for the larger distance. Most of those extra pairs produce speculative rows that clamp to zero, so the solver cost is mostly reading and writing them, a bandwidth cost ([[Roofline Model and Arithmetic Intensity]]).

## ***Where It Is Now***
---
*As of December 2026, every major engine has a fixed detection distance of about 2 cm, the CPU engines back it with sweeps for fast bodies, and the GPU engines are moving to speed-scaled margins because sweeps are not available to them.*

- **Box2D 3.x and Box3D.** 2 cm speculative distance plus a TOI stage for fast bodies and bullets ([constants](https://box2d.org/documentation_v3/constants_8h.html); [release post](https://box2d.org/posts/2024/08/releasing-box2d-3.0)).
- **Jolt.** 2 cm speculative distance, 2 cm penetration slop, LinearCast for fast bodies ([PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html)).
- **PhysX 5 on GPU.** CCD is "not GPU accelerated", and Isaac Lab turns CCD off for GPU dynamics, which leaves the offsets as the GPU's anti-tunneling tool ([PhysX GPU](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html); [Isaac Lab](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html)). Whether speculative CCD runs on the GPU pipeline is not stated in the pages checked.
- **Newton 1.9.0 (Dec 10, 2026).** `margin`/`gap` per shape, `rigid_gap` default 0.1, opt-in `speculative_contact_gap_max` for rigid, non-hydroelastic contacts, and an experimental `CollisionSubstepScheduler` that the guide says is "not continuous collision detection" ([Newton 1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html); [releases](https://github.com/newton-physics/newton/releases)).
- **MuJoCo.** `margin` starts force, `gap` adds an inactive listing band ([MuJoCo](https://mujoco.readthedocs.io/en/latest/computation/)).

## ***Trade-offs & Open Problems***
---
*Every margin setting trades tunneling against ghost hits and memory. None of the current GPU options gives the guarantee a full sweep does.*

| Choice | Gains | Costs |
|---|---|---|
| Small fixed distance (2 cm) | Few ghosts, few extra pairs | Overlap above $d_s/h$ (1.2 m/s at 60 Hz) |
| Large fixed distance | Catches faster bodies | Ghost walls; pair counts grow about with the cube of the inflated size |
| Speed-scaled with cap | Pays only for closing bodies | Still tunnels above the cap; ghosts grow with speed |
| Sweep / TOI | Guarantee for fast bodies | Serial, data-dependent; CPU-only in PhysX GPU and off in Isaac Lab |
| Surface offset (rest margin) | Thin shells and cloth stay apart | Visible gap at rest; changes where points sit |

Open problems:

- **A GPU sweep that batches.** A parallel conservative-advancement or TOI stage for the few fast bodies, run after the main solve, is the obvious missing piece; none of the engines checked documents one on GPU (this note's observation). [[Batched Continuous Collision Detection on GPUs]] sketches how Box2D v3's fast-body stage maps to warps.
- **Ghost detection.** A speculative contact whose closest feature would not be hit could be dropped by a short sweep of the two features, at the cost of more narrow-phase work.
- **Buffer sizing.** Speed-scaled margins make the contact count depend on how fast things move, so a quiet scene sized for its buffers can overflow when something is thrown.
- **Consistent units.** Box2D scales its distances by `b2_lengthUnitsPerMeter`; Newton's 0.1 m default and PhysX's metric-scaled 0.02 are absolute lengths, so scenes in other units need retuning. See [[Unit-Free Stiffness Ramps and Parameter Scaling in Physics Solvers]] for the same problem with stiffness.
- **Restitution.** Speculative arrival kills the approach velocity, so bounce has to be restored from stored velocities, and that interacts with warm starting.

## ***Resources***
---
*Catto's 2013 slides give the idea and its failure mode; the Box2D v3 source shows the complete solver row; the Newton 1.9 and PhysX pages give the current GPU settings.*

- [Catto, Continuous Collision (GDC 2013)](https://box2d.org/files/ErinCatto_ContinuousCollision_GDC2013.pdf): TOI vs speculative contacts, ghost collisions.
- [Box2D v3 contact_solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.c), [contact_solver.h](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/contact_solver.h) and [solver.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/solver.c): speculative bias, base separation, AABB inflation, continuous stage.
- [Box2D constants](https://box2d.org/documentation_v3/constants_8h.html), [Box3D constants](https://box2d.org/documentation3d/constants_8h_source.html), [boxdd tuning notes](https://docs.rs/crate/boxdd/0.2.0/source/src/tuning.rs), [Box2D docs](https://box2d.org/documentation), [Releasing Box2D 3.0](https://box2d.org/posts/2024/08/releasing-box2d-3.0), [Solver2D](https://box2d.org/posts/2024/02/solver2d/).
- [Jolt PhysicsSettings](https://jrouwe.github.io/JoltPhysics/struct_physics_settings.html): speculative distance, slop, LinearCast.
- [PhysX advanced collision detection](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/AdvancedCollisionDetection.html), [rigid body collision](https://nvidia-omniverse.github.io/PhysX/physx/5.3.1/docs/RigidBodyCollision.html), [GPU rigid bodies](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html).
- [Isaac Lab PhysX solver tuning](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_physx.html) and [PhysX config API](https://isaac-sim.github.io/IsaacLab/main/source/api/lab_physx/isaaclab_physx.physics.html): CCD off on GPU, fixed buffers.
- [Newton collisions guide 1.2](https://newton-physics.github.io/newton/1.2.0/concepts/collisions.html), [1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html) and [releases](https://github.com/newton-physics/newton/releases): margin, gap, speculative contacts.
- [MuJoCo computation](https://mujoco.readthedocs.io/en/latest/computation/): margin and gap.
- [bepuphysics2 continuous collision docs](https://github.com/bepu/bepuphysics2/blob/master/Documentation/ContinuousCollisionDetection.md): velocity-sized margins and their trade-offs.

## ***Related Notes***
---
*The manifold note covers what happens to these contacts between steps; the solver notes consume the speculative rows; the GPU notes cover the divergence, scatter and buffer issues.*

- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Matching and warm starting the contacts this note creates early.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD, a solver that enforces these contacts as constraints.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The sweep that solves speculative and touching rows together.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Applying contact impulses without races.
- [[Warp Divergence and Warp-Level Primitives]] — Why the bias choice is written as a select.
- [[CUDA Graphs]] — Fixed buffers in a captured step.
- [[CUDA Memory Model and Atomics]] — Atomic append of contacts into those buffers.
- [[Roofline Model and Arithmetic Intensity]] — Extra speculative rows cost bandwidth, not FLOPs.
- [[Velocity-Predicted Contact Matching for Sliding Contacts]] — Planned: matching against where the old point would be now.
- [[Patch Friction and Friction Anchors]] — Planned: friction per manifold instead of per point.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: margins for thin shells and cloth.
- [[Unit-Free Stiffness Ramps and Parameter Scaling in Physics Solvers]] — Planned: unit choices for solver parameters.
- [[Batched Continuous Collision Detection on GPUs]] — Sweeps and time-of-impact stops for the fast bodies that margins miss.
- [[Sweep and Prune Broad Phases on GPUs]] — Where inflated and swept intervals enter the broad phase.
