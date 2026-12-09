---
tags:
  - compilers
  - ml-compilers
  - determinism
  - reproducibility
  - batch-invariance
  - torchinductor
  - xla
  - triton
  - autotuning
  - floating-point
  - llm-inference
status: complete
sources:
  - https://openxla.org/xla/determinism
  - https://www.github.com/openxla/xla/pull/12520
  - https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md
  - https://pytorch.org/docs/1.7.0/generated/torch.set_deterministic.html
  - https://pytorch.org/docs/1.8.0/generated/torch.use_deterministic_algorithms.html
  - https://pytorch.org/blog/pytorch-2-10-release-blog/
  - https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py
  - https://github.com/pytorch/pytorch/blob/main/torch/_inductor/choices.py
  - https://github.com/pytorch/pytorch/blob/main/torch/_inductor/ir.py
  - https://github.com/pytorch/pytorch/blob/main/torch/_inductor/runtime/triton_heuristics.py
  - https://github.com/pytorch/pytorch/blob/main/torch/_inductor/select_algorithm.py
  - https://github.com/pytorch/pytorch/pull/164905
  - https://dev-discuss.pytorch.org/t/what-is-the-split-strategy-for-large-dimensional-reduction-operations-in-triton-code-generation/1268
  - https://drisspg.github.io/nuggets/FlexAttention-Determinism
  - https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
  - https://deepwiki.com/thinking-machines-lab/batch_invariant_ops
  - https://docs.vllm.ai/en/latest/features/batch_invariance/
  - https://docs.vllm.ai/en/stable/api/vllm/model_executor/determinism/batch_invariant/
  - https://monishver11.github.io/blog/2026/eagle-test-dp/
  - https://docs.sglang.io/advanced_features/deterministic_inference.html
  - https://arxiv.org/pdf/2608.14376
  - https://arxiv.org/pdf/2611.10611
  - https://arxiv.org/pdf/2611.10334
  - https://docs.nvidia.com/megatron-core/developer-guide/latest/apidocs/core/core.ssm.ops.determinism.html
  - https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html
  - https://developer.nvidia.com/gtc/2019/video/s9911
  - https://github.com/NVIDIA/framework-reproducibility
created: 2026-11-29
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Same Program, Different Bits|Same Program, Different Bits]]
    - [[#Three Clocks for Nondeterminism|Three Clocks for Nondeterminism]]
    - [[#Determinism Is a Property of the Whole Pipeline|Determinism Is a Property of the Whole Pipeline]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where a Compiler Changes the Reduction Order|Where a Compiler Changes the Reduction Order]]
    - [[#Worked Example: Inductor's Split Reductions Follow the Batch|Worked Example: Inductor's Split Reductions Follow the Batch]]
    - [[#Taming Autotuning|Taming Autotuning]]
    - [[#Deterministic Lowerings|Deterministic Lowerings]]
    - [[#Inductor's Deterministic, Strict and Batch-Invariant Modes|Inductor's Deterministic, Strict and Batch-Invariant Modes]]
    - [[#Overriding Ops Below the Compiler|Overriding Ops Below the Compiler]]
    - [[#Fixing the Shape Instead of the Kernel|Fixing the Shape Instead of the Kernel]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An ML compiler decides how every sum in a model is split up, and floating-point sums give different bits when the split changes. Making compiled models reproducible means pinning the compiler's choices, not just the kernels.*

- **This is the compiler half of a kernel story.** The kernel half (split-K, split-KV, atomics, reproducible accumulators, the Thinking Machines result of 80 distinct answers from 1,000 temperature-0 runs) is in [[Deterministic and Batch-Invariant Kernels]]. This note covers the choices that [[ML Compilers]] such as TorchInductor and XLA make on your behalf, and the switches that pin them.
- **Compilers add three sources of drift that eager code does not have.** *Autotuning* picks a kernel or tile config by timing, and timing is noisy, so two compiles can pick different numerics. *Shape-dependent heuristics* such as Inductor's split reductions choose a different reduction tree for a different batch size. *Fusion and contraction* turn `a*b + c` into an FMA or regroup a reduction, depending on block size.
- **The switches.** XLA: `--xla_gpu_exclude_nondeterministic_ops`, `--xla_gpu_autotune_level=0` and `--xla_fail_on_autotune_cache_miss` ([OpenXLA](https://openxla.org/xla/determinism)). PyTorch: `torch.use_deterministic_algorithms(True)` also turns on Inductor's deterministic mode, which skips numerics-affecting on-device benchmarking ([PyTorch docs](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)); `torch.compile` has respected it since 2.10 ([PyTorch 2.10](https://pytorch.org/blog/pytorch-2-10-release-blog/)).
- **Batch invariance is the harder target.** Run-to-run determinism holds the batch fixed; batch invariance asks that one request's bits not depend on what it was batched with. Compilers specialise on shapes, so they break it by default. Inductor's main branch now has a `batch_invariant` config ("stable per-sample compiled kernel across batch sizes. Implies deterministic.") and a `numerics="strict"` mode ([Inductor config](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py)).
- **Where it is now (Nov 2026).** Serving engines mostly route around the compiler: vLLM's `VLLM_BATCH_INVARIANT=1` (beta) swaps in its own Triton kernels and, on Ada, Hopper and Blackwell, runs without `torch.compile` using breakable CUDA graphs ([vLLM docs](https://docs.vllm.ai/en/latest/features/batch_invariance/)). Research is moving the fix back into the toolchain: pin the batch-dependent choices (DETENT) or fix the shape the compiled graph sees (CoRun, [arXiv 2608.14376](https://arxiv.org/pdf/2608.14376)).

## ***The Problem***
---
*Eager PyTorch runs the same library kernel for the same op, so its numerics are stable for a given shape. A compiler generates and chooses kernels, and each choice is a chance for the bits to move.*

Take one decoder layer. In eager mode, `x.sum(dim=-1)` calls one ATen kernel whose reduction strategy depends on the shape and the GPU, and that is it. Under `torch.compile`, the same line goes through TorchDynamo, AOTAutograd and TorchInductor, which:

1. **Fuses** the sum with the ops around it into one Triton kernel ([[Kernel Fusion]]), so its loop structure is now the compiler's, not ATen's.
2. **Picks a reduction strategy** from the shape: one-pass, persistent, split into two kernels, or cooperative across thread blocks.
3. **Picks a tile config** (`XBLOCK`, `R0_BLOCK`, `num_warps`) for that kernel, by heuristic or by benchmarking a handful of candidates.
4. **Lets Triton's backend contract** multiplies and adds into FMAs, which changes rounding.

Each step is a legitimate optimisation. Each also changes the order in which floating-point numbers are added, and [[Floating-Point Semantics|floating-point addition is not associative]]. The result is a family of symptoms:

| Symptom | Compiler mechanism | Who it hurts |
|---|---|---|
| Two `torch.compile` runs of the same script give different bits | Autotuning picked a different config each time (timing noise) | Debugging, regression tests, training replay |
| Compiled output differs from eager | Fusion, different reduction tree, FMA contraction | Anyone validating a compiled model against eager |
| Same request, different answer under load | Shape-specialised heuristics (split reductions, tile sizes) depend on batch size | [[LLM Serving]], evals, RL rollouts |
| Recompiling with a warm cache gives different bits than a cold compile | Cached autotune result vs fresh benchmark | CI, multi-node jobs |
| Gradients for some inputs drift but not others | One autotuned reduction kernel feeds only some outputs | Training ([FlexAttention case](https://drisspg.github.io/nuggets/FlexAttention-Determinism)) |

The RL case is the one that made this urgent. On-policy RL wants the sampler (vLLM, SGLang) and the trainer (FSDP, Megatron) to assign identical probabilities to the same tokens. If either side's compiler picks a different reduction order than the other, the policy is quietly off-policy ([Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/); see [[RL for Reasoning]]).

## ***Foundations***
---
*Three ideas carry the topic: the same mathematical program has many floating-point programs, nondeterminism can enter at compile time, launch time or run time, and determinism only holds if every stage of the pipeline pins its choices.*

### Same Program, Different Bits

A reduction over $n$ values has many valid evaluation orders. A sequential loop computes

$$
s = (((x_1 + x_2) + x_3) + \dots) + x_n
$$

while a split reduction with $k$ splits computes

$$
s = \sum_{j=1}^{k} \Big( \sum_{i \in S_j} x_i \Big)
$$

with each inner sum itself a tree inside a thread block. *In plain English: both are "the sum", but they round at different points, so the last few bits differ.* Each rounding step adds a relative error of at most $u$ (unit roundoff, $2^{-24}$ for fp32), and the error bound for a sum depends on the tree's depth, so different trees give different, equally valid, answers. The deeper treatment is in [[Floating-Point Semantics]]; the GPU mechanics are in [[Parallel Reduction and Scan]].

The same applies to contraction. `a*b + c` rounded twice is not `fma(a, b, c)` rounded once. Whether the backend fuses them depends on what the instruction selector sees, which depends on block size. Inductor's config says so directly: "Which multiply-adds become FMAs can depend on the block size" ([Inductor config](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py)).

### Three Clocks for Nondeterminism

OpenXLA's determinism guide splits the sources into two clocks, compile time and run time ([OpenXLA](https://openxla.org/xla/determinism)). Serving adds a third: the shape a given request happens to be compiled or launched with.

| When | Source | Example | Fixed by |
|---|---|---|---|
| **Compile time** | Autotuning by timing | XLA benchmarks cuBLAS, cuDNN, Triton and native emitters; thermal and clock noise can pick a different winner across compiles | Persisted autotune results, or autotuning off |
| **Run time** | Atomics, unordered scatter | `scatter` with atomic adds from uncoordinated threads | Deterministic lowering (sort, then segmented reduce) |
| **Launch shape** | Shape-specialised heuristics | Inductor splits a reduction only when there are few outputs; split-K when M is small | Shape-independent strategies, or a fixed shape |

The third clock is what separates *run-to-run determinism* (same inputs, same batch, same bits) from *batch invariance* (same request, any batch, same bits). The four strengths of determinism, up to GPU-to-GPU, are laid out in [[Deterministic and Batch-Invariant Kernels#Four Strengths of Determinism|the kernel note]].

### Determinism Is a Property of the Whole Pipeline

A compiled model is the product of many layers, and any one of them can reintroduce a choice:

```mermaid
flowchart LR
    subgraph Capture["Graph capture"]
        D[TorchDynamo / jax.jit<br/>guards on shapes]
    end
    subgraph Graph["Graph compiler"]
        F[Fusion and<br/>decompositions]
        H[Reduction strategy<br/>split / persistent / cooperative]
    end
    subgraph Kernel["Kernel selection"]
        A[Autotuning:<br/>Triton configs, cuBLAS,<br/>cuDNN, CUTLASS]
    end
    subgraph Codegen["Codegen"]
        T[Triton / LLVM / PTX<br/>FMA contraction]
    end
    subgraph Runtime["Runtime"]
        R[Atomics, collectives,<br/>CUDA graph bucket]
    end
    D --> F --> H --> A --> T --> R
    H -. "depends on batch size" .-> X((bits))
    A -. "depends on timing" .-> X
    T -. "depends on block size" .-> X
    R -. "depends on scheduling" .-> X
```

This is why a single "deterministic" flag in a framework has to reach into the compiler: `torch.use_deterministic_algorithms(True)` picks deterministic ATen kernels *and* switches Inductor into its deterministic mode ([PyTorch docs](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)). Determinism of the compiler's *output binary* is a neighbouring but different problem, covered in [[Reproducible Builds]]; an ML compiler can emit byte-identical code that still gives different numbers per batch size.

## ***How We Got Here***
---
*Determinism started as a framework problem (pick deterministic library kernels), became a compiler problem when frameworks started generating kernels, and became a serving problem when LLM batching made batch size a hidden input.*

```mermaid
timeline
    title Determinism in ML frameworks and compilers
    2019 : NVIDIA GTC talk "Determinism in Deep Learning"
         : NVIDIA framework-determinism project for TensorFlow
    2020 : PyTorch 1.7 adds torch.set_deterministic (beta)
    2021 : PyTorch 1.8 renames it torch.use_deterministic_algorithms
    2024 : XLA adds --xla_gpu_exclude_nondeterministic_ops (May)
    2025 : Thinking Machines shows batch size breaks LLM determinism (Sep)
         : Inductor deterministic mode picks reduction configs by heuristic
    2026 : PyTorch 2.10 - torch.compile respects deterministic mode (Jan)
         : vLLM and SGLang ship batch-invariant modes
         : Inductor gains batch_invariant and strict numerics configs
         : CoRun and DETENT move the fix to shapes and kernel selection
```

- **Library era (2019 to 2021).** NVIDIA's GTC 2019 talk "Determinism in Deep Learning" and its repository (first `tensorflow-determinism`, then `framework-determinism`, renamed `framework-reproducibility` in Feb 2023) tracked GPU nondeterminism in the frameworks and how to switch it off ([GTC 2019](https://developer.nvidia.com/gtc/2019/video/s9911); [NVIDIA repo](https://github.com/NVIDIA/framework-reproducibility)). PyTorch's answer was a global switch: `torch.set_deterministic` in the 1.7 docs, renamed `torch.use_deterministic_algorithms` by 1.8, which raises a `RuntimeError` on any op with no deterministic implementation and requires `CUBLAS_WORKSPACE_CONFIG=:4096:8` or `:16:8` for cuBLAS ([1.7 docs](https://pytorch.org/docs/1.7.0/generated/torch.set_deterministic.html); [1.8 docs](https://pytorch.org/docs/1.8.0/generated/torch.use_deterministic_algorithms.html)).
- **Compiler era (2024 to 2025).** Once XLA and Inductor generated kernels and autotuned them, "deterministic library kernels" was not enough. XLA added `--xla_gpu_exclude_nondeterministic_ops` in May 2024 so that autotuning itself could run with nondeterministic ops excluded; the older `--xla_gpu_deterministic_ops` was described as a superset of it ([XLA PR 12520](https://www.github.com/openxla/xla/pull/12520)). In Inductor, deterministic mode first bypassed autotuning for pointwise kernels and pinned a "fairly arbitrary" reduction config; PR 164905 (late 2025) kept autotuning for pointwise kernels, which cannot change numerics, and switched reductions to a heuristic choice ([PR 164905](https://github.com/pytorch/pytorch/pull/164905)).
- **Serving era (late 2025 to 2026).** Thinking Machines showed that the LLM forward pass is run-to-run deterministic but not batch invariant ([Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)). The fix they published, `batch_invariant_ops`, worked *below* the compiler by replacing ops at PyTorch's dispatcher. Serving engines followed that route. The compiler-side follow-ups came in 2026: `torch.compile` respecting deterministic mode in 2.10 ([PyTorch 2.10](https://pytorch.org/blog/pytorch-2-10-release-blog/)), and Inductor configs for batch invariance and eager-matching numerics.

## ***How It Works***
---
*The techniques fall into four groups: stop the compiler from choosing by timing, replace nondeterministic lowerings, make shape-dependent choices shape-independent, or hold the shape fixed so the choice never changes.*

### Where a Compiler Changes the Reduction Order

| Compiler decision | What changes | Batch-dependent? | Deterministic-mode handling |
|---|---|---|---|
| **Split reduction** (two kernels: partial sums, then a final sum) | Number of partial sums | Yes: split only when there are few outputs | Not switched off by deterministic mode; `split_reductions=False` turns it off globally |
| **Cooperative reduction** (thread blocks synchronise to finish one reduction) | Partition across blocks | Yes, same trigger as split | Mutually exclusive with split reductions ([config](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py)) |
| **Reduction tile config** (`XBLOCK`, `R0_BLOCK`, `num_warps`) | Tree inside a block | Yes, if picked per shape | Filtered to one config by heuristic |
| **Dynamic RBLOCK scaling** (resize the reduction block to device occupancy) | Tree inside a block | Yes | Disabled in deterministic mode ([heuristics](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/runtime/triton_heuristics.py)) |
| **Template autotuning** (Triton GEMM, CUTLASS, cuBLAS) | Whole GEMM algorithm, split-K, tile | Yes | Replaced by `pick_deterministic_choice` without benchmarking ([select_algorithm.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/select_algorithm.py)) |
| **Scan split** | Order of the prefix sum | Yes | Not used when deterministic algorithms are on; falls back to ATen ([ir.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/ir.py)) |
| **FMA contraction** in Triton | Rounding of `a*b + c` | Through block size | `enable_fp_fusion` off in deterministic mode |

### Worked Example: Inductor's Split Reductions Follow the Batch

Inductor splits a reduction "when a reduction has a small number of outputs" because otherwise most SMs sit idle; Edward Yang's explanation is that splitting "lets us get full utilization at the cost of one small final reduction at the end" ([dev-discuss](https://dev-discuss.pytorch.org/t/what-is-the-split-strategy-for-large-dimensional-reduction-operations-in-triton-code-generation/1268)). The heuristic is `reduction_split_factor` in `torch/_inductor/choices.py`. For an inner (row-wise) reduction it reads, in simplified form:

```python
# torch/_inductor/choices.py (PyTorch main, Nov 2026), simplified
if numel_hint >= 2 * num_sm:            # enough output rows: don't split
    return 1
if reduction_numel_hint <= no_split_threshold:   # 8192 below Blackwell
    return 1
if reduction_numel_hint * numel_hint <= warp_size * num_sm * threads_per_sm:
    split_size = warp_size                       # tiny problem
elif ... < 512 * num_sm * threads_per_sm:
    # aim for num_sm * threads_per_sm / (2 * 256) blocks, snapped to a divisor
    ...
return ceil(reduction_numel / (split_size * 256))   # 256 = 8 warps x 32
```

Here `numel_hint` is the number of outputs (rows) and `reduction_numel_hint` the length of each row. Run the logic for a row-wise sum over a 151,936-wide row (a vocabulary-sized logit row) on an H100 (132 SMs, 2,048 threads per SM). The rows are tokens in the batch. Reproducing the function in plain Python gives:

| Rows in the batch | Splits chosen | Partial sums per row |
|---|---|---|
| 1 to 56 | 19 | 19 partials, then a final sum |
| 57 to 64 | 10 | 10 |
| 128 | 5 | 5 |
| 263 | 3 | 3 |
| 264 and up | 1 | one pass, no split |

*In plain English: the same row of logits is summed as 19 pieces when the batch has 8 requests and as one piece when it has 300.* The low bits of a log-softmax normaliser therefore depend on server load, which is exactly the RMSNorm and split-K story from the Thinking Machines post, produced here by a compiler heuristic rather than a hand-written kernel. (The table is this note's reproduction of the heuristic on Nov 29, 2026; the thresholds differ on Blackwell, where the no-split threshold is 32,768 or 40,960 instead of 8,192, and change as the code changes.) With a dynamic batch dimension, Inductor makes the choice once from a size hint, so the kernel is fixed but tuned for one size; with static shapes, or a recompile per CUDA-graph capture size, each batch size can get a different tree.

The fixes, from bluntest to most targeted: set `split_reductions=False` (always one pass, slow at small batch), pin a fixed split count for every batch size (the "fixed split-KV size" idea from the kernel note, applied by the compiler), or compile once for a fixed shape.

### Taming Autotuning

Autotuning chooses by timing, and timing is not a pure function of the program. OpenXLA lists the noise sources: "thermal throttling, clock scaling, or OS scheduling" can make "different kernel binaries to be selected/generated as the winner across separate compilation runs" ([OpenXLA](https://openxla.org/xla/determinism)). Three strategies, used by every stack:

1. **Persist the decision.** Tune once, save the winners, and refuse to tune again. XLA: `--xla_fail_on_autotune_cache_miss` makes a missing cache entry a `NotFound` compile error, "completely avoiding live hardware benchmarking" ([OpenXLA](https://openxla.org/xla/determinism)). Megatron Core's Mamba kernels use Triton's cached autotuning (`TRITON_CACHE_AUTOTUNING=1`, Triton 3.4.0+) in deterministic mode ([Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/apidocs/core/core.ssm.ops.determinism.html)). This is the same idea as [[Persistent Compiler Caches]], used for reproducibility rather than compile time.
2. **Choose without timing.** XLA's `--xla_gpu_autotune_level=0` "selects default or first valid configurations". Inductor's deterministic mode calls `pick_deterministic_choice` instead of benchmarking GEMM templates, and for reductions `filter_reduction_configs_for_determinism` keeps one config by fixed rules: skip configs with too-small `RBLOCK`, prefer the second-largest `RBLOCK`, then the second-largest `num_warps`, then the second-largest `XBLOCK` ([triton_heuristics.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/runtime/triton_heuristics.py)). Megatron Core without the cache picks "the cheapest config by block size times stages" ([Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/apidocs/core/core.ssm.ops.determinism.html)).
3. **Tune only what cannot change numerics.** A pointwise kernel computes each output from its own inputs, so any tile config gives the same bits. Since PR 164905, Inductor's deterministic mode still autotunes pointwise kernels and only constrains reductions ([PR 164905](https://github.com/pytorch/pytorch/pull/164905)).

The FlexAttention case shows why the third point matters. Driss Guessous found that FlexAttention's forward was deterministic but its backward was not, and that only `dq` and `dk` varied. Forcing random config selection (`distort_benchmarking_result = "random"`) reproduced it, and the culprit was the autotuned Inductor reduction for the `sum(O * dO)` preprocessing step, which feeds `dq` and `dk` but not `dv`. `torch._inductor.config.deterministic = True` made all three bitwise stable ([FlexAttention determinism](https://drisspg.github.io/nuggets/FlexAttention-Determinism)). The general lesson: one autotuned reduction deep in a generated backward pass is enough.

### Deterministic Lowerings

When an op has no deterministic fast path, the compiler lowers it differently:

- **XLA.** `--xla_gpu_exclude_nondeterministic_ops` "enforces deterministic lowerings for scatter, GEMM, and convolution, rewrites `select-and-scatter` into deterministic ops, and disables live autotuning". Deterministic scatter adds index-sorting or reduction passes; Triton fusion autotuning is skipped; an op with no deterministic implementation makes compilation "halt with an error" ([OpenXLA](https://openxla.org/xla/determinism)).
- **Inductor.** Scans are only split when deterministic algorithms are off; otherwise Inductor falls back to ATen ([ir.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/ir.py)).
- **Library code next to compiled code.** Megatron Core's deterministic mode replaces `scatter_add_` (atomic) with `index_add_` in the MoE combine, uses per-block workspaces with an ordered sum in causal conv1d, and pins one autotune config for Mamba's Triton ops; its catalogue puts the cost at "roughly 15% of step time" ([Megatron Core op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)).

A deterministic split-K need not cost much. A JPMorgan Chase paper on vLLM's LoRA "shrink" kernel replaces atomic split-K with a Triton kernel where each block writes an fp32 partial, a per-tile counter finds the last block, and that block sums the partials in fixed order: 1.02 to 2.62% slower than atomic split-K, 16.8 to 21.1% faster than not splitting, and no variation where the atomic version differed in 97.61% of replays ([arXiv 2611.10334](https://arxiv.org/pdf/2611.10334)).

### Inductor's Deterministic, Strict and Batch-Invariant Modes

As of PyTorch main on Nov 29, 2026, `torch/_inductor/config.py` has three related settings ([Inductor config](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py)):

| Setting | Env var | What the source says it does |
|---|---|---|
| `deterministic` | `TORCHINDUCTOR_DETERMINISTIC=1` | "skips any on device benchmarking in Inductor if we know they affect numerics, and turns off Triton's FMA contraction". Also turned on by `torch.use_deterministic_algorithms(True)` |
| `batch_invariant` | `TORCHINDUCTOR_BATCH_INVARIANT=1` | "stable per-sample compiled kernel across batch sizes. Implies deterministic." |
| `numerics` = `strict_pointwise` / `strict_reduction` / `strict` | `TORCHINDUCTOR_NUMERICS` | Eager-compatible pointwise math (no flush-to-zero, eager division rounding, emulated precision casts) and "eager INNER_TREE order for reductions" |

Deterministic mode also makes the scheduler's runtime estimators (for compute and for collectives) use analytical models instead of GPU benchmarks, which keeps scheduling decisions such as compute-communication overlap from depending on timing. The `strict` modes target a different property, *eager equivalence*: compiled bits that match the eager bits, which is what you want when checking a compiled model against a reference ([[Translation Validation]] asks the same question of classic compilers). Read from the source alone, it is not yet clear how much of the model `batch_invariant` covers (for example whether it fixes split counts across sizes or only pins configs); the flag is passed into each generated kernel's metadata alongside `deterministic`.

```python
import torch
torch.use_deterministic_algorithms(True)          # ATen + Inductor deterministic mode
torch._inductor.config.split_reductions = False   # one-pass reductions at every batch size
model = torch.compile(model, dynamic=False)       # one shape per compiled graph
```

*Illustrative, not benchmarked here: these three lines remove autotuning noise and split-reduction batch dependence in generated kernels, but not in cuBLAS GEMMs or attention kernels the compiler calls.*

### Overriding Ops Below the Compiler

The fastest route to batch invariance has been to leave the compiler alone and replace the ops it calls. Thinking Machines' `batch_invariant_ops` intercepts `torch.mm`, `torch.addmm`, `torch.log_softmax` and `torch.mean` "through PyTorch's dispatch system" and routes them to Triton kernels, controlled by `set_batch_invariant_mode()` ([DeepWiki](https://deepwiki.com/thinking-machines-lab/batch_invariant_ops)). vLLM's version adds `rms_norm_batch_invariant`, a `bmm_kernel` "accumulating along K in a fixed order", and a batch-invariant all-reduce that all-gathers and sums "exactly WORLD_SIZE values in a compile-time constant order"; block sizes are fixed per GPU class, not per batch ([vLLM API](https://docs.vllm.ai/en/stable/api/vllm/model_executor/determinism/batch_invariant/)).

The compiler still matters, because anything it generates around those ops can break the property. Two 2026 data points:

- vLLM's docs say that on Ada, Hopper and Blackwell, with tuned matmul entries for bf16 linear layers, batch-invariant mode "runs without `torch.compile`, using breakable CUDA graphs so tile configurations follow the runtime batch size" ([vLLM docs](https://docs.vllm.ai/en/latest/features/batch_invariance/)).
- A flaky vLLM test on L4 (SM89) traced partly to an `lm_head` path that skipped the batch-invariant kernel, but the author also found that "torch.compile alone is sufficient to break batch invariance on SM89, even without CUDA graphs", left unresolved and handled by moving the test to H100s ([blog, Apr 2026](https://monishver11.github.io/blog/2026/eagle-test-dp/)). An isolated repro showed Inductor's compiled RMSNorm *was* batch invariant on L4, consistent with the worked example above: below Blackwell, rows of up to 8,192 elements are never split, which covers common hidden sizes.

### Fixing the Shape Instead of the Kernel

If the compiled kernel's choices depend on the shape, hold the shape fixed. CoRun (Nanjing University, Tencent Hunyuan and Peking University, Aug 2026) observes that most optimised kernels are *position-invariant*: a request's output does not change when it moves to another slot in a batch of the same shape. So it runs each prefill alone at its natural length, pads every decode batch to 256 slots and replays one CUDA graph, disables decode split-KV, and binds RNG state to the request. Against batch-invariant kernels it reports 15 to 324% higher throughput and 51.8% lower time-to-first-token; one 32-request decode step took 19.4 ms standard, 88.4 ms with batch-invariant kernels and 32.6 ms with CoRun ([arXiv 2608.14376](https://arxiv.org/pdf/2608.14376)). For a compiler this is attractive: a fixed shape means one specialisation, one autotune decision and one reduction tree, with no new kernels to write.

DETENT takes the other half: keep the fast kernels and pin only the choices that depend on batch size, at 1.04 to 1.17x per-token latency ([arXiv 2611.10611](https://arxiv.org/pdf/2611.10611); figures as summarised in [[Deterministic and Batch-Invariant Kernels]]). Pinning a kernel-selection decision across shapes is the same move as Inductor's deterministic config filter, extended from "across runs" to "across batch sizes".

```mermaid
quadrantChart
    title Approaches to batch invariance
    x-axis Low throughput cost --> High throughput cost
    y-axis Outside the compiler --> Inside the compiler
    quadrant-1 Compiler pays
    quadrant-2 Compiler-native, cheap
    quadrant-3 Runtime tricks
    quadrant-4 Kernel replacement
    Op override: [0.8, 0.2]
    vLLM BI mode: [0.7, 0.3]
    No split reductions: [0.6, 0.75]
    Pinned kernel choice: [0.2, 0.6]
    Fixed shapes: [0.35, 0.35]
```

*Positions are qualitative, from the reported costs above, not measured on one setup. Op override is batch_invariant_ops; pinned kernel choice is DETENT; fixed shapes is CoRun.*

## ***Where It Is Now***
---
*As of November 29, 2026: run-to-run determinism is a supported switch in both major ML compilers; batch invariance is shipped by serving engines mostly around the compiler, with compiler-native support appearing in Inductor's main branch.*

- **PyTorch.** `torch.use_deterministic_algorithms(True)` turns on Inductor's deterministic mode, which avoids on-device benchmarking that affects numerics: "matmul shape padding, template autotuning, and reduction Triton config autotuning" ([PyTorch 2.15 docs](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)). Since 2.10 this "makes sure that two invocations of torch.compile will perform the same operations exactly", and DebugMode's tensor hashing finds the first op where two runs diverge ([PyTorch 2.10](https://pytorch.org/blog/pytorch-2-10-release-blog/)). `batch_invariant` and `numerics="strict"` are in the main-branch config; this run did not find them in release notes, so treat them as in development.
- **XLA (JAX, TensorFlow).** `--xla_gpu_exclude_nondeterministic_ops`, `--xla_gpu_autotune_level=0` and `--xla_fail_on_autotune_cache_miss`, with persisted autotuning as the recommended workflow ([OpenXLA](https://openxla.org/xla/determinism)). No batch-invariance mode was found.
- **vLLM.** `VLLM_BATCH_INVARIANT=1`, beta, on NVIDIA compute capability 8.0+, AMD Instinct (gfx90a, gfx942, gfx950) and Intel XPUs with the Triton attention backend; fixed-order custom all-reduce under tensor parallelism; LoRA shrink in 8 fixed K chunks ([vLLM docs](https://docs.vllm.ai/en/latest/features/batch_invariance/)).
- **SGLang.** `--enable-deterministic-inference` with FlashInfer, FA3 or Triton attention, CUDA graphs and chunked prefill supported; per-request `sampling_seed` for reproducible sampling at temperature above 0 ([SGLang docs](https://docs.sglang.io/advanced_features/deterministic_inference.html)).
- **Training.** Megatron Core's `--deterministic-mode` pins NCCL to Ring, sets `CUBLAS_WORKSPACE_CONFIG`, restricts Transformer Engine with `NVTE_ALLOW_NONDETERMINISTIC_ALGO=0`, rejects fused cross-entropy and TP communication overlap, and costs about 4 to 17% of step time ([Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). Determinism across GPU counts is in [[Tensor-Parallel-Invariant Collectives]].

## ***Trade-offs & Open Problems***
---
*Every switch here buys reproducibility by giving up a choice the compiler made for speed. The open questions are how to make the cheap choices shape-independent, and how to state what a compiler promises.*

| Gain | Cost |
|---|---|
| No autotuning noise | Worse kernels unless tuned once and persisted; persisted caches go stale on new drivers and GPUs |
| One-pass reductions at every batch size | Idle SMs at small batch, where decode latency lives |
| No FMA contraction | Slower and, for some formulas, *less* accurate than the FMA version |
| Deterministic scatter | Sorting passes; XLA notes "significantly" lower throughput than atomic fast paths |
| Fixed shapes | Padding waste at low concurrency; CoRun fell behind batch-invariant kernels once padding exceeded 64 in a single-request test ([CoRun](https://arxiv.org/pdf/2608.14376)) |

Open problems:

- **What is the contract?** Compilers promise to preserve semantics, but floating-point reassociation is a legal transformation in most ML compilers. Nobody yet specifies "this compiled function is batch invariant" as a checkable property. Inductor's `batch_invariant` comment is the closest thing to a stated contract.
- **Shape polymorphism vs invariance.** Dynamic shapes exist so one compiled graph serves many sizes; batch invariance wants the *numerics* not to depend on size. A heuristic like `reduction_split_factor` that reads `numel_hint` is precisely a shape-dependent numeric choice. Making such heuristics depend only on the per-sample shape (row length) and not the batch is the compiler-native fix.
- **Testing.** Golden-output tests mix real regressions with reduction-order noise. Differential testing of compiled vs eager needs either strict numerics or tolerance rules ([[Compiler Testing and Fuzzing]], [[Correctness Checking for Generated Kernels]]).
- **Everything the compiler does not own.** cuBLAS, cuDNN, attention libraries and collectives make their own shape-based choices ([[GEMM Autotuning and Kernel Selection]]). A compiler can only pin them by choosing among their algorithms explicitly, which is how XLA's deterministic GEMM and convolution lowerings work.
- **Cross-hardware.** Every fix here is per GPU model. Bitwise agreement across GPU generations needs reproducible accumulators (see [[Deterministic and Batch-Invariant Kernels#GPU-to-GPU: Reproducible Accumulators|the kernel note]]), which no ML compiler emits by default.

## ***Resources***
---
*Primary sources first: compiler docs and source, then the serving and training systems, then papers.*

- [OpenXLA: Determinism](https://openxla.org/xla/determinism): compile-time vs run-time sources, the three flags, and their costs.
- [XLA PR 12520](https://www.github.com/openxla/xla/pull/12520): adds `--xla_gpu_exclude_nondeterministic_ops` (May 2024).
- [`torch.use_deterministic_algorithms`](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md): what Inductor's deterministic mode skips.
- [PyTorch 2.10 release blog](https://pytorch.org/blog/pytorch-2-10-release-blog/): `torch.compile` respects deterministic mode; DebugMode tensor hashing.
- TorchInductor source (main, Nov 2026): [config.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/config.py) (`deterministic`, `batch_invariant`, `numerics`, `split_reductions`, `enable_fp_fusion`), [choices.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/choices.py) (`reduction_split_factor`), [triton_heuristics.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/runtime/triton_heuristics.py) (`filter_reduction_configs_for_determinism`), [select_algorithm.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/select_algorithm.py), [ir.py](https://github.com/pytorch/pytorch/blob/main/torch/_inductor/ir.py).
- [PyTorch PR 164905](https://github.com/pytorch/pytorch/pull/164905): deterministic mode keeps pointwise autotuning, uses a heuristic for reductions.
- [Split reductions explained (dev-discuss)](https://dev-discuss.pytorch.org/t/what-is-the-split-strategy-for-large-dimensional-reduction-operations-in-triton-code-generation/1268).
- [FlexAttention determinism (Driss Guessous, Oct 2025)](https://drisspg.github.io/nuggets/FlexAttention-Determinism): a worked debugging story of an autotuned reduction in a generated backward pass.
- [Defeating Nondeterminism in LLM Inference (Thinking Machines, Sep 2025)](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) and [batch_invariant_ops overview](https://deepwiki.com/thinking-machines-lab/batch_invariant_ops).
- [vLLM batch invariance](https://docs.vllm.ai/en/latest/features/batch_invariance/) and [its kernels](https://docs.vllm.ai/en/stable/api/vllm/model_executor/determinism/batch_invariant/); [SGLang deterministic inference](https://docs.sglang.io/advanced_features/deterministic_inference.html).
- [Investigating flaky test_eagle_dp (Apr 2026)](https://monishver11.github.io/blog/2026/eagle-test-dp/): `torch.compile` and batch invariance on SM89.
- [Megatron Core determinism op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html) and [SSM determinism helpers](https://docs.nvidia.com/megatron-core/developer-guide/latest/apidocs/core/core.ssm.ops.determinism.html).
- [CoRun (arXiv 2608.14376)](https://arxiv.org/pdf/2608.14376), [DETENT (arXiv 2611.10611)](https://arxiv.org/pdf/2611.10611), [Deterministic split-K for LoRA (arXiv 2611.10334)](https://arxiv.org/pdf/2611.10334).
- History: [GTC 2019 "Determinism in Deep Learning"](https://developer.nvidia.com/gtc/2019/video/s9911), [NVIDIA framework-reproducibility](https://github.com/NVIDIA/framework-reproducibility), [torch.set_deterministic (1.7)](https://pytorch.org/docs/1.7.0/generated/torch.set_deterministic.html).

## ***Related Notes***
---
*The vault notes nearest to Determinism in ML Compilers: the ideas it builds on and the ones that build on it.*

- [[Deterministic and Batch-Invariant Kernels]] — The kernel half: split-K, split-KV, atomics, reproducible accumulators and their costs.
- [[ML Compilers]] — TorchInductor, XLA and TVM, whose choices this note pins.
- [[GPU Kernel Compilers]] — Triton and friends, where tile configs and FMA contraction are decided.
- [[Floating-Point Semantics]] — Why regrouping a sum changes the answer, and fast-math in classic compilers.
- [[Correctly Rounded Math Libraries]] — The other half of reproducible numerics: the same function giving the same bits everywhere.
- [[Reproducible Builds]] — Deterministic compiler *output*, as opposed to deterministic program *results*.
- [[Persistent Compiler Caches]] — The machinery behind persisted autotuning decisions.
- [[Parallel Reduction and Scan]] — How GPU reductions are built, and why their trees differ.
- [[Kernel Fusion]] — Fusion moves reductions into compiler-generated loops.
- [[GEMM Autotuning and Kernel Selection]] — Library-level kernel choice that the compiler must also pin.
- [[Tensor-Parallel-Invariant Collectives]] — Determinism across GPU counts.
- [[CUDA Graphs]] — Capture sizes and padding, the runtime side of fixed shapes.
- [[LLM Serving]] — Where batch size becomes a hidden input.
- [[RL for Reasoning]] — Why sampler and trainer need identical bits.
- [[Compiler Testing and Fuzzing]] — Telling regressions from reduction-order noise.
- [[Translation Validation]] — Checking a compiled program against its source, the strict cousin of eager-equivalence modes.
