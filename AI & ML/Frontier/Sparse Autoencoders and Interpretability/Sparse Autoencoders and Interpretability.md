---
tags:
  - ai-ml
  - frontier
  - interpretability
  - safety
status: draft
sources:
  - https://transformer-circuits.pub/2021/framework/index.html
  - https://transformer-circuits.pub/2022/toy_model/index.html
  - https://transformer-circuits.pub/2023/monosemantic-features/index.html
  - https://arxiv.org/abs/2309.08600
  - https://transformer-circuits.pub/2024/scaling-monosemanticity/
  - https://arxiv.org/abs/2406.04093
  - https://arxiv.org/abs/2406.11944
  - https://arxiv.org/abs/2407.14435
  - https://transformer-circuits.pub/2025/attribution-graphs/biology.html
  - https://deepmindsafetyresearch.medium.com/negative-results-for-sparse-autoencoders-on-downstream-tasks-and-deprioritising-sae-research-6cadcfc125b9
  - https://arxiv.org/abs/2506.23845
  - https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior
  - https://arxiv.org/abs/2602.14111
  - https://www.anthropic.com/research/natural-language-autoencoders
  - https://transformer-circuits.pub/2026/workspace/index.html
  - https://transformer-circuits.pub/2026/priorities-update/index.html
  - https://transformer-circuits.pub/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Features and the Linear Representation Idea|Features and the Linear Representation Idea]]
    - [[#Superposition|Superposition]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Sparse Autoencoder|The Sparse Autoencoder]]
    - [[#A Worked Example|A Worked Example]]
    - [[#Reading and Steering Features|Reading and Steering Features]]
    - [[#Transcoders and Attribution Graphs|Transcoders and Attribution Graphs]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#The Doubts|The Doubts]]
    - [[#What Labs Do in Late 2026|What Labs Do in Late 2026]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A sparse autoencoder (SAE) is a small network trained to rewrite a model's internal activations as a sparse sum of many "features", each of which ideally means one thing. SAEs were the main tool of mechanistic interpretability from 2023 to 2025; by late 2026 the leading labs use them as one tool among several, and lean more on methods that work on the model's own components or translate activations into text.*

- **The problem:** neurons are polysemantic, each firing for several unrelated things, because models pack more concepts than they have dimensions ("superposition") ([Elhage et al., Sep 2022](https://transformer-circuits.pub/2022/toy_model/index.html)).
- **The fix:** train an SAE with many more units than the activation has dimensions, forcing only a few to be active per token. The units it learns are far more interpretable than neurons ([Bricken et al., Oct 2023](https://transformer-circuits.pub/2023/monosemantic-features/index.html)).
- **The high point:** 34 million features in Claude 3 Sonnet, including a Golden Gate Bridge feature that, clamped high, made the model identify as the bridge ([Templeton et al., May 2024](https://transformer-circuits.pub/2024/scaling-monosemanticity/)); cross-layer transcoders and attribution graphs that traced multi-step reasoning and rhyme planning in Claude 3.5 Haiku ([Anthropic, Mar 2025](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)).
- **Where it is now (Dec 2026):** doubts piled up. DeepMind found SAE probes lost to plain linear probes on a safety task and deprioritized SAE research; a 2026 paper found random-baseline SAEs score about as well as trained ones on common metrics ([Korznikov et al.](https://arxiv.org/abs/2602.14111)). Anthropic's Dec 2026 update says its team now mostly studies native components instead of training SAEs and transcoders, and uses activation decoders like natural language autoencoders in production monitoring ([Anthropic, Dec 2026](https://transformer-circuits.pub/2026/priorities-update/index.html)). DeepMind still released SAEs and transcoders for every Gemma 3 layer ([Gemma Scope 2, Dec 2025](https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior)).

## ***The Problem***
---
*We can read every number inside a model, but the numbers do not line up with concepts. Interpretability needs a way to turn activations into units that each mean something.*

| What we want | What we get from raw neurons | Why it matters |
|---|---|---|
| One unit, one concept | A neuron fires for Korean text, legal citations and a punctuation pattern at once | Nothing can be read off a single neuron |
| A list of what the model is "thinking" on a token | Thousands of dense, small activations | No human can scan that |
| A causal story for an output | Every neuron touches every output a little | Hard to say why the model answered as it did |
| Safety checks from the inside | Concepts like "deception" or "this is a test" spread across many neurons | Can't monitor what can't be located |

The motivation is practical as much as scientific: behavior-only checks can be fooled, and a model's stated reasoning may not match its computation ([[Chain-of-Thought Faithfulness and Monitorability]]). Reading internals is the backstop.

## ***Foundations***
---
*Two ideas underpin SAEs: concepts are directions in activation space, and models store many more such directions than they have dimensions by tolerating a little overlap.*

### Features and the Linear Representation Idea

Treat the [[Residual Stream and Normalization|residual stream]] as a shared channel that every layer reads from and adds to ([Elhage et al., Dec 2021](https://transformer-circuits.pub/2021/framework/index.html)). The working hypothesis of mechanistic interpretability is that the stream carries **features**: properties of the input (this token is French, this is a bug, this is a question about a city) represented as **directions**. A token's activation vector is roughly a sum of the directions of the features present, each scaled by how strongly it is present.

### Superposition

If features were one per dimension, neurons would be interpretable. They are not, because models represent more features than they have dimensions. **Toy Models of Superposition** showed when this happens ([Elhage et al., Sep 2022](https://transformer-circuits.pub/2022/toy_model/index.html)):

- **Sparsity makes it pay.** If features are rarely active, two features sharing almost-orthogonal directions rarely interfere, and a nonlinearity filters the small noise. Dense features get only dedicated dimensions, like PCA.
- **Importance decides who gets a dimension.** Features that reduce loss most get their own direction; less important ones are squeezed into superposition.
- **The transitions are sharp.** Each feature is either dropped, put in superposition or given a dedicated dimension, with phase-change-like jumps between them, and the features arrange into regular geometric shapes.
- **Polysemantic neurons are a consequence.** When features are packed into a space with a privileged basis (neurons after a nonlinearity), each neuron ends up carrying parts of several features.

SAEs are the inverse operation: unpack the compressed representation back into a larger, sparse set of features.

## ***How We Got Here***
---
*From toy models in 2022 to tens of millions of features in a production model in 2024, then to whole replacement circuits in 2025, followed by a 2025 to 2026 reckoning over whether SAEs find the model's real features.*

```mermaid
timeline
    title SAEs and interpretability
    section Framing
        2021 : Residual stream framework
        2022 : Toy Models of Superposition
    section Dictionary learning
        2023 : Towards Monosemanticity (1-layer model) : SAEs on Pythia (Cunningham et al.)
        2024 : Scaling Monosemanticity (Claude 3 Sonnet, 34M) : OpenAI TopK SAEs on GPT-4 (16M) : Transcoders : JumpReLU and Gemma Scope
    section Circuits
        2025 : Attribution graphs on Claude 3.5 Haiku (Mar) : DeepMind deprioritizes SAEs : Gemma Scope 2 for Gemma 3 (Dec)
    section Reckoning
        2026 : Random-baseline sanity checks (Feb) : Natural language autoencoders (May) : Anthropic shifts to native components (Dec)
```

| Date | Work | What it added | Source |
|---|---|---|---|
| Sep 2022 | Toy Models of Superposition | Why neurons are polysemantic, and when | [Anthropic](https://transformer-circuits.pub/2022/toy_model/index.html) |
| Sep 2023 | SAEs on language models | Sparse dictionaries find more interpretable directions than neurons or PCA | [Cunningham et al.](https://arxiv.org/abs/2309.08600) |
| Oct 2023 | Towards Monosemanticity | SAEs from 512 to 131,072 features on a one-layer model's 512-neuron MLP; features "effectively invisible in the neuron basis" | [Bricken et al.](https://transformer-circuits.pub/2023/monosemantic-features/index.html) |
| May 2024 | Scaling Monosemanticity | 1M, 4M and 34M-feature SAEs on Claude 3 Sonnet's middle layer; safety-relevant features; steering | [Templeton et al.](https://transformer-circuits.pub/2024/scaling-monosemanticity/) |
| Jun 2024 | k-sparse (TopK) SAEs | 16 million latents on GPT-4 activations, clean scaling laws, few dead latents | [Gao et al.](https://arxiv.org/abs/2406.04093) |
| Jun 2024 | Transcoders | Replace an MLP with a wider sparse MLP, so circuits can be read through it | [Dunefsky, Chlenski, Nanda](https://arxiv.org/abs/2406.11944) |
| Jul 2024 | JumpReLU SAEs | Better reconstruction at the same sparsity on Gemma 2 9B; trains sparsity (L0) directly | [Rajamanoharan et al.](https://arxiv.org/abs/2407.14435) |
| Mar 2025 | Circuit tracing and "Biology of a LLM" | 30M-feature cross-layer transcoder on Claude 3.5 Haiku; attribution graphs | [Anthropic](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) |
| 2025 | Negative results on downstream tasks | SAE probes lost to linear probes out of distribution; DeepMind deprioritized SAE research | [DeepMind](https://deepmindsafetyresearch.medium.com/negative-results-for-sparse-autoencoders-on-downstream-tasks-and-deprioritising-sae-research-6cadcfc125b9) |
| Dec 2025 | Gemma Scope 2 | SAEs and transcoders on every layer of Gemma 3, 270M to 27B | [Google DeepMind](https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior) |
| Feb 2026 | Sanity checks | Random-baseline SAEs match trained ones on common metrics | [Korznikov et al.](https://arxiv.org/abs/2602.14111) |
| May 2026 | Natural language autoencoders | Activations explained as text, trained by reconstruction | [Anthropic](https://www.anthropic.com/research/natural-language-autoencoders) |
| Dec 2026 | Priorities update | Mostly native components, not SAEs; white-box monitoring in production | [Anthropic](https://transformer-circuits.pub/2026/priorities-update/index.html) |

## ***How It Works***
---
*An SAE encodes an activation into a wide, mostly-zero vector and decodes it back; the training trades reconstruction against sparsity. Each column of the decoder is one feature's direction.*

### The Sparse Autoencoder

Given an activation $x \in \mathbb{R}^d$ (say, the residual stream at one layer for one token), an SAE with $m \gg d$ features computes:

$$f(x) = \mathrm{ReLU}\big(W_{\text{enc}}\,x + b_{\text{enc}}\big), \qquad \hat{x} = W_{\text{dec}}\,f(x) + b_{\text{dec}}$$

$$\mathcal{L} = \underbrace{\lVert x - \hat{x} \rVert_2^2}_{\text{reconstruction}} \;+\; \lambda \underbrace{\sum_{i=1}^{m} f_i(x)\,\lVert W_{\text{dec},i} \rVert_2}_{\text{sparsity}}$$

**In plain words:** the encoder scores every one of $m$ candidate features; ReLU keeps only the positive ones. The decoder rebuilds the activation as a weighted sum of feature directions (the decoder columns). The loss says "rebuild the activation well, but use as few features as you can"; $\lambda$ sets the trade. This is the L2-plus-L1 recipe Anthropic used for Claude 3 Sonnet, where fewer than 300 features were active per token on average and the SAE explained at least 65% of activation variance ([Templeton et al.](https://transformer-circuits.pub/2024/scaling-monosemanticity/)). Variants change how sparsity is enforced: **TopK** keeps exactly the $k$ largest scores ([Gao et al.](https://arxiv.org/abs/2406.04093)); **JumpReLU** uses a learned threshold and penalizes the count of active features directly ([Rajamanoharan et al.](https://arxiv.org/abs/2407.14435)).

### A Worked Example

A toy residual stream with $d = 4$ dimensions and an SAE with $m = 8$ features (illustrative numbers):

| Token | Raw activation $x$ | Active features after encoding | Reading |
|---|---|---|---|
| "Paris" | `[0.9, 0.1, 0.7, 0.2]` | #2 = 1.3 (city), #5 = 0.8 (French) | Two features explain it |
| "bonjour" | `[0.2, 0.0, 0.8, 0.6]` | #5 = 1.1 (French), #7 = 0.5 (greeting) | Shares #5 with "Paris" |
| "def" | `[0.0, 0.9, 0.1, 0.0]` | #1 = 1.2 (Python code) | One feature |

No single dimension of $x$ means "French"; dimension 3 is large for both French tokens but also for other things. In the SAE's basis, feature #5 fires for both French tokens and nothing else here. Reconstruction: for "Paris", $\hat{x} = 1.3\,W_{\text{dec},2} + 0.8\,W_{\text{dec},5}$, which should land close to $x$. With 8 features squeezed into 4 dimensions, the feature directions cannot all be orthogonal; that overlap is the superposition the SAE is undoing.

### Reading and Steering Features

```mermaid
flowchart LR
    A[Collect activations<br/>from many tokens] --> B[Train SAE]
    B --> C[For each feature:<br/>top-activating examples]
    C --> D[Label it<br/>by hand or with an LLM]
    D --> E{Test causally}
    E --> F[Clamp feature up or down<br/>during generation]
    E --> G[Ablate it,<br/>watch the output change]
```

A feature's meaning is inferred from the text that activates it most, and then tested by intervening. In Claude 3 Sonnet, clamping the Golden Gate Bridge feature to 10x its maximum made the model start to identify as the bridge; clamping an unsafe-code feature to 5x led it to write a buffer overflow; a "secrecy" feature at 5x led it to plan to lie ([Templeton et al.](https://transformer-circuits.pub/2024/scaling-monosemanticity/)). The same paper is careful: "the present work does not show that any features are actually useful for safety", and the 34M SAE found features for only about 60% of London boroughs, so coverage is incomplete.

### Transcoders and Attribution Graphs

An SAE describes *what* is in an activation; it does not say how one layer's features produce the next. A **transcoder** instead replaces an MLP layer: it reads the layer's input and predicts its output through a wide sparse layer, so the MLP's computation becomes feature-to-feature connections ([Dunefsky, Chlenski, Nanda, Jun 2024](https://arxiv.org/abs/2406.11944)).

Anthropic's 2025 circuit tracing used a **cross-layer transcoder** with 30 million features standing in for all of Claude 3.5 Haiku's MLPs, kept the original attention patterns fixed, and added "error nodes" for what the replacement misses. For one prompt, an **attribution graph** shows which features caused which, pruned to the important paths, and hypotheses are checked by intervening on the original model ([Anthropic, Mar 2025](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)). Findings included:

- **Two-hop reasoning:** for "the capital of the state containing Dallas", an intermediate "Texas" representation feeds "Austin", alongside a shortcut path.
- **Planning:** the model picks candidate rhyme words before writing a poem's line; injecting a planned word made the line end with it in 70% of cases across 25 poems.
- **Shared multilingual features**, with language-specific parts at the edges.
- **Unfaithful self-explanation:** the model's account of how it added numbers did not match the mechanism found ([[Chain-of-Thought Faithfulness and Monitorability]]).
- **Hallucination:** a default "can't answer" path is suppressed by "known entity" features; misfires produce confident wrong answers.

The authors said the graphs gave "satisfying insight for about a quarter of the prompts we've tried."

## ***Where It Is Now***
---
*As of December 2026, SAEs are widely available and still used for exploration, but their status as the central method has faded. Labs favor methods that test hypotheses on the real model or translate activations into language.*

### The Doubts

| Finding | What it challenges | Source |
|---|---|---|
| On detecting harmful intent under new jailbreaks, dense linear probes were nearly perfect; k-sparse SAE probes were clearly worse out of distribution. DeepMind's team said it was deprioritizing fundamental SAE research and did not think SAEs would be "a game-changer" | SAEs as the route to practical safety tools | [DeepMind interpretability team, 2025](https://deepmindsafetyresearch.medium.com/negative-results-for-sparse-autoencoders-on-downstream-tasks-and-deprioritising-sae-research-6cadcfc125b9) |
| On synthetic data with known features, SAEs recovered about 9% of the true features while explaining about 71% of variance; SAEs with random directions or activations matched trained ones on interpretability (0.87 vs 0.90), sparse probing and causal editing | Whether SAEs find the model's real features or just compress well | [Korznikov et al., Feb 2026](https://arxiv.org/abs/2602.14111) |
| Transcoders can produce explanations that look clean but do not match the model's mechanism | Faithfulness of replacement-model circuits | [Anthropic, Jul 2025](https://transformer-circuits.pub/) |
| SAEs are weak for acting on *known* concepts but strong for *discovering unknown* ones | Reconciles the negative and positive results | [Peng et al., position paper](https://arxiv.org/abs/2506.23845) |

### What Labs Do in Late 2026

- **Anthropic** (Dec 2026 priorities update): the team moved from fully decomposing networks toward safety work with payoff in about 6 to 18 months. It now "mostly" studies native components (neurons, attention heads) instead of training SAEs and transcoders, because "working with native components lets us test hypotheses directly on the original model" and AI assistants reduce the value of the sparsest decomposition. Activation decoders (natural language autoencoders and Jacobian, template and oracle lenses) now underpin white-box monitoring in production training runs and internal deployments, but "are not yet reliable enough to serve as a primary line of defense" ([Anthropic](https://transformer-circuits.pub/2026/priorities-update/index.html)).
- **Natural language autoencoders** (May 2026): one model copy turns an activation into text, another rebuilds the activation from that text alone, both trained by RL on reconstruction. In pre-deployment audits they surfaced unspoken evaluation awareness (16% of transcripts in one destructive-coding test, 26% of SWE-bench Verified problems, under 1% of opted-in real usage). In an auditing game, auditors with them found a hidden motive 12% to 15% of the time versus under 3% without. They can invent details and are too costly to run on every token ([Anthropic](https://www.anthropic.com/research/natural-language-autoencoders)).
- **Global workspace** (Jul 2026): using a Jacobian lens rather than SAEs as the main method, Anthropic argued that Claude keeps a small set of representations it can report and reason with, concentrated in middle layers, above much larger automatic processing ([Anthropic](https://transformer-circuits.pub/2026/workspace/index.html)).
- **Google DeepMind** released Gemma Scope 2 (Dec 2025): SAEs and transcoders on every layer of all Gemma 3 sizes, plus skip-transcoders, cross-layer transcoders and Matryoshka SAEs, about 110 petabytes stored and over a trillion parameters trained, aimed at jailbreaks, refusals and chain-of-thought faithfulness ([Google DeepMind](https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior)).
- **The wider field** keeps applying SAEs well beyond LLMs, including [vision-language-action models](https://arxiv.org/abs/2603.19183) and [single-cell biology models](https://iclr.cc/virtual/2026/10013722), which fits the "use them to discover unknowns" view.

## ***Trade-offs & Open Problems***
---
*SAEs buy readability at the price of an imperfect stand-in model. The open question is whether the features they find are the model's own.*

| Method | Gives you | Costs and risks | Status (Dec 2026) |
|---|---|---|---|
| SAE on one layer | A readable list of features per token | Reconstruction error; dead features (about 65% in the 34M SAE); features split or merge with dictionary size | Widely released, used for exploration |
| Transcoder / cross-layer transcoder | Feature-to-feature circuits | Replacement may compute differently from the model | Used for attribution graphs; faithfulness questioned |
| Linear probe | A detector for one known concept | Needs labeled data; finds only what you look for | Often beats SAEs on known-concept tasks |
| Native components (neurons, heads) | Hypotheses tested on the real model | Polysemantic, harder to read | Anthropic's main focus |
| Natural language autoencoders | A text explanation per activation | Can invent details; costly per token | Used in audits and monitoring |

**Open problems:**
- **Ground truth:** no one can yet check that SAE features are the model's real units rather than a convenient basis ([Korznikov et al.](https://arxiv.org/abs/2602.14111)).
- **Coverage:** rare concepts get no feature unless the dictionary is huge; the 34M SAE still missed many London boroughs ([Templeton et al.](https://transformer-circuits.pub/2024/scaling-monosemanticity/)).
- **Cost:** SAEs for every layer of a frontier model are huge (Gemma Scope 2 stored about 110 PB for models up to 27B).
- **Attention:** most tools explain MLPs; attention is handled by freezing patterns or by newer feature-interaction methods.
- **From reading to guarantees:** monitoring with internals is promising but, by the labs' own account, not yet a primary safety defense; how it holds up if models learn to hide their reasoning is open ([[Chain-of-Thought Faithfulness and Monitorability]]).
- **What training changes:** interpretability of what [[Preference Optimization - RLHF and DPO|preference tuning]] or [[Model Merging|merging]] changes inside a model is still thin.

## ***Resources***
---
*The transformer-circuits papers for the ideas and best figures, the DeepMind and Korznikov papers for the critique, and the Dec 2026 priorities update for where the field is heading.*

**Foundations**
- [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html): Elhage et al., Dec 2021.
- [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html): Elhage et al., Sep 2022.

**Sparse autoencoders and transcoders**
- [Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://arxiv.org/abs/2309.08600): Cunningham et al., Sep 2023.
- [Towards Monosemanticity](https://transformer-circuits.pub/2023/monosemantic-features/index.html): Bricken et al., Oct 2023.
- [Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/): Templeton et al., May 2024.
- [Scaling and Evaluating Sparse Autoencoders](https://arxiv.org/abs/2406.04093): Gao et al., Jun 2024.
- [Transcoders Find Interpretable LLM Feature Circuits](https://arxiv.org/abs/2406.11944): Dunefsky, Chlenski, Nanda, Jun 2024.
- [JumpReLU Sparse Autoencoders](https://arxiv.org/abs/2407.14435): Rajamanoharan et al., Jul 2024.
- [Gemma Scope 2](https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior): Google DeepMind, Dec 2025.

**Circuits**
- [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html): Anthropic, Mar 2025.

**Critique and what came next**
- [Negative Results for SAEs on Downstream Tasks](https://deepmindsafetyresearch.medium.com/negative-results-for-sparse-autoencoders-on-downstream-tasks-and-deprioritising-sae-research-6cadcfc125b9): Google DeepMind interpretability team, 2025.
- [Position: Use Sparse Autoencoders to Discover Unknowns](https://arxiv.org/abs/2506.23845): Peng et al., Jun 2025.
- [Sanity Checks for Sparse Autoencoders](https://arxiv.org/abs/2602.14111): Korznikov et al., Feb 2026.
- [Natural Language Autoencoders](https://www.anthropic.com/research/natural-language-autoencoders): Anthropic, May 2026.
- [Verbalizable Representations Form a Global Workspace](https://transformer-circuits.pub/2026/workspace/index.html): Anthropic, Jul 2026.
- [Interpretability Team Priorities Update](https://transformer-circuits.pub/2026/priorities-update/index.html): Anthropic, Dec 2026.
- [Transformer Circuits Thread](https://transformer-circuits.pub/): index of Anthropic's interpretability work.

## ***Related Notes***
---
*Where the activations come from, and what interpretability is used to check.*

- [[Residual Stream and Normalization]] — The stream SAEs read, and the "communication channel" framing behind features.
- [[Transformer]] — The architecture whose MLPs transcoders replace.
- [[Attention]] — The part circuit tools still handle least well.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Reading internals as a check on what a model says it is thinking.
- [[Reasoning Models]] — Models whose hidden reasoning monitoring tries to see.
- [[Preference Optimization - RLHF and DPO]] — Refusal features are assembled during fine-tuning from pretraining concepts.
- [[Model Merging]] — What a merge keeps or drops inside, still mostly unstudied.
- [[Distillation]] — Another pair of related models whose internals could be compared.
- [[LLM Evaluation and Benchmarks]] — Eval awareness, which activation decoders help detect.
- [[Prompt Injection and Agent Security]] — Linear probes on activations used to detect when an injection hijacks an agent's task.
