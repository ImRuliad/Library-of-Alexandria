---
tags:
  - gpu-programming
  - cuda
  - dynamic-parallelism
  - cuda-graphs
  - device-launch
  - irregular-workloads
  - launch-overhead
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/device-callable-apis.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html
  - https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch
  - https://docs.nvidia.com/cuda/archive/12.0.0/cuda-toolkit-release-notes/index.html
  - https://forums.developer.nvidia.com/t/cudadevicesynchronize-from-device-code-is-deprecated/215900
  - https://techpowerup.com/gpu-specs/docs/nvidia-gk110-210-compute-architecture.pdf
  - https://nvidianews.nvidia.com/news/nvidia-pioneers-new-standard-for-high-performance-computing-with-tesla-gpus-built-on-kepler-architecture
  - https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf
  - https://arxiv.org/pdf/2201.02789
  - https://www.research-collection.ethz.ch/handle/20.500.11850/560988
  - https://par.nsf.gov/servlets/purl/10048265
  - https://arxiv.org/pdf/2604.07609
  - https://arxiv.org/pdf/2610.13809
  - https://www.lmsys.org/blog/2026-08-17-advanced-cuda-graph
  - https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html
  - https://rocm.docs.amd.com/projects/HIP/en/docs-6.0.0/reference/kernel_language.html
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Work You Only Discover While Running|Work You Only Discover While Running]]
- [[#Foundations|Foundations]]
    - [[#Parent, Child and Tail|Parent, Child and Tail]]
    - [[#What Each Side Can See|What Each Side Can See]]
    - [[#Two Mechanisms, One Idea|Two Mechanisms, One Idea]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#CDP2 - Launching Kernels From a Kernel|CDP2: Launching Kernels From a Kernel]]
    - [[#The Three Device Streams|The Three Device Streams]]
    - [[#Limits and Resources|Limits and Resources]]
    - [[#Device Graph Launch|Device Graph Launch]]
    - [[#A Device-Side Scheduler Loop|A Device-Side Scheduler Loop]]
    - [[#When a Child Launch Pays Off|When a Child Launch Pays Off]]
    - [[#Making CDP Fast - Thresholding, Coarsening, Aggregation|Making CDP Fast: Thresholding, Coarsening, Aggregation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*CUDA lets a running kernel create more GPU work without asking the CPU, in two ways: launching ordinary kernels from device code (Dynamic Parallelism, CDP) and launching pre-built CUDA Graphs from device code (device graph launch). Both trade a host round trip for a device-side launch that still costs microseconds, which is why fine-grained irregular work usually goes to in-kernel queues instead.*

- **CDP:** a thread calls `child<<<grid, block, smem, stream>>>(...)` inside a kernel. The launching grid is the *parent*, the new one the *child*, and the parent is not complete until all its children are ([CUDA Programming Guide, Dynamic Parallelism](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)).
- **CDP2 (CUDA 12.0+):** the current version. Device-side `cudaDeviceSynchronize` is gone; instead a parent puts follow-up work in the **tail launch** stream (runs after the parent and all its children finish) or launches independent children into the **fire-and-forget** stream. CDP2 is the only version on compute capability 9.0 and newer.
- **Device graph launch (CUDA 12.0+):** a graph instantiated with `cudaGraphInstantiateFlagDeviceLaunch` and uploaded can be launched by a kernel inside another graph, as fire-and-forget, tail or sibling work. A graph can tail-launch itself, which gives a GPU-resident scheduler loop ([[CUDA Graphs]]).
- **Cost:** device-side launch is cheaper than host launch but not free. On an H100, KTH's Blink measured fire-and-forget graph launch at about 2 µs, tail launch at about 5.5 µs and host launch at 11 to 17 µs ([Blink, Apr 2026](https://arxiv.org/pdf/2604.07609)). Popping a task from a queue inside a persistent kernel is far cheaper, which is why [[Megakernels]] and [[Work Stealing and Dynamic Load Balancing|work queues]] win for many small tasks.
- **Where it is now (Nov 2026):** CDP2 is stable but niche (recursion, adaptive refinement, sample code); research systems use device graph launch to take the CPU off the LLM decode and sensor-processing loops; HIP has no equivalent of CDP.

## ***The Problem***
---
*A kernel's grid size is fixed when the CPU launches it. When the amount of work is only known after the kernel has looked at the data, you either go back to the CPU, overprovision, or build a scheduler inside the kernel. Device-side launch is CUDA's built-in fourth option.*

### Work You Only Discover While Running

Many algorithms generate work as they go:

| Pattern | What appears at runtime | Example |
|---|---|---|
| Recursion | Subproblems whose sizes depend on the data | Quicksort partitions, quadtree subdivision ([[Recursive and Adaptive Algorithms on GPUs]]) |
| Adaptive refinement | Regions that need a finer grid | The GK110 whitepaper's simulation that "zooms in" on areas of interest ([NVIDIA GK110/GK210 whitepaper](https://techpowerup.com/gpu-specs/docs/nvidia-gk110-210-compute-architecture.pdf)) |
| Irregular nested loops | Inner loops whose trip counts vary wildly | High-degree vertices in [[Graph Analytics on GPUs]], long rows in [[Sparse Linear Algebra on GPUs]] |
| Data-dependent pipelines | Which kernel or graph runs next | A scheduler choosing a decompression or inference graph per input |

Without device-side launch there are three ways out, each with a cost:

1. **Round trip to the host.** Copy a count back, decide on the CPU, launch again. Each step pays a device-to-host sync plus a host launch, which is what [[CUDA Graphs]] and [[Programmatic Dependent Launch]] were built to avoid.
2. **Flatten and balance up front.** Measure work with a prefix sum and split it evenly before the launch ([[Parallel Reduction and Scan]], the static schemes in [[Work Stealing and Dynamic Load Balancing]]). Great when the work is known at kernel start, awkward for recursion.
3. **Schedule inside one kernel.** A [[Persistent Kernels and Stream-K|persistent kernel]] pulls tasks from a queue. Fast, but you write the scheduler, and it must respect [[Forward Progress and Inter-Block Synchronization|forward-progress rules]].

Dynamic parallelism offers a fourth: let a thread launch exactly the grid the data calls for, in place. The CUDA guide pitches it as letting launch decisions be made "at runtime by device threads" and as a way to express recursion without rewriting it into flat parallelism ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)).

## ***Foundations***
---
*Device-side launch is ordinary kernel launch moved into device code, with a nesting rule (parents wait for children), a narrow memory-visibility contract, and named streams that replace device-side synchronization.*

### Parent, Child and Tail

- **Parent and child.** A thread that launches a grid belongs to the parent grid; the new grid is a child. Nesting is proper: a parent counts as complete only when all its children are, and the runtime enforces this implicitly ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)).
- **Asynchronous.** A device launch returns immediately to the launching thread. There is no guarantee the child starts before the parent reaches its end.
- **No device-side wait in CDP2.** A CDP2 parent cannot block on its child. To consume a child's results, it launches a further kernel into the *tail launch* stream, which runs after the parent and everything it launched have finished.
- **Inherited configuration.** Device-wide settings such as cache configuration and stack-size limits come from the parent; a kernel cannot be reconfigured from the device.

```mermaid
sequenceDiagram
    participant H as Host
    participant P as Parent grid
    participant C as Child grids
    participant T as Tail grid
    H->>P: launch parent<<<...>>>
    P->>C: child A (fire-and-forget)
    P->>C: child B (fire-and-forget)
    Note over C: A and B may run concurrently with each other and with P
    P->>T: tail<<<..., cudaStreamTailLaunch>>>
    Note over P,C: parent finishes, children finish
    C-->>T: all non-tail work done
    T->>T: reads children's results
    T-->>H: parent's launch complete, next work in host stream may start
```

### What Each Side Can See

The memory contract is narrow, and most CDP bugs live here ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)):

| Memory | Shared between parent and child? | Rule |
|---|---|---|
| Global and mapped | Yes | A child sees the parent's writes made *before* the launch; later parent writes are not guaranteed visible |
| Texture | Read-only for children | Coherent only at child launch and completion |
| Shared | No | A pointer to the parent's shared memory is invalid in the child |
| Local | No | Passing a pointer to local memory is illegal; allocate child arguments from global memory |

Two practical consequences:

- If the whole block's writes must be visible to the child, put a `__syncthreads()` before the launch. The guide's example needs it for all 256 values to reach the child.
- The parent cannot see the child's writes before the parent exits. Work that reads them goes in the tail launch stream. `__isGlobal()` checks at runtime whether a pointer is safe to pass to a child.

### Two Mechanisms, One Idea

| | CUDA Dynamic Parallelism | Device graph launch |
|---|---|---|
| What gets launched | A kernel, with any grid size chosen at runtime | A pre-instantiated, pre-uploaded [[CUDA Graphs|CUDA graph]] |
| Who may launch | Any thread of any kernel built with relocatable device code | A kernel running inside another graph |
| Shape decided | At launch, by the device thread | At instantiation, on the host |
| Build | `-rdc=true` and `-lcudadevrt` | Graph API only; graph contents restricted |
| Best for | Recursion, data-sized child grids | Choosing among known pipelines; GPU-resident loops |

A useful way to remember it: CDP lets the GPU decide *how much* work to launch; device graph launch lets it decide *which* known work to launch, and when.

## ***How We Got Here***
---
*Dynamic parallelism shipped with Kepler in 2012 as a headline feature, spent a decade being outperformed by hand-flattened code and compiler workarounds, and was redesigned in CUDA 12.0 alongside device graph launch.*

```mermaid
timeline
    title Device-side launch in CUDA
    2012 : Kepler GK110 (CC 3.5) : Dynamic Parallelism and the Grid Management Unit
    2014-2017 : Studies of CDP overhead : DTBL hardware proposal : KLAP and SPAWN
    2022 : CUDA 11.6 deprecates device-side cudaDeviceSynchronize : CGO compiler framework 43x over naive CDP
    Dec 2022 : CUDA 12.0 : CDP2 with tail and fire-and-forget streams : Device graph launch
    2023-2026 : Hopper and later run CDP2 only : Device-launched graphs in GPU-resident serving research
```

- **2012, Kepler.** NVIDIA announced Dynamic Parallelism with the GK110-based Tesla K20 in May 2012 ([NVIDIA press release, May 15, 2012](https://nvidianews.nvidia.com/news/nvidia-pioneers-new-standard-for-high-performance-computing-with-tesla-gpus-built-on-kepler-architecture)); "Dynamic Parallelism is introduced with Kepler GK110." The whitepaper says it "allows the GPU to generate new work for itself, synchronize on results, and control the scheduling of that work", managed by a new Grid Management Unit that holds pending and suspended grids ([NVIDIA GK110/GK210 whitepaper](https://techpowerup.com/gpu-specs/docs/nvidia-gk110-210-compute-architecture.pdf)). The original API (now called CDP1) let a parent call `cudaDeviceSynchronize()` to wait for its children. CUDA's samples showed the intended uses: `cdpSimpleQuicksort`, `cdpAdvancedQuicksort`, `cdpQuadtree`, `cdpBezierTessellation` and a `cdpLUDecomposition` sample later removed in CUDA 10.0 ([CUDA Samples 11.6](https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html)).
- **2014 to 2017, measuring the pain.** Wang and Yalamanchili's characterization found that irregular applications launch many small child grids, causing inefficiency, and Dynamic Thread Block Launch (DTBL) proposed hardware for "lightweight dynamic launching of thread blocks rather than heavyweight dynamic launching of entire grids", which never shipped (both as summarized in [Olabi et al., CGO 2022](https://arxiv.org/pdf/2201.02789)). The SPAWN work (Tang et al.) modeled child launch latency, using measurements from earlier work, as $1721x + 20210$ GPU cycles, with $x$ child kernels launched per warp, and cut child launches by 73% on average by deciding at runtime whether to launch ([Tang et al.](https://par.nsf.gov/servlets/purl/10048265)).
- **2016, KLAP.** El Hajj et al. blamed "high kernel launch overhead, limited number of simultaneous kernels, and limited depth of dynamic calls", and showed that overflowing the pending-launch pool "can greatly penalize execution time". Aggregating many child launches into one grid gave a 6.58× geometric-mean speedup over plain CDP on Kepler and Maxwell GPUs with CUDA 7.5 ([KLAP, MICRO 2016](https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf)).
- **2022, compiler fixes.** Olabi, Gómez-Luna, Mutlu, Hwu and El Hajj added thresholding and coarsening to aggregation in a compiler. On a V100 they were 43.0× faster than plain CDP and 8.7× faster than the same applications written without CDP ([CGO 2022](https://arxiv.org/pdf/2201.02789); venue per [ETH Research Collection](https://www.research-collection.ethz.ch/handle/20.500.11850/560988)). The second number matters: with enough engineering, device-side launch beat the flat versions.
- **2022, CDP2 and device graph launch.** Device-side `cudaDeviceSynchronize` was deprecated in CUDA 11.6 and dropped for compute_90 and newer (quoted from the docs in [NVIDIA forums](https://forums.developer.nvidia.com/t/cudadevicesynchronize-from-device-code-is-deprecated/215900)). CUDA 12.0 shipped "revamped CUDA Dynamic Parallelism APIs" with "substantial performance improvements vs. the legacy" APIs, and device-side graph launch in the same release ([CUDA 12.0 release notes](https://docs.nvidia.com/cuda/archive/12.0.0/cuda-toolkit-release-notes/index.html); [NVIDIA blog, Dec 2022](https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch)).

## ***How It Works***
---
*CDP2 is a kernel launch with a stream argument that must be one of three device stream kinds. Device graph launch is `cudaGraphLaunch` from device code with graph-specific named streams. Both are bounded by a fixed launch pool and by microsecond-scale launch cost.*

### CDP2 - Launching Kernels From a Kernel

A common use: in a graph traversal, process low-degree vertices inline and give each high-degree vertex its own child grid.

```cuda
__global__ void expand(const int* rowptr, const int* col, int* visited, int v) {
    int e = rowptr[v] + blockIdx.x * blockDim.x + threadIdx.x;
    if (e < rowptr[v + 1]) visited[col[e]] = 1;
}

__global__ void finish_level(int* visited, int n);

__global__ void bfs_level(const int* frontier, int nf,
                          const int* rowptr, const int* col, int* visited, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < nf) {
        int v = frontier[i];
        int deg = rowptr[v + 1] - rowptr[v];
        if (deg >= 256) {
            expand<<<(deg + 255) / 256, 256, 0, cudaStreamFireAndForget>>>(rowptr, col, visited, v);
        } else {
            for (int e = rowptr[v]; e < rowptr[v + 1]; ++e) visited[col[e]] = 1;
        }
    }
    if (blockIdx.x == 0 && threadIdx.x == 0)
        finish_level<<<(n + 255) / 256, 256, 0, cudaStreamTailLaunch>>>(visited, n);
}
// build: nvcc -arch=sm_90 -rdc=true bfs.cu -lcudadevrt
```

Line by line:

- `expand` is an ordinary kernel. Each thread handles one edge of vertex `v`, so a vertex with 10,000 edges gets 40 blocks of 256 threads.
- In `bfs_level`, each thread takes one frontier vertex and reads its degree from the CSR row pointers.
- `deg >= 256` is a **threshold**: only vertices with enough edges to fill a child grid get one. The rest loop serially in the parent thread, because a launch costs more than a short loop ([[#When a Child Launch Pays Off|below]]).
- The launch uses `cudaStreamFireAndForget`, so children start as soon as resources allow and do not wait for each other.
- One thread of the whole grid puts `finish_level` in the tail stream. Each grid has one tail stream, and its work starts only after the parent and every child have completed, so `finish_level` sees all the `visited` writes.
- The build line: device-side launch needs relocatable device code (`-rdc=true`) and the device runtime library (`-lcudadevrt`) ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)).

The 256 threshold is a placeholder; the right value depends on launch cost and serial speed, as worked out below.

### The Three Device Streams

| Stream in device code | Ordering | Typical use |
|---|---|---|
| Implicit NULL stream (`S` omitted) | In order for launches from threads of **one block**; launches from different blocks may run concurrently | Simple per-block child work |
| `cudaStreamFireAndForget` | Launches immediately, no dependency on earlier launches; nothing else can depend on it except the parent's implicit end | Independent children; the guide calls it equivalent to a new stream per launch "without stream tracking overhead" |
| `cudaStreamTailLaunch` | Runs after the parent and all its other work (including work launched after the tail launch); multiple tail launches run in order | Consuming children's results; continuing a loop |
| Named streams (`cudaStreamCreateWithFlags(..., cudaStreamNonBlocking)`) | Ordinary stream semantics, shared by all threads of the grid | Explicit concurrency patterns |

Source: [Device Runtime appendix](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/device-callable-apis.html). Further rules from the same appendix and the CDP chapter:

- Neither the tail nor the fire-and-forget stream can record or wait on events (`cudaErrorInvalidValue`).
- Stream handles cannot be passed to parent or child grids. Events are local to the grid that created them, must be created with `cudaEventDisableTiming`, and only `cudaStreamWaitEvent()` is supported; device code cannot call `cudaEventSynchronize`, `cudaEventQuery` or `cudaEventElapsedTime`.
- Each grid has exactly one tail stream. To run several tail grids concurrently, launch fire-and-forget grids from a tail grid.
- A successful launch does not mean the child succeeded. Errors are per thread through `cudaGetLastError()`, and exceptions in a child are reported to the host.

### Limits and Resources

| Resource | Value or rule | Source |
|---|---|---|
| Pending launch slots | `cudaLimitDevRuntimePendingLaunchCount`, default **2048**; event slots are twice that; overflow fails the launch with `cudaErrorLaunchOutOfResources` | [Device Runtime appendix](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/device-callable-apis.html) |
| When limits can change | Only before any kernel launch, from the host with `cudaDeviceSetLimit()` | Same |
| Parameter buffer | At most **4 KB** of kernel arguments per device launch | [CDP chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html) |
| Device-side allocation | Device `cudaMalloc`/`cudaFree` map to device `malloc`/`free`, bounded by `cudaLimitMallocHeapSize` | Device Runtime appendix |
| Overhead on every kernel | Linking the device runtime "may impose an overhead on any kernel which is running at the time, whether or not it invokes kernel launches of its own" | CDP chapter |
| Version mixing | CDP1 and CDP2 code cannot call each other (`cudaErrorCdpVersionMismatch`); CDP1 is opt-in below CC 9.0 with `-DCUDA_FORCE_CDP1_IF_SUPPORTED` and "slated for removal" | CDP chapter |

The last-but-one row is easy to miss: just linking `cudadevrt` into a library can slow kernels that never launch anything, because the device runtime tracks execution for every grid.

Under the hood, a device launch fills a 64-byte-aligned parameter buffer from `cudaGetParameterBuffer()` and submits it with `cudaLaunchDevice()`; that is the interface compilers and PTX programmers target ([CDP chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html); [[PTX and SASS]]).

### Device Graph Launch

Device graph launch keeps the graph model (build on the host, replay cheaply) and moves the *replay decision* to the GPU ([CUDA Programming Guide, CUDA Graphs](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html); [NVIDIA blog](https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch)):

1. **Instantiate on the host** with `cudaGraphInstantiateFlagDeviceLaunch`. The graph's structure is then fixed.
2. **Upload** with `cudaGraphUpload()`, an upload flag at instantiation, or implicitly on a first host launch.
3. **Launch from a kernel** with `cudaGraphLaunch(exec, stream)`, where `stream` must be one of the graph launch streams below. The launching kernel must itself be running inside a graph.

| Mode | Stream constant | Semantics | Limit |
|---|---|---|---|
| Fire-and-forget | `cudaStreamGraphFireAndForget` | Submitted immediately; runs independently as a child of the launching graph | Up to 120 total per execution of the parent graph |
| Tail | `cudaStreamGraphTailLaunch` | Runs when the launching graph and all its children finish; tail launches run one at a time in order | Up to 255 pending; only one pending self-relaunch |
| Sibling | `cudaStreamGraphFireAndForgetAsSibling` | Becomes a child of the launching graph's *parent*, so it does not gate the launcher's tail launches | Counts as fire-and-forget from the parent |

Restrictions on device-launchable graphs:

- Only kernel, memcpy, memset and child-graph nodes, all on one device.
- Kernels inside them may not use dynamic parallelism. Cooperative launches are allowed unless MPS is in use.
- Memcpy only between device memory and pinned, device-mapped host memory; no CUDA arrays.
- Updates happen only on the host and need a re-upload; launching during an update is undefined.
- An executable graph cannot run concurrently with itself: launching it from the device while a previous launch is still running returns `cudaErrorInvalidValue`.
- There is no device-side `cudaStreamSynchronize` or `cudaDeviceSynchronize` for graphs; tail launch is how you express "after".

### A Device-Side Scheduler Loop

The NVIDIA blog's pattern: a one-thread scheduler kernel picks the next job, fires the matching graph, then tail-launches its own graph to run again once the job is done.

```cuda
__device__ int next_job;

__global__ void scheduler(cudaGraphExec_t* job_graphs, const int* job_kind, int njobs) {
    if (threadIdx.x != 0) return;
    int j = next_job;
    if (j >= njobs) return;
    cudaGraphLaunch(job_graphs[job_kind[j]], cudaStreamGraphFireAndForget);
    next_job = j + 1;
    cudaGraphLaunch(cudaGetCurrentGraphExec(), cudaStreamGraphTailLaunch);
}
```

Line by line:

- `next_job` is a global counter that survives across iterations, because each iteration is a new execution of the same graph.
- Only thread 0 acts: launches are per thread, and the guide advises one thread per graph launch to avoid concurrent launches.
- `job_graphs` holds executable-graph handles instantiated on the host with the device-launch flag and uploaded; the same `cudaGraphExec_t` works on host and device.
- The fire-and-forget launch starts the job immediately.
- `cudaGetCurrentGraphExec()` returns the scheduler's own graph; tail-launching it means the next iteration starts only after this iteration and the job it fired have finished. Only one self-relaunch may be pending, which this loop respects.
- The host starts the loop once with `cudaGraphLaunch` on the scheduler's graph; after that the CPU is off the critical path.

Because each iteration waits for the previous job, this loop is serial. Blink, a 2026 CPU-free LLM serving system from KTH ([[GPU-Resident Control Loops]]), instead keeps a persistent scheduler graph that dispatches pre-captured inference graphs as fire-and-forget and polls output buffers for completion. When the 120 fire-and-forget limit is reached it issues one tail launch that replaces itself with a fresh instance, so fire-and-forget covers 120 of every 121 iterations at under 0.03 µs of overhead per decode step ([Blink, arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)).

### When a Child Launch Pays Off

A parent thread holding $n$ items can loop over them itself or launch a child grid. Launch if

$$
n \cdot t_s > L + n \cdot t_p \quad\Longleftrightarrow\quad n > n^* = \frac{L}{t_s - t_p}
$$

where $L$ is the device launch latency, $t_s$ the per-item time of one parent thread looping serially, and $t_p$ the amortized per-item time once a whole child grid works on it.

**In plain words:** a child launch is a fixed toll. It only pays when the serial loop it replaces would take longer than the toll.

**Worked example (illustrative numbers).** Take $L = 5\ \mu s$, close to the 5.5 µs Blink measured for a device tail launch on an H100 (an assumption: they measured graph launch, not CDP kernel launch). Suppose one thread chasing edges serially spends $t_s = 20$ ns per edge, and a child grid processes edges at an amortized $t_p = 1$ ns. Then

$$
n^* = \frac{5000\ \text{ns}}{20 - 1\ \text{ns}} \approx 263 \text{ edges}.
$$

So only vertices with more than about 260 edges deserve a child grid, which is why the snippet above uses a threshold in that range. On a power-law graph most vertices fall below it, so most work stays in the parent.

**Congestion makes it worse.** The Kepler-era launch model SPAWN used, $1721x + 20210$ cycles for $x$ child launches per warp, gives about 21,900 cycles (15.7 µs at 1.4 GHz) for one launch per warp, and about 75,300 cycles (53.8 µs) when all 32 lanes launch ([Tang et al.](https://par.nsf.gov/servlets/purl/10048265)). Launches compete for the same launch machinery and pending pool, so $L$ grows with the number of launchers. Newer GPUs are faster, but the same shape (a per-launch cost that grows under contention) is why the optimizations below exist.

### Making CDP Fast - Thresholding, Coarsening, Aggregation

[Olabi et al., CGO 2022](https://arxiv.org/pdf/2201.02789) automated three transformations in a compiler, building on [KLAP](https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf):

| Transformation | What it does | Measured effect (V100, geomean) |
|---|---|---|
| **Thresholding** | Launch a child only if its thread count clears a threshold; otherwise the parent thread does the work serially | 13.4× faster than plain CDP alone |
| **Coarsening** | Each child block does the work of several original child blocks | 1.22× on top of thresholding plus aggregation |
| **Aggregation** | Combine many parent threads' child launches into one launch at warp, block, multi-block or grid granularity | 12.1× faster than CDP alone (KLAP: 6.58× at kernel granularity) |
| **All three** | | 43.0× over CDP, 8.7× over no CDP, 3.6× over KLAP |

Aggregation is the important idea. Instead of 1,000 threads each launching a 1-block grid, the threads write their requests to a buffer, and one thread launches one grid whose blocks look up which request they serve. That is a [[Work Stealing and Dynamic Load Balancing|static load-balancing]] step done on the device, and it explains why the best CDP code ends up looking like a work queue anyway.

## ***Where It Is Now***
---
*As of November 2026, CDP2 is a stable, documented, rarely chosen tool; device graph launch has found a role in GPU-resident control loops; and the hot path of LLM inference relies on host-launched graphs, PDL and megakernels instead.*

- **CDP2 is the only CDP on modern GPUs.** The current CUDA Programming Guide (13.x; the CDP chapter dated Sep 10, 2026, the device-runtime appendix Oct 31, 2026) keeps the CDP2 model: compute capability 9.0 and newer (Hopper, Blackwell and later) support only CDP2, and CDP1 remains opt-in for older GPUs and "slated for removal from a future version of CUDA" ([CDP chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html)). A kernel JIT-compiled with device-side `cudaDeviceSynchronize` fails to load on CC 9.0+ with `cudaErrorSymbolNotFound`, which still breaks old code moving to new GPUs.
- **Device graph launch in GPU-resident systems.** Blink (KTH, Apr 2026) runs the LLM serving loop's scheduler as a device-launched graph on an H100 with CUDA 13.1; fire-and-forget launch at about 2 µs against 11 to 17 µs from the host saves 4.6 to 7.7 ms over a 512-token generation ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)). An NVIDIA paper on GPU-resident sensor processing (2026) offers device-graph tail relaunch as one way to loop without the host, but defaults to a WHILE conditional node because device-launched graphs cannot contain conditional nodes; on an RTX A6000 the two loops differed by at most 6% in max latency ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).
- **Mainstream serving uses the host.** SGLang's August 2026 write-up of its CUDA graph techniques covers host-side capture, replay and eager fallbacks, with no device-side launch ([LMSYS, Aug 2026](https://www.lmsys.org/blog/2026-08-17-advanced-cuda-graph)). Kernel-boundary costs there are attacked with [[Programmatic Dependent Launch]] and [[Megakernels]], whose on-GPU schedulers dispatch tasks from queues in far less time than any launch.
- **Irregular parallelism moved into kernels.** On Blackwell, hardware-assisted [[Work Stealing and Dynamic Load Balancing|Cluster Launch Control]] lets persistent kernels claim unlaunched blocks, which covers much of the "more work appeared" case without launching anything. DTBL's idea of cheap block-level launch survives in that form rather than as CDP.
- **Portability.** HIP's kernel-language reference states that "HIP lacks dynamic-parallelism support, so `__global__` functions cannot be called from the device" ([HIP docs, ROCm 6.0](https://rocm.docs.amd.com/projects/HIP/en/docs-6.0.0/reference/kernel_language.html)); a Nov 2026 search turned up no ROCm 7.x release adding it (an absence, not a statement). [[MIG and MPS - Sharing a GPU|MPS]] also excludes dynamic parallelism, so CDP code cannot run under MPS.

## ***Trade-offs & Open Problems***
---
*Device-side launch buys flexibility with microseconds per launch, a fixed launch pool, restricted memory sharing and a runtime tax on every kernel. The open question is whether the GPU will ever get launch hardware cheap enough for fine-grained tasks, or whether software schedulers have permanently taken that job.*

| Choice | Wins | Costs |
|---|---|---|
| CDP2 child grids | Expresses recursion and data-sized work directly; no host round trip | µs per launch; 2048 pending slots by default; small children waste the GPU; runtime overhead on all kernels; no HIP/MPS |
| Device graph launch | Reuses optimized graphs; GPU-resident loops; cheaper than host launch | Fixed graph shapes; no CDP or conditional nodes inside; 120 fire-and-forget and 255 tail limits; one running instance per graph |
| Conditional nodes ([[CUDA Graphs]]) | Loops and branches in one host-launched graph | Branch structure fixed at build time |
| Host round trip | Simplest; full API | Sync plus launch per decision |
| Persistent kernel with queues ([[Persistent Kernels and Stream-K]], [[Megakernels]]) | Task dispatch in ns, fine-grained dependencies | You write and verify the scheduler; deadlock risk without co-residency ([[Forward Progress and Inter-Block Synchronization]]) |

Open problems:

- **Cheap hardware launch.** DTBL showed block-level launch could be lightweight in hardware, but no shipped GPU exposes it to software as a launch; Cluster Launch Control lets kernels *steal* blocks, not *create* them.
- **Visibility without a wait.** CDP2 removed the parent's ability to wait for its children, so recursive algorithms that combined results on the way back up must be restructured into tail-launch continuations.
- **Composability.** Device-launched graphs exclude conditional nodes and dynamic parallelism, so a system cannot freely mix the three dynamic-control features; the NVIDIA sensor paper chose conditional nodes partly for this reason.
- **Threshold tuning.** The break-even $n^*$ depends on launch latency under contention, which the documentation does not quantify for current GPUs. Unconfirmed: I found no 2025-2026 public microbenchmark of CDP2 kernel launch latency on Hopper or Blackwell; the device numbers above are for graph launch.

## ***Resources***
---
*Start with NVIDIA's two guide chapters for semantics, the 2022 blog for device graph launch, and the KLAP and CGO papers for why naive CDP is slow.*

**Primary documentation**
- [CUDA Programming Guide: CUDA Dynamic Parallelism](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/dynamic-parallelism.html): NVIDIA, CUDA 13.x. Parent/child model, memory coherence, CDP1 vs CDP2, overhead note.
- [CUDA Programming Guide: Device-Callable APIs, CUDA Device Runtime](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/device-callable-apis.html): NVIDIA, v13.5. Fire-and-forget and tail streams, launch slots, limits.
- [CUDA Programming Guide: CUDA Graphs, Device Graph Launch](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html): NVIDIA, v13.5. Launch modes, 120 and 255 limits, restrictions.
- [Enabling Dynamic Control Flow in CUDA Graphs with Device Graph Launch](https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch): NVIDIA, Dec 2022. Scheduler example and latency comparison.
- [CUDA 12.0 release notes](https://docs.nvidia.com/cuda/archive/12.0.0/cuda-toolkit-release-notes/index.html): NVIDIA, Dec 2022. CDP2 and device graph launch announced.
- [NVIDIA GK110/GK210 compute architecture whitepaper](https://techpowerup.com/gpu-specs/docs/nvidia-gk110-210-compute-architecture.pdf): NVIDIA. Original motivation and the Grid Management Unit.
- [NVIDIA Tesla K20 / Kepler GK110 announcement](https://nvidianews.nvidia.com/news/nvidia-pioneers-new-standard-for-high-performance-computing-with-tesla-gpus-built-on-kepler-architecture): NVIDIA, May 2012. Dynamic parallelism's debut.
- [HIP kernel language reference](https://rocm.docs.amd.com/projects/HIP/en/docs-6.0.0/reference/kernel_language.html): AMD, ROCm 6.0. No dynamic parallelism in HIP.

**Papers**
- [KLAP: Kernel Launch Aggregation and Promotion](https://ielhajj.github.io/publications/paper/paper-klap-micro16.pdf): El Hajj et al., MICRO 2016.
- [A Compiler Framework for Optimizing Dynamic Parallelism on GPUs](https://arxiv.org/pdf/2201.02789): Olabi, Gómez-Luna, Mutlu, Hwu, El Hajj, CGO 2022.
- [Controlled Kernel Launch for Dynamic Parallelism in GPUs (SPAWN)](https://par.nsf.gov/servlets/purl/10048265): Tang et al. Launch-latency model and runtime launch control.
- [Blink: CPU-Free LLM Inference](https://arxiv.org/pdf/2604.07609): Siavashi et al., KTH and RISE, Apr 2026. Device graph launch latencies on H100.
- [GPU-resident Execution for Timing-predictable Sensor Processing Systems](https://arxiv.org/pdf/2610.13809): Sinha et al., NVIDIA, 2026. Tail relaunch vs WHILE nodes.

**Examples and practice**
- [CUDA Samples (11.6 listing)](https://docs.nvidia.com/cuda/archive/11.6.0/cuda-samples/index.html): the `cdp*` samples (quicksort, quadtree, Bezier tessellation).
- [cudaDeviceSynchronize from device code is deprecated](https://forums.developer.nvidia.com/t/cudadevicesynchronize-from-device-code-is-deprecated/215900): NVIDIA forums. Migration advice from CDP1.
- [Advanced CUDA Graph Techniques in SGLang](https://www.lmsys.org/blog/2026-08-17-advanced-cuda-graph): SGLang team, Aug 2026. How a production engine uses host-side graphs.

## ***Related Notes***
---
*Device-side launch sits between host-driven graphs and fully in-kernel scheduling; these notes cover both sides.*

- [[CUDA Graphs]] — Graph capture, conditional nodes and the host side of device graph launch.
- [[Programmatic Dependent Launch]] — The other way to shrink kernel-boundary costs without the CPU.
- [[Megakernels]] — On-GPU task schedulers that replace many launches with queue pops.
- [[Work Stealing and Dynamic Load Balancing]] — Static and dynamic balancing, and Cluster Launch Control.
- [[Persistent Kernels and Stream-K]] — Grids sized to residency that pull work instead of launching it.
- [[Streams, Events and Async Execution]] — Host-side streams and events that the device streams mirror.
- [[CUDA Programming Model]] — Grids, blocks and launches, the basics CDP extends.
- [[CUDA Memory Model and Atomics]] — Why child writes are not visible to the parent before it exits.
- [[Forward Progress and Inter-Block Synchronization]] — Why in-kernel schedulers can deadlock, which device launch avoids.
- [[Cooperative Groups]] — Grid-wide sync, the in-kernel alternative to a tail launch.
- [[Graph Analytics on GPUs]] — High-degree vertices, the classic case for child grids.
- [[Sparse Linear Algebra on GPUs]] — Long rows and the same thresholding question.
- [[Sorting and Hashing on GPUs]] — Quicksort, CDP's demonstration workload, against radix sort.
- [[Parallel Reduction and Scan]] — The prefix sums that flatten irregular work up front.
- [[Occupancy and Latency Hiding]] — Why small child grids leave the GPU idle.
- [[PTX and SASS]] — `cudaLaunchDevice` and the parameter buffer at the PTX level.
- [[MIG and MPS - Sharing a GPU]] — MPS's exclusion of dynamic parallelism.
- [[ROCm and HIP]] — No dynamic parallelism in HIP.
- [[Thread Block Clusters and Distributed Shared Memory]] — Cluster Launch Control on Blackwell.
- [[LLM Serving]] — Where GPU-resident decode loops use device graph launch.
- [[GPU-Resident Task Schedulers]] — In-kernel task queues and dependency counters, the usual alternative to device-side launch for small tasks.
- [[LLM Serving Frontend Overheads on the Host]] — Why serving systems want the host out of the decode loop at all.
- [[GPU-Resident Control Loops]] — Whole serving and sensor loops kept on the GPU: WHILE nodes vs tail relaunch vs persistent schedulers, and Blink's 120 plus 1 trick.
- [[Recursive and Adaptive Algorithms on GPUs]] — Explicit stacks, level-synchronous expansion and non-recursive tree builds, the usual alternatives to recursive child grids.
