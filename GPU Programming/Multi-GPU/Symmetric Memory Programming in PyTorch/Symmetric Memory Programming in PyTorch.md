---
aliases:
  - PyTorch Symmetric Memory
  - SymmetricMemory
  - symm_mem
  - torch.distributed._symmetric_memory
tags:
  - gpu-programming
  - multi-gpu
  - pytorch
  - symmetric-memory
  - nvshmem
  - nccl
  - triton
  - communication
status: complete
sources:
  - https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt
  - https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt
  - https://docs.pytorch.org/docs/2.10/_sources/symmetric_memory.md.txt
  - https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798
  - https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487
  - https://pytorch.org/blog/pytorch-2-9/
  - https://pytorch.org/blog/pytorch-2.11-release/
  - https://pytorch.org/blog/pytorch-2-12/
  - https://pytorch.org/blog/pytorch-2-14-release-blog/
  - https://pytorch.org/blog/pytorch-2-15-release-blog/
  - https://dev-discuss.pytorch.org/t/release-2-16-0-key-dates/3472
  - https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27
  - https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/
  - https://arxiv.org/pdf/2607.16100
  - https://github.com/pytorch/pytorch/pull/154580
  - https://docs.vllm.ai/en/v0.10.2/api/vllm/distributed/device_communicators/symm_mem.html
  - https://sessionize.com/api/v2/s2rq62nk/view/markdown/session/1256215
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Symmetric Tensors and the Rendezvous Handle|Symmetric Tensors and the Rendezvous Handle]]
    - [[#Signal Pads|Signal Pads]]
    - [[#Multicast Addresses|Multicast Addresses]]
    - [[#Three Backends|Three Backends]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Allocate, Rendezvous, Copy|Allocate, Rendezvous, Copy]]
    - [[#Built-In Collectives - One-Shot, Two-Shot and Multimem|Built-In Collectives - One-Shot, Two-Shot and Multimem]]
    - [[#A Cost Model With Real Numbers|A Cost Model With Real Numbers]]
    - [[#Writing Your Own Kernel in Triton|Writing Your Own Kernel in Triton]]
    - [[#Scale-Out - NVSHMEM and rocSHMEM Inside Triton|Scale-Out - NVSHMEM and rocSHMEM Inside Triton]]
    - [[#MoE Dispatch and Combine - all_to_all_vdev|MoE Dispatch and Combine - all_to_all_vdev]]
    - [[#The NCCL Backend - Ordinary Collectives on Symmetric Buffers|The NCCL Backend - Ordinary Collectives on Symmetric Buffers]]
    - [[#Memory Pools and CUDA Graphs|Memory Pools and CUDA Graphs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*PyTorch symmetric memory (`torch.distributed._symmetric_memory`, still alpha) lets every rank allocate the same tensor, swap handles once, and then read and write its peers' copies directly, from Python, CUDA or Triton. It is PyTorch's way of exposing the "one big GPU" model that NVLink and NVSHMEM make possible.*

- **What it is:** an allocator plus a handshake. `symm_mem.empty()` allocates a tensor "with identical semantics to `torch.empty()`" but from a special allocator; `symm_mem.rendezvous(t, group)` "performs the required handle exchange and memory mapping under the hood" and returns a handle with every peer's buffer pointer, a multicast pointer and per-rank signal pads ([SymmetricMemory post, Feb 2025](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)).
- **What you get for free:** ops under `torch.ops.symm_mem`: `one_shot_all_reduce`, `two_shot_all_reduce_`, `multimem_all_reduce_`, `multimem_all_gather_out`, the MoE all-to-all-v family (`all_to_all_vdev`, `all_to_all_vdev_2d`, `all_to_all_vdev_2d_offset`), `tile_reduce`, and the fused async-TP matmuls ([PyTorch docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).
- **What you can build:** your own kernels. A Triton kernel loads straight from peer buffers inside one node, or calls `nvshmem.put(...)` under `@requires_nvshmem` to reach other nodes ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)).
- **Backends:** CUDA (driver virtual-memory mapping, one NVLink domain), NVSHMEM (adds RDMA across nodes), NCCL (window registration, which also speeds up ordinary `dist.all_reduce` and enables copy-engine collectives). rocSHMEM covers AMD since PyTorch 2.12; an XPU backend landed in 2.14 ([2.12](https://pytorch.org/blog/pytorch-2-12/), [2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).
- **Status (Dec 2026):** still a private, alpha module whose API "may change", yet used under the hood by async tensor parallelism, vLLM's all-reduce path and MoE dispatch work, with PyTorch 2.16 due December 17, 2026 ([key dates](https://dev-discuss.pytorch.org/t/release-2-16-0-key-dates/3472)).

## ***The Problem***

---

*Collective libraries hand you whole operations ("all-reduce this tensor"), but the fastest multi-GPU code now needs smaller pieces: a single peer read, a flag, a write from inside a matmul. Before symmetric memory, getting those pieces from PyTorch meant leaving PyTorch.*

The PyTorch team's own framing is a trend in how NVLink bandwidth gets used: from NCCL's rail-optimized collectives in 1D data parallelism, to explicit per-traffic allocation in 2D+ parallelism, to copy-engine peer-to-peer overlap, and finally to "compute kernels that issue NVLink communication directly." Each step needs "finer-grained primitives" than `all_reduce`/`all_gather` ([SymmetricMemory post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)).

Three concrete pains drove it:

| Pain | Why a collective library doesn't solve it | What symmetric memory offers |
|---|---|---|
| **Small-message latency.** Decode-time tensor parallelism sends many kilobyte-sized all-reduces. | NCCL's general ring kernel took 11.0 µs for a small all-reduce on 4 GB200 GPUs in one 2026 study ([Shen et al.](https://arxiv.org/pdf/2607.16100); [[Multi-GPU Communication - NVLink and NCCL]]). | One-shot kernels that just load every peer's buffer and add, with one cheap barrier. |
| **Overlap with compute.** All-gather before a matmul and reduce-scatter after it sit on the critical path. | A collective is one opaque kernel; you can't start the matmul on the first chunk that arrives. | Fused or micro-pipelined matmul + communication ([[Compute-Communication Overlap for Tensor Parallelism]]). |
| **Irregular patterns.** MoE token dispatch is an all-to-all whose sizes are only known on the GPU. | `all_to_all_single` needs split sizes on the host, forcing a device-to-host sync each layer. | `all_to_all_vdev`, which reads the splits from device memory ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)). |

Before this module, the options were writing CUDA IPC code by hand (as vLLM's custom all-reduce did), linking NVSHMEM yourself ([[GPU-Initiated Communication with NVSHMEM]]), or using Transformer Engine's Userbuffers. None of them gave a PyTorch tensor you could pass to both `torch.mm` and a Triton kernel that also writes into a neighbour's copy.

## ***Foundations***

---

*Four ideas: the symmetric tensor, the handle that maps peers in, signal pads for synchronization, and the multicast address. Everything else is ops built on them.*

### Symmetric Tensors and the Rendezvous Handle

- **Symmetric** means every rank in the group allocates a buffer of the same size, in the same order, so "buffer k on rank j" is well defined. That is the same contract as NVSHMEM's symmetric heap; the docs insist "`empty` and `rendezvous` must be called in the same order on all ranks" ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).
- **Peer access over NVLink** works by virtual addressing: the CUDA driver's virtual memory management (VMM) API maps a peer's physical allocation into the local virtual address space, after which SM loads and stores or the copy engines reach remote HBM like local memory ([SymmetricMemory post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)).
- **The handle** that `rendezvous` returns exposes, per the docs: `buffer_ptrs` (one raw pointer per rank), `multicast_ptr`, and `signal_pad_ptrs`; the design post also shows `get_buffer(rank, shape, dtype)`, which wraps a peer's memory as an ordinary tensor, and `barrier(channel=...)`.

### Signal Pads

- Each symmetric allocation carries a small **signal pad**, a block of flags that peers write to say "my data is ready" or "I'm done reading yours" ([SymmetricMemory post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)).
- The synchronization primitives are "CUDA graph-friendly": a successful sync "resets the signal pad to 0", so the same captured kernel can run again without a host-side reset (same post). See [[CUDA Graphs]] and [[CUDA Memory Model and Atomics]] for why those flags need release/acquire ordering.
- Since PyTorch 2.14 the pad sits at the *front* of every allocation on all three backends, and only the pad is zeroed at allocation, so large allocations no longer pay a full memset and a recycled block can't inherit stale flags ([2.14 notes](https://pytorch.org/blog/pytorch-2-14-release-blog/)).

### Multicast Addresses

- From NVSwitch V3 (Hopper-generation NVLink), a GPU can issue `multimem` instructions on a **multicast address**: a store is broadcast to every GPU in the team, and a reducing load asks the switch to fetch from all of them and return the sum (NVLink SHARP, or NVLS) ([SymmetricMemory post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798); [Hopper in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
- The driver exposes this through a multicast object that binds physical allocations from several devices; [[Multi-GPU Communication - NVLink and NCCL]] walks through `cuMulticastCreate` and friends. `hdl.multicast_ptr` is that address, already set up.
- `multimem_*` ops require this hardware: "On NVIDIA GPUs, NVLink SHARP is required" ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)).

### Three Backends

`symm_mem.set_backend(...)` picks how the memory is allocated and shared; `get_backend()` reads it back.

| Backend | How peers reach each other | Reach | Best for |
|---|---|---|---|
| **CUDA** | Driver VMM mapping of peer allocations, plus multicast objects | One NVLink domain (8-GPU node, or NVL72 rack) | Low-latency intra-node collectives, async TP, custom Triton kernels |
| **NVSHMEM** | NVSHMEM symmetric heap; NVLink loads/stores inside a node, RDMA (IBGDA or proxy) across nodes | Multi-node | Device-initiated puts and gets, MoE all-to-all-v, Triton kernels that call `nvshmem.*` |
| **NCCL** | NCCL window registration (`ncclCommWindowRegister` with `NCCL_WIN_COLL_SYMMETRIC`, NCCL 2.27+) | NCCL's symmetric kernels: one NVLink domain; device API adds more | Making ordinary `dist.*` collectives faster, copy-engine collectives |

Sources: [PyTorch 2.9 post](https://pytorch.org/blog/pytorch-2-9/) ("currently supported backends: `CUDA` and `NVSHMEM`"); [NCCL 2.27 post](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27); [PyTorch 2.14 notes](https://pytorch.org/blog/pytorch-2-14-release-blog/). AMD uses rocSHMEM in place of NVSHMEM ([2.12](https://pytorch.org/blog/pytorch-2-12/)); Intel XPU has its own scale-up backend ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).

```mermaid
flowchart LR
    subgraph Rank0["Rank 0"]
        A0["symm_mem.empty()"] --> R0["rendezvous(t, group)"]
    end
    subgraph Rank1["Rank 1 ... N-1"]
        A1["symm_mem.empty()"] --> R1["rendezvous(t, group)"]
    end
    R0 <-->|"exchange handles<br/>(collective, same order)"| R1
    R0 --> H["Handle<br/>buffer_ptrs[N]<br/>signal_pad_ptrs[N]<br/>multicast_ptr"]
    H --> U1["Python: get_buffer + copy_<br/>(copy engines)"]
    H --> U2["torch.ops.symm_mem.*<br/>(built-in kernels)"]
    H --> U3["Your CUDA / Triton kernel<br/>(SM loads, stores, multimem)"]
    H --> U4["NVSHMEM / rocSHMEM device calls<br/>(cross-node puts)"]
```

## ***How We Got Here***

---

*Symmetric memory started as plumbing for async tensor parallelism in late 2024, became a public alpha programming model in 2025, gained NVSHMEM, NCCL and AMD backends, and in 2026 started to disappear under ordinary collectives.*

```mermaid
timeline
    title PyTorch symmetric memory
    2024 : Async TP in torchtitan built on SymmetricMemory and copy-engine P2P
    2025 : Feb design post on harnessing NVLink programmability : 2.8 NVSHMEM integration : Jul NCCL 2.27 symmetric kernels : Oct 2.9 public alpha with docs, MoE all_to_all_vdev, Triton NVSHMEM plugin
    2026 : Mar 2.11 MemPool for CUDA and NVSHMEM backends : May 2.12 rocSHMEM on AMD : Sep 2.14 NCCL backend fixes, one-sided get, graph capture with symmetric pools, XPU : Oct 2.15 rewritten NCCL backend by default : Dec 2.16 due Dec 17
```

| When | Step | Why it mattered |
|---|---|---|
| Sep 2024 | Async TP in torchtitan: decomposed matmuls, copy-engine transfers, symmetric buffers with signal pads; up to ~29% forward-pass speedup on Llama 3 on 64 H100s ([post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)) | First production user; showed copy engines could move data without stealing SMs from the matmul. |
| Feb 19, 2025 | Design post by Yifu Wang (credits Horace He and Luca Wehrstedt) lays out `empty`/`rendezvous`, signal pads, multicast, and five applications: decomposed async TP, single-kernel async TP in CUTLASS and in Triton, low-latency and NVLS collectives, low-contention copy-engine all-gather/reduce-scatter ([post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)) | Turned an internal helper into a programming model for "harnessing NVLink programmability". |
| 2025 | "Integration with NVSHMEM is available in PyTorch 2.8" (comment on the same post) | Cross-node reach through RDMA, and device-initiated puts from kernels. |
| Jul 14, 2025 | NCCL 2.27 symmetric kernels: buffers registered at matching offsets give "up to 9x reduction in latency for small message sizes" ([NVIDIA](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27)) | Gave PyTorch a third backend and a way to speed up existing `dist.*` calls. |
| Oct 15, 2025 | PyTorch 2.9 headlines "Symmetric memory that enables easy programming of multi-GPU kernels"; ships one-shot/two-shot/multimem collectives, MoE `all_to_all_vdev*`, and the "NVSHMEM plugin for Triton" ([2.9 post](https://pytorch.org/blog/pytorch-2-9/)) | Public alpha. |
| Mar 23, 2026 | 2.11: MemPool support for CUDA and NVSHMEM backends; NCCL higher-precision reduce-scatter across NVLink plus network (NCCL 2.29) ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)) | Any op's output can land in symmetric memory, no extra copy. |
| May 13, 2026 | 2.12: rocSHMEM ports the NVSHMEM-based ops ("point-to-point, broadcast, all-to-all, and MoE-oriented 2D AllToAllv") to AMD ([2.12](https://pytorch.org/blog/pytorch-2-12/)) | First non-NVIDIA scale-out backend. |
| Sep 2, 2026 | 2.14: NCCL backend fixes (`barrier()` had raised not-implemented, pad wasn't zeroed), one-sided `get`, CUDA graphs over multiple memory pools, XPU backend, documented path to NCCL symmetric kernels from ordinary collectives ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)) | The NCCL backend became usable; symmetric memory became graph-capturable. |
| Oct 28, 2026 | 2.15: "every job that uses `nccl` runs on our rewritten backend by default" ([2.15](https://pytorch.org/blog/pytorch-2-15-release-blog/)) | The rewritten backend carries one-sided windows (`ncclPut`/`ncclGet`) that overlap with symmetric memory's job. |

## ***How It Works***

---

*There are four ways to use a symmetric tensor, from least to most code: call a built-in op, copy with `copy_` through the handle, write a Triton or CUDA kernel against raw pointers, or call NVSHMEM/rocSHMEM device functions from Triton. The cost model below explains why there are three all-reduce kernels instead of one.*

### Allocate, Rendezvous, Copy

The docs' "hello world":

```python
import torch.distributed._symmetric_memory as symm_mem

t = symm_mem.empty(128, device=torch.device("cuda", rank))
hdl = symm_mem.rendezvous(t, group)
torch.ops.symm_mem.one_shot_all_reduce(t, "sum", group)
```

- **Line 1** imports the private module (the leading underscore is the alpha marker).
- **Line 3** allocates 128 elements from the symmetric allocator on this rank's GPU. Every rank must run the same line.
- **Line 4** is the collective handshake: ranks exchange memory handles, map each other's buffers, and get back `hdl`. It is called once per allocation, not per use.
- **Line 5** runs a built-in all-reduce. Ops live in the `torch.ops.symm_mem` namespace, which "is not a Python module" and can't be imported ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).

The design post's host-side pattern for moving data with the copy engines, adapted:

```python
t = symm_mem.empty(4096, device="cuda")
hdl = symm_mem.rendezvous(t, dist.group.WORLD)
peer = hdl.get_buffer(next_rank, t.shape, t.dtype)

hdl.barrier(channel=0)   # everyone's t is written
t.copy_(peer)            # pull: copy-engine read from next_rank's HBM
hdl.barrier(channel=0)   # nobody overwrites t until all pulls finish
```

- **`get_buffer`** returns a normal tensor whose storage is the peer's memory; `copy_` on it becomes a peer-to-peer DMA on the copy engines, so no SM is used. The post shows push (`peer.copy_(t)`) and direct (`torch.add` writing into a peer buffer) the same way ([post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)).
- **The two barriers** are the whole synchronization story: before reading a peer you need it to have finished writing; after, it must not overwrite what you are still reading. Forgetting either gives silently wrong data, not an error.

### Built-In Collectives - One-Shot, Two-Shot and Multimem

All three take a symmetric input and only support `"sum"` ([docs](https://docs.pytorch.org/docs/2.10/_sources/symmetric_memory.md.txt)).

| Op | Algorithm | Barriers | Bytes each GPU moves over NVLink (message $S$, $N$ GPUs) |
|---|---|---|---|
| `one_shot_all_reduce` | Each GPU reads all $N-1$ peer buffers and sums locally | 1 (before reading; plus one at the end so buffers can be reused) | $(N-1)S$ in |
| `two_shot_all_reduce_` | Reduce-scatter (each GPU sums its $1/N$ slice from all peers), then all-gather the slices | 2 or more | $\tfrac{2(N-1)}{N}S$ |
| `multimem_all_reduce_` | Each GPU does a reducing `multimem` load of its $1/N$ slice (switch sums), then a `multimem` store (switch broadcasts) | 1 or 2 | about $\tfrac{2}{N}S$ on its own link; the switch does the rest |
| `multimem_all_gather_out` | Each GPU multicast-stores its shard | 1 | about $\tfrac{1}{N}$ of the output |

The traffic column is a first-order model that ignores protocol overhead; it follows from the algorithm descriptions in the [design post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798) and the [ETH Zurich and NVIDIA latency study](https://arxiv.org/pdf/2607.16100). The post's own summary: NVLS collectives are "generally superior when NVSwitch V3+ is available."

```mermaid
sequenceDiagram
    participant G0 as GPU 0
    participant G1 as GPU 1
    participant G2 as GPU 2 ... N-1
    Note over G0,G2: one_shot_all_reduce on a symmetric buffer
    G0->>G1: signal pad: "my buffer is ready"
    G1->>G0: signal pad: "my buffer is ready"
    G2->>G0: signal pad (and to every other peer)
    G0->>G1: load buffer_ptrs[1] (NVLink read)
    G0->>G2: load buffer_ptrs[2..N-1]
    Note over G0: sum N partials locally, write output
    G0->>G1: signal pad: "done reading, you may reuse"
```

### A Cost Model With Real Numbers

Write the time for one all-reduce as a fixed cost per synchronization step plus bytes over bandwidth:

$$T \approx k\,\alpha + \frac{V}{B}$$

In words: $k$ barriers each costing $\alpha$, plus $V$ bytes each GPU has to pull or push through its link at bandwidth $B$.

**Numbers.** An H100's NVLink is 900 GB/s counting both directions, so $B \approx 450$ GB/s each way (see the worked example in [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]; [Hopper in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)). For $\alpha$, the ETH and NVIDIA study measured that "each global barrier costs more than 1 µs" on GB200 and that two barriers were about 40% of a ~5 µs small all-reduce on 4 GPUs ([Shen et al.](https://arxiv.org/pdf/2607.16100)). Take $\alpha = 1$ µs and $N = 8$:

| Message $S$ | One-shot ($k=2$, $V=7S$) | Two-shot ($k=3$, $V=1.75S$) | Multimem ($k=2$, $V=0.25S$) |
|---|---|---|---|
| 64 KiB (65,536 B) | 2 + 1.02 = **~3.0 µs** | 3 + 0.25 = ~3.3 µs | 2 + 0.04 = ~2.0 µs |
| 1 MiB (1,048,576 B) | 2 + 16.3 = ~18.3 µs | 3 + 4.1 = ~7.1 µs | 2 + 0.58 = **~2.6 µs** |

Reading it:

- **Small messages:** bandwidth barely matters, so the kernel with the fewest barriers wins. Without NVLS, one-shot beats two-shot, which is why decode-time inference loves it.
- **Medium messages:** one-shot's $7S$ of traffic swamps it; two-shot cuts traffic by 4x for the price of one more barrier.
- **With NVLS:** multimem wins at both sizes because the switch does the reduction. At larger scale the ETH study found the fastest kernels were "primarily multicast variants that leverage the `multimem.ld_reduce` instruction."
- This is a model, not a benchmark; real kernels overlap the barrier with the first loads, use several channels, and hit memory-system limits before link limits.

### Writing Your Own Kernel in Triton

The docs' Triton one-shot all-reduce, lightly annotated ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)):

```python
@triton.jit
def one_shot_all_reduce_kernel(buf_tuple, signal_pad_ptrs, output_ptr,
                               numel: tl.constexpr, rank: tl.constexpr,
                               world_size: tl.constexpr, BLOCK_SIZE: tl.constexpr):
    ptx_utils.symm_mem_sync(signal_pad_ptrs, None, rank, world_size,
                            hasSubsequenceMemAccess=True)
    pid = tl.program_id(axis=0)
    block_start = pid * BLOCK_SIZE
    while block_start < numel:
        offsets = block_start + tl.arange(0, BLOCK_SIZE)
        mask = offsets < numel
        acc = tl.zeros((BLOCK_SIZE,), dtype=tl.bfloat16)
        for i in tl.static_range(world_size):
            buffer_rank = buf_tuple[i]
            x = tl.load(buffer_rank + offsets, mask=mask)
            acc += x
        tl.store(output_ptr + offsets, acc, mask=mask)
        block_start += tl.num_programs(axis=0) * BLOCK_SIZE
    ptx_utils.symm_mem_sync(signal_pad_ptrs, None, rank, world_size,
                            hasPreviousMemAccess=True)
```

- **Arguments:** `buf_tuple` holds one pointer per rank (from `hdl.buffer_ptrs`), `signal_pad_ptrs` comes from the handle too. `rank` and `world_size` are compile-time constants so the peer loop unrolls.
- **First sync:** a barrier over the signal pads. `hasSubsequenceMemAccess=True` (the docs' spelling) tells it memory accesses follow, so it must have acquire semantics: no load below may run before every peer has signalled.
- **The `while` loop** is a grid-stride loop: each program handles one `BLOCK_SIZE` chunk, then jumps ahead by the whole grid, so a small grid covers any `numel`.
- **The `static_range` loop** reads the same offsets from every rank's buffer over NVLink (`tl.load` on a peer pointer is an ordinary global load) and accumulates. Note the docs' toy accumulates in `bfloat16`; production kernels accumulate in `float32`.
- **Final sync:** `hasPreviousMemAccess=True` gives release semantics: this rank's reads are complete before it tells peers they may overwrite their buffers.
- **Where `ptx_utils` comes from:** the docs don't show the import; they point to Meta's `meta-pytorch/kraken` repository "for more Triton utilities and examples."

Because the kernel is plain Triton, you can fuse work around the communication: an RMSNorm after the sum, a quantize before the store. That fusion, not raw all-reduce speed, is the main reason to write your own ([[Kernel Fusion]]; [[Triton]]).

### Scale-Out - NVSHMEM and rocSHMEM Inside Triton

Loads through `buffer_ptrs` only work where memory is mapped, so inside one NVLink domain. To cross nodes, "multi-node access uses RDMA NICs" through NVSHMEM or rocSHMEM, which provide put and get ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)):

```python
import torch.distributed._symmetric_memory._nvshmem_triton as nvshmem
from torch.distributed._symmetric_memory._nvshmem_triton import requires_nvshmem

@requires_nvshmem
@triton.jit
def my_put_kernel(dest, src, nelems, pe):
    nvshmem.put(dest, src, nelems, pe)
```

- **`@requires_nvshmem`** tells Triton to link NVSHMEM's device library; at compile time it searches system paths for that library and includes it if found ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)).
- **`nvshmem.put(dest, src, nelems, pe)`** is a one-sided write of `nelems` elements into `dest` on processing element `pe`; `dest` must be symmetric so the same address is valid on the target. Over NVLink this becomes stores; over InfiniBand, an RDMA write. See [[GPU-Initiated Communication with NVSHMEM]] for fences, `quiet` and signals, which you need before the receiver can trust the data.
- **AMD:** rocSHMEM support (2.12) ports the same ops to ROCm with "a dedicated compilation unit to handle API and warp-size differences" ([2.12](https://pytorch.org/blog/pytorch-2-12/)). An AMD talk at PyTorch Conference NA (Oct 20, 2026) describes rocSHMEM device calls exposed as Triton primitives and "a backend-agnostic layer" so one Triton kernel runs on both vendors ([session](https://sessionize.com/api/v2/s2rq62nk/view/markdown/session/1256215)). See [[ROCm and HIP]].

### MoE Dispatch and Combine - all_to_all_vdev

Mixture-of-experts layers ([[Mixture of Experts]]) send each token to the ranks holding its experts. The sizes come out of the router *on the GPU*. A host-side `all_to_all_single` needs those splits on the CPU, which stalls the stream every layer. The NVSHMEM-backed ops read them from device memory ([docs](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt)):

| Op | Inputs (all symmetric) | What it does |
|---|---|---|
| `all_to_all_vdev(input, out, in_splits, out_splits_offsets, group_name)` | `in_splits` shape `(group_size,)`; `out_splits_offsets` shape `(2, group_size)`, row 0 splits, row 1 offsets | Plain all-to-all-v with device-side splits; the op *writes* the receive splits and offsets for you. |
| `all_to_all_vdev_2d(input, out, in_splits, out_splits_offsets, group_name, major_align=None)` | `in_splits` shape `(group_size * ne,)` for `ne` experts per rank | **Dispatch.** Transposes rank-major input to expert-major output, so each local expert's tokens from all ranks land contiguous, ready for a grouped GEMM ([[Grouped GEMM and Ragged Batches]]). |
| `all_to_all_vdev_2d_offset(input, out, in_splits_offsets, out_splits_offsets, group_name)` | Input splits *and* offsets, padding allowed and not sent | **Combine.** The reverse: expert-major outputs back to the ranks that own the tokens. |

- **`major_align`** pads each expert's chunk start to a multiple (e.g. a chunk of 5 then 7 with `major_align=16` puts the next chunk at offset 16), and even empty experts get aligned "because CUTLASS does not support" empty bins (same docs).
- **Tuning matters.** One PR tuning the NVSHMEM all-to-all-v for 4 H100s raised bus bandwidth at 32 MiB from 187.8 to 300.1 GB/s and at 4 GiB from 215.9 to 376.9 GB/s, by keeping the CTA count when the peer count drops from 8 to 4 ([PR #154580](https://github.com/pytorch/pytorch/pull/154580)).
- For how dispatch and combine get fused into the expert GEMMs (DeepEP, NVLinkOneSided, DeepGEMM Mega MoE), see [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]; for serving-side expert parallelism, [[Expert Parallelism and MoE Serving]]. PyTorch 2.14 also added a separate, NCCL-based `TokenSwitch` dispatch/combine interface, still private and built only with `USE_NCCL_EP=1` ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).

### The NCCL Backend - Ordinary Collectives on Symmetric Buffers

With `set_backend("NCCL")`, symmetric allocations are registered as NCCL windows. NCCL requires VMM-allocated buffers "with matching offsets" across ranks and supports its symmetric kernels "within a single NVLink domain" ([NCCL 2.27](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27)). Three payoffs:

1. **Faster standard collectives.** Calling plain `dist.all_reduce` on a registered tensor lets NCCL pick its symmetric kernels (`ncclSymkDevKernel_*` in a profile). Eligibility: `all_gather` on any dtype; `all_reduce` and `reduce_scatter` only for `SUM`/`AVG` on floating types other than `float64`; NCCL 2.27+, one direct-NVLink domain, `NCCL_WIN_ENABLE` on ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).
2. **Higher-precision reduction.** On symmetric tensors NCCL accumulates BF16/FP16 in FP32 internally: inside NVLink from torch 2.9 (NCCL 2.27), and for `reduce_scatter` across NVLink plus network from torch 2.11 (NCCL 2.29) ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).
3. **Copy-engine collectives** (NCCL 2.28+, P2P access), which leave every SM to compute:

```python
opts = dist.ProcessGroupNCCL.Options()
opts.config.cta_policy = dist.ProcessGroupNCCL.NCCL_CTA_POLICY_ZERO
dist.init_process_group(backend="nccl", pg_options=opts, device_id=device)
symm_mem.set_backend("NCCL")

inp = symm_mem.empty(numel, device=device)
out = symm_mem.empty(numel * world_size, device=device)
symm_mem.rendezvous(inp, group=group_name)
symm_mem.rendezvous(out, group=group_name)
work = dist.all_gather_into_tensor(out, inp, async_op=True)
work.wait()
```

- **Lines 1 to 3** ask NCCL for the "zero-CTA" policy, meaning collectives may use no thread blocks at all (the env var `NCCL_CTA_POLICY=2` does the same).
- **Line 4** makes later `symm_mem.empty` calls register NCCL windows.
- **Lines 6 to 9** allocate and register input and output.
- **Line 10** is an ordinary PyTorch all-gather; because both tensors are registered, NCCL runs it on the copy engines. It must be `async_op=True` or on a side stream, since as of NCCL 2.28 copy-engine collectives "can't run on the default stream" ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).

The parallel development on the NCCL side, where kernels call NCCL directly (LSA pointers, multimem, GPU-initiated networking), is in [[NCCL Device API and GPU-Initiated Networking]].

### Memory Pools and CUDA Graphs

- **MemPool.** `symm_mem.get_mem_pool(device)` returns a pool that caches rendezvoused allocations; inside `with torch.cuda.use_mem_pool(pool):` any op's output, e.g. `y = torch.mm(x, w)`, lands directly in symmetric memory and can be all-reduced without a staging copy. CUDA and NVSHMEM backends support it "as of torch 2.11" ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)); 2.14 documents registering a `torch.cuda.MemPool` with `register_mem_pool(pool, symm=True)` for the NCCL path ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).
- **CUDA graphs.** Before 2.14 a graph capture bound to exactly one memory pool, so symmetric buffers from a separate pool could not take part; 2.14 allowed several pools per capture, which "unblocks graph capture for distributed workloads that allocate through a dedicated pool" ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)). Combined with self-resetting signal pads, a whole decode step with symmetric all-reduces can now be one graph ([[CUDA Graphs]]).

## ***Where It Is Now***

---

*As of December 10, 2026: the module is still private and alpha, but it is the substrate under PyTorch's async TP, its MoE all-to-all, and the NCCL symmetric-kernel path, across NVIDIA, AMD and Intel. The trend is toward users never calling it directly.*

- **Releases.** PyTorch 2.15 (Oct 28, 2026) is current; 2.16's final RC is the week of December 7 and release day is December 17, 2026 ([key dates](https://dev-discuss.pytorch.org/t/release-2-16-0-key-dates/3472)). The main-branch docs still say `torch.distributed._symmetric_memory` "is in alpha" and the API may change.
- **Under ordinary APIs.** Since 2.14 the documented way to get NCCL's symmetric kernels is to register a memory pool and keep calling `dist.all_reduce`; Inductor's compute/communication overlap is on by default ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)). In 2.15 the rewritten "nccl2" backend is the default for every `nccl` process group, with one-sided windows (`ncclPut`/`ncclGet`) exposed through c10d ([2.15](https://pytorch.org/blog/pytorch-2-15-release-blog/); [2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).
- **New primitives.** One-sided `get` (2.14) reads a peer's symmetric allocation "with no participation from the peer", on NVSHMEM, NCCL and CUDA backends, "XPU and rocSHMEM aren't supported yet"; it underlies in-progress one-sided DTensor work. `tile_reduce` and `multi_root_tile_reduce` reduce 2D tiles to one or several roots ([docs](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt)).
- **Vendors.** rocSHMEM on AMD (2.12), XPU scale-up backend enabling async TP on Intel GPUs (2.14), and `torch.xpu.MemPool` policies for "distributed symmetric-memory workflows" (2.15).
- **Inference.** vLLM ships a `SymmMemCommunicator` built on these ops, with a per-world-size table for multimem and a maximum message size; the ETH Zurich and NVIDIA study notes that registering vLLM's buffers as PyTorch symmetric memory is what unlocks NCCL's two-shot and LL128 kernels, and its best configuration cut inter-token latency 7 to 13% on 4 GB200 GPUs ([vLLM API](https://docs.vllm.ai/en/v0.10.2/api/vllm/distributed/device_communicators/symm_mem.html); [Shen et al.](https://arxiv.org/pdf/2607.16100)).
- **Rough edges reported.** A user on GB200 hit "detected allocations from overlapping devices from different ranks" running `multimem_all_reduce` across a multi-node NVLink domain (Oct 2025 comment on the [design post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)); signal-pad slots are "still shared across process groups on the same allocation, so concurrent barriers from overlapping groups can interfere" ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)).

## ***Trade-offs & Open Problems***

---

*You trade NCCL's safety and portability for control and latency. The open questions are about API stability, synchronization correctness, and where this layer ends and NCCL's own device API begins.*

| Trade-off | Detail |
|---|---|
| **Control vs. safety** | Raw pointers and signal pads mean races are your bug. A missing barrier reads stale peer data with no error; overlapping process groups can collide on pad slots ([2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/)). |
| **Latency vs. SMs** | SM-driven one-shot kernels are the lowest latency but steal SMs from compute; copy-engine collectives free the SMs but are "slightly slower" ([post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)) and need a side stream. See [[Green Contexts and SM Partitioning]]. |
| **Memory cost** | Every rank pins the same buffer size. One-shot needs the full input readable by all peers; NVSHMEM needs its heap reserved up front ([[GPU-Initiated Communication with NVSHMEM]]). |
| **Scope** | CUDA backend loads only reach one NVLink domain; NCCL symmetric kernels likewise; cross-node needs NVSHMEM/rocSHMEM and RDMA ([[GPUDirect RDMA and Storage]]). |
| **Limited reductions** | Built-in all-reduces support only `"sum"`; NCCL symmetric paths only `SUM`/`AVG` on non-`float64` floats. |
| **Determinism** | Kernels that sum peers in a fixed order are reproducible, but atomic or switch-side reductions may not be; see [[Tensor-Parallel-Invariant Collectives]] and [[Deterministic and Batch-Invariant Kernels]]. |
| **Portability** | `multimem` and NVLS are NVIDIA-only; AMD and Intel get some of the same Python ops through other backends (rocSHMEM, XPU), but kernels that use multicast addresses don't port. |

**Open problems**

- **Stability.** After two years the module is still `_symmetric_memory`. Code written against it may break between releases.
- **Overlap with NCCL.** NCCL 2.28's device API, GIN and the rewritten backend's one-sided windows now offer much of the same: symmetric buffers, device-side puts, LSA pointers. Whether PyTorch's layer stays a thin multi-backend shim or keeps its own kernels is unsettled ([[NCCL Device API and GPU-Initiated Networking]]).
- **Multi-node NVLink.** NVL72 makes 72 GPUs one memory domain ([[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]), but reports of multimem errors across trays show the allocation model was built for 8-GPU nodes.
- **Barrier cost.** At small sizes the barrier, not the data, dominates; barrier-free schemes (data-carrying flags, sentinels, double buffering) measured close to speed of light in the ETH and NVIDIA study ([Shen et al.](https://arxiv.org/pdf/2607.16100)), but PyTorch's built-in ops still use signal-pad barriers.

## ***Resources***

---

*Start with the docs page and the design post; the release notes carry most of the 2026 changes.*

- **Docs:** [PyTorch Symmetric Memory (main source)](https://docs.pytorch.org/docs/main/_sources/symmetric_memory.md.txt), [2.11 source](https://docs.pytorch.org/docs/2.11/_sources/symmetric_memory.md.txt), [2.10 source](https://docs.pytorch.org/docs/2.10/_sources/symmetric_memory.md.txt).
- **Design:** [PyTorch SymmetricMemory: Harnessing NVLink Programmability with Ease](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798) (Yifu Wang, Feb 2025); [Introducing Async Tensor Parallelism in PyTorch](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487) (Sep 2024).
- **Release posts:** [2.9](https://pytorch.org/blog/pytorch-2-9/), [2.11](https://pytorch.org/blog/pytorch-2.11-release/), [2.12](https://pytorch.org/blog/pytorch-2-12/), [2.14](https://pytorch.org/blog/pytorch-2-14-release-blog/), [2.15](https://pytorch.org/blog/pytorch-2-15-release-blog/), [2.16 key dates](https://dev-discuss.pytorch.org/t/release-2-16-0-key-dates/3472).
- **NCCL:** [NCCL 2.27 symmetric memory](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27).
- **Hardware:** [NVIDIA Hopper architecture in depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/) (NVLink 4, NVSwitch multicast and SHARP).
- **Research:** [Shen et al., Every µs Matters: Achieving Near Speed-of-Light Latency in GPU Collectives](https://arxiv.org/pdf/2607.16100) (ETH Zurich and NVIDIA, 2026).
- **Code:** [PR #154580, all-to-all-v tuning](https://github.com/pytorch/pytorch/pull/154580); `meta-pytorch/kraken` (Triton examples named in the docs); [vLLM symm_mem communicator](https://docs.vllm.ai/en/v0.10.2/api/vllm/distributed/device_communicators/symm_mem.html).
- **Talk:** [rocSHMEM Symmetric Memory in PyTorch for AMD GPUs](https://sessionize.com/api/v2/s2rq62nk/view/markdown/session/1256215) (Prachi Gupta, PyTorch Conference NA, Oct 20, 2026).

## ***Related Notes***

---

*Read the NVSHMEM note for the memory model underneath, and the overlap and MoE notes for the two biggest users.*

- [[GPU-Initiated Communication with NVSHMEM]] — The symmetric heap, one-sided puts and fences that the NVSHMEM backend wraps.
- [[NCCL Device API and GPU-Initiated Networking]] — NCCL's own device-side path to the same symmetric buffers.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch multicast and NCCL's collective algorithms.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Async TP, the first user of symmetric memory.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — One-shot and two-shot all-reduce fused with residual add, RMSNorm and quantize for decode.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Where `all_to_all_vdev`-style dispatch gets fused into expert GEMMs.
- [[Tensor-Parallel-Invariant Collectives]] — Fixed-order reductions built on direct peer access.
- [[Triton]] — The language most symmetric-memory kernels are written in.
- [[CUDA Graphs]] — Why self-resetting signal pads and multi-pool capture matter.
- [[CUDA Memory Model and Atomics]] — Release/acquire ordering behind the signal-pad barriers.
- [[Kernel Fusion]] — Folding communication into neighbouring compute.
- [[Grouped GEMM and Ragged Batches]] — What runs on the expert-major output of dispatch.
- [[ROCm and HIP]] — The AMD side, where rocSHMEM backs the same ops.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Multi-node NVLink domains that stretch the allocation model.
- [[Mixture of Experts]] — The model family behind the all-to-all-v ops.
- [[Expert Parallelism and MoE Serving]] — How serving systems place experts and route tokens.
- [[Collective Communication]] — The distributed-systems view of all-reduce algorithms.
- [[Copy Engines and Zero-SM Collectives]] — How NCCL's copy-engine collectives on symmetric windows work, and when they beat SM kernels.
