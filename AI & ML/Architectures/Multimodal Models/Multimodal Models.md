---
tags:
  - ai-ml
  - architectures
  - multimodal
  - vision
  - audio
status: draft
sources:
  - https://arxiv.org/abs/2010.11929
  - https://arxiv.org/abs/2103.00020
  - https://arxiv.org/abs/2204.14198
  - https://arxiv.org/abs/2212.04356
  - https://arxiv.org/abs/2301.12597
  - https://arxiv.org/abs/2303.15343
  - https://arxiv.org/abs/2304.08485
  - https://arxiv.org/abs/2307.06304
  - https://www.adept.ai/blog/fuyu-8b
  - https://openai.com/index/hello-gpt-4o/
  - https://arxiv.org/abs/2405.09818
  - https://arxiv.org/abs/2407.21783
  - https://arxiv.org/abs/2408.11039
  - https://arxiv.org/abs/2409.12191
  - https://arxiv.org/abs/2410.00037
  - https://magazine.sebastianraschka.com/p/understanding-multimodal-llms
  - https://arxiv.org/abs/2502.14786
  - https://ai.meta.com/blog/llama-4-multimodal-intelligence/
  - https://arxiv.org/abs/2504.07951
  - https://arxiv.org/abs/2509.17765
  - https://arxiv.org/abs/2510.18234
  - https://arxiv.org/abs/2511.21631
  - https://arxiv.org/pdf/2601.03714
  - https://arxiv.org/html/2602.02276
  - https://www.alibabacloud.com/blog/qwen-3-5-towards-native-multimodal-agents_602894
  - https://arxiv.org/html/2602.15950
  - https://en.wikipedia.org/wiki/Gemma_(language_model)
  - https://arxiv.org/abs/2604.10039
  - https://arxiv.org/abs/2604.15804
  - https://arxiv.org/html/2605.25343v1
  - https://aistudio.google.com/docs/media-resolution
  - https://www.liquid.ai/blog/lfm3
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#An Image Is a Sequence of Patches|An Image Is a Sequence of Patches]]
    - [[#Teaching Pixels and Words a Shared Space|Teaching Pixels and Words a Shared Space]]
    - [[#Sound as Tokens|Sound as Tokens]]
    - [[#What "Early Fusion" Means Depends on Who Says It|What "Early Fusion" Means Depends on Who Says It]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From Pixels to Tokens - the Token Budget|From Pixels to Tokens - the Token Budget]]
    - [[#The Contrastive Objective - CLIP and SigLIP|The Contrastive Objective - CLIP and SigLIP]]
    - [[#Four Ways to Wire Vision Into a Language Model|Four Ways to Wire Vision Into a Language Model]]
    - [[#Positions for Images and Video|Positions for Images and Video]]
    - [[#Audio In and Audio Out|Audio In and Audio Out]]
    - [[#Generating Images - Discrete Tokens or Diffusion|Generating Images - Discrete Tokens or Diffusion]]
    - [[#Training Recipes - Bolt-On or Native|Training Recipes - Bolt-On or Native]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#What Shipped in 2025 and 2026|What Shipped in 2025 and 2026]]
    - [[#What Vision Tokens Cost|What Vision Tokens Cost]]
    - [[#Seeing Is Still the Weak Link|Seeing Is Still the Weak Link]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A multimodal model turns images, video and audio into vectors that live in the same space as text token embeddings, then lets one [[Transformer]] attend over all of them. The big design choices are how a picture or a sound becomes tokens, where those tokens enter the language model, and whether the model learns them from the first day of pretraining or has them bolted on afterwards.*

- **The core trick:** cut an image into fixed-size patches, embed each patch like a word, and feed the sequence to a Transformer ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)). Audio is cut into short frames the same way, either as continuous features or as discrete codec tokens ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)).
- **The lineage:** separate vision models (ViT, CLIP) were first bridged into frozen language models with cross-attention (Flamingo, 2022) or a small projector (LLaVA, 2023), then trained together from scratch with text ("native" models: Chameleon, GPT-4o, Llama 4, Qwen3.5), and audio went from a pipeline of three models to one end-to-end model ([OpenAI, May 2024](https://openai.com/index/hello-gpt-4o/)).
- **The settled question:** a 457-model study found "no inherent advantage" for bolting a pretrained encoder on (late fusion) over feeding raw patches into one network (early fusion), and that [[Mixture of Experts]] helps because experts specialize by modality ([Shukor et al., 2025](https://arxiv.org/abs/2504.07951)).
- **Where it is now (Dec 2026):** nearly every frontier model is multimodal by default. Most still keep a SigLIP-style vision encoder but train it jointly with the language model on trillions of mixed tokens (Kimi K2.5: about 15T vision-text tokens, [Moonshot, 2026](https://arxiv.org/html/2602.02276)); omni models such as Qwen3.5-Omni hear, see and speak in one system ([Qwen, Apr 2026](https://arxiv.org/abs/2604.15804)). The weak link is still perception: three frontier assistants that transcribe a text grid at about 63 to 84% F1 fall to about 29 to 39% F1 when the same grid is drawn as filled squares ([Levental, Feb 2026](https://arxiv.org/html/2602.15950)).

## ***The Problem***
---
*A language model only understands sequences of token embeddings. Pictures, video and sound are huge, continuous signals with structure in two or three dimensions, so the job is to compress them into a short sequence of vectors the language model can use, without throwing away the detail a question might need.*

| Signal | Raw size | What has to survive | What goes wrong if you compress badly |
|---|---|---|---|
| Image | A 1024×1024 RGB photo is about 3 million numbers | Objects, layout, small text, counts | The model guesses from context instead of looking; OCR and counting fail |
| Video | 30 frames a second, each an image | Motion, order, when things happen | Token count explodes; long videos don't fit in [[Long Context\|context]] |
| Speech | 24,000 samples a second ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)) | Words, plus tone, speaker and timing | A transcribe-then-read pipeline "can't directly observe tone, multiple speakers, or background noises" ([OpenAI, May 2024](https://openai.com/index/hello-gpt-4o/)) |

Three pressures pull against each other:

- **Fidelity vs cost:** more tokens per image keep more detail but grow [[Attention]] cost and the [[KV Cache]], and leave less room for text.
- **Reuse vs integration:** reusing a strong pretrained image encoder and language model is cheap, but the two were never trained to work together, so the bridge between them becomes the bottleneck.
- **New skills vs old ones:** adding images or audio must not make the model worse at text, which is still most of what people use it for.

## ***Foundations***
---
*Four ideas carry the field: images become sequences of patch tokens, contrastive training aligns those patches with words, audio becomes either continuous frames or discrete codec tokens, and "fusion" names where the modalities first meet.*

### An Image Is a Sequence of Patches

The Vision Transformer (ViT) showed that convolutions are not required: "a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks" ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)). The recipe:

1. Cut the image into a grid of $p \times p$ pixel patches (the paper's title gives 16×16).
2. Flatten each patch and project it with one learned linear layer to a vector of width $d$. This is the image version of a token embedding ([[Tokenization and Embeddings]]).
3. Add position information so the model knows where each patch sits ([[Positional Encoding]]).
4. Run a standard Transformer encoder over the patch sequence.

Two later refinements matter for today's models. **Native resolution:** NaViT packs patches from images of any size and aspect ratio into one training sequence instead of resizing everything to a square, so the number of tokens follows the image ([Dehghani et al., 2023](https://arxiv.org/abs/2307.06304)). **Token merging:** most language-facing encoders merge neighboring patches (usually 2×2) into one token after the ViT, which cuts the sequence by four ([Qwen2-VL, 2024](https://arxiv.org/abs/2409.12191)).

### Teaching Pixels and Words a Shared Space

A ViT trained only on image labels knows about a thousand categories. CLIP instead trained an image encoder and a text encoder together on 400 million image-caption pairs from the web, with the task of "predicting which caption goes with which image" ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)). The result is an encoder whose outputs already line up with language, which zero-shot matched the original ResNet-50 on ImageNet without seeing any of its 1.28 million training images. SigLIP swapped CLIP's batch-wide softmax for an independent yes-or-no score per pair, which is cheaper and works at both small and huge batches ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)); SigLIP 2 added captioning, self-distillation, masked prediction and native-aspect-ratio variants ([Tschannen et al., 2025](https://arxiv.org/abs/2502.14786)). The formulas are in [[#The Contrastive Objective - CLIP and SigLIP|How It Works]]; the losses, data, scaling and self-supervised alternatives are covered in depth in [[Vision Encoders and Contrastive Pretraining]].

This is why the vision encoder in most 2026 models is a SigLIP descendant: Qwen3-VL defaults to SigLIP2-SO400M ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)), Kimi K2.5's MoonViT-3D is initialized from SigLIP-SO-400M ([Moonshot, 2026](https://arxiv.org/html/2602.02276)), and Gemma 3 uses a SigLIP encoder ([Wikipedia](https://en.wikipedia.org/wiki/Gemma_(language_model))).

### Sound as Tokens

There are two ways to turn audio into tokens, and models often use both, one for listening and one for speaking:

| Kind | How it works | Good for | Example |
|---|---|---|---|
| **Continuous features** | A spectrogram goes through an audio encoder; its output vectors are projected into the language model, like image patches | Understanding speech and sound | Whisper's encoder, trained on 680,000 hours of weakly labeled audio ([Radford et al., 2022](https://arxiv.org/abs/2212.04356)) |
| **Discrete codec tokens** | A neural codec compresses audio into integer codes from a few codebooks per short frame; a decoder turns codes back into sound | Generating speech token by token | Mimi: 12.5 frames per second, 8 codebooks of 2,048 entries, 1.1 kbps ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)) |

Discrete codecs make speech look like text to the model: it predicts the next code exactly as it predicts the next word. The catch is that a codec spends many tokens per second of audio, which is why the codecs stack several small codebooks per frame (see [[#Audio In and Audio Out|Audio In and Audio Out]]).

### What "Early Fusion" Means Depends on Who Says It

The same words are used for three different designs, so read each paper's definition before comparing claims.

| Term as used by | "Early fusion" means | Example |
|---|---|---|
| Architecture papers ([Shukor et al., 2025](https://arxiv.org/abs/2504.07951); [Tencent roadmap, 2026](https://arxiv.org/html/2605.25343v1)) | No separate image encoder: raw patches or discrete image tokens go straight into the one Transformer | Fuyu, Chameleon, Transfusion |
| Lab announcements ([Meta, Apr 2025](https://ai.meta.com/blog/llama-4-multimodal-intelligence/); [Qwen, Feb 2026](https://www.alibabacloud.com/blog/qwen-3-5-towards-native-multimodal-agents_602894)) | Vision tokens join text tokens in the same backbone during pretraining, even if a ViT encoder produces them | Llama 4, Qwen3.5 |
| Training-schedule studies ([Moonshot, 2026](https://arxiv.org/html/2602.02276)) | Vision data is mixed in from the start of joint pretraining rather than late | Kimi K2.5 |

The 2026 roadmap adds a middle category, **mid-fusion**: separate encoders whose features are injected into intermediate layers of the language model, where modality boundaries stay explicit. It puts Qwen3-VL and Kimi K2.5 there, even though Kimi K2.5 calls itself natively multimodal ([Tencent roadmap, 2026](https://arxiv.org/html/2605.25343v1)).

## ***How We Got Here***
---
*Vision went from its own models, to vision models bridged into frozen language models, to one model trained on everything from the start. Audio followed two years behind, from a three-model pipeline to a single network that listens and talks at once.*

```mermaid
timeline
    title Multimodal models
    section Separate encoders
        2020 : ViT - images as patch sequences (Oct)
        2021 : CLIP - 400M image-caption pairs (Feb)
    section Bridges into frozen LLMs
        2022 : Flamingo - gated cross-attention (Apr) : Whisper - 680K hours of speech (Dec)
        2023 : BLIP-2 Q-Former (Jan) : SigLIP (Mar) : LLaVA projector (Apr) : NaViT (Jul) : Fuyu - no encoder (Oct)
    section Native and omni
        2024 : GPT-4o end-to-end voice (May) : Chameleon early fusion (May) : Transfusion (Aug) : Qwen2-VL M-RoPE (Sep) : Moshi full-duplex (Sep)
        2025 : SigLIP 2 (Feb) : Llama 4 (Apr) : NMM scaling laws (Apr) : Qwen3-Omni (Sep) : Qwen3-VL DeepStack (Nov)
        2026 : Kimi K2.5 and Qwen3.5 (Feb) : Gemma 4 and Qwen3.5-Omni (Apr) : LFM3 small omni (Oct)
```

| Step | What changed | Why it was needed | Source |
|---|---|---|---|
| ViT (Oct 2020) | Images as sequences of patch tokens | Gave vision and language the same architecture | [Dosovitskiy et al.](https://arxiv.org/abs/2010.11929) |
| CLIP (Feb 2021) | Contrastive training on web captions | Image features that already line up with words | [Radford et al.](https://arxiv.org/abs/2103.00020) |
| Flamingo (Apr 2022) | Frozen NFNet image encoder and frozen 70B Chinchilla, joined by a Perceiver Resampler (64 visual tokens per image) and new gated cross-attention layers whose tanh gates start at 0 | Reuse two strong frozen models without hurting the language model on day one; interleaved image-text web pages (M3W, about 43M pages) taught few-shot use | [Alayrac et al.](https://arxiv.org/abs/2204.14198) |
| BLIP-2 (Jan 2023) | A small Querying Transformer between frozen encoder and frozen LLM | Beat Flamingo-80B by 8.7% on zero-shot VQAv2 with 54x fewer trainable parameters | [Li et al.](https://arxiv.org/abs/2301.12597) |
| LLaVA (Apr 2023) | CLIP ViT-L/14 plus one linear layer into Vicuna; train the layer on 595K captions, then fine-tune with 158K GPT-4-written instruction examples | Showed a trivial bridge works if the instruction data is good; made open vision chat models cheap | [Liu et al.](https://arxiv.org/abs/2304.08485) |
| Fuyu (Oct 2023) | "There is no image encoder": patches projected straight into the first decoder layer, with an image-newline token between rows | Any resolution, one network, simpler serving | [Adept](https://www.adept.ai/blog/fuyu-8b) |
| GPT-4o (May 2024) | "A single new model end-to-end across text, vision, and audio"; replies to audio in 232 to 320 ms, versus 2.8 to 5.4 s for the old three-model voice pipeline | The pipeline lost tone, speakers and background sound | [OpenAI](https://openai.com/index/hello-gpt-4o/) |
| Chameleon (May 2024) | Images as discrete tokens in one early-fusion model, mixed with text "in any arbitrary sequence" | Read and write images and text in any order; needed a new stable training recipe | [Chameleon Team](https://arxiv.org/abs/2405.09818) |
| Llama 3 (Jul 2024) | Image, video and speech added to a finished text model "via a compositional approach" (cross-attention adapters) | Keep the text model unchanged | [Llama Team](https://arxiv.org/abs/2407.21783) |
| Transfusion (Aug 2024) | Next-token loss for text and diffusion loss for continuous image patches in one Transformer | Scaled better than quantizing images into discrete tokens | [Zhou et al.](https://arxiv.org/abs/2408.11039) |
| Qwen2-VL (Sep 2024) | Dynamic resolution and M-RoPE (positions split into time, height and width) | Stop squashing every image to one size; give video a time axis | [Qwen](https://arxiv.org/abs/2409.12191) |
| Moshi (Sep 2024) | Full-duplex speech model over Mimi codec tokens, with two audio streams (user and model) and a text "inner monologue" | Real conversation with overlaps and no turn-taking; 200 ms in practice | [Kyutai](https://arxiv.org/abs/2410.00037) |
| Llama 4 (Apr 2025) | "Native multimodality, incorporating early fusion"; MetaCLIP-based encoder trained against a frozen Llama; pretraining on up to 48 images | Joint pretraining on unlabeled text, image and video | [Meta](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) |
| NMM scaling laws (Apr 2025) | 457 models: early and late fusion scale almost identically | Settled that the pretrained encoder is a convenience, not a necessity | [Shukor et al.](https://arxiv.org/abs/2504.07951) |
| Qwen3-Omni (Sep 2025) | Thinker-Talker MoE: one model reasons over all inputs, a second streams speech codes; 234 ms theoretical first packet | Omni without "any degradation relative to single-modal counterparts" (self-reported) | [Qwen](https://arxiv.org/abs/2509.17765) |
| Qwen3-VL (Nov 2025) | DeepStack (multi-level ViT features into the first 3 LLM layers), interleaved MRoPE, text timestamps for video, 256K interleaved context | Fine detail and long video | [Qwen](https://arxiv.org/abs/2511.21631) |
| Kimi K2.5, Qwen3.5 (Feb 2026) | Trillions of vision-text tokens in joint pretraining; early text-vision fusion as the default for flagship open models | Multimodal agents that read screens and documents | [Moonshot](https://arxiv.org/html/2602.02276); [Qwen](https://www.alibabacloud.com/blog/qwen-3-5-towards-native-multimodal-agents_602894) |

## ***How It Works***
---
*Every design runs the same four steps: turn the signal into patch or frame vectors, project them to the language model's width, give them positions, and let the Transformer attend over everything. The designs differ in where the vectors enter and which parts were trained together.*

### From Pixels to Tokens - the Token Budget

*How many tokens an image costs decides almost everything downstream: latency, KV cache size and how many images fit in context.*

$$T_{\text{image}} = \frac{H}{p}\cdot\frac{W}{p}\cdot\frac{1}{m^2}$$

**In plain words:** the number of tokens an image costs is the number of $p \times p$ patches in it, divided by how many neighboring patches get merged into one token ($m \times m$).

**Worked example (Qwen2-VL layout: $p = 14$, $m = 2$, [Qwen, 2024](https://arxiv.org/abs/2409.12191)):**

| Image | Patches $(H/p)(W/p)$ | After 2×2 merge | Note |
|---|---|---|---|
| 224×224 | 16 × 16 = 256 | 64 | The paper says 66; the extra 2 are probably the start and end markers (our inference) |
| 896×896 | 64 × 64 = 4,096 | 1,024 | Illustrative: 16x the pixels costs 16x the tokens |
| 896×448 | 64 × 32 = 2,048 | 512 | Native aspect ratio, no padding to a square |

A fixed-resolution model would instead spend the same count on every image; Flamingo always produced 64 visual tokens ([Alayrac et al., 2022](https://arxiv.org/abs/2204.14198)). Dynamic resolution trades a predictable cost for detail where the picture needs it, which is why APIs now let you choose: the Gemini API's `media_resolution` setting charges 280, 560, 1,120 or 2,240 tokens per image ([Google AI Studio docs](https://aistudio.google.com/docs/media-resolution)).

### The Contrastive Objective - CLIP and SigLIP

*Before an image encoder can talk to a language model, its outputs need to mean something in words. Contrastive training does that by pulling each image toward its own caption and away from everyone else's.*

Take a batch of $N$ image-caption pairs. Encode each image to a unit vector $x_i$ and each caption to a unit vector $y_i$, with a learned temperature $t$.

**CLIP** (softmax over the batch, in both directions):

$$\mathcal{L}_{\text{CLIP}} = -\frac{1}{2N}\sum_{i=1}^{N}\left[\log\frac{e^{t\,x_i\cdot y_i}}{\sum_{j=1}^{N} e^{t\,x_i\cdot y_j}} + \log\frac{e^{t\,x_i\cdot y_i}}{\sum_{j=1}^{N} e^{t\,x_j\cdot y_i}}\right]$$

**In plain words:** for each image, the right caption should win a multiple-choice question against every other caption in the batch, and the same for each caption against every image ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)).

**SigLIP** (one independent yes-or-no per pair):

$$\mathcal{L}_{\text{SigLIP}} = -\frac{1}{N}\sum_{i=1}^{N}\sum_{j=1}^{N}\log\sigma\!\left(z_{ij}\,(t\,x_i\cdot y_j + b)\right), \quad z_{ij} = \begin{cases}+1 & i = j\\ -1 & i \neq j\end{cases}$$

**In plain words:** every image-caption pair in the batch is its own binary question, "do these belong together?" Nothing has to be normalized across the whole batch, so the loss doesn't need every device to see every score ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

**Small example (illustrative):** with 4 pairs, CLIP asks 8 four-way multiple-choice questions (4 rows, 4 columns); SigLIP asks 16 yes-or-no questions, 4 of them "yes". At the batch size SigLIP's authors found sufficient, about 32K, that is about 1 billion pair scores per step, and pushing to 1 million brought little more ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

### Four Ways to Wire Vision Into a Language Model

*The connection point is the main architectural choice. Earlier designs kept vision out of the main sequence to save compute; today's mostly put vision tokens in the sequence, and some skip the encoder entirely.*

```mermaid
flowchart LR
    subgraph X["1. Cross-attention (Flamingo, Llama 3.2)"]
        direction TB
        XI[Image] --> XE[Vision encoder] --> XR[Resampler: fixed tokens]
        XT[Text tokens] --> XL[LLM layers]
        XR -. gated cross-attention .-> XL
    end
    subgraph U["2. Unified sequence (LLaVA, Qwen2-VL)"]
        direction TB
        UI[Image] --> UE[Vision encoder] --> UP[Projector / 2x2 merger]
        UP --> US[Image tokens + text tokens]
        UT[Text tokens] --> US --> UL[LLM]
    end
    subgraph D["3. Mid-fusion (Qwen3-VL DeepStack)"]
        direction TB
        DI[Image] --> DE[ViT levels 1, 2, 3]
        DE -- final level as tokens in the sequence --> DL1[LLM input]
        DE -- added to hidden states --> DL2[LLM layers 1 to 3]
    end
    subgraph E["4. Encoder-free (Fuyu, Chameleon)"]
        direction TB
        EI[Image] --> EP[Linear patch projection or discrete image tokenizer]
        EP --> EL[One Transformer over all tokens]
    end
```

| Design | Where vision enters | Strength | Cost |
|---|---|---|---|
| **1. Cross-attention** | Extra attention layers inside the LLM read encoder outputs; image tokens never join the text sequence | Cheap on high-resolution images; a frozen LLM keeps its text skills | Changes the LLM's architecture; vision can't be generated or reasoned over as tokens |
| **2. Unified sequence** | Projected image tokens are placed in the input sequence next to text | No change to the LLM; simplest to build | Every image token costs context and attention |
| **3. Mid-fusion** | As in 2, plus features from several encoder depths added to the first few LLM layers' hidden states | More low-level detail with no extra context length | Still depends on a separate encoder |
| **4. Encoder-free** | Raw patches (or discrete image codes) are the first-layer input of one network | One model, any resolution, can also generate images | Must learn vision from scratch, so it needs much more multimodal pretraining |

Raschka's survey calls 2 the "unified embedding decoder" and 1 "cross-modality attention", and notes NVIDIA's NVLM-H mixes them: a low-resolution thumbnail as input tokens plus high-resolution tiles through cross-attention ([Raschka, Nov 2024](https://magazine.sebastianraschka.com/p/understanding-multimodal-llms)). Qwen3-VL's DeepStack takes features from "three distinct levels of the vision encoder" and adds them "directly to the corresponding hidden states of the first three LLM layers" ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)). Flamingo's zero-initialized gates mean the model starts out exactly equal to the frozen language model and learns how much to listen to the image ([Alayrac et al., 2022](https://arxiv.org/abs/2204.14198)), the same trick [[Parameter-Efficient Fine-Tuning]] uses to add new weights without disturbing old behavior.

### Positions for Images and Video

*Text positions are one number; image patches need two and video frames need three. Rotary embeddings were stretched to carry all three.*

Plain RoPE ([[Positional Encoding]]) rotates each query and key pair by an angle proportional to one position index. **M-RoPE** splits the rotary dimensions into three groups that rotate by a **time**, a **height** and a **width** index. For text all three indices are equal, so it is "functionally equivalent to 1D-RoPE"; for an image the time index stays fixed while height and width follow each token's place in the grid ([Qwen, 2024](https://arxiv.org/abs/2409.12191)).

**Small example (illustrative):** a caption token at position 40 gets (40, 40, 40). The patch in row 2, column 5 of an image that starts at position 41 gets time 41 and height and width offsets for (2, 5), so two patches in the same row share a height angle and differ only in width.

Qwen3-VL found that giving each axis its own contiguous block of dimensions "induces an imbalanced frequency spectrum", because time ended up only in some frequency bands. **Interleaved MRoPE** spreads time, height and width "uniformly across low- and high-frequency bands". It also stopped encoding video time through positions alone: each chunk of frames is preceded by a plain-text timestamp such as `<3.0 seconds>` ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)).

### Audio In and Audio Out

*Listening is the easy half: an encoder turns sound into vectors, like images. Speaking means generating many codec tokens per second fast enough for conversation, which drove the two-level designs below. [[Speech and Audio Models]] covers codecs, recognition, synthesis and full-duplex dialogue in depth.*

**Codec arithmetic (Mimi, [Kyutai, 2024](https://arxiv.org/abs/2410.00037)):**

$$\text{bitrate} = f_{\text{frame}} \times Q \times \log_2 N = 12.5 \times 8 \times \log_2 2048 = 12.5 \times 88 = 1{,}100 \text{ bits/s}$$

**In plain words:** 12.5 frames a second, each described by 8 codes, each code one of 2,048 options (11 bits), gives the paper's 1.1 kbps. The first codebook is distilled from WavLM so it carries meaning (semantic tokens); the other 7 carry acoustic detail.

**Worked example:** 10 seconds of speech is 125 frames × 8 codes = 1,000 tokens. Moshi doesn't run its big model 1,000 times. A large **Temporal Transformer** (32 layers, width 4,096) steps once per frame (125 steps), and a small **Depth Transformer** (6 layers, width 1,024) generates that frame's 8 codes. Moshi also predicts aligned text tokens before each frame's audio (the "inner monologue"), which keeps its speech on topic, and models the user's and its own audio as two parallel streams, so it "always listens and always generates sound, either speech or silence". Theoretical latency is 160 ms, 200 ms in practice ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)).

```mermaid
flowchart LR
    A[Audio, image, video, text in] --> T[Thinker: multimodal LLM, MoE]
    T --> TX[Text out]
    T -- hidden states --> K[Talker: speech LLM, MoE]
    K --> C[Multi-codebook codec tokens]
    C --> V[Causal ConvNet decoder] --> S[Streaming speech out]
```

The **Thinker-Talker** split, used by Qwen's omni models, keeps reasoning and speaking apart: the Thinker reads every modality and writes text, the Talker turns its hidden states into codec tokens, and a lightweight causal ConvNet decodes them so speech can stream from the first codec frame (234 ms theoretical first packet in Qwen3-Omni, [Qwen, Sep 2025](https://arxiv.org/abs/2509.17765)). Qwen3.5-Omni makes both halves Hybrid Attention MoE models and trains on over 100 million hours of audio-visual content ([Qwen, Apr 2026](https://arxiv.org/abs/2604.15804)); see [[Hybrid Attention]].

### Generating Images - Discrete Tokens or Diffusion

*To write images, not just read them, a model needs an output it can sample. The two answers are to treat images as a vocabulary of codes, or to run diffusion inside the language model.*

| Approach | How | Upside | Downside | Example |
|---|---|---|---|---|
| **Discrete tokens** | A VQ tokenizer maps image patches to codebook IDs; the LLM predicts them like words | One loss, one sampler for everything | Quantization loses fine detail | Chameleon ([2024](https://arxiv.org/abs/2405.09818)) |
| **Hybrid (Transfusion)** | Next-token loss on text, diffusion loss on continuous image patches, one Transformer | Scaled better than discrete image tokens in its tests; an image can be as few as 16 patches | Two objectives and two samplers to balance | Transfusion ([2024](https://arxiv.org/abs/2408.11039)) |

The 2026 roadmap says comprehension-first models mostly keep continuous vision inputs to limit information lost to quantization, while fully discrete unified models still lose fine-grained perception ([Tencent roadmap, 2026](https://arxiv.org/html/2605.25343v1)). Diffusion over text itself is covered in [[Diffusion Language Models]], and dedicated image and video generators (diffusion transformers, flow matching, and unified models such as BAGEL) in [[Image and Video Generation]].

### Training Recipes - Bolt-On or Native

*The older recipe adds vision to a finished language model in stages. The native recipe mixes vision into pretraining from the start, and the evidence now favors it.*

**Bolt-on (LLaVA style, [Liu et al., 2023](https://arxiv.org/abs/2304.08485)):**

1. Freeze the vision encoder and the LLM; train only the projector on image-caption pairs (595K).
2. Unfreeze the LLM (the encoder stays frozen); fine-tune on instruction data (158K).

**Native (joint pretraining):** train on mixed text, image and video tokens for most of pretraining. Kimi K2.5 tested when to add vision for a fixed total of vision-text tokens ([Moonshot, 2026](https://arxiv.org/html/2602.02276)):

| Vision added at | Vision : text ratio | Vision reasoning | Text reasoning |
|---|---|---|---|
| Start (0%) | 10 : 90 | **43.8** | 58.5 |
| Middle (50%) | 20 : 80 | 40.7 | **58.6** |
| Late (80%) | 50 : 50 | 39.0 | 57.8 |

Mixing a little vision in from the start beat cramming a lot in late, and text barely moved either way. K2.5 kept a constant ratio for about 15T vision-text tokens on top of a Kimi K2 checkpoint. Its visual RL stage also raised text scores (MMLU-Pro 84.7 to 86.4, GPQA-Diamond 84.3 to 86.4), a self-reported result ([Moonshot, 2026](https://arxiv.org/html/2602.02276)); see [[RL for Reasoning]].

**What the scaling study says** ([Shukor et al., 2025](https://arxiv.org/abs/2504.07951)):

- Early and late fusion have almost the same loss exponent (−0.0492 vs −0.0494), and early fusion has a "slight advantage" at low compute while needing fewer parameters for the same budget.
- Compute-optimal native models scale parameters and tokens about equally ($N^* \propto C^{0.526}$, $D^* \propto C^{0.473}$), with larger models and fewer tokens than Chinchilla's text-only optimum ([[Scaling Laws]]).
- With [[Mixture of Experts]], experts specialize by modality mostly in the first and last layers, and letting the router choose freely beat hard-wiring experts to modalities.

## ***Where It Is Now***
---
*As of Dec 2026, multimodal is the default for frontier and flagship open models. The live questions are no longer whether to fuse, but how many tokens vision should cost, how to handle long video and live audio, and why models still miss simple things they can see.*

### What Shipped in 2025 and 2026

| Model | Date | Vision path | Audio | Source |
|---|---|---|---|---|
| Llama 4 | Apr 2025 | Early fusion into one backbone; MetaCLIP-based encoder trained against a frozen Llama | Not in the announcement | [Meta](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) |
| Qwen3-VL | Nov 2025 | SigLIP2-SO400M (SigLIP2-Large for 2B and 4B), 2×2 merger, DeepStack, interleaved MRoPE; 256K interleaved context; dense 2B to 32B and MoE 30B-A3B, 235B-A22B | None | [Qwen](https://arxiv.org/abs/2511.21631) |
| Kimi K2.5 | Feb 2026 (v2 Aug 2026) | MoonViT-3D: NaViT packing, init from SigLIP-SO-400M, 4 frames per chunk with 4x temporal pooling, shared for images and video | None | [Moonshot](https://arxiv.org/html/2602.02276) |
| Qwen3.5-397B-A17B | Feb 17, 2026 | "Early text-vision fusion"; "near 100% training throughput versus pure-text baselines" on mixed data | None (see Omni) | [Qwen](https://www.alibabacloud.com/blog/qwen-3-5-towards-native-multimodal-agents_602894) |
| Gemma 4 | Apr 2, 2026 | Images and video on all sizes | Audio input on E2B and E4B only | [Wikipedia](https://en.wikipedia.org/wiki/Gemma_(language_model)) |
| Qwen3.5-Omni | Apr 2026 | Thinker and Talker both Hybrid Attention MoE; 400 s of 720p video at 1 FPS | Over 10 hours of audio input; speech out in 10 languages | [Qwen](https://arxiv.org/abs/2604.15804) |
| LFM3 | Oct 27, 2026 | New 164M convolution-plus-attention encoder, 3x less compute than SigLIP2; two frames per temporal slice | Causal audio encoder (50 ms to first token); LiquidCodec, 12 tokens per 80 ms | [Liquid AI](https://www.liquid.ai/blog/lfm3) |

Three patterns stand out:

- **The encoder survived, the bolt-on didn't.** Despite the scaling result, every flagship above still has a vision encoder, but it is trained jointly with the language model on trillions of tokens rather than frozen. The roadmap describes the design space as still fragmented between late, mid and early fusion ([Tencent roadmap, 2026](https://arxiv.org/html/2605.25343v1)).
- **Omni is going small and on-device.** Liquid's 2B-class omni model listens through a fully causal encoder so it can process live microphone input ([Liquid AI, Oct 2026](https://www.liquid.ai/blog/lfm3)), and Gemma 4 puts audio only on its smallest models ([Wikipedia](https://en.wikipedia.org/wiki/Gemma_(language_model))).
- **Vision for agents.** Qwen3.5's headline is "native multimodal agents", and Kimi K2.5's paper title is "Visual Agentic Intelligence": reading screens and documents is now the main driver, which feeds [[Computer-Use Agents]] and [[Tool Use and MCP]].

### What Vision Tokens Cost

Images and video are the most expensive part of many multimodal prompts. Gemini's API exposes the trade-off directly ([Google AI Studio docs](https://aistudio.google.com/docs/media-resolution)):

| `media_resolution` | Tokens per image | Tokens per video frame |
|---|---|---|
| low | 280 | 70 |
| medium | 560 | 70 |
| high | 1,120 | 280 |
| ultra_high | 2,240 | n/a |

A 10-minute video sampled at 1 frame per second is 600 frames; at 70 tokens a frame that is 42,000 tokens, and at 280 it is 168,000 (illustrative arithmetic). This is why video models compress over time (Kimi's 4x temporal pooling, LFM3's paired frames) and why the [[KV Cache]] and [[LLM Serving]] notes matter for multimodal workloads.

**Optical compression** turns the argument around: render long *text* as an image, because a page image can cost fewer tokens than its words. DeepSeek-OCR reported about 97% decoding precision below 10x compression and about 60% at 20x ([DeepSeek, Oct 2025](https://arxiv.org/abs/2510.18234)). A follow-up found its accuracy leans on language priors: on random text with nothing to guess from, precision fell to 19.84% in its smallest mode and 61.70% in its largest ([Liang et al., Jan 2026](https://arxiv.org/pdf/2601.03714)). Treat optical memory for agents ([[Context Engineering and Agent Memory]]) as unproven; the later critiques and how these systems work are in [[Video Understanding and Visual Token Compression]].

### Seeing Is Still the Weak Link

- **Same content, different modality, different answer.** Asked to transcribe 15×15 grids, three frontier assistants scored about 63 to 84% F1 when cells were text characters but about 29 to 39% when the same cells were drawn as filled squares; the author concludes their spatial reasoning seems "mediated by text recognition". Single trials through web interfaces, so treat as indicative ([Levental, Feb 2026](https://arxiv.org/html/2602.15950)).
- **Counting.** "Counting to Four is still a Chore for VLMs": count evidence is strongest at the projection stage and fades in later language layers, where models lean on text priors ([Le Dinh Anh et al., Apr 2026](https://arxiv.org/abs/2604.10039)).
- **Small targets.** Finding a 20-pixel icon on a high-resolution screen was the main failure of early computer-use agents; how resolution, zoom search and RL closed most of that gap is in [[GUI Grounding]].
- **Measuring it.** Many multimodal benchmarks can be partly answered from the question alone, the same problem of language priors; see [[LLM Evaluation and Benchmarks]].

## ***Trade-offs & Open Problems***
---
*Every design choice trades detail against tokens, reuse against integration, or reading against writing. The biggest open problems are perception that actually uses the pixels, long video, and live two-way speech.*

| Choice | Option A | Option B | What decides it |
|---|---|---|---|
| Vision input | Pretrained encoder (SigLIP family) | Raw patches into the LLM | Pretraining budget: encoder-free needs more multimodal data, but scales as well ([Shukor et al.](https://arxiv.org/abs/2504.07951)) |
| Where tokens enter | In the sequence (unified) | Cross-attention or residual injection | Context cost vs simplicity; how many high-resolution images per prompt |
| Image tokens | Continuous | Discrete codes | Understanding favors continuous; generation in one model favors discrete or hybrid ([Tencent roadmap](https://arxiv.org/html/2605.25343v1)) |
| Training | Bolt-on stages | Joint pretraining from the start | Whether you can afford to pretrain; joint wins when you can ([Moonshot](https://arxiv.org/html/2602.02276)) |
| Speech | Pipeline (ASR, LLM, TTS) | One end-to-end model | Latency and tone vs modularity and easier safety filtering of text |
| Resolution | Fixed token count | Dynamic per image | Predictable cost vs detail on documents and screens |

**Open problems:**

- **Using what it sees.** Errors in counting and grids point to models that encode the visual evidence but drop it in later layers ([Le Dinh Anh et al.](https://arxiv.org/abs/2604.10039)). Probing methods from [[Sparse Autoencoders and Interpretability]] are one way to find where.
- **Video token explosion and long-context memory** (see [[Video Understanding and Visual Token Compression]]), listed by the 2026 roadmap alongside discretization loss and full-duplex streaming ([Tencent roadmap](https://arxiv.org/html/2605.25343v1)).
- **Comprehension vs generation in one backbone.** Models that both read and draw images still trail specialists at one or the other; the roadmap describes fully symmetric any-to-any models as still early.
- **Does vision help text?** Chameleon, Qwen3-Omni and Kimi K2.5 all report no text loss or small gains, but all are self-reported and use different baselines ([Chameleon](https://arxiv.org/abs/2405.09818); [Qwen](https://arxiv.org/abs/2509.17765); [Moonshot](https://arxiv.org/html/2602.02276)).
- **Training data.** Interleaved web pages, captions, video and audio bring their own filtering and licensing questions ([[Pretraining Data]]); synthetic captions are common ([[Synthetic Data]]).

## ***Resources***
---
*Papers and posts behind this note, grouped by what they explain. Lab reports are self-reported results.*

**Foundations**
- [An Image is Worth 16x16 Words (ViT)](https://arxiv.org/abs/2010.11929): Dosovitskiy et al., Oct 2020.
- [Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020): Radford et al., Feb 2021.
- [Sigmoid Loss for Language Image Pre-Training (SigLIP)](https://arxiv.org/abs/2303.15343): Zhai et al., Mar 2023.
- [SigLIP 2](https://arxiv.org/abs/2502.14786): Tschannen et al., Feb 2025.
- [Patch n' Pack: NaViT](https://arxiv.org/abs/2307.06304): Dehghani et al., Jul 2023.
- [Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356): Radford et al., Dec 2022.
- [Understanding Multimodal LLMs](https://magazine.sebastianraschka.com/p/understanding-multimodal-llms): Sebastian Raschka, Nov 2024. Best explainer of the two main wiring methods.

**Bridging vision into language models**
- [Flamingo](https://arxiv.org/abs/2204.14198): Alayrac et al., Apr 2022.
- [BLIP-2](https://arxiv.org/abs/2301.12597): Li et al., Jan 2023.
- [Visual Instruction Tuning (LLaVA)](https://arxiv.org/abs/2304.08485): Liu et al., Apr 2023.
- [Fuyu-8B](https://www.adept.ai/blog/fuyu-8b): Adept, Oct 2023.
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783): Llama Team, Jul 2024.
- [Qwen2-VL](https://arxiv.org/abs/2409.12191): Qwen, Sep 2024.
- [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631): Qwen, Nov 2025.

**Native and omni models**
- [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/): OpenAI, May 2024.
- [Chameleon](https://arxiv.org/abs/2405.09818): Chameleon Team (Meta), May 2024.
- [Transfusion](https://arxiv.org/abs/2408.11039): Zhou et al., Aug 2024.
- [Moshi](https://arxiv.org/abs/2410.00037): Kyutai, Sep 2024.
- [The Llama 4 herd](https://ai.meta.com/blog/llama-4-multimodal-intelligence/): Meta, Apr 2025.
- [Scaling Laws for Native Multimodal Models](https://arxiv.org/abs/2504.07951): Shukor et al. (Apple), Apr 2025.
- [Qwen3-Omni Technical Report](https://arxiv.org/abs/2509.17765): Qwen, Sep 2025.
- [Kimi K2.5: Visual Agentic Intelligence](https://arxiv.org/html/2602.02276): Moonshot AI, Feb 2026 (v2 Aug 2026).
- [Qwen3.5: Towards Native Multimodal Agents](https://www.alibabacloud.com/blog/qwen-3-5-towards-native-multimodal-agents_602894): Qwen, Feb 2026.
- [Qwen3.5-Omni Technical Report](https://arxiv.org/abs/2604.15804): Qwen, Apr 2026.
- [Introducing LFM3](https://www.liquid.ai/blog/lfm3): Liquid AI, Oct 2026.
- [Gemma (language model)](https://en.wikipedia.org/wiki/Gemma_(language_model)): Wikipedia, for Gemma 3 and 4 modality support (secondary).

**Where it is now**
- [Toward Native Multimodal Modeling: A Roadmap](https://arxiv.org/html/2605.25343v1): An et al. (Tencent Youtu Lab and others), May 2026.
- [Gemini API media resolution](https://aistudio.google.com/docs/media-resolution): Google, read Dec 2026.
- [DeepSeek-OCR: Contexts Optical Compression](https://arxiv.org/abs/2510.18234): DeepSeek, Oct 2025.
- [Visual Merit or Linguistic Crutch? A Close Look at DeepSeek-OCR](https://arxiv.org/pdf/2601.03714): Liang et al., Jan 2026.
- [Can Vision-Language Models See Squares?](https://arxiv.org/html/2602.15950): Levental, Feb 2026 (single author, single trials).
- [Counting to Four is still a Chore for VLMs](https://arxiv.org/abs/2604.10039): Le Dinh Anh et al., Apr 2026.

## ***Related Notes***
---
*The pieces multimodal models are built from, and the notes on what they cost to run and how they are judged.*

- [[Transformer]] — The one architecture that now processes text, image patches and audio frames alike.
- [[Attention]] — Self-attention over mixed sequences, and cross-attention for Flamingo-style bridges.
- [[Tokenization and Embeddings]] — Patch and codec embeddings are the non-text versions of token embeddings.
- [[Positional Encoding]] — RoPE, which M-RoPE and interleaved MRoPE extend to height, width and time.
- [[Vision Encoders and Contrastive Pretraining]] — The ViT encoders, contrastive and self-supervised objectives, and data behind the vision side.
- [[Mixture of Experts]] — Experts that specialize by modality; the backbone of Qwen's omni models.
- [[Hybrid Attention]] — Qwen3.5 and Qwen3.5-Omni's linear-plus-full attention backbone.
- [[Scaling Laws]] — The native multimodal scaling study and how its optimum differs from Chinchilla.
- [[Pretraining Data]] — Interleaved web pages, captions and video in pretraining mixes.
- [[Synthetic Data]] — Generated captions and instruction data, from LLaVA onward.
- [[Long Context]] — Video and many-image prompts are long-context problems.
- [[KV Cache]] — Image and video tokens fill it like text does.
- [[LLM Serving]] — Serving models whose prompts are mostly vision tokens.
- [[Parameter-Efficient Fine-Tuning]] — Frozen backbones with small trained adapters, as in the bolt-on recipe.
- [[Diffusion Language Models]] — Diffusion for text, the counterpart of Transfusion's diffusion for images.
- [[RL for Reasoning]] — Visual RL that also lifted Kimi K2.5's text scores.
- [[Context Engineering and Agent Memory]] — Where optical compression of old context would be used.
- [[Sparse Autoencoders and Interpretability]] — Tools for finding where visual evidence gets lost inside the model.
- [[LLM Evaluation and Benchmarks]] — Benchmarks, and the language-prior shortcut multimodal tests suffer from.
- [[Tool Use and MCP]] — Agents that act on what they see.
- [[Computer-Use Agents]] — Screen-reading agents built on these models.
- [[Video Understanding and Visual Token Compression]] — Frame sampling, token pruning and merging, streaming memory, and optical context compression in depth.
- [[GUI Grounding]] — Locating tiny screen elements, a stress test of how much detail a vision encoder keeps.
- [[Image and Video Generation]] — The generation side: diffusion transformers, flow matching, video and unified generators.
- [[Speech and Audio Models]] — The audio side in depth: codecs, ASR, TTS, Moshi, Thinker-Talker and 2026 realtime voice models.
- [[World Models]] — Action-conditioned video prediction: models that generate the next frame given what an agent does.
