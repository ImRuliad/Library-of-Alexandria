---
aliases:
  - AllReduce RMSNorm Fusion
  - fuse_allreduce_rms
  - Lamport All-Reduce
  - trtllm_allreduce_fusion
tags:
  - gpu-programming
  - multi-gpu
  - tensor-parallelism
  - inference
  - all-reduce
  - kernel-fusion
  - rmsnorm
  - quantization
  - nvlink
  - symmetric-memory
status: complete
sources:
  - https://docs.vllm.ai/en/stable/design/fusions/
  - https://docs.vllm.ai/en/v0.22.0/api/vllm/compilation/passes/fusion/allreduce_rms_fusion/
  - https://docs.vllm.ai/en/latest/api/vllm/distributed/device_communicators/custom_all_reduce/
  - https://docs.flashinfer.ai/api/comm.html
  - https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html
  - https://docs.flashinfer.ai/generated/flashinfer.comm.AllReduceFusionPattern.html
  - https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog1_Pushing_Latency_Boundaries_Optimizing_DeepSeek-R1_Performance_on_NVIDIA_B200_GPUs.html
  - https://github.com/NVIDIA/TensorRT-LLM/pull/21283
  - https://github.com/NVIDIA/TensorRT-LLM/pull/9145
  - https://developer.nvidia.com/blog/3x-faster-allreduce-with-nvswitch-and-tensorrt-llm-multishot/
  - https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27
  - https://arxiv.org/pdf/2607.16100
  - https://arxiv.org/pdf/2607.08973
  - https://arxiv.org/pdf/2505.11329v4
  - https://mlsys.org/virtual/2026/oral/3744
  - https://docs.modular.com/api/mojo/comm/lamport/
  - https://docs.modular.com/api/kernels/comm/allreduce_lamport_rmsnorm/
  - https://riverclouds.net/p/2013178404/
  - https://docs.sglang.io/docs/advanced_features/server_arguments
  - https://rocm.docs.amd.com/en/latest/how-to/rocm-for-ai/inference-optimization/vllm-optimization.html
  - https://arxiv.org/abs/1909.08053
  - https://arxiv.org/abs/2407.21783
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://www.together.ai/blog/road-to-together-compiler
  - https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the All-Reduce Sits in a TP Layer|Where the All-Reduce Sits in a TP Layer]]
    - [[#Latency-Bound, Not Bandwidth-Bound|Latency-Bound, Not Bandwidth-Bound]]
    - [[#One-Shot, Two-Shot and Multimem|One-Shot, Two-Shot and Multimem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Unfused vs Fused|Unfused vs Fused]]
    - [[#The Lamport Flag Protocol|The Lamport Flag Protocol]]
    - [[#Why Three Buffers|Why Three Buffers]]
    - [[#A Fused Kernel in CUDA|A Fused Kernel in CUDA]]
    - [[#Two-Shot and Multimem Variants - Norm on a Slice|Two-Shot and Multimem Variants - Norm on a Slice]]
    - [[#Adding Quantization|Adding Quantization]]
    - [[#A Cost Model With Real Numbers|A Cost Model With Real Numbers]]
    - [[#TokenWeave - Overlapping Half the Batch|TokenWeave - Overlapping Half the Batch]]
    - [[#Removing the Remaining Barriers - SiFAR and LL Kernels|Removing the Remaining Barriers - SiFAR and LL Kernels]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*In tensor-parallel decode, every layer ends with a tiny all-reduce followed by a residual add, an RMSNorm and often a quantize. Each is a few microseconds; together, run as separate kernels, they are a large slice of every token's latency. Fusing them into one communication kernel is now the default in vLLM, SGLang and TensorRT-LLM on Hopper and Blackwell.*

- **What gets fused:** the TP all-reduce, the residual add, RMSNorm, and optionally an FP8 or NVFP4 quantize of the normalized output, into "a single FlashInfer / TRT-LLM communication kernel" ([vLLM fusion docs, v0.35.0](https://docs.vllm.ai/en/stable/design/fusions/)).
- **Why it pays:** decode all-reduces are kilobytes, so their cost is synchronization and kernel boundaries, not bytes. Removing two kernel boundaries and an HBM round trip per all-reduce, times two all-reduces per layer, times 80 layers, is a measurable share of a decode step. vLLM quotes "5-20% E2E speedup" and turns it on by default at optimization level O2 on Hopper/Blackwell with TP > 1.
- **The trick inside:** most of these kernels use a **Lamport** protocol: the receive buffer is pre-filled with negative zero (−0.0), each rank pushes its partial sums straight into every peer's buffer, and readers spin until no −0.0 is left. The data is its own "ready" flag, so there is no separate barrier, and three rotating buffers make it safe to clear one while the other two are in use ([Modular `comm/lamport`](https://docs.modular.com/api/mojo/comm/lamport/); [TRT-LLM PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283)).
- **Shapes:** one-shot (every rank sums all peers, then normalizes whole rows) for small batches; two-shot or [[In-Switch Reduction - NVLink SHARP and multimem PTX|multimem]] (each rank reduces and normalizes a slice of the tokens, then broadcasts) for larger ones. Only the small-`num_tokens` range is fused in vLLM.
- **Beyond fusion:** TokenWeave (MLSys 2026) overlaps one half of the batch's fused AllReduce + RMSNorm with the other half's compute, for up to 1.29x lower latency on 8 H100s ([TokenWeave](https://arxiv.org/pdf/2505.11329v4)); SiFAR (Jul 2026) removes the remaining barriers with speculation, up to 52% lower all-reduce latency on 8 H200s ([SiFAR](https://arxiv.org/pdf/2607.08973)).

## ***The Problem***

---

*Tensor parallelism splits every weight matrix across GPUs, so every layer must sum partial results across them twice. At decode, those sums are tiny and frequent, and the fixed costs around them (barriers, kernel launches, HBM round trips) dominate.*

[[Compute-Communication Overlap for Tensor Parallelism|Megatron-style tensor parallelism]] puts an all-reduce after the attention output projection and after the MLP down projection of every transformer layer ([Megatron-LM](https://arxiv.org/abs/1909.08053)). Llama-3-70B-class models have 80 layers with a model dimension of 8,192 ([Llama 3 paper](https://arxiv.org/abs/2407.21783)), so one decode step at TP=8 runs **160 all-reduces**. Each is small: one token's hidden state in BF16 is $8192 \times 2 = 16$ KiB.

In a standard engine, each of those 160 sites runs a chain of separate kernels:

| Step | Kernel | What it reads and writes in HBM |
|---|---|---|
| 1 | All-reduce (NCCL or custom) | Reads peers' partials, writes the reduced sum $S$ |
| 2 | Fused add + RMSNorm | Reads the sum and the residual, writes the new residual and the normed output |
| 3 | Quantize (FP8 or NVFP4) | Reads the normed output, writes the quantized activation for the next GEMM |

Three problems pile up:

- **Small collectives are latency-bound.** NCCL's general ring kernel took 11.0 µs for a small all-reduce on 4 GB200 GPUs, against a measured speed-of-light bound of 1.404 µs ([Shen et al., 2026](https://arxiv.org/pdf/2607.16100)). For 8 to 32 KB payloads, synchronization is 32 to 50% of a one-shot all-reduce and 49 to 62% of a two-shot one ([SiFAR](https://arxiv.org/pdf/2607.08973)).
- **Kernel boundaries cost microseconds each.** Even inside a [[CUDA Graphs|CUDA Graph]], a boundary costs about 1 µs on H100 (1,051 ns) and 0.9 µs on B200, plus prologue and tail bubbles ([Together AI, Nov 2026](https://www.together.ai/blog/road-to-together-compiler); [[Kernel Launch Internals and Launch Overhead]]). Hazy Research estimated about 5 µs of stall per boundary in a Llama-1B decode ([Hazy Research](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles)).
- **Every intermediate makes an HBM round trip.** The reduced sum is written only to be read back by the norm, and the normed output is written only to be read back by the quantizer. TensorRT-LLM calls fusion "necessary for min-latency scenario to reduce extra global memory write/read cost" ([TRT-LLM DeepSeek-R1 blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog1_Pushing_Latency_Boundaries_Optimizing_DeepSeek-R1_Performance_on_NVIDIA_B200_GPUs.html)).

[[Compute-Communication Overlap for Tensor Parallelism|GEMM-collective overlap]] does not help here: a decode GEMM has too few tiles to hide anything under. So inference stacks attack the collective and its neighbours instead.

## ***Foundations***

---

*Three ideas carry the topic: where the all-reduce sits relative to the residual stream, why small all-reduces are a synchronization problem, and the three algorithm shapes (one-shot, two-shot, multimem) that decide where the norm can run.*

### Where the All-Reduce Sits in a TP Layer

A pre-norm transformer block (Llama, Qwen, DeepSeek) does, for each sublayer:

$$h' = h + \text{AllReduce}\left(\sum_{\text{ranks}} \text{partial}_r\right), \qquad x_{\text{next}} = \text{RMSNorm}(h')\,\gamma$$

In words: each rank holds a partial output of the row-parallel GEMM; the all-reduce sums them; the sum is added to the residual stream $h$; and the next sublayer's input is the RMS-normalized residual, scaled by the learned weight $\gamma$. RMSNorm divides each row by $\sqrt{\overline{x^2} + \epsilon}$, so it needs the **whole row** (all 8,192 values of one token) before it can produce any output. That one fact decides how the fused kernel is laid out: a kernel can normalize a token only once it holds that token's full reduced row ([[Numerics of Normalization and Softmax Kernels]] covers the FP32 statistics and casting order).

### Latency-Bound, Not Bandwidth-Bound

A useful model for one all-reduce is a fixed cost per synchronization step plus bytes over bandwidth ([[Symmetric Memory Programming in PyTorch#A Cost Model With Real Numbers|symmetric memory cost model]]):

$$T \approx k\,\alpha + \frac{V}{B}$$

In words: $k$ barriers or flag exchanges, each costing $\alpha$, plus $V$ bytes per GPU through a link of bandwidth $B$. For a 16 KiB message on H100 NVLink ($B \approx 450$ GB/s each way), even a one-shot all-reduce that moves $7 \times 16$ KiB $= 114{,}688$ B spends only $114{,}688 / 450 \times 10^{9} \approx 0.25$ µs on the wire. With $\alpha \approx 1$ µs per barrier on current hardware ([Shen et al.](https://arxiv.org/pdf/2607.16100)), the barriers are 80 to 90% of the cost. That is why the winning designs remove barriers and kernel boundaries rather than bytes.

### One-Shot, Two-Shot and Multimem

All three work on **symmetric buffers**: every rank has the same-size buffer mapped into every peer's address space over NVLink (through CUDA IPC or the driver's VMM API; see [[Symmetric Memory Programming in PyTorch]] and [[NCCL Device API and GPU-Initiated Networking]]).

| Shape | Data movement | Who normalizes which rows | Best at |
|---|---|---|---|
| **One-shot** | Each rank gets all $N$ partials (pull, or Lamport push) and sums locally | Every rank normalizes every row (redundantly) | Smallest messages: one exchange, fewest syncs |
| **Two-shot** | Reduce-scatter (each rank sums $1/N$ of the tokens), then all-gather | Each rank normalizes only its $1/N$ of tokens, then broadcasts the result | Medium messages: $\tfrac{2(N-1)}{N}S$ traffic instead of $(N-1)S$ |
| **Multimem (NVLS)** | `multimem.ld_reduce` asks the NVSwitch to sum a slice; `multimem.st` broadcasts it | Same as two-shot: each rank owns a slice | Hopper+ behind NVSwitch; lowest traffic per GPU |

The key point for fusion: in two-shot and multimem layouts, split the message **by tokens**, not by hidden dimension, so each rank's slice holds complete rows and the norm can run locally between the two halves of the all-reduce. TokenWeave does exactly this ([TokenWeave](https://arxiv.org/pdf/2505.11329v4)).

## ***How We Got Here***

---

*Custom all-reduce kernels came first, because NCCL was slow for kilobyte messages. Fusion with the norm and quantize followed in TensorRT-LLM for DeepSeek-R1 latency work, then moved into FlashInfer so vLLM and SGLang could pattern-match it in. 2026 research is about deleting the last barriers.*

```mermaid
timeline
    title From custom all-reduce to fused, barrier-free kernels
    2019 : Megatron-LM tensor parallelism - two all-reduces per layer
    Before 2025 : TensorRT-LLM and vLLM custom one-shot / two-shot all-reduce over CUDA IPC
    Nov 2024 : TensorRT-LLM MultiShot - NVSwitch multicast all-reduce, up to 3x lower latency
    2025 : TensorRT-LLM fuses one-shot AR + Add RMSNorm + NVFP4 quant for DeepSeek-R1 on B200 : NCCL 2.27 symmetric kernels - up to 9x lower small-message latency
    2025-2026 : FlashInfer comm kernels, vLLM fuse_allreduce_rms on by default at O2 : TokenWeave (MLSys 2026 oral)
    Jul 2026 : SiFAR speculative all-reduce : Shen et al. near speed-of-light NCCL kernels
    Nov 2026 : vLLM v0.35 docs : TRT-LLM Lamport clear-size fix
```

| When | What changed | Source |
|---|---|---|
| 2019 | Megatron-LM splits attention and MLP across GPUs with one all-reduce after each in the forward pass | [Megatron-LM](https://arxiv.org/abs/1909.08053) |
| Before 2025 | Inference engines write their own CUDA-IPC all-reduce for small messages. vLLM's `CustomAllreduce` (default `max_size` 8 MiB, single node only) is still the fallback today | [vLLM API docs](https://docs.vllm.ai/en/latest/api/vllm/distributed/device_communicators/custom_all_reduce/) |
| Nov 1 2024 | TensorRT-LLM **MultiShot**: reduce-scatter then a multicast all-gather through NVSwitch, "2 communication steps regardless of GPU count" against ring's $2N-2$, "up to 3x" lower latency | [NVIDIA blog](https://developer.nvidia.com/blog/3x-faster-allreduce-with-nvswitch-and-tensorrt-llm-multishot/) |
| 2025 | TensorRT-LLM's DeepSeek-R1 B200 min-latency work fuses "oneshotAllReduce, Add_RMSNorm, and DynamicQuant (BF16->NVFP4) in a single kernel"; the AR + RMSNorm fusion alone took 164 to 168 tokens/s/user, and enabling PDL 168 to 173 | [TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog1_Pushing_Latency_Boundaries_Optimizing_DeepSeek-R1_Performance_on_NVIDIA_B200_GPUs.html) |
| Jul 14 2025 | NCCL 2.27 symmetric-memory kernels: "up to 9x reduction in latency for small message sizes" on NVL72, up to 2.5x on NVL8 | [NVIDIA blog](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27) |
| 2025 to 2026 | FlashInfer packages the TRT-LLM kernels (`trtllm_allreduce_fusion`, Lamport workspace helpers, MNNVL variants); vLLM's `fuse_allreduce_rms` compile pass and SGLang call them | [FlashInfer comm API](https://docs.flashinfer.ai/api/comm.html) |
| May 2025 to 2026 | TokenWeave: fused AllReduce + RMSNorm on multimem plus token-split overlap; MLSys 2026 oral | [arXiv](https://arxiv.org/pdf/2505.11329v4); [MLSys](https://mlsys.org/virtual/2026/oral/3744) |
| Jul 2026 | SiFAR (Georgia Tech and NVIDIA): speculative, dual-buffered, switch-reduced all-reduce; Shen et al. (NVIDIA, ETH Zurich and others): LL flag-in-data NCCL kernels within 7% of speed of light at 2 GPUs | [SiFAR](https://arxiv.org/pdf/2607.08973); [Shen et al.](https://arxiv.org/pdf/2607.16100) |

## ***How It Works***

---

*The fused kernel is a one-shot (or two-shot) all-reduce whose epilogue is the residual add, the RMSNorm and the quantizer. The interesting engineering is the synchronization: a sentinel value in the data replaces barriers, and three rotating buffers make the sentinel reset safe.*

### Unfused vs Fused

```mermaid
flowchart LR
    subgraph U["Unfused: 3 kernels, 3 HBM round trips"]
        direction LR
        G1["Row-parallel GEMM<br/>partial sums"] --> A1["All-reduce kernel<br/>(barrier, exchange, barrier)"]
        A1 -->|"write sum to HBM"| N1["Add + RMSNorm kernel"]
        N1 -->|"write normed to HBM"| Q1["Quantize kernel"]
        Q1 -->|"FP8 / NVFP4"| G2["Next GEMM"]
    end
    subgraph F["Fused: 1 kernel"]
        direction LR
        G3["Row-parallel GEMM<br/>partial sums"] --> K["Push partials to peers<br/>poll until no -0.0<br/>sum in FP32 registers<br/>+ residual, RMSNorm, quantize"]
        K -->|"residual_out, quant_out"| G4["Next GEMM"]
    end
```

The fused kernel's outputs are exactly what the next layer needs: the updated residual (kept for the next residual add) and the normalized, quantized activation (the next GEMM's input). FlashInfer's `trtllm_allreduce_fusion` makes this explicit with optional `allreduce_out`, `residual_out`, `norm_out`, `quant_out` and `scale_out` tensors, each `[token_num, hidden_dim]` (or scale-shaped), so a caller only materializes what it consumes ([FlashInfer API](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html)).

### The Lamport Flag Protocol

A normal one-shot all-reduce needs two barriers: a **top** barrier ("everyone's partials are written, you may read") and a **bottom** barrier ("everyone has finished reading, you may overwrite") ([SiFAR](https://arxiv.org/pdf/2607.08973)). The Lamport protocol removes both by making the data carry its own readiness:

1. **Pre-fill with a sentinel.** Every receive slot is initialized to IEEE-754 **negative zero**, −0.0. FlashInfer exposes `trtllm_lamport_initialize` (one buffer) and `trtllm_lamport_initialize_all` (three buffers) for this ([FlashInfer comm API](https://docs.flashinfer.ai/api/comm.html)).
2. **Scrub real data.** Before sending, the writer turns any real −0.0 in its partials into +0.0. Since $-0.0 = +0.0$ numerically, nothing changes in the sum, but now no real value ever has the sentinel's bit pattern ([Modular `comm/lamport`](https://docs.modular.com/api/mojo/comm/lamport/)).
3. **Push.** Each rank stores its partials, 16 bytes at a time, directly into its own slot in every peer's receive buffer. A 16-byte store is single-copy atomic, so it writes the data and removes the sentinel in one step: "no separate flag word and no hot-path atomic are required" (same docs).
4. **Poll.** Each reader does volatile 16-byte loads of each peer's slot and spins while any lane still reads −0.0. When every slot is clean, all $N$ partials are present.
5. **Clear.** Each call resets to −0.0 the sub-buffer that the previous call wrote, using a size the previous call left in the workspace ([TRT-LLM PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283)).

```mermaid
sequenceDiagram
    participant R0 as Rank 0 (buffer slot k)
    participant R1 as Rank 1 (buffer slot k)
    Note over R0,R1: Slot k pre-filled with -0.0 by an earlier call
    R0->>R1: 16 B stores of my partials into R1's slot k, row r
    R1->>R0: 16 B stores of my partials into R0's slot k, row r
    R0->>R0: spin on volatile loads until no lane is -0.0
    R1->>R1: spin on volatile loads until no lane is -0.0
    Note over R0: sum in FP32, + residual, RMSNorm, quantize
    Note over R1: same rows, same order, same result
    R0->>R0: reset slot k-1 to -0.0 (fused clear)
    R1->>R1: reset slot k-1 to -0.0
```

Costs and limits of the sentinel trick:

- **Push traffic.** Each rank writes $(N-1)$ copies of its partials, so Lamport's advantage narrows as messages grow; a Triton re-implementation on 4 GB200s found it beat a signal-pad barrier at every size, but by less at large sizes ([riverclouds, Jul 2026](https://riverclouds.net/p/2013178404/)). FlashInfer caps Lamport payloads at a `MAX_COMM_SIZE` byte limit ([FlashInfer comm API](https://docs.flashinfer.ai/api/comm.html)).
- **Dtype.** The sentinel is a bit pattern of the buffer's element type. FlashInfer tracks an "FP32 Lamport mode" that must match the input dtype ([FlashInfer API](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html)), and a shared workspace used by both BF16 and FP32 calls produced a real bug (below).
- **Spinning SMs.** Pollers occupy SMs while they wait; that is cheap at decode, where there is nothing else to run, and the reason TokenWeave-style overlap budgets only a few SMs for communication.

### Why Three Buffers

The reset in step 5 must never touch a slot that a peer might still be writing or a reader might still be reading. Three slots, rotated by call number ($\text{slot} = \text{call} \bmod 3$), are the smallest number that guarantees this. The reasoning:

- In call $i$, rank A reads only its own slot $i \bmod 3$.
- No peer can be further ahead than call $i+1$: to finish call $i$ it needs A's call-$i$ push, which has happened, but to finish call $i+1$ it needs A's call-$(i+1)$ push, which has not. So peers write into A's slot $i \bmod 3$ (slow peers) or $(i+1) \bmod 3$ (fast peers), never more.
- That leaves slot $(i+2) \bmod 3 = (i-1) \bmod 3$, which A finished reading in call $i-1$ and nobody writes in calls $i$ or $i+1$. A can reset it now.

Two slots would not work: the slot being reset would be the one a fast peer is already writing for call $i+1$. Modular's implementation uses the same "flag % 3" generation rotation and says it guards against the write-after-read hazard ([Modular `comm/lamport`](https://docs.modular.com/api/mojo/comm/lamport/)).

This is also why no bottom barrier is needed: the rotation does its job. The cost is memory, three slots of $N \times$ (max tokens $\times$ hidden $\times$ bytes) per rank, which is why the workspace is sized up front for a maximum token count and validated on each call (`token_num * hidden_dim` must fit in `max_token_num * hidden_dim`) ([FlashInfer comm API](https://docs.flashinfer.ai/api/comm.html)).

**A real failure mode (Nov 2026).** The clear size from step 5 was stored in elements of the previous call's dtype. A BF16 all-reduce followed by an FP32 all-reduce on the same workspace then cleared twice the bytes written, spilling into live data and hanging; the reverse cleared half, so stale FP32 data was read as "already arrived" and results were silently wrong. It hung GB300 TP4 serves; the fix stores the size in bytes, rounded up to whole 16-byte stores ([TRT-LLM PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283), merged Nov 3 2026). Flag-in-data protocols trade barriers for invariants like this one.

### A Fused Kernel in CUDA

A sketch of the one-shot Lamport AR + residual + RMSNorm kernel, one thread block per token row, one thread per 16-byte pack of 8 BF16 values. The helper names (`scrub_neg_zero`, `has_neg_zero`, `st_volatile_16B`, and so on) are illustrative, not a library API; the structure follows the descriptions in the Modular and riverclouds write-ups and TRT-LLM's blog.

```cuda
__global__ void ar_add_rmsnorm_lamport(
    bf16x8* const* bufs,      // bufs[r] = rank r's receive buffer, current slot
    const bf16x8* partial,    // this rank's GEMM output [tokens][H/8]
    bf16x8* residual,         // in: old residual, out: new residual
    const bf16x8* gamma, bf16x8* out,
    int rank, int nranks, int packs_per_row, size_t slot_packs, float eps)
{
  int row = blockIdx.x, p = threadIdx.x;
  size_t idx = (size_t)row * packs_per_row + p;

  bf16x8 v = scrub_neg_zero(partial[idx]);                // 1
  for (int r = 0; r < nranks; ++r)                        // 2
    st_volatile_16B(&bufs[r][rank * slot_packs + idx], v);

  float acc[8] = {0.f};
  for (int r = 0; r < nranks; ++r) {                      // 3
    bf16x8 x;
    do { x = ld_volatile_16B(&bufs[rank][r * slot_packs + idx]); }
    while (has_neg_zero(x));                              // 4
    add_fp32(acc, x);
  }
  add_fp32(acc, residual[idx]);                           // 5
  residual[idx] = to_bf16x8(acc);
  float ss = block_sum(sum_squares(acc));                 // 6
  float inv_rms = rsqrtf(ss / (8 * packs_per_row) + eps);
  out[idx] = to_bf16x8(mul(acc, inv_rms, gamma[p]));      // 7
}
```

Line by line:

1. Load this rank's partial sums for its 8 values and replace any −0.0 with +0.0, so real data can never look like "not arrived".
2. Push those 16 bytes into slot `rank` of **every** rank's receive buffer, own included. One store per peer, over NVLink for remote ranks.
3. Walk the $N$ incoming slots **in rank order**. Every rank sums in the same order, in FP32, so every rank ends up with bitwise the same reduced row; that is what keeps the replicated residual stream consistent across ranks, and it is batch-size independent ([[Tensor-Parallel-Invariant Collectives]]).
4. Spin until none of the 8 lanes is −0.0. `volatile` (or `ld.volatile`/`ld.relaxed.sys` in PTX) stops the compiler hoisting the load out of the loop; the riverclouds post calls this out as required in Triton too ([riverclouds](https://riverclouds.net/p/2013178404/)). Ordering rules are in [[CUDA Memory Model and Atomics]].
5. Add the residual in FP32 and write the new residual back, which the next layer's residual add will read.
6. RMSNorm's statistic needs the whole row, so the block reduces the per-thread sums of squares ([[Parallel Reduction and Scan]]).
7. Normalize, scale by $\gamma$, and write. A quantizing variant would compute a scale here and write FP8 or NVFP4 instead (next sections).

Not shown: the fused clear of the previous slot, the slot rotation, and [[Programmatic Dependent Launch]]. Production kernels launch with PDL so the kernel's prologue overlaps the previous GEMM's tail and the next GEMM's prologue overlaps this kernel; FlashInfer exposes `launch_with_pdl` and `trigger_completion_at_end` for this ([FlashInfer API](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html)), and Modular's version has PDL on by default so "a following GEMM can overlap" ([Modular](https://docs.modular.com/api/kernels/comm/allreduce_lamport_rmsnorm/)).

### Two-Shot and Multimem Variants - Norm on a Slice

At larger token counts one-shot's $(N-1)S$ push traffic and $N$-fold redundant normalization stop paying. The two-shot fused kernel splits by tokens:

1. **Reduce-scatter:** rank $j$ sums tokens $[jT/N, (j+1)T/N)$ from all peers (or asks the switch with `multimem.ld_reduce`).
2. **Epilogue on the slice:** residual add, RMSNorm and quantize for only those $T/N$ tokens, which cuts norm work by $N$ ([TokenWeave](https://arxiv.org/pdf/2505.11329v4)).
3. **All-gather:** push the finished slice to every peer (or one `multimem.st` broadcast through NVSwitch).

TokenWeave's version also computes the variance directly on the reduced values in registers, saving "one HBM read and one HBM write" against a separate RMSNorm, and runs on about 2 to 8 SMs ([TokenWeave](https://arxiv.org/pdf/2505.11329v4)). FlashInfer's `use_oneshot` argument picks one-shot or two-shot, with internal heuristics when left `None`; TensorRT-LLM's AutoDeploy falls back from one-shot to two-shot "when the sequence length is too short for one-shot" and raised its all-reduce workspace from 8 MB to 64 MB to fix hangs ([FlashInfer API](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html); [TRT-LLM PR 9145](https://github.com/NVIDIA/TensorRT-LLM/pull/9145)).

### Adding Quantization

With FP8 or FP4 GEMMs, the next GEMM wants a quantized input, so the quantizer is the last link of the chain. FlashInfer's `AllReduceFusionPattern` enum lists what is fused today (FlashInfer 0.7.7 docs, read Dec 2026; [FlashInfer](https://docs.flashinfer.ai/generated/flashinfer.comm.AllReduceFusionPattern.html)):

| Pattern family | Outputs | Notes |
|---|---|---|
| `kAllReduce` | Sum only | Plain all-reduce on the same workspace |
| `kARResidualRMSNorm` | Residual, normed | The core fusion |
| `kARResidualRMSNorm{FP8,DynamicFP8,MXFP8,FP4}Quant` | Residual, quantized (+ scales) | Static FP8, dynamic FP8, MXFP8, NVFP4 |
| `kARResidualRMSNormOut…Quant` | Residual, normed **and** quantized | When something else also needs the BF16 normed output |
| `kARResidualRMSNorm…PerTokenGroupFP8PackedQuant` | Per-token-group FP8 | `block_quant_group_size` values share one scale (DeepSeek-style block FP8) |
| `kMoEFinalizeARResidualRMSNorm…`, `kMoEReductionARResidualRMSNorm` | MoE output reduced and normed | Folds the expert-weighted combine of a TP MoE layer in too ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]) |

Two details matter for correctness:

- **Static vs dynamic scales.** Static FP8 multiplies by a precomputed scale; FlashInfer asks for `scale_factor` as a tensor "for cudaGraphs safety", so a graph replay reads the current value rather than a captured constant. Dynamic FP8 and NVFP4 compute the scale from the normalized row (per-row amax, or per-16-element block amax for NVFP4) inside the same kernel, which is natural because the row is already in registers ([[Low-Precision Formats - FP8, FP4 and MX]]; scale layouts in [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]]).
- **Scale-factor layout.** NVFP4 GEMMs on Blackwell want block scales in a swizzled layout, which is what `layout_code` selects ([FlashInfer API](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html)).

Gemma-style norms, $x(1 + w)$, are handled by a `weight_bias` of 1.0 added to $\gamma$ (same page); vLLM has a separate `fused_allreduce_gemma_rms_norm` layer for them.

vLLM's compile pass matches six graph patterns and rewrites each into one FlashInfer call: `AllReduceRMSNormPattern`, `AllReduceFusedAddRMSNormPattern`, and the static FP8 and NVFP4 variants of both ([vLLM v0.22 API](https://docs.vllm.ai/en/v0.22.0/api/vllm/compilation/passes/fusion/allreduce_rms_fusion/)). Hardware support per the v0.35 docs: SM90 gets BF16/FP16 and static FP8; SM100 adds NVFP4; SM89, SM80 and ROCm get nothing ([vLLM fusion docs](https://docs.vllm.ai/en/stable/design/fusions/)).

### A Cost Model With Real Numbers

Take Llama-3.3-70B (80 layers, hidden 8,192) at TP=8 on H100 SXM, FP8 weights and activations, decode batch 32. The message per all-reduce is

$$S = 32 \times 8192 \times 2\ \text{B} = 524{,}288\ \text{B} = 512\ \text{KiB}$$

**HBM traffic saved per site.** Unfused, beyond what the fused kernel also does, the chain writes the sum ($S$) and reads it back ($S$), writes the normed output ($S$) and reads it back ($S$): about $4S = 2$ MiB. At 3.35 TB/s ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)):

$$\frac{2{,}097{,}152\ \text{B}}{3.35 \times 10^{12}\ \text{B/s}} \approx 0.63\ \mu\text{s}$$

**Boundaries saved per site.** Three kernels become one: two boundaries at about 1.05 µs each inside a CUDA Graph on H100 ([Together AI](https://www.together.ai/blog/road-to-together-compiler)), so about 2.1 µs, ignoring prologue and tail bubbles.

**Per decode step.** $(0.63 + 2.1)\ \mu\text{s} \times 160 \approx 0.44$ ms.

**Against what?** Each GPU streams its share of the weights every step: $70 \times 10^9 \times 1\ \text{B} / 8 = 8.75$ GB, which takes $8.75 \times 10^9 / 3.35 \times 10^{12} \approx 2.6$ ms. So fusion saves on the order of 0.44 ms against a step of roughly 3 ms or more, about 10 to 15%, inside vLLM's quoted 5 to 20% band ([vLLM](https://docs.vllm.ai/en/stable/design/fusions/)). This is a model, not a benchmark: it ignores attention, KV-cache reads and the all-reduce itself.

**Which shape for the all-reduce itself.** With $\alpha = 1$ µs and $B = 450$ GB/s, using the traffic per algorithm from [[Symmetric Memory Programming in PyTorch]]:

| Batch (tokens) | $S$ | One-shot ($k=1$ with Lamport, $V = 7S$) | Two-shot ($k=2$, $V = 1.75S$) |
|---|---|---|---|
| 1 | 16 KiB | 1 + 0.25 = **~1.3 µs** | 2 + 0.06 = ~2.1 µs |
| 32 | 512 KiB | 1 + 8.2 = ~9.2 µs | 2 + 2.0 = **~4.0 µs** |

Reading it: below a few hundred KiB, one-shot wins because it has the fewest syncs; above that, its $7S$ push traffic loses to two-shot. That crossover is why engines switch shapes by message size, and why the whole fusion is applied only at small `num_tokens` (vLLM's size cap is configurable via `fi_allreduce_fusion_max_size_mb`, with 64 MB quoted for TP=2 on SM90/SM100) ([vLLM](https://docs.vllm.ai/en/stable/design/fusions/)).

### TokenWeave - Overlapping Half the Batch

Fusion shortens the all-reduce chain; it does not overlap it with anything. TokenWeave (Gond, Kwatra and Ramjee, Microsoft Research India; MLSys 2026 oral) does both ([arXiv](https://arxiv.org/pdf/2505.11329v4); [MLSys](https://mlsys.org/virtual/2026/oral/3744)):

- **Token split.** The batch is split into two roughly equal halves that are pipelined: one half's fused AllReduce + RMSNorm runs while the other half computes.
- **Wave-aware split.** The halves are sized so they don't add GPU waves. Their example: a 300-CTA GEMM on 132 SMs takes 3 waves; an even 150/150 split takes 4 (two of 2 waves each), but 132/168 keeps it at 3.
- **Fused kernel on multimem.** Reduce-scatter by `multimem.ld_reduce`, residual add and RMSNorm on each rank's $1/N$ of the tokens, `multimem.st` broadcast. It uses about 2 to 8 SMs, against 16 to 20 for communication in NanoFlow.
- **Results on 8 H100s.** Up to 1.29x lower latency and 1.26x higher throughput on dense models (Llama-3.3-70B, Qwen2.5-72B), with smaller gains and some overhead at 1K and 2K tokens on Mixtral-8x22B. Splitting alone, without the fused kernel, gave no gain; the fused kernel alone gave up to 1.09x.

### Removing the Remaining Barriers - SiFAR and LL Kernels

After fusion, the all-reduce's own synchronization is what is left. Two July 2026 papers attack it:

- **SiFAR** (Georgia Tech and NVIDIA) combines a switch-reduced pull (`multimem.ld_reduce` over the full payload), **dual buffering** that removes the bottom barrier but needs co-design with the engine's memory manager, and **speculative reduction**: start without the top barrier, reduce a validation flag along with the data, and retry if a peer wasn't ready. On 8 H200s at 8 KB payloads it cut latency from 3.36 to 2.36 µs at TP=2, 4.38 to 2.39 µs at TP=4 and 5.11 to 2.44 µs at TP=8, and was 34 to 43% faster than the Lamport kernel at TP=8. Mis-speculation averaged 32.2% (Llama-3.1-8B, TP=8) but cost only about 1.6% of the gain ([SiFAR](https://arxiv.org/pdf/2607.08973)).
- **Shen et al.** (NVIDIA and ETH Zurich, among others) built NCCL device-API kernels around **LL flag-in-data**: an 8-byte flag packed with 8 bytes of data in one 16-byte store, plus double buffering with bidirectional exchange so "each receive acts as implicit permission for the next send". Small-message latency on 4 GB200s fell from 11.0 µs (NCCL ring) to 2.37 µs, against a speed-of-light bound of 1.404 µs; inter-token latency in vLLM dropped 7 to 13% on 4 GPUs ([Shen et al.](https://arxiv.org/pdf/2607.16100)). They also describe sentinel synchronization with a pre-filled value (such as −NaN), the same family as Lamport.

```mermaid
xychart-beta
    title "8 KB all-reduce latency on H200 (us): best baseline vs SiFAR"
    x-axis ["TP=2", "TP=4", "TP=8"]
    y-axis "Latency (us)" 0 --> 6
    bar [3.36, 4.38, 5.11]
    bar [2.36, 2.39, 2.44]
```

*First bar: best of one-shot/two-shot baseline; second bar: SiFAR ([SiFAR](https://arxiv.org/pdf/2607.08973)).* Neither paper fuses the norm; SiFAR's own fusion study was with the preceding GEMM and found it helps only at large batches.

## ***Where It Is Now***

---

*As of December 2026, fused AR + residual + RMSNorm (+ quant) is on by default in the main open-source engines on Hopper and Blackwell, FlashInfer is the shared kernel source, AMD has its own path in SGLang, and research has moved on to barrier-free and speculative all-reduce.*

- **vLLM** (v0.35.0 docs, Nov 18 2026): `fuse_allreduce_rms` on at O2 for Hopper/Blackwell with TP > 1, only in the lower compiled `num_tokens` range, through FlashInfer; known issue: "TP+DP and TP+PP combinations are currently broken" ([vLLM fusion docs](https://docs.vllm.ai/en/stable/design/fusions/)).
- **FlashInfer** (0.7.7 docs): 15 fusion patterns including MXFP8, per-token-group FP8 and MoE-finalize variants; a unified `allreduce_fusion` API with `create_allreduce_fusion_workspace(backend, ...)`; multi-node NVLink (MNNVL) fused kernels such as `trtllm_mnnvl_fused_allreduce_add_rmsnorm_quant`; a CuTe-DSL "Cake" backend for SM100/SM103 MoE all-reduce fusion at hidden size 7168 and TP 2, 4 or 8; and PCIe IPC workspaces for GPUs without NVLink ([FlashInfer comm API](https://docs.flashinfer.ai/api/comm.html)).
- **SGLang**: `--flashinfer-allreduce-fusion-backend` with `auto`, `trtllm`, `mnnvl` or `cutedsl` ("Requires SM90 or SM10X NVIDIA GPUs"), and on AMD `--enable-aiter-allreduce-fusion` to "Fuse the tensor-parallel all-reduce with the residual add and RMSNorm on ROCm, through aiter or custom all-reduce v2" ([SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments)).
- **TensorRT-LLM**: all-reduce strategies AUTO, ONESHOT, TWOSHOT, MIN_LATENCY and NCCL, with fused residual-RMSNorm patterns in AutoDeploy ([PR 9145](https://github.com/NVIDIA/TensorRT-LLM/pull/9145)); the Lamport workspace clear-size fix landed Nov 3 2026 ([PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283)).
- **Modular MAX**: `lamport_allreduce_rmsnorm` in Mojo, described as grafting the "barrier-free Lamport comm protocol" onto a row-blocked RMSNorm epilogue, PDL on by default ([Modular docs](https://docs.modular.com/api/kernels/comm/allreduce_lamport_rmsnorm/)).
- **AMD in vLLM**: no AR + RMSNorm fusion on ROCm in vLLM; instead Quick Reduce, a quantized all-reduce (INT8, INT6, INT4 with group size 32) on MI300-class GPUs, off by default and with an accuracy caveat ([ROCm vLLM optimization docs](https://rocm.docs.amd.com/en/latest/how-to/rocm-for-ai/inference-optimization/vllm-optimization.html)).
- **NCCL** keeps closing the gap from the library side: symmetric-memory kernels since 2.27, and the July 2026 low-latency kernels added experimentally ([NCCL 2.27 blog](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27); [Shen et al.](https://arxiv.org/pdf/2607.16100)). A faster NCCL shrinks the all-reduce, but not the kernel boundaries and HBM round trips around it, so fusion still pays.

## ***Trade-offs & Open Problems***

---

*Fusion wins at small batches and loses its edge as messages grow; its costs are workspace memory, SMs spent spinning, brittle invariants in flag protocols, and a narrow hardware matrix.*

| Choice | Gain | Cost |
|---|---|---|
| Lamport push vs barrier pull | No top or bottom barrier | $(N-1)S$ push traffic; 3 workspace slots; sentinel and clear-size invariants |
| One-shot vs two-shot | One exchange, whole rows local | Redundant norm on every rank; traffic grows with $N$ |
| Two-shot / multimem by tokens | Norm work cut by $N$; low traffic | Extra sync; multimem needs NVSwitch (Hopper+) |
| Fusing quantize | Next GEMM reads FP8/FP4 directly | One kernel per (pattern, dtype, layout) combination; static scales must stay graph-safe |
| TokenWeave split | Overlaps comm with compute | Extra scheduling; split must respect wave counts; small or MoE batches can lose |
| Speculative (SiFAR) | Removes the top barrier | Retries; dual buffering needs engine co-design |

Open problems:

- **Hardware coverage.** vLLM's fusion is SM90 and SM100 only; SM89, SM80 and ROCm get nothing in vLLM ([vLLM](https://docs.vllm.ai/en/stable/design/fusions/)), and AMD's path lives in SGLang and aiter.
- **Composition with other parallelism.** TP+DP and TP+PP are broken in vLLM's pass as of v0.35. Multi-node TP needs MNNVL variants, which exist only on Blackwell-class NVLink domains ([[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]]).
- **Determinism.** One-shot sums in a fixed rank order on every rank, which is reproducible; the order inside an NVSwitch `multimem.ld_reduce` is a hardware detail ([[In-Switch Reduction - NVLink SHARP and multimem PTX]], [[Deterministic and Batch-Invariant Kernels]]). Switching shape by message size changes the order with batch size.
- **Workspace hazards.** Shared Lamport workspaces across dtypes and call sites need byte-exact bookkeeping; the Nov 2026 TRT-LLM bug shows a wrong clear can hang or silently corrupt ([PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283)).
- **Where the boundary goes next.** [[Megakernels]] remove kernel boundaries entirely, and SiFAR is integrated into one ([SiFAR](https://arxiv.org/pdf/2607.08973)); the fused AR kernel may end up as one opcode inside a persistent kernel rather than a separate launch.
- **Lossy communication.** Quantized all-reduce (Quick Reduce, FlashInfer's `quantized_all_reduce`) cuts bytes rather than syncs, and only pays at larger messages; accuracy has to be validated per model.

## ***Resources***

---

*Start with vLLM's fusion page and FlashInfer's API for what ships, the Modular and riverclouds pages for how Lamport works, and SiFAR and Shen et al. for where it is going.*

**Docs and code**
- vLLM, [Fusion torch.compile passes](https://docs.vllm.ai/en/stable/design/fusions/) (v0.35.0, Nov 2026): `fuse_allreduce_rms` scope, hardware, defaults, known issues.
- vLLM, [allreduce_rms_fusion API](https://docs.vllm.ai/en/v0.22.0/api/vllm/compilation/passes/fusion/allreduce_rms_fusion/) and [CustomAllreduce API](https://docs.vllm.ai/en/latest/api/vllm/distributed/device_communicators/custom_all_reduce/).
- FlashInfer, [comm API](https://docs.flashinfer.ai/api/comm.html), [trtllm_allreduce_fusion](https://docs.flashinfer.ai/generated/flashinfer.comm.trtllm_allreduce_fusion.html), [AllReduceFusionPattern](https://docs.flashinfer.ai/generated/flashinfer.comm.AllReduceFusionPattern.html).
- Modular, [comm/lamport](https://docs.modular.com/api/mojo/comm/lamport/) and [allreduce_lamport_rmsnorm](https://docs.modular.com/api/kernels/comm/allreduce_lamport_rmsnorm/): the clearest public description of the −0.0 sentinel and 3-way rotation.
- SGLang, [server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments); AMD, [vLLM on ROCm optimization](https://rocm.docs.amd.com/en/latest/how-to/rocm-for-ai/inference-optimization/vllm-optimization.html).
- TensorRT-LLM, [PR 21283](https://github.com/NVIDIA/TensorRT-LLM/pull/21283) (Lamport clear size) and [PR 9145](https://github.com/NVIDIA/TensorRT-LLM/pull/9145) (strategies, workspace size).

**Blogs**
- NVIDIA, [3x Faster AllReduce with NVSwitch and TensorRT-LLM MultiShot](https://developer.nvidia.com/blog/3x-faster-allreduce-with-nvswitch-and-tensorrt-llm-multishot/) (Nov 2024).
- TensorRT-LLM, [Pushing Latency Boundaries: DeepSeek-R1 on B200](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog1_Pushing_Latency_Boundaries_Optimizing_DeepSeek-R1_Performance_on_NVIDIA_B200_GPUs.html): the fused AR + Add_RMSNorm + NVFP4 kernel in context.
- NVIDIA, [Enabling Fast Inference and Resilient Training with NCCL 2.27](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27) (Jul 2025).
- Jiangyun Zhu, [AllReduce + RMSNorm in Triton with symmetric memory](https://riverclouds.net/p/2013178404/) (Chinese, Jul 2026): barrier vs Lamport versions with code and GB200 timings.

**Papers**
- Gond, Kwatra, Ramjee, [TokenWeave](https://arxiv.org/pdf/2505.11329v4), MLSys 2026 ([oral](https://mlsys.org/virtual/2026/oral/3744)).
- Taneja et al., [SiFAR: Synchronization-Free All-Reduce for Low-Latency LLM Inference](https://arxiv.org/pdf/2607.08973) (Jul 2026).
- Shen et al., [Every Microsecond Matters: Near Speed-of-Light Latency in GPU Collectives](https://arxiv.org/pdf/2607.16100) (Jul 2026).
- Shoeybi et al., [Megatron-LM](https://arxiv.org/abs/1909.08053) (2019): where the two all-reduces per layer come from.

## ***Related Notes***

---

*The overlap and symmetric-memory notes are the neighbours; the norm-numerics, launch-overhead and low-precision notes explain the pieces this kernel fuses.*

- [[Compute-Communication Overlap for Tensor Parallelism]] — The training-side answer (overlap the collective with the GEMM) and why it doesn't work at decode.
- [[Symmetric Memory Programming in PyTorch]] — One-shot, two-shot and multimem all-reduce on symmetric buffers, and their cost model.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch multicast and NCCL's algorithms and protocols.
- [[NCCL Device API and GPU-Initiated Networking]] — The device API the 2026 low-latency NCCL kernels are built on.
- [[In-Switch Reduction - NVLink SHARP and multimem PTX]] — `multimem.ld_reduce` and `multimem.st`, used by two-shot fused kernels and TokenWeave (planned).
- [[Tensor-Parallel-Invariant Collectives]] — Fixed-order reductions and why rank order matters for reproducibility.
- [[Deterministic Compute-Communication Overlap]] — Overlap with a fixed reduction order (planned).
- [[Numerics of Normalization and Softmax Kernels]] — FP32 statistics and casting order inside the fused RMSNorm.
- [[Kernel Fusion]] — The general case: fusing producers and consumers to skip HBM round trips.
- [[Kernel Launch Internals and Launch Overhead]] — What each removed kernel boundary costs.
- [[Programmatic Dependent Launch]] — Overlapping the fused kernel's edges with the neighbouring GEMMs.
- [[CUDA Graphs]] — Why scales are passed as tensors and workspaces are fixed-size.
- [[CUDA Memory Model and Atomics]] — Volatile loads, 16-byte atomic stores and release/acquire behind flag protocols.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The formats the fused quantizer writes.
- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — Block scales and swizzled layouts for the quantize epilogue (planned).
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — MoE combine, which the MoE-finalize fusion patterns fold in.
- [[Megakernels]] — Removing kernel boundaries altogether.
- [[Copy Engines and Zero-SM Collectives]] — The opposite trade: communication without SMs.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Multi-node NVLink domains behind the MNNVL variants.
- [[Prefill-Decode Multiplexing on One GPU]] — The decode regime these kernels are tuned for.
- [[LLM Serving]] — Tensor-parallel inference engines that use these kernels.
- [[Collective Communication]] — The distributed-systems view of all-reduce algorithms.
- [[Low-Precision Quantization Kernels - NVFP4 and MXFP8]] — The quantize step on its own: scale rules, swizzled scale layout and cost per GEMM.
