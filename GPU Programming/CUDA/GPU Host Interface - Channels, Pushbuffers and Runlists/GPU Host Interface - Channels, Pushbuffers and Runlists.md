---
tags:
  - gpu-programming
  - cuda
  - host-interface
  - command-submission
  - streams
  - scheduling
  - drivers
status: complete
sources:
  - https://www.cs.unc.edu/~jbakita/rtas24.pdf
  - https://www.cs.unc.edu/~jbakita/rtas24-ae
  - https://www.cs.unc.edu/~jbakita/ecrts25.pdf
  - https://www.cs.unc.edu/~jbakita/rtas25wip.pdf
  - https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource
  - https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource
  - https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource
  - https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt
  - https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html
  - https://docs.mesa3d.org/drivers/nvk/hardware_docs.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html
  - https://docs.nvidia.com/cuda/archive/13.1.1/cuda-programming-guide/05-appendices/environment-variables.html
  - https://docs.nvidia.com/deploy/mps/latest/architecture.html
  - https://docs.nvidia.com/deploy/mps/latest/appendix-environment-variables.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html
  - https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254
  - https://forums.developer.nvidia.com/t/kernel-launches-blocking-when-1024-kernels-in-a-queue/33866
  - https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules
  - https://download.nvidia.com/XFree86/Linux-x86_64/595.84/README/kernel_open.html
  - https://download.nvidia.com/XFree86/FreeBSD-x86_64/580.82.07/README/gsp.html
  - https://www.phoronix.com/news/Nova-Driver-LPC-2026
  - https://docs.kernel.org/gpu/amdgpu/userq.html
  - https://old.hotchips.org/wp-content/uploads/hc_archives/hc25/HC25.0T1-Hetero-epub/HC25.25.130-Queuing-bratt-HSA%20Queuing%20HotChips2013_Final.pdf
  - https://learn.microsoft.com/windows-hardware/drivers/display/user-mode-work-submission
  - https://arxiv.org/pdf/2611.25091
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#A Stream Is a Promise, Not a Queue|A Stream Is a Promise, Not a Queue]]
    - [[#Why a Systems Programmer Should Care|Why a Systems Programmer Should Care]]
- [[#Foundations|Foundations]]
    - [[#The Vocabulary|The Vocabulary]]
    - [[#The Object Hierarchy|The Object Hierarchy]]
    - [[#Engines and Runlists|Engines and Runlists]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Submitting Work in Four Writes|Submitting Work in Four Writes]]
    - [[#The GPFIFO Entry|The GPFIFO Entry]]
    - [[#Inside a Pushbuffer Segment|Inside a Pushbuffer Segment]]
    - [[#How a Kernel Launch Becomes Methods|How a Kernel Launch Becomes Methods]]
    - [[#The Runlist Scheduler|The Runlist Scheduler]]
    - [[#Worked Example - Where 1024 µs Comes From|Worked Example: Where 1024 µs Comes From]]
    - [[#From Streams to Channels|From Streams to Channels]]
    - [[#What Limits Concurrent Streams|What Limits Concurrent Streams]]
    - [[#MPS and Subcontexts|MPS and Subcontexts]]
    - [[#Looking Inside with nvdebug|Looking Inside with nvdebug]]
    - [[#AMD and Windows - The Same Idea|AMD and Windows: The Same Idea]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Between `cudaLaunchKernel` and an SM running your code sits NVIDIA's "Host Interface": a hardware front end that pulls command buffers out of memory and feeds them to the GPU's engines. Knowing its pieces (channels, pushbuffers, GPFIFOs, doorbells, time-slice groups and runlists) explains false dependencies between streams, why two processes never overlap without MPS, and why launches sometimes block.*

- **A channel is a hardware command queue.** User space writes commands (*methods*) into a **pushbuffer** in memory, appends a pointer to them in a ring called the **GPFIFO**, updates `GP_PUT`, and rings a **doorbell** register. No system call is involved ([Bakita and Anderson, RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf); [dev_usermode](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource)).
- **Streams are software; channels are hardware.** CUDA maps your [[Streams, Events and Async Execution|streams]] onto a small pool of channels per context, 8 by default and at most 32 (`CUDA_DEVICE_MAX_CONNECTIONS`). More active streams than channels means some streams share a queue and can serialize ("false dependencies") ([CUDA 13.4 Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)).
- **A context's channels form a Time-Slice Group (TSG); TSGs live on runlists.** Each engine (compute, each copy engine) is bound to one runlist, and the hardware round-robins TSGs on it with a timeslice of about 1 to 2 ms. Only one TSG runs per engine at a time, which is the hardware reason different processes' kernels never overlap without MPS ([[GPU Preemption and Time-Slicing]]).
- **The PBDMA does the fetching.** Pushbuffer DMA units read GPFIFO entries and pushbuffer segments, execute Host's own methods (semaphores, waits) and forward the rest to the engine bound to each subchannel ([dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt)).
- **Where it is now (Dec 2026):** NVIDIA documents the formats only for Volta in open-gpu-doc. The open kernel modules are the default since R560 and required on Blackwell, while GPU management on Turing and later is offloaded to closed GSP firmware; the Rust **Nova** driver boots GSP from Turing to Blackwell but is not ready for users ([Phoronix, Oct 2026](https://www.phoronix.com/news/Nova-Driver-LPC-2026)). Most of what is known about the scheduler comes from reverse engineering with **nvdebug**.

## ***The Problem***
---
*CUDA hands you streams, priorities and launch calls, and promises that work in different streams "may" overlap. Whether it does depends on hardware queues you cannot see from the API. This section explains the gap.*

### A Stream Is a Promise, Not a Queue

A [[Streams, Events and Async Execution|CUDA stream]] is an ordering rule: operations in one stream run in issue order, operations in different streams may overlap. The CUDA API says nothing about *how* the GPU receives the work. Underneath, the driver has to turn every launch and copy into bytes in memory that a hardware unit fetches and executes, and that hardware has a fixed number of queues, a fixed number of engines, and a scheduler with its own rules.

When those rules and your mental model disagree you get surprises:

| What you see | Hardware cause (explained below) |
|---|---|
| Nine independent streams, but the ninth waits for the first | Only 8 channels per context by default; two streams share one queue |
| Kernels from two processes never overlap, even with free SMs | One TSG per engine at a time; each process is its own TSG |
| `cudaLaunchKernel` suddenly takes milliseconds | The launch queue (command buffer) is full, so the CPU waits |
| Copies slow down when another app uploads textures | Logical copy engines share a physical copy engine |
| A latency-critical kernel waits ~1 to 2 ms behind another process | Round-robin timeslices on the compute runlist |

### Why a Systems Programmer Should Care

The host interface is the GPU's equivalent of a NIC's or an NVMe drive's submission queues ([[Kernel Bypass Networking]], [[NVMe and User-Space Storage]], [[io_uring]]): memory-mapped rings, a doorbell write, and a device that pulls work by DMA. It decides:

- **Launch overhead.** Because submission is a few memory writes plus a doorbell, it needs no system call; the rest of the cost is in the CUDA driver building commands ([[CUDA Graphs]] exist to cut that; [[Kernel Launch Internals and Launch Overhead]] breaks the cost down).
- **Concurrency.** Streams can only overlap if their work sits in different channels and the scheduler is looking at them.
- **Isolation and sharing.** Time-slicing, MPS and [[MIG and MPS - Sharing a GPU|MIG]] are all statements about channels, TSGs and runlists.
- **Real-time behaviour.** Every published real-time GPU scheduler either edits the runlist or works around it ([[Software GPU Schedulers for Multi-Tenant Inference]]).

## ***Foundations***
---
*Six nouns cover almost everything: method, pushbuffer, GPFIFO, channel, TSG, runlist. Learn how they nest and which hardware unit reads each one.*

### The Vocabulary

| Term | What it is | Size facts (Volta GV100 manuals) |
|---|---|---|
| **Method** | One command: an address in an engine's *class* (its command set) plus a 32-bit data word. "Launch this kernel", "release this semaphore" | Pushbuffer entries are 4 bytes (`NV_FIFO_PB_ENTRY_SIZE 4`) |
| **Pushbuffer (PB) segment** | "A contiguous block of memory" holding method headers and data | Up to 2²¹−1 entries per segment (the GP entry's 21-bit length) |
| **GPFIFO** | A ring of GP entries, each pointing at one PB segment. `GP_PUT` is where software writes next; `GP_GET` is the next entry the GPU will process | 8 bytes per GP entry |
| **USERD** | Per-channel control block in memory holding `GP_PUT` (written by software) and `GP_GET` (written back by the GPU) | 512 bytes per channel |
| **Channel** | A pushbuffer and GPFIFO "encapsulated with bookkeeping information": the hardware command queue | Up to 4096 channels (`NV_PFIFO_CFG1_NUM_CHANNELS_INIT`) |
| **Instance block / RAMFC** | Per-channel state in memory: page-table pointer plus the Host state (RAMFC) saved when the channel is switched out | One 4 KB page; RAMFC is 512 bytes |
| **TSG** (Time-Slice Group) | "All a task's channels are encapsulated with context information": one CUDA context's channels, scheduled as a unit | A header entry plus one entry per channel on the runlist |
| **Runlist** | The list of TSGs (and their channels) the hardware may schedule on one or more engines | 16-byte entries, 4 KB-aligned base |
| **PBDMA** | Pushbuffer DMA unit: fetches GP entries and PB data, decodes methods | 14 PBDMA register blocks on GV100 |
| **Doorbell** | A register user space writes to say "channel N has new work" | `NV_USERMODE_NOTIFY_CHANNEL_PENDING`, in a 64 KB user-mappable window |

Sources: [dev_ram](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource), [dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt), [dev_fifo](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource), [dev_usermode](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource), quoted definitions from [RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf). The PBDMA count is inferred from the per-PBDMA register array size (14) in the GV100 header; NVIDIA does not state it in prose. Newer GPUs change many of these numbers, and NVIDIA has not published their host manuals.

A **subchannel** (a 3-bit field in every method header) says which engine class a method goes to; "subchannels are associated with engines according to a fixed mapping" and subchannels 5 to 7 are software subchannels that trap to the driver ([dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt)). Host's own methods (class `*6F`, e.g. semaphores) can be sent on any subchannel ([NVK hardware docs](https://docs.mesa3d.org/drivers/nvk/hardware_docs.html)).

### The Object Hierarchy

```mermaid
flowchart TB
  subgraph APP["Process A (one CUDA context)"]
    s1["stream 1"] & s2["stream 2"] & s3["stream 3 ... N"]
  end
  subgraph TSG["TSG for context A"]
    c0["channel 0<br/>GPFIFO + pushbuffer + USERD"]
    c1["channel 1"]
    c7["... channel 7 (default 8)"]
  end
  s1 --> c0
  s2 --> c1
  s3 -.->|"more streams than channels:<br/>streams share a channel"| c7
  TSG --> RL["Compute runlist<br/>(TSG A, TSG B, ... round-robin)"]
  RL --> HOST["Host scheduler picks one TSG,<br/>scans its channels for pending work"]
  HOST --> PB["PBDMA fetches GP entries<br/>and pushbuffer segments"]
  PB --> ENG["Compute engine<br/>(work distributor to SMs)"]
  PB -->|"Host methods:<br/>semaphores, waits"| PB
```

The arrows from streams to channels are chosen by the CUDA driver, not by you, and the assignment is not first-come first-served (see [[#From Streams to Channels|From Streams to Channels]]).

### Engines and Runlists

An **engine** is a unit that executes methods: graphics/compute, each copy engine, video decoders and so on. Bakita and Anderson stated the binding rules they observed on nine GPUs from Pascal to Ada ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf), Sec. V):

- "To be scheduled, channels must be part of a runlist."
- "A runlist may have up to one task active per associated engine."
- A runlist may be bound to more than one engine, but "each engine is bound to only one runlist".
- On a GTX 1060, compute and graphics share runlist 0 and copy engines sit on runlists 5 and 6, so copies and kernels are scheduled independently. On a Jetson TX2, compute and copy share one runlist, so copies are *time-sliced* against compute. An RTX 6000 Ada exposes runlists 0 to 16.
- Copy engines are virtualized: logical copy engines (LCEs) map onto physical ones (PCEs), and the graphics copy engines (GRCEs) can share a PCE. On an RTX 6000 Ada, GPU-to-CPU copies slowed about 2x during an OpenGL texture upload for that reason.

## ***How We Got Here***
---
*The design went from the CPU poking registers, to the CPU pointing the GPU at a command buffer, to a ring of buffer pointers that user space fills itself. Each step removed the kernel and the CPU from the hot path a bit more.*

```mermaid
timeline
    title From PIO to user-mode doorbells
    1990s : NV1 PFIFO, PIO only : NV3 DMA needs the kernel per batch : NV4 DMA pusher
    2006 : G80 IB mode (indirect buffer, later GPFIFO)
    2010 : Fermi rearchitects PFIFO, channel control moves to VRAM
    2012 : Kepler GK110 Hyper-Q, 32 hardware queues
    2016 : Pascal compute preemption
    2017 : Volta user-mode doorbell, subcontexts, MPS clients submit directly
    2022 : Open GPU kernel modules (R515)
    2024 : Open modules default (R560) : Bakita and Anderson map runlists (RTAS)
    2025 : CUDA 13.1 green-context work queues
    2026 : Nova boots GSP Turing to Blackwell
```

| Step | What changed | Problem it answered | Source |
|---|---|---|---|
| NV1 to NV3 | PFIFO fronts the 2D/3D engine; commands are poked into MMIO (PIO). NV3 adds "a hacky DMA mode that requires kernel assistance for every submitted batch" | CPU writing every command | [envytools](https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html) |
| NV4 | The DMA pusher: the GPU fetches commands from a buffer, "controllable directly through the channel control area" | Kernel involvement per batch | [envytools](https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html) |
| G80 (2006) | IB mode: instead of one stream of commands, a ring of pointers to command segments (the GPFIFO model) | Reusing command buffers without copying them; mixing segments | [envytools](https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html) |
| GF100 Fermi (2010) | PFIFO "rearchitectured", up to 3 channels executing simultaneously, channel control area in VRAM | More concurrency | [envytools](https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html) |
| GK110 Kepler (2012) | Hyper-Q: streams map to separate hardware queues, up to 32 | False dependencies through one queue | [[Streams, Events and Async Execution]] |
| Pascal (2016) | Instruction-level compute preemption makes time-slicing between TSGs practical for compute | Long kernels hogging the GPU | [[GPU Preemption and Time-Slicing]] |
| Volta (2017) | A 64 KB `USERMODE` register window with a doorbell user space may write; per-channel *subcontexts* (VEIDs); MPS clients "submit work directly to the GPU without passing through the MPS server" | Kernel-free submission for every client; MPS overhead | [dev_usermode](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource), [MPS](https://docs.nvidia.com/deploy/mps/latest/architecture.html) |
| Turing onward | The GPU System Processor (GSP) runs firmware that takes over "GPU initialization and management tasks"; on by default for Turing and later | CPU-side driver latency and code size | [GSP README](https://download.nvidia.com/XFree86/FreeBSD-x86_64/580.82.07/README/gsp.html) |
| May 2022 / Jul 2024 | Open kernel modules (R515), then the default (R560); Blackwell is supported only by them | Opaque kernel driver | [NVIDIA blog](https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules) |
| 2024 to 2025 | Bakita and Anderson publish nvdebug and the first public rules for runlists, channels and copy engines, then MPS internals | Nobody could reason about GPU timing | [RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf), [ECRTS 2025](https://www.cs.unc.edu/~jbakita/ecrts25.pdf) |

## ***How It Works***
---
*Follow one launch from user space to the engine: the four writes that submit it, the formats the PBDMA reads, and the scheduler that decides when that channel gets a turn. Then see how CUDA's streams land on channels and what caps concurrency.*

### Submitting Work in Four Writes

NVIDIA's Volta manual lists the user-mode submission steps ([dev_usermode](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource)):

1. Write methods to the pushbuffer space.
2. Construct a new GP entry pointing to that pushbuffer space.
3. "Update GP_PUT in USERD to indicate the new gp_fifo entry is ready."
4. "Write the channel's handle to NV_USERMODE_NOTIFY_CHANNEL_PENDING_ID."

```mermaid
sequenceDiagram
    participant U as CUDA driver (user space)
    participant M as Memory (pushbuffer, GPFIFO, USERD)
    participant D as Doorbell register
    participant H as Host scheduler
    participant P as PBDMA
    participant E as Compute engine
    U->>M: 1. write methods into pushbuffer
    U->>M: 2. write GP entry (address, length)
    U->>M: 3. advance GP_PUT in USERD
    U->>D: 4. write channel ID
    D->>H: mark channel PENDING
    H->>H: wait for this channel's TSG turn on the runlist
    H->>P: load channel
    P->>M: read GP_PUT, fetch GP entries and PB segment
    P->>E: forward engine methods (e.g. launch)
    P->>M: write back GP_GET (periodically)
```

Two details matter for correctness:

- **Order.** The doorbell carries no data. "Once the channel is scheduled, the PBDMA reads GP_PUT from USERD" to see whether work exists, so step 3 must be visible to the GPU before step 4. This is the same write-then-doorbell ordering every DMA driver needs (`writel()` vs `writel_relaxed()` in [[Device Drivers and the Driver Model]]).
- **Spurious doorbells are harmless.** If `GP_PUT` equals `GP_GET`, Host schedules the channel, finds no new work and moves on; writing a nonexistent channel ID is ignored.

Progress flows back through `GP_GET` in USERD, but the GPU only writes USERD back "at regular intervals" (`NV_PFIFO_USERD_WRITEBACK`, default timer value labelled 100 µs) ([dev_ram](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource), [dev_fifo](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource)). `GP_GET` also only says a segment was *fetched*, not that the engine finished it. That is why completion is tracked with semaphore methods that write a value to memory when work is done, which is what [[Streams, Events and Async Execution|events]] and stream waits are built on.

Why no system call? "As channel pushbuffers are mapped into user-writable memory, command enqueueing does not require a syscall" ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)). The kernel driver is only needed to create channels, map memory and edit runlists.

### The GPFIFO Entry

Each GP entry is 8 bytes: two 32-bit words ([dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt)).

```mermaid
packet-beta
  0-0: "FETCH"
  1-1: "rsvd"
  2-31: "GET: segment address bits 31:2 (dword-aligned)"
  32-39: "GET_HI: address high bits"
  40-40: "rsvd"
  41-41: "LEVEL"
  42-62: "LENGTH: PB entries in segment (0 = control entry)"
  63-63: "SYNC"
```

- **GET / GET_HI:** where the segment starts. Together they form a "38-bit dword-address (which would make a 40-bit byte-address)": byte address = `(GET_HI << 32) + (GET << 2)`.
- **LENGTH:** how many 4-byte pushbuffer entries to fetch. Zero turns the entry into a *control entry* whose low byte is an opcode (NOP, ILLEGAL, CRC checks) and which fetches nothing.
- **SYNC:** "If this field is SYNC_WAIT, then Host waits until the preceding" segment is processed before fetching this one.
- **LEVEL:** "If this field is LEVEL_SUBROUTINE, then progress through this PB segment is not reported"; MAIN segments do report progress.
- **FETCH:** CONDITIONAL fetches the segment only when the PBDMA's subdevice status is ACTIVE; UNCONDITIONAL always fetches.

How big can one segment be? The length field is bits 30:10 of the second word, 21 bits wide:

$$
\text{max segment} = (2^{21}-1)\ \text{entries} \times 4\ \text{B} \approx 8.0\ \text{MiB}
$$

In plain English: one GPFIFO slot can point at roughly 8 MiB of commands, far more than any launch needs, so the ring's slot count, not segment size, is what bounds how far ahead the CPU can queue.

### Inside a Pushbuffer Segment

A segment is a sequence of 32-bit method headers, each followed by data words. The header's top 3 bits (31:29) give its type, bits 18:16 the subchannel, bits 13:2 the method address, and a count field the number of data words ([dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt); [NVK hardware docs](https://docs.mesa3d.org/drivers/nvk/hardware_docs.html)):

| Header type | Meaning | Typical use |
|---|---|---|
| **INC** (incrementing) | Data words go to consecutive method addresses | Setting a block of registers |
| **NON_INC** | Every data word goes to the same method | Streaming data into one port, e.g. inline uploads |
| **INC_ONCE** | First word to the method, the rest to the next one | Address-then-data pairs |
| **IMMD** (immediate) | The data is in the header's count field; no extra word | Small constants, flags |

The PBDMA decides "whether methods are to be executed by Host or by an engine". Host executes its own methods (semaphore acquire and release, wait-for-idle) and sends the rest to the engine bound to the subchannel. Host does not wait for an engine to finish a segment unless told to; a driver inserts a wait-for-idle or a semaphore release with `RELEASE_WFI` when it needs that ([dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt)). Switching subchannels between engines (e.g. from 3D to compute) "fully idle[s] the channel before issuing commands to the next engine" according to NVK's reverse engineering, so drivers avoid mixing engines in one channel ([NVK hardware docs](https://docs.mesa3d.org/drivers/nvk/hardware_docs.html)).

Semaphore acquires are how cross-stream dependencies are enforced in hardware: a channel can stall on `SEM_EXECUTE` with ACQUIRE or ACQ_STRICT_GEQ until another channel's release writes a large enough value. A `cudaStreamWaitEvent` is, in spirit, an acquire in one channel waiting on a release in another; NVIDIA does not document the exact methods CUDA emits.

### How a Kernel Launch Becomes Methods

For a compute launch the driver does not pack the grid into the pushbuffer directly. It writes a descriptor to memory, which Bakita and Anderson call the **TMD** (task metadata descriptor; open-source code calls it the QMD), and pushes methods to the compute class that point the engine at it. The TMD holds the grid and block shape, shared-memory size, entry point and "a field that specifies which TPCs the hardware may run the kernel on" ([ECRTS 2025](https://www.cs.unc.edu/~jbakita/ecrts25.pdf)). Editing that field just before upload is how libsmctrl partitions SMs without driver changes, the same lever [[Green Contexts and SM Partitioning|green contexts]] now expose officially. [[Kernel Launch Internals and Launch Overhead]] walks one launch through the descriptor's fields and the constant bank that holds its arguments.

```c
// What submission looks like from user space, simplified.
// Field names follow NVIDIA's Volta manuals; this is not CUDA's actual code.
uint32_t *pb = pushbuf_alloc(&ch, n_words);        // 1. reserve pushbuffer space
emit_launch_methods(pb, tmd_gpu_addr);             //    methods: "launch the TMD at this address"
emit_semaphore_release(pb, fence_addr, ++seq);     //    then: write seq to memory when done

uint64_t gp = make_gp_entry(gpu_addr(pb), n_words);// 2. 8-byte GP entry: address + length
ch.gpfifo[ch.put % ch.gp_entries] = gp;
ch.put++;

wmb();                                             // make the GP entry visible first
ch.userd->gp_put = ch.put % ch.gp_entries;         // 3. publish the new GP_PUT
wmb();                                             // GP_PUT must land before the doorbell
*doorbell = ch.channel_id;                         // 4. ring: "this channel has work"
```

Line by line:
- `pushbuf_alloc` takes space in this channel's pushbuffer, which is ordinary GPU-visible memory mapped into the process.
- `emit_launch_methods` writes method headers and data that tell the compute engine where the TMD is; `emit_semaphore_release` appends a Host method that writes a sequence number to `fence_addr` after the work, which is how the CPU or another channel later learns the kernel finished.
- `make_gp_entry` packs the segment's address and length into the two words shown above, and the entry goes at the current put index in the ring.
- The two barriers enforce the order the manual requires: entry, then `GP_PUT`, then doorbell.
- The doorbell write is the only MMIO access; everything else is plain memory.

If the GPFIFO ring or the pushbuffer is full, the driver has to wait for `GP_GET` to advance. That is the "launch queue full" behaviour users see: Robert Crovella (NVIDIA) said the launch queue "behaves the way you describe when it gets full", that it is "not adjustable" and that "there are no specifics published about it"; users have reported limits "on the order of 1K launches" and as low as about 100 items depending on the mix ([NVIDIA forums, Mar 2023](https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254); [2014 thread](https://forums.developer.nvidia.com/t/kernel-launches-blocking-when-1024-kernels-in-a-queue/33866)). Since then CUDA has added `CUDA_SCALE_LAUNCH_QUEUES`, which scales "the size of the queues available for launching work (command buffer)" by 0.25x, 0.5x, 2x or 4x (documented in the CUDA 13.1.1 guide and later) ([CUDA 13.1.1 env vars](https://docs.nvidia.com/cuda/archive/13.1.1/cuda-programming-guide/05-appendices/environment-variables.html)).

### The Runlist Scheduler

The scheduler, "also known as the 'Host Interface'", works in two levels ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf), Sec. IV):

1. "The GPU globally round-robin timeslices across tasks' TSGs" on each runlist.
2. Within the active TSG, channels are cyclically scanned for pending pushbuffers, and a PBDMA pulls the commands.

```mermaid
stateDiagram-v2
    [*] --> PickTSG
    PickTSG --> ScanChannels: next TSG on runlist
    ScanChannels --> Run: a channel is PENDING
    ScanChannels --> PickTSG: no channel has work
    Run --> Run: PBDMA feeds engine
    Run --> Preempt: timeslice expired and another TSG has work
    Run --> ScanChannels: channel drained
    Preempt --> PickTSG: save context, switch
    note right of PickTSG
        Runlist resubmitted by driver:
        current timeslice expires,
        new list fetched
    end note
```

The runlist itself is a table in memory written by the driver: a **TSG header entry** ("a collection of channels all of which share the same context") followed by `TSG_LENGTH` channel entries, each 16 bytes, pointing at the channel's instance block ([dev_ram](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource)). The driver points a register at it (`NV_PFIFO_RUNLIST_BASE`, then `NV_PFIFO_RUNLIST` with a 16-bit length and a runlist ID on Volta), and "submission of a new runlist causes Host to expire the timeslice of all work scheduled by the previous runlist" ([dev_fifo](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource)). Separate preempt registers can preempt one channel, one TSG or whole runlists.

Practical consequences:

- **No priority between processes.** Round-robin is the policy; priority systems such as GCAPS patch the driver to rewrite runlists, and pay hundreds of microseconds per update ([[GPU Preemption and Time-Slicing]]).
- **The driver resets the scheduler.** Bakita and Anderson found the driver writes TSGs in creation order and "always resets the built-in scheduler to the first entry of the runlist after a GPU task is created or destroyed" ([on-GPU scheduling WIP, 2025](https://www.cs.unc.edu/~jbakita/rtas25wip.pdf)).
- **Context creation interferes.** Initialising a CUDA context caused about 100 ms of compute-engine interference in their tests ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)).

### Worked Example - Where 1024 µs Comes From

Each TSG header carries its own timeslice ([dev_ram](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource)):

$$
t_{\text{slice}} = \left(\text{TSG\_TIMESLICE\_TIMEOUT} \ll \text{TSG\_TIMESLICE\_SCALE}\right) \times 1024\ \text{ns}
$$

In plain English: a small integer, shifted left by a scale factor (that is, multiplied by $2^{\text{scale}}$), counts units of 1024 ns, so one unit is 1.024 µs.

- **1024 µs is 1000 units.** Timeout 125, scale 3: $125 \times 2^3 \times 1024\ \text{ns} = 1000 \times 1.024\ \mu\text{s} = 1{,}024\ \mu\text{s}$, the slice Bakita and Anderson measured on Jetson TX2 compute channels ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)).
- **2,048 µs is 2000 units.** Timeout 250, scale 3, or 125 with scale 4, gives the 2,048 µs default compute slice the Berth authors report for the driver's `NVA06C_CTRL_CMD_SET_TIMESLICE` control ([Berth, Nov 2026](https://arxiv.org/pdf/2611.25091)).
- **A power of two is not 1 ms.** Timeout 128, scale 3 would give $1024 \times 1.024\ \mu\text{s} \approx 1{,}049\ \mu\text{s}$, close to the 1049 µs measured for copy-exclusive channels on the TX2 (same source). The measured values fit the formula, but which field values the driver writes is not documented.

So a latency-critical kernel in process B, arriving just after process A's TSG got the engine, can wait about 2 ms plus the switch cost before it runs. That is the number every multi-tenant scheduler in [[Software GPU Schedulers for Multi-Tenant Inference]] is fighting. (The encoding is from the Volta manual; that newer GPUs keep the same units is an assumption that fits the measurements but is not documented.)

### From Streams to Channels

The CUDA driver owns the stream-to-channel mapping. What is known:

- **Default pool:** "By default, through at least CUDA 12.2 on x86_64, only eight channels are created per-context for compute", and as few as two per context on Jetson boards ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)). The CUDA 13.4 guide documents `CUDA_DEVICE_MAX_CONNECTIONS` as "1 to 32 connections, default is 8 (assumes no MPS)", setting both compute and copy connections ([CUDA 13.4 Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)).
- **Copy queues separately:** on compute capability 8.0 and above, `CUDA_DEVICE_MAX_COPY_CONNECTIONS` (also 1 to 32, default 8) sets the copy work queues and overrides the general variable (same source).
- **Not FIFO:** "Streams waiting for channels are not assigned channels in FIFO order"; stream 10 got a channel before stream 9 in one test. And a channel "is not guaranteed free until the last kernel in the active stream is fully dispatched" ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf), Corollaries 1 and 2).
- **The false dependency, measured:** with 8 channels and 9 streams of 4 kernels each on a GTX 1060, stream 9 waited until stream 1 had dispatched everything (about 0.7 s in); with 9 channels all streams ran concurrently (same source, Fig. 5).

```cpp
// Reproduce a false dependency: 9 streams, 8 default channels.
// Run once as-is, then with CUDA_DEVICE_MAX_CONNECTIONS=16, and compare in Nsight Systems.
__global__ void spin(long long cycles) {
    long long t0 = clock64();
    while (clock64() - t0 < cycles) { }
}

int main() {
    const int N = 9;
    cudaStream_t s[N];
    for (int i = 0; i < N; ++i) cudaStreamCreateWithFlags(&s[i], cudaStreamNonBlocking);
    for (int k = 0; k < 4; ++k)                 // 4 kernels per stream
        for (int i = 0; i < N; ++i)
            spin<<<1, 32, 0, s[i]>>>(100000000LL);  // tiny grid: SMs are never the limit
    cudaDeviceSynchronize();
}
```

- `spin` busy-waits for a fixed number of clock cycles, so each kernel takes a known time and uses one block.
- Nine non-blocking streams are created; non-blocking avoids implicit syncs with the legacy default stream.
- The loops issue four kernels to each stream, breadth-first, so every stream always has work queued.
- With one block per kernel, the GPU has room for all nine at once; if the timeline in [[Profiling with Nsight Compute and Nsight Systems|Nsight Systems]] shows one stream lagging, the cause is a shared channel, not SMs.

### What Limits Concurrent Streams

| Limit | Where it lives | Default and range | What happens past it |
|---|---|---|---|
| Compute channels per context | CUDA driver, `CUDA_DEVICE_MAX_CONNECTIONS` | 8, range 1 to 32 | Streams share channels, false dependencies |
| Copy channels per context (CC 8.0+) | `CUDA_DEVICE_MAX_COPY_CONNECTIONS` | 8, range 1 to 32 | Copies in different streams can serialize |
| Channels per MPS client (Volta+) | MPS, same variable | 2 | Blocking between a client's streams |
| Total channels | Host hardware | 4096 on GV100 | Hard cap across all contexts |
| Launch queue depth | Pushbuffer and GPFIFO size, `CUDA_SCALE_LAUNCH_QUEUES` | Undocumented, roughly 100 to 1K launches reported | CPU blocks in the launch call |
| Active TSGs per engine | Runlist rules | 1 | Other contexts wait for a timeslice |
| Separate queues in green contexts | `wqConcurrencyLimit`, balanced sharing scope (CUDA 13.1+) | Hint only | Contexts may still share a queue |

Sources: [CUDA 13.4 env vars](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html), [MPS env vars](https://docs.nvidia.com/deploy/mps/latest/appendix-environment-variables.html), [dev_fifo](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource), [[Green Contexts and SM Partitioning]].

Rule of thumb from NVIDIA's guide: the queue count should be "greater than or equal to the number of active CUDA streams per context". More channels are not free: each costs memory, the Host scans more channels per TSG, and under MPS they come out of a shared pool.

### MPS and Subcontexts

Without MPS each process is its own context and its own TSG, so the compute runlist time-slices them. MPS changes the picture in hardware ([ECRTS 2025](https://www.cs.unc.edu/~jbakita/ecrts25.pdf); [MPS architecture](https://docs.nvidia.com/deploy/mps/latest/architecture.html)):

- With MPS on, "the runlist only contains two TSGs" in Bakita and Anderson's example: one for a non-MPS task and one for the MPS server. All clients' channels sit inside the server's TSG, so they are never time-sliced against each other.
- Each client still has its own address space through **subcontexts**: every channel points at a table of page tables, and its index is the subcontext ID, "also 'Virtual Engine ID' (VEID) in some sources". Only the kernel driver can change it.
- Clients write their own channels directly, so MPS "adds no overhead to the kernel-launch path".
- The catch: "Each MPS client only has access to two channels by default, whereas each non-MPS task has access to eight", and on Volta a client "exclusively owns the connections set aside for the client in the shared pool", so raising it "may reduce the number of available clients" ([MPS env vars](https://docs.nvidia.com/deploy/mps/latest/appendix-environment-variables.html)). See [[MIG and MPS - Sharing a GPU]].

### Looking Inside with nvdebug

nvdebug is "a loadable Linux kernel module" that "interacts directly with the GPU via memory-mapped I/O operations", bypassing the NVIDIA driver ([RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf)). It is hosted on UNC's git server, not GitHub ([artifact page](https://www.cs.unc.edu/~jbakita/rtas24-ae)).

```bash
# After loading nvdebug and starting a CUDA program:
cat /proc/gpu0/device_info   # engines and which runlist each is bound to
cat /proc/gpu0/runlist0      # compute/graphics runlist: TSGs and their channels
cat /proc/gpu0/pce_map       # which physical copy engines exist (Pascal+)
echo 5 > /proc/gpu0/disable_channel   # stop scheduling channel 5 (experiments only)
```

- `device_info` lists engines and their runlist IDs, which is how you learn whether copies share a runlist with compute.
- `runlist0` prints each TSG's timeslice scale, timeout and length, then each channel's enabled, busy and faulted bits.
- `pce_map`, `lce_for_pceY` and `shared_lce_for_grceY` expose the copy-engine virtualization.
- `disable_channel` and `enable_channel` take a channel ID; they change scheduling and can hang work.

Support is uneven: the RTAS 2024 artifact's runlist reader works on Kepler to Volta, with Turing to Hopper "coming soon", and the ECRTS 2025 work extended nvdebug "on Ada (2022) and older GPUs" ([artifact page](https://www.cs.unc.edu/~jbakita/rtas24-ae), [ECRTS 2025](https://www.cs.unc.edu/~jbakita/ecrts25.pdf)). Nothing public reads Blackwell runlists. It needs root and a kernel module, so it is a research tool, not something for production nodes.

### AMD and Windows - The Same Idea

The design is not NVIDIA-specific; everyone converged on user-mode rings plus doorbells:

| | NVIDIA | AMD (ROCm / amdgpu) | Windows WDDM |
|---|---|---|---|
| Queue | Channel: GPFIFO of pointers to pushbuffer segments | User queue: ring of AQL packets (HSA), or a graphics ring | Hardware queue with ring buffer |
| Packet | Method headers plus data; launch via TMD | AQL dispatch packet laid out as 64 bytes | Driver-defined |
| Doorbell | `NOTIFY_CHANNEL_PENDING` with channel ID | Doorbell page in an MMIO BAR mapped to a queue | Global or dedicated doorbells, virtualized when short |
| Scheduler | Host runlists of TSGs, GSP firmware | MES firmware maps queues to hardware slots, "based on priority and time quanta" | GPU's hardware scheduler |
| Status | Shipping since Volta (2017) | KFD compute queues for years; graphics user queues documented in recent kernels | "Still under development" as of WDDM 3.2 |

Sources: [HSA queueing, Hot Chips 2013](https://old.hotchips.org/wp-content/uploads/hc_archives/hc25/HC25.0T1-Hetero-epub/HC25.25.130-Queuing-bratt-HSA%20Queuing%20HotChips2013_Final.pdf), [amdgpu user mode queues](https://docs.kernel.org/gpu/amdgpu/userq.html), [Microsoft](https://learn.microsoft.com/windows-hardware/drivers/display/user-mode-work-submission).

AMD's kernel docs name the problem NVIDIA hides: when queues outnumber hardware slots, "if the doorbell is rung when the queue is not mapped, the engine firmware may miss the request", so the driver has to poll write-pointer shadows or use an aggregated doorbell ([amdgpu userq](https://docs.kernel.org/gpu/amdgpu/userq.html)). NVIDIA's equivalent is the runlist: an unscheduled channel's PENDING bit waits until its TSG comes around. A difference that matters for sharing: AMD's firmware schedules *queues*, which may belong to one process, while NVIDIA's runlist schedules whole contexts ([[ROCm and HIP]], [[GPU Preemption and Time-Slicing]]).

## ***Where It Is Now***
---
*As of December 2026 the mechanism is stable and still mostly undocumented above Volta. Change is happening in the knobs CUDA exposes, in who runs the scheduler code (firmware and open drivers), and in research that reads or rewrites runlists.*

- **CUDA knobs (CUDA 13.x, 2025 to 2026).** `CUDA_DEVICE_MAX_CONNECTIONS` (1 to 32, default 8), `CUDA_DEVICE_MAX_COPY_CONNECTIONS` for CC 8.0+, and `CUDA_SCALE_LAUNCH_QUEUES` for the command buffer are documented in the CUDA 13.4 guide (updated Sep 2026) ([env vars](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)). CUDA 13.1 added a work-queue resource for green contexts, the first API that lets you ask for *separate* hardware queues per partition ([[Green Contexts and SM Partitioning]]).
- **MPS.** Clients still default to 2 connections each on Volta and later ([MPS env vars](https://docs.nvidia.com/deploy/mps/latest/appendix-environment-variables.html)). CUDA 13.5 (Nov 2026) added weighted time-slicing between MPS servers ([[GPU Preemption and Time-Slicing]]).
- **Drivers.** The open kernel modules are the default install, Blackwell "and later are only supported by the open kernel modules", and some features (HMM, GPUDirect Storage, Confidential Computing) are open-only ([driver 595.84 README](https://download.nvidia.com/XFree86/Linux-x86_64/595.84/README/kernel_open.html)). On Turing and later the driver offloads "GPU initialization and management tasks" to GSP firmware, a closed binary, so the open source does not show everything that manages channels ([GSP README](https://download.nvidia.com/XFree86/FreeBSD-x86_64/580.82.07/README/gsp.html)).
- **Nova.** At LPC 2026 (Oct 2026), NVIDIA and Red Hat said Nova, the Rust driver, boots GSP firmware on Turing through Blackwell, is "not yet ready in a state for end users", and is meant to replace both Open RM and nouveau for Turing and newer; no timeline was given ([Phoronix](https://www.phoronix.com/news/Nova-Driver-LPC-2026); [[Rust in the Linux Kernel]]).
- **Research.** Bakita and Anderson's on-GPU scheduler shrinks the runlist to two entries (their scheduler task plus the chosen task) and rewrites it from the GPU, raising CPU schedulability by up to 12.1%; they found GPU interrupt latency rose from 5 µs on a GTX 295 to 56 µs on an RTX 6000 Ada, which is why they keep the CPU out of the loop ([2025 WIP](https://www.cs.unc.edu/~jbakita/rtas25wip.pdf)). Berth (Nov 2026) shows how far you get with the stock time-slicer plus feed control ([[Software GPU Schedulers for Multi-Tenant Inference]]).
- **Other vendors.** amdgpu documents user-mode queues for graphics as well as compute, scheduled by firmware ([kernel docs](https://docs.kernel.org/gpu/amdgpu/userq.html)); Windows user-mode submission is still marked under development ([Microsoft](https://learn.microsoft.com/windows-hardware/drivers/display/user-mode-work-submission)).

## ***Trade-offs & Open Problems***
---
*User-mode rings made launches cheap and the GPU easy to share by time, at the cost of opacity: few people can see or change what the scheduler does, and CUDA hides the queues behind streams.*

- **Cheap submission, hidden queues.** No syscall per launch, but the stream-to-channel mapping is not FIFO and not documented, so concurrency bugs look like performance noise. The fix (more channels) costs memory and, under MPS, client slots.
- **Round-robin only.** The runlist has no cross-process priority. Anything smarter means rewriting runlists (hundreds of µs per update in GCAPS), slicing kernels, or reserving SMs ([[GPU Preemption and Time-Slicing]], [[Software GPU Schedulers for Multi-Tenant Inference]]).
- **Coarse timeslices.** About 1 to 2 ms, set per TSG; [[#Worked Example - Where 1024 µs Comes From|the arithmetic above]] shows why a 10 ms SLO can lose a fifth of its budget to one wait.
- **Progress is visible late.** `GP_GET` writeback is periodic and only means "fetched". Anything that needs completion must use semaphores, and anything that needs low latency must poll memory rather than wait for interrupts (56 µs on recent GPUs).
- **Launch-queue back-pressure is undocumented.** The depth depends on command size and driver version; `CUDA_SCALE_LAUNCH_QUEUES` helps but the base size is unpublished. [[CUDA Graphs]] and device-side launch ([[CUDA Dynamic Parallelism and Device Graph Launch]]) reduce the number of host submissions.
- **Copy engines are shared in surprising ways.** Logical copy engines can share a physical one, and on some SoCs copies share the compute runlist, so a transfer can be time-sliced against kernels.
- **Documentation stops at Volta.** open-gpu-doc publishes Volta host manuals; Ampere onward changed registers (and NVK found NVIDIA's own Blackwell notes "wrong or inapplicable" in one case). Open-source driver code is the reference, and GSP firmware hides the rest.
- **Security rests on address spaces.** Because user space writes channels directly, isolation depends on each channel's page tables and on Host ignoring IDs it does not know. MPS clients share the server's TSG, and a fatal fault in one client is reported to all of them ([[MIG and MPS - Sharing a GPU]]).
- **Open question:** how Blackwell's two dies, [[Thread Block Clusters and Distributed Shared Memory|cluster launch]] and newer queue features change channel scheduling is not public.

## ***Resources***
---
*Start with Bakita and Anderson for the model and measurements, then NVIDIA's Volta host manuals for the formats, then envytools for history.*

- [Demystifying NVIDIA GPU Internals to Enable Reliable GPU Management](https://www.cs.unc.edu/~jbakita/rtas24.pdf): Bakita and Anderson, RTAS 2024. Channels, TSGs, runlists, copy engines, stream-to-channel rules, nvdebug.
- [Hardware Compute Partitioning on NVIDIA GPUs for Composable Systems](https://www.cs.unc.edu/~jbakita/ecrts25.pdf): Bakita and Anderson, ECRTS 2025. MPS in hardware, subcontexts, TMD TPC masks, MPS pitfalls.
- [Work in Progress: Increasing Schedulability via on-GPU Scheduling](https://www.cs.unc.edu/~jbakita/rtas25wip.pdf): Bakita and Anderson, 2025. Rewriting runlists from the GPU; interrupt latency by generation.
- [RTAS 2024 artifact instructions](https://www.cs.unc.edu/~jbakita/rtas24-ae): how to build and use nvdebug.
- NVIDIA open-gpu-doc, Volta GV100 host manuals: [dev_usermode](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_usermode.ref.opensource) (doorbell, submission steps), [dev_ram](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_ram.ref.opensource) (runlist, USERD, RAMFC, timeslice formula), [dev_pbdma](https://nvidia.github.io/open-gpu-doc/manuals/volta/gv100/dev_pbdma.ref.txt) (GP entries, method headers, semaphores), [dev_fifo](https://download.nvidia.com/open-gpu-doc/Host-Fifo/volta/gv100/dev_fifo.ref.opensource) (registers).
- [envytools FIFO overview](https://envytools.readthedocs.io/en/latest/hw/fifo/intro.html): nouveau's reverse-engineered history from NV1 to Kepler.
- [NVK hardware docs](https://docs.mesa3d.org/drivers/nvk/hardware_docs.html): Mesa. Method encodings, subchannel switches, copy-engine barriers.
- [CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html): NVIDIA, CUDA 13.4. Connections, copy connections, launch queues.
- [MPS architecture](https://docs.nvidia.com/deploy/mps/latest/architecture.html) and [MPS environment variables](https://docs.nvidia.com/deploy/mps/latest/appendix-environment-variables.html): NVIDIA. Work queues under MPS.
- [Cuda kernel blocking launch](https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254): NVIDIA forums, Mar 2023. What is and is not known about the launch queue.
- [NVIDIA transitions fully towards open-source GPU kernel modules](https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules): NVIDIA, Jul 2024; [open modules README](https://download.nvidia.com/XFree86/Linux-x86_64/595.84/README/kernel_open.html); [GSP README](https://download.nvidia.com/XFree86/FreeBSD-x86_64/580.82.07/README/gsp.html).
- [Nova at LPC 2026](https://www.phoronix.com/news/Nova-Driver-LPC-2026): Phoronix, Oct 2026.
- [amdgpu user mode queues](https://docs.kernel.org/gpu/amdgpu/userq.html): Linux kernel docs. AMD's rings, doorbells and MQDs.
- [HSA Queueing](https://old.hotchips.org/wp-content/uploads/hc_archives/hc25/HC25.0T1-Hetero-epub/HC25.25.130-Queuing-bratt-HSA%20Queuing%20HotChips2013_Final.pdf): Bratt, Hot Chips 2013. The AQL user-mode queue model.
- [User-mode work submission](https://learn.microsoft.com/windows-hardware/drivers/display/user-mode-work-submission): Microsoft. Doorbells in WDDM.

## ***Related Notes***
---
*The notes on what sits above the host interface (streams, graphs, sharing) and the OS ideas it borrows (rings, doorbells, drivers).*

- [[Streams, Events and Async Execution]] — The API this hardware implements; Hyper-Q and false dependencies.
- [[GPU Preemption and Time-Slicing]] — What happens when a TSG's timeslice ends.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Research schedulers that rewrite runlists or throttle submission.
- [[MIG and MPS - Sharing a GPU]] — MPS clients as subcontexts in one TSG; MIG's separate engines.
- [[Green Contexts and SM Partitioning]] — SM partitions plus separate work queues inside one process.
- [[CUDA Graphs]] — Fewer, larger submissions to the same channels.
- [[Programmatic Dependent Launch]] — Overlapping dependent kernels in one stream.
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Launching from the GPU, skipping host submission.
- [[CUDA Programming Model]] — Grids and blocks, the contents of a launch descriptor.
- [[GPU Architecture Basics]] — Engines, SMs and the work distributor.
- [[Profiling with Nsight Compute and Nsight Systems]] — Seeing stream serialization on a timeline.
- [[GPU Microbenchmarking]] — Reverse-engineering methods like those behind nvdebug.
- [[ROCm and HIP]] — AMD's AQL queues, doorbells and MES.
- [[GPUDirect RDMA and Storage]] — GPUs ringing other devices' doorbells.
- [[GPU-Initiated Communication with NVSHMEM]] — SMs writing NIC work queues directly.
- [[Unified Memory]] — Page migration over the copy engines.
- [[Device Drivers and the Driver Model]] — MMIO, write ordering before doorbells, Nova.
- [[Heterogeneous Memory and GPU Drivers]] — The kernel side of GPU memory management.
- [[Kernel Bypass Networking]] — The same user-space ring and doorbell pattern for NICs.
- [[NVMe and User-Space Storage]] — Submission and completion queues for storage.
- [[io_uring]] — Shared rings between user space and the kernel.
- [[Rust in the Linux Kernel]] — Where Nova fits.
- [[CPU Scheduling]] — Time slices and round-robin on the CPU side.
- [[Kernel Launch Internals and Launch Overhead]] — What one launch writes into the channel: the QMD, constant bank 0, and what each costs.
- [[Copy Engines and Zero-SM Collectives]] — Collectives run entirely on copy engines and stream memory operations.
