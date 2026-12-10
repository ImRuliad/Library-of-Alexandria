---
tags:
  - ai-ml
  - frontier
  - agents
  - computer-use
  - grounding
status: draft
sources:
  - https://arxiv.org/abs/2310.11441
  - https://arxiv.org/abs/2401.10935
  - https://arxiv.org/abs/2410.05243
  - https://arxiv.org/abs/2410.23218
  - https://arxiv.org/abs/2412.16256
  - https://arxiv.org/abs/2503.15661
  - https://arxiv.org/abs/2503.21620
  - https://arxiv.org/abs/2504.07981
  - https://arxiv.org/abs/2504.10458
  - https://arxiv.org/abs/2505.13227
  - https://arxiv.org/abs/2505.15810
  - https://arxiv.org/abs/2506.03143
  - https://arxiv.org/abs/2507.05791
  - https://arxiv.org/abs/2507.15846
  - https://arxiv.org/abs/2502.13923
  - https://arxiv.org/abs/2511.21631
  - https://arxiv.org/abs/2512.22047
  - https://arxiv.org/abs/2602.06391
  - https://arxiv.org/abs/2609.18690
  - https://arxiv.org/abs/2609.32036
  - https://arxiv.org/abs/2610.19100
  - https://arxiv.org/abs/2610.31274
  - https://huggingface.co/papers/2609.00028
  - https://huggingface.co/inclusionAI/UI-Venus-2-9B
  - https://github.com/Yan98/GTA1
  - https://www.microsoft.com/en-us/research/publication/gui-actor-coordinate-free-visual-grounding-for-gui-agents/
  - https://gui-agent.github.io/grounding-leaderboard
  - https://openai.com/index/gpt-6-astra/
  - https://anthropic.com/news/developing-computer-use
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
  - https://llm-stats.com/benchmarks/screenspot-pro
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Grounding Outputs|What Grounding Outputs]]
    - [[#Point-in-Box Accuracy|Point-in-Box Accuracy]]
    - [[#The Benchmark Family|The Benchmark Family]]
    - [[#Pixels, Patches and Tiny Targets|Pixels, Patches and Tiny Targets]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Marks, Text Coordinates and Action Heads|Marks, Text Coordinates and Action Heads]]
    - [[#Absolute and Normalized Coordinates|Absolute and Normalized Coordinates]]
    - [[#Zoom-In and Cascaded Search|Zoom-In and Cascaded Search]]
    - [[#RL With Point-in-Box and Gaussian Rewards|RL With Point-in-Box and Gaussian Rewards]]
    - [[#Data Pipelines|Data Pipelines]]
    - [[#Grounders Inside Agents|Grounders Inside Agents]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Frontier Models, Dated|Frontier Models, Dated]]
    - [[#Open Grounding Models, Dated|Open Grounding Models, Dated]]
    - [[#Saturation and Harder Successors|Saturation and Harder Successors]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*GUI grounding is the perception step of a computer-use agent: given "click the export icon" and a screenshot, return the pixel or element to act on. It matters because every later step depends on it, and because it went from the field's main bottleneck in 2024 to nearly solved on its standard benchmark by late 2026.*

- **What it is:** a function from (screenshot, instruction) to a location, usually a point $(x, y)$, sometimes a box or an element ID. Scored by whether the predicted point lands inside the target's box. It is the "Grounding, From Words to Pixels" problem in [[Computer-Use Agents]], studied on its own.
- **Benchmarks climbed in difficulty:** ScreenSpot (Jan 2024, about 1,200 instructions, targets average 2.01% of the screen), ScreenSpot-v2 (Oct 2024, fixed 11.32% annotation errors), ScreenSpot-Pro (Apr 2025, 1,581 instructions in 23 professional apps, targets average 0.07% of the screen), then UI-Vision, OSWorld-G and, in late 2026, diagnostic sets like PointerBench and ScreenHaystack.
- **Four technical levers did most of the work:** big synthetic grounding datasets (UGround 10M elements, OS-Atlas 13M, Jedi 4M), higher input resolution, zoom-in or cascaded search at inference, and RL with point-in-box or Gaussian rewards on small curated sets (UI-R1 used 136 tasks).
- **Output design is still argued over:** numbered marks over elements (Set-of-Mark), coordinates written as text tokens (the default), or coordinate-free heads that attend to image patches (GUI-Actor, Jun 2025).
- **Where it is now (Dec 2026):** OpenAI reports GPT-6 Astra at 92.7% on ScreenSpot-Pro without tools and Claude Fable 5 at 87.3% (Sep 2026, vendor table). The best open grounders sit around 60 to 74% (UI-Venus-2-9B 73.0%; MAI-UI-32B 73.5% with zoom-in, 67.9% without; self-reported). Newer benchmarks show the gap has moved to sub-element precision (between two characters, onto a cell border) and to position-dependent "blind zones".

## ***The Problem***
---
*A planner can know exactly what to do ("open the layer blend mode menu") and still fail because it clicks 15 pixels off. Grounding turns words into a location on a large, dense, unfamiliar screen, and the target is often a tiny icon with no text.*

An agent's instruction refers to an element by its text, its look, its role or its position ("the gear icon to the right of the search bar"). The model has to find that element in a screenshot it sees at reduced resolution, through a vision encoder that cuts the image into coarse patches, and then name a location precise enough that a click lands inside the element.

| Difficulty | Why it bites | Evidence |
|---|---|---|
| **Tiny targets** | Professional apps pack hundreds of controls into a 4K screen | ScreenSpot-Pro targets cover 0.07% of the screenshot on average, versus 2.01% in ScreenSpot ([Li et al., Apr 2025](https://arxiv.org/abs/2504.07981)) |
| **Icons without text** | Text can be matched by reading it; an icon must be recognized from its look and the app's conventions | At ScreenSpot-Pro's release, OS-Atlas-7B scored 28.1% on text targets but 4.0% on icons ([Li et al.](https://arxiv.org/abs/2504.07981)) |
| **General models could not do it** | Strong vision-language models could describe screens but not point | GPT-4V scored 16.2% on ScreenSpot (SeeClick paper, Jan 2024); GPT-4o scored 0.8% on ScreenSpot-Pro (Apr 2025) |
| **Coarse visual tokens** | A visual token covers a square of 28 to 32 pixels after merging, so a small icon may be less than one token | Qwen3-VL's effective token stride is 32 px ([ScreenHaystack, Sep 2026](https://arxiv.org/abs/2609.32036)); see [[Multimodal Models]] |
| **Ambiguity and absence** | Several "Save" buttons; or the element is not on screen and the right answer is to refuse | OSWorld-G includes 54 refusal cases ([Xie et al., May 2025](https://arxiv.org/abs/2505.13227)) |
| **Position effects** | The same icon is found in one part of the screen and missed in another | Moving a target into a model's "blind zone" cut accuracy by 17.6 points on average ([ScreenHaystack](https://arxiv.org/abs/2609.32036)) |

Grounding is worth studying separately because it is cheap to measure (one screenshot, one answer, no environment), and because better grounding tracked better agent scores from the start ([Cheng et al., Jan 2024](https://arxiv.org/abs/2401.10935)).

## ***Foundations***
---
*Grounding has three possible outputs, one standard metric, a family of benchmarks that grew harder as models caught up, and a hidden constraint: the resolution at which the model sees the screen.*

### What Grounding Outputs

| Output | What the model says | Who supplies the candidates | Example |
|---|---|---|---|
| **Element ID** | "click 14" or `ref_4` | A parser, detector or accessibility tree draws or lists elements first | Set-of-Mark prompting ([Yang et al., Oct 2023](https://arxiv.org/abs/2310.11441)); browser tools that act on tree references ([[Computer-Use Agents]]) |
| **Point** | `click(0.49, 0.40)` or `(812, 44)` | Nobody: the model picks any pixel | SeeClick, UGround, OS-Atlas, most 2025 to 2026 grounders |
| **Box** | `(x1, y1, x2, y2)` | Nobody | OS-Atlas also trains on boxes; benchmarks score a box by its center point ([Li et al.](https://arxiv.org/abs/2504.07981)) |

Element IDs make grounding a multiple-choice question, so they work with any capable model, but they depend on the parser finding every element and on marks staying readable on dense screens; OSWorld found Set-of-Mark hurt GPT-4V on high-resolution screens (details in [[Computer-Use Agents#Screenshots, Accessibility Trees and Marks|Computer-Use Agents]]). Points need no parser and can hit anything visible, which is why pixel-native agents took over once models were trained for it.

### Point-in-Box Accuracy

Almost every grounding benchmark uses one metric. For $N$ examples, each with a ground-truth box $[x_1, x_2] \times [y_1, y_2]$ and a predicted point $(\hat{x}, \hat{y})$:

$$
\text{Acc} = \frac{1}{N}\sum_{i=1}^{N} \mathbb{1}\!\left[\,x_1^{(i)} \le \hat{x}^{(i)} \le x_2^{(i)} \;\wedge\; y_1^{(i)} \le \hat{y}^{(i)} \le y_2^{(i)}\right]
$$

**In plain words:** the share of instructions where the predicted click lands inside the right element. A model that predicts a box is scored by the box's center ([Li et al.](https://arxiv.org/abs/2504.07981)).

**Small example (illustrative numbers):** a 3840 by 2160 screenshot has 8,294,400 pixels. A target at ScreenSpot-Pro's average size (0.07%) covers about 5,800 pixels, roughly a 76 by 76 square. If the model's click is 40 pixels from the center in either direction, it misses, and the metric gives the same 0 as a click on the wrong side of the screen. That all-or-nothing property is what later RL work tried to soften (see [[#RL With Point-in-Box and Gaussian Rewards|RL With Point-in-Box and Gaussian Rewards]]).

Benchmarks report the average over sub-splits (text versus icon, platform, app category), so a headline number can hide a weak category: icons lagged text by over 20 points at ScreenSpot-Pro's release.

### The Benchmark Family

| Benchmark (date) | What it contains | What it added |
|---|---|---|
| **ScreenSpot** (Jan 2024) | 600+ screenshots, about 1,200 instructions; iOS, Android, macOS, Windows, web; text and icon/widget targets ([Cheng et al.](https://arxiv.org/abs/2401.10935)) | First realistic cross-platform grounding test |
| **ScreenSpot-v2** (Oct 2024) | Same size; 11.32% of ScreenSpot's annotations had errors (misspellings, ambiguous or near-duplicate questions, wrong boxes) and were fixed ([Wu et al., OS-Atlas](https://arxiv.org/abs/2410.23218)) | Cleaner labels; became the standard "easy" grounding test |
| **ScreenSpot-Pro** (Apr 2025) | 1,581 instructions, each on a unique screenshot, 23 professional apps across five industries and three OSes, mostly above 1080p; 62.6% text targets ([Li et al.](https://arxiv.org/abs/2504.07981)) | High resolution and tiny targets; best model at release 18.9% |
| **UI-Vision** (Mar 2025) | Desktop-only, 83 applications, three tasks: element grounding, layout grounding, action prediction ([Nayak et al., ICML 2025](https://arxiv.org/abs/2503.15661)) | Layout and drag-and-drop, permissive license |
| **OSWorld-G** (May 2025) | 564 samples over 32 UI types: text matching, element recognition, layout understanding, fine-grained manipulation, refusal ([Xie et al., NeurIPS 2025](https://arxiv.org/abs/2505.13227)) | Grounding cases drawn from real OSWorld tasks, plus "not on screen" answers |
| **PointerBench** (Oct 2026) | 1,500 pairs at a fixed 1024 by 768: spreadsheet borders and sub-elements, character-level positions in long text, 100 professional apps ([Sacco et al.](https://arxiv.org/abs/2610.31274)) | Sub-element precision |
| **ScreenHaystack** (Sep 2026) | 48,000 probes: synthetic icons moved across a 40 by 40 grid on 3360 by 1924 backgrounds ([Stanford](https://arxiv.org/abs/2609.32036)) | Whether accuracy depends on where the target is |

The progression mirrors the full-agent benchmarks in [[Computer-Use Agents]]: once models passed a test, the next one used bigger screens, smaller targets or finer actions. A public leaderboard tracks ScreenSpot-Pro and ScreenSpot-v2 submissions (last updated Nov 10, 2026, [leaderboard](https://gui-agent.github.io/grounding-leaderboard)).

### Pixels, Patches and Tiny Targets

A vision-language model does not see pixels. It sees patch tokens: Qwen-family encoders merge each 2 by 2 block of patch features into one visual token ([Qwen3-VL report, Nov 2025](https://arxiv.org/abs/2511.21631)), so one token covers a square of about 28 to 32 pixels. [[Multimodal Models#From Pixels to Tokens - the Token Budget|Multimodal Models]] gives the token arithmetic.

**Small example (illustrative numbers):** the 76-pixel icon above, on a 4K screenshot downscaled to 1280 by 720 (a factor of 3), becomes about 25 pixels wide: smaller than one 32-pixel token. The model has to place a point inside a target its encoder cannot isolate. Keep the full 4K resolution and the screenshot costs about $120 \times 68 \approx 8{,}100$ tokens instead of about 900.

This is the trade the field kept running into:

- **More resolution** keeps small targets visible but multiplies tokens, attention cost and the [[KV Cache]]. POINTS-GUI-G trained at up to 2500 or 3072 pixels on a side and capped inference below 2000 by 2000 ([WeChat AI, Feb 2026](https://arxiv.org/abs/2602.06391)).
- **Less resolution** is cheap but loses icons. Anthropic recommends 1024 by 768 or 1280 by 720 screenshots for general desktop work and adds a `zoom` action that returns an upscaled crop ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)).
- **Zoom-in at inference** spends extra calls only where needed (see [[#Zoom-In and Cascaded Search|Zoom-In and Cascaded Search]]).

GUI-Actor's authors name the mismatch directly: dense screen coordinates are being predicted from "coarse, patch-level features" of a ViT ([Wu et al., Jun 2025](https://arxiv.org/abs/2506.03143)). The encoder side is covered in [[Vision Encoders and Contrastive Pretraining]] and [[Video Understanding and Visual Token Compression]].

## ***How We Got Here***
---
*Grounding began as a borrowed trick (marks on segmented regions), became its own pre-training target with ScreenSpot, scaled through synthetic data, hit a wall on professional screens, and then broke through with RL, zoom and resolution.*

```mermaid
timeline
  title GUI grounding
  section Borrowed tricks
    2023 : Set-of-Mark, numbered marks let GPT-4V pick regions
  section Grounding as a task
    2024 : SeeClick and ScreenSpot, GPT-4V at 16.2 percent
         : UGround and OS-Atlas, 10M and 13M element datasets
         : ScreenSpot-v2 fixes labels
  section The professional wall
    2025 : UI-Vision and ScreenSpot-Pro, best model 18.9 percent
         : UI-R1 and GUI-R1, RL on a few thousand samples
         : GUI-Actor coordinate-free head, Jedi and OSWorld-G
         : GUI-G2 Gaussian rewards, Qwen3-VL normalized coordinates
  section Near saturation
    2026 : POINTS-GUI-G and UI-Venus-2, open 8 to 9B models near 60 to 73 percent
         : GPT-6 Astra 92.7 percent on ScreenSpot-Pro
         : ScreenHaystack and PointerBench probe what remains
```

| When | Step | Why it mattered |
|---|---|---|
| Oct 2023 | **Set-of-Mark** ([Yang et al.](https://arxiv.org/abs/2310.11441)) | GPT-4V could not output reliable coordinates, but it could read a number drawn on a region. Marks turned grounding into selection and were the first practical route for general models. |
| Jan 2024 | **SeeClick + ScreenSpot** ([Cheng et al.](https://arxiv.org/abs/2401.10935)) | Continual pre-training of Qwen-VL-Chat on auto-collected grounding data, with clicks as relative coordinates in $[0,1]$ to two decimals. SeeClick 53.4% versus CogAgent (18B) 47.4% and GPT-4V 16.2%. Showed grounding is learnable and correlates with agent success. |
| Oct 2024 | **UGround** ([Gou et al.](https://arxiv.org/abs/2410.05243)) | About 10M elements on 1.3M screenshots, mostly synthesized from web pages, on a lightly adapted LLaVA. Argued agents should perceive "as humans do", from pixels, and reported up to 20 points absolute over prior grounders across six benchmarks. |
| Oct 2024 | **OS-Atlas + ScreenSpot-v2** ([Wu et al.](https://arxiv.org/abs/2410.23218)) | 13.58M elements on 2.24M screenshots across web, Windows, macOS, Linux and Android, built by a cross-platform synthesis toolkit; OS-Atlas-7B 82.47% on ScreenSpot. Also found and fixed 11.32% label errors. |
| Dec 2024 | **Aria-UI** ([Yang et al.](https://arxiv.org/abs/2412.16256)) | Pure-vision grounder with a pipeline that rewrites instructions in many styles (to match whatever a planner says) and feeds action history as context. |
| Mar to Apr 2025 | **UI-Vision, ScreenSpot-Pro** ([Nayak et al.](https://arxiv.org/abs/2503.15661), [Li et al.](https://arxiv.org/abs/2504.07981)) | Scores near 85% on ScreenSpot hid a collapse on professional desktop software: 18.9% best, icons 4%. Cascaded search (ScreenSeekeR) reached 48.1% with no retraining. |
| Mar to May 2025 | **UI-R1, GUI-R1, GUI-G1** ([Lu et al.](https://arxiv.org/abs/2503.21620), [Luo et al.](https://arxiv.org/abs/2504.10458), [Zhou et al.](https://arxiv.org/abs/2505.15810)) | DeepSeek-R1-style rule-based RL arrived. Point-in-box is a verifiable reward, so a few hundred to a few thousand samples (136 for UI-R1, 3K for GUI-R1) rivaled supervised training on millions. |
| May 2025 | **Jedi + OSWorld-G** ([Xie et al.](https://arxiv.org/abs/2505.13227)) | 4M synthesized examples by decomposing interfaces and synthesizing parts; as a grounder for GPT-4o it lifted OSWorld from 5% to 27%. |
| Jun 2025 | **GUI-Actor** ([Wu et al.](https://arxiv.org/abs/2506.03143)) | Questioned writing coordinates as text at all: an attention head over image patches, with a verifier, beat UI-TARS-72B on ScreenSpot-Pro at 7B. |
| Jul 2025 | **GTA1, GUI-G²** ([Yang et al.](https://arxiv.org/abs/2507.05791), [Tang et al.](https://arxiv.org/abs/2507.15846)) | RL grounding passed 50% on ScreenSpot-Pro at 7B; Gaussian rewards gave partial credit near the target. |
| Nov to Dec 2025 | **Qwen3-VL, MAI-UI** ([Qwen](https://arxiv.org/abs/2511.21631), [Zhou et al.](https://arxiv.org/abs/2512.22047)) | General base models shipped strong grounding out of the box (Qwen3-VL-235B 62.0%), with coordinates normalized to 0 to 1000; MAI-UI-32B reported 73.5% with zoom-in. |
| Sep to Oct 2026 | **GPT-6 Astra; ScreenHaystack, PointerBench** | Frontier models passed 90% on ScreenSpot-Pro, so research turned to where they still fail. |

The common driver: each fix exposed the next bottleneck. Data fixed ScreenSpot, which exposed resolution and icons; zoom and RL fixed much of ScreenSpot-Pro, which exposed sub-element precision and spatial unevenness.

## ***How It Works***
---
*A modern grounder is a vision-language model that writes a point. The engineering is in how the point is represented, how the model is allowed to look closer, what reward trains it, and where its data comes from.*

### Marks, Text Coordinates and Action Heads

```mermaid
flowchart LR
    S[Screenshot + instruction] --> A{Output design}
    A --> M[Marks: detector draws numbered boxes, model answers an ID]
    A --> T[Text coordinates: model writes x and y as tokens]
    A --> H[Action head: special token attends to image patches]
    M --> C[Click at the box center]
    T --> C2[Click at the parsed point]
    H --> V[Verifier picks among candidate regions] --> C3[Click at region center]
```

| Design | How it works | Strength | Weakness |
|---|---|---|---|
| **Marks / element IDs** | A parser (detector, OCR or accessibility tree) proposes elements; the model chooses one | Works with any model; no coordinate learning | Bounded by the parser's recall; marks clutter dense screens |
| **Coordinates as text** | The model emits digits, e.g. `(0.49, 0.40)` or `<point>[[512, 233]]</point>`, through the normal language head | No architecture change; one model for planning and grounding; trivial to train with SFT or RL | Spatial reasoning through digit tokens; a 2-pixel error and a 200-pixel error are equally "wrong tokens" to cross-entropy |
| **Coordinate-free action head** | GUI-Actor adds an `<ACTOR>` token whose attention over all visual patch tokens forms a heatmap; it can propose several regions in one pass, and a separate verifier picks one ([Wu et al.](https://arxiv.org/abs/2506.03143)) | Uses the patch grid the encoder already has; multiple candidates for free | Extra head (about 100M parameters at 7B) and verifier; region granularity tied to patch size |

GUI-Actor's argument against text coordinates is threefold: weak alignment between spatial meaning and digit tokens, ambiguous supervision (any point in a button is correct, but SFT trains toward one), and the mismatch between dense coordinates and patch features. Its 7B models scored 40.7% (Qwen2-VL backbone) and 44.6% (Qwen2.5-VL) on ScreenSpot-Pro, above UI-TARS-72B's 38.1%, and training only the head on a frozen backbone came close to prior state of the art ([Wu et al., Jun 2025](https://arxiv.org/abs/2506.03143); [Microsoft Research](https://www.microsoft.com/en-us/research/publication/gui-actor-coordinate-free-visual-grounding-for-gui-agents/)). A fourth option, a small regression head that outputs numbers directly as in object detection, appears rarely in the GUI papers read for this note; text coordinates remain the default because they keep one model and one output channel.

### Absolute and Normalized Coordinates

Text coordinates come in two conventions:

- **Normalized:** a fraction of the image size, scaled to a fixed range. SeeClick used $[0,1]$ with two decimals; OS-Atlas's InternVL models used $[0, 1000]$ ([Wu et al.](https://arxiv.org/abs/2410.23218)); Qwen3-VL moved to $[0, 1000]$, "different from Qwen2.5-VL", for robustness to resolution and aspect ratio and simpler post-processing ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)).
- **Absolute:** pixels of the image the model was shown. Qwen2.5-VL used coordinates based on the input image's actual size rather than normalized ones ([Qwen, Feb 2025](https://arxiv.org/abs/2502.13923)). Easy to read but tied to whatever resizing happened before the model saw it.

Converting a normalized prediction $(u, v)$ in range $[0, K]$ to real screen pixels, when the screenshot was $W \times H$ and the harness resized the real screen by factor $s$:

$$
x_{\text{screen}} = \frac{u}{K}\cdot\frac{W}{s}, \qquad y_{\text{screen}} = \frac{v}{K}\cdot\frac{H}{s}
$$

**In plain words:** turn the fraction into pixels of the image the model saw, then undo the harness's resize. [[Computer-Use Agents#Coordinates and Screen Scaling|Computer-Use Agents]] covers the second half; this note adds the first.

**Small example (illustrative numbers):** the real screen is 2560 by 1440 and the harness sends a 1280 by 720 screenshot ($s = 0.5$). A Qwen3-VL-style model answers $(500, 25)$ with $K = 1000$. That is pixel $(640, 18)$ in the screenshot and $(1280, 36)$ on the real screen.

Precision is part of the choice. With $K = 100$ (two decimals in $[0,1]$), one step on a 3840-pixel-wide screen is 38.4 pixels, half the width of an average ScreenSpot-Pro target; with $K = 1000$, a step is 3.84 pixels. Normalized coordinates also survive resizing between training and inference, which absolute coordinates do not, unless the training images were kept at native resolution.

### Zoom-In and Cascaded Search

*The cheapest way to see a small target is to look again, closer. Zoom-in methods spend two or more model calls to give the grounder a crop where the target is no longer tiny.*

```mermaid
flowchart TD
    I[Full screenshot + instruction] --> P[Planner or grounder proposes likely regions]
    P --> S[Score and filter candidate regions]
    S --> C{Crop small enough?}
    C -- no --> R[Crop and search again] --> P
    C -- yes --> G[Grounder predicts point in crop]
    G --> V{Planner verifies?}
    V -- no --> P
    V -- yes --> O[Map point back to full-screen coordinates]
```

**ScreenSeekeR** (ScreenSpot-Pro paper, Apr 2025) uses GPT-4o as a planner to guess where the target and its likely neighbors are, scores candidate boxes with a centrality vote and non-maximum suppression, and recursively crops until a patch is at most 1280 pixels, where OS-Atlas-7B grounds and the planner checks. It raised OS-Atlas-7B from 18.9% to 48.1% with no training ([Li et al.](https://arxiv.org/abs/2504.07981)). The paper's simplest baseline, ReGround, crops the region around the model's first prediction and grounds again; it reached 40.2% with OS-Atlas-7B, the best result without a planner ([Li et al.](https://arxiv.org/abs/2504.07981)).

By 2026 zoom-in is a standard add-on. RankGround (Sep 2026) measured the trade on ScreenSpot-Pro ([RankGround](https://arxiv.org/abs/2609.18690)):

| Backbone (size) | Direct, 1 call | ZoomIn, 2 calls | RankGround, 1 call + 2B reranker |
|---|---|---|---|
| Qwen3-VL (8B) | 48.7% at 814 ms | 62.0% at 1,486 ms | 64.3% |
| MAI-UI (8B) | 54.6% at 468 ms | 66.7% at 981 ms | 69.3% |
| UI-Venus (8B) | 58.9% at 480 ms | 69.0% at 1,008 ms | 71.0% |

ZoomIn adds 10 to 14 points at roughly double the latency; a multi-view method (MVP) needs three or more calls (4.6 s at 8B). RankGround replaces the first VLM call with a LoRA-tuned Qwen3-VL-Reranker-2B (about 145 ms) that picks one tile from an overlapping grid. In products the same idea is a tool: Claude's `zoom` action returns an upscaled crop on request ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)), and OpenAI's ScreenSpot-Pro figure is labeled "no tools", which suggests tool-assisted scores would differ ([OpenAI](https://openai.com/index/gpt-6-astra/)).

### RL With Point-in-Box and Gaussian Rewards

*Point-in-box is a verifiable reward: no reward model, no judge, just geometry. That made grounding one of the first places DeepSeek-R1-style RL was copied outside math and code.*

The recipe is [[RL for Reasoning#GRPO and Group-Relative Advantages|GRPO]] with a rule-based reward: sample $G$ answers per screenshot, reward each 1 if its point is inside the box (often plus a format reward), and push up answers above the group mean. What the 2025 papers found:

| Paper (date) | Setup | Finding |
|---|---|---|
| **UI-R1** ([Mar 2025](https://arxiv.org/abs/2503.21620)) | Qwen2.5-VL-3B, 136 hard mobile tasks, rule-based action and coordinate rewards | +22.1 points on ScreenSpot and +6.0 on ScreenSpot-Pro over the base model, with 136 samples versus OS-Atlas's 76K SFT set |
| **GUI-R1** ([Apr 2025](https://arxiv.org/abs/2504.10458)) | About 3K samples across Windows, Linux, macOS, Android and web | Beat OS-Atlas on eight benchmarks with "0.02% of the data (3K vs. 13M)" |
| **GUI-G1** ([May 2025](https://arxiv.org/abs/2505.15810)) | Qwen2.5-VL-3B, about 17K samples | Long chain-of-thought *hurt* grounding (it leans on image tokens, not reasoning), so use a "fast thinking" template; hit rewards push boxes small and IoU rewards push them large, so add a box-size term; GRPO's length normalization and std scaling mis-weight hard samples. Result 90.3% ScreenSpot, 37.1% ScreenSpot-Pro |
| **GUI-G²** ([Jul 2025](https://arxiv.org/abs/2507.15846)) | Qwen2.5-VL-7B | Replace the binary reward with Gaussian rewards (below). 92.0% ScreenSpot, 93.3% v2, 47.5% Pro versus UI-TARS-72B's 88.4, 90.3 and 38.1 |
| **POINTS-GUI-G** ([Feb 2026](https://arxiv.org/abs/2602.06391)) | 8B, GRPO with 8 rollouts | Kept the plain binary point-in-box reward but kept only samples with pass rate between 0% and 75% |

Data filtering matters because a group that is all right or all wrong has zero advantage and teaches nothing; GUI-G1 dropped samples that were always right or always wrong across eight rollouts. [[RL Environments and Verifiers]] works through that arithmetic.

GUI-G² argues the binary reward is too sparse: "predictions one pixel outside target regions receive the same zero reward as complete failures." It models the target as a 2D Gaussian centered on the box, with spread proportional to the box size, and rewards the predicted center $(c_x^p, c_y^p)$ by its density ([Tang et al., Jul 2025](https://arxiv.org/abs/2507.15846)):

$$
R_{\text{point}} = \exp\!\left(-\frac{1}{2}\left[\frac{(c_x^{p}-c_x^{gt})^2}{(\sigma_x^{gt})^2}+\frac{(c_y^{p}-c_y^{gt})^2}{(\sigma_y^{gt})^2}\right]\right), \qquad \sigma_x^{gt} = \alpha\,(x_2-x_1),\;\; \sigma_y^{gt} = \alpha\,(y_2-y_1)
$$

with $\alpha = 0.5$ in the paper. A second "coverage" reward compares a predicted Gaussian (from a predicted box) with the target's, so the model also learns the element's extent.

**In plain words:** full reward at the center of the element, falling off smoothly with distance, and falling off faster for small elements than for big ones, because the spread is half the element's size.

**Small example (illustrative numbers):** a button 40 pixels wide and 20 tall gives $\sigma_x = 20$, $\sigma_y = 10$.

| Prediction offset from center | Inside box? | Binary reward | $R_{\text{point}}$ |
|---|---|---|---|
| (0, 0) | yes | 1 | $1.00$ |
| (10, 5) | yes | 1 | $\exp(-\tfrac12[0.25+0.25]) \approx 0.78$ |
| (30, 0) | no, half-width is 20 | 0 | $\exp(-\tfrac12 \cdot 2.25) \approx 0.32$ |
| (100, 0) | no | 0 | $\exp(-12.5) \approx 0.000004$ |

The Gaussian rewards a near miss more than a wild miss, giving GRPO a gradient even when every sample in a group misses, and it nudges hits toward the center, where a real click is safest. The cost is a reward that no longer equals the metric being reported.

### Data Pipelines

*Human-labeled grounding data is scarce, so nearly every grounder is trained on synthetic data harvested from web pages, rendered interfaces or accessibility trees.*

| Pipeline (date) | Source of labels | Scale | Idea |
|---|---|---|---|
| **SeeClick** (Jan 2024) | Automatically curated web and mobile data | Not stated in the parts read | Grounding as pre-training for a general VLM ([Cheng et al.](https://arxiv.org/abs/2401.10935)) |
| **UGround** (Oct 2024) | Web pages: elements and their HTML give boxes and referring expressions | 10M elements, 1.3M screenshots | Web is a cheap, diverse proxy for all GUIs ([Gou et al.](https://arxiv.org/abs/2410.05243)) |
| **OS-Atlas** (Oct 2024) | Toolkit that crawls web, desktop and mobile interfaces | 13.58M elements, 2.24M screenshots, five platforms | Cross-platform coverage, especially desktop ([Wu et al.](https://arxiv.org/abs/2410.23218)) |
| **Aria-UI** (Dec 2024) | Synthetic instructions in many styles, plus action histories | Not stated in the parts read | Match the varied phrasing of real planners ([Yang et al.](https://arxiv.org/abs/2412.16256)) |
| **Jedi** (May 2025) | Decompose interfaces into components, synthesize new ones, render | About 4M examples, over 2.6M of them refusals | Fine-grained and layout cases, and teaching "not here" ([Xie et al.](https://arxiv.org/abs/2505.13227)) |
| **POINTS-GUI-G** (Feb 2026) | Open datasets unified to $[0,1]$, filtered with OmniParser-v2 and layout entropy; synthetic GUI-CodeGen (rendered pro-software UIs) and GUI-Overlay (stacked windows); OCR text set from DataComp | Not stated | Clean and harden open data rather than collect new ([WeChat AI](https://arxiv.org/abs/2602.06391)) |
| **ScreenRef / GroundGUI** (Oct 2026) | Desktop, web and mobile screenshots with box or point labels, including refusal cases | 586K screenshots, 633K+ expressions | SFT, then distillation-to-RL to fix sparse rewards ([GroundGUI](https://arxiv.org/abs/2610.19100)) |

The trend runs from "more" (10M+ elements) to "harder and cleaner" (filtered, synthesized professional UIs, refusals), alongside the RL finding that a few thousand hard examples can do the work of millions. ScreenHaystack adds a twist: training data that covers some screen regions unevenly produces blind zones, and augmenting toward them lifted Qwen3-VL-8B on ScreenSpot-Pro from 59.45% (Click-100k fine-tuning) to 61.47% ([Sep 2026](https://arxiv.org/abs/2609.32036)). See [[Synthetic Data]] for the general pattern.

### Grounders Inside Agents

A grounder is a component; an agent needs a planner too. Two architectures from [[Computer-Use Agents#How Native Agents Are Trained|Computer-Use Agents]]:

- **Modular (planner + grounder):** a general model writes "click the Insert tab" and a specialist turns it into a point. Jedi-7B as grounder lifted GPT-4o on OSWorld from 5.0% to 27.0% at 100 steps ([Xie et al.](https://arxiv.org/abs/2505.13227)). GTA1 paired a planner with an RL-trained grounder and test-time sampling of several candidate actions judged by a model, reaching 45.2% on OSWorld in Jul 2025 ([GTA1 repo](https://github.com/Yan98/GTA1)).
- **Native:** one model plans and grounds. Frontier models are native; their ScreenSpot-Pro scores are the grounding ability of the same model that runs the agent.

Aria-UI's use of action history and GUI-G1's finding that long reasoning hurts point prediction both suggest grounding is closer to fast perception than to deliberation, which is why some agents call a separate, quick grounding pass even inside a reasoning model.

## ***Where It Is Now***
---
*As of Dec 2026, frontier models report 87 to 93% on ScreenSpot-Pro, open 8 to 9B specialists report 60 to 73%, and new benchmarks show the remaining errors are sub-element precision, dense text and position-dependent blind spots.*

### Frontier Models, Dated

| Model | ScreenSpot-Pro | Source and caveats |
|---|---|---|
| GPT-6 Astra | 92.7% | OpenAI launch page, Sep 2026, "no tools", self-reported ([OpenAI](https://openai.com/index/gpt-6-astra/)) |
| Claude Opus 4.8 | 87.9% | Aggregator, self-reported, retrieved Oct 25, 2026 ([llm-stats](https://llm-stats.com/benchmarks/screenspot-pro)); not checked at Anthropic |
| Claude Fable 5 | 87.3% | OpenAI's table, Sep 2026; its footnote says the Fable ScreenSpot-Pro score comes from Mythos, "Fable with fewer safeguards" |
| GPT-5.2 | 86.3% | Aggregator, self-reported |
| Qwen3.8 Max | 84.5% | Aggregator, self-reported |
| Meta Muse Spark | 84.1% | Aggregator, self-reported |
| GPT-5.6 Sol | 76.9% | OpenAI's table, Sep 2026, no tools |
| Gemini 3 Pro | 72.7% | Aggregator, self-reported |

How to read these:

- **Settings are not uniform.** OpenAI lists GPT-5.6 Sol at 76.9% "no tools" while the aggregator lists GPT-5.2 at 86.3%; the likely difference is tools or zoom, which the aggregator does not record. Compare only within one table.
- **All of these are self-reported.** The aggregator marks all 28 of its ScreenSpot-Pro entries as self-reported, none verified (Dec 2026).
- **From 0.8% to 92.7% in 17 months.** GPT-4o scored 0.8% at ScreenSpot-Pro's release (Apr 2025). On static, single-screenshot grounding in professional apps, frontier models now miss fewer than one target in ten.

### Open Grounding Models, Dated

| Model (date) | Size | ScreenSpot-Pro | OSWorld-G | UI-Vision | Notes |
|---|---|---|---|---|---|
| **MAI-UI-32B** (Dec 2025) | 32B; family 2B, 8B, 32B, 235B-A22B | 73.5% | 70.9% | 49.2% | All three with zoom-in (67.9% ScreenSpot-Pro without; 8B 65.8%); MMBench-GUI L2 91.3%; Tongyi Lab, Alibaba ([Zhou et al.](https://arxiv.org/abs/2512.22047), self-reported) |
| **UI-Venus-2-9B** (Aug 2026) | 9B, from Qwen3.5-9B | 73.0% | 78.5% on "OSWorld-G-R" | 53.2% | VenusBench-GD 77.1%; 27B variant reports 74.1% ScreenSpot-Pro; Ant Group ([model card](https://huggingface.co/inclusionAI/UI-Venus-2-9B), [report](https://huggingface.co/papers/2609.00028)) |
| **GroundGUI-8B** (Oct 2026) | 8B, from Qwen3-VL-8B | 63.9% | 65.4% | 38.3% | ScreenSpot-v2 95.2% ([GroundGUI](https://arxiv.org/abs/2610.19100)) |
| **Qwen3-VL-235B-A22B** (Nov 2025) | 235B MoE | 62.0% | | | General model, instruct variant; 8B 54.6% ([Qwen](https://arxiv.org/abs/2511.21631)) |
| **POINTS-GUI-G-8B** (Feb 2026) | 8B | 59.9% | 66.0% | 49.9% | ScreenSpot-v2 95.7% ([WeChat AI](https://arxiv.org/abs/2602.06391)) |
| **GTA1-7B** (Jul 2025) | 7B | 50.1% | 55.1% | | ScreenSpot-v2 92.4% ([GTA1 repo](https://github.com/Yan98/GTA1)) |

Two patterns stand out. **ScreenSpot-v2 is saturated** for open models (95%+), so it no longer separates them. **Open models trail frontier models by about 20 points** on ScreenSpot-Pro on reported numbers (settings differ), but zoom-in narrows that: UI-Venus at 8B goes from 58.9% direct to 71.0% with RankGround ([Sep 2026](https://arxiv.org/abs/2609.18690)). Many open grounders are also small enough (2 to 9B) to run beside a larger planner or on device.

### Saturation and Harder Successors

With ScreenSpot-Pro above 90% at the frontier, late-2026 work asks what the remaining errors are:

- **Sub-element precision (PointerBench, Oct 2026).** Placing a cursor between two characters or on a spreadsheet cell border. Average over its three suites: Claude Fable 5 83.2% (Sheets 97.6, Text 69.6, Pro 82.4), Claude Opus 5 81.1%, GPT-5.6 Sol 77.7%. The best open specialist setup (MVP on Qwen3-VL-32B) reached 59.3%, and no specialist passed 34.0% on the Text suite ([Sacco et al.](https://arxiv.org/abs/2610.31274)). The authors' point is that ScreenSpot-Pro isolates localization but not actions whose geometry is a boundary or a gap, such as a cursor between characters.
- **Position dependence (ScreenHaystack, Sep 2026).** Moving the same icon into a model's blind zone cut accuracy by 17.6 points on average (GTA1-7B by 30.2), while random shifts within a region moved it by under 1 point. UI-TARS-1.5-7B's blind zones covered 62.81% of grid cells. Neither visual-token boundaries nor a systematic coordinate offset explained the pattern; uneven training coverage did. Only open models up to 32B were tested ([Stanford](https://arxiv.org/abs/2609.32036)).
- **Desktop breadth and layout.** UI-Vision remains far from saturated for open models (38 to 53%), and OSWorld-G keeps refusal and fine-grained manipulation in the mix.
- **Grounding is no longer the agent bottleneck.** With 90%+ static grounding, frontier agents' failures on OSWorld 2.0 are mostly long-horizon: lost constraints, skipped verification ([[Computer-Use Agents#Where It Is Now|Computer-Use Agents]]). A 2% per-click miss rate still matters over 300 steps, which is why recovery and zoom-on-demand stay in agent loops.

## ***Trade-offs & Open Problems***
---
*Every grounding design trades precision against tokens or latency, and the benchmarks that made progress visible are now too easy to tell frontier models apart.*

| Trade-off | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Marks vs pixels | Marks: any model can pick a number | Pixels: no parser, any target | Pixels for desktop; element references where an accessibility tree exists |
| Text coordinates vs action heads | One output channel, easy RL | Patch-aligned, multiple candidates | Text coordinates dominate; heads are a research line |
| Resolution vs tokens | Native 4K keeps icons visible | 720p costs about a ninth of the tokens | Moderate resolution plus zoom on demand |
| One pass vs zoom-in | About 0.5 to 0.8 s per query at 8B | 10 to 14 points more on ScreenSpot-Pro at about double the latency | Rerankers and tools make zoom cheaper |
| Binary vs dense reward | Binary equals the metric | Gaussian gives gradient on near misses | Both in use; binary with difficulty filtering still common |
| Specialist vs native | Small grounder beside any planner | One model, no hand-off | Frontier native; open specialists for modular and on-device agents |

**Open problems:**
- **Between-element targets.** Text cursors, cell borders, drag handles and sliders need points relative to structure, not inside a box. PointerBench's Text suite (best frontier 69.6%) is the clearest gap.
- **Spatial uniformity.** Blind zones show accuracy is not translation-invariant; augmentation helps a little (about 2 points) and the cause is not settled.
- **Benchmark headroom and comparability.** ScreenSpot-v2 is saturated, ScreenSpot-Pro is close at the frontier, and vendor numbers mix "no tools" and tool-assisted runs. See [[LLM Evaluation and Benchmarks]].
- **Reasoning versus perception.** GUI-G1 found longer thinking hurt grounding; how reasoning models should split deliberate planning from fast pointing is open ([[Reasoning Models]]).
- **Grounding under attack.** A grounder that faithfully clicks "the Confirm button" will click a fake one drawn by a malicious page; visual spoofing is part of [[Prompt Injection and Agent Security]].
- **Dynamic screens.** Benchmarks use static screenshots; real targets move, animate or appear after a hover, and one-shot point accuracy does not measure that.

## ***Resources***
---
*Benchmarks first, then the papers that define each approach, then late-2026 diagnostics and the vendor numbers.*

**Benchmarks**
- [SeeClick and ScreenSpot](https://arxiv.org/abs/2401.10935): Cheng et al., Jan 2024. First realistic grounding benchmark; grounding pre-training.
- [ScreenSpot-Pro](https://arxiv.org/abs/2504.07981): Li et al., Apr 2025. Professional high-resolution apps; ScreenSeekeR cascaded search.
- [UI-Vision](https://arxiv.org/abs/2503.15661): Nayak et al., Mar 2025 (ICML 2025). Desktop element, layout and action grounding.
- [Jedi and OSWorld-G](https://arxiv.org/abs/2505.13227): Xie et al., May 2025 (NeurIPS 2025). Grounding benchmark from OSWorld plus a 4M-example dataset.
- [ScreenHaystack](https://arxiv.org/abs/2609.32036): Stanford, Sep 2026. Blind zones in grounding.
- [PointerBench](https://arxiv.org/abs/2610.31274): Sacco et al., Oct 2026. Sub-element and character-level grounding.
- [GUI grounding leaderboard](https://gui-agent.github.io/grounding-leaderboard): ScreenSpot-Pro authors, updated Nov 2026. Submissions for ScreenSpot-Pro and v2.

**Papers: data and models**
- [Set-of-Mark Prompting](https://arxiv.org/abs/2310.11441): Yang et al., Oct 2023. Marks as a grounding interface.
- [UGround](https://arxiv.org/abs/2410.05243): Gou et al., Oct 2024 (ICLR 2025). 10M web-synthesized elements; pixel-only agents.
- [OS-Atlas](https://arxiv.org/abs/2410.23218): Wu et al., Oct 2024 (ICLR 2025). 13M-element cross-platform corpus and ScreenSpot-v2.
- [Aria-UI](https://arxiv.org/abs/2412.16256): Yang et al., Dec 2024 (ACL Findings 2025). Instruction diversity and action-history context.
- [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631): Qwen, Nov 2025. Normalized 0 to 1000 coordinates; strong built-in grounding.
- [MAI-UI](https://arxiv.org/abs/2512.22047): Zhou et al. (Tongyi Lab, Alibaba), Dec 2025. Open GUI agent family, 2B to 235B-A22B; 32B with zoom-in 73.5% ScreenSpot-Pro.
- [POINTS-GUI-G](https://arxiv.org/abs/2602.06391): WeChat AI, Feb 2026. Data cleaning, resolution and binary-reward RL recipe.
- [UI-Venus-2 report](https://huggingface.co/papers/2609.00028): inclusionAI (Ant Group), Aug 2026. 9B (from Qwen3.5-9B) and 27B grounders.
- [GroundGUI](https://arxiv.org/abs/2610.19100): Oct 2026. ScreenRef data and distillation-to-RL.

**Papers: output design, zoom and RL**
- [GUI-Actor](https://arxiv.org/abs/2506.03143): Wu et al., Jun 2025 (NeurIPS 2025, Microsoft Research). Coordinate-free attention action head and verifier.
- [UI-R1](https://arxiv.org/abs/2503.21620): Lu et al., Mar 2025. Rule-based RL on 136 samples.
- [GUI-R1](https://arxiv.org/abs/2504.10458): Luo et al., Apr 2025. RL on 3K samples across five platforms.
- [GUI-G1](https://arxiv.org/abs/2505.15810): Zhou et al., May 2025 (NeurIPS 2025). What goes wrong in R1-Zero-style grounding RL.
- [GTA1](https://arxiv.org/abs/2507.05791): Yang et al., Jul 2025. RL grounder plus test-time action sampling.
- [GUI-G²](https://arxiv.org/abs/2507.15846): Tang et al., Jul 2025 (AAAI). Gaussian point and coverage rewards.
- [RankGround](https://arxiv.org/abs/2609.18690): Sep 2026 (ACM MM 2026). Cost and accuracy of zoom-in methods; reranker-guided crops.

**Lab posts and docs**
- [Developing a computer use model](https://anthropic.com/news/developing-computer-use): Anthropic, Oct 2024. "Training Claude to count pixels accurately was critical."
- [Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool): Claude docs, current Dec 2026. Screenshot size guidance and the `zoom` action.
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/): OpenAI, Sep 2026. Frontier ScreenSpot-Pro table, self-reported.
- [ScreenSpot-Pro on llm-stats](https://llm-stats.com/benchmarks/screenspot-pro): aggregator, Oct 2026. Secondary; collects self-reported scores.

## ***Related Notes***
---
*The agent loop grounding serves, the vision stack it runs on, the RL and data that trained it, and the benchmarks and threats around it.*

- [[Computer-Use Agents]] — The parent note: the observe-act loop, observation types, screen scaling and full-task benchmarks that grounding feeds.
- [[Multimodal Models]] — How screenshots become patch tokens and why the token budget limits small-target perception.
- [[Vision Encoders and Contrastive Pretraining]] — The ViT and SigLIP-style encoders whose patch grid sets grounding's resolution floor.
- [[Video Understanding and Visual Token Compression]] — Token compression trades that also apply to high-resolution screenshots.
- [[RL for Reasoning]] — GRPO and verifiable rewards, the recipe copied for point-in-box RL.
- [[RL Environments and Verifiers]] — Why all-right or all-wrong groups teach nothing, and how UI environments are built.
- [[Synthetic Data]] — Web-harvested and rendered interfaces as the main source of grounding labels.
- [[LLM Evaluation and Benchmarks]] — Saturation, self-reported scores and benchmark successors.
- [[Reasoning Models]] — Why long reasoning helps planning but can hurt fast pointing.
- [[Prompt Injection and Agent Security]] — Spoofed buttons and on-screen text that a faithful grounder will act on.
- [[KV Cache]] — Why high-resolution screenshots across long trajectories are expensive.
