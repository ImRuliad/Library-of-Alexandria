---
tags:
  - compilers
  - frontier
  - verification
  - proof-assistants
  - automated-reasoning
  - premise-selection
  - isabelle
  - lean
  - rocq
status: complete
sources:
  - https://jfr.unibo.it/article/download/4593/5730
  - https://www21.in.tum.de/~blanchet/iwil2010-sledgehammer.pdf
  - https://www.cl.cam.ac.uk/~lp15/papers/Automation/filtering-jal.pdf
  - https://www21.in.tum.de/~blanchet/mash.pdf
  - https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/mash2.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol237-itp2022/LIPIcs.ITP.2022.8/LIPIcs.ITP.2022.8.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.38/LIPIcs.ITP.2025.38.html
  - https://arxiv.org/html/2508.20738v1
  - https://isabelle.in.tum.de/doc/sledgehammer.pdf
  - https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/Isabelle2026/doc/NEWS.html
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC6044314/
  - https://coqhammer.github.io
  - https://rocq-prover.org/p/coq-hammer/latest/versions
  - https://arxiv.org/pdf/2606.17981
  - https://arxiv.org/pdf/2303.06686
  - https://proceedings.neurips.cc/paper_files/paper/2022/hash/377c25312668e48f2e531e2f2c422483-Abstract.html
  - https://arxiv.org/html/2303.04488v3
  - https://arxiv.org/pdf/2506.07477v2
  - https://proceedings.iclr.cc/paper_files/paper/2026/file/cf6501108fced72ee5c47e2151c4e153-Paper-Conference.pdf
  - https://reservoir.lean-lang.org/@JOSHCLUNE/Hammer
  - https://reservoir.lean-lang.org/@hanwenzhu/premise-selection
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol309-itp2024/LIPIcs.ITP.2024.10/LIPIcs.ITP.2024.10.pdf
  - https://lean-lang.org/doc/api/Lean/LibrarySuggestions/MePo.html
  - https://lean-lang.org/doc/reference/latest/releases/v4.26.0/
  - https://lean-lang.org/doc/reference/latest/releases/v4.35.0/
  - https://github.com/leanprover/lean4/issues/15392
  - https://leodemoura.github.io/blog/2026/03/14/teaching-ai-proof-automation.html
  - https://www.usenix.org/system/files/osdi26_slides-he.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/230475/1/Campos-2026-IsaAbduct%20A%20Multi-Strategy%20Abduction%20Pipeline%20for%20IsabelleHOL-vor.pdf
  - https://mabdula.github.io/papers/testing-the-verifier.pdf
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Three Parts of a Hammer|The Three Parts of a Hammer]]
    - [[#Accessible Premises, Dependencies and Recall|Accessible Premises, Dependencies and Recall]]
    - [[#Why an Unsound Translation Is Acceptable|Why an Unsound Translation Is Acceptable]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#MePo: Relevance by Shared Symbols|MePo: Relevance by Shared Symbols]]
    - [[#Worked Example: MePo on a List Lemma|Worked Example: MePo on a List Lemma]]
    - [[#MaSh and MeSh: Learning from Old Proofs|MaSh and MeSh: Learning from Old Proofs]]
    - [[#Neural Selectors: Retrieval with Embeddings|Neural Selectors: Retrieval with Embeddings]]
    - [[#Slicing: Many Provers, Many Fact Counts|Slicing: Many Provers, Many Fact Counts]]
    - [[#Reconstruction: From Found Proof to One Line|Reconstruction: From Found Proof to One Line]]
    - [[#Three Hammers Side by Side|Three Hammers Side by Side]]
    - [[#Reading the Success Rates|Reading the Success Rates]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A hammer is a one-click tactic: it searches a library of tens of thousands of proved facts for the few that matter, hands them to external provers, and turns whatever they find into a proof the assistant's own kernel accepts. Choosing the facts is the hard part, and the part that has changed most.*

- **The pipeline.** Premise selection, translation to a prover's logic, proof search, then reconstruction inside the proof assistant. Only the last step is trusted, so the first three can be fast, heuristic and even wrong ([Blanchette et al.](https://jfr.unibo.it/article/download/4593/5730)).
- **Why premises are the bottleneck.** A fully loaded seL4 session in Isabelle holds nearly 59,000 facts and Mathlib offers about 70,000 at a typical point, but most provers peak at a few hundred ([MaSh journal paper](https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/mash2.pdf); [LeanHammer](https://arxiv.org/pdf/2506.07477v2)). Miss one needed lemma and the goal is unprovable; add a thousand useless ones and the prover drowns.
- **Three generations of selector.** Shared symbols (MePo, 2009), learning from past proofs with naive Bayes and nearest neighbours (MaSh, 2013), and transformer embeddings (Magnushammer 2023, LeanPremise 2025). They find different facts, so combinations beat every single one.
- **What they achieve.** ATP-based Sledgehammer proves 72.1% of 5,000 sampled Isabelle goals ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.38/LIPIcs.ITP.2025.38.html)); LeanHammer proves 33.3% of held-out Mathlib theorems ([ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/file/cf6501108fced72ee5c47e2151c4e153-Paper-Conference.pdf)); CoqHammer proved 40.8% of Coq's standard library ([Czajka and Kaliszyk](https://pmc.ncbi.nlm.nih.gov/articles/PMC6044314/)). These measure different things and can't be ranked against each other.
- **As of December 2026**, the external prover is no longer the whole story. Isabelle's default schedule now includes its own proof methods, LeanHammer runs `grind` and lean-smt beside an external prover and selects premises locally, and Lean core ships its own selectors behind `grind +suggestions` and `try?`.

---

## ***The Problem***

---

*Large verified libraries contain the lemma you need, but you have to know it exists, know its name and know how to combine it with others. Automatic provers can do the combining, but only if someone first hands them the right few facts.*

Verifying a compiler pass or a kernel produces thousands of small goals that are obvious to a person and tedious to write down: a list-length identity, a lookup in an updated map, a bound that follows from two others. Two kinds of tool each solve half of this:

| Tool | Strong at | Weak at |
|---|---|---|
| **Proof assistant** (Isabelle, Rocq, Lean) | Rich logic, small trusted kernel, huge libraries ([[Proof Assistant Kernels]]) | The user must name the lemmas and the steps |
| **Automatic theorem prover** (E, Vampire, Zipperposition) or **SMT solver** (cvc5, Z3, veriT) | Combining a given set of facts in seconds | Has no library, speaks a simpler logic, and slows down as facts are added |

The naive bridge is to export the whole library with each goal. It fails because the search space grows with every fact. When Meng and Paulson measured this on 285 problems with roughly 1,300 to 2,500 axiom clauses each, success "seldom exceeded 60 percent" at 50 seconds, and supplying only the axioms known to be needed raised it to "about 80 percent" ([Meng and Paulson](https://www.cl.cam.ac.uk/~lp15/papers/Automation/filtering-jal.pdf)). That second number needs a finished proof to compute. **Premise selection** is the attempt to guess it beforehand.

The same problem shows up outside proof assistants. Auto-active verifiers such as Dafny and Verus send an SMT solver every definition in scope, and most of it is never used; the pruning tools described in [[Proof Stability in Auto-Active Verifiers]] are premise selectors by another name.

---

## ***Foundations***

---

*Three ideas to hold on to: the pipeline has three separable parts, the quality of a selector is measured by recall and not precision, and nothing before the last step needs to be sound.*

### The Three Parts of a Hammer

---

*The standard decomposition, from the 2016 survey by the authors of most of the tools. Each part can be replaced without touching the others.*

The survey names three components ([Hammering towards QED](https://jfr.unibo.it/article/download/4593/5730)):

1. A **premise selector** that "heuristically identifies a fraction of the available theorems as potentially relevant".
2. A **translation module** that "constructs an ATP problem from the selected premises and the current goal".
3. A **proof reconstruction module** that "processes a proof found by an ATP so that it is accepted by the proof assistant".

```mermaid
flowchart LR
    G["goal"] --> S["premise selector"]
    L[("library<br/>tens of thousands of facts")] --> S
    S -->|"16 to 1,000 facts"| T["translate to<br/>TPTP or SMT-LIB"]
    T --> P1["E"]
    T --> P2["Vampire"]
    T --> P3["cvc5"]
    P1 --> U["the few facts<br/>the proof used"]
    P2 --> U
    P3 --> U
    U --> R["reconstruct with<br/>native tactic"]
    R --> K["kernel accepts"]
    R -.->|"fails or times out"| X["proof lost"]
    K -.->|"new proof to learn from"| S
```

The numbers on the arrows show the job of each stage. The selector takes the library down by two or three orders of magnitude, and the external prover takes the rest down to the few that the proof uses. The external prover is in effect a very precise, very expensive second-stage filter. The fact counts are the range the evaluations below tried, not limits.

### Accessible Premises, Dependencies and Recall

---

*Before comparing selectors you need to know what they may choose from and what counts as a right answer. Both are less obvious than they look.*

- **Accessible premises.** Only facts that exist *before* the goal in the library's order may be used, otherwise the prover could cite a consequence of the goal and produce a circular proof. The survey's test is "which other lemmas are available at the point where a given lemma is stated". MaSh tracks this with a partial order on facts so that it also works while files are being edited.
- **Dependencies.** The training data: which facts did past proofs use? Human proofs are a noisy source, since "many of the original ITP dependencies are clearly unnecessary" ([survey](https://jfr.unibo.it/article/download/4593/5730)). Proofs found by ATPs give smaller, cleaner sets, and the Mizar team found they "typically perform better" as training data ([MizAR 60](https://arxiv.org/pdf/2303.06686)). Shrinking a used set further is the core-minimization problem of [[Minimal Unsatisfiable Subsets and Correction Sets]].
- **Recall@k.** For a goal whose known proof uses premise set $D$ and a selector that returns its top $k$ as $S_k$:

$$
\text{recall@}k = \frac{|S_k \cap D|}{|D|}
$$

*In words: of the facts a known proof needed, what share made it into the shortlist? Precision is ignored on purpose, because a wrong extra fact only slows the prover down while a missing one can make the goal impossible.*

- **Full recall** is the stricter version: how far down the ranking must you go before *every* needed fact is in? This is what decides whether that particular proof can be found.

Recall is only a proxy. A goal often has several proofs, so a selector can score zero recall against the human proof and still succeed. Proof rate is the measure that counts, and it depends on the provers as much as on the selector.

### Why an Unsound Translation Is Acceptable

---

*Proof assistants use higher-order logic or dependent types; most provers use first-order logic. Hammers can cut corners in that translation in a way that a trusted tool never could.*

Encoding every type faithfully makes problems large and slow. The first Sledgehammer therefore included "enough type information to enforce correct type class reasoning" but not the type of every term, and accepted the consequence: "its output cannot be trusted, but it does not need to be trusted" ([Paulson and Blanchette](https://www21.in.tum.de/~blanchet/iwil2010-sledgehammer.pdf)). A bad translation costs a failed reconstruction, not a false theorem.

- **Isabelle** later found encodings that are both sound and small, by using "a semantic property called monotonicity to safely remove most of the type information" ([survey](https://jfr.unibo.it/article/download/4593/5730)). The current manual still offers unsound ones, which "can give rise to spurious proofs", with a `strict` option to go back ([manual](https://isabelle.in.tum.de/doc/sledgehammer.pdf)).
- **CoqHammer**'s translation is "neither sound nor complete": it assumes proof irrelevance and drops universe constraints on `Type`. The authors argue it is "sound enough" for goals close to first-order logic ([2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6044314/)).
- **LeanHammer** goes through Lean-auto, which specializes polymorphic lemmas to the types in the goal. The details of that step are in [[Kernel-Checked SMT Proofs in Proof Assistants#The Translation Gap|the translation section of the SMT proofs note]].

One consequence is easy to miss. The authors of the 2010 paper note that a prover given the entire translated library can find a contradiction in the translation itself and "prove" anything, so "Sledgehammer is successful only because its relevance filter generally selects too few lemmas".

---

## ***How We Got Here***

---

*Hammers grew out of one practical choice in Cambridge: export everything and let a filter decide. The next fifteen years improved the filter, added provers, and copied the design into other systems.*

```mermaid
timeline
    title From one filter to neural selectors
    2007 : Sledgehammer ships with Isabelle
    2009 : MePo relevance filter published
    2010 : Judgment Day benchmark, three provers
    2012 : Learned selection on Flyspeck (HOL Light)
    2013 : MaSh and MeSh in Isabelle
    2018 : CoqHammer
    2022 : Seventeen Provers study : Thor pairs a language model with Sledgehammer
    2023 : MizAR 60 : Magnushammer, a transformer selector
    2024 : Duper, a superposition prover inside Lean
    2025 : LeanHammer : ATP-free Sledgehammer : library suggestions in Lean core
    2026 : LeanHammer selects locally and adds grind and lean-smt : Isabelle2026
```

**The first hammer (2007 to 2010).** Sledgehammer was first released in February 2007 and announced with Isabelle2007 that November. "The single most important design goal was one-click invocation" ([Paulson and Blanchette](https://www21.in.tum.de/~blanchet/iwil2010-sledgehammer.pdf)). Early versions used hand-picked lemma libraries of a few hundred facts each. Tobias Nipkow suggested offering all of Isabelle's roughly 10,000 theorems instead, and that is what made a relevance filter necessary. On the 1,240-goal *Judgment Day* benchmark the combined provers reached 52%, or 38% on goals that weren't trivial.

**Learning from proofs (2010 to 2016).** Josef Urban, Cezary Kaliszyk and others showed on Mizar and on Flyspeck (the HOL Light proof of the Kepler conjecture) that old proofs predict new ones: naive Bayes alone solved 27% of Flyspeck problems, and the best 14 methods together 39% ([survey](https://jfr.unibo.it/article/download/4593/5730)). MaSh brought this to Isabelle in 2013.

**Beyond Isabelle (2016 to 2023).** CoqHammer showed the idea could survive dependent types, at least for goals that barely use them. On the Mizar side, a long 2020 to 2021 experiment proved about 60% of Mizar's theorems "in the hammer setting", and 75% when provers were given the human-chosen premises ([MizAR 60](https://arxiv.org/pdf/2303.06686)). Part of that gap is what imperfect premise selection still costs, though the two figures also come from different amounts of search.

**Transformers (2022 to 2025).** Thor kept the hammer and trained a language model to decide when to call it: at each step the model can emit a special token that hands the goal to Sledgehammer. That raised success on the PISA benchmark of Isabelle problems from 39% to 57%, and 8.2% of the problems were solved by neither part alone ([NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/377c25312668e48f2e531e2f2c422483-Abstract.html)). Magnushammer then replaced the selector itself, and LeanHammer built a full pipeline around a learned one.

---

## ***How It Works***

---

*The selectors in order of sophistication, then how a portfolio spends its seconds, then how a found proof becomes a line of source. The worked example runs the oldest selector by hand on a small goal.*

### MePo: Relevance by Shared Symbols

---

*MePo (after Meng and Paulson) needs no training. A fact is relevant if most of its symbols are already known to be relevant, and accepting it makes its other symbols relevant too.*

Start with the symbols in the goal. For each fact, let $R$ be its symbols already in the relevant set and $I$ the rest. Score it and accept it if the score reaches the current pass mark $p$; then raise the pass mark and repeat until nothing new passes ([Meng and Paulson](https://www.cl.cam.ac.uk/~lp15/papers/Automation/filtering-jal.pdf)):

$$
\text{score} = \frac{|R|}{|R| + |I|}, \qquad p' = p + \frac{1-p}{c}
$$

*In words: a fact's score is the share of its vocabulary we already care about. Each round widens the vocabulary, and the pass mark moves closer to 1 so the net tightens as it spreads.*

- **Rare symbols count more.** A refinement gives each relevant symbol the weight $1 + 2/\log(n+1)$, where $n$ is how often the symbol occurs in the library. Sharing `cbrt` says more than sharing `+`.
- **Parameters.** The paper's best values were $p = 0.6$ and $c = 2.4$. Filtering cut Vampire's average problem from 909 to 142 clauses, at the price that about 8% of filtered problems lost an essential clause. Lean's core library uses the same two defaults today ([Lean docs](https://lean-lang.org/doc/api/Lean/LibrarySuggestions/MePo.html)).
- **Weak spots.** It discriminates poorly when every symbol in the goal is common, and it has no memory of which facts were useful before. It can also "starve": in one cryptography proof, two needed lemmas were ranked 6,807th and 6,808th ([MaSh](https://www21.in.tum.de/~blanchet/mash.pdf)).

### Worked Example: MePo on a List Lemma

---

*A made-up 13-fact library, scored with a short Python script written for this note (the plain formula, no rarity weights). It shows both why the method works and where it lets noise in.*

The goal, in Isabelle notation:

```isabelle
lemma "length (rev xs @ ys) = length ys + length xs"
```

Its symbols are `length`, `rev`, `append` (`@`) and `plus`. Round 1, with $p = 0.6$:

| Fact | Symbols | Score | Accepted? | Needed for the proof? |
|---|---|---|---|---|
| `length_append` | length, append, plus | 3/3 = 1.00 | Yes | Yes |
| `length_rev` | length, rev | 2/2 = 1.00 | Yes | Yes |
| `add.commute` | plus | 1/1 = 1.00 | Yes | Yes |
| `rev_append` | rev, append | 2/2 = 1.00 | Yes | No |
| `length_map` | length, **map** | 1/2 = 0.50 | No | No |
| `set_rev` | **set**, rev | 1/2 = 0.50 | No | No |
| `set_append` | **set**, append, **union** | 1/3 = 0.33 | No | No |
| `Un_commute` | **union** | 0/1 = 0.00 | No | No |

The other five facts score 0.50 or less. Four facts pass, their symbols add nothing new to the relevant set, the pass mark rises to $0.6 + 0.4/2.4 \approx 0.77$, and round 2 accepts nothing. The prover gets 4 facts out of 13, with all three needed ones among them.

Lower the starting pass mark to $p = 0.5$ and five more facts enter in round 1 (`length_map`, `map_append`, `set_rev`, `add_Suc`, `rev_map`). They drag `map`, `set` and `Suc` into the relevant set, and now `set_append` scores 0.67, just under the new mark of 0.71. That is how drift starts: one loose round makes unrelated parts of the library look relevant.

A prover given the four facts can chain them:

$$
|\,\mathit{rev}\,xs \mathbin{@} ys\,| = |\mathit{rev}\,xs| + |ys| = |xs| + |ys| = |ys| + |xs|
$$

*In words: split the length of an append, drop the reversal, swap the sum.* The used set is three facts, `rev_append` is discarded, and the suggestion would take this form (hand-written, not tool output):

```isabelle
  by (metis add.commute length_append length_rev)
```

In a real library the example is harder for one reason: `add.commute` scores 1.00, but so does every other fact that only mentions `+`. That is what the rarity weights and the learned selectors are for.

### MaSh and MeSh: Learning from Old Proofs

---

*MaSh asks a different question: when past goals looked like this one, which facts did their proofs use? MeSh averages the two answers, and the average is better than either.*

**Features.** Each fact is described by small patterns from its terms (up to depth 2), its types and type classes, and the theory it lives in. Features are weighted by *inverse document frequency*, the rare-word weighting used in text search, so a feature that appears everywhere counts for nothing.

**Two learners** ([Blanchette et al.](https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/mash2.pdf)):

- *Sparse naive Bayes* scores a fact by how often it was used in past proofs and how often the goal's features appeared when it was used.
- *k-nearest neighbours* finds the past goals most similar to this one and lets each vote for the facts its proof used, with the vote split across them:

$$
\text{score}(\varphi) = \tau_2 \sum_{\chi \in N,\ \varphi \in \Pi(\chi)} \frac{n(\chi, \gamma)}{|\Pi(\chi)|} \;+\; n(\varphi,\gamma)\,[\varphi \in N]
$$

*In words: for goal $\gamma$, add up the similarity $n$ of each neighbour $\chi$ whose proof $\Pi(\chi)$ used fact $\varphi$, divided by how many facts that proof used; add a bonus if $\varphi$ is itself a neighbour. The constant $\tau_2 = 2.7$ says that having been used in a similar proof matters more than merely looking similar.*

**MeSh** mixes the MePo and MaSh rankings with equal weight. How much this helped, on Isabelle formalizations:

| Measure | MePo | MaSh (naive Bayes) | MeSh |
|---|---|---|---|
| Facts needed for full recall, Auth (lower is better) | 647 | 104 | 96 |
| Facts needed for full recall, IsaFoR | 1,332 | 513 | 517 |
| Judgment Day goals proved, of 1,230 | 801 | 885 | 919 |

Any of the three selectors proved 943 of those goals (76.7%), so even the weakest one still found some that the others missed. New proofs feed back in: Sledgehammer relearns in the background, which is why it gets better on a project as the project grows.

### Neural Selectors: Retrieval with Embeddings

---

*The modern version treats premise selection as search: embed the goal and every fact as vectors, return the closest. It is the same machinery as document retrieval, with proofs as training labels.*

**Magnushammer** (2023) works in two stages, the standard shape in [[Retrieval-Augmented Generation]]: SELECT embeds goal and premises separately and keeps the top 1,024 by cosine similarity, then RERANK reads each goal-premise pair together and reorders them. Its models are small (38M or 86M parameters), trained on 4.4 million examples. It doesn't call external provers: it tries Isabelle's own tactics with the top 1, 2, 4, ... facts, 36 tactic configurations in all. On PISA it proved 59.5% in a single step, against 38.3% for Sledgehammer in the authors' setup ([ICLR 2024](https://arxiv.org/html/2303.04488v3)).

**LeanPremise**, the selector in LeanHammer, was designed around what a hammer needs ([Zhu et al.](https://arxiv.org/pdf/2506.07477v2)):

- **Train on what the whole proof needs.** Earlier Lean retrievers such as ReProver predict the premises of the *next tactic*. A hammer tries to finish the goal, so LeanPremise's labels are the facts used to close it, including implicit ones from term-style proofs and `simp` calls: 5.8 million state-premise pairs from 206,005 theorems.
- **Contrastive training.** The encoder is pulled towards true premises and pushed away from sampled wrong ones, with other true premises masked out so they aren't punished by accident.
- **No reranker.** A hammer "favors recall much more than precision", and for shortlists of 16 or more, reranking didn't help.
- **New facts work immediately.** A user's own lemma is embedded from its signature, so it can be retrieved without retraining.

| Selector on held-out Mathlib theorems | Recall@32 | Proved, full pipeline | Proved, any setting |
|---|---|---|---|
| None (no premises) | 0 | 16.9% | 16.9% |
| MePo, tuned for Lean | 42.1% | 26.3% | 27.5% |
| ReProver (218M parameters) | 38.7% | 12.0% | 22.3% |
| LeanPremise large (82M) | 72.7% | 30.1% | 33.3% |
| Perfect selection (premises of the human proof) | n/a | 41.0% | 43.0% |

Two things stand out ([ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/file/cf6501108fced72ee5c47e2151c4e153-Paper-Conference.pdf)). Recall rose by 73% over MePo but the proof rate by only 21%, so the last missing premise still kills many proofs. And even with perfect premises 57% of theorems fail, so past a certain point the limit is the provers and the translation. Pooling what LeanPremise and MePo each prove reaches 39.6%, the same lesson as MeSh.

### Slicing: Many Provers, Many Fact Counts

---

*No single prover, fact count or encoding is best, so hammers run a schedule of short attempts that differ in all three. Failure is usually fast, and variety beats patience.*

The original evidence is that three provers for five seconds each solve as many goals as Vampire alone for two minutes ([2010](https://www21.in.tum.de/~blanchet/iwil2010-sledgehammer.pdf)). The 2022 *Seventeen Provers* study measured it properly on 5,000 goals from 50 AFP entries (the Archive of Formal Proofs, Isabelle's user library), 30 s each ([Desharnais et al.](https://drops.dagstuhl.de/storage/00lipics/lipics-vol237-itp2022/LIPIcs.ITP.2022.8/LIPIcs.ITP.2022.8.pdf)):

| Prover | Kind | Goals proved with its best format, 512 facts |
|---|---|---|
| cvc5 | SMT | 55.6% |
| Zipperposition | Higher-order superposition | 54.4% |
| Vampire | [[Superposition and Saturation Theorem Proving\|Superposition]] | 52.2% |
| E | Superposition | 51.1% |
| veriT | SMT | 49.3% |
| Z3 | SMT | 45.0% |
| **16-step schedule, 480 s in total** | Mixed | **68.8%** |
| **Everything tried in the study** | Mixed | **70.2%** |

- **Fact count matters per prover.** cvc5, Zipperposition and Vampire peaked at 512 facts, Leo-III at 256; "the stronger provers tend to peak with more facts than the weaker ones".
- **Sixteen well-chosen attempts get almost everything.** The schedule reaches 68.8% against 70.2% for all configurations.
- These are counts of proofs *found*. That study did not reconstruct them in Isabelle.

Current Sledgehammer automates this with `slices`, by default 24 per processor core, each a prover with its own fact count, filter and encoding ([manual, October 2026](https://isabelle.in.tum.de/doc/sledgehammer.pdf)).

### Reconstruction: From Found Proof to One Line

---

*The external proof is thrown away. What survives is the list of facts it used, and a native tactic that proves the goal again from just those facts, this time through the kernel.*

1. **Minimize.** Re-run with subsets of the used facts until none can be dropped. In the 2010 evaluation this removed about a third of the facts and rescued 20% of the failing `metis` calls, since `metis` is weak and extra facts hurt it. See [[Unsat Cores and Proof Production in SMT]] for how the solver reports the used set.
2. **Preplay.** Try candidate methods (`metis`, `simp`, `auto`, `blast`, `smt`) inside the assistant, one second each by default, and suggest one that worked with its timing: `Try this: by simp (0.3 ms)` ([manual](https://isabelle.in.tum.de/doc/sledgehammer.pdf)).
3. **Add detail if it fails.** Sledgehammer can fall back to a multi-step Isar proof, or tell `metis` how to instantiate the facts. The second is new in Isabelle2025. Of 3,373 found proofs, 92.7% already worked as plain one-liners, and instantiations rescued another 1.3%, or 18% of the ones that had failed. Supplying them also cut average `metis` time from 221 ms to 137 ms ([Exploiting Instantiations](https://arxiv.org/html/2508.20738v1)).

The native prover doing this work needn't be strong, only good with a short list. Duper, Lean's counterpart to `metis`, shows it clearly: given 256 raw facts it proved 1,086 of 5,000 goals to Vampire's 2,521, but given only the facts Vampire had used it re-proved 2,372 of those 2,521 (94%) ([ITP 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol309-itp2024/LIPIcs.ITP.2024.10/LIPIcs.ITP.2024.10.pdf)). **The external prover's real product is the fact list.**

The finished script doesn't mention the hammer, the selector or the external prover, so it keeps working when any of them changes. The exception is a proof that ends in `smt`, which runs its solver again on every build; that design is the subject of [[Kernel-Checked SMT Proofs in Proof Assistants]].

### Three Hammers Side by Side

---

*Same architecture, different choices forced by the logic and the library underneath.*

| | Sledgehammer (Isabelle/HOL) | CoqHammer (Rocq) | LeanHammer (Lean 4) |
|---|---|---|---|
| **Selector** | MePo, MaSh, MeSh, mixed per slice | k-nearest neighbours and naive Bayes | Transformer embeddings, run locally since Lean v4.36 |
| **External provers** | Subset of CVC4, E, SPASS, Vampire, veriT, Z3, Zipperposition; cvc5 available | Vampire, CVC4, E, Z3 | Zipperposition, cvc5 |
| **Translation** | Many type encodings, chosen per prover | Untyped first-order logic, unsound | Lean-auto, monomorphization |
| **Reconstruction** | `metis`, `smt`, or any standard method | `sauto` family, re-searching from the used facts | Duper, `grind`, lean-smt |
| **Native search alongside** | Proof methods in the default schedule | `sauto` and `best` usable alone | Aesop (which can call the others on subgoals), `grind` |
| **Induction** | Excluded by default (`induction_rules`) | "Never performs induction" | Not attempted; apply `induction` first |

Sources: [Sledgehammer manual](https://isabelle.in.tum.de/doc/sledgehammer.pdf), [CoqHammer](https://coqhammer.github.io), [LeanHammer README](https://reservoir.lean-lang.org/@JOSHCLUNE/Hammer).

In all three the working pattern is the same: do the creative step (pick the induction, state the intermediate lemma), then call the hammer on what remains. CoqHammer's documentation adds the rule that applies everywhere: replace the `hammer` call with the tactic it prints, because a successful search isn't guaranteed to be reproducible.

### Reading the Success Rates

---

*Published percentages look comparable and aren't. What the goals are, which premises were offered and whether the proof was reconstructed each move the number a lot.*

| Figure | What was attempted | Counts |
|---|---|---|
| 76.7% (MaSh paper, 2016) | 1,230 Judgment Day goals, any selector | Goals sampled from proofs; about a third are trivial |
| 72.1% (Sledgehammer, 2025) | 5,000 goals from 20 sessions of the Isabelle distribution and AFP, 30 s | Goals sampled at regular intervals, not only top-level theorems as far as I can tell |
| 40.8% (CoqHammer, 2018) | 9,276 problems from Coq's standard library, 8 strategies combined | Whole theorems, reconstructed in Coq |
| 40.3% (Sledgehammer on seL4, 2026) | FVELER benchmark of seL4 theorems | Whole theorems |
| 33.3% (LeanHammer, 2026) | 500 held-out Mathlib theorems, any setting | Whole theorems, checked by the kernel |
| 38.3% (Sledgehammer on PISA, 2023) | Isabelle theorems from the AFP, run by the Magnushammer authors | Whole theorems, single step |

Proving a whole theorem in one shot is much harder than closing one step of someone's proof, which likely explains much of the distance between rows. Look at Sledgehammer alone: the same tool scores anywhere from 38% to 72% depending on the goals and the budget, a wider spread than the gap between systems. General lessons on this are in [[Compiler Benchmarking Methodology]].

---

## ***Where It Is Now***

---

*As of December 2026: native tactics and external provers have merged into one portfolio, Lean has the fastest-moving tools, and language-model provers use hammers as a finishing step.*

- **Isabelle2026 (October 2026)** bundles cvc5 1.3.4 and veriT 2026.05 and can suggest `by (smt (cvc5, ...))` ([NEWS](https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/Isabelle2026/doc/NEWS.html)). The larger change came in Isabelle2025-1 (December 2025): proof methods joined the default schedule, so Sledgehammer "now subsumes the `try0` command", and it stopped suggesting `smt (z3)` proofs.
- **Hammers without external provers.** The research behind that change ran Isabelle's own methods with selected facts and proved 46.8% of 5,000 goals, against 72.1% for the ATP version; together they reach 74.6%. The appeal is speed: `auto` with no extra facts has a median of 4 ms against 653 ms for the ATP hammer ([Desharnais and Blanchette, ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.38/LIPIcs.ITP.2025.38.html)). It credits Magnushammer for the idea.
- **LeanHammer** supports Lean v4.20 to v4.37. Since v4.36 (November 2026) it selects premises with a local model; before that it sent goals to a server. It now runs Zipperposition, cvc5, Duper, `grind`, lean-smt and Aesop in parallel, with a separate premise budget for each: 16 for lean-smt, 32 for Aesop, 100 for `grind` ([README, December 2026](https://reservoir.lean-lang.org/@JOSHCLUNE/Hammer)). The published 33.3% predates all of this, and I found no newer figure.
- **Selection in Lean itself.** Since v4.26 (December 2025) `grind +suggestions`, `simp? +suggestions` and `try?` ask a configurable "library suggestions" engine for facts. The default combines a symbol-based filter named Sine Qua Non with the theorems of the current file ([release notes](https://lean-lang.org/doc/reference/latest/releases/v4.26.0/)). The indexes aren't free: when a v4.35 release candidate began building them on first use, the first query under `import Mathlib` took minutes. A parallel rewrite, included in the v4.35.0 release, brought that to 8 to 9 s in the author's measurements ([issue 15392](https://github.com/leanprover/lean4/issues/15392); [v4.35 notes](https://lean-lang.org/doc/reference/latest/releases/v4.35.0/)).
- **Language models plan, hammers finish.** On seL4's C-verification proofs, a fine-tuned 7B model with tree search proves 77.6% of benchmark theorems against 40.3% for Sledgehammer alone; Sledgehammer is called on the best leftover states after the model's budget runs out ([OSDI 2026](https://www.usenix.org/system/files/osdi26_slides-he.pdf); [[Formally Verified OS Components]]). In Rocq, QUARRY has a model split a theorem into sublemmas, ranks the splits by predicted difficulty for CoqHammer, and proves 55% of a 100-theorem CoqGym sample against 19% for CoqHammer alone; without CoqHammer it drops to 41% ([QUARRY, 2026](https://arxiv.org/pdf/2606.17981)). See [[Autoformalization]] and [[RL for Reasoning]] for the model side.
- **When there is no proof, say what's missing.** IsaAbduct reuses Sledgehammer's filter, then asks cvc5 and E for an assumption that would make the goal provable. It suggested at least one for 240 of 300 test problems, and for 146 of them one that was provable from the context ([FMCAD 2026](https://repositum.tuwien.at/bitstream/20.500.12708/230475/1/Campos-2026-IsaAbduct%20A%20Multi-Strategy%20Abduction%20Pipeline%20for%20IsabelleHOL-vor.pdf)).
- **Rocq.** CoqHammer 1.3.3 (July 2026) has packages for Rocq 9.1 and 9.2 ([versions](https://rocq-prover.org/p/coq-hammer/latest/versions)). It is maintained, but its selectors are still the k-nearest-neighbour and naive Bayes ones as far as its documentation says.
- **The bridges themselves are being tested.** A December 2026 study fuzzed five of Isabelle's component boundaries, Sledgehammer's prover interface among them, and reported 26 anomalies, including a proof of `False` ([Abdulaziz et al.](https://mabdula.github.io/papers/testing-the-verifier.pdf)). That defect was in the kernel's own higher-order unifier, not in the Sledgehammer interface, where the six findings were crashes and rejected exports; see [[Proof Assistant Kernels#Isabelle's Unifier Bug, December 2026|Proof Assistant Kernels]].

---

## ***Trade-offs & Open Problems***

---

*Every design choice trades coverage against speed or trust. The open problems are the goals no amount of premise selection can reach.*

| Trade-off | One side | The other side |
|---|---|---|
| **More facts vs fewer** | Higher recall, so fewer impossible goals | Slower search; most provers peak at a few hundred |
| **Symbolic vs learned selection** | MePo works on day one with no data and no model | Learned selectors rank far better, but need proofs, training and an index |
| **Remote vs local model** | No setup, runs on a server's GPU | Sends your goals elsewhere, and breaks when the server does |
| **External vs native provers** | Strongest search | Translation and reconstruction can both fail; native tactics skip both |
| **Annotations vs selection** | Lemmas tagged for `simp` or `grind` are fast and predictable | Someone has to tag them: "the bottleneck is annotations" ([de Moura, 2026](https://leodemoura.github.io/blog/2026/03/14/teaching-ai-proof-automation.html)) |

Open problems:

- **Induction and invention.** None of the three hammers looks for an induction by default, and none invents an intermediate lemma. That is the part now being handed to language models.
- **Translation is the larger leak in Lean.** With perfect premises, 21.7% of Mathlib test goals failed in Lean-auto's translation and 43.6% in Zipperposition; Duper's reconstruction lost only 1.6% (external prover alone, without Aesop, [LeanHammer](https://arxiv.org/pdf/2506.07477v2)). Dependent types are the usual cause of the first.
- **Higher-order goals.** Native higher-order encodings helped E and Zipperposition but not cvc5 or Vampire, a result the 2022 authors call "disappointing".
- **Selecting for a specific consumer.** `metis`, `grind` and cvc5 want different facts in different numbers. Current systems tune a count per tool; training a selector on "did `grind` close the goal?" has been proposed but I found no published result.
- **Comparable measurement.** Isabelle, Lean and Rocq results use different goals, budgets and definitions of success, and the strongest recent changes in Isabelle and Lean have shipped without a shared benchmark.
- **Program verifiers.** Dafny, Verus and F* still choose context mostly by module structure and hand-written `reveal`s, although the pruning results in [[Proof Stability in Auto-Active Verifiers]] suggest a selector would help both speed and stability.

---

## ***Resources***

---

*Start with the survey, then the two selector papers, then the tool documentation.*

**Surveys and foundations**

- Blanchette, Kaliszyk, Paulson, Urban, [Hammering towards QED](https://jfr.unibo.it/article/download/4593/5730), Journal of Formalized Reasoning 2016: the standard survey.
- Paulson, Blanchette, [Three Years of Experience with Sledgehammer](https://www21.in.tum.de/~blanchet/iwil2010-sledgehammer.pdf), IWIL 2010: design decisions, told frankly.

**Premise selection**

- Meng, Paulson, [Lightweight Relevance Filtering for Machine-Generated Resolution Problems](https://www.cl.cam.ac.uk/~lp15/papers/Automation/filtering-jal.pdf), Journal of Applied Logic 2009 (MePo).
- Kühlwein, Blanchette, Kaliszyk, Urban, [MaSh: Machine Learning for Sledgehammer](https://www21.in.tum.de/~blanchet/mash.pdf), ITP 2013, and the journal version, [A Learning-Based Fact Selector for Isabelle/HOL](https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/mash2.pdf), 2016.
- Mikuła et al., [Magnushammer](https://arxiv.org/html/2303.04488v3), ICLR 2024.
- Zhu, Clune, Avigad, Jiang, Welleck, [Premise Selection for a Lean Hammer](https://proceedings.iclr.cc/paper_files/paper/2026/file/cf6501108fced72ee5c47e2151c4e153-Paper-Conference.pdf), ICLR 2026 ([extended version](https://arxiv.org/pdf/2506.07477v2)).

**Provers and reconstruction**

- Desharnais, Vukmirović, Blanchette, Wenzel, [Seventeen Provers under the Hammer](https://drops.dagstuhl.de/storage/00lipics/lipics-vol237-itp2022/LIPIcs.ITP.2022.8/LIPIcs.ITP.2022.8.pdf), ITP 2022.
- Desharnais, Blanchette, [Sledgehammering Without ATPs](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.38/LIPIcs.ITP.2025.38.html), ITP 2025.
- [Exploiting Instantiations from Paramodulation Proofs in Isabelle/HOL](https://arxiv.org/html/2508.20738v1), CADE 2025.
- Clune et al., [Duper](https://drops.dagstuhl.de/storage/00lipics/lipics-vol309-itp2024/LIPIcs.ITP.2024.10/LIPIcs.ITP.2024.10.pdf), ITP 2024.
- Czajka, Kaliszyk, [Hammer for Coq](https://pmc.ncbi.nlm.nih.gov/articles/PMC6044314/), Journal of Automated Reasoning 2018.
- [MizAR 60 for Mizar 50](https://arxiv.org/pdf/2303.06686), ITP 2023.

**With language models**

- Jiang et al., [Thor](https://proceedings.neurips.cc/paper_files/paper/2022/hash/377c25312668e48f2e531e2f2c422483-Abstract.html), NeurIPS 2022.
- Zhang et al., [Planning to Hammer](https://arxiv.org/pdf/2606.17981), 2026 (QUARRY, Rocq).
- [Neuro-symbolic proof generation on seL4, slides](https://www.usenix.org/system/files/osdi26_slides-he.pdf), OSDI 2026.

**Tool documentation**

- [Sledgehammer manual](https://isabelle.in.tum.de/doc/sledgehammer.pdf) (24 October 2026) and [Isabelle2026 NEWS](https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/Isabelle2026/doc/NEWS.html).
- [LeanHammer README](https://reservoir.lean-lang.org/@JOSHCLUNE/Hammer), [premise-selection package](https://reservoir.lean-lang.org/@hanwenzhu/premise-selection), [Lean's MePo selector](https://lean-lang.org/doc/api/Lean/LibrarySuggestions/MePo.html).
- [CoqHammer documentation](https://coqhammer.github.io).

---

## ***Related Notes***

---

*What checks the result, what the external provers do inside, and where the same selection problem turns up elsewhere.*

- [[Superposition and Saturation Theorem Proving]]: how E, Vampire and Zipperposition search once they have the facts, and why extra facts hurt them.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: the reconstruction half in depth, for goals that need a solver's reasoning and not only its fact list.
- [[Proof Assistant Kernels]]: why reconstruction makes an untrusted search safe.
- [[Unsat Cores and Proof Production in SMT]]: how solvers report which facts they used.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the theory of shrinking a fact list until nothing can go.
- [[SMT Quantifier Instantiation and Triggers]]: why extra quantified facts slow an SMT solver down.
- [[Proof Stability in Auto-Active Verifiers]]: context pruning, premise selection for program verifiers.
- [[Clausal Proof Checking for SAT]] and [[Linear Arithmetic in SMT Solvers]]: the checkable proofs of two solver cores that hammers call.
- [[E-Graphs and Equality Saturation]]: the data structure at the centre of `grind`.
- [[Dependent and Refinement Types]]: the type theory that makes translation hard for Lean and Rocq.
- [[Autoformalization]]: writing the statements that hammers then try to prove.
- [[Verified Compilers]] and [[Loop Invariants and Hoare Logic]]: where the goals come from in compiler and program verification.
- [[Formally Verified OS Components]] and [[Microkernels and seL4]]: the seL4 proofs used in the 2026 evaluation.
- [[Retrieval-Augmented Generation]] and [[Tokenization and Embeddings]]: the retrieval methods that neural selectors borrow.
- [[RL for Reasoning]]: training the provers that now call hammers as a tool.
- [[Compiler Benchmarking Methodology]]: how evaluation choices change a headline number.
