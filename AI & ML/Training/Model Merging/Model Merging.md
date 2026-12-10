---
tags:
  - ai-ml
  - training
  - model-merging
  - post-training
status: draft
sources:
  - https://arxiv.org/abs/1803.05407
  - https://arxiv.org/abs/1912.05671
  - https://arxiv.org/abs/2203.05482
  - https://arxiv.org/abs/2209.04836
  - https://arxiv.org/abs/2111.09832
  - https://arxiv.org/abs/2212.04089
  - https://arxiv.org/abs/2306.01708
  - https://arxiv.org/abs/2311.03099
  - https://arxiv.org/abs/2403.13187
  - https://arxiv.org/abs/2403.13257
  - https://arxiv.org/abs/2401.12187
  - https://arxiv.org/abs/2406.16768
  - https://arxiv.org/abs/2407.21783
  - https://arxiv.org/abs/2504.00698
  - https://arxiv.org/abs/2505.12082
  - https://arxiv.org/abs/2507.17634
  - https://arxiv.org/abs/2512.13961
  - https://arxiv.org/abs/2510.10977
  - https://arxiv.org/abs/2604.06465
  - https://arxiv.org/abs/2603.09938
  - https://arxiv.org/abs/2510.13999
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Linear Mode Connectivity|Linear Mode Connectivity]]
    - [[#Task Vectors|Task Vectors]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Averaging and Soups|Averaging and Soups]]
    - [[#Task Arithmetic|Task Arithmetic]]
    - [[#Resolving Interference - TIES and DARE|Resolving Interference - TIES and DARE]]
    - [[#A Worked TIES Merge|A Worked TIES Merge]]
    - [[#Interpolation and SLERP|Interpolation and SLERP]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Merging Inside Pretraining|Merging Inside Pretraining]]
    - [[#Merging in Post-Training Recipes|Merging in Post-Training Recipes]]
    - [[#Dialing Reasoning Length by Merging|Dialing Reasoning Length by Merging]]
    - [[#Merging Experts Versus Pruning Them|Merging Experts Versus Pruning Them]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Model merging combines several trained models into one by doing arithmetic on their weights, with no further training and no extra inference cost. It works because models fine-tuned from the same starting point stay in one connected low-loss region, and by late 2026 it is a routine step in both pretraining (checkpoint averaging instead of learning-rate decay) and post-training (averaging runs and specialists).*

- **The core move:** take models that share a starting point, and average their weights, or add their *task vectors* (fine-tuned weights minus base weights) back onto the base ([Ilharco et al., Dec 2022](https://arxiv.org/abs/2212.04089)).
- **Why it works:** fine-tunes of one pretrained model sit in a single basin of the loss landscape, so points between them also have low loss ([Frankle et al.](https://arxiv.org/abs/1912.05671); [Wortsman et al., Mar 2022](https://arxiv.org/abs/2203.05482)).
- **The hard part is interference:** two task vectors can push the same weight in opposite directions. TIES and DARE trim small changes and resolve sign conflicts before adding ([Yadav et al.](https://arxiv.org/abs/2306.01708); [Yu et al.](https://arxiv.org/abs/2311.03099)).
- **Where it is now (Dec 2026):** averaging constant-learning-rate checkpoints matches or beats a learning-rate decay ([ByteDance Seed, May 2025](https://arxiv.org/abs/2505.12082); [Ant Ling, Jul 2025](https://arxiv.org/abs/2507.17634)); Llama 3, Command A and Olmo 3 merge runs in their recipes; interpolating a thinking and an instruct model gives a dial for reasoning length ([Wu et al., Oct 2025](https://arxiv.org/abs/2510.10977)). For MoE experts, pruning beats merging ([REAP](https://arxiv.org/abs/2510.13999)).

## ***The Problem***
---
*Training produces many models: checkpoints along one run, runs with different seeds or data, specialists for code, math or safety. Picking one throws the rest away, and ensembling them multiplies inference cost.*

| Situation | Without merging | With merging |
|---|---|---|
| Hyperparameter sweep | Keep the best run, discard the others | Average several good runs; often better than any one ([model soups](https://arxiv.org/abs/2203.05482)) |
| Specialists (code, math, chat) | Serve several models, or retrain one on all data together | Add their task vectors to the base for one multi-skill model |
| Fine-tuning forgot base skills | Retrain with replay data | Interpolate back toward the base model |
| Learning-rate decay at the end of pretraining | Spend the compute on a decay phase, and redo it to continue training | Average constant-rate checkpoints instead |
| Ensembles | $N$ models, $N$ times the serving cost | One model, one serving cost |

Merging costs only the arithmetic over the weights, typically minutes on a CPU, and needs no training data. The catch: it only works reliably when the models share an origin and architecture, and naive averaging of unrelated models gives garbage.

## ***Foundations***
---
*Two ideas make merging possible: linear mode connectivity (the straight line between two related models stays low-loss) and task vectors (a fine-tune's effect is a direction in weight space you can add or subtract).*

### Linear Mode Connectivity

A neural network's loss landscape is full of symmetric minima: you can permute a layer's hidden units and get an identical function with different weights. Two independently trained networks usually sit in different, permuted basins, and the straight line between them crosses a high-loss barrier. Frankle et al. found that networks trained from the *same* initialization past an early point in training are **linearly mode connected**: every point on the line between them has about the same low loss ([Frankle et al., Dec 2019](https://arxiv.org/abs/1912.05671)). Git Re-Basin showed the barrier between independently trained models can often be removed by first permuting one model's units to align with the other ([Ainsworth et al., Sep 2022](https://arxiv.org/abs/2209.04836)).

Fine-tuning a large pretrained model is the easy case: every fine-tune starts from the same weights and moves a small distance, so they stay in one basin. That is why merging is a pretrained-model technique, and why a 2026 survey still calls *why* LLMs show such strong linear mode connectivity "the most pressing open question" ([Song & Zheng, Mar 2026](https://arxiv.org/abs/2603.09938)).

Averaging along a single run is older: Stochastic Weight Averaging (SWA) averages weights visited late in training to land in a flatter, better-generalizing region ([Izmailov et al., Mar 2018](https://arxiv.org/abs/1803.05407)).

### Task Vectors

A **task vector** is what fine-tuning changed:

$$\tau_t = \theta_t - \theta_0$$

**In plain words:** subtract the pretrained weights $\theta_0$ from the fine-tuned weights $\theta_t$, and the difference is a direction in weight space that "means" the task. Ilharco et al. showed these directions behave like vectors: adding several task vectors to the base gives a model that does several tasks; *negating* one makes the model worse at that task (for example, less toxic) while barely touching the rest; and analogies work, so combining vectors for related tasks can improve a task with no data for it ([Ilharco et al., Dec 2022](https://arxiv.org/abs/2212.04089)). LoRA adapters are low-rank task vectors, which is why adapters can be merged too ([[Parameter-Efficient Fine-Tuning]]).

## ***How We Got Here***
---
*Merging went from averaging along one run (2018) to averaging fine-tunes (2022) to arithmetic and interference fixes (2022 to 2023), then into community toolkits (2024) and frontier training recipes (2024 to 2026).*

```mermaid
timeline
    title Weight-space merging
    section Averaging
        2018 : Stochastic weight averaging
        2019 : Linear mode connectivity
        2022 : Model soups (Mar) : Git Re-Basin (Sep) : Task arithmetic (Dec)
    section Merging methods
        2023 : TIES (Jun) : DARE (Nov)
        2024 : Evolutionary merging and MergeKit (Mar) : WARM and WARP for RLHF : Llama 3 averages runs (Jul)
    section In production recipes
        2025 : Command A merges experts (Apr) : Checkpoint averaging replaces LR decay (May, Jul) : REAP shows pruning beats expert merging (Oct)
        2026 : Merging for reasoning length : Surveys of LLM merging
```

| Date | Method | What it added | Source |
|---|---|---|---|
| Mar 2018 | Stochastic Weight Averaging | Average late checkpoints of one run for flatter minima | [Izmailov et al.](https://arxiv.org/abs/1803.05407) |
| Dec 2019 | Linear mode connectivity | Same-origin networks connect along a line | [Frankle et al.](https://arxiv.org/abs/1912.05671) |
| Nov 2021 | Fisher merging | Weight each model's parameters by how much they matter (Fisher information) | [Matena & Raffel](https://arxiv.org/abs/2111.09832) |
| Mar 2022 | Model soups | Averaging fine-tunes from a hyperparameter sweep; a ViT-G soup set an ImageNet record of 90.94% top-1 | [Wortsman et al.](https://arxiv.org/abs/2203.05482) |
| Dec 2022 | Task arithmetic | Add, subtract and combine task vectors | [Ilharco et al.](https://arxiv.org/abs/2212.04089) |
| Jun 2023 | TIES-Merging | Trim, elect sign, disjoint merge | [Yadav et al.](https://arxiv.org/abs/2306.01708) |
| Nov 2023 | DARE | Drop most delta parameters at random and rescale the rest | [Yu et al.](https://arxiv.org/abs/2311.03099) |
| Jan to Jun 2024 | WARM, WARP | Average reward models; merge RLHF policies with SLERP and interpolate back to init | [Ramé et al.](https://arxiv.org/abs/2401.12187), [Ramé et al.](https://arxiv.org/abs/2406.16768) |
| Mar 2024 | Evolutionary merging, MergeKit | Search merge recipes automatically; open toolkit that powered leaderboard merges | [Akiba et al. (Sakana)](https://arxiv.org/abs/2403.13187), [Goddard et al. (Arcee)](https://arxiv.org/abs/2403.13257) |
| Jul 2024 | Llama 3 | Averages models from different data or hyperparameters at each RM, SFT and DPO stage | [Llama team](https://arxiv.org/abs/2407.21783) |

## ***How It Works***
---
*Every method is a weighted combination of weights or task vectors. The differences are in how they pick the weights, how they handle conflicting changes, and whether they interpolate linearly or along a sphere.*

```mermaid
flowchart LR
    B[Base model theta0] --> F1[Fine-tune A]
    B --> F2[Fine-tune B]
    B --> F3[Fine-tune C]
    F1 --> T1["tau A = theta A - theta0"]
    F2 --> T2["tau B"]
    F3 --> T3["tau C"]
    T1 --> TR[Trim small changes]
    T2 --> TR
    T3 --> TR
    TR --> EL[Elect a sign per weight]
    EL --> DM[Average only agreeing values]
    DM --> SC[Scale by lambda]
    SC --> M["Merged = theta0 + lambda x tau merged"]
    B --> M
```

### Averaging and Soups

The simplest merge is a uniform average, $\theta = \frac{1}{N}\sum_i \theta_i$. A **greedy soup** adds models one at a time, best first, and keeps each only if held-out accuracy improves ([Wortsman et al.](https://arxiv.org/abs/2203.05482)). Soups work best when the ingredients are fine-tunes of one model with modest hyperparameter differences; very different learning rates or data can push a model out of the shared basin.

### Task Arithmetic

$$\theta_{\text{merged}} = \theta_0 + \lambda \sum_{t=1}^{T} \tau_t$$

**In plain words:** start from the base and add every task's change, scaled by $\lambda$ (usually tuned between about 0.3 and 1 on held-out data). With $\lambda$ applied to a single negative $\tau$, you "unlearn" a task instead ([Ilharco et al.](https://arxiv.org/abs/2212.04089)).

### Resolving Interference - TIES and DARE

Adding task vectors fails when they disagree. TIES-Merging identifies two causes: many small, redundant changes that add noise, and **sign conflicts**, where one task raised a weight and another lowered it, so they cancel ([Yadav et al., Jun 2023](https://arxiv.org/abs/2306.01708)). Its three steps:

1. **Trim:** in each task vector keep only the top-$k$% of changes by magnitude (the paper uses 20%), zero the rest.
2. **Elect sign:** for each weight, take the sign of the summed trimmed values, which favors the direction with more total magnitude.
3. **Disjoint merge:** average only the values that agree with the elected sign, ignoring zeros and dissenters.

**DARE** (Drop And REscale) takes a different route: randomly drop a fraction $p$ of each delta and multiply the survivors by $1/(1-p)$ so the expected change is unchanged. Yu et al. found fine-tuning deltas are so redundant that dropping 90% (and in some cases 99%) barely hurt, which makes the remaining sparse deltas collide less when merged ([Yu et al., Nov 2023](https://arxiv.org/abs/2311.03099)). DARE is often paired with TIES's sign step ("DARE-TIES" in MergeKit).

### A Worked TIES Merge

Three task vectors over four weights, trimming to the top 50% per vector (illustrative numbers):

| Weight | $\tau_1$ | $\tau_2$ | $\tau_3$ | Plain average | After trim | Elected sign | TIES value |
|---|---|---|---|---|---|---|---|
| $w_1$ | 0.50 | 0.40 | −0.45 | 0.150 | 0.50, 0.40, −0.45 | + (sum 0.45) | (0.50 + 0.40) / 2 = **0.450** |
| $w_2$ | −0.20 | 0.30 | 0.25 | 0.117 | 0, 0.30, 0 | + | **0.300** |
| $w_3$ | 0.05 | −0.02 | 0.01 | 0.013 | 0, 0, 0 | none | **0** |
| $w_4$ | 0.30 | −0.10 | 0.35 | 0.183 | 0.30, 0, 0.35 | + | **0.325** |

- On $w_1$, task 3 strongly disagrees. A plain average lets it cancel most of the other two (0.15). TIES lets the majority direction win at full strength (0.45), and task 3 loses this weight.
- On $w_3$, all three changes were tiny noise; TIES drops them entirely.
- Averaging only agreeing values means a change two tasks both want is not diluted by a third task that did not care.

The merged model is $\theta_0 + \lambda \cdot (0.45, 0.30, 0, 0.325)$, with $\lambda$ tuned on validation data.

### Interpolation and SLERP

For two models, **linear interpolation** $\theta(\lambda) = (1-\lambda)\theta_A + \lambda\theta_B$ is the basic dial. **SLERP** (spherical linear interpolation) moves along the arc between the two weight vectors instead of the chord, which preserves their norm; it is popular in community merges and is the merge step in Google DeepMind's WARP, which merges independently RL-fine-tuned policies by SLERP and then interpolates back toward the initialization to recover pretrained features ([Ramé et al., Jun 2024](https://arxiv.org/abs/2406.16768)). Evolutionary merging searches over per-layer weights and even layer orderings, scored on a target benchmark; Sakana built a Japanese math model this way ([Akiba et al., Mar 2024](https://arxiv.org/abs/2403.13187)).

## ***Where It Is Now***
---
*As of December 2026, merging is less a leaderboard trick and more a standard tool: averaging checkpoints during pretraining, averaging runs in post-training, and interpolating to set how long a model thinks. Its limits are clearest in MoE models, where merging experts loses to pruning them.*

### Merging Inside Pretraining

Two 2025 papers showed checkpoint averaging can stand in for learning-rate decay:

| Paper | Setup | Result |
|---|---|---|
| **PMA** ([ByteDance Seed, May 2025](https://arxiv.org/abs/2505.12082), NeurIPS 2025) | Average checkpoints from the constant-learning-rate stage, dense and MoE models up to 100B total parameters | Matches annealed performance; Seed-MoE-10B/100B HumanEval 54.3 to 61.6, dense 70B GSM8K 85.9 to 91.3. Merge interval scales with model size (about 4B tokens at 0.7B/7B to 80B tokens at 10B/100B). Averaging pre-collapse checkpoints and resuming rescued a run past a loss spike. |
| **WSM** ([Ant Ling team, Jul 2025](https://arxiv.org/abs/2507.17634)) | Warmup, stable, then merge instead of decay; Ling-mini 16.3B MoE, checkpoints every 25B tokens | Proves a weighted average equals applying a synthetic decay to past updates. Beat warmup-stable-decay by up to 2.7 points on MATH, 2.4 on HumanEval, 2.1 on MMLU-Pro (base average 63.95 vs 62.67). The window covered by merged checkpoints mattered most. |

Practical upshot: a lab can keep training at constant learning rate, read off "annealed" quality at any time by averaging, and never commit to a decay it would have to undo. Olmo 3 also merges whole runs: its 32B base averaged two midtraining runs with different seeds, gaining nearly a point on its multiple-choice STEM cluster and 0.4 on generative QA ([Olmo team, Dec 2025](https://arxiv.org/abs/2512.13961)). This connects to learning-rate schedules in [[Optimizers]] and to [[Scaling Laws]] fits that assume a decayed endpoint.

### Merging in Post-Training Recipes

- **Llama 3 (Jul 2024):** "we average models obtained from experiments using various versions of data or hyperparameters at each RM, SFT, or DPO stage" ([Llama team](https://arxiv.org/abs/2407.21783)).
- **Command A (Apr 2025):** Cohere describes "a decentralised training approach, including self-refinement algorithms and model merging techniques" to combine capabilities trained separately ([Cohere](https://arxiv.org/abs/2504.00698)).
- **[[Reward Models and Process Supervision|Reward models]] and RLHF:** WARM averages several reward models fine-tuned from one base to make the reward more robust to hacking, and WARP merges RLHF policies ([Ramé et al.](https://arxiv.org/abs/2401.12187); [Ramé et al.](https://arxiv.org/abs/2406.16768)); see [[Preference Optimization - RLHF and DPO]].
- **Adapters:** LoRA adapters trained for different tasks are merged with the same arithmetic ([[Parameter-Efficient Fine-Tuning]]).

### Dialing Reasoning Length by Merging

[[Reasoning Models]] often think longer than a task needs. Merging offers a training-free dial:

- **Interpolating thinking and instruct weights:** blending Qwen3-4B-Thinking-2507 and Qwen3-4B-Instruct-2507 shows three regimes. Below about $\lambda = 0.4$ explicit thinking is nearly absent; between 0.4 and 0.6 it appears abruptly (AIME'25 Mean@64 jumps from 55.8 to 71.0); above 0.6 outputs keep growing but accuracy plateaus. At $\lambda = 0.8$ the merge scored 80.5 on AIME'25, 10.9 points above the best task-arithmetic baseline, while using fewer tokens on IFEval (1,556 vs 2,810) ([Wu et al., Oct 2025](https://arxiv.org/abs/2510.10977)).
- **Evolutionary long-to-short merging (Apr 2026):** Evo-L2S searches merges for a Pareto front of accuracy versus length; it cut reasoning length by 55% at 1.5B while raising accuracy 4.2 points over DeepSeek-R1-Distill-Qwen-1.5B, and by 58% at 7B for a 0.8-point average drop ([Iacobelli et al., Apr 2026](https://arxiv.org/abs/2604.06465)). Both are academic results on small models.

### Merging Experts Versus Pruning Them

Inside a [[Mixture of Experts]] layer, merging similar experts is an obvious way to shrink memory. REAP argues it is the wrong move for generative tasks: a merged expert gets one router gate, so the router can no longer weight the two halves differently per token, leaving an error no merged expert can remove. One-shot pruning of the least-used experts kept quality better, and Cerebras released pruned checkpoints of several 2025 to 2026 MoE models ([Lasby et al., Oct 2025](https://arxiv.org/abs/2510.13999)). Details are in [[Pruning#Expert Pruning - REAP|Pruning]].

## ***Trade-offs & Open Problems***
---
*Merging is nearly free and needs no data, but it only works inside one basin, gives no guarantee of what is kept, and is hard to predict before you try.*

| Choice | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Merge vs multi-task training | Free, no data, reuses existing models | Joint training resolves conflicts properly | Merging for combining runs; joint training when data is available |
| Plain average vs TIES/DARE | Simple, safe for similar models | Handles conflicting specialists better | Plain averaging inside recipes; TIES/DARE for combining specialists |
| Linear vs SLERP | Easy to reason about, extends to many models | Preserves weight norm for two models | Both common; little evidence one dominates |
| Checkpoint averaging vs LR decay | Continue training anytime, read off annealed quality | Well-understood endpoint | Averaging viable at 100B scale (PMA, WSM) |
| Merge vs prune MoE experts | Keeps all expert knowledge in fewer experts | Keeps routing flexibility | Pruning wins on generative tasks (REAP) |

**Open problems:**
- **Why it works at all** for LLMs, and why larger models merge better, has no formal account ([Song & Zheng](https://arxiv.org/abs/2603.09938)).
- **Predicting mergeability** without running the merge and evaluating it.
- **Silent loss:** a merge can keep benchmark scores while dropping a behavior nobody measured, including safety training; evaluation has to be broad ([[LLM Evaluation and Benchmarks]]).
- **Different architectures or origins** cannot be merged with these methods; that needs distillation instead ([[Distillation]]).
- **What a merge does inside the model** is mostly unstudied; feature-level tools could show which features each parent contributes ([[Sparse Autoencoders and Interpretability]]).

## ***Resources***
---
*The soups, task-arithmetic and TIES papers for the method, the PMA and WSM papers for pretraining, and the 2026 survey for the map.*

**Foundations**
- [Averaging Weights Leads to Wider Optima (SWA)](https://arxiv.org/abs/1803.05407): Izmailov et al., Mar 2018.
- [Linear Mode Connectivity and the Lottery Ticket Hypothesis](https://arxiv.org/abs/1912.05671): Frankle et al., Dec 2019.
- [Git Re-Basin](https://arxiv.org/abs/2209.04836): Ainsworth, Hayase, Srinivasa, Sep 2022.
- [Merging Models with Fisher-Weighted Averaging](https://arxiv.org/abs/2111.09832): Matena & Raffel, Nov 2021.

**Methods**
- [Model Soups](https://arxiv.org/abs/2203.05482): Wortsman et al., Mar 2022.
- [Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089): Ilharco et al., Dec 2022.
- [TIES-Merging](https://arxiv.org/abs/2306.01708): Yadav et al., Jun 2023.
- [Language Models are Super Mario (DARE)](https://arxiv.org/abs/2311.03099): Yu et al., Nov 2023.
- [Evolutionary Optimization of Model Merging Recipes](https://arxiv.org/abs/2403.13187): Akiba et al. (Sakana AI), Mar 2024.
- [Arcee's MergeKit](https://arxiv.org/abs/2403.13257): Goddard et al., Mar 2024.
- [WARM](https://arxiv.org/abs/2401.12187) and [WARP](https://arxiv.org/abs/2406.16768): Ramé et al. (Google DeepMind), 2024.

**Production and 2025 to 2026**
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783): Llama team, Jul 2024. Section 4.1.5.
- [Command A](https://arxiv.org/abs/2504.00698): Cohere, Apr 2025.
- [Model Merging in Pre-training of LLMs (PMA)](https://arxiv.org/abs/2505.12082): ByteDance Seed, May 2025.
- [WSM: Decay-Free Learning Rate Schedule via Checkpoint Merging](https://arxiv.org/abs/2507.17634): Ant Group Ling team, Jul 2025.
- [Olmo 3](https://arxiv.org/abs/2512.13961): Ai2, Dec 2025. Midtraining run souping.
- [Revisiting Model Interpolation for Efficient Reasoning](https://arxiv.org/abs/2510.10977): Wu et al., Oct 2025.
- [Multi-objective Evolutionary Merging Enables Efficient Reasoning Models](https://arxiv.org/abs/2604.06465): Iacobelli et al., Apr 2026.
- [REAP](https://arxiv.org/abs/2510.13999): Lasby et al. (Cerebras), Oct 2025.
- [Model Merging in the Era of LLMs (survey)](https://arxiv.org/abs/2603.09938): Song & Zheng (Tencent), Mar 2026.

## ***Related Notes***
---
*What gets merged (adapters, preference-tuned runs, reasoning models, experts) and the alternatives when merging does not apply.*

- [[Parameter-Efficient Fine-Tuning]] — LoRA adapters are low-rank task vectors and merge the same way.
- [[Preference Optimization - RLHF and DPO]] — Averaged reward models and merged RLHF policies.
- [[Reasoning Models]] — Interpolating thinking and instruct models to control reasoning length.
- [[Pruning]] — REAP: why pruning MoE experts beats merging them.
- [[Mixture of Experts]] — Where expert merging was tried and where it falls short.
- [[Distillation]] — The way to combine models that do not share an origin.
- [[Optimizers]] — Learning-rate schedules that checkpoint averaging replaces.
- [[Scaling Laws]] — Fits that assume an annealed endpoint.
- [[Sparse Autoencoders and Interpretability]] — Tools that could show what a merge keeps or drops.
- [[LLM Evaluation and Benchmarks]] — Measuring what a merge silently loses.
