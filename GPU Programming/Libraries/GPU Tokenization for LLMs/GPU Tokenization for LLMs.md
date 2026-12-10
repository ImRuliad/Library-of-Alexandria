---
tags:
  - gpu-programming
  - libraries
  - cuda
  - tokenization
  - bpe
  - wordpiece
  - llm-serving
  - strings
status: complete
sources:
  - https://arxiv.org/html/2507.11941v1
  - https://arxiv.org/html/2603.02597v1
  - https://arxiv.org/pdf/2610.04951
  - https://arxiv.org/pdf/2610.13325
  - https://arxiv.org/pdf/2607.29678
  - https://arxiv.org/pdf/2610.19801
  - https://arxiv.org/abs/2601.05531v1
  - https://github.com/openai/tiktoken/blob/main/tiktoken_ext/openai_public.py
  - https://raw.githubusercontent.com/marcelroed/gigatoken/main/README.md
  - https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization
  - https://docs.dynamo.nvidia.com/dynamo/user-guides/fastokens-tokenizer
  - https://icml.cc/virtual/2026/poster/61774
  - https://docs.nvidia.com/cudf/26.10/libcudf/api_docs/nvtext_tokenize/
  - https://docs.rapids.ai/api/libcudf/legacy/deprecated
  - https://medium.com/rapids-ai/preprocess-your-training-data-at-lightspeed-with-our-gpu-based-tokenizer-for-bert-language-models-561cf9c46e15
  - https://medium.com/rapids-ai/state-of-the-art-nlp-at-scale-with-rapids-huggingface-and-dask-a885c19ce87b
  - https://developer.nvidia.com/blog/__trashed-4/
  - https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Tokenizer Pipeline|The Tokenizer Pipeline]]
    - [[#BPE Encoding Is a Chain of Merges|BPE Encoding Is a Chain of Merges]]
    - [[#The Pre-Tokenizer Regex|The Pre-Tokenizer Regex]]
    - [[#WordPiece Is Easier|WordPiece Is Easier]]
    - [[#Why a GPU Struggles|Why a GPU Struggles]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Mapping Work to Threads|Mapping Work to Threads]]
    - [[#One Merge Step on a Warp|One Merge Step on a Warp]]
    - [[#Arrays vs Linked Lists|Arrays vs Linked Lists]]
    - [[#Pre-Tokenization Without a Regex Cursor|Pre-Tokenization Without a Regex Cursor]]
    - [[#Launch Overhead, CUDA Graphs and the CPU Crossover|Launch Overhead, CUDA Graphs and the CPU Crossover]]
    - [[#Incremental Tokenization for Sessions|Incremental Tokenization for Sessions]]
    - [[#Exactness Pitfalls|Exactness Pitfalls]]
    - [[#Worked Example: How Much TTFT Is There to Win|Worked Example: How Much TTFT Is There to Win]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Tokenizing text for an LLM is a small string-processing job that usually runs on the host CPU. Prefix caching has made it a large share of time-to-first-token for long agent prompts, and 2025 to 2026 produced the first GPU tokenizers that match the reference token IDs exactly.*

- **Why it matters now.** In agent sessions most of a 100K-token prompt hits the [[KV Cache|prefix cache]], so prefill shrinks and tokenization is what's left. In unmodified vLLM 0.27 on an H100 NVL, tokenizing a 130K-token Llama 3.1 8B prompt is 2% of median TTFT with a cold cache and 67% after a prefix-cache hit ([GraphTok, KTH, Oct 2026](https://arxiv.org/pdf/2610.13325)). TokTier measured tokenization rising from 10% to 64% of TTFT as cache hit rate approaches 0.99 ([TokTier, ASU, Jul 2026](https://arxiv.org/pdf/2607.29678)).
- **BPE is a dependent chain.** Each byte-pair-encoding step merges the lowest-ranked adjacent pair, and the next step depends on the result. GPU tokenizers find parallelism across pre-tokens and across pairs within a step, never across steps. TokTier reports its GPU path is bound by "the chain of dependent BPE merge lookups", using under 80 GB/s of DRAM bandwidth.
- **The regex is the trap.** Before BPE, a regex splits text into pre-tokens (words, digit groups, punctuation runs). BlockBPE dropped it for byte-level splitting and lost math accuracy: Llama-3.1-8B on GSM8K fell from 0.781 to 0.224 ([You, ICML 2025 workshop](https://arxiv.org/html/2507.11941v1)). GraphTok instead compiles each family's regex into per-position boundary predicates plus prefix scans, and reproduces the reference IDs bit for bit on GPT-2, Llama 3, Qwen 2.5, DeepSeek-V3 and Gemma 3.
- **Small inputs stay on the CPU.** A CUDA graph replay costs 0.06 to 0.08 ms at minimum, while the Gigatoken CPU tokenizer encodes 128 tokens in about 2 µs. GraphTok routes inputs under 16 KiB (4 KiB for non-ASCII-heavy text) to the CPU and wins on long ones: a 121K-token request in NVIDIA Dynamo went from 235 ms to 1.2 ms.
- **Fast CPUs are the rival.** Gigatoken reaches about 24.5 GB/s on 144 cores ([Gigatoken README](https://raw.githubusercontent.com/marcelroed/gigatoken/main/README.md)), and NVIDIA Dynamo ships the Rust `fastokens` encoder. For one uncontended request, fast CPU tokenizers come within 4% of GraphTok; the GPU's edge is single-stream latency on huge prompts and freeing host cores.

## ***The Problem***
---
*Every request has to be turned into token IDs before the GPU can run the model. That step is CPU-bound, serial within a string and easy to ignore until caching removes everything else.*

Three workloads hit tokenization hard:

| Workload | What hurts | Typical numbers |
|---|---|---|
| Agentic serving with prefix caching | Each call resends a long, mostly unchanged context; prefill is cached but the whole text is re-tokenized | TraceLab median call: ~119K cached-prefix tokens, 875 new tokens, 95.7% of input tokens from cache ([GraphTok](https://arxiv.org/pdf/2610.13325)) |
| Bulk preprocessing (training data, embeddings, log analytics) | Billions of strings on CPU while GPUs wait | cuDF's 2020 GPU WordPiece tokenizer was up to 271× faster than Python HuggingFace ([RAPIDS, May 2020](https://medium.com/rapids-ai/preprocess-your-training-data-at-lightspeed-with-our-gpu-based-tokenizer-for-bert-language-models-561cf9c46e15)) |
| Genomics language models | Billions of bases; host-side string tokenizers and vocabulary lookups dominate runtime | DNATok: 84 to 95× HuggingFace encoding throughput ([Niktab and Patel, Jan 2026](https://arxiv.org/abs/2601.05531v1)) |

Adding CPU threads helps throughput but not single-request latency, and those cores are shared with retrieval, orchestration and tool calls. In GraphTok's measurements, co-located RAG work on a four-core allocation raised tokenizer latency 27.4× for HuggingFace and 12.2× for tiktoken. PinTok (ICML 2026) attacks the same problem on the CPU side with core and memory pinning and fewer packet copies, reporting up to 95% lower average latency ([PinTok](https://icml.cc/virtual/2026/poster/61774)).

So the question for this note: can the GPU, already sitting next to the CPU, tokenize long text faster than the host, without changing a single token ID?

## ***Foundations***
---
*A tokenizer is a pipeline of normalization, regex splitting and subword merging. Only the last step is the textbook algorithm; the first two are where GPU ports go wrong.*

### The Tokenizer Pipeline

```mermaid
flowchart LR
    A["UTF-8 text"] --> B["Normalize<br/>(e.g. NFC for Qwen)"]
    B --> C["Split off special tokens<br/>(BOS, chat markers)"]
    C --> D["Pre-tokenize<br/>(regex: words, digits, punctuation)"]
    D --> E["Map bytes to base symbols"]
    E --> F["BPE merges per pre-token<br/>(or WordPiece longest match)"]
    F --> G["Token IDs (+ byte spans)"]
```

For background on vocabularies and why models use subwords, see [[Tokenization and Embeddings]]. What matters here is that the pre-tokenizer bounds where merges can happen: BPE never merges across two pre-tokens. That turns one long string into many independent short jobs, which is the parallelism every GPU design uses.

### BPE Encoding Is a Chain of Merges

A trained BPE tokenizer has a **merge table**: pairs of symbols, each with a rank (its order in training). Encoding a pre-token:

1. Start from its bytes (byte-level BPE maps each byte to a base symbol).
2. Among all adjacent pairs that appear in the merge table, find the one with the **lowest rank**; if it occurs more than once, take the **leftmost**.
3. Replace that pair by its merged symbol and repeat until no adjacent pair is in the table.

If a pre-token has $b$ bytes and ends as $t$ tokens, encoding takes exactly

$$m = b - t$$

merge steps, because each merge removes one symbol. *In plain English: every merge glues two pieces into one, so the number of merges is how many pieces disappeared.* A 12-byte word that ends as 2 tokens needed 10 merges, and step $k+1$ can't start until step $k$ has changed the sequence. Naive BPE is $O(n^2)$; CPU libraries get $O(n \log n)$ with a priority queue of pairs ([BlockBPE](https://arxiv.org/html/2507.11941v1)).

### The Pre-Tokenizer Regex

The regex is model-specific. tiktoken's patterns ([openai_public.py](https://github.com/openai/tiktoken/blob/main/tiktoken_ext/openai_public.py)):

```text
GPT-2 / r50k_base:
'(?:[sdmt]|ll|ve|re)| ?\p{L}++| ?\p{N}++| ?[^\s\p{L}\p{N}]++|\s++$|\s+(?!\S)|\s

cl100k_base:
'(?i:[sdmt]|ll|ve|re)|[^\r\n\p{L}\p{N}]?+\p{L}++|\p{N}{1,3}+| ?[^\s\p{L}\p{N}]++[\r\n]*+|\s++$|\s*[\r\n]|\s+(?!\S)|\s
```

Read left to right, each alternative is a kind of pre-token:

| Piece | Meaning | Why it matters on a GPU |
|---|---|---|
| `'(?:[sdmt]\|ll\|ve\|re)` | English contractions (`'s`, `'ll`) | Needs a few characters of lookahead |
| ` ?\p{L}++` | Optional space, then a run of letters | Needs Unicode letter classes, not just ASCII |
| `\p{N}{1,3}+` | Digits in groups of at most three (cl100k; Llama 3 uses the same rule) | Where a group starts depends on the whole digit run, not one character |
| `\s+(?!\S)` | Whitespace not followed by a non-space | A negative lookahead: whether a space ends a run depends on what comes next |

The regex runs left to right with a cursor and alternation order matters, which is why CPU tokenizers run it serially. It is also why "just split on bytes" is not equivalent: the digit rule decides that `1000` is `100` + `0`, and changing that changes the model's input.

### WordPiece Is Easier

BERT-style WordPiece splits on whitespace and punctuation, then encodes each word by **greedy longest match**: take the longest vocabulary prefix, then the longest `##`-prefixed continuation, and so on. Each word is independent and there is no global rank order, so it maps cleanly to one thread or warp per word. That is why NVIDIA's first GPU tokenizer (2020) was WordPiece, and why libcudf still ships `nvtext::wordpiece_tokenize` ([libcudf nvtext tokenize](https://docs.nvidia.com/cudf/26.10/libcudf/api_docs/nvtext_tokenize/)). Current LLMs almost all use byte-level BPE.

### Why a GPU Struggles

- **Ragged work.** Pre-tokens range from 1 byte to thousands (long whitespace or base64 runs). Same problem as [[GPU String Processing]] and [[Grouped GEMM and Ragged Batches]].
- **Serial depth.** The span of the computation is the longest merge chain of any single pre-token, whatever the parallelism.
- **Latency-bound lookups.** Each merge step is a hash-table probe into a merge table of about 50K (GPT-2) to 200K+ entries. Little arithmetic, many dependent memory accesses; see [[Sorting and Hashing on GPUs]].
- **Small inputs.** A chat turn is a few hundred bytes. Kernel launch, host-to-device copy and sync cost more than the CPU's whole encode.
- **Exactness.** A tokenizer that is 99% similar is a different tokenizer. The model was trained on the exact IDs.

## ***How We Got Here***
---
*GPU tokenization started as a data-prep tool for BERT in RAPIDS, then sat quiet until LLM serving made host tokenization visible. 2026 brought exact GPU BPE and, at the same time, much faster CPU tokenizers.*

```mermaid
timeline
    title GPU tokenization
    2020 : cuDF GPU subword (WordPiece) tokenizer, up to 271x HF Python
    2021 : nvtext text functions (subword_tokenize, ngram_tokenize)
    2025 : BlockBPE (ICML workshop), byte-level split, GSM8K drop
         : libcudf 25.06 deprecates subword_tokenize for wordpiece_tokenize
    2026 Q1 : GPUTOK (NYU), fastokens CPU encoder for Dynamo
    2026 Q3 : TokTier exact CPU+GPU tokenization, Gigatoken 24.5 GB/s on CPU
    2026 Q4 : GraphTok exact GPU BPE in one CUDA graph, LLBPE, Delta Tokenizer
```

- **2020, WordPiece for BERT.** Richardson, Allen and Hernandez released a C++/CUDA "GPU Subword Tokenizer" for cuDF series: token IDs, attention mask and per-row metadata to rebuild long logs split with a stride. Up to 271× faster than HuggingFace's Python WordPiece and up to 6.2× faster than the Rust one, but slower below about 100 records ([RAPIDS, May 2020](https://medium.com/rapids-ai/preprocess-your-training-data-at-lightspeed-with-our-gpu-based-tokenizer-for-bert-language-models-561cf9c46e15)). A Sep 2020 follow-up put it at "up to 483x" over `BertTokenizerFast.batch_encode_plus` inside a NER pipeline ([Jawa, Sep 2020](https://medium.com/rapids-ai/state-of-the-art-nlp-at-scale-with-rapids-huggingface-and-dask-a885c19ce87b)).
- **2021, nvtext.** cuDF's `nvtext` grew `subword_tokenize`, `ngram_tokenize` and friends ([NVIDIA, May 2021](https://developer.nvidia.com/blog/__trashed-4/)). libcudf also has `byte_pair_encoding` with `load_merge_pairs`.
- **2025, BlockBPE.** First published GPU BPE aimed at LLM batches: one thread block per string, block-wide min to pick the merge, prefix-scan compaction. Fast at high batch, but it replaced the regex with byte-level splitting and lost exactness ([You, ES-FoMo at ICML 2025](https://arxiv.org/html/2507.11941v1)). In libcudf 25.06, `subword_tokenize` was deprecated in favour of `wordpiece_tokenize` ([libcudf deprecated list](https://docs.rapids.ai/api/libcudf/legacy/deprecated)).
- **2026, serving pressure.** GPUTOK (Mar) tuned BlockBPE-style kernels for long single sequences ([Kadamba and Jaisankar](https://arxiv.org/html/2603.02597v1)). Crusoe and NVIDIA built `fastokens`, a parallel Rust CPU encoder, for Dynamo (Mar) ([Crusoe](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)). TokTier (Jul) and GraphTok (Oct) made GPU BPE exact against reference tokenizers, while Gigatoken (Jul) and Delta Tokenizer (Oct) pushed CPUs much further.

## ***How It Works***
---
*Every GPU tokenizer makes the same four choices: what one thread group owns, how a merge step finds its winner, how the sequence is stored between steps, and how pre-tokens are found without a serial regex.*

### Mapping Work to Threads

| Design | Unit of work | Merge winner | Pre-tokenization | Exact? |
|---|---|---|---|---|
| BlockBPE (2025) | One thread block per string, one thread per byte | Block-wide min reduction | Byte-level, regex dropped | No (GSM8K 0.781 → 0.224) |
| GPUTOK (Mar 2026) | One block per chunk of a long sequence | Block-wide argmin, double-buffered compaction | Not described; drops GPT-2's pre-tokenizer per GraphTok | No (989,225 tokens for a 1M-token input) |
| LLBPE (Oct 2026) | One thread per token, linked list per block | `atomicCAS` min into shared memory | Trie with KMP-style failure links, one linear scan | No (cross-block pairs never merged; ~96 to 99% similar) |
| TokTier (Jul 2026) | GPU path for large stateless requests | Not detailed in this note | GPT-family regex rewritten as run-local rules | Yes, zero divergence across 17 tokenizer families |
| GraphTok (Oct 2026) | One warp per pre-token (≤64 symbols), shared-memory tournament tree to 512, block path above | Warp `__reduce_min_sync` on packed (rank, position) | Per-family boundary predicates + prefix scans | Yes, bit for bit on 5 families |

The trend is from "one block per string" (simple, but a long string serializes inside one SM and a short one wastes a block) to "one warp per pre-token" (pre-tokens are short, so most fit in a warp, and thousands run at once). It is the same thread-vs-warp-vs-block granularity choice as in [[GPU String Processing]].

### One Merge Step on a Warp

A sketch of GraphTok's inner step for a pre-token of up to 33 symbols, one lane per adjacent pair. This is an illustration of the idea, not the paper's code.

```cuda
// lane i owns the pair (sym[i], sym[i+1]); n = current symbol count
unsigned key = 0xFFFFFFFFu;                       // "no merge here"
if (i + 1 < n) {
    uint64_t v = merge_table.find(pack(sym[i], sym[i+1]));  // rank<<32 | merged id
    if (v != NOT_FOUND)
        key = (uint32_t(v >> 32) << 6) | i;       // rank high, position low
}
unsigned best = __reduce_min_sync(0xFFFFFFFFu, key);   // one instruction, sm_80+
if (best == 0xFFFFFFFFu) return;                  // nothing left to merge
int pos = best & 63;                              // leftmost lowest-rank pair
```

Line by line:

- `key = 0xFFFFFFFF`: lanes with no valid pair offer the largest possible key so they never win.
- `merge_table.find(...)`: one hash probe per lane. GPUTOK and LLBPE store the table in a cuCollections map with key `(a << 32) | b` and value `(rank << 32) | new_token`, so one probe returns both the rank and the merged ID ([GPUTOK](https://arxiv.org/html/2603.02597v1); [LLBPE](https://arxiv.org/pdf/2610.04951)).
- `(rank << 6) | i`: packing the rank in the high bits and the position in the low bits means a plain integer minimum picks the lowest rank, and among equal ranks the leftmost position. GraphTok: "the lowest rank wins, and the position component resolves equal-rank occurrences leftmost first, which is exactly the reference merge order" ([GraphTok](https://arxiv.org/pdf/2610.13325)). Six position bits cover 64 symbols; ranks up to 2^26 fit above them.
- `__reduce_min_sync`: a hardware warp reduction on compute capability 8.0 and later; older GPUs use a shuffle tree ([[Warp Divergence and Warp-Level Primitives]]).
- The lane at `pos` then writes the merged symbol, the pair to its right is removed, and the loop repeats. Only the two pairs touching the merge change, so only those lanes need new probes; LLBPE caches each lane's probe result and re-queries only changed pairs, cutting lookups per step from $O(N)$ to $O(1)$.

### Arrays vs Linked Lists

After a merge the sequence is one symbol shorter. Two ways to keep it:

- **Compact an array.** Each thread flags whether its symbol survives, an exclusive [[Parallel Reduction and Scan|prefix scan]] gives each survivor its new index, and survivors move left. BlockBPE uses a CCCL block scan; GPUTOK uses double-buffered shared-memory arrays. Cost: $O(n)$ memory traffic per merge.
- **Linked list.** LLBPE keeps `tokens[]` and `nextToken[]` arrays and marks deleted nodes with -1, so a merge is "a constant-time pointer update touching only the two tokens being merged". It reports 370 MB/s at sequence length 128, 5.2× GPUTOK's 71.3 MB/s, falling to 38.7 MB/s at length 1024 (A100, merge kernel only, GPT-2 vocabulary) ([LLBPE](https://arxiv.org/pdf/2610.04951)).

Warp-per-pre-token designs sidestep most of this: a pre-token of 30 symbols lives in registers or a few shared-memory words, and compaction is a warp ballot plus popcount.

### Pre-Tokenization Without a Regex Cursor

GraphTok replaces the serial regex scan with a question every position can answer in parallel: *does a pre-token start here?* Each thread looks at its code point's Unicode class and a small neighbourhood; where a rule needs run context, a segmented prefix scan supplies it ([GraphTok](https://arxiv.org/pdf/2610.13325)).

Worked example, the Llama 3 digit rule `\p{N}{1,3}`. A digit starts a pre-token exactly when it starts its digit run, or its offset within the run is a multiple of 3. For the text `x12345`:

| Position | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Char | x | 1 | 2 | 3 | 4 | 5 |
| Is digit | 0 | 1 | 1 | 1 | 1 | 1 |
| Offset in digit run (segmented scan) | – | 0 | 1 | 2 | 3 | 4 |
| Starts a digit pre-token | – | yes | no | no | yes | no |

Result: `123` and `45`, the same as the regex. A second scan over the boundary flags turns them into pre-token indices, which become the work list for the merge kernels.

Two other approaches:

- **TokTier** rewrites the GPT-family regex as "run-local rules", the same idea in spirit, and keeps segments under 2 KB on the CPU ([TokTier](https://arxiv.org/pdf/2607.29678)).
- **LLBPE** compiles the rules into a trie with KMP-style failure links and runs one $O(N+P)$ linear scan, overlapped with file reading.

Rules that are hard to make local, like Unicode NFC normalization, stay on the host in both TokTier and GraphTok (for Qwen). This is the same parallel-automata problem covered in [[GPU Regex and Automata Matching]], but with the extra demand that the split match one specific regex engine's leftmost-first semantics exactly.

### Launch Overhead, CUDA Graphs and the CPU Crossover

Tokenizing one request is a pipeline of several kernels (boundaries, scans, merges, compaction, copy-out), and launching them one by one costs more than the work for most inputs. GraphTok captures the whole pipeline as one [[CUDA Graphs|CUDA graph]]:

- A **ladder of graphs**, one per power-of-two input size (at most eight, 1 KiB floor). Buffers and grid sizes are fixed at capture; device-side counters record how much is live, so one graph serves any input up to its size.
- The host copies the input, replays the graph and reads back a small status. A replay costs 0.06 to 0.08 ms at minimum.
- For a 1M-token Llama 3 input, replay is about 1.0 ms and the full call about 1.8 ms; the gap is transfers and output materialization. BPE merging is the largest stage for all five tokenizer families.

Because a fast CPU encoder does 128 tokens in about 2 µs, GraphTok sends inputs below **16 KiB** of mostly-ASCII text (4 KiB if more than 1/64 of bytes start a non-ASCII character) to the CPU engine and only larger ones to the GPU ([GraphTok](https://arxiv.org/pdf/2610.13325)). GPUTOK found the same shape: slower than tiktoken at 256 tokens (4.98 ms vs 1.92 ms on an RTX 4070), parity near 2,000 tokens, and 53.4 ms vs 598.1 ms at 131K tokens; CUDA memory allocation was 70 to 80% of CUDA API time, the motivation for preallocated graph buffers ([GPUTOK](https://arxiv.org/html/2603.02597v1)).

```mermaid
sequenceDiagram
    participant F as Serving frontend (CPU)
    participant G as GPU tokenizer
    F->>F: size < 16 KiB? encode on CPU and return
    F->>G: copy text (pinned buffer)
    F->>G: replay graph for size class
    G->>G: boundaries → scans → warp merges → compact
    G-->>F: status + token IDs (or keep IDs on device)
    F->>F: hand IDs to the engine
```

GraphTok also has a device-resident output path so the IDs can stay on the GPU for the model, which avoids the copy back (see [[Streams, Events and Async Execution]] for pinned-memory transfers).

### Incremental Tokenization for Sessions

The cheapest tokenization is the one you skip. Agent turns append a few hundred tokens to a context you already tokenized last turn. TokTier and Delta Tokenizer (both Zhang and Cao, ASU) keep each session's token IDs and byte spans (about 16 bytes per token in TokTier), re-encode only the appended text plus a short tail of the old context, and splice the two only where a cut is provably safe ([TokTier](https://arxiv.org/pdf/2607.29678); [Delta Tokenizer](https://arxiv.org/pdf/2610.19801)).

A cut is safe only where the pre-tokenizer could not move it, it doesn't split a special-token string, and normalization is the same on both sides. If the check fails, the window widens or the request falls back to full tokenization. TokTier's median repair takes 0.5 to 1.1 ms from 100K to 3M characters; Delta Tokenizer brings a turn from 93 to 99 ms down to about 2 ms on the CPU alone. The GPU then only handles new sessions and rebuilds: TokTier's GPU path encodes 1M characters in 0.87 ms and sustains 3.8 to 4.7 GB/s.

### Exactness Pitfalls

| Shortcut | What went wrong | Source |
|---|---|---|
| Byte-level split instead of the regex | Numbers and runs like `...` split differently (the paper: `1000` "should be split as `100` `0`"); GSM8K 0.781 → 0.224 while MMLU barely moved | [BlockBPE](https://arxiv.org/html/2507.11941v1) |
| Dropping the GPT-2 pre-tokenizer | 989,225 tokens instead of 1,000,000 on a books input | [GraphTok](https://arxiv.org/pdf/2610.13325) on GPUTOK |
| Merges confined to thread blocks | Pairs across block boundaries never merge; 96% similarity on War and Peace | [LLBPE](https://arxiv.org/pdf/2610.04951) |
| Cutting without checking normalization | 2,115 differences in 100,000 Qwen3 strings | [Delta Tokenizer](https://arxiv.org/pdf/2610.19801) |
| Special tokens declared only in `tokenizer_config.json` | Encoded as plain text, different IDs | [Dynamo fastokens docs](https://docs.dynamo.nvidia.com/dynamo/user-guides/fastokens-tokenizer) |

The lesson the 2026 papers drew: similarity metrics (normalized Levenshtein) hide exactly the cases that hurt, digits and code. TokTier runs a sampled shadow verifier on 5% of live traffic, which caught a history-dependent bug in an external tokenizer.

### Worked Example: How Much TTFT Is There to Win

Amdahl's law bounds the TTFT gain from a faster tokenizer. If tokenization is a fraction $f$ of TTFT and becomes $s$ times faster:

$$\text{speedup} = \frac{1}{(1-f) + f/s} \;\le\; \frac{1}{1-f}$$

*In plain English: you can never win more than the part you removed.*

- **Cold cache**, Llama 3.1 8B, 130K tokens: $f = 0.02$. Even infinite $s$ gives $1/0.98 \approx 1.02$, a 2% gain. GraphTok measured 2 to 4% better mean TTFT cold.
- **Prefix-cache hit:** $f = 0.67$. The ceiling is $1/0.33 \approx 3.0\times$. With GraphTok taking the tokenizer from the dominant cost to 1.4 to 2.5% of TTFT, measured mean TTFT improved 2.06 to 2.43× for 32K to 128K prompts in vLLM, below the ceiling because templating, hashing and scheduling remain on the host.
- **Same logic, CPU side:** fastokens cut 100K-token tokenization on Grace from 149 to 165 ms to 6 to 13 ms, which gave up to 40% lower TTFT for GPT-OSS-120B but only 18% for DeepSeek V3, where prefill is a larger share ([Crusoe](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)).

**Bandwidth sanity check.** TokTier's GPU path runs 3.8 to 4.7 GB/s of text using under 80 GB/s of DRAM traffic. On the RTX PRO 6000 Blackwell it ran on (1,792 GB/s of GDDR7, [NVIDIA](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/)), that is under 5% of peak bandwidth: the kernel is latency-bound on dependent hash probes, not memory-bound, so the [[Roofline Model and Arithmetic Intensity|roofline]] is the wrong model and [[Occupancy and Latency Hiding|latency hiding]] across many pre-tokens is the right one.

## ***Where It Is Now***
---
*As of November 2026, exact GPU BPE exists for the main open-model tokenizer families, serving stacks have adopted much faster CPU tokenizers first, and session-incremental tokenization is the biggest single win.*

- **GraphTok (KTH, Oct 2026).** Exact on GPT-2, Llama 3, Qwen 2.5/3, DeepSeek-V3 and Gemma 3; rejects unsupported `tokenizer.json` structures rather than approximating. 1M GPT-2 tokens in 1.7 to 3.2 ms including transfers on an H100 NVL; 4.7 to 6.0× faster than Gigatoken on the largest Llama 3 input. Integrations: a vLLM tokenizer-factory adapter (Llama 3, Qwen) and a Dynamo backend selected with `DYN_TOKENIZER=graphtok`. In a Dynamo fleet simulation at a 2 s P99 target with 121K-token requests, it sustained 518 requests/s vs 296 for Gigatoken and 18.5 for Dynamo's default tokenizer. Caveat: GPU fleet timing was simulated; only the tokenizer ran on real hardware ([GraphTok](https://arxiv.org/pdf/2610.13325)).
- **TokTier (ASU, Jul 2026).** Stateful CPU repair plus GPU full tokenization, zero divergence across 17 tokenizer families (including 1.5×10^10 split checks). On four RTX PRO 6000 Blackwell GPUs with vLLM 0.25: median TTFT 16 to 34% lower under load; a 4-core repair pool plus one GPU held 1,821 requests/s at a 50 ms P99 vs 40 for a 16-core stateless CPU frontend. WordPiece stays on the CPU ([TokTier](https://arxiv.org/pdf/2607.29678)).
- **Fast CPU tokenizers.** Gigatoken (Rust, SIMD pre-tokenization, pre-token cache, multithreading): about 24.5 GB/s on a 144-core EPYC 9565, 989× HuggingFace and 681× tiktoken on GPT-2; no WordPiece yet; SentencePiece models 1.4 to 5 GB/s ([README](https://raw.githubusercontent.com/marcelroed/gigatoken/main/README.md)). `fastokens` is a Dynamo tokenizer backend (`--tokenizer fastokens`) with a 9.1× average speedup over HuggingFace ([Dynamo docs](https://docs.dynamo.nvidia.com/dynamo/user-guides/fastokens-tokenizer)). Delta Tokenizer: 59% lower median TTFT for Qwen3-8B in SGLang at 100K tokens, CPU only.
- **Research kernels.** BlockBPE (2025), GPUTOK and LLBPE (2026) are kernel studies on the GPT-2 vocabulary without end-to-end serving integration; none is exact against the reference.
- **RAPIDS.** libcudf (26.10 docs) ships `wordpiece_tokenize`, `byte_pair_encoding` with `load_merge_pairs` (the `bpe_merge_pairs` struct is deprecated since 26.04), plus whitespace, character and vocabulary tokenizers, for dataframe-scale text processing ([nvtext tokenize](https://docs.nvidia.com/cudf/26.10/libcudf/api_docs/nvtext_tokenize/)). AMD's hipDF mirrors the cuDF API on [[ROCm and HIP]].
- **Beyond text.** DNATok streams 1.27 to 1.84×10^8 DNA tokens/s with byte lookup tables and pinned-memory overlap ([Niktab and Patel](https://arxiv.org/abs/2601.05531v1)).

## ***Trade-offs & Open Problems***
---
*The GPU wins on long prompts and on host-CPU budget; it loses on tiny inputs and on exotic tokenizers. Most of the real gain in 2026 came from not re-tokenizing at all.*

- **GPU vs CPU.** On a many-core host Gigatoken's warm batch throughput (5.3 GB/s) beats GraphTok's complete call (2.2 GB/s), but it uses all 96 hardware threads. The GPU wins single-stream latency for very long contexts and saves host cores (8.7× and 6.7× less host CPU per call than Gigatoken at 130K and 590K tokens). Comparisons are not normalized for cost or power.
- **Exactness coverage.** Each GPU tokenizer supports named families and must reject the rest. New regex patterns, normalizers or added tokens mean new predicate code. Zero divergence on test corpora is evidence, not proof.
- **Serial depth.** No design parallelizes within a merge chain. A pathological pre-token (a 10K-character run of one letter or a long base64 blob) still takes thousands of dependent steps; GraphTok's block-level fallback path exists for exactly this.
- **Byte spans and decoding.** TokTier's GPU path emits IDs without byte spans, so session initialization runs the reference tokenizer for spans (up to 14 ms). Detokenization for streaming output stays on the CPU in Dynamo's fastokens (it falls back to HuggingFace for decode).
- **The next bottleneck.** With the tokenizer fixed, Dynamo's request path (parsing, chat templating, hashing, sending IDs) becomes the limit, and vLLM's 16-token KV blocks shrink GraphTok's lead.
- **Byte-level pre-tokenization in training.** BlockBPE suggests training models with byte-level pre-tokenization so inference can skip the regex. Byte-level models with learned patching ([[Tokenization and Embeddings]]) would remove BPE altogether but are not in frontier releases.
- **Where to put the tokenizer.** On a [[Coherent CPU-GPU Superchips|superchip]] the CPU and GPU share memory, which narrows the transfer cost that sets the crossover; no 2026 paper here measured that case.

## ***Resources***
---
*Start with GraphTok for the full exact design and the TTFT measurements, BlockBPE for the simplest kernel, and TokTier or Delta Tokenizer for incremental session tokenization.*

**Exact GPU and hybrid tokenizers**
- [Taking Tokenization off the Host for Agentic LLM Serving](https://arxiv.org/pdf/2610.13325): Siavashi, Schwinte, Banaei, Maguire, Chiesa and Kostić (KTH), Oct 2026. GraphTok.
- [TokTier: Exact Stateful CPU+GPU Tokenization for Agentic LLM Serving](https://arxiv.org/pdf/2607.29678): Zhang and Cao (Arizona State), Jul 2026.

**GPU BPE kernels**
- [BlockBPE: Parallel BPE Tokenization](https://arxiv.org/html/2507.11941v1): You (UC Berkeley), ES-FoMo at ICML 2025.
- [GPUTOK: GPU Accelerated Byte Level BPE Tokenization](https://arxiv.org/html/2603.02597v1): Kadamba and Jaisankar (NYU), Mar 2026.
- [LLBPE: Linked-List Based GPU-Parallel BPE Tokenizer](https://arxiv.org/pdf/2610.04951): Kovilur, Shekar and Azad (Texas A&M), Oct 2026.

**CPU tokenizers and serving**
- [Delta Tokenizer](https://arxiv.org/pdf/2610.19801): Zhang and Cao (Arizona State), Oct 2026. Safe cuts, incremental repair.
- [Gigatoken README](https://raw.githubusercontent.com/marcelroed/gigatoken/main/README.md): Rød, 2026. SIMD pre-tokenization and benchmarks.
- [Reducing TTFT by CPUMaxxing Tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization): Crusoe and NVIDIA, Mar 2026. fastokens and the Amdahl effect.
- [Dynamo fastokens tokenizer](https://docs.dynamo.nvidia.com/dynamo/user-guides/fastokens-tokenizer): NVIDIA docs.
- [PinTok](https://icml.cc/virtual/2026/poster/61774): Choi, Chin and Ryu, ICML 2026.
- [tiktoken openai_public.py](https://github.com/openai/tiktoken/blob/main/tiktoken_ext/openai_public.py): the reference pre-tokenizer regexes.

**RAPIDS**
- [Preprocess Your Data at Lightspeed with Our GPU-based Tokenizer for BERT](https://medium.com/rapids-ai/preprocess-your-training-data-at-lightspeed-with-our-gpu-based-tokenizer-for-bert-language-models-561cf9c46e15): Richardson, Allen and Hernandez, May 2020.
- [Run State of the Art NLP Workloads at Scale with RAPIDS, HuggingFace, and Dask](https://medium.com/rapids-ai/state-of-the-art-nlp-at-scale-with-rapids-huggingface-and-dask-a885c19ce87b): Jawa, Sep 2020.
- [NLP and Text Processing with RAPIDS](https://developer.nvidia.com/blog/__trashed-4/): Jawa, May 2021.
- [libcudf nvtext tokenize API](https://docs.nvidia.com/cudf/26.10/libcudf/api_docs/nvtext_tokenize/) and [deprecated list](https://docs.rapids.ai/api/libcudf/legacy/deprecated).

**Other domains**
- [DNATokenizer](https://arxiv.org/abs/2601.05531v1): Niktab and Patel, Jan 2026. GPU-first DNA tokenization.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Tokenization and Embeddings]] — What BPE, WordPiece and vocabularies are, and why models use them.
- [[GPU String Processing]] — Offsets layouts and thread/warp/block-per-string granularity, the substrate for GPU tokenizers.
- [[GPU Regex and Automata Matching]] — Parallel regex and automata, the general form of the pre-tokenization problem.
- [[LLM Serving]] — Where tokenization sits in a request's path and in TTFT.
- [[KV Cache]] — Prefix caching, the reason tokenization became the bottleneck.
- [[CUDA Graphs]] — Capturing the tokenizer pipeline to beat launch overhead.
- [[Warp Divergence and Warp-Level Primitives]] — `__reduce_min_sync`, ballots and shuffles used in warp-per-pre-token merging.
- [[Parallel Reduction and Scan]] — Block-wide min, compaction scans and segmented scans for boundaries.
- [[Sorting and Hashing on GPUs]] — GPU hash tables (cuCollections) that hold the merge table.
- [[Occupancy and Latency Hiding]] — Why a latency-bound chain of probes needs many pre-tokens in flight.
- [[Roofline Model and Arithmetic Intensity]] — Why tokenization sits far below both roofs.
- [[Shared Memory and Bank Conflicts]] — Where per-block token buffers and tournament trees live.
- [[Grouped GEMM and Ragged Batches]] — Another ragged-batch problem solved with offsets and binning.
- [[Work Stealing and Dynamic Load Balancing]] — Routing long and short pre-tokens to different paths.
- [[Streams, Events and Async Execution]] — Pinned buffers and overlapping host-to-device copies.
- [[Top-k and Sampling Kernels]] — The other end of the pipeline: turning logits back into token IDs.
- [[Coherent CPU-GPU Superchips]] — Shared CPU-GPU memory that could move the CPU/GPU crossover.
- [[ROCm and HIP]] — hipDF's tokenizer APIs on AMD GPUs.
- [[GPU Databases and Dataframes]] — libcudf, home of the nvtext tokenizers.
- [[LLM Serving Frontend Overheads on the Host]] — The rest of the host path around tokenization: templating, hashing, scheduling, detokenization, and how engines overlap or remove it.
