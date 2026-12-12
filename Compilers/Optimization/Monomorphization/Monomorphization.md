---
tags:
  - compilers
  - monomorphization
  - generics
  - specialization
  - parametric-polymorphism
  - compiler-optimization
status: complete
sources:
  - https://rustc-dev-guide.rust-lang.org/backend/monomorph.html
  - https://github.com/rust-lang/compiler-team/issues/810
  - https://goals.rust-lang.org/2026/polymorphization.html
  - https://github.com/rust-lang/rust/pull/48611
  - https://raw.githubusercontent.com/rust-lang/rust/master/compiler/rustc_session/src/config.rs
  - https://nnethercote.github.io/perf-book/compile-times.html
  - https://www.stroustrup.com/parameterized_types_1988.pdf
  - https://gcc.gnu.org/onlinedocs/gcc/Template-Instantiation.html
  - https://tetzank.github.io/posts/identical-code-folding
  - https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf
  - https://web.cecs.pdx.edu/~mpj/pubs/pepm94.html
  - https://mlton.sourceforge.io/Monomorphise
  - https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf
  - https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf
  - https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md
  - https://www.infoq.com/news/2022/04/go-generics-performance/
  - https://arxiv.org/pdf/2208.06810
  - https://forums.swift.org/t/pitch-explicit-specialization/76967
  - https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583
  - https://forums.swift.org/t/updating-the-embedded-swift-vision/88930
  - https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf
  - https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html
  - https://pl.cs.uni-tuebingen.de/publications/lutze25simple
  - https://arxiv.org/abs/2602.12973
  - https://cs.princeton.edu/~mpmilano/publication/lss/
  - https://gist.github.com/rtfeldman/77fb430ee57b42f5f2ca973a3992532f
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Ways to Compile a Generic Function|Four Ways to Compile a Generic Function]]
    - [[#The Instantiation Set Is a Fixpoint|The Instantiation Set Is a Fixpoint]]
    - [[#Polymorphic Recursion Breaks Termination|Polymorphic Recursion Breaks Termination]]
    - [[#Monomorphization Versus Specialization|Monomorphization Versus Specialization]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example in Rust|A Worked Example in Rust]]
    - [[#The rustc Collector and Codegen Units|The rustc Collector and Codegen Units]]
    - [[#C++ Templates and the Linker|C++ Templates and the Linker]]
    - [[#Whole-Program Monomorphization in MLton|Whole-Program Monomorphization in MLton]]
    - [[#Hybrids in .NET, Go, Swift and GHC|Hybrids in .NET, Go, Swift and GHC]]
    - [[#Keeping Code Size Down|Keeping Code Size Down]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Monomorphization compiles a generic function by making one copy of it for every concrete type it is used with, so each copy can be optimized as if the programmer had written it by hand. The price is paid in compile time and binary size, and the whole design space of generics is a negotiation over how much of that price to pay.*

- **One copy per type.** rustc "stamps out a different copy of the code of a generic function for each concrete type needed" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/backend/monomorph.html)); C++ templates do the same, which Stroustrup described in 1988 as "macro-expand" a template for each set of arguments so that "no run-time efficiency is lost compared to hand-coding" ([Stroustrup 1988](https://www.stroustrup.com/parameterized_types_1988.pdf)).
- **The alternatives share one copy.** Erasure (Java), dictionary passing (Haskell type classes, [Wadler and Blott 1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)) and runtime type passing (unspecialized Swift) keep one body and pass the type-dependent parts at run time. They are smaller and compile faster, but every operation on a `T` is indirect.
- **Most production systems are hybrids.** .NET shares code for reference types and specializes for value types ([Kennedy and Syme, PLDI 2001](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)); Go shares code per "GC shape" and passes a dictionary ([Go 1.18 design](https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md)); Swift and GHC pass witnesses or dictionaries by default and specialize when the optimizer can see the types.
- **It needs a finite set of instances.** A function that calls itself at a bigger type (polymorphic recursion) would need infinitely many copies. SML forbids it, which is why MLton can monomorphize whole programs ([MLton](https://mlton.sourceforge.io/Monomorphise)); Rust and C++ stop at a recursion limit; Go rejects such programs.
- **It is what makes zero-cost abstraction work.** Once a generic `F: Fn` closure parameter is monomorphized, calls through it are direct and inlinable, which is [[Closure Conversion and Defunctionalization|defunctionalization]] done per call site at compile time.
- **Late 2026 is a turning point for Rust.** rustc deleted its old polymorphization pass in December 2024 ([MCP 810](https://github.com/rust-lang/compiler-team/issues/810)), and an accepted 2026 project goal proposes "monomorphic data, polymorphic code", forecasting 30% to 2x faster post-monomorphization work and up to half the instances gone ([Rust goal](https://goals.rust-lang.org/2026/polymorphization.html)).

## ***The Problem***
---
*A generic function is one piece of source that must run on values of different sizes, layouts and operations. Machine code has no such thing as "some type T", so the compiler has to decide where the knowledge about T lives: in the code itself, or in data passed at run time.*

Take this Rust function:

```rust
fn largest<T: PartialOrd + Copy>(xs: &[T]) -> T {
    let mut best = xs[0];
    for &x in xs {
        if x > best { best = x; }
    }
    best
}

fn main() {
    largest(&[3_i32, 9, 4]);       // T = i32: 4 bytes, signed integer compare
    largest(&[2.5_f64, 0.1]);      // T = f64: 8 bytes, floating-point compare
}
```

The two calls disagree on almost everything the machine cares about:

- **Size and stride.** `xs[i]` is at offset `4*i` for `i32` and `8*i` for `f64`. A single compiled body cannot hard-code either.
- **Registers.** On x86-64 an `i32` travels in a general-purpose register and an `f64` in an XMM register, so even the calling convention differs (see [[Calling Conventions and ABIs]]).
- **Operations.** `x > best` is a signed integer compare for one and an ordered floating-point compare for the other.

There are two ways out. Either make every `T` look the same at run time (a pointer to a boxed value, plus a table of operations), or compile a separate body for each `T` that is actually used. The first keeps one copy and pays at every operation. The second, monomorphization, pays once at compile time and in code size, and gets code that [[Classic Optimizations|inlining, constant folding]], [[Vectorization|vectorization]] and [[Bounds Check Elimination|bounds check elimination]] can see straight through.

## ***Foundations***
---
*Four ideas: the strategies for compiling polymorphism, why the set of instances is a reachability fixpoint, why polymorphic recursion can make that set infinite, and the difference between full monomorphization and selective specialization.*

### Four Ways to Compile a Generic Function

*Every language with generics picks one of these, or mixes them. The trade is always the same: one shared body with indirection, or many bodies with none.*

| Strategy | What the compiled code receives | Code copies | Cost per operation on `T` | Used by |
|---|---|---|---|---|
| **Erasure / uniform representation** | A pointer; every `T` is boxed to one word | One | Indirection, boxing allocation for primitives | Java generics, OCaml, unspecialized ML |
| **Dictionary passing** | An extra argument: a record of the functions the bounds promise | One | Indirect call through the dictionary | Haskell type classes ([Wadler and Blott](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)), Go's shared shapes |
| **Runtime type passing** | Type metadata plus witness tables giving size, alignment, copy, destroy and protocol methods | One | Indirect calls even for copy and move | Unspecialized Swift ([Rexin, LLVM Dev Mtg 2023](https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf)) |
| **Monomorphization** | Nothing extra; the type is baked into the copy | One per instance | None; fully optimizable | Rust, C++ templates, MLton, specialized Swift |

Wadler and Blott's 1989 paper is where dictionary passing comes from: a type-class constraint like `Eq a =>` becomes an extra parameter holding the `==` for `a`. Mark Jones showed in 1994 that the same programs could be compiled the other way, "by generating specialized versions of overloaded functions", and reported that "for all of the examples that we have tried so far, specialization actually leads to a reduction in the size of compiled programs" ([Jones, PEPM 1994](https://web.cecs.pdx.edu/~mpj/pubs/pepm94.html)), because specialized code no longer builds or passes dictionaries. That result is a useful corrective to the folk belief that monomorphization always bloats: it bloats when many instances are actually used.

### The Instantiation Set Is a Fixpoint

*The compiler cannot know which copies to make by looking at one function. It starts from the program's entry points and follows calls, substituting concrete types as it goes.*

Write $f\langle\tau\rangle$ for function $f$ instantiated at types $\tau$. The set of instances to compile is the smallest set $I$ that contains the roots and is closed under "the body of an instance mentions another instance":

$$
I \;=\; \mu X.\;\; \text{Roots} \;\cup\; \{\, g\langle \sigma[\tau/\alpha] \rangle \;\mid\; f\langle\tau\rangle \in X,\; \text{body}(f) \text{ mentions } g\langle\sigma\rangle \,\}
$$

In plain English: start with `main` (and anything else that must exist, like exported functions and statics). Look inside each instance you have. Every generic call you find, with the current type arguments substituted in, is another instance you need. Repeat until nothing new appears. rustc's guide gives the result for a tiny program as "`[main, banana, peach::<u64>]`" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/backend/monomorph.html)). This is a reachability problem over a call graph whose nodes are created on the fly, the same shape as the [[Control-Flow Analysis for Higher-Order Programs|control-flow analyses]] that discover which functions reach a call site.

Two things fall out of this definition. First, unreachable instances are never compiled, which is why monomorphization naturally does a kind of dead-code elimination. Second, the fixpoint needs to see every caller of a generic function, so monomorphization is whole-program in principle; real compilers approximate it per compilation unit and clean up duplicates at link time.

### Polymorphic Recursion Breaks Termination

*If a generic function calls itself at a larger type, the fixpoint above never stops growing. Languages that monomorphize either forbid this, cap it, or fall back to a shared representation.*

Haskell allows polymorphic recursion when the function has a type signature:

```haskell
data Nested a = Flat a | Nest (Nested [a])

depth :: Nested a -> Int
depth (Flat _) = 0
depth (Nest n) = 1 + depth n     -- recursive call at type [a], not a
```

Monomorphizing `depth` at `Int` needs `depth` at `[Int]`, which needs `depth` at `[[Int]]`, and so on forever. GHC is fine because it compiles `depth` once with a uniform representation. Monomorphizing compilers handle this case in different ways:

| Language | What happens |
|---|---|
| Standard ML | Forbidden by the type system. MLton's docs note that recursive polymorphic datatypes look like they need infinitely many instances, but "there are in fact only a finite number of instances" because SML has no polymorphic recursion ([MLton Monomorphise](https://mlton.sourceforge.io/Monomorphise)). |
| Rust | Type-checks, then rustc stops during instantiation with a "reached the recursion limit while instantiating" error. |
| C++ | Template instantiation depth is capped (`-ftemplate-depth` in GCC and Clang). |
| Go | Programs where recursion "can create an unbounded number of distinct types" are "non-monomorphisable" and rejected, because "all dictionaries must be known at compile time" ([Go 1.18 design](https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md)). |
| Research | Lutze, Schuster and Brachthäuser's OOPSLA 2025 algorithm detects polymorphic recursion "as cyclic flow" and supports monomorphization "only up to polymorphic recursion" ([Lutze et al.](https://pl.cs.uni-tuebingen.de/publications/lutze25simple)). |

### Monomorphization Versus Specialization

*Full monomorphization removes all polymorphism before code generation. Specialization makes extra fast copies for some types while keeping a general version around.*

- **Full monomorphization** (MLton, Rust, C++): after the pass, there is no polymorphic code at all. Every type is known, every layout fixed.
- **Selective specialization** (GHC's `SPECIALISE`, Swift's specializer and `@specialized`, the JIT-time instantiation of .NET value types): a polymorphic version always exists, and the compiler adds monomorphic copies where it judges, or is told, that they pay off.
- **Partial or shape-based sharing** (Go GC shapes, .NET reference types, Rust's 2026 polymorphic-codegen experiment): instances whose types look identical to the machine share one copy, and a small runtime argument fills in the rest.

The distinction matters for separate compilation. A selectively specializing compiler can ship a library as compiled polymorphic code and specialize only what it sees; a fully monomorphizing one has to ship the generic source (or an IR of it) so that downstream code can instantiate it. Rust ships MIR in `.rlib` metadata and C++ ships templates in headers for exactly this reason.

## ***How We Got Here***
---
*Generics started in the 1970s and 80s with explicit instantiation in CLU and Ada, became pervasive with C++ templates, were reformulated as dictionaries for Haskell, and were then compiled every possible way by ML, .NET, Rust, Swift and Go. The last few years have been about clawing back compile time and code size.*

```mermaid
timeline
    title Monomorphization and its alternatives
    1988 : Stroustrup, Parameterized Types for C++ (templates, one expansion per argument set)
    1989 : Wadler and Blott, type classes as dictionary passing
    1994 : Jones, dictionary-free overloading by partial evaluation
    2000 : MLton whole-program monomorphization then defunctionalization (ESOP 2000)
    2001 : Kennedy and Syme, .NET generics (share refs, specialize value types)
    2018 : rustc share-generics work (up to 30% of LLVM definitions duplicated)
    2022 : Go 1.18 GC-shape stenciling with dictionaries
    2024 : rustc deletes polymorphization (MCP 810, Dec 3)
    2025 : Lutze et al. OOPSLA, SE-0460 explicit specialization, GHC SPECIALISE expressions
    2026 : Rust polymorphic codegen goal, Embedded Swift vision update
```

- **C++ templates (1988).** Stroustrup's design chose expansion deliberately. He acknowledged that "Code space might [be] wasted by creating separate copies of functions that could have shared implementation", and that a table-based implementation "would trade run-time for compile and link time, but would be semantically equivalent" ([Stroustrup 1988](https://www.stroustrup.com/parameterized_types_1988.pdf)). He also contrasted the design with CLU and Ada, noting that Ada "had no inheritance mechanism". The Cfront and Borland compilers then disagreed for years on where the expanded copies should live (see [[#C++ Templates and the Linker|below]]).
- **Type classes (1989).** Wadler and Blott made overloading principled by translating each class constraint into a dictionary argument ([POPL 1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)). This became the default compilation strategy for Haskell and is why GHC still treats specialization as an optimization rather than the semantics.
- **Whole-program ML (2000).** MLton's design paper monomorphized the entire program first, which made the program simply typed and let a [[Control-Flow Analysis for Higher-Order Programs|0CFA]] analysis drive defunctionalization ([Cejtin, Jagannathan and Weeks](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf)).
- **.NET generics (2001).** Kennedy and Syme built generics into the CLR rather than erasing them, generating specialized code per value type lazily at JIT time and sharing code for reference types ([PLDI 2001](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)).
- **Rust (2015 onward).** Rust adopted C++-style monomorphization with type-checked bounds, which made generic code and closures zero-cost but made monomorphization a leading cause of slow builds. In 2018 rustc data suggested "we can avoid generating up to 30% of the LLVM definitions by only instantiating function monomorphizations once with a given crate graph" ([rust#48611](https://github.com/rust-lang/rust/pull/48611)), which led to share-generics.
- **Go (2022).** After a decade without generics, Go 1.18 shipped a deliberate middle ground: share code between types of the same "GC shape" and pass a dictionary ([Go 1.18 design](https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md)).

## ***How It Works***
---
*The mechanics differ by language, but every implementation has the same three parts: find the instances, generate code for each, and decide which copies can be shared or must be deduplicated.*

### A Worked Example in Rust

*Two calls to one generic function become two independent functions, each with the right compare instruction and stride, and each fully optimizable.*

For the `largest` example above, the collector finds `main`, `largest::<i32>` and `largest::<f64>`. Each gets its own symbol (mangled names include the type arguments) and its own LLVM function. Sketching only the loop's compare in LLVM IR:

```llvm
; largest::<i32>
%x         = load i32, ptr %p, align 4
%gt        = icmp sgt i32 %x, %best                 ; signed integer compare
%best.next = select i1 %gt, i32 %x, i32 %best
%p.next    = getelementptr i32, ptr %p, i64 1       ; stride 4 bytes
```

```llvm
; largest::<f64>
%x         = load double, ptr %p, align 8
%gt        = fcmp ogt double %x, %best              ; ordered float compare
%best.next = select i1 %gt, double %x, double %best
%p.next    = getelementptr double, ptr %p, i64 1    ; stride 8 bytes
```

Nothing in either function refers to "some T": the load width, the compare, the alignment and the pointer stride are all constants. That is what lets [[LLVM]] consider vectorizing the loop with packed compares, or remove the bounds checks once it can see the slice length. A dictionary-passing version would instead call `partial_cmp` through a function pointer and copy elements with a runtime size, and the vectorizer could do nothing with it.

The same mechanism turns closures into direct calls. `xs.iter().map(|x| x * 2).sum::<i32>()` instantiates `Map<Iter<i32>, {closure}>` and its `next`, where the closure has its own unique type, so the call to it is a known function that is inlined away (see [[Closure Conversion and Defunctionalization]]).

### The rustc Collector and Codegen Units

*rustc runs the instance fixpoint on MIR right before code generation, then sorts the instances into codegen units chosen to keep incremental rebuilds small.*

```mermaid
flowchart LR
    A["Typed MIR<br/>(generic bodies)"] --> B["Monomorphization collector<br/>roots: main, exported fns, statics"]
    B -->|"walk bodies, substitute<br/>type args, add neighbours"| B
    B --> C["Mono items<br/>main, largest::#lt;i32#gt;, largest::#lt;f64#gt;"]
    C --> D["Partitioner<br/>2 CGUs per module:<br/>stable non-generic + volatile generic"]
    D --> E["LLVM codegen<br/>per CGU, in parallel"]
    E --> F["Linker"]
```

- **Where it runs.** "The monomorphization collector is run just before MIR lowering and codegen", invoked from `codegen_crate` through the `collect_and_partition_mono_items` query ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/backend/monomorph.html)).
- **Partitioning.** The partitioner makes two codegen units (CGUs) per source module: "One is for “stable” i.e. non-generic code and the other is more volatile code i.e. monomorphized/specialized instances." Generic instances change whenever any caller changes, so isolating them keeps the stable half cached across [[Incremental Computation|incremental]] rebuilds.
- **Across crates.** If crate B uses crate A, A's non-generic functions are not recompiled in B; A's generic functions instantiated in B all land in a single CGU of B (same source). Each downstream crate therefore re-instantiates what it uses, which is where duplicate copies come from.
- **Share-generics.** To avoid that duplication, rustc can reuse an instance that an upstream crate already compiled instead of making its own copy. In current rustc the default is to share unless the build optimizes for speed: "Sharing instantiations means fewer copies, at the cost of leaving them opaque to speed optimizations. That is a good trade unless speed is what is asked for" ([rustc config.rs](https://raw.githubusercontent.com/rust-lang/rust/master/compiler/rustc_session/src/config.rs)). So debug and size-optimized builds share; `-O` release builds re-instantiate so each crate can inline.

### C++ Templates and the Linker

*C++ instantiates templates separately in every translation unit that uses them, emits each copy with "vague linkage", and leaves the linker to keep one. Programmers can take control with explicit instantiation.*

Because each `.cpp` file is compiled alone, two files that both use `std::vector<int>::push_back` both emit it. GCC's manual describes the two historical answers ([GCC, Template Instantiation](https://gcc.gnu.org/onlinedocs/gcc/Template-Instantiation.html)):

| Model | How duplicates are handled |
|---|---|
| **Borland** | "Borland C++ solved the template instantiation problem by adding the code equivalent of common blocks to their linker": every translation unit gets its own copy and the linker merges them. |
| **Cfront** | The AT&T translator "solved the template instantiation problem by creating the notion of a template repository": instances are recorded and compiled at link time if missing. |

"G++ implements the Borland model on targets where the linker supports it." On ELF this means each instance goes in its own COMDAT section group (LLVM's `linkonce_odr` linkage), and the linker keeps the first and discards the rest. The one-definition rule is what makes discarding safe: all copies are assumed identical.

That still costs compile time, since every translation unit compiled and optimized its copy before the linker threw most away. The manual's fix is explicit instantiation in one file plus `extern template` declarations elsewhere, e.g. `extern template int max (int, int);`; "Explicit instantiations can be used for the largest or most frequently duplicated instances."

A second, different kind of duplicate is two *different* instances that happen to compile to the same machine code, such as `Array<int>::operator[]` and `Array<float>::operator[]` when both element types are 4 bytes. Identical code folding (ICF) merges these. GCC's `-fipa-icf` folds members that don't depend on the template parameter but "does not work for member functions which depend on template parameters but happen to generate identical code"; gold's `--icf=all`, which works on whole sections and so needs `-ffunction-sections`, folded both the `int` and `float` versions to one address in the same experiment ([tetzank](https://tetzank.github.io/posts/identical-code-folding)). Aggressive ICF can make two distinct functions share an address, which breaks code that compares function pointers, so linkers also offer a "safe" mode. See [[Linking and LTO]].

### Whole-Program Monomorphization in MLton

*MLton removes all polymorphism from an entire SML program in one pass, which turns later analyses into simply typed problems.*

"Monomorphise is a translation pass from the XML IntermediateLanguage to the SXML IntermediateLanguage" ([MLton docs](https://mlton.sourceforge.io/Monomorphise)). It works in one traversal:

1. **Going down**, it keeps a cache for each polymorphic variable that maps a list of type arguments to a fresh name, consulting or extending it at every use.
2. **Going up**, "the monomorphiser duplicates a variable declaration for each entry in the cache." Functions in one mutually recursive `fun` group are duplicated together.
3. **Datatypes** are handled the same way: once the whole program is processed, "the monomorphiser duplicates each datatype declaration and its associated constructors." Termination relies on pruning: "It is crucial that the monomorphiser be allowed to drop unused constructors."

The payoff comes after. With every type known, MLton runs a flow analysis and [[Closure Conversion and Defunctionalization|defunctionalizes]] the program, turning calls through function values into `case` dispatches over a small set of known functions ([Cejtin, Jagannathan and Weeks](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf)). Lambda set specialization (PLDI 2023) pushes the same idea into the type system, so specializing a higher-order function on its function arguments becomes ordinary monomorphization ([Brandon et al.](https://cs.princeton.edu/~mpmilano/publication/lss/)).

### Hybrids in .NET, Go, Swift and GHC

*Most languages do not monomorphize everything. They group types that look the same to the machine, share code within each group, and pass a small runtime table for the rest.*

**.NET: share references, specialize values, instantiate lazily.** In the CLR "all reference types are compatible with each other" for layout and code generation, so `List<string>` and `List<Customer>` share one body, while primitive and struct instantiations get unshared code. Instantiation is lazy: "Instantiations of parameterized classes are loaded dynamically and the code for their methods is generated on demand." Shared code still needs exact types (for `new T[]`, casts), so the runtime precomputes per-instantiation dictionaries of type handles and fills them "lazily instead of at instantiation-time", because without them "the run-time lookups cause a huge slowdown" ([Kennedy and Syme](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)). Their Stack benchmark (seconds, lower is better) shows why value types are the ones worth specializing:

| Element type | Object-based (boxing) | Generic | Hand-specialized |
|---|---|---|---|
| `int` | 8.5 | 1.8 | 2.0 |
| `double` | 10.4 | 2.0 | 2.0 |
| `string` | 3.5 | 2.9 | 3.1 |
| `object` | 2.9 | 2.9 | 2.9 |

For value types the generic stack runs about 4 to 5 times faster than the boxing version and matches hand-written code; for reference types all three are about the same, so sharing costs nothing. See [[Value Types and Flattening]].

**Go: GC-shape stenciling with dictionaries.** "Two concrete types are in the same gcshape grouping if and only if they have the same underlying type or they are both pointer types." Go compiles one body per shape and passes a dictionary as an extra first argument. The dictionary holds the concrete type descriptors, derived types like `[]T`, sub-dictionaries for generic calls made inside, and itabs for method calls on type parameters, which are "implemented as a conversion of the receiver to the type bound interface" ([Go 1.18 design](https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md)).

```go
func Max[T cmp.Ordered](a, b T) T { if a > b { return a }; return b }

Max(1, 2)          // shape int     : its own body, compare inlined
Max(1.5, 2.5)      // shape float64 : its own body
Use[*Point](p)     // shape *uint8  : shared by every pointer type,
Use[*Buffer](b)    //                 methods called through the dictionary's itab
```

The consequence is that Go generics are fully specialized for basic types but behave like interfaces for pointer types. PlanetScale's Vicent Martí showed in 2022 that "the Go compiler cannot currently generate a function shape where methods are called through a pointer", so generic code calling methods on pointer or interface type arguments can be slower than plain interface code ([InfoQ](https://www.infoq.com/news/2022/04/go-generics-performance/)). An OOPSLA 2022 comparison of translations for Featherweight Generic Go found the expected split: "monomorphisation leads to better execution performance", while dictionary passing "produces smaller executables in less compilation time" ([Ellis et al.](https://arxiv.org/pdf/2208.06810)).

**Swift: runtime type passing by default, specialization as optimization.** Unspecialized Swift generics take type metadata and witness tables, so even copying a `T` is an indirect call through a value witness (see [[Swift Witness Tables and Resilience]] for the lowering); much engineering has gone into making those cheaper ([Rexin](https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf)). The SIL optimizer specializes generic calls when it can see the body, which across modules requires `@inlinable`. SE-0460 (accepted March 17, 2025, shipped in Swift 6.3) adds `@specialized(where ...)` to pre-build copies for chosen types; "the additional check-and-redispatch logic will be inserted at the start of the function", so unspecialized callers still reach the fast copy, through a check that is "dynamic, since it's on the callee's side of the ABI boundary" ([pitch thread](https://forums.swift.org/t/pitch-explicit-specialization/76967); [acceptance](https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583)).

```swift
extension Sequence where Element: BinaryInteger {
  @specialized(where Self == [Int])
  func sum() -> Double { reduce(0) { $0 + Double($1) } }
}
```

**GHC: dictionaries by default, `SPECIALISE` on request.** GHC compiles type-class code with dictionary passing and specializes overloaded functions at known types during optimization, or where a `SPECIALISE` pragma asks. GHC 9.14 lets the pragma take arbitrary expressions, e.g. `{-# SPECIALISE f @Int False :: Int -> Char #-}`, deprecates listing several signatures in one pragma, and adds `-Wuseless-specialisations` for pragmas that "would have no effect" ([GHC 9.14.1 notes](https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html)). Specializing on a value argument as well as a type is really [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]], which is the lens Jones used in 1994.

### Keeping Code Size Down

*In a monomorphizing language, programmers and toolchains have a small set of standard tricks to stop generic code from multiplying.*

- **Hoist the non-generic part.** Move everything that does not depend on `T` into an inner non-generic function, which "will only be instantiated once"; "the non-generic function can often be written neatly as an inner function within the generic function, as shown by the code for `std::fs::read`" ([Rust Performance Book](https://nnethercote.github.io/perf-book/compile-times.html)):

  ```rust
  pub fn read<P: AsRef<Path>>(path: P) -> io::Result<Vec<u8>> {
      fn inner(path: &Path) -> io::Result<Vec<u8>> {
          // open, size the buffer from metadata, read to end: compiled once
      }
      inner(path.as_ref())   // the only per-P code is this conversion
  }
  ```

- **Measure first.** "Generic functions are often the most important ones" for compile time because "they can be instantiated dozens or even hundreds of times in large programs"; `cargo llvm-lines` shows "which Rust functions cause the most LLVM IR to be generated" (same source).
- **Erase deliberately where speed doesn't matter.** `&dyn Trait` or `Box<dyn Fn>` in Rust, `std::function` in C++, turn a generic parameter into one shared body with a vtable. This is the programmer choosing dictionary passing for one parameter; [[Opaque Result Types and Type Erasure]] measures the gap against `impl Trait`.
- **Instantiate once, explicitly.** C++ `extern template`, as above.
- **Let the linker fold.** ICF merges identical instances; [[Linking and LTO|LTO]] can deduplicate across units, though the Rust 2026 goal notes that link-time deduplication "adds analysis cost and only suits release builds" ([Rust goal](https://goals.rust-lang.org/2026/polymorphization.html)).

## ***Where It Is Now***
---
*As of November 2026, the big systems languages are all moving toward the middle: Rust is experimenting with sharing code between instances, Swift is formalizing specialization, and Go's hybrid design is the default reference point for how to do it.*

- **Rust removed its first polymorphization pass.** The old pass only shared instances whose type parameters were *unused*. MCP 810 (opened November 22, 2024, accepted and closed December 3, 2024) deleted it because it broke the invariant that "entire MIR bodies are fully monomorphized and then they stay monomorphized", and a code search found no users: "I cannot find any actual users" ([MCP 810](https://github.com/rust-lang/compiler-team/issues/810)).
- **Rust's 2026 polymorphic codegen experiment.** An accepted 2026 project goal (owner Noah Lev, on the Fast Builds and Binary Size roadmaps) proposes "monomorphic data, polymorphic code": data layouts stay monomorphic, but instances with the same layout share one body, e.g. `foo::<&u32>` and `foo::<&String>`, with a hidden extended-vtable argument per type parameter carrying its `TypeId`, drop glue and trait methods. It cites rust-lang/rust build directories over 100 GB, expects post-monomorphization trait solving, codegen and linking to get 30% to 2x faster, and expects up to half of generated instances to disappear in many cases. The plan starts with an experimental `-Zpolymorphize` flag; the contributor position and reviews are listed as unfunded ([Rust goal](https://goals.rust-lang.org/2026/polymorphization.html)). This is Go's GC-shape idea arriving in Rust, per parameter and optional.
- **Rust shares generics by default in non-speed builds**, as described above ([config.rs](https://raw.githubusercontent.com/rust-lang/rust/master/compiler/rustc_session/src/config.rs)).
- **Swift.** `@specialized` (SE-0460) is in Swift 6.3. Embedded Swift, whose compilation model rests on the "lack of unspecialized generics", had its vision updated on August 11, 2026 to allow existentials with "minimal" metadata, while keeping full specialization of generics as a core restriction ([Swift forums](https://forums.swift.org/t/updating-the-embedded-swift-vision/88930)). Embedded Swift is the clearest current example of a language mode that is fully monomorphizing by design, because it cannot afford runtime metadata on microcontrollers.
- **GHC 9.14** generalized `SPECIALISE` to expressions and started deprecating the old multi-signature form, scheduled for removal in GHC 9.18 ([notes](https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html)).
- **Roc** names monomorphization as a part of its compiler that "needs a rewrite to fix lambda sets" in its Rust-to-Zig rewrite plan ([Feldman](https://gist.github.com/rtfeldman/77fb430ee57b42f5f2ca973a3992532f)).
- **Research.** *The Simple Essence of Monomorphization* (Lutze, Schuster and Brachthäuser, OOPSLA 2025) gives a type-based flow analysis "inspired by algebraic subtyping" that handles higher-rank and existential types, which were often assumed incompatible with monomorphization, and identifies a new form of polymorphic recursion through existentials, *polymorphic packing* ([Lutze et al.](https://pl.cs.uni-tuebingen.de/publications/lutze25simple)). *Meta-Monomorphizing Specializations* (Bruzzone and Cazzola, arXiv February 2026, revised April 2026) gets type-based specialization in stable Rust by "repurposing monomorphization through compile-time metaprogramming", matching or beating runtime `TypeId` dispatch on 16 micro-benchmarks ([arXiv 2602.12973](https://arxiv.org/abs/2602.12973)).

## ***Trade-offs & Open Problems***
---
*Monomorphization buys the best per-call code by paying in compile time, binary size, instruction cache, separate compilation and expressiveness. The open questions are mostly about getting the speed without paying all of that.*

| Choice | Gains | Pays |
|---|---|---|
| Full monomorphization | Fastest code; every layout and call known; enables inlining, vectorization, BCE | Compile time and binary size grow with instances; no polymorphic recursion; generic source must ship to users |
| Dictionary / witness passing | One copy; separate compilation; polymorphic recursion fine | Indirect call per operation; blocks inlining; boxing or runtime-sized copies |
| Shape-based sharing (Go, .NET refs, Rust 2026) | Most of the size win, specialized code for primitives | Hidden dictionary arguments; slower method calls through shared shapes |
| Selective specialization (GHC, Swift) | Fast where it matters, small elsewhere | Performance depends on what the optimizer could see; cross-module needs `@inlinable` or unfoldings |

Open problems:

- **Compile time is the dominant complaint.** Each Rust instance goes through [[Trait Solving|trait solving]], const evaluation and LLVM codegen separately ([Rust goal](https://goals.rust-lang.org/2026/polymorphization.html)). Whether polymorphic codegen can recover most of the cost without measurable slowdowns at run time is exactly what the 2026 experiment is meant to find out.
- **Parametricity leaks.** Sharing one body between types is only sound if the body cannot tell them apart. Rust's old pass stalled partly because `TypeId` breaks parametricity, and closures complicated finding unused parameters (same source). Any sharing scheme has to pass what the body might observe, which is why the 2026 design passes `TypeId` and drop glue explicitly.
- **Incremental and separate compilation.** A change to a generic function must reach every caller's copy in every downstream crate ([[Incremental Computation]]), and libraries cannot be shipped as compiled code alone. Swift's resilience model and .NET's JIT instantiation are two answers; ahead-of-time monomorphizing compilers mostly have none.
- **Code size versus speed is not monotone.** More copies can be slower once they spill out of the instruction cache, which is why [[Code Layout]] and [[Profile-Guided Optimization|PGO]] matter, and Jones found specialization shrinking programs that used few instances ([Jones](https://web.cecs.pdx.edu/~mpj/pubs/pepm94.html)). Deciding which instances to make, rather than making all of them, is a cost-model problem much like inlining heuristics, and a candidate for [[ML-Guided Optimization]].
- **Expressiveness.** Polymorphic recursion, higher-rank types and existentials push against finite instantiation. Lutze et al. extend the frontier but still stop at cycles ([OOPSLA 2025](https://pl.cs.uni-tuebingen.de/publications/lutze25simple)).
- **Static versus dynamic specialization.** JITs specialize at run time on observed types, through [[Inline Caches and Code Patching|inline caches]] and [[JIT Compilation|speculative compilation]], and can deoptimize when wrong. A "monomorphic call site" in a JIT is the dynamic cousin of a monomorphized instance, and .NET already blends the two by instantiating at JIT time.

## ***Resources***
---
*Primary papers and design documents first, then implementation docs, then practical guides.*

**Foundations and history**
- [Parameterized Types for C++](https://www.stroustrup.com/parameterized_types_1988.pdf): Stroustrup, USENIX C++ Conference 1988. Templates by expansion and the code-size trade.
- [How to Make Ad-Hoc Polymorphism Less Ad Hoc](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf): Wadler and Blott, POPL 1989. Type classes as dictionary passing.
- [Dictionary-Free Overloading by Partial Evaluation](https://web.cecs.pdx.edu/~mpj/pubs/pepm94.html): Jones, PEPM 1994. Specializing away dictionaries, with smaller programs.
- [Flow-Directed Closure Conversion for Typed Languages](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf): Cejtin, Jagannathan and Weeks, ESOP 2000. MLton's monomorphize-then-defunctionalize design.
- [Design and Implementation of Generics for the .NET Common Language Runtime](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf): Kennedy and Syme, PLDI 2001.

**Research**
- [The Simple Essence of Monomorphization](https://pl.cs.uni-tuebingen.de/publications/lutze25simple): Lutze, Schuster and Brachthäuser, OOPSLA 2025.
- [Generic Go to Go: Dictionary-Passing, Monomorphisation, and Hybrid](https://arxiv.org/pdf/2208.06810): Ellis, Zhu, Yoshida and Song, OOPSLA 2022.
- [Better Defunctionalization through Lambda Set Specialization](https://cs.princeton.edu/~mpmilano/publication/lss/): Brandon et al., PLDI 2023.
- [Meta-Monomorphizing Specializations](https://arxiv.org/abs/2602.12973): Bruzzone and Cazzola, arXiv 2026.

**Implementations**
- [rustc dev guide: Monomorphization](https://rustc-dev-guide.rust-lang.org/backend/monomorph.html); [MCP 810: remove polymorphization](https://github.com/rust-lang/compiler-team/issues/810); [Rust 2026 goal: polymorphic code generation experiment](https://goals.rust-lang.org/2026/polymorphization.html); [rust#48611](https://github.com/rust-lang/rust/pull/48611) (share-generics motivation).
- [GCC: Template Instantiation](https://gcc.gnu.org/onlinedocs/gcc/Template-Instantiation.html). Borland vs Cfront models, `extern template`.
- [MLton: Monomorphise](https://mlton.sourceforge.io/Monomorphise).
- [Go 1.18 Implementation of Generics via Dictionaries and Gcshape Stenciling](https://go.googlesource.com/proposal/+/master/design/generics-implementation-dictionaries-go1.18.md).
- [SE-0460 Explicit Specialization pitch](https://forums.swift.org/t/pitch-explicit-specialization/76967) and [acceptance](https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583); [Updating the Embedded Swift vision](https://forums.swift.org/t/updating-the-embedded-swift-vision/88930) (Aug 2026); [Compact Value Witnesses in Swift](https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf) (Rexin, LLVM Dev Mtg 2023).
- [GHC 9.14.1 release notes](https://downloads.haskell.org/ghc/9.14.1/docs/users_guide/9.14.1-notes.html). `SPECIALISE` expressions.

**Practical guides**
- [The Rust Performance Book: Compile Times](https://nnethercote.github.io/perf-book/compile-times.html): Nethercote. `cargo llvm-lines` and the inner-function trick.
- [Identical Code Folding](https://tetzank.github.io/posts/identical-code-folding): folding template instances with GCC and gold.
- [Go generics performance](https://www.infoq.com/news/2022/04/go-generics-performance/): InfoQ, April 2022, on PlanetScale's analysis.

## ***Related Notes***
---
*Where generics are typed, what monomorphization enables, and the other ways compilers specialize code.*

- [[Type Systems and Inference]] — Parametric polymorphism, Hindley-Milner and the overview of generics strategies this note expands.
- [[Closure Conversion and Defunctionalization]] — Monomorphized closure types make calls static; MLton and lambda sets monomorphize before defunctionalizing.
- [[Control-Flow Analysis for Higher-Order Programs]] — The flow analysis MLton runs on the monomorphized program.
- [[Classic Optimizations]] — Inlining and constant folding that only work once types are concrete.
- [[Vectorization]] — Needs known element types and strides.
- [[Bounds Check Elimination]] — Specialization exposes constant lengths to the prover.
- [[Value Types and Flattening]] — Why .NET specializes generics for value types and shares them for references.
- [[Calling Conventions and ABIs]] — Why an `i32` and an `f64` cannot share one compiled body.
- [[Linking and LTO]] — COMDAT deduplication, identical code folding and link-time cleanup of duplicate instances.
- [[Incremental Computation]] — Why a generic edit spreads across every crate that instantiates it.
- [[Build Systems]] — Monomorphization as a major driver of Rust and C++ build times.
- [[Code Layout]] — More copies means more instruction-cache pressure.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Specialization on values as well as types; Jones's 1994 framing.
- [[Inline Caches and Code Patching]] — Dynamic specialization: monomorphic call sites at run time.
- [[JIT Compilation]] — Speculative specialization on observed types, and .NET's JIT-time instantiation.
- [[Compiler Pipeline]] — Where rustc's collector sits, between MIR and LLVM.
- [[LLVM]] — The back end that optimizes each Rust and C++ instance.
- [[Profile-Guided Optimization]] — Profiles can say which instances are hot enough to specialize.
- [[ML-Guided Optimization]] — Learned cost models for which instances and inlines to make.
- [[Closed-World AOT Compilation]] — .NET Native AOT pre-generates every struct generic instance because no JIT can make them later.
- [[Multi-Stage Programming]] — Programmer-controlled specialization: staging generalizes compile-time instantiation to any static value.
- [[Virtual and Interface Dispatch]] — The other side of the choice: `dyn` vtables, itabs and interface tables, and when compilers devirtualize them.
- [[Swift Witness Tables and Resilience]] — Swift's runtime type passing in detail: metadata, value and protocol witness tables, existentials and resilience.
- [[Generic Variance and Reified Casts]] — What erasure and shared reified code mean for casts and `instanceof T`, and Kotlin's per-call-site reification by inlining.
- [[Opaque Result Types and Type Erasure]] — `impl Trait` and `some P` hide a type but still monomorphize; `dyn Trait`, `any P` and `std::function` erase it.
- [[Existential Specialization]] — Cloning per concrete type for erased values: Swift's existential specializer and LLVM function specialization on a constant vtable.
- [[Function Specialization]] — Optional cloning per constant value, guarded by a cost model, where monomorphization's cloning per type is mandatory.
- [[Inlining]] — Inline decisions on monomorphized code, and why Rust's `#[inline]` is about cross-crate availability.
- [[Trait Solving]] — The proof search that picks which impl each instance uses.
- [[Enum Dispatch]] — Inlinable calls over a mixed collection, where monomorphization needs one type per call site.
