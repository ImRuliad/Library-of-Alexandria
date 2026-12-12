---
aliases:
  - NCCL Device API
  - NCCL GIN
  - GPU-Initiated Networking
  - ncclDevComm
tags:
  - gpu-programming
  - multi-gpu
  - nccl
  - gin
  - rdma
  - communication
  - moe
status: complete
sources:
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2293/user-guide/docs/api/device.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html
  - https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2303/release-notes/rel_2-29-2.html
  - https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-30-3.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html
  - https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html
  - https://arxiv.org/html/2511.15076v2
  - https://arxiv.org/abs/2603.13606
  - https://arxiv.org/html/2603.13606v3
  - https://arxiv.org/pdf/2603.13606v3
  - https://github.com/deepseek-ai/DeepEP
  - https://rocm.docs.amd.com/projects/rccl/en/latest/userguide/source/usage/deviceapi.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Windows and the Device Communicator|Windows and the Device Communicator]]
    - [[#Teams, Coops and Barriers|Teams, Coops and Barriers]]
    - [[#Signals, Counters and Ordering|Signals, Counters and Ordering]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Host Setup in Five Calls|Host Setup in Five Calls]]
    - [[#LSA - Peer Loads and Stores|LSA: Peer Loads and Stores]]
    - [[#Multimem - Reductions in the Switch|Multimem: Reductions in the Switch]]
    - [[#GIN - A Put With a Signal|GIN: A Put With a Signal]]
    - [[#GDAKI and Proxy Backends|GDAKI and Proxy Backends]]
    - [[#CFT - Fabric Endpoints|CFT: Fabric Endpoints]]
    - [[#Messages in Flight - A Worked Example|Messages in Flight: A Worked Example]]
    - [[#From NVSHMEM to GIN - DeepEP and NCCL EP|From NVSHMEM to GIN: DeepEP and NCCL EP]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Since NCCL 2.28 (Nov 2025) a CUDA kernel can talk to other GPUs itself through NCCL, instead of stopping and letting the host call a collective. One device communicator gives the kernel four ways to reach peers, and the networked one (GIN) now carries DeepEP V2 and NVIDIA's NCCL EP.*

- **What it is:** a device-side library (`nccl_device.h`) plus host calls that hand a kernel an `ncclDevComm` and one or more **symmetric windows**. The kernel then moves data with one of four modules ([NCCL docs, 2.32.6](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html)):

| Module | Reaches | Mechanism | Since |
|---|---|---|---|
| **LSA** (load/store accessible) | Peers on NVLink (and some P2P PCIe) | Plain loads and stores through mapped peer pointers | 2.28 |
| **Multimem** | The NVLink domain as one multicast group | `multimem.ld_reduce` / `multimem.st` PTX on an NVLink SHARP address | 2.28 |
| **GIN** (GPU-Initiated Networking) | Any rank, over the NIC | One-sided `put`, `get`, `putValue`, `signal` issued by GPU threads | 2.28.7 |
| **CFT** (Compute Fabric Transport) | Peers in a CUDA fabric domain | Put, get, reduction and barriers on CUDA *logical endpoints*, with error reporting | 2.31 |

- **Why it matters:** fine-grained traffic (MoE token dispatch, fused GEMM plus all-gather, pipeline handoffs) can live inside the compute kernel, with NCCL's topology detection, network plugins and fault tolerance underneath, instead of a second runtime such as [[GPU-Initiated Communication with NVSHMEM|NVSHMEM]].
- **GIN in one line:** GPU threads post RDMA writes and remote signal increments; a **GDAKI** backend has the GPU ring the NIC doorbell directly, a **proxy** backend hands 64-byte descriptors to a CPU thread. Both expose the same device calls ([GIN paper](https://arxiv.org/html/2511.15076v2)).
- **Where it is now (Dec 2026):** NCCL 2.32.6 adds an experimental Flow API for pipelined kernels, an EFA (AWS) GIN backend arrived in 2.31, socket GIN in 2.32.3, and NCCL EP moved out to its own NVIDIA repository. DeepEP V2 dropped NVSHMEM entirely and needs NCCL 2.32.3 or later ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html); [DeepEP](https://github.com/deepseek-ai/DeepEP)).

## ***The Problem***
---
*Host-launched collectives cost a kernel boundary, a stream sync and a few microseconds of fixed overhead per exchange. That is fine for one big all-reduce and ruinous for thousands of small, data-dependent messages.*

Classic NCCL is host-initiated: the CPU enqueues `ncclAllReduce` or `ncclSend` on a stream, NCCL launches its own kernel, and the user's next kernel waits for it ([GIN paper](https://arxiv.org/html/2511.15076v2)). Three workloads break that model:

- **MoE dispatch and combine.** Where each token goes depends on the router's output, computed on the GPU a moment earlier. Sending it from the host means copying routing decisions back, sizing buffers, then launching a collective (see [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).
- **Fused compute and communication.** Tensor-parallel GEMMs that push each finished output tile to a peer, or all-reduces fused with the following RMSNorm, need communication calls *inside* the kernel (see [[Compute-Communication Overlap for Tensor Parallelism]]).
- **Compiler-generated and persistent kernels.** [[Megakernels]] and [[Triton]]-style kernels want a callable primitive, not a library kernel launch.

NVSHMEM solved this first, but it is a second runtime with its own bootstrap, heap and transport stack beside NCCL, and the 2026 MoE libraries that used it each grew their own incompatible APIs ([NCCL EP](https://arxiv.org/html/2603.13606v3)). NCCL's device API is NVIDIA's answer: put the device-side primitives in the library everyone already links.

## ***Foundations***
---
*Three ideas carry the rest: memory that every rank registers the same way (windows), a description of which peers a kernel can reach and how (teams and the device communicator), and completion signals that tell a receiver its data has landed.*

### Windows and the Device Communicator

*A window is NCCL's symmetric memory: a buffer every rank registers collectively, so a peer's copy can be named by window plus offset rather than by a raw address.*

- **Registration:** `ncclCommWindowRegister(comm, buf, size, &win, NCCL_WIN_COLL_SYMMETRIC)` registers a buffer (typically from `ncclMemAlloc`, which uses the CUDA VMM API) on every rank. Windows need `NCCL_CUMEM_ENABLE`; multimem also needs NVLS ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html)).
- **Addressing:** remote data is (window, byte offset, peer). The GIN paper likens this to MPI one-sided windows; the design allows unequal sizes per rank but NCCL 2.28 enforced equal ones ([GIN paper](https://arxiv.org/html/2511.15076v2)). 2.32.3 added `NCCL_WIN_GIN_ONLY` for windows used only over the network ([2.32.3 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html)).
- **The device communicator:** the host fills an `ncclDevCommRequirements` (initialized with `NCCL_DEV_COMM_REQUIREMENTS_INITIALIZER`) with what the kernel will use: LSA barriers, multimem, GIN signal and counter counts, GIN barrier slots, CFT capabilities. `ncclDevCommCreate(comm, &reqs, &devComm)` allocates exactly that and fails if any rank cannot provide it. The `ncclDevComm` is passed to the kernel by value with the windows ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html)).
- **One backend per device communicator:** "To use several backends concurrently, create one device communicator per backend." 2.29 added `ncclCommQueryProperties` to ask what is supported before creating one ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html); [2.29.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2303/release-notes/rel_2-29-2.html)).

### Teams, Coops and Barriers

*A team is a set of peers reachable in one way; a coop is the group of threads that cooperates on one call.*

| Team | Members | Stride |
|---|---|---|
| `ncclTeamWorld()` | Every rank in the communicator | 1 |
| `ncclTeamLsa()` | Ranks this GPU can load/store to (its NVLink domain) | 1 |
| `ncclTeamRail()` | Ranks with the same index in their LSA team (same "rail" of NICs across nodes) | LSA team size |
| `ncclTeamCft()`, `ncclTeamCftMultimem()` | CFT unicast and multicast peers | — |

The rail team is the topology idea behind DeepEP's high-throughput kernels: send over RDMA only to the same-index GPU on each remote node, then forward over NVLink.

**Coops** are thread groups: `ncclCoopThread()`, `ncclCoopWarp()`, `ncclCoopCta()`, or any [[Cooperative Groups]] type with `thread_rank()`, `size()` and `sync()`. For GIN `put`, `signal` and `waitSignal`, one thread does the work and the coop only synchronizes the rest, so "a larger coop does not speed up a transfer" ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html)).

**Barriers:** `ncclLsaBarrierSession` synchronizes a CTA across the LSA team (optionally through multimem), `ncclGinBarrierSession` does it over the network (directly for the world team since 2.30), and `ncclCftBarrierSession` over the fabric. Each kernel CTA gets its own barrier slot, so the host must request as many slots as the grid has CTAs ([device API reference](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2293/user-guide/docs/api/device.html); [2.30.3 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-30-3.html)).

### Signals, Counters and Ordering

*A one-sided put needs no action from the receiver, so the receiver needs another way to learn the data is there. GIN gives it two kinds of completion, one for each side.*

| Object | Lives on | Tracks | Calls |
|---|---|---|---|
| **Signal** | The receiver (symmetric, addressed by integer id) | *Remote* completion: data arrived and is visible | `readSignal`, `waitSignal`, `resetSignal` |
| **Counter** | The sender | *Local* completion: the send buffer can be reused | `readCounter`, `waitCounter`, `resetCounter` |

A put carries an optional **remote action** (`ncclGin_SignalInc{id}` or `ncclGin_SignalAdd{id, value}`) applied on the target when the data lands, and an optional **local action** (`ncclGin_CounterInc{id}`) applied on the sender when its buffer is free ([device API reference](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2293/user-guide/docs/api/device.html)). Signal values are 64-bit; counters are read as 56-bit.

**Ordering is deliberately weak.** Operations are unordered by default. The one guarantee: on the same context to the same peer, once a signal completes remotely, every earlier put to that peer is visible. There is no ordering between GPU threads; use CUDA's own fences and syncs ([GIN paper](https://arxiv.org/html/2511.15076v2); see [[CUDA Memory Model and Atomics]]). `flush()` only guarantees local completion: it "does not guarantee full remote completion of every side effect" ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html)).

This is the same put-with-signal pattern as NVSHMEM's `putmem_signal` and `signal_wait_until`; the difference is that GIN names signals by index in the device communicator rather than by a memory address.

## ***How We Got Here***
---
*NCCL spent a decade as a host-called collective library, then in 2025 added symmetric memory, then device-side calls, then GPU-driven networking, and in 2026 grew a fabric transport, more NIC backends and an expert-parallel layer on top.*

```mermaid
timeline
    title NCCL toward device-initiated communication
    2025 : 2.27 symmetric memory kernels (Jul) : 2.28 device API with LSA, Multimem (Nov) : 2.28.7 GIN with GDAKI and proxy backends
    2026 : 2.29 host one-sided put and wait, versioned device structs : 2.30 GIN gets, device timeouts, elastic buffers : NCCL EP paper (Mar) : 2.31 CFT, EFA GIN backend, CuTeDSL bindings, NIIN : 2.32 socket GIN, Rubin support, Flow API, NCCL EP moves out : DeepEP V2 on GIN only
```

| When | Change | Why it mattered |
|---|---|---|
| Jul 2025, 2.27 | Symmetric-memory collective kernels write straight into peers' buffers | First use of identical-address windows inside NCCL (see [[Multi-GPU Communication - NVLink and NCCL]]) |
| Nov 2025, 2.28 | Device API: LSA, Multimem; GIN from 2.28.7; copy-engine collectives | Kernels can communicate themselves ([NCCL 2.28 blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)) |
| Nov 2025 | GIN paper; DeepEP 1.2.1 ported to GIN alongside NVSHMEM | Showed GIN within 1 to 2% of NVSHMEM on DeepEP ([GIN paper](https://arxiv.org/html/2511.15076v2)) |
| 2.29 | Versioned host structs; `ncclCommQueryProperties`; host-accessible LSA pointers; zero-SM host `put`/`wait` (CUDA 12.5+); hybrid LSA+GIN all-gather kernel | API stability and a host-side one-sided path ([2.29.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2303/release-notes/rel_2-29-2.html)) |
| 2.30 | Device-side timeouts; GIN `get`; world-team GIN barriers; elastic (multi-segment) buffers; graph capture of `ncclPutSignal`/`ncclWaitSignal` | Fewer hangs, pull-based algorithms ([2.30.3 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-30-3.html)) |
| Mar 2026 | NCCL EP: one dispatch/combine API on the device API | Expert parallelism inside NCCL ([NCCL EP](https://arxiv.org/abs/2603.13606)) |
| 2.31 | CFT; EFA GDA GIN backend from the AWS team; multiple proxy threads; CuTeDSL and Rust bindings; LTO IR; NIIN, an "NVSHMEM-compatible interface implemented with NCCL Device API primitives" | Beyond InfiniBand, beyond C++ ([2.31.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html)) |
| 2.32.3 | Socket GIN over TCP; LAG-aware queue-pair assignment; CFT counted writes; initial Rubin support | GIN without RDMA hardware for development ([2.32.3 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html)) |
| 2.32.6 | Experimental Flow API and "General Kernels" on it; `ncclLsaCopyTma`; proxy fallback when GDAKI is unsupported; NCCL EP moved to `NVIDIA/nccl-extensions` | Building blocks for user-written collectives ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)) |

## ***How It Works***
---
*The host builds a device communicator that promises the kernel specific resources; the kernel then picks per peer between direct NVLink loads and stores, switch-side multicast, or network puts with signals.*

```mermaid
flowchart TD
    K["User CUDA kernel<br/>(ncclDevComm + windows)"] --> Q{"Is the peer<br/>load/store reachable?"}
    Q -- "yes, NVLink / P2P" --> L["LSA<br/>ncclGetLsaPointer + ld/st"]
    Q -- "yes, whole NVLink domain" --> M["Multimem<br/>multimem.ld_reduce / st"]
    Q -- "no, other node" --> G["GIN<br/>put / signal / waitSignal"]
    Q -- "fabric endpoint" --> C["CFT<br/>put / get / red on logical endpoints"]
    G --> B{"GIN backend"}
    B --> GD["GDAKI: GPU writes WQE,<br/>rings NIC doorbell"]
    B --> PX["Proxy: GPU writes descriptor,<br/>CPU thread posts to NIC"]
    B --> OT["EFA GDA, sockets"]
```

### Host Setup in Five Calls

*Everything the kernel will touch is declared up front, so a kernel never discovers mid-flight that a resource is missing.*

1. `ncclCommInitRank` — the ordinary NCCL communicator.
2. `ncclMemAlloc` — device memory that NCCL can map to its peers.
3. `ncclCommWindowRegister(..., NCCL_WIN_COLL_SYMMETRIC)` — collective, on every rank.
4. Fill `ncclDevCommRequirements`: e.g. `lsaBarrierCount = nCTAs`, `lsaMultimem = true`, `ginSignalCount = nCTAs`, `ginConnectionType = NCCL_GIN_CONNECTION_FULL` (2.29.7+; older builds used the now-deprecated `ginForceEnable`).
5. `ncclDevCommCreate(comm, &reqs, &devComm)`, then launch with ordinary `<<<grid, block>>>` syntax.

([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html))

### LSA: Peer Loads and Stores

*Inside an NVLink domain, a peer's window is just memory the kernel can dereference, so communication is ordinary loads and stores fenced by a barrier.*

`ncclGetLsaPointer(win, offset, lsaPeer)` returns a pointer into a peer's copy of the window (the peer index is an LSA rank, not a world rank). The docs' first example is an in-place all-reduce: barrier, each thread sums element *i* across every LSA peer and writes the sum back to every peer, barrier again. A sketch of its shape (not compiled):

```cpp
__global__ void lsaAllReduce(ncclWindow_t win, size_t offset, size_t count,
                             ncclDevComm devComm) {
  ncclLsaBarrierSession<ncclCoopCta> bar{ncclCoopCta(), devComm,
                                         ncclTeamTagLsa(), blockIdx.x};
  bar.sync(ncclCoopCta(), cuda::memory_order_relaxed);   // peers are ready
  const int nLsa = devComm.lsaSize;                     // NVLink peers incl. me
  for (size_t i = blockIdx.x * blockDim.x + threadIdx.x; i < count;
       i += gridDim.x * blockDim.x) {
    float sum = 0.f;
    for (int p = 0; p < nLsa; ++p)                        // read every peer
      sum += ((float*)ncclGetLsaPointer(win, offset, p))[i];
    for (int p = 0; p < nLsa; ++p)                        // write every peer
      ((float*)ncclGetLsaPointer(win, offset, p))[i] = sum;
  }
  bar.sync(ncclCoopCta(), cuda::memory_order_release);   // publish results
}
```

- The barrier constructor takes the coop, the device communicator, the LSA team tag and this CTA's barrier slot.
- The first `sync` makes sure no peer is still writing the previous iteration's data.
- `devComm.lsaSize` (with `devComm.lsaRank`) is the size of the NVLink domain this GPU sees, the same fields the docs' example uses.
- Each thread strides over elements; the inner loops turn into NVLink reads and writes to every peer.
- The closing `sync` with release ordering makes the writes visible before anyone reads them.

The docs warn this version is "not vectorized or unrolled" and will not reach peak bandwidth; the library ships reduce, copy and reduce-then-copy building blocks for that, and 2.32.6 added a TMA variant, `ncclLsaCopyTma` (see [[TMA and Asynchronous Copies]]).

### Multimem: Reductions in the Switch

*On Hopper and later NVSwitch systems, one load to a multicast address makes the switch fetch the element from every GPU and add them, so an all-reduce reads each element once instead of N times.*

Set `lsaMultimem` before `ncclDevCommCreate` (it fails without NVLink SHARP), pass `multimem = true` to the barrier, and get the multicast address once per kernel with `ncclGetLsaMultimemPointer(win, offset, devComm)`. The arithmetic itself is PTX: `multimem.ld_reduce` to read the reduced value and `multimem.st` to broadcast it back ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html); see [[PTX and SASS]] and [[Multi-GPU Communication - NVLink and NCCL]] for multicast objects). The host-side `ncclGetLsaMultimemDevicePointer()` returns `nullptr` where multimem is unsupported, so code needs an LSA fallback.

### GIN: A Put With a Signal

*Across nodes there is nothing to dereference, so the kernel posts one-sided writes and the receiver spins on a signal slot until the expected number of writes has landed.*

A sketch of an all-to-all launched as a single CTA, following the pattern of the docs' example (not compiled; argument defaults assumed):

```cpp
__global__ void ginAllToAll(ncclWindow_t sendWin, ncclWindow_t recvWin,
                            size_t bytesPerPeer, ncclDevComm devComm) {
  ncclGin gin{devComm, /*contextIndex=*/0};
  ncclTeam world = ncclTeamWorld(devComm);
  const ncclGinSignal_t sig = 0;                       // this CTA's slot
  uint64_t start = gin.readSignal(sig);
  for (int peer = threadIdx.x; peer < world.nRanks; peer += blockDim.x)
    gin.put(world, peer,
            recvWin, devComm.rank * bytesPerPeer,      // lands in my row on the peer
            sendWin, peer * bytesPerPeer,              // the peer's chunk of my data
            bytesPerPeer,
            ncclGin_WeakSignalInc{sig});               // bump peer's slot on arrival
  gin.waitSignal(ncclCoopCta(), sig, start + world.nRanks);  // all N rows arrived
}
```

- `ncclGin gin{devComm, 0}` binds to GIN context 0. A context wraps a set of NIC queue pairs; more contexts mean more parallel paths across NICs and ports.
- Each thread takes a subset of peers and issues one `put` per peer: destination window and offset, source window and offset, byte count.
- The remote action `ncclGin_WeakSignalInc{sig}` adds 1 to signal `sig` *on the destination* once the data is visible there.
- `waitSignal` blocks the whole CTA until this rank's own slot has been incremented once by every peer. The threshold assumes exactly one put per peer.
- Because ordering is only guaranteed between puts and a signal on the same context and peer, putting the signal *on* the put is what makes "signal arrived" mean "data arrived".

The 2.32 docs' own example (`PureGinAlltoAllKernel`) issues the same `put(ncclTeamWorld(devComm), r, recvwin, ..., sendwin, ..., size, ncclGin_WeakSignalInc{signalIndex})`, but sends from every CTA, reserves one signal per CTA (`ginSignalCount = nCTAs`) and picks each rank's receiving CTA from its rank. The 2.29 reference page lists the actions `ncclGin_SignalInc`, `ncclGin_SignalAdd` and `ncclGin_CounterInc`, and warns that `SignalInc` cannot be mixed with other signal updates without a reset ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html); [device API reference](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2293/user-guide/docs/api/device.html)).

### GDAKI and Proxy Backends

*The same device call can be carried out by the GPU talking to the NIC itself, or by a CPU thread acting on the GPU's behalf. NCCL picks at init and falls back when the fast path is unavailable.*

```mermaid
sequenceDiagram
    participant T as GPU thread
    participant Q as Queue (GPU or host memory)
    participant P as CPU proxy thread
    participant N as NIC
    Note over T,N: GDAKI
    T->>Q: write RDMA work-queue entry (WQE)
    T->>N: ring doorbell (MMIO write)
    N-->>N: RDMA write + remote signal atomic
    Note over T,N: Proxy
    T->>Q: write 64-byte descriptor to lock-free queue
    P->>Q: poll queue
    P->>N: iput / iput_signal through net plugin
    P-->>T: test() completion, update GPU-visible counter
```

| | GDAKI (GPUDirect Async Kernel-Initiated) | Proxy |
|---|---|---|
| Who talks to the NIC | GPU threads, via DOCA GPUNetIO | One CPU thread per communicator, pinned near GPU and NIC |
| CPU on data path | No | Yes |
| Hardware (2.32 docs) | NVIDIA NICs CX4 or newer, rdma-core ≥ 44.0, kernel ≥ 6.1 for DMA-BUF | NVIDIA NICs CX4 or newer with GPUDirect RDMA; rdma-core ≥ 34.0 for DMA-BUF |
| Strength | Lowest latency, zero CPU | Runs nearly anywhere RDMA does, easier host-side debugging |
| Small round trip (H100, 4 to 128 B) | 16.7 µs | 18.0 µs |

The GIN paper (Nov 2025) listed ConnectX-6 Dx as GDAKI's minimum and said the Proxy backend works with "any RDMA NIC (InfiniBand, RoCE, iWARP)"; the 2.32 docs list CX4 or newer for both. Selection is automatic: leave `ginType` in `ncclDevCommRequirements` at `NCCL_GIN_TYPE_NONE` to accept the communicator's pick, or request `NCCL_GIN_TYPE_GDAKI` or `NCCL_GIN_TYPE_PROXY` after checking `ginSupport` from `ncclCommQueryProperties()`; the paper named an `NCCL_GIN_BACKEND` environment override, and per-device-communicator selection arrived in 2.31 ([GIN paper](https://arxiv.org/html/2511.15076v2); [NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html); [2.31.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html)). The same paper measured NVSHMEM at 16.0 µs over IBRC and 24.3 µs over IBGDA for the same ping-pong. For the doorbell mechanics see [[GPUDirect RDMA and Storage]].

Later backends: **EFA GDA** for AWS Elastic Fabric Adapter (2.31, contributed by the AWS EFA team; a thread-exclusive put path in 2.32.6), and **socket GIN** over TCP (2.32.3) for development without RDMA hardware ([2.31.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html); [2.32.3 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html)).

### CFT: Fabric Endpoints

*CFT is the device API's door to CUDA's Compute Fabric Transport, where peers are named logical endpoints rather than mapped memory, so a fabric error can be reported instead of killing the context.*

Added in 2.31 for Blackwell and newer with CUDA 13.3+. The kernel queries an endpoint id and offset for a peer (`ncclGetCftLeInfo`), then issues `put`, `get`, reductions and multicast through an `ncclCft` object, with `submit` and `flush`, and synchronizes with `ncclCftBarrierSession`. 2.32.3 added *counted* writes (`putCounted`, `waitCounted`), where a user-managed counter in symmetric memory replaces the data-then-fence-then-flag pattern. Operands must be 16-byte aligned and sized in multiples of 16 bytes ([CFT usage](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html)). The CUDA side of CFT (logical endpoints, `fabric.try_*`, error decoding, proxy fences) is in [[Compute Fabric Transport and Logical Endpoints]], and IMEX and rack-scale NVLink in [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]].

### Messages in Flight: A Worked Example

*The NIC needs a latency's worth of bytes queued to stay busy. A CPU proxy struggles to post that many small messages; thousands of GPU threads do it easily.*

With per-message latency $\alpha$ and link bandwidth $\beta$, the bytes that must be in flight to keep a link full (Little's law) are

$$B_{\text{flight}} = \alpha \beta$$

In plain words: everything the link could have sent while the first message was still on its way must already be queued.

**Numbers (H100 EOS nodes, one 400 Gb/s InfiniBand NIC per GPU, GIN GDAKI):** take $\alpha \approx 8.4\ \mu s$, half the 16.7 µs small-message round trip, and $\beta = 400\ \text{Gb/s} = 50\ \text{GB/s}$ ([GIN paper](https://arxiv.org/html/2511.15076v2)).

$$\alpha\beta \approx 8.4\times10^{-6}\ \text{s}\times 50\times10^{9}\ \text{B/s} \approx 420\ \text{KB}$$

A DeepEP low-latency dispatch message is one BF16 token of hidden size 7,168 plus metadata, 14,352 bytes. So each GPU needs about $420{,}000 / 14{,}352 \approx 29$ token messages in flight per NIC, continuously, and more if latency rises under load. The DeepEP LL kernels get there by giving each warp group its own expert (`expert_idx = sm_id * G + warp_group_id`) so dozens of warps post puts at once ([GIN paper](https://arxiv.org/html/2511.15076v2)). This is a rough bound: half a round trip is not exactly one-way latency, and a loaded fabric behaves worse.

### From NVSHMEM to GIN: DeepEP and NCCL EP

*DeepEP proved GIN could carry production MoE traffic at NVSHMEM's speed; NCCL EP rebuilt the same kernels as a NCCL-native API with far smaller buffers.*

**DeepEP port (GIN paper, DeepEP 1.2.1).** The port mapped DeepEP's NVSHMEM idioms onto GIN:

- NVSHMEM addresses became (window, offset) pairs; memory atomics became signal atomics.
- GIN offered 4 contexts per communicator, so DeepEP created `ceil(QPs/4)` communicators and mapped queue pair `id` to `comm = id / 4`, `ctx = id % 4`.
- High-throughput kernels used two signals per channel (head and tail); low-latency kernels used one signal per expert.
- Release-acquire was emulated with zero-byte puts carrying atomic signals.

| Benchmark (H100, NCCL 2.28 vs NVSHMEM 3.4.5, 24 SMs) | NCCL GIN | NVSHMEM |
|---|---|---|
| HT dispatch BF16, 2 nodes, RDMA | 84.36 GB/s | 84.97 GB/s |
| LL dispatch, NVLink on, 1 node | 185.28 GB/s, 40.62 µs | 182.15 GB/s, 41.43 µs |
| LL dispatch, NVLink on, 2 nodes | 142.51 µs | 157.00 µs |
| LL dispatch, NVLink off, 1 node | 47.00 GB/s, 160.82 µs | 46.79 GB/s, 160.67 µs |

([GIN paper](https://arxiv.org/html/2511.15076v2))

**DeepEP V2 (2026)** is a rewrite whose release note calls GIN "the lightweight NCCL Gin backend"; by V2.5 "NVSHMEM is no longer a dependency". V2 unifies high-throughput and low-latency paths behind one `EPBuffer`, computes SM and queue-pair counts analytically instead of autotuning, and requires NCCL 2.32.3+, Hopper or newer GPUs and PyTorch 2.10+ ([DeepEP](https://github.com/deepseek-ai/DeepEP)).

**NCCL EP (NVIDIA, Mar 2026)** is "a ground-up MoE communication library built entirely on NCCL's Device API" ([NCCL EP](https://arxiv.org/abs/2603.13606)):

- **Lifecycle:** `ncclEpCreateGroup` (collective; long-lived buffers and queue pairs) and a per-forward-pass `ncclEpCreateHandle` built from the router's `topk_idx`, reused by the matching backward pass.
- **Calls:** `ncclEpDispatch`, `ncclEpCombine` and, for staged low-latency use, `ncclEpComplete`; a ctypes Python wrapper converts PyTorch tensors.
- **Two modes:** Low-Latency (1 to 128 tokens per GPU, full all-to-all mesh, double-buffered, adapted from DeepEP's LL kernels, 3D expert-major output) and High-Throughput (4,096+ tokens, aggregate inside the NVLink domain then RDMA, adapted from Hybrid-EP, 2D output plus per-expert counts).
- **Transports:** LSA for NVLink peers, GIN for remote ones.
- **Results (H100, 1 to 8 nodes, 256 experts, hidden 7,168, 128 tokens, top-8, BF16):** LL dispatch "matches or exceeds DeepEP at multi-node scales (2–8 nodes)" and trails by about 4% on one node; LL combine trails by 5 to 12% at 1 to 4 nodes and converges at 8. Note that this DeepEP baseline itself ran over NCCL 2.29. In vLLM serving Qwen3-30B-A3B (DP=EP=8/16/32), NCCL EP was 7 to 10% behind DeepEP 1.2.1 on NVSHMEM in output throughput (755.1 vs 811.2 tok/s on one node; 563.3 vs 617.0 on four). HT numbers were not published; the paper calls NCCL EP "currently an experimental API" ([NCCL EP PDF](https://arxiv.org/pdf/2603.13606v3)).
- **Where it lives:** moved out of the NCCL repository to `NVIDIA/nccl-extensions` in 2.32.6, alongside `nccl_m2n` ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)).

**Its memory argument.** DeepEP's LL buffer holds a slot per expert per token: $O(E \cdot B \cdot P)$, doubled for double buffering, where $E$ is experts, $B$ the maximum tokens per rank and $P$ the token payload. NCCL EP sends each token once per destination *rank* (routing travels in the header) and packs combine replies by cached routing, giving $O(N \cdot B \cdot P) + O(B \cdot K \cdot P)$ for $N$ ranks and top-$K$ routing ([NCCL EP](https://arxiv.org/html/2603.13606v3)). The ratio is

$$\frac{2EBP}{NBP + BKP} = \frac{2E}{N+K}$$

In plain words: the old buffer grows with the number of experts, the new one with the number of ranks plus top-k. With $E = 512$ experts, $N = 64$ ranks and $K = 8$: $1024 / 72 \approx 14\times$ less buffer memory. For a DeepSeek-V3-sized BF16 token ($P = 14{,}336$ B) and $B = 128$, the old dispatch-plus-combine budget is $2 \cdot 512 \cdot 128 \cdot 14{,}336 \approx 1.88$ GB per GPU against about $(64+8) \cdot 128 \cdot 14{,}336 \approx 132$ MB.

## ***Where It Is Now***
---
*As of December 2026: the device API is NCCL's main growth area, GIN has replaced NVSHMEM in DeepEP, and the backends now reach AWS EFA and plain TCP. Stability of the device ABI and non-NVIDIA support are the open fronts.*

- **Release line.** NCCL 2.32.6 is the newest release with published notes (page updated Dec 1, 2026, already linking a 2.32.7 PDF). It adds an experimental **Flow API** "for building pipelined collective kernels" with "General Kernels (GENK)" built on it (compiled out by default), `ncclDevCommCanGetPeerPointer`, a TMA LSA copy, a signal-efficient two-signal GIN barrier, and automatic fallback to the proxy backend when GDAKI is unsupported ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)).
- **Languages.** CuTeDSL bindings for GIN (2.31; see [[CUTLASS and CuTe]]), LTO IR so JIT-compiled kernels can inline device calls, experimental `nccl4rust`, and NIIN, a header-only NVSHMEM-compatible interface on top of the device API, which lowers the cost of porting NVSHMEM code ([2.31.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html)).
- **Hardware.** Rubin (sm107) support began in 2.32.3 without tuned performance models; CFT needs Blackwell and CUDA 13.3+ ([2.32.3 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html)).
- **Users.** DeepEP V2 (GIN only), NCCL EP (vLLM integration and Megatron-LM as targets), cuBLASMp's NCCL-symmetric-memory workspaces, and PyTorch's symmetric memory, which offers an NCCL backend beside CUDA and NVSHMEM (see [[Symmetric Memory Programming in PyTorch]] and [[Compute-Communication Overlap for Tensor Parallelism]]).
- **AMD.** RCCL's documentation site carries device API and CFT pages, but their text is NCCL's and never mentions AMD hardware, so RCCL support for the device API is unconfirmed as of Nov 2026 ([RCCL docs](https://rocm.docs.amd.com/projects/rccl/en/latest/userguide/source/usage/deviceapi.html)). AMD's own expert-parallel path is MORI on rocSHMEM (see [[ROCm and HIP]]).

| | NCCL device API + GIN | NVSHMEM |
|---|---|---|
| Model | Windows + device communicator, teams | PGAS symmetric heap, PEs, OpenSHMEM API |
| Collectives | Full NCCL host collectives in the same communicator | Device collectives, weak across nodes |
| Network backends | GDAKI, proxy, EFA GDA, sockets | IBGDA, IBRC, UCX, libfabric, GPUNetIO |
| Remote completion | Signal by index | Signal word by address |
| Ordering | Only put→signal, per context and peer | `fence` / `quiet` |
| ABI | GIN kernels recompiled on NCCL upgrade | Stable device library |
| Main 2026 users | DeepEP V2, NCCL EP | Graph500, cuFFTMp, Triton-distributed, scientific codes |

(Details on the NVSHMEM side in [[GPU-Initiated Communication with NVSHMEM]].)

## ***Trade-offs & Open Problems***
---
*Moving communication into kernels trades launch overhead for SM time, weak ordering for speed, and a stable host API for a moving device ABI.*

- **ABI churn.** Device structs were versioned in 2.29, but the docs still say "Kernels utilizing GIN are currently not backwards compatible and need to be recompiled when NCCL is upgraded.", and 2.30.3 again required recompiling GIN apps ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html); [2.30.3 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-30-3.html)). Libraries that ship binaries, like DeepEP, pin NCCL versions; the Flow API is explicitly unstable.
- **SMs spent on communication.** Device-initiated puts run on SMs that would otherwise compute, and keeping a NIC full needs dozens of messages in flight (worked example above). Copy-engine collectives and NVLink SHARP exist to give those SMs back, but only for some patterns.
- **Weak ordering is easy to misuse.** Only put-then-signal on one context to one peer is ordered; `flush` is local only. A wrong threshold in `waitSignal` or a signal sent on another context deadlocks or reads stale data, and spin-waiting kernels also need co-residency (see [[Forward Progress and Inter-Block Synchronization]]). Device-side timeouts (2.30, 2.31) turn some hangs into errors.
- **Pre-sized resources.** Barrier slots, signals and counters are fixed at `ncclDevCommCreate`, grid size must match them, and NCCL EP's HT mode sizes buffers for the worst case of every token routing to one rank ([NCCL EP](https://arxiv.org/html/2603.13606v3)).
- **Debugging.** GDAKI offers only device-side tooling; the proxy backend is easier to inspect ([GIN paper](https://arxiv.org/html/2511.15076v2)). See [[Debugging with compute-sanitizer and cuda-gdb]].
- **Lock-in.** LSA, multimem and CFT are NVLink and CUDA features; GIN's GDAKI path needs NVIDIA NICs and DOCA. EFA and sockets widen GIN, but there is no confirmed AMD implementation.
- **Evidence.** The published DeepEP comparison is one H100 cluster against NVSHMEM's IBGDA path, NCCL EP still trails DeepEP by 7 to 10% end to end in vLLM with no published HT results, and independent Blackwell and NVL72 measurements of GIN are still missing.
- **Open questions:** whether NCCL EP or DeepEP V2 becomes the common MoE layer; whether NIIN lets NVSHMEM users migrate without rewriting; whether Flow becomes the standard way to write custom collectives; and whether CFT's error reporting reaches the default collectives (see [[GPU Fault Tolerance in Production]]).

## ***Resources***
---
*Read the device-initiated usage page first, then the GIN paper for the backends and the DeepEP port, then NCCL EP for the MoE layer.*

- [NCCL Device-Initiated Communication](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/deviceapi.html) (2.32.6 user guide): host setup, LSA, multimem, GIN, backends, requirements.
- [NCCL Device API reference](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2293/user-guide/docs/api/device.html) (2.29.3): `ncclGin`, barrier sessions, pointer functions.
- [NCCL Compute Fabric Transport](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html).
- [Fusing Communication and Compute with New Device API and Copy Engine Collectives in NCCL 2.28](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/): NVIDIA, Nov 10 2025.
- [GPU-Initiated Networking for NCCL](https://arxiv.org/html/2511.15076v2): Hamidouche et al. (NVIDIA), Nov 2025. Backends, semantics, DeepEP port and benchmarks.
- [NCCL EP: Towards a Unified Expert Parallel Communication API for NCCL](https://arxiv.org/abs/2603.13606): Goldman et al. (NVIDIA), Mar 2026 (v3 Apr 2026).
- NCCL release notes: [2.29.2](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2303/release-notes/rel_2-29-2.html), [2.30.3](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-30-3.html), [2.31.2](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/release-notes/rel_2-31-2.html), [2.32.3](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html), [2.32.6](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html).
- [DeepEP](https://github.com/deepseek-ai/DeepEP): DeepSeek's expert-parallel library, V2 on GIN.
- [RCCL device API page](https://rocm.docs.amd.com/projects/rccl/en/latest/userguide/source/usage/deviceapi.html): AMD's docs site.

## ***Related Notes***
---
*The device API sits between NCCL's host collectives and the hardware paths (NVLink, NVSwitch multicast, RDMA NICs) it drives from inside kernels.*

- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL's host collectives, NVLink, NVSwitch and multicast objects; the library this API extends.
- [[GPU-Initiated Communication with NVSHMEM]] — The PGAS library GIN competes with and DeepEP left.
- [[Symmetric Memory Programming in PyTorch]] — PyTorch's symmetric memory with CUDA, NVSHMEM and NCCL backends.
- [[GPUDirect RDMA and Storage]] — The RDMA data path and the doorbell mechanics under GDAKI.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Kernels that fuse dispatch and combine with the expert GEMMs.
- [[Expert Parallelism and MoE Serving]] — EP layouts, DeepEP and NCCL EP from the serving side.
- [[Mixture of Experts]] — The models whose routing drives this traffic.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Fused GEMM plus collective kernels, cuBLASMp on NCCL symmetric memory.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Rack-scale NVLink, IMEX and CUDA's Compute Fabric Transport.
- [[Compute Fabric Transport and Logical Endpoints]] — The CUDA logical-endpoint API and fabric instructions under NCCL's CFT module.
- [[Megakernels]] — Persistent kernels that need communication as a callable primitive.
- [[CUDA Memory Model and Atomics]] — Scopes and memory orders behind barrier `sync` and signal waits.
- [[Forward Progress and Inter-Block Synchronization]] — Why spin-waiting on signals needs co-resident CTAs.
- [[Cooperative Groups]] — The thread-group types NCCL coops accept.
- [[TMA and Asynchronous Copies]] — The engine behind `ncclLsaCopyTma` and NCCL's TMA symmetric kernels.
- [[CUTLASS and CuTe]] — CuTe DSL, which gained GIN bindings in 2.31.
- [[PTX and SASS]] — Where `multimem.ld_reduce` and `multimem.st` live.
- [[Tensor-Parallel-Invariant Collectives]] — Custom all-reduce kernels whose reduction order is fixed, a natural use of LSA.
- [[UCX and UCXX for GPU Communication]] — Host-driven point-to-point messaging, the other way to move data between GPUs.
- [[Distributed GPU Shuffles]] — Query-engine all-to-all, a candidate for device-side puts.
- [[ROCm and HIP]] — AMD's stack, RCCL and rocSHMEM.
- [[GPU Fault Tolerance in Production]] — Failures at scale, and where CFT's error channel could help.
- [[Collective Communication]] — Collective algorithms from the distributed-systems side.
- [[RDMA and Datacenter Transports]] — Queue pairs, verbs and RDMA transports.
- [[Copy Engines and Zero-SM Collectives]] — The host-driven, zero-SM counterpart to device-initiated communication.
