---
tags:
  - gpu-programming
  - cuda
  - cuda-graphs
  - conditional-nodes
  - physics-simulation
  - iterative-solvers
  - control-flow
aliases:
  - Solver Control Flow in CUDA Graphs
  - Data-Dependent Solver Decisions in One Graph
  - OGC Counter vs DAT Fixed Schedule
status: complete
sources:
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://arxiv.org/html/2604.15513
  - https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes
  - https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_while.html
  - https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_if.html
  - https://raw.githubusercontent.com/NVIDIA/warp/main/warp/_src/context.py
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/types.py
  - https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py
  - https://mujoco.readthedocs.io/en/latest/mjwarp/
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/solver.py
  - https://arxiv.org/html/2406.03791v1
  - https://research.ibm.com/publications/shape-stable-dynamic-control-flow-in-pytorch-cuda-graphs
  - https://nvidia.github.io/cuda-python/cuda-core/1.3.0/generated/cuda.core.graph.WhileNode.html
  - https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413
created: 2026-12-20
updated: 2026-12-20
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Kinds of Solver Decision|Three Kinds of Solver Decision]]
    - [[#Four Places a Decision Can Be Made|Four Places a Decision Can Be Made]]
    - [[#A Cost Model for One Time Step|A Cost Model for One Time Step]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Host-Readback Loop and What It Costs|The Host-Readback Loop and What It Costs]]
    - [[#DAT's Answer - a Fixed Schedule|DAT's Answer: a Fixed Schedule]]
    - [[#OGC's Counter as an IF Node|OGC's Counter as an IF Node]]
    - [[#Convergence Loops as a WHILE Node - MuJoCo Warp|Convergence Loops as a WHILE Node: MuJoCo Warp]]
    - [[#Putting Both in One Step Graph|Putting Both in One Step Graph]]
    - [[#Rules That Keep the Graph Correct|Rules That Keep the Graph Correct]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An iterative solver keeps asking data-dependent questions: should I detect contacts again, have I converged, should I take another line-search step? If the CPU answers them, every answer costs a GPU-to-host copy, a synchronization and a fresh launch, and the step can no longer be one CUDA graph. Conditional IF and WHILE nodes let the GPU answer them inside the graph.*

- **The example that started this note.** Offset Geometric Contact (OGC, 2025) re-runs collision detection once the number of vertices clipped to their safe radius reaches $\gamma_e K$ with $\gamma_e = 0.01$, counted with an atomic increment ([OGC, Algorithm 3](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). Divide and Truncate (DAT, 2026) drops that test because it "requires CPU involvement and would alter the structure of the CUDA graph", and detects "at a fixed frequency of once every 5 solver iterations" instead, so a whole step is one graph ([DAT, Sec. 5.1](https://arxiv.org/html/2604.15513)). See [[Per-Vertex Displacement Bounds Instead of Global CCD]].
- **The third option.** Since CUDA 12.4 a kernel can call `cudaGraphSetConditional` to set a handle, and an IF or WHILE node in the same graph runs its body graph on that value, with no host involvement ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)). OGC's counter becomes a one-thread kernel and an IF node; a convergence test becomes a WHILE node.
- **Who does it today (Dec 2026).** MuJoCo Warp runs its constraint-solver iterations and its line search under `wp.capture_while` on a counter of still-unsolved worlds, with `graph_conditional = True` by default ([MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)); NVIDIA's RNN-T greedy decoder did the same for speech in 2024 ([Galvez et al.](https://arxiv.org/html/2406.03791v1)); PyTorch lowers `torch.cond`, `torch.while_loop` and `torch.switch` to conditional nodes ([PyTorch Conference 2026 poster](https://research.ibm.com/publications/shape-stable-dynamic-control-flow-in-pytorch-cuda-graphs)). Newton's VBD solver, where DAT ships, still uses a host-known fixed schedule ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py)).
- **What it costs if you don't.** A host decision per iteration adds one round trip. Using two measured ends (about 5 µs launch gaps in the RNN-T paper, about 47 µs extra for launch plus synchronize in an NVIDIA forum test), ten decisions per step add 12% to 116% to a 0.4 ms DAT step, and 0.4% to 3.7% to a 12.6 ms one ([[#The Host-Readback Loop and What It Costs|worked below]]). Small scenes pay most.
- **What it costs if you do.** Conditional bodies may hold only kernel (no dynamic-parallelism or cooperative kernels), empty, child-graph, memset, memcpy and conditional nodes; device-launched graphs cannot hold conditional nodes at all ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes); [[GPU-Resident Control Loops]]). NVIDIA gives no per-node overhead figure, and this run found no published code that puts OGC's 1% rule in a graph.

## ***The Problem***
---
*CUDA graphs earn their speed by being fixed: a recorded list of kernels replayed without the CPU. Iterative solvers are not fixed; how many iterations to run and which optional phases to run depends on numbers that only exist on the GPU.*

A physics or optimization step is a loop. Each pass runs a handful of kernels and then has to decide what to do next:

- **Run an optional phase?** OGC re-runs collision detection and recomputes every vertex's bound only when enough vertices hit their bound ([OGC, Sec. 4.3.3](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Stop?** MuJoCo's solver stops a world when the cost improvement or gradient falls below `tolerance` or the iteration limit is hit ([MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)); a [[Krylov Solvers on GPUs|Krylov solver]] stops on a residual norm.
- **Repeat a sub-step?** A line search keeps shrinking or zooming until a condition holds; an [[Batched Adaptive ODE Solvers on GPUs|adaptive ODE step]] is rejected and retried when its error is too large.

The value behind each decision (a counter, a norm, a flag) is written by a kernel into GPU memory. If the host makes the decision, it must wait for that kernel, copy the value back and only then launch the next kernels. That has two costs:

1. **Latency per decision.** The GPU idles while the value travels to the host and the next launch travels back ([[Kernel Launch Internals and Launch Overhead]]).
2. **No single graph.** A [[CUDA Graphs|CUDA graph]] cannot pause for the host in the middle, so the step must be split into one graph per segment between decisions, each launched separately. DAT says exactly this about OGC's counter ([DAT](https://arxiv.org/html/2604.15513)).

The two usual escapes each give something up. A **fixed schedule** (always detect every 5 iterations, always run 10 iterations) keeps one graph but does work the data did not need, or stops too early. A **[[Persistent Kernels and Stream-K|persistent kernel]]** keeps decisions on the GPU but gives up separate kernels, library calls and the occupancy each phase would choose. This note is about the middle path: keep separate kernels, keep one graph, and let the graph branch.

## ***Foundations***
---
*Every solver decision has a value, a place where that value is reduced to one bit or one integer, and a place where that bit picks what runs next. Moving the last of these from the CPU to the graph is the whole idea.*

### Three Kinds of Solver Decision

| Kind | Example | Graph construct | Typical value |
|---|---|---|---|
| Optional phase | Re-detect contacts if clipped count $\ge \gamma_e K$ | IF node (optionally with ELSE, CUDA 12.8+) | Integer counter from atomics |
| Loop exit | Iterate until all worlds converged or limit reached | WHILE node | Integer count of unconverged worlds |
| Choice among $n$ | Pick a solver path, a kernel variant or a retry policy | SWITCH node (CUDA 12.8+) | Small integer |

The table's constructs are the four conditional types NVIDIA documents: IF and WHILE in CUDA 12.4, IF with ELSE and SWITCH in 12.8 ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)).

### Four Places a Decision Can Be Made

| Where | How the value reaches it | What runs next | One graph per step? |
|---|---|---|---|
| Host, per iteration | Copy to pinned memory, synchronize the stream, read | Host launches kernels or a graph segment | No |
| Host, fixed schedule | Not at all; the schedule is decided before capture | Everything is recorded | Yes |
| Graph conditional node | A kernel calls `cudaGraphSetConditional(handle, value)` | The node runs its body graph, or not | Yes |
| Inside a kernel | Read directly | The same kernel continues or exits | Yes, but one kernel holds the whole loop ([[Megakernels]], [[GPU-Resident Task Schedulers]]) |

A fifth place, a kernel that launches the next graph from the device, is covered in [[CUDA Dynamic Parallelism and Device Graph Launch]]; it cannot be combined with conditional nodes, because device-launched graphs cannot contain them ([[GPU-Resident Control Loops]]).

### A Cost Model for One Time Step

Write one time step as

$$T_{\text{step}} = N\,c_{\text{it}} + D\,c_{\text{det}} + M\,c_{\text{dec}}$$

where $N$ is the number of solver iterations, $c_{\text{it}}$ the GPU time of one iteration, $D$ the number of collision detections, $c_{\text{det}}$ the cost of one detection plus bound computation, $M$ the number of decisions and $c_{\text{dec}}$ the cost of one decision. In plain words: time spent solving, plus time spent detecting, plus time spent deciding (this note's model).

| Policy | $D$ | $M\,c_{\text{dec}}$ |
|---|---|---|
| Fixed every $k$ (DAT) | $N/k$, whether needed or not | 0 |
| Adaptive, host decides (OGC as DAT reads it) | Only when needed | $N$ host round trips |
| Adaptive, IF node decides | Only when needed | $N$ one-thread kernels plus conditional nodes, all on the GPU |

The fixed schedule wins when detections are cheap or nearly always needed; the host-adaptive rule wins when detection is expensive and round trips are cheap relative to $c_{\text{it}}$; the IF node aims to get the adaptive $D$ without the round trips.

**Worked example (this note's arithmetic, DAT's own numbers).** In the scene of DAT's Figure 5, collision detection is 63.5% of total time, accumulating forces and Hessians 13.8%, truncation 12.8% and the rest 9.9% ([DAT](https://arxiv.org/html/2604.15513)). If an adaptive rule found that half of the scheduled detections were unnecessary and the decision itself were free, the step would shrink by $0.5 \times 63.5\% \approx 32\%$. Whether half is a realistic fraction is unmeasured: OGC reports detection at only about 10% of VBD time with its counter ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)), but on different scenes, hardware and contact code, so the two shares are not a like-for-like comparison.

## ***How We Got Here***
---
*Graphs started static, gained device-side launch, then gained GPU-evaluated branches and loops. Solver authors meanwhile wrote adaptive rules on the assumption that the host decides, and the first graph-first solver (DAT) chose a fixed schedule rather than a conditional node.*

```mermaid
timeline
    title Data-dependent control flow and CUDA graphs
    2018 : CUDA 10 graphs, static replay
    2022 : CUDA 12.0 device graph launch
    2023 : CUDA 12.3 capture into an existing graph
    2024 : CUDA 12.4 IF and WHILE nodes
         : RNN-T greedy decoding loops in WHILE nodes
    2025 : CUDA 12.8 ELSE and SWITCH
         : OGC adaptive re-detection counter
    2026 : DAT fixed every-5 schedule in one graph
         : MuJoCo Warp solver loops in WHILE nodes
         : PyTorch lowers cond and while_loop to conditional nodes
```

| When | What | Why it matters here | Source |
|---|---|---|---|
| 2018 | CUDA Graphs in CUDA 10: record once, replay without per-kernel launch cost | Any host decision splits a graph | [[CUDA Graphs]] |
| 2022 to 2023 | Device graph launch (CUDA 12.0); `cudaStreamBeginCaptureToGraph` (12.3) lets a stream capture fill a conditional body | Body graphs can be built by ordinary stream capture | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| 2024 | Conditional IF and WHILE nodes (CUDA 12.4), set by `cudaGraphSetConditional` in a kernel | The GPU can branch and loop inside a graph | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| Jun 2024 | Galvez, Bataev, Xu and Kaldewey wrap both loops of RNN-T greedy decoding in WHILE nodes; decoding of Parakeet RNN-T 1.1B 6.59x faster, end to end 2.51x on an A100 | First published "loop until done" workload moved off the host this way | [arXiv 2406.03791](https://arxiv.org/html/2406.03791v1) |
| 2025 | CUDA 12.8 adds IF with ELSE and SWITCH | Multi-way decisions without nesting IFs | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| Aug 2025 | OGC: counter of clipped vertices, re-detect at $\ge 0.01K$; bound computation "does not require CPU-GPU synchronization" | The safety check is GPU-only; the re-detection decision is the open question | [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| Apr 2026 | DAT: the counter "requires CPU involvement", so detect every 5 iterations and capture "a full simulation step in a single CUDA graph" | Picks the fixed schedule over a conditional node | [DAT](https://arxiv.org/html/2604.15513) |
| 2026 | MuJoCo Warp: `graph_conditional` option, default `True`, drives solver and line-search loops with `wp.capture_while` | A shipping simulator with data-dependent iteration counts inside one graph | [MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py) |
| Oct 2026 | PyTorch Conference poster: `torch.cond`, `torch.while_loop`, `torch.switch` lowered to IF, WHILE and SWITCH during capture; "numerical solvers that run until convergence" among the examples | Framework-level support for the same pattern | [Galvez and Bohnstingl](https://research.ibm.com/publications/shape-stable-dynamic-control-flow-in-pytorch-cuda-graphs) |

## ***How It Works***
---
*The recipe is always the same: reduce the decision to one integer on the device, have a one-thread kernel turn it into a conditional handle, and put the optional or repeated work into the conditional node's body. The details that matter are resetting counters, bounding loops and staying inside what a body may contain.*

### The Host-Readback Loop and What It Costs

The baseline, written the way most solvers start:

```python
for it in range(max_iters):
    solver_iteration()                        # several kernels
    truncate_and_count(n_clipped)             # atomic count on the GPU
    if n_clipped.numpy()[0] >= threshold:     # copy to host + wait: the GPU drains
        collision_detection(); compute_bounds()
        n_clipped.zero_()
```

Line by line:

- **`truncate_and_count`** writes the count with atomics, as in OGC's Algorithm 3 ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf); kernel in [[Per-Vertex Displacement Bounds Instead of Global CCD]]).
- **`n_clipped.numpy()`** has to wait for every queued kernel to finish and then copy 4 bytes. Until the host has the value, it cannot launch the next iteration, so the GPU's queue runs empty.
- **The `if`** happens on the CPU, so capture cannot record it: a graph would bake in whichever branch was taken during capture.

Warp's own fallback shows what the device-side version replaces: when `capture_while` is called outside a capture, it loops on the host, and each pass copies the condition into a pinned host buffer, calls `warp.synchronize_stream` and reads it ([Warp source, `capture_while`](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/_src/context.py)).

```mermaid
sequenceDiagram
    participant CPU
    participant GPU
    Note over CPU,GPU: Host decides each iteration
    CPU->>GPU: launch iteration kernels
    GPU-->>CPU: counter copied back (after a full drain)
    CPU->>CPU: compare with threshold
    CPU->>GPU: launch detection or next iteration
    Note over CPU,GPU: Graph decides each iteration
    CPU->>GPU: launch one step graph
    GPU->>GPU: iteration, set handle, IF node, iteration, ...
    GPU-->>CPU: step done
```

**What a round trip costs.** Two published measurements bracket it:

- In NVIDIA's RNN-T decoder before conditional nodes, the CPU copied a flag every inner iteration; the copy alone could take over 1 µs, launch gaps averaged about 5 µs against about 1 µs of kernel time, so the GPU was idle about 80% of the time ([Galvez et al.](https://arxiv.org/html/2406.03791v1)).
- In an NVIDIA forum test, a null kernel launch cost about 3.06 µs when queued and 49.57 µs with a synchronize after each, an extra 46.5 µs per round trip on that machine ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413); [[Kernel Launch Internals and Launch Overhead]]).

**Worked example (this note's arithmetic).** DAT's Table 1 lists Planar-DAT steps of 10 iterations at 0.4 ms on average for its gift-box scene and 12.6 ms for 200 layers of cloth, on an RTX PRO 6000 Blackwell ([DAT](https://arxiv.org/html/2604.15513)). One host decision per iteration is 10 round trips per step:

| Round trip | Added per step | Gift box (0.4 ms) | 200 cloth layers (12.6 ms) |
|---|---|---|---|
| 5 µs (RNN-T launch gap) | 50 µs | +12.5% | +0.4% |
| 46.5 µs (forum launch plus synchronize) | 465 µs | +116% | +3.7% |

In plain words: on a big scene the host check is noise, but on the small scenes that batched robot-learning and real-time uses run, it can double the step. The table also ignores the graph splitting: a step cut into ten segments pays ten graph launches instead of one ([[Kernel Launch Internals and Launch Overhead]]).

### DAT's Answer - a Fixed Schedule

DAT's step has no data-dependent branch at all: "The entire computation pipeline resides on the GPU without requiring CPU-GPU data transfer", and collision detection runs "at a fixed frequency of once every 5 solver iterations" ([DAT, Sec. 5.1](https://arxiv.org/html/2604.15513)). (Its convergence experiment in Sec. 5.2.3 detects every 20 iterations instead; the paper does not reconcile the two.)

Newton, which ships DAT, encodes the schedule as host-known integers. `CollisionFrequencyType.ITERATIONS` means "Before initialization, then immediately before iterations k, 2k, and so on" ([Newton `solver.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/solver.py)), and the VBD step loops `for iter_num in range(self.iterations)`, deciding with `(iter_num + 1) % freq == 0` ([Newton `solver_vbd.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py)). Because both numbers are Python integers known before capture, capturing the step simply records the detections at fixed positions in an unrolled loop.

What the fixed schedule gives up:

- **Detections that were not needed.** In a quiet scene few vertices touch their bounds, yet every fifth iteration rebuilds the contact set.
- **Detections that came too late.** In a violent scene vertices pin against their bounds after one or two iterations and stay clipped until the next scheduled detection; OGC notes that clipped vertices "can be truncated multiple times and cannot move any further" ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **A hand-tuned $k$.** Newton exposes it as `collision_frequency`; the right value depends on the scene.

### OGC's Counter as an IF Node

The decision needs only two pieces on the device: the counter OGC already has, and a kernel that turns it into a handle value.

```cuda
// One thread. Runs after truncate_and_count, before the IF node.
__global__ void decide_redetect(cudaGraphConditionalHandle h,
                                int* n_clipped, int threshold) {
    int n = *n_clipped;                          // atomics from the truncation kernel are done
    cudaGraphSetConditional(h, n >= threshold);  // 1: run the IF body (detection)
    *n_clipped = 0;                              // start counting afresh for the next iteration
}
```

Line by line:

- **`cudaGraphConditionalHandle h`**: the handle created on the host with `cudaGraphConditionalHandleCreate` and passed to the kernel as an argument; the IF node reads the same handle ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)).
- **`int n = *n_clipped`**: graph edges order this kernel after the truncation kernel, so every atomic increment is already visible ([[CUDA Memory Model and Atomics]]).
- **`n >= threshold`**: OGC's test, with `threshold` $= \lceil 0.01 K \rceil$ computed once on the host ([OGC, Algorithm 3](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **`cudaGraphSetConditional`**: the device-side call that sets the condition value the node will read ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)).
- **`*n_clipped = 0`**: whether OGC counts per iteration or since the last detection is a design choice; resetting here counts per iteration (this note's choice). A memset node would do the same.

In Warp, which Newton and MuJoCo Warp are written in, the same structure needs no handle plumbing, because `wp.capture_if` takes an `int32` array and turns its first element into the node's condition ([Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_if.html)):

```python
@wp.kernel
def decide(n_clipped: wp.array[int], threshold: int, flag: wp.array[int]):
    flag[0] = wp.where(n_clipped[0] >= threshold, 1, 0)   # one thread
    n_clipped[0] = 0

def redetect():
    collision_detection()        # range queries, atomic minima
    compute_bounds()             # b_v per vertex, x_prev = x

with wp.ScopedCapture() as cap:                 # one graph for the whole step
    for it in range(iterations):                # unrolled at capture time
        vbd_iteration()
        truncate_and_count(n_clipped)
        wp.launch(decide, dim=1, inputs=[n_clipped, threshold, flag])
        wp.capture_if(flag, on_true=redetect)   # becomes an IF node
```

Line by line:

- **`decide`** is the Python twin of the CUDA kernel above; `wp.where` picks 1 or 0.
- **`redetect`** is an ordinary function; during capture its launches are recorded into the IF node's body graph rather than the main graph.
- **`for it in range(iterations)`** still runs on the host, but only at capture time: the graph holds `iterations` copies of the iteration and of the IF node.
- **`wp.capture_if(flag, on_true=redetect)`** inserts the conditional node; at replay, the body runs only if `flag[0]` is non-zero. Outside a capture, the same call reads `flag` back to the host and branches there (this note's reading of Warp's source, where `capture_while` does exactly that).

The decision now costs one single-thread kernel and one conditional node per iteration, both on the GPU. NVIDIA publishes no overhead figure for a conditional node ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)); expect it to be of the order of an extra small kernel inside a graph (this note's estimate, not a measurement).

### Convergence Loops as a WHILE Node - MuJoCo Warp

MuJoCo Warp is the clearest shipping example of a solver that loops on the GPU until done. Its solver context holds a one-element counter `nsolving` of worlds still iterating. The iteration kernel, at the end of each pass, tests every world: `done` if the improvement or gradient is below `tolerance`, `stop` if done or the iteration count reached `opt_iterations`; a stopping world sets its `done` flag and does `wp.atomic_add(nsolving_out, 0, -1)` ([MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)). The outer loop is then

```python
elif m.opt.iterations != 0 and m.opt.graph_conditional:
    wp.capture_while(nsolving, while_body=_solver_iteration, m=m, d=d, ctx=ctx, nsolving=nsolving)
else:
    for _ in range(m.opt.iterations):
        _solver_iteration(m, d, ctx, nsolving)
```

Line by line:

- **`m.opt.graph_conditional`** is a model option, "flag to use cuda graph conditional" ([MJWarp `types.py`](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/types.py)), set to `True` by default ([MJWarp `io.py`](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py)).
- **`wp.capture_while(nsolving, ...)`** repeats `_solver_iteration` while `nsolving[0] != 0`. The source comment explains that the counter "becomes 0 when all worlds are converged", and that at the iteration limit all worlds are marked converged "to avoid an infinite loop".
- **The `else` branch** runs a fixed `opt.iterations` passes; the comment says it "is mostly for when JAX is used as it is currently not compatible with CUDA graph conditional". There every kernel starts with `if ctx_done_in[worldid]: return`, so converged worlds are masked rather than removed ([[Masked and Early-Exit Batched Solvers]]).

The same pattern drives its line search, with one twist: each pass of the body first zeroes a second counter, `cap_ls_nsolving`, and the zoom kernel then adds 1 for every world whose line search is not finished, so the WHILE node sees a fresh count each pass and stops when it is 0 ([MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)). Warp itself places the condition test after the body: during capture it appends a kernel that copies the array value into the handle at the end of the body graph ([Warp source](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/_src/context.py)), and its docs say the condition is read "once everything the body recorded has completed" ([Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_while.html)).

The user-facing effect, in MJWarp's own docs: "each world early-exits on the world solver", so the `iterations` and `ls_iterations` limits "have comparatively less impact on performance" than in MJX, where they are "key for controlling simulation performance" ([MJWarp docs](https://mujoco.readthedocs.io/en/latest/mjwarp/)). One limit stays: the WHILE node runs until the *last* world is done, so with thousands of worlds the batch still iterates as long as its slowest member; MJWarp's per-world `done` return keeps the finished worlds cheap, not free.

### Putting Both in One Step Graph

Combining the two gives an OGC-style step with no host decisions (this note's design; no published code does exactly this as of December 2026):

```mermaid
flowchart TD
    S["Step graph start: init kernels, first detection, bounds"] --> W{"WHILE: active != 0"}
    W -->|"body"| I["Solver iteration kernels (VBD colors or Newton step)"]
    I --> T["Truncate and count clipped vertices (atomics)"]
    T --> D["decide kernel: flag = count >= 0.01 K; count = 0"]
    D --> F{"IF flag"}
    F -->|"yes"| R["Collision detection + per-vertex bounds"]
    F -->|"no"| C
    R --> C["Convergence and limit check: set active = not converged and iter < max"]
    C --> W
    W -->|"active == 0"| V["Velocity update, end of step"]
```

- **Nesting.** A WHILE body may contain an IF node; nesting "applies recursively" ([NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)). Warp's API adds a restriction for one form only: a pre-captured `Graph` passed as a body "must not itself contain" `capture_if()` or `capture_while()` ([Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_if.html)); a callback body is captured in place.
- **Alternative without WHILE.** Keep the iteration count fixed and unroll it at capture, with only the IF node per iteration, as in the Warp snippet above. That keeps DAT's predictable step length and adds only the adaptive detection.
- **Where convergence enters.** A global "converged" test needs a reduction over all vertices (a residual norm) before the check kernel; MJWarp avoids a separate reduction by counting worlds with atomics. A reduction kernel adds one more node per iteration ([[Parallel Reduction and Scan]]).

### Rules That Keep the Graph Correct

| Rule | Why | Source |
|---|---|---|
| Give every WHILE a hard iteration limit inside the check kernel | A condition that never reaches 0 hangs the stream with no host to stop it | MJWarp marks all worlds converged at the limit ([source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)) |
| Set a default value on the handle, or set it before the node | A handle can be given an initialization "applied at each start of the graph"; NVIDIA's WHILE example uses 1 so the loop runs at least once | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| Reset counters in the graph (memset node or the decide kernel) | A replayed graph or a repeated body sees the last count otherwise; MJWarp zeroes its line-search counter at the start of each body pass | [MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py) |
| Bodies hold only kernel, empty, child, memset, memcpy and conditional nodes; no dynamic-parallelism or cooperative kernels | Grid-wide sync kernels from [[Cooperative Groups]] cannot sit inside a conditional | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| Keep memory allocation out of separately captured bodies; no copies to pageable host memory | Warp rejects both in conditional bodies | [Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_if.html) |
| Don't plan on device-side launch of the step graph | Device-launched graphs cannot contain conditional nodes | [[GPU-Resident Control Loops]] |
| Make the decision value reproducible | Integer counts from atomics are order-independent; a float residual compared with a tolerance can flip between runs and change the iteration count | [[Deterministic Control Flow from Floating-Point Reductions]] |
| All kernels in one context; copies on memory the node's context can reach | Stated restriction of conditional nodes | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |

## ***Where It Is Now***
---
*As of December 2026, conditional nodes are mature in CUDA and exposed in Warp, cuda.core and PyTorch; MuJoCo Warp uses them by default for solver loops; the penetration-free cloth solvers that raised this question still run detection on a fixed schedule.*

| System | Decision | How it is made (Dec 2026) | Source |
|---|---|---|---|
| CUDA runtime | IF, IF/ELSE, WHILE, SWITCH | Device-set handles, since 12.4 and 12.8 | [NVIDIA](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes) |
| cuda.core (Python) | `WhileNode`, `IfNode`, `SwitchNode` | Built from `GraphDefinition.create_condition()` | [cuda.core 1.3.0](https://nvidia.github.io/cuda-python/cuda-core/1.3.0/generated/cuda.core.graph.WhileNode.html) |
| NVIDIA Warp | `wp.capture_if`, `wp.capture_while` | Conditional nodes in capture (CUDA 12.4+); host readback with pinned copy and sync outside capture | [Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_while.html); [source](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/_src/context.py) |
| MuJoCo Warp | Solver iterations, line search | `capture_while` on unsolved-world counters; fixed loop for JAX | [MJWarp source](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py) |
| Newton `SolverVBD` (DAT) | When to detect contacts | Host-known `collision_frequency` and `CollisionFrequencyType`; fixed in the graph | [Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py) |
| OGC reference method | When to detect contacts | Counter of clipped vertices, threshold $0.01K$ | [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| PyTorch | `torch.cond`, `torch.while_loop`, `torch.switch` | Lowered to IF, WHILE, SWITCH during capture (Oct 2026 poster) | [Galvez and Bohnstingl](https://research.ibm.com/publications/shape-stable-dynamic-control-flow-in-pytorch-cuda-graphs) |
| NeMo RNN-T decoding | Emit another label or advance a frame | Two nested WHILE loops | [arXiv 2406.03791](https://arxiv.org/html/2406.03791v1) |

- **The gap DAT left.** DAT's reason for the fixed schedule is the host round trip and graph structure; a conditional node removes both. This run found no paper or code that tries OGC's counter inside a graph, so whether adaptive detection beats every-5 in practice is unmeasured.
- **Iteration count is now cheap to make adaptive.** MuJoCo Warp's docs say iteration limits matter less for performance than in MJX because worlds exit early ([MJWarp docs](https://mujoco.readthedocs.io/en/latest/mjwarp/)), which is the payoff this note is about.
- **Frameworks are the bottleneck, not CUDA.** MJWarp keeps a fixed-iteration path because JAX does not support conditional nodes in its path ([MJWarp source comment](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py)); PyTorch's lowering of `torch.cond` and `torch.while_loop` to conditional nodes was presented in October 2026.

## ***Trade-offs & Open Problems***
---
*A conditional node buys adaptivity without the host, but it hides the decision inside a graph that is harder to profile, has a restricted body, and still makes a whole batch wait for its slowest member.*

| Approach | Gains | Costs |
|---|---|---|
| Host decides each iteration | Any logic, any API, easy to debug | One round trip per decision; graph split into segments; small scenes hurt most |
| Fixed schedule (DAT) | One graph, predictable step time, no extra kernels | Wasted or late detections; $k$ tuned per scene |
| IF node per iteration | Adaptive detection, one graph | Extra one-thread kernel and node per iteration; body restrictions; unmeasured overhead |
| WHILE node to convergence | Iterations stop when done; one graph | Step time varies; needs a hard limit; batch waits for slowest world |
| Persistent kernel loop | Lowest decision cost | One kernel for all phases; no libraries; occupancy fixed ([[Megakernels]]) |

- **Unpredictable step time.** A WHILE node makes the step as long as the data requires; real-time and lockstep multi-GPU setups may prefer DAT's fixed length, or a WHILE with a tight limit.
- **Observability.** A host loop can log the count every iteration; inside a graph, the count must be written to a buffer and read after the step ([[Profiling with Nsight Compute and Nsight Systems]]).
- **Benchmarking.** Timing a graph with data-dependent loops measures the data as much as the code; fix the scene and seed, and report iteration counts with times ([[Benchmarking GPU Kernels Correctly]]).
- **Per-world decisions in batched simulators.** A single IF decides for every world; adaptive detection per world needs either detection that skips worlds by flag (masking) or compaction of the worlds that need it ([[Masked and Early-Exit Batched Solvers]]).
- **Open: overhead of a conditional node.** NVIDIA publishes no figure, and neither do Warp, MJWarp or the RNN-T paper for the node alone (the RNN-T paper reports whole-decoder speedups).
- **Open: the adaptive vs fixed trade-off for contact detection.** OGC's threshold $\gamma_e = 0.01$ and DAT's $k = 5$ were each picked by their authors; nobody has run both in the same code on the same scenes (this note's reading of both papers).
- **Open: device-launched graphs with conditionals.** Device graph launch and conditional nodes still do not compose ([[GPU-Resident Control Loops]]), which matters for solvers driven by a GPU-resident scheduler.

## ***Resources***
---
*The OGC and DAT papers state the two detection policies; NVIDIA's blog defines conditional nodes; Warp's and MuJoCo Warp's source show the pattern in shipping code.*

- [Chen et al., Offset Geometric Contact (ACM TOG 44(4), 2025)](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): Algorithm 3, $\gamma_e = 0.01$, detection share of time.
- [Chen, Hsu, Ayman and Macklin, Divide and Truncate (arXiv 2604.15513)](https://arxiv.org/html/2604.15513): fixed every-5 schedule, single-graph step, Table 1 timings, Figure 5 breakdown.
- [NVIDIA, Dynamic Control Flow in CUDA Graphs with Conditional Nodes](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes): IF, WHILE, ELSE, SWITCH, handles, body restrictions.
- [Warp `capture_while`](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_while.html) and [`capture_if`](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.capture_if.html) docs; [Warp `context.py`](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/_src/context.py) for the host fallback and the inserted set-condition kernel.
- MuJoCo Warp source: [solver.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/solver.py), [types.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/types.py), [io.py](https://raw.githubusercontent.com/google-deepmind/mujoco_warp/main/mujoco_warp/_src/io.py); [MJWarp docs](https://mujoco.readthedocs.io/en/latest/mjwarp/).
- Newton source: [solver_vbd.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py), [solver.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/solver.py) (`CollisionFrequencyType`).
- [Galvez, Bataev, Xu and Kaldewey, Speed of Light Exact Greedy Decoding for RNN-T (arXiv 2406.03791)](https://arxiv.org/html/2406.03791v1): host readback cost and WHILE-node speedups.
- [Galvez and Bohnstingl, Shape-Stable Dynamic Control Flow in PyTorch CUDA Graphs (PyTorch Conference 2026)](https://research.ibm.com/publications/shape-stable-dynamic-control-flow-in-pytorch-cuda-graphs).
- [cuda.core `WhileNode`](https://nvidia.github.io/cuda-python/cuda-core/1.3.0/generated/cuda.core.graph.WhileNode.html): the Python graph API.
- [NVIDIA forums, measuring kernel launch latency](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413): launch with and without synchronize.

## ***Related Notes***
---
*The graph notes explain the machinery, the solver notes explain the decisions, and the batching notes explain what happens when many problems share one loop.*

- [[CUDA Graphs]] — Capture, replay and conditional nodes in general.
- [[GPU-Resident Control Loops]] — WHILE nodes that never end, device graph launch, persistent loops.
- [[Kernel Launch Internals and Launch Overhead]] — What a launch and a synchronize cost.
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — The device-launch alternative and why it does not mix with conditionals.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — OGC's bounds, truncation kernel and 1% rule.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — DAT's planes and its fixed schedule.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The VBD iterations inside the loop.
- [[Masked and Early-Exit Batched Solvers]] — Masking, compaction and where the stop test runs.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Keeping a convergence decision reproducible.
- [[Batched Adaptive ODE Solvers on GPUs]] — Step accept and reject decisions per instance.
- [[Krylov Solvers on GPUs]] — Residual-based stopping.
- [[Megakernels]] — Keeping the whole loop inside one kernel instead.
- [[GPU-Resident Task Schedulers]] — Device-side dependency decisions.
- [[Persistent Kernels and Stream-K]] — Kernels that loop without returning to the host.
- [[Cooperative Groups]] — Grid-sync kernels, which conditional bodies cannot hold.
- [[CUDA Memory Model and Atomics]] — Why the decide kernel sees every increment.
- [[Parallel Reduction and Scan]] — Building a convergence norm on the device.
- [[Profiling with Nsight Compute and Nsight Systems]] — Seeing inside a graph.
- [[Benchmarking GPU Kernels Correctly]] — Timing graphs whose length depends on data.
