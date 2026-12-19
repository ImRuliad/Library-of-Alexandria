---
tags:
  - compilers
  - foundations
  - program-analysis
  - reflection
  - call-graph
  - points-to-analysis
  - soundness
  - java
  - native-image
  - trimming
status: complete
sources:
  - https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf
  - https://download.hrz.tu-darmstadt.de/pub/FB20/Dekanat/Publikationen/CASED/TUD-CS-2010-0066.pdf
  - https://2011.icse-conferences.org/content/taiming-reflection-aiding-static-analysis-presence-reflection-and-custom-class-loaders-0.html
  - https://cs.mcgill.ca/~vfoley1/eval-that-men-do.pdf
  - https://yuelee.bitbucket.io/papers/ECOOP14.pdf
  - https://cgi.cse.unsw.edu.au/~corg/elf/
  - https://bibtex.github.io/SAS-2015-LiTX.html
  - https://ar5iv.arxiv.org/html/1706.04567
  - https://zenodo.org/record/12729/files/reflection.pdf
  - https://researchr.org/publication/SmaragdakisBKB15
  - https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf
  - https://orbilu.uni.lu/bitstream/10993/27761/1/li2016droidra.pdf
  - https://homepages.cwi.nl/~jurgenv/presentations/ICSE-2017.pdf
  - https://gfour.github.io/files/invokedynamic-ecoop19.pdf
  - https://arxiv.org/pdf/2208.00337
  - https://www.cse.iitb.ac.in/~manas/docs/preprints/vmil26.pdf
  - https://arxiv.org/pdf/2604.00885
  - https://www.graalvm.org/jdk25/reference-manual/native-image/metadata
  - https://docs.oracle.com/en/graalvm/jdk/25/docs/reference-manual/native-image/metadata/AutomaticMetadataCollection
  - https://learn.microsoft.com/en-ca/dotnet/Core/deploying/trimming/trimming-concepts
  - https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/intrinsic-requiresunreferencedcode-apis
  - https://go.dev/src/cmd/link/internal/ld/deadcode.go
  - https://appliedgo.net/spotlight/reflection-binary-size/
  - https://developer.android.com/topic/performance/app-optimization/keep-rule-examples
  - https://isocpp.org/blog/2025/06/reflection-voted-into-cpp26-whole-new-language-herb-sutter
created: 2026-12-10
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Reflection Is an Interpreter Over Strings|Reflection Is an Interpreter Over Strings]]
    - [[#The Three Kinds of Reflective Call|The Three Kinds of Reflective Call]]
    - [[#Resolution as a Set Intersection|Resolution as a Set Intersection]]
    - [[#Sound, Soundy, Closed World|Sound, Soundy, Closed World]]
    - [[#Run-Time Reflection vs Compile-Time Reflection|Run-Time Reflection vs Compile-Time Reflection]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - One Plugin Loader, Seven Answers|Worked Example - One Plugin Loader, Seven Answers]]
    - [[#String Propagation Inside Points-To|String Propagation Inside Points-To]]
    - [[#Inference From Use - Casts, Arguments, Member Names|Inference From Use - Casts, Arguments, Member Names]]
    - [[#Substrings and Partial Names|Substrings and Partial Names]]
    - [[#Soundness-Guided Analysis - Lazy Heap Modeling|Soundness-Guided Analysis - Lazy Heap Modeling]]
    - [[#Record and Replay - Dynamic Assistance|Record and Replay - Dynamic Assistance]]
    - [[#Compilers That Ship - Metadata, Annotations, Keep Rules|Compilers That Ship - Metadata, Annotations, Keep Rules]]
    - [[#Beyond java.lang.reflect|Beyond java.lang.reflect]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Reflection lets a program name a class, method or field with a string and use it at run time. Static analyses see only the string, so reflection is the single most common way whole-program analyses, call graphs and closed-world compilers become unsound, and every practical answer mixes inference, recorded runs and declared metadata.*

- **Why it hurts.** `Class.forName(s).getMethod(m).invoke(o)` is an indirect call whose target is chosen by two strings. If the analysis does not know the strings, it either drops the edge (unsound) or assumes every method of every class (useless). See [[Call Graph Construction]].
- **It is everywhere.** 78% of 462 open-source Java projects contain "hard" reflective code ([Landman, Serebrenik and Vinju, ICSE 2017](https://homepages.cwi.nl/~jurgenv/presentations/ICSE-2017.pdf)); 87.6% of 500 Android apps make reflective calls ([Li et al., DroidRA, ISSTA 2016](https://orbilu.uni.lu/bitstream/10993/27761/1/li2016droidra.pdf)); 82 of the top 100 websites used JavaScript `eval` ([Richards et al., ECOOP 2011](https://cs.mcgill.ca/~vfoley1/eval-that-men-do.pdf)).
- **Static inference.** Track string constants through the [[Pointer and Alias Analysis|points-to analysis]] ([Livshits, Whaley and Lam, APLAS 2005](https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf)), then fill gaps from how the result is used: casts, argument types, member names (Elf, ECOOP 2014), partial strings (Doop, APLAS 2015), and lazily typed objects with soundness reports (Solar, SAS 2015).
- **Dynamic assistance.** Record what reflection did in real runs and feed it to the static analysis (TamiFlex, ICSE 2011, revived for JDK 21 at VMIL 2026). Sound only for the runs you recorded.
- **What shipping compilers do.** They stop guessing and ask: GraalVM Native Image folds constant reflection at build time and requires `reachability-metadata.json` for the rest; .NET trimming flows `DynamicallyAccessedMembers` requirements backwards and warns; Go's linker keeps every exported method once non-constant `MethodByName` is reachable; Android R8 requires keep rules. See [[Closed-World AOT Compilation]].

## ***The Problem***
---
*A static analysis builds its picture of a program from names it can see in the code. Reflection moves those names into data, so the picture has holes exactly where plugins, frameworks, serializers and dependency injection live.*

```java
// A plugin loader. Nothing in the code names GzipCodec.
String name = config.getProperty("codec");                 // "GzipCodec" at run time
Class<?> c   = Class.forName("com.acme.codecs." + name);
Codec codec  = (Codec) c.getDeclaredConstructor().newInstance();
Method enc   = c.getMethod("encode", byte[].class);
byte[] out   = (byte[]) enc.invoke(codec, data);
```

Every downstream user of a call graph pays for this snippet:

| Consumer | What goes wrong if the analysis ignores reflection |
|---|---|
| [[Closed-World AOT Compilation]] | `GzipCodec` is never seen, gets stripped, and the binary fails at run time |
| [[Escape Analysis]], inlining, devirtualization | Facts are "proved" for a program missing real callers and callees |
| [[Vulnerability Reachability Analysis]] | A vulnerable `encode` is reported unreachable: a false negative |
| [[Taint Analysis]] and leak detection | Data flowing through `invoke` disappears; Android leak detectors miss reflective leaks |
| [[Language Servers and IDE Tooling|IDE "find callers"]] | `encode` looks unused |

Ignoring reflection misses "substantial portions of the application call graph," the 2005 paper concluded; making it fully conservative instead grew one benchmark's call graph from 1,013 to 6,676 methods, 6.58 times ([Livshits et al., APLAS 2005](https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf)). The research question has stayed the same for twenty years: how to recover the edges that really happen without adding thousands that never do.

## ***Foundations***
---
*Reflection is best thought of as a tiny interpreter built into the runtime, whose programs are strings. Resolving it statically means approximating which strings reach it and which classes those strings can name, then cutting the candidates down with whatever else the code reveals.*

### Reflection Is an Interpreter Over Strings

A reflective call is an **indirect call through a lookup table keyed by text**. The runtime keeps a table from names to classes, methods and fields; `forName`, `getMethod` and `getField` are lookups; `newInstance`, `invoke`, `get` and `set` perform the action. A static analysis that wants to follow such a call needs two things it normally does not track:

1. **String values.** Which strings can reach the lookup, including ones built by concatenation or read from files.
2. **Meta-objects.** `Class`, `Method` and `Field` objects flowing through variables, fields, arrays and collections, just like ordinary heap objects in [[Pointer and Alias Analysis]].

This is why reflection analysis is almost always implemented *inside* a points-to analysis rather than before it: string flow and object flow feed each other, the same [[Call Graph Construction#The Chicken-and-Egg Problem|chicken-and-egg problem]] call graphs already have.

### The Three Kinds of Reflective Call

Li, Tan and Xue sort the API into three roles and measured 1,423 reflective call sites across 16 Java programs ([Understanding and Analyzing Java Reflection, 2017](https://ar5iv.arxiv.org/html/1706.04567)):

| Role | Examples | What the study found |
|---|---|---|
| **Entry** (get a `Class`) | `Class.forName`, `.class`, `getClass()`, `ClassLoader.loadClass` | `forName` is 48.1% of entry calls on average; the string argument is a constant in 34.7% and unknown in 55.3% |
| **Member introspection** (get a `Method`/`Field`/`Constructor`) | `getMethod`, `getDeclaredField`, `getMethods()` | Name is a constant in 63.1% and unknown in 25.1% |
| **Side effect** (act) | `newInstance`, `invoke`, `Field.get/set`, `Array.newInstance` | `newInstance` (46.3%) and `invoke` (32.7%) are about 79% of side-effect calls; about 37% of `invoke` sites call static methods |

Two numbers explain why the field moved beyond string constants: only about half of target-naming strings are constants, and about 28% of `newInstance` sites have no cast after them to hint at the type.

### Resolution as a Set Intersection

Every static technique in this note computes the candidate targets of a reflective site as an intersection of independent clues:

$$
\mathrm{Targets}(s) \;=\; \underbrace{\{T \mid \mathrm{name}(T) \in \mathcal{S}(s)\}}_{\text{string clue}} \;\cap\; \underbrace{\{T \mid T <: C_{\text{cast}}\}}_{\text{cast clue}} \;\cap\; \underbrace{\{T \mid T \text{ declares } m(\bar\tau)\}}_{\text{member clue}}
$$

*In words:* a class is a candidate if its name could be one of the strings reaching the site, if it fits the type the result is cast to, and if it has the member the code later asks for. When a clue is unknown, its set is "everything," so the analysis is only as precise as its best clue. Livshits used the first two; Elf and Solar added the third and argument types; Doop added partial strings to make the first clue useful when strings are built from pieces.

### Sound, Soundy, Closed World

The vocabulary comes from [[Call Graph Construction#Sound, Precise, Soundy|call graph construction]]. Almost no reflection analysis is sound for all programs. The 2015 *soundiness* manifesto names reflection first among the features analyses quietly under-approximate ([Livshits et al., CACM 2015](https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf)). Every technique below also assumes a **closed world**: the classes a string can name are on the class path at analysis time. Custom class loaders and generated classes break that assumption, which is why the dynamic approaches dump classes as they load.

### Run-Time Reflection vs Compile-Time Reflection

The word "reflection" covers two very different things:

| | Run-time (Java, C#, Go `reflect`, Python, JS) | Compile-time (C++26, Zig `@typeInfo`, Rust macros) |
|---|---|---|
| When names are resolved | During execution, from strings | During compilation, from the program's own declarations |
| What the compiler sees afterwards | An opaque lookup | Ordinary generated code |
| Effect on static analysis | Hard; the subject of this note | None special; the output is normal code |

The ISO C++ committee voted the first compile-time reflection papers into draft C++26 at its June 2025 meeting in Sofia ([Herb Sutter, June 2025](https://isocpp.org/blog/2025/06/reflection-voted-into-cpp26-whole-new-language-herb-sutter)); GCC 16 ships it as experimental (see [[Compiler Pipeline]]). It removes the analysis problem by design, because every reflected name is resolved before code exists. The rest of this note is about the run-time kind.

## ***How We Got Here***
---
*The field moved from "propagate constants" to "infer from use" to "record and replay," and production compilers ended up at "make the programmer declare it." Each step was a response to measured unsoundness in the step before.*

```mermaid
timeline
    title Reflection in static analysis
    2005 : Livshits, Whaley, Lam - string constants plus casts inside points-to (APLAS)
    2011 : TamiFlex - record reflection and generated classes, replay into Soot (ICSE)
         : The Eval That Men Do - eval measured on the top websites (ECOOP)
    2014 : Elf - self-inferencing from casts, arguments and member names, in Doop (ECOOP)
    2015 : Solar - lazy heap modeling and soundness reports (SAS)
         : Doop - substring analysis and use-based back-propagation (APLAS)
         : In Defense of Soundiness (CACM)
    2016 : DroidRA - reflection resolved and rewritten for Android analyses (ISSTA)
    2017 : Landman et al. - 78 percent of 462 projects use hard reflection (ICSE)
    2019 : Deep static modeling of invokedynamic and method handles (ECOOP)
    2020 : NET 5 trimming annotations - DynamicallyAccessedMembers
    2025 : Compile-time reflection voted into C++26
    2026 : TamiFlex revived for JDK 21 hidden classes (VMIL)
         : Call-graph unsoundness detected without ground truth (preprint)
```

- **2005, string constants plus casts.** Livshits, Whaley and Lam ran a context-insensitive points-to analysis in the bddbddb Datalog engine (see [[Binary Decision Diagrams]]), tracked which string constants reach each `Class.forName`, followed concatenation through `StringBuffer.append`, and used a cast after `newInstance` to bound the type. Where strings came from input (`System.getProperty`, `readLine`), they asked the user for a specification ([APLAS 2005](https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf)).
- **2011, measure instead of guess.** TamiFlex (Bodden et al., [ICSE 2011](https://2011.icse-conferences.org/content/taiming-reflection-aiding-static-analysis-presence-reflection-and-custom-class-loaders-0.html)) logged every reflective call and dumped every loaded class during real runs, then let Soot analyze that. The same year, Richards et al. showed JavaScript's version of the problem, `eval`, was used by 82 of the top 100 sites.
- **2014 to 2015, infer from use.** Elf, Solar and Doop's reflection work all live in Datalog points-to frameworks and all add clues beyond strings. Solar added the idea that an analysis should *say where it is unsound*.
- **2016 to 2019, other platforms and features.** DroidRA brought resolution to Android; Fourtounis and Smaragdakis modeled `invokedynamic`, lambdas and method handles in Doop ([ECOOP 2019](https://gfour.github.io/files/invokedynamic-ecoop19.pdf)).
- **2018 onward, compilers take over.** Closed-world compilers could not ship "mostly sound." GraalVM Native Image and .NET trimming/Native AOT turned the problem into a contract: fold what is constant, and make the programmer or a tracing agent declare the rest.
- **2026, catching up with modern JVMs.** The original TamiFlex stopped working past Java 7 class files; a VMIL 2026 paper revived it for hidden classes and JDK 21 ([Sisodia et al.](https://www.cse.iitb.ac.in/~manas/docs/preprints/vmil26.pdf)).

## ***How It Works***
---
*Each technique answers the same question, "which classes and members can this reflective site touch?", using a different mix of strings, types, runtime evidence and declarations. The worked example shows what each one returns for the same loader.*

### Worked Example - One Plugin Loader, Seven Answers

Take the loader from [[#The Problem|The Problem]]. Suppose the class path has `com.acme.codecs.GzipCodec`, `ZstdCodec`, `DebugDump` (not a `Codec`), and 4,000 other classes. Production uses only Gzip.

| Approach | Classes it lets `newInstance` create | Edge for `enc.invoke` | Sound? |
|---|---|---|---|
| Ignore reflection | none | none | No: misses the real call |
| String constants (2005) | unknown: the name is not a constant | none, or "ask the user" | No |
| Cast inference (2005) | every `Codec` subtype on the class path | `encode` in each, if declared | Yes for this site, if the cast never fails |
| Substring (Doop 2015) | classes whose names start `com.acme.codecs.`: Gzip, Zstd, DebugDump | `encode` where declared | Yes here |
| Combined clues (Elf, Solar) | `Codec` subtypes in `com.acme.codecs` that declare `encode(byte[])`: Gzip, Zstd | `GzipCodec.encode`, `ZstdCodec.encode` | Yes here, and precise |
| Recorded run (TamiFlex) | Gzip only | `GzipCodec.encode` | Only for configs that were run |
| Native Image | whatever `reachability-metadata.json` lists; anything else throws `MissingReflectionRegistrationError` at run time | listed methods only | By contract |

The table is the whole field in small: static clues trade precision for coverage, recorded runs give exact answers for the past, and closed-world compilers refuse to guess.

### String Propagation Inside Points-To

The 2005 analysis, written in the Datalog style Doop and Tai-e still use (a simplified sketch, not the paper's exact rules):

```prolog
% A forName call whose argument may point to a constant naming T yields a Class object for T.
ClassObj(site, T)   :- ForName(site, arg), PointsTo(arg, s), StringConst(s, nm), ClassNamed(T, nm).
% newInstance on such a Class object allocates a T.
PointsTo(ret, Obj(site2, T)) :- NewInstance(site2, cvar, ret), PointsTo(cvar, ClassObj(_, T)).
% invoke on a Method object for T.m adds a call edge, and the receiver flows into this.
CallEdge(isite, M) :- Invoke(isite, mvar, recv), PointsTo(mvar, MethodObj(_, M)).
```

Livshits et al. classified each `forName` as fully resolved (all sources constants), partially resolved, or unresolved, and traced unresolved strings back to *specification points* such as `System.getProperty`. About 40 unique sites across six programs needed user specifications, most in library code; starting from casts cut that to 14 ([APLAS 2005](https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf)). Casts resolved at least partially 171 of 178 `forName` calls in jEdit.

### Inference From Use - Casts, Arguments, Member Names

When the string is unknown, the code around the call still says a lot:

```java
Object o = Class.forName(readLine()).newInstance();   // class unknown
Runnable r = (Runnable) o;                             // cast clue: o is a Runnable
Method m = o.getClass().getMethod("setName", String.class); // member clue
m.invoke(o, "x");                                      // argument clue: 1 String parameter
```

- **Cast inference** (Livshits 2005) bounds the class by the cast, but only when the cast post-dominates `newInstance` in the same method, and wide casts such as `Serializable` buy little.
- **Self-inferencing** (Elf, [Li, Tan, Sui and Xue, ECOOP 2014](https://yuelee.bitbucket.io/papers/ECOOP14.pdf)) uses argument types, the receiver's dynamic type and downcasts after `invoke`, `get` or `newInstance`. Elf resolves a target only when both class and member are known, by string or by inference, to avoid spurious edges. It was 207 Datalog rules on top of Doop's 64. On javac, Doop reported 3,401 targets for `Field.get` calls where restricted Elf reported 23, with the same true targets; Elf was about 1.9x slower on average, but finished hsqldb in 475 s where Doop timed out at three hours.
- **Back-propagation** (Doop, [Smaragdakis, Kastrinis, Balatsouras and Bravenboer, APLAS 2015](https://zenodo.org/record/12729/files/reflection.pdf)) pushes the cast type *backwards* to the `forName` call, across method boundaries, and lets a later `getMethod("name")` disambiguate an earlier unknown class. It applies only when the clue narrows candidates to at most 5 types, so a cast to `Object` adds nothing.

### Substrings and Partial Names

Real code builds names: `"com.acme.codecs." + name`, `"set" + capitalize(field)`. Doop's substring analysis keeps string constants that partially match class, method or field names as separate abstract objects (with minimum prefix and suffix lengths) and tracks them through `StringBuilder.append` and `toString` ([APLAS 2015](https://zenodo.org/record/12729/files/reflection.pdf)). A prefix `"set"` then narrows `getMethod` to setters.

On ten DaCapo 9.12 benchmarks, measured against a dynamic call graph from a JVMTI agent, at least one of the techniques recovered "more than half (to nearly all)" of the application-to-application edges the baseline missed in most benchmarks. The cost was precision: the most aggressive setting produced about 4.5 times as many static edges as observed dynamic ones.

### Soundness-Guided Analysis - Lazy Heap Modeling

Solar ([Li, Tan and Xue, SAS 2015](https://bibtex.github.io/SAS-2015-LiTX.html); extended version [arXiv 2017](https://ar5iv.arxiv.org/html/1706.04567)) changed the goal from "resolve as much as possible" to "know which parts you got wrong":

- **Lazy heap modeling.** An object from `newInstance()` of an unknown class is created untyped and given a type later, at the point where it is used: at a cast, or as the receiver of `invoke`, `get` or `set`.
- **Collective inference.** Target propagation (constant names) and target inference (types at use sites) run together and feed each other.
- **Soundness reports.** Sites that break Solar's soundness criteria are flagged as unsound, sites with more candidates than a user threshold as imprecise, and a *locator* points the user at the entry and introspection calls where a small annotation fixes them. The paper reports that one annotation round was enough for most programs.
- **Probe**, a lighter variant, runs when full Solar does not scale.

Solar's assumptions are stated, not hidden: closed world, well-behaved class loaders, casts that do not fail, and object reachability.

### Record and Replay - Dynamic Assistance

```mermaid
flowchart LR
    A[Run app with Play-out agent] --> B[refl.log: each reflective call and its target]
    A --> C[Dump of every loaded class, incl. generated]
    B --> D[Static analysis: Soot, Doop, Tai-e]
    C --> D
    D --> E[Call graph sound for the recorded runs]
    D --> F[Optional guards: fail loudly on an unrecorded target]
    F --> G[Play-in agent loads the transformed classes]
```

TamiFlex instruments `Class.forName`, `newInstance`, `Constructor.newInstance` and `Method.invoke`, records each target in a CSV log, and dumps every class as it loads, including runtime-generated ones, with randomized names normalized by hashing their contents ([Bodden et al., TR 2010 / ICSE 2011](https://download.hrz.tu-darmstadt.de/pub/FB20/Dekanat/Publikationen/CASED/TUD-CS-2010-0066.pdf)). On DaCapo 9.12 its static call graphs covered the JVMTI dynamic call graphs for every benchmark that could be checked, with agent overhead usually under 10%. Where a reflective site had no log entry, Soot could insert a guard that throws or prints a stack trace if execution ever departs from the record.

DroidRA did the same for Android without running the app: it resolves targets as a composite constant-propagation problem with the COAL solver, then inserts a direct call next to each reflective one behind an always-false opaque predicate, so unmodified analyzers follow the new edge while behavior stays the same ([ISSTA 2016](https://orbilu.uni.lu/bitstream/10993/27761/1/li2016droidra.pdf)). It resolved 81.2% of the reflective targets it reached, and the IccTA leak detector went from catching 1 of 13 reflective leak cases to 12.

```java
// DroidRA-style rewrite, sketched
m.invoke(o, imei);
if (BoM.check()) {          // opaque predicate, always false at run time
    ((Device) o).setImei(imei);   // a plain call that any analysis can see
}
```

### Compilers That Ship - Metadata, Annotations, Keep Rules

A compiler that deletes code cannot be "soundy." The production answer is to fold what is constant and make everything else explicit:

| System | Constant names | Non-constant names | Failure mode |
|---|---|---|---|
| **GraalVM Native Image** | `Class.forName("Foo")` "is evaluated into a constant at build time" when all arguments are constant ([GraalVM 25 docs](https://www.graalvm.org/jdk25/reference-manual/native-image/metadata)) | Must be listed in `META-INF/native-image/.../reachability-metadata.json`, ideally with a `typeReached` condition | `MissingReflectionRegistrationError` at run time; `--exact-reachability-metadata` opts in to strict behavior |
| **.NET trimming / Native AOT** | `Type.GetType` with a string literal is analyzed without a warning ([intrinsic APIs](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/intrinsic-requiresunreferencedcode-apis)) | `[DynamicallyAccessedMembers]` on parameters, fields and returns forms "a requirement that flows backward from the reflection usage to the source of the `Type` value" ([trimming concepts](https://learn.microsoft.com/en-ca/dotnet/Core/deploying/trimming/trimming-concepts)) | Build-time warnings; `[RequiresUnreferencedCode]` pushes the warning to callers |
| **Go linker** | "If the argument to MethodByName is a compile-time constant, the compiler emits a relocation with the method name" and matching methods are kept ([deadcode.go](https://go.dev/src/cmd/link/internal/ld/deadcode.go)) | Any reachable `REFLECTMETHOD` function makes the linker "give up on static analysis, and mark all exported methods of all reachable types as reachable" | Bigger binaries: 8.5 MB vs 10 MB in one small test ([Applied Go](https://appliedgo.net/spotlight/reflection-binary-size/)) |
| **Android R8** | Not detected: "R8 cannot detect classes that are loaded in this manner" ([Android docs](https://developer.android.com/topic/performance/app-optimization/keep-rule-examples)) | `-keep` rules; Jetpack Keep (alpha) generates them from annotations | Classes removed or renamed; crash at run time |

The .NET design is the most analysis-like. Its requirement propagation is a backwards [[Dataflow Analysis|dataflow analysis]] over `Type` values:

```csharp
void PrintMethods([DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicMethods)] Type t)
{
    foreach (var m in t.GetMethods()) Console.WriteLine(m.Name);  // needs t's public methods
}
PrintMethods(typeof(DateTime));               // fine: DateTime's public methods are kept
PrintMethods(Type.GetType(Console.ReadLine())); // warning: requirement cannot be met
```

GraalVM's equivalent of TamiFlex is the tracing agent: run the app on a normal JVM with `-agentlib:native-image-agent=config-output-dir=...`, and it writes the reflection, JNI, proxy and resource accesses it observed. The docs repeat TamiFlex's caveat: "Because the agent observes only executed code, the application input should cover as many code paths as possible" ([GraalVM 25](https://docs.oracle.com/en/graalvm/jdk/25/docs/reference-manual/native-image/metadata/AutomaticMetadataCollection)). How Native Image and .NET fit this into whole-program compilation is covered in [[Closed-World AOT Compilation]].

### Beyond java.lang.reflect

- **Method handles, lambdas, `invokedynamic`.** Since Java 7 and 8, much indirection goes through `java.lang.invoke`. Fourtounis and Smaragdakis model method handles and lookups as Datalog rules alongside Doop's points-to and simulate lambda linkage, capture and invocation ([ECOOP 2019](https://gfour.github.io/files/invokedynamic-ecoop19.pdf)). A 2026 preprint comparing Soot, SootUp, WALA and Doop on the JCG suite attributed about 30% of detected call-graph violations to dynamic invocation and lambdas and about 15% to reflection; Soot's default treats `invokedynamic` as an opaque placeholder ([Zhong et al., April 2026](https://arxiv.org/pdf/2604.00885)).
- **Serialization and proxies.** Deserialization constructs objects reflectively; `java.lang.reflect.Proxy` generates classes. Landman et al. list dynamic proxies among the patterns developers should avoid if they want analyzable code ([ICSE 2017](https://homepages.cwi.nl/~jurgenv/presentations/ICSE-2017.pdf)).
- **JavaScript and Python.** `eval`, `obj[name]` and `getattr` make reflection the default, not the exception. JavaScript analyses either give up soundness or approximate by running code; see [[Control-Flow Analysis for Higher-Order Programs]] and [[Call Graph Construction#Dynamic Languages - Field-Based and Approximate|dynamic-language call graphs]].
- **Capability safety.** Reflection is also a security hole: it reaches private members and conjures authority, which is why capability-safe subsets ban it (see [[Capability-Safe Code for AI Agents]]).

## ***Where It Is Now***
---
*As of December 2026, research tools combine static inference with recorded runs, production compilers enforce declared metadata, and the newest work is about keeping dynamic assistance working on modern JVMs and detecting unsoundness when there is no ground truth.*

- **Research frameworks.** Tai-e's comparison with Soot, WALA and Doop fed every framework the same reflection results from TamiFlex ([Tai-e paper](https://arxiv.org/pdf/2208.00337)), which shows where the field has settled: dynamic logs as the shared baseline, static inference on top. Elf's and Solar's artifacts remain available from UNSW ([Elf page](https://cgi.cse.unsw.edu.au/~corg/elf/)).
- **TamiFlex for JDK 21 (VMIL, October 2026).** Sisodia, Pasala, Anand and Thakur found the 2011 tool could not read class files past Java 7, missed default interface methods, and could not see lambdas, because hidden classes (Java 15+) are invisible to the standard instrumentation API. They hook `MethodHandles$Lookup.makeHiddenClassDefiner` to dump hidden classes, normalize ByteBuddy and proxy names so logs converge, and lay out dumps per class loader. All 22 DaCapo 23.11-MR2 benchmarks now run on OpenJDK 21 and OpenJ9; spring needed 400 recording iterations to converge, and jython's log reached 68,098 entries ([preprint](https://www.cse.iitb.ac.in/~manas/docs/preprints/vmil26.pdf)).
- **Detecting unsoundness without ground truth (April 2026).** Zhong, Wold and Windmann compare call graphs across configurations and frameworks and flag violations of expected refinement; WALA only resolves non-constant `Class.forName` when object sensitivity turns its reflection handlers on, and cross-framework similarity is low (SootUp vs WALA averages 3.9%) ([arXiv 2604.00885](https://arxiv.org/pdf/2604.00885)). Preprint, not yet peer reviewed.
- **GraalVM 25.** Docs now steer users to conditional `typeReached` entries, `--exact-reachability-metadata` for strict mode, and `-XX:MissingRegistrationReportingMode=Warn` or `Exit` to find missing registrations during testing ([GraalVM 25](https://www.graalvm.org/jdk25/reference-manual/native-image/metadata)).
- **Android.** Google's guidance in late 2026 is blunt: "All reflection, whether in apps or libraries, necessitates corresponding keep rules," with Jetpack Keep in alpha to generate them from annotations ([Android docs](https://developer.android.com/topic/performance/app-optimization/keep-rule-examples)).
- **C++26.** Compile-time reflection is standardized and experimental in GCC 16, giving C++ reflection's convenience without the analysis cost.

## ***Trade-offs & Open Problems***
---
*There is no general solution: reflection can compute any string, so precise static resolution is undecidable in general. Every approach picks which failure it prefers: missed edges, spurious edges, runs you must record, or annotations someone must write.*

| Approach | Recall | Precision | Cost to the user | Best for |
|---|---|---|---|---|
| Ignore | Low | High | None | Quick lints |
| String constants + casts | Medium | High | Specs for input-driven sites | Codebases with literal names |
| Self-inferencing / substring | Higher | Medium | None | Research whole-program analysis |
| Solar-style with reports | Higher, and you know where it fails | Tunable | A few annotations | Analyses that must be trustworthy |
| Recorded runs (TamiFlex, agents) | Exact for covered paths | Exact | Good test inputs | Benchmarking, AOT metadata |
| Declared contracts (Native Image, .NET, R8) | By contract | By contract | Metadata or annotations, kept current | Shipping closed-world binaries |

- **No theory gives a general answer.** Landman et al. conclude that "complex reflection is everywhere in Java" and that the known limitations of analyses have a measured impact of 4% to 54% ([ICSE 2017](https://homepages.cwi.nl/~jurgenv/presentations/ICSE-2017.pdf)). Their proposal is a prioritized list of new soundy assumptions, not a single algorithm.
- **Recorded runs only cover the past.** Every dynamic approach is sound only for the inputs that were run; untested configurations hide exactly the plugins reflection exists to load.
- **Metadata goes stale.** Hand-written or agent-generated metadata, keep rules and annotations must change with the code and its libraries; mistakes surface as run-time crashes, not build errors.
- **Precision can cost soundness.** More precise analyses lose whole subgraphs when reflection hides an allocation, so "more precise" can mean "less sound" in practice (see [[Call Graph Construction#Trade-offs & Open Problems|Call Graph Construction]]).
- **The JVM keeps moving.** Hidden classes, method handles and new class-file versions broke a decade-old tool; any tool built on bytecode instrumentation needs upkeep with each JDK.
- **Security and taint.** For [[Taint Analysis]] and [[Vulnerability Reachability Analysis]], a missed reflective edge is a false negative in exactly the code attackers like. Combining static and dynamic evidence there is still largely engineering.

## ***Resources***
---
*Start with the 2005 paper and the Solar study for the core ideas, the GraalVM and .NET docs for how production compilers handle it, and the 2026 papers for where tooling stands.*

**Papers**
- Livshits, Whaley, Lam, "Reflection Analysis for Java," APLAS 2005. <https://www.doc.ic.ac.uk/~livshits/papers/pdf/aplas05r.pdf>
- Bodden, Sewe, Sinschek, Mezini et al., "Taming Reflection: Aiding Static Analysis in the Presence of Reflection and Custom Class Loaders," ICSE 2011 (TR version). <https://download.hrz.tu-darmstadt.de/pub/FB20/Dekanat/Publikationen/CASED/TUD-CS-2010-0066.pdf>
- Richards, Hammer, Burg, Vitek, "The Eval That Men Do," ECOOP 2011. <https://cs.mcgill.ca/~vfoley1/eval-that-men-do.pdf>
- Li, Tan, Sui, Xue, "Self-Inferencing Reflection Resolution for Java" (Elf), ECOOP 2014. <https://yuelee.bitbucket.io/papers/ECOOP14.pdf>
- Li, Tan, Xue, "Effective Soundness-Guided Reflection Analysis" (Solar), SAS 2015. <https://bibtex.github.io/SAS-2015-LiTX.html>
- Li, Tan, Xue, "Understanding and Analyzing Java Reflection," extended version, 2017. <https://ar5iv.arxiv.org/html/1706.04567>
- Smaragdakis, Kastrinis, Balatsouras, Bravenboer, "More Sound Static Handling of Java Reflection," APLAS 2015. <https://zenodo.org/record/12729/files/reflection.pdf>
- Livshits et al., "In Defense of Soundiness: A Manifesto," CACM 2015. <https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf>
- Li, Bissyandé, Octeau, Klein, "DroidRA: Taming Reflection to Support Whole-Program Analysis of Android Apps," ISSTA 2016. <https://orbilu.uni.lu/bitstream/10993/27761/1/li2016droidra.pdf>
- Landman, Serebrenik, Vinju, "Challenges for Static Analysis of Java Reflection," ICSE 2017 (slides). <https://homepages.cwi.nl/~jurgenv/presentations/ICSE-2017.pdf>
- Fourtounis, Smaragdakis, "Deep Static Modeling of invokedynamic," ECOOP 2019. <https://gfour.github.io/files/invokedynamic-ecoop19.pdf>
- Tan, Li, "Tai-e: A Static Analysis Framework for Java by Harnessing the Best Designs of Classics." <https://arxiv.org/pdf/2208.00337>
- Sisodia, Pasala, Anand, Thakur, "Beyond Java 6: Reviving Reflection-Aware Static Analysis for Modern JVMs," VMIL 2026. <https://www.cse.iitb.ac.in/~manas/docs/preprints/vmil26.pdf>
- Zhong, Wold, Windmann, "Detecting Call Graph Unsoundness without Ground Truth," preprint, April 2026. <https://arxiv.org/pdf/2604.00885>

**Docs and posts**
- GraalVM Native Image, Reachability Metadata (JDK 25). <https://www.graalvm.org/jdk25/reference-manual/native-image/metadata>
- GraalVM, Collect Metadata with the Tracing Agent. <https://docs.oracle.com/en/graalvm/jdk/25/docs/reference-manual/native-image/metadata/AutomaticMetadataCollection>
- Microsoft, Trimming concepts. <https://learn.microsoft.com/en-ca/dotnet/Core/deploying/trimming/trimming-concepts>
- Microsoft, Intrinsic APIs marked RequiresUnreferencedCode. <https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/intrinsic-requiresunreferencedcode-apis>
- Go linker dead-code pass, `deadcode.go`. <https://go.dev/src/cmd/link/internal/ld/deadcode.go>
- Applied Go, "MethodByName Inflates Your Binary Size." <https://appliedgo.net/spotlight/reflection-binary-size/>
- Android Developers, Keep rule use cases and examples. <https://developer.android.com/topic/performance/app-optimization/keep-rule-examples>
- Herb Sutter, "Reflection voted into C++26," June 2025. <https://isocpp.org/blog/2025/06/reflection-voted-into-cpp26-whole-new-language-herb-sutter>

## ***Related Notes***
---
*Reflection is a hole in every whole-program analysis; these notes cover the analyses it breaks and the systems that have to patch it.*

- [[Call Graph Construction]] — The graph reflection makes unsound; the precision ladder and soundiness.
- [[Pointer and Alias Analysis]] — Where reflection analysis runs: string and meta-object flow inside points-to.
- [[Datalog-Based Program Analysis]] — Doop, Elf and Solar are all written as Datalog rules.
- [[Closed-World AOT Compilation]] — Native Image and .NET Native AOT, where reflection metadata is mandatory.
- [[Mixed-Mode AOT Binaries]] — Putting an interpreter back into AOT binaries for code the analysis could not see.
- [[Vulnerability Reachability Analysis]] — Reflection as the largest single source of false negatives.
- [[Taint Analysis]] — Data flowing through `invoke` that a leak detector must not lose.
- [[Dataflow Analysis]] — .NET's backward requirement propagation is one.
- [[Abstract Interpretation]] — The general theory behind abstract string domains like Doop's prefixes and substrings.
- [[Escape Analysis]] — An analysis whose results change once reflective edges are recovered.
- [[Control-Flow Analysis for Higher-Order Programs]] — The dynamic-language side: `eval`, dynamic properties.
- [[Binary Decision Diagrams]] — The BDD-based Datalog engine (bddbddb) under the 2005 reflection analysis.
- [[Linking and LTO]] — Link-time dead stripping, which Go's linker does with reflection markers.
- [[Capability-Safe Code for AI Agents]] — Why safe language subsets ban reflection.
- [[Language Servers and IDE Tooling]] — "Find usages" misses reflective callers.
- [[Runtime Type Metadata and Reflection]] — The data side: the type records each runtime emits for reflection, and the switches that strip them.
