---
aliases:
  - CFT
  - Compute Fabric Transport
  - CUDA Logical Endpoints
  - Logical Endpoints
  - Fabric Operations
tags:
  - gpu-programming
  - multi-gpu
  - nvlink
  - mnnvl
  - cft
  - logical-endpoints
  - fabric
  - fault-tolerance
  - blackwell
status: complete
sources:
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/compute-fabric-transport.html
  - https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/cuda_runtime_api/group__CUDART__FABRIC.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_put.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_pullred.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_red.html
  - https://docs.nvidia.com/cuda/archive/13.3.0/cuda-toolkit-release-notes/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html
  - https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/api/device_cft.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-31-2.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html
  - https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html
  - https://docs.nvidia.com/nvshmem/api/latest/cft.html
  - https://github.com/NVIDIA/nvshmem/issues/95
  - https://developer.nvidia.com/blog/how-nvidia-nvlink-6-delivers-multi-layer-resiliency-for-ai-factories/
  - https://github.com/vllm-project/vllm/pull/57073
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Pointers vs Handles|Pointers vs Handles]]
    - [[#The Vocabulary|The Vocabulary]]
    - [[#Three Proxies|Three Proxies]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Host Side - Reserve, Create, Export, Import, Bind|Host Side: Reserve, Create, Export, Import, Bind]]
    - [[#Device Side - The Five Fabric Instructions|Device Side: The Five Fabric Instructions]]
    - [[#Completion and Per-Thread Error Status|Completion and Per-Thread Error Status]]
    - [[#Counting Transactions - A Worked Example|Counting Transactions: A Worked Example]]
    - [[#Ordering - Fences Between Proxies|Ordering: Fences Between Proxies]]
    - [[#Counted Puts|Counted Puts]]
    - [[#Cliques and Multicast Endpoints|Cliques and Multicast Endpoints]]
    - [[#What To Do With an Error - Retry and Reroute|What To Do With an Error: Retry and Reroute]]
    - [[#How NCCL Uses It|How NCCL Uses It]]
    - [[#How NVSHMEM Uses It|How NVSHMEM Uses It]]
    - [[#Teardown Order|Teardown Order]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Compute Fabric Transport (CFT) lets a GPU kernel move data over NVLink by naming a remote resource (a logical endpoint id plus an offset) instead of dereferencing a mapped peer pointer. The payoff is an error channel: a failed transfer comes back as a status the thread can read, not a fault that kills the process.*

- **What it is:** a CUDA Driver API (`cuLogicalEndpoint*`, CUDA 13.3+) for creating, sharing and binding **logical endpoints**, plus device instructions (`fabric.try_put`, `try_get`, `try_red`, `try_pullred`, `try_atom`, PTX ISA 9.3+, `sm_100`+) that read and write through them asynchronously, with completion and **error status** reported on a shared-memory `mbarrier` ([CUDA Programming Guide 13.4, §4.18](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)).
- **Why it exists:** with ordinary peer pointers (the VMM and multicast model in [[Multi-GPU Communication - NVLink and NCCL]] and [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]), "a faulting peer load or store terminates the access or process" and the kernel cannot retry or reroute. CFT reports failures "at the program thread level" instead.
- **Who it is for:** communication library authors. NVIDIA says "CFT is only available through the CUDA Driver API and is intended for communication-library developers" ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)). Applications reach it through NCCL 2.31+'s device API ([[NCCL Device API and GPU-Initiated Networking]]) or NVSHMEM's opt-in CFT handles ([[GPU-Initiated Communication with NVSHMEM]]).
- **The three ideas to remember:**

| Idea | One line |
|---|---|
| Handle, not pointer | `(endpoint id, 64-bit offset)` names the destination; the owner can rebind memory behind it without peers re-importing |
| "try" operations | Every fabric op may fail; the thread checks a report after its barrier phase completes |
| Proxy fences | Fabric writes travel on their own memory proxy, so reading them through a normal pointer needs an explicit cross-proxy fence |

- **Where it is now (Dec 2026):** CUDA 13.5 (guide updated Oct 31, 2026) documents CFT as §4.19; NCCL 2.32.6 sizes its CFT teams from CUDA clique queries; NVSHMEM 3.8 routes eligible operations through CFT handles but explicitly without error reporting or recovery ([NVSHMEM CFT](https://docs.nvidia.com/nvshmem/api/latest/cft.html)). No public benchmarks of CFT itself had appeared as of this writing.

## ***The Problem***
---
*On a 72-GPU NVLink rack every GPU can load and store into every other GPU's memory, which is wonderful until a link, switch tray or peer goes bad: a pointer has no way to say "that didn't work".*

On NVLink, a peer write is a store instruction to an address that the driver has mapped onto another GPU's memory. That model has two limits the CUDA guide spells out ([§4.18](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)):

- **No error channel.** A store either lands or raises a fault. A fault on a peer access "terminates the access or process", so a library cannot catch it, retry the transfer or send it another way. On a single 8-GPU board that was acceptable. On multi-node NVLink (GB200 and Vera Rubin NVL72, see [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]) the fabric spans 18 compute trays and 9 switch trays, and a whole training job dying because one path failed is expensive (see [[GPU Fault Tolerance in Production]]).
- **Memory-only addressing.** A virtual address can only name memory. Anything else a fabric might expose (counters, queues, other non-memory resources) has no address to aim at.

There is a third, quieter problem: a mapped pointer is tied to one allocation. If the owner wants to resize or replace its buffer, every peer has to unmap and re-import. Elastic buffers and fault recovery both want the destination name to outlive the memory behind it.

CFT answers all three by making the destination a *resource name* plus an offset, issuing transfers as asynchronous operations whose completion carries a status, and letting the owner rebind memory behind a name that peers keep using.

## ***Foundations***
---
*Three ideas carry the rest of the note: a handle replaces a pointer, an endpoint is a bounded offset space with memory bound into it, and fabric traffic lives on its own memory proxy.*

### Pointers vs Handles

| | Peer pointer (VMM / multicast object) | CFT handle |
|---|---|---|
| Name of the destination | Virtual address mapped to a peer allocation | `(CUlogicalEndpointId, offset)` |
| Issued by | Any load/store/atomic (or `multimem.*`) | `fabric.try_*` instructions only |
| Granularity | Whatever the instruction width is | 16-byte units (except atomics) |
| Completion | Implicit; ordering by memory model | Explicit, on an `mbarrier` transaction count |
| Failure | Fault; context or process dies | Status code in the barrier report, per thread |
| Owner replaces buffer | Peers must re-map | Owner unbinds and rebinds; peers keep their id |
| Can name non-memory resources | No | Designed to (memory is the only resource type today) |

Sources: [CUDA guide §4.18](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html), [fabric_try_put](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_put.html).

### The Vocabulary

- **Logical endpoint id** (`CUlogicalEndpointId`, 32 bits): a *process-local* name. Each process reserves its own id range (`cuLogicalEndpointIdReserve`) and decides which id means which peer. Ids are not global, and "CUDA does not detect or report a mismatch" if ranks disagree on the mapping.
- **Logical endpoint:** a transport object exposing a bounded offset space (its maximum size comes from `cuLogicalEndpointGetLimits`). Memory must be **bound** into ranges of that space before operations can target them.
- **Unicast endpoint:** one owner device holds the bound memory; peers import it under their own ids. "Imported unicast endpoints cannot be bound to any memory", so only the owner binds ([driver API](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html)).
- **Multicast endpoint:** one replica per team member at each offset. Every process adds its device (`cuLogicalEndpointAddDevice`), membership is permanent, and "all devices must be added to the multicast logical endpoint before any memory can be bound".
- **Alias:** one endpoint can sit behind several ids; all reach the same destination.
- **Clique:** a dynamic group of GPUs mutually reachable at a given capability (`CU_CLIQUE_TYPE_UNICAST_LOGICAL_ENDPOINT`, `CU_CLIQUE_TYPE_MULTICAST_LOGICAL_ENDPOINT`). Importing onto a device outside the exporter's clique fails.
- **Counted operation:** a put that also bumps a byte counter at the destination, so the receiver polls one counter instead of waiting for a separate flag message.

### Three Proxies

The PTX memory model splits memory traffic into *proxies*: paths that are not ordered with each other unless you fence (see [[CUDA Memory Model and Atomics]] and [[TMA and Asynchronous Copies]]). A fabric operation touches three:

| Proxy | What uses it in a CFT operation |
|---|---|
| **Fabric proxy** | The remote read or write itself |
| **Async proxy** | Reading the shared-memory source of a put (as with TMA) |
| **Generic proxy** | `mbarrier` updates and any ordinary pointer access to the same memory |

In plain English: the fabric engine does not see your shared-memory writes unless you fence first, and your later pointer reads do not see fabric writes unless you fence again. Getting these fences wrong is a silent data race, not an error.

## ***How We Got Here***
---
*NVLink peer access grew from one board to a 72-GPU rack in seven years without changing its programming model. CFT, in 2026, is the first model built for a fabric big enough to fail in pieces.*

| Date | Step | What it added |
|---|---|---|
| 2016 to 2020 | NVLink peer access, `cudaIpc*`, then the VMM API (`cuMemCreate`/`cuMemMap`) | Pointers into another GPU's memory, within a node |
| 2022 to 2024 | NVLink SHARP multicast objects; fabric handles and IMEX for multi-node NVLink | Pointers across nodes in one NVLink domain (GH200 NVL32, GB200 NVL72); see [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] |
| 2025 | NCCL symmetric memory and device API (LSA, multimem, GIN) | Kernels that communicate, still through pointers on NVLink; see [[NCCL Device API and GPU-Initiated Networking]] |
| May 2026 | CUDA 13.3: `cuLogicalEndpoint*` driver API, `fabric.try_*` in PTX ISA 9.3 | Handle-based transport with per-operation status; "Enabling support for unicast logical endpoints requires Fabric Manager 610 or later" ([13.3 notes](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-toolkit-release-notes/index.html)) |
| Jun 2026 | NVSHMEM 3.7.0 | "experimental logical endpoint and CFT handle support for fabric-PTX unicast communication" ([roadmap](https://github.com/NVIDIA/nvshmem/issues/95)) |
| 2026 | NCCL 2.31 | "CFT host and device APIs for registering window memory with CUDA logical endpoints" and device-side Put, Get, Red and NVLS operations, on Blackwell with CUDA 13.3+ ([2.31.2 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-31-2.html)) |
| Sep 2026 | CUDA 13.4: CFT "enhanced for handle-based fabric programming"; `CU_DEVICE_ATTRIBUTE_LOGICAL_ENDPOINT_SUPPORTED_HANDLE_TYPES`; clique queries; most `try_pullred` variants in PTX ISA 9.4 | Atomics and clique discovery (NVSHMEM needs 13.4 for both); NCCL 2.32.3 adds counted writes ([13.4 notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html); [2.32.3 notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html)) |
| Sep 2026 | NVSHMEM 3.8 | Multicast logical endpoints for NVLS fcollect and reductions (see [[GPU-Initiated Communication with NVSHMEM]]) |
| Oct to Dec 2026 | CUDA 13.5 guide (§4.19); NCCL 2.32.6 | NCCL CFT teams "require and use CUDA logical-endpoint clique information to determine unicast and multicast team sizes" ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)) |

## ***How It Works***
---
*The host builds and shares endpoints once; the kernel then stages data in shared memory, issues fabric operations, submits them, waits on an mbarrier and reads a status. Everything else is ordering rules.*

```mermaid
sequenceDiagram
    participant O as Owner process (rank r)
    participant D as CUDA driver / IMEX
    participant P as Peer process (rank s)
    O->>D: cuLogicalEndpointIdReserve(&base, nRanks)
    O->>D: cuLogicalEndpointCreate(base + r, &prop)
    O->>D: poll cuLogicalEndpointQuery until ready
    O->>D: cuLogicalEndpointBindMem(base + r, dev, 0, fabricMem, 0, size, 0)
    O->>D: cuLogicalEndpointExport(&handle, base + r, FABRIC)
    O->>P: send handle (MPI, sockets, any IPC)
    P->>D: cuLogicalEndpointImport(base' + r, &handle, FABRIC)
    P->>D: poll cuLogicalEndpointQuery
    Note over O,P: barrier: nobody issues fabric ops until every destination is bound
    P->>O: fabric.try_put [base' + r, offset] (from a kernel)
```

### Host Side: Reserve, Create, Export, Import, Bind

The guide's example, trimmed ([§4.18.5 to 4.18.8](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)):

```cpp
CUlogicalEndpointId leId = 0;
cuLogicalEndpointIdReserve(&leId, (uint32_t)numRanks);

CUlogicalEndpointProp p{};
p.type           = CU_LOGICAL_ENDPOINT_TYPE_UNICAST;
p.unicast        = {.device = cuDevice};
p.ipcHandleTypes = CU_LOGICAL_ENDPOINT_IPC_HANDLE_TYPE_FABRIC;
p.flags          = useCounted ? CU_LOGICAL_ENDPOINT_FLAG_COUNTED_OPS
                              : CU_LOGICAL_ENDPOINT_FLAG_NONE;
cuLogicalEndpointCreate(leId + myRank, &p);

CUlogicalEndpointFabricHandle mine, theirs;
cuLogicalEndpointExport(&mine, leId + myRank, CU_LOGICAL_ENDPOINT_IPC_HANDLE_TYPE_FABRIC);
MPI_Sendrecv(&mine, sizeof mine, MPI_BYTE, recvRank, 0,
             &theirs, sizeof theirs, MPI_BYTE, sendRank, 0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
cuLogicalEndpointImport(leId + sendRank, &theirs, CU_LOGICAL_ENDPOINT_IPC_HANDLE_TYPE_FABRIC);

cuLogicalEndpointBindMem(leId + myRank, cuDevice, 0, exportHandle, 0, exportSize, 0);
MPI_Barrier(MPI_COMM_WORLD);
```

Line by line:

- **`IdReserve`** takes a block of `numRanks` ids. The example uses the convention "id `leId + k` means rank k's endpoint", which every rank must follow because CUDA will not check it.
- **The `prop` struct** says: unicast, owned by this GPU, shareable through fabric IPC handles, and (optionally) able to carry counted operations.
- **`Create`** is non-blocking. Before binding or issuing operations, the program polls `cuLogicalEndpointQuery` until it reports the endpoint constructed; binding earlier returns `CUDA_ERROR_INVALID_VALUE`.
- **`Export` / `Sendrecv` / `Import`** pass a small opaque handle around a ring, the same pattern as fabric memory handles. Crossing processes or nodes needs "the NVIDIA IMEX daemon to be running and IMEX channels to be configured". Import does not map the owner's memory; it only gives the peer a local id for the endpoint.
- **`BindMem`** attaches the owner's allocation at endpoint offset 0. The memory must be externally shareable (`cuMemCreate` with `CU_MEM_HANDLE_TYPE_FABRIC`) and sized to the bind alignment from `cuLogicalEndpointGetLimits`. `cuLogicalEndpointBindAddr` does the same from a mapped virtual address.
- **The barrier** matters: "No rank may issue an operation until every destination has been bound."

### Device Side: The Five Fabric Instructions

Exposed in C++ through `cuda::ptx` in libcu++ ([CCCL docs](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_put.html)):

| Instruction | Direction | Unit | Notes |
|---|---|---|---|
| `fabric_try_put` | shared memory → remote | 16 B | Variants: `_cp_mask` (16-bit byte mask per 16-byte word), `_counted`, and `_multimem` forms of each |
| `fabric_try_get` | remote → shared memory | 16 B | |
| `fabric_try_red` | shared memory → remote, reduced | 16 B | Reduction applied at the destination; `_counted`, `_multimem` and multimem-counted forms; and, or, xor on b32/b64, min and max on integer and f16/bf16 types ([fabric_try_red](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_red.html)) |
| `fabric_try_pullred` | multicast replicas → shared memory, reduced | 16 B | Warp-collective (all 32 lanes, mask `0xFFFFFFFF`); and, xor, or on b32/b64; min, max on u32/s32/u64/s64/f16/bf16; add on u32/u64/f16/bf16/f32; `add.acc::f32` for f16/bf16 inputs |
| `fabric_try_atom` | remote read-modify-write | not 16 B | Returns the old value; CUDA 13.4+ |

All are `relaxed`, `sys`-scoped and asynchronous, and the put's source must be CTA shared memory (`.src = shared::cta`). Sources and destination offsets must be 16-byte aligned. The guide warns that 13.3's "performance of the `fabric.try_pullred` instruction is suboptimal" ([13.3 notes](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-toolkit-release-notes/index.html)); [pullred](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_pullred.html) lists most variants under PTX ISA 9.4.

The PTX for a basic put reads:

```
fabric.try_put.async.shared::cta.mbarrier::complete_tx::16B.mbarrier::report::fabric.relaxed.sys.b128
    [dstLeId, dstDataOff], [srcMem], size, [smem_bar];
```

In words: asynchronously put `size` bytes from shared memory to offset `dstDataOff` of endpoint `dstLeId`, decrement the barrier's transaction count once per 16 bytes delivered, and report fabric status on that same barrier.

### Completion and Per-Thread Error Status

```mermaid
flowchart TD
    A["Stage data in shared memory"] --> B["fence_proxy_async(shared)"]
    B --> C["fabric_try_put(..., &bar)"]
    C --> D["fabric_submit()"]
    D --> E["mbarrier_arrive_expect_tx(&bar, bytes / 16)"]
    E --> F{"try_wait.parity<br/>phase complete?"}
    F -- "no" --> F
    F -- "yes" --> G{"report predicate set?"}
    G -- "no" --> H["Success: reuse buffer,<br/>fence before pointer reads"]
    G -- "yes" --> I["cudaFabricOpErrorStatusCount / Get"]
    I --> J["Library decides: retry, reroute,<br/>mark peer dead, or abort"]
```

The guide's kernel, trimmed (helpers for the timeout loop and the report-returning wait are not shown on the page):

```cpp
__shared__ uint64_t putBar;
cuda::ptx::mbarrier_init(cuda::ptx::layout_v1, &putBar, 1);

cuda::ptx::fence_proxy_async(cuda::ptx::space_shared);
cuda::ptx::fabric_try_put(cuda::ptx::space_shared, cuda::ptx::sem_relaxed,
                          cuda::ptx::scope_sys, putLeId, offset, smemBuf,
                          CHUNK, &putBar);
cuda::ptx::fabric_submit();
cuda::ptx::mbarrier_arrive_expect_tx(cuda::ptx::sem_relaxed, cuda::ptx::scope_cta,
                                     cuda::ptx::space_shared, &putBar, CHUNK / 16);
bool seen = false; uint8_t report = 0;
while (!mbarrierTryWaitParityWithReport(cuda::ptx::mbarrier_phase_primary,
          cuda::ptx::sem_relaxed, cuda::ptx::scope_cta, seen, report, &putBar, 0)) {}
if (seen) reportFabricError(&report, offset);
```

- **`mbarrier_init(layout_v1, …, 1)`** creates a barrier in the new layout that has room for a status field; the guide says the barrier "must be initialized with `cuda::ptx::layout_v1` to carry status". One thread will arrive.
- **`fence_proxy_async`** makes the shared-memory writes that staged `smemBuf` visible to the async proxy that the put reads through. Skip it and the put may send stale bytes.
- **`fabric_try_put`** queues the transfer. Nothing has moved yet, and "try" means it may fail.
- **`fabric_submit`** lets queued operations make progress; "each fabric operation must be submitted before the barrier phase that tracks its completion advances".
- **`arrive_expect_tx`** tells the barrier to expect `CHUNK / 16` transactions; each 16-byte delivery counts one down.
- **The wait loop** spins until the phase flips. Only then are the report outputs valid.
- **`reportFabricError`** decodes the status with `cudaFabricOpErrorStatusCount(report, cudaFabricOpStatusSourceMbarrierV1, &n)` and then `cudaFabricOpErrorStatusGet(…, i, &info)` for each of the `n` errors ([runtime API](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/cuda_runtime_api/group__CUDART__FABRIC.html)). The page shows the decoded value as an integer status; the enum's meanings are not spelled out on that page.

Two rules that are easy to miss:

- "Observing that every destination location has been written does not indicate that the operation completed successfully." The barrier status is the only success signal.
- A program "must wait on every outstanding fabric operation before its grid exits", and a `layout::v1` barrier "holds its arrival count in a 9-bit field, so the count is capped at 511" arriving threads per phase.

### Counting Transactions: A Worked Example

*The barrier counts bytes delivered, but in different units for different operations, and the count has a ceiling.*

From the guide: a put decrements the transaction count by 1 per 16 bytes; a get or pullred by 1 per byte. So the expected count for an operation of $S$ bytes is

$$
\text{tx}_{\text{put}} = \frac{S}{16}, \qquad \text{tx}_{\text{get}} = S
$$

*In plain English: the same 4 KiB costs 256 "ticks" as a put but 4,096 as a get.*

| Operation | Size | Expected tx |
|---|---|---|
| put | 4 KiB | 4096 / 16 = 256 |
| get | 4 KiB | 4,096 |
| put | 16 MiB | 1,048,576 = $2^{20}$ |
| get | 1 MiB | 1,048,576 = $2^{20}$ |

NCCL's `ncclCft` object can track "up to 16MB of non-fetching CFT operations" and 1 MB of fetching ones ([NCCL device CFT](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/api/device_cft.html)). Both limits sit at about $2^{20}$ transactions, the same size as the PTX `mbarrier` transaction-count range (just under $2^{20}$ either way). That link is this note's inference, not something NCCL states.

Is 16 MB in flight enough to keep a link busy? By Little's law, bytes in flight $= \beta \times \alpha$. A Blackwell GPU has 1.8 TB/s of NVLink 5, 900 GB/s each way. Assuming, purely for illustration, $\alpha = 2\ \mu s$ from issue to completion across the switch:

$$
900 \times 10^{9}\ \text{B/s} \times 2 \times 10^{-6}\ \text{s} = 1.8\ \text{MB}
$$

That is about 440 chunks of 4 KiB, far under the 16 MB cap, so one CTA's tracker is not the limit; issue rate and shared-memory staging space are. On Vera Rubin's 3 TB/s NVLink 6 (1.5 TB/s each way) the same assumption gives 3 MB.

### Ordering: Fences Between Proxies

Barrier completion tells you the transfer finished. It does *not* order the fabric-proxy writes against later generic-proxy (pointer) loads of the same memory. The guide's message-passing pattern:

```cpp
// Sender
fabric_try_put(... data ...);
cuda::ptx::fence_proxy_generic_fabric_alias(cuda::ptx::sem_release /*, ... */);
fabric_try_put(... flag ...);

// Receiver
while (cuda::atomic_ref<int, cuda::thread_scope_system>(flag).load() == 0) {}
cuda::ptx::fence_proxy_generic_fabric_alias(cuda::ptx::sem_acquire /*, ... */);
use(data);   // ordinary pointer read, now ordered after the fabric write
```

- The sender's **release fence** keeps the flag put from overtaking the data put.
- The receiver spins on the flag with a **system-scope atomic**, because the flag was written by another GPU.
- The receiver's **acquire fence** orders the fabric-proxy write before its generic-proxy read of `data`.

NCCL wraps the same idea as `ncclMemFence(coop, order, ncclMemProxyType::Fabric, ncclMemProxyType::Generic, ncclMemFenceScope::Sys)` ([NCCL CFT usage](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html)). These rules are a new case for the tools in [[GPU Memory Model Testing and Verification]].

### Counted Puts

A counted put adds a destination counter offset: `fabric_try_put_counted(…, putLeId, dataOffset, counterOffset, smemBuf, size, &bar)`. The counter grows by the bytes written, and the receiver waits until it reaches the expected total. Requirements: the endpoint flag `CU_LOGICAL_ENDPOINT_FLAG_COUNTED_OPS`, a device that reports counted-op support, and a counter "aligned to a 256-byte boundary in endpoint memory".

What it saves is the *ordering step*, not bytes. A data-fence-flag message needs two fabric operations with a release fence between them; a counted message is one operation. On a DeepEP-style dispatch message of 14,352 bytes (one BF16 token of hidden size 7,168 plus metadata, from [[NCCL Device API and GPU-Initiated Networking]]) the 16-byte flag is about 0.1% of the bytes, so bandwidth barely changes; latency and issue slots are what improve. NCCL's own guidance: keep counters 256-byte aligned and no more than 32 active per GPU, and remember that the receiver still needs a fence between reading the counter and reading the data.

The catch is recovery. The CUDA 13.5 guide notes that counted operations are non-idempotent: "It is not possible to simply replay a counted operation" ([CUDA guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)). If a counted put fails part way, the counter may already include some bytes, so a blind retry over-counts.

### Cliques and Multicast Endpoints

`cuDeviceGetCliqueCount` and `cuDeviceGetCliqueInfo` report which GPUs can reach each other for unicast or multicast endpoints, and device attributes (`CU_DEVICE_ATTRIBUTE_LOGICAL_ENDPOINT_*`) report support for unicast, multicast, handle types, counted ops and owner access. A clique is *dynamic*: it describes reachability now, which can shrink after a failure. NCCL 2.32.6 sizes its CFT teams from this clique information; NVSHMEM needs CUDA 13.4 for "CUDA fabric-clique discovery" ([NVSHMEM CFT](https://docs.nvidia.com/nvshmem/api/latest/cft.html)).

A multicast endpoint is the handle-based counterpart of an NVLink SHARP multicast object: `fabric_try_put_multimem` writes all replicas, `fabric_try_red_multimem` reduces into them, and `fabric_try_pullred` reduces across replicas into the caller's shared memory, as a warp. Every member must `cuLogicalEndpointAddDevice` before any memory is bound.

### What To Do With an Error: Retry and Reroute

CUDA reports; it does not recover. The guide says the application "can retry, reroute, or take other recovery action instead of faulting the process", and its example only prints the decoded errors. NVIDIA's 13.4 announcement frames the same promise: CFT "reports completion and error status so applications can detect, retry, or reroute failed fabric transfers" ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)).

What a status means in practice depends on what the hardware already absorbed. NVLink 6 corrects bit errors with forward error correction and replays packets with physical-layer retry in under a millisecond, before software sees anything ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/how-nvidia-nvlink-6-delivers-multi-layer-resiliency-for-ai-factories/)). A CFT error is therefore what is left after link-level recovery gave up.

Recovery options a library can build, none of which CUDA or NCCL documents as a ready-made policy (this list is the note's synthesis):

| Option | Works for | Caveat |
|---|---|---|
| Retry the same op | Plain put, get, red into a buffer the receiver has not consumed | Not counted puts; red retried after a partial apply can double-add |
| Retry from a clean slot | Counted puts and reductions | Needs a protocol: new buffer or counter, sequence numbers, receiver discards the old one |
| Reroute through another path | A peer still reachable over the network (GIN) or via an intermediate GPU | Library must keep a second transport set up; re-check cliques first |
| Shrink the group | Peer gone for good | Matches NCCL's communicator shrink and abort (see [[Multi-GPU Communication - NVLink and NCCL]] and [[GPU Fault Tolerance in Production]]) |
| Abort cleanly | Anything else | Still better than a context-killing fault: the host can checkpoint or rebuild |

The owner-side rebind feature helps here: after moving a buffer, the owner rebinds it under the same endpoint and offsets, and peers' ids stay valid without a new import.

### How NCCL Uses It

NCCL 2.31+ exposes CFT inside its device API ([usage](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html), [API](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/api/device_cft.html)):

```cpp
// host
reqs.cftCaps = NCCL_CFT;                 // | NCCL_CFT_MULTIMEM for multicast
reqs.cftBarrierCount = nCTAs;
ncclDevCommCreate(comm, &reqs, &devComm);
ncclCommWindowRegister(comm, buf, size, &win,
                       NCCL_WIN_COLL_SYMMETRIC | NCCL_WIN_CFT_COUNTED);

// device
__shared__ ncclCftSmem cftSmem;
ncclCft<ncclCoopCta> cft{coop, cftSmem};
ncclTeam team = ncclTeamCft(devComm);
ncclGetCftLeInfo(win, byteOffset, peer, team, devComm, &leId, &leOffset);
cft.putCounted(coop, leId, leOffset, counterOffset, smem, bytes);
cft.submit(coop);
bool bad; uint32_t code;
cft.flush(coop, &bad, &code);            // waits; reports a decodable error code
```

- **`cftCaps`** asks for CFT on every rank; "if a communicator cannot provide the requested CFT capability on all ranks, `ncclDevCommCreate()` fails".
- **`NCCL_WIN_CFT_COUNTED`** registers a window whose memory can carry counters.
- **`ncclGetCftLeInfo`** turns (window, offset, peer) into the endpoint id and offset this process uses for that peer, hiding the id bookkeeping.
- **`putCounted` / `submit` / `flush`** mirror the raw sequence; `flushSmem` waits only until source buffers can be reused; `flush` reports errors through `hasReport` and a code "that can be decoded via the `cudaFabricOpErrorStatusGet/Count`".
- The receiver calls `cft.waitCounted(coop, cuda::memory_order_acquire, ncclMemProxyType::Generic, counterPtr, bytes, nullptr)`, which handles ordering and abort or timeout checks.
- Barriers use `ncclCftBarrierSession`; `pullRed` requires a warp coop.

### How NVSHMEM Uses It

NVSHMEM keeps its API unchanged: "CFT handle support does not add new put, get, atomic, signal, collective, or tile APIs". It translates symmetric addresses into endpoint handles internally when it is built with `NVSHMEM_CFT_HANDLES_SUPPORT=ON` and run with `NVSHMEM_ENABLE_LOGICAL_ENDPOINT=1` and `NVSHMEM_TMA_POLICY=ENABLE` ([NVSHMEM CFT](https://docs.nvidia.com/nvshmem/api/latest/cft.html)):

- **Eligible:** cooperative warp and block put/get, supported atomics and SET signals, unicast tile put/get, NVLS tile and non-tile collectives, scalar `p`. Single-thread bulk put/get and scalar `g` stay on the old paths.
- **Needs:** SM100+, CUDA 13.3+ (13.4+ for atomics and cliques), donated CTA shared memory (`nvshmemx_ask_smem`), 16-byte alignment.
- **Gives up:** "CFT handles do not provide fabric error reporting or recovery", and "EGM and static or non-VMM memory are not supported for logical endpoints".

So in NVSHMEM, CFT today is a reachability and scaling path (it works where pointer mapping is unavailable or limited on MNNVL), not a fault-tolerance one.

### Teardown Order

The guide gives an order that guarantees no peer is still sending into memory being freed: synchronize streams and barrier across ranks; destroy imported ids; unbind, destroy the owned endpoint, release the id range; then `cuMemUnmap`, `cuMemRelease`, `cuMemAddressFree`. "Freeing an allocation while it is bound is not permitted."

## ***Where It Is Now***
---
*As of December 2026, CFT is a documented, library-facing feature on Blackwell and Rubin with support in NCCL and NVSHMEM, but the error channel it exists for is only partly wired into the libraries, and nobody has published performance numbers.*

- **CUDA.** The 13.5 Programming Guide (updated Oct 31, 2026) carries CFT as §4.19, including the non-idempotence warning for counted operations ([guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)). 13.4's notes warn that fabric attributes "may report that fabric handles are unsupported if IMEX channels are incorrectly configured" ([13.4 notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)). An open 13.3 known issue: with memory bound to an endpoint, "pointer access to that allocation from multiple GPUs within the same process might not work correctly".
- **Hardware.** PTX targets `sm_100` and later, so B200/GB200, B300 and Rubin (`sm_107`); see [[Blackwell Architecture]] and [[Vera Rubin Architecture]]. Unicast endpoints need Fabric Manager 610+.
- **NCCL.** 2.31 added CFT; 2.32.3 counted writes and waits; 2.32.6 clique-sized teams and a fix for multicast counted writes "silently skipping memory binding, which could lead to hangs" ([2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)). CFT is a device-API module for custom kernels; NCCL's standard collectives are not documented as running on it.
- **NVSHMEM.** 3.8 routes eligible operations through CFT handles, opt-in and without error reporting; its Q3 2026 roadmap item was to "complete Compute Fabric Transport enablement and validation" ([roadmap](https://github.com/NVIDIA/nvshmem/issues/95)).
- **Applications.** A vLLM pull request adds a `flashinfer_cft_counted_write` MoE all-to-all backend (sm_100+, CUDA 13.4+), with no benchmarks attached and hardware tests not shown running ([vLLM PR 57073](https://github.com/vllm-project/vllm/pull/57073)); see [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] and [[Expert Parallelism and MoE Serving]].
- **Measurements.** No public latency or bandwidth study of CFT versus pointer peer access was found as of Dec 2026.
- **AMD.** No CFT equivalent; RCCL's docs site mirrors NCCL's CFT pages without AMD-specific text (see [[NCCL Device API and GPU-Initiated Networking]]).

## ***Trade-offs & Open Problems***
---
*CFT trades the simplicity of a pointer for a failure model. Whether that trade pays depends on libraries actually doing something with the errors.*

- **Recovery is all yours.** CUDA hands back a status code and stops. Safe retry needs idempotent protocols, and counted puts and reductions are not idempotent. Expect every library to grow its own sequencing scheme.
- **Fence discipline.** Three proxies, two fences, and no runtime error when you forget one. Kernels that mix CFT writes with pointer reads (as message passing must) are a fertile ground for silent races.
- **Shared-memory staging.** Puts read from and gets write to CTA shared memory, so bandwidth competes with the kernel's own tiles for shared-memory capacity, and NVSHMEM needs donated shared memory to use CFT at all.
- **16-byte granularity.** Small, odd-sized messages need padding or byte masks (`cp_mask`).
- **Id bookkeeping.** Ids are process-local and unchecked; a mismatch writes to the wrong peer without any error.
- **Partial adoption.** NVSHMEM's CFT path drops error reporting; NCCL exposes errors but only to custom device-API kernels. Whether CFT's errors ever reach default collectives (and so ordinary PyTorch jobs) is open (see [[GPU Fault Tolerance in Production]]).
- **Non-memory resources.** The design names resources, not memory, but memory is the only resource type today. What else will sit behind an endpoint is unannounced.
- **Lock-in.** NVLink, Blackwell or newer, Driver API only, IMEX for cross-process use. No portable or AMD counterpart was found as of Dec 2026.

## ***Resources***
---
*Primary docs first: the CUDA guide chapter and driver API define the model, the NCCL and NVSHMEM pages show how it is used.*

**CUDA**
- [CUDA Programming Guide 13.4, §4.18 Compute Fabric Transport](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html): concepts, full host and device examples, fences, teardown.
- [CUDA Programming Guide 13.5, §4.19](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/compute-fabric-transport.html): current version, counted-op replay warning.
- [Driver API: Logical Endpoint](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html) and [Runtime API: fabric error status](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/cuda_runtime_api/group__CUDART__FABRIC.html).
- libcu++ `cuda::ptx` pages: [fabric_try_put](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_put.html), [fabric_try_red](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_red.html), [fabric_try_pullred](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/fabric_try_pullred.html).
- Release notes: [CUDA 13.3](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-toolkit-release-notes/index.html), [CUDA 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html); [CUDA 13.4 announcement](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/) (Sep 2026).

**Libraries**
- [NCCL: Compute Fabric Transport](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/cft.html) and [Device API: CFT](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/api/device_cft.html) (2.32.6).
- NCCL release notes: [2.31.2](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-31-2.html), [2.32.3](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2323/release-notes/rel_2-32-3.html), [2.32.6](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html).
- [NVSHMEM: Using CFT handles](https://docs.nvidia.com/nvshmem/api/latest/cft.html) and the [NVSHMEM Q3 2026 roadmap](https://github.com/NVIDIA/nvshmem/issues/95).

**Context**
- [How NVLink 6 delivers multi-layer resiliency](https://developer.nvidia.com/blog/how-nvidia-nvlink-6-delivers-multi-layer-resiliency-for-ai-factories/): NVIDIA, Sep 2026; FEC, link retry, switch failover, software recovery times.
- [vLLM PR 57073](https://github.com/vllm-project/vllm/pull/57073): CFT counted-write MoE all-to-all backend scaffolding.

## ***Related Notes***
---
*CFT sits beside pointer-based NVLink sharing, under NCCL's and NVSHMEM's device APIs, and leans on the memory model and mbarrier machinery from TMA.*

- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Fabric handles, IMEX channels and multi-node NVLink, the pointer-based model CFT complements.
- [[NCCL Device API and GPU-Initiated Networking]] — NCCL's `ncclCft` module alongside LSA, multimem and GIN.
- [[GPU-Initiated Communication with NVSHMEM]] — NVSHMEM's opt-in CFT handle path.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch, VMM peer mapping and multicast objects.
- [[TMA and Asynchronous Copies]] — `mbarrier` transaction counts and the async proxy that fabric puts reuse.
- [[CUDA Memory Model and Atomics]] — Scopes, proxies and the fences CFT adds.
- [[GPU Memory Model Testing and Verification]] — Where new cross-proxy rules get checked.
- [[GPU Fault Tolerance in Production]] — Fabric failures at scale and the recovery tools CFT's error channel could feed.
- [[Symmetric Memory Programming in PyTorch]] — Symmetric buffers with NCCL and NVSHMEM backends.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Dispatch and combine kernels that counted puts target.
- [[Expert Parallelism and MoE Serving]] — The serving systems behind MoE all-to-all.
- [[Blackwell Architecture]] — `sm_100`, the first target for fabric instructions.
- [[Vera Rubin Architecture]] — NVLink 6 at 3 TB/s per GPU.
- [[Coherent CPU-GPU Superchips]] — Grace and Vera platforms on the same NVLink fabric.
- [[PTX and SASS]] — Where the `fabric.try_*` instructions are defined.
- [[Forward Progress and Inter-Block Synchronization]] — Why spinning on a flag or counter needs co-resident CTAs.
- [[GPU Cluster Infrastructure]] — Fabrics and failure domains at cluster scale.
- [[RDMA and Datacenter Transports]] — One-sided puts and completion queues on the network side, the closest analogy to CFT's model.
- [[Collective Communication]] — The algorithms built on top of these transports.
