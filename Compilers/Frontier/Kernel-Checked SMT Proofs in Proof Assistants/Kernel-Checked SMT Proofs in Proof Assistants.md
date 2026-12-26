---
tags:
  - compilers
  - frontier
  - verification
  - smt
  - proof-assistants
  - isabelle
  - lean
  - rocq
  - proof-reconstruction
status: complete
sources:
  - https://www21.in.tum.de/~boehmes/fast_proof_rec.html
  - https://hal.archives-ouvertes.fr/hal-00639130
  - https://arxiv.org/pdf/1606.05947
  - https://smtcoq.github.io
  - https://rocq-prover.org/p/coq-smtcoq
  - https://github.com/smtcoq/sniper
  - https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf
  - https://www.isabelle.in.tum.de/dist/library/Doc/Sledgehammer/sledgehammer.pdf
  - https://isabelle.in.tum.de/repos/isabelle/file/tip/src/HOL/Tools/SMT/smt_config.ML
  - https://cvc5.github.io/blog/2024/03/15/isabelle-reconstruction.html
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html
  - https://arxiv.org/pdf/2505.15796
  - https://arxiv.org/pdf/2505.14929
  - https://arxiv.org/pdf/2601.14495
  - https://cmu-l3.github.io/lean-hammer
  - https://leodemoura.github.io/files/grind.pdf
  - https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html
  - https://api.crossref.org/works/10.1145%2F3763167
  - https://lean-lang.org/doc/reference/4.36.0-rc2/releases/v4.35.0/
  - https://reservoir.lean-lang.org/@input-output-hk/Blaster
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://github.com/cvc5/cvc5/blob/main/NEWS.md
  - https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html
  - https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19
  - https://verse-lab.org/papers/veil-dafny26.pdf
  - https://arxiv.org/html/2512.20486v1
  - https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/Isabelle2026/doc/NEWS.html
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Ways to Use a Solver from a Proof Assistant|Four Ways to Use a Solver from a Proof Assistant]]
    - [[#The Translation Gap|The Translation Gap]]
    - [[#Hammers: Premise Selection, Solve, Reconstruct|Hammers: Premise Selection, Solve, Reconstruct]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Isabelle: Sledgehammer and the smt Method|Isabelle: Sledgehammer and the smt Method]]
    - [[#Worked Example: One Goal Through Isabelle's smt|Worked Example: One Goal Through Isabelle's smt]]
    - [[#Lean: lean-smt and Lean-auto|Lean: lean-smt and Lean-auto]]
    - [[#Rocq: SMTCoq's Certified Checker|Rocq: SMTCoq's Certified Checker]]
    - [[#Lean's bv_decide: A Verified LRAT Checker in Core|Lean's bv_decide: A Verified LRAT Checker in Core]]
    - [[#Hint-Based Reconstruction: Keep the Facts, Drop the Solver|Hint-Based Reconstruction: Keep the Facts, Drop the Solver]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A proof assistant can use an SMT solver without trusting it by making the solver hand back a proof and checking that proof in its own small kernel. Isabelle has done this since 2010, Rocq does it with a checker proved correct once, and Lean caught up in 2025 to 2026. The price is replay time and coverage gaps; the payoff is that a solver bug can no longer prove something false.*

- **The idea.** Translate the goal to SMT-LIB, ask the solver for "unsat" plus a proof, then rebuild that proof as a theorem the kernel accepts ([[Proof Assistant Kernels]]). The solver becomes an untrusted search engine; only the kernel (and, in some designs, a compiler) stays trusted.
- **Three working styles.** *LCF-style replay* turns each proof step into kernel inferences (Isabelle's `smt` method with Z3, veriT and cvc5; Lean's lean-smt with cvc5). *Certified checking by reflection* runs a checker that was proved sound once, inside the logic (SMTCoq in Rocq; Lean's `bv_decide` for bit-vectors via SAT). *Hint-based reconstruction* keeps only the facts the solver used and re-proves the goal with native automation, so no solver is needed at check time (Sledgehammer's `metis` proofs, the 2026 `querysmt` tactic for Lean).
- **What it costs.** Replay is often slower than solving: Isabelle reconstructed cvc5 proofs in 1,303 ms on average against 334 ms for veriT's ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html)); Veil reports Lean's kernel check of reconstructed SMT proofs "at a 3-5x performance penalty" ([Dafny 2026](https://verse-lab.org/papers/veil-dafny26.pdf)). lean-smt replays about 30% of cvc5's 662 CPC rules, and unsupported steps come back as goals for the user ([lean-smt](https://arxiv.org/pdf/2505.15796)).
- **Why compiler people care.** Auto-active verifiers (Dafny, Verus, F*) trust Z3 and suffer from [[Proof Stability in Auto-Active Verifiers|proof instability]]; [[Translation Validation]] and [[Verified Compilers]] increasingly land in Lean or Isabelle. Kernel-checked SMT is the bridge: SMT-level automation with proof-assistant-level trust.
- **As of December 2026**, Isabelle reconstructs veriT, Z3 and cvc5 proofs; lean-smt replays cvc5 proofs, including the linearization rules for nonlinear arithmetic ([CPP 2026](https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html)); Z3 5.3 emits Lean-replayable certificates for QF_UF and QF_LRA and ships an F*/Pulse checker ([Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)); and the Z3-backed Lean tactic Blaster still closes goals with `admit` because it "does not perform proof reconstruction right now" ([Blaster](https://reservoir.lean-lang.org/@input-output-hk/Blaster)).

---

## ***The Problem***

---

*Interactive proof assistants are trustworthy and slow to use; SMT solvers are fast and large. Using one inside the other naively drags the solver's whole codebase into the trusted base, which defeats the point of having a small kernel.*

A proof assistant's guarantee is that every theorem passed through a small kernel. An SMT solver is hundreds of thousands of lines of C++ that is tuned constantly and has bugs. Solvers do get things wrong: when Carcara checked 39,229 veriT proofs, 378 failed, from incorrect quantifier simplification and AC normalization steps ([TACAS 2023](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19)). If a proof assistant simply accepts "unsat" as a theorem, one such bug proves `False`, and from `False` anything follows.

So there are two goals pulling against each other:

| Goal | Wants | Example cost of getting it wrong |
|---|---|---|
| **Automation** | Discharge arithmetic, equality and case-split goals in seconds, without the user writing a proof | Users spend hours on goals a solver closes instantly |
| **Trust** | Nothing outside the kernel can make a false theorem true | A solver bug, or a bug in the goal translation, silently admits a false lemma |

Auto-active verifiers choose automation: Dafny, Verus and F* send verification conditions to Z3 and trust its answer ([[Loop Invariants and Hoare Logic]], [[Dependent and Refinement Types]]). Proof assistants choose trust. Kernel-checked SMT proofs try to get both, and the whole engineering story is about the price of the second half: how big the replay is, how many solver rules it covers, and whether the solver must be present every time the proof is checked.

---

## ***Foundations***

---

*Three ideas carry the rest of the note: the four ways a solver can be wired in, the translation from a rich logic into SMT-LIB, and the "hammer" pipeline that wraps it all in premise selection.*

### Four Ways to Use a Solver from a Proof Assistant

---

*The options form a ladder: trust the solver outright, replay its proof step by step, check its proof with a verified program, or use its answer only as a hint for native automation.*

| Style | What the kernel sees | Trusted beyond the kernel | Examples |
|---|---|---|---|
| **Oracle** | An axiom-like theorem tagged as coming from outside | Solver and translation | Blaster closes valid goals with `admit` ([Blaster](https://reservoir.lean-lang.org/@input-output-hk/Blaster)); Lean-auto "will generate a warning to indicate that Lean-auto trusts the ATPs' output" for provers it can't reconstruct ([Lean-auto](https://arxiv.org/pdf/2505.14929)); Isabelle's SMT setup has an `smt_oracle` switch ([smt_config.ML](https://isabelle.in.tum.de/repos/isabelle/file/tip/src/HOL/Tools/SMT/smt_config.ML)) |
| **LCF-style replay** | Ordinary inferences, one or more per solver step | Nothing | Isabelle and HOL4 replaying Z3 ([Böhme and Weber](https://www21.in.tum.de/~boehmes/fast_proof_rec.html)); Isabelle replaying veriT and cvc5 Alethe proofs; lean-smt replaying cvc5's CPC |
| **Certified checker (reflection)** | One application of a soundness theorem, plus a kernel computation that runs the checker on the certificate | The kernel's evaluator, or the compiler if the check is compiled | SMTCoq in Rocq ([Armand et al.](https://hal.archives-ouvertes.fr/hal-00639130)); Lean's `bv_decide` LRAT checker ([Lean docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html)) |
| **Hint-based reconstruction** | A proof found by native automation, guided by facts the solver used | Nothing | Sledgehammer's one-line `metis` proofs ([manual](https://www.isabelle.in.tum.de/dist/library/Doc/Sledgehammer/sledgehammer.pdf)); `querysmt` ([Clune, Barbosa, Avigad, 2026](https://arxiv.org/pdf/2601.14495)) |

The *LCF approach* is what makes replay safe: theorems are an abstract type that only kernel rules can construct, so a reconstruction tactic can be as clever and buggy as it likes; the worst it can do is fail ([[Proof Assistant Kernels]]). *Reflection* inverts the cost: prove once that a checker function is sound,

$$
\forall F\ c.\quad \mathsf{check}(F, c) = \mathsf{true} \;\Rightarrow\; \neg\,\llbracket F \rrbracket
$$

*In words: if the checker accepts certificate $c$ for formula $F$, then $F$ really is unsatisfiable. Each use then costs one kernel evaluation of `check` instead of thousands of separate inferences.*

### The Translation Gap

---

*Before any proof comes back, the goal has to go out. Proof assistants speak higher-order logic or dependent type theory; SMT-LIB speaks many-sorted first-order logic. Every step of that translation must itself be justified, or it becomes a new hole.*

What has to be removed or encoded, using Lean-auto's pipeline as the clearest published account ([Lean-auto](https://arxiv.org/pdf/2505.14929); [lean-smt](https://arxiv.org/pdf/2505.15796)):

- **Polymorphism and universes.** Lean-auto monomorphizes: it instantiates polymorphic lemmas at the types the goal uses. The authors chose it over encodings because encodings "tend to produce much larger outputs"; monomorphization is sound but incomplete.
- **Type classes.** Instances are replaced by explicit values, so a `Group` goal becomes declarations of the operations plus the group axioms as hypotheses.
- **Lambdas and higher-order terms.** Abstracted away so the result is first-order.
- **Lean's own types.** lean-smt's SMT-specific step rewrites `Prop`, `Nat`, `Rat` and `Iff` into SMT-LIB-friendly forms, e.g. a natural number becomes an integer with a non-negativity fact; `querysmt` adds a similar `Nat`-to-`Int` translation ([2026](https://arxiv.org/pdf/2601.14495)).
- **Empty types.** SMT-LIB assumes every sort is inhabited; Lean does not. lean-smt's reconstruction fails if a step needs non-emptiness that Lean cannot get from a type class instance ([lean-smt](https://arxiv.org/pdf/2505.15796)).

Both preprocessing stages in lean-smt "produce proofs", so the translation is checked, not trusted. Isabelle's `smt` method does the same in the other direction: it negates the goal, encodes it in first-order logic without lambdas, calls the solver, and converts the solver's terms back before replay ([Schurr, Fleury, Desharnais](https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf)).

### Hammers: Premise Selection, Solve, Reconstruct

---

*A "hammer" is the user-facing wrapper: pick a few hundred relevant library facts, send them with the goal to several provers in parallel, and turn whatever succeeds into a short proof script the kernel accepts. The full story is in [[Hammers and Premise Selection]].*

Isabelle's Sledgehammer is the model. Its relevance filter picks lemmas from the loaded libraries (MePo by shared constants, MaSh by machine learning; "The MeSh filter combines MePo and MaSh. This is the default."), runs a subset of CVC4, E, SPASS, Vampire, veriT, Z3 and Zipperposition in parallel, and returns a one-line proof that it has *preplayed* (tried in Isabelle, by default for up to 1 second) ([Sledgehammer manual](https://www.isabelle.in.tum.de/dist/library/Doc/Sledgehammer/sledgehammer.pdf)). The proof is either `metis` with the facts the prover used, whose inferences go "through the kernel" and are "correct by construction", or `smt` with the same facts, which re-runs a solver and replays its proof.

Lean's equivalent, LeanHammer, "selects relevant premises, translates them to higher-order logic, calls external automated theorem provers, and reconstructs verified proofs", using Lean-auto for translation and Duper for reconstruction ([LeanHammer](https://cmu-l3.github.io/lean-hammer)). lean-smt calls itself "a stepping stone towards a full Sledgehammer-like tactic for Lean" ([lean-smt](https://arxiv.org/pdf/2505.15796)).

---

## ***How We Got Here***

---

*Isabelle and HOL4 showed in 2010 that replaying Z3 could be fast; Coq took the certified-checker route a year later. The 2020s added richer proof formats (Alethe, CPC), which made replay reliable, and in 2025 to 2026 Lean built the whole stack in a few years.*

```mermaid
timeline
    title SMT proofs checked inside proof assistants
    2010 : Böhme and Weber replay Z3 in Isabelle/HOL and HOL4 (ITP)
    2011 : SMTCoq certified checker for Coq (CPP)
    2016 : SMTCoq reads CVC4's LFSC proofs (HaTT)
    2021 : Fine-grained veriT proofs replayed in Isabelle 2021 (CADE)
    2024 : bv_decide verified LRAT checking in Lean core : SMTCoq 2.3 for Coq 8.20
    2025 : lean-smt and Lean-auto (CAV) : cvc5 Alethe proofs in Isabelle (ITP) : grind in Lean 4.22
    2026 : querysmt hint-based reconstruction : lean-smt nonlinear arithmetic (CPP) : Z3 5.3 Lean certificates and F*/Pulse checker
```

**Fast LCF replay (2010).** Böhme and Weber reconstructed Z3's proofs of unsatisfiability in both Isabelle/HOL and HOL4; their "highly optimized implementations outperform previous LCF-style proof checkers for SMT, often by orders of magnitude", and "LCF-style proof reconstruction can be faster than proof search in Z3" ([ITP 2010](https://www21.in.tum.de/~boehmes/fast_proof_rec.html)). This became Isabelle's `smt` method and made SMT a regular Sledgehammer backend.

**The certified checker (2011 to 2016).** SMTCoq took the de Bruijn route: "The heart of SMTCoq is a checker for a generic format of certificates", implemented and proved correct in Coq, built from small checkers for resolution, equality with uninterpreted functions and linear integer arithmetic ([Armand et al., CPP 2011](https://hal.archives-ouvertes.fr/hal-00639130); [Ekici et al., 2016](https://arxiv.org/pdf/1606.05947)). The 2016 work added CVC4's LFSC proofs through an untrusted OCaml preprocessor.

**Fine-grained proofs (2019 to 2021).** Replay of Z3 proofs was brittle because Z3's coarse steps left Isabelle to rediscover what the solver had done. Schurr, Fleury and Desharnais made veriT's proofs explicit enough to replay mechanically, integrated into Isabelle 2021: Sledgehammer's average `smt` failure rate dropped from 1.3% to 0.4% with CVC4 as fact filter, 1.0% to 0.3% for veriT and 0.7% to 0.3% for Z3 ("halving the failure rate"), and reconstruction time fell 13% ([CADE 2021](https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf)). veriT's format became Alethe (see [[Unsat Cores and Proof Production in SMT]]).

**Lean's catch-up (2024 to 2026).** Lean 4 started without any of this. In two years it gained a verified bit-blaster with an LRAT checker (`bv_decide`, [OOPSLA 2025](https://api.crossref.org/works/10.1145%2F3763167)), a translation layer to ATPs and SMT solvers (Lean-auto, CAV 2025), a CPC replayer for cvc5 (lean-smt, CAV 2025), an SMT-inspired native tactic (`grind`, first in Lean 4.22, August 2025, [de Moura](https://leodemoura.github.io/files/grind.pdf)), and hint-based reconstruction (January 2026).

---

## ***How It Works***

---

*Isabelle, Lean and Rocq each show one design in its mature form. A worked example traces one goal through Isabelle's replay; then the Lean and Rocq designs are compared against it.*

### Isabelle: Sledgehammer and the smt Method

---

*Isabelle's `smt` method negates the goal, calls a bundled solver, parses its proof into a DAG and replays every step with a tactic tuned for that rule. It re-runs the solver every time the theory is checked, unless a certificate cache is configured.*

```mermaid
flowchart LR
    G["Isabelle goal<br/>+ facts"] --> N["negate, encode<br/>first-order, no lambdas"]
    N --> S{"veriT / Z3 / cvc5"}
    S -->|unsat + Alethe or Z3 proof| P["parse proof<br/>into a DAG"]
    P --> R["replay each step<br/>with a rule tactic"]
    R --> K["Isabelle kernel<br/>theorem"]
    S -->|sat / unknown| F["method fails"]
    C[("smt_certificates<br/>cache file")] -.->|stored solver output| P
```

Per-rule replay is where the engineering lives ([Schurr, Fleury, Desharnais](https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf)):

| Alethe rule | How Isabelle replays it | Cost |
|---|---|---|
| `la_generic` (linear arithmetic lemma) | The proof carries Farkas coefficients, so Isabelle checks one linear combination instead of running its own arithmetic automation | Cheap |
| `cong` (congruence) | Unfold assumptions, apply reflexivity and symmetry | Cheap per step, but very frequent |
| `qnt_cnf` (quantifier clausification) | Isabelle's `blast` tactic | Slow, rare |
| Preprocessing simplifications | 17 explicit rules instead of "the simplifier will figure it out" | Predictable |
| Skolemization | veriT needs eight steps where Z3 needs one; optional *step skipping* drops renamings, leaving four | Trades per-step checking for speed |

The paper is candid about step skipping: in that mode "the smt method is not an independent checker that confirms the validity of every single step in a proof"; the final theorem still goes through the kernel, but some intermediate steps are bypassed by bigger Isabelle tactics. For veriT, the most expensive parts of replay were `th_resolution` (14.7%), parsing (10.3%) and `cong` (9.77%); for Z3, `nnf-neg` alone took 39%.

**cvc5 joins (2024 to 2025).** cvc5 learned to print Alethe so Isabelle could reuse the veriT pipeline; the cvc5 team's motivation was that "Instead of checking the whole solver once, we can check each result the solver outputs" ([cvc5 blog](https://cvc5.github.io/blog/2024/03/15/isabelle-reconstruction.html)). The ITP 2025 paper reports the results on Isabelle's HOL Library: of 267 `smt` calls, reconstruction succeeded on 257 with veriT, 119 with Z3 and 243 with cvc5, and cvc5 solved 4 of the 8 problems both others missed. On a larger set (1,024 facts), cvc5 solved 2,924 problems against veriT's 2,607 and Isabelle reconstructed 2,906 and 2,560 of them, but cvc5 proofs took 1,303 ms on average against 334 ms ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html)). The same work added `check_smt`, which makes Isabelle an "independent proof checker for SMT problems", and a way to register rewrite-rule lemmas without touching Isabelle's ML code.

**Re-running versus caching.** A proof written as `by (smt (verit) foo bar)` calls veriT again on every build: the method "does not store proofs" ([CADE 2021](https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf)). Isabelle's `smt_certificates` option names a cache file next to the theory, and `smt_read_only_certificates` (default false) stops it from being written ([smt_config.ML](https://isabelle.in.tum.de/repos/isabelle/file/tip/src/HOL/Tools/SMT/smt_config.ML)), so a build can replay stored solver output rather than depend on the solver binary. That is the proof-assistant version of the solver pinning discussed in [[Proof Stability in Auto-Active Verifiers]].

### Worked Example: One Goal Through Isabelle's smt

---

*Hand-written to show the mechanics; not run, and the Alethe below is a simplified sketch (rule arguments and step names vary between versions). A goal mixing uninterpreted functions and linear arithmetic, the bread and butter of verification conditions.*

The goal:

```isabelle
lemma "f (x::int) = a ⟹ x = y ⟹ a > 0 ⟹ f y > 0"
  by (smt (verit))
```

`smt` negates the conclusion, so the solver sees four assertions: $f\,x = a$, $x = y$, $a > 0$ and $\neg(f\,y > 0)$. A plausible veriT/cvc5 refutation, in Alethe syntax:

```text
(assume h1 (= (f x) a))
(assume h2 (= x y))
(assume h3 (> a 0))
(assume h4 (not (> (f y) 0)))
(step t1 (cl (not (= x y)) (= (f x) (f y))) :rule eq_congruent)
(step t2 (cl (= (f x) (f y))) :rule resolution :premises (t1 h2))
(step t3 (cl (not (= (f x) a)) (not (= (f x) (f y)))
             (not (> a 0)) (> (f y) 0))
      :rule la_generic :args (1 1 1 1))
(step t4 (cl) :rule resolution :premises (t3 h1 t2 h3 h4))
```

What Isabelle does with each step:

1. **t1** is an instance of congruence ($x = y \Rightarrow f\,x = f\,y$), replayed by instantiating a library theorem.
2. **t2** and **t4** are propositional resolution, replayed with Isabelle's resolution rules.
3. **t3** is the theory lemma. Instead of searching, Isabelle uses the coefficients to check one sum. Writing the negated literals of the clause as facts:

$$
1\cdot(-a < 0) \;+\; 1\cdot(f\,y \le 0) \;+\; 1\cdot(a - f\,x = 0) \;+\; 1\cdot(f\,x - f\,y = 0) \;\Longrightarrow\; 0 < 0
$$

*In words: add up "a is positive", "f y is at most 0", "f x equals a" and "f x equals f y", and every variable cancels, leaving the false statement 0 < 0. The coefficients are the certificate; checking them is arithmetic, not search.*

4. The empty clause from t4 contradicts the negated goal, so the kernel gets the original lemma as an ordinary theorem.

Sledgehammer might instead have found this with `metis` plus the three hypotheses, or with `simp`; preplay would pick whichever replays inside the timeout.

### Lean: lean-smt and Lean-auto

---

*lean-smt is the Lean analogue of Isabelle's `smt`: Lean-auto lowers the goal, cvc5 is called through Lean's foreign function interface, and each step of cvc5's CPC proof is rebuilt from a theorem, a tactic or a reflective decision procedure.*

The pipeline ([lean-smt, CAV 2025](https://arxiv.org/pdf/2505.15796)):

1. **Preprocess** with Lean-auto (monomorphize, eliminate type classes, flatten universes), then an SMT-specific pass for `Prop`, `Nat`, `Rat`, `Iff`. Both produce proofs.
2. **Call cvc5** through the FFI and a Lean API the authors added to the solver; cvc5 returns a CPC proof.
3. **Reconstruct.** About 200 of 662 CPC rules (roughly 30%) are supported:
    - 163 rules map directly to theorems in a Lean library;
    - 37 rules, backed by about 400 theorems, use custom tactics (e.g. `ARITH_SUM_UB` uses 9 polymorphic theorems over linear ordered rings plus integer-to-real casts);
    - 5 rules use reflection through verified decision procedures, including Lean's `ac_rfl` and a new `poly_norm` whose correctness proof is about 620 lines.
4. **Fallback.** "In cases where a proof step cannot be reconstructed, it is presented to the user to be proved manually"; holes in cvc5's own proof are reported separately.

A sketch of the user side (hand-written; check the lean-smt repository for the current tactic syntax):

```lean
import Smt

example (f : Int → Int) (x y a : Int)
    (h₁ : f x = a) (h₂ : x = y) (h₃ : a > 0) : f y > 0 := by
  smt [h₁, h₂, h₃]
```

**Numbers.** On 5,000 problems from the Sledgehammer benchmark set, cvc5 + lean-smt solved and proved 2,868, against 2,211 for veriT with Isabelle's pipeline and 1,116 for the native prover Duper, and lean-smt "takes less than a second to replay proofs for 98% of the benchmarks". On 21,595 SMT-LIB problems it verified 15,271 cvc5 proofs (71%) against 21,196 (98%) for the C++ checker Ethos; on the quantifier-free subset it checked 5,091 against SMTCoq's 4,178, with SMTCoq faster but covering less ([lean-smt](https://arxiv.org/pdf/2505.15796)). Compiling decidable side conditions instead of reducing them in the kernel gave speedups "up to 25 times faster" on large arithmetic terms.

**Lean-auto on its own.** Lean-auto also feeds Zipperposition, Z3 and cvc5 directly, but only its native prover Duper is reconstructed; for the others it warns that it trusts their output. On about 149,000 Mathlib theorems (with the human proof's premises supplied, 10 s limit), Lean-auto + Duper solved 36.6%, 5.0% more than the best previous tool, Aesop, though far slower (about 1,092 ms per solved problem against 94 ms) ([Lean-auto](https://arxiv.org/pdf/2505.14929)).

**Nonlinear arithmetic.** A CPP 2026 paper formalized in Lean the calculus cvc5 uses for incremental linearization (nonlinear real arithmetic with transcendental functions) and extended lean-smt to replay those proofs ([Mascarenhas et al.](https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html)). The replay isn't complete yet: every rule of the calculus reconstructs, but one linearization step that cvc5 doesn't justify leaves a hole "in about half the problems" ([full paper](https://hanielbarbosa.com/papers/2026cpp.pdf)). Lemmas from cylindrical algebra are a separate, open problem ([[Nonlinear Arithmetic in SMT Solvers]]).

### Rocq: SMTCoq's Certified Checker

---

*SMTCoq does not replay steps as tactics. It proves a checker correct once inside Rocq, translates each solver proof into the checker's certificate format with untrusted code, and lets the kernel run the checker.*

The architecture ([Armand et al.](https://hal.archives-ouvertes.fr/hal-00639130); [Ekici et al.](https://arxiv.org/pdf/1606.05947)):

- **One generic certificate format, many small checkers.** A main checker dispatches certificate steps to independent small checkers (resolution, EUF, LIA via Rocq's Micromega). Each small checker's soundness lemma says it returns a formula implied by its premises; the main theorem follows. "To extend SMTCoq with a new theory, one only has to extend the type formula" and add a checker with its proof.
- **Untrusted preprocessing.** Solver-specific preprocessors convert veriT or CVC4 (LFSC) proofs into SMTCoq's format; "the encoding can be done during a *preprocessing* phase, which does not need to be certified". A buggy preprocessor produces a certificate the checker rejects, not a false theorem.
- **Booleans, not Prop.** Formulas are interpreted as Rocq Booleans, which lets classical SMT reasoning be checked without axioms, at the price that goals sent to solvers can't contain quantifiers.
- **Two uses.** Check a certificate produced elsewhere (the checker is executable inside Rocq or extracted), or call a solver from a tactic (`smt`) and check its answer by computational reflection.

The current opam package, SMTCoq 2.3 for Coq 8.20 (September 2024), certifies answers from ZChaff, veriT and CVC4, and for goals the solvers can't prove uses cvc5 to suggest "possibly missing hypotheses" (abducts) ([package page](https://rocq-prover.org/p/coq-smtcoq)). The Sniper plugin puts a translation layer in front, made of small transformations that are either certifying (produce proof terms as they run) or certified (proved once), and hands the result to SMTCoq with veriT ([Sniper](https://github.com/smtcoq/sniper)).

### Lean's bv_decide: A Verified LRAT Checker in Core

---

*For bit-vectors, Lean ships the reflective design in its standard distribution: reflect the goal, bit-blast it, run CaDiCaL, and check the SAT solver's LRAT proof with a checker proved sound in Lean.*

The pipeline as documented ([Lean API docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html)): the goal is reduced by reflection to showing an SMT-LIB-like expression is unsatisfiable, [[Bit-Vector Solving and Bit-Blasting|bit-blasted]] to an and-inverter graph, converted to CNF and given to CaDiCaL. A SAT answer aborts with a counterexample; an UNSAT answer comes with an LRAT proof, which "an LRAT checker with a soundness proof in Lean" verifies before the proofs are chained back to the goal. The clausal proof formats involved are the subject of [[Clausal Proof Checking for SAT]].

```lean
-- Hand-written example, not run.
example (x : BitVec 8) : x &&& x = x := by
  bv_decide
```

Two details matter for trust and stability:

- **The compiler is trusted.** `bv_decide` adds the result of the compiled check as an axiom, "thus adding the Lean compiler to the trusted code base" ([docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html)). Since Lean 4.35 (October 2026) such native results are asserted through `Lean.Meta.nativeEqTrue` instead of the removed `Lean.trustCompiler` axiom, so an axiom audit shows exactly what was trusted ([4.35 notes](https://lean-lang.org/doc/reference/4.36.0-rc2/releases/v4.35.0/); see [[Dependent and Refinement Types]]).
- **The solver can be taken out of the build.** `bv_decide?` turns a call into `bv_check "file.lrat"`, which reads the stored proof, so "users that do not have a SAT solver installed" can still check the theorem. `sat.trimProofs` (on by default) shrinks the proof first. The OOPSLA 2025 paper reports that `bv_decide` verified over 7,000 SMT statements extracted from LLVM rewrites ([Böving et al.](https://api.crossref.org/works/10.1145%2F3763167); see [[Verified Compilers]]).

### Hint-Based Reconstruction: Keep the Facts, Drop the Solver

---

*Full replay depends on the solver's proof format and usually on the solver itself at check time. The alternative is to keep only what the solver learned (which facts, which intermediate lemmas) and re-prove the goal with native automation, producing a proof that runs without any external tool.*

Sledgehammer has always done a coarse version of this: the prover's unsat core becomes the fact list of a `metis` call ([manual](https://www.isabelle.in.tum.de/dist/library/Doc/Sledgehammer/sledgehammer.pdf); cores are explained in [[Unsat Cores and Proof Production in SMT]]). `querysmt` (Clune, Barbosa, Avigad, January 2026) goes further for Lean ([arXiv](https://arxiv.org/pdf/2601.14495)):

1. Translate the goal, call cvc5, and extract *hints*: theory facts cvc5 derived during solving.
2. Emit a self-contained script: each hint becomes a `have` proved by `grind`, and the [[Superposition and Saturation Theorem Proving|superposition]] prover Duper closes the goal from the hints and premises.
3. The result "does not depend on calling an SMT solver anymore" and is "a structured proof that users can inspect, modify, and simplify".

The shape of the output (hand-written to show the form, not real tool output):

```lean
example ... := by
  have h₁ : 0 ≤ n * n := by grind      -- a fact cvc5 derived
  duper [h₁, hn, List.length_append]  -- native superposition closes the goal
```

On 9,904 theorems about `Int`, `Nat` and `List` (30 s limit), hints helped in every category: 840 vs 472 `Int` theorems with and without hints, 892 vs 627 for `Nat`, 749 vs 708 for `List`; lean-smt solved 333, 35 and 445, and Lean-auto + cvc5 (trusted, not reconstructed) solved 1,137 `Int` and 891 `List` theorems. About 5% of hint sets could not be certified by `grind`, many from timeouts ([2026](https://arxiv.org/pdf/2601.14495)). Final suggestions used under one hint on average (0.8, 0.7 and 0.2), which says most goals needed the solver's *search* more than its *reasoning*.

`grind` itself is the end point of this direction: congruence closure, E-matching ([[SMT Quantifier Instantiation and Triggers]]), case splitting and satellite solvers for linear integer arithmetic and commutative rings, all inside Lean and all producing "ordinary Lean proof terms for every fact", with "no translation to first-order or higher-order logic needed" ([de Moura, 2025](https://leodemoura.github.io/files/grind.pdf); its shared e-graph is the structure in [[E-Graphs and Equality Saturation]]).

### Side by Side

---

*The designs differ on three axes that decide which to use: what you must trust, whether the solver must exist when the proof is rechecked, and how much of the solver's reasoning is covered.*

| Design | Trusted beyond kernel | Solver needed when rechecking? | Coverage (as published) | Typical cost |
|---|---|---|---|---|
| Isabelle `smt` (veriT, Z3, cvc5) | Nothing (except in step-skipping mode, where bigger Isabelle tactics stand in for some steps) | Yes, unless `smt_certificates` caches the output | UF, linear arithmetic, quantifiers; no bit-vector Alethe rules yet ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html)) | 0.1 to 1.3 s average replay |
| lean-smt (cvc5 CPC) | Nothing | Yes | About 30% of CPC rules; unsupported steps become user goals | Under 1 s for 98% of Sledgehammer problems |
| SMTCoq | Kernel evaluation of the checker | Tactic mode yes; certificate mode can check stored proofs | QF EUF + LIA (bit-vectors in progress in 2016), no quantifiers | Fast checking, narrower coverage |
| `bv_decide` | Lean compiler | No, with `bv_check` and a stored LRAT file | Bit-vectors and Booleans | Dominated by SAT solving |
| `querysmt`, Sledgehammer `metis` | Nothing | No | Whatever native automation can re-prove | Proof search can fail on hints the solver used |
| Oracle (Blaster, untrusted Lean-auto backends) | Solver and translation | Yes | Everything the solver handles | Cheapest |

---

## ***Where It Is Now***

---

*As of December 2026: Isabelle has the most mature pipeline, Lean has the most activity, Rocq's SMTCoq is stable but slower-moving, and solver vendors have started emitting proof-assistant-ready certificates themselves.*

- **Solvers target proof assistants directly.** Z3 5.3.0 added "native Boolean proof certificates and Lean reconstruction for QF_LRA and QF_UF" and outlines long refutations "into bounded Lean lemmas for scalable proof replay"; 5.3.1 (October 2026) extended Lean reconstruction to refutations from Z3's legacy proof object and extended the F*/Pulse proof checker ([Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). cvc5 1.4.1 (September 2026) removed LFSC output entirely ([cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md)), which matters for tools like SMTCoq whose CVC4 route reads LFSC.
- **Isabelle2026 (October 2026) ships cvc5 replay.** Its NEWS lists "Reconstruction is now possible using the SMT solver cvc5", updates replay to the latest Alethe standard, bundles cvc5 1.3.4 and veriT 2026.05, and lets Sledgehammer suggest `by (smt (cvc5, ...))`. Sledgehammer stopped suggesting `smt (z3)` proofs one release earlier, in Isabelle2025-1 ([NEWS](https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/Isabelle2026/doc/NEWS.html)).
- **Lean has several overlapping options.** lean-smt (kernel replay, cvc5), `querysmt` (hints, no solver at check time), LeanHammer (premise selection, then Duper, `grind` and lean-smt side by side; see [[Hammers and Premise Selection]]), `grind` (native), `bv_decide` (verified LRAT), and Blaster, an Input Output project whose December 2026 listing requires Z3 5.4.0 and Lean 4.24.0, self-reports 289/421 goals on a shared benchmark versus 240 for `hammer` and 215 for `grind`, and still closes valid goals with `admit` ([Blaster](https://reservoir.lean-lang.org/@input-output-hk/Blaster)).
- **Verification frameworks feel the replay cost.** Veil, an Ivy-style protocol verifier in Lean, sends goals to cvc5 or Z3 through Lean-auto or lean-smt; reconstructed proofs cost "a 3-5x performance penalty" and Veil is "more than 10x slower than Ivy" on SMT-based automation (160 s vs 50 s on its largest case study) ([Dafny 2026](https://verse-lab.org/papers/veil-dafny26.pdf); see [[Effectively Propositional Logic and Decidable Fragments]] and [[Inductive Invariant Inference for Distributed Protocols]]).
- **The auto-active side moves toward interaction, not yet toward kernels.** A proposed Interactive Proof Mode for Dafny lets a user mark a failing obligation with `{:ipm}`, apply tactics against Z3, and paste back the resulting Dafny proof; it is "a proof of concept" and still checks with Z3 rather than a kernel ([Ciobâcă, Mercas, Leino, Timon](https://arxiv.org/html/2512.20486v1)).
- **Rocq.** The latest SMTCoq release on opam is 2.3 for Coq 8.20 (September 2024) ([package page](https://rocq-prover.org/p/coq-smtcoq)); Sniper documents Coq 8.17 and veriT ([Sniper](https://github.com/smtcoq/sniper)).

---

## ***Trade-offs & Open Problems***

---

*Every design pays somewhere: in replay time, in rules not covered, in a solver that must stay installed and stable, or in a compiler added to the trusted base.*

| Trade-off | One side | The other side |
|---|---|---|
| **Trust vs time** | Kernel replay removes the solver from the trusted base | Replay is often slower than solving (cvc5 in Isabelle 1,303 ms vs veriT 334 ms; Veil's 3 to 5x) |
| **Coverage vs trust** | Oracles and C++ checkers handle every rule | Kernel replay covers a fragment; lean-smt's unsupported steps go back to the user |
| **Stability vs fidelity** | Hint-based proofs (`metis`, `querysmt`) don't need the solver again, so solver upgrades can't break them | Native automation may fail to re-prove what the solver found; about 5% of `querysmt` hint sets weren't certified |
| **Reflection vs replay** | A verified checker checks big proofs quickly | Fast reflection leans on compiled code (`bv_decide` trusts Lean's compiler) or a kernel evaluator |
| **Rich vs simple formats** | Fine-grained proofs make replay mechanical (Isabelle's failure rate halved in 2021) | Bigger proofs, more rules to support, and formats that change (LFSC dropped in cvc5 1.4.1) |

Open problems:

- **The solver as a build dependency.** An Isabelle `smt` proof re-runs its solver on every build unless certificates are cached, and a Lean `smt` call re-runs cvc5. A solver upgrade can then break a proof that was fine yesterday, the same brittleness auto-active verifiers suffer from ([[Proof Stability in Auto-Active Verifiers]]). Stored certificates (`smt_certificates`, `bv_check`) and hint-based scripts are the two known escapes.
- **Quantifiers.** Most published coverage is quantifier-free or light on quantifiers; SMTCoq excludes them by design. Real verification conditions are dominated by quantified axioms ([[SMT Quantifier Instantiation and Triggers]]).
- **Theories still missing.** Isabelle's Alethe pipeline lists bit-vector rules as future work ([ITP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html)); lean-smt lists bit-vectors, [[Floating-Point Decision Procedures|floats]] and strings as future work ([lean-smt](https://arxiv.org/pdf/2505.15796)). Arithmetic certificates are covered in more depth in [[Linear Arithmetic in SMT Solvers]].
- **Translation soundness edge cases.** Empty sorts, `Nat` subtraction, partial functions such as division by zero: each needs a proved encoding or a reconstruction that fails safely.
- **Auto-active to interactive.** No mainstream auto-active verifier yet sends its verification conditions to a kernel. Z3's F*/Pulse checker and the Dafny IPM are the nearest steps; the gap is the size and quantifier load of real VCs, not the idea.

---

## ***Resources***

---

*Primary papers first, then tool documentation, then the 2026 state.*

**Papers**

- Böhme, Weber, [Fast LCF-Style Proof Reconstruction for Z3](https://www21.in.tum.de/~boehmes/fast_proof_rec.html), ITP 2010 (Isabelle/HOL and HOL4).
- Armand et al., [A Modular Integration of SAT/SMT Solvers to Coq through Proof Witnesses](https://hal.archives-ouvertes.fr/hal-00639130), CPP 2011 (SMTCoq).
- Ekici et al., [Extending SMTCoq, a Certified Checker for SMT](https://arxiv.org/pdf/1606.05947), HaTT 2016 (CVC4 and LFSC).
- Schurr, Fleury, Desharnais, [Reliable Reconstruction of Fine-Grained Proofs in a Proof Assistant](https://fmv.jku.at/papers/SchurrFleuryDesharnais-CADE28.pdf), CADE 2021 (veriT in Isabelle 2021).
- Lachnitt et al., [Improving the SMT Proof Reconstruction Pipeline in Isabelle/HOL](https://drops.dagstuhl.de/storage/00lipics/lipics-vol352-itp2025/html/LIPIcs.ITP.2025.26/LIPIcs.ITP.2025.26.html), ITP 2025 (cvc5 Alethe, `check_smt`).
- Mohamed et al., [lean-smt: An SMT Tactic for Discharging Proof Goals in Lean](https://arxiv.org/pdf/2505.15796), CAV 2025.
- Qian, Clune, Barrett, Avigad, [Lean-Auto: An Interface Between Lean 4 and Automated Theorem Provers](https://arxiv.org/pdf/2505.14929), CAV 2025.
- Böving et al., [Interactive Bit-Vector Reasoning using Verified Bitblasting](https://api.crossref.org/works/10.1145%2F3763167), OOPSLA 2025 (`bv_decide`).
- Clune, Barbosa, Avigad, [Hint-Based SMT Proof Reconstruction](https://arxiv.org/pdf/2601.14495), arXiv, January 2026 (`querysmt`).
- Mascarenhas et al., [Formalization of a Proof Calculus for Incremental Linearization](https://theory.stanford.edu/~barrett/pubs/MKM+26-abstract.html), CPP 2026.
- Andreotti, Lachnitt, Barbosa, [Carcara](https://link.springer.com/chapter/10.1007/978-3-031-30823-9_19), TACAS 2023 (veriT proof errors found by checking).
- Pîrlea et al., [Veil (Dafny 2026)](https://verse-lab.org/papers/veil-dafny26.pdf) (replay cost in a Lean verification framework).
- Ciobâcă, Mercas, Leino, Timon, [The Design of an Interactive Proof Mode for Dafny](https://arxiv.org/html/2512.20486v1).

**Documentation and explainers**

- [Sledgehammer manual](https://www.isabelle.in.tum.de/dist/library/Doc/Sledgehammer/sledgehammer.pdf) (March 2025) and Isabelle's [smt_config.ML](https://isabelle.in.tum.de/repos/isabelle/file/tip/src/HOL/Tools/SMT/smt_config.ML) (`smt_certificates`, `smt_oracle`, `smt_timeout`).
- cvc5 blog, [Isabelle reconstruction](https://cvc5.github.io/blog/2024/03/15/isabelle-reconstruction.html) (March 2024).
- Lean, [BVDecide tactic docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html); de Moura, [grind slides](https://leodemoura.github.io/files/grind.pdf) (September 2025); [LeanHammer](https://cmu-l3.github.io/lean-hammer).
- [SMTCoq homepage](https://smtcoq.github.io), [opam package](https://rocq-prover.org/p/coq-smtcoq), [Sniper](https://github.com/smtcoq/sniper).

**Current state (2026)**

- [Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md) (5.3.0 and 5.3.1), [cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md) (1.4.x), [Lean 4.35 release notes](https://lean-lang.org/doc/reference/4.36.0-rc2/releases/v4.35.0/), [Blaster on Reservoir](https://reservoir.lean-lang.org/@input-output-hk/Blaster).

---

## ***Related Notes***

---

*Where the proofs come from, what checks them, and the verification tools that would benefit from kernel-checked automation.*

- [[CDCL SAT Solving]]: what CaDiCaL does before it writes the LRAT proof.
- [[Superposition and Saturation Theorem Proving]]: the provers beside the SMT solvers, and replaying Vampire's proofs in Lean.
- [[Bit-Vector Solving and Bit-Blasting]]: how the solver behind `bv_decide` works.
- [[Unsat Cores and Proof Production in SMT]]: the proof formats (CPC, Alethe, Z3 logs) and standalone checkers (Ethos, Logos, Carcara) this note's tools consume.
- [[Hammers and Premise Selection]]: the step before this one, choosing which facts the solver sees, and the one-line proofs that need no solver replay.
- [[Proof Assistant Kernels]]: the LCF and de Bruijn designs, and kernel computation used by reflection.
- [[Proof Stability in Auto-Active Verifiers]]: why trusting and re-running Z3 makes proofs brittle, and what stored certificates and hints fix.
- [[SMT Quantifier Instantiation and Triggers]]: E-matching, which `grind` runs natively and which reconstruction struggles with.
- [[Clausal Proof Checking for SAT]]: DRAT and LRAT, the formats behind `bv_decide`, and the other verified LRAT checkers (cake_lpr, ACL2, Coq).
- [[Nonlinear Arithmetic in SMT Solvers]]: why tangent lemmas are easy to replay and cylindrical-algebra lemmas aren't.
- [[Linear Arithmetic in SMT Solvers]]: where the Farkas coefficients in `la_generic` steps come from.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: shrinking the fact lists hammers hand to `metis`.
- [[Effectively Propositional Logic and Decidable Fragments]] and [[Inductive Invariant Inference for Distributed Protocols]]: Veil and the cost of replay in Lean.
- [[Dependent and Refinement Types]]: Lean's kernel, `native_decide`, and the SMT-backed refinement checkers on the other side of the trust line.
- [[Loop Invariants and Hoare Logic]]: the verification conditions that auto-active tools send to solvers.
- [[Verified Compilers]] and [[Translation Validation]]: compiler proofs moving into Lean and Isabelle, and `bv_decide` checking LLVM rewrites.
- [[E-Graphs and Equality Saturation]]: the shared e-graph inside `grind` and SMT congruence closure.
- [[Pseudo-Boolean Proof Logging]]: PBLean imports VeriPB certificates into Lean by reflection, the same trade-off as `bv_decide`.
- [[Autoformalization]]: AI-written proofs that lean on these tactics.
- [[Formal Methods in Practice]]: industrial use of proof assistants and solvers.
- [[Floating-Point Decision Procedures]]: the theory cvc5 has no full proofs for yet.
- [[Proof Complexity for Solver Builders]]: why some proofs are too long to replay, whatever the checker.
- [[XOR and Algebraic Reasoning in Solvers]]: a multiplier theorem in Lean put together from a SAT proof and an algebraic one.
