---
tags:
  - ai-ml
  - training
  - fine-tuning
  - lora
  - peft
status: draft
sources:
  - https://arxiv.org/abs/1902.00751
  - https://arxiv.org/abs/2012.13255
  - https://arxiv.org/abs/2101.00190
  - https://arxiv.org/abs/2104.08691
  - https://arxiv.org/abs/2106.09685
  - https://arxiv.org/abs/2305.14314
  - https://arxiv.org/abs/2402.09353
  - https://arxiv.org/abs/2402.12354
  - https://arxiv.org/abs/2404.02948
  - https://arxiv.org/abs/2405.09673
  - https://arxiv.org/abs/2410.21228
  - https://arxiv.org/abs/2310.18547
  - https://arxiv.org/abs/2311.03285
  - https://thinkingmachines.ai/blog/lora/
  - https://thinkingmachines.ai/news/one-year-of-tinker/
  - https://vllm.ai/blog/2026-02-26-multi-lora
  - https://arxiv.org/abs/2604.21905
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Fine-Tuning Changes Are Low-Dimensional|Fine-Tuning Changes Are Low-Dimensional]]
    - [[#Where Fine-Tuning Memory Goes|Where Fine-Tuning Memory Goes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#LoRA|LoRA]]
    - [[#A Worked LoRA Budget|A Worked LoRA Budget]]
    - [[#QLoRA|QLoRA]]
    - [[#The Variants|The Variants]]
    - [[#Serving Many Adapters|Serving Many Adapters]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#When LoRA Matches Full Fine-Tuning|When LoRA Matches Full Fine-Tuning]]
    - [[#LoRA for Reinforcement Learning|LoRA for Reinforcement Learning]]
    - [[#LoRA as Infrastructure|LoRA as Infrastructure]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Parameter-efficient fine-tuning (PEFT) adapts a large pretrained model by training a tiny set of new parameters while the original weights stay frozen. LoRA, which learns a low-rank update to each weight matrix, won: by late 2026 it matches full fine-tuning for most post-training, including RL, and it is how fine-tuning services and multi-model serving work.*

- **The idea:** the change fine-tuning makes to a weight matrix is approximately low-rank, so learn it as the product of two thin matrices, $\Delta W = BA$, instead of updating all of $W$ ([Hu et al., Jun 2021](https://arxiv.org/abs/2106.09685)).
- **Why it matters:** about 100 to 10,000 times fewer trainable parameters, a fraction of the optimizer memory, adapters of megabytes instead of a full model copy, and no extra inference latency once merged.
- **The lineage:** adapters (2019), prefix and prompt tuning (2021), LoRA (2021), QLoRA (2023, fine-tune a 65B model on one 48GB GPU), then a stream of variants (DoRA, LoRA+, PiSSA) through 2024.
- **Where it is now (Dec 2026):** Thinking Machines showed LoRA matches full fine-tuning's sample efficiency and final quality when the dataset fits the adapter's capacity and LoRA is applied to every layer including MLPs, and that for RL even rank 1 is enough ([Schulman et al., Sep 2025](https://thinkingmachines.ai/blog/lora/)). Their Tinker service runs on it from 4B to 1T-parameter models ([Thinking Machines, Oct 2026](https://thinkingmachines.ai/news/one-year-of-tinker/)), and vLLM serves many adapters, including on MoE models, from one base ([vLLM, Feb 2026](https://vllm.ai/blog/2026-02-26-multi-lora)).

## ***The Problem***
---
*Full fine-tuning updates every weight, so it needs the memory of training, a full copy of the model per task, and the compute to match. At billions of parameters that puts customization out of reach for most people and makes serving many variants expensive.*

| Cost of full fine-tuning | Why it hurts |
|---|---|
| **Memory** | Adam keeps two extra numbers per parameter, plus gradients and a master copy; roughly 16 bytes per parameter in mixed precision, so a 7B model needs over 100 GB before activations |
| **Storage** | Each task is a full checkpoint (14 GB for a 7B model in BF16); a thousand customers means a thousand copies |
| **Serving** | Each fine-tuned variant needs its own GPU memory and usually its own endpoint, even when it gets little traffic |
| **Forgetting** | Updating every weight can overwrite skills from pretraining that the new task does not exercise |

The LoRA paper's motivating example was GPT-3 175B: a fine-tuned copy per task was "prohibitively expensive" ([Hu et al.](https://arxiv.org/abs/2106.09685)). The question PEFT asks is how few parameters need to change to get most of the benefit.

## ***Foundations***
---
*Two observations make PEFT work: the useful change from fine-tuning lives in a small subspace, and almost all fine-tuning memory goes to state for parameters you could choose not to train.*

### Fine-Tuning Changes Are Low-Dimensional

Aghajanyan et al. measured the *intrinsic dimension* of fine-tuning: train only $d$ parameters projected into the full weight space at random, and find the smallest $d$ that reaches 90% of full fine-tuning's result. For RoBERTa-Large on the MRPC task, about 200 parameters were enough; and larger pretrained models had *lower* intrinsic dimension ([Aghajanyan et al., Dec 2020](https://arxiv.org/abs/2012.13255)). Pretraining builds a representation in which most tasks are a small adjustment away. LoRA turns that into an architecture: restrict each weight change to low rank.

### Where Fine-Tuning Memory Goes

For each trainable parameter, mixed-precision Adam stores the BF16 weight (2 bytes), its gradient (2), an FP32 master copy (4) and two FP32 moments (8). Frozen parameters need only the weight. So if 99% of parameters are frozen, almost all the optimizer state disappears, and the remaining cost is the frozen weights plus activations. [[Optimizers]] covers why Adam needs that state, and [[Quantization]] covers how QLoRA shrinks the frozen weights too.

## ***How We Got Here***
---
*PEFT went from inserting small modules (2019) to steering with learned prompts (2021) to low-rank weight updates (2021), then to quantized bases (2023), then to understanding exactly when low rank is enough (2024 to 2025).*

```mermaid
timeline
    title Parameter-efficient fine-tuning
    section Modules and prompts
        2019 : Adapters inserted after each sublayer
        2020 : Intrinsic dimension of fine-tuning
        2021 : Prefix tuning (Jan) : Prompt tuning (Apr) : LoRA (Jun)
    section Making it cheap
        2023 : Punica and S-LoRA serve thousands of adapters : QLoRA, 65B on one GPU (May)
        2024 : DoRA, LoRA+, PiSSA : LoRA learns less and forgets less : Intruder dimensions
    section Making it standard
        2025 : LoRA Without Regret, rank 1 for RL (Sep) : Tinker launches (Oct)
        2026 : Multi-LoRA on MoE in vLLM (Feb) : Tinker at one year, 4B to 1T (Oct)
```

| Date | Method | What it changed | Source |
|---|---|---|---|
| Feb 2019 | Adapters | Small bottleneck MLPs after attention and FFN; within 0.4% of full fine-tuning on GLUE with 3.6% of the parameters per task | [Houlsby et al.](https://arxiv.org/abs/1902.00751) |
| Jan 2021 | Prefix tuning | Learn continuous vectors prepended to every layer's keys and values; base untouched | [Li & Liang](https://arxiv.org/abs/2101.00190) |
| Apr 2021 | Prompt tuning | Learn only soft input tokens; competitive with full fine-tuning once models exceed billions of parameters | [Lester et al.](https://arxiv.org/abs/2104.08691) |
| Jun 2021 | LoRA | Low-rank update to weight matrices; mergeable, so no added latency | [Hu et al.](https://arxiv.org/abs/2106.09685) |
| Oct to Nov 2023 | Punica, S-LoRA | Batch requests for different adapters on one base model | [Chen et al.](https://arxiv.org/abs/2310.18547), [Sheng et al.](https://arxiv.org/abs/2311.03285) |
| May 2023 | QLoRA | 4-bit frozen base plus LoRA; a 65B model fine-tuned on one 48GB GPU | [Dettmers et al.](https://arxiv.org/abs/2305.14314) |
| Feb to Apr 2024 | DoRA, LoRA+, PiSSA | Better update shape, learning rates and initialization | [DoRA](https://arxiv.org/abs/2402.09353), [LoRA+](https://arxiv.org/abs/2402.12354), [PiSSA](https://arxiv.org/abs/2404.02948) |
| May 2024 | LoRA Learns Less and Forgets Less | On code and math, LoRA trails full fine-tuning but keeps more of the base model's skills | [Biderman et al.](https://arxiv.org/abs/2405.09673) |
| Oct 2024 | Intruder dimensions | LoRA and full fine-tuning reach similar scores with structurally different weights | [Shuttleworth et al.](https://arxiv.org/abs/2410.21228) |
| Sep 2025 | LoRA Without Regret | Conditions under which LoRA matches full fine-tuning; rank 1 for RL | [Schulman et al.](https://thinkingmachines.ai/blog/lora/) |

Adapters added sequential computation at inference, and prefix and prompt tuning used up context and were finicky to optimize. LoRA won because it has neither cost: after training, $BA$ is added into $W$ and the model is exactly the original architecture.

## ***How It Works***
---
*LoRA freezes each weight matrix and learns a rank-r correction from two small matrices. QLoRA stores the frozen base in 4 bits. The variants change how the update is shaped, initialized or optimized; serving systems batch many adapters over one shared base.*

### LoRA

For a frozen weight $W_0 \in \mathbb{R}^{d \times k}$, LoRA learns $B \in \mathbb{R}^{d \times r}$ and $A \in \mathbb{R}^{r \times k}$ with rank $r \ll \min(d, k)$:

$$h = W_0 x + \frac{\alpha}{r}\, B A x, \qquad B_{\text{init}} = 0, \quad A_{\text{init}} \sim \mathcal{N}(0, \sigma^2)$$

**In plain words:** the input goes through the original weight as usual, and also through a narrow side path: $A$ squeezes it down to $r$ numbers, $B$ expands it back. Their product is the learned change. Because $B$ starts at zero, training starts from exactly the pretrained model. The scale $\alpha / r$ keeps the effective step size roughly stable when you change $r$ ([Hu et al.](https://arxiv.org/abs/2106.09685)).

```mermaid
flowchart LR
    X[Input x] --> W0[Frozen W0<br/>d x k]
    X --> A[A: r x k<br/>trained]
    A --> B[B: d x r<br/>trained, starts at 0]
    W0 --> S((+))
    B -->|scale alpha over r| S
    S --> H[Output h]
    S -.->|after training| M[Merge: W = W0 + scaled BA<br/>same shape, no extra latency]
```

After training you can either keep $A$ and $B$ separate (to swap adapters at serving time) or **merge** them: $W = W_0 + \frac{\alpha}{r} BA$, which has the same shape as $W_0$. On GPT-3 175B the paper reported 10,000 times fewer trainable parameters and 3 times less GPU memory than full fine-tuning, with quality on par or better on the tasks tested ([Hu et al.](https://arxiv.org/abs/2106.09685)).

### A Worked LoRA Budget

One $4096 \times 4096$ projection, rank $r = 16$ (illustrative sizes, typical of a 7B model):

| | Trainable parameters | Share of the matrix |
|---|---|---|
| Full update $\Delta W$ | $4096 \times 4096 = 16{,}777{,}216$ | 100% |
| LoRA $A$ and $B$ | $16 \times (4096 + 4096) = 131{,}072$ | 0.78% |

Apply that to all attention and MLP projections of a 7B model and the adapter is on the order of 40M parameters, about 80 MB in BF16, against 14 GB for the base. The optimizer state shrinks by the same ratio. What does *not* shrink is the frozen base (14 GB in BF16) and the activations, which is what QLoRA attacks next.

### QLoRA

QLoRA keeps LoRA but stores the frozen base in 4 bits ([Dettmers et al., May 2023](https://arxiv.org/abs/2305.14314)):

- **NF4 (4-bit NormalFloat):** a 4-bit format whose 16 levels are spaced as quantiles of a normal distribution, matching how pretrained weights are distributed.
- **Double quantization:** the per-block scaling constants are themselves quantized, saving about 0.37 bits per parameter.
- **Paged optimizers:** optimizer state spills to CPU memory during spikes instead of crashing.

Weights are dequantized to BF16 on the fly for each matrix multiply; gradients flow only into the BF16 LoRA matrices. A 65B model fine-tuned on one 48GB GPU, and the resulting Guanaco models reached 99.3% of ChatGPT's level on the Vicuna benchmark (as judged then) ([Dettmers et al.](https://arxiv.org/abs/2305.14314)). The quantization formats themselves are covered in [[Quantization]].

### The Variants

| Variant | Change | Why | Source |
|---|---|---|---|
| **DoRA** | Split each weight into a magnitude vector and a direction; LoRA updates the direction, magnitude trained separately | Full fine-tuning changes magnitude and direction in a pattern LoRA cannot mimic; DoRA gets closer | [Liu et al., Feb 2024](https://arxiv.org/abs/2402.09353) |
| **LoRA+** | Higher learning rate for $B$ than for $A$ | With one shared rate, LoRA learns inefficiently in wide models | [Hayou et al., Feb 2024](https://arxiv.org/abs/2402.12354) |
| **PiSSA** | Initialize $A$ and $B$ from the top singular vectors of $W_0$; freeze the residual | Train the directions that matter most first; faster convergence | [Meng et al., Apr 2024](https://arxiv.org/abs/2404.02948) |
| **Adapters, prefix, prompt tuning** | Extra modules or learned tokens instead of weight updates | Still used for very small budgets, but not mergeable | [Houlsby](https://arxiv.org/abs/1902.00751), [Li & Liang](https://arxiv.org/abs/2101.00190), [Lester](https://arxiv.org/abs/2104.08691) |

A 2026 survey from a signal-processing angle makes two useful points: performance of these variants is "highly sensitive to the optimization strategy employed", and standard LoRA often uses far less rank than it is given (for LLaMA2-7B at $r = 32$, the learned update's stable rank was close to 1) ([Li, Zhang, Giannakis, Apr 2026](https://arxiv.org/abs/2604.21905)).

### Serving Many Adapters

Because adapters are small and the base is shared, one GPU can serve many fine-tuned variants at once. The trick is batching requests for *different* adapters together: compute $W_0 x$ for the whole batch once, then run a gathered low-rank multiply that picks each request's own $A$ and $B$. Punica introduced a custom kernel for this (SGMV) and S-LoRA added paged adapter memory so thousands of adapters can live in CPU memory and move to the GPU on demand ([Chen et al., Oct 2023](https://arxiv.org/abs/2310.18547); [Sheng et al., Nov 2023](https://arxiv.org/abs/2311.03285)). The memory paging borrows directly from [[PagedAttention]].

## ***Where It Is Now***
---
*As of December 2026, the open question "is LoRA good enough?" has a mostly settled answer: yes for post-training and RL if you configure it right, no for large-scale knowledge injection. LoRA is now the default for hosted fine-tuning and multi-tenant serving.*

### When LoRA Matches Full Fine-Tuning

Thinking Machines ran the most careful public comparison ([Schulman et al., Sep 29, 2025](https://thinkingmachines.ai/blog/lora/)):

| Finding | Detail |
|---|---|
| Same efficiency and final quality | "LoRA learns with the same sample efficiency as FullFT and achieves the same ultimate performance", on small-to-medium instruction and reasoning datasets |
| Capacity limit | LoRA falls behind once the dataset holds more information than the adapter can store |
| Apply it everywhere | Attention-only LoRA underperformed even with more parameters: attention-only rank 256 (0.25B params) lagged MLP-only rank 128 (0.24B) |
| Learning rate | The best LoRA learning rate is about 10 times full fine-tuning's (fitted 9.8x) |
| Batch size | LoRA pays a bigger penalty than full fine-tuning at large batch sizes, and more rank does not fix it |
| Compute | A LoRA pass costs slightly over two-thirds of a full pass's FLOPs (excluding attention) |

This squares with earlier evidence that LoRA "learns less and forgets less": on continued pretraining for code and math it trailed full fine-tuning, because those updates were 10 to 100 times higher-rank than typical LoRA settings, but it preserved more of the base model's other skills ([Biderman et al., May 2024](https://arxiv.org/abs/2405.09673)). And the two are not the same solution even at equal scores: LoRA introduces new high-ranking singular directions ("intruder dimensions") that full fine-tuning does not, and models with them adapt less robustly in continual learning ([Shuttleworth et al., Oct 2024](https://arxiv.org/abs/2410.21228), NeurIPS 2025).

### LoRA for Reinforcement Learning

The same post found LoRA matches full fine-tuning for RL even at **rank 1**. The explanation is information-theoretic: a policy-gradient episode carries about one scalar reward, so RL absorbs very little information. In their MATH experiment they estimate about 320,000 bits of training information, while rank-1 LoRA on Llama-3.1-8B has about 3 million parameters ([Schulman et al.](https://thinkingmachines.ai/blog/lora/)). This is why LoRA is a practical way to run [[RL for Reasoning]] and [[Preference Optimization - RLHF and DPO|preference tuning]] outside the big labs.

### LoRA as Infrastructure

- **Hosted training:** Tinker, Thinking Machines' post-training API, exposes four functions (sample, forward_backward, optim_step, save_state), uses "LoRA-specific kernels", and a year after launch covered models from 4B to 1T parameters across Qwen, Nemotron, Kimi, GLM, DeepSeek, GPT-OSS and Inkling, with full fine-tuning only in beta ([Thinking Machines, Oct 15, 2026](https://thinkingmachines.ai/news/one-year-of-tinker/)).
- **Serving on MoE:** vLLM 0.15 added a fused MoE LoRA kernel so each expert's projections get their adapter inside the fused MoE kernel. On GPT-OSS 20B with 8 rank-32 adapters loaded, output tokens per second rose about 454% and time to first token fell 87% versus vLLM 0.11.1 ([vLLM and AWS, Feb 26, 2026](https://vllm.ai/blog/2026-02-26-multi-lora)). The MoE serving side is in [[Expert Parallelism and MoE Serving]].
- **Elsewhere in the vault:** LoRA heals pruned models ([[Pruning]]), loosens weight tying in recursive models ([[Looped Transformers]]), and gates retrofitted multi-token heads ([[Multi-Token Prediction]]). Combining trained adapters is a form of [[Model Merging]].

## ***Trade-offs & Open Problems***
---
*LoRA trades capacity and some robustness for large savings in memory, storage and serving. The open problems are about knowing in advance when low rank is enough.*

| Choice | LoRA side | Full fine-tuning side | State (Dec 2026) |
|---|---|---|---|
| Capacity | Small; enough for style, format, skills and RL | Unlimited; needed for new knowledge at scale | Use full fine-tuning or continued pretraining for large new corpora |
| Forgetting | Forgets less of the base | Learns more, forgets more | Pick by whether base skills matter |
| Memory | Frozen base plus tiny optimizer state; 4-bit base with QLoRA | Roughly 16 bytes per parameter | LoRA or QLoRA on one GPU for most open models |
| Serving | Many adapters per base, swap per request | One endpoint per variant, or merged weights | Multi-LoRA standard in vLLM and SGLang |
| Batch size | Worse at very large batches | Scales with batch | Keep LoRA batches moderate |

**Open problems:**
- **Choosing rank and placement** is still trial and error; effective rank is often far below the nominal rank ([Li et al.](https://arxiv.org/abs/2604.21905)).
- **Why LoRA is worse at large batch** is not explained ([Schulman et al.](https://thinkingmachines.ai/blog/lora/)).
- **Intruder dimensions and continual learning**: stacking many sequential LoRA fine-tunes may degrade a model in ways scores do not show ([Shuttleworth et al.](https://arxiv.org/abs/2410.21228)).
- **Composing adapters** (one for a language, one for a domain) by adding or merging works sometimes and fails silently other times; see [[Model Merging]].
- **Safety**: cheap fine-tuning, including through APIs, can strip safety training from open and closed models; this is a policy and a technical problem.

## ***Resources***
---
*The LoRA and QLoRA papers for the method, Thinking Machines' study for when it works, and the 2024 comparison papers for what it costs.*

**Papers**
- [Parameter-Efficient Transfer Learning for NLP (Adapters)](https://arxiv.org/abs/1902.00751): Houlsby et al., Feb 2019.
- [Intrinsic Dimensionality Explains the Effectiveness of Language Model Fine-Tuning](https://arxiv.org/abs/2012.13255): Aghajanyan, Zettlemoyer, Gupta, Dec 2020.
- [Prefix-Tuning](https://arxiv.org/abs/2101.00190): Li & Liang, Jan 2021.
- [The Power of Scale for Parameter-Efficient Prompt Tuning](https://arxiv.org/abs/2104.08691): Lester, Al-Rfou, Constant, Apr 2021.
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685): Hu et al., Jun 2021.
- [QLoRA](https://arxiv.org/abs/2305.14314): Dettmers et al., May 2023.
- [DoRA](https://arxiv.org/abs/2402.09353): Liu et al., Feb 2024.
- [LoRA+](https://arxiv.org/abs/2402.12354): Hayou, Ghosh, Yu, Feb 2024.
- [PiSSA](https://arxiv.org/abs/2404.02948): Meng, Wang, Zhang, Apr 2024.
- [LoRA Learns Less and Forgets Less](https://arxiv.org/abs/2405.09673): Biderman et al., May 2024.
- [LoRA vs Full Fine-tuning: An Illusion of Equivalence](https://arxiv.org/abs/2410.21228): Shuttleworth et al., Oct 2024 (NeurIPS 2025).
- [Low-Rank Adaptation Redux for Large Models](https://arxiv.org/abs/2604.21905): Li, Zhang, Giannakis, Apr 2026. Survey.

**Serving**
- [Punica](https://arxiv.org/abs/2310.18547): Chen et al., Oct 2023.
- [S-LoRA](https://arxiv.org/abs/2311.03285): Sheng et al., Nov 2023.
- [Multi-LoRA serving for MoE models](https://vllm.ai/blog/2026-02-26-multi-lora): vLLM and AWS, Feb 2026.

**Lab posts**
- [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/): Schulman et al. (Thinking Machines), Sep 2025.
- [One Year of Tinker](https://thinkingmachines.ai/news/one-year-of-tinker/): Thinking Machines, Oct 2026.

## ***Related Notes***
---
*What LoRA is usually trained with, what it is combined with, and the systems that serve it.*

- [[Preference Optimization - RLHF and DPO]] — DPO and RLHF are commonly run with LoRA.
- [[RL for Reasoning]] — Why rank-1 LoRA is enough for policy-gradient RL.
- [[Model Merging]] — Adding and merging adapters and full fine-tunes.
- [[Quantization]] — NF4 and the 4-bit formats behind QLoRA.
- [[Optimizers]] — Why Adam's state dominates fine-tuning memory.
- [[Pruning]] — LoRA and QLoRA as the healing step after pruning.
- [[Distillation]] — SFT on teacher outputs, often run as LoRA.
- [[LLM Serving]] — Multi-tenant serving where adapters share one base model.
- [[Expert Parallelism and MoE Serving]] — LoRA inside fused MoE kernels.
- [[PagedAttention]] — The paging idea S-LoRA reused for adapter memory.
- [[Looped Transformers]] — Per-depth LoRA in recursive models.
- [[Multi-Token Prediction]] — Gated LoRA in retrofitted multi-token models.
