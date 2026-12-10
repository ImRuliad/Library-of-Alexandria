---
tags:
  - ai-ml
  - architectures
  - speech
  - audio
  - multimodal
status: draft
sources:
  - https://pubmed.ncbi.nlm.nih.gov/19553212/
  - https://www.nationalgeographic.com/science/phenomena/2009/06/19/pregnant-pauses-and-rapid-fire-how-do-different-cultures-take-turns-to-talk/
  - https://www.cs.toronto.edu/~hinton/absps/DNN-2012-proof.pdf
  - https://mediatum.ub.tum.de/doc/1292048/341531.pdf
  - https://distill.pub/2017/ctc
  - https://arxiv.org/abs/1412.5567
  - https://arxiv.org/abs/2005.08100
  - https://arxiv.org/abs/2006.11477
  - https://arxiv.org/abs/2106.07447
  - https://arxiv.org/abs/2107.03312
  - https://arxiv.org/abs/2209.03143
  - https://arxiv.org/abs/2210.13438
  - https://arxiv.org/abs/2212.04356
  - https://arxiv.org/abs/2301.02111
  - https://arxiv.org/abs/2305.11000
  - https://arxiv.org/abs/2306.06546
  - https://openai.com/index/hello-gpt-4o/
  - https://arxiv.org/abs/2407.05407
  - https://arxiv.org/abs/2410.00037
  - https://arxiv.org/abs/2410.06885
  - https://arxiv.org/abs/2401.17264
  - https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal
  - https://sesame.com/research
  - https://arxiv.org/abs/2503.04721
  - https://arxiv.org/abs/2503.20215
  - https://kyutai.org/unmute/
  - https://arxiv.org/abs/2509.17765
  - https://kyutai.org/codec-explainer/
  - https://huggingface.co/blog/open-asr-leaderboard
  - https://arxiv.org/abs/2510.06961
  - https://kyutai.org/blog/2026-01-13-pocket-tts/
  - https://github.com/kyutai-labs/pocket-tts
  - https://kyutai.org/blog/2026-02-12-hibiki-zero/
  - https://cohere.com/blog/transcribe
  - https://arxiv.org/abs/2604.14604
  - https://arxiv.org/abs/2604.15804
  - https://kyutai.org/blog/2026-04-30-moshi-rag/
  - https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/
  - https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896
  - https://openai.com/index/introducing-gpt-live-1-in-the-api/
  - https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/
  - https://www.alibabacloud.com/blog/qwen3-8-omni-flash-omni-senses--agentic-delivery-_603580
  - https://huggingface.co/LiquidAI/LFM3-Audio-2B
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
  - https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x
  - https://artificialanalysis.ai/speech-to-speech
  - https://en.wikipedia.org/wiki/Mel_scale
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#From Waveform to Mel Spectrogram|From Waveform to Mel Spectrogram]]
    - [[#Aligning Sound to Text - CTC and Encoder-Decoders|Aligning Sound to Text - CTC and Encoder-Decoders]]
    - [[#Learning From Unlabeled Speech - wav2vec 2.0 and HuBERT|Learning From Unlabeled Speech - wav2vec 2.0 and HuBERT]]
    - [[#Neural Audio Codecs and Residual Vector Quantization|Neural Audio Codecs and Residual Vector Quantization]]
    - [[#Semantic Tokens vs Acoustic Tokens|Semantic Tokens vs Acoustic Tokens]]
- [[#How We Got Here|How We Got Here]]
    - [[#Cascaded vs End-to-End|Cascaded vs End-to-End]]
- [[#How It Works|How It Works]]
    - [[#Recognizing Speech - the ASR Pipeline|Recognizing Speech - the ASR Pipeline]]
    - [[#Speaking With a Codec Language Model|Speaking With a Codec Language Model]]
    - [[#Speaking With Flow Matching|Speaking With Flow Matching]]
    - [[#Full-Duplex Dialogue - Moshi's Two Streams and Inner Monologue|Full-Duplex Dialogue - Moshi's Two Streams and Inner Monologue]]
    - [[#Thinker-Talker Omni Models|Thinker-Talker Omni Models]]
    - [[#Streaming Chunks and the Latency Budget|Streaming Chunks and the Latency Budget]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Realtime Voice Models Shipped in 2026|Realtime Voice Models Shipped in 2026]]
    - [[#The Speech-to-Speech Leaderboard|The Speech-to-Speech Leaderboard]]
    - [[#Open ASR and TTS|Open ASR and TTS]]
    - [[#Duplex Front Ends, Thinking Back Ends|Duplex Front Ends, Thinking Back Ends]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
    - [[#Latency vs Quality|Latency vs Quality]]
    - [[#Turn-Taking|Turn-Taking]]
    - [[#Voice Cloning, Misuse and Watermarking|Voice Cloning, Misuse and Watermarking]]
    - [[#Evaluation|Evaluation]]
    - [[#Audio as an Attack Surface|Audio as an Attack Surface]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Speech models turn a dense, continuous waveform into a short sequence a [[Transformer]] can handle, either as continuous encoder features (for listening) or as discrete codec tokens (for speaking). The field has moved from three separate models chained together (recognize, think, synthesize) to single models that listen and speak at the same time, and the hard constraint throughout is latency: people expect a reply within a few hundred milliseconds.*

- **Listening is mostly solved.** A log-mel spectrogram goes into an encoder and a decoder writes text. Whisper showed that 680,000 hours of weakly labeled web audio buys robustness without fine-tuning ([Radford et al., 2022](https://arxiv.org/abs/2212.04356)); by March 2026 the best open English recognizer averaged 5.42% word error rate against Whisper Large v3's 7.44% ([Open ASR Leaderboard paper, v4](https://arxiv.org/abs/2510.06961)).
- **Speaking needs a vocabulary for sound.** Neural audio codecs (SoundStream, EnCodec, DAC, Mimi, LiquidCodec) compress audio into a few integer codes per short frame using residual vector quantization, so a language model can predict speech the way it predicts words. Mimi, for example, codes 24 kHz audio as 12.5 frames a second of 8 codes each, 1.1 kbps ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)).
- **Two ways to talk back.** Full-duplex models such as Moshi model the user's audio and their own as two parallel streams, with a text "inner monologue" to stay on topic (160 ms theoretical latency). Thinker-Talker models such as Qwen3-Omni split the job: a large multimodal Thinker writes text and a small Talker turns its hidden states into codec tokens (234 ms theoretical first packet) ([Qwen, Sep 2025](https://arxiv.org/abs/2509.17765)).
- **Where it is now (Dec 2026):** every major lab ships a realtime voice model with adjustable reasoning: OpenAI's full-duplex GPT-Live-1 (Sep 2026), Google's Gemini 4 Live with 0.39 s to first audio and SynthID on all output (Dec 2, 2026). A startup, Phonic, leads Artificial Analysis's third-party Speech-to-Speech Index (read Dec 9, 2026). Open models are small and on-device (LFM3-Audio-2B, Pocket TTS). Open problems: turn-taking, voice-cloning misuse, evaluation, and audio as a prompt-injection channel.

## ***The Problem***
---
*Audio is thousands of times denser than the text it carries, and a conversation leaves almost no time to process it. Every design in this note is a way to shrink the sequence and still answer fast enough to feel like talking to a person.*

Three numbers make audio hard:

| Quantity | Typical value | Why it hurts |
|---|---|---|
| **Sample rate** | 16 kHz for recognition (Whisper, Qwen's AuT encoder); 24 kHz for speech codecs (Mimi); 44.1 to 48 kHz for music (DAC, EnCodec stereo) | One second of 16 kHz audio is 16,000 numbers, "although it corresponds to just a few words." A 2,048-token context of raw 16 kHz samples covers 128 ms, "not even the length of one word" ([Kyutai codec explainer, Oct 2025](https://kyutai.org/codec-explainer/)) |
| **Tokens per second** | Text of speech: about 3 to 4 tokens a second (illustrative: about 150 spoken words a minute). Codec tokens: 100 a second for Mimi (12.5 × 8), 150 for LiquidCodec (12 per 80 ms) | A model that speaks through codec tokens generates 25 to 50 times more tokens than one that writes the same words, which fills the [[KV Cache]] and the [[Long Context|context window]] |
| **Latency budget** | Across ten languages, average gaps between turns ran from about 7 ms (Japanese) to about half a second (Danish), within roughly a quarter second of the cross-language average ([Stivers et al., 2009](https://pubmed.ncbi.nlm.nih.gov/19553212/), figures as reported by [National Geographic](https://www.nationalgeographic.com/science/phenomena/2009/06/19/pregnant-pauses-and-rapid-fire-how-do-different-cultures-take-turns-to-talk/)) | Anything much slower feels like a walkie-talkie. GPT-4o's single model answered in 232 to 320 ms where the earlier chained voice mode took 2.8 to 5.4 s ([OpenAI, May 2024](https://openai.com/index/hello-gpt-4o/)) |

On top of size and speed, speech carries more than words: who is talking, their tone, overlaps, laughter, background noise. A pipeline that transcribes first and reasons over text "can't directly observe tone, multiple speakers, or background noises, and it can't output laughter, singing, or express emotion" ([OpenAI, May 2024](https://openai.com/index/hello-gpt-4o/)). The tension that runs through the whole field:

- **Compress hard** (few tokens a second) to make modeling and serving cheap, but lose voice, prosody and detail.
- **Keep detail** (many codebooks, high frame rates) for natural speech, but pay in sequence length and time to first audio.
- **Wait for the user to finish** to answer well, or **answer while they are still talking** to feel natural, at the risk of interrupting.

## ***Foundations***
---
*Five ideas carry the field: the mel spectrogram as the standard input, CTC and attention encoder-decoders for aligning sound to text, self-supervised pretraining on unlabeled speech, neural codecs built on residual vector quantization, and the split between semantic tokens (what was said) and acoustic tokens (how it sounded).*

### From Waveform to Mel Spectrogram

Raw samples are too many and too local. The standard front end slices the waveform into short overlapping windows, takes a Fourier transform of each (a short-time Fourier transform), and keeps only the energy in a set of frequency bands spaced the way human hearing is: finely at low frequencies, coarsely at high ones. That spacing is the **mel scale**:

$$m(f) = 2595 \log_{10}\!\left(1 + \frac{f}{700}\right)$$

**In plain words:** pitch perception is roughly linear below about 1 kHz and logarithmic above it, so the mel scale stretches low frequencies and squashes high ones ([Wikipedia: Mel scale](https://en.wikipedia.org/wiki/Mel_scale)). A **log-mel spectrogram** is the log of the energy in each mel band, per window.

**Worked example (Whisper's front end, [Radford et al., 2022](https://arxiv.org/abs/2212.04356)):** audio is resampled to 16 kHz and cut into 30-second chunks; each chunk becomes an 80-channel log-mel spectrogram with 25 ms windows and a 10 ms stride.

| Step | Arithmetic | Result |
|---|---|---|
| Window length | 25 ms × 16,000 samples/s | 400 samples |
| Hop (stride) | 10 ms × 16,000 | 160 samples, so 100 frames a second |
| One 30 s chunk | 30 × 100 frames × 80 mel bins | 3,000 × 80 = 240,000 numbers, from 480,000 raw samples |
| After the encoder's two-convolution stem (the second has stride 2) | 3,000 / 2 | 1,500 encoder positions, 50 a second (our arithmetic) |

So the mel front end halves the raw count and, more importantly, puts the signal in a form where a phoneme is a visible shape. The encoder's downsampling then gets the sequence to a length a Transformer can attend over.

### Aligning Sound to Text - CTC and Encoder-Decoders

A recognizer sees 100 frames a second but must write about 3 tokens a second, and nobody labels which frame belongs to which letter. Two answers dominate.

**CTC (Connectionist Temporal Classification)** lets the network emit one symbol per frame, including a special **blank**, then collapses repeats and removes blanks: `hh_e_ll_ll_oo` becomes `hello` (the blank between the two `ll` runs keeps the double letter) ([Graves et al., 2006](https://mediatum.ub.tum.de/doc/1292048/341531.pdf); [Hannun, Distill 2017](https://distill.pub/2017/ctc)). Training sums over every frame-level path that collapses to the right transcript:

$$p(y \mid x) = \sum_{a \,\in\, \mathcal{B}^{-1}(y)} \; \prod_{t=1}^{T} p(a_t \mid x), \qquad \mathcal{L}_{\text{CTC}} = -\log p(y \mid x)$$

**In plain words:** the probability of a transcript is the total probability of all the ways of spelling it out frame by frame; $\mathcal{B}$ is the collapse rule and $\mathcal{B}^{-1}(y)$ is every frame string that collapses to $y$. A dynamic program computes the sum without listing the paths.

**Small example (illustrative):** for the word "hi" over 3 frames, the valid paths include `hi_`, `h_i`, `_hi`, `hhi`, `hii`. CTC raises the total probability of all of them at once, so the model can learn alignment without being told where "h" ends. The catch is that CTC assumes each frame's output is independent of the others given the audio, so it cannot learn spelling or grammar on its own; it needs a language model or a stronger decoder for that ([Hannun, 2017](https://distill.pub/2017/ctc)). Its strength is speed: every frame is decoded in parallel.

**Attention encoder-decoders** (Whisper's design) instead run an encoder over the audio and a text decoder that cross-attends to it ([[Attention]]) and writes one token at a time. The decoder learns the language and the alignment together, at the cost of sequential decoding. Whisper used this to fold several tasks into one decoder by prefixing special tokens for the language, the task (transcribe or translate) and whether to predict timestamps ([Radford et al., 2022](https://arxiv.org/abs/2212.04356)).

A third family, transducers (RNN-T and its token-and-duration variant TDT), sits between the two: frame-synchronous like CTC, but with a small prediction network that sees previous outputs. On the Open ASR Leaderboard, CTC and TDT decoders run "10 to 100×" faster than LLM-style decoders, at somewhat higher error ([Hugging Face, Nov 2025](https://huggingface.co/blog/open-asr-leaderboard)).

### Learning From Unlabeled Speech - wav2vec 2.0 and HuBERT

Transcribed speech is scarce for most languages; untranscribed audio is everywhere. Self-supervised speech models borrow the masked-prediction idea from BERT:

| Model | What it predicts at masked frames | Key result |
|---|---|---|
| **wav2vec 2.0** (Jun 2020) | The right *quantized* latent among distractors, a contrastive task over "jointly learned" discrete units | Pretrained on 53K hours of unlabeled audio, then fine-tuned on **10 minutes** of labeled speech: 4.8 / 8.2 WER on LibriSpeech clean / other ([Baevski et al.](https://arxiv.org/abs/2006.11477)) |
| **HuBERT** (Jun 2021) | Cluster IDs from an *offline* k-means step: 100 clusters on MFCC features first, then 500 clusters on a layer of the first HuBERT model | Matches or beats wav2vec 2.0 from 10 minutes to 960 hours of fine-tuning; it "relies primarily on the consistency of the unsupervised clustering step" ([Hsu et al.](https://arxiv.org/abs/2106.07447)) |

These models matter twice over. Their features are good encoders for recognition when labels are scarce, and their discrete units (k-means clusters of HuBERT or WavLM features) became the first **semantic speech tokens**: units that track phonetic content rather than voice. That is the starting point for AudioLM, SpeechGPT and Mimi's first codebook below.

### Neural Audio Codecs and Residual Vector Quantization

A neural audio codec is an autoencoder with a discrete bottleneck: a convolutional encoder downsamples the waveform to a few dozen latent vectors a second, a quantizer replaces each vector with codebook indices, and a decoder rebuilds the waveform ([Zeghidour et al., 2021](https://arxiv.org/abs/2107.03312)). The quantizer is the clever part.

**Plain vector quantization** maps each latent vector to the nearest of $N$ learned codebook vectors and transmits its index ($\log_2 N$ bits). To get high quality you would need an enormous codebook. **Residual vector quantization (RVQ)** stacks $Q$ small quantizers, each one coding what the previous ones missed:

$$r_0 = z, \qquad q_i = \mathrm{VQ}_i(r_{i-1}), \qquad r_i = r_{i-1} - q_i, \qquad \hat{z} = \sum_{i=1}^{Q} q_i$$

**In plain words:** quantize the vector, subtract the approximation, quantize the leftover with the next codebook, and so on; the reconstruction is the sum of all the picks. Two levels of 1,024 entries give $2^{20}$ (about a million) combinations while storing only 2,048 vectors ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)). Coarse levels carry most of the signal, so dropping the last levels lowers the bitrate gracefully; SoundStream trained with **quantizer dropout** so one model serves 3 to 18 kbps ([Zeghidour et al., 2021](https://arxiv.org/abs/2107.03312)).

**Bitrate:**

$$\text{bitrate} = f_{\text{frame}} \times Q \times \log_2 N$$

**Worked example 1, Mimi ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)):** 12.5 frames/s × 8 codebooks × $\log_2 2048 = 11$ bits = **1,100 bits/s**. Raw 24 kHz, 16-bit mono PCM is 24,000 × 16 = 384,000 bits/s, so Mimi compresses about 350 times (our arithmetic). As a token stream: 12.5 × 8 = 100 tokens a second, so 10 seconds of speech is 1,000 tokens.

**Worked example 2, EnCodec at 24 kHz ([Défossez et al., 2022](https://arxiv.org/abs/2210.13438)):** "75 latent steps per second" with 1,024-entry codebooks (10 bits). At 8 codebooks: 75 × 8 × 10 = **6,000 bits/s** (6 kbps) and 600 tokens a second, six times Mimi's token rate; 32 codebooks would give the top 24 kbps setting (our arithmetic; the paper lists the bandwidths, not codebook counts per bandwidth).

| Codec | Date | Sample rate | Frame rate | Bitrate | Notable |
|---|---|---|---|---|---|
| SoundStream | Jul 2021 | 24 kHz | n/a | 3 to 18 kbps | First RVQ codec; at 3 kbps beat Opus at 12 kbps in listening tests ([Zeghidour et al.](https://arxiv.org/abs/2107.03312)) |
| EnCodec | Oct 2022 | 24 kHz mono, 48 kHz stereo | 75 Hz (24 kHz model) | 1.5 to 24 kbps | Open source; single multiscale spectrogram discriminator; a "loss balancer" for stable training ([Défossez et al.](https://arxiv.org/abs/2210.13438)) |
| DAC (Improved RVQGAN) | Jun 2023 | 44.1 kHz | n/a | 8 kbps | "~90x compression"; general audio, not just speech ([Kumar et al.](https://arxiv.org/abs/2306.06546)) |
| Mimi | Sep 2024 | 24 kHz | 12.5 Hz | 1.1 kbps (8 codebooks) | First codebook distilled from WavLM, so it is semantic; fully causal for streaming ([Kyutai](https://arxiv.org/abs/2410.00037)) |
| LiquidCodec | Oct 2026 | 24 kHz out | 12 tokens per 80 ms | not stated | Decodes at about 87× real time on one CPU thread (vendor figure) ([Liquid AI](https://huggingface.co/LiquidAI/LFM3-Audio-2B)) |

The trend is toward lower frame rates: fewer, richer frames mean fewer steps for the language model. Kyutai notes that 10,000 hours of audio is 134 GB as tokens from a 125 Hz toy codec but 54 GB as Mimi tokens ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)).

RVQ is not the weight quantization of [[Quantization]]: there the goal is to store a trained model in fewer bits; here the codebooks are learned so that a signal becomes a sequence of symbols a language model can predict.

### Semantic Tokens vs Acoustic Tokens

Speech tokens come in two kinds, and most generation systems use both:

| Kind | Source | Carries | Weak at |
|---|---|---|---|
| **Semantic** | k-means on self-supervised features (HuBERT, w2v-BERT, WavLM), or a quantizer inside an ASR encoder (CosyVoice) | Phonetic and linguistic content, long-range structure | Rebuilding the actual voice |
| **Acoustic** | Codec RVQ levels | Voice, timbre, recording conditions, fine prosody | Long-range coherence; a model trained only on these tends to babble |

AudioLM (Sep 2022) made the split explicit: it combined masked-language-model activations, which capture long-term structure, with codec codes, which give high-quality synthesis, and produced speech continuations that keep speaker and prosody without any transcripts ([Borsos et al.](https://arxiv.org/abs/2209.03143)). Mimi puts both in one codec: its first codebook is distilled from WavLM and the other seven are acoustic. Kyutai's test makes the meaning concrete: keep the semantic tokens fixed, regenerate the rest, and you get "a different voice saying the same content"; "the semantic tokens encode what the person is saying, but are invariant to the voice" ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)). CosyVoice instead gets **supervised** semantic tokens by adding vector quantization inside a multilingual ASR encoder, which it found better than unsupervised tokens for content consistency and speaker similarity ([Du et al., 2024](https://arxiv.org/abs/2407.05407)). See [[Tokenization and Embeddings]] for the text-side analogue.

## ***How We Got Here***
---
*Speech went from statistical pipelines (HMMs over hand-built features) to one neural network that transcribes, then to language models over codec tokens that can also speak, and finally to single models that listen and talk at the same time. Each step removed a hand-designed stage.*

```mermaid
timeline
    title Speech and audio models
    section Statistical era
        1980s-2000s : HMM-GMM recognizers over MFCC features
        2006 : CTC - learn alignment without frame labels
    section Neural recognition
        2012 : DNN acoustic models replace GMMs
        2014 : Deep Speech - end-to-end RNN
        2020 : wav2vec 2.0 - 10 minutes of labels
        2021 : HuBERT : SoundStream - RVQ codec
        2022 : AudioLM - semantic plus acoustic tokens (Sep) : EnCodec (Oct) : Whisper - 680K hours (Dec)
    section Speech as language
        2023 : VALL-E - codec LM TTS (Jan) : SpeechGPT (May) : DAC (Jun)
        2024 : GPT-4o voice (May) : CosyVoice (Jul) : Moshi full-duplex (Sep) : F5-TTS (Oct)
    section Omni and realtime
        2025 : Sesame CSM : Qwen2.5-Omni Thinker-Talker (Mar) : Unmute (May) : Qwen3-Omni (Sep)
        2026 : Pocket TTS, Hibiki-Zero (Jan-Feb) : Qwen3.5-Omni (Apr) : GPT-Realtime-2 (May) : GPT-Live-1, Gemini 3.8 Live, Qwen3.8-Omni-Flash (Sep) : LFM3-Audio (Oct) : Gemini 4 Live (Dec)
```

| Step | What changed | Why it was needed | Source |
|---|---|---|---|
| HMM-GMM (to about 2012) | HMMs "deal with the temporal variability of speech"; Gaussian mixtures score "how well each state of each HMM fits a frame" | The standard recognizer for decades | [Hinton et al., 2012](https://www.cs.toronto.edu/~hinton/absps/DNN-2012-proof.pdf) |
| CTC (2006) | A loss that marginalizes over alignments, so an RNN can be trained on unsegmented transcripts | Removed the need for frame-level labels | [Graves et al.](https://mediatum.ub.tum.de/doc/1292048/341531.pdf) |
| DNN acoustic models (2012) | Deep networks "outperform GMMs" inside the HMM pipeline; the shared view of four research groups | First big deep-learning win in speech | [Hinton et al.](https://www.cs.toronto.edu/~hinton/absps/DNN-2012-proof.pdf) |
| Deep Speech (Dec 2014) | One RNN from spectrogram to characters: "We do not need a phoneme dictionary, nor even the concept of a 'phoneme'"; 16.0% error on Switchboard Hub5'00 | Hand-built pipeline stages were the bottleneck | [Hannun et al.](https://arxiv.org/abs/1412.5567) |
| AudioLM (Sep 2022) | Language modeling over semantic then acoustic tokens | Coherent long speech without text | [Borsos et al.](https://arxiv.org/abs/2209.03143) |
| Whisper (Dec 2022) | Encoder-decoder trained on 680,000 hours of weakly supervised, multilingual, multitask web audio | Robust zero-shot recognition "without the need for any fine-tuning" | [Radford et al.](https://arxiv.org/abs/2212.04356) |
| VALL-E (Jan 2023) | Text-to-speech as language modeling over codec codes; 60K hours of English; clones a voice from a 3-second prompt | Scale TTS like an LLM, zero-shot voices | [Wang et al.](https://arxiv.org/abs/2301.02111) |
| SpeechGPT (May 2023) | A text LLM given discrete speech units as extra vocabulary, trained on a cross-modal instruction set (SpeechInstruct) in three stages | One model that both hears and speaks | [Zhang et al.](https://arxiv.org/abs/2305.11000) |
| GPT-4o voice (May 2024) | One end-to-end model across text, vision and audio; 232 to 320 ms replies | The three-model pipeline lost tone and took seconds | [OpenAI](https://openai.com/index/hello-gpt-4o/) |
| CosyVoice, F5-TTS (2024) | Flow matching for the token-to-sound step (CosyVoice) or the whole TTS (F5-TTS) | Faster, more stable non-autoregressive synthesis | [Du et al.](https://arxiv.org/abs/2407.05407); [Chen et al.](https://arxiv.org/abs/2410.06885) |
| Moshi (Sep 2024) | Open full-duplex speech model: two audio streams plus a text inner monologue over Mimi tokens | Overlapping, interruptible conversation | [Kyutai](https://arxiv.org/abs/2410.00037) |
| Sesame CSM (early 2025; press coverage from Mar 2025) | Llama-style backbone predicts the zeroth Mimi codebook, a small decoder the rest; trained on about 1 million hours | Conversational prosody; time to first audio | [Sesame](https://sesame.com/research) |
| Qwen2.5-Omni, Qwen3-Omni (Mar, Sep 2025) | Thinker-Talker split; streaming encoders; MoE in Qwen3-Omni | Omni input with streaming speech output | [Qwen](https://arxiv.org/abs/2503.20215); [Qwen](https://arxiv.org/abs/2509.17765) |

wav2vec 2.0, HuBERT and the codecs are covered in [[#Foundations|Foundations]]; the 2026 releases in [[#Where It Is Now|Where It Is Now]].

### Cascaded vs End-to-End

```mermaid
flowchart TB
    subgraph C["Cascaded (pre-2024 voice assistants, Unmute)"]
        direction LR
        CA[User audio] --> CV[VAD: wait for silence] --> CS[ASR] --> CL[Text LLM] --> CT[TTS] --> CO[Speech out]
    end
    subgraph E["End-to-end, half-duplex (GPT-4o, Thinker-Talker)"]
        direction LR
        EA[User audio] --> EE[Audio encoder] --> EM[One multimodal model] --> EK[Codec tokens] --> ED[Codec decoder] --> EO[Speech out]
    end
    subgraph D["End-to-end, full-duplex (Moshi, GPT-Live-1)"]
        direction LR
        DA[User audio stream] --> DM[Model steps every frame]
        DM --> DO[Own audio stream: speech or silence]
        DO -. fed back .-> DM
    end
```

| | Cascaded | End-to-end |
|---|---|---|
| **Strengths** | Swap in the best text LLM; inspect and filter text between stages; tools and reasoning are just the LLM's | Hears tone, speakers, noise; can laugh, whisper, overlap; fewer hand-offs, lower latency |
| **Weaknesses** | Loses paralinguistics; latency adds up across stages; turn-taking depends on a silence detector | Harder to train; speech reasoning often trails the same model's text reasoning; harder to filter |
| **Example** | Kyutai's Unmute: "works with any LLM you like", semantic voice-activity detection, speaks before the reply is fully generated, under a second end to end ([Kyutai](https://kyutai.org/unmute/)) | GPT-4o, Moshi, Qwen-Omni |

The line has blurred in 2026: production systems pair a duplex speech front end with a separately chosen reasoning back end (see [[#Duplex Front Ends, Thinking Back Ends|Duplex Front Ends, Thinking Back Ends]]).

## ***How It Works***
---
*Recognition is an encoder plus a decoder. Synthesis is either a language model over codec tokens or a flow-matching model that turns text into a spectrogram. Conversation adds streaming: process audio in small chunks, start speaking before the thought is finished, and keep listening while talking.*

### Recognizing Speech - the ASR Pipeline

*Modern recognizers share one shape; they differ in the encoder (Conformer or Transformer) and the decoder (CTC, transducer, attention or an LLM), which sets the speed-accuracy trade.*

```mermaid
flowchart LR
    A[Audio] --> R[Resample to 16 kHz] --> M[Log-mel, 10 ms hop] --> S[Conv stem: downsample]
    S --> E[Encoder: Conformer or Transformer]
    E --> D1[CTC / TDT head: parallel, fast]
    E --> D2[Attention or LLM decoder: sequential, accurate]
    D1 --> N[Text normalization, punctuation, timestamps]
    D2 --> N
```

The metric is **word error rate**:

$$\mathrm{WER} = \frac{S + D + I}{N}$$

**In plain words:** substitutions plus deletions plus insertions, divided by the number of words in the reference. It can exceed 100%.

**Worked example (illustrative):** reference "book a table for two tonight" (6 words), hypothesis "book the table for tonight": one substitution (a → the), one deletion (two), no insertions, so WER = 2/6 = 33%. Text normalization matters: the Open ASR Leaderboard strips punctuation and case and applies a Whisper-style English normalizer before scoring, so "Two" and "2" don't count as errors ([Open ASR Leaderboard paper](https://arxiv.org/abs/2510.06961)).

The leaderboard's other axis is **RTFx**, total audio duration divided by processing time, higher is faster. Its March 2026 snapshot (86 systems from 26 organizations) shows the decoder trade-off cleanly ([Open ASR Leaderboard paper, v4](https://arxiv.org/abs/2510.06961)):

| Model | Decoder type | English WER | RTFx |
|---|---|---|---|
| Cohere Transcribe (2B) | Conformer encoder + small Transformer decoder | 5.42 | 525 |
| IBM Granite Speech 4.0 1B | Encoder + LLM | 5.52 | 280 |
| NVIDIA Canary Qwen 2.5B | Conformer + LLM decoder | 5.63 | 418 |
| NVIDIA Parakeet TDT 0.6B v2 | Transducer (TDT) | 6.05 | 3,390 |
| Whisper Large v3 | Transformer encoder-decoder | 7.44 | 146 |
| NVIDIA FastConformer CTC Large | CTC | 8.96 | 6,400 |

Among models with Transformer or LLM decoders, Conformer-based encoders averaged RTFx 758 against 201 for Whisper-based ones; the best CTC model ranked only 34th on accuracy ([Open ASR Leaderboard paper](https://arxiv.org/abs/2510.06961)). The **Conformer** adds convolution modules to the Transformer encoder, so attention handles global context and convolution handles local acoustic patterns ([Gulati et al., 2020](https://arxiv.org/abs/2005.08100)); most leaders use a variant of it.

**Streaming ASR** cannot wait for a 30-second chunk. Streaming models use causal or chunked attention over short windows (Qwen3-Omni's AuT encoder uses attention windows of 1 to 8 seconds, [Qwen, Sep 2025](https://arxiv.org/abs/2509.17765); LFM3's LiveASR processes about 0.96 s chunks, [Liquid AI](https://huggingface.co/LiquidAI/LFM3-Audio-2B)). Smaller chunks mean lower latency but less right-context, so streaming WER is usually higher than offline WER: Google reports 4.0% streaming versus 2.6% non-streaming for Gemini 3.5 Transcribe (self-reported, benchmark not named in the post) ([Google, Sep 2026](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/)).

### Speaking With a Codec Language Model

*Text-to-speech can be framed as "continue this sequence of codec tokens, in this voice, saying this text", which turns voice cloning into prompting.*

VALL-E's recipe ([Wang et al., 2023](https://arxiv.org/abs/2301.02111)):

1. Encode a 3-second recording of the target speaker with a codec (EnCodec, 8 RVQ levels) into codes: the **acoustic prompt**.
2. Convert the target text to phonemes.
3. An **autoregressive** Transformer predicts the first-codebook codes of the new speech one frame at a time, conditioned on phonemes and the prompt.
4. A **non-autoregressive** Transformer fills in codebooks 2 to 8, one level at a time, for all frames in parallel.
5. The codec decoder turns codes into a waveform.

This is why codebook layout matters. With $Q$ codebooks per frame, predicting every code autoregressively costs $Q$ steps per frame. Systems spend those steps three ways:

| Pattern | Who | Steps per frame of the big model | Cost |
|---|---|---|---|
| AR first level, NAR for the rest | VALL-E | 1 (plus one NAR pass per level for the whole utterance) | Needs the whole utterance for the NAR pass, so it is not streaming |
| Big model per frame, small model per codebook | Moshi's Depth Transformer, Sesame CSM's decoder, Qwen3-Omni's MTP module | 1 big step, then $Q$ cheap steps | Streams; the small model is the inner loop |
| Delay pattern | Codebook $k$ lags codebook 1 by $k$ frames | 1 | Time to first audio grows with $Q$; Sesame says it "scales poorly" ([Sesame](https://sesame.com/research)) |

The second pattern is close kin to [[Multi-Token Prediction]] and [[Speculative Decoding]]: a large model commits to a coarse decision, a cheap head fills in detail. Sesame CSM also saves training memory by training its decoder on a random 1/16 of frames, with "no perceivable difference in audio decoder losses" ([Sesame](https://sesame.com/research)).

### Speaking With Flow Matching

*The other route skips discrete codes for the last step: generate a mel spectrogram (or codec latent) all at once with a flow-matching model, then vocode it.*

Flow matching trains a network to move noise to data along straight paths. Draw noise $x_0$, a real sample $x_1$ (a mel spectrogram) and a time $t \in [0,1]$:

$$x_t = (1-t)\,x_0 + t\,x_1, \qquad \mathcal{L} = \mathbb{E}_{t, x_0, x_1}\left\lVert v_\theta(x_t, t, c) - (x_1 - x_0)\right\rVert^2$$

**In plain words:** at a random point on the straight line from noise to the real spectrogram, the network $v_\theta$ learns to point in the direction of the real one, given the condition $c$ (text and a voice prompt). At inference you start from noise and take a handful of steps along the predicted direction. The same machinery generates images and video; see [[Image and Video Generation]], and [[Diffusion Language Models]] for the text-side cousin.

**Small example (illustrative):** with 32 integration steps, 10 s of speech costs 32 passes over the whole utterance instead of one pass per codec frame (125 for Mimi). F5-TTS reports a real-time factor of 0.15: 10 s of audio in about 1.5 s ([Chen et al., 2024](https://arxiv.org/abs/2410.06885)).

Two designs in use:

- **F5-TTS:** fully non-autoregressive. It drops the duration model, text encoder and phoneme aligner: the text is padded with filler tokens to the length of the speech and a Diffusion Transformer denoises toward it; a ConvNeXt refines the text features, and **Sway Sampling** spends more flow steps early. Trained on a public 100K-hour multilingual set; zero-shot cloning, code-switching and speed control ([Chen et al., 2024](https://arxiv.org/abs/2410.06885)).
- **CosyVoice:** hybrid. An LLM maps text to supervised semantic tokens (autoregressive, good at content and rhythm), and a conditional flow-matching model maps those tokens to the spectrogram (non-autoregressive, good at timbre) ([Du et al., 2024](https://arxiv.org/abs/2407.05407)).

The trade: codec LMs stream naturally and clone voices by prompting; flow matching is faster per utterance and more stable, but needs a known output length and does not stream unless chunked (Qwen2.5-Omni's sliding-window DiT is one way, [Qwen, Mar 2025](https://arxiv.org/abs/2503.20215)).

### Full-Duplex Dialogue - Moshi's Two Streams and Inner Monologue

*Moshi removes turns altogether: it models the user's audio and its own as two parallel token streams and steps forward every 80 ms, speaking or staying silent, whether or not the user is talking.*

```mermaid
flowchart LR
    subgraph Frame["One 80 ms step"]
        direction TB
        U[User audio: 8 Mimi codes] --> TT[Temporal Transformer, 7B, one step per frame]
        P[Moshi's previous audio and text] --> TT
        TT --> TX[Inner monologue: aligned text token]
        TX --> DT[Depth Transformer: small]
        DT --> MC[Moshi's 8 codes for this frame: semantic, then acoustic]
    end
    MC --> DEC[Mimi decoder] --> OUT[Speech or silence]
```

Four ideas make it work ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)):

1. **Mimi at 12.5 Hz.** One frame every 80 ms, 8 codebooks. The semantic one comes from a plain VQ distilled from WavLM, run in parallel with a 7-level RVQ for acoustics, and the two outputs are summed. The big model only steps 12.5 times a second.
2. **Temporal plus Depth Transformer.** A large Temporal Transformer (32 layers, width 4,096, built on Kyutai's 7B Helium text LLM) runs once per frame over everything so far; a small Depth Transformer generates that frame's codes in sequence. This is the "big step, small inner loop" pattern above.
3. **Two streams.** The user's codes and Moshi's codes are both in every frame, so the model "always listens and always generates sound, either speech or silence." Overlaps, backchannels ("mm-hm") and interruptions are just patterns in the data, not special events.
4. **Inner monologue.** Moshi predicts "time-aligned text tokens as a prefix to audio tokens": the words it is saying, just before the sound of them. Text is a denser signal, so this keeps speech coherent and on topic; Kyutai suggests most of the reasoning effectively happens in this text stream ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)).

**Latency math:** theoretical latency is **160 ms**, about 200 ms in practice. The floor comes from Mimi's 80 ms frame (the model can't react to audio it hasn't received) plus a small delay of acoustic tokens behind semantic ones, which the paper's settings put at 2 steps ([Kyutai, 2024](https://arxiv.org/abs/2410.00037)). That sits inside the range of human turn gaps, which average from a few milliseconds to half a second depending on the language ([Stivers et al., 2009](https://pubmed.ncbi.nlm.nih.gov/19553212/)).

The cost of full duplex is judgment about *when* to talk. Full-Duplex-Bench found end-to-end models "tend to interrupt more often": Moshi took the turn during 98.5% of synthetic mid-sentence pauses and in 100% of cases where the user only backchanneled, though it answered fast (about 0.26 s) ([Lin et al., 2025](https://arxiv.org/abs/2503.04721)). Kyutai's 2026 work post-trains Moshi-style models with reinforcement learning for interactivity, and MoshiRAG lets Moshi fetch knowledge from a text LLM asynchronously ([Kyutai blog index](https://kyutai.org/blog/)).

### Thinker-Talker Omni Models

*Qwen's omni models keep reasoning and speaking in separate networks: a big multimodal Thinker reads everything and writes text, a small Talker turns the Thinker's hidden states into speech codes as the text streams out.*

```mermaid
flowchart LR
    AU[Audio, 16 kHz mel] --> AE[AuT audio encoder]
    VI[Images, video] --> VE[Vision encoder]
    TXI[Text] --> TH
    AE --> TH[Thinker: MoE LLM]
    VE --> TH
    TH --> TO[Text out]
    TH -- hidden states, streaming --> TK[Talker: small MoE]
    TK --> C0[Codebook 0 per frame]
    C0 --> MTP[MTP module: residual codebooks]
    MTP --> CW[Code2Wav: causal ConvNet] --> SP[Speech out from the first frame]
```

| | Qwen2.5-Omni (Mar 2025) | Qwen3-Omni (Sep 2025) | Qwen3.5-Omni (Apr 2026) |
|---|---|---|---|
| Thinker | LLM | MoE, 30B-A3B | Hybrid Attention MoE, "hundreds of billions of parameters", 256K context |
| Talker | Dual-track autoregressive model | MoE, 3B-A0.3B, plus 80M MTP module | Hybrid Attention MoE |
| Audio encoder | Block-wise streaming | AuT, about 0.6B, trained from scratch on 20 million hours, 12.5 Hz tokens | AuT at 6.25 Hz (160 ms a token) |
| Speech decoder | Sliding-window DiT (limits look-ahead to cut first-packet delay) | Code2Wav, a 200M causal ConvNet | RVQ codes via MTP |
| Alignment of audio and video | TMRoPE, 2 s chunks | Absolute temporal IDs, one per 80 ms | ARIA: one interleaved text-speech stream |
| First packet (theoretical, audio) | n/a | 234 ms | 235 ms (Flash), 435 ms (Plus) |
| Source | [Qwen](https://arxiv.org/abs/2503.20215) | [Qwen](https://arxiv.org/abs/2509.17765) | [Qwen](https://arxiv.org/abs/2604.15804) |

Why split at all? Three reasons, as the reports describe them:

- **Protect the brain.** The Thinker is a normal multimodal LLM, so text, tools and reasoning train as usual; Qwen3-Omni claims no loss against same-size single-modal Qwen models (self-reported, [Qwen, Sep 2025](https://arxiv.org/abs/2509.17765)). See [[Multimodal Models]].
- **Keep speech cheap.** The Talker has about a tenth of the Thinker's active parameters (0.3B vs 3B) and the MTP module and decoder are tiny: Moshi's "big model once, small model per codebook" pattern again. Both halves use [[Mixture of Experts]] (and in 3.5, [[Hybrid Attention]]).
- **Stream both ways.** The Talker starts as soon as the Thinker has emitted a few hidden states.

Qwen3.5-Omni's **ARIA** (Adaptive Rate Interleave Alignment) replaces Qwen3-Omni's two parallel channels with one interleaved stream of text and speech tokens, under the rule that "for any prefix of the generated sequence, the cumulative speech-to-text token ratio must not exceed" the utterance's overall ratio, so speech never runs ahead of the words it is saying. The same report lists "semantic interruption through native turn-taking intent recognition" and zero-shot voice customization from user samples ([Qwen, Apr 2026](https://arxiv.org/abs/2604.15804)).

The difference from Moshi: Thinker-Talker models are mostly **half-duplex** with smart interruption (listen, then answer, stop if interrupted), while Moshi is **full-duplex** by construction. The Thinker-Talker split keeps a strong text reasoner in the loop; Moshi's single stream keeps timing natural.

### Streaming Chunks and the Latency Budget

*Time to first audio is a sum of small delays, and every design choice above moves one of the terms.*

$$L_{\text{first audio}} = L_{\text{endpoint}} + L_{\text{encode}} + L_{\text{TTFT}} + L_{\text{speech head}} + L_{\text{decode}} + L_{\text{network}}$$

**In plain words:** before the user hears anything, the system must decide the user stopped (or is pausing), encode the last chunk of audio, produce the first text or speech token, produce the first frame of codes, decode it to a waveform, and send it.

**Worked example 1, Qwen3-Omni's own breakdown (one request, audio input; [Qwen, Sep 2025](https://arxiv.org/abs/2509.17765)):**

| Term | ms |
|---|---|
| Preprocessing of the last audio packet | 72 |
| Thinker time to first token | 88 |
| Talker time to first token | 57 |
| MTP module, one frame | 14 |
| Codec decoder, one frame | 3 |
| **Total (theoretical, excludes endpointing and network)** | **234** |

With video input the same sum is 547 ms, because the vision encoder and a longer Thinker prefill dominate.

**Worked example 2, a cascaded voice agent (illustrative numbers):** a silence detector waits 500 ms to be sure the user stopped, final ASR takes 100 ms, a text LLM's time to first token is 300 ms, TTS's first chunk takes 150 ms, and the network adds 100 ms: **1,150 ms**, before any tool call. The biggest single term is often the endpointing wait, which is why turn detection moved into the models.

Levers on each term:

| Term | Lever | Example |
|---|---|---|
| Endpointing | Model-based turn detection instead of a fixed silence timeout | GPT-Live-1 detects turns natively and cut interruptions during thinking pauses by almost 80% in early tests (vendor claim) ([OpenAI, Sep 2026](https://openai.com/index/introducing-gpt-live-1-in-the-api/)) |
| Encode | Smaller chunks, causal encoders, incremental prefill | LFM3-Audio's causal encoder: time to first token "as low as 50 ms" (vendor) ([Liquid AI](https://huggingface.co/LiquidAI/LFM3-Audio-2B)) |
| TTFT | Smaller or faster reasoning model, adjustable effort, [[Prefix Caching for Hybrid Models\|caching]] | OpenAI cut p95 latency of its realtime models "by at least 25%... through improved caching" ([OpenAI, Jul 2026](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896)) |
| Speech head | Low frame rate, small per-frame model | Mimi 12.5 Hz; Qwen3.5-Omni AuT 6.25 Hz |
| Decode | Causal ConvNet or streaming codec decoder | Code2Wav can stream from the first codec frame ([Qwen](https://arxiv.org/abs/2509.17765)) |

Chunk size sets a floor: a system can't react to audio it hasn't received, so 80 ms frames allow sub-100 ms reaction while 2-second chunks (Qwen2.5-Omni) don't, unless the model works on partial chunks. Serving is an [[LLM Serving]] problem with a hard deadline per frame, so [[KV Cache]] management and batching across concurrent calls decide cost.

## ***Where It Is Now***
---
*As of Dec 2026, realtime voice is a product category with its own leaderboards. Every frontier lab ships a speech-to-speech model with reasoning effort and tool calls, full duplex has reached commercial APIs, and open models are small enough for laptops and phones. Most headline numbers below are vendor-reported; the leaderboard figures are third-party.*

### Realtime Voice Models Shipped in 2026

| Model | Date | What's new | Source |
|---|---|---|---|
| Pocket TTS (Kyutai) | Jan 13, 2026 | 100M-parameter TTS with voice cloning from a WAV sample; about 6× real time on 2 cores of a laptop CPU, about 200 ms to first audio; English variants down to 1.9M parameters by Oct 2026 | [Kyutai](https://kyutai.org/blog/2026-01-13-pocket-tts/); [GitHub](https://github.com/kyutai-labs/pocket-tts) |
| Hibiki-Zero (Kyutai) | Feb 12, 2026 | Real-time speech-to-speech translation for four languages, trained without aligned data | [Kyutai](https://kyutai.org/blog/2026-02-12-hibiki-zero/) |
| Qwen3.5-Omni | Apr 2026 | Hybrid Attention MoE Thinker and Talker; over 10 hours of audio input; speech out in 10 languages; trained on over 100 million hours of audio-visual content | [Qwen](https://arxiv.org/abs/2604.15804) |
| GPT-Realtime-2 | May 7, 2026 | "First voice model with GPT-5-class reasoning"; effort levels minimal to xhigh (low default); context 32K to 128K; parallel tool calls; 15.2% higher than GPT-Realtime-1.5 on Big Bench Audio (relative). With it: GPT-Realtime-Translate (70+ input to 13 output languages) and GPT-Realtime-Whisper (streaming ASR) | [OpenAI](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/) |
| gpt-realtime-2.1 and -mini | Jul 2026 | Better alphanumerics, noise and silence handling, interruption behavior; p95 latency down at least 25% | [OpenAI](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896) |
| GPT-Live-1 | Sep 10, 2026 | "Capable of listening and speaking at the same time" (full duplex) in one model; native turn detection; +30 points over GPT-Realtime-2.1 on Full Duplex Bench (vendor); priced as a $0.05/min "front-end voice layer" with the back-end model chosen separately | [OpenAI](https://openai.com/index/introducing-gpt-live-1-in-the-api/) |
| Gemini 3.8 Live, 3.5 Transcribe | Sep 15, 2026 | Native speech-to-speech with asynchronous function calling (tools run while audio keeps streaming), visual context, 97+ languages; Transcribe: 4.0% / 2.6% WER streaming / offline, 85+ languages, custom vocabulary up to 1,000 terms | [Google](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/) |
| Qwen3.8-Omni-Flash | Sep 2026 | API only; 1M-token omni context; reasoning effort low to xhigh (xhigh default); ASR in 74 languages, speech out in 29; a Realtime variant over WebSocket and WebRTC; average score "improves by more than 25%" over 29 evaluations versus Qwen3.5-Omni-Plus (vendor) | [Alibaba Cloud](https://www.alibabacloud.com/blog/qwen3-8-omni-flash-omni-senses--agentic-delivery-_603580) |
| LFM3-Audio-2B | Oct to Dec 2026 | 2B open-weight end-to-end audio model; LiquidCodec (12 tokens per 80 ms); parallel prediction of audio tokens; interleaved text-and-speech mode; VoiceBench 73.13 (vendor table) | [Liquid AI](https://huggingface.co/LiquidAI/LFM3-Audio-2B) |
| Gemini 4 Live, 4 Live Translate | Dec 2, 2026 | 0.39 s initial latency, down from over a second; Tau Voice v2 79.6% (from 65.1%); 2,000+ preset voices; proactive video ("speak up when the scene changes"); SynthID on every audio stream; voice replication gated behind verbal consent checks | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) |

Reported prices give a sense of scale: GPT-Realtime-2 lists $32 per million audio input tokens and $64 per million output ([OpenAI, May 2026](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/)); Gemini 3.8 Live lists about $0.005 a minute in and $0.018 out ([Google, Sep 2026](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/)), and VentureBeat reports the same per-minute rates for Gemini 4 Live (second-hand; Google's launch post gives no prices) ([VentureBeat, Dec 2026](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x)).

### The Speech-to-Speech Leaderboard

Artificial Analysis's Speech-to-Speech Index (launched Jun 2026) averages four equal parts: speech reasoning on Big Bench Audio (1,000 spoken questions adapted from Big Bench Hard, answered in audio), agentic performance on τ-Voice 2.0, arena preference, and task success rate. As read on Dec 9, 2026 ([Artificial Analysis](https://artificialanalysis.ai/speech-to-speech)):

| Rank | Model | Index | Big Bench Audio | Time to first audio |
|---|---|---|---|---|
| 1 | Phonic 1.1 (High) | 90.1 | 99.5% | 0.80 s |
| 3 | Grok Voice 3.0 | 85.5 | 98.5% | 0.81 s |
| 4 | Gemini 4 Live (High) | 84.7 | 98.3% | 0.39 s |
| 5 | GPT-Live-1 (Astra, medium) | 83.3 | 90.1% | 1.34 s |
| 7 | Eleven Realtime v1 Max | 80.1 | 98.8% | 0.57 s |
| 10 | Qwen Audio 3.0 Realtime Plus | 75.7 | 99.2% | 1.54 s |

```mermaid
quadrantChart
    title Speech-to-speech models, Dec 9 2026 (Artificial Analysis)
    x-axis Slow first audio --> Fast first audio
    y-axis Lower index --> Higher index
    quadrant-1 Fast and strong
    quadrant-2 Strong but slow
    quadrant-3 Slow and weaker
    quadrant-4 Fast but weaker
    Phonic 1-1: [0.64, 0.91]
    Grok Voice 3: [0.64, 0.70]
    Gemini 4 Live: [0.97, 0.67]
    GPT-Live-1: [0.17, 0.61]
    Eleven Realtime Max: [0.84, 0.46]
    Qwen Audio 3 RT Plus: [0.03, 0.26]
```

*Positions are scaled from the table: x from 1.54 s (left) to 0.39 s (right), y from an index of 70 (bottom) to 92 (top).*

Three readings:

- **Speech reasoning is near ceiling on this test:** most leaders score 98 to 99.5% on Big Bench Audio, so agentic tasks and human preference now decide the ranking.
- **Specialists lead:** a voice-only startup tops a board that includes OpenAI and Google.
- **Latency varies 4x** among the top ten (0.39 s to 1.54 s), and reasoning effort moves a single model along that axis.

### Open ASR and TTS

- **Recognition:** Cohere Transcribe (Mar 26, 2026; 2B, 14 languages, Apache 2.0) took first place at 5.42% WER ([Cohere](https://cohere.com/blog/transcribe)). The Open ASR Leaderboard grew from 60+ models from 18 organizations in Nov 2025 ([Hugging Face](https://huggingface.co/blog/open-asr-leaderboard)) to 86 from 26 in its Mar 2026 paper. Open English leaders are 1B to 8B Conformer-plus-decoder models; NVIDIA's Parakeet transducers own the speed end. Closed models still lead multilingual (ElevenLabs Scribe v2, 2.67 average WER; best open, Voxtral Small 24B, 3.70) and long-form ([Open ASR Leaderboard paper](https://arxiv.org/abs/2510.06961)). Whisper Large v3 remains the broad multilingual baseline (99 languages) but no longer leads anything.
- **Synthesis:** open TTS is now small. Kyutai's Pocket TTS runs on CPU with voice cloning ([Kyutai, Jan 2026](https://kyutai.org/blog/2026-01-13-pocket-tts/)); LFM3-Audio-2B reports the best English TTS naturalness (UTMOSv2 3.83) in its own comparison table ([Liquid AI](https://huggingface.co/LiquidAI/LFM3-Audio-2B)). Sesame found naturalness scores saturated: listeners could not tell CSM from human recordings without context, but "consistently favor the original recordings" given the previous 90 seconds of conversation, so the remaining gap is conversational prosody ([Sesame](https://sesame.com/research)).

### Duplex Front Ends, Thinking Back Ends

The clearest 2026 pattern is a split between a fast speech layer and a slower reasoning layer, the cascade reborn inside end-to-end systems:

- **OpenAI** prices GPT-Live-1 as a "front-end voice layer" with the back-end model and agent harness chosen separately ([OpenAI, Sep 2026](https://openai.com/index/introducing-gpt-live-1-in-the-api/)).
- **Google** runs tool calls asynchronously in Gemini 3.8 Live, and its Extended Thinking variant can think "in the background" and narrate it ([Google, Sep 2026](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/)).
- **Kyutai's MoshiRAG** lets a full-duplex model keep talking while it fetches knowledge from a text LLM ([Kyutai, Apr 2026](https://kyutai.org/blog/2026-04-30-moshi-rag/)).
- **Qwen's Thinker-Talker** is the same split inside one trained system.

The reason is the latency budget: a [[Reasoning Models|reasoning model]] can't think for seconds while the user waits in silence, so the voice layer keeps the conversation going (acknowledges, asks a clarifying question, narrates progress) while [[Tool Use and MCP|tools]] and reasoning run. Voice agents that act on screens and accounts feed into [[Computer-Use Agents]].

## ***Trade-offs & Open Problems***
---
*The core tension is still latency against quality, now joined by social problems a text model never had: when to speak, whose voice it is, and whether a sound in the room is an instruction.*

| Choice | Option A | Option B | What decides it |
|---|---|---|---|
| Architecture | Cascaded (ASR, LLM, TTS) | End-to-end speech model | Need for tone, overlap and low latency vs swapping in the best text LLM and filtering text |
| Duplex | Half-duplex with interruption | Full-duplex streams | Natural overlap vs risk of talking over the user ([Full-Duplex-Bench](https://arxiv.org/abs/2503.04721)) |
| Speech tokens | Few codebooks, low frame rate | Many codebooks, high frame rate | Sequence length and latency vs voice fidelity |
| Synthesis | Codec LM (autoregressive) | Flow matching (parallel) | Streaming and prompt-based cloning vs speed and stability per utterance |
| Recognition decoder | CTC or transducer | Attention or LLM decoder | Throughput (RTFx in the thousands) vs best WER ([Open ASR Leaderboard](https://arxiv.org/abs/2510.06961)) |
| Reasoning effort | Minimal | High | Time to first audio vs answer quality |

### Latency vs Quality

Reasoning costs time, and in voice the user hears every millisecond. The leaderboard shows GPT-Live-1 at medium effort taking 1.34 s to first audio against 0.39 s for Gemini 4 Live at high ([Artificial Analysis](https://artificialanalysis.ai/speech-to-speech)), and OpenAI made "low" the default effort for GPT-Realtime-2 for "lower latency for straightforward interactions" ([OpenAI, May 2026](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/)). Codec choices trade the same way: more codebooks or a delay pattern improve sound but push back the first frame ([Sesame](https://sesame.com/research)). And speech models still lag text models on understanding: Kyutai notes many can't even tell whether you are speaking in a high or a low voice ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)).

### Turn-Taking

Knowing when to talk is the hardest part of conversation to benchmark and train. Full-Duplex-Bench measures four behaviors (pause handling, backchanneling, smooth turn-taking, handling interruptions) and found a clean split in 2025 models: end-to-end Moshi barged in on 98.5% of pauses, while Gemini Live took over on 25.5% but sometimes failed to take the turn at all when the user had finished (65.5% on real dialogue) ([Lin et al., 2025](https://arxiv.org/abs/2503.04721)). The 2026 answer is post-training for interactivity (Kyutai's RL work; OpenAI's claim of almost 80% fewer interruptions during thinking pauses, vendor-reported) and native turn-intent recognition (Qwen3.5-Omni). Norms also differ by language: average turn gaps range from about 7 ms in Japanese to about 500 ms in Danish ([Stivers et al., 2009](https://pubmed.ncbi.nlm.nih.gov/19553212/)), so one turn-taking policy may not suit every user.

### Voice Cloning, Misuse and Watermarking

Zero-shot cloning went from a research result (VALL-E's 3-second prompt, [Wang et al., 2023](https://arxiv.org/abs/2301.02111)) to software that runs on a laptop CPU (Pocket TTS, [Kyutai, Jan 2026](https://kyutai.org/blog/2026-01-13-pocket-tts/)). Responses so far:

- **Law:** the US FCC ruled unanimously in Feb 2024 that AI-generated voices are "artificial" under the Telephone Consumer Protection Act, putting AI-voice robocalls under its consent rules ([FCC](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal)).
- **Gating:** Google limits Gemini 4 Live Translate's voice replication to vetted projects "backed by verbal consent verification" ([Google, Dec 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)); OpenAI requires developers to make clear to users when they are talking to an AI ([OpenAI, May 2026](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/)). Pocket TTS's README prohibits cloning a voice "without explicit and lawful consent", a policy rather than a technical block ([Kyutai](https://github.com/kyutai-labs/pocket-tts)).
- **Watermarking:** Google marks every Gemini 4 Live audio stream with an imperceptible SynthID watermark ([Google, Dec 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)). AudioSeal (Jan 2024) detects watermarks "up to the sample level", so it can flag the edited part of a clip, and runs "up to two orders of magnitude faster" than earlier detectors ([San Roman et al.](https://arxiv.org/abs/2401.17264)). The open problem: a watermark only marks audio from cooperating providers; open-weight models can be run without one, so detection of unmarked synthetic speech remains a separate, harder problem.

### Evaluation

- **WER hides what matters in conversation.** It ignores names and numbers' importance (vendors now tout "alphanumeric precision" separately), and depends on text normalization choices ([Open ASR Leaderboard paper](https://arxiv.org/abs/2510.06961)).
- **TTS metrics saturate.** WER-of-the-synthesis and speaker similarity are "near-human"; context-free listening tests can't separate models from people, but with-context tests still can ([Sesame](https://sesame.com/research)).
- **Speech-to-speech benchmarks are young.** Big Bench Audio is near ceiling for the leaders; τ-Voice and arena preference carry the ranking ([Artificial Analysis](https://artificialanalysis.ai/speech-to-speech)). Vendor launch posts mostly report relative gains over their own previous models (OpenAI's "15.2% higher") rather than absolute scores. See [[LLM Evaluation and Benchmarks]] for the general problems.

### Audio as an Attack Surface

A model that acts on what it hears can be instructed by anything audible: a video playing in the background, a voicemail, a crafted noise. AudioHijack (Apr 2026) generated adversarial audio, hidden in natural-sounding reverberation, that hijacked 13 large audio-language models with average success of 79% to 96% on unseen user contexts, and induced commercial voice agents from Mistral AI and Microsoft Azure to take unauthorized actions ([Chen et al., 2026](https://arxiv.org/abs/2604.14604); single group). Proactive models that speak up on their own, such as Gemini 4 Live's video mode, widen the channel. The defenses are the agent-security ones covered in [[Prompt Injection and Agent Security]]: treat heard content as data, confirm consequential actions, and keep permissions narrow.

**Other open problems:**

- **Speech-native reasoning.** Most systems still reason in text (inner monologue, Thinker, back-end LLM) and speak the result; whether models can reason well directly in audio is open.
- **Paralinguistics.** Understanding emotion, sarcasm, pitch and who is speaking in overlap lags transcription accuracy ([Kyutai codec explainer](https://kyutai.org/codec-explainer/)).
- **Low-resource languages.** Self-supervised systems cover over 1,000 languages but trail language-specific models ([Hugging Face, Nov 2025](https://huggingface.co/blog/open-asr-leaderboard)); Qwen's omni models speak about 10.
- **Data.** Web-scale audio raises the consent and licensing questions of [[Pretraining Data]], sharpened because a voice identifies a person.

## ***Resources***
---
*Papers and posts behind this note, grouped by what they explain. Lab and vendor posts are self-reported results; Artificial Analysis is third-party.*

**Foundations**
- [Universals and cultural variation in turn-taking in conversation](https://pubmed.ncbi.nlm.nih.gov/19553212/): Stivers et al., PNAS 2009. The human latency budget; figures via [National Geographic's report](https://www.nationalgeographic.com/science/phenomena/2009/06/19/pregnant-pauses-and-rapid-fire-how-do-different-cultures-take-turns-to-talk/) (secondary).
- [Mel scale](https://en.wikipedia.org/wiki/Mel_scale): Wikipedia (secondary), for the mel formula.
- [Connectionist Temporal Classification](https://mediatum.ub.tum.de/doc/1292048/341531.pdf): Graves et al., ICML 2006.
- [Sequence Modeling With CTC](https://distill.pub/2017/ctc): Awni Hannun, Distill 2017. Best explainer of CTC.
- [Deep Neural Networks for Acoustic Modeling in Speech Recognition](https://www.cs.toronto.edu/~hinton/absps/DNN-2012-proof.pdf): Hinton et al., 2012.
- [wav2vec 2.0](https://arxiv.org/abs/2006.11477): Baevski et al., Jun 2020.
- [HuBERT](https://arxiv.org/abs/2106.07447): Hsu et al., Jun 2021.
- [Neural audio codecs: how to get audio into LLMs](https://kyutai.org/codec-explainer/): Kyutai, Oct 2025. Best explainer of RVQ and semantic tokens.

**Recognition**
- [Deep Speech](https://arxiv.org/abs/1412.5567): Hannun et al., Dec 2014.
- [Conformer](https://arxiv.org/abs/2005.08100): Gulati et al., May 2020.
- [Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356): Radford et al., Dec 2022.
- [Open ASR Leaderboard: Trends and Insights](https://huggingface.co/blog/open-asr-leaderboard): Hugging Face, Nov 2025.
- [Open ASR Leaderboard paper (v4)](https://arxiv.org/abs/2510.06961): Mar 2026 snapshot of 86 systems.
- [Cohere Transcribe](https://cohere.com/blog/transcribe): Cohere, Mar 2026.

**Codecs and speech generation**
- [SoundStream](https://arxiv.org/abs/2107.03312): Zeghidour et al., Jul 2021.
- [AudioLM](https://arxiv.org/abs/2209.03143): Borsos et al., Sep 2022.
- [High Fidelity Neural Audio Compression (EnCodec)](https://arxiv.org/abs/2210.13438): Défossez et al., Oct 2022.
- [Neural Codec Language Models are Zero-Shot TTS Synthesizers (VALL-E)](https://arxiv.org/abs/2301.02111): Wang et al., Jan 2023.
- [SpeechGPT](https://arxiv.org/abs/2305.11000): Zhang et al., May 2023.
- [High-Fidelity Audio Compression with Improved RVQGAN (DAC)](https://arxiv.org/abs/2306.06546): Kumar et al., Jun 2023.
- [CosyVoice](https://arxiv.org/abs/2407.05407): Du et al., Jul 2024.
- [F5-TTS](https://arxiv.org/abs/2410.06885): Chen et al., Oct 2024.
- [Crossing the uncanny valley of conversational voice (CSM)](https://sesame.com/research): Sesame, 2025.
- [Pocket TTS](https://kyutai.org/blog/2026-01-13-pocket-tts/): Kyutai, Jan 2026; details from its [GitHub README](https://github.com/kyutai-labs/pocket-tts).

**Conversational and omni models**
- [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/): OpenAI, May 2024.
- [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037): Kyutai, Sep 2024.
- [Qwen2.5-Omni Technical Report](https://arxiv.org/abs/2503.20215): Qwen, Mar 2025.
- [Unmute](https://kyutai.org/unmute/): Kyutai, May 2025. A modern cascaded system.
- [Qwen3-Omni Technical Report](https://arxiv.org/abs/2509.17765): Qwen, Sep 2025.
- [Hibiki-Zero](https://kyutai.org/blog/2026-02-12-hibiki-zero/): Kyutai, Feb 2026.
- [Qwen3.5-Omni Technical Report](https://arxiv.org/abs/2604.15804): Qwen, Apr 2026.
- [MoshiRAG](https://kyutai.org/blog/2026-04-30-moshi-rag/): Kyutai, Apr 2026.
- [LFM3-Audio-2B model card](https://huggingface.co/LiquidAI/LFM3-Audio-2B): Liquid AI, 2026.

**Where it is now**
- [Advancing voice intelligence with new models in the API (GPT-Realtime-2)](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/): OpenAI, May 7, 2026.
- [gpt-realtime-2.1 and gpt-realtime-2.1-mini](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896): OpenAI developer forum, Jul 2026.
- [Introducing GPT-Live-1 in the API](https://openai.com/index/introducing-gpt-live-1-in-the-api/): OpenAI, Sep 10, 2026.
- [Build real-time voice applications with Gemini 3.8 Live and 3.5 Transcribe](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/): Google, Sep 15, 2026.
- [Qwen3.8-Omni-Flash](https://www.alibabacloud.com/blog/qwen3-8-omni-flash-omni-senses--agentic-delivery-_603580): Alibaba Cloud, Sep 2026.
- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/): Google, Dec 2, 2026.
- [Google unveils Gemini 4 Live and Live Translate](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x): VentureBeat, Dec 2, 2026 (analysis; pricing and competitor comparisons).
- [Speech to Speech leaderboard](https://artificialanalysis.ai/speech-to-speech): Artificial Analysis, read Dec 9, 2026.

**Trade-offs**
- [Full-Duplex-Bench](https://arxiv.org/abs/2503.04721): Lin et al. (Lin, Lian, Li, Wang, Anumanchipalli, Liu, Lee), Mar 2025 (v3 Aug 2025).
- [Proactive Detection of Voice Cloning with Localized Watermarking (AudioSeal)](https://arxiv.org/abs/2401.17264): San Roman et al., Jan 2024.
- [FCC makes AI-generated voices in robocalls illegal](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal): FCC, Feb 2024.
- [Hijacking Large Audio-Language Models via Auditory Prompt Injection (AudioHijack)](https://arxiv.org/abs/2604.14604): Chen et al., Apr 2026 (single group).

## ***Related Notes***
---
*Where speech models borrow their parts from, and the notes on serving, judging and securing them.*

- [[Multimodal Models]] — The broader picture: how audio, images and video enter one model, and the omni-model lineage.
- [[Tokenization and Embeddings]] — Codec and semantic speech tokens are the audio counterparts of text tokens.
- [[Transformer]] — Encoders, decoders and encoder-decoders, all of which appear in speech systems.
- [[Attention]] — Cross-attention in Whisper-style decoders; chunked and causal attention for streaming encoders.
- [[Image and Video Generation]] — Flow matching and diffusion, the machinery behind F5-TTS and CosyVoice's acoustic stage.
- [[Diffusion Language Models]] — Non-autoregressive generation over text, the sibling of non-autoregressive TTS.
- [[Multi-Token Prediction]] — Predicting several codes per step, as Qwen's MTP module and LFM3-Audio do for codebooks.
- [[Speculative Decoding]] — Big-model-then-cheap-head decoding, related to the Temporal/Depth split.
- [[Mixture of Experts]] — The Thinker and Talker in Qwen3-Omni and Qwen3.5-Omni.
- [[Hybrid Attention]] — Qwen3.5-Omni's linear-plus-full attention backbone for hours-long audio.
- [[Vision Encoders and Contrastive Pretraining]] — The image-side counterpart of audio encoders in omni models.
- [[Video Understanding and Visual Token Compression]] — Audio-visual inputs and proactive video in live models.
- [[LLM Serving]] — Real-time per-frame deadlines and many concurrent streams.
- [[KV Cache]] — Codec tokens fill it 25 to 50 times faster than text for the same words.
- [[Reasoning Models]] — Reasoning effort settings and the latency they cost in voice.
- [[Tool Use and MCP]] — Asynchronous tool calls inside voice agents.
- [[Prompt Injection and Agent Security]] — Audio as an injection channel for voice agents.
- [[LLM Evaluation and Benchmarks]] — General benchmark pitfalls, which speech evaluation inherits.
- [[Distillation]] — Mimi distills WavLM into its first codebook; Distil-Whisper shrinks recognizers.
- [[Pretraining Data]] — Weakly supervised web audio and its licensing and consent questions.
- [[Quantization]] — Weight quantization, not to be confused with the residual vector quantization in codecs.
