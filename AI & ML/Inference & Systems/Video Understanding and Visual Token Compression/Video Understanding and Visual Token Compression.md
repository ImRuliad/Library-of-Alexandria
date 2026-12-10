---
tags:
  - ai-ml
  - inference
  - multimodal
  - video
  - token-compression
status: draft
sources:
  - https://arxiv.org/abs/2210.09461
  - https://arxiv.org/abs/2306.02858
  - https://arxiv.org/abs/2306.05424
  - https://arxiv.org/abs/2307.16449
  - https://arxiv.org/abs/2308.09126
  - https://arxiv.org/abs/2311.17043
  - https://arxiv.org/abs/2403.05530
  - https://arxiv.org/abs/2403.06764
  - https://llava-vl.github.io/blog/2024-04-30-llava-next-video
  - https://arxiv.org/abs/2405.21075
  - https://arxiv.org/abs/2406.04264
  - https://arxiv.org/abs/2406.11816
  - https://arxiv.org/abs/2406.16852
  - https://arxiv.org/abs/2407.15754
  - https://arxiv.org/abs/2409.12191
  - https://arxiv.org/abs/2410.04417
  - https://arxiv.org/abs/2410.17247
  - https://arxiv.org/abs/2410.17434
  - https://arxiv.org/abs/2412.04467
  - https://arxiv.org/abs/2502.11501
  - https://arxiv.org/abs/2502.13923
  - https://arxiv.org/abs/2505.14321
  - https://arxiv.org/abs/2510.09608
  - https://arxiv.org/abs/2510.17800
  - https://arxiv.org/abs/2510.18234
  - https://arxiv.org/abs/2511.21631
  - https://arxiv.org/abs/2512.03643
  - https://arxiv.org/abs/2512.07580
  - https://arxiv.org/abs/2601.03714
  - https://arxiv.org/abs/2601.20552
  - https://arxiv.org/abs/2603.11846
  - https://arxiv.org/abs/2604.05015
  - https://arxiv.org/abs/2611.30130
  - https://aistudio.google.com/docs/video-understanding
  - https://ai.google.dev/gemini-api/docs/media-resolution
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/
  - https://rits.shanghai.nyu.edu/ai/gemini-agentic-video-understanding/
  - https://arxiv.org/abs/2602.13191
  - https://arxiv.org/abs/2604.08120
  - https://arxiv.org/abs/2604.14149
  - https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/blob/main/config.json
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sampling Frames|Sampling Frames]]
    - [[#Shrinking Each Frame - Pooling and Pixel Shuffle|Shrinking Each Frame - Pooling and Pixel Shuffle]]
    - [[#Tubelets - Patches That Span Time|Tubelets - Patches That Span Time]]
    - [[#A Time Axis for Positions|A Time Axis for Positions]]
    - [[#What a Vision Token Costs After Prefill|What a Vision Token Costs After Prefill]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where Compression Can Happen|Where Compression Can Happen]]
    - [[#Pruning by Attention Score|Pruning by Attention Score]]
    - [[#Merging by Similarity|Merging by Similarity]]
    - [[#Query-Aware or Query-Agnostic|Query-Aware or Query-Agnostic]]
    - [[#Why Some Methods Break FlashAttention|Why Some Methods Break FlashAttention]]
    - [[#Prefill Savings - the Math|Prefill Savings - the Math]]
    - [[#Streaming and Memory|Streaming and Memory]]
    - [[#Optical Context Compression|Optical Context Compression]]
    - [[#How Video Understanding Is Measured|How Video Understanding Is Measured]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#What the APIs Charge per Frame|What the APIs Charge per Frame]]
    - [[#From Compressing to Looking - Agentic Video|From Compressing to Looking - Agentic Video]]
    - [[#Open Models and New Compression Papers|Open Models and New Compression Papers]]
    - [[#Optical Compression After the Critiques|Optical Compression After the Critiques]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A video is hundreds or thousands of images, and each image already costs tens to hundreds of tokens, so a model that "watches" an hour of video can face close to a million tokens before the question. Almost all of video understanding is therefore a fight over which tokens to keep: fewer frames, smaller frames, merged or dropped tokens, or a model that only looks where it needs to.*

- **The arithmetic:** tokens = seconds × frames per second × tokens per frame. At 2 frames per second and a Qwen2.5-VL-style 128 tokens per frame, an hour is about 920K tokens, and its [[KV Cache]] alone would be about 53 GB on a 7B model (illustrative, worked in [[#The Problem|The Problem]]).
- **The toolbox:** sample fewer frames; pool or pixel-shuffle each frame's patches; group consecutive frames into 3D "tubelets"; drop tokens the language model ignores (FastV, 2024) or merge tokens that look alike (ToMe, 2022; VisionZip, 2024); keep a bounded memory for live streams (StreamingVLM, 2025).
- **The surprise:** careful scoring methods often fail to beat **random dropping or plain pooling** at the same budget, and methods that need attention scores cannot use [[FlashAttention]] ([Wen et al., Feb 2025](https://arxiv.org/abs/2502.11501)). Many benchmark questions can be answered with no video at all ([Feng et al., Apple, 2025](https://arxiv.org/abs/2505.14321)).
- **Optical context compression** runs the idea backwards: render *text* as images so a page costs fewer tokens (DeepSeek-OCR, Oct 2025; Glyph, Oct 2025). Critiques found it no better than simple pooling at the same budget ([Lee et al., Dec 2025](https://arxiv.org/abs/2512.03643)) and that reasoning models "think longer" on rendered text, which can cancel the savings ([Ge, Nov 2026](https://arxiv.org/abs/2611.30130)).
- **Where it is now (Dec 2026):** Gemini's API charges 70 tokens per video frame by default on Gemini 3 ([Google docs](https://ai.google.dev/gemini-api/docs/media-resolution)), and since September 2026 offers an **agentic** mode that fetches transcript, frames or audio on demand instead of sampling everything, which Google says cuts tokens by up to 88% ([Google, Sep 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/)).

## ***The Problem***
---
*The general token budget for one image is covered in [[Multimodal Models#From Pixels to Tokens - the Token Budget|Multimodal Models]]. Video multiplies that budget by the number of frames, and the product grows faster than any context window or GPU memory, so something has to give.*

$$N_{\text{video}} = \underbrace{D \cdot f}_{\text{frames}} \cdot \frac{1}{t} \cdot \frac{H}{p} \cdot \frac{W}{p} \cdot \frac{1}{m^2}$$

**In plain words:** video tokens = duration $D$ in seconds × frames sampled per second $f$, divided by how many frames share one 3D patch ($t$), times the number of $p \times p$ patches per frame, divided by how many neighboring patches get merged into one token ($m \times m$).

**Worked example (illustrative, Qwen2.5-VL layout):** $p = 14$, $m = 2$, $t = 2$ (two consecutive frames per patch, [Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)), frames resized to 448×448, sampled at $f = 2$:

- Per 2-frame tubelet: $(448/14)^2 = 1{,}024$ patches, merged 2×2 to **256 tokens**, so **128 tokens per frame** and **256 tokens per second**.
- One minute: $60 \times 256 = 15{,}360$ tokens. Ten minutes: 153,600. One hour: **921,600**.

The same hour under other designs (illustrative arithmetic from each source's per-frame figure):

| Design | Tokens per frame | Sampling | 1 min | 10 min | 1 hour |
|---|---|---|---|---|---|
| Raw CLIP ViT-L/14 at 336 px, no pooling | 576 | 1 fps | 34,560 | 345,600 | 2,073,600 |
| 2×2 pooled, as in LongVA ([Zhang et al., 2024](https://arxiv.org/abs/2406.16852)) | 144 | 1 fps | 8,640 | 86,400 | 518,400 |
| Qwen2.5-VL-style tubelet + merge (above) | 128 | 2 fps | 15,360 | 153,600 | 921,600 |
| Gemini API, standard (non-low) resolution: 258 tokens per frame + 32 audio tokens per second ([Google docs](https://aistudio.google.com/docs/video-understanding)) | 258 (+ audio) | 1 fps | about 17,400 | about 174,000 | about 1.04M |
| Gemini 3 default, 70 tokens per frame, video only ([Google docs](https://ai.google.dev/gemini-api/docs/media-resolution)) | 70 | 1 fps | 4,200 | 42,000 | 252,000 |
| LLaMA-VID, 2 tokens per frame ([Li et al., 2023](https://arxiv.org/abs/2311.17043)) | 2 | 1 fps | 120 | 1,200 | 7,200 |

The spread between the top and bottom rows is almost 300x, and that spread is the whole field. Three costs grow with the token count:

- **Prefill compute.** Every layer's attention compares every token with every other, so the cost grows with the square of the count; at an hour of video the quadratic term dominates (see [[#Prefill Savings - the Math|the math]]).
- **Memory.** Each kept token stays in the [[KV Cache]] for the rest of the conversation (see [[#What a Vision Token Costs After Prefill|Foundations]]).
- **Context.** Qwen2.5-VL's own evaluation capped a video at 768 frames and 24,576 video tokens ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)). Spread over an hour, that is under 7 tokens per second, so in practice long video is understood through heavy subsampling, not by seeing every frame.

And three things the compression must not destroy: **fine detail** (text on a whiteboard, a jersey number), **counts** (how many times did the ball bounce), and **order and timing** (what happened before what, and at which second). Most compression methods trade the first two to save tokens; long-video benchmarks mostly test the third.

## ***Foundations***
---
*Five ideas carry everything later: choose which frames to look at, shrink each frame, let one token cover several frames, give tokens a time coordinate, and remember that every token kept is paid for again in memory.*

### Sampling Frames

The first and cheapest compression is not looking. Video arrives at 24 to 60 frames per second, and nearly every model samples far fewer:

- **Uniform N frames.** Early video LLMs took a fixed small number of frames per clip regardless of length; LLaVA-NeXT-Video found 16 frames at 12×12 tokens each the best fit for a 4,096-token model ([LLaVA team, Apr 2024](https://llava-vl.github.io/blog/2024-04-30-llava-next-video)). A fixed N means a 10-second clip and a 1-hour film get the same budget, so the film's frames are minutes apart.
- **Fixed rate.** Sample at a constant frames per second (fps), so tokens grow with duration. Gemini samples 1 fps by default ([Google docs](https://aistudio.google.com/docs/video-understanding)); Gemini 1.5's long-video tests used 1 fps over 10.5 hours ([Gemini Team, 2024](https://arxiv.org/abs/2403.05530)).
- **Fixed rate with a token cap.** Qwen2-VL sampled each video "at two frames per second" and limited a video to 16,384 tokens, shrinking each frame's resolution to fit, which let it handle videos "over 20 minutes" ([Qwen, 2024](https://arxiv.org/abs/2409.12191)).
- **Dynamic rate.** Qwen2.5-VL samples a variable fps during training so the model learns to handle any rate, and ties time positions to real seconds ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)). The Gemini API lets the caller set `fps`, suggesting below 1 for static lectures and higher for fast action ([Google docs](https://aistudio.google.com/docs/video-understanding)).
- **Content-aware selection.** Drop frames that look like their neighbors (LongVU uses DINOv2 feature similarity and keeps about 45.9% of frames on average, [Shen et al., Oct 2024](https://arxiv.org/abs/2410.17434)), or choose frames relevant to the question (see [[#Query-Aware or Query-Agnostic|Query-aware]]).

Sampling is lossy in a way no later step can repair: an event shorter than the sampling gap can vanish entirely. At 1 fps, a two-frame flash or a fast hand movement may land between samples.

### Shrinking Each Frame - Pooling and Pixel Shuffle

Once a frame is a grid of patch features, neighboring features can be combined before they reach the language model. Three common ways, all reducing a 2×2 block to one token:

| Method | What happens to a 2×2 block of feature vectors | Learnable? | Example |
|---|---|---|---|
| **Average pooling** | Averaged into one vector | No | LLaVA-NeXT-Video: stride-2 pooling, 24×24 to 12×12 per frame ([LLaVA team, 2024](https://llava-vl.github.io/blog/2024-04-30-llava-next-video)); LongVA: 576 to 144 ([Zhang et al., 2024](https://arxiv.org/abs/2406.16852)) |
| **Concatenate then project** ("merge", or pixel shuffle / space-to-depth) | The four vectors are stacked into one vector 4x as wide, then an MLP projects it to the model width | Yes (the MLP) | Qwen2-VL's 2×2 merger ([Qwen, 2024](https://arxiv.org/abs/2409.12191)) |
| **Learned queries** (resampler, Q-Former) | A fixed set of learned query vectors cross-attend to all patches and become the tokens | Yes | Video-LLaMA's Video Q-Former ([Zhang et al., 2023](https://arxiv.org/abs/2306.02858)) |

Pooling throws away within-block detail; concatenation keeps all of it in a wider vector and lets the projector decide what survives, which is why it is the more common choice in 2025 and 2026 models. Learned queries fix the token count regardless of input size, which is convenient but makes small details compete for a few slots.

### Tubelets - Patches That Span Time

A 2D patch covers $p \times p$ pixels of one frame. A **3D patch** or **tubelet** covers $t \times p \times p$: the same square across $t$ consecutive frames, embedded by one learned projection (a 3D convolution). With $t = 2$, two frames cost the patches of one. Qwen2.5-VL groups "two consecutive frames" this way ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)), as did Qwen2-VL before it with "3D convolutions with a depth of two" ([Qwen, 2024](https://arxiv.org/abs/2409.12191)). The bet is that adjacent frames are nearly identical, so their difference fits in one embedding. The cost is temporal resolution: anything that happens between the two frames of a tubelet is blended into one token.

Temporal pooling after the encoder does the same job later in the pipeline: Kimi K2.5's MoonViT-3D processes 4 frames per chunk with 4x temporal pooling ([Moonshot, 2026](https://arxiv.org/html/2602.02276)).

### A Time Axis for Positions

The language model must know both where a token sits in the frame and when. M-RoPE splits rotary dimensions into time, height and width groups (details in [[Multimodal Models#Positions for Images and Video|Multimodal Models]] and [[Positional Encoding]]). Two refinements matter for video specifically:

- **Time IDs tied to seconds, not frame count.** In Qwen2-VL the time index advanced once per frame, so the model could not tell a 1 fps clip from a 4 fps clip of the same length. Qwen2.5-VL aligned the time index "with absolute time", so the gap between time IDs tells the model how much real time passed, and it can localize events to the second ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)).
- **Timestamps as text.** Qwen3-VL instead puts a plain-text timestamp such as `<3.0 seconds>` before each group of frames ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)). Text timestamps survive any compression of the frames themselves, which positions spread across dropped tokens do not.

A related trick for long video is to stretch the position range the model already knows. LLaVA-NeXT-Video used linear RoPE scaling with factor 2 to double its usable length from 4,096 to 8,192 tokens, fitting up to 56 frames ([LLaVA team, 2024](https://llava-vl.github.io/blog/2024-04-30-llava-next-video)). LongVA extended the *text* backbone (Qwen2-7B) to 224K tokens first, then found the long-context ability "transferred" to video without long-video training ([Zhang et al., Jun 2024](https://arxiv.org/abs/2406.16852)); see [[Long Context]] for the extension methods.

### What a Vision Token Costs After Prefill

A vision token is not paid for once. After prefill its key and value vectors sit in the [[KV Cache]] for every later decoding step and every follow-up question.

$$M_{\text{KV}} = 2 \cdot L \cdot h_{kv} \cdot d_h \cdot b \cdot N$$

**In plain words:** cache bytes = 2 (keys and values) × layers × KV heads × head width × bytes per number × tokens.

**Worked example (illustrative):** a 7B model shaped like Qwen2.5-7B (28 layers, 4 KV heads, head width 3,584 / 28 = 128, BF16, per its [config](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/blob/main/config.json)) stores $2 \times 28 \times 4 \times 128 \times 2 = 57{,}344$ bytes, about 56 KiB, per token. Ten minutes of video at the 256-tokens-per-second rate above (153,600 tokens) is about **8.8 GB**; one hour (921,600 tokens) is about **53 GB**, more than the model's own weights. Every later step of decoding reads all of it, so long video turns decoding from compute-bound to memory-bandwidth-bound (see [[LLM Serving]]).

This is why compression done *before* the language model (fewer tokens ever enter) saves both prefill and cache, while compression done *inside* it (drop tokens after layer K) saves the cache only for the layers after K.

## ***How We Got Here***
---
*Video LLMs started by squeezing a clip into a handful of tokens, then leaned on longer context windows to keep more, then went back to compressing, this time adaptively. In 2025 and 2026 the frontier moved toward models that choose where to look and labs that question whether pixels are a good compressor at all.*

```mermaid
timeline
    title Video understanding and visual token compression
    section Squeeze a clip into few tokens
        2022 : ToMe token merging in ViTs (Oct)
        2023 : Video-LLaMA Q-Formers (Jun) : Video-ChatGPT pooled features (Jun) : MovieChat memory (Jul) : EgoSchema (Aug) : LLaMA-VID 2 tokens per frame (Nov)
    section Long context carries the load
        2024 : Gemini 1.5 - 10.5 hours of video (Feb-Mar) : FastV pruning (Mar) : LLaVA-NeXT-Video (Apr) : Video-MME (May) : LongVA and VideoLLM-online (Jun) : LongVideoBench (Jul) : Qwen2-VL (Sep) : SparseVLM, LongVU, PyramidDrop (Oct) : VisionZip (Dec)
    section Adaptive, streaming, optical
        2025 : Qwen2.5-VL absolute time (Feb) : Token-pruning reality check (Feb) : StreamingVLM (Oct) : DeepSeek-OCR and Glyph (Oct) : Qwen3-VL (Nov) : Optical compression is bad autoencoding (Dec)
        2026 : DeepSeek-OCR critique and DeepSeek-OCR 2 (Jan) : ZeroSense (Mar) : Video-MME-v2 (Apr) : Gemini agentic video (Sep) : Decode-tax analysis (Nov)
```

| Step | What changed | Why it was needed | Source |
|---|---|---|---|
| ToMe (Oct 2022) | Merge similar tokens inside a ViT, a few per layer, with no retraining; about 2x throughput for ViT-L on images and 2.2x on video for a 0.2 to 0.3% accuracy drop | Tokens that describe the same object are redundant | [Bolya et al.](https://arxiv.org/abs/2210.09461) |
| Video-LLaMA (Jun 2023) | Frozen image encoder per frame, a Video Q-Former across frames, an Audio Q-Former over ImageBind, all into a frozen LLM | First instruction-tuned model to take both the sound and the pictures of a video | [Zhang, Li and Bing](https://arxiv.org/abs/2306.02858) |
| Video-ChatGPT (Jun 2023) | Per-frame CLIP features averaged over space (one token per frame) and over time (one token per patch position), concatenated: $T + N$ tokens | Keep "when" and "where" with very few tokens; 100,000 video-instruction pairs | [Maaz et al.](https://arxiv.org/abs/2306.05424) |
| LLaMA-VID (Nov 2023) | Two tokens per frame: a **context** token conditioned on the user's question and a **content** token for the frame's visual cues | Hour-long videos in an ordinary context window | [Li et al.](https://arxiv.org/abs/2311.17043) |
| Gemini 1.5 (Feb 2024) | Raw long context: 10.5 hours of video at 1 fps (37,994 frames, 9.9M tokens) with near-perfect needle retrieval | Showed that if you can afford the tokens, you need not compress | [Gemini Team](https://arxiv.org/abs/2403.05530) |
| FastV (Mar 2024) | After layer 2, drop the half of image tokens that receive least attention; about 45% fewer FLOPs | Deep layers barely attend to image tokens | [Chen et al.](https://arxiv.org/abs/2403.06764) |
| LLaVA-NeXT-Video (Apr 2024) | An image model applied zero-shot to video by laying frames out as image tiles; pooled to 12×12 per frame; RoPE scaling for more frames | Reuse strong image models for video cheaply | [LLaVA team](https://llava-vl.github.io/blog/2024-04-30-llava-next-video) |
| LongVA (Jun 2024) | Extend the text model to 224K tokens, then align vision on images only; 2,000 frames or over 200K visual tokens; introduced V-NIAH, a visual needle-in-a-haystack test | Long-video training data is scarce; long text data is not | [Zhang et al.](https://arxiv.org/abs/2406.16852) |
| VideoLLM-online (Jun 2024) | Trained to decide, frame by frame, whether to speak in a live stream; over 10 fps on an A100 for 5-minute clips | Offline models answer only after the whole video arrives | [Chen et al.](https://arxiv.org/abs/2406.11816) |
| Qwen2-VL (Sep 2024) | Dynamic resolution, 3D patches over two frames, M-RoPE time axis; 2 fps with a 16,384-token cap per video | Native-resolution frames and a time coordinate | [Qwen](https://arxiv.org/abs/2409.12191) |
| SparseVLM, PyramidDrop, LongVU (Oct 2024) | Text-guided pruning across layers; staged dropping in a pyramid; frame dedup plus question-guided and spatial reduction for hour-long video | Fixed one-layer pruning is too blunt; long video needs reduction in time and space | [Zhang et al.](https://arxiv.org/abs/2410.04417); [Xing et al.](https://arxiv.org/abs/2410.17247); [Shen et al.](https://arxiv.org/abs/2410.17434) |
| VisionZip (Dec 2024) | Choose tokens inside the vision encoder by its own attention, merge the rest; 8x faster prefill claimed on LLaVA-NeXT 7B | Select before the LLM, so FlashAttention still works and prefill shrinks | [Yang et al.](https://arxiv.org/abs/2412.04467) |
| Pruning reality check (Feb 2025) | Random dropping and pooling match or beat FastV and SparseVLM on common benchmarks; FLOPs do not predict latency | Exposed weak baselines and measurement in the pruning literature | [Wen et al.](https://arxiv.org/abs/2502.11501) |
| Qwen2.5-VL (Feb 2025) | Dynamic fps in training, time IDs tied to absolute time, second-level event localization, videos "up to hours" | Timing questions need real seconds | [Qwen](https://arxiv.org/abs/2502.13923) |
| StreamingVLM (Oct 2025) | Bounded KV cache of attention sinks, a recent text window and a 16-second vision window; 8 fps on one H100 | Infinite streams cannot grow the cache forever | [Xu et al.](https://arxiv.org/abs/2510.09608) |
| DeepSeek-OCR, Glyph (Oct 2025) | Render text as page images so a vision encoder compresses it | Vision tokens may be denser than text tokens | [DeepSeek](https://arxiv.org/abs/2510.18234); [Cheng et al.](https://arxiv.org/abs/2510.17800) |
| Critiques (Dec 2025 to Nov 2026) | Pooling matches vision at equal budgets; accuracy leans on language priors; reasoning models decode longer on images | Tested whether the optical gains are real | [Lee et al.](https://arxiv.org/abs/2512.03643); [Liang et al.](https://arxiv.org/abs/2601.03714); [Ge](https://arxiv.org/abs/2611.30130) |
| Gemini agentic video (Sep 2026) | The model calls tools to read the transcript and fetch frames or audio for chosen time ranges | Most of a long video is irrelevant to any one question | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/) |

## ***How It Works***
---
*Every method decides which visual information survives and where in the pipeline it is cut. The two basic operations are dropping tokens judged unimportant and merging tokens judged similar; the important differences are whether the choice depends on the question, whether it needs the attention matrix, and whether the savings show up in real latency.*

### Where Compression Can Happen

```mermaid
flowchart LR
    V[Video file] --> S["1 Frame sampling<br/>fps, dedup, keyframes"]
    S --> E["2 Inside the vision encoder<br/>tubelets, ToMe merging,<br/>VisionZip selection"]
    E --> P["3 Projector<br/>pooling, pixel shuffle,<br/>Q-Former, temporal pooling"]
    P --> L["4 Inside the LLM<br/>FastV, SparseVLM,<br/>PyramidDrop"]
    L --> K["5 KV cache<br/>windows, sinks, memory banks<br/>(streaming)"]
    Q[Question] -. query-aware methods .-> S
    Q -.-> P
    Q -.-> L
    A["6 Agentic: model requests<br/>frames or transcript by time range"] -. replaces 1 to 3 .-> S
```

| Stage | Saves | Typical cost |
|---|---|---|
| 1 Sampling | Everything downstream | Misses short events entirely |
| 2 Encoder | Encoder compute, LLM prefill, cache | Needs access to encoder internals |
| 3 Projector | LLM prefill and cache | Fixed loss of detail; usually needs training |
| 4 Inside LLM | Prefill after layer K, cache after layer K | Early layers still see every token; may need attention scores |
| 5 KV cache | Memory over long streams | Evicted information is gone for later questions |
| 6 Agentic | Most tokens, if the model looks in the right place | Several model turns of latency; a missed search means a missed answer |

### Pruning by Attention Score

FastV's observation was that "the attention computation over visual tokens is extremely inefficient in the deep layers": in LLaVA-1.5 captioning, image tokens after layer 2 received on average 0.21% of the attention given to system prompt tokens ([Chen et al., Mar 2024](https://arxiv.org/abs/2403.06764)). So:

1. Run layers $1 \dots K$ on all $n$ tokens unchanged.
2. At layer $K$, score each image token $j$ by the attention it receives, averaged over queries $i$: $s_j = \frac{1}{|Q|}\sum_{i \in Q} A_{ij}$.
3. Keep the top $(1 - R)$ fraction of image tokens; run layers $K+1 \dots T$ on the rest.

With $K = 2$, $R = 50\%$, FastV reports about 45% fewer FLOPs "without sacrificing the performance" across several models, and for LLaVA-1.5-13B a drop from 154.6B to 84.6B FLOPs ([Chen et al.](https://arxiv.org/abs/2403.06764)). Later variants change *where* and *how much*: **SparseVLM** uses only the text tokens relevant to the question as raters and adapts the ratio per layer, reporting 54% fewer FLOPs and 37% lower CUDA latency at 97% of LLaVA's accuracy ([Zhang et al., Oct 2024](https://arxiv.org/abs/2410.04417)); **PyramidDrop** drops a share at the end of each of several stages, so the token count shrinks like a pyramid, reporting about 40% less training time and 55% fewer inference FLOPs on LLaVA-NeXT ([Xing et al., Oct 2024](https://arxiv.org/abs/2410.17247)).

**What went wrong.** Attention scores are a biased importance signal. FastV kept tokens near the *end* of the visual sequence far more often, because those tokens get "significantly higher attention scores" from position alone; on RefCOCO grounding at 77.8% reduction, FastV scored 18.8% and SparseVLM 4.8%, versus 23.2% for random dropping ([Wen et al., Feb 2025](https://arxiv.org/abs/2502.11501)). A later study found that past an intermediate "information horizon" layer, visual tokens carry almost no information and any pruning rule is as good as random there; the horizon sits deeper for OCR-heavy tasks (around layer 27 of Qwen2.5-VL-7B for OCRBench and TextVQA, versus about 20 for general questions) ([Wang et al., Dec 2025](https://arxiv.org/abs/2512.07580)). That is a direct reason detail-heavy tasks suffer most from pruning.

### Merging by Similarity

Merging keeps information instead of discarding it: two tokens that look alike become one token holding their average.

**ToMe's bipartite soft matching** ([Bolya et al., Oct 2022](https://arxiv.org/abs/2210.09461)), run in every layer between attention and the MLP:

1. Split the tokens alternately into two sets, A and B.
2. For each token in A, find its most similar token in B, using cosine similarity of their attention keys.
3. Keep the $r$ most similar pairs and merge each by averaging (weighted by how many original patches each already represents); leave the rest alone.

After merging, a token can stand for $s$ original patches, so ToMe adjusts attention to count it $s$ times:

$$A = \operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d}} + \log s\right)$$

**In plain words:** adding $\log s$ to a key's score multiplies its attention weight by $s$, as if the $s$ merged patches were still there as copies. **Small example (illustrative):** a merged token standing for 4 patches with raw score 1.0 gets $e^{1.0} \times 4 \approx 10.9$ before normalizing, the same as four separate copies at $e^{1.0} \approx 2.7$ each.

Similarity merging needs no attention matrix and no question, which makes it cheap and cache-friendly. Video has more to merge than images: ToMe noted it merges object parts "even across video frames" ([Bolya et al.](https://arxiv.org/abs/2210.09461)), and LongVU prunes spatial tokens whose cosine similarity to the same position in a window's first frame exceeds 0.8, removing about 40.4% of tokens on average ([Shen et al., Oct 2024](https://arxiv.org/abs/2410.17434)). **VisionZip** combines both ideas *inside the vision encoder*: keep the "dominant" tokens that the encoder's own attention concentrates on, and merge the rest into a few "contextual" tokens by key similarity. On LLaVA-1.5, 64 kept tokens out of 576 retained 94.0% of average benchmark performance training-free, and with only the projector briefly retuned, LLaVA-NeXT 13B ran faster than the unpruned 7B while scoring higher on TextVQA ([Yang et al., Dec 2024](https://arxiv.org/abs/2412.04467)).

| | Pruning (drop) | Merging (average) |
|---|---|---|
| Signal | Attention received, or relevance to the question | Feature similarity between tokens |
| What is lost | Dropped tokens entirely | Differences between merged tokens |
| Failure mode | Position bias; drops small objects that attract little attention | Blurs fine detail, such as two similar digits |
| Needs attention matrix | Often yes | No |

### Query-Aware or Query-Agnostic

A **query-aware** method decides what to keep using the question: LLaMA-VID's context token attends to the question ([Li et al., 2023](https://arxiv.org/abs/2311.17043)), SparseVLM rates tokens with question text ([Zhang et al., 2024](https://arxiv.org/abs/2410.04417)), and LongVU keeps full resolution for frames that match the query and pools the rest ([Shen et al., 2024](https://arxiv.org/abs/2410.17434)). A **query-agnostic** method compresses the video the same way whatever is asked (pooling, ToMe, VisionZip's encoder-side selection).

The trade-off is accuracy against reuse:

- **Query-aware** keeps what this question needs, which helps needle-style questions. The study above found text guidance mattered on Visual Haystack, where removing it from FastV lowered accuracy from 76.30 to 71.90, but that vision-only methods did better on common VQA ([Wen et al., 2025](https://arxiv.org/abs/2502.11501)).
- **Query-agnostic** produces one compressed video that every later question can reuse. In serving terms the video's tokens become a shared prefix whose KV cache can be computed once and reused for each follow-up (see [[Prefix Caching for Hybrid Models]] and [[KV Cache]]). A query-aware compressor must recompute for every new question, and the second question cannot see what the first one threw away. This is our reading of the serving implications, not a claim from the papers.

### Why Some Methods Break FlashAttention

[[FlashAttention]] computes attention in tiles and never writes the full $n \times n$ attention matrix to memory; that is where its speed and memory savings come from. Any method that ranks tokens by attention *received* needs exactly that matrix (or its column sums). Wen et al. note that FastV, SparseVLM and MustDrop "all fail to support the efficient Flash Attention operator", forcing the standard quadratic-memory path at the scoring layers; SparseVLM scores in four layers instead of one, and its latency was 26.8% higher than FastV's for only 2.8% more FLOPs ([Wen et al., 2025](https://arxiv.org/abs/2502.11501)). Their conclusion: "FLOPs are not a reliable metric for evaluating speed gains."

Ways around it:

- **Score outside the LLM.** VisionZip and similar methods use the vision encoder's attention (a much shorter sequence) or the [CLS] token's attention row, so the LLM runs FlashAttention untouched ([Yang et al., 2024](https://arxiv.org/abs/2412.04467)).
- **Score with a few queries only.** Computing attention for just the last token or the question tokens against all keys is one row block, cheap to materialize separately.
- **Use similarity instead of attention.** ToMe-style merging and diversity-based selection need only key vectors.
- **Drop randomly or by fixed pattern.** Random dropping and pooling need nothing and were competitive in the reality check ([Wen et al., 2025](https://arxiv.org/abs/2502.11501)).

### Prefill Savings - the Math

FastV gives the cost of one Transformer layer over $n$ tokens with width $d$ and MLP width $m$ as $4nd^2 + 2n^2d + 2ndm$ ([Chen et al., 2024](https://arxiv.org/abs/2403.06764)). Keeping all $n$ tokens for the first $K$ of $T$ layers and $\hat n = (1 - R)\,n$ after that:

$$\text{kept fraction} = \frac{K\,C(n) + (T - K)\,C(\hat n)}{T\,C(n)}, \qquad C(n) = 4nd^2 + 2n^2d + 2ndm$$

**In plain words:** the first $K$ layers cost the same as before; every later layer costs whatever a layer over the smaller token count costs. The $n^2$ term matters most for long video: halving tokens cuts that term by four, not two.

**Worked example (illustrative, Qwen2.5-7B shape: $T = 28$, $d = 3{,}584$, $m = 18{,}944$; $K = 2$, $R = 50\%$):**

| Video tokens | Quadratic share of a layer | Kept fraction of prefill | Saving |
|---|---|---|---|
| 15,360 (1 min at 256 tokens/s) | Small | 0.45 | 55% |
| 153,600 (10 min) | Larger | 0.34 | 66% |
| 921,600 (1 hour) | About 35x the linear terms | 0.31 | 69% |

At one minute the saving matches FastV's own "about 45%" order of magnitude; at an hour, where attention dominates, the same rule saves more. Two caveats keep real gains smaller: the first $K$ layers still pay full price (and their KV cache stays full size), and the extra kernels to score and gather tokens cost real time that FLOP counts ignore ([Wen et al., 2025](https://arxiv.org/abs/2502.11501)).

### Streaming and Memory

Live video (a camera, a game, a meeting) has no end, so the KV cache cannot keep every token. The approaches mirror text-side [[Context Engineering and Agent Memory|agent memory]]:

- **Learn when to speak.** VideoLLM-online's LIVE framework trains the model on streaming dialogue converted from timestamped annotations, so it decides at each frame whether to respond; over 10 fps on an A100 for 5-minute clips ([Chen et al., Jun 2024](https://arxiv.org/abs/2406.11816)).
- **Bounded cache with sinks and windows.** StreamingVLM keeps 512 attention-sink tokens, a 512-token window of recent text and a short vision window covering 16 seconds, reuses the cache across steps, and keeps RoPE positions contiguous so they never grow without bound; fine-tuned from Qwen2.5-VL-7B, it runs real-time commentary "at 8 FPS on a single NVIDIA H100" and won 66.18% of judged comparisons against GPT-4o mini on a 2-hour sports-commentary test ([Xu et al., Oct 2025](https://arxiv.org/abs/2510.09608)). The sink idea comes from StreamingLLM; see [[KV Cache]] and [[Attention Sinks and Gated Attention]].
- **Memory banks.** MovieChat, after the Atkinson-Shiffrin model of human memory, uses Transformer tokens "as the carriers of memory": a fixed-length short-term buffer of recent frame tokens, and a long-term store built by "merging the most similar tokens in the adjacent frames" (ToMe-style weighted averaging) as the buffer fills. It claims videos of over 10K frames on a 24 GB GPU ([Song et al., Jul 2023](https://arxiv.org/abs/2307.16449)).

The shared risk is that the model must decide what to forget before it knows the question.

### Optical Context Compression

*[[Multimodal Models#What Vision Tokens Cost|Multimodal Models]] introduces the idea and the first critique. This section goes into how the systems work and what the later evidence says.*

The premise: a page of text rendered as an image can be encoded in fewer vision tokens than the page has text tokens, so long context (old conversation, documents) could be stored "optically" and decoded on demand.

**DeepSeek-OCR (Oct 2025).** The DeepEncoder (about 380M parameters) chains a SAM-base stage (about 80M, mostly window attention, cheap at high resolution), a two-layer convolution that cuts tokens 16x, and a CLIP-large stage (about 300M) with global attention; a 1024×1024 page goes from 4,096 patches to 256 tokens. Modes run from Tiny (512×512, 64 tokens) through Small (100), Base (256) and Large (1280×1280, 400), plus tiled "Gundam" modes, into a DeepSeek3B-MoE-A570M decoder. DeepSeek reported about 97% OCR precision when text tokens are within 10x the vision tokens and about 60% at 20x; on OmniDocBench it beat GOT-OCR2.0 (256 tokens per page) with 100 tokens and MinerU2.0 (over 6,000) with under 800; and it suggested the approach for historical long-context compression and "memory forgetting mechanisms" ([DeepSeek, Oct 2025](https://arxiv.org/abs/2510.18234)).

**Glyph (Oct 2025).** Zhipu and Tsinghua continued pretraining GLM-4.1V-9B-Base on rendered long text, used an LLM-driven genetic search to choose rendering settings (font, resolution, layout), then fine-tuned with SFT, RL and an auxiliary OCR task. They report "3–4× token compression" at accuracy comparable to Qwen3-8B (3.3x on LongBench), up to 4.8x faster prefill and 4.4x faster decoding, and that at 8x compression a 128K-context model handled 1M-token MRCR tasks ([Cheng et al., Oct 2025](https://arxiv.org/abs/2510.17800)).

**DeepSeek-OCR 2 (Jan 2026).** DeepEncoder V2 replaces the CLIP stage with a small LLM-style encoder (Qwen2-0.5B) so it can "dynamically reorder visual tokens upon image semantics": learnable "causal flow" queries, as many as there are visual tokens, are appended after them with causal attention, and only the queries' outputs go to the decoder, so the page reaches the language model in a learned reading order rather than raster order. A page costs 256 to 1,120 tokens; OmniDocBench v1.5 rose from 87.36 to 91.09 and reading-order edit distance fell from 0.085 to 0.057 ([Wei, Sun and Li, Jan 2026](https://arxiv.org/abs/2601.20552)). It is an OCR model first, and its token counts are higher than DeepSeek-OCR's smallest modes, a hint that reading reliably costs tokens.

**The critiques, in order:**

| Paper | Test | Finding |
|---|---|---|
| [Lee, Yang and Berg-Kirkpatrick, Dec 2025](https://arxiv.org/abs/2512.03643) | Same decoder, three compressors: DeepSeek-OCR's vision encoder, parameter-free mean pooling of text embeddings, a small learned hierarchical encoder; reconstruction then language modeling on Wikipedia | Mean pooling matched vision at about 4x; the hierarchical encoder beat it; at about 8.6x vision (perplexity 5.18) did not beat simply truncating old context (5.13). "Strong reconstruction does not translate to language modeling utility." |
| [Liang et al., Jan 2026](https://arxiv.org/abs/2601.03714) | Perturb the text DeepSeek-OCR must read so language priors cannot help | On 112 Fox pages, precision on random text fell to 19.84% in Tiny mode (61.70% in the largest, see [[Multimodal Models#What Vision Tokens Cost|Multimodal Models]]); document VQA near chance (about 20% on four options); all modes collapsed by about 8,500 to 10,500 tokens of text, "a hard ceiling around 10,000 tokens" |
| [Gao et al. (ZeroSense), Mar 2026](https://arxiv.org/abs/2603.11846) | Benchmark with low semantic correlation between samples, so downstream accuracy cannot hide reading errors | "VTC quality and downstream task accuracy diverge significantly" |
| [Ge, Nov 2026](https://arxiv.org/abs/2611.30130) | Full cost including decoding, five reasoning VLMs, list prices | Reasoning models decode 1.5 to 3.5x longer on rendered text (Glyph only 1.13x); at a 5:1 output-to-input price ratio images cost 17 to 55% *more* than text for two of five models; end-to-end latency about 2.2x text |

The thread through all four: optical compression looks good when measured by OCR-style reconstruction on natural text, where the decoder can guess, and much less good when measured against simple baselines, on text that cannot be guessed, or by total cost including the reasoning tokens it triggers.

### How Video Understanding Is Measured

| Benchmark | Date | Size | Lengths | What it probes | Source |
|---|---|---|---|---|---|
| EgoSchema | Aug 2023 | Over 5,000 five-way questions on 3-minute Ego4D clips | 3 min | Long "temporal certificate": 5.7x the next dataset; humans about 76%, models then under 33% | [Mangalam et al.](https://arxiv.org/abs/2308.09126) |
| Video-MME | May 2024 | 900 videos (254 h), 2,700 questions, 6 domains, with subtitles and audio | 11 s to 1 h | Broad perception and reasoning across short, medium and long | [Fu et al.](https://arxiv.org/abs/2405.21075) |
| MLVU | Jun 2024 | Multi-task long-video suite, 23 models evaluated | Long, extendable | Diverse tasks; models "degrade severely" as videos get longer | [Zhou et al.](https://arxiv.org/abs/2406.04264) |
| V-NIAH | Jun 2024 | Synthetic: a question-answer "needle" frame inserted into hours of video at 1 fps | Up to about 3,000 frames | Pure retrieval over length | [Zhang et al.](https://arxiv.org/abs/2406.16852) |
| LongVideoBench | Jul 2024 | 3,763 videos, 6,678 questions | Up to 1 h | "Referring reasoning": find the referred moment, then answer | [Wu et al.](https://arxiv.org/abs/2407.15754) |
| Video-MME-v2 | Apr 2026 | 800 videos, 3,200 eight-option questions in groups of 4 | Average 10.4 min, 99% under 20 min | Consistency and multi-step coherence, scored non-linearly so lucky single answers count little; text-only filter; over 80% of videos from 2025 or later | [Video-MME Team](https://arxiv.org/abs/2604.05015) |

**The shortcut problem.** An Apple study sorted questions by what is needed to answer them. On Video-MME, 31.15% were answerable by a text-only model with no video at all, and a further 30.00% were still answerable after shuffling the frames (so they need what is in the video but not when); only 13.74% strictly needed frame order. MLVU, LongVideoBench and EgoSchema had 27 to 29% text-answerable questions; LVBench had 9.04%. Text-only GPT-4o reached up to 50% on Video-MME ([Feng et al., 2025](https://arxiv.org/abs/2505.14321)). Two consequences for compression research: a method that destroys temporal order can lose little on these benchmarks, and a method that drops nearly all visual tokens can still look respectable. LongVideoBench also found open models stopped improving beyond about 16 frames while GPT-4o and Gemini 1.5 Pro kept gaining with more, so "more frames" helps only models that can use them ([Wu et al., 2024](https://arxiv.org/abs/2407.15754)). The general version of this problem is in [[LLM Evaluation and Benchmarks]].

## ***Where It Is Now***
---
*As of December 2026, per-frame token costs have fallen (Gemini 3 charges 70 tokens per default video frame), hour-scale video is routine for frontier APIs, and the newest change is architectural rather than a better compressor: the model decides what to watch. Optical context compression survives as a niche with documented caveats.*

### What the APIs Charge per Frame

Google's video documentation (read Dec 2026) describes the classic static mode: 1 frame per second by default, 66 tokens per frame at low media resolution and 258 otherwise, plus 32 audio tokens per second. It now calls low the default, about 100 tokens per second of video, so a 1M-token window holds "videos up to 3 hours long by default"; an October 2026 copy of the page gave about 300 tokens per second and about 1 hour at high resolution ([Google docs](https://aistudio.google.com/docs/video-understanding)). The newer media-resolution page lists Gemini 3 at **70 tokens per video frame** for default, low and medium, and 280 at high ([Google docs](https://ai.google.dev/gemini-api/docs/media-resolution)); the same page notes counts "vary significantly between Gemini 3 and earlier Gemini models", so check which table applies to the model in use.

| Setting (Gemini API) | Tokens per frame | 1 hour at 1 fps, frames only |
|---|---|---|
| Gemini 3, default / low / medium | 70 | 252,000 |
| Gemini 3, high | 280 | 1,008,000 |
| Video-understanding page, standard resolution | 258 | 928,800 |
| Video-understanding page, low (now the default) | 66 | 237,600 |

(Hour totals are our arithmetic; audio adds 25 to 32 tokens per second depending on the page.)

Open models expose the same knobs as preprocessing limits rather than prices: maximum frames, maximum pixels per frame and total video tokens, as in Qwen2.5-VL's evaluation cap of 768 frames and 24,576 video tokens ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)).

### From Compressing to Looking - Agentic Video

On Sep 1, 2026 Google launched **agentic video understanding** in the Gemini API. Instead of sampling the whole file at a fixed rate, the model runs a think-act-observe loop and fetches only what it needs, by modality and time range: the transcript, frames at a chosen rate, or audio ([Google, Sep 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/)). It is enabled with one setting; the blog names Gemini 3.7 Flash, 3.6 Flash and 3.5 Flash-Lite, and the docs (read Dec 2026) list the Gemini 4 Carbon, Argon, Neon and Hydrogen models and 3.8, 3.6 and 3.5 Flash-class models. Custom fps and clipping remain static-mode features ([Google docs](https://aistudio.google.com/docs/video-understanding)).

Google's headline numbers are "up to" figures: up to 88% fewer tokens, up to 66% lower cost, up to 7% better quality ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/)). A secondary write-up reports Google's per-benchmark figures for Gemini 3.7 Flash, for example LVBench from about 300K to 36K tokens per query with accuracy from 85.1% to 88.6%, and notes the 66% cost figure does not match the 88% token figure without explanation ([NYU Shanghai RITS, Sep 2026](https://rits.shanghai.nyu.edu/ai/gemini-agentic-video-understanding/)). These are vendor-reported and not independently reproduced.

This is the video version of what [[Tool Use and MCP]] and [[Context Engineering and Agent Memory]] did for text: stop stuffing the window, retrieve on demand. It also sidesteps the query-aware versus query-agnostic dilemma: the full video stays available, so a second question can look somewhere the first did not.

### Open Models and New Compression Papers

- **Qwen3-VL (Nov 2025)** made text timestamps the time signal and supports 256K interleaved context ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)); Kimi K2.5 (Feb 2026) pools 4 frames into one chunk inside its 3D encoder ([Moonshot, 2026](https://arxiv.org/html/2602.02276)); Qwen3.5-Omni (Apr 2026) handles about 400 s of 720p video at 1 fps alongside over 10 hours of audio ([Qwen, Apr 2026](https://arxiv.org/abs/2604.15804)). The model table is in [[Multimodal Models#What Shipped in 2025 and 2026|Multimodal Models]].
- **Learned compressors replaced hand rules in 2026 papers.** CoPE-VideoLM (Stanford, Microsoft, ETH; Feb 2026) skips re-encoding most frames: it keeps codec I-frames as image tokens and turns P-frames' motion vectors and residuals into compact "Δ-tokens", reporting up to 93% fewer tokens and up to 86% lower time-to-first-token than its LLaVA-Video-7B base ([Sarkar et al., Feb 2026](https://arxiv.org/abs/2602.13191)). Tempo (Meta, KAUST; Apr 2026) has a 2B VLM compress each segment into query-conditioned memory tokens for a 4B LLM, averaging about 3 tokens per frame and scoring 52.3 on the 4,101-second LVBench under an 8K visual-token budget ([Fei et al., Apr 2026](https://arxiv.org/abs/2604.08120)). XComp (UIUC, Amazon; 2026) trains the LLM layers to compress progressively from 16 tokens per frame to one at the last layer, with small gains over its 2B base (+3.3 on LVBench, under +1 on Video-MME long and MLVU, single runs) ([Zhang et al., 2026](https://arxiv.org/abs/2604.14149)). All self-reported.
- **Pruning research turned self-critical.** After the 2025 reality check, papers now report latency and compare against random and pooling baselines; the "information horizon" study recommends keeping clever pruning in shallow layers and dropping randomly in deep ones ([Wang et al., 2025, v2 Mar 2026](https://arxiv.org/abs/2512.07580)).
- **Benchmarks moved against shortcuts, and scores fell.** On Video-MME-v2 (Apr 2026), whose grouped questions punish lucky guesses, the best model, Gemini-3-Pro with subtitles and audio, scored 49.4 on the non-linear score (66.1% plain accuracy) against 90.7 for human experts, and the best open thinking model, Qwen3.5-397B-A17B with 512 frames, scored 39.1 ([Video-MME Team, Apr 2026](https://arxiv.org/abs/2604.05015)); and the Apple decomposition gives a recipe for filtering text-answerable questions ([Feng et al.](https://arxiv.org/abs/2505.14321)).

### Optical Compression After the Critiques

By late 2026 the best-supported reading is narrow: rendered text is an efficient *input format for documents that are already images* (scans, PDFs, screenshots), where OCR models like DeepSeek-OCR 2 are genuinely useful, and a debatable *memory format for text that started as text*. The decode-tax paper, with experiments run in October and November 2026, found optical input cheaper overall for Kimi-K3 and DeepSeek-V4.1-Flash on QuALITY but more expensive for Qwen and GLM models, and that no training-free signal predicted which before generating ([Ge, Nov 2026](https://arxiv.org/abs/2611.30130)). Single-author, one benchmark family; treat as indicative.

## ***Trade-offs & Open Problems***
---
*Every saved token is a bet that the question won't need it. The bets fail predictably on fine detail, counting and exact timing, and benchmarks that can be answered from text priors hide the failures.*

| Choice | Option A | Option B | What decides it |
|---|---|---|---|
| Where to cut | Before the LLM (sampling, encoder, projector) | Inside the LLM (after layer K) | Before saves prefill and cache and keeps FlashAttention; inside sees the question and the model's own attention |
| How to cut | Drop by score | Merge by similarity | Dropping is simple but position-biased; merging keeps more but blurs detail |
| Question in the loop | Query-aware | Query-agnostic | One question per video vs many follow-ups over a cached video |
| Fixed budget | Fixed tokens per video | Tokens grow with duration | Predictable cost vs detail on long videos |
| Watch everything | Static sampling | Agentic retrieval | Completeness and one pass vs tokens saved at the price of several turns |
| Memory for text | Text tokens, truncation or summaries | Rendered images (optical) | Simple baselines matched optical at equal budgets ([Lee et al.](https://arxiv.org/abs/2512.03643)) |

**Open problems:**

- **Fine detail.** OCR, small objects and counting keep visual information useful deeper into the network, so they lose most under pruning ([Wang et al.](https://arxiv.org/abs/2512.07580)); counting is weak even without compression ([[Multimodal Models#Seeing Is Still the Weak Link|Multimodal Models]]).
- **Benchmarks that reward not looking.** With about 30% of Video-MME answerable from text alone ([Feng et al.](https://arxiv.org/abs/2505.14321)), a compression method's "near-lossless" claim may mean the benchmark never needed the dropped tokens.
- **Latency, not FLOPs.** Scoring kernels, non-Flash attention paths and gathers erase paper savings ([Wen et al.](https://arxiv.org/abs/2502.11501)); agentic video adds model turns; optical input adds decoding ([Ge](https://arxiv.org/abs/2611.30130)).
- **Forgetting before the question.** Streaming systems must evict before they know what will be asked ([Xu et al.](https://arxiv.org/abs/2510.09608)).
- **Time.** Tubelets, temporal pooling and 1 fps sampling all blur sub-second events; text timestamps and absolute-time positions help localization but cannot recover frames that were never sampled.
- **Video for agents and world models.** Screen recordings for [[Computer-Use Agents]] and long egocentric streams for [[World Models]] need both fine detail (text on screen) and long memory, the two things compression trades against each other.

## ***Resources***
---
*Papers, docs and posts behind this note, grouped by role. Lab and vendor numbers are self-reported unless noted.*

**Foundations and early video LLMs**
- [Token Merging: Your ViT But Faster (ToMe)](https://arxiv.org/abs/2210.09461): Bolya et al. (Meta), Oct 2022.
- [Video-LLaMA](https://arxiv.org/abs/2306.02858): Zhang, Li and Bing (DAMO), Jun 2023.
- [Video-ChatGPT](https://arxiv.org/abs/2306.05424): Maaz et al. (MBZUAI), Jun 2023.
- [MovieChat](https://arxiv.org/abs/2307.16449): Song et al., Jul 2023.
- [LLaMA-VID: An Image is Worth 2 Tokens](https://arxiv.org/abs/2311.17043): Li et al. (CUHK), Nov 2023.
- [LLaVA-NeXT: A Strong Zero-shot Video Understanding Model](https://llava-vl.github.io/blog/2024-04-30-llava-next-video): LLaVA team, Apr 2024. Best short explainer of pooling and RoPE scaling for video.

**Long context and long video**
- [Gemini 1.5](https://arxiv.org/abs/2403.05530): Gemini Team (Google), Mar 2024.
- [Long Context Transfer from Language to Vision (LongVA)](https://arxiv.org/abs/2406.16852): Zhang et al., Jun 2024.
- [Qwen2-VL](https://arxiv.org/abs/2409.12191): Qwen, Sep 2024.
- [LongVU](https://arxiv.org/abs/2410.17434): Shen et al. (Meta), Oct 2024.
- [Qwen2.5-VL Technical Report](https://arxiv.org/abs/2502.13923): Qwen, Feb 2025.
- [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631): Qwen, Nov 2025.

**Token pruning and merging**
- [An Image is Worth 1/2 Tokens After Layer 2 (FastV)](https://arxiv.org/abs/2403.06764): Chen et al., Mar 2024.
- [SparseVLM](https://arxiv.org/abs/2410.04417): Zhang et al., Oct 2024.
- [PyramidDrop](https://arxiv.org/abs/2410.17247): Xing et al., Oct 2024.
- [VisionZip](https://arxiv.org/abs/2412.04467): Yang et al. (CUHK), Dec 2024.
- [Token Pruning in Multimodal LLMs: Are We Solving the Right Problem?](https://arxiv.org/abs/2502.11501): Wen et al., Feb 2025. The reality check: random and pooling baselines, FlashAttention, latency.
- [When Token Pruning is Worse than Random](https://arxiv.org/abs/2512.07580): Wang et al., Dec 2025 (v2 Mar 2026).

**Streaming**
- [VideoLLM-online](https://arxiv.org/abs/2406.11816): Chen et al. (NUS Show Lab), Jun 2024.
- [StreamingVLM](https://arxiv.org/abs/2510.09608): Xu et al. (MIT, NVIDIA), Oct 2025.

**2026 video compression**
- [CoPE-VideoLM: Codec Primitives for Efficient Video Language Models](https://arxiv.org/abs/2602.13191): Sarkar et al., Feb 2026.
- [Small Vision-Language Models are Smart Compressors for Long Video Understanding (Tempo)](https://arxiv.org/abs/2604.08120): Fei et al. (Meta, KAUST), Apr 2026.
- [One Token per Highly Selective Frame (XComp)](https://arxiv.org/abs/2604.14149): Zhang et al. (UIUC, Amazon), 2026.

**Optical context compression and critiques**
- [DeepSeek-OCR: Contexts Optical Compression](https://arxiv.org/abs/2510.18234): DeepSeek, Oct 2025.
- [Glyph: Scaling Context Windows via Visual-Text Compression](https://arxiv.org/abs/2510.17800): Cheng et al. (Zhipu, Tsinghua), Oct 2025.
- [Optical Context Compression Is Just (Bad) Autoencoding](https://arxiv.org/abs/2512.03643): Lee, Yang and Berg-Kirkpatrick, Dec 2025.
- [Visual Merit or Linguistic Crutch? A Close Look at DeepSeek-OCR](https://arxiv.org/abs/2601.03714): Liang et al., Jan 2026.
- [DeepSeek-OCR 2: Visual Causal Flow](https://arxiv.org/abs/2601.20552): Wei, Sun and Li (DeepSeek), Jan 2026.
- [ZeroSense: How Vision matters in Long Context Compression](https://arxiv.org/abs/2603.11846): Gao et al., Mar 2026.
- [When Does Optical Context Compression Pay Off?](https://arxiv.org/abs/2611.30130): Ge (Bitdeer), Nov 2026. Single author.

**Benchmarks**
- [EgoSchema](https://arxiv.org/abs/2308.09126): Mangalam et al., Aug 2023.
- [Video-MME](https://arxiv.org/abs/2405.21075): Fu et al., May 2024.
- [MLVU](https://arxiv.org/abs/2406.04264): Zhou et al., Jun 2024.
- [LongVideoBench](https://arxiv.org/abs/2407.15754): Wu et al., Jul 2024.
- [Breaking Down Video LLM Benchmarks](https://arxiv.org/abs/2505.14321): Feng et al. (Apple), 2025. How much is answerable without the video.
- [Video-MME-v2](https://arxiv.org/abs/2604.05015): Video-MME Team, Apr 2026. Group-based, non-linear scoring; best model 49.4 vs human 90.7.

**Where it is now**
- [Gemini API: Video understanding](https://aistudio.google.com/docs/video-understanding): Google, read Dec 2026 (static and agentic modes, per-frame tokens).
- [Gemini API: Media resolution](https://ai.google.dev/gemini-api/docs/media-resolution): Google, read Dec 2026.
- [Introducing agentic video understanding with Gemini](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/): Google, Sep 1, 2026.
- [Gemini Adds Agentic Video Understanding](https://rits.shanghai.nyu.edu/ai/gemini-agentic-video-understanding/): NYU Shanghai RITS, Sep 3, 2026 (secondary; per-benchmark figures).

## ***Related Notes***
---
*Where the pieces of video understanding come from, and the systems notes that explain what its tokens cost.*

- [[Multimodal Models]] — The image token budget, M-RoPE and the first DeepSeek-OCR critique this note builds on.
- [[Vision Encoders and Contrastive Pretraining]] — The ViT and SigLIP encoders that produce the per-frame patches being compressed.
- [[Image and Video Generation]] — The generation side, where video tokenizers compress space and time for a different reason.
- [[Long Context]] — Context extension that LongVA transferred from text to video.
- [[KV Cache]] — Where every kept vision token is paid for again; sinks and windows for streams.
- [[Attention Sinks and Gated Attention]] — Why StreamingVLM keeps its first tokens.
- [[Sparse Attention]] — Cutting attention cost by pattern instead of by dropping tokens.
- [[FlashAttention]] — Why attention-score pruning and fused attention do not mix.
- [[Positional Encoding]] — RoPE scaling and time axes for video positions.
- [[Pruning]] — Weight pruning; this note's pruning removes tokens, not parameters.
- [[LLM Serving]] — Prefill-heavy multimodal requests and memory-bound decoding.
- [[Prefix Caching for Hybrid Models]] — Reusing a video's cached prefix across follow-up questions.
- [[Context Engineering and Agent Memory]] — Retrieval on demand, the text version of agentic video; optical memory.
- [[Tool Use and MCP]] — The tool-calling loop agentic video runs on.
- [[LLM Evaluation and Benchmarks]] — Language-prior shortcuts that make video benchmarks easier than they look.
- [[Computer-Use Agents]] — Screen recordings and screenshot histories as long visual context.
- [[World Models]] — Models that must remember long video streams to predict what happens next.
- [[Speech and Audio Models]] — The audio track, which video models tokenize alongside frames.
