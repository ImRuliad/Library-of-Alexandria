---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - quantifiers
  - e-matching
  - triggers
  - dafny
  - verus
  - fstar
status: complete
sources:
  - https://doi.org/10.1145/1066100.1066102
  - https://doi.org/10.1007/978-3-540-73595-3_13
  - https://leodemoura.github.io/files/mit2011.pdf
  - https://homepage.cs.uiowa.edu/~tinelli/papers/GeBT-CADE-07.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf
  - https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf
  - https://infoscience.epfl.ch/record/255788
  - https://verit.loria.fr/papers/tacas2018.pdf
  - https://theory.stanford.edu/~barrett/pubs/NPR+21-abstract.html
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf
  - https://people.csail.mit.edu/cpitcla/links/2016-07-21-CAV-triggers.pdf
  - https://www.cs.ubc.ca/~alexsumm/papers/BeckerMuellerSummers19.pdf
  - https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf
  - https://verus-lang.github.io/verus/guide/forall.html
  - https://verus-lang.github.io/verus/guide/multitriggers.html
  - https://verus-lang.github.io/verus/guide/trigger-annotations.html
  - https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html
  - https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf
  - https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf
  - https://ceur-ws.org/Vol-4008/SMT_paper21.pdf
  - https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content
  - https://arxiv.org/pdf/2512.03926
  - https://cs.nyu.edu/~ayb5065/files/tunable_automation_dafny26.pdf
  - https://ceur-ws.org/Vol-4008/SMT_paper08.pdf
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://dafny.org/dafny/DafnyRef/DafnyRef
  - http://jamesrwilcox.com/modularity-for-decidability.pdf
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Instances, Herbrand and the Ground Solver|Instances, Herbrand and the Ground Solver]]
    - [[#E-Matching: Pattern Matching Modulo Equality|E-Matching: Pattern Matching Modulo Equality]]
    - [[#Triggers, Multi-Triggers and What May Appear in One|Triggers, Multi-Triggers and What May Appear in One]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Instantiation Loop Inside an SMT Solver|The Instantiation Loop Inside an SMT Solver]]
    - [[#Worked Example: Matching Up to Equality|Worked Example: Matching Up to Equality]]
    - [[#Worked Example: Too Restrictive, Too Liberal|Worked Example: Too Restrictive, Too Liberal]]
    - [[#Worked Example: A Matching Loop and Its Fix|Worked Example: A Matching Loop and Its Fix]]
    - [[#Making E-Matching Fast: Code Trees, Path Indexes, Levels|Making E-Matching Fast: Code Trees, Path Indexes, Levels]]
    - [[#Conflict-Based Instantiation|Conflict-Based Instantiation]]
    - [[#Model-Based, Enumerative and Syntax-Guided Instantiation|Model-Based, Enumerative and Syntax-Guided Instantiation]]
    - [[#How Dafny, Verus and F* Choose and Report Triggers|How Dafny, Verus and F* Choose and Report Triggers]]
    - [[#Debugging Instantiations: Profilers and Missing Terms|Debugging Instantiations: Profilers and Missing Terms]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An SMT solver proves a "for all" fact by plugging in specific terms, and almost all practical verifiers decide which terms to plug in with E-matching: when a ground term in the current state matches the quantifier's trigger pattern, add that instance. Triggers make proofs fast and predictable when chosen well, and cause spurious failures, matching loops and proof instability when chosen badly.*

- **The mechanism.** A universally quantified formula $\forall x.\ \varphi(x)$ is used by adding ground *instances* $\varphi(t)$. E-matching picks the terms $t$ by matching a **trigger** (also called a pattern) against terms the solver already knows, "matching modulo equalities", so a match can go through equalities as well as syntax ([de Moura, 2011 slides](https://leodemoura.github.io/files/mit2011.pdf)). It came from the Simplify prover ([Detlefs, Nelson, Saxe, JACM 2005](https://doi.org/10.1145/1066100.1066102)) and runs in Z3 and cvc5 today.
- **The trade.** A trigger that is too restrictive never fires and the proof fails for no visible reason ([Bugariu et al., FAC 2023](https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf)). A trigger that is too liberal floods the solver, and one whose instances create new matches forms a **matching loop**. Verus's guide puts it plainly: "Triggers are the way to program the SMT solver's quantifier instantiations" ([Verus guide](https://verus-lang.github.io/verus/guide/multitriggers.html)).
- **The other strategies.** Solvers combine E-matching with **conflict-based** instantiation (find an instance that contradicts the current state), **model-based** instantiation (MBQI: build a candidate model, look for a counterexample to the quantifier), **enumerative** and **syntax-guided** instantiation, which need no triggers ([Reynolds et al., FMCAD 2014](https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf); [Ge, de Moura, CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)).
- **Who chooses triggers.** Dafny, Verus and F* select triggers in the verifier, at the source level, and tell the user what they picked, because the solver's own choice over a big encoded query was a main cause of instability ([Leino, Pit-Claudel, CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)).
- **As of December 2026**, the work is about instability and context size more than new algorithms: Mariposa measured that 2.6% of queries from six Dafny and F* projects are unstable on the latest Z3 ([FMCAD 2023](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf)); Cazamariposas pins most unstable queries on one quantifier and repairs about 70% ([Zhou et al., 2025](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)), covered in depth in [[Proof Stability in Auto-Active Verifiers]]; Verus studies "tunable automation" ([Bai, Hawblitzel, Lattuada, 2025](https://arxiv.org/pdf/2512.03926)); and Z3 5.3 adds a higher-order quantifier solver ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).

---

## ***The Problem***

---

*Verification conditions are full of quantified axioms and specifications, and first-order logic with them is undecidable. The solver must guess which instances matter, and the quality of that guess decides whether a proof takes a second, times out, or fails after a harmless edit.*

A deductive verifier ([[Loop Invariants and Hoare Logic|Hoare-style program provers]] such as Dafny, Verus and F*, or Boogie and Viper underneath them) turns a program and its specification into one large formula and asks an SMT solver whether its negation is unsatisfiable. Quantifiers come from three places ([de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf)):

- **The language runtime:** heap axioms, frame axioms, the axioms that define sequences, sets and maps.
- **The user:** "every element of `s` is even", "the array is sorted", lemmas stated as `forall`.
- **Theories the solver lacks:** reflexivity, transitivity and antisymmetry of a user's partial order.

There is "no sound and refutationally complete procedure for linear arithmetic + uninterpreted function symbols" (same slides), which is the logic these queries live in. So the solver adds instances and hopes. What goes wrong:

| Symptom | What it looks like | Source |
| --- | --- | --- |
| Spurious failure | "overly restrictive patterns may lead to spurious verification errors" | [Bugariu et al., arXiv 2105.04385](https://arxiv.org/abs/2105.04385v2) |
| Matching loop | each instance creates a term that triggers the next, "a key cause of poorly performing solver runs" | [Becker, Müller, Summers, TACAS 2019](https://www.cs.ubc.ca/~alexsumm/papers/BeckerMuellerSummers19.pdf) |
| Instability | "semantically irrelevant changes to the query can have large effects on the SMT solver's response" | [Mariposa, FMCAD 2023](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf) |
| Butterfly effect | "a seemingly irrelevant change in the input causes the prover to fail" | [Taube et al., PLDI 2018](http://jamesrwilcox.com/modularity-for-decidability.pdf) |

One way out is to stay inside a decidable fragment, which [[Effectively Propositional Logic and Decidable Fragments]] covers. This note is about the other way, which most verifiers take: keep full first-order logic and control instantiation.

---

## ***Foundations***

---

*Three ideas: a refutation needs only finitely many ground instances, so the whole game is choosing them; E-matching chooses them by matching patterns against the solver's e-graph; and a trigger is a contract that says "instantiate me only when a term of this shape exists".*

### Instances, Herbrand and the Ground Solver

*If a quantified formula set is unsatisfiable, some finite set of its ground instances already is. The solver searches for that set.*

By Herbrand's theorem, an unsatisfiable set of universally quantified clauses has a finite unsatisfiable set of ground instances (the [[Effectively Propositional Logic and Decidable Fragments|EPR note]] covers why). An SMT solver keeps a ground part, handled by DPLL(T) and theory solvers exactly as for quantifier-free problems, and a quantifier module that keeps adding instances:

$$
\Gamma \cup \{\forall \bar x.\ \varphi(\bar x)\} \quad\leadsto\quad \Gamma \cup \{\forall \bar x.\ \varphi(\bar x),\ \varphi(\bar t_1),\ \varphi(\bar t_2),\ \dots\}
$$

*In words: keep the quantifier, and add copies of its body with specific terms plugged in. Each copy is a plain ground formula the ground solver can use.* If the ground part ever becomes unsatisfiable, the proof is done. If it stays satisfiable and no strategy proposes a new instance, the honest answer is "unknown".

### E-Matching: Pattern Matching Modulo Equality

*E-matching finds substitutions that make a pattern equal to a known term, taking known equalities into account. That is what lets an instance fire on `f(a)` when the pattern says `f(g(x))` and the solver knows `a = g(b)`.*

The solver keeps all known ground terms in an **e-graph**: a congruence-closure structure where each equivalence class holds terms known to be equal (the same structure [[E-Graphs and Equality Saturation]] uses for rewriting). Given a set of equations $E$, a pattern $p$ with variables, and a ground term $t$, E-matching asks:

$$
\text{find all } \sigma \text{ such that } E \models p\sigma = t
$$

*In words: find every way to fill in the pattern's variables so that the filled-in pattern is provably equal to a term we already have.* The problem is NP-hard ([de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf)), so solvers make it fast by compiling patterns and indexing terms (below).

Two properties matter for users:

- **It needs ground seeds.** E-matching only ever instantiates with terms already in the e-graph. Given just $\forall x.\ p(x)$ and $\forall x.\ \neg p(x)$ it does nothing, because no `p` term exists (same slides).
- **It is incomplete.** E-matching "is not refutationally complete for first-order logic, hints (triggers) are usually required, it is sensitive to the syntactic structure of the formula" ([Ge, de Moura, CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)).

### Triggers, Multi-Triggers and What May Appear in One

*A trigger is a set of terms from the quantifier body that together mention every bound variable. Several trigger groups mean "fire on any of these"; several terms in one group mean "fire only when all of these match".*

| Concept | Rule | Source |
| --- | --- | --- |
| Coverage | "any trigger group is only well-formed if every quantifier variable is used by at least one trigger expression in the group" | [Verus reference](https://verus-lang.github.io/verus/guide/trigger-annotations.html) |
| Several groups | "The SMT solver will instantiate any quantifier whenever *any* trigger group fires" | same |
| Several terms in a group (a multi-trigger) | "a trigger group will only fire if *every* expression in the group matches" | same |
| What may be a trigger | function applications, array and sequence indexing, field access, set membership; not arithmetic or logical connectives ("trigger killers") | [Leino, Pit-Claudel, CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf) |
| Equalities | triggers "cannot contain equalities and disequalities like `!=`" | [Verus guide](https://verus-lang.github.io/verus/guide/multitriggers.html) |

Arithmetic is excluded because the solver does not keep `x + 1` as an uninterpreted term to match against: the arithmetic solver rewrites and reasons about it directly, so a pattern containing `+` would match unpredictably or not at all.

In SMT-LIB a trigger is an annotation on the quantifier body:

```lisp
(assert (forall ((x Int))
          (! (= (f (g x)) x)
             :pattern ((f (g x))))))   ; trigger group 1: one term
```

---

## ***How We Got Here***

---

*Simplify invented E-matching and triggers for ESC/Java in the early 2000s; Z3 and CVC3 made it fast and added instantiation levels; from 2009 solvers added trigger-free strategies that are complete on some fragments; and since 2016 the verifiers took trigger choice away from the solver and turned instability into a research topic.*

```mermaid
timeline
    title Quantifier instantiation in SMT, 2005 to 2026
    2005 : Simplify's E-matching and triggers published (JACM)
    2007 : Efficient E-matching in Z3, code trees and inverted path index (CADE) : CVC3 instantiation levels (CADE)
    2009 : Model-based quantifier instantiation (CAV)
    2014 : Conflict-based instantiation in CVC4 (FMCAD)
    2016 : Dafny selects triggers itself, detects matching loops (CAV)
    2017 : Counterexample-guided instantiation for linear arithmetic (FMSD)
    2018 : Enumerative instantiation (TACAS)
    2019 : Axiom Profiler finds matching loops automatically (TACAS)
    2021 : Syntax-guided instantiation (TACAS) : Synthesizing missing triggering terms (FM)
    2023 : Mariposa measures instability (FMCAD)
    2025 : Cazamariposas, proof localization (CAV), learned instantiation, instability conjecture (SMT workshop)
    2026 : Tunable automation in Verus (Dafny workshop) : Z3 5.3 higher-order quantifier solver
```

**Simplify (published 2005).** Nelson, Detlefs and Saxe built Simplify as the prover behind ESC/Java. It combined congruence closure in an *E-graph* with pattern matching over equivalence classes to instantiate quantifiers, and it accepted user-written triggers ([JACM 2005](https://doi.org/10.1145/1066100.1066102)). It also had a static check that rejects triggers likely to loop; CVC3 kept that check and added a dynamic loop detector ([Ge, Barrett, Tinelli, CADE 2007](https://homepage.cs.uiowa.edu/~tinelli/papers/GeBT-CADE-07.pdf)). Its dependence on hints was stark: without the trigger annotations in its own benchmarks, Simplify proved only 444 of 2,251 (same paper).

**Making it fast and making it fair (2007).** De Moura and Bjørner's Z3 compiled triggers into **code trees** and found new matches incrementally with an **inverted path index** ([CADE 2007](https://doi.org/10.1007/978-3-540-73595-3_13)). The same year, Ge, Barrett and Tinelli gave CVC3 **instantiation levels**, a breadth-first discipline that let it turn on triggers a loop check would have banned; CVC3 solved 343 of 365 of the hardest NASA benchmarks, against 280 for the best earlier system ([CADE 2007](https://homepage.cs.uiowa.edu/~tinelli/papers/GeBT-CADE-07.pdf)).

**Instantiation without triggers (2009 to 2021).** MBQI checks a candidate model against each quantifier and is complete for the "essentially uninterpreted" fragment ([Ge, de Moura, CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)). Conflict-based instantiation looks for an instance that refutes the current state before falling back to E-matching ([Reynolds, Tinelli, de Moura, FMCAD 2014](https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf)). Counterexample-guided instantiation decides quantified linear arithmetic ([Reynolds, King, Kuncak, FMSD 2017](https://infoscience.epfl.ch/record/255788)); enumerative instantiation is a simple, effective fallback ([Reynolds, Barbosa, Fontaine, TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf)); syntax-guided instantiation draws terms from a grammar for any theory ([Niemetz et al., TACAS 2021](https://theory.stanford.edu/~barrett/pubs/NPR+21-abstract.html)).

**Verifiers take over trigger choice (2016).** Dafny's large encodings gave Z3 "many parasitic terms", so it picked overly liberal triggers. Leino and Pit-Claudel moved trigger selection into Dafny, at the source level, with matching-loop detection and quantifier splitting; IronRSL's 48 implementation files went from 1 h 4 min to 39 min ([CAV 2016 slides](https://people.csail.mit.edu/cpitcla/links/2016-07-21-CAV-triggers.pdf); [paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)). Verus and F* follow the same idea.

**Instability becomes a measured problem (2019 to 2026).** The Axiom Profiler made instantiation traces visible ([TACAS 2019](https://www.cs.ubc.ca/~alexsumm/papers/BeckerMuellerSummers19.pdf)); Mariposa quantified instability across projects ([FMCAD 2023](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf)); and 2025 to 2026 work attacks it from the solver side, the query side and the language side (see [[#Where It Is Now|Where It Is Now]]).

---

## ***How It Works***

---

*The solver alternates between ground reasoning and instantiation. Worked by hand below: E-matching through an equality, a trigger that is too restrictive next to one that is too liberal, a matching loop and its standard fix, then each of the other strategies, then how the three main verifiers pick triggers.*

### The Instantiation Loop Inside an SMT Solver

*Ground search runs until it finds a candidate model; then the quantifier module proposes instances, cheapest and most targeted first.*

```mermaid
flowchart TD
    A["Ground clauses plus quantified formulas"] --> B["DPLL(T) and theory solvers<br/>search the ground part"]
    B -->|"ground part unsat"| U["unsat: proof found"]
    B -->|"candidate model M"| C{"Conflict-based:<br/>an instance false in M?"}
    C -->|"yes"| I["Add instance"]
    C -->|"no"| D{"E-matching:<br/>a trigger matches a term in the e-graph?"}
    D -->|"yes"| I
    D -->|"no"| E{"MBQI, enumerative, SyGuS:<br/>counterexample or new term?"}
    E -->|"yes"| I
    E -->|"no, model satisfies all quantifiers"| S["sat"]
    E -->|"no, cannot tell"| K["unknown"]
    I --> B
```

The order follows CVC4 and cvc5 as their papers describe it: conflicting instances first, then E-matching ([FMCAD 2014](https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf)), with enumeration interleaved as a fallback ([TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf)). Z3 combines E-matching with MBQI ([CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)). Verifiers program against the E-matching part, because that is the part triggers control.

### Worked Example: Matching Up to Equality

*The term the pattern wants does not exist syntactically, but the e-graph knows it does modulo equality.*

Axiom with trigger, and the ground facts (example from [de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf)):

$$
\forall x.\ f(g(x)) = x \quad \{f(g(x))\} \qquad\qquad a = g(b),\quad b = c,\quad f(a) \neq c
$$

The e-graph has classes $\{a,\ g(b)\}$, $\{b,\ c\}$ and $\{f(a)\}$.

1. Look for an `f` node whose argument's class contains a `g` node. $f(a)$ qualifies: $a$'s class contains $g(b)$.
2. Bind $x \mapsto b$. The instance is $f(g(b)) = b$.
3. By congruence, $g(b) = a$ gives $f(g(b)) = f(a)$, so $f(a) = b = c$, which contradicts $f(a) \neq c$. Unsat.

No term $f(g(b))$ appeared in the input. Plain syntactic matching would have found nothing.

### Worked Example: Too Restrictive, Too Liberal

*The same axiom with two different triggers: one never fires, the other proves the goal, and a third shows that a liberal trigger can also fire where you did not want it.*

Same axiom, new ground facts (again from [de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf)):

$$
g(a) = c,\qquad g(b) = c,\qquad a \neq b
$$

The facts are contradictory with the axiom: $f(g(a)) = a$ and $f(g(b)) = b$ would give $f(c) = a$ and $f(c) = b$, so $a = b$.

| Trigger | Ground terms it can match | Result |
| --- | --- | --- |
| $\{f(g(x))\}$ | none: there is no `f` term at all | never fires; "unknown". The slides call it "too restrictive" |
| $\{g(x)\}$ | $g(a)$ and $g(b)$ | instances $f(g(a)) = a$, $f(g(b)) = b$; unsat |

The liberal trigger is not free. Every `g` term anywhere in the query now creates an instance and a new `f` term, and in a large verification condition most of those are irrelevant. Bugariu, Ter-Gabrielyan and Müller show the restrictive failure in real verifiers: a Boogie axiom with pattern `{len(nxt(x))}` was never instantiated because no matching term existed, and adding the single term `len(nxt(7))` before the assertion made it verify ([FAC 2023](https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf)).

### Worked Example: A Matching Loop and Its Fix

*The textbook loop is "sorted" written with neighbours: each instance mentions the next index, which matches the trigger again.*

From the [Verus guide](https://verus-lang.github.io/verus/guide/multitriggers.html):

```rust
// Rejected by Verus: with trigger s[i] this is a matching loop
forall|i: int| 0 <= i < s.len() - 1 ==> s[i] <= s[i + 1]
```

Suppose the trigger were `s[i]` and the goal mentions `s[2]`:

| Step | Matched term | Instance | New term created |
| --- | --- | --- | --- |
| 1 | `s[2]` | `s[2] <= s[3]` | `s[3]` |
| 2 | `s[3]` | `s[3] <= s[4]` | `s[4]` |
| 3 | `s[4]` | `s[4] <= s[5]` | `s[5]` |
| … | … | … | … |

Each instance creates the term that triggers the next. The solver's cutoff on instantiation "often (but not always) halts the infinite loops" (same page), and every loop iteration costs time. Verus rejects `s[i]` here for exactly this reason and excludes the arithmetic candidates, leaving no acceptable automatic trigger.

The fix is to quantify over pairs, with a **multi-trigger**:

```rust
forall|i: int, j: int| 0 <= i < j < s.len() ==> s[i] <= s[j]
// trigger: #![trigger s[i], s[j]]
```

Now an instance needs two existing terms `s[i]` and `s[j]` and creates no new indexing term, so with $n$ terms of the form `s[_]` there are at most $n^2$ instances and then it stops. Verus calls this "the best way to express sortedness" (same page). Dafny's selector detects the same loop and warns that the neighbour form has no valid trigger without a possible loop ([CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)). F*'s tutorial gives a library example: giving `mem_union` the separate patterns `mem x s1` and `mem x s2` would loop, so `FStar.Set` keeps the single pattern on `mem x (union s1 s2)` ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)).

### Making E-Matching Fast: Code Trees, Path Indexes, Levels

*Patterns are compiled like small programs, new matches are found incrementally, and instantiation is rationed by generation.*

- **Code trees.** Z3 compiles each trigger into a sequence of matching instructions (init, check, bind, compare, yield), and "similar triggers share several instructions", so they are merged into one tree ([de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf); [CADE 2007](https://doi.org/10.1007/978-3-540-73595-3_13)). This is pattern-match compilation, the same idea as compiling a `match` in a functional language ([[Pattern Matching Compilation]]).
- **Inverted path index.** E-matching is incremental: after two e-classes merge, the index collects the e-nodes that could now complete a match, so the solver re-matches only those candidates instead of every pattern against every term (same sources). Z3 5.1.0 fixed a bug where "inverted path index may reinsert the same enode repeatedly into candidate set for instantiation" ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)): the index is still being tuned nearly two decades on.
- **Relational E-matching.** An alternative treats each operator's e-nodes as a database table and a pattern as a join ([[E-Graphs and Equality Saturation|E-Graphs note]]).
- **Instantiation levels (generations).** CVC3 gives input terms level 0 and terms created by instances from level-$n$ terms level $n+1$, and only matches against terms up to a bound $b$ that rises when nothing else is left to do ([CADE 2007](https://homepage.cs.uiowa.edu/~tinelli/papers/GeBT-CADE-07.pdf)):

$$
\text{level}(t) = \begin{cases} 0 & t \text{ in the input} \\ 1 + \max_i \text{level}(t_i) & t \text{ created by instantiating with } t_1,\dots,t_k \end{cases}
$$

*In words: each round of instantiation pushes new terms one level deeper, and the solver finishes the shallow levels first. A matching loop then advances one step per round instead of running away, which is why CVC3 could keep triggers a loop check would ban.* Z3 has the same idea as "generations"; F*'s profiling output reports "max generation" per quantifier ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)).
- **Relevancy.** Z3 can ignore terms that are not needed for the current branch. That speeds matching, but it means a term in the input may never be seen by E-matching. Cebeci et al. show a minimal case: with $A(0) \lor B(0)$ and a quantifier with trigger $A(x)$, Z3 returns unsat or unknown depending on branching order, about 50/50 over their eight variants ([SMT 2025](https://ceur-ws.org/Vol-4008/SMT_paper21.pdf)).

### Conflict-Based Instantiation

*Before generating anything new, look for an instance that is false under the current model; adding it forces the solver to backtrack.*

Let $M$ be the current set of ground literals. A substitution $\sigma$ is **conflicting** for $\forall \bar x.\ \psi$ when

$$
M \models_T \neg \psi\sigma
$$

*In words: under what the solver currently believes, this particular instance is false, so adding it immediately refutes the current branch.* Example from [Reynolds, Tinelli, de Moura (FMCAD 2014)](https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf): with $M = \{f(a) \neq g(b),\ b = h(a)\}$ and $\psi = f(x) = g(h(x))$, the substitution $x \mapsto a$ gives $f(a) = g(h(a)) = g(b)$, contradicting $M$. E-matching on the trigger $f(x)$ would also produce that instance, but it would produce one for every other `f` term too.

The procedure flattens the body, finds assignments that falsify it, matches its constraints against existing terms (much like E-matching), and combines them. If no conflicting instance exists it falls back to instances that only entail new equalities, and then to E-matching. In CVC4 this cut instances by 5.8 times on TPTP (150.9 M against 879.0 M) and 4.2 times on Isabelle problems, and solved 14,445 unsatisfiable benchmarks against 13,638 for plain CVC4 and 13,757 for Z3; on 20.7% of the benchmarks it solved, no E-matching instance was needed at all (same paper).

### Model-Based, Enumerative and Syntax-Guided Instantiation

*These strategies need no triggers. They look at a candidate model, or simply enumerate terms, and they are complete on some fragments.*

- **MBQI.** Take the candidate model $M$ and, for each quantified clause $C[\bar x]$, check whether $M$ satisfies it. If not, take a counterexample and add an instance $C[\bar t]$ that "blocks the spurious model" ([de Moura, 2011](https://leodemoura.github.io/files/mit2011.pdf)). By hand, for $\forall x.\ p(x)$ and $\forall x.\ \neg p(x)$, where E-matching has no seed: any candidate model gives $p$ some value on some element, one of the two quantifiers is false there, MBQI instantiates it with a term for that element, and the next round instantiates the other with the same term, so $p(t)$ and $\neg p(t)$ clash. MBQI is complete for the "essentially uninterpreted" fragment, which subsumes [[Effectively Propositional Logic and Decidable Fragments|EPR]] and the array property fragment ([CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)). It is also how a solver can answer "sat" with a model when quantifiers are present.
- **Counterexample-guided instantiation (CEGQI).** For [[Linear Arithmetic in SMT Solvers|linear arithmetic]], instantiate with terms derived from the counterexample model (bounds of the variable) until a finite set of instances decides the formula ([Reynolds, King, Kuncak, FMSD 2017](https://infoscience.epfl.ch/record/255788)). This is quantifier elimination done lazily, the same problem as [[Presburger Arithmetic and Quantifier Elimination]].
- **Enumerative.** Try the smallest not-yet-entailed tuple of existing terms; about 500 lines against about 4,500 for MBQI in CVC4, and interleaving it with E-matching solved more unsat benchmarks than either alone ([TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf); numbers in the [[Effectively Propositional Logic and Decidable Fragments|EPR note]]).
- **Syntax-guided (SyGuS-QI).** Draw candidate instantiation terms from a grammar, for "any (combined) theory ... when provided with a grammar for instantiation terms" ([Niemetz et al., TACAS 2021](https://theory.stanford.edu/~barrett/pubs/NPR+21-abstract.html)), reusing [[Program Synthesis]] machinery.

| Strategy | Needs triggers | Strength | Weakness |
| --- | --- | --- | --- |
| E-matching | yes | fast, predictable when triggers are good; what verifiers program against | incomplete; restrictive triggers miss, liberal ones loop |
| Conflict-based | no (uses matching internally) | few, targeted instances | only finds instances that refute the current model |
| MBQI | no | complete on essentially uninterpreted fragment; produces models | can loop or return unknown with theories; less predictable |
| CEGQI | no | decides quantified linear arithmetic | theory-specific |
| Enumerative | no | tiny, robust fallback; decides EPR | blind, many useless instances |
| SyGuS-QI | no | any theory with a term grammar | search cost |

### How Dafny, Verus and F* Choose and Report Triggers

*All three pick triggers in the verifier, over source terms, and let the user override them. They differ in how conservative the default is and how loudly they report.*

| | Dafny | Verus | F* |
| --- | --- | --- | --- |
| Who picks by default | Dafny, from source terms: heads such as `f(x)`, `a[x]`, `o.f`, `x in S`; arithmetic and connectives are "killers" ([CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)) | Verus; default selection is "quite conservative", choosing a few "safe" triggers ([Bai et al.](https://arxiv.org/pdf/2512.03926)) | Z3's own "syntactic trigger selection heuristics" unless a pattern is given ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)) |
| Loop handling | detects loop-prone candidates, drops them, warns when none is safe; splits quantifiers and shares triggers across the parts | rejects loop-prone candidates such as `s[i]` with `s[i+1]` in the body ([guide](https://verus-lang.github.io/verus/guide/multitriggers.html)) | user's job; the tutorial explains loops and how to profile them |
| User override | `{:trigger ...}` attribute ([reference manual §11.6.3](https://dafny.org/dafny/DafnyRef/DafnyRef)) | `#[trigger]` on a subterm, `#![trigger a, b]` for a group, `#![auto]` to accept the automatic choice, `#![all_triggers]` for all valid ones ([guide](https://verus-lang.github.io/verus/guide/forall.html); [Bai et al.](https://arxiv.org/pdf/2512.03926)) | `{:pattern ...}` on a quantifier, `SMTPat` on a lemma ("treat the lemma like a universal quantifier guarded by the user-provided pattern") |
| What it tells you | chosen triggers and splits as editor tooltips | a note "automatically chose triggers for this expression" when confidence is low; an error if none can be inferred | `--query_stats`; `--log_queries` plus `z3 smt.qi.profile=true` for per-quantifier counts |
| Related knobs | | `broadcast` lemmas imported per module, function or block | `--fuel`/`--ifuel` bound how far recursive functions and inductive types unfold |

A small Verus example of what "instantiate only on a match" means in practice ([Verus guide](https://verus-lang.github.io/verus/guide/forall.html)):

```rust
proof fn test(s: Seq<int>)
    requires
        5 <= s.len(),
        forall|i: int| 0 <= i < s.len() ==> #[trigger] is_even(s[i]),
{
    assert(s[3] % 2 == 0);   // FAILS: no term is_even(s[_]) exists
    // Fix: assert(is_even(s[3])); first, which creates the term and fires the trigger.
}
```

Leaving out `#[trigger]` makes Verus pick `s[i]` itself, and then the same assertion succeeds, because `s[3]` matches. The extra `assert` is the idiom every auto-active verifier user learns: mention the term so the quantifier fires.

### Debugging Instantiations: Profilers and Missing Terms

*When a proof is slow, look for the quantifier with too many instances; when it fails, look for the term that never appeared.*

- **Axiom Profiler.** Reads a Z3 trace (with `trace=true proof=true`) and shows an **instantiation graph**: nodes are instances, edges say which instance produced the term or equality that triggered the next. It finds matching loops automatically, using suffix trees for repeating paths and anti-unification to generalise them. Run over 34,159 SMT files from five verifiers' test suites, it found 28 previously unknown matching loops: 13 in Why3, 10 in Viper and 5 in Dafny. In its running example, changing the pattern `{slot(ar,i)}` to `{next(slot(a,i))}` cut instances from about 5,000 to about 1,400 ([TACAS 2019](https://www.cs.ubc.ca/~alexsumm/papers/BeckerMuellerSummers19.pdf)).
- **Missing triggering terms.** Bugariu et al. synthesize the ground term a user should mention. On 32 verification benchmarks with known triggering problems it found terms for 21 (65.6%), and across 93 files in all for 50 ([FAC 2023](https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf)).
- **Solver statistics.** `smt.qi.profile=true` in Z3 reports instances, max generation and cost per quantifier; F*'s `--quake n/k` reruns a query n times to check how often it succeeds ([F* book](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html)).

### Why a Compiler Person Should Care

- **Trigger selection is a compiler pass.** Dafny's selector walks the AST, classifies subterms, enumerates candidates, runs a loop analysis and splits quantifiers: it is a static analysis over the verification language, with diagnostics, exactly like a lint. Verus's `#![auto]` and Dafny's tooltips are the "show me what the compiler decided" story every optimizing compiler eventually needs.
- **Code trees are pattern-match compilation.** The instruction sequences Z3 compiles triggers into are the same decision-tree compilation that [[Pattern Matching Compilation]] covers for `match`.
- **E-matching is shared with equality saturation.** [[E-Graphs and Equality Saturation|E-graph rewriting]] in Cranelift, egg and egglog runs the same matching over the same structure, and suffers the same blow-up when a rewrite keeps creating terms that match itself.
- **Verified compilers and translation validators live with this.** [[Verified Compilers]] written in Dafny, Verus or F*, and [[Translation Validation]] tools that pose quantified queries, inherit trigger design and instability as engineering costs.

---

## ***Where It Is Now***

---

*As of December 2026: E-matching with verifier-chosen triggers is still the default everywhere; research has shifted to measuring and repairing instability, shrinking what the solver sees, and learning which instances to try.*

- **Instability, measured (FMCAD 2023).** Across 17,043 queries from six Dafny and F* projects, the newest Z3 was unstable on 2.6% of queries, up to 5.0% in one project, and three of six projects were notably less stable on newer Z3 versions. Mutations were shuffling assertions, renaming symbols and changing the random seed ([Mariposa](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf)).
- **Instability, root-caused (2025).** Cazamariposas compares instantiation profiles of passing and failing variants of a query, ranks the guilty quantifiers and tries edits (delete, replace with the instances the proof used, Skolemize). On 615 unstable queries from 12 projects (70 from Verus) it repaired 431 (about 70%), against 29% for the best earlier approach; for 61% of queries one quantified formula was to blame. Timeouts had a median of about 270,000 instances against about 4,600 for quick "unknown" answers ([Zhou, Shah, Lin, Heule, Parno, 2025](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf)).
- **"Mostly fixable engineering" (SMT 2025).** Cebeci, Bjørner, Candea and Pit-Claudel studied 11 queries Mariposa called unstable on Z3 4.13.4 to 4.14.2: 6 were solver bugs (three patches merged upstream), 2 misconfigurations and 3 "misaligned expectations" about triggers under relevancy filtering ([paper](https://ceur-ws.org/Vol-4008/SMT_paper21.pdf)).
- **Shrinking the context (CAV 2025).** Proof localization (Axolocl, for Boogie) keeps per assertion only the axioms in its unsat core plus "lurking" axioms needed to trigger them, found from the instantiation graph. Instances dropped 2.0 to 7.1 times; total verification time fell 4.3 times on Viper's test suite, 3.0 on Komodo and 2.8 on Cedar ([Gopinathan et al., CAV 2025](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content)).
- **Tunable automation in Verus (VSTTE 2025 preprint; Dafny 2026 talk, January).** Bai, Hawblitzel and Lattuada measure the trade between more ambient quantified facts and speed. Ambient collection facts cut needed asserts by 2% to 9% (IronKV 268 to 245); `#![all_triggers]` on IronKV cut them to 235 with 206 annotations on 261 quantifiers and broke one proof, but did not scale to the other projects. Their summary: "Quantifier Instantiation is the primary source of automation, but also the primary source of incompleteness" ([arXiv 2512.03926](https://arxiv.org/pdf/2512.03926); [slides](https://cs.nyu.edu/~ayb5065/files/tunable_automation_dafny26.pdf)).
- **Learned instantiation (SMT 2025).** Jakubův and Janota learn probabilistic grammars of the terms cvc5's strategies instantiate with, and optionally invert the weights to explore. On 8,024 UFNIA problems, default cvc5 solved 3,077 and the best configuration 3,613; inverting weights ("revolt") beat pure imitation ([SMT 2025](https://ceur-ws.org/Vol-4008/SMT_paper08.pdf)).
- **Solvers (2025 to 2026).** Z3 4.15.3 added a user-propagator callback for quantifier instantiations; 5.0.0 improved generation accounting and marked instances that lead to conflicts as relevant; 5.3.0 added "a higher-order quantifier solver" and 5.3.1 extended higher-order matching (Z3 5.3.x, October 2026) ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). cvc5 won both rankings of SMT-COMP 2025's quantified UF single-query track (see [[Effectively Propositional Logic and Decidable Fragments]]).

---

## ***Trade-offs & Open Problems***

---

*Every lever trades completeness against predictability. The open problems are explaining failures, choosing triggers automatically without loops or misses, and keeping proofs stable across solver versions.*

| Choice | Gains | Costs |
| --- | --- | --- |
| Restrictive triggers | few instances, fast, stable | spurious failures; users write "trigger assertions" by hand |
| Liberal triggers | more automation, fewer hints | matching loops, timeouts, instability |
| MBQI on | completeness on some fragments, models for "sat" | no trigger to steer it, so runtime is harder to predict; with theories it can loop or answer unknown (Z3 5.3.0 fixed such loops on finite arrays) |
| Bigger ambient context (preludes, broadcast lemmas) | fewer asserts | slower queries, more chances for loops |
| Decidable fragment instead | termination and counterexamples ([[Effectively Propositional Logic and Decidable Fragments|EPR]]) | restricts what you can write |

- **Failures are hard to explain.** "Unknown" from E-matching means "no trigger fired", not "this is false". Synthesizing the missing term helps on a minority of files today ([FAC 2023](https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf)).
- **Loop detection is syntactic.** Dafny's check compares each candidate trigger with the terms in that quantifier's own body ([CAV 2016](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf)); loops that run through several quantifiers or through equalities show up only in solver traces, which is what the Axiom Profiler's 28 new loops were.
- **Stability across solver versions.** Mariposa found three of six projects notably less stable on newer Z3 versions, so upgrading the solver can break proofs that used to pass (how projects pin solvers and migrate is in [[Proof Stability in Auto-Active Verifiers]]) ([FMCAD 2023](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf)).
- **Arithmetic inside patterns.** Triggers cannot contain arithmetic, so facts like "for all i, s[i] <= s[i+1]" need re-encoding; [[Nonlinear Arithmetic in SMT Solvers|nonlinear arithmetic]] adds its own heuristics.
- **Higher-order quantifiers.** As verifiers encode closures and lambdas, solvers need higher-order matching; Z3 5.3's new engine is early.

---

## ***Resources***

---

*Primary papers for each strategy, the verifier documentation that explains triggers to users, and the instability studies.*

**E-matching and triggers**

- Detlefs, Nelson, Saxe, [Simplify: A Theorem Prover for Program Checking](https://doi.org/10.1145/1066100.1066102), JACM 2005.
- de Moura, Bjørner, [Efficient E-Matching for SMT Solvers](https://doi.org/10.1007/978-3-540-73595-3_13), CADE 2007.
- de Moura, [Satisfiability Modulo Theories slides](https://leodemoura.github.io/files/mit2011.pdf), MIT 2011 (E-matching examples, code trees, MBQI).
- Ge, Barrett, Tinelli, [Solving Quantified Verification Conditions using Satisfiability Modulo Theories](https://homepage.cs.uiowa.edu/~tinelli/papers/GeBT-CADE-07.pdf), CADE 2007.

**Other instantiation strategies**

- Ge, de Moura, [Complete Instantiation for Quantified Formulas in SMT](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf), CAV 2009.
- Reynolds, Tinelli, de Moura, [Finding Conflicting Instances of Quantified Formulas in SMT](https://homepage.cs.uiowa.edu/~tinelli/papers/ReyTD-FMCAD-14.pdf), FMCAD 2014.
- Reynolds, King, Kuncak, [Solving Quantified Linear Arithmetic by Counterexample-Guided Instantiation](https://infoscience.epfl.ch/record/255788), FMSD 2017.
- Reynolds, Barbosa, Fontaine, [Revisiting Enumerative Instantiation](https://verit.loria.fr/papers/tacas2018.pdf), TACAS 2018.
- Niemetz, Preiner, Reynolds, Barrett, Tinelli, [Syntax-Guided Quantifier Instantiation](https://theory.stanford.edu/~barrett/pubs/NPR+21-abstract.html), TACAS 2021.
- Jakubův, Janota, [Quantifier Instantiations: To Mimic or To Revolt?](https://ceur-ws.org/Vol-4008/SMT_paper08.pdf), SMT 2025.

**Triggers in verifiers**

- Leino, Pit-Claudel, [Trigger Selection Strategies to Stabilize Program Verifiers](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml253.pdf), CAV 2016 ([slides](https://people.csail.mit.edu/cpitcla/links/2016-07-21-CAV-triggers.pdf)).
- Verus guide: [forall and triggers](https://verus-lang.github.io/verus/guide/forall.html), [multiple triggers and matching loops](https://verus-lang.github.io/verus/guide/multitriggers.html), [trigger annotations](https://verus-lang.github.io/verus/guide/trigger-annotations.html).
- Dafny, [Reference Manual](https://dafny.org/dafny/DafnyRef/DafnyRef) (§11.6.3 `{:trigger}`, §12.8 quantifier instantiation rules).
- F* book, [Understanding how F* uses Z3](https://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html).
- Bai, Hawblitzel, Lattuada, [Tunable Automation in Automated Program Verification](https://arxiv.org/pdf/2512.03926), 2025 ([Dafny 2026 slides](https://cs.nyu.edu/~ayb5065/files/tunable_automation_dafny26.pdf)).

**Debugging and instability**

- Becker, Müller, Summers, [The Axiom Profiler](https://www.cs.ubc.ca/~alexsumm/papers/BeckerMuellerSummers19.pdf), TACAS 2019.
- Bugariu, Ter-Gabrielyan, Müller, [Identifying Overly Restrictive Matching Patterns in SMT-based Program Verifiers](https://alebugariu.github.io/assets/pdf/papers/BugariuTerGabrielyanMueller23.pdf), Formal Aspects of Computing 2023 (extends FM 2021).
- Zhou et al., [Mariposa: Measuring SMT Instability in Automated Program Verification](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf), FMCAD 2023.
- Zhou, Shah, Lin, Heule, Parno, [Cazamariposas: Automated Instability Debugging in SMT-based Program Verification](https://www.andrew.cmu.edu/user/bparno/papers/cazamariposas.pdf), 2025.
- Cebeci, Bjørner, Candea, Pit-Claudel, [A Conjecture Regarding SMT Instability](https://ceur-ws.org/Vol-4008/SMT_paper21.pdf), SMT 2025.
- Gopinathan et al., [Accelerating Automated Program Verifiers by Automatic Proof Localization](https://www.research-collection.ethz.ch/server/api/core/bitstreams/9ffe11a3-520f-485e-ad1d-9a4cf378f9d5/content), CAV 2025.
- Z3 [release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md).

---

## ***Related Notes***

---

*The decidable alternative, the data structure E-matching runs on, and the verification work that depends on good triggers.*

- [[CDCL SAT Solving]]: the search that decides which ground terms are around to match.
- [[Superposition and Saturation Theorem Proving]]: the other way to use "for all" facts: keep the variables, unify, and never pick a trigger.
- [[Nonlinear Arithmetic in SMT Solvers]]: the other undecidable part of a typical verifier query.
- [[Linear Arithmetic in SMT Solvers]]: the ground arithmetic solver that instances are handed to.
- [[Proof Stability in Auto-Active Verifiers]]: measuring, explaining and fixing proofs that flip after harmless edits or solver upgrades.
- [[Unsat Cores and Proof Production in SMT]]: unsat cores that name quantified axioms but not their instances, and the `inst` steps in Z3 proof logs and cvc5 proofs.
- [[Effectively Propositional Logic and Decidable Fragments]]: staying in a fragment where instantiation always terminates, and benchmark numbers for E-matching, MBQI and enumeration.
- [[E-Graphs and Equality Saturation]]: the e-graph and e-matching, used for rewriting instead of instances.
- [[Loop Invariants and Hoare Logic]]: the verification conditions whose quantified invariants need triggers.
- [[Dependent and Refinement Types]]: refinement checkers that keep queries quantifier-free to avoid all of this.
- [[Pattern Matching Compilation]]: the compilation idea behind code trees.
- [[Inductive Invariant Inference for Distributed Protocols]]: quantified invariants checked by Z3, and where the solver diverges outside EPR.
- [[Presburger Arithmetic and Quantifier Elimination]]: deciding quantified integer arithmetic, which CEGQI does lazily; Cooper's algorithm, the Omega test and QSAT's projection rules.
- [[Program Synthesis]]: the SyGuS machinery reused for instantiation.
- [[Verified Compilers]], [[Translation Validation]] and [[Proof Assistant Kernels]]: where SMT-backed proofs meet compilers, and the kernel-checked alternative.
- [[Refinement Proofs from Protocol to Code]] (planned): IronFleet-style Dafny and Verus proofs that live with trigger tuning.
- [[Formally Verified OS Components]] and [[Formal Methods in Practice]]: Verus and Dafny projects where proof stability is an engineering cost.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: replaying solver proofs in Isabelle and Lean, and `grind`'s in-kernel E-matching.
- [[Hammers and Premise Selection]]: choosing which quantified library facts reach the solver at all.
- [[Floating-Point Decision Procedures]]: triggers that match on current bounds instead of syntax.
