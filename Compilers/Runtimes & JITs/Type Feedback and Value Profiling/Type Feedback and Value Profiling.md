---
tags:
  - compilers
  - runtimes
  - jit
  - type-feedback
  - value-profiling
  - speculation
  - profiling
  - v8
  - javascriptcore
  - spidermonkey
  - hotspot
  - truffle
  - dotnet
  - webassembly
status: complete
sources:
  - https://bibliography.selflanguage.org/type-feedback.html
  - https://webkit.org/?p=10308
  - https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html
  - https://bugs.webkit.org/show_bug.cgi?id=69717
  - https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/SpeculatedType.h
  - https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ValueProfile.h
  - https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ArrayProfile.h
  - https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/objects/feedback-vector.h
  - https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h
  - https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector.cc
  - https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector-inl.h
  - https://github.com/v8/v8/commit/a63b6ab76a6171eb5c67dfc1504dd1ce8ea1d112
  - https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h
  - https://raw.githubusercontent.com/v8/v8/main/src/flags/feature-flags.h
  - https://chromium.googlesource.com/v8/v8.git/+/refs/tags/7.0.199/src/ic/binary-op-assembler.cc
  - https://v8.dev/blog/v8-lite
  - https://v8.dev/blog/sparkplug
  - https://v8.dev/blog/maglev
  - https://v8.dev/blog/wasm-speculative-optimizations
  - https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/
  - https://wiki.openjdk.org/x/l4DR
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/oops/methodData.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/doCall.cpp
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2013-September/011595.html
  - https://bugs.openjdk.org/browse/JDK-8357258
  - https://mail.openjdk.org/pipermail/hotspot-dev/2026-January/116966.html
  - https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/package-summary.html
  - https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/ValueProfile.html
  - https://www.graalvm.org/dev/graalvm-as-a-platform/language-implementation-framework/splitting/Splitting/
  - https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/
  - https://arxiv.org/pdf/2010.02080
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Gets Recorded|What Gets Recorded]]
    - [[#Feedback as a Lattice|Feedback as a Lattice]]
    - [[#Counterexamples, Not Distributions|Counterexamples, Not Distributions]]
    - [[#Where the Profile Lives|Where the Profile Lives]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#V8 - Feedback Vectors and Hint Lattices|V8 - Feedback Vectors and Hint Lattices]]
    - [[#JavaScriptCore - Value Profiles and Prediction Propagation|JavaScriptCore - Value Profiles and Prediction Propagation]]
    - [[#SpiderMonkey - CacheIR as the Profile|SpiderMonkey - CacheIR as the Profile]]
    - [[#HotSpot - MethodData and Speculative Types|HotSpot - MethodData and Speculative Types]]
    - [[#Truffle - Profiles Inside the AST|Truffle - Profiles Inside the AST]]
    - [[#.NET and WebAssembly - Instrumented Tiers|.NET and WebAssembly - Instrumented Tiers]]
    - [[#Worked Example - One Add, Three Lives|Worked Example - One Add, Three Lives]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Type feedback is the record a lower tier keeps of what each operation actually saw, so that an optimizing tier can bet on it. How it is encoded, where it is stored, and how long it is collected decide how often those bets pay and how often they [[Deoptimization and Speculation|deoptimize]].*

- **What it is.** Unoptimized code (an interpreter or baseline JIT) writes small facts at each operation: the hidden classes a property access saw, whether an add ever overflowed, the last value loaded from the heap, the receiver classes at a call. The optimizer reads them as predictions, emits guarded fast code, and falls back when a guard fails.
- **It is online [[Profile-Guided Optimization]].** Self invented it in 1994 to inline dynamically dispatched calls: on large Self programs it cut call frequency by a factor of 3.6 and ran 1.7× faster ([Hölzle and Ungar, PLDI 1994](https://bibliography.selflanguage.org/type-feedback.html)).
- **Feedback is a lattice that only widens.** V8 encodes `+` feedback as bits that are OR-ed together, so a site moves from `SignedSmall` towards `Any` and never back ([V8 globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)). JavaScriptCore merges values into a 64-bit `SpeculatedType` set ([SpeculatedType.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/SpeculatedType.h)).
- **Engines record counterexamples, not distributions.** JSC's position is "we are not interested in collecting probability distributions": a guard that fails even rarely costs thousands of times what it saves, so the useful question is "has this site ever seen anything else?" ([Pizlo, 2020](https://webkit.org/?p=10308)). HotSpot is the exception that counts receivers, because it can fall back to a virtual call instead of an exit ([doCall.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/doCall.cpp)).
- **Where it lives varies.** V8 uses a per-function *feedback vector*; JSC uses per-bytecode metadata; SpiderMonkey reuses its inline-cache stubs (*CacheIR*) as the profile; HotSpot keeps a *MethodData* object; Truffle keeps profiles as fields of AST nodes.
- **The hard problems are pollution and staleness.** A shared function sees every caller's types at once, and the top tier usually stops profiling, so feedback can be wrong in both directions. Fixes include per-call-site copies (SpiderMonkey trial inlining, Truffle splitting), speculative types that flow through calls (C2), and sampling optimized code ([Flückiger et al., DLS 2020](https://arxiv.org/pdf/2010.02080)).

## ***The Problem***

---

*A dynamic language tells the compiler almost nothing about types, and even a static language hides which of many possible receivers a call will meet. Feedback fills that gap with what the program actually did, at the price of memory, warm-up time and a bet on the future.*

Consider one line of JavaScript:

```js
function area(r) { return r.w * r.h; }
```

Statically, `r` can be any value, `r.w` can be a getter, a missing property or a string, and `*` must handle numbers, BigInts, objects with `valueOf`, and more. Code that handles all of that is long and full of calls into the runtime. In practice, `area` is almost always called with objects of one [[Hidden Classes and Elements Kinds|hidden class]] whose `w` and `h` are small integers. If the optimizer knew that, it could emit a map check, two loads and an integer multiply with an overflow check.

The same gap exists in Java. `list.contains(x)` is an interface call; the static type says nothing about which of dozens of `List` implementations arrives. If the call site has only ever seen `ArrayList`, C2 can inline `ArrayList.contains` behind a cheap class check ([[Virtual and Interface Dispatch]], [[JIT Inlining Heuristics]]).

Type feedback answers "what did this operation see?" cheaply enough to ask at every operation of every warm function. It has to:

| Requirement | Why it is hard |
|---|---|
| Be cheap to collect | It runs in the slowest tiers on every execution; a heavy profile slows warm-up |
| Be small | Every warm function carries it; V8 found feedback vectors "a significant portion" of its heap ([V8 Lite, 2019](https://v8.dev/blog/v8-lite)) |
| Be safe to read while it changes | Optimizing compilers run on background threads while the program keeps writing feedback |
| Converge | The optimizer needs to know when the picture is stable enough to bet on |
| Say "never" reliably | A guard that fails 1 time in 1,000 can cost more than it saves ([[Deoptimization and Speculation#When Speculation Pays - The Cost Model|cost model]]) |

## ***Foundations***

---

*Four ideas carry the whole topic: what a profile point records, why it is a monotone lattice, why engines prefer "ever seen" flags to counts, and where the data physically sits.*

### What Gets Recorded

*Profile points sit at the operations whose behaviour the optimizer cannot predict: loads from the heap, calls, arithmetic, comparisons and branches.*

| Kind | Records | Typical consumer | Examples |
|---|---|---|---|
| **Receiver or shape feedback** | Hidden classes (maps, structures, shapes) seen at a property access | Map check plus direct load; polymorphic dispatch | V8 load/store IC slots, SpiderMonkey CacheIR stubs ([[Inline Caches and Code Patching]]) |
| **Call target feedback** | Callee functions or receiver classes at a call, sometimes with counts | Inlining, guarded devirtualization | V8 call slots, HotSpot `ReceiverTypeData`, .NET class probes, Wasm `call_indirect` feedback |
| **Operation hints** | Which input kinds an arithmetic or compare operation saw, whether it overflowed | Choosing integer, float or generic arithmetic | V8 `BinaryOperationFeedback`, JSC `ArithProfile` case flags |
| **Value profiles** | A recent value, or a type set, at a load, argument or call result | Seeding type inference in the optimizer | JSC `ValueProfile`, HotSpot argument and return type entries |
| **Constant or identity profiles** | Whether a site always sees the same object or value | Constant folding a value that is not a compile-time constant | Truffle identity `ValueProfile` |
| **Branch and count profiles** | Taken and not-taken counts, invocation and loop counts | Block layout, pruning cold paths, tier-up | HotSpot `BranchData`, Truffle `ConditionProfile`, V8 invocation counts ([[Tiering Policies and Warm-up]]) |
| **Array profiles** | Element kinds, holes, out-of-bounds accesses | Picking an array access fast path | JSC `ArrayProfile`, V8 elements kinds in IC feedback |
| **Failure history** | Which guards failed, how often | Not speculating there again | JSC exit sites, HotSpot trap counts, V8 `SpeculationMode` |

The last row is what makes the loop close: deoptimization writes back into the same profile the optimizer reads ([[Deoptimization and Speculation#Learning From Failure - Exit Counts and Deopt Loops|exit counts]]).

### Feedback as a Lattice

*Every engine stores feedback as an element of a small lattice and only ever moves it upward, which makes concurrent updates safe and bounds how often the picture can change.*

Let $L$ be a finite lattice of facts with join $\sqcup$, and let $\alpha(v)$ map an observed value to the least fact that covers it. At each execution a profile point does

$$f \;\leftarrow\; f \sqcup \alpha(v).$$

**In plain English:** the recorded fact grows to cover what was just seen, and never shrinks. Three things follow.

- **Order does not matter.** Join is commutative and associative, so two threads (or the interpreter and a baseline JIT) can update the same slot in any order and end in the same state. When the encoding is a bit set, join is a bitwise OR, a single store.
- **Bounded churn.** A fact can change at most $h(L)$ times, where $h$ is the lattice height. V8's binary-operation chain from `None` through `SignedSmall`, `SignedSmallInputs`, `AdditiveSafeInteger`, `Number`, `NumberOrOddball` to `Any` has height 6, so a site's hint can change at most six times.
- **Safety for the optimizer.** Anything the optimizer reads is a sound over-approximation of the past (not the future). A guard is still needed, because the future may go higher.

This is the same machinery as [[Dataflow Analysis]] and [[Abstract Interpretation]], applied to observed runs instead of all runs. JSC makes the link explicit: its *prediction propagation* phase is a forward dataflow analysis over `SpeculatedType` sets, and its documentation calls the output "predictions, not proofs" ([WebKit docs](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html)).

### Counterexamples, Not Distributions

*Because a failed guard costs three to four orders of magnitude more than it saves, most engines only want to know whether a counterexample was ever seen.*

The [[Deoptimization and Speculation#When Speculation Pays - The Cost Model|cost model]] says to speculate when $p > C/(B+C)$. With JSC's measured $B \le 1.48$ ns and $C = 2{,}499$ ns for a DFG exit, break-even is $p > 0.9994$ ([Pizlo, 2020](https://webkit.org/?p=10308)). A profile that says "95% Int32" is therefore useless for a guard that exits: the answer is no. So JSC replaced its old *case counts* with *case flags*. Its thresholds for "this slow case happened often enough to matter" had already dropped from 100 to 20 or 10 and then to 1, at which point a flag carries the same information; a few counts remain as backups ([Pizlo, 2020](https://webkit.org/?p=10308)).

Counts still matter in two places:

- **When the fallback is cheap.** HotSpot's C2 inlines a "major receiver" when it accounts for at least `TypeProfileMajorReceiverPercent` = 90% of the site's count, and sends the minority down an ordinary virtual call rather than an exit when the site is polymorphic ([doCall.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/doCall.cpp); [c2_globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp)). .NET's guarded devirtualization makes the same bet ([.NET 8 performance post](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/)).
- **For layout and inlining.** Branch counts and call frequencies feed [[Code Layout]] and the benefit side of [[JIT Inlining Heuristics]], where being slightly wrong costs a little speed, not an exit.

### Where the Profile Lives

*The four storage designs trade memory, sharing and how easily the optimizer can read the data.*

| Design | Data per... | Who writes | Pros | Cons |
|---|---|---|---|---|
| **Side table per function** (V8 feedback vector, HotSpot MethodData) | Function | Interpreter, baseline code, IC miss handlers | One object to allocate lazily, age and flush | Shared by all callers: pollution |
| **Per-bytecode metadata** (JSC value and array profiles) | Bytecode instruction | LLInt and Baseline JIT | Direct indexing from the instruction | Also shared by all callers |
| **The inline cache is the profile** (SpiderMonkey CacheIR) | IC site | IC attach logic | No duplicate encoding; optimizer transpiles the same stubs | Profile format tied to IC format |
| **Fields in the AST node** (Truffle profiles) | Node instance | The node's own `execute` method | Cloning the tree clones the profile, so splitting gives per-caller feedback | Memory per node; tree copies |

## ***How We Got Here***

---

*Type feedback grew out of inline caches: the cache state was already a record of receiver types, and Self's insight was to hand it to the compiler. The 2010s added value profiles and lattices for arithmetic; the 2020s brought feedback to WebAssembly and turned attention to profile quality.*

```mermaid
timeline
    title Type feedback lineage
    1991 : Polymorphic inline caches in Self (Hölzle, Chambers, Ungar)
    1994 : Self type feedback - PIC contents drive inlining (PLDI)
    2011 : JSC DFG - value profiles and prediction propagation
    2013 : C2 speculative types for polluted profiles (JDK-8024070)
    late 2010s : V8 Ignition and TurboFan - IC state in feedback vectors read by the optimizer
    2019 : V8 lazy feedback allocation (V8 Lite)
    2020 : SpiderMonkey Warp - CacheIR as feedback, TI removed
    2020 : JSC speculation post - flags over counts, exit profiling
    2020 : Sampling optimized code for stale feedback (Ř, DLS)
    2023 : .NET 8 Dynamic PGO on by default
    2025 : V8 Wasm call_indirect feedback, inlining and deopts (Chrome 137)
    2026 : HotSpot receiver-profile reliability fix (JDK-8357258)
```

- **Self (1991 to 1994).** Polymorphic inline caches stored the receiver maps seen at each send ([[Inline Caches and Code Patching]]). Hölzle and Ungar then read those caches when recompiling, so the compiler could inline the common targets of a dynamically dispatched send behind a map test. The abstract reports a 3.6× reduction in call frequency and 1.7× speed-up on large Self programs ([PLDI 1994](https://bibliography.selflanguage.org/type-feedback.html)). This is the template every engine since follows.
- **HotSpot (late 1990s on).** The interpreter, and later C1 at tier 3, write a *MethodData* object per method; C2 reads it. Its own header says the profile is "used later by compilation heuristics", in particular to enable "aggressive (or 'heroic') optimizations" whose corner cases it shows to be rare ([methodData.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/oops/methodData.hpp)).
- **JavaScriptCore DFG (2011).** JSC added per-bytecode value profiles and an unsound "prediction propagation" pass that spreads them through the function, then inserted checks where predictions were used ([WebKit docs](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html)); a bug from October 2011 already describes broken value profiling causing DFG speculation failures ([WebKit bug 69717](https://bugs.webkit.org/show_bug.cgi?id=69717)).
- **C2 speculative types (2013).** Roland Westrelin added a `_speculative` field to C2's object types, "used to record unused profiling data and propagate them", so a type learned at one profile point can help where the local profile is missing or polluted ([hotspot-compiler-dev](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2013-September/011595.html)).
- **V8 (late 2010s).** With Ignition and TurboFan, all IC state moved into per-function feedback vectors that the optimizer reads ([[Inline Caches and Code Patching]]). In 2019 V8 Lite made allocation lazy, because feedback vectors are large and most functions never get hot ([v8.dev](https://v8.dev/blog/v8-lite)).
- **SpiderMonkey Warp (2020).** Firefox dropped its global Type Inference system, which "required every function to track type information" and made Ion overspecialize, and had the new optimizer read the CacheIR stubs of the baseline tiers instead ([Mozilla Hacks](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/)).
- **Beyond JavaScript and Java.** .NET turned instrumented tiers and Dynamic PGO on by default in .NET 8 ([.NET blog](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/)); V8 started collecting call-target feedback for WebAssembly in its Liftoff baseline compiler and shipped speculative inlining with deopts in Chrome 137 ([v8.dev, 2025](https://v8.dev/blog/wasm-speculative-optimizations)).

## ***How It Works***

---

*Each engine below answers the same four questions differently: which tier writes the feedback, how it is encoded, how the optimizer reads it, and what happens to it after a deopt.*

```mermaid
flowchart LR
    A["Interpreter / baseline code"] -->|"join observed value into slot"| B["Feedback store<br/>(vector, MDO, CacheIR, node fields)"]
    B -->|"counts say hot"| C["Optimizer reads a snapshot"]
    C --> D["Guarded fast code"]
    D -->|"guard fails"| E["Deopt / exit"]
    E -->|"failing value and exit reason"| B
    E --> A
```

### V8 - Feedback Vectors and Hint Lattices

*V8 keeps one feedback vector per closure's function, with a typed slot per feedback-collecting bytecode; the encoding of each slot is chosen so that merging is a bitwise OR.*

**The vector.** A `FeedbackVector` holds an invocation count, tiering and OSR state, references to the `SharedFunctionInfo` and a `ClosureFeedbackCellArray`, and a variable-length tail of slots ([feedback-vector.h](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/objects/feedback-vector.h)). Slot kinds include `kCall`, `kLoadProperty`, `kLoadKeyed`, `kSetNamedStrict`, `kBinaryOp`, `kCompareOp`, `kForIn`, `kInstanceOf`, `kTypeOf`, `kCloneObject` and `kJumpLoop`. A separate *feedback metadata* object describes the layout, packing "several slots into an array of int32 data".

**Allocated lazily.** Until a function is warm it has only a `ClosureFeedbackCellArray` (needed to create inner closures); the full vector replaces it when the function gets hot. V8 Lite (2019) used a bytecode budget, "currently 1KB"; disabling feedback entirely was rejected because it raised V8's CPU time by 120% on interactive pages ([v8.dev](https://v8.dev/blog/v8-lite)). As of December 2026 the trigger is the flag `invocation_count_for_feedback_allocation` = 8 ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h); see [[Tiering Policies and Warm-up]] for the other thresholds). Feedback vectors of functions whose bytecode was flushed are flushed one GC cycle later ([v8.dev](https://v8.dev/blog/v8-lite)).

**IC slots.** Property and call slots hold the IC state: `UNINITIALIZED`, `MONOMORPHIC`, `POLYMORPHIC` (up to `max_valid_polymorphic_map_count` = 4 maps), `MEGAMORPHIC`, `GENERIC`, plus `RECOMPUTE_HANDLER` for prototype changes or map deprecation and a newer `HOMOMORPHIC` state for "many receiver types ... with the same handler" ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h); [flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)).

```mermaid
stateDiagram-v2
    [*] --> UNINITIALIZED
    UNINITIALIZED --> MONOMORPHIC: first map
    MONOMORPHIC --> POLYMORPHIC: second map
    MONOMORPHIC --> RECOMPUTE_HANDLER: prototype change / map deprecated
    RECOMPUTE_HANDLER --> MONOMORPHIC
    POLYMORPHIC --> HOMOMORPHIC: many maps, one handler
    POLYMORPHIC --> MEGAMORPHIC: more than 4 maps
    HOMOMORPHIC --> MEGAMORPHIC: handlers differ
    MEGAMORPHIC --> GENERIC
```

The diagram is a simplification drawn from the state comments in `globals.h`; the exact transitions differ by IC kind.

**Operation hints.** A `kBinaryOp` slot holds a `BinaryOperationFeedback` bit set. The source comment says feedback "is encoded in such a way that, we can combine the feedback at different points by performing an 'OR' operation", giving this lattice ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)):

| Value | Bits | Meaning |
|---|---|---|
| `kNone` | `0x0` | Never executed |
| `kSignedSmall` | `0x1` | Smi result, no overflow |
| `kSignedSmallInputs` | `0x3` | Smi inputs, but a result did not fit a Smi (reading of the name and its place in the chain) |
| `kAdditiveSafeInteger` | `0x7` | Integers small enough that adding two stays exact: the range is ±(2^52 − 1), so a sum stays within `Number.MAX_SAFE_INTEGER` |
| `kNumber` | `0xF` | Any number |
| `kNumberOrOddball` | `0x1F` | Numbers plus `true`, `null`, `undefined`... |
| `kBigInt64` / `kBigInt` | `0x20` / `0x60` | BigInts that fit 64 bits / any BigInt |
| `kString` | `0x80` | Both strings (for `+`) |
| `kStringWrapper` / `kStringOrStringWrapper` | `0x100` / `0x180` | `String` objects |
| `kAny` | `0x1FF` | Anything |

Each chain is a prefix of bits (`0x1` ⊂ `0x3` ⊂ `0x7` ⊂ `0xF`), so OR-ing two values lands on the more general one, and mixing chains (a number and a string) falls to `kAny`. The comment also explains why `kNumberOrOddball` is kept separate from `kNumber`: handling oddballs everywhere makes TurboFan "generate quite a lot of unused code", although "in 99% of the use sites they are only used with numbers". When the optimizer reads a slot, any value that is not one of these named points becomes the hint `kAny` ([feedback-vector-inl.h](https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector-inl.h)). `kCompareOp` slots use a similar flag set (`kSignedSmall`, `kNumber`, `kInternalizedString`, `kReceiver`, `kBigInt64`, `kSymbol`, ...) ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)).

**Call slots** store the target (or receiver, per `CallFeedbackContent`) plus a word packing a 29-bit call count and a `SpeculationMode`. After a deopt at that call, V8 steps the mode from `kAllowSpeculation` to `kDisallowBoundsCheckSpeculation` or `kDisallowSpeculation`, and a repeated deopt "comes from code compiled before the first one", so it does not escalate further ([feedback-vector.cc](https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector.cc); [globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)). A sentinel in `invocation_count_before_stable` tells "PGO inlining heuristics" that a function's feedback was unstable ([feedback-vector.h](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/objects/feedback-vector.h)).

**Who writes and who reads.** Ignition and the IC miss handlers write feedback; Sparkplug keeps the same frame layout as the interpreter and caches the feedback vector in a spare frame slot because it "needs to be loaded for most operations" ([v8.dev](https://v8.dev/blog/sparkplug)). Maglev reads "runtime feedback metadata collected during unoptimized execution" during graph building and picks node types and value representations from it, which is why "Maglev code needs to be able to deoptimize" ([v8.dev](https://v8.dev/blog/maglev)). Tier-up also waits for feedback to settle: an IC change resets the budget so V8 waits `minimum_invocations_after_ic_update` = 500 invocations ([[Tiering Policies and Warm-up]]).

### JavaScriptCore - Value Profiles and Prediction Propagation

*JSC profiles values rather than operations: it remembers the last value at each load, argument and call result, folds it into a type set, and then infers the types of everything else.*

**Value profiles.** The LLInt and Baseline JIT store "the most recent value" at each heap load, function argument and call result into a bucket ([WebKit docs](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html)). In current WebKit, an ordinary `ValueProfile` has one bucket and an `ArgumentValueProfile` has one bucket plus one "spec fail" bucket for the value that caused an OSR exit ([ValueProfile.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ValueProfile.h)); Pizlo's 2020 post described two buckets per profile, one for exits. Roughly every 1,000 counter increments, the slow path folds bucket contents into the profile's prediction with `mergeSpeculation` and clears the buckets, so predictions only widen ([Pizlo, 2020](https://webkit.org/?p=10308); [ValueProfile.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ValueProfile.h)).

This is sampling, not tracing: a profile bounds "a random subset of the values seen". JSC compensates by letting Baseline run longer so profiles usually cover several values by the time the DFG compiles ([WebKit docs](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html)), and by refusing to compile a function until more than three quarters of its profiling sites are populated, resetting counters up to five times otherwise ([Pizlo, 2020](https://webkit.org/?p=10308)).

**SpeculatedType.** Predictions are `uint64_t` bit sets. Fundamental types get one bit each, for example `SpecFinalObject` (bit 0), `SpecArray`, `SpecStringIdent`, `SpecBoolInt32` and `SpecNonBoolInt32` (bits 37 and 38, so 0 and 1 are told apart from other integers), `SpecInt32AsInt52`, `SpecAnyIntAsDouble`, `SpecDoublePureNaN` versus `SpecDoubleImpureNaN`, and `SpecOther` for null or undefined. Unions are named masks: `SpecInt32Only = SpecBoolInt32 | SpecNonBoolInt32`, `SpecBytecodeNumber`, `SpecObject`, and so on. `SpecNone` (0) is bottom: "We don't know anything yet". As of December 2026 the fundamental bits run from bit 0 to bit 49 ([SpeculatedType.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/SpeculatedType.h)); the 2020 post described 40.

**Operation flags and array profiles.** Arithmetic sites keep `ArithProfile` case flags such as "observed Int32 overflow"; property sites flag `sawNonCell`. An `ArrayProfile` records the last seen structure ID, an OR-ed set of observed array modes, and flags `MayStoreHole` and `OutOfBounds` ([Pizlo, 2020](https://webkit.org/?p=10308); [ArrayProfile.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ArrayProfile.h)). These feed the [[Hidden Classes and Elements Kinds|indexing-type]] fast paths.

**Prediction propagation.** The DFG's first real phase is a flow-insensitive forward fixpoint that seeds opaque values (arguments, most loads, most call results) from value profiles and derives the rest: `a + b` with both operands predicted Int32 and no overflow flag is predicted Int32. Its output is "predictions, not proofs". The later CFA phase, a flow-sensitive [[Abstract Interpretation|abstract interpreter]], turns predictions plus inserted checks into proofs, so that "DFG code will usually execute a type check at most once per heap load" ([WebKit docs](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html)). [[Dynamic Value Representation]] shows how JSC uses the result to pick unboxed Int32, Int52 and Double forms.

**Exit profiling** records which checks failed at which bytecode, and the recompile thresholds back off exponentially; see [[Deoptimization and Speculation#Learning From Failure - Exit Counts and Deopt Loops|exit counts and deopt loops]].

### SpiderMonkey - CacheIR as the Profile

*SpiderMonkey does not keep a separate profile at all: the inline-cache stubs attached by its baseline tiers are the feedback, and the optimizer translates them directly.*

The Baseline Interpreter and Baseline JIT attach IC stubs written in CacheIR, "a simple linear bytecode format". Warp's `WarpOracle` snapshots them on the main thread, and `WarpBuilder`'s *transpiler* turns each CacheIR instruction into MIR, weaving those snippets into the function's bytecode ([Mozilla Hacks](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/)). One format therefore serves as IC code in the baseline tiers and as type feedback in the optimizer.

Pollution is handled by **trial inlining**: each function has an `ICScript` holding its IC data, and before compiling, Warp creates *specialized* ICScripts for inlinable callees, so the lower tiers collect data for that call site only. This recurses into nested calls, and Warp then inlines "based on this data without its own heuristics" ([Mozilla Hacks](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/); [[JIT Inlining Heuristics]]). Replacing global Type Inference with this per-site design gave about 20% faster Google Docs loads, 10 to 12% on Speedometer and about 8% less JS memory on Firefox's tp6 suite, while being slower than Ion on Octane and Kraken at launch.

### HotSpot - MethodData and Speculative Types

*HotSpot profiles with counters and small tables, tolerates races and approximate data by design, and lets types learned at one point speculatively help another.*

**MethodData (MDO).** It "collects counts and other profile information during zeroth-tier (interpreter) and third-tier (C1 with full profiling) execution" ([methodData.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/oops/methodData.hpp)). Records are laid out in bytecode order:

| Record | Profiles | Notes |
|---|---|---|
| `BitData` | One-bit flags, e.g. "null seen" at a checkcast | Smallest record |
| `CounterData` | Execution count | Calls with no type profile |
| `JumpData` / `BranchData` | Taken / not-taken counts | Feeds block frequencies and `unstable_if` pruning |
| `ReceiverTypeData` / `VirtualCallData` | Rows of (class, count) plus a total | `invokevirtual`, `invokeinterface`, `checkcast`, `instanceof`, `aastore` |
| `TypeEntries` (arguments, return, parameters) | One class or "unknown", plus null seen; no counter | Controlled by `TypeProfileLevel` |
| `SpeculativeTrapData` | Which inlining context a failed speculation came from | Lets C2 retry speculation in other contexts |

`TypeProfileWidth` = 2 rows per receiver record (range 0 to 8). `TypeProfileLevel` is a three-digit `XYZ` flag (parameters, return values, arguments; 0 = off, 1 = JSR 292 only, 2 = all methods), with default 111 on x86 and AArch64, so argument and return profiling is on only around method handles and `invokedynamic` by default; `TypeProfileArgsLimit` = 2 ([globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp); [OpenJDK wiki](https://wiki.openjdk.org/x/l4DR)).

**Approximate on purpose.** The header warns that "all data in the profile is approximate", with inaccuracies from "counter overflow, multiprocessor races during data collection, space limitations, missing MDO blocks", and that "bad or missing data will degrade optimization quality but will not affect correctness". Short counters saturate, forming "a small lattice which approximates the ideal of an infinite-precision counter" ([methodData.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/oops/methodData.hpp)).

**Two failure modes** named by the OpenJDK wiki: *immaturity*, compiling before the profile is stable, and *pollution*, where a shared method such as `ArrayList.contains` fills its two rows with whichever types came first while the total count keeps growing, which signals the table was too small ([wiki](https://wiki.openjdk.org/x/l4DR)).

**How C2 reads a call profile.** In `doCall.cpp`, C2 first tries a *speculative receiver type* if one reached the call and the site has not trapped too often for `Reason_speculate_class_check`. Otherwise it looks at the site's morphism. With one receiver, two receivers (`UseBimorphicInlining`), or a major receiver holding at least 90% of the count, it inlines behind a class check. The miss path is an uncommon trap for monomorphic and bimorphic sites (unless traps have piled up), and an ordinary virtual call for a polymorphic site with a major receiver ([doCall.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/doCall.cpp)).

**Speculative types** (`UseTypeSpeculation`, on by default) attach a profiled type to a value as a separate "speculative" part of its C2 type, so that a type learned from an argument or return profile can resolve a call deeper in inlined code whose own profile is polluted ([c2_globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp); [Westrelin, 2013](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2013-September/011595.html)). A failed speculative check traps with its own reason and its own, higher limit (`PerMethodSpecTrapLimit` = 5,000 versus 100), recorded in `SpeculativeTrapData` ([globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp)).

### Truffle - Profiles Inside the AST

*In Truffle the language implementer writes profiles by hand as fields of AST nodes, and partial evaluation turns each one into a constant, a guard or nothing.*

The `com.oracle.truffle.api.profiles` package provides `BranchProfile` (speculate that a branch is never taken), `ConditionProfile` and `CountingConditionProfile`, `LoopConditionProfile`, `ValueProfile`, primitive value profiles (`IntValueProfile`, `DoubleValueProfile`, ...) and *inlined* variants that Truffle DSL node inlining uses ([Truffle javadoc](https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/package-summary.html)). A profile "uses the Truffle compiler directives to guard for and/or forward runtime information to the compiler".

`ValueProfile` comes in two flavours: an identity profile that remembers one particular instance and an exact-class profile that remembers one concrete class. Both are "limited to capture monomorphic profiles only"; once a second identity or class arrives the profile goes generic and costs nothing in compiled code ([ValueProfile javadoc](https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/ValueProfile.html)). Self-specializing nodes are a richer form of the same thing: a node's current specialization *is* its type feedback ([[Partial Evaluation and Self-Specializing Interpreters]]).

Because profiles live in nodes, Truffle fights pollution by **splitting**: when a node reports a polymorphic specialization, the runtime marks call targets with several callers as "needs split", and a later call from one site clones the target so that it "executes the new target with a clean profile", re-profiled for that caller only ([GraalVM docs](https://www.graalvm.org/dev/graalvm-as-a-platform/language-implementation-framework/splitting/Splitting/)). Splitting is on by default; it is the AST-level version of [[Monomorphization]] and of SpiderMonkey's trial inlining.

### .NET and WebAssembly - Instrumented Tiers

*Statically typed runtimes use feedback mostly for one thing, devirtualizing calls, and collect it in a dedicated instrumented tier.*

- **.NET 8 Dynamic PGO.** A method runs uninstrumented, then in an unoptimized instrumented tier, then optimized with the data. Branch counts use a "racy" scalable approximate counter (about 0.5% off in the author's test, far faster than interlocked updates); call sites use reservoir sampling of receiver types with a reservoir of 32. The optimizer emits guarded devirtualization: a type check plus an inlined fast path for the most common type, with multi-type guesses available but off by default ([.NET 8 performance post](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/); [[Virtual and Interface Dispatch]]).
- **WebAssembly in V8.** Liftoff emits code at each `call_indirect` and `call_ref` site to update a feedback vector with "the call targets and counts"; entries go monomorphic, polymorphic (up to four targets) and megamorphic (more than four, no inlining). TurboFan inlines up to four targets and, since Chrome 137, can deopt back into Liftoff. Dart microbenchmarks gained 1.59× on average, realistic applications 1 to 8% ([v8.dev, 2025](https://v8.dev/blog/wasm-speculative-optimizations); [[WebAssembly]]).

### Worked Example - One Add, Three Lives

*The same JavaScript function, fed three different histories, gets three different optimized versions purely from its feedback. The traces are hand-written illustrations of the documented lattice, not captured engine output (untested).*

```js
function sum(a) {
  let s = 0;
  for (let i = 0; i < a.length; i++) s = s + a[i];
  return s;
}
```

Feedback for the `s + a[i]` slot (`kBinaryOp`) and the `a[i]` slot (`kLoadKeyed`) after warm-up:

| History | `+` feedback | `a[i]` feedback | What the optimizer can emit |
|---|---|---|---|
| `sum([1, 2, 3])` many times | `kSignedSmall` (`0x1`) | monomorphic, `PACKED_SMI_ELEMENTS` | Map check on `a`, untagged int32 adds with an overflow check that deopts |
| then once `sum([1e9, 1e9])` (both Smis with 31-bit Smis, but the sum is not) | `0x1 \| 0x3` = `kSignedSmallInputs` | still `PACKED_SMI_ELEMENTS` | Overflow is no longer "never": the add must produce a wider integer or a double instead of deopting |
| then once `sum(["a", "b"])` | `0 + "a"` mixes a number and a string, which the add code records as `kAny` (`0x1FF`) ([V8 7.0 source](https://chromium.googlesource.com/v8/v8.git/+/refs/tags/7.0.199/src/ic/binary-op-assembler.cc)); OR-ing anything with `0x1FF` stays `0x1FF` | polymorphic: Smi and generic elements | Generic add via a builtin call; no speculation on this site |

Two points the table makes concrete. First, one call with strings permanently degrades this site for every caller, which is pollution; a per-caller copy (trial inlining, splitting) would keep the numeric callers fast. Second, nothing in the feedback ever narrows again: if the string call happened once during start-up, the site stays generic until the feedback vector is flushed, which is staleness.

### Side by Side

| Engine | Written by | Store | Encoding | Read by | Pollution fix |
|---|---|---|---|---|---|
| **V8 (JS)** | Ignition, Sparkplug, IC handlers | Feedback vector per function, allocated lazily | IC states; OR-able hint bit sets; call counts | Maglev, TurboFan | No per-caller copies found in this run's sources; `SpeculationMode` backs off after a deopt |
| **V8 (Wasm)** | Liftoff | Wasm feedback vector | Up to 4 targets with counts | TurboFan | Polymorphic inlining up to 4 |
| **JavaScriptCore** | LLInt, Baseline | Per-bytecode metadata | Last-value buckets, `SpeculatedType` sets, case flags, array profiles | DFG, FTL | Exit-site profiling; re-profiling with backoff |
| **SpiderMonkey** | Baseline Interpreter, Baseline JIT | IC stubs in `ICScript` | CacheIR | Warp (transpiler) | Trial inlining: specialized ICScripts per site |
| **HotSpot** | Interpreter, C1 tier 3 | MethodData per method | Counters, (class, count) rows, single-type entries | C2, Graal | Speculative types; per-context speculative traps |
| **Truffle** | Interpreter nodes | Fields of AST nodes | Profile objects, node specializations | Graal via partial evaluation | Splitting: clone call targets per caller |
| **.NET** | Tier-0 instrumented code | Per-method PGO data | Approximate counters; 32-entry reservoir of types | Tier-1 RyuJIT | Guarded devirtualization with fallback |

## ***Where It Is Now***

---

*As of December 2026 the designs above are stable; the active work is on making profiles more trustworthy, cheaper to collect, reusable across runs, and present in more tiers and languages.*

- **HotSpot receiver profiles got more reliable.** JDK-8357258 found that the interpreter and C1 claimed receiver rows non-atomically, so one receiver's record could be lost and duplicates could fill the table and report a site as megamorphic when it was not, and that one C1 path skipped the polymorphic counter. The fix, integrated on 5 January 2026 (commit `e676c9de`), shares the profiling code between the interpreter and C1 and installs receiver slots only atomically; it is x86-specific and deliberately leaves counter updates non-atomic. The motivation includes [[AOT Caches and Training Runs|Leyden]], which stores profiles in the AOT cache where a misleading one persists ([JDK-8357258](https://bugs.openjdk.org/browse/JDK-8357258); [hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2026-January/116966.html)).
- **V8 baseline code now acts on feedback.** V8 main lists `sparkplug_plus`, "dynamic patching on JS baseline code", and `homomorphic_ic`, the new same-handler IC state with an 8-entry local cache, among its shipped (on-by-default) feature flags as of 12 December 2026 ([feature-flags.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/feature-flags.h); [flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)). Sparkplug Plus is built only on some architectures (x64 and arm64, with riscv64 and loong64 ports merged in 2026); its riscv64 port describes it as adding "speculative fast paths and inline Smi operations to baseline code" with patchable call sites ([V8 commit, Dec 2026](https://github.com/v8/v8/commit/a63b6ab76a6171eb5c67dfc1504dd1ce8ea1d112)). Typed stub lists for equality, compare and arithmetic are keyed on feedback values (`SignedSmall`, `Number`, `InternalizedString`, `Receiver`) ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)). This run found no v8.dev post describing either feature, so how much they gain is unconfirmed.
- **V8 refined its arithmetic lattice.** The `kAdditiveSafeInteger`, `kBigInt64` and `kStringWrapper` points sit in today's `BinaryOperationFeedback`; the 2018 source had only `kSignedSmall`, `kNumber`, `kNumberOrOddball`, `kString`, `kBigInt` and `kAny` ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h); [binary-op-assembler.cc, V8 7.0](https://chromium.googlesource.com/v8/v8.git/+/refs/tags/7.0.199/src/ic/binary-op-assembler.cc)).
- **JSC's type lattice keeps growing.** `SpeculatedType` now uses 50 fundamental bits, including `SpecFloat16Array`, against 40 in 2020 ([SpeculatedType.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/SpeculatedType.h)).
- **Feedback moved into WebAssembly.** Wasm call feedback, speculative inlining and deopts shipped in Chrome 137 (2025) ([v8.dev](https://v8.dev/blog/wasm-speculative-optimizations)).
- **Profiles are being persisted.** HotSpot's Leyden work stores profiles in the AOT cache so that a new process need not re-profile from scratch, which is why JDK-8357258 cared about profile accuracy ([[AOT Caches and Training Runs]]).

## ***Trade-offs & Open Problems***

---

*Feedback is a bet that the past predicts the future. Every design choice trades how quickly that bet can be made against how often it is wrong and how much it costs to keep asking.*

| Design choice | Wins | Loses |
|---|---|---|
| Collect in the slow tiers only | Optimized code pays no profiling cost | Optimizer runs "blind" after warm-up; stale feedback is never corrected ([Flückiger et al.](https://arxiv.org/pdf/2010.02080)) |
| Flags ("ever seen") instead of counts | Tiny, race-free, matches the exit cost model | Cannot express "rare but present"; one outlier disables speculation |
| Counts and major-receiver thresholds | Can bet on 90% when the fallback is cheap | Bigger records; races make counts approximate |
| Per-function storage | Simple, cheap to allocate and flush | Pollution from many callers |
| Per-call-site copies (trial inlining, splitting) | Precise feedback for the hot path | More memory, more compiles, needs heuristics for when to split |
| Sampling values (JSC buckets) | Very cheap per execution | May miss rare values; needs longer warm-up to be sure |
| Lazy allocation | Saves heap on cold functions | First optimizations wait longer; feedback starts empty each run |

Open problems:

- **Staleness and the missing way back.** Lattices only widen, so a program whose behaviour narrows after start-up (a variable that held a string once, then only numbers) keeps generic code. Flückiger et al. sample optimized native code with hardware performance counters to spot this, recompiling when samples show the feedback is more generic than reality; overhead was mostly under 3% and peak speed-ups 1.1× to 1.5× on three benchmarks, in the Ř research VM for R ([DLS 2020](https://arxiv.org/pdf/2010.02080); [[Precise Hardware Sampling]]). No production engine does this by default as far as this run found.
- **Pollution versus code growth.** Splitting and trial inlining ([[Trial Inlining and Context-Sensitive Profiles]], planned note) fix polluted profiles by duplicating code and profiles; how far to go is a heuristic, shared with [[JIT Inlining Heuristics]] and [[Function Specialization]].
- **Races and reproducibility.** HotSpot accepts racy profiles by design; JDK-8357258 showed races can do more than add noise, by turning monomorphic sites megamorphic, and suspected run-to-run variance as a result. Persisted profiles make such errors last.
- **Representativeness of persisted profiles.** A training run that never hits the rare path produces feedback that is confidently wrong in production, the same risk as AOT [[Profile-Guided Optimization]].
- **Explaining feedback to programmers.** A single odd call (the strings in the worked example) can slow a hot function for good. Engines expose this only through internal tracing flags; performance cliffs from feedback are still found one at a time.
- **Feedback for static languages.** Wasm and .NET use feedback mainly for calls. How much of the JavaScript playbook (value profiles, arithmetic hints, representation selection) pays off when static types are already known is open.

## ***Resources***

---

*Engine sources and design posts first, then papers.*

**V8**
- V8 source: [feedback-vector.h](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/objects/feedback-vector.h), [feedback-vector.cc](https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector.cc), [feedback-vector-inl.h](https://raw.githubusercontent.com/v8/v8/main/src/objects/feedback-vector-inl.h), [globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h) (`BinaryOperationFeedback`, `CompareOperationFeedback`, `InlineCacheState`, `SpeculationMode`), [flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h), [feature-flags.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/feature-flags.h), and the older [binary-op-assembler.cc (7.0)](https://chromium.googlesource.com/v8/v8.git/+/refs/tags/7.0.199/src/ic/binary-op-assembler.cc).
- [A lighter V8 (2019)](https://v8.dev/blog/v8-lite): lazy feedback allocation.
- [Sparkplug (2021)](https://v8.dev/blog/sparkplug) and [Maglev](https://v8.dev/blog/maglev): who reads and writes feedback.
- [Speculative Optimizations for WebAssembly using Deopts and Inlining (Jun 2025)](https://v8.dev/blog/wasm-speculative-optimizations).
- [Sparkplug Plus riscv64 port (Dec 2026)](https://github.com/v8/v8/commit/a63b6ab76a6171eb5c67dfc1504dd1ce8ea1d112).

**JavaScriptCore**
- Filip Pizlo, [Speculation in JavaScriptCore (Jul 2020)](https://webkit.org/?p=10308): profiling, flags versus counts, the cost model.
- WebKit, [JSC Type Inference](https://docs.webkit.org/Deep%20Dive/JSC/JSCTypeInference.html).
- WebKit source: [SpeculatedType.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/SpeculatedType.h), [ValueProfile.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ValueProfile.h), [ArrayProfile.h](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/bytecode/ArrayProfile.h).

**SpiderMonkey**
- Jan de Mooij, [Warp: Improved JS performance in Firefox 83 (Nov 2020)](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/).

**HotSpot**
- OpenJDK source: [methodData.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/oops/methodData.hpp), [globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp), [c2_globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp), [doCall.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/doCall.cpp).
- OpenJDK wiki, [Type profiles](https://wiki.openjdk.org/x/l4DR): immaturity and pollution.
- Roland Westrelin, [8024070: C2 needs some form of type speculation (2013)](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2013-September/011595.html).
- Aleksey Shipilev, [JDK-8357258: x86: Improve receiver type profiling reliability](https://bugs.openjdk.org/browse/JDK-8357258) and its [integration notice (Jan 2026)](https://mail.openjdk.org/pipermail/hotspot-dev/2026-January/116966.html).

**Truffle and .NET**
- [Truffle profiles package](https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/package-summary.html), [ValueProfile](https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/profiles/ValueProfile.html), [Splitting algorithm](https://www.graalvm.org/dev/graalvm-as-a-platform/language-implementation-framework/splitting/Splitting/).
- Stephen Toub, [Performance Improvements in .NET 8 (Sep 2023)](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/): Dynamic PGO section.

**Papers**
- Urs Hölzle, David Ungar, "Optimizing Dynamically-Dispatched Calls with Run-Time Type Feedback", PLDI 1994 ([Self bibliography](https://bibliography.selflanguage.org/type-feedback.html)).
- Olivier Flückiger, Andreas Wälchli, Sebastián Krynski, Jan Vitek, [Sampling Optimized Code for Type Feedback](https://arxiv.org/pdf/2010.02080), DLS 2020.

## ***Related Notes***

---

*Where feedback comes from, who consumes it, and what happens when it is wrong.*

- [[Inline Caches and Code Patching]] — The caches whose state is most of the feedback; V8 stores both in one vector.
- [[Hidden Classes and Elements Kinds]] — The maps and elements kinds that property and array feedback records.
- [[Deoptimization and Speculation]] — The cost model, exit counting and deopt loops that close the feedback loop.
- [[Dynamic Value Representation]] — How JSC and V8 turn numeric feedback into unboxed representations.
- [[Tiering Policies and Warm-up]] — When enough feedback has been collected, and V8's tiering thresholds.
- [[JIT Inlining Heuristics]] — Call-site feedback as the main input to inlining; trial inlining.
- [[Trial Inlining and Context-Sensitive Profiles]] — Per-caller profiles in SpiderMonkey, Truffle and HotSpot (planned note).
- [[Megamorphic Property Caches]] — What happens after a property site's feedback goes megamorphic (planned note).
- [[JIT Compilation]] — The tiers that write and read feedback.
- [[Verified JIT Compilers]] — Proofs that hold for any feedback, even feedback an attacker shaped.
- [[Quickening and Interpreter Specialization]] — CPython's specializing interpreter, where rewritten instructions double as feedback.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Truffle nodes whose specializations are their own profiles.
- [[Profile-Guided Optimization]] — The ahead-of-time version of the same idea.
- [[AOT Caches and Training Runs]] — Persisting profiles across runs, and the risk of persisting bad ones.
- [[Virtual and Interface Dispatch]] — Devirtualization, the main use of call feedback in static languages.
- [[Monomorphization]] and [[Function Specialization]] — Static per-type copies; splitting is the dynamic analogue.
- [[On-Stack Replacement]] — Loop feedback slots and OSR entry.
- [[WebAssembly]] — Liftoff feedback and speculative inlining for Wasm.
- [[Dataflow Analysis]] and [[Abstract Interpretation]] — The lattice theory behind feedback merging and prediction propagation.
- [[Sampling Profilers and Safepoint Bias]] and [[Precise Hardware Sampling]] — Sampling as an alternative way to observe optimized code.
- [[Code Layout]] — Where branch-count feedback goes.
