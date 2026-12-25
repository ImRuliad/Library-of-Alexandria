---
tags:
  - compilers
  - autoformalization
  - lean
  - theorem-proving
  - specification
  - benchmarks
  - evaluation
  - llm
  - formal-methods
status: complete
sources:
  - https://arxiv.org/abs/1805.06502v2
  - https://research.google/pubs/a-promising-path-towards-autoformalization-and-general-artificial-intelligence/
  - https://arxiv.org/abs/2109.00110
  - https://arxiv.org/abs/2205.12615v1
  - https://arxiv.org/abs/2302.12433v1
  - https://arxiv.org/abs/2310.01831v2
  - https://arxiv.org/abs/2405.14333
  - https://arxiv.org/html/2406.03847v3
  - https://arxiv.org/abs/2406.07222
  - https://arxiv.org/html/2410.10878v2
  - https://proceedings.iclr.cc/paper_files/paper/2025/file/d630537fc4402cfa3ebbc7450a0cac91-Paper-Conference.pdf
  - https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/
  - https://math-inc.github.io/strongpnt
  - https://arxiv.org/pdf/2511.03108
  - https://spectrum.ieee.org/ai-proof-verification
  - https://arxiv.org/pdf/2604.23135
  - https://arxiv.org/pdf/2605.13171
  - https://arxiv.org/pdf/2605.14061
  - https://arxiv.org/html/2606.29493v1
  - https://arxiv.org/html/2606.31002v3
  - https://arxiv.org/abs/2610.25018
  - https://raw.githubusercontent.com/leanprover/comparator/master/README.md
  - https://www.robertj1.com/ai4science/getting-the-statement-right/
created: 2026-12-09
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Compiler With No Source Semantics|A Compiler With No Source Semantics]]
    - [[#Valid Is Not Faithful|Valid Is Not Faithful]]
    - [[#Too Weak, Too Strong, Vacuous|Too Weak, Too Strong, Vacuous]]
    - [[#Why Logical Equivalence Is the Wrong Test|Why Logical Equivalence Is the Wrong Test]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#A Worked Example|A Worked Example]]
    - [[#Library Conventions That Change Meaning|Library Conventions That Change Meaning]]
    - [[#Checking Fidelity: Five Imperfect Signals|Checking Fidelity: Five Imperfect Signals]]
    - [[#Autoformalizing Specifications for Code|Autoformalizing Specifications for Code]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Autoformalization is the translation of informal mathematics or informal requirements into statements a proof assistant can check. The kernel can certify that a proof proves the statement, but nothing machine-checkable certifies that the statement says what the human meant, so statement fidelity is the weakest link in AI theorem proving and in AI-written specifications.*

- **What it is.** Turning "find all positive integers $n$ such that $n+1$ divides $n^2+1$" into a Lean `theorem` (and, for code, turning a docstring into a postcondition). Wu et al. coined the modern framing in 2022: Codex translated 25.3% of competition problems "perfectly" into Isabelle/HOL, and training a prover on the translations lifted miniF2F from 29.6% to 35.2% ([Wu et al. 2022](https://arxiv.org/abs/2205.12615v1)).
- **It is the data engine of AI provers.** DeepSeek-Prover generated 8 million Lean 4 statements with proofs from competition problems ([Xin et al. 2024](https://arxiv.org/abs/2405.14333)); AlphaProof learned "by training on millions of auto-formalized problems" ([Hubert et al., Nature 2025](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/)).
- **Compiling is not being right.** A tool-using GPT-5.2 agent produced Lean that compiled for 87.2% of 227 graduate textbook statements but was faithful for only 57.7%; about a third of its compiling outputs said something else ([Zhang et al. 2026](https://arxiv.org/html/2606.31002v3)).
- **Benchmarks are full of misformalized statements.** An audit of miniF2F found informal-formal discrepancies in more than half its problems, and fixing over 300 statements moved the best end-to-end pipeline from about 36% to 70% ([Ospanov et al. 2025](https://arxiv.org/pdf/2511.03108)). DeepMind's Formal Conjectures has fixed 291 misformalizations ([Formal Conjectures 2026](https://arxiv.org/pdf/2605.13171)); static checkers over five Lean benchmarks raised 4,833 findings, 398 machine-certified ([Ammanamanchi, Bhat & Biderman 2026](https://arxiv.org/html/2606.29493v1)).
- **As of December 2026:** proof checking is close to solved (Lean 4.35 ships `lake comparator` and several independent kernels; see [[Proof Assistant Kernels]]), while statement checking still rests on LLM judges, back-translation, reference-equivalence metrics that can accept unrelated statements, and human review. On graduate textbook theorems the best open baseline is faithful and compiling 9.8% of the time ([MathAtlas 2026](https://arxiv.org/pdf/2605.14061)).

## ***The Problem***
---
*A proof assistant gives an iron guarantee about the wrong object if the statement is wrong. Every downstream score, from benchmark accuracy to "AI proved the conjecture" headlines, inherits whatever error the translation step put in.*

A formal proof has three parts that each need to be trusted:

| Part | Who checks it | How strong the check is |
|---|---|---|
| The proof | The kernel (plus independent kernels) | Very strong; failures are rare soundness bugs ([[Proof Assistant Kernels]]) |
| The axioms and environment | `#print axioms`, `comparator`'s allowed-axiom list, sandboxed builds | Strong and mechanical ([comparator](https://raw.githubusercontent.com/leanprover/comparator/master/README.md)) |
| The statement | A human reading it, or a proxy for one | No mechanical check against the informal intent exists |

The third row is the problem. `comparator` checks that the solution proves "the same statement as provided in Challenge", but its own README warns that "definition hole challenges can be gamed without additional oversight" and "must always be checked with an additional (potentially human) verifier" ([comparator](https://raw.githubusercontent.com/leanprover/comparator/master/README.md)). The kernel guarantees the formal statement, not the intended one. As one 2026 paper puts it, Lean "certifies the theorem the model wrote, not that it wrote the theorem the user meant" ([Zhang et al.](https://arxiv.org/html/2606.31002v3)).

This matters more now because the statement step has been handed to machines too. Statements used to be written slowly by experts, reviewed, and merged into Mathlib. Since 2024, millions of training statements, many benchmark statements, and the statements behind "AI solved X" announcements are machine-written. A prover trained by reinforcement learning against those statements is a search process that will find any statement that is easier than intended (see [[Reward Hacking in Code Benchmarks]] and [[RL Environments and Verifiers]]).

The same gap exists in software: a verifier proves code meets a specification, and if an LLM writes the specification from a docstring, fidelity of that specification is the weak link ([[Loop Invariants and Hoare Logic]]).

## ***Foundations***
---
*Four ideas carry the topic: autoformalization is translation from a language with no formal semantics; validity and faithfulness are separate properties; errors come in "too weak", "too strong" and "vacuous" forms with opposite effects on scores; and plain logical equivalence cannot measure faithfulness.*

### A Compiler With No Source Semantics

A compiler front end parses, resolves names and type-checks; a translation is *correct* if the target program refines the source program's meaning. [[Translation Validation]] and [[Verified Compilers]] make that check formal because both sides have a semantics.

Autoformalization has the same front-end steps (parse the Lean, resolve Mathlib names, elaborate types), but the source is English and LaTeX, which has no formal semantics. So:

- **"It compiles"** is the analogue of "it type-checks". Useful, cheap, and silent about meaning.
- **"It is faithful"** is the analogue of semantic preservation, and it can only be judged by something that understands the source: a mathematician, or a model standing in for one.

Szegedy argued in 2020 that this translation is "a promising path for systems to learn sophisticated, general purpose reasoning", because it would turn the huge informal literature into checkable training data ([Szegedy 2020](https://research.google/pubs/a-promising-path-towards-autoformalization-and-general-artificial-intelligence/)). The catch is that the check at the end is only as good as the translation at the start.

### Valid Is Not Faithful

Write $s$ for the informal statement, $\hat\varphi$ for the generated formal statement, and $\llbracket s \rrbracket$ for the formal proposition a careful expert would write (it is not unique; many encodings are acceptable).

- **Valid:** $\hat\varphi$ parses and elaborates in Lean with the current Mathlib. Machine-checkable.
- **Faithful:** $\hat\varphi \equiv \llbracket s \rrbracket$ for some acceptable reading of $s$. Not machine-checkable, because $\llbracket s \rrbracket$ exists only in someone's head.

In plain words: validity asks "is this a well-formed sentence of Lean?"; faithfulness asks "is it the right sentence?". Zhang et al. recommend that systems "report validity and faithfulness separately" because "compilation systematically overstates semantic success" ([Zhang et al.](https://arxiv.org/html/2606.31002v3)).

### Too Weak, Too Strong, Vacuous

Misformalizations bias results in opposite directions, which is why fixing a benchmark can move scores either way.

| Error | Relation to intent | Effect on a prover's score | Typical cause |
|---|---|---|---|
| Too weak | $\llbracket s \rrbracket \Rightarrow \hat\varphi$ but not back | Inflates: easier theorem gets credited | Dropped conclusion (one direction of an "iff", the equality case), answer hard-coded |
| Too strong | $\hat\varphi \Rightarrow \llbracket s \rrbracket$ but not back | Deflates: true problem becomes unprovable | Dropped hypothesis, wrong domain (ℕ instead of ℤ), Mathlib convention at 0 |
| Vacuous | Hypotheses are contradictory, so $\hat\varphi$ holds for every conclusion | Inflates badly: provable by `exfalso` | Over-constrained hypotheses, wrong minimality condition |
| Unrelated | Different mathematics that happens to compile | Either way | Concept renamed or misread |

Examples from audits: miniF2F's IMO 1983 P6 omits the "determine when equality occurs" part (too weak); a ProofNet exercise from Axler omits finite-dimensionality, which "is essential" (too strong); a CombiBench problem's minimality condition made the hypotheses unsatisfiable, so the goal was "trivially provable in lean with simp" (vacuous) ([Faults audit](https://arxiv.org/html/2606.29493v1)).

### Why Logical Equivalence Is the Wrong Test

The obvious automated check is "prove $\hat\varphi \leftrightarrow \varphi_{\text{ref}}$" against a reference formalization. It fails for a simple reason: any two *true* closed propositions are logically equivalent, since both are equivalent to `True`. A prover strong enough to prove both statements can prove they are equivalent even when they are about unrelated mathematics.

So equivalence checkers deliberately weaken the prover. BEq ("bidirectional extended definitional equivalence") accepts $s_P \sim s_Q$ only if each can be turned into the other by a short script from a restricted tactic set (`apply`, `cases'`, `constructor`, `exact`, `exact?`, `ext`, `have`, `intro`, `intros`, `rw`, `use`), checked by the kernel, in both directions, and the proof must actually use the assumed statement ([Liu et al., ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/d630537fc4402cfa3ebbc7450a0cac91-Paper-Conference.pdf)). Even so, a 2026 study found BEq+ "accepts 94-96% of unrelated but whole-statement logically equivalent pairs", calling whole-statement equivalence "too coarse for translation fidelity" ([Yu et al. 2026](https://arxiv.org/abs/2610.25018)).

## ***How We Got Here***
---
*Autoformalization went from neural machine translation on Mizar (2018) to LLM few-shot translation (2022) to industrial data pipelines feeding RL provers (2024 to 2025). The 2025 to 2026 audits then showed that the statements, not the proofs, were where the errors lived.*

```mermaid
timeline
    title Autoformalization lineage
    2018 : NMT translates LaTeX to Mizar
    2020 : Szegedy frames autoformalization as a path to general reasoning
    2021 : miniF2F cross-system benchmark
    2022 : Wu et al. Codex to Isabelle, 25.3% perfect
    2023 : ProofNet undergraduate benchmark : nl2postcond for code specs
    2024 : DeepSeek-Prover 8M statements : Lean Workbook 57K : AlphaProof IMO silver
    2025 : BEq and Herald at ICLR : AlphaProof in Nature : Formal Conjectures : Gauss strong PNT : miniF2F-v2
    2026 : Gauss sphere packing : MathAtlas : Faults in formal benchmarks : Beyond Compilation : lake comparator in Lean core
```

| When | What | Why it mattered |
|---|---|---|
| 2018 | Wang, Kaliszyk and Urban train neural machine translation on aligned LaTeX and Mizar; best models get 65.73% of statements right ([arXiv](https://arxiv.org/abs/1805.06502v2)) | First neural informal-to-formal translation, on a narrow aligned corpus |
| 2020 | Szegedy's "A Promising Path Towards Autoformalization and General Artificial Intelligence" ([Google Research](https://research.google/pubs/a-promising-path-towards-autoformalization-and-general-artificial-intelligence/)) | Set the research program: translate the literature, then learn from the checker |
| 2021 | miniF2F: Olympiad statements formalized by hand for several proof assistants ([Zheng et al.](https://arxiv.org/abs/2109.00110)) | Became the standard prover benchmark, and later the standard example of statement errors |
| May 2022 | Wu et al.: Codex few-shot translation, 25.3% perfect on competition problems, miniF2F 29.6% to 35.2% with autoformalized training data ([arXiv](https://arxiv.org/abs/2205.12615v1)) | LLMs made the translation work without aligned training data |
| Feb 2023 | ProofNet: 371 undergraduate textbook problems in Lean 3 with informal statements and proofs ([arXiv](https://arxiv.org/abs/2302.12433v1)) | First benchmark aimed at autoformalization itself, not only proving |
| Oct 2023 | nl2postcond: LLM-written postconditions catch 64 historical Defects4J bugs ([Endres et al.](https://arxiv.org/abs/2310.01831v2)) | Same problem for code specifications |
| May 2024 | DeepSeek-Prover: 8 million Lean 4 statements with proofs synthesized from competition problems ([arXiv](https://arxiv.org/abs/2405.14333)) | Autoformalization as a data factory |
| Jun 2024 | Lean Workbook: 57,231 of 327,870 problems pass compile plus back-translation checks; manual sample 93.5% accurate ([arXiv](https://arxiv.org/html/2406.03847v3)) | Iterative pipeline with humans correcting failures each round |
| Jul 2024 | AlphaProof reaches IMO silver; Nature paper (2025) describes training "on millions of auto-formalized problems" ([Google Research](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/)) | The headline formal-math result rests on machine-written statements |
| 2024 to 2025 | BEq and RAutoformalizer ([Liu et al.](https://proceedings.iclr.cc/paper_files/paper/2025/file/d630537fc4402cfa3ebbc7450a0cac91-Paper-Conference.pdf)); Herald's 44k Mathlib pairs ([Gao et al.](https://arxiv.org/html/2410.10878v2)); ProofNet# and BEq+ ([Poiroux et al.](https://arxiv.org/abs/2406.07222)) | Evaluation becomes its own research area |
| 2025 | Math Inc's Gauss formalizes the strong Prime Number Theorem, about 25k lines of Lean, with "targeted human scaffolding" ([Math Inc](https://math-inc.github.io/strongpnt)) | Agents formalize whole theorems, not just problem statements |
| Nov 2025 | miniF2F-Lean Revisited: discrepancies in more than half of miniF2F; over 300 statements fixed in miniF2F-v2 ([arXiv](https://arxiv.org/pdf/2511.03108)) | The benchmark itself was the bottleneck |
| Feb to Mar 2026 | Gauss and a human team complete Lean proofs of Viazovska's 8- and 24-dimensional sphere packing; the 24-dimensional one is 200,000+ lines ([IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification)) | Research-scale autoformalization |
| May to Oct 2026 | MathAtlas (9.8%), Formal Conjectures (291 fixes), Faults audit (4,833 findings), Beyond Compilation (33.8% of compiling outputs unfaithful), Structure-Aware Equivalence (BEq+ 94-96% false accepts); `comparator` merged into Lean 4.35 as `lake comparator` | Statement fidelity becomes the named bottleneck |

## ***How It Works***
---
*A modern autoformalizer is an LLM in a loop with the Lean elaborator, followed by a stack of fidelity filters, each catching some errors and missing others. The parts that can be checked mechanically are cheap; the part that matters is not.*

### The Pipeline

```mermaid
flowchart TD
    S["Informal statement<br/>(problem, textbook theorem, docstring)"] --> R["Retrieve context<br/>Mathlib names, definitions, examples"]
    R --> G["LLM drafts Lean statement<br/>theorem ... := by sorry"]
    G --> E{"Lean elaborates?"}
    E -- "no: error message" --> G
    E -- yes --> F["Fidelity filters<br/>back-translation + NLI, LLM judges,<br/>BEq vs reference, sanity proofs"]
    F -- rejected --> G
    F -- accepted --> H["Human review<br/>(benchmarks, conjectures)"]
    H --> C["Frozen Challenge file"]
    C --> P["Prover writes proof"]
    P --> K["lake comparator / kernels<br/>same statement, allowed axioms"]
    classDef checked fill:#d4edda,stroke:#2e7d32
    classDef unchecked fill:#fff3cd,stroke:#b26a00
    class E,K checked
    class F,H unchecked
```

Green boxes are mechanical and trustworthy; amber boxes are judgment. Everything a benchmark score or an announcement reports is downstream of the amber boxes.

The compile-repair loop is where many errors are born. In Zhang et al.'s ablation, compiler feedback added 49.3 points of compilation but only 27.2 points of faithfulness, so "about 45% of its compilation gain is semantically unfaithful": "compiler-guided repair can produce valid Lean that no longer states the intended theorem" ([Zhang et al.](https://arxiv.org/html/2606.31002v3)). It is the same dynamic as an agent fixing a failing test by weakening the test.

### A Worked Example

*A made-up problem, chosen so every claim can be checked by hand. It shows one faithful statement and three wrong ones that all compile.*

Informal: **"Find all positive integers $n$ such that $n+1$ divides $n^2+1$."**

Math first: $n^2 + 1 = (n+1)(n-1) + 2$, so $n+1 \mid n^2+1$ exactly when $n+1 \mid 2$. For positive $n$ that means $n+1 = 2$, so the answer is $n = 1$.

```lean
-- Faithful: the answer set is exactly {1}, over positive n.
theorem faithful (n : ℕ) (hn : 0 < n) : (n + 1 ∣ n ^ 2 + 1) ↔ n = 1 := by
  sorry

-- Too weak: only checks that the answer works. `decide` proves it;
-- the hard direction (nothing else works) is gone.
theorem too_weak : (1 + 1 ∣ 1 ^ 2 + 1) := by decide

-- Too strong: dropped `0 < n`. At n = 0, 1 ∣ 1 holds but 0 ≠ 1,
-- so this is false and no prover can close it.
theorem too_strong (n : ℕ) : (n + 1 ∣ n ^ 2 + 1) ↔ n = 1 := by
  sorry

-- Vacuous: an over-eager "positive and at most 0" constraint.
-- The hypotheses contradict, so any conclusion follows.
theorem vacuous (n : ℕ) (h1 : 0 < n) (h2 : n ≤ 0) : n = 42 := by
  omega
```

What each does to a benchmark: `too_weak` and `vacuous` are credited as solved with no insight; `too_strong` counts as a failure the prover could never avoid. That is why repairing statements can lower scores (repairing ProofNet's weakened statements lowered pass rates in the Faults audit) or raise them (miniF2F-v2 raised the best pipeline from about 36% to 70%) ([Faults](https://arxiv.org/html/2606.29493v1); [Ospanov et al.](https://arxiv.org/pdf/2511.03108)).

### Library Conventions That Change Meaning

*Mathlib makes many functions total by choosing a junk value, which is convenient for proofs and dangerous for translation: an English statement that silently assumes "nonzero" or "nonnegative" changes meaning when the hypothesis is dropped.*

| Lean / Mathlib convention | Informal reading it breaks | Effect if the hypothesis is dropped |
|---|---|---|
| `ℕ` subtraction truncates: `2 - 5 = 0` | "a − b" as an integer | Identities like $(a-b)+b=a$ become false; inequalities can become trivial |
| Division by zero is `0` (`x / 0 = 0`) | "x / x = 1" | False at `x = 0`; needs `x ≠ 0` |
| Inverse is total: `(0 : ℝ)⁻¹ = 0` | "the inverse of $g$" in a group of matrices | Zhang et al.'s case: a matrix-group statement where Mathlib's total inverse makes $G = \{0\}$ a counterexample ([Zhang et al.](https://arxiv.org/html/2606.31002v3)) |
| `Real.sqrt` of a negative is `0` | "$\sqrt{x}$" only defined for $x \ge 0$ | Equations with square roots gain spurious solutions |
| Type ascription defaults (`autoImplicit`, numeral types) | "integers" vs "naturals" | Domain silently changes; the Faults audit recommends `autoImplicit` off ([Faults](https://arxiv.org/html/2606.29493v1)) |

These are the autoformalization analogue of [[Undefined Behavior and Compiler Semantics]]: the target language gives a definite meaning to cases the source never considered, and the translator must rule them out explicitly.

### Checking Fidelity: Five Imperfect Signals

*No single check works, so pipelines stack several. Each has a known blind spot.*

| Signal | How it works | Blind spot | Evidence |
|---|---|---|---|
| Back-translation + NLI | Translate $\hat\varphi$ back to English, ask a model whether it entails $s$ | Both translations can share the same misreading; NLI models miss quantifier and edge-case changes | Lean Workbook and Herald use it; Herald calls its pipeline "not perfectly accurate" ([Gao et al.](https://arxiv.org/html/2410.10878v2)) |
| LLM judges | Strong models grade $\hat\varphi$ against $s$ | Correlated with the generator; conservative on some, lenient on others | Two-judge rule agreed with human majority on 54/59 (91.5%); LeanScorer 45/59 ([Zhang et al.](https://arxiv.org/html/2606.31002v3)). As auditors of benchmark statements, Sonnet 4.5 reached F1 0.42 and GPT-5.2 0.37, with high recall and low precision ([Faults](https://arxiv.org/html/2606.29493v1)) |
| Equivalence to a reference | BEq / BEq+ prove $\hat\varphi \leftrightarrow \varphi_{\text{ref}}$ with restricted tactics | Needs a reference; restricted tactics still accept unrelated true statements | BEq precision rose to 100.0% on 200 expert-labelled pairs ([Liu et al.](https://proceedings.iclr.cc/paper_files/paper/2025/file/d630537fc4402cfa3ebbc7450a0cac91-Paper-Conference.pdf)); BEq+ accepts 94-96% of unrelated equivalent pairs ([Yu et al.](https://arxiv.org/abs/2610.25018)) |
| Sanity proofs | Try to prove $\hat\varphi$ trivially, prove its negation, or prove the conclusion from the hypotheses alone; a cheap proof is an alarm | Only catches errors that make the statement easy or false | Formal Conjectures finds misformalizations by running AlphaProof on proofs and disproofs and by "trivial proofs or disproofs of easy special cases" ([Formal Conjectures](https://arxiv.org/pdf/2605.13171)); the Faults static checkers certified 398 vacuous, counterexample or unsound-axiom findings ([Faults](https://arxiv.org/html/2606.29493v1)) |
| Test statements for definitions | Every new definition ships with small "test" lemmas (e.g. it holds on a known example, fails on another) | Only as good as the tests; doesn't check the main theorem | Formal Conjectures has 2,144 test and 608 API statements, 36.4% of all its statements ([Formal Conjectures](https://arxiv.org/pdf/2605.13171)) |

Test statements are the unit tests of autoformalization: they turn "is this definition of *perfect set* right?" into checkable facts like "the Cantor set is perfect" and "a single point is not". They borrow directly from [[Compiler Testing and Fuzzing]].

Consistency is a further warning sign. Paraphrasing the same problem changes the output a lot: surface consistency across four frontier models was 19.1-49.5% on ProofNet# and 44.5-55.5% on miniF2F, with most inconsistency from outputs that fail to compile, often because models invent Mathlib names ([Feng et al. 2026](https://arxiv.org/pdf/2604.23135)).

### Autoformalizing Specifications for Code

The same translation turns a docstring into a pre- and postcondition that a verifier ([[Loop Invariants and Hoare Logic]], [[Dependent and Refinement Types]]) or a test oracle can use. nl2postcond measures generated postconditions by *correctness* (they hold on correct code) and *discriminative power* (they fail on wrong code); its postconditions caught 64 real historical Defects4J bugs ([Endres et al.](https://arxiv.org/abs/2310.01831v2)).

Discriminative power is the code-side version of "too weak": a postcondition like `result >= 0` for a sort is correct on every right implementation and useless at catching wrong ones. In verified LLM code generation the model often writes both the specification and the code, which hands it the same opening a prover has with a weakened theorem (see [[Reward Hacking in Code Benchmarks]], [[Program Synthesis]], [[Verified Lifting]]).

## ***Where It Is Now***
---
*As of December 2026, translation is good enough to produce research-scale formalizations with human scaffolding, but every serious project now treats the statement as the thing to audit, and every honest benchmark reports validity and faithfulness separately.*

- **Research-scale formalization works, with humans on the statements.** Gauss's strong PNT (about 25k lines, about 1.1k theorems and definitions) used "targeted human scaffolding and review of key lemmas and strategies" ([Math Inc](https://math-inc.github.io/strongpnt)). The 24-dimensional sphere-packing proof (200,000+ lines, March 2026) built on a human project's blueprint and foundations ([IEEE Spectrum](https://spectrum.ieee.org/ai-proof-verification)).
- **Graduate-level statements are still hard.** On MathAtlas, 52,052 entities from 103 graduate textbooks, the strongest baseline (ReForm 8B) is correct, meaning compiling and faithful, 9.8% of the time ([MathAtlas](https://arxiv.org/pdf/2605.14061)). On 227 graduate statements, one-shot general LLMs were faithful 19.8-27.3% of the time, specialized formalizers 10.1-13.8%, and prover-oriented models 4.6-6.2%: "proof-oriented Lean competence does not transfer to prompt-following, faithful statement formalization" ([Zhang et al.](https://arxiv.org/html/2606.31002v3)).
- **Open-problem collections audit themselves.** Formal Conjectures holds 7,559 Lean statements (1,642 open conjectures) from sources including Erdős problems, OEIS and MathOverflow; it has fixed 291 misformalizations (48.11% "misrepresentation", 35.40% semantic errors), and a post-release audit of one 100-problem set found 14 unfaithful statements, "a 14% lower bound" ([Formal Conjectures](https://arxiv.org/pdf/2605.13171)).
- **Benchmarks are being repaired.** miniF2F-v2 (v2s and v2c variants), ProofNet# and the Faults audit's checker suite exist because the originals were wrong in places ([Ospanov et al.](https://arxiv.org/pdf/2511.03108); [Poiroux et al.](https://arxiv.org/abs/2406.07222); [Faults](https://arxiv.org/html/2606.29493v1)). The Faults recommendations: `proof_wanted` for open statements, `autoImplicit` off, no axioms in problem files, `#print axioms`, no `native_decide`, pinned versions, and `comparator` (see [[Reward Hacking in Code Benchmarks]]).
- **Statement freezing is now tooling.** `comparator`, merged into Lean 4.35 as `lake comparator` and `lake check`, checks that a solution proves exactly the frozen Challenge statement with permitted axioms only ([comparator](https://raw.githubusercontent.com/leanprover/comparator/master/README.md)). It freezes the statement; it cannot tell you the statement is right.
- **Practitioner checklists.** A November 2026 essay by Robert Joseph George proposes freezing statements, running Comparator, allowing no extra axioms, independent reading, trying to break statements, and recording reviews; it collects cases where announced results proved weaker statements than claimed ([George 2026](https://www.robertj1.com/ai4science/getting-the-statement-right/)).

## ***Trade-offs & Open Problems***
---
*The core difficulty is that the reference for faithfulness lives in human understanding, so every automated check is a proxy, and proxies get optimized against. The practical question is how to spend scarce expert attention where it catches the most.*

- **No ground truth.** Several encodings of one informal statement can be acceptable; BEq certified only 47.9% of pairs of accepted outputs with different encodings as equivalent, versus 49/49 with identical encodings ([Zhang et al.](https://arxiv.org/html/2606.31002v3)). Any reference-based metric punishes valid diversity.
- **Coarse vs brittle equivalence.** Full logical equivalence accepts unrelated true statements; restricted-tactic equivalence rejects legitimate reformulations. Structure-aware equivalence is the 2026 attempt at a middle ground ([Yu et al.](https://arxiv.org/abs/2610.25018)).
- **Judges share the generator's blind spots.** LLM judges and back-translators are trained on similar data to the formalizer. Zhang et al. use LLM judging "only after human calibration"; the Faults audit's best LLM triage had precision 0.30 ([Faults](https://arxiv.org/html/2606.29493v1)).
- **Repair loops trade meaning for validity.** Compiler feedback is the biggest single lever for compilation and the biggest single source of unfaithful-but-compiling output ([Zhang et al.](https://arxiv.org/html/2606.31002v3)). Early stopping and semantic audits during repair are open design questions.
- **Training data poisoning.** Provers trained on millions of autoformalized statements learn from whatever share is too weak or vacuous. Nobody publishes the faithfulness rate of those corpora at scale; Lean Workbook's 93.5% manual sample is one of the few numbers ([Lean Workbook](https://arxiv.org/html/2406.03847v3)).
- **Definitions are harder than theorems.** A wrong definition makes every theorem about it unfaithful at once. Test and API statements help ([Formal Conjectures](https://arxiv.org/pdf/2605.13171)), but research mathematics introduces new definitions faster than anyone can test them.
- **Claims outrun statements.** Announcements say "proved conjecture X" when the Lean says something narrower. Reviewing the frozen statement, in public, before the proof exists is the cultural fix; it is not yet universal ([George 2026](https://www.robertj1.com/ai4science/getting-the-statement-right/)).
- **Specifications for code.** For programs there is often no informal statement precise enough to formalize at all; the docstring is the spec gap. Discriminative-power testing against mutants and known bugs is the best current signal ([Endres et al.](https://arxiv.org/abs/2310.01831v2)).

## ***Resources***
---
*Papers that define the field, the audits that measured its errors, and the tools that freeze and check statements.*

**Foundations and lineage**
- [First Experiments with Neural Translation of Informal to Formal Mathematics](https://arxiv.org/abs/1805.06502v2): Wang, Kaliszyk & Urban, 2018. LaTeX to Mizar.
- [A Promising Path Towards Autoformalization and General Artificial Intelligence](https://research.google/pubs/a-promising-path-towards-autoformalization-and-general-artificial-intelligence/): Szegedy, 2020.
- [miniF2F](https://arxiv.org/abs/2109.00110): Zheng, Han & Polu, 2021.
- [Autoformalization with Large Language Models](https://arxiv.org/abs/2205.12615v1): Wu et al., NeurIPS 2022.
- [ProofNet](https://arxiv.org/abs/2302.12433v1): Azerbayev et al., 2023.

**Pipelines and datasets**
- [DeepSeek-Prover](https://arxiv.org/abs/2405.14333): 8M synthetic Lean statements, 2024.
- [Lean Workbook](https://arxiv.org/html/2406.03847v3): iterative autoformalization with human correction, 2024.
- [Herald](https://arxiv.org/html/2410.10878v2): annotated Mathlib pairs and a translator, ICLR 2025.
- [AlphaProof (Nature 2025)](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/): RL on millions of autoformalized problems.
- [Gauss: strong PNT](https://math-inc.github.io/strongpnt) and [IEEE Spectrum on sphere packing](https://spectrum.ieee.org/ai-proof-verification).

**Measuring fidelity**
- [Rethinking and Improving Autoformalization (BEq)](https://proceedings.iclr.cc/paper_files/paper/2025/file/d630537fc4402cfa3ebbc7450a0cac91-Paper-Conference.pdf): Liu et al., ICLR 2025.
- [Reliable Evaluation and Benchmarks for Statement Autoformalization](https://arxiv.org/abs/2406.07222): BEq+, ProofNet#, RLM25.
- [Beyond Compilation](https://arxiv.org/html/2606.31002v3): Zhang et al., 2026. Validity vs faithfulness.
- [Structure-Aware Equivalence for Evaluating Autoformalized Statements](https://arxiv.org/abs/2610.25018): Yu et al., Oct 2026.
- [Characterizing Paraphrase-Induced Failures in Lean 4 Autoformalization](https://arxiv.org/pdf/2604.23135): Feng et al., 2026.
- [MathAtlas](https://arxiv.org/pdf/2605.14061): Patel et al., May 2026.

**Audits and practice**
- [miniF2F-Lean Revisited](https://arxiv.org/pdf/2511.03108): Ospanov, Farnia & Yousefzadeh, Nov 2025.
- [Faults in Our Formal Benchmarking](https://arxiv.org/html/2606.29493v1): Ammanamanchi, Bhat & Biderman, Jun 2026.
- [Formal Conjectures](https://arxiv.org/pdf/2605.13171): Google DeepMind and collaborators, 2026.
- [comparator](https://raw.githubusercontent.com/leanprover/comparator/master/README.md): Lean's statement and axiom checker, now `lake comparator`.
- [Getting the (In)formal Statement Right](https://www.robertj1.com/ai4science/getting-the-statement-right/): George, Nov 2026.

**Specifications for code**
- [Can LLMs Transform Natural Language Intent into Formal Method Postconditions?](https://arxiv.org/abs/2310.01831v2): Endres et al., nl2postcond.

## ***Related Notes***
---
*Notes on the checker side of formal proof, on the specification gap in code, and on the RL systems that consume autoformalized statements.*

- [[Proof Assistant Kernels]] — The other half of trust: kernels, independent checkers and `comparator`.
- [[Reward Hacking in Code Benchmarks]] — Misformalized statements as one of four ways provers get credit they did not earn.
- [[Dependent and Refinement Types]] — The type theory Lean statements are written in, and `native_decide`.
- [[Loop Invariants and Hoare Logic]] — The specification gap when LLMs write specs for verified code.
- [[Translation Validation]] — Checking each translation's output; possible for compilers, not for English sources.
- [[Verified Compilers]] — Semantic preservation, which autoformalization cannot state formally.
- [[Mechanized Language Specifications]] — Formalizing a language standard, the same fidelity problem for semantics.
- [[Undefined Behavior and Compiler Semantics]] — Target languages giving meaning to cases the source never considered.
- [[Compiler Testing and Fuzzing]] — Test statements for definitions borrow from test-oracle thinking.
- [[Program Synthesis]] — Synthesis from specifications that may themselves be machine-written.
- [[Hammers and Premise Selection]] — One-click proof search for the formalized statement, now often called by language-model provers.
- [[Verified Lifting]] — Lifting code to specifications, checked by proof or test.
- [[Grammar-Constrained Decoding]] — Making LLM output syntactically valid; validity, not faithfulness.
- [[RL Environments and Verifiers]] — Verifier errors as reward-hacking surface; autoformalized statements are a verifier input.
- [[RL for Reasoning]] — RL with verifiable rewards, the training regime that consumes these statements.
- [[Synthetic Data]] — Autoformalization as a synthetic-data pipeline for provers.
- [[Reasoning Models]] — Informal versus formal routes to olympiad results.
- [[Formal Methods in Practice]] — Specification correctness in industrial verification.
