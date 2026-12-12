---
aliases:
  - Structured Output Kernels
  - Token Bitmask Kernels
  - apply_token_bitmask_inplace
  - Guided Decoding on GPUs
tags:
  - gpu-programming
  - kernels
  - llm-inference
  - structured-outputs
  - constrained-decoding
  - sampling
  - automata
  - cpu-gpu-overlap
status: complete
sources:
  - https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar/kernels
  - https://xgrammar.mlc.ai/docs/api/python/bitmask_ops.html
  - https://deepwiki.com/mlc-ai/xgrammar/8.4-hardware-acceleration-kernels
  - https://arxiv.org/html/2411.15100v3
  - https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/structured_outputs.py
  - https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/structured_output/__init__.py
  - https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/engine/core.py
  - https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/buffer_utils.py
  - https://vllm.ai/blog/2025-01-14-struct-decode-intro
  - https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html
  - https://github.com/guidance-ai/llguidance
  - https://github.com/guidance-ai/llguidance/blob/main/docs/optimizations.md
  - https://www.lmsys.org/blog/2024-12-04-sglang-v0-4
  - https://www.arxiv.org/pdf/2506.03887
  - https://arxiv.org/abs/2612.09790
  - https://arxivsignals.io/papers/2612.09790
  - https://arxiv.org/pdf/2611.28349
  - https://arxiv.org/html/2601.04426v3
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Token Bitmask|The Token Bitmask]]
    - [[#The Step Budget|The Step Budget]]
    - [[#One Sync Point per Step|One Sync Point per Step]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Mask Kernel in Triton|The Mask Kernel in Triton]]
    - [[#The CUDA Kernel's Fast Paths|The CUDA Kernel's Fast Paths]]
    - [[#Getting the Mask onto the GPU|Getting the Mask onto the GPU]]
    - [[#Filling Masks in Parallel on the CPU|Filling Masks in Parallel on the CPU]]
    - [[#Overlap in vLLM|Overlap in vLLM]]
    - [[#Overlap Inside a CUDA Graph - TensorRT-LLM|Overlap Inside a CUDA Graph - TensorRT-LLM]]
    - [[#Masks for Speculative Decoding|Masks for Speculative Decoding]]
    - [[#Moving the Automaton onto the GPU|Moving the Automaton onto the GPU]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Grammar-constrained decoding is a CPU parser that decides which tokens are legal plus a small GPU kernel that sets every illegal logit to $-\infty$ before sampling. The parser algorithms live in [[Grammar-Constrained Decoding]]; this note is about the GPU side: the bitmask format, the mask kernel, and how engines hide the CPU work behind the forward pass.*

- **The interface is a packed bitmask.** One `int32` word covers 32 tokens; bit 1 means allowed. For a 128,256-token vocabulary (Llama 3) that is 4,008 words, about 16 KB per sequence per step ([XGrammar bitmask ops](https://xgrammar.mlc.ai/docs/api/python/bitmask_ops.html)).
- **The kernel is tiny and memory-bound.** XGrammar ships Triton, CUDA, CPU and MLX versions of `apply_token_bitmask_inplace`; the CUDA one writes a whole vector of $-\infty$ when every lane is masked and skips the load entirely when none are ([XGrammar kernels](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar/kernels)). See [[Top-k and Sampling Kernels]] for what runs right after it.
- **The real engineering is overlap.** Masks depend only on tokens already sampled, so the CPU can fill step $t$'s masks while the GPU runs step $t$'s forward pass and synchronize just before sampling. XGrammar measured TPOT going from 6.2 to 6.3 ms on Llama-3.1-8B at batch 1 with this overlap ([Dong et al.](https://arxiv.org/html/2411.15100v3)).
- **Engines differ in where the sync sits.** vLLM splits `execute_model` from `sample_tokens` and computes the bitmask in between ([vLLM core.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/engine/core.py)); TensorRT-LLM puts the grammar work in a `cudaLaunchHostFunc` callback on its own stream so it can live *inside* a CUDA graph ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)).
- **Speculative decoding multiplies masks.** Each request needs one mask per draft position plus the bonus token, and the grammar must advance through the drafts and roll back after verification.
- **Late 2026 frontier:** moving the automaton itself onto the GPU. FACT (December 2026) compiles bounded function-call schemas into GPU-resident token DFAs and reports 2.02x average tokens/s over prior backends at large batch ([arXiv 2612.09790](https://arxiv.org/abs/2612.09790)); general context-free grammars still run on the CPU.

## ***The Problem***
---
*At large batch the GPU forward pass and the CPU grammar work race each other every step. If the CPU loses, the GPU idles, and every token of every request in the batch waits.*

A decode step on a GPU produces logits for every running sequence at once. With a grammar attached, each constrained sequence also needs its legal-token set before it can sample (see [[Grammar-Constrained Decoding]] for how that set is computed with FSMs, pushdown automata and Earley parsers). That computation is irregular, pointer-chasing, branchy work over a vocabulary trie and a parser stack: a natural fit for a CPU core and a poor fit for a warp (see [[Warp Divergence and Warp-Level Primitives]]).

So the split is fixed by the shape of the work: the CPU computes masks, the GPU computes logits and samples. The GPU problem is everything at the seam:

1. **Getting the mask in.** A bitmask per sequence per step has to cross PCIe (or NVLink-C2C on [[Coherent CPU-GPU Superchips]]) without a blocking copy.
2. **Applying it cheaply.** The kernel must not add a noticeable slice to a step that may be only a few milliseconds.
3. **Hiding the CPU time.** Mask generation has to run *while* the GPU is busy, not before or after it.
4. **Not breaking other optimizations.** [[CUDA Graphs]], asynchronous scheduling and [[Speculative Decoding]] all assume the host does not have to step in mid-step. A grammar does.

The cost of losing the race is real. vLLM's January 2025 post explains that its V0 engine ran constraints as per-request logits processors on the critical path, so one slow request blocked the whole batch, and the move to XGrammar plus scheduler-side bitmasks gave up to 5x better TPOT under load ([vLLM blog](https://vllm.ai/blog/2025-01-14-struct-decode-intro)).

## ***Foundations***
---
*Three ideas: the bitmask as the CPU-GPU contract, a simple budget that says how big a batch the CPU can keep up with, and the single synchronization point every engine has to place somewhere.*

### The Token Bitmask

*A packed array of 32-bit words, one bit per vocabulary token, one row per sequence (or per draft position).*

XGrammar's format, which vLLM, SGLang and TensorRT-LLM all consume, is an `int32` tensor of shape `(batch_size, ceil(vocab_size / 32))`. Token $i$ lives in word $\lfloor i/32 \rfloor$ at bit $i \bmod 32$; bit 1 means allowed, bit 0 means mask it to $-\infty$ ([bitmask ops](https://xgrammar.mlc.ai/docs/api/python/bitmask_ops.html); [DeepWiki](https://deepwiki.com/mlc-ai/xgrammar/8.4-hardware-acceleration-kernels)).

```mermaid
packet-beta
title One bitmask word (word 1 covers tokens 32 to 63)
0: "tok 32"
1: "tok 33"
2: "tok 34"
3: "tok 35"
4-30: "tokens 36 to 62"
31: "tok 63"
```

Sizes with real numbers (Llama 3, $V$ = 128,256):

$$
\text{words per row} = \left\lceil \tfrac{128{,}256}{32} \right\rceil = 4{,}008
\qquad
\text{bytes per row} = 4{,}008 \times 4 = 16{,}032
$$

**In plain English:** the mask is 16 KB per sequence, against 256.5 KB of bf16 logits for the same row, so it is about 1/16 the size of the data it edits. At batch 256 the masks total 4.1 MB per step and the logits 65.7 MB.

### The Step Budget

*The CPU keeps up if the total mask work, split across its threads, fits under the GPU's forward-pass time.*

$$
B_{\max} \approx \frac{N_{\text{threads}} \cdot T_{\text{forward}}}{\bar t_{\text{mask}}}
$$

**In plain English:** the largest batch the CPU can serve without slowing the GPU is how many threads it has, times how long the GPU is busy, divided by the average time to fill one mask.

Worked example from llguidance's README: 16 cores, a 10 ms forward pass and its measured average of under 50 μs per mask give $16 \times 10\,\text{ms} / 50\,\mu\text{s} = 3{,}200$ sequences ([llguidance](https://github.com/guidance-ai/llguidance)). The README adds two caveats that matter on a GPU: the forward pass itself grows with batch (10 ms often becomes 20 ms or more at batch 100 to 200, which *helps* the CPU), and averages hide tails (under 1% of masks over 1 ms, 0.001% over 10 ms). Because sampling waits for *all* masks, a step costs $\max$ over threads, not the average, so one 10 ms mask can stall a whole batch.

### One Sync Point per Step

*The mask for step $t$ needs the token sampled at step $t-1$; the logits for step $t$ need the same token. Both can run in parallel; sampling must wait for both.*

XGrammar's paper states the dependency exactly: mask generation and the forward pass "depend only on previously generated tokens," so the CPU fills masks while the GPU computes, and "we will synchronize before sampling" ([Dong et al., §3.5](https://arxiv.org/html/2411.15100v3)). Grammar preprocessing (compiling the schema) can likewise overlap prefill.

The consequence for engines that run the scheduler one step ahead (SGLang's zero-overhead scheduler "runs one batch ahead" ([SGLang v0.4](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4)); vLLM's async scheduling) is that a constrained request cannot get its next mask until the previous token has come back to the host. Every engine in the next section is a different answer to where that wait goes.

## ***How We Got Here***
---
*Logits processors in Python in 2023, CPU-side bitmasks applied by a fused kernel in 2024, and in 2025 to 2026 the fight to keep that work off the critical path under CUDA graphs, async scheduling and speculative decoding.*

```mermaid
timeline
    title GPU side of constrained decoding
    2023 : Outlines and llama.cpp masks applied in Python or C++ logits processors
    2024 : XGrammar paper with packed bitmask and CPU-GPU overlap, November
         : SGLang v0.4 overlap scheduler with XGrammar backend, December
    2025 : vLLM V1 moves bitmask to the scheduler, January
         : llguidance lands in vLLM, SGLang, llama.cpp
         : Pre3 deterministic PDA, June
         : TensorRT-LLM guided decoding inside CUDA graphs with spec decoding
    2026 : XGrammar-2 for dynamic agent grammars, January to May
         : Grammar-as-a-Drafter, November
         : FACT GPU-resident schema DFAs, December
```

| When | What | Why it mattered for the GPU |
|---|---|---|
| 2023 | Per-request logits processors (Outlines, llama.cpp, Hugging Face) | Mask built and applied per request on the sampling path; the batch waits for the slowest |
| Nov 2024 | XGrammar paper and library ([arXiv](https://arxiv.org/html/2411.15100v3)) | Packed `int32` bitmask applied on the GPU, explicit CPU/GPU overlap; near-zero TPOT overhead in MLC-LLM (the CUDA kernel file carries a 2025 NVIDIA copyright, so it came later) |
| Dec 2024 | SGLang v0.4 ([LMSYS](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4)) | Scheduler overlap (1.1x throughput) and XGrammar backend "up to 10x faster" for JSON |
| Jan 2025 | vLLM structured decoding post ([vLLM](https://vllm.ai/blog/2025-01-14-struct-decode-intro)) | V1 plan: compute the bitmask once in the scheduler and broadcast it to GPU workers |
| 2025 | TensorRT-LLM guided decoding with overlap scheduler, CUDA graphs and one-model spec decoding ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)) | Host callbacks captured in CUDA graphs; masks per draft position |
| Jun 2025 | Pre3 ([arXiv](https://www.arxiv.org/pdf/2506.03887)) | Deterministic PDA cuts CPU work; lists GPU parallelization of grammar processing as future work |
| Nov to Dec 2026 | Grammar-as-a-Drafter ([arXiv](https://arxiv.org/pdf/2611.28349)); FACT ([arXiv](https://arxiv.org/abs/2612.09790)) | Grammar-forced tokens fill speculative rows; schema DFAs move onto the GPU |

## ***How It Works***
---
*First the kernel (Triton and CUDA), then the plumbing: zero-copy transfer, multi-threaded mask filling, vLLM's split step, TensorRT-LLM's host callbacks inside a CUDA graph, speculative masks, and the first GPU-resident automata.*

### The Mask Kernel in Triton

*One persistent grid of `NUM_SMS` programs walks (row, block) pairs; each program unpacks a slice of bits and stores $-\infty$ only where a bit is zero.*

XGrammar's Triton kernel, trimmed (from [apply_token_bitmask_inplace_triton.py](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar/kernels)):

```python
@triton.jit
def apply_token_bitmask_inplace_kernel(logits_ptr, bitmask_ptr, indices_ptr, num_rows,
        vocab_size, logits_strides, bitmask_strides, NUM_SMS: tl.constexpr, BLOCK_SIZE: tl.constexpr):
    pid = tl.program_id(0)
    num_blocks = tl.cdiv(vocab_size, BLOCK_SIZE)
    for work_id in tl.range(pid, num_rows * num_blocks, NUM_SMS):
        row_id = work_id // num_blocks
        block_offset = (work_id % num_blocks) * BLOCK_SIZE
        batch_id = row_id if indices_ptr is None else tl.load(indices_ptr + row_id)
        offsets = block_offset + tl.arange(0, BLOCK_SIZE)
        bitmask_offsets = block_offset // 32 + tl.arange(0, BLOCK_SIZE // 32)
        packed = tl.load(bitmask_ptr + batch_id * bitmask_strides + bitmask_offsets,
                         bitmask_offsets < bitmask_strides)
        masked = ((packed[:, None] >> tl.arange(0, 32)[None, :]) & 1) == 0
        masked = masked.reshape(BLOCK_SIZE)
        tl.store(logits_ptr + batch_id * logits_strides + offsets, -float("inf"),
                 (offsets < vocab_size) & masked)
```

Line by line:

- **`for work_id in tl.range(pid, ..., NUM_SMS)`**: a [[Persistent Kernels and Stream-K|persistent]] grid of one program per SM strides over every (row, vocabulary block) pair, so launch shape does not depend on batch size. The wrapper sets `BLOCK_SIZE = 4096` tokens.
- **`batch_id = ... indices_ptr`**: an optional index list lets the kernel touch only the rows that actually have a grammar; unconstrained rows in the same batch are skipped.
- **`bitmask_offsets = block_offset // 32 + ...`**: 4,096 tokens need 128 words, loaded as one contiguous, [[Memory Coalescing|coalesced]] read.
- **`(packed[:, None] >> arange(32)) & 1`**: broadcast each word against shifts 0 to 31, giving a 128 x 32 tile of bits, then flatten it so bit $j$ of word $k$ lines up with token $32k + j$.
- **`tl.store(..., -inf, mask)`**: a predicated store. Allowed logits are never read or written, so the kernel only *writes* (and only where needed); it never reads the logits at all.

vLLM's own copy (`_apply_grammar_bitmask_kernel`) is the same idea with a 2D grid of `(num_masks, cdiv(vocab, 8192))`, plus an indirection that maps each mask row to `(request, draft position)` and skips positions beyond that request's actual number of logits ([vLLM structured_outputs.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/structured_outputs.py)).

**How fast should it be?** A rough bound, worked for this note: if almost every token is masked (common inside JSON structure), the kernel writes nearly the whole logits tensor. At batch 256 that is 65.7 MB of bf16; at an H100 SXM's 3.35 TB/s that is about $65.7\,\text{MB} / 3.35\,\text{TB/s} \approx 20\,\mu\text{s}$, small next to a multi-millisecond decode step. It sits far left on the [[Roofline Model and Arithmetic Intensity|roofline]]: zero FLOPs, pure bandwidth.

### The CUDA Kernel's Fast Paths

*The native kernel (contributed by NVIDIA) reads 32 bits once, then handles each vector of logits in one of three ways.*

XGrammar's `apply_token_bitmask_inplace_cuda.cu` uses 256-thread blocks and vector types (`float4`-style packs of 4 fp32 or 8 fp16/bf16 values) when strides allow ([source](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar/kernels)):

```cpp
const uint32_t bitmask_val =
    (~bitmask_gmem_ptr[offset / 32] >> (bitmask_inner_idx * kAlignment)) & kPackedMask;
if (bitmask_val == 0) continue;                       // all allowed: touch nothing
if (bitmask_val == kPackedMask) {                     // all masked: one vector store of -inf
  *reinterpret_cast<PackedT*>(logits_gmem_ptr + offset) = PackedNegativeInfinity<T, PackedT>();
  continue;
}
// mixed: load the vector, patch masked lanes, store it back
```

- **`~bitmask ... >> ... & kPackedMask`**: invert so 1 means "mask this", then pull out the `kAlignment` bits that cover this thread's vector of logits.
- **`== 0`**: every lane allowed; no memory traffic at all for this vector.
- **`== kPackedMask`**: every lane masked; one 16-byte store, no load.
- **otherwise**: the only case that reads logits, a read-modify-write of one vector.

The host side picks how many bits each thread covers (4, 8, 16 or 32) from batch size and vocabulary, aiming for roughly 1,024 thread blocks across the whole batch, and registers a fake op so the kernel works under `torch.compile(fullgraph=True)` ([DeepWiki](https://deepwiki.com/mlc-ai/xgrammar/8.4-hardware-acceleration-kernels)). Per the same summary, Triton is the default GPU path; there is also a pure-PyTorch fallback (repeat each word 32 times, shift, `masked_fill_`) and an MLX kernel for Apple silicon.

### Getting the Mask onto the GPU

*vLLM does not copy the bitmask at all: the kernel reads it straight out of pinned host memory.*

vLLM's worker allocates the bitmask and the row-index list in a `UvaBufferPool`: a pinned CPU tensor with a device view of the same memory. The comment explains the choice: "The kernel reads each bitmask word once, so it reads them over UVA" ([structured_outputs.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/structured_outputs.py); [buffer_utils.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/buffer_utils.py)).

The reasoning is the standard zero-copy trade (see [[Unified Memory]] and [[Streams, Events and Async Execution]]): an explicit `cudaMemcpyAsync` to device memory costs a copy and an ordering dependency, and pays off only when the data is read many times. A 16 KB row read once by one kernel is cheaper to pull across the bus on demand. The pool rotates through several buffers so the CPU can write step $t+1$'s masks while the GPU may still be reading step $t$'s.

TensorRT-LLM takes the other route: masks are copied asynchronously to fixed GPU buffers on a dedicated grammar stream, with a CUDA event marking when they have landed ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)).

### Filling Masks in Parallel on the CPU

*Grammar matchers are independent per request, so mask filling is embarrassingly parallel across CPU threads; the GPU only sees the finished array.*

- **vLLM.** When more than 128 constrained requests are in a step and no speculative tokens are involved, it splits them into groups of 16 and submits them to a thread pool of `min(cpu_count // 2, 8)` workers, each writing its rows of the shared bitmask array; smaller batches fill serially ([vLLM structured_output](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/structured_output/__init__.py)).
- **XGrammar.** `BatchGrammarMatcher.batch_fill_next_token_bitmask` fills many matchers on C++ threads, defaulting to half the hardware threads ([XGrammar matcher](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar)).
- **llguidance.** Its slicer optimization targets exactly the masks that are expensive on the CPU: nearly-full masks inside JSON strings or comments. It precomputes masks for a few "unconstrained" slices like `[^"\\\x00-\x1F\x7F]{1,10}` and reuses them, which is why its average drops from about 1.5 ms (full computation) to under 50 μs ([optimizations.md](https://github.com/guidance-ai/llguidance/blob/main/docs/optimizations.md); [README](https://github.com/guidance-ai/llguidance)).

### Overlap in vLLM

*vLLM splits one engine step into "launch the forward pass", "compute masks on the CPU", and "sample with masks".*

The synchronous engine step reads, in order: `execute_model(scheduler_output, non_block=True)`, then `get_grammar_bitmask(scheduler_output)`, then `sample_tokens(grammar_output)` ([core.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/engine/core.py)). Because the first call does not block, the bitmask is computed while the GPU runs the model.

```mermaid
sequenceDiagram
    participant C as Engine core (CPU)
    participant M as Grammar matchers (CPU threads)
    participant G as GPU worker
    C->>G: execute_model(step t), non-blocking
    activate G
    C->>M: get_grammar_bitmask(step t)
    M-->>C: bitmask rows (pinned host memory)
    G-->>C: forward done, logits on GPU
    deactivate G
    C->>G: sample_tokens(bitmask)
    G->>G: mask kernel reads bitmask over UVA, then sampler
    G-->>C: sampled tokens
    C->>M: accept tokens, advance grammars
```

With async scheduling and a batch queue, vLLM looks at `pending_structured_output_tokens`: if a constrained request still has a token in flight from the previous step, it cannot know that request's grammar state, so it parks the step as `deferred_step` and computes the bitmask and samples only once the earlier output has been processed. Otherwise it fills the bitmask and calls `sample_tokens(..., non_block=True)` straight away ([core.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/engine/core.py)). That deferral is the sync point from [[#One Sync Point per Step|Foundations]] made explicit.

### Overlap Inside a CUDA Graph - TensorRT-LLM

*If the forward pass, drafting and sampling are all one CUDA graph, there is no gap on the host to compute a mask. TensorRT-LLM puts the host work into the graph as a callback.*

The TensorRT-LLM and XGrammar teams describe the problem: one-model speculative decoding captures draft forward, target forward and sampling in a single [[CUDA Graphs|CUDA graph]], so "the usual synchronization point doesn't exist" between replay and sampling ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)). Their fix uses `cudaLaunchHostFunc`, which enqueues a host function on a stream. A host function "should not call any CUDA API," which is exactly what lets it be ordered by events and captured into a graph.

```mermaid
flowchart LR
    subgraph GS["Grammar stream"]
        W1["wait: token event (t-1)"] --> H["host callback: advance grammar, fill masks"] --> CP["async copy masks to GPU"] --> ME["record mask event"]
    end
    subgraph FS["Forward stream"]
        F["model forward (t)"] --> W2["wait: mask event"] --> A["apply mask kernel"] --> S["sample"] --> TC["copy tokens to host, record token event"]
    end
    ME -.-> W2
    TC -.-> W1
```

Engineering details from the post:

- **Fixed buffers and slots.** Request states, grammar states, a new-tokens tensor and the mask tensor live at fixed addresses; each request holds a slot in `[0, max_batch_size)` until it finishes, because a replayed graph can only see the pointers it captured.
- **Logits shape `(batch * (1 + max_draft), vocab)`**, with a per-row flag so the mask kernel skips rows that have no grammar.
- **A custom binding.** CUDA-Python and CuPy host-function bindings broke under graph replay (wrapper data appeared to be freed after the first run), so TensorRT-LLM wrote a nanobind `launch_hostfunc` that keeps its data alive while capturing, exposed as a `hostfunc` decorator, and a `CapturableGuidedDecoder`.
- **Races and deadlocks.** Callbacks read a `GuidedRequest` snapshot through a queue so iteration $i$'s callback never sees iteration $i+1$'s state. A callback takes the CUDA mutex then the GIL, while the Python main thread can take the GIL then the CUDA mutex: `torch.compile` kernels and some synchronized device-to-host copies hold the GIL during CUDA work, so `torch.compile` is disabled when callbacks run Python. The post names free-threaded Python (PEP 703) as a longer-term fix.

### Masks for Speculative Decoding

*A request with $k$ draft tokens needs $k+1$ masks per step, computed by advancing the grammar through the drafts and rolling it back afterwards.*

vLLM allocates `max_batch_size * (1 + num_speculative_tokens)` bitmask rows; each request owns a fixed block of `mask_stride` rows. For each draft position it fills a mask, then calls `accept_tokens` with that draft token; once a draft is illegal or is padding, later rows are filled as "no grammar applied" (the verifier will reject them anyway); at the end it calls `rollback` by the number of advances so the grammar is back at the last accepted token ([vLLM structured_output](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/structured_output/__init__.py)). That serial advance-fill-advance loop is why vLLM's parallel fill path is disabled when speculative tokens are present.

TensorRT-LLM reports what masking the *drafter* buys (draft length 3, H200) ([TRT-LLM blog](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)):

| Dataset, model | EAGLE3 with draft grammar | EAGLE3 without | NGram |
|---|---|---|---|
| JSON Mode Eval, Llama 3.1 8B | 2.86 | 2.65 | 2.59 |
| JSON Schema Bench, Llama 3.1 8B | 2.55 | 2.33 | 1.89 |
| JSON Schema Bench, Llama 3.3 70B | 2.50 | 2.30 | 1.87 |

(Average acceptance length, including the bonus token.) The gain is smaller than the authors expected, and draft-side masks cost extra kernels in the drafting loop plus CPU time that can leave GPU bubbles. EAGLE3's drafter uses a pruned 32k vocabulary, so a `d2t` map from draft to target IDs is fused into the mask kernel. Speedups reach "up to ~2x for batch size 1." See [[Speculative Decoding]] and [[Multi-Token Prediction]].

Grammar-as-a-Drafter (Google, November 2026) turns the grammar into a drafter: tokens the grammar forces (only one legal option) are written into the draft row and accepted without verification, lifting acceptance length from 2.06 to 5.43 for MTP on Qwen3.5-0.8B. Accepting those slots unverified gives up the lossless guarantee, and the experiments ran on TPU v7x, not GPUs ([arXiv 2611.28349](https://arxiv.org/pdf/2611.28349)).

### Moving the Automaton onto the GPU

*When the constraint is a bounded, regular schema, the mask is a table lookup, and table lookups are what GPUs do well.*

The CPU split exists because general grammars need stacks and backtracking (see [[Grammar-Constrained Decoding]]). A large class of real constraints is simpler: function-call schemas with fixed fields, enums and bounded nesting are regular, so they compile to a DFA over *tokens*, and a DFA step is `next = table[state][token]`. That is the same move as [[GPU Regex and Automata Matching]], applied over the vocabulary instead of bytes.

FACT (Qin, Shi, Hu, Li and Cao, posted December 8, 2026) builds on that observation ([arXiv 2612.09790](https://arxiv.org/abs/2612.09790); abstract via [arXivSignals](https://arxivsignals.io/papers/2612.09790)):

- a **Compact Schema Builder** precompiles schemas into compact, tokenizer-aware DFA tables kept in GPU memory;
- a **GPU Batch Constraint Executor** computes valid-token masks and DFA state updates for all active requests in batched GPU table lookups, removing the per-step CPU round-trip;
- it reports **2.02x average tokens/s** over prior constrained-decoding backends on large-batch, multi-schema function-calling workloads, with 100% schema-valid outputs.

The table layout, kernel thread mapping and per-batch numbers were not checked for this note (the full paper could not be fetched during this run).

The Outlines FSM index from 2023 is the CPU ancestor of this idea: a precomputed map from automaton state to legal tokens. Pre3's deterministic pushdown automaton (June 2025) goes partway for context-free grammars by removing nondeterminism so transitions can be precomputed, and names GPU parallelization of grammar processing as future work ([Pre3](https://www.arxiv.org/pdf/2506.03887)).

## ***Where It Is Now***
---
*As of December 10, 2026: every major engine computes masks on the CPU, ships a packed bitmask, applies it with a fused kernel just before sampling, and hides the CPU work behind the forward pass. GPU-resident automata are a research result for bounded schemas.*

| Engine (Dec 2026) | Mask computation | Transfer | Apply kernel | Overlap |
|---|---|---|---|---|
| vLLM main ([commit 7d68d76](https://github.com/vllm-project/vllm/tree/7d68d76fe03be6fb6cf637b5d269471454e259f6), Dec 10, 2026) | XGrammar, llguidance or Outlines on CPU; thread pool above 128 requests | Zero-copy read from pinned host memory | Triton, 8,192-token blocks, row indirection for spec decoding | `execute_model` and bitmask in parallel; sampling deferred while a constrained token is in flight |
| TensorRT-LLM | XGrammar or llguidance in a host callback | Async copy on a grammar stream | Mask kernel with no-grammar row skip and fused draft-to-target vocab map | Callback captured in CUDA graph; works with overlap scheduler, one-model EAGLE3/MTP, disaggregated serving |
| SGLang | XGrammar default; Outlines and llguidance options | Backend bitmask (not checked for this note) | Backend helpers (not checked for this note) | Overlap scheduler runs one batch ahead |
| XGrammar library ([main, Dec 6, 2026](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f)) | C++ matcher; batch matcher with threads | Caller's choice | Triton (default), CUDA, CPU, torch.compile, MLX | Designed for overlap since the 2024 paper |

Recent research directions:

- **GPU-resident constraint execution** for bounded schemas (FACT, December 2026), aimed at agent serving where hundreds of requests carry different tool schemas.
- **Grammar as a source of free tokens** for speculative decoding (Grammar-as-a-Drafter, November 2026; TensorRT-LLM's draft-side masks).
- **Cheaper CPU work** so overlap holds at larger batches: XGrammar-2's dynamic grammars for tool calls compile in about 10 ms ([Li et al., 2026](https://arxiv.org/html/2601.04426v3)), Pre3's DPDA, llguidance's slicer.

## ***Trade-offs & Open Problems***
---
*Most of the open problems are about the seam: where to wait, which processor owns the automaton, and how to keep host work compatible with graphs, async scheduling and speculation.*

| Choice | Benefit | Cost |
|---|---|---|
| CPU masks, GPU apply (status quo) | Any grammar, including recursive CFGs and dynamic tool grammars | Needs CPU threads that scale with batch; tail masks stall the whole step |
| GPU-resident DFA tables (FACT) | No host round-trip; masks scale with GPU parallelism | Regular, bounded schemas only; table size grows with states x vocabulary; compile step per schema |
| Zero-copy bitmask (vLLM) | No copy, no extra stream ordering | Every kernel read crosses the bus; fine for read-once data only |
| Async copy plus events (TRT-LLM) | Mask sits in HBM, works inside graphs | Fixed buffers, slot management, more synchronization code |
| Host callback in CUDA graph | Keeps one-model spec decoding and graphs | GIL and CUDA-mutex deadlocks; Python bindings must be audited |
| Masking the drafter | Higher acceptance (2.33 to 2.55 in the table above) | Extra kernels and exposed CPU time in the draft loop |
| Accepting grammar-forced drafts unverified | Many more tokens per step | Not lossless; tokenization can drift from what masking would produce |

Open problems:

- **Context-free grammars on the GPU.** Stacks, Earley charts and backtracking are divergent, memory-irregular work. Ideas from [[GPU CSV and JSON Parsing]] (logical stacks computed by scan) work for parsing *known* input; doing it speculatively over 128k candidate tokens per step is unsolved.
- **Straggler masks.** Because sampling waits for every mask, one slow schema sets the step time for the batch. Per-request deadlines, splitting slow requests into their own batches, or falling back to unconstrained-then-verify are all open designs.
- **Async scheduling.** A step that must wait for its previous token gives up the one-step-ahead overlap that engines added for throughput; mixed batches of constrained and free requests make the trade-off workload-dependent.
- **Determinism.** The mask changes which tokens the sampler can pick but not the logits themselves, so batch-invariance concerns from [[Deterministic and Batch-Invariant Kernels]] still apply to the logits before masking.
- **Quality.** All of this machinery enforces syntax; masking still distorts the model's distribution, as discussed in [[Grammar-Constrained Decoding]].

## ***Resources***
---
*Code first (the kernels are short and readable), then the engine write-ups, then papers.*

- [XGrammar kernels (Triton, CUDA, CPU, torch.compile, MLX)](https://github.com/mlc-ai/xgrammar/tree/e9413e1acf88f24c28e11cc9f31862b8411ae19f/python/xgrammar/kernels) and [bitmask ops docs](https://xgrammar.mlc.ai/docs/api/python/bitmask_ops.html)
- [DeepWiki: XGrammar hardware acceleration kernels](https://deepwiki.com/mlc-ai/xgrammar/8.4-hardware-acceleration-kernels) (secondary summary of the kernel code)
- [Dong et al., XGrammar, MLSys 2025](https://arxiv.org/html/2411.15100v3), §3.5 on overlapping mask generation with inference
- vLLM source at commit 7d68d76 (Dec 10, 2026): [worker structured_outputs.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/structured_outputs.py), [structured_output manager](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/structured_output/__init__.py), [engine core](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/engine/core.py), [buffer_utils.py](https://github.com/vllm-project/vllm/blob/7d68d76fe03be6fb6cf637b5d269471454e259f6/vllm/v1/worker/gpu/buffer_utils.py)
- [vLLM: Structured Decoding in vLLM, a gentle introduction (Jan 2025)](https://vllm.ai/blog/2025-01-14-struct-decode-intro)
- [TensorRT-LLM tech blog 12: Combining Guided Decoding and Speculative Decoding](https://nvidia.github.io/TensorRT-LLM/blogs/tech_blog/blog12_Combining_Guided_Decoding_and_Speculative_Decoding.html)
- [llguidance README](https://github.com/guidance-ai/llguidance) and [optimizations (slicer)](https://github.com/guidance-ai/llguidance/blob/main/docs/optimizations.md)
- [SGLang v0.4 (Dec 2024)](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4)
- [Pre3, deterministic pushdown automata (Jun 2025)](https://www.arxiv.org/pdf/2506.03887)
- [Li et al., XGrammar-2 (2026)](https://arxiv.org/html/2601.04426v3)
- [Zhang and Arora, Grammar-as-a-Drafter (Nov 2026)](https://arxiv.org/pdf/2611.28349)
- [Qin et al., FACT (Dec 2026)](https://arxiv.org/abs/2612.09790); abstract summary via [arXivSignals](https://arxivsignals.io/papers/2612.09790)

## ***Related Notes***
---
*The Compilers note holds the parsing algorithms; the notes below cover the GPU machinery this one leans on.*

- [[Grammar-Constrained Decoding]] — The CPU side: FSM indexes, pushdown automata, Earley, XGrammar and llguidance internals.
- [[Top-k and Sampling Kernels]] — What runs right after the mask is applied.
- [[GPU Regex and Automata Matching]] — Table-driven automata on GPUs, the basis for GPU-resident token DFAs.
- [[GPU CSV and JSON Parsing]] — Pushdown parsing of known JSON on the GPU with logical stacks and scans.
- [[CUDA Graphs]] — Why one-model speculative decoding leaves no host gap, and how host nodes fit in.
- [[Streams, Events and Async Execution]] — Grammar stream, mask events and async copies.
- [[Unified Memory]] — Zero-copy pinned host memory and when reading over the bus wins.
- [[Persistent Kernels and Stream-K]] — The persistent grid in XGrammar's Triton kernel.
- [[Memory Coalescing]] — Contiguous bitmask and logits accesses.
- [[Roofline Model and Arithmetic Intensity]] — Why the mask kernel is pure bandwidth.
- [[Triton]] — The language of the default apply kernel.
- [[Kernel Fusion]] — Folding the mask (and vocab remapping) into neighboring sampling work.
- [[Coherent CPU-GPU Superchips]] — Faster host-device links for host-resident masks.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducibility of the logits being masked.
- [[GPU Tokenization for LLMs]] — The vocabulary the masks index into.
- [[Speculative Decoding]] — Draft trees and verification that multiply mask rows.
- [[Multi-Token Prediction]] — MTP drafters used with guided decoding.
- [[LLM Serving]] — The schedulers that host this overlap.
- [[Lexing and Parsing]] — Automata theory behind the grammars.
- [[Speculative Decoding Kernels and Verification]] — The verify step and sampling kernels that grammar masks plug into.
