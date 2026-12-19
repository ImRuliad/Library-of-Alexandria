---
tags:
  - compilers
  - frontier
  - type-systems
  - typed-holes
  - live-programming
  - editors
  - gradual-typing
status: complete
sources:
  - https://arxiv.org/abs/1607.04180v2
  - https://arxiv.org/pdf/1805.00155
  - https://pldi21.sigplan.org/details/pldi-2021-papers/34/Filling-Typed-Holes-with-Live-GUIs
  - https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes
  - https://github.com/hazelgrove/error-localization-agda
  - https://arxiv.org/html/2409.00921v1
  - https://www.arxiv.org/abs/2504.08946
  - https://arxiv.org/abs/2508.16848v2
  - https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/73/Grove-A-Bidirectionally-Typed-Collaborative-Structure-Editor-Calculus
  - https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/28/Pantograph-A-Fluid-and-Typed-Structure-Editor
  - https://thomasporter522.github.io/pdfs/Polymorphism%20with%20Typed%20Holes.pdf
  - https://hazel.org/papers/hazel-lab-oopsla2026.pdf
  - https://arxiv.org/abs/2607.12197
  - https://hazel.org/
  - https://web.eecs.umich.edu/~comar/papers/
  - https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html
  - https://downloads.haskell.org/ghc/7.8.3/docs/html/users_guide/release-7-8-1.html
  - https://downloads.haskell.org/ghc/8.6.5/docs/html/users_guide/8.6.1-notes.html
  - https://research.chalmers.se/en/publication/517197
  - https://users.cs.northwestern.edu/~robby/icfp2018/icfpws18haskell/icfpws18haskellmain-id14-p.pdf
  - https://agda.readthedocs.io/en/v2.8.0/tools/emacs-mode.html
  - https://hackage.haskell.org/package/Agda-2.7.0/changelog
  - https://www.cse.chalmers.se/~ulfn/papers/thesis.html
  - https://idris2.readthedocs.io/en/latest/tutorial/interactive.html
  - https://lean-lang.org/doc/reference/latest/Terms/Holes
  - https://lean-lang.org/theorem%5Fproving%5Fin%5Flean4/Tactics/
  - https://www.github.com/ocaml/ocaml-lsp/blob/master/ocaml-lsp-server/docs/ocamllsp/typedHoles-spec.md
  - https://homes.cs.washington.edu/~tanimoto/site/wp-content/uploads/2024/10/LiveProgramming2013.pdf
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Hole Is|What a Hole Is]]
    - [[#Bidirectional Typing With an Unknown Type|Bidirectional Typing With an Unknown Type]]
    - [[#Levels of Liveness|Levels of Liveness]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Holes in Mainstream Compilers: GHC and OCaml|Holes in Mainstream Compilers: GHC and OCaml]]
    - [[#Holes as Goals: Agda, Idris and Lean|Holes as Goals: Agda, Idris and Lean]]
    - [[#Hazelnut: Every Edit Lands on a Typed Program|Hazelnut: Every Edit Lands on a Typed Program]]
    - [[#Marking: Total Type Error Localization|Marking: Total Type Error Localization]]
    - [[#Running Programs With Holes|Running Programs With Holes]]
    - [[#Filling Holes: GUIs, Models and Solvers|Filling Holes: GUIs, Models and Solvers]]
    - [[#Keeping It Fast and Shared|Keeping It Fast and Shared]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A typed hole is a placeholder the type checker understands: it has an expected type, a context of variables in scope, and it does not stop the rest of the program from being checked or even run. Mainstream compilers use holes as an error message; proof assistants use them as the main way to write code; Hazel uses them to give every editor state a type and a value.*

- **Holes as a question to the compiler.** In GHC, writing `_` where an expression belongs makes the compiler report the hole's type, the relevant local bindings and "valid hole fits", in-scope names whose type fits ([GHC 9.14.2 user's guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html)). OCaml's Merlin and OCaml-LSP accept `_` holes in expressions and let editors jump between them ([ocaml-lsp](https://www.github.com/ocaml/ocaml-lsp/blob/master/ocaml-lsp-server/docs/ocamllsp/typedHoles-spec.md)).
- **Holes as goals.** Agda, Idris and Lean are written by leaving holes and asking the editor for each one's goal and context, then refining, case-splitting or searching for a term ([Agda Emacs mode](https://agda.readthedocs.io/en/v2.8.0/tools/emacs-mode.html); [Idris 2 interactive editing](https://idris2.readthedocs.io/en/latest/tutorial/interactive.html)).
- **Holes everywhere: Hazel.** Hazel is "a live functional programming environment that is able to typecheck, manipulate, and even run incomplete programs" ([hazel.org](https://hazel.org/)). Its theory has four layers: edit actions that only produce typed programs (Hazelnut, POPL 2017), evaluation that continues around holes (Hazelnut Live, POPL 2019), *marking*, which turns every type error into a hole-like mark so checking never stops (POPL 2024), and incremental re-typing after each edit (OOPSLA 2025).
- **Why it matters now.** The same typed-hole context that helps a person helps a language model: feeding the expected type and relevant function headers at a hole tripled GPT-4's test pass rate on Hazel tasks ([Blinn et al., OOPSLA 2024](https://arxiv.org/html/2409.00921v1)).

---

## ***The Problem***

---

*A compiler is built to give meaning to finished programs, but a program spends most of its life unfinished. Holes are how a language gives meaning to the unfinished states so that type information and run-time feedback don't disappear while you type.*

- **The gap problem.** Languages usually define only complete, well-typed programs. When an editor is in any other state, feedback "flickers out" or "goes stale"; Omar et al. call this the temporal and perceptive gap ([Live Functional Programming with Typed Holes, POPL 2019](https://arxiv.org/pdf/1805.00155)).
- **One error hides everything after it.** A batch checker that stops at the first type error gives no types, completions or hover information for the rest of the file. [[Language Servers and IDE Tooling|Language servers]] work around this with ad hoc error recovery; Hazel's aim is to make recovery part of the type system, with proofs ([Zhao et al., POPL 2024](https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes)).
- **Syntax errors are holes too.** Missing operands, operators and delimiters break parsing before typing even starts. Recent work treats them as "obligations" the editor shows to the programmer rather than discarding code ([Moon et al., OOPSLA 2025](https://arxiv.org/abs/2508.16848v2)); see [[Lexing and Parsing]] for classic recovery.
- **Run-time feedback stops at the first hole.** Even languages that check holes (GHC with `-fdefer-typed-holes`) treat a hole at run time like `undefined`: evaluating it ends the program with the hole's message ([GHC user's guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html)). Live programming wants results *around* the hole.
- **Models fill holes now.** Code assistants complete code at a cursor, which is a hole, but usually see only nearby text. The type and binding context at that hole is exactly what they lack ([Blinn et al.](https://arxiv.org/html/2409.00921v1)).

---

## ***Foundations***

---

*Three ideas carry the topic: a hole is a term or type with an unknown part that the checker tracks rather than rejects; bidirectional typing tells you what type a hole must have; and "liveness" measures how quickly a running program reflects an edit.*

### What a Hole Is

| Kind | Written as | Meaning |
|---|---|---|
| Empty expression hole | `_` (GHC, OCaml), `?` or `{! !}` (Agda), `?name` (Idris), `?_` (Lean), `⦇⦈` (Hazel) | "An expression goes here." The checker reports the expected type and context. |
| Non-empty hole | `⦇e⦈` (Hazel) | "This expression `e` doesn't fit here yet." The term is kept and checked internally, but its type mismatch is deferred ([Hazelnut](https://arxiv.org/abs/1607.04180v2)). |
| Type hole | `_` in a type (GHC partial signatures), `?` (Hazel) | "A type goes here." In Hazel this is the *unknown type* from [[Gradual Typing|gradual typing]] ([Omar et al., POPL 2019](https://arxiv.org/pdf/1805.00155)). |
| Metavariable | `_` in Agda and Lean terms | "Infer this." A unification variable the checker must solve; an unsolved one is an error ([Lean reference](https://lean-lang.org/doc/reference/latest/Terms/Holes)). |

The difference between the last row and the others matters. A Lean `_` is a *natural* hole that unification is expected to fill; `?_` is a *synthetic* hole that is "never solved by unification" and becomes a goal for the user ([Lean reference](https://lean-lang.org/doc/reference/latest/Terms/Holes)). Agda's design goes back to Norell's thesis, where omitted terms become metavariables solved during checking and interaction points are holes the user fills ([Norell 2007](https://www.cse.chalmers.se/~ulfn/papers/thesis.html); see [[Dependent and Refinement Types]]).

### Bidirectional Typing With an Unknown Type

Hazel's checker is [[Bidirectional Type Checking|bidirectional]]: each expression either *synthesizes* a type ($\Gamma \vdash e \Rightarrow \tau$) or is *analyzed* against an expected one ($\Gamma \vdash e \Leftarrow \tau$). Holes add an unknown type $?$ and a *consistency* relation $\sim$ in place of equality, where $? \sim \tau$ for every $\tau$ ([Hazelnut](https://arxiv.org/abs/1607.04180v2); [POPL 2019](https://arxiv.org/pdf/1805.00155)). The key rules, in the style of Hazelnut:

$$\frac{}{\Gamma \vdash \text{⦇⦈} \Rightarrow ?} \qquad \frac{\Gamma \vdash e \Rightarrow \tau}{\Gamma \vdash \text{⦇}e\text{⦈} \Rightarrow ?} \qquad \frac{\Gamma \vdash e \Rightarrow \tau' \quad \tau \sim \tau'}{\Gamma \vdash e \Leftarrow \tau}$$

*In words: an empty hole has unknown type; a non-empty hole checks its contents on their own terms but presents an unknown type to the outside; and an expression passes a check if the type it synthesizes is merely consistent with the expected type, so unknowns never cause a failure.*

This is why "what type should go here?" has an answer: if a hole sits in analysis position, the expected type $\tau$ pushed into it *is* the hole's type. If it sits in synthesis position (say, as the function in an application), the answer is just $?$. The [[Type Error Localization]] note covers how this same choice of where to push types decides where errors are reported.

### Levels of Liveness

Tanimoto's 1990 hierarchy, extended in 2013, is the usual vocabulary for "how live" a system is ([Tanimoto 2013](https://homes.cs.washington.edu/~tanimoto/site/wp-content/uploads/2024/10/LiveProgramming2013.pdf)):

| Level | Name | What the computer does |
|---|---|---|
| 1 | Informative | The picture of the program documents it but does not run |
| 2 | Significant | The representation can be run, when the programmer asks |
| 3 | Responsive | Each edit triggers re-execution after a short wait |
| 4 | Live | Execution continues with the edited program while it runs |
| 5 | Tactically predictive | The system runs likely next versions alongside the current one |
| 6 | Strategically predictive | The system infers the intended behaviour and synthesizes it |

The level names are the usual short labels (levels 1 to 4 from the 1990 paper); the 2013 text read for this note describes levels 2 to 6 in prose. Holes are what let a level-3 or level-4 system stay live through incomplete states, and levels 5 and 6 are close to what [[Program Synthesis]] and LLM completion at a hole now attempt.

---

## ***How We Got Here***

---

*Holes started as proof goals in dependently typed languages, moved into GHC as an error message with suggestions, and became a full semantics for incomplete programs in the Hazel project, whose papers since 2017 have added running, marking, GUIs, collaboration, incrementality and LLMs one layer at a time.*

```mermaid
timeline
    title Typed holes and live programming
    1990 : Tanimoto's levels of liveness
    2007 : Norell's Agda thesis, metavariables and interaction points
    2014 : GHC 7.8 typed holes on by default
    2017 : Hazelnut, typed structure editor calculus (POPL)
    2018 : GHC 8.6 valid hole fits
    2019 : Hazelnut Live, evaluation around holes (POPL)
    2021 : Livelits, filling holes with GUIs (PLDI)
    2024 : Marked lambda calculus (POPL) : Typed holes for LLMs (OOPSLA) : Agda 2.7 Mimer
    2025 : Grove and Pantograph (POPL) : Incremental bidirectional typing (OOPSLA) : Syntactic obligations (OOPSLA)
    2026 : Lively typed tables (OOPSLA) : Bidirectional type slicing (POPL 2027)
```

| Year | Work | What it added |
|---|---|---|
| 1990, 2013 | Tanimoto, levels of liveness | Vocabulary for live programming ([2013 paper](https://homes.cs.washington.edu/~tanimoto/site/wp-content/uploads/2024/10/LiveProgramming2013.pdf)) |
| 2007 | Norell, Agda 2 | Holes as interaction points in a dependently typed language ([thesis](https://www.cse.chalmers.se/~ulfn/papers/thesis.html)) |
| 2014 | GHC 7.8.1 | `-fwarn-typed-holes` on by default, reporting "the types of unbound variables"; the notes cite Agda's holes as the model ([release notes](https://downloads.haskell.org/ghc/7.8.3/docs/html/users_guide/release-7-8-1.html)) |
| 2017 | Hazelnut (POPL) | Bidirectionally typed structure editor; edits that would break typing wrap the term in a hole ([arXiv](https://arxiv.org/abs/1607.04180v2)) |
| 2018 | GHC 8.6.1 and Gissurarson | "Valid hole fits and refinement hole fits" in error messages ([8.6.1 notes](https://downloads.haskell.org/ghc/8.6.5/docs/html/users_guide/8.6.1-notes.html); [Haskell Symposium 2018](https://research.chalmers.se/en/publication/517197)) |
| 2019 | Hazelnut Live (POPL) | Evaluation around holes, hole closures, fill-and-resume ([arXiv](https://arxiv.org/pdf/1805.00155)) |
| 2021 | Livelits (PLDI) | Holes filled by user-defined GUIs that see live closures ([PLDI](https://pldi21.sigplan.org/details/pldi-2021-papers/34/Filling-Typed-Holes-with-Live-GUIs)) |
| 2024 | Marked lambda calculus (POPL, Distinguished Paper) | Total type error localization and recovery ([POPL](https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes)) |
| 2024 | Typed holes for LLMs (OOPSLA, Distinguished Paper) | Language-server context at holes for code models ([arXiv](https://arxiv.org/html/2409.00921v1)) |
| 2024 | Agda 2.7.0 | "Mimer, a re-implementation of the "auto" term synthesizer, replaces Agsy" ([changelog](https://hackage.haskell.org/package/Agda-2.7.0/changelog)) |
| 2025 | Polymorphism with typed holes (TFP 2024 proceedings) | System F-style polymorphism in Hazelnut Live ([paper](https://thomasporter522.github.io/pdfs/Polymorphism%20with%20Typed%20Holes.pdf)) |
| 2025 | Grove, Pantograph (POPL) | Collaborative and "fluid" typed structure editing |
| 2025 | Incremental bidirectional typing (OOPSLA, Distinguished Paper) | 275.96x faster than re-checking from scratch on a stress test ([arXiv](https://www.arxiv.org/abs/2504.08946)) |
| 2025 | Syntactic completions (OOPSLA) | Syntax errors as visible obligations in the tylr editor ([arXiv](https://arxiv.org/abs/2508.16848v2)) |
| 2026 | Hazel Lab (OOPSLA) | Typed tables with "live typing" and rich probes ([paper](https://hazel.org/papers/hazel-lab-oopsla2026.pdf)) |
| 2026 | Bidirectional type slicing | Accepted to POPL 2027 in November 2026 ([hazel.org](https://hazel.org/); [arXiv](https://arxiv.org/abs/2607.12197)) |

---

## ***How It Works***

---

*There are three working designs: holes as a compile error that carries suggestions (GHC, OCaml), holes as goals in an interactive proof loop (Agda, Idris, Lean), and holes as a first-class part of the language's static and dynamic semantics (Hazel). The Hazel design is the one with formal guarantees about incomplete programs.*

### Holes in Mainstream Compilers: GHC and OCaml

*GHC treats a hole as a type error with an unusually helpful message, and can defer it to run time.*

The user's guide example ([GHC 9.14.2](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html)):

```haskell
f :: a -> a
f x = _
```

GHC reports, in part, `Found hole '_' with type: a`, lists the relevant bindings, and offers `Valid hole fits include x :: a (bound at hole.hs:2:3)`.

- **Syntax.** `_` or any identifier starting with an underscore, such as `_foo`. No extension is needed; any unbound identifier is also treated as a hole, with a less detailed message.
- **Deferral.** `-fdefer-typed-holes` turns hole errors into warnings; the hole then "behaves like `undefined`" and evaluating it prints the same message. `-fdefer-type-errors` implies it.
- **Hole fits.** By default up to 6 fits are shown (`-fmax-valid-hole-fits`). `-frefinement-level-hole-fits=n` also suggests fits that need up to `n` more holes, such as `foldl1 _`.
- **How fits are found.** Candidates are the in-scope global and local names (minus `undefined` and friends). For each, GHC runs a subsumption check of the candidate's type against the hole's type, adds the hole's relevant constraints and the givens it is nested under, and keeps the candidate if the simplifier finds the constraints "soluble". Refinement fits search for type `a1 -> ... -> aN -> t` with fresh variables instead of the hole type `t`. Fits are sorted by the size of their type applications, or with `-fsort-by-subsumption-hole-fits`, more specific fits first ([Gissurarson, Haskell Symposium 2018](https://users.cs.northwestern.edu/~robby/icfp2018/icfpws18haskell/icfpws18haskellmain-id14-p.pdf)).

**OCaml** has no hole in the core language: a file with `_` in expression position "is not valid OCaml". Merlin and OCaml-LSP still type it, and the `ocamllsp/typedHoles` request returns every hole's range so an editor can move between them. Merlin's `destruct` generates holes, for example `match Some 1 with Some _ -> _ | None -> _`, where only the first `_` is a pattern wildcard ([ocaml-lsp spec](https://www.github.com/ocaml/ocaml-lsp/blob/master/ocaml-lsp-server/docs/ocamllsp/typedHoles-spec.md)).

### Holes as Goals: Agda, Idris and Lean

*In dependently typed languages the type of a hole is often a precise specification, so the editor can propose or even find the term.*

The Idris 2 tutorial's `vzipWith` shows the loop ([Idris 2 docs](https://idris2.readthedocs.io/en/latest/tutorial/interactive.html)):

```idris
vzipWith : (a -> b -> c) -> Vect n a -> Vect n b -> Vect n c
vzipWith f xs ys = ?vzipWith_rhs
```

1. **Case split** `xs` into `[]` and `x :: xs`. Splitting `ys` in the empty case leaves only `[]`, because the other case is ruled out by unification on the length `n`.
2. **Add missing** gives `vzipWith f (x :: xs) (y :: ys) = ?vzipWith_rhs_2`.
3. **Proof search** on `?vzipWith_rhs_2` finds the only fit: `f x y :: vzipWith f xs ys`.

The type did the work: because lengths are in the type, the empty-vs-non-empty mismatch case cannot be written, and the result must be a cons of the right length.

| System | Hole syntax | Main commands |
|---|---|---|
| Agda | `?`, `{! !}` | `C-c C-,` goal type and context; `C-c C-SPC` give; `C-c C-r` refine; `C-c C-c` case split; `C-c C-a` auto ([Emacs mode](https://agda.readthedocs.io/en/v2.8.0/tools/emacs-mode.html)) |
| Idris 2 | `?name` | `:t` on a hole shows context and expected type; `:cs`, `:am`, `:ps`, `:mw` ([docs](https://idris2.readthedocs.io/en/latest/tutorial/interactive.html)) |
| Lean 4 | `?_`, `sorry` | Synthetic holes become goals in tactics such as `refine` ([reference](https://lean-lang.org/doc/reference/latest/Terms/Holes)); `sorry` closes a goal with a warning ([TPIL](https://lean-lang.org/theorem%5Fproving%5Fin%5Flean4/Tactics/)) |

Agda's automatic search was rewritten in 2.7.0: Mimer replaced the older Agsy ([changelog](https://hackage.haskell.org/package/Agda-2.7.0/changelog)). Agda highlights unsolved metavariables and constraints in yellow rather than refusing the file, so a module with holes is checked but marked unfinished ([Emacs mode](https://agda.readthedocs.io/en/v2.8.0/tools/emacs-mode.html)). Lean's `sorry` plays the same role for proofs, and is why "declaration uses 'sorry'" matters when checking AI-written proofs (see [[Proof Assistant Kernels]] and [[Autoformalization]]).

### Hazelnut: Every Edit Lands on a Typed Program

*Hazelnut is a calculus of editor actions, not of programs: it proves that every action takes a well-typed incomplete program to another well-typed incomplete program.*

- **The model.** "A small bidirectionally typed lambda calculus extended with holes and a cursor", with edit actions (move, construct, delete, and so on) defined as a judgment over cursor-annotated terms ([Hazelnut, POPL 2017](https://arxiv.org/abs/1607.04180v2)).
- **Automatic holes.** Building strictly outside-in would be rigid, so when the user constructs a term whose type conflicts with the expected type, the action places it inside a non-empty hole. This "safely defers the type consistency check until the term inside the hole is finished".
- **Guarantee.** The metatheory is mechanized in Agda; the central property is that actions preserve well-typedness, so there are no editor states without a type.

```mermaid
flowchart LR
    A["Edit action"] --> B["Hazelnut action semantics"]
    B --> C["Marked, typed incomplete program"]
    C --> D["Elaborate: insert casts and hole closures"]
    D --> E["Evaluate around holes"]
    E --> F["Indeterminate result plus hole closures"]
    F --> G["Live context inspector, probes, livelits"]
    G --> A
    C --> H["Editor services: types, completions, LLM context"]
```

### Marking: Total Type Error Localization

*Text editing can produce any program, so Hazel cannot rely on edit actions alone. Marking is a total function that takes any program, finds every type error, and wraps it in a mark that behaves like a hole, so the checker always finishes with a typed result.*

The [[Type Error Localization]] note asks *which* constraint to blame. Marking asks a different question: how to blame errors so that checking continues and every other part of the program still gets accurate types.

- **The calculus.** The marked lambda calculus is "the first comprehensive formal account of total type error localization and recovery", built on a gradual bidirectional type system and "a total procedure for marking arbitrary unmarked expressions" ([Zhao, Maroof, Dukkipati, Blinn, Pan, Omar, POPL 2024](https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes)).
- **Theorems (mechanized in Agda).** *Totality*: every unmarked expression can be marked, in both synthesis and analysis mode. *Well-formedness*: the marked result is well-typed and erasing the marks gives back the original program. *Unicity*: the marking is unique ([error-localization-agda](https://github.com/hazelgrove/error-localization-agda)).
- **Where errors go.** Because the system is bidirectional, localization follows local type information predictably. Inference is a separate "type-hole-filling layer" on top; "errors arising from inconsistent unification constraints are localized exclusively to type and expression holes", and the user can push an error downstream by accepting a suggested partial filling ([POPL 2024](https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes)).

An illustrative example (written for this note, not taken from the paper):

```
let inc = fun (x : Int) -> x + 1 in
let a = inc true in      (* true is analyzed against Int: inconsistent *)
let b = inc 2 in         (* fine: b : Int *)
c + b                    (* c is unbound *)
```

Marking wraps `true` with an "inconsistent with Int" mark and `c` with a "free variable" mark. Each mark then behaves like a non-empty hole with unknown type, so `a` still gets type `Int` (from `inc`'s return type), `b` gets `Int`, and the final `+` still checks `b`. A first-error checker would have stopped at `true` and said nothing about `b` or `c`.

### Running Programs With Holes

*Hazelnut Live gives programs with holes a dynamic semantics: evaluation continues around each hole, and each hole in the result carries the environment it was reached in.*

- **Elaboration.** The external program elaborates to an internal language that inserts *casts* (from gradual typing) and *hole closures*. A failed cast acts like a hole too: evaluation continues past it instead of aborting ([Omar, Voysey, Chugh, Hammer, POPL 2019](https://arxiv.org/pdf/1805.00155)).
- **Indeterminate results.** A result can be "rooted at expression holes and failed casts". The paper's grades example has a weighted average that ends `30.0 * hw + ⦇⦈`. Mapping it over three students still returns three partly computed results, shown as `2640.0 + ⦇⦈` and so on, and the large magnitudes reveal that `30.0` should have been `0.30` before the hole is ever filled.
- **Hole closures.** "A hole instance paired with an environment": each time evaluation reaches a hole it records the values of the variables in scope. The live context inspector shows, for a chosen hole instance, what `hw` and the other variables were.
- **Fill-and-resume.** Filling a hole resumes evaluation from the indeterminate result instead of re-running, justified by a commutativity theorem for pure programs. Hole environments act as the delayed substitutions of contextual modal type theory.

$$\text{eval}\big([d/u]\,e\big) \;\equiv\; \text{eval}\big([d/u]\,\text{eval}(e)\big)$$

*Roughly, in words (this is a simplified rendering of the paper's theorem): filling hole $u$ with $d$ and then running the program gives the same answer as running the incomplete program, filling $u$ in its result (using each closure's environment), and running the rest. That is what makes resuming safe.*

- **Polymorphism.** Type holes weaken parametricity. Polymorphic Hazelnut Live adds System F-style type abstraction and shows that complete programs behave parametrically, and gradual ones do whenever they terminate successfully, instead of raising extra cast errors ([Chen, Porter, Omar, TFP 2024 proceedings, 2025](https://thomasporter522.github.io/pdfs/Polymorphism%20with%20Typed%20Holes.pdf)).

### Filling Holes: GUIs, Models and Solvers

*A typed hole with a context is a well-posed question, so many things can answer it: a GUI, a proof search, a list of fits, or a language model.*

- **Livelits (PLDI 2021).** User-defined GUIs that fill holes of types like colours, plots and tables. They contain "typed, lexically scoped" splices and give live feedback because "the system continuously gathers closures associated with the hole that the livelit is filling" ([Omar, Moon, Blinn, Voysey, Collins, Chugh](https://pldi21.sigplan.org/details/pldi-2021-papers/34/Filling-Typed-Holes-with-Live-GUIs)).
- **Proof and term search.** Agda's Mimer, Idris's `:ps`, GHC's refinement hole fits. All search for terms whose type fits the hole, using the context the checker already computed.
- **Language models (OOPSLA 2024).** The Hazel language server gives the model the expected type at the hole, the type definitions it depends on, and function headers chosen by a type-directed relevance score, then feeds syntax and type errors back for up to two rounds. On MVUBench (five model-view-update apps written to avoid training-data contamination), types plus headers had "a large multiplicative effect, increasing test performance threefold" for GPT-4; for StarCoder2-15B, types alone raised correct solutions "by an order of magnitude". TypeScript gains were smaller (headers about 1.5x versus about 3x in Hazel), and a vector-retrieval baseline did worse. The authors propose *ChatLSP*, an LSP extension for exposing hole context ([Blinn, Li, Kim, Omar](https://arxiv.org/html/2409.00921v1)). Compare type-constrained decoding in [[Grammar-Constrained Decoding]], which uses types to mask tokens rather than to build the prompt.
- **Synthesis.** Filling a hole from a specification is the classic sketching problem ([[Program Synthesis]]); POPL 2026 work on choosing which hole to fill next is covered there.

### Keeping It Fast and Shared

*An editor re-types the program after every keystroke and, increasingly, merges edits from several people or agents. The 2025 Hazel papers make both of those incremental and conflict-tolerant.*

- **Incremental bidirectional typing (OOPSLA 2025).** Updates type information, including error marks and each expression's expected and actual type, as a small-step propagation through the annotated program. Bound variables point to binders, and order-maintenance structures keep those pointers current and prioritize propagation. Agda proves it equivalent to re-checking from scratch; the OCaml implementation is 275.96x faster than from-scratch re-analysis on a large stress test ([Porter, Kirisame, Wei, Panchekha, Omar](https://www.arxiv.org/abs/2504.08946)). See [[Incremental Computation]] for the general technique.
- **Grove (POPL 2025).** A collaborative structure editor calculus whose edits commute, so the repository is a commutative replicated data type and needs no three-way merge. Merge conflicts are "represented explicitly using holes and references between trees", and a totality property for error localization means "all editor states in Grove are statically meaningful" ([Adams et al.](https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/73/Grove-A-Bidirectionally-Typed-Collaborative-Structure-Editor-Calculus)).
- **Pantograph (POPL 2025).** A typed structure editor from Maryland that tackles "viscosity", the need to temporarily break structure while editing, by letting users cut and paste typed one-hole contexts, with a user study against a text editor ([Prinz, Blanchette, Lampropoulos](https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/28/Pantograph-A-Fluid-and-Typed-Structure-Editor)).
- **Syntactic obligations (OOPSLA 2025).** For text-like editing, tylr's parser completes malformed input by inserting obligations (missing operands, operators, delimiters) and ranks completions by "minimizing obligations", then shows them to the user ([Moon, Blinn, Porter, Omar](https://arxiv.org/abs/2508.16848v2)).

### Comparison

| | GHC / OCaml | Agda / Idris / Lean | Hazel |
|---|---|---|---|
| What a hole is | An error with a helpful message | A goal to be solved interactively | A term with unknown type, in the semantics |
| Rest of file checked? | Yes, errors are collected | Yes, holes are highlighted | Yes, provably (marking totality) |
| Can it run? | Only with deferral; reaching the hole aborts | Holes stay unfinished goals; Lean accepts `sorry` with a warning | Yes, evaluation continues around holes |
| Fill help | Valid and refinement hole fits | Refine, case split, proof search | Livelits, LLM context, partial fillings |
| Formal guarantee | None for incomplete programs | Kernel soundness for completed parts | Mechanized in Agda for each layer |

---

## ***Where It Is Now***

---

*As of December 2026, typed holes are standard in GHC and the proof assistants and a research centrepiece in Hazel, whose 2026 work moved from core calculi to applications (tables, proofs) and to explaining types; the open question is whether mainstream language servers adopt the guarantees.*

- **Hazel (Dec 2026).** Runs in the browser; an open-source project of the Future of Programming Lab at the University of Michigan. Recent news on [hazel.org](https://hazel.org/): Bidirectional Type Slicing accepted to POPL 2027 (Nov 2026); Hazel Lab at OOPSLA 2026 and "Proof Interfaces for Exploratory Mathematics" at SPLASH-E 2026 (Oct 2026). Related tools listed there include Hazel Prover, Hazel Deriver (VL/HCC 2025), Hazel Assistant and tylr.
- **Hazel Lab (OOPSLA 2026).** Tables as sequences of labeled tuples with gradually typed operations; "live typing" feeds run-time types back to the static checker, and "rich probes" show tables that users edit directly, with the system inserting a hole where an action needs more input. It expresses all 49 B2T2 table signatures (base Hazel: 17) and enforces 38 of 142 postconditions statically, 96 with live typing; the user study had seven participants, all experienced functional programmers ([Bandukwala and Omar](https://hazel.org/papers/hazel-lab-oopsla2026.pdf)).
- **Bidirectional type slicing (POPL 2027).** Synthesis slices explain why a term has a type; analysis slices explain why the context demands one. Slices are themselves partial programs with holes, prototyped in Hazel ([Carroll, Madhavapeddy, Omar](https://arxiv.org/abs/2607.12197); details in [[Type Error Localization]]).
- **GHC.** The 9.14.2 user's guide still documents the hole-fit flags that arrived with 8.6, with fits capped at 6 by default ([GHC docs](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html)).
- **Agda and OCaml tooling.** Agda 2.8.0 documents the same interaction commands, with Mimer as `auto` since 2.7.0. OCaml-LSP still marks its typed-holes request as a custom extension that "may change or be removed" ([spec](https://www.github.com/ocaml/ocaml-lsp/blob/master/ocaml-lsp-server/docs/ocamllsp/typedHoles-spec.md)).
- **LLMs.** ChatLSP remains a proposal; the vault's [[Coding Agents]] note covers how agents get context today, mostly from text search and compiler errors rather than hole types.

---

## ***Trade-offs & Open Problems***

---

*Holes buy meaning for incomplete programs at the cost of a more complex type system and runtime, and the strongest results so far live in a research language with structure-aware editing.*

- **[[Gradual Typing|Gradual typing]]'s price.** Using the unknown type for holes brings casts, cast failures and weakened parametricity into an otherwise static language ([Chen, Porter, Omar](https://thomasporter522.github.io/pdfs/Polymorphism%20with%20Typed%20Holes.pdf)). The dynamic gradual guarantee for polymorphism is left as future work there.
- **Which errors become marks.** Marking is total and unique for a given bidirectional system, but where an error lands still depends on that system's choice of what to synthesize and what to check, which is the order-bias problem from [[Type Error Localization]] in a new form. Bidirectional type slicing is one answer: show both sides.
- **Scaling to real languages.** Hazel's language is ML-like and small. Type classes, traits, effects and dependent types each need their own account of holes; polymorphism alone took a dedicated paper.
- **Effects and fill-and-resume.** The commutativity theorem is for pure programs. With mutation, I/O or concurrency, resuming from a recorded state may not match a fresh run.
- **Structure versus text.** Structure editors give the strongest guarantees but have "viscosity" ([Pantograph](https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/28/Pantograph-A-Fluid-and-Typed-Structure-Editor)); text editors need recovery like tylr's obligations, which rank completions heuristically.
- **Evidence from users.** The user studies are small (Hazel Lab: seven expert participants) and LLM results come from one five-app benchmark, which the authors call narrow ([Blinn et al.](https://arxiv.org/html/2409.00921v1)).
- **Adoption.** Mainstream compilers report holes as errors with suggestions; none has adopted total marking or evaluation around holes. A standard LSP request for hole context (ChatLSP, OCaml's custom request) does not yet exist.

---

## ***Resources***

---

*Read Hazelnut Live first for the big picture, then the marked lambda calculus for the static side; the GHC user's guide and Idris tutorial are the quickest hands-on introductions.*

**Hazel papers**
- Cyrus Omar, Ian Voysey, Michael Hilton, Jonathan Aldrich, Matthew A. Hammer, [Hazelnut: A Bidirectionally Typed Structure Editor Calculus (POPL 2017)](https://arxiv.org/abs/1607.04180v2).
- Cyrus Omar, Ian Voysey, Ravi Chugh, Matthew A. Hammer, [Live Functional Programming with Typed Holes (POPL 2019)](https://arxiv.org/pdf/1805.00155).
- Cyrus Omar, David Moon, Andrew Blinn, Ian Voysey, Nick Collins, Ravi Chugh, [Filling Typed Holes with Live GUIs (PLDI 2021)](https://pldi21.sigplan.org/details/pldi-2021-papers/34/Filling-Typed-Holes-with-Live-GUIs).
- Eric Zhao, Raef Maroof, Anand Dukkipati, Andrew Blinn, Zhiyi Pan, Cyrus Omar, [Total Type Error Localization and Recovery with Holes (POPL 2024)](https://popl24.sigplan.org/details/POPL-2024-popl-research-papers/70/Total-Type-Error-Localization-and-Recovery-with-Holes); [Agda mechanization](https://github.com/hazelgrove/error-localization-agda).
- Andrew Blinn, Xiang Li, June Hyung Kim, Cyrus Omar, [Statically Contextualizing Large Language Models with Typed Holes (OOPSLA 2024)](https://arxiv.org/html/2409.00921v1).
- Adam Chen, Thomas Porter, Cyrus Omar, [Polymorphism with Typed Holes (TFP 2024 proceedings, 2025)](https://thomasporter522.github.io/pdfs/Polymorphism%20with%20Typed%20Holes.pdf).
- Thomas J. Porter, Marisa Kirisame, Ivan Wei, Pavel Panchekha, Cyrus Omar, [Incremental Bidirectional Typing via Order Maintenance (OOPSLA 2025)](https://www.arxiv.org/abs/2504.08946).
- David Moon, Andrew Blinn, Thomas J. Porter, Cyrus Omar, [Syntactic Completions with Material Obligations (OOPSLA 2025)](https://arxiv.org/abs/2508.16848v2).
- Michael D. Adams et al., [Grove (POPL 2025)](https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/73/Grove-A-Bidirectionally-Typed-Collaborative-Structure-Editor-Calculus).
- Alexander Bandukwala, Cyrus Omar, [Interactive Data Analysis with Lively Typed Tables (OOPSLA 2026)](https://hazel.org/papers/hazel-lab-oopsla2026.pdf).
- Max Carroll, Anil Madhavapeddy, Cyrus Omar, [Bidirectional Type Slicing (POPL 2027)](https://arxiv.org/abs/2607.12197).
- [Hazel project site](https://hazel.org/); [Cyrus Omar's paper list](https://web.eecs.umich.edu/~comar/papers/).

**Other papers**
- Jacob Prinz, Henry Blanchette, Leonidas Lampropoulos, [Pantograph: A Fluid and Typed Structure Editor (POPL 2025)](https://popl25.sigplan.org/details/POPL-2025-popl-research-papers/28/Pantograph-A-Fluid-and-Typed-Structure-Editor).
- Matthías Páll Gissurarson, [Suggesting Valid Hole Fits for Typed-Holes (Haskell Symposium 2018)](https://research.chalmers.se/en/publication/517197).
- Ulf Norell, [Towards a Practical Programming Language Based on Dependent Type Theory (PhD thesis, 2007)](https://www.cse.chalmers.se/~ulfn/papers/thesis.html).
- Steven L. Tanimoto, [A Perspective on the Evolution of Live Programming (2013)](https://homes.cs.washington.edu/~tanimoto/site/wp-content/uploads/2024/10/LiveProgramming2013.pdf).

**Documentation**
- GHC, [Typed Holes (9.14.2 user's guide)](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/typed_holes.html); [7.8.1 release notes](https://downloads.haskell.org/ghc/7.8.3/docs/html/users_guide/release-7-8-1.html); [8.6.1 release notes](https://downloads.haskell.org/ghc/8.6.5/docs/html/users_guide/8.6.1-notes.html).
- Agda, [Emacs mode (2.8.0)](https://agda.readthedocs.io/en/v2.8.0/tools/emacs-mode.html); [2.7.0 changelog](https://hackage.haskell.org/package/Agda-2.7.0/changelog).
- Idris 2, [Interactive Editing](https://idris2.readthedocs.io/en/latest/tutorial/interactive.html).
- Lean, [Holes (language reference)](https://lean-lang.org/doc/reference/latest/Terms/Holes); [Tactics (Theorem Proving in Lean 4)](https://lean-lang.org/theorem%5Fproving%5Fin%5Flean4/Tactics/).
- OCaml-LSP, [typedHoles request](https://www.github.com/ocaml/ocaml-lsp/blob/master/ocaml-lsp-server/docs/ocamllsp/typedHoles-spec.md).

---

## ***Related Notes***

---

*Typed holes connect type checking, editors and program synthesis; these notes cover each neighbour.*

- [[Type Error Localization]]: which constraint to blame, and bidirectional type slicing in detail.
- [[Bidirectional Type Checking]]: the synthesis and checking modes that tell a hole its type.
- [[Type Systems and Inference]]: unification, bidirectional checking and gradual typing basics.
- [[Dependent and Refinement Types]]: metavariables, higher-order unification and Agda's elaboration.
- [[Language Servers and IDE Tooling]]: where hole types, fits and completions are served to editors.
- [[Incremental Computation]]: the general machinery behind re-typing after each edit.
- [[Lexing and Parsing]]: classic syntax error recovery, the problem syntactic obligations address.
- [[Program Synthesis]]: filling holes from specifications, sketching and hole ordering.
- [[Grammar-Constrained Decoding]]: type-constrained LLM decoding, the other way to use types with models.
- [[Proof Assistant Kernels]]: why a `sorry` or an unsolved goal must never reach the kernel.
- [[Autoformalization]]: AI-written proofs, where unfilled holes and `sorry` are a known failure.
- [[Coding Agents]]: how agents get program context today.
- [[Compiler Diagnostics Design]]: how compilers present errors and suggestions (planned note).
- [[Gradual Typing]]: the unknown type, casts, blame and the gradual guarantee that Hazel's hole semantics builds on.
