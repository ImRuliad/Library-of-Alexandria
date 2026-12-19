---
tags:
  - gpu-programming
  - multi-gpu
  - mixture-of-experts
  - expert-parallelism
  - kernel-fusion
  - all-to-all
  - grouped-gemm
  - communication-overlap
  - megakernels
status: complete
sources:
  - https://arxiv.org/pdf/2606.19348v1
  - https://github.com/deepseek-ai/DeepGEMM
  - https://github.com/deepseek-ai/DeepEP
  - https://arxiv.org/abs/2502.19811
  - https://arxiv.org/html/2502.19811v2
  - https://proceedings.mlsys.org/paper_files/paper/2025/hash/e27ea0cd50b798ff8942caf9203f0992-Abstract-Conference.html
  - https://www.perplexity.ai/hub/blog/efficient-and-portable-mixture-of-experts-communication
  - https://arxiv.org/html/2506.04667v3
  - https://neurips.cc/virtual/2025/poster/119124
  - https://arxiv.org/pdf/2609.36070
  - https://cursor.com/blog/mixture-of-kittens
  - https://arxiv.org/pdf/2609.04244
  - https://arxiv.org/pdf/2611.04222
  - https://arxiv.org/pdf/2611.13188
  - https://arxiv.org/pdf/2607.19539
  - https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel
  - https://arxiv.org/abs/2603.13606
  - https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/mega-moe.html
  - https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/fused_moe/fused_moe/
  - https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/fused_moe/fused_moe.py
  - https://www.lmsys.org/blog/2026-10-24-dsv41-deepinfer
  - https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html
  - https://arxiv.org/abs/2006.16668
  - https://arxiv.org/pdf/2611.17857
created: 2026-11-28
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The MoE Layer as a Pipeline|The MoE Layer as a Pipeline]]
    - [[#Three Things Called a Fused MoE Kernel|Three Things Called a Fused MoE Kernel]]
    - [[#Token-Major, Expert-Major and Rank-Major Layouts|Token-Major, Expert-Major and Rank-Major Layouts]]
    - [[#When Can Communication Hide Under Compute|When Can Communication Hide Under Compute]]
    - [[#Tokens per Expert in Decode|Tokens per Expert in Decode]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Single-GPU Fused Experts - Gather, GEMM, Scatter|Single-GPU Fused Experts - Gather, GEMM, Scatter]]
    - [[#Dispatch Kernels - Push, Pull and Counts|Dispatch Kernels - Push, Pull and Counts]]
    - [[#Handing Tokens to the Expert GEMM|Handing Tokens to the Expert GEMM]]
    - [[#Overlapping Inside One Kernel - Comet|Overlapping Inside One Kernel - Comet]]
    - [[#Combine - Where the Weighted Sum Happens|Combine - Where the Weighted Sum Happens]]
    - [[#Whole-Layer Megakernels|Whole-Layer Megakernels]]
    - [[#Who Gets the SMs|Who Gets the SMs]]
    - [[#Choosing a Design|Choosing a Design]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A fused MoE kernel collapses the many steps of a Mixture-of-Experts layer (route, send tokens to experts, two expert GEMMs, send results back, weighted sum) into one or two kernels, so that data moves less, the CPU never has to learn the routing, and the network transfer hides under the matrix math.*

- **The layer:** a router picks $k$ experts per token; under expert parallelism (EP) each token is **dispatched** to the GPUs that hold its experts, multiplied by each expert's two weight matrices (up/gate, then down), and the outputs are sent back and **combined** as a router-weighted sum ([[Mixture of Experts]]; [GShard](https://arxiv.org/abs/2006.16668)).
- **Why fuse:** run unfused, that is a chain of separate kernels with HBM round trips between them, a host sync to learn per-expert token counts, and all-to-all traffic that sits on the critical path. Comet measured communication at up to 47% of MoE forward time in popular frameworks ([Comet](https://arxiv.org/abs/2502.19811)).
- **Three levels of fusion:**
  1. **Single-GPU fused experts:** gather, grouped GEMM, activation and router-weighted scatter in a few kernels (vLLM's Triton `fused_moe`; see [[Grouped GEMM and Ragged Batches]]).
  2. **Fine-grained overlap:** dispatch fused with the first GEMM and the second GEMM fused with combine, tile by tile (Comet, AMD Primus MegaMoE).
  3. **Whole-layer megakernel:** dispatch, both GEMMs, SwiGLU and combine in one persistent kernel (DeepGEMM's Mega MoE, Mixture-of-Kittens, FlashMoE; see [[Megakernels]]).
- **The rule of thumb:** communication can hide under compute when the interconnect is fast relative to the GPU's FLOPs. DeepSeek's condition is $C/B \le 2d$ FLOPs per byte, which is 6,144 for DeepSeek-V4-Pro: each GB/s of link bandwidth hides 6.1 TFLOP/s of compute ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)). That holds inside an NVLink domain and fails badly across a 400 Gb/s NIC.
- **Where it is now (Nov 2026):** DeepGEMM's Mega MoE (Apr 2026) is the reference whole-layer inference kernel and ships in SGLang for DeepSeek-V4.1; Mixture-of-Kittens (Sep 2026) does the same for training on GB300 NVL72; challengers beat Mega MoE in specific regimes, NVIDIA's NVLinkOneSided at up to 128 tokens per GPU and GC-MoE by splitting SMs with green contexts. A naive NCCL baseline still won nearly half of one 2026 training study's configurations, so the right answer depends on batch size and topology.

## ***The Problem***
---
*An MoE layer's work is data-dependent: nobody, least of all the CPU, knows how many tokens each expert gets until the router runs on the GPU. Every boundary between kernels either waits on that knowledge or wastes memory traffic.*

Count the steps of one MoE layer under EP, written as separate kernels:

| # | Step | What it does | Cost if it is its own kernel |
|---|---|---|---|
| 1 | Router + top-k | Score $E$ experts per token, keep $k$ ([[Top-k and Sampling Kernels]]) | Small, but a launch |
| 2 | Layout / count | Count tokens per expert and per destination GPU, prefix-sum offsets | Counts often copied to the host to size buffers: a **sync** that blocks [[CUDA Graphs]] |
| 3 | Dispatch | Send each token's hidden vector to the GPUs holding its experts (all-to-all) | Network time on the critical path; GPU math idle |
| 4 | Permute | Reorder received tokens expert by expert | Pure memory copy |
| 5 | GEMM 1 + SwiGLU | Up/gate projection per expert, activation | Grouped GEMM; intermediate written to HBM |
| 6 | GEMM 2 | Down projection per expert | Another HBM round trip |
| 7 | Unpermute + combine | Send results home (all-to-all) | Network time again |
| 8 | Weighted sum | $y_t = \sum_{j=1}^{k} g_{t,j}\, \mathrm{FFN}_{e_j}(x_t)$ | Another kernel and pass over memory |

Three costs fall out of that table:

- **Exposed communication.** Steps 3 and 7 move data while tensor cores sit idle, and steps 5 and 6 compute while the links sit idle. Coarse pipelining (split the batch into chunks and alternate) leaves bubbles at the ends of each chunk and shrinks the GEMMs ([Comet](https://arxiv.org/html/2502.19811v2)).
- **Granularity mismatch.** Communication naturally moves **tokens**; GEMMs naturally consume **tiles** of, say, 128 rows. A tile can only start when all 128 of its tokens have arrived, and the combine for a token can only start when all $k$ of its expert outputs exist ([Comet](https://arxiv.org/html/2502.19811v2)).
- **Host involvement.** If the CPU must read per-expert counts to launch the GEMM, every layer pays a device-to-host round trip and the layer cannot be captured into a CUDA Graph. Decode-time kernels therefore use fixed-capacity ("masked") buffers sized on the host and filled on the device ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM); [[Grouped GEMM and Ragged Batches]]).

Fusion attacks all three: keep the counts on the device, start each tile the moment its tokens land, and start sending each output the moment its tile is written.

## ***Foundations***
---
*Four ideas carry the rest of the note: the MoE layer as a producer-consumer pipeline, the three meanings of "fused MoE", the buffer layouts that connect communication to GEMMs, and the bandwidth-to-compute ratio that decides whether overlap can work at all.*

### The MoE Layer as a Pipeline

```mermaid
flowchart LR
    subgraph home["Token's home GPU"]
        R["Router + top-k"] --> L["Layout: counts and offsets"]
        W["Weighted sum of k outputs"]
    end
    subgraph expert["GPU holding expert e"]
        G1["GEMM 1: x · W_up/gate"] --> A["SwiGLU"] --> G2["GEMM 2: · W_down"]
    end
    L -- "dispatch (FP8 hidden vector)" --> G1
    G2 -- "combine (BF16 output)" --> W
```

The two arrows are the all-to-all exchanges. "Dispatch" and "combine" are the names every EP library uses ([DeepEP](https://github.com/deepseek-ai/DeepEP); [NCCL EP](https://arxiv.org/abs/2603.13606); [[Expert Parallelism and MoE Serving]]). DeepEP's benchmarks send FP8 on dispatch and BF16 on combine, which halves dispatch bytes while keeping the summed outputs in higher precision ([DeepEP](https://github.com/deepseek-ai/DeepEP); [[Low-Precision Formats - FP8, FP4 and MX]]).

Each arrow is a producer-consumer edge. Fusion is about replacing "wait for the whole producer kernel to finish" on those edges with "wait for the piece I need".

### Three Things Called a Fused MoE Kernel

| Level | What is fused | Examples | Where it pays |
|---|---|---|---|
| **Fused experts (one GPU)** | Gather of routed tokens, grouped GEMM, activation, router-weighted scatter | vLLM `fused_moe` (Triton), SonicMoE, MonoMoE | Any MoE on one GPU or with TP experts; no network involved |
| **Communication + GEMM overlap** | Dispatch with GEMM 1; GEMM 2 with combine; tile-level signals between them | Comet, AMD Primus MegaMoE (`dispatch_grouped_gemm`, `grouped_gemm_combine`), tile-level signaling (ICPP '26) | EP training and prefill, where both sides are large |
| **Whole-layer megakernel** | Dispatch, GEMM 1, SwiGLU, GEMM 2, combine (and sometimes routing) in one persistent kernel | DeepGEMM Mega MoE, Mixture-of-Kittens, FlashMoE | Decode and small-batch work where launch gaps and bubbles dominate |

Sources: [vLLM fused_moe](https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/fused_moe/fused_moe/), [MonoMoE](https://arxiv.org/pdf/2609.04244), [Comet](https://arxiv.org/html/2502.19811v2), [Primus MegaMoE](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/mega-moe.html), [Cui et al.](https://arxiv.org/pdf/2607.19539), [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM), [Mixture-of-Kittens](https://arxiv.org/pdf/2609.36070), [FlashMoE](https://arxiv.org/html/2506.04667v3).

The word "fused" is used loosely in papers and code. When someone says "fused MoE", ask which arrows in the flowchart they removed.

### Token-Major, Expert-Major and Rank-Major Layouts

Where the dispatched tokens land decides how cheaply the GEMM can read them:

- **Token-major:** tokens in their original order; the GEMM must gather rows by index. This is what single-GPU fused kernels read ([[Grouped GEMM and Ragged Batches]]).
- **Expert-major:** received tokens grouped expert by expert, each group padded to a tile boundary or to a fixed capacity. The grouped GEMM reads contiguous slabs. DeepEP's low-latency output feeds DeepGEMM's masked GEMM in this form ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)).
- **Rank-major:** one region per **source GPU**, so senders never collide and need no prior agreement on offsets. The GEMM reads tokens in place through slot indices. NVIDIA's NVLinkOneSided uses this; its workspace scales with token count, not expert count: 160 MiB for DeepSeek-V4.1-Flash on eight GPUs at up to 4,096 tokens per rank, against a 1,020 MiB expert-major GEMM input in DeepEP V2.5 plus DeepGEMM ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188)).

A layout whose size depends only on token count (not on routing) can be allocated once and captured in a CUDA Graph. That is the quiet reason so many 2026 designs converge on fixed-size rings and rank-major slots.

### When Can Communication Hide Under Compute

DeepSeek states the condition for perfect overlap in a fused EP kernel as ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)):

$$
\frac{C}{B} \le \frac{V_{\text{comp}}}{V_{\text{comm}}}
$$

*In words:* the GPU's peak compute $C$ (FLOP/s) divided by its interconnect bandwidth $B$ (bytes/s) must be no larger than the number of FLOPs the layer does per byte it sends. If it is larger, the link is the bottleneck and some communication stays exposed.

For one token routed to one expert with hidden size $h$ and expert intermediate size $d$:

- **Compute:** GEMM 1 maps $h \to 2d$ (gate and up), $2 \cdot h \cdot 2d = 4hd$ FLOPs; GEMM 2 maps $d \to h$, $2hd$ FLOPs; total $V_{\text{comp}} = 6hd$.
- **Communication:** FP8 dispatch is $h$ bytes, BF16 combine is $2h$ bytes; total $V_{\text{comm}} = 3h$.

So $V_{\text{comp}}/V_{\text{comm}} = 6hd / 3h = 2d$, and the hidden size cancels. DeepSeek-V4-Pro gives $2d = 6{,}144$ FLOPs per byte, which DeepSeek phrases as "each GB/s of bandwidth can hide communication for 6.1 TFLOP/s of compute" ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)).

**Worked example.** Use [[Blackwell Architecture]] and Hopper datasheet numbers: dense FP8 is 2 PF on H100 and 5 PF on B300; NVLink is 900 GB/s per H100 and 1.8 TB/s per B300, both counting both directions, so half that each way; a ConnectX-7 NIC is 400 Gb/s = 50 GB/s.

| Path | $C$ (FP8 dense) | $B$ (one direction) | $C/B$ (FLOPs per byte) | Hides under 6,144? |
|---|---|---|---|---|
| H100 over NVLink 4 | $2 \times 10^{15}$ | $450 \times 10^{9}$ | about 4,400 | Yes |
| B300 over NVLink 5 | $5 \times 10^{15}$ | $900 \times 10^{9}$ | about 5,600 | Yes, barely |
| H100 over one 400 Gb/s NIC | $2 \times 10^{15}$ | $50 \times 10^{9}$ | 40,000 | No, by 6.5x |

Two cautions on reading this. Real grouped GEMMs run well below peak $C$, which helps the inequality; and the B300 row is close to the line, which is one reason DeepSeek asks vendors to "design toward the compute-to-bandwidth balance point" rather than scale bandwidth forever ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)). Across nodes, overlap alone cannot save you; that is why cross-node EP leans on hierarchical routing (aggregate inside the NVLink domain, then one message per remote node) and on rack-scale NVLink ([HybridEP](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel); [[Multi-GPU Communication - NVLink and NCCL]]).

### Tokens per Expert in Decode

With $T$ tokens per GPU, $P$ GPUs in the EP group, $E$ routed experts and top-$k$ routing, the average number of tokens each expert sees per step is

$$
\bar{m} = \frac{T \cdot P \cdot k}{E}.
$$

*In words:* every token creates $k$ expert visits, and those visits are spread over $E$ experts. **Example:** DeepSeek-V3-style routing ($E = 256$, $k = 8$) with $P = 64$ and $T = 128$ gives $\bar{m} = 128 \cdot 64 \cdot 8 / 256 = 256$ rows per expert; at $T = 1$ it is 2. At two rows per expert the GEMM is pure weight streaming, which is why decode kernels (MonoMoE, NVLinkOneSided) chase latency and transfer size, and large-batch kernels chase overlap.

## ***How We Got Here***
---
*MoE communication started as two NCCL all-to-alls around ordinary GEMMs (2020), moved to chunked pipelining, then to GPU-initiated transfers inside kernels (2025), and in 2026 to single kernels that own the whole layer.*

```mermaid
timeline
    title Fused MoE kernels
    2020 : GShard - all-to-all dispatch and combine around expert FFNs
    2025 : Comet (ByteDance) - tile-level overlap, production at 10k-GPU scale
         : DeepEP and pplx-kernels - GPU-initiated dispatch and combine on NVSHMEM
         : FlashMoE (Cornell) - first whole distributed MoE layer in one kernel
    2026 : HybridEP (NVIDIA) and NCCL EP - TMA pipelines and EP inside NCCL
         : DeepGEMM Mega MoE and DeepSeek-V4 - production whole-layer kernel
         : MonoMoE, Mixture-of-Kittens - decode and training megakernels
         : GC-MoE, NVLinkOneSided - green contexts and one-sided NVLink
```

| When | What happened | What it fixed | Source |
|---|---|---|---|
| 2020 | GShard defines EP with all-to-all dispatch and combine around expert FFNs. | Scaling sparse models past one device. | [Lepikhin et al.](https://arxiv.org/abs/2006.16668) |
| Feb 2025 | Comet (ByteDance Seed, MLSys 2025) fuses dispatch into GEMM 1 and GEMM 2 into combine at tile granularity, with dedicated communication thread blocks; up to 1.96x per MoE layer and 1.71x end to end; deployed on 10,000-GPU clusters. | Coarse chunk pipelining and its bubbles. | [Comet](https://arxiv.org/abs/2502.19811), [MLSys](https://proceedings.mlsys.org/paper_files/paper/2025/hash/e27ea0cd50b798ff8942caf9203f0992-Abstract-Conference.html) |
| Feb 2025 | DeepEP: high-throughput and low-latency dispatch/combine kernels on NVSHMEM and IBGDA, feeding DeepGEMM's masked grouped GEMM. | NCCL all-to-all's host-driven, padded transfers. | [DeepEP](https://github.com/deepseek-ai/DeepEP), [[GPU-Initiated Communication with NVSHMEM]] |
| Apr 2025 | Perplexity's pplx-kernels split dispatch and combine into send and receive halves using three NVSHMEM calls. | Portability across NICs; overlap between halves. | [Perplexity](https://www.perplexity.ai/hub/blog/efficient-and-portable-mixture-of-experts-communication) |
| 2025 | TileLink (ByteDance Seed, MLSys 2025) generates overlapping kernels from tile-centric primitives. | Hand-writing every fused kernel. | [TileLink](https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html) |
| Jun 2025 | FlashMoE (Cornell, NeurIPS 2025) runs a whole distributed MoE layer in one persistent kernel with processor, scheduler and subscriber blocks. | Kernel launch gaps and CPU-driven scheduling. | [FlashMoE](https://arxiv.org/html/2506.04667v3) |
| Feb 2026 | NVIDIA's Hybrid-EP: per-block TMA pipelines with warp groups for RDMA, G2S, S2G and reduction; integrated in Megatron Core on GB200. | SMs spent on communication; RDMA-NVLink hierarchy. | [NVIDIA blog](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel) |
| Mar 2026 | NCCL EP puts dispatch and combine on NCCL's device API with low-latency and high-throughput modes. | Every engine shipping its own EP kernels. | [NCCL EP](https://arxiv.org/abs/2603.13606) |
| Apr 2026 | DeepGEMM Mega MoE (Apr 16) and the DeepSeek-V4 report: dispatch, both GEMMs, SwiGLU and combine in one pipelined kernel, 1.50 to 1.96x over unfused. | Communication exposed between kernels. | [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM), [DeepSeek-V4](https://arxiv.org/pdf/2606.19348v1) |
| Aug-Sep 2026 | MonoMoE (Amazon) fuses routing through reduction for FP8 decode; Mixture-of-Kittens (Cursor, Stanford) builds a deterministic training megakernel for NVL72. | Decode latency; training on scale-up domains. | [MonoMoE](https://arxiv.org/pdf/2609.04244), [MoK](https://arxiv.org/pdf/2609.36070) |
| Nov 2026 | GC-MoE splits SMs between dispatch and GEMM with green contexts; NVLinkOneSided pushes tokens with no metadata exchange. Both beat Mega MoE in some regimes. | Mega MoE's device-wide barriers and small-batch latency. | [GC-MoE](https://arxiv.org/pdf/2611.04222), [NVLinkOneSided](https://arxiv.org/pdf/2611.13188) |

## ***How It Works***
---
*Every design answers the same four questions: how tokens get to the expert's GPU, how the GEMM learns they have arrived, where the weighted sum happens, and which SMs do which job.*

### Single-GPU Fused Experts - Gather, GEMM, Scatter

*Before any network is involved, the experts themselves can be fused: one kernel gathers each token's row by index, multiplies by that block's expert, scales by the router weight and writes in place, so the permuted copy never exists.*

vLLM's Triton `fused_moe` path is the best-known example. Its `fused_experts` routine prepares a sorted assignment, runs the GEMM kernel for the up/gate projection, applies the activation, runs the same kernel for the down projection with router weights, and then `moe_sum` adds the $k$ rows of each token ([vLLM source](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/fused_moe/fused_moe.py)). The kernel's docstring defines `sorted_token_ids` as "the sorted indices of tokens, repeated topk times and arranged by the expert index", padded so each expert's run is divisible by `BLOCK_SIZE_M`, and `expert_ids` as "the indices of the expert for each block" ([vLLM docs](https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/fused_moe/fused_moe/)).

A simplified version of its core (no quantization, $K$ divisible by `BK`):

```python
@triton.jit
def moe_gemm(A, W, C, topk_w, sorted_ids, expert_ids, n_post_pad, N, K, num_valid,
             TOP_K: tl.constexpr, MUL_W: tl.constexpr,
             BM: tl.constexpr, BN: tl.constexpr, BK: tl.constexpr):
    pid_m, pid_n = tl.program_id(0), tl.program_id(1)
    if pid_m * BM >= tl.load(n_post_pad):
        return
    rows = tl.load(sorted_ids + pid_m * BM + tl.arange(0, BM))
    mask = rows < num_valid
    e = tl.load(expert_ids + pid_m)
    offs_n = pid_n * BN + tl.arange(0, BN)
    acc = tl.zeros((BM, BN), dtype=tl.float32)
    for k0 in range(0, K, BK):
        offs_k = k0 + tl.arange(0, BK)
        a = tl.load(A + (rows // TOP_K)[:, None] * K + offs_k[None, :], mask=mask[:, None], other=0.0)
        b = tl.load(W + e * N * K + offs_n[None, :] * K + offs_k[:, None])
        acc += tl.dot(a, b)
    if MUL_W:
        acc *= tl.load(topk_w + rows, mask=mask, other=0.0)[:, None]
    tl.store(C + rows[:, None] * N + offs_n[None, :], acc.to(tl.bfloat16), mask=mask[:, None])
```

Line by line, in plain words:

- **`pid_m`, `pid_n`:** each program owns one block of `BM` routed rows and one strip of `BN` output columns.
- **`n_post_pad` check:** the grid is sized for the worst case; programs past the real (padded) row count exit at once. This is how the launch stays fixed while the routing changes.
- **`rows`:** the block's entries of `sorted_ids`. Each entry is a flattened (token, slot) index, so row `r` means token `r // TOP_K`'s `r % TOP_K`-th expert choice. Padding entries hold a value $\ge$ `num_valid`.
- **`mask`:** marks real rows; padded rows load zeros and are never stored.
- **`e`:** one expert per row block, because the sort guaranteed every block belongs to a single expert.
- **The `a` load:** the **gather**. Instead of reading a permuted copy, it reads row `rows // TOP_K` of the original activations, so step 4 of the problem table disappears.
- **The `b` load:** the expert's weight tile, offset by `e * N * K` into the stacked $(E, N, K)$ weight tensor.
- **`tl.dot`:** the tensor-core MMA, accumulated in FP32 ([[Triton]]).
- **`MUL_W`:** on the down projection, multiply each row by its router weight, so the final step is a plain sum.
- **`tl.store`:** the **scatter**. Output row `rows` lands at its (token, slot) position, so `moe_sum` adds `TOP_K` adjacent rows per token.

For the down projection the same kernel is called with `TOP_K = 1`, because its input (the activated intermediate) is already in (token, slot) order. The remaining unfused pieces (alignment sort, activation, `moe_sum`) are exactly what SonicMoE and cuDNN's grouped GEMM + SwiGLU fold into prologues and epilogues ([[Grouped GEMM and Ragged Batches]]; [[Kernel Fusion]]).

### Dispatch Kernels - Push, Pull and Counts

*Dispatch is a sparse all-to-all whose sizes are only known on the device, so the kernels that do it are mostly about signaling: how the receiver learns how many tokens are coming and when they have landed.*

The design space has three axes:

- **Who moves the data.** **Push:** the sender writes into the receiver's buffer. **Pull:** the receiver reads from the sender's buffer once told what to fetch. DeepSeek's Mega MoE pulls, citing "the high notification latency that fine-grained push entails" ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)); Mixture-of-Kittens pulls on dispatch and pushes on combine in the forward pass, and mirrors that in the backward pass ([MoK](https://arxiv.org/pdf/2609.36070)).
- **How counts travel.** pplx-kernels has one warp compute per-expert counts and send them with `nvshmemx_signal_op`, offset by one so a zero-to-nonzero change means "arrived"; the remaining warps pack tokens and send them with `nvshmemx_putmem_signal_nbi_warp`, which also bumps a remote counter; the receiver polls with `nvshmem_uint64_wait_until` ([Perplexity](https://www.perplexity.ai/hub/blog/efficient-and-portable-mixture-of-experts-communication)).
- **How completion is detected.** NVLinkOneSided offers two protocols over plain loads, stores and atomics on CUDA VMM symmetric memory. **FENCE:** per-peer flags set after a system-scope fence. **SENTINEL:** slots are pre-filled with a sentinel bit pattern and a slot is complete once no word matches it, so the data is its own flag ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188); [[CUDA Memory Model and Atomics]]).

```mermaid
sequenceDiagram
    participant S as Sender GPU (warps)
    participant R as Receiver GPU symmetric buffer
    participant K as Receiver expert GEMM
    S->>R: signal_op(count + 1) per expert
    S->>R: putmem_signal_nbi(tokens), bump arrival counter
    Note over S: send half returns, no global sync
    R->>R: wait_until(counter == count)
    R->>K: tokens ready, start tiles for that expert
```

Two further details decide real performance:

- **Low-latency vs high-throughput modes.** Decode batches (1 to 128 tokens) want a full mesh of direct writes; prefill and training batches (thousands of tokens) want aggregation inside the NVLink domain and one message per remote node ([NCCL EP](https://arxiv.org/abs/2603.13606); [[Expert Parallelism and MoE Serving]]).
- **How many SMs move data.** Hybrid-EP runs each CUDA block as a self-contained pipeline of warp groups (RDMA via IBGDA, G2S into shared-memory FIFOs, S2G to peers' buffers, reduction), using TMA for NVLink transfers; it fills NVLink on 8 H100s "with only eight SMs" and needs about 4 SMs to approach a 400 Gb/s NIC across 4 nodes ([NVIDIA](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel); [[TMA and Asynchronous Copies]]). DeepEP V2 reports cutting SM use for V3-like training from 24 to 4-6 SMs ([DeepEP](https://github.com/deepseek-ai/DeepEP)).

### Handing Tokens to the Expert GEMM

*The edge between dispatch and GEMM 1 is where fusion either happens or does not: a separate GEMM kernel needs a finished buffer; a fused one needs only a finished tile.*

| Hand-off | How the GEMM knows the tokens are there | Example |
|---|---|---|
| Kernel boundary, masked layout | Dispatch kernel ends; GEMM reads per-expert counts from a device mask | DeepEP low-latency output into DeepGEMM `m_grouped_fp8_gemm_nt_masked` ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)) |
| Kernel boundary, PDL | Next kernel launches early and waits at `griddepcontrol.wait` | NVLinkOneSided captures the whole layer in a graph with PDL ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188); [[Programmatic Dependent Launch]]) |
| Per-tile signal in one kernel | GEMM tile waits on a counter for its rows' arrival | Comet; Primus `dispatch_grouped_gemm` ([Comet](https://arxiv.org/html/2502.19811v2); [Primus](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/mega-moe.html)) |
| Ring buffer in one kernel | Dispatch warps fill a ring block; GEMM consumes it once full | Mega MoE's per-block token ring; MoK's macrobatch ring; GC-MoE's token ring across green contexts ([GC-MoE](https://arxiv.org/pdf/2611.04222); [MoK](https://arxiv.org/pdf/2609.36070)) |

Ordering matters as much as signaling. Comet sorts tokens by source rank and computes tiles of **local** tokens first while remote tokens are still in flight ([Comet](https://arxiv.org/html/2502.19811v2)); the ICPP '26 tile-signaling design computes **remote-bound** output tiles first so the return transfer can start earliest ([Cui et al.](https://arxiv.org/pdf/2607.19539)).

### Overlapping Inside One Kernel - Comet

*Comet's two ideas, splitting the shared buffer along the dimension the consumer does not reduce over and giving communication its own thread blocks, are the template most later fused kernels follow.*

**Shared-tensor decomposition.** The tensor passed between producer and consumer is split along a dimension where the consumer's pieces are independent ([Comet](https://arxiv.org/html/2502.19811v2)):

- **Dispatch → GEMM 1:** split along **M (tokens)**. Tokens are independent rows of a GEMM; splitting along the hidden dimension would not help because the GEMM reduces over it.
- **GEMM 2 → combine:** split along **N (hidden columns)**. The top-$k$ weighted sum couples the $k$ rows of each token along M, so waiting for whole rows means waiting for every expert. Running the grouped GEMM column strip by column strip lets the reduction and send start after the first $T_N$ columns are done.

Rescheduled pieces are regrouped back into full tiles so GEMM efficiency is kept.

**Thread-block specialization.** Communication and compute share one kernel but not one thread block. Compute blocks are CUTLASS-style GEMMs (a TMA producer warp and tensor-core consumer warps on Hopper); communication blocks read GEMM output from global memory, do the top-$k$ reduction, and write locally or to remote GPUs through NVSHMEM. Keeping long-latency remote accesses out of the asynchronous GEMM pipeline is the point ([Comet](https://arxiv.org/html/2502.19811v2); [[Warp Specialization]]).

**Adaptive split.** The best number of communication blocks moves with shape and parallel layout: on H100 with TP = 8 it rose from 18 to 26 as M went from 4,096 to 16,384, and moving to TP = 4 at M = 16,384 raised it to 46. Comet ships precompiled kernels for each split and picks one from offline profiles ([Comet](https://arxiv.org/html/2502.19811v2)).

Results: up to 1.96x on one MoE layer, 1.71x average end to end, 86.5% of communication latency hidden versus 68.6% for Tutel; 1.19x to 1.46x even on PCIe-only L20 GPUs at about 25 GB/s ([Comet](https://arxiv.org/html/2502.19811v2)).

### Combine - Where the Weighted Sum Happens

*Combine is not just the reverse of dispatch: it includes a reduction, and where that reduction runs decides traffic, memory and determinism.*

- **At the receiver (home GPU).** Senders write BF16 expert outputs into private per-expert regions; the home GPU polls arrival counters and computes the weighted average locally. pplx-kernels does this, and its combine-receive kernel holds the only global synchronization, which also stops ranks running ahead into the next dispatch ([Perplexity](https://www.perplexity.ai/hub/blog/efficient-and-portable-mixture-of-experts-communication)).
- **At the sender, hierarchically.** Hybrid-EP first reduces tokens within the node, then sends partial sums to same-rail GPUs on other nodes for the final reduction, so each token crosses the NIC once rather than $k$ times ([NVIDIA](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel)).
- **By atomics.** MonoMoE combines down-projection partial sums with `atomicAdd` into one output buffer, which is fast but makes the result depend on arrival order ([MonoMoE](https://arxiv.org/pdf/2609.04244)).
- **Deterministically.** Mixture-of-Kittens either orders atomics in software or replaces them with temporary buffers reduced in a fixed order, so the "same input produces bitwise-identical output regardless of hardware scheduling" ([MoK](https://arxiv.org/pdf/2609.36070); [[Deterministic and Batch-Invariant Kernels]]).
- **Tile by tile from the epilogue.** The ICPP '26 design adds a fence and a ready flag to each CUTLASS epilogue tile store; a persistent consumer on 10 to 20 SMs polls the flags and sends contiguous row bands as single remote writes. On 4 A100s it reports up to 2.74x MoE-layer speedup over FasterMoE, with 71.9% to 99.9% of the return transfer overlapped ([Cui et al.](https://arxiv.org/pdf/2607.19539)).

### Whole-Layer Megakernels

*The furthest point of fusion is one persistent kernel that owns the entire layer, with warps or blocks handing work to each other through on-device flags and rings ([[Megakernels]]; [[Persistent Kernels and Stream-K]]).*

**DeepGEMM Mega MoE (DeepSeek, Apr 2026).** "Mega MoE fuses and overlaps EP dispatch, linear 1 and linear 2 (FP8xFP4 or FP8xFP8), SwiGLU, and EP combine"; it needs multi-process launch with symmetric memory, and inputs are copied into its buffer before each call ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)). The DeepSeek-V4 report describes the schedule:

- Experts are split into **waves**. A wave's GEMMs start once its tokens have arrived; in steady state the current wave computes while the next wave's tokens move and the previous wave's results are sent back.
- Dispatch is **pull-based**: each GPU reads activations from remote GPUs.
- Against unfused baselines it is 1.50 to 1.73x faster for general inference and up to 1.96x for latency-sensitive work such as RL rollouts and fast agent serving ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)).

An outside reading by the GC-MoE authors adds that the public SM100 kernel occupies every SM on a B300 with warp-specialized dispatch, GEMM and combine roles, opens with a cross-rank barrier and ends "every replay" with a workspace-clean pass and another cross-rank barrier ([GC-MoE](https://arxiv.org/pdf/2611.04222)).

```mermaid
sequenceDiagram
    participant D as Dispatch warps
    participant G as GEMM warps (L1, SwiGLU, L2)
    participant C as Combine warps
    D->>D: pull wave 1 tokens
    D->>G: wave 1 ready
    par overlapped steady state
        G->>G: compute wave 1
    and
        D->>D: pull wave 2 tokens
    end
    G->>C: wave 1 outputs
    par
        C->>C: send wave 1 results home
    and
        G->>G: compute wave 2
    and
        D->>D: pull wave 3 tokens
    end
```

**Mixture-of-Kittens (Cursor and Stanford, Sep 2026).** A single deterministic training megakernel for GB300 NVL72 covering dispatch, shared and routed expert FFNs, gated activation and combine, with separate SMs for FFNs and for communication signaling each other through a GPU-local barrier, a fixed-size macrobatch ring, MXFP8 quantization fused into dispatch and the GEMMs, and a backward kernel that replays the forward ring. It uses Cluster Launch Control to yield SMs to higher-priority streams such as FSDP all-gathers ([MoK](https://arxiv.org/pdf/2609.36070); [Cursor](https://cursor.com/blog/mixture-of-kittens)).

**FlashMoE (Cornell, 2025).** One persistent kernel whose blocks act as **processors** (compute tiles), a **scheduler** (assigns tile tasks) and a **subscriber** (decodes tile packets arriving from peers), with device-initiated NVSHMEM transfers and CUTLASS GEMMs; tokens go only to GPUs with active experts, unpadded. It reports up to 6x lower latency and 5.7x higher throughput than baselines on 8 H100s, "despite using FP32 while baselines use FP16" ([FlashMoE](https://arxiv.org/html/2506.04667v3)).

**MonoMoE (Amazon, Aug 2026).** A decode-only kernel for $B \le 8$ tokens on H200 that fuses "routing, top-k selection, quantization, both expert projections, activation, and reduction in one launch". It is **weight-major**: parallelism comes from the weight matrices, tokens sit on the small N side of the MMA (SwapAB), readiness flags replace grid barriers, and 8 compute warps plus 4 prefetch/epilogue warps share each CTA. It is up to 1.54x faster than vLLM's grouped-GEMM `fused_moe` on the isolated operator, with gains shrinking as $B$ grows ([MonoMoE](https://arxiv.org/pdf/2609.04244)).

### Who Gets the SMs

*Communication needs some SMs to issue loads, stores and signals; the designs differ in whether those SMs are separate blocks, separate warps on every SM, or a separate partition.*

| Strategy | How | Pros | Cons | Example |
|---|---|---|---|---|
| Warps on every SM | Dispatch, GEMM and combine warp groups co-resident on each SM | No idle SMs; finest overlap | Every SM pays registers and shared memory for staging; device-wide barriers | Mega MoE (per GC-MoE's reading) |
| Dedicated blocks in one kernel | Some CTAs communicate, others compute | Isolates long-latency remote ops from the MMA pipeline | Split must be tuned per shape | Comet, MoK, FlashMoE |
| Separate kernels, partitioned SMs | Green contexts give dispatch a small partition (20 of 148 SMs on B300) and the GEMM the rest, in one CUDA Graph | Each kernel keeps full per-SM resources; no cross-rank barrier per replay (double-buffered counters) | Fixed partition; two kernels to tune | GC-MoE ([GC-MoE](https://arxiv.org/pdf/2611.04222); [[Green Contexts and SM Partitioning]]) |
| Copy engines or NIC | No SMs at all for bulk moves | Frees all SMs | Coarse; poor for tiny, scattered tokens | DeepEP V1's zero-SM low-latency RDMA mode, since dropped in V2 ([DeepEP](https://github.com/deepseek-ai/DeepEP)) |

GC-MoE's result is a useful data point on this axis: by not sharing SMs, it beat Mega MoE at all 54 measured points, by a mean 1.19x on H20 and 1.11x on B300 ([GC-MoE](https://arxiv.org/pdf/2611.04222)).

### Choosing a Design

| Situation | Usually best | Why |
|---|---|---|
| One GPU or TP-sharded experts | Fused experts (vLLM `fused_moe`, SonicMoE, cuDNN grouped GEMM + SwiGLU) | No network; fusion is about gathers and epilogues |
| Decode, 1 to 8 tokens per GPU, one node | Weight-major megakernel (MonoMoE) or one-sided NVLink dispatch plus masked GEMM | Weight streaming and microseconds of latency dominate |
| Decode, up to about 128 tokens per GPU, NVLink domain | NVLinkOneSided-style push into rank-major slots, graph-captured | 17.4 µs round trip at one token vs 47.9 µs for DeepEP; beats Mega MoE up to 128 tokens per GPU ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188)) |
| Larger inference batches in an NVLink domain | Whole-layer kernel (Mega MoE) or green-context split (GC-MoE) | Enough work per wave to hide the transfers; Mega MoE leads NVLinkOneSided from 256 tokens, by up to 35% at 4,096 |
| Training on NVL72 | Training megakernel (MoK) or Hybrid-EP with Megatron | Forward and backward fused; deterministic reductions |
| Cross-node EP over InfiniBand | Hierarchical HT kernels (DeepEP, Hybrid-EP, NCCL EP) with micro-batch overlap | $C/B$ is far above $2d$; aggregation matters more than fusion |

## ***Where It Is Now***
---
*As of November 2026, whole-layer fused MoE is in production for DeepSeek-V4-class models, but no design wins everywhere: one-sided NVLink transfers win small batches, SM-partitioned pipelines beat the device-wide megakernel, and a plain NCCL baseline still wins some training configurations.*

- **Production inference.** SGLang integrates DeepGEMM and DeepEP plus DeepSeek's "Mega series" (MegaAttention, MegaMoE, MegaGate, Mega-mHC); per the SGLang team, "MegaMoE fuses token dispatch, expert GEMMs and the combine into one kernel" (Oct 24 2026) ([LMSYS](https://www.lmsys.org/blog/2026-10-24-dsv41-deepinfer); see also [[Expert Parallelism and MoE Serving]]). DeepGEMM's Sep 2026 releases added "MoE and Indexer optimizations", locality-domain features and an Ascend port ([DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)).
- **Challengers to Mega MoE.** NVIDIA's NVLinkOneSided (2026) completes dispatch and combine 1.2 to 3.0x faster than DeepEP on B300 and makes the whole layer up to 2.4x faster than DeepEP + DeepGEMM; it beats Mega MoE up to 128 tokens per GPU and loses above 256 ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188)). GC-MoE (Nov 2 2026) beats Mega MoE at all 54 points on H20 and B300 by keeping dispatch and GEMM in separate green contexts ([GC-MoE](https://arxiv.org/pdf/2611.04222)).
- **Training.** Mixture-of-Kittens reports up to 2.37x (MXFP8 forward) and 1.78x (MXFP8 backward) per layer against the fastest baseline at EP 64, and 1.41x tokens/s/GPU end to end (761.0 to 1,070.2) on 512 GB300 GPUs. The same paper found a naive PyTorch + NCCL baseline beat every alternative in nearly half the configurations it tested, and best minibatch size alone swung results by 1.38x to 3.53x ([MoK](https://arxiv.org/pdf/2609.36070)). NVIDIA's Hybrid-EP gives 1.14x over DeepEP for DeepSeek-V3 MXFP8 training in Megatron on GB200 ([NVIDIA](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel)).
- **Libraries underneath.** DeepEP V2 moved from NVSHMEM to NCCL's Gin backend, unifies both modes in one `ElasticBuffer`, supports EP up to 2,048, and reports 726 GB/s dispatch and 740 GB/s combine over NVLink on 8 SM100 GPUs at 64 SMs; it dropped the zero-SM RDMA low-latency mode and has an experimental LL-SBO branch that overlaps the down GEMM with combine sends ([DeepEP](https://github.com/deepseek-ai/DeepEP); [[GPU-Initiated Communication with NVSHMEM]]).
- **AMD.** AMD Primus 26.10 ships MegaMoE for MI355X (gfx950): two FlyDSL kernels, `dispatch_grouped_gemm` and `grouped_gemm_combine`, BF16 with optional MXFP8, EP-only, replacing Megatron's MoE layer; the docs give no performance figures ([Primus](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/mega-moe.html); [[ROCm and HIP]]).
- **Beyond GPUs.** A Nov 2026 preprint fuses the whole MoE inference layer into one kernel with load balancing on TPUs (arXiv 2611.17857; title only, not read for this note), and DeepSeek validated its fused EP scheme on Huawei Ascend NPUs as well as NVIDIA GPUs ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)).

```mermaid
xychart-beta
    title "Dispatch + combine round trip at 1 token/GPU, DeepSeek-V4.1-Flash, 8x B300 (µs)"
    x-axis ["NVLinkOneSided SENTINEL", "NVLinkOneSided FENCE", "DeepEP"]
    y-axis "microseconds" 0 --> 50
    bar [17.4, 27.6, 47.9]
```

Source: [NVLinkOneSided](https://arxiv.org/pdf/2611.13188).

## ***Trade-offs & Open Problems***
---
*Fusing the MoE layer trades flexibility and debuggability for speed: the kernel becomes model-, topology- and batch-size-specific, and its synchronization is easy to get wrong.*

- **No universal winner.** Crossovers by batch size (NVLinkOneSided vs Mega MoE at about 128 to 256 tokens per GPU), by EP size and by parallel layout mean engines ship several paths and pick at runtime. MoK's finding that naive NCCL wins nearly half its configurations is a warning against assuming fusion always helps ([MoK](https://arxiv.org/pdf/2609.36070)).
- **Topology lock-in.** Most fused designs assume one NVLink domain: NVLinkOneSided requires the EP group to fit in one, MoK targets NVL72 only, and Mega MoE's design goal is "overlapping NVLink communication and tensor core computation" ([NVLinkOneSided](https://arxiv.org/pdf/2611.13188); [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)). Cross-node EP remains bandwidth-bound by the $C/B$ arithmetic above.
- **Barriers and deadlock.** Persistent kernels that spin on flags from other GPUs need co-residency and correct memory ordering; device-wide or cross-rank barriers per call cost microseconds and couple every SM to the slowest rank ([GC-MoE](https://arxiv.org/pdf/2611.04222); [[Forward Progress and Inter-Block Synchronization]]).
- **Tuning burden.** Communication-SM counts (Comet's 18 to 46 blocks; ICPP '26's 10 to 20 consumer CTAs), wave or macrobatch sizes and ring capacities all move with shape and must be profiled offline ([Comet](https://arxiv.org/html/2502.19811v2); [Cui et al.](https://arxiv.org/pdf/2607.19539)).
- **Memory.** Worst-case preallocation is the norm because routing is dynamic: Hybrid-EP uses "the worst-case preallocation strategy", DeepEP V2's buffers grew relative to V1, and expert-major layouts can be several times larger than rank-major ones ([NVIDIA](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel); [DeepEP](https://github.com/deepseek-ai/DeepEP); [NVLinkOneSided](https://arxiv.org/pdf/2611.13188)).
- **Power.** DeepSeek notes that fused kernels push compute, memory and network to high load at once, so power throttling becomes a limiter, and asks for more power headroom ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1); [[GPU Power, Thermals and Power Smoothing]]).
- **Hardware asks.** DeepSeek also wants lower-latency cross-GPU signaling (so push-based dispatch becomes viable) and suggests replacing SwiGLU with an element-wise activation that "involves no exponential or division operations", a rare case of kernel cost shaping model architecture ([DeepSeek-V4 §3.1](https://arxiv.org/pdf/2606.19348v1)).
- **Determinism vs speed.** Atomic combines (MonoMoE) are fast but order-dependent; fixed-order reductions (MoK) cost buffers and scheduling ([[Deterministic and Batch-Invariant Kernels]]).
- **Portability.** Fused kernels are written per architecture: Mega MoE's public release targets SM100 (GC-MoE had to port it to SM90 for H20), MoK requires Blackwell, Primus MegaMoE requires gfx950. Compiler approaches (TileLink, Triton-distributed) aim to generate them instead of hand-writing them ([GC-MoE](https://arxiv.org/pdf/2611.04222); [TileLink](https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html)).

## ***Resources***
---
*Primary sources first: the DeepSeek-V4 report and DeepGEMM for the production megakernel, Comet for the overlap template, then the 2026 challengers.*

**Primary: kernels and reports**
- [DeepSeek-V4 report, §3.1](https://arxiv.org/pdf/2606.19348v1): DeepSeek-AI, PDF stamped Apr 26 2026. Waves, pull dispatch, the $C/B \le 2d$ condition, hardware asks.
- [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM): Mega MoE API (`fp8_fp4_mega_moe`), masked grouped GEMM, release notes.
- [DeepEP](https://github.com/deepseek-ai/DeepEP): dispatch/combine kernels, V2 on NCCL Gin.
- [vLLM fused_moe](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/layers/fused_moe/fused_moe.py) and its [API docs](https://docs.vllm.ai/en/latest/api/vllm/model_executor/layers/fused_moe/fused_moe/): the single-GPU Triton fused-experts kernel.
- [AMD Primus MegaMoE](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/mega-moe.html): fused EP for MI355X.

**Papers**
- [Comet](https://arxiv.org/abs/2502.19811) ([HTML](https://arxiv.org/html/2502.19811v2), [MLSys 2025](https://proceedings.mlsys.org/paper_files/paper/2025/hash/e27ea0cd50b798ff8942caf9203f0992-Abstract-Conference.html)): Zhang et al., ByteDance Seed and SJTU.
- [FlashMoE](https://arxiv.org/html/2506.04667v3): Aimuyo, Oh and Singh, Cornell; [NeurIPS 2025 poster](https://neurips.cc/virtual/2025/poster/119124).
- [Mixture-of-Kittens](https://arxiv.org/pdf/2609.36070): Sul et al., Cursor and Stanford, Sep 2026; [Cursor blog](https://cursor.com/blog/mixture-of-kittens).
- [MonoMoE](https://arxiv.org/pdf/2609.04244): Gong et al., Amazon AGI, Aug 2026.
- [GC-MoE](https://arxiv.org/pdf/2611.04222): Li, Liu and Lan, Nov 2026.
- [NVLinkOneSided](https://arxiv.org/pdf/2611.13188): Li, Zhang et al., NVIDIA, 2026.
- [Tile-level signaling for MoE](https://arxiv.org/pdf/2607.19539): Cui, Wingkvist and Ericsson, ICPP '26.
- [NCCL EP](https://arxiv.org/abs/2603.13606): NVIDIA, Mar 2026.
- [TileLink](https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html): ByteDance Seed, MLSys 2025.
- [GShard](https://arxiv.org/abs/2006.16668): Lepikhin et al., 2020.
- [Fuse-All MoE on TPUs](https://arxiv.org/pdf/2611.17857): Nov 2026 (listed, not yet read).

**Practitioner and vendor posts**
- [Perplexity: efficient and portable MoE communication](https://www.perplexity.ai/hub/blog/efficient-and-portable-mixture-of-experts-communication): pplx-kernels design, Apr 2025.
- [NVIDIA: Hybrid-EP](https://developer.nvidia.com/blog/optimizing-communication-for-mixture-of-experts-training-with-hybrid-expert-parallel): Feb 2026.
- [LMSYS: More Than DeepInfer](https://www.lmsys.org/blog/2026-10-24-dsv41-deepinfer): SGLang's DeepSeek-V4.1 kernel stack, Oct 2026.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Incremental Recoloring for Changing Scatter Patterns]] — Why a deterministic combine needs no recoloring: the top-k slot index is already the schedule.
- [[Grouped GEMM and Ragged Batches]] — The expert GEMMs these kernels feed: layouts, masked GEMMs, gather and scatter epilogues.
- [[Megakernels]] — The general idea of one persistent kernel per model or layer.
- [[GPU-Initiated Communication with NVSHMEM]] — The device-side puts, signals and IBGDA under DeepEP, pplx-kernels and Comet.
- [[Multi-GPU Communication - NVLink and NCCL]] — The links and collectives that set $B$.
- [[Distributed GPU Shuffles]] — Expert dispatch as a shuffle; FUSCO-style fused layout transforms.
- [[Green Contexts and SM Partitioning]] — GC-MoE's SM split.
- [[Warp Specialization]] — Producer, consumer and communication warp roles.
- [[Persistent Kernels and Stream-K]] — Persistent tile loops that fused MoE kernels build on.
- [[Kernel Fusion]] — Why removing HBM round trips pays.
- [[CUDA Graphs]] — Why device-side counts and fixed-size buffers matter.
- [[Programmatic Dependent Launch]] — Overlapping kernel boundaries when full fusion is not used.
- [[TMA and Asynchronous Copies]] — The copy engine Hybrid-EP and Hopper GEMMs use.
- [[CUDA Memory Model and Atomics]] — Fences, flags and system-scope ordering behind arrival signals.
- [[Forward Progress and Inter-Block Synchronization]] — When spinning on flags from other blocks is safe.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed-order combine reductions.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP8 dispatch, FP8xFP4 expert GEMMs, MXFP8 training.
- [[Top-k and Sampling Kernels]] — The router's top-k selection.
- [[Blackwell Architecture]] — NVLink 5, NVL72 and the B300 numbers in the worked example.
- [[GPU Power, Thermals and Power Smoothing]] — Why fused kernels hit power limits.
- [[ROCm and HIP]] — AMD's Primus MegaMoE.
- [[Mixture of Experts]] — The model architecture.
- [[Expert Parallelism and MoE Serving]] — EP layouts, load balancing and serving systems.
- [[LLM Serving]] — Where decode-time MoE kernels run.
- [[Compute-Communication Overlap for Tensor Parallelism]] — The dense-model sibling: the same tile-level overlap for tensor-parallel AllGather+GEMM and GEMM+ReduceScatter (FLUX, TileLink, async TP).
- [[Symmetric Memory Programming in PyTorch]] — PyTorch's `all_to_all_vdev_2d` dispatch and combine on NVSHMEM or rocSHMEM.
- [[NCCL Device API and GPU-Initiated Networking]] — GIN puts and signals under DeepEP V2 and NCCL EP dispatch and combine.
- [[Copy Engines and Zero-SM Collectives]] — Copy-engine AlltoAll and why it suits large, contiguous transfers better than token dispatch.
- [[MXFP8 and NVFP4 in MoE Grouped GEMMs]] — Dispatch precision, per-expert scale swizzle and fused quantization in the expert GEMMs.
