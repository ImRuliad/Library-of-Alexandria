---
tags:
  - compilers
  - foundations
  - pattern-matching
  - exhaustiveness
  - coverage-checking
  - gadts
  - guards
  - empty-types
  - haskell
  - ocaml
  - rust
  - java
  - csharp
status: complete
sources:
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf
  - https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/
  - https://www.microsoft.com/en-us/research/?p=272871
  - https://hackage.haskell.org/package/ghc-9.12.1/docs/src/GHC.HsToCore.Pmc.html
  - https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html
  - https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html
  - https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html
  - https://www.haskell.org/ghc/blog/20251219-ghc-9.14.1-released.html
  - https://ghc.gitlab.haskell.org/ghc/doc/users_guide/using-warnings.html
  - https://arxiv.org/abs/1702.02281
  - https://ocaml.org/manual/5.5/gadts-tutorial.html
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
  - https://rustc-dev-guide.rust-lang.org/pat-exhaustive-checking.html
  - https://blog.rust-lang.org/2024/10/17/Rust-1.82.0/
  - https://github.com/rust-lang/rust/pull/122792
  - https://goals.rust-lang.org/2024h2/Patterns-of-empty-types.html
  - https://github.com/rust-lang/rust/issues/118155
  - https://github.com/rust-lang/rfcs/pull/3719
  - https://openjdk.org/jeps/441
  - https://openjdk.org/projects/amber/design-notes/patterns/exhaustiveness
  - https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15
  - https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union
  - https://infoq.com/news/2026/11/dotnet-11-release
  - https://agda.readthedocs.io/en/latest/language/coverage-checking.html
  - https://theosotr.github.io/assets/pdf/oopsla25.pdf
  - https://2025.splashcon.org/details/OOPSLA/197/Validating-Soundness-and-Completeness-in-Pattern-Match-Coverage-Analyzers
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Coverage as Set Subtraction|Coverage as Set Subtraction]]
    - [[#Guards - Tests the Checker Cannot See Inside|Guards - Tests the Checker Cannot See Inside]]
    - [[#Impossible Constructors and the Inhabitation Question|Impossible Constructors and the Inhabitation Question]]
    - [[#Laziness, Places and the Values a Match Never Reads|Laziness, Places and the Values a Match Never Reads]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#GHC - Lower Your Guards|GHC - Lower Your Guards]]
    - [[#OCaml - Split, Then Ask the Type Checker|OCaml - Split, Then Ask the Type Checker]]
    - [[#Rust - Empty Types by Value, Never Patterns by Place|Rust - Empty Types by Value, Never Patterns by Place]]
    - [[#Java - Sealed Generics, Remainder and MatchException|Java - Sealed Generics, Remainder and MatchException]]
    - [[#C# 15, Agda and the Rest|C# 15, Agda and the Rest]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Maranget's usefulness algorithm answers "is this match exhaustive?" when every constructor is always possible and every case is a plain pattern. Real languages break both assumptions: guards can fail for reasons the checker can't see, and rich types make some constructors impossible. This note is about how compilers cope.*

- **Same question, harder inputs.** Coverage checking asks which values reach no case (missing) and which cases no value reaches (redundant). [[Pattern Matching Compilation]] covers the base algorithm; here the inputs grow guards, GADTs, empty types, laziness and unsafe memory.
- **Guards are mostly opaque.** Rust, Java and OCaml treat a boolean guard as "might fail", so a guarded case never counts toward exhaustiveness; Java's only exception is a guard that is the constant `true`. GHC's **Lower Your Guards** (LYG, ICFP 2020) desugars patterns *and* guards into one tiny language of **guard trees** and tracks what each test proved, so pattern guards and view patterns are understood, and facts carry across nested matches ("long-distance information").
- **Impossible cases need a type checker.** With GADTs a constructor can be ruled out by its type index. GHC and OCaml decide this by asking the type checker whether the constraints of a candidate counterexample are consistent. The general problem is **undecidable**: Garrigue and Le Normand encode Turing machines in OCaml GADTs. So checkers use fuel and heuristics, and OCaml lets the programmer write a **refutation case** `| _ -> .` to ask it to try harder.
- **Empty types meet unsafe memory.** Rust (since 1.82) lets you omit `Err(_)` on a `Result<T, Void>` matched by value, but not behind a reference, raw pointer or union field, because that memory might hold invalid data. The experimental `!` **never pattern** is the proposed explicit marker.
- **Open worlds need a runtime net.** Java checks exhaustiveness over sealed hierarchies at compile time but compiles a synthetic default that throws `MatchException` for the **remainder** (a new subclass after separate compilation, a nested `null`). C# 15 (.NET 11, November 2026) added unions and `closed` hierarchies with the same idea.
- **Late 2026.** An OOPSLA 2025 test generator, Ikaros, found 16 coverage-checker bugs in scalac and javac (12 fixed, 10 involving GADTs) and none in GHC; OCaml 5.5 (June 2026) fixed a soundness hole in its counterexample check; Rust's never patterns are still experimental.

---

## ***The Problem***

---

*A coverage checker must not lie in either direction. Saying "exhaustive" when it isn't lets a program crash at run time; demanding a case that can never happen forces programmers to write dead code with `unreachable!()` or `error "impossible"`, which then hides real mistakes.*

Maranget's algorithm makes two silent assumptions ([[Pattern Matching Compilation#Usefulness - One Question Behind Exhaustiveness and Redundancy|usefulness]]): a case either matches a value or it doesn't, decided only by constructors; and every constructor of a type can actually occur. Four common features break them.

| Feature | Example | What the naive checker gets wrong |
|---|---|---|
| **Boolean guards** | `Some(n) if b => ..., Some(n) if !b => ...` | Can't see that `b` and `!b` cover everything, so it demands a third case |
| **Pattern guards, view patterns** | Haskell `safeLast (reverse -> [])`, `safeLast (reverse -> (x:_))` | Each case calls a function; without linking the two calls it can't tell they test the same value |
| **GADTs and generic sealed types** | `eval :: Expr Int -> Int` never sees a `BoolLit` | Demands cases that don't type-check, or worse, can't express them |
| **Empty types, laziness, unsafe places** | `Result<u32, Void>`; a Haskell strict field of type `Void` | Demands an `Err` case nobody can construct; or calls a case dead when removing it would change behavior on `undefined` |

A concrete Rust example (rustc 1.97.0, run for this note):

```rust
fn k(x: Option<u8>, b: bool) -> u8 {
    match x {
        Some(n) if b  => n,
        Some(n) if !b => n + 1,
        None => 0,
    }
}
```

```text
error[E0004]: non-exhaustive patterns: `Some(_)` not covered
  = note: match arms with guards don't count towards exhaustivity
```

The programmer is right that every value is handled; the checker is right that it can't prove it. Every design below is a choice about where to sit between those two.

---

## ***Foundations***

---

*Four ideas carry the whole topic: coverage as subtracting sets of values; guards as tests that may fail; inhabitation, the question of whether any value of a type exists; and the difference between a value and the memory or thunk it sits in.*

### Coverage as Set Subtraction

*Think of the checker as carrying a description of "values not yet matched" down through the cases, removing what each case catches. Whatever is left at the end is the set of missing values; a case that receives an empty set is redundant.*

Write $\Theta$ for a set of values described by a formula over variables (LYG calls these **refinement types**: a context plus a predicate). Starting from "all values of the argument types", each case splits the set:

$$
\Theta_{\text{in}} \;=\; \underbrace{\Theta_{\text{in}} \wedge \text{matches}(p_j)}_{\text{reaches case } j} \;\;\cup\;\; \underbrace{\Theta_{\text{in}} \wedge \neg\text{matches}(p_j)}_{\text{passed on to case } j+1}
$$

*In words: the values that arrive at case $j$ are either caught by it or passed on; the checker keeps both halves as formulas. Case $j$ is redundant if its "reaches" half is empty; the match is exhaustive if the final "passed on" half is empty.*

Worked by hand on a small Haskell function:

```haskell
data T = A | B | C
f :: T -> Bool -> Int
f A _    = 1
f B True = 2
```

| After case | Uncovered set (formula) | Plain reading |
|---|---|---|
| start | $x_1 : T,\ x_2 : \mathit{Bool}$ | anything |
| 1 | $x_1 \not\approx A$ | first argument is `B` or `C` |
| 2 | $x_1 \not\approx A \wedge (x_1 \not\approx B \vee (x_1 \approx B \wedge x_2 \not\approx \mathit{True}))$ | `C` with anything, or `B` with `False` |

Turning the final formula back into patterns gives the witnesses `f B False` and `f C _`. The whole difficulty of the topic is the step "is this formula satisfiable?", which is trivial here and undecidable once types and guards get involved.

### Guards - Tests the Checker Cannot See Inside

*A guard is an arbitrary expression run after the pattern matches. Deciding whether a set of guards covers everything is as hard as deciding arbitrary program properties, so every checker gives up somewhere.*

- **Opaque guards (Rust, Java, OCaml, Swift, Scala).** A guarded case contributes nothing to coverage; it only consumes values for redundancy purposes. This is sound (never says "exhaustive" wrongly) but incomplete. JEP 441 says it outright: the compiler does not analyze guards further because doing so is undecidable in general, and the one exception is a guard that is the constant expression `true` ([JEP 441](https://openjdk.org/jeps/441)).
- **Guards as matches (GHC).** LYG rewrites a boolean guard `e` as "let `b = e`, then match `b` against `True`" ([LYG paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)). That turns the guard into the same kind of constructor test as a pattern, so `| b = ...; | not b = ...` still can't be proved total (the checker doesn't know what `not` does), but `| True <- b = ...; | False <- b = ...` can, and so can pattern guards and view patterns whose expressions are recognised as equal.
- **Arithmetic stays out.** LYG's own example `signum` with guards `x > 0`, `x == 0`, `x < 0` is exhaustive, but the paper notes that proving it is undecidable in general and LYG does not attempt it ([LYG paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)). Doing that would need an SMT solver over integer arithmetic, as refinement-type checkers do ([[Dependent and Refinement Types]]).

### Impossible Constructors and the Inhabitation Question

*With ordinary algebraic types every constructor is always possible. With GADTs, a constructor carries type equations, and if those equations contradict what the scrutinee's type already says, that constructor can't occur. Deciding coverage now means deciding whether a type is inhabited.*

A GADT constructor's return type can fix the type parameters (see [[Type Systems and Inference]]):

```haskell
data T a b where
  T1 :: T Int  Bool
  T2 :: T Char Bool

g1 :: T Int b -> b -> Int
g1 T1 _ = 0            -- exhaustive: T2 would need Int ~ Char

g2 :: T a b -> T a b -> Int
g2 T1 T1 = 0
g2 T2 T2 = 1           -- exhaustive: (T1, T2) would need Int ~ Char
```

These examples are from the LYG paper ([LYG §2.4](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)). The checker must ask the type checker whether a candidate missing value such as `g2 T1 T2` gives rise to consistent equations. Three facts set the limits:

- **Splitting is necessary.** A missing pattern like `Some _` may be impossible only after the wildcard is split into `Some (Int, _)` and `Some (Bool, _)` and each is found ill-typed. OCaml's manual uses exactly this `deep` example ([OCaml manual, GADTs](https://ocaml.org/manual/5.5/gadts-tutorial.html)).
- **Splitting can diverge.** A recursive GADT can be split forever; OCaml therefore never splits constructor arguments automatically, "to avoid non-termination" ([manual](https://ocaml.org/manual/5.5/gadts-tutorial.html)).
- **It is undecidable.** Garrigue and Le Normand encode Horn clauses as GADTs, with OCaml's pattern typer acting as Prolog's SLD resolution, then encode Turing machines so that exhaustiveness checking "is equivalent to the halting problem"; counterexample generation is "at best semi-decidable" ([Garrigue and Le Normand, EPTCS 241](https://arxiv.org/abs/1702.02281)).

Java has the same question without the name. A sealed generic interface can make a subclass impossible for one instantiation (run for this note with javac 21.0.13):

```java
sealed interface I<T> permits A, B {}
final class A implements I<String> {}
final class B<T> implements I<T> {}

static int test(I<Integer> i) {
    return switch (i) {
        case B<Integer> bi -> 42;   // compiles: no A can be an I<Integer>
    };
}
```

JEP 441 gives this example and calls it "Exhaustive as no A case possible!" ([JEP 441](https://openjdk.org/jeps/441)).

### Laziness, Places and the Values a Match Never Reads

*Whether a case is "dead" depends on what matching actually evaluates or reads. In a lazy language a case can be unreachable for every real value yet still change what happens on an undefined one; in Rust a pattern can be about memory that holds no valid value at all.*

- **Redundant vs inaccessible (Haskell).** In `u' () | False = 1 | False = 2; u' _ = 3`, the first two right-hand sides never run, but deleting them would change `u' undefined` from diverging (the `()` pattern forces the argument) to returning 3. LYG reports such right-hand sides as **inaccessible**, not redundant ([LYG §2.3.1](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)).
- **Strictness creates emptiness.** With `data SMaybe a = SJust !a | SNothing`, a value of type `SMaybe Void` can only be `SNothing`, because the strict field would have to hold a `Void`. LYG reports a following `SJust _` case as redundant; its predecessor did not, because it ignored strict fields and bang patterns ([LYG paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)). In lazy Haskell `undefined` inhabits every type, which is why GHC escapes much of OCaml's undecidability until strictness brings it back ([Garrigue and Le Normand](https://arxiv.org/abs/1702.02281)).
- **Places, not values (Rust).** A Rust `match` inspects a **place** (a memory location). Behind a raw pointer, a reference or a union field that place may hold invalid bytes without undefined behavior, as long as nothing reads them. `_` reads nothing; a binding reads everything. So for `enum Void {}`, `match *ptr { _ => ... }` is reachable while `match *ptr { _a => ... }` is undefined behavior if the data is invalid ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/pat-exhaustive-checking.html)). The checker tracks whether each place is known to hold valid data. See [[Undefined Behavior and Compiler Semantics]] and [[Memory Models and Pointer Provenance]].

---

## ***How We Got Here***

---

*Coverage checking grew from "subtract constructors" (ML in the 1980s and 1990s) to "solve constraints" (GHC from 2015) as languages added GADTs, guards and laziness that the constructor-only view couldn't handle; object-oriented languages joined in the 2020s with sealed and closed hierarchies.*

```mermaid
timeline
  title Coverage checking beyond plain constructors
  2007 : Maranget - Warnings for pattern matching (usefulness)
  2012 : OCaml 4.00 adds GADTs; checker type-checks candidate counterexamples
  2015 : GADTs Meet Their Match - GHC checker for GADTs, guards, laziness (ICFP)
  2016 : OCaml 4.03 - pattern typing as proof search, refutation cases
       : Liu - space-based exhaustivity for Scala
  2020 : Lower Your Guards - guard trees and refinement types (ICFP)
  2021 : GHC 9.0 ships LYG, with long-distance information
  2023 : Java 21 - sealed exhaustiveness, remainder, MatchException
  2024 : Rust 1.82 - omit empty-type arms matched by value
       : RFC 3719 proposes never patterns
  2025 : Ikaros (OOPSLA) - solver-backed testing of coverage checkers
  2026 : C# 15 unions and closed hierarchies; OCaml 5.5 soundness fix
```

- **ML era.** Maranget's 2007 algorithm handled constructors, or-patterns and literals, with guards treated as opaque ([[Pattern Matching Compilation]]).
- **GADTs arrive.** OCaml 4.00 added GADTs. Its first checker computed missing patterns and ran the type checker on each, discarding ill-typed ones: sound but incomplete, because a missing case is often impossible only after splitting. Garrigue and Le Normand turned pattern typing into a backtracking proof search with refutation cases, part of OCaml since 4.03 ([paper](https://arxiv.org/abs/1702.02281)).
- **GHC, round one.** Karachalias, Schrijvers, Vytiniotis and Peyton Jones gave "the first algorithm" handling GADTs, guards and laziness "in a single, uniform framework" ([GADTs Meet Their Match, ICFP 2015](https://www.microsoft.com/en-us/research/?p=272871)). It worked on full source patterns, which made it complex and, on some programs, slow.
- **GHC, round two.** Graf, Peyton Jones and Scott shrank the input to guard trees with three constructs ([LYG, ICFP 2020](https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/)). GHC 9.0.1 called it the conclusion of a revamp "that started in 8.10" and highlighted improved long-distance information ([9.0.1 notes](https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html)). The authors report it "fixed over 30 bug reports".
- **Mainstream languages.** Java 21 finalized pattern `switch` with sealed-type exhaustiveness and `MatchException` ([JEP 441](https://openjdk.org/jeps/441)). Rust stabilized `min_exhaustive_patterns` in 1.82 (October 2024), letting by-value empty arms be omitted while leaving references, pointers and unions as before ([PR #122792](https://github.com/rust-lang/rust/pull/122792)). C# 15 shipped unions and `closed` classes with .NET 11 in November 2026 ([InfoQ](https://infoq.com/news/2026/11/dotnet-11-release)).

---

## ***How It Works***

---

*GHC solves constraints over guard trees; OCaml splits patterns and type-checks the pieces; Rust and Java keep guards opaque and focus on empty and sealed types, backed by run-time checks. Each design follows from what its language lets a value be.*

### GHC - Lower Your Guards

*Desugar every equation into a guard tree, push a refinement type through it in one pass to get both the uncovered set and the set reaching each right-hand side, and test each set for inhabitants with a small solver that consults the type checker.*

**1. Guard trees.** Only three kinds of guard exist ([LYG, Figure 3](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)):

| Guard | Meaning | Can fail? | Can diverge? |
|---|---|---|---|
| `let x = e` | bind lazily | no | no |
| `K ys <- x` | match `x` against constructor `K`, binding fields `ys` (and any GADT type constraints) | yes | no (assumes `x` already forced) |
| `!x` | force `x` to weak head normal form | no | yes |

Trees combine guards in sequence, with `;` for "if the left part fails, try the right part", and leaves `GRhs n` naming right-hand side $n$. Source patterns desugar mechanically: a constructor pattern becomes a bang plus a constructor match; a view pattern `(g -> p)` becomes `let t = g x` then a match of `t` against `p`; a boolean guard `e` becomes `let b = e` then `True <- b`. Roughly, for the paper's example:

```haskell
f (Just (!xs, _)) ys@Nothing = 1
f Nothing         (g -> True) = 2
```

```text
!x1, Just t1 <- x1, !t1, (t2, t3) <- t1, !t2, let xs = t2,
     !x2, Nothing <- x2, let ys = x2                          -> 1
;
!x1, Nothing <- x1, let t4 = g x2, !t4, True <- t4            -> 2
```

**2. The uncovered set.** The function $\mathcal{U}$ pushes a refinement type $\Theta$ through the tree (strict fragment shown; LYG's Figure 5):

$$
\begin{aligned}
\mathcal{U}(\Theta, \mathit{GRhs}\ n) &= \varnothing\\
\mathcal{U}(\Theta, t_1 ; t_2) &= \mathcal{U}(\mathcal{U}(\Theta, t_1), t_2)\\
\mathcal{U}(\Theta, \mathtt{let}\ x = e,\ t) &= \mathcal{U}(\Theta \wedge x \approx e,\ t)\\
\mathcal{U}(\Theta, !x,\ t) &= \mathcal{U}(\Theta \wedge x \not\approx \bot,\ t)\\
\mathcal{U}(\Theta, K\,\bar y \leftarrow x,\ t) &= (\Theta \wedge x \not\approx K) \;\cup\; \mathcal{U}(\Theta \wedge x \approx K\,\bar y,\ t)
\end{aligned}
$$

*In words: a right-hand side leaves nothing uncovered; alternatives feed what the first leaves over into the second; a `let` or a bang just adds a fact; and a constructor match splits the values into "not `K`" (uncovered, since this branch gives up) and "is `K`" (continue with the rest of the branch).* A companion function $\mathcal{A}$ records, at each leaf, the set of values that reach it, and at each bang, the values that would diverge there. GHC computes both in one pass.

**3. Normalised refinement types and the solver.** Formulas are kept as a set of **Nablas** ($\nabla$), each a conjunction of simple facts: $x \approx K\,\bar y$, $x \not\approx K$, $x \approx \bot$, $x \not\approx \bot$, $x \approx y$. Adding a fact either keeps the $\nabla$ consistent or refutes it ([LYG paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)). Inhabitation then tries, for each variable, to show it could be $\bot$ or could be built from some constructor:

- **Type constraints.** When a GADT constructor match adds equations such as `a ~ Int`, the solver asks GHC's type-constraint solver whether they are still consistent; variables whose types might now be empty are re-checked.
- **COMPLETE sets.** User-declared `{-# COMPLETE #-}` pragmas list alternative sets of constructors or pattern synonyms that together cover a type, so a `Text` viewed through `Nil`/`Cons` synonyms can be exhaustive. The solver tries each complete set and caches the remainder, giving amortised linear work.
- **Fuel and throttling.** Inhabitation is undecidable, so instantiation runs on fuel and assumes "inhabited" when fuel runs out (which errs toward reporting a missing case). The number of live $\nabla$s is capped; GHC's `-fmax-pmcheck-models` defaults to 30 ([GHC warnings guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/using-warnings.html)).

**4. Reporting.** A leaf whose reaching set is empty is **redundant**, unless it sits under a bang that could diverge, in which case the first such leaf is **inaccessible**. A non-empty uncovered set is **expanded** back into example patterns, splitting on negative facts first so the user sees `f B False` rather than a bare `_`.

**5. Long-distance information.** The $\nabla$s that reach a sub-expression are kept and used as the starting set for nested matches in it ([GHC.HsToCore.Pmc source](https://hackage.haskell.org/package/ghc-9.12.1/docs/src/GHC.HsToCore.Pmc.html), Note [Long-distance information]). The paper's motivating example:

```haskell
f True = 1
f x    = ... (case x of { False -> 2; True -> 3 }) ...
```

Under the second equation `x` can't be `True`, so the inner `True -> 3` is redundant, a fact only visible by carrying knowledge across two matches. Term equalities over expressions also let the checker see that two view patterns `reverse -> []` and `reverse -> (x:_)` test the same thing.

```mermaid
flowchart LR
  src["Haskell equations,<br/>case, guards, view patterns"] --> ds["Desugar to guard trees<br/>(Pmc.Desugar)"]
  ldi["Long-distance Nablas<br/>from enclosing matches"] --> chk
  ds --> chk["U and A in one pass<br/>(Pmc.Check)"]
  chk --> slv["Inhabitation test on Nablas<br/>(Pmc.Solver)"]
  slv -->|"GADT equations"| tc["GHC type-constraint solver"]
  slv -->|"COMPLETE sets, fuel"| slv
  chk --> rep["Missing: expand witnesses<br/>Redundant / inaccessible RHS"]
  chk -->|"Nablas reaching sub-expressions"| ldi
```

On GHC's stress tests LYG was usually far faster than its predecessor (for example T17096 dropped from 7,470 ms to 16.6 ms), with one test 45.7% slower because of equality-solving costs; on 361 libraries in head.hackage it found real coverage issues in seven, including pandoc, Cabal and network ([LYG evaluation](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf)).

### OCaml - Split, Then Ask the Type Checker

*OCaml computes the candidate missing patterns with the usual usefulness algorithm, then re-runs pattern typing on each candidate as a backtracking proof search. A candidate that can't be typed is impossible and dropped.*

The steps, following Garrigue and Le Normand ([EPTCS 241](https://arxiv.org/abs/1702.02281)) and the manual ([OCaml manual](https://ocaml.org/manual/5.5/gadts-tutorial.html)):

1. Compute what the cases leave uncovered.
2. For each leftover pattern, split wildcards whose type is a variant made only of GADT constructors (or tuples and single-case types, which don't multiply branches) into or-patterns.
3. Type each alternative; the typer is written in continuation-passing style so it can backtrack over or-pattern branches. If none types, the leftover is impossible.
4. "In doubt", keep the pattern: reporting a possibly impossible case is safe, accepting an unsafe match is not.

The cost is exponential in the number of wildcards split; the paper cites a 65,536-case example taking about 10 seconds, and notes that reordering patterns helps.

**Refutation cases.** When the heuristic stops too early, the programmer writes a case whose right-hand side is a dot. The checker then removes what earlier cases cover and tries hard to prove the rest empty, splitting more aggressively:

```ocaml
type _ t = Int : int t | Bool : bool t

let deep : (char t * int) option -> char = function
  | None -> 'c'
  | _ -> .                       (* proved empty: a char t is neither Int nor Bool *)

let magic : char t -> 'a = function _ -> .
```

The first example is from the OCaml 5.5 manual, the second from the paper. A refutation case is a **proof obligation**, not an assertion: if the checker can't prove it, compilation fails, so `-> .` never hides a bug the way `assert false` can. Unused-case warnings and refutation cases run the same algorithm, so any case reported unused can be rewritten as a refutation case.

OCaml's code generator benefits too: when exhaustiveness is proved, the [[Pattern Matching Compilation#OCaml - Optimized Backtracking With Static Exceptions|match compiler]] drops the final failure test.

### Rust - Empty Types by Value, Never Patterns by Place

*Rust has no GADTs, but it has empty enums and the never type `!`, plus unsafe code that can point at invalid memory. The rules split on whether the scrutinee is a value the compiler knows is valid.*

Run with rustc 1.97.0 (2026-07-07) for this note:

```rust
enum Void {}

fn by_value(r: Result<u32, Void>) -> u32 {
    let Ok(x) = r;                 // accepted: Err(Void) is impossible
    x
}

fn by_ref(r: &Result<u32, Void>) -> u32 {
    match r { Ok(x) => *x }        // rejected
}

fn by_ptr(p: *const Void) -> ! {
    unsafe { match *p {} }         // accepted: an empty match on an empty type
}
```

```text
error[E0004]: non-exhaustive patterns: `&Err(_)` not covered
  = note: `Void` is uninhabited but is not being matched by value,
          so a wildcard `_` is required
```

The same error appears for `match *p { Ok(x) => x }` with `p: *const Result<u32, Void>`. The reason is place validity: data behind references, pointer dereferences and union fields "can contain non-valid data without UB", and the checker tracks per place whether its contents are known valid ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/pat-exhaustive-checking.html)). `min_exhaustive_patterns` (stable since 1.82) covers only the by-value case; "the not-by-value cases ... stay as they are today" ([PR #122792](https://github.com/rust-lang/rust/pull/122792)). The broader unstable `exhaustive_patterns` lets all empty arms be omitted; it has never been stabilized because omitting an arm that unsafe code could reach would make pattern semantics unpredictable ([project goal](https://goals.rust-lang.org/2024h2/Patterns-of-empty-types.html)).

**Never patterns.** RFC 3719 proposes `!` as a pattern meaning "read this place, and I assert it is uninhabited"; an arm with only never patterns has no body and no guard. `Some(!)` behaves like `Some(x) => match x {}`, and for or-patterns "all alternatives must be never patterns" for the whole to count ([RFC 3719](https://github.com/rust-lang/rfcs/pull/3719), [tracking issue #118155](https://github.com/rust-lang/rust/issues/118155)). It makes the unsafe read explicit:

```rust
match r { Ok(x) => *x, Err(!) }   // rustc 1.97: error[E0658]: `!` patterns are experimental
```

The RFC lints a never pattern as unreachable only when no well-behaved execution reaches it, borrowing Haskell's split: such arms are "inaccessible", not "redundant". On guards Rust stays opaque, as shown in [[#The Problem|The Problem]]. And an explicit `Err(_)` arm on a by-value `Result<u32, Void>` produced no warning on rustc 1.97 (checked for this note), so the lint stays quiet when you keep such an arm.

### Java - Sealed Generics, Remainder and MatchException

*Java checks coverage against the `permits` clauses of sealed types and generic instantiations at compile time, but accepts that the run-time world can differ. The values a compile-time-exhaustive switch still misses are its **remainder**, and the compiler inserts code to throw for them.*

Goetz and Bierman define two notions ([Amber design note](https://openjdk.org/projects/amber/design-notes/patterns/exhaustiveness)):

- **Unconditional**: a pattern matches every run-time value of the type (for example `Object o`).
- **Exhaustive**: a set of patterns is "exhaustive enough" at compile time; the leftover values, the remainder, include `null`, a permitted subclass added after compilation, and nested cases such as a record whose component is `null`.

They argue that forcing a catch-all `default` would be worse, because "a match-all clause risks sweeping exhaustiveness errors under the rug". So javac emits a synthetic default. Run for this note with javac 21.0.13:

```java
sealed interface S permits P, Q {}
record P() implements S {}
record Q() implements S {}
record Pair(S a, S b) {}

static int f(Pair p) {
    return switch (p) {
        case Pair(P a, S b) -> 1;
        case Pair(Q a, P b) -> 2;
        case Pair(Q a, Q b) -> 3;
    };
}
// f(new Pair(null, new P()))  -> java.lang.MatchException   (nested null is remainder)
// f(null)                     -> java.lang.NullPointerException
```

Separate compilation shows the other half. A `switch` over a sealed `Shape permits Circle, Square` compiled, then `Shape` recompiled with a third permitted record `Tri`, and run without recompiling the switch, threw `java.lang.MatchException` from the synthetic default (`javap` shows `new java/lang/MatchException` after the `typeSwitch` `invokedynamic`). Before JDK 21, enum switch expressions threw `IncompatibleClassChangeError` in this case; JEP 441 changed that to `MatchException` ([JEP 441](https://openjdk.org/jeps/441)).

Two practical gaps:

- **No witnesses.** For `case Pair(P a, P b)` plus `case Pair(Q a, S b)`, javac reports only "the switch expression does not cover all possible input values"; it does not say that `Pair(P, Q)` is missing (run for this note). Rust and GHC print the missing pattern.
- **Guards.** `case Integer n when n > 0` and `case Integer n when n <= 0` over `Object` are rejected as not covering all values, as the JEP says.

### C# 15, Agda and the Rest

*Other languages pick points along the same line: a closed set of cases checked at compile time, a run-time exception for what slips through, and in dependently typed languages, coverage as part of type checking itself.*

| Language | Guards | Impossible cases | Empty types | What happens to the leftover |
|---|---|---|---|---|
| **GHC** | Pattern guards and view patterns understood; boolean guards as `True <-` matches | GADT constraints checked by the type solver | `EmptyCase`; strict fields and bangs make types empty | Missing-case warning; runtime "non-exhaustive patterns" error |
| **OCaml** | Opaque | Split and type-check; `-> .` refutation cases | Empty variants via GADTs | Warning; `Match_failure` at run time |
| **Rust** | Opaque | (no GADTs) | By value only; `!` patterns experimental | Hard error; no runtime fallback needed |
| **Java** | Opaque except constant `true` | Generic sealed instantiation | (no empty types) | Error; synthetic default throws `MatchException` |
| **C# 15** | Opaque | Unions and `closed` hierarchies | Null arm warnings via nullability | Warning; `SwitchExpressionException` |
| **Agda** | (no guards) | Unification of indices during splitting | Absurd pattern `()` with no right-hand side | Coverage is a type error |

- **C# 15.** `union Pet(Cat, Dog, Bird)` and `closed record class GateState` let a `switch` expression be exhaustive without a discard; `closed` restricts derivation to the declaring assembly and is not transitive ([C# 15 what's new](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)). A default-initialised union holds `null` contents, so the docs recommend a `null` arm over `_`, which "also accepts any new case, so the compiler can't warn you"; without it a default value throws `SwitchExpressionException` ([union reference](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union)).
- **Agda.** Coverage builds a case tree; a constructor whose indices can't unify with the call's indices needs no clause, and a split with no possible constructors is written with the absurd pattern `()` and no right-hand side, which can often be omitted ([Agda docs](https://agda.readthedocs.io/en/latest/language/coverage-checking.html)). OCaml's `-> .` is the ML counterpart; see [[Proof Assistant Kernels]] for the kernels that re-check such definitions.
- **Scala 3.** Uses Liu's space algebra ([[Pattern Matching Compilation#Scala 3, Swift, Haskell, C# and Python|details]]); the OOPSLA 2025 study below found most of its recent coverage bugs.

---

## ***Where It Is Now***

---

*As of December 2026, GHC's checker is mature and quiet, OCaml is fixing corner-case soundness, Rust is still designing how unsafe code should say "impossible", and Java and C# rely on compile-time checks plus a run-time exception. The newest work is about testing the checkers themselves.*

| Area | State, December 2026 | Source |
|---|---|---|
| **GHC** | LYG since 9.0. GHC 9.14.1 (19 December 2025) added `-Wincomplete-record-selectors` to `-Wall`, calling a partial record selector "at least as serious as a warning about missing patterns"; 9.2 had added `-Wredundant-bang-patterns` | [9.14.1 notes](https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html), [release post](https://www.haskell.org/ghc/blog/20251219-ghc-9.14.1-released.html), [9.2.1 notes](https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html) |
| **OCaml** | OCaml 5.5.0 (19 June 2026): "Protect check_counter_example_pat against polymorphic types, restoring type soundness" (#14434, #14652); private constructors used as GADT indices no longer trigger the unused-constructor warning (#14225) | [5.5.0 changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550) |
| **Rust** | By-value empty arms omittable since 1.82. Never patterns: RFC 3719 open, feature gate still required on rustc 1.97 (checked for this note); the 2024 project goal on empty-type patterns described the work as "80% done, which leaves about 80% more to do" | [project goal](https://goals.rust-lang.org/2024h2/Patterns-of-empty-types.html), [#118155](https://github.com/rust-lang/rust/issues/118155) |
| **Java** | Sealed and record-pattern exhaustiveness final since JDK 21; JDK 27 (September 2026) carries primitive patterns as a fifth preview (see [[Pattern Matching Compilation#Where It Is Now|Pattern Matching Compilation]]) | [JEP 441](https://openjdk.org/jeps/441) |
| **C#** | C# 15 with .NET 11 (released at .NET Conf, 10 to 13 November 2026): unions and `closed` hierarchies, not preview | [InfoQ](https://infoq.com/news/2026/11/dotnet-11-release), [C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15) |
| **Testing checkers** | Ikaros (Moser, Sotiropoulos, Zhang, Su; OOPSLA 2025) generates random ADTs, GADTs and pattern sets, either refined to be exhaustive by construction or checked against Z3. It found 16 bugs: 12 in scalac (10 fixed), 4 in javac (2 fixed), none in GHC. 10 of the 16 involved GADTs; half the scalac bugs involved constructors with uninhabited fields. Guards are future work | [paper](https://theosotr.github.io/assets/pdf/oopsla25.pdf), [SPLASH page](https://2025.splashcon.org/details/OOPSLA/197/Validating-Soundness-and-Completeness-in-Pattern-Match-Coverage-Analyzers) |

The Ikaros numbers line up with the theory: GHC's constraint-based checker, with years of bug fixing after LYG, held up; the checkers that bolt type reasoning onto a constructor-space or class-hierarchy model broke where types and emptiness interact. See [[Compiler Testing and Fuzzing]] for the wider practice.

---

## ***Trade-offs & Open Problems***

---

*Every checker trades soundness, completeness, speed and message quality against each other, and the theory guarantees no perfect answer. The open questions are mostly about where to put the burden: on the checker, the programmer, or a run-time check.*

- **Sound or complete, not both.** Inhabitation with GADTs is undecidable, so a checker either sometimes demands impossible cases (incomplete) or sometimes misses a real one (unsound). GHC, OCaml and Rust all aim for soundness and accept false "missing case" reports; in the OOPSLA 2025 study, 7 scalac bugs were unsound (a missing case not reported) while all 4 javac bugs were incomplete (a complete switch rejected).
- **Guards.** Opaque guards are simple and predictable but force dead `default` cases, which then swallow future missing cases. LYG's approach helps with pattern guards; arithmetic guards would need an SMT solver, with the cost and unpredictability that brings.
- **Fuel and heuristics leak into the language.** Whether OCaml accepts a match can depend on how wildcards are split and in what order cases appear; GHC's verdict can change with `-fmax-pmcheck-models`. Refutation cases and `COMPLETE` pragmas are the escape hatch, at the price of annotations the programmer must understand.
- **Lazy and unsafe semantics complicate "dead".** Haskell needs "inaccessible" next to "redundant"; Rust needs place validity and a new pattern form. Both exist because deleting a case can change behavior on a value that isn't really a value.
- **Open worlds.** Separate compilation makes compile-time exhaustiveness an approximation; Java and C# pay with a synthetic throwing default, and library authors must treat adding a permitted subclass or union case as a breaking change (the same question [[Swift Witness Tables and Resilience]] answers for Swift's `@frozen` enums).
- **Messages.** Rust and GHC print witnesses; javac does not. Choosing a small, readable counterexample is an expansion problem LYG addresses by splitting on negative facts first, and it gets harder with GADTs, where a printed witness must itself type-check (OCaml relaxed pattern typing so that reported patterns always do).
- **Testing the checkers.** Ikaros does not cover guards, and coverage checkers are a natural target for [[Translation Validation]]-style checking against a solver.

---

## ***Resources***

---

*Primary papers first, then compiler documentation and sources, then the run-time side in Java and C#.*

**Papers**

- Sebastian Graf, Simon Peyton Jones and Ryan G. Scott, "Lower Your Guards: A Compositional Pattern-Match Coverage Checker", ICFP 2020 ([PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/03/lyg.pdf), [page](https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/)).
- Georgios Karachalias, Tom Schrijvers, Dimitrios Vytiniotis and Simon Peyton Jones, "GADTs Meet Their Match", ICFP 2015 ([page](https://www.microsoft.com/en-us/research/?p=272871)).
- Jacques Garrigue and Jacques Le Normand, "GADTs and Exhaustiveness: Looking for the Impossible", EPTCS 241, 2017 ([arXiv](https://arxiv.org/abs/1702.02281)).
- Cyril Moser, Thodoris Sotiropoulos, Chengyu Zhang and Zhendong Su, "Validating Soundness and Completeness in Pattern-Match Coverage Analyzers", OOPSLA 2025 ([PDF](https://theosotr.github.io/assets/pdf/oopsla25.pdf)).
- Luc Maranget, "Warnings for Pattern Matching", JFP 2007 (background; see [[Pattern Matching Compilation]]).

**Compiler documentation and sources**

- GHC: [GHC.HsToCore.Pmc source](https://hackage.haskell.org/package/ghc-9.12.1/docs/src/GHC.HsToCore.Pmc.html); [warnings guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/using-warnings.html); release notes [9.0.1](https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html), [9.2.1](https://downloads.haskell.org/ghc/9.2.1/docs/html/users_guide/9.2.1-notes.html), [9.14.1](https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html).
- OCaml: [manual, GADTs (5.5)](https://ocaml.org/manual/5.5/gadts-tutorial.html); [5.5.0 changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550).
- Rust: [rustc dev guide, exhaustiveness checking](https://rustc-dev-guide.rust-lang.org/pat-exhaustive-checking.html); [Rust 1.82.0 announcement](https://blog.rust-lang.org/2024/10/17/Rust-1.82.0/); [PR #122792](https://github.com/rust-lang/rust/pull/122792); [RFC 3719](https://github.com/rust-lang/rfcs/pull/3719); [never patterns tracking issue](https://github.com/rust-lang/rust/issues/118155); [project goal](https://goals.rust-lang.org/2024h2/Patterns-of-empty-types.html).
- Agda: [coverage checking](https://agda.readthedocs.io/en/latest/language/coverage-checking.html).

**Java and C#**

- [JEP 441](https://openjdk.org/jeps/441); Brian Goetz and Gavin Bierman, ["Patterns: Exhaustiveness, Unconditionality, and Remainder"](https://openjdk.org/projects/amber/design-notes/patterns/exhaustiveness).
- [What's new in C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15); [union types reference](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union); [InfoQ on .NET 11](https://infoq.com/news/2026/11/dotnet-11-release).

**Worked examples in this note** marked "run for this note" were produced on the run machine with rustc 1.97.0 and javac 21.0.13. The Haskell and OCaml examples are quoted from the papers and manual, not run (no GHC or OCaml on the machine).

---

## ***Related Notes***

---

*Where coverage checking meets match compilation, type systems, unsafe semantics and compiler testing.*

- [[Pattern Matching Compilation]] — The base algorithm: clause matrices, usefulness, decision trees, and how each compiler lowers matches.
- [[Algebraic Data Type Representation]] — Uninhabited variants and niches: the same emptiness question at the layout level.
- [[Set-Theoretic Types]] — Patterns as sets of values: exhaustiveness and redundancy become emptiness checks on `input & ~covered`.
- [[Type Systems and Inference]] — GADTs, type equations and the solver the coverage checker calls.
- [[Dependent and Refinement Types]] — Where arithmetic guards could be reasoned about with SMT; indexed types and absurd patterns.
- [[Proof Assistant Kernels]] — Why total, covering definitions are required when programs are proofs.
- [[Undefined Behavior and Compiler Semantics]] — Why reading an empty type through a raw pointer is undefined behavior.
- [[Memory Models and Pointer Provenance]] — Places, validity and what unsafe Rust may hold in memory.
- [[Subtype Checking]] — The type tests behind Java and C# patterns over sealed and closed hierarchies.
- [[Swift Witness Tables and Resilience]] — Frozen versus resilient enums: the library-evolution side of open worlds.
- [[Compiler Testing and Fuzzing]] — Ikaros and the wider practice of finding compiler bugs automatically.
- [[Effect Types]] — Another analysis that must be sound under separate compilation.
- [[Lazy Evaluation and the STG Machine]] — Thunks, strictness and why Haskell needs "inaccessible" as well as "redundant".
- [[Generic Variance and Reified Casts]] — Erased generics, the reason Java's generic sealed checks are compile-time only.
