---
tags:
  - gpu-programming
  - kernels
  - optimization
  - task-scheduling
  - persistent-kernels
  - megakernels
  - dag
status: complete
sources:
  - https://www.osti.gov/biblio/1430605-juggler-dependence-aware-task-based-execution-framework-gpus
  - https://researchr.org/publication/BelviranliLVB18
  - https://engineering.purdue.edu/tgrogers/publication/yeh-ppopp-2017/yeh-ppopp-2017.pdf
  - https://weifengliu-ssslab.github.io/assets/papers/2016-liu-sptrsv.pdf
  - https://cs.ucr.edu/~ajaha004/files/BlockMaestro.pdf
  - https://bibbase.org/network/publication/abdolrashidiu-esfeden-jahanshahiu-singhu-abughazaleh-wongb-isca21blockmaestroenablingprogrammertransparenttaskbasedexecutioningpusystems-2021
  - https://www.sandia.gov/research/publications/details/kokkos-task-dag-capabilities-2017-09-01/
  - https://kokkos.org/kokkos-core-wiki/API/core/Task-Parallelism.html
  - https://devblogs.microsoft.com/directx/d3d12-work-graphs/
  - https://developer.nvidia.com/blog/advancing-gpu-driven-rendering-with-work-graphs-in-direct3d-12
  - https://microsoft.github.io/DirectX-Specs/d3d/WorkGraphs.html
  - https://gpuopen.com/learn/gpu-workgraphs-mesh-nodes-vulkan/
  - https://coburggraphicslab.github.io/publication/Kuth24RPG.html
  - https://arxiv.org/pdf/2604.05982
  - https://arxiv.org/html/2604.13327v1
  - https://proceedings.mlsys.org/paper_files/paper/2026/hash/53d3f45797970d323bd8a0d379c525aa-Abstract-Conference.html
  - https://arxiv.org/html/2512.22219v1
  - https://arxiv.org/pdf/2605.03190
  - https://arxiv.org/pdf/2604.15379
  - https://arxiv.org/pdf/2611.00495
  - https://arxiv.org/html/2504.07004v1
  - https://arxiv.org/abs/2112.00132
  - https://arbook.icg.tugraz.at/schmalstieg/Schmalstieg_286.pdf
  - https://escholarship.org/uc/item/9r15d4zk
  - https://www.together.ai/blog/road-to-together-compiler
  - https://arxiv.org/pdf/2604.07609
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Task Graph on the Device|A Task Graph on the Device]]
    - [[#Wait-on-Counter vs Trigger-Ready|Wait-on-Counter vs Trigger-Ready]]
    - [[#Static, Dynamic and Growing Graphs|Static, Dynamic and Growing Graphs]]
    - [[#What the Scheduler Must Guarantee|What the Scheduler Must Guarantee]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Count-Down DAG Executor in CUDA|A Count-Down DAG Executor in CUDA]]
    - [[#Ready Queues and Who Pops Them|Ready Queues and Who Pops Them]]
    - [[#Spawning and Joining - Fork-Join on the GPU|Spawning and Joining: Fork-Join on the GPU]]
    - [[#Host-Fed Task Tables - Pagoda|Host-Fed Task Tables: Pagoda]]
    - [[#Event Tensors - Dependencies as Indexed Counters|Event Tensors: Dependencies as Indexed Counters]]
    - [[#Hierarchical Scheduling on Multi-Die GPUs|Hierarchical Scheduling on Multi-Die GPUs]]
    - [[#Hardware and Driver Schedulers - Work Graphs and BlockMaestro|Hardware and Driver Schedulers: Work Graphs and BlockMaestro]]
    - [[#When It Beats CUDA Graphs|When It Beats CUDA Graphs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A GPU-resident task scheduler runs a dependency graph (a DAG) of small tasks from inside one persistent kernel: blocks pull ready tasks from a queue in GPU memory, and finishing a task decrements its successors' dependency counters, so the CPU and the kernel boundary drop out of the loop. It wins when tasks are short, dependencies are partial or data-dependent, and the graph changes from run to run.*

- **The idea:** treat the GPU like a small multiprocessor running a task runtime. Each task is a descriptor (what op, which tile); each task has an **in-degree counter** (how many predecessors are unfinished); a **ready queue** holds tasks whose counter reached zero; resident blocks act as workers that pop, run and release. It is the scheduler half of a [[Megakernels|megakernel]] and the on-device cousin of host runtimes such as StarPU and PaRSEC ([[Task-Based Runtimes for Dense Linear Algebra]]).
- **Two styles of dependency:** *wait-on-counter* (every task has a fixed slot and spins until its inputs are ready; static megakernels) and *trigger-ready* (the last predecessor pushes the successor into a ready queue; Juggler, MPK's dynamic tasks, Event Tensor's dynamic mode, GTaP's joins). The second never parks a worker on a task that is not ready, at the price of a shared queue.
- **Why bother:** a host launch costs microseconds, a device-side graph launch about 2 µs on an H100 ([Blink](https://arxiv.org/pdf/2604.07609)), and even a [[CUDA Graphs]] kernel boundary about 1.05 µs ([Together AI](https://www.together.ai/blog/road-to-together-compiler)). Kernels that run for a few microseconds lose a large share of their time to that, and a kernel boundary is a full barrier even when a consumer needs only one producer tile.
- **History:** sync-free sparse triangular solve (2016, a DAG of rows with in-degree counters), Pagoda (2017, host-fed narrow tasks), Juggler (2018, OpenMP task DAGs run by an in-GPU runtime), Kokkos tasking (2017 to its 2025 removal), BlockMaestro (ISCA 2021, hardware dependency counters), D3D12 Work Graphs (2024, the first vendor-supported GPU-driven task graph), then the 2025 to 2026 megakernel wave.
- **Where it is now (Nov 2026):** compiler-generated schedulers for LLM inference (MPK at OSDI 2026, Event Tensor at MLSys 2026, VDCores), chiplet-aware ones on AMD MI350 (FLEET), and general fork-join on the GPU (GTaP). A November 2026 study warns that much of a persistent scheduler's apparent win can be matched by separate kernels with [[Programmatic Dependent Launch]], and that workers often sit idle waiting for dependencies.

## ***The Problem***
---
*The GPU's native scheduling unit is the kernel, and kernels are coarse, ordered and launched from outside. Many real workloads are graphs of small tasks with partial, data-dependent dependencies, and the kernel model forces them into barriers and round trips.*

Three mismatches recur:

| Mismatch | What the kernel model forces | Example |
|---|---|---|
| **Granularity** | A dependency between two ops is a full barrier between two kernels, even if each consumer tile needs one producer tile | Split-K reduction, an attention head waiting for its own QKV slice, a sparse triangular solve row waiting for a few earlier rows |
| **Latency** | Each boundary pays launch, prologue and tail; tiny kernels are dominated by it | LLM decode at batch 1, where "each kernel launch typically incurs 5-10 μs of latency, while the fastest kernels may complete in 2 μs" ([Event Tensor](https://arxiv.org/html/2604.13327v1)) |
| **Dynamism** | The graph's shape depends on data the CPU has not seen yet, so either the host waits for it or the graph is padded to the worst case | MoE routing, recursive algorithms, graph traversal, procedural geometry |

The sparse triangular solve shows the cost of the barrier view clearly. A level-set solver groups rows into levels and runs a barrier between levels; on the `hollywood-2009` matrix that means 82,735 runtime synchronizations. Replacing the levels with per-row in-degree counters gave 2.69x on that matrix and 2.3x on average over cuSPARSE on a GTX Titan X, and the counter setup was on average 43.7x cheaper than cuSPARSE's level analysis ([Liu et al., Euro-Par 2016](https://weifengliu-ssslab.github.io/assets/papers/2016-liu-sptrsv.pdf)). That is a GPU-resident task scheduler in miniature ([[Sparse Triangular Solve Kernels]]): the DAG is the matrix, the tasks are rows, and the "scheduler" is the order in which blocks are dispatched.

The alternatives each cover part of the problem. [[CUDA Graphs]] remove CPU launch cost but keep kernel-granular barriers and a fixed shape (conditional nodes add loops and branches, not data-sized fan-out). [[Programmatic Dependent Launch]] overlaps one kernel's prologue with the previous one's tail. [[CUDA Dynamic Parallelism and Device Graph Launch|Device-side launch]] handles data-sized work but still costs microseconds per launch. A GPU-resident scheduler is what remains when tasks are too small and too dynamic for any of these.

## ***Foundations***
---
*A device-side scheduler has four parts: task descriptors, dependency state, a ready set and resident workers. The design choices are how a task becomes ready, whether the graph is fixed or grows, and how the runtime avoids deadlocking on a GPU that promises little about forward progress.*

### A Task Graph on the Device

```mermaid
flowchart LR
    subgraph Mem["Global memory"]
        D["Task descriptors<br/>(op, args, successor list)"]
        C["In-degree counters<br/>(one per task or per event)"]
        Q["Ready queue<br/>(task ids)"]
    end
    subgraph SMs["Resident workers (one block or warp per slot)"]
        W1["Worker"] 
        W2["Worker"]
        W3["Worker"]
    end
    Q -- "pop" --> W1
    Q -- "pop" --> W2
    W1 -- "run op, then decrement successors" --> C
    C -- "counter hits 0: push" --> Q
    D -. "read on pop" .-> W2
    W3 -. "idle: poll queue" .-> Q
```

- **Task descriptor.** A small struct: opcode, arguments (layer, tile, pointers), and where its successors are. Cohere's megakernel uses 32 int32 fields per instruction ([[Megakernels]]).
- **Dependency state.** Usually one integer per task initialized to its number of predecessors, or one per *event* shared by many tasks (Event Tensor, MPK).
- **Ready set.** A queue (global, per-SM, per-warp, or hierarchical) of tasks whose dependencies are met.
- **Workers.** A persistent grid sized to what fits on the GPU at once ([[Persistent Kernels and Stream-K]]). The worker unit is a block, a warp or a single thread, depending on task size ([[Work Stealing and Dynamic Load Balancing]] covers granularity).

### Wait-on-Counter vs Trigger-Ready

The single most important design choice is *who waits*.

| | Wait-on-counter | Trigger-ready |
|---|---|---|
| **How a task starts** | It already sits in a worker's list; the worker spins until the task's input counters reach their targets | It is pushed into a ready queue only when its last predecessor finishes; workers pop only ready tasks |
| **Producer's job** | Increment a counter (release) | Decrement successors' counters; whoever brings one to zero enqueues it |
| **Worker idle time** | A worker can be parked on a task that is not ready while other ready work exists | Workers never hold unready tasks |
| **Shared hot spots** | None beyond the counters | The queue's head and tail |
| **Order needed for safety** | Each per-SM list must be in a dependency-consistent order, or an SM waits on itself | Acyclic graph is enough |
| **Used by** | Hazy Research and Cohere megakernels; Event Tensor and MPK static tasks; sync-free SpTRSV | Juggler; MPK's just-in-time tasks; Event Tensor dynamic mode; GTaP joins; Atos-style queues |

Event Tensor states both halves of the same primitive directly: "notify() performs an atomic decrement, while wait() spin-waits for the counter to reach zero", and in dynamic scheduling a trigger pushes dependent tasks into the ready queue ([Event Tensor](https://arxiv.org/html/2604.13327v1)).

### Static, Dynamic and Growing Graphs

- **Static graph, static placement.** The host (or a compiler) builds the DAG and assigns every task to a worker ahead of time. Cheapest at run time; balance depends on how good the plan is.
- **Static graph, dynamic placement.** The DAG is fixed but tasks go to whichever worker is free. Absorbs jitter and data-dependent task lengths.
- **Growing graph.** Tasks create tasks at run time: recursion (fork-join), frontier expansion, MoE routing, procedural geometry. The runtime now also needs memory for new task records and a termination test ([[Work Stealing and Dynamic Load Balancing]] covers termination for queues).

### What the Scheduler Must Guarantee

1. **Visibility.** A producer's data must be visible before its counter update is, and a consumer must not read before it observes that update: release on the producer's atomic, acquire on the consumer's ([[CUDA Memory Model and Atomics]]).
2. **Progress.** A worker that spins on a counter or an empty queue is safe only if the task that will satisfy it is guaranteed to run. CUDA guarantees co-residency only for cooperative launches ([[Cooperative Groups]], [[Forward Progress and Inter-Block Synchronization]]). Sync-free SpTRSV avoids this by relying on blocks being dispatched in ascending order, so every row a waiting warp depends on "has already been launched" ([Liu et al.](https://weifengliu-ssslab.github.io/assets/papers/2016-liu-sptrsv.pdf)).
3. **Bounded memory.** Queues, task records and counters are preallocated. GTaP aborts with a structured error when capacity is exceeded ([GTaP](https://arxiv.org/pdf/2604.05982)); Kokkos allocated from "a bounded pool of memory" ([Sandia, 2017](https://www.sandia.gov/research/publications/details/kokkos-task-dag-capabilities-2017-09-01/)).
4. **Exactly-once release.** A counter must reach zero exactly once, from the right producers. A stray extra decrement releases a task early; a missing one deadlocks it ([[Megakernels]] quotes Cohere on this trap).

## ***How We Got Here***
---
*The ideas came from four directions at once: graphics (persistent threads and task megakernels), sparse linear algebra (dependency counters instead of level barriers), HPC task runtimes moving onto the device, and architecture research putting dependency tracking into the block scheduler. LLM inference made them mainstream in 2025 and 2026.*

```mermaid
timeline
    title Scheduling task graphs on the GPU itself
    2009-2010 : Persistent threads with an atomic ray pool : Tzeng, Patney, Owens task stealing and donation
    2014 : Whippletree task megakernel
    2016 : Sync-free sparse triangular solve
    2017 : Pagoda narrow-task runtime : Kokkos task DAG on GPUs
    2018 : Juggler OpenMP task DAGs in an in-GPU runtime
    2021 : BlockMaestro hardware dependency counters (ISCA)
    2022 : Atos task scheduler for graph analytics
    2024 : D3D12 Work Graphs released : Vulkan mesh nodes (experimental)
    2025 : Hazy megakernels : Cypress task model compiled statically : Kokkos tasking deprecated in 4.5
    2026 : GTaP fork-join : FLEET chiplet tasks : VDCores : Event Tensor and MPK : residency study
```

- **2009 to 2014, graphics.** Persistent threads pulled rays from an atomic pool; Tzeng, Patney and Owens compared shared queues, stealing and donation for warp-sized tasks ([HPG 2010](https://escholarship.org/uc/item/9r15d4zk)); Whippletree ran recursive procedures as tasks in one megakernel with per-procedure queues, up to 4x faster than one kernel per stage ([Steinberger et al., 2014](https://arbook.icg.tugraz.at/schmalstieg/Schmalstieg_286.pdf)). The queue mechanics are in [[Work Stealing and Dynamic Load Balancing]].
- **2016, counters replace levels.** Liu, Li, Hou and Vinter's synchronization-free SpTRSV gave each row an in-degree counter, decremented atomically by predecessors, and let each warp spin only on its own counter ([Euro-Par 2016](https://weifengliu-ssslab.github.io/assets/papers/2016-liu-sptrsv.pdf); [[Sparse Linear Algebra on GPUs]]).
- **2017, narrow tasks.** Pagoda ran a persistent "MasterKernel" as an OS-like daemon so the CPU could spawn many tasks of under 500 threads: 1.51x over CUDA HyperQ and 1.69x over the earlier GeMTC scheduler on a Maxwell Titan X ([Yeh et al., PPoPP 2017](https://engineering.purdue.edu/tgrogers/publication/yeh-ppopp-2017/yeh-ppopp-2017.pdf)).
- **2017, a portable task DAG.** Sandia's Kokkos added a "Production Portable Dynamic Task DAG Capability" whose scheduler ran on CPUs and "an NVIDIA GPU", with tasks and dependencies created and destroyed during execution ([Edwards and Ibanez, 2017](https://www.sandia.gov/research/publications/details/kokkos-task-dag-capabilities-2017-09-01/)).
- **2018, OpenMP tasks on the device.** Juggler (Belviranli et al., ORNL) took OpenMP 4.5 task programs and ran them through an in-device runtime, "eliminating the need for kernel-wide global synchronization": up to 31% faster than global-barrier versions on a Tesla P100 ([PPoPP 2018](https://www.osti.gov/biblio/1430605-juggler-dependence-aware-task-based-execution-framework-gpus); [researchr](https://researchr.org/publication/BelviranliLVB18)).
- **2021, hardware help.** BlockMaestro analyzed each thread block's read and write sets at JIT time and added a Parent Counter Buffer to the block scheduler, so a child block became eligible when its parent count reached zero: 51.76% average and up to 2.92x on data-dependent benchmarks ([ISCA 2021](https://cs.ucr.edu/~ajaha004/files/BlockMaestro.pdf); [venue](https://bibbase.org/network/publication/abdolrashidiu-esfeden-jahanshahiu-singhu-abughazaleh-wongb-isca21blockmaestroenablingprogrammertransparenttaskbasedexecutioningpusystems-2021)).
- **2022, graph analytics.** Atos ran BFS, PageRank and [[Parallel Graph Coloring, MIS and Matching on GPUs|coloring]] as relaxed-dependency tasks from a single shared queue ([Chen et al., ICPP 2022](https://arxiv.org/abs/2112.00132)).
- **2024, vendors ship one.** D3D12 Work Graphs left preview in March 2024: shader nodes "request invocations of other nodes" and the system schedules them, with no CPU round trip ([Microsoft](https://devblogs.microsoft.com/directx/d3d12-work-graphs/)). AMD added mesh nodes to its experimental Vulkan extension in October 2024 ([GPUOpen](https://gpuopen.com/learn/gpu-workgraphs-mesh-nodes-vulkan/)).
- **2025 to 2026, LLM inference.** Megakernels made the scheduler the main event ([[Megakernels]]); compilers began emitting schedulers (MPK, Event Tensor), and general-purpose runtimes returned (GTaP). Meanwhile Kokkos removed its tasking API: "Deprecated since Kokkos 4.5, removed in Kokkos 5.0" ([Kokkos wiki](https://kokkos.org/kokkos-core-wiki/API/core/Task-Parallelism.html)).

## ***How It Works***
---
*All designs share one loop (claim a ready task, run it, release its successors), and differ in where the ready set lives, who is allowed to push, and how much of the graph is known in advance. The sections below build the basic loop, then walk through the main variants.*

### A Count-Down DAG Executor in CUDA

This is the smallest complete trigger-ready scheduler: a fixed DAG of `n` tasks, one block per worker, and a queue with exactly `n` slots because each task is enqueued exactly once. The host fills `slot[0..r-1]` with the tasks that have no predecessors, sets `*tail = r`, sets every other slot to `-1`, and initializes `indeg[i]` to task `i`'s number of predecessors.

```cpp
#include <cuda/atomic>
using cuda::atomic_ref; using cuda::thread_scope_device;

struct Task { int op, arg, succ_begin, succ_end; };

__global__ void run_dag(const Task* tasks, const int* succ, int n,
                        int* indeg, int* slot, int* head, int* tail) {
  __shared__ int id;
  for (;;) {
    if (threadIdx.x == 0) {
      int h = atomicAdd(head, 1);                    // take a ticket
      if (h >= n) id = -1;                           // every task is claimed
      else {
        atomic_ref<int, thread_scope_device> s(slot[h]);
        int v;
        while ((v = s.load(cuda::memory_order_acquire)) < 0)
          __nanosleep(64);                           // wait for slot h to be filled
        id = v;
      }
    }
    __syncthreads();
    if (id < 0) return;
    Task t = tasks[id];
    run_op(t.op, t.arg);                             // whole block does the work
    __syncthreads();
    if (threadIdx.x == 0) {
      __threadfence();                               // publish the block's writes
      for (int k = t.succ_begin; k < t.succ_end; ++k) {
        int c = succ[k];
        atomic_ref<int, thread_scope_device> d(indeg[c]);
        if (d.fetch_sub(1, cuda::memory_order_acq_rel) == 1) {   // last parent
          int pos = atomicAdd(tail, 1);
          atomic_ref<int, thread_scope_device>(slot[pos])
              .store(c, cuda::memory_order_release);
        }
      }
    }
    __syncthreads();                                 // id is reused next round
  }
}
```

Line by line, in plain words:

- `Task` is the descriptor: which operation, its argument (say a tile index), and the range of its successors in the flat `succ` array (a CSR-style adjacency list).
- `atomicAdd(head, 1)` hands each worker a **ticket**: the next queue position it will consume. Tickets are strictly increasing, so the queue is FIFO and no two workers get the same task.
- `h >= n` means all `n` positions have been handed out, so this worker has nothing left to do and exits. Because the DAG is acyclic and every task is enqueued exactly once, positions `0..n-1` will all eventually be filled, so no separate termination counter is needed.
- The `while` loop waits for slot `h` to be **published**. Separating "reserve a position" (`tail`) from "publish the value" (the store into `slot`) is how the queue avoids a consumer reading a half-written entry. `__nanosleep(64)` backs off so a waiting thread does not hammer L2.
- The first `__syncthreads()` lets the whole block see `id`; the acquire load plus the barrier make the producers' data visible to every thread in this block.
- `run_op` is the interpreter switch, as in a megakernel ([[Megakernels]]).
- After the work, `__threadfence()` orders the block's stores before thread 0's atomics, and the `acq_rel` `fetch_sub` both publishes this task's completion and observes the other parents' completions.
- `fetch_sub` returning 1 means this task was the **last** parent: it brought the counter to zero, so it alone enqueues the child. That is the trigger-ready rule, and it guarantees exactly-once enqueue.
- The final barrier keeps any thread from reading the next `id` before thread 0 has written it.

What it leaves out is where the engineering goes: a single `head` and `tail` become contention points; workers that grab a ticket early wait behind unfinished parents (a FIFO queue can hand out tickets faster than tasks become ready); there are no priorities; and the grid must be co-resident or a waiting worker can block the producer it waits for ([[Forward Progress and Inter-Block Synchronization]]).

### Ready Queues and Who Pops Them

| Design | How it works | Pays off when | Example |
|---|---|---|---|
| **Single global queue** | One FIFO; every worker claims with an atomic | Few workers, long tasks, cheap atomics | Atos; Event Tensor's dynamic mode, which "acknowledges possible contention from its centralized queue at scale" ([Event Tensor](https://arxiv.org/html/2604.13327v1)) |
| **Per-worker queues, static fill** | Compiler or host assigns each task to a worker | Regular, predictable graphs | Hazy and Cohere megakernels; Event Tensor static mode |
| **Scheduler warps plus worker queues** | A few warps track events and dispatch ready tasks into per-SM FIFOs | Mixed graphs: most tasks static, some data-dependent | MPK: 4 of 132 H100 SMs host schedulers, data-dependent tasks dispatched just in time ([MPK](https://arxiv.org/html/2512.22219v1)) |
| **Per-warp deques with stealing** | Owner pushes and pops at one end, thieves steal at the other | Growing graphs, fork-join recursion | GTaP ([arXiv](https://arxiv.org/pdf/2604.05982)) |
| **Hierarchical** | Shared-memory queue per SM over global ring buffers | Many tiny tasks with locality | Whippletree ([Steinberger et al.](https://arbook.icg.tugraz.at/schmalstieg/Schmalstieg_286.pdf)) |

### Spawning and Joining - Fork-Join on the GPU

GTaP (Maeda and Taura, University of Tokyo, 2026) brings Cilk-style fork-join to a persistent CUDA kernel ([arXiv 2604.05982](https://arxiv.org/pdf/2604.05982)):

- **Interface.** `#pragma gtap task` spawns a child; `#pragma gtap taskwait` waits for the children spawned since the last taskwait. A Clang extension rewrites each function into a switch over resumption points, because a GPU thread cannot keep a suspended stack.
- **Join by counter.** At a taskwait the parent saves its live state and resume point in its task record and returns to the scheduler. Each child writes its result, fences, and decrements the parent's waiting-child counter; the child that brings it to zero re-enqueues the parent. This is the trigger-ready rule applied to joins.
- **Granularity.** Thread mode runs one task per thread and packs up to 32 per warp; block mode runs one task per block.
- **Queues.** One fixed-capacity deque per warp (or several, with divergence-aware queueing) or per block; owners pop from the tail, thieves steal from the head, and a claim takes up to 32 tasks with one CAS.
- **Results (GH200's H100).** Up to 8.8x on Fibonacci(40) and 3.0x on N-Queens(17) over an earlier GPU fork-join system; 15.3x over OpenCilk on the Grace CPU for N-Queens but 0.49x (slower) for Fibonacci; up to 5.2x over KCGPU on one k-clique case, while KCGPU won by up to 4.5x on another. The FMM traversal phase gained 1.5x, but the end-to-end FMM only about 1.05x.

The mixed results are the lesson: GPU fork-join pays off when each task carries real work and the tree is wide; very fine recursion (Fibonacci) still favours a CPU work-stealing runtime.

### Host-Fed Task Tables - Pagoda

Not every task graph is generated on the device. Pagoda keeps the CPU as the task source and moves only scheduling onto the GPU ([Yeh et al., PPoPP 2017](https://engineering.purdue.edu/tgrogers/publication/yeh-ppopp-2017/yeh-ppopp-2017.pdf)):

- A persistent MasterKernel takes the whole GPU: on a Maxwell Titan X, 48 blocks of 1,024 threads, each with one **scheduler warp** and 31 **executor warps**, 32 KB of shared memory reserved for tasks and registers capped at 32 per thread for full occupancy.
- A **TaskTable** mirrored on CPU and GPU has a 32-row column per block. The CPU's non-blocking `taskSpawn` copies parameters into a free entry; a ready flag and a sched flag let both sides update it without locks. Because PCIe does not guarantee that parameters arrive before the flag, copies are pipelined.
- Scheduler warps poll their column and assign a task's warps to free executors; the last warp to finish frees the entry.

The point is warp-level packing: many tasks of a few hundred threads share each SM, which neither HyperQ's 32 concurrent kernels nor a kernel per task could do.

### Event Tensors - Dependencies as Indexed Counters

A compiler cannot hand-write counters for every task, so Event Tensor (CMU, NVIDIA and others; MLSys 2026) makes them a tensor ([arXiv 2604.13327](https://arxiv.org/html/2604.13327v1); [MLSys](https://proceedings.mlsys.org/paper_files/paper/2026/hash/53d3f45797970d323bd8a0d379c525aa-Abstract-Conference.html)):

- An **event** is "the completion of a set of tasks at the granularity of GPU SMs"; an Event Tensor is a multi-dimensional array of them, each with an initial wait count. Dependencies are written in einsum-like notation and lower to plain integer tensors: notifies at the end of producer tasks, waits at the start of consumer tasks.
- In the paper's split-K example, the partial-sum tasks for a block of 32 rows notify one event, and that event gates the final sum for those rows only, so finished rows do not wait for the rest of the tensor.
- **Symbolic shapes** (batch size) make the graph a template instantiated at run time, with no recapture. **Data-dependent shapes** (MoE) set each expert's counter at run time to the number of tokens routed to it, and a prefix sum tells each expert which tiles to trigger.
- On 8 B200s: up to 1.40x over cuBLAS plus NCCL for GEMM with reduce-scatter or all-gather, 1.48x over vLLM and 1.20x over SGLang for Qwen3-30B-A3B decode at batch 1, and warm-up of 35 s against 123 s for vLLM and 583 s for SGLang because nothing is captured. With TP=4 on Qwen3-32B it only matched vLLM (0.99x to 1.06x), and SGLang was faster.

### Hierarchical Scheduling on Multi-Die GPUs

On a multi-die GPU ([[Multi-Die GPUs and Locality Domains]]), the scheduler's counters cross dies. FLEET (AMD Research, 2026) adds a task level per hardware scope on the MI350: wavefront-tasks, CU-tasks, **chiplet-tasks** with an explicit L2 budget, and device-tasks that coordinate one chiplet-task per XCD ([arXiv 2604.15379](https://arxiv.org/pdf/2604.15379)):

- One workgroup per chiplet is the scheduler, the rest are workers. A chiplet-task is broadcast to all workers on that XCD so they reuse weight tiles in its L2.
- **Two-level completion.** Workers increment an L2-local counter without fences; "only the last worker to complete on each XCD issues a single threadfence" and updates the GPU-scope counter that schedulers poll. That turns one cross-die signal per worker into one per chiplet.
- Qwen3-8B decode on an MI350X: 6.82 ms at batch 1 against 10.51 ms for vLLM and 7.83 ms for the chiplet-unaware Mirage baseline; at batch 32 the L2 hit rate rose from 38.9% to 51.0% (the abstract gives different hit-rate figures than the body's table). At batch 64 and above it was slower than vLLM because its GEMM lacks split-K. The paper argues the idea applies to multi-die Blackwell but did not test it.

### Hardware and Driver Schedulers - Work Graphs and BlockMaestro

**D3D12 Work Graphs** are the first shipping API where the GPU schedules a task graph that shaders extend at run time ([Microsoft, Mar 2024](https://devblogs.microsoft.com/directx/d3d12-work-graphs/); [spec](https://microsoft.github.io/DirectX-Specs/d3d/WorkGraphs.html)):

- Nodes are shaders; producers write **records** to consumer nodes, and "children node shaders will only run when the producer has completed writing the record" ([NVIDIA, Mar 2024](https://developer.nvidia.com/blog/advancing-gpu-driven-rendering-with-work-graphs-in-direct3d-12)). Dependencies are per record, not per resource barrier.
- Launch modes: **broadcasting** (a grid per record), **coalescing** (several records per group) and **thread** (one thread per record, packed into waves).
- The graph is acyclic apart from self-recursion, with a depth limit of 32; the driver needs app-allocated **backing memory** to spill records. At release there was no explicit join or bulk-synchronization primitive.
- Support at launch: AMD Radeon RX 7000 and NVIDIA RTX 30 and newer, shader model 6.8. Kuth et al. (PACMCGIT 2024) used work graphs for real-time procedural generation, placing 79,710 instances in 3.74 ms on a Radeon RX 7900 XTX ([paper page](https://coburggraphicslab.github.io/publication/Kuth24RPG.html)). Vendors have published no throughput comparison against ExecuteIndirect that I could find.

Work Graphs are a graphics API, not CUDA: there is no CUDA equivalent as of November 2026, and in Vulkan they remain the experimental `VK_AMDX_shader_enqueue` extension per AMD's October 2024 post ([GPUOpen](https://gpuopen.com/learn/gpu-workgraphs-mesh-nodes-vulkan/)).

**BlockMaestro** shows what the block scheduler itself could do: kernels are pre-launched, a JIT pass computes which blocks of kernel *k+1* read what blocks of kernel *k* wrote, and a hardware Parent Counter Buffer releases each child block when its count reaches zero ([ISCA 2021](https://cs.ucr.edu/~ajaha004/files/BlockMaestro.pdf)). It needs about 22 KB of added storage and no source changes, and it argues that an earlier hardware design, Wireframe, was limited by small on-chip buffers. Blackwell's Cluster Launch Control is the shipping relative: hardware hands out work to persistent blocks, but it does not track dependencies ([[Persistent Kernels and Stream-K]]).

### When It Beats CUDA Graphs

A rough model helps. Let a chain of $N$ dependent operations each take $t$ of useful work, and let each boundary cost $o$:

$$
T \approx N\,(t + o), \qquad \text{efficiency} = \frac{t}{t + o}
$$

In plain words: overhead matters only relative to how long each piece of work runs.

**Worked example (H100 boundary costs; the release latency is from a 2026 microbenchmark).** Take $t = 5\ \mu s$ per op.

- A [[CUDA Graphs]] kernel boundary of about 1.05 µs ([Together AI](https://www.together.ai/blog/road-to-together-compiler)) gives $5 / 6.05 \approx 83\%$.
- A cooperative `grid.sync()` costs about the same, 1.04 µs, so a barrier inside a persistent kernel buys nothing by itself.
- A counter release measured at a 2.8 µs median, with 64 KiB of background reads per SM ([Qiang et al., 2026](https://arxiv.org/pdf/2611.00495)), would give $5 / 7.8 \approx 64\%$ if it sat on the critical path.

So a device scheduler does not win by making each dependency cheaper. It wins by changing the graph: overlapping the next task's loads with the current task's math, letting a consumer start after *its* producer tile instead of all of them (split-K, chunked MLP), and filling idle SMs with independent ready work. When none of those apply, Graphs plus [[Programmatic Dependent Launch]] are as fast and far simpler.

| Situation | Better choice | Why |
|---|---|---|
| Static graph of kernels each longer than tens of µs | CUDA Graphs | Boundary cost is a small fraction |
| Static graph of short kernels, no partial dependencies | Graphs plus PDL | Overlap of prologue and tail recovers most of the gap |
| Partial (tile-level) dependencies, short tasks | Device scheduler, mostly static | Removes false barriers |
| Data-dependent fan-out (MoE, recursion, frontiers) | Device scheduler, dynamic queue | No recapture, no padding to worst case |
| Occasional data-sized child work, long children | Device graph launch | Simpler than writing a runtime ([[CUDA Dynamic Parallelism and Device Graph Launch]]) |
| Graphics with GPU-generated work | Work Graphs | Vendor-supported, per-record dependencies |

## ***Where It Is Now***
---
*As of late November 2026, GPU-resident schedulers are mainstream in research LLM inference and appearing in production megakernels, general fork-join on GPUs has a credible 2026 system, graphics has a shipping vendor API, and CUDA itself still exposes no device-side DAG scheduler. The newest evidence also says the win is smaller and more conditional than the 2025 headlines suggested.*

- **Compiled schedulers for inference.** MPK (OSDI 2026) and Event Tensor (MLSys 2026) generate both the tasks and the scheduler from a model graph; Event Tensor chooses static per-SM queues for regular work and a dynamic queue for MoE ([[Megakernels]] has the production systems).
- **Decoupled runtimes.** VDCores (UC San Diego and Cornell, 2026) runs persistent "virtual memory cores" and "virtual compute cores" that exchange dependency messages over mbarrier-based FIFOs, with dependencies encoded in each micro-op. It reports a 1.31x geometric-mean decode speedup over the best of vLLM, SGLang, Mirage and ThunderKittens across 48 configurations on GH200, H100 and RTX 6000 Pro, with runtime overhead about 3.1% of core time ([arXiv 2605.03190](https://arxiv.org/pdf/2605.03190)).
- **Chiplets.** FLEET is the first scheduler I found that is explicitly chiplet-aware (MI350); NVIDIA-side equivalents for multi-die Blackwell are untested ([arXiv 2604.15379](https://arxiv.org/pdf/2604.15379)).
- **General task parallelism.** GTaP shows fork-join on the GPU beating CPU runtimes on wide trees, but not on the finest recursion. Kokkos removed its GPU-capable tasking API in Kokkos 5.0 ([Kokkos wiki](https://kokkos.org/kokkos-core-wiki/API/core/Task-Parallelism.html)), so the main portable HPC library no longer offers one.
- **Static task models.** NVIDIA and Stanford's Cypress (PLDI 2025) keeps a task-based programming model but compiles it to "an aggressive static schedule" with warp specialization, at 0.88x to 1.06x of cuBLAS on Hopper GEMM ([arXiv 2504.07004](https://arxiv.org/html/2504.07004v1)). Tasks as a *programming* model do not require a runtime *scheduler*.
- **The counter-evidence.** "Understanding GPU Megakernels: Why Residency Can Mislead" (UC San Diego and RadixArk, Nov 2026) rebuilt the ThunderKittens Llama-1B megakernel as separate kernels: with PDL and restored weight prefetch, separate kernels were 43.9 µs per step *faster* than ordered persistent execution, because the persistent version paid 19 to 73.5 µs per step in memory-ordering costs. MPK's workers ran tasks only 40.2% of their resident time, and Triton-distributed's fused GEMM-AllReduce spent 75% of resident CTA time waiting on dependencies ([arXiv 2611.00495](https://arxiv.org/pdf/2611.00495)). Its conclusion: joint scheduling helps only when independent work is ready and the bottleneck resource has spare capacity.
- **Vendors.** Unconfirmed: I found no CUDA or HIP API for a device-side task DAG as of November 2026. The closest vendor pieces are device graph launch, conditional graph nodes and Cluster Launch Control on the NVIDIA side, and Work Graphs on the graphics side.

## ***Trade-offs & Open Problems***
---
*A GPU-resident scheduler trades launch and barrier overhead for software you have to write, verify and tune, on hardware that gives few progress guarantees. The open problems are about making that software safe by construction and about the hardware interfaces it is missing.*

| Gain | Cost |
|---|---|
| No launch or kernel boundary between tasks | A persistent grid that holds every SM, even when it has nothing ready (40.2% busy in MPK's traces) |
| Tile-level dependencies instead of full barriers | Release and acquire ordering on every edge; measured at microseconds under load |
| Data-dependent graphs without recapture | Preallocated queues, records and counters sized for the worst case |
| Overlap across operators | One kernel's registers and shared memory are sized for its hungriest task ([[Register Pressure and Spilling]]) |
| Dynamic balance | Contention on shared queue counters; non-deterministic order ([[Deterministic and Batch-Invariant Kernels]]) |

Open problems:

- **Progress guarantees.** Every design relies on co-residency or dispatch order that CUDA promises only for cooperative launches; MPS, MIG partitions or a competing process can break the assumption ([[MIG and MPS - Sharing a GPU]], [[GPU Preemption and Time-Slicing]]).
- **Resource admission.** A successor cannot start early unless its whole block fits, even if only its loader needs to run; the residency study suggests finer-grained resource interfaces as the fix ([arXiv 2611.00495](https://arxiv.org/pdf/2611.00495)).
- **Verification.** A wrong count releases a task early or deadlocks silently. Static checkers exist for static schedules ([[Megakernels]] on AutoMegaKernel), but not for growing graphs ([[GPU Memory Model Testing and Verification]]).
- **Global scheduling policy.** Most runtimes are FIFO or round-robin; priorities, critical-path ordering and cache-aware placement (FLEET's L2 reuse) are early.
- **Hardware support.** BlockMaestro and Work Graphs show dependency tracking can live in the block scheduler or the driver; whether NVIDIA exposes something like Work Graphs to CUDA is an open question.
- **Profiling.** One long kernel hides per-task timing from standard tools, so every system adds its own in-kernel timestamps ([[Profiling with Nsight Compute and Nsight Systems]]).

## ***Resources***
---
*Read Liu et al.'s sync-free SpTRSV for the smallest real example of the idea, then Event Tensor for the cleanest modern abstraction, then the residency study for the honest cost accounting. Pagoda and GTaP cover host-fed and fork-join runtimes.*

**Primary**
- [Event Tensor: A Unified Abstraction for Compiling Dynamic Megakernels](https://arxiv.org/html/2604.13327v1): Jin, Hou, Wang et al. (CMU, NVIDIA and others), MLSys 2026 ([proceedings](https://proceedings.mlsys.org/paper_files/paper/2026/hash/53d3f45797970d323bd8a0d379c525aa-Abstract-Conference.html)).
- [MPK: A Compiler and Runtime for Mega-Kernelizing Tensor Programs](https://arxiv.org/html/2512.22219v1): Cheng et al., OSDI 2026.
- [D3D12 Work Graphs](https://devblogs.microsoft.com/directx/d3d12-work-graphs/): Microsoft, Mar 2024, and the [Work Graphs spec](https://microsoft.github.io/DirectX-Specs/d3d/WorkGraphs.html).
- [Advancing GPU-Driven Rendering with Work Graphs in Direct3D 12](https://developer.nvidia.com/blog/advancing-gpu-driven-rendering-with-work-graphs-in-direct3d-12): Wessam Bahnassi (NVIDIA), Mar 2024.
- [GPU Work Graphs mesh nodes in Vulkan](https://gpuopen.com/learn/gpu-workgraphs-mesh-nodes-vulkan/): AMD GPUOpen, Oct 2024.
- [Kokkos Task Parallelism API](https://kokkos.org/kokkos-core-wiki/API/core/Task-Parallelism.html): Kokkos wiki (deprecated in 4.5, removed in 5.0).

**Research**
- [A Synchronization-Free Algorithm for Parallel Sparse Triangular Solves](https://weifengliu-ssslab.github.io/assets/papers/2016-liu-sptrsv.pdf): Liu, Li, Hou, Vinter, Euro-Par 2016.
- [Pagoda: Fine-Grained GPU Resource Virtualization for Narrow Tasks](https://engineering.purdue.edu/tgrogers/publication/yeh-ppopp-2017/yeh-ppopp-2017.pdf): Yeh, Sabne, Sakdhnagool, Eigenmann, Rogers, PPoPP 2017.
- [Juggler: A Dependence-Aware Task-Based Execution Framework for GPUs](https://www.osti.gov/biblio/1430605-juggler-dependence-aware-task-based-execution-framework-gpus): Belviranli et al. (ORNL), PPoPP 2018.
- [Kokkos Task DAG Capabilities](https://www.sandia.gov/research/publications/details/kokkos-task-dag-capabilities-2017-09-01/): Edwards and Ibanez (Sandia), SAND2017-10464.
- [BlockMaestro: Enabling Programmer-Transparent Task-based Execution in GPU Systems](https://cs.ucr.edu/~ajaha004/files/BlockMaestro.pdf): Abdolrashidi et al. (UC Riverside), ISCA 2021.
- [Atos: A Task-Parallel GPU Scheduler for Graph Analytics](https://arxiv.org/abs/2112.00132): Chen et al., ICPP 2022.
- [Whippletree: Task-Based Scheduling of Dynamic Workloads on the GPU](https://arbook.icg.tugraz.at/schmalstieg/Schmalstieg_286.pdf): Steinberger et al., SIGGRAPH Asia 2014.
- [Real-Time Procedural Generation with GPU Work Graphs](https://coburggraphicslab.github.io/publication/Kuth24RPG.html): Kuth et al. (Coburg and AMD), 2024.
- [GTaP: A GPU-Resident Fork-Join Task-Parallel System with a Pragma-Based Interface](https://arxiv.org/pdf/2604.05982): Maeda and Taura (University of Tokyo), 2026.
- [FLEET: Hierarchical Task-based Abstraction for Megakernels on Multi-Die GPUs](https://arxiv.org/pdf/2604.15379): Chowdhary et al. (AMD Research), 2026.
- [VDCores: Resource Decoupled Programming and Execution for Asynchronous GPU](https://arxiv.org/pdf/2605.03190): He, Sampson, Guo, Zhang (UC San Diego and Cornell), 2026.
- [Understanding GPU Megakernels: Why Residency Can Mislead](https://arxiv.org/pdf/2611.00495): Qiang et al. (UC San Diego and RadixArk), Nov 2026.
- [Task-Based Tensor Computations on Modern GPUs (Cypress)](https://arxiv.org/html/2504.07004v1): Yadav, Garland, Aiken, Bauer, PLDI 2025.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Software GPU Schedulers for Multi-Tenant Inference]] — Scheduling between tenants on one GPU, rather than tasks inside one kernel.
- [[Megakernels]] — The inference systems that made device-side schedulers mainstream: interpreters, counters, MPK and production engines.
- [[Work Stealing and Dynamic Load Balancing]] — Queue mechanics, stealing and donation, termination and Cluster Launch Control.
- [[Persistent Kernels and Stream-K]] — The one-block-per-SM loop every scheduler here runs inside.
- [[Task-Based Runtimes for Dense Linear Algebra]] — Host-side DAG runtimes (StarPU, PaRSEC) that these move onto the device.
- [[CUDA Graphs]] — The host-built, fixed-shape DAG these schedulers compete with.
- [[Programmatic Dependent Launch]] — Overlapping consecutive kernels; the main reason separate kernels stay competitive.
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Device-side launch as the other way to create work on the GPU.
- [[CUDA Memory Model and Atomics]] — Acquire/release on dependency counters and queue slots.
- [[Wide BVH Construction on GPUs]] — A queue that grows while its own readers wait on it, with a built-in end.
- [[Forward Progress and Inter-Block Synchronization]] — Why spinning workers need co-residency or ordered dispatch.
- [[Cooperative Groups]] — Cooperative launch and its co-residency guarantee.
- [[Sparse Linear Algebra on GPUs]] — Sync-free triangular solve, the smallest DAG-with-counters example.
- [[Graph Analytics on GPUs]] — Frontier-driven workloads that Atos runs as tasks.
- [[Warp Specialization]] — Scheduler, loader and compute roles inside one block.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Data-dependent fan-out that drives dynamic queues.
- [[Deterministic and Batch-Invariant Kernels]] — Why dynamic task order can change floating-point results.
- [[MIG and MPS - Sharing a GPU]] — Sharing that breaks the whole-GPU assumption.
- [[GPU Memory Model Testing and Verification]] — Testing the ordering these runtimes depend on.
- [[Sparse Triangular Solve Kernels]] — Sync-free SpTRSV and its successors: the matrix as a task DAG.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Graph coloring, one of the Atos workloads.
- [[LLM Serving Frontend Overheads on the Host]] — The host-side serving work that GPU-resident schedulers such as Blink take off the CPU.
- [[GPU-Resident Control Loops]] — The loop around the scheduler: noticing input, launching work and repeating without the host.
- [[Recursive and Adaptive Algorithms on GPUs]] — When recursion needs a scheduler at all, and the stack and breadth-first alternatives.
