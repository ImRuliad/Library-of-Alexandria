---
tags:
  - compilers
  - foundations
  - program-analysis
  - call-graph
  - interprocedural
  - cha
  - rta
  - vta
  - points-to-analysis
  - soundness
  - devirtualization
status: complete
sources:
  - https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html
  - https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/call-graph.html
  - https://scispace.com/pdf/fast-static-analysis-of-c-virtual-function-calls-2oo7jfii5t.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1998/CSD-98-1017.pdf
  - https://se421-fall2018.github.io/resources/readings/oopsla00.pdf
  - https://core.ac.uk/works/16976590
  - https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf
  - https://plg.uwaterloo.ca/~olhotak/pubs/ecoop13.pdf
  - https://conf.researchr.org/details/issta-2019/issta-2019-Technical-Papers/24/Judge-Identifying-Understanding-and-Evaluating-Sources-of-Unsoundness-in-Call-Grap
  - https://2020.icse-conferences.org/details/icse-2020-papers/47/On-the-Recall-of-Static-Call-Graph-Construction-in-Practice
  - https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf
  - https://arxiv.org/pdf/2407.07804
  - https://2013.icse-conferences.org/content/efficient-construction-approximate-call-graphs-javascript-ide-services.html
  - https://ar5iv.labs.arxiv.org/html/2103.00587
  - https://arxiv.org/html/2405.07206v1
  - https://pldi24.sigplan.org/details/pldi-2024-papers/48/Reducing-Static-Analysis-Unsoundness-with-Approximate-Interpretation
  - https://www.github.com/cs-au-dk/jelly
  - https://pkg.go.dev/golang.org/x/tools/go/callgraph/vta
  - https://go.googlesource.com/vuln/+/v1.7.0/internal/vulncheck/utils.go
  - https://llvm.org/doxygen/LazyCallGraph_8h_source.html
  - https://llvm.org/docs/doxygen/CallGraph_8h_source.html
  - https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf
  - https://arxiv.org/pdf/2501.19150
  - https://ar5iv.labs.arxiv.org/html/2308.16566
  - https://arxiv.org/pdf/2410.00603
  - https://go.googlesource.com/tools/+/bf70295789942e4b20ca70a8cd2fe1f3ca2a70bd/gopls/internal/server/call_hierarchy.go
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Call Graph Is|What a Call Graph Is]]
    - [[#Sound, Precise, Soundy|Sound, Precise, Soundy]]
    - [[#The Precision Ladder|The Precision Ladder]]
    - [[#The Chicken-and-Egg Problem|The Chicken-and-Egg Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - One Program, Five Call Graphs|Worked Example - One Program, Five Call Graphs]]
    - [[#CHA and RTA as Fixed Points|CHA and RTA as Fixed Points]]
    - [[#XTA and Friends - Where the Sets Live|XTA and Friends - Where the Sets Live]]
    - [[#VTA - The Type Propagation Graph|VTA - The Type Propagation Graph]]
    - [[#Points-To and On-the-Fly Call Graphs|Points-To and On-the-Fly Call Graphs]]
    - [[#Saturation - A Precision Dial|Saturation - A Precision Dial]]
    - [[#The Open World - Libraries, Reflection, Native Code|The Open World - Libraries, Reflection, Native Code]]
    - [[#Dynamic Languages - Field-Based and Approximate|Dynamic Languages - Field-Based and Approximate]]
    - [[#How Compilers Use the Graph|How Compilers Use the Graph]]
    - [[#How Tools and IDEs Use the Graph|How Tools and IDEs Use the Graph]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A call graph says, for every call site, which functions it can invoke. Every interprocedural analysis and optimization stands on it, and for object-oriented and dynamic languages building it is itself a whole-program analysis whose precision and soundness you have to choose.*

- **What it is.** Nodes are functions, edges are "this call site may invoke that function." Direct calls in C are free; virtual calls, interface calls, function pointers, closures and reflection are where the work is.
- **The classic ladder for OO languages.** Class hierarchy analysis (CHA, [Dean, Grove and Chambers, ECOOP 1995](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html)) uses only the declared type; rapid type analysis (RTA, [Bacon and Sweeney, OOPSLA 1996](https://scispace.com/pdf/fast-static-analysis-of-c-virtual-function-calls-2oo7jfii5t.pdf)) adds "which classes are ever instantiated"; XTA and its siblings ([Tip and Palsberg, OOPSLA 2000](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf)) keep type sets per method and field; VTA ([Sundaresan et al., OOPSLA 2000](https://core.ac.uk/works/16976590)) keeps them per variable; full [[Pointer and Alias Analysis|points-to analysis]] (0-CFA and up) tracks objects.
- **Precision is a dial, not a ladder.** GraalVM Native Image's *saturation* tracks precise type sets until a set exceeds a threshold, then falls back to the declared type, cutting its largest benchmark from over 9 minutes to 100 s at almost no precision cost ([Wimmer et al., PLDI 2024](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf)).
- **Soundness is the hard part.** Reflection, dynamic loading, native code and framework callbacks routinely break it. Measured against what programs actually do, Java call graphs reach a median recall of 0.884 ([Sui et al., ICSE 2020](https://2020.icse-conferences.org/details/icse-2020-papers/47/On-the-Recall-of-Static-Call-Graph-Construction-in-Practice)), and 13 Android tools miss 61% of executed methods on average ([Samhi et al., ISSTA 2024](https://arxiv.org/pdf/2407.07804)).
- **Who uses it.** Compilers (bottom-up inlining over call-graph SCCs in [[LLVM]], dead-code removal and devirtualization in [[Closed-World AOT Compilation]]), security tools (Go's `govulncheck` builds CHA then refines it twice with VTA), and IDEs ("call hierarchy" in [[Language Servers and IDE Tooling|language servers]]).

## ***The Problem***
---
*A compiler that only looks at one function at a time has to assume the worst about every call. To do better it must know who calls whom, and in languages with dynamic dispatch that question has no syntactic answer.*

Take one line of Java:

```java
shape.area();
```

Which `area` runs? The declared type of `shape` says only "some `Shape`." The real answer depends on which objects can flow into `shape`, which depends on which methods run, which depends on the answers at other call sites. Without an answer, the compiler cannot:

- **Inline** the call, so every optimization that inlining enables ([[Classic Optimizations]]) stops at the call boundary.
- **Remove dead code** at the level of whole methods and classes, the key size win in [[Closed-World AOT Compilation]] and [[Linking and LTO]].
- **Run interprocedural analyses** like [[Escape Analysis]], interprocedural constant propagation (with [[Function Specialization|cloning]] when callers disagree) or [[Taint Analysis|taint analysis]], which all walk call edges.
- **Answer developer questions** like "who calls this?" or "is this vulnerable library function reachable from my `main`?" (the subject of [[Vulnerability Reachability Analysis]])

The same problem shows up in every language with indirect calls: function pointers in C, closures in ML and JavaScript (the subject of [[Control-Flow Analysis for Higher-Order Programs]]), interface values in Go, and trait objects in Rust. This note focuses on the object-oriented and practical-tooling side; the higher-order-function side is covered there.

## ***Foundations***
---
*Four ideas carry the rest of the note: what an edge means, what "sound" means for a call graph and why nobody is fully sound, the ladder of standard algorithms, and the circular dependency between call graphs and data flow.*

### What a Call Graph Is

*A call graph is a directed graph whose nodes are functions and whose edges are (call site, callee) pairs. Most tools also keep the call site on the edge, because "A calls B" from two different sites can mean different things to an analysis.*

Formally, for a program with functions $F$ and call sites $S$:

$$
G = (F, E), \qquad E \subseteq S \times F, \qquad \mathit{site}(s) \in F
$$

*In words: each call site lives inside one function, and each edge says "site $s$ may transfer control to function $f$."* A few distinctions matter in practice:

| Distinction | Meaning | Why it matters |
|---|---|---|
| Static vs dynamic | Built by analysis vs recorded from executions | A dynamic call graph is ground truth for one run only, so it is the yardstick for recall, not a replacement |
| Monomorphic vs polymorphic site | One possible target vs several | Monomorphic sites can be called directly and inlined |
| Whole-program vs partial | All code available vs a library or open world | Decides what to assume about callers and callees you cannot see |
| Context-insensitive vs context-sensitive | One node per function vs one per (function, context) | Context sensitivity clones functions in the graph to separate callers |
| Call edges vs reference edges | An actual call vs "takes the address of" | LLVM's `LazyCallGraph` keeps both, since a reference can later become a direct call ([LazyCallGraph.h](https://llvm.org/doxygen/LazyCallGraph_8h_source.html)) |

### Sound, Precise, Soundy

*A sound call graph contains every edge any execution could take; a precise one contains few edges no execution takes. Real tools are neither, and the field has a name for that.*

- **Sound** means an over-approximation: if any run can call $f$ from $s$, the edge $(s, f)$ is in the graph. Optimizations like devirtualization without a guard need this.
- **Precise** means few spurious edges. Spurious edges cost code size, analysis time and false positives.
- **Soundy** is the honest middle. The 2015 manifesto by Livshits, Sridharan, Smaragdakis, Lhoták and others defines it: "A soundy analysis aims to be as sound as possible without excessively compromising precision and/or scalability." It names the usual exclusions: reflection handled "as in past work," JavaScript `eval` treated as a no-op unless its argument is known, dynamic loading "(silently) assumed away," and "opaque, non-analyzed code (mainly native code)" ignored ([Livshits et al., CACM 2015](https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf)).

So when a paper says "sound call graph," read it as "sound for the language features it models." The measured recall numbers in [[#The Open World - Libraries, Reflection, Native Code|the open-world section]] show how big that gap is.

### The Precision Ladder

*The standard algorithms differ in one thing: how finely they track "which types can reach this receiver." More, finer sets give fewer edges and cost more.*

| Algorithm | Type information kept | Resolves `x.foo()` to | Origin |
|---|---|---|---|
| Unique name | None | Every method named `foo` with that signature | Early C++ work, described in [Bacon's thesis](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1998/CSD-98-1017.pdf) |
| CHA | Declared type + class hierarchy | Every override of `foo` in subtypes of `x`'s declared type | [Dean, Grove, Chambers 1995](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html) |
| RTA | One global set of instantiated classes | CHA's answer, restricted to classes instantiated in reachable code | [Bacon and Sweeney 1996](https://scispace.com/pdf/fast-static-analysis-of-c-virtual-function-calls-2oo7jfii5t.pdf) |
| CTA, MTA, FTA, XTA | One set per class, per field, per method, or per method and field | Types flowing into the enclosing method (XTA) | [Tip and Palsberg 2000](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf) |
| VTA | One set per variable (field, local, parameter) | Types flowing into `x` itself | [Sundaresan et al. 2000](https://core.ac.uk/works/16976590) |
| 0-CFA / Andersen points-to | One set per variable, over abstract objects (often allocation sites) | Classes of objects that can reach `x` | [[Pointer and Alias Analysis]], [[Control-Flow Analysis for Higher-Order Programs]] |
| k-CFA, object-sensitive | Per-variable sets, cloned per calling or receiver context | As above, separated per context | Same |

Tip and Palsberg frame it neatly: RTA uses "one set for the whole program," 0-CFA "one set per expression," and their algorithms sit between ([Tip and Palsberg](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf)).

```mermaid
flowchart LR
    U["Unique name<br/>no types"] --> C["CHA<br/>declared type"]
    C --> R["RTA<br/>1 global set"]
    R --> X["XTA<br/>1 set per method/field"]
    X --> V["VTA<br/>1 set per variable"]
    V --> P["0-CFA / Andersen<br/>sets of objects"]
    P --> K["k-CFA, object-sensitive<br/>per context"]
```

*Each step to the right keeps finer type sets: fewer edges, more time and memory.*

### The Chicken-and-Egg Problem

*To know where values flow you need the call graph; to know the call graph you need to know where values flow. Algorithms either break the cycle by being coarse or solve both at once as one fixed point.*

- **Ahead-of-time call graph.** CHA needs no data flow at all, so it can run first. VTA as implemented in Go takes an initial call graph (CHA by default) and uses it to wire up interprocedural type flow, then refines it ([vta package](https://pkg.go.dev/golang.org/x/tools/go/callgraph/vta)). The refined graph can be fed back in, which is exactly what `govulncheck` does.
- **On-the-fly call graph.** RTA and points-to analyses discover reachable methods and edges *while* propagating types, starting from `main`. This is both more precise (unreachable code contributes no types) and the natural shape of a [[Dataflow Analysis|monotone fixed point]].

## ***How We Got Here***
---
*The ideas came from Smalltalk-family optimizing compilers in the early 1990s, became a standard Java toolbox around 2000, and since 2015 the field's focus has moved from precision to measuring and repairing unsoundness.*

```mermaid
timeline
    title Call graph construction for OO and dynamic languages
    1995 : CHA in the Vortex compiler for Cecil (Dean, Grove, Chambers)
    1996 : RTA for C++ (Bacon and Sweeney), 71% of virtual calls resolved
    1997 : Parameterized framework for call graph algorithms (Grove, DeFouw, Dean, Chambers)
    2000 : XTA, MTA, FTA (Tip and Palsberg) and VTA in Soot (Sundaresan et al.)
    2013 : Averroes placeholder libraries and field-based JavaScript call graphs (ACG)
    2015 : In Defense of Soundiness manifesto
    2019 : Judge measures unsoundness sources in Soot, WALA, Doop, OPAL
    2020 : Recall measured on real Java programs (Sui et al.)
    2021 : PyCG for Python
    2024 : Saturation in Native Image, approximate interpretation for JavaScript, Total Recall and Android soundness studies
    2025 : SkipFlow adds predicates to Native Image's analysis
```

- **1995, CHA.** Dean, Grove and Chambers showed that "by examining the complete inheritance graph of a program, which we call class hierarchy analysis, the compiler can improve the quality of static class information and thereby improve run-time performance" ([abstract](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html)). The Cecil group followed with a parameterized framework that placed CHA and the CFA family on one scale and measured cost, precision and effect on interprocedural optimizations ([Grove et al., OOPSLA 1997](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/call-graph.html)).
- **1996, RTA.** Bacon and Sweeney: "Rapid Type Analysis starts with a call graph generated by performing Class Hierarchy Analysis. It uses information about instantiated classes to further reduce the set of executable virtual functions." On seven C++ programs of 5,000 to 20,000 lines it "resolved 71% of the virtual function calls and reduced compiled code size by 25%," analyzing "3300 source lines per second on an 80 MHz PowerPC 601" ([OOPSLA 1996](https://scispace.com/pdf/fast-static-analysis-of-c-virtual-function-calls-2oo7jfii5t.pdf)). Bacon's thesis adds that RTA is "only marginally more complex to implement or costly in compile-time than class hierarchy analysis" ([thesis](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1998/CSD-98-1017.pdf)).
- **2000, the Java middle ground.** Two OOPSLA papers filled the gap between RTA and points-to. Tip and Palsberg's XTA removed up to 29.0% of RTA's call edges (7.2% on average) and made up to 26.3% of RTA's polymorphic sites monomorphic, while running up to 8.3 times slower than RTA ([OOPSLA 2000](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf)). Sundaresan et al.'s reaching-type analysis (VTA and the coarser DTA) built in Soot gave "call graphs with 17 % to 44 % fewer edges and 14 % to 48 % fewer nodes" than CHA ([abstract](https://core.ac.uk/works/16976590)).
- **2013, partial programs and JavaScript.** Averroes made library-free analysis practical by generating a placeholder library of about 80 kB in place of the 25 MB JDK, speeding whole-program call graph construction 4.3x to 12x ([Ali and Lhoták, ECOOP 2013](https://plg.uwaterloo.ca/~olhotak/pubs/ecoop13.pdf)). For JavaScript, Feldthaus et al.'s field-based flow analysis is "in principle unsound" but "produces highly accurate call graphs in practice" in "a matter of seconds" ([ICSE 2013](https://2013.icse-conferences.org/content/efficient-construction-approximate-call-graphs-javascript-ide-services.html)).
- **2015 onward, measuring unsoundness.** The soundiness manifesto named the problem; Judge (ISSTA 2019), Sui et al. (ICSE 2020), Total Recall and the Android study (both ISSTA 2024) measured it.

## ***How It Works***
---
*Start with one small program and watch each algorithm's answer, then look at the equations behind each, the precision dial Native Image uses at scale, what breaks soundness, and who consumes the result.*

### Worked Example - One Program, Five Call Graphs

*The same two call sites get three, two, two, two and one target depending on how finely the analysis tracks types.*

```java
interface Shape { double area(); }
final class Circle  implements Shape { public double area() { /* ... */ } }
final class Square  implements Shape { public double area() { /* ... */ } }
final class Hexagon implements Shape { public double area() { /* ... */ } }  // never created

class Main {
    static Shape pick(boolean b) { return b ? new Circle() : new Square(); }
    static Shape unit()          { return new Square(); }

    public static void main(String[] args) {
        Shape s = pick(args.length > 0);
        Shape t = unit();
        s.area();   // site 1
        t.area();   // site 2
    }
}
```

| Algorithm | Site 1 (`s.area()`) | Site 2 (`t.area()`) | Why |
|---|---|---|---|
| CHA | Circle, Square, Hexagon | Circle, Square, Hexagon | All three implement `Shape` |
| RTA | Circle, Square | Circle, Square | `Hexagon` is never instantiated in reachable code, so `Hexagon.area` disappears |
| XTA | Circle, Square | Circle, Square | `main` has one type set, fed by both `pick` and `unit`, so `s` and `t` are not told apart |
| VTA | Circle, Square | **Square** | `t` gets types only from `unit`'s return |
| 0-CFA | Circle, Square | **Square** | Same answer here; differs when objects flow through fields of shared containers |

With VTA or better, site 2 is monomorphic. A compiler can call `Square.area` directly and [[Classic Optimizations|inline]] it; under a closed-world assumption it needs no guard ([[Closed-World AOT Compilation]]), while a JIT in an open world must guard it or register a dependency to [[Deoptimization and Speculation|deoptimize]] on.

The resulting call graph for VTA:

```mermaid
flowchart TD
    main["Main.main"] --> pick["Main.pick"]
    main --> unit["Main.unit"]
    main -->|site 1| ca["Circle.area"]
    main -->|site 1| sa["Square.area"]
    main -->|site 2| sa
    pick --> cc["new Circle"]
    pick --> sc["new Square"]
    unit --> sc
```

*`Hexagon` has no node at all: it is dead code, which a closed-world compiler does not ship.*

### CHA and RTA as Fixed Points

*Both are tiny worklist algorithms. RTA differs from CHA by one extra set, the classes instantiated in reachable code, and it grows together with the reachable methods.*

CHA resolves a call by lookup alone:

$$
\mathit{CHA}(r.f) = \{\, \mathit{lookup}(t, f) \mid t \le \mathit{declType}(r),\ t \text{ concrete} \,\}
$$

*In words: every concrete subtype of the receiver's declared type contributes its implementation of `f`.* Reachability is then just graph search from `main`.

RTA adds the set $I$ of instantiated classes and computes reachable methods $R$ and $I$ together:

$$
(R, I) = \mu (X, Y).\;\Big(\{\mathtt{main}\} \cup \{\, \mathit{lookup}(t, f) \mid m \in X,\ r.f(\ldots) \in m,\ t \in Y,\ t \le \mathit{declType}(r) \,\},\;\; \{\, C \mid m \in X,\ \mathtt{new}\ C \in m \,\}\Big)
$$

*In words: start from `main`; a method becomes reachable when some reachable call site could dispatch to it on a class that some reachable method instantiates. Both sets only grow, so iteration stops.* Bacon's thesis describes the result as "a conservative set of live functions and live classes," and calls RTA "strictly more precise than Class Hierarchy Analysis" ([thesis](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1998/CSD-98-1017.pdf)).

A worklist sketch:

```text
reachable := {main}; live := {}; worklist := [main]
pending := {}                      # call sites waiting for a live class
while worklist not empty:
    m := pop(worklist)
    for each `new C` in m:         # a class becomes live
        if C not in live:
            live += C
            for each pending site r.f with C <= declType(r):
                add_target(lookup(C, f))
    for each virtual call r.f in m:
        pending += (r.f)
        for each C in live with C <= declType(r):
            add_target(lookup(C, f))
    for each static call g in m:
        add_target(g)
```

The `pending` list is the detail that makes RTA on-the-fly: a call site seen early gains new targets later, when a class it can dispatch to becomes live.

### XTA and Friends - Where the Sets Live

*Tip and Palsberg kept RTA's speed profile but gave each method and field its own type set, connected by subset constraints along call and field edges.*

Their variants differ only in where they put sets, with C classes, M methods and F fields ([Tip and Palsberg](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf)):

| Variant | Sets | Shared by |
|---|---|---|
| RTA | 1 | Whole program |
| CTA | C | All methods and fields of a class (not finished in the paper) |
| MTA | C + F | Methods of a class share the class's set; each field has its own |
| FTA | C + M | Fields of a class share; each method has its own |
| XTA | M + F | Each method and each field has its own, no class-level sets |
| 0-CFA | One per expression | Nothing |

The core constraints for XTA (simplified), with $S_m$ the set for method $m$ and $S_f$ the set for field $f$:

$$
\mathtt{new}\ C \in m \Rightarrow C \in S_m \qquad
m \text{ calls } m' \Rightarrow S_m \cap \mathit{params}(m') \subseteq S_{m'},\ \ S_{m'} \cap \mathit{ret}(m') \subseteq S_m
$$

$$
m \text{ writes } f \Rightarrow S_m \cap \mathit{type}(f) \subseteq S_f \qquad
m \text{ reads } f \Rightarrow S_f \subseteq S_m
$$

*In words: types created in a method go into its set; calls pass types that fit the parameter types forward and types that fit the return type back; fields act as shared mailboxes.* On their 12 benchmarks, up to 2,332 classes and about 325,000 lines, XTA reached 0 to 3.0% fewer methods than RTA but removed 0.3% to 29.0% of call edges, and the authors "consider the XTA algorithm the best choice" ([OOPSLA 2000](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf)). The small drop in reachable methods next to the large drop in edges is a recurring pattern: most extra precision goes into devirtualizing calls, not into removing code.

### VTA - The Type Propagation Graph

*VTA gives every variable its own set and propagates types along assignments, so it can tell apart two locals in the same method, which XTA cannot.*

VTA builds a directed *type propagation graph*: one node per variable, field, parameter and return value; one edge per assignment-like flow. Then:

1. Seed: `x = new C` puts $C$ in $\mathit{types}(x)$.
2. Propagate: for each edge $a \to b$, $\mathit{types}(a) \subseteq \mathit{types}(b)$.
3. Resolve: at `r.f()`, the targets are $\mathit{lookup}(t, f)$ for each $t \in \mathit{types}(r)$.

The call edges that wire parameters and returns come from an initial call graph, so VTA refines a graph rather than building one from nothing. Go's implementation describes this directly: it builds a "global type propagation graph," propagates "types and function literals" through it, labels each node with "a conservative overapproximation" of what it may hold, and `CallGraph(funcs, initial)` uses the initial graph "to establish interprocedural type flow," building a CHA graph if none is given. It handles Go's function literals as nodes too, so the same machinery resolves calls through closures ([vta package docs](https://pkg.go.dev/golang.org/x/tools/go/callgraph/vta)). Its soundness claim is honest: sound "modulo use of reflection and unsafe," provided the initial call graph is sound.

### Points-To and On-the-Fly Call Graphs

*A full points-to analysis tracks abstract objects instead of types and builds the call graph as part of the same fixed point. It is the precise end of the trade, and its details live in the pointer-analysis note.*

Andersen-style inclusion constraints, their solvers and the sensitivity knobs are in [[Pointer and Alias Analysis]]; Datalog encodings (Doop, Soufflé) in [[Datalog-Based Program Analysis]]; the functional-language family (0-CFA, k-CFA, m-CFA) in [[Control-Flow Analysis for Higher-Order Programs]]. For call graphs the point is:

- **Abstract objects, not just types.** Two `ArrayList`s holding different element classes stay apart if they were allocated at different sites, so calls on their elements resolve more precisely.
- **Context sensitivity separates callers.** A helper called from two places no longer merges their arguments, at the cost of cloning nodes.
- **Same fixed point.** Discovering a new receiver object adds call edges, which add new parameter flows, which add objects elsewhere. Native Image's analysis is this shape, simplified to types: "context-insensitive, flow-insensitive for fields, and flow-sensitive for local variables" (see [[Closed-World AOT Compilation]]).

### Saturation - A Precision Dial

*Saturation keeps precise per-variable type sets where they are small and gives up on them where they grow large, so the analysis behaves like points-to where it pays and like RTA where it does not.*

Native Image's PLDI 2024 change: when a type state exceeds a threshold (1024), the analysis stops tracking it and uses the declared type instead, as RTA would. On its largest benchmark analysis time fell from over 9 minutes to 100 s; on Spring PetClinic from 160 s to 67 s while the number of remaining type checks rose only from about 100 k to 102 k ([Wimmer et al., PLDI 2024](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf)). The intuition: a receiver that can already be one of a thousand types is not going to be devirtualized, so tracking it precisely is wasted work.

Two related points from the same research line:

- **RTA as a fallback mode.** Swapping the points-to analysis for a parallel, incremental RTA cut PetClinic analysis time 64% with binaries 15% larger ([Kozák et al., MPLR 2023](https://ar5iv.labs.arxiv.org/html/2308.16566)). Here the cost of the coarser call graph is measured in shipped bytes.
- **Predicates as extra precision.** SkipFlow tracks primitive constants and branch conditions, so a branch that is never taken contributes no types or call edges; reachable methods fell about 9% on average ([Kozák et al., CGO 2025](https://arxiv.org/pdf/2501.19150)).

### The Open World - Libraries, Reflection, Native Code

*Everything above assumes the analysis sees all code and all calls are visible as call instructions. Real programs violate both, and the studies that measure it find the gap is large and mostly comes from a few features.*

**Libraries and partial programs.** Analyzing the JDK along with every application is the main cost. Averroes encodes the *separate compilation assumption* (library code was compiled without seeing the application, so it can only call back through overridable methods it knows about) as a generated placeholder library. Since it assumes any library behavior, including reflection, it stays sound for the application while running 4.3x to 12x faster and using 8.4x to 13x less memory ([Ali and Lhoták, ECOOP 2013](https://plg.uwaterloo.ca/~olhotak/pubs/ecoop13.pdf)).

**What the measurements say.**

| Study | Setting | Finding |
|---|---|---|
| Judge ([Reif et al., ISSTA 2019](https://conf.researchr.org/details/issta-2019/issta-2019-Technical-Papers/24/Judge-Identifying-Understanding-and-Evaluating-Sources-of-Unsoundness-in-Call-Grap)) | Test suite of Java features against Soot, WALA, Doop, OPAL | Soundness-relevant features are common in modern bytecode; support varies so much that comparing the "same" algorithm (e.g. RTA) across frameworks can mislead |
| Sui, Dietrich, Tahir, Fourtounis ([ICSE 2020](https://2020.icse-conferences.org/details/icse-2020-papers/47/On-the-Recall-of-Static-Call-Graph-Construction-in-Practice)) | Real Java programs vs runtime traces | Median recall 0.884; 0.935 with state-of-the-art dynamic-feature support, with "a hefty performance penalty"; main misses are objects created or accessed through native methods and JVM-initiated calls with no call site, not reflective calls |
| Total Recall ([Helm et al., ISSTA 2024](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf)) | 8 implementations in OPAL, Soot, WALA, Doop on 4 programs, vs fuzzed and recorded runs | Batik call-edge recall: OPAL CHA 93.1%, WALA CHA 85.5%, Soot CHA 81.1%, OPAL 0-CFA 58.2%, Doop 0-CFA 30.0%; Xerces is created reflectively, so no 0-CFA tool built a non-empty graph; "CG size is not a reliable predictor of CG precision nor recall" |
| Android ([Samhi, Just, Bissyandé, Ernst, Klein, ISSTA 2024](https://arxiv.org/pdf/2407.07804)) | 13 tools, 25 configurations | Missed 61% of executed methods on average; even CHA-based tools miss about 40%; 34.5% of entry points missed, the root of 20.3% of missed methods directly and the rest transitively |

Read these numbers carefully: recall is measured against recorded executions, which under-approximate the truth, so true recall is lower still ([Helm et al.](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf)). And notice the inversion: in these studies, the coarse CHA often has *higher* recall than the precise 0-CFA, because CHA does not depend on seeing the allocation that a reflective or native call hides.

**The main sources of missed edges:**

- **Reflection and string-named classes** (`Class.forName(System.getProperty(...))`). Closed-world compilers ask for metadata instead (see [[Closed-World AOT Compilation]]); the static, dynamic and declared approaches are in [[Reflection in Static Analysis]].
- **Native code and the runtime itself** creating objects or calling back (JNI, finalizers, static initializers, thread starts).
- **Framework entry points and callbacks**: Android lifecycle methods, dependency-injection containers, plugin systems. If the analysis does not know where execution starts, nothing downstream is reached.
- **Dynamic loading**, which by definition adds code after the analysis ran.

### Dynamic Languages - Field-Based and Approximate

*In JavaScript and Python every property access can be a call through a computed name, so the precise algorithms do not scale. Practical tools approximate aggressively and then patch recall back in.*

- **Field-based flow (JavaScript, ACG).** Treat all properties named `p` as one abstract location regardless of object. Unsound in principle, accurate in practice and fast enough for IDEs ([Feldthaus et al., ICSE 2013](https://2013.icse-conferences.org/content/efficient-construction-approximate-call-graphs-javascript-ide-services.html)). A 2024 comparison of five JavaScript tools on hand-checked SunSpider edges found ACG at 99% precision and 91% (relative) recall, and that combining ACG with TAJS reached 98% precision and 99% recall ([Antal et al., arXiv 2024](https://arxiv.org/html/2405.07206v1)).
- **Namespace-based assignment graphs (Python, PyCG).** Keep attribute flows separated by the namespace that defines them to avoid field-based false positives; 99.2% precision, 69.9% recall, 0.38 s per 1k lines on average ([Salis et al., ICSE 2021](https://ar5iv.labs.arxiv.org/html/2103.00587)).
- **Approximate interpretation (JavaScript, Jelly).** Run parts of the program concretely during analysis to discover hard dynamic flows, then feed them to the static analysis. Average recall on 36 projects rose from 75.9% to 88.1% with "a negligible reduction in precision" and 55.1% more call edges ([Laursen, Xu and Møller, PLDI 2024](https://pldi24.sigplan.org/details/pldi-2024-papers/48/Reducing-Static-Analysis-Unsoundness-with-Approximate-Interpretation)).

### How Compilers Use the Graph

*Compilers want the call graph mainly for an order to process functions in and for devirtualization. Their call graphs are deliberately conservative about everything outside the module.*

- **Bottom-up order over SCCs.** LLVM's new pass manager runs a CGSCC layer that walks strongly connected components of the call graph bottom-up, so the inliner sees callees already simplified ([[LLVM]], [[Compiler Pipeline]], [[Classic Optimizations]]).
- **Reference edges.** LLVM's `LazyCallGraph` "is *not* a traditional call graph": besides call edges it keeps reference edges wherever "any instruction (transitively through its operands) references a function," because optimization may turn a reference into a direct call. Its outer components (RefSCCs) are the unit where graph mutation happens, and "no function definitions are scanned until their nodes in the graph are requested" ([LazyCallGraph.h](https://llvm.org/doxygen/LazyCallGraph_8h_source.html)).
- **The external node.** LLVM's older `CallGraph` models the unknown outside world with one external node: functions that are externally visible or address-taken get edges *from* it, and functions with indirect calls or calls to external functions get edges *to* a "calls external" node ([CallGraph.h](https://llvm.org/docs/doxygen/CallGraph_8h_source.html)). That is CHA-free, function-pointer-blind soundness by assumption: anything unknown can call anything escaped.
- **Whole-program devirtualization.** With [[Linking and LTO|LTO]] or a closed world, CHA or RTA over the full class hierarchy finds single-implementation virtual calls; the dispatch mechanisms themselves are in [[Virtual and Interface Dispatch]].
- **Layout.** Profile-weighted call graphs drive function ordering in the linker ([[Code Layout]]).

### How Tools and IDEs Use the Graph

*Outside compilers, call graphs answer human questions: who calls this, is this reachable, what breaks if I change it. Those tools pick speed and recall over precision.*

- **Vulnerability reachability.** Go's `govulncheck` builds `cha.CallGraph(prog)`, slices it forward from the entry functions, refines with `vta.CallGraph`, then repeats once more "using the produced VTA call graph as the base graph" ([vulncheck/utils.go, v1.7.0](https://go.googlesource.com/vuln/+/v1.7.0/internal/vulncheck/utils.go)). A vulnerable library function is reported only if reachable, which cuts false alarms from merely importing a package. Jelly offers the same "vulnerability exposure analysis" for Node.js ([Jelly README](https://www.github.com/cs-au-dk/jelly)). See [[Vulnerability Reachability Analysis]] for the full pipeline, verdict formats and false-negative sources.
- **Call hierarchy in editors.** LSP 3.16 added call hierarchy (see [[Language Servers and IDE Tooling]]); gopls, for example, implements `PrepareCallHierarchy`, `IncomingCalls` and `OutgoingCalls` ([call_hierarchy.go](https://go.googlesource.com/tools/+/bf70295789942e4b20ca70a8cd2fe1f3ca2a70bd/gopls/internal/server/call_hierarchy.go)).
- **[[Taint Analysis|Taint and security analysis]], impact analysis, binary analysis.** Each needs call edges first; for binaries, recovering targets of indirect jumps is part of [[Binary Lifting and Decompilation]].

## ***Where It Is Now***
---
*As of December 2026, CHA and RTA are still the workhorses in production tools, VTA-style refinement is the practical middle in Go, precision dials like saturation run at industrial scale in GraalVM, and research energy is on recall: measuring it, and recovering it with partial execution.*

- **GraalVM Native Image.** The points-to analysis behind every native executable uses saturation and SkipFlow, with RTA as a faster option; see [[Closed-World AOT Compilation]] for the build loop and release history.
- **Go.** The `x/tools/go/callgraph` family ships static, CHA, RTA and VTA builders; the VTA package is still marked experimental and requires SSA built with `InstantiateGenerics` ([vta docs](https://pkg.go.dev/golang.org/x/tools/go/callgraph/vta)). `govulncheck` v1.7.0 uses CHA followed by two VTA refinements ([source](https://go.googlesource.com/vuln/+/v1.7.0/internal/vulncheck/utils.go)).
- **JavaScript and TypeScript.** Jelly (copyright 2023 to 2026) combines a flow-insensitive points-to analysis with approximate interpretation and indirection bounding (Chakraborty et al., ECOOP 2024), and can record dynamic call graphs through NodeProf to measure its own recall ([Jelly README](https://www.github.com/cs-au-dk/jelly)).
- **Java research frameworks.** Soot, WALA, Doop and OPAL remain the reference implementations, and the 2024 Total Recall study shows their "same" algorithms still disagree, with recall from 30% to 93% on one program ([Helm et al.](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf)).
- **LLVM.** The new pass manager's `LazyCallGraph` with call and reference edges is the call graph that drives the CGSCC inliner pipeline ([LazyCallGraph.h, LLVM 24.0.0git](https://llvm.org/doxygen/LazyCallGraph_8h_source.html)).
- **LLMs.** Static tools still "consistently outperform LLMs" on call-graph construction: PyCG 84.9% completeness versus the best LLM's 60.3% on Python micro-benchmarks, Jelly 67.4% soundness versus 42.8% on JavaScript ([Venkatesh et al.](https://arxiv.org/pdf/2410.00603); also in [[Control-Flow Analysis for Higher-Order Programs]]).

## ***Trade-offs & Open Problems***
---
*Every call graph trades four things against each other: precision, recall, analysis cost and how much of the program you must see. The open problems are mostly about recall and about the boundary between analyzed and unanalyzed code.*

| Choose | When | Avoid when |
|---|---|---|
| CHA | Fast, high recall, no data flow; editors, first pass for refinement | You need devirtualization or small binaries |
| RTA | Whole program available, cheap dead-code removal | Large frameworks instantiate almost every class anyway |
| XTA / VTA | Middle ground; refine a CHA graph for tools | Heavy flow through generic containers that merge everything |
| Points-to (0-CFA, Andersen) | Closed-world AOT, precise security analysis | Reflection-heavy code: it can lose whole subgraphs |
| Context-sensitive points-to | Precision-critical analyses on bounded code | Large programs without a scalability plan |
| Field-based / approximate | Dynamic languages, IDE responsiveness | You need a guarantee rather than a good answer |

Open problems:

- **Precision versus recall is not one axis.** More precise algorithms often miss *more* real edges when reflection or native code hides allocations, so "more precise" can mean "less sound" in practice ([Helm et al.](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf), [Sui et al.](https://2020.icse-conferences.org/details/icse-2020-papers/47/On-the-Recall-of-Static-Call-Graph-Construction-in-Practice)).
- **Entry points.** For frameworks and Android apps, knowing where execution starts is the biggest single gap ([Samhi et al.](https://arxiv.org/pdf/2407.07804)). Models of every framework's callbacks are hand-written and go stale.
- **Evaluation is hard.** Recall needs dynamic ground truth, which under-approximates; precision needs manual checking. Comparing tools by graph size is misleading ([Helm et al.](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf)).
- **Scale and incrementality.** Whole-program call graphs for large Java apps take minutes; editors need milliseconds. Saturation, RTA fallbacks and placeholder libraries are partial answers; [[Incremental Computation|incremental]] and [[Incremental Datalog and Differential Dataflow|incremental Datalog]] approaches are another.
- **Mixed static and dynamic.** Approximate interpretation, recorded reflection metadata, and profile-guided call graphs all use runtime facts to fill static gaps; how to keep the result trustworthy when the runs did not cover everything is open.

## ***Resources***
---
*Read Bacon and Sweeney for the clearest early statement of CHA and RTA, Tip and Palsberg for the middle of the ladder, then the soundiness manifesto and the 2020 and 2024 recall studies for how the algorithms behave on real code.*

**Foundational papers**
- [Optimization of Object-Oriented Programs Using Static Class Hierarchy Analysis](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html) (Dean, Grove, Chambers, ECOOP 1995).
- [Fast Static Analysis of C++ Virtual Function Calls](https://scispace.com/pdf/fast-static-analysis-of-c-virtual-function-calls-2oo7jfii5t.pdf) (Bacon and Sweeney, OOPSLA 1996), and [Bacon's thesis](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1998/CSD-98-1017.pdf) (1997).
- [Call Graph Construction in Object-Oriented Languages](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/call-graph.html) (Grove, DeFouw, Dean, Chambers, OOPSLA 1997).
- [Scalable Propagation-Based Call Graph Construction Algorithms](https://se421-fall2018.github.io/resources/readings/oopsla00.pdf) (Tip and Palsberg, OOPSLA 2000).
- [Practical Virtual Method Call Resolution for Java](https://core.ac.uk/works/16976590) (Sundaresan et al., OOPSLA 2000).
- [Averroes: Whole-Program Analysis without the Whole Program](https://plg.uwaterloo.ca/~olhotak/pubs/ecoop13.pdf) (Ali and Lhoták, ECOOP 2013).

**Soundness and evaluation**
- [In Defense of Soundiness: A Manifesto](https://www.doc.ic.ac.uk/~livshits/papers/pdf/cacm15.pdf) (Livshits et al., CACM 2015).
- [Judge](https://conf.researchr.org/details/issta-2019/issta-2019-Technical-Papers/24/Judge-Identifying-Understanding-and-Evaluating-Sources-of-Unsoundness-in-Call-Grap) (Reif et al., ISSTA 2019).
- [On the Recall of Static Call Graph Construction in Practice](https://2020.icse-conferences.org/details/icse-2020-papers/47/On-the-Recall-of-Static-Call-Graph-Construction-in-Practice) (Sui et al., ICSE 2020).
- [Total Recall? How Good Are Static Call Graphs Really?](https://sse.cs.tu-dortmund.de/storages/sse-cs/r/Publications/Preprints/dyncg-issta-2024.pdf) (Helm et al., ISSTA 2024).
- [Call Graph Soundness in Android Static Analysis](https://arxiv.org/pdf/2407.07804) (Samhi et al., ISSTA 2024).

**Dynamic languages**
- [Efficient Construction of Approximate Call Graphs for JavaScript IDE Services](https://2013.icse-conferences.org/content/efficient-construction-approximate-call-graphs-javascript-ide-services.html) (Feldthaus et al., ICSE 2013).
- [PyCG: Practical Call Graph Generation in Python](https://ar5iv.labs.arxiv.org/html/2103.00587) (Salis et al., ICSE 2021).
- [Static JavaScript Call Graphs: a Comparative Study](https://arxiv.org/html/2405.07206v1) (Antal et al., 2024).
- [Reducing Static Analysis Unsoundness with Approximate Interpretation](https://pldi24.sigplan.org/details/pldi-2024-papers/48/Reducing-Static-Analysis-Unsoundness-with-Approximate-Interpretation) (Laursen, Xu, Møller, PLDI 2024) and the [Jelly](https://www.github.com/cs-au-dk/jelly) analyzer.
- [An Empirical Study of LLMs for Type and Call Graph Analysis in Python and JavaScript](https://arxiv.org/pdf/2410.00603) (Venkatesh et al.).

**Production implementations**
- [Go `callgraph/vta`](https://pkg.go.dev/golang.org/x/tools/go/callgraph/vta) and [govulncheck's call graph builder](https://go.googlesource.com/vuln/+/v1.7.0/internal/vulncheck/utils.go).
- [LLVM `LazyCallGraph.h`](https://llvm.org/doxygen/LazyCallGraph_8h_source.html) and [`CallGraph.h`](https://llvm.org/docs/doxygen/CallGraph_8h_source.html).
- GraalVM Native Image analysis: [Saturation, PLDI 2024](https://www.fit.vut.cz/research/publication-file/c189291/303462/3656417.pdf), [RTA vs PTA, MPLR 2023](https://ar5iv.labs.arxiv.org/html/2308.16566), [SkipFlow, CGO 2025](https://arxiv.org/pdf/2501.19150).
- [gopls call hierarchy handlers](https://go.googlesource.com/tools/+/bf70295789942e4b20ca70a8cd2fe1f3ca2a70bd/gopls/internal/server/call_hierarchy.go).

## ***Related Notes***
---
*Call graphs sit under every interprocedural analysis and every whole-program optimization; these notes cover the analyses that feed them and the systems that consume them.*

- [[Pointer and Alias Analysis]] — The points-to analyses at the precise end of the ladder.
- [[Control-Flow Analysis for Higher-Order Programs]] — The same problem for closures: 0-CFA, k-CFA and their descendants.
- [[Datalog-Based Program Analysis]] — Doop-style call graphs and points-to written as rules.
- [[Dataflow Analysis]] — The monotone fixed points every on-the-fly algorithm is.
- [[Closed-World AOT Compilation]] — Native Image's reachability analysis, saturation and SkipFlow in production.
- [[Virtual and Interface Dispatch]] — Vtables, itables and the devirtualization a precise call graph enables.
- [[Deoptimization and Speculation]] — How JITs use class-hierarchy facts they cannot prove forever.
- [[Escape Analysis]] — An interprocedural analysis that walks call edges with summaries.
- [[Classic Optimizations]] — Inlining, the main consumer of resolved call edges.
- [[LLVM]] — The CGSCC pass manager and `LazyCallGraph`.
- [[Compiler Pipeline]] — Where call-graph-ordered passes sit in LLVM and GCC.
- [[Linking and LTO]] — Whole-program devirtualization and dead-code stripping at link time.
- [[Code Layout]] — Weighted call graphs for function ordering.
- [[Monomorphization]] — The reachability walk over generic instances, a close cousin of RTA.
- [[Language Servers and IDE Tooling]] — Call hierarchy in editors.
- [[Vulnerability Reachability Analysis]] — Call graphs aimed at "can my program reach this vulnerable dependency function?"
- [[Binary Lifting and Decompilation]] — Recovering call targets when there is no source.
- [[Incremental Datalog and Differential Dataflow]] — Keeping analysis results current as code changes.
- [[Incremental Computation]] — The general theory behind incremental analysis.
- [[Reflection in Static Analysis]] — String-named classes and methods: the biggest open-world gap, and how analyses and compilers close it.
- [[Taint Analysis]] — The security analysis that most often consumes call graphs: source-to-sink paths across calls.
- [[Inlining]] — The bottom-up SCC walk over this graph that LLVM's inliner performs.
- [[OpenMP Compilation]] — Callback metadata that gives runtime calls like `__kmpc_fork_call` a real edge to the outlined function.
- [[Static Stack Usage Analysis]] — Worst-case stack as a longest path over the call graph, and what indirect calls and recursion do to it.
