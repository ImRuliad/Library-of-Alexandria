---
aliases:
  - UCX
  - UCXX
  - Unified Communication X
  - UCX-Py
  - libucxx
tags:
  - gpu-programming
  - multi-gpu
  - ucx
  - ucxx
  - rdma
  - networking
  - point-to-point
status: complete
sources:
  - https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf
  - https://openucx.readthedocs.io/en/master/faq.html
  - https://openucx.readthedocs.io/en/master/api.html
  - https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support
  - https://newreleases.io/project/github/openucx/ucx/release/1.20.0
  - https://newreleases.io/project/github/openucx/ucx/release/v1.21.0
  - https://newreleases.io/project/github/openucx/ucx/release/v1.22.0
  - https://newreleases.io/project/github/openucx/ucx/release/v1.23.0
  - https://docs.nvidia.com/doca/archive/doca-v2.0.2/pdf/ucx-programming-guide.pdf
  - https://networking-docs.nvidia.com/hpcxum/223/unified-communication-x-framework-library
  - https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html
  - https://docs.rapids.ai/api/ucxx/stable/configuration/
  - https://docs.rapids.ai/api/ucxx/nightly/api/
  - https://docs.nvidia.com/datascience/notices/rsn0050/
  - https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/what-is-hipUCXX.html
  - https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/reference/cpp_api/async_delayed_submission.html
  - https://docs.nvidia.com/dask-cuda/latest/ucx/
  - https://docs.rapids.ai/api/librapidsmpf/stable/communicator_2ucxx_8hpp_source
  - https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html
  - https://arxiv.org/pdf/2606.24647
  - https://docs.nvidia.com/dynamo/latest/additional-resources/tensor-rt-llm-details/kv-cache-transfer
  - https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/communicators.html
  - https://arxiv.org/pdf/2602.19084
  - https://www.queensu.ca/academia/afsahi/pprl/papers/ExHET-2024.pdf
  - https://arxiv.org/html/2511.15076v2
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Layers - UCS, UCT, UCP|Three Layers: UCS, UCT, UCP]]
    - [[#Objects and Progress|Objects and Progress]]
    - [[#Four Ways to Talk|Four Ways to Talk]]
    - [[#Transports|Transports]]
    - [[#Eager vs Rendezvous|Eager vs Rendezvous]]
    - [[#A Cost Model for the Threshold|A Cost Model for the Threshold]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Choosing a Path for a GPU Buffer|Choosing a Path for a GPU Buffer]]
    - [[#Rendezvous Step by Step|Rendezvous Step by Step]]
    - [[#Active Messages in C|Active Messages in C]]
    - [[#UCXX - C++ and Python on Top|UCXX: C++ and Python on Top]]
    - [[#Tuning Knobs|Tuning Knobs]]
    - [[#Why Query Engines Pick UCX over NCCL|Why Query Engines Pick UCX over NCCL]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*UCX is the point-to-point messaging layer under Open MPI, Dask, Spark RAPIDS, GPU Presto and NIXL. You hand it a host or GPU pointer and a peer, and it picks NVLink, RDMA, shared memory or TCP for you; UCXX is the RAPIDS C++ and Python wrapper on top.*

- **What it is:** Unified Communication X, an open-source communication framework from a 2015 consortium of ORNL, Mellanox, NVIDIA, IBM and the University of Tennessee. Three layers: UCS (services), UCT (thin hardware transports) and UCP (protocols: tag matching, active messages, streams, RMA) ([Shamis et al., HOTI 2015](https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf)).
- **Why GPU people care:** "GPU memory pointers can be passed to UCX the same way host pointers are"; UCX detects the memory type and moves it with `cuda_copy`, `cuda_ipc` (NVLink or PCIe peer-to-peer inside a node), `gdr_copy` (small messages) or GPUDirect RDMA across nodes ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)).
- **How it moves bytes:** small messages go **eager** (data travels with the header); large ones go **rendezvous** (a handshake, then one zero-copy RDMA read or write straight between the two buffers).
- **UCXX:** RAPIDS' successor to UCX-Py: a C++ RAII library (`libucxx`), an `asyncio` Python API and a Dask backend. UCX-Py's last release was RAPIDS 25.08 ([RSN 50](https://docs.nvidia.com/datascience/notices/rsn0050/)).
- **Where it is now (Dec 2026):** UCX 1.23.0 (Nov 19, 2026) adds topology-aware GPU-to-NIC assignment and Vera Rubin tuning, on top of a GPU **device API** (GDAKI, kernels issuing network operations) that arrived in 1.20 ([1.23.0](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0), [1.20.0](https://newreleases.io/project/github/openucx/ucx/release/1.20.0)). UCX is NIXL's default backend for KV-cache transfer ([Dynamo docs](https://docs.nvidia.com/dynamo/latest/additional-resources/tensor-rt-llm-details/kv-cache-transfer)).
- **The catch:** UCX is host-driven (a CPU thread must keep calling progress), has no collectives of its own (that is UCC or NCCL), and its auto-tuning is good but not always right, so GPU deployments still carry a list of `UCX_*` environment variables.

## ***The Problem***
---
*NCCL is built for a fixed group of GPUs that all do the same collective at the same time. A database exchange, a Dask task graph or a KV-cache handoff is the opposite: irregular messages between whichever two processes need to talk, some in host memory and some in GPU memory, over whatever link happens to join them.*

Before UCX, each library that wanted fast messaging wrote its own glue to every network: InfiniBand verbs, Cray uGNI, shared memory, TCP. The HOTI paper calls this "a significant amount of duplicated efforts" ([Shamis et al.](https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf)). GPUs multiplied the problem, because each pair of buffers can sit on a different path:

| Sender buffer | Receiver buffer | Best path | Glue you would write by hand |
|---|---|---|---|
| GPU 0 | GPU 1, same node, NVLink | Peer-to-peer copy over NVLink | CUDA IPC handles, a handle cache, copy streams |
| GPU 0 | GPU 1, same node, no P2P | Stage through host memory | Pinned bounce buffers, pipelining |
| GPU, node A | GPU, node B | GPUDirect RDMA ([[GPUDirect RDMA and Storage]]) | Verbs, memory registration, rkeys, a handshake |
| GPU, node A | Host, node B | RDMA into host memory | Same, different memory type |
| Anything | Anything, Ethernet-only cluster | TCP, with host staging for GPU data | Sockets plus copies |

NCCL solves part of this for collectives, but its model is a **communicator**: an ID that "has to be broadcast to all participating threads and processes using any CPU communication system," and that every rank then joins ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/communicators.html)). Point-to-point `ncclSend`/`ncclRecv` name a peer and carry no tag. That fits a training job. It does not fit a query engine whose workers come and go, whose messages carry headers that decide where the payload goes, and whose metadata lives on the CPU. UCX gives one API for all of these paths and lets the library pick.

## ***Foundations***
---
*Learn the three layers, the worker-endpoint-progress model, the four messaging styles, and the eager/rendezvous split. Everything GPU-specific is a choice inside those.*

### Three Layers - UCS, UCT, UCP

```mermaid
block-beta
  columns 1
  app["Applications: Open MPI, MPICH, UCC, Dask (UCXX), Spark RAPIDS, Velox, NIXL, RapidsMPF"]
  ucp["UCP: protocols, tag matching, active messages, streams, RMA, atomics, wireup, multi-rail"]
  uct["UCT: transports, short / bcopy / zcopy sends, put, get, atomics (rc, dc, ud, tcp, sm, cuda_copy, cuda_ipc, gdr_copy, rocm, GDAKI)"]
  ucs["UCS: services, memory pools, data structures, config, topology"]
  drv["Vendor drivers: verbs, CUDA driver, ROCm, kernel sockets"]
```

| Layer | Job | Who calls it |
|---|---|---|
| **UCS** | Portable utilities: atomics, memory pools and allocators with hooks, data structures | UCX itself |
| **UCT** | One thin wrapper per transport. Exposes three send flavors: **short** (tiny payload written inline), **bcopy** (copied through a bounce buffer), **zcopy** (zero-copy from registered memory) | Libraries that want raw control over one transport |
| **UCP** | Picks transports, fragments messages, uses several rails, implements tag matching, active messages, streams, RMA and atomics | Almost everyone |

Sources: [Shamis et al.](https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf), [UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html). The FAQ stresses that "UCX is not a driver": it relies on vendor drivers such as verbs and CUDA.

### Objects and Progress

| Object | What it is (DOCA UCX guide wording) |
|---|---|
| **Context** | "The top-level object and it defines the scope of all other UCX objects" |
| **Worker** | "A communication state and its associated network resources"; sends, receives and handles events |
| **Endpoint** | "A connection from a local worker to a remote worker" |
| **Listener** | "Binds to a network port number" and hands incoming connections to a callback |
| **Request** | Returned by a non-blocking call that could not finish at once |

The key rule for GPU users: "UCX does not spawn additional progress threads." Nothing moves, and no callback fires, unless some thread calls `ucp_worker_progress()` ([DOCA UCX programming guide](https://docs.nvidia.com/doca/archive/doca-v2.0.2/pdf/ucx-programming-guide.pdf)). A rendezvous transfer of a GPU buffer can sit half-done if the application stops progressing. This is why UCXX ships a progress thread, and why GPU Presto runs a dedicated communicator thread ([Bauer et al.](https://arxiv.org/pdf/2606.24647)).

Every non-blocking call returns one of three things: `NULL` ("completed successfully in-place," no callback), an error pointer, or a request whose completion arrives through a callback or `ucp_request_check_status()` (same DOCA guide).

### Four Ways to Talk

| API | Model | GPU memory support | Typical user |
|---|---|---|---|
| **Tag matching** (`ucp_tag_send_nbx` / `ucp_tag_recv_nbx`) | MPI-style: receives match on a 64-bit tag with a mask, so any-source and wildcard receives work | Full | Open MPI `pml ucx`, MPICH, GPU Presto data path, RapidsMPF |
| **Active messages** (`ucp_am_send_nbx`) | Sender names a 16-bit handler ID and attaches a header; a callback runs on the receiver | Full | GPU Presto handshake, UCXX `am_send`, NIXL-style control |
| **Stream** | Ordered byte stream per endpoint, like TCP | Full | Simple pipes |
| **RMA and atomics** (`ucp_put_nbx`, `ucp_get_nbx`) | One-sided reads and writes to memory the peer registered and shared as an **rkey** | Partial | PGAS (OpenSHMEM), NIXL transfers |

Support levels are from the [UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html): "tagged, stream, and active message APIs have full GPU support," while RMA and atomics have partial support.

### Transports

| Transport (`UCX_TLS` name) | Moves data | Notes |
|---|---|---|
| `self` | Within one process | Loopback |
| `sm` / `shm` (`mm`, `cma`, `knem`, `xpmem`) | Host memory between processes on a node | Shared-memory mappings or kernel-assisted copies |
| `tcp` | Anywhere with IP | The universal fallback; GPU data is staged through host memory |
| `rc`, `dc`, `ud` (`_x` accelerated, `_v` verbs) | InfiniBand and RoCE ([[RDMA and Datacenter Transports]]) | RC at small scale, DC at large scale; UD is still used for bootstrap |
| `cuda_copy` | Host to device and back | "Host-device copies via cuMemcpyAsync" ([UCXX docs](https://docs.rapids.ai/api/ucxx/stable/configuration/)); the staging engine |
| `cuda_ipc` | GPU to GPU inside a node (and across a multi-node NVLink domain) | "Intra-node Peer-to-Peer (P2P) device transfers" ([UCX wiki](https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support)); NVLink or PCIe P2P |
| `gdr_copy` | Small host-to-GPU copies | "A faster copy from HOST to GPU for small buffers" (same wiki), by mapping GPU memory into the CPU's address space through GDRCopy |
| `rocm_copy`, `rocm_ipc` | Same jobs on AMD GPUs ([[ROCm and HIP]]) | |
| `rc_gda` / GDAKI | Network operations issued from GPU kernels | New in UCX 1.20 ([release notes](https://newreleases.io/project/github/openucx/ucx/release/1.20.0)) |

`cuda` is an alias for `cuda_copy,cuda_ipc,gdr_copy`. Cross-node GPU zero-copy needs the NIC to reach GPU memory, through a peer-memory driver or, since UCX 1.14, dma-buf (Linux 5.12+, CUDA 11.7+ with the open kernel module) ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)).

### Eager vs Rendezvous

*Eager means "send the bytes now and let the receiver sort it out." Rendezvous means "ask first, then move the bytes once, directly between the two buffers."*

UCP picks a protocol per message size. The FAQ's example output for host memory over one link shows the bands ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)):

| Size band (one example run) | Protocol | What happens |
|---|---|---|
| 0 to 8,184 B | **eager short** | Payload written inline with the header |
| 8,185 to 9,806 B | **eager copy-in copy-out** (bcopy) | Copied into a registered bounce buffer, sent, copied out on the receiver |
| 9,807 B and up | **rendezvous zero-copy** | Handshake, then RDMA read or write between the user buffers |

The bands are computed per endpoint, per memory type and per transport, so a GPU buffer over InfiniBand gets a different table from a host buffer over shared memory. Set `UCX_PROTO_INFO=y` to print them (same FAQ). Rendezvous has two zero-copy schemes: "get_zcopy utilizes RDMA_READ from the receiver while put_zcopy utilizes RDMA_WRITE from the sender" ([ucTrace, Gencer et al.](https://arxiv.org/pdf/2602.19084)), plus a **pipeline** scheme that stages through host or device bounce buffers when neither side can be reached zero-copy.

### A Cost Model for the Threshold

Why should GPU buffers switch to rendezvous much earlier than host buffers? Write $\alpha$ for one-way network latency, $n$ for message bytes, $B_{net}$ for network bandwidth and $B_{pcie}$ for the host-device copy bandwidth. If the NIC cannot read the GPU buffer during an eager send, each side pays one staging copy with a fixed launch-and-sync cost $c_0$:

$$T_{eager}(n) \approx \alpha + 2\left(c_0 + \frac{n}{B_{pcie}}\right) + \frac{n}{B_{net}}$$

A get-based rendezvous sends a request-to-send (one $\alpha$), then the receiver's RDMA read takes a round trip (two $\alpha$) while the data streams straight from GPU to GPU:

$$T_{rndv}(n) \approx 3\alpha + \frac{n}{B_{net}}$$

**In plain words:** rendezvous costs two extra hops of latency but removes both copies. It wins whenever $2\alpha < 2c_0 + 2n/B_{pcie}$. If the fixed cost of a small CUDA copy is already larger than a network hop ($c_0 \ge \alpha$), rendezvous wins at *every* size.

**Worked example.** InfiniBand NDR is 400 Gb/s, so $B_{net} = 50$ GB/s. Take $B_{pcie} = 25$ GB/s as a round figure for a PCIe Gen4 x16 link in practice, and, as round assumptions for illustration rather than measurements, $\alpha = 2\ \mu s$ and $c_0 = 8\ \mu s$.

| Message | $T_{eager}$ (staged GPU buffer) | $T_{rndv}$ | Winner |
|---|---|---|---|
| 64 KiB GPU buffer | $2 + 2(8 + 2.6) + 1.3 = 24.5\ \mu s$ | $6 + 1.3 = 7.3\ \mu s$ | Rendezvous, 3.4× |
| 4 KiB GPU buffer | $2 + 2(8 + 0.16) + 0.08 = 18.4\ \mu s$ | $6.1\ \mu s$ | Rendezvous |
| 4 KiB **host** buffer ($c_0 \approx 0$, memcpy at ~10 GB/s) | $2 + 2(0.4) + 0.08 = 2.9\ \mu s$ | $6.1\ \mu s$ | Eager |

That is the whole story of GPU tuning advice in one table. UCXX ships `UCX_RNDV_THRESH=8192` as its default and recommends a small threshold with NVLink or InfiniBand "so GPU buffers avoid costly TCP host staging" ([UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/)). And `gdr_copy` exists to drive $c_0$ toward zero for tiny GPU messages, which makes eager viable again below a few KB ([UCX wiki](https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support)).

## ***How We Got Here***
---
*UCX began as a way to stop rewriting MPI for every network, picked up GPU memory types in the late 2010s, became the default transport of the RAPIDS data stack, and is now growing a device-side API like NCCL and NVSHMEM.*

```mermaid
timeline
    title UCX and GPUs
    2015 : HOTI paper, UCS / UCT / UCP : ORNL, Mellanox, NVIDIA, IBM, UTK
    Late 2010s : CUDA transports, cuda_copy, cuda_ipc, gdr_copy : Open MPI pml ucx
    2020 : Spark 3.0 RAPIDS UCX shuffle
    2022 : Dask-CUDA automatic transport selection (UCX 1.11.1+)
    UCX 1.14 : dma-buf for GPUDirect RDMA
    UCX 1.16 : protocols v2 on by default
    UCX 1.18.1 : defaults to multi-node NVLink
    2025 : UCX-Py dropped after RAPIDS 25.08, UCXX replaces it
    UCX 1.20 : GPU device API (GDAKI)
    2026 : 1.21 Jun, 1.22 Aug, 1.23 Nov
```

- **2015: one stack for many networks.** The HOTI paper reported 0.89 µs one-byte puts and 6,138.5 MB/s zero-copy bandwidth on InfiniBand FDR, "the practical peak for a single FDR 4x port," and about 14 million messages per second on one core ([Shamis et al.](https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf)). NVIDIA was a co-author from the start.
- **GPU memory types.** CUDA support added three transports and a memory-type detector, so CUDA-aware MPI could pass device pointers without explicit host copies ([UCX wiki](https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support), [ucTrace](https://arxiv.org/pdf/2602.19084)). Early versions could crash when the memory-type cache misclassified GPU memory, which is where the long-lived `UCX_MEMTYPE_CACHE=n` workaround comes from (same wiki).
- **Data analytics.** NVIDIA's 2020 Spark RAPIDS shuffle was built on UCX ([[Distributed GPU Shuffles]]), and RAPIDS wrote UCX-Py so Dask workers could move cuDF partitions over NVLink and InfiniBand. Dask-CUDA has picked transports automatically since 22.02 with UCX 1.11.1 or later ([Dask-CUDA docs](https://docs.nvidia.com/dask-cuda/latest/ucx/)).
- **Protocols v2 (UCX 1.16).** A rewrite of protocol selection that, among other things, fixes "incorrect transport choice on hybrid-interconnect systems like the DGX-1, where only some GPU pairs use NVLink" ([UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/)).
- **Multi-node NVLink.** "Starting in UCX 1.18.1, UCX defaults to using the MNNVL fabric," so `cuda_ipc` spans a whole GB200 NVL72 rack ([MNNVL tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html); see [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]).
- **UCX-Py to UCXX.** RAPIDS rebuilt the bindings as a C++ library with Python on top, and announced that "UCX-Py 0.45 in RAPIDS Release v25.08 will be its last" ([RSN 50](https://docs.nvidia.com/datascience/notices/rsn0050/)).
- **Device API (UCX 1.20).** "New GPU device API for direct GPU-to-GPU communication," a `rc_gda` transport and "GDAKI transport with endpoint export to GPU," plus device-side put and atomics for `cuda_ipc` ([UCX 1.20.0](https://newreleases.io/project/github/openucx/ucx/release/1.20.0)). As late as Nov 2025, NVIDIA's NCCL GIN paper still described UCX and UCC as frameworks "without device-callable primitives" ([Hamidouche et al.](https://arxiv.org/html/2511.15076v2)), so this is new ground.

## ***How It Works***
---
*A send call carries a pointer, a length and a peer. UCX works out what kind of memory the pointer is, which transports join the two workers, and which protocol fits the size; the application only sees a request complete.*

### Choosing a Path for a GPU Buffer

```mermaid
flowchart TD
    A["ucp_tag_send_nbx(ep, ptr, n, tag)"] --> B{"Memory type of ptr?<br/>(detected, or given in<br/>param.memory_type)"}
    B -- host --> H["Host protocols:<br/>sm / rc / tcp"]
    B -- CUDA --> C{"Peer reachable by<br/>cuda_ipc? (same node,<br/>or same NVLink domain)"}
    C -- yes --> D{"n above rendezvous<br/>threshold?"}
    D -- yes --> E["Rendezvous zero-copy over cuda_ipc<br/>(NVLink or PCIe P2P)"]
    D -- no --> F["Eager: small copy,<br/>gdr_copy if available"]
    C -- no --> G{"NIC can register GPU memory?<br/>(peer-mem or dma-buf)"}
    G -- yes --> I["Rendezvous get_zcopy / put_zcopy<br/>over rc / dc with GPUDirect RDMA"]
    G -- no --> J["Rendezvous pipeline:<br/>cuda_copy to bounce buffers, then network"]
```

What happens at each decision:

- **Memory type.** UCX checks the pointer against an internal memory-type cache or the CUDA driver. If the cache misreads GPU memory as host memory, access can crash; `UCX_MEMTYPE_CACHE=n` turns it off ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)). UCXX turns it off by default ([UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/)). Passing `memory_type` in the request parameters skips detection.
- **Device choice.** UCX ranks devices "by speed, PCI bandwidth, and NUMA locality" and uses the two best for rendezvous by default ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)). For GPU buffers, the NIC nearest the GPU matters most ([[NUMA]]): ucTrace found that without NUMA alignment only one NIC per node carried an all-reduce instead of four, "making execution about five times slower" ([Gencer et al.](https://arxiv.org/pdf/2602.19084)). UCX 1.23 adds topology-aware GPU-to-NIC assignment for rendezvous lanes, `UCX_GPU_NIC_ASSIGNMENT_MODE` ([1.23.0](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0)).
- **Inside a node.** `cuda_ipc` maps the peer's allocation into this process with a CUDA IPC handle and copies GPU to GPU. Mapping is expensive ("potentially in the range of hundreds of milliseconds per mapping" per [Dask-CUDA docs](https://docs.nvidia.com/dask-cuda/latest/ucx/)), so UCX caches mappings (`UCX_CUDA_IPC_CACHE=y`). Pool allocators help: with `UCX_MEMTYPE_REG_WHOLE_ALLOC_TYPES=cuda` (default since UCX 1.12) a registration covers the whole pool allocation, so "the pool needs only one registration" ([UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/); see [[Memory Allocators]]).
- **Across nodes.** With GPUDirect RDMA the NIC reads or writes GPU memory directly ([[GPUDirect RDMA and Storage]]). Without it, the pipeline protocol chops the message into fragments and overlaps `cuda_copy` staging with network sends.
- **Multi-node NVLink.** On GB200 NVL72, fabric-capable `cuMemCreate()` buffers get "a zero-copy, DMA-based read or write," while `cudaMallocManaged()` buffers use the pipeline protocol, since direct DMA is not available for managed memory between GPUs ([MNNVL tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html); see [[Unified Memory]]).

### Rendezvous Step by Step

```mermaid
sequenceDiagram
    participant S as Sender (GPU buffer A)
    participant R as Receiver (GPU buffer B)
    S->>R: RTS (ready to send): tag, size, memory type, rkey for A
    Note over R: tag matches a posted receive into B
    alt get_zcopy (receiver pulls)
        R->>S: RDMA READ of A into B (NIC or cuda_ipc, no CPU copy)
        R->>S: ATS (ack): sender may reuse A
    else put_zcopy (sender pushes)
        R->>S: RTR (ready to receive): rkey for B
        S->>R: RDMA WRITE of A into B
        S->>R: FIN: receive complete
    end
```

- **Why a handshake at all:** the receiver's buffer address is not known until its receive is matched, and the receiver may want the data in GPU memory, host memory or a buffer it allocates on the spot (UCX active-message receivers do exactly this).
- **Which scheme:** `UCX_RNDV_SCHEME=auto` lets UCX pick. NVIDIA's HPC-X guide notes that `get_zcopy` "disables GPU memory staging protocols and uses only GPUDirect RDMA when possible" ([HPC-X UCX](https://networking-docs.nvidia.com/hpcxum/223/unified-communication-x-framework-library)); the UCX wiki recommends it when GPU and NIC share a PCIe switch ([UCX wiki](https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support)); Spark RAPIDS found `put_zcopy` "more reliable than auto or get_zcopy" on its systems ([Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html)). In the wild, ucTrace saw UCX use only get on one supercomputer and both get and put on another ([Gencer et al.](https://arxiv.org/pdf/2602.19084)).

### Active Messages in C

Active messages are the most useful UCP API for engines that ship a header (which batch, which partition) with a GPU payload. A minimal sender and receiver:

```c
// Sender: header in host memory, payload in GPU memory
ucp_request_param_t p = {0};
p.op_attr_mask = UCP_OP_ATTR_FIELD_MEMORY_TYPE | UCP_OP_ATTR_FIELD_CALLBACK;
p.memory_type  = UCS_MEMORY_TYPE_CUDA;          // skip pointer detection
p.cb.send      = send_done;                      // runs inside ucp_worker_progress()
void *req = ucp_am_send_nbx(ep, BATCH_AM_ID,     // 16-bit handler id
                            &hdr, sizeof(hdr),   // small host header
                            d_payload, nbytes, &p);

// Receiver: registered once with ucp_worker_set_am_recv_handler()
ucs_status_t on_batch(void *arg, const void *header, size_t hlen,
                      void *data, size_t len, const ucp_am_recv_param_t *rp) {
    const batch_hdr_t *h = header;               // only valid during this call
    void *dst = alloc_gpu(len);                  // e.g. from an RMM pool
    if (rp->recv_attr & UCP_AM_RECV_ATTR_FLAG_RNDV) {
        ucp_request_param_t q = {0};
        q.op_attr_mask = UCP_OP_ATTR_FIELD_MEMORY_TYPE | UCP_OP_ATTR_FIELD_CALLBACK;
        q.memory_type  = UCS_MEMORY_TYPE_CUDA;
        q.cb.recv_am   = recv_done;
        ucp_am_recv_data_nbx(worker, data, dst, len, &q);  // pulls A into dst
        return UCS_OK;
    }
    cudaMemcpy(dst, data, len, cudaMemcpyDefault);  // eager: copy before returning
    return UCS_OK;
}
```

Line by line:

- **`memory_type = UCS_MEMORY_TYPE_CUDA`** tells UCP the payload is device memory, so it builds the GPU protocol table without looking the pointer up.
- **`ucp_am_send_nbx(ep, id, header, ..., buffer, count, param)`** sends to a handler ID, "an arbitrary 16-bit integer value defined by the application" ([DOCA UCX guide](https://docs.nvidia.com/doca/archive/doca-v2.0.2/pdf/ucx-programming-guide.pdf)). A `NULL` return means it already finished.
- **`header`** "should be consumed by the callback since it is not valid after the callback returns" (same guide), so copy what you need.
- **`UCP_AM_RECV_ATTR_FLAG_RNDV`**: for large messages `data` is "an opaque handle," not bytes. The receiver chooses where the payload lands, then calls `ucp_am_recv_data_nbx()` to fetch it. This is how an engine allocates exactly the right GPU buffer for a batch whose size it just learned.
- **Eager branch:** for small messages "the data buffer is available on the receiver immediately during the callback," so the receiver copies it out before returning; the copy must be synchronous, because UCX may reuse that buffer once the callback returns (to keep it longer, return `UCS_INPROGRESS` when `UCP_AM_RECV_ATTR_FLAG_DATA` is set). `UCP_AM_SEND_FLAG_EAGER` or `UCP_AM_SEND_FLAG_RNDV` on the sender force one or the other (same guide).
- **Nothing happens without progress:** `send_done`, `on_batch` and `recv_done` all run from inside `ucp_worker_progress()`.

### UCXX - C++ and Python on Top

UCXX is RAPIDS' "modern object-oriented API for high-performance inter-process and inter-node communication" over UCX ([hip-ucxx overview](https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/what-is-hipUCXX.html)). It has three parts:

| Part | What it adds over raw UCP |
|---|---|
| **libucxx (C++)** | RAII objects for context, worker, endpoint, listener and requests; future-based completion; tag, stream, active-message and RMA requests; a **Tag Multi-Buffer** request for sending several buffers as one logical message |
| **Progress thread and delayed submission** | A worker progress thread, so UCX advances without the application's help. **Delayed submission** lets other threads "defer the submission of UCXX requests to the worker progress thread," which is "useful for thread-safety when multiple threads submit requests concurrently" ([UCXX delayed submission](https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/reference/cpp_api/async_delayed_submission.html)) |
| **ucxx (Python)** | An `asyncio` API; progress modes `'thread'` (default), `'blocking'` and `'polling'` ([UCXX API](https://docs.rapids.ai/api/ucxx/nightly/api/)) |
| **distributed-ucxx** | A Dask Distributed backend; `protocol="ucx"` uses it when installed ([RSN 50](https://docs.nvidia.com/datascience/notices/rsn0050/)) |

A two-process exchange of a CuPy array ([[Numba and CuPy]]):

```python
import asyncio, cupy as cp, ucxx

async def serve(ep):                       # runs once per accepted endpoint
    buf = cp.empty(1 << 24, dtype=cp.float32)
    await ep.recv(buf)                     # lands straight in GPU memory
    await ep.send(buf * 2)

async def client(host, port):
    ep = await ucxx.create_endpoint(host, port)
    x = cp.arange(1 << 24, dtype=cp.float32)
    await ep.send(x)                       # NVLink, RDMA or TCP: UCX decides
    y = cp.empty_like(x)
    await ep.recv(y)
```

- **`ucxx.create_listener(serve, port)`** (not shown) accepts connections and calls `serve` with each new endpoint; keep a reference to the listener, because "listening stops when it is garbage-collected" ([UCXX API](https://docs.rapids.ai/api/ucxx/nightly/api/)).
- **`ep.send(x)` / `ep.recv(buf)`** take any object exposing a buffer, host or CUDA; both sides must agree on the size, which is why higher layers send a small header first (`send_obj`/`recv_obj` handle Python objects).
- **No `UCX_TLS` here:** with defaults UCX uses every transport it finds and picks per peer.

Downstream, RapidsMPF's UCXX communicator gives each rank `send`/`recv` by rank and tag, `recv_any` for "a message from any rank," and four progress modes (Blocking, Polling, ThreadBlocking, ThreadPolling) ([RapidsMPF UCXX communicator](https://docs.rapids.ai/api/librapidsmpf/stable/communicator_2ucxx_8hpp_source)). AMD maintains **hip-ucxx**, a ROCm port that keeps UCXX's file and API names ([hip-ucxx](https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/what-is-hipUCXX.html)).

### Tuning Knobs

| Variable | What it does | GPU advice and source |
|---|---|---|
| `UCX_TLS` | Allow list of transports; a leading `^` makes it a deny list | GPU apps "must list cuda or rocm explicitly" if they restrict it ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)). UCXX examples: `rc,tcp,cuda_copy,cuda_ipc` with InfiniBand and NVLink; `tcp,cuda_copy,cuda_ipc` without InfiniBand ([UCXX](https://docs.rapids.ai/api/ucxx/stable/configuration/)) |
| `UCX_RNDV_THRESH` | Size where rendezvous starts | Auto by default ([HPC-X](https://networking-docs.nvidia.com/hpcxum/223/unified-communication-x-framework-library)); UCXX sets 8192 |
| `UCX_RNDV_SCHEME` | `get_zcopy`, `put_zcopy` or `auto` | See [[#Rendezvous Step by Step]] |
| `UCX_MAX_RNDV_RAILS` | How many NICs a large message is split across | UCXX and Spark RAPIDS set 1: "a value greater than 1 can cause a performance drop for high-bandwidth transports between GPUs" ([Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html)); 1 also keeps traffic on the GPU's nearest NIC, which "implicitly enables GPUDirectRDMA" ([UCXX](https://docs.rapids.ai/api/ucxx/stable/configuration/)) |
| `UCX_MEMTYPE_CACHE` | Intercept CUDA allocations to classify pointers | `n` in UCXX and Spark RAPIDS |
| `UCX_CUDA_IPC_CACHE` | Cache remote IPC mappings | `y` (default) |
| `UCX_CUDA_IPC_ENABLE_MNNVL` | Use multi-node NVLink in `cuda_ipc` | On by default since 1.18.1 ([MNNVL guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html)) |
| `UCX_NET_DEVICES` | Pin the NIC | UCXX recommends leaving it unset so UCX picks the closest NIC; the MNNVL guide sets one NIC per GPU rank |
| `UCX_PROTO_ENABLE`, `UCX_PROTO_INFO` | Protocols v2; print the per-endpoint protocol table | Default on since 1.16; `UCX_PROTO_INFO=y` is the first debugging step |

Two tools check all of this: `ucx_info -d` lists devices and transports (look for `cuda` and `gdr_copy`), and `ucx_perftest -m cuda -t tag_bw` measures GPU-to-GPU bandwidth ([Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html)). The FAQ's warning applies to every row: non-default values "may lead to undefined behavior" ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)).

### Why Query Engines Pick UCX over NCCL

| Need of a distributed query engine | UCX | NCCL |
|---|---|---|
| Connect two workers on demand | Listener plus endpoint per pair; GPU Presto creates connections "on first exchange" and reuses them ([Bauer et al.](https://arxiv.org/pdf/2606.24647)) | Communicator joined by every rank after an out-of-band ID broadcast; splitting "needs to be called by all ranks in the original communicator" ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/communicators.html)) |
| Route a payload by its header | Tags with masks, any-source receives, active messages with headers | `ncclSend`/`ncclRecv` name a peer; no tags |
| Mix CPU metadata and GPU data | One API for both; GPU Presto sends host metadata and GPU data over the same connection | Built around GPU buffers and CUDA streams |
| Run without NVLink or InfiniBand | Falls back to TCP | Has a socket transport too |
| All-reduce, all-gather at scale | Not provided (UCC builds collectives on UCX) | Its core strength, with topology-aware rings and trees ([[Multi-GPU Communication - NVLink and NCCL]]) |
| Order with GPU kernels | Host thread drives progress; the application syncs streams | Stream-ordered, launches like a kernel |

GPU Presto's numbers show what the right transport buys: 8 A100s ran TPC-H SF1000 in 93 s with `UcxExchange` against 828 s with Presto's HTTP exchange, and 269 s with NVLink disabled, when "UCX chooses RDMA as the best protocol" ([Bauer et al.](https://arxiv.org/pdf/2606.24647)). Engines that do use NCCL (Microsoft's TQP, distributed Sirius) run shuffles as fixed-membership collectives; see [[Distributed GPU Shuffles]].

## ***Where It Is Now***
---
*As of December 2026: UCX ships about every two to three months, the GPU work is about topology, multi-node NVLink, Vera Rubin and the new device API; UCXX is the only RAPIDS binding; and the biggest new user is LLM serving through NIXL.*

| Item | State (Dec 9, 2026) | Source |
|---|---|---|
| UCX release | **1.23.0**, Nov 19, 2026; 1.22.0 Aug 2; 1.21.0 Jun 24 | [1.23.0](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0), [1.22.0](https://newreleases.io/project/github/openucx/ucx/release/v1.22.0), [1.21.0](https://newreleases.io/project/github/openucx/ucx/release/v1.21.0) |
| UCXX | 0.52 stable, 0.53 nightly | [UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/) |
| UCX-Py | Discontinued after RAPIDS 25.08; repository archived | [RSN 50](https://docs.nvidia.com/datascience/notices/rsn0050/) |
| Spark RAPIDS UCX shuffle | Minimum UCX 1.19.1 | [Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html) |
| LLM serving | NIXL uses UCX "if no backend is explicitly specified"; TensorRT-LLM can also use UCX directly for KV-cache transfer ([[Prefill-Decode Disaggregation]]) | [Dynamo docs](https://docs.nvidia.com/dynamo/latest/additional-resources/tensor-rt-llm-details/kv-cache-transfer) |
| HPC | Open MPI `pml ucx` is recommended on NVIDIA systems; UCC for collectives | [MNNVL guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html) |

What the 2026 releases changed for GPUs:

- **Device API matures.** 1.21 adds device channel pools and host-memory lanes for device operations; 1.22 adds multi-lane device operations; 1.23 adds multi-channel support, RoCE plane detection that assigns GPUs to NICs, and VMM fabric allocations ([1.21](https://newreleases.io/project/github/openucx/ucx/release/v1.21.0), [1.22](https://newreleases.io/project/github/openucx/ucx/release/v1.22.0), [1.23](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0)). This puts UCX alongside [[GPU-Initiated Communication with NVSHMEM]] and NCCL GIN as a way for kernels to start network transfers.
- **cuda_ipc grows up.** POSIX file-descriptor handles for CUDA VMM IPC (1.22); zero-copy scatter-gather GET and PUT, Blackwell RTX bandwidth tuning, and a fix that rejects peers in a different NVLink domain (1.23). ROCm switched from peer-mem to dma-buf registration by default (1.23).
- **Topology.** `UCX_MAX_HCA_PER_GPU` limits GPU registrations to the nearest NICs (1.21); `UCX_GPU_NIC_ASSIGNMENT_MODE` spreads equal-bandwidth GPUs across NICs (1.23); CUDA device aliasing with MPS MLOPart (1.22, see [[MIG and MPS - Sharing a GPU]]).
- **Next hardware.** 1.23 builds for CUDA 13.4 `sm_107`, with "Vera Rubin tuning for copy and IPC bandwidth" and a default rendezvous fragment size for Vera Rubin platforms; 1.22 added GET and PUT rendezvous protocols for RMA, later disabled on non-Vera platforms ([1.22](https://newreleases.io/project/github/openucx/ucx/release/v1.22.0), [1.23](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0)).

Measured numbers worth knowing:

| Setting | Number | Source |
|---|---|---|
| Spark RAPIDS `ucx_perftest`, GPU to GPU over PCIe Gen3 in one host | 9,671 MB/s | [Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html) |
| Same, across RoCE with GPUDirect RDMA on, GPU and NIC on one root complex | 4,565 MB/s overall, lower than 6,071 MB/s with it off: a known issue on such machines | Same |
| Multi-path intra-node UCX (NVLink plus host staging paths) | Up to 2.85× put bandwidth over default `cuda_ipc` | [Sojoodi et al., ExHET 2024](https://www.queensu.ca/academia/afsahi/pprl/papers/ExHET-2024.pdf) |
| GPU Presto exchange | 93 s vs 828 s (HTTP) for TPC-H SF1000 on 8 A100s | [Bauer et al.](https://arxiv.org/pdf/2606.24647) |
| GB200 NVL72 | MNNVL best for large messages (900 GB/s theoretical one way); CX-7 InfiniBand lower latency for 1-byte messages | [MNNVL guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html) |

## ***Trade-offs & Open Problems***
---
*UCX's strength, choosing for you, is also its weakness: when it chooses wrong you need to know its protocol tables, and many GPU deployments still ship a page of environment variables.*

- **The CPU stays in the loop.** Host-API UCX completes only when a thread calls progress, so every transfer costs host wakeups, and GPU work must be fenced with stream syncs before a send. NCCL and [[GPU-Initiated Communication with NVSHMEM|NVSHMEM]] order communication on CUDA streams or inside kernels. The 1.20+ device API is UCX's answer, but it is young: GPU users in late 2026 still mostly use the host API.
- **Auto-selection is not always right.** Spark RAPIDS measured GPUDirect RDMA *slower* than staging on machines where GPUs and NICs hang directly off the root complex, and prefers `put_zcopy` over `auto` ([Spark RAPIDS](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html)); the FAQ warns zero-copy RDMA is inefficient when NIC and GPU sit on different NUMA nodes ([UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)).
- **Multi-rail can hurt.** Splitting a GPU message across two NICs can move half of it through a NIC far from the GPU, which is why RAPIDS pins `UCX_MAX_RNDV_RAILS=1`. ExHET's multi-path work shows the opposite can win inside a node for large messages (over 1 MB) but loses in bidirectional traffic, where host staging saturates PCIe ([Sojoodi et al.](https://www.queensu.ca/academia/afsahi/pprl/papers/ExHET-2024.pdf)).
- **Connections and mappings are expensive.** UCX connection setup is "costly" (GPU Presto), and IPC mappings can take hundreds of milliseconds each (Dask-CUDA). Short-lived workers and small queries pay this up front; GPU Presto's Q1, moving 4 rows, finds UCX "overkill" ([Bauer et al.](https://arxiv.org/pdf/2606.24647)).
- **Memory-type detection is fragile.** The memory-type cache, static CUDA runtimes and CUDA contexts created after UCX starts all have known failure modes; Dask-CUDA warns that a CUDA context created at the wrong time "can cause unexpected behavior" ([Dask-CUDA docs](https://docs.nvidia.com/dask-cuda/latest/ucx/)).
- **No collectives.** UCX is point-to-point; collectives come from UCC or from the application. Query engines that need a variable-size all-to-all build it from tagged sends ([[Distributed GPU Shuffles]]), and training stacks stay on NCCL.
- **Flow control is the application's job.** GPU Presto blocks sends when queues exceed thresholds and says "a complete solution requires global resource-aware scheduling" ([Bauer et al.](https://arxiv.org/pdf/2606.24647)). Rendezvous helps (the receiver chooses when to pull), but nothing in UCX stops a fast sender from filling a slow receiver's GPU memory with eager messages.
- **Debuggability.** Which transport carried which bytes is invisible by default. `UCX_PROTO_INFO=y` prints the table, and research tools like ucTrace link UCT events back to MPI calls and GPUs at a 1.3× to 25× overhead ([Gencer et al.](https://arxiv.org/pdf/2602.19084)).

## ***Resources***
---
*Start with the UCX FAQ and the UCXX configuration page; read the GPU Presto paper for a real engine on top, and the release notes to see where GPU support is heading.*

**Docs**
- [UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html): layers, transports, `UCX_TLS`, GPU support, protocol tables.
- [UCX API](https://openucx.readthedocs.io/en/master/api.html): UCP reference with links to the full 1.23 API spec.
- [NVIDIA GPU Support (UCX wiki)](https://github.com/openucx/ucx/wiki/NVIDIA-GPU-Support): CUDA transports, build flags, `get_zcopy` advice.
- [UCX programming guide (DOCA 2.0.2)](https://docs.nvidia.com/doca/archive/doca-v2.0.2/pdf/ucx-programming-guide.pdf): objects, progress, active messages.
- [HPC-X UCX chapter](https://networking-docs.nvidia.com/hpcxum/223/unified-communication-x-framework-library): thresholds, rails, GPUDirect requirements.
- [UCX on multi-node NVLink systems](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/ucx.html): GB200 NVL72 settings.
- [UCXX configuration](https://docs.rapids.ai/api/ucxx/stable/configuration/) and [UCXX Python API](https://docs.rapids.ai/api/ucxx/nightly/api/).
- [hip-ucxx overview](https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/what-is-hipUCXX.html) and [delayed submission](https://rocm.docs.amd.com/projects/hip-ucxx/en/docs-26.10/reference/cpp_api/async_delayed_submission.html).
- [Dask-CUDA UCX integration](https://docs.nvidia.com/dask-cuda/latest/ucx/), [RAPIDS Shuffle Manager](https://docs.nvidia.com/cudf-spark/latest/additional-functionality/rapids-shuffle.html), [RapidsMPF UCXX communicator](https://docs.rapids.ai/api/librapidsmpf/stable/communicator_2ucxx_8hpp_source).
- [RSN 50: dropping UCX-Py](https://docs.nvidia.com/datascience/notices/rsn0050/).
- [Dynamo KV-cache transfer](https://docs.nvidia.com/dynamo/latest/additional-resources/tensor-rt-llm-details/kv-cache-transfer): NIXL and UCX backends.
- [NCCL communicators](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/communicators.html): the model UCX is compared against.

**Release notes**
- [UCX 1.20.0](https://newreleases.io/project/github/openucx/ucx/release/1.20.0) (device API), [1.21.0](https://newreleases.io/project/github/openucx/ucx/release/v1.21.0), [1.22.0](https://newreleases.io/project/github/openucx/ucx/release/v1.22.0), [1.23.0](https://newreleases.io/project/github/openucx/ucx/release/v1.23.0).

**Papers**
- [UCX: An Open Source Framework for HPC Network APIs and Beyond](https://www.cs.umd.edu/class/spring2021/cmsc714/readings/Shamis-UCX.pdf): Shamis et al., HOTI 2015.
- [Accelerating Presto with GPUs](https://arxiv.org/pdf/2606.24647): Bauer et al., PVLDB 19, 2026. `UcxExchange`.
- [ucTrace](https://arxiv.org/pdf/2602.19084): Gencer, Issa, Turimbetov, Trotter, Unat, 2026. Profiling UCX transports under GPU-aware MPI.
- [Enhancing Intra-Node GPU-to-GPU Performance in MPI+UCX through Multi-Path Communication](https://www.queensu.ca/academia/afsahi/pprl/papers/ExHET-2024.pdf): Sojoodi, Temuçin, Afsahi, ExHET 2024.
- [GPU-Initiated Networking for NCCL](https://arxiv.org/html/2511.15076v2): Hamidouche et al., NVIDIA, Nov 2025. The device-side alternative.

## ***Related Notes***
---
*Read GPUDirect RDMA for the data path UCX's rendezvous rides on, NVLink and NCCL for the collective world it sits beside, and Distributed GPU Shuffles for its biggest GPU user.*

- [[Multi-GPU Communication - NVLink and NCCL]] — The collective library UCX is compared against, and the NVLink links `cuda_ipc` uses.
- [[GPUDirect RDMA and Storage]] — How a NIC reads and writes GPU memory: peer-mem, dma-buf, the zero-copy path under rendezvous.
- [[Distributed GPU Shuffles]] — Spark RAPIDS, Velox and RapidsMPF exchanges built on UCX and UCXX.
- [[GPU Databases and Dataframes]] — The engines (cuDF, Dask, Polars, Presto, Spark) that move data with UCX.
- [[GPU-Initiated Communication with NVSHMEM]] — Kernel-initiated puts and signals; NVSHMEM can also run over a UCX transport.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — The NVL72 fabric `cuda_ipc` uses since UCX 1.18.1.
- [[Prefill-Decode Disaggregation]] — KV-cache transfer over NIXL, whose default backend is UCX.
- [[KV Cache]] — What those transfers carry.
- [[Unified Memory]] — Why managed buffers take the pipeline protocol instead of zero-copy.
- [[Streams, Events and Async Execution]] — Fencing GPU work before a host-driven send.
- [[ROCm and HIP]] — `rocm_copy`, `rocm_ipc` and hip-ucxx.
- [[MIG and MPS - Sharing a GPU]] — MPS MLOPart device aliasing, supported since UCX 1.22.
- [[Numba and CuPy]] — The arrays UCXX's Python API sends.
- [[RDMA and Datacenter Transports]] — RC, DC, UD and RoCE, the network transports under UCT (Distributed Systems area).
- [[Kernel Bypass Networking]] — The user-space networking idea UCX applies (Operating Systems area).
- [[Collective Communication]] — Collective algorithms and cost models; UCC builds them on UCX (Distributed Systems area).
- [[NUMA]] — Why the NIC nearest the GPU decides rendezvous bandwidth (Operating Systems area).
- [[Memory Allocators]] — Pool allocators and why one registration per pool matters (Operating Systems area).
- [[TCP]] — The fallback transport when nothing faster is there (Computer Networking area).
