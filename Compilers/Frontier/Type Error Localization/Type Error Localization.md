---
tags:
  - compilers
  - frontier
  - type-systems
  - type-inference
  - diagnostics
  - maxsat
  - smt
status: complete
sources:
  - https://bibtex.github.io/POPL-1986-Wand.html
  - https://bibtex.github.io/ESOP-2003-HaackW.html
  - https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf
  - https://orbilu.uni.lu/bitstream/10993/22673/1/HW-MACS-TR-0079.pdf
  - https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf
  - https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf
  - https://www.cs.cornell.edu/andru/papers/diagnostic/
  - https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf
  - https://www.cs.cornell.edu/andru/papers/tc_diagnost/
  - https://www.cs.cornell.edu/Projects/SHErrLoc
  - https://par.nsf.gov/servlets/purl/10064367
  - https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf
  - https://arxiv.org/pdf/1508.06836
  - https://arxiv.org/pdf/1708.07583
  - https://pldi20.sigplan.org/details/pldi-2020-papers/45/Type-Error-Feedback-via-Analytic-Program-Repair
  - https://arxiv.org/abs/2210.03682
  - https://arxiv.org/abs/2402.12637
  - https://arxiv.org/abs/2408.09034
  - https://arxiv.org/pdf/2408.09034
  - https://arxiv.org/abs/2603.05646
  - https://arxiv.org/html/2606.01522v1
  - https://arxiv.org/abs/2607.12197
  - https://swift.org/blog/new-diagnostic-arch-overview/
  - https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952
  - https://hackage.haskell.org/package/ghc-9.14.1/src/GHC/Tc/Types/Origin.hs
  - https://errors.haskell.org/messages/GHC-83865
  - https://doc.rust-lang.org/nightly/nightly-rustc/rustc_type_ir/enum.TyKind.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_trait_selection/solve/fulfill/derive_errors.rs.html
  - https://rustc-dev-guide.rust-lang.org/diagnostics/error-guaranteed.html
  - https://releases.rs/docs/1.85.0/
  - https://studenttheses.uu.nl/handle/20.500.12932/32976
  - https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Typing as Constraints|Typing as Constraints]]
    - [[#Worked Example: One Parameter, Three Calls|Worked Example: One Parameter, Three Calls]]
    - [[#What Counts as a Good Answer|What Counts as a Good Answer]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Order of Inference: W, M and Bidirectional Checking|Order of Inference: W, M and Bidirectional Checking]]
    - [[#Slicing: Show Every Location That Matters|Slicing: Show Every Location That Matters]]
    - [[#Helium: Type Graphs and Voting Heuristics|Helium: Type Graphs and Voting Heuristics]]
    - [[#Seminal: Edit the Program, Ask the Checker|Seminal: Edit the Program, Ask the Checker]]
    - [[#Counter-Factual Typing|Counter-Factual Typing]]
    - [[#Minimum Error Sources by MaxSMT|Minimum Error Sources by MaxSMT]]
    - [[#SHErrLoc: Bayesian Ranking on a Constraint Graph|SHErrLoc: Bayesian Ranking on a Constraint Graph]]
    - [[#Learned Localizers|Learned Localizers]]
    - [[#How Production Compilers Choose What to Blame|How Production Compilers Choose What to Blame]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Type inference can tell you that a program's typing constraints clash, but not which constraint the programmer actually got wrong. Type error localization is the job of picking the place to blame, and the answers range from "wherever unification happened to fail" to an optimal choice made by a MaxSMT solver.*

- **The core gap.** A unification-based checker reports the constraint it was processing when the clash surfaced. That is where the error was *detected*, which depends on traversal order, not where it was *introduced* ([Wand, POPL 1986](https://bibtex.github.io/POPL-1986-Wand.html); [Krishnamurthi and Flatt, 2026](https://arxiv.org/html/2606.01522v1)).
- **Formal answer: minimum error sources.** Give each source location's typing constraints a weight, keep library types and user annotations as hard constraints, and ask a MaxSMT solver for the cheapest set of locations whose removal makes the program typable. That set is a minimum-weight [[Minimal Unsatisfiable Subsets and Correction Sets|correction set]] ([Pavlinovic, King, Wies, OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)).
- **Probabilistic answer: SHErrLoc.** Build a graph of constraints, collect the unsatisfiable *and* satisfiable paths, and pick the explanation that is small and rarely appears on paths that type-check fine. On 336 student OCaml files it found the true location 96% of the time, against about 75% for OCaml's own messages ([Zhang and Myers, POPL 2014](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)).
- **Search and learning.** Seminal edits the program and asks the unchanged checker which edits type-check ([PLDI 2007](https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf)); Nate learns which subexpressions novices get wrong from about 5,000 fix pairs and reached 72% top-1 accuracy ([OOPSLA 2017](https://arxiv.org/pdf/1708.07583)).
- **Production compilers.** None of rustc, GHC or Swift runs a global optimizer. Swift records *fixes* inside its constraint solver and prefers solutions with the fewest ([Swift.org, 2019](https://swift.org/blog/new-diagnostic-arch-overview/)); GHC tags every constraint with an origin and an expected-vs-actual pair ([GHC source](https://hackage.haskell.org/package/ghc-9.14.1/src/GHC/Tc/Types/Origin.hs)); rustc's next [[Trait Solving|trait solver]] walks a proof tree down to the deepest failing obligation ([rustc source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_trait_selection/solve/fulfill/derive_errors.rs.html)).

---

## ***The Problem***

---

*Hindley-Milner-style inference turns a program into equations between types and solves them. When the equations have no solution, every equation in the conflict is equally "guilty" to the solver, so the checker needs a separate policy for which one to show the programmer.*

- **Detection is not diagnosis.** In [[Type Systems and Inference|Hindley-Milner inference]], a type flows from where it is fixed to where it clashes, possibly through many functions. The location where unification fails is the last step on that path, which may be far from the mistake.
- **Order bias.** Algorithm W processes subterms in a fixed order, so the same program written in a different order can get a different error location. The textbook fix, algorithm M, passes the expected type down and fails earlier, but is just a different order ([Lee and Yi, TOPLAS 1998](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf)).
- **Novices pay most.** The bulk of the research corpus is student OCaml homework: Seminal's 1,075 files ([Lerner et al.](https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf)), SHErrLoc's 336 ([Zhang and Myers](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)), Nate's roughly 5,000 pairs ([Seidel et al.](https://arxiv.org/pdf/1708.07583)) and Tyro's 1,388 programs ([Kopinsky, Pientka, Si](https://arxiv.org/pdf/2408.09034)).
- **Richer type systems make it harder.** Type classes, GADTs and type families add implication constraints and new kinds of graph nodes ([Zhang et al., PLDI 2015](https://www.cs.cornell.edu/andru/papers/tc_diagnost/)); Swift's overloading turns checking into a search with disjunctions ([Swift.org](https://swift.org/blog/new-diagnostic-arch-overview/)); Rust's trait obligations form proof trees ([[Trait Solving]]).
- **Agents now read the messages too.** A 2026 experiment found that more detailed type-error feedback raised a coding agent's fix rate from 41.7% (minimal error) to 52.8% (the full unification history) ([Krishnamurthi and Flatt](https://arxiv.org/html/2606.01522v1)).

---

## ***Foundations***

---

*Every localization method starts from the same object: a set of typing constraints, each tagged with the source location that produced it. The methods differ in which subset of those constraints they blame and how they rank the candidates.*

### Typing as Constraints

Constraint-based inference generates one or more equations per syntax node and then solves them. For an application `e1 e2` at location ℓ, with fresh type variables:

$$\tau_{e_1} = \tau_{e_2} \rightarrow \alpha_\ell$$

*In words: the function's type must be an arrow whose argument type matches the argument's type, and the result is a new unknown.* A literal `2` at location ℓ contributes $\tau_\ell = \texttt{int}$.

Localization reasons about which constraints to give up. Two constraint sets matter, as in the [[Minimal Unsatisfiable Subsets and Correction Sets]] note:

| Object | Meaning for type errors |
|---|---|
| Minimal unsatisfiable subset (MUS) | A smallest group of locations whose constraints already clash with each other. Showing it is *slicing*. |
| Minimal correction set (MCS) | A smallest group of locations whose removal makes everything else typable. Blaming it is *localization*. |
| Minimum-weight MCS | The cheapest correction set under some cost model. This is the *minimum error source*. |

Every MCS hits every MUS, and the reverse holds too, so "explain every conflict" and "fix the program" are the same search seen from two sides.

### Worked Example: One Parameter, Three Calls

```ocaml
let g h =
  let a = h 2 in        (* ℓ1: argument 2 *)
  let b = h 3 in        (* ℓ2: argument 3 *)
  h "four"              (* ℓ3: argument "four" *)
```

`h` is a lambda-bound parameter, so it is monomorphic: all three calls must agree on one argument type $\beta$.

$$\beta = \texttt{int}\;(\ell_1) \qquad \beta = \texttt{int}\;(\ell_2) \qquad \beta = \texttt{string}\;(\ell_3)$$

- **Left-to-right unification** fixes $\beta = \texttt{int}$ at ℓ1 and fails at ℓ3. Swap the lines so `h "four"` comes first and the same checker blames `2` instead. The program didn't change meaning; only the order did.
- **Conflicts (MUSes):** {ℓ1, ℓ3} and {ℓ2, ℓ3}.
- **Correction sets (MCSes):** {ℓ3} and {ℓ1, ℓ2}. With each literal weighing 1 (its AST size), the minimum error source is {ℓ3}, whatever the order.
- **SHErrLoc's view:** ℓ3 alone explains both unsatisfiable paths. The alternative {ℓ1, ℓ2} needs two entities. Fewer entities wins.

The worked example in [Pavlinovic et al.](https://arxiv.org/pdf/1508.06836) is the less obvious case: OCaml blames the literal `1`, but removing it doesn't make the program typable because `3` would still fail, while replacing one function call (`first`, weight 1) would.

### What Counts as a Good Answer

There is no ground truth inside the program; the "true" location is whatever the programmer changed. Papers therefore measure against fixes:

- **Expert labels.** A person reads each broken program and marks the error ([Pavlinovic et al., OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf); [Kopinsky et al.](https://arxiv.org/pdf/2408.09034)).
- **Next compiling revision.** Diff the ill-typed program against the student's next well-typed one and call the changed expressions the truth ([Seidel et al.](https://arxiv.org/pdf/1708.07583)). This is biased toward the compiler the students used, since they edited in response to its messages ([Kopinsky et al.](https://arxiv.org/pdf/2408.09034)).
- **Top-k accuracy.** Is a true location among the first k suggestions? Nate reports top-1 and top-3 ([Seidel et al.](https://arxiv.org/pdf/1708.07583)).

---

## ***How We Got Here***

---

*The field moved from explaining one failed unification (1980s), to showing every relevant location (2000s), to searching for the best single fix with solvers, probability and learned models (2010s), and now to user-facing tools and coding agents (2020s).*

```mermaid
timeline
    title Type error localization
    1986 : Wand, Finding the source of type errors (POPL)
    1998 : Lee and Yi, algorithm M (TOPLAS)
    2003 : Haack and Wells, type error slicing
    2006 : Helium type graphs and heuristics
    2007 : Seminal search (PLDI)
    2014 : SHErrLoc (POPL) : counter-factual typing (POPL) : minimum error sources by MaxSMT (OOPSLA)
    2015 : SMT localization with polymorphism (ICFP) : SHErrLoc for GHC (PLDI)
    2017 : Nate, learning to blame (OOPSLA)
    2019 : Swift records fixes in its constraint solver
    2020 : Rite repairs type errors (PLDI)
    2023 : Flow-based type error messages (OOPSLA)
    2024 : Tyro modernizes SMT localization
    2025 : Rust 1.85 stabilizes diagnostic do_not_recommend
    2026 : Coding-agent type error study : Bidirectional type slicing : next trait solver default on nightly
```

- **1986, explaining a trace.** Wand's "Finding the source of type errors" ([POPL 1986](https://bibtex.github.io/POPL-1986-Wand.html)) shows the relevant part of a failed inference trace, the approach later work cites as the starting point ([Pavlinovic et al.](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)).
- **1998, changing the order.** Lee and Yi proved the "folklore" top-down algorithm M sound and complete and showed it stops earlier on ill-typed programs than W ([TOPLAS 1998](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf)).
- **2003 to 2010, slicing.** Haack and Wells proposed type error slices for ML ([ESOP 2003](https://bibtex.github.io/ESOP-2003-HaackW.html)); the Heriot-Watt slicer grew to handle "most SML features" and "small projects (a few thousand lines)" ([Rahli, Wells, Kamareddine, TR 2010](https://orbilu.uni.lu/bitstream/10993/22673/1/HW-MACS-TR-0079.pdf)).
- **2006, heuristics at scale.** Helium, a Haskell 98 compiler "especially designed for learning" the language, built type graphs and let named heuristics vote on the culprit, measured on a course's logged compilations ([Hage and Heeren](https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf)).
- **2007, search.** Seminal treated the checker as a black box and searched over program edits ([Lerner, Flower, Grossman, Chambers, PLDI 2007](https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf)).
- **2014 to 2015, optimization.** Three POPL/OOPSLA papers in one year framed localization as choosing the best explanation: SHErrLoc's Bayesian ranking ([POPL 2014](https://www.cs.cornell.edu/andru/papers/diagnostic/)), counter-factual typing ([Chen and Erwig, POPL 2014; JFP 2018](https://par.nsf.gov/servlets/purl/10064367)) and MaxSMT minimum error sources ([OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)), followed by a fix for polymorphism blowup ([ICFP 2015](https://arxiv.org/pdf/1508.06836)) and SHErrLoc for GHC's type classes, GADTs and type families ([PLDI 2015](https://www.cs.cornell.edu/andru/papers/tc_diagnost/)).
- **2017 to 2022, data.** Nate learned blame from student fixes ([OOPSLA 2017](https://arxiv.org/pdf/1708.07583)); Rite learned repair templates and synthesized fixes ([PLDI 2020](https://pldi20.sigplan.org/details/pldi-2020-papers/45/Type-Error-Feedback-via-Analytic-Program-Repair)); a transformer model beat Nate by 11 points ([Geng et al., 2022](https://arxiv.org/abs/2210.03682)).
- **2019 onward, production.** Swift rebuilt its diagnostics around solver fixes ([Swift.org](https://swift.org/blog/new-diagnostic-arch-overview/)); GHC added stable error codes and the Haskell Error Index ([GHC-83865](https://errors.haskell.org/messages/GHC-83865)); Rust gave library authors attributes to steer trait-error reporting ([Rust 1.85](https://releases.rs/docs/1.85.0/)).

---

## ***How It Works***

---

*Each family answers "which constraint is wrong?" with a different assumption: the last one processed, all of them, the one a heuristic votes for, the smallest edit that type-checks, the cheapest correction set, or the one a model has seen students get wrong.*

### Order of Inference: W, M and Bidirectional Checking

*The cheapest improvement is changing when constraints are checked, so that the expected type is known before the expression that violates it.*

- **W (bottom-up).** Infer each subterm's type, then unify at the parent. Errors surface at the parent, often an application far from the bad argument.
- **M (top-down).** Push the expected type into subterms. Lee and Yi showed M "stops earlier" on ill-typed programs ([TOPLAS 1998](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf)). Helium treats the extra whole-expression equations that distinguish W from M as "folklore constraints" and prefers not to blame them ([Hage and Heeren](https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf)).
- **[[Bidirectional Type Checking|Bidirectional checking]].** Modern checkers mix both: they *synthesize* a type where they can and *check* against an expected type where one is known. That expected/actual split is exactly what GHC's messages print (see [[#How Production Compilers Choose What to Blame|below]]).

None of these remove order bias; they move it to a place users usually find more natural.

### Slicing: Show Every Location That Matters

*Instead of picking one location, show the programmer every location in a conflict and elide the rest.*

- **Definition.** "Error slices are portions of a program where all subterms with no responsibility for the error are elided" ([Rahli, Wells, Kamareddine](https://orbilu.uni.lu/bitstream/10993/22673/1/HW-MACS-TR-0079.pdf)). In the constraint view, a slice is an MUS mapped back to source.
- **Display.** The SML slicer highlights the slice in Emacs and replaces discarded code with dots.
- **2026: bidirectional slices.** Carroll, Madhavapeddy and Omar define *synthesis slices* ("which parts of the program caused it to have type" T) and *analysis slices* ("which parts of the surrounding program enforced that this term have type" T). A slice is itself a well-formed partial program, every query has a minimal slice, minimum-*size* slicing is NP-hard, and a linear-time approximation runs in the Hazel environment ([arXiv 2607.12197](https://arxiv.org/abs/2607.12197)); the paper was accepted to POPL 2027 in November 2026 ([hazel.org](https://hazel.org/)). Hazel's own error marking, which keeps checking past every error, is covered in [[Typed Holes and Live Programming]].
- **Trade-off.** Slices are honest and order-independent, but a slice for a long data-flow chain can be large, and the user still has to decide which slice location to edit.

### Helium: Type Graphs and Voting Heuristics

*Helium keeps all constraints in a graph, finds every path between clashing types, and lets a panel of heuristics vote on which edge to remove from each path.*

- **Type graph.** Each constraint adds an edge; decomposition and transitive closure add derived edges. "An error path" is a route between clashing constants such as `Int` and `Bool`. Helium removes one constraint per error path and runs this slower solver only on top-level chunks that contain errors ([Hage and Heeren](https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf)).
- **Heuristics (by their paper names):**

| Heuristic | Idea |
|---|---|
| Participation ratio | A constraint in most conflicts (threshold around 95%) is the likely culprit |
| Trust factor | Never blame trusted constraints (Prelude imports, pro forma let-body equations) |
| Avoid folklore constraints | Prefer constraints tied to subterms over W/M bookkeeping equations |
| Application heuristic | Detect missing, extra or swapped arguments and suggest the reorder |
| Sibling functions | Try a similar function (`++` for `:`) and suggest it if that type-checks |
| Unifier vertex | Report all clashing locations around a shared type variable instead of one |
| First come, first blamed | Final tie-breaker: earliest constraint in list order |

- **Result.** In the course logs, the application heuristic was the most decisive selector ([Hage and Heeren](https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf)). A later Utrecht master's thesis, [Type error diagnosis for OutsideIn(X) in Helium](https://studenttheses.uu.nl/handle/20.500.12932/32976), takes the approach toward OutsideIn(X), the constraint framework GHC's checker is built on.

### Seminal: Edit the Program, Ask the Checker

*Seminal never looks inside the type checker. It mutates the syntax tree, re-runs the checker as an oracle, and reports the smallest change that makes the program type-check.*

```mermaid
flowchart LR
    P["Ill-typed program"] --> M["Mutate a subtree"]
    M --> C{"Unchanged type checker"}
    C -- "type-checks" --> R["Rank: small, constructive changes first"]
    C -- "still fails" --> M
    R --> O["Suggested edit"]
```

- **Changes tried.** Replace a subexpression with a wildcard that fits any context; wrap it in an `adapt : 'a -> 'b`; add, remove or reorder arguments; switch between curried and tupled calls; change `:=` to `<-`. *Triage* removes other broken siblings so multiple errors are handled one at a time ([Lerner et al.](https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf)).
- **Example.** With `add` expecting `add str lst`, the call `add vList1 s` makes OCaml complain about `s`; Seminal suggests "Try replacing add vList1 s with add s vList1".
- **Numbers.** On 1,075 unique student files: "no worse 83% of the time", better 19%, worse 17%; under 4 s on 75% of files and under 30 s on 90%. A prototype did the same for C++ templates by calling gcc.

### Counter-Factual Typing

*Ask, for every leaf, what type it would need for the whole program to type-check, and compute the answers for all leaves in one pass.*

- **Mechanism.** Each leaf gets a choice $D\langle\varphi,\alpha\rangle$ between its inferred type $\varphi$ and a fresh variable $\alpha$. Variational unification solves all combinations at once and returns, per candidate change, the location, inferred type, expected type and resulting program type ([Chen and Erwig, JFP 2018](https://par.nsf.gov/servlets/purl/10064367)).
- **Ranking.** Single-location changes first, then multi-location; prefer changes lower in the tree and with a small shape difference between inferred and expected types.
- **Relation to MaxSMT.** It enumerates the same correction sets that the solver-based approach optimizes over, but ranks them with typing-specific heuristics instead of a weight sum.

### Minimum Error Sources by MaxSMT

*Turn the typing constraints into SMT, attach a Boolean "this location is trusted" variable to each location, and let a MaxSMT solver find the cheapest set of untrusted locations.*

1. **Encode.** Generate typing constraints in the SMT theory of inductive datatypes, so the conjunction "is satisfiable iff the input program is well typed" ([Pavlinovic et al., OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)).
2. **Guard.** For each location ℓ, introduce a propositional variable $T_\ell$ and assert $T_\ell \Rightarrow C_\ell$ for that location's constraints.
3. **Weigh.** Typing rules, library code and user annotations are hard. Each $T_\ell$ is a soft clause with weight $w(\ell)$, by default the AST size of the expression.
4. **Optimize.** Solve

$$\min_{L}\; \sum_{\ell \in L} w(\ell) \quad\text{s.t.}\quad H \;\wedge \bigwedge_{\ell \notin L} C_\ell \;\text{ is satisfiable}$$

*In words: drop the cheapest set of locations L such that the hard constraints plus every other location's constraints have a solution.* That L is a minimum-weight MCS, solved with the core-guided and hitting-set loops described in [[MaxSAT Algorithms]].

- **Polymorphism blowup.** Copying a let-bound function's constraints at every use makes the constraint count grow "exponentially in the size of the program". Using principal types alone "will hide" error sources inside definitions. The ICFP 2015 fix starts from principal types, weighs each by the minimum weight inside its definition, and expands only the uses involved in the current candidate, stopping when the answer no longer depends on an unexpanded type. Times went "from minutes to seconds": under 5 s on 356 student programs and under 50 s on 2,500-line GRASShopper modules, where SHErrLoc ran out of memory after about 3 minutes at roughly 200,000 constraints ([Pavlinovic, King, Wies](https://arxiv.org/pdf/1508.06836)).
- **Accuracy.** On a 20-program expert sample the approach missed the true source in 3 programs, OCaml in 6 ([OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)).
- **Tyro (2024).** A rebuild on Z3 that emits SMT-LIB 2.6 with MaxSMT extensions, encodes type schemes as SMT defined functions instantiated on demand, and keeps the weighting heuristic separate from the search. On 1,388 Learn-OCaml programs, medians ranged from 0.11 s (under 50 lines) to 17.8 s (150 to 200 lines), with 2.9% timeouts at 100 s. Expert labels (42 programs): Tyro hit 14 and missed 4, OCaml hit 11 and missed 5. Automatic labels (647): Tyro hit 454, OCaml 582, and one of the two found the true source in over 96% ([Kopinsky, Pientka, Si](https://arxiv.org/pdf/2408.09034)).

### SHErrLoc: Bayesian Ranking on a Constraint Graph

*SHErrLoc uses the constraints that succeed as evidence too: a location that sits on many satisfiable paths is probably right, so blame should go elsewhere.*

- **Graph.** A node per distinct element; each $E_1 \le E_2$ becomes an edge, constructors add decomposition edges, and a context-free-grammar closure derives new edges. A path is unsatisfiable if its endpoints clash ([Zhang and Myers, POPL 2014](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)).
- **Ranking.** The maximum a posteriori explanation $E$ (entities blamed) and $H$ (missing hypotheses) minimizes

$$C_1\,|E| + C_2\,k_E, \qquad C_1 = -\log P_1,\;\; C_2 = -\log\frac{P_2}{1-P_2}$$

*In words: blame few entities ($|E|$), and prefer entities that appear on few satisfiable paths ($k_E$); $P_1$ is the prior that an entity is wrong and $P_2 < 0.5$ the chance a satisfiable path contains a wrong one.* The explanation must cover every unsatisfiable path.
- **Generality.** The same constraint language handles OCaml inference and Jif information-flow checking, where a "missing hypothesis" is a security assumption the programmer forgot ([POPL 2014](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)), and later GHC's classes, GADTs and type families ([PLDI 2015](https://www.cs.cornell.edu/andru/papers/tc_diagnost/)).
- **Numbers.** On 336 files from Seminal's data: OCaml about 75%, Seminal about 80%, SHErrLoc an average of 96%. Ignoring satisfiable paths ($P_2 = 0.5$) made the top suggestion grow from 1.72 to 5.58 locations on average ([POPL 2014](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)).

### Learned Localizers

*If the real question is "what will this programmer change?", learn it from what past programmers changed.*

- **Nate (2017).** Each subexpression gets 282 features (syntax, context, its type, size, whether it is in the error slice); classifiers rank subexpressions. Trained on about 5,000 UCSD fix pairs: MLP-500 reached 72% top-1 and 91% top-3, SHErrLoc 56% and 84%, OCaml 44%, Mycroft 40% ([Seidel et al.](https://arxiv.org/pdf/1708.07583)).
- **Rite (2020).** Learns a small set of repair templates from 4,500 programs, predicts a template, then synthesizes well-typed terms that fit it ([PLDI 2020](https://pldi20.sigplan.org/details/pldi-2020-papers/45/Type-Error-Feedback-via-Analytic-Program-Repair)). This is localization plus [[Program Synthesis]].
- **Language models (2022).** A model over program text reached 62% under a stricter metric, 11 points above Nate ([Geng et al.](https://arxiv.org/abs/2210.03682)).
- **Caveat.** These models learn a course's error distribution; they say nothing about an expert's code base or a different language.

### How Production Compilers Choose What to Blame

*Shipping compilers avoid global optimization. They keep enough provenance on each constraint to point somewhere sensible, suppress follow-on errors, and add special-purpose "fix" logic for common mistakes.*

**Swift: fixes inside the solver.** When a constraint fails, the solver creates a *constraint fix*, ignores the constraint and keeps solving. Each fix records the failure kind, the source location and the types and declarations involved. Among solutions, "the solver would only pick solutions with the smallest possible number" of error locations, then turns each fix into a diagnostic, often with a Fix-It ([Yaskevich, Swift.org, Oct 2019](https://swift.org/blog/new-diagnostic-arch-overview/)):

```swift
func foo(_: inout Int) {}
var x: Int = 0
foo(x)
// error: passing value of type 'Int' to an inout parameter requires explicit '&'
```

In effect that is a MaxSAT-like "fewest violated constraints" rule (our reading, not Swift's wording), solved by the same backtracking search that type-checks valid code. Its weak spot is the search budget: Swift gives up after one million disjunction choices or a 512 MB arena, and the resulting "unable to type-check this expression in reasonable time" message doesn't even say whether the expression is valid ([Pestov, Swift Forums, Oct 2025](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952)).

**GHC: origins and expected vs actual.** Every equality constraint carries a `TypeEqOrigin` with `uo_actual`, `uo_expected` and `uo_thing` ("The thing that has type 'actual'"). A `uo_visible` flag, "Only used for prioritizing error messages", marks whether the constraint arises somewhere "manifest in user code", and `isVisibleOrigin` is "used when choosing which error of several to report" ([GHC 9.14 source](https://hackage.haskell.org/package/ghc-9.14.1/src/GHC/Tc/Types/Origin.hs)). The result is the familiar message, now with a stable code:

```text
error: [GHC-83865]
    • Couldn't match type ‘[Char]’ with ‘Int’
      Expected: Int
        Actual: String
```

(abridged from the [Haskell Error Index](https://errors.haskell.org/messages/GHC-83865)). GHC blames the place where bidirectional checking met the clash and prefers visible origins; it does not search for the minimum.

**rustc: error types and proof-tree blame.**
- *Suppression.* A type that could not be computed becomes `TyKind::Error`, which "is propagated to avoid useless error messages" ([rustc docs](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_type_ir/enum.TyKind.html)); an `ErrorGuaranteed` token proves an error "has already been emitted" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/diagnostics/error-guaranteed.html)).
- *Which obligation.* In the next-generation trait solver, a failed goal's proof tree is walked by `BestObligation`. It follows only candidates that "*don't* hold" (or, for ambiguity, only those that may hold), descends while exactly one candidate remains, and blames the deepest failing where-clause. With several candidates left, or at an impl marked `#[diagnostic::do_not_recommend]`, it stops and blames the current obligation ([derive_errors.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_trait_selection/solve/fulfill/derive_errors.rs.html)). The attribute itself was stabilized in Rust 1.85 ([releases.rs](https://releases.rs/docs/1.85.0/)).
- *What that means in practice.* Suppose a library has `impl<T: Display> Render for Vec<T>` and you call a function needing `Vec<Foo>: Render`. There is one candidate impl and its where-clause `Foo: Display` fails, so the walk descends and blames `Foo: Display`, usually the thing to fix. Where that deeper reason would confuse users, `#[diagnostic::do_not_recommend]` on the impl makes rustc stop and report `Vec<Foo>: Render` instead. (This is an illustration of the algorithm, not captured compiler output.) The [[Trait Solving]] note covers the solver itself.

### Comparison

| Approach | Blames | Order-independent | Needs | Reported accuracy |
|---|---|---|---|---|
| W / M / bidirectional | Where unification fails | No | Nothing extra | OCaml ~75% ([SHErrLoc data](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf)), 44% top-1 ([Nate data](https://arxiv.org/pdf/1708.07583)) |
| Slicing | All locations in a conflict | Yes | Constraint provenance | Not a single answer |
| Helium heuristics | Voted constraint per error path | Mostly | Type graph | Course logs, no single figure |
| Seminal | Smallest edit that type-checks | Yes | Only the checker | No worse than OCaml 83% |
| Counter-factual typing | Ranked type changes | Yes | Variational unifier | Beats prior tools (JFP 2018) |
| MaxSMT (MinErrLoc, Tyro) | Minimum-weight correction set | Yes | SMT solver, weights | Tyro 14 of 42 hits vs OCaml 11 |
| SHErrLoc | MAP explanation on constraint graph | Yes | Graph closure | ~96% on 336 files |
| Nate / learned | Most likely edited subexpression | Yes | Labeled fixes | 72% top-1, 91% top-3 |
| Swift fixes | Fewest fixes in a solution | Mostly | Fix kinds in solver | Production |
| rustc proof trees | Deepest single failing obligation | Partly | Proof tree | Production |

The accuracy column mixes datasets and metrics; it shows rough standing, not a ranking.

---

## ***Where It Is Now***

---

*As of December 2026, optimal localization is a solved research problem for core ML, not yet adopted by mainstream compilers, and the newest work asks two other questions: what to show (slices and flows) and who the reader is (novices or coding agents).*

- **SMT localization is reproducible, not deployed.** Tyro reconfirmed the 2014 results on a larger dataset with off-the-shelf Z3 and suggests reporting its answer *alongside* OCaml's own error rather than replacing it ([Kopinsky, Pientka, Si, 2024](https://arxiv.org/pdf/2408.09034)). No production OCaml, Haskell or Rust compiler runs MaxSMT localization by default as far as these sources show.
- **Flows instead of points (2023).** Bhanuka, Parreaux, Binder and Brachthäuser present errors as "faulty data flows", sequences of locations along which a type travelled into a conflict, for subtyping-based inference and Hindley-Milner. Their user study "does not show that flow-based messages improve the localization", but suggests "a real need and demand" for them ([OOPSLA 2023](https://arxiv.org/abs/2402.12637)).
- **Bidirectional type slicing (July 2026 preprint, POPL 2027).** Analysis and synthesis slices, mechanized in Agda and prototyped in Hazel, let the user choose whether to trust the annotation or the implementation; no usability claims yet ([Carroll, Madhavapeddy, Omar](https://arxiv.org/abs/2607.12197)).
- **Coding agents (June 2026).** In 2,400 trials on Shplait with qwen2.5-coder:14b, fix rates were 33.5% with only test output, 41.7% with a minimal type error, 47.8% with the proximate location and 52.8% with the full unification stack; 97.9% of type-correct fixes also passed the semantic tests. claude-haiku-4.5 fixed 92.8% to 95.7% of the original programs but only 54.0% to 69.7% once names were obfuscated ([Krishnamurthi and Flatt](https://arxiv.org/html/2606.01522v1)). More context helps agents, the opposite of the "show one location" instinct for novices.
- **LLMs as tutors (2026).** A study of 9 LLMs on an OCaml course found them strongest at fixing syntax and type errors ([Zhang, Pientka, Si, Programming 2026](https://arxiv.org/abs/2603.05646)).
- **Rust.** The next-generation trait solver became the nightly default on August 21, 2026, and the team said it had "not yet spent much time on error messages" for it, asking users to report poor diagnostics ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)). Its error path is the `BestObligation` proof-tree walk above. Stabilization progress is tracked in [[Trait Solving]].
- **Swift.** The 2025 type-checker roadmap targets solver performance; Swift 6.3 snapshots cut one project's type-check time from 34 s to 12 s, and fewer "reasonable time" failures means more programs get a real fix-based diagnostic ([Pestov](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952)).
- **GHC.** Error messages carry stable codes indexed at errors.haskell.org with examples and explanations ([Haskell Error Index](https://errors.haskell.org/messages/GHC-83865)); blame is still origin-based.

---

## ***Trade-offs & Open Problems***

---

*The hard part isn't solving the optimization; it's that "minimum" is a model of programmer behaviour, and the right answer depends on who is reading and what they will do next.*

- **Weights are a guess.** AST size works surprisingly well ([Kopinsky et al.](https://arxiv.org/pdf/2408.09034)), but the minimum-weight source still misses (3 of 20 in [OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)). Learned weights fit one course and may not transfer.
- **Ties and multiple errors.** The worked example above has a clear winner; real programs often have several equally cheap correction sets or several independent mistakes. Seminal's triage and SHErrLoc's top-k lists handle this, single-location compilers don't.
- **Cost.** MaxSMT localization is seconds to tens of seconds on student programs and still timed out on 2.9% ([Tyro](https://arxiv.org/pdf/2408.09034)); a compiler can't spend that on every error, though running it only on failure, as Helium does, keeps the normal path fast.
- **Richer type systems.** Encodings exist for core ML with let-polymorphism; type classes, GADTs and families were handled by SHErrLoc ([PLDI 2015](https://www.cs.cornell.edu/andru/papers/tc_diagnost/)), but Rust traits with associated types, lifetimes and coherence, or Swift overloads, have no optimal localizer.
- **Trusting annotations.** Every method treats user annotations as hard by default. Yet annotations can be the bug; bidirectional slicing cites prior work finding 49% of [[Gradual Typing|gradual-typing]] annotations incorrect and lets the user pick the side to trust ([arXiv 2607.12197](https://arxiv.org/abs/2607.12197)).
- **Evaluation bias.** "Next compiling revision" labels favour the compiler students used ([Kopinsky et al.](https://arxiv.org/pdf/2408.09034)); expert labels are few (20 to 42 programs). A flow-based message study could not show a localization gain ([OOPSLA 2023](https://arxiv.org/abs/2402.12637)).
- **Two audiences.** Novices may need one confident location; agents did better with the whole unification history ([Krishnamurthi and Flatt](https://arxiv.org/html/2606.01522v1)). A compiler may need different outputs for each, much as [[Language Servers and IDE Tooling|language servers]] already separate human and machine views.
- **Incremental editors.** In an IDE the program changes keystroke by keystroke; re-solving a MaxSMT problem per edit needs the [[Incremental Computation|incremental]] machinery that ordinary type checking already uses.

---

## ***Resources***

---

*Start with Zhang and Myers for the probabilistic view and Pavlinovic, King and Wies for the solver view; Seminal and Helium are the clearest accounts of practical heuristics.*

**Papers**
- Mitchell Wand, [Finding the Source of Type Errors (POPL 1986)](https://bibtex.github.io/POPL-1986-Wand.html).
- Oukseh Lee, Kwangkeun Yi, [Proofs about a Folklore Let-Polymorphic Type Inference Algorithm (TOPLAS 1998)](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf).
- Christian Haack, J. B. Wells, [Type Error Slicing in Implicitly Typed Higher-Order Languages (ESOP 2003)](https://bibtex.github.io/ESOP-2003-HaackW.html).
- Vincent Rahli, J. B. Wells, Fairouz Kamareddine, [A Constraint System for a SML Type Error Slicer (TR 2010)](https://orbilu.uni.lu/bitstream/10993/22673/1/HW-MACS-TR-0079.pdf).
- Jurriaan Hage, Bastiaan Heeren, [Heuristics for Type Error Discovery and Recovery](https://cs.ou.nl/members/bastiaan/hh06heuristics.pdf).
- Benjamin Lerner, Matthew Flower, Dan Grossman, Craig Chambers, [Searching for Type-Error Messages (PLDI 2007)](https://homes.cs.washington.edu/~djg/papers/seminal_pldi07.pdf).
- Danfeng Zhang, Andrew C. Myers, [Toward General Diagnosis of Static Errors (POPL 2014)](https://www.cs.cornell.edu/andru/papers/diagnostic/popl14.pdf); [SHErrLoc project](https://www.cs.cornell.edu/Projects/SHErrLoc).
- Danfeng Zhang, Andrew C. Myers, Dimitrios Vytiniotis, Simon Peyton Jones, [Diagnosing Type Errors with Class (PLDI 2015)](https://www.cs.cornell.edu/andru/papers/tc_diagnost/).
- Sheng Chen, Martin Erwig, [Systematic Identification and Communication of Type Errors (JFP 2018, extends POPL 2014)](https://par.nsf.gov/servlets/purl/10064367).
- Zvonimir Pavlinovic, Tim King, Thomas Wies, [Finding Minimum Type Error Sources (OOPSLA 2014)](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf) and [Practical SMT-Based Type Error Localization (ICFP 2015)](https://arxiv.org/pdf/1508.06836).
- Eric Seidel, Huma Sibghat, Kamalika Chaudhuri, Westley Weimer, Ranjit Jhala, [Learning to Blame (OOPSLA 2017)](https://arxiv.org/pdf/1708.07583).
- Georgios Sakkas et al., [Type Error Feedback via Analytic Program Repair (PLDI 2020)](https://pldi20.sigplan.org/details/pldi-2020-papers/45/Type-Error-Feedback-via-Analytic-Program-Repair).
- Chuqin Geng et al., [Novice Type Error Diagnosis with Natural Language Models (2022)](https://arxiv.org/abs/2210.03682).
- Ishan Bhanuka, Lionel Parreaux, David Binder, Jonathan Immanuel Brachthäuser, [Getting into the Flow (OOPSLA 2023)](https://arxiv.org/abs/2402.12637).
- Max Kopinsky, Brigitte Pientka, Xujie Si, [Modernizing SMT-Based Type Error Localization (2024)](https://arxiv.org/abs/2408.09034).
- Shriram Krishnamurthi, Matthew Flatt, [Type-Error Ablation and AI Coding Agents (2026)](https://arxiv.org/html/2606.01522v1).
- Max Carroll, Anil Madhavapeddy, Cyrus Omar, [Bidirectional Type Slicing (2026)](https://arxiv.org/abs/2607.12197).
- Yihan Zhang, Brigitte Pientka, Xujie Si, [Evaluating LLMs in the Context of a Functional Programming Course (2026)](https://arxiv.org/abs/2603.05646).

**Compiler sources**
- Pavel Yaskevich, [New Diagnostic Architecture Overview (Swift.org, 2019)](https://swift.org/blog/new-diagnostic-arch-overview/); Slava Pestov, [Roadmap for improving the type checker (2025)](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952).
- GHC, [GHC.Tc.Types.Origin](https://hackage.haskell.org/package/ghc-9.14.1/src/GHC/Tc/Types/Origin.hs); [Haskell Error Index, GHC-83865](https://errors.haskell.org/messages/GHC-83865).
- rustc, [derive_errors.rs (BestObligation)](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_trait_selection/solve/fulfill/derive_errors.rs.html); [TyKind](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_type_ir/enum.TyKind.html); [ErrorGuaranteed](https://rustc-dev-guide.rust-lang.org/diagnostics/error-guaranteed.html); [Rust 1.85 changes](https://releases.rs/docs/1.85.0/); [next solver on nightly](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/).

---

## ***Related Notes***

---

*Type error localization sits where type inference meets constraint optimization; these notes cover each side.*

- [[Type Systems and Inference]]: Hindley-Milner, unification and the constraint generation this note starts from.
- [[Bidirectional Type Checking]]: checking vs synthesis modes, which decide whether the annotation or the expression gets blamed.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the MUS/MCS duality behind slicing (MUS) and localization (MCS).
- [[MaxSAT Algorithms]]: the core-guided and hitting-set solvers that compute minimum error sources.
- [[Trait Solving]]: rustc's next solver and the proof trees `BestObligation` walks.
- [[Subtype Checking]]: subtyping constraints, the setting of the flow-based messages.
- [[Dependent and Refinement Types]]: SMT-backed type checking where errors are also unsat cores.
- [[Program Synthesis]]: Rite and counter-factual typing propose repairs, not just locations.
- [[Language Servers and IDE Tooling]]: where localized errors are shown and re-computed per edit.
- [[Incremental Computation]]: what an editor-time localizer needs to stay fast.
- [[Compiler Testing and Fuzzing]]: delta debugging and program reduction, the same "smallest failing piece" search on compiler bugs.
- [[SAT-Based Design Debugging]]: the hardware twin, localizing a bug to the cheapest set of gates.
- [[Typed Holes and Live Programming]]: Hazel's total error marking, which turns every type error into a hole so checking continues, and evaluation around holes.
