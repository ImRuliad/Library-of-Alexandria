---
tags:
  - compilers
  - optimization
  - existential-types
  - devirtualization
  - specialization
  - type-erasure
  - swift
  - rust
  - cpp
  - go
  - dotnet
  - llvm
status: complete
sources:
  - https://forums.swift.org/t/protocol-devirtualizer-pass/7153
  - https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20171127/006060.html
  - https://github.com/swiftlang/swift/issues/92982
  - https://github.com/swiftlang/swift/pull/93023
  - https://github.com/swiftlang/swift/issues/93865
  - https://github.com/swiftlang/swift/pull/94052
  - https://github.com/swiftlang/swift/pull/93218
  - https://github.com/swiftlang/swift/pull/93963
  - https://forums.swift.org/t/possibility-to-enable-any-in-embedded-swift/72535
  - https://forums.swift.org/t/relative-performance-of-existential-any/77299
  - https://doc.rust-lang.org/stable/nightly-rustc/src/rustc_codegen_ssa/meth.rs.html
  - https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/virtual-function-elimination.html
  - https://users.rust-lang.org/t/follow-up-tooling-to-detect-failed-devirtualization/142875
  - https://www.llvm.org/doxygen/FunctionSpecialization_8h_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210607/925905.html
  - https://lists.llvm.org/pipermail/llvm-dev/2018-May/123667.html
  - https://devblogs.microsoft.com/oldnewthing/20200514-00/?p=103749
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3774r0.html
  - https://lists.llvm.org/pipermail/libcxx-commits/2026-May/123718.html
  - https://gcc.gnu.org/pipermail/libstdc++-cvs/2025q2/043140.html
  - https://go.dev/doc/go1.21
  - https://go.dev/src/cmd/compile/internal/devirtualize/pgo.go
  - https://pkg.go.dev/cmd/compile/internal/devirtualize@go1.21.6
  - https://learn.microsoft.com/en-gb/dotnet/core/whats-new/dotnet-9/runtime
  - https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Has to Disappear|What Has to Disappear]]
    - [[#Three Ways to Learn the Concrete Type|Three Ways to Learn the Concrete Type]]
    - [[#Why Inlining Comes First|Why Inlining Comes First]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Swift - The Concrete Existential Peephole|Swift - The Concrete Existential Peephole]]
    - [[#Swift - The Existential Specializer|Swift - The Existential Specializer]]
    - [[#Rust - dyn Calls Become Direct After Inlining|Rust - dyn Calls Become Direct After Inlining]]
    - [[#Rust - Cloning a Function per Vtable|Rust - Cloning a Function per Vtable]]
    - [[#C++ - Where std function Stops Being Transparent|C++ - Where std function Stops Being Transparent]]
    - [[#Go and .NET - Interface Boxes|Go and .NET - Interface Boxes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An existential (`any P`, `dyn Trait`, a Go interface, `std::function`) costs a box and an indirect call. Existential specialization is the family of optimizations that recover the concrete type the box was built from, then delete the box, make the call direct and inline it. It almost always rides on inlining: the box has to be built and used where the optimizer can see both.*

- **The goal.** Turn "a value of some type that conforms to `P`" back into "a `Circle`" so the witness table or vtable load folds to a constant, the call becomes direct, the callee inlines, and the box's allocation disappears. This is the existential case of [[Virtual and Interface Dispatch|devirtualization]].
- **Swift does it in SIL with two pieces.** A SILCombiner peephole sees an `init_existential` (box built from a known type) meeting an `open_existential` (box opened) and rewrites the uses to the concrete type and conformance. The existential specializer rewrites a function taking `any P` into a thunk plus a generic body `<T: P>`, so after the thunk inlines into a caller the peephole and the generic specializer can finish the job. Slava Pestov proposed exactly that plan in November 2017 ([swift-dev](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20171127/006060.html)).
- **Rust leaves it to LLVM.** rustc marks every vtable load `!invariant.load` ([meth.rs](https://doc.rust-lang.org/stable/nightly-rustc/src/rustc_codegen_ssa/meth.rs.html)). Once inlining puts the coercion `&Sq as &dyn Shape` next to the call, the vtable is a constant global, the load folds, and the call inlines. Measured here (rustc 1.97, LLVM 22.1.6): a `Box<dyn Shape>` built and called in one function compiles to one `mulsd`, with no heap allocation left.
- **Without inlining nothing happens by default.** A non-inlined `fn scaled(s: &dyn Shape, k: u32)` keeps its indirect call. LLVM's [[Function Specialization|function specialization]] pass can clone it per vtable, but the default pipeline didn't here; forcing it made the loop about 1.5 times faster (1.0 s against 1.5 s).
- **C++ `std::function` is the hard case.** It erases through two stored function pointers and may heap-allocate. Clang 18 removed a 24-byte heap capture and inlined the lambda; GCC 13 made the call direct but kept the allocation and the out-of-line call. Both gave up once the `std::function` was passed to a non-inlined function. LLVM developers said in 2018 that `std::function` "is kind of hard for the optimizer to deal with" ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2018-May/123667.html)).
- **Go and .NET** devirtualize interface calls statically when the concrete type is in view, and guess from profiles when it isn't (Go PGO since 1.21, [Go 1.21 notes](https://go.dev/doc/go1.21)); .NET 9 stack-allocates boxes that don't escape, which let one example fold to `mov eax, 100` ([.NET 9](https://learn.microsoft.com/en-gb/dotnet/core/whats-new/dotnet-9/runtime)).
- **As of December 2026:** Swift 6.4's existential specializer is active at `-O` and still getting fixes, and recent work specializes witness tables for existentials; Rust has no dedicated pass and users are asking for tooling to spot failed devirtualization; C++26 adds `std::function_ref`, with libc++ implementing it in May 2026.

---

## ***The Problem***

---

*Programmers reach for existentials for flexibility, then call them in hot code where nine times out of ten the type is obvious from two lines up. The compiler has to prove what the programmer can see.*

Here is the pattern in three languages. In each, the concrete type is right there, but the function signature erased it:

```swift
protocol Shape { func area() -> Double }
struct Circle: Shape { var r: Double; func area() -> Double { .pi * r * r } }

func describe(_ s: any Shape) -> Double { s.area() * 2 }   // erased parameter
let x = describe(Circle(r: 1))                              // known at the call site
```

```rust
fn total(s: &dyn Shape) -> f64 { s.area() * 2.0 }          // erased parameter
let x = total(&Sq(3.0));                                    // known at the call site
```

```cpp
std::function<int(int)> f = [](int v) { return v + 1; };   // erased variable
int y = f(41);                                              // known one line up
```

Taken literally, each one pays for:

| Cost | Swift `any P` | Rust `dyn Trait` | C++ `std::function` |
|---|---|---|---|
| Construction | Fill a 3-word buffer or heap box, plus metadata and witness table pointers | Build a fat pointer (data, vtable); `Box` adds a heap allocation | Store the callable in a small buffer or on the heap; store an invoker and a manager pointer |
| Each call | Load the witness, indirect call | Load the vtable slot, indirect call | Load the invoker, indirect call |
| What the optimizer loses | Inlining, constant folding, vectorization across the call | Same | Same, plus the allocation is opaque |

The call itself is cheap on modern branch predictors. The real price is the lost inlining: the callee's body can't be folded into the loop around it (see the measurement in [[Opaque Result Types and Type Erasure#What It Costs - a Measurement|Opaque Result Types and Type Erasure]], where the gap was about 28 times). A David Smith reply in a 2025 Swift Forums thread said existential overhead was "60% of the total runtime" in a benchmark he had looked at, and that "It depends a lot on how you test" ([Swift Forums, Feb 2025](https://forums.swift.org/t/relative-performance-of-existential-any/77299)).

---

## ***Foundations***

---

*An existential is a pair: a value, and a description of its type. Specialization means discovering the description at compile time, after which the pair collapses back into the value.*

### What Has to Disappear

*Each existential has three parts the optimizer wants gone: the type descriptor, the indirect call, and the storage.*

Following [[Opaque Result Types and Type Erasure]], an existential packs a value $v$ of hidden type $\tau$ with the evidence $w$ that $\tau$ conforms to $P$ (a witness table or vtable):

$$
\mathsf{pack}(\tau, w, v) : \exists T.\; P(T) \wedge T
\qquad\text{and}\qquad
\mathsf{open}(\mathsf{pack}(\tau, w, v)) \;\leadsto\; (\tau, w, v)
$$

**In plain English:** building the box records the type and its method table; opening the box gets them back. If the compiler can see the `pack` that produced the box it is opening, it already knows $\tau$ and $w$ without looking, so the open is a no-op, every method call through $w$ is a call to a known function, and the box itself is dead storage.

That gives three goals, roughly in order:

1. **Fold the witness.** `w.area` becomes `Circle.area`. This is devirtualization.
2. **Inline the callee.** Now that the target is known, its body can join the caller.
3. **Kill the box.** With no remaining uses of the container, its stack slot or heap allocation goes away ([[Escape Analysis]] and scalar replacement do the last step).

### Three Ways to Learn the Concrete Type

*The type can be seen locally, proven globally, or guessed from a profile.*

| Source of the type | Example | Mechanism | Safe without a check? |
|---|---|---|---|
| **Local: the pack is visible** | `let s: any Shape = Circle(...)`; `s.area()` | Peephole: forward the pack's type to the open | Yes |
| **Interprocedural: every caller passes the same type, or a clone per type** | `describe(Circle(...))` where `describe` isn't inlined | Specialize the callee on the type (Swift's existential specializer, LLVM function specialization) | Yes, the original stays for other callers |
| **Global: only one conforming type exists** | A protocol used only for mocking, one production conformer | Whole-program or class-hierarchy analysis | Yes under a closed world ([[Closed-World AOT Compilation]]) |
| **Profile: one type dominates** | 99% of calls see `Circle` | Guard plus fast path: "if it's a `Circle`, call `Circle.area` inline, else dispatch" | Needs the guard |

The profile-guided row is a bet. If the guess is right with probability $p$, the expected call cost is

$$
\mathbb{E}[\text{cost}] = c_{\text{guard}} + p \cdot c_{\text{inlined}} + (1-p)\cdot c_{\text{indirect}}
$$

**In plain English:** you always pay the type check; you win only when $p$ is high and the inlined body is much cheaper than an indirect call plus the optimizations it blocks. This is why Go's profile-guided devirtualizer skips calls that wouldn't inline anyway ([pgo.go](https://go.dev/src/cmd/compile/internal/devirtualize/pgo.go)).

### Why Inlining Comes First

*Existential specialization is almost never a standalone pass. It is a set of rewrites that become possible once inlining has put the box's construction and its use in the same function.*

The pack usually happens in the caller and the open in the callee. Until the two meet, neither side knows enough:

```mermaid
flowchart LR
    subgraph caller["caller()"]
        A["Circle(r: 1)"] --> B["pack as any Shape<br/>(init_existential)"]
    end
    subgraph callee["describe(_ s: any Shape)"]
        C["open s<br/>(open_existential)"] --> D["witness_method area<br/>indirect call"]
    end
    B -- "call boundary hides the type" --> C
    E["Inline describe into caller,<br/>or specialize describe"] -.-> F["pack and open in one function"]
    F --> G["peephole: open sees pack<br/>type = Circle"]
    G --> H["direct call Circle.area"]
    H --> I["inline area, delete box"]
```

So a compiler has two strategies: inline the callee into the caller (works for small callees), or clone the callee for the concrete type (works when the callee is too big to inline at every site). Swift and LLVM both have the second as a separate pass; most other compilers rely on the first.

---

## ***How We Got Here***

---

*Devirtualization came from Smalltalk and C++ class hierarchies. Removing existential boxes specifically became a project once Swift made protocol values ubiquitous and Rust made `dyn` the escape hatch for unnameable types.*

```mermaid
timeline
    title Removing existential boxes
    1990s : Class hierarchy analysis (Cecil) and type feedback (Self) devirtualize object-oriented calls
    2011 : C++11 std::function, erasure through stored function pointers
    Nov 2017 : Raj Barik proposes a Swift protocol devirtualizer; Pestov suggests existential-to-generic plus the SILCombiner peephole
    Jan 2018 : Barik opens apple/swift PR 13991, protocol devirtualizer and peephole
    2018 : LLVM developers call std::function hard to see through
    2021 : LLVM function specialization pass lands
    Aug 2023 : Go 1.21 makes PGO generally available, with interface devirtualization
    Nov 2024 : .NET 9 stack-allocates boxes that don't escape
    Nov 2025 : .NET 10 escape analysis for delegates
    2026 : Swift 6.4 existential specializer fixes; libc++ function_ref
```

- **The Swift pass (2017 to 2018).** Raj Barik proposed on swift-dev (November 29, 2017) a pass that would specialize functions taking protocol-typed arguments to the concrete type when it could be determined statically, and in simple cases, such as a protocol used only for mocking with a single conforming class, remove the protocol altogether ([Swift Forums thread](https://forums.swift.org/t/protocol-devirtualizer-pass/7153)). Arnold Schwaighofer warned that changing a parameter's type in place clashes with mangled names that still encode the protocol. Slava Pestov proposed the design the pass follows: first "turn a function taking a protocol value into one taking a protocol-constrained generic parameter"; then "the existing 'initialize existential with concrete type' peephole in the SILCombiner should eliminate the existential"; then "the generic specializer can produce a specialization of it" ([swift-dev, Nov 29, 2017](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20171127/006060.html)). Pestov also named the hard case: an `Optional` protocol value, because "if the value of 'a' is nil, then there's no concrete type to bind to the type parameter T at runtime". Barik opened PR 13991 on January 17, 2018 for "the protocol devirtualizer and the peephole optimizer"; the pass is now called the `ExistentialSpecializer`, the name used in recent bug reports and fixes ([#92982](https://github.com/swiftlang/swift/issues/92982), [#93023](https://github.com/swiftlang/swift/pull/93023)).
- **C++.** `std::function` was always opaque to optimizers by construction. In May 2018 Eli Friedman explained on llvm-dev that "the inliner can only inline direct function calls" and that "the implementation of std::function is kind of hard for the optimizer to deal with"; David Blaikie argued against special-casing it and for fixing whichever "parts of LLVM aren't able to see through the abstractions in std::function" ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2018-May/123667.html)). Those general improvements (SROA, store-to-load forwarding through small buffers, heap allocation removal) are why Clang 18 now handles the local case below.
- **LLVM function specialization (2021).** An interprocedural pass that "propagates the constant parameters of a function call" into a clone; "By propagating function pointers, indirect calls become direct calls" ([FunctionSpecialization.h](https://www.llvm.org/doxygen/FunctionSpecialization_8h_source.html)). Sjoerd Meijer's first commit (June 11, 2021) said "The pass is off by default, so needs to be enabled on the command line" ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210607/925905.html)). Applied to a constant vtable argument, it is existential specialization for any LLVM front end.
- **Managed runtimes.** Go's compiler gained static devirtualization ("replaces interface method calls with direct concrete-type method calls where possible") and, with Go 1.21's general-availability PGO, conditional devirtualization to the hottest callee ([devirtualize package](https://pkg.go.dev/cmd/compile/internal/devirtualize@go1.21.6)). .NET 9 started allocating unescaped boxes on the stack. Both are covered alongside class devirtualization in [[Virtual and Interface Dispatch]].

---

## ***How It Works***

---

*Swift has dedicated SIL passes; Rust and C++ get the same effect from general LLVM passes once inlining exposes the box; Go and .NET combine static devirtualization, profiles and escape analysis.*

### Swift - The Concrete Existential Peephole

*Whenever a value is opened and the optimizer can trace it back to the instruction that boxed it, the opened type is replaced by the concrete type.*

Swift's SIL makes existentials explicit. Boxing a value is `init_existential_addr` (or `init_existential_ref` for class-bound protocols); using it is `open_existential_addr`, which produces a fresh *opened archetype*, followed by `witness_method` to look up the requirement on that archetype. In SIL pseudocode (simplified, names shortened), the unoptimized code after inlining `describe` into its caller looks like:

```text
%box  = alloc_stack $any Shape
%payload = init_existential_addr %box, $Circle        // pack: type Circle, conformance Circle: Shape
store %circle to %payload
%opened = open_existential_addr %box to $@opened("X") Shape   // open: unknown type X
%fn = witness_method $@opened("X") Shape, #Shape.area          // look up area for X
%r = apply %fn<@opened("X") Shape>(%opened)                    // indirect call
```

The SILCombiner's concrete existential analysis (the `ConcreteExistentialInfo` utility, named in a recent fix, [#94052](https://github.com/swiftlang/swift/pull/94052)) walks from `%opened` back to the single `init_existential_addr` that initialized `%box`, and learns `X = Circle` with conformance `Circle: Shape`. It then rewrites the uses:

```text
%fn = function_ref @Circle.area                   // witness_method replaced by the concrete witness
%r = apply %fn(%payload)                          // direct call, no opened archetype
```

After that the generic devirtualizer and inliner treat it like any direct call, and dead-code elimination removes the now-unused `open_existential_addr`, `init_existential_addr` and `alloc_stack`. This is the "initialize existential with concrete type" peephole that already existed in 2017 and which Arnold Schwaighofer pointed Barik to ([thread](https://forums.swift.org/t/protocol-devirtualizer-pass/7153)).

The peephole needs a *single* reaching `init_existential`. If the box is filled on two branches with different types, or loaded from memory the optimizer can't track (a stored property, an array element), the type stays unknown.

### Swift - The Existential Specializer

*When the callee is too big to inline, Swift splits it: a small thunk that opens the box and a generic body that takes `T: P`. Callers inline the thunk, and the box meets its pack.*

Conceptually, for a non-inlinable function with an existential parameter, the specializer produces:

```swift
// Before
func describe(_ s: any Shape) -> Double { /* big body using s */ }

// After: the original symbol becomes a thunk; the body moves into a generic function
func describe(_ s: any Shape) -> Double {          // thunk, small, inlinable inside the module
    return _describe_generic(s)                     // implicitly opens s: T := opened type of s
}
func _describe_generic<T: Shape>(_ s: T) -> Double { /* same big body, now generic over T */ }
```

Inside the optimizer the pipeline then runs:

```mermaid
flowchart TB
    A["describe(_: any Shape)<br/>called as describe(Circle(...))"] --> B["Existential specializer:<br/>thunk + generic body &lt;T: Shape&gt;"]
    B --> C["Inliner inlines the small thunk<br/>into the caller"]
    C --> D["Concrete existential peephole:<br/>open sees init_existential of Circle<br/>so T = Circle"]
    D --> E["Generic specializer:<br/>_describe_generic&lt;Circle&gt;"]
    E --> F["Devirtualizer: witness_method becomes<br/>function_ref Circle.area"]
    F --> G["Inline area; box and thunk are dead"]
```

The point of the split is that the generic body can be specialized per concrete type once, and shared by every call site that passes a `Circle`, instead of inlining a large function everywhere. The existential version still works for callers that pass a genuinely unknown type, because it is just the thunk calling the unspecialized generic body (which receives the opened metadata and witness table, as in [[Swift Witness Tables and Resilience]]).

Recent bug reports show the pass is live at `-O` and how subtle the thunk is: issue [#92982](https://github.com/swiftlang/swift/issues/92982) is titled "ExistentialSpecializer passes an owned opened existential to a callee with a @guaranteed result", fixed by a pull request titled "don't copy guaranteed class existential arguments in the thunk" ([#93023](https://github.com/swiftlang/swift/pull/93023)); issue [#93865](https://github.com/swiftlang/swift/issues/93865), tagged for Swift 6.4, reports an `-O` crash because the "ExistentialSpecializer adds a Copyable requirement to a ~Copyable associated type". Both come from the same root: the generic signature written for `T` has to restate every requirement of the existential exactly, including ownership conventions and the newer noncopyable features.

### Rust - dyn Calls Become Direct After Inlining

*rustc has no dedicated pass for this. It emits vtables as constant globals and marks vtable loads invariant, and LLVM's ordinary constant folding does the rest once inlining exposes the coercion.*

A Rust vtable is a constant global laid out as drop glue pointer, size, alignment, then one function pointer per method. rustc 1.97 emits, for `impl Shape for Sq`:

```llvm
@vtable.0 = private unnamed_addr constant <{ [24 x i8], ptr }> <{
    [24 x i8] c"\00\00\00\00\00\00\00\00\08\00\00\00\00\00\00\00\08\00\00\00\00\00\00\00",  ; no drop glue, size 8, align 8
    ptr @<dyn::Sq as dyn::Shape>::area }>                                                     ; method slot at offset 24
```

and a `dyn` call loads the slot with metadata saying the load never changes:

```llvm
%0 = getelementptr inbounds nuw i8, ptr %s.1, i64 24
%1 = load ptr, ptr %0, align 8, !invariant.load !3, !nonnull !3
%_2 = tail call noundef double %1(ptr noundef nonnull %s.0)
```

That comes straight from `load_vtable` in `rustc_codegen_ssa`, whose only comment on the point is "VTable loads are invariant." ([meth.rs](https://doc.rust-lang.org/stable/nightly-rustc/src/rustc_codegen_ssa/meth.rs.html)). When the vtable pointer `%s.1` becomes the constant `@vtable.0` after inlining, LLVM folds the load to `@...area`, the call becomes direct, and the inliner takes it. Compiled with `rustc -O` (rustc 1.97.0, LLVM 22.1.6, December 10, 2026):

```rust
#[inline] fn total_inl(s: &dyn Shape) -> f64 { s.area() * 2.0 }
#[inline(never)] pub fn total(s: &dyn Shape) -> f64 { s.area() * 2.0 }

pub fn caller_inl(x: f64) -> f64 { total_inl(&Sq(x)) }                  // mulsd; addsd; ret
pub fn caller_noinl(x: f64) -> f64 { total(&Sq(x)) }                    // lea .Lvtable.0; call total
pub fn boxed(x: f64) -> f64 { let b: Box<dyn Shape> = Box::new(Sq(x)); b.area() }
```

| Function | What survived at `-O` |
|---|---|
| `caller_inl` | `mulsd %xmm0,%xmm0; addsd %xmm0,%xmm0; ret`: fully devirtualized and inlined |
| `caller_noinl` | builds the fat pointer and calls `total`, which still does the indirect call |
| `boxed` | one `mulsd`, plus a call to the allocator-linking shim `__rust_no_alloc_shim_is_unstable_v2`; the heap allocation and free were removed and `area` inlined |

The `boxed` row shows the three goals at once: rustc marks its allocator calls so LLVM can treat them as an allocation and its matching free, so once the only use of the box is a folded load, the allocation is dead.

### Rust - Cloning a Function per Vtable

*When the callee is too big to inline, LLVM can still specialize it on the constant vtable, but in the default pipeline it didn't.*

For a loop that calls through `dyn`, compiled at `-C opt-level=3`:

```rust
#[inline(never)]
fn scaled(s: &dyn Shape, k: u32) -> f64 {
    let mut t = 0.0;
    for i in 0..k { t += s.area() * (i as f64).sqrt(); }
    t
}
pub fn use_sq(x: f64, k: u32) -> f64 { scaled(&Sq(x), k) }
pub fn use_c(x: f64, k: u32) -> f64 { scaled(&Circ(x), k) }
```

By default LLVM's argument promotion went halfway: since `scaled` is internal, it replaced the vtable parameter with the loaded method pointer, so the signature became `scaled(ptr %s.0, ptr %s.1.24.val, i32 %k)` and callers pass `@<Sq as Shape>::area` directly. The call inside the loop stayed indirect.

With `-C llvm-args=-force-specialization`, LLVM's function specialization cloned `scaled` once per constant argument, as `scaled.specialized.1` (for `Sq`) and `scaled.specialized.2` (for `Circ`), inlined `area`, hoisted `x * x` out of the loop as loop-invariant, and unrolled it:

```llvm
define internal fastcc double @scaled.specialized.1(double %s.0.0.val, i32 %k) {
  %_0.i = fmul double %s.0.0.val, %s.0.0.val        ; Sq::area, inlined and hoisted
  ...
  %5 = tail call double @llvm.sqrt.f64(double %_8)
  %_5 = fmul double %_0.i, %5
```

Timing both builds, summing 300 million iterations for each shape (three runs, Intel Xeon at 2.3 GHz, December 10, 2026): **1.45 to 1.58 s** with the default pipeline against **0.98 to 1.03 s** forced. The square root dominates the loop, so the gain is smaller than in the iterator benchmark, but the mechanism is the same as Swift's existential specializer: one clone per concrete type. The pass weighs "codesize and latency savings" against minimum thresholds set as percentages of the original function's size ([FunctionSpecialization.h](https://www.llvm.org/doxygen/FunctionSpecialization_8h_source.html)); in this test no clone was made until the flag forced one.

### C++ - Where std function Stops Being Transparent

*`std::function` erases a callable behind two function pointers and an optional heap allocation. Inlining can expose all three, but the compiler must then see through the small-buffer logic, the manager function and the allocation.*

libstdc++'s `std::function` stores the callable in a small internal buffer (or on the heap if it doesn't fit), plus an `_M_invoker` pointer used for calls and an `_M_manager` pointer used to copy and destroy. Raymond Chen describes the general small-buffer approach: small callables are "stored directly in the buffer, avoiding an extra allocation", and "If the callable is large, then a separate allocation is done" ([The Old New Thing, 2020](https://devblogs.microsoft.com/oldnewthing/20200514-00/?p=103749)). Five tests, `-O2 -std=c++20`, GCC 13.3 and Clang 18.1.3, both using libstdc++ 13 (December 10, 2026):

```cpp
// 1. lambda through std::function, built and called locally
int local_fn(int x) { std::function<int(int)> f = [](int v){ return v + 1; }; return f(x); }
// 2. capture of 24 bytes, which libstdc++ puts on the heap
double big_capture(double a, double b, double c) { std::function<double()> f = [a,b,c]{ return a+b+c; }; return f(); }
// 3. std::function passed by reference to a non-inlined function
__attribute__((noinline)) int apply(const std::function<int(int)>& f, int x) { return f(x); }
int passed(int x) { return apply([](int v){ return v + 1; }, x); }
// 4, 5. a virtual call on a local object and on a new'd object, for comparison
```

| Test | GCC 13 | Clang 18 |
|---|---|---|
| 1. small lambda, local | `lea 1(%rdi),%eax`: fully inlined | same |
| 2. heap capture, local | `operator new` kept; direct `call _M_invoke` and `call _M_manager`, not inlined (same at `-O3`) | `addsd; addsd; ret`: allocation removed, lambda inlined |
| 3. passed to non-inlined `apply` | invoker and manager stored, `apply` called, manager called indirectly to destroy | same |
| 4. virtual call, local `final` object | `mulsd; ret` | `mulsd; ret` |
| 5. virtual call, `new`/`delete` | `mulsd; ret` | `mulsd; ret` |

Two lessons. First, GCC did devirtualize test 2 (the calls are direct) but did not inline them, so the heap block stayed live; Clang's heap-allocation removal plus inlining finished the job. Second, in test 3 even the *destruction* stays an indirect call after `apply` returns, because `apply` received a reference and, as far as the caller can prove, could have reassigned the object (`const&` doesn't promise the referent is unchanged). No compiler specializes `apply` on the lambda here; the C++ way to get that is to make `apply` a template, which is [[Monomorphization]] by hand.

The standard library's answer is to offer lighter erasers. P0792's `std::function_ref` (C++26) is non-owning, never allocates and is effectively two pointers ([P0792R7](https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html)). It can also bind a function given as a template argument, through what was `std::nontype`: "This is only possible because f is a constant template parameter", so the stored thunk calls a known function ([P3774R0](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3774r0.html)). That is existential specialization done by the programmer at the type level.

### Go and .NET - Interface Boxes

*Managed compilers combine the same pieces: static devirtualization when the type is visible, a profile-guided guard when it isn't, and escape analysis to remove the box.*

**Go.** Converting a value to an interface may heap-allocate it. Go's compiler devirtualizes statically when the concrete type is visible after inlining. `go build -gcflags=-m` on Go 1.24.7 for this file reports:

```go
type Shape interface{ Area() float64 }
type Sq struct{ s float64 }
func (q Sq) Area() float64 { return q.s * q.s }

//go:noinline
func Total(s Shape) float64 { return s.Area() * 2 }
func local(x float64) float64 { var s Shape = Sq{x}; return s.Area() }
func main() { println(local(3), Total(Sq{2})) }
```

```text
./main.go:13:15: devirtualizing s.Area to Sq
./main.go:13:15: inlining call to Sq.Area
./main.go:12:18: Sq{...} does not escape
./main.go:16:41: Sq{...} escapes to heap
```

`local` loses both the box and the call; `Total(Sq{2})` keeps the interface, and because `Total` isn't inlined the `Sq` it receives escapes to the heap. With a profile, Go 1.21+ adds the guarded version, rewriting `i.Foo()` to `if c, ok := i.(Concrete); ok { c.Foo() } else { i.Foo() }` for the hottest callee, and the same for function values by comparing code pointers; "The primary benefit of this transformation is enabling inlining of the direct call" ([pgo.go](https://go.dev/src/cmd/compile/internal/devirtualize/pgo.go)). See [[Profile-Guided Optimization]].

**.NET.** Boxing a struct to `object` or an interface allocates. .NET 9's JIT "allocates unescaped boxes on the stack". In Microsoft's example, `Compare(3, 4)` with `object` parameters was inlined, the boxes were stack-allocated and then scalar-replaced, and since the JIT then knew `x.Equals(y)` compared 3 with 4, the method compiled to `mov eax, 100; ret` ([.NET 9 runtime](https://learn.microsoft.com/en-gb/dotnet/core/whats-new/dotnet-9/runtime)). .NET 10 extended escape analysis to delegates, turning a `Func<int,int>` call in a loop into `call rax` on a known address, and added devirtualization of array interface methods so `foreach` over an `IEnumerable<int>` that is really an array can inline ([.NET 10 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime)). That last change is the managed twin of the Swift peephole: the JIT knew the type behind the interface but lacked the rule to use it.

---

## ***Where It Is Now***

---

*As of December 2026, Swift has the only dedicated existential specializer among the compilers covered here; everyone else depends on inlining plus general constant propagation, and the active work is on edge cases and on making erasure cheaper by design.*

- **Swift 6.4 (September 2026).** The existential specializer runs at `-O` (a crash report tagged for 6.4 names it) and is still being hardened for newer language features: the 6.4 crash with `~Copyable` associated types ([#93865](https://github.com/swiftlang/swift/issues/93865)), ownership of guaranteed class existentials in the thunk ([#92982](https://github.com/swiftlang/swift/issues/92982), [#93023](https://github.com/swiftlang/swift/pull/93023)) and a `ConcreteExistentialInfo` crash with suppressed primary associated types ([#94052](https://github.com/swiftlang/swift/pull/94052)). Pull requests by Fabian Fett titled "Create specialized witness tables in normal Swift at -O" ([#93218](https://github.com/swiftlang/swift/pull/93218)) and "Specialize witness tables of nested existentials, generic requirements and proven class casts" ([#93963](https://github.com/swiftlang/swift/pull/93963)) extend specialization from functions to the tables themselves. That fits Embedded Swift, which has no unspecialized generics: in 2024 Slava Pestov argued existentials there need "in principle ... [no] more runtime support than vtable dispatch", with pre-specialized metadata records ([Swift Forums, June 2024](https://forums.swift.org/t/possibility-to-enable-any-in-embedded-swift/72535)), and Swift 6.4 made all `any` types available in Embedded Swift (see [[Swift Witness Tables and Resilience]]).
- **Rust (1.97, LLVM 22).** No dedicated pass; `dyn` calls are removed only by LLVM after inlining or, rarely, function specialization. Users still have to check by hand: an October 2026 forum post asked for "some sort of linter or other tooling that can show me when devirtualization has failed", and the best workaround offered was optimization remarks (`-C remark=all`) and looking for `CALL64m` indirect calls ([users.rust-lang.org](https://users.rust-lang.org/t/follow-up-tooling-to-detect-failed-devirtualization/142875)). The related `-Zvirtual-function-elimination` (fat LTO only) removes unused vtable entries rather than devirtualizing, and its documentation warns it "may remove vtable functions too eagerly" and "can lead to miscompilations" ([Unstable Book](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/virtual-function-elimination.html)).
- **C++.** C++26 has `std::function_ref`; libc++ was implementing it in May 2026 for libc++ 23, with `std::nontype` renamed `constant_arg` in that patch series ([libcxx-commits](https://lists.llvm.org/pipermail/libcxx-commits/2026-May/123718.html)). libstdc++ added C++26 `copyable_function` in May 2025, implemented "as specified in P2548R6", together with a change letting `move_only_function` wrap a `copyable_function` "without double indirection" ([libstdc++-cvs](https://gcc.gnu.org/pipermail/libstdc++-cvs/2025q2/043140.html)). Compilers themselves still don't special-case `std::function`.
- **Go and .NET.** Go PGO devirtualization has been default-on with a `default.pgo` since 1.21; most programs saw 2 to 7% from PGO as a whole ([Go 1.21](https://go.dev/doc/go1.21)). .NET 10 and 11 continue the "de-abstraction" plan; generic virtual method devirtualization in .NET 11 is covered in [[Virtual and Interface Dispatch]].

---

## ***Trade-offs & Open Problems***

---

*Every technique here trades code size for speed and depends on the optimizer seeing the box being built. The hard cases are boxes stored in memory, optionals, and libraries compiled separately.*

| Technique | Gains | Costs | Fails when |
|---|---|---|---|
| Local peephole (Swift SILCombiner, LLVM constant folding of invariant vtable loads) | Free once it fires; no code growth | Nothing | The box was filled on several paths or loaded from the heap |
| Clone per type (Swift existential specializer, LLVM function specialization) | Specializes large callees | One copy of the body per concrete type; a thunk | Too many types, or the pass declines (as in the Rust test here) |
| Guarded devirtualization (Go PGO, .NET, HotSpot) | Works when the type is only *likely* | A type check on every call; a profile to maintain | The site is megamorphic |
| Library redesign (`function_ref`, templates, `impl Trait`, `some P`) | No box at all | API churn; more [[Monomorphization]] | The type truly varies at run time |

**Open problems**

- **Boxes stored in data structures.** `[any Shape]`, `Vec<Box<dyn Shape>>` and `std::vector<std::function<...>>` lose the pack the moment the element is stored. Only whole-program type analysis or profiles can recover anything, and then only per site. The usual manual fix is an enum of known cases ([[Enum Dispatch]], [[Algebraic Data Type Representation]]).
- **Optionals and multiple packs.** Pestov's 2017 point still holds: a `nil` `any P?` has no type to bind, so the existential-to-generic rewrite needs a separate path.
- **Ownership and new type-system features.** The Swift 6.4 bug reports show every new feature (noncopyable types, borrow accessors, suppressed associated types) has to be threaded through the thunk's generic signature.
- **Visibility across modules.** Swift's library evolution and Rust's separate crates hide bodies, so the pack and the open rarely meet across a boundary without `@inlinable`, `#[inline]` or LTO ([[Linking and LTO]]).
- **Observability.** None of these compilers tells you, in plain terms, "this `dyn` call stayed dynamic". Optimization remarks exist but are noisy, which is what the 2026 Rust forum request was about.
- **Soundness of global assumptions.** Removing or devirtualizing based on "no other implementor exists" breaks if another crate or dynamic library adds one; Rust's virtual function elimination documents exactly such a miscompilation risk.

---

## ***Resources***

---

*Design discussions first, then compiler source and documentation, then the C++ library papers.*

**Swift**

- [Protocol Devirtualizer Pass thread (Nov 2017 to Jan 2018)](https://forums.swift.org/t/protocol-devirtualizer-pass/7153), and [Slava Pestov's design reply on swift-dev](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20171127/006060.html).
- Recent issues and pull requests on the existential specializer and witness table specialization: [#92982](https://github.com/swiftlang/swift/issues/92982), [#93023](https://github.com/swiftlang/swift/pull/93023), [#93865](https://github.com/swiftlang/swift/issues/93865), [#94052](https://github.com/swiftlang/swift/pull/94052), [#93218](https://github.com/swiftlang/swift/pull/93218), [#93963](https://github.com/swiftlang/swift/pull/93963).
- [Possibility to enable `any` in Embedded Swift (2024)](https://forums.swift.org/t/possibility-to-enable-any-in-embedded-swift/72535); [Relative Performance of Existential Any (2025)](https://forums.swift.org/t/relative-performance-of-existential-any/77299).

**Rust and LLVM**

- [`rustc_codegen_ssa::meth`](https://doc.rust-lang.org/stable/nightly-rustc/src/rustc_codegen_ssa/meth.rs.html) for vtable loads; [virtual function elimination](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/virtual-function-elimination.html).
- [LLVM FunctionSpecialization.h](https://www.llvm.org/doxygen/FunctionSpecialization_8h_source.html).
- [Tooling to detect failed devirtualization? (Oct 2026)](https://users.rust-lang.org/t/follow-up-tooling-to-detect-failed-devirtualization/142875).

**C++**

- [llvm-dev: Inline constant std::function parameter (2018)](https://lists.llvm.org/pipermail/llvm-dev/2018-May/123667.html); [Inside std::function, part 2](https://devblogs.microsoft.com/oldnewthing/20200514-00/?p=103749).
- [P0792R7 `function_ref`](https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html), [P3774R0](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3774r0.html), [libc++ `function_ref` patch (May 2026)](https://lists.llvm.org/pipermail/libcxx-commits/2026-May/123718.html), [libstdc++ `copyable_function` commit (May 2025)](https://gcc.gnu.org/pipermail/libstdc++-cvs/2025q2/043140.html).

**Go and .NET**

- [Go 1.21 release notes](https://go.dev/doc/go1.21), [devirtualize/pgo.go](https://go.dev/src/cmd/compile/internal/devirtualize/pgo.go), [devirtualize package docs](https://pkg.go.dev/cmd/compile/internal/devirtualize@go1.21.6).
- [.NET 9 runtime: object stack allocation for boxes](https://learn.microsoft.com/en-gb/dotnet/core/whats-new/dotnet-9/runtime), [.NET 10 runtime: escape analysis and array interface devirtualization](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime).

**Experiments in this note** were run on December 10, 2026 with rustc 1.97.0 (LLVM 22.1.6), GCC 13.3, Clang 18.1.3 with libstdc++ 13, and Go 1.24.7 on an Intel Xeon at 2.3 GHz. They show mechanism, not portable numbers. The Swift SIL snippets are simplified sketches of the instruction sequence, not compiler output (no Swift toolchain was available). The swiftlang GitHub issues and pull requests are cited by their titles; their pages could not be opened during this run because of a fetch limit, and the compiler source itself was not read.

---

## ***Related Notes***

---

*Where the box comes from, the dispatch it costs, and the other ways to make it disappear.*

- [[Opaque Result Types and Type Erasure]] — What existentials are, their layouts in Swift, Rust and C++, and a measurement of the cost this note tries to remove.
- [[Virtual and Interface Dispatch]] — Class devirtualization: class hierarchy analysis, LLVM whole-program devirtualization, guarded devirtualization in HotSpot and .NET.
- [[Swift Witness Tables and Resilience]] — Witness tables, existential containers and the generic specializer this pass hands off to.
- [[Monomorphization]] — Cloning per type for generics; existential specialization is the same move for erased types.
- [[Escape Analysis]] — Removing the box's allocation once nothing else uses it.
- [[Inline Caches and Code Patching]] — The run-time version of guessing the receiver's type.
- [[Profile-Guided Optimization]] — Where Go's and LLVM's guarded devirtualization gets its type profiles.
- [[ML Module Systems and Abstract Types]] — OCaml first-class modules and functors: packed modules are records of closures, and flambda inlining or MLton defunctorization removes the indirection.
- [[Closure Conversion and Defunctionalization]] — Closures behind `std::function` and `dyn Fn`, and defunctionalization as the closed-world alternative.
- [[Algebraic Data Type Representation]] — An enum of known cases instead of a trait object.
- [[Linking and LTO]] — Seeing across modules so the pack and the open can meet.
- [[Function Specialization]] — The LLVM and GCC cloning passes in general, and why `scaled` falls under LLVM's 500-unit size gate.
- [[Closed-World AOT Compilation]] — Whole-program assumptions that make single-implementor devirtualization safe.
- [[Inlining]] — The inliner that usually finishes the job once a call through a witness table or vtable becomes direct.
- [[Enum Dispatch]] — The manual fix for stored boxes: an enum of the known types whose `match` arms inline.
- [[Async Functions Through Trait Objects]] — Boxed futures behind `dyn`, the case where the erased type comes with a heap allocation per call.
