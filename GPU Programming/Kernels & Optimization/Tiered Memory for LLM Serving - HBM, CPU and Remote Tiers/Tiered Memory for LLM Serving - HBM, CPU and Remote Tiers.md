---
tags:
  - gpu-programming
  - kernels
  - llm-serving
  - inference
  - kv-cache
  - offloading
  - memory-tiering
  - grace
  - nvlink-c2c
status: complete
sources:
  - https://arxiv.org/html/2510.09665v2
  - https://mlsys.org/virtual/2026/oral/3646
  - https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design
  - https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo
  - https://lmsys.org/blog/2025-09-10-sglang-hicache
  - https://lmsys.org/blog/2026-11-02-hicache-distributed-serving
  - https://vllm.ai/blog/2026-01-08-kv-offloading-connector
  - https://arxiv.org/html/2508.18572v1
  - https://www.usenix.org/system/files/osdi26-luo.pdf
  - https://arxiv.org/html/2610.20354v1
  - https://arxiv.org/pdf/2611.22280
  - https://arxiv.org/pdf/2609.11744
  - https://developer.nvidia.com/blog/nvidia-gh200-superchip-accelerates-inference-by-2x-in-multiturn-interactions-with-llama-models/
  - https://developer.nvidia.com/blog/accelerate-large-scale-llm-inference-and-kv-cache-offload-with-cpu-gpu-memory-sharing
  - https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/
  - https://www.nvidia.com/en-us/data-center/ai-storage/cmx/
  - https://arxiv.org/abs/2303.06865
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Tier Ladder|The Tier Ladder]]
    - [[#Fetch or Access in Place|Fetch or Access in Place]]
    - [[#The Load-or-Recompute Break-Even|The Load-or-Recompute Break-Even]]
    - [[#Why Active Decode Stays in HBM|Why Active Decode Stays in HBM]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Layer-First on the GPU, Page-First Below|Layer-First on the GPU, Page-First Below]]
    - [[#Moving the Bytes - DMA Engines vs Copy Kernels|Moving the Bytes: DMA Engines vs Copy Kernels]]
    - [[#Layer-Wise Overlap and Prefetch|Layer-Wise Overlap and Prefetch]]
    - [[#Write Policies|Write Policies]]
    - [[#Grace Superchips - C2C, EGM and Zero-Copy|Grace Superchips: C2C, EGM and Zero-Copy]]
    - [[#SSD, Shared Storage and the G3.5 Tier|SSD, Shared Storage and the G3.5 Tier]]
    - [[#Weights in a Lower Tier|Weights in a Lower Tier]]
    - [[#The KV Managers Side by Side|The KV Managers Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An LLM server keeps model weights and the [[KV Cache]] in GPU HBM, but HBM is far smaller than the CPU memory, flash and storage around it. Tiered memory puts cold KV blocks (and sometimes weights) in those slower tiers and brings them back fast enough that loading beats recomputing. This note is the per-node, bytes-and-bandwidth view; the cluster view of the same caches is [[KV Cache Serving as a Distributed Cache]].*

- **The ladder.** HBM (3 to 8 TB/s per GPU), then CPU memory (about 50 GB/s per direction over PCIe Gen5 on x86, about 300 GB/s measured over NVLink-C2C on GB200), then local NVMe (about 6 to 14 GB/s per drive), then pooled or shared storage over the network. NVIDIA names them G1 (GPU), G2 (host), G3 (local SSD), G3.5 (Ethernet-attached flash, "CMX") and G4 (shared storage) ([Dynamo KVBM](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design); [NVIDIA, Mar 2026](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/)).
- **The rule that decides everything.** Loading a cached token's KV beats recomputing it when $s/B < c/F$: KV bytes per token over tier bandwidth, against prefill FLOPs per token over achieved FLOP/s. For Llama 3.1 70B on an H100 that break-even bandwidth is only about 1.2 GB/s; for Llama 3.1 8B about 4 GB/s. Small models and short prompts are where offload stops paying.
- **Idle context goes down, active context comes up.** A slow tier is a fine home for a paused conversation's prefix, but a running decode step re-reads its whole context every token, so 40 GB of 70B context costs about 13 ms per step from H100 HBM and about 860 ms over PCIe. Offloaded KV is fetched back before it is used, except where sparse attention or tiled zero-copy kernels read only a slice.
- **The engineering is mostly about transfer size and overlap.** Paged KV blocks are tiny per layer (8 to 32 KB in old vLLM), which wastes the link. Managers fix this with page-first contiguous host layouts, one DMA per multi-layer block, or small gather kernels, and they hide the load by fetching layer $i+1$ while layer $i$ computes ([vLLM, Jan 2026](https://vllm.ai/blog/2026-01-08-kv-offloading-connector); [Strata](https://arxiv.org/html/2508.18572v1)).
- **Where it is now (Dec 2026).** CPU offload is on by default in the major stacks' KV managers (LMCache, Dynamo KVBM, SGLang HiCache, vLLM's OffloadingConnector), SSD and network tiers are routine for agent workloads, and the new fronts are coherent superchip memory read in place, flash tiers built for KV (BlueField-4 CMX), and scale-up memory pools for sparse-attention decode.

## ***The Problem***
---
*Three things compete for HBM in a serving GPU, and only one of them is used on every step. Tiering is about evicting the other two without paying for it later.*

| What wants HBM | How big | How often each byte is read | Natural home |
|---|---|---|---|
| Model weights | Llama 3 70B in FP16 is about 140 GB; Llama 4 Scout 109B about 218 GB ([NVIDIA, Sep 2025](https://developer.nvidia.com/blog/accelerate-large-scale-llm-inference-and-kv-cache-offload-with-cpu-gpu-memory-sharing)) | Every decode step | HBM, unless the batch is huge |
| KV of running requests | Llama 3 70B: about 40 GB for one 128K-token context, scaling with users ([same](https://developer.nvidia.com/blog/accelerate-large-scale-llm-inference-and-kv-cache-offload-with-cpu-gpu-memory-sharing)) | Every decode step of that request | HBM, or only a sparse slice elsewhere |
| KV of idle prefixes | System prompts, finished turns, agent histories, documents: unbounded | Only when the prefix comes back | Any tier fast enough to beat recompute |

An H100 has 80 GB of HBM3, a GH200's GPU 96 GB. The idle-prefix pool is the one that grows without limit as traffic shifts to multi-turn chat and agents, and it is also the one that tolerates a slower tier. Keeping it only in HBM means evicting prefixes that come back seconds later, then paying a full prefill again. Recomputing a long prefix is expensive: NVIDIA measured that bringing Llama 3 70B's KV back from CPU memory over a 128 GB/s PCIe link instead of recomputing it cut time to first token (TTFT) by 5x at 1,024 input tokens and up to 14x at 7,168 ([NVIDIA, Oct 2024](https://developer.nvidia.com/blog/nvidia-gh200-superchip-accelerates-inference-by-2x-in-multiturn-interactions-with-llama-models/)).

So the problem is a cache-placement problem with GPU-specific twists: the cached objects are large, the links between tiers are 10 to 1,000 times slower than HBM, and the bytes have to land in HBM in the exact paged layout the attention kernel expects.

## ***Foundations***
---
*Four ideas carry the note: the bandwidth of each tier as the GPU sees it, the difference between fetching data and reading it in place, the break-even between loading and recomputing, and why a running decode can't read from a slow tier.*

#### **The Tier Ladder**

Bandwidths below are what a GPU actually gets, measured where a source measured them.

| Tier | NVIDIA name | Typical capacity | GPU-visible bandwidth | Source |
|---|---|---|---|---|
| HBM | G1 | 80 to 288 GB per GPU | 3.35 TB/s (H100 spec); 4.0 TB/s triad, 4.6 TB/s streaming measured on GB200 | [H100](https://www.nvidia.com/en-us/data-center/h100/); [Graddon et al.](https://arxiv.org/html/2610.20354v1) |
| Peer HBM over NVLink | (part of G1 pools) | Rack: 13.4 TB on GB200 NVL72 | about 808 GB/s bulk DMA on B300 NVLink 5 | [XM-Sparse](https://arxiv.org/pdf/2611.22280); [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] |
| CPU memory, coherent (Grace LPDDR5X over NVLink-C2C) | G2 | Up to 480 GB per Grace | GB200: 304 GB/s triad from a GPU kernel, 211 GB/s H2D and 193 GB/s D2H `cudaMemcpy`; GH200: 345 GB/s triad | [Graddon et al.](https://arxiv.org/html/2610.20354v1) |
| CPU memory, x86 over PCIe Gen5 x16 | G2 | 0.5 to 2 TB per node | About 50 GB/s each way, 83 GB/s both ways at once (H100, 2 MB blocks) | [vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector) |
| Local NVMe | G3 | Tens of TB | About 6 GB/s (PCIe 4.0 drive) to 13.5 GB/s (PCIe 5.0 drive) raw reads | [py-kvcache](https://arxiv.org/pdf/2609.11744) |
| Pod flash over RDMA Ethernet | G3.5 (CMX) | Petabytes per pod | Not published; prestages into G2/G1 | [NVIDIA](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/) |
| Shared file or object storage | G4 | Unbounded | Vendor reports: 35 GB/s into one H100 (Vast with GDS), up to 270 GB/s across 8 H100s (WEKA) | [NVIDIA, Sep 2025](https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo) |

Two things to read off the table. First, the gap from G1 to G2 is about 13x on a Grace superchip and about 70x on a PCIe host. Second, a GPU-visible figure is often well below the link's headline: GB200's NVLink-C2C is advertised at 900 GB/s total per superchip, shared by two GPUs, so about 225 GB/s per GPU per direction is the ceiling for one GPU's copies, and the triad's 304 GB/s mixes reads and writes ([XM-Sparse](https://arxiv.org/pdf/2611.22280); [[Coherent CPU-GPU Superchips]]).

```mermaid
xychart-beta
    title "GPU-visible bandwidth below HBM, GB/s (HBM is about 4,000)"
    x-axis ["Peer HBM (NVLink5)", "Grace LPDDR5X (GB200 triad)", "Grace H2D memcpy", "PCIe Gen5 one way", "NVMe Gen5", "NVMe Gen4"]
    y-axis "GB/s" 0 --> 850
    bar [808, 304, 211, 50, 13.5, 6]
```

#### **Fetch or Access in Place**

There are two ways for a GPU to use data that lives in a lower tier.

- **Fetch (stage).** Copy the bytes into an HBM buffer with a DMA engine or a copy kernel, then run the normal kernel on them. This is what every KV manager does for x86 hosts, SSD and storage. The cost is a staging buffer in HBM and the copy time, which can be overlapped with compute.
- **Access in place (zero-copy).** The kernel dereferences the lower-tier address directly: mapped pinned memory on any system, or plain `malloc` memory on a coherent Grace system thanks to ATS ([[Unified Memory]]; [[Coherent CPU-GPU Superchips]]). No staging buffer, but every load crosses the slow link, so it only works when the kernel reads each byte about once. On GB200, host-mapped memory reached about 7.7% of local HBM triad bandwidth, and hint-only managed memory left pages in place and ran at 10 to 14 GB/s ([Graddon et al.](https://arxiv.org/html/2610.20354v1)).

#### **The Load-or-Recompute Break-Even**

A cached token saves prefill compute but costs bytes moved. Per token:

$$s = 2 \cdot L \cdot H_{kv} \cdot d \cdot b, \qquad c \approx 2P$$

$$\text{load wins when}\quad \frac{s}{B} < \frac{c}{F} \quad\Longleftrightarrow\quad B > B^{*} = \frac{s \cdot F}{c}$$

*In plain words:* $s$ is the KV bytes per token (keys and values, for $L$ layers, $H_{kv}$ KV heads of size $d$, $b$ bytes per element), $c$ is roughly the prefill FLOPs per token for a model with $P$ parameters, $F$ is the FLOP/s the GPU actually sustains, and $B$ is the tier's bandwidth. $B^{*}$ is the slowest tier that still beats recomputing. Attention adds more prefill FLOPs per token as the prompt grows, so long prompts make $c$ bigger and $B^{*}$ lower; a fixed per-request cost (lookup, small-transfer latency) makes short prompts worse.

*Worked example* (H100, dense BF16 peak 989 TFLOP/s per [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/); assume about half of it, $F = 5\times10^{14}$):

| Model | $s$ (BF16, GQA) | $c$ | $B^{*}$ |
|---|---|---|---|
| Llama 3.1 70B: 80 layers, 8 KV heads, $d=128$ | 327,680 B = 320 KB | $1.41\times10^{11}$ | $327{,}680 \times 5\times10^{14} / 1.41\times10^{11} \approx$ **1.2 GB/s** |
| Llama 3.1 8B: 32 layers, 8 KV heads, $d=128$ | 131,072 B = 128 KB | $1.6\times10^{10}$ | **about 4.1 GB/s** |

Reading it: for a 70B model, nearly any tier (even a single NVMe drive or a modest storage link) beats recomputing long prefixes. For an 8B model a PCIe 4.0 SSD is already near the line, and for 3B-class models it falls below. That matches measurements: py-kvcache found that below about 8K tokens no SSD it tested beat recompute on an H100 for Llama 3.2 3B, with required bandwidths of 5.35 to 7.91 GB/s ([py-kvcache](https://arxiv.org/pdf/2609.11744)), and LMCache found that at 32 Gbps (4 GB/s) loading only beat prefill above about 256K tokens, while at 64 Gbps and up it won at every length tested ([LMCache](https://arxiv.org/html/2510.09665v2)). Attention variants that shrink $s$ (fewer KV heads, MLA, FP8 KV) lower $B^{*}$ further and make deeper tiers usable.

#### **Why Active Decode Stays in HBM**

A decode step reads the full KV of every running request. With 40 GB of context for one 128K-token Llama 3.1 70B request:

| Where that 40 GB lives | Bandwidth used | Time to read it once (one decode step) |
|---|---|---|
| H100 HBM3 | 3.35 TB/s | about 13 ms |
| Grace LPDDR5X, read in place from a GB200 GPU | 304 GB/s | about 141 ms |
| x86 host DRAM over PCIe Gen5 | about 50 GB/s | about 860 ms |

So a lower tier holds *idle* KV, and the manager brings a request's blocks back to HBM before the request is scheduled. Two exceptions read the lower tier during decode on purpose: sparse attention, which touches only a selected fraction of blocks per step (SGLang HiSparse; XM-Sparse over a scale-up pool), and tiled zero-copy kernels that read each CPU-resident byte once per step and reuse it from shared memory (DirectKV). Both are in [[#How It Works|How It Works]].

## ***How We Got Here***
---
*Offloading started as a way to run models that didn't fit at all, then became a cache for prefixes, then a managed multi-tier system with its own hardware.*

```mermaid
timeline
    title From fitting models to tiering context
    2023 : FlexGen runs OPT-175B on one 16 GB GPU via CPU and disk
    2024 : NVIDIA shows GH200 KV offload over NVLink-C2C (Oct)
    2025 : Strata and SGLang HiCache split GPU and host layouts (Aug, Sep)
         : Dynamo KVBM tiers G1 to G4 with NIXL (Sep)
         : LMCache paper, up to 15x throughput with vLLM (Oct)
    2026 : vLLM 0.12 makes KV blocks contiguous across layers (Jan)
         : BlueField-4 CMX adds a G3.5 flash tier (Mar)
         : DirectKV zero-copy offload at OSDI, LMCache at MLSys
         : HiCache works with CP, PP and PD (Nov)
```

| Year | Step | What it fixed | Source |
|---|---|---|---|
| 2023 | FlexGen searches with a linear program for where each tensor lives across GPU, CPU and disk, and compresses weights and KV to 4 bits; about 1 token/s for OPT-175B on one 16 GB GPU at effective batch 144 | Models that don't fit at all, for offline throughput | [Sheng et al.](https://arxiv.org/abs/2303.06865) |
| 2024 | NVIDIA: GH200 KV offload over NVLink-C2C gives 1.2x to 2x better TTFT than x86 H100 offload over PCIe for Llama 3 70B multi-turn | The PCIe link as the bottleneck | [NVIDIA, Oct 2024](https://developer.nvidia.com/blog/nvidia-gh200-superchip-accelerates-inference-by-2x-in-multiturn-interactions-with-llama-models/) |
| 2025 | Strata shows paged KV loads reach only about 22% of PCIe 5.0 bandwidth (and about 5% on GH200) because transfers are a few KB; adds GPU-assisted I/O and layout decoupling | Small, scattered transfers | [Xie et al.](https://arxiv.org/html/2508.18572v1) |
| 2025 | SGLang HiCache: host and storage tiers under the radix cache, page-first host layout, copy kernels up to 3x faster than `cudaMemcpyAsync` | Production prefix caches beyond HBM | [LMSYS](https://lmsys.org/blog/2025-09-10-sglang-hicache) |
| 2025 | Dynamo KVBM: G1 device, G2 pinned host, G3 local NVMe, G4 remote, moved by CUDA copies and NIXL | A manager shared across vLLM and TensorRT-LLM | [Dynamo docs](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design) |
| 2025 | LMCache: 256-token chunks, gather kernels plus DMA, layer-wise pipelining; 400 Gbps CPU-to-GPU loading vs 88 Gbps for vLLM's then-native offload | Per-page copies | [Liu et al.](https://arxiv.org/html/2510.09665v2) |
| 2026 | vLLM 0.12 stores each block contiguously across all layers (block size up 2 x num_layers, e.g. 32 KB to 2 MB for Llama 3.1 8B), making one DMA per block efficient | Small-block DMA | [vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector) |
| 2026 | DirectKV reads CPU-resident KV in place on GH200 with tiled, pipelined attention | The HBM staging buffer | [Luo and Shen, OSDI 2026](https://www.usenix.org/system/files/osdi26-luo.pdf) |

## ***How It Works***
---
*A tiered KV manager is a cache with four mechanical parts: a layout that suits both kernels and links, a copy engine choice, an overlap schedule, and a write policy. Grace superchips, flash tiers and weight offload change the numbers but not the parts.*

#### **Layer-First on the GPU, Page-First Below**

Attention kernels want, for each layer, all of a request's KV pages for that layer. So GPU pools are usually **layer-first**: `[layer][page][tokens × heads × dim]`. For a transfer that is the worst order, because one request's data for one page is scattered across $L$ separate places, each only a few KB.

The fix every 2025 to 2026 system converged on is to keep the GPU layer-first and store everything below **page-first**: `[page][layer][...]`, so one page is one contiguous span of $L \times$ (per-layer page bytes) ([HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache); [Strata](https://arxiv.org/html/2508.18572v1)). Dynamo's KVBM describes each block as "a 2D array `[num_layers][page_size × inner_dim]`" in a default `FullyContiguous` layout ([KVBM design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design)). vLLM went further in 0.12 and made the GPU block itself contiguous across layers, which lets a plain DMA move it ([vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)). Page-first host layout plus zero-copy handoff to storage gave HiCache up to 2x throughput ([LMSYS](https://lmsys.org/blog/2025-09-10-sglang-hicache)).

#### **Moving the Bytes - DMA Engines vs Copy Kernels**

Two ways to copy between HBM and pinned host memory:

| | DMA (copy engines via `cudaMemcpyAsync`) | Copy kernel (SM threads load and store) |
|---|---|---|
| Best at | Large, physically contiguous copies | Many small scattered pieces; also does the layout change |
| Cost to compute | Almost none: separate hardware | Takes some SMs and memory bandwidth from the model |
| Measured | H100: about 50 GB/s one way; 83.4 GB/s both ways with 2 MB blocks ([vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)) | H100: 68.5 GB/s both ways ([vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)); about 50 GB/s on PCIe 5 with two 1,024-thread blocks; 40 to 150 GB/s on GH200 ([Strata](https://arxiv.org/html/2508.18572v1)) |
| End-to-end | Up to 32% more throughput than the kernel for Llama 3.1 8B in vLLM | Slightly better TTFT for tiny 0.5 MB blocks, about 6% throughput loss at 0% hit rate |

The design rule: once blocks are large and contiguous, use the copy engines; when they are small and scattered, a copy kernel confined to a couple of thread blocks wins. A minimal version of such a kernel, backing up a request's pages from a layer-first GPU pool into a page-first, mapped pinned host buffer:

```cuda
__global__ void backup_pages(const int4* __restrict__ pool,      // GPU pool [L][pool_pages][W]
                             int4* __restrict__ host,            // mapped pinned host [n][L][W]
                             const int* __restrict__ page_ids,   // this request's page numbers
                             int n, int L, int pool_pages, int W) {
  size_t total = (size_t)n * L * W;                              // 16-byte words to move
  for (size_t k = blockIdx.x * (size_t)blockDim.x + threadIdx.x; k < total;
       k += (size_t)gridDim.x * blockDim.x) {
    int w = k % W;  size_t r = k / W;
    int layer = r % L;  int i = r / L;                           // k = ((i*L)+layer)*W + w
    size_t src = ((size_t)layer * pool_pages + page_ids[i]) * W + w;
    __stcs(&host[k], __ldcs(&pool[src]));                        // streaming load and store
  }
}
// backup_pages<<<2, 1024, 0, io_stream>>>(pool, host_ptr, ids, n, L, pool_pages, W);
```

Line by line:

- `pool` is the GPU KV pool in layer-first order; `host` is a pinned buffer mapped into the GPU's address space (`cudaHostAlloc` with the mapped flag), laid out page-first; `W` is the number of 16-byte words in one page of one layer.
- The loop is grid-stride, so the kernel can be launched with just two blocks and still cover any amount of data. Two blocks keep the copy on two SMs and leave the rest of the GPU to the model, which is Strata's choice ([Strata](https://arxiv.org/html/2508.18572v1)).
- The index arithmetic turns the destination position `k` back into (page `i`, layer, word `w`), then finds where that word lives in the layer-first pool. This is the "one extra address calculation" that converts layouts during the copy.
- `int4` moves 16 bytes per thread per step, so neighbouring threads touch neighbouring addresses and the accesses coalesce ([[Memory Coalescing]]).
- `__ldcs` and `__stcs` are cache-streaming hints: the data is touched once, so it should not evict the model's working set from L2 ([[Read-Only Data Cache and Load Cache Hints]]).
- The launch goes on a dedicated `io_stream`, so it overlaps with the model's kernels on the compute stream ([[Streams, Events and Async Execution]]).

#### **Layer-Wise Overlap and Prefetch**

When a request hits a prefix held in host memory, the manager does not wait for all of it. It loads layer $i+1$'s pages into a one-layer HBM buffer while layer $i$ computes on a separate stream, and the compute stream waits on a per-layer event ([LMCache](https://arxiv.org/html/2510.09665v2); [HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache)).

```mermaid
sequenceDiagram
    participant Host as Host pool (page-first)
    participant IO as I/O stream
    participant C as Compute stream
    IO->>Host: read layer 1 pages
    IO-->>C: event: layer 1 ready
    C->>C: prefill new tokens, layer 1
    IO->>Host: read layer 2 pages (overlaps layer 1)
    IO-->>C: event: layer 2 ready
    C->>C: layer 2
    Note over IO,C: compute only stalls if a layer's load is slower than the previous layer's compute
```

Whether the load hides depends on how much *new* work the request carries. *Worked example:* Llama 3.1 8B, 32K tokens of cached prefix in host memory, 1K new tokens. Moving the prefix is $32{,}768 \times 131{,}072 \approx 4.3$ GB. Computing the new tokens is about $2P = 1.6\times10^{10}$ FLOPs per token for the linear layers plus about $4 \cdot L \cdot n_{ctx} \cdot d_{model} = 4 \times 32 \times 32{,}768 \times 4{,}096 \approx 1.7\times10^{10}$ for attention over the 33K context, so about $3.4\times10^{13}$ FLOPs in all, or about 68 ms at $5\times10^{14}$ FLOP/s.

| Link | Load time | Hidden behind 68 ms of compute? |
|---|---|---|
| PCIe Gen5, about 50 GB/s | about 86 ms | No: about 18 ms of stall |
| GH200 C2C with a copy kernel, about 150 GB/s (Strata's measured figure) | about 29 ms | Yes |

With a 128-token follow-up turn instead of 1K, compute drops to about 9 ms and the load is exposed on every link. That is why managers also **prefetch while the request waits in the queue**, and why Strata adds "bubble filling": while a batch is load-bound, run a decode batch, because decode uses HBM bandwidth and the load uses the host link ([Strata](https://arxiv.org/html/2508.18572v1)). For storage hits, HiCache stages into host memory first, with policies that range from best-effort to cancelling the prefetch when the request is due, to waiting for completion ([HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache)).

#### **Write Policies**

Backing up from HBM to host costs bandwidth on the same link that loads use (both directions together reach about 83 GB/s on H100, not 100). The policies mirror CPU caches:

- **Write-through:** copy every new block down as it is made; best reuse if the link has headroom.
- **Write-through-selective:** copy only blocks whose hit count shows they are hot.
- **Write-back:** copy down only on eviction, when the lower tier is short of capacity ([HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache)).

LMCache buffers decode-time KV and flushes it once a full 256-token chunk exists, and when one chunk goes to several destinations it increments a reference count instead of copying ([LMCache](https://arxiv.org/html/2510.09665v2)). Because offload is asynchronous, a well-built manager costs little on a cache miss: vLLM's connector showed minimal TTFT effect at 0% hit rate with DMA ([vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)).

#### **Grace Superchips - C2C, EGM and Zero-Copy**

On GH200, GB200 and GB300, the CPU tier is LPDDR5X behind NVLink-C2C instead of DDR5 behind PCIe. Three things change.

- **The G2 tier is faster.** Explicit copies run at about 211 GB/s H2D on GB200, roughly 4x a PCIe Gen5 x16 link, and the break-even and overlap arithmetic above shifts accordingly ([Graddon et al.](https://arxiv.org/html/2610.20354v1)). Small copies still waste it: Strata measured paged loads at about 5% of the link on GH200 until it switched to its copy kernel ([Strata](https://arxiv.org/html/2508.18572v1)).
- **In-place reads become possible.** Because the link is coherent and the GPU shares the CPU's page table, a kernel can read KV from `malloc` memory. DirectKV does this for attention: naive zero-copy re-fetches data across the link and hurts L2 hit rates, but tiling the CPU-resident KV so each tile is read once into shared memory moves the bottleneck back to HBM. On GH200 it reports up to 50% less CPU-GPU traffic, 43% less GPU memory (about 47 GB vs 74 to 88 GB for staging baselines) and up to 1.2x end-to-end ([Luo and Shen, OSDI 2026](https://www.usenix.org/system/files/osdi26-luo.pdf)).
- **Other Graces' memory joins the pool.** On an NVL72, [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory|EGM]] lets a GPU map another superchip's LPDDR5X, so a rack exposes 17 TB of LPDDR5X beside its 13.4 TB of HBM; remote reads run at the slowest hop (NVLink, then the remote C2C, then LPDDR5X shared by all readers). No published KV manager in this survey tiers across remote Graces' memory by default; that note lists it as an open question.

The trap on superchips is relying on unified memory hints instead of explicit placement. GB200 microbenchmarks found that a `cudaMemAdvise` preferred location alone left pages where they were (10 to 14 GB/s), that explicit or prefetched placement is needed before bandwidth-heavy kernels, and that oversubscribing HBM by 25% dropped bandwidth from above 4.6 TB/s to 968 GB/s ([Graddon et al.](https://arxiv.org/html/2610.20354v1)).

#### **SSD, Shared Storage and the G3.5 Tier**

Below host memory the per-GPU numbers drop by another order of magnitude, so these tiers mainly feed host memory ahead of time rather than HBM directly.

- **Local NVMe (G3).** KVBM writes host blocks to disk through NIXL's POSIX path, using GPUDirect Storage "when available", and can read a disk block straight into GPU memory ([KVBM design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design); [[GPUDirect RDMA and Storage]]). In practice the bounce buffer often wins: py-kvcache's GDS prototype through KvikIO was "slower than all our other implementations", and its CPU-staged direct-I/O design loaded from disk 2.0x faster than LMCache at 80K tokens, with preloading worth 1.34x of that ([py-kvcache](https://arxiv.org/pdf/2609.11744)).
- **Pool flash (G3.5).** NVIDIA's CMX (announced March 2026) is Ethernet-attached flash run by BlueField-4 DPUs, built for KV only: it skips durability and metadata work that general storage does, prestages blocks into G2 and G1 ahead of decode, and is driven by Dynamo and NIXL. NVIDIA claims up to 5x tokens per second and 5x power efficiency over general-purpose storage, without published baselines ([NVIDIA](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/); [CMX](https://www.nvidia.com/en-us/data-center/ai-storage/cmx/)).
- **Shared storage (G4).** KVBM treats it as "an opaque blob store accessed through NIXL" ([KVBM design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design)). Partners report 35 GB/s into one H100 and 270 GB/s across eight ([NVIDIA, Sep 2025](https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo)); one LMCache user reported 22 to 32% lower TTFT than full prefill once S3 Express reached nearly 1 GB/s ([LMCache](https://arxiv.org/html/2510.09665v2)). By the break-even above, that only works for large models.

Which pool a cluster's requests are routed to, and how a shared pool is kept consistent and safe across tenants, is the subject of [[KV Cache Serving as a Distributed Cache]].

#### **Weights in a Lower Tier**

Weights are the opposite of idle KV: every byte is read every decode step. Streaming 140 GB of Llama 3 70B weights per step takes about 42 ms from H100 HBM, about 311 ms at 450 GB/s over Grace C2C, and about 2.8 s over PCIe Gen5, and that cost is shared by however many sequences are in the batch. So weight offload is for throughput-oriented, very large batches (FlexGen's effective batch of 144) or for making a model run at all ([FlexGen](https://arxiv.org/abs/2303.06865)). On Grace systems the simplest form is managed memory: NVIDIA's example sets RAPIDS Memory Manager to managed mode and swaps PyTorch's allocator, so Llama 3 70B loads on a 96 GB GH200 GPU that otherwise runs out of memory, though the post reports no speed ([NVIDIA, Sep 2025](https://developer.nvidia.com/blog/accelerate-large-scale-llm-inference-and-kv-cache-offload-with-cpu-gpu-memory-sharing)). The more useful 2026 patterns offload *selectively*: rarely used MoE experts, embedding tables ([[Embedding Tables and Recommender Data Loading on GPUs]]), and draft or adapter weights, with compression to shrink the bytes ([[Lossless Compression of LLM Weights and Activations]]; [[Low-Precision Formats - FP8, FP4 and MX]]).

#### **The KV Managers Side by Side**

| Manager | Tiers | Transfer unit and mechanism | Overlap | Notable numbers (authors' own) |
|---|---|---|---|---|
| LMCache (vLLM, SGLang plug-in) | GPU, CPU, local disk, remote disk or object store, Redis, P2P between instances | 256-token chunks; gather kernel into a contiguous buffer, then DMA | Layer-wise on separate streams; prefetch while queued | Up to 15x throughput; 400 Gbps CPU-to-GPU loads ([paper](https://arxiv.org/html/2510.09665v2); MLSys 2026) |
| Dynamo KVBM (vLLM, TensorRT-LLM) | G1 device, G2 pinned host, G3 NVMe, G4 remote via NIXL | `FullyContiguous` blocks; CUDA copies or custom kernel; NIXL for disk and remote | Async per-path queues at the end of the forward pass | No figures in the design doc ([docs](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design)) |
| SGLang HiCache | GPU, host, external storage (3FS, Mooncake, NIXL, file) | Layer-first GPU, page-first host; copy kernels up to 3x faster than `cudaMemcpyAsync` | Layer-wise; storage prefetch with cancel/timeout policies | Up to 6x throughput, up to 80% lower TTFT ([LMSYS](https://lmsys.org/blog/2025-09-10-sglang-hicache)) |
| vLLM OffloadingConnector | GPU, CPU (pluggable backends) | Whole multi-layer block per DMA since 0.12 | Async; little cost on misses | Up to about 9x concurrent throughput on H100 as hit rate rises ([vLLM](https://vllm.ai/blog/2026-01-08-kv-offloading-connector)) |
| Strata (research, on SGLang) | GPU, host, disk | 128-byte granularity copy kernel on two blocks; layout decoupling | Delay-hit batching, load-balanced batches, bubble filling | Up to 5x lower TTFT than vLLM + LMCache ([paper](https://arxiv.org/html/2508.18572v1)) |
| DirectKV (research) | GPU, Grace LPDDR5X | No staging: attention reads CPU memory in tiles | Warp-level pipelining inside the kernel | Up to 1.2x end-to-end on GH200 ([OSDI 2026](https://www.usenix.org/system/files/osdi26-luo.pdf)) |

All of these numbers come from each system's authors on their own hardware and workloads, and they are not comparable with each other.

## ***Where It Is Now***
---
*As of December 2026, CPU-tier KV offload is standard in every major serving stack, SSD and pooled-flash tiers are routine for long agent histories, and research has moved to reading slow tiers in place and to scale-up memory pools.*

- **Default managers.** Dynamo 1.0 (March 2026) ships KVBM across GPU, CPU, SSD and object storage and installs into vLLM or TensorRT-LLM ([[KV Cache]]); vLLM's native connector and LMCache cover the CPU tier; SGLang's HiCache now works with context parallelism, pipeline parallelism, speculative decoding and prefill-decode disaggregation. In LMSYS's November 2026 benchmark on GB300 prefill engines with about 137K-token inputs, sharding the cache across CP ranks raised the GPU hit rate from 42.8% to 83.3% and cut mean prefill queue time 56%; a production deployment went from about 30% to 95% cache hit rate with external storage ([LMSYS, Nov 2026](https://lmsys.org/blog/2026-11-02-hicache-distributed-serving)).
- **Flash tiers built for KV.** BlueField-4 CMX is NVIDIA's G3.5 tier for Vera Rubin pods ([[Vera Rubin Architecture]]); CXL memory is the other candidate between local DRAM and the network ([[CXL and Memory Tiering]]; [[CXL Memory Pooling and Sharing]]).
- **Reading lower tiers in place.** DirectKV (OSDI 2026) shows zero-copy attention over Grace memory is practical with the right tiling. XM-Sparse (late 2026 preprint) keeps the full KV cache in an NVLink-attached memory pool and only a hot slice in HBM for sparse-attention models; on an emulated pool built from B300 GPUs, GPU-initiated DMA reached 624 GB/s for 16 KiB transfers against about 22 GB/s when the CPU submits them, and decode throughput rose up to 4.5x over HiSparse on GLM-5.3 ([XM-Sparse](https://arxiv.org/pdf/2611.22280)). The testbed is emulated, so treat the numbers as a design argument.
- **Where offload does not pay.** Independent measurements keep finding the break-even: py-kvcache saw no gain over GPU prefix caching on a production trace whose prompts averaged under its roughly 6K-token SSD break-even on an H100 ([py-kvcache](https://arxiv.org/pdf/2609.11744)).

## ***Trade-offs & Open Problems***
---
*Each tier buys capacity with bandwidth, and the right mix depends on model size, prompt length and how long contexts sit idle. The open problems are about predicting those, not about moving bytes.*

| Choice | Gains | Costs |
|---|---|---|
| CPU tier over PCIe | Cheap, large, simple | About 50 GB/s each way; small models and short follow-ups may not break even |
| CPU tier over NVLink-C2C | 4x or more over PCIe, in-place reads possible | Only on Grace systems; LPDDR5X is shared by two GPUs and by CPU work |
| SSD and storage tiers | Huge, persistent, shareable | Only large models or long prompts beat recompute; write bandwidth and flash wear |
| DMA copies | No SM cost | Needs large contiguous blocks |
| Copy kernels | Handle scattered pages and layout conversion | Take SMs and HBM bandwidth from the model |
| Zero-copy reads | No HBM staging buffer | Every byte crosses the slow link; needs careful tiling |
| Write-through | Highest reuse | Link bandwidth spent on blocks never reused |
| Weight offload | Models that don't fit | Per-step cost shared only by batch size |

Open problems:

- **Adaptive break-even.** LMCache concludes loading should switch on only past the crossover point but gives no closed-form rule ([LMCache](https://arxiv.org/html/2510.09665v2)); managers still mostly use static thresholds instead of the per-model $B^{*}$ above.
- **Copy engine contention.** KV offload, prefill-decode transfers ([[Prefill-Decode Disaggregation]]), checkpointing and collectives that use copy engines all share them; no stack schedules them jointly.
- **Rack-scale memory.** Whether NVL72-class racks should tier KV across remote Graces' LPDDR5X through EGM, and how that interacts with routing, is unsettled ([[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]).
- **Vendor numbers.** Most headline gains (CMX's 5x, storage partners' throughput, each manager's speedup) are self-reported on chosen workloads; independent reproductions such as py-kvcache report smaller or no gains on short-prompt traces.
- **Correctness across tiers.** Blocks moved between engines need the same hash, layout and model version on both sides; the key-scheme and isolation pitfalls are in [[KV Cache Serving as a Distributed Cache]].

## ***Resources***
---
*Read the vLLM connector post for the DMA-versus-kernel trade, Strata for why small transfers waste the link, and the LMCache paper for a full manager. The GB200 microbenchmark paper is the best source of real Grace numbers.*

- [LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference](https://arxiv.org/html/2510.09665v2): Liu et al., Oct 2025; MLSys 2026 ([talk](https://mlsys.org/virtual/2026/oral/3646)). Chunks, gather kernels, layer-wise pipelining, tiers and production lessons.
- [Inside vLLM's New KV Offloading Connector](https://vllm.ai/blog/2026-01-08-kv-offloading-connector): Ozeri and Harnik (IBM Research), Jan 8, 2026. DMA vs copy kernel, contiguous blocks, H100 bandwidths.
- [Strata: Hierarchical Context Caching for Long Context Language Model Serving](https://arxiv.org/html/2508.18572v1): Xie et al., Aug 2025. GPU-assisted I/O, layout decoupling, delay hits.
- [SGLang HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache): LMSYS, Sep 10, 2025, and [HiCache Across Multi-Parallelism and Distributed Serving](https://lmsys.org/blog/2026-11-02-hicache-distributed-serving), Nov 2, 2026.
- [Dynamo KVBM design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/kvbm/kvbm-design) and [How to Reduce KV Cache Bottlenecks with NVIDIA Dynamo](https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo): NVIDIA, Sep 2025.
- [No Buffer, No Bottleneck: Efficient Zero-Copy KV Cache Offloading for Long-Context LLMs](https://www.usenix.org/system/files/osdi26-luo.pdf): Luo and Shen (UVA), OSDI 2026. DirectKV.
- [Understanding NVIDIA Grace-Blackwell Unified Memory Through Placement-Controlled Microbenchmarks](https://arxiv.org/html/2610.20354v1): Graddon, Jarmusch and Chandrasekaran (Delaware), 2026.
- [XM-Sparse: High-Throughput Sparse-Attention LLM Serving over Scale-up Memory Pools](https://arxiv.org/pdf/2611.22280): Sun et al. (Netpreme, HKUST, NUS), late 2026 preprint.
- [Building py-kvcache: A Performance Characterization of External KV Caching for vLLM with NVMe SSDs](https://arxiv.org/pdf/2609.11744): Kanichai, De Matteis and Trivedi, Sep 2026. Independent break-even measurements.
- [NVIDIA GH200 Superchip Accelerates Inference by 2x in Multiturn Interactions](https://developer.nvidia.com/blog/nvidia-gh200-superchip-accelerates-inference-by-2x-in-multiturn-interactions-with-llama-models/): NVIDIA, Oct 28, 2024.
- [Accelerate Large-Scale LLM Inference and KV Cache Offload with CPU-GPU Memory Sharing](https://developer.nvidia.com/blog/accelerate-large-scale-llm-inference-and-kv-cache-offload-with-cpu-gpu-memory-sharing): NVIDIA, Sep 5, 2025. Managed memory with RMM on Grace.
- [Introducing NVIDIA BlueField-4-Powered Inference Context Memory Storage Platform](https://developer.nvidia.com/blog/introducing-nvidia-bluefield-4-powered-inference-context-memory-storage-platform-for-the-next-frontier-of-ai/): NVIDIA, Mar 16, 2026; product page [CMX](https://www.nvidia.com/en-us/data-center/ai-storage/cmx/).
- [FlexGen: High-Throughput Generative Inference of Large Language Models with a Single GPU](https://arxiv.org/abs/2303.06865): Sheng et al., ICML 2023.
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/): spec figures used in the worked examples.

## ***Related Notes***
---
*The AI & ML notes explain what the cache is; the Distributed Systems note explains sharing it across a cluster; the GPU notes below explain the links, copies and kernels this note relies on.*

- [[KV Cache]] — What is cached, its size per token, and compression; the object this note moves between tiers.
- [[PagedAttention]] — Fixed-size KV blocks and block tables, the unit every manager moves.
- [[KV Cache Serving as a Distributed Cache]] — Cluster-wide prefix indexes, cache-aware routing, pooled tiers and their failure modes.
- [[LLM Serving]] — The engines (vLLM, SGLang, TensorRT-LLM, Dynamo) these managers plug into.
- [[Prefill-Decode Disaggregation]] — The other big KV transfer path, sharing the same links and copy engines.
- [[Prefill-Decode Multiplexing on One GPU]] — Layer-wise prefill and bubbles on one GPU, a cousin of layer-wise loading.
- [[Prefix Caching for Hybrid Models]] — Why recurrent layers turn prefix reuse into state checkpoints.
- [[Sparse Attention]] — Why sparse decode can read KV from a slower tier.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C, ATS and the measured Grace bandwidths.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Mapping other superchips' memory across an NVL72.
- [[AMD MI300A and APU Programming]] — The shared-HBM alternative with no CPU tier at all.
- [[Unified Memory]] — Managed memory, prefetch and advice hints, and why hints alone don't place pages.
- [[GPUDirect RDMA and Storage]] — The NIC and NVMe paths into GPU memory used by G3 and G4.
- [[UCX and UCXX for GPU Communication]] — Transport layers under NIXL-style transfer libraries.
- [[Multi-GPU Communication - NVLink and NCCL]] — The NVLink bandwidth behind peer-HBM tiers.
- [[Streams, Events and Async Execution]] — The separate I/O stream and per-layer events.
- [[Memory Coalescing]] — Why the copy kernel moves 16-byte words in neighbouring addresses.
- [[Read-Only Data Cache and Load Cache Hints]] — The streaming hints that keep copies out of L2.
- [[TMA and Asynchronous Copies]] — Hardware-driven bulk copies, measured over a memory pool in XM-Sparse.
- [[GPU Memory Hierarchy]] — HBM and L2, the top of the ladder.
- [[Roofline Model and Arithmetic Intensity]] — The compute-versus-bytes reasoning behind the break-even.
- [[Out-of-Core GPU Query Processing and Spilling]] — The same tiering problem in GPU databases.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — Tiered embedding storage, the recommender twin of KV offload.
- [[Lossless Compression of LLM Weights and Activations]] — Fewer bytes to move per tier.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP8 KV and weights that lower the break-even bandwidth.
- [[Blackwell Architecture]] and [[Vera Rubin Architecture]] — The HBM capacities and C2C links each generation brings.
- [[LLM Serving Frontend Overheads on the Host]] — Other work competing for the same Grace or x86 CPU.
- [[CXL and Memory Tiering]] and [[CXL Memory Pooling and Sharing]] — A memory tier between local DRAM and the network.
- [[Copy Engines and Zero-SM Collectives]] — Collectives that now share the same copy engines as KV offload.
