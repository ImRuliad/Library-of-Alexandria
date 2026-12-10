---
tags:
  - gpu-programming
  - cuda
  - green-contexts
  - sm-partitioning
  - locality-domains
  - scheduling
  - llm-inference
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html
  - https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__GREEN__CONTEXTS.html
  - https://docs.nvidia.com/cuda/archive/12.4.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html
  - https://docs.nvidia.com/cuda/archive/12.6.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html
  - https://docs.nvidia.com/cuda/archive/12.9.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html
  - https://docs.nvidia.com/cuda/archive/13.1.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/
  - https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
  - https://arxiv.org/abs/2611.07535
  - https://arxiv.org/abs/2611.04222
  - https://arxiv.org/abs/2507.06608
  - https://arxiv.org/abs/2504.14489
  - https://lmsys.org/blog/2025-09-28-pdmux
  - https://docs.sglang.ai/advanced_features/pd_multiplexing.html
  - https://docs.flashinfer.ai/api/green_ctx.html
  - https://docs.nvidia.com/holoscan/archive/4.2.0/api/cpp/classholoscan_1_1cudagreencontextpool.html
  - https://arxiv.org/abs/2412.19437
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Head-of-Line Blocking on SMs|Head-of-Line Blocking on SMs]]
    - [[#Why Priorities Are Not Enough|Why Priorities Are Not Enough]]
- [[#Foundations|Foundations]]
    - [[#Resources, Descriptors, Contexts, Streams|Resources, Descriptors, Contexts, Streams]]
    - [[#SM Granularity and Co-Scheduling|SM Granularity and Co-Scheduling]]
    - [[#Work Queues - The Second Shared Resource|Work Queues: The Second Shared Resource]]
    - [[#Green Contexts vs MPS vs MIG|Green Contexts vs MPS vs MIG]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Splitting the GPU in CUDA C++|Splitting the GPU in CUDA C++]]
    - [[#Worked Example - Splitting an H100|Worked Example: Splitting an H100]]
    - [[#Heterogeneous Splits, Discovery and Backfill|Heterogeneous Splits, Discovery and Backfill]]
    - [[#Locality Domains - Pinning Compute Next to Memory|Locality Domains: Pinning Compute Next to Memory]]
    - [[#Green Contexts in CUDA Graphs|Green Contexts in CUDA Graphs]]
    - [[#How Much Does a Smaller Partition Cost|How Much Does a Smaller Partition Cost?]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A green context is a lightweight CUDA context that owns a fixed subset of the GPU's SMs (and, optionally, its own work queues). Streams created in it only run on those SMs, so one process can reserve compute for latency-critical work instead of hoping the block scheduler finds room.*

- **The idea:** split the device's SM resource into groups, wrap each group in a resource descriptor, create a green context from it, and create streams in that context. Kernels launched into those streams run only on the group's SMs, with **no kernel changes** ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)).
- **The API:** driver API since CUDA 12.4 (`cuDevSmResourceSplitByCount`, `cuGreenCtxCreate`); runtime API since CUDA 13.1 through *execution contexts* (`cudaDevSmResourceSplit`, `cudaGreenCtxCreate`, `cudaExecutionCtxStreamCreate`), which the guide now recommends.
- **The rules:** on compute capability 9.0+ the SM alignment is 8, so partitions come in multiples of 8 SMs unless you give up co-scheduling guarantees; partitions share HBM bandwidth and L2; and "concurrent execution" of work in different green contexts is still **not guaranteed**, only made far more likely.
- **Why it matters:** LLM servers use it to give decode a fixed SM slice while prefill takes the rest (SGLang's PD-Multiplexing, Nexus), and MoE kernels use it to run token dispatch on 20 SMs beside a grouped GEMM on 128 (GC-MoE on B300, 1.1x faster at every measured point).
- **Where it is now (Nov 2026):** CUDA 13.4 (Sep 2026) added *locality domains*, so a green context can be pinned to one die of a two-die Blackwell GPU next to memory allocated on that die; CUDA 13.5 (Nov 4, 2026) added *supplemental SMs* and discovery mode so localized partitions can use every SM, not just the guaranteed count per domain.

## ***The Problem***
---
*The GPU's block scheduler is greedy and non-preemptive at the block level: once a big kernel fills every SM, a small urgent kernel waits for blocks to drain. Green contexts fix this by deciding up front which SMs each piece of work may use.*

### Head-of-Line Blocking on SMs

A kernel launch is a grid of thread blocks; the hardware hands blocks to SMs as soon as an SM has room for one ([[CUDA Programming Model]], [[Occupancy and Latency Hiding]]). Two independent streams can run concurrently, but only if the first kernel leaves room ([[Streams, Events and Async Execution]]).

| Situation | What happens without partitioning |
|---|---|
| A long kernel launches a grid big enough to fill all SMs | Every SM is busy; its blocks keep refilling SMs as they finish |
| A short, latency-critical kernel arrives in another stream | It can only start on an SM where a block of the long kernel has just finished |
| The long kernel's blocks are long-lived (persistent kernels, big GEMM tiles) | The critical kernel waits about one block lifetime, or more if the long kernel keeps winning |

The Programming Guide's own scenario is an H100 running a long kernel while a critical kernel arrives: without green contexts the critical kernel waits about **0.9 ms** for SMs to free up; with 16 SMs reserved for it, it "can start almost immediately" ([CUDA Programming Guide 4.6.7](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)). For an LLM decode step that targets tens of milliseconds per token, or a robotics control loop, that jitter is the whole problem.

```mermaid
sequenceDiagram
    participant L as Long kernel (stream 1)
    participant S as All 132 SMs
    participant C as Critical kernel (stream 2)
    Note over L,C: Without green contexts
    L->>S: blocks fill every SM
    C-->>S: launch, no free SM
    S-->>C: first SM frees after a block finishes (~0.9 ms in the guide's example)
    Note over L,C: With green contexts (112 SMs + 16 SMs)
    L->>S: blocks fill only its 112 SMs
    C->>S: launch on its own 16 idle SMs, starts at once
```

### Why Priorities Are Not Enough

CUDA already had two softer tools:

- **Stream priorities** make the scheduler prefer *pending* blocks of a high-priority stream, but they "do not preempt running blocks" ([[Streams, Events and Async Execution]]). If no block finishes, the high-priority kernel still waits.
- **Splitting the big kernel by hand** (fewer blocks, or a persistent kernel with a fixed SM count, as DeepSeek-V3 did when it gave communication kernels 20 of an H800's SMs ([DeepSeek-V3 report](https://arxiv.org/abs/2412.19437))) works only when you own that kernel's source and launch logic. Libraries like cuBLAS or NCCL decide their own grid sizes.

Green contexts move the decision out of the kernel and into the host: *this stream may use these SMs*, whatever the kernel's grid size.

## ***Foundations***
---
*Four objects (resource, descriptor, green context, stream) and two shared resources (SMs and work queues). Most surprises come from forgetting the second resource, or from asking for SM counts the hardware cannot co-schedule.*

### Resources, Descriptors, Contexts, Streams

| Object | Runtime API (13.1+) | What it is |
|---|---|---|
| **Device resource** | `cudaDevResource`, from `cudaDeviceGetDevResource(dev, &r, cudaDevResourceTypeSm)` | A description of a pool of SMs (or a work-queue config). Fields like `smCount` and `smCoscheduledAlignment` are filled in by CUDA, not set by you |
| **Split** | `cudaDevSmResourceSplitByCount` (equal groups) or `cudaDevSmResourceSplit` (groups of different sizes) | Carves one SM resource into groups plus a remainder |
| **Resource descriptor** | `cudaDevResourceDesc_t`, from `cudaDevResourceGenerateDesc` | One or more resources bundled for a context; SM groups must come from the same split call |
| **Green context** | `cudaExecutionContext_t`, from `cudaGreenCtxCreate(&ctx, desc, dev, 0)` | A lightweight context that shares most structures with the device's primary context |
| **Stream** | `cudaExecutionCtxStreamCreate(&s, ctx, flags, prio)` | Kernels launched on it are restricted to the context's SMs |

All from the [CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html). Since CUDA 13.1 the runtime calls both kinds of context *execution contexts*: the primary context (from `cudaDeviceGetExecutionCtx`) or a green context. Calling `cudaExecutionCtxSynchronize` on the primary one also waits for every green context on that device, and `cudaExecutionCtxRecordEvent`/`WaitEvent` order work across all of a context's streams.

In plain words: you never tell a kernel which SMs to use. You tell a **stream** which SMs it owns, and every kernel in that stream inherits the restriction. That is why unmodified library kernels work.

### SM Granularity and Co-Scheduling

You cannot ask for any SM count. The hardware groups SMs into units that must be scheduled together (SM pairs in a TPC, and larger groups so that [[Thread Block Clusters and Distributed Shared Memory|thread block clusters]] can be placed), so partitions are rounded to an *alignment*:

| Compute capability | Minimum / alignment (driver API docs) |
|---|---|
| 6.x (Pascal) | 1 SM (12.4 docs) |
| 7.x, 8.x, all Tegra SoCs | Multiples of 2 |
| 9.0 and newer (Hopper, Blackwell) | Alignment 8 by default; groups are multiples of `coscheduledSmCount` (up to 32) |

Sources: [12.4.1 driver API](https://docs.nvidia.com/cuda/archive/12.4.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html), [13.5 driver API](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__GREEN__CONTEXTS.html). Portable code should not hard-code the table: query `sm.smCoscheduledAlignment` and round to it.

Two escape hatches:
- **`cudaDevSmResourceSplitIgnoreSmCoscheduling`** drops the requirement to a multiple of 2 on CC 9.0, at the price of no guarantee that a cluster larger than the hardware minimum fits.
- **`coscheduledSmCount`** raises it: ask for groups that can co-schedule clusters of 16 or 32 SMs if your kernels launch big clusters, and on CC 10.0+ `preferredCoscheduledSmCount` matches Blackwell's preferred cluster dimensions ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)).

Occupancy queries respect the partition: `cudaOccupancyMaxPotentialClusterSize` and `cudaOccupancyMaxActiveClusters`, given the green context's stream in the launch config, answer for that partition rather than the whole GPU (same source).

### Work Queues - The Second Shared Resource

SMs are not the only thing two streams share. Streams map onto a limited number of hardware *work queues* (channels), sized by `CUDA_DEVICE_MAX_CONNECTIONS`. If two green contexts' streams land on the same queue, their kernels can serialize even though they own different SMs ([[GPU Host Interface - Channels, Pushbuffers and Runlists]] explains channels and false dependencies).

CUDA 13.1 added a work-queue resource you can put into the descriptor ([13.1.2 driver API](https://docs.nvidia.com/cuda/archive/13.1.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html)):

| Field | Meaning |
|---|---|
| `wqConcurrencyLimit` | How many concurrent stream-ordered workloads you expect in this context; a hint, not a guarantee |
| `sharingScope = cudaDevWorkqueueConfigScopeDeviceCtx` | Default: queues shared across all contexts |
| `sharingScope = cudaDevWorkqueueConfigScopeGreenCtxBalanced` | The driver tries to give each balanced green context queues that do not overlap with the others |

The guide's own advice is blunt: separate SMs and separate queues "remove factors that block concurrency" but concurrency is still not guaranteed, and the right split should be found by experiment ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)). GC-MoE, below, uses balanced queues with a concurrency limit of 1 exactly so its dispatch and GEMM contexts do not end up behind one hardware queue.

### Green Contexts vs MPS vs MIG

[[MIG and MPS - Sharing a GPU]] covers the multi-tenant mechanisms in depth. Green contexts are the *in-process* member of the family:

| | MIG | MPS (default) | MPS static partitioning | Green contexts |
|---|---|---|---|---|
| Unit of sharing | Process gets a hardware slice | Processes share all SMs | Process gets fixed SMs | Stream gets fixed SMs |
| Set up by | Admin, before the app starts | MPS daemon | MPS daemon (opt-in, 13.1+) | The application, at runtime |
| SMs fixed? | Yes | No, active-thread % caps vary over time | Yes | Yes |
| Memory bandwidth / L2 isolated? | Yes | No | No | No |
| Fault isolation | Yes | No | No | No (same process) |
| Granularity | Sevenths or quarters of a GPU | Percent of threads | SM chunks | 8 SMs on CC 9.0+ (2 with flags) |

Sources: [CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html) and [[MIG and MPS - Sharing a GPU]]. The mechanisms nest: a green context inside a MIG instance partitions that instance's SMs, which the guide recommends because "MIG alone does not solve intra-application SM contention". Green contexts are lighter than MPS contexts because they reuse the primary context's structures.

## ***How We Got Here***
---
*Green contexts started as a terse driver-API feature in 2024, became a first-class runtime concept with execution contexts in CUDA 13.1, and in late 2026 grew into the way CUDA exposes multi-die GPUs.*

```mermaid
timeline
    title Green contexts in CUDA
    2024 : CUDA 12.4 driver API : equal SM splits, cuGreenCtxCreate
         : By 12.6 : cuGreenCtxStreamCreate
    2025 : PD-Multiplexing and Nexus : prefill/decode on one GPU via green contexts
         : CUDA 13.1 (Dec) : runtime execution contexts, heterogeneous splits, work-queue config, MPS static partitions
    2026 : CUDA 13.4 (Sep) : locality domains on multi-die GPUs
         : CUDA 13.5 (Nov) : supplemental SMs, discovery mode, MPS SM lending
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| Mar 2024 | CUDA 12.4 driver API: `cuDeviceGetDevResource`, `cuDevSmResourceSplitByCount`, `cuDevResourceGenerateDesc`, `cuGreenCtxCreate`, events across a green context | First way to bind work to a fixed SM set inside one process | [12.4.1 docs](https://docs.nvidia.com/cuda/archive/12.4.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html) |
| 2024 | `cuGreenCtxStreamCreate` (present by 12.6; requires a non-blocking stream) | Streams created directly in a green context, no context switching on the host | [12.6.1 docs](https://docs.nvidia.com/cuda/archive/12.6.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html) |
| Apr to Sep 2025 | PD-Multiplexing (SGLang) and Nexus use green contexts to split prefill and decode on one GPU; Nexus needs a ~150-line PyTorch extension because there is no Python API | Proved the LLM-serving use case | [arXiv 2504.14489](https://arxiv.org/abs/2504.14489), [arXiv 2507.06608](https://arxiv.org/abs/2507.06608), [LMSYS](https://lmsys.org/blog/2025-09-28-pdmux) |
| Dec 4, 2025 | CUDA 13.1: runtime API via execution contexts; a "more customizable split() API" (`cuDevSmResourceSplit`) for groups of different sizes; `cuStreamGetDevResource`; work-queue config "to minimize false dependencies"; MPS static partitioning in 8-SM chunks on Hopper+; MLOPart, which splits a B200 or B300 into two CUDA devices, one per die | Green contexts usable from ordinary runtime code; work-queue overlap addressable; first per-die partitioning, but only through MPS | [NVIDIA, Dec 2025](https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/), [13.1.2 driver API](https://docs.nvidia.com/cuda/archive/13.1.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html) |
| Sep 2026 | CUDA 13.4: locality domains (SM groups and memory pools per die); cuda.core 1.1 expands green-context work-queue config; MPS v3 SM partition controls | Multi-die Blackwell exposed to applications | [NVIDIA, Sep 9, 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/) |
| Nov 2026 | CUDA 13.5: `cudaDevSmResourceGroupLocalityDomainSupplementalSms`, discovery mode reports each partition's size; MPS partitions can lend and borrow SMs | Localized partitions no longer strand the extra SMs | [NVIDIA, Nov 4, 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/) |

## ***How It Works***
---
*Every green-context program follows the same four host-side steps. What varies is how you choose the split: equal groups, explicit sizes, per-die groups, or "whatever is left".*

```mermaid
flowchart LR
    A["cudaDeviceGetDevResource<br/>(all SMs)"] --> B["cudaDevSmResourceSplit /<br/>SplitByCount"]
    B --> C1["group 0"]
    B --> C2["group 1"]
    B --> R["remainder<br/>(no guarantees)"]
    C1 --> D1["cudaDevResourceGenerateDesc<br/>(+ optional work-queue config)"]
    C2 --> D2["cudaDevResourceGenerateDesc"]
    D1 --> E1["cudaGreenCtxCreate"]
    D2 --> E2["cudaGreenCtxCreate"]
    E1 --> F1["cudaExecutionCtxStreamCreate<br/>-> latency-critical kernels"]
    E2 --> F2["cudaExecutionCtxStreamCreate<br/>-> throughput kernels"]
```

### Splitting the GPU in CUDA C++

A minimal version, using the runtime calls exactly as the Programming Guide does (error checks shortened):

```cpp
cudaSetDevice(0);                                   // 1
cudaDevResource all = {};
cudaDeviceGetDevResource(0, &all, cudaDevResourceTypeSm);           // 2

unsigned int nGroups = 1;                           // 3
cudaDevResource crit = {}, rest = {};
cudaDevSmResourceSplitByCount(&crit, &nGroups, &all, &rest,
                              0 /*useFlags*/, 16 /*minCount*/);     // 4

cudaDevResourceDesc_t critDesc, restDesc;
cudaDevResourceGenerateDesc(&critDesc, &crit, 1);   // 5
cudaDevResourceGenerateDesc(&restDesc, &rest, 1);

cudaExecutionContext_t critCtx, restCtx;
cudaGreenCtxCreate(&critCtx, critDesc, 0, 0);       // 6
cudaGreenCtxCreate(&restCtx, restDesc, 0, 0);

cudaStream_t critS, restS;
cudaExecutionCtxStreamCreate(&critS, critCtx, cudaStreamDefault, 0); // 7
cudaExecutionCtxStreamCreate(&restS, restCtx, cudaStreamDefault, 0);

long_kernel<<<grid, block, 0, restS>>>(...);        // 8
critical_kernel<<<g2, b2, 0, critS>>>(...);
```

Line by line:
1. Initialize the primary context first; the guide notes this avoids extra initialization cost inside `cudaGreenCtxCreate`.
2. Ask for the device's whole SM resource. CUDA fills in `smCount` and the alignment fields.
3. `nGroups` is in/out: you ask for one group, and CUDA may lower it if the request cannot be met.
4. Carve one group of at least 16 SMs; everything else goes to `rest`. The remainder is usable, but the guide warns it has no SM-count or co-scheduling guarantees.
5. Wrap each resource in a descriptor (a descriptor may also carry one work-queue config).
6. Create one green context per descriptor; `flags` must be 0.
7. Create a stream in each context. With `cudaStreamDefault` it behaves like a non-blocking stream, so it does not synchronize with the legacy default stream.
8. Launch as usual. The critical kernel can only use its 16 SMs, and the long kernel can never take them.

Resources from a split cannot be re-split until a descriptor and context are made from them, so plan the partition shape before you create contexts ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)).

### Worked Example - Splitting an H100

An H100 SXM has 132 SMs and, on CC 9.0, an SM alignment of 8.

$$
\text{usable SMs} = 8 \left\lfloor \frac{132}{8} \right\rfloor = 128, \qquad \text{leftover} = 132 - 128 = 4
$$

*Reading:* aligned groups can cover at most 128 SMs; 4 SMs can only live in the unguaranteed remainder.

- Asking for **16 + 112** (the guide's scenario) uses exactly 128 aligned SMs; the critical kernel gets $16/132 \approx 12\%$ of the GPU.
- Asking for **groups of 11** with default flags gives **groups of 16**, because 11 rounds up to the next multiple of 8 ([[MIG and MPS - Sharing a GPU]] notes the same rounding on a 132-SM GH200). So `SplitByCount(minCount = 11)` returns 8 groups of 16 (128 SMs) plus a 4-SM remainder, not 12 groups of 11.
- With `cudaDevSmResourceSplitIgnoreSmCoscheduling`, groups of 12 become possible (multiples of 2), but a kernel that launches clusters wider than the hardware minimum may no longer fit.

The lesson: choose partition sizes in the device's own alignment units, and query the actual `smCount` of each result rather than trusting the request.

### Heterogeneous Splits, Discovery and Backfill

`cudaDevSmResourceSplit` (13.1+) takes an array of `cudaDevSmResourceGroupParams`, one per group, so one call can make, say, a 16-SM, a 32-SM and an 80-SM group ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)):

| Field or flag | Effect |
|---|---|
| `smCount` | Requested size; must end up a multiple of 2 and of `coscheduledSmCount` |
| `smCount = 0` | **Discovery mode**: CUDA computes the size from the other fields and writes it back; with `result = nullptr` it is a dry run |
| `coscheduledSmCount`, `preferredCoscheduledSmCount` | Cluster sizes the group must be able to host (0 means the device default) |
| `cudaDevSmResourceGroupBackfill` | Top the group up with extra SMs that carry no co-scheduling guarantee beyond one cluster |
| `cudaDevSmResourceGroupLocalityDomainId` + `localityDomainId` | Take SMs only from one locality domain (below) |

Groups are evaluated from index 0 upward, so put the group that must get exact SMs first; a later backfill group then soaks up what is left.

### Locality Domains - Pinning Compute Next to Memory

A B200 or B300 is two compute dies joined by a die-to-die link, each with its own L2 slices and memory controllers. CUDA normally hides this: `cudaMalloc` stripes memory across both dies and the block scheduler uses SMs on both ([[Blackwell Architecture]]; the hardware side, AMD's XCD equivalent and the cost of crossing are in [[Multi-Die GPUs and Locality Domains]]). CUDA 13.4 exposed the dies as **locality domains**: "a portion of a GPU that contains streaming multiprocessors (SMs) and device memory" ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)).

| Step | API ([CUDA Programming Guide 4.8](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)) |
|---|---|
| How many domains, how many SMs each | `cudaDevAttrLocalityDomainCount`, `cudaDevAttrLocalityDomainMultiprocessorCount` (the *stable* SM count per domain) |
| Compute on one die | `cudaDevSmResourceSplit` with `cudaDevSmResourceGroupLocalityDomainId` and `localityDomainId = d`, then a green context as usual |
| Use the die's extra SMs too | add `cudaDevSmResourceGroupLocalityDomainSupplementalSms` (13.5); partitions may then differ in size |
| Memory on one die | a memory pool with `location.type = cudaMemLocationTypeDeviceLocalityDomain`, then `cudaMallocFromPoolAsync`; or `cuMemCreate` with `CU_MEM_LOCATION_TYPE_DEVICE_LOCALITY_DOMAIN` |
| Check placement | `cudaMemPoolAttrLocalityDomainId`, or `localityDomainOrdinal` from `cudaPointerGetAttributes` (-1 if not localized) |

Before 13.4 the only way to get per-die placement was MPS's MLOPart mode (CUDA 13.1), which presents each die of a B200 or B300 as its own smaller CUDA device ([NVIDIA, Dec 2025](https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/)); it still matters as the guide's workaround for code that uses plain `cudaMalloc`. Two rules from the guide matter most: localizing **only** compute or **only** memory "typically does not help", and plain `cudaMalloc`, managed memory, MIG, vGPU, NUMA mode and Windows all see a single domain. A typical pattern is fork/join: one localized stream (and pool) per die, an event to fork from a parent stream, and join events back; under stream capture the kernel nodes keep their per-die SMs.

How big is the effect? Scitix measured eight B300s on CUDA 13.4 ([arXiv 2611.07535](https://arxiv.org/abs/2611.07535)):

| Measurement | Same die | Other die | Change |
|---|---|---|---|
| Dependent HBM read latency (256 MB buffer) | 295.3 ns | 488.8 ns | +193 ns |
| L2-resident read latency (8 MB) | | | about +3 ns |
| Streaming read bandwidth (256 MB) | 100% | ~73% | -27% |
| Write bandwidth (8 MB) | 3699 GB/s | 2440 GB/s | -34% |

And on real kernels: a DeepGEMM FP8 GEMM with resident weights ran **1.37x** faster with both compute and memory localized (0.75x memory-only, 1.03x compute-only, and 1.74x *slower* with mismatched placement); a 2-rank NCCL All-Gather at 1 MB ran about 1.44x faster with compute pinned to a die, while an MPS control with the same SM count spread over both dies gained nothing. But localizing a large streaming copy made it about 0.53x as fast, because one die's memory controllers carry all the traffic. Localized allocation above 32 MiB was also slow in the 13.4 driver, so allocate once into a warmed pool.

### Green Contexts in CUDA Graphs

The stream a [[CUDA Graphs|graph]] is launched on only supplies ordering; each kernel node carries its own context ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)):

- **Stream capture:** nodes take the execution context of the stream that captured them, so capturing from green-context streams bakes the partition into the graph.
- **Explicit construction:** use `cudaGraphAddNode` with `cudaGraphNodeTypeKernel` and set `cudaKernelNodeParamsV2.ctx`; the older `cudaGraphAddKernelNode` cannot name a context.
- **Mixed graphs:** different nodes of one graph may belong to different green contexts, which is how GC-MoE runs dispatch and GEMM side by side inside one child graph.
- **Checking:** Nsight Systems with `--cuda-graph-trace node`, or `cuGraphKernelNodeGetParams`, shows which context each node ran in ([[Profiling with Nsight Compute and Nsight Systems]]).

### How Much Does a Smaller Partition Cost?

A kernel on $s$ of the GPU's $S$ SMs is limited by whichever runs out first, its share of compute or the memory bandwidth it can still pull:

$$
T(s) \approx \max\!\left( \frac{W}{s \cdot F_{\text{SM}}},\ \frac{Q}{B(s)} \right)
$$

where $W$ is the kernel's FLOPs, $F_{\text{SM}}$ the per-SM throughput, $Q$ the bytes it moves, and $B(s)$ the HBM bandwidth $s$ SMs can sustain. $B(s)$ rises with $s$ but saturates well before $s = S$, because a modest fraction of the SMs can already keep the memory system full ([[Roofline Model and Arithmetic Intensity]]).

*Reading:* a compute-bound kernel slows in proportion to the SMs you take away; a memory-bound kernel barely notices until $B(s)$ starts to drop.

Worked example with real numbers (GC-MoE on B300, [arXiv 2611.04222](https://arxiv.org/abs/2611.04222)): the B300 has 148 SMs. GC-MoE gives token dispatch 20 and the expert grouped GEMM 128, so the GEMM loses

$$
1 - \frac{128}{148} = 13.5\%
$$

of the SMs. In decode the GEMM is bandwidth-bound, so its $T(s)$ hardly changes, and running dispatch concurrently on its own SMs (instead of sharing SMs and synchronizing) made the whole MoE layer **1.11x faster on average** across 54 shapes. At 256 tokens per rank, where the GEMM becomes compute-bound, the gain narrows to roughly 1.01 to 1.13x: the first term of $T(s)$ starts to bite.

## ***Where It Is Now***
---
*As of November 2026, green contexts are the standard way to reserve SMs inside one process: LLM servers, MoE kernels, robotics frameworks and Python libraries all use them, and CUDA uses the same API to expose multi-die GPUs.*

- **CUDA 13.5 (Nov 4, 2026).** Localized partitions previously used only the guaranteed SM count per domain, leaving extra SMs outside; the new supplemental-SMs flag adds them, and discovery mode reports each partition's size so the application can split work unevenly. MPS SM partitions can now lend idle SMs (`--shareable=true`) and borrow beyond their base (`--max-chunks`) ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)).
- **Multi-die is the new frontier.** The Scitix B300 study (Nov 2026) is the first public characterization of locality domains: big wins for GEMMs on resident weights and SM-issued collectives, losses for bandwidth-bound streaming, and an allocation-overhead bug they patched for about 7x faster 1 GiB `cuMemCreate` ([arXiv 2611.07535](https://arxiv.org/abs/2611.07535)).
- **MoE overlap.** GC-MoE (Alibaba, Nov 2026) puts expert-parallel dispatch and FP8xFP4 grouped GEMM in two green contexts inside one CUDA Graph and beats DeepGEMM's Mega MoE at all 54 measured points on H20 and B300 (mean 1.19x on H20, 1.11x on B300) ([arXiv 2611.04222](https://arxiv.org/abs/2611.04222)). See [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]], [[Grouped GEMM and Ragged Batches]] and [[Megakernels]].
- **Prefill/decode on one GPU.** SGLang ships PD-Multiplexing behind `--enable-pdmux` with a YAML file of `[prefill_sm, decode_sm, decode_bs_threshold]` splits that must sum to the GPU's SM count (the example targets a 132-SM H200) ([SGLang docs](https://docs.sglang.ai/advanced_features/pd_multiplexing.html)). The original work reported up to 3.06x goodput over chunked prefill on 8x A100 ([LMSYS](https://lmsys.org/blog/2025-09-28-pdmux)). Nexus (2025) pre-creates every partition layout at startup and switches between them with hysteresis, reporting up to 2.2x throughput over vLLM on L20 GPUs ([arXiv 2507.06608](https://arxiv.org/abs/2507.06608)). PD-Multiplexing was published at ASPLOS 2026 under the name MuxWise ([arXiv 2504.14489v3](https://arxiv.org/html/2504.14489v3)). See [[Prefill-Decode Multiplexing on One GPU]] and [[LLM Serving]].
- **Libraries and frameworks.** FlashInfer ships a `green_ctx` module with `split_device_green_ctx` and `split_device_green_ctx_by_sm_count` for splitting a device from Python ([FlashInfer docs](https://docs.flashinfer.ai/api/green_ctx.html)); NVIDIA Holoscan has a `CudaGreenContextPool` resource with `sms_per_partition` and a default partition for sensor-processing operators ([Holoscan 4.2](https://docs.nvidia.com/holoscan/archive/4.2.0/api/cpp/classholoscan_1_1cudagreencontextpool.html)); and cuda.core 1.1 (CUDA 13.4) expanded green-context work-queue configuration from Python ([NVIDIA](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/); [[Numba and CuPy]]).

## ***Trade-offs & Open Problems***
---
*Green contexts trade throughput for predictability. They fence off SMs, but not bandwidth, L2 or the front end, and choosing the split is still a profiling exercise.*

- **Reserved SMs idle when unused.** A 16-SM partition for a critical kernel that runs 10% of the time wastes most of 12% of the GPU. Oversubscribed (overlapping) green contexts are allowed but "should be used judiciously", and MPS's new lend/borrow mode has no green-context equivalent yet.
- **Bandwidth and L2 are shared.** Every author who used green contexts for serving (PD-Multiplexing, Nexus) hit the same wall: SM isolation does not isolate memory traffic, so they fall back on offline-profiled latency models per model and GPU.
- **Concurrency is still a hope.** Shared work queues, the remainder partition's lack of guarantees, and driver decisions mean two green contexts may still serialize; the guide says to measure. Balanced work-queue scopes help but are hints.
- **Repartitioning is not free.** Resources cannot be re-split while in use, so dynamic systems pre-create a menu of layouts (Nexus, SGLang's `sm_group_num`) and switch streams, rather than resizing a context. Nexus notes that switching can cause temporary underutilization or stalls.
- **Alignment wastes SMs.** On 132-SM Hoppers, 4 SMs never land in an aligned group; on two-die parts the stable per-domain count left SMs out until 13.5's supplemental SMs.
- **Locality is workload-specific.** Pinning to a die can help a GEMM by 1.37x or halve a streaming copy. There is no automatic policy yet; the Scitix advice is to benchmark both dies with the real rank mapping.
- **Interaction with other scheduling features.** Large [[Thread Block Clusters and Distributed Shared Memory|clusters]] need partitions with matching `coscheduledSmCount`; [[Persistent Kernels and Stream-K|persistent kernels]] sized by `multiProcessorCount` must read the partition's SM count instead; and [[Forward Progress and Inter-Block Synchronization|co-residency assumptions]] change when a grid only sees part of the GPU.
- **Open question:** whether CUDA will grow true block-level preemption or bandwidth partitioning so that reserving SMs is no longer the only lever. LithOS-style TPC-level OS scheduling ([[MIG and MPS - Sharing a GPU]]) is the research answer today; the hardware and software preemption options are compared in [[GPU Preemption and Time-Slicing]].

## ***Resources***
---
*Start with the Programming Guide's two chapters, then the papers that measured real workloads.*

- [CUDA Programming Guide 4.6: Green Contexts](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html): NVIDIA. The canonical walkthrough: resources, splits, work queues, MPS/MIG comparison, graphs, the H100 16/112 example.
- [CUDA Programming Guide 4.8: Locality Domains](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html): NVIDIA. Per-die SM groups and memory pools, supplemental SMs, exclusions.
- [CUDA Driver API: Green Contexts (13.5)](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__GREEN__CONTEXTS.html): alignment rules, flags, work-queue scopes. Compare [12.4.1](https://docs.nvidia.com/cuda/archive/12.4.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html), [12.6.1](https://docs.nvidia.com/cuda/archive/12.6.1/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html), [12.9.2](https://docs.nvidia.com/cuda/archive/12.9.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html) and [13.1.2](https://docs.nvidia.com/cuda/archive/13.1.2/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html) to see the API grow.
- [CUDA 13.1 release blog](https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/): NVIDIA, Dec 4, 2025. Runtime green contexts, split API, work queues, MPS static partitioning, MLOPart.
- [CUDA 13.4 release blog](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/): NVIDIA, Sep 9, 2026. Locality domains, MPS v3.
- [CUDA 13.5 release blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/): NVIDIA, Nov 4, 2026. Supplemental SMs, discovery mode, MPS SM lending.
- [Characterizing CUDA Locality Domains on Blackwell GPUs](https://arxiv.org/abs/2611.07535): Wang, Zhou, Jiang, Zhao (Scitix AI), Nov 2026. B300 latency, bandwidth and kernel measurements.
- [GC-MoE](https://arxiv.org/abs/2611.04222): Li, Liu, Lan (Alibaba), Nov 2026. Dispatch and grouped GEMM in separate green contexts; code at github.com/Bruce-Lee-LY/gc-moe.
- [PD-Multiplexing](https://arxiv.org/abs/2504.14489) and [LMSYS post](https://lmsys.org/blog/2025-09-28-pdmux), 2025; [SGLang PD Multiplexing docs](https://docs.sglang.ai/advanced_features/pd_multiplexing.html).
- [Nexus: Proactive Intra-GPU Disaggregation of Prefill and Decode](https://arxiv.org/abs/2507.06608): Shi, Cai, Du (NTU), 2025.
- [FlashInfer green_ctx](https://docs.flashinfer.ai/api/green_ctx.html) and [Holoscan CudaGreenContextPool](https://docs.nvidia.com/holoscan/archive/4.2.0/api/cpp/classholoscan_1_1cudagreencontextpool.html): library wrappers.
- [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437): the hand-rolled precedent, 20 SMs reserved for communication kernels.

## ***Related Notes***
---
*The scheduling and sharing notes this one sits between.*

- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — Work queues as hardware channels; what limits concurrent streams.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Research schedulers that use SM partitions, slicing and feed control to protect inference SLOs.
- [[MIG and MPS - Sharing a GPU]] — Multi-process sharing; green contexts are the in-process member of the family.
- [[Streams, Events and Async Execution]] — Streams, priorities and why priorities do not reserve SMs.
- [[Programmatic Dependent Launch]] — The other way to shave latency between kernels, by overlap instead of reservation.
- [[CUDA Graphs]] — Kernel nodes carry their own execution context.
- [[Occupancy and Latency Hiding]] — How blocks fill SMs, and occupancy queries that respect a partition.
- [[Thread Block Clusters and Distributed Shared Memory]] — Why partitions come in co-schedulable units.
- [[Blackwell Architecture]] — The two-die design behind locality domains.
- [[GPU Memory Hierarchy]] — L2 slices and HBM controllers per die.
- [[Roofline Model and Arithmetic Intensity]] — Why memory-bound kernels tolerate fewer SMs.
- [[Persistent Kernels and Stream-K]] — Grids sized to the SM count must read the partition's count.
- [[Forward Progress and Inter-Block Synchronization]] — Co-residency assumptions under partitions.
- [[Work Stealing and Dynamic Load Balancing]] — The opposite policy: let idle SMs take work.
- [[Grouped GEMM and Ragged Batches]] — The expert GEMM in GC-MoE.
- [[Megakernels]] — The single-kernel alternative to overlapping separate kernels.
- [[Multi-GPU Communication - NVLink and NCCL]] — Communication kernels that benefit from reserved, die-local SMs.
- [[Profiling with Nsight Compute and Nsight Systems]] — Verifying which partition each kernel ran in.
- [[Numba and CuPy]] — Python access through cuda.core.
- [[Prefill-Decode Multiplexing on One GPU]] — The serving design built on green contexts: latency models, contention margins, layer-wise prefill.
- [[Multi-Die GPUs and Locality Domains]] — Why the dies differ, what crossing costs on B300 and MI300X, and AMD's alternatives.
- [[LLM Serving]] — Prefill/decode multiplexing on one GPU.
- [[Mixture of Experts]] — The models behind dispatch/GEMM overlap.
- [[GPU Preemption and Time-Slicing]] — Preempting instead of reserving SMs.
