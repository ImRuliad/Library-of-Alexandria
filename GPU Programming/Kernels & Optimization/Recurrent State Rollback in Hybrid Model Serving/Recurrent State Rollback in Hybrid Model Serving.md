---
tags:
  - gpu-programming
  - kernels-and-optimization
  - llm-inference
  - speculative-decoding
  - state-space-models
  - hybrid-models
  - memory-bandwidth
status: complete
sources:
  - https://tridao.me/blog/2026/replayssm/
  - https://arxiv.org/pdf/2610.13778
  - https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/
  - https://github.com/Johnny-Liou/ReplaySSM.git
  - https://github.com/vllm-project/vllm/pull/48018
  - https://github.com/vllm-project/vllm/pull/51855
  - https://docs.vllm.ai/en/latest/api/vllm/v1/worker/mamba_utils/
  - https://docs.vllm.ai/en/latest/api/vllm/v1/worker/replayssm_utils/
  - https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization
  - https://www.lmsys.org/blog/2026-07-27-kimi-k3-day0-support
  - https://pytorch.org/blog/hybrid-models-meet-sglang-more-than-full-attention/
  - https://github.com/NVIDIA/TensorRT-LLM/pull/14203
  - https://arxiv.org/pdf/2408.15237
  - https://proceedings.mlr.press/v262/wu24a.html
  - https://arxiv.org/pdf/2505.14969
  - https://arxiv.org/pdf/2609.23900
  - https://arxiv.org/abs/2412.06464
  - https://glennklockwood.com/garden/processors/b300
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Two States a Recurrent Layer Keeps|The Two States a Recurrent Layer Keeps]]
    - [[#Why the State Cannot Be Undone|Why the State Cannot Be Undone]]
    - [[#Counting the Bytes|Counting the Bytes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Strategy 1 - One Snapshot per Draft Position|Strategy 1 - One Snapshot per Draft Position]]
    - [[#Strategy 2 - Keep the Old State and Recompute|Strategy 2 - Keep the Old State and Recompute]]
    - [[#Strategy 3 - Cache Inputs and Replay (ReplaySSM)|Strategy 3 - Cache Inputs and Replay (ReplaySSM)]]
    - [[#Commit Kernels and CUDA Graphs|Commit Kernels and CUDA Graphs]]
    - [[#Draft Trees - One State per Path|Draft Trees - One State per Path]]
    - [[#Interaction with Prefix Caching|Interaction with Prefix Caching]]
    - [[#The Strategies Side by Side|The Strategies Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Speculative decoding guesses several tokens and then throws away the wrong ones. Attention layers throw a guess away by moving a pointer; recurrent layers (Mamba-2, Gated DeltaNet, KDA) cannot, because their state has already absorbed the guess. How a serving engine undoes that state decides whether speculation speeds a hybrid model up or slows it down.*

- **The problem in one line.** A recurrent layer's state is a lossy running summary. Once a rejected draft token is folded in, there is no way to subtract it back out ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)).
- **Three ways to undo it.**
  1. **Snapshot** the state after every draft position and keep the one that matches the accepted prefix (vLLM's and SGLang's original path). Exact and simple, but a window of $T$ drafts writes $T$ full states per step.
  2. **Keep the old state and recompute** the accepted part on the next step (Mamba in the Llama, Snakes and Ladders, STree). Writes less, but re-runs the recurrence.
  3. **Cache the small per-step inputs** in a ring buffer and rebuild outputs and states from a checkpoint (ReplaySSM, 2026). Rollback becomes a pointer move, and the full state is written only when the buffer fills.
- **Why it matters.** Recurrent decode is memory-bound at about 1 FLOP per byte, so state bytes are time. On Qwen3.5-122B at $T=6$ the snapshot kernel cost 4.85x a standard decode step; ReplaySSM cost 1.27x to 1.72x ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)).
- **Trees are harder.** A draft tree needs one state per root-to-leaf path. STree folds the tree into the scan with a mask; LumoTree runs one program per path and keeps that path's state tile on chip.
- **Where it is (Dec 2026).** Input caching and replay is shipping or in review in vLLM, SGLang, TensorRT-LLM and FlashInfer for Mamba-2, Gated DeltaNet and Kimi's KDA layers. Snapshotting is still the default fallback.

## ***The Problem***
---
*Speculation trades spare compute for fewer memory-bound steps. Hybrid models break that trade, because the extra state traffic that speculation adds to recurrent layers can cost more than the steps it saves.*

[[Speculative Decoding]] works because decode is memory-bound: checking $T$ guessed tokens in one pass costs about as much as generating one token, so every accepted guess is nearly free. Afterwards the engine keeps the accepted prefix and discards the rest (see [[Speculative Decoding Kernels and Verification]]).

For attention layers, discarding is trivial. The [[KV Cache]] stores one K and one V per token, so rejected tokens are erased by moving the sequence length back; [[PagedAttention]] never even frees the pages.

Hybrid models (see [[Hybrid Attention]]) replace most attention layers with recurrent ones: Mamba-2 in NVIDIA's Nemotron-3 family, Gated DeltaNet in Qwen3.5, KDA in Kimi K3. Each recurrent layer keeps a fixed-size matrix state per head and *overwrites* it every token. During verification the state absorbs all $T$ draft tokens, and if only some are accepted, the state is now wrong and the correct one is gone.

The obvious fixes all cost bandwidth, and bandwidth is the one thing decode does not have to spare:

- A recurrent decode step already loads the state, updates it and stores it back at about **1 FLOP per byte**, against about 300 for a large matmul on an H100 ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)).
- For Nemotron-3-Super-120B-A12B in NVFP4 at batch 256 on one B300, the SSM kernels stay the largest part of decode latency up to 100K tokens of context ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)).
- With per-draft snapshots, vLLM's speculative path at serving batch sizes ran *slower* than plain decoding on these models, which is why the ReplaySSM authors say speculation "barely helps SSMs at serving batch sizes" ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)).

So the question this note answers is a kernel and memory-layout question: how to give a recurrent layer the cheap rollback that attention gets for free.

## ***Foundations***
---
*A recurrent layer keeps two small pieces of history per request: a short convolution window and a large matrix state. The first is easy to roll back; the second is where all the cost is.*

### The Two States a Recurrent Layer Keeps

Mamba-2, Gated DeltaNet (GDN) and KDA layers each keep, per request:

| State | Shape (per head) | Typical size | What it holds | Rollback |
|---|---|---|---|---|
| **Conv state** | last $w-1$ inputs of a short causal 1D convolution (width $w$ is usually 4) | a few KB per layer | the raw recent inputs | Easy: keep a few extra columns and shift the window back |
| **Recurrent ("temporal" or SSM) state** | $d_v \times d_k$ matrix, FP32 in current engines | 32 to 64 KiB per head | a decayed sum of every past token | Hard: not invertible |

The conv state is just a sliding window of inputs, so it rolls back by moving the window. vLLM's fused copy kernel does exactly that: "conv state shifts its window by `token_bias` tokens", where the bias is the number of accepted tokens minus one ([vLLM `mamba_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/mamba_utils/)). The rest of this note is about the matrix state.

### Why the State Cannot Be Undone

For one Mamba-2 head, each token $t$ brings a value vector $v_t$, a key $k_t$ (Mamba calls it $B_t$), a query $q_t$ ($C_t$) and a scalar decay $a_t = e^{\Delta_t A} \in (0,1)$. The state and output are:

$$S_t = a_t\,S_{t-1} + v_t k_t^{\top}, \qquad y_t = S_t\,q_t$$

In plain words: shrink the old memory a little, then add this token's value at this token's key, and read the memory out along the query.

Gated DeltaNet adds a correction that first erases what the state already stores at key $k_t$ ([Yang et al., Gated Delta Networks](https://arxiv.org/abs/2412.06464)). Written in the same shape, with gate $\alpha_t$ and write strength $\beta_t$:

$$S_t = \alpha_t S_{t-1} + u_t k_t^{\top}, \qquad u_t = \beta_t\left(v_t - \alpha_t S_{t-1} k_t\right)$$

Two facts make rollback hard:

1. **It is lossy.** $S_t$ has $d_v d_k$ numbers no matter how many tokens went in. Ten thousand tokens are summarized in the same 32 KiB, so the individual contributions cannot be pulled back out.
2. **It is not practically invertible.** In principle you could undo a Mamba-2 step as $S_{t-1} = (S_t - v_t k_t^\top)/a_t$, but $a_t$ can be tiny, so dividing by it amplifies rounding error without bound, and GDN's $u_t$ depends on the very state you are trying to recover ([[Prefix Caching for Hybrid Models]] covers the same point for prefix reuse).

The key observation behind the modern fix is the other direction: **the state is a pure function of a checkpoint plus the inputs since.** Unrolling the Mamba-2 recurrence from a checkpoint $S_0$ over $h$ buffered steps:

$$S_h = \bar a_h\, S_0 + \sum_{j=1}^{h} \Big(\prod_{i=j+1}^{h} a_i\Big)\, v_j k_j^{\top}, \qquad \bar a_h = \prod_{i=1}^{h} a_i$$

and the output can be computed without ever forming $S_h$:

$$y_t = \bar a_t\,(S_0 q_t) + \sum_{j \le t} s_{j,t}\; v_j\,(k_j^{\top} q_t), \qquad s_{j,t} = \prod_{i=j+1}^{t} a_i$$

This is the form ReplaySSM uses ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)). Each $v_j$ and $k_j$ is a vector, so keeping them costs $d_v + d_k$ numbers per step instead of $d_v d_k$. With $d_v = 64$ and $d_k = 128$ that is 192 numbers instead of 8,192.

### Counting the Bytes

Per head, per decode step, ReplaySSM's post gives these traffic models (FP32 state, BF16 inputs, $d = d_v$, $n = d_k$, $h$ buffered steps) ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/)):

$$\text{standard} \approx 8dn + 2(d+2n+1) \qquad \text{replay} \approx 4dn + 2h(d+n+1) + 2(d+2n+1) + 2(d+n+1)$$

The $8dn$ term is reading *and* writing the FP32 state; the $4dn$ term is reading it only. The paper sets each buffered record at $r = 2d_v + 2d_k + 4$ bytes ([ReplaySSM paper](https://arxiv.org/pdf/2610.13778)).

**Worked example (one head, $d_v = 64$, $d_k = 128$, the shapes the paper gives for Nemotron-3-Super):**

| Per head, per step | Bytes | Meaning |
|---|---|---|
| State size, FP32 | $4 \times 64 \times 128 = 32{,}768$ (32 KiB) | One copy of the state |
| Standard decode (read + write) | about 64 KiB | $8dn$ |
| Snapshots, window $T = 4$ (1 read + 4 writes) | about 160 KiB | The state written once per draft position |
| One buffered record | $2(64) + 2(128) + 4 = 388$ | $v$, $k$ in BF16, decay in FP32 |
| Full ring of $L = 16$ records | about 6.2 KB | About 19% of one state |
| ReplaySSM, non-flush step | about 32 KiB + 6.2 KB | Read the checkpoint and the ring; write nothing big |

Scaling up with the paper's own per-layer figures: at batch 256 a non-flush step reads about **1.1 GB per layer** and a flush step (read plus write) about **2.1 GB per layer** ([ReplaySSM paper](https://arxiv.org/pdf/2610.13778)). That is about 4 MiB of state per request per layer. *My arithmetic from those figures*: snapshotting with $T = 4$ moves roughly $1.1 + 4 \times 1.1 \approx 5.4$ GB per layer per step; at the B300's 8 TB/s ([Lockwood, B300](https://glennklockwood.com/garden/processors/b300)) that is about 0.67 ms per recurrent layer, against about 0.14 ms for a non-flush replay step. Multiply by dozens of recurrent layers and the snapshot path can cost more than the decode steps speculation saves, which is what vLLM's baseline measurements showed.

## ***How We Got Here***
---
*Pure-SSM speculation papers in 2024 found the rollback problem and solved it with recomputation; engines adding hybrid models in 2025 chose per-draft snapshots because they were simple; 2026 brought input caching, first as research and then into every major engine.*

| Date | Work | What it did |
|---|---|---|
| Aug 2024 | **The Mamba in the Llama** (Wang, Paliotta, May, Rush, Dao) | Keeps "only one RNN hidden state in cache"; a multi-step kernel verifies $K$ drafts without materializing intermediate states, snapshots the state before the drafts, and advances the cache "lazily", recomputing after a rejection. 1.71x to 2x on H100 for pure Mamba ([paper](https://arxiv.org/pdf/2408.15237)) |
| Dec 2024 | **Snakes and Ladders** (Wu et al., NeurIPS ENLSP workshop) | Two schemes, Activation Replay and Joint Attainment and Advancement; 6 tokens for about 1.47x the compute of one, 1.82x average wall-clock with an n-gram drafter ([PMLR](https://proceedings.mlr.press/v262/wu24a.html)) |
| 2025 | **STree** (Wu, Qin, Wong, Soatto) | First tree drafts on hybrid SSMs: packs the tree into one sequence and masks the scan; up to 1.98x on MambaInLlama-8B at temperature 0 on one RTX 3090 ([paper](https://arxiv.org/pdf/2505.14969)) |
| 2025 | **vLLM and SGLang hybrid support** | One state slot per draft token; promote the last accepted slot ([SGLang/PyTorch blog, Dec 2025](https://pytorch.org/blog/hybrid-models-meet-sglang-more-than-full-attention/)) |
| Jun 2026 | **ReplaySSM** (Liou, Dao and NVIDIA) | Cache inputs, not state; ring buffer, chunked verification, device-side commit ([blog](https://tridao.me/blog/2026/replayssm/)) |
| Jul 2026 | **Kimi K3 day-0 in SGLang** | Stores each draft step's inputs and folds only the accepted prefix at commit in one kernel; draft-window memory "512 KB to 16 KB" ([LMSYS](https://www.lmsys.org/blog/2026-07-27-kimi-k3-day0-support)) |
| Sep 2026 | **vLLM K3 work, TensorRT-LLM checkpointing replay** | RecoverSSM for KDA ([PR #51855](https://github.com/vllm-project/vllm/pull/51855)); TensorRT-LLM replaces per-step replay with checkpointing replay for Mamba MTP ([PR #14203](https://github.com/NVIDIA/TensorRT-LLM/pull/14203)) |
| 2026 | **LumoTree** (Ma) | Path-parallel tree verification for GDN hybrids on a GB10 ([paper](https://arxiv.org/pdf/2609.23900)) |
| Oct 2026 | **NVIDIA ReplaySSM post and paper** | Split precisions for recurrence and reads; integration in TensorRT-LLM, vLLM and FlashInfer ([NVIDIA blog](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/), [paper](https://arxiv.org/pdf/2610.13778)) |

## ***How It Works***
---
*Every scheme answers two questions: what to keep while drafts are in flight, and how to produce the accepted state once the sampler says how many drafts survived. The answers trade bytes written now against compute spent later.*

```mermaid
flowchart LR
    A["Draft model proposes T tokens"] --> B["Target model verify pass<br/>(attention + recurrent layers)"]
    B --> C["Rejection sampler:<br/>a tokens accepted per request"]
    C --> D{"How is recurrent<br/>state kept?"}
    D -->|Snapshots| E["Copy snapshot a-1<br/>into the main slot"]
    D -->|Lazy recompute| F["Keep old state;<br/>re-run a tokens next step"]
    D -->|Input ring buffer| G["Advance ring pointer by a;<br/>flush state only when full"]
    E --> H["Next step"]
    F --> H
    G --> H
```

### Strategy 1 - One Snapshot per Draft Position

The verify kernel walks the $T$ draft tokens in order and, after each one, writes the full state to a separate slot. When the sampler reports $a$ accepted tokens, slot $a$ becomes the new state. SGLang describes it as "one independent Mamba cache slot per draft token" and "simply promote the last accepted slot to become the new main state" ([SGLang/PyTorch blog](https://pytorch.org/blog/hybrid-models-meet-sglang-more-than-full-attention/)).

vLLM's version keeps it on the GPU end to end. A fused postprocess kernel takes `num_accepted_tokens` and "computes decisions AND performs mamba state copies without any CPU-GPU synchronization"; the temporal state copy picks the accepted column with `state[bt[src_col + token_bias]] -> state[bt[dst_col]]` ([vLLM `mamba_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/mamba_utils/)).

A minimal sketch of that commit, one thread block per (request, state tile) (illustrative, not the vLLM source):

```cuda
__global__ void promote_accepted_snapshot(
    const int* num_accepted,      // [B] tokens the sampler accepted (>= 1)
    const int* snap_slot,         // [B][T] slot index of each draft's snapshot
    const int* main_slot,         // [B] slot that holds the live state
    float4* states,               // [num_slots][state_vec4] all state slots
    int state_vec4, int T)
{
    int r = blockIdx.x;                                   // one request per blockIdx.x
    int src = snap_slot[r * T + num_accepted[r] - 1];     // snapshot after the last accepted draft
    int dst = main_slot[r];                               // where the live state lives
    if (src == dst) return;                               // already in place: nothing to copy
    for (int i = blockIdx.y * blockDim.x + threadIdx.x;   // grid-stride over the state
         i < state_vec4; i += gridDim.y * blockDim.x)
        states[(size_t)dst * state_vec4 + i] =            // 16-byte coalesced copy
            states[(size_t)src * state_vec4 + i];
}
```

- Line by line: each request reads how many drafts survived, looks up which slot holds the snapshot taken after the last accepted draft, and copies that slot over the live one with wide, coalesced loads (see [[Memory Coalescing]]).
- Engines often skip the copy by making the accepted slot the new live slot instead (a pointer swap), but the verify pass has already paid for writing all $T$ snapshots.

**Cost.** Exact and simple, but $T$ full state writes per step plus $T$ slots of memory per running request, which caps concurrency. The vLLM K3 post states it directly: "For T draft positions, that means T extra state writes per step" ([vLLM blog](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization)). Mixed batches (some requests speculating, some not) added gather and scatter copies too: vLLM removed "six `index_select` and two `index_copy_` operations per layer" for a 5.2% to 7.7% throughput gain at concurrency 4 and 16 ([same post](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization)).

### Strategy 2 - Keep the Old State and Recompute

The 2024 pure-SSM papers inverted the problem: never advance the cached state past what is known to be accepted.

- **The Mamba in the Llama** keeps one state. A multi-step kernel takes the cached $h_i$ and the drafts, returns all draft outputs, and can save "a snapshot of the state $h_j$ before evaluating the draft tokens". If every draft is accepted the cache moves to the end state; otherwise it stays at the snapshot and the next round recomputes the accepted tokens ([paper](https://arxiv.org/pdf/2408.15237)).
- **Snakes and Ladders** names the same idea Activation Replay: cache the activations, verify, then replay the accepted ones into the state ([PMLR](https://proceedings.mlr.press/v262/wu24a.html)).

This writes at most one or two states per step but re-runs the recurrence over the accepted tokens. The ReplaySSM paper counts the per-step state traffic of each: "The Mamba in the Llama" at 1 read + 2 writes, Snakes and Ladders at 3 reads + 3 or 4 writes, STree at 2 reads + 1 write ([ReplaySSM paper](https://arxiv.org/pdf/2610.13778)).

### Strategy 3 - Cache Inputs and Replay (ReplaySSM)

ReplaySSM turns the unrolled form from [[#Why the State Cannot Be Undone|Foundations]] into a serving design ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/), [paper](https://arxiv.org/pdf/2610.13778)):

1. **Checkpoint plus ring buffer.** Each (request, head) keeps one FP32 checkpoint $S_0$ and a ring buffer of the last $h \le L$ inputs in BF16.
   - Mamba-2 buffers $(v, \Delta, k)$ and the decay factors. $q$ is not stored, and because $k$ and $q$ are shared across a head group, the inner products $k_j^\top q_t$ are computed once per group by a separate small kernel.
   - GDN cannot buffer raw $v$, because $u = \beta(v - Sk)$ depends on the intermediate state. It buffers $(u, k, g)$ with log-gate $g$ and $\alpha = e^g$.
2. **Output-only decode.** Most steps compute only $y_t$ from the checkpoint and the buffer, never forming the state. For $d = n = 128$, the inner-product route costs $2(h+1)(d+n)$ FLOPs instead of $2(h+1)dn$, "about 64x smaller". Mamba-2 uses this route; GDN uses a state-and-output route.
3. **Flush.** When the buffer is full the kernel folds the committed inputs into the checkpoint and writes the state once (1 read + 1 write). Under speculation it flushes when $h + 2T > L$, one window early, so there are always $T$ free slots and the draft window is never silently cut short. Only committed inputs are flushed; current drafts stay in the ring.
4. **Rollback is a pointer move.** Rejected drafts are simply not counted as committed. Because accepted counts differ per request and batches change every step, the ring is indexed inside the kernel instead of compacted; the same indexing allows non-contiguous accepted tokens from trees.
5. **Verification is a matmul.** All $T$ drafts read the same checkpoint and ring. For Mamba-2, two small matmuls ($k^\top q$, then a weighted sum over $v$) under a causal mask replace the serial loop. For GDN the $T$ corrections come from one $T \times T$ triangular solve $W = (I + A)^{-1}$; "all operations are GEMMs" apart from that solve.

**Choosing $L$.** The paper's traffic model puts the optimum near 13 for standard decoding and near 24 for speculation with $T = 4$; a sweep over $L \in \{8, 16, 32\}$ found 16 lowest for all four models at batch 256, and it is used throughout ([paper](https://arxiv.org/pdf/2610.13778)). vLLM's first PR also found $L = 16$ best everywhere it was tested ([PR #48018](https://github.com/vllm-project/vllm/pull/48018)).

**Precision.** State stays FP32 and buffered vectors BF16 ([blog](https://tridao.me/blog/2026/replayssm/)). The October work splits the *read* copy from the *recurrence* copy: reading an NVFP4 checkpoint makes the Mamba-2 non-flush kernel 3.8x faster than reading FP32, but sharing one NVFP4 checkpoint for both reading and updating drifted badly (GPQA-Diamond fell 31.3 points on Nemotron-3-Nano-4B). Keeping the recurrence in FP32 and only reading in NVFP4 cut output KL at 128K tokens on Qwen3.5-4B from 0.136 to 0.0038 ([NVIDIA blog](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/)). See [[Low-Precision Formats - FP8, FP4 and MX]] and [[Stochastic Rounding on GPUs]] for the formats and rounding involved; the paper's quantized results are emulated.

**A commit-time variant.** SGLang's Kimi K3 path keeps the checkpoint as the committed state and stores each draft step's inputs (about 1 KB) only during verification. After acceptance, "one fold kernel covering every layer and head replays just the accepted prefix from the committed checkpoint", reusing the gate values the verify kernel stored so the result is "bit-identical to what the recurrent baseline would have committed" ([LMSYS](https://www.lmsys.org/blog/2026-07-27-kimi-k3-day0-support)). This gives up the deferred flush (it writes the state every step) but keeps the main win: no per-draft state writes.

### Commit Kernels and CUDA Graphs

The sampler decides how many tokens survived, and that number lives on the GPU. Reading it back to the host every step would stall the pipeline (see [[CUDA Graphs]]). All three engines therefore commit on the device:

- ReplaySSM's small commit kernel advances each request's ring pointer by its accepted count. Flush decisions are per-request data that the kernel reads and branches on, not compile-time constants, so one captured graph per batch size covers the speculative path ([blog](https://tridao.me/blog/2026/replayssm/)).
- vLLM tracks a `(ring_start, num_committed)` pair per slot in each layer's Mamba page, so block copies and cache accounting treat the trackers like the rings ([vLLM `replayssm_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/replayssm_utils/)).
- TensorRT-LLM's checkpointing replay keeps padding requests at zero accepted tokens and stops them flipping their double-buffer bit, to avoid races in shared slots, and zeroes the state pool at start-up so dummy requests never read NaN ([PR #14203](https://github.com/NVIDIA/TensorRT-LLM/pull/14203)).

```mermaid
sequenceDiagram
    participant D as Draft model
    participant V as Verify pass (recurrent layer)
    participant S as Sampler
    participant C as Commit kernel
    D->>V: T draft tokens
    V->>V: read checkpoint + ring, compute T outputs (no state write)
    V->>S: logits for T+1 positions
    S->>C: accepted count a per request (on device)
    C->>C: ring pointer += a
    alt ring would overflow next step (h + 2T > L)
        C->>C: fold committed inputs, write checkpoint once
    end
    C->>D: next step starts, no host sync
```

The commit kernel is small but not free. In vLLM's KDA RecoverSSM PR, KDA time per decode step at batch 32 fell from 7.989 ms to 5.085 ms, while the commit kernel itself went from 4.793 ms to 1.464 ms and a reviewer flagged its roughly 3% decode overhead as the main remaining cost ([PR #51855](https://github.com/vllm-project/vllm/pull/51855)).

### Draft Trees - One State per Path

Tree speculation (EAGLE-style, see [[Speculative Decoding Kernels and Verification]]) verifies many branches at once. Attention handles a tree with a mask. A recurrent layer needs a separate state for every root-to-leaf path, because siblings must not see each other.

| Approach | How it gets one state per path | Reported |
|---|---|---|
| **Unrolled** | Run the scan once per branch | Depth 4/5/6 trees need 8/16/32 states and compute 32/90/192 tokens ([STree](https://arxiv.org/pdf/2505.14969)) |
| **SGLang parent tracing** | Precompute parent indices; each draft updates from its parent's slot, $S_{new} = S_{parent} + v k^\top$ ([SGLang/PyTorch blog](https://pytorch.org/blog/hybrid-models-meet-sglang-more-than-full-attention/)) | Snapshot cost per tree node |
| **STree tree mask** | Pack the tree into one sequence; ancestor mask $L$; accumulated log-decay $A_{tree} = L A_{log}$ gives every token its own path's decay, a direct generalization of the Mamba-2 matrix form | One state; 15/31/63 tokens for depth 4/5/6; replay the accepted path next step ([STree](https://arxiv.org/pdf/2505.14969)) |
| **LumoTree path-parallel** | One GPU program per (path, head, value tile); the state tile stays on chip through the path's sequential updates; branch states are discarded after verification and only the accepted path is replayed into the persistent state | GDN component 32.41 ms to 17.69 ms in graph mode on a GB10 ([LumoTree](https://arxiv.org/pdf/2609.23900)) |

STree's mask is the tree analogue of the masked matmul ReplaySSM uses for chains, and the ReplaySSM paper describes STree as extending replay to trees. ReplaySSM itself evaluates chains only: "Tree drafting is outside this comparison" ([paper](https://arxiv.org/pdf/2610.13778)), though its in-kernel ring indexing is built to allow non-contiguous accepted tokens.

### Interaction with Prefix Caching

Prefix caching for hybrids saves recurrent states at block boundaries (vLLM's `align` mode) or at chosen checkpoints (SGLang's MambaRadixCache); the details are in [[Prefix Caching for Hybrid Models]]. Speculation breaks the alignment, because a step can accept any number of tokens and skip past a boundary.

- vLLM's fused kernels handle this on the device: a postprocess path "saves the running state to the block-aligned position after spec-decode acceptance leaves the sequence non-aligned", and a pre-copy kernel moves each request's last state into its new block column before the forward pass, with no host sync ([vLLM `mamba_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/mamba_utils/)).
- With replay, the boundary state may not exist yet (it is still a checkpoint plus inputs). vLLM's replay commit "prepare[s] an optional prefix snapshot" ([`replayssm_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/replayssm_utils/)), and the K3 path commits "the accepted state and the next prefix-cache boundary" in one Triton kernel ([vLLM blog](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization)).
- In the ReplaySSM vLLM PR, prefix-cache hit rates on a 20-shot run were 0.89 without and 0.96 with replay, per a reviewer comment ([PR #48018](https://github.com/vllm-project/vllm/pull/48018)).

### The Strategies Side by Side

Per layer, per step, in units of one full state, from the ReplaySSM paper's comparison ([paper](https://arxiv.org/pdf/2610.13778)):

| Method | State reads | State writes | Extra compute | Exact? |
|---|---|---|---|---|
| vLLM snapshots | 1 | $T$ | none | Yes |
| The Mamba in the Llama | 1 | 2 | recompute accepted tokens | Yes |
| Snakes and Ladders | 3 | 3 (replay) or 4 (joint) | replay | Yes |
| STree (chain) | 2 | 1 | replay | Yes |
| ReplaySSM | 1 | 0 (non-flush) or 1 (flush) | output-only math over $h$ buffered steps | Same math, different rounding order |

With every token committed, ReplaySSM's kernel ran 3.3x to 3.9x faster than STree and 2.5x to 3.6x faster than The Mamba in the Llama ([paper](https://arxiv.org/pdf/2610.13778)).

## ***Where It Is Now***
---
*As of December 2026, input caching and replay is the direction every major engine is taking for hybrid speculation, with Mamba-2 standard decode furthest along and speculative paths for GDN and KDA landing model by model.*

- **Measured gains (Jun to Oct 2026).** With window 4 at temperature 0 on GSM8K with an MTP drafter, ReplaySSM ran 1.87x to 1.96x faster than vLLM standard decoding and up to 2.14x faster than vLLM's snapshot speculative path on B300; under a fixed HBM budget it fit 3.0x to 3.3x more concurrent requests than the snapshot path ([blog](https://tridao.me/blog/2026/replayssm/)). NVIDIA's October post reports 1.85x and 2.10x speculative serving throughput over vLLM's speculative decoding at batch 512 ([NVIDIA blog](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/)).
- **Small batches do not benefit.** At batch 1 the ReplaySSM kernel was 0.41x to 0.88x the baseline and the full step 0.96x to 0.99x ([paper](https://arxiv.org/pdf/2610.13778)); vLLM's PR saw little or negative gain at batch 1 to 8 ([PR #48018](https://github.com/vllm-project/vllm/pull/48018)). Rollback cost matters at serving batch sizes, where state traffic dominates.
- **vLLM.** `--use-replayssm` with `--replayssm-buffer-len` (default 16) started as Mamba2 standard decode for NemotronH ([PR #48018](https://github.com/vllm-project/vllm/pull/48018)); vLLM's current API docs include ReplaySSM commit and tracker utilities ([docs](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/replayssm_utils/)). KDA RecoverSSM for Kimi K3 raised effective cache capacity by 10.97% at a 46.48 GiB budget ([PR #51855](https://github.com/vllm-project/vllm/pull/51855)). Separate PRs cover Mamba2 and GDN speculation. I could not confirm which of these were merged by December 2026.
- **SGLang.** Kimi K3 shipped with input-buffer verification and a single fold kernel (Jul 2026), reaching about 423 tok/s at batch 1 with DSpark drafting ([LMSYS](https://www.lmsys.org/blog/2026-07-27-kimi-k3-day0-support)). The older one-slot-per-draft path remains for other hybrids.
- **TensorRT-LLM and FlashInfer.** TensorRT-LLM moved Mamba MTP from per-step replay to checkpointing replay with kernels tuned for Nemotron v3 Super on B200 ([PR #14203](https://github.com/NVIDIA/TensorRT-LLM/pull/14203)); NVIDIA lists ReplaySSM as integrated into TensorRT-LLM, vLLM and FlashInfer and says GLM-5.3-Flash serves with it ([NVIDIA blog](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/)).
- **Trees.** Tree speculation for hybrids is still research: STree on one RTX 3090 at 8B scale, LumoTree as a single-author study on one GB10 that reports 7.7% to 11.8% over five-token MTP with few runs and no significance claim ([LumoTree](https://arxiv.org/pdf/2609.23900)).

## ***Trade-offs & Open Problems***
---
*Replay moves cost from memory into compute and bookkeeping. That is the right trade at serving batch sizes on bandwidth-starved GPUs, but it adds a numerics story, a scheduler story and a correctness story that snapshots never had.*

| Choice | Gains | Costs |
|---|---|---|
| Per-draft snapshots | Exact, trivial to reason about, works for any recurrence | $T$ state writes per step; $T$ slots per request cap concurrency; can make speculation a net loss at large batch |
| Lazy recompute | One or two state writes | Re-runs the recurrence; serial dependency between steps |
| Input ring buffer (deferred flush) | Rollback is a pointer move; most steps write no state; verification becomes matmuls | Ring memory (about 19% of a state at $L = 16$); flush spikes; per-layer ring trackers; different rounding order |
| Commit-time fold | No per-draft state writes; bit-identical to recurrent baseline (SGLang K3) | Still writes the state every step; one more kernel on the critical path |

Open problems:

- **Numerics.** Replay sums the same terms in a different order than the recurrence, so outputs match only up to floating-point error. That interacts with [[Deterministic and Batch-Invariant Kernels]]: a request's output can depend on where its flushes fall. Low-precision state reads help bandwidth but drift if the recurrence shares the low-precision copy.
- **GDN and KDA are harder than Mamba-2.** Their corrections depend on intermediate states, so they need a triangular solve and buffer the corrected $u$ rather than raw inputs; each new recurrence (KDA, future gated variants) needs its own replay derivation and kernels.
- **Trees at serving scale.** No production engine yet combines replay with dynamic trees on hybrids; STree and LumoTree are small studies.
- **Scheduler interaction.** Per-request flush timing makes step cost uneven across a batch, and prefix-cache boundaries must be materialized on demand. Disaggregated serving must ship checkpoint plus ring, not just a state (see [[Prefill-Decode Disaggregation]]).
- **Small batches.** At batch 1 to 8 the extra replay math loses to the plain kernel; engines need a switch-over point.

## ***Resources***
---
*Start with Tri Dao's ReplaySSM post for the problem and the idea, then the paper for traffic models and the comparison with earlier methods, then the engine PRs for how it lands in practice.*

**Core**
- [ReplaySSM: Cache SSM Inputs, Not State](https://tridao.me/blog/2026/replayssm/): Tri Dao's blog, Jun 2026; [code](https://github.com/Johnny-Liou/ReplaySSM.git).
- [ReplaySSM paper](https://arxiv.org/pdf/2610.13778): Liou, Nover, Naik, Skliar, Shovkun, Shahaf, Dao (Princeton and NVIDIA). Traffic model, $L$ sweep, precision study, comparison table.
- [NVIDIA: ReplaySSM, Rethinking State Storage for Faster Hybrid Model Decoding](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/): Oct 2026; integration and precision results.

**Earlier methods**
- [The Mamba in the Llama](https://arxiv.org/pdf/2408.15237): Wang, Paliotta, May, Rush, Dao, 2024. Multi-step verification with lazy state advance.
- [Snakes and Ladders](https://proceedings.mlr.press/v262/wu24a.html): Wu et al., NeurIPS 2024 ENLSP workshop. Activation Replay.
- [STree](https://arxiv.org/pdf/2505.14969): Wu, Qin, Wong, Soatto. Tree masks inside the SSM scan.
- [LumoTree](https://arxiv.org/pdf/2609.23900): Ma, 2026. Path-parallel tree verification for GDN hybrids.
- [Gated Delta Networks](https://arxiv.org/abs/2412.06464): Yang, Kautz, Hatamizadeh. The GDN update rule.

**Engines**
- [vLLM PR #48018](https://github.com/vllm-project/vllm/pull/48018): ReplaySSM for Mamba2 standard decode, flags and kernel numbers.
- [vLLM PR #51855](https://github.com/vllm-project/vllm/pull/51855): RecoverSSM for Kimi K3 KDA.
- [vLLM `mamba_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/mamba_utils/) and [`replayssm_utils`](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/replayssm_utils/): fused snapshot copy, align-mode commit, ring trackers.
- [vLLM: Kimi K3 Performance Optimizations](https://vllm.ai/blog/2026-09-13-kimi-k3-performance-optimization): Sep 2026.
- [SGLang: Hybrid Models Meet SGLang](https://pytorch.org/blog/hybrid-models-meet-sglang-more-than-full-attention/): Dec 2025; per-draft slots and parent tracing.
- [SGLang: Kimi K3 day-0](https://www.lmsys.org/blog/2026-07-27-kimi-k3-day0-support): Jul 2026; commit-time fold.
- [TensorRT-LLM PR #14203](https://github.com/NVIDIA/TensorRT-LLM/pull/14203): checkpointing replay for Mamba MTP.

**Hardware used in the examples**
- [Glenn Lockwood, B300](https://glennklockwood.com/garden/processors/b300): 8 TB/s HBM3e.

## ***Related Notes***
---
*Rollback sits where speculation, recurrent architectures and cache management meet. These notes cover each side.*

- [[Speculative Decoding Kernels and Verification]] — Verify passes, rejection sampling and the attention side of rollback.
- [[Speculative Decoding]] — Drafters, acceptance and why speculation pays off.
- [[State Space Models]] — Mamba and its recurrence.
- [[Hybrid Attention]] — Which models mix attention with Mamba-2, GDN or KDA, and why.
- [[Prefix Caching for Hybrid Models]] — Saving recurrent states for reuse across requests; the same checkpoint-plus-replay idea.
- [[Multi-Token Prediction]] — The MTP drafters used in most hybrid speculation results.
- [[Attention State Merging and Cascade Attention]] — How attention splits and merges state, the contrast to recurrent state.
- [[Multi-Token Decode Attention Kernels]] — Verifying several query tokens per request on the attention side.
- [[KV Cache]] — Rollback by moving a pointer.
- [[PagedAttention]] — The paged layout that makes attention rollback free.
- [[Parallel Reduction and Scan]] — The scan that the recurrence is, and why chunked forms turn it into matmuls.
- [[Roofline Model and Arithmetic Intensity]] — Why 1 FLOP per byte makes state bytes the cost.
- [[GPU Memory Hierarchy]] — Keeping a path's state tile on chip, as LumoTree does.
- [[Memory Coalescing]] — Wide copies in snapshot commit kernels.
- [[CUDA Graphs]] — Why commit and flush decisions must stay on the device.
- [[Kernel Fusion]] — Fusing commit, flush and prefix-boundary snapshots into one launch.
- [[Low-Precision Formats - FP8, FP4 and MX]] — NVFP4 state reads.
- [[Stochastic Rounding on GPUs]] — Rounding low-precision state updates.
- [[Deterministic and Batch-Invariant Kernels]] — Why flush timing can change output bits.
- [[Blackwell Architecture]] — B200 and B300, where most replay numbers were measured.
- [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]] — Where recurrent checkpoints go when HBM runs out.
- [[Prefill-Decode Disaggregation]] — Shipping recurrent state between machines.
- [[Triton]] — Language of vLLM's commit kernels.
