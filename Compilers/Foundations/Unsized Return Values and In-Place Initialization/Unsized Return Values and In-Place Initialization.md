---
tags:
  - compilers
  - foundations
  - calling-conventions
  - copy-elision
  - in-place-initialization
  - unsized-types
  - rust
  - cpp
  - swift
  - ada
  - linux-kernel
status: complete
sources:
  - https://llvm.org/docs/LangRef.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2016/p0135r1.html
  - https://devblogs.microsoft.com/cppblog/guaranteed-copy-elision-does-not-elide-copies/
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2025r2.html
  - https://lists.isocpp.org/std-proposals/2026/02/17022.php
  - https://rust-lang.github.io/rfcs/1909-unsized-rvalues.html
  - https://doc.rust-lang.org/unstable-book/language-features/unsized-locals.html
  - https://github.com/rust-lang/rust/issues/111942
  - https://github.com/rust-lang/rust/pull/142911
  - https://poignardazur.github.io/2022/02/23/rust-unsized-vars-analysis
  - https://github.com/rust-lang/rfcs/pull/2884
  - https://internals.rust-lang.org/t/update-on-the-placement-by-return-rfc/12415
  - https://internals.rust-lang.org/t/removal-of-all-unstable-placement-features/7223
  - https://bennolossin.github.io/blog/return-value-optimization/placement-by-return.html
  - https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/
  - https://ryhl.io/blog/in-place-initialization/
  - https://rust-lang.github.io/beyond-refs/in-place-init.html
  - https://rust-lang.github.io/beyond-refs/init-exprs-original.html
  - https://blog.yoshuawuyts.com/placing-functions/
  - https://goals.rust-lang.org/2026/in-place-init.html
  - https://goals.rust-lang.org/2026/afidt-box.html
  - https://blog.rust-lang.org/2026/05/18/project-goals-2026-04/
  - https://blog.rust-lang.org/inside-rust/2026/07/31/all-hands-2026-retrospective/
  - https://lwn.net/Articles/1098617/
  - https://nadrieril.github.io/rust-via-desugarings/features/phased-initialization.html
  - https://kernel.org/doc/rustdoc/latest/pin_init/index.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/nrvo.rs.html
  - https://doc.rust-lang.org/beta/nightly-rustc/src/rustc_mir_transform/dest_prop.rs.html
  - https://github.com/apple/swift/blob/stdlib-default-RangeReplaceableCollection.SubSequence-3.0/docs/CallingConvention.rst
  - https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Who Owns the Return Slot|Who Owns the Return Slot]]
    - [[#Three Kinds of Not Knowing the Size|Three Kinds of Not Knowing the Size]]
    - [[#Elision Versus Emplacement|Elision Versus Emplacement]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Hidden Return Pointer|The Hidden Return Pointer]]
    - [[#C++17 - Prvalues That Never Become Temporaries|C++17 - Prvalues That Never Become Temporaries]]
    - [[#Rust Today - Box new Builds on the Stack|Rust Today - Box new Builds on the Stack]]
    - [[#Unsized Locals and Parameters|Unsized Locals and Parameters]]
    - [[#Two-Phase Returns - Ask the Size, Then Write|Two-Phase Returns - Ask the Size, Then Write]]
    - [[#Initializers as Values - pin-init and Init Expressions|Initializers as Values - pin-init and Init Expressions]]
    - [[#Placing Functions and the box Operator|Placing Functions and the box Operator]]
    - [[#Swift and Ada - Runtime Sizes the Caller Can Learn|Swift and Ada - Runtime Sizes the Caller Can Learn]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A function's result has to land somewhere, and by default the caller picks that place before the call, which only works when the caller knows the result's size. Everything in this note is a way around one of two limits: the caller doesn't know the size, or the value can't be built anywhere except its final address.*

- **The ordinary convention.** For a large result, the caller reserves space and passes its address as a hidden first argument. LLVM calls this pointer `sret`: "the address of a structure that is the return value" ([LangRef](https://llvm.org/docs/LangRef.html)). See [[Calling Conventions and ABIs]].
- **Copy elision** decides whether the callee builds its value straight into that slot or builds it somewhere else and copies it. C++17 made this guaranteed for prvalues ("deferred temporary materialization"); a returned *named* variable is still only optimized, never guaranteed.
- **Emplacement** goes further: the slot is chosen *after* the caller sees the value's needs, so a large or pinned value goes straight into a heap box, an arena or a kernel object. Rust's `Box::new(make())` doesn't do this today; it builds the value on the stack first. A 16 MiB array overflows the stack even with `-O` in the demo below.
- **Unsized returns** are the hard case: through `dyn Trait` the caller can't know the size until it asks. The working design is two phases: ask for a `Layout`, allocate, then let the callee write. That's exactly what `async fn` in `dyn Trait` needs, because the future's size is hidden behind the vtable ([[Async Functions Through Trait Objects]]).
- **Late 2026:** Rust removed its old unsized locals feature in 1.89, keeps only an internal by-value parameter form, and is running a 2026–2028 project goal to pick an in-place initialization design; the Linux kernel's **pin-init** library is the working model everyone compares against. C++ still hasn't guaranteed NRVO (P2025 is unadopted).

---

## ***The Problem***

---

*Moving a value is a `memcpy` in Rust and a constructor call in C++. Both are cheap until the value is huge, address-sensitive, or of a size only known at run time.*

Four situations break "build it, then move it":

| Situation | Why moving fails | Example |
|---|---|---|
| **Too big for the stack** | The temporary must fit in the current stack frame before it's copied out | `Box::new([0u8; 16 << 20])` overflows an 8 MiB thread stack |
| **Address-sensitive** | Pointers into the value break when it moves | Kernel mutexes and wait queues embed list pointers to themselves ([[Rust in the Linux Kernel]]) |
| **Not movable at all** | The type forbids copy and move | C++ `std::mutex`, any type with deleted move constructor |
| **Size unknown to the caller** | The caller can't reserve the return slot | `<dyn Trait>::method()` returning an `impl Trait` or a future |

The first three are about *where* the value is built. The last is about whether the caller can even prepare the place. Alice Ryhl's 2025 write-up lists all four as one problem with one fix: give the callee the destination ([Ryhl, 2025](https://ryhl.io/blog/in-place-initialization/)). LWN's report from Kangrejos 2026 states the first case plainly: "Currently, all structures in Rust are allocated on the stack, even if they are then immediately moved into the heap", which hurts most in the kernel's small stacks ([LWN, Oct 8 2026](https://lwn.net/Articles/1098617/)).

---

## ***Foundations***

---

*Three ideas make the rest readable: the return slot belongs to the caller, "unsized" means different things in different languages, and eliding a copy is weaker than choosing the destination.*

### Who Owns the Return Slot

*In every mainstream ABI the caller allocates the result's memory, so the result's size must be known at the call site. This is the root constraint.*

A call has a fixed protocol: the caller sets up arguments, reserves the return slot, jumps, and the callee fills the slot. Small results come back in registers; larger ones go through memory at an address the caller supplies ([[Calling Conventions and ABIs]]). The callee *can't* allocate the slot in the caller's frame, because the caller's frame is already laid out when the call begins. RFC 1909 says this directly when it refuses unsized function results: implementing them "would require the *called function* to do the alloca" in the caller's stack frame ([RFC 1909](https://rust-lang.github.io/rfcs/1909-unsized-rvalues.html)).

So every design in this note does one of three things:

1. **Make the size knowable before the call** (C++ value types, Swift metadata, Rust's vtable size).
2. **Let the callee allocate somewhere that isn't the caller's frame** (heap, Ada's secondary stack, a callback the caller passes in).
3. **Split the call into two calls**: one that reports the size, one that writes.

### Three Kinds of Not Knowing the Size

*"Unsized" in Rust, "address-only" in Swift and "unconstrained" in Ada are different promises about when the size becomes known.*

| Kind | Known at compile time? | Known before the call at run time? | Examples |
|---|---|---|---|
| **Statically sized** | Yes | Yes | `[u8; 4096]`, a C struct |
| **Dynamically sized, size findable first** | No | Yes, from metadata | Swift generic or resilient `T` (value witness table), Rust `dyn Trait` once you hold the vtable |
| **Size decided by the callee's work** | No | No | Ada function returning an unconstrained `String`; a Rust closure-returning function whose concrete type depends on a runtime branch |

Rust's `?Sized` types (`[T]`, `str`, `dyn Trait`) are the second kind when you hold a pointer: the pointer's metadata (a length or a vtable) gives the size. They are a problem only as *values*: locals, by-value arguments and returns. Swift's generics and resilient types are also the second kind, which is why Swift never needed unsized returns: the caller reads the size from the type's value witness table and allocates ([[Swift Witness Tables and Resilience]]).

### Elision Versus Emplacement

*Elision removes a copy the language would otherwise perform. Emplacement lets code pick the final destination and run the constructor there. They overlap but aren't the same.*

- **Copy elision / RVO / NRVO**: the return slot is fixed by the caller; the optimization is only about whether the callee builds directly into it. Rust's MIR passes and LLVM do this opportunistically; C++17 guarantees it for prvalues only.
- **Emplacement**: the *container* decides where the value goes (a fresh `Box`, a `Vec` slot, an `Arc`, a kernel object), and the construction runs at that address. C++'s `emplace_back` does this by forwarding constructor arguments; Rust has no general mechanism yet, which is what the in-place initialization goal is about.
- **Destination-passing style** is the compilation strategy underneath both: every expression receives the address to write to ([[Destination-Passing Style]], [[Tail Recursion Modulo Cons]]).

A useful one-line test: elision answers "was a copy made?"; emplacement answers "who chose the address, and when?".

---

## ***How We Got Here***

---

*Ada solved returning values of unknown size in the 1980s with a second stack; C++ spent 20 years turning an optional optimization into a rule; Rust tried placement syntax, removed it, and is now designing from the kernel's library outward.*

```mermaid
timeline
    title Returning values without moving them
    1983 : Ada allows functions to return unconstrained types (GNAT later uses a per-task secondary stack)
    1998 : C++98 permits, but doesn't require, copy elision (RVO, NRVO)
    2011 : C++11 move semantics and emplace_back
    2016 : P0135R1 adopted for C++17, guaranteed elision for prvalues
    2017 : Rust RFC 1909 unsized rvalues (locals and parameters, not returns)
    2018 : Rust removes unstable placement-in syntax (April)
    2020 : RFC 2884 placement by return proposed, stalls
    2021 : P2025R2 guaranteed NRVO, not adopted
    2023 : Linux 6.4 ships Rust pin-init
    2025 : Box box box, init expressions, placing functions; unsized_locals removed in Rust 1.89
    2026 : In-place init goal 2026 to 2028; dyn_box goal; All Hands workshop in Utrecht
```

- **Ada's secondary stack.** Ada lets functions return values of unconstrained types, such as a `String` whose length the callee decides. The caller "can't know the size of such a return value at the call site", so GNAT gives each task "a separate secondary stack that objects of unconstrained types are returned on" ([GNAT User's Guide](https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html)). It's design 2 above, and it's still the most complete production answer.
- **C++: from permission to rule.** C++98 *allowed* compilers to skip the copy when returning a temporary or a local. Richard Smith's P0135R1 (June 2016) changed what a prvalue *is*: "The materialization of a temporary object is generally delayed as long as possible", so a prvalue initializing an object of the same class initializes the destination directly ([P0135R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2016/p0135r1.html)). Sy Brand's 2018 post argued the right name is "deferred temporary materialization", because "the new rules do not guarantee copy elision"; they just stop the copy from ever being requested ([Microsoft C++ blog](https://devblogs.microsoft.com/cppblog/guaranteed-copy-elision-does-not-elide-copies/)). Anton Zhilin's P2025R2 (March 2021) proposed guaranteed NRVO: "Copy elision is guaranteed for `return x;` if every `return` 'seen' by `x` is `return x;`" ([P2025R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2025r2.html)). It never made it into the standard.
- **Rust's first try, removed.** Rust had unstable placement syntax (`place <- value`) and `box` expressions. In April 2018 the placement features were removed and their RFCs unaccepted (PR #48333), leaving only `box` syntax for internal use ([internals, Apr 3 2018](https://internals.rust-lang.org/t/removal-of-all-unstable-placement-features/7223)).
- **RFC 1909 (Feb 2017)** allowed unsized locals and by-value unsized parameters, and explicitly kept function results sized ([RFC 1909](https://rust-lang.github.io/rfcs/1909-unsized-rvalues.html)).
- **RFC 2884, "Placement by return" (Jan 2020).** Olivier Faure (PoignardAzur), building on notriddle's earlier work, proposed guaranteed return-value placement plus unsized returns via a two-phase protocol ([RFC PR #2884](https://github.com/rust-lang/rfcs/pull/2884)). By May 2020 it had "still hasn't seen official activity" ([internals](https://internals.rust-lang.org/t/update-on-the-placement-by-return-rfc/12415)). In 2022 its author wrote "In retrospect, the RFC was probably too ambitious given the current state of the compiler" ([Faure, 2022](https://poignardazur.github.io/2022/02/23/rust-unsized-vars-analysis)).
- **Kernel pin-init (2023).** Benno Lossin's library let Rust for Linux build mutexes and wait queues directly in place, and became the de facto design reference ([[Rust in the Linux Kernel]]).
- **2025, the year of proposals.** Niko Matsakis's "Box box box" (March 24) proposed `.box` and unsized `dyn Future` results ([babysteps](https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/)); Alice Ryhl's in-place initialization post (June 7) proposed `Init`/`PinInit` traits and `init` expressions ([Ryhl](https://ryhl.io/blog/in-place-initialization/)); Yosh Wuyts's "Placing Functions" (July 8) proposed constructing the return value in the caller's frame ([Wuyts](https://blog.yoshuawuyts.com/placing-functions/)). The in-place initialization project goal opened for 2025H2.

---

## ***How It Works***

---

*From the ABI up: the hidden pointer, what C++ guarantees, what Rust does today, why unsized locals failed, and the four designs competing to replace them.*

### The Hidden Return Pointer

*Every design here is a variation on one convention: the caller passes the destination address. Seeing it in IR makes the rest concrete.*

A C function returning a 64-byte struct, compiled with `clang -O1 --target=x86_64-linux-gnu -emit-llvm` (Clang 18, run December 11, 2026):

```c
struct Big { long a[8]; };
struct Big make(long x) { struct Big b; for (int i=0;i<8;i++) b.a[i]=x+i; return b; }
```

```llvm
define dso_local void @make(ptr dead_on_unwind noalias nocapture writable writeonly
                            sret(%struct.Big) align 8 %0, i64 noundef %1)
```

The function returns `void`; the result goes through `%0`. In the assembly, `make` stores straight into `(%rdi)` and returns that pointer in `%rax`: the local `b` never exists separately, which is NRVO done by the optimizer. Rust emits the same shape for `fn make(x: u64) -> Big` (rustc 1.97, `-C opt-level=1`):

```llvm
define void @make(ptr dead_on_unwind noalias noundef writable writeonly sret([64 x i8])
                  align 8 captures(none) dereferenceable(64) initializes((0, 64)) %_0, i64 noundef %x)
```

`initializes((0, 64))` tells LLVM the callee writes every byte, so the caller needn't. Notice the slot has a *static* size in both: the caller allocated `[64 x i8]`. There's no IR spelling for "a slot whose size the callee chooses".

### C++17 - Prvalues That Never Become Temporaries

*C++17 guarantees that returning a prvalue builds directly in the caller's object, even for types that can't move. Returning a named local is still not guaranteed.*

```cpp
#include <mutex>
struct Locked { std::mutex m; int v; };          // std::mutex: no copy, no move
Locked make() { return Locked{{}, 42}; }          // prvalue: fine in C++17
Locked make_named(bool b) {
    Locked x{{}, 1};
    if (b) return x;                              // NRVO: allowed, never required
    return Locked{{}, 2};
}
```

With g++ 13.3 (run December 11, 2026):

| Standard | `make()` | `make_named()` |
|---|---|---|
| `-std=c++14` | error: use of deleted function `Locked::Locked(Locked&&)` | same error |
| `-std=c++17` | compiles | error at `return x;`: use of deleted function `Locked::Locked(Locked&&)` |

`make()` works because, under P0135R1, `Locked{{}, 42}` is a recipe, not an object; it materializes only once it reaches the caller's variable. `make_named` fails because `x` *is* an object, and returning it needs a move constructor to exist even when the compiler would elide the move. P2025 would guarantee NRVO only if every `return` in `x`'s scope were `return x;`. Here `return Locked{{}, 2};` sits in that scope, so even P2025 would reject this function; drop that second return and P2025 would accept it. A February 2026 std-proposals thread was still debating guaranteed NRVO; Brian Bi noted that using P2025 wrongly "simply causes either an extra move or a compilation error", while "the bulk of the complexity is on the specification and implementation side" ([std-proposals, Feb 9 2026](https://lists.isocpp.org/std-proposals/2026/02/17022.php)).

C++ emplacement (`v.emplace_back(args...)`, `std::optional::emplace`) works because constructors are a separate language entity: the container allocates, then calls the constructor on that address with forwarded arguments. Rust has no constructors, only functions returning `Self`, so it can't borrow that trick directly.

### Rust Today - Box new Builds on the Stack

*`Box::new(make())` evaluates `make()` before `Box::new` runs, so the value needs a stack home first. The optimizer usually removes the copy but can't remove the stack reservation, and nothing guarantees either.*

```rust
const N: usize = 16 * 1024 * 1024; // 16 MiB, bigger than the default 8 MiB main stack
#[inline(never)]
fn make() -> [u8; N] { [7u8; N] }
#[inline(never)]
fn via_new() -> Box<[u8; N]> { Box::new(make()) }           // built in a stack temporary, then moved
#[inline(never)]
fn via_uninit() -> Box<[u8; N]> {
    let mut u = Box::<[u8; N]>::new_uninit();                // allocate first ...
    unsafe { u.as_mut_ptr().cast::<u8>().write_bytes(7, N); u.assume_init() } // ... then write in place
}
```

Results with rustc 1.97.0 on Linux x86-64, 8 MiB stack (run December 11, 2026):

| Build | `via_new` | `via_uninit` |
|---|---|---|
| `-C opt-level=0` | `thread 'main' has overflowed its stack` | `ok 7` |
| `-C opt-level=3` | `thread 'main' has overflowed its stack` | `ok 7` |

The order of evaluation is the problem: `make()` must return into a slot before `Box::new` can allocate, so the slot is on the stack. The workaround is to allocate uninitialized memory first and write into it, which needs `unsafe` and only works when you can write the value field by field. That's the gap pin-init and the language proposals fill.

Rust does try to remove the copies it can:

- **`RenameReturnPlace`** (MIR "NRVO") renames a local that is always copied into the return place `_0` to `_0` itself. Its doc says it lets LLVM do what is "guaranteed in C++". It's currently gated behind `-Zunsound-mir-opts`, marked "unsound: #111005" ([nrvo.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/nrvo.rs.html)).
- **Destination propagation** generalizes it: find `dest = src;`, merge their storage, delete the copy; it runs only at MIR opt level 2 and above ([dest_prop.rs](https://doc.rust-lang.org/beta/nightly-rustc/src/rustc_mir_transform/dest_prop.rs.html)).

Both are optimizations, so `unsafe` code can't rely on them for address stability, and neither changes evaluation order. Benno Lossin makes the point that lints and optimizations can't give "`unsafe` code guarantees" ([Lossin](https://bennolossin.github.io/blog/return-value-optimization/placement-by-return.html)).

### Unsized Locals and Parameters

*RFC 1909 let unsized values live in locals via `alloca`. It was never fully implemented, the stack behaviour was implicit and dangerous, and in 2025 the locals half was removed.*

RFC 1909's design: "When first assigning to an unsized local, a stack allocation is made with the correct size"; unsized arguments are passed "as if a `&move` pointer was passed" ([RFC 1909](https://rust-lang.github.io/rfcs/1909-unsized-rvalues.html)). It also gave `let x = [0u8; n];` type `[u8]` when `n` is a runtime variable: Rust's take on C99 VLAs.

The trouble is that each `alloca` lives until the function returns. In a loop that executes $k$ times with sizes $s_1, \dots, s_k$, peak stack use is

$$\text{stack}_{\text{peak}} = \text{frame}_{\text{static}} + \sum_{i=1}^{k} s_i$$

*In plain English: stack use grows with every iteration, not with the largest one, because nothing frees the earlier allocations.* (C VLAs avoid this with `stacksave`/`stackrestore` per block; see [[Dynamic Stack Allocation and Stack Probes]].) Faure measured it: "the compiler simply extends the stack frame every time it encounters an unsized assignment", and "repeatedly using it is a sure way to get a stack overflow" ([Faure, 2022](https://poignardazur.github.io/2022/02/23/rust-unsized-vars-analysis)).

On today's nightly (rustc 1.102.0-nightly, December 10, 2026):

```text
error[E0557]: feature has been removed
 --> a.rs:1:12
  |
1 | #![feature(unsized_locals)]
  |            ^^^^^^^^^^^^^^ feature has been removed
  |
  = note: removed in 1.89.0
  = note: removed due to implementation concerns; see https://github.com/rust-lang/rust/issues/111942
```

The parameter half survives as `unsized_fn_params`, now an internal feature ("using it is strongly discouraged"), because the standard library needs it for `Box<dyn FnOnce()>` to be callable: calling the box moves the closure out by value, and the closure's type is unsized behind the box. The follow-up "Remove support for dynamic allocas" PR made rustc reject unsized *temporaries* such as `{ *foo() }` that would otherwise compile and overflow the stack ([PR #142911](https://github.com/rust-lang/rust/pull/142911)). With that feature, this compiles and runs on nightly:

```rust
#![feature(unsized_fn_params)]
fn take(s: [u8]) -> usize { s.len() }               // [u8] passed by value (really by pointer)
fn main() {
    let b: Box<[u8]> = vec![1u8, 2, 3].into_boxed_slice();
    println!("{}", take(*b));                         // 3
    let f: Box<dyn FnOnce() -> i32> = Box::new(|| 7);
    println!("{}", f());                              // 7
}
```

Unsized *parameters* are easy because the caller already holds the value somewhere; it passes a pointer and promises not to use it again. Unsized *returns* are hard because nobody holds the value yet.

### Two-Phase Returns - Ask the Size, Then Write

*To return a value whose size only the callee knows, split the callee: one step reports a `Layout`, the caller allocates wherever it likes, a second step writes and returns the pointer metadata.*

RFC 2884's protocol, as Nadrieril summarized it in review, makes the function return a state object with a `layout()` method and a `finish()` method that initializes the caller's memory ([RFC PR #2884](https://github.com/rust-lang/rfcs/pull/2884)). For a `dyn` call there's a shortcut Faure proposed in 2022: if the concrete type is fixed per vtable, store its size in the vtable and the caller can look it up *before* the call, with no function splitting ([Faure, 2022](https://poignardazur.github.io/2022/02/23/rust-unsized-vars-analysis)). That's what Ryhl's init-expressions design does for trait methods: "The vtable carries the concrete return type's `Layout` and a function that writes the value into a caller-provided pointer and returns the metadata for the wide pointer" ([init expressions](https://rust-lang.github.io/beyond-refs/init-exprs-original.html)).

```mermaid
sequenceDiagram
    participant C as Caller
    participant V as vtable of dyn Factory
    participant K as Concrete impl
    C->>V: layout()
    V-->>C: Layout { size: 512, align: 8 }
    Note over C: choose storage: heap, arena,<br/>inline buffer, kernel object
    C->>V: make_into(slot)
    V->>K: write value at slot
    K-->>C: *mut dyn Shape (slot + vtable)
```

You can hand-write that protocol on stable Rust today. The compiler-generated version would produce this trait automatically for a method returning `impl Shape`:

```rust
use std::alloc::{alloc, Layout};

trait Shape { fn area(&self) -> f64; }
struct Circle { r: f64 }
impl Shape for Circle { fn area(&self) -> f64 { 3.14159 * self.r * self.r } }

/// What a compiler-generated "unsized return" could look like:
/// the vtable carries the result's layout plus a function that writes it.
trait ShapeFactory {
    fn layout(&self) -> Layout;
    /// Safety: `slot` must be valid for `self.layout()`.
    unsafe fn make_into(&self, slot: *mut u8) -> *mut dyn Shape;
}
struct CircleF(f64);
impl ShapeFactory for CircleF {
    fn layout(&self) -> Layout { Layout::new::<Circle>() }
    unsafe fn make_into(&self, slot: *mut u8) -> *mut dyn Shape {
        let p = slot.cast::<Circle>();
        unsafe { p.write(Circle { r: self.0 }) };
        p                                          // unsizing coercion adds the vtable
    }
}

/// Caller choice 1: the heap.
fn on_heap(f: &dyn ShapeFactory) -> Box<dyn Shape> {
    let l = f.layout();                            // phase 1: ask for the size
    unsafe {
        let mem = alloc(l);                        // caller allocates
        assert!(!mem.is_null());
        Box::from_raw(f.make_into(mem))            // phase 2: callee writes in place
    }
}
```

The full test file adds a 512-byte `Poly` shape and a second caller that uses a 64-byte inline buffer when the layout fits and falls back to the heap otherwise. Output (rustc 1.97.0 `-O`, December 11, 2026):

```text
size   8: heap area 3.14, inline-or-heap area 3.14
size 512: heap area 32.00, inline-or-heap area 32.00
```

Two things the compiler must add that this sketch fakes: it must generate the factory from an ordinary `fn make(&self) -> impl Shape`, and it must handle the case where the size depends on the callee's *work*, not its type (Ada's `String`). The vtable shortcut covers the first case only; the second needs either a real split function (RFC 2884's harder half) or a callee-side allocator (the `.box` callback below).

### Initializers as Values - pin-init and Init Expressions

*Instead of returning a value, return a description of how to build one at an address. The caller supplies the address. This works today in a library and is the strongest candidate for language support.*

The kernel's pin-init library defines two traits: `Init<T, E>` ("An initializer for `T`") and `PinInit<T, E>` ("A pin-initializer for the type `T`"), plus smart pointers that know how to run them ([pin-init docs](https://kernel.org/doc/rustdoc/latest/pin_init/index.html)):

```rust
#[pin_data]
struct Foo {
    #[pin]
    a: CMutex<usize>,
    b: u32,
}

let foo = pin_init!(Foo {
    a <- CMutex::new(42),     // `<-`: run a nested initializer in place
    b: 24,                    // `:`: ordinary value, moved in
});
let foo: Result<Pin<Box<Foo>>, AllocError> = Box::pin_init(foo);
```

`CMutex::new(42)` doesn't return a mutex; it returns an `impl PinInit<CMutex<usize>>`. `Box::pin_init` allocates, then runs the initializer on the allocation, so the mutex is born at its final address. `stack_pin_init!` does the same into a stack slot. The low-level contract for a hand-written initializer, `pin_init_from_closure`, has three rules: on `Ok(())` the slot holds a valid `T`; on `Err` the caller may free the slot, so the closure must undo partial work; and the slot stays pinned until dropped.

Ryhl's init-expressions proposal turns this into syntax. `init MyStruct { ... }` builds an initializer field by field (later fields can refer to earlier ones), `init [i; 1_000_000]` builds an array in place, and a `_:` entry runs a fallible step between fields ([init expressions](https://rust-lang.github.io/beyond-refs/init-exprs-original.html)). The reference-level trait carries what unsized returns need:

| Piece | Purpose |
|---|---|
| `unsafe trait PinInit<T: ?Sized + Pointee>` | `T` may be unsized |
| `fn layout(&self)` | How much memory the caller must provide |
| `unsafe fn init(self, slot: *mut ()) -> Result<T::Metadata, Self::Error>` | Write at the slot; hand back the length or vtable so the caller can build a wide pointer |
| `unsafe trait Init<T>: PinInit<T> {}` | Marker: this value doesn't rely on being pinned |

Async in `dyn` then falls out: calling `value.call()` through `dyn Trait` returns an initializer for `dyn Future`, and the caller writes `Box::pinit(value.call()).await` or keeps it on the stack. The trade-off Ryhl names is that `dyn MyTrait` no longer implements `MyTrait`, since its methods return initializers, not values ([Ryhl, 2025](https://ryhl.io/blog/in-place-initialization/)).

### Placing Functions and the box Operator

*Two other designs keep ordinary function syntax and change the calling convention: placing functions guarantee the return slot is the final address; `.box` lets the callee allocate on the caller's behalf.*

**Placing functions** (Wuyts, 2025). A `#[placing]` function constructs its return value in the caller's frame, and the address is stable from that moment. The prototype crate desugars the type into a `#[repr(transparent)]` wrapper around `MaybeUninit<Inner>` and splits the constructor into `new_uninit()` and `new_init(&mut self, ...)`, which the caller must call in order, once each. Wuyts frames placement as an effect "between `const` and `async`": it changes codegen without a new observable type, and he notes that the x86 SysV ABI already passes a hidden pointer for MEMORY-class returns ([Wuyts](https://blog.yoshuawuyts.com/placing-functions/)). This is the C++17 model made explicit and opt-in, and like C++17 it can't return unsized values by itself.

**`.box`** (Matsakis, 2025). Postfix `.box` on an expression allocates first and evaluates in place: `[0_u32; 1024].box` never touches the stack. For unsized returns the proposal is a calling-convention change: when an unsized-returning call appears under `.box`, the callee gets an allocation callback ("passing a callback that performs the allocation, with `malloc` as the most common case") and creates the `Box` itself. The ABI "can (and should) remain unstable" ([babysteps](https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/)). The callback route handles sizes decided by the callee's work, which the vtable route can't.

| Design | Who picks the address | Unsized returns? | Pinned values? | Status, Dec 2026 |
|---|---|---|---|---|
| C++17 prvalue elision | Caller (fixed slot) | No | Yes (non-movable OK) | Standard |
| `MaybeUninit` by hand | Caller | No | Yes, with `unsafe` | Stable Rust |
| pin-init library | Caller (smart pointer) | No (sized only) | Yes | In Linux and on crates.io |
| Init expressions | Caller | Yes, via `layout()` | Yes, `PinInit` | Design proposal |
| Placing functions | Caller's frame | No | Yes | Prototype crate |
| `.box` / `dyn_box!` | Callee via allocator | Yes | `Box` only | `dyn_box!` goal, nightly plan |
| RFC 2884 two-phase | Caller | Yes | Partly | Stalled since 2020 |
| Ada secondary stack | Runtime (second stack) | Yes | N/A | Production since the 1980s |

### Swift and Ada - Runtime Sizes the Caller Can Learn

*Swift and Ada show the two production answers: learn the size before the call from metadata, or return onto a separate stack the callee can grow.*

**Swift.** A Swift type whose layout isn't static, because it's generic or resilient, is *address-only*: "Some types must be treated as address-only because their layout is not known statically", including resilient value types, whose layout "may change in a later release". Their results are "simply added as pointer parameters" ([CallingConvention.rst](https://github.com/apple/swift/blob/stdlib-default-RangeReplaceableCollection.SubSequence-3.0/docs/CallingConvention.rst)). The caller can allocate that buffer because every type's value witness table records its size and alignment ([[Swift Witness Tables and Resilience]]). Swift has no `dyn`-style unsized values: existentials (`any P`) are a fixed-size box with inline storage for small values, so the size problem never reaches the return slot ([[Opaque Result Types and Type Erasure]]).

**Ada.** GNAT returns unconstrained results on the secondary stack. On full runtimes it grows dynamically from the heap; on embedded runtimes it's fixed at build time and overflow raises `Storage_Error`; `pragma Restrictions (No_Secondary_Stack)` turns every such call into a compile-time error ([GNAT User's Guide](https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html)). It's a second region allocator with LIFO discipline, the idea [[Region-Based Memory Management]] generalizes.

---

## ***Where It Is Now***

---

*As of December 2026: C++ has elision for prvalues only; Rust has a library solution in the kernel, a removed feature, an internal one, and two accepted project goals still in the design phase.*

- **Rust in-place initialization goal.** Accepted for 2026–2028, champion Alice Ryhl, task owners Benno Lossin, Alice Ryhl, Ding Xiang Fei and Yoshua Wuyts. The deliverable is a *design-space* RFC: "The goal of this RFC is to describe the design space and the tradeoffs of different solutions", which may, but need not, recommend one. 2026 work items: prepare that RFC, organize an All-Hands workshop, and a lang experiment on phased initialization of locals ([goal page](https://goals.rust-lang.org/2026/in-place-init.html)). The previous period produced "more than 60 Zulip threads". The design-axioms page lists four approaches: init expressions, out pointers, placing, and guaranteed value emplacement ([beyond-refs](https://rust-lang.github.io/beyond-refs/in-place-init.html)).
- **Phased initialization** lets you declare `let x: (u32, u32);` and assign `x.0`, then `x.1`, with drop handling only the fields already written ([Nadrieril's desugarings](https://nadrieril.github.io/rust-via-desugarings/features/phased-initialization.html)). It's the local-variable half of what `init` expressions do for return values.
- **All Hands, May 2026, Utrecht.** In-place initialization and field projections were among the discussed topics; the retrospective gives no decisions ([retrospective, Jul 31 2026](https://blog.rust-lang.org/inside-rust/2026/07/31/all-hands-2026-retrospective/)). The April 2026 goal update: "The design space is complex and the team hopes that discussing it in person will help move it forward" ([goals update](https://blog.rust-lang.org/2026/05/18/project-goals-2026-04/)).
- **Kangrejos, October 2026.** LWN reported no timeline; Tomas Šedovič: "Field projections, in-place initialization — those are really hard problems, but people have really been getting into it." The workaround in kernel code remains zero-filled allocation plus pointer casts, or pin-init ([LWN](https://lwn.net/Articles/1098617/)).
- **Async in `dyn`.** A separate 2026–2027 goal (owners Jack Huey and Santiago Pastorino) is building `std::preview::dyn_box!(client.fetch(url)).await` on nightly, and in its second phase will prototype both unsized-return mechanisms ("adjusting the calling convention vs. teaching the vtable the future's size") and pick one ([dyn_box goal](https://goals.rust-lang.org/2026/afidt-box.html)). Today a trait with an `async fn` is still not dyn compatible (rustc 1.97: `error[E0038]: the trait 'Fetch' is not dyn compatible ... because method 'fetch' is 'async'`). See [[Async Functions Through Trait Objects]].
- **Unsized locals:** removed in Rust 1.89. **Unsized parameters:** internal-only, kept for `Box<dyn FnOnce()>`.
- **Linux pin-init** keeps growing; the 7.4 cycle added tuple-struct support and safe self-references ([[Rust in the Linux Kernel]]). Related kernel asks, a `Move` trait and field projections, are tracked in [[Immobile Types and Relocation]] and [[Field Projections]].
- **C++.** Guaranteed elision covers prvalues since C++17. P2025 guaranteed NRVO is unadopted; the February 2026 list thread shows it still under discussion, with a new return-slot syntax called a "hard sell to EWG" ([std-proposals](https://lists.isocpp.org/std-proposals/2026/02/17022.php)).

---

## ***Trade-offs & Open Problems***

---

*Every design trades one of: explicit syntax, `dyn` compatibility, panic and error safety, or ABI stability. Nobody has a design that wins all four.*

- **Explicit vs invisible.** C++ made elision invisible and then had to explain to users why `return x;` sometimes needs a move constructor. Rust's design axioms ask for "Explicit syntax for emplacement, with a compile error if it is impossible or illegal" ([beyond-refs](https://rust-lang.github.io/beyond-refs/in-place-init.html)). Explicit syntax means new call-site noise (`<-`, `.box`, `init`).
- **Errors and panics halfway through.** If field 3 of 5 fails, fields 1 and 2 must be dropped and field 4 must not be. pin-init makes this the initializer's job; the beyond-refs litmus test walks drop behaviour through re-initialization and a panicking call. `Result` returns are extra hard: Lossin's analysis of RFC 2884 suggests returning the tag in a register and the payload in the caller's slot, which he calls "compiler magic" ([Lossin](https://bennolossin.github.io/blog/return-value-optimization/placement-by-return.html)).
- **`dyn Trait` stops implementing `Trait`.** If methods on `dyn Trait` return initializers, generic code bounded by `T: Trait` can't take `dyn Trait`. The vtable carries a different signature than the trait. This is the same tension [[Async Functions Through Trait Objects]] describes.
- **Vtable size vs callee-decided size.** Putting `Layout` in the vtable is cheap and needs no new control flow, but only works when the concrete type, not runtime data, fixes the size. Callee-chosen sizes need a split function (generator-like) or an allocator callback, each with a real ABI cost.
- **Stack allocation by stealth.** The reason unsized locals died: dynamic stack allocation should be visible. Any return-on-stack design reopens it; Ada's answer is a separate stack with its own limits.
- **Semver.** Making an existing constructor emplacing must not break callers. Lossin's `#[in_place]` idea is "a SemVer-sensitive opt-in" that errors if RVO can't happen; the design axioms ask for making `impl From`s emplacing "without a breaking SemVer change".
- **Pinning interacts with everything.** `PinInit` vs `Init`, `#[pin]` fields, and whether a future `Move` trait replaces `Pin` all change the answer ([[Immobile Types and Relocation]]).
- **Optimizer soundness.** Rust's MIR NRVO pass is gated as unsound, so even the "free" copy removal needs care around borrows and drops ([nrvo.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/nrvo.rs.html)).

---

## ***Resources***

---

*Primary documents first, then design write-ups, then the demos' environment.*

**ABIs and IR**

- [LLVM LangRef](https://llvm.org/docs/LangRef.html): the `sret` parameter attribute.
- Swift [CallingConvention.rst](https://github.com/apple/swift/blob/stdlib-default-RangeReplaceableCollection.SubSequence-3.0/docs/CallingConvention.rst): indirect results and address-only types.
- [GNAT User's Guide, The Primary and Secondary Stacks](https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html).

**C++**

- Richard Smith, [P0135R1, Guaranteed copy elision through simplified value categories (2016)](https://open-std.org/JTC1/SC22/WG21/docs/papers/2016/p0135r1.html).
- Sy Brand, [Guaranteed Copy Elision Does Not Elide Copies (2018)](https://devblogs.microsoft.com/cppblog/guaranteed-copy-elision-does-not-elide-copies/).
- Anton Zhilin, [P2025R2, Guaranteed copy elision for return variables (2021)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2025r2.html); [std-proposals thread, Feb 2026](https://lists.isocpp.org/std-proposals/2026/02/17022.php).

**Rust: RFCs, removals, compiler source**

- [RFC 1909, unsized rvalues (2017)](https://rust-lang.github.io/rfcs/1909-unsized-rvalues.html); [Unstable Book, unsized locals](https://doc.rust-lang.org/unstable-book/language-features/unsized-locals.html); [issue #111942](https://github.com/rust-lang/rust/issues/111942); [PR #142911, Remove support for dynamic allocas](https://github.com/rust-lang/rust/pull/142911).
- [RFC PR #2884, Placement by return (2020)](https://github.com/rust-lang/rfcs/pull/2884); [update thread (May 2020)](https://internals.rust-lang.org/t/update-on-the-placement-by-return-rfc/12415); [Removal of all unstable placement features (Apr 2018)](https://internals.rust-lang.org/t/removal-of-all-unstable-placement-features/7223).
- rustc source: [nrvo.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/nrvo.rs.html), [dest_prop.rs](https://doc.rust-lang.org/beta/nightly-rustc/src/rustc_mir_transform/dest_prop.rs.html).

**Rust: design write-ups and goals**

- Olivier Faure, [Analyzing unsized variables in Rust (2022)](https://poignardazur.github.io/2022/02/23/rust-unsized-vars-analysis).
- Benno Lossin, [placement by return](https://bennolossin.github.io/blog/return-value-optimization/placement-by-return.html).
- Niko Matsakis, [Dyn async traits, part 10: Box box box (Mar 2025)](https://smallcultfollowing.com/babysteps/blog/2025/03/24/box-box-box/).
- Alice Ryhl, [In-place initialization (Jun 2025)](https://ryhl.io/blog/in-place-initialization/); [Init expressions (archived)](https://rust-lang.github.io/beyond-refs/init-exprs-original.html).
- Yoshua Wuyts, [Placing Functions (Jul 2025)](https://blog.yoshuawuyts.com/placing-functions/).
- [Beyond Rust References: in-place initialization](https://rust-lang.github.io/beyond-refs/in-place-init.html); [phased initialization desugaring](https://nadrieril.github.io/rust-via-desugarings/features/phased-initialization.html).
- Goals: [in-place initialization 2026](https://goals.rust-lang.org/2026/in-place-init.html), [Box notation for dyn async trait 2026](https://goals.rust-lang.org/2026/afidt-box.html), [April 2026 update](https://blog.rust-lang.org/2026/05/18/project-goals-2026-04/), [All Hands 2026 retrospective](https://blog.rust-lang.org/inside-rust/2026/07/31/all-hands-2026-retrospective/).
- [LWN, An update on Rust's project goals (Oct 8, 2026)](https://lwn.net/Articles/1098617/).

**Linux kernel**

- [pin-init crate documentation](https://kernel.org/doc/rustdoc/latest/pin_init/index.html).

**Demos in this note** were run December 11, 2026 on Linux x86-64 with rustc 1.97.0 (stable), rustc 1.102.0-nightly (2026-12-10), Clang 18 and g++ 13.3.

---

## ***Related Notes***

---

*Where the convention, the type-system side and the runtime side are covered.*

- [[Calling Conventions and ABIs]]: hidden return pointers (`sret`) and how each ABI classifies results.
- [[Async Functions Through Trait Objects]]: the main customer for unsized returns, `dyn Future` and `dyn_box!`.
- [[Naming Opaque Types]]: when the problem is the result's name, not its size.
- [[Opaque Result Types and Type Erasure]]: `impl Trait` and `dyn Trait`, and Swift's fixed-size existential boxes.
- [[Swift Witness Tables and Resilience]]: how Swift's caller learns a value's size at run time.
- [[Immobile Types and Relocation]]: `Pin`, a `Move` trait, and C++ trivial relocation.
- [[Field Projections]]: projecting through `Pin` and custom pointers, the other half of the kernel's asks.
- [[Destination-Passing Style]]: compiling every expression against a destination address.
- [[Tail Recursion Modulo Cons]]: destination passing applied to recursive constructors.
- [[Value Types and Flattening]]: when values are stored inline instead of behind pointers.
- [[Region-Based Memory Management]]: the LIFO allocation discipline behind Ada's secondary stack.
- [[Dynamic Stack Allocation and Stack Probes]]: `alloca` and VLAs, stack probes and stack clash, and why implicit stack allocation is risky.
- [[Arena and Bump Allocators]]: a common destination for emplaced values.
- [[Rust in the Linux Kernel]]: pin-init in practice.
