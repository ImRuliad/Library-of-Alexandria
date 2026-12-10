---
tags:
  - ai-ml
  - architectures
  - diffusion
  - decoding
status: draft
sources:
  - https://arxiv.org/abs/2107.03006
  - https://arxiv.org/abs/2205.14217
  - https://arxiv.org/abs/2310.16834
  - https://arxiv.org/abs/2406.07524
  - https://arxiv.org/abs/2502.09992
  - https://arxiv.org/abs/2503.09573
  - https://arxiv.org/abs/2506.17298
  - https://arxiv.org/abs/2505.22618
  - https://arxiv.org/abs/2512.15745
  - https://arxiv.org/abs/2601.15593
  - https://arxiv.org/abs/2608.00146
  - https://deepmind.google/models/gemini-diffusion/
  - https://www.inceptionlabs.ai/blog/introducing-mercury-2
  - https://the-decoder.com/inception-launches-mercury-2-the-first-diffusion-based-language-reasoning-model/
  - https://the-decoder.com/googles-new-open-model-diffusiongemma-generates-text-from-noise-instead-of-word-by-word/
  - https://decrypt.co/371722/inception-labs-mercury-2-ai-beats-googles-diffusiongemma
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Diffusion in One Paragraph|Diffusion in One Paragraph]]
    - [[#Why Text Needs Discrete Diffusion|Why Text Needs Discrete Diffusion]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Masked Diffusion Training|Masked Diffusion Training]]
    - [[#Sampling by Unmasking|Sampling by Unmasking]]
    - [[#A Worked Decode|A Worked Decode]]
    - [[#Block Diffusion|Block Diffusion]]
    - [[#Converting an Autoregressive Model|Converting an Autoregressive Model]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#The Models, Dated|The Models, Dated]]
    - [[#DiffusionGemma in Numbers|DiffusionGemma in Numbers]]
    - [[#How Parallel Is It Really|How Parallel Is It Really]]
    - [[#Diffusion as a Drafter|Diffusion as a Drafter]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A diffusion language model writes text by starting from a block of masked or random tokens and refining all of them over a few passes, instead of producing one token per forward pass. The payoff is speed at small batch sizes; the cost, as of late 2026, is some quality relative to the autoregressive model it came from.*

- **The idea:** corrupt text by masking tokens, train a bidirectional [[Transformer]] to predict the masked ones, then generate by starting fully masked and unmasking many tokens per step ([Sahoo et al., MDLM, Jun 2024](https://arxiv.org/abs/2406.07524); [Nie et al., LLaDA, Feb 2025](https://arxiv.org/abs/2502.09992)).
- **Why anyone cares:** single-user decoding of an autoregressive model is memory-bound, one token per pass over the weights. A diffusion model commits several tokens per pass, so the same weights produce text several times faster.
- **The lineage:** discrete diffusion (D3PM, 2021), score entropy (SEDD, 2023), simple masked diffusion (MDLM, 2024), an 8B model from scratch (LLaDA, Feb 2025), commercial models (Mercury, Gemini Diffusion, 2025), block diffusion that keeps a KV cache (BD3-LM, 2025), and conversion of existing autoregressive models (LLaDA2.0, DiffusionGemma, 2025 to 2026).
- **Where it is now (Dec 2026):** Google's open DiffusionGemma (fine-tuned from Gemma 4 26B A4B) generates about 1,500 tokens per second on one H100 at batch 1, about 7x its autoregressive parent, but scores lower on hard reasoning (AIME 2026: 69.1 vs 84.2) ([Google DeepMind, 2026](https://arxiv.org/abs/2608.00146)). Inception's closed Mercury 2 is a diffusion *reasoning* model sold on speed. Diffusion also shows up inside autoregressive serving as a fast drafter for [[Speculative Decoding]].

## ***The Problem***
---
*Autoregressive models generate one token per forward pass, strictly left to right. That makes small-batch decoding slow and fixes the order in which a model can commit to an answer.*

| Limit of left-to-right decoding | Why it hurts | What diffusion offers |
|---|---|---|
| One token per pass | At batch 1 each pass streams all the weights from memory for a single token, so the GPU sits mostly idle ([[LLM Serving]], [[KV Cache]]) | Several tokens committed per pass |
| No revision | A wrong early token cannot be changed; everything after conditions on it | Masked or uniform-noise models can refine a whole block, and some can revise tokens |
| Fixed order | The model must write the beginning before the end, even when the end is easier or constrains the beginning | Any order: fill in easy or structural tokens first, infill the middle |
| Reversal and planning tasks | Next-token training struggles with "B is A" when trained on "A is B" | LLaDA reported better reversal-poem completion than GPT-4o ([Nie et al.](https://arxiv.org/abs/2502.09992)) |

Other fixes for the first problem keep autoregression: [[Speculative Decoding]] guesses several tokens and verifies them, and [[Multi-Token Prediction]] adds heads that predict ahead. Diffusion is the more radical bet: drop the left-to-right factorization altogether.

## ***Foundations***
---
*Diffusion models learn to reverse a gradual corruption process. Images corrupt naturally with Gaussian noise; text is discrete, so the corruption has to be masking or random token swaps.*

### Diffusion in One Paragraph

A diffusion model defines a **forward process** that gradually destroys data (adding noise over $T$ steps until nothing is left) and trains a network to run the **reverse process**: given a corrupted sample and the noise level, predict a cleaner one. Generation starts from pure noise and applies the learned reverse step repeatedly. For images this works with continuous Gaussian noise, and it is what powers modern [[Image and Video Generation|image and video generators]].

### Why Text Needs Discrete Diffusion

Tokens are categories, not continuous values, so adding a little Gaussian noise to "cat" has no meaning. Two answers emerged:

- **Continuous diffusion on embeddings:** Diffusion-LM ran Gaussian diffusion in word-embedding space and rounded back to tokens at the end. It enabled fine-grained controllable generation but trailed autoregressive models on fluency ([Li et al., May 2022](https://arxiv.org/abs/2205.14217)).
- **Discrete diffusion:** D3PM defined corruption as a Markov chain over the vocabulary, with a transition matrix per step. One choice, the **absorbing state**, gradually replaces tokens with a special `[MASK]` token, connecting diffusion to BERT-style masked language modeling ([Austin et al., Jul 2021](https://arxiv.org/abs/2107.03006)). The other main choice, **uniform** corruption, replaces tokens with random ones, which lets the model revise any token later.

SEDD made discrete diffusion competitive by learning ratios of data probabilities ("score entropy"), beating GPT-2 perplexity at similar size and winning an ICML 2024 best paper award ([Lou, Meng, Ermon, Oct 2023](https://arxiv.org/abs/2310.16834)). MDLM then showed that the absorbing (masked) case reduces to a remarkably simple objective, below ([Sahoo et al.](https://arxiv.org/abs/2406.07524)).

## ***How We Got Here***
---
*Text diffusion spent 2021 to 2024 catching up with autoregressive perplexity at GPT-2 scale, scaled to 8B in early 2025, went commercial in 2025, and in 2025 to 2026 started being made by converting existing autoregressive models rather than training from scratch.*

```mermaid
timeline
    title Diffusion language models
    section Theory
        2021 : D3PM discrete diffusion
        2022 : Diffusion-LM on embeddings
        2023 : SEDD score entropy
        2024 : MDLM simple masked objective
    section Scale and products
        2025 : LLaDA 8B from scratch (Feb) : Block diffusion BD3-LM (Mar) : Gemini Diffusion demo (May) : Fast-dLLM caching (May) : Mercury tech report (Jun) : LLaDA2.0 100B converted (Dec)
    section Convert and ship
        2026 : Parallelism limits study (Jan) : Mercury 2 reasoning (Feb) : DiffusionGemma open weights (Jun) : Diffusion drafters in serving
```

| Date | Model or paper | What it showed | Source |
|---|---|---|---|
| Jul 2021 | D3PM | Discrete corruption processes, including absorbing `[MASK]` | [Austin et al.](https://arxiv.org/abs/2107.03006) |
| Oct 2023 | SEDD | Discrete diffusion beats GPT-2 perplexity at similar size | [Lou et al.](https://arxiv.org/abs/2310.16834) |
| Jun 2024 | MDLM | Masked diffusion is a weighted mix of masked-LM losses; simple, strong | [Sahoo et al.](https://arxiv.org/abs/2406.07524) |
| Feb 2025 | LLaDA 8B | Trained from scratch on 2.3T tokens, competitive with LLaMA3 8B on many tasks; strong at reversal | [Nie et al.](https://arxiv.org/abs/2502.09992) |
| Mar 2025 | BD3-LM block diffusion | Autoregressive across blocks, diffusion within; KV cache and variable length return | [Arriola et al.](https://arxiv.org/abs/2503.09573) |
| May 2025 | Gemini Diffusion (experimental demo) | 1,479 tokens/s sampling; mixed results against Gemini 2.0 Flash-Lite | [Google DeepMind](https://deepmind.google/models/gemini-diffusion/) |
| May 2025 | Fast-dLLM | Approximate KV caching and confidence-based parallel unmasking, training-free | [Wu et al.](https://arxiv.org/abs/2505.22618) |
| Jun 2025 | Mercury (Inception) | Commercial diffusion coder models; Mercury Coder Mini measured at 1,109 tokens/s on H100 by Artificial Analysis | [Inception Labs](https://arxiv.org/abs/2506.17298) |
| Dec 2025 | LLaDA2.0 mini (16B) and flash (100B) | Converted from autoregressive MoE models, open-sourced | [Ant Group](https://arxiv.org/abs/2512.15745) |
| 2026 | DiffusionGemma (25.2B total, 3.85B active) | Open weights, fine-tuned from Gemma 4; about 7x faster than its parent at batch 1 | [Google DeepMind](https://arxiv.org/abs/2608.00146) |

## ***How It Works***
---
*Training is masked-token prediction at a random masking rate. Generation starts fully masked and unmasks the most confident positions over a few steps. Block diffusion and conversion from autoregressive weights are what made it practical.*

### Masked Diffusion Training

Pick a masking level $t \in (0, 1]$, mask each token of a training sequence independently with probability $t$, and train the model to predict the original tokens at the masked positions. MDLM and LLaDA show the training objective (an upper bound on negative log-likelihood) is ([Sahoo et al.](https://arxiv.org/abs/2406.07524); [Nie et al.](https://arxiv.org/abs/2502.09992)):

$$\mathcal{L}(\theta) = \mathbb{E}_{t \sim U(0,1)}\ \mathbb{E}_{x_t}\left[\frac{1}{t} \sum_{i:\ x_t^i = \texttt{[MASK]}} -\log p_\theta\big(x_0^i \mid x_t\big)\right]$$

**In plain words:** it is BERT's masked-language-model loss, but averaged over *every* masking rate from almost none to everything, with each rate weighted by $1/t$. The $1/t$ weight balances the fact that at low $t$ few tokens are masked (each counts more), and at high $t$ many are. Unlike BERT's fixed 15%, training at all rates teaches the model to generate from a fully masked sequence. The network is an ordinary [[Transformer]] without a causal mask, so every position attends to every other.

### Sampling by Unmasking

```mermaid
flowchart LR
    P[Prompt] --> S0["Answer: all MASK"]
    S0 --> F1[Forward pass:<br/>predict every masked token]
    F1 --> C1{Pick most confident<br/>k positions}
    C1 --> S1[Commit them,<br/>keep the rest masked]
    S1 --> F2[Next forward pass]
    F2 --> C2{More masks left?}
    C2 -->|yes| C1
    C2 -->|no| D[Done]
```

At each step the model predicts every masked position at once, then a **remasking rule** decides which predictions to keep. Random remasking is the textbook version; in practice, models keep the highest-confidence predictions (low-confidence remasking) and re-mask the rest ([Nie et al.](https://arxiv.org/abs/2502.09992)). The number of steps is a dial: fewer steps means more tokens per pass and more speed, but tokens committed in the same step are predicted independently of each other, which costs quality when they depend on each other.

### A Worked Decode

Answer length 8, two tokens committed per step (illustrative):

| Step | Sequence after the step | Tokens committed |
|---|---|---|
| 0 | `[M] [M] [M] [M] [M] [M] [M] [M]` | 0 |
| 1 | `The [M] [M] [M] [M] [M] [M] .` | "The", "." (most confident: start and end) |
| 2 | `The answer [M] [M] [M] [M] 42 .` | "answer", "42" |
| 3 | `The answer is clearly [M] [M] 42 .` | "is", "clearly" |
| 4 | `The answer is clearly still just 42 .` | "still", "just" |

Four forward passes for eight tokens, against eight for an autoregressive model. The order is not left to right: the end of sentence and the key number came early. The risk is visible too: if step 2 had committed "answer" and a number that the rest of the sentence contradicts, a pure masked model cannot take it back. DiffusionGemma uses uniform (multinomial) diffusion precisely so earlier tokens in a block can still be revised ([Google DeepMind](https://arxiv.org/abs/2608.00146)).

### Block Diffusion

Full-sequence diffusion has two practical problems: the bidirectional attention means no [[KV Cache]] reuse (every step recomputes the whole sequence), and the output length must be fixed in advance. **Block diffusion** fixes both by being autoregressive *across* blocks and diffusion *within* a block: generate block 1 by denoising, freeze it and cache its keys and values, then generate block 2 conditioned on it, and so on ([Arriola et al., Mar 2025](https://arxiv.org/abs/2503.09573), ICLR 2025). Block size interpolates between the two worlds: size 1 is a normal autoregressive model; size equal to the sequence is full diffusion. Training-free tricks such as approximate caching of the not-yet-final block and confidence-thresholded parallel unmasking gave up to 27.6x speedups on LLaDA and Dream with little accuracy loss ([Wu et al., Fast-dLLM, May 2025](https://arxiv.org/abs/2505.22618)).

### Converting an Autoregressive Model

Training a frontier-scale diffusion model from scratch wastes the investment in autoregressive pretraining. The 2025 to 2026 route is conversion:

- **LLaDA2.0** converts autoregressive MoE models with a three-phase block schedule: warm up with progressively larger blocks, a stable phase of full-sequence diffusion, then decay back to small blocks for efficient decoding ([Ant Group, Dec 2025](https://arxiv.org/abs/2512.15745)).
- **DiffusionGemma** starts from the released Gemma 4 26B A4B weights. SFT teaches bidirectional denoising of 256-token canvases using under 10% of the autoregressive model's training tokens, then "SD-RL" combines RL with sampler distillation to raise quality while cutting denoising steps ([Google DeepMind, 2026](https://arxiv.org/abs/2608.00146)).

## ***Where It Is Now***
---
*As of December 2026, diffusion language models are real products and open weights, chosen for latency at small batch sizes. They still trail the best autoregressive models on hard reasoning, and how much parallelism they actually use is task-dependent.*

### The Models, Dated

| Model | Who | Date | Weights | Notes |
|---|---|---|---|---|
| Gemini Diffusion | Google DeepMind | May 2025 | Closed, experimental demo | 1,479 tokens/s sampling plus 0.84 s overhead; beat Gemini 2.0 Flash-Lite on LiveCodeBench, LBPP, MBPP and AIME 2025, lost on GPQA Diamond (40.4 vs 56.5), Global MMLU and others ([Google](https://deepmind.google/models/gemini-diffusion/)) |
| Mercury Coder | Inception Labs | Jun 2025 | Closed API | Mini 1,109 and Small 737 tokens/s on H100, measured by Artificial Analysis ([Inception](https://arxiv.org/abs/2506.17298)) |
| LLaDA2.0 mini and flash | Ant Group (inclusionAI) | Dec 2025 | Open | 16B and 100B MoE, converted from autoregressive models ([Ant Group](https://arxiv.org/abs/2512.15745)) |
| Mercury 2 | Inception Labs | Feb 24, 2026 | Closed API | Billed as the first diffusion reasoning model; Inception claims 1,009 tokens/s on NVIDIA Blackwell and over 5x faster than autoregressive decoding, at $0.25 / $0.75 per million input / output tokens ([Inception](https://www.inceptionlabs.ai/blog/introducing-mercury-2); date from [The Decoder](https://the-decoder.com/inception-launches-mercury-2-the-first-diffusion-based-language-reasoning-model/)) |
| DiffusionGemma | Google DeepMind | Jun 2026 | Open, labeled experimental | 25.2B total, 3.85B active MoE; Google says output quality is lower than Gemma 4 and recommends standard Gemma 4 for maximum quality ([The Decoder](https://the-decoder.com/googles-new-open-model-diffusiongemma-generates-text-from-noise-instead-of-word-by-word/); [Decrypt](https://decrypt.co/371722/inception-labs-mercury-2-ai-beats-googles-diffusiongemma)) |

Inception reported Mercury 2 at 90% on AIME 2026 against DiffusionGemma's 69.1%, and a joint case study with Augment Code claimed an 82% latency drop and 90% cost cut on one subagent task. These are vendor numbers, reported second-hand ([Decrypt, Jun 2026](https://decrypt.co/371722/inception-labs-mercury-2-ai-beats-googles-diffusiongemma)).

### DiffusionGemma in Numbers

From Google DeepMind's technical report ([2026](https://arxiv.org/abs/2608.00146)):

| Property | Value |
|---|---|
| Generation | Block-autoregressive, 256-token canvases; causal encoder caches prior context, bidirectional decoder denoises the current canvas |
| Corruption | Uniform (multinomial) diffusion, so tokens in the canvas can be revised |
| Steps | Up to 48; about 12 effective on average with adaptive stopping |
| Tokens per forward pass | About 20 (19.74) |
| Speed, 1 H100, FP8, batch 1 | About 1,500 tokens/s (1,479 thinking, 1,512 no-think) vs 204 for Gemma 4 and 303 for Gemma 4 with MTP: about 7.1x and 4.8x |

| Benchmark | DiffusionGemma (thinking) | Gemma 4 26B A4B (autoregressive) |
|---|---|---|
| AIME 2026 | 69.1 | 84.2 |
| GPQA Diamond | 73.2 | 79.8 |
| LiveCodeBench v6 | 69.1 | 71.4 |
| MMLU-Pro | 77.6 | 78.8 |
| HumanEval | 94.5 | 98.2 |
| GSM8K | 96.3 | 96.6 |

The pattern: near parity on knowledge and easy math, a large gap on the hardest reasoning. NVIDIA, which optimized the release, quoted about 1,000 tokens/s on an H100, so measured speed depends on setup ([The Decoder](https://the-decoder.com/googles-new-open-model-diffusiongemma-generates-text-from-noise-instead-of-word-by-word/)).

### How Parallel Is It Really

An Ant Group study across 58 benchmarks (Jan 2026) measured what masked diffusion models actually do ([Zhong et al.](https://arxiv.org/abs/2601.15593)):

- They trail comparably sized autoregressive models, mainly because tokens decoded in the same step are predicted independently.
- The models closest to autoregressive accuracy use small blocks; one uses block size 4 and commits only the single most confident token per step at peak accuracy, which gives up most of the speed.
- Generation order is nearly left to right on math, reasoning and code (Kendall's $\tau$ above 0.8), less so on agentic and language-understanding tasks; on Sudoku-like tasks the models fill easy cells first. They often "generate EOS then backfill" in the final block.
- High parallelism shows up on structural content (code syntax, agent formats) and on repetitive output, where it is a warning sign rather than a win.

### Diffusion as a Drafter

The quality gap matters less when diffusion only *proposes* tokens. Block-diffusion drafters such as DFlash generate a whole draft block in one pass, which the autoregressive target then verifies losslessly, and vLLM's Speculators library trains them ([[Speculative Decoding]]). This keeps the target model's exact output distribution while borrowing diffusion's parallelism.

## ***Trade-offs & Open Problems***
---
*Diffusion trades quality per token for tokens per pass. The advantage is largest at small batch sizes and shrinks as batching already fills the GPU.*

| Choice | Diffusion side | Autoregressive side | State (Dec 2026) |
|---|---|---|---|
| Latency at batch 1 | Several tokens per pass; 4x to 7x faster in vendor numbers | One token per pass | Diffusion's clearest win |
| Throughput at large batch | Extra denoising compute per token | Batching already saturates compute | Advantage shrinks; less studied |
| Quality | Behind on hard reasoning | State of the art | Gap of 15 points on AIME 2026 for DiffusionGemma vs its parent |
| Steps vs quality | Fewer steps, faster, more independence errors | Not applicable | Adaptive stopping and distillation narrow it |
| Revision | Uniform diffusion can revise; masked cannot | Cannot revise | Uniform diffusion in DiffusionGemma |
| Tooling | Custom samplers, block caches | Mature engines | Serving support still young |

**Open problems:**
- **Parallel independence error:** tokens committed together cannot condition on each other; smarter remasking, small blocks and distillation are partial fixes ([Zhong et al.](https://arxiv.org/abs/2601.15593)).
- **Reasoning at scale:** whether diffusion models can be trained with RL to match autoregressive reasoning is open; DiffusionGemma's SD-RL is a first step ([[RL for Reasoning]]).
- **Variable length and long outputs** still lean on block-autoregressive structure.
- **Fair speed comparisons:** vendor figures differ by hardware, batch size and baseline (1,000 vs 1,500 tokens/s for the same model), and autoregressive models keep getting faster with [[Speculative Decoding]] and [[Multi-Token Prediction]].
- **Evaluation of quality versus speed** together, not separately, lacks a standard ([[LLM Evaluation and Benchmarks]]).

## ***Resources***
---
*Theory papers for the method, LLaDA and BD3-LM for the modern recipe, and the DiffusionGemma report for the most detailed 2026 numbers.*

**Theory**
- [Structured Denoising Diffusion Models in Discrete State-Spaces (D3PM)](https://arxiv.org/abs/2107.03006): Austin et al., Jul 2021.
- [Diffusion-LM Improves Controllable Text Generation](https://arxiv.org/abs/2205.14217): Li et al., May 2022.
- [Discrete Diffusion Modeling by Estimating the Ratios of the Data Distribution (SEDD)](https://arxiv.org/abs/2310.16834): Lou, Meng, Ermon, Oct 2023.
- [Simple and Effective Masked Diffusion Language Models (MDLM)](https://arxiv.org/abs/2406.07524): Sahoo et al., Jun 2024.

**Models and methods**
- [Large Language Diffusion Models (LLaDA)](https://arxiv.org/abs/2502.09992): Nie et al., Feb 2025.
- [Block Diffusion (BD3-LM)](https://arxiv.org/abs/2503.09573): Arriola et al., Mar 2025.
- [Fast-dLLM](https://arxiv.org/abs/2505.22618): Wu et al., May 2025.
- [Mercury: Ultra-Fast Language Models Based on Diffusion](https://arxiv.org/abs/2506.17298): Inception Labs, Jun 2025.
- [LLaDA2.0: Scaling Up Diffusion Language Models to 100B](https://arxiv.org/abs/2512.15745): Ant Group, Dec 2025.
- [Parallelism and Generation Order in Masked Diffusion Language Models](https://arxiv.org/abs/2601.15593): Zhong et al., Jan 2026.
- [DiffusionGemma Technical Report](https://arxiv.org/abs/2608.00146): Google DeepMind, 2026.

**Lab pages and coverage**
- [Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/): Google DeepMind model page.
- [Introducing Mercury 2](https://www.inceptionlabs.ai/blog/introducing-mercury-2): Inception Labs. Vendor claims.
- [Inception launches Mercury 2](https://the-decoder.com/inception-launches-mercury-2-the-first-diffusion-based-language-reasoning-model/): The Decoder, Feb 2026.
- [Google's DiffusionGemma](https://the-decoder.com/googles-new-open-model-diffusiongemma-generates-text-from-noise-instead-of-word-by-word/): The Decoder, Jun 2026.
- [Mercury 2 vs DiffusionGemma](https://decrypt.co/371722/inception-labs-mercury-2-ai-beats-googles-diffusiongemma): Decrypt, Jun 2026. Vendor numbers.

## ***Related Notes***
---
*The autoregressive machinery diffusion replaces, and the other ways to get more than one token per pass.*

- [[Transformer]] — The same network, run without a causal mask.
- [[Speculative Decoding]] — Block-diffusion drafters inside lossless autoregressive serving.
- [[Multi-Token Prediction]] — The autoregressive way to predict several tokens per pass.
- [[KV Cache]] — Why full-sequence diffusion loses caching and block diffusion gets it back.
- [[LLM Serving]] — Memory-bound decoding at small batch, the regime diffusion targets.
- [[Mixture of Experts]] — LLaDA2.0 and DiffusionGemma are MoE models converted from autoregressive ones.
- [[Reasoning Models]] — Where diffusion models still trail.
- [[RL for Reasoning]] — RL for diffusion models, a young area.
- [[Distillation]] — Sampler distillation to cut denoising steps.
- [[Tokenization and Embeddings]] — Diffusion over bytes and patches in byte-level models.
- [[LLM Evaluation and Benchmarks]] — Comparing quality and speed together.
- [[Multimodal Models]] — Transfusion: diffusion for images and next-token prediction for text in one model.
- [[Image and Video Generation]] — Continuous Gaussian diffusion and flow matching for pixels, where the idea started.
