---
tags:
  - ai-ml
  - frontier
  - world-models
  - robotics
  - model-based-rl
  - video-generation
status: draft
sources:
  - https://arxiv.org/abs/1803.10122
  - https://worldmodels.github.io/
  - https://arxiv.org/abs/1811.04551
  - https://arxiv.org/abs/1911.08265
  - https://arxiv.org/abs/2010.02193
  - https://arxiv.org/abs/2301.04104
  - https://www.nature.com/articles/s41586-025-08744-2
  - https://arxiv.org/abs/2509.24527
  - https://arxiv.org/abs/2209.00588
  - https://arxiv.org/abs/2405.12399
  - https://arxiv.org/abs/2408.14837
  - https://oasis-model.github.io
  - https://arxiv.org/abs/2402.15391
  - https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/
  - https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/
  - https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/
  - https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/
  - https://techcrunch.com/2026/10/27/googles-genie-4-world-model-adds-audio-more-realistic-worlds-and-real-time-steering/
  - https://techstrong.ai/articles/google-deepmind-opens-genie-4-world-model-research-preview/
  - https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation
  - https://arxiv.org/abs/2301.08243
  - https://arxiv.org/abs/2404.08471
  - https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/
  - https://arxiv.org/abs/2506.09985
  - https://arxiv.org/abs/2603.14482
  - https://arxiv.org/abs/2610.10515
  - https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/
  - https://openai.com/index/video-generation-models-as-world-simulators/
  - https://arxiv.org/abs/2509.20328
  - https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-world-foundation-model-platform-to-accelerate-physical-ai-development
  - https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai
  - https://huggingface.co/blog/nvidia/cosmos-3-for-physical-ai
  - https://worldlabs.ai/blog/marble-world-model
  - https://www.worldlabs.ai/blog/funding-2026
  - https://worldlabs.ai/atlas
  - https://1x.tech/discover/redwood-ai-world-model
  - https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/
  - https://arxiv.org/abs/2607.02642
  - https://arxiv.org/abs/2501.09038
  - https://arxiv.org/abs/2606.18943
  - https://github.com/google-deepmind/physics-IQ-benchmark
  - https://arxiv.org/abs/2504.00983
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Counts as a World Model|What Counts as a World Model]]
    - [[#State, Action, Next State|State, Action, Next State]]
    - [[#Predict Pixels or Predict Embeddings|Predict Pixels or Predict Embeddings]]
    - [[#Three Ways to Use a World Model|Three Ways to Use a World Model]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Recurrent State-Space Model and Its Objective|The Recurrent State-Space Model and Its Objective]]
    - [[#Learning Inside the Dream|Learning Inside the Dream]]
    - [[#Planning in Latent Space - JEPA and the Cross-Entropy Method|Planning in Latent Space - JEPA and the Cross-Entropy Method]]
    - [[#Interactive Video World Models|Interactive Video World Models]]
    - [[#Why Rollouts Drift|Why Rollouts Drift]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#The Main Systems, Dated|The Main Systems, Dated]]
    - [[#Robotics and Driving|Robotics and Driving]]
    - [[#Measuring Physical Consistency|Measuring Physical Consistency]]
    - [[#Money and Companies|Money and Companies]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A world model is a learned simulator: given what the world looks like now and an action, it predicts what happens next. It matters because an agent that can imagine consequences can plan, practice and be tested without touching the real world, which is the bottleneck for robots, cars and game agents.*

- **What it is:** a network that learns $p(s_{t+1} \mid s_t, a_t)$, the next state given the current state and an action, from recorded experience or video. The state can be pixels, a compact latent vector, or an embedding from a frozen encoder.
- **Two families grew up separately.** *Model-based RL* (Ha and Schmidhuber 2018, PlaNet, Dreamer, MuZero) trains small models to help an agent learn faster. *Generative world simulators* (Genie, GameNGen, Sora, Cosmos) scale video generation until the output is interactive. By 2025 the two merged: Dreamer 4 trains an agent entirely inside a large video world model and gets Minecraft diamonds "purely from offline data" ([Hafner et al., Sep 2025](https://arxiv.org/abs/2509.24527)).
- **The live debate is what to predict.** Pixel models (Genie, Cosmos, Veo) are watchable and general but spend capacity on detail that does not matter for control. Latent models in LeCun's JEPA line predict embeddings instead; V-JEPA 2-AC plans a robot action in about 16 seconds versus about 4 minutes for a Cosmos pixel model on the same GPU ([Assran et al., Jun 2025](https://arxiv.org/abs/2506.09985)).
- **Where it is now (Dec 2026):** Google DeepMind's Genie 4 (Oct 27, 2026) adds native audio and live text steering to real-time worlds ([DeepMind](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)); NVIDIA's Cosmos 3 (May 31, 2026) is an open "omnimodel" for physical AI ([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai)); Meta's RoboJEPA (Oct 2026) shows latent world models for robots follow a scaling law up to 8B parameters ([Zholus et al.](https://arxiv.org/abs/2610.10515)); AMI Labs and World Labs each raised about $1B in early 2026.
- **The open problem is physics, not looks.** On Physics-IQ, "visual realism does not imply physical understanding" ([Motamed et al., Jan 2025](https://arxiv.org/abs/2501.09038)), and consistency still drifts after a minute or two of interaction.

## ***The Problem***
---
*Learning by trial and error in the real world is slow, expensive and sometimes dangerous. A good simulator removes that cost, but hand-built simulators cover only what engineers thought to model, so the field tries to learn the simulator from data instead.*

An RL agent playing Atari can take millions of actions. A robot arm can take a few thousand a day, a self-driving car cannot crash to learn what a crash is, and a humanoid cannot be reset after it falls. Hand-written physics engines help, but every new object, surface, weather condition or human behavior has to be modeled by hand, and the gap between the simulator and reality ("sim-to-real") breaks policies when they are deployed.

| Pressure | Why it bites | What a learned world model offers |
|---|---|---|
| **Sample cost** | Real interaction is slow and costly; model-free RL needs huge numbers of trials | Train on imagined rollouts; PlaNet needed "substantially fewer episodes" than strong model-free agents ([Hafner et al., 2018](https://arxiv.org/abs/1811.04551)) |
| **Safety and rarity** | The events that matter most (near-misses, failures) are rare and unsafe to stage | Generate them on demand; Wayve uses GAIA-3 to create "safety-critical scenarios" for driving tests ([Automotive World, Dec 2025](https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/)) |
| **Evaluation** | Testing a new robot policy on hardware takes days per checkpoint | Score policies in the model first; 1X uses its world model to compare checkpoints on identical start states ([1X, Jun 2025](https://1x.tech/discover/redwood-ai-world-model)) |
| **Planning** | Choosing good actions needs a way to ask "what if" | Search over imagined futures, as MuZero does for games ([Schrittwieser et al., 2019](https://arxiv.org/abs/1911.08265)) |
| **Coverage of hand-built sims** | Engineers cannot script every object and behavior | Learn dynamics from the huge supply of video; Genie learns controllable worlds from unlabeled internet video ([Bruce et al., Feb 2024](https://arxiv.org/abs/2402.15391)) |

The catch: a learned simulator is only as good as its predictions, and small errors compound over long rollouts. An agent trained inside a flawed model learns to exploit the flaws.

## ***Foundations***
---
*Four ideas carry the field: what "world model" means, the state-action-next-state loop, whether to predict pixels or embeddings, and what the model is for.*

### What Counts as a World Model

The term is used loosely. Three meanings, from narrow to broad:

| Meaning | What it predicts | Examples |
|---|---|---|
| **Dynamics model for an agent** | Next latent state, reward, sometimes value, given an action | Ha and Schmidhuber, PlaNet, Dreamer, MuZero |
| **Action-conditioned video model** | Next frames given past frames and a control (keys, joystick, robot command, driving trajectory) | GameNGen, Oasis, Genie 2/3/4, GAIA, Cosmos, 1X world model |
| **General video model as implicit simulator** | Future frames given text or an image, no explicit action input | Sora, Veo; OpenAI argued scaling these is "a promising path towards building general purpose simulators of the physical world" ([OpenAI, Feb 2024](https://openai.com/index/video-generation-models-as-world-simulators/)) |

The defining test in this note: **can you condition on an action and get the consequence?** A text-to-video model that cannot be steered step by step is a generator, not yet a simulator. That is why Sora is in the lineage but Genie and Cosmos are the clearer examples. For how video generation itself works, see [[Image and Video Generation]].

### State, Action, Next State

Every world model approximates one function:

$$
s_{t+1} \sim p_\theta(s_{t+1} \mid s_{\le t},\, a_t)
$$

where $s_t$ is the state at step $t$ (a frame, a latent vector or an embedding), $a_t$ is the action, and $\theta$ are learned weights. Most models also predict reward $r_t$ when used for RL, and some (MuZero) predict only what planning needs: reward, value and policy, never the observation ([Schrittwieser et al.](https://arxiv.org/abs/1911.08265)).

Three things make this hard in practice:

- **Partial observability.** One frame does not show velocity, hidden objects or what is behind the camera. The model needs memory: a recurrent state (Dreamer), a context window of past frames ([[Transformer]] world models such as IRIS, Genie) or an explicit 3D representation (World Labs).
- **Stochasticity.** The same action can lead to different outcomes (a die roll, a pedestrian's choice). Deterministic models average the possibilities into blur; stochastic latents, discrete tokens or diffusion sampling let the model pick one plausible future.
- **Where actions come from.** Robot logs and game recordings have action labels; internet video does not. Genie's answer was a *latent action model* that infers a small discrete set of actions (eight in the paper) between frames without labels ([Bruce et al.](https://arxiv.org/abs/2402.15391)). Dreamer 4 learns action conditioning "from only a small amount of labeled data" and the rest from unlabeled video ([Hafner et al., 2025](https://arxiv.org/abs/2509.24527)).

### Predict Pixels or Predict Embeddings

This is the field's main fault line.

| | Pixel (generative) prediction | Latent (embedding) prediction |
|---|---|---|
| **Target** | The next frames themselves | The next frame's representation from an encoder |
| **Examples** | GameNGen, DIAMOND, Genie, Cosmos, Veo, GAIA | Dreamer's latent imagination, MuZero, I-JEPA, V-JEPA, V-JEPA 2-AC, RoboJEPA |
| **Strength** | Human-inspectable; general; doubles as content generation; can train other models' vision | Ignores unpredictable detail (leaf texture, noise); cheap rollouts; fast planning |
| **Weakness** | Spends capacity on detail irrelevant to control; slow to sample; drifts visually | Output is not watchable; risk of *collapse* (encoder maps everything to the same vector) must be prevented |
| **Argument for** | "Visual details matter": DIAMOND's diffusion model beat discrete-latent models on Atari ([Alonso et al., 2024](https://arxiv.org/abs/2405.12399)) | LeCun's JEPA case: predict in abstract space so the model learns what is predictable; V-JEPA 2-AC plans about 15 times faster than Cosmos ([Assran et al.](https://arxiv.org/abs/2506.09985)) |

The JEPA idea (*joint-embedding predictive architecture*): encode the context with one encoder, encode the target with a slowly updated copy of it, and train a *predictor* to map the context embedding to the target embedding. There is no decoder back to pixels. I-JEPA did this for masked image regions ([Assran et al., Jan 2023](https://arxiv.org/abs/2301.08243)), V-JEPA for masked regions of video ([Bardes et al., Feb 2024](https://arxiv.org/abs/2404.08471)), and V-JEPA 2-AC adds actions so the predictor becomes a world model for a robot ([Assran et al., Jun 2025](https://arxiv.org/abs/2506.09985)). The encoders are close relatives of the self-supervised encoders in [[Vision Encoders and Contrastive Pretraining]].

### Three Ways to Use a World Model

1. **Learn a policy in imagination.** Roll the model forward with the current policy, compute returns from predicted rewards, and update the policy on those imagined trajectories (Ha and Schmidhuber's "dream", Dreamer).
2. **Plan at decision time.** At each step, search over candidate action sequences inside the model and execute the best first action (PlaNet's planner, MuZero's tree search, V-JEPA 2-AC's cross-entropy method). This is *model predictive control* (MPC).
3. **Simulate for others.** Use the model as an environment: to evaluate a policy (1X, GigaWorld-1, Waymo), to generate synthetic training data ([[Synthetic Data]]), or to give other agents a place to train (Genie 3 worlds for DeepMind's SIMA agent; see [[RL Environments and Verifiers]]).

## ***How We Got Here***
---
*Small learned models first helped RL agents learn from fewer samples; then scaling video generation made models interactive; and from 2025 the two lines met in large, action-conditioned world models used for robots, cars and agents.*

```mermaid
timeline
  title World models
  section Model-based RL
    2018 : Ha and Schmidhuber World Models, an agent trained inside its own dream
         : PlaNet, planning in a learned latent space from pixels
    2019 : MuZero, a learned model for tree search without the game rules
    2020 : DreamerV2, human-level Atari from a discrete world model
  section Sequence models and diffusion
    2022 : IRIS, a Transformer world model on Atari 100k
    2023 : DreamerV3, one configuration across 150 tasks, Minecraft diamonds
         : I-JEPA, predicting embeddings not pixels
  section Video becomes interactive
    2024 : Genie, controllable worlds from unlabeled video
         : Sora report, video models as world simulators
         : DIAMOND and GameNGen, diffusion game engines
         : Oasis real-time Minecraft-style world, Genie 2
  section Physical AI
    2025 : Cosmos world foundation models
         : DreamerV3 in Nature, V-JEPA 2 robot planning
         : Genie 3 real-time worlds, Dreamer 4 offline diamonds
    2026 : Project Genie, Waymo World Model, AMI Labs
         : Cosmos 3, RoboJEPA scaling law
         : Genie 4 with audio, World Labs Atlas
```

| When | Step | Why it mattered |
|---|---|---|
| Mar 2018 | **World Models** ([Ha and Schmidhuber](https://arxiv.org/abs/1803.10122)) | Split the agent into a vision model (compress frames), a memory model (predict the next compressed state) and a tiny controller. Showed a policy can be trained "entirely inside of its own hallucinated dream" and transferred back. Named the field. |
| Nov 2018 | **PlaNet** ([Hafner et al.](https://arxiv.org/abs/1811.04551)) | Introduced the deterministic-plus-stochastic latent dynamics model later called the RSSM, and planned in latent space from pixels, with far fewer episodes than model-free agents. |
| Nov 2019 | **MuZero** ([Schrittwieser et al.](https://arxiv.org/abs/1911.08265)) | Showed a model need not reconstruct observations at all: predicting reward, policy and value was enough to match AlphaZero at Go, chess and shogi without being given the rules, and set a new Atari state of the art. |
| Oct 2020 | **DreamerV2** ([Hafner et al.](https://arxiv.org/abs/2010.02193)) | Discrete latents; first agent to reach human level on 55 Atari games by learning inside a separately trained world model, on one GPU. |
| Sep 2022 | **IRIS** ([Micheli et al.](https://arxiv.org/abs/2209.00588)) | Swapped the recurrent model for a discrete autoencoder plus autoregressive [[Transformer]]; mean human-normalized score 1.046 on Atari 100k with about 2 hours of gameplay. The language-model recipe arrived in world models. |
| Jan 2023 | **DreamerV3** ([Hafner et al.](https://arxiv.org/abs/2301.04104)) | One fixed configuration beat specialized methods on over 150 tasks and was the first to collect Minecraft diamonds from scratch without human data. Published in *Nature* in 2025 ([Nature](https://www.nature.com/articles/s41586-025-08744-2)). |
| Jan 2023 | **I-JEPA** ([Assran et al.](https://arxiv.org/abs/2301.08243)) | Meta FAIR's first JEPA: predict embeddings of hidden image regions. The base of LeCun's latent-prediction program. |
| Feb 2024 | **Genie** ([Bruce et al.](https://arxiv.org/abs/2402.15391)); **V-JEPA** ([Bardes et al.](https://arxiv.org/abs/2404.08471)); **Sora report** ([OpenAI](https://openai.com/index/video-generation-models-as-world-simulators/)) | In one month: a playable world model learned from unlabeled internet video, JEPA extended to video, and OpenAI's claim that scaled video models show 3D consistency and object permanence while still failing at "glass shattering." |
| May to Oct 2024 | **DIAMOND** ([Alonso et al.](https://arxiv.org/abs/2405.12399)), **GameNGen** ([Valevski et al.](https://arxiv.org/abs/2408.14837)), **Oasis** ([Decart and Etched](https://oasis-model.github.io)) | Diffusion world models: DIAMOND trains agents inside one (Atari 100k HNS 1.46) and also runs Counter-Strike as a neural game engine; GameNGen runs DOOM at 20 fps on one TPU; Oasis serves a Minecraft-style world at 20 fps in a public demo. Pixels became playable. |
| Dec 2024 | **Genie 2** ([DeepMind](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/)) | 3D worlds from a single image prompt, used to generate environments for agents. |
| Jan 2025 | **Cosmos** ([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-world-foundation-model-platform-to-accelerate-physical-ai-development)) | Open "world foundation models" aimed at robots and cars: the first large open pixel world models positioned as infrastructure, not demos. |
| Jun 2025 | **V-JEPA 2 and V-JEPA 2-AC** ([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/), [Assran et al.](https://arxiv.org/abs/2506.09985)) | 1.2B-parameter encoder pretrained on over 1 million hours of video, plus an action-conditioned predictor trained on 62 hours of robot video; zero-shot pick-and-place on new robots in new labs. Latent prediction reached real hardware. |
| Aug 2025 | **Genie 3** ([DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)) | Real-time 720p at 24 fps, consistent for "a few minutes," with text-promptable world events. Generative world models became fast enough to act in. |
| Sep 2025 | **Dreamer 4** ([Hafner et al.](https://arxiv.org/abs/2509.24527)) | A large video world model running in real time on one GPU; the agent obtains Minecraft diamonds from offline data alone, over 20,000 actions from pixels. The two lineages joined. |
| Jan to Mar 2026 | **Project Genie, Waymo World Model, AMI Labs** | Genie 3 reaches US Google AI Ultra subscribers ([Google, Jan 29, 2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/)) and becomes the base of Waymo's driving simulator ([Waymo, Feb 6, 2026](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)); LeCun leaves Meta and raises $1.03B for JEPA-style models ([TechCrunch](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)). |
| May to Oct 2026 | **Cosmos 3, RoboJEPA, Genie 4** | Open omni-model world models; a scaling law for robot latent world models; real-time worlds with audio and live steering (see [[#Where It Is Now|Where It Is Now]]). |

The reason behind each step: model-based RL wanted sample efficiency and kept improving the model only as much as the agent needed; video generation wanted realism and discovered that realism plus action conditioning is a simulator. Robots and cars needed both, which is why the money moved there in 2025 and 2026.

## ***How It Works***
---
*A world model is trained to predict, then used to imagine. The objective decides what the model keeps; the planner or learner decides how its errors hurt you.*

### The Recurrent State-Space Model and Its Objective

The workhorse of model-based RL since PlaNet is the *recurrent state-space model* (RSSM): a deterministic recurrent state $h_t$ carries memory, and a stochastic latent $z_t$ captures what is uncertain. Two distributions over $z_t$ are learned:

- a **prior** $p(z_t \mid h_t)$, with $h_t = f(h_{t-1}, z_{t-1}, a_{t-1})$: the model's guess *before* seeing the new frame. This is the world model used for imagination.
- a **posterior** $q(z_t \mid h_t, o_t)$: the guess *after* seeing observation $o_t$. Used only during training.

Training maximizes a variational lower bound on how well the model explains the data. In simplified form (Dreamer family, per step, summed over a sequence), the loss is:

$$
\mathcal{L}(\theta) = \mathbb{E}_{q}\Big[\sum_{t} \underbrace{-\ln p_\theta(o_t \mid h_t, z_t)}_{\text{reconstruct the frame}} \;\underbrace{-\ln p_\theta(r_t \mid h_t, z_t)}_{\text{predict the reward}} \;+\; \beta\,\underbrace{\mathrm{KL}\big(q_\theta(z_t \mid h_t, o_t)\,\big\|\,p_\theta(z_t \mid h_t)\big)}_{\text{make the prior match what was seen}}\Big]
$$

**In plain words:** encode each real frame into a latent, check that the latent can redraw the frame and predict the reward, and pull the model's *blind* prediction of that latent (the prior) toward the *informed* one (the posterior). After training, the prior alone can roll the world forward without any frames. The weight $\beta$ trades accurate prediction against a compact latent; DreamerV2 and V3 split this KL term in two so the prior moves toward the posterior faster than the reverse ("KL balancing") ([Hafner et al., 2020](https://arxiv.org/abs/2010.02193), [2023](https://arxiv.org/abs/2301.04104)).

**Small example (illustrative numbers):** use a one-dimensional Gaussian latent. After seeing a frame, the posterior is $q = \mathcal{N}(0.5,\, 0.5^2)$; the prior had predicted $p = \mathcal{N}(0,\, 1)$. The KL divergence between two Gaussians is $\ln\frac{\sigma_p}{\sigma_q} + \frac{\sigma_q^2 + (\mu_q - \mu_p)^2}{2\sigma_p^2} - \frac12 = \ln 2 + \frac{0.25 + 0.25}{2} - 0.5 \approx 0.693 + 0.25 - 0.5 = 0.44$ nats. If the frame reconstruction costs 3.10 nats and the reward prediction 0.20 nats, then with $\beta = 1$ this step's loss is $3.10 + 0.20 + 0.44 = 3.74$. Gradient descent can lower it by drawing better (smaller first term) or by making the prior anticipate the frame (smaller KL), and only the second makes imagined rollouts better.

### Learning Inside the Dream

Once the model is trained, the agent never needs the real environment to improve its policy:

```mermaid
flowchart LR
    R[Real environment] -->|"collect episodes"| B[(Replay buffer)]
    B -->|"train on real sequences"| W[World model]
    W -->|"imagine rollouts, e.g. 15 steps"| I[Imagined trajectories]
    I -->|"predicted rewards and values"| AC[Actor and critic]
    AC -->|"better policy"| R
```

Dreamer starts imagined rollouts from latent states of real episodes, runs the actor for a short horizon inside the prior, and trains the critic to predict returns and the actor to maximize them, backpropagating through the learned dynamics where possible ([Hafner et al.](https://arxiv.org/abs/2010.02193)). DreamerV3's contribution was making this robust across domains with one configuration, using normalization, balancing and value transformations ([Hafner et al., 2023](https://arxiv.org/abs/2301.04104)). Dreamer 4 removes the top arrow: with a large enough video world model trained on recorded play, the whole loop runs offline ([Hafner et al., 2025](https://arxiv.org/abs/2509.24527)). That is the same economics as [[RL for Reasoning]], where a cheap simulated environment lets RL scale, except that the environment itself is learned.

### Planning in Latent Space - JEPA and the Cross-Entropy Method

V-JEPA 2-AC keeps the V-JEPA 2 video encoder frozen and trains a roughly 300M-parameter block-causal transformer predictor $P_\phi$ on about 62 hours of DROID robot video ([Assran et al.](https://arxiv.org/abs/2506.09985)). Its loss is a plain L1 distance in embedding space, applied both one step at a time (teacher forcing) and over a short autoregressive rollout:

$$
\mathcal{L}(\phi) = \frac{1}{T}\sum_{k=1}^{T}\big\lVert \hat z_{k+1} - z_{k+1} \big\rVert_1 \;+\; \big\lVert P_\phi(a_{1:T}, s_1, z_1) - z_{T+1} \big\rVert_1
$$

where $z_k$ is the frozen encoder's embedding of frame $k$, $\hat z_{k+1}$ the predictor's guess from true past embeddings, $s_1$ the robot's end-effector state and $a_{1:T}$ the actions. The paper uses $T = 15$ for the first term and $T = 2$ for the rollout term.

To act, the robot is shown a **goal image**, encoded as $z_g$, and solves a model predictive control problem: find the action sequence whose imagined end state is closest to the goal,

$$
a^{*}_{1:H} = \arg\min_{a_{1:H}} \big\lVert P_\phi(a_{1:H};\, s_k, z_k) - z_g \big\rVert_1
$$

then execute only $a^{*}_1$, observe, and plan again. The search uses the **cross-entropy method** (CEM): sample many action sequences from a Gaussian, score each with the model, refit the Gaussian to the best few ("elites"), repeat, and return the mean ([Assran et al.](https://arxiv.org/abs/2506.09985)).

**In plain words:** the model never draws a picture. It asks, in its own embedding space, "if I move like this, will what I see look like the goal?" and keeps refining its guess about how to move.

**Small example (illustrative numbers):** a one-dimensional latent, current $z = 0$, goal $z_g = 1.0$, and a learned model that happens to behave like $\hat z = z + 0.5a$. CEM draws four one-step actions from $\mathcal{N}(0, 1)$: $\{-1.0, 0.5, 1.0, 2.0\}$. Predicted states: $\{-0.5, 0.25, 0.5, 1.0\}$. Energies $\lvert \hat z - 1 \rvert$: $\{1.5, 0.75, 0.5, 0\}$. Keep the two best elites, $\{2.0, 1.0\}$; the new mean is $1.5$ and the spread shrinks. After a few rounds the mean settles near $a = 2$, which lands exactly on the goal. The real system does this with 800 sampled sequences, 10 refinement iterations and 7-dimensional arm actions, each clipped to a small ball around the current pose, in about 16 seconds per action on one RTX 4090. The same planner wrapped around a Cosmos pixel model took about 4 minutes per action with 80 samples, because every candidate has to be rendered as video ([Assran et al.](https://arxiv.org/abs/2506.09985)).

### Interactive Video World Models

The generative line conditions a video model on actions and runs it frame by frame:

| Design choice | Options | Examples |
|---|---|---|
| **Tokenizer** | Discrete video tokens; continuous latent (VAE) | Genie and IRIS use discrete tokens; DIAMOND, GameNGen and Cosmos-style models diffuse in continuous latents |
| **Generator** | Autoregressive token prediction; diffusion per frame conditioned on past frames; diffusion forcing / shortcut forcing for fast few-step sampling | Genie 1 (autoregressive, MaskGIT-style); GameNGen and DIAMOND (diffusion per frame); Dreamer 4 ("shortcut forcing" to run in real time on one GPU) |
| **Action input** | Real labels (keyboard, joystick, robot commands); inferred latent actions; text events | GameNGen (DOOM keys from RL agent play); Genie (latent action model); Genie 3 and 4 (keyboard plus text prompts that change the world mid-run) |
| **Memory** | Context window of recent frames; recurrent state; explicit 3D scene | Genie 3 remembers about one minute back ([DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)); World Labs exports persistent 3D scenes as Gaussian splats and meshes ([World Labs](https://worldlabs.ai/blog/marble-world-model)) |

GameNGen shows the training trick most of these share. An RL agent plays the game to generate diverse trajectories with action labels; a diffusion model is then trained to predict the next frame from past frames and actions, with noise added to the *context* frames during training so the model learns to correct its own drift at inference time ([Valevski et al., Aug 2024](https://arxiv.org/abs/2408.14837)). The video side borrows its machinery from [[Image and Video Generation]]; the token budget for long video context is the same problem covered in [[Video Understanding and Visual Token Compression]] and [[Long Context]].

### Why Rollouts Drift

A world model is used autoregressively: each predicted state becomes input to the next prediction. If each step has a small error, it compounds. A rough way to see it: if a one-step prediction stays "on the manifold" of plausible states with probability $p$, and a single bad step is never recovered, a rollout of $n$ steps stays coherent with probability $p^n$.

**Small example (illustrative numbers):** at 24 frames per second, one minute is 1,440 steps. With $p = 0.9995$, $0.9995^{1440} \approx 0.49$; with $p = 0.9999$, $\approx 0.87$. Halving the per-frame error rate buys a lot of minutes, which is why "consistent for a few minutes" (Genie 3) to "up to about two minutes" of coherent scene in Genie 4 press coverage ([Techstrong, Oct 2026](https://techstrong.ai/articles/google-deepmind-opens-genie-4-world-model-research-preview/)) is hard-won. Real models do better than this bound because training on noisy context teaches recovery, but the shape explains three common fixes: short imagination horizons in Dreamer (around 15 steps), replanning every step in MPC, and noise augmentation of the context in diffusion world models.

There is a second failure that matters more for RL: **model exploitation**. An optimizer searching for high reward inside a learned model will find the states where the model is wrong in its favor. Short horizons, ensembles, uncertainty penalties and periodic real-world data all exist to limit it. It is the world-model version of reward hacking in [[RL Environments and Verifiers]].

## ***Where It Is Now***
---
*As of Dec 2026: real-time generative worlds are a product category, open world foundation models target robots and cars, latent world models have a scaling law, and physical accuracy, not resolution, is the measured weak spot.*

### The Main Systems, Dated

| System (date) | Builder | Type | What is new | Source |
|---|---|---|---|---|
| **Genie 4** (Oct 27, 2026) | Google DeepMind | Real-time interactive pixel world model | "Our first real-time world model to generate audio natively" (music, ambient sound, dialogue); live text edits to weather, camera, people and objects; Gemini 3.8 Flash acts as a guiding agent that breaks goals into steps and checks frames; Gemini Omni grounds appearance and behavior. No resolution, frame rate or duration given by DeepMind; press reports "up to about two minutes" of consistent scene. Trusted-tester preview; coming to Project Genie for Google AI Ultra subscribers and to Gemini API early-access partners | [DeepMind](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/), [TechCrunch](https://techcrunch.com/2026/10/27/googles-genie-4-world-model-adds-audio-more-realistic-worlds-and-real-time-steering/) |
| **Genie 3** (Aug 5, 2025) and **Project Genie** (Jan 29, 2026) | Google DeepMind | Same | 720p at 24 fps in real time, consistent for "a few minutes," memory about one minute back, promptable world events; Project Genie put it in front of US Google AI Ultra subscribers, with generations capped at 60 seconds | [DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/), [Google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/) |
| **Cosmos 3** (May 31, 2026) | NVIDIA | Open omni-model world foundation model | Called "the world's first fully open omnimodel": understands and generates text, images, video, sound and action trajectories; a reasoning transformer paired with a generation transformer ("mixture-of-transformers"); Super and Nano available, Edge "coming soon"; open weights on Hugging Face. NVIDIA reports first place among open models on Physics-IQ, PAI-Bench and others, without scores in the release (vendor claim) | [NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai), [Hugging Face](https://huggingface.co/blog/nvidia/cosmos-3-for-physical-ai) |
| **RoboJEPA** (Oct 2026) | Meta FAIR with Mila and Polytechnique Montréal | Latent action-conditioned world model | 22M to 8B-parameter predictors on a frozen V-JEPA 2.1 encoder, trained on about 15,022 hours of robot video (6,692 with actions) from 23 datasets and 12 robot platforms. "Imagination error" follows a power law in compute and tracks planning success; only models above $10^{22}$ FLOPs (2B and up) solved object-interaction tasks in RoboCasa; checkpoints and code released | [Zholus et al.](https://arxiv.org/abs/2610.10515) |
| **V-JEPA 2.1** (Mar 2026) | Meta FAIR | Video encoder | Dense features (a loss on visible as well as masked tokens, deep supervision); reports a 20-point real-robot grasping gain over V-JEPA 2-AC (self-reported) | [Mur-Labadia et al.](https://arxiv.org/abs/2603.14482) |
| **Atlas** (Nov 12, 2026) | World Labs | Generative and reconstructive 3D world model | Successor to Marble (GA Nov 12, 2025, exporting Gaussian splats and meshes); tools for reconstruction, relighting, splat-to-mesh and a developer API; Dec 8, 2026 paper describes it as an autoregressive diffusion model unifying generation and reconstruction | [World Labs](https://worldlabs.ai/atlas), [Marble post](https://worldlabs.ai/blog/marble-world-model) |
| **Dreamer 4** (Sep 2025) | Google DeepMind | Agent trained inside a video world model | First agent to get Minecraft diamonds purely offline | [Hafner et al.](https://arxiv.org/abs/2509.24527) |

Two shifts stand out against 2024. First, **language models are now the planners for pixel world models**: Genie 4 runs with a Gemini agent that decomposes goals and checks frames, rather than a human typing every event. Second, **the open frontier is NVIDIA's**: Cosmos 3 and the Cosmos Coalition (Agile Robots, Black Forest Labs, Generalist, LTX, Runway, Skild AI) make an open pixel world model the default starting point for robotics teams outside the big labs ([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai)).

### Robotics and Driving

World models are used less to *train* robot policies end to end than to **evaluate** and **plan** with them:

| Use | Example (date) | Reported result |
|---|---|---|
| **Policy evaluation** | 1X World Model (Jun 2025) | Predicted success rates track real ones across checkpoints; 1X computes that a world model with 70% accuracy picks the better of two policies 90% of the time when they differ by 15 points in real success (vendor post) ([1X](https://1x.tech/discover/redwood-ai-world-model)) |
| **Policy evaluation at scale** | GigaWorld-1 and WMBench (Jul 2026) | 7 video world models and over 324,000 simulated rollouts paired with real robot runs; evaluator quality depends on "long-horizon, action-faithful rollout consistency rather than short-term visual realism" ([GigaWorld Team](https://arxiv.org/abs/2607.02642)) |
| **Zero-shot planning** | V-JEPA 2-AC (Jun 2025) | Pick-and-place on Franka arms in two labs it never saw: Meta reports 65% to 80% success with visual subgoals; the paper's two-lab pick-and-place averages are 80% (cup) and 65% (box) versus 15% and 10% for the Octo policy baseline ([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/), [Assran et al.](https://arxiv.org/abs/2506.09985)) |
| **Robot task rehearsal** | Genie 4 with Gemini 4 Argon (Oct 2026) | A research demo: Argon breaks a task into steps that Genie 4 renders, for an Apptronik Apollo humanoid playing checkers; no metrics published ([DeepMind](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)) |
| **Driving validation** | Wayve GAIA-3 (Dec 2025) | 15B parameters, about twice GAIA-2's size with 10 times the data; Wayve reports synthetic test rejection rates fell fivefold (vendor claim) ([Automotive World](https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/)) |
| **Driving simulation** | Waymo World Model (Feb 2026) | Built on Genie 3 to generate driving scenarios Waymo's cars have not encountered ([Waymo](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)) |

The pattern from GigaWorld-1 and 1X is the practical lesson of 2026: for evaluation, a world model must respond correctly to *actions* over long horizons; looking photorealistic is not enough.

### Measuring Physical Consistency

| Benchmark | What it tests | State (dated) |
|---|---|---|
| **Physics-IQ** (Jan 2025, Google DeepMind authors) | 396 real videos of 66 scenarios across solid mechanics, fluids, optics, thermodynamics and magnetism; the model sees the start and must continue it. 100 = as close to reality as two real takes of the same experiment | At release the best model scored 29.5 out of 100 (VideoPoet multiframe); "visual realism does not imply physical understanding" ([Motamed et al.](https://arxiv.org/abs/2501.09038)) |
| **Physics-IQ Verified** (Jun 2026, third-party audit) | Fixes prompts (over 34.8% improved), removes artifacts from 57.6% of ground-truth samples, scores per sample | In the audit's own table, best is Grok Video 34.8, then Hunyuan V-1.5 33.4, Wan 2.2 32.2, Cosmos3-Nano 29.1, Sora 2 26.5 ([Rädsch et al.](https://arxiv.org/abs/2606.18943)). On the public leaderboard (Oct 2026), submissions using video-to-video input, rewritten prompts and best-of-8 sampling with a learned judge reach 66.1 (Odyssey-3 Pro) and 65.5 (Cosmos3-Super); plain Cosmos3-Super video-to-video scores 50.8 ([leaderboard](https://github.com/google-deepmind/physics-IQ-benchmark)) |
| **WorldScore** (Apr 2025, Stanford) | 3,000 camera-trajectory test cases scoring generated worlds on controllability, quality and dynamics; 19 models evaluated | Unified benchmark for 3D, 4D and video world generators ([Duan et al.](https://arxiv.org/abs/2504.00983)) |
| **IntPhys 2, MVPBench, CausalVQA** (Jun 2025, Meta) | Plausible versus implausible physics, minimal video pairs, cause and effect | Humans 85% to 95%; models, including V-JEPA 2, show a "notable gap," with video models "at or close to chance" on IntPhys 2 ([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)) |

How to read these numbers: test-time compute (best-of-N with a judge model), prompt rewriting and the input mode (video-to-video versus image-to-video) together move a model's Physics-IQ score by 15 to 30 points, so leaderboard entries measure a *system*, not a model. The audit's own table and the public board use different settings and should not be compared row by row. Even the best systems sit about a third of the way below the real-video ceiling. For how judge models are built, see [[Reward Models and Process Supervision]]; for benchmark hygiene in general, [[LLM Evaluation and Benchmarks]].

### Money and Companies

| Company | Event (date) | Bet |
|---|---|---|
| **AMI Labs** (Paris) | Raised $1.03B at $3.5B pre-money (Mar 9, 2026); CEO Alexandre LeBrun, chairman Yann LeCun; no near-term revenue plans | JEPA-style world models that "learn from reality rather than just language"; open research and code ([TechCrunch](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)) |
| **World Labs** | Raised $1B (Feb 18, 2026) from investors including AMD, Autodesk, Fidelity and NVIDIA | Persistent, editable 3D worlds for film, design and robotics ([World Labs](https://www.worldlabs.ai/blog/funding-2026)) |
| **NVIDIA** | Cosmos 3 and the Cosmos Coalition (May 31, 2026) | Open models as the base layer that sells GPUs for physical AI |
| **Google DeepMind** | Genie 4 (Oct 2026), Waymo World Model (Feb 2026) | World models as environments for agents, robots and cars, and as a consumer product |
| **Wayve, 1X, Waymo** | GAIA-3, 1X World Model, Waymo World Model | In-house world models for validation of their own fleets and robots |

These are reported funding figures and vendor claims, not audited results.

## ***Trade-offs & Open Problems***
---
*Every world model trades fidelity against speed and controllability, and none yet guarantees that what it imagines obeys physics for long.*

| Trade-off | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Pixels vs embeddings | Inspectable, general, doubles as content | Faster planning, ignores irrelevant detail | Both scaling: Cosmos 3 and Genie 4 on pixels; RoboJEPA and AMI Labs on embeddings |
| Real-time vs fidelity | 20 to 24 fps interaction | Higher resolution and physics accuracy | Genie 3 at 720p and 24 fps; offline models still score higher on physics benchmarks |
| Explicit 3D vs implicit video | Persistent, exportable geometry (World Labs) | Open-ended dynamics and agents (Genie) | Converging: Atlas generates and reconstructs; Genie keeps memory implicitly |
| Labeled vs unlabeled actions | Accurate control from robot and game logs | Scale from internet video with inferred actions | Hybrid: Dreamer 4 uses a small labeled set plus large unlabeled video |
| Train in model vs evaluate in model | Cheap RL inside imagination | Safer use as a test bench | Robotics leans to evaluation and planning; games and Minecraft to training |

**Open problems:**
- **Physical correctness.** Best systems reach about two thirds of the real-video ceiling on Physics-IQ Verified only with best-of-8 sampling and rewritten prompts; single samples score roughly 25 to 50 depending on model and input mode ([Rädsch et al.](https://arxiv.org/abs/2606.18943), [leaderboard](https://github.com/google-deepmind/physics-IQ-benchmark)). Sora's 2024 caveat about glass shattering still describes the field.
- **Long-horizon consistency.** DeepMind lists drift in "visual details and object permanence," complex physical interactions, legible text, spatial accuracy and long-term consistency as open for Genie 4 ([DeepMind](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)). Minutes, not hours.
- **Multi-agent dynamics.** Genie 3 notes difficulty modeling interactions among several independent agents ([DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)), which is exactly what driving and crowds need.
- **Model exploitation.** Policies trained in imagination find model errors; no general fix beyond grounding in real data.
- **Evaluation of the evaluator.** If a world model scores robot policies, how do you know its scores are right? GigaWorld-1's 324,000 paired rollouts are an early answer; the general problem mirrors auditing verifiers in [[RL Environments and Verifiers]].
- **Scaling laws.** RoboJEPA gives one for latent robot models ([Zholus et al.](https://arxiv.org/abs/2610.10515)); how pixel world model quality scales with compute and data, and whether it transfers to control, is less settled than for language models ([[Scaling Laws]]).
- **Does a video model "understand" physics?** DeepMind's Sep 2025 study argued Veo 3 shows zero-shot perception, manipulation and reasoning abilities ([Wiedemer et al.](https://arxiv.org/abs/2509.20328)); Physics-IQ and IntPhys 2 say the understanding is shallow. The latent-versus-pixel debate is partly a debate about this question.

## ***Resources***
---
*Papers for the two lineages, lab posts for the 2025 to 2026 systems, benchmarks for physical accuracy.*

**Papers: model-based RL**
- [World Models](https://arxiv.org/abs/1803.10122): Ha and Schmidhuber, Mar 2018. Vision, memory and controller; training in a dream. Interactive version at [worldmodels.github.io](https://worldmodels.github.io/).
- [PlaNet: Learning Latent Dynamics for Planning from Pixels](https://arxiv.org/abs/1811.04551): Hafner et al., Nov 2018. The RSSM and latent planning.
- [MuZero](https://arxiv.org/abs/1911.08265): Schrittwieser et al., Nov 2019. Planning with a model of reward, value and policy only.
- [DreamerV2](https://arxiv.org/abs/2010.02193): Hafner et al., Oct 2020. Discrete latents, human-level Atari.
- [DreamerV3](https://arxiv.org/abs/2301.04104): Hafner et al., Jan 2023; [Nature version](https://www.nature.com/articles/s41586-025-08744-2), 2025. One configuration, Minecraft diamonds.
- [Dreamer 4: Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527): Hafner, Yan, Lillicrap, Sep 2025. Offline diamonds, real-time world model.
- [IRIS](https://arxiv.org/abs/2209.00588): Micheli et al., Sep 2022. Transformer world model.
- [DIAMOND](https://arxiv.org/abs/2405.12399): Alonso et al., May 2024. Diffusion world model; visual details matter.

**Papers: generative and latent world models**
- [Genie](https://arxiv.org/abs/2402.15391): Bruce et al., Feb 2024. Latent actions from unlabeled video.
- [GameNGen: Diffusion Models Are Real-Time Game Engines](https://arxiv.org/abs/2408.14837): Valevski et al., Aug 2024. DOOM in a diffusion model.
- [I-JEPA](https://arxiv.org/abs/2301.08243): Assran et al., Jan 2023. Predict embeddings, not pixels.
- [V-JEPA](https://arxiv.org/abs/2404.08471): Bardes et al., Feb 2024. JEPA for video.
- [V-JEPA 2](https://arxiv.org/abs/2506.09985): Assran et al., Jun 2025. Action-conditioned latent planning on real robots.
- [V-JEPA 2.1](https://arxiv.org/abs/2603.14482): Mur-Labadia et al., Mar 2026. Dense features.
- [RoboJEPA](https://arxiv.org/abs/2610.10515): Zholus et al., Oct 2026. Scaling law for robot latent world models.
- [Video models are zero-shot learners and reasoners](https://arxiv.org/abs/2509.20328): Wiedemer et al., Sep 2025. Veo 3 as a general vision model.
- [GigaWorld-1](https://arxiv.org/abs/2607.02642): GigaWorld Team, Jul 2026. World models as robot policy evaluators.

**Lab posts and docs**
- [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/): OpenAI, Feb 2024. The Sora report.
- [Genie 2](https://deepmind.google/blog/genie-2-a-large-scale-foundation-world-model/), [Genie 3](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/), [Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/): Google DeepMind, Dec 2024, Aug 2025, Oct 2026.
- [Project Genie](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/): Google, Jan 2026. Consumer access to Genie 3.
- [Introducing V-JEPA 2](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/): Meta, Jun 2025. Model and physical reasoning benchmarks.
- [Cosmos platform launch](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-world-foundation-model-platform-to-accelerate-physical-ai-development): NVIDIA, Jan 2025; [Cosmos 3](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai): NVIDIA, May 2026; [Cosmos 3 on Hugging Face](https://huggingface.co/blog/nvidia/cosmos-3-for-physical-ai): Hugging Face, 2026.
- [The Waymo World Model](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation): Waymo, Feb 2026. Genie 3 for driving.
- [1X World Model](https://1x.tech/discover/redwood-ai-world-model): 1X, Jun 2025. Policy evaluation for a humanoid (company post).
- [Marble](https://worldlabs.ai/blog/marble-world-model) and [Atlas](https://worldlabs.ai/atlas): World Labs, Nov 2025 and Nov 2026 (company posts).
- [Oasis](https://oasis-model.github.io): Decart and Etched, Oct 2024. Real-time Minecraft-style world model.

**Benchmarks**
- [Physics-IQ](https://arxiv.org/abs/2501.09038): Motamed et al., Jan 2025. Physical understanding of video models.
- [Physics-IQ Verified](https://arxiv.org/abs/2606.18943): Rädsch et al., Jun 2026. Audit and revised protocol; [leaderboard and code](https://github.com/google-deepmind/physics-IQ-benchmark).
- [WorldScore](https://arxiv.org/abs/2504.00983): Duan et al., Apr 2025. Unified world generation benchmark.

**News and analysis**
- [Genie 4 coverage](https://techcrunch.com/2026/10/27/googles-genie-4-world-model-adds-audio-more-realistic-worlds-and-real-time-steering/): TechCrunch, Oct 2026. Press briefing details not in DeepMind's post.
- [AMI Labs raises $1.03B](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/): TechCrunch, Mar 2026.
- [Wayve GAIA-3](https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/): Automotive World, Dec 2025 (trade press, from Wayve's release).

## ***Related Notes***
---
*Where the video and vision machinery comes from, how agents use simulated environments, and how all of it scales and gets judged.*

- [[Image and Video Generation]] — The diffusion and autoregressive video generators that pixel world models extend with action conditioning.
- [[Video Understanding and Visual Token Compression]] — Video tokenizers and long-video context, shared with world models' memory problem.
- [[Vision Encoders and Contrastive Pretraining]] — The self-supervised encoders behind JEPA-style latent world models.
- [[Multimodal Models]] — Omni models that read and generate many modalities; Cosmos 3 and Gemini Omni sit at this boundary.
- [[Diffusion Language Models]] — The same diffusion machinery applied to text; contrast with diffusion over video frames.
- [[RL Environments and Verifiers]] — Learned simulators as a kind of RL environment, with the same reward-hacking and checker-audit issues.
- [[RL for Reasoning]] — Scaling RL on cheap simulated environments; world models make the environment itself learned.
- [[Computer-Use Agents]] — Agents that act through an observe-act loop; Genie worlds serve as training grounds for agents such as SIMA.
- [[Synthetic Data]] — World models as generators of rare scenarios and robot training data.
- [[Scaling Laws]] — RoboJEPA's imagination-error power law and the open question for pixel world models.
- [[Reward Models and Process Supervision]] — Judge models used for best-of-N sampling on physics benchmarks.
- [[LLM Evaluation and Benchmarks]] — Benchmark hygiene, test-time compute and leaderboard comparability.
- [[Transformer]] — The backbone of IRIS, Genie and most current world models.
- [[Long Context]] — Keeping minutes of frames in memory for consistent worlds.
