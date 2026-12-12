---
tags:
  - compilers
  - frontier
  - rust
  - async
  - trait-objects
  - dyn-compatibility
  - dynamic-dispatch
  - opaque-types
  - futures
  - swift
  - cpp
status: complete
sources:
  - https://doc.rust-lang.org/reference/items/traits.html
  - https://goals.rust-lang.org/2026/afidt-box.html
  - https://goals.rust-lang.org/2026/roadmap-just-add-async.html
  - https://goals.rust-lang.org/2026/rtn.html
  - https://github.com/rust-lang/goals/issues/625
  - https://hackmd.io/@rust-lang-team/HkAXplZvZl
  - https://blog.rust-lang.org/inside-rust/2026/08/31/program-management-2026-jul-aug/
  - https://smallcultfollowing.com/babysteps/blog/2019/10/26/async-fn-in-traits-are-hard/
  - https://smallcultfollowing.com/babysteps/blog/2021/09/30/dyn-async-traits-part-1/
  - https://smallcultfollowing.com/babysteps/blog/2022/03/29/dyn-can-we-make-dyn-sized/
  - https://smallcultfollowing.com/babysteps/blog/2022/09/21/dyn-async-traits-part-9-callee-site-selection/
  - https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/
  - https://smallcultfollowing.com/babysteps/blog/2025/03/25/dyn-you-have-idea-for-dyn/
  - https://theincredibleholk.org/blog/2023/01/24/who-makes-the-boxes/
  - https://rust-lang.github.io/async-fundamentals-initiative/evaluation/challenges/dyn_traits.html
  - https://rust-lang.github.io/async-fundamentals-initiative/explainer/async_fn_in_dyn_trait.html
  - https://rust-lang.github.io/rfcs/3654-return-type-notation.html
  - https://github.com/rust-lang/rust/pull/133122
  - https://github.com/rust-lang/rust/issues/133119
  - https://github.com/rust-lang/rust/pull/143036
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/removed.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_trait_selection/src/traits/dyn_compatibility.rs
  - https://github.com/rust-lang/rust/blob/main/tests/ui/async-await/dyn/works.rs
  - https://docs.rs/crate/async-trait/0.1.78/source/README.md
  - https://docs.rs/trait-variant
  - https://docs.rs/dynosaur
  - https://llvm.org/devmtg/2021-11/slides/2021-AsyncFunctionsInSwift.pdf
  - https://en.cppreference.com/w/cpp/language/coroutines
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an async fn Returns|What an async fn Returns]]
    - [[#What a Vtable Slot Needs|What a Vtable Slot Needs]]
    - [[#Who Owns the Future's Storage|Who Owns the Future's Storage]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Compiler's Rule Today|The Compiler's Rule Today]]
    - [[#Workaround 1 - The Trait Boxes Every Call|Workaround 1 - The Trait Boxes Every Call]]
    - [[#Workaround 2 - A Boxing Shim Beside the Trait|Workaround 2 - A Boxing Shim Beside the Trait]]
    - [[#What the Shim Compiles To|What the Shim Compiles To]]
    - [[#Measured Here|Measured Here]]
    - [[#The Send Bound Problem and Return Type Notation|The Send Bound Problem and Return Type Notation]]
    - [[#How Swift and C++ Avoid the Question|How Swift and C++ Avoid the Question]]
    - [[#The 2026 Design - Caller-Chosen Boxing|The 2026 Design - Caller-Chosen Boxing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Rust lets a trait declare `async fn`, but a trait with one can't be used as `dyn Trait`, because each implementation's future has a different size and type and a vtable slot needs one fixed signature. The fix being designed in 2026 moves the allocation decision to the caller, so generic code pays nothing and `dyn` callers write the box where they want it.*

- **The root cause is storage, not syntax.** `async fn fetch(&self)` is sugar for `fn fetch(&self) -> impl Future`, and each impl's future is an anonymous type whose size depends on what stays alive across its `.await`s. Measured here: one impl's future is 40 bytes, another's is 1,048. A caller holding `&dyn Trait` can't know which, so it can't reserve space for the result.
- **The compiler rejects it outright.** rustc says the trait "is not dyn compatible ... because method `fetch` is `async`" (E0038). The check is `MethodViolation::AsyncFn` in `dyn_compatibility.rs`; plain `-> impl Trait` methods hit `ReferencesImplTraitInTrait`.
- **Today's workarounds all box.** `async-trait` makes the trait return `Pin<Box<dyn Future + Send>>`, so every call allocates even under static dispatch. `dynosaur` and hand-written shims keep the real `async fn` trait and add a second, dyn-compatible trait that boxes only when called through `dyn`.
- **Measured here (rustc 1.97, one Xeon core):** 20 million calls of a one-yield `async fn` took about 20 ms with static dispatch and 0 allocations, about 285 ms through a boxing shim, and about 220 ms with an `async-trait`-style trait used statically, both with 20 million allocations.
- **The 2026 goal** (accepted, 2026 to 2027, owners Jack Huey and Santiago Pastorino) is to make dyn compatibility per method, then let the call site choose boxing with a nightly helper like `std::preview::dyn_box!(client.fetch(url)).await`. The page says the 2026 aim is "only to settle on a *specific design*".
- **As of December 11, 2026:** rustc `main` still rejects async methods in `dyn Trait`; the old `dyn*` experiment was removed in 2025; there's no `dyn_box!` in the standard library yet. Return type notation (`T: Trait<method(..): Send>`) is on nightly, waiting on the next-generation trait solver ([[Trait Solving]]).

---

## ***The Problem***

---

*People want to write async traits the same way they write sync ones, and then hold them as `Box<dyn Trait>` for plug-ins, mocks and heterogeneous collections. Rust can do the first since 1.75 but not the second, and closing the gap forces a decision Rust has avoided: who allocates memory that nobody asked for.*

A sync trait works both ways:

```rust
trait Store { fn get(&self, key: u32) -> u32; }
fn generic<S: Store>(s: &S) { s.get(1); }    // static dispatch, monomorphized
fn erased(s: &dyn Store) { s.get(1); }       // dynamic dispatch through a vtable
```

Make the method async and the second function stops compiling:

```rust
trait Store { async fn get(&self, key: u32) -> u32; }
fn erased(s: &dyn Store) { /* error[E0038]: the trait `Store` is not dyn compatible */ }
```

That matters because async code is where trait objects are most useful: an HTTP client chosen at run time, a database pool behind a test double, middleware stacks, a `Vec<Box<dyn Handler>>`. The 2026 goal page lists the options people have instead: static dispatch only ("which increases compile times and binary size"), desugaring by hand to `Pin<Box<dyn Future<...>>>`, or proc macros like `async-trait` and `dynosaur` ([2026 goal](https://goals.rust-lang.org/2026/afidt-box.html)).

The obvious fix, "just box the future", is what every workaround does. The hard part is *where* the box goes. If the trait itself boxes, every user pays, including generic code that never uses `dyn` and embedded code with no allocator. If the compiler boxes silently whenever you use `dyn`, Rust would allocate behind the programmer's back for the first time, the question Niko Matsakis's 2022 post titled "the soul of Rust" took up.

---

## ***Foundations***

---

*Three facts explain the whole problem: an `async fn` returns a hidden, per-impl type; a vtable slot must have one signature for every impl; and in Rust the caller, not the callee, provides the storage for a returned future.*

### What an async fn Returns

An `async fn` compiles to a plain function that returns a state machine (see [[Async Await and Stackless Coroutines]]). The state machine is an anonymous type that holds the arguments and every local that lives across an `.await`:

```rust
impl Fetch for Small {               // future: 40 bytes
    async fn fetch(&self, id: u64) -> u64 { YieldOnce(false).await; id ^ self.0 }
}
impl Fetch for Big {                 // future: 1,048 bytes
    async fn fetch(&self, id: u64) -> u64 {
        let buf = [id as u8; 1024];  // alive across the await, so it lives in the future
        YieldOnce(false).await;
        buf.iter().map(|&b| b as u64).sum()
    }
}
```

`size_of_val` on the two futures printed 40 and 1,048 bytes (rustc 1.97). Inside a trait, each such return is "desugared to an anonymous associated type" whose value each impl fixes, the same as return-position `impl Trait` ([[Opaque Result Types and Type Erasure]]). So the trait really looks like this, as the async fundamentals initiative writes it:

```rust
trait Trait {
    type Foo<'s>: Future<Output = ()> + 's;
    fn foo(&self) -> Self::Foo<'_>;
}
```

### What a Vtable Slot Needs

A `&dyn Trait` is two words: data pointer and vtable pointer, and each method is one function pointer slot ([[Virtual and Interface Dispatch]]). Every implementation's function in that slot must have the same signature, because the caller compiles one call sequence for all of them.

Associated types break this. The initiative's explainer puts it plainly: "`dyn Trait` today must list the values of all associated types" ([dyn traits challenge](https://rust-lang.github.io/async-fundamentals-initiative/evaluation/challenges/dyn_traits.html)). For an iterator that's fine (`dyn Iterator<Item = u32>`). For a future it's useless: you'd have to write `for<'me> dyn AsyncIter<Item = u32, Next<'me> = SleepyRangeNext<'me>>`, and then, as Matsakis notes, "This `dyn` value *must* be a `SleepyRange`, since no other impl has that same future" ([part 1, 2021](https://smallcultfollowing.com/babysteps/blog/2021/09/30/dyn-async-traits-part-1/)). For `dyn` to work, the returned future "must be *independent of the actual impl*", which in practice means a fixed-size handle such as `Box<dyn Future>`.

### Who Owns the Future's Storage

The real choice is who allocates the space for a value whose size only the callee knows. There are three answers in use:

| Model | Who allocates | Size known when | Used by |
|---|---|---|---|
| Caller stores the future inline | caller, on its stack or in its own future | compile time, from the concrete type | Rust `async fn` with static dispatch |
| Callee allocates on the heap | callee (`operator new`, `Box::pin`) | inside the callee | C++20 coroutines; `async-trait` |
| Caller allocates using a size read at run time | caller, from a runtime-provided allocator | at run time, read from the function pointer | Swift async functions |

Rust's futures are the first kind: an `async fn` call returns its future inline, and the caller embeds it ([2019 post](https://smallcultfollowing.com/babysteps/blog/2019/10/26/async-fn-in-traits-are-hard/)). That's why Rust futures nest with no allocation at all, and it's exactly what `dyn` breaks: through a vtable, the caller doesn't know the type, so it can't reserve the bytes.

Eric Holk's 2023 post lists six places the box could be made: by the trait, by each impl, by a hand-written wrapper per trait, implicitly by the compiler on coercion to `dyn`, by a universal adapter like `Boxing<T>`, or at the call site ([Who Makes the Boxes?](https://theincredibleholk.org/blog/2023/01/24/who-makes-the-boxes/)). The 2026 design picks the last one.

---

## ***How We Got Here***

---

*Seven years: a crate that boxed everything (2019), a long design series (2021 to 2022), a pointer-sized `dyn*` experiment that was later deleted, stable `async fn` in traits without `dyn` (2023), and a 2026 plan built around an explicit box at the call site.*

```mermaid
timeline
    title Async methods and trait objects in Rust
    2019 : async-trait crate boxes every future
         : Matsakis "why async fn in traits are hard"
    2021 : "Dyn async traits" series parts 1 to 6
    2022 : dyn* proposal (pointer-sized dyn)
         : parts 8 and 9 - soul of Rust, call-site selection
    2023 : Holk "Who Makes the Boxes?"
         : Rust 1.75 stabilizes async fn in traits, not dyn
    2024 : RFC 3654 return type notation
         : experimental async_fn_in_dyn_trait on nightly via dyn*
    2025 : "Box box box" proposes .box
         : dyn* removed from the compiler
    2026 : Project goal accepted - per-method dyn compatibility, caller-chosen boxing
```

- **2019: box everything.** Before generic associated types existed, the `async-trait` crate rewrote `async fn` methods to return `Pin<Box<dyn Future + Send + 'async_trait>>`. Matsakis's October 2019 post concluded "the solution is clear: use the async-trait crate", while listing its costs: an allocation per call and a `Send` choice baked into the trait ([2019](https://smallcultfollowing.com/babysteps/blog/2019/10/26/async-fn-in-traits-are-hard/)).
- **2021 to 2022: the dyn async traits series.** Starting September 30, 2021, Matsakis worked through the design in public: the associated-type problem (part 1), adapters like `Boxing::new` that a caller wraps around a value, and in September 2022 part 9, "call-site selection": "Why not have the choice of how to manage the future be made at the call site?" ([part 9](https://smallcultfollowing.com/babysteps/blog/2022/09/21/dyn-async-traits-part-9-callee-site-selection/)). Part 8, "the soul of Rust", took up whether implicit boxing would be acceptable at all (as Holk's 2023 summary puts it, some argue it goes against Rust's "soul").
- **2022: `dyn*`.** The March 2022 post proposed `dyn* Trait`, "a pointer-sized value of some type `T` that implements Trait" plus a vtable whose drop "might wind up deallocating memory (but doesn't have to)". Because it's `Sized`, a vtable slot could return `dyn* Future`, and small futures (a file descriptor, a timer index) could even fit inline with no box ([dyn*](https://smallcultfollowing.com/babysteps/blog/2022/03/29/dyn-can-we-make-dyn-sized/)).
- **December 2023: static async traits ship.** Rust 1.75.0 stabilized `async fn` and return-position `impl Trait` in traits; the `async-trait` README notes it "did not include support for using traits containing async functions as `dyn Trait`" ([README](https://docs.rs/crate/async-trait/0.1.78/source/README.md)). The project's `trait-variant` crate generates a `Send` copy of a trait for the meantime.
- **2024: RTN and an experiment.** RFC 3654 (started June 4, 2024) proposed return type notation for `Send` bounds ([RFC 3654](https://rust-lang.github.io/rfcs/3654-return-type-notation.html)). PR #133122 added "unpolished, experimental support" for async fn in dyn trait, where "Calling an async fn from a trait object always returns a `dyn* Future<Output = ...>`" and the only practical impl was to wrap the body in `Box::pin(async move { .. })` ([#133122](https://github.com/rust-lang/rust/pull/133122)). The `async_fn_in_dyn_trait` gate dates from 1.85.0 nightly, tracked in #133119 ([unstable.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs)).
- **2025: `.box`, and `dyn*` goes.** Matsakis's March 24, 2025 post, "Box box box", proposed that calling an async method on `dyn Trait` yields an unsized `dyn Future`, which the caller stores with `.box` ([Box box box](https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/)). Later in 2025, PR #143036 removed `dyn*` from the compiler: "It doesn't seem like we are going to need `dyn*` types" for async-in-dyn, and the implementation was fragile and costly to keep ([#143036](https://github.com/rust-lang/rust/pull/143036)). `removed.rs` now records `dyn_star` as "removed as it was no longer necessary for AFIDT (async fn in dyn trait) support" ([removed.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/removed.rs)).
- **2026: a funded goal.** "Native async fn dynamic dispatch in traits" became an accepted 2026 to 2027 project goal under the "Just add async" roadmap ([goal](https://goals.rust-lang.org/2026/afidt-box.html), [roadmap](https://goals.rust-lang.org/2026/roadmap-just-add-async.html)).

---

## ***How It Works***

---

*What the compiler checks today, the two shapes every workaround takes, what the boxing shim compiles to, what boxing costs, the separate `Send` problem, and how the 2026 design and other languages handle storage.*

### The Compiler's Rule Today

The Reference lists the dyn-compatibility rules: among them, a dispatchable method must "not have an opaque return type", which rules out both `async fn` and `-> impl Trait` ([Reference](https://doc.rust-lang.org/reference/items/traits.html)). In rustc the check is one function in `dyn_compatibility.rs`:

```rust
fn contains_illegal_impl_trait_in_trait<'tcx>(tcx, fn_def_id, ty) -> Option<MethodViolation> {
    if !ty.has_aliases() { return None; }            // RPITIT is a projection
    let ty = tcx.liberate_late_bound_regions(fn_def_id, ty);
    if tcx.asyncness(fn_def_id).is_async() {
        Some(MethodViolation::AsyncFn)              // "method `{name}` is `async`"
    } else {
        ty.visit_with(&mut IllegalRpititVisitor { tcx }).break_value()  // ReferencesImplTraitInTrait
    }
}
```

(Abridged from rustc `main`, read December 11, 2026.) One such method poisons the whole trait. rustc 1.97 on the `Fetch` trait above:

```text
error[E0038]: the trait `Fetch` is not dyn compatible
 --> e0038.rs:8:20
  |
8 | pub fn use_dyn(f: &dyn Fetch) { let _ = f; }
  |                    ^^^^^^^^^ `Fetch` is not dyn compatible
  |
2 |     async fn fetch(&self, id: u32) -> u32;
  |              ^^^^^ ...because method `fetch` is `async`
  = help: consider moving `fetch` to another trait
```

The usual escape hatch, `where Self: Sized` on the method, keeps the trait usable as `dyn` but removes that method from the vtable, so you still can't call it through `dyn`.

### Workaround 1 - The Trait Boxes Every Call

`async-trait` rewrites each method to return a boxed, type-erased future. Its README shows the expansion:

```rust
impl Advertisement for AutoplayingVideo {
    fn run<'async_trait>(
        &'async_trait self,
    ) -> Pin<Box<dyn std::future::Future<Output = ()> + Send + 'async_trait>>
    where
        Self: Sync + 'async_trait,
    {
        Box::pin(async move {
            /* the original method body */
        })
    }
}
```

Now every implementation returns the same 16-byte type (heap pointer plus future vtable), so the vtable slot has one signature and the trait is dyn compatible. The costs: an allocation on every call, even from generic code that knows the concrete type, and `Send` fixed in the trait (opt out with `#[async_trait(?Send)]` on both trait and impls).

### Workaround 2 - A Boxing Shim Beside the Trait

The other shape keeps the real `async fn` trait for static use and adds a second trait that is dyn compatible, with a blanket impl that boxes. This is what `dynosaur` generates as `DynTrait`, whose return type is boxed only when the method is dispatched dynamically ([docs](https://docs.rs/dynosaur)); written by hand it's a dozen lines:

```rust
trait Fetch {                                   // what users implement
    async fn fetch(&self, id: u64) -> u64;
}

trait DynFetch {                                // what `dyn` users hold
    fn fetch_boxed<'a>(&'a self, id: u64) -> Pin<Box<dyn Future<Output = u64> + 'a>>;
}

impl<T: Fetch> DynFetch for T {                 // the shim: one per (trait, type)
    fn fetch_boxed<'a>(&'a self, id: u64) -> Pin<Box<dyn Future<Output = u64> + 'a>> {
        Box::pin(self.fetch(id))
    }
}

let v: Vec<Box<dyn DynFetch>> = vec![Box::new(Small(1)), Box::new(Big)];  // mixed sizes, one type
```

This is "caller-chosen boxing" done in a library: implementers write one `async fn`, generic callers use `T: Fetch` with no allocation, and only code that chose `dyn DynFetch` pays for the box. The catch is the second trait and name, which is what the language feature would remove.

### What the Shim Compiles To

The monomorphized shim for `Small` (rustc 1.97 `-O`, x86-64, Intel syntax; prologue, an allocator-shim call and the out-of-memory branch trimmed):

```asm
DynFetch::fetch_boxed for Small:
    mov   rbx, rsi                    ; id
    mov   r14, rdi                    ; &self
    mov   edi, 24                     ; size of Small's fetch future
    mov   esi, 8                      ; alignment
    call  __rust_alloc
    mov   qword ptr [rax], r14        ; future.self = &self
    mov   qword ptr [rax + 8], rbx    ; future.id = id
    mov   byte ptr [rax + 16], 0      ; state = "not started"
    lea   rdx, [rip + <vtable for Small's future as dyn Future>]
    ret                               ; returns (rax, rdx) = Pin<Box<dyn Future>>
```

Read it as the answer to "who knows the size": the shim is compiled per implementing type, so it knows the future is 24 bytes (this variant of the future has no yield), allocates exactly that, writes the initial state machine (state byte 0, the "unresumed" state), and returns a fat pointer whose second word is the future's own vtable (`poll`, `drop`, size, align). Every `.await` on it then calls `poll` through that second vtable.

### Measured Here

A loop that awaits a method 20 million times, where each call's future yields once, driven by a minimal `block_on` with `Waker::noop()` and a counting global allocator. rustc 1.97.0 `-O`, edition 2024, one core of a 2.3 GHz Xeon, glibc malloc, December 11, 2026; best and worst of three runs:

| How the method is called | Time for 20 M calls | Heap allocations |
|---|---|---|
| `T: Fetch`, static dispatch, real `async fn` | 19.6 to 20.8 ms | 0 |
| `&dyn DynFetch`, shim boxes per call | 282 to 289 ms | 20,000,000 |
| `async-trait` style trait, used statically | 216 to 234 ms | 20,000,000 |

About 1 ns per call versus about 11 to 14 ns. Two lessons. First, the box costs roughly 10 ns here, a malloc and free per call plus lost inlining; for a network call that's noise, which is why `async-trait` has been fine for most servers. Second, the third row is the price of boxing in the trait: generic code that never used `dyn` still pays the whole cost. That row is the argument for putting the decision at the call site. (This is a worst case: tiny futures in a hot loop. It shows direction, not a portable number.)

### The Send Bound Problem and Return Type Notation

A separate problem that every async trait design runs into: a caller can't require the hidden future to be `Send`, because generic calls to trait methods get no [[Auto Trait Leakage]]. Work-stealing executors like Tokio's need that, and today it can't be written. rustc 1.97:

```text
error[E0277]: `impl Future<Output = u32>` cannot be sent between threads safely
 --> send.rs:7:29
  |
7 |     let _fut = require_send(s.call(1));
  |                             ^^^^^^^^^ `impl Future<Output = u32>` cannot be sent between threads safely
help: `Send` can be made part of the associated future's guarantees for all implementations of `Service::call`
  |
3 +     fn call(&self, req: u32) -> impl std::future::Future<Output = u32> + Send;
```

rustc also warns on public traits: "use of `async fn` in public traits is discouraged as auto trait bounds cannot be specified" (the `async_fn_in_trait` lint). The fix the help text suggests is the one RFC 3654 calls "too strong for use outside a work-stealing setup". `trait-variant` automates the other workaround, generating a second trait with `+ Send` on every future:

```rust
#[trait_variant::make(IntFactory: Send)]
trait LocalIntFactory {
    async fn make(&self) -> i32;
}
// generates: trait IntFactory: Send { fn make(&self) -> impl Future<Output = i32> + Send; }
```

Return type notation lets the *user* add the bound instead: `S: Service<(), call(..): Send>`, or `where S::call(..): Send` ([RFC 3654](https://rust-lang.github.io/rfcs/3654-return-type-notation.html)). It ties into `dyn` too: the RFC allows bounds like `dyn Widgets<widgets(..): Send>`, desugared to `dyn for<'a> Widgets<$Widgets<'a>: Send>`, and says "We expect to make traits with async functions and RPITIT dyn safe in the future." A `dyn` async trait without some way to say "the boxed future is `Send`" would be half a feature, so the two efforts move together.

### How Swift and C++ Avoid the Question

Other languages chose a different storage model up front, so their trait objects never hit this wall.

- **C++20 coroutines (callee allocates).** "Coroutine state is allocated dynamically via non-array operator new." The allocation can be elided only if "the lifetime of the coroutine state is strictly nested within the lifetime of the caller, and the size of coroutine state is known at the call site" ([cppreference](https://en.cppreference.com/w/cpp/language/coroutines)). A call through a virtual function hides the callee, so the size isn't known and the heap allocation stays. A virtual coroutine needs no special support, because every coroutine already pays what Rust's `dyn` path would pay.
- **Swift async functions (caller allocates at a size read at run time).** In Swift a caller "allocate[s] the callee's async context" with `swift_task_alloc`, using a size read from the callee's *async function pointer*, a pair like `<@function1, 16>`; the final size is "computed by coroutine lowering pass", and code "deals in async function pointer (vtable of afp)" ([McCall and Schwaighofer, LLVM Dev Meeting 2021](https://llvm.org/devmtg/2021-11/slides/2021-AsyncFunctionsInSwift.pdf)). Because the size travels with the function pointer, a protocol requirement called through `any P` can have its frame allocated by the caller with `swift_task_alloc` rather than by the callee on the general heap (the slides don't spell out the witness-table case; this follows from the function-pointer design). See [[Swift Witness Tables and Resilience]] for how witness tables carry such entries.

Swift's model is exactly the second mechanism the Rust 2026 goal wants to prototype: "Teaching the vtable how large the future is, so one explicit allocation can be made." Rust's twist is that the caller still decides *where* that one allocation lives.

### The 2026 Design - Caller-Chosen Boxing

The goal has two phases ([goal page](https://goals.rust-lang.org/2026/afidt-box.html)):

1. **Per-method dyn compatibility (about 4 months).** Today one async method makes the whole trait unusable as `dyn`. Phase 1 makes the rule per method, so only genuinely incompatible methods are left out of runtime dispatch and the rest of the trait stays callable. `async fn` and `-> impl Trait` methods are reachable only through the new mechanism. Matsakis's 2025 framing: "Right now all methods have to be dyn compatible for me to use them with `dyn`" ([Dyn you have idea for dyn?](https://smallcultfollowing.com/babysteps/blog/2025/03/25/dyn-you-have-idea-for-dyn/)).
2. **Async through dynamic dispatch (about 8 months).** The compiler gives a method call on `dyn Trait` an unsized `dyn Future` result, and the caller says where it goes. Two mechanisms are to be prototyped: change the low-level calling convention (the "Box box box" post sketches the caller passing an allocation callback, "most common cased would be to just pass in `malloc`"), or put the future's size in the vtable so the caller makes one explicit allocation.

What the call site would look like, from the goal page:

```rust
trait HttpClient {
    async fn fetch(&self, url: &str) -> Response;   // plain async fn, no macro
}

async fn fetch_data(client: &dyn HttpClient, url: &str) -> Response {
    std::preview::dyn_box!(client.fetch(url)).await
    //            --------
    // Boxes the returned future so it can be awaited through `dyn`.
}
```

`dyn_box!` is a deliberately temporary spelling, scoped to method-call position, that "lets real users exercise the capability without the project prematurely committing to final, polished syntax"; the roadmap stresses that acceptance "does *not* mean agreeing to specific syntax (like `.box`)" ([roadmap](https://goals.rust-lang.org/2026/roadmap-just-add-async.html)). The page also floats `.inline::<N>` for fixed inline storage instead of the heap. The stated reason for making boxing explicit: boxing has a runtime cost, and Rust makes costs visible.

```mermaid
flowchart LR
    subgraph today["Today"]
        A1["trait boxes<br/>(async-trait)"] --> C1["every caller pays"]
        A2["shim trait boxes<br/>(dynosaur, hand-written)"] --> C2["only dyn callers pay,<br/>second trait to name"]
    end
    subgraph planned["2026 design"]
        B1["plain async fn trait"] --> B2{"call site"}
        B2 -->|"T: Trait"| B3["future inline,<br/>no allocation"]
        B2 -->|"dyn_box!(x.m())"| B4["one Box per call"]
        B2 -->|"inline buffer of N bytes (idea)"| B5["fixed buffer,<br/>no heap"]
    end
```

---

## ***Where It Is Now***

---

*As of December 11, 2026, the design is funded and accepted but not visible in the compiler: async methods are still rejected in `dyn`, the experimental gate no longer does anything useful, and the `Send` side (RTN) is closer to stable than the `dyn` side.*

- **rustc `main` (read December 11, 2026).** `MethodViolation::AsyncFn` is still produced for any async method. The `async_fn_in_dyn_trait` feature gate is still listed as `incomplete` (since 1.85.0, issue #133119), but its two UI tests, `tests/ui/async-await/dyn/works.rs` and `wrong-size.rs`, are now marked `known-bug: #133119` and both expect `error[E0038] ... because method ... is async` ([works.rs](https://github.com/rust-lang/rust/blob/main/tests/ui/async-await/dyn/works.rs)). With `dyn*` removed, the 2024 prototype has nothing to return. No `std::preview` module or `dyn_box!` exists in `library/std` or `library/core`.
- **The goal.** Accepted for 2026 to 2027, champions Jack Huey (lang, types) and Santiago Pastorino (compiler), "Partial" funding sponsored by AWS, about 1,920 hours over two contributors ([goal](https://goals.rust-lang.org/2026/afidt-box.html)). The August 31, 2026 program management post lists it among goals that "have received partial funding" ([Inside Rust](https://blog.rust-lang.org/inside-rust/2026/08/31/program-management-2026-jul-aug/)). Its tracking issue had no progress updates in the copy read here, dated September 2026 ([goals#625](https://github.com/rust-lang/goals/issues/625)); it describes the initial scope as "`foo.method().box` where `method()` returns a dyn-compatible RPITIT".
- **Lang team view.** At the February 4, 2026 goals review, Josh Triplett called it "directionally correct", Tyler Mandry questioned uptake versus `#[async_trait]`, Jack Huey said it was "too early for RFC", and Niko Matsakis replied "we've been discussing this for YEARS" ([minutes](https://hackmd.io/@rust-lang-team/HkAXplZvZl)).
- **RTN.** "Fully implemented and ... available on nightly", stabilized together with TAIT; "Full stabilization is blocked on the next-gen trait solver work and is intended to happen late this year" ([RTN goal](https://goals.rust-lang.org/2026/rtn.html)). The roadmap notes "RTN and AFIDT share a dependency on the next-generation trait solver."
- **Ecosystem.** `async-trait` remains the common answer for `dyn`; `dynosaur` (0.3.1 on docs.rs) is the caller-side-boxing alternative that keeps a native `async fn` trait; `trait-variant` (0.1.3) covers `Send` variants without `dyn`.

---

## ***Trade-offs & Open Problems***

---

*Every option is a different answer to who allocates and who sees the cost. The open questions are syntax, the calling convention, inline storage for no-std, and how `Send` is spelled on a boxed future.*

| Approach | Allocation | Static callers pay? | Works with no allocator? | `Send` control |
|---|---|---|---|---|
| `async-trait` | one `Box` per call, in the impl | yes | no | fixed in trait (`?Send` opt-out) |
| Shim trait (`dynosaur`, hand-written) | one `Box` per `dyn` call | no | no (unless the shim uses a buffer) | per shim |
| `trait-variant` | none | no | yes | second `Send` trait; no `dyn` |
| Closed set of impls as an enum ([[Enum Dispatch]]) | none | no | yes | inferred |
| Planned `dyn_box!` / `.box` | one `Box` per `dyn` call, written at the call | no | no | via RTN on `dyn` (planned) |
| Planned inline storage (`.inline::<N>` idea) | caller's fixed buffer | no | yes | via RTN |
| Swift-style size in the vtable | one allocation, size read at run time | n/a | depends on the allocator | n/a |

- **Implicit versus explicit boxing.** Auto-boxing on coercion to `dyn` is the most ergonomic and the least Rust-like; Holk notes it would be the first place the language introduced a heap allocation implicitly. The goal chooses explicit, which means every `dyn` call site carries a marker.
- **The calling convention.** Returning an unsized value means the caller can't preallocate; either the callee gets an allocator callback, or the vtable exposes the future's size and alignment. The second also lets a caller reuse one buffer across calls. Neither is prototyped yet; [[Unsized Return Values and In-Place Initialization]] compares both with Ada's, Swift's and C++'s answers.
- **No-std and kernels.** Boxing rules out allocator-free targets, which is where the "Box box box" post says `async-trait`'s approach fails. Inline storage of a fixed `N` bytes works only if the caller can bound the future's size, and a too-small buffer must fail somewhere sensible. The `dyn*` idea (small futures stored in the pointer word) is gone with `dyn*`.
- **`dyn Trait` no longer implementing `Trait`.** If only some methods are callable through `dyn`, `dyn Trait: Trait` can't hold in general, so generic code taking `T: Trait` won't accept `&dyn Trait` without a wrapper, as part 9 already noted with its `BoxingAsyncIterator`.
- **Per-call cost.** Even with the feature, each `dyn` call is an allocation plus two layers of indirect calls (method vtable, then `poll` through the future's vtable). [[Existential Specialization]] and devirtualization can remove some when the type is provable; nothing removes it in a genuinely open plug-in system.
- **Measurement gap.** This note's numbers are for tiny futures in a tight loop with glibc malloc. Real servers spend microseconds per call, and allocators like mimalloc change the constant; how much the box matters in practice is mostly anecdotal.

---

## ***Resources***

---

*The design history in Matsakis's and Holk's posts, the 2026 goal pages for status, the compiler source for what actually happens today, and the three crates people use meanwhile.*

**Design history**

- Matsakis, ["why async fn in traits are hard"](https://smallcultfollowing.com/babysteps/blog/2019/10/26/async-fn-in-traits-are-hard/) (Oct 26, 2019).
- Matsakis, ["Dyn async traits, part 1"](https://smallcultfollowing.com/babysteps/blog/2021/09/30/dyn-async-traits-part-1/) (Sep 30, 2021) and [part 9: call-site selection](https://smallcultfollowing.com/babysteps/blog/2022/09/21/dyn-async-traits-part-9-callee-site-selection/) (Sep 21, 2022).
- Matsakis, ["dyn*: can we make dyn sized?"](https://smallcultfollowing.com/babysteps/blog/2022/03/29/dyn-can-we-make-dyn-sized/) (Mar 29, 2022).
- Holk, ["Who Makes the Boxes?"](https://theincredibleholk.org/blog/2023/01/24/who-makes-the-boxes/) (Jan 24, 2023): the six options in one place.
- Matsakis, ["Dyn async traits, part 10: Box box box"](https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/) and ["Dyn you have idea for dyn?"](https://smallcultfollowing.com/babysteps/blog/2025/03/25/dyn-you-have-idea-for-dyn/) (Mar 24 and 25, 2025).
- Async fundamentals initiative: [dyn traits challenge](https://rust-lang.github.io/async-fundamentals-initiative/evaluation/challenges/dyn_traits.html), [async fn in dyn trait explainer](https://rust-lang.github.io/async-fundamentals-initiative/explainer/async_fn_in_dyn_trait.html).

**Specs and status**

- [Rust Reference, dyn compatibility](https://doc.rust-lang.org/reference/items/traits.html); [RFC 3654, return type notation](https://rust-lang.github.io/rfcs/3654-return-type-notation.html).
- 2026: [dyn async goal](https://goals.rust-lang.org/2026/afidt-box.html), [Just add async roadmap](https://goals.rust-lang.org/2026/roadmap-just-add-async.html), [RTN goal](https://goals.rust-lang.org/2026/rtn.html), [goals#625](https://github.com/rust-lang/goals/issues/625), [Feb 4, 2026 lang goals review](https://hackmd.io/@rust-lang-team/HkAXplZvZl), [Inside Rust, Jul to Aug 2026](https://blog.rust-lang.org/inside-rust/2026/08/31/program-management-2026-jul-aug/).

**Compiler source** (rust-lang/rust `main`, read Dec 11, 2026)

- [dyn_compatibility.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_trait_selection/src/traits/dyn_compatibility.rs), [unstable.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs), [removed.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/removed.rs), [tests/ui/async-await/dyn/works.rs](https://github.com/rust-lang/rust/blob/main/tests/ui/async-await/dyn/works.rs).
- PRs: [#133122 experimental AFIDT](https://github.com/rust-lang/rust/pull/133122), [#143036 remove dyn*](https://github.com/rust-lang/rust/pull/143036); tracking issue [#133119](https://github.com/rust-lang/rust/issues/133119).

**Crates**

- [async-trait README](https://docs.rs/crate/async-trait/0.1.78/source/README.md), [trait-variant](https://docs.rs/trait-variant), [dynosaur](https://docs.rs/dynosaur).

**Other languages**

- McCall and Schwaighofer, ["Asynchronous Functions in Swift"](https://llvm.org/devmtg/2021-11/slides/2021-AsyncFunctionsInSwift.pdf) (LLVM Dev Meeting, Nov 2021): async function pointers carry the context size.
- [cppreference, coroutines](https://en.cppreference.com/w/cpp/language/coroutines): heap allocation and the elision conditions.

**Measurements in this note** were run locally on December 11, 2026 with rustc 1.97.0 stable; the compiler errors, assembly and timings are real output. Nightly features (`async_fn_in_dyn_trait`, `return_type_notation`) weren't run, since no nightly toolchain was available.

---

## ***Related Notes***

---

*The pieces this problem is built from, and the other ways to make polymorphic calls.*

- [[Opaque Result Types and Type Erasure]] — `impl Trait` versus `dyn Trait`, and the dyn-compatibility rules this note zooms in on.
- [[Async Await and Stackless Coroutines]] — How `async fn` becomes a state machine, and why its size depends on what lives across an `.await`.
- [[Virtual and Interface Dispatch]] — Vtable layouts and fat pointers; a `dyn` async call goes through two of them.
- [[Swift Witness Tables and Resilience]] — How Swift's witness tables carry entries whose sizes are only known at run time.
- [[Calling Conventions and ABIs]] — How returned values are passed, and why an unsized return needs a new convention.
- [[Unsized Return Values and In-Place Initialization]] — Two-phase returns, initializers and `.box`: the designs for handing back a value whose size only the callee knows.
- [[Monomorphization]] — Why the static path costs nothing and grows code size.
- [[Existential Specialization]] — Recovering the concrete type behind `dyn` and deleting the box.
- [[Enum Dispatch]] — The closed-world alternative when the set of implementations is known.
- [[Naming Opaque Types]] — TAIT and associated-type `impl Trait`, which share RTN's dependency on the next trait solver.
- [[Trait Solving]] — The next-generation solver itself: canonicalization, cycles and why RTN waits on it.
- [[Auto Trait Leakage]] — When `Send` sees through an opaque future, when it doesn't, and why that is a semver hazard.
- [[Escape Analysis]] — The analysis that would let a compiler put a `.box`ed future on the stack when it can't escape.
- [[Green Threads and Virtual Threads]] — The stackful alternative, where no future value exists to size.
- [[Effect Types]] — `async` as an effect, and why "function coloring" spreads to traits.
