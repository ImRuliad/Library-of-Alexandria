---
tags:
  - ai-ml
  - foundations
  - vision
  - multimodal
  - contrastive-learning
  - self-supervised
status: draft
sources:
  - https://arxiv.org/abs/1912.11370
  - https://arxiv.org/abs/2010.11929
  - https://arxiv.org/abs/2012.12877
  - https://arxiv.org/abs/1807.03748
  - https://arxiv.org/abs/2103.00020
  - https://arxiv.org/abs/2102.05918
  - https://arxiv.org/abs/2111.02114
  - https://arxiv.org/abs/2210.08402
  - https://arxiv.org/abs/2209.06794
  - https://arxiv.org/abs/2304.14108
  - https://arxiv.org/abs/2309.16671
  - https://arxiv.org/abs/2507.22062
  - https://arxiv.org/abs/2212.07143
  - https://arxiv.org/abs/2303.15389
  - https://arxiv.org/abs/2402.04252
  - https://arxiv.org/abs/2312.14238
  - https://arxiv.org/abs/2303.15343
  - https://arxiv.org/abs/2502.14786
  - https://arxiv.org/abs/2305.13035
  - https://arxiv.org/abs/2307.06304
  - https://arxiv.org/abs/2409.12191
  - https://arxiv.org/abs/2502.13923
  - https://arxiv.org/abs/2504.07491
  - https://arxiv.org/abs/2111.06377
  - https://arxiv.org/abs/2304.07193
  - https://arxiv.org/abs/2508.10104
  - https://ai.meta.com/blog/dinov3-self-supervised-vision-model/
  - https://arxiv.org/abs/2411.14402
  - https://arxiv.org/abs/2504.01017
  - https://arxiv.org/abs/2504.13181
  - https://arxiv.org/abs/2306.07915
  - https://arxiv.org/abs/2205.01917
  - https://arxiv.org/abs/2309.16588
  - https://arxiv.org/abs/2401.06209
  - https://arxiv.org/abs/2312.06709
  - https://www.adept.ai/blog/fuyu-8b
  - https://arxiv.org/abs/2406.11832
  - https://arxiv.org/abs/2502.06788
  - https://arxiv.org/abs/2504.07951
  - https://huggingface.co/HuggingFaceM4/siglip-so400m-14-384-flash-attn2/blob/refs%2Fpr%2F1/config.json
  - https://arxiv.org/abs/2511.21631
  - https://arxiv.org/html/2602.02276
  - https://huggingface.co/docs/transformers/model_doc/qwen3_5
  - https://ai.google.dev/gemma/docs/capabilities/vision
  - https://dev.to/eteimz/gemma-4-soft-tokens-the-rise-and-fall-of-16x16-words-5a7c
  - https://github.com/MoonshotAI/Kimi-K3
  - https://www.kimi.com/news/kimi-k3-open-source
  - https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4/main/README.md
  - https://beevr.ai/blog/open-source-ai-models-november-2026
  - https://www.liquid.ai/blog/lfm3
  - https://arxiv.org/abs/2601.15369
  - https://arxiv.org/html/2602.08683v3
  - https://arxiv.org/html/2603.22387v2
  - https://arxiv.org/abs/2604.12012
  - https://ai.meta.com/research/publications/pushing-the-frontier-of-audiovisual-perception-with-large-scale-multimodal-correspondence-learning/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Patches as Tokens - the Vision Transformer|Patches as Tokens - the Vision Transformer]]
    - [[#Contrastive Learning in One Paragraph|Contrastive Learning in One Paragraph]]
    - [[#Zero-Shot Classification With Text Prompts|Zero-Shot Classification With Text Prompts]]
    - [[#Four Ways to Judge an Encoder|Four Ways to Judge an Encoder]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Inside a ViT Forward Pass|Inside a ViT Forward Pass]]
    - [[#The CLIP Loss and Its Temperature|The CLIP Loss and Its Temperature]]
    - [[#The SigLIP Loss and Why It Frees the Batch Size|The SigLIP Loss and Why It Frees the Batch Size]]
    - [[#SigLIP 2 - One Encoder, Five Losses|SigLIP 2 - One Encoder, Five Losses]]
    - [[#Captioning as Pretraining - CoCa, CapPa, AIMv2|Captioning as Pretraining - CoCa, CapPa, AIMv2]]
    - [[#Data - From WIT-400M to Curated Billions|Data - From WIT-400M to Curated Billions]]
    - [[#Scaling - OpenCLIP Laws, EVA-CLIP, InternViT|Scaling - OpenCLIP Laws, EVA-CLIP, InternViT]]
    - [[#Native Resolution and Aspect Ratio|Native Resolution and Aspect Ratio]]
    - [[#Self-Supervised Alternatives - MAE, DINO, Web-SSL, Perception Encoder|Self-Supervised Alternatives - MAE, DINO, Web-SSL, Perception Encoder]]
    - [[#Plugging an Encoder Into a VLM, or Not|Plugging an Encoder Into a VLM, or Not]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Encoders Inside Late-2026 Open VLMs|Encoders Inside Late-2026 Open VLMs]]
    - [[#New Encoders in 2026|New Encoders in 2026]]
    - [[#How Encoders Are Benchmarked|How Encoders Are Benchmarked]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A vision encoder turns an image into a set of vectors that a classifier, a retrieval system or a language model can use. Almost every one in use today is a Vision Transformer, and most were pretrained by matching images to their web captions (CLIP, SigLIP). The open questions in late 2026 are whether that caption-matching step is still needed, and how to feed images at their real size and shape.*

- **The architecture is settled:** cut the image into $p \times p$ patches, project each to a vector, add positions, run a [[Transformer]] encoder ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)). Convolutions lost the large-data regime in 2020 and the small-data regime soon after, once DeiT showed ViTs could train on ImageNet alone ([Touvron et al., 2020](https://arxiv.org/abs/2012.12877)).
- **The objective that won:** contrastive image-text pretraining. CLIP's batch-softmax loss on 400 million web pairs gave encoders whose features already line up with words ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)); SigLIP replaced the softmax with an independent yes-or-no per pair, which needs no batch-wide normalization and is why batch size stopped being a hardware fight ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)). The short version is in [[Multimodal Models#The Contrastive Objective - CLIP and SigLIP|Multimodal Models]]; this note goes deeper.
- **Data mattered more than the loss:** the same architecture trained on different web crawls scales differently ([Cherti et al., 2022](https://arxiv.org/abs/2212.07143)), and curation alone (DataComp, MetaCLIP) beat CLIP's original data at equal compute ([Gadre et al., 2023](https://arxiv.org/abs/2304.14108); [Xu et al., 2023](https://arxiv.org/abs/2309.16671)).
- **The alternatives caught up:** language-free self-supervised encoders (DINOv3 at 7B parameters, Web-SSL) now match or beat caption-trained ones on many tasks, by their authors' own reports ([Meta, Aug 2025](https://ai.meta.com/blog/dinov3-self-supervised-vision-model/)), and captioning or autoregressive objectives (CapPa, AIMv2) are competitive for language-model use.
- **Where it is now (Dec 2026):** most open VLMs still start from a SigLIP-family encoder (Qwen3-VL and Qwen3.5, Kimi K2.5), but the newest Kimi K3 trains its 401M MoonViT-V2 from scratch with next-token prediction and reports matching a SigLIP-initialized baseline ([Moonshot, Jul 2026](https://www.kimi.com/news/kimi-k3-open-source)). Native-resolution input with 2D rotary positions is now the default. I found no "SigLIP 3" as of Dec 9, 2026; the 2026 encoder papers are TIPSv2, OpenVision 3, OneVision-Encoder and Meta's EUPE.

## ***The Problem***
---
*A model that answers questions about pictures needs a compact, general summary of each picture. Labeled datasets are too small and too narrow to teach that, so the field had to find a training signal that scales with the web and a way to keep detail when images come in every size.*

| Need | Why it is hard | What the field tried |
|---|---|---|
| General features, not 1,000 categories | ImageNet-1k has 1.28 million labeled images and a fixed label set ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)) | Bigger labeled sets (JFT-300M), then web captions as free labels, then no labels at all (self-supervision) |
| Features that line up with words | A classifier's features mean "which of my classes", not "what a sentence describes" | Contrastive image-text training (CLIP, ALIGN, SigLIP) and captioning objectives (CoCa, CapPa) |
| Detail: text, small objects, layout | A 224×224 input squashes a receipt or a screenshot past legibility; tokens grow with the square of resolution | Higher resolution, native aspect ratio (NaViT, NaFlex), token merging |
| Dense, per-patch quality | Caption-matching rewards a good *global* summary, so patch features can be noisy | Self-supervised objectives (DINO, MAE), masked prediction added to contrastive training |
| Scale without a giant batch | CLIP's softmax compares every image with every caption in the batch, which needs the whole batch's embeddings on every device | Sigmoid loss (SigLIP), chunked computation |

Two tensions run through the rest of the note:

- **Global semantics vs local detail.** An encoder that is great at "this is a dog on a beach" can still miss which of two buttons is greyed out. Late-2026 recipes stack several losses to get both.
- **Reuse vs integration.** A pretrained encoder is a cheap starting point for a VLM, but it was trained for a different job. [[Multimodal Models]] covers how VLMs wire it in; this note covers what goes into the encoder itself.

## ***Foundations***
---
*Four ideas: an image becomes a sequence of patch tokens; contrastive learning teaches by telling matched pairs from mismatched ones; a text encoder turns class names into a classifier for free; and "a good encoder" depends on which of four tests you run.*

### Patches as Tokens - the Vision Transformer

ViT applies a standard Transformer encoder to "sequences of image patches" with "the fewest possible modifications" ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)):

1. Split an $H \times W$ RGB image into $N = HW/p^2$ non-overlapping $p \times p$ patches.
2. Flatten each patch to $p^2 \cdot 3$ numbers and multiply by one learned matrix to get a $D$-wide vector. This is a convolution with kernel and stride both equal to $p$, and it plays the role of the token embedding table in [[Tokenization and Embeddings]].
3. Add a position vector to each patch (learned, one per grid cell in the original ViT; see [[Positional Encoding]]).
4. Optionally prepend a learned `[CLS]` token whose final state summarizes the image.
5. Run $L$ layers of bidirectional self-[[Attention]] and MLP.

The naming convention is **size/patch**: ViT-B/16 is the Base model (width 768, 12 layers, 86M parameters) with 16-pixel patches; ViT-L/14 is Large (width 1024, 24 layers, about 300M) with 14-pixel patches ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)). "So400m" is a 400M-parameter "shape-optimized" ViT whose width, depth and MLP size were chosen by a compute-optimal search rather than scaled together ([Alabdulmohsin et al., 2023](https://arxiv.org/abs/2305.13035)); it became the default encoder shape for open VLMs (width 1,152, 27 layers, MLP 4,304 in public configs, [Hugging Face](https://huggingface.co/HuggingFaceM4/siglip-so400m-14-384-flash-attn2/blob/refs%2Fpr%2F1/config.json)), and reached 90.3% fine-tuned ImageNet at under half ViT-G/14's inference cost.

What a ViT gives up compared with a CNN is built-in locality and translation equivariance. The paper's finding was that with enough data that prior stops mattering: ViTs trailed ResNets when trained on ImageNet-1k alone and overtook them when pretrained on 14M to 300M images ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)).

### Contrastive Learning in One Paragraph

Contrastive learning trains two encoders so that the embeddings of a matched pair (an image and its own caption) are close and the embeddings of mismatched pairs are far apart, using the other items in the batch as the mismatches ("negatives"). The standard loss is **InfoNCE**, a cross-entropy over "which of these $N$ candidates is my partner", introduced for predictive coding by van den Oord et al., who also showed that minimizing it maximizes a lower bound on the mutual information between the two views ([van den Oord et al., 2018](https://arxiv.org/abs/1807.03748)). CLIP is InfoNCE applied symmetrically to image-caption pairs; SigLIP swaps the $N$-way choice for $N^2$ independent binary choices. Both are worked through in [[#How It Works|How It Works]].

### Zero-Shot Classification With Text Prompts

Because a contrastive model has a text encoder, it can build a classifier from words. To classify into $K$ classes, embed $K$ prompts such as "a photo of a {class}", embed the image, and pick the prompt with the highest cosine similarity. No labeled training image is needed. CLIP's best model reached 76.2% zero-shot on ImageNet this way, about what a supervised ResNet-50 reached using all 1.28 million labeled images ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)). Prompt wording matters: CLIP's authors averaged 80 templates per class ("a photo of a big {}", "a sketch of a {}") to gain accuracy ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)).

### Four Ways to Judge an Encoder

Different objectives win different tests, so a headline number means little without knowing which test produced it.

| Test | What it measures | Typical benchmark | Who tends to win |
|---|---|---|---|
| **Zero-shot** | Image-text alignment, with a frozen text tower | ImageNet zero-shot, COCO and Flickr retrieval | Contrastive image-text models |
| **Linear or attentive probe** | How much class information the frozen features hold | ImageNet linear probe | Large self-supervised and contrastive models alike |
| **Dense** | Per-patch quality for segmentation, depth, correspondence | ADE20k, NYUv2 depth | Self-supervised (DINO family) |
| **VLM transfer** | How well a language model can use the features | VQA, DocVQA, chart and OCR tasks after LLaVA-style training | Contrastive and captioning encoders; self-supervised closes the gap with scale ([Fan et al., 2025](https://arxiv.org/abs/2504.01017)) |

The VLM-transfer test is what matters for [[Multimodal Models]], and it is the least standardized: results depend on the language model, the projector and the fine-tuning data chosen for the probe.

## ***How We Got Here***
---
*Vision went from convolutional networks trained on labeled images, to Transformers on huge labeled sets, to Transformers trained on web captions, to a 2025-26 split between caption-trained, self-supervised and generative objectives, with native-resolution input everywhere.*

```mermaid
timeline
    title Vision encoders
    section Labeled pretraining
        2019 : BiT - big ResNets transfer from JFT-300M (Dec)
        2020 : ViT - patches as tokens (Oct) : DeiT - ViT on ImageNet alone (Dec)
    section Language supervision
        2021 : CLIP - 400M pairs (Feb) : ALIGN - over 1B noisy pairs (Feb) : MAE (Nov) : LAION-400M (Nov)
        2022 : CoCa - contrastive plus captioning (May) : LAION-5B (Oct) : OpenCLIP scaling laws (Dec)
        2023 : SigLIP (Mar) : EVA-CLIP (Mar) : DINOv2 (Apr) : DataComp (Apr) : CapPa (Jun) : NaViT (Jul) : MetaCLIP (Sep) : ViT registers (Sep) : InternViT-6B (Dec)
    section Many objectives, native resolution
        2024 : MMVP shows CLIP-blind pairs (Jan) : EVA-CLIP-18B (Feb) : EVE encoder-free (Jun) : AIMv2 (Nov)
        2025 : SigLIP 2 with NaFlex (Feb) : Kimi-VL MoonViT (Apr) : Web-SSL and Perception Encoder (Apr) : Meta CLIP 2 (Jul) : DINOv3 7B (Aug)
        2026 : OpenVision 3 (Jan) : OneVision-Encoder (Feb) : EUPE (Mar) : TIPSv2 (Apr) : Kimi K3 MoonViT-V2 from scratch (Jul)
```

| Step | What changed | Why it was needed | Source |
|---|---|---|---|
| BiT (Dec 2019) | Large ResNets pretrained on ImageNet-21k or JFT-300M, then fine-tuned with a simple recipe | Showed that scale of pretraining data, not clever tricks, drove transfer; set the baseline ViT had to beat | [Kolesnikov et al.](https://arxiv.org/abs/1912.11370) |
| ViT (Oct 2020) | Pure Transformer on 16×16 patches; best model 88.55% ImageNet top-1 after JFT-300M pretraining | Matched or beat BiT with "substantially fewer computational resources to train" | [Dosovitskiy et al.](https://arxiv.org/abs/2010.11929) |
| DeiT (Dec 2020) | ViT trained on ImageNet-1k only, in under 3 days on a single computer, with heavy augmentation and a distillation token taught by a CNN | Removed the "needs 300M private images" objection; 83.1% top-1 with no external data, up to 85.2% with distillation | [Touvron et al.](https://arxiv.org/abs/2012.12877) |
| CLIP (Feb 2021) | Image and text towers trained contrastively on WIT, 400M pairs | Open-vocabulary features and zero-shot transfer | [Radford et al.](https://arxiv.org/abs/2103.00020) |
| ALIGN (Feb 2021) | Same idea on over a billion noisy alt-text pairs, skipping the costly cleaning earlier caption datasets used | Showed scale can make up for noise | [Jia et al.](https://arxiv.org/abs/2102.05918) |
| MAE (Nov 2021) | Mask 75% of patches, reconstruct pixels | Cheap, label-free pretraining that scales ViTs on ImageNet alone | [He et al.](https://arxiv.org/abs/2111.06377) |
| CoCa (May 2022) | One model with a contrastive loss and a captioning loss | Global alignment plus a generative signal | [Yu et al.](https://arxiv.org/abs/2205.01917) |
| LAION-5B (Oct 2022) | 5.85B CLIP-filtered pairs, openly released | Let anyone outside big labs train CLIP-scale models | [Schuhmann et al.](https://arxiv.org/abs/2210.08402) |
| OpenCLIP scaling laws (Dec 2022) | Power laws for CLIP on LAION up to 2B pairs | Showed data source changes the scaling curve | [Cherti et al.](https://arxiv.org/abs/2212.07143) |
| SigLIP (Mar 2023) | Sigmoid pairwise loss; 84.5% zero-shot ImageNet with a locked image tower in 2 days on 4 TPUv4 chips | Decouple the loss from batch size; cheaper training | [Zhai et al.](https://arxiv.org/abs/2303.15343) |
| DINOv2 (Apr 2023) | Self-distillation plus masked-token prediction on a curated 142M-image set | Strong frozen features with no text | [Oquab et al.](https://arxiv.org/abs/2304.07193) |
| DataComp (Apr 2023) | A benchmark where the model is fixed and teams compete on filtering a 12.8B-pair pool | Made data curation the experiment | [Gadre et al.](https://arxiv.org/abs/2304.14108) |
| NaViT (Jul 2023) | Pack patches from images of any size and shape into one sequence | Stop resizing everything to a square | [Dehghani et al.](https://arxiv.org/abs/2307.06304) |
| ViT registers (Sep 2023) | A few extra learnable tokens absorb high-norm artifact tokens | Cleaner attention and dense feature maps | [Darcet et al.](https://arxiv.org/abs/2309.16588) |
| InternViT-6B (Dec 2023) | A 6B-parameter vision encoder aligned to a language model | Scale the vision side to match the LLM | [Chen et al.](https://arxiv.org/abs/2312.14238) |
| SigLIP 2 (Feb 2025) | Sigmoid loss plus captioning, self-distillation, masked prediction, curation, NaFlex | One encoder good at alignment, density and VLM use | [Tschannen et al.](https://arxiv.org/abs/2502.14786) |
| Web-SSL, Perception Encoder (Apr 2025) | Language-free SSL scaled to 7B on web images; a contrastive-only encoder whose best features sit mid-network | Questioned whether language supervision is required, and whether the last layer is the one to use | [Fan et al.](https://arxiv.org/abs/2504.01017); [Bolya et al.](https://arxiv.org/abs/2504.13181) |
| DINOv3 (Aug 2025) | 7B SSL model on 1.7B images, Gram anchoring | Fix dense-feature decay in long training runs | [Siméoni et al.](https://arxiv.org/abs/2508.10104) |

## ***How It Works***
---
*Each subsection takes one design decision: the ViT forward pass, the two contrastive losses with numbers, the SigLIP 2 recipe, generative objectives, data, scaling, native resolution, self-supervised alternatives, and how the encoder meets a language model.*

### Inside a ViT Forward Pass

*The patch embedding is a single matrix multiply; everything after it is an ordinary Transformer encoder. Token count, and so cost, is set by resolution and patch size.*

$$z_0 = \big[\,x_{\text{cls}};\; x_p^{1}E;\; x_p^{2}E;\; \dots;\; x_p^{N}E\,\big] + E_{\text{pos}}, \qquad E \in \mathbb{R}^{(p^2 \cdot C)\times D}, \quad N = \frac{HW}{p^2}$$

**In plain words:** each flattened patch $x_p^i$ (with $C = 3$ colour channels) is multiplied by the same matrix $E$ to become a $D$-wide token; a summary token is put in front; a position vector is added to every token. Then $L$ Transformer layers run over the $N + 1$ tokens ([Dosovitskiy et al., 2020](https://arxiv.org/abs/2010.11929)).

**Worked example (ViT-B/16 at 224×224):**

| Quantity | Value |
|---|---|
| Patches $N$ | $(224/16)^2 = 14^2 = 196$ |
| Numbers per patch | $16 \cdot 16 \cdot 3 = 768$ |
| Weights in $E$ | $768 \times 768 = 589{,}824$ (plus 768 biases), under 1% of the 86M total |
| Sequence length | 197 with `[CLS]` |
| Same model at 448×448 | $28^2 = 784$ patches: 4x the tokens, about 16x the attention score pairs |

The last row is the core cost problem of high resolution: attention work grows with the square of token count (see [[Attention]] and [[FlashAttention]]). A So400m/14 encoder at 384×384 already produces $27^2 = 729$ tokens per image, which is why VLMs merge 2×2 neighbours afterwards (see [[Multimodal Models#From Pixels to Tokens - the Token Budget|the token budget]]).

**Pooling.** Classification needs one vector. ViT used the `[CLS]` token; SigLIP and its successors use a **MAP head** (multihead attention pooling: one learned query attends over all patch tokens) ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343); [Tschannen et al., 2025](https://arxiv.org/abs/2502.14786)). A VLM ignores the pooled vector and takes the patch tokens.

**Artifacts.** Large ViTs learn to dump global information into a few low-information background patches, which then carry very high norms and spoil dense maps. Adding a handful of spare **register** tokens gives that computation a proper home ([Darcet et al., 2023](https://arxiv.org/abs/2309.16588)); the language-model version of the same behavior is in [[Attention Sinks and Gated Attention]].

### The CLIP Loss and Its Temperature

*CLIP turns every training batch into $2N$ multiple-choice questions. The temperature decides how hard the model works on near-misses, and the batch size caps how much the loss can teach.*

For a batch of $N$ pairs with unit-length image embeddings $x_i$ and text embeddings $y_j$, CLIP computes logits $\ell_{ij} = t\,x_i\cdot y_j$ and applies cross-entropy along rows (image to text) and columns (text to image), averaging the two ([Radford et al., 2021](https://arxiv.org/abs/2103.00020); formula in [[Multimodal Models#The Contrastive Objective - CLIP and SigLIP|Multimodal Models]]).

**The gradient tells you what it learns.** For one image row, the derivative of the loss with respect to logit $\ell_{ij}$ is

$$\frac{\partial \mathcal{L}_i}{\partial \ell_{ij}} = p_{ij} - \mathbb{1}[i=j], \qquad p_{ij} = \frac{e^{\ell_{ij}}}{\sum_k e^{\ell_{ik}}}$$

**In plain words:** the correct caption is pulled up by how much probability it is still missing, and each wrong caption is pushed down by exactly the probability it is stealing. Easy negatives, which steal almost nothing, get almost no gradient; the training signal concentrates on the hard ones.

**Temperature $t$** (CLIP writes it as $1/\tau$) scales the logits before the softmax. It is learned, initialized to the equivalent of $\tau = 0.07$ ($t \approx 14.3$), and clipped so it never exceeds 100, which the authors needed for stability ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)). A larger $t$ sharpens the softmax, so the gradient focuses on the very hardest negatives; a smaller one spreads it.

**Worked example (illustrative numbers).** Three pairs, $t = 10$, cosine similarities:

| | Caption 1 | Caption 2 | Caption 3 |
|---|---|---|---|
| Image 1 | **0.8** | 0.3 | 0.1 |
| Image 2 | 0.2 | **0.7** | 0.4 |
| Image 3 | 0.1 | 0.5 | **0.6** |

- Row 1 softmax over $(8, 3, 1)$: $(0.992, 0.007, 0.001)$. Loss $-\ln 0.992 = 0.008$: nothing left to learn.
- Row 3 softmax over $(1, 5, 6)$: $(0.005, 0.268, 0.728)$. Loss $-\ln 0.728 = 0.318$. Caption 2 steals 27%, so it receives a push of 0.268 and the correct caption a pull of 0.272.
- Averaging all three rows and all three columns gives $\mathcal{L}_{\text{CLIP}} \approx 0.110$.

**Why batch size matters.** The InfoNCE bound says the mutual information the loss can certify is at most $\log N$ ([van den Oord et al., 2018](https://arxiv.org/abs/1807.03748)). With CLIP's batch of 32,768 ([Radford et al., 2021](https://arxiv.org/abs/2103.00020)) that cap is $\ln 32{,}768 \approx 10.4$ nats. More practically, a larger batch contains more hard negatives (two dog photos with different captions), which is where the gradient above does its work. That pushed CLIP-style training toward huge batches, and the softmax made huge batches expensive.

### The SigLIP Loss and Why It Frees the Batch Size

*SigLIP asks "do these two belong together?" for every image-caption pair independently. With no softmax there is no batch-wide sum, so the loss can be computed in small device-local blocks.*

$$\mathcal{L}_{\text{SigLIP}} = -\frac{1}{N}\sum_{i=1}^{N}\sum_{j=1}^{N}\log\sigma\!\big(z_{ij}\,(t\,x_i\cdot y_j + b)\big), \qquad z_{ij} = \begin{cases}+1 & i=j\\ -1 & i\neq j\end{cases}$$

**In plain words:** every one of the $N^2$ cells in the similarity matrix is a separate logistic-regression example: the diagonal should score "yes", everything else "no". Temperature $t$ and bias $b$ are both learned, initialized to $t = 10$ ($t' = \log 10$) and $b = -10$ ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

**Why the bias exists.** In a batch of 32,768 each image has one positive and 32,767 negatives. With random embeddings (cosines near 0) and $b = 0$, every cell costs $\ln 2 = 0.693$, so one image's row costs about $32{,}768 \times 0.693 \approx 22{,}700$ nats, almost all of it from negatives, and the first optimizer steps would do nothing but shove everything apart. With $b = -10$ each negative costs $-\ln\sigma(-10) \approx 4.5\times10^{-5}$, about 1.5 nats for the whole row, while the positive costs about 10. The authors call this avoiding the "heavy imbalance coming from the many negatives"; with $b = 0$ and $t' = \log 1$ their ImageNet zero-shot fell to 53.7% ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

**Worked example (same matrix as above, $t = 10$):**

| Setting | Diagonal logits $10\,s_{ii} + b$ | Largest off-diagonal cost | Loss |
|---|---|---|---|
| $b = -10$ (the initial value) | $-2, -3, -4$: every true pair still reads "no" | Tiny | 3.07, almost all from the three positives |
| $b = -5$ (illustrative, partway through training) | $3, 2, 1$: $\sigma = 0.95, 0.88, 0.73$ | Image 3 vs caption 2: logit 0, cost $\ln 2 = 0.69$ | 0.57 |

The learned bias moves toward the point where true pairs score above 0.5. Once it does, the same hard negative that CLIP flagged (image 3, caption 2) dominates the loss, but as its own binary question rather than as a share of a softmax.

**Why it scales.** Softmax needs the sum over the whole row, so every device needs every text embedding in the global batch. The sigmoid loss splits into blocks. SigLIP's implementation computes the loss for the device's own $b \times b$ block, then passes its text embeddings to the neighbouring device and repeats, like a ring, summing as it goes; memory at any moment drops "from $|B|^2$ to $b^2$" ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

| Global batch 32,768 on 256 devices (illustrative) | Entries held |
|---|---|
| Naive full similarity matrix | $32{,}768^2 \approx 1.07$ billion |
| Softmax, rows sharded per device ($b \times \lvert B \rvert$) | $128 \times 32{,}768 \approx 4.2$ million per device, plus an all-gather of every text embedding |
| Chunked sigmoid ($b \times b$ per step) | $128^2 = 16{,}384$ per device per step, 256 steps |

The total arithmetic is the same; what changes is peak memory and the need for a global all-gather (collective communication is covered in [[Distributed Training]]). The empirical result is that batch size stops being the bottleneck: sigmoid beats softmax at small batches, gains flatten around 32k, and pushing to 1 million brought little ([Zhai et al., 2023](https://arxiv.org/abs/2303.15343)).

### SigLIP 2 - One Encoder, Five Losses

*SigLIP 2 keeps the sigmoid loss and bolts on four ideas published separately, each fixing a known weakness of caption-matching: poor localization, noisy patch features, and English-only data.*

| Ingredient | What it adds | When it runs | Weakness it targets |
|---|---|---|---|
| Sigmoid contrastive loss | Global image-text alignment | Whole run | (the base loss) |
| LocCa decoder | A small text decoder with cross-attention predicts captions, referring expressions (box from text) and grounded captions (text from box) | Whole run, equal weight to the sigmoid loss | Poor localization and OCR |
| Self-distillation | Local crops must match an EMA teacher's global view (1 global, 8 local views) | Last 20% of training, weight 1 | Noisy patch features |
| Masked prediction | Predict teacher features for 50% masked patches | Last 20%, weight 0.25 | Noisy patch features |
| Active data curation (ACID) | The So400m teacher scores "learnability" and keeps the best half of each super-batch | Extra 4B examples, small B/16 and B/32 models only | Weak small models |

The data is multilingual WebLI, "10 billion images and 12 billion alt-texts" in 109 languages, 90% from English pages; training sees 40B examples at batch size 32k on up to 2,048 TPUv5e chips. Sizes are B (86M), L (303M), So400m (400M) and g (1B) ([Tschannen et al., 2025](https://arxiv.org/abs/2502.14786)).

**NaFlex** is the native-aspect-ratio variant. Each image is resized so both sides are multiples of the patch size and the patch count fits a target sequence length; the learned 16×16 positional-embedding grid is bilinearly resized to whatever grid results; padding tokens are masked in attention and in the MAP head. Training samples the target length from {128, 256, 576, 784, 1024}, so one checkpoint serves many budgets ([Tschannen et al., 2025](https://arxiv.org/abs/2502.14786)). A worked example is under [[#Native Resolution and Aspect Ratio|Native Resolution and Aspect Ratio]].

### Captioning as Pretraining - CoCa, CapPa, AIMv2

*Instead of matching an image to its caption, train the encoder so a decoder can write the caption. Generation gives a denser signal per example and asks for details a contrastive loss can ignore.*

```mermaid
flowchart LR
    I[Image] --> V[ViT encoder]
    V --> P1[Pooled vector]
    V --> P2[Patch tokens]
    T[Caption] --> TE[Text encoder]
    P1 <-- "contrastive: CLIP, SigLIP" --> TE
    P2 -- cross-attention --> D[Text decoder]
    D -- "captioning: CapPa, LocCa, CoCa" --> C[Predicted caption]
    P2 --> MD[Multimodal decoder]
    MD -- "autoregressive patches then text: AIMv2" --> R[Predicted patches and words]
```

| Model | Objective | Headline result | Source |
|---|---|---|---|
| **CoCa** (May 2022) | Contrastive loss on the pooled output plus captioning loss through a decoder whose first half is text-only and second half cross-attends to the image | 86.3% zero-shot ImageNet, 91.0% fine-tuned | [Yu et al.](https://arxiv.org/abs/2205.01917) |
| **CapPa** (Jun 2023) | Captioning only; mixes ordinary autoregressive captioning with "parallel prediction", where the decoder predicts all caption tokens at once from masked inputs and so must rely on the image | Competitive with contrastive encoders on classification and better on several vision-language tasks, at matched compute | [Tschannen et al.](https://arxiv.org/abs/2306.07915) |
| **AIMv2** (Nov 2024) | Encoder feeds a multimodal decoder that autoregressively predicts image patches, then caption tokens | AIMv2-3B: 89.5% ImageNet with a frozen trunk; outperforms CLIP and SigLIP on multimodal understanding by the authors' report | [Fini et al.](https://arxiv.org/abs/2411.14402) |

Two practical reasons captioning matters: it needs no large batch (each example is self-contained, like language-model [[Pretraining Data|pretraining]]), and its decoder is a miniature of the VLM the encoder will eventually feed. Kimi's MoonViT followed this path, training with a SigLIP loss plus a caption loss weighted $\lambda = 2$ over 2T tokens ([Kimi Team, 2025](https://arxiv.org/abs/2504.07491)), and its successor dropped the contrastive term entirely (see [[#Where It Is Now|Where It Is Now]]).

### Data - From WIT-400M to Curated Billions

*The objective matters less than the data. Every big gain since 2021 came with a bigger or better-filtered crawl, and curation methods are now research results in their own right.*

| Dataset | Year | Size | How it was built | Open? |
|---|---|---|---|---|
| WIT (CLIP) | 2021 | 400M pairs | 500,000 query terms, at most 20,000 pairs per query ([Radford et al.](https://arxiv.org/abs/2103.00020)) | No |
| ALIGN | 2021 | Over 1B pairs | Raw alt-text without the heavy cleaning of earlier caption sets; scale compensates for noise ([Jia et al.](https://arxiv.org/abs/2102.05918)) | No |
| LAION-400M / LAION-5B | 2021 / 2022 | 400M / 5.85B pairs | Common Crawl filtered by CLIP similarity between image and alt-text ([Schuhmann et al., 2021](https://arxiv.org/abs/2111.02114); [2022](https://arxiv.org/abs/2210.08402)) | Yes |
| WebLI | 2022 | 10B images, 12B alt-texts, 109 languages | Google web crawl, used for PaLI and SigLIP ([Chen et al., 2022](https://arxiv.org/abs/2209.06794); [Tschannen et al., 2025](https://arxiv.org/abs/2502.14786)) | No |
| DataComp | 2023 | 12.8B-pair candidate pool | Fixed model and compute; participants compete on the filter. Best baseline, DataComp-1B, trains ViT-L/14 to 79.2% zero-shot, 3.7 points over OpenAI's CLIP at the same compute ([Gadre et al.](https://arxiv.org/abs/2304.14108)) | Yes |
| MetaCLIP | 2023 | 400M to 2.5B pairs | Recreates CLIP's recipe: match alt-texts to a metadata list and cap each entry ([Xu et al.](https://arxiv.org/abs/2309.16671)) | Recipe and models |
| Meta CLIP 2 | 2025 | Worldwide, multilingual | Extends the balancing to non-English data so English and other languages help each other ([Chuang et al.](https://arxiv.org/abs/2507.22062)) | Recipe and models |

**MetaCLIP's balancing, the clearest curation idea.** Match each alt-text against a list of metadata entries (concept names). For entry $m$ with $c_m$ matching pairs, keep each pair with probability

$$P_{\text{keep}}(m) = \min\!\left(1,\; \frac{t}{c_m}\right)$$

**In plain words:** rare concepts are kept whole; common ones are capped at about $t$ examples, so the dataset is flatter than the web ([Xu et al., 2023](https://arxiv.org/abs/2309.16671)).

**Worked example (illustrative cap $t = 20{,}000$):** an entry like "photo" with 2,000,000 matches keeps each pair with probability 1%, so about 20,000 survive; an entry like "axolotl" with 5,000 matches keeps all 5,000. The web's head shrinks, the tail is untouched. On 400M pairs this beat CLIP's own data: ViT-B 70.8% vs 68.3% zero-shot ImageNet, and 80.5% for ViT-H at 1B pairs ([Xu et al., 2023](https://arxiv.org/abs/2309.16671)).

The other lever is the captions themselves: SigLIP 2's decoder and Kimi's MoonViT train on synthetic captions, OCR text and grounding boxes alongside alt-text ([Kimi Team, 2025](https://arxiv.org/abs/2504.07491)), the image-side version of the rephrasing covered in [[Synthetic Data]]. Licensing and safety problems with open web crawls are discussed in [[Pretraining Data]].

### Scaling - OpenCLIP Laws, EVA-CLIP, InternViT

*Contrastive models follow power laws in compute like language models, but the exponent depends on the training data. Two routes pushed vision encoders past a billion parameters.*

Cherti et al. trained OpenCLIP models on LAION up to 2B pairs and fit power laws of the form

$$E(C) \approx \beta\, C^{\alpha}$$

where $E$ is error on a downstream task and $C$ is training compute, for zero-shot classification, retrieval, linear probing and fine-tuning. Their key finding: OpenAI's CLIP and OpenCLIP, with "identical" architectures and similar recipes, scale differently, which they attribute to the training data ([Cherti et al., 2022](https://arxiv.org/abs/2212.07143)). **In plain words:** the slope of the curve is a property of the dataset as much as the model, so data choice can't be fixed by spending more compute. The broader picture is in [[Scaling Laws]].

| Model | Size | Trick | Result | Source |
|---|---|---|---|---|
| EVA-CLIP (Mar 2023) | Up to 5.0B (EVA-02-CLIP-E/14+) | Initialize the image tower from a masked-image-modeling model (EVA), plus optimization and augmentation changes | 82.0% zero-shot ImageNet after 9B samples seen; the 430M L/14+ reaches 80.4% | [Sun et al.](https://arxiv.org/abs/2303.15389) |
| EVA-CLIP-18B (Feb 2024) | 18B | Weak-to-strong scaling from smaller EVA models | 80.7% average zero-shot top-1 across 27 image classification benchmarks after 6B samples, on a fixed 2B open pairs (LAION-2B and COYO-700M) | [Sun et al.](https://arxiv.org/abs/2402.04252) |
| InternViT-6B (Dec 2023) | 6B | Contrastive pretraining, then progressive alignment to a language model | Vision side sized to match the LLM; backbone of the InternVL series | [Chen et al.](https://arxiv.org/abs/2312.14238) |

Most open VLMs did *not* follow the giant-encoder route. A 400M So400m encoder plus a large language model became the norm (see [[#Encoders Inside Late-2026 Open VLMs|the 2026 table]]), because encoder compute is paid on every image token at inference, while language-model capacity is shared across all tasks.

### Native Resolution and Aspect Ratio

*Resizing every image to a square throws away detail on documents and screens and wastes tokens on padding. Since 2023 the field has moved to feeding images at their own shape, which needs variable-length batches and 2D positions that stretch.*

| Method | How it handles size | Positions | Source |
|---|---|---|---|
| **NaViT** (Jul 2023) | "Patch n' pack": patches from many images, each at its own resolution, are packed into one sequence; attention and pooling are masked per image; patches can be dropped at a per-image rate | Factorized learned $x$ and $y$ embeddings, summed | [Dehghani et al.](https://arxiv.org/abs/2307.06304) |
| **Qwen2-VL ViT** (Sep 2024) | Native resolution, 14-px patches, 2×2 merge after the encoder | 2D RoPE inside the ViT, M-RoPE in the LLM | [Qwen](https://arxiv.org/abs/2409.12191) |
| **Qwen2.5-VL ViT** (Feb 2025) | Trained "from scratch" at native resolution, with window attention in most layers to cut compute | 2D RoPE | [Qwen](https://arxiv.org/abs/2502.13923) |
| **SigLIP 2 NaFlex** (Feb 2025) | Resize to fit a token budget at native aspect ratio | Learned 16×16 grid, bilinearly resized | [Tschannen et al.](https://arxiv.org/abs/2502.14786) |
| **MoonViT** (Apr 2025) | Initialized from SigLIP-SO-400M; NaViT packing with variable-length attention; pixel shuffle 2×2 then an MLP | Interpolated absolute embeddings *plus* 2D RoPE, because the absolute ones degrade at high resolution | [Kimi Team](https://arxiv.org/abs/2504.07491) |
| **Gemma 4** (Apr 2026) | Pick a budget of 70, 140, 280, 560 or 1,120 tokens; the image is resized to give 9x that many 16-px patches; each 3×3 group is averaged into one token | Learned $x$ and $y$ tables plus 2D RoPE, per a secondary write-up | [Google docs](https://ai.google.dev/gemma/docs/capabilities/vision); [dev.to](https://dev.to/eteimz/gemma-4-soft-tokens-the-rise-and-fall-of-16x16-words-5a7c) |

**How 2D RoPE works.** Plain RoPE rotates query and key pairs by an angle proportional to one position ([[Positional Encoding]]). 2D RoPE gives half of each head's rotary pairs the patch's column index and the other half its row index, so the attention score between two patches depends on their horizontal and vertical offsets, at any grid size. It needs no learned table to resize, which is why it extrapolates to resolutions unseen in training better than learned absolute embeddings (MoonViT's stated reason for adding it, [Kimi Team, 2025](https://arxiv.org/abs/2504.07491)). M-RoPE in the language model adds a third, time axis ([[Multimodal Models#Positions for Images and Video|Positions for Images and Video]]).

**Worked example: a 1600×900 photo (16:9), patch 16, budget 256 tokens (illustrative).**

| Approach | Grid | Tokens | What happens |
|---|---|---|---|
| Square resize to 256×256 | 16×16 | 256 | Image squashed horizontally by 1.78x; round things look oval, small text narrows |
| NaFlex-style fit at native ratio | 12 rows × 21 columns (rows $\approx \sqrt{256 / 1.78} = 12$) | 252 | Image resized to 336×192; shape kept, 4 tokens unused |
| Gemma 4, budget 280 (illustrative) | Resize to 960×624: 60×39 = 2,340 patches, pooled 3×3 to 20×13 | 260 | Shape kept; each token covers 48×48 pixels |

Packing makes batches of such odd-shaped sequences efficient: NaViT reports that "typically less [than] 2% of tokens are padding tokens", and that it matches the best ViT with four times less compute ([Dehghani et al., 2023](https://arxiv.org/abs/2307.06304)). Variable-length attention kernels ([[FlashAttention]]) are what make this practical in training and serving.

### Self-Supervised Alternatives - MAE, DINO, Web-SSL, Perception Encoder

*Self-supervised learning trains on images alone, making two views of the same image agree or reconstructing what was hidden. It gives the best dense features, and by 2025 it also scaled into VLM territory.*

| Method | Objective (plain words) | Scale | What it showed | Source |
|---|---|---|---|---|
| **MAE** (Nov 2021) | Hide 75% of patches; a light decoder reconstructs their pixels | ImageNet-1k only | Simple, cheap pretraining; strong after fine-tuning, weaker frozen | [He et al.](https://arxiv.org/abs/2111.06377) |
| **DINOv2** (Apr 2023) | A student matches an EMA teacher's outputs across crops (DINO) and on masked patches (iBOT) | ViT-g (about 1.1B) on LVD-142M, a curated set | General frozen features that beat OpenCLIP on many image and pixel tasks | [Oquab et al.](https://arxiv.org/abs/2304.07193) |
| **Web-SSL** (Apr 2025) | DINOv2-style training ("Web-DINO") on MC-2B, 2 billion MetaCLIP images used without their text | 1B to 7B parameters | Visual SSL "does not saturate even after scaling up to 7B parameters" and reaches CLIP-level VQA. OCR and charts improve with text-rich data: keeping only the 1.3% of images that are charts, tables and documents, a 2B Web-DINO beat a full-data CLIP 2B on OCR and charts by 4.3 points | [Fan et al.](https://arxiv.org/abs/2504.01017) |
| **Perception Encoder** (Apr 2025) | Contrastive image-text only (PE-core), then two alignment tunings that pull the best mid-network features to the output: PE-lang (layer 47 of 50 feeds an MLP into Llama 3.2 3B, trained on 70M samples with next-token loss) and PE-spatial (self-distillation to its own layer-41 features plus matching SAM 2.1's mask-similarity structure) | PE-core G: 1.88B vision tower; 85.4% zero-shot ImageNet | "The best visual embeddings are not at the output of the network": general features exist inside contrastive models, just not at the last layer | [Bolya et al.](https://arxiv.org/abs/2504.13181) |
| **DINOv3** (Aug 2025) | DINOv2 objectives plus **Gram anchoring**; distilled into smaller ViTs and ConvNeXts | 7B on about 1.7B images | Self-reported as the first SSL model to beat weakly supervised (caption-trained) ones "across a wide range of tasks" | [Meta](https://ai.meta.com/blog/dinov3-self-supervised-vision-model/); [Siméoni et al.](https://arxiv.org/abs/2508.10104) |

**Gram anchoring.** Long DINO-style runs improve global features while the patch features slowly lose their local structure. DINOv3's fix ([Siméoni et al., 2025](https://arxiv.org/abs/2508.10104)) constrains the student's patch-to-patch similarity matrix to stay close to that of an earlier checkpoint (the "Gram teacher"):

$$\mathcal{L}_{\text{Gram}} = \big\lVert X_S X_S^{\top} - X_G X_G^{\top} \big\rVert_F^2$$

where $X_S$ and $X_G$ are the L2-normalized patch features (one row per patch) from the student and the Gram teacher. **In plain words:** the features themselves may keep changing, but which patches look alike must stay as it was when dense quality was good. **Illustrative example:** if the Gram teacher says patches 1 and 2 (both sky) have cosine 0.9 and patch 3 (a tree) has 0.1 with both, a student that drifts to 0.5 between the sky patches pays $(0.9-0.5)^2 = 0.16$ for that cell twice (the matrix is symmetric).

**Why the field cares.** CLIP-style encoders are "blind" to some visual differences: the MMVP study found image pairs that CLIP embeds almost identically despite clear visual differences, and showed VLMs built on CLIP fail questions about them; mixing in features from a vision-only self-supervised model helped ([Tong et al., 2024](https://arxiv.org/abs/2401.06209)). Self-supervised features fill that gap, and agglomerative models distill several teachers into one encoder: AM-RADIO combined CLIP, DINOv2 and SAM ([Ranzinger et al., 2023](https://arxiv.org/abs/2312.06709)), and Meta's 2026 EUPE does the same with PE and DINOv3 (see [[#New Encoders in 2026|New Encoders in 2026]] and [[Distillation]]).

### Plugging an Encoder Into a VLM, or Not

*A VLM takes the encoder's patch tokens, not its pooled vector, projects them to the LLM's width and usually keeps training the encoder. Encoder-free models skip it entirely and pay with more pretraining.*

The wiring choices (projector, cross-attention, DeepStack) are in [[Multimodal Models#Four Ways to Wire Vision Into a Language Model|Multimodal Models]]. What the encoder side decides:

- **Which layer.** LLaVA-style models take the second-to-last layer of the ViT, not the last, and Perception Encoder's analysis explains why: the last layers specialize toward the contrastive objective, while the most general features sit in the middle ([Bolya et al., 2025](https://arxiv.org/abs/2504.13181)). Qwen3-VL's DeepStack goes further and injects features from three depths ([Qwen, Nov 2025](https://arxiv.org/abs/2511.21631)).
- **Compression before the LLM.** 2×2 patch merging or pixel shuffle (4x fewer tokens) is standard ([Kimi Team, 2025](https://arxiv.org/abs/2504.07491)); Gemma 4 averages 3×3 ([Google docs](https://ai.google.dev/gemma/docs/capabilities/vision)). More aggressive compression is the subject of [[Video Understanding and Visual Token Compression]].
- **Frozen or trained.** Early recipes froze the encoder; current flagships train it jointly through multimodal pretraining, as Kimi K2.5 does with 15T vision-text tokens ([Moonshot, 2026](https://arxiv.org/html/2602.02276)).

**Encoder-free models** feed raw patches into the language model. Fuyu-8B projected patches straight into the first decoder layer: "there is no image encoder" ([Adept, Oct 2023](https://www.adept.ai/blog/fuyu-8b)). EVE trained such a model on 35M publicly available samples, with extra supervision to strengthen visual recognition, and reported results comparable to encoder-based VLMs of its size ([Diao et al., 2024](https://arxiv.org/abs/2406.11832)); EVEv2 decomposes vision and language inside the one decoder, which "reduces interference between modalities", with minimal visual layers trained from scratch ([Diao et al., 2025](https://arxiv.org/abs/2502.06788)). The scaling study of 457 native multimodal models found no inherent advantage for a pretrained encoder at scale ([Shukor et al., 2025](https://arxiv.org/abs/2504.07951)). In practice the separate encoder survives for cost reasons: a 400M ViT processes high-resolution patches far more cheaply than a 100B+ LLM would, and the merge step means the LLM only sees a quarter of them.

## ***Where It Is Now***
---
*As of Dec 9, 2026: the SigLIP family is still the default starting point for open VLM encoders, but the newest flagship trained its encoder from scratch with next-token prediction, encoder research has moved to multi-objective and distilled models, and there is still no single benchmark for "best encoder".*

### Encoders Inside Late-2026 Open VLMs

| Model | Date | Vision encoder | Source |
|---|---|---|---|
| Qwen3-VL | Nov 2025 | SigLIP2-SO400M (SigLIP2-Large for 2B and 4B); 2×2 merge; DeepStack | [Qwen](https://arxiv.org/abs/2511.21631) |
| Qwen3.5 | Feb 2026 | Reuses the Qwen3-VL encoder: 27 layers, width 1,152, MLP 4,304, 16-px patches, 2×2 merge, 3D patch embedding for video (config defaults). Same depth and widths as public SigLIP So400m configs | [Hugging Face docs](https://huggingface.co/docs/transformers/model_doc/qwen3_5); [SigLIP So400m config](https://huggingface.co/HuggingFaceM4/siglip-so400m-14-384-flash-attn2/blob/refs%2Fpr%2F1/config.json) |
| Kimi K2.5 | Feb 2026 | MoonViT-3D, initialized from SigLIP-SO-400M, NaViT packing, shared for images and video | [Moonshot](https://arxiv.org/html/2602.02276) |
| Gemma 4 | Apr 2026 | ViT with 16-px patches, 3×3 pooling to 70 to 1,120 tokens, aspect ratio kept; official docs don't name the encoder | [Google docs](https://ai.google.dev/gemma/docs/capabilities/vision) |
| Kimi K3 | Jul 27, 2026 | **MoonViT-V2, 401M, trained from scratch with next-token prediction, not contrastive pretraining**; Moonshot says it reaches the baseline of a SigLIP-initialized encoder with more stable optimization | [Kimi K3 repo](https://github.com/MoonshotAI/Kimi-K3); [Moonshot](https://www.kimi.com/news/kimi-k3-open-source) |
| LFM3 | Oct 2026 | New 164M convolution-plus-attention encoder, reported 3x less compute than SigLIP2 | [Liquid AI](https://www.liquid.ai/blog/lfm3) |
| Tencent Hy4 | Nov 2026 | 1.23B dynamic-resolution ViT (40 layers, width 1,536, 16-px patches, 2×2 merge) beside a 770B MoE language model | [Hy4 README](https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4/main/README.md); date from [BeevR](https://beevr.ai/blog/open-source-ai-models-november-2026) (secondary) |

Three patterns:

- **SigLIP initialization is the common case, not the rule.** Qwen and Kimi K2.5 start from SigLIP weights; Kimi K3 shows a large lab dropping contrastive pretraining for its encoder. That is a single vendor's self-reported comparison, without published ablation numbers on the announcement page.
- **Native resolution and 2D positions are universal.** Every model in the table takes variable-size inputs; the token budget is set by merging or pooling after the encoder, and Gemma 4 exposes it as a user setting.
- **Encoders stay small.** Hy4's 1.23B encoder is the largest here; most stay around 400M, even beside trillion-parameter language models.

Several November 2026 multimodal releases (Kimi K3.1 Pro, LongCat-2.5, Inkling 2) did not state their encoder in the roundup I found ([BeevR](https://beevr.ai/blog/open-source-ai-models-november-2026)).

### New Encoders in 2026

I found no release called "SigLIP 3" or a successor to Perception Encoder as of Dec 9, 2026. The 2026 encoder papers instead combine objectives:

| Encoder | Date | Idea | Reported result | Source |
|---|---|---|---|---|
| **OpenVision 3** (UCSC and NVIDIA) | Jan 2026 | One encoder over VAE latents, trained with reconstruction plus contrastive and captioning losses, for both understanding and generation | Frozen, beats a CLIP encoder for generation (gFID 1.87 vs 2.54 on ImageNet) and roughly matches it in LLaVA-style VQA; no SigLIP 2 comparison | [Zhang et al.](https://arxiv.org/abs/2601.15369) |
| **OneVision-Encoder** | Feb 2026 | Video patches chosen like a codec: all patches from key frames, only 3 to 25% of salient patches from others; trained by cluster discrimination against 1M+ concept centroids | Claims wins over SigLIP2 on 16 VLM benchmarks; its own table shows Qwen3-ViT ahead on some, and its stated margins over DINOv3 differ between abstract and table | [Tang et al.](https://arxiv.org/html/2602.08683v3) |
| **EUPE** (Meta) | 2026 (arXiv 2603) | Distill PE-core, PE-lang and DINOv3 into a 1.9B proxy teacher, then into sub-100M edge encoders | EUPE-ViT-B: 79.7% zero-shot ImageNet, 52.4 ADE20k mIoU (above DINOv3-ViT-B's 51.8) | [Zhu et al.](https://arxiv.org/html/2603.22387v2) |
| **TIPSv2** (Google DeepMind) | Apr 2026 | Contrastive image-text plus patch-level distillation, iBOT++ masked loss and multi-granularity synthetic captions | "Generally on par with or better than" recent encoders over 9 tasks and 20 datasets | [Cao et al.](https://arxiv.org/abs/2604.12012) |
| **PE-AV** (Meta) | Dec 2025 | Perception Encoder extended to audio-video (see [[Speech and Audio Models]]) with ten pairwise contrastive objectives on about 100M captioned audio-video pairs | Claims state of the art on audio and video benchmarks | [Vyas et al.](https://ai.meta.com/research/publications/pushing-the-frontier-of-audiovisual-perception-with-large-scale-multimodal-correspondence-learning/) |

All five are single-group, self-reported results. The direction they share: the encoder should serve dense tasks, VLMs and sometimes generation at once (see [[Image and Video Generation]]), and smaller encoders are made by distilling several large ones.

### How Encoders Are Benchmarked

There is no single leaderboard. Results come in four families (see [[#Four Ways to Judge an Encoder|Four Ways to Judge an Encoder]]), and late-2026 papers increasingly report the fourth, VLM transfer:

| Family | Example numbers (self-reported) | Caveat |
|---|---|---|
| Zero-shot ImageNet | CLIP ViT-L/14@336: 76.2% (2021); DataComp-1B ViT-L/14: 79.2% (2023); MetaCLIP ViT-H: 80.5% (2023); CoCa: 86.3% (2022) | Saturating; rewards web-photo semantics, says little about documents or screens |
| Dense | EUPE-ViT-B 52.4 vs DINOv3-ViT-B 51.8 ADE20k mIoU (2026) | Probe heads differ across papers |
| VLM transfer | OneVision-Encoder vs SigLIP2 with a Qwen3-4B probe: DocVQA 83.2 vs 75.0 (2026) | Depends on the LLM, projector and data chosen by the authors |
| Whole-VLM | Kimi K3: OmniDocBench 91.1, Video-MME (with subtitles) 90.0, MMMU-Pro 81.6, ZeroBench pass@5 23.0 (41.0 with tools) | Measures the whole system, not the encoder alone |

Whole-VLM benchmarks and their contamination problems are covered in [[LLM Evaluation and Benchmarks]]; screen-specific perception tests are in [[GUI Grounding]] and [[Computer-Use Agents]].

## ***Trade-offs & Open Problems***
---
*The main choices trade global alignment against dense detail, data you can get against data you can trust, and a cheap separate encoder against one network that learns to see. The open problems are fine-grained perception and knowing which encoder is actually better.*

| Choice | Option A | Option B | What decides it |
|---|---|---|---|
| Objective | Contrastive image-text (CLIP, SigLIP) | Self-supervised (DINO, MAE) | Language alignment and zero-shot vs dense quality; at 7B scale SSL closes most of the VLM gap ([Fan et al.](https://arxiv.org/abs/2504.01017)) |
| Contrastive loss | Softmax (CLIP) | Sigmoid (SigLIP) | Sigmoid is cheaper in memory and better at small batches; similar at 32k+ ([Zhai et al.](https://arxiv.org/abs/2303.15343)) |
| Extra losses | Contrastive only (PE) | Stacked (SigLIP 2, TIPSv2) | PE argues good features already exist mid-network; stacked recipes put them at the output, at the cost of complexity |
| Resolution | Fixed square | Native aspect ratio | Native wins on documents and screens; needs packing and 2D RoPE or resized embeddings |
| Encoder in a VLM | Pretrained separate ViT | Encoder-free, or from scratch inside VLM training | Pretraining budget; encoder-free scales as well ([Shukor et al.](https://arxiv.org/abs/2504.07951)) but costs more per pixel; Kimi K3 is a middle path |
| Size | About 400M (So400m) | 1B to 7B (InternViT-6B, DINOv3 7B) | Every image token pays encoder compute at inference; most VLMs choose small and distill |
| Data | Open crawls (LAION, DataComp) | Private crawls (WIT, WebLI) | Reproducibility vs scale and legal cleanliness |

**Open problems:**

- **Blind spots that survive scale.** CLIP-blind pairs ([Tong et al., 2024](https://arxiv.org/abs/2401.06209)), counting and grid-reading failures ([[Multimodal Models#Seeing Is Still the Weak Link|Seeing Is Still the Weak Link]]) point to features that carry global meaning but drop exact geometry. Whether the fix is in the encoder or in how the LLM uses it is unsettled.
- **Does language supervision still matter?** Web-SSL and DINOv3 say not much at scale; Kimi K3 trained its encoder generatively from scratch; Qwen still starts from SigLIP 2. No controlled comparison at flagship scale is public.
- **Benchmarks.** Encoder comparisons use different probes, LLMs and data, and some 2026 papers' own tables disagree with their abstracts (OneVision-Encoder above). A shared VLM-transfer protocol would help.
- **Video and very high resolution.** Token counts explode with frames and pixels; codec-style patch selection (OneVision-Encoder) and pooling are early answers ([[Video Understanding and Visual Token Compression]]).
- **One encoder for reading and drawing.** OpenVision 3 and similar work try to make one representation serve understanding and generation; whether that costs understanding quality at scale is open.
- **Data provenance.** Open crawls have had to be audited and filtered for harmful content and licensing; see [[Pretraining Data]].

## ***Resources***
---
*Primary papers first, grouped by what they explain; lab and vendor numbers are self-reported.*

**Architecture**
- [Big Transfer (BiT)](https://arxiv.org/abs/1912.11370): Kolesnikov et al., Dec 2019.
- [An Image is Worth 16x16 Words (ViT)](https://arxiv.org/abs/2010.11929): Dosovitskiy et al., Oct 2020.
- [Training data-efficient image transformers (DeiT)](https://arxiv.org/abs/2012.12877): Touvron et al., Dec 2020.
- [Getting ViT in Shape (SoViT-400m)](https://arxiv.org/abs/2305.13035): Alabdulmohsin et al., May 2023.
- [Vision Transformers Need Registers](https://arxiv.org/abs/2309.16588): Darcet et al., Sep 2023.

**Contrastive and captioning objectives**
- [Representation Learning with Contrastive Predictive Coding (InfoNCE)](https://arxiv.org/abs/1807.03748): van den Oord et al., Jul 2018.
- [Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020): Radford et al., Feb 2021.
- [ALIGN](https://arxiv.org/abs/2102.05918): Jia et al., Feb 2021.
- [CoCa: Contrastive Captioners](https://arxiv.org/abs/2205.01917): Yu et al., May 2022.
- [Sigmoid Loss for Language Image Pre-Training (SigLIP)](https://arxiv.org/abs/2303.15343): Zhai et al., Mar 2023. Best source for the bias and chunking details.
- [Image Captioners Are Scalable Vision Learners Too (CapPa)](https://arxiv.org/abs/2306.07915): Tschannen et al., Jun 2023.
- [Multimodal Autoregressive Pre-training of Large Vision Encoders (AIMv2)](https://arxiv.org/abs/2411.14402): Fini et al., Nov 2024.
- [SigLIP 2](https://arxiv.org/abs/2502.14786): Tschannen et al., Feb 2025.
- [Perception Encoder](https://arxiv.org/abs/2504.13181): Bolya et al. (Meta), Apr 2025.

**Data and scaling**
- [LAION-400M](https://arxiv.org/abs/2111.02114) and [LAION-5B](https://arxiv.org/abs/2210.08402): Schuhmann et al., 2021 and 2022.
- [PaLI (WebLI)](https://arxiv.org/abs/2209.06794): Chen et al., Sep 2022.
- [Reproducible Scaling Laws for Contrastive Language-Image Learning](https://arxiv.org/abs/2212.07143): Cherti et al., Dec 2022.
- [DataComp](https://arxiv.org/abs/2304.14108): Gadre et al., Apr 2023.
- [Demystifying CLIP Data (MetaCLIP)](https://arxiv.org/abs/2309.16671): Xu et al., Sep 2023.
- [Meta CLIP 2: A Worldwide Scaling Recipe](https://arxiv.org/abs/2507.22062): Chuang et al., Jul 2025.
- [EVA-CLIP](https://arxiv.org/abs/2303.15389) and [EVA-CLIP-18B](https://arxiv.org/abs/2402.04252): Sun et al., 2023 and 2024.
- [InternVL (InternViT-6B)](https://arxiv.org/abs/2312.14238): Chen et al., Dec 2023.

**Native resolution**
- [Patch n' Pack: NaViT](https://arxiv.org/abs/2307.06304): Dehghani et al., Jul 2023.
- [Qwen2-VL](https://arxiv.org/abs/2409.12191) and [Qwen2.5-VL](https://arxiv.org/abs/2502.13923): Qwen, 2024 and 2025.
- [Kimi-VL Technical Report (MoonViT)](https://arxiv.org/abs/2504.07491): Kimi Team, Apr 2025.
- [Gemma vision understanding docs](https://ai.google.dev/gemma/docs/capabilities/vision): Google, read Dec 2026.
- [Gemma 4 soft tokens](https://dev.to/eteimz/gemma-4-soft-tokens-the-rise-and-fall-of-16x16-words-5a7c): dev.to explainer, 2026 (secondary; used only for positional details).

**Self-supervised and agglomerative**
- [Masked Autoencoders (MAE)](https://arxiv.org/abs/2111.06377): He et al., Nov 2021.
- [DINOv2](https://arxiv.org/abs/2304.07193): Oquab et al., Apr 2023.
- [AM-RADIO](https://arxiv.org/abs/2312.06709): Ranzinger et al., Dec 2023.
- [Scaling Language-Free Visual Representation Learning (Web-SSL)](https://arxiv.org/abs/2504.01017): Fan et al., Apr 2025.
- [DINOv3](https://arxiv.org/abs/2508.10104) and [Meta's announcement](https://ai.meta.com/blog/dinov3-self-supervised-vision-model/): Siméoni et al., Aug 2025.

**Encoders and VLMs**
- [Eyes Wide Shut? (MMVP)](https://arxiv.org/abs/2401.06209): Tong et al., Jan 2024.
- [Fuyu-8B](https://www.adept.ai/blog/fuyu-8b): Adept, Oct 2023.
- [EVE](https://arxiv.org/abs/2406.11832) and [EVEv2](https://arxiv.org/abs/2502.06788): Diao et al., 2024 and 2025.
- [Scaling Laws for Native Multimodal Models](https://arxiv.org/abs/2504.07951): Shukor et al., Apr 2025.
- [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631): Qwen, Nov 2025.

**Where it is now**
- [Kimi K2.5](https://arxiv.org/html/2602.02276): Moonshot AI, Feb 2026.
- [Qwen3.5 in Transformers](https://huggingface.co/docs/transformers/model_doc/qwen3_5): Hugging Face docs, for the vision config.
- [Kimi K3 repository](https://github.com/MoonshotAI/Kimi-K3) and [open-source day post](https://www.kimi.com/news/kimi-k3-open-source): Moonshot, Jul 2026.
- [Hy4 README](https://raw.githubusercontent.com/Tencent-Hunyuan/Hy4/main/README.md): Tencent, Nov 2026.
- [Introducing LFM3](https://www.liquid.ai/blog/lfm3): Liquid AI, Oct 2026.
- [Open-source AI models released in November 2026](https://beevr.ai/blog/open-source-ai-models-november-2026): BeevR roundup (secondary, for dates).
- [OpenVision 3](https://arxiv.org/abs/2601.15369): Zhang et al., Jan 2026.
- [OneVision-Encoder](https://arxiv.org/html/2602.08683v3): Tang et al., Feb 2026.
- [Efficient Universal Perception Encoder (EUPE)](https://arxiv.org/html/2603.22387v2): Zhu et al. (Meta), 2026.
- [TIPSv2](https://arxiv.org/abs/2604.12012): Cao et al. (Google DeepMind), Apr 2026.
- [PE-AV](https://ai.meta.com/research/publications/pushing-the-frontier-of-audiovisual-perception-with-large-scale-multimodal-correspondence-learning/): Vyas et al. (Meta), Dec 2025.

## ***Related Notes***
---
*Where the encoder's output goes, the building blocks it reuses from language models, and the training topics its recipes draw on.*

- [[Multimodal Models]] — How VLMs wire an encoder's tokens into a language model; holds the short CLIP and SigLIP formulas this note expands.
- [[Transformer]] — ViT is a Transformer encoder over patches.
- [[Attention]] — Bidirectional self-attention over patches, and why tokens grow attention cost quadratically.
- [[Attention Sinks and Gated Attention]] — ViT registers are the vision version of attention sinks.
- [[Positional Encoding]] — RoPE, which 2D RoPE and M-RoPE extend to image grids and video.
- [[Tokenization and Embeddings]] — Patch embedding is the image counterpart of a token embedding table.
- [[Residual Stream and Normalization]] — QK-Norm and the stability fixes large ViTs needed.
- [[Scaling Laws]] — Power laws for compute and data, which OpenCLIP found to depend on the dataset.
- [[Pretraining Data]] — Web crawls, filtering and licensing, the language-model side of LAION and DataComp.
- [[Synthetic Data]] — Recaptioning and synthetic captions in SigLIP 2, MoonViT and TIPSv2.
- [[Distillation]] — Agglomerative encoders (AM-RADIO, EUPE) and DINO's self-distillation.
- [[Distributed Training]] — The all-gather that softmax contrastive losses need and SigLIP's chunked ring avoids.
- [[FlashAttention]] — Variable-length attention kernels that make patch packing practical.
- [[Video Understanding and Visual Token Compression]] — What happens to encoder tokens when there are too many of them.
- [[Image and Video Generation]] — Encoders shared between understanding and generation, as in OpenVision 3.
- [[GUI Grounding]] — Screen perception, where native resolution and fine detail matter most.
- [[Speech and Audio Models]] — The audio-side encoders (Whisper, codecs) that omni models pair with a vision encoder.
- [[Prompt Injection and Agent Security]] — Text and pixels in images that the encoder passes on as instructions.
- [[Computer-Use Agents]] — Agents that depend on these encoders to read screens.
- [[LLM Evaluation and Benchmarks]] — Benchmark design and contamination for whole-VLM tests.
