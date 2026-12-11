---
tags:
  - compilers
  - runtimes
  - generics
  - variance
  - type-erasure
  - reified-generics
  - checkcast
  - jvm
  - dotnet
  - kotlin
  - dart
status: complete
sources:
  - https://www.cs.cornell.edu/andru/papers/popl97/node19.html
  - https://sites.cs.ucsb.edu/~ckrintz/papers/gj-oopsla.pdf
  - https://homepages.inf.ed.ac.uk/wadler/fool/program/final/14/14_Paper.pdf
  - https://bibtex.github.io/ECOOP-2002-IgarashiV.html
  - https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf
  - https://learn.microsoft.com/en-us/archive/blogs/rmbyers/generic-type-parameter-variance-in-the-clr
  - https://learn.microsoft.com/en-us/archive/blogs/csharpfaq/covariance-and-contravariance-faq
  - https://learn.microsoft.com/en-ca/dotnet/standard/generics/covariance-and-contravariance
  - https://ericlippert.com/2007/10/17/covariance-and-contravariance-in-c-part-2-array-covariance/
  - https://learn.microsoft.com/en-us/archive/blogs/ericlippert/why-is-covariance-of-value-typed-arrays-inconsistent
  - https://learn.microsoft.com/en-us/archive/blogs/cburrows/the-performance-of-arrays
  - https://www.red-gate.com/simple-talk/blogs/subterranean-il-generics-and-array-covariance
  - https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html
  - https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Span.cs.html
  - https://source.dot.net/System.Private.Reflection.Execution/Internal/Reflection/Execution/TypeLoader/TypeCast.cs.html
  - https://jurakovic.github.io/runtime/shared-generics
  - https://devblogs.microsoft.com/dotnet/?p=60786
  - https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10
  - https://builds.shipilev.net/patch-openjdk-lilliput/src/hotspot/share/opto/parseHelper.cpp.sdiff.html
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2023-June/065924.html
  - https://infoscience.epfl.ch/record/227019/files/unsound-oopsla.pdf
  - https://www.microsoft.com/en-us/research/?p=145182
  - https://arxiv.org/abs/1605.05274v2
  - https://arxiv.org/pdf/2408.10804
  - https://kotlinlang.org/docs/generics.html
  - https://kotlinlang.org/docs/inline-functions.html
  - https://github.com/JetBrains/kotlin/blob/master/spec-docs/reified-type-parameters.md
  - https://scala-lang.org/api/docs/other-new-features/type-test.html
  - https://dart.dev/blog/dart-declaration-site-variance
  - https://github.com/dart-lang/language/issues/524
  - https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html
  - https://inside.java/2026/04/19/generics-optimization/
  - https://slides.nipafx.dev/java-next/2026-10-02-jcp/
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Variance in Three Rules|Variance in Three Rules]]
    - [[#Positions Decide Variance|Positions Decide Variance]]
    - [[#Declaration-Site Versus Use-Site|Declaration-Site Versus Use-Site]]
    - [[#Erase, Reify, or Specialize|Erase, Reify, or Specialize]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Covariant Array Stores|Covariant Array Stores]]
    - [[#Erasure on the JVM: Inserted Casts, Bridges and Heap Pollution|Erasure on the JVM: Inserted Casts, Bridges and Heap Pollution]]
    - [[#Reified Generics in the CLR|Reified Generics in the CLR]]
    - [[#Variant Interface Casts in .NET|Variant Interface Casts in .NET]]
    - [[#Kotlin Reified Type Parameters|Kotlin Reified Type Parameters]]
    - [[#Other Designs: Dart, Scala, TypeScript|Other Designs: Dart, Scala, TypeScript]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Generics plus subtyping raise one question: when is `Box<Cat>` usable as a `Box<Animal>`? The answer (variance) decides which casts a runtime must check, and whether the runtime even knows the type arguments (erasure versus reification) decides whether it can.*

- **Variance.** A generic type can be covariant (`out`: `Source<String>` is a `Source<Object>`), contravariant (`in`: `Comparator<Object>` is a `Comparator<String>`) or invariant. Read-only positions allow covariance, write-only positions allow contravariance, and anything mutable in both directions must be invariant.
- **Covariant arrays are the famous exception.** Java and the CLR let `String[]` be used as `Object[]`, so every reference store into an array needs a run-time check (`aastore` on the JVM, `StelemRef` in CoreCLR). Eric Lippert called this kind of covariance "broken"; it survives for compatibility, and JITs spend effort removing the checks.
- **Erasure (JVM).** `List<String>` becomes `List` in bytecode; javac inserts a `checkcast String` where a value comes out and generates bridge methods for overriding. The cast happens at the *use*, so an unchecked cast can put an `Integer` into a `List<String>` and fail much later ("heap pollution").
- **Reification (.NET, Dart).** Every object carries its exact generic type, so `(List<string>)o` is really checked. The CLR shares one compiled body across reference instantiations and looks type arguments up in lazily filled dictionaries; variant interface casts go to a slow path with a global cast cache.
- **Kotlin's middle way.** A `reified` type parameter is only allowed on `inline` functions: the compiler pastes the body into each call site with `T` replaced, so `x is T` becomes a plain `instanceof` of the concrete class.
- **Late 2026.** Java has value classes in preview for JDK 28 but no specialized generics yet; .NET 11 uses a successful covariant array store as proof that the index is in bounds; Dart's statically checked variance is still an experiment.

---

## ***The Problem***

---

*Subtyping says "an Animal can stand in for a Cat"; generics say "write List once for every element type". Combining them is where unsound programs, run-time checks and confusing compiler errors come from.*

Three concrete questions every language with generics and subtyping must answer:

| Question | Example | Why it is hard |
|---|---|---|
| Is a container of subtypes a subtype of the container? | Can `List<String>` be passed where `List<Object>` is expected? | If yes, the callee can `add(42)` and corrupt the caller's list |
| Can a cast check the type argument? | `(List<String>) obj` | Only if the object remembers its type argument at run time |
| Can generic code test or create its type parameter? | `x instanceof T`, `new T[n]` | Needs `T` at run time, which erasure throws away |

The first question has a known safe answer (variance, below). The second and third are about **implementation**: whether the runtime keeps type arguments. Java chose not to, for migration compatibility with pre-generic libraries ([GJ, OOPSLA 1998](https://sites.cs.ucsb.edu/~ckrintz/papers/gj-oopsla.pdf)); .NET chose to, so that "all objects carry 'exact' runtime type information" ([Kennedy and Syme, PLDI 2001](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)). Each choice moves type checks to different places in the generated code, which is what this note follows.

The checks themselves are subtype tests, so their cost is the subject of [[Subtype Checking]]; this note is about *which* checks exist and why.

---

## ***Foundations***

---

*Four ideas: the three variance rules, the "positions" argument that tells you which rule is safe, the two places a language can let you write variance, and the three ways to compile generics.*

### Variance in Three Rules

*Variance says how subtyping on type arguments lifts to subtyping on the generic type. A type constructor C can preserve, reverse or ignore the order.*

$$
\begin{aligned}
\text{covariant:} &\quad S <: T \;\Rightarrow\; C\langle S\rangle <: C\langle T\rangle \\
\text{contravariant:} &\quad S <: T \;\Rightarrow\; C\langle T\rangle <: C\langle S\rangle \\
\text{invariant:} &\quad C\langle S\rangle <: C\langle T\rangle \iff S = T
\end{aligned}
$$

*In words: a covariant container of Cats is a container of Animals; a contravariant consumer of Animals is a consumer of Cats; an invariant one relates only to itself.*

Function types are the model for all of this. A function that accepts any Animal and returns a Cat can be used where a function from Cat to Animal is expected:

$$
S_1 \to T_1 \;<:\; S_2 \to T_2 \iff S_2 <: S_1 \;\wedge\; T_1 <: T_2
$$

*In words: parameters are contravariant (the replacement must accept at least as much), results are covariant (it must return no more than promised).*

### Positions Decide Variance

*A type parameter is safe to make covariant only if it appears where values come out, and contravariant only where values go in. Mutable storage is both, so it must be invariant.*

Treat each occurrence of `T` as having a sign: a method result is $+$, a method parameter is $-$, and signs multiply when types nest (a parameter whose type is itself a function flips again):

| Outer position | Inner position | Combined |
|---|---|---|
| $+$ (result) | $+$ | $+$ |
| $+$ | $-$ | $-$ |
| $-$ (parameter) | $-$ | $+$ |

A parameter declared `out T` may only occur in $+$ positions, `in T` only in $-$ positions. This is the rule C#, Kotlin and Scala check when you write `interface IEnumerator<out T> { T Current { get; } }`; Rick Byers' 2005 summary puts it as "it's always safe to use a covariant type as an output... and a contravariant type as an input" ([Byers, 2005](https://learn.microsoft.com/en-us/archive/blogs/rmbyers/generic-type-parameter-variance-in-the-clr)).

An array has `get(i): T` (a $+$ use) and `set(i, T)` (a $-$ use), so the only statically safe choice is invariant. Kotlin follows this: "`Array<T>` is invariant in `T`" ([Kotlin docs](https://kotlinlang.org/docs/generics.html)). Java and C# made arrays covariant anyway and pay with a run-time check on every store.

### Declaration-Site Versus Use-Site

*Variance can be written once on the type's declaration (C#, Kotlin, Scala, Dart's experiment) or at each place the type is used (Java wildcards, Kotlin projections).*

| | Declaration-site | Use-site |
|---|---|---|
| Written as | `interface Source<out T>` | `List<? extends Number>`, Kotlin `Array<out Any>` |
| Checked | Once, against the declaration's members | At each use; members that would break it are hidden |
| Good for | Types that are naturally read-only or write-only (`IEnumerable`, `Comparator`) | Types used both ways in different places (`List`, arrays) |
| Cost to programmer | Must design types split into reader and writer halves | Wildcards in every signature (Java's "PECS": producer `extends`, consumer `super`) |

Use-site variance is an existential type in disguise. `List<? extends Number>` means "a `List<X>` for some unknown `X <: Number`", so you can read `Number`s but can add nothing except `null`; javac's *wildcard capture* gives the unknown `X` a fresh name so a generic helper can work on it ([Torgersen, Ernst, Hansen, FOOL 2005](https://homepages.inf.ed.ac.uk/wadler/fool/program/final/14/14_Paper.pdf)). The same paper calls the "read-only" reading of covariance "somewhat misleading", since such a list still allows `clear()`; Kotlin's docs agree that "The only thing guaranteed by wildcards (or other types of variance) is type safety" ([Kotlin docs](https://kotlinlang.org/docs/generics.html)).

### Erase, Reify, or Specialize

*There are three ways to compile a generic type, and each fixes what a cast can check at run time.*

| Strategy | Run-time representation of `List<String>` | `(List<String>) o` checks | `x instanceof T` | Used by |
|---|---|---|---|---|
| **Erasure** | `List` | Only `List` | Not allowed (unchecked) | Java, Kotlin and Scala on the JVM |
| **Reification with shared code** | `List<String>` type handle; code shared with other reference instantiations | Full type, including variance | Allowed; `T` looked up at run time | .NET, Dart |
| **Specialization** | A separate type per instantiation, no subtyping between them | Rarely needed (no run-time generic subtyping) | Resolved at compile time | C++, Rust ([[Monomorphization]]) |
| **Inline reification** | Erased, but the body is copied per call site | Only for the inlined function's `T` | Allowed in `inline fun <reified T>` | Kotlin |

How these strategies lay out values and share code is covered in [[Monomorphization]] and [[Value Types and Flattening]]; this note stays with casts and variance.

---

## ***How We Got Here***

---

*Covariant arrays predate generics; erasure was a compatibility decision; reified generics were a deliberate counter-design; variance annotations arrived years after the generics they annotate.*

```mermaid
timeline
    title Variance and generic casts
    1996 : Java 1.0 arrays are covariant, every reference store is checked at run time
    1998 : GJ (Bracha, Odersky, Stoutamire, Wadler) - generics by erasure, inserted casts, bridge methods
    2001 : Kennedy and Syme design .NET generics with exact run-time types (PLDI)
    2002 : Igarashi and Viroli, variance-based subtyping for parametric types (ECOOP)
    2004 : Java 5 ships generics with wildcards (use-site variance)
    2005 : .NET 2.0 generics, IL supports +/- variance but C# does not expose it
    2007 : Kennedy and Pierce show nominal subtyping with variance is undecidable in general
    2010 : C# 4 and .NET Framework 4 add in/out on interfaces and delegates
    2016 : Amin and Tate - Java and Scala's type systems are unsound
    2017 : Grigore - Java subtype checking is Turing complete; TypeScript 2.6 adds strictFunctionTypes
    2019 : Dart's declaration-site variance experiment
    2024 : Kotlin's type system shown unsound via declaration-site variance
    2026 : Java value classes in preview for JDK 28, specialized generics still future work
```

- **Covariant arrays (1990s).** Myers, Bank and Liskov noted that Java's array rule "does allow subtypes that are covariant", that the store check "is in fact made by the Java runtime", and that the motivation "seems to be that it is better to check stores at runtime than to copy the entire array" ([POPL 1997](https://www.cs.cornell.edu/andru/papers/popl97/node19.html)). The CLR copied the rule; Lippert says it was added "because Java requires it" ([Lippert, 2007](https://ericlippert.com/2007/10/17/covariance-and-contravariance-in-c-part-2-array-covariance/)).
- **GJ and erasure (1998).** The GJ translation "erases all type parameters, maps type variables to their bounds, and inserts casts where needed", plus "bridge methods to ensure overriding works correctly". Its promise: "no cast inserted by the compiler will ever fail", void if the compiler warns "unchecked". GJ kept no run-time type information, admitting reification "is arguably more expressive", so that "new code will run with old libraries" ([OOPSLA 1998](https://sites.cs.ucsb.edu/~ckrintz/papers/gj-oopsla.pdf)).
- **.NET's answer (2001).** Kennedy and Syme criticized erasure because types become "non-exact" under reflection and casts, primitive instantiations are disallowed, and `new T[]` is impossible ([PLDI 2001](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)).
- **Variance enters (2002-2010).** Igarashi and Viroli's variant parametric types ([ECOOP 2002](https://bibtex.github.io/ECOOP-2002-IgarashiV.html)) were the starting point for Java's wildcards; the first versions "used a syntax similar to" theirs before the design was unified into `?` with bounds ([Torgersen et al.](https://homepages.inf.ed.ac.uk/wadler/fool/program/final/14/14_Paper.pdf)). The CLR had IL variance from version 2.0, written `+` and `-`, but "C# and VB do not" use it ([Byers, Feb 2005](https://learn.microsoft.com/en-us/archive/blogs/rmbyers/generic-type-parameter-variance-in-the-clr)); C# 4.0 exposed it, and "a set of interfaces and delegates in .NET Framework 4 have been updated to become variant" ([C# FAQ, 2010](https://learn.microsoft.com/en-us/archive/blogs/csharpfaq/covariance-and-contravariance-faq)).
- **The theory bites back (2007-2024).** Kennedy and Pierce showed the general problem of nominal subtyping with variance is undecidable, and left Java and Scala open ([FOOL 2007](https://www.microsoft.com/en-us/research/?p=145182)); Grigore closed it for Java with "a reduction from the halting problem of Turing machines to subtype checking in Java" ([arXiv 2016, POPL 2017](https://arxiv.org/abs/1605.05274v2)). Amin and Tate built Java and Scala programs that convert any type to any type ([OOPSLA 2016](https://infoscience.epfl.ch/record/227019/files/unsound-oopsla.pdf)), and Kinsbruner, Peleg and Itzhaky did the same for Kotlin using declaration-site variance instead of null ([arXiv 2024](https://arxiv.org/pdf/2408.10804)).

---

## ***How It Works***

---

*Each subsection follows one mechanism down to the instructions a runtime executes.*

### Covariant Array Stores

*Because `String[]` may be viewed as `Object[]`, a store of a reference into an array must check the value's class against the array's actual element type. Runtimes make the common case one or two compares and teach the JIT to delete the rest.*

On JDK 21.0.13 (run while writing this note):

```java
Object[] objs = new String[1];
objs[0] = Integer.valueOf(1);    // aastore: Integer is not a String
// java.lang.ArrayStoreException: java.lang.Integer
```

The same program in C# throws `ArrayTypeMismatchException` ([C# FAQ](https://learn.microsoft.com/en-us/archive/blogs/csharpfaq/covariance-and-contravariance-faq)).

**CoreCLR's store helper.** `StelemRef` is managed C# in `CastHelpers.cs` ([source](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html)):

```mermaid
flowchart TD
    A["arr[i] = obj"] --> B{"obj == null?"}
    B -- yes --> S["store"]
    B -- no --> C{"element type == obj's exact type?"}
    C -- yes --> S
    C -- no --> D{"arr's type is exactly object[]?"}
    D -- yes --> S
    D -- no --> E{"CastCache hit: CanCast?"}
    E -- yes --> S
    E -- no --> F["full cast check (NoCacheLookup)"]
    F -- castable --> S
    F -- not castable --> X["throw ArrayTypeMismatchException"]
```

*In words: null, an exact match, or a real `object[]` need no subtype test; anything else consults the same global cast cache that serves variant interface casts, and only a miss runs the full check.*

Two related rules keep the system sound:

- **Getting a reference to an element must be exact.** `ldelema` hands out a pointer that can write, so "the instruction's type argument must match the run-time array type *exactly*"; the `readonly.` prefix relaxes this for read-only uses ([Cooper, 2010](https://www.red-gate.com/simple-talk/blogs/subterranean-il-generics-and-array-covariance)). `Span<T>` follows the same logic: its array constructor runs `if (!typeof(T).IsValueType && array.GetType() != typeof(T[]))` and throws `ArrayTypeMismatchException` for a covariantly viewed array ([Span.cs](https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Span.cs.html)).
- **Value-type arrays never need it.** An `int[]` can't be viewed as an array of anything with a different representation, so the runtime "isn't going to have to perform that check" ([Burrows, 2010](https://learn.microsoft.com/en-us/archive/blogs/cburrows/the-performance-of-arrays)). That gave the old workaround of wrapping references in a one-field struct: in Burrows' 2010 x86 test, storing `Derived` objects into a `Base[]` took about 2,500 ms and into an array of `Reference<Base>` structs about 600 ms; for exact-type stores on 64-bit the gap almost vanished, and he warned readers to measure.

**HotSpot's C2.** The JIT treats the check as removable. `Parse::array_store_check` skips it for a `null` value ("There's never a type check on null values"), and, because the array's static type is "usually INexact", it will "Heroically cast array_klass to EXACT array and uncommon-trap if the cast fails", guarded by `MonomorphicArrayCheck` and a trap-count limit ([parseHelper.cpp](https://builds.shipilev.net/patch-openjdk-lilliput/src/hotspot/share/opto/parseHelper.cpp.sdiff.html)). Once the array type is exact, the check can fold to a constant; a 2023 regression (JDK-8310299) stopped that folding for freshly allocated arrays whose element class has subclasses, and was fixed ([Westrelin, hotspot-compiler-dev, June 2023](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2023-June/065924.html)). The uncommon trap is the mechanism in [[Deoptimization and Speculation]].

### Erasure on the JVM: Inserted Casts, Bridges and Heap Pollution

*With erasure the JVM never sees a type argument. javac checks generics statically, then emits ordinary bytecode with a cast at every point where an erased value flows back into typed code.*

Source, compiled and disassembled with javac/javap 21.0.13:

```java
static String first(List<String> xs) { return xs.get(0); }

interface Box<T> { T get(); }
static final class StrBox implements Box<String> {
    public String get() { return "hi"; }
}
```

```text
static java.lang.String first(java.util.List<java.lang.String>);
  0: aload_0
  1: iconst_0
  2: invokeinterface List.get:(I)Ljava/lang/Object;   // erased: returns Object
  7: checkcast     java/lang/String                    // inserted by javac
 10: areturn

final class Erase$StrBox implements Erase$Box<java.lang.String> {
  public java.lang.String get();          // the method you wrote
    0: ldc "hi"
    2: areturn
  public java.lang.Object get();          // bridge: overrides erased Box.get()
    0: aload_0
    1: invokevirtual get:()Ljava/lang/String;
    4: areturn
}
```

*In words: `List.get` returns `Object` in bytecode, so javac adds `checkcast String`; and since `Box.get()` erases to `Object get()`, javac adds a second, synthetic `get` with that descriptor that forwards to yours, so virtual calls through `Box` still reach it.*

**Heap pollution.** A cast to a type parameter compiles to nothing, so the bad value travels until some inserted cast meets it (same compiler, run):

```java
@SuppressWarnings("unchecked")
static <T> T unsafeCast(Object o) { return (T) o; }      // bytecode: aload_0; areturn

List<Integer> ints = new ArrayList<>(List.of(1, 2));
List<String> strs = unsafeCast(ints);   // only checkcast List: passes
strs.size();                            // fine: 2
String s = strs.get(0);                 // checkcast String: ClassCastException here
```

The exception names the line that *read* the list, not the line that lied. This is GJ's "cast-iron guarantee" failing exactly where it said it would: after an unchecked warning.

**What the compiler still allows.** javac 21 accepts `c instanceof List<String>` when `c` is a `Collection<String>` (the type argument is already known, so only `List` is tested) and rejects `o instanceof List<String>` on an `Object` with "Object cannot be safely cast to List<String>" (tested locally). Kotlin has the same rule: `ints is List<Int>` is an error, `something is List<*>` is fine, and `foo as List<String>` is an unchecked cast ([Kotlin docs](https://kotlinlang.org/docs/generics.html)).

**Why the unsoundness results are not crashes.** Amin and Tate's `coerce` turns an `Integer` into a `String` with no cast in source, yet "a ClassCastException is thrown inside the main method", because the JVM implements generics "through type erasure and type casts", which "causes the JVM to catch the error before it can directly cause severe problems" ([OOPSLA 2016](https://infoscience.epfl.ch/record/227019/files/unsound-oopsla.pdf)). The inserted `checkcast`s are a safety net under javac's type system. The paper notes ecj and a JDK 9 build already rejected the program; javac 21.0.13 rejects it too ("inference variable B has incompatible bounds"), tested locally.

### Reified Generics in the CLR

*In .NET every object knows its full generic type, so a cast to `List<string>` is a real check. To avoid compiling a copy of every method per type, the runtime shares code across reference types and fetches type arguments from per-instantiation dictionaries.*

Kennedy and Syme's design, still the basis of CoreCLR ([PLDI 2001](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)):

- **Exact types.** "Each object carries with it full type information", so a downcast from `object` to the wrong `List<...>` "raises an InvalidCastException".
- **Sharing.** Code for `List<string>` and `List<object>` is the same machine code, because "all reference types are compatible with each other"; value-type instantiations get their own code.
- **Dictionaries.** Shared code can't hard-code `T`, so class type arguments are found "via the this pointer"; type handles live in the vtable, and the dictionary is filled "lazily instead of at instantiation-time".

In today's CoreCLR the shared instantiation uses the placeholder type `__Canon` (`Method<object>` and `Method<string>` both run `Method<__Canon>`); a generic dictionary is "a data structure used by shared generic code to fetch instantiation-specific information", reached from `m_pPerInstInfo`, with slots that start `NULL` and are filled on demand; in the current design a full layout is expanded instead of spilling into slower helper lookups ([BOTR "Shared Generics", unofficial rendering of dotnet/runtime docs/design/coreclr/botr/shared-generics.md](https://jurakovic.github.io/runtime/shared-generics)). So `typeof(T)`, `new T[]`, `default(T)` and `x is T` inside shared code each cost a dictionary load plus whatever check follows.

That is why the JIT works hard to know exact types inside shared generic code. .NET 10 extended guarded devirtualization to virtual calls "in a shared generic context", taking a `GenericEquals` benchmark from 2.816 ns to 1.511 ns ([Performance Improvements in .NET 10](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10)), and .NET 11 devirtualizes generic virtual methods even in "the shared `string` case", 7.166 ns to 1.764 ns ([Performance Improvements in .NET 11, Sep 2026](https://devblogs.microsoft.com/dotnet/?p=60786)). How such calls are dispatched is in [[Virtual and Interface Dispatch]].

### Variant Interface Casts in .NET

*Reification plus variance means "is a `List<string>` an `IEnumerable<object>`?" must be answered at run time by walking type arguments. CoreCLR keeps the common interface test a flat scan and sends the variant cases to a cached slow path.*

C#, written for illustration (not compiled here: no .NET SDK on this machine); the comments give the behavior the Microsoft docs describe:

```csharp
IEnumerable<object> a = new List<string>();  // OK: IEnumerable<out T>
IEnumerable<object> b = new List<int>();     // compile error: variance needs reference types
object o = new List<string>();
bool c = o is IEnumerable<object>;           // true, decided at run time by variance
bool d = o is IList<object>;                 // false: IList<T> is invariant
```

The rules the runtime enforces:

- "Variant type parameters are restricted to generic interface and generic delegate types", and "Variance applies only to reference types; if you specify a value type for a variant type parameter, that type parameter is invariant" ([.NET docs](https://learn.microsoft.com/en-ca/dotnet/standard/generics/covariance-and-contravariance)). The value-type rule is a representation rule: an `int` is not a pointer, so `IEnumerable<int>` can't be reused as `IEnumerable<object>` without boxing every element.
- The comparison is argument by argument. NativeAOT's `TypeParametersAreCompatible` reads each parameter's declared variance and requires equality for invariant parameters, `source <: target` for covariant ones, and the swapped test for contravariant ones ([TypeCast.cs](https://source.dot.net/System.Private.Reflection.Execution/Internal/Reflection/Execution/TypeLoader/TypeCast.cs.html)). The check recurses, so `IEnumerable<IEnumerable<string>>` to `IEnumerable<IEnumerable<object>>` walks two levels.
- Arrays are treated as covariant in their generic interfaces, and arrays of same-size integral types match each other: the same file's comment uses `int[]` to `IList<uint>` as its example. This comes from the CLR's array rule, "if X is assignment compatible with Y then X[] is assignment compatible with Y[]", which makes `(object)new uint[10] is int[]` true at run time even though C# says false for the statically typed version; the C# team chose "the fast CLR check" and accepted the inconsistency ([Lippert, 2009](https://learn.microsoft.com/en-us/archive/blogs/ericlippert/why-is-covariance-of-value-typed-arrays-inconsistent)).

In CoreCLR's casting helpers, `IsInstanceOfInterface` scans the object's interface map four entries at a time and does not consult a cache; only when the target isn't found and the object's type has the `NonTrivialInterfaceCast` flag does it fall to a helper that looks in `CastCache` before running the full variance-aware check ([CastHelpers.cs](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html)). The cache's design (lock-free, 8-entry buckets, versioned entries) is described in [[Subtype Checking]]. The point here: variance is why .NET's general cast path is a cache keyed on (source type, target type) rather than a precomputed encoding, since the answer depends on type arguments and their declared variance, not on a class hierarchy alone.

### Kotlin Reified Type Parameters

*On the JVM, Kotlin gets `x is T` without reified runtime types by making the function disappear: an `inline` function's body is copied into each caller, where `T` is a known class.*

From the Kotlin docs ([inline functions](https://kotlinlang.org/docs/inline-functions.html)):

```kotlin
inline fun <reified T> TreeNode.findParentOfType(): T? {
    var p = parent
    while (p != null && p !is T) {
        p = p.parent
    }
    return p as T?
}

treeNode.findParentOfType<MyTreeNode>()
```

The specification says "occurrences of a `reified` type parameter `T` are replaced with the actual type argument", and a primitive argument uses its wrapper, so `T = Int` tests against `java.lang.Integer` ([reified type parameters spec](https://github.com/JetBrains/kotlin/blob/master/spec-docs/reified-type-parameters.md)). After inlining at the call above, `p !is T` is an ordinary `instanceof MyTreeNode`, and `p as T?` an ordinary `checkcast`. (No `kotlinc` on this machine, so the bytecode wasn't inspected for this note.)

The limits follow from the trick:

- "Normal functions (not marked as inline) cannot have reified parameters", and the argument must have a run-time representation: not another non-reified `T`, not `Nothing` ([docs](https://kotlinlang.org/docs/inline-functions.html)).
- Only "runtime-available" types qualify: `String`, `Array<String>` and `List<*>` do, `List<String>` does not, because the JVM still can't check the inner argument ([spec](https://github.com/JetBrains/kotlin/blob/master/spec-docs/reified-type-parameters.md)).
- `Array` is the one class with a reified parameter, because JVM arrays do keep their element class; Kotlin's docs note that casts to array types are therefore only partly checked when the element type is itself generic ([Kotlin docs](https://kotlinlang.org/docs/generics.html)).

Reification by inlining costs code size at each call site, the same trade as [[Monomorphization]] applied to one function at a time.

### Other Designs: Dart, Scala, TypeScript

*Three other points in the design space: reified but unsoundly covariant (Dart), erased with opt-in evidence (Scala), and erased with no run-time check at all (TypeScript).*

| Language | Variance rule | Run-time consequence |
|---|---|---|
| **Dart** | "Dart's static type system currently treats all type parameters as covariant" | "Dart throws an error at runtime if you use a type argument in an unsafe way"; generics are reified, so it can ([Dart blog, Dec 2019](https://dart.dev/blog/dart-declaration-site-variance)) |
| **Scala** | Declaration-site `+T` / `-T`; erased on the JVM | A pattern on an abstract type is unchecked; `ClassTag` evidence was "unsound since classtags can check only the class component of a type", so Scala 3 adds `TypeTest` ([Scala 3 docs](https://scala-lang.org/api/docs/other-new-features/type-test.html)) |
| **TypeScript** | Function parameters checked "contravariantly instead of bivariantly" under `strictFunctionTypes`, except "method or constructor declarations", so that `Array<T>` stays "mostly" covariant ([TS 2.6 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html)) | No run-time type checks at all; the unsound cases just run |

A Dart sketch of the covariance check (not run here; behavior as the Dart blog describes for its `Writer<T>` example):

```dart
List<num> nums = <int>[1, 2];   // accepted: List<int> is treated as a List<num>
nums.add(1.5);                  // compiles; throws a TypeError at run time
```

So Dart's `List.add` carries a hidden parameter check, the generic version of Java's array store check.

---

## ***Where It Is Now***

---

*As of December 2026: Java's erasure is unchanged and specialized generics remain a Valhalla goal without a release; .NET keeps squeezing casts inside shared generic code; Dart's sound variance is still behind a flag.*

- **Java.** Value classes are "a preview feature in JDK 28"; specialized generics, which "would enable `ComplexNumber[]`" to be flattened, and universal generics (`List<int>`) are listed only as possible follow-ups with no release ([nipafx "Java Next" slides, Oct 2026](https://slides.nipafx.dev/java-next/2026-10-02-jcp/)). John Rose's JavaOne 2026 talk frames today's erased generics as relying on type profiling, inlining and devirtualization, names "profile pollution" as the failure mode, and says "Long-term, Valhalla aims to introduce generic specialization" ([Inside.java, Apr 2026](https://inside.java/2026/04/19/generics-optimization/)). For value classes in erased generics, see [[Value Types and Flattening]].
- **.NET.** The .NET 11 performance post (Sep 2026) notes that "A reference-array store may need a runtime covariance check", and that because the store helper "also validates the index", assertion propagation can treat a successful store as proof the array is long enough, removing later bounds checks ([Performance Improvements in .NET 11](https://devblogs.microsoft.com/dotnet/?p=60786)); see [[Bounds Check Elimination]]. The same post describes the JIT reusing a type fact established earlier in a method when it meets an interface cast. .NET 10 made the JIT able to devirtualize the interface implementations the runtime manufactures for `T[]` ([Performance Improvements in .NET 10](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10)).
- **Kotlin.** Reified parameters remain limited to `inline` functions ([docs](https://kotlinlang.org/docs/inline-functions.html)). The 2024 unsoundness result relies on `MutableList<T>` inheriting from covariant `List<out T>` and on the erased downcast checking only the class; the authors propose a compiler fix ([Kinsbruner et al.](https://arxiv.org/pdf/2408.10804)); whether it has shipped was not confirmed for this note.
- **Dart.** The sound variance tracking issue (dart-lang/language #524) still describes the feature as experimental behind `--enable-experiment=variance`, with maintainers saying there is no ETA (copy read Sep 2026) ([issue #524](https://github.com/dart-lang/language/issues/524)).

---

## ***Trade-offs & Open Problems***

---

*Each choice buys something real: erasure bought compatibility and a simple VM, reification bought checked casts and unboxed instantiations, covariant arrays bought pre-generics polymorphism. All of them left costs in the generated code.*

| Choice | Gains | Costs |
|---|---|---|
| Covariant arrays | Generic-looking array code without generics; no copying | A check on every reference store; exceptions far from the bug; special cases like `ldelema` exactness and `Span<T>` throwing |
| Erasure | Old and new code interoperate; one class file per generic type; no per-instantiation metadata | No `instanceof T`, no `new T[]`, no primitive instantiations; failures show up at the reading site (heap pollution) |
| Reification with sharing | Checked casts, `typeof(T)`, value-type instantiations without boxing | Dictionary lookups in shared code; per-instantiation type metadata; variant casts need a cache |
| Inline reification (Kotlin) | `is T` on an erased VM, no runtime support needed | Only for `inline` functions; code growth; still can't check `List<String>` |
| Covariant-by-default (Dart) | Simple to write; matches programmer intuition for read-mostly collections | Hidden parameter checks; errors at run time that a variance-aware checker would report statically |

Open problems:

- **Decidability.** Subtyping with variance is undecidable in general ([Kennedy and Pierce](https://www.microsoft.com/en-us/research/?p=145182)) and Turing complete in Java ([Grigore](https://arxiv.org/abs/1605.05274v2)), so compilers rely on depth limits and heuristics, and different compilers can disagree, as ecj and javac did on Amin and Tate's program ([OOPSLA 2016](https://infoscience.epfl.ch/record/227019/files/unsound-oopsla.pdf)).
- **Soundness keeps being found broken.** Java and Scala (2016) through null and wildcards, Kotlin (2024) through declaration-site variance with mutable subtypes. On the JVM the inserted casts turn these into `ClassCastException`s; a runtime that trusted its type system for memory layout would not be so lucky.
- **Specialization on an erased VM.** Making `List<int>` or a flat `ComplexNumber[]` work behind Java's erased generics, without breaking existing class files, is the open Valhalla design problem ([Inside.java](https://inside.java/2026/04/19/generics-optimization/), [Java Next slides](https://slides.nipafx.dev/java-next/2026-10-02-jcp/)).
- **Removing the checks.** Every covariant store and variant cast is a subtype test on a hot path. JITs remove them by proving exact types (allocation sites, profiles with uncommon traps), and a speculation that fails too often disables the optimization; see [[Subtype Checking]] for the test itself and [[Inline Caches and Code Patching]] for per-site caching.
- **Closed-world compilers.** NativeAOT and similar compilers must know ahead of time which generic instantiations and variant casts can happen; see [[Closed-World AOT Compilation]] and [[Reflection in Static Analysis]].

---

## ***Resources***

---

*Papers that set the designs, then runtime sources, then language docs.*

**Papers**

- Bracha, Odersky, Stoutamire, Wadler, "Making the future safe for the past: Adding Genericity to the Java Programming Language", OOPSLA 1998 ([PDF](https://sites.cs.ucsb.edu/~ckrintz/papers/gj-oopsla.pdf)).
- Kennedy, Syme, "Design and Implementation of Generics for the .NET Common Language Runtime", PLDI 2001 ([PDF](https://web.eecs.umich.edu/~bchandra/courses/papers/Kennedy_Generics.pdf)).
- Igarashi, Viroli, "On Variance-Based Subtyping for Parametric Types", ECOOP 2002 ([record](https://bibtex.github.io/ECOOP-2002-IgarashiV.html)).
- Torgersen, Ernst, Hansen, formal model of Java wildcards, FOOL 2005 ([PDF](https://homepages.inf.ed.ac.uk/wadler/fool/program/final/14/14_Paper.pdf)).
- Kennedy, Pierce, "On Decidability of Nominal Subtyping with Variance", FOOL/WOOD 2007 ([page](https://www.microsoft.com/en-us/research/?p=145182)).
- Amin, Tate, "Java and Scala's Type Systems are Unsound", OOPSLA 2016 ([PDF](https://infoscience.epfl.ch/record/227019/files/unsound-oopsla.pdf)).
- Grigore, "Java Generics are Turing Complete", POPL 2017 ([arXiv](https://arxiv.org/abs/1605.05274v2)).
- Kinsbruner, Peleg, Itzhaky, "Kotlin's Type System is (Also) Unsound", 2024 ([arXiv](https://arxiv.org/pdf/2408.10804)).
- Myers, Bank, Liskov, "Parameterized Types for Java", POPL 1997, section on Java arrays ([page](https://www.cs.cornell.edu/andru/papers/popl97/node19.html)).

**Runtimes**

- CoreCLR: [CastHelpers.cs](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html), [Span.cs](https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Span.cs.html), NativeAOT [TypeCast.cs](https://source.dot.net/System.Private.Reflection.Execution/Internal/Reflection/Execution/TypeLoader/TypeCast.cs.html), BOTR shared generics ([unofficial rendering](https://jurakovic.github.io/runtime/shared-generics)).
- .NET performance posts: [.NET 10](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10), [.NET 11](https://devblogs.microsoft.com/dotnet/?p=60786).
- HotSpot: [parseHelper.cpp array_store_check](https://builds.shipilev.net/patch-openjdk-lilliput/src/hotspot/share/opto/parseHelper.cpp.sdiff.html), [JDK-8310299 review](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2023-June/065924.html).
- Java's future: [Inside.java, "How the JVM Optimizes Generic Code" (Apr 2026)](https://inside.java/2026/04/19/generics-optimization/), [Java Next slides (Oct 2026)](https://slides.nipafx.dev/java-next/2026-10-02-jcp/).

**Language docs and explainers**

- .NET: [Covariance and contravariance in generics](https://learn.microsoft.com/en-ca/dotnet/standard/generics/covariance-and-contravariance), [C# variance FAQ (2010)](https://learn.microsoft.com/en-us/archive/blogs/csharpfaq/covariance-and-contravariance-faq), [Byers on CLR variance (2005)](https://learn.microsoft.com/en-us/archive/blogs/rmbyers/generic-type-parameter-variance-in-the-clr).
- Eric Lippert: [array covariance (2007)](https://ericlippert.com/2007/10/17/covariance-and-contravariance-in-c-part-2-array-covariance/), [value-typed array covariance (2009)](https://learn.microsoft.com/en-us/archive/blogs/ericlippert/why-is-covariance-of-value-typed-arrays-inconsistent); Chris Burrows, [The Performance of Arrays (2010)](https://learn.microsoft.com/en-us/archive/blogs/cburrows/the-performance-of-arrays); Simon Cooper, [generics and array covariance in IL (2010)](https://www.red-gate.com/simple-talk/blogs/subterranean-il-generics-and-array-covariance).
- Kotlin: [Generics](https://kotlinlang.org/docs/generics.html), [Inline functions](https://kotlinlang.org/docs/inline-functions.html), [reified type parameters spec](https://github.com/JetBrains/kotlin/blob/master/spec-docs/reified-type-parameters.md).
- Scala 3: [TypeTest](https://scala-lang.org/api/docs/other-new-features/type-test.html). Dart: [declaration-site variance (2019)](https://dart.dev/blog/dart-declaration-site-variance), [issue #524](https://github.com/dart-lang/language/issues/524). TypeScript: [2.6 release notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html).

---

## ***Related Notes***

---

*The run-time test these casts compile to, the type theory behind variance, and the other ways to compile generics.*

- [[Subtype Checking]] — How `checkcast`, `instanceof`, array stores and the .NET CastCache answer the subtype question this note's casts ask.
- [[Type Systems and Inference]] — Static subtyping and generics in the type checker; variance is part of that relation.
- [[Monomorphization]] — The specialize-everything alternative to erasure and shared reified code.
- [[Value Types and Flattening]] — Why .NET can store `List<Point>` inline and Java can't yet; Valhalla's value classes.
- [[Virtual and Interface Dispatch]] — Bridge methods, itables and devirtualization in shared generic code.
- [[Swift Witness Tables and Resilience]] — Swift's run-time generic metadata, another reified design.
- [[Pattern Matching Compilation]] — Type patterns compile to the same tests; erased type arguments can't be matched.
- [[Coverage Checking with Guards and GADTs]] — Why exhaustiveness over generic sealed types is a compile-time-only fact on the JVM.
- [[Deoptimization and Speculation]] — C2's speculative exact-array check and its uncommon trap.
- [[Bounds Check Elimination]] — .NET 11 uses the array store helper's index check as a bounds proof.
- [[Inline Caches and Code Patching]] — Per-site caching of type answers.
- [[Closed-World AOT Compilation]] — Ahead-of-time compilers must enumerate generic instantiations and variant casts.
- [[Reflection in Static Analysis]] — Erased generics and reflection are where static analyses lose type arguments.
- [[Opaque Result Types and Type Erasure]] — The other meaning of "type erasure": existential boxes (`any P`, `dyn Trait`) and wrappers like `AnyView`, versus opaque types.
- [[Runtime Type Metadata and Reflection]] — How .NET shares one EEClass across reference-type instantiations, and what other runtimes keep about types.
