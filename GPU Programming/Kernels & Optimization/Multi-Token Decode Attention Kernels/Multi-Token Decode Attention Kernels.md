---
tags:
  - gpu-programming
  - kernels-and-optimization
  - attention
  - llm-inference
  - speculative-decoding
  - decode
  - gqa
  - mla
status: complete
sources:
  - https://crfm.stanford.edu/2023/10/12/flashdecoding.html
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/tile_size.h
  - https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/pack_gqa.h
  - https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md
  - https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/README.md
  - https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md
  - https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/flash_mla/flash_mla_interface.py
  - https://github.com/flashinfer-ai/flashinfer/pull/2105
  - https://docs.flashinfer.ai/generated/flashinfer.decode.xqa_batch_decode_with_kv_cache.html
  - https://docs.flashinfer.ai/generated/flashinfer.decode.trtllm_batch_decode_with_kv_cache.html
  - https://docs.flashinfer.ai/api/decode.html
  - https://arxiv.org/html/2501.01005v2
  - https://nvidia.github.io/TensorRT-LLM/latest/blogs/XQA-kernel.html
  - https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/utils.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/flashinfer.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py
  - https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/model_executor/layers/attention/mla_attention.py
  - https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py
  - https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/mla/flashattn_mla.py
  - https://arxiv.org/pdf/2511.11581
  - https://arxiv.org/pdf/2508.08192
  - https://www.lmsys.org/blog/2026-07-06-dspark-sglang
  - https://rocm.docs.amd.com/projects/ai-developer-hub/en/v17.0/notebooks/gpu_dev_optimize/aiter_mla_decode_kernel.html
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Query Rows Come From|Where the Query Rows Come From]]
    - [[#Arithmetic Intensity of Decode Attention|Arithmetic Intensity of Decode Attention]]
    - [[#Tile Utilization - Why Prefill Kernels Waste Rows|Tile Utilization - Why Prefill Kernels Waste Rows]]
    - [[#The End-Aligned Causal Mask|The End-Aligned Causal Mask]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Packing Tokens and Heads Into One Tile|Packing Tokens and Heads Into One Tile]]
    - [[#Splitting the KV Sequence|Splitting the KV Sequence]]
    - [[#MLA - When Decode Becomes Compute-Bound|MLA - When Decode Becomes Compute-Bound]]
    - [[#XQA Spec-Decode Masks|XQA Spec-Decode Masks]]
    - [[#Uniform Versus Ragged Query Lengths|Uniform Versus Ragged Query Lengths]]
    - [[#How an Engine Routes a Request|How an Engine Routes a Request]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A decode attention kernel that takes a few query rows per request, not one, is what makes speculative verification and multi-token prediction cheap. The trick is to fold the extra rows into the GQA head group so every KV tile loaded serves all of them, while keeping decode's split of the long KV sequence across SMs.*

- **The shape is "few queries, long cache".** Verifying $k$ drafted tokens (see [[Speculative Decoding Kernels and Verification]]) or running [[Multi-Token Prediction]] gives each request $k+1$ query tokens, typically 2 to 8, against thousands of cached keys. That is neither decode (1 row) nor prefill (hundreds of rows).
- **Pack tokens and heads into the row dimension.** With a GQA group of $g$ query heads per KV head, a request contributes $g(k+1)$ rows that all read the same K and V. FlashAttention-3 calls this PackGQA and turns it on by a tile-efficiency heuristic, always for varlen and always when splitting KV; FlashMLA's scheduler takes `s_q * h_q // h_kv` as the per-KV-head row count ([FA3 heuristics.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h), [FlashMLA README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md)).
- **Keep Flash-Decoding's split along the KV sequence.** A few requests with one KV head each give far fewer row tiles than a GPU has SMs, so the kernel splits each request's KV into chunks, computes partial outputs plus log-sum-exp, and merges them ([Flash-Decoding](https://crfm.stanford.edu/2023/10/12/flashdecoding.html)).
- **For GQA, extra rows are almost free; for MLA, they are not.** Attention intensity is about $g(k+1)$ FLOP per byte for BF16 GQA, so Llama-70B-style layers stay memory-bound at $k+1 = 4$. MLA with 128 query heads already sits at the ridge with one token, so each extra MTP token adds compute time ([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md)).
- **Late 2026:** FlashInfer's XQA decode takes a packed draft-block bitmask and a ragged `q_cu_seq_lens`; vLLM main routes speculative steps through XQA on SM90/SM120 or trtllm-gen on Blackwell without requiring equal query lengths; FlashMLA dropped Hopper on 2026-09-30 and now ships sparse FP8/FP4 decode for SM100/SM103 ([vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py), [FlashMLA README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/README.md)).

## ***The Problem***
---
*Serving engines grew two attention paths, one for prefill and one for single-token decode. Speculation produces a third shape that falls between them, and the wrong path either wastes the tensor cores or leaves most SMs idle.*

A decode step in a [[KV Cache]]-based engine adds one token per request. Decode attention kernels are built around that: one query row per (request, head), a long sequence of cached keys, and a memory-bound loop that streams K and V from HBM once. [[FlashAttention]]'s original prefill design is the opposite: it parallelizes over blocks of 64 to 192 query rows and assumes the query side is long ([FA3 tile_size.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/tile_size.h)).

Speculative verification and MTP put $k+1$ tokens per request through the target model in one pass. The attention layer then sees, for each request:

| Property | Plain decode | Verify step | Prefill chunk |
|---|---|---|---|
| Query rows per request per head | 1 | $k+1$ (2 to 8 typical) | 256 to 8192 |
| Keys per request | thousands | thousands | up to the chunk plus prefix |
| Mask | none (all past keys) | causal within the draft block, or a tree mask | causal |
| Bound by | HBM bandwidth | HBM bandwidth (GQA) or tensor cores (MLA) | tensor cores |

Three things go wrong if an engine just treats the verify step as a tiny prefill:

1. **Wasted tile rows.** A Hopper FA3 kernel with head dimension 128 uses $128 \times 128$ tiles of (query rows, keys) ([FA3 tile_size.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/tile_size.h)). Four query rows fill 3% of the row dimension.
2. **Repeated KV traffic.** If the kernel gives each query head its own CTA, the $g$ heads that share a KV head each stream the same K and V. Unless [[GPU Memory Hierarchy|L2]] catches the repeats, that multiplies HBM traffic by up to $g$.
3. **Too little parallelism.** A batch of four requests on a tensor-parallel shard with one KV head produces four row tiles for a 132-SM H100. Without splitting the KV sequence, 128 SMs sit idle ([Flash-Decoding](https://crfm.stanford.edu/2023/10/12/flashdecoding.html)).

A multi-token decode kernel fixes all three: pack rows, split keys, apply the small mask, merge.

## ***Foundations***
---
*Four ideas carry the whole note: which rows share a KV head, how intensity scales with those rows, how much of a tile they fill, and where the causal diagonal sits when queries come last.*

#### **Where the Query Rows Come From**

Grouped-query attention (GQA) gives $h_q$ query heads but only $h_{kv}$ KV heads, so a group of $g = h_q / h_{kv}$ query heads reads the same K and V ([FlashInfer paper](https://arxiv.org/html/2501.01005v2) defines the group size this way). Multi-query attention is the case $h_{kv} = 1$. [[Attention|MLA]] (DeepSeek's multi-head latent attention), after absorbing the up-projections into the queries, behaves like MQA with one 576-wide latent "head" shared by all 128 query heads, which is why FlashMLA's decode path is described as MQA ([FlashMLA README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md), [vLLM FlashMLA backend](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py)).

For one request and one KV head, the rows that read that KV head are:

$$
R = g \cdot s_q, \qquad s_q = k + 1
$$

In words: every query head in the group, for every token being verified. With Llama-3-70B's 64 query and 8 KV heads under 8-way tensor parallelism, each GPU holds 8 query heads and 1 KV head, so $g = 8$ and verifying 3 drafts gives $R = 8 \times 4 = 32$ rows per request.

#### **Arithmetic Intensity of Decode Attention**

Per cached key, each query row does a dot product with K ($2d$ FLOPs) and a weighted add of V ($2d$ FLOPs). The kernel reads K and V once if all $R$ rows are in the same tile: $2 \times 2d$ bytes in BF16. So, ignoring the small Q and O traffic:

$$
I_{\text{GQA}} \approx \frac{R \cdot 4d}{4d} = R \ \text{FLOP/byte}
$$

That is, intensity equals the number of rows that share each KV byte (see [[Roofline Model and Arithmetic Intensity]]). FlashMLA's deep dive gives the MLA version, with key width $d_k = 576$ and value width $d_v = 512$ read from the same latent vector:

$$
I_{\text{MLA}} \approx h_q s_q \cdot \frac{d_k + d_v}{d_k} \approx 2 h_q s_q
$$

([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md)).

**Worked example.** An H100 SXM has about 3.35 TB/s of HBM3 and about 989 dense BF16 tensor TFLOPS ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), so its ridge point is $989 / 3.35 \approx 295$ FLOP/byte.

| Model layer on one GPU | $g$ or $h_q$ | $s_q = 1$ | $s_q = 4$ | Bound at $s_q=4$ |
|---|---|---|---|---|
| Llama-70B, TP8 (GQA, $g=8$) | 8 | 8 | 32 | memory, about 9x below the ridge |
| Llama-8B, TP1 (GQA, $g=4$) | 4 | 4 | 16 | memory |
| DeepSeek MLA, no TP ($h_q=128$) | 128 | about 242 | about 968 | compute |

For GQA, verifying 4 tokens reads the same bytes as decoding 1, so the attention time barely moves. That is the "verify $k$ tokens for the price of one" argument. For MLA it fails: DeepSeek measured that its H800s throttle to about 865 TFLOPS, so the kernel turns compute-bound once $h_q s_q \geq \frac{1}{2} \cdot \frac{865}{3.35} \approx 128$, which one token with 128 heads already meets ([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md)). Each MTP token then adds roughly one more token's worth of attention compute.

#### **Tile Utilization - Why Prefill Kernels Waste Rows**

A tensor-core attention kernel computes a tile of $\text{kBlockM}$ query rows against $\text{kBlockN}$ keys per step (see [[Tensor Cores]] and [[Tiled Matrix Multiplication (GEMM)]]). If only $R'$ real rows land in the tile, the useful fraction is

$$
\eta = \frac{R'}{\lceil R' / \text{kBlockM} \rceil \cdot \text{kBlockM}}
$$

With FA3's $\text{kBlockM} = 128$ for head dimension 128:

| Rows placed in one tile | $\eta$ |
|---|---|
| 4 (one head, $s_q = 4$, unpacked) | 3.1% |
| 32 ($g = 8$ heads $\times$ 4 tokens, packed) | 25% |
| 128 ($h_q = 128$ MLA heads, $s_q = 1$) | 100% |

In the memory-bound GQA regime, idle MMA rows cost little time on their own; the real cost of the unpacked layout is reason 2 above, $g$ separate passes over the same KV. In the compute-bound MLA regime, idle rows would be pure waste, which is why MLA kernels use 64-row tiles filled entirely by heads ([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md) describes $64 \times 512$ output tiles).

#### **The End-Aligned Causal Mask**

In a verify step the new tokens are the *last* $s_q$ positions of each sequence. Query token $i$ (counting from 0 within the draft block) sits at absolute position $L - s_q + i$, where $L$ is the sequence length including the drafts, and may see keys

$$
0 \le j \le L - s_q + i
$$

So the mask is "all of the cached prefix, plus a lower triangle over the draft block". This is the bottom-right (end-aligned) causal convention; vLLM's FlashInfer backend notes that trtllm-gen decode uses an "end-aligned causal mask" for $q_\text{len} > 1$ ([vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)). For a chain of drafts that mask is enough; TensorRT-LLM's MTP write-up says "a causal mask is enough for the attention kernel to support MTP" ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)). Draft trees need a per-request mask, covered in [[Speculative Decoding Kernels and Verification]].

## ***How We Got Here***
---
*Multi-token decode grew out of single-token decode kernels in about three steps: split the KV sequence, pack the GQA group, then let the packed rows include several tokens.*

```mermaid
timeline
    title Multi-token decode attention
    2023 : Flash-Decoding splits the KV cache for batch-1 decode
    2024 : TensorRT-LLM XQA kernel for MQA and GQA generation
    2024-25 : FlashAttention-3 PackGQA and split-KV heuristics
    2025 : FlashInfer fuses query length with the head group
         : FlashMLA decode with s_q for MTP, 660 TFLOPS on H800
         : TRT-LLM MTP uses FP8 FlashMLA on Hopper
    2025-26 : FlashInfer PR 2105 adds q_seq_len and mask to XQA
            : vLLM backends declare SINGLE_ONLY, UNIFORM or VARLEN decode
    2026 : SGLang DSpark verifies ragged windows through varlen metadata
         : FlashMLA drops Hopper, sparse FP8 and FP4 decode on SM100
         : vLLM routes ragged drafts through XQA and trtllm-gen
```

| Year | Step | Why it mattered | Source |
|---|---|---|---|
| 2023 | Flash-Decoding: split the KV sequence into chunks, compute partial outputs with their log-sum-exp in parallel, merge in a second small kernel. Up to 8x faster decode at long context. | Single-request decode used a tiny fraction of the GPU. | [Dao et al.](https://crfm.stanford.edu/2023/10/12/flashdecoding.html) |
| 2024 | TensorRT-LLM's XQA kernel (v0.8 era): tensor cores for MQA/GQA in the generation phase. The post's table reports 2.4x Llama-70B throughput on one H200 at input 128, output 2048. | First production decode kernel that treated a GQA group as a small matrix. | [TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/latest/blogs/XQA-kernel.html) |
| 2024-25 | FA3 PackGQA: put the group's heads in the row dimension of one tile; a heuristic chooses it, and split-KV always enables it. | Same kernel serves prefill, decode and small query lengths. | [FA3 source](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h) |
| 2025 | FlashInfer paper: "for Grouped-Query Attention, the query length are fused with head group dimension"; picks the smallest query tile in $\{1, 16, 32, 64, 128\}$ that covers the batch's average query length. | Made "query length times group" the natural row count. | [FlashInfer paper](https://arxiv.org/html/2501.01005v2) |
| 2025 | FlashMLA decode takes `s_q` "the number of q tokens per q sequence", 1 without MTP; 660 TFLOPS compute-bound and 3000 GB/s memory-bound on H800. | MTP on DeepSeek-V3 ran through the same kernel. | [FlashMLA README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md) |
| 2025-26 (merge date not checked) | FlashInfer PR #2105: XQA with `q_seq_len` and an optional mask, compiled as `SPEC_DEC` variants. | Speculative steps could stay on the decode path on Hopper. | [PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105) |
| 2026 | DSpark's compact verify packs per-request windows of different lengths into one `cu_seqlens` buffer and reuses `flash_mla` on DeepSeek-V4. | Variable windows per request became the production case. | [LMSYS](https://www.lmsys.org/blog/2026-07-06-dspark-sglang) |

## ***How It Works***
---
*The kernel is Flash-Decoding with a wider row dimension: map each packed row back to a (token, head) pair, give each split of the KV sequence its own CTA, apply the draft mask only on the last tile, and merge the splits by log-sum-exp.*

```mermaid
flowchart LR
    subgraph Pack["Per request and KV head"]
        Q["Q rows: g heads x s_q tokens"] --> T["Packed row tile, R = g * s_q"]
    end
    subgraph Split["Split the KV sequence across CTAs"]
        T --> C1["CTA 1: KV chunk 1"]
        T --> C2["CTA 2: KV chunk 2"]
        T --> Cn["CTA n: last chunk + draft mask"]
    end
    C1 --> P["Partial O and LSE per chunk"]
    C2 --> P
    Cn --> P
    P --> M["Combine kernel: LSE-weighted merge"]
    M --> O["Output rows unpacked to (token, head)"]
```

#### **Packing Tokens and Heads Into One Tile**

The packed row index $r \in [0, g \cdot s_q)$ has to be turned back into a token and a head both when loading Q and when applying the mask. A minimal sketch of the mapping, written as illustration rather than copied from any library:

```cuda
int tok  = r / g;                    // which of the s_q tokens this row is
int head = kv_head * g + (r % g);    // which query head inside the group
int qpos = seqlen_k - s_q + tok;     // absolute position of that token
bool visible = (key_pos <= qpos);    // end-aligned causal test per key
```

- Line 1: rows are laid out token-major, so consecutive groups of $g$ rows belong to one token. Then the mask is the same for all $g$ rows of a token.
- Line 2: the query head is the KV head times the group size plus the row's offset inside the group, the standard GQA mapping.
- Line 3: the token's absolute position counts back from the end of the sequence, the end-aligned rule above.
- Line 4: a key is visible if it is not after the query. Only the last KV tile, the one holding the draft block, can have any `false` values.

FA3 implements this with a `PackGQAManager` that loads Q with `cp.async` rather than [[TMA and Asynchronous Copies|TMA]] ("We use CpAsync for Q, since TMA doesn't work there"), because packed rows are not one rectangular box in global memory; it arranges 128-byte rows so threads loading the same row share one page-table lookup in paged KV ([FA3 pack_gqa.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/pack_gqa.h)). Whether to pack is a heuristic:

```cpp
inline bool should_pack_gqa(bool varlen_q, int seqlen_q, int qhead_per_khead, int blockM) {
    if (varlen_q) return true;
    auto round_up = [](int a, int b) { return (a + b - 1) / b * b; };
    float nopack_gqa_efficiency = float(seqlen_q) / float(round_up(seqlen_q, blockM));
    float pack_gqa_efficiency = float(seqlen_q * qhead_per_khead) / float(round_up(seqlen_q * qhead_per_khead, blockM));
    return nopack_gqa_efficiency < 0.9 * pack_gqa_efficiency;
};
```

- Line 2: with variable-length queries the true per-request length is unknown at launch, so it always packs.
- Line 3: a helper that rounds a row count up to whole tiles.
- Line 4: the tile fill if each head gets its own tiles ($\eta$ for $s_q$ rows).
- Line 5: the tile fill if the group's heads share tiles ($\eta$ for $g \cdot s_q$ rows).
- Line 6: pack unless packing is less than about 11% better. The source comment says "PackGQA is a bit slower but can help if seqlen_q is small or not near a multiple of kBlockM."

For $s_q = 4$, $g = 8$, $\text{kBlockM} = 128$: unpacked $\eta = 0.031$, packed $\eta = 0.25$, so it packs ([FA3 heuristics.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h)). The [[Triton]] attention backend in vLLM does the same by setting `BLOCK_M / BLOCK_Q` to the group size so "each Q Block cover all query heads that map to a single KV head" ([IBM, 2025](https://arxiv.org/pdf/2511.11581)).

#### **Splitting the KV Sequence**

Once rows are packed, the number of row tiles is about $b \cdot h_{kv} \cdot \lceil g s_q / \text{kBlockM} \rceil$, small for decode. FA3 picks the number of KV splits with a wave-efficiency rule:

$$
\text{eff}(s) = \frac{n_w}{\lceil n_w \rceil}, \qquad n_w = \frac{\text{tiles} \cdot s}{\text{SMs}}
$$

It takes the smallest $s$ whose efficiency is at least 85% of the best, capped at 128 splits, the SM count and the number of KV blocks. It does not split at all when the row tiles already fill 80% of the SMs (with a narrow exception for non-causal work whose single KV head is larger than an assumed 50 MB L2), nor when there are 4 or fewer KV blocks ([FA3 heuristics.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h), [flash_api.cpp](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp)).

**Worked example.** Four requests, Llama-70B TP8 ($h_{kv} = 1$, $g = 8$), $s_q = 4$, 32k-token contexts, H100 with 132 SMs. Packed rows are 32, so there are $4 \times 1 \times 1 = 4$ row tiles. With causal masking and head dimension 128, FA3 uses $\text{kBlockN} = 128$, so each request has 256 KV blocks. Efficiency grows linearly as $4s/132$ until it reaches 1 at $s = 33$; the first $s$ above 85% is $s = 29$ ($116/132 = 0.88$). The kernel launches 116 CTAs, each over about 9 KV blocks, then a combine kernel merges 29 partials per row. In the varlen path FA3 sizes splits as if batch were 1 and splits dynamically per request, because "we assume the case where there's 1 long sequence and the rest are short" ([flash_api.cpp](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp)).

The merge is the same log-sum-exp rescale used everywhere in attention: each split returns its output $O_s$ and $\text{lse}_s$, and

$$
O = \sum_s e^{\text{lse}_s - \text{lse}} O_s, \qquad \text{lse} = \log \sum_s e^{\text{lse}_s}
$$

(see [[Numerics of Normalization and Softmax Kernels]], [[FlashAttention]] and [[Attention State Merging and Cascade Attention]]). FlashMLA overlaps its `splitkv_mla` and `combine` kernels with [[Programmatic Dependent Launch]] and uses its own tile scheduler to balance requests of different lengths across SMs ([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md)). FlashInfer's scheduler likewise splits each query tile's KV into chunks under a cost model and avoids atomics so results stay deterministic ([FlashInfer paper](https://arxiv.org/html/2501.01005v2); see [[Persistent Kernels and Stream-K]] and [[Deterministic and Batch-Invariant Kernels]]).

#### **MLA - When Decode Becomes Compute-Bound**

FlashMLA's dense decode took `s_q` per request and was set up with `get_mla_metadata(cache_seqlens, s_q * h_q // h_kv, h_kv, ...)`, i.e. the scheduler is told the packed row count per KV head ([FlashMLA README at c28eca9](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md)). vLLM passes `max_query_len * num_q_heads` with one KV head ("MQA for the decode path") ([vLLM FlashMLA backend](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py)).

Because MLA decode is compute-bound, the kernel design is a GEMM problem, not a bandwidth problem. A $64 \times 512$ FP32 output tile takes 32,768 registers, half an SM's register file, so FlashMLA cannot hold two output tiles for FA3-style ping-pong. Instead two warpgroups each own half of the output ($64 \times 256$) and alternate on two KV blocks in a "seesaw" schedule that overlaps softmax on CUDA cores with [[Tensor Cores|WGMMA]]; each $64 \times 576$ K block is fetched as 9 TMA copies so the first GEMM starts after the first copy. The result was up to 80% of the throttled tensor-core peak and 3 TB/s in memory-bound cases on H800 ([FlashMLA deep dive](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md); see [[Warp Specialization]] and [[Register Pressure and Spilling]]).

The consequence for MTP: with $h_q = 128$ already filling a 64- or 128-row tile, $s_q = 2$ means twice the tiles and roughly twice the attention time. The "free verification" argument for speculative decoding does not carry over to MLA attention, though it still holds for the weight-bound GEMMs around it.

#### **XQA Spec-Decode Masks**

XQA (TensorRT-LLM's GQA decode kernel, exposed through FlashInfer) gained `q_seq_len` and a mask in PR #2105, built as `SPEC_DEC` JIT variants ([PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105)). FlashInfer's `xqa_batch_decode_with_kv_cache` takes Q as `[num_tokens, num_heads, head_dim]`, where `num_tokens` is batch size times `q_len_per_req` for uniform batches, or the sum of draft lengths when `q_cu_seq_lens` makes Q ragged ([FlashInfer docs](https://docs.flashinfer.ai/generated/flashinfer.decode.xqa_batch_decode_with_kv_cache.html)). vLLM builds the mask over the draft block only, packed 32 keys per word:

```python
def _make_xqa_draft_block_mask(q_len, causal, device):
    num_packed = (q_len + 31) // 32
    padded = num_packed * 32
    q_idx = torch.arange(q_len, device=device).unsqueeze(1)
    kv_idx = torch.arange(padded, device=device).unsqueeze(0)
    bool_mask = kv_idx <= q_idx if causal else (kv_idx < q_len).expand(q_len, padded)
    return _pack_draft_block_bool_mask(bool_mask, num_packed)
```

- Line 2: how many 32-bit words one row of the mask needs; one word covers up to 32 draft tokens.
- Line 3: the mask width, rounded up to whole words.
- Lines 4 and 5: a column of query indices and a row of key indices inside the draft block, so they broadcast into a $q_\text{len} \times \text{padded}$ grid.
- Line 6: causal drafts see earlier drafts and themselves; non-causal ones see every real draft position and none of the padding.
- Line 7: pack the booleans into bits (vLLM then views the words as `uint16`).

The cached prefix is not in the mask at all: the kernel treats every key before the draft block as visible and applies these bits only to the last few columns ([vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)). A ragged variant builds the same mask per row from each request's own draft length. vLLM enables XQA on compute capability 9.0 and the 12.x family, for head dimensions from 16 to 256 in steps of 16, and falls back when DCP needs the LSE output, which XQA does not return. On Hopper with an FP8 KV cache, speculative decode with a sliding window falls back from the Hopper FP8 kernel to the generic one ([vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py), [FlashInfer docs](https://docs.flashinfer.ai/generated/flashinfer.decode.xqa_batch_decode_with_kv_cache.html)).

#### **Uniform Versus Ragged Query Lengths**

Requests in a speculative batch do not all verify the same number of tokens: drafts get cut by acceptance history, length limits or adaptive budgets. Kernels differ in what they accept, and vLLM v0.15 made it an explicit property of each MLA backend ([vLLM mla_attention.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/model_executor/layers/attention/mla_attention.py)):

| Support level | Meaning in vLLM | Backends (v0.15) |
|---|---|---|
| `SINGLE_ONLY` | Decode path takes `query_len = 1` only; speculative steps go to the prefill path | default for MLA backends, e.g. CUTLASS MLA and Triton MLA |
| `UNIFORM` | Every decode request must have the same `query_len > 1` | FlashMLA (threshold 128), FlashInfer MLA |
| `VARLEN` | Mixed query lengths in one decode batch | FlashAttention MLA (threshold 512) |

The threshold is `reorder_batch_threshold`: requests with at most that many query tokens are moved to the front of the batch and sent down the decode path. FlashMLA's 128 and FA-MLA's 512 mean they also absorb small prefill chunks ("process small prefills with decode pathway") ([vLLM FlashMLA backend](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py)). For a backend that "supports spec-as-decode", the threshold is raised to at least $1 + k$ ([vLLM utils.py](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/utils.py)). With `require_uniform=True`, a decode-sized request whose length differs from the rest is reclassified as a prefill so the decode kernel sees one shape, which is also what lets [[CUDA Graphs]] capture the step.

#### **How an Engine Routes a Request**

```mermaid
flowchart TD
    A["Request in a step"] --> B{"query_len <= reorder threshold?"}
    B -- no --> P["Prefill kernel (varlen, large row tiles)"]
    B -- yes --> C{"Backend decode supports query_len > 1?"}
    C -- "SINGLE_ONLY and query_len > 1" --> P
    C -- yes --> D{"Uniform lengths required?"}
    D -- "yes and lengths differ" --> P
    D -- "no, or lengths equal" --> E["Multi-token decode kernel: pack, split KV, mask, merge"]
```

Meta's Llama serving stack makes the choice by measured latency instead of capability: its split-K Flash-Decoding kernel in Triton is fastest when "the tree size is ≤ 4 and the batch size is ≤ 64", FA3 beyond that on Hopper, Composable Kernel on AMD; it also runs the long, mask-free prefix part through one kernel and the small masked draft part separately, merging them with log-sum-exp ([Meta, 2025](https://arxiv.org/pdf/2508.08192)). On AMD, AITER's `mla_decode_fwd` takes `qo_indptr` and `max_seqlen_q`, so it accepts more than one query token per request; AMD's tutorial only demonstrates `q_seqlen = 1` ([ROCm tutorial](https://rocm.docs.amd.com/projects/ai-developer-hub/en/v17.0/notebooks/gpu_dev_optimize/aiter_mla_decode_kernel.html); see [[ROCm and HIP]]).

## ***Where It Is Now***
---
*As of December 2026 the multi-token decode path is standard in the main engines and libraries; the frontier has moved from "can the decode kernel take $k+1$ rows" to ragged per-request lengths, sparse MLA and Blackwell-only kernels.*

| Library or engine (checked Dec 12, 2026) | Multi-token decode support | Notes |
|---|---|---|
| FlashAttention-3 (Hopper) | Any `seqlen_q` with a KV cache; PackGQA by heuristic, always for varlen and split | Split count by wave-efficiency rule, max 128 ([source](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h)) |
| FlashInfer XQA | `q_len_per_req`, ragged `q_cu_seq_lens`, packed draft-block mask | Used by vLLM on SM90 and SM120 ([docs](https://docs.flashinfer.ai/generated/flashinfer.decode.xqa_batch_decode_with_kv_cache.html)) |
| FlashInfer trtllm-gen | `q_len_per_req`, `max_q_len`, `cum_seq_lens_q`, mask | vLLM main uses a varlen trtllm-gen decode mode on Blackwell ([docs](https://docs.flashinfer.ai/generated/flashinfer.decode.trtllm_batch_decode_with_kv_cache.html), [vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)) |
| FlashMLA | `seq_len_q` per request in sparse decode; FP8 or FP4 KV only; SM100/SM103 only since 2026-09-30 | Older dense and Hopper kernels kept at a pinned commit; B200 sparse decode up to 1024 TFLOPS, fused norm-RoPE-attention kernel up to 950 TFLOPS in decode ([README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/README.md)) |
| vLLM main | FlashInfer backend no longer requires uniform lengths when XQA or trtllm-gen varlen decode is used; FA-MLA VARLEN; FlashMLA UNIFORM | Under decode context parallelism, spec queries go to the prefill path because trtllm-gen's end-aligned mask is wrong on an interleaved KV shard ([source](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)) |
| SGLang (DSpark) | Ragged verify windows packed into varlen metadata; reuses `flash_mla` on DeepSeek-V4 | 383.7 tok/s at batch 1 on DeepSeek-V4-Pro, TP8, B300 (whole system, not the kernel) ([LMSYS, Jul 2026](https://www.lmsys.org/blog/2026-07-06-dspark-sglang)) |
| TensorRT-LLM | FP8 FlashMLA generation kernel on Hopper, own kernels on Blackwell for MTP chains | MTP=3 gives 2.16x at batch 1 on B200 end to end ([blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html)) |

Three trends stand out:

- **Ragged is replacing uniform.** Adaptive draft lengths (DSpark's per-request windows averaged 2.91 to 5.24 tokens across datasets) make one `q_len_per_req` a poor fit, and both FlashInfer's XQA and vLLM's Blackwell path now take per-request lengths ([LMSYS](https://www.lmsys.org/blog/2026-07-06-dspark-sglang)).
- **Sparse attention changes the decode shape again.** FlashMLA's current decode reads only `topk` selected KV entries per query token through an `indices` tensor of shape `(batch, seq_len_q, topk)`, so each draft token can read a different set of keys and the "one KV read serves all rows" argument weakens ([FlashMLA interface](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/flash_mla/flash_mla_interface.py); see [[Sparse Attention]]).
- **Hardware-specific forks.** FlashMLA now targets SM100/SM103 and Ascend only; XQA covers Hopper and consumer Blackwell (SM120); trtllm-gen covers datacenter Blackwell ([FlashMLA README](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/README.md), [vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py); see [[Blackwell Architecture]]).

## ***Trade-offs & Open Problems***
---
*The kernel itself is understood; what is still hard is choosing between paths per batch, keeping shapes graph-friendly, and getting public kernel-level numbers.*

- **Few public kernel-level comparisons.** Sources give end-to-end speedups (TRT-LLM's 2.16x MTP, DSpark's 383.7 tok/s) and qualitative crossover points (Meta's "tree ≤ 4, batch ≤ 64"), but no source found for this note isolates a multi-token decode kernel against a varlen prefill kernel at the same shape. Measuring it yourself means following [[Benchmarking GPU Kernels Correctly]].
- **Packing versus TMA.** Packed rows are not one rectangular box, so FA3 loads Q with `cp.async` instead of TMA; the cost is small for Q but grows if more of the tile has to be gathered ([FA3 pack_gqa.h](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/pack_gqa.h)).
- **Split count versus merge cost.** More splits fill more SMs but write more partial outputs and add a combine pass; FA3 stops at 85% of the best wave efficiency for that reason. A static split count also has to be planned on the host, which fights [[CUDA Graphs]] unless metadata buffers are preallocated, as vLLM does for FlashMLA's tile scheduler ([vLLM FlashMLA backend](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py)).
- **Uniform shapes versus ragged acceptance.** Requiring equal query lengths keeps graphs simple but pushes outliers to the prefill path; ragged kernels need per-request offsets and masks built on the device to avoid host syncs (see [[LLM Serving Frontend Overheads on the Host]]).
- **MLA verification is not free.** Since MLA decode is compute-bound, each extra token costs attention time; MTP depth for DeepSeek-style models is a real trade against attention FLOPs, which [[LLM Inference Performance Simulators]] need to model.
- **Context parallelism.** An end-aligned causal mask assumes the local KV is contiguous; with KV interleaved across ranks, vLLM sends speculative queries to the prefill path until kernels learn the rank layout ([vLLM main](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py)).
- **Trees still go elsewhere.** Draft trees need per-request masks over the draft block, and some engines split prefix and tree attention and merge them; see [[Speculative Decoding Kernels and Verification]].

## ***Resources***
---
*Primary sources first: kernel source and design write-ups, then the engines that route to them.*

**Kernels and design write-ups**
- [Flash-Decoding for long-context inference](https://crfm.stanford.edu/2023/10/12/flashdecoding.html): Dao, Haziza, Massa, Sizov, Oct 2023. The KV split and log-sum-exp merge.
- [FlashAttention-3 `heuristics.h`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/heuristics.h), [`flash_api.cpp`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/flash_api.cpp), [`tile_size.h`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/tile_size.h), [`pack_gqa.h`](https://raw.githubusercontent.com/Dao-AILab/flash-attention/b4a674a0405241d66756abe10d9e1f455145ae8c/hopper/pack_gqa.h): PackGQA, split heuristics and tile sizes.
- [A Deep-Dive Into the New Flash MLA Kernel](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/docs/20250422-new-kernel-deep-dive.md): DeepSeek, Apr 2025. Why MLA decode is compute-bound and the seesaw schedule.
- [FlashMLA README (current)](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/98cea9223f942d0dac14e19a7151da860207d169/README.md) and [at c28eca9](https://raw.githubusercontent.com/deepseek-ai/FlashMLA/c28eca9/README.md): `s_q` for MTP, performance figures, the Sept 2026 break.
- [FlashInfer paper](https://arxiv.org/html/2501.01005v2): Ye et al., 2025. Head-group fusion, query tile selection, load-balanced split-KV.
- [FlashInfer PR #2105](https://github.com/flashinfer-ai/flashinfer/pull/2105) and [`xqa_batch_decode_with_kv_cache` docs](https://docs.flashinfer.ai/generated/flashinfer.decode.xqa_batch_decode_with_kv_cache.html): XQA spec decode.
- [TensorRT-LLM XQA blog](https://nvidia.github.io/TensorRT-LLM/latest/blogs/XQA-kernel.html): the original GQA decode kernel.
- [The Anatomy of a Triton Attention Kernel](https://arxiv.org/pdf/2511.11581): Ringlein et al., IBM, Oct 2025. Q blocks over GQA groups and parallel tiled softmax in Triton.

**Engines**
- [vLLM v0.15.0 `utils.py`](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/utils.py), [FlashMLA backend](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/v1/attention/backends/mla/flashmla.py), [`mla_attention.py`](https://raw.githubusercontent.com/vllm-project/vllm/v0.15.0/vllm/model_executor/layers/attention/mla_attention.py): reorder threshold and query-length support levels.
- [vLLM main FlashInfer backend (Dec 2026)](https://raw.githubusercontent.com/vllm-project/vllm/c6a0f5563f33f071335ab1956f5b27dbfa4b9102/vllm/v1/attention/backends/flashinfer.py): XQA draft masks, ragged decode, DCP fallback.
- [TensorRT-LLM DeepSeek-R1 MTP blog](https://nvidia.github.io/TensorRT-LLM/1.3.0rc26/blogs/tech_blog/blog02_DeepSeek_R1_MTP_Implementation_and_Optimization.html): FlashMLA for MTP on Hopper.
- [Efficient Speculative Decoding for Llama at Scale](https://arxiv.org/pdf/2508.08192): Meta, 2025. Kernel choice by tree size and batch.
- [DSpark in SGLang](https://www.lmsys.org/blog/2026-07-06-dspark-sglang): LMSYS, Jul 2026. Ragged verify windows.
- [AITER MLA decode tutorial](https://rocm.docs.amd.com/projects/ai-developer-hub/en/v17.0/notebooks/gpu_dev_optimize/aiter_mla_decode_kernel.html): AMD's MLA decode interface.

## ***Related Notes***
---
*The algorithm and model notes live in AI & ML; the GPU notes around this one cover verification, the roofline, the merge numerics and the hardware the kernels target.*

- [[Speculative Decoding Kernels and Verification]] — The full verify step; this note expands its section on multi-token decode kernels.
- [[Speculative Decoding]] — The algorithm whose verify step creates the $k+1$ query rows.
- [[Multi-Token Prediction]] — The MTP heads that feed DeepSeek-style one-model drafting.
- [[FlashAttention]] — Online softmax, Flash-Decoding and FA3, which this kernel family extends.
- [[PagedAttention]] — The paged KV layout these kernels read through block tables.
- [[KV Cache]] — What decode attention streams from HBM.
- [[Sparse Attention]] — Top-k sparse MLA that FlashMLA's current decode serves.
- [[Attention]] — GQA, MQA and MLA head layouts.
- [[Roofline Model and Arithmetic Intensity]] — Why GQA verification is nearly free and MLA's is not.
- [[Numerics of Normalization and Softmax Kernels]] — The log-sum-exp merge of split-KV partials.
- [[Tensor Cores]] — The MMA tiles whose rows the packing fills.
- [[TMA and Asynchronous Copies]] — Why packed Q is loaded with `cp.async`.
- [[Warp Specialization]] — Producer and consumer warpgroups in FA3 and FlashMLA.
- [[Programmatic Dependent Launch]] — Overlapping the split and combine kernels.
- [[Persistent Kernels and Stream-K]] — Splitting the reduction dimension to fill SMs, the GEMM analogue of split-KV.
- [[CUDA Graphs]] — Why uniform query lengths and preallocated scheduler metadata matter.
- [[Triton]] — vLLM's Triton attention backend with Q blocks over GQA groups.
- [[ROCm and HIP]] — AITER's MLA decode on AMD.
- [[Blackwell Architecture]] — Where FlashMLA and trtllm-gen decode now run.
- [[Prefill-Decode Multiplexing on One GPU]] — Mixing small prefill chunks into the decode path, as vLLM's MLA thresholds do.
- [[Deterministic and Batch-Invariant Kernels]] — Split counts that change with batch shape alter results.
- [[LLM Inference Performance Simulators]] — Modeling attention cost when MTP depth changes.
- [[Attention State Merging and Cascade Attention]] — The merge in depth, and cascades that read a shared prefix once.
