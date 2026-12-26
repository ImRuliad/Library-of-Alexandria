---
tags:
  - compilers
  - foundations
  - verification
  - logic
  - smt
  - epr
  - decidability
  - quantifiers
  - ivy
  - veil
status: complete
sources:
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf
  - https://arxiv.org/pdf/1710.07191
  - https://microsoft.github.io/ivy/decidability.html
  - http://jamesrwilcox.com/modularity-for-decidability.pdf
  - https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf
  - https://arxiv.org/pdf/1710.08668
  - https://people.cs.umass.edu/%7Eimmerman/pub/CAV2013.pdf
  - https://arxiv.org/pdf/1511.08999
  - https://cambridge.org/core/journals/bulletin-of-symbolic-logic/article/on-the-decision-problem-for-twovariable-firstorder-logic/1F219DB769A185D266A8992DA7755D60
  - https://cambridge.org/core/journals/journal-of-symbolic-logic/article/abs/on-the-restraining-power-of-guards/AE1072EE5A0987341B73E8A1831905F3
  - https://link.springer.com/chapter/10.1007/978-3-540-75560-9_4
  - https://homepage.divms.uiowa.edu/~tinelli/papers/ReyEtAl-CAV-13.pdf
  - https://verit.loria.fr/papers/tacas2018.pdf
  - https://arxiv.org/pdf/1508.06827
  - https://doi.org/10.1145/1066100.1066102
  - https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf
  - https://verse-lab.org/papers/veil-dafny26.pdf
  - https://gowthamk.github.io/docs/oopsla26.pdf
  - https://github.com/Z3Prover/z3/releases
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://arxiv.org/html/2506.22584v2
  - https://arxiv.org/abs/2508.13811v1
  - https://tptp.org/CASC/30/WWWFiles/ResultsSummary.html
  - https://smt-comp.github.io/2025/results/uf-single-query
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why First-Order Logic Is Undecidable, and Where Instances Come From|Why First-Order Logic Is Undecidable, and Where Instances Come From]]
    - [[#The Bernays-Schönfinkel-Ramsey Class|The Bernays-Schönfinkel-Ramsey Class]]
    - [[#The Other Classical Islands|The Other Classical Islands]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Grounding an EPR Formula|Worked Example: Grounding an EPR Formula]]
    - [[#Worked Example: A Formula With Only Infinite Models|Worked Example: A Formula With Only Infinite Models]]
    - [[#Many Sorts and the Quantifier Alternation Graph|Many Sorts and the Quantifier Alternation Graph]]
    - [[#How SMT Solvers Handle Quantifiers|How SMT Solvers Handle Quantifiers]]
    - [[#Inductiveness Checks and Why They Land in EPR|Inductiveness Checks and Why They Land in EPR]]
    - [[#Staying In: Derived Relations, Modules and Reachability Axioms|Staying In: Derived Relations, Modules and Reachability Axioms]]
    - [[#Stepping Out: Bounded Instantiation and Veil|Stepping Out: Bounded Instantiation and Veil]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*First-order logic is undecidable, so an SMT solver given quantified formulas may answer "unknown" or run forever. A handful of syntactic fragments are decidable, and the most useful one for verification is EPR: formulas shaped "there exist, then for all" over relations, which reduce to a finite propositional problem. Ivy, mypyvy and Veil design their modelling languages so that every check lands in EPR or a close relative.*

- **The fragment.** EPR, also called the Bernays-Schönfinkel(-Ramsey) class, is relational first-order logic with equality whose prenex prefix is $\exists^*\forall^*$. Skolemizing the existentials gives only constants, so the set of ground terms is finite and grounding produces a propositional formula, "exponentially larger than the original" ([Piskac, de Moura, Bjørner, 2008](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf)). Satisfiability is NEXPTIME-complete (Lewis 1980, as cited there).
- **The payoff.** EPR has the **finite model property**: "a satisfiable formula is guaranteed to have a finite model" whose size "is bounded by the total number of existential quantifiers and constants in the formula" ([Paxos Made EPR, OOPSLA 2017](https://arxiv.org/pdf/1710.07191)). So every check terminates, and every failed check comes with a small, concrete counterexample a person can read.
- **The practical extension.** With many sorts, functions and $\forall\exists$ alternations are allowed as long as the **quantifier alternation graph** over sorts has no cycle (*stratified*). Ivy checks this before calling Z3 and "refuses to check" a formula that fails it ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)).
- **What solvers do.** Z3 and cvc5 combine heuristic **E-matching** (see [[SMT Quantifier Instantiation and Triggers]]) with **model-based quantifier instantiation** (MBQI), finite model finding and enumerative instantiation. MBQI is complete for the "essentially uninterpreted" fragment, which subsumes EPR, stratified many-sorted logic and the array property fragment ([Ge, de Moura, CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)).
- **As of December 2026** the decidable-fragment idea has spread from protocol models to code: Veil keeps an Ivy-style EPR language in Lean but lets users leave it ([CAV 2025](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf)), ΛEPR puts a higher-order subset of Rust into Extended EPR and verified a Raft implementation ([OOPSLA 2026](https://gowthamk.github.io/docs/oopsla26.pdf)), and Z3 5.3 (October 2026) adds a higher-order quantifier engine ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).

---

## ***The Problem***

---

*Verification conditions are full of "for all" and "there exists", and an SMT solver can only try instances. Without a guarantee, a proof that worked yesterday can diverge after a harmless edit, and a failed proof says nothing useful.*

Every deductive verifier ([[Loop Invariants and Hoare Logic|Hoare-style program provers]], [[Dependent and Refinement Types|refinement type checkers]], protocol provers) turns a program and its specification into formulas and asks a solver whether they are valid. Quantifiers appear everywhere: "every element of the array is sorted", "any two quorums intersect", "no two nodes are leaders in the same term".

First-order validity is undecidable, so an SMT solver handles a quantified formula by picking finitely many instances and hoping. Three things go wrong in practice:

| Symptom | What it looks like | Source |
| --- | --- | --- |
| Divergence | "the prover sometimes diverges or produces inconclusive results on small instances" | [Taube et al., PLDI 2018](http://jamesrwilcox.com/modularity-for-decidability.pdf) |
| Butterfly effect | "a seemingly irrelevant change in the input causes the prover to fail" | same paper |
| Opaque failure | "SMT solvers usually return unsat or unknown for quantified SMT formulas" | [de Moura, CAV 2009 talk](https://leodemoura.github.io/files/cav2009.pdf) |

IronFleet's authors reported the same: "SMT solvers can diverge even on tiny examples" (quoted in [PLDI 2018](http://jamesrwilcox.com/modularity-for-decidability.pdf)). The Ivy documentation turns this into three requirements for automation that scales to large proofs: it must be **predictable** ("not diverging on small problems"), **continuous** ("not highly sensitive to small input changes") and **transparent** ("providing actionable feedback when proof fails") ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)). A decision procedure for a decidable fragment gives all three: it always terminates, small edits stay inside the fragment, and "no" comes with a model.

---

## ***Foundations***

---

*Three ideas: Herbrand's theorem says a refutation needs only finitely many ground instances; decidability comes from fragments where the set of useful ground terms is finite; and the cost is exponential, but bounded.*

### Why First-Order Logic Is Undecidable, and Where Instances Come From

A universally quantified formula $\forall x.\ \varphi(x)$ is unsatisfiable exactly when some finite set of its ground instances $\varphi(t_1), \dots, \varphi(t_k)$ is propositionally unsatisfiable. This is Herbrand's theorem, and the Ivy documentation states it in verification terms: if a first-order formula is unsatisfiable, "some finite set of its instances is also unsatisfiable", but "an instance being satisfiable says nothing in general, and Z3 might generate instances forever" ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)).

*In plain terms: proving "unsat" needs only finitely many instances, but proving "sat" may need infinitely many, because the terms are built from function symbols that can nest without limit.*

Existential quantifiers are removed by **Skolemization**: $\forall x.\ \exists y.\ R(x, y)$ becomes $\forall x.\ R(x, f(x))$ with a fresh function $f$. Now the ground terms include $c, f(c), f(f(c)), \dots$, an infinite set. This is the engine of undecidability, and every decidable fragment in this note is a way to keep the set of terms that matter finite.

### The Bernays-Schönfinkel-Ramsey Class

The **Bernays-Schönfinkel class** is the set of prenex sentences
$$\exists x_1 \dots x_m.\ \forall y_1 \dots y_n.\ \varphi(\vec{x}, \vec{y})$$
where $\varphi$ is quantifier-free over relation symbols and constants, with no non-constant function symbols. Bernays and Schönfinkel proved it decidable without equality; Ramsey extended the result to equality, giving the **Bernays-Schönfinkel-Ramsey (BSR)** class ([Sturm, Voigt, Weidenbach, arXiv 1511.08999](https://arxiv.org/pdf/1511.08999)). Verification papers call it **EPR**, effectively propositional logic.

*Read it as: name finitely many witnesses up front, then state universal facts about everything.*

Why it is "effectively propositional": Skolemizing $\exists \vec{x}$ introduces only constants $c_1, \dots, c_m$. With no function symbols, the Herbrand universe is just those constants plus any constants already in $\varphi$. Instantiating each $\forall \vec{y}$ with every tuple of constants gives a finite propositional formula, equisatisfiable with the original ([Piskac, de Moura, Bjørner](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf)).

The consequences:

| Property | Statement | Plain reading |
| --- | --- | --- |
| Decidable | satisfiability is decidable ([Lewis 1980], cited in [Paxos Made EPR](https://arxiv.org/pdf/1710.07191)) | a solver always answers |
| Small model | a model exists of size $\le \max(1,\ m + \#\text{constants})$ ([Paxos Made EPR](https://arxiv.org/pdf/1710.07191)) | counterexamples are tiny |
| Complexity | NEXPTIME-complete ([Lewis 1980], cited in [Piskac et al.](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf)) | exponential in the worst case, but bounded |

The NEXPTIME bound has a simple reading. A model needs at most linearly many elements (one per constant), so guess one. Checking it means evaluating $\varphi$ under every assignment of the $n$ universal variables, which is $(m + \#\text{constants})^n$ assignments: exponential in the number of universal variables, not in the size of the domain.

### The Other Classical Islands

EPR is not the only decidable fragment. The ones that come up in verification:

| Fragment | Shape | Complexity | Model property | Source |
| --- | --- | --- | --- | --- |
| BSR / EPR | $\exists^*\forall^*$, relations, equality, no functions | NEXPTIME-complete | finite, linear size | Lewis 1980, via [Piskac et al.](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf) |
| Relational monadic | only unary predicates (Löwenheim) | decidable | finite | [Sturm, Voigt, Weidenbach](https://arxiv.org/pdf/1511.08999) |
| Two-variable FO² | any prefix, at most two variable names | NEXPTIME-complete | finite, exponential size | [Grädel, Kolaitis, Vardi, BSL 1997](https://cambridge.org/core/journals/bulletin-of-symbolic-logic/article/on-the-decision-problem-for-twovariable-firstorder-logic/1F219DB769A185D266A8992DA7755D60) |
| Guarded fragment | quantifiers relativized by an atom covering their variables | 2EXPTIME-complete; EXPTIME with bounded arity or variables | finite, tree-like | [Grädel, JSL 1999](https://cambridge.org/core/journals/journal-of-symbolic-logic/article/abs/on-the-restraining-power-of-guards/AE1072EE5A0987341B73E8A1831905F3) |
| Separated fragment | any prefix, but no atom mixes universal and existential variables | decidable; $\exists^*\forall^*\exists^*$ is NEXPTIME-complete | non-elementary bound in general | [Sturm, Voigt, Weidenbach](https://arxiv.org/pdf/1511.08999) |
| Stratified many-sorted | functions and $\forall\exists$ allowed if sorts are acyclic | decidable; NEXPTIME-hard | finite | [Abadi, Rabinovich, Sagiv, LPAR 2007](https://link.springer.com/chapter/10.1007/978-3-540-75560-9_4); [Ge, de Moura](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf) |
| Essentially uninterpreted (FEU), almost uninterpreted (FAU) | universal variables appear only under uninterpreted symbols (FAU: or in positive arithmetic literals) | decided by MBQI when the instance set is finite | finite | [Ge, de Moura](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf); [Ivy docs](https://microsoft.github.io/ivy/decidability.html) |
| Array property fragment | $\forall$ indices guarded by index ranges, over arrays | decidable | | subsumed by FEU/FAU ([Ge, de Moura](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)) |
| Local theory extensions | axioms whose needed instances are bounded by the ground terms present | decided by E-matching with locality triggers | | [Bansal et al., CAV 2015](https://arxiv.org/pdf/1508.06827) |

*The pattern: each island bounds either the shape of terms (no functions, acyclic sorts), the number of variables, or how variables can interact (guards, separation).* Verification tools pick EPR and its many-sorted extension because protocol and heap specifications fit them naturally, and because solvers already decide them well.

---

## ***How We Got Here***

---

*Logicians mapped the decidable classes between 1915 and 1999. SMT solvers made quantifier instantiation practical in the 2000s. From 2016, the Ivy line of work turned "stay in EPR" into a modelling discipline, and in 2025 to 2026 it moved into Lean and into programs.*

```mermaid
timeline
    title From decision problem to verification discipline
    1915 : Löwenheim, monadic first-order logic decidable
    1928 : Bernays and Schönfinkel, the exists-forall prefix class
    1930 : Ramsey adds equality (BSR)
    1980 : Lewis, BSR satisfiability is NEXPTIME-complete
    1997 : Two-variable logic NEXPTIME-complete (Grädel, Kolaitis, Vardi)
    1999 : Guarded fragment 2EXPTIME-complete (Grädel)
    2005 : Simplify's E-matching published (JACM)
    2007 : Decidable fragments of many-sorted logic (LPAR)
    2008 : DPLL(SX), a lifted SAT procedure for EPR
    2009 : Complete instantiation and MBQI in Z3 (CAV)
    2013 : CVC4 finite model finding; EPR for linked-list reachability
    2016 : Ivy (PLDI); decidability of inferring invariants (POPL)
    2017 : Paxos Made EPR; bounded instantiation (TACAS)
    2018 : Modularity for decidability, Raft and Multi-Paxos in Ivy (PLDI); enumerative instantiation (TACAS)
    2025 : Veil brings Ivy-style EPR to Lean (CAV)
    2026 : Lambda-EPR for Rust (OOPSLA); Z3 5.x higher-order quantifier engine
```

**The decision problem (1915 to 1999).** Hilbert's *Entscheidungsproblem* asked for an algorithm deciding first-order validity; Church and Turing showed none exists in 1936. Logicians then classified fragments by quantifier prefix. Löwenheim's monadic fragment and Bernays-Schönfinkel's $\exists^*\forall^*$ class came first, and Ramsey extended the latter to equality ([Sturm, Voigt, Weidenbach](https://arxiv.org/pdf/1511.08999)). Lewis's 1980 paper fixed the complexity at NEXPTIME. Later work found decidable fragments defined by structure instead of prefix: two-variable logic, whose models can be taken of exponential size ([GKV 1997](https://cambridge.org/core/journals/bulletin-of-symbolic-logic/article/on-the-decision-problem-for-twovariable-firstorder-logic/1F219DB769A185D266A8992DA7755D60)), and the guarded fragment, decidable in double exponential time with a finite and tree-like model property ([Grädel 1999](https://cambridge.org/core/journals/journal-of-symbolic-logic/article/abs/on-the-restraining-power-of-guards/AE1072EE5A0987341B73E8A1831905F3)).

**Instantiation in solvers (2005 to 2015).** The Simplify prover introduced E-matching: instantiate a quantifier when a *trigger* pattern matches a term in the current [[E-Graphs and Equality Saturation|e-graph]] ([Detlefs, Nelson, Saxe, JACM 2005](https://doi.org/10.1145/1066100.1066102)). Z3 inherited it. Ge and de Moura then showed that model-based instantiation is complete for a broad "essentially uninterpreted" class covering EPR, while E-matching "is not refutationally complete for first-order logic, hints (triggers) are usually required, it is sensitive to the syntactic structure of the formula" ([CAV 2009](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)). Piskac, de Moura and Bjørner built DPLL(SX), a SAT-style procedure for EPR that represents sets of instances with [[Binary Decision Diagrams|BDDs]] instead of grounding ([JAR 2010](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf)). CVC4 added finite model finding ([CAV 2013](https://homepage.divms.uiowa.edu/~tinelli/papers/ReyEtAl-CAV-13.pdf)) and later enumerative instantiation, which it proved is a decision procedure for EPR ([TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf)).

**EPR as a modelling discipline (2013 to 2018).** Itzhaky and colleagues showed that reachability in linked lists, which is transitive closure and not first-order, can be axiomatized in EPR well enough to verify list-reversal and merge programs in milliseconds ([CAV 2013](https://people.cs.umass.edu/%7Eimmerman/pub/CAV2013.pdf)). Ivy (PLDI 2016) made decidability a language rule, and *Paxos Made EPR* showed six Paxos variants fit it ([OOPSLA 2017](https://arxiv.org/pdf/1710.07191); see [[Inductive Invariant Inference for Distributed Protocols]]). Taube et al. then verified Raft and Multi-Paxos implementations, compiled to C++, by splitting the proof into modules each in its own decidable fragment ([PLDI 2018](http://jamesrwilcox.com/modularity-for-decidability.pdf)). Padon et al. reduced first-order liveness to safety while keeping checks in EPR ([[Liveness Proofs for Distributed Protocols]]).

---

## ***How It Works***

---

*Two small examples show why EPR terminates and why leaving it may not. Then: how the many-sorted extension is checked, what solvers actually do with quantifiers, why inductive-invariant checks land in EPR, and the tricks for staying in or stepping out.*

### Worked Example: Grounding an EPR Formula

*A hand-worked illustration, not solver output.*

Take a toy spec over one sort: "some node $c$ is up; every up node $x$ trusts $c$; no node trusts itself."

$$\exists c.\ \forall x.\ \forall y.\ \mathit{up}(c) \land (\mathit{up}(x) \to \mathit{trusts}(x, c)) \land \neg\mathit{trusts}(y, y)$$

The prefix is $\exists^*\forall^*$, so it is EPR. Skolemize $c$ as a constant. The Herbrand universe is $\{c\}$, so each universal variable has one instance:

| Clause | Ground instance |
| --- | --- |
| $\mathit{up}(c)$ | $\mathit{up}(c)$ |
| $\mathit{up}(x) \to \mathit{trusts}(x, c)$ | $\mathit{up}(c) \to \mathit{trusts}(c, c)$ |
| $\neg\mathit{trusts}(y, y)$ | $\neg\mathit{trusts}(c, c)$ |

Treat each ground atom as a Boolean variable and a [[CDCL SAT Solving|SAT solver]] finds the contradiction in one propagation: $\mathit{up}(c)$ forces $\mathit{trusts}(c,c)$, which the third clause forbids. The spec is inconsistent, and the proof used exactly the finitely many instances the fragment promised.

With $k$ constants, a clause with $n$ universal variables has $k^n$ instances. That exponent is where the NEXPTIME cost lives, and why DPLL(SX) and instantiation-based provers try to avoid grounding everything up front.

### Worked Example: A Formula With Only Infinite Models

*Again hand-worked.* Now say "every node has a strictly greater node", with $<$ irreflexive and transitive:

$$\forall x.\ \exists y.\ x < y \qquad \forall x.\ \neg(x < x) \qquad \forall x\, y\, z.\ x < y \land y < z \to x < z$$

The first formula has a $\forall\exists$ alternation, so it is not EPR. Skolemizing gives $\forall x.\ x < f(x)$ and the terms $c, f(c), f(f(c)), \dots$. Every finite model fails: follow $f$ from any element and some element repeats, so transitivity gives $a < a$, which irreflexivity forbids. The formulas are satisfiable (the natural numbers are a model) but have **only infinite models**.

A solver that builds finite models over an uninterpreted sort can never return "sat" here; it can only keep instantiating $f(f(\dots))$ or give up with "unknown". This is the "diverge into infinite loops while instantiating quantifiers" behaviour *Paxos Made EPR* warns about. In the sort graph below, $\forall x{:}\mathit{node}.\ \exists y{:}\mathit{node}$ is a **self-loop on `node`**, the simplest cycle.

### Many Sorts and the Quantifier Alternation Graph

Real specifications have several sorts (`node`, `quorum`, `round`, `value`) and need some alternation. The extension that tools use builds a graph whose vertices are sorts:

- a function symbol $f : A \to B$ adds an edge $A \to B$;
- a $\forall x{:}A$ with an $\exists y{:}B$ in its scope (after pushing negations in) adds an edge $A \to B$, the edge Skolemization would create as a function.

"A formula $\varphi$ is stratified if its quantifier alternation graph is acyclic", and "the extended EPR fragment consists of all stratified formulas" ([Paxos Made EPR](https://arxiv.org/pdf/1710.07191)). If the graph is acyclic, "the vocabulary of a stratified formula can only generate a finite set of ground terms" (same paper), so grounding terminates and the finite model property holds. Ivy states the same rule for functions ("The function symbols are *stratified* if there is no cycle in this graph", including self-loops) and adds the FEU and FAU conditions on how universal variables may appear ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)).

*An illustrative Paxos-style vocabulary, simplified from the shape Padon et al. describe:*

```mermaid
flowchart LR
    round -- "for every round r' below r, some quorum q" --> quorum
    quorum -- "any two quorums share a node" --> node
    node -. "node n has joined some higher round (removed by a derived relation)" .-> round
```

The solid edges are fine on their own. The quorum-intersection axiom $\forall q_1, q_2{:}\mathit{quorum}.\ \exists n{:}\mathit{node}.\ \mathit{member}(n,q_1) \land \mathit{member}(n,q_2)$ adds `quorum → node`. Paxos's safety invariant says, for lower rounds, that some quorum's members each either voted for the value or "left" the round, where left means "joined some higher round": an existential over `round` under a universal over `node`. That dashed edge closes a cycle, and *Paxos Made EPR* breaks it by introducing a **derived relation** `left_round(n, r)` updated explicitly by the model ([OOPSLA 2017](https://arxiv.org/pdf/1710.07191); full walk-through in [[Inductive Invariant Inference for Distributed Protocols]]).

When a formula has a cycle, Ivy does not call the solver: it "refuses to check it, and instead produces an error message explaining the problem", listing "terms that induce a cycle", for example `V[X] -> V[f,1] -> V[r,1] -> V[X]` for $\forall X.\ r(X,a) \to r(f(X),X)$ ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)). The check is conservative: it can "occasionally report cycles that a fully precise analysis would not" (same page).

### How SMT Solvers Handle Quantifiers

*SMT solvers do not have a separate EPR mode; they run a portfolio of instantiation strategies, some of which happen to be decision procedures on these fragments.*

```mermaid
flowchart TD
    Q[Quantified formula] --> G[Ground part solved by CDCL plus theories]
    G -->|unsat| U[unsat]
    G -->|candidate model M| C{Conflict-based or E-matching instances?}
    C -->|new instances| G
    C -->|none| MB[MBQI: model-check each quantifier against M]
    MB -->|a quantifier is false in M: add the blocking instance| G
    MB -->|all quantifiers true in M| S[sat, with M]
    MB -->|outside a decidable class: may loop or give up| K[unknown]
```

| Strategy | Idea | Complete for | Weakness |
| --- | --- | --- | --- |
| E-matching | instantiate when a trigger pattern matches a ground term up to equality | local theory extensions, with the right triggers ([Bansal et al.](https://arxiv.org/pdf/1508.06827)) | needs triggers, sensitive to syntax, matching loops |
| MBQI | build a candidate model, find a quantifier it falsifies, add that instance | essentially uninterpreted fragments, so EPR and stratified sorts ([Ge, de Moura](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf)) | models over infinite theories are hard to check |
| Finite model finding | bound each uninterpreted sort's cardinality, raise the bound by one at a time | finite-model complete when all quantifiers range over one sort ([Reynolds et al., CAV 2013](https://homepage.divms.uiowa.edu/~tinelli/papers/ReyEtAl-CAV-13.pdf)) | non-terminating if no finite model exists |
| Enumerative | try the smallest not-yet-entailed tuple of existing terms | a decision procedure for EPR, since "the enumeration will always terminate" there ([Reynolds, Barbosa, Fontaine, TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf)) | blind; best as a fallback after E-matching |

Two numbers show the trade. In CVC4's 2018 study on 42,065 unsatisfiable benchmarks, E-matching alone solved 19,340, enumeration alone 16,245, and the two interleaved 20,535; enumeration took about 500 lines versus about 4,500 for MBQI ([TACAS 2018](https://verit.loria.fr/papers/tacas2018.pdf)). On satisfiable benchmarks, MBQI solved 1,350 and enumeration 510: when the answer is "sat", building a model matters (same paper). Ivy and Veil lean on that: an EPR check that fails returns a finite model, which the tool shows as a counterexample to induction.

### Inductiveness Checks and Why They Land in EPR

A safety proof checks that an invariant $I$ holds initially and is preserved by each transition $\mathit{TR}$. The preservation check asks whether
$$I(s) \land \mathit{TR}(s, s') \land \neg I(s')$$
is unsatisfiable. *In words: is there a state satisfying the invariant that steps to one violating it?*

If $I$ is universal ($\forall^*$), then $\neg I(s')$ is existential ($\exists^*$), and if $\mathit{TR}$ only adds existentially chosen parameters (the node that acts, the message it sends) and universally quantified updates, the whole conjunction prenexes to $\exists^*\forall^*$: EPR. That is why the invariants Ivy-style tools infer are mostly universal clauses $\forall^*.\ \neg(\text{cube})$, and why universal invariants are the sweet spot of [[Inductive Invariant Inference for Distributed Protocols|invariant inference]].

Once $I$ has an alternation, say $\forall\exists$, the conjunction contains both $\forall\exists$ (from $I$) and $\exists\forall$ (from $\neg I'$), and decidability depends on the sort graph being acyclic. Checking inductiveness of $\forall^*\exists^*$ invariants is undecidable in general, "even when the transition relation is EPR" ([Feldman et al., TACAS 2017 / LMCS 2019](https://arxiv.org/pdf/1710.08668)).

Note what decidability does **not** give. Checking a candidate invariant is decidable; finding one is not. For linked-list programs, inferring universal invariants is decidable but "non-elementary", inferring alternation-free invariants is undecidable, and adding a single unrestricted binary relation makes even universal inference undecidable ([Padon et al., POPL 2016](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf)). The decidability proof for the list case goes through Kruskal's tree theorem, the same well-quasi-order machinery as [[Well-Structured Transition Systems]].

### Staying In: Derived Relations, Modules and Reachability Axioms

*Tools stay in the fragment by changing the model, not the solver.*

- **Order the sorts.** Ivy's advice: "choose an order on types so functions go only from lesser to greater types" ([Ivy docs](https://microsoft.github.io/ivy/decidability.html)).
- **Relations instead of functions.** "Change the encoding of the state of the system to use relations instead of functions" (same page). A relation with a functionality axiom $\forall x\, y_1\, y_2.\ r(x,y_1) \land r(x,y_2) \to y_1 = y_2$ is universal and adds no edge; a function always does.
- **Derived relations.** Replace an existential subformula with a relation the model maintains, as `left_round` does for Paxos. *Paxos Made EPR* measured the payoff: EPR checks took 1.0 to 4.7 seconds, where unrestricted first-order checks of the same models timed out (summarized in [[Inductive Invariant Inference for Distributed Protocols]]).
- **Modules.** Taube et al. hide a problematic function symbol or theory behind a module interface (Ivy's docs phrase it as "hide a function symbol or theory that is problematic"), so each module's verification conditions are in their own fragment even when the whole is not. Raft took about 3 person-months and 840 lines of code and proof; Multi-Paxos 789 lines; Ivy discharged all conditions "in few minutes on a conventional laptop", and the extracted C++ ran at 13.5 and 8.7 requests per millisecond versus etcd's 9.2 on their three-node setup ([PLDI 2018](http://jamesrwilcox.com/modularity-for-decidability.pdf)). Their protocol modules are checked in EPR; a set module uses integer arithmetic and arrays in FAU.
- **Axiomatize what logic cannot define.** Transitive closure is not first-order, but Itzhaky et al. replace list reachability $n^*$ with an uninterpreted relation plus three universal axioms (antisymmetry, transitivity, and linearity: everything reachable from one node is totally ordered) and update it directly in weakest preconditions. Z3 verified 13 list programs, for example reverse in 57 ms and merge in 226 ms ([CAV 2013](https://people.cs.umass.edu/%7Eimmerman/pub/CAV2013.pdf)).
- **Shape the property.** Prophecy and forward-backward induction can remove existentials from invariants entirely (PLDI 2026, in [[Inductive Invariant Inference for Distributed Protocols]]; the general idea in [[Prophecy and History Variables]] (planned)).

### Stepping Out: Bounded Instantiation and Veil

*Leaving the fragment costs termination, so the tools that leave it put a bound or a human back in the loop.*

- **Bounded-horizon instantiation.** Feldman et al. instantiate universals only with terms of Skolem-function depth at most $k$. Each check is a finite ground problem, so it always terminates; "proved inductive" is always correct; and every truly inductive invariant is proved for some finite $k$, though no single $k$ works for all. Depth 1 sufficed for several distributed protocols and heap programs, and one example needed depth 2. A failure returns a finite structure that is "not necessarily a true counterexample" but approximates one ([arXiv 1710.08668](https://arxiv.org/pdf/1710.08668)).
- **Ivy's escape hatch.** Ivy can check outside the fragment with unrestricted first-order logic (`complete=fo`); Veil's evaluation reports it succeeding on Reliable Broadcast and Suzuki-Kasami and timing out on two Paxos variants ([Veil, CAV 2025](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf)).
- **Veil.** Pîrlea, Gladshtein, Kinsbruner, Zhao and Sergey port Ivy's modelling language to Lean 4. Its DSL "ensures verification conditions fall in a decidable fragment of first-order logic", but users are "encouraged, but not required" to stay in it ([Dafny 2026 paper](https://verse-lab.org/papers/veil-dafny26.pdf)). Goals go to cvc5 or Z3 through Lean-auto or Lean-SMT with a 5-second default timeout per query; all 16 case studies verified automatically, including four outside EPR; when SMT fails the user proves the goal interactively in Lean ([CAV 2025](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf)). Lean's kernel checks [[Kernel-Checked SMT Proofs in Proof Assistants|reconstructed SMT proofs]] "at a 3-5x performance penalty", and Veil is "more than 10x slower than Ivy" on SMT-based automation, 160 s versus 50 s on the largest case study ([Dafny 2026](https://verse-lab.org/papers/veil-dafny26.pdf)). This is the decidability trade made explicit: a decidable core for fast push-button checks, and a [[Proof Assistant Kernels|trusted kernel]] for everything else.

### Why a Compiler Person Should Care

- **Refinement types make the same choice.** [[Dependent and Refinement Types|Refinement type checkers]] keep predicates quantifier-free so that subtyping checks are decidable SMT queries; ΛEPR is the first system in this note to take quantified refinements into a language while keeping decidability ([OOPSLA 2026](https://gowthamk.github.io/docs/oopsla26.pdf)).
- **Triggers are a compiler-like heuristic.** Auto-active verifiers built on E-matching depend on [[SMT Quantifier Instantiation and Triggers|trigger selection]], and a bad trigger causes matching loops and the butterfly effect quoted above. The quantifier alternation graph is a static check on a specification language, exactly like a type rule, that removes the guesswork.
- **[[Translation Validation]] and [[Superoptimization]]** pose quantifier-free [[Bit-Vector Solving and Bit-Blasting|bit-vector queries]] by design: the same lesson, that predictable checks come from restricting the query language.
- **E-matching is e-graph pattern matching.** The data structure behind [[E-Graphs and Equality Saturation|equality saturation]] in compilers came from the same Simplify prover that introduced E-matching for quantifiers.
- **Unsat cores and interpolants come back finite.** Because EPR reduces to propositional reasoning, the explanation machinery of [[Minimal Unsatisfiable Subsets and Correction Sets]] and [[Craig Interpolation in Synthesis and Verification]] applies to it directly.

---

## ***Where It Is Now***

---

*As of December 2026: decidable fragments have moved from protocol models toward programs and proof assistants, solvers keep adding instantiation strategies, and the main research tools let users step out of the fragment rather than forbidding it.*

- **ΛEPR and Ravencheck (OOPSLA 2026, April).** Lewchenko, Kim, Chang and Kaki show that "Extended EPR and relational abstraction can be deployed to achieve decidable, quantified verification" in a purely functional, higher-order language. A type system tracks quantifier interactions, a module is decidable when its sort graph is acyclic, and Ravencheck checks a functional subset of Rust. Results: 15 of 21 TIP natural-number problems needed no lemmas (0.03 to 10.13 s); a verified Raft implementation of 261 lines, 110 of them specification, took about 50 minutes to verify and ran at 9.8 requests per millisecond against etcd's 9.9 ([paper](https://gowthamk.github.io/docs/oopsla26.pdf)).
- **Veil (CAV 2025; Dafny 2026, January).** The EPR-guided DSL is now optional, with Lean as the fallback; the README describes a Veil 2.0 pre-release ([GitHub](https://github.com/verse-lab/veil)). A temporal proof mode added in December 2026 is covered in [[Liveness Proofs for Distributed Protocols]].
- **Z3 5.x (July to October 2026).** Z3 moved to 5.0.0 (17 July) and 5.3.2 (25 October), years inferred from release-asset timestamps ([releases](https://github.com/Z3Prover/z3/releases)). 5.3.0 adds "a higher-order quantifier solver" and fixes MBQI loops on quantified finite-array equalities; 5.0.0 bounds higher-order term enumeration to fix an MBQI timeout regression ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).
- **Instantiation research (2025).** Dančo, Hozzová and Janota combine MBQI's semantic counterexamples with enumeration over a "relevant domain" (SMT 2025 workshop, [arXiv 2506.22584](https://arxiv.org/html/2506.22584v2)); Jakubův and Janota learn probabilistic grammars of good instantiations from E-matching, MBQI and others ([arXiv 2508.13811](https://arxiv.org/abs/2508.13811v1)). Both start from "quantifiers lead to undecidability" and treat instantiation as search.
- **Competitions.** cvc5 won both rankings of SMT-COMP 2025's UF single-query track, the quantified uninterpreted-function logic ([results](https://smt-comp.github.io/2025/results/uf-single-query)). At CASC-30 (CADE-30, Stuttgart, 2025), the "Effectively Propositional CNF" division was won by Vampire 5.0 with 186 of 200, ahead of iProver 3.9.3 with 168 ([results](https://tptp.org/CASC/30/WWWFiles/ResultsSummary.html)). The division was on hiatus at CASC-J13 in July 2026 ([proceedings](https://tptp.org/CASC/J13/Proceedings.pdf)).
- **Simpler invariants instead of bigger fragments (PLDI 2026).** Forward-backward induction with prophecy removed existential quantification from round-value Paxos variants and an EPR model of Raft, keeping checks under 4 seconds (in [[Inductive Invariant Inference for Distributed Protocols]]).

---

## ***Trade-offs & Open Problems***

---

*Decidability buys predictability and readable counterexamples, and costs modelling freedom. Most open problems are about how much of real code and real arithmetic can be pulled inside.*

| Choice | Gain | Cost |
| --- | --- | --- |
| Pure EPR | always terminates; counterexample size bounded by the constants | no functions, no $\forall\exists$; NEXPTIME worst case |
| Stratified many-sorted (Ivy) | functions and some alternation; same guarantees | sort order fixed per module; derived relations and encodings needed for Paxos-class proofs |
| FAU with arithmetic | integer bounds and arrays inside the fragment | arithmetic literals only in positive positions |
| Unrestricted FOL with E-matching | write anything | triggers, matching loops, "unknown", butterfly effect |
| Bounded instantiation | terminates for any formula | "not known to be inductive" is not a counterexample |
| Decidable core plus a proof assistant (Veil) | automation where it works, full logic elsewhere | slower than Ivy; manual proofs where SMT fails |

- **Arithmetic.** Quorum sizes, ballot numbers and timeouts are arithmetic. FAU admits positive linear literals, and BSR combined with simple linear integer arithmetic has been studied ([Voigt, arXiv 1705.08792](https://arxiv.org/pdf/1705.08792)), but threshold-based protocols ($n > 3t$) still need decomposition into several logics ([[Parameterized Verification and Counter Abstraction]]).
- **Worst-case cost is real.** The $k^n$ grounding means a clause with many universal variables over many constants is expensive even when decidable; Veil's per-query timeout and the 50-minute Raft check in ΛEPR show checks are not always fast.
- **Inference stays undecidable.** Decidable checking does not make invariant search decidable, and inference for even small fragments can be non-elementary ([POPL 2016](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf)); see [[Inductive Invariant Inference for Distributed Protocols]].
- **Modelling tricks are a trusted step.** A derived relation must be updated correctly by every action, and the reachability axioms must be sound for the structures modelled. A mistake is caught only if the invariant fails, so these encodings are where specification bugs hide.
- **From model to code.** Ivy extracts C++ and ΛEPR checks Rust directly, but most verified protocols are still models; [[Refinement Proofs from Protocol to Code]] (planned) covers the gap.
- **Conservative fragment checks.** Ivy's context-insensitive check can reject formulas that are actually stratified; precise checks would need deeper analysis of definitions.

---

## ***Resources***

---

*Primary sources, grouped by role.*

**Logic and complexity**
- Sturm, Voigt, Weidenbach, [Deciding First-Order Satisfiability when Universal and Existential Variables are Separated](https://arxiv.org/pdf/1511.08999) (history of BS, BSR and monadic classes; the separated fragment).
- Grädel, Kolaitis, Vardi, [On the Decision Problem for Two-Variable First-Order Logic](https://cambridge.org/core/journals/bulletin-of-symbolic-logic/article/on-the-decision-problem-for-twovariable-firstorder-logic/1F219DB769A185D266A8992DA7755D60), Bulletin of Symbolic Logic 3(1), 1997.
- Grädel, [On the Restraining Power of Guards](https://cambridge.org/core/journals/journal-of-symbolic-logic/article/abs/on-the-restraining-power-of-guards/AE1072EE5A0987341B73E8A1831905F3), JSL 64(4), 1999.
- Abadi, Rabinovich, Sagiv, [Decidable Fragments of Many-Sorted Logic](https://link.springer.com/chapter/10.1007/978-3-540-75560-9_4), LPAR 2007.
- Voigt, [On the Combination of the Bernays-Schönfinkel-Ramsey Fragment with Simple Linear Integer Arithmetic](https://arxiv.org/pdf/1705.08792).

**Solvers and quantifier instantiation**
- Detlefs, Nelson, Saxe, [Simplify: A Theorem Prover for Program Checking](https://doi.org/10.1145/1066100.1066102), JACM 52(3), 2005.
- Piskac, de Moura, Bjørner, [Deciding Effectively Propositional Logic using DPLL and Substitution Sets](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2008-181.pdf), MSR-TR-2008-181 (IJCAR 2008, JAR 2010).
- Ge, de Moura, [Complete Instantiation for Quantified Formulas in Satisfiability Modulo Theories](https://link.springer.com/content/pdf/10.1007/978-3-642-02658-4_25.pdf), CAV 2009 ([talk slides](https://leodemoura.github.io/files/cav2009.pdf)).
- Reynolds, Tinelli, Goel, Krstić, [Finite Model Finding in SMT](https://homepage.divms.uiowa.edu/~tinelli/papers/ReyEtAl-CAV-13.pdf), CAV 2013.
- Bansal, Reynolds, King, Barrett, Wies, [Deciding Local Theory Extensions via E-matching](https://arxiv.org/pdf/1508.06827), CAV 2015.
- Reynolds, Barbosa, Fontaine, [Revisiting Enumerative Instantiation](https://verit.loria.fr/papers/tacas2018.pdf), TACAS 2018.
- Dančo, Hozzová, Janota, [From MBQI to Enumerative Instantiation and Back](https://arxiv.org/html/2506.22584v2), SMT 2025.
- Jakubův, Janota, [Quantifier Instantiations: To Mimic or To Revolt?](https://arxiv.org/abs/2508.13811v1), 2025.
- Z3 [releases](https://github.com/Z3Prover/z3/releases) and [release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md).

**EPR in verification**
- Itzhaky, Banerjee, Immerman, Nanevski, Sagiv, [Effectively-Propositional Reasoning about Reachability in Linked Data Structures](https://people.cs.umass.edu/%7Eimmerman/pub/CAV2013.pdf), CAV 2013.
- Padon, Immerman, Shoham, Karbyshev, Sagiv, [Decidability of Inferring Inductive Invariants](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf), POPL 2016.
- Padon, Losa, Sagiv, Shoham, [Paxos Made EPR: Decidable Reasoning about Distributed Protocols](https://arxiv.org/pdf/1710.07191), OOPSLA 2017.
- Feldman, Padon, Immerman, Sagiv, Shoham, [Bounded Quantifier Instantiation for Checking Inductive Invariants](https://arxiv.org/pdf/1710.08668), TACAS 2017, LMCS 2019.
- Taube, Losa, McMillan, Padon, Sagiv, Shoham, Wilcox, Woos, [Modularity for Decidability of Deductive Verification with Applications to Distributed Systems](http://jamesrwilcox.com/modularity-for-decidability.pdf), PLDI 2018.
- Ivy documentation, [Decidability](https://microsoft.github.io/ivy/decidability.html).

**Recent systems**
- Pîrlea, Gladshtein, Kinsbruner, Zhao, Sergey, [Veil: A Framework for Automated and Interactive Verification of Transition Systems](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf), CAV 2025 ([repository](https://github.com/verse-lab/veil)).
- Pîrlea, Gladshtein, Zhao, Sergey, [Lessons from Building an Auto-Active Verifier in Lean](https://verse-lab.org/papers/veil-dafny26.pdf), Dafny 2026.
- Lewchenko, Kim, Chang, Kaki, [Effectively Propositional Higher-Order Functional Programming](https://gowthamk.github.io/docs/oopsla26.pdf), OOPSLA 2026 (PACMPL 10, OOPSLA1, article 151).

**Competitions**
- [CASC-30 results summary](https://tptp.org/CASC/30/WWWFiles/ResultsSummary.html), 2025.
- [SMT-COMP 2025 UF single-query results](https://smt-comp.github.io/2025/results/uf-single-query).

---

## ***Related Notes***

---

*Where this logic is used, the solver machinery around it, and the decidability results it echoes.*

- [[CDCL SAT Solving]]: what decides the formula once it is grounded.
- [[Superposition and Saturation Theorem Proving]]: the first-order provers in the CASC results, and what they do outside this fragment.
- [[Inductive Invariant Inference for Distributed Protocols]]: Ivy, Paxos Made EPR's derived relations, and the tools that search for invariants whose checks land in EPR.
- [[Liveness Proofs for Distributed Protocols]]: liveness-to-safety in first-order logic, kept in EPR, and Veil's temporal mode.
- [[Parameterized Verification and Counter Abstraction]]: threshold protocols that need arithmetic and decomposition into several decidable logics.
- [[Well-Structured Transition Systems]]: the well-quasi-order argument behind decidable invariant inference for lists.
- [[Loop Invariants and Hoare Logic]]: the verification conditions these fragments are designed to decide.
- [[Dependent and Refinement Types]]: decidable predicate languages as a type-system design choice.
- [[SMT Quantifier Instantiation and Triggers]]: E-matching, triggers, matching loops and the other instantiation strategies used outside decidable fragments.
- [[Presburger Arithmetic and Quantifier Elimination]]: the decidable logic of integers with quantifiers, and why adding one unknown predicate to it breaks decidability.
- [[E-Graphs and Equality Saturation]]: the e-graph and e-matching shared with SMT quantifier instantiation.
- [[Binary Decision Diagrams]]: the representation DPLL(SX) uses for sets of instances.
- [[Minimal Unsatisfiable Subsets and Correction Sets]] and [[Craig Interpolation in Synthesis and Verification]]: explanations that apply once a problem is propositional.
- [[Proof Assistant Kernels]]: the trusted checker Veil falls back to outside the fragment.
- [[Translation Validation]] and [[Superoptimization]]: compiler uses of SMT that avoid quantifiers by design.
- [[Unsat Cores and Proof Production in SMT]]: how solvers report cores and emit checkable proofs of an UNSAT answer.
- [[Prophecy and History Variables]] (planned) and [[Refinement Proofs from Protocol to Code]] (planned): removing existentials from invariants, and tying EPR models to code.
- [[Formal Methods in Practice]], [[Paxos]] and [[Raft]]: the protocols these proofs cover and how industry checks them.
