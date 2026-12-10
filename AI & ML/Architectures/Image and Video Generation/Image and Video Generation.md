---
tags:
  - ai-ml
  - architectures
  - generative-models
  - diffusion
  - image-generation
  - video-generation
status: draft
sources:
  - https://arxiv.org/abs/1406.2661
  - https://arxiv.org/abs/1312.6114
  - https://arxiv.org/abs/1907.05600
  - https://arxiv.org/abs/2006.11239
  - https://arxiv.org/abs/2011.13456
  - https://arxiv.org/abs/2105.05233
  - https://arxiv.org/abs/2102.12092
  - https://arxiv.org/abs/2112.10741
  - https://arxiv.org/abs/2112.10752
  - https://arxiv.org/abs/2204.06125
  - https://arxiv.org/abs/2205.11487
  - https://arxiv.org/abs/2206.10789
  - https://arxiv.org/abs/2207.12598
  - https://arxiv.org/abs/2209.03003
  - https://arxiv.org/abs/2210.02747
  - https://arxiv.org/abs/2212.09748
  - https://arxiv.org/abs/2303.01469
  - https://arxiv.org/abs/2311.17042
  - https://arxiv.org/abs/2311.18828
  - https://arxiv.org/abs/2403.03206
  - https://arxiv.org/abs/2404.02905
  - https://arxiv.org/abs/2406.06525
  - https://arxiv.org/abs/2408.11039
  - https://arxiv.org/abs/2408.12528
  - https://arxiv.org/abs/2409.18869
  - https://arxiv.org/abs/2410.13720
  - https://arxiv.org/abs/2410.13848
  - https://arxiv.org/abs/2412.03603
  - https://arxiv.org/abs/2503.20314
  - https://arxiv.org/abs/2505.14683
  - https://arxiv.org/abs/2509.23951
  - https://arxiv.org/abs/2510.26583
  - https://arxiv.org/html/2601.03233
  - https://arxiv.org/abs/2603.06507
  - https://arxiv.org/abs/1706.08500
  - https://arxiv.org/abs/2104.08718
  - https://openai.com/index/video-generation-models-as-world-simulators/
  - https://openai.com/index/introducing-4o-image-generation/
  - https://openai.com/index/sora-2/
  - https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation
  - https://openai.com/ja-JP/index/introducing-images-2-6/
  - https://community.openai.com/t/introducing-gpt-image-2-available-today-in-the-api-and-codex/1379479
  - https://bfl.ai/announcing-black-forest-labs/
  - https://deepmind.google/models/veo
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/
  - https://blog.google/innovation-and-ai/technology/ai/nano-banana-2/
  - https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/
  - https://seed.bytedance.com/en/blog/seedance-2-0-official-launch
  - https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/
  - https://thenextweb.com/news/alibaba-wan3-video-model-after-share-sale
  - https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/
  - https://artificialanalysis.ai/video/leaderboard/text-to-video
  - https://artificialanalysis.ai/embed/text-to-image-leaderboard/leaderboard/text-to-image
  - https://artificialanalysis.ai/image/leaderboard/text-to-image?open-weights=true
  - https://blog.google/technology/ai/google-synthid-ai-content-detector/
  - https://cms.law/en/int/publication/artificial-intelligence-and-copyright-case-tracker/united-kingdom-getty-images-us-inc-ors-v-stability-ai-ltd
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#GANs and VAEs in Brief|GANs and VAEs in Brief]]
    - [[#Diffusion - Add Noise, Learn to Remove It|Diffusion - Add Noise, Learn to Remove It]]
    - [[#The Score-Matching View|The Score-Matching View]]
    - [[#Latent Diffusion - Work in a Compressed Space|Latent Diffusion - Work in a Compressed Space]]
    - [[#Classifier-Free Guidance|Classifier-Free Guidance]]
    - [[#Flow Matching and Rectified Flow|Flow Matching and Rectified Flow]]
    - [[#Sampling Steps|Sampling Steps]]
- [[#How We Got Here|How We Got Here]]
    - [[#Image Models|Image Models]]
    - [[#Video Models|Video Models]]
    - [[#Autoregressive and Unified Models|Autoregressive and Unified Models]]
- [[#How It Works|How It Works]]
    - [[#A Text-to-Image Pipeline End to End|A Text-to-Image Pipeline End to End]]
    - [[#Inside a Diffusion Transformer|Inside a Diffusion Transformer]]
    - [[#Video - Temporal Compression and Spacetime Patches|Video - Temporal Compression and Spacetime Patches]]
    - [[#Sound With the Picture|Sound With the Picture]]
    - [[#Distillation to a Few Steps|Distillation to a Few Steps]]
    - [[#One Model That Reads and Draws|One Model That Reads and Draws]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Leaderboards, December 2026|Leaderboards, December 2026]]
    - [[#What Shipped in 2026|What Shipped in 2026]]
    - [[#Open Weights|Open Weights]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
    - [[#Cost per Second of Video|Cost per Second of Video]]
    - [[#Temporal Consistency|Temporal Consistency]]
    - [[#Evaluation|Evaluation]]
    - [[#Provenance and Watermarks|Provenance and Watermarks]]
    - [[#Copyright, as Sourced Facts|Copyright, as Sourced Facts]]
    - [[#Open Problems|Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Modern image and video generators start from random noise and repeatedly nudge it toward a picture that matches a prompt, using a [[Transformer]] that works on a compressed "latent" version of the pixels. The field moved from GANs to diffusion, from U-Nets to diffusion transformers, from curved noise schedules to straight-line flow matching, and in 2025 to 2026 toward single models that read, write, draw and animate.*

- **The core recipe:** a VAE squeezes pixels into a small latent grid, a text encoder turns the prompt into vectors, and a denoiser learns to remove noise from latents conditioned on that text ([Rombach et al., Dec 2021](https://arxiv.org/abs/2112.10752)); classifier-free guidance trades diversity for prompt adherence ([Ho and Salimans, Jul 2022](https://arxiv.org/abs/2207.12598)).
- **The architecture shift:** the U-Net gave way to the Diffusion Transformer (DiT) over latent patches ([Peebles and Xie, Dec 2022](https://arxiv.org/abs/2212.09748)), and SD3 paired a two-stream "MMDiT" with rectified flow, a straight-line form of diffusion ([Esser et al., Mar 2024](https://arxiv.org/abs/2403.03206)). Nearly every 2025 to 2026 image and video model follows this template.
- **Video** adds time: a video VAE compresses frames in time and space (Wan: 4×8×8, [Wan Team, 2025](https://arxiv.org/abs/2503.20314)) and the transformer attends over "spacetime patches" ([OpenAI, Feb 2024](https://openai.com/index/video-generation-models-as-world-simulators/)). Since Veo 3 (May 2025), frontier video comes with synchronized sound ([Google DeepMind](https://deepmind.google/models/veo)).
- **Unification:** Transfusion, Janus, BAGEL, Emu3.5 and GPT-4o put image generation inside a language model; in 2026 Google's Gemini Omni and Black Forest Labs' FLUX 3 pitch one model for image, video and audio ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/); [VentureBeat](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/)).
- **Where it is now (Dec 9, 2026):** OpenAI's GPT Image 2.6 leads the Artificial Analysis image arena; the top 15 of the video-with-audio arena sit within 45 Elo, led by Agnes Video 3.0 Preview, Utopai X and Wan 3.0 ([Artificial Analysis](https://artificialanalysis.ai/video/leaderboard/text-to-video)). OpenAI shut the Sora app in April 2026 and its API in September ([OpenAI Help](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)).

## ***The Problem***
---
*A picture is millions of numbers that must be mutually consistent, and a video is hundreds of pictures that must also agree with each other over time. Generating them means modeling a probability distribution in an enormous space, cheaply enough to sample in seconds.*

| Output | Raw size | What has to be right | What goes wrong |
|---|---|---|---|
| 1024×1024 RGB image | About 3.1 million numbers | Global layout, local texture, text in the image, the prompt's details | Six fingers, garbled lettering, objects the prompt asked for are missing |
| 5 s of 720p video at 24 fps | 120 frames × 2.8M = about 330 million numbers (our arithmetic) | Everything above, plus motion, physics, identity over time | Flicker, objects that morph or vanish, physics that "teleports" ([OpenAI, Sora 2](https://openai.com/index/sora-2/)) |
| The same clip with sound | Plus 24,000 to 48,000 audio samples a second | Lips and footsteps lined up with the picture | Audio that drifts out of sync, mumbled speech ([Google DeepMind](https://deepmind.google/models/veo)) |

Three pressures shape every design in this note:

- **Dimensionality.** Neighboring pixels are tightly correlated, so a model must learn their joint distribution: either predict piece by piece (autoregressive) or refine the whole canvas a little at a time (diffusion).
- **Compute.** [[Attention]] cost grows with the square of the token count. A 720p video latent can be tens of thousands of tokens (see [[#Video - Temporal Compression and Spacetime Patches|the worked example]]), and a diffusion sampler runs the network dozens of times per output. Pixel-space diffusion models needed "hundreds of GPU days" to train ([Rombach et al.](https://arxiv.org/abs/2112.10752)).
- **Control.** Users want exact prompt following, the same face across shots, and local edits. Raw quality is no longer the bottleneck; control is.

## ***Foundations***
---
*Four ideas carry modern generation: corrupt data with noise and learn to reverse it, do that in a compressed latent space, steer the result with guidance, and make the noise-to-data path straight so it takes few steps. GANs and VAEs come first because pieces of both survive inside today's pipelines.*

### GANs and VAEs in Brief

**Generative Adversarial Networks (GANs)** train two networks against each other: a generator maps random noise to an image, and a discriminator tries to tell generated images from real ones ([Goodfellow et al., Jun 2014](https://arxiv.org/abs/1406.2661)). They sample in one pass but train as an unstable minimax game prone to mode collapse; diffusion overtook them on ImageNet in 2021 ([Dhariwal and Nichol, May 2021](https://arxiv.org/abs/2105.05233)).

**Variational Autoencoders (VAEs)** learn an encoder that maps an image to a distribution over a small latent vector and a decoder that maps latents back, trained to reconstruct the input while keeping latents close to a simple prior ([Kingma and Welling, Dec 2013](https://arxiv.org/abs/1312.6114)). Alone they give blurry samples; as a **compressor** they are the first and last stage of almost every image and video model today.

| Family | Sampling | Strength | Weakness | Where it survives |
|---|---|---|---|---|
| GAN | 1 network pass | Sharp, fast | Unstable training, mode collapse | Adversarial losses in VAEs and in few-step distillation |
| VAE | 1 pass | Stable, has an encoder | Blurry samples alone | The latent compressor of every latent diffusion model |
| Autoregressive | One token at a time | Same machinery as LLMs | Slow for many tokens; needs discrete image tokens or a continuous head | DALL-E, Parti, VAR, GPT-4o image generation, Emu3 |
| Diffusion / flow | Tens of network passes (fewer after distillation) | Stable, diverse, scales | Iterative sampling cost | Stable Diffusion, FLUX, Imagen, Sora, Veo, Wan |

### Diffusion - Add Noise, Learn to Remove It

*Diffusion turns generation into many small denoising problems, each of which is easy to train with a plain regression loss.*

The **forward process** gradually mixes a clean image $x_0$ with Gaussian noise. DDPM defines a noise schedule $\beta_1, \dots, \beta_T$ (with $T = 1000$ in the paper) and lets $\bar\alpha_t = \prod_{s=1}^{t}(1-\beta_s)$, so the noisy image at step $t$ can be sampled in one shot ([Ho, Jain and Abbeel, Jun 2020](https://arxiv.org/abs/2006.11239)):

$$x_t = \sqrt{\bar\alpha_t}\,x_0 + \sqrt{1-\bar\alpha_t}\,\varepsilon, \qquad \varepsilon \sim \mathcal{N}(0, I)$$

**In plain words:** the noisy image is a weighted blend of the clean image and pure noise. Early steps are mostly image; by $t = T$, $\bar\alpha_T \approx 0$ and it is pure noise.

The **reverse process** is a network $\varepsilon_\theta(x_t, t)$ trained to predict which noise was added. DDPM's simplified loss is just mean squared error:

$$\mathcal{L}_{\text{simple}} = \mathbb{E}_{x_0,\,\varepsilon,\,t}\Big[\big\lVert \varepsilon - \varepsilon_\theta\big(\sqrt{\bar\alpha_t}\,x_0 + \sqrt{1-\bar\alpha_t}\,\varepsilon,\ t\big)\big\rVert^2\Big]$$

**In plain words:** pick a training image, a random step and random noise; make the noisy image; ask the network to guess the noise; penalize the squared error.

**Worked example (illustrative, one pixel):** say $x_0 = 1.0$, the sampled noise is $\varepsilon = -0.5$, and at this step $\bar\alpha_t = 0.64$. Then $x_t = 0.8 \times 1.0 + 0.6 \times (-0.5) = 0.5$. The network sees $x_t = 0.5$ and $t$, and should output $-0.5$. If it outputs $-0.4$, the loss for this pixel is $(-0.5 - (-0.4))^2 = 0.01$. Given a perfect noise guess, the clean pixel is recovered as $x_0 = (x_t - 0.6\,\varepsilon)/0.8 = (0.5 + 0.3)/0.8 = 1.0$.

At sampling time the model starts from pure noise and takes $T$ small steps, each removing a little predicted noise and (in DDPM) adding back a little fresh noise. DDPM reached an FID of 3.17 on CIFAR-10 and quality "similar to ProgressiveGAN" on 256×256 LSUN, its best results coming from "a novel connection between diffusion probabilistic models and denoising score matching with Langevin dynamics" ([Ho et al., 2020](https://arxiv.org/abs/2006.11239)). Diffusion over discrete text, where Gaussian noise has no meaning, is covered in [[Diffusion Language Models]].

### The Score-Matching View

*A second derivation of the same models explains why predicting noise works and why samplers can take fewer, larger steps.*

The **score** of a distribution is the gradient of its log-density, $\nabla_x \log p(x)$: an arrow at every point that says "this way to more likely data". Song and Ermon trained networks to estimate the score of data blurred at several noise levels and sampled by following those arrows with Langevin dynamics ([Song and Ermon, Jul 2019](https://arxiv.org/abs/1907.05600)). For Gaussian corruption the score and the added noise are the same thing up to scale:

$$\nabla_{x_t} \log p_t(x_t) \approx -\frac{\varepsilon_\theta(x_t, t)}{\sqrt{1-\bar\alpha_t}}$$

**In plain words:** predicting the noise is predicting the direction back toward clean data. In the worked example above, the noise was $-0.5$ with $\sqrt{1-\bar\alpha_t} = 0.6$, so the score is $+0.83$: push the pixel up, toward its clean value of 1.0.

Song et al. then unified both lines: as the number of steps goes to infinity, the forward process is a stochastic differential equation (SDE), and every such SDE has a deterministic **probability-flow ODE** with the same marginal distributions ([Song et al., Nov 2020](https://arxiv.org/abs/2011.13456)). That ODE view is what lets modern samplers (DDIM, DPM-Solver, Euler) use 20 to 50 steps instead of 1,000, and it is the bridge to flow matching.

### Latent Diffusion - Work in a Compressed Space

*Running diffusion on pixels wastes most of the compute on detail the eye barely sees. Latent diffusion trains the generator on a compact representation and lets a VAE decoder restore the fine texture.*

Latent Diffusion Models (LDM) first train an autoencoder, then train the diffusion model "in the latent space of powerful pretrained autoencoders", adding "cross-attention layers into the model architecture" so text or boxes can condition it ([Rombach et al., Dec 2021](https://arxiv.org/abs/2112.10752)). This is the paper behind Stable Diffusion.

$$\text{latent shape} = \frac{H}{f} \times \frac{W}{f} \times c$$

**In plain words:** a VAE with downsampling factor $f$ and $c$ latent channels shrinks each side of the image by $f$ and stores $c$ numbers per latent pixel.

**Worked example (our arithmetic):** a 1024×1024×3 image is 3,145,728 numbers.

| VAE | Latent | Numbers | Compression |
|---|---|---|---|
| Stable Diffusion 1.x style, $f = 8$, $c = 4$ | 128×128×4 | 65,536 | 48x |
| SD3 / FLUX style, $f = 8$, $c = 16$ | 128×128×16 | 262,144 | 12x |

SD3's authors found that "increasing the number of latent channels d significantly boosts reconstruction performance": at $f = 8$, reconstruction FID fell from 2.41 ($d = 4$) to 1.56 ($d = 8$) to 1.06 ($d = 16$). Richer latents are harder to predict, but the 16-channel version scaled better in sample FID, so "we thus choose d=16" ([Esser et al., 2024](https://arxiv.org/abs/2403.03206)). The VAE caps final quality: anything it can't reconstruct, the generator can't produce.

### Classifier-Free Guidance

*Guidance is the dial that trades diversity for prompt adherence, and nearly every text-to-image and text-to-video system turns it up.*

A conditional model trained on captions tends to produce images that only loosely match the prompt. **Classifier guidance** used a separate noisy-image classifier's gradient to push samples toward a class ([Dhariwal and Nichol, 2021](https://arxiv.org/abs/2105.05233)). **Classifier-free guidance (CFG)** removes the classifier: train one network both with the condition $c$ and, a fraction of the time (commonly 10 to 20%), with the condition dropped, then at sampling time extrapolate away from the unconditional prediction ([Ho and Salimans, Jul 2022](https://arxiv.org/abs/2207.12598)):

$$\tilde\varepsilon_\theta(x_t, c) = \varepsilon_\theta(x_t, \varnothing) + w\,\big(\varepsilon_\theta(x_t, c) - \varepsilon_\theta(x_t, \varnothing)\big)$$

**In plain words:** take the model's "generic image" guess, find the difference that the prompt makes, and exaggerate that difference by a factor $w$. With $w = 1$ you get the plain conditional model; $w > 1$ pushes harder toward the prompt. (Papers differ on the convention: some write $1 + w$, so check before comparing scales.)

**Worked example (illustrative, one latent value):** the unconditional prediction is $0.2$ and the prompted prediction is $0.5$, so the prompt's effect is $0.3$. At $w = 7.5$ (a common Stable Diffusion default): $0.2 + 7.5 \times 0.3 = 2.45$. The prompt's effect is amplified 7.5 times. Too high a $w$ oversaturates colors and collapses variety, which is why the paper frames it as a quality-diversity trade-off "similar to that obtained using classifier guidance" ([Ho and Salimans](https://arxiv.org/abs/2207.12598)).

Cost: CFG runs the network twice per step (once with the prompt, once without), doubling sampling compute. Distilled models often bake guidance in so it costs one pass. Negative prompts are the same formula with $\varnothing$ replaced by the text to avoid.

### Flow Matching and Rectified Flow

*Flow matching replaces diffusion's curved, schedule-dependent path with the simplest possible one, a straight line from noise to data, and trains the network to predict the velocity along it.*

**Flow matching** trains a continuous normalizing flow without simulating it, "based on regressing vector fields of fixed conditional probability paths"; the authors found optimal-transport (straight-line) paths "more efficient than diffusion paths", with faster training and sampling ([Lipman et al., Oct 2022](https://arxiv.org/abs/2210.02747)). **Rectified flow**, developed in parallel, learns an ODE that follows "the straight paths connecting the points drawn from" noise and data ([Liu, Gong and Liu, Sep 2022](https://arxiv.org/abs/2209.03003)). In the convention SD3 uses ($t = 0$ is data, $t = 1$ is noise):

$$x_t = (1 - t)\,x_0 + t\,\varepsilon, \qquad \mathcal{L}_{\text{RF}} = \mathbb{E}_{x_0,\,\varepsilon,\,t}\Big[\big\lVert v_\theta(x_t, t) - (\varepsilon - x_0)\big\rVert^2\Big]$$

**In plain words:** the noisy sample is a straight-line blend of data and noise, and the network learns the velocity $\varepsilon - x_0$, the direction you'd move along that line per unit of time. To generate, start at pure noise ($t = 1$) and integrate backward: $x_{t - \Delta t} = x_t - \Delta t \cdot v_\theta(x_t, t)$. (Wan uses the mirror convention, $t = 1$ for data and target $x_1 - x_0$; the idea is identical, [Wan Team](https://arxiv.org/abs/2503.20314).)

**Worked example (illustrative, one pixel):** $x_0 = 1.0$, $\varepsilon = -0.5$, $t = 0.3$. Then $x_t = 0.7 \times 1.0 + 0.3 \times (-0.5) = 0.55$ and the target velocity is $\varepsilon - x_0 = -1.5$. At sampling time, if the network predicted exactly $-1.5$ at $t = 1$, one Euler step of size 1 would land on $x_0 = -0.5 - 1 \times (-1.5) = 1.0$: a single step suffices when the path is truly straight.

**The catch:** each pair's path is straight, but lines from different pairs cross and the network learns their average, so learned paths still curve. **Reflow** retrains on the model's own (noise, output) pairs to straighten them, claiming "nearly straight flows that give high quality results even with a single Euler discretization step" in its experiments ([Liu et al.](https://arxiv.org/abs/2209.03003)). SD3 also found that sampling training timesteps from a **logit-normal** distribution, which concentrates training on the middle noise levels "biasing them towards perceptually relevant scales", beat uniform sampling ([Esser et al.](https://arxiv.org/abs/2403.03206)).

| | DDPM-style diffusion | Rectified flow / flow matching |
|---|---|---|
| Path from noise to data | Curved, set by a noise schedule | Straight line (per pair) |
| Network predicts | Noise $\varepsilon$ (or $x_0$, or $v$) | Velocity $\varepsilon - x_0$ |
| Typical sampler | Stochastic or ODE solver, 20 to 50 steps | Euler or Heun ODE, 20 to 50 steps; fewer after reflow or distillation |
| Used by | Stable Diffusion 1 and 2, Imagen, DALL-E 2 | SD3, FLUX, Wan, HunyuanVideo, Movie Gen, LTX-2 |

### Sampling Steps

*The number of network evaluations per output is the main cost lever at inference time, and it multiplies directly with model size and token count.*

$$\text{NFE} = S \times g$$

**In plain words:** network function evaluations per image equal the number of sampler steps $S$ times $g$, which is 2 if classifier-free guidance runs a second unconditional pass and 1 otherwise.

**Worked example (illustrative):** a base model at 50 steps with CFG costs $50 \times 2 = 100$ passes. A distilled model at 4 steps with guidance baked in costs $4 \times 1 = 4$ passes, 25x fewer. For a 12B transformer over 4,096 latent tokens, each pass is roughly $2 \times 12\text{B} \times 4{,}096 \approx 10^{14}$ FLOPs (ignoring attention), so 100 passes is about $10^{16}$ FLOPs per image (our estimate). This is why [[Distillation]] and [[Quantization]] matter more here than for LLM decoding: there is no [[KV Cache]] to reuse across steps, because every step changes every token.

## ***How We Got Here***
---
*Image generation went GAN to diffusion to latent diffusion to diffusion transformers with flow matching, while a parallel autoregressive line kept treating images as token sequences. Video followed about two years behind on the same architecture, and in 2025 to 2026 the two lines started merging into single multimodal models.*

```mermaid
timeline
    title Image and video generation
    section Pre-diffusion
        2013 : VAE (Dec)
        2014 : GAN (Jun)
    section Diffusion arrives
        2019 : Score matching NCSN (Jul)
        2020 : DDPM (Jun) : Score SDE (Nov)
        2021 : DALL-E autoregressive (Feb) : Diffusion beats GANs (May) : GLIDE (Dec) : Latent diffusion (Dec)
    section Text-to-image boom
        2022 : DALL-E 2 (Apr) : Imagen (May) : Parti (Jun) : CFG paper (Jul) : Stable Diffusion open weights (Aug) : Rectified flow, flow matching (Sep-Oct) : DiT (Dec)
        2023 : Consistency models (Mar) : ADD, DMD (Nov)
    section Transformers and video
        2024 : Sora spacetime patches (Feb) : SD3 MMDiT (Mar) : VAR (Apr) : LlamaGen (Jun) : FLUX.1 (Aug) : Transfusion, Show-o (Aug) : Emu3 (Sep) : Movie Gen, Janus (Oct) : HunyuanVideo (Dec)
    section Unified and with sound
        2025 : Wan (Feb-Mar) : GPT-4o images (Mar) : BAGEL (May) : Veo 3 with audio (May) : Sora 2 (Sep) : Emu3.5 (Oct)
        2026 : LTX-2 open audio-video (Jan) : GPT Image 2 (Apr) : Gemini Omni (May) : FLUX 3 (Jul) : Wan 3.0 (Aug) : GPT Image 2.6 (Nov)
```

### Image Models

| Model | Date | What changed | Source |
|---|---|---|---|
| DDPM | Jun 2020 | Noise-prediction loss; diffusion becomes competitive (FID 3.17 on CIFAR-10) | [Ho et al.](https://arxiv.org/abs/2006.11239) |
| DALL-E | Feb 2021 | 12B autoregressive transformer over text tokens and discrete dVAE image tokens | [Ramesh et al.](https://arxiv.org/abs/2102.12092) |
| Guided diffusion | May 2021 | Better U-Net plus classifier guidance: "Diffusion Models Beat GANs" | [Dhariwal and Nichol](https://arxiv.org/abs/2105.05233) |
| GLIDE | Dec 2021 | Text-conditioned pixel diffusion; raters preferred classifier-free guidance to CLIP guidance | [Nichol et al.](https://arxiv.org/abs/2112.10741) |
| Latent Diffusion | Dec 2021 | Diffusion in a VAE latent with cross-attention to text; became Stable Diffusion (open weights Aug 2022) | [Rombach et al.](https://arxiv.org/abs/2112.10752) |
| DALL-E 2 (unCLIP) | Apr 2022 | A prior maps CLIP text embeddings to CLIP image embeddings, a diffusion decoder renders them ([[Vision Encoders and Contrastive Pretraining]]) | [Ramesh et al.](https://arxiv.org/abs/2204.06125) |
| Imagen | May 2022 | Frozen T5-XXL plus a pixel diffusion cascade; a bigger text encoder helped more than a bigger image model | [Saharia et al.](https://arxiv.org/abs/2205.11487) |
| Parti | Jun 2022 | 20B autoregressive model over ViT-VQGAN tokens | [Yu et al.](https://arxiv.org/abs/2206.10789) |
| DiT | Dec 2022 | Transformer over latent patches replaces the U-Net; FID 2.27 on ImageNet 256; "higher Gflops consistently have lower FID" | [Peebles and Xie](https://arxiv.org/abs/2212.09748) |
| SD3 | Mar 2024 | MMDiT plus rectified flow with logit-normal timesteps, up to 8B; the template for FLUX and most later models | [Esser et al.](https://arxiv.org/abs/2403.03206) |
| FLUX.1 | Aug 1, 2024 | 12B flow-matching transformer with "a hybrid architecture of multimodal and parallel diffusion transformer blocks", from a team behind VQGAN, Latent Diffusion and Stable Diffusion; [schnell] variant under Apache 2.0 | [Black Forest Labs](https://bfl.ai/announcing-black-forest-labs/) |
| GPT-4o images | Mar 25, 2025 | Image generation built "into GPT‑4o", trained "on the joint distribution of online images and text": strong text rendering and multi-turn refinement in chat | [OpenAI](https://openai.com/index/introducing-4o-image-generation/) |

### Video Models

| Model | Date | What changed | Source |
|---|---|---|---|
| Sora | Feb 2024 | A video compression network "compressed both temporally and spatially"; a diffusion transformer over "spacetime patches"; variable durations, resolutions and aspect ratios; up to a minute of video; recaptioned training data | [OpenAI](https://openai.com/index/video-generation-models-as-world-simulators/) |
| Movie Gen | Oct 2024 | 30B transformer, 1080p, 16 s at 16 fps, 73K video tokens of context, plus a separate audio model | [Meta](https://arxiv.org/abs/2410.13720) |
| HunyuanVideo | Dec 2024 | Over 13B parameters, the largest open video model at release; claimed to beat Runway Gen-3 and Luma 1.6 in professional evaluations (self-reported) | [Tencent](https://arxiv.org/abs/2412.03603) |
| Wan 2.1 | Feb to Mar 2025 | Open 1.3B and 14B models; causal Wan-VAE with 4×8×8 compression; flow matching; the 1.3B needs "only 8.19 GB VRAM" | [Wan Team](https://arxiv.org/abs/2503.20314) |
| Veo 3 | May 2025 | Native audio: "sound effects, ambient noise, and even dialogue", generated with the video | [Google DeepMind](https://deepmind.google/models/veo) |
| Sora 2 | Sep 30, 2025 | Synchronized dialogue and sound, better physics; framed as "the GPT-3.5 moment for video"; launched with a social app | [OpenAI](https://openai.com/index/sora-2/) |
| LTX-2 | Jan 2026 | Open weights; one asymmetric dual-stream transformer generates video and stereo audio together, up to 20 s | [Lightricks](https://arxiv.org/html/2601.03233) |

### Autoregressive and Unified Models

A parallel line treated images as sequences to predict, which lets one Transformer share machinery (and eventually weights) with a language model.

| Model | Date | Idea | Source |
|---|---|---|---|
| VAR | Apr 2024 | **Next-scale prediction**: generate a 1×1 token map, then 2×2, then 4×4 and so on, each scale in parallel, instead of raster order; ImageNet 256 FID from 18.65 (AR baseline) to 1.73 with "around 20x faster inference"; claims GPT-style models "surpass diffusion transformers" | [Tian et al.](https://arxiv.org/abs/2404.02905) |
| LlamaGen | Jun 2024 | Plain Llama "without inductive biases on visual signals" over 16x-downsampled VQ tokens; 111M to 3.1B; 2.18 FID on ImageNet 256, beating LDM and DiT | [Sun et al.](https://arxiv.org/abs/2406.06525) |
| Transfusion | Aug 2024 | One Transformer, next-token loss for text and diffusion loss for continuous image patches | [Zhou et al.](https://arxiv.org/abs/2408.11039) |
| Show-o | Aug 2024 | One Transformer, autoregressive for text and masked discrete diffusion for image tokens | [Xie et al.](https://arxiv.org/abs/2408.12528) |
| Emu3 | Sep 2024 | Next-token prediction alone for text, images and video | [BAAI](https://arxiv.org/abs/2409.18869) |
| Janus | Oct 2024 | Decouples vision: one encoder for understanding (semantic), a different tokenizer for generation (pixel-level), one Transformer | [DeepSeek](https://arxiv.org/abs/2410.13848) |
| BAGEL | May 2025 | "Unified, decoder-only" Mixture-of-Transformers: an understanding expert (SigLIP2 ViT inputs) and a generation expert (rectified flow on FLUX VAE latents) share self-attention in every layer; 7B active, 14B total; "trillions of tokens" of interleaved data; reports emergent free-form editing and future-frame prediction | [ByteDance Seed](https://arxiv.org/abs/2505.14683) |
| HunyuanImage 3.0 | Sep 2025 | Unifies understanding and generation "within an autoregressive framework"; MoE with over 80B total and 13B active parameters; open weights, "the largest and most powerful open-source image generative model to date" (self-reported) | [Tencent](https://arxiv.org/abs/2509.23951) |
| Emu3.5 | Oct 2025 | Next-token pretraining on "over 10 trillion tokens" of interleaved vision-language data, mostly video frames and transcripts, then RL; **DiDA** converts decoding to parallel bidirectional prediction, "about 20x" faster per image; image quality claimed "comparable to Gemini 2.5 Flash Image (Nano Banana)" (self-reported) | [BAAI](https://arxiv.org/abs/2510.26583) |

## ***How It Works***
---
*A production text-to-image or text-to-video system is four models in a row: a text encoder, a VAE encoder used only in training, a transformer denoiser that runs many times, and a VAE decoder. Video adds time compression and often a parallel audio stream; fast products add a distilled few-step sampler.*

### A Text-to-Image Pipeline End to End

```mermaid
flowchart LR
    P[Prompt] --> TE[Text encoders: CLIP and/or T5 or an LLM]
    TE --> C[Text tokens + pooled vector]
    N[Random latent noise<br/>128x128x16] --> D
    C --> D[Diffusion transformer<br/>predicts velocity or noise]
    T[Timestep t] --> D
    D -- "S steps of an ODE solver<br/>(x2 passes with CFG)" --> D
    D --> Z[Clean latent]
    Z --> VD[VAE decoder] --> I[1024x1024 image]
    I -.-> W[Watermark + C2PA metadata]
```

Step by step, using SD3-style numbers ([Esser et al., 2024](https://arxiv.org/abs/2403.03206)):

1. **Encode the prompt.** SD3 uses three frozen encoders (CLIP-L/14, CLIP-G/14, T5-XXL): CLIP gives a pooled summary vector, T5 per-token features. Newer systems use a language model instead: Wan uses umT5 with 512 text tokens ([Wan Team](https://arxiv.org/abs/2503.20314)) and LTX-2 uses Gemma 3 12B features from all layers ([Lightricks, 2026](https://arxiv.org/html/2601.03233)), following Imagen's finding that the text encoder matters most ([Saharia et al.](https://arxiv.org/abs/2205.11487)).
2. **Sample noise** in latent space: for a 1024×1024 image with an $f = 8$, 16-channel VAE, a 128×128×16 tensor.
3. **Patchify.** Cut the latent into 2×2 patches and project each to the model width: $64 \times 64 = 4{,}096$ image tokens ([[Tokenization and Embeddings]] for the text-side equivalent).
4. **Denoise** for $S$ steps (commonly 20 to 50 for base models) with an ODE solver, running the network twice per step if CFG is on. Each step: the transformer reads noisy image tokens, text tokens and the timestep, and predicts a velocity (rectified flow) or noise (diffusion).
5. **Decode.** Un-patchify and run the VAE decoder to get pixels.
6. **Mark it.** Hosted services add an invisible watermark and provenance metadata (see [[#Provenance and Watermarks|Provenance]]).

Training is the same pipeline in reverse: encode a real image with the VAE encoder, sample $t$ and noise, form $x_t$, and regress the network's output onto the target (noise or velocity). Captions are usually rewritten by a captioning model first, a trick Sora applied to video after DALL-E 3 ([OpenAI, 2024](https://openai.com/index/video-generation-models-as-world-simulators/)); see [[Synthetic Data]].

### Inside a Diffusion Transformer

*A DiT is a [[Transformer]] whose layers are modulated by the timestep and the prompt, and whose output is a noise or velocity prediction for every patch.*

Three design points distinguish it from an LLM block:

- **Conditioning by modulation (adaLN).** The timestep embedding (plus a pooled text vector) is mapped to per-layer scale, shift and gate values that modulate each block's normalized activations; DiT found an "adaLN-Zero" variant, which initializes each block as the identity, worked best ([Peebles and Xie](https://arxiv.org/abs/2212.09748)). This is the same zero-init trick discussed in [[Residual Stream and Normalization]]. In large video models these modulation branches are a sizable share of parameters: about 13B of MiniMax H3's 33B base model sit in AdaLN branches, per a secondary report ([NYU RITS, Aug 2026](https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/)).
- **How text enters.** Early DiTs and Wan use **cross-attention** from image tokens to text tokens. SD3's **MMDiT** instead concatenates text and image tokens into one sequence for joint self-attention, but "uses separate weights for the two modalities" (separate projections and MLPs), enabling "a bidirectional flow of information between image and text tokens" ([Esser et al.](https://arxiv.org/abs/2403.03206)).
- **No causal mask.** Every patch attends to every other, so attention is full and bidirectional, which is why [[FlashAttention]], low-bit attention ([[Low-Precision Attention]]) and [[Sparse Attention]] have their biggest wins on video diffusion.

```mermaid
flowchart TB
    subgraph MMDiT block
        direction TB
        TX[Text tokens] --> TA[Text adaLN + QKV]
        IM[Image tokens] --> IA[Image adaLN + QKV]
        TA --> J[Joint attention over the concatenated sequence]
        IA --> J
        J --> TM[Text MLP]
        J --> IMM[Image MLP]
    end
    TS[Timestep + pooled text] -. scale, shift, gate .-> TA
    TS -. scale, shift, gate .-> IA
```

Positions are 2D (images) or 3D (video) rotary embeddings; LTX-2 uses 3D RoPE for video and 1D temporal RoPE for audio ([Lightricks](https://arxiv.org/html/2601.03233)). See [[Positional Encoding]].

### Video - Temporal Compression and Spacetime Patches

*Video only became tractable once VAEs learned to compress time as well as space, because the transformer's token count, and attention's quadratic cost, follow the latent's size.*

Sora's report gave the recipe in words: a network "compressed both temporally and spatially", then "spacetime patches which act as transformer tokens", with "a diffusion transformer" on top ([OpenAI, Feb 2024](https://openai.com/index/video-generation-models-as-world-simulators/)). Wan's paper gives the numbers. Its causal 3D VAE compresses by $4 \times 8 \times 8$ (time × height × width) into 16 channels, keeping the first frame on its own so a single image is a one-frame video:

$$\text{latent} = \Big(1 + \frac{T}{4}\Big) \times \frac{H}{8} \times \frac{W}{8} \times 16, \qquad L = \Big(1 + \frac{T}{4}\Big) \times \frac{H}{16} \times \frac{W}{16}$$

**In plain words:** every four frames become one latent frame (plus the first frame alone), each side shrinks eightfold, and a (1, 2, 2) patch then halves height and width again to give the token count $L$ ([Wan Team, 2025](https://arxiv.org/abs/2503.20314)).

**Worked example (our arithmetic, Wan layout):**

| Clip | Frames $T + 1$ | Latent | Tokens $L$ | Attention pairs $L^2$ |
|---|---|---|---|---|
| 480p (832×480), about 5 s at 16 fps | 81 | 21 × 60 × 104 × 16 | 21 × 30 × 52 = **32,760** | about 1.1 billion |
| 720p (1280×720), same length | 81 | 21 × 90 × 160 × 16 | 21 × 45 × 80 = **75,600** | about 5.7 billion |
| One 1024×1024 image (for comparison) | 1 | 1 × 128 × 128 × 16 | 4,096 | about 17 million |

Going from 480p to 720p multiplies tokens by 2.3x but attention work by about 5.3x, for every one of the dozens of denoising steps. That is the main reason video costs dollars per minute while images cost cents.

Two design details make this work in practice:

- **Causality in time.** Causal 3D convolutions only look at past frames, so long videos can be encoded and decoded in chunks with a feature cache; Wan processes "1+T/4 chunks", each holding at most 4 frames ([Wan Team](https://arxiv.org/abs/2503.20314)). This is what makes clips longer than a GPU's memory possible.
- **Joint image and video training.** Because a single image is a one-frame video in a causal VAE, the same model can train on billions of images and fewer videos ([Wan Team](https://arxiv.org/abs/2503.20314)), the same way [[Multimodal Models]] mix data types.

Long clips are made by generating in windows and conditioning each on the end of the last (extension), by cascades (a base model at low resolution plus an upscaler: MiniMax H3 generates at 768p and regenerates at 2K, per a secondary report, [NYU RITS](https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/)), or by autoregressive frame-by-frame diffusion, which links to [[World Models]].

### Sound With the Picture

*Since mid-2025 the frontier generates audio jointly with video instead of dubbing it afterward, so lips, footsteps and impacts line up.*

The open design that is documented in detail is LTX-2's ([Lightricks, Jan 2026](https://arxiv.org/html/2601.03233)):

- **Two streams, one model.** A larger video stream and a smaller audio stream (the paper describes 14B and 5B in one place and 13B and 3B in another; its Table 1 lists 19B in total, and it doesn't reconcile them) run in parallel and exchange information through **bidirectional audio-video cross-attention** each layer.
- **Shared clock.** Both streams get the same diffusion timestep through cross-modality AdaLN; audio positions use 1D temporal RoPE aligned with the video's time axis.
- **Audio latents.** A causal audio VAE encodes 16 kHz stereo mel-spectrograms into 128-dimensional latents, about 25 per second; a HiFi-GAN vocoder outputs 24 kHz stereo.
- **Trained with flow matching**, like the video stream, and reported at 1.22 s per step versus 22.30 s for Wan 2.2-14B for a 121-frame 720p clip on an H100, "approximately 18× faster" (self-reported).

Closed systems describe the result but not the architecture: Veo 3 "generat[es] all audio natively" while noting that spoken audio, especially short speech, is still "an area of active development" ([Google DeepMind](https://deepmind.google/models/veo)), and Sora 2 generates "background soundscapes, speech, and sound effects" ([OpenAI](https://openai.com/index/sora-2/)). Audio tokenization and codecs are covered in [[Speech and Audio Models]].

### Distillation to a Few Steps

*Distillation trains a student that jumps from noise to image in 1 to 4 steps instead of 50, the main reason image generation went from tens of seconds to well under one.*

| Method | Date | Idea | Reported result | Source |
|---|---|---|---|---|
| Consistency models | Mar 2023 | Train a function that maps any point on a probability-flow ODE trajectory straight to the trajectory's start; by distillation from a diffusion model or trained standalone | One-step FID 3.55 on CIFAR-10 and 6.20 on ImageNet 64×64, then state of the art for one step | [Song et al.](https://arxiv.org/abs/2303.01469) |
| Adversarial Diffusion Distillation (ADD) | Nov 2023 | Score distillation from a teacher plus an adversarial loss from a discriminator built on pretrained image features | SDXL Turbo, 1 to 4 steps: "clearly outperforms" GANs and Latent Consistency Models in one step and "reaches the performance of" SDXL in four | [Sauer et al.](https://arxiv.org/abs/2311.17042) |
| Distribution Matching Distillation (DMD) | Nov 2023 | Train a one-step generator so its output distribution matches the teacher's; the KL gradient is the difference between two score functions, one for real data (the teacher) and one for fake data (a second diffusion model trained on the student's samples) | One step: FID 2.62 on ImageNet 64×64, 11.49 zero-shot on COCO-30k; "20 FPS on modern hardware" in FP16 | [Yin et al.](https://arxiv.org/abs/2311.18828) |

The core DMD update, in plain words: for a student sample $x$, noise it to level $t$, ask the teacher "which way to real images?" ($s_{\text{real}}$) and the fake-score model "which way to the student's own images?" ($s_{\text{fake}}$), and move the student's output along $s_{\text{real}} - s_{\text{fake}}$, the direction that makes it more like real data and less like its own habits ([Yin et al.](https://arxiv.org/abs/2311.18828)).

A straighter (rectified-flow) teacher is easier to distill. The cost is some diversity and fine detail, plus a new distillation run for every base model. Unlike [[Speculative Decoding]], quality is traded, not preserved exactly; the LLM-side counterpart is [[Distillation]].

### One Model That Reads and Draws

*Unified models put image generation inside a language model, so the same weights parse an instruction, reason about it, and draw. The open question is how images should be represented inside that model.*

| Approach | How images are produced | Example | Trade-off |
|---|---|---|---|
| Discrete tokens, next-token | A VQ tokenizer turns the image into codes; the LLM predicts them one by one | DALL-E, Parti, LlamaGen, Emu3 | One loss and one sampler, but slow (thousands of tokens) and quantization loses detail |
| Discrete tokens, next-scale or parallel | Predict coarse-to-fine scales, or many masked tokens at once | VAR, Show-o, Emu3.5 with DiDA | Much faster than raster order; still quantized |
| Continuous patches, diffusion head inside the LLM | Text by next-token loss, image patches by diffusion loss, one Transformer | Transfusion | No quantization loss; two objectives to balance |
| Separate experts, shared attention | Understanding and generation experts (Mixture-of-Transformers) see each other's tokens | BAGEL | Keeps each skill strong; more parameters |
| Decoupled encoders | Semantic encoder for reading, pixel tokenizer for drawing | Janus | Avoids one tokenizer serving two masters |
| LLM plans, diffusion renders | The LLM's hidden states condition a separate diffusion decoder | Many production systems (details rarely published) | Easiest to build; the LLM never "sees" its own pixels during generation |

**Worked example of why order matters (illustrative):** a 256×256 image as 16×16 = 256 VQ tokens takes 256 sequential steps in raster order. VAR's scales of 1, 2, 3, 4, 5, 6, 8, 10, 13 and 16 per side contain about 680 tokens in total but take only 10 sequential steps, each predicting a whole scale in parallel ([Tian et al., 2024](https://arxiv.org/abs/2404.02905)). Emu3.5's DiDA makes the same move inside a native multimodal model and reports "about 20x" faster images ([BAAI, 2025](https://arxiv.org/abs/2510.26583)).

Production models say little about their internals. BFL says FLUX 3 is "jointly trained across those modalities rather than assembling separate image, video and audio models", building on Self-Flow, a flow-matching method that learns representations inside the generator ([VentureBeat, Jul 2026](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/); [BFL, Mar 2026](https://arxiv.org/abs/2603.06507)); Google doesn't say whether Gemini Omni is one network ([Google, May 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/)). The understanding side is in [[Multimodal Models]].

## ***Where It Is Now***
---
*As of December 9, 2026, image generation is dominated by models native to frontier LLMs, video generation is a crowded race where the top fifteen arena entries are close and almost all generate sound, and the strongest open weights trail closed models by a clear margin. OpenAI exited consumer video in 2026 while Google and BFL moved to single "omni" generators.*

### Leaderboards, December 2026

Artificial Analysis runs blind pairwise arenas where people vote between two outputs for the same prompt; the Elo-style scores below were read on Dec 9, 2026. Arena ranks move weekly, and confidence intervals (about ±10 to 14 on the image board) overlap for neighbors.

**Text to image** ([Artificial Analysis](https://artificialanalysis.ai/embed/text-to-image-leaderboard/leaderboard/text-to-image)):

| Rank | Model | Maker | Released | Elo | API price per 1,000 images |
|---|---|---|---|---|---|
| 1 | GPT Image 2.6 Sunburst (max) | OpenAI | Nov 2026 | 1265 | $210.72 |
| 4 | Nano Banana 3 | Google | Dec 2026 | 1215 | $33.60 |
| 5 | MAI-Image-2.7 | Microsoft | Nov 2026 | 1212 | $34.82 |
| 8 | FLUX 3.1 Image (Fast) | Black Forest Labs | Dec 2026 | 1184 | $15.00 |
| 10 | Kling Image 4.0 | Kuaishou | Nov 2026 | 1176 | $63.00 |

The best open-weights image models on the same board are Ming-Image-0.2-Design (1094), H3-Image (1066) and Qwen-Image-2.1 (1046), all well behind ([Artificial Analysis, open weights](https://artificialanalysis.ai/image/leaderboard/text-to-image?open-weights=true)). Makers in the table are inferred from model names.

**Text to video, with audio** ([Artificial Analysis](https://artificialanalysis.ai/video/leaderboard/text-to-video)):

| Rank | Model | Released | Elo | Price per minute |
|---|---|---|---|---|
| 1 | Agnes Video 3.0 Preview | n/a | 1178 | $4.80 |
| 2 | Utopai X | Sep 2026 | 1172 | No API |
| 3 | Wan 3.0 (Alibaba) | Aug 2026 | 1172 | $12.00 |
| 4 | MiniMax H3 (768p) | Jul 2026 | 1163 | $4.80 |
| 6 | Dreamina Seedance 2.5 (ByteDance) | Jul 2026 | 1151 | $34.12 |
| 7 | FLUX 3 Max (BFL) | Oct 2026 | 1151 | $8.70 |
| 8 | Gemini Omni Flash 1.2 (Google) | Nov 2026 | 1150 | $6.26 |
| 12 | Kling 4.0 (Kuaishou) | Oct 2026 | 1143 | $12.60 |

The image board has a clear leader, 50 points above the best non-OpenAI model; the video board's top 15 span only 45 points (1178 to 1133), so ranks among the leaders are within noise. Price doesn't track rank: similarly ranked video models differ about 7x ($4.80 to $34.12 a minute).

### What Shipped in 2026

| Date | Release | What's new | Source |
|---|---|---|---|
| Jan 2026 | LTX-2 (Lightricks) | Open joint audio-video model, up to 20 s | [Lightricks](https://arxiv.org/html/2601.03233) |
| Feb 26, 2026 | Nano Banana 2 (Gemini 3.1 Flash Image) | Pro-level image quality at Flash speed | [Google](https://blog.google/innovation-and-ai/technology/ai/nano-banana-2/) |
| Feb 12, 2026 | Seedance 2.0 (ByteDance) | "Unified multimodal audio-video joint generation architecture"; text plus up to 9 images, 3 videos and 3 audio clips; 15 s multi-shot output | [ByteDance Seed](https://seed.bytedance.com/en/blog/seedance-2-0-official-launch) |
| Mar 6, 2026 | Self-Flow (Esser, Rombach et al.) | Self-supervised flow matching: different noise levels on different tokens force the generator to learn semantic representations itself; claims better image, video and audio generation; BFL's basis for FLUX 3 per VentureBeat | [arXiv](https://arxiv.org/abs/2603.06507) |
| Apr 21, 2026 | gpt-image-2 / ChatGPT Images 2.0 (OpenAI) | A "thinking mode" with reasoning models that can research, transform inputs and check its own work; up to 2K; better multilingual text | [OpenAI forum](https://community.openai.com/t/introducing-gpt-image-2-available-today-in-the-api-and-codex/1379479) |
| Apr 26, 2026 | Sora app closed | "The Sora web and app experiences were discontinued on April 26, 2026"; API on Sep 24; no reason given | [OpenAI Help](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation) |
| May 19, 2026 | Gemini Omni (Google) | "Anything from any input — starting with video"; multi-turn editing; SynthID on every video | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/) |
| Jul 23, 2026 | FLUX 3 (BFL) | One jointly trained model for images, 20 s video with audio, and robot actions; open Dev version promised | [VentureBeat](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/) |
| Aug 3, 2026 | MiniMax H3 weights | 33B base; 4 to 15 s up to 2K, 24 fps, 32 kHz stereo audio (secondary report) | [NYU RITS](https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/) |
| Aug 24, 2026 | Wan 3.0 (Alibaba) | 30 s at up to 1080p from text, image, audio, video or documents; closed weights (secondary report) | [TNW](https://thenextweb.com/news/alibaba-wan3-video-model-after-share-sale) |
| Nov 4, 2026 | Images 2.6 (OpenAI) | Sunburst and Flare models, about 50% faster, animated GIFs, a `complexity` setting for layout planning; "about 4 billion images a week" (self-reported) | [OpenAI](https://openai.com/ja-JP/index/introducing-images-2-6/) |
| Nov 5, 2026 | Gemini Omni 1.2 Flash (Google) | 3 to 15 s clips, better lip-sync and multi-speaker dialogue, $0.07 per second at 720p (30% below 1.1) | [Google](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/) |

The patterns:

- **Image generation is an LLM feature.** The top of the image board is GPT Image, Nano Banana (Gemini) and MAI-Image, all tied to frontier language models; the selling points are text rendering, editing by conversation and layout planning, which come from the language side. Standalone diffusion labs compete on price and speed (FLUX 3.1 Fast at $15 per 1,000 images versus $210.72).
- **Video means video with audio.** The main Artificial Analysis video board is now the with-audio board, and every 2026 flagship above generates sound.
- **Omni generators.** Gemini Omni and FLUX 3 both pitch one model for several output types, and both connect generation to simulation and action, the same direction as Sora 2's world-simulator framing ([OpenAI](https://openai.com/index/sora-2/)); see [[World Models]].
- **OpenAI left consumer video.** It ended the Sora app and API within a year of Sora 2 and focused on images inside ChatGPT ([OpenAI Help](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)).

### Open Weights

The strongest open video models are Wan 2.1 and 2.2 (Alibaba, 2025), HunyuanVideo (Tencent, Dec 2024), LTX-2 (Lightricks, Jan 2026, with audio) and MiniMax H3 (Aug 2026, 33B with audio), and unified open models include BAGEL, Emu3.5 and HunyuanImage 3.0 ([Wan Team](https://arxiv.org/abs/2503.20314); [Tencent](https://arxiv.org/abs/2412.03603); [Lightricks](https://arxiv.org/html/2601.03233); [NYU RITS](https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/)). Newer video weights increasingly come with **geographic carve-outs** (H3 excludes the EU, UK, South Korea and US) and **revenue thresholds** rather than standard open-source licenses, and the newest Wan flagship stayed closed. Running them locally leans on [[Quantization]] and [[Low-Precision Attention]].

## ***Trade-offs & Open Problems***
---
*Video is still expensive, long clips still drift, automatic metrics still disagree with people, and provenance tools only work where vendors cooperate. Legal questions about training data are being decided case by case.*

| Choice | Option A | Option B | What decides it |
|---|---|---|---|
| Generator | Diffusion / flow (parallel refinement) | Autoregressive tokens | Diffusion leads on quality per FLOP; autoregressive shares an LLM's weights and reasoning |
| Latent channels | 4 (easier to model) | 16 or more (better reconstruction) | Model size: larger models can use richer latents ([Esser et al.](https://arxiv.org/abs/2403.03206)) |
| Steps | 20 to 50 with CFG | 1 to 4 distilled | Latency and cost vs diversity and fine detail |
| Text conditioning | Cross-attention | Joint attention (MMDiT) | Prompt adherence vs compute; joint attention grows the sequence |
| Audio | Generated jointly | Dubbed afterward | Sync quality vs modularity |
| Release | Closed API | Open weights with restrictions | Control and safety vs ecosystem |

### Cost per Second of Video

$$\text{cost per second} = \frac{\text{price per minute}}{60}$$

**Worked example (Dec 2026 list prices from [Artificial Analysis](https://artificialanalysis.ai/video/leaderboard/text-to-video), our arithmetic):** MiniMax H3 at $4.80 a minute is $0.08 a second, so a 10-second clip costs $0.80; Seedance 2.5 at $34.12 a minute is about $0.57 a second, $5.69 for the same clip. A 30-second ad with 10 takes per shot at the higher price would be about $170 in generation alone. Google lists Gemini Omni 1.2 Flash at $0.07 a second for 720p ([Google, Nov 2026](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/)). Compare images: GPT Image 2.6 at $210.72 per 1,000 is about $0.21 an image, FLUX 3.1 Fast $0.015.

Underneath, the cost comes from token count times steps: the [[#Video - Temporal Compression and Spacetime Patches|720p example]] has 75,600 tokens per step. The levers are better compression in the VAE, fewer steps ([[#Distillation to a Few Steps|distillation]]), cheaper attention ([[Sparse Attention]], [[Low-Precision Attention]], [[FlashAttention]]), cascades that generate small and upscale, and serving tricks such as caching features across adjacent steps. The hardware side is in [[AI Accelerators]].

### Temporal Consistency

The hardest visible failure is drift: a character's face or clothing changes between shots, objects appear or vanish, physics breaks. Sora's report already listed failures to "model the physics of many basic interactions, like glass shattering" and "incoherence in long videos" ([OpenAI, Feb 2024](https://openai.com/index/video-generation-models-as-world-simulators/)); Sora 2's own example of progress was a basketball that rebounds instead of teleporting into the hoop ([OpenAI, Sep 2025](https://openai.com/index/sora-2/)). Current mitigations:

- **Longer single-pass windows** (Wan 3.0: 30 s, reported by [TNW](https://thenextweb.com/news/alibaba-wan3-video-model-after-share-sale); FLUX 3: 20 s), so fewer seams.
- **Reference conditioning:** Veo 3.1's "ingredients to video", first-and-last-frame control and scene extension condition a clip on supplied images or earlier footage ([Google DeepMind](https://deepmind.google/models/veo)).
- **Conversational editing** that keeps "characters, physics, and scene continuity" across edits ([Google, Gemini Omni](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/)).

Minute-long, multi-shot consistency is still not solved; BFL's claim of several-minute sequences by chaining clips came with no evidence in the launch coverage ([VentureBeat](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/)).

### Evaluation

| Metric | What it measures | Formula or method | Known weakness |
|---|---|---|---|
| **FID** | Distance between the feature statistics of generated and real images | Fréchet distance between two Gaussians fitted to Inception features ([Heusel et al., 2017](https://arxiv.org/abs/1706.08500)) | Ignores the prompt; biased by sample size; Inception features miss what people notice |
| **CLIP score** | Does the image match its caption? | Cosine similarity of CLIP image and text embeddings ([Hessel et al., 2021](https://arxiv.org/abs/2104.08718)) | Saturates; CLIP misses counting, spatial relations and text in images |
| **Human arenas** | Which of two outputs people prefer for the same prompt | Pairwise votes turned into Elo ([Artificial Analysis](https://artificialanalysis.ai/video/leaderboard/text-to-video)) | Voters favor striking images; prompts and voters vary; prices and versions change fast |

$$\text{FID} = \lVert \mu_r - \mu_g \rVert^2 + \operatorname{Tr}\!\Big(\Sigma_r + \Sigma_g - 2\big(\Sigma_r \Sigma_g\big)^{1/2}\Big)$$

**In plain words:** embed many real and many generated images with an Inception network, fit a Gaussian to each set, and measure how far apart the means are plus how different the spreads are. Lower is better; 0 means identical statistics.

**Small example (illustrative, 1-D features):** real features have mean 0 and variance 1; generated have mean 0.5 and variance 0.25. FID $= 0.5^2 + (1 + 0.25 - 2\sqrt{0.25}) = 0.25 + 0.25 = 0.5$. Shifting the mean and shrinking the spread (less diversity) both add to the score.

Arenas have become the reference because FID and CLIP score stopped separating strong models; the general problems with leaderboards (contamination, prompt selection, vote gaming) are discussed in [[LLM Evaluation and Benchmarks]].

### Provenance and Watermarks

Two complementary mechanisms are now standard at large vendors:

- **Invisible watermarks** embedded in the pixels or audio. Google marks every Veo and Gemini Omni video with SynthID ("All videos created with Omni include our imperceptible SynthID digital watermark") and lets users check content in the Gemini app, Chrome and Search ([Google, May 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/); [Google DeepMind](https://deepmind.google/models/veo)). Google's SynthID Detector portal (May 2025) checks uploaded images, audio, video and text; by then "over 10 billion pieces of content" had been watermarked ([Google](https://blog.google/technology/ai/google-synthid-ai-content-detector/)).
- **Signed metadata (C2PA Content Credentials)**: a cryptographically signed manifest saying which tool made or edited the file. OpenAI attaches C2PA metadata to all GPT-4o images ([OpenAI, Mar 2025](https://openai.com/index/introducing-4o-image-generation/)), and Google pairs SynthID with C2PA for Nano Banana 2, noting its SynthID check in the Gemini app had been used over 20 million times ([Google, Feb 2026](https://blog.google/innovation-and-ai/technology/ai/nano-banana-2/)). Metadata is easy to strip by re-encoding or screenshotting, which is why vendors pair it with watermarks.

Limits: a watermark only identifies content from vendors that embed it, open-weights models can be run without one, and detectors give probabilities, not proof. Video avatars of real people raise the stakes: Sora 2's "characters" feature required a recorded verification and let people revoke use of their likeness ([OpenAI](https://openai.com/index/sora-2/)).

### Copyright, as Sourced Facts

Only what courts or official sources have stated:

- **UK, Getty Images v Stability AI (judgment Nov 4, 2025):** Getty abandoned its primary training claim late in the trial, citing "evidential weaknesses and jurisdictional hurdles", so the court made no ruling on where training happened. The secondary-infringement claim failed: a model "may in principle constitute an 'article'", but Stable Diffusion "did not embody any infringing copies of Getty works". Getty won narrow trademark findings for watermarks in outputs of v1.x and v2.1 models, none for later models. Stability was granted leave to appeal the secondary-infringement point on Dec 17, 2025 ([CMS case tracker](https://cms.law/en/int/publication/artificial-intelligence-and-copyright-case-tracker/united-kingdom-getty-images-us-inc-ors-v-stability-ai-ltd)).
- **Memorization checks:** Google says Veo outputs "undergo safety evaluations and checks for memorized content" ([Google DeepMind](https://deepmind.google/models/veo)), an acknowledgment that diffusion models can reproduce training images.

### Open Problems

- **Long-horizon consistency** across minutes and shots, without seams.
- **Cost:** about $0.08 to $0.57 per second of generated video at list prices in Dec 2026; real-time interactive generation needs another order of magnitude.
- **Unified models that keep both skills:** generation inside an LLM helps text rendering and instruction following, but the best open unified models still trail closed ones on the arenas ([Artificial Analysis](https://artificialanalysis.ai/image/leaderboard/text-to-image?open-weights=true)).
- **Evaluation:** no automatic metric tracks human preference for video with audio; arenas are expensive and gameable.
- **Physics and causality:** whether video models learn usable world models or just plausible pixels is open; see [[World Models]].
- **Provenance at scale:** watermarking only covers cooperating vendors, and open weights sidestep it.
- **Training data and rights:** licensing, opt-outs and lawsuits shape what data video models can use; see [[Pretraining Data]].

## ***Resources***
---
*Papers and posts behind this note, grouped by what they explain. Lab reports and vendor posts are self-reported; secondary news sources are marked.*

**Foundations**
- [Generative Adversarial Networks](https://arxiv.org/abs/1406.2661): Goodfellow et al., Jun 2014.
- [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114): Kingma and Welling, Dec 2013.
- [Generative Modeling by Estimating Gradients of the Data Distribution](https://arxiv.org/abs/1907.05600): Song and Ermon, Jul 2019.
- [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239): Ho, Jain and Abbeel, Jun 2020.
- [Score-Based Generative Modeling through SDEs](https://arxiv.org/abs/2011.13456): Song et al., Nov 2020.
- [Diffusion Models Beat GANs on Image Synthesis](https://arxiv.org/abs/2105.05233): Dhariwal and Nichol, May 2021.
- [High-Resolution Image Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2112.10752): Rombach et al., Dec 2021.
- [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598): Ho and Salimans, Jul 2022.
- [Flow Straight and Fast (Rectified Flow)](https://arxiv.org/abs/2209.03003): Liu, Gong and Liu, Sep 2022.
- [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747): Lipman et al., Oct 2022.

**Text-to-image lineage**
- [Zero-Shot Text-to-Image Generation (DALL-E)](https://arxiv.org/abs/2102.12092): Ramesh et al., Feb 2021.
- [GLIDE](https://arxiv.org/abs/2112.10741): Nichol et al., Dec 2021.
- [Hierarchical Text-Conditional Image Generation with CLIP Latents (DALL-E 2)](https://arxiv.org/abs/2204.06125): Ramesh et al., Apr 2022.
- [Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding (Imagen)](https://arxiv.org/abs/2205.11487): Saharia et al., May 2022.
- [Scaling Autoregressive Models for Content-Rich Text-to-Image Generation (Parti)](https://arxiv.org/abs/2206.10789): Yu et al., Jun 2022.
- [Scalable Diffusion Models with Transformers (DiT)](https://arxiv.org/abs/2212.09748): Peebles and Xie, Dec 2022.
- [Scaling Rectified Flow Transformers for High-Resolution Image Synthesis (SD3)](https://arxiv.org/abs/2403.03206): Esser et al., Mar 2024.
- [Introducing 4o Image Generation](https://openai.com/index/introducing-4o-image-generation/): OpenAI, Mar 2025.
- [Announcing Black Forest Labs (FLUX.1)](https://bfl.ai/announcing-black-forest-labs/): Black Forest Labs, Aug 2024.

**Video**
- [Video generation models as world simulators (Sora)](https://openai.com/index/video-generation-models-as-world-simulators/): OpenAI, Feb 2024.
- [Movie Gen: A Cast of Media Foundation Models](https://arxiv.org/abs/2410.13720): Meta, Oct 2024.
- [HunyuanVideo](https://arxiv.org/abs/2412.03603): Tencent, Dec 2024.
- [Wan: Open and Advanced Large-Scale Video Generative Models](https://arxiv.org/abs/2503.20314): Wan Team (Alibaba), Mar 2025. Best public description of a video VAE and DiT.
- [Veo](https://deepmind.google/models/veo): Google DeepMind model page, read Dec 2026.
- [Sora 2](https://openai.com/index/sora-2/): OpenAI, Sep 2025.
- [LTX-2: Efficient Joint Audio-Visual Foundation Model](https://arxiv.org/html/2601.03233): Lightricks, Jan 2026.

**Few-step generation**
- [Consistency Models](https://arxiv.org/abs/2303.01469): Song et al., Mar 2023.
- [Adversarial Diffusion Distillation](https://arxiv.org/abs/2311.17042): Sauer et al., Nov 2023.
- [One-step Diffusion with Distribution Matching Distillation](https://arxiv.org/abs/2311.18828): Yin et al., Nov 2023.

**Autoregressive and unified**
- [Visual Autoregressive Modeling (VAR)](https://arxiv.org/abs/2404.02905): Tian et al., Apr 2024.
- [Autoregressive Model Beats Diffusion (LlamaGen)](https://arxiv.org/abs/2406.06525): Sun et al., Jun 2024.
- [Transfusion](https://arxiv.org/abs/2408.11039): Zhou et al., Aug 2024.
- [Show-o](https://arxiv.org/abs/2408.12528): Xie et al., Aug 2024.
- [Emu3: Next-Token Prediction is All You Need](https://arxiv.org/abs/2409.18869): BAAI, Sep 2024.
- [Janus](https://arxiv.org/abs/2410.13848): DeepSeek, Oct 2024.
- [Emerging Properties in Unified Multimodal Pretraining (BAGEL)](https://arxiv.org/abs/2505.14683): ByteDance Seed, May 2025.
- [HunyuanImage 3.0 Technical Report](https://arxiv.org/abs/2509.23951): Tencent, Sep 2025.
- [Emu3.5: Native Multimodal Models are World Learners](https://arxiv.org/abs/2510.26583): BAAI, Oct 2025.
- [Self-Flow](https://arxiv.org/abs/2603.06507): Chefer, Esser, Rombach et al., Mar 2026 (BFL's method per VentureBeat).

**Where it is now**
- [Artificial Analysis text-to-video arena](https://artificialanalysis.ai/video/leaderboard/text-to-video) and [text-to-image arena](https://artificialanalysis.ai/embed/text-to-image-leaderboard/leaderboard/text-to-image) ([open weights view](https://artificialanalysis.ai/image/leaderboard/text-to-image?open-weights=true)): read Dec 9, 2026.
- [Introducing Gemini Omni](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni/): Google, May 2026.
- [Gemini Omni 1.2 Flash](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/): Google, Nov 2026.
- [Introducing gpt-image-2](https://community.openai.com/t/introducing-gpt-image-2-available-today-in-the-api-and-codex/1379479): OpenAI developer forum, Apr 2026.
- [Nano Banana 2](https://blog.google/innovation-and-ai/technology/ai/nano-banana-2/): Google, Feb 2026.
- [Seedance 2.0 Official Launch](https://seed.bytedance.com/en/blog/seedance-2-0-official-launch): ByteDance Seed, Feb 2026.
- [Introducing Images 2.6](https://openai.com/ja-JP/index/introducing-images-2-6/): OpenAI, Nov 2026 (Japanese page).
- [What to know about the Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation): OpenAI Help Center, 2026.
- [Black Forest Labs launches FLUX 3](https://venturebeat.com/ai/black-forest-labs-launches-flux-3-capable-of-generating-images-and-20-second-video-with-audio-but-in-limited-release-to-start/): VentureBeat, Jul 2026 (secondary).
- [Alibaba launches Wan3.0](https://thenextweb.com/news/alibaba-wan3-video-model-after-share-sale): The Next Web, Aug 2026 (secondary).
- [MiniMax ships H3 weights](https://rits.shanghai.nyu.edu/ai/minimax-ships-h3-weights-with-the-us-and-eu-excluded/): NYU Shanghai RITS news digest, Aug 2026 (secondary).

**Evaluation and provenance**
- [GANs Trained by a Two Time-Scale Update Rule (FID)](https://arxiv.org/abs/1706.08500): Heusel et al., Jun 2017.
- [CLIPScore](https://arxiv.org/abs/2104.08718): Hessel et al., Apr 2021.
- [SynthID Detector](https://blog.google/technology/ai/google-synthid-ai-content-detector/): Google, May 2025.
- [Getty Images v Stability AI case tracker](https://cms.law/en/int/publication/artificial-intelligence-and-copyright-case-tracker/united-kingdom-getty-images-us-inc-ors-v-stability-ai-ltd): CMS law firm (secondary).

## ***Related Notes***
---
*The building blocks of image and video generators, the systems work that makes them affordable, and the neighboring generative and multimodal topics.*

- [[Transformer]] — The denoiser in DiT, MMDiT and every video model since Sora.
- [[Attention]] — Full bidirectional attention over image and spacetime patches; joint text-image attention in MMDiT.
- [[Multimodal Models]] — The understanding side of the same unified models, and Transfusion.
- [[Diffusion Language Models]] — Diffusion over discrete text, and how masking replaces Gaussian noise.
- [[Vision Encoders and Contrastive Pretraining]] — CLIP and SigLIP, the text encoders and the bridge DALL-E 2 used.
- [[Video Understanding and Visual Token Compression]] — The reading-side counterpart of video VAEs and spacetime patches.
- [[Speech and Audio Models]] — Audio codecs and speech generation behind video with sound.
- [[World Models]] — Video generators as simulators, Sora 2's framing and FLUX 3's action prediction.
- [[Distillation]] — Knowledge distillation for LLMs; consistency, adversarial and distribution-matching distillation here.
- [[Quantization]] — Running large video DiTs on smaller GPUs.
- [[FlashAttention]] — The attention kernel under long spacetime sequences.
- [[Low-Precision Attention]] — 8-bit and 4-bit attention, first adopted for video diffusion.
- [[Sparse Attention]] — Cutting the quadratic cost of tens of thousands of video tokens.
- [[Positional Encoding]] — 2D and 3D RoPE for patches, frames and audio.
- [[Scaling Laws]] — DiT's Gflops-versus-FID trend and SD3's predictable scaling.
- [[Synthetic Data]] — Recaptioned training sets from DALL-E 3 and Sora onward.
- [[Pretraining Data]] — Image and video data sourcing, filtering and licensing.
- [[LLM Evaluation and Benchmarks]] — Arena-style evaluation and its pitfalls.
