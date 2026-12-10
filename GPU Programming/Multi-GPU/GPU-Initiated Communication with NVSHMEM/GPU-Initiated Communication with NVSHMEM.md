---
aliases:
  - NVSHMEM
  - GPU-Initiated Communication
  - IBGDA
  - Symmetric Memory
tags:
  - gpu-programming
  - multi-gpu
  - nvshmem
  - pgas
  - rdma
  - communication
status: complete
sources:
  - https://docs.nvidia.com/nvshmem/api/latest/introduction.html
  - https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html
  - https://docs.nvidia.com/nvshmem/api/latest/gen/api/memory.html
  - https://docs.nvidia.com/nvshmem/api/latest/gen/env.html
  - https://docs.nvidia.com/nvshmem/api/latest/api/launch.html
  - https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html
  - https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3205.html
  - https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3700.html
  - https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3800.html
  - https://www.ornl.gov/publication/gpu-centric-communication-nvidia-gpu-clusters-infiniband-case-study-openshmem
  - https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9677-nvshmem-a-pgas-library-for-gpu-clusters.pdf
  - https://developer.nvidia.com/blog/scaling-scientific-computing-with-nvshmem
  - https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async
  - https://arxiv.org/html/2409.09874v3
  - https://arxiv.org/html/2606.05951v1
  - https://arxiv.org/abs/2511.15076v2
  - https://arxiv.org/html/2603.13606v3
  - https://arxiv.org/pdf/2504.19442
  - https://blogs.nvidia.com/blog/h100-coreweave-graph500
  - https://github.com/deepseek-ai/DeepEP
  - https://docs.pytorch.org/docs/main/symmetric_memory.html
  - https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798
  - https://rocm.docs.amd.com/projects/rocSHMEM/en/latest/build.html
  - https://arxiv.org/pdf/2607.08006
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#PGAS, PEs and the Symmetric Heap|PGAS, PEs and the Symmetric Heap]]
    - [[#One-Sided Operations and Signals|One-Sided Operations and Signals]]
    - [[#Latency, Bandwidth and Messages in Flight|Latency, Bandwidth and Messages in Flight]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Fast Path and Slow Path|Fast Path and Slow Path]]
    - [[#IBGDA - The GPU Rings the NIC|IBGDA: The GPU Rings the NIC]]
    - [[#A Halo Exchange in Code|A Halo Exchange in Code]]
    - [[#Ordering - fence, quiet and Signals|Ordering: fence, quiet and Signals]]
    - [[#Collectives and Teams|Collectives and Teams]]
    - [[#Launching Kernels That Wait|Launching Kernels That Wait]]
    - [[#Active Messages and the Graph500 Record|Active Messages and the Graph500 Record]]
    - [[#MoE Dispatch and Combine|MoE Dispatch and Combine]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*NVSHMEM lets a thread inside a running CUDA kernel write to, read from, or signal another GPU's memory, on the same node over NVLink or across nodes over InfiniBand, without returning to the CPU. It is NVIDIA's implementation of the OpenSHMEM PGAS model for GPU clusters.*

- **The model:** every GPU process (a *PE*) allocates the same buffers collectively in a *symmetric heap*, so "the same object on PE 5" is a valid address. Kernels then call one-sided `put`, `get`, atomics and put-with-signal on those objects ([NVSHMEM introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)).
- **Two paths:** to a peer reachable over NVLink a device `put` becomes plain loads and stores (or, since 3.7, TMA copies); to a remote node it goes through a network transport, and with **IBGDA** the GPU's SMs build the NIC work request and ring its doorbell themselves ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1); [NVIDIA, 2022](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async)).
- **Why it matters:** fine-grained, data-dependent communication (MoE token dispatch, graph traversal messages, halo exchanges, fused GEMM plus all-gather) no longer needs a kernel boundary and a CPU round trip per exchange. NVIDIA's No. 1 Graph500 BFS run and DeepSeek's DeepEP were both built on it.
- **Where it is now (Nov 2026):** NVSHMEM 3.8.0 is tested on Blackwell and Rubin with Vera CPUs and adds counted signals, RMA regions and multicast logical endpoints; 3.7.0 added a GPUNetIO transport, TMA-backed NVLink puts and Apache-2.0 licensing. NCCL's device API with GPU-Initiated Networking (GIN) is now the main rival, and DeepEP V2 moved to it.
- **The catch:** a fixed-size symmetric heap with collective allocation, single-CTA device collectives that are slow across nodes, a weak memory model you must fence and quiet by hand, and kernels that spin-wait on remote PEs and can deadlock if launched wrongly.

## ***The Problem***
---
*Host-driven communication forces every exchange through a kernel boundary and a CPU call. That is fine for a few big collectives per step and terrible for many small, data-dependent messages.*

In the classic pattern (CUDA-aware MPI or NCCL called from the host), one step looks like: launch compute kernel, wait for it to finish, call the library to move data, wait, launch the next kernel. Three costs pile up:

| Cost | Where it comes from | Why it hurts |
|---|---|---|
| Kernel boundaries | Communication can only start after the producing kernel ends | No overlap of a tile's send with the next tile's compute |
| CPU in the control path | The host posts the send, or a CPU proxy thread posts it for the GPU | Microseconds per message, and one CPU thread serves the whole GPU |
| Send/receive matching | Two-sided MPI pairs each send with a posted receive | Matching tens of thousands of concurrent GPU threads' messages does not scale |

NVSHMEM's design statement is the fix: "A key design principle of NVSHMEM is to support fine-grain, highly-concurrent GPU-to-GPU communication," with one-sided primitives that need no matching ([NVSHMEM introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)). The workloads that need this are exactly the irregular ones: [[Mixture of Experts]] token routing, where each GPU learns how many tokens go where only at run time; distributed BFS in [[Graph Analytics on GPUs]], where frontier messages are tiny and countless; and stencils and solvers where each step is a small halo exchange.

## ***Foundations***
---
*Three ideas make the rest readable: a global address space split across GPUs, one-sided operations that need only the sender, and the latency-bandwidth arithmetic that says how many messages must be in flight.*

### PGAS, PEs and the Symmetric Heap

*A PGAS (partitioned global address space) library makes the union of every GPU's memory addressable, while still telling you which part is local and fast.*

- **PE (processing element):** one process, usually bound to one GPU. A PE has private memory plus a share of *symmetric* memory that together form the global space ([NVIDIA, 2020](https://developer.nvidia.com/blog/scaling-scientific-computing-with-nvshmem)).
- **Symmetric allocation:** `nvshmem_malloc`, `nvshmem_align` and `nvshmem_free` are "collective operations that require participation by all PEs"; malloc and align end with a barrier, free starts with one ([memory API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/memory.html)). Because every PE allocates the same sizes in the same order, an object sits at the same offset in every PE's heap.
- **Addressing a remote object:** the remote address is the peer's heap base plus the object's offset from the local heap base ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)). "All buffer arguments to NVSHMEM communication routines must be symmetric" ([introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)).
- **Heap size:** set per PE with `NVSHMEM_SYMMETRIC_SIZE`, default 1 GiB ([environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)). Internally the heap reserves virtual address space at init with the CUDA virtual memory management (VMM) API, maps a window for every NVLink peer, and commits physical memory on demand ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)).
- **Non-symmetric buffers:** a local, non-heap buffer can be the *local* side of a put or get after `nvshmemx_buffer_register`, but never the remote side ([memory API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/memory.html)).

### One-Sided Operations and Signals

*One-sided means only the initiator acts: the target GPU does not post a receive or even know the write is coming. A signal is how the target finds out.*

| Operation | Meaning | Typical use |
|---|---|---|
| `put` / `putmem` | Write local data into a remote symmetric object | Bulk sends, halo pushes |
| `p` | Write a single scalar remotely | Flags, fine-grained updates |
| `get` / `g` | Read remote data into local memory | Pull-based algorithms (slow across nodes) |
| Atomics (AMO) | Remote `fetch_add`, `compare_swap`, ... | Counters, queue slots |
| `putmem_signal` | Put data, then atomically update a remote 64-bit signal word | Producer-consumer handoff |
| `signal_wait_until` | Spin until a local signal word meets a condition | Consumer side of that handoff |
| `fence` / `quiet` | Order, or complete, earlier operations | Making signals mean "data is there" |

Device calls come in thread, warp (`_warp`) and block (`_block`) flavors, where the whole warp or CTA cooperates on one transfer, and host calls have `_on_stream` versions that queue the operation on a CUDA stream ([signal API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html); [CUDA interactions](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)). NVSHMEM is "based on the OpenSHMEM version 1.3 APIs" plus later additions, with an `nv` prefix so it can coexist with a CPU OpenSHMEM library ([introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)).

### Latency, Bandwidth and Messages in Flight

*Network messages pay a fixed latency before bandwidth matters, so small messages only reach full bandwidth when many are in flight at once. That is why GPU-initiated communication wins: a GPU has thousands of threads to keep messages in flight.*

The usual model for one message of $n$ bytes is

$$T(n) = \alpha + \frac{n}{\beta}$$

where $\alpha$ is the fixed latency and $\beta$ the link bandwidth. In plain words: every message pays a toll, then streams at link speed. The message size at which half the time is toll is $n_{1/2} = \alpha \beta$, and by Little's law the bytes that must be in flight to keep the link busy are the same $\alpha \beta$.

**Worked example (H200 nodes, ConnectX-7 InfiniBand, NVSHMEM with tuned IBGDA):** measured inter-node put latency is about $\alpha \approx 9.5\ \mu s$ at 256 B and bulk put bandwidth about $\beta \approx 48\ \text{GB/s}$ ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)).

$$\alpha\beta \approx 9.5\times10^{-6}\ \text{s} \times 48\times10^{9}\ \text{B/s} \approx 456\ \text{KB}$$

So a single message needs to be roughly 456 KB before bandwidth, not latency, dominates. If messages are 256 B tokens or graph edges instead, about $456{,}000 / 256 \approx 1{,}800$ of them must be in flight at once to fill the link. One CPU proxy thread cannot do that; 64 CTAs of GPU threads can. This is the whole argument for IBGDA in one line of arithmetic, and it is why the same paper's best inter-node scalar numbers used 64 CTAs of 1,024 threads and 64 RC queue pairs per peer.

## ***How We Got Here***
---
*NVSHMEM grew from a 2017 research prototype that put InfiniBand verbs inside CUDA, through a CPU-proxy era, to fully GPU-driven networking in 2022, and since 2025 into the AI stack through DeepEP, PyTorch and Triton.*

```mermaid
timeline
    title GPU-initiated communication
    2016 : CUDA 8 adds GPUDirect Async (GPU triggers pre-posted NIC work)
    2017 : HiPC paper - NVSHMEM puts IB verbs in CUDA kernels (P100)
    2019 : GTC talk - NVSHMEM, a PGAS library for GPU clusters
    2020 : Public releases, Summit Jacobi and LBANN results
    2022 : IBGDA in NVSHMEM 2.6 - SMs ring the NIC doorbell
    2025 : DeepEP on NVSHMEM, Blackwell and NVLS in 3.2.5, PyTorch 2.8 NVSHMEM backend, Graph500 No. 1, NCCL 2.28 GIN
    2026 : 3.7 GPUNetIO and TMA puts, 3.8 Rubin and Vera, DeepEP V2 moves to NCCL GIN
```

| When | What | What it fixed or showed |
|---|---|---|
| 2016 (CUDA 8.0) | GPUDirect Async | The GPU can *trigger* NIC work, but the CPU still prepares it, and only at kernel boundaries ([Unat et al.](https://arxiv.org/html/2409.09874v3)) |
| 2017 | Potluri et al., HiPC: GPU-centric communication over InfiniBand, a case study with OpenSHMEM | IB verbs inside CUDA; a P100 saturated EDR with 1 to 2 of its 56 SMs, about 90 million messages/s; a 2D stencil beat CUDA-aware MPI by 23 to 42% on 2 to 4 nodes ([ORNL](https://www.ornl.gov/publication/gpu-centric-communication-nvidia-gpu-clusters-infiniband-case-study-openshmem)) |
| 2019 | GTC S9677, "NVSHMEM: A PGAS Library for GPU Clusters" | The product shape: symmetric heap, device API, host API ([GTC 2019](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9677-nvshmem-a-pgas-library-for-gpu-clusters.pdf)) |
| Aug 2020 | NVIDIA blog on science results | Jacobi on Summit kept scaling where MPI stopped, 3.3x on 64 six-GPU nodes; LBANN convolution nearly 2x MPI ([NVIDIA, 2020](https://developer.nvidia.com/blog/scaling-scientific-computing-with-nvshmem)) |
| 2020 to 2022 | IBRC proxy era | Inter-node device calls went through a CPU proxy thread, capping small puts at about 1.7 million operations/s ([NVIDIA, 2022](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async)) |
| Nov 2022 | IBGDA in NVSHMEM 2.6.0, improved in 2.7 and 2.8 | CPU out of the control path; up to 180 million puts/s on a 200 Gb/s ConnectX-6 (same source) |
| 2025 | DeepEP; NVSHMEM 3.2.5 (Blackwell, NVLS collectives, LLVM bitcode device library for Triton, Mosaic, Numba); PyTorch 2.8 NVSHMEM integration; Triton-distributed | GPU-initiated comms become an AI-systems tool ([3.2.5 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3205.html); [PyTorch forum](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798); [Zheng et al.](https://arxiv.org/pdf/2504.19442)) |
| Nov 2025 | Graph500 No. 1 on NVSHMEM/IBGDA active messages; NCCL 2.28 device API with GIN | The flagship result and the flagship competitor arrive together ([NVIDIA, Dec 2025](https://blogs.nvidia.com/blog/h100-coreweave-graph500); [GIN paper](https://arxiv.org/abs/2511.15076v2)) |
| 2026 | NVSHMEM 3.7 and 3.8; ETH/NVIDIA "Demystifying NVSHMEM" study | Rubin support, new transports, and the first source-level measurement of where NVSHMEM is fast and slow |

The version that introduced IBGDA is reported as 2.6.0 by NVIDIA's own blog and as 2.7.0 by the [Unat et al. survey](https://arxiv.org/html/2409.09874v3); this note follows NVIDIA's account, which says it was introduced in 2.6.0 and improved in 2.7.0 and 2.8.0.

## ***How It Works***
---
*A device-side NVSHMEM call first asks "can I reach this PE with a pointer?". If yes, it is a memory operation over NVLink; if no, it becomes a network work request that either the GPU (IBGDA) or a CPU proxy hands to the NIC.*

### Fast Path and Slow Path

*Inside a node NVSHMEM is mostly address arithmetic; across nodes it is a small RDMA engine running on the SMs.*

```mermaid
flowchart TD
    A["Device call: nvshmem_put(dest, src, n, pe)"] --> B{"Is pe's heap mapped<br/>into my address space?"}
    B -- "yes: NVLink / PCIe P2P peer" --> C["Compute remote pointer:<br/>peer heap base + offset"]
    C --> D["Plain ld/st by the calling threads<br/>(TMA bulk copy if NVSHMEM_TMA_POLICY allows, 3.7+)"]
    B -- "no: other node" --> E{"IBGDA or GPUNetIO<br/>enabled?"}
    E -- yes --> F["SM writes WQE into a queue in GPU memory,<br/>updates doorbell record, rings NIC doorbell"]
    F --> G["NIC reads payload over GPUDirect RDMA,<br/>writes it into the remote GPU"]
    E -- no --> H["Write request into host-pinned proxy buffer"]
    H --> I["CPU proxy thread posts it with IB verbs,<br/>UCX or libfabric"]
    I --> G
```

- **Fast path:** when the peer heap is mapped, device put and get "become ordinary loads and stores through the computed remote pointer" ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)). Programs can also ask for that pointer directly and write to it themselves, which is what the introduction means by accessing NVLink peer memory "through a pointer" ([introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)). NVSHMEM 3.7 added TMA-backed NVLink put and get from global or shared memory, selected by `NVSHMEM_TMA_POLICY` ([3.7.0 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3700.html); see [[TMA and Asynchronous Copies]]).
- **Slow path transports:** `NVSHMEM_REMOTE_TRANSPORT` picks one of `ibrc` (the default), `ucx`, `libfabric`, `ibdevx`, `gpunetio` or `none`, and `NVSHMEM_IB_ENABLE_IBGDA=true` turns on GPU-initiated IB ([environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)). On HPE Slingshot it runs over libfabric's cxi provider ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)).

### IBGDA: The GPU Rings the NIC

*IBGDA (InfiniBand GPUDirect Async) moves the NIC's queues into GPU memory so an SM can do everything the CPU driver used to do.*

With IBRC, the GPU writes a descriptor to a host buffer, and a CPU proxy thread writes the NIC work queue entry (WQE), updates the doorbell record and rings the doorbell, then polls completions for the GPU. With IBGDA the SM "builds the NIC work descriptor and writes it directly to a WQ buffer" in GPU memory, updates the doorbell record there and rings the doorbell; the NIC fetches descriptor and data over GPUDirect RDMA and writes completions into GPU memory ([NVIDIA, 2022](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async)). The step-by-step diagram is in [[GPUDirect RDMA and Storage]].

| Benchmark (4 DGX A100, ConnectX-6 200 Gb/s) | IBRC (CPU proxy) | IBGDA |
|---|---|---|
| Scalar put rate (`shmem_p_bw`) | about 1.7 million ops/s | up to 180 million ops/s (NIC limit about 215); "almost 2000" with coalescing |
| Block put, messages under 1 KiB | baseline | up to 9.5x higher throughput |
| Smallest message at peak bandwidth | 16 KiB from 4+ CTAs | 2 KiB with 64 CTAs |
| All-to-all, 32 PEs, messages under 8 KiB | 128 to 256 µs, fluctuating | about 64 µs, steady |

Source: [NVIDIA, Nov 2022](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async). Knobs worth knowing: `NVSHMEM_IBGDA_NUM_RC_PER_PE` (reliable-connection queue pairs per peer, default 2), and `NVSHMEM_IBGDA_NIC_HANDLER`, where `auto` uses the SMs to ring the doorbell and falls back to the CPU if unsupported ([environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)).

### A Halo Exchange in Code

*The canonical NVSHMEM pattern: push your data straight into the neighbor's buffer, raise their flag in the same operation, and wait on your own flag.*

```cuda
#include <nvshmem.h>
#include <nvshmemx.h>

__global__ void ring_step(float *halo, const float *edge, size_t n,
                          uint64_t *flag, uint64_t iter) {
    int me    = nvshmem_my_pe();
    int right = (me + 1) % nvshmem_n_pes();

    nvshmemx_putmem_signal_block(halo, edge, n * sizeof(float),
                                 flag, iter, NVSHMEM_SIGNAL_SET, right);

    if (threadIdx.x == 0)
        nvshmem_signal_wait_until(flag, NVSHMEM_CMP_GE, iter);
    __syncthreads();
    // ... use halo[] from the left neighbor ...
}

// host side
nvshmem_init();
cudaSetDevice(nvshmem_team_my_pe(NVSHMEMX_TEAM_NODE));
float    *halo = (float *)   nvshmem_malloc(n * sizeof(float));
uint64_t *flag = (uint64_t *) nvshmem_malloc(sizeof(uint64_t));
cudaMemset(flag, 0, sizeof(uint64_t));
void *args[] = {&halo, &edge, &n, &flag, &iter};
nvshmemx_collective_launch((const void *)ring_step, 1, 256, args, 0, stream);
```

Line by line:

- `nvshmem_my_pe()` and `nvshmem_n_pes()` give this GPU's rank and the total, from inside the kernel; `right` is the next GPU in a ring.
- `nvshmemx_putmem_signal_block(...)` has the whole CTA cooperate on one transfer: copy `n` floats from local `edge` into `halo` **on PE `right`**, then set the 64-bit `flag` **on PE `right`** to `iter`. The signal is defined to mean the matching `dest` data has arrived ([signal API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)). If `right` is an NVLink peer this is a copy loop over a mapped pointer; if it is on another node it is an RDMA write followed by an RDMA atomic.
- `nvshmem_signal_wait_until(flag, NVSHMEM_CMP_GE, iter)` spins on **my own** `flag` until my left neighbor's put-with-signal for this iteration has landed. One thread waits, then `__syncthreads()` releases the CTA.
- Host: `nvshmem_init()` bootstraps the PEs (PMI by default, or MPI, SHMEM, plugin or unique-ID bootstrap via `NVSHMEM_BOOTSTRAP`; [environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)). Each PE picks its GPU by its rank within the node.
- `nvshmem_malloc` is collective, so `halo` and `flag` exist at the same offsets on every PE; that is what makes `halo` a valid remote destination.
- `cudaMemset` zeroes the flag. With VMM-backed heaps, NVSHMEM warns that async memset/memcpy can race with later NVSHMEM calls, so in real code use the async version and synchronize the stream first ([CUDA interactions](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)).
- `nvshmemx_collective_launch` is required because the kernel *waits* on another PE (see [[#Launching Kernels That Wait|below]]).

The bug left in on purpose: on iteration `iter+1`, my left neighbor may overwrite `halo` while I am still reading it from iteration `iter`. Real codes double-buffer `halo` (alternate two buffers by iteration parity) or send an acknowledgement signal back, which is the same flow-control problem as in [[Persistent Kernels and Stream-K]] pipelines.

### Ordering: fence, quiet and Signals

*NVSHMEM's memory model is weak: two puts to the same PE are not guaranteed to arrive in order, and a plain put says nothing about when it is visible. You buy ordering explicitly.*

| Tool | Guarantee | Cost model |
|---|---|---|
| `nvshmem_fence` | Orders earlier operations to the *same destination* before later ones; does not wait for completion | Cheap; lets the NIC keep pipelining |
| `nvshmem_quiet` | Waits until all earlier operations from this thread are complete and visible at their destinations | A round trip across the network on the slow path |
| put-with-signal | The signal update means its own `dest` data has arrived | One operation instead of put, quiet, signal |
| `nvshmemx_signal_counted_wait_until` (3.8) | Blocks until a counted signal reaches a value, *and* guarantees payload visibility; plain polling does not | Lets many senders feed one receiver |
| `nvshmemx_flush` (3.7) | The source buffer may be reused, without guaranteeing remote visibility | Cheaper than quiet when you only need the buffer back |

Sources: [Ma et al., 2026](https://arxiv.org/html/2606.05951v1); [signal API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html); [3.7.0 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3700.html). The signal page is blunt: "Without a memory-ordering operation, there is no implied ordering" with other transfers, and non-blocking put-with-signal calls can deliver out of order unless separated by `nvshmem_fence`. NVSHMEM also weakens one OpenSHMEM rule: data returned by blocking fetch operations is weakly ordered unless you add a fence ([introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html)). The underlying scopes and fences are the ones in [[CUDA Memory Model and Atomics]], at system scope, and testing such protocols is the subject of [[GPU Memory Model Testing and Verification]].

### Collectives and Teams

*NVSHMEM has barriers, broadcasts, all-reduce and friends, but its device collectives run on one thread group, so they suit small, latency-bound cases, not bandwidth-bound ones.*

- **Teams** are subsets of PEs (world, node-local, strided); each team owns one set of internal collective scratch, so a team cannot run two collectives concurrently from the same PE ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)).
- **Device collectives** run on a single thread, warp or block; grid-wide versions were left out deliberately. Multi-CTA execution exists only in the host `_on_stream` wrappers for fcollect, all-reduce and reduce-scatter, and needs NVLink SHARP (NVLS) (same source). NVSHMEM 3.2.5 added one-shot and two-shot NVLS all-reduce for FP16, BF16 and FP32 on NVLink 4 and 5 ([3.2.5 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3205.html)).
- **Measured on H200 (NVLink 4, ConnectX-7):** intra-node, the on-stream all-reduce reached 264 GB/s against NCCL NVLS at 276 GB/s, and for messages up to 64 KiB the device path took about 3.8 to 7.1 µs, beating NCCL Ring (4.7 to 8.9 µs) and NVLS (5.6 to 5.9 µs). Inter-node, NVSHMEM all-reduce stayed below 0.20 GB/s while NCCL reached 180 GB/s (Ring) and 252 GB/s (NVLS Tree) ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1)).

The lesson: use NVSHMEM for the one-sided, irregular traffic inside your kernels, and NCCL (see [[Multi-GPU Communication - NVLink and NCCL]]) for large collectives across nodes.

### Launching Kernels That Wait

*A kernel that spins on another GPU's signal can deadlock if the block it waits for, or the block that must send, never gets scheduled. NVSHMEM's launcher prevents the local half of that.*

`nvshmemx_collective_launch` "must be used to launch CUDA kernels that use NVSHMEM synchronization or collective APIs"; it is a cooperative launch, the grid must fit the size from `nvshmemx_collective_launch_query_gridsize` so all CTAs run concurrently, and it "does not synchronize or coordinate kernel launches across PEs" ([launch API](https://docs.nvidia.com/nvshmem/api/latest/api/launch.html)). The [CUDA interactions page](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html) lists the two remaining ways to deadlock: circular waits across PEs (one PE waits on a barrier before signaling while its peer waits on the signal before the barrier), and false dependencies when CUDA serializes separate streams onto one hardware queue. This is the multi-GPU version of the occupancy-bound spin-wait problem in [[Forward Progress and Inter-Block Synchronization]] and [[Cooperative Groups]].

### Active Messages and the Graph500 Record

*An active message carries data plus "what to do with it" (here: mark a vertex visited and add it to the next frontier). Aggregating them on the GPU, then shipping them with IBGDA, is what took the BFS record.*

NVIDIA's No. 1 Graph500 BFS (31st list, Nov 2025) used 8,192 H100 GPUs on just over 1,000 CoreWeave nodes to traverse 2.2 trillion vertices and 35 trillion edges at 410 trillion traversed edges per second. Its custom framework is built on IBGDA and the NVSHMEM interface so "active messaging runs entirely on GPUs"; messages are aggregated across hundreds of thousands of concurrent GPU threads instead of the few hundred threads of CPU designs. NVIDIA reports more than double comparable entries' performance, against a top-10 entry using about 9,000 nodes ([NVIDIA, Dec 10 2025](https://blogs.nvidia.com/blog/h100-coreweave-graph500)). The kernel-side load balancing behind it is in [[Graph Analytics on GPUs]].

### MoE Dispatch and Combine

*Expert parallelism sends each token to the GPUs holding its chosen experts (dispatch) and brings the outputs back (combine). Counts are known only on the device, which makes it the perfect NVSHMEM workload.*

- **DeepEP** (DeepSeek, 2025) built its kernels on NVSHMEM with IBGDA. Its high-throughput path runs eight world teams, one per local GPU slot: RDMA only between same-index GPUs across nodes, then NVLink forwarding inside the node (which hard-codes eight GPUs per node). Its low-latency path uses one global team; each warp group serves one expert, with one IBGDA put per payload and one atomic per final count ([Ma et al., 2026](https://arxiv.org/html/2606.05951v1); [NCCL EP paper](https://arxiv.org/html/2603.13606v3)).
- **PyTorch symmetric memory** ([[Symmetric Memory Programming in PyTorch]]) has an NVSHMEM backend (integration "available in PyTorch 2.8"; [forum](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)) with `all_to_all_vdev`, "an all-to-all-v operation using NVSHMEM, with split information provided on device", and 2D variants that reorder rank-major data to expert-major for dispatch and back for combine. Triton kernels can call NVSHMEM device functions such as `nvshmem.put(...)` under `@requires_nvshmem` ([PyTorch docs](https://docs.pytorch.org/docs/main/symmetric_memory.html)).
- **Triton-distributed** (ByteDance Seed, 2025) added OpenSHMEM primitives (`putmem_signal`, `signal_wait_until`, ...) to [[Triton]], lowered through NVSHMEM's bitcode library (rocSHMEM on AMD), with tile loads waiting on per-tile signals. It reported 1.09x to 44.97x over NCCL/RCCL baselines and 1.18x (dispatch) and 1.44x (combine) over DeepEP, though DeepEP won at 64 GPUs; at the time the bitcode library lacked IBGDA, so inter-node traffic used IBRC ([Zheng et al.](https://arxiv.org/pdf/2504.19442)).

The serving-side picture (EP layouts, load balancing) is in [[Expert Parallelism and MoE Serving]]. How these feed expert GEMMs is in [[Grouped GEMM and Ragged Batches]]; fusing the two is in [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]].

## ***Where It Is Now***
---
*As of November 2026: NVSHMEM is a mature, open-licensed library on its 3.x line with Rubin support, but NCCL's device API now competes for the same AI workloads, and AMD has its own counterpart in rocSHMEM.*

- **NVSHMEM 3.8.0** (docs updated Sep 16, 2026): host and device RMA regions that batch non-blocking puts and gets; counted-signal APIs for block-scoped transfers; multicast logical endpoints for NVLS fcollect and reductions; a collective-launch API that takes user CUDA launch attributes; experimental Rust bindings; NVSHMEM4Py 0.4.0 with Numba MLIR device bindings; multi-NIC IBRC and IBDevX; "Added CUDA 13.4 features for Vera Rubin architectures"; Blackwell and Rubin GPUs and Vera CPUs tested. The default IBGDA queue-pair mapping changed from per-CTA to `none` ([3.8.0 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3800.html)).
- **NVSHMEM 3.7.0** (docs updated Jun 8, 2026): GPUNetIO remote transport through DOCA, TMA-backed NVLink put/get, `nvshmemx_flush`, floating-point atomics, experimental logical endpoints and CFT handles, AWS contributions for EFA, C++17 minimum and Apache-2.0 licensing ([3.7.0 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3700.html)).
- **The rival:** NCCL 2.28's device API with GPU-Initiated Networking ([[NCCL Device API and GPU-Initiated Networking]]). On NVIDIA's EOS H100 cluster, GIN's GDAKI backend did small put-with-signal round trips in 16.7 µs versus 24.3 µs for NVSHMEM IBGDA ([GIN paper](https://arxiv.org/abs/2511.15076v2)), DeepEP V2 "switched from the NVSHMEM backend to the more lightweight NCCL Gin backend" ([DeepEP](https://github.com/deepseek-ai/DeepEP)), and NVIDIA's NCCL EP (2026) offers one expert-parallel API over GIN with low-latency and high-throughput modes and claims an order-of-magnitude smaller memory footprint for its low-latency design ([NCCL EP](https://arxiv.org/html/2603.13606v3)).
- **The measured picture:** the ETH Zürich and NVIDIA study of NVSHMEM 3.3.9 on H200 found 313 GB/s intra-node bulk put (about 1.8 to 2.5 µs) and 48 GB/s inter-node, scalar `g` slow everywhere (under 9 GB/s intra-node, 1.28 GB/s inter-node) because each thread waits for its value, and multi-CTA collective support as the clear weakness ([Ma et al., Jun 2026](https://arxiv.org/html/2606.05951v1)).
- **AMD:** rocSHMEM (3.8.0 docs) has IPC (intra-node), RO (reverse offload through a host proxy) and GDA (GPU Direct Async, "no host (CPU) involvement in the critical path") backends, which can all be built together; inter-node needs AMD Pollara, Broadcom Thor 2 or ConnectX-7 NICs ([rocSHMEM build docs](https://rocm.docs.amd.com/projects/rocSHMEM/en/latest/build.html); see [[ROCm and HIP]]). AMD's MORI expert-parallel library builds on it ([NCCL EP](https://arxiv.org/html/2603.13606v3)).
- **Users today:** cuFFTMp (NVSHMEM or NCCL backend; see [[FFT on GPUs]]), PyTorch symmetric memory, Triton-distributed, [[Megakernels]] that turn all-reduce into NVSHMEM-signaled transfer tasks, scientific stencils and solvers, and graph analytics.

## ***Trade-offs & Open Problems***
---
*NVSHMEM trades convenience and safety for control: you get the lowest-latency path into another GPU's memory, and you own the buffers, ordering and deadlock avoidance.*

- **Symmetric heap rigidity.** The heap size is set up front (1 GiB default), allocation is collective with a barrier, and the allocator is a host-side first-fit list that is O(n) in free chunks ([environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html); [Ma et al.](https://arxiv.org/html/2606.05951v1)). Dynamic, per-request buffers (as in LLM serving) fit awkwardly.
- **SMs spent on communication.** Device-initiated sends run on SMs that would otherwise do math, and reaching full inter-node rate needs many CTAs and queue pairs (the worked example above). Copy-engine collectives in NCCL exist precisely to give those SMs back (see [[Distributed GPU Shuffles]]).
- **Weak ordering is easy to get wrong.** Polling a flag without the right signal semantics can read stale payload; fence vs quiet vs flush must be chosen per pattern.
- **Deadlock.** Cross-PE spin-waits need cooperative launch, careful stream placement, and no circular waits ([CUDA interactions](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)).
- **Collectives across nodes.** Single-CTA device collectives are far behind NCCL inter-node; NVSHMEM is not a drop-in collective library.
- **Topology assumptions.** High-throughput designs such as DeepEP's hard-code eight NVLink GPUs per node; rack-scale NVLink (NVL72) and multi-NIC nodes change the best routing, and 3.8 is still adding multi-NIC and locality-domain support.
- **Resource footprint.** Queue pairs per peer per PE grow with cluster size; NCCL EP's claimed memory savings show this is a live issue ([NCCL EP](https://arxiv.org/html/2603.13606v3)).
- **Portability.** OpenSHMEM semantics are shared, but NVSHMEM, rocSHMEM and Intel SHMEM differ in transports and in which features run without a host proxy ([Unat et al.](https://arxiv.org/html/2409.09874v3)). HPE, Intel, AMD and lab authors proposed a vendor-neutral GPU-aware OpenSHMEM addendum for CUG 2026 (a GPU-attached symmetric heap, capability queries, tiered device-initiated features), but it is a proposal, not yet a standard ([Ravi et al., 2026](https://arxiv.org/pdf/2607.08006)).
- **Open question:** whether AI frameworks standardize on NCCL's device API (one library for collectives and GPU-initiated traffic) or keep NVSHMEM for its richer PGAS model and HPC user base.

## ***Resources***
---
*Primary sources first, then measurements and the AI-systems users.*

**Primary documentation**
- [NVSHMEM introduction](https://docs.nvidia.com/nvshmem/api/latest/introduction.html), [signal API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html), [memory API](https://docs.nvidia.com/nvshmem/api/latest/gen/api/memory.html), [launch API](https://docs.nvidia.com/nvshmem/api/latest/api/launch.html), [NVSHMEM and the CUDA model](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html), [environment variables](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html).
- Release notes: [3.2.5](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3205.html), [3.7.0](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3700.html), [3.8.0](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-3800.html).
- [rocSHMEM build docs](https://rocm.docs.amd.com/projects/rocSHMEM/en/latest/build.html): AMD's counterpart.

**Papers and posts**
- [GPU-Centric Communication on NVIDIA GPU Clusters with InfiniBand: A Case Study with OpenSHMEM](https://www.ornl.gov/publication/gpu-centric-communication-nvidia-gpu-clusters-infiniband-case-study-openshmem): Potluri et al., HiPC 2017. The origin.
- [NVSHMEM: A PGAS Library for GPU Clusters](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9677-nvshmem-a-pgas-library-for-gpu-clusters.pdf): GTC 2019 slides.
- [Scaling Scientific Computing with NVSHMEM](https://developer.nvidia.com/blog/scaling-scientific-computing-with-nvshmem): NVIDIA, Aug 2020.
- [Improving Network Performance of HPC Systems Using NVSHMEM and GPUDirect Async](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async): NVIDIA, Nov 2022. IBGDA.
- [The Landscape of GPU-Centric Communication](https://arxiv.org/html/2409.09874v3): Unat et al. Taxonomy of host-native to device-native communication.
- [Toward a Unified GPU-Aware OpenSHMEM Specification](https://arxiv.org/pdf/2607.08006): Ravi et al., CUG 2026.
- [Demystifying NVSHMEM](https://arxiv.org/html/2606.05951v1): Ma, Shen, Chen, Langer, Kraus, Glick, Belusar, Hammond, Hoefler, Jun 2026. Source-level internals and H200 measurements.

**AI systems on top**
- [DeepEP](https://github.com/deepseek-ai/DeepEP): DeepSeek's expert-parallel kernels.
- [GPU-Initiated Networking for NCCL](https://arxiv.org/abs/2511.15076v2): Hamidouche et al., Nov 2025.
- [NCCL EP](https://arxiv.org/html/2603.13606v3): NVIDIA, 2026. Unified expert-parallel API over GIN, with a survey of EP libraries.
- [Triton-distributed](https://arxiv.org/pdf/2504.19442): Zheng et al., 2025.
- [PyTorch symmetric memory](https://docs.pytorch.org/docs/main/symmetric_memory.html) and [the SymmetricMemory introduction](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798).
- [Record-breaking Graph500 run on H100s](https://blogs.nvidia.com/blog/h100-coreweave-graph500): NVIDIA, Dec 2025.

## ***Related Notes***
---
*NVSHMEM sits between NCCL's collectives above it and GPUDirect's data path below it.*

- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch, NCCL collectives and the NCCL device API that now competes with NVSHMEM.
- [[GPUDirect RDMA and Storage]] — The data path under IBGDA, with the doorbell sequence diagram and GIN.
- [[Graph Analytics on GPUs]] — The Graph500 record built on NVSHMEM active messages.
- [[Distributed GPU Shuffles]] — Query-engine all-to-all exchanges, a candidate for device-side puts.
- [[Grouped GEMM and Ragged Batches]] — The expert GEMMs that MoE dispatch feeds.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Fusing NVSHMEM-style dispatch with expert GEMMs.
- [[Megakernels]] — All-reduce as NVSHMEM-signaled tasks inside one persistent kernel.
- [[CUDA Memory Model and Atomics]] — Scopes, fences and system-scope atomics behind fence and quiet.
- [[Forward Progress and Inter-Block Synchronization]] — Why spin-waiting kernels deadlock without co-residency.
- [[Cooperative Groups]] — Cooperative launch, and why multi-device groups were removed in CUDA 13.
- [[TMA and Asynchronous Copies]] — The engine behind NVSHMEM 3.7's TMA-backed NVLink puts.
- [[Triton]] — Kernels that call NVSHMEM device functions through Triton-distributed and PyTorch.
- [[Symmetric Memory Programming in PyTorch]] — PyTorch's multi-backend wrapper over NVSHMEM, CUDA and NCCL symmetric buffers.
- [[ROCm and HIP]] — AMD's stack, home of rocSHMEM.
- [[FFT on GPUs]] — cuFFTMp, a library user of NVSHMEM.
- [[Coherent CPU-GPU Superchips]] — Grace platforms, where IBGDA support has been experimental.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Rack-scale NVLink memory, IMEX and the CFT handles NVSHMEM can route through.
- [[Compute Fabric Transport and Logical Endpoints]] — How CFT handles and logical endpoints work, and why NVSHMEM's path has no error reporting.
- [[Mixture of Experts]] — The models whose expert parallelism drives DeepEP.
- [[Expert Parallelism and MoE Serving]] — EP layouts, DeepEP and NCCL EP from the serving side.
- [[GPU Cluster Infrastructure]] — The InfiniBand and RoCE fabrics IBGDA runs on.
- [[RDMA and Datacenter Transports]] — RDMA queue pairs and transports from the distributed-systems side.
- [[Kernel Bypass Networking]] — Verbs and user-space networking from the operating-system side.
- [[Compute-Communication Overlap for Tensor Parallelism]] — FLUX and other fused tensor-parallel GEMMs that write output tiles to peers and wait on arrival signals.
- [[UCX and UCXX for GPU Communication]] — The host-driven point-to-point library behind NVSHMEM's `ucx` remote transport, now growing its own GPU device API.
- [[NCCL Device API and GPU-Initiated Networking]] — NCCL's device-side rival: windows, signals by index, GDAKI and proxy backends, DeepEP V2 and NCCL EP.
