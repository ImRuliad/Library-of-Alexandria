---
aliases:
  - Copy Engine Collectives
  - CE Collectives
  - Zero-SM NCCL
  - Zero-CTA Collectives
  - NCCL_CTA_POLICY_ZERO
  - DMA Collectives
  - SDMA Collectives
tags:
  - gpu-programming
  - multi-gpu
  - copy-engine
  - nccl
  - rccl
  - collectives
  - nvlink
  - tma
  - symmetric-memory
  - compute-communication-overlap
status: complete
sources:
  - https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/
  - https://arxiv.org/pdf/2611.18075
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html
  - https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/03-advanced/advanced-host-programming.html
  - https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaMemcpyAttributes.html
  - https://docs.nvidia.com/cuda/archive/12.8.0/cuda-toolkit-release-notes/index.html
  - https://arxiv.org/pdf/2610.07098
  - https://arxiv.org/html/2511.13940v1
  - https://arxiv.org/html/2511.06605v1
  - https://arxiv.org/pdf/2412.14335
  - https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html
  - https://forums.developer.nvidia.com/t/three-concurrent-cudamemcpyasync-htod-calls-still-serialized-on-h100-h20-even-when-asyncenginecount-3/365145
  - https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/
  - https://www.cs.unc.edu/~jbakita/rtas24.pdf
  - https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487
  - https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798
  - https://github.com/deepseek-ai/DeepEP
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Copy Engine Is|What a Copy Engine Is]]
    - [[#Three Ways to Move Bytes Over NVLink|Three Ways to Move Bytes Over NVLink]]
    - [[#Why a Copy Engine Cannot Reduce|Why a Copy Engine Cannot Reduce]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Batched Copies - cudaMemcpyBatchAsync|Batched Copies - cudaMemcpyBatchAsync]]
    - [[#Synchronizing Without a Kernel|Synchronizing Without a Kernel]]
    - [[#A Zero-SM AllGather Step by Step|A Zero-SM AllGather Step by Step]]
    - [[#Turning It On in NCCL|Turning It On in NCCL]]
    - [[#Across Nodes - CPU Proxy and Hierarchical CE|Across Nodes - CPU Proxy and Hierarchical CE]]
    - [[#The TMA Middle Ground - T-CCL|The TMA Middle Ground - T-CCL]]
    - [[#AMD - SDMA Engines and DMA Collectives|AMD - SDMA Engines and DMA Collectives]]
    - [[#A Cost Model With Real Numbers|A Cost Model With Real Numbers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Collectives normally run as CUDA kernels, so they take SMs, registers, L2 and HBM bandwidth away from the GEMMs they overlap with. Copy-engine (CE) collectives hand the data movement to the GPU's DMA engines and do the synchronization from the host stream, so the collective uses zero SMs. The price is higher fixed latency and CPU time per call, and no reductions.*

- **The idea:** a GPU has dedicated DMA units, the **copy engines**, separate from the SMs. They already serve `cudaMemcpyAsync`. Within an NVLink domain, NCCL 2.28+ can run **AllGather, AlltoAll, Gather and Scatter** entirely on them, with synchronization done by CUDA stream memory operations rather than a spinning kernel ([NCCL 2.28 blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/); [NCCL buffer registration docs, 2.32.6](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html)).
- **Why it pays:** saturating NVLink with SM kernels took 8 SMs on Pascal and takes 32 on Blackwell. Moving communication off the SMs cut the median GEMM slowdown under overlap from **32.9% to 3.9%** on Qwen3-30B-A3B, and raised end-to-end pipeline-parallel training throughput by up to **14.9%** on GB200 NVL72 ([Zero-SM NCCL, Nov 2026](https://arxiv.org/pdf/2611.18075)).
- **Bandwidth is not the cost:** CE-initiated NVLink transactions are wider than SM-initiated ones, so CE AllGather actually beats the SM kernels at large sizes: about **780 GB/s vs 620 GB/s** on 8 Blackwell GPUs at 4 GB ([NCCL 2.28 blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)).
- **The cost:** a 1 KiB CE AllGather takes 25 to 29 µs against 12 to 18 µs for SM kernels, and issuing one costs 77 to 86 µs of host time on B200. CE has no ALU, so **AllReduce and ReduceScatter stay on SMs** ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)).
- **The middle ground:** [[TMA and Asynchronous Copies|TMA]] needs a few SMs (about 15 to saturate B200 NVLink, versus about 76 for register loads and stores) but can reduce with bulk-reduce ops. T-CCL builds AllReduce, ReduceScatter and AllGather on it and used 6.60 active SMs where NCCL used 23.76 for a 128 MB AllGather ([ParallelKittens](https://arxiv.org/html/2511.13940v1); [T-CCL, Oct 2026](https://arxiv.org/pdf/2610.07098)).
- **AMD has the same split:** MI300X's SDMA engines run DMA AllGather and all-to-all; RCCL 2.32.3 uses them for FSDP2's parameter AllGather on MI355X ([AMD DMA Collectives](https://arxiv.org/html/2511.06605v1); [ROCm Primus guide](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html)).

## ***The Problem***

---

*When communication overlaps with compute on the same GPU, the two fight over SMs, caches and HBM. The GEMM loses throughput in proportion to the SMs the collective takes, and the collective's SM appetite has grown every generation.*

Overlap is how large-model training hides communication: FSDP prefetches the next layer's weights with an AllGather while the current layer computes, pipeline parallelism sends activations while the next microbatch runs, and [[Compute-Communication Overlap for Tensor Parallelism|tensor parallelism]] splits GEMMs into chunks so each chunk's transfer hides under the next chunk's math. All of these assume the collective is "free" while it runs in the background. It is not, when the collective is a kernel:

- **SMs.** A NCCL kernel is a grid of CTAs that occupy SMs for the whole transfer, mostly issuing loads and stores and spinning on flags. Zero-SM NCCL reports that saturating NVLink needed 8 SMs on Pascal and 32 on Blackwell ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)). On a 148-SM B200, 32 SMs is about a fifth of the chip.
- **Caches and HBM.** Even with few SMs, a communication kernel pulls data through L1 and L2 and competes for HBM bandwidth. AMD's study on MI300X found compute-bound GEMMs "suffer up to 17-27% slowdowns" when communication takes the CUs it needs, and overall that concurrent compute and communication reached "only 21% of ideal speedup" ([Agrawal et al.](https://arxiv.org/pdf/2412.14335)).
- **Scheduling.** The GEMM's tile count is sized for the whole GPU. Taking SMs away leaves a partial last wave, and the collective's CTAs can be delayed behind GEMM CTAs, so neither runs at its standalone speed (see [[Occupancy and Latency Hiding]] and [[Green Contexts and SM Partitioning]]).

The measured result: overlapping SM-kernel collectives with GEMMs slowed the median GEMM by **32.9%** in Zero-SM NCCL's Qwen3-30B-A3B experiment, so a lot of what overlap "saved" came back as slower compute ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)).

The question this note answers: which hardware can move bytes between GPUs without using SMs, what it can and cannot do, and how NCCL, PyTorch and RCCL put it to work.

## ***Foundations***

---

*A copy engine is a DMA unit driven by commands in a stream, not by threads. Three mechanisms can put bytes on NVLink (SM loads and stores, TMA, copy engines), and they trade SM cost, granularity and the ability to compute.*

### What a Copy Engine Is

A **copy engine** is a fixed-function DMA unit on the GPU. It executes copy commands that the driver writes into a channel's pushbuffer, the same way the compute engine executes kernel launches (see [[GPU Host Interface - Channels, Pushbuffers and Runlists]]). Plain-English version: you give it "copy N bytes from address A to address B" and it does the whole thing itself, with no SM, no warp and no register involved.

| Fact | What it means | Source |
|---|---|---|
| CEs are separate engines on their own runlists | A copy and a kernel run at the same time; that is the original reason CEs exist | [Harris, 2012](https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/); [Bakita and Anderson, RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf) |
| Logical CEs (LCEs) map onto physical CEs (PCEs) | Two streams' copies can land on the same physical engine and serialize | [RTAS 2024](https://www.cs.unc.edu/~jbakita/rtas24.pdf) |
| `asyncEngineCount` counts engines, but the driver assigns them by direction | With several engines, "the CUDA driver assigns copy engines to different directions (H2D, D2H, and P2P)", so three host-to-device copies may still serialize on an H100 reporting 3 | [NVIDIA forum](https://forums.developer.nvidia.com/t/three-concurrent-cudamemcpyasync-htod-calls-still-serialized-on-h100-h20-even-when-asyncenginecount-3/365145) |
| CEs target link bandwidth, not HBM bandwidth | "Copy engines are designed to saturate PCIe/C2C" and "kernels are used for D2D" copies on the same GPU | same forum thread |
| Tiny copies skip the CE | "The CUDA driver uses the front end inline memory copy for small copies to avoid read latency" | same forum thread |

NVLink peer copies are the case that matters here. With peer access enabled, a `cudaMemcpyAsync` from local HBM to a peer GPU's HBM runs on a CE and crosses NVLink, using no SM on either side ([[Symmetric Memory Programming in PyTorch]] shows the PyTorch form: `copy_` into a peer buffer).

### Three Ways to Move Bytes Over NVLink

| | SM register load/store | TMA bulk copy | Copy engine |
|---|---|---|---|
| Who issues | Every thread, one 4-16 B access each | One thread issues a tile-sized async copy | Host stream command (or a CE batch) |
| SMs to saturate B200 NVLink | about 76 (70%) | about 15 | 0 |
| Efficient granularity | 128 B | about 2 KB | "at least 256 MB" for >80% on one peer copy |
| Measured NVLink bandwidth, 1 GB, H100 | 342.68 GB/s (76%) | 350.01 GB/s (78%) | 368.82 GB/s (82%) |
| Same, B200 | 628.35 GB/s (70%) | 669.12 GB/s (74%) | 726.13 GB/s (81%) |
| Can it reduce? | Yes, any math | Yes, bulk add/min/max into the destination | No |
| Can it use NVSwitch multicast and in-switch reduce? | Yes (`multimem` PTX) | No | Multicast writes, no reduce |
| Who decides when | The kernel, at any instruction | The kernel | The host, in stream order |

Numbers from [ParallelKittens Table 1](https://arxiv.org/html/2511.13940v1) (Sul, Arora, Spector, Ré). Multicast use by CE comes from NCCL's CE collectives, which use NVLink multicast "to broadcast synchronization signals" and, in Zero-SM NCCL, data ([NCCL 2.28 blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/); [Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)).

Read the table as three points on one curve: the more the hardware does for you, the fewer SMs you spend and the coarser and less flexible the transfer becomes. ParallelKittens therefore uses TMA for point-to-point transfers inside fused kernels, register ops only for in-switch reduction, and skips the CE because it is host-initiated and "supports only contiguous memory transfers".

```mermaid
flowchart LR
    subgraph SMpath["SM kernel path"]
        T["Threads: ld / st / multimem"] --> L1["L1 / L2"] --> NV1["NVLink"]
    end
    subgraph TMApath["TMA path"]
        W["1 thread issues cp.async.bulk"] --> TMA["TMA unit in the SM"] --> NV2["NVLink"]
    end
    subgraph CEpath["Copy-engine path"]
        H["Host stream: memcpy batch + stream memops"] --> CE["Copy engines (outside the SMs)"] --> NV3["NVLink"]
    end
```

### Why a Copy Engine Cannot Reduce

A copy engine moves bytes; it has no arithmetic unit. That splits collectives cleanly:

- **Pure data movement:** AllGather, AlltoAll, Gather, Scatter, Broadcast, point-to-point put. Each output byte is a copy of one input byte, so a CE can do it all.
- **Reductions:** AllReduce, ReduceScatter. Each output element is a sum of N inputs, so someone must add. NVIDIA's CE path does not support them ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)); AMD's DMA studies exclude all-reduce because the DMA engines have no arithmetic support ([Agrawal et al.](https://arxiv.org/pdf/2412.14335)). The options are SM kernels, TMA bulk-reduce ([[#The TMA Middle Ground - T-CCL|T-CCL]]) or NVSwitch in-switch reduction ([[In-Switch Reduction - NVLink SHARP and multimem PTX]]).

This is why the first adopters are FSDP (whose parameter AllGather is the big recurring transfer), pipeline-parallel sends and MoE all-to-all, and not the TP all-reduce.

## ***How We Got Here***

---

*Copy engines are as old as CUDA streams; what changed is that NVLink got fast enough, and SMs precious enough, that it became worth building whole collectives on them, with batching and stream memory operations to work around their host-driven nature.*

```mermaid
timeline
    title Copy engines and zero-SM communication
    2008-2012 : 1 then 2 copy engines let host copies overlap kernels
    2022 : Hopper adds TMA, an in-SM bulk copy engine
    2024 : PyTorch async TP uses CE peer copies to leave SMs to the GEMM : AMD ConCCL offloads collectives to MI300X SDMA engines
    2025 : CUDA 12.8 adds cuMemcpyBatchAsync : NCCL 2.28 CE collectives (zero-CTA) : AMD DMA Collectives : ParallelKittens measures CE vs TMA vs registers
    2026 : NCCL 2.29 to 2.32 add zero-SM put and wait, hierarchical multi-node CE AllGather, TMA symmetric kernels : T-CCL TMA collectives : Zero-SM NCCL paper : RCCL SDMA AllGather for FSDP2
```

| When | What | Why it mattered |
|---|---|---|
| Tesla, Fermi | GPUs with one, then two copy engines; a C1060 (1 CE) cannot overlap copies both ways, a C2050 (2 CEs) can ([Harris, 2012](https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/)) | The copy-compute overlap pattern in [[Streams, Events and Async Execution]] |
| 2022 | Hopper's [[TMA and Asynchronous Copies|TMA]] | A second kind of copy engine, inside the SM and controlled by a kernel |
| Sep 2024 | Async TP in torchtitan decomposes matmuls and moves chunks with CE peer copies on symmetric buffers ([PyTorch forum](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)) | First mainstream use of CEs specifically to avoid stealing SMs from a GEMM |
| Dec 2024 | AMD's ConCCL proof of concept offloads all-gather and all-to-all to MI300X's 14 SDMA engines, reaching 72% of ideal overlap speedup on average, up to 1.67x ([Agrawal et al.](https://arxiv.org/pdf/2412.14335)) | Showed the interference problem is general and DMA offload fixes much of it |
| CUDA 12.8 | `cuMemcpyBatchAsync` and `cuMemcpyBatch3DAsync`, "batch CUDA asynchronous memory copy APIs" for "variable-sized transfers between multiple source and destination buffers" ([CUDA 12.8 release notes](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-toolkit-release-notes/index.html)) | One call for many copies, which collectives need |
| Nov 2025 | NCCL 2.28: "Reduced SM utilization within a single (MN)NVL domain by using CE (Copy Engine) Collectives", enabled by `NCCL_CTA_POLICY_ZERO` ([NCCL release notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf)) | Zero-SM collectives become a library feature |
| Nov 2025 | AMD DMA Collectives: optimized SDMA all-gather and all-to-all, up to 3.2x faster than naive DMA ([Pati et al.](https://arxiv.org/html/2511.06605v1)); ParallelKittens' CE/TMA/register table ([PK](https://arxiv.org/html/2511.13940v1)) | Small-message overheads attacked; the three paths quantified |
| 2026 (NCCL 2.29) | One-sided host put and wait "using zero-SM"; large AllGathers on symmetric buffers on Blackwell switch to CE "transparently" | CE becomes a default path, not just an opt-in |
| 2026 (NCCL 2.30 to 2.32) | Hierarchical zero-SM AllGather and AlltoAll across nodes through the "RMA CPU proxy"; batched CE ops; ring-based hierarchical CE AllGather (2.32.3); TMA symmetric kernels on by default on Blackwell (2.31.2) and `ncclLsaCopyTma` (2.32.6) ([NCCL release notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf)) | Zero-SM leaves the single node; TMA becomes NCCL's in-kernel copy |
| Oct 2026 | T-CCL: AllReduce, ReduceScatter, AllGather on TMA ([T-CCL](https://arxiv.org/pdf/2610.07098)) | Low-SM reductions, which CE cannot do |
| Oct 2026 | RCCL 2.32.3 SDMA AllGather for TorchTitan FSDP2 on MI355X ([ROCm Primus guide](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html)) | AMD ships the same idea |
| Nov 2026 | Zero-SM NCCL paper (NVIDIA and ETH Zurich): design guide plus 19 training recipes on GB200 NVL72 and B200 ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)) | The first end-to-end accounting of when zero-SM wins and loses |

## ***How It Works***

---

*A zero-SM collective is a sequence of stream commands: write a sequence number, copy it to peers as a "ready" signal, wait for peers' signals, launch one batched copy of all the data, then signal "done". Everything runs on copy engines and the stream front end; the host only enqueues.*

### Batched Copies - cudaMemcpyBatchAsync

An AllGather over 8 GPUs is at least 7 peer copies per rank, and a hierarchical one many more. Issuing each as a separate `cudaMemcpyAsync` costs driver time per call. The batch API takes arrays of copies plus shared attributes and submits them in one call; per the CUDA Programming Guide, "the purpose of batching is to reduce overheads associated with dispatching the individual batch tasks separately", and it gives the driver more information than individual copies do ([CUDA Programming Guide 13.4, Advanced Host Programming](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/03-advanced/advanced-host-programming.html)).

A minimal "push my shard to every peer" batch, the core of a CE AllGather (adapted from the guide's homogeneous-transfer listing; `peer_bufs[i]` are pointers into peers' symmetric buffers):

```cpp
void*       dsts[7];  const void* srcs[7];  size_t sizes[7];
for (int i = 0, p = 0; p < 8; ++p) {
    if (p == my_rank) continue;
    dsts[i]  = (char*)peer_bufs[p] + my_rank * shard_bytes;
    srcs[i]  = my_shard;
    sizes[i] = shard_bytes;
    ++i;
}
cudaMemcpyAttributes attr = {};
attr.srcAccessOrder = cudaMemcpySrcAccessOrderStream;
size_t attrIdx = 0;
cudaMemcpyBatchAsync(dsts, srcs, sizes, 7, &attr, &attrIdx, 1,
                     nullptr, stream);
```

- **Lines 1 to 8** build three parallel arrays: where each copy goes (rank `my_rank`'s slot in each peer's output buffer), where it comes from (my shard, the same for all seven) and how big it is.
- **Line 9** creates one attribute record shared by all copies.
- **Line 10** sets source ordering to *stream order*: the copies wait for earlier work in `stream` that touches these buffers, such as the kernel that produced my shard ([Programming Guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/03-advanced/advanced-host-programming.html)). The alternatives are `...DuringApiCall` for host pointers that die after the call and an "any order" setting for long-lived host buffers.
- **Line 11** says attribute 0 starts at copy 0, so it covers all seven.
- **Lines 12 and 13** submit the batch: 7 copies, 1 attribute, no failure-index output, on `stream`. The copies run on copy engines over NVLink because the destinations are peer memory.

Two more attribute fields matter: location hints (`srcLocHint`, `dstLocHint`) that are "ignored when the pointers are not managed memory or memory allocated outside CUDA" ([cudaMemcpyAttributes](https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaMemcpyAttributes.html)), and the flag `cudaMemcpyFlagPreferOverlapWithCompute`, which "hints that the system should prefer to use CEs" so the copy overlaps compute. The CUDA 13.4 guide says that hint is "currently only supported on Tegra platforms with CEs" ([Programming Guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/03-advanced/advanced-host-programming.html)); Zero-SM NCCL nevertheless uses it to keep same-device copies off SMs on GB200 and B200 ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)), which suggests newer drivers honour it on data-center GPUs too. Unconfirmed in NVIDIA's docs as of Dec 12, 2026.

### Synchronizing Without a Kernel

Moving data is the easy half. A collective also needs barriers: don't write into a peer's buffer until the peer has finished reading the previous contents, and don't let the consumer read until all writes arrived. SM collectives do this with threads spinning on flags in peer memory. Zero-SM NCCL does it with **CUDA stream memory operations**, which the stream's front end executes without any SM ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)):

- `cuStreamWriteValue64(stream, addr, v)` writes a 64-bit value when the stream reaches that point.
- `cuStreamWaitValue64(stream, addr, v, flags)` blocks the stream until the value at `addr` satisfies the condition.
- `cuStreamBatchMemOp` submits several of these in one call, used for barriers "where supported".

Three design rules from the paper:

- **Sequence numbers, not booleans.** Each collective increments a counter and waits for `>= seq`. A boolean flag left set by the previous call would let the next one through early.
- **Two-step remote signals.** Stream memory operations cannot target remote GPU memory, so a signal is staged with a local `WriteValue` and then pushed to the peer's flag with a tiny CE copy. NVLink multicast sends one signal to all peers at once where available.
- **A separate protocol for [[CUDA Graphs]].** A captured graph replays the same values every time, so increasing sequence numbers break on replay; captured collectives use a flag-based protocol that resets safely, at extra cost.

### A Zero-SM AllGather Step by Step

One rank's view of a single-node CE AllGather, as Zero-SM NCCL describes the pieces (the exact command order inside NCCL is not public; this is the logical sequence):

```mermaid
sequenceDiagram
    participant CPU as Host thread
    participant S as Stream front end
    participant CE as Copy engines
    participant P as Peer GPUs (symmetric buffers)
    CPU->>S: enqueue WriteValue(ready_seq) + CE copy of flag
    S->>CE: push "ready = seq" to every peer (multicast if available)
    CE->>P: ready flags land in peers' signal pads
    CPU->>S: enqueue WaitValue(all peers ready >= seq)
    P-->>S: peers' ready flags arrive
    CPU->>S: enqueue cudaMemcpyBatchAsync (7 shard copies)
    S->>CE: batched peer copies over NVLink
    CE->>P: my shard written into every peer's output
    CPU->>S: enqueue done signal + WaitValue(all peers done >= seq)
    S-->>CPU: collective complete in stream order, zero SMs used
```

Everything after the host enqueues runs on the stream front end and copy engines, so a GEMM kernel on another stream keeps all SMs. The host thread, though, did real work: building descriptors and making four or five driver calls. That is where the extra latency and host cost come from.

### Turning It On in NCCL

Per the NCCL 2.32.6 docs, zero-CTA (zero-SM) collectives need three things: "CUDA driver version >= 12.5", buffers "symmetrically registered with the NCCL window", and a communicator "configured with the `NCCL_CTA_POLICY_ZERO` flag". Within one NVLink or multi-node NVLink (MNNVL) domain they cover AlltoAll, AllGather, Scatter and Gather; across the network, AlltoAll and AllGather (since 2.30.6) ([NCCL buffer registration](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html)). The docs' example, sketched:

```cpp
ncclConfig_t config = NCCL_CONFIG_INITIALIZER;
config.CTAPolicy = NCCL_CTA_POLICY_ZERO;
ncclCommInitRankConfig(&comm, nranks, id, rank, &config);

ncclMemAlloc(&sendbuf, bytes);
ncclMemAlloc(&recvbuf, bytes * nranks);
ncclCommWindowRegister(comm, sendbuf, bytes, &sendwin, NCCL_WIN_COLL_SYMMETRIC);
ncclCommWindowRegister(comm, recvbuf, bytes * nranks, &recvwin, NCCL_WIN_COLL_SYMMETRIC);

ncclAllGather(sendbuf, recvbuf, count, ncclBfloat16, comm, side_stream);
```

- **Lines 1 to 3** create a communicator whose policy is "use zero CTAs where possible".
- **Lines 5 and 6** allocate with `ncclMemAlloc`, because window buffers must come from VMM-based allocators; ordinary `cudaMalloc` buffers "fail to register".
- **Lines 7 and 8** register both buffers as *symmetric* windows. Every rank must call this, with matching buffers, so each rank knows the address of every peer's copy ([docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html)).
- **Line 10** is an ordinary AllGather call. Because the communicator and buffers qualify, NCCL runs it on copy engines. Run it on a side stream: PyTorch notes copy-engine collectives "can't run on the default stream" as of NCCL 2.28 (see [[Symmetric Memory Programming in PyTorch]]).

If any condition fails, NCCL silently uses SM kernels. NCCL 2.29 added profiler support for CE collectives, which is the way to check ([release notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf); [[Profiling with Nsight Compute and Nsight Systems]]).

### Across Nodes - CPU Proxy and Hierarchical CE

NVLink stops at the NVLink domain. To stay at zero SMs across nodes, Zero-SM NCCL (shipped from NCCL 2.30.7 as "hierarchical zero-SM collectives ... that use the RMA CPU proxy") uses:

- **A stream-ordered CPU proxy thread** that posts RDMA writes on the NIC ([[GPUDirect RDMA and Storage]]). A ready/done descriptor in host-visible memory tells the proxy when the stream has reached the collective, and the network plugin's ordered put-with-signal writes data plus a signal the remote stream waits on.
- **A hierarchical AllGather**: each node receives remote shards over the network while copy engines scatter them inside the node, pipelined so the two overlap. NCCL 2.32.3 added a ring-based hierarchical CE AllGather and 2.32.6 improved it "when inter-node traffic is distributed" ([release notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf)).
- **One-sided `ncclPutSignal` / `ncclWaitSignal`** for pipeline-parallel sends, wired into Megatron-LM ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)).

Results across nodes: CE AllGather reached 503 and 436 GB/s at 4 GiB, close to the NIC bounds of 517 and 450 GB/s, where legacy kernels reached 372 GB/s; an 8-byte put took 15.9 µs against 31.4 µs for SM send/recv. The cost moves to the CPU, which now runs a busy proxy thread.

### The TMA Middle Ground - T-CCL

When the collective has to reduce, CE is out, but [[TMA and Asynchronous Copies|TMA]] can still shrink the SM footprint. TMA's bulk operations include asynchronous add, min and max into the destination, so a single thread can move and reduce a whole chunk. **T-CCL** (Chalmers, Gothenburg and Linnaeus, Oct 2026) builds AllReduce, ReduceScatter and AllGather on it ([T-CCL](https://arxiv.org/pdf/2610.07098)):

- **Shard ownership:** each rank owns a shard; a *shard-in* phase bulk-reduces every peer's contribution into the owner's shard, a *shard-out* phase copies the result back to all.
- **Pipelined staging:** 8 KB chunks, pipeline depth 16, a 128 KB shared-memory buffer split between in-flight loads and in-flight stores or reductions.
- **Fan-out and per-peer CTAs:** one TMA load feeds several peer stores, each peer's loads get their own CTA, small transfers stay in one CTA.

| GH200, average active SMs | T-CCL | NCCL | Symmetric NCCL | NCCL with TMA |
|---|---|---|---|---|
| AllGather, 128 KB | 1.32 | 3.30 | 1.98 | 1.65 |
| AllGather, 128 MB | 6.60 | 23.76 | not given | not given |
| ReduceScatter, 128 MB | 9.24 | 23.76 | 9.24 | 9.24 |

Speedups over NCCL were 1.02 to 1.92x for AllReduce on GH200 with unrestricted CTAs, and up to 3.26x when every library was held to 9 CTAs. In a FlashOverlap GEMM + collective case study at TP=2, average speedup over sequential execution rose from 1.12x with NCCL to 1.25x with T-CCL. Limits: intra-node only, tested on 2 and 4 GPUs, no CUDA Graphs, no all-to-all, and it needs an offline-tuned launch table ([T-CCL](https://arxiv.org/pdf/2610.07098)). NCCL itself now uses TMA in symmetric kernels (default on Blackwell since 2.31.2) and exposes `ncclLsaCopyTma` in its device API ([[NCCL Device API and GPU-Initiated Networking]]).

### AMD - SDMA Engines and DMA Collectives

AMD Instinct GPUs have system DMA (SDMA) engines in the I/O dies. AMD's two studies count 14 per MI300X ([Agrawal et al.](https://arxiv.org/pdf/2412.14335)) and 16 ([Pati et al.](https://arxiv.org/html/2511.06605v1)); the papers don't reconcile the two. The same pattern holds as on NVIDIA:

- **Large messages work.** DMA all-gather and all-to-all are at par with or better than RCCL from tens of MB to GB, with about 32% less power for all-gather at 64 MB and above because the compute dies sit idle ([Pati et al.](https://arxiv.org/html/2511.06605v1)).
- **Small messages hurt.** A naive DMA all-gather was 4.5x slower than RCCL at small sizes. Batching copies into broadcast or swap commands, running copies back-to-back on one engine, and pre-launching commands behind poll commands cut that to 30% slower for all-gather and turned all-to-all 20% *faster* than RCCL.
- **Shipping.** RCCL's SDMA AllGather is enabled for FSDP2 parameter gathers in TorchTitan with `FSDP_ALL_GATHER_BACKEND=rccl_sdma` (the hook sets `NCCL_CTA_POLICY=2`), tested on MI355X with RCCL 2.32.3 and PyTorch 2.12; "only the AllGather moves to the copy engine; ReduceScatter stays on RCCL kernels" ([ROCm Primus guide](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html)). The guide warns that runs can silently fall back to kernels and gives no throughput numbers.

See [[ROCm and HIP]] for the rest of the AMD stack.

### A Cost Model With Real Numbers

Two numbers decide whether to move a collective onto copy engines: the SMs it frees, and the fixed cost it adds.

**SMs freed.** If a compute-bound GEMM is limited by SM count, giving $s$ of $N$ SMs to communication slows it by about

$$
\text{slowdown} \approx \frac{N}{N - s} - 1
$$

In words: the GEMM's work now spreads over fewer SMs. On a B200, $N = 148$; NVLink saturation takes $s = 32$ SMs ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)):

$$
\frac{148}{148 - 32} - 1 = \frac{148}{116} - 1 \approx 0.28
$$

About 28% slower from SM count alone. The measured median slowdown was 32.9%; the extra few points are cache and HBM contention, which a CE collective doesn't fully remove either (DMA "contention for HBM bandwidth remains", [Agrawal et al.](https://arxiv.org/pdf/2412.14335)). With CE collectives the measured median was 3.9%.

**Fixed cost.** Model a collective as $t(S) = \alpha + S/\beta$, a fixed latency $\alpha$ plus size $S$ over bandwidth $\beta$. Taking single-node AllGather figures, with $\alpha_{CE} \approx 27\,\mu s$ and $\beta_{CE} \approx 730$ GB/s (Zero-SM NCCL: 25 to 29 µs at 1 KiB, 714 to 746 GB/s at 4 GiB), and $\alpha_{SM} \approx 15\,\mu s$ with $\beta_{SM} \approx 620$ GB/s (the NCCL 2.28 blog's default-kernel peak), the standalone crossover is where the two times are equal:

$$
S^* = \frac{\alpha_{CE} - \alpha_{SM}}{1/\beta_{SM} - 1/\beta_{CE}} = \frac{12\,\mu s}{1/620 - 1/730\ \text{s/GB}} \approx \frac{12 \times 10^{-6}}{2.43 \times 10^{-4}}\ \text{GB} \approx 49\ \text{MB}
$$

In words: for an AllGather run on its own, SM kernels win below roughly 50 MB per collective and CE wins above. This mixes figures from two sources and ignores overlap, so treat it as an order of magnitude. Once there is a GEMM to overlap with, CE wins well below $S^*$, because the 28% the GEMM keeps usually outweighs a dozen microseconds.

**Host cost.** On B200, issuing one CE AllGather cost 77 to 86 µs of CPU time against 5 to 7 µs for the symmetric kernel ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)). A 4 MiB AllGather moves in about $4.2\ \text{MB} / 730\ \text{GB/s} \approx 5.7\,\mu s$ on the wire, so at that size the CPU, not NVLink, sets the pace. CE collectives only pay when the host runs well ahead of the GPU, as in large-batch training, or when [[CUDA Graphs]] remove the per-call host cost (at the price of the replay-safe protocol). Host-bound inference loops ([[LLM Serving Frontend Overheads on the Host]]) are the wrong place for them.

```mermaid
xychart-beta
    title "NVLink bandwidth, 1 GB transfer (GB/s, ParallelKittens Table 1)"
    x-axis ["H100 regs", "H100 TMA", "H100 CE", "B200 regs", "B200 TMA", "B200 CE"]
    y-axis "GB/s" 0 --> 900
    bar [342.68, 350.01, 368.82, 628.35, 669.12, 726.13]
```

## ***Where It Is Now***

---

*As of December 12, 2026: copy-engine collectives are a shipping, documented NCCL and RCCL feature for AllGather-shaped traffic, NCCL switches some large AllGathers to CE on its own, and the first end-to-end study shows real but uneven training gains. Reductions on CE remain out of reach, so TMA is the low-SM path for those.*

- **NCCL.** Current documentation is NCCL 2.32.6 (release notes dated November 2026). CE collectives need driver ≥ 12.5, symmetric windows and `NCCL_CTA_POLICY_ZERO`, and cover AlltoAll, AllGather, Scatter and Gather in one NVLink or MNNVL domain, plus AlltoAll and AllGather across nodes with the CPU proxy. Since 2.29, large AllGathers on symmetric buffers on Blackwell switch to CE automatically ([docs](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html); [release notes](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf)).
- **Measured gains (Zero-SM NCCL, Nov 2026, 19 recipes, about 2,800 GPU-hours).** FSDP training up to 3.5% faster on GB200 and 1.9% on B200; pipeline parallelism up to 14.9% faster on GB200 (Qwen3-Next). 72-GPU AllGather latency floor 52 µs vs 118 µs for legacy kernels. The authors estimate up to $2.6M saved over a 15T-token run at on-demand prices. Some recipes lose: Qwen3-32B on B200 was 3.9% slower, host-bound and small-message workloads regress, and some features (the pipelined rail schedule) are not yet in a released NCCL ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)).
- **PyTorch.** Symmetric-memory registration through the NCCL backend makes ordinary `dist.all_gather` eligible for CE ([[Symmetric Memory Programming in PyTorch]]); async TP has used CE peer copies since 2024. In Zero-SM NCCL's Megatron-LM integration, pipeline sends still need a staging copy because activations live in ordinary PyTorch memory.
- **AMD.** RCCL 2.32.3 SDMA AllGather is documented for FSDP2 in TorchTitan on MI355X, with no published speedups yet ([ROCm Primus guide](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html)).
- **MoE.** DeepEP V1 had a zero-SM low-latency RDMA mode that V2 dropped ([DeepEP](https://github.com/deepseek-ai/DeepEP); [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]): for small, scattered token transfers, host-driven DMA is too coarse, and the field went to SM-light GPU-initiated kernels instead ([[GPU-Initiated Communication with NVSHMEM]]).
- **TMA alternatives.** T-CCL (Oct 2026) is the strongest published low-SM reduction library; NCCL turned its own TMA symmetric kernels on by default for Blackwell in 2.31.2.

## ***Trade-offs & Open Problems***

---

*Copy engines trade SMs for latency, host time and flexibility. Whether that trade wins depends on message size, how far the host runs ahead, and whether the collective needs to compute.*

| Choose | When | Watch out for |
|---|---|---|
| **CE collective** | Large AllGather / AlltoAll / Scatter overlapped with compute-bound GEMMs; FSDP prefetch; PP sends | ~25 µs floor; 26 to 86 µs host cost per call; no reductions; silent fallback if buffers aren't symmetric |
| **TMA collective** | Reductions with few SMs; fused GEMM + collective kernels | Still takes some SMs and shared memory; offline tuning (T-CCL) |
| **SM kernel (symmetric / LL)** | Small, latency-bound collectives, decode all-reduce | Takes 8 to 32+ SMs and cache; GEMM slowdown under overlap |
| **In-switch (NVLS)** | AllReduce on NVSwitch systems | Topology-specific; still SM-issued `multimem` ops |

Open problems:

- **No reductions on DMA.** Every vendor's copy engines lack arithmetic, so ReduceScatter (the other half of FSDP) and AllReduce keep using SMs or TMA. Adding simple add-reduce to DMA engines, or pairing CE with in-switch reduction, is the obvious next step; neither is announced.
- **Small messages.** The CE latency floor is two to three times the SM floor at 1 KiB on one node. AMD's command batching and prelaunch tricks narrowed the gap on MI300X; NVIDIA's batched CE ops (2.30.7) are the same direction.
- **Host cost and CUDA Graphs.** Host-issued collectives need a CPU that runs ahead. Graph capture removes per-call host work but forces a costlier replay-safe protocol. A device-side way to trigger CE batches would remove both, at the cost of the "zero SM" purity.
- **Copy-engine contention.** The same engines carry KV-cache offload, checkpoint writes, [[Prefill-Decode Disaggregation]] transfers and now collectives; logical-to-physical CE mapping can serialize streams that look independent ([[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]]; [[GPU Host Interface - Channels, Pushbuffers and Runlists]]). No stack schedules them jointly, and `asyncEngineCount` does not tell you how copies will be spread.
- **HBM is still shared.** DMA removes SM and L1/L2 interference but not HBM bandwidth contention, which is what hurts memory-bound GEMMs ([Agrawal et al.](https://arxiv.org/pdf/2412.14335)).
- **Undocumented hints.** `cudaMemcpyFlagPreferOverlapWithCompute` is documented as Tegra-only yet used by NCCL's researchers on data-center GPUs; per-copy engine selection is not a public API.
- **Fan-out.** The number of copy engines "may also limit concurrent transfers with high fan-out" ([Zero-SM NCCL](https://arxiv.org/pdf/2611.18075)), which matters for all-to-all at large expert-parallel degrees.

## ***Resources***

---

*Read the Zero-SM NCCL paper first for the design and the end-to-end numbers, the NCCL docs for how to enable it, ParallelKittens for the CE/TMA/register comparison and T-CCL for reductions on TMA.*

**Docs and release notes**
- NCCL, [User Buffer Registration (2.32.6)](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/user-guide/docs/usage/bufferreg.html): zero-CTA requirements, supported collectives, window registration.
- NCCL, [Release Notes PDF (Nov 2026)](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2326/pdf/NCCL-Release-Notes.pdf): CE and TMA changes from 2.28.3 to 2.32.6.
- CUDA Programming Guide 13.4, [Advanced Host Programming](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/03-advanced/advanced-host-programming.html): batched memory transfers; [cudaMemcpyAttributes](https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaMemcpyAttributes.html); [CUDA 12.8 release notes](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-toolkit-release-notes/index.html).
- AMD, [RCCL SDMA AllGather for TorchTitan FSDP2](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/rccl-sdma-torchtitan.html).
- NVIDIA developer forum, [asyncEngineCount and serialized copies on H100](https://forums.developer.nvidia.com/t/three-concurrent-cudamemcpyasync-htod-calls-still-serialized-on-h100-h20-even-when-asyncenginecount-3/365145): how the driver assigns copy engines.

**Blogs**
- NVIDIA, [Fusing Communication and Compute with New Device API and Copy Engine Collectives in NCCL 2.28](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/) (Nov 2025).
- Mark Harris, [How to Overlap Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/) (2012): the original copy-engine overlap.
- PyTorch, [Async tensor parallelism in torchtitan](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487) and [SymmetricMemory design post](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798).

**Papers**
- He, Shen, Wen et al. (NVIDIA, ETH Zurich), [Zero-SM NCCL: A Systematic Guide to Designing and Deploying SM-Free GPU Communication](https://arxiv.org/pdf/2611.18075) (Nov 2026).
- Dadashzadeh, Zhou, Cui, Pericàs, [T-CCL: Resource Efficient and Performant Collective Communication using Tensor Memory Accelerator](https://arxiv.org/pdf/2610.07098) (Oct 2026).
- Sul, Arora, Spector, Ré, [ParallelKittens](https://arxiv.org/html/2511.13940v1) (Nov 2025): Table 1 compares CE, TMA and register transfers.
- Pati, Aga, Islam, Ibrahim (AMD), [DMA Collectives for Efficient ML Communication Offloads](https://arxiv.org/html/2511.06605v1) (Nov 2025).
- Agrawal, Aga, Pati, Islam (AMD), [Optimizing ML Concurrent Computation and Communication with GPU DMA Engines](https://arxiv.org/pdf/2412.14335) (Dec 2024).
- Bakita and Anderson, [Demystifying NVIDIA GPU Internals to Enable Reliable GPU Management](https://www.cs.unc.edu/~jbakita/rtas24.pdf) (RTAS 2024): logical and physical copy engines.

## ***Related Notes***

---

*The overlap and symmetric-memory notes are where copy engines get used; the TMA, host-interface and streams notes explain the hardware underneath.*

- [[Compute-Communication Overlap for Tensor Parallelism]] — The overlap designs whose SM budgets this note is about.
- [[Symmetric Memory Programming in PyTorch]] — Symmetric buffers, CE peer copies with `copy_`, and NCCL-backend CE collectives from PyTorch.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch and NCCL's SM-based algorithms.
- [[NCCL Device API and GPU-Initiated Networking]] — The opposite direction: kernels that communicate themselves, now with `ncclLsaCopyTma`.
- [[TMA and Asynchronous Copies]] — The in-SM copy engine that T-CCL and NCCL's symmetric kernels use.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — Small, latency-bound collectives where SM kernels still win.
- [[In-Switch Reduction - NVLink SHARP and multimem PTX]] — Reductions without SM arithmetic, done in the switch (planned).
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Why MoE all-to-all moved away from zero-SM DMA modes.
- [[GPU-Initiated Communication with NVSHMEM]] — Device-initiated puts and signals, the SM-light alternative.
- [[GPUDirect RDMA and Storage]] — The NIC path the zero-SM CPU proxy drives across nodes.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Multi-node NVLink domains where CE collectives also run.
- [[Copy Engines and DMA on GPUs]] — Logical vs physical copy engines, copy runlists and engine assignment in depth (planned).
- [[Streams, Events and Async Execution]] — Copy engines, pinned memory and stream ordering basics.
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — How copy engines are fed, and how logical CEs share physical ones.
- [[CUDA Graphs]] — Why captured CE collectives need a replay-safe signal protocol.
- [[Green Contexts and SM Partitioning]] — The other way to budget SMs between compute and communication.
- [[Occupancy and Latency Hiding]] — Why losing SMs costs a GEMM more than proportionally.
- [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]] — Another heavy user of the same copy engines.
- [[LLM Serving Frontend Overheads on the Host]] — Why host-bound loops are the wrong place for host-issued collectives.
- [[ROCm and HIP]] — AMD's stack, where SDMA engines play the copy-engine role.
- [[Blackwell Architecture]] — The 148-SM B200 and GB200 NVL72 used in the measurements.
- [[Collective Communication]] — The distributed-systems view of AllGather, AlltoAll and their algorithms.
- [[GPU Cluster Infrastructure]] — NVLink domains and NICs at cluster scale.
- [[Prefill-Decode Disaggregation]] — KV transfers that compete for copy engines.
