---
tags:
  - gpu-programming
  - cuda
  - scheduling
  - gpu-sharing
  - multi-tenancy
  - inference
  - preemption
  - slo
status: complete
sources:
  - https://www.usenix.org/conference/osdi20/presentation/gujarati
  - https://www.usenix.org/conference/osdi22/presentation/han
  - https://www.usenix.org/conference/nsdi23/presentation/wu
  - https://vincen.tl/files/ng23paella.pdf
  - https://fotstrt.github.io/files/2024-orion.pdf
  - https://export.arxiv.org/pdf/2410.07381
  - https://jamesthez.github.io/files/bless-eurosys25.pdf
  - https://www.usenix.org/conference/osdi25/presentation/shen-weihang
  - https://ipads.se.sjtu.edu.cn/zh/publications/osdi25-shen-weihang.pdf
  - https://www.usenix.org/conference/atc25/presentation/fan
  - https://pdl.cmu.edu/PDL-FTP/BigLearning/lithos_sosp25_abs.shtml
  - https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/
  - https://arxiv.org/html/2601.04071v2
  - https://arxiv.org/html/2512.24637v2
  - https://arxiv.org/pdf/2610.07504
  - https://www.usenix.org/conference/osdi26/presentation/yu-shan
  - https://arxiv.org/html/2505.04021v3
  - https://arxiv.org/pdf/2611.25091
  - https://gitee.com/openeuler/xsched
created: 2026-12-09
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Inference Leaves the GPU Idle|Inference Leaves the GPU Idle]]
    - [[#What the Hardware Gives You|What the Hardware Gives You]]
- [[#Foundations|Foundations]]
    - [[#Latency-Critical and Best-Effort|Latency-Critical and Best-Effort]]
    - [[#Three Levers - Feed, Place, Stop|Three Levers: Feed, Place, Stop]]
    - [[#Where the Scheduler Sits|Where the Scheduler Sits]]
    - [[#XSched's Preemption Levels|XSched's Preemption Levels]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Common Loop|The Common Loop]]
    - [[#Worked Example - Why Feed Control Matters|Worked Example: Why Feed Control Matters]]
    - [[#Kernel Slicing in Code|Kernel Slicing in Code]]
    - [[#Policies - Who Goes Next|Policies: Who Goes Next]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
    - [[#LLM Serving - Steps, Memory and Many Models|LLM Serving: Steps, Memory and Many Models]]
    - [[#What Defeats Slicing|What Defeats Slicing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A multi-tenant inference scheduler is a piece of software that sits between applications and the CUDA driver and decides which tenant's kernels the GPU sees, and when. Its job is to keep latency-critical requests inside their SLO while letting best-effort work soak up the idle cycles.*

- **Why software:** NVIDIA's hardware gives you round-robin time-slicing between processes, MPS (no preemption, priority is "only a performance hint"), MIG (static slices) and [[Green Contexts and SM Partitioning|green contexts]] (static SM reservations inside one process). None of them knows what an SLO is ([[GPU Preemption and Time-Slicing]], [[MIG and MPS - Sharing a GPU]]).
- **Three levers:** *feed* (hold back how much best-effort work is queued), *place* (choose which SMs or TPCs a kernel may use), *stop* (preempt work that is already running). Every system is a mix of the three.
- **Main families:** reset-based preemption (REEF, OSDI 2022), compiler-instrumented dispatch (Paella, SOSP 2023), interference-aware admission (Orion, EuroSys 2024; Mosaic, 2026), kernel slicing and flags (Tally, ASPLOS 2025; Hummingbird, 2026), spatial right-sizing (BLESS, EuroSys 2025; LithOS, SOSP 2025), driver-level preemption (GPreempt, ATC 2025; XSched, OSDI 2025) and memory-first LLM co-serving (Prism, OSDI 2026; MSched, 2026).
- **The headline tension:** the systems that get closest to running alone usually do it by keeping best-effort work off the GPU. Berth (arXiv, Nov 2026) reports 95.8% mean SLO attainment against 97.9% running alone while keeping 48% of best-effort throughput, using only the existing time-slicer plus feed control ([arXiv 2611.25091](https://arxiv.org/pdf/2611.25091)).
- **Blind spots everyone shares:** kernels whose blocks must be co-resident (cooperative and [[Persistent Kernels and Stream-K|persistent kernels]], [[Megakernels|megakernels]]) cannot be sliced, and closed-library kernels ([[cuBLAS and cuDNN]]) ship no PTX to rewrite.

## ***The Problem***
---
*Inference services rarely fill a GPU, but they need it the instant a request arrives. Sharing the idle time with other work is easy; sharing it without breaking the service's tail latency is the hard part.*

### Inference Leaves the GPU Idle

A dedicated inference GPU is mostly waiting: for requests to arrive, for the CPU to tokenize and batch, for the network. Orion measured a ResNet-50 inference service beside training going from 7% to 36% compute utilisation and from 11% to 49% SM utilisation once the two shared the GPU under its scheduler ([Orion, EuroSys 2024](https://fotstrt.github.io/files/2024-orion.pdf)). The obvious fix is to put a second tenant (a training job, a batch job, another model) on the same GPU. The obvious fix breaks the first tenant:

| Sharing mode | Measured effect on the latency-critical tenant | Source |
|---|---|---|
| Plain MPS, ResNet-50 next to BERT-large training | 0.0% of requests met the SLO | [Berth](https://arxiv.org/pdf/2611.25091) |
| Default time-slicing, same pair | 64.9% met the SLO, vs 97.3% alone | [Berth](https://arxiv.org/pdf/2611.25091) |
| Time-slicing, BERT inference next to Whisper training | P99 latency +252% | [Tally](https://export.arxiv.org/pdf/2410.07381) |
| TGS (OS-layer sharing) | P99 overhead 188.9% | [Tally](https://export.arxiv.org/pdf/2410.07381) |
| Two CUDA streams (H100 and other GPUs) | 26 to 99% of requests over a 1.1x SLO | [Mosaic](https://arxiv.org/pdf/2610.07504) |

The same pattern shows up in [[LLM Serving]], where many fine-tuned or rarely used models would each waste a whole GPU, and in clusters, where statically binding GPUs to containers leaves them underused ([TGS, NSDI 2023](https://www.usenix.org/conference/nsdi23/presentation/wu); [[Cluster Scheduling]]).

### What the Hardware Gives You

| Mechanism | What it does | Why it is not enough for SLOs |
|---|---|---|
| Time-slicing between contexts | Round-robin, default slice 2,048 µs on the A100 Berth measured | No priorities; the latency-critical process waits its turn ([[GPU Preemption and Time-Slicing]]) |
| MPS | Clients run concurrently in one shared time-slice group | No preemption between clients; client priority is "only a performance hint" ([Berth](https://arxiv.org/pdf/2611.25091)) |
| MIG | Hardware-isolated slices | Static; idle capacity in one slice cannot help another ([[MIG and MPS - Sharing a GPU]]) |
| Stream priorities | Prefer pending blocks of the urgent stream | Never take back a running block ([[Streams, Events and Async Execution]]) |
| Green contexts | Reserve SMs per context inside one process | Static reservation; Mosaic still saw 2.0 to 54% SLO violations at 1.1x ([Mosaic](https://arxiv.org/pdf/2610.07504); [[Green Contexts and SM Partitioning]]) |

The gap is a scheduler that knows *which* tenant is urgent, *how long* each kernel will take, and *what* it can safely interrupt. That scheduler has to be built in software.

## ***Foundations***
---
*Four ideas carry the rest: the two classes of tenant, the three levers a scheduler can pull, the layer it is built at, and how deep into the GPU's queues it can reach.*

### Latency-Critical and Best-Effort

Almost every system splits tenants into two classes:

- **Latency-critical (LC), also "high priority" or "real-time":** an inference service with a service-level objective (SLO), such as "P99 under 2x the latency when running alone". The metric is **SLO attainment**, the share of requests that finish inside the SLO.
- **Best-effort (BE), also "opportunistic" or "low priority":** training, batch inference, analytics. The metric is **throughput** relative to running alone.

A good scheduler moves the point (LC attainment, BE throughput) up and to the right. **Goodput** folds both into one number: requests per second that met their SLO.

### Three Levers: Feed, Place, Stop

| Lever | Question it answers | Examples |
|---|---|---|
| **Feed** (admission, launch gating) | How much BE work is allowed into the GPU's queues right now? | Orion's duration throttle, Paella's dispatcher, Berth's request gate and queue bound, Hummingbird's "kernel-tick" (at most one BE kernel queued) |
| **Place** (spatial partitioning) | Which SMs or TPCs may this kernel use? | BLESS's MPS SM limits per "kernel squad", LithOS's per-launch TPC masks, Mosaic's choice between full sharing and green contexts |
| **Stop** (preemption) | Can work already running be interrupted, and how fast? | REEF's kill-and-rerun, Tally's preemption flag, GPreempt's timeslice yield, XSched's Level 2 and 3, Blackwell's Cluster Launch Control |

Feeding is cheap and fully general, but it only controls *future* work. Stopping controls *present* work, but needs help from the kernel, the driver or the hardware. Placing avoids the question by never letting the tenants touch the same SMs, at the cost of idle capacity in each partition. The LC tenant's worst-case extra delay is roughly what the BE tenant has in flight plus what it costs to get it off the GPU:

$$
\Delta T_{\text{LC}} \;\lesssim\; \underbrace{W_{\text{queued}}}_{\text{feed}} \;+\; \underbrace{T_{\text{stop}}}_{\text{stop}} \;+\; \underbrace{I_{\text{shared}}}_{\text{place}}
$$

*Reading:* the extra latency a request sees is the BE work it must wait behind ($W_{\text{queued}}$), plus the time to clear or interrupt the BE kernel that is running ($T_{\text{stop}}$), plus slowdown from sharing caches, HBM bandwidth and SMs while both run ($I_{\text{shared}}$). Feed control shrinks the first term, preemption the second, partitioning the third.

### Where the Scheduler Sits

| Layer | How it sees kernels | Transparent to apps? | Examples |
|---|---|---|---|
| Serving framework | Owns the model and the request queue | No | Clockwork (one inference at a time), Prism (SGLang, 22 changed lines) |
| ML framework hook | Intercepts PyTorch's GPU operations | Mostly | Orion |
| [[CUDA API Interception and Virtual GPUs\|CUDA API interception]] (`LD_PRELOAD`) | Wraps runtime or driver calls, keeps software queues | Yes | TGS, LithOS, Berth |
| Compiler / PTX rewrite | Changes the kernel's code | Needs PTX | Paella (TVM), Tally, Hummingbird, XSched Level 2 guardian code |
| Driver | ioctls, timeslice controls, runlists | Needs privilege or a patched driver | GPreempt, XSched Level 3 |

Berth's paper makes a practical point about the API layer: a wrapper around `cudaLaunchKernel` misses launches made from inside cuBLAS, cuDNN and other libraries, so it hooks the CUDA driver's launch path instead (extending libsmctrl's launch callback), plus the synchronize calls and `cudaGraphLaunch`/`cuGraphLaunch` ([Berth](https://arxiv.org/pdf/2611.25091); [[CUDA Graphs]]).

### XSched's Preemption Levels

XSched (OSDI 2025) gives the cleanest vocabulary for "how deep can a scheduler reach". It models any accelerator as a command queue and asks what the hardware lets the host do to it ([XSched paper](https://ipads.se.sjtu.edu.cn/zh/publications/osdi25-shen-weihang.pdf)):

| Level | What can be preempted | What the hardware must offer | P99 preemption latency in XSched's test |
|---|---|---|---|
| **Lv1: pending commands** | Commands not yet sent to the device | Launch and synchronize only ("all XPUs provide") | About 8T: 8 in-flight commands of T = 0.5 ms each, so about 4 ms |
| **Lv2: in-flight commands** | Commands queued on the device but not started | Deactivate and reactivate a hardware queue; on NVIDIA done by injecting "guardian" code that checks a flag and aborts | About 1T, so about 0.5 ms |
| **Lv3: running commands** | The kernel that is executing | Interrupt and restore; on NVIDIA by setting the target TSG's timeslice to zero, or an undocumented ioctl that interrupts idempotent kernels | 32 µs on a GV100 |

*Reading:* each level up cuts preemption latency by roughly the length of what it can now interrupt. Lv1 is just feed control; Lv3 is real preemption. The K40m could only reach Lv2.

## ***How We Got Here***
---
*The field moved from predictability (run one thing at a time, predictably) to preemption (interrupt best-effort work fast), then to transparency (do it without touching applications), and in 2026 back toward feed control around hardware that already exists.*

```mermaid
timeline
    title Software schedulers for shared inference GPUs
    2020 : Clockwork : predictable serving, one inference per GPU at a time
    2022 : REEF : kill and rerun idempotent best-effort kernels
    2023 : TGS : OS-layer sharing for containers : Paella : compiler-instrumented dispatch
    2024 : Orion : interference-aware kernel admission
    2025 : BLESS : bubble-less spatial-temporal sharing : Tally : slicing and preemption flags : XSched : preemption levels for any XPU : GPreempt : timeslice yield : LithOS : TPC scheduling, an OS for the GPU
    2026 : Hummingbird : microsecond split-kernels : MSched : memory scheduled with compute : Prism : memory ballooning for many LLMs : Mosaic : interference prediction : Berth : feed control around the existing time-slicer
```

- **Predictability first (2020).** Clockwork argued that DNN inference is deterministic, so variability comes from the serving stack, not the model. It runs one inference at a time per GPU and plans around predicted latencies, meeting 100 ms targets for 99.997% of requests on production traces ([Clockwork, OSDI 2020](https://www.usenix.org/conference/osdi20/presentation/gujarati)). It gave up sharing to get predictability.
- **Fast preemption (2022 to 2025).** REEF observed that most inference kernels are idempotent and simply killed best-effort kernels, rerunning them later ([REEF, OSDI 2022](https://www.usenix.org/conference/osdi22/presentation/han)). GPreempt removed the idempotence requirement with a timeslice-based yield and hint-based pre-preemption, within 40 µs ([GPreempt, ATC 2025](https://www.usenix.org/conference/atc25/presentation/fan)).
- **Owning the queue (2023).** Paella treated the hardware block scheduler as a black box with FIFO head-of-line blocking (filling 32 queues with dependent kernels used only 18% of the GPU in its worst case), so it instrumented every kernel to report block start and end and dispatched work itself ([Paella, SOSP 2023](https://vincen.tl/files/ng23paella.pdf)).
- **Interference and transparency (2023 to 2025).** TGS shared GPUs beneath containers with adaptive rate control and transparent unified memory ([TGS](https://www.usenix.org/conference/nsdi23/presentation/wu)). Orion profiled kernels as compute- or memory-bound and co-scheduled complementary ones ([Orion](https://fotstrt.github.io/files/2024-orion.pdf)). Tally and LithOS added slicing so that no best-effort kernel could hold the GPU long ([Tally](https://export.arxiv.org/pdf/2410.07381); [LithOS, SOSP 2025](https://pdl.cmu.edu/PDL-FTP/BigLearning/lithos_sosp25_abs.shtml)).
- **2026: memory and minimalism.** For LLMs, memory became the binding constraint: MSched found unified-memory thrashing slowed oversubscribed Llama3-8B inference about 78x and scheduled memory alongside compute ([MSched](https://arxiv.org/html/2512.24637v2)), and Prism unified spatial and temporal sharing through memory ballooning ([Prism](https://arxiv.org/html/2505.04021v3)). Berth went the other way on compute: no new preemption at all ([Berth](https://arxiv.org/pdf/2611.25091)).

## ***How It Works***
---
*Strip away the details and every system runs the same loop: intercept launches, hold them in software queues, release a bounded amount of best-effort work, and get it out of the way when a latency-critical request shows up.*

### The Common Loop

```mermaid
flowchart TD
    subgraph Apps
        LC[Latency-critical service]
        BE[Best-effort job]
    end
    LC -->|kernel launches| I[Interception layer]
    BE -->|kernel launches| I
    I --> QL[LC software queue]
    I --> QB[BE software queue]
    QL --> S{Scheduler}
    QB --> S
    P[(Kernel profiles: duration, SM need, compute or memory bound)] --> S
    S -->|LC: launch now, high-priority stream or reserved SMs| G[GPU]
    S -->|BE: launch only if budget allows| G
    S -.->|LC request arrives| X[Stop BE: wait, slice boundary, flag, kill or interrupt]
    X -.-> G
    G -->|completion events| S
```

1. **Intercept.** Launches go into per-tenant software queues instead of straight to CUDA streams, so the hardware's FIFO queues never fill with BE work.
2. **Profile.** Most systems need a duration estimate per kernel. Orion profiles offline with Nsight; BLESS profiles each kernel at 6%, 12% ... 100% of the SMs (about 1.9 s on average); LithOS updates online "latency micro-models" as kernels finish; Mosaic predicts interference with analytical plus XGBoost models in about 1 to 8 µs ([[Profiling with Nsight Compute and Nsight Systems]], [[Analytical GPU Performance Models]]).
3. **Admit BE work under a budget.** Orion allows outstanding BE work worth at most 2.5% of the LC request's latency (DUR_THRESHOLD); Berth keeps at most f = 1 ms of predicted BE work queued per GPU; Hummingbird keeps at most one BE kernel queued.
4. **Stop BE work when LC arrives.** The options are the "Stop" column of the levers table, from waiting for a slice to end to killing the kernel.
5. **Learn from completions** and repeat.

### Worked Example: Why Feed Control Matters

Take one A100 shared by an LC inference service and a BE training job in two processes, so the hardware time-slices between them. Berth measured a default compute slice of 2,048 µs and a switch cost of "about 0.2 ms" ([Berth](https://arxiv.org/pdf/2611.25091)). Suppose (illustrative numbers) one LC request needs $T_{\text{alone}}$ = 5 ms of GPU time and has a 10 ms SLO.

**Without any scheduler**, the training job always has work queued, so round-robin alternates between the two. The request needs $\lceil 5 / 2.048 \rceil = 3$ slices and waits about one BE slice plus a switch before each:

$$
T_{\text{LC}} \approx T_{\text{alone}} + 3\,(q + c) = 5 + 3\,(2.048 + 0.2) \approx 11.7\ \text{ms}
$$

That misses the 10 ms SLO even though the GPU is only "half" taken.

**With Berth-style feed control**, the BE process's launches are held while the request is in flight, and its slice is shortened to $q_{\text{BE}}$ = 500 µs. The request now waits at most for whatever BE work was already running, then has the GPU to itself:

$$
T_{\text{LC}} \approx T_{\text{alone}} + \min(q_{\text{BE}}, W_{\text{queued}}) + c = 5 + 0.5 + 0.2 = 5.7\ \text{ms}
$$

*Reading:* gating removes the repeated waits; the short BE slice bounds the one wait that is left. Berth measured the effect directly: a tiny probe kernel's P99 wait fell from 2.25 ms to 0.55 ms with the 500 µs BE slice under feed control. The slice is set through the resource-manager control `NVA06C_CTRL_CMD_SET_TIMESLICE`, which the CUDA driver already issues for each compute group; Berth's shim rewrites the value in the BE process only, with no privileges ([Berth](https://arxiv.org/pdf/2611.25091)).

The price is BE throughput: every millisecond the gate is closed, training does nothing. Berth kept 48% of BE throughput on average; that is the number to weigh against attainment.

### Kernel Slicing in Code

Slicing (Tally, LithOS, Hummingbird) turns one long BE kernel into many short ones so that there is always a chance to step aside soon. A hand-written version of the transform looks like this:

```cpp
__global__ void scale_sliced(float* x, float a, int n, int block_offset) {
    int b = blockIdx.x + block_offset;            // block index in the ORIGINAL grid
    int i = b * blockDim.x + threadIdx.x;
    if (i < n) x[i] *= a;
}

// Host side: the original launch was scale<<<4096, 256>>>(x, a, n)
for (int off = 0; off < 4096; off += 512) {
    wait_while_lc_request_in_flight();            // feed control between slices
    scale_sliced<<<512, 256, 0, be_stream>>>(x, a, n, off);
}
```

- Line 1: the kernel takes one extra argument, `block_offset`, saying where this slice starts in the original grid.
- Line 2: each block works out which block it *would* have been in the unsliced launch.
- Lines 3 to 4: the body is unchanged; it uses the rebuilt index.
- Line 8: the original 4,096-block grid is launched as 8 slices of 512 blocks.
- Line 9: before each slice, the host checks whether an LC request is running and waits if so. The LC request now waits for at most one slice, not the whole kernel.
- Line 10: launch the slice on the BE stream.

Tally does this automatically on PTX by adding the block offset, and also offers a second transform modelled on persistent thread blocks: worker blocks pull task indices from a global counter and check a preemption flag each iteration, so a kernel can stop early and resume. At run time it profiles each BE kernel's *turnaround latency* (how long until it releases the GPU) under candidate configurations and picks the fastest one under a 0.0316 ms threshold ([Tally](https://export.arxiv.org/pdf/2410.07381)). A real transform must also fix reads of `gridDim`, which inside a slice would report 512 instead of 4,096. Hummingbird's split-kernels average about 77 µs and its measured preemption delay averages 139 µs ([Hummingbird](https://arxiv.org/html/2601.04071v2)); LithOS targets roughly 500 µs slices ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/)).

### Policies: Who Goes Next

The mechanism decides how fast you *can* switch; the policy decides *whether* to.

| Policy | Rule | Used by |
|---|---|---|
| Strict priority | LC always first; BE only in gaps | REEF, Tally, GPreempt, Hummingbird |
| Interference-aware admission | Admit a BE kernel only if it needs few enough SMs and has a different profile (compute- vs memory-bound) from the running LC kernel | Orion (kernels over 60% compute or memory throughput count as bound) |
| Predicted-slowdown admission | Admit a BE kernel only if predicted LC slowdown stays inside the tolerance | Mosaic (MosaicSched) |
| Progress balancing | Pick the next kernel from the request furthest behind its expected progress; group kernels into "kernel squads" and choose an SM split per squad | BLESS (96.2% agreement with the true best split) |
| Shortest remaining time plus fairness | SRPT with a deficit counter | Paella |
| Deadline-aware feed | Gate BE for a whole request plus 0.5 ms grace; for LLM engines, compare slack against the per-step deadline; tiered tenants yield to tighter ones | Berth |
| Deadline drop | Order by time-to-first-token deadline; drop requests that would miss (Moore-Hodgson) | Prism |
| Right-sizing | Give each kernel the fewest TPCs that keep its latency, lend the rest | LithOS (about a quarter of GPU capacity saved, under 4% slowdown) |

These are the GPU versions of familiar OS ideas: priorities, admission control, SRPT, deficit round robin ([[CPU Scheduling]], [[sched_ext and Pluggable Scheduling]], [[Tail Latency and Hedging]]).

### The Systems Side by Side

| System | Venue | Layer | Main lever | Reported result |
|---|---|---|---|---|
| Clockwork | OSDI 2020 | Serving system | Feed (one at a time) | 100 ms SLO for 99.997% of requests |
| REEF | OSDI 2022 | Runtime, full version on AMD, restricted port on NVIDIA | Stop (kill idempotent kernels) | Up to 7.7x throughput vs a GPU dedicated to real-time work; under 2% latency overhead |
| TGS | NSDI 2023 | OS layer under containers | Feed (adaptive rate control) + unified memory | BE jobs up to 15x MPS's throughput |
| Paella | SOSP 2023 | Compiler (TVM) + dispatcher | Feed (block-level dispatch) | Up to 58x more load and 11x lower latency than Triton |
| Orion | EuroSys 2024 | PyTorch interception | Feed + interference-aware admission | LC P99 within 14% of ideal; 2.3 to 3x lower than REEF |
| Tally | ASPLOS 2025 | PTX rewrite | Stop (slices, flags) | 7.2% P99 overhead; over 80% of TGS's throughput |
| BLESS | EuroSys 2025 | MPS contexts with SM limits | Place (per-squad SM splits) | 21.1 to 37.3% lower average latency; 0.6% SLO violations |
| XSched | OSDI 2025 | Command-queue abstraction, any XPU | Stop (Lv1 to Lv3) | 32 µs P99 preemption on GV100; Triton LC P99 from 1.53x to 1.07x of standalone |
| GPreempt | ATC 2025 | Patched driver | Stop (timeslice yield) | Preemption within 40 µs, non-idempotent kernels too |
| LithOS | SOSP 2025 | CUDA interception + MPS | Place (TPC masks) + slicing | 13x lower tail latency than MPS; 4x lower than best prior work |
| Hummingbird | arXiv 2026 | PTX rewrite | Stop (split-kernels) + idle-time harvesting | 3.0x REEF's and 5.6x LithOS's SLO attainment on A100 |
| MSched | arXiv 2026 | On XSched, driver extensions | Memory scheduled at context switch | About 4.06x lower LC P99 and 2.43x BE throughput vs XSched |
| Mosaic | arXiv Oct 2026 | On Orion + green contexts | Predicted-interference admission | At most 1.0% SLO violations at 1.1x tolerance in most workloads |
| Prism | OSDI 2026 | Serving engine (kvcached) | Memory ballooning | Up to 3.3x TTFT SLO attainment; deployed on 10K+ GPUs |
| Berth | arXiv Nov 2026 | Driver launch callback + ioctl shim | Feed + short BE slice | 95.8% mean SLO attainment vs 97.9% alone; 48% BE throughput |

Sources: each system's paper, linked in [[#Resources|Resources]].

Berth also re-ran several of the others on one A100 across 31 scenario points. Its mean SLO attainment numbers, with the caveat that it implemented the baselines itself (LithOS as "TPC quotas (LithOS-like)", without its slicer or right-sizing), are:

```mermaid
xychart-beta
    title "Mean SLO attainment (%), Berth's A100 comparison, Nov 2026"
    x-axis ["Alone", "Berth", "MIG", "MPS part.", "TPC quota", "TGS", "XSched", "Orion", "Time-slice", "Tally", "MPS prio", "MPS"]
    y-axis "SLO attainment %" 0 --> 100
    bar [97.9, 95.8, 88.4, 87.1, 85.5, 84.9, 71.3, 52.8, 48.9, 24.5, 24.3, 3.8]
```

*Reading:* the four baselines closest to Berth (MIG, static MPS partitions, MPS limits, TPC quotas) get there by keeping BE work away from the LC tenant's SMs, and Berth reports 2.7 to 3.5x their BE throughput. Tally's low score here contrasts with its own paper's 7.2% overhead; different workloads, SLOs and implementations make cross-paper comparison unreliable ([Berth](https://arxiv.org/pdf/2611.25091)).

### LLM Serving: Steps, Memory and Many Models

LLM inference changes the problem in three ways ([[LLM Serving]], [[KV Cache]]):

- **The unit of latency is a step.** A continuous-batching engine runs one decode step after another, each with its own deadline (time per output token). Berth's rule for such engines gates BE work when the engine's slack against its per-step deadline runs low, instead of per request; with vLLM 0.11.0 serving Qwen2.5 models, the worst service attained 99.8 to 100% on Berth's LLM test points while training kept 17 to 38% of its alone throughput ([Berth](https://arxiv.org/pdf/2611.25091)).
- **Memory, not compute, runs out first.** Weights plus KV cache fill HBM, so co-located models compete for bytes before SMs. Demand paging through [[Unified Memory]] thrashes (MSched's 78x slowdown); MSched instead predicts each kernel's working set from its launch arguments and migrates pages at the context switch, approximating Belady's optimal eviction ([MSched](https://arxiv.org/html/2512.24637v2); [[Virtual Memory and Paging]]).
- **Many models, bursty demand.** Prism's production traces show groups of models becoming active together. Its kvcached driver reserves a large virtual address space per engine and maps physical pages on demand at 2 MB granularity through the CUDA virtual memory APIs, so idle models give memory back and hot ones grow; that single mechanism covers both temporal sharing (swap weights in) and spatial sharing (shrink KV reservations). Model activation takes 0.7 s for 1B to 8B models and 1.5 s for over 70B ([Prism](https://arxiv.org/html/2505.04021v3); [[PagedAttention]]).

SM-level sharing between the prefill and decode phases of one model (MuxServe, PD-Multiplexing with green contexts) is covered in [[Prefill-Decode Multiplexing on One GPU]], [[MIG and MPS - Sharing a GPU]] and [[Green Contexts and SM Partitioning]].

### What Defeats Slicing

| Kernel kind | Why slicing or flag-preemption fails | What still works |
|---|---|---|
| [[Cooperative Groups|Cooperative launches]], grid barriers | All blocks must be co-resident; a slice would deadlock at the barrier | Hardware time-slicing of the whole context; feed control |
| [[Persistent Kernels and Stream-K|Persistent kernels]], [[Megakernels|megakernels]] | One grid sized to the GPU loops for the whole job; no block boundary to stop at | Cooperative yield via Cluster Launch Control on Blackwell; time-slicing |
| Kernels that spin on other blocks | Stopping some blocks starves the waiters ([[Forward Progress and Inter-Block Synchronization]]) | Context-level preemption only |
| Closed-library kernels ([[cuBLAS and cuDNN]]) | No PTX to rewrite; Hummingbird substitutes [[CUTLASS and CuTe|CUTLASS]], LithOS reverse-engineers | Interception-level feed control (Berth, Orion) |
| [[CUDA Graphs]] | Many kernels launched by one call | Hook the graph launch, gate the whole graph |
| Non-idempotent kernels (in-place updates, atomics) | Kill-and-rerun (REEF, XSched's ioctl path) would corrupt results | Flag-based stop, timeslice yield (GPreempt), context save |

LithOS lists "cooperative and persistent kernels can't be sliced" as a limitation outright ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/)). This is exactly the direction high-performance inference kernels are moving, which is part of why feed control around the hardware time-slicer (Berth) and cooperative yielding are getting attention.

## ***Where It Is Now***
---
*As of December 2026, no NVIDIA product offers SLO-aware scheduling between tenants; research systems are converging on bounded feeding plus whichever stop mechanism the deployment allows, and LLM co-serving has become a memory-management problem.*

- **Berth (arXiv 2611.25091, Nov 2026)** is the strongest case yet for "no new preemption": it changes no application, framework, kernel or driver and needs no privileges, and also ran on a GH200 (worst tenant 94.2%, mean 95.5%, 51% BE throughput) ([Berth](https://arxiv.org/pdf/2611.25091)).
- **Interference prediction is getting accurate.** Mosaic (arXiv, Oct 5, 2026; ETH Zurich, Oxford, Wayve) cut median prediction error 3.2 to 6.3x versus KACE under SM partitioning and 7 to 82x on shared SMs across H100, A100, V100 and RTX 3090, and uses green contexts as its partitioning mechanism ([Mosaic](https://arxiv.org/pdf/2610.07504)).
- **Multi-LLM co-serving is in production.** Prism (OSDI 2026) reports deployment across 10K+ GPUs, with kvcached open source; one company saw 3.89x average throughput and another 2.86x revenue per GPU ([OSDI 2026 page](https://www.usenix.org/conference/osdi26/presentation/yu-shan); [arXiv](https://arxiv.org/html/2505.04021v3)).
- **XSched is open source** in the openEuler project ([Gitee](https://gitee.com/openeuler/xsched)), and MSched builds memory scheduling on top of it ([MSched](https://arxiv.org/html/2512.24637v2)).
- **Microsecond software preemption keeps improving**: Hummingbird (arXiv v2, Feb 2026) reports under 1% loss in LC attainment versus exclusive execution on A100, with L40S and H100 tests ([Hummingbird](https://arxiv.org/html/2601.04071v2)).
- **The hardware is inching closer.** CUDA 13.5 (Nov 2026) added weighted time-slicing between MPS servers, and Kubernetes' DRA driver exposes slice length per claim ([[GPU Preemption and Time-Slicing]]). Neither adds priorities.

## ***Trade-offs & Open Problems***
---
*Every scheduler trades BE throughput, transparency and engineering cost against LC tail latency. Two things remain unsolved: kernels that cannot be interrupted, and a fair way to compare systems.*

- **Attainment vs throughput.** Holding BE work back is the surest way to protect LC requests, and the surest way to waste the GPU. Report both numbers; a system that shows only one is hiding the other.
- **Transparency vs control.** PTX rewriting and driver patches give the fastest stops but break on closed kernels, new architectures and locked-down clouds. Interception-only designs (Berth, Orion, TGS) deploy anywhere but cannot stop a running kernel faster than the hardware does.
- **Profiles go stale.** Kernel durations depend on batch size, sequence length, co-runner and clock. LithOS updates its models online; Orion's offline Nsight profiles do not adapt.
- **Isolation.** Most systems rely on MPS or a single context, which shares one fault domain: one tenant's crash or out-of-bounds write can take down the others ([[MIG and MPS - Sharing a GPU]], [[GPU Fault Tolerance in Production]]). LithOS lists this limitation explicitly.
- **More than two classes.** Most papers have one LC and one BE tenant. Many LC tenants with different SLOs need tiering (Berth) or deadline scheduling (Prism), and fairness between them is open ([[Fair LLM Serving]], [[Resource Fairness]]).
- **Memory bandwidth and caches.** Partitioning SMs does not partition L2 or HBM bandwidth ([[Green Contexts and SM Partitioning]]). Mosaic models it; most schedulers do not.
- **Comparisons are not apples to apples.** Each paper re-implements baselines on different GPUs, models and SLOs (Berth measured Tally at 24.5% attainment, while Tally's own paper reports 7.2% P99 overhead). A shared benchmark suite does not exist yet ([[Benchmarking GPU Kernels Correctly]]).
- **Uninterruptible kernels are becoming the norm.** Persistent, warp-specialized and megakernel designs ([[Warp Specialization]], [[Megakernels]]) are what make inference fast, and they are the kernels slicing cannot touch. Cooperative yield protocols, like Cluster Launch Control, are the likely way forward.

## ***Resources***
---
*Read XSched for the vocabulary, Orion and Tally for the two classic designs, then Berth for the 2026 counter-argument and its side-by-side numbers.*

- [Serving DNNs like Clockwork](https://www.usenix.org/conference/osdi20/presentation/gujarati): Gujarati et al., OSDI 2020. Predictability from the bottom up.
- [REEF](https://www.usenix.org/conference/osdi22/presentation/han): Han et al., OSDI 2022. Reset-based microsecond preemption.
- [Transparent GPU Sharing in Container Clouds (TGS)](https://www.usenix.org/conference/nsdi23/presentation/wu): Wu et al., NSDI 2023. OS-layer rate control and unified memory.
- [Paella](https://vincen.tl/files/ng23paella.pdf): Ng, Demoulin, Liu, SOSP 2023. Compiler-instrumented, software-defined dispatch.
- [Orion](https://fotstrt.github.io/files/2024-orion.pdf): Strati, Ma, Klimovic, EuroSys 2024. Interference-aware kernel admission.
- [Tally](https://export.arxiv.org/pdf/2410.07381): Zhao, Jayarajan, Pekhimenko, ASPLOS 2025. Slicing and preemption-flag transforms.
- [BLESS](https://jamesthez.github.io/files/bless-eurosys25.pdf): Zhang et al., EuroSys 2025. Kernel squads and per-squad SM splits.
- [XSched](https://www.usenix.org/conference/osdi25/presentation/shen-weihang) ([paper](https://ipads.se.sjtu.edu.cn/zh/publications/osdi25-shen-weihang.pdf), [code](https://gitee.com/openeuler/xsched)): Shen et al., OSDI 2025. Preemption levels for any accelerator.
- [GPreempt](https://www.usenix.org/conference/atc25/presentation/fan): Fan et al., ATC 2025. Timeslice-based yield.
- [LithOS](https://pdl.cmu.edu/PDL-FTP/BigLearning/lithos_sosp25_abs.shtml) ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2025/lithos/)): Coppock et al., SOSP 2025. TPC scheduling, slicing, right-sizing.
- [Hummingbird](https://arxiv.org/html/2601.04071v2): Hu et al., arXiv 2026. Split-kernels and idle-time harvesting.
- [MSched](https://arxiv.org/html/2512.24637v2): Shen et al., arXiv 2026. Proactive memory scheduling for GPU multitasking.
- [Mosaic](https://arxiv.org/pdf/2610.07504): Strati et al., arXiv Oct 2026. Kernel-level interference prediction.
- [Prism](https://www.usenix.org/conference/osdi26/presentation/yu-shan) ([arXiv](https://arxiv.org/html/2505.04021v3)): Yu et al., OSDI 2026. Memory ballooning for multi-LLM serving.
- [Berth](https://arxiv.org/pdf/2611.25091): Khodabandehlou et al., arXiv Nov 2026. Feed control around the existing time-slicer; the broadest side-by-side comparison.

## ***Related Notes***
---
*The hardware mechanisms these schedulers build on, and the serving systems they protect.*

- [[CUDA API Interception and Virtual GPUs]] — How driver-level shims get into the process, and what they miss.
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — The runlists and channels these schedulers rewrite or throttle.
- [[GPU Preemption and Time-Slicing]] — The hardware time-slicer, context-switch costs and the first comparison of software preemption.
- [[MIG and MPS - Sharing a GPU]] — The sharing modes these schedulers sit on top of.
- [[Green Contexts and SM Partitioning]] — Static SM reservation inside one process.
- [[Prefill-Decode Multiplexing on One GPU]] — SM sharing between one model's prefill and decode phases.
- [[GPU-Resident Task Schedulers]] — Scheduling inside one kernel, rather than between tenants.
- [[Streams, Events and Async Execution]] — Stream priorities, which never preempt.
- [[Persistent Kernels and Stream-K]] — Persistent grids and Cluster Launch Control as cooperative yield.
- [[Megakernels]] — Long-running kernels that slicing cannot touch.
- [[Cooperative Groups]] — Co-residency requirements.
- [[Forward Progress and Inter-Block Synchronization]] — Why stopping some blocks can deadlock others.
- [[CUDA Graphs]] — One launch, many kernels, one gate.
- [[PTX and SASS]] — The level at which slicing transforms work.
- [[cuBLAS and cuDNN]] — Closed kernels with no PTX to rewrite.
- [[CUTLASS and CuTe]] — The open substitute Hummingbird uses.
- [[Unified Memory]] — Demand paging, and why it thrashes under oversubscription.
- [[Profiling with Nsight Compute and Nsight Systems]] — How kernel profiles are gathered.
- [[Analytical GPU Performance Models]] — Predicting kernel durations and interference.
- [[GPU Fault Tolerance in Production]] — Shared fault domains under MPS.
- [[Warp Specialization]] — A fast-kernel style that resists slicing.
- [[Benchmarking GPU Kernels Correctly]] — Why cross-paper numbers disagree.
- [[LLM Serving]] — Where multi-tenant GPU sharing matters most.
- [[KV Cache]] and [[PagedAttention]] — The memory that LLM co-serving has to share.
- [[Fair LLM Serving]] — Fairness between tenants at the request level.
- [[Cluster Scheduling]] — Placing jobs on GPUs before these schedulers share them.
- [[CPU Scheduling]] and [[sched_ext and Pluggable Scheduling]] — The OS ideas behind these policies.
- [[Tail Latency and Hedging]] — Why P99, not the mean, is the target.
- [[Virtual Memory and Paging]] — The ideas behind memory ballooning and working-set migration.
- [[Resource Fairness]] — Sharing one resource among many owners.
