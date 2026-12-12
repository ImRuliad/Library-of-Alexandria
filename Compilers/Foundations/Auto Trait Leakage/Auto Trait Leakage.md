---
tags:
  - compilers
  - foundations
  - type-systems
  - opaque-types
  - auto-traits
  - rust
  - swift
  - ocaml
  - trait-solving
  - semver
status: complete
sources:
  - https://rust-lang.github.io/rfcs/1522-conservative-impl-trait.html
  - https://rust-lang.github.io/rfcs/3425-return-position-impl-trait-in-traits.html
  - https://rust-lang.github.io/rfcs/3654-return-type-notation.html
  - https://rust-lang.github.io/impl-trait-initiative/explainer/auto_trait.html
  - https://lang-team.rust-lang.org/design_notes/auto_traits.html
  - https://internals.rust-lang.org/t/minirfc-rpit-auto-trait-inference-instead-of-current-leakage/10370
  - https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/trait_goals.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_trait_selection/src/traits/select/candidate_assembly.rs
  - https://github.com/rust-lang/rust/blob/main/tests/ui/impl-trait/auto-trait-leakage/avoid-query-cycle-via-item-bound.rs
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_traits/coroutine_witnesses.rs.html
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs
  - https://github.com/rust-lang/rust/blob/main/RELEASES.md
  - https://github.com/rust-lang/rust/issues/147927
  - https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex
  - https://forums.swift.org/t/understanding-why-public-non-frozen-enums-aren-t-implicitly-sendable-even-though-no-one-else-can-add-cases/80905
  - https://forums.swift.org/t/pitch-sendable-conformance-for-suppressing-sendable-inference/83288
  - https://forums.swift.org/t/accepted-se-0518-sendable-for-explicitly-marking-non-sendable-types/85397
  - https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf
  - https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA
  - https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/future_not_send.rs
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Auto Trait Is|What an Auto Trait Is]]
    - [[#Three Ways to Hide a Type|Three Ways to Hide a Type]]
    - [[#The Leakage Rule|The Leakage Rule]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Leakage in Action|Leakage in Action]]
    - [[#Where It Does Not Leak|Where It Does Not Leak]]
    - [[#The Semver Hazard, Reproduced|The Semver Hazard, Reproduced]]
    - [[#Async Bodies - Send Depends on What Lives Across an Await|Async Bodies - Send Depends on What Lives Across an Await]]
    - [[#Inside rustc - Peeking at the Hidden Type|Inside rustc - Peeking at the Hidden Type]]
    - [[#Query Cycles and the Item-Bound Escape|Query Cycles and the Item-Bound Escape]]
    - [[#The Defining-Scope Ambiguity|The Defining-Scope Ambiguity]]
    - [[#Return Type Notation - the Caller Asks Instead|Return Type Notation - the Caller Asks Instead]]
    - [[#How Swift and OxCaml Do It Instead|How Swift and OxCaml Do It Instead]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Rust's opaque return types hide everything about the hidden type except the traits you wrote, plus `Send`, `Sync` and the other auto traits, which the compiler reads from the hidden type itself. That convenience is why async Rust works without `+ Send` everywhere, and it is also a silent compatibility promise and a source of compiler query cycles.*

- **What leaks.** A caller of `fn f() -> impl Iterator<Item = u32>` may only call `Iterator` methods, but it may also ask "is this `Send`?", and the compiler answers by looking at the real type behind `impl Iterator`. The same goes for `Sync`, `Unpin`, `UnwindSafe` and `RefUnwindSafe` ([RFC 1522](https://rust-lang.github.io/rfcs/1522-conservative-impl-trait.html), [lang design note](https://lang-team.rust-lang.org/design_notes/auto_traits.html)).
- **Why Rust chose it.** Auto traits exist "to cut across abstraction barriers without the type's author having to explicitly opt in", and structs with private fields already behave this way, so RFC 1522 (2016) extended the same rule to `impl Trait` rather than make every async signature say `+ Send`.
- **The cost.** Changing a function body can remove `Send` from its return type without touching its signature, breaking downstream code. RFC 1522 calls this "a silent breaking change". Tools can't easily catch it: rustdoc doesn't record it ([#147927](https://github.com/rust-lang/rust/issues/147927)).
- **Where it does not leak.** `dyn Trait` (auto traits must be listed), the defining scope of a type alias `impl Trait` (the question is ambiguous there), and a trait's `-> impl Trait` method called through a generic parameter (no impl is known). Return type notation (`T: Trait<method(..): Send>`, unstable) lets the caller ask for it explicitly.
- **Compiler side.** Proving `Opaque: Send` means fetching the hidden type, which means type-checking and borrow-checking the function that defines it. Two functions that each check the other's `Send` form a query cycle (error E0391). rustc avoids the cycle when the opaque type's own bounds already say `Send`.
- **Other languages chose explicit.** Swift's `some P` exposes only `P`'s requirements (bodies aren't even visible across modules), and Swift infers `Sendable` only for non-public types. OxCaml writes thread-safety on abstract types as kinds in signatures (`type t : value mod portable`, ICFP 2026).
- **As of December 12, 2026:** behaviour unchanged on rustc `main` (1.102.0); return type notation and type alias `impl Trait` remain unstable, waiting on the next-generation trait solver that becomes the stable default in 1.102.

---

## ***The Problem***

---

*An opaque type promises to hide its implementation. Thread safety is a fact about the implementation that callers need. Something has to give.*

Async Rust makes the tension concrete. A multi-threaded executor's `spawn` needs `F: Future + Send + 'static`, because the task may move between worker threads (see [[Green Threads and Virtual Threads]] and [[Work-Stealing Schedulers]]). Every `async fn` returns an anonymous future type, written as `impl Future<Output = T>`. If opaque types hid auto traits like they hide everything else, every async function anyone wanted to spawn would have to be written `fn fetch() -> impl Future<Output = u32> + Send`, and every library would have to guess which of its futures callers will need to spawn.

So the language has three bad choices:

| Choice | Caller ergonomics | Library freedom to change the body | Compiler complexity |
|---|---|---|---|
| Hide auto traits; require `+ Send` in signatures | poor: `+ Send` on everything | full | simple, local |
| Leak auto traits from the hidden type (Rust) | good: just works | silently reduced | non-local: needs the callee's body |
| Infer auto traits from the signature only | medium | full | simple, but loses precision |

Rust picked the second row for `impl Trait`. The rest of this note is what that choice costs, where the language deliberately turns it off, and what other languages chose.

---

## ***Foundations***

---

*Three ideas: what an auto trait is, the three ways a type can be hidden from a caller, and the precise rule for when the compiler peeks.*

### What an Auto Trait Is

*An auto trait is implemented structurally: a type has it exactly when all its fields have it, unless someone opts out. That makes it a property of the representation, which is precisely what opaque types are meant to hide.*

"Auto traits permit automatically implementing a trait for types which contain fields implementing the trait" ([lang design note](https://lang-team.rust-lang.org/design_notes/auto_traits.html)). Stable Rust has five: `Send`, `Sync`, `Unpin`, `UnwindSafe` and `RefUnwindSafe`. `Freeze` is a sixth, internal one that the compiler uses to decide what can live in read-only memory. Older documents call them OIBITs ("opt-in built-in traits"). Users can't define new ones on stable (`auto_traits` is still feature-gated, tracking issue #13231, per [`unstable.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs)).

Proving one is a structural recursion handled by the [[Trait Solving|trait solver]]: `Vec<Rc<u8>>: Send` needs `Rc<u8>: Send`, which has an explicit negative impl, so it fails. For recursive types the recursion loops, and the solver accepts the loop as a proof (coinduction). The design note already flags the consequence for libraries: adding a private field can remove an auto trait from a public struct. RFC 1522 leaned on that precedent: "a change to the private implementation might change whether a OIBIT is implemented or not" is already true for structs.

### Three Ways to Hide a Type

*Rust has three ways to say "some type that implements Trait", and each treats auto traits differently. Knowing which one you are holding tells you whether `Send` leaks.*

| Form | What it hides | Auto traits | Why |
|---|---|---|---|
| `Box<dyn Trait>` (existential, runtime) | the type, even from the compiler | **listed only**: write `dyn Trait + Send` | there is no single hidden type to inspect; many types share one `dyn` |
| `-> impl Trait` (opaque, compile time) | the type, from callers only | **leaked** from the one hidden type | the compiler knows the hidden type and peeks for auto traits |
| `<T as Trait>::method` returning `impl Trait`, with `T` generic | the type and which impl | **not leaked** | no impl is chosen, so there is no hidden type to peek at |

[[Opaque Result Types and Type Erasure]] covers the first two in depth; [[Naming Opaque Types]] covers the named version (`type Foo = impl Trait`), which keeps the leakage.

### The Leakage Rule

*Outside the item that defines an opaque type, an auto-trait goal on it is answered by proving the goal for the hidden type, unless the opaque's own bounds already answer it. Inside, it is ambiguous.*

Write $\mathsf{op}$ for an opaque type, $\mathsf{hid}(\mathsf{op})$ for its hidden type, $\mathsf{bounds}(\mathsf{op})$ for the traits written after `impl`, and $A$ for an auto trait. Ignoring regions, rustc's rule (old and new solver agree on the shape) is:

$$
\frac{A \in \mathsf{bounds}(\mathsf{op})}{\vdash \mathsf{op} : A}\ \textsc{(Bound)}
\qquad
\frac{\mathsf{op} \notin \mathsf{defining}(\text{current item}) \quad A \notin \mathsf{bounds}(\mathsf{op}) \quad \vdash \mathsf{hid}(\mathsf{op}) : A}{\vdash \mathsf{op} : A}\ \textsc{(Leak)}
$$

and if $\mathsf{op}$ may be defined by the current item, the goal is ambiguous. In plain English: if the signature already promises `Send`, use that; otherwise, if we are outside the function that decides what the hidden type is, go ask the hidden type; if we are inside it, we can't know yet. The impl-trait initiative's explainer puts the middle case as "The compiler 'peeks' at the hidden type to check that this is true" ([explainer](https://rust-lang.github.io/impl-trait-initiative/explainer/auto_trait.html)).

Only auto traits get the Leak rule. Every other trait, `Clone` or `Debug` say, is known only if it is in $\mathsf{bounds}(\mathsf{op})$: "The type would not be known to implement any other trait, with the exception of OIBITS (aka 'auto traits')" ([RFC 1522](https://rust-lang.github.io/rfcs/1522-conservative-impl-trait.html)).

---

## ***How We Got Here***

---

*The rule was decided in 2016 to make `impl Trait` as convenient as a newtype, shipped in 2018, became load-bearing with async in 2019, and has since been fenced off in the places where it can't work: trait methods, defining scopes and cycles.*

```mermaid
timeline
    title Auto trait leakage in Rust
    2016 : RFC 1522 conservative impl Trait (start date Jan 31) : OIBITs leak through abstract return types
    2018 : Rust 1.26 stabilizes impl Trait (May 10)
    2019 : Rust 1.39 async fn (Nov 7) : CAD97 miniRFC proposes inferring auto traits from the signature (Jun) : not adopted
    2023 : Rust 1.74 MIR-based drop tracking for async (Nov 16) : Rust 1.75 async fn and impl Trait in traits (Dec 28), RFC 3425 says no leak for generic callers
    2024 : RFC 3654 return type notation
    2026 : Next solver default on nightly (Aug 21) : main switches to next solver, ships in 1.102
```

- **2016: the decision.** RFC 1522 framed the alternatives as "full return type inference" versus a "fully abstract type that behaves like a autogenerated newtype wrapper", and chose a middle path. Its argument for leaking: trait objects already make users write `Send`/`Sync` explicitly and "not extending this problem to abstract return types is desirable"; the situation "already somewhat exists on structs with private fields". It admitted the cost in the same breath: "it has to be considered a silent breaking change to change a function with an abstract return type in a way that removes OIBIT impls", judged manageable "since the number of used OIBITs is relatively small". It also flagged the compiler cost: "type checking may need to proceed in a particular order" ([RFC 1522](https://rust-lang.github.io/rfcs/1522-conservative-impl-trait.html)).
- **2018 to 2019: shipped, then load-bearing.** `impl Trait` stabilized in Rust 1.26.0 (May 10, 2018) and `async fn` in 1.39.0 (November 7, 2019) ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)). Async made leakage essential: every `async fn` returns an opaque future and almost every multi-threaded runtime needs `Send`. In June 2019 CAD97 proposed instead inferring auto traits "based solely on the function declaration" (as if the function returned a struct holding each argument). ExpHP replied that generic wrappers like `fn foo<T: Clone>(x: T) -> impl Clone` were "the major motivation for auto-trait leakage", and CAD97 concluded that "internally, auto trait 'leakage' is good"; the real want is control "where it crosses a semver boundary" ([internals thread](https://internals.rust-lang.org/t/minirfc-rpit-auto-trait-inference-instead-of-current-leakage/10370)).
- **2023: traits draw a line.** Rust 1.75 stabilized `async fn` and `-> impl Trait` in traits. RFC 3425 settled that a generic caller can't see auto traits, because the compiler "doesn't really know what impl is being used, so no auto trait leakage can occur", while a caller with a concrete type gets the usual leakage ([RFC 3425](https://rust-lang.github.io/rfcs/3425-return-position-impl-trait-in-traits.html)). That gap is what return type notation fills ([[Async Functions Through Trait Objects]]). In 1.74, rustc started computing which values an async body holds across an `.await` from MIR, which directly changes what `Send` leaks ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md), PR #107421).
- **2024 to 2026: the solver rewrite.** Named opaque types (TAIT) made the defining-scope ambiguity common, and the next-generation trait solver rewrote opaque handling, including the item-bound shortcut and the rule against leaking hidden types through inference variables shown below ([[Naming Opaque Types]], [[Trait Solving]]).

---

## ***How It Works***

---

*Live demonstrations with rustc 1.97.0 (stable, July 2026; nightly features via `RUSTC_BOOTSTRAP=1`), then the solver code on rustc `main` at commit `8f1368f` (December 12, 2026), then the two designs that refuse to leak.*

### Leakage in Action

*Two functions with identical signatures can differ in `Send`, and the error message points into the hidden body.*

```rust
use std::rc::Rc;
fn evens() -> impl Iterator<Item = u32> { (0..10u32).filter(|n| n % 2 == 0) }
fn shared() -> impl Iterator<Item = u32> { let r = Rc::new(2u32); (0..10u32).map(move |n| n * *r) }
fn is_send<T: Send>(_: &T) {}
fn main() {
    let a = evens(); is_send(&a);      // ok: Send leaks from Filter<Range<u32>, closure>
    let b = shared(); is_send(&b);     // error: an Rc lives inside
}
```

```text
error[E0277]: `Rc<u32>` cannot be sent between threads safely
3 | fn shared() -> impl Iterator<Item = u32> { let r = Rc::new(2u32); ...
  |                ------------------------- within this `impl Iterator<Item = u32>`
  = help: within `impl Iterator<Item = u32>`, the trait `Send` is not implemented for `Rc<u32>`
note: required because it's used within this closure
note: required because it appears within the type `Map<std::ops::Range<u32>, {closure@leak.rs:3:82: 3:90}>`
note: required because it appears within the type `impl Iterator<Item = u32>`
```

The signature of `shared` says nothing about `Rc`, yet the caller's error message walks through `Map`, the closure and the captured `Rc`. That trace is the leak made visible. `Unpin` leaks the same way: in the same compiler, `std::iter::empty::<u8>()` returned through `impl Iterator` is `Unpin`, while an `async fn` future is not (`` `{async fn body of dropped()}` cannot be unpinned ``).

### Where It Does Not Leak

*`dyn Trait` and generic trait-method calls hide auto traits for real; the error names the abstract type instead of walking into it.*

```rust
trait Source { fn items(&self) -> impl Iterator<Item = u32>; }
struct Local;
impl Source for Local { fn items(&self) -> impl Iterator<Item = u32> { 0..3u32 } }
fn is_send<T: Send>(_: &T) {}
fn concrete(s: &Local) { is_send(&s.items()); }          // impl known: leaks, compiles
fn generic<S: Source>(s: &S) { is_send(&s.items()); }    // impl unknown: error
```

```text
error[E0277]: `impl Iterator<Item = u32>` cannot be sent between threads safely
6 | fn generic<S: Source>(s: &S) { is_send(&s.items()); }
  = help: the trait `Send` is not implemented for `impl Iterator<Item = u32>`
```

Note the difference from the previous error: no "within" trace, because there is no hidden type to walk into. `S::items`'s return type is a projection that stays rigid until monomorphization ([[Monomorphization]]). Likewise `Box<dyn Iterator<Item = u32>>` fails with "the trait `Send` is not implemented for `dyn Iterator<Item = u32>`" even though the boxed `Range<u32>` is `Send`: a trait object implements exactly the auto traits it lists.

| Return type a caller sees | `Send` known? |
|---|---|
| `impl Iterator` from a free function | yes, from the hidden type |
| `impl Iterator` from `<Local as Source>::items` | yes, impl is known |
| `impl Iterator` from `<S as Source>::items`, `S` generic | no; needs `+ Send` in the trait or return type notation |
| `Box<dyn Iterator>` | no; needs `dyn Iterator + Send` |
| `impl Iterator + Send` anywhere | yes, from the bound, without peeking |

### The Semver Hazard, Reproduced

*A patch release that only changes a function body breaks a downstream crate. Nothing in the public signature changed.*

Two versions of an upstream crate, built separately, and one downstream crate that spawns the future:

```rust
// upstream v1
pub async fn fetch(id: u32) -> u32 {
    let doubled = id * 2;
    ready().await;
    doubled
}
// upstream v2: identical signature
pub async fn fetch(id: u32) -> u32 {
    let cache = Rc::new(id * 2);   // new: a cache handle held across .await
    ready().await;
    *cache
}
// downstream
fn spawn<F: Future + Send + 'static>(_f: F) {}   // stand-in for tokio::spawn
pub fn run() { spawn(upstream::fetch(21)); }
```

```text
=== app against v1
(compiles)
=== app against v2
error[E0277]: `Rc<u32>` cannot be sent between threads safely
3 | pub fn run() { spawn(upstream::fetch(21)); }
  |                ----- ^^^^^^^^^^^^^^^^^^^ `Rc<u32>` cannot be sent between threads safely
  = note: within this `impl Future<Output = u32>`
note: required because it's used within this `async` fn body
```

The downstream crate depends on a fact that was never written down, so semver tooling that compares signatures sees no change. The defences today are all manual:

- **Promise it:** write `-> impl Future<Output = u32> + Send` (for `async fn`, desugar by hand), so removing `Send` becomes a compile error in the upstream crate, and callers stop peeking (the Bound rule).
- **Lint it:** Clippy's `future_not_send` warns in the library itself when a returned future isn't `Send`.
- **Test it:** RFC 1522's own suggestion is to assert auto traits "either to the API or to the crate's test suite", e.g. a test that calls `is_send(&fetch(0))`.
- **Tooling:** cargo-semver-checks wants to warn when an RPIT or async future stops being `Send`/`Sync`, but rustdoc-json doesn't record leaked auto traits; issue [#147927](https://github.com/rust-lang/rust/issues/147927) asks for it and expects it to be hard "because it requires running the typechecker". I couldn't confirm the issue's current state; the copy I could read showed it open.

### Async Bodies - Send Depends on What Lives Across an Await

*For an async function, the hidden type is a compiler-generated state machine, and its auto traits are decided by which local variables are still alive at each `.await`, a fact computed from MIR.*

```rust
pub async fn held() -> u32 { let c = Rc::new(2u32); ready().await; *c }
pub async fn dropped() -> u32 { let v = { let c = Rc::new(2u32); *c }; ready().await; v }
```

`dropped()` is `Send`; `held()` is not:

```text
error: future cannot be sent between threads safely
  |  is_send(&held());
  |          ^^^^^^^ future returned by `held` is not `Send`
note: future is not `Send` as this value is used across an await
3 | pub async fn held() -> u32 { let c = Rc::new(2u32); ready().await; *c }
  |                                  - has type `Rc<u32>` which is not `Send`
  |                                       await occurs here, with `c` maybe used later
```

The state machine (see [[Async Await and Stackless Coroutines]]) stores only the values live across a suspension point, so its auto traits are computed from that set. rustc's `coroutine_hidden_types` returns "the set of types that should be taken into account when checking trait bounds on a coroutine's internal state", built from the `mir_coroutine_witnesses` query ([source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_traits/coroutine_witnesses.rs.html)). Before Rust 1.74 the set came from a coarser analysis on the HIR; PR #107421 switched async blocks to MIR-based drop tracking, so values moved or dropped before an `.await` stop counting. The consequence for leakage: a caller's `Send` check now depends on the *MIR* of the callee, one step deeper than type-checking.

### Inside rustc - Peeking at the Hidden Type

*The solver handles an auto-trait goal on an opaque type in three steps: use the written bound if there is one, refuse inside the defining scope, otherwise fetch the hidden type with `type_of` and prove the goal there, without letting inference leak through.*

The old solver (`candidate_assembly.rs` on `main`), for a goal like `Opaque: Send`:

```rust
} else if self.infcx.can_define_opaque_ty(def_id) {
    // We do not emit auto trait candidates for opaque types in their defining scope, as
    // we need to know the hidden type first, which we can't reliably know within the defining
    // scope.
    candidates.ambiguous = true;
} else {
    candidates.vec.push(AutoImplCandidate)
}
```

The first branch (not shown) skips the auto candidate when a "projection candidate", i.e. a written bound like `impl Sized + Send`, already mentions the trait. The new solver (`rustc_next_trait_solver/src/solve/trait_goals.rs`, `consider_auto_trait_candidate_for_opaque_ty`) does the same and adds a guard:

```rust
for item_bound in cx.item_self_bounds(def_id.into()).skip_binder() {
    if item_bound.as_trait_clause().is_some_and(|b| b.def_id() == goal.predicate.def_id()) {
        return Err(NoSolution.into());   // let the item-bound candidate answer instead
    }
}
// ... prove the goal for `type_of(opaque)` ...
// Proving an auto trait for the hidden type must not constrain inference
// variables, as that would leak the hidden type itself.
if candidate.result.value.var_values_is_identity == IsIdentity::No {
    return self.forced_ambiguity(MaybeInfo::AMBIGUOUS);
}
```

That last guard is the subtle part. Auto-trait leakage is supposed to reveal one bit ("is it `Send`?"). If proving `hidden: Send` could unify an inference variable in the caller with part of the hidden type, the caller would learn the hidden type itself. The new solver turns that case into ambiguity, and it does the same if proving the goal would register new uses of opaque types during type-checking ([source](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/trait_goals.rs)).

```mermaid
flowchart TD
    G["goal: Opaque: AutoTrait"] --> B{"AutoTrait in the opaque's<br/>written bounds?"}
    B -- yes --> IB["prove via item bound<br/>(no peeking, no query)"]
    B -- no --> D{"can the current item<br/>define this opaque?"}
    D -- yes --> AMB["ambiguous"]
    D -- no --> T["type_of(opaque):<br/>typeck + borrowck of the defining fn"]
    T --> H["prove hidden_ty: AutoTrait<br/>(coroutines: MIR witness types)"]
    H --> I{"constrains caller's<br/>inference variables?"}
    I -- yes --> AMB
    I -- no --> OK["answer"]
```

### Query Cycles and the Item-Bound Escape

*Because peeking needs the defining function to be fully checked first, two functions that peek at each other deadlock the compiler's query system. Writing `+ Send` in one signature breaks the cycle.*

```rust
fn is_send<T: Send>(_: T) {}
pub fn a() -> impl Sized { is_send(b()); 1u8 }
pub fn b() -> impl Sized { is_send(a()); 2u8 }
```

Both solvers in rustc 1.97 reject this. The old solver's chain, condensed:

```text
error[E0391]: cycle detected when computing type of opaque `a::{opaque#0}`
note: ...which requires borrow-checking `a`...
note: ...which requires type-checking `a`...
note: ...which requires computing type of opaque `b::{opaque#0}`...
note: ...which requires borrow-checking `b`...
note: ...which requires type-checking `b`...
  = note: ...which requires evaluating trait selection obligation `a::{opaque#0}: core::marker::Send`...
  = note: ...which again requires computing type of opaque `a::{opaque#0}`, completing the cycle
```

Read it bottom-up: type-checking `a` needs `b(): Send`, which needs `b`'s hidden type, which is only final after `b` is borrow-checked (the borrow checker is "the source of truth when it comes to hidden types", per the [dev guide](https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html)), and type-checking `b` needs `a(): Send`. Each query waits on the other ([[Incremental Computation]] covers rustc's query system). This is the "non-local type checking" RFC 1522 warned about.

Changing one signature to `pub fn b() -> impl Sized + Send` makes both solvers accept the crate: `a`'s check of `b(): Send` now uses the Bound rule and never asks for `b`'s body. rustc's test `avoid-query-cycle-via-item-bound.rs` pins this behaviour, including the indirect case where `Send` comes from a supertrait (`trait Indir: Send {}` with `-> impl Indir`) ([test](https://github.com/rust-lang/rust/blob/main/tests/ui/impl-trait/auto-trait-leakage/avoid-query-cycle-via-item-bound.rs)). So writing `+ Send` is both a semver promise and a compile-graph simplification.

### The Defining-Scope Ambiguity

*Inside the item that decides the hidden type, there is nothing to peek at yet, so `Send` questions are ambiguous rather than true or false.*

For return-position `impl Trait`, the only defining item is the function itself, and code rarely asks whether its own return value is `Send`. Named opaque types (`type Fut = impl Future`, TAIT) make it common: any item listed in `#[define_opaque(Fut)]` may decide `Fut`, and inside it `Fut: Send` fails with E0283 "type annotations needed" (old solver) or E0282 (next solver), while the same check in a non-defining item compiles. [[Naming Opaque Types]] has the full demo. The [TAIT defining-scope design notes](https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA) list exactly this, cycle errors "when a function in the defining scope doesn't constrain the hidden type but inspects its auto traits", as a reason to make defining scopes explicit.

### Return Type Notation - the Caller Asks Instead

*Return type notation lets generic code state the auto-trait requirement itself, turning the hidden fact into a checked bound at the call site.*

```rust
#![feature(return_type_notation)]
trait Source { fn items(&self) -> impl Iterator<Item = u32>; }
fn generic<S: Source<items(..): Send>>(s: &S) { is_send(&s.items()); }   // compiles
struct Shared(Rc<u32>);
impl Source for Shared { fn items(&self) -> impl Iterator<Item = u32> { /* captures the Rc */ } }
pub fn use_it(s: &Shared) { generic(s); }   // error[E0277]: `Rc<u32>` cannot be sent between threads safely
```

Inside `generic`, the bound is an ordinary where-clause, so there's no leak and no peeking. At the call with `Shared`, the impl is known, so the compiler checks the bound against `Shared::items`'s hidden type, by leakage. RTN thus moves the question to the one place where the impl is concrete. RFC 3654 proposes it mainly for async methods, where work-stealing executors need `Send` futures ([RFC 3654](https://rust-lang.github.io/rfcs/3654-return-type-notation.html)); [[Async Functions Through Trait Objects]] covers how it extends to `dyn`.

### How Swift and OxCaml Do It Instead

*Swift exposes only what an opaque type's signature states, partly because callers can't see bodies across modules. OxCaml puts thread-safety facts into the kinds of abstract types. Both make the promise explicit.*

**Swift.** A call to a function returning `some P` produces an opaque archetype, and "only the operations provided by the `Equatable` protocol are available to us" in the book's example; the opaque signature is computed "without looking at the function body", which matters because "we omit function bodies in textual interfaces" ([Swift generics book, opaque result types](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)). A caller that needs `Sendable` therefore needs `some P & Sendable` in the signature; there is no body to peek at across a resilient module boundary ([[Swift Witness Tables and Resilience]]). Swift applies the same thinking to `Sendable` on nominal types. Under SE-0302, "Public non-frozen structs and enums do not get an implicit conformance" because "the implicit conformance to `Sendable` would become part of the contract with clients of the API" (quoted in a [July 2025 forum thread](https://forums.swift.org/t/understanding-why-public-non-frozen-enums-aren-t-implicitly-sendable-even-though-no-one-else-can-add-cases/80905), where Slava Pestov adds that "the automatic inference for non-public types was a bad idea also"). SE-0518 (accepted March 17, 2026) adds `~Sendable` to suppress even the non-public inference ([pitch](https://forums.swift.org/t/pitch-sendable-conformance-for-suppressing-sendable-inference/83288), [acceptance](https://forums.swift.org/t/accepted-se-0518-sendable-for-explicitly-marking-non-sendable-types/85397)). In Rust terms, Swift chose the first row of the table in The Problem.

**OxCaml.** Jane Street's OCaml dialect tracks data-race freedom with modes rather than traits. An abstract type in a signature can carry a kind that states its thread-safety, e.g. `type 'a t : value mod portable contended with 'a` ("crosses" the portability and contention axes whenever `'a` does). The ICFP 2026 paper *Mode Crossing* calls Rust's `Send` and `Sync` "the closest conceptual analogues to modal kinds", and requires that "Kinding must remain sound across module abstraction boundaries, where concrete representations are hidden": at signature inclusion, the implementation's kind must be a subkind of the declared one ([Peters et al., ICFP 2026](https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf)). That is the explicit-promise design, checked at the module boundary, and it includes the `with 'a` form that RFC 1522's critics wanted: the property depends on the type arguments, stated in the signature ([[ML Module Systems and Abstract Types]]).

| Language | Opaque/abstract result | Thread-safety visible to caller | Who decides |
|---|---|---|---|
| Rust | `impl Trait` | leaked from the hidden type | the body |
| Rust | `dyn Trait`, generic RPITIT | only if written (`+ Send`, RTN) | the signature or the caller |
| Swift | `some P` | only if written (`& Sendable`) | the signature |
| OxCaml | `type t` in a signature | only if written (`: value mod portable`) | the signature, checked at inclusion |
| C++ | `auto` return | everything, there is no abstraction | the body |

---

## ***Where It Is Now***

---

*As of December 12, 2026, leakage works as it did in 2018; the change is in the machinery around it. The next-generation solver that handles it ships to stable in 1.102, and the caller-side fix (RTN) is still unstable.*

- **Compiler (checked against rustc `main` on December 12, 2026).** `main` is version 1.102.0 and `NextSolverConfig::default()` returns `Globally` ([config.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs)); per [[Trait Solving]], stable gets the new solver in 1.102 (due February 4, 2027). The new solver's leakage code includes the item-bound shortcut, the no-inference-leak guard and coroutine stalling during type-checking shown above ([trait_goals.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/trait_goals.rs)).
- **Features still unstable on `main`:** `return_type_notation` (#109417), `type_alias_impl_trait` (#63063) and user-defined `auto_traits` (#13231) ([unstable.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs)). The demos here ran on rustc 1.97.0; the query-cycle demo and its item-bound fix were checked with both solvers.
- **Language design.** The lang team's design note records that by October 2023 it "no longer feels that stabilizing any form of auto traits is entirely out of the question" ([design note](https://lang-team.rust-lang.org/design_notes/auto_traits.html)). Any new auto trait would leak through every `impl Trait` in the ecosystem, which is part of why that is a large decision. I found no 2026 proposal to change the leakage rule itself.
- **Tooling.** rustdoc (HTML and JSON) doesn't show which auto traits an `impl Trait` or async future has; [#147927](https://github.com/rust-lang/rust/issues/147927) asks for it in JSON so cargo-semver-checks can flag a lost `Send`. Inside the library, Clippy's `future_not_send` lint "requires Future implementations returned from functions and methods to implement the `Send` marker trait", so authors can catch a lost `Send` before publishing ([lint source](https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/future_not_send.rs)).
- **Swift.** SE-0518 `~Sendable` was accepted in March 2026; opaque types still expose only their stated requirements.
- **OxCaml.** Mode crossing with kinds on abstract types is published (ICFP 2026) and implemented in OxCaml.

---

## ***Trade-offs & Open Problems***

---

*Leakage trades library-author control and compile-time locality for caller convenience. The open problems are about getting the control back without losing the convenience.*

- **Silent semver breakage.** The cost RFC 1522 accepted. It is worse than for structs, because a struct's fields are at least in the source a reviewer sees, while an async function's `Send`-ness depends on which locals are live across `.await`, after MIR-level analysis. Nothing in a diff of the signature shows it.
- **Non-local checking.** A caller's type-check depends on the callee's borrow-check (and, for async, MIR). That serializes queries, creates E0391 cycles between mutually peeking functions, and widens what incremental compilation must recompute when a body changes ([[Incremental Computation]]).
- **Precision versus abstraction.** Signature-based inference (CAD97's 2019 idea, OxCaml's `with 'a`) keeps abstraction but loses precision: a wrapper that only sometimes stores its argument becomes conservatively non-`Send`. Leakage is maximally precise because it reads the real type.
- **Inconsistent rules across forms.** The same `-> impl Iterator` leaks from a free function, leaks from a trait method on a concrete type, and doesn't leak from a trait method on a generic type. Users meet this as "it works until I make it generic". RTN fixes the generic case but adds syntax every async-trait user has to learn.
- **Information leaks beyond one bit.** The new solver must make sure proving `Send` doesn't teach the caller the hidden type through inference, and must stay sound when a new auto trait or negative impl is added. More auto traits mean more facts leaking through every opaque type.
- **No way to opt out.** A library can promise `+ Send` but can't say "callers must not rely on this being `Send`"; it can only make the type actually non-`Send` (e.g. with a `PhantomData<*const ()>` field). I found no RFC for a way to say "don't leak this".
- **Documentation.** Until rustdoc can show leaked auto traits, users find out by compiling. Swift's and OxCaml's explicit designs document themselves; Rust's needs the type-checker to run.

---

## ***Resources***

---

*Primary sources first: the RFCs that set and limited the rule, the rustc source that implements it, and the Swift and OxCaml material for contrast.*

**Rust design**
- [RFC 1522: Conservative impl Trait](https://rust-lang.github.io/rfcs/1522-conservative-impl-trait.html) (start date 2016-01-31): the OIBIT-transparency decision, its rationale and its admitted semver cost.
- [RFC 3425: Return position impl Trait in traits](https://rust-lang.github.io/rfcs/3425-return-position-impl-trait-in-traits.html): no leakage for generic callers, leakage when the impl is known.
- [RFC 3654: Return type notation](https://rust-lang.github.io/rfcs/3654-return-type-notation.html): caller-side auto-trait bounds.
- [Impl trait initiative: Auto traits and impl trait](https://rust-lang.github.io/impl-trait-initiative/explainer/auto_trait.html).
- [Lang team design note: auto traits](https://lang-team.rust-lang.org/design_notes/auto_traits.html): the list of auto traits, semver hazards, the 2020 and 2023 positions on new ones.
- [miniRFC: RPIT auto-trait inference instead of leakage](https://internals.rust-lang.org/t/minirfc-rpit-auto-trait-inference-instead-of-current-leakage/10370) (CAD97, June 2019) and replies.

**rustc implementation**
- [rustc-dev-guide: inference of opaque types](https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html).
- [Next solver `trait_goals.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/trait_goals.rs) and [old solver `candidate_assembly.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_trait_selection/src/traits/select/candidate_assembly.rs), read at `main` commit `8f1368f`.
- [Test: avoid-query-cycle-via-item-bound.rs](https://github.com/rust-lang/rust/blob/main/tests/ui/impl-trait/auto-trait-leakage/avoid-query-cycle-via-item-bound.rs).
- [`coroutine_witnesses.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_traits/coroutine_witnesses.rs.html): how async-body auto traits are computed.
- [RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md): 1.26 impl Trait, 1.39 async fn, 1.74 MIR drop tracking, 1.75 async fn in traits.
- [rust-lang/rust#147927](https://github.com/rust-lang/rust/issues/147927): exposing leaked auto traits in rustdoc-json for semver tooling.

**Other languages**
- [Swift generics book: Opaque Result Types](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex) (Slava Pestov).
- [Forum: why public non-frozen enums aren't implicitly Sendable](https://forums.swift.org/t/understanding-why-public-non-frozen-enums-aren-t-implicitly-sendable-even-though-no-one-else-can-add-cases/80905) (July 2025, quoting SE-0302).
- [Pitch: `~Sendable`](https://forums.swift.org/t/pitch-sendable-conformance-for-suppressing-sendable-inference/83288) and [SE-0518 acceptance](https://forums.swift.org/t/accepted-se-0518-sendable-for-explicitly-marking-non-sendable-types/85397).
- [Mode Crossing](https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf) (Peters, Jacobs, Kalinichenko, Stevenson, Smith, Dreyer, Eisenberg; ICFP 2026): kinds on abstract types as explicit thread-safety promises.

---

## ***Related Notes***

---

*The opaque-type notes this builds on, the solver that implements it, and the async machinery that makes it matter.*

- [[Opaque Result Types and Type Erasure]]: `impl Trait`, `some P`, `dyn` and `any`, and what each hides.
- [[Naming Opaque Types]]: TAIT and ATPIT, defining scopes, and the defining-scope ambiguity demo.
- [[Trait Solving]]: auto-trait goals, coinduction, and the next-generation solver.
- [[Async Functions Through Trait Objects]]: return type notation and `Send` bounds on async methods.
- [[Async Await and Stackless Coroutines]]: the state machines whose witness types decide `Send`.
- [[Work-Stealing Schedulers]] and [[Green Threads and Virtual Threads]]: why executors need `Send` futures.
- [[Swift Witness Tables and Resilience]]: why Swift can't look at bodies across modules.
- [[ML Module Systems and Abstract Types]]: sealing, abstract types and the explicit-signature tradition OxCaml extends.
- [[Incremental Computation]]: the query system that reports E0391 cycles.
- [[Monomorphization]]: where generic trait-method return types finally become concrete.
- [[Type Systems and Inference]], [[Concurrency Memory Models]], [[Capture Checking and Capabilities]].
