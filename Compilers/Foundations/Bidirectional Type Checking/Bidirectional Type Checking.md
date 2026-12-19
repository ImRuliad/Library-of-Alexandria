---
tags:
  - compilers
  - foundations
  - type-systems
  - type-inference
  - bidirectional-typing
  - diagnostics
status: complete
sources:
  - https://arxiv.org/abs/1908.05839
  - https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf
  - https://chara.epfl.ch/~odersky/papers/popl01.html
  - https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf
  - https://www.microsoft.com/en-us/research/publication/practical-type-inference-for-arbitrary-rank-types/
  - https://www.cl.cam.ac.uk/~nk480/gadt.pdf
  - https://i.cs.hku.hk/~bruno/papers/arguments-esop18.pdf
  - https://microsoft.com/en-us/research/uploads/prod/2020/01/quick-look-icfp20.pdf
  - https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html
  - https://downloads.haskell.org/ghc/9.2.4/docs/html/users_guide/9.2.4-notes.html
  - https://ghc-proposals.readthedocs.io/en/latest/proposals/0511-deep-subsumption.html
  - https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/google/docs/TypeChecker.rst
  - https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952
  - https://forums.swift.org/t/recent-improvements-to-the-type-checker/87048
  - https://forums.swift.org/t/se-0326-multi-statement-closure-parameter-result-type-inference/52964
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/expectation.rs.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/closure.rs.html
  - https://doc.rust-lang.org/error_codes/E0282.html
  - https://www.typescriptlang.org/docs/handbook/type-inference
  - https://github.com/microsoft/TypeScript/wiki/Reference-Checker-Inference/cca55dd261067a66fc76cb151d65a0340f6a464f
  - https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
  - https://leanprover-community.github.io/lean4-metaprogramming-book/main/07_elaboration.html
  - https://icfp24.sigplan.org/details/icfp-2024-papers/31/Contextual-Typing
  - https://i.cs.hku.hk/~bruno/papers/popl26.pdf
  - https://i.cs.hku.hk/~bruno/papers/popl25_hrp.pdf
  - https://arxiv.org/pdf/2607.16061
  - https://popl26.sigplan.org/details/wits-2026-papers/3/Omnidirectional-type-inference-for-ML
  - https://arxiv.org/abs/2512.07511
  - https://arxiv.org/abs/2607.12197
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Judgments Instead of One|Two Judgments Instead of One]]
    - [[#The Pfenning Recipe|The Pfenning Recipe]]
    - [[#What Makes a Good Bidirectional System|What Makes a Good Bidirectional System]]
    - [[#Worked Example: Where the Error Lands|Worked Example: Where the Error Lands]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Local Type Inference: Pierce and Turner|Local Type Inference: Pierce and Turner]]
    - [[#Higher-Rank Polymorphism: Bidirectional Plus Unification|Higher-Rank Polymorphism: Bidirectional Plus Unification]]
    - [[#Letting Arguments Go First|Letting Arguments Go First]]
    - [[#GHC|GHC]]
    - [[#Swift|Swift]]
    - [[#Rust|Rust]]
    - [[#TypeScript|TypeScript]]
    - [[#Lean and Other Elaborators|Lean and Other Elaborators]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Bidirectional type checking splits "what type does this have?" into two questions: synthesize a type from the expression, or check the expression against a type you already know. Almost every modern typed language mixes the two, and the split decides how many annotations you write and where your type errors point.*

- **Two modes.** *Synthesis* ($e \Rightarrow A$) reads a type off an expression: variables, annotated terms, function calls. *Checking* ($e \Leftarrow A$) takes a known type and confirms the expression fits it: lambdas, literals, constructors. One rule switches from checking to synthesis and compares the two types ([Dunfield & Krishnaswami, ACM CSUR 2021](https://arxiv.org/abs/1908.05839)).
- **Why languages use it.** Full inference breaks down once a type system gets rich (subtyping, higher-rank polymorphism, dependent types). Checking mode handles those features with a few annotations at function boundaries, and synthesis keeps the rest of the code annotation-free. The survey's summary: checking supports features where inference is undecidable, synthesis avoids the annotation burden of fully explicit typing, and the approach "improves error locality" ([survey](https://arxiv.org/abs/1908.05839)).
- **Where it came from.** Folklore since the 1980s, then Pierce and Turner's *local type inference* (POPL 1998, TOPLAS 2000), which named "bidirectional propagation" of expected types ([Pierce & Turner](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)). Dunfield and Krishnaswami's 2013 algorithm added higher-rank polymorphism and is now the standard starting point for new checkers.
- **In production (Dec 2026).** GHC is bidirectional with Quick Look impredicativity (GHC 9.2); Swift's constraint solver lets types flow both ways within one expression; rustc pushes an *expectation* down and uses unification inside function bodies; TypeScript calls it *contextual typing*. All four annotate function signatures and infer inside bodies.
- **Errors move.** Pushing an expected type down means the mismatch is found at the innermost subterm that violates it, not at the outer call where unification happened to fail. That is usually better, but it means the annotation is always trusted, and an annotation can be the bug ([[Type Error Localization]]).

---

## ***The Problem***

---

*Hindley-Milner inference needs no annotations, but only for a type system with no subtyping, no higher-rank types and no dependent types. Real languages want those features, and the price of full inference for them is undecidability or confusing errors.*

- **Full inference stops being possible.** Once a type system goes past Hindley-Milner, complete inference is often undecidable, so something has to give. Bidirectional checking gives up on inferring everything and asks for annotations only where the checker would otherwise have to guess; checking mode supports features where inference is undecidable ([survey](https://arxiv.org/abs/1908.05839); see [[Type Systems and Inference]] and [[Dependent and Refinement Types]]).
- **Annotations everywhere are too many.** The opposite extreme, annotating every binder, is unusable. Pierce and Turner counted roughly 160,000 lines of OCaml and found that "polymorphic instantiation (i.e., type application) is ubiquitous, occurring in every third line of code," anonymous functions appear "once per 10 lines to once per 100 lines," and local bindings "once every 12 lines" ([Pierce & Turner, TOPLAS 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)). Those are exactly the annotations a local scheme can drop.
- **Global inference reports errors far from the cause.** With unification variables threaded across a whole function, a wrong guess early on can surface as a mismatch much later. Pierce and Turner describe the greedy approach producing "mysterious errors far from the point where a suboptimal instantiation is made" ([TOPLAS 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)). The [[Type Error Localization]] note covers the long research line this started.
- **Editors need types for half-written code.** An IDE wants the expected type at the cursor to complete names and fill holes. Checking mode produces that type for free; see [[Typed Holes and Live Programming]] and [[Language Servers and IDE Tooling]].

---

## ***Foundations***

---

*Learn the four core rules, the recipe for deciding which constructs check and which synthesize, and the three properties used to judge a design. With those, any production checker reads as a variation.*

### Two Judgments Instead of One

A traditional type system has one judgment, $\Gamma \vdash e : A$, read "in context $\Gamma$, $e$ has type $A$." A bidirectional system splits it ([survey](https://arxiv.org/abs/1908.05839)):

| Judgment | Read as | Inputs | Output |
|---|---|---|---|
| $\Gamma \vdash e \Rightarrow A$ | "$e$ synthesizes $A$" | $\Gamma$, $e$ | $A$ |
| $\Gamma \vdash e \Leftarrow A$ | "$e$ checks against $A$" | $\Gamma$, $e$, $A$ | yes or no |

For the simply typed lambda calculus, five rules are enough:

$$
\frac{(x : A) \in \Gamma}{\Gamma \vdash x \Rightarrow A}\ \textsf{Var}
\qquad
\frac{\Gamma \vdash e \Leftarrow A}{\Gamma \vdash (e : A) \Rightarrow A}\ \textsf{Anno}
\qquad
\frac{\Gamma,\, x : A \vdash e \Leftarrow B}{\Gamma \vdash \lambda x.\,e \Leftarrow A \to B}\ \textsf{Lam}
$$

$$
\frac{\Gamma \vdash f \Rightarrow A \to B \qquad \Gamma \vdash e \Leftarrow A}{\Gamma \vdash f\,e \Rightarrow B}\ \textsf{App}
\qquad
\frac{\Gamma \vdash e \Rightarrow A \qquad A = B}{\Gamma \vdash e \Leftarrow B}\ \textsf{Sub}
$$

*In plain English:* a variable's type is in the context. An annotation turns a checking problem into a synthesis one. A lambda can only be checked, because you need the expected type to know what its parameter is. An application synthesizes: find the function's type first, then check the argument against its parameter. Finally, if you are asked to check something that can synthesize, synthesize it and compare. In a language with subtyping, $A = B$ in **Sub** becomes $A <: B$ (see [[Subtype Checking]]).

Read top-down, these rules are already an algorithm: each premise's inputs are known before you need them. That property, *mode-correctness*, is what makes a bidirectional system directly implementable as two mutually recursive functions, `infer` and `check` ([survey](https://arxiv.org/abs/1908.05839)).

```mermaid
flowchart TB
    App["f e : synthesize"] -->|"1. synthesize f"| F["f ⇒ A → B"]
    F -->|"2. A flows down"| E["e ⇐ A : check"]
    E -->|"3. B flows up"| Out["f e ⇒ B"]
```

### The Pfenning Recipe

*Which constructs check and which synthesize is a design choice; the recipe makes it mechanical.*

The survey attributes the standard recipe to Dunfield and Pfenning (2004) ([survey](https://arxiv.org/abs/1908.05839)):

| Kind of rule | Mode of the principal judgment | Examples |
|---|---|---|
| Introduction (builds a value of a type) | Checking | lambda, tuple, record literal, constructor, `true` |
| Elimination (uses a value) | Synthesizing | application, projection, `if` on a scrutinee, field access |
| Variable | Synthesizing | `x` |
| Annotation | Synthesizing, checks its body | `(e : A)` |

The consequence: you need an annotation exactly where an introduction form is used directly by an elimination form, the classic case being a beta-redex $(\lambda x.\,e_1)\,e_2$. In ordinary code that almost never happens, because lambdas are passed as arguments (checked against a parameter type) or bound with a signature. So the recipe asks for annotations on top-level definitions and nowhere else in typical programs.

### What Makes a Good Bidirectional System

The survey lists the criteria authors use to compare designs ([survey](https://arxiv.org/abs/1908.05839)):

- **Mode-correctness.** Some ordering of each rule's premises makes every input known before it is used.
- **Completeness (annotatability).** Every program typable in the original, non-directional system is typable bidirectionally, possibly after adding annotations.
- **Annotation character.** Annotations should be lightweight, predictable, stable under small edits, and legible.
- **Size.** Fewer rules are easier to reason about.
- **Subformula property.** Recipe-based systems "only synthesize types that are (subformulas of) annotations," so the checker never invents a type the programmer did not write. This is also why errors mention types the user recognizes.

### Worked Example: Where the Error Lands

*The same mistake, checked two ways. The bidirectional order finds it at the variable; bottom-up inference finds it at the annotation.*

```
let f : Int -> Int = \x -> not x      -- not : Bool -> Bool
```

**Bidirectional.** The annotation is known first, so the lambda is *checked*:

1. $\lambda x.\,\textsf{not}\ x \Leftarrow \textsf{Int} \to \textsf{Int}$ by **Lam**, so $x : \textsf{Int}$ and we check $\textsf{not}\ x \Leftarrow \textsf{Int}$.
2. **Sub** switches to synthesis: $\textsf{not}\ x \Rightarrow\ ?$ by **App**: $\textsf{not} \Rightarrow \textsf{Bool} \to \textsf{Bool}$, so check $x \Leftarrow \textsf{Bool}$.
3. $x \Rightarrow \textsf{Int}$, and $\textsf{Int} \neq \textsf{Bool}$. **Error at `x`: expected `Bool`, got `Int`.**

**Bottom-up inference (algorithm W style).** Infer the lambda with no help: $x : \alpha$, `not x` forces $\alpha = \textsf{Bool}$, so the lambda has type $\textsf{Bool} \to \textsf{Bool}$. Only then compare with the annotation: **Error at the whole definition: `Bool -> Bool` does not match `Int -> Int`.**

Both are "right"; they disagree about what to trust. The bidirectional order trusts the annotation and blames the body. If the annotation was the mistake, the bottom-up message was closer. Lee and Yi showed the top-down algorithm M "stops earlier" on ill-typed programs than W ([TOPLAS 1998](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf)); bidirectional checking is the modern form of that choice, and [[Type Error Localization]] covers the methods that avoid committing to one side.

---

## ***How We Got Here***

---

*Bidirectional checking was an implementer's trick for decades before it had a theory. The theory arrived in two waves: local type inference for subtyping around 2000, and complete algorithms for polymorphism from 2013 on.*

```mermaid
timeline
    title Bidirectional type checking
    1980s : Folklore among language implementers
    1996 : Coquand, checkExp and inferExp for dependent types
    1998 : Pierce and Turner, Local Type Inference (POPL; TOPLAS 2000)
         : Lee and Yi, top-down algorithm M (TOPLAS)
    2001 : Odersky, Zenger and Zenger, Colored Local Type Inference (POPL)
    2004 : Dunfield and Pfenning recipe
    2007 : Peyton Jones et al., arbitrary-rank types (JFP), basis of GHC
    2013 : Dunfield and Krishnaswami, Complete and Easy (ICFP)
    2018 : Xie and Oliveira, Let Arguments Go First (ESOP)
    2019 : Dunfield and Krishnaswami, existentials and GADTs (POPL)
    2020 : Quick Look impredicativity (ICFP), in GHC 9.2 (2021)
    2021 : Bidirectional Typing survey (ACM CSUR)
    2024 : Contextual Typing (ICFP)
    2026 : Local Contextual Type Inference (POPL)
    2027 : Fresco and Bidirectional Type Slicing (POPL)
```

- **Folklore.** The survey says bidirectional checking "was folklore among programming language developers since the 1980s," and gives Coquand (1996) as an early written example: a checker for a small dependent type theory whose Gofer code has `checkExp` and `inferExp`, with checking falling back to inference plus a conversion test ([survey](https://arxiv.org/abs/1908.05839)). That fallback is the **Sub** rule above, and it is still how dependently typed checkers work (see [[Normalization by Evaluation]]).
- **Local type inference (1998 to 2001).** Pierce and Turner wanted ML-like convenience for a language with subtyping and impredicative polymorphism, where unification does not work. Their answer was two *local* techniques: solve type arguments from nearby constraints, and propagate expected types downward ([TOPLAS 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)). Odersky, Zenger and Zenger then let *partial* type information propagate, by "coloring types to indicate propagation directions" ([POPL 2001](https://chara.epfl.ch/~odersky/papers/popl01.html)). Local type inference is now widely used in mainstream languages, though its theory stayed thin until recently ([Xue et al., POPL 2026](https://i.cs.hku.hk/~bruno/papers/popl26.pdf)).
- **Polymorphism (2004 to 2013).** Peyton Jones, Vytiniotis, Weirich and Shields used local type inference "to greatly reduce the annotation burden" of arbitrary-rank types, in a tutorial-length paper that became the base of GHC's checker ([JFP 2007](https://www.microsoft.com/en-us/research/publication/practical-type-inference-for-arbitrary-rank-types/)). Dunfield and Krishnaswami's ICFP 2013 algorithm gave a short, complete algorithm for predicative higher-rank polymorphism, which their own later work builds on ([POPL 2019 paper, citing ICFP 2013](https://www.cl.cam.ac.uk/~nk480/gadt.pdf)).
- **Richer features (2018 to 2021).** Xie and Oliveira reversed the flow at applications so arguments inform functions ([ESOP 2018](https://i.cs.hku.hk/~bruno/papers/arguments-esop18.pdf)). Dunfield and Krishnaswami extended their system to existentials, GADTs and coverage checking ([POPL 2019](https://www.cl.cam.ac.uk/~nk480/gadt.pdf); see [[Coverage Checking with Guards and GADTs]]). Quick Look brought impredicative instantiation to GHC ([ICFP 2020](https://microsoft.com/en-us/research/uploads/prod/2020/01/quick-look-icfp20.pdf)). The survey ([ACM CSUR 2021](https://arxiv.org/abs/1908.05839)) collected the field.
- **Beyond two modes (2024 on).** The Hong Kong group's contextual typing replaces "known or unknown" with a count of how much context is available ([ICFP 2024](https://icfp24.sigplan.org/details/icfp-2024-papers/31/Contextual-Typing)); see [[#Where It Is Now|Where It Is Now]].

---

## ***How It Works***

---

*The core rules fit on a page; real checkers add type-argument inference, polymorphism and overloading on top. Each production language below picks a different mix of bidirectional propagation and unification, and the mix explains its error messages.*

### Local Type Inference: Pierce and Turner

*"Local" means type information moves only between neighbouring nodes of the syntax tree, never through long-distance unification variables.*

Pierce and Turner's two techniques ([TOPLAS 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)):

1. **Local synthesis of type arguments.** At a polymorphic call `id(5)`, collect subtyping constraints from the argument types and pick the type argument that satisfies them and makes the result type as informative as possible.
2. **Bidirectional propagation.** Push expected types down from enclosing applications, so a lambda's parameter types and a local binding's type can be left off.

The known weak spot is a call that needs both at once. In `map(l, fun(x) x+2)`, the type argument of `map` would come from `l`, but the lambda is checked against `map`'s parameter type *before* that type argument is known. The paper says such calls are "not handled well," and the programmer writes either `map[Int]` or `fun(x:Int)` ([TOPLAS 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf)). Every production language below has a fix for exactly this case, and the fixes differ.

### Higher-Rank Polymorphism: Bidirectional Plus Unification

*To instantiate `forall` types without annotations, checkers add unification variables but confine them so the system stays predictable.*

Peyton Jones et al.'s system, and Dunfield and Krishnaswami's, keep the two modes and add *existential* (unification) variables $\hat\alpha$ for unknown instantiations. Dunfield and Krishnaswami's distinctive choices ([survey](https://arxiv.org/abs/1908.05839)):

- **Ordered contexts.** The context is a list that records where each $\hat\alpha$ was introduced, so a solution may only mention variables in scope at that point. "Forcing this single order avoids backtracking."
- **Greedy instantiation.** Taken from Cardelli: the first plausible solution for $\hat\alpha$ is *the* solution.
- **An application judgment.** Instead of requiring the function to synthesize an arrow, a separate judgment takes the function's (possibly polymorphic) type and the argument, instantiates `forall`s as needed, and checks the argument.

The result is still "annotate polymorphic binders, infer instantiations," and it is predicative: type variables are only instantiated with monotypes. Quick Look and Fresco (below) lift that restriction in different ways.

### Letting Arguments Go First

*The classic rule sends information from function to argument. Several systems send it the other way when the function knows nothing.*

Xie and Oliveira add an *application mode* carrying a stack of argument types: infer the argument first, push its type, then infer the function. So $(\lambda x.\,x)\ 1$ types with no annotation, because the lambda takes its parameter type from the stack, and $(\lambda f.\,(f\ 1,\ f\ \text{'c'}))\ (\lambda x.\,x)$ types because the argument's polymorphic type is passed to $f$. The cost is that some programs the classic direction accepts are now rejected and need rewriting ([ESOP 2018](https://i.cs.hku.hk/~bruno/papers/arguments-esop18.pdf)). The survey notes their application rule resembles an older "backwards" variant ([survey](https://arxiv.org/abs/1908.05839)).

The same idea shows up in production as a fix for Pierce and Turner's `map` problem: look at the arguments that *don't* need context first, solve what they determine, then check the arguments that do. TypeScript does it in two passes; GHC's Quick Look does it as a pre-pass over the whole call.

### GHC

*GHC's checker is a bidirectional, higher-rank system descended from Peyton Jones et al. (2007), with constraint solving for type classes and GADTs layered on top.*

- **Base system.** Quick Look's paper describes GHC's baseline as a bidirectional higher-rank system based on that 2007 paper ([Serrano et al., ICFP 2020](https://microsoft.com/en-us/research/uploads/prod/2020/01/quick-look-icfp20.pdf)). Type classes, GADTs and type families go through OutsideIn(X) constraint solving ([[Type Systems and Inference]]).
- **Quick Look (GHC 9.2).** Before checking a call, look at the arguments and, in checking mode, the expected result type. If they determine a polymorphic instantiation unambiguously and the type variable is *guarded* (under a type constructor, like the `a` in `[a]`), instantiate with a polytype; otherwise fall back to a monotype. In `head ids` with `ids :: [forall a. a -> a]`, the argument fixes the instantiation. The paper says "rule app-⇓ is the only rule of the expression judgement that is changed," and the implementation added about 450 lines to a roughly 90,000-line inference engine ([ICFP 2020](https://microsoft.com/en-us/research/uploads/prod/2020/01/quick-look-icfp20.pdf)). GHC 9.2 shipped "a full implementation of the Quick Look approach," replacing the "old (undefined, flaky)" `ImpredicativeTypes` ([9.2.1 notes](https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html)).
- **Simplified subsumption (GHC 9.0) and its partial reversal.** To prepare for Quick Look and make run-time behaviour predictable, GHC 9.0 dropped deep skolemisation, deep instantiation and co/contravariance of arrows from its subsumption check. Deep subsumption had made "the runtime semantics (including performance) of Haskell programs less predictable" through silent eta-expansion. Library code then needed manual eta-expansion, so proposal 511 added a `DeepSubsumption` extension, without deep instantiation ([proposal 511](https://ghc-proposals.readthedocs.io/en/latest/proposals/0511-deep-subsumption.html)). It shipped in GHC 9.2.4, on by default in Haskell2010 and Haskell98 and off in GHC2021 ([9.2.4 notes](https://downloads.haskell.org/ghc/9.2.4/docs/html/users_guide/9.2.4-notes.html)).
- **Error messages.** The checking/synthesis split is visible in every "Couldn't match expected type ... with actual type ..." message: *expected* is the type pushed down, *actual* is the one synthesized ([[Type Error Localization]]).

### Swift

*Swift checks one expression at a time with a constraint solver, so types flow both up and down inside the expression; overloading turns this into a search.*

- **Both directions.** Swift's design document: "Swift's type inference allows type information to flow in two directions," up from the leaves and down from the context, and "limits the scope of type inference to a single expression or statement" ([TypeChecker docs](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/google/docs/TypeChecker.rst)). In `var eFloat: Float = -identity(2.71828)`, the annotation reaches the literal, which becomes a `Float`.
- **Overloads are disjunctions.** Each overloaded name gets a fresh type variable and a disjunction of candidate types, for example `T0 := (Int) -> Int or T0 := (Double) -> Double`, which the solver explores ([TypeChecker docs](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/google/docs/TypeChecker.rst)). Integer literals have two default types, `Int` and `Double`, which is why mixed literal arithmetic is slow to check ([Pestov, Oct 2025](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952)).
- **Closures.** Multi-statement closures now take parameter and result types from their context ([SE-0326, accepted Nov 2021](https://forums.swift.org/t/se-0326-multi-statement-closure-parameter-result-type-inference/52964)).
- **Not going away.** The 2025 roadmap lists removing bidirectional inference as a non-goal, since that would give up "polymorphic literals, leading-dot member syntax, closures with inferred types" ([Pestov, Oct 2025](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952)).
- **Errors.** Constraints carry *locators* that record which source expression produced them, so a failed solve can point at the most specific subexpression ([TypeChecker docs](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/google/docs/TypeChecker.rst)). After an error, a slower diagnostic mode explores more choices, and on invalid input that can produce "cannot type check in reasonable time" ([Pestov, Jun 2026](https://forums.swift.org/t/recent-improvements-to-the-type-checker/87048)).

### Rust

*rustc pushes an optional expected type down each expression and runs Hindley-Milner-style unification inside a function body; function signatures are mandatory.*

- **Expectations are hints.** "When type-checking an expression, we propagate downward whatever type hint we are able in the form of an `Expectation`": `NoExpectation`, `ExpectHasType(T)` ("should have the type given (or some subtype)"), `ExpectCastableToType`, `ExpectRvalueLikeUnsized`. Only `ExpectHasType` becomes a hard constraint; the others only guide literals and coercions. For `let x: &[isize] = &[1, 2, 3];` the inner array is *not* expected to have type `[isize]`, since it is really `[isize; 3]` ([rustc `expectation.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/expectation.rs.html)).
- **Careful about what flows down.** An "as u8" cast is not pushed into `if cond {22} else {c} as u8`, because it would wrongly make `22` a `u8`; and an expectation that is just an unresolved type variable is dropped, to stop the `then` branch fixing a type the `else` branch contradicts ([`expectation.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/expectation.rs.html)).
- **Closures.** A closure's signature is deduced from its expected type; when that type is still an inference variable, rustc looks at pending `Fn`-trait obligations on it, which is how `apply(|n| n * 2, 21)` learns `n: i32` from `F: Fn(i32) -> i32` ([rustc `closure.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/closure.rs.html); [[Trait Solving]]). With no expectation, the closure's own annotations are all there is.
- **When nothing pins a type.** `let x = Vec::new();` with no later use is error E0282, "type annotations needed"; the fix is an annotation that flows down (`let x: Vec<i32>`), a turbofish, or a partial annotation such as `let x: Vec<_> = "hello".chars().rev().collect();` ([E0282](https://doc.rust-lang.org/error_codes/E0282.html)).

### TypeScript

*TypeScript calls checking mode "contextual typing" and solves type arguments in two passes so that unannotated callbacks see what the other arguments determined.*

- **Contextual typing.** "Contextual typing occurs when the type of an expression is implied by its location." In `window.onmousedown = function (mouseEvent) { ... mouseEvent.kangaroo }`, the declared handler type makes `mouseEvent` a `MouseEvent`, so the error lands on `kangaroo`. Outside a contextual position the parameter is implicitly `any` and no error is reported unless `noImplicitAny` is on. Contextual types reach call arguments, assignment right-hand sides, type assertions, object and array literal members, and `return` statements ([handbook](https://www.typescriptlang.org/docs/handbook/type-inference)).
- **Two passes at calls.** "Type parameter inference actually operates in two passes": the first skips context-sensitive arguments such as unannotated function expressions, so inferences from the other arguments can give those functions parameter types; the second processes everything. Candidates are ranked by heuristic priorities, and a higher-priority candidate discards the rest ([checker wiki](https://github.com/microsoft/TypeScript/wiki/Reference-Checker-Inference/cca55dd261067a66fc76cb151d65a0340f6a464f)). This is the industrial answer to Pierce and Turner's `map` problem.
- **TypeScript 7 (July 2026).** The Go port keeps the same semantics; code that compiles under 6.0 should compile identically with `stableTypeOrdering`, which is on and cannot be turned off. With parallel checkers, "varying the number of --checkers may surface order-dependent results" in rare cases ([TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)), a reminder that heuristic inference order is observable.

### Lean and Other Elaborators

*Dependently typed languages are bidirectional by necessity: checking against a known type is decidable where inference is not.*

Lean 4's term elaborators take an `Option Expr` expected type, "since this cannot always be known," and may throw `postpone` to wait until more is known, at most once per elaborator so it cannot loop ([Lean 4 metaprogramming book](https://leanprover-community.github.io/lean4-metaprogramming-book/main/07_elaboration.html)). Agda and Idris have the same shape; their holes are reported with the type pushed into them ([[Typed Holes and Live Programming]]; [[Dependent and Refinement Types]]).

### Comparison

| Language | What flows down | What flows up | Unification inside bodies? | Typical "annotation needed" spot |
|---|---|---|---|---|
| Textbook (recipe) | Annotations, parameter types | Variable and call result types | No | Beta-redexes, top-level definitions |
| GHC | Signatures, expected types, Quick Look result types | Synthesized types, instantiations | Yes, plus OutsideIn(X) constraints | Higher-rank arguments, ambiguous type classes |
| Swift | Contextual types into the expression's constraint system | Leaf types through constraints | Yes, within one expression | Large overloaded or literal-heavy expressions |
| Rust | `Expectation` hints and hard types | Synthesized types; obligations solved later | Yes, within a function body | `collect`, `Vec::new`, `parse` with no use site |
| TypeScript | Contextual types | Inferred types, best common type | Limited (type-argument inference per call) | Unannotated callbacks with no contextual type |
| Lean | Expected type (optional) | Elaborated term and type | Yes, metavariables, with postponement | Implicit arguments that nothing determines |

---

## ***Where It Is Now***

---

*As of December 2026, research is moving past the two-mode split toward partial type information and both-ways flow, while production work is about speed and predictability rather than new modes.*

**Research (2024 to early 2027):**

- **Contextual typing (ICFP 2024).** Xue and Oliveira generalize the two modes: instead of all-or-nothing, a counter tracks how much context a term needs, and context can include record labels and other terms. This gives formal "annotatability" guidelines and is mechanized in Agda ([ICFP 2024](https://icfp24.sigplan.org/details/icfp-2024-papers/31/Contextual-Typing)).
- **Local Contextual Type Inference (POPL 2026).** A redesign of Pierce and Turner's LTI on contextual typing, with a declarative System F variant ($F_c$) proved sound, complete and decidable. The authors' diagnosis of the old split: "Bidirectional typing takes an all-or-nothing approach, forbidding the propagation of partial type information" ([Xue, Cui, Jiang & Oliveira](https://i.cs.hku.hk/~bruno/papers/popl26.pdf)).
- **Intersections and unions (POPL 2025).** A bidirectional higher-rank calculus with explicit type application, intersections and unions, aimed at the inference TypeScript, Flow and Scala do without a formal basis; sound, complete and decidable, formalized in Coq ([Jiang, Cui & Oliveira](https://i.cs.hku.hk/~bruno/papers/popl25_hrp.pdf)).
- **Fresco (POPL 2027, published January 2027).** First-class polymorphism where information flows both ways between functions and arguments: *skeletons* carry what arguments say, *ghosts* mark unknown parts, and *freezing* lets the programmer stop the flow. Its principle: "polymorphism should never be guessed out of thin air." Mechanized in Rocq, with an OCaml prototype extended to modal [[Effect Types|effect types]] ([Tang et al.](https://arxiv.org/pdf/2607.16061)).
- **Omnidirectional inference (WITS 2026).** O'Brien, Rémy and Scherer let constraints be solved in any order, suspending those that need unknown types, and get principal inference for OCaml's record-label overloading and semi-explicit first-class polymorphism ([WITS 2026](https://popl26.sigplan.org/details/wits-2026-papers/3/Omnidirectional-type-inference-for-ML)).
- **Explaining types bidirectionally (POPL 2027).** Bidirectional type slicing gives *synthesis slices* (why a term has its type) and *analysis slices* (why the context demands one), letting the user pick whether to trust the annotation or the code ([Carroll, Madhavapeddy & Omar](https://arxiv.org/abs/2607.12197); [[Type Error Localization]]).
- **Theory.** A December 2025 preprint matches checkable and synthesizable terms to polarity in System L, positive terms checking and negative terms synthesizing ([Mihejevs & Hedges](https://arxiv.org/abs/2512.07511)).

**Production (Dec 2026):**

- **Swift 6.4 snapshots** prune impossible overload choices and reason about each type variable's possible types; one expression went from about 300 ms in Swift 6.3 to about 4 ms, though the optimizations do not yet run in diagnostic mode ([Pestov, Jun 2026](https://forums.swift.org/t/recent-improvements-to-the-type-checker/87048)).
- **TypeScript 7.0** (July 2026) is the Go port, typically 8x to 12x faster on full builds, with the same contextual typing ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)).
- **GHC** keeps Quick Look and simplified subsumption by default in GHC2021, with `DeepSubsumption` as an opt-in ([proposal 511](https://ghc-proposals.readthedocs.io/en/latest/proposals/0511-deep-subsumption.html)).

---

## ***Trade-offs & Open Problems***

---

*Bidirectional checking trades completeness for predictability, and every extension that recovers completeness risks giving the predictability back. Where errors are reported is a consequence of that trade, not a separate feature.*

| Choice | Gain | Cost |
|---|---|---|
| Recipe-strict modes | Few rules, subformula property, local errors | Annotations on beta-redexes and some let-bound lambdas |
| Unification inside bodies (Rust, Swift, GHC) | Far fewer annotations | Errors can drift from cause again; order effects within a body |
| Arguments-first / two-pass (Xie-Oliveira, TypeScript, Quick Look) | Callbacks need no annotations | Some programs the classic order accepts are rejected; heuristics are hard to specify |
| Constraint search with overloading (Swift) | Literals and leading-dot syntax work anywhere | Exponential worst case; separate slow diagnostic path |
| Deep subsumption (GHC, opt-in) | Fewer eta-expansions | Silent eta-expansion changes sharing and performance |

- **Annotations are trusted, and can be wrong.** Checking mode always blames the expression, never the annotation. Bidirectional slicing cites prior work finding 49% of gradual-typing annotations incorrect, which is why it lets the user choose the side to trust ([arXiv 2607.12197](https://arxiv.org/abs/2607.12197)). Designing messages that admit "or your signature is wrong" is part of [[Compiler Diagnostics Design]] (planned note).
- **Order is observable.** TypeScript's inference priorities are "defined ad-hoc, based on heuristics" ([checker wiki](https://github.com/microsoft/TypeScript/wiki/Reference-Checker-Inference/cca55dd261067a66fc76cb151d65a0340f6a464f)), and TypeScript 7 warns that changing the number of parallel checkers can surface order-dependent results in rare cases ([TS 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). Omnidirectional inference is one attempt to make order irrelevant ([WITS 2026](https://popl26.sigplan.org/details/wits-2026-papers/3/Omnidirectional-type-inference-for-ML)).
- **Partial information.** Classic bidirectional typing propagates a type only when it is fully known. Knowing "a function with two arguments" or "a record with field `x`" is common in real code; contextual typing and colored local type inference are both attempts to use it ([POPL 2026](https://i.cs.hku.hk/~bruno/papers/popl26.pdf); [POPL 2001](https://chara.epfl.ch/~odersky/papers/popl01.html)).
- **Stability under refactoring.** Moving a lambda from an argument position to a `let` can turn a checked term into an unannotated synthesized one and make it fail. GHC's eta-expansion breakage after simplified subsumption is a large real-world instance ([proposal 511](https://ghc-proposals.readthedocs.io/en/latest/proposals/0511-deep-subsumption.html)).
- **Holes and gradual types.** Adding an unknown type $?$ and consistency in place of equality lets checking continue through incomplete code ([[Typed Holes and Live Programming]]); how that interacts with run-time casts is the subject of [[Gradual Typing]] (planned note).
- **Performance.** The core rules make one pass over the term, but the unification and overload search added to them do not stay that cheap. Swift's multi-year effort shows the cost of making literals and overloads context-dependent ([Pestov, 2025 and 2026](https://forums.swift.org/t/recent-improvements-to-the-type-checker/87048)).

---

## ***Resources***

---

*Start with the survey, then Pierce and Turner for motivation, Dunfield and Krishnaswami 2013 to implement one, and the production sources to see what real checkers fight with.*

**Surveys and foundations**
- Jana Dunfield, Neel Krishnaswami, [Bidirectional Typing, ACM Computing Surveys 2021](https://arxiv.org/abs/1908.05839).
- Benjamin C. Pierce, David N. Turner, [Local Type Inference, TOPLAS 22(1), 2000](https://www.cis.upenn.edu/%7Ebcpierce/papers/lti-toplas.pdf).
- Martin Odersky, Matthias Zenger, Christoph Zenger, [Colored Local Type Inference, POPL 2001](https://chara.epfl.ch/~odersky/papers/popl01.html).
- Oukseh Lee, Kwangkeun Yi, [Proofs about a Folklore Let-Polymorphic Type Inference Algorithm (algorithm M), TOPLAS 1998](https://homes.cs.washington.edu/~mernst/teaching/6.883/readings/p707-lee.pdf).

**Polymorphism**
- Simon Peyton Jones, Dimitrios Vytiniotis, Stephanie Weirich, Mark Shields, [Practical Type Inference for Arbitrary-Rank Types, JFP 2007](https://www.microsoft.com/en-us/research/publication/practical-type-inference-for-arbitrary-rank-types/).
- Jana Dunfield, Neel Krishnaswami, Complete and Easy Bidirectional Typechecking for Higher-Rank Polymorphism, ICFP 2013, and [Sound and Complete Bidirectional Typechecking for Higher-Rank Polymorphism with Existentials and Indexed Types, POPL 2019](https://www.cl.cam.ac.uk/~nk480/gadt.pdf).
- Ningning Xie, Bruno C. d. S. Oliveira, [Let Arguments Go First, ESOP 2018](https://i.cs.hku.hk/~bruno/papers/arguments-esop18.pdf).
- Alejandro Serrano, Jurriaan Hage, Simon Peyton Jones, Dimitrios Vytiniotis, [A Quick Look at Impredicativity, ICFP 2020](https://microsoft.com/en-us/research/uploads/prod/2020/01/quick-look-icfp20.pdf).

**Recent research**
- Xu Xue, Bruno C. d. S. Oliveira, [Contextual Typing, ICFP 2024](https://icfp24.sigplan.org/details/icfp-2024-papers/31/Contextual-Typing).
- Xu Xue, Chen Cui, Shengyi Jiang, Bruno C. d. S. Oliveira, [Local Contextual Type Inference, POPL 2026](https://i.cs.hku.hk/~bruno/papers/popl26.pdf).
- Shengyi Jiang, Chen Cui, Bruno C. d. S. Oliveira, [Bidirectional Higher-Rank Polymorphism with Intersection and Union Types, POPL 2025](https://i.cs.hku.hk/~bruno/papers/popl25_hrp.pdf).
- Wenhao Tang, Shengyi Jiang, Aghilas Y. Boussaa, Sam Lindley, Bruno C. d. S. Oliveira, [Bidirectional Typing with Freezing, Skeletons, and Ghosts, POPL 2027](https://arxiv.org/pdf/2607.16061).
- Alistair O'Brien, Didier Rémy, Gabriel Scherer, [Omnidirectional Type Inference for ML, WITS 2026](https://popl26.sigplan.org/details/wits-2026-papers/3/Omnidirectional-type-inference-for-ML).
- Max Carroll, Anil Madhavapeddy, Cyrus Omar, [Bidirectional Type Slicing, POPL 2027](https://arxiv.org/abs/2607.12197).
- Zanzi Mihejevs, Jules Hedges, [Canonical Bidirectional Typechecking, arXiv 2025](https://arxiv.org/abs/2512.07511).

**Production checkers**
- GHC: [9.2.1 release notes (Quick Look)](https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html); [9.2.4 release notes (DeepSubsumption)](https://downloads.haskell.org/ghc/9.2.4/docs/html/users_guide/9.2.4-notes.html); [proposal 511, Deep Subsumption](https://ghc-proposals.readthedocs.io/en/latest/proposals/0511-deep-subsumption.html).
- Swift: [type checker design doc](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/google/docs/TypeChecker.rst); Slava Pestov, [Roadmap for improving the type checker (Oct 2025)](https://forums.swift.org/t/roadmap-for-improving-the-type-checker/82952) and [Recent improvements to the type checker (Jun 2026)](https://forums.swift.org/t/recent-improvements-to-the-type-checker/87048); [SE-0326 review thread](https://forums.swift.org/t/se-0326-multi-statement-closure-parameter-result-type-inference/52964).
- Rust: [`rustc_hir_typeck/expectation.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/expectation.rs.html); [`closure.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_hir_typeck/closure.rs.html); [E0282](https://doc.rust-lang.org/error_codes/E0282.html).
- TypeScript: [Handbook, Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference); [checker inference wiki](https://github.com/microsoft/TypeScript/wiki/Reference-Checker-Inference/cca55dd261067a66fc76cb151d65a0340f6a464f); [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/).
- Lean: [Metaprogramming in Lean 4, Elaboration](https://leanprover-community.github.io/lean4-metaprogramming-book/main/07_elaboration.html).

---

## ***Related Notes***

---

*Bidirectional checking sits between full inference and full annotation; these notes cover its neighbours on both sides and the tools built on it.*

- [[Type Systems and Inference]]: Hindley-Milner, unification and constraint-based inference, which production checkers combine with bidirectional propagation.
- [[Type Error Localization]]: how the order of inference decides what gets blamed, and the methods (slicing, MaxSAT, learned rankers) that avoid committing to one order.
- [[Typed Holes and Live Programming]]: Hazel's bidirectional checker with an unknown type, where checking mode gives each hole its expected type.
- [[Subtype Checking]]: the subtyping test that replaces equality in the mode-switch rule.
- [[Trait Solving]]: rustc's obligations, which supply closure signatures when no expected type does.
- [[Dependent and Refinement Types]]: languages where checking is decidable and inference is not, so bidirectional elaboration is mandatory.
- [[Normalization by Evaluation]]: the evaluator a dependent bidirectional checker calls in its conversion check.
- [[Coverage Checking with Guards and GADTs]]: GADT matching, which Dunfield and Krishnaswami's 2019 system handles bidirectionally.
- [[Effect Types]]: modal effects, checked bidirectionally in Metl and inferred in Fresco's prototype.
- [[Language Servers and IDE Tooling]]: where expected types drive completion and hover information.
- [[Incremental Computation]]: re-running a bidirectional checker after each edit, as Hazel does.
- [[Gradual Typing]]: the unknown type and consistency relation that extend bidirectional rules to partly typed code (planned note).
- [[Compiler Diagnostics Design]]: how expected/actual mismatches become readable messages (planned note).
