---
tags:
  - compilers
  - foundations
  - type-systems
  - linear-types
  - uniqueness-types
  - affine-types
  - substructural-types
  - ownership
  - move-semantics
  - rust
  - swift
  - haskell
  - oxcaml
  - clean
  - futhark
  - mojo
status: complete
sources:
  - https://apice.unibo.it/xwiki/bin/view/Publication/LinearlogicTcs50
  - https://researchr.org/publication/Wadler90-0
  - https://homepage.cs.uiowa.edu/~jgmorrs/eecs762f19/papers/wadler-linear.pdf
  - https://groups.seas.harvard.edu/courses/cs152/2022sp/lectures/lec17-substructural.pdf
  - https://ftp.cs.ru.nl/CSI/SoftwEng.FunctLang/papers/1994/smes94-guaranteeing.pdf
  - https://ftp.cs.ru.nl/Clean/html_report/CleanRep.2.2_11.htm
  - https://kar.kent.ac.uk/id/document/3283119
  - https://link.springer.com/chapter/10.1007/978-3-030-99336-8_13
  - https://arxiv.org/pdf/1710.09756
  - https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html
  - https://arxiv.org/abs/2604.15290
  - https://arxiv.org/abs/2104.00480v1
  - https://rust-lang.github.io/rfcs/1066-safe-mem-forget.html
  - https://rustc-dev-guide.rust-lang.org/mir/drop-elaboration.html
  - https://goals.rust-lang.org/2026/move-trait.html
  - https://forums.swift.org/t/accepted-se-0390-noncopyable-structs-and-enums/65157
  - https://github.com/apple/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md
  - https://forums.swift.org/t/accepted-se-0366-consume-operator-to-end-the-lifetime-of-a-variable-binding/62758
  - https://forums.swift.org/t/accepted-se-0427-noncopyable-generics/73560
  - https://swift.org/blog/announcing-swift-6/
  - https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md
  - https://forums.swift.org/t/second-review-se-0516-iterable/87106
  - https://blog.janestreet.com/oxidizing-ocaml-ownership/
  - https://www.research.ed.ac.uk/en/publications/oxidizing-ocaml-with-modal-memory-management/
  - https://oxcaml.org/documentation/uniqueness/intro/
  - https://kcsrk.info/ocaml/modes/oxcaml/2025/06/04/linearity_and_uniqueness/
  - https://futhark-lang.org/blog/2022-06-13-uniqueness-types.html
  - https://futhark-lang.org/blog/2026-07-21-rewriting-the-type-checker.html
  - https://borretti.me/article/how-australs-linear-type-checker-works
  - https://mojolang.org/nightly/docs/manual/lifecycle/explicit-destroy/
  - https://llvm.org/devmtg/2024-10/slides/techtalk/Ovadia-LinearTypes-in-Vale-and-Mojo.pdf
  - https://quuxplusone.github.io/blog/2025/11/18/kona-trip-report
  - https://github.com/apple/swift-evolution/blob/main/proposals/0429-partial-consumption.md
created: 2026-11-28
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Structural Rules and the Substructural Family|Structural Rules and the Substructural Family]]
    - [[#Linearity Looks Forward, Uniqueness Looks Back|Linearity Looks Forward, Uniqueness Looks Back]]
    - [[#Affine in Practice - Moves, Drops and Borrows|Affine in Practice - Moves, Drops and Borrows]]
    - [[#Where the Annotation Lives|Where the Annotation Lives]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Checking a Linear Program|Checking a Linear Program]]
    - [[#Rust - Move Checking and Drop Flags|Rust - Move Checking and Drop Flags]]
    - [[#Swift - Noncopyable Types and Ownership Modifiers|Swift - Noncopyable Types and Ownership Modifiers]]
    - [[#Linear Haskell - Linearity on the Arrow|Linear Haskell - Linearity on the Arrow]]
    - [[#OxCaml - Uniqueness and Affinity as Modes|OxCaml - Uniqueness and Affinity as Modes]]
    - [[#Uniqueness for In-Place Update - Clean and Futhark|Uniqueness for In-Place Update - Clean and Futhark]]
    - [[#True Linearity - Must-Consume Types|True Linearity - Must-Consume Types]]
    - [[#Seven Systems Side by Side|Seven Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ordinary type systems let you copy a variable or ignore it as often as you like. Linear, affine and uniqueness types take one or both of those freedoms away, so the compiler can prove that a value has exactly one owner, or will be used exactly once. That single fact is what lets a compiler free memory without a garbage collector, update "immutable" data in place, and stop a file from being used after it is closed.*

- **Three restrictions, one family.** Logic has two structural rules a type system normally allows: *contraction* (use a variable twice) and *weakening* (never use it). Drop both and you get **linear** types (exactly once); drop only contraction and you get **affine** types (at most once); drop only weakening and you get **relevant** types (at least once) ([Harvard CS152 notes](https://groups.seas.harvard.edu/courses/cs152/2022sp/lectures/lec17-substructural.pdf)). Rust's ownership is affine: a value moves at most once and may be dropped silently.
- **Linearity and uniqueness are duals.** Linearity "provide[s] a restriction on what can be done with a value 'in the future'", while uniqueness "provide[s] a guarantee about what has been done with a value 'in the past'" ([Marshall, Vollmer, Orchard, ESOP 2022](https://kar.kent.ac.uk/id/document/3283119)). A linear function promises not to duplicate its argument; a unique value promises nobody else holds it. Only uniqueness, by itself, licenses destructive update.
- **The compiler payoffs are concrete.** In-place update of pure arrays (Clean, Futhark), static deallocation and drop insertion (Rust's drop elaboration), fewer retain/release pairs (Swift's `borrowing` and `consuming`), and stack or in-place allocation behind an immutable interface (OxCaml's ICFP 2024 modes).
- **Every mainstream design is a compromise.** Clean puts uniqueness on types; Linear Haskell puts linearity on the function arrow, so "neither the intermediate language nor the run-time system are affected" ([Bernardy et al., POPL 2018](https://arxiv.org/pdf/1710.09756)); OxCaml puts both on *modes*, a second axis next to types that is fully inferred; Rust and Swift build affinity into ordinary value semantics.
- **As of November 2026:** Rust's accepted 2026 project goal adds `Move`, `Forget` and `Destruct` traits so types can opt out of being moved or leaked, the first step toward truly linear "must-run" destructors ([Rust project goals](https://goals.rust-lang.org/2026/move-trait.html)); Swift's `Iterable` (SE-0516) was accepted in 2026 to let iteration work over noncopyable containers ([SE-0516](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md)); GHC's `LinearTypes` is still marked "Experimental" ([GHC user guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html)); OxCaml documents `unique`/`aliased` and `once`/`many` but notes that overwriting "hasn't been implemented yet" ([OxCaml docs](https://oxcaml.org/documentation/uniqueness/intro/)).

## ***The Problem***
---
*A compiler that wants to free, reuse or mutate a value needs to know nobody else can see it. In most languages that fact is invisible in the source, so the compiler must either guess conservatively, check at run time, or trust the programmer.*

Consider a pure functional array update. Semantically `A with [i] = v` builds a new array, and Wadler put the cost bluntly: "the update operation can be prohibitively expensive, as it may need to copy the entire array" ([Wadler, A Taste of Linear Logic](https://homepage.cs.uiowa.edu/~jgmorrs/eecs762f19/papers/wadler-linear.pdf)). If the old `A` is never looked at again, though, the copy is wasted: "the update operation may safely be performed in place" (same source).

The same question shows up all over a compiler and runtime:

| Question the compiler asks | What goes wrong without an answer | Run-time workaround |
|---|---|---|
| Can I overwrite this "immutable" value? | Copy every update, O(n) per element | Reference count = 1 check ([[Reference Counting and Reuse]]) |
| When can I free this object? | Leak, or use-after-free | [[Garbage Collection]] |
| Is this file still open when I write to it? | Use-after-close, double close | Run-time state flag, exceptions |
| Do I need to retain this argument? | Redundant retain/release pairs | ARC optimizer guesses |
| Did someone forget to join this thread or commit this transaction? | Silent bug | Lints, `#[must_use]`, code review |

Run-time uniqueness (an RC check) answers the first question one object at a time and costs a branch and a count. [[Escape Analysis]] answers "can this live on the stack" by inference, and gives up at the first opaque call. A *type system* can answer all five statically, at the price of making the programmer (or the inference engine) prove it.

## ***Foundations***
---
*Four ideas carry the topic: the three structural rules and what dropping each one means, the forward-looking versus backward-looking duality of linearity and uniqueness, the practical mix of moves, drops and borrows that real languages use, and where a language chooses to write the restriction down.*

### Structural Rules and the Substructural Family

*An ordinary typing context is a bag you can reorder, duplicate from and throw away from. Each of those permissions is a rule, and removing rules gives the substructural systems.*

Written as typing rules over a context $\Gamma$ ([Harvard CS152, lecture 17](https://groups.seas.harvard.edu/courses/cs152/2022sp/lectures/lec17-substructural.pdf)):

$$
\frac{\Gamma, x{:}\tau, x{:}\tau, \Delta \vdash e : \tau'}{\Gamma, x{:}\tau, \Delta \vdash e : \tau'}\;\textsc{Contraction}
\qquad
\frac{\Gamma, \Delta \vdash e : \tau}{\Gamma, x{:}\tau', \Delta \vdash e : \tau}\;\textsc{Weakening}
$$

**In plain English:** contraction says "if you could type the program with two copies of `x`, one copy is enough", which is what lets you use `x` twice. Weakening says "an extra unused variable in scope does no harm", which is what lets you ignore `x`. The third rule, *exchange*, lets you reorder the context.

| System | Exchange | Contraction | Weakening | Each variable is used | Real-world instance |
|---|:---:|:---:|:---:|---|---|
| Unrestricted | ✓ | ✓ | ✓ | any number of times | ML, Java, Haskell by default |
| **Linear** | ✓ | ✗ | ✗ | exactly once | Linear Haskell `%1 ->`, Austral, Mojo `not Deinitable` |
| **Affine** | ✓ | ✗ | ✓ | at most once | Rust moves, Swift `~Copyable`, OxCaml `once` |
| Relevant | ✓ | ✓ | ✗ | at least once | rare; `#[must_use]` is a lint-level cousin |
| Ordered | ✗ | ✗ | ✗ | exactly once, in order | stack disciplines, some session calculi |

Table after the CS152 notes; the instance column is this note's mapping, sourced in [[#How It Works|How It Works]].

The checker's real work is **context splitting**. When typing an application $e_1\,e_2$, the context $\Gamma$ is split as $\Gamma_1 \circ \Gamma_2$, where unrestricted variables go to both halves and each linear variable goes to *exactly one* (same source):

$$
\frac{\Gamma_1 \vdash e_1 : q\,(\tau \to \tau') \qquad \Gamma_2 \vdash e_2 : \tau \qquad \Gamma = \Gamma_1 \circ \Gamma_2}{\Gamma \vdash e_1\,e_2 : \tau'}
$$

**In plain English:** a linear resource can be handed to the function or to its argument, never both. A variable rule that requires the *rest* of the context to be unrestricted is what forbids throwing a linear variable away.

Linear logic keeps a way back to normal values: the "of course" modality $!A$ marks a value that may be copied and discarded. Girard introduced it in *Linear Logic* ([Theoretical Computer Science 50(1), 1987](https://apice.unibo.it/xwiki/bin/view/Publication/LinearlogicTcs50)). Wadler's tutorial summary is the best one-line intuition: "If traditional logic is about truth, then linear logic is about food" ([A Taste of Linear Logic](https://homepage.cs.uiowa.edu/~jgmorrs/eecs762f19/papers/wadler-linear.pdf)). You can eat a sandwich only once.

### Linearity Looks Forward, Uniqueness Looks Back

*Linearity is a promise about how a function will use its argument. Uniqueness is a fact about how many references to a value exist right now. They feel similar, they are often confused, and they allow opposite coercions.*

Marshall, Vollmer and Orchard's ESOP 2022 paper settled the relationship ([Linearity and Uniqueness: An Entente Cordiale](https://kar.kent.ac.uk/id/document/3283119)):

- "Linear types provide a restriction on what can be done with a value 'in the future'." A linear function $\tau \multimap \sigma$ will not copy or discard its argument, but it says nothing about whether the caller kept another pointer.
- Uniqueness types "provide a guarantee about what has been done with a value 'in the past'." A unique value has no other references *now*, so overwriting it is unobservable.
- The coercions run in opposite directions. In linear logic "it is not possible to produce an unrestricted value from a linear one", but an unrestricted value can be used linearly (*dereliction*). For uniqueness, "if we have a unique value, there is no harm in dropping this guarantee and producing an unrestricted value", but you can never get uniqueness back.
- Their summary: "Linearity and uniqueness behave dually with respect to composition, but identically with respect to structural rules."

| | Linearity | Uniqueness |
|---|---|---|
| Talks about | the future (how it will be used) | the past (how many aliases exist) |
| Safe weakening | unrestricted → linear | unique → shared |
| Forbidden | linear → unrestricted | shared → unique |
| Lets you | enforce protocols (close the file exactly once) | mutate or free in place |
| Free variable in a closure | closure becomes linear | closure must be used at most once (it may consume) |

The practical consequence, as KC Sivaramakrishnan put it for OxCaml: uniqueness fits a safe `free` because its signature alone says there are no other aliases, while a linear `free` only promises at-most-once use, so its safety rests on reasoning about the whole API ([Linearity and uniqueness, June 2025](https://kcsrk.info/ocaml/modes/oxcaml/2025/06/04/linearity_and_uniqueness/), paraphrased). When *every* value is linear the two coincide: "in a setting where all values must be linear, we can also guarantee that every value is unique, and vice versa!" (same post).

### Affine in Practice - Moves, Drops and Borrows

*No industrial language is purely linear. They are affine (moves at most once, automatic drop at scope end), and they add borrowing to suspend the restriction temporarily, because passing ownership back and forth for every read is unbearable.*

The three ingredients:

1. **Move.** Passing or assigning a non-copyable value transfers ownership. The old name becomes unusable. This is contraction removed.
2. **Drop.** If the owner goes out of scope without moving the value, the compiler inserts a destructor call. This is weakening *kept*, but made safe by running cleanup. It is why Rust and Swift are affine rather than linear.
3. **Borrow.** A temporary, non-owning reference that cannot outlive the owner. Austral's author describes it as what "allows us to suspend linearity in a safe way" ([How Austral's Linear Type Checker Works](https://borretti.me/article/how-australs-linear-type-checker-works)). Checking borrows is its own topic: see [[Flow-Sensitive Borrow Checking]] and [[Region-Based Memory Management]].

Moves and drops are about *ownership*; borrows are about *lifetimes*. This note covers the first; the borrow checker notes cover the second.

### Where the Annotation Lives

*The same restriction can be attached to a type, a function arrow, a mode, or a usage count. The choice decides how much existing code breaks and how much the compiler learns.*

| Placement | Example | Strength | Cost |
|---|---|---|---|
| On the type or kind | Clean `*File`, Rust structs without `Copy`, Swift `~Copyable` | Every value of the type is tracked; the compiler can rely on it everywhere | Generic code must say whether it accepts non-copyable types (Swift's `~Copyable` constraints) |
| On the function arrow | Linear Haskell `a %1 -> b` | Existing datatypes reused; "linearity on the function arrow rather than linearity in the kinds" ([Bernardy et al.](https://arxiv.org/pdf/1710.09756)) | A linear function "cannot assume that it is given the unique pointer" (same source), so no in-place update from the arrow alone |
| On a mode (a second axis) | OxCaml `t @ unique`, `@ once` | Backward compatible, fully inferable ([Lorenzen et al., ICFP 2024](https://www.research.ed.ac.uk/en/publications/oxidizing-ocaml-with-modal-memory-management/)) | A new dimension in every signature and error message |
| On a usage quantity | Idris 2 QTT (0, 1, many), Granule graded modalities | Unifies linearity with erasure: quantity 0 means "compile-time only" ([Brady, ECOOP 2021](https://arxiv.org/abs/2104.00480v1)) | Research languages; the semiring machinery is unfamiliar |

## ***How We Got Here***
---
*A proof theory paper in 1987 became a way to update arrays in 1990, a production language feature in Clean in the early 1990s, the core of Rust's memory safety in 2015, and since 2018 a retrofit target for Haskell, Swift and OCaml.*

```mermaid
timeline
    title Linear and uniqueness types
    1987 : Girard, Linear Logic (TCS 50)
    1990 : Wadler, Linear types can change the world!
    1994 : Clean uniqueness typing for safe destructive update
    2015 : Rust 1.0 ships affine ownership
         : RFC 1066 makes mem forget safe, destructors not guaranteed
    2018 : Linear Haskell (POPL)
    2021 : GHC 9.0 LinearTypes
         : Idris 2 on Quantitative Type Theory (ECOOP)
    2022 : Linearity and Uniqueness, An Entente Cordiale (ESOP)
    2023 : Swift 5.9 noncopyable types, consume, borrowing and consuming
    2024 : OxCaml modes for affinity, uniqueness, locality (ICFP)
         : Swift 6 noncopyable generics
    2026 : Rust goal for Move, Forget, Destruct traits
         : Swift Iterable accepted
```

- **Logic (1987).** Girard's *Linear Logic* treated hypotheses as resources consumed by use, with $!$ to recover reusable ones ([TCS 50(1):1-102](https://apice.unibo.it/xwiki/bin/view/Publication/LinearlogicTcs50)).
- **Programming (1990).** Wadler's *Linear Types can Change the World!* ([IFIP WG 2.2/2.3 Working Conference, 1990](https://researchr.org/publication/Wadler90-0)) argued that a value with a linear type has a single pointer, so updating it in place is unobservable, which lets a pure language talk to arrays and the outside world.
- **Clean (early 1990s).** The Nijmegen group took the *uniqueness* route instead: a type annotation guaranteeing that "no external access on the original object will take place in the future" ([Smetsers, Barendsen, van Eekelen, Plasmeijer](https://ftp.cs.ru.nl/CSI/SoftwEng.FunctLang/papers/1994/smes94-guaranteeing.pdf)). Clean used it for I/O and arrays where Haskell later used monads.
- **Rust (2015).** Rust made affine ownership the default for every non-`Copy` type and paired it with borrowing. Then the "leakpocalypse": `thread::scoped` relied on a guard's destructor always running, which was false. RFC 1066 made `mem::forget` safe and stated that "It has never been a guarantee of Rust that destructors for a type will run" ([RFC 1066](https://rust-lang.github.io/rfcs/1066-safe-mem-forget.html)). Rust has been affine, not linear, ever since.
- **Linear Haskell (2018, GHC 9.0.1 in 2021).** Put multiplicities on arrows so libraries could add linear APIs without splitting the type universe ([Bernardy et al., POPL 2018](https://arxiv.org/pdf/1710.09756); [GHC guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html)).
- **Swift (2023 to 2026).** Noncopyable structs and enums were accepted in May 2023 with the spelling `~Copyable` ([SE-0390 acceptance](https://forums.swift.org/t/accepted-se-0390-noncopyable-structs-and-enums/65157)), alongside `consume` and `borrowing`/`consuming` parameters, implemented in Swift 5.9 ([SE-0377](https://github.com/apple/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)). Noncopyable generics (SE-0427) were accepted on 30 July 2024 ([acceptance](https://forums.swift.org/t/accepted-se-0427-noncopyable-generics/73560)), and Swift 6 (17 September 2024) let `Optional` and `Result` "wrap non-copyable types" ([Announcing Swift 6](https://swift.org/blog/announcing-swift-6/)).
- **OxCaml (2023 to 2026).** Jane Street's 2023 "Oxidizing OCaml" series proposed uniqueness and linearity modes ([Slater, June 2023](https://blog.janestreet.com/oxidizing-ocaml-ownership/)); the ICFP 2024 paper formalized affinity, uniqueness and locality as inferable modes ([Lorenzen, White, Dolan, Eisenberg, Lindley](https://www.research.ed.ac.uk/en/publications/oxidizing-ocaml-with-modal-memory-management/)).

## ***How It Works***
---
*Seven worked pieces: the core checking algorithm, then what Rust, Swift, Linear Haskell and OxCaml actually do, then uniqueness for in-place update and true linearity for must-consume types, and a comparison table.*

### Checking a Linear Program

*A linearity checker is a dataflow analysis over "is this variable still available?" with three extra rules: branches must agree, loops cannot consume outer variables, and nothing linear may be live at a return.*

Austral's checker is a good small reference, because its author reports it at about "600 lines of OCaml", much of it error reporting ([Borretti](https://borretti.me/article/how-australs-linear-type-checker-works)). Its rules:

- **Use once.** "A linear type is a type whose values must be used once", and once means once on every run, not once in the text.
- **Branches agree.** A linear variable defined outside an `if` or `case` must be consumed in every branch or in none.
- **Loops.** Linear variables defined outside a loop cannot be consumed inside it (the body might run twice, or zero times).
- **Returns.** Every linear variable in scope must be consumed before `return`.
- **Free fields.** Reading only unrestricted fields of a linear record does not consume it.

The branch rule in action (Austral, from the same post), where `Lin` is linear:

```
let x: Lin := make();
if foo then
    consume(x);
else
    skip;          -- rejected: x is consumed on one path only
end if;
```

A compiler implements these with the same machinery as definite assignment: a forward analysis over the CFG with states *available*, *consumed*, *maybe consumed*. A join of *available* and *consumed* is an error for a linear type; for an affine type it is fine, and it is exactly where Rust needs a drop flag. See [[Dataflow Analysis]] for the lattice.

### Rust - Move Checking and Drop Flags

*Rust checks moves with an initialization dataflow analysis on MIR, then "elaborates" drops: where a value may or may not have been moved, it adds a run-time boolean, the drop flag.*

The front half is the error everyone has seen. Compiled here with rustc 1.97.0:

```rust
struct File(i32);
fn close(_f: File) {}
fn main() {
    let f = File(3);
    close(f);
    close(f);
}
```

```text
error[E0382]: use of moved value: `f`
4 |     let f = File(3);
  |         - move occurs because `f` has type `File`, which does not implement the `Copy` trait
5 |     close(f);
  |           - value moved here
6 |     close(f);
  |           ^ value used here after move
```

`Copy` is Rust's opt-in to contraction; without it, a type is affine.

The back half is less known. MIR construction emits a `Drop` terminator at every scope exit, but "a `Drop` doesn't guarantee a destructor runs, because the value may already have been moved out." Drop elaboration uses the `MaybeInitializedPlaces` and `MaybeUninitializedPlaces` analyses to classify each drop as *static* (always initialized), *dead* (never), *conditional* (wholly initialized or not, one flag) or *open* (partly moved, split per field) ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/mir/drop-elaboration.html)).

A conditional move, compiled here with `rustc -C opt-level=0 --emit=mir` (storage markers and debug lines trimmed):

```rust
pub fn maybe_move(c: bool, sink: &mut Vec<Noisy>) {
    let x = Noisy(1);          // Noisy implements Drop
    if c { sink.push(x); }     // moved on one path only
    log();
}                              // drop x? depends on c
```

```text
bb0: { _7 = const false;  _7 = const true;        // drop flag for x: set on init
       _3 = Noisy(const 1_u32);
       switchInt(copy _1) -> [0: bb2, otherwise: bb1]; }
bb1: { _7 = const false;                          // cleared on move
       _5 = move _3;
       _4 = Vec::<Noisy>::push(copy _2, move _5) -> [return: bb9, unwind: bb8]; }
bb2: { _6 = log() -> [return: bb3, unwind: bb8]; }
bb3: { switchInt(copy _7) -> [0: bb4, otherwise: bb6]; }   // test flag at scope end
bb6: { drop(_3) -> [return: bb4, unwind continue]; }
bb8 (cleanup): { switchInt(copy _7) -> [0: bb5, otherwise: bb7]; }  // same test on unwind
```

**In plain English:** `_7` is a hidden boolean that remembers whether `x` still owns its value. The type system proved `x` is used at most once; the drop flag handles the "maybe zero times" that affinity permits. With `-O`, and no code between the `if` and the scope end, rustc instead puts the drop directly into the `else` path and the flag disappears (checked here), because each path's state is then known.

### Swift - Noncopyable Types and Ownership Modifiers

*Swift added affinity to a language built on copyable values and reference counting, so most of the design is about making "no implicit copies" opt-in without breaking generics.*

The pieces, each its own evolution proposal:

| Feature | Meaning | Source |
|---|---|---|
| `struct FD: ~Copyable` | The type suppresses the implicit `Copyable` conformance; values move instead of copy | [SE-0390](https://forums.swift.org/t/accepted-se-0390-noncopyable-structs-and-enums/65157) |
| `deinit` on a struct | Runs when the last owner ends without consuming it ("Noncopyable *enums* cannot have a `deinit`") | SE-0390 |
| `discard self` | Inside a consuming method, end the value without running `deinit` | SE-0390 |
| `consume x` | End a binding's lifetime explicitly; `_ = consume x` to drop | [SE-0366](https://forums.swift.org/t/accepted-se-0366-consume-operator-to-end-the-lifetime-of-a-variable-binding/62758), SE-0390 |
| `borrowing` / `consuming` parameters | Who is responsible for the release; explicit modifiers turn off implicit copies, so "Potential copies need to be marked with the new `copy x` operator" | [SE-0377](https://github.com/apple/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md) |
| `<T: ~Copyable>` | Generics and protocols that accept noncopyable types | [SE-0427](https://forums.swift.org/t/accepted-se-0427-noncopyable-generics/73560) |

An illustrative file descriptor (not compiled here: no Swift toolchain in this environment):

```swift
struct FileDescriptor: ~Copyable {
    private let fd: Int32
    init(fd: Int32) { self.fd = fd }

    borrowing func write(_ bytes: [UInt8]) { /* uses fd, keeps ownership */ }

    consuming func close() throws {
        // real close(fd) here; errors reach the caller
        discard self                 // skip deinit: we already closed
    }

    deinit { /* best-effort close(fd) if nobody called close() */ }
}

let f = FileDescriptor(fd: 3)
f.write([0x41])
try f.close()      // consumes f
// f.write([0x42]) // error: 'f' used after consume
```

The compiler payoff is in ARC. SE-0377 describes `borrowing` as "The caller guarantees that its argument object will stay alive for the duration of the call", so the callee need not retain, while `consuming` makes "the callee ... responsible for either releasing the parameter or passing ownership of it along" ([SE-0377](https://github.com/apple/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)). Choosing the convention removes retain/release pairs the optimizer could not prove away, especially across "non-final class methods and protocol requirements" (same source). Swift 6 also notes that the same ownership-aware `switch` can speed up copyable payloads, especially copy-on-write containers like `Array` and `Dictionary` ([Announcing Swift 6](https://swift.org/blog/announcing-swift-6/), paraphrased).

### Linear Haskell - Linearity on the Arrow

*Linear Haskell does not add linear types; it adds a linear function arrow. "If (f u) is consumed exactly once, then the argument u is consumed exactly once."*

That definition is the paper's ([Bernardy et al., §2.1](https://arxiv.org/pdf/1710.09756)). In GHC syntax `a %1 -> b` is the linear arrow, `a %m -> b` is multiplicity-polymorphic, and `a -> b` is shorthand for `a %Many -> b` ([GHC user guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html)):

```haskell
{-# LANGUAGE LinearTypes #-}

swap :: (a, b) %1 -> (b, a)
swap (x, y) = (y, x)          -- ok: x and y each used once

dup :: a %1 -> (a, a)
dup x = (x, x)                -- rejected: x used twice

-- one definition, both uses
map :: (a %m -> b) -> [a] %m -> [b]
```

Two design consequences matter for compiler writers:

- **No new IR.** "Neither the intermediate language ... nor the run-time system are affected" ([Bernardy et al., §4](https://arxiv.org/pdf/1710.09756)). The change is confined to type inference and checking of GHC's Core. That made the feature cheap to land, and it also means the optimizer does not *use* linearity to rewrite code.
- **No uniqueness from the arrow.** Because ordinary values can be passed to a linear function, "a linear function cannot assume that it is given the unique pointer" (same source). Safe in-place arrays are built by API design instead: an allocator hands a fresh array only to a linear continuation, so no unrestricted alias ever exists. The 2026 *Pure Borrow* work adds Rust-style borrowing on top as a Linear Haskell library, keeping purity, laziness and leak freedom ([Matsushita and Ishii, arXiv 2604.15290](https://arxiv.org/abs/2604.15290)).

### OxCaml - Uniqueness and Affinity as Modes

*OxCaml tracks how a value may be used on a separate axis from what it is. A `string @ unique` and a `string @ aliased` have the same type; only the mode differs, and modes are inferred.*

From the current OxCaml documentation ([Uniqueness intro](https://oxcaml.org/documentation/uniqueness/intro/)):

- **Uniqueness axis.** "The `unique` mode designates values that have only a single reference pointing to them"; `aliased` is the default. (The 2023 blog called it `shared` ([Jane Street](https://blog.janestreet.com/oxidizing-ocaml-ownership/)).)
- **Affinity axis.** "the *affinity* of a value is `once` or `many`": a `once` closure can be called at most once.
- **Deep.** "If a value is at mode `unique` then all of its children are also `unique`."
- **Submoding.** "You can use a `unique` value like an `aliased` value, and a `many` value like a `once` value", never the reverse.
- **Mode crossing.** A type with no functions crosses affinity, and a type with no overwritable memory crosses uniqueness, so an `int` is always usable as `unique` and `many`.

The two axes are coupled through closures. Uniqueness alone is not enough, as Sivaramakrishnan's example shows ([kcsrk.info](https://kcsrk.info/ocaml/modes/oxcaml/2025/06/04/linearity_and_uniqueness/)):

```ocaml
let wat () =
  let t = alloc 42 in      (* t : unique *)
  let f () = free t in     (* f captures the unique t *)
  f ();
  f ()                     (* double free, unless f is once *)
```

The rule that fixes it: "When a `unique` value is consumed in a closure, this closure can be invoked at most once" ([OxCaml docs](https://oxcaml.org/documentation/uniqueness/intro/)), so `f` gets mode `once` and the second call is rejected:

```ocaml
val free : t @ unique -> unit
let delay_free : t @ unique -> (unit -> unit) @ once =
  fun t -> fun () -> free t
```

This is the [[#Linearity Looks Forward, Uniqueness Looks Back|duality]] made operational: uniqueness of the captured value forces affinity of the closure. The intended payoff is "in-place updates behind an immutable interface" and strong updates that change a value's type in place, such as an in-place `map` ([Jane Street, 2023](https://blog.janestreet.com/oxidizing-ocaml-ownership/)). The same mode machinery drives stack allocation through `local` (see [[Region-Based Memory Management]]) and typed effect handlers (see [[Effect Types]]).

### Uniqueness for In-Place Update - Clean and Futhark

*Clean and Futhark use uniqueness for the one thing it does best: turning a semantically copying update into an in-place write, checked at compile time.*

**Clean.** A `*` attribute marks a unique argument, and the language report says that then "it is guaranteed that at run-time the corresponding actual object is local" ([Clean 2.2 report, ch. 9](https://ftp.cs.ru.nl/Clean/html_report/CleanRep.2.2_11.htm)). I/O threads a unique file through each call:

```clean
fwritec :: Char *File -> *File

WriteABC :: *File -> *File
WriteABC file = fwritec 'c' (fwritec 'b' (fwritec 'a' file))
```

`(file, fwritec 'a' file)` is rejected, because the file would have two references when written. Attribute variables keep polymorphic functions precise (`id :: u:a -> u:a` returns a unique result for a unique argument), and "uniqueness propagates outwards": a structure holding a unique element must itself be unique (same report).

**Futhark.** Futhark's GPU-targeting language uses uniqueness so that `A with [i] = v` costs O(1), not O(n) ([Futhark blog, June 2022](https://futhark-lang.org/blog/2022-06-13-uniqueness-types.html)):

```futhark
let B = A with [i] = v    -- consumes A
let x = A[i]              -- rejected: A used after consumption

let B = A with [i] = A[i] + 1   -- fine: the read happens before the write
```

The blog stresses that "aliases *never* affect the semantics of the program, *only* whether it will type check"; uniqueness is a cost-model guarantee, not a meaning change. It is the static twin of what Koka and Lean do at run time with an RC = 1 test ([[Reference Counting and Reuse]]): Clean and Futhark prove the count would be 1, Perceus checks it.

### True Linearity - Must-Consume Types

*Affine types stop double use. Only linear types stop non-use: forgetting to join a thread, commit a transaction or answer a promise. Industrial languages are now adding that half back.*

Rust cannot express it today because `mem::forget` is safe ([RFC 1066](https://rust-lang.github.io/rfcs/1066-safe-mem-forget.html)). Two languages already can:

**Mojo.** A struct can opt out of automatic destruction with `not Deinitable`, and such values "must be consumed by a named deinitializer or transferred out of scope", otherwise "the compiler reports an error" ([Mojo docs, nightly](https://mojolang.org/nightly/docs/manual/lifecycle/explicit-destroy/)):

Illustrative, following the manual's pattern (not compiled here):

```mojo
struct Txn(not Deinitable else "call commit() or rollback()"):
    fn commit(deinit self): ...
    fn rollback(deinit self): ...

fn work(var t: Txn):
    # ... 
    t^.commit()        # ^ transfers ownership into the consuming method
```

Mojo's implementation is a change to one MLIR pass. `CheckLifetimes` normally inserts destructor calls where lifetimes end; for explicitly destroyed types it inserts none and errors instead, since "A struct with @explicit_destroy is never automatically deleted" ([Ovadia, LLVM Dev Meeting 2024](https://llvm.org/devmtg/2024-10/slides/techtalk/Ovadia-LinearTypes-in-Vale-and-Mojo.pdf); `@explicit_destroy` is the 2024 spelling). The talk frames linear types as "A more flexible, super-powered RAII": a destructor that can take arguments, return values or fail.

**Austral** is linear throughout, with types split into a `Linear` and a `Free` universe ([Borretti](https://borretti.me/article/how-australs-linear-type-checker-works)).

**Rust (planned).** The 2026 goal's `Forget` trait would let a type opt out of `mem::forget`, so its destructor is guaranteed to run, which is what safe scoped async tasks need ([Rust goals, 2026](https://goals.rust-lang.org/2026/move-trait.html), paraphrased).

### Seven Systems Side by Side

*The same idea, placed at different points: who carries the annotation, whether the system guarantees aliasing facts or usage facts, and what the compiler does with it.*

| | Clean | Rust | Swift | Linear Haskell | OxCaml | Futhark | Mojo |
|---|---|---|---|---|---|---|---|
| Kind of guarantee | uniqueness | affine ownership + borrows | affine (opt-in) | linearity | uniqueness + affinity | uniqueness | affine, opt-in linear |
| Written on | types (`*T`) | types (no `Copy`) | types (`~Copyable`) | arrows (`%1 ->`) | modes (`@ unique`, `@ once`) | types (`*[]t`) | types, conventions (`^`, `deinit self`) |
| Inferred? | — | no (a type is affine unless it is `Copy`) | no | multiplicities of `let` bindings | fully | — | no |
| Main compiler use | in-place update, I/O | drop insertion, no GC | fewer ARC ops, no implicit copies | protocol safety, library-level in-place | stack and in-place allocation | O(1) array update on GPU | lifetimes in MLIR, must-consume |
| Must-use enforced? | no | no (`mem::forget` is safe) | no | yes, for `%1` arguments | no (`once` is at most once) | no | yes, for `not Deinitable` |

Sources as in the subsections above; a dash means this note found no source to fill the cell.

```mermaid
flowchart LR
    A[Typing context] -->|drop contraction| B[Affine: at most once]
    B -->|drop weakening too| C[Linear: exactly once]
    A -->|drop weakening| D[Relevant: at least once]
    B --> E[Rust moves, Swift ~Copyable, OxCaml once]
    C --> F[Linear Haskell %1, Austral, Mojo not Deinitable]
    A -.->|track aliases instead of uses| U[Uniqueness: no other reference now]
    U --> G[Clean *, Futhark *, OxCaml unique]
```

## ***Where It Is Now***
---
*As of November 2026, affine ownership is mainstream (Rust, Swift, Mojo), true linearity is arriving as an opt-in (Mojo now, Rust planned), uniqueness for in-place update is shipping in research-born languages (Futhark, Clean) and being built into OxCaml, and Haskell's linear types are still experimental.*

| Language | State (November 2026) | Source |
|---|---|---|
| **Rust** | Accepted 2026-2027 project goal "Immobile types and guaranteed destructors": `Move` (stable address), `Forget` (must run destructor), `Destruct` (implicit drop) traits; deliverables include a compiler implementation, an RFC, and testing in the Linux kernel; positioned as a way to eventually deprecate `Pin` | [Rust goals](https://goals.rust-lang.org/2026/move-trait.html) |
| **Swift** | Noncopyable types (5.9), generics (6.0, Sept 2024); SE-0516 `Iterable` accepted after a June 2026 second review, because `Sequence` "predates the introduction of `~Copyable` and `~Escapable`" and is "fundamentally based around copyable elements" | [SE-0516](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md), [review](https://forums.swift.org/t/second-review-se-0516-iterable/87106) |
| **OxCaml** | `unique`/`aliased` and `once`/`many` documented; overwriting "hasn't been implemented yet"; a current limitation "makes it unsound to use uniqueness with pattern-matching", worked around with a `use` idiom | [OxCaml docs](https://oxcaml.org/documentation/uniqueness/intro/) |
| **GHC** | `LinearTypes` since 9.0.1, still "Experimental": "expect bugs, warts, and bad error messages"; "Multiplicity polymorphism is incomplete and experimental" (9.15 development guide, March 2026) | [GHC guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html) |
| **Linear Haskell research** | *Pure Borrow* (April 2026, v4 June 2026): Rust-style borrowing as a library, with parallel mutation inside pure code | [arXiv 2604.15290](https://arxiv.org/abs/2604.15290) |
| **Futhark** | 21 July 2026: the alias and consumption checker became its own phase after type checking, receiving "a fully well-typed program" instead of partial type information | [Futhark blog](https://futhark-lang.org/blog/2026-07-21-rewriting-the-type-checker.html) |
| **Mojo** | Explicitly destroyed types (`not Deinitable`, named `deinit self` methods, raising deinitializers) documented in the nightly manual | [Mojo docs](https://mojolang.org/nightly/docs/manual/lifecycle/explicit-destroy/) |
| **C++** | Move semantics remain non-destructive (a moved-from object still gets its destructor). P2786 trivial relocation, the closest step toward destructive moves, "was successfully removed in Kona" (November 2025) from C++26 | [Kona trip report](https://quuxplusone.github.io/blog/2025/11/18/kona-trip-report) |

Two currents are visible. First, **linearity is coming back as an opt-in on top of affinity**: Mojo ships it and Rust plans it, both motivated by async and resource protocols rather than memory. Second, **uniqueness is moving into the optimizer's hands**: OxCaml's modes and Futhark's separate consumption phase treat aliasing facts as something the compiler infers and exploits, the static counterpart of Perceus-style reuse.

## ***Trade-offs & Open Problems***
---
*Substructural types buy guarantees by restricting the most basic thing a program does, using a variable. The recurring pains are higher-order code, generics, leaks versus linearity, failure paths, and error messages.*

- **Higher-order functions are the sore spot.** Futhark: uniqueness types "do not interact well with higher-order functions", so programmers choose between `apply` and a consuming `capply`, and "a function cannot consume a free variable, since it may be applied many times" ([Futhark, 2022](https://futhark-lang.org/blog/2022-06-13-uniqueness-types.html)). OxCaml answers with `once` closures; Linear Haskell with multiplicity polymorphism, which is still "incomplete and experimental" ([GHC](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html)).
- **Generics must opt in.** In Swift every generic parameter is implicitly `Copyable`; supporting noncopyables means writing `~Copyable` and stating conditional `Copyable` conformances explicitly ([SE-0427 acceptance](https://forums.swift.org/t/accepted-se-0427-noncopyable-generics/73560)). Whole library protocols (`Sequence`) had to be redesigned ([SE-0516](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md)). Rust's `Move`/`Forget` traits will face the same question for every existing generic API ([Rust goals](https://goals.rust-lang.org/2026/move-trait.html)).
- **Affine versus linear is a real trade.** Affine types allow leaks: in Rust, `Rc` cycles leak in safe code, which is why `mem::forget` was declared safe ([RFC 1066](https://rust-lang.github.io/rfcs/1066-safe-mem-forget.html)). Linear types forbid them, but every failure path (panic, exception, early return) must still destroy each linear value. Mojo lets named deinitializers `raise` and treats the value as consumed either way ([Mojo docs](https://mojolang.org/nightly/docs/manual/lifecycle/explicit-destroy/)); Ovadia lists `exit()` and memory leaks as remaining holes ([LLVM Dev Meeting 2024](https://llvm.org/devmtg/2024-10/slides/techtalk/Ovadia-LinearTypes-in-Vale-and-Mojo.pdf)).
- **Linearity without uniqueness does not license mutation.** A linear arrow cannot assume a unique pointer ([Bernardy et al.](https://arxiv.org/pdf/1710.09756)), so Linear Haskell's in-place arrays rely on API discipline; OxCaml needed both axes for a safe `free` ([kcsrk.info](https://kcsrk.info/ocaml/modes/oxcaml/2025/06/04/linearity_and_uniqueness/)).
- **Partial moves and [[Pattern Matching Compilation|pattern matching]].** Moving one field out of a struct makes the parent partly initialized, which forces open drops in Rust ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/mir/drop-elaboration.html)) and needed a separate Swift proposal for partial consumption ([SE-0429](https://github.com/apple/swift-evolution/blob/main/proposals/0429-partial-consumption.md)). OxCaml currently restricts pattern matching on unique values for soundness ([OxCaml docs](https://oxcaml.org/documentation/uniqueness/intro/)).
- **Implementation complexity creeps.** Futhark's developers say they underestimated how tricky uniqueness types were, and checking them interleaved with inference became hard to debug until it was split into its own pass ([Futhark, July 2026](https://futhark-lang.org/blog/2026-07-21-rewriting-the-type-checker.html), paraphrased); the 2022 post even wishes the feature could be removed but finds it "necessary to support the kinds of programs that we want to write".
- **Open question: can optimizers use it?** Linear Haskell left Core and the runtime untouched; OxCaml's overwriting is not yet implemented; only Clean, Futhark and Rust's drop elaboration turn the static facts directly into code today. Making uniqueness a first-class optimizer input, like [[Pointer and Alias Analysis]] results, is mostly unexplored outside these languages.

## ***Resources***
---
*Start with Wadler's tutorial for intuition, the CS152 notes for the rules, the Entente Cordiale paper for the linearity/uniqueness distinction, then the language documents for whichever system you use.*

- [A Taste of Linear Logic](https://homepage.cs.uiowa.edu/~jgmorrs/eecs762f19/papers/wadler-linear.pdf): Wadler, MFCS 1993. Linear logic for programmers; the array-update motivation.
- [Linear Types can Change the World!](https://researchr.org/publication/Wadler90-0): Wadler, IFIP Working Conference on Programming Concepts and Methods, 1990 (citation page).
- [Linear Logic](https://apice.unibo.it/xwiki/bin/view/Publication/LinearlogicTcs50): Girard, *Theoretical Computer Science* 50(1):1-102, 1987 (citation page).
- [Substructural type systems, CS152 lecture 17](https://groups.seas.harvard.edu/courses/cs152/2022sp/lectures/lec17-substructural.pdf): Harvard, 2022. Structural rules, the family table, context splitting.
- [Linearity and Uniqueness: An Entente Cordiale](https://kar.kent.ac.uk/id/document/3283119): Marshall, Vollmer, Orchard, ESOP 2022 ([Springer](https://link.springer.com/chapter/10.1007/978-3-030-99336-8_13)). The future/past duality, implemented in Granule.
- [Guaranteeing Safe Destructive Updates through a Type System with Uniqueness Information for Graphs](https://ftp.cs.ru.nl/CSI/SoftwEng.FunctLang/papers/1994/smes94-guaranteeing.pdf): Smetsers, Barendsen, van Eekelen, Plasmeijer. Clean's uniqueness typing.
- [Clean 2.2 Language Report, Uniqueness Typing](https://ftp.cs.ru.nl/Clean/html_report/CleanRep.2.2_11.htm): the user-facing rules and examples.
- [Linear Haskell: practical linearity in a higher-order polymorphic language](https://arxiv.org/pdf/1710.09756): Bernardy, Boespflug, Newton, Peyton Jones, Spiwack, POPL 2018.
- [GHC User's Guide: Linear types](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html): syntax, status and limitations.
- [Pure Borrow: Linear Haskell Meets Rust-Style Borrowing](https://arxiv.org/abs/2604.15290): Matsushita and Ishii, 2026.
- [Idris 2: Quantitative Type Theory in Practice](https://arxiv.org/abs/2104.00480v1): Brady, ECOOP 2021.
- [RFC 1066: Safe mem::forget](https://rust-lang.github.io/rfcs/1066-safe-mem-forget.html): why Rust is affine, not linear.
- [rustc dev guide: Drop elaboration](https://rustc-dev-guide.rust-lang.org/mir/drop-elaboration.html): drop flags and drop kinds.
- [Rust project goal: Immobile types and guaranteed destructors](https://goals.rust-lang.org/2026/move-trait.html): 2026-2027.
- Swift Evolution: [SE-0390 acceptance](https://forums.swift.org/t/accepted-se-0390-noncopyable-structs-and-enums/65157), [SE-0366 acceptance](https://forums.swift.org/t/accepted-se-0366-consume-operator-to-end-the-lifetime-of-a-variable-binding/62758), [SE-0377](https://github.com/apple/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md), [SE-0427 acceptance](https://forums.swift.org/t/accepted-se-0427-noncopyable-generics/73560), [SE-0516](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md); [Announcing Swift 6](https://swift.org/blog/announcing-swift-6/).
- [Oxidizing OCaml with Modal Memory Management](https://www.research.ed.ac.uk/en/publications/oxidizing-ocaml-with-modal-memory-management/): Lorenzen, White, Dolan, Eisenberg, Lindley, ICFP 2024.
- [Oxidizing OCaml: Rust-Style Ownership](https://blog.janestreet.com/oxidizing-ocaml-ownership/): Slater, Jane Street, June 2023. The design motivation and in-place update examples.
- [OxCaml: Uniqueness intro](https://oxcaml.org/documentation/uniqueness/intro/): current modes and limitations.
- [Linearity and uniqueness](https://kcsrk.info/ocaml/modes/oxcaml/2025/06/04/linearity_and_uniqueness/): Sivaramakrishnan, June 2025. The double-free-through-a-closure example.
- [Uniqueness Types and In-Place Updates](https://futhark-lang.org/blog/2022-06-13-uniqueness-types.html): Futhark blog, June 2022; [Rewriting the type checker](https://futhark-lang.org/blog/2026-07-21-rewriting-the-type-checker.html), July 2026.
- [How Austral's Linear Type Checker Works](https://borretti.me/article/how-australs-linear-type-checker-works): Borretti. A complete, small linearity checker.
- [Explicitly destroyed types](https://mojolang.org/nightly/docs/manual/lifecycle/explicit-destroy/): Mojo manual; [Linear Types in Vale and Mojo](https://llvm.org/devmtg/2024-10/slides/techtalk/Ovadia-LinearTypes-in-Vale-and-Mojo.pdf): Ovadia, LLVM Dev Meeting 2024.

## ***Related Notes***
---
*Where this topic connects in the vault.*

- [[Reference Counting and Reuse]] — Run-time uniqueness (RC = 1) and Perceus's linear resource calculus; this note is the static side.
- [[Flow-Sensitive Borrow Checking]] — The borrow half of Rust's discipline; this note covers the ownership half it takes as given.
- [[Region-Based Memory Management]] — Lifetimes and OxCaml's `local` mode, the third axis next to uniqueness and affinity.
- [[Capture Checking and Capabilities]] — Tracking what a closure captures; Pony's `iso` and Capybara sit between capabilities and uniqueness.
- [[Effect Types]] — OxCaml reuses affinity modes for one-shot continuations and typed handlers.
- [[Type Systems and Inference]] — The unrestricted baseline these systems restrict.
- [[Dependent and Refinement Types]] — Idris 2's QTT combines dependent types with usage quantities.
- [[Escape Analysis]] — Inferring what ownership types state: whether a value outlives its scope.
- [[Garbage Collection]] — What affine ownership lets Rust and Swift avoid, and what Clean, Haskell and OCaml keep as the fallback.
- [[Dataflow Analysis]] — Move checking and drop elaboration are initialization analyses on the CFG.
- [[Value Types and Flattening]] — Swift noncopyable types pair with inline storage such as `InlineArray`.
- [[Sanitizers]] — Run-time detection of the use-after-free and double free these types rule out statically.
- [[Pointer and Alias Analysis]] — The optimizer's inferred aliasing facts; uniqueness is a declared one.
- [[Typestate and Session Types]] — Protocols in types built on linear resources: the Rust typestate pattern, session-typed channels, and why affine types cannot check protocol completion.
- [[View Types and Place-Based Lifetimes]] — Rust's next step for partial borrows, compared with Hylo and Swift's value semantics.
- [[Tail Recursion Modulo Cons]] — Destination-passing style, which needs unique holes to write into; Minamide's affine holes and Destination Calculus.
- [[Amortized Resource Analysis]] — Potential as an affine resource in types: why a variable carrying credits can't be used twice without a share rule.
- [[Interaction Nets and Optimal Reduction]] — Affine typing keeps HVM programs in the fragment its single duplicator reduces soundly, and gives Bend 2's runtime unique ownership.
