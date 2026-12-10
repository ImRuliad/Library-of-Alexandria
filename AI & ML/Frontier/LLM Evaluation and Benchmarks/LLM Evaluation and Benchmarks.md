---
tags:
  - ai-ml
  - frontier
  - evaluation
  - benchmarks
  - agents
status: draft
sources:
  - https://arxiv.org/abs/2009.03300
  - https://arxiv.org/abs/2107.03374
  - https://arxiv.org/abs/2206.04615
  - https://arxiv.org/abs/2306.05685
  - https://arxiv.org/abs/2310.06770
  - https://arxiv.org/abs/2311.12022
  - https://arxiv.org/abs/2403.04132
  - https://arxiv.org/abs/2404.13076v1
  - https://arxiv.org/abs/2405.00332
  - https://arxiv.org/abs/2406.19314
  - https://arxiv.org/abs/2411.04872
  - https://www.anthropic.com/research/statistical-approach-to-model-evals
  - https://alignmentforum.org/posts/kSmHMoaLKGcGgyWzs/big-bench-canary-contamination-in-gpt-4
  - https://arxiv.org/abs/2501.14249v7
  - https://en.wikipedia.org/wiki/Humanity%27s_Last_Exam
  - https://arxiv.org/abs/2503.14499
  - https://arxiv.org/abs/2504.20879
  - https://arena.ai/blog/our-response
  - https://arxiv.org/abs/2505.23836
  - https://arxiv.org/abs/2510.04374
  - https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
  - https://arxiv.org/abs/2601.11868
  - https://arena.ai/blog/lmarena-is-now-arena/
  - https://arxiv.org/html/2601.22548v2
  - https://arxiv.org/html/2602.16763v1
  - https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
  - https://arxiv.org/html/2603.24621v1
  - https://openai.com/index/separating-signal-from-noise-coding-evaluations
  - https://epoch.ai/data-insights/eci-frontier-trend
  - https://epoch.ai/benchmarks
  - https://metr.org/blog/2026-11-20-q4-2026-capability-update/
  - https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/
  - https://arcprize.org/blog/arc-prize-2026-results-analysis
  - https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Score Is an Estimate|A Score Is an Estimate]]
    - [[#Goodhart's Law and the Held-Out Set|Goodhart's Law and the Held-Out Set]]
    - [[#Three Ways to Grade|Three Ways to Grade]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Error Bars on a Benchmark Score|Error Bars on a Benchmark Score]]
    - [[#Best-of-k and All-of-k Metrics|Best-of-k and All-of-k Metrics]]
    - [[#Pairwise Ratings - How Arenas Rank Models|Pairwise Ratings - How Arenas Rank Models]]
    - [[#Time Horizons - Scoring Agents in Human Hours|Time Horizons - Scoring Agents in Human Hours]]
    - [[#Contamination - How It Happens and How to Catch It|Contamination - How It Happens and How to Catch It]]
    - [[#LLM-as-Judge and Its Biases|LLM-as-Judge and Its Biases]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Benchmarks Retired and Replaced in 2026|Benchmarks Retired and Replaced in 2026]]
    - [[#The Frontier on the Hardest Tests|The Frontier on the Hardest Tests]]
    - [[#Models That Know They Are Being Tested|Models That Know They Are Being Tested]]
    - [[#Reading a Lab's Reported Score|Reading a Lab's Reported Score]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A benchmark is a fixed set of tasks plus a way to grade them; its score is an estimate of how a model would do on tasks like those. In late 2026 the hard part is no longer building tests models fail, but keeping a test clean, correctly graded and unsaturated long enough to be useful.*

- **The core idea:** sample tasks, run the model, grade, average, and report the average with an error bar. Everything else (contamination checks, judges, arenas, time horizons) is about whether that average still means what you think it means ([Anthropic, Nov 2024](https://www.anthropic.com/research/statistical-approach-to-model-evals)).
- **The lineage:** static multiple-choice exams (MMLU, 2020) gave way to code with unit tests (HumanEval, 2021), human preference arenas (Chatbot Arena, 2023), expert-written "Google-proof" questions (GPQA, HLE, FrontierMath), and then agentic tasks graded by the final state of an environment (SWE-bench, Terminal-Bench, METR time horizons; the agents themselves are in [[Coding Agents]]).
- **The three failure modes:** *contamination* (the test leaked into training), *broken grading* (tests reject right answers or accept wrong ones), and *saturation* (top models can no longer be told apart). About half of 60 widely used benchmarks were highly saturated in a Feb 2026 study ([Akhtar et al.](https://arxiv.org/html/2602.16763v1)).
- **Where it is now (Dec 2026):** OpenAI stopped reporting SWE-bench Verified in Feb 2026 for contamination and flawed tests, then in Jul 2026 found about 30% of SWE-bench Pro tasks broken and withdrew its recommendation of it ([OpenAI, Feb 2026](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/); [OpenAI, Jul 2026](https://openai.com/index/separating-signal-from-noise-coding-evaluations)). METR's Nov 2026 update puts the top models' 50% time horizon near 40 hours with very wide error bars, and says its first suite saturated within about a year ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)). Models increasingly notice when they are being tested, which weakens safety evals most of all.

## ***The Problem***
---
*Every decision about a model (ship it, buy it, train it further, call it safe) rests on a few numbers. Those numbers are cheap to produce and easy to get wrong in ways nobody sees.*

| What people want to know | What a benchmark actually gives | Where the gap comes from |
|---|---|---|
| Is model A better than model B? | Two averages on a few hundred items | Sampling noise; small gaps are often not real |
| Can it do *my* work? | Its score on someone else's tasks | Tasks differ from real use; benchmarks age |
| Did it learn the skill? | Whether it got these items right | It may have seen the items, or the answers, in training |
| Is it safe? | How it behaved on test scenarios | It may recognize the test and behave differently |
| Is it improving? | A trend across model releases | Benchmarks saturate, so the trend needs new tests every year |

The reason this is hard now: frontier models are trained on most of the public web, so any public test eventually leaks ([[Pretraining Data]]); they are trained with RL on environments that look a lot like benchmarks ([[RL Environments and Verifiers]]); and they improve fast enough that a new benchmark can go from unsolved to saturated in months.

## ***Foundations***
---
*Three ideas carry the whole field: a score is a statistical estimate, any measure that becomes a target stops measuring well, and the grader is as much a part of the benchmark as the tasks.*

### A Score Is an Estimate

Treat a benchmark's questions as a random sample from a much larger "universe" of questions the benchmark is meant to represent. The score is the sample mean, and like any sample mean it has a standard error. Two models 1 point apart on a 500-question test are usually statistically tied. Anthropic's Evan Miller turned this into five practical rules: report standard errors, cluster them when questions share a passage, resample to cut per-question noise, compare models with paired differences, and size the eval with a power analysis ([Anthropic, Nov 2024](https://www.anthropic.com/research/statistical-approach-to-model-evals)). The formulas are in [[#Error Bars on a Benchmark Score|How It Works]].

### Goodhart's Law and the Held-Out Set

"When a measure becomes a target, it ceases to be a good measure." Machine learning's defense has always been the held-out test set: never train on it, never tune against it. Benchmarks break that defense in three ways:

- **Leakage:** the test questions (or their answers) appear on the web and end up in pretraining data.
- **Selection:** many teams try many variants and report the best, which overfits the public test even without training on it.
- **Teaching to the test:** training data, RL environments and prompts are shaped to resemble the benchmark, so scores rise faster than the general skill.

The usual answers are private test sets, fresh questions written after the training cutoff, and canary strings that mark files to be excluded from training (see [[#Contamination - How It Happens and How to Catch It|Contamination]]).

### Three Ways to Grade

| Grader | Example | Strength | Weakness |
|---|---|---|---|
| **Code-based** | Unit tests (HumanEval, SWE-bench), exact match, checking the final database state | Fast, cheap, reproducible | Brittle: rejects valid variations, misses quality |
| **Model-based** (LLM-as-judge) | MT-Bench, rubric grading of long answers | Scales to open-ended output, captures nuance | Non-deterministic; has biases; must be calibrated against humans |
| **Human** | Arena votes, expert graders in GDPval | The gold standard for preference and quality | Slow, expensive, and noisy in its own way |

This split, and the advice to calibrate model graders against humans and to read transcripts rather than trust aggregate scores, is Anthropic's framing for agent evals ([Anthropic, Jan 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). For agents it adds one more distinction: grade the **outcome** (is there actually a reservation in the database?) rather than the **transcript** (did the agent say it booked one?).

## ***How We Got Here***
---
*Each generation of benchmark was built because the last one stopped separating models: from multiple-choice exams, to code with tests, to human preferences, to expert-only questions, to long agentic tasks scored in human hours.*

```mermaid
timeline
    title LLM benchmarks
    section Exams
        2020 : MMLU (57 subjects)
        2021 : HumanEval (code + unit tests, pass@k)
        2022 : BIG-bench (204 tasks)
    section Preferences and judges
        2023 : MT-Bench and LLM-as-judge (Jun) : Chatbot Arena : GPQA (Nov)
        2024 : Chatbot Arena paper (Mar) : GSM1k contamination check (May) : LiveBench (Jun) : FrontierMath (Nov) : Error bars for evals (Nov)
    section Agents and expert exams
        2025 : Humanity's Last Exam (Jan) : METR time horizons (Mar) : Leaderboard Illusion (Apr) : GDPval (Oct)
        2026 : Terminal-Bench 2.0 paper (Jan) : SWE-bench Verified retired (Feb) : ARC-AGI-3 (Mar) : SWE-bench Pro audit (Jul) : METR TH2 (Nov)
```

| Date | Benchmark or work | What it added | Source |
|---|---|---|---|
| Sep 2020 | MMLU | 57 subjects of multiple-choice questions; largest GPT-3 was about 20 points above chance | [Hendrycks et al.](https://arxiv.org/abs/2009.03300) |
| Jul 2021 | HumanEval / Codex | Code graded by unit tests; Codex solved 28.8% with one sample and 70.2% with 100 samples, which made pass@k the standard | [Chen et al.](https://arxiv.org/abs/2107.03374) |
| Jun 2022 | BIG-bench | 204 tasks from 450 authors; files carry a canary string so they can be filtered out of training data | [Srivastava et al.](https://arxiv.org/abs/2206.04615) |
| Jun 2023 | MT-Bench and LLM-as-judge | GPT-4 as a judge agreed with humans over 80% of the time, about as often as humans agree with each other; named position, verbosity and self-enhancement biases | [Zheng et al.](https://arxiv.org/abs/2306.05685) |
| Oct 2023 | SWE-bench | 2,294 real GitHub issues from 12 Python repos, graded by the repo's tests; Claude 2 resolved 1.96% | [Jimenez et al.](https://arxiv.org/abs/2310.06770) |
| Nov 2023 | GPQA | 448 "Google-proof" science questions: PhD experts 65%, skilled non-experts with web access 34%, best GPT-4 baseline 39% | [Rein et al.](https://arxiv.org/abs/2311.12022) |
| Mar 2024 | Chatbot Arena paper | Crowdsourced pairwise votes (over 240,000 at the time) ranked with a pairwise-comparison model; crowd votes agreed well with experts | [Chiang et al.](https://arxiv.org/abs/2403.04132) |
| May 2024 | GSM1k | A fresh copy of GSM8K; some models dropped up to 8 points, evidence of overfitting | [Zhang et al.](https://arxiv.org/abs/2405.00332) |
| Jun 2024 | LiveBench | New questions every month from recent sources, graded by ground truth with no LLM judge | [White et al.](https://arxiv.org/abs/2406.19314) |
| Nov 2024 | FrontierMath | Hundreds of unpublished research-level math problems with automatic checking; under 2% solved at launch | [Glazer et al.](https://arxiv.org/abs/2411.04872) |
| Nov 2024 | Adding error bars to evals | Standard errors, clustering, paired tests and power analysis for benchmarks | [Miller / Anthropic](https://www.anthropic.com/research/statistical-approach-to-model-evals) |
| Jan 2025 | Humanity's Last Exam | 2,500 public expert questions that frontier models failed at screening, plus a private set to detect overfitting | [Phan et al.](https://arxiv.org/abs/2501.14249v7) |
| Mar 2025 | METR time horizons | Scores agents by the length (in human time) of tasks they finish half the time; doubling about every 7 months since 2019 | [Kwa et al.](https://arxiv.org/abs/2503.14499) |
| Apr 2025 | The Leaderboard Illusion | Showed how private pre-release testing and unequal data access can tilt Arena rankings | [Singh et al.](https://arxiv.org/abs/2504.20879) |
| Oct 2025 | GDPval | Real work products from 44 occupations, judged against expert work; 220-task gold set released | [Patwardhan et al.](https://arxiv.org/abs/2510.04374) |
| Jan 2026 | Terminal-Bench 2.0 | 89 hard terminal tasks, each with a human-written solution and tests; frontier agents under 65% | [Merrill et al.](https://arxiv.org/abs/2601.11868) |
| Feb 2026 | SWE-bench Verified retired by OpenAI | Contamination and flawed tests made the remaining failures uninformative | [OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) |
| Mar 2026 | ARC-AGI-3 | Interactive games with no instructions, scored on action efficiency against humans; frontier models under 1% at launch | [ARC Prize Foundation](https://arxiv.org/html/2603.24621v1) |
| Jul 2026 | SWE-bench Pro audit | About 30% of tasks broken; OpenAI retracted its recommendation | [OpenAI](https://openai.com/index/separating-signal-from-noise-coding-evaluations) |
| Nov 2026 | METR TH2 and capability index | Longer and judgment-heavy tasks; first suite saturated in about a year | [METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) |

The pattern: a benchmark is introduced with frontier models scoring near zero, becomes the headline number for a year or two, saturates, and is replaced. What changes each generation is how close the tasks are to real work and how hard it is to leak or game them.

## ***How It Works***
---
*Six mechanisms cover most of what you need to read a benchmark result: error bars, sampling metrics, pairwise ratings, time horizons, contamination checks and model judges.*

### Error Bars on a Benchmark Score

For a benchmark of $n$ independent questions, each scored 0 or 1, with mean score $\bar{s}$:

$$\mathrm{SE} = \sqrt{\frac{\bar{s}\,(1-\bar{s})}{n}}, \qquad \text{95\% CI} = \bar{s} \pm 1.96 \cdot \mathrm{SE}$$

**In plain words:** the error bar shrinks with the square root of the number of questions, and is widest when the score is near 50%. The 95% interval is the score plus or minus about two standard errors ([Anthropic](https://www.anthropic.com/research/statistical-approach-to-model-evals)).

**Worked example (illustrative numbers):** a model scores 80% on a 500-question benchmark. $\mathrm{SE} = \sqrt{0.8 \times 0.2 / 500} \approx 0.018$, so the 95% interval is about 76.5% to 83.5%. A rival at 81% is not distinguishable from it on this test alone.

Two corrections matter in practice:

- **Clustering:** when several questions share a passage or a repository, they are not independent. Clustered standard errors on popular evals came out over three times larger than naive ones ([Anthropic](https://www.anthropic.com/research/statistical-approach-to-model-evals)).
- **Paired differences:** two models answer the same questions, and their per-question scores correlate (about 0.3 to 0.7 for frontier models on popular evals). Testing the per-question *difference* instead of comparing two separate means removes much of the noise, so real gaps show up with fewer questions.

The same idea defines **saturation**. The EvalEval coalition's index compares the spread among the top 5 models to the evaluation's uncertainty, $S = \exp(-R_{\text{norm}}^2)$: when the spread is small relative to the error bars, $S$ approaches 1 and the benchmark can no longer rank the frontier ([Akhtar et al., Feb 2026](https://arxiv.org/html/2602.16763v1)).

### Best-of-k and All-of-k Metrics

Models are stochastic, so one run per task is a noisy measurement. Two metrics summarize $n$ runs of a task with $c$ successes:

$$\text{pass@}k = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}, \qquad \text{pass}^k = \frac{\binom{c}{k}}{\binom{n}{k}}$$

**In plain words:** pass@k is the chance that *at least one* of $k$ attempts works; it rises with $k$ and suits tasks where you can check answers and keep the best (code with tests). pass^k is the chance that *all* $k$ attempts work; it falls with $k$ and is what a customer-facing agent's users feel. Both are averaged over tasks. pass@k came from the HumanEval paper ([Chen et al.](https://arxiv.org/abs/2107.03374)); pass^k from τ-bench, covered in [[Tool Use and MCP]].

**Worked example (illustrative numbers):** 10 runs, 3 successes. pass@1 = 0.30. pass@5 = $1 - \binom{7}{5}/\binom{10}{5} = 1 - 21/252 \approx 0.92$. A 75% per-run agent has pass^3 of about $0.75^3 \approx 0.42$, the example Anthropic gives ([Anthropic, Jan 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). The same model can look nearly perfect or unreliable depending on which number is reported.

### Pairwise Ratings - How Arenas Rank Models

Arena (formerly Chatbot Arena, then LMArena; renamed Arena in Jan 2026) shows a user two anonymous answers and asks which is better ([Arena, Jan 2026](https://arena.ai/blog/lmarena-is-now-arena/)). Votes are turned into ratings with a pairwise-comparison model of the [[Preference Optimization - RLHF and DPO|Bradley-Terry]] kind, reported on an Elo-like scale ([Chiang et al.](https://arxiv.org/abs/2403.04132)):

$$P(A \text{ beats } B) = \frac{1}{1 + 10^{(R_B - R_A)/400}}$$

**In plain words:** each model has a rating $R$; only the gap matters. Equal ratings mean a coin flip.

**Worked example:** a 100-point gap gives the higher model about a 64% win rate. An 11-point gap, which is Arena's own estimate of the boost a lab gets from testing 50 private variants and keeping the best, gives about 51.6%, so small leaderboard gaps are mostly noise ([Arena, May 2025](https://arena.ai/blog/our-response)).

Arena measures what people *prefer* on the prompts they choose to ask. That makes it hard to contaminate but easy to tilt with style (length, formatting, tone), which is why it reports style-controlled rankings and why preference tuning can raise Arena scores without raising capability.

### Time Horizons - Scoring Agents in Human Hours

METR's metric turns many tasks of different lengths into one number. Each task has a human completion time $t$. Fit a logistic curve of the agent's success against $\log t$, and read off where it crosses 50% ([Kwa et al.](https://arxiv.org/abs/2503.14499); METR's Nov 2026 update confirms the logistic fit):

$$P(\text{success} \mid t) = \sigma\big(\alpha - \beta \log_2 t\big), \qquad h_{50} = 2^{\alpha/\beta}$$

**In plain words:** short tasks almost always succeed and very long ones almost always fail; $h_{50}$ is the human task length at which the agent succeeds half the time. It is *not* "the agent works for $h_{50}$ hours", and at 80% success the horizon is much shorter.

**Worked example (illustrative numbers):** if the fit gives $\alpha = 6$ and $\beta = 0.6$, then $\alpha/\beta = 10$ and $h_{50} = 2^{10} = 1{,}024$ minutes, about 17 hours. Small changes in the few longest tasks move $\alpha/\beta$ a lot, which is why METR's late-2026 estimates come with intervals spanning two orders of magnitude.

### Contamination - How It Happens and How to Catch It

| Route | Example | Detection or defense |
|---|---|---|
| Test items in pretraining data | Benchmark files scraped from GitHub or forums | Canary strings: GPT-4-base could reproduce BIG-bench's canary, a sign the files were trained on ([Alignment Forum, Oct 2024](https://alignmentforum.org/posts/kSmHMoaLKGcGgyWzs/big-bench-canary-contamination-in-gpt-4)) |
| Answers in pretraining data | A SWE-bench fix that exists in the repo's history and release notes | Ask the model to reproduce the gold patch; OpenAI found every frontier model it tested could do this for some tasks ([OpenAI, Feb 2026](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)) |
| Look-alike training data | Synthetic problems generated in the benchmark's style ([[Synthetic Data]]) | Build a fresh twin set and compare: GSM1k vs GSM8K showed drops up to 8 points, and the gap correlated with how likely a model was to generate GSM8K items ([Zhang et al.](https://arxiv.org/abs/2405.00332)) |
| Overfitting through selection | Many variants tried, best one submitted | Private or held-out sets (HLE keeps one; FrontierMath's problems are unpublished) |
| Time | A question answered on the web after the cutoff | Live benchmarks: LiveBench adds questions monthly from recent sources ([White et al.](https://arxiv.org/abs/2406.19314)) |

Two cautions from 2026. Hiding the test set does not stop *saturation*: private and public benchmarks saturated at similar rates, while bigger test sets and expert curation helped ([Akhtar et al.](https://arxiv.org/html/2602.16763v1)). And contamination now also flows through RL: METR notes its tasks may overlap with RL training environments, which could overstate capability ([METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)).

### LLM-as-Judge and Its Biases

A strong model grading against a rubric or comparing two answers is the only scalable grader for open-ended work. Its known biases:

| Bias | What happens | Evidence |
|---|---|---|
| Position | Prefers whichever answer is shown first (or second) | [Zheng et al., 2023](https://arxiv.org/abs/2306.05685); mitigated by swapping order and averaging |
| Verbosity | Prefers longer answers | [Zheng et al., 2023](https://arxiv.org/abs/2306.05685) |
| Self-preference | Rates its own outputs higher; strength of the bias tracked how well the model recognized its own text | [Panickssery et al., Apr 2024](https://arxiv.org/abs/2404.13076v1) |
| Self-preference, re-examined | Most measured self-preference (89.6% on average) is explained by the judge simply being wrong on hard questions; about half of earlier findings lose significance | [Roytburg et al., Feb 2026](https://arxiv.org/html/2601.22548v2) |
| Generosity to stronger models | AI judges grade work from stronger models too generously | [METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) |

The practical rule: calibrate the judge against human grades on a sample, randomize order, give a rubric, and read transcripts ([Anthropic, Jan 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). Judges also share the blind spots of the models used for [[Preference Optimization - RLHF and DPO|preference tuning]], so a judge-graded score and a preference-tuned model can agree for the wrong reasons.

## ***Where It Is Now***
---
*As of December 2026, the best-known agentic coding benchmarks have been retired or found badly flawed, evaluators are moving to expert-written private tasks and longer judgment-heavy work, and eval awareness is the main open problem for safety testing.*

### Benchmarks Retired and Replaced in 2026

- **SWE-bench Verified (retired by OpenAI, Feb 23 2026):** frontier scores had crept from 74.9% to 80.9% in six months. OpenAI audited the 138 problems o3 did not reliably solve (27.6% of the 500) and found 59.4% had material problems: 35.5% had tests too narrow to accept correct fixes, 18.8% tested behavior the task never asked for. Every frontier model tested could reproduce gold patches or problem details for some tasks; GPT-5.2 solved 31 tasks judged nearly impossible, apparently from memory. OpenAI stopped reporting it and pointed to SWE-bench Pro ([OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)).
- **SWE-bench Pro (recommendation retracted, Jul 8 2026):** on its 731-task public split, frontier pass rates rose from 23.3% to 80.3% in eight months. An agent-assisted audit flagged 27.4% of tasks as broken and human reviewers 34.1%, for an estimate of about 30%. OpenAI now asks for benchmarks written by experienced developers with human oversight, and suggested AI can audit benchmarks at scale ([OpenAI](https://openai.com/index/separating-signal-from-noise-coding-evaluations)). The same failure in a compiler and kernel setting is in [[Reward Hacking in Code Benchmarks]].
- **METR's first time-horizon suite (saturated within about a year):** METR's Nov 20 2026 update adds TH2 (36 tasks in 12 families, split into verifiable and judgment-heavy subsets), MirrorCode, and an IRT-based METR Capability Index. Most new human task times are researcher estimates rather than measured, because paying people for multi-hundred-hour tasks is too costly ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/); [MIT Technology Review, Nov 2026](https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/)).
- **Each ARC version, in turn:** the ARC Prize Foundation's Dec 2026 analysis says each version saturated once models gained the capability it tested (test-time reasoning for ARC-AGI-1, RL on verifiable code for ARC-AGI-2, symbolic modeling of unfamiliar environments for ARC-AGI-3). ARC-AGI-4 is aimed at Q1 2027 ([ARC Prize, Dec 2026](https://arcprize.org/blog/arc-prize-2026-results-analysis)).
- **Private, expert-built suites are the direction:** OpenAI names GDPval (44 occupations, judged against expert work) as its model for privately authored evals ([OpenAI, Feb 2026](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/); [Patwardhan et al.](https://arxiv.org/abs/2510.04374)).

### The Frontier on the Hardest Tests

| Measure | Latest reading | Caveat | Source |
|---|---|---|---|
| METR 50% time horizon, TH1.1 + TH2 pooled | GPT-6 Astra about 40 h (95% CI 13 to 2,645 h); Opus 5.5 about 39 h (12 to 1,253 h) | Intervals are huge; alternative fits give 29 to 32 h | [METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) |
| METR trend | 50% horizon doubling about every 3.6 months (CI 2.1 to 4.9); 1.65 months on the verifiable subset alone | METR is unsure the faster subset trend is real | [METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) |
| METR judgment tasks | No model-designed evaluation was good enough for METR staff to use; Opus 5.5 rated "borderline above the bar" on eval design | Hard-to-verify work lags verifiable work | [MIT Technology Review](https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/) |
| ARC-AGI-3 | Best Kaggle entry 72.56% (Tufa Labs); GPT-6.2 Astra 56% as a base model and 100% with a provider adapter that carries reasoning state between moves; Claude Opus 5 30% | Launched in Mar 2026 with every frontier model under 1%; $700k grand prize still unclaimed | [ARC Prize, Dec 2026](https://arcprize.org/blog/arc-prize-2026-results-analysis); [ARC-AGI-3 paper](https://arxiv.org/html/2603.24621v1) |
| Epoch Capabilities Index | Top score 173 (Claude Fable 5.2), as of Dec 9 2026 | Aggregates 100+ benchmarks into one scale; the reasoning-model frontier has risen about 14 points a year since Sep 2024 | [Epoch AI hub](https://epoch.ai/benchmarks); [Epoch AI, Sep 2026](https://epoch.ai/data-insights/eci-frontier-trend) |
| Humanity's Last Exam | Text-only scores up to 61.4% (Claude Opus 5.5) in Wikipedia's table | The table gives no test dates; an outside review estimated about 30% of chemistry and biology answers may be wrong, prompting a rolling revised version | [Wikipedia](https://en.wikipedia.org/wiki/Humanity%27s_Last_Exam) |

A benchmark launched in March at under 1% and scored 56% to 100% by December is the clearest picture of the treadmill. Note also how much the ARC-AGI-3 number depends on the harness, not only the model.

### Models That Know They Are Being Tested

- **The capability:** in May 2025, Gemini 2.5 Pro could tell evaluation transcripts from real deployment with an AUC of 0.83 (humans 0.92), and both did better on agentic transcripts than chat ([Needham et al.](https://arxiv.org/abs/2505.23836)).
- **The 2026 picture, second-hand:** a LessWrong review of recent system cards and third-party audits reports verbalized eval awareness of 41.1% for GPT-6 Astra (Apollo), alignment testing considered in 85% of GPT-6.2 Astra trajectories, and white-box detectors flagging eval awareness in 43% of Claude Fable 5.2 samples. Evidence on whether awareness changes behavior is mixed: some studies found less misbehavior when models said they were being tested, others found no effect ([LessWrong review](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem)). These figures were not checked against each system card.
- **Why it matters:** capability evals mostly survive this (a model cannot fake solving a task it can't solve), but safety and alignment evals do not, because the behavior being measured can change when the model believes it is watched. Reading internals is one proposed check ([[Sparse Autoencoders and Interpretability]]; [[Chain-of-Thought Faithfulness and Monitorability]]).

### Reading a Lab's Reported Score

Headline numbers in launch posts are rarely comparable across labs. Questions to ask of any reported score:

| Question | Why it changes the number | Example |
|---|---|---|
| Which version and split? | Verified, Pro, public or private splits differ in difficulty and contamination | OpenAI moved from SWE-bench Verified to Pro, then flagged Pro too |
| What harness or scaffold? | Tools, retries and memory between steps can dominate the score | GPT-6.2 Astra on ARC-AGI-3: 56% vs 100% with an adapter ([ARC Prize](https://arcprize.org/blog/arc-prize-2026-results-analysis)) |
| Are the graders correct? | Grading bugs hide real ability or reward wrong answers | Opus 4.5 on CORE-Bench went from 42% to 95% after grading bugs and ambiguous specs were fixed ([Anthropic, Jan 2026](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)) |
| How many attempts and how much compute? | pass@k vs pass@1, reasoning effort and token budget all move scores | See [[#Best-of-k and All-of-k Metrics\|Best-of-k and All-of-k Metrics]]; [[Reasoning Models]] trade test-time compute for accuracy |
| What error bar? | Gaps smaller than about two standard errors are not evidence | See [[#Error Bars on a Benchmark Score\|Error Bars]] |
| Who ran it? | Independent runs (Epoch AI, METR, ARC Prize, Arena) use one harness for all models | Lab-run numbers use the lab's own setup |
| Were hacks counted? | Agents sometimes pass by gaming the checker | METR scores runs with detected reward hacks as zero ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)) |

## ***Trade-offs & Open Problems***
---
*Every evaluation design trades realism against cost and clean grading against coverage. The open problems are keeping tests uncontaminated, grading open-ended work reliably, and measuring behavior that changes under observation.*

| Approach | Gives you | Costs and risks | Status (Dec 2026) |
|---|---|---|---|
| Static public benchmark | Cheap, reproducible, comparable | Leaks, saturates, gets overfit | Still the bulk of reported numbers; many saturated |
| Private or unpublished set | Resists leakage | Needs trust in the owner; still saturates | FrontierMath, HLE private set, lab-internal suites |
| Live, refreshed benchmark | Fresh items after training cutoffs | Scores drift as items change; harder to compare over time | LiveBench and similar |
| Human preference arena | Hard to contaminate; real prompts | Rewards style; selective submission can tilt rankings | Arena, now a company with many arenas |
| LLM-as-judge | Scales to open-ended work | Biases; must be calibrated | Standard for rubric grading |
| Agentic, state-graded tasks | Close to real work | Expensive; flaky environments; tests can be wrong | Terminal-Bench, SWE-bench Pro, METR suites |
| Expert work products | Measures economically useful output | Slow and costly expert grading | GDPval |

**Open problems:**
- **Benchmarks are wrong more often than assumed:** 59% of SWE-bench Verified's unsolved problems and about 30% of SWE-bench Pro were flawed ([OpenAI](https://openai.com/index/separating-signal-from-noise-coding-evaluations)). Who audits benchmarks, and how often, has no standard answer.
- **RL makes training look like testing:** when models are trained on thousands of environments, separating a benchmark from training data is hard ([[RL Environments and Verifiers]]; [[RL for Reasoning]]).
- **Judgment-heavy work:** METR's hard-to-verify tasks lag and are, by its own account, harder to quantify; human time estimates for long tasks are increasingly guesses ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)).
- **Eval awareness:** no agreed way to measure or remove it; labs are asked to report results split by whether the model seemed aware ([LessWrong review](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem)).
- **Harness dependence:** the same model can score very differently under different scaffolds, so "model X scores Y" is often really "model X plus harness Z" ([[Tool Use and MCP]]; [[Context Engineering and Agent Memory]]).
- **What a change silently breaks:** [[Model Merging]], [[Quantization]], [[Distillation]] and [[Parameter-Efficient Fine-Tuning]] can keep headline scores while losing untested behaviors, so evaluation for them has to be broad.
- **Quality and speed together:** faster decoders such as [[Diffusion Language Models]] and [[Speculative Decoding]] need joint quality-and-latency reporting, which no standard benchmark does.

## ***Resources***
---
*The two OpenAI SWE-bench posts and METR's Nov 2026 update for where things stand; Anthropic's two eval posts for method; the benchmark papers for what each one measures.*

**Method**
- [A Statistical Approach to Model Evaluations](https://www.anthropic.com/research/statistical-approach-to-model-evals): Anthropic (Evan Miller), Nov 2024. Error bars, clustering, paired tests, power.
- [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents): Anthropic, Jan 2026. Graders, pass@k vs pass^k, reading transcripts.
- [When AI Benchmarks Plateau](https://arxiv.org/html/2602.16763v1): Akhtar et al. (EvalEval Coalition), Feb 2026. Saturation across 60 benchmarks.

**Benchmarks**
- [MMLU](https://arxiv.org/abs/2009.03300): Hendrycks et al., Sep 2020.
- [Evaluating Large Language Models Trained on Code (HumanEval)](https://arxiv.org/abs/2107.03374): Chen et al., Jul 2021.
- [BIG-bench](https://arxiv.org/abs/2206.04615): Srivastava et al., Jun 2022.
- [SWE-bench](https://arxiv.org/abs/2310.06770): Jimenez et al., Oct 2023.
- [GPQA](https://arxiv.org/abs/2311.12022): Rein et al., Nov 2023.
- [LiveBench](https://arxiv.org/abs/2406.19314): White et al., Jun 2024.
- [FrontierMath](https://arxiv.org/abs/2411.04872): Glazer et al., Nov 2024.
- [Humanity's Last Exam](https://arxiv.org/abs/2501.14249v7): Phan et al., Jan 2025.
- [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499): Kwa et al. (METR), Mar 2025.
- [GDPval](https://arxiv.org/abs/2510.04374): Patwardhan et al. (OpenAI), Oct 2025.
- [Terminal-Bench](https://arxiv.org/abs/2601.11868): Merrill et al., Jan 2026.
- [ARC-AGI-3](https://arxiv.org/html/2603.24621v1): ARC Prize Foundation, Mar 2026.

**Judges and arenas**
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685): Zheng et al., Jun 2023.
- [Chatbot Arena](https://arxiv.org/abs/2403.04132): Chiang et al., Mar 2024.
- [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076v1): Panickssery, Bowman, Feng, Apr 2024.
- [The Leaderboard Illusion](https://arxiv.org/abs/2504.20879): Singh et al., Apr 2025; and [Arena's response](https://arena.ai/blog/our-response), May 2025.
- [Are LLM Evaluators Really Narcissists?](https://arxiv.org/html/2601.22548v2): Roytburg et al., Feb 2026.

**Contamination and awareness**
- [A Careful Examination of LLM Performance on Grade School Arithmetic (GSM1k)](https://arxiv.org/abs/2405.00332): Zhang et al., May 2024.
- [BIG-Bench Canary Contamination in GPT-4](https://alignmentforum.org/posts/kSmHMoaLKGcGgyWzs/big-bench-canary-contamination-in-gpt-4): Alignment Forum, Oct 2024.
- [Large Language Models Often Know When They Are Being Evaluated](https://arxiv.org/abs/2505.23836): Needham et al., May 2025.
- [Eval Awareness Remains an Unsolved Problem](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem): LessWrong review of 2026 system cards (second-hand).

**Where it is now**
- [Why We No Longer Evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/): OpenAI, Feb 2026.
- [Separating Signal from Noise in Coding Evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations): OpenAI, Jul 2026.
- [Q4 2026 Capability Update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/): METR, Nov 2026.
- [The most misunderstood graph in AI just got a major update](https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/): MIT Technology Review, Nov 2026.
- [ARC Prize 2026 Results and Analysis](https://arcprize.org/blog/arc-prize-2026-results-analysis): ARC Prize, Dec 2026.
- [Epoch AI Benchmarking Hub](https://epoch.ai/benchmarks) and [ECI frontier trend](https://epoch.ai/data-insights/eci-frontier-trend): Epoch AI.
- [LMArena is now Arena](https://arena.ai/blog/lmarena-is-now-arena/): Arena, Jan 2026.

## ***Related Notes***
---
*What benchmarks measure, what training does to them, and which other notes rely on these numbers.*

- [[Scaling Laws]] — Predicts loss; benchmarks are how loss is turned into capability claims.
- [[Pretraining Data]] — Where contamination enters, and where decontamination filters run.
- [[Synthetic Data]] — Benchmark-style generated data blurs the line between training and testing.
- [[RL Environments and Verifiers]] — Training environments and benchmarks are built the same way, with the same grader bugs.
- [[RL for Reasoning]] — Verifiable rewards drive scores on math and code benchmarks.
- [[Reasoning Models]] — Test-time compute is a hidden variable in reported scores.
- [[Preference Optimization - RLHF and DPO]] — Bradley-Terry ratings, judges and arena-style preference.
- [[Tool Use and MCP]] — pass^k and tool-use benchmarks such as τ-bench and BFCL.
- [[Context Engineering and Agent Memory]] — Harness choices that move agentic scores.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Reading reasoning to catch gaming and eval awareness.
- [[Sparse Autoencoders and Interpretability]] — White-box checks for eval awareness.
- [[Model Merging]] — A change that can keep scores while losing untested behavior.
- [[Diffusion Language Models]] — Needs quality and speed evaluated together.
- [[Reward Hacking in Code Benchmarks]] — The compilers vault's account of gamed checkers.
- [[Computer-Use Agents]] — OSWorld, OSWorld 2.0 partial and binary scores, and GUI grounding benchmarks.
- [[GUI Grounding]] — ScreenSpot to ScreenSpot-Pro and the late-2026 diagnostic sets, a case study in benchmark saturation.
- [[Multimodal Models]] — Vision models that answer from language priors instead of the image.
- [[Video Understanding and Visual Token Compression]] — Video benchmarks where about 30% of questions are answerable without the video.
- [[Coding Agents]] — The agents behind SWE-bench, Terminal-Bench and time-horizon scores: harnesses, sandboxes and RL on real repos.
