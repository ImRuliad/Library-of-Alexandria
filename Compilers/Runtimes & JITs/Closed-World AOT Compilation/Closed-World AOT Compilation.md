---
tags:
  - compilers
  - runtimes
  - aot
  - closed-world
  - graalvm
  - native-image
  - dotnet
  - native-aot
  - points-to-analysis
  - reflection
  - pgo
status: complete
sources:
  - https://cstancu.github.io/3360610.pdf
  - https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf
  - https://arxiv.org/pdf/2501.19150
  - https://ar5iv.labs.arxiv.org/html/2308.16566
  - https://conf.researchr.org/details/icfp-splash-2025/mplr-2025-papers/10/Fast-and-Compact-Reducing-Size-of-AOT-Compiled-Java-Code-Without-Sacrificing-Perform
  - https://www.graalvm.org/dev/reference-manual/native-image/metadata/
  - https://www.graalvm.org/dev/reference-manual/native-image/metadata/Compatibility/
  - https://www.graalvm.org/dev/reference-manual/native-image/optimizations-and-performance/ClassInitialization/
  - https://www.graalvm.org/jdk25/reference-manual/native-image/optimizations-and-performance/
  - https://docs.oracle.com/en/graalvm/jdk/21/docs/reference-manual/native-image/guides/optimize-native-executable-with-pgo
  - https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md
  - https://www.graalvm.org/release-notes/25.1/
  - https://www.graalvm.org/release-notes/25.2/
  - https://www.graalvm.org/release-notes/25.3/
  - https://oss.oracle.com/pipermail/graalvm-users/2026-July/000333.html
  - https://blogs.oracle.com/graal/oracle-graalvm-for-jdk-24
  - https://blogs.oracle.com/javamagazine/post/pedal-to-the-metal-high-performance-java-with-graalvm-native-image
  - https://blogs.oracle.com/java/post/detaching-graalvm-from-the-java-ecosystem-train
  - https://adtmag.com/articles/2026/03/03/catching-up-with-graalvm.aspx
  - https://en.wikipedia.org/wiki/GraalVM
  - https://learn.microsoft.com/dotnet/core/deploying/native-aot
  - https://learn.microsoft.com/en-us/aspnet/core/fundamentals/native-aot
  - https://devblogs.microsoft.com/dotnet/creating-aot-compatible-libraries/
  - https://medium.com/@MStrehovsky/fight-the-global-warming-compile-your-c-apps-ahead-of-time-9997e953645b
  - https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime
  - https://devblogs.microsoft.com/aspire/aspire-dashboard-native-aot/
  - https://openjdk.org/jeps/8335368
created: 2026-12-09
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Closed-World Assumption|The Closed-World Assumption]]
    - [[#Reachability as a Fixed Point|Reachability as a Fixed Point]]
    - [[#What the Closed World Buys the Optimizer|What the Closed World Buys the Optimizer]]
    - [[#What Breaks the Closed World|What Breaks the Closed World]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Native Image - The Build Loop|Native Image - The Build Loop]]
    - [[#Native Image - Points-to Analysis at Scale|Native Image - Points-to Analysis at Scale]]
    - [[#Native Image - Reachability Metadata|Native Image - Reachability Metadata]]
    - [[#Native Image - Build-Time Class Initialization|Native Image - Build-Time Class Initialization]]
    - [[#Native Image - PGO and Static Profiles|Native Image - PGO and Static Profiles]]
    - [[#.NET Native AOT - Trimming and Annotations|.NET Native AOT - Trimming and Annotations]]
    - [[#The Peak-Performance Gap|The Peak-Performance Gap]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Closed-world AOT compilers assume they can see every class, method and field the program will ever run, so they can throw away the rest and compile the remainder to a plain native executable with no JIT. The price is that anything dynamic, above all reflection, must be declared at build time, and peak speed depends on build-time profiles instead of live ones.*

- **What it is.** GraalVM Native Image (Java) and .NET Native AOT (C#) compile a whole application plus its runtime libraries into one self-contained executable. Native AOT apps "don't use a just-in-time (JIT) compiler when the application runs" ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)); Native Image "relies on a closed-world assumption in which all code is known at build time" ([GraalVM docs](https://www.graalvm.org/dev/reference-manual/native-image/metadata/Compatibility/)).
- **The core analysis.** A whole-program reachability analysis starts from `main` and finds every method, type and field that could run. Native Image uses a type-based [[Pointer and Alias Analysis|points-to analysis]]; unreachable code is never compiled ([Wimmer et al., OOPSLA 2019](https://cstancu.github.io/3360610.pdf)).
- **Build-time execution.** Native Image runs safe static initializers during the build and stores the resulting objects in an *image heap* that is memory-mapped at startup. That is how a Hello World went from 103.9 ms on JDK 8 HotSpot to 1.9 ms in the 2019 paper.
- **The cost.** [[Reflection in Static Analysis|Reflection]], dynamic loading, serialization, proxies and JNI are invisible to the analysis. Native Image needs a `reachability-metadata.json`; .NET needs trimming annotations and source generators, and forbids `Reflection.Emit` and `Assembly.LoadFile` outright.
- **Peak performance.** With no JIT there is no [[Deoptimization and Speculation|speculation]] on live profiles. Profile-guided builds (Native Image `--pgo`) and learned static profiles close much of the gap; in one 2021 Oracle test a PGO build beat OpenJDK 11's JIT by about 16% on throughput over 15-second runs.
- **Where it sits.** It is the opposite pole from an [[AOT Caches and Training Runs|AOT cache]], which keeps the JIT and the open world. In 2025 Oracle moved Java's mainstream AOT work to Project Leyden; Native Image carries on in standalone GraalVM releases, which since 2026 have been adding run-time class loading, softening the closed world itself (see [[Mixed-Mode AOT Binaries]]).

## ***The Problem***
---
*A managed runtime normally pays for its flexibility on every start: it loads and verifies classes, interprets, profiles and compiles before the program runs at full speed, and it carries a JIT and full metadata in memory the whole time. For short-lived processes and densely packed services, most of that work is waste.*

The 2019 Native Image paper measured the cost directly against JDK 8 HotSpot ([Wimmer et al.](https://cstancu.github.io/3360610.pdf)):

| Workload | HotSpot | Native Image | Memory (HotSpot → Native Image) |
|---|---|---|---|
| Hello World | 103.9 ms | 1.9 ms | 37.50 MB → 3.37 MB |
| Parse a config file with Jackson | 438.8 ms | 1.9 ms (classes loaded at build time) | 65.07 MB → 3.31 MB |
| Quarkus microservice | 983.4 ms | 10.5 ms | |
| Micronaut microservice | 1,966.8 ms | 30.0 ms | |

The gap comes from three kinds of work that are the same on every start: loading and initializing classes, warming up through [[Tiering Policies and Warm-up|tiers]], and holding the machinery for code that never runs. Microsoft gives the same motivation for Native AOT: faster startup, smaller memory, no runtime install, and the ability to run "in restricted environments where a JIT isn't allowed", such as iOS ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)).

Compiling ahead of time is not enough by itself. A JVM or CLR that compiles everything up front still has to support any class that might be loaded later, so it cannot drop unused code, cannot fold constants out of static state, and cannot assume a class has only the subclasses it has seen. The closed-world compilers make one bold assumption to unlock all three: **nothing new will ever arrive**.

## ***Foundations***
---
*Four ideas carry the topic: what "closed world" actually promises, how a compiler computes the set of reachable code as a fixed point, what that set lets the optimizer do, and which language features break the promise.*

### The Closed-World Assumption

*The assumption is that every class the program can use is present at build time and no code is added at run time. Everything else in this note is either a consequence of that promise or a patch for the places where real programs break it.*

The 2019 paper states it as "all Java classes must be known and available at build time" ([Wimmer et al.](https://cstancu.github.io/3360610.pdf)). Two consequences follow:

- **Dead code can be removed safely.** If analysis shows a method is never reached from `main`, it is not compiled and not shipped. This is [[Linking and LTO|link-time dead-code stripping]] taken to the level of classes, fields and virtual methods.
- **The class hierarchy is final.** If only one class implements an interface, every call through that interface has one possible target, forever. In an open-world JVM the same fact holds only "until the next class load", so a JIT must guard it and be ready to [[Deoptimization and Speculation|deoptimize]].

The assumption is about *code*, not *data*. A closed-world program can still read any input; it just cannot turn that input into a class it has not seen.

### Reachability as a Fixed Point

*Finding the reachable program is a monotone fixed-point computation, the same shape as a [[Dataflow Analysis|dataflow analysis]]. The precision of the [[Call Graph Construction|call graph]] depends on how well the analysis knows what types reach each virtual call.*

Three classic levels of precision, from cheapest to most precise:

| Analysis | How it resolves `x.foo()` | Cost |
|---|---|---|
| Class hierarchy analysis (CHA) | Every override of `foo` in subtypes of `x`'s declared type | Very cheap; ignores which classes are ever created |
| Rapid type analysis (RTA) | CHA, but only among classes instantiated anywhere in reachable code | Cheap; one global set of live types |
| Points-to analysis (PTA) | Only the types that can actually flow into the variable `x` | Expensive; per-variable sets |

Native Image's default is a points-to analysis that is "context-insensitive, flow-insensitive for fields, and flow-sensitive for local variables" through [[SSA Form|SSA]]. It models each object only by its type, not its allocation site, and builds one interprocedural *type-flow graph* ([Wimmer et al.](https://cstancu.github.io/3360610.pdf)). Written as a fixed point:

$$
\mathit{TS}(v) \subseteq \mathcal{P}(\mathit{Types}), \qquad
R = \mu X.\; \{\mathtt{main}\} \;\cup\; \{\, m' \mid m \in X,\ \text{call } r.f(\ldots) \text{ in } m,\ t \in \mathit{TS}(r),\ m' = \mathit{lookup}(t, f) \,\}
$$

*In words: each variable $v$ has a type state $\mathit{TS}(v)$, the set of types it may hold. The reachable methods $R$ are the smallest set containing `main` and closed under "if a reachable method calls `f` on a receiver that may be of type $t$, then $t$'s implementation of `f` is reachable".* Type states only grow, and there are finitely many types, so the iteration terminates; the paper notes "types are never removed".

A small example:

```java
interface Codec { byte[] encode(Object o); }
final class JsonCodec implements Codec { public byte[] encode(Object o) { /* ... */ } }
final class XmlCodec  implements Codec { public byte[] encode(Object o) { /* ... */ } }

static byte[] save(Object o) {
    Codec c = new JsonCodec();   // TS(c) = {JsonCodec}
    return c.encode(o);          // one possible target
}
```

- **CHA** keeps both `encode` methods, because both classes implement `Codec`.
- **RTA** drops `XmlCodec.encode` if `new XmlCodec()` appears nowhere reachable.
- **PTA** reaches the same answer here, and in larger programs also distinguishes two `Codec` variables that receive different classes. Either way the call is devirtualized and `XmlCodec` is never compiled.

### What the Closed World Buys the Optimizer

*Because the analysis result is final, the compiler can treat facts that a JIT must guard as plain truths. That is where closed-world AOT gets some of its speed back after giving up live profiles.*

- **Devirtualization and inlining without guards.** Single-target calls become direct calls, which then feed inlining. The PLDI 2024 saturation paper counts how many type checks and polymorphic calls remain after analysis as its measure of precision ([Wimmer et al., PLDI 2024](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf)).
- **Constant folding of fields.** The analysis records which fields are read and written; "fields that are only read are constant-folded" ([Wimmer et al., OOPSLA 2019](https://cstancu.github.io/3360610.pdf)).
- **Constant-folding reflection.** A call like `Class.forName("Foo")` with a constant argument is evaluated during the build and needs no metadata; the docs say Native Image "currently aggressively computes constants" ([GraalVM docs](https://www.graalvm.org/dev/reference-manual/native-image/metadata/)).
- **Smaller runtime data.** .NET's AOT compiler stores reflection metadata "on the side" and emits it only for types that need it; without it, `typeof`, `GetType()` and interface checks still work ([Strehovský, 2019](https://medium.com/@MStrehovsky/fight-the-global-warming-compile-your-c-apps-ahead-of-time-9997e953645b)).
- **Pre-built state.** Objects created by build-time code go into the image heap and are mapped copy-on-write at startup, so many processes share them ([Wimmer et al., OOPSLA 2019](https://cstancu.github.io/3360610.pdf)).

### What Breaks the Closed World

*Any feature that names code with run-time data breaks the assumption, because the analysis cannot see the edge. Each system lists the same suspects, and each handles them by asking the developer to state the missing edges.*

| Feature | Why the analysis misses it | Native Image | .NET Native AOT |
|---|---|---|---|
| Reflection on a non-constant name | Target chosen by a string at run time | Needs reachability metadata | Needs `DynamicallyAccessedMembers` or similar |
| Dynamic class or assembly loading | New code not present at build time | Not allowed by default; experimental run-time loading since 25.1 | `Assembly.LoadFile` not supported |
| Run-time code generation | Bytecode or IL made at run time | Same as above | `Reflection.Emit` not supported; `System.Linq.Expressions` falls back to an interpreter |
| Serialization | Creates objects by reflection | Metadata (`"serializable": true`) | Use source-generated serializers |
| Proxies, JNI, resources | Reflective or native lookups | Metadata sections | Partly; no built-in COM on Windows |

Sources: [GraalVM metadata docs](https://www.graalvm.org/dev/reference-manual/native-image/metadata/), [Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot), [GraalVM 25.1 release notes](https://www.graalvm.org/release-notes/25.1/).

Native AOT also expands generics fully: "generic instantiations over struct type arguments are all pre-generated", which can grow the binary a lot, and generic virtual methods get an instantiation for every overriding type ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)). That is [[Monomorphization]] forced by the absence of a JIT that could make the instances on demand.

## ***How We Got Here***
---
*Closed-world AOT for managed languages came from two directions at once: Oracle Labs built Native Image on the Graal compiler, and Microsoft grew .NET Native for Windows Store apps into CoreRT and then Native AOT. Both spent the following years reducing the burden the closed world puts on developers.*

```mermaid
timeline
    title Closed-world AOT for managed runtimes
    2019 : GraalVM 19.0, first production release with Native Image (May)
         : OOPSLA paper on points-to analysis plus heap snapshotting
    2021 : Native Image PGO plus G1 beats OpenJDK 11's JIT in an Oracle test
    2022 : .NET 7 ships Native AOT publishing
    2023 : .NET 8 adds ASP.NET Core Native AOT support
    2024 : JDK 22 builds make strict image heap the default
         : JDK 23 builds merge metadata into reachability-metadata.json
         : PLDI paper on saturation for type-based points-to analysis
    2025 : CGO SkipFlow paper; GraalNN learned static profiles (JDK 24)
         : Oracle detaches GraalVM from the Java SE release train (September)
    2026 : GraalVM 25.1 adds early run-time class loading and a 6.5 MB Hello World
         : GraalVM 25.2 makes compressed references the default
         : .NET 11 adds shared dispatch cells for interface calls in Native AOT
```

- **The .NET line.** .NET Native compiled Universal Windows apps ahead of time and improved startup by about 60% over NGEN; its successor CoreRT reused RyuJIT and the CLR's GC with a minimal runtime, and was folded into .NET 7 as Native AOT ([Strehovský, 2019](https://medium.com/@MStrehovsky/fight-the-global-warming-compile-your-c-apps-ahead-of-time-9997e953645b), [Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)).
- **The GraalVM line.** Native Image executables run on Substrate VM, "a minimal bespoke virtual machine" compiled into each executable ([Wikipedia](https://en.wikipedia.org/wiki/GraalVM)). The 2019 paper set out the design that still holds: iterate points-to analysis, initializers and heap snapshotting to a fixed point ([Wimmer et al.](https://cstancu.github.io/3360610.pdf)).
- **Making class initialization safe.** Running initializers at build time is the biggest startup win and the biggest source of surprises. GraalVM for JDK 21 added `--strict-image-heap`, JDK 22 builds made it the default, and JDK 23 builds removed the old strategy ([CHANGELOG](https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md)).
- **Making the analysis scale.** Real Spring applications pushed analysis to minutes. Saturation (PLDI 2024) and SkipFlow (CGO 2025) cut time and size without much precision loss (see [[#Native Image - Points-to Analysis at Scale|below]]).
- **The 2025 split.** Oracle announced that "GraalVM for JDK 24 was the final GraalVM release licensed and supported as part of Oracle Java SE Products", that Native Image was being discontinued for Java SE product customers, and that the startup and footprint goals "are being pursued further in OpenJDK's Project Leyden" ([Oracle, Sep 15 2025](https://blogs.oracle.com/java/post/detaching-graalvm-from-the-java-ecosystem-train)). GraalVM continued as a standalone line with its own releases (25.0.2 in January 2026, then 25.1, 25.2 and 25.3 by August) ([ADTmag](https://adtmag.com/articles/2026/03/03/catching-up-with-graalvm.aspx), [release notes](https://www.graalvm.org/release-notes/25.3/)).

## ***How It Works***
---
*The two production systems solve the same problem in different styles. Native Image runs a precise analysis and lets build-time code execute; .NET Native AOT compiles a trimmed program and leans on annotations and analyzers to keep reflection honest. Both then pay a peak-performance tax for having no JIT.*

### Native Image - The Build Loop

*The builder does not analyze, then initialize, then compile. It alternates analysis, class initialization and heap snapshotting until nothing new turns up, because each step can make new code reachable for the others.*

```mermaid
flowchart LR
    subgraph Fixed point
        A[Points-to analysis<br/>from main and entry points] --> I[Run safe static<br/>initializers]
        I --> S[Snapshot heap from<br/>reachable static fields]
        S -->|new types found in<br/>snapshotted objects| A
    end
    S -->|no new code reachable| C[AOT-compile reachable<br/>methods with Graal]
    C --> E[Executable:<br/>code plus image heap]
    M[reachability-metadata.json] -.-> A
    P[PGO profile .iprof] -.-> C
```

From the paper ([Wimmer et al.](https://cstancu.github.io/3360610.pdf)):

- Snapshotting follows the object graph from reachable static fields and embedded constants, and only follows instance fields the analysis marked as read.
- If the snapshot holds objects of types the analysis has not seen in that field, the next analysis round propagates them. The loop ends when a round finds no new reachable code.
- A `duringAnalysis` hook lets framework code run at each local fixed point and build data structures for only the reachable parts.
- The heap snapshot covers only Java objects. Native resources such as `malloc` memory, build-time threads and open file descriptors cannot be carried over.

### Native Image - Points-to Analysis at Scale

*A context-insensitive points-to analysis over an entire Spring application plus the JDK touches hundreds of thousands of methods. Three research results in 2023 to 2025 traded a little precision for a lot of speed, or added precision at no cost.*

| Technique | Idea | Reported result |
|---|---|---|
| RTA option (MPLR 2023) | Swap PTA for a parallel, incremental rapid type analysis | PetClinic analysis time down 64% (PTA took 159 s), builds 15% faster on average, binaries 15% larger ([Kozák et al.](https://ar5iv.labs.arxiv.org/html/2308.16566)) |
| Saturation (PLDI 2024) | When a type state exceeds a threshold (1024), stop tracking it and fall back to the declared type, as RTA would | Largest benchmark: over 9 minutes down to 100 s; PetClinic 160 s → 67 s with remaining type checks only 100 k → 102 k ([Wimmer et al.](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf)) |
| SkipFlow (CGO 2025) | Track primitive constants and branch predicates so untaken branches stay unreachable | Reachable methods down about 9%, binaries 7.4% smaller, analysis time 1.6% lower on average ([Kozák et al.](https://arxiv.org/pdf/2501.19150)) |

SkipFlow fixes a classic blind spot. A points-to analysis tracks objects, not booleans, so in

```java
if (Config.useXml()) {        // always returns false in this build
    codec = new XmlCodec();   // a plain PTA still marks XmlCodec reachable
}
```

the baseline analysis keeps `XmlCodec`. SkipFlow adds *predicate edges*: a flow inside a branch only becomes live once the branch condition's value state is non-empty, and a small lattice of constants lets `false` returned from `useXml()` prune the branch in the caller ([Kozák et al.](https://arxiv.org/pdf/2501.19150)). Oracle shipped it as an experimental option in GraalVM for JDK 24 (`-H:+TrackPrimitiveValues -H:+UsePredicates`), reported executables about 6.3% smaller, and said it planned to enable it by default in the next release ([Oracle, March 2025](https://blogs.oracle.com/graal/oracle-graalvm-for-jdk-24)). This is a light form of the path sensitivity covered in [[Abstract Interpretation]].

### Native Image - Reachability Metadata

*Metadata tells the builder about edges it cannot see. Since GraalVM for JDK 23 it lives in one JSON file per library, and each entry can be made conditional on a type actually being reached, so metadata for unused code does not bloat the image.*

The file sits at `META-INF/native-image/<groupId>/<artifactId>/reachability-metadata.json` on the class path, with sections for `reflection` (also proxies, lambdas and serialization), `jni` and `resources` ([GraalVM docs](https://www.graalvm.org/dev/reference-manual/native-image/metadata/)). For the `Codec` example, a plugin loader that does `Class.forName(name)` on a configuration string needs:

```json
{
  "reflection": [
    {
      "condition": { "typeReached": "com.example.PluginLoader" },
      "type": "com.example.XmlCodec",
      "allPublicConstructors": true
    }
  ]
}
```

- **The condition.** An entry with `typeReached` is "considered available at run time, only when the specified fully-qualified type is reached"; until then the access behaves as if the entry did not exist.
- **When metadata is missing.** Reflective calls throw `MissingReflectionRegistrationError`, an `Error` that "should not be handled". `--exact-reachability-metadata` turns on the stricter mode that surfaces problems early, and the docs say it will become the default. `-XX:MissingRegistrationReportingMode=Warn` or `Exit` helps find gaps in test runs.
- **Where metadata comes from.** By hand, from the tracing agent (`-agentlib:native-image-agent`), which records what a JVM run actually reflects on, or from the shared GitHub repository of metadata for popular libraries ([GraalVM docs](https://www.graalvm.org/dev/reference-manual/native-image/metadata/Compatibility/)).

The agent has the same weakness as any training run (see [[AOT Caches and Training Runs#The Training-Run Bargain|the training-run bargain]]): it only records paths the run took, so a code path that was never exercised fails in production.

### Native Image - Build-Time Class Initialization

*Running static initializers during the build moves their work out of every startup, and lets their results be constant-folded. The danger is baking in a value that should differ per run, so the builder only does it automatically when it can prove the initializer is safe.*

The current policy ([GraalVM docs](https://www.graalvm.org/dev/reference-manual/native-image/optimizations-and-performance/ClassInitialization/)):

- Most JDK classes are initialized at build time; a Hello World alone needs more than 300 initialized classes.
- Application classes are initialized at build time only if Native Image proves them safe. A method is unsafe if it transitively calls native code, makes a virtual call that cannot be reduced to one target, or is substituted by Native Image.
- "No instances of classes that are initialized at runtime must be present in the executable."
- Without this work, checks on every class access "can reduce performance by more than twofold".

```java
class Tables {
    static final int[] CRC = computeCrcTable();   // pure Java: provably safe, stored in the image heap
}
class Clock {
    static final long START = System.nanoTime();  // calls native code: initialized at run time
}
```

Had `Clock` been forced to build time with `--initialize-at-build-time`, every run would report the build machine's timestamp. The same trap applies to random seeds, host names and anything secret read during the build. The strict image heap default (JDK 22 builds) and a GraalVM 25 option, `run-time-initialize-jdk`, that moves more JDK initialization to run time both push toward safety ([CHANGELOG](https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md)). This is a practical form of [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]]: run what is known at build time, keep the rest.

### Native Image - PGO and Static Profiles

*Without a JIT, profiles must come from somewhere else. Native Image offers a training run, as a static compiler does, and, without one, profiles predicted by a machine-learned model.*

The three-step workflow, available in Oracle GraalVM only ([Oracle docs](https://docs.oracle.com/en/graalvm/jdk/21/docs/reference-manual/native-image/guides/optimize-native-executable-with-pgo)):

```bash
native-image --pgo-instrument -jar app.jar -o app-instrumented
./app-instrumented            # run a representative load; writes default.iprof
native-image --pgo=default.iprof -jar app.jar -o app
```

This is ordinary [[Profile-Guided Optimization]] with the usual representativeness risk. In Oracle's own example the profiled build cut a Streams benchmark from about 2,200 ms to about 270 ms.

Without a profile, Oracle GraalVM predicts one ([optimization docs](https://www.graalvm.org/jdk25/reference-manual/native-image/optimizations-and-performance/), [Oracle, March 2025](https://blogs.oracle.com/graal/oracle-graalvm-for-jdk-24)):

| Level | Profile source | Reported gain |
|---|---|---|
| `-O2` (default) | GraalSP, an XGBoost model | About 6% on Renaissance and DaCapo |
| `-O3` | GraalNN, a graph neural network | About 7.9% on microservice benchmarks, at longer build time |
| `--pgo` | Real profile from a training run | Disables GraalNN; largest gains |

This is [[ML-Guided Optimization]] used where a JIT would have simply watched the program. The same page lists the other peak-performance levers: `-march` (default x86-64-v3 on x64), the GC choice, and compressed references.

### .NET Native AOT - Trimming and Annotations

*.NET takes a less clever and more contractual route. The AOT compiler (ILC) trims the program to what it can prove reachable and compiles it with RyuJIT's code generator; the library annotations and analyzers make every reflection use either provably safe or a build warning.*

Turning it on ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)):

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
</PropertyGroup>
```

```bash
dotnet publish -r linux-x64 -c Release
```

The contract is that "an app with no AOT publish warnings should behave the same after AOT" ([Erhardt, .NET Blog, 2023](https://devblogs.microsoft.com/dotnet/creating-aot-compatible-libraries/)). Three attributes carry it:

- **`[DynamicallyAccessedMembers]`** on a `Type` parameter says what reflection will do with it, so the compiler keeps those members for every type that flows in. This is reachability metadata written in the type system instead of JSON.
- **`[RequiresUnreferencedCode]`** marks a method as trim-unsafe; warnings move to its callers.
- **`[RequiresDynamicCode]`** marks a method that needs run-time code generation, such as `Reflection.Emit`.

```csharp
static object Create(
    [DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicParameterlessConstructor)] Type t)
    => Activator.CreateInstance(t)!;

Create(typeof(JsonCodec));   // statically known: the constructor is kept, no warning
```

Annotations propagate upward until a call passes a statically known type such as `typeof(Customer)`. Library authors set `<IsAotCompatible>true</IsAotCompatible>`, which turns on the trim, single-file and AOT analyzers, and since .NET 10 records that fact in the assembly so apps can check it ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)).

Where Native Image runs framework code at build time, .NET moves it to compile time with source generators: ASP.NET Core's Native AOT template uses `WebApplication.CreateSlimBuilder` and `System.Text.Json` source generation, because "reflection isn't supported in Native AOT" for serialization. MVC, Blazor Server and Session are still listed as unsupported, and minimal APIs and SignalR as partial ([ASP.NET Core docs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/native-aot)).

A real port shows the work involved. When the Aspire dashboard moved to Native AOT on .NET 11 (October 2026), median startup fell from 1,429 ms to 491 ms and the footprint from about 183 MB to 110 MB. The team had to add `DynamicDependency` annotations, replace runtime serialization with source generation, rewrite reflection-based generic code, add a Dapper.AOT feature, and add experimental Blazor Native AOT support to .NET 11 RC1 ([Aspire blog](https://devblogs.microsoft.com/aspire/aspire-dashboard-native-aot/)).

### The Peak-Performance Gap

*A closed-world binary starts at its final speed, but that speed is fixed at build time. A JIT starts slow and can end faster, because it optimizes against what the program is doing right now and can undo bad guesses.*

What each side has that the other lacks:

| | Closed-world AOT | Tiered JIT |
|---|---|---|
| Whole-program facts | Final class hierarchy, unguarded devirtualization, folded static state | Only "so far", guarded by dependencies and deopt |
| Profiles | Training run, learned model, or none | Live, from this process |
| Speculation | No way to recover, so the compiler cannot bet on rare paths being cold | Bets freely and [[Deoptimization and Speculation|deoptimizes]] when wrong |
| CPU target | Fixed at build (`-march`, .NET hardware baseline) | The exact CPU it runs on |
| Warm-up | None | Seconds to minutes |

How the numbers have come out:

- **Native Image with PGO can match or beat a JIT.** In Oracle's 2021 test with a 512 MB heap: default Native Image 49,771 requests/s, with G1 51,691, with G1 and PGO 73,392, versus 62,991 for OpenJDK 11 with its JIT, about 16% in AOT's favour over 15-second runs, which the author notes is not fully fair because the JIT run includes warm-up. The author adds that "PGO can bring the throughput of the resulting executable much closer to warmed up JIT numbers" ([Java Magazine](https://blogs.oracle.com/javamagazine/post/pedal-to-the-metal-high-performance-java-with-graalvm-native-image)). That is one vendor benchmark on one service.
- **Without PGO, expect a gap.** Oracle says the best peak throughput needs a profile ([Oracle, March 2025](https://blogs.oracle.com/graal/oracle-graalvm-for-jdk-24)), and the Community Edition has neither PGO nor the learned profilers.
- **The JVM team's view.** Leyden's AOT code JEP rejects dropping the JIT because "totally excluding the JIT often leads to lower peak performance" ([JEP draft 8335368](https://openjdk.org/jeps/8335368)).
- **.NET.** Native AOT code never gets Dynamic PGO or tier-1 recompilation, which only exist in the JIT (see [[Tiering Policies and Warm-up]]). .NET 11 adds patchable dispatch cells for interface and generic virtual calls in Native AOT, "improves throughput on workloads with many interface method calls", a step toward the [[Inline Caches and Code Patching|inline caching]] a JIT gets for free ([.NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime)).

## ***Where It Is Now***
---
*As of December 2026, closed-world AOT is mature for services and CLIs but its two main implementations are moving in different directions: GraalVM is quietly reopening the closed world, while .NET is making more of its stack fit inside it.*

**GraalVM Native Image (standalone since September 2025)**
- **Release train.** GraalVM 25 shipped on 16 September 2025 alongside JDK 25; innovation releases followed: 25.1 (June 30, 2026), 25.2 (July 28), 25.3 (August 25, based on JDK 25.0.4.1) and, by Wikipedia's account, 25.4 in September ([Wikipedia](https://en.wikipedia.org/wiki/GraalVM), [25.2 announcement](https://oss.oracle.com/pipermail/graalvm-users/2026-July/000333.html), [25.3 notes](https://www.graalvm.org/release-notes/25.3/)). GraalVM 25 dropped macOS x64 ([ADTmag](https://adtmag.com/articles/2026/03/03/catching-up-with-graalvm.aspx)).
- **The closed world is opening.** 25.1 added "an early version of dynamic class loading for libraries and tools that generate JVM bytecode at run time" (`-H:+RuntimeClassLoading`) and experimental JIT compilation of bytecode loaded at run time. 25.3 sped up the built-in bytecode interpreter with tail-call threading, and the changelog's 25.5 entry has JDK tools such as `jstack` running on this interpreter, called Crema ([25.1 notes](https://www.graalvm.org/release-notes/25.1/), [CHANGELOG](https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md)). Research goes the same way: *Fast and Compact* (MPLR 2025) keeps cold methods as bytecode run by a small interpreter, JIT-compiling them if they turn hot, and cut DaCapo executables by up to 36.9% ([Pichler et al.](https://conf.researchr.org/details/icfp-splash-2025/mplr-2025-papers/10/Fast-and-Compact-Reducing-Size-of-AOT-Compiled-Java-Code-Without-Sacrificing-Perform)). See [[Mixed-Mode AOT Binaries]] for how these interpreters sit inside AOT executables and [[Quickening and Interpreter Specialization]] for the interpreter techniques.
- **Smaller and leaner.** A Linux Hello World is down to about 6.5 MB (25.1), compressed 32-bit references are the default (25.2, capping the heap at 32 GB), and 25.2 brings G1 to Native Image on all platforms ([25.1 notes](https://www.graalvm.org/release-notes/25.1/), [25.2 notes](https://www.graalvm.org/release-notes/25.2/)).
- **Other 2026 additions.** Experimental layered images (shared base layers) on Windows, macOS and AArch64; an experimental WebAssembly back end (Web Image); `-H:CFI` control-flow integrity using software checks on AMD64 and pointer authentication on AArch64 (25.3), see [[Control-Flow Integrity and Shadow Stacks]] ([CHANGELOG](https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md), [25.3 notes](https://www.graalvm.org/release-notes/25.3/)).
- **Java's mainstream route.** For Oracle Java SE, AOT now means Leyden's [[AOT Caches and Training Runs|AOT cache]], with compiled code targeted to JDK 28 (JEP 544). It keeps the JIT and the open world.

**.NET Native AOT**
- Supported on Windows, Linux and macOS (x64 and Arm64); iOS, tvOS, Mac Catalyst and Android are listed as experimental ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)).
- .NET 11 brings Runtime Async to Native AOT and ReadyToRun, patchable interface dispatch cells, and a higher hardware baseline (x86-64-v2), which matters because AOT code must target the "lowest common denominator" ([.NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime)).
- Microsoft is porting its own products: the Aspire dashboard shipped as Native AOT in October 2026, with experimental Blazor support added to make it possible ([Aspire blog](https://devblogs.microsoft.com/aspire/aspire-dashboard-native-aot/)).

## ***Trade-offs & Open Problems***
---
*Closed-world AOT trades flexibility and peak headroom for startup, memory and deployment simplicity. Its open problems are mostly about the cost of keeping the closed world true: metadata that drifts, builds that are slow, and failures that only appear in production.*

| Choose | When | Avoid when |
|---|---|---|
| Closed-world AOT | Many short-lived or scaled-to-zero instances, CLIs, serverless, platforms with no JIT, tight memory | Heavy reflection or plugins, long-running throughput-bound services without a profile |
| [[AOT Caches and Training Runs|AOT cache]] | You want faster startup but keep full Java or .NET semantics | Startup must be milliseconds, or no JIT is allowed |
| Plain [[JIT Compilation|JIT]] | Long-running services where warm-up is amortized | Cold starts dominate cost |

Open problems:

- **Metadata is a second source of truth.** It is written by hand, recorded by an agent, or pulled from a shared repository, and nothing checks it against code paths a test never ran. A missing entry is a run-time `Error` in Native Image; .NET catches more at build time through annotations but some library warnings "aren't actionable by end developers" ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/native-aot)).
- **Build cost.** Whole-program analysis of a large app plus the JDK took minutes before saturation, and the RTA option still trades 15% binary size for faster builds ([Kozák et al.](https://ar5iv.labs.arxiv.org/html/2308.16566)). That fights with [[Incremental Computation|incremental]] development and with CI time; layered images are the current answer.
- **Build-time state leaks.** Anything computed by an initializer during the build ends up in every copy of the binary. That is the feature, and also how timestamps, seeds or credentials get baked in. It also complicates [[Reproducible Builds]].
- **Precision versus speed.** Context-insensitive, type-based analysis is a deliberate choice for scale. More precise analyses would shrink binaries further but cost more; [[Datalog-Based Program Analysis|Datalog]] frameworks show the precise end of that trade.
- **Code size from expansion.** Full generic instantiation in .NET and aggressive inlining in Native Image grow binaries; interpreting cold code (*Fast and Compact*) and `-Os` are partial answers.
- **The peak gap without a profile.** A JIT adapts to each process; a closed-world binary adapts only at the next build. PGO helps, but only as far as the training run matches production.
- **Is the closed world shrinking?** Run-time class loading and an embedded JIT in Native Image, and dispatch caches in .NET Native AOT, bring back pieces of the open world. The open question is how much of the dynamic runtime can return before the startup and size wins erode.

## ***Resources***
---
*Start with the 2019 Native Image paper for the core design, then the GraalVM reachability-metadata docs and the .NET AOT-compatible libraries post for how each system handles reflection, then the 2024 and 2025 analysis papers for the current state of the points-to analysis.*

**Papers**
- [Initialize Once, Start Fast: Application Initialization at Build Time](https://cstancu.github.io/3360610.pdf) (Wimmer et al., OOPSLA 2019): the Native Image design and startup numbers.
- [Scaling Type-Based Points-to Analysis with Saturation](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf) (Wimmer et al., PLDI 2024).
- [SkipFlow: Improving the Precision of Points-to Analysis using Primitive Values and Predicate Edges](https://arxiv.org/pdf/2501.19150) (Kozák et al., CGO 2025).
- [Comparing Rapid Type Analysis with Points-To Analysis in GraalVM Native Image](https://ar5iv.labs.arxiv.org/html/2308.16566) (Kozák et al., MPLR 2023).
- [Fast and Compact: Reducing Size of AOT-Compiled Java Code Without Sacrificing Performance](https://conf.researchr.org/details/icfp-splash-2025/mplr-2025-papers/10/Fast-and-Compact-Reducing-Size-of-AOT-Compiled-Java-Code-Without-Sacrificing-Perform) (Pichler et al., MPLR 2025).

**GraalVM Native Image**
- [Reachability Metadata](https://www.graalvm.org/dev/reference-manual/native-image/metadata/), [Compatibility](https://www.graalvm.org/dev/reference-manual/native-image/metadata/Compatibility/), [Class Initialization](https://www.graalvm.org/dev/reference-manual/native-image/optimizations-and-performance/ClassInitialization/), [Optimizations and Performance](https://www.graalvm.org/jdk25/reference-manual/native-image/optimizations-and-performance/), [PGO guide](https://docs.oracle.com/en/graalvm/jdk/21/docs/reference-manual/native-image/guides/optimize-native-executable-with-pgo).
- [Native Image CHANGELOG](https://raw.githubusercontent.com/oracle/graal/master/substratevm/CHANGELOG.md) and release notes for [25.1](https://www.graalvm.org/release-notes/25.1/), [25.2](https://www.graalvm.org/release-notes/25.2/), [25.3](https://www.graalvm.org/release-notes/25.3/).
- [Announcing Oracle GraalVM for JDK 24](https://blogs.oracle.com/graal/oracle-graalvm-for-jdk-24) (GraalNN, SkipFlow), [Pedal to the metal](https://blogs.oracle.com/javamagazine/post/pedal-to-the-metal-high-performance-java-with-graalvm-native-image) (Java Magazine, 2021, PGO throughput).
- [Detaching GraalVM from the Java Ecosystem Train](https://blogs.oracle.com/java/post/detaching-graalvm-from-the-java-ecosystem-train) (Oracle, September 2025) and [Catching Up with GraalVM](https://adtmag.com/articles/2026/03/03/catching-up-with-graalvm.aspx) (ADTmag, March 2026).

**.NET Native AOT**
- [Native AOT deployment](https://learn.microsoft.com/dotnet/core/deploying/native-aot) and [ASP.NET Core support for Native AOT](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/native-aot) (Microsoft Learn).
- [How to make libraries compatible with native AOT](https://devblogs.microsoft.com/dotnet/creating-aot-compatible-libraries/) (Erhardt, 2023).
- [Fight the global warming: compile your C# apps ahead of time](https://medium.com/@MStrehovsky/fight-the-global-warming-compile-your-c-apps-ahead-of-time-9997e953645b) (Strehovský, 2019): CoreRT history and the reflection tax.
- [What's new in the .NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime) and [the Aspire dashboard's Native AOT port](https://devblogs.microsoft.com/aspire/aspire-dashboard-native-aot/) (October 2026).

## ***Related Notes***
---
*Closed-world AOT sits at the meeting point of whole-program analysis, runtime design and the JIT it replaces; these notes cover each side.*

- [[AOT Caches and Training Runs]] — The open-world alternative: keep the JIT, cache what warm-up learns.
- [[JIT Compilation]] — What closed-world AOT gives up, and the AOT-versus-JIT spectrum.
- [[Tiering Policies and Warm-up]] — The warm-up a native executable skips entirely.
- [[Deoptimization and Speculation]] — The safety net AOT code does not have.
- [[Pointer and Alias Analysis]] — The analysis family behind Native Image's reachability.
- [[Dataflow Analysis]] — Fixed-point iteration over lattices, the shape of the type-flow analysis.
- [[Abstract Interpretation]] — The theory behind SkipFlow's primitive-value lattice.
- [[Datalog-Based Program Analysis]] — Points-to analyses written as rules, at the precise end of the trade.
- [[Profile-Guided Optimization]] — Training-run profiles, Native Image's substitute for live ones.
- [[ML-Guided Optimization]] — Learned static profiles (GraalSP, GraalNN).
- [[Partial Evaluation and Self-Specializing Interpreters]] — Build-time initialization as running the known part early.
- [[Linking and LTO]] — Dead-code stripping and whole-program optimization in C and C++.
- [[Monomorphization]] — Why .NET Native AOT pre-generates every struct generic instance.
- [[Inline Caches and Code Patching]] — The dispatch caching .NET 11 brings back into AOT code.
- [[Virtual and Interface Dispatch]] — Devirtualization that the closed world makes unconditional.
- [[Quickening and Interpreter Specialization]] — Interpreters like the one Native Image now embeds for run-time-loaded code.
- [[Checkpoint-Restore for Runtimes]] — Snapshotting a warmed process instead of compiling ahead.
- [[Garbage Collection]] — Serial versus G1 in native executables, and compressed references.
- [[Reproducible Builds]] — Why build-time initialization can leak build-machine state.
- [[Control-Flow Integrity and Shadow Stacks]] — The CFI options GraalVM 25.3 added to native executables.
- [[Call Graph Construction]] — CHA, RTA, XTA, VTA and points-to call graphs in general, and how sound they are in practice.
- [[Reflection in Static Analysis]] — The analysis side of reflection metadata: string inference, recorded runs and why the compiler cannot guess.
- [[Mixed-Mode AOT Binaries]] — Putting an interpreter (and sometimes a JIT) back inside the executable, to shrink it or to run code loaded at run time.
- [[Subtype Checking]] — A closed world lets type tests become preorder range checks on class ids, as in Dart AOT.
- [[Runtime Type Metadata and Reflection]] — What type records runtimes keep, and why Native AOT makes reflection metadata optional.
