---
tags:
  - compilers
  - optimization
  - enum-dispatch
  - devirtualization
  - sum-types
  - sealed-types
  - rust
  - swift
  - java
  - kotlin
  - csharp
  - cpp
status: complete
sources:
  - https://docs.rs/enum_dispatch
  - https://docs.rs/crate/enum_dispatch/latest/source/README.md
  - https://internals.rust-lang.org/t/replace-dyn-object-with-enum-dispatch/22644
  - https://users.rust-lang.org/t/static-vs-dynamic-dispatch-in-rust-benchmark-for-those-who-care-about-runtime-performance/142814
  - https://rust.googlesource.com/rust-clippy/+/refs/heads/beta/clippy_lints/src/large_enum_variant.rs
  - https://forums.swift.org/t/avoiding-existentials-for-a-known-set-of-types-in-embedded-swift/77189
  - https://forums.swift.org/t/sealed-protocols/19118
  - https://forums.swift.org/t/pitch-non-public-protocol-requirements/84624
  - https://openjdk.org/jeps/409
  - https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114410.html
  - https://bugs.openjdk.org/browse/JDK-8332528
  - https://doc.rust-lang.org/reference/attributes/type_system.html
  - https://discuss.kotlinlang.org/t/does-when-is-with-sealed-classes-encourage-a-performance-antipattern/18044
  - https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15
  - https://devblogs.microsoft.com/dotnet/explore-csharp-15
  - https://gcc.gnu.org/pipermail/libstdc++-cvs/2021q4/036805.html
  - https://www.llvm.org/docs/_sources/HowToSetUpLLVMStyleRTTI.rst.txt
  - https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Open Sets and Closed Sets|Open Sets and Closed Sets]]
    - [[#What Changes in Memory|What Changes in Memory]]
    - [[#How a Match Is Lowered|How a Match Is Lowered]]
    - [[#Where the Speed Actually Comes From|Where the Speed Actually Comes From]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Rust - What enum_dispatch Generates|Rust - What enum_dispatch Generates]]
    - [[#Rust - The Machine Code and a Measurement|Rust - The Machine Code and a Measurement]]
    - [[#Swift - A Wrapper Enum Instead of any P|Swift - A Wrapper Enum Instead of any P]]
    - [[#Java and Kotlin - Sealed Types Are Closed but Still Tested by Type|Java and Kotlin - Sealed Types Are Closed but Still Tested by Type]]
    - [[#C Sharp 15 - Unions and Closed Classes|C Sharp 15 - Unions and Closed Classes]]
    - [[#C++ - std variant and std visit|C++ - std variant and std visit]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Enum dispatch replaces "a value of any type that implements this interface" with "a value of one of these N types", written as a tagged enum. Because the set is closed, a call becomes a `match` on the tag whose arms the compiler can inline, so the indirect call and usually the heap box disappear. The price is that adding a new type means editing the enum.*

- **The move.** Instead of `Vec<Box<dyn Shape>>`, write `enum AnyShape { Circle(Circle), Square(Square), Rect(Rect) }` and implement `Shape` for it by matching on `self` and forwarding. It is a hand-applied, whole-program form of [[Virtual and Interface Dispatch|devirtualization]]: the programmer asserts the closed world that a compiler usually can't prove ([[Closed-World AOT Compilation]]).
- **Why it is faster.** Not because a jump table beats a vtable (both are indirect branches) but because every arm is a known function. The bodies [[Inlining|inline]], registers stay live because no call clobbers them, values are stored inline instead of behind a pointer, and the optimizer can merge arms. In a test for this note (rustc 1.97), summing areas over 1024 shapes took about 3.7 ns per element through `dyn` and 0.5 to 0.9 ns through the enum.
- **Rust has a crate for it.** [`enum_dispatch`](https://docs.rs/enum_dispatch) (version 0.3.13) generates the enum's trait impl and `From`/`TryInto` conversions, and claims "up to 10x" faster calls; its own benchmark reports 479,630 against 5,900,191 ns/iter for `Box<dyn>` on a `Vec` of 1024 objects.
- **Other languages build the closed set into the type system** but don't always lower it to a tag switch. Java's sealed classes (JDK 17) make a pattern switch exhaustive, yet `javac` still emits an `invokedynamic typeSwitch` that tests types in order ([[Pattern Matching Compilation]]). Kotlin `when` over a sealed class compiles to one `instanceof` per branch. C# 15 (with .NET 11) adds `union` types and `closed` classes. C++'s `std::variant` is a library enum; libstdc++ switches on the index for up to 11 alternatives and falls back to a table of function pointers above that.
- **Costs.** Every value is as big as the largest variant (Clippy's `large_enum_variant` warns about this), every operation is a `match` over every type, and a downstream crate or module can't add a type. That is exactly the "expression problem" Wadler named in 1998, seen from the performance side.

---

## ***The Problem***

---

*Interfaces are open by design: anyone can add an implementor later. Many programs don't need that openness, but they still pay for it on every call.*

A renderer, an interpreter's value type, a set of sensor drivers, the shapes in a scene: often the full list of types is known when the program is written. The idiomatic code still uses an open interface:

```rust
trait Shape { fn area(&self) -> f64; }

fn total(shapes: &[Box<dyn Shape>]) -> f64 {
    shapes.iter().map(|s| s.area()).sum()
}
```

Each element is a fat pointer (data pointer plus vtable pointer) to a separate heap allocation, and each `area()` call loads a function pointer from the vtable and calls it. The compiler can't inline `area`, because at this call site it could be any implementation, including one from a crate compiled later. [[Existential Specialization]] can sometimes recover the concrete type, but only when the box is built where the optimizer can see it; once the values are stored in a `Vec`, as here, that information is gone.

If the programmer knows there are only three shapes, the program can say so:

```rust
enum AnyShape { Circle(Circle), Square(Square), Rect(Rect) }
```

Now `total` takes `&[AnyShape]`, and the compiler sees every possible case. That is enum dispatch. The question for this note is what that buys at the machine level, what it costs, and how languages other than Rust express the same closed set.

---

## ***Foundations***

---

*Two ideas carry the whole topic: whether the set of types is open or closed, and the fact that a known callee can be inlined while an unknown one can't.*

### Open Sets and Closed Sets

*An interface (trait, protocol, abstract class) leaves the set of types open and the set of operations closed. An enum does the reverse. You choose which side is cheap to extend.*

Philip Wadler named this trade-off in a November 12, 1998 email: "The goal is to define a datatype by cases, where one can add new cases to the datatype and new functions over the datatype, without recompiling existing code, and while retaining static type safety" ([Wadler, The Expression Problem](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt)).

| | Interface / trait object | Enum / sum type |
|---|---|---|
| Add a new type | Easy: write a new `impl`, anywhere, even in another crate | Edit the enum, and every `match` over it |
| Add a new operation | Edit the trait, and every `impl` | Easy: write one new function with a `match` |
| Set of types known to the compiler | No (open world) | Yes (closed world) |
| Exhaustiveness check | Not applicable | Yes ([[Coverage Checking with Guards and GADTs]]) |
| Dispatch | Indirect call through a vtable | Branch or jump on a tag, arms inlinable |

Enum dispatch keeps the trait (so callers still write `s.area()`) but implements it once, on an enum, by forwarding. The trait becomes an interface over a closed set. Sealed classes in Java and Kotlin, `closed` classes in C# 15, and Swift's proposed "sealed protocols" are the same idea expressed as a restriction on who may implement the interface rather than as a separate enum.

### What Changes in Memory

*A trait object is a pointer plus a vtable pointer to a value stored elsewhere. An enum stores the value inline, next to a small tag, padded to the size of the biggest variant.*

For an enum $E$ with variants $V_1, \dots, V_n$, ignoring niche optimizations:

$$
\mathrm{size}(E) \;\approx\; \mathrm{round\_up}\Big(\mathrm{size}(\mathrm{tag}) + \max_{i} \mathrm{size}(V_i),\; \max_i \mathrm{align}(V_i)\Big)
$$

In plain English: every value of the enum is as large as its largest case, plus room for the tag. In the example below, `AnyShape` is 24 bytes (an 8-byte tag slot and a 16-byte `Rect`), whether it holds a `Circle` (8 bytes of data) or a `Rect`. A `Box<dyn Shape>` is 16 bytes in the vector plus a separate heap allocation. Details of tag placement, niches and layout are in [[Algebraic Data Type Representation]].

| | `Box<dyn Shape>` | `AnyShape` enum |
|---|---|---|
| Size in the `Vec` | 16 bytes (data pointer + vtable pointer) | 24 bytes (tag + largest payload) |
| Heap allocations | One per element | None |
| Pointer chases per call | Data pointer, vtable pointer, function pointer | None |
| Worst case | Many small objects scattered across the heap | One huge variant inflates every element |

Clippy's `large_enum_variant` lint exists for that worst case: "Enum size is bounded by the largest variant. Having one large variant can penalize the memory layout of that enum", and its suggested fix is to `Box` the large payload ([clippy source](https://rust.googlesource.com/rust-clippy/+/refs/heads/beta/clippy_lints/src/large_enum_variant.rs)). See also [[Data Layout Optimization]].

### How a Match Is Lowered

*A `match` on a tag becomes a compare chain, a jump table, or, when the arms only differ in a constant, a table lookup with no branch at all.*

The backend picks the lowering by number and density of cases ([[Branch Lowering and If-Conversion]]):

| Cases | Usual lowering | Branches executed |
|---|---|---|
| 2 to 3 | Compare and conditional branch | One or two, each predictable if the data is |
| Many, dense tags | Jump table: `jmp *table(,%tag,8)` | One indirect jump |
| Arms differ only in a constant | Lookup table of constants | None |

A jump table is an indirect branch, just like a vtable call, and the CPU predicts both with the same indirect branch predictor. So the dispatch instruction alone isn't the win. The win is what comes after it.

### Where the Speed Actually Comes From

*The arms of a `match` are ordinary code in the caller, so everything the optimizer does across a known call now applies.*

1. **Inlining.** Each arm calls a known function, which [[Inlining|inlines]]. After that, constant folding, vectorization and common subexpression elimination see through the call.
2. **No call boundary.** A real call obeys the calling convention: in the System V x86-64 ABI every XMM register is caller-saved, so a loop that keeps a floating-point sum in a register must spill it to the stack around each indirect call ([[Calling Conventions and ABIs]]). The `dyn` loop below does exactly that.
3. **Inline storage.** No heap allocation per element and no pointer chase to reach the data.
4. **Arm merging.** When two arms compute the same thing with different inputs, the optimizer can share code between them. In the example below, LLVM merged `Square` and `Rect` into one multiply.

These gains are the same ones [[Monomorphization]] gets from generics. The difference is that monomorphization needs the type known at compile time at each use, while enum dispatch keeps a single type whose *variant* is chosen at run time.

---

## ***How We Got Here***

---

*Tagged unions are older than virtual calls; what is new is languages offering closed hierarchies as a first-class alternative to open interfaces, and compilers and libraries learning to dispatch them well.*

```mermaid
timeline
    title Closed sets as an alternative to open dispatch
    1998 : Wadler names the expression problem
    2021 : JDK 17 finalizes sealed classes (JEP 409)
         : libstdc++ switches std visit on the index for small variants (GCC 12)
    2023 : JDK 21 finalizes pattern switch, lowered via typeSwitch
         : Proposal to generate typeSwitch as bytecode instead of a MethodHandle chain
    2025 : Embedded Swift users told to wrap conformers in an enum
         : Rust internals thread asks the compiler to do enum dispatch itself
    2026 : Swift pitch on non-public protocol requirements revives sealed protocols
         : C# 15 adds union types and closed classes with .NET 11
```

- **Tagged unions and hand-rolled RTTI.** Compilers have long used a kind tag instead of virtual calls for their own data. LLVM's guide to "LLVM-style RTTI" has the base class store an enum (`enum ShapeKind { SK_Square, SK_Circle }`), a `getKind()` accessor and `classof` checks; LLVM "avoids using C++'s built in RTTI" and "pervasively uses its own hand-rolled form of RTTI which is much more efficient and flexible" ([LLVM docs](https://www.llvm.org/docs/_sources/HowToSetUpLLVMStyleRTTI.rst.txt)). The same document adds that open-hierarchy support "should only be used if your use case requires it". `isa<>` and `dyn_cast<>` over that enum are enum dispatch in C++.
- **The expression problem (1998).** Wadler's email made the open-versus-closed choice a named design problem ([email](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt)).
- **Rust's `enum_dispatch` crate.** Written by Anton Lazarev, it turned the hand-written forwarding `impl` into an attribute macro and popularized the benchmark comparing it with `Box<dyn>` ([docs.rs](https://docs.rs/enum_dispatch)).
- **Java sealed classes (JDK 17, 2021).** JEP 409's goals are to "Allow the author of a class or interface to control which code is responsible for implementing it" and to provide "a foundation for the exhaustive analysis of patterns" ([JEP 409](https://openjdk.org/jeps/409)). Performance isn't among its goals.
- **libstdc++ `std::visit` (2021, GCC 12).** Jonathan Wakely's commit "avoids using the table for the common case of visiting a single variant with a small number of alternative types", because "GCC does not do a good job of optimizing the table of function pointers used for variant visitation" ([libstdc++-cvs](https://gcc.gnu.org/pipermail/libstdc++-cvs/2021q4/036805.html)).
- **Java `typeSwitch` fixes (2023 to 2024).** Jan Lahoda reported that a long pattern switch built "a chain of `MethodHandle`s performing `instanceof` checks" that stopped inlining at roughly 40 to 50 cases, and proposed generating bytecode instead ([core-libs-dev, Nov 2023](https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114410.html)), which is the form current JDK sources use ([[Pattern Matching Compilation]]); Claes Redestad later trimmed the method handle adaptations around it ([JDK-8332528](https://bugs.openjdk.org/browse/JDK-8332528)).
- **2025 to 2026.** Swift and Rust users keep asking for the compiler to do this for them (see [[#Where It Is Now|Where It Is Now]]), and C# 15 ships both a closed-hierarchy and a union form.

---

## ***How It Works***

---

*The same pattern in six settings: what the programmer writes, what the compiler produces, and where the closed set does or doesn't turn into a tag switch.*

### Rust - What enum_dispatch Generates

*The macro writes the forwarding `impl` and the conversions; there is no compiler support, only generated source.*

With the crate, the programmer writes:

```rust
use enum_dispatch::enum_dispatch;

#[enum_dispatch]
trait Shape { fn area(&self) -> f64; }

#[enum_dispatch(Shape)]
enum AnyShape { Circle, Square, Rect }   // each variant wraps the type of the same name
```

and the macro produces, in effect:

```rust
impl Shape for AnyShape {
    #[inline]
    fn area(&self) -> f64 {
        match self {
            AnyShape::Circle(c) => c.area(),
            AnyShape::Square(s) => s.area(),
            AnyShape::Rect(r)   => r.area(),
        }
    }
}
impl From<Circle> for AnyShape { /* ... */ }   // and TryInto<Circle> for AnyShape, etc.
```

The README describes the effect as "type information will be "built-in" to each enum, avoiding a costly vtable lookup", and lists automatic `From` and `TryInto` implementations ([README](https://docs.rs/crate/enum_dispatch/latest/source/README.md)). A few mechanics matter in practice:

- **Linking the trait and the enum.** The two attributes find each other through a registry kept while the macros expand. The README warns that "If parsing is completed before a linking attribute is found, no implementations will be generated", so a mistake shows up as missing impls rather than an error at the attribute.
- **Scope.** "Types must be fully in scope to be usable as an enum variant."
- **Generics.** The crate "can operate on enums and traits with generic parameters", but "Custom variant names are required for enums and traits with generic type arguments".

The crate's benchmark (Ryzen 7 2700X) compares `Box<dyn>`, `&dyn`, a derive-based alternative and `enum_dispatch`. On a `Vec` of 1024 objects with `black_box`ed calls it reports 5,900,191 ns/iter for `Box<dyn>` against 479,630 for `enum_dispatch`, "10 times faster than the closest alternative"; it also notes that its first test "wasn't a fair test" because the compiler deleted the unused result ([docs.rs](https://docs.rs/enum_dispatch)).

### Rust - The Machine Code and a Measurement

*The `dyn` loop is a call per element with the running sum spilled to memory; the enum loop is a two-compare branch tree with the bodies inlined and two arms merged.*

Compiled for this note with rustc 1.97.0 (LLVM 22.1.6) at `-C opt-level=3`, using the hand-written enum above and `#[inline(never)]` on the two summing functions:

```rust
pub fn sum_dyn(v: &[Box<dyn Shape>]) -> f64 { v.iter().map(|s| s.area()).sum() }
pub fn sum_enum(v: &[AnyShape]) -> f64      { v.iter().map(|s| s.area()).sum() }
```

The `dyn` inner loop (x86-64):

```asm
.LBB8_4:
    movsd   %xmm0, 8(%rsp)          # spill the running sum: XMM regs are caller-saved
    movq    (%r14,%r15), %rdi       # data pointer
    movq    8(%r14,%r15), %rax      # vtable pointer
    callq   *24(%rax)               # indirect call to area()
    movsd   8(%rsp), %xmm1          # reload the sum
    addsd   %xmm0, %xmm1
    movsd   %xmm1, 8(%rsp)
    movsd   8(%rsp), %xmm0
    addq    $16, %r15
    cmpq    %r15, %rbx
    jne     .LBB8_4
```

The enum inner loop:

```asm
.LBB9_3:
    movq    (%rdi,%rcx), %rdx       # tag
    movsd   8(%rdi,%rcx), %xmm2     # first field: r, s or w
    movapd  %xmm2, %xmm3
    testq   %rdx, %rdx
    je      .LBB9_8                 # tag 0: Circle
    cmpl    $1, %edx
    je      .LBB9_6                 # tag 1: Square, multiply s by itself
    movsd   16(%rdi,%rcx), %xmm3    # tag 2: Rect, load h
    jmp     .LBB9_6
.LBB9_8:
    mulsd   %xmm1, %xmm3            # Circle: pi * r
.LBB9_6:
    mulsd   %xmm3, %xmm2            # shared multiply for all three arms
    addsd   %xmm2, %xmm0            # sum stays in a register
    addq    $24, %rcx               # 24-byte elements
    cmpq    %rcx, %rax
    jne     .LBB9_3
```

All three `area` bodies are gone into the loop, `Square` and `Rect` share one `mulsd` (only the second operand differs), and the sum never leaves `%xmm0`. With eight variants whose arms call different functions, the same rustc emitted a jump table (`jmpq *%rcx`) instead of compares.

Timings on 1024 shapes, 200,000 passes, three runs each on an Intel Xeon at 2.3 GHz (four cores):

| Data | `Box<dyn Shape>` | `AnyShape` in a `Vec` | `Box<AnyShape>` |
|---|---|---|---|
| All one type | 3.7 to 3.9 ns/element | 0.5 ns/element | 0.5 ns/element |
| Random mix of three types | 3.6 to 3.9 ns/element | 0.6 to 0.9 ns/element | 0.9 ns/element |

Two readings. First, boxing the enum barely mattered here (the boxes were allocated in order, so they sat close together in memory); nearly the whole 4 to 7 times gap is the call and what it blocks. Second, the random mix slowed the enum but not `dyn`: the enum's arms are now short enough that mispredicted branches show up, while the `dyn` loop is dominated by the call and the spill. These numbers show mechanism on one machine, not a portable speedup. A 2026 forum benchmark of static against `dyn` calls got anything from 0.76 to 5.9 times depending on machine and loop layout, and a reply called such tests "a relatively pointless micro benchmark by itself" ([users.rust-lang.org, Oct 2026](https://users.rust-lang.org/t/static-vs-dynamic-dispatch-in-rust-benchmark-for-those-who-care-about-runtime-performance/142814)). See [[Compiler Benchmarking Methodology]].

### Swift - A Wrapper Enum Instead of any P

*Swift has no sealed protocols, so the closed set is spelled as an enum with one case per conformer, and the enum conforms to the protocol by switching.*

This is the advice given to an Embedded Swift user in January 2025 who wanted a stack of `any View` values. Rauhul Varma replied: "You can make a wrapper View enum with cases for each possible conformer", then "implement the View interface to manually to dispatch each cases' method"; another reply explained that "with the enum approach all cases are statically known", whereas with `any` "the conformer could come from an unknown consumer of your module" ([Swift Forums](https://forums.swift.org/t/avoiding-existentials-for-a-known-set-of-types-in-embedded-swift/77189)). A sketch (not compiled for this note; no Swift toolchain was available):

```swift
protocol View { func draw() }
struct Label: View { func draw() { /* ... */ } }
struct Button: View { func draw() { /* ... */ } }

enum AnyView: View {
    case label(Label), button(Button)
    func draw() {
        switch self {
        case .label(let l):  l.draw()     // direct call, inlinable
        case .button(let b): b.draw()
        }
    }
}
var stack: [AnyView] = []                  // no existential containers
```

Compared with `[any View]`, each element avoids the three-word existential buffer, the metadata and witness table pointers, and the witness call ([[Swift Witness Tables and Resilience]], [[Opaque Result Types and Type Erasure]]). The same thread floated the language-level version: "A future direction might be to annotate protocols in a way that they are "sealed"". That idea has a long [Swift Forums thread](https://forums.swift.org/t/sealed-protocols/19118) behind it and no accepted proposal.

### Java and Kotlin - Sealed Types Are Closed but Still Tested by Type

*Sealing makes the set of subclasses known to the compiler, which gives exhaustiveness checking. The dispatch, though, is still a sequence of type tests, not a tag switch.*

JEP 409 records the permitted subclasses in a `PermittedSubclasses` class-file attribute ("there is no ACC_SEALED flag") ([JEP 409](https://openjdk.org/jeps/409)). Compiled here with OpenJDK 21.0.13:

```java
sealed interface Shape permits Circle, Square, Rect {}
record Circle(double r) implements Shape {}
record Square(double s) implements Shape {}
record Rect(double w, double h) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle c -> 3.14159 * c.r() * c.r();
        case Square q -> q.s() * q.s();
        case Rect r   -> r.w() * r.h();
    };
}
```

`javap -c` shows:

```text
11: invokedynamic #13,  0   // InvokeDynamic #0:typeSwitch:(Ljava/lang/Object;I)I
16: tableswitch   { // 0 to 2
         0: 54
         1: 75
         2: 95
   default: 44 }
44: new           #17       // class java/lang/MatchException
...
53: athrow
```

The `tableswitch` looks like a tag switch, but its index comes from `typeSwitch`, which tests the labels with `instanceof` in order (the details, including the restart index, are in [[Pattern Matching Compilation]]). The `default` arm throws `MatchException` even though the switch is exhaustive, because a sealed hierarchy can be recompiled separately with a new subclass. HotSpot's JIT can then inline the generated tests and use type profiles at each `instanceof`, so a hot, mostly monomorphic switch ends up cheap; a megamorphic one pays a chain of failing subtype checks ([[Subtype Checking]]).

Kotlin's `when` over a sealed class behaves the same way at the bytecode level. In a 2020 Kotlin forum thread, a reply that read the bytecode found that a computed subject "does use INSTANCEOF for each condition", while a `when` over an enum uses "TABLESWITCH on the enumeration's ordinal"; a cited third-party benchmark claimed sealed classes were about 25 to 35% slower than enums, which another participant attributed to boxing in the test rather than to `when` ([Kotlin Discussions](https://discuss.kotlinlang.org/t/does-when-is-with-sealed-classes-encourage-a-performance-antipattern/18044)). So on the JVM, a plain `enum` with methods is the only form that dispatches on an integer tag; sealed types buy safety, not a cheaper dispatch.

### C Sharp 15 - Unions and Closed Classes

*C# now has both forms: a closed class hierarchy, and a union over unrelated types. Both make a `switch` exhaustive without a discard arm.*

From the C# 15 documentation ([Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)):

```csharp
public union Pet(Cat, Dog, Bird);              // union of unrelated case types

public closed record class JobStatus;          // closed hierarchy
public record class Queued : JobStatus;
```

- A `closed` class "can only be derived from within its declaring assembly, which fixes the set of direct descendants at compile time", and "a `switch` expression that handles each one is exhaustive and doesn't need a default arm". Derivation isn't transitive: "a non-closed descendant of a closed class can still be derived from in other assemblies."
- For unions, "the compiler ensures `switch` expressions are exhaustive across all case types", and each case type converts implicitly to the union.
- C# 15 "is the default language version for projects that target `net11.0`"; Microsoft's August 2026 post said it "will ship with .NET 11 in November" ([.NET Blog](https://devblogs.microsoft.com/dotnet/explore-csharp-15)).

Neither page says how unions are laid out at run time or how the JIT lowers a switch over them, so whether these become a tag switch or a chain of type tests (as in Java) is not confirmed here.

### C++ - std variant and std visit

*`std::variant` is a library enum with an index. Whether `std::visit` becomes an inlined switch or a call through a function pointer table depends on the standard library.*

Compiled for this note with libstdc++ 13 and both GCC 13.3 and Clang 18.1 at `-O2`:

```cpp
struct Circle { double r; double area() const { return 3.14159*r*r; } };
struct Square { double s; double area() const { return s*s; } };
struct Rect   { double w, h; double area() const { return w*h; } };
using Shape = std::variant<Circle, Square, Rect>;

double sum(const std::vector<Shape>& v) {
    double a = 0;
    for (auto& s : v) a += std::visit([](auto& x) { return x.area(); }, s);
    return a;
}
```

| Variant size | GCC 13 | Clang 18 (same libstdc++) |
|---|---|---|
| 3 alternatives (above) | Compares on the index byte, bodies inlined, no calls | Bodies inlined, no calls |
| 11 alternatives | One jump table (`jmp *%rdx`), bodies inlined | One jump table, bodies inlined |
| 12 alternatives | `call *(%r12,%rax,8)`: indirect call through the visitation table | Same indirect call, with the sum spilled around it |

The step from 11 to 12 is the libstdc++ cut-off from Wakely's commit (`__max = 11`); above it, `std::visit` falls back to the function pointer table, and the loop looks like the Rust `dyn` loop again ([libstdc++-cvs](https://gcc.gnu.org/pipermail/libstdc++-cvs/2021q4/036805.html)). Hand-written `switch (v.index())` or LLVM-style `getKind()` dispatch avoids depending on that cut-off.

---

## ***Where It Is Now***

---

*As of December 2026, no mainstream compiler turns an open interface into enum dispatch on its own. The closed set has to come from the programmer, either as an enum or as a sealed or closed declaration, and only some languages lower the latter to a tag switch.*

| Language | State, December 2026 | Source |
|---|---|---|
| **Rust** | No language feature; `enum_dispatch` 0.3.13 and hand-written enums. A March 2025 internals thread asked the compiler to "replace `dyn Trait` with enum dispatch" for non-public traits; josh called it "a type of "devirtualization" optimization", scottmcm warned that "in many cases this could absolutely be a pessimization", and binarycat noted that "code size bloat can cause performance degredation". `dyn` calls are still left to LLVM's devirtualization ([[Existential Specialization]]) | [docs.rs](https://docs.rs/enum_dispatch), [internals](https://internals.rust-lang.org/t/replace-dyn-object-with-enum-dispatch/22644) |
| **Swift** | No sealed protocols. A February 2026 pitch for non-public protocol requirements drew John McCall's comment that they "can definitely be distinguished from sealed protocols", though a non-defaulted internal requirement "would inherently make the protocol sealed". Wrapper enums remain the advice for Embedded Swift, where `any` has been restricted (Swift 6.4 widened it; see [[Swift Witness Tables and Resilience]]) | [pitch](https://forums.swift.org/t/pitch-non-public-protocol-requirements/84624), [Embedded thread](https://forums.swift.org/t/avoiding-existentials-for-a-known-set-of-types-in-embedded-swift/77189) |
| **Java** | Sealed classes since JDK 17, pattern switch since JDK 21; `typeSwitch` generates bytecode of ordered `instanceof` tests ([[Pattern Matching Compilation]]) | [JEP 409](https://openjdk.org/jeps/409), [core-libs-dev](https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114410.html) |
| **Kotlin** | `when` over sealed classes uses `instanceof` per branch; enums use `tableswitch` on the ordinal (observed in 2020, not rechecked here) | [Kotlin Discussions](https://discuss.kotlinlang.org/t/does-when-is-with-sealed-classes-encourage-a-performance-antipattern/18044) |
| **C#** | C# 15 `union` types and `closed` classes, default for `net11.0` | [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15) |
| **C++** | `std::variant`; libstdc++ switches on the index up to 11 alternatives (checked here with libstdc++ 13); LLVM itself still uses kind-enum RTTI | [libstdc++-cvs](https://gcc.gnu.org/pipermail/libstdc++-cvs/2021q4/036805.html), [LLVM docs](https://www.llvm.org/docs/_sources/HowToSetUpLLVMStyleRTTI.rst.txt) |

The common thread: languages are adding *closed* declarations mainly for exhaustiveness and API control, and performance follows only where the lowering is a tag switch. For speed today, an enum with an integer tag (Rust, Swift, C++ `variant` within limits, JVM `enum`) is the dependable form.

---

## ***Trade-offs & Open Problems***

---

*Enum dispatch trades extensibility and memory for speed. The open question is whether compilers should make the trade automatically when they can prove the set is closed.*

| Choose | When | Costs |
|---|---|---|
| Trait object / `any P` / interface | Types are added by other modules or plugins; values are large or vary widely in size; calls are not hot | Indirect call, no inlining, a box per value |
| Generic (`impl Trait`, `some P`, templates) | Each call site has one type at compile time | Code size from [[Monomorphization]]; no heterogeneous collections |
| Enum dispatch | A known, smallish set of types mixed in one collection; hot calls | Edit the enum to add a type; every value as large as the largest; `match` per method |
| Sealed / closed hierarchy (JVM, C#) | You want exhaustiveness and a closed API but keep classes | Dispatch is still by type test on the JVM; no layout change |

**Open problems**

- **Automatic enum dispatch.** A compiler that sees every implementor of a non-public trait could rewrite `dyn Trait` to an enum itself, the way closed-world AOT compilers build global dispatch tables ([[Closed-World AOT Compilation]], [[Virtual and Interface Dispatch]]). The 2025 Rust thread shows why nobody has: it changes layout, can grow code, and is unsound the moment another crate or a dynamic library adds an implementor.
- **Code size.** With $N$ types and $M$ methods, enum dispatch generates $M$ matches over $N$ arms, and inlining copies each arm into every caller. That can hurt the instruction cache in ways a microbenchmark won't show ([[Code Layout]]).
- **Size skew.** One large variant inflates every element; boxing it brings back an allocation and a pointer chase for that case.
- **Separate compilation.** A sealed hierarchy recompiled with a new subclass breaks the exhaustiveness the old code relied on, which is why Java's exhaustive switches still carry a `MatchException` default. Rust enums have the same problem across crate versions; marking an enum `#[non_exhaustive]` (it "may have more fields or variants added in the future") makes matches in other crates need a wildcard arm ([Rust Reference](https://doc.rust-lang.org/reference/attributes/type_system.html)).
- **Type-test lowering for sealed types.** A closed set of final classes could be numbered and dispatched like tags. The JVM's `typeSwitch` hasn't done this as of the source checked for [[Pattern Matching Compilation]].
- **Branch prediction on mixed data.** Once the arms are tiny, mispredicted branches on unsorted data become the cost (0.5 against 0.6 to 0.9 ns above). Sorting by variant, or splitting into one `Vec` per type (struct of arrays), removes the dispatch from the loop entirely.

---

## ***Resources***

---

*Crate documentation and forum threads first, then the language and library primary sources.*

**Rust**

- [`enum_dispatch` documentation](https://docs.rs/enum_dispatch) and [README](https://docs.rs/crate/enum_dispatch/latest/source/README.md) (version 0.3.13).
- [Replace dyn object with enum dispatch (Rust internals, March 2025)](https://internals.rust-lang.org/t/replace-dyn-object-with-enum-dispatch/22644).
- [Static vs dynamic dispatch in Rust benchmark (users.rust-lang.org, October 2026)](https://users.rust-lang.org/t/static-vs-dynamic-dispatch-in-rust-benchmark-for-those-who-care-about-runtime-performance/142814).
- [Clippy `large_enum_variant` source](https://rust.googlesource.com/rust-clippy/+/refs/heads/beta/clippy_lints/src/large_enum_variant.rs); [Rust Reference: `non_exhaustive`](https://doc.rust-lang.org/reference/attributes/type_system.html).

**Swift**

- [Avoiding existentials for a known set of types in Embedded Swift (January 2025)](https://forums.swift.org/t/avoiding-existentials-for-a-known-set-of-types-in-embedded-swift/77189).
- [Sealed protocols thread](https://forums.swift.org/t/sealed-protocols/19118); [Pitch: Non-Public Protocol Requirements (February 2026)](https://forums.swift.org/t/pitch-non-public-protocol-requirements/84624).

**Java, Kotlin, C#**

- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409).
- [RFR 8319220: Pattern matching switch with a lot of cases is unduly slow (Jan Lahoda, November 2023)](https://mail.openjdk.org/pipermail/core-libs-dev/2023-November/114410.html); [JDK-8332528](https://bugs.openjdk.org/browse/JDK-8332528).
- [Does when...is with sealed classes encourage a performance antipattern? (Kotlin Discussions, 2020)](https://discuss.kotlinlang.org/t/does-when-is-with-sealed-classes-encourage-a-performance-antipattern/18044).
- [What's new in C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15); [Explore C# 15 (.NET Blog, August 2026)](https://devblogs.microsoft.com/dotnet/explore-csharp-15).

**C++ and LLVM**

- [libstdc++: Optimize std::visit for the common case (PR 78113)](https://gcc.gnu.org/pipermail/libstdc++-cvs/2021q4/036805.html).
- [How to set up LLVM-style RTTI for your class hierarchy](https://www.llvm.org/docs/_sources/HowToSetUpLLVMStyleRTTI.rst.txt).

**Background**

- [Philip Wadler, The Expression Problem (email, November 12, 1998)](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt).

**Experiments in this note** were run on December 10, 2026 with rustc 1.97.0 (LLVM 22.1.6), OpenJDK 21.0.13, GCC 13.3 and Clang 18.1.3 with libstdc++ 13, on an Intel Xeon at 2.3 GHz. The Rust enum was written by hand to match what `enum_dispatch` generates; the crate itself was not built (no packages were installed during this run). The Swift snippet is a sketch, not compiled. The `enum_dispatch` GitLab repository and its issue tracker were not read; the README was read through docs.rs.

---

## ***Related Notes***

---

*The open-world dispatch this replaces, the layout and matching it relies on, and the other ways to get rid of an indirect call.*

- [[Virtual and Interface Dispatch]] — The vtables, itables and devirtualization that enum dispatch sidesteps.
- [[Existential Specialization]] — The compiler's own attempt to recover the concrete type behind `any P` and `dyn Trait`.
- [[Opaque Result Types and Type Erasure]] — What trait objects and existentials are and what they cost.
- [[Algebraic Data Type Representation]] — Tags, niches and payload layout for the enum itself.
- [[Pattern Matching Compilation]] — How a `match` or `switch` becomes compare trees, jump tables or Java's `typeSwitch`.
- [[Coverage Checking with Guards and GADTs]] — Exhaustiveness, the safety half of a closed set.
- [[Monomorphization]] — The other way to get inlinable calls, when each site has one type.
- [[Inlining]] — Where nearly all of the speedup comes from.
- [[Closed-World AOT Compilation]] — Whole-program knowledge that lets a compiler close the set itself.
- [[Calling Conventions and ABIs]] — Why a call forces the running sum out of its register.
- [[Branch Lowering and If-Conversion]] — Compare chains, jump tables and lookup tables for the `match`.
- [[Swift Witness Tables and Resilience]] — Swift's existential machinery that a wrapper enum avoids.
- [[Closure Conversion and Defunctionalization]] — Defunctionalization is enum dispatch applied to closures.
- [[Data Layout Optimization]] — Struct of arrays as the step beyond an enum per element.
- [[Subtype Checking]] — The cost of the type tests that sealed-class switches still perform.
- [[Async Functions Through Trait Objects]] — Where `dyn` can't be used at all today; an enum of known impls is one workaround.
