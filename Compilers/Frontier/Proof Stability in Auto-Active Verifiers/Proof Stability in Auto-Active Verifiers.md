---
tags:
  - compilers
  - frontier
  - verification
  - smt
  - proof-engineering
  - dafny
  - verus
  - fstar
status: complete
sources:
  - https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/
  - https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf
  - https://github.com/secure-foundations/mariposa
  - https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf
  - https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf
  - https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf
  - https://ceur-ws.org/Vol-4008/SMT_paper21.pdf
  - https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content
  - https://arxiv.org/html/2512.03926
  - https://arxiv.org/pdf/2610.12649
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf
  - https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/
  - https://dafny.org/latest/VerificationOptimization/VerificationOptimization
  - https://dafny.org/dafny/HowToFAQ/FAQZ3
  - https://verus-lang.github.io/verus/guide/opaque.html
  - https://verus-lang.github.io/verus/guide/reference-reveal-hide.html
  - https://verus-lang.github.io/verus/guide/broadcast_proof.html
  - https://verus-lang.github.io/verus/guide/reference-attributes.html
  - https://verus-lang.github.io/verus/guide/checklist.html
  - https://verus-lang.github.io/verus/guide/profiling.html
  - https://verus-lang.github.io/verus/guide/smt_failures.html
  - https://verus-lang.github.io/blog
  - https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html
  - https://github.com/FStarLang/FStar/blob/master/INSTALL.md
  - https://github.com/FStarLang/FStar/pull/4654
  - https://github.com/project-everest/everparse/pull/340
created: 2026-12-20
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Nondeterminism Comes From|Where the Nondeterminism Comes From]]
    - [[#Defining and Measuring Stability|Defining and Measuring Stability]]
    - [[#Time vs Resource Limits|Time vs Resource Limits]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Classifying a Query from Its Mutants|Worked Example: Classifying a Query from Its Mutants]]
    - [[#Irrelevant Context and Shake|Irrelevant Context and Shake]]
    - [[#Worked Example: Shake's Distance Rounds by Hand|Worked Example: Shake's Distance Rounds by Hand]]
    - [[#Cazamariposas: Finding the One Guilty Quantifier|Cazamariposas: Finding the One Guilty Quantifier]]
    - [[#Proof Localization (Axolocl)|Proof Localization (Axolocl)]]
    - [[#The Conjecture: Instability Is Mostly Fixable Engineering|The Conjecture: Instability Is Mostly Fixable Engineering]]
    - [[#Language Knobs: Hiding, Fuel, Splitting, Limits|Language Knobs: Hiding, Fuel, Splitting, Limits]]
    - [[#Worked Example: Shrinking a Dafny Proof's Context|Worked Example: Shrinking a Dafny Proof's Context]]
    - [[#Tunable Automation and Broadcast Groups in Verus|Tunable Automation and Broadcast Groups in Verus]]
    - [[#Solver Pinning and Upgrades|Solver Pinning and Upgrades]]
    - [[#A Workflow for a Proof That Flakes|A Workflow for a Proof That Flakes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A proof in Dafny, Verus or F* is a query to an SMT solver, and the solver's answer can flip after edits that change nothing logically: renaming a variable, reordering declarations, a new random seed, a solver upgrade. Most of that instability traces to quantifiers and to the huge amount of irrelevant context in each query, and in 2023 to 2026 it went from folklore to something measured, root-caused and engineered around.*

- **What it is.** "Semantically irrelevant changes to the query can have large effects on the SMT solver's response" ([Mariposa](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf), FMCAD 2023). Dafny calls the same thing *brittleness*: a goal "may fail after changes that seem unrelated, such as a Dafny upgrade or a variable rename" ([Dafny blog, Dec 2023](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)).
- **How it is measured.** Mutate a query in ways that cannot change its meaning (shuffle assertions, rename symbols, reseed the solver), run all the mutants, and classify the query by its success rate: **stable** above 95%, **unsolvable** below 5%, **unstable** in between, **inconclusive** when the sample can't tell. On the newest Z3 tested, 2.6% of queries from six Dafny and F* projects were unstable, 5.0% in the worst project ([Zhou, CMU blog, 2024](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)).
- **Why it happens.** Typically 96.23% to 99.94% of a query's assertions are never used by the proof, and those irrelevant assertions account for 78% of observed instability ([Shake, FMCAD 2024](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf)). When a query is unstable, a single quantified formula is to blame in 61% of cases ([Cazamariposas, 2025](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)). The mechanics of why one quantifier can do this are in [[SMT Quantifier Instantiation and Triggers]].
- **What fixes it.** Shrink what the solver sees (opaque definitions, scoped lemma imports, context pruning, proof localization), fix the guilty quantifier (better triggers, delete it, replace it with the instances the proof used), measure with deterministic resource counts instead of seconds, and pin the solver version. A 2025 study argues instability "is thus not fundamental": of 11 unstable queries, 6 were solver bugs, 2 misconfigurations and 3 misunderstandings about triggers ([Cebeci et al., SMT 2025](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)).
- **As of December 2026**, F* and EverParse moved their default solver to Z3 5.3.0 in October 2026 (EverParse from a hard-coded 4.13.3), and the F* upgrade needed proof fixes in about ten modules but "no changed specifications, added admits, retries, or increased solver resource limits" ([F* PR #4654](https://github.com/FStarLang/FStar/pull/4654); [EverParse PR #340](https://github.com/project-everest/everparse/pull/340)).

---

## ***The Problem***

---

*Auto-active verifiers promise that you write code plus specifications and the tool does the proof. That promise is only useful if a proof that passed yesterday passes today, on a colleague's machine and in CI. Instability breaks it in a way that wastes the most expensive resource a verification project has: expert time.*

"Auto-active" verification (Dafny, Verus, F*, and Boogie and Viper underneath some of them) sits between push-button model checking and interactive proof assistants. The user writes specifications, loop invariants and occasional hint assertions; the verifier turns each function into a verification condition ([[Loop Invariants and Hoare Logic]]) and an SMT solver (almost always Z3) decides it. Nobody writes a proof term, so nobody can check one. The only evidence that the code is correct is "Z3 said unsat this time".

What goes wrong in practice:

| Symptom | What the user sees | Source |
| --- | --- | --- |
| Edit elsewhere breaks a proof | a lemma that hasn't changed fails after an unrelated function is added to the module | [Dafny docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization): verification can fail after "a small change to the program, a change in the Dafny version being used, or even a change in platform" |
| Solver upgrade breaks proofs | a new Z3 is faster on most queries and fails some old ones | Verus's 2024 Z3 upgrade notice: "this may cause existing proofs to break (due to changes in z3's heuristics)" ([Verus blog](https://verus-lang.github.io/blog)) |
| Proof flaky in CI | passes locally, times out on a slower or busier runner | Dafny: time varies with "CPU frequency scaling, other processes, etc." ([docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization)) |
| Tools stuck on old solvers | the verifier keeps a years-old Z3 because newer ones do worse | Dafny FAQ: "newer versions of Z3 perform more poorly on Dafny-generated SMT for many test cases" ([FAQ](https://dafny.org/dafny/HowToFAQ/FAQZ3)) |

The cost is asymmetric. A failing proof after a rename gives no counterexample (the formula did not become false), so the user has to guess whether to add an assertion, raise a limit, reveal a definition or restructure a lemma. A project with tens of thousands of queries and a 2% to 5% unstable rate has hundreds of proofs that can fail at any time.

This is also a compiler problem in disguise. Verified compilers and translation validators built on SMT ([[Verified Compilers]], [[Translation Validation]]) inherit it, and the fixes look like compiler engineering: dead-code elimination over axioms, deterministic builds, pinned toolchains and performance regression testing ([[Reproducible Builds]], [[Compiler Benchmarking Methodology]]).

---

## ***Foundations***

---

*Three ideas: where the nondeterminism in an SMT run comes from, how to turn "sometimes fails" into a number, and why verifiers count solver work instead of seconds.*

### Where the Nondeterminism Comes From

*Given the same bytes, Z3 is deterministic. The trouble is that "the same proof" can reach it as many different byte sequences, and its heuristics depend on details that carry no meaning.*

SMT solvers make arbitrary choices all the time: which literal to branch on, which quantifier instance to try first, which equality to process next. Many of those choices depend on things the user thinks are irrelevant:

- **Order of assertions and definitions.** "Ordering of internal data can depend on definition names and file order" ([Dafny docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization)). The largest regression Mariposa found, between Z3 4.8.5 and 4.8.8, came mostly from two commits about disjunction ordering: 5177cc4 (115 queries, 40%) and 1e770af (77 queries, 27%) ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)).
- **Symbol names.** Names feed hash tables and tie-breaking. Dafny sets Z3's `smt.case_split=3`, which makes the order of case splits depend on names ([SMT 2025](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)).
- **Random seeds.** Z3 uses a seed for some heuristics; changing it is the cheapest way to perturb a run.
- **Quantifier instantiation.** E-matching only instantiates on terms that exist, relevancy filtering can hide terms, and a liberal trigger can flood the solver ([[SMT Quantifier Instantiation and Triggers]]). Small perturbations change which instances get made first, and with a resource cutoff that decides the answer.
- **Everything else in the query.** Each axiom the solver doesn't need still adds terms that can match triggers and literals that can be branched on.

So a proof is a point in a space of equivalent queries, and the question is not "does it verify?" but "how much of the space around it verifies?".

### Defining and Measuring Stability

*Mariposa defines stability over a query's mutants: semantics-preserving rewrites that a real edit could plausibly produce. The success rate across mutants is the number that matters.*

Mariposa's three mutations ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)):

| Mutation | What it does | Why it is fair |
| --- | --- | --- |
| Assertion shuffling | reorders the query's assertions | assertion order has no meaning in SMT-LIB |
| Symbol renaming | consistently renames functions, types and variables | names have no meaning |
| Reseeding | changes the solver's random seed | not a change to the query at all, but a cheap proxy for one |

For a query $q$ with mutant set $M(q)$, the success rate is

$$
r(q) = \frac{|\{\, m \in M(q) : \text{solver proves } m \text{ within the limit} \,\}|}{|M(q)|}
$$

*In words: of all the equivalent versions of this query, what fraction does the solver prove in time?* Enumerating all mutants is impossible (a 100-assertion query has 100! orders), so Mariposa samples them and estimates $r$ ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)); the tool's default is 60 mutants per mutation method plus the original ([Mariposa README](https://github.com/secure-foundations/mariposa)), 180 mutants per query in later studies ([Cazamariposas](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)). Categories, with thresholds $r_\text{solvable} = 5\%$ and $r_\text{stable} = 95\%$:

| Category | Meaning |
| --- | --- |
| Unsolvable | $r$ confidently below 5%: the proof basically never works |
| Unstable | $r$ confidently between 5% and 95%: a coin flip in disguise |
| Stable | $r$ confidently above 95% |
| Inconclusive | the sample is too noisy to place $r$ on either side of a threshold |

Other studies vary the metric. A 2026 study of BMC, symbolic-execution and SMT-COMP queries uses the coefficient of variation of runtime ($\sigma/\mu$) instead of success rate, because success rate "depends heavily on the timeout threshold"; it finds harder queries tend to be more unstable ([Evans, Hansen, Shorter, arXiv 2610.12649](https://arxiv.org/pdf/2610.12649)). The SMT 2025 conjecture paper also warns that timeout-based metrics can misclassify queries and suggests looking at user-visible patterns such as bimodal solve times ([Cebeci et al.](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)).

### Time vs Resource Limits

*Seconds depend on the machine; Z3's resource counter does not. Every serious verifier caps and reports solver work in resource units so that "too slow" means the same thing everywhere.*

Z3 counts internal work steps ("rlimit"). On the same Z3 build and platform, "the resource count is deterministic, unlike time" ([Dafny docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization)). So:

| Verifier | Limit | Notes |
| --- | --- | --- |
| Dafny | `--resource-limit`, `{:rlimit}` attribute; IDE shows "Total resource usage" in RU | guideline "less than around 200K RU per definition" ([Dafny blog](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)) |
| Verus | `#[verifier::rlimit(n)]`, `--rlimit`; default 10; "roughly proportional to the amount of time taken by the solver before it gives up" ([attributes](https://verus-lang.github.io/verus/guide/reference-attributes.html)) | hitting the limit is a failure, "so the cap doesn't depend on machine speed" ([SMT failures](https://verus-lang.github.io/verus/guide/smt_failures.html)) |
| F* | `--z3rlimit`, `--z3rlimit_factor` | "a logical resource limit that F* sets when calling Z3" ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)) |

Resource limits remove machine noise but not query noise: a renamed symbol still changes the count. That is why the measurement tools perturb the query and look at the spread of resource counts, not just one number.

---

## ***How We Got Here***

---

*Practitioners fought instability for a decade with folklore (raise the timeout, add an assert, make it opaque). From 2016 tools started attacking causes, and from 2023 a line of CMU, EPFL and ETH work measured it, explained it and automated the fixes.*

```mermaid
timeline
    title Proof stability in SMT-based verifiers
    2016 : Dafny selects triggers itself "to stabilize program verifiers" (CAV)
    2019 : Axiom Profiler shows instantiation graphs (TACAS)
    2023 : Mariposa measures instability across six projects (FMCAD) : Dafny's brittleness guide (December)
    2024 : Verus requires exactly Z3 4.12.5 : Shake prunes irrelevant context (FMCAD)
    2025 : Cazamariposas repairs 70% of unstable queries : Axolocl proof localization (CAV) : Instability conjecture (SMT) : Tunable automation in Verus (VSTTE)
    2026 : CV-based instability study (arXiv) : F* and EverParse default to Z3 5.3.0 (October)
```

**Trigger selection in the verifier (2016).** Leino and Pit-Claudel's paper is titled "Trigger Selection Strategies to Stabilize Program Verifiers": Z3's own trigger choice over Dafny's large encodings was a main cause of unpredictable results, so Dafny took it over ([CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)). The [[SMT Quantifier Instantiation and Triggers]] note covers this step.

**Folklore and per-tool knobs (2015 to 2023).** Each verifier grew controls for shrinking context and bounding unfolding: opaque functions and `reveal` in Dafny, `opaque_to_smt`, fuel and hints in F*, `#[verifier::opaque]` and later `broadcast` imports in Verus. Dafny's 2023 guide turned the advice into a checklist and pointed users to `dafny measure-complexity` to measure brittleness directly ([Dafny blog](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)).

**Measurement (2023).** Mariposa gave the field a definition, a tool and a benchmark: six projects (Komodo_D, Komodo_S, VeriBetrKV_D, VeriBetrKV_L, DICE*_F and vWasm_F, where the suffix marks the source language or variant), 773 to 5,600 queries each, seven older Z3 versions back to 2015 plus 4.12.1 ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)).

**Explanation and repair (2024 to 2025).** The same group showed that irrelevant context drives most instability and built Shake to prune it ([FMCAD 2024](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf)), then Cazamariposas to blame and repair individual quantifiers ([2025](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)). ETH's Axolocl attacked the same context problem for speed ([CAV 2025](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content)), and EPFL with Z3's lead developer argued much of the remainder is fixable solver engineering ([SMT 2025](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)).

---

## ***How It Works***

---

*The techniques, in the order a project meets them: measure, understand why context matters, find the guilty quantifier, shrink the query automatically, check whether the solver itself is at fault, then use the language's own knobs and pin the solver. Worked by hand: a classification from mutant counts, Shake's pruning on a toy query, and a Dafny proof made smaller with `opaque`.*

### Worked Example: Classifying a Query from Its Mutants

*The thresholds are simple; the subtle part is that 61 samples leave a lot of uncertainty, which is why "inconclusive" exists.*

Suppose we run one mutation method on five queries: 60 shuffled mutants plus the original, 61 runs each (the Mariposa default per method). Point estimates and, to show the sampling noise, 95% Wilson intervals (computed for this note; the exact statistical test Mariposa uses was not read for this run):

| Query | Proved | $\hat r$ | 95% interval | Reading |
| --- | --- | --- | --- | --- |
| A | 61/61 | 100% | 94.1% to 100% | stable |
| B | 58/61 | 95.1% | 86.5% to 98.3% | point estimate just above 95%, but the interval spans the threshold: a careful test can't call it stable yet |
| C | 30/61 | 49.2% | 37.1% to 61.4% | clearly unstable |
| D | 2/61 | 3.3% | 0.9% to 11.2% | point estimate below 5%, interval spans the threshold: unsolvable or rarely-solvable, can't tell |
| E | 0/61 | 0% | 0% to 5.9% | unsolvable |

*In words: an interval says where the true success rate plausibly lies given the sample. When it sits on one side of 5% or 95% the category is clear; when it straddles a threshold, more mutants are needed.* Query B is the dangerous kind in practice: it passes almost every time, so it looks fine on the author's machine, and it fails about one CI run in twenty.

Mariposa's headline numbers, on Z3 4.12.1 ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)):

- 2.6% of all queries unstable; Komodo in Dafny worst at 5.0%.
- Between Z3 4.8.5 and 4.8.8, 285 queries across the six projects went from stable to unstable; two commits out of 1,453 explain 67% of them.

### Irrelevant Context and Shake

*Almost nothing in a verification query is used by its proof. Removing the unused part fixes most instability, but you only know what is unused after a proof exists, so Shake guesses from symbols.*

A verifier emits, for each function, the whole relevant prelude: heap axioms, sequence and set theories, every visible function definition, every lemma in scope. The **relevance ratio** is the share of assertions that appear in the unsat core:

$$
\text{relevance}(q) = \frac{|\text{core}(q)|}{|\text{assertions}(q)|} \times 100\%
$$

*In words: what fraction of what we sent the solver did the proof actually use?* Medians range from 0.06% (DICE* in F*) to 3.76% (vWasm in F*) ([Shake](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf)). Feeding the solver only the core assertions kept 99.5% of stable queries stable (15,042 of 15,110) and made 78.3% of unstable queries stable (427 of 545) ([CMU blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/)). [[Unsat Cores and Proof Production in SMT|Unsat cores]] are a good diagnostic tool here, though not a perfect oracle, because solvers don't guarantee minimal cores ([[Minimal Unsatisfiable Subsets and Correction Sets]]).

**Shake** approximates the core without a proof ([FMCAD 2024](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf)):

1. Start from the negated goal's symbols.
2. In round $k$, any axiom that shares a symbol with the current context gets distance $k$, and its symbols join the context.
3. Quantified axioms are expanded lazily: a quantifier's body only contributes symbols once all symbols of one of its trigger patterns are in the context, which mirrors how E-matching could ever fire it.
4. Optionally ignore symbols that occur in too many formulas (F*'s `ApplyTT` is the paper's example), since they connect everything to everything.
5. Prune axioms that are never reached, or (oracle mode) farther than the distance limit taken from the unsat core of a previous working version.

It runs in $O(DN)$ for $N$ axioms and maximum distance $D$ ("almost always ≤ 20"). Oracle Shake mitigated 29.7% of instability on Z3 4.12.5 while preserving 98.9% of stable queries, and 41.3% on cvc5 1.1.1 (on a subset cvc5 could solve, so not directly comparable).

### Worked Example: Shake's Distance Rounds by Hand

*A toy query, made up for this note, with five axioms. The goal mentions only sequence length and push.*

Goal (negated, as the solver sees it): $\neg\, (\mathit{len}(\mathit{push}(s, v)) = \mathit{len}(s) + 1)$. Axioms:

| Axiom | Formula | Trigger | Symbols |
| --- | --- | --- | --- |
| A1 | $\forall s, v.\ \mathit{len}(\mathit{push}(s,v)) = \mathit{len}(s) + 1$ | $\mathit{len}(\mathit{push}(s,v))$ | len, push |
| A2 | $\forall s, v, x.\ \mathit{contains}(s,x) \Rightarrow \mathit{contains}(\mathit{push}(s,v), x)$ | $\mathit{contains}(\mathit{push}(s,v),x)$ | contains, push |
| A3 | $\forall s, x.\ \mathit{contains}(s,x) \Rightarrow \mathit{count}(s,x) > 0$ | $\mathit{count}(s,x)$ | contains, count |
| A4 | $\forall m, k.\ \mathit{dom}(\mathit{remove}(m,k)) = \mathit{dom}(m) \setminus \{k\}$ | $\mathit{dom}(\mathit{remove}(m,k))$ | dom, remove |
| A5 | $\forall s.\ \mathit{len}(s) \ge 0$ | $\mathit{len}(s)$ | len |

Rounds:

1. Context symbols: {len, push}. A1's trigger needs {len, push}: present, so A1 gets distance 1. A5's trigger needs {len}: present, distance 1. A2's trigger needs {contains, push}: contains is missing, so A2 is **not** expanded even though it shares `push`.
2. Context is still {len, push} (A1 and A5 bring nothing new). No axiom changes distance. Fixed point.

Result: keep A1 and A5, prune A2, A3 and A4. The lazy rule matters: a naive "shares a symbol" rule would pull in A2 through `push`, then A3 through `contains`, then anything about `count`. In a real prelude that chain reaches most of the theory. This is the same idea as dead-code elimination by reachability, run over axioms instead of functions.

### Cazamariposas: Finding the One Guilty Quantifier

*Compare a failing mutant's instantiations with a passing mutant's proof. The quantifier with too few instances (for quick failures) or too many (for timeouts) is the suspect; then try edits and re-measure.*

Cazamariposas ([Zhou, Shah, Lin, Heule, Parno, CMU technical report, June 2025](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)) works per unstable query:

1. **Triage.** Split failing mutants into quick "unknown" answers (presumed missing instances) and timeouts (presumed excess instances). Timeouts had a median of 270,396 instantiations against 4,587 for quick unknowns in the Mariposa benchmark.
2. **Compare.** For each quantified formula, with $I_p$ its instances in a passing mutant's proof and $I_t$ its instances in a failing trace:

$$
\text{Deficit} = |I_p \setminus I_t| \qquad \text{Excess} = |I_t \setminus I_p|
$$

*In words: deficit counts the instances the proof needed that the failing run never made; excess counts the instances the failing run made that the proof never needed.* For timeouts, an instantiation dependency graph spreads blame: a formula whose instances trigger many excess instances elsewhere scores high even if its own count is modest (the Verus profiler's "innocent bystander" problem, see [[#A Workflow for a Proof That Flakes|below]]).
3. **Repair.** Try edits on the top 10 candidates, singly and then in pairs, and keep any edit that makes Mariposa call the query stable:

| Edit | What it does | Source-level analogue |
| --- | --- | --- |
| del | delete the quantified axiom | make the definition opaque, don't import the lemma |
| inst | add the axiom's instances from the passing proof as ground facts | `assert` the specific facts |
| inst-del | replace the axiom with those instances | call the lemma at the exact arguments instead of keeping a `forall` |
| sk | Skolemize an existential assertion | introduce a witness explicitly |

Results: 431 of 615 unstable queries repaired (about 70%), 77% of the 70 Verus queries; 375 repairs needed a single edit; earlier methods stabilized 29%. One Verus example: hiding an unrelated `make_stateful_set` from another crate stabilized `lemma_from_after`, a fix the paper notes developers would likely not have looked for. Limits: repairs are at the SMT level and not yet translated back to source; edits can weaken completeness; only Z3 4.13.0 was evaluated.

### Proof Localization (Axolocl)

*Once a proof works, record exactly which axioms each assertion needed, including the ones that only matter because they produce triggering terms, and rewrite the program so future runs see only those.*

Axolocl ([Gopinathan, Spiliopoulos, Goyal, Müller, Püschel, Sergey, CAV 2025](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content)) works on Boogie:

- Take each assertion's unsat core. Add **lurking axioms**: axioms that are logically irrelevant but whose instances create the terms that trigger a core axiom, found by breadth-first search over the instantiation graph from Z3's trace. Shake can miss these.
- Guard every axiom behind a dedicated guard trigger, and turn each assertion into a branch that switches on only its own guards, proves the assertion, and then assumes it for the rest.

It cut quantifier instantiations 2.0 to 7.1 times and total time up to 4.3 times (Viper), with speedups of 100 to 1000 times on some slow files. It does not speed up the first verification, and it measured robustness to renaming and reordering as a proxy rather than Mariposa-style instability, which the authors list as future work. This is the SMT counterpart of F*'s hints (below).

### The Conjecture: Instability Is Mostly Fixable Engineering

*Look at unstable queries one by one, with the solver's developer in the room, and many turn out to be bugs or bad settings rather than inherent hardness.*

Cebeci, Bjørner, Candea and Pit-Claudel took 11 unstable queries from TPot, Z3 bug reports (Dafny, Verus, Ivy) and the Mariposa benchmark, on Z3 4.13.4 to 4.14.2 ([SMT 2025](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)):

| Cause | Count | Example and fix |
| --- | --- | --- |
| Solver bug | 6 | Ackermann literals not marked relevant, so arithmetic never learned a needed fact; patched in Z3 |
| Misconfiguration | 2 | `smt.qi.eager_threshold` default 100 too small to unroll `power2(64)`, raising it to 200 fixes it; a pure bit-vector query [[Bit-Vector Solving and Bit-Blasting\|bit-blasted]] by the default tactic, fixed with `tactic.default_tactic=smt` |
| Misaligned expectations | 3 | relevancy filtering plus trigger-based instantiation turns unsat into unknown about half the time depending on branching order; fixed by rewriting triggers |

Their advice to verifier builders: set solver parameters explicitly and check them; don't assume an optimization only affects speed (turning relevancy off stabilized one query and made most other Dafny queries explode); make every source of randomness controllable by an explicit seed; and debug by diffing solver traces to the first divergence. The conjecture is a claim about the causes, not a proof that every unstable query has a fix.

### Language Knobs: Hiding, Fuel, Splitting, Limits

*Every verifier gives users the same four levers: hide definitions until needed, bound recursive unfolding, split big queries, and cap solver work. They differ in defaults and spelling.*

| Lever | Dafny | Verus | F* |
| --- | --- | --- | --- |
| Hide a definition | `opaque function`, `reveal F();`; project option `default-function-opacity = Opaque` ([blog](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)) | `#[verifier::opaque]`, `reveal(f)`, `hide(f)`; functions are revealed by default when in scope ([reveal/hide](https://verus-lang.github.io/verus/guide/reference-reveal-hide.html)) | `[@@"opaque_to_smt"]`, `reveal_opaque` ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)) |
| Bound recursion | `{:fuel n}`; recursive bodies exposed to depth 2 in asserted and 1 in assumed predicates ([docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization)) | `reveal_with_fuel(f, n)`; default fuel 1 | `--fuel`, `--ifuel` and initial/max variants; keep low, "ideally below 2 or even 0" |
| Scope lemmas | lemma calls, `assert ... by` | `broadcast use` per module, function or proof block | `SMTPat` lemmas, module-level options |
| Split queries | `{:isolate_assertions}`, `--isolate-assertions`, `{:split_here}`, `{:focus}` | `#[verifier::spinoff_prover]` runs a function in a fresh solver ("can make it a little more stable", [checklist](https://verus-lang.github.io/verus/guide/checklist.html)) | `--split_queries always` ("can hide underlying problems") |
| Cap work | `--resource-limit`, `{:rlimit}` | `#[verifier::rlimit(n)]` | `--z3rlimit`, `--z3rlimit_factor` |
| Measure stability | `dafny measure-complexity --iterations N --log-format csv` | `--profile`, `--profile-all` quantifier profiler | `--quake N/k`, `--query_stats` |
| Replay a known proof | | | `--record_hints` / `--use_hints` replay recorded unsat cores |
| Arithmetic | `--disable-nonlinear-arithmetic`; `smt.arith.solver` choice | dedicated nonlinear strategies | `--z3smtopt '(set-option :smt.arith.nl false)'` "recommended for stability" |

Why opacity helps so much, in Verus's terms: each function definition becomes an axiom `forall |x| f(x) == body(x)`, and whether the solver gets it depends on reveal or hide ([reveal/hide](https://verus-lang.github.io/verus/guide/reference-reveal-hide.html)). A hidden function is an uninterpreted symbol: no axiom, no triggers, no instances. Verus describes `opaque` as "a mechanism for controlling automation and verification performance, rather than modularity" ([opaque](https://verus-lang.github.io/verus/guide/opaque.html)).

F*'s hints deserve a note: `--record_hints` saves each query's unsat core, and `--use_hints` replays it, pruning the context to the recorded facts. That is proof localization done by the verifier. The F* book warns that replay can fail and that hints can mask performance problems ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)).

### Worked Example: Shrinking a Dafny Proof's Context

*A made-up Dafny module, written by hand for this note and not run (no Dafny toolchain in this environment). It shows the shape of the fix Dafny's guide recommends: opaque by default, reveal where needed, call lemmas at the instance you need.*

Before: every function is transparent, and a quantified lemma is stated with `forall`, so every proof in the module sees `Sum`'s body, `Sorted`'s quantifier and the lemma's quantifier.

```dafny
function Sum(s: seq<int>): int {
  if |s| == 0 then 0 else s[0] + Sum(s[1..])
}

predicate Sorted(s: seq<int>) {
  forall i, j :: 0 <= i < j < |s| ==> s[i] <= s[j]
}

lemma SumAppend()
  ensures forall a: seq<int>, b: seq<int> :: Sum(a + b) == Sum(a) + Sum(b)
// proof elided

method Total(xs: seq<int>, ys: seq<int>) returns (t: int)
  requires Sorted(xs)
  ensures t == Sum(xs + ys)
{
  SumAppend();
  t := Sum(xs) + Sum(ys);
}
```

After: `Sum` and `Sorted` are opaque, the lemma takes its quantified variables as parameters (the Dafny guide's "prefer an extra parameter for each quantified variable"), and the method mentions only what it uses.

```dafny
opaque function Sum(s: seq<int>): int {
  if |s| == 0 then 0 else s[0] + Sum(s[1..])
}

opaque predicate Sorted(s: seq<int>) {
  forall i, j :: 0 <= i < j < |s| ==> s[i] <= s[j]
}

lemma SumAppend(a: seq<int>, b: seq<int>)
  ensures Sum(a + b) == Sum(a) + Sum(b)
{
  reveal Sum();
  // inductive proof on a, elided
}

method Total(xs: seq<int>, ys: seq<int>) returns (t: int)
  requires Sorted(xs)
  ensures t == Sum(xs + ys)
{
  SumAppend(xs, ys);   // one ground fact instead of a forall
  t := Sum(xs) + Sum(ys);
}
```

What changed for the solver in `Total`'s query:

| | Before | After |
| --- | --- | --- |
| `Sum` definition axiom | present (recursive, unfolded by fuel) | absent: `Sum` is uninterpreted |
| `Sorted` body (a quantifier) | present via the precondition | absent: `Sorted(xs)` is an opaque fact `Total` doesn't need |
| Lemma fact | $\forall a, b.\ \mathit{Sum}(a{+}b) = \mathit{Sum}(a) + \mathit{Sum}(b)$, triggering on every `Sum` of an append in the query | $\mathit{Sum}(xs{+}ys) = \mathit{Sum}(xs) + \mathit{Sum}(ys)$, ground |
| Quantifiers the solver can instantiate | three | none |

The proof is the same; the query is a quantifier-free equality chase, and there is nothing left for a reordering or a new seed to disturb. Dafny's own measured examples follow the same pattern: moving lemma calls into the branches of a conditional cut one example from over 1M RU to about 100K, and splitting steps into lemmas removed failures across five iterations ([Dafny blog](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)).

### Tunable Automation and Broadcast Groups in Verus

*Verus's answer to "how much should the solver know by default?" is to let library authors package lemmas into groups and let users import them at module, function or block scope, then trim with unsat-core reports.*

A `broadcast proof fn` turns a lemma's postcondition into an ambient quantified fact, with a trigger, once imported with `broadcast use` (adapted from the [Verus guide](https://verus-lang.github.io/verus/guide/broadcast_proof.html)):

```rust
pub broadcast proof fn seq_contains_orig_elems_after_push<A>(s: Seq<A>, v: A, x: A)
    requires s.contains(x)
    ensures #[trigger] s.push(v).contains(x)
{ /* ... */ }

// in a module or function:
broadcast use vstd::seq_lib::group_seq_properties;
```

The guide warns that every ambient fact slows the prover overall, and offers `-V axiom-usage-info` to report (as an overapproximation) which broadcast lemmas each function actually used.

Bai, Hawblitzel and Lattuada measured the trade on four Verus systems: IronKV, Splinter, Anvil and CapybaraKV ([arXiv 2512.03926](https://arxiv.org/html/2512.03926)). Importing 49 Dafny-prelude collection lemmas everywhere cut the minimized count of hand-written asserts by 2.0% to 8.6% (IronKV 268 to 245). About 2% of functions took twice as long, the worst 3 to 19 times (Splinter 34 ms to 669 ms). On stability, minimizing asserts raised Splinter's unstable functions from 5 to 21, while in Anvil ambient facts brought them back down from 5 to 2. Their framing: library authors set default automation levels, users tune them, and the recommended workflow is "start broad, trim to the unsat core, narrow the scope if a function slows down". They also note "Verus programs tend to be more 'stable' than other semi-automated verification tools", consistent with Cazamariposas finding only about 1% of 7,584 Verus queries unstable.

### Solver Pinning and Upgrades

*Because the solver's heuristics are part of the proof, verifiers pin an exact Z3 build and treat upgrades as migrations, with proof fixes, rather than as dependency bumps.*

- **Verus** moved to Z3 4.12.5 in February 2024; its build tool checks the version, and "current Verus will only successfully build with 4.12.5". The notice warned the upgrade "may cause existing proofs to break (due to changes in z3's heuristics)" and asked users to report "extensive breakage" ([Verus blog](https://verus-lang.github.io/blog)).
- **F*** "will refuse to run if the version string does not match"; its installer can fetch several usable Z3 versions side by side ([INSTALL.md](https://github.com/FStarLang/FStar/blob/master/INSTALL.md)).
- **Dafny** goes through Boogie and keeps an old Z3 because "newer versions of Z3 perform more poorly on Dafny-generated SMT for many test cases" ([FAQ](https://dafny.org/dafny/HowToFAQ/FAQZ3)).

The October 2026 F* and EverParse upgrade shows what a migration costs now. F*'s default went to Z3 5.3.0 by way of 5.1.0, with fixes in about ten modules (insertion sort, priority queue, quicksort and merge sort libraries among them), several of which became far cheaper: one fold lemma's max rlimit dropped "from 10-20 to below 0.09". It also kept older solver downloads "for compatibility and bootstrap use", and stated "Arbitrary-seed stability is not claimed" ([F* PR #4654](https://github.com/FStarLang/FStar/pull/4654)). EverParse's matching change had to exclude one lemma whose SMT patterns "cause a matching loop with Z3 5.1.0 on permission products", avoid nonlinear real arithmetic, split three proofs into helper lemmas, and switch test generation off Z3's default incremental solver, which "may not terminate on these push/pop sessions"; it checked the result "with --query_stats on seeds 0-3" on two Z3 builds ([EverParse PR #340](https://github.com/project-everest/everparse/pull/340)). Pinning is the same discipline as pinning a compiler version for [[Reproducible Builds]]: the tool's internal heuristics are part of the build's meaning.

### A Workflow for a Proof That Flakes

*The tools above combine into a short diagnostic loop. Each step either fixes the proof or narrows where to look.*

```mermaid
flowchart TD
    A["Proof fails after an unrelated change"] --> B{"Re-run with a few seeds<br/>(measure-complexity, --quake, Mariposa)"}
    B -->|"always fails"| C["Treat as a real failure:<br/>missing fact, wrong spec, or missing trigger term"]
    B -->|"sometimes passes"| D{"Fails fast (unknown)<br/>or times out?"}
    D -->|"fast unknown"| E["Missing instances:<br/>assert the needed term, call the lemma at the instance,<br/>reveal the definition"]
    D -->|"timeout"| F["Excess instances:<br/>run the quantifier profiler,<br/>fix the top-cost trigger or hide its definition"]
    E --> G["Shrink the context:<br/>opaque by default, scoped imports,<br/>isolate assertions"]
    F --> G
    G --> H{"Stable across seeds<br/>with low resource variance?"}
    H -->|"yes"| I["Commit; CI checks resource counts"]
    H -->|"no"| J["Suspect the solver:<br/>check parameters, diff traces, report a bug"]
```

Two details from the tools' own documentation:

- **Read the profiler carefully.** Verus's profiler ranks quantifiers by instance count times cost, where cost counts the instances each instance causes. In its example the looping quantifier ranks first with 8,981 instances and an equality quantifier ranks second as an "innocent bystander", instantiated only because the loop keeps making terms ([profiling](https://verus-lang.github.io/verus/guide/profiling.html)). Fix the first, not the second.
- **Make CI check variance, not just success.** Dafny's report generator accepts limits such as `--max-resource-count 200000`, and the docs suggest keeping the coefficient of variation of resource count under 20%; "large variations in resource counts between successful runs can be an early predictor of brittleness" ([docs](https://dafny.org/latest/VerificationOptimization/VerificationOptimization); [blog](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/)). This is the [[Compiler Benchmarking Methodology]] lesson applied to proofs: one passing run is a sample, not a measurement.

---

## ***Where It Is Now***

---

*As of December 2026: the causes are understood well enough to fix most unstable queries by hand or by tool, the verifiers ship the knobs and measurement commands, and the remaining gap is automation that works at the source level and solvers that are stable by design.*

- **Measurement is routine.** Dafny ships `measure-complexity`, F* ships `--quake`, Mariposa is open source and is used inside later studies (tunable automation's stability appendix, Cazamariposas's evaluation). A 2026 study extends measurement beyond verifiers to BMC, symbolic execution and SMT-COMP queries with a runtime-variation metric, and finds instability in every domain for both Z3 and cvc5 ([arXiv 2610.12649](https://arxiv.org/pdf/2610.12649)).
- **Context reduction is the main lever.** Shake (FMCAD 2024), Axolocl (CAV 2025) and F*'s hints all shrink queries to roughly what the proof uses; source-level opacity defaults (Dafny's `default-function-opacity = Opaque` setting) and Verus's scoped broadcast groups do it by design.
- **Repair is semi-automated, at the SMT level.** Cazamariposas repairs about 70% of unstable queries but leaves translation back to Dafny, F* or Verus source to the user.
- **Solver upgrades are possible again.** F* and EverParse moved to Z3 5.3.0 in October 2026 (EverParse from 4.13.3) with targeted proof fixes and no added admits or limit increases, and the Z3 team has merged fixes for instability bugs found in verifier queries ([F* PR #4654](https://github.com/FStarLang/FStar/pull/4654); [SMT 2025](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf)). Verus remains pinned to an exact Z3 build checked at build time.
- **Overlap with solver research.** The solver-side changes relevant here (generation accounting, relevancy, Z3 5.3's higher-order quantifier solver, learned instantiation) are tracked in [[SMT Quantifier Instantiation and Triggers#Where It Is Now|the SMT quantifier note]].

---

## ***Trade-offs & Open Problems***

---

*Every stability fix removes automation or adds annotation burden, and the fixes that work best need a proof that already exists. The open problems are automatic source-level repair, stability across solver versions, and metrics that match what users experience.*

| Lever | Gains | Costs |
| --- | --- | --- |
| Opaque by default | small queries, few quantifiers, stable | more `reveal` statements; users must know which definition a proof needs |
| Scoped lemma imports (Verus broadcast) | automation where wanted, nothing elsewhere | library authors must curate groups; ambient facts slow everything they touch |
| Context pruning (Shake) | automatic, mitigates 30% to 41% of instability | needs an oracle distance or frequency threshold; can drop lurking axioms |
| Proof localization, hints | big speedups, deterministic replay | needs a working proof first; can mask problems; must be regenerated after edits |
| Query splitting | smaller queries | more solver calls; F* warns it can hide underlying problems |
| Solver pinning | reproducible results | misses solver bug fixes and speedups; upgrades become migrations |
| Resource limits instead of time | machine-independent | still sensitive to renaming and ordering |

- **Back to source.** Cazamariposas's edits (delete an axiom, replace it with instances, Skolemize) have source analogues, but mapping an SMT axiom back to the Dafny or Verus construct that produced it, especially for higher-order function axioms, is not automated ([Cazamariposas](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)).
- **Automation vs stability.** Tunable automation shows that adding ambient facts saves asserts but slows some functions by up to 19 times and can change which functions are unstable ([arXiv 2512.03926](https://arxiv.org/html/2512.03926)). There is no principled way yet to pick the level.
- **Is it fundamental?** The SMT 2025 conjecture says mostly not, but rests on 11 queries; the Mariposa, Shake and Cazamariposas benchmarks show hundreds of unstable queries whose causes were never individually diagnosed.
- **Metrics.** Success rate depends on the timeout; runtime variation depends on what counts as the same query; neither captures "how annoying is this for the user". The 2026 CV study and the conjecture paper both call for better metrics.
- **Kernel-checked alternatives.** Interactive provers with small kernels ([[Proof Assistant Kernels]]) avoid solver instability but have their own brittleness (tactic scripts and automation like `simp` changing behaviour across library versions), which this note doesn't cover.
- **AI-written proofs.** As LLMs generate Dafny and Verus proofs, a proof that passes once may be an unstable one; stability checks belong in the acceptance test ([[Autoformalization]], [[Reward Hacking in Code Benchmarks]]).

---

## ***Resources***

---

*The measurement and repair papers, the verifier documentation users actually follow, and the 2026 upgrade threads that show current practice.*

**Measuring instability**

- Zhou et al., [Mariposa: Measuring SMT Instability in Automated Program Verification](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf), FMCAD 2023 (this run's fetch of the PDF was refused; numbers here come from the first author's [CMU CSD blog post](https://www.cs.cmu.edu/~csd-phd-blog/2024/mariposa/), August 2024). Tool: [secure-foundations/mariposa](https://github.com/secure-foundations/mariposa).
- Evans, Hansen, Shorter, [Quantifying SMT Solver Instability for Formal Verification](https://arxiv.org/pdf/2610.12649), arXiv 2026.

**Explaining and repairing it**

- Zhou, Bosamiya, Li, Heule, Parno, [Context Pruning for More Robust SMT-based Program Verification](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf) (Shake), FMCAD 2024.
- Zhou, Shah, Lin, Heule, Parno, [Cazamariposas: Automated Instability Debugging in SMT-based Program Verification](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf), CMU technical report, 2025.
- Gopinathan, Spiliopoulos, Goyal, Müller, Püschel, Sergey, [Accelerating Automated Program Verifiers by Automatic Proof Localization](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content), CAV 2025.
- Cebeci, Bjørner, Candea, Pit-Claudel, [A Conjecture Regarding SMT Instability](https://dslab.epfl.ch/pubs/smt-instability-conjecture.pdf), SMT 2025 ([CEUR version](https://ceur-ws.org/Vol-4008/SMT_paper21.pdf)).
- Bai, Hawblitzel, Lattuada, [Tunable Automation in Automated Program Verification](https://arxiv.org/html/2512.03926), VSTTE 2025 preprint.
- Leino, Pit-Claudel, [Trigger Selection Strategies to Stabilize Program Verifiers](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf), CAV 2016.

**Verifier documentation**

- Dafny: Tomb, Tristan, [Avoiding verification brittleness in Dafny](https://dafny.org/blog/2023/12/01/avoiding-verification-brittleness/) (Dec 2023); [Verification Optimization guide](https://dafny.org/latest/VerificationOptimization/VerificationOptimization); [Z3 FAQ](https://dafny.org/dafny/HowToFAQ/FAQZ3).
- Verus guide: [opaque](https://verus-lang.github.io/verus/guide/opaque.html), [reveal and hide](https://verus-lang.github.io/verus/guide/reference-reveal-hide.html), [broadcast](https://verus-lang.github.io/verus/guide/broadcast_proof.html), [attributes](https://verus-lang.github.io/verus/guide/reference-attributes.html), [checklist](https://verus-lang.github.io/verus/guide/checklist.html), [quantifier profiling](https://verus-lang.github.io/verus/guide/profiling.html), [SMT failures](https://verus-lang.github.io/verus/guide/smt_failures.html), [blog](https://verus-lang.github.io/blog) (Z3 4.12.5 requirement).
- F* book, [Understanding how F* uses Z3](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html); [INSTALL.md](https://github.com/FStarLang/FStar/blob/master/INSTALL.md).

**Current practice (2026)**

- [F* PR #4654: Upgrade default Z3 to 5.3.0](https://github.com/FStarLang/FStar/pull/4654), merged October 17, 2026.
- [EverParse PR #340: Upgrade to Z3 5.1](https://github.com/project-everest/everparse/pull/340) (final default 5.3.0), merged October 17, 2026.

---

## ***Related Notes***

---

*The solver mechanics underneath, the verification and compiler topics that inherit the problem, and the engineering disciplines its fixes borrow from.*

- [[CDCL SAT Solving]]: why renaming variables is enough to change the running time.
- [[Superposition and Saturation Theorem Proving]]: provers that need no triggers, as an alternative back end for quantifier-heavy goals.
- [[Nonlinear Arithmetic in SMT Solvers]]: what the nonlinear switches turn off, and why a solver upgrade can lose a product lemma.
- [[SMT Quantifier Instantiation and Triggers]]: E-matching, triggers, matching loops and the solver-side view of instability; read first.
- [[Effectively Propositional Logic and Decidable Fragments]]: staying in a fragment where the solver terminates predictably.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: unsat cores, the oracle behind relevance ratios, Shake's oracle mode, Axolocl and F* hints.
- [[Unsat Cores and Proof Production in SMT]]: how Z3 and cvc5 produce the cores these tools reuse, and the proof formats and checkers behind kernel-checked SMT.
- [[Loop Invariants and Hoare Logic]]: the verification conditions whose quantified invariants cause much of this.
- [[Dependent and Refinement Types]]: refinement checkers that keep queries quantifier-free.
- [[Verified Compilers]] and [[Translation Validation]]: compiler proofs built on SMT that pay this cost.
- [[Proof Assistant Kernels]]: the kernel-checked alternative.
- [[Inductive Invariant Inference for Distributed Protocols]] and [[Liveness Proofs for Distributed Protocols]]: Dafny, Verus and Ivy proofs of protocols where stability is an engineering cost.
- [[Refinement Proofs from Protocol to Code]] (planned): IronFleet- and Verus-style systems proofs.
- [[Compiler Benchmarking Methodology]]: variance, repeated runs and change detection, the same statistics applied to proofs.
- [[Reproducible Builds]]: pinning toolchains so outputs don't depend on the build environment.
- [[Autoformalization]] and [[Reward Hacking in Code Benchmarks]]: machine-written proofs that pass once.
- [[Formal Methods in Practice]]: industrial use of Dafny and other verifiers.
- [[Formally Verified OS Components]]: Dafny and Verus proofs of systems code, the projects whose queries fill the stability benchmarks.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: the interactive side of the same solvers, where stored certificates and hint-based proofs take the solver out of the build.
- [[Hammers and Premise Selection]]: the proof-assistant version of context pruning, with symbol-based and learned selectors; Shake's distance rounds resemble MePo's.
- [[Proof Complexity for Solver Builders]]: the difference between a proof that is hard to find and one that is long in every form.
