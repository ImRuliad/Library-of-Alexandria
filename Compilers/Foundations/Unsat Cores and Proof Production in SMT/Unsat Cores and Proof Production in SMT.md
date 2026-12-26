---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - proofs
  - unsat-cores
  - z3
  - cvc5
status: complete
sources:
  - https://arxiv.org/pdf/1401.3878
  - https://theory.stanford.edu/~nikolaj/programmingz3.html
  - https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html
  - https://cvc5.github.io/docs/latest/options.html
  - https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html
  - https://cvc5.github.io/docs/latest/proofs/proofs.html
  - https://cvc5.github.io/docs/latest/proofs/output_cpc.html
  - https://cvc5.github.io/docs/latest/proofs/output_alethe.html
  - https://github.com/cvc5/cvc5/blob/main/NEWS.md
  - https://github.com/cvc5/cvc5/releases/
  - https://github.com/cvc5/ethos
  - https://theory.stanford.edu/~barrett/pubs/BRK+22-abstract.html
  - https://par.nsf.gov/servlets/purl/10388056
  - https://cacm.acm.org/article/generating-and-exploiting-automated-reasoning-proof-certificates
  - https://microsoft.github.io/z3guide/programming/Proof%20Logs
  - https://z3prover.github.io/slides/proofs.html
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://github.com/Z3Prover/z3/releases/tag/z3-5.3.1
  - https://arxiv.org/pdf/2107.02354
  - https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19
  - https://github.com/ufmg-smite/carcara
  - https://ufmg-smite.github.io/carcara/print.html
  - https://ultimate.informatik.uni-freiburg.de/smtinterpol/proof-format.html
  - https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf
  - https://arxiv.org/pdf/1612.02353
  - https://arxiv.org/pdf/2505.15796
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html
  - https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html
  - https://www21.in.tum.de/~boehmes/fast_proof_rec.html
  - https://hal.archives-ouvertes.fr/hal-00639130
  - https://members.loria.fr/PFontaine//Besson1.pdf
  - https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf
  - https://smt-comp.github.io/2022/proof-track.html
  - https://smt-comp.github.io/2023/proof-track.html
  - https://smt-comp.github.io/2025/rules.pdf
  - https://smt-comp.github.io/2026/rules.pdf
  - https://arxiv.org/html/2603.06931v1
  - https://dafny.org/blog/2023/10/27/proof-dependencies/
  - https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html
  - https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf
  - https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content
created: 2026-12-20
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cores, Assumptions and Named Assertions|Cores, Assumptions and Named Assertions]]
    - [[#Proofs: Resolution, RUP and Theory Certificates|Proofs: Resolution, RUP and Theory Certificates]]
    - [[#Granularity, Holes and Trust Steps|Granularity, Holes and Trust Steps]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Ways to Get a Core|Two Ways to Get a Core]]
    - [[#Worked Example: Where a Core Comes From|Worked Example: Where a Core Comes From]]
    - [[#Why Cores Aren't Minimal|Why Cores Aren't Minimal]]
    - [[#Cores Beyond Assertions: Lemmas, Instances, Difficulty and Timeouts|Cores Beyond Assertions: Lemmas, Instances, Difficulty and Timeouts]]
    - [[#cvc5: Lazy Proof Production and CPC|cvc5: Lazy Proof Production and CPC]]
    - [[#Z3: From Proof Terms to Clausal Proof Logs|Z3: From Proof Terms to Clausal Proof Logs]]
    - [[#Alethe, RESOLUTE and eDRAT|Alethe, RESOLUTE and eDRAT]]
    - [[#Worked Example: The Same Refutation as a Proof|Worked Example: The Same Refutation as a Proof]]
    - [[#Checking Proofs: Ethos, Logos, Carcara and Proof Assistants|Checking Proofs: Ethos, Logos, Carcara and Proof Assistants]]
    - [[#How Verifiers Reuse Cores|How Verifiers Reuse Cores]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*When an SMT solver says "unsat", it can back the answer two ways: an unsat core (which of your assertions it used) and a proof (every step from those assertions to false). Cores are cheap, everywhere and not minimal; proofs are costly, still split across formats, and in 2026 finally checkable by small independent tools, including ones proven sound in Lean.*

- **Unsat cores.** With `:produce-unsat-cores`, `(get-unsat-core)` returns names of assertions that are already unsatisfiable together. Solvers get them either from **assumption literals** (each assertion guarded by a fresh Boolean, the final conflict says which guards mattered; Yices and Z3) or by **walking a proof** back to its leaves (CVC3, MathSAT) ([Cimatti, Griggio, Sebastiani](https://arxiv.org/pdf/1401.3878)). Neither aims for minimality, and Z3's guide says so plainly: "By default solvers do not return minimal cores" ([Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html)). Minimizing them is the subject of [[Minimal Unsatisfiable Subsets and Correction Sets]].
- **Proofs.** SMT-LIB defines `(get-proof)` but its response is just an s-expression: the format is unspecified ([SMT-LIB 2.7](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf)). So each solver family has its own: cvc5's **CPC** (checked by Ethos or the Lean-verified Logos) plus a translation to **Alethe** (checked by Carcara, reconstructed in Isabelle), Z3's clausal **proof logs** (`assume`/`infer`/`del` with hints such as `farkas` and `inst`), SMTInterpol's **RESOLUTE**, and research formats such as **eDRAT**.
- **Why it matters for compilers and verifiers.** Cores tell Dafny which assumptions a proof used, let F* replay a query with only the facts it needed, and give Shake and Axolocl their oracle for pruning context ([[Proof Stability in Auto-Active Verifiers]]). Proofs let a proof assistant trust an SMT answer without trusting the solver ([[Proof Assistant Kernels]], [[Kernel-Checked SMT Proofs in Proof Assistants]]).
- **As of December 2026**, cvc5 1.4.0 (September 17) added Logos as a CPC checker and 1.4.1 (September 25) removed LFSC output entirely ([cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md)); Z3 5.3.0 and 5.3.1 (5.3.1 on October 15) added native Boolean proof certificates, Lean reconstruction for QF_UF and QF_LRA, and an F*/Pulse proof checker ([Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). SMT-COMP 2026 has an Unsat-Core Track but no proof track ([rules](https://smt-comp.github.io/2026/rules.pdf)).

---

## ***The Problem***

---

*"unsat" is the answer that verifiers, translation validators and synthesizers most often rely on, because it means "the bad case can't happen". It is also the answer with nothing to show for itself: a "sat" comes with a model you can evaluate, an "unsat" comes with nothing unless the solver is asked for more.*

A compiler or verifier that hands an SMT solver a query is usually asking "can this go wrong?". [[Translation Validation]] asks whether the optimized program can differ from the original; a Dafny or F* verification condition asks whether a postcondition can fail; [[Program Synthesis]] asks whether a candidate has a counterexample. "unsat" means "no", and the tool then ships the optimization, accepts the proof or returns the program.

Two different follow-up questions come out of that answer:

| Question | Who asks it | What answers it |
|---|---|---|
| *Which of my facts did you actually need?* | Verifiers pruning context, IDEs showing redundant assumptions, debuggers blaming constraints, core-guided [[MaxSAT Algorithms]] | An **unsat core** |
| *Why should I believe you?* | Proof assistants, certifying compilers, auditors, anyone worried about solver bugs | A **proof** (a certificate checked by something smaller than the solver) |

The second question is not academic. Solvers are large and change often; a checker can be "a few thousand lines of code", which is why separating proof finding from proof checking makes it "possible to provide strong correctness guarantees for an automated reasoner without having to trust the tool at all" ([CACM, Generating and Exploiting Automated Reasoning Proof Certificates](https://cacm.acm.org/article/generating-and-exploiting-automated-reasoning-proof-certificates)). When Carcara checked 39,229 veriT proofs, 378 failed, from incorrect quantifier simplification and AC normalization steps that were reported to the veriT developers ([Andreotti, Lachnitt, Barbosa, TACAS 2023](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19)).

The first question has a quieter cost. The core a solver returns is *an* unsatisfiable subset, not the smallest one, and in queries with quantifiers it names asserted formulas but not which instances mattered. Tools that treat a core as "exactly what the proof needed" inherit both gaps.

---

## ***Foundations***

---

*Three ideas carry the rest of the note: how a core is named and returned, what a proof step must contain to be checkable, and how coarse a step may be before the checker has to do real work.*

### Cores, Assumptions and Named Assertions

---

*SMT-LIB gives two interfaces for "which inputs mattered": named assertions with `get-unsat-core`, and assumptions with `check-sat-assuming` and `get-unsat-assumptions`.*

Given a set of assertions $F = \{a_1, \dots, a_n\}$ with $\bigwedge F$ unsatisfiable, an **unsat core** is any $C \subseteq F$ with $\bigwedge C$ unsatisfiable. A **minimal** core (MUS) has no unsatisfiable proper subset; a **minimum** core is a smallest one.

$$
C \subseteq F,\quad \textstyle\bigwedge C \models \bot \qquad\text{(core)}\qquad\qquad \forall c \in C:\ \textstyle\bigwedge (C \setminus \{c\}) \not\models \bot \qquad\text{(minimal)}
$$

*In words: a core is any part of the input that is already contradictory; a minimal core is one where every member is needed.*

In SMT-LIB the user marks assertions with `:named` and turns on `:produce-unsat-cores`; the response to `(get-unsat-core)` is a list of symbols, the names ([SMT-LIB 2.7, Figure 3.10](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf)). Unnamed assertions are not reported unless the solver is told to (cvc5's `print-cores-full` prints "all formulas regardless of whether they are named" ([man page](https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html))). The second interface, `check-sat-assuming`, checks the context "under an additional number of assumptions", and `get-unsat-assumptions` "returns the subset of input assumptions used by the solver"; version 2.7 lets assumptions be arbitrary Boolean terms ([SMT-LIB 2.7](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf)). Incremental tools prefer assumptions because nothing has to be popped to try a different subset.

### Proofs: Resolution, RUP and Theory Certificates

---

*An SMT proof is a propositional refutation stitched to theory lemmas. The Boolean part is classic resolution; each theory lemma needs its own certificate, such as Farkas coefficients for linear arithmetic.*

A [[CDCL SAT Solving#Inside an SMT Solver|CDCL(T)]] solver works on the Boolean skeleton of the formula and asks theory solvers for lemmas: clauses that are valid in the theory, like $\neg(x > 5) \vee \neg(x < 3)$. Its refutation therefore has two kinds of step.

**Boolean steps.** The basic rule is resolution:

$$
\frac{C \vee \ell \qquad D \vee \neg\ell}{C \vee D}
$$

*In words: if one clause needs $\ell$ and another needs $\neg\ell$, at least one of the rest must hold.* SAT solvers log only the clauses they learn and let the checker rediscover the resolutions. A clause $C$ has the **reverse unit propagation** (RUP) property for a clause set $F$ when

$$
F \wedge \neg C \;\vdash_{\mathrm{UP}}\; \bot
$$

*In words: assume every literal of $C$ is false, run unit propagation, and you hit a conflict.* [[Clausal Proof Checking for SAT|DRAT]] is the standard SAT format of clause additions and deletions built on this idea, and it extends the older DRUP ([Hitarth, Codel, Lachnitt, Dutertre, FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)); LRAT adds hints naming the clauses each step uses so a formally verified checker can run fast ([Cruz-Filipe et al., CADE 2017](https://arxiv.org/pdf/1612.02353)). DRAT's stronger RAT rule is unsound once theories are involved: a clause can be RAT and still make a theory-satisfiable formula unsatisfiable, so SMT extensions allow only RUP ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)).

**Theory steps.** Each lemma needs a reason. For linear real arithmetic the standard certificate is Farkas' lemma: if constraints $a_i \cdot x \le b_i$ and nonnegative multipliers $\lambda_i$ satisfy

$$
\sum_i \lambda_i a_i = 0 \qquad\text{and}\qquad \sum_i \lambda_i b_i < 0,
$$

*then adding up the constraints with those weights gives $0 \le$ (something negative), so they cannot all hold.* The simplex solver already has these multipliers when it finds a conflict (worked through in [[Linear Arithmetic in SMT Solvers]]), which is why Bjørner lists "Farkas certificates extracted from dual simplex" as a proof source ([Proofs for SMT, Dagstuhl 2022](https://z3prover.github.io/slides/proofs.html)). Equality reasoning is justified by congruence-closure steps (reflexivity, symmetry, transitivity, congruence), and quantifier reasoning by instantiation steps that name the binding.

### Granularity, Holes and Trust Steps

---

*How much a single step is allowed to claim is the central design choice: coarse steps are cheap for the solver and expensive for the checker; fine steps are the opposite.*

- **Fine-grained** steps are each checkable by a syntactic match or a tiny computation. They make proofs large and slow to produce.
- **Coarse-grained** steps say "this clause follows by linear arithmetic" (Alethe's `lia_generic`) or "by rewriting" and leave the checker to search. Carcara does not check `lia_generic` at all, because it is "NP-hard to check" in general ([Carcara docs](https://ufmg-smite.github.io/carcara/print.html)).
- **Holes and trust steps** are steps the proof admits it hasn't justified. Carcara reports a proof with holes as **holey** rather than valid; Ethos reports a CPC proof that uses a trust step as **incomplete** ([Carcara docs](https://ufmg-smite.github.io/carcara/print.html); [cvc5 CPC docs](https://cvc5.github.io/docs/latest/proofs/output_cpc.html)).

cvc5 makes granularity a setting. `proof-granularity` runs from `macro` ("Allow macros. Do not improve the granularity of proofs.") through `rewrite`, `theory-rewrite`, `dsl-rewrite` and `dsl-rewrite-strict` ([cvc5 options](https://cvc5.github.io/docs/latest/options.html)); since cvc5 1.3.0 the default for proofs is `dsl-rewrite` ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md)). Z3's newer proof core states the opposite preference outright: "Preference towards coarse-grained inferences" with an "Integrated self-checker" ([Bjørner, 2022](https://z3prover.github.io/slides/proofs.html)).

---

## ***How We Got Here***

---

*Proof production began as an add-on for connecting solvers to proof assistants, kept breaking because it was an optional code path, and was rebuilt around 2022 in both cvc5 and Z3. The last four years were spent on independent checkers.*

```mermaid
timeline
    title Unsat cores and proofs in SMT
    2007 : Small cores by lemma lifting (Cimatti, Griggio, Sebastiani, SAT)
    2008 : Z3 proof terms (de Moura and Bjørner)
    2010 : Isabelle reconstructs Z3 proofs (Böhme and Weber, ITP)
    2011 : SMTCoq (CPP) : veriT proof format proposal (PxTP)
    2017 : LRAT verified SAT proof checking (CADE)
    2021 : Alethe named as a generic SMT proof format
    2022 : cvc5 flexible proof production (IJCAR) : Z3 clausal RUP(T) proof logs (4.11.2, 4.12) : SMT-COMP proof exhibition track begins
    2023 : Carcara checker and elaborator (TACAS)
    2024 : eDRAT coarse clausal SMT proofs (FMCAD) : Shake uses cores to prune verifier context
    2025 : lean-smt reconstructs cvc5 proofs in Lean (CAV) : cvc5 in Isabelle smt via Alethe (ITP)
    2026 : Nonlinear calculus formalized in Lean (CPP) : cvc5 1.4 adds Logos, drops LFSC : Z3 5.3 Lean reconstruction
```

**Proof terms for proof assistants (2008 to 2011).** Z3's original proofs were expressions with "many built-in proof term constructors" that were extracted to Isabelle, HOL4 and interpolation tools, but the format "does not parse back" and proofs were "optional code paths" that "weave many places. Forget to weave and proofs go poof" ([Bjørner, 2022](https://z3prover.github.io/slides/proofs.html)). Böhme and Weber reconstructed Z3 proofs in Isabelle/HOL with LCF-style checking ([ITP 2010](https://www21.in.tum.de/~boehmes/fast_proof_rec.html)); SMTCoq took the other route of a certified checker inside Coq ([Armand et al., CPP 2011](https://hal.archives-ouvertes.fr/hal-00639130)). veriT's authors proposed a flexible proof format at PxTP 2011 ([Besson, Fontaine, Théry](https://members.loria.fr/PFontaine//Besson1.pdf)), the ancestor of Alethe.

**Cores as a by-product (2000s to 2010s).** Cimatti, Griggio and Sebastiani surveyed how solvers of the time produced cores: CVC3 and MathSAT by walking a resolution proof, Yices and Z3 by assumption literals, and noted that none tried to make cores small. Their **lemma lifting** stored the theory lemmas learned during search, ran an off-the-shelf propositional core extractor on the Boolean skeleton plus those lemmas, then dropped the lemmas from the result; on 561 SMT-LIB problems, CVCLite's cores had a median size 1.16 times theirs ([arXiv 1401.3878](https://arxiv.org/pdf/1401.3878)).

**The 2022 rebuild.** cvc5's proof module was designed so that overhead stays at most linear in solving time, checking is polynomial and simpler than solving, and components are rarely disabled when proofs are on ([cvc5, TACAS 2022](https://par.nsf.gov/servlets/purl/10388056)); the IJCAR 2022 paper reports detailed proofs "for most solving components", including ones "no solver had previously supported" ([Barbosa et al., IJCAR 2022](https://theory.stanford.edu/~barrett/pubs/BRK+22-abstract.html)). Z3 moved its new core to a clausal log in SMT-LIB syntax (4.11.2), then added a clause-logging API and proof checking and trimming options (4.12.0, 4.12.3) ([Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). Alethe was written up as a generic format at PxTP 2021, with veriT as its basis and cvc5 next to produce it natively ([Schurr, Barbosa, Fleury, Fontaine](https://arxiv.org/pdf/2107.02354)).

**Independent checking (2022 to 2026).** From 2022 SMT-COMP ran a new, non-competitive Proof Exhibition Track in which each team submitted a solver plus a checker for its own format, judged by an expert panel, with soundness "a central judging criterion" ([2022](https://smt-comp.github.io/2022/proof-track.html) and [2023](https://smt-comp.github.io/2023/proof-track.html) track pages); the 2025 and 2026 rules list no proof track ([2025](https://smt-comp.github.io/2025/rules.pdf), [2026](https://smt-comp.github.io/2026/rules.pdf)). Carcara (2023) gave Alethe a standalone checker, Ethos does the same for cvc5's CPC, and by 2025 to 2026 both Isabelle and Lean could replay cvc5 proofs in their kernels.

---

## ***How It Works***

---

*First cores (two ways to extract them, a worked example, why they come out non-minimal, and the extra "cores" cvc5 can report), then proofs (cvc5, Z3, the shared formats, a hand-written proof of the example), then checking, then how verifiers use cores in practice.*

### Two Ways to Get a Core

---

*Either guard each assertion with a fresh literal and read the answer off the final conflict, or record a proof and collect its leaves.*

| | Assumption-based | Proof-based |
|---|---|---|
| Idea | Replace each named $a_i$ by $s_i \rightarrow a_i$ with fresh $s_i$; solve assuming all $s_i$; the final conflict clause over the $s_i$ names the core | Record how each learned clause was derived; trace the empty clause back to input clauses |
| Who (historically) | Yices, Z3 | CVC3, MathSAT |
| Cost | Extra literals; no proof storage | Proof storage for the whole run |
| Source | [Cimatti, Griggio, Sebastiani](https://arxiv.org/pdf/1401.3878) | same |

The assumption trick is the same selector-variable encoding used for MUS enumeration ([[Minimal Unsatisfiable Subsets and Correction Sets]]). cvc5 supports both: since 1.0 it has core modes "based on the new proof infrastructure and on SAT assumptions", and its option text says that "unless otherwise specified, cores will be produced using SAT solving" ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md); [options](https://cvc5.github.io/docs/latest/options.html)). The mode is picked with the experts-only `--unsat-cores-mode` ([man page](https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html)).

On a proof DAG, the proof-based core is simply the set of input assumptions reachable from the root:

$$
\mathrm{core}(\pi) = \{\, a \in F \;:\; a \text{ is a leaf of } \pi \text{ reachable from the final step} \,\}
$$

*In words: whatever the proof actually cites is the core; anything the solver asserted but never used drops out.* That is also what Z3's `solver.proof.trim=true` does to a proof log: it keeps only the assumptions needed for the final step ([Z3 guide, Proof Logs](https://microsoft.github.io/z3guide/programming/Proof%20Logs)).

### Worked Example: Where a Core Comes From

---

*Worked by hand (no solver could be installed for this run): a five-line query with two different reasons for unsat, and how the order of propagation decides which one the solver reports.*

```smt2
(set-option :produce-unsat-cores true)
(declare-const x Int)
(declare-const p Bool)
(assert (! (> x 5)          :named a1))
(assert (! (=> p (< x 3))   :named a2))
(assert (! p                :named a3))
(assert (! (< x 0)          :named a4))
(check-sat)        ; unsat
(get-unsat-core)
```

There are two minimal cores: $\{a_1, a_4\}$ ($x > 5$ and $x < 0$) and $\{a_1, a_2, a_3\}$ ($p$ forces $x < 3$, which clashes with $x > 5$). With assumption literals $s_1..s_4$, suppose the solver asserts them in order:

| Step | Trail | Reason recorded |
|---|---|---|
| 1 | $s_1$, so $x > 5$ | assumption |
| 2 | $s_2$ activates $\neg p \vee x < 3$ | assumption |
| 3 | $s_3$, so $p$ | assumption |
| 4 | $x < 3$ | unit propagation from step 2 clause and $p$ |
| 5 | conflict: $x > 5 \wedge x < 3$ | arithmetic lemma $\neg(x>5) \vee \neg(x<3)$ |

Conflict analysis resolves the lemma against the reasons for its literals until only assumption literals remain: $\neg s_1 \vee \neg s_2 \vee \neg s_3$. So the core is `(a1 a2 a3)`. The solver never reached $s_4$, so the smaller core `(a1 a4)` is not found. Assert in a different order, or let a decision heuristic touch $x < 0$ first, and the answer becomes `(a1 a4)`. Both answers are correct; neither is promised.

This is why minimization is a separate pass, and why a minimization pass does not guarantee the *smallest* core: cvc5's `minimal-unsat-cores` is greedy and "locally minimal" but "not guaranteed to be globally minimal" ([cvc5 blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html)), and here `(a1 a2 a3)` is already locally minimal.

### Why Cores Aren't Minimal

---

*The solver's goal is to reach "unsat" fast, and every shortcut it takes (learned clauses, theory explanations, preprocessing) can drag extra assertions into the dependency set.*

- **Search order picks the core.** As above, the first conflict found wins.
- **Learned clauses carry history.** A clause learned earlier depends on whatever assertions were used to derive it; if a later conflict uses that clause, those assertions join the core even when another derivation would have avoided them. Cimatti et al. show an assumption-based core keeping a clause only because its selector appears in the final conflict ([arXiv 1401.3878](https://arxiv.org/pdf/1401.3878)).
- **Theory explanations are not minimal either.** A theory solver explains a conflict with a set of literals that suffices, not the smallest set.
- **Preprocessing blurs provenance.** Z3 warns that its core minimization "is not guaranteed to take effect" when tactics preprocess the formula ([Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html)).

Competitions reward small cores directly: SMT-COMP's Unsat-Core Track scores a correct answer by "the reduction in the number of named assertions", gives no points for a core no validation solver can confirm, and validates a core only when more of the sound validation solvers answer unsat than sat ([2025 rules, sections 5.4 and 7.1.4](https://smt-comp.github.io/2025/rules.pdf)). The same track runs in 2026 ([2026 rules](https://smt-comp.github.io/2026/rules.pdf)).

Options that try harder, as of late 2026:

| Solver | Option | What it promises |
|---|---|---|
| Z3 | `smt.core.minimize=true`, `sat.core.minimize=true` (since 4.5.0) | Minimization, but may not apply after preprocessing tactics ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md); [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html)) |
| cvc5 | `--minimal-unsat-cores` (experts only) | "if an unsat core is produced, it is reduced to a minimal unsat core" ([man page](https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html)); greedy, locally minimal ([blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html)) |
| cvc5 | `--check-unsat-cores` | "after UNSAT/VALID, produce and check an unsat core (expensive)" ([options](https://cvc5.github.io/docs/latest/options.html)) |

### Cores Beyond Assertions: Lemmas, Instances, Difficulty and Timeouts

---

*A list of assertion names hides the reasoning that mattered most in verification queries: theory lemmas and quantifier instances. cvc5 exposes several "core-like" views to close that gap.*

| Command (cvc5) | Needs | Returns | Source |
|---|---|---|---|
| `(get-unsat-core-lemmas)` / `getUnsatCoreLemmas` (1.1.0) | `produce-proofs` | Theory lemmas used in the refutation, e.g. `(or (not (>= x 3)) (>= x 0))` | [blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html); [NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md) |
| `dump-instantiations` | | Quantifier instantiations used | [blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html) |
| `(get-difficulty)` | `produce-difficulty` | A number per assertion; higher means it likely contributed more to runtime (by default tracks clause activity); works after any answer | same |
| `(get-timeout-core)` (experimental, 1.0.6) | | Assertions likely responsible for a *timeout*, e.g. `unknown ( hard )`; a variant takes assumptions (1.1.0) | same; [NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md) |

Why this matters: in a quantified verification query the core says that the heap axiom was used, but not that it was instantiated 9,000 times or which single instance closed the proof. That is the gap Axolocl fills with "lurking axioms" and Cazamariposas fills with instance counts ([[Proof Stability in Auto-Active Verifiers]]; [[SMT Quantifier Instantiation and Triggers]]). eDRAT's evaluation gives a sense of how much a core prunes even in quantifier-free logics: only about 1/8 of QF_LRA theory lemmas and about 1/2 of QF_UF theory lemmas appear in the core of the Boolean proof ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)).

### cvc5: Lazy Proof Production and CPC

---

*cvc5 builds proofs modularly and lazily inside the solver, in its own calculus (CPC), then translates them to external formats. Since September 2026 those formats are CPC and Alethe, plus DOT for pictures.*

The design ([IJCAR 2022](https://theory.stanford.edu/~barrett/pubs/BRK+22-abstract.html); [TACAS 2022](https://par.nsf.gov/servlets/purl/10388056); [CACM](https://cacm.acm.org/article/generating-and-exploiting-automated-reasoning-proof-certificates)):

- Every module (preprocessing, clausifier, SAT engine, theory solvers, rewriters) produces proof fragments; errors are checked as each proof node is created.
- **Lazy** production: a component can record "this was derived by rewriting" and have the step expanded only if the final proof needs it, so work spent on lemmas that never reach the refutation is avoided. Macro steps cut overhead further.
- Proofs live in an internal representation, are post-processed for a target, then printed. The API exposes proof objects and the rule enums (`ProofRule`, `ProofRewriteRule`) ([cvc5 proof docs](https://cvc5.github.io/docs/latest/proofs/proofs.html)).
- The CACM article counts what this meant for strings alone: about 20,000 lines in the string solver, 72 string-specific inference rules and 183 string rewrite rules, plus 34 preprocessing passes now covered.

**CPC (Cooperating Proof Calculus)** is the native format, "designed to faithfully represent cvc5's internal reasoning", formalized as a signature in the **Eunoia** logical framework and checked by **Ethos**, a C++ checker ([CPC docs](https://cvc5.github.io/docs/latest/proofs/output_cpc.html)). To produce it:

```bash
cvc5 --dump-proofs --proof-format-mode=cpc --proof-granularity=dsl-rewrite problem.smt2
```

Format history, from [NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md) and [releases](https://github.com/cvc5/cvc5/releases/):

| Version (date) | Change |
|---|---|
| 1.0 | Preliminary translations to LFSC and Alethe |
| 1.1.0 | AletheLF (ALF) format added and made default |
| 1.2.0 | Default format renamed CPC; `--proof-format=cpc` on by default |
| 1.3.0 (June 2025) | "significantly increased coverage" of CPC; `safe-mode` build guards features without "full proof and model support"; default granularity `dsl-rewrite` |
| 1.3.4 (May 2026) | Full proof support with CaDiCaL as SAT back end; Alethe gets "full translation for CPC fragment for logics in AUFNIRA" |
| 1.4.0 (Sep 17, 2026) | Logos added as a CPC checker (Ethos still recommended); CPC proofs always end with a `step` |
| 1.4.1 (Sep 25, 2026) | LFSC output and `--proof-format-mode=lfsc` removed; CPC checkable by Ethos 0.2.5 |

`safe-mode` is the user-facing side of proof coverage: `safe` disallows expert options and theories, more than one regular option, and features without full proof support ([options](https://cvc5.github.io/docs/latest/options.html)). The trade is plain: restrict yourself to what cvc5 can prove, and every "unsat" can come with a certificate.

### Z3: From Proof Terms to Clausal Proof Logs

---

*Z3's new core logs every inference as a clause with an optional hint, checks most hints with small built-in checkers, and falls back to SMT solving for the rest. In 2026 it began emitting certificates that Lean replays.*

The log format ([Z3 guide](https://microsoft.github.io/z3guide/programming/Proof%20Logs)) extends SMT-LIB with three commands:

- `(assume clause)`: a clause entailed by the input;
- `(infer clause hint)`: a derived clause and its justification;
- `(del clause)`: remove a clause.

Hints include `tseitin`, `euf` (equality reasoning), `inst` (an instantiation with the binding given), `farkas`, `bound`, `implied-eq`, plus the generic `rup` (checked by unit propagation, potentially costly) and `smt` (a theory tautology). The log works with the core enabled by `sat.euf=true`, and the guide recommends `tactic.default_tactic=smt` so other tactics don't switch solvers:

```bash
z3 problem.smt2 sat.euf=true tactic.default_tactic=smt \
   solver.proof.log=proof.smt2 solver.proof.check=true
```

With checking on, Z3 prints a tally such as `(proofs +tseitin 60 +alldiff 8 +euf 3 +rup 5 +inst 6 -quant 3 -inst 2)`: `+` counts were self-validated by a cheap checker, `-` counts needed a call to SMT solving (some quantifier-elimination instantiations are not plain substitutions) ([Z3 guide](https://microsoft.github.io/z3guide/programming/Proof%20Logs)). `Z3_solver_register_on_clause` (the `OnClause` callback in Python) streams the same inferences to a program as they happen.

In October 2026 the 5.3 line went further ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md); [5.3.1 release](https://github.com/Z3Prover/z3/releases/tag/z3-5.3.1)):

- **5.3.0:** "native Boolean proof certificates and Lean reconstruction for QF_LRA and QF_UF", with long refutations outlined "into bounded Lean lemmas for scalable proof replay".
- **5.3.1 (October 15, 2026):** an F*/Pulse proof checker with "scoped proof-DAG checking, memoization, verified Boolean normalization"; unsupported steps are kept "as explicit unverified obligations"; Lean reconstruction extended to QF_UF and QF_LRA refutations from the legacy proof object; arithmetic coefficients recorded "for exact replay".

### Alethe, RESOLUTE and eDRAT

---

*Three other points in the design space: a shared natural-deduction format meant for proof assistants, a minimal resolution-only format, and a coarse clausal format that reuses SAT tooling.*

| Format | Producers | Style | Checker | Notes |
|---|---|---|---|---|
| **Alethe** | veriT; cvc5 (translation from CPC) | `assume`, `step` with clause `(cl ...)`, `:rule`, `:premises`, `:args`; `anchor` subproofs for binders; coarse or fine steps | Carcara; Isabelle `smt`; SMTCoq | cvc5's Alethe covers UF, linear arithmetic, bit-vectors and parts of strings ([cvc5 Alethe docs](https://cvc5.github.io/docs/latest/proofs/output_alethe.html); [Alethe, PxTP 2021](https://arxiv.org/pdf/2107.02354)) |
| **RESOLUTE** | SMTInterpol | Binary resolution is "the only inference rule"; leaves are assumptions and fixed logical and theory axioms (e.g. `farkas`, `cong`, array and datatype axioms); an `oracle` rule accepted with a warning; no deletion | SMTInterpol's checker | Docs updated February 2026 ([RESOLUTE](https://ultimate.informatik.uni-freiburg.de/smtinterpol/proof-format.html)) |
| **eDRAT** | instrumented cvc5 1.1.1 (research) | DRAT plus term definitions, assertion clauses and theory-lemma clauses; RUP only | VALIDO: DRAT-trim checks the Boolean part and extracts a core, then theory checkers (QF_LRA, QF_UF; validator proved sound in Lean) check only core lemmas | Under 10% generation overhead vs 2x to 17x for other cvc5 formats; checking 3x faster than LFSC and 15x faster than ALF on QF_LRA, 80x and 120x on QF_UF ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)) |

eDRAT is where cores and proofs meet: the checker computes an unsat core of the Boolean proof *first* and then only bothers to check the theory lemmas inside it.

### Worked Example: The Same Refutation as a Proof

---

*Hand-written (not solver output) in Alethe syntax as shown in cvc5's and Carcara's docs: the core `(a1 a2 a3)` from the earlier example turned into a checkable derivation. Rule arguments can differ between Alethe versions.*

```lisp
(assume a1 (> x 5))
(assume a2 (=> p (< x 3)))
(assume a3 p)
(step t1 (cl (not p) (< x 3)) :rule implies :premises (a2))
(step t2 (cl (< x 3)) :rule resolution :premises (t1 a3))
(step t3 (cl (not (> x 5)) (not (< x 3))) :rule la_generic :args (1 1))
(step t4 (cl) :rule resolution :premises (a1 t2 t3))
```

Reading it:

- **t1** turns the implication into a clause.
- **t2** resolves away $p$ using `a3`.
- **t3** is the theory lemma. Its justification is a Farkas combination with weights 1 and 1: $x > 5$ and $-x > -3$ add up to $0 > 2$, which is false. A checker verifies that arithmetic; it does not search.
- **t4** derives the empty clause `(cl)`, the refutation.

Notice that `a4` never appears. A proof-based core of this proof is exactly `{a1, a2, a3}`, the leaves it cites.

Carcara's elaborator would make t2 and t4 more explicit for a strict checker: its `local` pass "finds the pivots omitted from `resolution` steps and adds them as `:args`", each pivot a term plus its polarity in the left clause ([Carcara docs](https://ufmg-smite.github.io/carcara/print.html)). For t2 that would read `:args (p false)`, since $p$ occurs negated in t1. The check itself is one command: `carcara check example.smt2.alethe example.smt2` ([Carcara](https://github.com/ufmg-smite/carcara)).

The same refutation as a Z3 proof log is shorter and leaves more to the checker. Schematic, hand-written, not Z3's exact text:

```lisp
(assume (> x 5))
(assume (or (not p) (< x 3)))   ; after Tseitin
(assume p)
(infer (or (not (> x 5)) (not (< x 3))) farkas-hint)  ; theory lemma, self-checked
(infer rup)                     ; empty clause: unit propagation finds the conflict
```

The difference in one line: Alethe writes the resolution steps down; Z3's log asserts that unit propagation will find them.

### Checking Proofs: Ethos, Logos, Carcara and Proof Assistants

---

*Checkers differ in what they trust: a fast C++ or Rust program, a checker whose soundness is itself proved, or a proof assistant's kernel. More trust removed means fewer rules supported and slower checks.*

```mermaid
flowchart LR
    Q["SMT query<br/>(named assertions)"] --> C5["cvc5"]
    Q --> Z["Z3 (sat.euf core)"]
    Q --> V["veriT"]
    C5 -->|CPC| E["Ethos<br/>(C++, Eunoia signature)"]
    C5 -->|CPC| L["Logos<br/>(Lean, proved sound)"]
    C5 -->|CPC| LS["lean-smt<br/>(Lean kernel replay)"]
    C5 -->|Alethe| CA["Carcara<br/>(Rust; check, elaborate, slice)"]
    V -->|Alethe| CA
    C5 -->|Alethe| I["Isabelle smt<br/>(kernel replay)"]
    V -->|Alethe| I
    Z -->|proof log| ZS["Z3 self-check<br/>(+ / - tallies)"]
    Z -->|5.3 certificates| ZL["Lean replay<br/>(QF_UF, QF_LRA)"]
    Z -->|5.3.1| FP["F*/Pulse checker"]
    CA -->|elaborated| I
```

| Checker | Trusted base | Status as documented | Source |
|---|---|---|---|
| **Ethos** | C++ checker plus the Eunoia signature; checks that steps follow the rules, not that the rules are sound | Recommended CPC checker; verdict "correct", or "incomplete" with trust steps | [Ethos](https://github.com/cvc5/ethos); [CPC docs](https://cvc5.github.io/docs/latest/proofs/output_cpc.html) |
| **Logos** | Lean; its soundness is proven against a formalization of SMT-LIB semantics | Same syntax as Ethos, no Eunoia signatures; covers the fragment of cvc5's safe builds; may say "incomplete" outside its proven scope | [CPC docs](https://cvc5.github.io/docs/latest/proofs/output_cpc.html) |
| **Carcara** | Rust checker | Verdicts valid / invalid / holey; parallel checking; elaboration fills holes using an external solver's Alethe proofs; `slice` extracts one step and its premises | [docs](https://ufmg-smite.github.io/carcara/print.html) |
| **Isabelle `smt`** | Isabelle kernel | Replays Z3 and veriT proofs, and cvc5 Alethe proofs after the ITP 2025 work; `check_smt` makes Isabelle an independent checker | [ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html) |
| **lean-smt** | Lean kernel | Replays CPC proofs; about 200 of more than 662 CPC rules supported; unsupported steps left as goals | [CAV 2025](https://arxiv.org/pdf/2505.15796) |

Numbers that show the trade:

- **Carcara vs solving.** On 39,229 veriT proofs, checking was faster than solving for 81.61% of them ([TACAS 2023](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19)).
- **Ethos vs lean-smt.** On 24,817 SMT-LIB problems in supported fragments, Ethos verified 98% of the cvc5 proofs it received and lean-smt 71%; lean-smt "stays within an order of magnitude of Ethos for most benchmarks" ([lean-smt](https://arxiv.org/pdf/2505.15796)).
- **Isabelle.** At 1,024 facts, Isabelle reconstructed 2,906 of 2,924 cvc5 proofs and 2,560 of 2,607 veriT proofs, but cvc5 proofs took longer (average 1,303 ms vs 334 ms) ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html)).

The proof-assistant side of this table is the subject of [[Kernel-Checked SMT Proofs in Proof Assistants]].

### How Verifiers Reuse Cores

---

*Verifiers use cores more than proofs: to tell users which assumptions mattered, to replay a query with only what it needed, and to prune the context of later queries. Each use inherits the core's non-minimality and its blindness to quantifier instances.*

| Tool | What it does with the core | Caveat | Source |
|---|---|---|---|
| **Dafny proof dependencies** (v4.4, 2023) | Warns about redundant or contradictory assumptions from Z3 unsat cores | About 30% extra verification time; cores "not guaranteed to be minimal" | [Dafny blog](https://dafny.org/blog/2023/10/27/proof-dependencies/) |
| **F\* hints** | `--record_hints` saves each query's core; `--use_hints` replays it with a pruned context | Replay can fail; hints can mask performance problems | [F\* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html) |
| **Shake** (FMCAD 2024) | Oracle mode prunes axioms beyond a distance taken from a previous version's core | Core-only queries kept 99.5% of stable queries stable | [Shake](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf) |
| **Axolocl** (CAV 2025) | Keeps each assertion's core plus "lurking axioms" that only create triggering terms | Needs the instantiation graph, because the core alone misses them | [Axolocl](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content) |

The details of all four are in [[Proof Stability in Auto-Active Verifiers]] and [[Minimal Unsatisfiable Subsets and Correction Sets]]. Elsewhere in the vault, cores drive core-guided [[MaxSAT Algorithms]], [[Type Error Localization]], [[SAT-Based Design Debugging]] and Rosette's `debug` in [[Program Synthesis]].

---

## ***Where It Is Now***

---

*As of December 2026: cvc5 has consolidated on CPC with a Lean-verified checker, Z3 has started emitting certificates that Lean and F\* replay, and the community still has several formats and no proof track at SMT-COMP.*

- **cvc5 1.4.x (September to October 2026).** 1.4.0 (September 17) added Logos; 1.4.1 (September 25) removed LFSC, leaving CPC, Alethe and DOT; 1.4.2 followed on October 8. Each release pins the Ethos version that checks its CPC proofs (0.2.5 for 1.4.1) ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md); [releases](https://github.com/cvc5/cvc5/releases/)). The man page for 1.3.2 still lists `--unsat-cores-mode`, `--minimal-unsat-cores` and `--print-cores-full` as the core controls ([man page](https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html)).
- **Z3 5.3 (October 2026).** Native Boolean certificates, Lean reconstruction for QF_UF and QF_LRA, and an F*/Pulse proof checker that marks unsupported steps as unverified obligations ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). F* and EverParse moved their default solver to Z3 5.3.0 the same month (see [[Proof Stability in Auto-Active Verifiers]]).
- **Coverage pushed into harder theories.** A CPP 2026 paper formalized in Lean the calculus cvc5 uses for incremental linearization (nonlinear real arithmetic with transcendental functions) and extended lean-smt to replay those proofs ([Mascarenhas et al., CPP 2026](https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html)).
- **Proof export as a sanity check for new solvers.** LLM2SMT, a QF_UF solver written entirely by Claude Code, exports Lean proofs for unsat answers; 285 instances were certified, with no erroneous proofs, and most failures were `grind` failures or timeouts ([Janota and Olšák, 2026](https://arxiv.org/html/2603.06931v1)). Proofs let you trust a solver whose code humans barely inspected.
- **Competitions.** SMT-COMP 2026 keeps the Unsat-Core Track, where a core counts only if more validation solvers say unsat than say sat, and has no proof track ([2026 rules](https://smt-comp.github.io/2026/rules.pdf)).
- **Formats remain plural.** CPC, Alethe, Z3 proof logs, RESOLUTE (docs updated February 2026) and research formats like eDRAT coexist, and SMT-LIB 2.7 (March 2026) still types the proof response as a bare s-expression ([SMT-LIB 2.7](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf)).

---

## ***Trade-offs & Open Problems***

---

*Every gain in trust costs speed, coverage or both. The live questions are how coarse a step may be, who checks the checker's rules, and how to make cores say what verifiers actually want to know.*

| Tension | One side | Other side |
|---|---|---|
| **Granularity** | Coarse steps (Z3 hints, `lia_generic`, eDRAT) are cheap to emit: eDRAT under 10% overhead | Fine steps (CPC at `dsl-rewrite`, elaborated Alethe) are cheap to check; other cvc5 formats cost 2x to 17x ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)) |
| **Trusted base** | Ethos and Carcara are fast and cover most rules, but Ethos trusts the signature's rules | Logos and kernel replay prove the rules sound but cover a fragment (lean-smt: about 30% of CPC rules) |
| **Coverage vs features** | `safe-mode` keeps every answer certifiable | It forbids expert options and features that lack proof support |
| **Core quality** | Raw cores are free with assumption literals | Minimal cores cost extra solver calls; minimum cores are harder still ([[Minimal Unsatisfiable Subsets and Correction Sets]]) |
| **Reconstruction cost** | cvc5 solves more Sledgehammer goals than veriT | Its proofs replay about 4x slower in Isabelle (1,303 ms vs 334 ms average) |

Open problems:

- **Quantifiers in cores.** A core names a quantified axiom, not the instance that mattered. Verifiers patch this with instantiation traces (Axolocl, Cazamariposas) and cvc5 with `dump-instantiations`, but there is no standard "instance core".
- **Standardization.** SMT-LIB leaves `get-proof` unspecified; the Alethe authors themselves offered it as a basis for discussion rather than "a standard format a priori" ([PxTP 2021](https://arxiv.org/pdf/2107.02354)). Bjørner's 2022 slides ask whether the formats can be aligned ([slides](https://z3prover.github.io/slides/proofs.html)).
- **Holes.** Rewrites and arithmetic steps that a checker can't verify cheaply are left as holes or trust steps; Carcara fills `lia_generic` holes by asking another solver for an Alethe proof, but in its 2023 evaluation 82 of 248 elaborated proofs still contained `lia_generic` steps afterward ([TACAS 2023](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19)).
- **Cores for timeouts.** The interesting failures in verification are timeouts, not unsat. cvc5's timeout cores and difficulty scores are experimental, and computing a timeout core "can itself be slow" ([cvc5 blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html)).
- **Proof size.** Fine-grained proofs of large verification queries are big enough that parsing is "oftentimes a bottleneck" for Carcara even with parallel checking ([Carcara docs](https://ufmg-smite.github.io/carcara/print.html)).

---

## ***Resources***

---

*Primary papers first, then solver documentation, then 2026 releases.*

**Papers**

- Cimatti, Griggio, Sebastiani, [Computing Small Unsatisfiable Cores in Satisfiability Modulo Theories](https://arxiv.org/pdf/1401.3878) (journal version of a SAT 2007 paper): proof-based vs assumption-based cores, lemma lifting.
- Barbosa et al., [Flexible Proof Production in an Industrial-Strength SMT Solver](https://theory.stanford.edu/~barrett/pubs/BRK+22-abstract.html), IJCAR 2022.
- Barbosa et al., [cvc5: A Versatile and Industrial-Strength SMT Solver](https://par.nsf.gov/servlets/purl/10388056), TACAS 2022 (proof design principles).
- [Generating and Exploiting Automated Reasoning Proof Certificates](https://cacm.acm.org/article/generating-and-exploiting-automated-reasoning-proof-certificates), Communications of the ACM.
- Schurr, Barbosa, Fleury, Fontaine, [Alethe: Towards a Generic SMT Proof Format](https://arxiv.org/pdf/2107.02354), PxTP 2021.
- Besson, Fontaine, Théry, [A Flexible Proof Format for SMT: a Proposal](https://members.loria.fr/PFontaine//Besson1.pdf), PxTP 2011.
- Andreotti, Lachnitt, Barbosa, [Carcara: An Efficient Proof Checker and Elaborator for SMT Proofs in the Alethe Format](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19), TACAS 2023.
- Hitarth, Codel, Lachnitt, Dutertre, [Extending DRAT to SMT](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf), FMCAD 2024.
- Cruz-Filipe, Heule, Hunt, Kaufmann, Schneider-Kamp, [Efficient Certified RAT Verification](https://arxiv.org/pdf/1612.02353), CADE 2017 (LRAT).
- Mohamed et al., [lean-smt: An SMT tactic for discharging proof goals in Lean](https://arxiv.org/pdf/2505.15796), CAV 2025.
- Lachnitt et al., [Improving the SMT Proof Reconstruction Pipeline in Isabelle/HOL](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html), ITP 2025.
- Mascarenhas et al., [Formalization of a Proof Calculus for Incremental Linearization](https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html), CPP 2026.
- Böhme, Weber, [Fast LCF-Style Proof Reconstruction for Z3](https://www21.in.tum.de/~boehmes/fast_proof_rec.html), ITP 2010.
- Armand et al., [A Modular Integration of SAT/SMT Solvers to Coq through Proof Witnesses](https://hal.archives-ouvertes.fr/hal-00639130), CPP 2011 (SMTCoq).
- Janota, Olšák, [LLM2SMT: Building an SMT Solver with Zero Human-Written Code](https://arxiv.org/html/2603.06931v1), 2026.

**Solver and checker documentation**

- cvc5: [proof production](https://cvc5.github.io/docs/latest/proofs/proofs.html), [CPC](https://cvc5.github.io/docs/latest/proofs/output_cpc.html), [Alethe](https://cvc5.github.io/docs/latest/proofs/output_alethe.html), [options](https://cvc5.github.io/docs/latest/options.html), [Interfaces for understanding cvc5 (blog, April 2024)](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html), [man page (1.3.2)](https://dyn.manpages.debian.org/testing/cvc5/cvc5.1.en.html), [Ethos](https://github.com/cvc5/ethos).
- Z3: [Proof Logs guide](https://microsoft.github.io/z3guide/programming/Proof%20Logs), [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html) (cores), Bjørner, [Proofs for SMT (Dagstuhl, October 2022)](https://z3prover.github.io/slides/proofs.html).
- [Carcara repository](https://github.com/ufmg-smite/carcara) and [manual](https://ufmg-smite.github.io/carcara/print.html).
- SMTInterpol, [RESOLUTE proof format](https://ultimate.informatik.uni-freiburg.de/smtinterpol/proof-format.html).
- [SMT-LIB 2.7 reference (March 2026)](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2026-03-27.pdf).
- SMT-COMP: [2023 Proof Exhibition Track](https://smt-comp.github.io/2023/proof-track.html), [2025 rules](https://smt-comp.github.io/2025/rules.pdf), [2026 rules](https://smt-comp.github.io/2026/rules.pdf).

**Current state (2026)**

- [cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md) and [releases](https://github.com/cvc5/cvc5/releases/) (1.4.0 to 1.4.2, September to October 2026).
- [Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md) and [z3-5.3.1 release](https://github.com/Z3Prover/z3/releases/tag/z3-5.3.1) (October 15, 2026).

**Verifier uses of cores**

- [Dafny proof dependencies (October 2023)](https://dafny.org/blog/2023/10/27/proof-dependencies/); [F\* book on hints](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html); [Shake](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf); [Axolocl](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content).

---

## ***Related Notes***

---

*Where cores get minimized, where proofs get replayed, and the verification tools that consume both.*

- [[CDCL SAT Solving]]: the Boolean search whose learned clauses make up most of a proof.
- [[Superposition and Saturation Theorem Proving]]: proofs from first-order provers, where every inference step is recorded.
- [[Bit-Vector Solving and Bit-Blasting]]: proofs for the theory that is mostly solved by SAT.
- [[Nonlinear Arithmetic in SMT Solvers]]: which nonlinear lemmas have checkable proofs and which don't.
- [[Linear Arithmetic in SMT Solvers]]: where Farkas certificates come from, and why integer lemmas are harder to certify than real ones.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: turning a solver's core into a minimal or minimum one; MUS/MCS duality and enumeration.
- [[Proof Stability in Auto-Active Verifiers]]: cores as the relevance oracle behind Shake, Axolocl and F\* hints.
- [[SMT Quantifier Instantiation and Triggers]]: the instances a core doesn't show.
- [[Clausal Proof Checking for SAT]]: the pure-SAT side: DRUP, DRAT, LRAT, backward checking, verified checkers, and why only RUP survives in SMT.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: Isabelle, Lean and Coq replaying solver proofs in a small kernel.
- [[Hammers and Premise Selection]]: the tools that use a core as the fact list for a one-line proof, and choose what the solver sees first.
- [[Proof Assistant Kernels]]: what a small trusted kernel is and why replaying into one removes the solver from the trusted base.
- [[Effectively Propositional Logic and Decidable Fragments]]: fragments where cores and proofs stay finite and simple.
- [[Craig Interpolation in Synthesis and Verification]]: interpolants computed from refutation proofs.
- [[MaxSAT Algorithms]]: core-guided optimization built on repeated core extraction.
- [[Presburger Arithmetic and Quantifier Elimination]]: the quantifier-elimination steps that Z3's proof checker has to hand back to the solver.
- [[Translation Validation]] and [[Verified Compilers]]: compiler correctness arguments that end in an SMT "unsat".
- [[Pseudo-Boolean Proof Logging]]: the 0/1-inequality counterpart, for counting, symmetry and optimization.
- [[Program Synthesis]], [[Type Error Localization]] and [[SAT-Based Design Debugging]]: tools that explain failures with cores.
- [[Loop Invariants and Hoare Logic]] and [[Dependent and Refinement Types]]: where the verification conditions come from.
- [[Formal Methods in Practice]]: industrial use of the solvers and verifiers named here.
- [[Proof Complexity for Solver Builders]]: how short an SMT proof can be, depending on the theory and on new atoms.
