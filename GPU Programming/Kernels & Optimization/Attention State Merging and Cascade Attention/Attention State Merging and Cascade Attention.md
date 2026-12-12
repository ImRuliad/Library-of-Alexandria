---
tags:
  - gpu-programming
  - kernels-and-optimization
  - attention
  - llm-inference
  - shared-prefix
  - cascade-attention
  - numerics
status: complete
sources:
  - https://docs.flashinfer.ai/tutorials/recursive_attention.html
  - https://docs.flashinfer.ai/api/cascade.html
  - https://flashinfer.ai/2024/02/02/cascade-inference.html
  - https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/include/flashinfer/attention/cascade.cuh
  - https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/include/flashinfer/attention/state.cuh
  - https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py
  - https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/prefill.py
  - https://arxiv.org/html/2501.01005v2
  - https://arxiv.org/html/2402.05099v2
  - https://arxiv.org/abs/2402.15220v4
  - https://arxiv.org/pdf/2403.08845
  - https://arxiv.org/html/2404.00242v4
  - https://arxiv.org/pdf/2505.17694v1
  - https://arxiv.org/pdf/2611.22309
  - https://arxiv.org/html/2508.08192v1
  - https://crfm.stanford.edu/2023/10/12/flashdecoding.html
  - https://arxiv.org/pdf/1805.02867
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.30.0/vllm/v1/attention/backends/flash_attn.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/vllm/v1/attention/ops/merge_attn_states.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/csrc/attention/merge_attn_states.cu
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/vllm/v1/worker/gpu_model_runner.py
  - https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py
  - https://github.com/vllm-project/vllm/releases/tag/v0.32.0
  - https://github.com/vllm-project/vllm/pull/61126
  - https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/srt/layers/attention/flashattention_backend.py
  - https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/kernels/ops/attention/suffix_attention_merge.py
  - https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/kernels/ops/attention/beam_shared_context.py
  - https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/srt/layers/attention/merge_state.py
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/csrc/flash_attn/src/softmax.h
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/softmax.h
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp
  - https://arxiv.org/abs/2407.21783
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Attention State|The Attention State]]
    - [[#The Merge Operator|The Merge Operator]]
    - [[#Why Sharing a Prefix Changes the Roofline|Why Sharing a Prefix Changes the Roofline]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Merge Kernel Line by Line|A Merge Kernel Line by Line]]
    - [[#Two-Level Cascade - Prefix Pass, Suffix Pass, Merge|Two-Level Cascade - Prefix Pass, Suffix Pass, Merge]]
    - [[#Multi-Level and Tree Cascades|Multi-Level and Tree Cascades]]
    - [[#When to Cascade - vLLM's Wave Model|When to Cascade - vLLM's Wave Model]]
    - [[#Numerics of the Merge|Numerics of the Merge]]
    - [[#Empty States, Infinities and Sinks|Empty States, Infinities and Sinks]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Attention over a set of keys can be computed in pieces and glued back together exactly, as long as each piece keeps its output and one extra number, its log-sum-exp. That one operation underlies split-KV decode, chunked prefill, context parallelism and "cascade" attention, which reads a prefix shared by many requests once instead of once per request.*

- **An attention state is a pair $(o, s)$:** the softmax-weighted output over some keys and the log of its softmax denominator. Two states over disjoint key sets merge into the state over their union with a weighted average; the operation is associative and commutative ([FlashInfer tutorial](https://docs.flashinfer.ai/tutorials/recursive_attention.html)).
- **Cascade attention** splits each request's keys into a shared prefix and a private suffix. All requests' queries hit the prefix in one batched, prefill-style pass (matrix-matrix, tensor cores, prefix read once), each request hits its own suffix with a decode pass, and a merge kernel combines the two ([FlashInfer blog](https://flashinfer.ai/2024/02/02/cascade-inference.html), [Hydragen](https://arxiv.org/html/2402.05099v2)).
- **The wins are large but narrow:** up to 31x on the attention kernel for a 32k shared prompt at batch ≥ 128 (FlashInfer, H100), up to 32x end-to-end throughput (Hydragen, CodeLlama-13B), but little or nothing for short prefixes, small batches or long private suffixes.
- **Late 2026:** vLLM removed its cascade path in v0.32.0 (Oct 2026) as rarely used and bug-prone, while keeping the merge kernel for chunked prefill and MLA; SGLang uses prefix/suffix cascades for speculative tree verification and wide-beam decoding; FlashInfer keeps a multi-level cascade wrapper.
- **The numerics are easy to get wrong in three ways:** mixing base-2 and natural-log LSEs (FlashInfer vs FlashAttention), storing intermediate merges in BF16, and the conventions for empty states ($-\infty$, and FlashAttention-2's $+\infty$).

## ***The Problem***
---
*Serving engines store a shared prompt once (prefix caching) but standard decode kernels still read it once per request. Memory capacity was solved; memory bandwidth was not.*

Many workloads fan out from one prompt: a long system prompt shared by every chat, few-shot examples, a document asked many questions, $n$ parallel samples for self-consistency or best-of-$n$, a beam search, a speculative draft tree. [[PagedAttention]] and radix-tree prefix caches already store the shared prefix's [[KV Cache]] once. FlashInfer's 2024 post put the gap plainly: the "default PageAttention implementation do not optimize KV-Cache access to the shared prompt" ([FlashInfer blog](https://flashinfer.ai/2024/02/02/cascade-inference.html)).

The reason is the decode kernel's shape. In decode each request contributes one query row per head (or a GQA group of rows), and the kernel parallelizes over requests. Each request's CTAs stream that request's keys through their own shared memory, so 64 requests sharing an 8k-token prefix read that prefix 64 times. Some of the rereads may hit L2, but a decode kernel gives no guarantee that the CTAs touching the same page run at the same time, and FlashInfer notes decode kernels "usually can only reach KV-Cache through L2 cache or global memory" while multi-query kernels can stage it in shared memory or registers once and reuse it ([FlashInfer blog](https://flashinfer.ai/2024/02/02/cascade-inference.html)).

So the question is how to compute exact attention over "shared prefix + private suffix" with a kernel that treats the prefix as one big batch of queries against one set of keys. The answer is to compute the two parts separately and merge them, which needs a way to merge partial softmaxes exactly.

## ***Foundations***
---
*Softmax over a union of key sets is recoverable from softmaxes over the pieces, if each piece keeps its normalizer. That is the same fact that makes online softmax and FlashAttention work, applied between kernels instead of inside one.*

#### **The Attention State**

For a query $q$ and keys $k_i$ with scores $s_i = q \cdot k_i / \sqrt{d}$, FlashInfer defines, for any set of key indices $I$ ([FlashInfer tutorial](https://docs.flashinfer.ai/tutorials/recursive_attention.html)):

$$
s(I) = \log \sum_{i \in I} e^{s_i}, \qquad v(I) = \frac{\sum_{i \in I} e^{s_i}\, v_i}{e^{s(I)}} = \sum_{i \in I} \operatorname{softmax}_I(s_i)\, v_i
$$

In plain words: $v(I)$ is the ordinary attention output if the query could only see the keys in $I$, and $s(I)$ (the log-sum-exp, LSE) records how much total softmax "mass" those keys carry. The pair $(v(I), s(I))$ is the **attention state**. FlashAttention already writes the LSE of each row for its backward pass, so every modern attention kernel can return a state, not just an output (see [[FlashAttention]]).

#### **The Merge Operator**

For disjoint $I$ and $J$:

$$
v(I \cup J) = \frac{e^{s(I)}\, v(I) + e^{s(J)}\, v(J)}{e^{s(I)} + e^{s(J)}}, \qquad s(I \cup J) = \log\left(e^{s(I)} + e^{s(J)}\right)
$$

Plain reading: weight each partial output by its share of the total mass. The $n$-ary form is a softmax over the parts' LSEs used as weights on their outputs. FlashInfer states the operator is commutative and associative, so "the final outcome is mathematically equivalent" whichever order the parts are merged in ([FlashInfer tutorial](https://docs.flashinfer.ai/tutorials/recursive_attention.html); the FlashInfer paper calls it the standard reduction, "analogous to summation in GEMM", [arXiv 2501.01005](https://arxiv.org/html/2501.01005v2)). In real arithmetic, that is; see [[#Numerics of the Merge|Numerics of the Merge]] for floating point.

Implementations subtract the larger LSE before exponentiating, exactly as a softmax subtracts its max:

$$
m = \max(s_a, s_b), \quad w_a = e^{s_a - m}, \quad w_b = e^{s_b - m}, \quad v = \frac{w_a v_a + w_b v_b}{w_a + w_b}, \quad s = m + \log(w_a + w_b)
$$

**Worked example.** Split A has $s_a = 10$, split B has $s_b = 9$. Then $w_a = 1$, $w_b = e^{-1} = 0.368$, so the output is $0.731\, v_a + 0.269\, v_b$ and $s = 10 + \log 1.368 = 10.313$. If a kernel that expects base-2 LSEs were handed these natural-log values, it would compute $2^{10}/(2^{10}+2^{9}) = 0.667$ for A instead of $0.731$: a silent, plausible-looking wrong answer (this note's arithmetic; why it matters is in [[#Numerics of the Merge|Numerics of the Merge]]).

#### **Why Sharing a Prefix Changes the Roofline**

Take Llama-3-8B: 32 layers, 32 query heads, 8 KV heads, head dimension 128 ([Llama 3 paper](https://arxiv.org/abs/2407.21783)), so the GQA group is $g = 4$. A BF16 KV cache costs $2 \times 8 \times 128 \times 2 = 4096$ bytes per token per layer.

**Arithmetic intensity.** Per key position and KV head, the kernel loads $2 \times 128 \times 2 = 512$ bytes (K and V) and does $2 \cdot 128 + 2 \cdot 128 = 512$ FLOPs per query row (QK dot product and PV accumulation). With $r$ query rows sharing those bytes:

$$
I = \frac{512\, r}{512} = r \ \text{FLOP/byte}
$$

Decode has $r = g = 4$, so $I = 4$. The cascade's prefix pass stacks every request's group onto the shared keys: at batch $B = 64$, $r = 256$, so $I = 256$. An H100 SXM has about 989 dense BF16 TFLOPS and 3.35 TB/s ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), a ridge point near 295 FLOP/byte. Decode sits 70x left of the ridge; the prefix pass sits just below it, where [[Tensor Cores]] matter (see [[Roofline Model and Arithmetic Intensity]]). This is Hydragen's phrase: inter-sequence batching "replaces many matrix-vector products with fewer matrix-matrix products" ([Hydragen](https://arxiv.org/html/2402.05099v2)).

**Bytes per decode step.** Batch 64, shared prefix 8,192 tokens, private suffix 256 tokens each:

| | Per layer | 32 layers | At 3.35 TB/s |
|---|---|---|---|
| Per-request decode | $64 \times 8448 \times 4096 = 2.21$ GB | 70.9 GB | 21.2 ms |
| Cascade | $(8192 + 64 \times 256) \times 4096 = 0.101$ GB | 3.22 GB | 0.96 ms |

The cascade moves 22x fewer DRAM bytes. Treat that as an upper bound on the attention saving: one layer's prefix (33.5 MB) fits in H100's 50 MB L2, so a real per-request kernel gets some L2 hits, and the cascade adds a merge pass (this note's arithmetic; see [[GPU Memory Hierarchy]]).

## ***How We Got Here***
---
*The merge was born inside FlashAttention, moved between kernels with Flash-Decoding, and became a serving feature in early 2024 when four groups independently aimed it at shared prefixes.*

```mermaid
timeline
    title Attention state merging
    2018 : Online softmax - mergeable (max, sum) pairs
    2022 : FlashAttention keeps one LSE per row
    2023 : Flash-Decoding merges split-KV partials
    2024 : FlashInfer cascade, Hydragen, ChunkAttention, Bifurcated attention, DeFT
    2025 : FlashInfer paper - attention states as the reduction; FlashForge prefix trees; Meta prefix-tree split
    2026 : vLLM drops cascade (v0.32.0); SGLang cascades for tree verify and wide beams
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| 2018 | Online softmax: running max and sum merge associatively | Softmax can be computed in pieces | [Milakov & Gimelshein](https://arxiv.org/pdf/1805.02867) |
| 2022-23 | FlashAttention stores $O$ and the row LSE | Every kernel can hand out a state | [[FlashAttention]] |
| Oct 2023 | Flash-Decoding: split the KV sequence, merge partials by LSE in a second kernel | First cross-kernel merge in mainstream use | [Dao et al.](https://crfm.stanford.edu/2023/10/12/flashdecoding.html) |
| Feb 2024 | FlashInfer cascade inference: multi-query kernel on the shared prefix, decode kernel on suffixes, merge; up to 31x over vLLM 0.2.6's PagedAttention kernel | Shared prefix read once | [FlashInfer blog](https://flashinfer.ai/2024/02/02/cascade-inference.html) |
| Feb 2024 | Hydragen: same decomposition, plus hierarchical sharing; up to 32x throughput | End-to-end evidence; tree of prefixes | [arXiv 2402.05099](https://arxiv.org/html/2402.05099v2) |
| Feb 2024 | ChunkAttention: prefix tree of KV chunks, two-phase partition; 3.2-4.8x kernel speedup for 1-4k system prompts | Prefix-aware KV layout | [arXiv 2402.15220](https://arxiv.org/abs/2402.15220v4) |
| Mar 2024 | Bifurcated attention (ICML 2024): split context and decode GEMMs, concatenate logits | Same IO saving without an LSE merge | [arXiv 2403.08845](https://arxiv.org/pdf/2403.08845) |
| 2024-25 | DeFT (ICLR 2025): KV-guided grouping and tree-topology-aware reduction; up to 3.59x attention vs Radix Attention | Trees, not just one prefix | [arXiv 2404.00242](https://arxiv.org/html/2404.00242v4) |
| 2025 | FlashInfer paper: attention states as the composition primitive; composable block-sparse formats | Cascade as a layout choice | [arXiv 2501.01005](https://arxiv.org/html/2501.01005v2) |
| 2025 | Meta's Llama speculative decoding: mask-free prefix pass + masked tree pass, merged | Merge used to avoid masks | [arXiv 2508.08192](https://arxiv.org/html/2508.08192v1) |
| 2025 | FlashForge: prefix tree with per-node query lists, workload balancing; 1.9x average over FlashDecoding (A100) | Many partially shared prefixes | [arXiv 2505.17694](https://arxiv.org/pdf/2505.17694v1) |
| Oct 2026 | vLLM PR #61126 removes cascade attention (v0.32.0) | Maintenance cost outweighed rare use | [PR #61126](https://github.com/vllm-project/vllm/pull/61126) |

## ***How It Works***
---
*Every implementation is the same three steps: compute states over disjoint key sets with whichever kernel suits each set, then merge. The engineering is in choosing the split, keeping the merge cheap and getting the edge cases right.*

#### **A Merge Kernel Line by Line**

FlashInfer's `MergeStateKernel` (main at `2b188b0`, read Dec 12, 2026), trimmed to its arithmetic ([cascade.cuh](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/include/flashinfer/attention/cascade.cuh)):

```cuda
float s_max = max(s_a_val, s_b_val);
s_a_val = math::ptx_exp2(max(s_a_val - s_max, -math::inf));
s_b_val = math::ptx_exp2(max(s_b_val - s_max, -math::inf));
float d_sum = s_a_val + s_b_val;
float a_scale = (d_sum > 0.f) ? s_a_val / d_sum : 0.f;
float b_scale = (d_sum > 0.f) ? s_b_val / d_sum : 0.f;
v_merged_vec[i] = a_scale * v_a_vec[i] + b_scale * v_b_vec[i];
s_merged[...] = math::ptx_log2(d_sum) + s_max;
```

- One CTA row (`blockIdx.x`) per query position, one `threadIdx.y` per head, `threadIdx.x` covering the head dimension in vectors; the kernel is a pure streaming op that reads two outputs and writes one.
- `s_max = max(...)`: the larger LSE, subtracted so the exponentials are at most 1.
- `ptx_exp2(max(x, -inf))`: base-2 exponentials, because FlashInfer's LSEs are base 2 (the header says "Both s_a and s_b are logsumexp values with base 2"). The `max(..., -inf)` turns the NaN from $(-\infty) - (-\infty)$ (two empty states) into $-\infty$, since CUDA's `fmaxf` returns the non-NaN operand; then $2^{-\infty} = 0$.
- `d_sum`, `a_scale`, `b_scale`: the two weights, guarded so that two empty states give zero output, not $0/0$.
- The output line is the weighted average, computed in FP32 after `cast_load` of FP16/BF16 inputs, then cast back on store.
- The new LSE is written in base 2 again, so merges can be chained.

The merge reads $2 \times$ and writes $1 \times$ the output size (plus LSEs): for 64 requests $\times$ 32 heads $\times$ 128 dims in BF16 that is 1.5 MB per layer, negligible next to the 101 MB of KV the example above reads.

#### **Two-Level Cascade - Prefix Pass, Suffix Pass, Merge**

```mermaid
flowchart LR
    Q["Queries of all B requests"] --> P["Prefix pass: one prefill-style call<br/>B·g rows vs shared prefix KV<br/>non-causal, tensor cores"]
    Q --> S["Suffix pass: batch decode<br/>each request vs its own pages<br/>causal"]
    P --> M["Merge kernel<br/>(o₁, lse₁) ⊕ (o₂, lse₂)"]
    S --> M
    M --> O["Output = exact attention<br/>over prefix + suffix"]
```

vLLM's implementation before removal (v0.30.0) shows the whole pattern in about 60 lines ([flash_attn.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.30.0/vllm/v1/attention/backends/flash_attn.py)):

1. **Prefix pass:** `flash_attn_varlen_func` with `cu_seqlens_q = cu_prefix_query_lens` (all queries as *one* sequence), `max_seqlen_k = common_prefix_len`, `causal=False`, `block_table=block_table[:1]` (the first request's pages, which hold the shared prefix), `return_softmax_lse=True`.
2. **Suffix pass:** the same function with per-request `cu_seqlens_q`, `block_table[:, num_common_kv_blocks:]` (each request's pages after the prefix), `causal=True`.
3. **Merge:** `merge_attn_states(output, prefix_output, prefix_lse, suffix_output, suffix_lse)`.

Two details: the prefix pass is non-causal because every query comes after every prefix key; and the prefix length must be a whole number of pages (`assert common_prefix_len % block_size == 0`), since the two passes address the cache by page. FlashInfer's `MultiLevelCascadeAttentionWrapper` does the same with one batch-prefill wrapper per level and `merge_state_in_place` ([cascade.py](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py)); the FlashInfer paper frames the shared prefix as a block-sparse row block with a larger block size (e.g. (3,1) so 3 queries share KV in shared memory) over the unchanged cache, with only index arrays recomputed ([arXiv 2501.01005](https://arxiv.org/html/2501.01005v2)).

Bifurcated attention reaches the same IO saving differently: it computes context and decode logits separately, concatenates them and runs one softmax, so no LSE crosses a kernel boundary; IO drops from roughly $gk \cdot b(m_c + m_d)$ to $gk \cdot (m_c + b\, m_d)$ ([Athiwaratkun et al.](https://arxiv.org/pdf/2403.08845)).

#### **Multi-Level and Tree Cascades**

Sharing is often hierarchical: a system prompt shared by everyone, a document shared by a few, a question per request. Each level is a disjoint key set, so the merge extends to any number of levels. Hydragen applied the decomposition at every node of a sharing tree; on APPS with 128 candidates per problem, two-level sharing cut evaluation time 18% at constant batch, 55% in total once the freed memory went to a bigger batch ([Hydragen](https://arxiv.org/html/2402.05099v2)). FlashInfer warns that "it's not always beneficial to increase the number of levels because of the overhead of merging attention results" ([cascade.py](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py)).

General trees make scheduling the hard part. DeFT flattens the tree's KV depth-first into even-sized blocks, groups each block with every query that sees it, carries a 64-bit causal mask, and finishes with a tree-aware reduction of the partial states; its "DeFT-Node" variant, one block per tree node, spent 82% of attention time below 5% SM utilization because node sizes vary ([DeFT](https://arxiv.org/html/2404.00242v4)). FlashForge splits KV nodes into subtasks under a profiled cost model, calls the exact division problem NP-hard, and reduces partial outputs along the tree ([FlashForge](https://arxiv.org/pdf/2505.17694v1)). The speculative-decoding version of the same idea is in [[Speculative Decoding Kernels and Verification]]: a mask-free pass over the long cached prefix, a tiny masked pass over the draft tree, then a merge.

#### **When to Cascade - vLLM's Wave Model**

Cascade competes with Flash-Decoding, which also fills the GPU by splitting the long KV sequence across CTAs (see [[Multi-Token Decode Attention Kernels]]). vLLM's `use_cascade_attention` (v0.30.0) first rejects prefixes under 256 tokens, fewer than 8 requests, ALiBi, sliding windows and decode context parallelism, then compares CTA waves, with 128x128 tiles assumed ([flash_attn.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.30.0/vllm/v1/attention/backends/flash_attn.py)):

$$
T_\text{cascade} = \left\lceil \frac{h_q \lceil B/128 \rceil}{\text{SMs}} \right\rceil \cdot n_\text{tiles}, \qquad
T_\text{FD} = \left\lceil \frac{B \cdot h_{kv} \cdot \lceil g/128 \rceil \cdot n_\text{tiles}}{\text{SMs}} \right\rceil
$$

where $n_\text{tiles} = \lceil \text{prefix}/128 \rceil$. Plain reading: the cascade runs $h_q$ CTAs (one per head, all requests' rows in one tile) that each walk the whole prefix; Flash-Decoding runs one CTA per (request, KV head, prefix tile) and finishes in however many waves those take.

**Worked example.** Llama-3-8B ($h_q = 32$, $h_{kv} = 8$, $g = 4$) on 132 SMs, prefix 8,192 tokens ($n_\text{tiles} = 64$):

- $B = 64$: $T_\text{cascade} = \lceil 32/132 \rceil \cdot 64 = 64$; $T_\text{FD} = \lceil 64 \cdot 8 \cdot 64 / 132 \rceil = 249$. Cascade.
- $B = 8$: $T_\text{cascade} = 64$; $T_\text{FD} = \lceil 4096/132 \rceil = 32$. Flash-Decoding.
- The crossover is $B = 17$ ($\lceil 8704/132 \rceil = 66 > 64$).

The model counts waves, not bytes, and its own comment calls it "very rough"; it ignores L2 reuse, the suffix pass and the merge. When Flash-Decoding would not be used anyway (MHA, or any request with more than one query token) vLLM chose cascade outright.

#### **Numerics of the Merge**

The merge is exact in real arithmetic but not in floating point, and three choices decide how far off it lands. This note's experiment: NumPy with FP32 arithmetic, one query against 32,768 random keys and values (head dim 128), split into $S$ equal parts, each part's output computed in FP32 and then optionally rounded to BF16 before merging; error is relative to an FP64 reference.

| Splits $S$ | Partials kept in | Sequential merges | Pairwise tree | One $n$-ary merge |
|---|---|---|---|---|
| 2 | FP32 | $8.6 \times 10^{-7}$ | same | same |
| 2 | BF16 | $2.1 \times 10^{-3}$ | same | same |
| 8 | BF16 | $4.4 \times 10^{-3}$ | n/a | $2.2 \times 10^{-3}$ |
| 64 | FP32 | $7.6 \times 10^{-7}$ | $6.9 \times 10^{-7}$ | $3.1 \times 10^{-7}$ |
| 64 | BF16 | $1.1 \times 10^{-2}$ | $4.4 \times 10^{-3}$ | $2.4 \times 10^{-3}$ |

For scale, rounding the exact output to BF16 once gives $1.5 \times 10^{-3}$. Readings:

- **The LSE is fine in FP32** (error $\le 6 \times 10^{-7}$ throughout); every library keeps it in FP32 ([FlashInfer cascade.py](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py) asks for float32 LSE tensors).
- **The error comes from rounding intermediate outputs.** A two-level cascade with BF16 partials costs little more than the final BF16 cast. A long chain of in-place merges into a BF16 buffer, which is what `merge_state_in_place` on a BF16 output does once per level, grows the error roughly with chain length; a tree or a single $n$-ary merge (FlashInfer's `merge_states`, the Flash-Decoding combine kernel) keeps it near one rounding. FlashAttention's split-KV path allocates its partial outputs (`out_accum`) and LSEs in FP32 in both FA2 and FA3 ([FA3 flash_api.cpp](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp); see [[Multi-Token Decode Attention Kernels]]).
- **Order still matters for bits.** Associativity holds in real numbers; in floating point, a different merge tree gives different low bits, so a reproducible engine fixes the split count and tree (vLLM forced `num_splits=1` in its cascade under `VLLM_BATCH_INVARIANT`; see [[Deterministic and Batch-Invariant Kernels]] and [[Reproducible Floating-Point Summation]]).
- **Bases must match.** FlashInfer kernels "write base-2 LSE"; FlashAttention writes natural-log LSE (`row_max * softmax_scale + __logf(sum)`). FlashInfer's prefill wrappers now take `lse_base="log2"` (default) or `"ln"` ("the `torch.logsumexp` convention that merge kernels written with `expf` consume"), and vLLM's FlashInfer backend converts with `log2_lse_to_ln` before its merge ([prefill.py](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/prefill.py), [FA2 softmax.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/csrc/flash_attn/src/softmax.h), [vLLM flashinfer.py](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)). The conversion is $\text{lse}_{\ln} = \text{lse}_2 \cdot \ln 2$. The worked example above shows the cost of forgetting it: 0.667 instead of 0.731.

#### **Empty States, Infinities and Sinks**

A part can be empty: a request with no prefix-cache hit in a chunked-prefill batch, a padded row, a ragged row of length zero. Its state should be output 0, LSE $-\infty$, and merging should leave the other part untouched. The conventions differ:

| Library | Empty-row LSE | Merge guard |
|---|---|---|
| FlashAttention-2 (non-split path) | $+\infty$ when the row sum is 0 or NaN; $-\infty$ in the split path | n/a |
| FlashAttention-3 | $-\infty$ | n/a |
| FlashInfer | $-\infty$ | `max(x, -inf)` drops NaN; `d_sum > 0` guard |
| vLLM `merge_attn_states` | maps any $\pm\infty$ to $-\infty$ | if both are $-\infty$, emit the prefix output (zeros) |

The $+\infty$ choice in FA2's non-split path makes the backward pass's $e^{s - \text{lse}}$ zero; fed to a merge, it would claim infinite mass. vLLM's CUDA merge kernel therefore treats any infinity as $-\infty$, with a comment that MLA chunked prefill produced $-\infty$ on both sides for requests with no prefix hit and "continuing the pipeline then yields NaN" ([merge_attn_states.cu](https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/csrc/attention/merge_attn_states.cu), [FA3 softmax.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/softmax.h)).

**Attention sinks** (a learned logit that adds to the denominator but has no value; see [[Attention Sinks and Gated Attention]]) must enter the softmax once. vLLM passed `s_aux` only to the prefix pass, with the comment that it "is incorporated into prefix_lse inside the GPU kernel, enabling its effect during the final attention merge" ([flash_attn.py v0.30.0](https://raw.githubusercontent.com/vllm-project/vllm/v0.30.0/vllm/v1/attention/backends/flash_attn.py)). Passing it to both passes would count it twice. Likewise any per-row constant in the logits (soft-capping is per element, so it is safe) has to be applied identically in every part, or the LSEs stop being comparable.

## ***Where It Is Now***
---
*As of December 2026, the merge is everywhere and cascade-as-a-default is nowhere: engines use the merge for chunked prefill, MLA, context parallelism and speculative trees, while dedicated shared-prefix cascades survive in FlashInfer and in SGLang's speculative and beam paths.*

- **vLLM removed cascade attention** in PR #61126, merged Oct 12, 2026 and shipped in v0.32.0. The stated reason: it "still costs a per-step scheduler scan, branches in the model runner and backends, and recurring bugs" while being opt-in, "already disabled for FlashInfer, and unsupported by most backends"; validation was correctness-only (GSM8K identical, 64 of 64 shared-prefix outputs matching) with no performance numbers. `--disable-cascade-attn` only warns until v0.33.0 ([PR #61126](https://github.com/vllm-project/vllm/pull/61126), [v0.32.0 release](https://github.com/vllm-project/vllm/releases/tag/v0.32.0)). The model runner keeps `cascade_attn_enabled = False` "for out-of-tree model runners" ([gpu_model_runner.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/vllm/v1/worker/gpu_model_runner.py)).
- **vLLM still merges states constantly.** `merge_attn_states` (CUDA, Triton fallback for FP8 inputs or odd head sizes, Torch on CPU) combines cached-context and new-token attention in chunked prefill, MLA's chunked context, and decode context parallelism; it can write FP8 output directly ([merge_attn_states.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/vllm/v1/attention/ops/merge_attn_states.py)).
- **SGLang cascades for tree verification.** In its FA3 backend (main at `4472e27`, Dec 2026), target-verify with `topk > 1` runs a prefix pass and a suffix pass and merges with `merge_state_v2`; for EAGLE trees with at most 64 suffix slots and head dim ≤ 128 (and always for its `uno` algorithm) it uses a fused Triton kernel that computes the short sparse suffix and merges it into the prefix output in place, skipping the separate suffix output and merge launch. Sliding-window layers skip the cascade because FA3 cannot take per-query window sizes ([flashattention_backend.py](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/srt/layers/attention/flashattention_backend.py), [suffix_attention_merge.py](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/kernels/ops/attention/suffix_attention_merge.py)).
- **Wide beams.** LinkedIn's generative-retrieval work tiles beam queries against one prompt-slot list so the prompt is loaded once per query tile, merging per-beam tails by rescaled softmax state; shared-context attention alone gave 2.52x throughput over the SGLang baseline on one workload (H200, BF16) and is described as SGLang PR #44349 ([arXiv 2611.22309](https://arxiv.org/pdf/2611.22309)). SGLang main now carries `beam_shared_context*.py` Triton kernels, including split-KV and stream-K variants ([source](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/kernels/ops/attention/beam_shared_context.py)).
- **FlashInfer** keeps `merge_state`, `merge_state_in_place` (with an optional per-row mask), `merge_states` and `MultiLevelCascadeAttentionWrapper`; the older shared-prefix decode and prefill wrappers say they "will be deprecated" in favor of the multi-level one ([cascade.py](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py)). SGLang's FlashInfer backend falls back to a Triton merge when FlashInfer's CUDA merge would need more than 1,024 threads per block for the head count ([merge_state.py](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/srt/layers/attention/merge_state.py)).
- **Why cascade lost ground in general serving** (inference from the sources, not a stated cause): GQA and MLA already give decode several rows per KV head (Hydragen reported smaller gains for MQA/GQA than MHA), Flash-Decoding and persistent split-KV schedulers fill the GPU at small batch, and chat traffic's shared prefixes are often short relative to growing private suffixes, which is exactly where Hydragen and FlashInfer measured the least gain.

## ***Trade-offs & Open Problems***
---
*The merge is cheap and exact; deciding when the split pays, and keeping every edge case consistent across kernels from different libraries, is where the cost lives.*

- **Gain depends on shape.** Large when the prefix is long, the batch large and suffixes short; FlashInfer's 31x was at a 32k prefix, batch ≥ 128, unique KV ≤ 256. Gains "shrink as unique suffixes get longer"; Hydragen notes suffix attention gets no batching and generation slows as completions grow ([FlashInfer blog](https://flashinfer.ai/2024/02/02/cascade-inference.html), [Hydragen](https://arxiv.org/html/2402.05099v2)).
- **Two kernels and a merge instead of one.** Extra launches (mitigated with [[CUDA Graphs]] and [[Programmatic Dependent Launch]]), extra partial-output traffic, and host-side detection of the common prefix every step, which vLLM cited as a cost.
- **Feature coverage.** ALiBi, sliding windows, decode context parallelism and FA3 per-query windows all broke or blocked cascades in vLLM and SGLang; every new attention variant has to be checked for whether its bias decomposes over key sets.
- **LSE conventions.** Base 2 vs natural log, $+\infty$ vs $-\infty$ for empty rows, and $[\text{heads}, \text{tokens}]$ vs $[\text{tokens}, \text{heads}]$ layouts differ between libraries; vLLM's FlashInfer backend transposes and converts, SGLang transposes before `merge_state_v2`. A mismatch gives plausible wrong outputs, not crashes.
- **Precision of chained merges.** Keep partials and running states in FP32 or merge once at the end; BF16 running states grow error with the number of levels (this note's experiment).
- **Trees and many partial overlaps.** Grouping queries by shared KV nodes is a scheduling problem (DeFT, FlashForge); balancing it under [[CUDA Graphs]] and paged layouts is open, and none of the tree kernels is a default in a major engine as of Dec 2026.
- **Interaction with prefix caching and eviction.** The cascade needs the shared prefix to occupy identical pages for all requests; copy-on-write or per-request cache tiers (see [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]]) can break that layout.

## ***Resources***
---
*Start with FlashInfer's tutorial for the algebra, the FlashInfer blog and Hydragen for why sharing pays, vLLM v0.30.0's flash_attn.py for a complete small implementation, and the PR that removed it for the maintenance cost.*

**Algebra and kernels**
- [FlashInfer: Attention States and Recursive Attention](https://docs.flashinfer.ai/tutorials/recursive_attention.html): the state and merge operator, associativity.
- [FlashInfer `cascade.cuh`](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/include/flashinfer/attention/cascade.cuh), [`state.cuh`](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/include/flashinfer/attention/state.cuh), [`cascade.py`](https://raw.githubusercontent.com/flashinfer-ai/flashinfer/2b188b010111fb7f16778e8ced53dd98f659bff1/flashinfer/cascade.py): merge kernels, base-2 LSE, empty-state guards, multi-level wrapper.
- [FlashInfer paper](https://arxiv.org/html/2501.01005v2): Ye et al., MLSys 2025. Attention composition and composable formats.
- [Online normalizer calculation for softmax](https://arxiv.org/pdf/1805.02867): Milakov & Gimelshein, 2018.
- [Flash-Decoding](https://crfm.stanford.edu/2023/10/12/flashdecoding.html): Dao, Haziza, Massa, Sizov, Oct 2023.

**Shared-prefix attention**
- [Cascade Inference](https://flashinfer.ai/2024/02/02/cascade-inference.html): FlashInfer team, Feb 2024. Benchmarks on H100 and A100.
- [Hydragen](https://arxiv.org/html/2402.05099v2): Juravsky et al., ICML 2024. Decomposition, inter-sequence batching, hierarchical sharing.
- [ChunkAttention](https://arxiv.org/abs/2402.15220v4): Ye et al., ACL 2024. Prefix-tree KV chunks.
- [Bifurcated Attention](https://arxiv.org/pdf/2403.08845): Athiwaratkun et al., ICML 2024. Context/decode GEMM split.
- [DeFT](https://arxiv.org/html/2404.00242v4): Yao et al., ICLR 2025. Tree attention with KV-guided grouping.
- [FlashForge](https://arxiv.org/pdf/2505.17694v1): Wang, Ning et al., 2025. Prefix trees with workload balancing.
- [Efficient Speculative Decoding for Llama at Scale](https://arxiv.org/html/2508.08192v1): Meta, 2025. Prefix/tree split and merge.
- [Wide-Beam Generative Retrieval with Shared-Context Attention](https://arxiv.org/pdf/2611.22309): LinkedIn, 2026.

**Engines**
- [vLLM v0.30.0 `flash_attn.py`](https://raw.githubusercontent.com/vllm-project/vllm/v0.30.0/vllm/v1/attention/backends/flash_attn.py): `use_cascade_attention` and `cascade_attention`, the last release before removal.
- [vLLM PR #61126](https://github.com/vllm-project/vllm/pull/61126) and [v0.32.0 release](https://github.com/vllm-project/vllm/releases/tag/v0.32.0): removal and stated reasons.
- [vLLM v0.32.0 `merge_attn_states.py`](https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/vllm/v1/attention/ops/merge_attn_states.py) and [`merge_attn_states.cu`](https://raw.githubusercontent.com/vllm-project/vllm/v0.32.0/csrc/attention/merge_attn_states.cu): the merge that remains, with infinity handling.
- [SGLang FA3 backend](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/srt/layers/attention/flashattention_backend.py) and [fused suffix merge](https://raw.githubusercontent.com/sgl-project/sglang/4472e27a4b2a0d16ac3ac20de92a216a75078258/python/sglang/kernels/ops/attention/suffix_attention_merge.py): cascade for tree verification.
- [FlashAttention-2 `softmax.h`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/csrc/flash_attn/src/softmax.h) and [FA3 `softmax.h`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/softmax.h): natural-log LSE and empty-row conventions.

**Hardware and models used in the examples**
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/): bandwidth and BF16 throughput.
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783): Llama-3-8B layer and head counts.

## ***Related Notes***
---
*The merge shows up wherever attention is split: across SMs, across kernels, across GPUs and across a draft tree. These notes cover each of those splits and the numerics underneath.*

- [[FlashAttention]] — Online softmax, the saved LSE and Flash-Decoding's split-KV merge.
- [[Multi-Token Decode Attention Kernels]] — Split-KV decode and its combine kernel, the cascade's competitor at small batch.
- [[Speculative Decoding Kernels and Verification]] — Prefix/tree split and merge for draft trees.
- [[Numerics of Normalization and Softmax Kernels]] — Why the $(m, d)$ merge is associative and how softmax rounding behaves.
- [[PagedAttention]] — The paged layout the prefix and suffix passes address.
- [[KV Cache]] — What the prefix pass reads once.
- [[Prefix Caching for Hybrid Models]] — Prefix reuse when some layers keep recurrent state instead of KV.
- [[Attention]] — MHA, GQA and MLA head layouts that set how much a cascade gains.
- [[Attention Sinks and Gated Attention]] — Sink logits that must enter the merge once.
- [[LLM Serving]] — Where shared prompts, parallel samples and beams come from.
- [[Roofline Model and Arithmetic Intensity]] — Why stacking queries on a shared prefix moves decode toward the ridge.
- [[GPU Memory Hierarchy]] — Shared memory vs L2 reuse of prefix KV.
- [[Tensor Cores]] — What the prefill-style prefix pass gets to use.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed split counts and merge order for reproducible outputs.
- [[Reproducible Floating-Point Summation]] — Why reordering an associative merge still changes bits.
- [[Parallel Reduction and Scan]] — The merge as a reduction operator over a tree.
- [[CUDA Graphs]] — Capturing two passes and a merge with dynamic prefix lengths.
- [[Programmatic Dependent Launch]] — Overlapping a merge with the kernels that feed it.
- [[Triton]] — Language of SGLang's fused suffix-and-merge and beam kernels.
- [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]] — Where shared prefixes live when HBM runs out.
