---
tags:
  - compilers
  - foundations
  - pattern-matching
  - decision-trees
  - backtracking-automata
  - exhaustiveness
  - usefulness
  - ocaml
  - rust
  - java
  - scala
  - haskell
  - swift
status: complete
sources:
  - https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf
  - https://icfpconference.org/archived/icfp2001/cristal.inria.fr/ICFP2001/Abstracts/8.html
  - https://resolve.cambridge.org/core/journals/journal-of-functional-programming/article/warnings-for-pattern-matching/3165B75113781E2431E3856972940347
  - https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_pattern_analysis/usefulness.rs.html
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_build/builder/matches/test.rs.html
  - https://doc.rust-lang.org/unstable-book/language-features/deref-patterns.html
  - https://openjdk.org/jeps/441
  - https://cr.openjdk.org/~alanb/sc-jdk26/api/java.base/java/lang/runtime/SwitchBootstraps.html
  - https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/runtime/SwitchBootstraps.java
  - https://mail.openjdk.org/pipermail/compiler-dev/2022-August/020206.html
  - https://mail.openjdk.org/pipermail/core-libs-dev/2023-June/106928.html
  - https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114418.html
  - https://inside.java/2026/05/08/jep532-target-jdk27/
  - https://infoq.com/news/2026/08/java-27-so-far
  - https://github.com/scala/scala3/blob/main/compiler/src/dotty/tools/dotc/transform/PatternMatcher.scala
  - https://infoscience.epfl.ch/record/225497
  - https://github.com/swiftlang/swift/blob/main/lib/Sema/TypeCheckSwitchStmt.cpp
  - https://github.com/swiftlang/swift/blob/main/lib/SILGen/SILGenPattern.cpp
  - https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/
  - https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html
  - https://source.dot.net/Microsoft.CodeAnalysis.CSharp/Binder/DecisionDagBuilder.cs.html
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol333-ecoop2025/html/LIPIcs.ECOOP.2025.2/LIPIcs.ECOOP.2025.2.html
  - http://home.cse.ust.hk/~parreaux/publication/oopsla26a/
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Clause Matrices, Specialization and the Default Matrix|Clause Matrices, Specialization and the Default Matrix]]
    - [[#Two Shapes of Output - Decision Trees and Backtracking Automata|Two Shapes of Output - Decision Trees and Backtracking Automata]]
    - [[#Usefulness - One Question Behind Exhaustiveness and Redundancy|Usefulness - One Question Behind Exhaustiveness and Redundancy]]
    - [[#Constructors Partition, Type Tests Overlap|Constructors Partition, Type Tests Overlap]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Maranget's Decision Trees and Column Heuristics|Maranget's Decision Trees and Column Heuristics]]
    - [[#OCaml - Optimized Backtracking With Static Exceptions|OCaml - Optimized Backtracking With Static Exceptions]]
    - [[#Rust - Candidates, Tests and a Remainder|Rust - Candidates, Tests and a Remainder]]
    - [[#Rust Exhaustiveness - rustc_pattern_analysis|Rust Exhaustiveness - rustc_pattern_analysis]]
    - [[#Java - typeSwitch, a Restart Index and a Chain of instanceof|Java - typeSwitch, a Restart Index and a Chain of instanceof]]
    - [[#Scala 3, Swift, Haskell, C# and Python|Scala 3, Swift, Haskell, C# and Python]]
    - [[#The Cost of Ordered Type Tests|The Cost of Ordered Type Tests]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A `match` or pattern `switch` lists cases in order, but the machine wants a small set of tests that each look at one value once. Match compilation turns the first into the second, and the same analysis tells the programmer which cases are missing or dead.*

- **Two output shapes.** A **decision tree** never tests the same part of the value twice but can blow up in size; a **backtracking automaton** stays linear in code size but may re-test after a case fails. OCaml uses an optimized backtracking scheme (Le Fessant and Maranget, ICFP 2001); Maranget's 2008 paper showed decision trees with sharing and a good column heuristic match or beat it.
- **One matrix algorithm.** Both shapes work on a **clause matrix** (rows are cases, columns are sub-values) using two operations: **specialize** the matrix for a constructor, or keep only the wildcard rows (the **default matrix**).
- **Usefulness drives warnings.** A case is redundant if it is not useful after the cases above it; a match is exhaustive exactly when a wildcard `_` would not be useful. The problem is NP-complete in general, yet Maranget's 2007 algorithm and its descendants (OCaml, Rust's `rustc_pattern_analysis`, Swift) are fast in practice.
- **Types are not tags.** ML and Rust variants carry a small integer tag ([[Algebraic Data Type Representation]]), so one `switch` dispatches. Java, Scala and C# patterns test types in a hierarchy where one value can match several cases, so they lower to an **ordered chain of type tests**; Java does this at link time through `SwitchBootstraps.typeSwitch`, which now spins a hidden class of `instanceof` tests.
- **Late 2026.** JDK 27 (15 September 2026) carries primitive patterns as a fifth preview (JEP 532); Rust's deref patterns remain unstable; OCaml 5.5 (June 2026) left the match compiler alone apart from a soundness fix in counterexample checking; research has moved to pattern algebras (ECOOP 2025) and backtracking-free recursive patterns (OOPSLA 2026).

---

## ***The Problem***

---

*Source-level matching is first-match-wins over overlapping, nested patterns. A naive translation tests each case top to bottom and re-reads the same fields many times; a clever one must still preserve the order and say what the user forgot.*

Take a three-boolean match (the example from rustc's own source comments, in [rustc_mir_build/builder/matches/mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs)):

```rust
match (x, y, z) {
    (true , _    , true ) => 0,
    (false, false, _    ) => 1,
    (_    , true , _    ) => 2,
    (true , _    , false) => 3,
}
```

Three facts make this hard:

| Fact | Why it bites |
|---|---|
| Rows overlap | `(true, true, true)` matches rows 0 and 2; first match wins, so order is semantics |
| Wildcards span columns | Row 2 doesn't care about `x`, so a test on `x` can't decide whether row 2 applies |
| Nesting | Real patterns go several constructors deep (`Some(Pair(_, 0))`), so each test opens new sub-values to test |

The naive scheme, "try row 0; if it fails try row 1; ...", tests `x` up to three times on the way to arm 3. The opposite extreme, splitting on `x` and copying every row that has a wildcard in that column into both branches, tests `x` once but copies row 2's code into two places. With many wildcard rows the copies multiply.

The compiler also owes the user two diagnostics, and both are the same question about the matrix:

- **Non-exhaustive:** some value matches no row. Rust reports a witness: on a match over `(Option<u8>, bool)` with arms `(Some(0), _)`, `(_, false)` and `(Some(0), false)`, rustc 1.97 says ``non-exhaustive patterns: `(None, true)` not covered`` (run on this note's machine).
- **Redundant:** a row can never be chosen. For the same match rustc warns that `(Some(0), false)` is unreachable because the first two arms "collectively" cover it.

---

## ***Foundations***

---

*Everything rests on the clause matrix and two operations on it. Code generation picks a column to test; warnings ask whether a row adds anything. The one extra idea needed for Java and Scala is that type tests, unlike constructor tests, do not split values into disjoint groups.*

### Clause Matrices, Specialization and the Default Matrix

*Write the cases as a matrix $P$ with an action vector $A$: row $j$ holds the patterns for case $j$, and column $i$ stands for one sub-value of the scrutinee, called an occurrence.*

Maranget defines two operations ([Maranget 2008](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)). For a constructor $c$ of arity $a$:

$$
S(c, P):\quad \text{row } (p_1, p_2, \dots, p_n) \mapsto
\begin{cases}
(r_1, \dots, r_a, p_2, \dots, p_n) & \text{if } p_1 = c(r_1, \dots, r_a)\\
(\_, \dots, \_, p_2, \dots, p_n) & \text{if } p_1 = \_\\
\text{(row dropped)} & \text{if } p_1 = c'(\dots),\ c' \ne c
\end{cases}
$$

$$
D(P):\quad \text{row } (p_1, p_2, \dots, p_n) \mapsto
\begin{cases}
(p_2, \dots, p_n) & \text{if } p_1 = \_\\
\text{(row dropped)} & \text{otherwise}
\end{cases}
$$

*In words: specializing for $c$ keeps the rows that could match a value built with $c$, replacing the head with its fields; the default matrix keeps only the rows that don't care about column 1, for values whose head constructor no row mentions.* Or-patterns expand a row into several rows. The default matrix is needed only when the constructors in column 1 don't cover the whole type (its "signature").

### Two Shapes of Output - Decision Trees and Backtracking Automata

*Both shapes come from the same recursion; they differ in what happens to a row whose column-1 pattern is a wildcard when you test column 1.*

- **Decision tree.** Pick a column, emit a `switch` on it, and recurse on $S(c, P)$ for each constructor $c$ present plus $D(P)$ for the rest. Wildcard rows are copied into every branch. No occurrence is tested twice on any path, but code can grow exponentially: for a diagonal $n \times n$ matrix the plain tree has $2^{n+1} - 2$ switches while a version with shared subtrees (a DAG) has $2n$ ([Maranget 2008](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)).
- **Backtracking automaton.** Cut the matrix into vertical blocks so that, within a block, column 1 has either all constructors or all wildcards. Compile each block; if it fails, jump to the next block. Each row's code is emitted once (linear size), but after a jump the next block may re-test a field already examined. This is Augustsson's 1985 scheme, which Le Fessant and Maranget optimized for OCaml ([ICFP 2001 abstract](https://icfpconference.org/archived/icfp2001/cristal.inria.fr/ICFP2001/Abstracts/8.html)).

For the three-boolean example (`T` is `true`, `F` is `false`):

```mermaid
flowchart LR
  subgraph DT["Decision tree: each value tested at most once"]
    x1{x} -->|T| z1{z}
    x1 -->|F| y1{y}
    z1 -->|T| a0[arm 0]
    z1 -->|F| y2{y}
    y2 -->|T| a2[arm 2]
    y2 -->|F| a3[arm 3]
    y1 -->|F| a1[arm 1]
    y1 -->|T| a2b[arm 2]
  end
  subgraph BT["Backtracking (rustc before MIR opts)"]
    bx{x} -->|T| bz{z}
    bx -->|F| by{y}
    bz -->|T| b0[arm 0]
    by -->|F| b1[arm 1]
    bz -->|F| r{remainder: y}
    by -->|T| r
    r -->|T| b2[arm 2]
    r -->|F| rx{x again} --> rz{z again} --> b3[arm 3]
  end
```

The decision tree reaches arm 3 in three tests; the backtracking version, as rustc first emits it, takes five, but writes each arm's code once. (The re-tests of `x` and `z` are provably redundant on that path, and rustc's MIR optimizations remove them, as shown later.)

### Usefulness - One Question Behind Exhaustiveness and Redundancy

*A pattern vector $q$ is **useful** with respect to matrix $P$ if some value matches $q$ and no row of $P$. Exhaustiveness and redundancy are both one usefulness query.*

Maranget's recursive definition ([Warnings for pattern matching, JFP 2007](https://resolve.cambridge.org/core/journals/journal-of-functional-programming/article/warnings-for-pattern-matching/3165B75113781E2431E3856972940347)):

$$
U(P, q) =
\begin{cases}
\text{true if } P \text{ has no rows, false otherwise} & n = 0\\
U(S(c,P),\ S(c,q)) & q_1 = c(\dots)\\
\bigvee_{c \in \Sigma} U(S(c,P),\ S(c,q)) & q_1 = \_,\ \Sigma \text{ complete}\\
U(D(P),\ (q_2,\dots,q_n)) & q_1 = \_,\ \Sigma \text{ incomplete}
\end{cases}
$$

*In words: to ask whether $q$ adds anything, push both $q$ and the matrix through the same constructor; when $q$ has a wildcard, try every constructor the column uses if they cover the type, otherwise jump straight to the default matrix, since a missing constructor is a value nobody handles.* $\Sigma$ is the set of head constructors in column 1.

Then:

- Row $j$ is **redundant** iff $U(P_{1..j-1}, p_j)$ is false.
- $P$ is **exhaustive** iff $U(P, (\_, \dots, \_))$ is false; running $U$ so it returns the value it found gives a **witness**, the counterexample a compiler prints.

Usefulness is NP-complete in general (Sekar, Ramesh and Ramakrishnan 1995, cited by [Maranget 2008](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)); rustc's comments give the reduction: a row per clause of a boolean formula, and the final `_` arm is reachable only if some assignment satisfies none of the clauses ([rustc source](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs)). Real matches are small and shallow, so the worst case is rare. The same quantity also guides code generation: Maranget calls column $i$ **needed** for row $j$ when every decision tree must test it before reaching row $j$, and proves this holds when the pattern there is a constructor, or a wildcard whose row becomes useless once column $i$ is deleted.

### Constructors Partition, Type Tests Overlap

*The matrix method assumes that two different constructors match disjoint sets of values. Algebraic data types guarantee it; class hierarchies don't.*

- An OCaml or Rust value has exactly one head constructor, stored as a tag. A `switch` on the tag sends each value to exactly one branch, so $S(c, P)$ for different $c$ never compete.
- A Java object of class `ArrayList` matches `case List l`, `case Collection c` and `case Object o` at once. Cases can't be sorted into disjoint branches by one test, and the source order decides the winner. Java forbids the obvious mistakes at compile time with **dominance** rules (a `case CharSequence cs` before `case String s` is an error) ([JEP 441](https://openjdk.org/jeps/441)), but legal programs still need tests in order.
- Even inside ML the assumption needs care: OCaml's precompilation splits the matrix so that any two heads in a block are either equal or disjoint, and notes that two extension constructors "that may or may not be equal due to hidden rebinding cannot occur in the same simple pm" ([matching.ml](https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml)).

This is why the cost model in [[#The Cost of Ordered Type Tests|The Cost of Ordered Type Tests]] differs so much between ML-family languages and object-oriented ones; each individual test is a [[Subtype Checking|subtype check]].

---

## ***How We Got Here***

---

*Match compilation was worked out for ML and lazy functional languages in the 1980s, refined for OCaml and SML around 2000, and reached mainstream object-oriented languages in the late 2010s and 2020s, where type tests replaced tags.*

```mermaid
timeline
  title Pattern matching compilation
  1985 : Augustsson - backtracking automata for lazy ML
       : Baudinet and MacQueen - decision trees with a relevance heuristic (SML)
  1987 : Wadler - match compiler chapter in Peyton Jones's book, basis of early OCaml
  1992 : Pettersson - decision DAGs with shared subtrees
  1995 : Sekar et al. - usefulness is NP-complete
  2000 : Scott and Ramsey - do match heuristics matter? (SML/NJ)
  2001 : Le Fessant and Maranget - optimized backtracking, adopted by OCaml
  2007 : Maranget - Warnings for pattern matching (usefulness, JFP)
  2008 : Maranget - good decision trees, necessity heuristics
  2016 : Liu - space engine for Scala exhaustivity, later used by Swift
  2020 : Lower Your Guards - GHC coverage checker (shipped in GHC 9.0)
  2023 : Java 21 finalizes pattern switch (JEP 441) via typeSwitch
  2025 : Algebra of Patterns - negation and order-free matching (ECOOP)
  2026 : JDK 27 - primitive patterns, fifth preview
```

- **1985 to 1992.** Augustsson's backtracking automata and Baudinet and MacQueen's decision trees set the two shapes; Pettersson added sharing ([Maranget 2008, related work](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)). OCaml's match compiler was first based on "Peyton-Jones, The Implementation of functional programming languages, chapter 5", Wadler's chapter ([matching.ml header](https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml)).
- **2000 to 2008.** Scott and Ramsey measured heuristics in SML/NJ; Le Fessant and Maranget added "commutation of patterns, use of exhaustiveness information, and control flow optimization through the use of labeled static exceptions" to backtracking and reported faster matching "without increasing final code size" ([ICFP 2001](https://icfpconference.org/archived/icfp2001/cristal.inria.fr/ICFP2001/Abstracts/8.html)). Maranget then tied warnings to usefulness (2007) and showed decision trees could compete (2008).
- **2016 to 2020.** Typed languages with richer patterns needed better checkers: Fengyun Liu's space algebra for Scala ([Scala Symposium 2016](https://infoscience.epfl.ch/record/225497)), later adopted by Swift; GHC's guard-tree checker "Lower Your Guards" by Graf, Peyton Jones and Scott ([ICFP 2020](https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/)), completed in [GHC 9.0.1](https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html).
- **2021 to 2026.** Java added pattern `switch` in previews from JDK 17 and finalized it with record patterns in JDK 21 ([JEP 441](https://openjdk.org/jeps/441)), choosing to compile the test sequence at link time with `invokedynamic`. C# builds a decision DAG in Roslyn ([DecisionDagBuilder.cs](https://source.dot.net/Microsoft.CodeAnalysis.CSharp/Binder/DecisionDagBuilder.cs.html)). Rust split its exhaustiveness checker into a reusable crate shared with rust-analyzer ([usefulness.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_pattern_analysis/usefulness.rs.html)).

---

## ***How It Works***

---

*Each compiler below makes the same two choices: which output shape, and how to pick the next test. The differences come from what a "constructor" is in that language: a tag, an enum discriminant, a class, or a user-defined extractor.*

### Maranget's Decision Trees and Column Heuristics

*The scheme `CC` is correct whatever column it picks, so all the engineering goes into the choice and into sharing identical subtrees.*

Scheme `CC` ([Maranget 2008](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)):

1. No rows: `Fail` (only reachable in a non-exhaustive match).
2. First row all wildcards: `Leaf(a1)`, first-match semantics in one line.
3. Otherwise pick a column, swap it to the front, emit `Switch` on its occurrence with one branch per head constructor ($S(c,P)$) plus a default ($D(P)$) if the constructors don't cover the type.

The paper scores columns with heuristics, combined left to right as tie-breakers:

| Letter | Heuristic | Prefers columns where... |
|---|---|---|
| f | first row | the first row has a constructor (Baudinet and MacQueen's "relevance") |
| d | small default | few rows have wildcards |
| b | small branching | the switch has few branches |
| a | arity | the constructors have small total arity |
| n | needed columns | the column is needed by many rows |
| p | needed prefix | the column is needed by rows 1..k for the largest k |
| q | constructor prefix | rows 1..k have constructors (a cheap stand-in for p) |

Measured on 54 real matches from OCaml, Coq, Why and CIL, with sizes and average path lengths relative to OCaml's backtracking compiler (100):

| Heuristic | Size (with sharing) | Average path length |
|---|---|---|
| q | 93 | 86 |
| p | 95 | 86 |
| f | 98 | 87 |
| N (naive left-to-right) | 115 | 91 |

*Reading the table: with necessity-based choice and maximal sharing, decision trees came out smaller and shorter than OCaml's optimized backtracking. Without sharing, sizes ranged from 122 to 168.* The paper's favourite combination is `pba`; `qba` avoids usefulness computations. On a PCF interpreter, `qba` cut the average path length from 4.02 (OCaml's compiler) to 3.14 and ran at 89 to 95% of OCaml's time, while the naive order ran at 110 to 156%. Sharing comes cheaply by hash-consing the subtrees.

### OCaml - Optimized Backtracking With Static Exceptions

*OCaml still compiles matches with Le Fessant and Maranget's backtracking scheme: split the matrix into blocks, compile each, and chain them with static exceptions that become plain jumps.*

The header of `lambda/matching.ml` on trunk describes three phases ([source](https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml)):

1. **Precompilation** splits the match along its first column into an ordered list of sub-matches whose column-1 heads are pairwise equal or disjoint.
2. **Compilation** of each sub-match groups rows by head ("divide"), recurses on each cell, and recombines "using a switch or some ifs, and if the matching can fail, introduce a jump to the next pm".
3. **Chaining** nests the pieces in `catch ... with <exit i> -> ...` handlers in source order, and discards handlers whose exit is never raised.

```text
catch
  catch
    <first body>
  with <exit i> ->
    <second body>
with <exit j> ->
  <third body>
```

The `exit` is a static exception in OCaml's Lambda IR: it can only jump to an enclosing handler in the same function, so later passes turn it into a branch, not a stack unwind. Exhaustiveness information (from the type checker's `Parmatch` module, which implements the 2007 usefulness algorithm) lets the compiler drop the final failure case and its test.

### Rust - Candidates, Tests and a Remainder

*rustc builds MIR directly with a backtracking automaton and says so in its comments: it never duplicates an arm's code except for or-patterns, and accepts re-tests that later MIR passes can remove.*

The lowering keeps one **candidate** per arm, each a list of pending tests on places ("match pairs"). Its loop ([mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs)):

1. **Pick a test** from the first match pair of the highest-priority candidate. The comment admits "taking the first match pair is somewhat arbitrary" (Maranget's naive order).
2. **Sort candidates** into one bucket per outcome, rewriting their match pairs to record what is now known. A candidate whose pattern says nothing about the tested place (a wildcard there) can't be sorted, so sorting **stops** at it.
3. **Recurse** into each bucket; the unsorted candidates become the **remainder**, tried if the buckets fail.

The rustc comment explains the choice: the decision-tree method "would generate 2 separate code-paths" for a wildcard row, which "can create an exponential amount of code", so "In rustc, we opt instead for the 'backtracking automaton' approach. This guarantees we never duplicate a candidate (except in the presence of or-patterns)". The guarantee is enforced by the type system: candidates are passed as `&mut Candidate`, which can't be copied.

Test kinds and their MIR ([test.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_build/builder/matches/test.rs.html)):

| Pattern | Test | MIR |
|---|---|---|
| enum variant | `Switch` | read `discriminant(place)`, then `switchInt` over variant values |
| integer or `char` literal | `SwitchInt` | `switchInt` on the value with a catch-all |
| `bool` | `If` | two-way branch |
| `&str` literal | `StringEq` | call `<str as PartialEq>::eq` (so exhaustiveness soundness "relies ... on the `PartialEq` impl for `str` to be correct") |
| range `a..=b` | `Range` | `a <= v && v <= b` |
| slice `[a, .., b]` | `SliceLen` | length `==` or `>=` |

Unoptimized MIR for the three-boolean match, from rustc 1.97.0 (`-C opt-level=0 --emit=mir`, run for this note), shows the remainder re-testing `x` and `z`:

```text
bb0: switchInt(_4.0 /* x */) -> [0: bb3, otherwise: bb2]
bb2: switchInt(_4.2 /* z */) -> [0: bb1, otherwise: bb10]   // bb10: arm 0
bb3: switchInt(_4.1 /* y */) -> [0: bb9, otherwise: bb1]    // bb9: arm 1
bb1: switchInt(_4.1 /* y */) -> [0: bb4, otherwise: bb8]    // remainder; bb8: arm 2
bb4: switchInt(_4.0 /* x */) -> [0: bb5, otherwise: bb6]    // re-test x
bb6: switchInt(_4.2 /* z */) -> [0: bb7, otherwise: bb5]    // re-test z; bb7: arm 3
bb5: unreachable
```

With `-O`, the re-tests are gone: the remainder block branches only on `y`, and arm 3's block carries `assume(x)` and `assume(!z)` in place of the two tests. Cleaning up such redundant branches is the job of passes like [[Jump Threading]]. An enum match becomes one `discriminant` read and one `switchInt` with a target per variant, which LLVM can turn into a jump table (see [[Branch Lowering and If-Conversion]]).

Guards complicate borrow checking: rustc adds **false edges** from each arm's pre-binding block to the next candidate, so the borrow checker assumes any earlier pattern or guard may or may not have run, and can't depend on the exact shape of the tree ([mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs)). See [[Flow-Sensitive Borrow Checking]].

### Rust Exhaustiveness - rustc_pattern_analysis

*Rust's checker is Maranget's usefulness algorithm extended for integers, slices, references, empty types and unsafe places, packaged as a crate that rust-analyzer also uses.*

From the module documentation of [usefulness.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_pattern_analysis/usefulness.rs.html):

- **Computed together.** Exhaustiveness and per-arm usefulness come out of one pass that loops "for each constructor { for each pattern { ... } }"; or-pattern alternatives get their own usefulness, so `Some(_) | Some(0)` flags the redundant `Some(0)`.
- **Constructor splitting.** You can't enumerate every `u64`. Ranges are split at the boundaries the arms mention: for arms on `0..=100`, `50..=150` and `0..=200`, only `0..50`, `50..=100`, `101..=150`, `151..=200` and `201..` need checking.
- **Relevancy pruning.** Branches that can't change any row's verdict are skipped; for one reported issue (#118437) this turned $2^n$ work into linear time. Witnesses for irrelevant cases are not reported, which keeps messages short.
- **Places, not values.** A match reads a place, which behind a raw pointer or in a union may hold invalid data. For `enum Void {}`, `match *ptr { _ => .. }` is reachable but an arm binding `_a` is not, so the lint speaks of *redundant* arms, not unreachable ones.
- **Opaque constants** that can't be turned into patterns take no part in exhaustiveness.

### Java - typeSwitch, a Restart Index and a Chain of instanceof

*javac doesn't build a decision tree for a pattern switch. It emits one `invokedynamic` that returns the index of the first matching label from a given position, then a `tableswitch` on that index; guards that fail re-enter with a higher starting position.*

Source (Java 21):

```java
sealed interface Shape permits Circle, Square, Rect {}
record Circle(double r) implements Shape {}
record Square(double s) implements Shape {}
record Rect(double w, double h) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Square q when q.s() == 0 -> 0;
        case Square q -> q.s() * q.s();
        case Rect(double w, double h) -> w * h;
    };
}
```

`javap -c` of javac 21.0.13 output (run for this note), trimmed:

```text
 9: aload_1                     // selector
10: iload_2                     // restart index, starts at 0
11: invokedynamic typeSwitch:(Ljava/lang/Object;I)I
                                // bootstrap args: Circle, Square, Square, Rect
16: tableswitch { 0: 58  1: 79  2: 104  3: 124  default: 48 }
48: new java/lang/MatchException ... athrow
79: checkcast Square ...        // case 1: evaluate guard q.s() == 0
92: ifeq 100                    //   guard true -> arm body
95: iconst_2
96: istore_2                    //   guard false -> restart at label 2
97: goto 9
```

The bootstrap `SwitchBootstraps.typeSwitch` receives the labels as `Class`, `String`, `Integer` or `EnumDesc` constants and links a call site that "returns the index of the first element in the `labels` array starting from the `restart` index", `-1` for `null` and the array length for no match ([javadoc](https://cr.openjdk.org/~alanb/sc-jdk26/api/java.base/java/lang/runtime/SwitchBootstraps.html)). The `default` branch throws `MatchException`, the run-time safety net for a sealed hierarchy that changed after compilation ([JEP 441](https://openjdk.org/jeps/441)).

How the bootstrap evolved:

| When | Change | Effect |
|---|---|---|
| JDK 17 to 20 | Loop over the labels at run time | "fairly slow, it basically goes through the labels in a loop" |
| June 2023 (JDK-8291966) | Build a `MethodHandle` tree: `switch (restartIndex)` then nested `instanceof ? i : ...` | Long switch about 1.52M to 2.63M ops/s ([integration](https://mail.openjdk.org/pipermail/core-libs-dev/2023-June/106928.html)) |
| Nov 2023 (JDK-8319220) | Generate bytecode with the ClassFile API instead | Past about 40 to 50 cases the handle chain stopped inlining; a 100-case switch now runs at 505K ops/s against 522K for a hand-written `if`/`instanceof` chain ([review](https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114418.html)) |

Current `SwitchBootstraps.java` on the JDK master branch spins a hidden nestmate class whose method does a `tableswitch` on the restart index into a linear run of `instanceof` tests, one per label in source order, with special paths for enum constants, hidden classes and primitive exactness checks ([source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/runtime/SwitchBootstraps.java)). It is a backtracking automaton built at link time, with the restart index as its "jump to the next block".

Record patterns are flattened by javac before the bootstrap sees them. Since JDK-8291769 (2022), consecutive cases with the same record type are grouped into one outer case with a nested switch on the component, and accessor exceptions are wrapped in `MatchException` through an exception table instead of proxy methods ([review](https://mail.openjdk.org/pipermail/compiler-dev/2022-August/020206.html)):

```java
case Box(String s) -> ...      case Box b -> switch (b.o()) {
case Box(Integer i) -> ...  =>      case String s -> ...
case Box(Number n) -> ...           case Integer i -> ...
                                    case Number n -> ...
                                    default -> continue-with-outer-switch; }
```

Why link time? The labels name classes that may change between compilation and run, the bootstrap can see the actual loaded classes, and the JVM can improve the generated code without recompiling user programs, which is exactly what the two changes above did. The same mechanism backs other language features; see [[Method Handles and invokedynamic]].

### Scala 3, Swift, Haskell, C# and Python

*The other mainstream compilers split along the same lines: tag-based languages lean on switches and matrix algorithms, class-based ones on ordered tests plus a separate exhaustiveness engine.*

| Language | Code generation | Exhaustiveness |
|---|---|---|
| **Scala 3** | `PatternMatcher` builds a "plan" of tests, lets, labeled blocks and returns, then optimizes it "by merging common tests and eliminating dead code"; only `Int`, `Byte`, `Short`, `Char` and `String` constants become a real `switch`, and only past a small threshold (`MinSwitchCases = 4`, "at least 3 cases + default") ([PatternMatcher.scala](https://github.com/scala/scala3/blob/main/compiler/src/dotty/tools/dotc/transform/PatternMatcher.scala)) | Liu's space engine: exhaustive iff (space of the scrutinee type) minus (union of pattern spaces) is empty ([Liu 2016](https://infoscience.epfl.ch/record/225497)) |
| **Swift** | SILGen specializes a pattern **clause matrix** row by row and uses checked-cast branches for type patterns ([SILGenPattern.cpp](https://github.com/swiftlang/swift/blob/main/lib/SILGen/SILGenPattern.cpp)) | `SpaceEngine`, "based on Fengyun Liu's" algorithm, with redundancy warnings "based on Luc Maranget's 'Warnings for pattern matching'" ([TypeCheckSwitchStmt.cpp](https://github.com/swiftlang/swift/blob/main/lib/Sema/TypeCheckSwitchStmt.cpp)) |
| **Haskell (GHC)** | The desugarer lowers equations to Core `case` expressions on constructors ([[Lazy Evaluation and the STG Machine\|laziness]] constrains which tests may run first) | Lower Your Guards: desugar patterns to **guard trees** with three constructs, then check them with a constraint solver that tracks long-distance facts ([ICFP 2020](https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/)) |
| **C#** | Roslyn builds a **decision DAG**, "a finite state automaton", by computing a state per set of partially matched cases and its successors; the DAG is used for both semantic analysis and lowering ([DecisionDagBuilder.cs](https://source.dot.net/Microsoft.CodeAnalysis.CSharp/Binder/DecisionDagBuilder.cs.html)) | Read off the same DAG |
| **Python** | CPython 3.13 compiles `match` to one `MATCH_CLASS` test per case, top to bottom (checked with `dis` for this note) | None; a match that falls through does nothing |

Scala extractors (`unapply`) and Python class patterns call user code, so a compiler can't freely reorder or merge their tests the way it can with constructor tags; that is part of why both stay close to source order.

### The Cost of Ordered Type Tests

*When the scrutinee is a tagged variant, matching costs one tag load and one indexed jump. When it is an object in a class hierarchy, it costs up to one subtype check per earlier case, and most of those checks fail.*

| Scrutinee | Dispatch | Cost to reach case $k$ of $n$ |
|---|---|---|
| Rust enum, OCaml variant | load tag, `switch` | $O(1)$ with a jump table, $O(\log n)$ as a compare tree |
| Java sealed type via `typeSwitch` | `instanceof` per label from the restart index | up to $k$ subtype checks |
| Scala 3 class patterns, Python | type test per case | up to $k$ type tests (plus extractor calls) |

- **Most tests fail.** In a $k$-th case match, $k-1$ tests answer "no". Subtype-check schemes tuned for hits do poorly there, which HotSpot engineers cited when replacing the old one-element secondary super cache (see [[Subtype Checking]]).
- **Interfaces cost more.** A test against a class is a display load and compare; a test against an interface searches the secondary supers. A switch over a sealed *interface*'s permitted records tests the records (final classes, cheap), but a `case Comparable c` is an interface test.
- **Order is a tuning knob.** Because first match wins and dominance forbids some orders, programmers can only reorder disjoint cases. Putting frequent cases first helps; the JIT's type profile at each `instanceof` also lets C2 speculate on the common class (see [[Deoptimization and Speculation]]).
- **Sealed hierarchies could do better.** A closed set of final permitted classes could be numbered and dispatched like tags, as closed-world compilers do with preorder ranges ([[Closed-World AOT Compilation]]); see [[Enum Dispatch]] for why that matters for performance. The `typeSwitch` design keeps that option open, since the bootstrap sees the real classes, but as of the master source checked for this note it emits a linear `instanceof` chain.

---

## ***Where It Is Now***

---

*As of December 2026, the algorithms are settled and the action is in language features that add new kinds of patterns, each of which needs its own test kind and its own exhaustiveness rule.*

| Area | State, December 2026 | Source |
|---|---|---|
| **Java** | Pattern switch and record patterns final since JDK 21. Primitive types in patterns: fourth preview in JDK 26 (JEP 530), fifth preview in JDK 27, released 15 September 2026 (JEP 532), the only pattern-matching JEP in that release | [inside.java](https://inside.java/2026/05/08/jep532-target-jdk27/), [InfoQ, Aug 2026](https://infoq.com/news/2026/08/java-27-so-far) |
| **JDK runtime** | `typeSwitch` spins a hidden class of `instanceof` tests with ClassFile API; handles primitive exactness checks for the preview | [SwitchBootstraps.java](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/runtime/SwitchBootstraps.java) |
| **Rust** | MIR lowering is a backtracking automaton picking tests in first-match-pair order; `rustc_pattern_analysis` shared with rust-analyzer. Deref patterns (matching through `Box`, `Rc` and similar by their target) are unstable, tracking issue #87121, and supersede `box_patterns` | [mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs), [unstable book](https://doc.rust-lang.org/unstable-book/language-features/deref-patterns.html) |
| **OCaml** | Trunk's `matching.ml` still cites Le Fessant and Maranget 2001. OCaml 5.5.0 (19 June 2026) changed no match compilation; its one exhaustiveness-related item restores soundness in `check_counter_example_pat` for polymorphic types | [matching.ml](https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml), [5.5.0 changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550) |
| **GHC** | Lower Your Guards since 9.0 | [9.0.1 notes](https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html) |
| **Research** | *The Algebra of Patterns* (Binder and Ermantraut, ECOOP 2025) adds negation and and-patterns plus a `default` clause so cases can be order-independent, compiling them via disjunctive normal form and Maranget-style decision trees. *Programming with Composable Recursive Patterns and Transformations* (Cheng, Ferrari, Adams, Parreaux, OOPSLA 2026) compiles recursive patterns in MLscript "into backtracking-free code" linear in the input | [ECOOP 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol333-ecoop2025/html/LIPIcs.ECOOP.2025.2/LIPIcs.ECOOP.2025.2.html), [OOPSLA 2026](http://home.cse.ust.hk/~parreaux/publication/oopsla26a/) |

---

## ***Trade-offs & Open Problems***

---

*There is no free lunch between code size and test count, and the theory is NP-hard even before user code, guards and open hierarchies enter. Production compilers pick simple rules and lean on later passes.*

- **Size versus speed.** Decision trees test less but can be exponentially large; backtracking is linear but re-tests. Sharing (DAGs, hash-consing) narrows the gap, and so do generic cleanups such as rustc's MIR optimizations.
- **Optimal is out of reach.** Usefulness is NP-complete, and choosing the best column order is guided by heuristics measured on small benchmark sets (54 matches in Maranget 2008). rustc still uses the naive first-match-pair choice and notes it "might do better".
- **Guards and side effects.** A guard can fail after its pattern matched, so its row can't be merged with later rows, and checkers treat guards as opaque except for literal `true` ([JEP 441](https://openjdk.org/jeps/441)). Lower Your Guards reasons about guards that are themselves pattern bindings, but arbitrary boolean guards stay opaque (see [[Coverage Checking with Guards and GADTs]]).
- **User code in patterns.** Extractors, `Deref` impls and `PartialEq` on strings run during matching. Their side effects fix the test order, and rustc's exhaustiveness depends for soundness on the standard `str` equality being correct.
- **Open versus closed worlds.** Exhaustiveness over a sealed hierarchy is "a compile-time approximation of true run-time exhaustiveness" ([JEP 441](https://openjdk.org/jeps/441)); separate compilation needs a run-time `MatchException` path, and dispatch can't assume dense tags.
- **Messages.** Witnesses help, but reporting every missing case is expensive and noisy; Rust deliberately omits irrelevant witnesses, and the choice of which counterexample to show is still a design question.

---

## ***Resources***

---

*Primary papers first, then compiler sources whose comments explain the design, then the Java bootstrap history.*

**Papers**

- Luc Maranget, "Compiling Pattern Matching to Good Decision Trees", ML Workshop 2008 ([PDF](https://www.cs.tufts.edu/~nr/cs257/archive/luc-maranget/good-trees08.pdf)).
- Fabrice Le Fessant and Luc Maranget, "Optimizing Pattern Matching", ICFP 2001 ([abstract](https://icfpconference.org/archived/icfp2001/cristal.inria.fr/ICFP2001/Abstracts/8.html)).
- Luc Maranget, "Warnings for Pattern Matching", JFP 17(3), 2007 ([Cambridge](https://resolve.cambridge.org/core/journals/journal-of-functional-programming/article/warnings-for-pattern-matching/3165B75113781E2431E3856972940347)).
- Fengyun Liu, "A Generic Algorithm for Checking Exhaustivity of Pattern Matching", Scala Symposium 2016 ([EPFL](https://infoscience.epfl.ch/record/225497)).
- Sebastian Graf, Simon Peyton Jones and Ryan Scott, "Lower Your Guards", ICFP 2020 ([Microsoft Research](https://www.microsoft.com/en-us/research/publication/lower-your-guards-a-compositional-pattern-match-coverage-checker/)).
- David Binder and Lean Ermantraut, "The Algebra of Patterns", ECOOP 2025 ([LIPIcs](https://drops.dagstuhl.de/storage/00lipics/lipics-vol333-ecoop2025/html/LIPIcs.ECOOP.2025.2/LIPIcs.ECOOP.2025.2.html)).
- Luyu Cheng, Florent Ferrari, Michael D. Adams and Lionel Parreaux, "Programming with Composable Recursive Patterns and Transformations", OOPSLA 2026 ([page](http://home.cse.ust.hk/~parreaux/publication/oopsla26a/)).

**Compiler sources**

- OCaml: [lambda/matching.ml](https://github.com/ocaml/ocaml/blob/trunk/lambda/matching.ml); [OCaml 5.5.0 changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550).
- Rust: [rustc_mir_build matches/mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_mir_build/src/builder/matches/mod.rs), [matches/test.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_build/builder/matches/test.rs.html), [rustc_pattern_analysis usefulness.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_pattern_analysis/usefulness.rs.html), [deref patterns](https://doc.rust-lang.org/unstable-book/language-features/deref-patterns.html).
- Scala 3: [PatternMatcher.scala](https://github.com/scala/scala3/blob/main/compiler/src/dotty/tools/dotc/transform/PatternMatcher.scala).
- Swift: [SILGenPattern.cpp](https://github.com/swiftlang/swift/blob/main/lib/SILGen/SILGenPattern.cpp), [TypeCheckSwitchStmt.cpp](https://github.com/swiftlang/swift/blob/main/lib/Sema/TypeCheckSwitchStmt.cpp).
- C#: [Roslyn DecisionDagBuilder.cs](https://source.dot.net/Microsoft.CodeAnalysis.CSharp/Binder/DecisionDagBuilder.cs.html).
- GHC: [9.0.1 release notes](https://downloads.haskell.org/ghc/9.0.1/docs/html/users_guide/9.0.1-notes.html).

**Java**

- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441); [SwitchBootstraps javadoc](https://cr.openjdk.org/~alanb/sc-jdk26/api/java.base/java/lang/runtime/SwitchBootstraps.html) and [source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/runtime/SwitchBootstraps.java).
- [JDK-8291769 review (record pattern translation)](https://mail.openjdk.org/pipermail/compiler-dev/2022-August/020206.html), [JDK-8291966 integration (MethodHandle typeSwitch)](https://mail.openjdk.org/pipermail/core-libs-dev/2023-June/106928.html), [JDK-8319220 review (bytecode typeSwitch)](https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114418.html).
- [JEP 532 targeted to JDK 27](https://inside.java/2026/05/08/jep532-target-jdk27/); [InfoQ, "Java 27 so far"](https://infoq.com/news/2026/08/java-27-so-far).

**Worked examples in this note** were produced on the run machine with rustc 1.97.0, javac 21.0.13 and CPython 3.13.

---

## ***Related Notes***

---

*Where match compilation meets type tests, branch lowering, IR design and the type checker.*

- [[Algebraic Data Type Representation]] — How the tag the match switches on is stored: OCaml blocks, Rust niches, Swift spare bits, GHC pointer tags.
- [[Subtype Checking]] — Each `instanceof` in a Java or Scala pattern chain is one of these checks; why failing checks dominate.
- [[Set-Theoretic Types]] — CDuce and Elixir type each clause with the input minus what earlier clauses caught.
- [[Virtual and Interface Dispatch]] — The other way to pick code by class: one indirect call instead of a chain of tests.
- [[Branch Lowering and If-Conversion]] — How the `switch` on a tag becomes a jump table, bit test or compare tree.
- [[Jump Threading]] — The kind of pass that removes the re-tests a backtracking automaton leaves behind.
- [[Type Systems and Inference]] — Algebraic data types, sealed hierarchies and the typing of patterns.
- [[Dependent and Refinement Types]] — Matching on indexed types, where erased arguments limit what may be matched.
- [[Linear and Uniqueness Types]] — Partial moves out of matched values.
- [[Flow-Sensitive Borrow Checking]] — Why rustc adds false edges between match arms.
- [[Intermediate Representations]] — MIR, Lambda and SIL, the IRs these lowerings target.
- [[Closed-World AOT Compilation]] — Where a sealed set of classes could be numbered like tags.
- [[Deoptimization and Speculation]] — How a JIT speculates on the common class at a type test.
- [[Method Handles and invokedynamic]] — Planned: the bootstrap mechanism behind `typeSwitch`.
- [[Generic Variance and Reified Casts]] — The casts javac inserts around erased generics, also type tests.
- [[Regular Expression Engines]] — The string-matching cousin: automata, backtracking and their size/time trade-off.
- [[Coverage Checking with Guards and GADTs]] — Exhaustiveness beyond plain constructors: Lower Your Guards, GADT impossible cases, OCaml refutation cases, Rust empty types and Java's remainder.
- [[Enum Dispatch]] — Sealed and closed hierarchies against tagged enums as a replacement for virtual calls.
