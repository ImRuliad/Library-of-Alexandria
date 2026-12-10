---
tags:
  - compilers
  - runtimes
  - jit
  - aot
  - aot-cache
  - warm-up
  - project-leyden
  - hotspot
  - dotnet
  - readytorun
  - android
  - art
  - baseline-profiles
  - pgo
status: complete
sources:
  - https://openjdk.org/jeps/483
  - https://openjdk.org/jeps/514
  - https://openjdk.org/jeps/515
  - https://openjdk.org/jeps/516
  - https://openjdk.org/jeps/8335368
  - https://inside.java/2026/10/25/jep544-target-jdk28/
  - https://openjdk.org/jeps/295
  - https://openjdk.org/jeps/410
  - https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf
  - https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/
  - https://quarkus.io/blog/quarkus-insights-266-whats-new-in-leyden/
  - https://softwaremill.com/project-leyden-and-jdk-26-bringing-aot-caching-to-zgc/
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilationPolicy.cpp
  - https://learn.microsoft.com/dotnet/core/deploying/ready-to-run
  - https://devblogs.microsoft.com/dotnet/conversation-about-ready-to-run/
  - https://devblogs.microsoft.com/dotnet/conversation-about-pgo/
  - https://github.com/dotnet/runtime/blob/main/docs/design/features/tiered-compilation.md
  - https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime
  - https://learn.microsoft.com/dotnet/maui/deployment/runtimes-compilation
  - https://developer.android.com/baseline-profiles
  - https://developer.android.com/topic/performance/baselineprofiles/manually-create-measure
  - https://android-developers.googleblog.com/2019/04/improving-app-performance-with-art.html
  - https://source.android.com/docs/core/runtime/configure
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Warm-up Computes|What Warm-up Computes]]
    - [[#The Training-Run Bargain|The Training-Run Bargain]]
    - [[#Keys, Checks and the Safe Fallback|Keys, Checks and the Safe Fallback]]
    - [[#Open World versus Closed World|Open World versus Closed World]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Leyden - Record, Create, Run|Leyden - Record, Create, Run]]
    - [[#Leyden - Handing Back to the JIT|Leyden - Handing Back to the JIT]]
    - [[#.NET - ReadyToRun as Tier 0|.NET - ReadyToRun as Tier 0]]
    - [[#Android - Baseline, Startup and Cloud Profiles|Android - Baseline, Startup and Cloud Profiles]]
    - [[#Training-Production Mismatch|Training-Production Mismatch]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A managed runtime spends its first seconds learning things it could have known in advance: which classes load, which methods are hot, what their profiles look like and what the compiled code should be. An AOT cache records that knowledge in a training run and hands it to later runs, while the [[JIT Compilation|JIT]] stays on to fix whatever the training run got wrong.*

- **The idea.** Run the program once under observation (the *training run*), save what the runtime learned, and start production runs from that record. Warm-up moves from every production start to one build step. See [[Tiering Policies and Warm-up]] for the warm-up being skipped.
- **Java: Project Leyden's AOT cache.** It caches loaded and linked classes (JDK 24, [JEP 483](https://openjdk.org/jeps/483)), gained a one-command workflow and method profiles (JDK 25, [JEP 514](https://openjdk.org/jeps/514), [JEP 515](https://openjdk.org/jeps/515)), works with any GC (JDK 26, [JEP 516](https://openjdk.org/jeps/516)), and will store compiled code with JEP 544, targeted to JDK 28 ([inside.java](https://inside.java/2026/10/25/jep544-target-jdk28/)). Spring PetClinic started 42% faster from classes alone.
- **.NET: ReadyToRun.** Assemblies ship with precompiled native code that runs as [[Tiering Policies and Warm-up|tier 0]]; hot methods are re-JITed at tier 1. Static profiles (`.mibc` files) choose which methods to precompile ([MAUI docs](https://learn.microsoft.com/dotnet/maui/deployment/runtimes-compilation)).
- **Android: Baseline, Startup and Cloud Profiles.** Apps ship a list of hot methods that ART compiles at install, which Google says makes included code about 30% faster from the first launch; Google Play adds profiles aggregated from real users ([Android Developers](https://developer.android.com/baseline-profiles)).
- **Cached knowledge is a starting point, not the end state.** All three keep profiling and recompiling. Cached code that turns out to be wrong for production is [[Deoptimization and Speculation|deoptimized]] or replaced; a cache that does not match the environment is ignored, never trusted.
- **The weak point is the training run itself.** It must look like production. When it does not, the gains shrink, compile queues fill with the wrong methods, or speculation fails and has to be undone.

## ***The Problem***
---
*Every process start repeats the same work: parse and verify classes, link them, run the interpreter long enough to build profiles, then compile. For short-lived processes, autoscaled servers and phone apps, that repeated work can be most of the process's useful life.*

Concrete costs from the sources:

| Workload | What warm-up costs | Source |
|---|---|---|
| Spring PetClinic 3.2.0, about 21,000 classes | 4.486 s to start on a stock JVM | [JEP 483](https://openjdk.org/jeps/483) |
| Bing on .NET 8 | A re-JIT queue of over 300,000 methods before the first query | [[Tiering Policies and Warm-up#The Problem|Tiering Policies and Warm-up]] |
| A fresh Android app install | Code is interpreted or JIT-compiled until the device is idle and charging and a background job compiles it | [source.android.com](https://source.android.com/docs/core/runtime/configure) |

The work is the same on every start of the same program version. A server fleet that scales to a hundred replicas performs it a hundred times; a phone app performs it on every device. The runtime cannot skip it on its own, because it does not know what the program will do until the program does it.

Static compilation removes warm-up, but at a price for languages built around dynamic loading and speculation: it has to give up run-time profiles, assume or forbid dynamic class loading, and pick one CPU target. The question this note covers is the middle path: **keep the JIT and the dynamic language, but stop relearning the same facts on every start.**

## ***Foundations***
---
*Four ideas carry the whole topic: what warm-up actually computes, the bargain a training run makes, how a cache proves it still applies, and why a cache in an open-world runtime must always be allowed to be wrong.*

### What Warm-up Computes

*Warm-up produces several kinds of state, each with a different cost to compute and a different chance of being invalid later. AOT caches add them one layer at a time, cheapest-to-validate first.*

| Artifact | Example | Valid in a later run when | Who caches it |
|---|---|---|---|
| Parsed, verified class metadata | HotSpot class data, DEX verification | Same class files and runtime version | CDS since JDK 5; ART `verify` filter |
| Loaded and linked classes | Resolved constant-pool entries | Same classpath and loading order | Leyden JEP 483 |
| Pre-built heap objects | Interned strings, static tables | Same object layout; GC-neutral format for any GC | Leyden cache (mapped form first, any GC since JEP 516) |
| Method profiles | Branch counts, receiver types | Production behaves like training | Leyden JEP 515; .NET `.mibc`; Android profiles |
| Compiled native code | Optimized method bodies | All the above, plus CPU features and GC match | Leyden JEP 544; ReadyToRun; ART `speed-profile` |

The lower the row, the more the artifact saves and the more assumptions it carries. Compiled code is the biggest prize and the most fragile.

### The Training-Run Bargain

*A training run is a bet that the past predicts the future across processes, the same bet a tiered JIT makes within one process. Every Leyden JEP states it the same way: the training run "is assumed to be a good source of observations" ([JEP draft 8335368](https://openjdk.org/jeps/8335368)).*

Within one process, a JIT assumes code that has run a lot will keep running (see [[Tiering Policies and Warm-up#The Break-Even Bet|the break-even bet]]). An AOT cache extends that assumption from "earlier in this run" to "in an earlier run". This is the same move as [[Profile-Guided Optimization]] in static compilers, with one big difference: a static compiler that trusts a bad profile produces slow code forever, while a runtime with a JIT can notice and recompile. The .NET team describes the worst case of bad static data as a program that behaves differently than during profiling, not one that "grinds to a halt" ([.NET blog, 2021](https://devblogs.microsoft.com/dotnet/conversation-about-pgo/)).

Leyden's guidance for where the bet is safest: "The best training run is observing the application in production"; in practice it is usually a small driver, similar to an integration test, run at build time ([JavaOne 2026 Leyden deck](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf)).

### Keys, Checks and the Safe Fallback

*A cache is only usable if the runtime can check, cheaply and at startup, that the world still matches the world it was built in. When the check fails, the runtime runs the program the slow way; it never runs it wrong.*

Each system keys its cache on what would invalidate it:

- **JDK version and classpath.** Leyden requires training and production runs to be "essentially similar", with the same JARs, but allows a different main class and (for heap objects since JDK 26) a different GC ([JEP 483](https://openjdk.org/jeps/483), [SoftwareMill](https://softwaremill.com/project-leyden-and-jdk-26-bringing-aot-caching-to-zgc/)).
- **CPU features.** Before using cached code, "the VM checks that the present processor can correctly execute the AOT code" ([JEP draft 8335368](https://openjdk.org/jeps/8335368)). ReadyToRun picks a baseline ISA per platform and JIT-compiles methods that need more ([.NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime)).
- **Dependency versions.** ReadyToRun code is *version resilient*: "updating a dependency in compatible way won't invalidate the AOT compiled code", paid for with indirections and limited cross-assembly inlining ([.NET blog, 2021](https://devblogs.microsoft.com/dotnet/conversation-about-ready-to-run/)).

The fallback is always correct-but-slower: Leyden in its default `auto` mode warns and continues without the cache ([JEP 483](https://openjdk.org/jeps/483)); .NET JIT-compiles any method whose R2R code cannot be used; ART interprets and JIT-compiles anything not in the profile. This is what makes caches safe to deploy, and also what makes a broken cache easy to miss: nothing fails, the app just starts slowly.

### Open World versus Closed World

*An AOT cache is not the same thing as static compilation. A [[Closed-World AOT Compilation|closed-world compiler]] assumes it sees every class that will ever run; an AOT cache assumes nothing and lets the runtime load, profile and compile anything new.*

| | Closed-world AOT (GraalVM Native Image, .NET Native AOT) | AOT cache (Leyden, ReadyToRun, ART profiles) |
|---|---|---|
| Dynamic class loading | Restricted or configured ahead of time | Fully supported |
| JIT at run time | None | Still present and active |
| Peak performance | Limited by build-time knowledge | JIT can reach it after warm-up |
| What happens to new code | Must be known at build time | Interpreted and JIT-compiled as usual |

Leyden's AOT code JEP rules out the closed-world route for HotSpot: "totally excluding the JIT often leads to lower peak performance", and excluding the interpreter bloats the cache ([JEP draft 8335368](https://openjdk.org/jeps/8335368)). [[Checkpoint-Restore for Runtimes|Checkpoint/restore]] (CRaC) is a third option: snapshot a whole warmed-up process. It restored faster than Leyden in VirtusLab's tests, but the image is tied to the machine shape it was taken on ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)).

## ***How We Got Here***
---
*The pattern repeats across ecosystems: a separate ahead-of-time tool comes first, struggles with versioning and portability, and is replaced by caches built into the runtime and fed by its own profiles.*

```mermaid
timeline
    title Caching warm-up across runs
    2004 : JDK 5 update adds class-data sharing (CDS)
    2016 : Android 7 adds profile-guided compilation in ART
    2017 : JDK 9 ships jaotc, an experimental Graal-based AOT compiler (JEP 295)
    2018 : Android 9 adds Cloud Profiles from Google Play
    2019 : .NET Core 3.0 makes tiered compilation default, ReadyToRun code becomes tier 0
    2021 : JDK 17 removes jaotc for lack of use (JEP 410)
    2025 : JDK 24 AOT cache of classes (JEP 483); JDK 25 one-step workflow and method profiles (JEPs 514, 515)
    2026 : JDK 26 AOT cache with any GC (JEP 516); JEP 544 AOT code targeted to JDK 28; .NET 11 makes composite partial R2R the Android default
```

- **Sharing before speed.** CDS arrived in a JDK 5 update in 2004 to cut memory use across JVM processes; builds since JDK 12 carry a default CDS archive of over a thousand JDK classes. Address-space randomization eroded the memory benefit, but the startup benefit stayed ([JEP 483](https://openjdk.org/jeps/483)). Leyden's cache is CDS extended.
- **The separate-tool attempt.** JDK 9's `jaotc` compiled classes with Graal into ELF shared libraries. It had a tiered mode whose code collected profiles so C1 and C2 could recompile hot methods, and it checked class fingerprints, the JDK version and the GC at load time. It was Linux x64 only, needed the same JDK and GC at build and run time, and did not support custom class loaders ([JEP 295](https://openjdk.org/jeps/295)). It was removed in JDK 17 because "We have seen little use of these experimental features" and maintenance was "significant" ([JEP 410](https://openjdk.org/jeps/410)).
- **NGen to ReadyToRun.** .NET Framework's NGen images were invalidated by dependency updates; ReadyToRun was designed to be version resilient, and its format is much cleaner than NGen's ([.NET blog](https://devblogs.microsoft.com/dotnet/conversation-about-ready-to-run/)). When tiered compilation arrived, R2R code became the first tier rather than the final code ([design doc](https://github.com/dotnet/runtime/blob/main/docs/design/features/tiered-compilation.md)).
- **Android moves the profile off the device.** Android 7 compiled apps from on-device profiles, but only during idle maintenance, so users "could wait a few days" for gains. Android 9 added Cloud Profiles: Play aggregates a "core code profile" from early users and ships it with the APK, giving about 15% faster cold starts on average ([Android Developers Blog, 2019](https://android-developers.googleblog.com/2019/04/improving-app-performance-with-art.html)). Baseline Profiles then let developers ship a profile on day one, before any user data exists ([Android Developers](https://developer.android.com/baseline-profiles)).
- **Leyden's lesson from jaotc.** No new tool and no new constraints: the JVM records its own run, creates the cache with its own machinery, and every artifact interoperates with the interpreter and the JIT ([JEP draft 8335368](https://openjdk.org/jeps/8335368), goals).

## ***How It Works***
---
*Three production systems, three answers to the same four questions: how the training run is captured, what is stored, how the runtime checks it, and how the JIT takes over from it.*

### Leyden - Record, Create, Run

*The JVM itself is the recording tool. You run the application under observation, the JVM writes a configuration, a second invocation turns it into a cache file, and production runs map that file at startup.*

The three-step workflow from JDK 24 ([JEP 483](https://openjdk.org/jeps/483)):

```bash
# 1. Training run: record what the application loads and does
java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -cp app.jar com.example.App

# 2. Assembly: build the cache (does not run the application)
java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot -cp app.jar

# 3. Production runs: start from the cache
java -XX:AOTCache=app.aot -cp app.jar com.example.App
```

JDK 25 collapsed steps 1 and 2 into one command, `java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App`, which writes the configuration to a temporary file and deletes it afterwards. The environment variable `JDK_AOT_VM_OPTIONS` passes options only to the cache-creation step. The catch: that step gets its own heap of the same size, so a training run with `-Xmx4g` needs about 8 GB, and the JEP recommends the two-step form for constrained machines or when training and assembly should run on different hosts ([JEP 514](https://openjdk.org/jeps/514)).

What each JEP adds to the same file:

| JEP | Release | Adds | Reported effect |
|---|---|---|---|
| 483 | JDK 24 | Classes loaded and linked | PetClinic 4.486 s → 2.604 s (42%) with a 130 MB cache; HelloStream 0.031 s → 0.018 s ([JEP 483](https://openjdk.org/jeps/483)) |
| 514 | JDK 25 | One-command creation | Ergonomics only ([JEP 514](https://openjdk.org/jeps/514)) |
| 515 | JDK 25 | Method profiles | Stream example 90 ms → 73 ms (19%) for about 250 KB more cache ([JEP 515](https://openjdk.org/jeps/515)) |
| 516 | JDK 26 | Heap objects in a streamable, GC-neutral format | PetClinic about 26% faster streamed vs 28% mapped, on a 4-vCPU VM ([SoftwareMill](https://softwaremill.com/project-leyden-and-jdk-26-bringing-aot-caching-to-zgc/)) |
| 544 | Targeted to JDK 28 | Compiled native code | Up to 51% faster startup on 1 vCPU in a third-party test ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)) |

Why JEP 516 was needed: the original heap-object cache stored references as raw 32-bit compressed addresses, which ZGC's 64-bit colored pointers cannot use. JEP 516's streamable form stores references as logical indices and remaps them while streaming the objects in at startup. The JVM picks the mapped form when training ran with compressed oops (the default under 32 GB of heap) and the streamable form when training used ZGC, disabled compressed oops or had a larger heap ([SoftwareMill](https://softwaremill.com/project-leyden-and-jdk-26-bringing-aot-caching-to-zgc/)).

### Leyden - Handing Back to the JIT

*Cached profiles and cached code feed HotSpot's normal tiering instead of replacing it. The policy starts from where the training run stopped and keeps profiling, so production can still diverge.*

**Profiles.** With JEP 515 the JIT can "generate native code immediately upon application startup", and "the HotSpot JVM continues to profile and optimize the application as it runs", so cached profiles are merged with live ones ([JEP 515](https://openjdk.org/jeps/515)). On JDK master, the compilation policy has *trained transitions*: a method that reached C2 during training, with a stored profile, can go straight to C2 without waiting for the usual counters ([compilationPolicy.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilationPolicy.cpp)).

**Code.** The Leyden team's design (JavaOne, March 2026) produces two flavours of cached code ([JavaOne 2026 Leyden deck](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf)):

- **AP code** ("AOT preload") tolerates classes that are not initialized yet, so it can be installed as soon as the preloaded classes are.
- **A code** is fully optimized from the AOT profiles but assumes the classes it touches are initialized.
- "The hottest methods compiled with C2 during training get both AP and A code"; warm methods that only reached C1 get AP code only.
- Even A code "should eventually be replaced by JIT code", which needs a recompilation hook. JDK master's policy already considers "replacing conservatively compiled AOT Preload code with faster AOT code or normal JITed code" ([compilationPolicy.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilationPolicy.cpp)).

```mermaid
stateDiagram-v2
    [*] --> Interpreted: method not in cache
    [*] --> AP: AP code in cache, CPU features match
    AP --> A: classes initialized, A code in cache
    AP --> C2: trained transition with stored profile
    A --> C2: JIT recompiles with live profile
    Interpreted --> C1profiled: normal counters
    C1profiled --> C2
    A --> Interpreted: speculation fails, deoptimize
    C2 --> Interpreted: speculation fails, deoptimize
```

The JEP is explicit that cached code can be thrown away: "some AOT code might not be usable, or it might be deoptimized and replaced", exactly as JIT code is ([JEP draft 8335368](https://openjdk.org/jeps/8335368)). The JIT "is then free to delay the generation of native code, unless and until the previously generated code proves insufficiently performant". In VirtusLab's run, methods loaded from the cache show an `A` flag in the compilation log, and the main effect was less contention between JIT threads and application threads on small machines ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)). The cached code lives in, and competes for, the [[Code Cache Management|code cache]]; [[On-Stack Replacement|OSR]] compiles are not covered by the JEP.

### .NET - ReadyToRun as Tier 0

*ReadyToRun puts precompiled native code next to the IL in each assembly. The runtime runs that code first and treats it as the bottom tier, so the JIT only compiles what R2R could not, plus whatever gets hot enough to deserve tier 1.*

Turning it on is a publish property for a specific runtime target ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run)):

```bash
dotnet publish -c Release -r linux-x64 -p:PublishReadyToRun=true
```

How it fits the tiers: "For methods that are precompiled in ReadyToRun images, the precompiled code is the tier0 version" ([design doc](https://github.com/dotnet/runtime/blob/main/docs/design/features/tiered-compilation.md)). Since R2R code "is not as highly optimized as code produced by the JIT", tiered compilation "will replace commonly used ReadyToRun methods with JIT-generated methods" ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run)); in .NET 8 and later that path runs through the instrumented tier and Dynamic PGO (see [[Tiering Policies and Warm-up]]).

What R2R gives up, and why the JIT still runs at startup:

- **Version resilience costs speed.** Field offsets cannot be assumed fixed and inlining across assemblies is limited ([.NET blog](https://devblogs.microsoft.com/dotnet/conversation-about-ready-to-run/)).
- **Some methods cannot be precompiled.** Generic types from other assemblies, native interop, hardware intrinsics the compiler cannot prove safe, unusual IL, and code made at run time by reflection or LINQ all fall back to the JIT ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run)).
- **Size.** Assemblies grow two to three times, which can slow loading from disk and raise working set ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run)).
- **Composite R2R** compiles a set of assemblies together for better code and fewer JIT fallbacks, at the price of much slower builds and bigger output. Microsoft recommends it mainly for apps that turn tiering off or for self-contained Linux apps chasing startup.

**Partial R2R from training profiles.** `.mibc` files record "which methods are most frequently called during typical app startup and usage"; with them, the R2R compiler precompiles only those methods, and the rest is left to the interpreter or JIT. .NET MAUI ships default `.mibc` profiles and uses composite partial R2R by default for Android release builds on CoreCLR ([MAUI docs](https://learn.microsoft.com/dotnet/maui/deployment/runtimes-compilation)). Microsoft also builds the libraries it ships with static PGO data from "a number of representative applications" ([.NET blog](https://devblogs.microsoft.com/dotnet/conversation-about-pgo/)).

### Android - Baseline, Startup and Cloud Profiles

*Android splits the job: developers record a profile with a test, the build turns it into a binary file and a DEX layout, the device compiles the listed methods at install, and the device keeps adding its own profile data afterwards.*

A Baseline Profile is a list of rules in ART's human-readable format ([Android Developers](https://developer.android.com/topic/performance/baselineprofiles/manually-create-measure)):

```text
HSPLandroidx/compose/runtime/ComposerImpl;->updateValue(Ljava/lang/Object;)V
PLandroidx/compose/runtime/CompositionImpl;->applyChanges()V
Landroidx/compose/runtime/ComposerImpl;
HSPLandroidx/compose/ui/layout/**->**(**)**
```

- `H`, `S`, `P` mark a method as **H**ot, used at **S**tartup, or used **P**ost-startup.
- A bare class line means the class is used at startup and should be preloaded "to avoid the cost of class loading".
- The last line uses wildcards to cover a whole package.

Profiles are generated by a Macrobenchmark test using `BaselineProfileRule` that drives real user journeys; the Gradle plugin turns the text into a binary `baseline.prof` (under 1.5 MB to be used on device). The profile is captured from an unobfuscated build, and R8 rewrites the rules to match the obfuscated release build ([Android Developers](https://developer.android.com/baseline-profiles)).

```mermaid
flowchart LR
    subgraph Build
        T[Macrobenchmark test<br/>BaselineProfileRule] --> TXT[baseline-prof.txt<br/>startup-prof.txt]
        TXT --> R8[R8 rewrites rules,<br/>lays out startup DEX]
        R8 --> APK[APK or bundle<br/>with baseline.prof]
    end
    subgraph Device
        APK --> INST[Install: speed-profile<br/>AOT-compiles listed methods]
        INST --> RUN[Run: interpret, JIT,<br/>save local profile]
        RUN --> IDLE[Idle and charging:<br/>recompile from merged profile]
        IDLE --> RUN
    end
    PLAY[Play Cloud Profiles<br/>aggregated from users] -.-> INST
```

On the device ([source.android.com](https://source.android.com/docs/core/runtime/configure)):

| ART compiler filter | What it does |
|---|---|
| `verify` | Verifies DEX code only, no AOT compilation (what an app gets with no profile) |
| `speed-profile` | AOT-compiles methods listed in the profile and optimizes loading of listed classes (the default for apps with a profile) |
| `speed` | AOT-compiles all methods |

ART merges its own JIT profile with any cloud profile, and a daemon recompiles the app when the device is idle and charging. By default, background recompilation triggers once 20% of the profile's classes or methods are new. Since Android 14, JIT profiles are always on ([source.android.com](https://source.android.com/docs/core/runtime/configure)).

**Cloud Profiles** come from ART on early users' devices, are aggregated by Play into a core profile with outliers removed, and ship as a dex metadata (`.dm`) file with the APK. On average ART profiles about 20% of an app's methods, from 2% to 60% depending on the app ([Android Developers Blog, 2019](https://android-developers.googleblog.com/2019/04/improving-app-performance-with-art.html)). They take "several hours to days after an update to be distributed", need Android 9 or later, and only work for apps with a large enough user base, which is why Baseline Profiles exist. **Startup Profiles** are a separate build-time input: R8 uses them to put startup code in the primary DEX file, worth "an additional ~15%" startup ([Android Developers](https://developer.android.com/baseline-profiles)).

### Training-Production Mismatch

*Every system above keeps the JIT and live profiling precisely because training runs are imperfect. The mismatches fall into three kinds, and each has a different cost.*

| Kind | Example | What the runtime does | Cost |
|---|---|---|---|
| **Environment** | Different JDK, JARs, CPU features or (for Leyden code) GC | Rejects the cache or the affected code and runs without it | Lost speedup, often silently |
| **Version** | App updated, old profile | Leyden needs a new training run; ART recompiles as new code appears; Cloud Profiles lag hours to days | Lost speedup until the profile catches up |
| **Behaviour** | Production takes paths training never ran | Live profiling continues; wrong speculation deoptimizes and recompiles | Deopt and recompile work, possibly worse than no cache |

The behavioural kind is the subtle one. The Leyden team lists three ways a faithful-looking training run still misleads ([JavaOne 2026 Leyden deck](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf)):

- **Profiles describe exit, not start.** Profiles saved at JVM exit reflect the end state; classes loaded and initialized at exit differ from those at startup. "Using it too early just leads to bad compiles or deopts."
- **Lukewarm methods.** Invocation counts from training can push methods that never compiled in training ahead of others, overloading the compile queue.
- **The rule they chose.** "Start optimizing with our regular policy in production runs where we left off in training."

The general fix is the one [[Profile-Guided Optimization]] uses for static compilers: drive the training run with realistic workloads, check the result with canary deployments, and regenerate the cache with every build. JEP 515 itself quantifies no mismatch cost; it relies on continued profiling to adapt ([JEP 515](https://openjdk.org/jeps/515)).

## ***Where It Is Now***
---
*As of December 2026: Java has caches for classes, profiles and heap objects in shipped releases and compiled code targeted to JDK 28; .NET 11 pushes profile-driven partial R2R onto Android by default; Android's profile stack is mature and mostly about tooling.*

- **JDK.** JDK 25 (the September 2025 LTS) has JEPs 483, 514 and 515; JDK 26 (March 2026) added JEP 516. JDK 27 (September 2026) had no Leyden JEP (see [[JIT Compilation#Where It Is Now|JIT Compilation]]). JEP 544, Ahead-of-Time Code Compilation, is listed as "targeted to JDK 28" ([inside.java, 25 Oct 2026](https://inside.java/2026/10/25/jep544-target-jdk28/)); on the usual six-month cadence that is the March 2027 release (my inference). The draft JEP text and its JBS issue still showed no release when fetched in this run, so the JEP text may lag the targeting.
- **Early numbers for AOT code.** On JDK 28 early-access build 28-ea+20, VirtusLab measured Leyden startup gains of 38% without code and 47% with code on 4 vCPUs, and 13% versus 51% on 1 vCPU, where JIT threads otherwise fight the application; CRaC was faster still (61% and 85%). Code caching currently needs aarch64 or amd64, matching CPU features, and the same GC in training and production ([VirtusLab, 22 Oct 2026](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)). In a Quarkus Insights demo, cache plus code cut first-request latency from about 60 ms to about 20 ms and reached peak after about 400 requests instead of 1,000 (laptop tests, not production) ([Quarkus](https://quarkus.io/blog/quarkus-insights-266-whats-new-in-leyden/)).
- **Iterative training.** Quarkus Insights reports that iterative AOT training, which lets production instances refine the cache over time, had just been merged; the JavaOne deck listed it as planned, alongside portability across micro-architectures and opt-in caching for user-defined class loaders ([Quarkus](https://quarkus.io/blog/quarkus-insights-266-whats-new-in-leyden/), [JavaOne 2026](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf)). Which JDK will ship it was not confirmed in this run.
- **.NET 11 (GA, November 2026).** R2R targets moved up: `x86-64-v3` on Windows and Linux, `armv8.0-a + LSE` on Linux Arm64 and `armv8.2-a + RCPC` on Windows Arm64, so older CPUs JIT more at startup. `Comparer<T>.Default` and `EqualityComparer<T>.Default` are now specialized in R2R images instead of falling back to the JIT, with up to 20× faster collection operations in benchmarks, and runtime-async methods can be inlined during R2R compilation ([.NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime)). CoreCLR is now the default for MAUI Android release builds, bringing composite partial R2R with shipped `.mibc` profiles ([MAUI docs](https://learn.microsoft.com/dotnet/maui/deployment/runtimes-compilation)).
- **Android.** Baseline Profiles plus Startup Profiles are the recommended route; Google reports about 30% faster code from first launch, about 15% more from R8's profile rewriting in AGP 8.2 and about 15% more startup from DEX layout. Libraries can ship their own profiles ([Android Developers](https://developer.android.com/baseline-profiles)).

## ***Trade-offs & Open Problems***
---
*AOT caches trade build-time work, disk space and portability for startup. The open problems are about making the training run trustworthy and the cache portable without losing what made it fast.*

| Approach | Startup | Peak | Portability | Main cost |
|---|---|---|---|---|
| Plain JIT | Slow | Best after warm-up | Any machine | Warm-up on every start |
| AOT cache with profiles | Faster | JIT still reaches peak | Same JDK and JARs | Training run in the build |
| AOT cache with code | Fastest of the caches | JIT replaces cached code | Plus same CPU features and GC | Bigger cache, stricter keys |
| [[Checkpoint-Restore for Runtimes\|Checkpoint/restore]] | Fastest | Already warm | Tied to machine shape | Process image per target |
| [[Closed-World AOT Compilation|Closed-world AOT]] | Fast | Lower without profiles | One target per build | No dynamic loading |

- **Representative training.** Every gain depends on the training run. Writing a driver that covers real paths without side effects (no real payments, no production database writes) is engineering work each team repeats; Leyden recommends canaries and integration tests, and Android's answer is crowd-sourced Cloud Profiles, which only large apps get.
- **Cache size.** PetClinic's class cache is 130 MB ([JEP 483](https://openjdk.org/jeps/483)); R2R assemblies are two to three times larger ([Microsoft Learn](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run)); Android caps the binary profile at 1.5 MB. Container images and app downloads pay for it.
- **Portability versus code quality.** Cached code must run on the oldest CPU it might meet, so .NET picks an ISA baseline and Leyden checks features at startup. Raising the baseline speeds new machines and slows old ones, as .NET 11 shows. Leyden lists portability across micro-architectures as future work.
- **Class initialization.** Fully optimized cached code wants classes already initialized, but running static initializers at build time can change program behaviour. The Leyden deck calls shifting class initialization "still an open question".
- **Reproducibility and integrity.** A profile-dependent cache makes the deployed artifact depend on a training run, which complicates [[Reproducible Builds]], and a cache the runtime trusts is code in all but name, so it needs the same supply-chain care as a binary. JEP 515 and the AOT code draft each report no new risks beyond JEP 483's; the integrity point is my inference, by analogy with [[Persistent Compiler Caches]].
- **What is not cached.** OSR compiles are not addressed by the Leyden code JEP (see [[On-Stack Replacement]]), and [[Inline Caches and Code Patching|inline cache]] state still starts empty.
- **Silent failure.** Because a mismatched cache only produces a warning or a slower start, a stale cache can survive unnoticed. Measuring startup in CI, with the methods behind [[Compiler Benchmarking Methodology]], is the only reliable check.

## ***Resources***
---
*Start with JEP 483 for the workflow and the CDS history, JEP 515 and the AOT code draft for how cached knowledge hands back to the JIT, then the Android Baseline Profiles overview for the most mature end-to-end pipeline.*

**Java / Project Leyden**
- [JEP 483: Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483), [JEP 514: Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514), [JEP 515: Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515), [JEP 516: Ahead-of-Time Object Caching with Any GC](https://openjdk.org/jeps/516).
- [JEP draft: Ahead-of-Time Code Compilation](https://openjdk.org/jeps/8335368) (JEP 544) and [its targeting to JDK 28](https://inside.java/2026/10/25/jep544-target-jdk28/).
- [Project Leyden, JavaOne 2026](https://jcp.org/aboutJava/communityprocess/ec-public/materials/2026-03-20/JavaOne-2026-Leyden-v1.pdf): AP and A code, mismatch pitfalls, roadmap.
- [compilationPolicy.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilationPolicy.cpp): trained transitions and AOT code replacement in HotSpot's policy.
- [JEP 295](https://openjdk.org/jeps/295) and [JEP 410](https://openjdk.org/jeps/410): jaotc and its removal.
- [JEP 544: Project Leyden takes the next step](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/) (VirtusLab, October 2026), [Bringing AOT caching to ZGC](https://softwaremill.com/project-leyden-and-jdk-26-bringing-aot-caching-to-zgc/) (SoftwareMill), [Quarkus Insights #266](https://quarkus.io/blog/quarkus-insights-266-whats-new-in-leyden/).

**.NET**
- [ReadyToRun compilation](https://learn.microsoft.com/dotnet/core/deploying/ready-to-run) (Microsoft Learn) and [Conversation about ReadyToRun](https://devblogs.microsoft.com/dotnet/conversation-about-ready-to-run/) (.NET blog, 2021).
- [Conversation about PGO](https://devblogs.microsoft.com/dotnet/conversation-about-pgo/) (static versus dynamic PGO) and the [tiered compilation design doc](https://github.com/dotnet/runtime/blob/main/docs/design/features/tiered-compilation.md).
- [.NET MAUI runtimes and compilation](https://learn.microsoft.com/dotnet/maui/deployment/runtimes-compilation): partial R2R with `.mibc`; [What's new in the .NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime).

**Android**
- [Baseline Profiles overview](https://developer.android.com/baseline-profiles) and [rule format](https://developer.android.com/topic/performance/baselineprofiles/manually-create-measure) (Android Developers).
- [Improving app performance with ART optimizing profiles in the cloud](https://android-developers.googleblog.com/2019/04/improving-app-performance-with-art.html) (Android Developers Blog, 2019).
- [Configure ART](https://source.android.com/docs/core/runtime/configure): compiler filters, profile merging and background dexopt.

## ***Related Notes***
---
*An AOT cache sits between the JIT's tiers, the profiles they collect and the code memory they fill; these notes cover each side.*

- [[Tiering Policies and Warm-up]] — The warm-up an AOT cache skips, and how cached profiles change the tiering thresholds.
- [[JIT Compilation]] — The tiers that cached profiles feed and cached code hands back to.
- [[Profile-Guided Optimization]] — Training runs in static compilers; the same representativeness problem.
- [[Deoptimization and Speculation]] — How cached code that speculated wrongly is thrown away.
- [[Code Cache Management]] — Where loaded AOT code lives and competes with JIT code.
- [[On-Stack Replacement]] — Loop entry into optimized code, not yet covered by cached code.
- [[Inline Caches and Code Patching]] — Per-site feedback that still starts empty every run.
- [[Persistent Compiler Caches]] — The build-system cousin: caching compiler output keyed on inputs.
- [[Reproducible Builds]] — Why profile-dependent artifacts complicate bit-for-bit builds.
- [[Code Layout]] — Ordering code by profile, as Android's Startup Profiles do for DEX files.
- [[Compiler Benchmarking Methodology]] — Measuring startup and warm-up so a stale cache shows up.
- [[Garbage Collection]] — Why heap-object caches had to change for ZGC's colored pointers.
- [[Closed-World AOT Compilation]] — The other pole: no JIT, a whole-program analysis and reflection declared up front.
- [[Checkpoint-Restore for Runtimes]] — Saving the whole warmed process instead of selected artifacts; faster, but tied to the machine shape.
- [[Mixed-Mode AOT Binaries]] — The other road to the middle: start from closed-world AOT and add an interpreter for cold or newly loaded code.
- [[JIT Inlining Heuristics]] — The C2 inlining limits that training-run inline sizes and cached decisions feed into.
