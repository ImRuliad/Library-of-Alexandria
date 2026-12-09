---
tags:
  - gpu-programming
  - cuda
  - preemption
  - time-slicing
  - scheduling
  - gpu-sharing
  - real-time
status: complete
sources:
  - https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf
  - https://www.tomshardware.com/reviews/nvidia-geforce-gtx-1080-pascal,4572-3.html
  - https://ospert18.ittc.ku.edu/ospert2018_roy.pdf
  - https://www.cs.unc.edu/~jbakita/rtas24.pdf
  - https://par.nsf.gov/servlets/purl/10527894
  - https://docs.nvidia.com/deploy/mps/latest/architecture.html
  - https://forums.developer.nvidia.com/t/cudalaunchcooperativekernel-behaviour/341549
  - https://forums.developer.nvidia.com/t/gtx-1050-ti-does-not-have-compute-preemption/46368
  - https://forums.developer.nvidia.com/t/is-there-any-document-on-set-timeslice-on-nvidia-smi/156566/2
  - https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaDeviceProp.html
  - https://learn.microsoft.com/windows-hardware/drivers/display/timeout-detection-and-recovery
  - https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/changing-vgpu-scheduling-policy.html
  - https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/time-slicing/
  - https://redhat-ai-services.github.io/etx-serving-at-scale/modules/module-02-timeslicing.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
  - https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cluster-launch-control.html
  - https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
  - https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://www.usenix.org/conference/osdi22/presentation/han
  - https://www.usenix.org/conference/atc25/presentation/fan
  - https://export.arxiv.org/pdf/2410.07381
  - https://arxiv.org/html/2601.04071v1
  - https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/
  - https://lists.freedesktop.org/archives/amd-gfx/2017-November/015771.html
  - https://docs.kernel.org/7.1/_sources/gpu/amdgpu/gc/mes.rst.txt
  - https://cursor.com/blog/mixture-of-kittens
  - https://arxiv.org/pdf/2611.25091
created: 2026-11-28
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#One GPU, Many Owners|One GPU, Many Owners]]
    - [[#Why Waiting for Kernels to Finish Is Not Enough|Why Waiting for Kernels to Finish Is Not Enough]]
- [[#Foundations|Foundations]]
    - [[#Three Kinds of Preemption|Three Kinds of Preemption]]
    - [[#Channels, Time-Slice Groups and Runlists|Channels, Time-Slice Groups and Runlists]]
    - [[#What Gets Saved|What Gets Saved]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Time Slice, Step by Step|A Time Slice, Step by Step]]
    - [[#Worked Example - What a Context Switch Costs on an H100|Worked Example: What a Context Switch Costs on an H100]]
    - [[#Worked Example - Waiting Your Turn|Worked Example: Waiting Your Turn]]
    - [[#Checking for Preemption in Code|Checking for Preemption in Code]]
    - [[#What Preemption Can and Cannot Rescue|What Preemption Can and Cannot Rescue]]
    - [[#Knobs You Can Actually Turn|Knobs You Can Actually Turn]]
    - [[#Software Preemption - Slicing, Flags and Resets|Software Preemption: Slicing, Flags and Resets]]
    - [[#AMD - CWSR and the MES|AMD: CWSR and the MES]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Since Pascal, an NVIDIA GPU can stop a running compute kernel mid-instruction, save its registers and shared memory to DRAM, and run someone else. The driver uses that to take turns between processes, roughly a millisecond at a time. It does not use it to rescue you from your own kernels.*

- **Time-slicing** is the default way processes share a GPU: each process gets its own context, contexts never run at the same time, and the hardware round-robins between them. Measured slices are about 1 to 2 ms ([Bakita and Anderson, RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)).
- **Compute preemption** (Pascal GP100 onward) interrupts a kernel "at instruction-level granularity" and swaps "registers, shared memory, etc." to GPU DRAM, so a long kernel no longer freezes a display or blocks a debugger ([Pascal Tuning Guide](https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf)).
- **What it rescues:** a spin-waiting kernel in *one process* that waits for a kernel in *another process*, in the default compute mode. **What it does not:** two kernels of the same process, and anything under MPS, MIG or exclusive-process mode. NVIDIA's Robert Crovella: "CUDA does not provide any guarantees of preemption" ([NVIDIA forums, Aug 2025](https://forums.developer.nvidia.com/t/cudalaunchcooperativekernel-behaviour/341549)).
- **Cost:** a full context switch measures in the hundreds of microseconds on Jetson boards, versus a bandwidth floor of about 40 µs to save and restore an H100's on-chip state. That is why time slices are milliseconds, and why stream priorities never preempt running blocks.
- **Where it is now (Nov 2026):** NVIDIA added *weighted* time-slicing between MPS servers in CUDA 13.5 (Nov 4, 2026); Kubernetes' NVIDIA DRA driver exposes a `Short`/`Medium`/`Long` slice interval as an alpha feature; Blackwell's Cluster Launch Control gives kernels a cooperative way to yield SMs; and research systems (REEF, Tally, GPreempt, LithOS, Hummingbird) build sub-millisecond preemption in software because the hardware path is too coarse.

## ***The Problem***
---
*A GPU is shared by more than one owner far more often than kernel authors assume: a desktop, a debugger, other users, other containers. Without preemption, the slowest kernel decides how long everyone else waits.*

### One GPU, Many Owners

| Who shares the GPU | What they need | What goes wrong without preemption |
|---|---|---|
| A compute job and the display | The desktop redraws every few ms | A long kernel freezes the screen; Windows resets the GPU after 2 s ([Microsoft TDR docs](https://learn.microsoft.com/windows-hardware/drivers/display/timeout-detection-and-recovery)) |
| A kernel and cuda-gdb on one GPU | The debugger can halt and inspect the kernel | Before Pascal, interactive debugging on a single-GPU machine was not possible ([Pascal Tuning Guide](https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf); [[Debugging with compute-sanitizer and cuda-gdb]]) |
| Several processes or containers | Each makes progress | A process with long kernels starves the others |
| A latency-critical inference service and a training job | The service meets its SLO | The service waits for training kernels; Tally measured time-slicing adding 252% to high-priority P99 latency ([Tally, ASPLOS 2025](https://export.arxiv.org/pdf/2410.07381)) |
| VMs on a vGPU | A fair share per VM | One VM's work monopolises the card |

### Why Waiting for Kernels to Finish Is Not Enough

The CUDA block scheduler hands thread blocks to SMs as room frees up and never takes a running block back ([[CUDA Programming Model]], [[Occupancy and Latency Hiding]]). Inside one process that is mostly fine: [[Streams, Events and Async Execution|stream priorities]] make the scheduler prefer pending blocks of urgent work, but they "do not preempt running blocks" ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html)). Across processes it is not fine, because:

- Kernel run times are unbounded. A [[Persistent Kernels and Stream-K|persistent kernel]] or a [[Megakernels|megakernel]] can run for seconds.
- A kernel can spin forever waiting for work from another process ([[Forward Progress and Inter-Block Synchronization]]).
- The OS needs a worst-case bound to keep the display alive and to give each tenant a share.

So the GPU needs what a CPU has had for decades: a way to stop a running program, save its state, and resume it later ([[CPU Scheduling]]).

## ***Foundations***
---
*Three ideas carry the rest of the note: the granularity at which work can be stopped, the hardware structures that decide who runs next, and the size of the state that has to move.*

### Three Kinds of Preemption

| Kind | Where it can stop work | Latency to switch | What it costs |
|---|---|---|---|
| **Kernel boundary** | Only between kernels | Up to the longest kernel's run time | Nothing to save |
| **Thread-block boundary** ("SM draining") | When a block finishes; no new blocks start | About one block's run time | Nothing to save; blocks restart cleanly |
| **Instruction level** | Mid-instruction stream, any time | Time to save registers and shared memory | Copying all on-chip state to DRAM and back |

Spliet and Mullins (OSPERT 2018) modelled these on a Kepler GT 640: SM draining averaged about 27 µs of blocking, while full preemption averaged 263 µs (max 434 µs) because of the state to move ([OSPERT 2018](https://ospert18.ittc.ku.edu/ospert2018_roy.pdf)). Finer is not automatically faster.

### Channels, Time-Slice Groups and Runlists

Bakita and Anderson reverse-engineered how NVIDIA GPUs pick the next piece of work, testing nine GPUs from Pascal to Ada ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)):

- A **channel** is a command queue (pushbuffer). By default "only eight channels are created per-context for compute"; [[Streams, Events and Async Execution|streams]] are mapped onto them.
- A **Time-Slice Group (TSG)** wraps all of one context's channels together with its context state. One process's CUDA context is one TSG.
- A **runlist** is the list of TSGs the hardware may schedule on an engine. "The GPU globally round-robin timeslices across tasks' TSGs," and within the active TSG all channels are scanned for pending commands.
- Only one TSG is active per engine at a time. That is the hardware reason two processes' kernels never overlap without MPS ([MPS architecture](https://docs.nvidia.com/deploy/mps/latest/architecture.html)).
- How work gets into a channel (pushbuffers, GPFIFO entries, doorbells), the runlist format and the timeslice encoding are covered in [[GPU Host Interface - Channels, Pushbuffers and Runlists]].

```mermaid
block-beta
  columns 3
  block:rl:3
    columns 3
    r["Runlist (compute engine)"]:3
    t1["TSG: process A context"] t2["TSG: process B context"] t3["TSG: process C context"]
  end
  c1["channels 0-7 (A's streams)"] c2["channels 0-7 (B's streams)"] c3["channels 0-7 (C's streams)"]
  space:3
  e["Compute engine: one TSG at a time, round-robin, ~1-2 ms each"]:3
```

### What Gets Saved

Instruction-level preemption swaps "the execution context (registers, shared memory, etc.)" to GPU DRAM ([Pascal Tuning Guide](https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf)). Per SM that is dominated by:

- the **register file**: 65,536 32-bit registers, 256 KB, on compute capability 7.5 to 12.x ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html));
- **shared memory**: up to 228 KB per SM on Hopper ([Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html); [[Shared Memory and Bank Conflicts]]);
- warp state (program counters, barrier and predicate state), which is small.

Caches are not saved; the resumed kernel just refills them, which is a hidden cost of every switch ([[GPU Memory Hierarchy]]).

## ***How We Got Here***
---
*Graphics drove GPU preemption long before compute did: VR needed frames on time, desktops needed to stay alive. Compute got instruction-level preemption as a side effect, and has been building finer software schedulers on top ever since.*

```mermaid
timeline
    title GPU preemption and time-slicing
    2010 : Fermi : context switch claimed below 25 µs
    2012-2015 : Kepler and Maxwell : graphics preempt at draw calls : Hyper-Q queues within one context
    2016 : Pascal : instruction-level compute preemption : pixel-level graphics preemption
    2017 : Volta MPS : clients as subcontexts of one context
    2020 : Ampere MIG : hardware partitions, no time-slicing between them
    2022 : REEF : reset-based microsecond preemption in software
    2024 : Green contexts : reserve SMs instead of preempting
    2025 : Blackwell CLC : kernels yield SMs cooperatively
    2026 : MPS v3 : weighted time-slicing between MPS servers
```

- **Fermi to Maxwell.** NVIDIA's Fermi whitepaper claimed an application context switch "below 25 microseconds"; Spliet and Mullins measured Kepler context switches (excluding the wait for the kernel to finish) at 20 to 27 µs on average and up to 80 µs ([OSPERT 2018](https://ospert18.ittc.ku.edu/ospert2018_roy.pdf)). Graphics on Fermi, Kepler and Maxwell could only preempt at draw-call boundaries ([Tom's Hardware](https://www.tomshardware.com/reviews/nvidia-geforce-gtx-1080-pascal,4572-3.html)). Long compute kernels had to be cut up by hand to avoid display timeouts.
- **Pascal (2016).** GP100 added compute preemption at "instruction-level granularity", so "long-running kernels no longer need to be broken up into small timeslices" and single-GPU interactive debugging became possible ([Pascal Tuning Guide](https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf)). Consumer Pascal added pixel-level graphics preemption, which NVIDIA said takes "less than 100µs", for VR asynchronous timewarp ([Tom's Hardware](https://www.tomshardware.com/reviews/nvidia-geforce-gtx-1080-pascal,4572-3.html)). Support was not uniform at launch: in 2016 a GTX 1050 Ti reported no compute preemption through `cudaDevAttrComputePreemptionSupported`, while a Pascal TITAN X did ([NVIDIA forums](https://forums.developer.nvidia.com/t/gtx-1050-ti-does-not-have-compute-preemption/46368)).
- **Volta to Ampere.** Instead of making switching cheaper, NVIDIA added ways to *avoid* it: Volta MPS runs each client "as a subcontext of an MPS-created context", so clients share the GPU spatially with no time-slicing ([Bakita and Anderson](https://www.cs.unc.edu/~jbakita/rtas24.pdf)); MIG splits the chip into instances ([[MIG and MPS - Sharing a GPU]]).
- **2022 to 2025, software preemption.** Because hardware preemption only switches whole contexts on a coarse clock, systems researchers built their own: REEF kills idempotent kernels and reruns them, Tally slices kernels and adds preemption flags, GPreempt uses a time-slice-based yield (see [[#Software Preemption - Slicing, Flags and Resets|below]]).
- **2024 to 2026, cooperative and partitioned scheduling.** [[Green Contexts and SM Partitioning|Green contexts]] reserve SMs up front, Blackwell's [[Persistent Kernels and Stream-K|Cluster Launch Control]] lets a persistent kernel give SMs back when higher-priority work arrives, and MPS v3 weights time slices between servers.

## ***How It Works***
---
*A time slice is a timer, a save, a load and a resume. The interesting parts are the numbers (how much state, how long a slice) and the cases where the mechanism simply does not apply.*

### A Time Slice, Step by Step

```mermaid
sequenceDiagram
    participant A as Process A (TSG A)
    participant H as Runlist scheduler
    participant G as SMs
    participant B as Process B (TSG B)
    A->>G: kernels run on all SMs
    Note over H: slice timer expires (~1-2 ms)
    H->>H: B has pending commands?
    H->>G: preempt A: stop issue, save registers + shared memory to DRAM
    G-->>H: save complete
    H->>G: load B's context
    B->>G: B's kernels run
    Note over H: B's slice expires, or B goes idle
    H->>G: save B, restore A
    A->>G: A resumes at the saved instruction, caches cold
```

1. The runlist scheduler gives the active TSG a slice. Bakita and Anderson measured "about 2 ms each" on a GTX 1060, and 1024 µs for compute channels on a Jetson TX2 ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)). The GCAPS authors also used 1024 µs as "the default value set in the driver" for Tegra ([GCAPS, ECRTS 2024](https://par.nsf.gov/servlets/purl/10527894)).
2. Bakita and Anderson inferred that the scheduler only preempts "once the next channel has been identified": an idle GPU with one busy process is not interrupted for nothing.
3. On preemption, SMs stop issuing, and each SM's registers and shared memory go to a save area in DRAM. Copy engines that share the compute runlist are time-sliced too ("the copies trade off about every 1 ms").
4. The next TSG's state is loaded and its channels are scanned for work. When the original context returns, its kernel resumes mid-instruction stream, but with cold L1 and possibly evicted L2.

### Worked Example: What a Context Switch Costs on an H100

The floor on a switch is moving every SM's state out to HBM and the next context's state back in:

$$
T_{\text{switch}} \gtrsim \frac{2 \cdot N_{\text{SM}} \cdot (R + S)}{B_{\text{HBM}}}
$$

where $N_{\text{SM}}$ is the SM count, $R$ the register file per SM, $S$ the shared memory per SM, $B_{\text{HBM}}$ the memory bandwidth, and the 2 counts the save and the restore.

*Reading:* the more on-chip state a GPU has, and the less bandwidth it has to dump it, the more a switch costs. Big register files and shared memory, which make kernels fast, make preemption slow.

H100 SXM: 132 SMs ([NVIDIA Hopper in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)), $R$ = 256 KB, $S$ up to 228 KB, $B_{\text{HBM}}$ = 3.35 TB/s ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)):

$$
N_{\text{SM}}(R + S) = 132 \times 484\ \text{KB} = 132 \times 495{,}616\ \text{B} \approx 65.4\ \text{MB}
$$

$$
T_{\text{switch}} \gtrsim \frac{2 \times 65.4\ \text{MB}}{3.35\ \text{TB/s}} \approx 39\ \mu\text{s}
$$

So about 20 µs to save and 20 µs to restore, before any driver work, draining of in-flight memory requests, or cache refill. Real measurements are far higher: GCAPS reports TSG context-switch overhead "greater than 200µs" on Jetson Xavier and Orin, and prior work "50 to 750 µs" ([GCAPS](https://par.nsf.gov/servlets/purl/10527894)). Against a 1 ms slice, even the 39 µs floor is about 4% of the GPU spent switching; at 200 µs it would be 20%. That is the arithmetic behind millisecond slices.

### Worked Example: Waiting Your Turn

With $n$ busy contexts, slice length $q$ and switch cost $c$, a context that just lost the GPU waits roughly

$$
T_{\text{wait}} \approx (n - 1)(q + c)
$$

before it runs again, and it only gets $\frac{q}{n(q+c)}$ of the GPU.

*Example:* Kubernetes time-slicing with `replicas: 4` advertises one GPU as four ([[MIG and MPS - Sharing a GPU]]). With all four busy, $q$ = 2 ms and $c$ = 0.2 ms, a request in one pod can wait $3 \times 2.2 = 6.6$ ms before its next kernel even starts, and each pod gets $2 / (4 \times 2.2) \approx 23\%$ of the GPU. For an LLM decode step that targets 20 to 30 ms per token, that jitter is visible ([[LLM Serving]]). Tally's measurement of the same effect: a 3.93 ms BERT inference beside Whisper training had 252% worse P99 latency under time-slicing ([Tally](https://export.arxiv.org/pdf/2410.07381)).

### Checking for Preemption in Code

```cpp
int dev = 0, preempt = 0, timeout = 0;
cudaDeviceGetAttribute(&preempt, cudaDevAttrComputePreemptionSupported, dev);
cudaDeviceGetAttribute(&timeout, cudaDevAttrKernelExecTimeout, dev);
printf("compute preemption: %d, run-time limit on kernels: %d\n", preempt, timeout);
```

- Line 1: pick device 0 and make two integers to hold the answers.
- Line 2: ask whether this GPU can preempt compute work mid-kernel. The same field appears in `cudaDeviceProp` as `computePreemptionSupported`, "Device supports Compute Preemption" ([CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaDeviceProp.html)). Crovella used exactly this attribute to show a Pascal TITAN X supported it ([NVIDIA forums](https://forums.developer.nvidia.com/t/gtx-1050-ti-does-not-have-compute-preemption/46368)).
- Line 3: ask whether a watchdog limits kernel run time on this device (typically when it drives a display).
- Line 4: print both. A `1` for preemption tells you inter-process time-slicing can interrupt your kernels; it promises nothing about your own kernels waiting on each other.

### What Preemption Can and Cannot Rescue

The classic failure is a spin-wait: one kernel waits on a flag that another kernel will set.

```cpp
__global__ void consumer(volatile int* flag) { while (*flag == 0) { } }   // spins
__global__ void producer(volatile int* flag) { *flag = 1; }
// Same process, two streams:
consumer<<<many_blocks, 256, 0, s1>>>(flag);
producer<<<1, 1, 0, s2>>>(flag);
```

- Line 1: `consumer` loops until the flag becomes non-zero. `volatile` forces a real memory read each time.
- Line 2: `producer` sets the flag.
- Lines 4 to 5: if `consumer` launches enough blocks to fill every SM, `producer` has nowhere to run. Both are in the same context, the block scheduler never takes back a running block, and stream priorities would not help. The program hangs.

Whether preemption saves you depends only on where the producer lives:

```mermaid
flowchart TD
    A[Kernel spin-waits on work from another kernel] --> B{Producer in the same process?}
    B -- yes --> X[Not rescued: no intra-process preemption. Hangs if consumer fills the GPU]
    B -- no --> C{MPS, MIG or exclusive-process mode?}
    C -- yes --> Y[Not rescued: no context switch between the two]
    C -- no --> D{Pascal or newer, default compute mode?}
    D -- no --> Z[Not rescued: kernel-boundary switching only]
    D -- yes --> W[Usually rescued: time-slicing switches contexts and the producer runs. Not guaranteed]
```

The flowchart is Crovella's account: preemption ("otherwise described as context-switching") can let one process's work start before another's finishes, but not under "MIG, MPS, Exclusive-Process mode" or pre-Pascal, and "it doesn't apply to kernels launched from the same process"; and in the multi-process case "CUDA does not provide any guarantees of preemption" ([NVIDIA forums, Aug 2025](https://forums.developer.nvidia.com/t/cudalaunchcooperativekernel-behaviour/341549)).

What this means in practice:

- **[[Cooperative Groups|Cooperative launches]] and grid barriers** must have every block co-resident. Time-slicing can pause the whole grid and resume it, which is safe, but it can never create room for a grid that does not fit ([[Forward Progress and Inter-Block Synchronization]]).
- **[[Work Stealing and Dynamic Load Balancing|Persistent workers]]** that wait on each other rely on occupancy-bound execution, which preemption does not change.
- **MPS** removes time-slicing between its clients, which also removes the one thing that could have broken an inter-process spin-wait. MPS clients that wait on each other can deadlock where they would not under plain time-slicing.
- **[[GPU-Initiated Communication with NVSHMEM|Cross-GPU waits]]** (a kernel waiting on a peer GPU's signal) are rescued only if the peer's producer is not itself stuck behind something.

### Knobs You Can Actually Turn

| Layer | Knob | What it does | Status |
|---|---|---|---|
| Driver (bare metal) | `nvidia-smi compute-policy --set-timeslice` | Chooses default, short, medium or long slices | Undocumented; a 2022 forum question asking what the values mean got no answer ([NVIDIA forums](https://forums.developer.nvidia.com/t/is-there-any-document-on-set-timeslice-on-nvidia-smi/156566/2)) |
| Kubernetes DRA | `timeSlicingConfig.interval: Default \| Short \| Medium \| Long` | Sets "the CUDA time-slice duration" per claim | Alpha, behind `TimeSlicingSettings`; "No memory isolation", "No throughput guarantees"; no effect on a MIG slice; cannot coexist with MPS on one GPU ([DRA driver docs](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/time-slicing/)) |
| vGPU | Best effort, equal share, fixed share schedulers | Default slice 2 ms (up to 8 vGPUs) or 1 ms; range 1 to 30 ms; 480 or 960 Hz; overshoot is paid back by shortening later slices | Documented ([NVIDIA vGPU guide](https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/changing-vgpu-scheduling-policy.html)) |
| MPS v3 | Base timeslice, per-server scaling, switch rate | "Longer compute turns to servers hosting workloads that need them" | New in CUDA 13.5 ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)) |
| Windows | TDR delay | Preempt, then reset the GPU after 2 s by default | Documented ([Microsoft](https://learn.microsoft.com/windows-hardware/drivers/display/timeout-detection-and-recovery)) |
| In-process | Stream priorities, green contexts, CLC | Prefer, reserve or yield SMs; never preempt a running block | See [[Streams, Events and Async Execution]], [[Green Contexts and SM Partitioning]] |

A Red Hat workshop gives the bare-metal values as Short 2 ms, Medium 10 ms and Long 30 ms ([Red Hat](https://redhat-ai-services.github.io/etx-serving-at-scale/modules/module-02-timeslicing.html)); NVIDIA's own docs do not state them, so treat those as unconfirmed.

### Software Preemption: Slicing, Flags and Resets

Hardware preemption switches whole contexts on a millisecond clock and gives no priorities. Research systems therefore preempt *inside* one context, by controlling how much work is ever in flight:

| Approach | Mechanism | Preemption latency | Catch |
|---|---|---|---|
| **Reset** (REEF, OSDI 2022) | Kill a best-effort kernel and rerun it later; safe because most DNN inference kernels are idempotent | Microseconds; up to 7.7x more throughput than dedicating the GPU, under 2% overhead for real-time work ([USENIX](https://www.usenix.org/conference/osdi22/presentation/han)) | Only idempotent kernels; full version on AMD |
| **Slice and flag** (Tally, ASPLOS 2025) | Rewrite PTX: split grids into sub-kernels via a `blockIdx` offset, or turn kernels into worker loops that check a preemption flag each iteration | Block-level turnaround about 304 µs vs 10 ms at kernel level; 7.2% P99 overhead vs 252% for time-slicing ([Tally](https://export.arxiv.org/pdf/2410.07381)) | Rewriting costs best-effort kernels about 25% |
| **Timeslice yield** (GPreempt, ATC 2025) | "Timeslice-based yield" with hint-based pre-preemption overlapped with data preparation | Within 40 µs; works for non-idempotent kernels ([USENIX](https://www.usenix.org/conference/atc25/presentation/fan)) | Needs its own runtime |
| **TPC slicing** (LithOS, SOSP 2025) | Intercept CUDA calls, slice kernels to a 500 µs quantum, allocate TPCs per launch | Hundreds of µs; tail latency 13x lower than MPS ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/)) | Cannot slice cooperative or persistent kernels; relies on MPS |
| **Kernel ticks** (Hummingbird, 2026) | PTX transform into split-kernels (about 77 µs on average, capped at 400 µs), at most one best-effort split queued at a time | 139 µs average; 3.0x REEF's SLO attainment on A100, also L40S and H100 ([arXiv 2601.04071](https://arxiv.org/html/2601.04071v1)) | Same slicing limits |
| **Cooperative yield** (Blackwell CLC) | A persistent kernel asks the hardware for its next tile; a failed request can mean a higher-priority kernel is waiting, so the block exits | About one tile | Blackwell only; the kernel must be written for it ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cluster-launch-control.html); [[Persistent Kernels and Stream-K]]) |

Policies, newer systems and a side-by-side comparison are in [[Software GPU Schedulers for Multi-Tenant Inference]]. The common lesson: latency comes from **bounding the work in flight**, not from saving state faster. All slicing systems share the same blind spot, kernels that must be co-resident (cooperative grids, persistent kernels), which is exactly where hardware preemption is also least useful.

### AMD: CWSR and the MES

AMD's equivalent of instruction-level preemption is **compute wave save restore (CWSR)**, which "allows the GPU to preempt shader execution in the middle of a compute wave". A trap handler running on the compute unit saves VGPRs, SGPRs, hardware registers (PC, EXEC, status) and LDS, the last only by the first wave of each workgroup, into a save area "allocated per queue in user mode" ([amd-gfx patch, Nov 2017](https://lists.freedesktop.org/archives/amd-gfx/2017-November/015771.html); first for GFX8). On newer GPUs the **Micro Engine Scheduler (MES)** firmware maps user queues onto hardware queues; when there are more queues than hardware slots, "the MES firmware will preempt other user queues" so each gets a time slice, while kernel queues are "never preempted" ([Linux kernel docs](https://docs.kernel.org/7.1/_sources/gpu/amdgpu/gc/mes.rst.txt); [[ROCm and HIP]]). The key difference from NVIDIA: AMD preempts *queues*, which can belong to the same process, and the mechanism is open source in the Linux kernel.

## ***Where It Is Now***
---
*As of late November 2026, hardware time-slicing is unchanged in principle since Pascal, but it is becoming configurable, and most of the real progress on preemption is happening in software and in cooperative kernel designs.*

- **MPS v3 weighted time-slicing (CUDA 13.5, Nov 4, 2026).** Multiple MPS servers on one GPU are still time-sliced against each other, but you can now set a base timeslice, scale it per server and tune how fast the GPU switches, alongside SM partitions that lend and borrow SMs ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/); [[MIG and MPS - Sharing a GPU]]).
- **Kubernetes exposes the slice length.** NVIDIA's DRA driver, donated to the Kubernetes project in March 2026, has an alpha `TimeSlicingSettings` gate with `Short`/`Medium`/`Long` intervals per resource claim ([DRA driver docs](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/time-slicing/); [[GPU Cluster Infrastructure]]).
- **Cooperative preemption in production kernels.** Cursor's Mixture-of-Kittens MoE training megakernel on GB300 NVL72 (Aug 2026) uses Cluster Launch Control so it can yield SMs to higher-priority streams such as FSDP all-gathers ([Cursor](https://cursor.com/blog/mixture-of-kittens); [[Work Stealing and Dynamic Load Balancing]]).
- **Software preemption keeps getting faster.** Hummingbird (arXiv, Jan 2026) reports 139 µs average preemption delay on A100s and evaluates on H100 and L40S, and Berth (arXiv 2611.25091, Nov 2026) argues for scheduling around the existing time-slicer instead: it gates best-effort launches while a latency-critical request runs and shortens the best-effort context's slice to 500 µs, reporting 95.8% mean SLO attainment on an A100 against 97.9% running alone ([Berth](https://arxiv.org/pdf/2611.25091); [[Software GPU Schedulers for Multi-Tenant Inference]]).
- **Partitioning instead of preemption.** For latency-critical work inside one process, the 2026 answer is still to reserve SMs with [[Green Contexts and SM Partitioning|green contexts]] rather than to preempt; CUDA 13.4 and 13.5 extended green contexts to multi-die Blackwell parts.

## ***Trade-offs & Open Problems***
---
*Preemption trades throughput for responsiveness, and the price is set by how much on-chip state a GPU carries. The unsolved part is preemption inside one process, where today's AI workloads actually share the GPU.*

- **State size grows every generation.** Bigger register files and shared memory, plus Blackwell's separate 256 KB Tensor Memory per SM ([[Blackwell Architecture]]), make each switch more expensive. Whether Tensor Memory is saved the same way is not documented publicly.
- **Slices are coarse and opaque.** Millisecond slices are fine for desktops, not for microsecond inference SLOs. NVIDIA documents slice lengths for vGPU but not for bare-metal `compute-policy`, and descriptions disagree: Bakita and Anderson measured 1 to 2 ms, while the LithOS authors describe switches "every few hundred microseconds". Berth (Nov 2026) reports the driver's default compute slice as 2,048 µs, set per compute group through the `NVA06C_CTRL_CMD_SET_TIMESLICE` control, and measured a probe kernel's wait next to long kernels on an A100 at P99 1.62 ms, max 2.26 ms, with a switch of about 0.2 ms ([Berth](https://arxiv.org/pdf/2611.25091)).
- **No priorities across contexts.** The runlist is round-robin. GCAPS had to patch about 300 lines of the Tegra driver to get priority-based preemption, with runlist update delays averaging 421 µs on Xavier NX and 783 µs on Orin Nano ([GCAPS](https://par.nsf.gov/servlets/purl/10527894)).
- **No intra-process preemption.** The scheduler never takes back a running block within a context. Every fix (slicing, flags, CLC, green contexts) needs either a cooperative kernel or a reserved partition.
- **Sharing modes cut both ways.** MPS and MIG remove time-slicing overhead but also remove the context switch that could rescue an inter-process wait. Under time-slicing, DCGM cannot attribute metrics to containers ([[MIG and MPS - Sharing a GPU]]).
- **Context creation is itself interference.** Initialising a CUDA context produced about 100 ms of compute-engine interference in Bakita and Anderson's tests ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)), which matters for serverless GPU platforms that start processes often.
- **Correctness under preemption is folklore.** How occupancy-bound execution interacts with time-slicing is not specified anywhere official ([[Forward Progress and Inter-Block Synchronization]]; [[GPU Memory Model Testing and Verification]]).

## ***Resources***
---
*Start with the Pascal Tuning Guide and Bakita and Anderson for the mechanism, then Crovella's thread for what it means for your kernels, then the research systems.*

- [Pascal Tuning Guide](https://docs.nvidia.com/cuda/pdf/Pascal_Tuning_Guide.pdf): NVIDIA. Section 1.4.7, compute preemption.
- [Demystifying NVIDIA GPU Internals to Enable Reliable GPU Management](https://www.cs.unc.edu/~jbakita/rtas24.pdf): Bakita and Anderson, RTAS 2024. Channels, TSGs, runlists, measured slices on nine GPUs.
- [GCAPS](https://par.nsf.gov/servlets/purl/10527894): Wang, Liu, Wong, Kim, ECRTS 2024. Priority preemption by patching the Tegra driver; measured switch costs.
- [The Case for Limited-Preemptive Scheduling in GPUs for Real-Time Systems](https://ospert18.ittc.ku.edu/ospert2018_roy.pdf): Spliet and Mullins, OSPERT 2018. Kepler context-switch measurements and models.
- [cudaLaunchCooperativeKernel behaviour](https://forums.developer.nvidia.com/t/cudalaunchcooperativekernel-behaviour/341549): NVIDIA forums, Aug 2025. Crovella on what preemption does and does not guarantee.
- [MPS architecture](https://docs.nvidia.com/deploy/mps/latest/architecture.html): NVIDIA. The time-sliced scheduler between contexts.
- [vGPU scheduling policies](https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/changing-vgpu-scheduling-policy.html): NVIDIA. The only documented slice lengths.
- [NVIDIA DRA driver: time-slicing](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/time-slicing/): Kubernetes SIG. Slice intervals per claim.
- [CUDA 13.5 release blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/): NVIDIA, Nov 4, 2026. MPS v3 weighted time-slicing.
- [Timeout detection and recovery](https://learn.microsoft.com/windows-hardware/drivers/display/timeout-detection-and-recovery): Microsoft. The 2 s watchdog.
- [REEF](https://www.usenix.org/conference/osdi22/presentation/han) (OSDI 2022), [Tally](https://export.arxiv.org/pdf/2410.07381) (ASPLOS 2025), [GPreempt](https://www.usenix.org/conference/atc25/presentation/fan) (ATC 2025), [LithOS](https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/) (SOSP 2025), [Hummingbird](https://arxiv.org/html/2601.04071v1) (arXiv 2026): software preemption.
- [AMD CWSR patch](https://lists.freedesktop.org/archives/amd-gfx/2017-November/015771.html) and [MES docs](https://docs.kernel.org/7.1/_sources/gpu/amdgpu/gc/mes.rst.txt): AMD's mechanism, in the Linux kernel.
- [Tom's Hardware GTX 1080 review](https://www.tomshardware.com/reviews/nvidia-geforce-gtx-1080-pascal,4572-3.html): Pascal graphics vs compute preemption, 2016.

## ***Related Notes***
---
*The scheduling, sharing and synchronization notes this one ties together.*

- [[MIG and MPS - Sharing a GPU]] — The sharing modes that replace or remove time-slicing.
- [[Green Contexts and SM Partitioning]] — Reserving SMs inside one process instead of preempting.
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — Channels, doorbells and the runlist format underneath time-slicing.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — The research schedulers built on top of these mechanisms, compared.
- [[Streams, Events and Async Execution]] — Stream priorities, which never preempt running blocks.
- [[Forward Progress and Inter-Block Synchronization]] — Why spin-waits need co-residency, and what preemption adds.
- [[Cooperative Groups]] — Grid-wide barriers and cooperative launch under sharing.
- [[Persistent Kernels and Stream-K]] — Cluster Launch Control as cooperative preemption.
- [[Work Stealing and Dynamic Load Balancing]] — Persistent workers and yielding SMs.
- [[Megakernels]] — Long-running kernels that make preemption matter.
- [[Debugging with compute-sanitizer and cuda-gdb]] — Single-GPU debugging, which compute preemption made possible.
- [[CUDA Programming Model]] — How blocks are handed to SMs.
- [[Occupancy and Latency Hiding]] — Why big register files help speed and hurt switching.
- [[GPU Memory Hierarchy]] — The state that has to move on a switch.
- [[Shared Memory and Bank Conflicts]] — Shared memory size per SM.
- [[Blackwell Architecture]] — Tensor Memory and Cluster Launch Control.
- [[ROCm and HIP]] — AMD's queues, CWSR and MES.
- [[GPU-Initiated Communication with NVSHMEM]] — Waits that cross GPUs.
- [[GPU Memory Model Testing and Verification]] — Forward-progress assumptions under test.
- [[LLM Serving]] — Where time-slicing jitter shows up as tail latency.
- [[GPU Cluster Infrastructure]] — Kubernetes GPU sharing.
- [[CPU Scheduling]] — The CPU-side ideas of time slices and preemption.
