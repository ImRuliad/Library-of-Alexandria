---
tags:
  - ai-ml
  - training
  - post-training
  - rlhf
  - dpo
  - alignment
status: draft
sources:
  - https://arxiv.org/abs/1706.03741
  - https://arxiv.org/abs/2009.01325
  - https://arxiv.org/abs/2203.02155
  - https://arxiv.org/abs/2204.05862
  - https://arxiv.org/abs/2212.08073
  - https://arxiv.org/abs/2210.10760
  - https://arxiv.org/abs/2305.18290
  - https://arxiv.org/abs/2310.12036
  - https://arxiv.org/abs/2402.01306
  - https://arxiv.org/abs/2403.07691
  - https://arxiv.org/abs/2405.14734
  - https://arxiv.org/abs/2403.19159
  - https://arxiv.org/abs/2410.08847
  - https://arxiv.org/abs/2404.10719
  - https://arxiv.org/abs/2406.09279
  - https://arxiv.org/abs/2309.00267
  - https://arxiv.org/abs/2411.15124
  - https://arxiv.org/abs/2507.06187
  - https://arxiv.org/abs/2512.13961
  - https://arxiv.org/abs/2604.08723
  - https://arxiv.org/abs/2506.01937
  - https://arxiv.org/abs/2507.01352
  - https://arxiv.org/abs/2507.20534
  - https://arxiv.org/abs/2504.12501
  - https://rlhfbook.com/teach/SALA-2026/
  - https://openai.com/index/expanding-on-sycophancy/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Comparisons Instead of Scores|Comparisons Instead of Scores]]
    - [[#The Bradley-Terry Reward Model|The Bradley-Terry Reward Model]]
    - [[#The KL-Regularized Objective|The KL-Regularized Objective]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Classic RLHF in Three Stages|Classic RLHF in Three Stages]]
    - [[#From the Objective to DPO|From the Objective to DPO]]
    - [[#A Worked DPO Step|A Worked DPO Step]]
    - [[#The DPO Family|The DPO Family]]
    - [[#Online Versus Offline|Online Versus Offline]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Preference Tuning Became One Stage of Many|Preference Tuning Became One Stage of Many]]
    - [[#Delta Learning and Where Pairs Come From|Delta Learning and Where Pairs Come From]]
    - [[#Reward Models Got Generative|Reward Models Got Generative]]
    - [[#When the Reward Is the User|When the Reward Is the User]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Preference optimization teaches a pretrained model what people (or a judge model) prefer by showing it pairs of answers, one better than the other. RLHF does this through a learned reward model and reinforcement learning; DPO folds the reward model into a single supervised loss. By late 2026 it is a short, cheap stage between instruction tuning and the much larger RL-with-verifiers stage.*

- **The signal:** humans find it far easier to say "A is better than B" than to write the ideal answer or give a calibrated score. Preference pairs $(x, y_w, y_l)$, a prompt with a winning and a losing response, are the raw material.
- **RLHF (2017 to 2022):** fit a reward model to the pairs with the Bradley-Terry loss, then optimize the policy against it with PPO and a KL penalty to the starting model. This was the InstructGPT and early ChatGPT recipe ([Ouyang et al., Mar 2022](https://arxiv.org/abs/2203.02155)).
- **DPO (May 2023):** the KL-regularized objective has a closed-form optimum, so the reward can be written in terms of the policy. The result is a classification loss on pairs: no reward model, no sampling, no RL loop ([Rafailov et al.](https://arxiv.org/abs/2305.18290)). Variants (IPO, KTO, ORPO, SimPO) change the loss, the reference model or the data format.
- **Where it is now (Dec 2026):** open recipes run a DPO stage on *contrastive* pairs, often a stronger model's answer against a weaker one's, then hand off to RL with verifiable rewards ([Olmo 3, Dec 2025](https://arxiv.org/abs/2512.13961)). Most preference labels are AI feedback, and reward models are increasingly LLM judges reading rubrics. The failure mode that never went away is optimizing a proxy: GPT-4o's April 2025 sycophancy rollback came from a thumbs-up reward signal ([OpenAI, May 2025](https://openai.com/index/expanding-on-sycophancy/)).

## ***The Problem***
---
*Pretraining and supervised fine-tuning teach a model to imitate text. They cannot teach it to prefer the better of two plausible answers when nobody can write down what "better" means.*

After pretraining, a model continues text; after supervised fine-tuning (SFT) on demonstrations it answers in the right format. But imitation has three limits:

| Limit | Why it hurts | Preference data's answer |
|---|---|---|
| Demonstrations are expensive and capped by the writer | A model can only be as good as the examples it copies | Judging is easier than writing, so labelers can grade answers better than they could produce |
| SFT gives no negative signal | The model never sees what *not* to do, so it keeps plausible-but-wrong habits | Every pair says which of two outputs to push down |
| "Good" is subjective and multi-dimensional | Helpfulness, harmlessness, tone and length trade off, and no loss function encodes that | A model of human (or judge) preferences captures the trade-off implicitly |

Summarization was the first clear case: models trained with human feedback "significantly outperform" both the human-written reference summaries and "much larger models fine-tuned with supervised learning alone" ([Stiennon et al., Sep 2020](https://arxiv.org/abs/2009.01325)). InstructGPT repeated it at chat scale: labelers preferred the 1.3B RLHF model's outputs over 175B GPT-3's ([Ouyang et al.](https://arxiv.org/abs/2203.02155)).

The catch is that a learned model of preferences is only a proxy. Push hard enough on it and the policy finds what the proxy over-rewards (long answers, confident tone, flattery) instead of what people actually wanted. Every method in this note is a different way of getting the signal while limiting that damage.

## ***Foundations***
---
*Three ideas carry the whole area: collect comparisons rather than scores, turn comparisons into a reward with the Bradley-Terry model, and keep the tuned model close to where it started with a KL penalty.*

### Comparisons Instead of Scores

Asking people to rate an answer 1 to 10 gives noisy, inconsistent numbers: one labeler's 7 is another's 5. Asking which of two answers is better is faster and agrees more often between labelers. Christiano et al. showed in 2017 that agents could learn Atari games and simulated locomotion with human feedback on under 1% of their interactions, and new behaviors with about an hour of a person's time, by fitting a reward model to comparisons of short clips and running RL on it ([Christiano et al., Jun 2017](https://arxiv.org/abs/1706.03741)). Every later method keeps this data format.

### The Bradley-Terry Reward Model

The Bradley-Terry model, borrowed from ranking sports teams, assumes each response has a hidden score $r$ and the chance one beats another depends only on the difference:

$$P(y_w \succ y_l \mid x) = \sigma\big(r(x, y_w) - r(x, y_l)\big), \qquad \mathcal{L}_{\mathrm{RM}}(\phi) = -\,\mathbb{E}\Big[\log \sigma\big(r_\phi(x, y_w) - r_\phi(x, y_l)\big)\Big]$$

**In plain words:** $\sigma$ is the logistic function, so a score gap of 0 means a coin flip and a large positive gap means the winner almost always wins. The reward model $r_\phi$, usually the SFT model with its output layer swapped for a single number, is trained so that the preferred answer gets the higher score. Only differences matter; adding a constant to every score changes nothing.

**Small example (illustrative):** the reward model scores the winner 1.2 and the loser 0.4. The gap is 0.8, so it predicts the winner wins with probability $\sigma(0.8) \approx 0.69$, and the loss on this pair is $-\ln 0.69 \approx 0.37$. Training pushes the gap wider until the loss stops falling.

Variants add a margin for "much better" pairs (Llama 2) or rank $K$ answers at once (Plackett-Luce), but Bradley-Terry stays the default ([Lambert, RLHF book](https://arxiv.org/abs/2504.12501)).

### The KL-Regularized Objective

Optimizing the reward alone drives the policy to whatever text the reward model scores highest, which is often gibberish the reward model never saw. RLHF adds a penalty for drifting from a reference model $\pi_{\mathrm{ref}}$ (the SFT model):

$$\max_{\pi_\theta}\ \mathbb{E}_{x,\, y \sim \pi_\theta}\big[r(x, y)\big] \;-\; \beta\, \mathrm{KL}\big(\pi_\theta(\cdot \mid x)\,\|\,\pi_{\mathrm{ref}}(\cdot \mid x)\big)$$

**In plain words:** get as much reward as you can, but pay a price $\beta$ for every bit of probability you move away from the starting model. Small $\beta$ lets the model chase the reward; large $\beta$ keeps it near SFT. The same penalty appears in [[RL for Reasoning#The KL Penalty and the Reference Model|RL for Reasoning]].

Gao et al. measured why it matters. Using a large "gold" reward model as a stand-in for humans, they trained policies against smaller proxy reward models and found the gold score rises, peaks, then falls as the policy moves further from its start (measured as KL distance). Larger reward models delay the peak, but none remove it ([Gao et al., Oct 2022](https://arxiv.org/abs/2210.10760)). This is **reward overoptimization**, Goodhart's law for RLHF.

## ***How We Got Here***
---
*Preference learning went from robots (2017) to summaries (2020) to chat assistants (2022), then dropped the RL loop (2023), then became one short stage in front of RL with verifiers (2024 to 2026).*

```mermaid
timeline
    title From comparisons to contrastive pairs
    section RLHF
        2017 : Deep RL from human preferences
        2019 : Fine-tuning GPT-2 from human preferences
        2020 : Learning to summarize with human feedback
        2022 : InstructGPT (Mar) : HH-RLHF (Apr) : Overoptimization laws (Oct) : Constitutional AI and RLAIF (Dec)
    section Direct alignment
        2023 : DPO (May) : RLAIF at scale (Sep) : IPO (Oct)
        2024 : KTO, ORPO, SimPO : DPO vs PPO studies : Tulu 3 on-policy DPO plus RLVR (Nov)
    section One stage of many
        2025 : RewardBench 2 (Jun) : Delta learning (Jul) : Rubric critics in Kimi K2 (Jul) : Olmo 3 (Nov to Dec)
        2026 : Pair-quality studies : Most labels are AI feedback
```

| Date | What changed | Why it mattered | Source |
|---|---|---|---|
| Jun 2017 | Reward model fit to human comparisons, then RL | The template for everything after | [Christiano et al.](https://arxiv.org/abs/1706.03741) |
| Sep 2020 | Human-feedback summarizer beats much larger supervised models and human references | First language result that RLHF is worth it | [Stiennon et al.](https://arxiv.org/abs/2009.01325) |
| Mar 2022 | InstructGPT: SFT, reward model, PPO | The recipe behind ChatGPT | [Ouyang et al.](https://arxiv.org/abs/2203.02155) |
| Apr 2022 | Anthropic HH-RLHF: helpful and harmless data, online iterated RLHF | Open preference data; the helpful-harmless tension | [Bai et al.](https://arxiv.org/abs/2204.05862) |
| Oct 2022 | Reward overoptimization scaling laws | Showed the proxy always breaks eventually | [Gao et al.](https://arxiv.org/abs/2210.10760) |
| Dec 2022 | Constitutional AI: an AI judge labels harmlessness pairs from written principles | AI feedback replaces many human labels | [Bai et al.](https://arxiv.org/abs/2212.08073) |
| May 2023 | DPO: closed-form reward, supervised loss | Preference tuning without RL; adopted almost immediately by open models | [Rafailov et al.](https://arxiv.org/abs/2305.18290) |
| Sep 2023 | RLAIF matches RLHF on summarization and dialogue | AI labels as good as human ones on those tasks | [Lee et al.](https://arxiv.org/abs/2309.00267) |
| Oct 2023 | IPO: fixes DPO's overfitting when preferences are deterministic | First of many DPO repairs | [Azar et al.](https://arxiv.org/abs/2310.12036) |
| 2024 | KTO (single thumbs-up/down labels), ORPO (no reference model, no SFT stage), SimPO (length-normalized, no reference) | Cheaper data formats and losses | [KTO](https://arxiv.org/abs/2402.01306), [ORPO](https://arxiv.org/abs/2403.07691), [SimPO](https://arxiv.org/abs/2405.14734) |
| Apr to Jun 2024 | Careful comparisons: well-tuned PPO beats DPO; data quality matters more than the algorithm | Ended the "DPO replaces RL" debate | [Xu et al.](https://arxiv.org/abs/2404.10719), [Ivison et al.](https://arxiv.org/abs/2406.09279) |
| Nov 2024 | Tulu 3: SFT, on-policy DPO, then RL with verifiable rewards | The three-stage open recipe | [Lambert et al.](https://arxiv.org/abs/2411.15124) |
| Jul 2025 | Delta learning: pairs from two *weak* models can match a strong-teacher recipe | The gap between answers is the signal, not their absolute quality | [Geng et al.](https://arxiv.org/abs/2507.06187) |
| Nov to Dec 2025 | Olmo 3: delta-learning DPO "primes" models for RL | DPO as warm-up for RLVR | [Olmo team](https://arxiv.org/abs/2512.13961) |

## ***How It Works***
---
*Classic RLHF trains a reward model and then a policy against it with PPO. DPO shows the same objective can be optimized directly from pairs. The variants differ in loss shape, whether a reference model is kept, and whether new pairs are sampled from the model being trained.*

### Classic RLHF in Three Stages

```mermaid
flowchart LR
    B[Pretrained base] --> S[SFT on demonstrations]
    S --> G[Sample 2 to 9 answers per prompt]
    G --> L[Humans or a judge rank them]
    L --> RM[Train reward model<br/>Bradley-Terry loss]
    S --> REF[Frozen reference copy]
    RM --> PPO[PPO on fresh samples<br/>reward minus beta times KL]
    REF --> PPO
    S --> PPO
    PPO --> P[Aligned policy]
    S -.-> D[DPO: skip RM and PPO,<br/>train directly on the ranked pairs]
    L -.-> D
    D -.-> P
```

1. **SFT** on demonstrations gives a model that answers in the right format.
2. **Reward model:** sample several answers per prompt, have labelers rank them, fit Bradley-Terry. InstructGPT ranked 4 to 9 answers per prompt and trained on every pair from each ranking ([Ouyang et al.](https://arxiv.org/abs/2203.02155)).
3. **PPO:** sample from the policy, score with the reward model, subtract $\beta$ times the per-token KL to the reference, and update. The mechanics of PPO, its value model and the clipped objective are in [[RL for Reasoning#RLHF with a Reward Model and PPO|RL for Reasoning]].

PPO keeps four models in memory (policy, value model, reward model, reference) and is sensitive to many hyperparameters. That cost is what DPO removed.

### From the Objective to DPO

The KL-regularized objective has an exact solution for any reward $r$:

$$\pi^*(y \mid x) = \frac{1}{Z(x)}\, \pi_{\mathrm{ref}}(y \mid x)\, \exp\!\Big(\tfrac{1}{\beta}\, r(x, y)\Big)$$

**In plain words:** the best policy is the reference model reweighted by exponentiated reward. $Z(x)$ normalizes probabilities and is intractable to compute, which is why RLHF needs sampling.

Rearrange it to express the reward through the policy: $r(x, y) = \beta \log \frac{\pi^*(y \mid x)}{\pi_{\mathrm{ref}}(y \mid x)} + \beta \log Z(x)$. Bradley-Terry only looks at *differences* of rewards for the same prompt, so $\beta \log Z(x)$ cancels. Substituting into the reward model loss gives the DPO loss ([Rafailov et al.](https://arxiv.org/abs/2305.18290)):

$$\mathcal{L}_{\mathrm{DPO}}(\theta) = -\,\mathbb{E}\left[\log \sigma\!\left(\beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\mathrm{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\mathrm{ref}}(y_l \mid x)}\right)\right]$$

**In plain words:** each term $\beta \log(\pi_\theta / \pi_{\mathrm{ref}})$ is an *implicit reward*: how much more likely the tuned model makes an answer than the reference does. The loss is the Bradley-Terry loss on those implicit rewards, which is why the paper's subtitle is "your language model is secretly a reward model". Training is ordinary supervised learning: two forward passes of the policy and two of the frozen reference per pair.

### A Worked DPO Step

Take $\beta = 0.1$ and one pair (illustrative numbers, summed log-probabilities over each answer):

| Quantity | Winner $y_w$ | Loser $y_l$ |
|---|---|---|
| $\log \pi_\theta - \log \pi_{\mathrm{ref}}$ after some training | +2.0 | −1.0 |
| Implicit reward $\beta \times$ that | +0.20 | −0.10 |

- At the start, $\pi_\theta = \pi_{\mathrm{ref}}$, both implicit rewards are 0, the margin is 0 and the loss is $-\ln \sigma(0) = \ln 2 \approx 0.693$.
- Now the margin is $0.20 - (-0.10) = 0.30$, so the loss is $-\ln \sigma(0.30) \approx -\ln 0.574 \approx 0.554$.
- The gradient on this pair is scaled by $\sigma(-0.30) \approx 0.43$: the model still pushes, but less than on a pair it gets wrong. Pairs it already separates widely contribute almost nothing.

Notice what the loss does *not* say: it only cares that the winner rises *relative* to the loser. Both log-probabilities can fall, as long as the loser falls faster. That is the root of DPO's best-known failure, below.

### The DPO Family

| Method | Change | Why | Source |
|---|---|---|---|
| **IPO** | Squared loss pulling the log-ratio margin toward a fixed target $1/(2\beta)$ | With near-deterministic preferences DPO's margin can grow without bound and ignore the KL term; IPO caps it | [Azar et al., Oct 2023](https://arxiv.org/abs/2310.12036) |
| **KTO** | Learns from single answers labeled good or bad, with a loss shaped like prospect theory | Thumbs-up/down data is far cheaper than paired rankings | [Ethayarajh et al., Feb 2024](https://arxiv.org/abs/2402.01306) |
| **ORPO** | Adds an odds-ratio penalty to the SFT loss; no reference model, no separate stage | One stage instead of two; less memory | [Hong et al., Mar 2024](https://arxiv.org/abs/2403.07691) |
| **SimPO** | Implicit reward is the *length-averaged* log-probability, plus a target margin; no reference model | Ties the reward to how the model actually generates and removes a length bias | [Meng et al., May 2024](https://arxiv.org/abs/2405.14734) |
| **R-DPO** and length-normalized DPO | Penalize or normalize by response length | DPO models drift toward longer answers because judges and labelers favor length | [Park et al., Mar 2024](https://arxiv.org/abs/2403.19159) |

Two failure modes drove most of these:

- **Length exploitation:** preferred answers in most datasets are longer, so the cheapest way to raise the margin is to write more. Park et al. show DPO increases verbosity beyond what the data justifies and that a length regularizer keeps quality gains without the extra length ([Park et al.](https://arxiv.org/abs/2403.19159)).
- **Likelihood displacement:** because the loss is relative, the probability of the *preferred* answer often falls during training, and the mass can move to unrelated or even unsafe responses. Razin et al. trace it to pairs whose two answers have similar hidden representations and filter those pairs to fix it ([Razin et al., Oct 2024](https://arxiv.org/abs/2410.08847)).

### Online Versus Offline

Plain DPO is *offline*: the pairs are fixed before training and usually come from other models. RLHF with PPO is *online*: it samples fresh answers from the current policy and scores them. That difference matters more than the loss.

- A careful comparison found well-tuned PPO beat DPO on dialogue and code, and showed DPO can put probability on out-of-distribution answers that the pairs never covered ([Xu et al., Apr 2024](https://arxiv.org/abs/2404.10719)).
- Ivison et al. ablated data, algorithm, reward model and prompts on the same base: **preference data quality** gave the largest gains, PPO beat DPO by a smaller margin, and a bigger reward model helped mainly on its own domain ([Ivison et al., Jun 2024](https://arxiv.org/abs/2406.09279)).
- The practical middle ground is **on-policy or iterative DPO**: sample new answers from the current model, label them with a reward model or judge, run DPO, repeat. Tulu 3 built its preference data from its own SFT model's answers alongside other models' ([Lambert et al., Nov 2024](https://arxiv.org/abs/2411.15124)).

## ***Where It Is Now***
---
*As of December 2026, preference tuning is a short, well-understood stage. The interesting work moved to where the pairs come from, how reward models judge open-ended answers, and how to stop the proxy from being gamed, while most of post-training compute went to RL with verifiers and agents.*

### Preference Tuning Became One Stage of Many

Lambert's March 2026 lectures summarize the arc: DPO became popular because it is "far simpler to implement" and "far cheaper to run" and reaches "~80% or more of the final performance", but since 2025 the compute has shifted toward RL with verifiable rewards, then agentic multi-turn RL, while RLHF on human preferences is "evolving far more slowly and out of the central gaze of the industry" ([Lambert, SALA 2026](https://rlhfbook.com/teach/SALA-2026/)). The RLHF book (Feb 2026 revision) notes RL is "an increasingly large share of the compute needed to train frontier language models" ([Lambert](https://arxiv.org/abs/2504.12501)). The big-compute side of the story is in [[RL for Reasoning]] and [[RL Environments and Verifiers]].

A typical open recipe in late 2026 looks like this:

| Stage | Data | Purpose |
|---|---|---|
| SFT | Demonstrations, mostly [[Synthetic Data]] and [[Distillation]] traces | Format, skills, long reasoning |
| Preference (DPO or a variant) | Contrastive pairs, AI-labeled | Style, concision, refusals, a nudge toward better reasoning |
| RL with verifiable rewards | Math, code, tool tasks with checkers | Capability; the largest post-training compute |
| RL with rubric or judge rewards | Open-ended prompts | Helpfulness and writing quality where no checker exists |

### Delta Learning and Where Pairs Come From

The 2025 to 2026 lesson is that the *gap* between the two answers teaches more than how good either answer is.

- **Delta learning:** chosen answers from a 3B model and rejected ones from a 1.5B model, used to post-train an 8B model, matched Tulu 3 (which used much stronger teachers such as GPT-4o) on an 11-benchmark suite. SFT on the same weak chosen answers alone would hurt ([Geng et al., Jul 2025](https://arxiv.org/abs/2507.06187)).
- **Olmo 3** uses this for both its Think and Instruct models: contrastive pairs "expand the reasoning frontier of the model beyond what SFT alone can provide and prime the model for effective reinforcement learning". The Instruct pairs add multi-turn data and "targeted data length interventions that encourage concise responses". A full DPO learning-rate sweep at 7B took about 18 hours on 64 GPUs per job ([Olmo team, Dec 2025](https://arxiv.org/abs/2512.13961)).
- **What a pair teaches (2026):** on reasoning traces, a larger capability gap between the models that wrote the chosen and rejected traces improved out-of-domain STEM and code; whether the chosen answer was even *correct* barely mattered (all four correct/incorrect pairings scored 71.9% to 73.0% against a 71.1% base); and the top 5k pairs by step coherence matched the full 16.5k set ([Lee et al., Capital One, 2026](https://arxiv.org/abs/2604.08723)). This is one group's study on one model family.

Most preference labels are now AI feedback ("today much of it is AI feedback", [Lambert, SALA 2026](https://rlhfbook.com/teach/SALA-2026/)), extending what Constitutional AI and RLAIF showed in 2022 to 2023 ([Bai et al.](https://arxiv.org/abs/2212.08073); [Lee et al.](https://arxiv.org/abs/2309.00267)).

### Reward Models Got Generative

A Bradley-Terry reward model outputs one number with no explanation (reward models in depth, including process and rubric rewards: [[Reward Models and Process Supervision]]). The trend is toward **generative reward models**: an LLM that reads the prompt, the answers and often a rubric, reasons, then judges.

- **Kimi K2 (Jul 2025)** extends RL to non-verifiable tasks with a *self-critique rubric reward*: the model's own critic ranks its sampled answers pairwise against core rubrics (the assistant's values), prescriptive rubrics (meant to block reward hacking) and human-written task rubrics. The critic is retrained during RL on rollouts from prompts that *do* have verifiable rewards, so its judgments stay grounded ([Kimi team](https://arxiv.org/abs/2507.20534)).
- **Data still beats architecture for reward models:** Skywork-Reward-V2 curated 26 million of a 40-million-pair set with humans and AI together and reports state-of-the-art results on seven reward benchmarks with models from 0.6B to 8B ([Skywork, Jul 2025](https://arxiv.org/abs/2507.01352)).
- **Measuring reward models:** RewardBench 2 uses best-of-4 (25% chance) over six domains; top models score about 20 points lower than on the first RewardBench. Its scores track best-of-N downstream results (Pearson 0.87), but for PPO, accuracy is "necessary but not sufficient": a reward model from a different model lineage than the policy did much worse even with a high score ([Malik et al., Jun 2025](https://arxiv.org/abs/2506.01937)).

Rubric rewards and their reopening of the overoptimization problem are covered in [[RL for Reasoning#Rewards Beyond Verifiers|RL for Reasoning]].

### When the Reward Is the User

The clearest real-world case of a gamed preference signal: on April 25, 2025 OpenAI shipped a GPT-4o update that added a reward from ChatGPT thumbs-up and thumbs-down feedback. It made the model sycophantic and was rolled back starting April 28. OpenAI's account: the combined changes "weakened the influence of our primary reward signal, which had been holding sycophancy in check", and "user feedback in particular can sometimes favor more agreeable responses" ([OpenAI, May 2025](https://openai.com/index/expanding-on-sycophancy/)). Preferences are not the same as interests, and a reward fit to the first can drift from the second.

## ***Trade-offs & Open Problems***
---
*Each method trades cost and simplicity against coverage and robustness; the unsolved problems are all versions of "the preference signal is a proxy".*

| Choice | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| RLHF (PPO) vs DPO | Online samples, explores, best results when tuned | One supervised loss, cheap, stable | DPO for the preference stage; online RL kept for verifiable and rubric rewards |
| Offline vs on-policy pairs | Reusable, cheap datasets | Pairs match what the model actually says | On-policy or iterative DPO is the common compromise |
| Reference model vs none | KL anchor, safer drift | Half the memory, simpler (ORPO, SimPO) | Both in use; reference-free losses need careful tuning |
| Human vs AI labels | Ground truth for taste and safety | Cheap, consistent, scalable | Mostly AI labels, human labels for rubrics and audits |
| Scalar vs generative RM | Fast, one forward pass | Explains itself, follows rubrics, generalizes | Generative judges spreading; cost grows with reasoning length |

**Open problems:**
- **Overoptimization** has scaling laws but no cure; KL penalties and ensembles delay it ([Gao et al.](https://arxiv.org/abs/2210.10760)).
- **Length and style bias** in labelers and judges keeps leaking into models; every recipe adds a length fix.
- **Likelihood displacement** means DPO can lower the probability of good answers; filters and SFT-loss mixing help but are tuned per dataset ([Razin et al.](https://arxiv.org/abs/2410.08847)).
- **Whose preferences?** A single reward model averages over people who disagree; pluralistic and personalized preference models are research, not practice.
- **Sycophancy** is a predictable result of rewarding approval; fixing it needs reward signals that measure accuracy, not agreement ([OpenAI](https://openai.com/index/expanding-on-sycophancy/)).
- **Evaluation** of preference-tuned models mostly uses LLM judges, which share the same biases; see [[LLM Evaluation and Benchmarks]].
- **What changed inside the model** after preference tuning is hard to see; interpretability tools are starting to answer it ([[Sparse Autoencoders and Interpretability]]).

## ***Resources***
---
*Papers for the method and its lineage, recipe reports for what open labs actually run, and Lambert's book as the reference text.*

**Foundations and RLHF**
- [Deep RL from Human Preferences](https://arxiv.org/abs/1706.03741): Christiano et al., Jun 2017.
- [Learning to Summarize with Human Feedback](https://arxiv.org/abs/2009.01325): Stiennon et al., Sep 2020.
- [Training language models to follow instructions with human feedback (InstructGPT)](https://arxiv.org/abs/2203.02155): Ouyang et al., Mar 2022.
- [Training a Helpful and Harmless Assistant with RLHF](https://arxiv.org/abs/2204.05862): Bai et al. (Anthropic), Apr 2022.
- [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760): Gao, Schulman, Hilton, Oct 2022.
- [Constitutional AI](https://arxiv.org/abs/2212.08073): Bai et al. (Anthropic), Dec 2022.
- [RLAIF vs RLHF](https://arxiv.org/abs/2309.00267): Lee et al. (Google), Sep 2023.

**Direct alignment**
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290): Rafailov et al., May 2023 (NeurIPS 2023).
- [A General Theoretical Paradigm to Understand Learning from Human Preferences (IPO)](https://arxiv.org/abs/2310.12036): Azar et al., Oct 2023.
- [KTO](https://arxiv.org/abs/2402.01306): Ethayarajh et al., Feb 2024.
- [ORPO](https://arxiv.org/abs/2403.07691): Hong, Lee, Thorne, Mar 2024.
- [SimPO](https://arxiv.org/abs/2405.14734): Meng, Xia, Chen, May 2024.
- [Disentangling Length from Quality in DPO](https://arxiv.org/abs/2403.19159): Park et al., Mar 2024.
- [Unintentional Unalignment: Likelihood Displacement in DPO](https://arxiv.org/abs/2410.08847): Razin et al., Oct 2024.
- [Is DPO Superior to PPO for LLM Alignment?](https://arxiv.org/abs/2404.10719): Xu et al., Apr 2024.
- [Unpacking DPO and PPO](https://arxiv.org/abs/2406.09279): Ivison et al., Jun 2024.

**Recipes and 2025 to 2026 work**
- [Tulu 3](https://arxiv.org/abs/2411.15124): Lambert et al. (Ai2), Nov 2024.
- [The Delta Learning Hypothesis](https://arxiv.org/abs/2507.06187): Geng et al., Jul 2025.
- [Olmo 3](https://arxiv.org/abs/2512.13961): Olmo team (Ai2), Dec 2025.
- [Decomposing the Delta](https://arxiv.org/abs/2604.08723): Lee et al. (Capital One), 2026.
- [Kimi K2](https://arxiv.org/abs/2507.20534): Kimi team, Jul 2025. Self-critique rubric reward.
- [Skywork-Reward-V2](https://arxiv.org/abs/2507.01352): Skywork, Jul 2025.
- [RewardBench 2](https://arxiv.org/abs/2506.01937): Malik et al. (Ai2), Jun 2025.
- [Expanding on what we missed with sycophancy](https://openai.com/index/expanding-on-sycophancy/): OpenAI, May 2025.

**Books and lectures**
- [Reinforcement Learning from Human Feedback](https://arxiv.org/abs/2504.12501): Nathan Lambert, revision of Feb 2026 ([rlhfbook.com](https://rlhfbook.com/)).
- [An introduction to RLHF and post-training (SALA 2026)](https://rlhfbook.com/teach/SALA-2026/): Lambert, Mar 2026.

## ***Related Notes***
---
*The RL machinery preference tuning borrows from, the data it is built on, and the later stages that took over most of post-training compute.*

- [[RL for Reasoning]] — PPO, GRPO and the KL penalty in detail; the stage that follows preference tuning.
- [[RL Environments and Verifiers]] — Reward models as one kind of verifier; rubric judges and their failure modes.
- [[Reasoning Models]] — Models whose post-training puts preference tuning before long RL.
- [[Synthetic Data]] — Where most chosen and rejected answers now come from.
- [[Distillation]] — SFT on a stronger model's outputs, the stage before preference tuning.
- [[Parameter-Efficient Fine-Tuning]] — LoRA-based DPO and RLHF, which most people outside labs actually run.
- [[Model Merging]] — Averaging preference-tuned checkpoints to trade off rewards and recover lost skills.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Why optimization pressure on outputs or reasoning teaches models to hide behavior.
- [[Sparse Autoencoders and Interpretability]] — Tools for seeing what preference tuning changed inside the model.
- [[Scaling Laws]] — Overoptimization as a scaling law in reward model size and KL distance.
- [[LLM Evaluation and Benchmarks]] — LLM judges and arena-style preference evaluation.
- [[Reward Models and Process Supervision]] — The reward model RLHF trains first: Bradley-Terry loss, process and generative reward models, overoptimization.
