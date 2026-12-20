---
tags:
  - gpu-programming
  - cuda
  - cuda-graphs
  - persistent-kernels
  - real-time
  - inference
  - latency
  - jitter
status: complete
sources:
  - https://arxiv.org/pdf/2604.07609
  - https://arxiv.org/pdf/2610.13809
  - https://docs.nvidia.com/holoscan/archive/4.0.0/gpu_resident.html
  - https://nvidia-holoscan.github.io/blog/2026-03-10-holoscan-sdk-4.0
  - https://nvidia-holoscan.github.io/blog/2026-05-13-holoscan-sdk-4.2/
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html
  - https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__MEMOP.html
  - https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes
  - https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch
  - https://arxiv.org/html/2606.23521v1
  - https://www.cs.utexas.edu/~witchel/pubs/kim14osdi-gpunet.pdf
  - https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/
  - https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio
  - https://eso.org/sci/meetings/2023/RTC4AO/02_03_gratadour.pdf
  - https://forums.developer.nvidia.com/t/nanosleep-not-working-as-expected/211217/2
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#The Host Is on Every Iteration|The Host Is on Every Iteration]]
    - [[#What Jitter Costs|What Jitter Costs]]
- [[#Foundations|Foundations]]
    - [[#Five Jobs of a Control Loop|Five Jobs of a Control Loop]]
    - [[#Signals Across the PCIe Boundary|Signals Across the PCIe Boundary]]
    - [[#Three Ways to Keep the Loop on the GPU|Three Ways to Keep the Loop on the GPU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Persistent Kernel With a Mailbox|A Persistent Kernel With a Mailbox]]
    - [[#A WHILE Node That Never Ends|A WHILE Node That Never Ends]]
    - [[#Device-Graph Self-Relaunch|Device-Graph Self-Relaunch]]
    - [[#Blink's 120 Plus 1 Trick|Blink's 120 Plus 1 Trick]]
    - [[#Polling, Sleeping and the Latency It Adds|Polling, Sleeping and the Latency It Adds]]
    - [[#Getting Data In and Results Out|Getting Data In and Results Out]]
    - [[#The Mechanisms Side by Side|The Mechanisms Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A GPU-resident control loop is a loop (wait for input, compute, publish output, repeat) whose every iteration is started and sequenced by the GPU itself, so the host CPU only sets it up and tears it down. It matters wherever host-side jitter, not GPU compute, sets the worst-case latency: LLM decode steps, camera-to-display pipelines and network packet processing.*

- **Why bother:** a CPU-driven loop pays a kernel or graph launch every iteration and inherits Linux scheduling noise. On an H100, KTH's Blink measured a host graph launch at 11 to 17 µs against about 2 µs for a device-side fire-and-forget launch, and under CPU contention vLLM's P99 time to first token went from 150 ms to 20,959 ms ([Blink, arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)).
- **Three mechanisms:** a [[Persistent Kernels and Stream-K|persistent kernel]] that never exits and polls for work; a host-launched [[CUDA Graphs|CUDA graph]] whose root is a **WHILE conditional node** that keeps re-running the body; or a **device-launched graph that tail-launches itself** ([[CUDA Dynamic Parallelism and Device Graph Launch]]).
- **Who uses what (2026):** Blink (LLM serving) runs a persistent scheduler kernel inside a device-launched graph and dispatches pre-captured inference graphs as fire-and-forget children. NVIDIA's Holoscan SDK 4.x and its sensor-processing paper loop with a WHILE node, because device-launched graphs cannot contain conditional nodes ([NVIDIA, arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).
- **Polling is the price:** with no interrupts on the device, the loop learns about new input by reading a flag, a sequence number or a NIC completion queue. Sleeping between polls saves power and SM time but adds up to one sleep interval of latency.
- **Results:** on an RTX 6000 Ada camera pipeline, software processing jitter fell from 1.70 ms (CPU-driven, with GPUDirect RDMA) to 0.01 ms GPU-resident ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)). Blink kept 0.99 to 1.02x of its isolated throughput under heavy CPU interference, while the baselines kept 0.28 to 0.64x ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)).

## ***The Problem***
---
*In the standard model the CPU is the loop: it decides what runs next, launches it, waits, and repeats. Each of those steps crosses PCIe and the OS, so the loop's timing is only as steady as the host.*

### The Host Is on Every Iteration

A typical GPU pipeline that repeats (an LLM decode step, a camera frame, a batch of packets) looks like this from the host:

1. Wait for input (a socket read, a frame-grabber interrupt, a request queue).
2. Decide what to run (batching, scheduling, KV-cache bookkeeping).
3. Launch kernels or a graph ([[Streams, Events and Async Execution]]).
4. Synchronize, then read results back.
5. Publish the output and go to step 1.

Steps 1, 2 and 4 run on CPU threads that Linux can delay, and step 3 goes through the driver and the [[GPU Host Interface - Channels, Pushbuffers and Runlists|host interface]]. [[CUDA Graphs]] shrink step 3 to one call, and [[Programmatic Dependent Launch]] overlaps kernel boundaries, but neither removes the host from the loop. [[LLM Serving Frontend Overheads on the Host]] covers how much of serving time steps 1, 2 and 5 take in Python stacks.

### What Jitter Costs

| Workload | CPU-driven result | Source |
|---|---|---|
| vLLM, Llama-3 8B, H100, with a CPU-heavy colocated job | Throughput 7,475 → 1,961 tok/s; P99 TTFT 150 ms → 20,959 ms | [Blink](https://arxiv.org/pdf/2604.07609) |
| vLLM, SGLang, TensorRT-LLM under pbzip2 or an LLVM build | 28 to 54% of isolated throughput retained | [Blink](https://arxiv.org/pdf/2604.07609) |
| 1080p 60 Hz camera to display, CPU-driven with GPUDirect RDMA | Average 16.2 ms, worst 18.83 ms, jitter 4.83 ms | [NVIDIA sensor paper](https://arxiv.org/pdf/2610.13809) |
| Same pipeline, software processing only | Average 0.96 ms, max 2.60 ms, jitter 1.70 ms | [NVIDIA sensor paper](https://arxiv.org/pdf/2610.13809) |
| Inference loops under host contention (RTX A6000, PREEMPT_RT) | Jitter 1.05 to 2.15 ms across four models | [NVIDIA sensor paper](https://arxiv.org/pdf/2610.13809) |

Blink's authors report that core pinning and [[Cache Partitioning and Memory Bandwidth Regulation|cache partitioning (Intel CAT)]] did not remove the host-side jitter, and the NVIDIA paper says PREEMPT_RT, kernel bypass and core isolation reduce it without removing it. Both conclude the fix is to take the CPU off the per-iteration path entirely.

## ***Foundations***
---
*A control loop has five jobs; moving it to the GPU means finding a device-side way to do each one. The hard ones are noticing new input (the GPU has no interrupts for user code) and starting the next iteration (which normally needs a launch).*

### Five Jobs of a Control Loop

| Job | CPU-driven | GPU-resident |
|---|---|---|
| Notice new input | Interrupt, socket, `epoll` | Poll a flag, sequence number or NIC completion queue in GPU or mapped memory |
| Decide what to run | Host scheduler code | A kernel (often one block or one thread) reads state and picks |
| Launch the work | `cudaGraphLaunch` from the host | Inline in a persistent kernel, a conditional node, or a device-side graph launch |
| Know the work finished | `cudaStreamSynchronize`, events | Poll an output buffer or counter the work writes; or rely on graph ordering |
| Start the next iteration | Loop in host code | Loop in the kernel, WHILE node re-evaluation, or tail launch |

### Signals Across the PCIe Boundary

Even a GPU-resident loop exchanges a few words with something outside the GPU: the host (to start, stop and watch), a NIC or a DPU (to deliver input), or a display or actuator (to take output). The basic tools:

- **Flags in pinned, mapped host memory.** The CUDA C++ memory model treats a naturally aligned 1, 2, 4 or 8-byte load or store on mapped memory as atomic at system scope. Read-modify-write atomics on mapped memory are system-scope atomic only if the device reports `hostNativeAtomicSupported` ([CUDA Programming Guide v13.5, memory model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html)). So a sequence number that one side stores and the other loads works on any platform; a counter that both sides increment does not.
- **Release and acquire.** The writer publishes data, then stores the flag with release order; the reader loads the flag with acquire order, then reads the data. Without the pair, the reader can see the flag before the data ([[CUDA Memory Model and Atomics]]). Scopes must cover both threads (system scope for a CPU and a GPU), or the access is a data race.
- **Stream memory operations.** `cuStreamWaitValue32/64` make a stream's front end block until a word in memory reaches a value (by default a cyclic `>=`), and `cuStreamWriteValue32/64` write a word in stream order. The wait happens in the stream's front end, not in a spinning kernel. The driver API warns that misuse can deadlock and that CUDA cannot see dependencies built this way ([CUDA Driver API, Stream Memory Operations](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__MEMOP.html)). This keeps the CPU off the data path while still enqueuing work from it.
- **NIC queues polled by the GPU.** With GPUDirect RDMA the NIC writes payloads into GPU memory ([[GPUDirect RDMA and Storage]]); with DOCA GPUNetIO a kernel polls the NIC's completion queue and reposts receive descriptors itself ([[GPU Deep Packet Inspection]]).
- **No forward-progress promise.** The memory model page gives no guarantee that a GPU spinning on a host flag and a CPU spinning on a GPU flag both make progress; [[Forward Progress and Inter-Block Synchronization]] covers why a host thread polling pinned memory can stall the device it waits on.

### Three Ways to Keep the Loop on the GPU

```mermaid
flowchart TB
    subgraph P["1. Persistent kernel"]
        P1["one long-running kernel"] --> P2{"poll input"}
        P2 -->|ready| P3["compute inline"] --> P4["publish, loop"] --> P2
    end
    subgraph W["2. WHILE conditional node"]
        W1["host launches graph once"] --> W2{"WHILE handle != 0"}
        W2 --> W3["controller kernel sets IF"] --> W4{"IF data ready"}
        W4 -->|yes| W5["pipeline kernels"] --> W2
        W4 -->|no| W2
    end
    subgraph D["3. Device-graph self-relaunch"]
        D1["scheduler kernel in device graph"] --> D2["fire-and-forget work graphs"]
        D1 --> D3["tail-launch own graph"] --> D1
    end
```

- **Persistent kernel.** One launch, then the kernel itself is the loop. Most flexible, but the work must be written as code inside it (or as device functions it calls), it holds its SMs forever, and it cannot call ordinary libraries that expect their own launches. [[Megakernels]] are this idea taken to a whole model forward pass.
- **WHILE conditional node (CUDA 12.4+).** The host launches one graph; a WHILE node re-runs its body graph as long as a GPU-set handle is non-zero, and the condition is evaluated when the node runs and after each body completes ([CUDA Programming Guide v13.5, conditional nodes](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)). Existing kernels and library calls captured into the body keep working, within the body-graph node restrictions.
- **Device-graph self-relaunch (CUDA 12.0+).** A graph instantiated for device launch can tail-launch itself, so each iteration ends by queuing the next. It can also fire off other device-launchable graphs. Device-launched graphs may hold only kernel, memcpy, memset and child-graph nodes, so no conditional nodes ([[CUDA Dynamic Parallelism and Device Graph Launch]]).

## ***How We Got Here***
---
*Persistent kernels and GPU-side networking came first, as research. CUDA then added device-side launch (2022) and on-GPU control flow in graphs (2024), and in 2026 two complete systems, one for LLM serving and one for sensors, showed the CPU can leave the loop entirely.*

```mermaid
timeline
    title GPU-resident control loops
    2014 : GPUnet : socket API inside persistent GPU servers
    2022 : CUDA 12.0 : device graph launch, tail and fire-and-forget : DOCA GPUNetIO : kernels drive the NIC
    2024 : CUDA 12.4 : IF and WHILE conditional nodes
    2025 : CUDA 12.8 : ELSE and SWITCH nodes
    2026 : Holoscan 4.0 and 4.2 : GPU-resident graphs, then DAGs : Blink : CPU-free LLM serving : Concordia : checkpointing a persistent inference kernel : NVIDIA sensor paper : WHILE-node loops measured
```

- **2014, GPUnet.** UT Austin and Technion gave GPU threads a socket API and built servers as persistent kernels where each block accepts, computes and replies on its own. GPUs of that era could not ring the NIC's doorbell, so a CPU proxy still handled each send and receive; a K20Xm face-verification server reached 53K requests/s, about 1.5x a 6-core CPU ([GPUnet, OSDI 2014](https://www.cs.utexas.edu/~witchel/pubs/kim14osdi-gpunet.pdf)). The paper also measured the problem this note is about: for a 64x64 matrix product of about 14 µs, kernel invocation averaged 25 µs.
- **2022, device graph launch and GPU-driven NICs.** CUDA 12.0 let a kernel launch a graph as fire-and-forget or tail work, and NVIDIA's own example is a one-thread scheduler that relaunches itself ([NVIDIA blog](https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch)). The same year DOCA GPUNetIO let CUDA kernels control the NIC directly, removing the CPU from the packet path ([NVIDIA blog, Dec 2022](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)).
- **2024 to 2025, control flow inside graphs.** Conditional nodes (IF and WHILE in 12.4, ELSE and SWITCH in 12.8) let a graph branch and loop on values its own kernels write ([NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes)).
- **2026, whole systems.** Holoscan SDK 4.0 (March 2026) added GPU-resident graphs that run "end-to-end on the GPU with no CPU scheduling", limited to linear operator chains; 4.2 (May 2026) allowed full DAGs ([Holoscan 4.0 blog](https://nvidia-holoscan.github.io/blog/2026-03-10-holoscan-sdk-4.0); [Holoscan 4.2 blog](https://nvidia-holoscan.github.io/blog/2026-05-13-holoscan-sdk-4.2/)). Blink (April 2026) moved the whole LLM serving stack onto a GPU and a BlueField-3 DPU ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)). The NVIDIA sensor paper (October 2026) measured WHILE-node and tail-relaunch loops against CPU-driven ones ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).

## ***How It Works***
---
*Each mechanism is a different answer to "who starts the next iteration": the kernel's own loop, the graph's WHILE node, or a tail launch. The surrounding pieces (polling for input, signalling completion, stopping cleanly) are the same in all three.*

### A Persistent Kernel With a Mailbox

The smallest GPU-resident loop is one block that waits for the host to bump a sequence number, does one step, and bumps a reply. This is a sketch for clarity: one block only, because a multi-block loop needs a grid-wide barrier with all its forward-progress caveats ([[Cooperative Groups]], [[Forward Progress and Inter-Block Synchronization]]).

```cpp
#include <cuda/atomic>

struct Mailbox {          // in pinned, mapped host memory (cudaHostAlloc + cudaHostAllocMapped)
  unsigned in_seq;        // host bumps after writing input
  unsigned out_seq;       // GPU bumps after writing output
  unsigned quit;          // host sets to 1 to stop
};

__global__ void control_loop(Mailbox* mb, const float* in, float* out) {
  using sys_ref = cuda::atomic_ref<unsigned, cuda::thread_scope_system>;
  __shared__ int run;
  unsigned want = 1;
  for (;;) {
    if (threadIdx.x == 0) {
      sys_ref in_seq(mb->in_seq), quit(mb->quit);
      while (in_seq.load(cuda::memory_order_acquire) < want &&
             quit.load(cuda::memory_order_relaxed) == 0)
        __nanosleep(1000);
      run = quit.load(cuda::memory_order_relaxed) == 0;
    }
    __syncthreads();
    if (!run) return;
    control_step(in, out);          // the per-iteration work, done by the whole block
    __syncthreads();
    if (threadIdx.x == 0)
      sys_ref(mb->out_seq).store(want, cuda::memory_order_release);
    ++want;
  }
}
```

- **`struct Mailbox`.** Three 4-byte words the host and GPU share. Each word has one writer, so plain atomic loads and stores are enough; that is what makes it portable across systems without `hostNativeAtomicSupported`.
- **`sys_ref`.** `cuda::atomic_ref` with `thread_scope_system` turns an ordinary word into an atomic that both the CPU and GPU may use ([[CUDA Memory Model and Atomics]]).
- **The `while` loop.** Only thread 0 polls, so 255 other threads are not hammering PCIe. The acquire load pairs with the host's release store of `in_seq`, so the input the host wrote first is visible once the new number is.
- **`__nanosleep(1000)`.** Backs off about 1 µs between polls, which keeps PCIe traffic and power down. The PTX ISA only promises a sleep somewhere between 0 and twice the request, per NVIDIA forum discussion of `nanosleep` ([forum](https://forums.developer.nvidia.com/t/nanosleep-not-working-as-expected/211217/2)).
- **`run` in shared memory.** Thread 0 makes the stop decision once and shares it, so all threads take the same branch. If each thread read `quit` itself, some could see 0 and others 1 and the block would deadlock at the next `__syncthreads()`.
- **The release store of `out_seq`.** Publishes the result after `control_step`'s writes, so a host that loads `out_seq` with acquire then sees the output.
- **Host side (not shown).** Write the input, store `in_seq = k` with release (C++20 `std::atomic_ref`), then poll `out_seq` until it equals `k`. No CUDA API calls are on that path, which is the point: Concordia's persistent inference worker uses the same shape (a pinned, host-mapped ring of task descriptors written with store-release and polled with load-acquire, results published with a system-scope fence and atomic) so the host reads results "without CUDA driver calls on the critical path" ([Concordia, arXiv 2606.23521](https://arxiv.org/html/2606.23521v1)).

### A WHILE Node That Never Ends

The NVIDIA sensor paper's default design (its "WHL" mode, built into Holoscan) keeps one host-launched graph alive for the life of the application ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)):

```mermaid
flowchart LR
    H["host: cudaGraphLaunch once"] --> WL{"WHILE keep_going"}
    WL --> DR["data-ready handler<br/>(polls sensor metadata or NIC CQ)"]
    DR --> CT["controller kernel, 1 thread<br/>sets IF handle from dataReady"]
    CT --> IF{"IF have_data"}
    IF -->|true| OPS["operator kernels in a fixed order"] --> EM["end marker<br/>dataReady = 0, resultReady = 1"]
    IF -->|false| WL
    EM --> WL
```

A controller kernel in that style might look like this (an illustrative sketch of the pattern, not the paper's code):

```cpp
__global__ void controller(cudaGraphConditionalHandle keep_going,
                           cudaGraphConditionalHandle have_data,
                           unsigned* data_ready, unsigned* tear_down) {
  cuda::atomic_ref<unsigned, cuda::thread_scope_system> ready(*data_ready), stop(*tear_down);
  bool quit = stop.load(cuda::memory_order_acquire) != 0;
  bool go   = !quit && ready.load(cuda::memory_order_acquire) != 0;
  if (!go && !quit) __nanosleep(250000);            // idle: back off about 250 us
  cudaGraphSetConditional(have_data,  go ? 1 : 0);   // IF node: run the pipeline or skip it
  cudaGraphSetConditional(keep_going, quit ? 0 : 1); // WHILE node: loop again unless stopping
}
```

- **Launched with one thread.** It only reads two flags and sets two handles, so a single thread is enough.
- **`tear_down`.** Lives in host-mapped memory so the host can stop the graph by storing 1; the paper's pseudocode reads `dataReady` and `tearDown` with atomic loads.
- **`__nanosleep(250000)`.** The idle back-off; Holoscan exposes this as `data_not_ready_sleep_interval_us` (next section). In the forum test cited above, requests of 1 ms or less slept about as asked and requests of 10 ms or more did not, so longer intervals should be a loop of shorter sleeps.
- **`cudaGraphSetConditional`.** The device-side call that writes a conditional handle. The WHILE node re-checks `keep_going` after each pass through its body ([CUDA Programming Guide v13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)). Create `keep_going` with a default of 1 and `cudaGraphCondAssignDefault` so every launch starts in the "run" state.

Constraints come from the conditional body rules: bodies may hold kernel, empty, memcpy, memset, child-graph and conditional nodes on one device; kernels inside may not use dynamic parallelism or device graph launch; memcpy and memset may only touch device or pinned mapped host memory ([CUDA Programming Guide v13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)).

Holoscan wraps this as `GPUResidentOperator`: operators declare device ports, an optional data-ready handler fragment runs at the start of each iteration, and the host uses `data_ready()`, `result_ready()` and `tear_down()` to drive and stop it. In 4.0 it was C++ only, one GPU-resident fragment per application, preallocated memory, a single device, and no connection to ordinary Holoscan operators; NVIDIA quotes 0.5 to 2 µs per operator transition ([Holoscan 4.0 docs](https://docs.nvidia.com/holoscan/archive/4.0.0/gpu_resident.html)).

### Device-Graph Self-Relaunch

The alternative loop (the paper's "DVG" mode) uses two device-launchable graphs: graph M holds the data-ready handler and a dispatcher, graph W holds the operator DAG, an end marker and a kernel that tail-launches M again. The host launches M once; every later iteration is a device-side tail launch. On a 10-matmul workload the two modes differed by at most 6% in maximum latency and 3 µs in standard deviation, but the paper made WHILE the default because device-launched graphs cannot contain conditional nodes, which some CUDA libraries rely on ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).

The device graph rules that shape these loops ([[CUDA Dynamic Parallelism and Device Graph Launch]]):

| Rule | Consequence for a loop |
|---|---|
| Fire-and-forget: up to 120 per execution of the launching graph | A scheduler that fires one graph per step must be replaced before step 121 |
| Tail launch: runs after the launcher and all its children finish; one pending self-relaunch | Self-relaunch is serial: the next iteration waits for everything this one started |
| A graph cannot run concurrently with itself | Relaunching a decode graph before its last run ends returns an error, so the scheduler must know it finished |
| No device-side synchronize | "Finished" is learned by polling buffers the work writes, or by tail ordering |

### Blink's 120 Plus 1 Trick

Blink puts a persistent scheduler kernel (one block of 256 threads) inside a device-launched graph. It never returns between steps; instead it loops ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)):

```mermaid
sequenceDiagram
    participant DPU as BlueField-3 frontend
    participant R as Ring buffer (4,096 slots, GPU memory)
    participant S as Scheduler kernel (1 block)
    participant G as Prefill/decode graph
    DPU->>R: RDMA write tokenized prompt
    loop forever
        S->>R: scan slots (256 threads, 1 to 5 µs), claim new prompts with CAS
        S->>G: cudaGraphLaunch(..., FireAndForget)
        G-->>R: writes sampled tokens into extraction buffer
        S->>R: poll extraction buffers, publish tokens, advance slot state
        Note over S: every 121st iteration: tail-launch a fresh scheduler graph instead
    end
    DPU->>R: RDMA read tokens, detokenize, stream to client
```

- The host only loads the model and captures 650 to 1,000 TensorRT graphs (2 to 4 GB) for a grid of shapes at startup; the paper calls it a provisioning plane.
- Slot states run empty → prefill_pending → prefill_processing → decode_processing → decode_completed → empty, with decode_paused for preemption. Batching is continuous and first-come first-served.
- A counter in shared memory tracks fire-and-forget launches. At the limit the scheduler issues one tail launch of a fresh instance of its own graph and exits; ring buffer, KV-cache metadata and in-flight requests live in global memory, so they survive the swap.

A sketch of the scheduler's control flow (illustrative; names are not Blink's):

```cpp
__global__ void scheduler(Ring* ring, GraphTable* table) {
  __shared__ unsigned fired;            // fire-and-forget launches by this graph instance
  __shared__ int done;
  if (threadIdx.x == 0) { fired = 0; done = 0; }
  __syncthreads();
  while (!done) {
    claim_new_prompts(ring);            // all threads scan disjoint slot ranges
    collect_finished_steps(ring);       // poll output buffers, publish tokens
    __syncthreads();
    if (threadIdx.x == 0) {
      if (fired == 120) {
        cudaGraphLaunch(cudaGetCurrentGraphExec(), cudaStreamGraphTailLaunch);
        done = 1;                       // exit; the fresh instance starts after children finish
      } else if (cudaGraphExec_t g = next_step(ring, table)) {
        cudaGraphLaunch(g, cudaStreamGraphFireAndForget);
        ++fired;
      }
    }
    __syncthreads();
  }
}
```

- **`claim_new_prompts` and `collect_finished_steps`.** All 256 threads share the scan, which is why one block is enough for 4,096 slots.
- **`next_step`.** Picks the graph for the next prefill or decode step, and only returns a graph whose previous launch has finished (a graph cannot overlap itself).
- **`cudaStreamGraphFireAndForget`.** Starts the step immediately, alongside the still-running scheduler.
- **`cudaGetCurrentGraphExec()` with `cudaStreamGraphTailLaunch`.** Queues a new copy of the scheduler's own graph, which starts once this instance and all 120 children have finished.

**Worked example: what the trick costs.** Blink measured fire-and-forget at $t_{ff} \approx 2\ \mu s$ and tail launch at $t_{tail} \approx 5.5\ \mu s$ on an H100. If one of every 121 steps pays a tail launch instead of a fire-and-forget launch, the extra cost spread over all steps is

$$\Delta t_{step} = \frac{t_{tail} - t_{ff}}{121} = \frac{5.5 - 2}{121} \approx 0.029\ \mu s,$$

in plain words: about 29 nanoseconds per decode step, which matches the paper's "under 0.03 µs". (The real cost also includes waiting for in-flight children before the fresh instance starts; this formula counts only the launch.)

**Worked example: what leaving the host saves.** Against a host launch at $t_{host} = 11$ to $17\ \mu s$, a 512-token generation saves

$$N\,(t_{host} - t_{ff}) = 512 \times (11 - 2)\ \mu s \approx 4.6\ \text{ms} \quad\text{to}\quad 512 \times (17 - 2)\ \mu s \approx 7.7\ \text{ms},$$

the 4.6 to 7.7 ms Blink reports. Against a 15 ms P99 time per output token on Llama-3 8B, 9 to 15 µs per step is at most 0.1%; the larger wins come from removing host scheduling and interference, not the launch itself.

### Polling, Sleeping and the Latency It Adds

User code on the GPU has no interrupt to wake it, so every GPU-resident loop polls. The design knob is how long to sleep when there is nothing to do.

If input arrives at a uniformly random moment and the loop checks every $s$ microseconds, the delay before the loop notices is uniform on $[0, s]$:

$$E[\text{detect delay}] = \frac{s}{2}, \qquad \max = s.$$

**Worked example.** Holoscan's default `data_not_ready_sleep_interval_us` is 500 µs, with 100 to 1,000 µs suggested depending on latency versus power ([Holoscan 4.0 docs](https://docs.nvidia.com/holoscan/archive/4.0.0/gpu_resident.html)). At $s = 500\ \mu s$ the mean added delay is 250 µs and the worst is 500 µs; for a 60 Hz camera (16.7 ms per frame) the worst case is 3% of a frame. At $s = 100\ \mu s$ the mean drops to 50 µs, at the cost of five times as many wake-ups. A loop that polls continuously with no sleep pays almost no detection delay but keeps its SMs busy permanently; Blink's scheduler says its polling costs only a few shared-memory loads per iteration.

### Getting Data In and Results Out

- **Sensor input (NVIDIA paper).** A Holoscan Sensor Bridge FPGA sends camera data as RoCEv2 RDMA writes that a ConnectX-7 NIC places into a two-slot GPU buffer, then an RDMA Write with Immediate as metadata. In the DOCA GPUNetIO variant the GPU polls the completion queue, reads the slot from the immediate data, copies the frame, advances the consumer index and reposts a receive descriptor; the NIC driver itself stays on the host ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).
- **LLM input (Blink).** The DPU tokenizes requests and writes prompts into the GPU ring with one-sided RDMA; it reads tokens back the same way ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)).
- **Ordering NIC writes against the flag.** DOCA's UDP sample places `__threadfence_system()` before setting a semaphore to READY ([DOCA GPUNetIO 3.6.1 docs](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio)). GPUnet (2014) noted NVIDIA GPUs then gave no consistency guarantee between running kernels and NIC DMA ([GPUnet](https://www.cs.utexas.edu/~witchel/pubs/kim14osdi-gpunet.pdf)).
- **Output.** The sensor paper writes frames straight to DRM scanout buffers and avoids a graphics context; its `resultReady` host flag is only for debugging, not part of the steady-state loop ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).

### The Mechanisms Side by Side

| | Persistent kernel | WHILE conditional node | Device-graph self-relaunch | Host loop + CUDA graph |
|---|---|---|---|---|
| Who starts iteration k+1 | The kernel's own loop | WHILE re-evaluates after the body | Tail launch from the graph | Host thread |
| Per-iteration launch cost | None | Graph transition (worst 5.67 µs on RTX A6000 in the sensor paper) | ~5.5 µs tail on H100 (Blink) | 11 to 17 µs graph launch on H100 (Blink) |
| Uses existing kernels and libraries | Only if rewritten as device code | Yes, if capturable into a body | Yes, but no conditional nodes inside | Yes |
| Holds SMs between iterations | Yes, always | Only the controller kernel while it runs | Only while running | No |
| Can fan out concurrent work | Inside the kernel | Within the body graph | Up to 120 fire-and-forget per instance | Freely |
| Stopping it | Host flag the kernel polls | Host flag the controller polls | Stop relaunching | Stop calling |
| Used by | Concordia, Blink's scheduler, [[Megakernels]] | Holoscan GPU-resident graphs | Sensor paper's DVG mode, Blink's graph swap | Most serving stacks today |

## ***Where It Is Now***
---
*As of December 2026, GPU-resident loops exist as one shipping SDK feature (Holoscan) and a handful of research systems, all single-GPU. CUDA provides the pieces but no "run this forever" primitive, so each system assembles its own from conditional nodes, device launch and polling.*

- **Holoscan SDK** shipped GPU-resident graphs in 4.0 (March 2026) and full DAGs in 4.2 (May 2026); the 4.0 docs list C++ only, one GPU-resident fragment, preallocated memory and device 0 only ([Holoscan 4.0 docs](https://docs.nvidia.com/holoscan/archive/4.0.0/gpu_resident.html); [Holoscan 4.2 blog](https://nvidia-holoscan.github.io/blog/2026-05-13-holoscan-sdk-4.2/)).
- **NVIDIA's sensor paper (arXiv 2610.13809, Oct 2026)** reports on IGX Orin with an RTX 6000 Ada: photon-to-display average 12.81 ms, max 13.35 ms, jitter 0.66 ms (7.3x lower than CPU-driven with GPUDirect RDMA), and software-processing jitter 0.01 ms against 1.70 ms. With 10 concurrent loops, p99.9 latency fell from 1,113.6 µs to 50.2 µs versus CPU-driven graphs on 10 isolated cores ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)).
- **Blink (arXiv 2604.07609, Apr 2026)** reports up to 8.47x lower P99 TTFT and 3.40x lower P99 TPOT (on Qwen-3 30B-A3B) against TensorRT-LLM, vLLM and SGLang in isolation, and 0.92 to 1.14x TTFT inflation under CPU interference where the baselines saw 1.54 to 18.84x. Because Blink and TensorRT-LLM run the same TensorRT engines, the authors attribute the gap to host orchestration. Limits: one GPU, a BlueField-3 DPU required, no chunked prefill or prefix caching yet, open-sourcing planned ([arXiv 2604.07609](https://arxiv.org/pdf/2604.07609)).
- **Concordia (arXiv 2606.23521, Jun 2026)** checkpoints a persistent inference kernel from inside it, and reports that on Blackwell `cudaMalloc`, `cudaFree` and `cudaDeviceSynchronize` can deadlock while a persistent kernel runs, so it pre-allocates or suspends and relaunches the worker. Its persistent dispatch was about 80 µs for small tensors against 7 µs for synchronized PyTorch dispatch, a reminder that GPU-resident is not automatically faster per operation ([arXiv 2606.23521](https://arxiv.org/html/2606.23521v1)).
- **Scientific real-time control** is moving the same way: the COSMIC adaptive-optics controller targets a 1 kHz loop with under 1 ms pipeline latency and jitter in the tens of µs, and describes its GPU as "mostly actively waiting" between frames ([Gratadour, ESO RTC4AO 2023](https://eso.org/sci/meetings/2023/RTC4AO/02_03_gratadour.pdf)).
- **CUDA 13.5 (Nov 2026)** still documents the same limits: 120 fire-and-forget and 255 pending tail launches per device graph, no conditional nodes in device-launched graphs, and no dynamic parallelism or device graph launch inside conditional bodies ([CUDA Programming Guide v13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)).

## ***Trade-offs & Open Problems***
---
*Taking the host off the loop trades host jitter for device-side rigidity: fixed graphs, preallocated memory, permanently busy SMs and a harder time stopping, debugging and recovering.*

| Gain | Cost |
|---|---|
| Host jitter and launch cost leave the critical path | Graph shapes, buffers and the operator chain are fixed at setup; the sensor paper also asks for locked clocks and fixed SM partitions |
| Immune to CPU contention (Blink: 0.99 to 1.02x throughput retained) | Polling holds SMs (a block or a controller) and burns power; sleeping adds up to one interval of latency |
| Works with CUDA libraries (WHILE mode) | Conditional bodies exclude dynamic parallelism and device graph launch; device graphs exclude conditionals, so features do not compose freely |
| No driver calls per iteration | Allocation and synchronization calls can deadlock against a running persistent kernel (Concordia, Blackwell) |

- **Device-side interference remains.** Removing the host does not control L2, memory bandwidth or other contexts; the sensor paper's device-side jitter still rose from 1 to 5 concurrent loops, and it confines loops with [[MIG and MPS - Sharing a GPU|MPS partitions]] ([arXiv 2610.13809](https://arxiv.org/pdf/2610.13809)). [[Green Contexts and SM Partitioning]] and [[GPU Preemption and Time-Slicing]] decide how a never-ending kernel coexists with others; a persistent kernel also defeats software schedulers that rely on kernel boundaries ([[Software GPU Schedulers for Multi-Tenant Inference]]).
- **Multi-GPU loops.** Blink and Holoscan's GPU-resident mode are single-GPU. Tensor- or pipeline-parallel serving would need GPU-initiated communication inside the loop, which [[NCCL Device API and GPU-Initiated Networking]] and [[GPU-Initiated Communication with NVSHMEM]] make possible in principle; no 2026 system above shows it end to end.
- **No defined GPU-CPU messaging.** The sensor paper names communication between GPU-resident tasks, and between GPU and CPU tasks, as future work; today every system defines its own flags and rings.
- **Overload and fairness are application policy.** Dropping old frames or pausing decode to admit prefill is coded by hand; there is no built-in queueing model.
- **Observability and recovery.** Nsight timelines show one endless kernel or graph; Holoscan adds device-side debug prints and a host timeout. Failure handling for a loop that never returns is open ([[GPU Fault Tolerance in Production]]; Concordia's checkpointing is one answer).
- **Hardware wish list (inferred, not announced).** A device-side wait on memory that does not spin (the GPU analogue of `cuStreamWaitValue` inside a kernel) and conditional nodes in device graphs would remove most of the workarounds above.

## ***Resources***
---
*Start with the NVIDIA sensor paper for the cleanest description of WHILE-node loops, then Blink for the LLM case and the device-launch tricks.*

- [GPU-resident Execution for Timing-predictable Sensor Processing Systems](https://arxiv.org/pdf/2610.13809): Sinha et al., NVIDIA, arXiv Oct 2026. WHILE vs tail-relaunch loops, Holoscan case study, jitter numbers.
- [Blink: CPU-Free LLM Inference by Delegating the Serving Stack to GPU and SmartNIC](https://arxiv.org/pdf/2604.07609): Siavashi, Scazzariello, Maguire, Kostić, Chiesa (KTH, RISE), arXiv Apr 2026. Persistent scheduler, 120 plus 1 trick, launch latencies.
- [Holoscan SDK 4.0: GPU Resident Execution](https://docs.nvidia.com/holoscan/archive/4.0.0/gpu_resident.html): NVIDIA docs. `GPUResidentOperator`, data-ready handler, sleep interval, constraints.
- [What's New in Holoscan 4.0](https://nvidia-holoscan.github.io/blog/2026-03-10-holoscan-sdk-4.0) and [4.2](https://nvidia-holoscan.github.io/blog/2026-05-13-holoscan-sdk-4.2/): NVIDIA, Mar and May 2026. Release of GPU-resident graphs and DAGs.
- [CUDA Programming Guide: CUDA Graphs](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html): NVIDIA, v13.5. Conditional nodes, body restrictions, device graph launch limits.
- [CUDA Programming Guide: CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html): NVIDIA, v13.5. When host-device accesses are system-scope atomic.
- [CUDA Driver API: Stream Memory Operations](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__MEMOP.html): NVIDIA, v13.5. `cuStreamWaitValue`, `cuStreamWriteValue`, caveats.
- [Dynamic Control Flow in CUDA Graphs with Conditional Nodes](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes): NVIDIA, May 2024, updated Feb 2025.
- [Enabling Dynamic Control Flow in CUDA Graphs with Device Graph Launch](https://developer.nvidia.com/blog/enabling-dynamic-control-flow-in-cuda-graphs-with-device-graph-launch): NVIDIA. The self-relaunching scheduler pattern.
- [Concordia: JIT-Compiled Persistent-Kernel Checkpointing](https://arxiv.org/html/2606.23521v1): Gan et al., UC Santa Cruz and ByteDance, arXiv Jun 2026. Host-mapped task ring, persistent-kernel pitfalls.
- [GPUnet: Networking Abstractions for GPU Programs](https://www.cs.utexas.edu/~witchel/pubs/kim14osdi-gpunet.pdf): Kim et al., OSDI 2014. Early persistent GPU servers.
- [Inline GPU Packet Processing with NVIDIA DOCA GPUNetIO](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/): Agostini, NVIDIA, Dec 2022. GPU-centric packet pipelines.
- [DOCA GPUNetIO documentation](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio): NVIDIA, DOCA 3.6.1. Device receive functions, semaphores, fences.
- [COSMIC AO RTC talk](https://eso.org/sci/meetings/2023/RTC4AO/02_03_gratadour.pdf): Gratadour, ESO RTC4AO 2023. Real-time control requirements on GPUs.

## ***Related Notes***
---
*The launch mechanisms these loops are built from, the memory rules for their flags, and the systems that use the same patterns.*

- [[CUDA Graphs]] — Conditional nodes and graph launch cost, the WHILE-node mechanism.
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Fire-and-forget, tail launch and their limits.
- [[Persistent Kernels and Stream-K]] — The persistent-kernel idea in GEMM and beyond.
- [[Megakernels]] — A whole forward pass inside one persistent kernel.
- [[GPU-Resident Task Schedulers]] — Task DAGs scheduled inside a kernel, the decision step of a loop.
- [[CUDA Memory Model and Atomics]] — Scopes, release and acquire for host-device flags.
- [[Forward Progress and Inter-Block Synchronization]] — Why spinning across blocks or across PCIe can hang.
- [[Streams, Events and Async Execution]] — The host-driven model this replaces.
- [[Programmatic Dependent Launch]] — Overlapping launches without leaving the host model.
- [[Kernel Launch Internals and Launch Overhead]] — What each host launch costs (planned note).
- [[GPU Deep Packet Inspection]] — GPU-polled NIC queues with DOCA GPUNetIO.
- [[GPUDirect RDMA and Storage]] — How sensor and network data land in GPU memory.
- [[LLM Serving Frontend Overheads on the Host]] — The host costs Blink removes.
- [[Green Contexts and SM Partitioning]] — Reserving SMs for a loop that never ends.
- [[GPU Preemption and Time-Slicing]] — How a never-ending kernel shares the GPU.
- [[GPU Fault Tolerance in Production]] — Recovering when the loop dies.
- [[Reconciliation and Control Loops]] — The distributed-systems meaning of "control loop", a different idea.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Keeping every block's loop decision identical when it is taken on a floating-point reduction.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — Finite solver loops and optional phases decided by IF and WHILE nodes inside one step graph.
