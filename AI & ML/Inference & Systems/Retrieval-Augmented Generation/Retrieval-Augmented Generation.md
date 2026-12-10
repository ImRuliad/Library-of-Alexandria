---
tags:
  - ai-ml
  - inference-systems
  - rag
  - retrieval
  - embeddings
  - search
status: draft
sources:
  - https://doi.org/10.1561/1500000019
  - https://lucene.apache.org/core/10_4_0/core/org/apache/lucene/search/similarities/BM25Similarity.html
  - https://arxiv.org/abs/2002.08909
  - https://arxiv.org/abs/2004.04906
  - https://arxiv.org/abs/2004.12832
  - https://arxiv.org/abs/2005.11401
  - https://arxiv.org/abs/2007.01282
  - https://arxiv.org/abs/2104.08663
  - https://arxiv.org/abs/2112.01488
  - https://arxiv.org/abs/2112.04426
  - https://arxiv.org/abs/2205.09707
  - https://arxiv.org/abs/2205.13147
  - https://arxiv.org/abs/2210.07316
  - https://arxiv.org/abs/2304.09542
  - https://arxiv.org/abs/2309.15217
  - https://arxiv.org/abs/2404.16130
  - https://arxiv.org/abs/2407.01449
  - https://arxiv.org/abs/2407.12883
  - https://arxiv.org/abs/2409.04701
  - https://arxiv.org/abs/2501.01880
  - https://arxiv.org/abs/2502.13595
  - https://arxiv.org/abs/2503.09516
  - https://arxiv.org/abs/2506.05176
  - https://arxiv.org/abs/2508.06600
  - https://arxiv.org/abs/2508.16757
  - https://arxiv.org/abs/2509.02558
  - https://arxiv.org/abs/2603.20432
  - https://arxiv.org/abs/2605.27295
  - https://arxiv.org/abs/2606.25656
  - https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
  - https://www.anthropic.com/news/contextual-retrieval
  - https://www.anthropic.com/engineering/multi-agent-research-system
  - https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
  - https://www.anthropic.com/claude-opus-5-5
  - https://openai.com/index/introducing-deep-research/
  - https://openai.com/index/browsecomp/
  - https://openai.com/index/gpt-6-astra/
  - https://blog.google/products/gemini/google-gemini-deep-research/
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2/
  - https://huggingface.co/blog/rteb
  - https://huggingface.co/blog/multi-vector-encoder
  - https://cursor.com/blog/semsearch
  - https://www.trychroma.com/research/context-rot
  - https://www.maximem.ai/blog/best-embedding-models-2026
  - https://awesomeagents.ai/leaderboards/embedding-model-leaderboard-mteb-april-2026/
  - https://ai.engineer/talks/zKk7sDMGDEQ-benchmarking-semantic-code-retrieval-on-claude
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sparse Retrieval and BM25|Sparse Retrieval and BM25]]
    - [[#Dense Bi-Encoders|Dense Bi-Encoders]]
    - [[#Cross-Encoders and Late Interaction|Cross-Encoders and Late Interaction]]
    - [[#Retrieve, Then Read|Retrieve, Then Read]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Two Pipelines|The Two Pipelines]]
    - [[#Scoring, From Dot Products to MaxSim|Scoring, From Dot Products to MaxSim]]
    - [[#Chunking|Chunking]]
    - [[#Hybrid Search and Reciprocal Rank Fusion|Hybrid Search and Reciprocal Rank Fusion]]
    - [[#Reranking|Reranking]]
    - [[#GraphRAG|GraphRAG]]
    - [[#Search as a Tool Inside Reasoning|Search as a Tool Inside Reasoning]]
    - [[#Evaluating Retrieval and RAG|Evaluating Retrieval and RAG]]
    - [[#Vector Indexes, Briefly|Vector Indexes, Briefly]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Embedding Models and Leaderboards, Dated|Embedding Models and Leaderboards, Dated]]
    - [[#Late Interaction and Documents as Images|Late Interaction and Documents as Images]]
    - [[#Reasoning-Intensive Retrieval|Reasoning-Intensive Retrieval]]
    - [[#Agentic Search and Deep Research|Agentic Search and Deep Research]]
    - [[#RAG Versus Long Context|RAG Versus Long Context]]
    - [[#Code Retrieval in Coding Agents|Code Retrieval in Coding Agents]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Retrieval-augmented generation (RAG) fetches relevant text from an outside store and puts it in the model's context before it answers. It matters because a model's weights are frozen at a cutoff, hold none of your private data, and cannot cite; a retriever fixes all three for the price of a search.*

- **What it is:** two stages. A **retriever** scores a corpus against the query and returns the top few passages; a **generator** (the LLM) reads them and answers. The retriever can be lexical (BM25), a dense embedding model, a late-interaction model, or a mix; a **reranker** often re-scores the shortlist.
- **The core trade:** cheap scorers that see query and document separately (BM25, bi-encoders) can search billions of items but miss nuance; expensive scorers that read query and document together (cross-encoders, LLM rerankers) are accurate but can only look at a shortlist. Every production pipeline is a cascade from cheap to expensive.
- **Lineage:** BM25 (1990s), REALM and DPR (early 2020), the RAG paper and Fusion-in-Decoder (mid 2020), ColBERT late interaction (2020), RETRO at 2 trillion tokens (Dec 2021), MTEB and BEIR as scoreboards, contextual retrieval and GraphRAG (2024), then search moved *inside* reasoning models: deep research agents (Dec 2024 to Feb 2025) and RL-trained searchers like Search-R1 (Mar 2025).
- **Where it is now (Dec 2026):** the retriever is increasingly a *tool* the model calls many times, not a fixed step before it. OpenAI's own table puts GPT-6 Astra at 91.5% on BrowseComp versus 51.5% for the original Deep Research in Apr 2025 (vendor-reported). Open embedding models lead the retrieval boards: Qwen3-Embedding-8B was #1 on the RTEB retrieval leaderboard as of Nov 23, 2026 per a third-party reading. Retriever quality still matters inside agents: swapping BM25 for a strong embedder lifted GPT-5 from 55.9% to 70.1% on BrowseComp-Plus.
- **Not dead:** 1M-token windows did not replace retrieval. Long context wins on small, self-contained corpora; retrieval or agentic search wins on large, changing or private ones, and on cost. See [[Long Context]] and [[Context Engineering and Agent Memory]].

## ***The Problem***
---
*A language model only knows what was in its training data, as of its cutoff, compressed lossily into weights. Most useful questions need facts that are newer, private, too specific to memorize, or that must be cited.*

| Gap | Why weights alone fail | What retrieval adds |
|---|---|---|
| **Freshness** | Knowledge stops at the training cutoff; retraining is slow and expensive | Update the index, not the model |
| **Private data** | Company docs, code, email and tickets were never in pretraining | Search over data the model has never seen, with per-user access control at query time |
| **Long-tail facts** | Rare facts are memorized poorly and recalled with confident errors | The exact passage is put in front of the model |
| **Attribution** | Weights cannot say where a fact came from | Answers can cite the passage they used |
| **Cost** | Putting a whole corpus into every prompt is expensive and degrades quality ([[Long Context]], [Chroma, Jul 2025](https://www.trychroma.com/research/context-rot)) | Only a few thousand relevant tokens per call |

The hard part is the retriever. If the right passage is not in the top $k$, the generator cannot use it, and it will often answer anyway. Most RAG failures are retrieval failures: a query worded differently from the document, a fact split across chunk boundaries, a question that needs reasoning to know what to look for, or a "global" question ("what are the main themes?") that no single passage answers.

## ***Foundations***
---
*Four ideas carry the field: lexical matching with BM25, dense embeddings compared by dot product, the accuracy-versus-cost spectrum from bi-encoders through late interaction to cross-encoders, and the split between finding evidence and reading it.*

### Sparse Retrieval and BM25

A **sparse** retriever represents text as a vector over the vocabulary, mostly zeros, and scores documents by the words they share with the query. **BM25**, from the Okapi system of the 1990s, is the standard ([Robertson and Zaragoza, 2009](https://doi.org/10.1561/1500000019)):

$$
\text{BM25}(q, d) = \sum_{t \in q} \text{IDF}(t) \cdot \frac{f(t,d)\,(k_1 + 1)}{f(t,d) + k_1\left(1 - b + b\,\frac{|d|}{\text{avgdl}}\right)}
$$

*In plain English: each query word contributes more if it is rare in the corpus (IDF) and if it appears often in this document ($f(t,d)$), but the term-frequency bonus saturates (controlled by $k_1$, typically about 1.2) and long documents are penalized for having more words to match by chance (controlled by $b$, typically 0.75; both are Lucene's defaults, [Lucene docs](https://lucene.apache.org/core/10_4_0/core/org/apache/lucene/search/similarities/BM25Similarity.html)).*

BM25 needs no training, runs on an inverted index (word to list of documents), handles exact identifiers, product codes and names that embeddings blur, and is still the baseline every paper reports. Its weakness is vocabulary mismatch: "car" does not match "automobile". BEIR found it "a robust baseline" zero-shot across 18 datasets, often beating neural retrievers trained on other data ([Thakur et al., Apr 2021](https://arxiv.org/abs/2104.08663)).

### Dense Bi-Encoders

A **dense** retriever maps query and document separately into the same $d$-dimensional space with a neural encoder (a **bi-encoder** or two-tower model) and scores them by dot product or cosine similarity. Because documents are encoded once, offline, a corpus of millions becomes a matrix and search becomes nearest-neighbor lookup.

**DPR** (Karpukhin et al., Apr 2020) made this work for open-domain QA: two BERT-base encoders trained on question-passage pairs, using the other passages in the batch plus one BM25 hard negative as negatives, beat Lucene BM25 by 9 to 19 points absolute in top-20 passage retrieval accuracy ([arXiv](https://arxiv.org/abs/2004.04906)). Modern embedding models are the same shape with an LLM backbone, contrastive pretraining on billions of weakly paired texts, instructions prepended to queries ("Represent this question for retrieving supporting documents"), and often **Matryoshka** training so the first 256 or 768 dimensions of a 3072-dimensional vector are usable on their own. Matryoshka representation learning reported up to 14 times smaller embeddings at the same accuracy on ImageNet-1K ([Kusupati et al., May 2022](https://arxiv.org/abs/2205.13147)). How tokens become vectors in the first place is in [[Tokenization and Embeddings]]; the contrastive objective is shared with [[Vision Encoders and Contrastive Pretraining]].

### Cross-Encoders and Late Interaction

| Architecture | How it scores | Cost per query over $N$ documents | Typical role |
|---|---|---|---|
| **Bi-encoder** | Encode query and document separately; one vector each; dot product | One query encoding plus an ANN lookup | First-stage retrieval over millions to billions |
| **Late interaction** (ColBERT) | One vector *per token* for each side; each query token finds its best-matching document token (MaxSim); sum | One query encoding plus token-level lookups and MaxSim on candidates | First stage or reranking; better on out-of-domain data |
| **Cross-encoder** | Feed query and document together through one Transformer; output a relevance score | One full forward pass per (query, document) pair | Rerank the top 50 to 200 |
| **LLM reranker** | Prompt an LLM to score or order passages, pointwise or as a whole list | Many LLM tokens per query | Rerank a short list where accuracy matters most |

**ColBERT** (Khattab and Zaharia, Apr 2020) kept per-token vectors and deferred the interaction to a cheap final step, running about two orders of magnitude faster than BERT cross-encoder rerankers with about four orders of magnitude fewer FLOPs per query, at competitive quality ([arXiv](https://arxiv.org/abs/2004.12832)). The cost is storage: one vector per token instead of per passage. **ColBERTv2** cut the footprint 6 to 10 times with residual compression and denoised supervision ([Santhanam et al., Dec 2021](https://arxiv.org/abs/2112.01488)), and the **PLAID** engine cut search latency up to 7 times on GPU and 45 times on CPU ([Santhanam et al., May 2022](https://arxiv.org/abs/2205.09707)). BEIR found rerankers and late-interaction models had the best zero-shot quality on average, "at high computational cost" ([Thakur et al.](https://arxiv.org/abs/2104.08663)).

### Retrieve, Then Read

Early neural QA pipelines kept retrieval and reading separate. Three 2020 papers made the retriever part of the model:

- **REALM** (Guu et al., Feb 2020) trained a retriever during language-model pretraining, using masked-word prediction as the only signal and backpropagating through retrieval over millions of documents; it beat prior open-domain QA methods by 4 to 16 points absolute ([arXiv](https://arxiv.org/abs/2002.08909)).
- **RAG** (Lewis et al., May 2020) named the field: a pretrained seq2seq generator (*parametric* memory) plus a dense vector index of Wikipedia searched by a neural retriever (*non-parametric* memory). *RAG-Sequence* conditions the whole answer on the same retrieved passages; *RAG-Token* can draw on different passages for each token. It set the state of the art on three open-domain QA tasks and produced more specific and factual text than the generator alone ([arXiv](https://arxiv.org/abs/2005.11401)).
- **Fusion-in-Decoder** (Izacard and Grave, Jul 2020) encoded each retrieved passage separately with the question and let the decoder attend over all of them; accuracy kept rising as more passages were added, evidence that generators are good at combining evidence ([arXiv](https://arxiv.org/abs/2007.01282)).

Today's "RAG" usually means a looser version: retrieve with any search system, paste the results into an instruction-tuned LLM's prompt, generate. No joint training, and the LLM is a black box. That looseness is why the same pattern absorbed web search, tool calls and agent memory.

## ***How We Got Here***
---
*Lexical search came first and never went away. Neural retrievers arrived with BERT, retrieval was folded into language models in 2020, embedding models then became general-purpose products, and since 2025 the model itself decides when and what to search.*

```mermaid
timeline
  title Retrieval-augmented generation
  section Lexical era
    1994 to 2009 : Okapi BM25 becomes the standard ranking function
                 : Reciprocal rank fusion, 2009
  section Neural retrievers
    2020 : REALM, retrieval inside pretraining
         : DPR beats BM25 for open-domain QA
         : ColBERT late interaction
         : RAG paper names the pattern
         : Fusion-in-Decoder
    2021 : BEIR zero-shot benchmark
         : RETRO retrieves from 2 trillion tokens
  section Embeddings as products
    2022 : MTEB, Matryoshka embeddings, PLAID engine
    2023 : LLM rerankers, RAGAS evaluation
    2024 : GraphRAG, ColPali, BRIGHT
         : Late chunking and contextual retrieval
         : Gemini Deep Research
  section Search inside reasoning
    2025 : OpenAI deep research, BrowseComp, Search-R1
         : Qwen3-Embedding, MMTEB, RTEB
         : Multi-agent research systems
    2026 : Gemini Embedding 2, multimodal and Matryoshka
         : Deep Research Max, BrowseComp near saturation
         : Late interaction in Sentence Transformers
```

| When | Step | Why it mattered |
|---|---|---|
| 1990s | **Okapi BM25** ([Robertson and Zaragoza](https://doi.org/10.1561/1500000019)) | A tuned, training-free lexical score that is still the default baseline and half of most hybrid systems. |
| 2009 | **Reciprocal rank fusion** ([Cormack et al., SIGIR 2009](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)) | A trivial way to merge rankings from different systems that beat every individual system; now the default hybrid-search fuser. |
| Feb 2020 | **REALM** ([Guu et al.](https://arxiv.org/abs/2002.08909)) | Showed a retriever could be learned end to end from a language-modeling signal. |
| Apr 2020 | **DPR** ([Karpukhin et al.](https://arxiv.org/abs/2004.04906)); **ColBERT** ([Khattab and Zaharia](https://arxiv.org/abs/2004.12832)) | Dense vectors finally beat BM25 in-domain; late interaction showed a middle ground between bi-encoders and cross-encoders. |
| May to Jul 2020 | **RAG** ([Lewis et al.](https://arxiv.org/abs/2005.11401)); **Fusion-in-Decoder** ([Izacard and Grave](https://arxiv.org/abs/2007.01282)) | Generation conditioned on retrieved passages beat bigger closed-book models on knowledge-heavy tasks. |
| Apr 2021 | **BEIR** ([Thakur et al.](https://arxiv.org/abs/2104.08663)) | Exposed that dense retrievers trained on one dataset often lost to BM25 on others; pushed the field toward general-purpose embedders. |
| Dec 2021 | **RETRO** ([Borgeaud et al.](https://arxiv.org/abs/2112.04426)) | Retrieval from a 2-trillion-token database let a model match GPT-3 and Jurassic-1 on the Pile with about 25 times fewer parameters: a scaling argument for retrieval. |
| 2022 | **MTEB** ([Muennighoff et al.](https://arxiv.org/abs/2210.07316)), **Matryoshka** ([Kusupati et al.](https://arxiv.org/abs/2205.13147)), **PLAID** ([Santhanam et al.](https://arxiv.org/abs/2205.09707)) | One leaderboard for embeddings across task types; vectors that can be truncated to save memory; late interaction made fast. |
| 2023 | **LLM rerankers** ([Sun et al.](https://arxiv.org/abs/2304.09542)); **RAGAS** ([Es et al.](https://arxiv.org/abs/2309.15217)) | Instructed LLMs ranked passages as well as supervised rerankers; RAG pipelines got reference-free evaluation. |
| 2024 | **GraphRAG** ([Edge et al.](https://arxiv.org/abs/2404.16130)), **ColPali** ([Faysse et al.](https://arxiv.org/abs/2407.01449)), **BRIGHT** ([Su et al.](https://arxiv.org/abs/2407.12883)), **late chunking** ([Günther et al.](https://arxiv.org/abs/2409.04701)), **contextual retrieval** ([Anthropic](https://www.anthropic.com/news/contextual-retrieval)) | Answers to the known failure modes: global questions, documents as images, queries that need reasoning, and chunks that lose their context. |
| Dec 2024 to Feb 2025 | **Gemini Deep Research** ([Google](https://blog.google/products/gemini/google-gemini-deep-research/)); **OpenAI deep research** ([OpenAI](https://openai.com/index/introducing-deep-research/)) | Search became a long loop run by the model: plan, search, read, refine, report. OpenAI's was trained end to end with RL on browsing tasks. |
| Mar to Apr 2025 | **Search-R1** ([Jin et al.](https://arxiv.org/abs/2503.09516)); **BrowseComp** ([OpenAI](https://openai.com/index/browsecomp/)) | Open recipe for teaching a model *when* to search with RL; a benchmark hard enough that GPT-4o with browsing scored 1.9%. |
| Jun to Oct 2025 | **Qwen3-Embedding** ([Zhang et al.](https://arxiv.org/abs/2506.05176)); **multi-agent research** ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)); **RTEB** ([Hugging Face](https://huggingface.co/blog/rteb)) | Open LLM-based embedders reached the top of the boards; parallel sub-agents became the deep-research architecture; private test sets were added to fight leaderboard overfitting. |
| 2026 | **Gemini Embedding 2** ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2/)); **Deep Research Max** ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/)); **Sentence Transformers late interaction** ([Hugging Face](https://huggingface.co/blog/multi-vector-encoder)) | One embedding space for text, images, video, audio and PDFs; research agents as API products; multi-vector retrieval in the mainstream library. |

The pattern behind each step: whenever a retriever got good at one benchmark, someone showed it failed on a different kind of query (out-of-domain in BEIR, reasoning-heavy in BRIGHT, multi-hop browsing in BrowseComp), and the fix moved more intelligence into the retrieval loop.

## ***How It Works***
---
*A production RAG system has an offline indexing pipeline and an online query pipeline. Most of the quality comes from chunking, hybrid retrieval and reranking; most of the cost from embedding and storing the corpus.*

### The Two Pipelines

```mermaid
flowchart LR
    subgraph IDX[Offline indexing]
        D[Documents] --> P[Parse and clean]
        P --> C[Chunk]
        C --> X[Add context to each chunk]
        X --> E[Embed]
        X --> B[BM25 inverted index]
        E --> V[Vector index]
    end
    subgraph QRY[Online query]
        Q[User query] --> R[Rewrite or expand]
        R --> S1[Dense search]
        R --> S2[BM25 search]
        S1 --> F[Fuse with RRF]
        S2 --> F
        F --> RR[Rerank top 100]
        RR --> G[LLM answers with citations]
    end
    V --> S1
    B --> S2
```

Each stage has a recall budget. If dense and BM25 search each return 100 candidates, fusion keeps perhaps 150 distinct ones, the reranker picks the best 5 to 20, and only those reach the generator. Recall lost at any earlier stage cannot be recovered later, which is why first-stage retrieval is tuned for recall and later stages for precision.

### Scoring, From Dot Products to MaxSim

A bi-encoder scores a query vector $\mathbf{q}$ against a document vector $\mathbf{d}$ by cosine similarity; late interaction scores per-token vectors $\{\mathbf{q}_i\}$ and $\{\mathbf{d}_j\}$ with MaxSim:

$$
\cos(\mathbf{q}, \mathbf{d}) = \frac{\mathbf{q} \cdot \mathbf{d}}{\|\mathbf{q}\|\,\|\mathbf{d}\|}, \qquad
s_{\text{ColBERT}}(q, d) = \sum_{i=1}^{|q|} \max_{j=1}^{|d|} \; \mathbf{q}_i \cdot \mathbf{d}_j
$$

*In plain English: cosine measures the angle between two arrows, ignoring their length; if every vector is normalized to length 1 it is just the dot product, which is why vector databases mostly compute dot products. MaxSim lets each query token look through the whole document for its single best match and adds up those best matches, so a document scores well only if it covers every part of the query.*

**Worked example (illustrative numbers).** Normalized 3-dimensional vectors: query $\mathbf{q} = (0.6, 0.8, 0)$, document A $(0.8, 0.6, 0)$, document B $(0, 0.6, 0.8)$. Cosine: A $= 0.48 + 0.48 = 0.96$; B $= 0 + 0.48 + 0 = 0.48$. A ranks first.

Now MaxSim with a two-token query against a three-token document, using these token-to-token dot products:

| | doc token 1 | doc token 2 | doc token 3 | max |
|---|---|---|---|---|
| query token 1 | **0.9** | 0.2 | 0.1 | 0.9 |
| query token 2 | 0.3 | 0.4 | **0.8** | 0.8 |

Score $= 0.9 + 0.8 = 1.7$. A document that matched query token 1 strongly (0.95) but nothing for token 2 (best 0.1) would score 1.05 and lose, even though a single pooled vector might have looked similar. That per-term accountability is why late interaction generalizes better out of domain, and why it costs one stored vector per token.

### Chunking

Documents are split into chunks because embedders have input limits, because one vector cannot summarize a 50-page document, and because the generator should see only the relevant part.

| Strategy | How | Strength | Weakness |
|---|---|---|---|
| **Fixed size** | Every $n$ tokens (often 256 to 1,024) with some overlap | Simple, predictable | Cuts sentences, tables and arguments in half |
| **Structural / recursive** | Split on headings, then paragraphs, then sentences, until under the limit | Respects the author's structure | Depends on clean parsing (PDFs are hard) |
| **Semantic** | Embed sentences; start a new chunk where adjacent sentences' similarity drops | Topic-coherent chunks | Extra embedding cost; boundaries are noisy |
| **Late chunking** | Run a long-context embedder over the whole document, *then* split the token vectors into chunks and pool each | Each chunk's vector carries document context; no extra training ([Günther et al., Sep 2024](https://arxiv.org/abs/2409.04701)) | Needs a long-context embedding model; documents beyond its window still need splitting |
| **Contextual retrieval** | An LLM writes 50 to 100 tokens explaining where each chunk sits in its document; prepend before embedding *and* BM25 indexing | Large recall gains (below) | One LLM call per chunk at index time |

The problem chunking creates is lost context: a chunk saying "revenue grew 3% over the prior quarter" no longer says which company or quarter. Anthropic's **contextual retrieval** (Sep 19, 2024) measured it with 1 minus recall@20 (the share of relevant chunks missing from the top 20). Starting from a 5.7% failure rate, contextual embeddings cut failures 35% (to 3.7%), adding contextual BM25 cut them 49% (2.9%), and adding a reranker 67% (1.9%). With prompt caching, generating the context cost about $1.02 per million document tokens, paid once ([Anthropic](https://www.anthropic.com/news/contextual-retrieval), vendor-reported). The same post's advice still holds: if the knowledge base is under about 200,000 tokens, skip retrieval and put it all in the prompt.

### Hybrid Search and Reciprocal Rank Fusion

BM25 and dense retrieval fail differently: BM25 misses paraphrases, embeddings miss exact identifiers and rare terms. Running both and merging the lists ("hybrid search") is standard. Raw scores are not comparable (BM25 is unbounded, cosine sits in $[-1, 1]$), so systems fuse *ranks* instead. **Reciprocal rank fusion** ([Cormack, Clarke and Büttcher, SIGIR 2009](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)):

$$
\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + r(d)}, \qquad k = 60
$$

*In plain English: for each ranked list $r$ that contains document $d$, add one over (60 plus its rank). Being near the top of any list helps, being on several lists helps more, and the constant 60 stops a single list's first place from dominating. The authors set $k = 60$ in a pilot study and found the exact value "not critical"; RRF beat every individual system it fused.*

**Worked example (illustrative ranks).** BM25 returns A at rank 1, B at 2, C at 4. Dense search returns C at 1, D at 2, A at 3.

| Doc | BM25 term | Dense term | RRF score | Final rank |
|---|---|---|---|---|
| A | $1/61 = 0.01639$ | $1/63 = 0.01587$ | 0.03227 | 1 |
| C | $1/64 = 0.01563$ | $1/61 = 0.01639$ | 0.03202 | 2 |
| B | $1/62 = 0.01613$ | absent | 0.01613 | 3 (tie) |
| D | absent | $1/62 = 0.01613$ | 0.01613 | 3 (tie) |

A and C, found by both systems, beat B and D, each found by one, even though B and D sat near the top of their lists. Weighted variants multiply each term by a per-system weight. The same fusion works for any number of retrievers, query rewrites included.

### Reranking

First-stage retrieval is tuned for recall; a reranker re-scores the top 50 to 200 candidates for precision. Two families:

- **Cross-encoders** read query and passage together and output a relevance score. Small ones (MiniLM, MonoT5) are fast; LLM-backbone ones such as Qwen3-Reranker (0.6B, 4B, 8B), which reads query and document in one prompt and scores the probability of answering "yes", are stronger and slower ([Zhang et al., Jun 2025](https://arxiv.org/abs/2506.05176)).
- **LLM rerankers** prompt a general model to judge or *order* passages. RankGPT (Apr 2023) showed instructed GPT-4 matched or beat supervised rerankers, and distilled that ranking into a 440M model that beat a 3B supervised one on BEIR ([Sun et al.](https://arxiv.org/abs/2304.09542)).

The trade is latency. A study of 22 reranking methods (Aug 2025) found LLM listwise rerankers best on familiar benchmarks (RankGPT with GPT-4 at 75.59 nDCG@10 on TREC DL19), but on queries written after the models' training data, all categories dropped 5 to 15% and lightweight models closed much of the gap; the fastest lightweight model took about 11.7 seconds for a test run that took over 53 minutes with a 1B LLM listwise reranker ([Abdallah et al.](https://arxiv.org/abs/2508.16757)). In practice: a small cross-encoder for interactive search, an LLM reranker where a few seconds per query is acceptable.

### GraphRAG

Standard RAG answers "local" questions whose answer sits in a few passages. It fails on "global" questions about a whole corpus ("what are the main themes?"), because no chunk contains the answer. **GraphRAG** (Microsoft Research, Apr 2024) has an LLM extract an entity and relationship graph from the corpus, cluster it into communities, and pre-write a summary of each community. At query time each community summary produces a partial answer, and those are combined map-reduce style. On corpora around 1 million tokens it gave substantially more comprehensive and diverse answers than conventional RAG ([Edge et al.](https://arxiv.org/abs/2404.16130)).

The cost is an LLM pass over the whole corpus at index time, and a graph that must be rebuilt as data changes. A Jun 2026 comparison of plain, graph, modular and agentic RAG on semi-structured knowledge bases found that widening retrieval did not proportionally improve generation, and that retrieval metrics may overstate the benefit of advanced variants; its context-management method cut GraphRAG and agentic token use 19 to 53% ([Chen et al.](https://arxiv.org/abs/2606.25656)). GraphRAG is a tool for corpus-wide summarization, not a default.

### Search as a Tool Inside Reasoning

Classic RAG retrieves once, before generation, using the user's words as the query. Multi-hop questions break this: you cannot write the second query until you have read the first result. Since 2025 the default for hard questions is to give a reasoning model a search tool and let it loop.

```mermaid
sequenceDiagram
    participant U as User
    participant M as Reasoning model
    participant S as Search tool
    participant R as Reader or fetch tool
    U->>M: Question
    loop until enough evidence or budget spent
        M->>M: Think, decide what is missing
        M->>S: search query
        S-->>M: ranked snippets and URLs
        M->>R: open the most promising results
        R-->>M: page text
    end
    M-->>U: Answer with citations
```

- **Training it.** Search-R1 (Mar 2025) used RL with only an outcome reward to teach a model to interleave reasoning with multiple search calls, masking retrieved tokens out of the loss so the model is not trained to reproduce them; it beat RAG baselines by 41% (Qwen2.5-7B) and 20% (Qwen2.5-3B) across seven QA datasets ([Jin et al.](https://arxiv.org/abs/2503.09516)). OpenAI's deep research (Feb 2, 2025) was an o3 variant trained with "end-to-end reinforcement learning" on hard browsing tasks, taking 5 to 30 minutes per task ([OpenAI](https://openai.com/index/introducing-deep-research/)). The RL recipes are in [[RL for Reasoning]] and [[Reasoning Models]].
- **Parallelizing it.** Anthropic's Research feature uses an orchestrator that plans and spawns parallel sub-agents, each searching with a clean context, plus a separate citation agent. A Claude Opus 4 lead with Sonnet 4 sub-agents beat a single Opus 4 agent by 90.2% on an internal research eval; token usage alone explained about 80% of performance variance on BrowseComp; multi-agent runs use about 15 times the tokens of a chat ([Anthropic, Jun 2025](https://www.anthropic.com/engineering/multi-agent-research-system)).
- **The tool interface** (how search, fetch and MCP servers are exposed) is covered in [[Tool Use and MCP]]; managing what the loop keeps in context is [[Context Engineering and Agent Memory]].

The retriever does not stop mattering. On **BrowseComp-Plus**, which freezes a document corpus so the retriever can be swapped, GPT-5 scored 55.9% with BM25 and 70.1% with Qwen3-Embedding-8B, using fewer search calls; Search-R1 with BM25 scored 3.86% ([Chen et al., Aug 2025](https://arxiv.org/abs/2508.06600)). A better retriever makes an agent both more accurate and cheaper.

### Evaluating Retrieval and RAG

| Layer | What is measured | Common metrics and benchmarks |
|---|---|---|
| **Retriever** | Are the relevant passages in the top $k$, high up? | Recall@$k$, nDCG@10, MRR; BEIR (18 datasets, zero-shot), MTEB and MMTEB (many task types), RTEB (retrieval only, with private sets), BRIGHT (reasoning-heavy) |
| **Generator given context** | Does the answer stick to the passages? Does it answer the question? | Faithfulness, answer relevance, context relevance; RAGAS computes these reference-free with an LLM judge ([Es et al., Sep 2023](https://arxiv.org/abs/2309.15217)) |
| **End to end / agentic** | Does the system find and answer hard questions? | BrowseComp, BrowseComp-Plus, Humanity's Last Exam with tools; time and tokens per task |

**nDCG@10** (normalized discounted cumulative gain at 10) rewards relevant results more the higher they appear, discounting by the log of the rank, and divides by the best possible ordering so 1.0 is perfect. LLM-judged metrics inherit the judge's biases; see [[LLM Evaluation and Benchmarks]].

### Vector Indexes, Briefly

Exact nearest-neighbor search over $n$ vectors of dimension $d$ costs $O(nd)$ per query. **Approximate** nearest-neighbor (ANN) indexes trade a little recall for orders of magnitude less work: graph indexes (HNSW on CPU, CAGRA on GPU), inverted-file indexes with product quantization (IVF-PQ), and disk-resident graphs for billion-scale data. Compressing vectors (scalar, binary, product or RaBitQ quantization; Matryoshka truncation) cuts memory several-fold. Real queries add **filters** (this tenant, this date range) and **updates**, which break the assumptions that make graph indexes fast. All of this is covered in depth in [[Approximate Nearest Neighbor Search on GPUs]], [[Filtered and Streaming Vector Search on GPUs]] and [[Vector Quantization Kernels for Search]]. For RAG design the practical points are: measure recall of the ANN index against exact search, because a "relevance" problem is sometimes an index problem; and push access-control filters into the index rather than filtering afterwards.

## ***Where It Is Now***
---
*As of Dec 2026, open LLM-based embedders lead the retrieval boards, embeddings are going multimodal, late interaction is in mainstream libraries, and on hard questions the model runs search itself. Retrieval quality still sets the ceiling, and leaderboards are less trusted than before.*

### Embedding Models and Leaderboards, Dated

**The boards.** MTEB (2022) combined many task types into one embedding leaderboard; MMTEB (Feb 2025) extended it to 500+ tasks in 250+ languages and found the best *public* model overall was a 560M-parameter one, multilingual-e5-large-instruct, despite billion-parameter LLM embedders leading some subsets ([Enevoldsen et al.](https://arxiv.org/abs/2502.13595)). Because scores are self-submitted and training sets overlap test sets, Hugging Face and the MTEB maintainers launched **RTEB** (Oct 1, 2025), a retrieval-only board mixing open and private datasets that maintainers run themselves, so a big drop from open to private sets flags overfitting ([Hugging Face](https://huggingface.co/blog/rteb)).

**Standings, as read from the live boards on Nov 23, 2026** (third-party reading; [Maximem](https://www.maximem.ai/blog/best-embedding-models-2026)):

| Board | Leader | Notable others |
|---|---|---|
| **RTEB** (30 retrieval tasks, 13 private; nDCG@10) | Qwen3-Embedding-8B, 0.6937, all 30 tasks; up from 15th on Oct 27 | voyage-4-large #2 (16 of 30 tasks, public only), Nemotron-3-Embed-8B #3, Cohere Embed 5 Pro #7, gemini-embedding-001 #18 |
| **MTEB Multilingual v2** (131 tasks) | harrier-oss-v1-27b, 0.7427 | Qwen3-Embedding-8B #4 at 0.7058 |
| **MTEB English v2** (41 tasks) | An unnamed closed 8B model released May 2026 | Qwen3-Embedding-8B #5 at 0.7522 |

Read these carefully: RTEB ranks entries with incomplete task coverage, and a model scored only on public sets can rank above one scored on all 30. An April 2026 compilation warns that scores across MTEB versions are only approximately comparable and that all are provider-submitted ([Awesome Agents, Apr 2026](https://awesomeagents.ai/leaderboards/embedding-model-leaderboard-mteb-april-2026/)).

**Model families in use (Dec 2026):**
- **Qwen3-Embedding** (Jun 2025): 0.6B, 4B and 8B embedders and matching rerankers on Qwen3 backbones, trained in stages (large-scale unsupervised pretraining, then supervised fine-tuning on high-quality data, then model merging), with Qwen3 models synthesizing much of the training data; the embedders support Matryoshka (custom-dimension) output; open weights under Apache 2.0 ([Zhang et al.](https://arxiv.org/abs/2506.05176)).
- **Gemini Embedding 2** (preview Mar 10, 2026; paper May 2026): Google's first natively multimodal embedder; text (8,192 tokens), up to six images, 120 seconds of video, audio without transcription and PDFs up to six pages in one space, with Matryoshka output from a 3,072-dimension default down to 1,536 or 768 ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2/)). Google reports 69.9 on MTEB Multilingual and 84.0 on MTEB Code ([Shanbhogue et al.](https://arxiv.org/abs/2605.27295), self-reported).
- **Commercial APIs:** Voyage 4, Cohere Embed 5, OpenAI text-embedding-3, NVIDIA Nemotron embedders; see the RTEB table for their ranks.

The direction: LLM backbones (4B to 27B), instruction-conditioned queries, Matryoshka truncation as standard, and one space for all modalities, which links RAG to [[Multimodal Models]] and [[Video Understanding and Visual Token Compression]].

### Late Interaction and Documents as Images

**ColPali** (Jun 2024, ICLR 2025) embeds *images of document pages* with a vision-language model into ColBERT-style multi-vectors, skipping OCR and layout parsing; it introduced the ViDoRe benchmark and "largely outperforms" text-extraction pipelines on visually rich documents ([Faysse et al.](https://arxiv.org/abs/2407.01449)). For slides, scanned forms, charts and tables this removes the most failure-prone stage of the indexing pipeline.

On Aug 18, 2026 Sentence Transformers v6.0 added a `MultiVectorEncoder` type that loads ColBERT, PyLate and ColPali-family checkpoints and scores with MaxSim, including audio and video retrieval via colqwen-omni ([Hugging Face](https://huggingface.co/blog/multi-vector-encoder)). The post's storage numbers show the cost plainly: for 4,874 Natural Questions passages, a 768-dimension dense model needed 15.0 MB in float32, while the 128-dimension multi-vector LateOn model needed 311.5 MB (608,414 token vectors), about 92 MB as a compressed index, and 78.8 MB with 4x token pooling. Late interaction is now easy to adopt; storing it is still the hard part.

### Reasoning-Intensive Retrieval

**BRIGHT** (Jul 2024, ICLR 2025) collected queries from StackExchange, coding and math where the relevant document shares few words with the question and finding it needs reasoning (for example, a theorem that solves a problem). The leading MTEB model, SFR-Embedding-Mistral, scored 59.0 nDCG@10 on MTEB's retrieval subset but 18.3 on BRIGHT, and having an LLM (GPT-4, Llama-3-70B and others) write out reasoning about the query before searching improved retrieval by up to 12.2 points ([Su et al.](https://arxiv.org/abs/2407.12883)). Reproducible baselines published for SIGIR 2026 give the current picture in nDCG@10: BM25 13.7, the best conventional dense model (BGE-large-en-v1.5) 13.8, reasoning-trained retrievers Diver-Retriever-4B 29.1 and Reason-Embed-4B 36.9, and RRF fusion of Reason-Embed-4B with query-side BM25 35.9 ([Sharifymoghaddam et al., Jun 2026](https://arxiv.org/abs/2509.02558)). The authors note top scores "remain relatively low". Training embedders on reasoning-heavy data roughly doubled scores, but this is far from solved.

### Agentic Search and Deep Research

**BrowseComp, dated figures as published:**

| Date | System | BrowseComp | Source |
|---|---|---|---|
| Apr 2025 | GPT-4o with browsing | 1.9% | [OpenAI](https://openai.com/index/browsecomp/) |
| Apr 2025 | o1 (no browsing) | 9.9% | [OpenAI](https://openai.com/index/browsecomp/) |
| Apr 2025 | OpenAI Deep Research | 51.5% | [OpenAI](https://openai.com/index/browsecomp/) |
| Apr 2025 | Human trainers (verification campaign) | Solved 29.2% of problems | [OpenAI](https://openai.com/index/browsecomp/) |
| Sep 2026 | GPT-6 Astra / Claude Opus 5 / GPT-5.6 Sol / Claude Fable 5 | 91.5% / 90.8% / 90.4% / 87.4% | [OpenAI's table](https://openai.com/index/gpt-6-astra/), vendor-reported |

BrowseComp's 1,266 questions went from barely solvable to near the ceiling in about 17 months; the frontier is moving to fixed-corpus versions (BrowseComp-Plus) that separate the retriever from the agent, and to longer research tasks. Anthropic's Claude Opus 5.5 launch (Sep 22, 2026) reports no BrowseComp number; its research-flavored results are agentic science (Terminal-Bench-Science 58.7% versus 64.6% for GPT-6 Astra) and knowledge work (GDPval-AA, 1846 Elo) ([Anthropic](https://www.anthropic.com/claude-opus-5-5), vendor-reported).

**Products.** Google's Deep Research (Dec 11, 2024, on Gemini 1.5 Pro) drafts an editable plan, searches iteratively and writes a cited report ([Google](https://blog.google/products/gemini/google-gemini-deep-research/)). On Apr 21, 2026 Google released **Deep Research Max**, built on Gemini 3.1 Pro with extended test-time compute for background workflows, alongside a faster Deep Research agent, both in public preview through the Gemini API's Interactions API ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/)). OpenAI and Anthropic ship deep research and multi-agent research inside their chat products. Research is now a product category of its own: an agent that takes minutes to an hour and returns a report.

### RAG Versus Long Context

The "is RAG dead?" debate returns with every longer window. The evidence by date:

- **Dec 2024:** across QA benchmarks, long-context prompting "generally outperforms" RAG, most on Wikipedia-style questions; summarization-based retrieval matched long context, chunk-based retrieval did worse, and RAG kept an edge on dialogue and general queries ([Li et al.](https://arxiv.org/abs/2501.01880)).
- **Jul 2025:** context rot, accuracy falling with input length even on easy tasks and with a single related distractor, across 18 models ([Chroma](https://www.trychroma.com/research/context-rot)); details in [[Long Context]].
- **Sep 2026:** OpenAI reports GPT-6 Astra at 96.3% on 8-needle MRCR v2 between 512K and 1M tokens, versus 73.8% for GPT-5.6 Sol ([OpenAI](https://openai.com/index/gpt-6-astra/), vendor-reported). Frontier models now use a 1M window far better than in 2025.
- **Mar 2026:** coding agents that search a corpus stored as files beat the same model (GPT-5) given a randomly sampled 100K-token context by a wide margin on BrowseComp-Plus (about 750M tokens; 88.5 versus 20.0) and were about equal on LongBench v2 ([Cao et al.](https://arxiv.org/abs/2603.20432), as summarized in [[Long Context]]).

**A working rule (Dec 2026):** if the corpus fits comfortably in the window (Anthropic's 2024 rule of thumb was about 200,000 tokens) and is reused across many queries, put it in context and rely on prompt caching ([[KV Cache]], [[LLM Serving]]). If it is larger, changes often, has per-user permissions, or the cost per query matters, retrieve; for multi-hop questions, let the model search iteratively. The two compose: retrieval decides what enters a long window, and long context lets the model read whole documents rather than fragments.

### Code Retrieval in Coding Agents

[[Coding Agents]] are where "retrieval" changed most visibly. Claude Code and similar agents explore repositories with grep, glob and file reads rather than a pre-built vector index ([Anthropic, Sep 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)), because code has exact identifiers, changes on every edit, and can be navigated by following imports. Embeddings came back as an *extra tool*, not a replacement:

- **Cursor** (Nov 6, 2025) reported semantic search on top of grep raised answer accuracy 12.5% on average (6.5 to 23.5% by model) on its internal Context Bench, and code retention 2.6% on codebases over 1,000 files. Its embedder was trained on agent traces, with an LLM ranking which content would have helped most at each step ([Cursor](https://cursor.com/blog/semsearch), vendor-reported).
- **A turbopuffer engineer's 50-task benchmark** (AI Engineer Europe 2026) found Claude Code's file precision rose from about 65% to about 87% with windowed reads plus semantic search, though the read limit alone explained part of that; semantic search helped find related code with different names, while grep did better when an early match gave an identifier to follow ([talk page](https://ai.engineer/talks/zKk7sDMGDEQ-benchmarking-semantic-code-retrieval-on-claude), vendor engineer, not peer-reviewed).

The lesson generalizes beyond code: when the agent can search many times, lexical tools plus a good policy go a long way, and dense retrieval adds most on paraphrase-heavy lookups.

## ***Trade-offs & Open Problems***
---
*Each choice trades recall, precision, latency, storage and freshness against each other. The open problems are reasoning-heavy queries, honest evaluation, and keeping the whole loop safe and cheap.*

| Choice | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Sparse vs dense | Exact terms, no training, cheap | Paraphrases, multilingual, semantics | Hybrid with RRF is the default |
| Single vector vs late interaction | Small index, simple ANN | Better out-of-domain, page images | Late interaction now in mainstream libraries; storage still roughly 5 to 20 times dense |
| Small vs LLM reranker | Milliseconds, cheap | Best accuracy on hard lists | Cross-encoder for interactive; LLM for offline or high-stakes |
| Retrieve once vs agentic search | Predictable latency and cost | Multi-hop, self-correcting | Agentic for hard questions; single-shot RAG for FAQ-style lookups |
| RAG vs long context | Scales, cheap per query, fresh, permissioned | Sees the whole document, no retrieval misses | Size, churn and cost decide; often both |
| GraphRAG vs plain RAG | Global, corpus-wide answers | Cheap indexing, easy updates | Niche: summarization over fixed corpora |

**Open problems:**
- **Reasoning-heavy retrieval.** The best BRIGHT score is under 40 nDCG@10 ([Sharifymoghaddam et al.](https://arxiv.org/abs/2509.02558)); query rewriting by a reasoning model and reasoning-trained embedders help but do not close the gap.
- **Evaluation hygiene.** Embedding leaderboards are self-reported and overfit (hence RTEB's private sets); BrowseComp saturated in under two years; rerankers lose 5 to 15% on genuinely new queries ([Abdallah et al.](https://arxiv.org/abs/2508.16757)); retrieval metrics overstate end-to-end gains ([Chen et al.](https://arxiv.org/abs/2606.25656)). See [[LLM Evaluation and Benchmarks]].
- **Faithfulness and citation.** Retrieved text does not guarantee the model uses it correctly; a model can cite a passage that does not support its claim. Reference-free judges (RAGAS-style) are themselves LLMs with biases.
- **Cost of agentic search.** Multi-agent research uses about 15 times the tokens of chat ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)); latency runs to minutes. Better retrievers reduce search calls ([Chen et al., BrowseComp-Plus](https://arxiv.org/abs/2508.06600)), and serving systems now schedule whole agent workflows ([[Agent-Level Scheduling for LLM Workloads]]).
- **Untrusted content.** Every retrieved page or document can carry instructions; RAG is an indirect prompt-injection channel, and poisoned documents can be planted in an index. See [[Prompt Injection and Agent Security]].
- **Freshness and permissions at scale.** Streaming updates and per-user filters are still where vector indexes are weakest ([[Filtered and Streaming Vector Search on GPUs]]).
- **Reusing computation.** Retrieved chunks appear at different positions in different prompts, so their [[KV Cache]] entries cannot simply be reused; position-independent caching is active research ([[Prefix Caching for Hybrid Models]]).

## ***Resources***
---
*Papers for the lineage, benchmark pages for the scoreboard, lab posts for what ships, and library docs for building it.*

**Papers: retrieval models**
- [The Probabilistic Relevance Framework: BM25 and Beyond](https://doi.org/10.1561/1500000019): Robertson and Zaragoza, 2009. The theory and tuning of BM25.
- [Reciprocal Rank Fusion](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf): Cormack, Clarke and Büttcher, SIGIR 2009. The fusion formula and k = 60.
- [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906): Karpukhin et al. (Facebook AI), Apr 2020. Bi-encoders beat BM25.
- [ColBERT](https://arxiv.org/abs/2004.12832): Khattab and Zaharia, Apr 2020. Late interaction and MaxSim.
- [ColBERTv2](https://arxiv.org/abs/2112.01488) and [PLAID](https://arxiv.org/abs/2205.09707): Santhanam et al., Dec 2021 and May 2022. Compressed late interaction and its fast engine.
- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147): Kusupati et al., May 2022. Truncatable embeddings.
- [Is ChatGPT Good at Search? (RankGPT)](https://arxiv.org/abs/2304.09542): Sun et al., Apr 2023. LLMs as rerankers.
- [ColPali](https://arxiv.org/abs/2407.01449): Faysse et al., Jun 2024. Retrieval over page images.
- [Late Chunking](https://arxiv.org/abs/2409.04701): Günther et al. (Jina AI), Sep 2024. Embed first, chunk after.
- [Qwen3 Embedding](https://arxiv.org/abs/2506.05176): Zhang et al. (Qwen), Jun 2025. Open embedders and rerankers.

**Papers: retrieval-augmented models and agents**
- [REALM](https://arxiv.org/abs/2002.08909): Guu et al. (Google), Feb 2020. Retrieval learned during pretraining.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401): Lewis et al. (Facebook AI Research), May 2020. The RAG paper.
- [Fusion-in-Decoder](https://arxiv.org/abs/2007.01282): Izacard and Grave, Jul 2020. Many passages, one decoder.
- [RETRO](https://arxiv.org/abs/2112.04426): Borgeaud et al. (DeepMind), Dec 2021. Retrieval from 2T tokens instead of parameters.
- [GraphRAG](https://arxiv.org/abs/2404.16130): Edge et al. (Microsoft Research), Apr 2024. Graph communities for global questions.
- [Long Context vs. RAG for LLMs](https://arxiv.org/abs/2501.01880): Li et al., Dec 2024. Where each wins.
- [Search-R1](https://arxiv.org/abs/2503.09516): Jin et al., Mar 2025. RL-trained search inside reasoning.
- [Is GraphRAG Needed?](https://arxiv.org/abs/2606.25656): Chen et al., Jun 2026. Plain versus graph versus agentic RAG.

**Benchmarks and evaluation**
- [BEIR](https://arxiv.org/abs/2104.08663): Thakur et al., Apr 2021. Zero-shot retrieval across 18 datasets.
- [MTEB](https://arxiv.org/abs/2210.07316): Muennighoff et al., Oct 2022, and [MMTEB](https://arxiv.org/abs/2502.13595): Enevoldsen et al., Feb 2025. The embedding leaderboards.
- [Introducing RTEB](https://huggingface.co/blog/rteb): Hugging Face and MTEB maintainers, Oct 2025. Retrieval board with private sets.
- [BRIGHT](https://arxiv.org/abs/2407.12883): Su et al., Jul 2024, and [reproducible baselines](https://arxiv.org/abs/2509.02558): Sharifymoghaddam et al., Jun 2026. Reasoning-intensive retrieval.
- [RAGAS](https://arxiv.org/abs/2309.15217): Es et al., Sep 2023. Reference-free RAG metrics.
- [BrowseComp](https://openai.com/index/browsecomp/): OpenAI, Apr 2025, and [BrowseComp-Plus](https://arxiv.org/abs/2508.06600): Chen et al., Aug 2025. Browsing agents, then with a fixed corpus.
- [How Good are LLM-based Rerankers?](https://arxiv.org/abs/2508.16757): Abdallah et al., Aug 2025. Reranker accuracy, latency and generalization.

**Lab posts and docs**
- [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval): Anthropic, Sep 2024. Chunk context, hybrid search and reranking, measured.
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): Anthropic, Jun 2025. Orchestrator and sub-agents for research.
- [Introducing deep research](https://openai.com/index/introducing-deep-research/): OpenAI, Feb 2025. RL-trained research agent.
- [Gemini Deep Research](https://blog.google/products/gemini/google-gemini-deep-research/): Google, Dec 2024, and [Deep Research Max](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/): Google, Apr 2026.
- [Gemini Embedding 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2/): Google, Mar 2026, with the [paper](https://arxiv.org/abs/2605.27295), May 2026. Multimodal Matryoshka embeddings.
- [Multi-Vector Embedding Models with Sentence Transformers](https://huggingface.co/blog/multi-vector-encoder): Hugging Face and LightOn, Aug 2026. Late interaction in practice, with storage numbers.
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/): OpenAI, Sep 2026. BrowseComp and MRCR figures.
- [Improving agent with semantic search](https://cursor.com/blog/semsearch): Cursor, Nov 2025. Embeddings as an extra tool for coding agents (company post).

**Analysis**
- [Context Rot](https://www.trychroma.com/research/context-rot): Chroma Research, Jul 2025. Why long context does not make retrieval obsolete.

## ***Related Notes***
---
*Where the vectors come from, where they are searched, how agents call search, and why long windows did not replace it.*

- [[Context Engineering and Agent Memory]] — Retrieval as external memory; just-in-time retrieval, memory scoring and context rot.
- [[Long Context]] — The other way to give a model information; effective length, lost in the middle, and agentic long-context results.
- [[Tool Use and MCP]] — Search and fetch as tools; tool retrieval over large catalogs uses the same BM25 and embedding methods.
- [[Tokenization and Embeddings]] — How text becomes vectors at all.
- [[Approximate Nearest Neighbor Search on GPUs]] — The index under dense retrieval: brute force, IVF-PQ, CAGRA.
- [[Filtered and Streaming Vector Search on GPUs]] — Tenant filters and live updates, the parts RAG systems need most.
- [[Vector Quantization Kernels for Search]] — Compressing embeddings to fit indexes in memory.
- [[Reasoning Models]] — The models that now run search loops themselves.
- [[RL for Reasoning]] — RL recipes behind Search-R1 and deep research agents.
- [[Coding Agents]] — Repository retrieval with grep, file reads and semantic search.
- [[LLM Evaluation and Benchmarks]] — BrowseComp, leaderboard overfitting and LLM judges.
- [[Multimodal Models]] — Vision-language backbones behind ColPali and multimodal embedders.
- [[Vision Encoders and Contrastive Pretraining]] — The contrastive objective shared with dense retrievers.
- [[KV Cache]] — Prompt caching that makes long, reused contexts cheap, and why retrieved chunks are hard to cache.
- [[LLM Serving]] — Serving cost of long prompts and agent loops.
- [[Prompt Injection and Agent Security]] — Retrieved documents as an attack channel.
- [[Agent-Level Scheduling for LLM Workloads]] — Serving multi-step research agents efficiently.
