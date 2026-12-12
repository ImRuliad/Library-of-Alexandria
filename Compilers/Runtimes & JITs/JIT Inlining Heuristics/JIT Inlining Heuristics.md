---
tags:
  - compilers
  - jit
  - inlining
  - hotspot
  - graal
  - v8
  - dotnet
  - speculation
  - profiling
status: complete
sources:
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/bytecodeInfo.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/doCall.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/c2_globals.hpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/globals.hpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compiler_globals.hpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compilerDefinitions.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/ci/ciMethod.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/cpu/x86/macroAssembler_x86.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/c1/c1_GraphBuilder.cpp
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2019-December/036332.html
  - https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html
  - https://mail.openjdk.org/pipermail/leyden-dev/2025-October/002765.html
  - https://mail.openjdk.org/archives/list/leyden-dev@openjdk.org/thread/WKTUJNQMXBUGOL4OGJCF5KE6WFC2AAO3
  - https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/GreedyInliningPolicy.java
  - https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/AbstractInliningPolicy.java
  - https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/common/GraalOptions.java
  - https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/priorityinline/PriorityInliningPhase.java
  - https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/phases/HighTier.java
  - https://github.com/oracle/graal/blob/master/compiler/CHANGELOG.md
  - https://www.graalvm.org/release-notes/25.3/
  - https://github.com/graalvm/graalvm-community-jdk25u/issues/158
  - http://aleksandar-prokopec.com/publications/prio-inliner/
  - https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.cc
  - https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.h
  - https://github.com/v8/v8/blob/main/src/flags/flag-definitions.h
  - https://github.com/v8/v8/blob/main/src/objects/shared-function-info-inl.h
  - https://github.com/v8/v8/blob/main/src/objects/feedback-vector.cc
  - https://github.com/v8/v8/blob/main/src/compiler/bytecode-graph-builder.cc
  - https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inlinepolicy.cpp
  - https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.h
  - https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.cpp
  - https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/compiler.h
  - https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/jitconfigvalues.h
  - https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/
  - https://bibliography.selflanguage.org/type-feedback.html
  - https://bernsteinbear.com/blog/inlining-heuristics/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Call-Site Frequency Is a Ratio|Call-Site Frequency Is a Ratio]]
    - [[#Size Proxies|Size Proxies]]
    - [[#Guarded Inlining Through Virtual Calls|Guarded Inlining Through Virtual Calls]]
    - [[#Budgets Per Compilation|Budgets Per Compilation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#HotSpot C1 - Size Only|HotSpot C1 - Size Only]]
    - [[#HotSpot C2 - The Inline Tree|HotSpot C2 - The Inline Tree]]
    - [[#Worked Example - C2 on Six Call Sites|Worked Example - C2 on Six Call Sites]]
    - [[#HotSpot C2 - Virtual Calls and the Receiver Profile|HotSpot C2 - Virtual Calls and the Receiver Profile]]
    - [[#Worked Example - Same Mix, Different First Arrivals|Worked Example - Same Mix, Different First Arrivals]]
    - [[#Graal - Greedy and Priority Inlining|Graal - Greedy and Priority Inlining]]
    - [[#V8 TurboFan - A Sorted Candidate Set and a Bytecode Budget|V8 TurboFan - A Sorted Candidate Set and a Bytecode Budget]]
    - [[#Worked Example - TurboFan Trace|Worked Example - TurboFan Trace]]
    - [[#V8 Maglev and Turbolev|V8 Maglev and Turbolev]]
    - [[#.NET RyuJIT - Inlining Without Deoptimization|.NET RyuJIT - Inlining Without Deoptimization]]
    - [[#SpiderMonkey - Trial Inlining|SpiderMonkey - Trial Inlining]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A JIT decides inlining with numbers an ahead-of-time compiler never has: how often each call site ran, which receiver types it saw, and sometimes how big the callee came out last time it was compiled. The heuristics themselves are surprisingly blunt: a frequency ratio, a size in bytecode bytes, and a per-compilation budget.*

- **What it's for.** [[Inlining]] is the optimization that unlocks the others ([[Escape Analysis]], constant folding, [[Bounds Check Elimination]]), and in object-oriented and dynamic languages almost every call is virtual. A JIT inlines through virtual calls by guessing the receiver from its profile and keeping a way back ([[Deoptimization and Speculation]]).
- **HotSpot C2.** Frequency is `call-site count / caller invocations`. At or above 0.25 the callee may be up to `FreqInlineSize` = 325 bytecode bytes, below it only `MaxInlineSize` = 35. Below 0.0085 it is refused outright, and a callee whose earlier compiled body exceeds `InlineSmallCode` (2500 bytes on 64-bit tiered builds) is refused too ([bytecodeInfo.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/bytecodeInfo.cpp)). Depth limit 15, recursion 1 level, about 8000 inlined bytecodes per compile.
- **HotSpot receivers.** Two profile rows per call site. One type: inline behind a guard that deoptimizes. Two types: two guards. One type with 90% or more: inline it and keep a real virtual call for the rest ([doCall.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/doCall.cpp)). Measured here: a 95/2.5/2.5 receiver mix was inlined or not depending only on which types arrived first.
- **Graal.** Since GraalVM 25.3 the default is the *priority inliner* that explores the call graph and alternates inlining with optimization ([CHANGELOG](https://github.com/oracle/graal/blob/master/compiler/CHANGELOG.md); Prokopec et al., CGO 2019). The older greedy policy refuses callees whose *previous compiled graph* was large, a profiled compiled size.
- **V8 TurboFan.** Candidates are sorted by `frequency / bytecode size` and inlined one per round against a 920-byte cumulative budget. Callees over 460 bytes are never inlined, and tiny callees (≤ 30 bytes on V8 main, 27 in Node 22's V8 12.4) bypass the budget ([js-inlining-heuristic.cc](https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.cc), [flag-definitions.h](https://github.com/v8/v8/blob/main/src/flags/flag-definitions.h)). Up to 4 targets are inlined at a polymorphic site.
- **.NET.** RyuJIT has no deoptimizer, so its profile-driven policy multiplies a size threshold by a profile boost and guards devirtualized calls with a real fallback call ([inlinepolicy.cpp](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inlinepolicy.cpp)).
- **As of December 2026:** Graal's priority inliner is the default in GraalVM 25.3 but was not backported to the community 25 LTS tree; OpenJDK's Leyden work stores C2 inlining decisions in the AOT cache, and a 2025 proposal to feed back profiled compiled sizes cut the code cache 3 to 5% with no speed change.

---

## ***The Problem***

---

*Inlining makes code faster only while it fits; every JIT has to trade the next optimization against compile time, code cache space and instruction-cache misses, with no time to try alternatives.*

An ahead-of-time compiler can spend seconds on a module and still guesses: it doesn't know which calls are hot, and a virtual call has no known target. A JIT knows both, but it pays for compilation while the program runs ([[JIT Compilation]], [[Tiering Policies and Warm-up]]). Four questions follow:

1. **Is this call site worth it?** A call that runs once per million invocations of its caller isn't worth growing the caller.
2. **How big will the callee become?** The only cheap measure is the size of the input (bytecode bytes, IR nodes), and that predicts final machine code poorly.
3. **Which method is being called?** For a virtual call, the answer comes from the profile and is a guess; a wrong guess must be survivable.
4. **When to stop?** The inlining tree is exponential in depth; every compiler sets budgets per compilation.

The answers differ more in tuning than in kind, which is why the rest of this note reads mostly like a list of thresholds with reasons attached.

---

## ***Foundations***

---

*Four ideas cover every JIT here: frequency measured relative to the caller, size measured on the input, guarded inlining through virtual calls, and a budget for the whole compilation.*

### Call-Site Frequency Is a Ratio

*Raw call counts don't compare across callers, so JITs divide by how often the caller itself ran.*

HotSpot and V8 compute the same quantity:

$$
\text{freq}(s) = \frac{\text{executions of call site } s}{\text{invocations of the method containing } s}
$$

In plain English: how many times this call happens per call of the caller. A value of 1 means "every time", 0.25 means "one call in four", and a value above 1 means the site is in a loop. HotSpot computes it from the interpreter's method data and invocation counter ([bytecodeInfo.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/bytecodeInfo.cpp)); V8 from the call IC's count over the feedback vector's invocation count ([feedback-vector.cc](https://github.com/v8/v8/blob/main/src/objects/feedback-vector.cc)). V8 then multiplies by the frequency of the enclosing inlined context ([bytecode-graph-builder.cc](https://github.com/v8/v8/blob/main/src/compiler/bytecode-graph-builder.cc)), so a site deep in an inlined loop gets a frequency in the tens of thousands, as the trace below shows.

### Size Proxies

*All the JITs here measure the callee before compiling it, in units that are only loosely tied to the code it will produce.*

| JIT | Unit | Why it misleads |
|---|---|---|
| HotSpot C1/C2 | Bytecode bytes | One `invokevirtual` can expand into a whole inlined tree; a long constant-folded switch shrinks to nothing |
| Graal | IR nodes in the parsed graph | Better, but measured before the optimizations inlining enables |
| V8 | Ignition bytecode bytes | Same as Java bytecode; V8 adds the callee's *already-inlined* bytecode if it was optimized before |
| .NET | IL bytes, then an estimated native size from a linear model | Estimate, not measurement |

The fix every system reaches for is to remember how big the callee came out when it was compiled on its own: HotSpot's `InlineSmallCode` check, Graal's "previous low-level graph size", V8's `GetInlinedBytecodeSize`, and the Leyden proposal discussed below.

### Guarded Inlining Through Virtual Calls

*With a receiver profile, a virtual call becomes "if the type is X, run X's inlined body, else do something slower".*

```java
// source
t += s.area();

// after guarded (monomorphic) inlining, as pseudo-Java
if (s.getClass() == Sq.class) {      // one load and compare
    t += ((Sq) s).s * ((Sq) s).s;    // Sq.area() inlined
} else {
    deoptimize();                    // or: t += s.area(); (a real virtual call)
}
```

The miss path is the design decision. **Deoptimize** (HotSpot's uncommon trap, V8's deopt) keeps the fast path clean because the compiler can assume `s` is a `Sq` afterwards; if the guess goes wrong too often, the method is recompiled with the guard removed. **Call** (the slow path is a normal virtual call) is what you do without a deoptimizer, as in .NET, or when the site is known to be polymorphic. See [[Inline Caches and Code Patching]] for where the receiver profile comes from and [[Virtual and Interface Dispatch]] for the call it replaces.

### Budgets Per Compilation

*Each heuristic says yes to a single call site; budgets stop the sum.*

Typical limits are a maximum depth, a recursion limit, and a cap on the total inlined size or the size of the compiler's graph. When a budget fills, the order in which call sites were considered decides what got in, so compilers that look at the whole tree first (V8's sorted candidates, Graal's priority inliner) beat depth-first ones that inline whatever they meet first.

---

## ***How We Got Here***

---

*Profile-driven inlining came from Self in the early 1990s, HotSpot made it industrial, and the recent work is about looking at the whole call tree and remembering sizes between runs.*

```mermaid
timeline
    title Profile-driven inlining in JITs
    1994 : Self type feedback (Hölzle and Ungar, PLDI) inlines dynamically dispatched calls from the receiver types the runtime saw
    1999 : HotSpot Server compiler (C2) builds an inline tree during parsing with bytecode-size limits
    2010s : V8 Crankshaft then TurboFan, Graal greedy inliner with relevance scaling
    2019 : Priority inlining for Graal (Prokopec et al., CGO) in Oracle's enterprise compiler
    2019 : HotSpot raises MaxInlineLevel from 9 to 15 (JDK 14), almost 3x on one Renaissance benchmark
    2020 : SpiderMonkey Warp trial inlining builds the inline graph during baseline profiling
    2025 : Leyden proposal to feed profiled compiled sizes back to C2
    2026 : GraalVM 25.3 makes priority inlining the default in the open-source compiler
```

- **Self (1994).** Hölzle and Ungar fed run-time receiver types back to the compiler so it could inline any dynamically dispatched call; on large Self programs this cut call frequency by 3.6x and ran 1.7x faster ([Self bibliography](https://bibliography.selflanguage.org/type-feedback.html)). Everything below descends from this.
- **HotSpot depth limit.** C2's `MaxInlineLevel` was 9 until Claes Redestad proposed 15 in December 2019, citing Scala code; one Renaissance sub-benchmark improved almost 3x and none of 15 benchmarks regressed ([RFR 8234863](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2019-December/036332.html)). Modern code (lambdas, streams, Scala collections) builds deep chains of tiny methods.
- **Whole-tree inlining.** Prokopec, Duboscq, Leopoldseder and Würthinger's algorithm "incrementally explores a program's call graph, and alternates between inlining and optimizations", with adaptive thresholds, call-site clustering and deep inlining trials, reporting 5% to 3x speedups over earlier approaches ([CGO 2019](http://aleksandar-prokopec.com/publications/prio-inliner/)).

---

## ***How It Works***

---

*Each engine below in the same order: what it measures, what it compares it with, and what it does at virtual calls. Thresholds are from the source on each project's main branch in December 2026 unless a version is named.*

### HotSpot C1 - Size Only

*The tier-3 profiling compiler inlines small methods and ignores the profile it is busy collecting.*

C1 refuses a callee bigger than `C1MaxInlineSize` = 35 bytecode bytes ("callee is too large"), deeper than `C1MaxInlineLevel` = 9, more than 1 level recursive, or with too much stack ([c1_GraphBuilder.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/c1/c1_GraphBuilder.cpp); values from `-XX:+PrintFlagsFinal` on JDK 21.0.13). It doesn't look at frequency, so C1 and C2 often inline differently: in the run below C1 inlined the 8-byte `midWarm` and refused the 52-byte `mid`, which C2 inlined.

### HotSpot C2 - The Inline Tree

*C2 decides each call site while parsing, filtering it through a positive test, a negative test and some global limits.*

```mermaid
flowchart TD
    A[Call site while parsing] --> B{Forced? annotation, CompileCommand}
    B -- yes --> Y[Inline]
    B -- no --> C{"freq >= 0.25, or constructor / boxing / Iterator?"}
    C -- yes --> D{"bytecode size <= 325 (FreqInlineSize)?"}
    C -- no --> E{"already compiled > InlineSmallCode/4?"}
    E -- yes --> N1[Refuse: already compiled into a medium method]
    E -- no --> F{"bytecode size <= 35 (MaxInlineSize)?"}
    D -- no --> N2[Refuse: hot method too big]
    F -- no --> N3[Refuse: too big]
    D -- yes --> G{Negative checks}
    F -- yes --> G
    G -- "compiled > InlineSmallCode, never executed, freq < 0.0085" --> N4[Refuse]
    G -- pass --> H{"depth <= 15, recursion <= 1, total < 8000 bytecodes, node count OK?"}
    H -- no --> N5[Refuse or delay to incremental inlining]
    H -- yes --> Y
```

The details, all from [bytecodeInfo.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/bytecodeInfo.cpp) and the flag files:

| Check | Default | Notes |
|---|---|---|
| `InlineFrequencyRatio` | 0.25 | At or above this frequency the size limit becomes `FreqInlineSize` |
| `FreqInlineSize` / `MaxInlineSize` | 325 / 35 bytecode bytes | "hot method too big" / "too big" |
| `MinInlineFrequencyRatio` | 0.0085 | Below it, "low call site frequency"; the floor is also at least 1 / (tier-4 minimum invocations) |
| `MaxTrivialSize` | 6 bytes | Methods this small skip the frequency objections |
| `InlineSmallCode` | 1000 on x86 by default, set to 2500 when tiered C2 runs on 64-bit ([compilerDefinitions.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compilerDefinitions.cpp)) | Refuse if the callee's existing compiled body is larger; at cold sites the limit is a quarter of that |
| `MaxInlineLevel` / `MaxRecursiveInlineLevel` | 15 / 1 | |
| `DesiredMethodLimit` | 8000 bytecode bytes (a developer flag) | Total inlined bytecodes per compilation |
| `NodeCountInliningCutoff` / `LiveNodeCountInliningCutoff` | 18000 / 40000 IR nodes | Past the first, further inlines are delayed to *incremental inlining*, which runs after parsing when dead nodes are known |

Two further rules matter in practice. Constructors, boxing methods and methods returning an `Iterator` get the hot size limit regardless of frequency when escape analysis is on, because inlining them is what lets [[Escape Analysis]] remove the allocation (`is_init_with_ea`). And methods that threw more than 50 times are inlined if under 200 bytes ("many throws"), so the throw can become a branch.

### Worked Example - C2 on Six Call Sites

*Six calls from one method, chosen to hit one rule each.*

```java
static int step(int i) {
    int acc = tiny(i) + mid(i);              // 4 B and 52 B, every call
    if (i % 2 == 0) acc += warm(i);          // 52 B, freq 0.5
    if (i % 10 == 0) acc += midWarm(i);      // 8 B (calls mid), freq 0.1
    if (i % 1000 == 0) acc += cold(i);       // 53 B, freq 0.001
    if (i % 1000 == 1) acc += coldSmall(i);  // 13 B, freq 0.001
    acc += huge(i);                          // 369 B, every call
    return acc;
}
```

`java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining -XX:+PrintCompilation Inl 4` on OpenJDK 21.0.13 (x86-64, run for this note), the tier-4 (C2) compile of `step`:

```text
32   23       4       Inl::step (77 bytes)
                              @ 1   Inl::tiny (4 bytes)   inline (hot)
                              @ 5   Inl::mid (52 bytes)   inline (hot)
                              @ 18   Inl::warm (52 bytes)   inline (hot)
                              @ 32   Inl::midWarm (8 bytes)   inline (hot)
                                @ 1   Inl::mid (52 bytes)   inline (hot)
                              @ 47   Inl::cold (53 bytes)   too big
                              @ 63   Inl::coldSmall (13 bytes)   low call site frequency
                              @ 70   Inl::huge (369 bytes)   hot method too big
```

Reading it against the table:

- `mid` and `warm` (52 bytes) pass because their frequency is at least 0.25, so the limit is 325.
- `midWarm` runs at frequency 0.1, so its limit is 35; it is only 8 bytes. Its own call to `mid` is judged with `midWarm`'s counters, where it runs every time.
- `cold` (53 bytes) fails the *size* test first: at frequency 0.001 the limit is 35.
- `coldSmall` (13 bytes) fits under 35 but fails the *frequency floor*, 0.001 < 0.0085.
- `huge` runs every time but is over 325.
- "(hot)" is not a verdict about the call site: it is the default message C2 prints for any successful inline (`set_msg("inline (hot)")` in `ok_to_inline`).

### HotSpot C2 - Virtual Calls and the Receiver Profile

*C2 tries the class hierarchy first, then a two-row type profile with a 90% majority rule.*

1. **Class hierarchy analysis.** If only one loaded class implements the method, C2 calls it directly and records a dependency; loading another class later invalidates the code ([[Virtual and Interface Dispatch]]).
2. **Type profile** ([doCall.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/doCall.cpp)). The profile keeps `TypeProfileWidth` = 2 receiver rows plus a counter for everything else. Then:

| Profile at the site | What C2 emits | Miss path |
|---|---|---|
| One type (monomorphic) | Guard + inlined body | Uncommon trap, recompile on repeat |
| Two types, `UseBimorphicInlining` | Two guards + two inlined bodies | Uncommon trap (`Reason_bimorphic`) |
| Top type ≥ `TypeProfileMajorReceiverPercent` = 90% | Guard + inlined body for that type | A real virtual call |
| Anything else | Virtual call (vtable or itable) | none |

If an uncommon trap at the site fires too often, the next compile uses a virtual call for the miss path instead ([[Deoptimization and Speculation]]).

### Worked Example - Same Mix, Different First Arrivals

*The receiver rows are claimed by the first types seen, so a 95% type that shows up third can be invisible.*

The same `sum` loop over 1000 shapes, 95% `Sq`, 2.5% `Circ`, 2.5% `Tri`, compiled twice (OpenJDK 21.0.13, run for this note). Only the array order differs:

```java
static double sum(Shape[] shapes) {
    double t = 0;
    for (Shape s : shapes) t += s.area();
    return t;
}
// Run A: shapes[0] is a Circ, shapes[1] a Tri, the rest Sq (with a few more Circ and Tri)
// Run B: the same counts, but the Circ and Tri entries come at the end of each 40
```

```text
Run A:   @ 27   Inl$Shape::area (0 bytes)   virtual call
Run B:   @ 27   Inl$Sq::area (10 bytes)   inline (hot)
```

In run A, `Circ` and `Tri` filled both profile rows before any `Sq` arrived, so every `Sq` was counted in the "other" counter and no row reached 90%. The profiling code says why: with "no receiver in the table, and the table is full" it increments the polymorphic counter ([macroAssembler_x86.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/cpu/x86/macroAssembler_x86.cpp)). In run B, `Sq` took row 0 with 95% and was inlined behind a guard. This is one reason JIT performance depends on warm-up order ([[Compiler Benchmarking Methodology]]).

### Graal - Greedy and Priority Inlining

*Graal measures IR nodes instead of bytecode, and since 25.3 it ranks the whole call tree before committing.*

**Greedy policy** (still used where the priority inliner is off, including Native Image runtime compilation for now, per a comment in [HighTier.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/phases/HighTier.java)). From [GreedyInliningPolicy.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/GreedyInliningPolicy.java) and [GraalOptions.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/common/GraalOptions.java), in order:

1. Refuse if the callee's **previous low-level graph** (from an earlier compile, kept in its profiling info) had more than `SmallCompiledLowLevelGraphSize` = 330 nodes. This is a profiled compiled size.
2. Inline if under `TrivialInliningSize` = 10 nodes.
3. Refuse if the callee's own calls add up to more than `LimitInlinedInvokes` = 5 expected invocations per call.
4. Inline if nodes ≤ `MaximumInliningSize` (300) × *relevance*, where relevance is the call site's probability scaled within the caller and capped at 1 ([AbstractInliningPolicy.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/AbstractInliningPolicy.java)).
5. Stop the whole phase at `MaximumDesiredSize` = 20000 nodes. Megamorphic sites inline types with at least 33% probability; recursion is limited to 5 levels.

**Priority inlining** (the default since GraalVM 25.3, "does extensive analysis of the call graph", [release notes](https://www.graalvm.org/release-notes/25.3/)). Its options show the shape: it expands the call graph up to `CallGraphSizeLimit` = 1200 call nodes and `CallGraphCompilerNodeLimit` = 35000 nodes, runs partial escape analysis during inlining, ranks candidates by benefit against cost with penalties for large subtrees, and inlines up to `InlinedCompilerNodeLimit` = 20000 nodes. Guarded polymorphic inlining takes up to 4 targets with at least 10% probability each ([PriorityInliningPhase.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/priorityinline/PriorityInliningPhase.java)). `-Djdk.graal.UsePriorityInlining=false` restores the greedy policy.

### V8 TurboFan - A Sorted Candidate Set and a Bytecode Budget

*TurboFan collects candidates as it reduces the graph, then inlines the best-value one, re-optimizes, and repeats until the budget is gone.*

From [js-inlining-heuristic.cc](https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.cc) and [flag-definitions.h](https://github.com/v8/v8/blob/main/src/flags/flag-definitions.h):

1. **Hard per-callee limit.** A function with more than `max_inlined_bytecode_size` = 460 bytes of bytecode is "not inlineable" at all ([shared-function-info-inl.h](https://github.com/v8/v8/blob/main/src/objects/shared-function-info-inl.h)). Direct recursion `f → f` is refused; indirect recursion is allowed because small dispatch functions benefit.
2. **Frequency floor.** Sites below `min_inlining_frequency` = 0.15 are dropped. V8 main also lowers it to 0.05 when Maglev is enabled, through a weak implication; Node 22's V8 12.4 reports 0.15.
3. **Small functions skip the queue.** If every target is ≤ `max_inlined_bytecode_size_small` (30 on main, 27 in V8 12.4), counting bytecode already inlined into its optimized code, it is inlined immediately, up to a separate 30000-byte total. Callees taking or returning a heap-allocated number get 75.
4. **Everything else waits in a sorted set**, ordered by

$$
\text{score} = \frac{\text{frequency}}{\text{bytecode size, including what the callee's own optimized code already inlined}}
$$

   so the most calls per byte go first. In `Finalize`, the heuristic inlines **one** candidate per fixpoint round ("to ensure that we don't consume the full inlining budget on things that aren't called very often"), if the running total plus 1.2 × the candidate's size stays under `max_inlined_bytecode_size_cumulative` = 920; otherwise it skips to smaller candidates. The absolute cap is 4600.
5. **Polymorphism.** Up to `kMaxCallPolymorphism` = 4 targets at one site are inlined behind a dispatch on the function.

### Worked Example - TurboFan Trace

*The trace shows the small-function path, the sorted path, and the megamorphic cutoff.*

The same `step`/`sum` program in JavaScript, `node --trace-turbo-inlining inl.js 1` on Node 22.23.5 (V8 12.4.254.21), run for this note, trimmed to the decisions (addresses removed; frequencies vary a little from run to run):

```text
Inlining small function(s) at call site #18:JSCall                <- tiny into step (small path)
Considering <SharedFunctionInfo rare> for inlining ...            <- considered, never a candidate
1 candidate(s) for inlining:
- candidate: JSCall node #24 with frequency 0.999593, 1 target(s):
  - target: <SharedFunctionInfo mid>, bytecode size: 78
Inlining <SharedFunctionInfo mid> into <SharedFunctionInfo step>
...
2 candidate(s) for inlining:
- candidate: JSCall node #94 with frequency 106000, 1 target(s):
  - target: <SharedFunctionInfo step>, bytecode size: 51
- candidate: JSCall node #70 with frequency 107, 1 target(s):
  - target: <SharedFunctionInfo sum>, bytecode size: 133
Inlining <SharedFunctionInfo step> into <SharedFunctionInfo>
...
Inlining small function(s) at call site #161:JSCall               <- rare, now inside the top-level loop
Inlining <SharedFunctionInfo rare> into <SharedFunctionInfo>
```

- `tiny` takes the small path at once; `mid` (78 bytes) is too big for it and goes through the sorted set, at frequency about 1.
- `rare` runs on 1 call in 1000, below the 0.15 floor, so in `step`'s own compile it is never listed as a candidate.
- When the top-level script is optimized, `step` (frequency 106000, the loop's trip count, over 51 bytes) beats `sum` (107 over 133) and is inlined first, one per round; `mid` and `sum` follow in later rounds while budget remains.
- Inside the loop, `rare`'s frequency is 1/1000 of the loop's, about 106, so the same call site now passes the floor and is inlined as a small function. Frequency is relative, so where a callee is inlined changes whether its own calls look hot.
- With `k` = 2 or 4 shape classes, every `area` was inlined into `sum` as small functions with 2 or 4 targets. With 5 classes the call went megamorphic and no `area` candidate appeared.

### V8 Maglev and Turbolev

*V8's mid-tier compiler inlines too, but cautiously.*

Maglev inlining is on by default (`maglev_inlining`), with tighter limits: 100 bytes per callee, the same 920 cumulative budget, small functions ≤ 27 bytes, depth 1 for non-small callees, and a minimum frequency of 0.95, which means Maglev mostly inlines calls that happen on nearly every invocation ([flag-definitions.h](https://github.com/v8/v8/blob/main/src/flags/flag-definitions.h)). Max Bernstein's survey reads Maglev's candidate ranking as call frequency divided by bytecode length, as in TurboFan ([survey, June 2026](https://bernsteinbear.com/blog/inlining-heuristics/)). Turbolev, Maglev's front end feeding the Turboshaft back end as a replacement for TurboFan, has its own non-eager inlining and is still off by default on V8 main (`turbolev` = false).

### .NET RyuJIT - Inlining Without Deoptimization

*RyuJIT uses profiles from tiered PGO, but because it can't deoptimize, every guess keeps a working slow path.*

- **Hard limits.** IL bodies over 100 bytes are never inlined by the default policy, at most 20 levels deep, and inlining may add at most 22x the root method's estimated JIT time ([compiler.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/compiler.h), [inline.cpp](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.cpp)). Callees ≤ 16 IL bytes are always candidates ([inline.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.h)).
- **ExtendedDefaultPolicy** (on by default) raises the IL limit to 128, to 256 when the root has enough profile data, and to 1024 when both root and callee have trusted profile data. It then compares an estimated native size of the callee against `callsite size × multiplier`. The multiplier adds bonuses for observations like constant arguments, foldable branches and struct returns, and with a trusted profile it is scaled by `0.3 + 4.2 × min(freq, 1)` ([inlinepolicy.cpp](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inlinepolicy.cpp), defaults in [jitconfigvalues.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/jitconfigvalues.h)).
- **Why the profile is distrusted.** The source lists reasons: no context-sensitive instrumentation, a shipped static profile that may not match the app, and "We don't support deoptimizations so we can't re-collect profiles if something changes". Callees from `[Intrinsic]`-marked types such as `Span<T>` and `Vector<T>` may go over the time budget a limited number of times, because they usually collapse to a few instructions.
- **Guarded devirtualization** is on by default; its fallback is a real virtual call, not a deopt.

### SpiderMonkey - Trial Inlining

*Firefox decides inlining in the baseline tiers and gives each inlined call site its own profile.*

A function called from many places has one set of inline caches, which goes polymorphic even when each caller passes one type. Warp (Firefox 83, 2020) scans baseline call sites before optimizing and creates a new `ICScript` for the callee *per inlinable call site*; the caller passes it in, so the callee's profile becomes specific to that caller, and the process recurses. Warp then "just inlines based on that without needing its own inlining heuristics" ([Mozilla Hacks](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/)). This tackles the profile pollution the HotSpot row example above shows.

---

## ***Where It Is Now***

---

*As of December 2026: Graal has made whole-call-graph inlining its default, HotSpot is moving inlining knowledge into the Leyden AOT cache, and V8 is still moving between top tiers.*

- **Graal.** GraalVM 25.3 (25.3.4.1 dated 2026-08-25 on the release page) made priority inlining and `MethodDuplicationPhase` the default (GR-77137) ([release notes](https://www.graalvm.org/release-notes/25.3/), [CHANGELOG](https://github.com/oracle/graal/blob/master/compiler/CHANGELOG.md)). A request to backport it to the community JDK 25 update tree was closed in October 2026: a contributor reported it usually helps speed but grows code area or binary size by 10% to 30% depending on the app, and a maintainer asked for more evidence before putting it into a stable tree ([issue #158](https://github.com/graalvm/graalvm-community-jdk25u/issues/158)).
- **HotSpot.** The C2 thresholds are unchanged from the table above. Fei Gao (Arm) proposed in September 2025 to record C2 compiled sizes in a training run and feed them back through compiler directives; median code cache use fell 2.97% (AArch64) and 3.11% (x86) on Renaissance dotty and 5.35% / 4.58% on SPECjbb2015, with no significant performance change ([leyden-dev](https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html)). Vladimir Kozlov replied that `InlineSmallCode` "not always helps" because constant propagation and escape analysis change the result, advised storing data in the AOT cache rather than JSON, and noted the cache already "preserves inlining decisions for C2" so production repeats training-run choices ([reply](https://mail.openjdk.org/pipermail/leyden-dev/2025-October/002765.html)). A Leyden `premain` commit titled "Record inline size for JITed code" landed on March 8, 2026 ([commit notice](https://mail.openjdk.org/archives/list/leyden-dev@openjdk.org/thread/WKTUJNQMXBUGOL4OGJCF5KE6WFC2AAO3)); see [[AOT Caches and Training Runs]].
- **V8.** On V8 main TurboFan remains the default top tier; the small-function limit is 30 (27 in Node 22's V8 12.4), Maglev inlines conservatively, and Turbolev with non-eager inlining is behind a flag.
- **.NET.** Tiered PGO and ExtendedDefaultPolicy are both on by default; the inliner still treats profile data as a hint, not a fact.

---

## ***Trade-offs & Open Problems***

---

*The same few tensions recur in every engine: cheap size measures, polluted profiles, and the order in which a budget is spent.*

| Choice | Gains | Costs |
|---|---|---|
| Bytecode-size thresholds (C2, V8) | Instant to compute, stable across runs | Mispredict machine code size in both directions |
| Profiled compiled size (Graal greedy, V8, Leyden proposal) | Catches callees that blow up | Only exists after the callee was compiled alone; context changes the size |
| Whole-tree priority inlining (Graal 25.3) | Spends the budget where it pays | More compile time and memory; reported 10% to 30% larger code in some apps |
| Deoptimizing miss paths (HotSpot, V8) | Clean fast paths; assumptions hold after the guard | Deopt storms and recompiles when behavior shifts |
| Call-based miss paths (.NET, C2 majority case) | Never falls off a cliff | The compiler can't assume the type after the guard |

Open problems:

- **Profile pollution.** One shared profile per method mixes callers; HotSpot's two rows are claimed first-come, as the worked example shows. SpiderMonkey's per-call-site ICScripts are one fix.
- **Size before optimization.** No engine here predicts the callee's size *after* the constant folding and escape analysis inlining will enable; Graal's priority inliner gets closest by optimizing as it explores.
- **Warm-up sensitivity.** Inlining depends on which types and paths ran before the compile, so the same program can compile differently from run to run ([[Compiler Benchmarking Methodology]]); training-run caches make that repeatable but freeze the training run's choices.
- **Learned policies.** LLVM's learned inliner ships for size in AOT builds ([[ML-Guided Optimization]]); none of the JITs here use a learned policy by default as far as their sources show.

---

## ***Resources***

---

*Primary sources are the inliners' own source files; the flag values come from the same trees or were printed by the local runtimes.*

**Papers and posts**

- U. Hölzle, D. Ungar, "Optimizing Dynamically-Dispatched Calls with Run-Time Type Feedback", PLDI 1994 ([Self bibliography](https://bibliography.selflanguage.org/type-feedback.html)).
- A. Prokopec, G. Duboscq, D. Leopoldseder, T. Würthinger, "An Optimization-Driven Incremental Inline Substitution Algorithm for Just-in-Time Compilers", CGO 2019 ([author page](http://aleksandar-prokopec.com/publications/prio-inliner/)).
- J. de Mooij, "Warp: Improved JS performance in Firefox 83", Mozilla Hacks, Nov 2020 ([post](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/)).
- M. Bernstein, "A survey of inlining heuristics", June 2026 ([post](https://bernsteinbear.com/blog/inlining-heuristics/)).

**HotSpot**

- [bytecodeInfo.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/bytecodeInfo.cpp) (C2 inline tree), [doCall.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/doCall.cpp) (virtual calls), [ciMethod.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/ci/ciMethod.cpp) (call profile and morphism), [macroAssembler_x86.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/cpu/x86/macroAssembler_x86.cpp) (receiver row profiling), [c1_GraphBuilder.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/c1/c1_GraphBuilder.cpp), flags in [c2_globals.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/c2_globals.hpp), [globals.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/globals.hpp), [compiler_globals.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compiler_globals.hpp), [compilerDefinitions.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compilerDefinitions.cpp).
- [RFR 8234863, MaxInlineLevel 9 to 15 (2019)](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2019-December/036332.html); [profiled compiled size proposal (2025)](https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html) and [reply](https://mail.openjdk.org/pipermail/leyden-dev/2025-October/002765.html); [premain commit notice (2026)](https://mail.openjdk.org/archives/list/leyden-dev@openjdk.org/thread/WKTUJNQMXBUGOL4OGJCF5KE6WFC2AAO3).

**Graal**

- [GreedyInliningPolicy.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/GreedyInliningPolicy.java), [AbstractInliningPolicy.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/inlining/policy/AbstractInliningPolicy.java), [GraalOptions.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/common/GraalOptions.java), [PriorityInliningPhase.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/phases/common/priorityinline/PriorityInliningPhase.java), [HighTier.java](https://github.com/oracle/graal/blob/master/compiler/src/jdk.graal.compiler/src/jdk/graal/compiler/core/phases/HighTier.java); [CHANGELOG](https://github.com/oracle/graal/blob/master/compiler/CHANGELOG.md), [25.3 release notes](https://www.graalvm.org/release-notes/25.3/), [backport issue #158](https://github.com/graalvm/graalvm-community-jdk25u/issues/158).

**V8**

- [js-inlining-heuristic.cc](https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.cc) and [.h](https://github.com/v8/v8/blob/main/src/compiler/js-inlining-heuristic.h), [flag-definitions.h](https://github.com/v8/v8/blob/main/src/flags/flag-definitions.h), [shared-function-info-inl.h](https://github.com/v8/v8/blob/main/src/objects/shared-function-info-inl.h), [feedback-vector.cc](https://github.com/v8/v8/blob/main/src/objects/feedback-vector.cc), [bytecode-graph-builder.cc](https://github.com/v8/v8/blob/main/src/compiler/bytecode-graph-builder.cc).

**.NET**

- [inlinepolicy.cpp](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inlinepolicy.cpp), [inline.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.h), [inline.cpp](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/inline.cpp), [compiler.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/compiler.h), [jitconfigvalues.h](https://github.com/dotnet/runtime/blob/main/src/coreclr/jit/jitconfigvalues.h).

**Run locally for this note** (December 10, 2026): OpenJDK 21.0.13 with `-XX:+PrintInlining -XX:+PrintCompilation` and `-XX:+PrintFlagsFinal`; Node 22.23.5 (V8 12.4.254.21) with `--trace-turbo-inlining`, `--v8-options` and `--print-flag-values`. No Graal or .NET runtime here, so their sections are from source only; no timings.

---

## ***Related Notes***

---

*The ahead-of-time version of the same decision, the machinery that makes speculative inlining safe, and the profiles it reads.*

- [[Inlining]] — The ahead-of-time cost models (LLVM, GCC, Go, Rust) that these JIT heuristics trade against.
- [[Sample-Profile Inlining]] — AOT inlining from sampled profiles, the nearest offline cousin of JIT profiles.
- [[Partial Inlining and Function Outlining]] — Inlining only the hot part of a callee too big for these thresholds.
- [[Function Specialization]] — Cloning a callee per call site instead of inlining it.
- [[JIT Compilation]] — The compilers these heuristics live in.
- [[Tiering Policies and Warm-up]] — When C1, C2, Maglev and TurboFan run, and how long profiles have to mature.
- [[Inline Caches and Code Patching]] — The receiver profiles that guarded inlining reads.
- [[Deoptimization and Speculation]] — The uncommon traps behind monomorphic and bimorphic guards.
- [[Virtual and Interface Dispatch]] — CHA, vtables and itables: what a refused virtual inline falls back to.
- [[Escape Analysis]] — Why constructors and boxing methods get the hot size limit.
- [[AOT Caches and Training Runs]] — Leyden's cache that preserves C2 inlining decisions across runs.
- [[Code Cache Management]] — Where over-inlined code ends up, and what it costs.
- [[Compiler Benchmarking Methodology]] — Why warm-up order makes JIT inlining differ from run to run.
- [[ML-Guided Optimization]] — Learned inlining policies, so far ahead-of-time only.
- [[Type Feedback and Value Profiling]] — Call-site feedback, profile pollution, trial inlining and splitting.
