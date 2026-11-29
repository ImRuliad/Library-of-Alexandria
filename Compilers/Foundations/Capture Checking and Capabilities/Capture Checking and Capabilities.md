---
tags:
  - compilers
  - foundations
  - type-systems
  - capture-checking
  - capabilities
  - object-capabilities
  - scala
  - effekt
  - system-c
  - separation-checking
  - escape-analysis
  - purity
status: complete
sources:
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/polymorphism.html
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html
  - https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf
  - https://arxiv.org/abs/2207.03402v2
  - https://www.arxiv.org/abs/2509.07609
  - https://se.informatik.uni-tuebingen.de/publications/brachthaeuser22effects
  - https://se.informatik.uni-tuebingen.de/publications/mueller23capabilities-preprint.pdf
  - https://effekt-lang.org/tour/captures
  - https://d3s.mff.cuni.cz/publications/xu_degrees_2024/
  - https://2025.workshop.scala-lang.org/details/scala-2025/6/System-Capybara-Capture-Tracking-for-Ownership-and-Borrowing
  - https://tanishiking.github.io/posts/introduction-to-scala-3s-capture-checking-and-separation-checking
  - https://arxiv.org/abs/2603.00991
  - https://arxiv.org/html/2510.08889v1
  - https://scala-lang.org/news/3.9/
  - https://newreleases.io/project/github/scala/scala3/release/3.10.0
  - https://repo1.maven.org/maven2/org/scala-lang/scala3-compiler_3/
  - https://en.wikipedia.org/wiki/Object-capability_model
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-91.pdf
  - https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf
  - https://www.doc.ic.ac.uk/~scd/fast-cheap-AGERE.pdf
  - https://tutorial.ponylang.io/capabilities/reference-capabilities.html
  - https://forums.swift.org/t/accepted-with-modifications-se-0446-nonescapable-types/75504
  - https://releases.llvm.org/21.1.0/docs/ReleaseNotes.html
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Capabilities and the Object-Capability Rules|Capabilities and the Object-Capability Rules]]
    - [[#Capturing Types and Capture Sets|Capturing Types and Capture Sets]]
    - [[#Escape Checking Is Scoping|Escape Checking Is Scoping]]
    - [[#Boxes and Second-Class Values|Boxes and Second-Class Values]]
    - [[#Separation - Who Else Can Write This|Separation - Who Else Can Write This]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - The Leaking Log File|Worked Example - The Leaking Log File]]
    - [[#Inference as Constraint Propagation|Inference as Constraint Propagation]]
    - [[#Generics, Tunneling and Reach Capabilities|Generics, Tunneling and Reach Capabilities]]
    - [[#Worked Example - Separation Checking|Worked Example - Separation Checking]]
    - [[#From Capture Sets to Compiler Facts|From Capture Sets to Compiler Facts]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A capability is a value you must hold to do something: write a file, throw an exception, mutate a buffer. Capture checking puts in each type the set of capabilities the value can still reach, so the type checker can stop a capability outliving its scope, prove a computation pure, and (with separation checking) prove two computations never write the same thing.*

- **The type gets a capture set.** In Scala 3, `T^{c}` means "a `T` that may use capability `c`"; plain `T` captures nothing; `A -> B` is a pure function and `A => B` may use anything ([Scala docs, overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html)). A closure's capture set is the capabilities its body uses.
- **Escape checking falls out of scoping.** A capture set may only name capabilities visible where it is written, so a closure that uses a file handle cannot be returned past the point where the file is closed ([Scala docs, basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)). This is [[Escape Analysis]] done by the type checker, at the level of authority rather than allocation.
- **Generics need boxes.** Type variables are instantiated only with boxed capturing types; boxing hides a capture set and unboxing brings it back into the enclosing closure. Boxes cost nothing at run time; the checker inserts them virtually ([Capturing Types, TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)). Effekt's System C makes the same move from the other end: functions are second-class by default and `box` makes one first-class ([Brachthäuser et al., OOPSLA 2022](https://se.informatik.uni-tuebingen.de/publications/brachthaeuser22effects)).
- **The lineage is security.** The object-capability model says authority flows only along references: initial conditions, parenthood, endowment, introduction ([Wikipedia](https://en.wikipedia.org/wiki/Object-capability_model)). E, Joe-E and Pony are earlier languages in this tradition; Joe-E already showed that "pure methods can be trivially recognized from their method signature" when capabilities are explicit ([Finifter et al., CCS 2008](https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf)).
- **As of November 2026:** capture checking and separation checking are still experimental in Scala 3.10.1 (10 November 2026). The docs call capture checking "quite mature" and "expect it to be stabilized soon", while separation checking "is still a bit more fluid" ([Scala docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html); [Maven Central](https://repo1.maven.org/maven2/org/scala-lang/scala3-compiler_3/)). The newest application is a safe mode for compiling AI-agent-written code ([Odersky et al., 2026](https://arxiv.org/abs/2603.00991); see [[Capability-Safe Code for AI Agents]]).

## ***The Problem***
---
*Ordinary types say what shape a value has, not what it can reach. A closure of type `() -> Unit` might quietly hold a file handle, a lock or an exception handler, and nothing stops it from being called after that resource is gone.*

The textbook leak, from the Scala docs ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)):

```scala
import java.io.FileOutputStream
def usingLogFile[T](op: FileOutputStream => T): T =
  val logFile = FileOutputStream("log")
  val result = op(logFile)
  logFile.close()
  result

val later = usingLogFile { file => () => file.write(0) }
later() // crash: the file is already closed
```

`usingLogFile` is the "loan pattern": open, lend, close. It type-checks in ordinary Scala because `T` is free to be `() => Unit`, and nothing in that type says the function holds `file`. The same hole appears whenever a resource is scoped:

| Scoped thing | What escapes | What goes wrong |
|---|---|---|
| A file or socket | a closure that writes to it | write after close |
| An exception handler (`try`) | a lazy iterator that may throw | exception thrown outside any handler ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)) |
| An effect handler | a function that performs the effect | operation with no handler: see [[Effect Handlers and Delimited Continuations]] |
| A stack frame or arena | a pointer into it | use after free: see [[Region-Based Memory Management]] |
| A mutable buffer | a second writer | data race or iterator invalidation |

There is a second, older problem: **ambient authority**. In Java, any class can write `System.out.println` or open a file, because the authority to do so is global. The object-capability tradition says that is the root of many security bugs, and that authority should travel only as references you were handed ([Joe-E spec](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-91.pdf)). Once authority is a reference, "what can this code do?" becomes "what references can this code reach?", which is a question about free variables. Capture checking makes the type checker answer it.

## ***Foundations***
---
*Four ideas carry the topic: capabilities as references, capture sets in types, escape checking as scoping, and boxes that let capturing values pass through generic code. Separation is a fifth idea layered on top.*

### ***Capabilities and the Object-Capability Rules***
---
*In the object-capability model the only way to get authority is to be given a reference. That rule is what makes "the set of references a value holds" a faithful description of what it can do.*

A capability is "a transferable right to perform one or more operations on an object", carried by an unforgeable reference ([Wikipedia](https://en.wikipedia.org/wiki/Object-capability_model)). An object can obtain a reference in only four ways:

| Rule | Meaning |
|---|---|
| **Initial conditions** | it held the reference when the system started |
| **Parenthood** | it created the object, and so holds the only reference to it |
| **Endowment** | its creator handed it a subset of the creator's references |
| **Introduction** | something holding references to it and to another object sent it one |

Everything outside these rules is a leak of authority: global mutable state, reflection, importing `java.io.File` from anywhere. Joe-E, a subset of Java, closes those leaks: static fields must be final and of a "powerless" type, a whitelist tames the library, and an object's only route to the outside world is "the references it possesses" ([Joe-E spec](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-91.pdf)).

Scala's capture checking keeps the vocabulary but not the full discipline. A *capability* is any value whose type extends the `Capability` trait (or `ExclusiveCapability`, `SharedCapability`, `Mutable`) or is otherwise tracked, and the root of all authority is a universal capability written `any` (older papers write `cap`) ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)). Global objects such as `Console` can still be capabilities; Scala only forbids forgetting them in [[#Where It Is Now|safe mode]].

### ***Capturing Types and Capture Sets***
---
*A capturing type pairs an ordinary type with the set of capabilities its values may retain. Smaller sets are subtypes of larger ones, so a pure value fits anywhere a capturing one is expected.*

| Syntax (Scala 3.10) | Reads as |
|---|---|
| `T` | a pure `T`, same as `T^{}` |
| `T^{c1, c2}` | a `T` that may retain `c1` and `c2` |
| `T^` | a `T` that may retain anything, same as `T^{any}` |
| `A -> B` | a pure function |
| `A ->{c} B` | a function that may use `c`, same as `(A -> B)^{c}` |
| `A => B` | a function that may use anything, same as `A ->{any} B` |

Source: [Scala docs, overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html).

Subtyping extends in the obvious way. Write $C_1 <: C_2$ ("$C_1$ subcaptures $C_2$") when $C_2$ accounts for every capability in $C_1$: either it contains it, or it contains something that capability was derived from ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html); [TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)):

$$
\frac{c \in C_2}{\{c\} <: C_2}
\qquad
\frac{c : T^{C} \quad C <: C_2}{\{c\} <: C_2}
\qquad
\frac{C_1 <: C_2 \quad T_1 <: T_2}{T_1^{\,C_1} <: T_2^{\,C_2}}
$$

*In plain English: a capability is accounted for if it is listed, or if whatever it was built from is listed; and a type with fewer captures is a subtype of the same shape with more captures.* Every well-formed set sits between the empty set and the universal one, $\{\} <: C <: \{\mathit{any}\}$, so `{l} <: {fs} <: {any}` when logger `l` was built from file system `fs` ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)).

The capture set of a closure is computed from its body, roughly its free tracked variables:

$$
\mathrm{cv}(\lambda x.\,t) \;=\; \mathrm{cv}(t) \setminus \{x\}
$$

*In plain English: a function captures whatever capabilities its body mentions, minus its own parameter.* So `() => f.write(0)` has type `() ->{f} Unit`. The theory's key lemma, *capture prediction*, says this is sound: the capture set of a term over-approximates the variables its result actually captures, and *used capability prediction* says the primitive capabilities used during evaluation are among them ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf), Lemma 4.12 and Theorem 4.14).

### ***Escape Checking Is Scoping***
---
*No separate escape analysis runs. A capture set may only mention capabilities in scope where it is written, and when a scope ends, types that mention its locals are widened or rejected.*

The rule the docs give is short: "capture sets can contain only capabilities that are visible at the point where the set is defined" ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)). When a local goes out of scope, its type must be *avoided*: widened to the smallest supertype that does not mention it. For a local capability `c` whose own type is `T^{d}`, a value of type `U^{c}` widens to `U^{d}` (it still has the authority `c` came from). For a capability that came from `any`, there is nothing to widen to that is allowed in a type variable, so the program is rejected. TOPLAS proves a minimal avoiding supertype always exists ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf), Proposition 3.3).

This is the same shape of argument as [[Region-Based Memory Management]] (a region's name may not appear in the result type of `letregion`) and as OxCaml's `local` mode in [[Effect Types]], applied to authority instead of memory. It also covers mutable variables: a closure that captures a local capability cannot be stored into an outer `var` ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)).

### ***Boxes and Second-Class Values***
---
*Generic code is where capture tracking gets hard: `List[T]` should not have to know what its elements capture. Two families of systems solve it with the same device, a box, approached from opposite directions.*

**Scala: tracked by default, boxed in generics.** In CC<:□, the calculus behind Scala, type variables range only over *shape* types. To pass a capturing type through a generic, it is wrapped in a box, which hides the capture set. Unboxing it recovers the set and adds it to the enclosing closure's capture set. The checker inserts box and unbox virtually from expected and actual types, and they have no run-time effect ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf); [internals](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html)). One rule does all the safety work: you can only unbox when the capture set's variables are bound in the environment, and since `any` is never bound, a box holding `any` can never be opened. That is why `usingLogFile` cannot smuggle its file out through `T`.

**Effekt / System C: second-class by default, boxed to escape.** System C assumes every function is second-class: it can be passed down but not returned or stored, so its type need not mention captures at all. "Boxed values relax second-class restrictions, at the cost of needing to track degree-of-impurity information in types" ([Brachthäuser et al., OOPSLA 2022](https://se.informatik.uni-tuebingen.de/publications/brachthaeuser22effects)). In Effekt:

```
def secondClass() = exc.throw("ohno")
val firstClass = box secondClass   // type: (() => Nothing / {}) at {exc}
```

The boxed value can only be unboxed "when all its captures are in scope", and a capture set of `{}` means the block is pure ([Effekt tour](https://effekt-lang.org/tour/captures)).

| | Scala capture checking | Effekt / System C |
|---|---|---|
| Default for functions | first-class, capture set inferred | second-class, no capture set needed |
| When captures appear in types | always, but hidden inside generics by boxes | only on boxed values (`at {...}`) |
| Box inserted by | the checker, invisibly | the programmer, with `box` |
| Runtime cost of a box | none | none in the type system; the boxed value is a closure |

### ***Separation - Who Else Can Write This***
---
*Capture sets say what a value can reach, which also says what two values might both reach. Separation checking uses that to forbid two live writers of the same mutable state, a lightweight cousin of Rust's borrow checker.*

Separation checking reads a mutable structure `m` as the fractional read-only capability `m.rd` and a write as the full capability `m`, and it ensures "write targets cannot be obscured through aliasing". The Scala docs compare it to borrow checking in Rust, but built on capabilities instead of regions ([overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html)). Its theory is System CSC (Capture Separation Calculus), which allows aliasing by default, restricts it only where a data race is possible, and proves data-race freedom by showing that well-typed parallel programs reduce confluently ([Xu, Boruch-Gruszecki, Odersky, OOPSLA 2024](https://d3s.mff.cuni.cz/publications/xu_degrees_2024/)). System Capybara extends the idea toward ownership and borrowing for exclusive resources like buffers and file handles ([Scala Workshop 2025](https://2025.workshop.scala-lang.org/details/scala-2025/6/System-Capybara-Capture-Tracking-for-Ownership-and-Borrowing)).

Pony reached the same destination from the security side, with six *reference capabilities* that describe what aliases are denied ([Pony tutorial](https://tutorial.ponylang.io/capabilities/reference-capabilities.html); [Clebsch et al.](https://www.doc.ic.ac.uk/~scd/fast-cheap-AGERE.pdf)):

| Pony | Meaning | Sendable to another actor? |
|---|---|---|
| `iso` | the only reference; read and write freely | yes |
| `trn` | writable, while read-only `box` aliases exist; can become `val` | no |
| `ref` | ordinary mutable, aliasable within one actor | no |
| `val` | immutable, shareable | yes |
| `box` | read-only from here; may be `val` or `ref` elsewhere | no |
| `tag` | identity only, no reads or writes | yes |

"By sharing only immutable data and exchanging only isolated data we can have safe concurrent programs without locks" ([Pony tutorial](https://tutorial.ponylang.io/capabilities/reference-capabilities.html)). Scala's separation checking is lighter: it starts from ordinary aliasing and adds restrictions where capture sets overlap. The heavier ownership end of this spectrum belongs in [[Linear and Uniqueness Types]] and [[Flow-Sensitive Borrow Checking]].

## ***How We Got Here***
---
*Capabilities started as an operating-system and security idea, became a programming discipline in E and Joe-E, and met type theory in the 2020s through the effect-handler work at Tübingen and the Scala team at EPFL.*

```mermaid
timeline
    title Capabilities to capture checking
    1981 : Act 1, an early object-capability system
    1997 : Original-E
    2005 : Joe-E, a capability subset of Java
    2006 : Miller's thesis, Robust Composition
    2008 : Joe-E spec 1.0 and verifiable purity (CCS)
    2014 : Pony
    2015 : Deny capabilities for safe, fast actors
    2020 : Effekt, effects as capabilities (OOPSLA)
    2022 : System C, effects, capabilities and boxes (OOPSLA)
         : Scoped Capabilities for Polymorphic Effects (arXiv)
    2023 : Capturing Types (TOPLAS)
         : From Capabilities to Regions (OOPSLA)
    2024 : Degrees of Separation, System CSC (OOPSLA)
    2025 : Reach capabilities, collections migrated (System Capless)
         : System Capybara, ownership via capture tracking
    2026 : Scala 3.10, safe mode, TACIT agent harness
```

Sources: [Wikipedia](https://en.wikipedia.org/wiki/Object-capability_model), [Joe-E spec](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-91.pdf), [CCS 2008](https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf), [Clebsch et al.](https://www.doc.ic.ac.uk/~scd/fast-cheap-AGERE.pdf), [System C](https://se.informatik.uni-tuebingen.de/publications/brachthaeuser22effects), [arXiv 2207.03402](https://arxiv.org/abs/2207.03402v2), [TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf), [Müller et al.](https://se.informatik.uni-tuebingen.de/publications/mueller23capabilities-preprint.pdf), [OOPSLA 2024](https://d3s.mff.cuni.cz/publications/xu_degrees_2024/), [arXiv 2509.07609](https://www.arxiv.org/abs/2509.07609), [Scala Workshop 2025](https://2025.workshop.scala-lang.org/details/scala-2025/6/System-Capybara-Capture-Tracking-for-Ownership-and-Borrowing), [arXiv 2603.00991](https://arxiv.org/abs/2603.00991).

**Security first (1980s to 2008).** The object-capability systems listed by Wikipedia run from Act 1 (1981) through Original-E (1997), Joe-E and Oz-E (2005), Caja, Newspeak, Monte, Wyvern (2012 onward) and Pony (2014 onward) ([Wikipedia](https://en.wikipedia.org/wiki/Object-capability_model)). Mark Miller's 2006 thesis *Robust Composition* is the standard statement of the discipline. Joe-E's purity paper is the first clear compiler-relevant payoff: if every argument (including `this`) has an immutable type, and authority only travels in arguments, the method is pure, and you can see it from the signature alone ([CCS 2008](https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf)).

**Effects as capabilities (2020 to 2023).** Effekt reframed effect handlers so that an effect is a capability in scope rather than a row in a type, and System C added boxes for the cases where a function must escape ([[Effect Types]] tells the effect-system side of this story). The Scala team, with some of the same authors, generalized the idea in the 2022 arXiv paper *Scoped Capabilities for Polymorphic Effects*, published in 2023 as *Capturing Types* in TOPLAS by Boruch-Gruszecki, Odersky, Lee, Lhoták and Brachthäuser ([arXiv](https://arxiv.org/abs/2207.03402v2); [TOPLAS](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)). Its examples are exactly the problems above: checked exceptions as `CanThrow[E]` capabilities, `usingFile`, lazy lists that retain a logger.

**Making it usable (2024 to 2026).** The 2023 system could not name what a generic collection's elements capture, which blocked the standard library. *What's in the Box* (System Capless) added *reach capabilities* to name "what's in the box", mechanized the metatheory in Lean, reimplemented capture checking in Scala 3 and migrated the Scala collections library and an async library with minimal changes ([Xu et al., arXiv 2509.07609](https://www.arxiv.org/abs/2509.07609)). Separation checking (System CSC, then Capybara) added alias control.

## ***How It Works***
---
*The capture checker is a second pass over an already typed program: it re-runs typing with capture sets attached, solves set constraints by propagation, and reports the first capability that would flow somewhere it may not.*

### ***Worked Example - The Leaking Log File***
---
*Changing one parameter type from `FileOutputStream => T` to `FileOutputStream^ => T` turns the run-time crash into a compile-time error.*

```scala
import language.experimental.captureChecking
import java.io.FileOutputStream

def usingLogFile[T](op: FileOutputStream^ => T): T =
  val logFile = FileOutputStream("log")
  val result = op(logFile)
  logFile.close()
  result

val later = usingLogFile { f => () => f.write(0) }   // rejected
```

The checker's reasoning, step by step, as the docs explain it ([basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html)):

1. `op` takes a `FileOutputStream^`, so inside the lambda, `f` is a tracked capability.
2. The inner closure uses `f`, so it gets type `() ->{f} Unit`.
3. That closure is the lambda's result, so `T` must be instantiated with `() ->{f} Unit`.
4. `T` is the result type of `usingLogFile`, visible outside the lambda, where `f` is not in scope. The capture set of `later` would have to contain `f`, and the error says capability `f` cannot be included in the outer capture set.

A legitimate use passes, because its result captures nothing:

```scala
val n = usingLogFile { f => f.write(0); 42 }   // T = Int, pure
```

The same machinery rejects a closure that uses more than its declared set. Real compiler output from Scala 3.8.3 ([Taniguchi, April 2026](https://tanishiking.github.io/posts/introduction-to-scala-3s-capture-checking-and-separation-checking)):

```scala
val c1: Counter^ = new Counter
val c2: Counter^ = new Counter
val increment: (() -> Unit)^{c1} = () => {
  c1.inc()
  c2.inc() // (c2: Counter^) cannot be referenced here
}
```

```text
[error] Found:    () ->{c1, c2} Unit
[error] Required: () ->{c1} Unit
[error]
[error] Note that capability `c2` cannot flow into capture set {c1}.
```

### ***Inference as Constraint Propagation***
---
*Programmers rarely write capture sets. The checker invents a variable for each unknown set and pushes capabilities through subset constraints until everything is consistent or something lands in a set it is not allowed in.*

The internals page describes the checker as "a propagation constraint solver" that "runs as a separate phase after type-checking" and "rechecks the program with the usual typing rules", turning each subtype check between capturing types into a subcapturing test ([internals](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html)):

- **Variables.** Every inferred type, every method, class, anonymous function and by-name argument gets capture-set variables for what it accesses. Explicitly written sets are constants.
- **Propagation.** For a constraint $X <: Y$, elements of $X$ flow into $Y$ and on to $Y$'s known supersets. If one reaches a constant set that does not contain it, that is the error.
- **Type maps.** Operations like as-seen-from are applied to capture sets, approximating up or down by variance.
- **Boxing.** Capture sets of type-argument instances are marked boxed; the checker simulates box and unbox, which stop or restore propagation. "Boxing and unboxing has no runtime effect."

```mermaid
flowchart LR
    P[Parse] --> T[Typer<br/>ordinary Scala types]
    T --> S[Early transforms]
    S --> CC["Capture checker<br/>recheck with capture-set variables<br/>propagate, box/unbox, avoid<br/>(plus separation checks if enabled)"]
    CC --> E[Erasure and backend<br/>capture sets gone]
```

This is the same algorithm family as [[Dataflow Analysis]] over a lattice of sets, run over types instead of a control-flow graph. Like effect types, the information is erased: nothing in the bytecode records a capture set ([[Effect Types]] makes the same point for rows and modes). `-Ycc-debug` prints each variable with its provenance when an error is hard to read ([internals](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html)).

### ***Generics, Tunneling and Reach Capabilities***
---
*The ergonomic trick is that generic code needs no annotations: a capability stored in a generic structure goes in silently and comes back when it is used.*

Scala calls this *capture tunneling*. `Pair(x, y)` built from capturing values has an outer capture set that omits them, so the pair looks untracked; reading `p.fst` inside a closure unboxes and adds the capture back. As a result, `mapFirst[A, B, C](p: Pair[A, B], f: A => C): Pair[C, B]` needs no capture annotations at all ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)). Higher-order collection code gets effect polymorphism "for free":

```scala
trait List[+A]:
  def map[B](f: A => B): List[B]          // works for pure and capturing f

extension [A](xs: LzyList[A]^)
  def map[B](f: A => B): LzyList[B]^{xs, f}  // lazy: the result keeps xs and f
```

Source: [Scala docs, polymorphism](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/polymorphism.html). The strict `map` calls `f` before returning, so the result holds nothing; the lazy one defers the calls, so the type must say it keeps both. When implicit polymorphism is not enough, a capture-set parameter can be named: `def collect[T, C^](fs: Set[Future[T]^{C}])(using Async^): Stream[Future[T]^{C}]`.

The remaining gap was naming the captures of *elements*: a `List[() => Unit]` holds functions that each capture something, and the 2023 calculus could only say "something boxed". *Reach capabilities* name that existential set so a method can promise its result captures what the list's elements captured, without existential types in the surface language. That is what let the collections library be migrated ([arXiv 2509.07609](https://www.arxiv.org/abs/2509.07609)).

### ***Worked Example - Separation Checking***
---
*Two closures that both write the same `Ref` cannot run in parallel; two readers can.*

```scala
import language.experimental.separationChecking

val r = Ref(0)
par(() => r.set(2), () => r.set(3))   // separation failure
par(() => r.get,    () => r.set(3))   // separation failure
par(() => r.get,    () => r.get)      // OK: both read-only
```

Source: [Taniguchi, April 2026](https://tanishiking.github.io/posts/introduction-to-scala-3s-capture-checking-and-separation-checking). The reads charge `r.rd` and the writes charge `r`, and the checker requires the two arguments' capture sets to be separate unless both are read-only. Even sequential code is checked when a capability is *hidden* inside a parameter typed `() => Unit`: passing two writers of `r` to `seq(f: () => Unit, g: () => Unit)` is reported because the formal parameter "hides capabilities {r}".

### ***From Capture Sets to Compiler Facts***
---
*A capture set is a static over-approximation of what a value can touch. That is exactly the shape of fact optimizers want for purity, escape and aliasing, though production compilers mostly still use capture types for checking rather than optimization.*

| Static fact | What gives it | What a compiler or runtime can do with it |
|---|---|---|
| Empty capture set: `A -> B`, `at {}` | Scala, Effekt; Joe-E's immutable signatures | treat as pure: [[Classic Optimizations]] like CSE, hoisting and DCE; run in parallel; Effekt's `parallel(f: () => Unit at {}, ...)` demands it ([Effekt tour](https://effekt-lang.org/tour/captures)); TACIT uses "local purity" so classified data can be processed without leaking ([arXiv 2603.00991](https://arxiv.org/abs/2603.00991)) |
| Capability absent from the result type | escape checking by scoping | close the file, pop the handler or free the arena at scope exit; TOPLAS sketches stack allocation with `withFreshPooled` ([TOPLAS 2023](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf)) |
| Function is second-class | System C, Effekt | no heap closure needed (see [[Closure Conversion and Defunctionalization]]); handler lookups lifted at compile time instead of searched at run time ([Müller et al., OOPSLA 2023](https://se.informatik.uni-tuebingen.de/publications/mueller23capabilities-preprint.pdf)) |
| Disjoint write capabilities | separation checking, Pony `iso`/`val` | no data races without locks or copying ([Clebsch et al.](https://www.doc.ic.ac.uk/~scd/fast-cheap-AGERE.pdf)); disjoint alias classes for [[Pointer and Alias Analysis]] |

Effekt is the clearest case of capture information reaching code generation. Its compiler translates System Ξ, with second-class capabilities, into a region calculus with explicit evidence of how many handlers a call must be lifted through; the CPS backend uses that evidence to know how many stack segments to capture, and "the lifting can often be promoted to compile time" ([Müller et al.](https://se.informatik.uni-tuebingen.de/publications/mueller23capabilities-preprint.pdf)). Scala's capture checker, by contrast, is documented only as a checking phase; the internals page mentions no optimization that consumes its results ([internals](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html)).

The IR-level analogue is LLVM's capture attribute: `nocapture`, replaced in LLVM 21 by `captures(none)`, says a pointer argument does not outlive the call ([LLVM 21 notes](https://releases.llvm.org/21.1.0/docs/ReleaseNotes.html)). [[Escape Analysis]] and the Attributor *infer* it, and C's `__attribute__((noescape))` lets a programmer assert it unchecked. A capture-checked language could emit it from a proof instead, which is the obvious, not-yet-built bridge between the type system and [[LLVM]]. Swift sits in between: non-escaping closures by default, and `~Escapable` types accepted in October 2024 (SE-0446), with lifetime-dependency annotations left to a follow-up proposal ([Swift forums](https://forums.swift.org/t/accepted-with-modifications-se-0446-nonescapable-types/75504)).

## ***Where It Is Now***
---
*As of late November 2026, Scala is the only mainstream compiler with capture checking, still behind an experimental import; Effekt uses capabilities in its compiler; and the most active new application is sandboxing code written by AI agents.*

| System | State (November 2026) | Source |
|---|---|---|
| **Scala 3.10.x** | 3.10.0 on 5 October 2026, 3.10.1 on 10 November, 3.10.2-RC2 on 26 November. Capture checking and separation checking remain experimental imports; 3.10.0 brought classifier exclusion, fixes around `fresh`, reach capabilities and pattern matching under separation checking | [Maven Central](https://repo1.maven.org/maven2/org/scala-lang/scala3-compiler_3/); [3.10.0 notes](https://newreleases.io/project/github/scala/scala3/release/3.10.0); [overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html) |
| **Scala 3.9 LTS** | released 3 September 2026 as the new LTS line; its announcement does not mention capture checking | [Scala 3.9 news](https://scala-lang.org/news/3.9/) |
| **Scala safe mode** | `import language.experimental.safe`: a capability-safe subset that bans unchecked casts, `caps.unsafe`, `@unchecked`, runtime reflection and unsafe globals, so tracked capabilities "cannot be forgotten"; recommended for "all compilations of agent-generated code" | [safe mode docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html) |
| **TACIT** | agents write Scala 3 with capture checking instead of calling tools directly; the paper reports agents generate capability-safe code without significant loss in task performance (arXiv, March 2026, revised May 2026) | [Odersky et al.](https://arxiv.org/abs/2603.00991) |
| **Typestate via revocable capabilities** | Purdue prototype extending Scala's capture checker with flow-sensitive revocation for files, locks and session types | [Jia et al.](https://arxiv.org/html/2510.08889v1) |
| **Effekt** | capability-based lexical handlers, boxes with `at {...}` capture sets; see [[Effect Types]] and [[Effect Handlers and Delimited Continuations]] for its backends | [Effekt tour](https://effekt-lang.org/tour/captures) |
| **Pony** | six reference capabilities enforce data-race freedom for actors with no locks | [Pony tutorial](https://tutorial.ponylang.io/capabilities/reference-capabilities.html) |
| **Swift** | non-escaping closures by default; `~Escapable` accepted (SE-0446, October 2024), lifetime dependencies still being designed | [Swift forums](https://forums.swift.org/t/accepted-with-modifications-se-0446-nonescapable-types/75504) |

The pattern across 2026 is that the motivation shifted. The 2023 papers sold capture checking as effect polymorphism without the annotation burden; the 2026 docs and TACIT sell it as least-authority sandboxing, which is the object-capability tradition's original goal reached through a type checker.

## ***Trade-offs & Open Problems***
---
*Capture checking buys precision without much annotation in the common case, but the hard parts are generic data structures, mutation, interop with unchecked code and turning the facts into faster code.*

| Concern | Capture checking (Scala) | Second-class + boxes (Effekt) | Reference capabilities (Pony) | Ownership (Rust) |
|---|---|---|---|---|
| Default annotation burden | low: inferred, tunneled through generics | lowest for blocks; explicit on boxed values | a capability on every reference type | lifetimes mostly elided |
| Aliasing control | optional, via separation checking | none by default | central | central |
| Proves purity | yes, empty capture set | yes, `at {}` | indirectly (`val`, `tag`) | no (interior mutability, I/O) |
| Runtime cost | none | none for blocks; closures for boxed values | none | none |
| Retrofit to existing code | designed for it (opt-in import) | new language | new language | new language |

- **Generics are where systems break.** Every step from 2022 to 2025 (boxes, tunneling, reach capabilities) was about letting `List[A => B]` work without annotations ([arXiv 2509.07609](https://www.arxiv.org/abs/2509.07609)). Error messages that mention capture-set variables or hidden capabilities are still hard to read; `-Ycc-debug` exists for a reason.
- **Unchecked escape hatches.** Without safe mode, casts, reflection and `caps.unsafe` can drop a capture set, so capture checking is a strong lint rather than a security boundary unless the whole program is checked ([safe mode docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html)). Exceptions remain allowed even in safe mode.
- **Flow-insensitivity.** Capture sets are about scopes, not program points, so "the file is closed after line 10" needs [[Typestate and Session Types|typestate]] or flow-sensitive extensions like revocable capabilities ([Jia et al.](https://arxiv.org/html/2510.08889v1)) or the CFG-point lifetimes of [[Flow-Sensitive Borrow Checking]].
- **Separation is still moving.** The docs say separation checking "is still a bit more fluid", and how far Capybara's ownership ideas will go in the shipped language is open ([overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html)).
- **Facts that optimizers do not use.** Scala erases capture sets before code generation, so purity, non-escape and separation facts are thrown away. Feeding them to the JVM or LLVM (as `captures(none)`, or as permission for parallel evaluation) is unexplored in production.
- **Ambient authority in libraries.** A capability discipline is only as strong as the library taming: Joe-E needed a whitelist and found purifying legacy code harder than porting it ([CCS 2008](https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf)); Scala's `@assumeSafe` marks modules a human must vouch for.

## ***Resources***
---
*Start with the Scala docs for intuition, Capturing Types for the theory, System C for the second-class view, and the Joe-E purity paper for why capabilities matter to compilers.*

- [Tracked Capabilities Overview](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/overview.html), [Capture Checking Basics](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/basics.html), [Capability Polymorphism](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/polymorphism.html), [Capture Checking Internals](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/internals.html) and [Safe Mode](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html): Scala 3.10.1 docs.
- [Capturing Types](https://plg.uwaterloo.ca/~olhotak/pubs/toplas23.pdf): Boruch-Gruszecki, Odersky, Lee, Lhoták, Brachthäuser, TOPLAS 45(4), November 2023. CC<:□, boxes, tunneling, capture prediction. Earlier version: [Scoped Capabilities for Polymorphic Effects](https://arxiv.org/abs/2207.03402v2), arXiv 2022.
- [What's in the Box](https://www.arxiv.org/abs/2509.07609): Xu, Bračevac, Pham, Odersky, 2025. Reach capabilities, Lean mechanization, collections migration.
- [Degrees of Separation](https://d3s.mff.cuni.cz/publications/xu_degrees_2024/): Xu, Boruch-Gruszecki, Odersky, OOPSLA 2024. System CSC and data-race freedom.
- [System Capybara](https://2025.workshop.scala-lang.org/details/scala-2025/6/System-Capybara-Capture-Tracking-for-Ownership-and-Borrowing): Xu, Bračevac, Odersky, Scala Workshop 2025.
- [Effects, Capabilities, and Boxes](https://se.informatik.uni-tuebingen.de/publications/brachthaeuser22effects): Brachthäuser, Schuster, Lee, Boruch-Gruszecki, OOPSLA 2022. System C.
- [From Capabilities to Regions](https://se.informatik.uni-tuebingen.de/publications/mueller23capabilities-preprint.pdf): Müller, Schuster, Starup, Ostermann, Brachthäuser, OOPSLA 2023. How Effekt compiles second-class capabilities.
- [Effekt tour: captures](https://effekt-lang.org/tour/captures).
- [Introduction to Scala 3's Capture Checking and Separation Checking](https://tanishiking.github.io/posts/introduction-to-scala-3s-capture-checking-and-separation-checking): Taniguchi, April 2026. Real error messages.
- [Tracking Capabilities for Safer Agents](https://arxiv.org/abs/2603.00991): Odersky, Zhao, Xu, Bračevac, Pham, 2026. TACIT.
- [Typestate via Revocable Capabilities](https://arxiv.org/html/2510.08889v1): Jia, Liu, He, Deng, Bao, Rompf.
- [Object-capability model](https://en.wikipedia.org/wiki/Object-capability_model): the four rules and the list of capability languages.
- [The Joe-E Language Specification](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-91.pdf): Mettler and Wagner, 2008; [Verifiable Functional Purity in Java](https://people.eecs.berkeley.edu/%7Edaw/papers/pure-ccs08.pdf): Finifter, Mettler, Sastry, Wagner, CCS 2008.
- [Deny Capabilities for Safe, Fast Actors](https://www.doc.ic.ac.uk/~scd/fast-cheap-AGERE.pdf): Clebsch, Drossopoulou, Blessing, McNeil. Pony; and the [Pony reference capabilities tutorial](https://tutorial.ponylang.io/capabilities/reference-capabilities.html).
- [SE-0446: Nonescapable Types](https://forums.swift.org/t/accepted-with-modifications-se-0446-nonescapable-types/75504): Swift, accepted October 2024.

## ***Related Notes***
---
*Capture checking is an effect system, an escape analysis and an alias analysis expressed as types, so it touches all three, plus the memory-management notes that answer "what can this reach?" for memory.*

- [[Effect Types]] — The effect-system side: rows versus capabilities versus modes, and where System C and Scala capture checking sit.
- [[Effect Handlers and Delimited Continuations]] — Handlers whose scope capabilities enforce; Effekt's capability-passing compilation.
- [[Escape Analysis]] — The analysis-only route to the same "does not outlive" facts, and LLVM's `captures(none)`.
- [[Region-Based Memory Management]] — Scoped lifetimes for memory, with the same avoidance argument at `letregion`.
- [[Type Systems and Inference]] — Subtyping and constraint-based inference that capture-set inference extends.
- [[Pointer and Alias Analysis]] — Separation facts are alias facts.
- [[Closure Conversion and Defunctionalization]] — Capture sets are a typed view of a closure's free variables; second-class functions need no heap closure.
- [[Dataflow Analysis]] — The propagation solver is a set-lattice fixpoint.
- [[Classic Optimizations]] — What purity facts would license if the compiler kept them.
- [[Software Fault Isolation]] — Isolation enforced at run time rather than by types; safe mode is the type-level counterpart.
- [[LLVM]] — Where capture attributes live in IR.
- [[Green Threads and Virtual Threads]] — Async capabilities like Scala's `Async` and the function-colouring problem.
- [[Dependent and Refinement Types]] — Another way to put more program facts into types.
- [[Linear and Uniqueness Types]] — The ownership end of the spectrum that Capybara and Pony's `iso` approach.
- [[Flow-Sensitive Borrow Checking]] — Rust's lifetimes as CFG point sets, the flow-sensitive alternative to separation checking.
- [[View Types and Place-Based Lifetimes]] — Rust's plan to name borrowed places in types, close kin to naming captured capabilities.
- [[Typestate and Session Types]] — Revocable capabilities (PLDI 2026) turn this flow-insensitive checker into a typestate system for files, locks and session types.
- [[Capability-Safe Code for AI Agents]] — TACIT and safe mode in context: isolates, Hardened JS, WASI and CaMeL-style labels compared.
