---
tags:
  - gpu-programming
  - kernels-and-optimization
  - speculative-decoding
  - llm-inference
  - attention
  - sampling
  - triton
  - cuda-graphs
status: complete
sources:
  - https://arxiv.org/abs/2211.17192
  - https://arxiv.org/abs/2302.01318
  - https://arxiv.org/abs/2305.09781
  - https://arxiv.org/abs/2401.10774
  - https://arxiv.org/abs/2412.19437
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py
  - https://docs.flashinfer.ai/generated/flashinfer.sampling.chain_speculative_sampling.html
  - https://docs.flashinfer.ai/api/prefill.html
  - https://github.com/flashinfer-ai/flashinfer/pull/2105
  - https://arxiv.org/html/2501.01005v2
  - https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html
  - https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html
  - https://arxiv.org/html/2508.08192v1
  - https://tridao.me/blog/2026/replayssm/
  - https://arxiv.org/pdf/2610.13778
  - https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification
  - https://arxiv.org/pdf/2609.24698
  - https://arxiv.org/pdf/2609.23900
  - https://arxiv.org/pdf/2611.38572
  - https://deepwiki.com/sgl-project/sglang/12.1-eagle-algorithm-and-architecture
  - https://arxiv.org/html/2605.21312v2
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Anatomy of One Speculative Step|Anatomy of One Speculative Step]]
    - [[#Why Verifying k Tokens Costs About One Step|Why Verifying k Tokens Costs About One Step]]
    - [[#The Acceptance Rule as a Kernel Sees It|The Acceptance Rule as a Kernel Sees It]]
    - [[#The Exponential Race|The Exponential Race]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Flattened Verify Batch|The Flattened Verify Batch]]
    - [[#Attention for Chains - Multi-Token Decode Kernels|Attention for Chains - Multi-Token Decode Kernels]]
    - [[#Attention for Trees - Masks and Biases|Attention for Trees - Masks and Biases]]
    - [[#Splitting Prefix and Tree Attention|Splitting Prefix and Tree Attention]]
    - [[#Rejection Sampling Kernels|Rejection Sampling Kernels]]
    - [[#Relaxed Acceptance|Relaxed Acceptance]]
    - [[#MTP Heads as One-Model Drafters|MTP Heads as One-Model Drafters]]
    - [[#Committing State After Verification|Committing State After Verification]]
    - [[#Ragged Acceptance and Batch Planning|Ragged Acceptance and Batch Planning]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Speculative decoding is an algorithm (see [[Speculative Decoding]]); this note is about the GPU work it creates. A verify step is one target forward pass over several query tokens per request, a small sampling kernel that decides how many survive, and a commit step that keeps the caches consistent with what was accepted.*

- **Verification turns decode's query length from 1 into $k+1$.** Attention kernels built for one query token per request need a multi-token mode, and draft *trees* need a mask in which each token sees only its ancestors ([SpecInfer](https://arxiv.org/abs/2305.09781), [Medusa](https://arxiv.org/abs/2401.10774)).
- **Tree masks are applied in three ways:** a full custom bitmask over prefix and tree (FlashInfer `packed_custom_mask`), a small tree-by-tree additive bias added inside the kernel (vLLM's `qq_bias` on Triton unified attention), or a split into a mask-free prefix pass and a tiny masked tree pass merged by log-sum-exp (Meta's Llama engine) ([FlashInfer docs](https://docs.flashinfer.ai/api/prefill.html), [vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py), [Meta, 2025](https://arxiv.org/html/2508.08192v1)).
- **Acceptance is a tiny, serial-per-request kernel.** vLLM's Triton rejection sampler runs one program per request that walks its drafts in order and stops at the first rejection; the replacement token is drawn with an exponential race over $\max(0, p-q)$ that needs no normalization ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py)).
- **Rollback is cheap for attention and expensive for recurrent state.** A paged [[KV Cache]] rolls back by moving a length pointer; Mamba-style state cannot be undone, so engines snapshot it per draft token (about $T\times$ the state traffic) unless they cache inputs and replay, as ReplaySSM does ([ReplaySSM, 2026](https://tridao.me/blog/2026/replayssm/)).
- **Variable acceptance is the system problem.** Each request emits between 1 and $k+1$ tokens, so the next step's shapes are only known on the GPU. That fights [[CUDA Graphs]] (fixed shapes), overlapped host scheduling (needs the count early) and performance models (an analytical MTP model was off by 27.2% to 66.6%) ([Frontier](https://arxiv.org/html/2605.21312v2)).

## ***The Problem***
---
*Every piece of a decode engine was tuned for one new token per request per step. Speculation breaks that assumption in the attention kernel, the sampler, the cache and the scheduler at once.*

1. **Attention shape.** Decode kernels such as Flash-Decoding and the original XQA were built for one query row per request and spend their parallelism splitting the KV sequence (FlashMLA's decode is an exception: it took a per-request query count `s_q` for MTP from the start; see [[Multi-Token Decode Attention Kernels]]). Prefill kernels handle many query rows but expect a plain causal mask. Verifying a draft *tree* needs neither: a handful of query rows with a non-causal, per-request mask.
2. **Sampling must stay exact and on the GPU.** The acceptance rule is what makes the output distribution identical to the target model's ([Leviathan et al.](https://arxiv.org/abs/2211.17192), [Chen et al.](https://arxiv.org/abs/2302.01318)). Doing it on the CPU costs a device-to-host copy of the logits or a sync every step.
3. **State has to be undone.** Rejected draft tokens already wrote K/V entries, recurrent states or compressed-attention states during the verify pass. Only the accepted path may survive.
4. **The batch becomes ragged after the fact.** How many tokens each request gained is known only after the sampling kernel runs. Positions, KV slot allocation, the drafter's next input and the host's scheduling all depend on that number.
5. **It must stay cheap when the batch is large.** At high batch sizes the target's matmuls approach compute-bound, so every rejected token is real wasted compute (see [[Speculative Decoding]] for measured speedups by batch size and [[Roofline Model and Arithmetic Intensity]] for why).

## ***Foundations***
---
*Three ideas carry the rest of the note: what one step does, why the target's verify pass is nearly free at small batch, and how the acceptance rule maps to simple per-token arithmetic plus one draw from a leftover distribution.*

#### **Anatomy of One Speculative Step**

```mermaid
flowchart LR
    subgraph Draft["Draft phase"]
        D1["Drafter proposes k tokens<br/>(chain) or a token tree"]
        D2["Build verify metadata<br/>positions, mask or bias, KV slots"]
    end
    subgraph Verify["Verify phase (target model)"]
        V1["One forward pass over<br/>B x (k+1) query tokens"]
        V2["Logits for every<br/>drafted position + bonus"]
        V3["Rejection sampling kernel<br/>accepted count per request"]
    end
    subgraph Commit["Commit phase"]
        C1["Roll back or compact<br/>KV and recurrent state"]
        C2["Advance positions,<br/>feed drafter next input"]
    end
    D1 --> D2 --> V1 --> V2 --> V3 --> C1 --> C2 --> D1
```

The drafter can be a separate small model, an EAGLE-style head, built-in MTP layers, or a lookup table; the GPU work after drafting is the same in every case (see [[Speculative Decoding]] for the drafter families and [[Multi-Token Prediction]] for MTP).

#### **Why Verifying k Tokens Costs About One Step**

A linear layer with weight matrix $N \times K$ applied to $M$ tokens does $2MNK$ FLOPs and, in BF16, reads about $2NK$ bytes of weights (plus a much smaller $2M(N+K)$ of activations). When $M \ll N, K$:

$$\text{AI} \approx \frac{2MNK}{2NK} = M \ \text{FLOPs/byte}$$

In plain English: in decode, the arithmetic intensity of every weight matmul is roughly the number of tokens in the batch. Until that number reaches the GPU's ridge point, extra tokens ride along on weight reads that were happening anyway.

**Worked example (H100 SXM, dense BF16).** Ridge $\approx 989 / 3.35 \approx 295$ FLOPs/byte ([H100 page](https://www.nvidia.com/en-us/data-center/h100/); see [[Roofline Model and Arithmetic Intensity]]). A back-of-envelope reading:

| Batch $B$ | Draft length $k$ | Verify tokens $M = B(k+1)$ | Matmul regime | Verify cost vs plain decode step |
|---|---|---|---|---|
| 1 | 3 | 4 | Deeply memory-bound | About the same |
| 16 | 3 | 64 | Memory-bound | About the same |
| 128 | 3 | 512 | Past the ridge ($512 > 295$) | Compute sets the time; roughly $512/295 \approx 1.7\times$ the memory-bound floor |

Attention is different: each request reads its own KV cache, so verifying $k+1$ queries against it raises attention's intensity by about $k+1$ too, which is why multi-token decode kernels pay off (see [[#Attention for Chains - Multi-Token Decode Kernels|below]]). This is the same argument the AI & ML note makes; here it explains why engines shrink or switch off speculation as batches grow ([TensorRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html)).

#### **The Acceptance Rule as a Kernel Sees It**

For drafted token $x$ at position $i$, with target probability $p_i(x)$ and draft probability $q_i(x)$, draw $u \sim U(0,1)$ and

$$\text{accept if } u \le \frac{p_i(x)}{q_i(x)}, \qquad \text{else emit } y \sim \frac{\max(0,\, p_i - q_i)}{\sum_v \max(0,\, p_i(v) - q_i(v))}$$

and stop. If all $k$ drafts survive, emit one **bonus token** from the target's distribution at position $k+1$ ([Leviathan et al.](https://arxiv.org/abs/2211.17192)).

For a kernel this means: per position, *two scalar loads and one comparison*; per request, *one* full-vocabulary pass to draw the replacement (only at the first rejection); and a serial dependency along the chain (position $i+1$ counts only if position $i$ was accepted). At temperature 0 it collapses to "keep the longest prefix where draft equals target argmax."

#### **The Exponential Race**

To draw from unnormalized weights $w_v$ without a prefix sum: draw $E_v \sim \text{Exp}(1)$ independently and return

$$\arg\max_v \frac{w_v}{E_v}$$

Why it works: $E_v / w_v$ is exponential with rate $w_v$, and the smallest of independent exponentials is index $v$ with probability $w_v / \sum_u w_u$. So the leftover distribution $\max(0, p-q)$ never needs normalizing, and the draw becomes one fused elementwise divide plus an argmax reduction (see [[Parallel Reduction and Scan]] and the same trick in [[Top-k and Sampling Kernels]]). vLLM's recovered-token kernel is exactly this ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py)).

## ***How We Got Here***
---
*The kernels followed the algorithms by a year or two: first plain chains run through existing kernels, then tree masks in attention libraries, then one-model engines that keep drafting, verifying and sampling inside one CUDA graph, and in 2026 the hard cases of hybrid and compressed-attention models.*

| When | Step | Kernel or system consequence |
|---|---|---|
| Nov 2022 to Feb 2023 | Speculative sampling ([Leviathan](https://arxiv.org/abs/2211.17192), [Chen](https://arxiv.org/abs/2302.01318)) | Chain verification fits an ordinary causal prefill kernel |
| May 2023 | SpecInfer token trees ([Miao et al.](https://arxiv.org/abs/2305.09781)) | Tree-based parallel verification needs a topology-aware mask |
| Jan 2024 | Medusa tree attention ([Cai et al.](https://arxiv.org/abs/2401.10774)) | Static trees with a precomputed mask become common |
| 2024 to 2025 | FlashInfer custom masks in its attention templates (MLSys 2025) | Trees expressed as sparse/custom masks; the paper notes tree decoding "creates additional attention patterns" ([FlashInfer paper](https://arxiv.org/html/2501.01005v2)) |
| Dec 2024 | DeepSeek-V3 ships an MTP module ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)) | Drafter lives inside the target checkpoint; one-model engines follow |
| 2025 | vLLM v1 Triton rejection sampler and tree attention backend; TensorRT-LLM one-model MTP with drafting and verification in one CUDA graph | Sampling and drafting move fully on device ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py), [TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)) |
| Sep 2025 | Meta's EAGLE engine for Llama | Prefix/tree split attention, whole-model CUDA graphs, removed CPU syncs ([Meta](https://arxiv.org/html/2508.08192v1)) |
| Jun 2026 | ReplaySSM | Rollback for SSM layers without per-draft state snapshots ([blog](https://tridao.me/blog/2026/replayssm/)) |
| Aug 2026 | vLLM adaptive verification for DSpark | Ragged verify batches captured in one full CUDA graph ([vLLM blog](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)) |
| Sep 2026 | Tree speculation for DeepSeek-V4 in SGLang | Branch-separate compressed attention states and an accepted-path refresh ([Liu and Li](https://arxiv.org/pdf/2609.24698)) |

## ***How It Works***
---
*Follow one verify step through the engine: lay the drafts out as a flat batch, run attention with the right visibility, sample acceptances on device, then commit only the accepted path and live with the fact that every request advanced by a different amount.*

#### **The Flattened Verify Batch**

Engines do not pad requests to a rectangle. Draft tokens from all requests are concatenated into one 1-D token list, with a cumulative-offset array marking where each request starts (the same CSR-style layout as [[Grouped GEMM and Ragged Batches]]). In vLLM's sampler the inputs are ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py)):

| Tensor | Shape | Meaning |
|---|---|---|
| `draft_token_ids` | `[num_tokens]` | All requests' drafts, back to back |
| `cu_num_draft_tokens` | `[batch_size]` | Running total; request $r$ owns `[cu[r-1], cu[r])` |
| `draft_probs` | `[num_tokens, vocab]` or `None` | $q$; `None` for n-gram drafters that give no probabilities |
| `target_probs` | `[num_tokens, vocab]` | $p$ at each drafted position |
| `bonus_token_ids` | `[batch_size, 1]` | Target's token after the last draft |
| output | `[batch_size, max_spec_len + 1]` | Filled with `-1` (`PLACEHOLDER_TOKEN_ID`) past each request's accepted length |

`MAX_SPEC_LEN` is 128 in that file. The matmuls in the target model never see the request boundaries at all: they multiply a $(B(k+1)) \times d$ activation block like any other token batch. Only attention and sampling care who owns which row.

#### **Attention for Chains - Multi-Token Decode Kernels**

For a chain, token $i$ of the draft attends to the whole cached context plus drafts $0..i$. That is an ordinary causal mask on the last $k+1$ rows, so a varlen prefill kernel works. TensorRT-LLM's MTP path relies on this: "a causal mask is sufficient" for a chain, served by an FP8 FlashMLA generation kernel on Hopper and TensorRT-LLM's own kernels on Blackwell ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)).

Prefill kernels are a poor fit at $k+1 = 4$ rows, though: FlashAttention-style prefill kernels commonly tile the query dimension in blocks of 64 or 128 rows and waste most of each tile. The better fit is a **decode kernel that accepts a few query rows**: it keeps decode's split of the long KV sequence across CTAs (Flash-Decoding style) and processes all $k+1$ rows of a request (times the GQA group) against each KV tile it loads. FlashInfer's PR #2105 did this for the XQA kernels behind `trtllm_batch_decode_with_kv_cache`, adding a `q_seq_len` parameter and an optional mask, compiled as `SPEC_DEC` variants ([PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105)). The payoff follows from the roofline section: each KV byte loaded now serves $k+1$ queries instead of one. [[Multi-Token Decode Attention Kernels]] covers the packing, split-KV heuristics, XQA masks and why MLA verification is compute-bound.

#### **Attention for Trees - Masks and Biases**

A tree is flattened into one sequence, but sibling branches must not see each other. Take a tiny tree whose root is the last accepted token $r$, with two guesses $a$ and $b$ for the next token and a guess $c$ after $a$. Flattened order $[r, a, b, c]$ gives this visibility (1 = may attend), on top of full visibility of the cached prefix:

| Query \ Key | $r$ | $a$ | $b$ | $c$ |
|---|---|---|---|---|
| $r$ | 1 | 0 | 0 | 0 |
| $a$ | 1 | 1 | 0 | 0 |
| $b$ | 1 | 0 | 1 | 0 |
| $c$ | 1 | 1 | 0 | 1 |

Row $c$ sees $a$ (its parent) but not $b$, and row $b$ does not see $a$ even though $a$ comes earlier. Positions also follow depth, not index: $a$ and $b$ share a RoPE position.

Three engine designs:

| Approach | What the kernel receives | Size per request | Example |
|---|---|---|---|
| Full custom mask | Bitmask over all (query, key) pairs, prefix included | $\sum_i q_i \cdot k_i$ bits | FlashInfer `custom_mask` / `packed_custom_mask` from `packbits` ([docs](https://docs.flashinfer.ai/api/prefill.html)) |
| Tree-only bias | A `tree_len` $\times$ `tree_len` additive bias (0 or $-\infty$) applied only to query-on-query scores; the prefix stays plain causal | $T^2$ values, shared by the batch for a static tree | vLLM `TreeAttentionBackend`, `qq_bias` in Triton `unified_attention` ([source](https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py)) |
| Split and merge | No mask for the prefix pass; a tiny masked pass over the tree | $T^2$ bits | Meta's xFormers `tree_attention` ([Meta](https://arxiv.org/html/2508.08192v1)) |

**Worked example of why the full mask is wasteful.** A 64-token tree against a 32,768-token context: the full mask has $64 \times (32{,}768 + 64) = 2{,}101{,}248$ bits, about 257 KiB per request, almost all of it ones. The tree-only part is $64 \times 64 = 4{,}096$ bits, 512 bytes. Those mask bits are read inside the attention inner loop alongside the KV tiles, and under CUDA graphs FlashInfer also asks for a `custom_mask_buf` "large enough to store the maximum possible size of the packed custom mask" ([FlashInfer docs](https://docs.flashinfer.ai/api/prefill.html)).

vLLM's bias builder is short; this is a condensed version of `_prepare_tree_attn_bias` (`path` is one node's tuple) ([source](https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py)):

```python
tree_len = len(sorted_tree_choices) + 1           # +1 for the root
tree_attn_mask = torch.full((tree_len, tree_len), -torch.inf)
for i in range(tree_len):
    tree_attn_mask[i, i] = 0                       # attend to itself
tree_attn_mask[:, 0] = 0                           # everyone sees the root
# for each node, find each proper prefix of its path and unmask it
ancestor_idx = [sorted_tree_choices.index(path[:c + 1]) + 1
                for c in range(len(path) - 1)]
tree_attn_mask[node_row, ancestor_idx] = 0
```

- **Line 1:** the tree is given as a list of paths such as `(0,)`, `(0, 1)`, `(1,)`; the root (last accepted token) is extra.
- **Line 2:** start with everything blocked; $-\infty$ added to a score makes its softmax weight zero.
- **Lines 3 to 4:** each token can see itself.
- **Line 5:** every token can see the root.
- **Lines 6 to 9:** for a node whose path is `(0, 1)`, its ancestors are the nodes with paths `(0,)`; look up their row and unblock them.

The kernel then adds this bias to the query-on-query scores and runs normally (`qq_bias=decode_meta.tree_attn_bias` with `causal=True` for the prefix). Because the tree shape is static (`speculative_token_tree` in the config), the bias is built once on the host, not per step.

#### **Splitting Prefix and Tree Attention**

Meta's engine noticed that the expensive part (queries against the long cached prefix) needs no mask at all, because every tree token sees the whole prefix. So it computes attention twice and merges ([Meta](https://arxiv.org/html/2508.08192v1)):

1. **Prefix pass:** tree queries against the paged KV cache, mask-free, giving output $o_1$ and log-sum-exp $\ell_1$ per query row.
2. **Suffix pass:** tree queries against the tree's own K/V with the tree mask, giving $o_2, \ell_2$.
3. **Merge**, as in Hydragen and FlashAttention's split-K reduction (see [[Attention State Merging and Cascade Attention]]):

$$\ell = \log\left(e^{\ell_1} + e^{\ell_2}\right), \qquad o = e^{\ell_1 - \ell}\, o_1 + e^{\ell_2 - \ell}\, o_2$$

In plain words: each partial result is weighted by its share of the total softmax mass. If the prefix holds 99% of the mass for a query ($e^{\ell_1-\ell} = 0.99$), the final output is 99% $o_1$ and 1% $o_2$.

Meta picks the prefix kernel by heuristic: Triton split-K Flash-Decoding when the tree has at most 4 tokens and batch is at most 64, FlashAttention-3 for larger trees and batches on Hopper, Composable Kernel on AMD. Paging applies only to the prefix; tree K/V are written back after verification, and blocks are allocated with extra tree padding so speculative tokens never straddle a block boundary ([Meta](https://arxiv.org/html/2508.08192v1); see [[FlashAttention]] and [[PagedAttention]]).

#### **Rejection Sampling Kernels**

vLLM's sampler is four Triton kernels, each launched with **one program per request** ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py)):

| Kernel | Grid | Job |
|---|---|---|
| `rejection_greedy_sample_kernel` | `(batch_size,)` | Compare drafts with target argmax; write until the first mismatch; append bonus if none |
| `sample_recovered_tokens_kernel` | `(batch_size, max_spec_len)` | For every drafted position, precompute the replacement token from $\max(0,p-q)$ with the exponential race |
| `rejection_random_sample_kernel` | `(batch_size,)` | Walk drafts, accept if $p/q \ge u$, else write the recovered token and stop; bonus if all accepted |
| `expand_kernel` | `(batch_size,)` | Broadcast per-request values (such as temperature) to per-token rows |

The heart of the random kernel (condensed slightly; the draft-probability load is an `if` in the source):

```python
rejected = False
for pos in range(num_draft_tokens):
    if not rejected:
        draft_token_id = tl.load(draft_token_ids_ptr + start_idx + pos)
        draft_prob = 1 if NO_DRAFT_PROBS else tl.load(
            draft_probs_ptr + (start_idx + pos) * vocab_size + draft_token_id)
        target_prob = tl.load(
            target_probs_ptr + (start_idx + pos) * vocab_size + draft_token_id)
        uniform_prob = tl.load(uniform_probs_ptr + start_idx + pos)
        if draft_prob > 0 and target_prob / draft_prob >= uniform_prob:
            token_id = draft_token_id                      # accept
        else:
            rejected = True                                # reject, stop here
            token_id = tl.load(recovered_token_ids_ptr + start_idx + pos)
        tl.store(output_token_ids_ptr + req_idx * (max_spec_len + 1) + pos, token_id)
```

- **Lines 1 to 3:** a scalar loop over this request's drafts; once rejected, later positions are skipped (the output keeps its `-1` placeholders).
- **Lines 4 to 7:** two scalar gathers out of the `[num_tokens, vocab]` probability tables: $q(x)$ and $p(x)$ for the drafted token only. N-gram drafters have no $q$, so it is treated as 1 (a one-hot draft).
- **Line 8:** the pre-generated uniform for this position; per-request generators fill these slices so seeded requests stay reproducible.
- **Lines 9 to 13:** the acceptance test. A zero draft probability is treated as a rejection to avoid a NaN.
- **Line 14:** write into this request's row of the `[B, k+1]` output.

Design points worth noticing:

- **The work is tiny and serial on purpose.** At most $k$ iterations of scalar loads per request; the only full-vocabulary work is in the recovered-token kernel, which runs in parallel over `(request, position)` and is wasted for positions that end up accepted. Trading a little waste for no dependency between kernels keeps the step a fixed sequence of launches that a CUDA graph can capture.
- **One exponential vector per request, not per position.** The code creates "only one distribution for each request" and reuses it for every position. That is safe because a request uses at most one recovered token: the one at its first rejection.
- **No normalization.** The recovered kernel computes `argmax(max(p - q, 0) / q_exp)` directly; the comment notes that dividing by the sum is unnecessary for an argmax.
- **Greedy and random requests share a batch.** Each kernel early-exits for requests of the other kind, using a per-request `is_greedy` flag.

FlashInfer packages the chain case as one fused call, `chain_speculative_sampling(draft_probs, draft_token_ids, target_probs, ...)`, with `target_probs` shaped `(batch, k+1, vocab)` so the bonus position is included. It can also report, per request, how many drafts *would* pass if each were tested independently (a measure of draft quality) separately from how many were actually emitted, and it takes `seed` and `offset` as tensors "for CUDA graph compatibility" ([FlashInfer docs](https://docs.flashinfer.ai/generated/flashinfer.sampling.chain_speculative_sampling.html)). SGLang's EAGLE path verifies trees with arrays `retrieve_index`, `retrieve_next_token` and `retrieve_next_sibling` that let a kernel walk the tree as linked lists of first-child and next-sibling ([DeepWiki on SGLang](https://deepwiki.com/sgl-project/sglang/12.1-eagle-algorithm-and-architecture)).

Trees under sampling are harder than chains: the rule must be applied child by child with the residual distribution updated after each rejected sibling (Meta calls its version multi-round speculative sampling) ([Meta](https://arxiv.org/html/2508.08192v1)). Some engines therefore ship tree modes as greedy-only: TensorRT-LLM's MTP-Eagle dynamic tree "supports greedy decoding only" ([TRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html)).

#### **Relaxed Acceptance**

TensorRT-LLM offers a lossy variant for DeepSeek-R1: instead of requiring the draft to equal the target's top-1, take the target's top-$N$ candidates, drop those whose probability is below the top-1 probability minus $\delta$, and accept the draft if it matches any survivor. It applies only in the thinking phase. On DeepSeek-R1-FP4 on a B200 node at batch 1, MTP with 3 draft tokens gave 2.16x over no MTP, and relaxed acceptance (`--relaxed_topk 10 --relaxed_delta 0.6`) raised that to 2.33x with what the authors call "a slight accuracy drop" ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)). For the kernel it is just a top-$N$ plus a threshold before the comparison; for the user it means the output is no longer the target's distribution.

#### **MTP Heads as One-Model Drafters**

DeepSeek-V3's MTP module is a Transformer block that shares the main model's embedding and output head ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)). TensorRT-LLM runs it two ways ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)):

- **MTP Vanilla:** one MTP module per draft position, each with its own KV cache. It keeps the past $K$ input IDs and hidden states per request so the first module can restart when fewer than $K$ drafts were accepted.
- **MTP Eagle:** reuse the single shipped module $K$ times with one KV cache, chain-only. This is the default for DeepSeek-V3 and R1, whose checkpoints contain one module.

Everything except KV-cache rewind runs inside the model engine's forward function, so verification and drafting are captured in **one CUDA graph** and work with the overlap scheduler. CUDA graphs alone gave 7.22x average speedup in that min-latency setup, which shows how launch-bound a batch-1 speculative step is (see [[Kernel Launch Internals and Launch Overhead]] and [[Megakernels]]). By late 2026 TensorRT-LLM also does "draft row picking": on the first draft step of MTP-Eagle and single-layer EAGLE 3, attention runs on every input row but norms and MLP/MoE run on only one row per request, since only the last accepted token's output feeds the next draft ([TRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html)).

#### **Committing State After Verification**

| State kind | What rejection leaves behind | How engines undo it |
|---|---|---|
| Paged KV, chain | K/V for rejected positions at the tail | Move the sequence-length pointer back; the slots are overwritten next step |
| Paged KV, tree | K/V for every branch, interleaved in slot order | Copy the accepted path's entries into contiguous slots (or write back only the accepted path, as Meta does); free the rest |
| Drafter KV and hidden state | Draft state for tokens the target rejected | Meta resyncs the draft cache from only the last accepted token and its hidden state, which it calls "sufficient" ([Meta](https://arxiv.org/html/2508.08192v1)) |
| SSM / linear-attention state | A state that already absorbed rejected tokens; not invertible | Snapshot the state after every draft position, or cache inputs and replay (below) |
| Compressed attention (DeepSeek-V4 CSA/HCA) | Compressed blocks built across positions; branches diverge after a split | Branch states in a scratch pad, then refresh only the accepted path ([Liu and Li](https://arxiv.org/pdf/2609.24698)) |

**Recurrent state is the hard case** (covered in depth in [[Recurrent State Rollback in Hybrid Model Serving]]). For Mamba-2 or Gated DeltaNet layers (see [[State Space Models]]) the state is a lossy summary; you cannot subtract a token back out. The common workaround, used in vLLM, writes a separate state snapshot per draft token, so state traffic grows by $T\times$ for a window of $T$, and the verify loop over drafts is serial. ReplaySSM (Jun 2026) caches the small per-step *inputs* instead (for Mamba-2 the per-step $(v, \Delta, k)$ plus decay factors; for GDN $u = \beta(v - Sk)$ with $k$ and the gate) in a ring buffer, reconstructs outputs from a checkpoint plus the buffer, and flushes the state only when the buffer fills. Rollback becomes a ring-buffer pointer move, and verification becomes a chunked, causally masked matmul (one $T \times T$ triangular solve for GDN) instead of a serial loop. It runs under CUDA graphs with a device-side commit kernel that avoids host syncs. Reported: with window 4, NVFP4 on B300, 1.87x to 1.96x over vLLM standard decoding and up to 2.14x over vLLM's existing speculative path, which itself fell below standard decoding at serving batch sizes; on Qwen3.5-122B at $T = 6$ the baseline speculative SSM kernel cost 4.85x the standard kernel versus 1.27x to 1.72x for ReplaySSM ([ReplaySSM blog](https://tridao.me/blog/2026/replayssm/), [paper](https://arxiv.org/pdf/2610.13778)).

Trees on hybrid models need one state per *path*. LumoTree (2026, single author, small study) gives each GPU program one (path, head, value tile), keeps the state tile on chip across the path's sequential updates, discards branch states after verification and replays only the accepted path into the persistent state; it reports the GDN component dropping from 32.41 ms to 17.69 ms in graph mode on a GB10 ([LumoTree](https://arxiv.org/pdf/2609.23900)).

#### **Ragged Acceptance and Batch Planning**

With per-position acceptance probability $\alpha$ and draft length $k$, a request emits $n$ tokens with probability $\alpha^{n-1}(1-\alpha)$ for $n \le k$ and $\alpha^k$ for $n = k+1$ (the chain model behind [Leviathan et al.](https://arxiv.org/abs/2211.17192)'s expected-tokens formula $\frac{1-\alpha^{k+1}}{1-\alpha}$).

**Worked example**, $\alpha = 0.7$, $k = 3$: mean $(1 - 0.7^4)/0.3 \approx 2.53$ tokens per step, but the spread is wide:

```mermaid
xychart-beta
    title "Tokens emitted per request per step (alpha = 0.7, k = 3)"
    x-axis "Tokens emitted" [1, 2, 3, 4]
    y-axis "Probability" 0 --> 0.4
    bar [0.30, 0.21, 0.147, 0.343]
```

Under that idealized independent-acceptance model, a batch of 64 requests gains about 162 tokens per step with a standard deviation near 10. Real acceptance is correlated within a request (code is easy, prose is hard), so the spread is larger. What breaks:

- **Static shapes.** [[CUDA Graphs]] are captured per shape. With a fixed draft length the *verify* batch is still $B(k+1)$, but the drafter's next input (accepted tokens and their hidden states) is ragged, so SGLang has a separate draft-extend graph runner for it and TensorRT-LLM's MTP Vanilla keeps per-request history buffers ([DeepWiki on SGLang](https://deepwiki.com/sgl-project/sglang/12.1-eagle-algorithm-and-architecture), [TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)). Once verify length varies per request too, vLLM captures decode graphs with `max_query_len = k + 1` and raises `max_cudagraph_capture_size` to $(k+1) \times$ `max_num_seqs`; inside graphs cost is a staircase (121 tokens run the 128-token graph), and past the capture limit it jumps ([vLLM blog](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)).
- **Host overlap.** An engine that schedules step $n+1$ on the CPU while the GPU runs step $n$ does not yet know how many tokens step $n$ accepted. Either it waits (a sync every step) or the bookkeeping that depends on the count runs on the GPU. Meta found and removed such syncs: one removal saved 0.4 ms per token, all removals 8% to 12% of inter-token time ([Meta](https://arxiv.org/html/2508.08192v1)); see [[LLM Serving Frontend Overheads on the Host]] for vLLM's device-side preparation.
- **Budget decisions.** TensorRT-LLM's `draft_len_schedule` maps batch size to draft length (for example `{4: 3, 8: 2}` means 3 drafts up to batch 4, 2 up to batch 8, none above) and merges its keys into the CUDA graph batch sizes ([TRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html)). vLLM's adaptive verification picks a global top-$B$ over per-position survival scores, sizing $B$ on the CPU from one-step-old confidences while the per-request slot allocation runs on the GPU in `torch.compile`d Triton that never reads back to the host ([vLLM blog](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)).
- **Performance prediction.** Because step time depends on how many tokens were accepted, models of serving are off: Frontier reports an analytical MTP model off by 27.2% to 66.6%, with the wrong trend on 4 of 5 low-acceptance batches ([Frontier](https://arxiv.org/html/2605.21312v2); see [[LLM Inference Performance Simulators]]).

```mermaid
sequenceDiagram
    participant CPU as Host scheduler
    participant GPU as GPU stream
    CPU->>GPU: launch step n (draft, verify, sample) as one graph
    Note over GPU: accepted counts exist only in device memory
    CPU->>CPU: schedule step n+1 using step n-1 counts (stale)
    GPU->>GPU: device-side prep kernels read step n counts
    CPU->>GPU: launch step n+1
    GPU-->>CPU: copy emitted tokens back asynchronously
```

## ***Where It Is Now***
---
*As of December 2026 every major engine runs drafting, verification and sampling on device, usually inside CUDA graphs. The active work is on making verification length adapt per request without leaving the graph, and on state that cannot be rolled back by moving a pointer.*

| Engine or library | Verify attention | Acceptance | Notable late-2026 detail | Source |
|---|---|---|---|---|
| vLLM | Chains through the normal backends; trees through `TreeAttentionBackend` (Triton unified attention with `qq_bias`) | Triton rejection sampler (greedy, random, recovered, expand) | Adaptive verification with ragged verify batches in FULL varlen graphs; needs backends with `AttentionCGSupport.ALWAYS` and disables output logprobs | [source](https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py), [blog, Aug 2026](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification) |
| TensorRT-LLM | One-model only; FlashMLA (Hopper) and TRT-LLM kernels (Blackwell) for MTP; DFlash backends `TRTLLM` (SM100/SM103) and `FA4` (SM90) | Graphs captured per sampling variant (`greedy`, `advanced`, `temperature_only`) | Dynamic trees for EAGLE 3 and MTP-Eagle, not for sliding-window or MLA models; MTP-Eagle dynamic tree greedy-only | [docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html) |
| SGLang | Custom masks for EAGLE trees | Tree walk via first-child and next-sibling arrays | Tree speculation on DeepSeek-V4-Flash: accepted length 2.83 to 3.41 vs 2.39 to 2.84 for chains at depth 8, up to about 18.5% decode throughput | [DeepWiki](https://deepwiki.com/sgl-project/sglang/12.1-eagle-algorithm-and-architecture), [Liu and Li, Sep 2026](https://arxiv.org/pdf/2609.24698) |
| FlashInfer | Custom/packed masks in prefill; XQA decode with `q_seq_len` and mask | `chain_speculative_sampling` with tensor seeds for graphs | Building blocks other engines call into | [prefill docs](https://docs.flashinfer.ai/api/prefill.html), [PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105), [sampling docs](https://docs.flashinfer.ai/generated/flashinfer.sampling.chain_speculative_sampling.html) |
| Meta (in-house, 2025) | Prefix/tree split, xFormers merge; Triton split-K, FA3 or CK by heuristic | Multi-round speculative sampling, `torch.compile` (1.5x) | About 4 ms per token for Llama 4 Maverick at batch 1 on 8 H100s; 1.4x to 2.0x at large batch | [Meta](https://arxiv.org/html/2508.08192v1) |

Research threads in 2026:

- **Serving-aware tree sizes.** AdaTree (Seoul National University) grows the draft tree level by level while estimated throughput (accepted tokens over predicted draft plus verify time, with time predicted by XGBoost from batch size and context) still rises; it reports up to 1.8x over the better baseline on Qwen3-8B on an RTX Pro 6000 Blackwell, and confirms that the best tree shrinks as batch grows ([AdaTree](https://arxiv.org/pdf/2611.38572)).
- **Rollback-free recurrent layers.** ReplaySSM and LumoTree, above.
- **Compressed and sparse attention.** DeepSeek-V4's online compression makes the cached state depend on the branch, which turned tree support into a state-management problem rather than a mask problem ([Liu and Li](https://arxiv.org/pdf/2609.24698)).

## ***Trade-offs & Open Problems***
---
*Most choices trade a little wasted work for fixed shapes and no host syncs. The open problems are where that trade stops working: large batches, non-invertible state, and sampled (not greedy) trees.*

| Choice | Buys | Costs |
|---|---|---|
| Full custom mask | One generic kernel for any tree | Mask bytes scale with context length; mask buffers sized for the worst case under graphs |
| Tree-only bias or prefix/tree split | Prefix pass stays mask-free and fast | Static tree shape (vLLM) or two passes plus a merge (Meta) |
| Precomputing recovered tokens for every position | No dependency between sampling kernels; graph-friendly | Full-vocabulary work for positions that end up accepted |
| One CUDA graph for draft, verify and sample | Removes launch overhead (7.22x in TRT-LLM's batch-1 case) | Every variable shape must be padded or captured; graph memory grows with $(k+1) \times$ max batch |
| Per-draft SSM snapshots | Simple, exact rollback | $T\times$ state traffic; can make speculation slower than none at serving batch sizes ([ReplaySSM](https://tridao.me/blog/2026/replayssm/)) |
| Relaxed acceptance | 2.16x to 2.33x on DeepSeek-R1 at batch 1 | Output no longer exactly the target's distribution |

Open problems:

- **Sampled trees at speed.** Greedy tree verification is a comparison; exact sampled verification over trees needs per-sibling residual updates, and several engine modes remain greedy-only ([TRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html)).
- **Ragged everything inside graphs.** vLLM's adaptive verification works only where attention backends support full varlen graphs, and rejects the mode elsewhere rather than degrading ([vLLM blog](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)).
- **Bit-exactness.** Verifying $k+1$ tokens changes the batch shape the target sees, so its logits can differ in the last bits from plain decoding; see [[Deterministic and Batch-Invariant Kernels]] for why and for LLM-42, which turns the same draft-and-verify idea into a determinism tool.
- **Grammar masks per draft position.** Structured output multiplies mask rows by $k+1$ and needs the grammar rolled back too; see [[Grammar-Constrained Decoding Kernels]].
- **Scheduling with speculation.** Schedulers that multiplex prefill and decode on one GPU still model decode as one token per step; see [[Prefill-Decode Multiplexing on One GPU]].

## ***Resources***
---
*Read the vLLM rejection sampler source for the sampling kernels (it is short), the TensorRT-LLM MTP blog for one-model engines, Meta's paper for tree attention and sync removal at production scale, and the ReplaySSM post for the hybrid-model problem.*

**Code and docs**
- [vLLM `rejection_sampler.py` (v0.15.0)](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/sample/rejection_sampler.py): the four Triton kernels.
- [vLLM `tree_attn.py` (v0.14.1)](https://raw.githubusercontent.com/vllm-project/vllm/v0.14.1/vllm/v1/attention/backends/tree_attn.py): tree bias construction and `qq_bias`.
- [FlashInfer `chain_speculative_sampling`](https://docs.flashinfer.ai/generated/flashinfer.sampling.chain_speculative_sampling.html) and [FlashInfer prefill API (custom masks)](https://docs.flashinfer.ai/api/prefill.html).
- [FlashInfer PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105): multi-token XQA decode with a mask for speculative decoding.
- [TensorRT-LLM speculative decoding docs](https://nvidia.github.io/TensorRT-LLM/latest/features/speculative-decoding.html): one-model execution, graph variants, `draft_len_schedule`, dynamic trees.
- [SGLang EAGLE architecture (DeepWiki)](https://deepwiki.com/sgl-project/sglang/12.1-eagle-algorithm-and-architecture): verify-input arrays and graph runners.

**Posts**
- [DeepSeek R1 MTP Implementation and Optimization](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html): NVIDIA TensorRT-LLM team, 2025.
- [ReplaySSM: Cache SSM Inputs, Not State](https://tridao.me/blog/2026/replayssm/): Tri Dao's blog, Jun 2026 ([paper](https://arxiv.org/pdf/2610.13778)).
- [Adaptive Verification in vLLM](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification): Lucas Wilkinson (Red Hat) and Benjamin Chislett (NVIDIA), Aug 2026.

**Papers**
- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192): Leviathan, Kalman, Matias, 2022.
- [Accelerating LLM Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318): Chen et al. (DeepMind), 2023.
- [SpecInfer](https://arxiv.org/abs/2305.09781): Miao et al., 2023. Token trees and tree-based parallel verification.
- [Medusa](https://arxiv.org/abs/2401.10774): Cai et al., 2024. Tree attention with static trees.
- [FlashInfer](https://arxiv.org/html/2501.01005v2): Ye et al., MLSys 2025. Block-sparse and custom-mask attention templates.
- [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437): DeepSeek, 2024. The MTP module.
- [Efficient Speculative Decoding for Llama at Scale](https://arxiv.org/html/2508.08192v1): Meta, Sep 2025.
- [Adapting Tree-Structured Speculative Decoding to DeepSeek-V4](https://arxiv.org/pdf/2609.24698): Liu and Li (Baidu), Sep 2026.
- [LumoTree](https://arxiv.org/pdf/2609.23900): Ma, 2026. Path-parallel tree verification for hybrid models.
- [AdaTree](https://arxiv.org/pdf/2611.38572): Cha, Lee, Sim (SNU), 2026. Serving-aware tree sizing.
- [Frontier](https://arxiv.org/html/2605.21312v2): CUHK, 2026. Simulator errors for speculative serving.

## ***Related Notes***
---
*The algorithm lives in the AI & ML area; the neighbouring GPU notes cover the sampling, attention, graph and scheduling pieces this note builds on.*

- [[Speculative Decoding]] — The algorithm, drafter families and serving results; this note covers the kernels underneath.
- [[Multi-Token Prediction]] — The training objective behind built-in MTP drafters.
- [[Top-k and Sampling Kernels]] — The exponential race and the sampling kernels that verification extends.
- [[FlashAttention]] — Split-K style merging and the FA3 kernels used for larger trees.
- [[PagedAttention]] — Paged KV blocks that tree tokens must not straddle.
- [[KV Cache]] — What gets rolled back when drafts are rejected.
- [[CUDA Graphs]] — Why fixed shapes and ragged acceptance collide.
- [[Kernel Launch Internals and Launch Overhead]] — Why batch-1 speculative steps are launch-bound.
- [[Megakernels]] — Another answer to launch overhead in speculative decode loops.
- [[Roofline Model and Arithmetic Intensity]] — Why verifying several tokens costs about one step until the ridge point.
- [[Grouped GEMM and Ragged Batches]] — The same CSR-style offsets used for flattened drafts.
- [[Parallel Reduction and Scan]] — The argmax reduction inside the recovered-token kernel.
- [[Triton]] — The language vLLM's sampler and tree attention are written in.
- [[State Space Models]] — Recurrent state that cannot be rolled back by moving a pointer.
- [[Recurrent State Rollback in Hybrid Model Serving]] — Snapshots, lazy recompute and ReplaySSM input replay for Mamba-2, GDN and KDA layers.
- [[Sparse Attention]] — Compressed and sparse attention that complicate tree verification on DeepSeek-V4.
- [[Grammar-Constrained Decoding Kernels]] — Masks per draft position and grammar rollback.
- [[LLM Serving Frontend Overheads on the Host]] — Device-side preparation that keeps speculation compatible with async scheduling.
- [[LLM Inference Performance Simulators]] — Why variable acceptance is hard to model.
- [[Deterministic and Batch-Invariant Kernels]] — Logit differences between verify and plain decode, and LLM-42.
- [[Prefill-Decode Multiplexing on One GPU]] — Schedulers that do not yet model speculative steps.
- [[Multi-Token Decode Attention Kernels]] — Decode kernels that take $k+1$ query rows per request: GQA packing, split-KV and MLA.
- [[Attention State Merging and Cascade Attention]] — The log-sum-exp merge, its numerics, and prefix/suffix cascades in vLLM and SGLang.
