---
tags:
  - compilers
  - foundations
  - program-analysis
  - taint-analysis
  - security
  - dataflow
  - ifds
  - static-analysis
status: complete
sources:
  - https://www.cs.cornell.edu/courses/cs711/2005fa/papers/rhs-popl95.pdf
  - https://research.cs.wisc.edu/wpis/abstracts/popl95.abs.html
  - https://core.ac.uk/display/102714518
  - https://orbilu.uni.lu/bitstream/10993/20223/1/far+14flowdroid.pdf
  - https://github.com/secure-software-engineering/FlowDroid/releases
  - https://www.doc.ic.ac.uk/~livshits/papers/pdf/usenixsec05.pdf
  - https://courses.cs.duke.edu/spring15/cps210/readings/ifc-denning76.pdf
  - https://perldoc.perl.org/perlsec
  - https://en.wikipedia.org/wiki/Taint_checking
  - https://www.ndss-symposium.org/ndss2005/dynamic-taint-analysis-automatic-detection-analysis-and-signaturegeneration-exploits-commodity/
  - https://css.csail.mit.edu/6.566/2014/readings/taintdroid.pdf
  - https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-java
  - https://codeql.github.com/docs/codeql-language-guides/customizing-library-models-for-java-and-kotlin
  - https://github.blog/changelog/2026-04-21-codeql-now-supports-sanitizers-and-validators-in-models-as-data/
  - https://docs.semgrep.dev/writing-rules/data-flow/taint-mode/overview
  - https://semgrep.dev/blog/2021/taint-mode-is-now-in-beta
  - https://semgrep.dev/blog/2026/how-we-cut-semgreps-taint-analysis-time-by-75-percent
  - https://semgrep.dev/blog/2026/semgrep-mandoline-program-analysis-for-agents/
  - https://engineering.fb.com/2020/08/07/security/pysa/
  - https://engineering.fb.com/2025/02/18/security/protecting-user-data-through-source-code-analysis/
  - https://mingwen-cs.github.io/paper/ICSE-Ecosystem-Checked.pdf
  - https://arxiv.org/html/2405.17238v3
  - https://xinyi-hou.github.io/files/icse26taintp2x.pdf
  - https://arxiv.org/html/2610.03014
created: 2026-12-10
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sources, Sinks, Sanitizers, Propagators|Sources, Sinks, Sanitizers, Propagators]]
    - [[#Taint as a Dataflow Problem|Taint as a Dataflow Problem]]
    - [[#Explicit Flows Only - Where Taint Stops and IFC Begins|Explicit Flows Only - Where Taint Stops and IFC Begins]]
    - [[#Static vs Dynamic Taint|Static vs Dynamic Taint]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - One Servlet, Step by Step|Worked Example - One Servlet, Step by Step]]
    - [[#Interprocedural Taint - IFDS as Graph Reachability|Interprocedural Taint - IFDS as Graph Reachability]]
    - [[#Fields, Aliases and Access Paths|Fields, Aliases and Access Paths]]
    - [[#The Specification Problem - Who Writes the Sources and Sinks|The Specification Problem - Who Writes the Sources and Sinks]]
    - [[#Three Engines - FlowDroid, CodeQL, Semgrep|Three Engines - FlowDroid, CodeQL, Semgrep]]
    - [[#From Reachable to Exploitable|From Reachable to Exploitable]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Taint analysis asks one question: can data from an untrusted place (a source) reach a dangerous operation (a sink) without passing through a cleaning step (a sanitizer)? It is the workhorse behind most static security scanners, and statically it is an interprocedural [[Dataflow Analysis]] that is usually solved as graph reachability.*

- **The model.** Mark *sources* (`request.getParameter`, environment variables, an LLM's output), *sinks* (`executeQuery`, `exec`, `eval`, a file path) and *sanitizers* (escaping, validation, parameter binding). Report every source-to-sink path that skips a sanitizer.
- **The algorithm.** Most precise static engines reduce it to IFDS: one graph node per (program point, tainted variable) pair, with calls and returns matched like parentheses so only realizable paths count. Reps, Horwitz and Sagiv solve that in $O(ED^3)$ time ([POPL 1995](https://www.cs.cornell.edu/courses/cs711/2005fa/papers/rhs-popl95.pdf)).
- **The hard parts are not the algorithm.** They are aliasing (FlowDroid adds an on-demand backward alias search), fields (access paths cut at length 5 by default in both FlowDroid and CodeQL), library models, reflection, and above all writing correct source, sink and sanitizer lists.
- **The tools.** FlowDroid for Android (PLDI 2014: 93% recall, 86% precision on DroidBench), CodeQL's `TaintTracking::Global` with models-as-data, Semgrep's `mode: taint` rules, Meta's Pysa and Zoncolan.
- **Where it is (December 2026).** CodeQL can declare sanitizers and validators as data since 2.25.2 (April 2026); Semgrep merged its two taint passes for up to 75% faster full scans (June 2026); LLMs now infer the specifications (IRIS, ICLR 2025) and LLM output is itself a source (TaintP2X, ICSE 2026).
- **Its place.** It sits between [[Vulnerability Reachability Analysis]] ("is the vulnerable function called?") and full [[Information-Flow Control]] ("can secret data influence public output in any way?").

## ***The Problem***
---
*Injection bugs (SQL, command, path, XSS) are all the same shape: outside data flows into an interpreter. Finding them by hand means following every value across every function, which no reviewer can do for a million-line codebase.*

The classic bug looks harmless line by line:

```java
String id = req.getParameter("id");
String q  = "SELECT * FROM users WHERE id = " + id;
stmt.executeQuery(q);
```

No line is wrong on its own. The bug is a *path*: a value the attacker controls reaches a call that interprets its argument as code. Real code splits that path across helpers, fields, collections, callbacks and libraries, so the three lines might be fifty frames apart.

That gives taint analysis four jobs:

| Job | Why it is hard |
|---|---|
| **Follow values across calls** | A helper called from 200 sites must not mix the tainted callers with the clean ones |
| **Follow values through the heap** | `a.f = input; ... sink(b.f)` is a leak only if `a` and `b` can be the same object ([[Pointer and Alias Analysis]]) |
| **Know what library code does** | `StringBuilder.append`, `Map.put`, `String.format` carry taint; their source is often unavailable or too big to analyze |
| **Know what "dangerous" and "clean" mean** | Every framework has its own sources, sinks and escaping functions, and they change every release |

Pure [[Vulnerability Reachability Analysis]] answers only the first question for one target function. Taint adds data: not "is `executeQuery` called?" but "does attacker data reach its first argument?"

## ***Foundations***
---
*Four words and one equation carry most of the field: sources generate taint, propagators move it, sanitizers kill it, sinks check it, and the set of tainted values at each point is the solution of a gen/kill dataflow problem.*

### Sources, Sinks, Sanitizers, Propagators

*These are the inputs to any taint engine; the vocabulary is almost identical across Semgrep, CodeQL and FlowDroid.*

| Role | Meaning | Examples |
|---|---|---|
| **Source** | Where untrusted (or secret) data enters | HTTP parameters, cookies, `argv`, environment, file reads; on Android, device ID or location |
| **Sink** | Where that data becomes dangerous | SQL execution, `Runtime.exec`, `eval`, file open, HTML output; on Android, network send or SMS |
| **Sanitizer** (barrier) | An operation whose output is safe even from tainted input | HTML escaping, `Integer.parseInt`, a prepared-statement parameter |
| **Validator** (barrier guard) | A check that makes data safe *on one branch* | `if (isSafePath(p)) open(p);` |
| **Propagator** (taint step, summary) | A call that moves taint from an input to an output | `sb.append(x)` taints `sb`; `strcpy(dst, src)` taints `dst` |

Two flavours of flow step matter. CodeQL's docs separate *value-preserving* steps (assignment passes the same value on) from *taint* steps, which change the value but keep it attacker-influenced: if `x` is tainted, so is `y` in `String y = "Hello " + x;` ([CodeQL Java data flow guide](https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-java)). Data flow tracks the first kind; taint tracking adds the second.

Security scanners call the cleaning step a *sanitizer*. That is unrelated to compiler [[Sanitizers]] like ASan; the nearest link is that MemorySanitizer propagates "uninitialized" shadow bits exactly the way a dynamic taint tracker propagates taint bits.

### Taint as a Dataflow Problem

*Within one function, taint is a forward "may" analysis with union at merges, the same shape as reaching definitions.*

Let $T_{in}(n)$ be the set of tainted variables before statement $n$. Then

$$
T_{out}(n) = \big(T_{in}(n) \setminus \mathit{kill}(n)\big) \cup \mathit{gen}(n, T_{in}(n)),
\qquad
T_{in}(n) = \bigcup_{p \in \mathit{pred}(n)} T_{out}(p)
$$

*In plain English: after a statement, a variable is tainted if it was tainted before and the statement did not overwrite it with something clean, or if the statement just computed it from a source or from something tainted. At a join, anything tainted on any incoming path counts.*

Typical transfer functions:

| Statement | kill | gen |
|---|---|---|
| `x = source()` | $\{x\}$ | $\{x\}$ |
| `x = y + z` | $\{x\}$ | $\{x\}$ if $y \in T$ or $z \in T$ |
| `x = sanitize(y)` | $\{x\}$ | $\emptyset$ |
| `x = 42` | $\{x\}$ | $\emptyset$ |
| `sink(x)` | none | none; report if $x \in T$ |

Every one of these functions *distributes over union*: $f(A \cup B) = f(A) \cup f(B)$. Whether `x` becomes tainted depends on each incoming fact separately. That property is what lets the interprocedural version become plain graph reachability.

### Explicit Flows Only - Where Taint Stops and IFC Begins

*Taint analysis tracks data dependencies; it deliberately ignores most information that leaks through control flow. That is the line between taint and full [[Information-Flow Control]].*

```java
boolean b = secret;
int x = 0;
if (b) x = 1;     // no data copied from b to x
leak(x);          // yet x reveals b exactly
```

There is no assignment from `b` to `x`, so a standard taint engine reports nothing. A security type system in the Denning tradition, which assigns every value a label from a lattice and checks that no high-labelled value influences a low-labelled one, rejects it as an *implicit flow* ([Denning, CACM 1976](https://courses.cs.duke.edu/spring15/cps210/readings/ifc-denning76.pdf)). Tracking implicit flows makes almost everything downstream of a branch on input tainted, which drowns injection scanners in noise, so injection-oriented tools stay with explicit flows. Privacy and secrecy checking needs the stronger guarantee, which is the subject of [[Information-Flow Control]] and of agent planners in [[Capability-Safe Code for AI Agents]].

### Static vs Dynamic Taint

*Dynamic taint attaches a bit to real values at run time and is exact for the runs it sees; static taint reasons about all paths and pays for it with false positives and models.*

| | Dynamic | Static |
|---|---|---|
| **Mechanism** | Shadow a taint bit per value or byte, propagate on every instruction | Solve a dataflow problem over the program text |
| **Sees** | One execution, exactly | All paths, approximately |
| **Misses** | Paths not executed | Flows hidden by reflection, native code or missing models |
| **Cost** | Run-time overhead on every operation | Analysis time; nothing at run time |
| **Examples** | Perl `-T`, TaintCheck, TaintDroid, [[Capability-Safe Code for AI Agents|CaMeL]] | FlowDroid, CodeQL, Semgrep, Pysa |

Perl's taint mode is the oldest user-facing version: under `-T`, command-line arguments, environment variables and all file input are tainted, and tainted data "may not be used directly or indirectly in any command that invokes a sub-shell, nor in any command that modifies files, directories, or processes" ([perlsec](https://perldoc.perl.org/perlsec)). Its only laundering route, regex capture, already shows the sanitizer problem: the docs warn against untainting blindly and recommend matching known-good characters.

## ***How We Got Here***
---
*The idea came from secure-systems theory (1976) and scripting-language practice (1989); the static algorithm came from interprocedural dataflow theory (1995); the tools that ship today came from applying both to web and Android apps (2005 to 2014) and then to whole monorepos.*

```mermaid
timeline
    title Taint analysis lineage
    1976 : Denning - lattice model of secure information flow
    1989 : Perl 3 taints data in setuid scripts
    1994 : Perl 5 adds the -T switch
    1995 : Reps, Horwitz, Sagiv - IFDS via graph reachability
    1996 : IDE - environment transformers on edges
    2005 : Livshits and Lam - static taint for Java web apps (PQL, bddbddb)
         : TaintCheck - dynamic taint on binaries
    2010 : TaintDroid - dynamic taint on Android
    2014 : FlowDroid - IFDS taint for Android
    2020 : Pysa open-sourced by Facebook
    2021 : Semgrep taint mode beta
    2025 : IRIS - LLM-inferred taint specifications
    2026 : TaintP2X, CodeQL barrier models, Semgrep single-pass taint
```

| Year | Step | Why it mattered |
|---|---|---|
| 1976 | Denning's lattice model ([CACM](https://courses.cs.duke.edu/spring15/cps210/readings/ifc-denning76.pdf)) | Labels form a lattice; information may only flow upward. The theory every later "tainted vs clean" bit is a two-point instance of |
| 1989 / 1994 | Perl taint checks in setuid scripts from version 3.0, then the `-T` switch in 5.0 ([Wikipedia summary](https://en.wikipedia.org/wiki/Taint_checking)) | Made "untrusted input must be cleaned before it reaches the shell" a language feature |
| 1995 | IFDS ([Reps, Horwitz, Sagiv, POPL](https://www.cs.cornell.edu/courses/cs711/2005fa/papers/rhs-popl95.pdf)) | Interprocedural, finite, distributive, subset problems solved precisely in polynomial time; taint is one |
| 1996 | IDE ([Sagiv, Reps, Horwitz](https://core.ac.uk/display/102714518)) | Values on edges, not just reachability; used when taint carries extra state |
| 2005 | Livshits and Lam ([USENIX Security](https://www.doc.ic.ac.uk/~livshits/papers/pdf/usenixsec05.pdf)) | Source, sink and derivation descriptors in PQL, compiled to Datalog over a context-sensitive BDD points-to analysis; 29 confirmed errors of 41 reports in 9 J2EE apps |
| 2005 | TaintCheck ([Newsome and Song, NDSS](https://www.ndss-symposium.org/ndss2005/dynamic-taint-analysis-automatic-detection-analysis-and-signaturegeneration-exploits-commodity/)) | Dynamic taint by run-time binary rewriting; reported no false positives on the programs tested |
| 2010 | TaintDroid ([OSDI](https://css.csail.mit.edu/6.566/2014/readings/taintdroid.pdf)) | System-wide dynamic taint on Android at 14% CPU overhead; found 68 potential misuses of private data across 20 of 30 popular apps |
| 2014 | FlowDroid ([PLDI](https://orbilu.uni.lu/bitstream/10993/20223/1/far+14flowdroid.pdf)) | Context-, flow-, field-, object-sensitive and lifecycle-aware IFDS taint for Android; the reference academic engine since |
| 2020 | Pysa ([Facebook engineering](https://engineering.fb.com/2020/08/07/security/pysa/)) | Industrial taint for Python at monorepo scale; caught 44% of the security issues engineers found in Instagram's server code in the first half of 2020 |
| 2021 | Semgrep taint mode ([beta announcement](https://semgrep.dev/blog/2021/taint-mode-is-now-in-beta)) | Taint as a few lines of pattern YAML, readable by application developers |
| 2025 to 2026 | LLM-assisted specs and LLM sources ([IRIS](https://arxiv.org/html/2405.17238v3), [TaintP2X](https://xinyi-hou.github.io/files/icse26taintp2x.pdf)) | The specification bottleneck becomes a model-inference problem, and model output becomes a new kind of untrusted input |

The through-line: the core algorithm has barely changed since 1995. Progress has come from better heap modelling, from library models written as data rather than code, and from making rules cheap enough to write that non-experts write them.

## ***How It Works***
---
*A taint engine is a dataflow solver plus three models: of calls (a [[Call Graph Construction|call graph]]), of the heap (points-to or alias analysis) and of the world (source, sink, sanitizer and summary specifications). Most of the precision, and most of the false alarms, come from the models.*

```mermaid
flowchart LR
    SRC[Source and sink specs<br/>+ library summaries] --> SOLVER
    CG[Call graph] --> SOLVER
    PT[Points-to / alias] --> SOLVER
    IR[Program IR] --> SOLVER[IFDS-style taint solver]
    SOLVER --> PATHS[Source-to-sink paths]
    PATHS --> FILT[Sanitizer and guard filtering]
    FILT --> REP[Findings with traces]
```

### Worked Example - One Servlet, Step by Step

*Track the tainted set line by line, then see what each fix changes.*

```java
void doGet(HttpServletRequest req) throws SQLException {
  String id = req.getParameter("id");                 // 1  source
  String q  = "SELECT * FROM users WHERE id = " + id; // 2  taint step
  Statement st = conn.createStatement();              // 3
  st.executeQuery(q);                                 // 4  sink, argument 0
}
```

| After line | Tainted set $T$ | Why |
|---|---|---|
| 1 | $\{id\}$ | `getParameter` is a source |
| 2 | $\{id, q\}$ | String concatenation is a taint step |
| 3 | $\{id, q\}$ | `st` comes from a clean call |
| 4 | report | $q \in T$ reaches `executeQuery` argument 0 |

Three fixes, three different reasons the finding goes away:

| Fix | Effect on the analysis |
|---|---|
| `long n = Long.parseLong(id);` then build `q` from `n` | `parseLong` is modelled as a sanitizer: its output is a number, so `n` and `q` are clean |
| `PreparedStatement ps = conn.prepareStatement("... id = ?"); ps.setString(1, id);` | `setString` is not a sink: the driver binds the value as data, never as SQL |
| `if (!id.matches("[0-9]+")) return;` | A validator (barrier guard): `id` is clean only on the branch where the check passed |

The third is the hardest for tools: the engine must understand which branch the check guards, and the regex must actually be safe. Perl's docs warn about exactly this, and CodeQL added declarative `barrierGuardModel` entries for it in 2026 (below).

### Interprocedural Taint - IFDS as Graph Reachability

*Because taint transfer functions distribute over union, each fact can be tracked separately, and "is `q` tainted at line 4?" becomes "is there a path from a start node to the node (line 4, `q`)?" in an exploded graph.*

The IFDS construction ([POPL 1995](https://www.cs.cornell.edu/courses/cs711/2005fa/papers/rhs-popl95.pdf)):

1. **Exploded supergraph.** Split every program point $n$ into $|D|+1$ nodes $\langle n, d \rangle$: one per possible fact $d$ (here, a tainted variable) plus a special $\mathbf{0}$ node that stands for "always true". A distributive function needs at most $(|D|+1)^2$ edges.
2. **Edges.** For `x = source()`, an edge $\langle n, \mathbf{0}\rangle \to \langle n', x\rangle$ creates taint from nothing. For `x = y + z`, edges $\langle n, y\rangle \to \langle n', x\rangle$ and $\langle n, z\rangle \to \langle n', x\rangle$. For a sanitizer assigning `x`, no edge leaves $\langle n, x\rangle$. Every other fact gets an identity edge.
3. **Realizable paths.** Call and return edges are labelled like matching parentheses; a path may only return to the call site it came from.

$$
d \in \mathit{MVP}(n) \iff \exists \text{ realizable path } \langle s_{main}, \mathbf{0}\rangle \rightsquigarrow \langle n, d\rangle
$$

*In plain English: variable $d$ may be tainted at point $n$ (over all valid executions) exactly when you can walk from the program's entry to the node for $d$ at $n$ without ever returning to a caller you did not come from* (Theorem 3.8 in the paper).

The *tabulation algorithm* finds these paths with a worklist of **path edges** (from a procedure's entry fact to a fact at some point inside it) and **summary edges** (from a call site's fact to a return site's fact, once the callee has been traversed). Summaries are reused at every call site, which gives $O(ED^3)$ time for general distributive problems and $O(ED)$ for locally separable gen/kill ones.

Why realizability matters, in four lines:

```java
String wrap(String s) { return "'" + s + "'"; }
String a = wrap(req.getParameter("x"));   // tainted caller
String b = wrap("constant");              // clean caller
st.executeQuery("... " + b);              // must NOT be reported
```

A context-insensitive analysis merges both calls: `s` is tainted, so `wrap`'s return is tainted, so `b` is tainted, and the clean query is flagged. IFDS computes a summary edge for `wrap` ("tainted `s` in, tainted return out; nothing in, nothing out") and applies it per call site, so `b` stays clean. [[Dataflow Analysis]] covers IFDS and IDE in general; taint is the application that made them famous.

### Fields, Aliases and Access Paths

*Variables are easy; heap objects are where taint engines spend their effort. The standard representation is an access path cut at a fixed length, plus an alias search when taint is stored to the heap.*

A fact is not just `x` but an **access path** such as `x.f.g`. Unbounded paths make $D$ infinite, so engines cut them: FlowDroid uses a "user-customizable maximal length (5 by default)" ([PLDI 2014](https://orbilu.uni.lu/bitstream/10993/20223/1/far+14flowdroid.pdf)), and CodeQL's global data flow has an `accessPathLimit` that defaults to 5 and can be raised to 10 for Java and Kotlin ([CodeQL docs](https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-java)). Past the limit, `x.f.g.h.i.j` is approximated as "anything under `x.f.g.h.i`", trading precision for termination.

Aliasing breaks pure forward tracking:

```java
A b = a;               // b and a now name the same object
sink(b.f);             // (1) before the taint: must NOT be reported
a.f = source();        // taint stored through a
sink(b.f);             // (2) after: must be reported
```

FlowDroid's answer has three parts:

- **Forward taint solver.** Tracks `a.f` from the store onward.
- **On-demand backward alias solver.** Whenever a tainted value is written to a heap location, it searches backwards for other names of the same object, finds `b`, and injects `b.f` into the forward solver. Both are IFDS problems; *context injection* passes the calling context between them so the hand-off does not create unrealizable paths.
- **Activation statements.** The injected alias `b.f` stays inactive until the forward analysis passes the store that tainted it, so sink (1) is correctly ignored.

Static engines that instead run a whole-program [[Pointer and Alias Analysis]] first, as Livshits and Lam did with a context-sensitive [[Binary Decision Diagrams|BDD]]-based analysis, get aliases for free but pay up front. Their 12 false positives were all in one application and came from default allocation-site naming; a one-line change to the pointer-analysis specification removed them ([USENIX Security 2005](https://www.doc.ic.ac.uk/~livshits/papers/pdf/usenixsec05.pdf)). Containers matter so much that they added special object naming for `HashMap`, `Vector` and `LinkedList`.

### The Specification Problem - Who Writes the Sources and Sinks

*A taint analysis can only find flows between things it was told are sources and sinks, through library calls it has models for. Writing those lists is the field's real bottleneck, and the main place LLMs have entered it.*

Three generations of answer:

1. **Hand-written lists in code.** Livshits and Lam's PQL descriptors; early CodeQL query libraries.
2. **Curated or mined lists as data.** FlowDroid takes sources and sinks from SuSi, which its authors call "by far the most comprehensive one available". CodeQL's *models-as-data* puts library behaviour in YAML tuples, so a model is data rather than a query:

```text
["java.lang", "String", false, "concat", "(String)", "", "Argument[this]", "ReturnValue", "taint", "manual"]
```

   That `summaryModel` row says: taint on the receiver of `String.concat` flows to its return value ([CodeQL customization guide](https://codeql.github.com/docs/codeql-language-guides/customizing-library-models-for-java-and-kotlin)). Sibling predicates are `sourceModel`, `sinkModel`, `neutralModel` (a method with no meaningful flow), and since 2026 `barrierModel` and `barrierGuardModel`. *Threat models* choose which sources count: `remote` (network requests and responses) is on by default; `local` (files, command-line arguments, environment, standard input, database reads) is opt-in, per subcategory.
3. **LLM-inferred lists.** IRIS asks an LLM to label external APIs as sources or sinks for a vulnerability class, feeds the labels to CodeQL, then asks an LLM to filter each reported path. On CWE-Bench-Java (120 real vulnerabilities, projects averaging about 300K lines), CodeQL alone detected 27 and IRIS with GPT-4 detected 55; IRIS's average false discovery rate was 84.82% against CodeQL's 90.03% in the same setup ([IRIS, ICLR 2025](https://arxiv.org/html/2405.17238v3)). Both numbers say the same thing: specifications drive recall, and false alarms remain the norm.

### Three Engines - FlowDroid, CodeQL, Semgrep

*The same model, three very different trade-offs: an academic IFDS engine for Android bytecode, a Datalog-style query language over an extracted database, and pattern rules a developer can write in minutes.*

| | FlowDroid | CodeQL | Semgrep taint mode |
|---|---|---|---|
| **Input** | Android APK / Java bytecode via Soot | Database extracted from a build or source | Source files, no build needed |
| **Rules** | Source/sink lists (SuSi), taint wrappers | QL modules implementing `DataFlow::ConfigSig` | YAML: `mode: taint` with `pattern-sources`, `pattern-sinks`, `pattern-sanitizers`, `pattern-propagators` |
| **Interprocedural** | Yes: IFDS with summaries | Yes: `TaintTracking::Global` | Pro engine only: cross-function, and cross-file with `interfile: true` for a subset of languages |
| **Heap** | Access paths (k = 5) + backward alias IFDS | Access paths (default 5) | Not described in the taint docs |
| **Distinctive** | Dummy `main` emulating the Android lifecycle and callbacks | Library behaviour as models-as-data | Rules readable by app developers; one trace per finding |

**FlowDroid** solves Android's missing `main`: it "constructs a custom dummy main method emulating the lifecycle", letting components and callbacks run in any order, and grows the call graph to a fixed point as callback registrations are discovered. On DroidBench 1.0 (39 apps) it reached 93% recall and 86% precision, against 61% / 81% for Fortify SCA and 50% / 74% for IBM AppScan Source; most of 500 popular Play apps took under a minute ([PLDI 2014](https://orbilu.uni.lu/bitstream/10993/20223/1/far+14flowdroid.pdf)).

**CodeQL** queries declare predicates and the library does the solving. An illustrative sketch (not checked against a current release), using names from the Java data flow guide:

```ql
import java
import semmle.code.java.dataflow.TaintTracking
import semmle.code.java.dataflow.FlowSources

module SqlCfg implements DataFlow::ConfigSig {
  predicate isSource(DataFlow::Node n) { n instanceof RemoteFlowSource }
  predicate isSink(DataFlow::Node n) {
    exists(MethodCall c | c.getMethod().hasName("executeQuery") and n.asExpr() = c.getArgument(0))
  }
}
module SqlFlow = TaintTracking::Global<SqlCfg>;

from DataFlow::Node src, DataFlow::Node sink
where SqlFlow::flow(src, sink)
select sink, "Query built from remote input."
```

`isBarrier` and `isAdditionalFlowStep` are the optional hooks for sanitizers and custom propagators. The docs are frank about cost: global flow "is less precise than local data flow, and the analysis typically requires significantly more time and memory" ([CodeQL docs](https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-java)). CodeQL's evaluator is Datalog-like, which is why it shows up in [[Datalog-Based Program Analysis]] and [[Incremental Datalog and Differential Dataflow]].

**Semgrep** rules look like the code they match. An illustrative rule in the documented syntax (not run against a current release):

```yaml
rules:
  - id: sql-from-request
    mode: taint
    languages: [java]
    severity: ERROR
    message: SQL query built from request data
    pattern-sources:
      - pattern: (HttpServletRequest $R).getParameter(...)
    pattern-sanitizers:
      - pattern: Long.parseLong(...)
    pattern-sinks:
      - pattern: (Statement $S).executeQuery(...)
```

Sources and sanitizers match subexpressions by default (`exact: false`); sinks match only the whole expression (`exact: true`). Custom propagators work only within a function. Semgrep "tracks all possible ways that taint can reach a sink, but it only reports one taint trace" ([Semgrep docs](https://docs.semgrep.dev/writing-rules/data-flow/taint-mode/overview)). Internally, cross-file mode maps calls to definitions with a naming environment and computes *taint signatures*, "a compact encoding of which sources could potentially reach which sinks", per function ([Semgrep engineering, June 2026](https://semgrep.dev/blog/2026/how-we-cut-semgreps-taint-analysis-time-by-75-percent)).

**Pysa** (Python) and **Zoncolan** (Hack) at Meta follow the same recipe with type information from Pyre and iterative summaries; Pysa adds *features*, metadata on flows used to filter results instead of deleting them as sanitizers do ([Pysa post](https://engineering.fb.com/2020/08/07/security/pysa/)). In 2025 Meta described using both for anti-scraping: sources are user-controlled parameters such as a `count`, sinks are where data returns to the user ([Meta, Feb 2025](https://engineering.fb.com/2025/02/18/security/protecting-user-data-through-source-code-analysis/)).

### From Reachable to Exploitable

*Each step up this ladder removes false alarms and costs more analysis: a call path, then attacker data on it, then a feasible path, then a working exploit.*

| Level | Question | Technique | Typical tool |
|---|---|---|---|
| 1. Reachable | Is the vulnerable function called at all? | [[Call Graph Construction|Call graph]] reachability | govulncheck, Dependabot reachability ([[Vulnerability Reachability Analysis]]) |
| 2. Tainted | Does attacker data reach the vulnerable parameter? | Taint analysis | CodeQL, Semgrep, FlowDroid |
| 3. Feasible | Can the guarding conditions on that path all be true? | Path constraints, symbolic execution, SMT | Research tools; constraint collection as in Wu et al. |
| 4. Exploitable | Does a concrete input trigger the bug? | Fuzzing, exploit generation | Fuzzers, LLM agents |

Wu et al.'s Maven study measured the gap between levels 1 and 3. For reachable call-graph paths into vulnerable library functions, they built interprocedural CFGs and extracted branch constraints: only 17.6% of paths had none, meaning "the vulnerable functions can be directly accessed", while 29.5% had more than 10 (the introduction says 27.3%). The constrained values came mostly from method return values (55.1%), then fields (16.4%), parameters (15.4%) and constants (13.1%) ([ICSE 2023](https://mingwen-cs.github.io/paper/ICSE-Ecosystem-Checked.pdf)). They did not run a taint analysis, so they could not say which inputs an attacker controls. That is exactly the gap taint fills: a parameter-sourced constraint matters only if the parameter is tainted. In practice the levels compose: run reachability to prune the search, taint to keep paths where attacker data actually arrives, and spend expensive feasibility checks only on what survives. Advisory metadata that says *which* parameter is dangerous, the subject of [[Vulnerability Databases and VEX]], is what lets level 2 target the right sink.

## ***Where It Is Now***
---
*As of December 2026: the classic engines are being made cheaper and more declarative, specifications are increasingly inferred by LLMs, and LLM applications have become a new source category in their own right.*

- **CodeQL.** Since CodeQL 2.25.2 (changelog April 21, 2026), sanitizers and validators can be declared as data with `barrierModel` ("stops taint flow at the modeled element for a specified query kind") and `barrierGuardModel` ("stops taint flow when a conditional check returns an expected value"), across C/C++, C#, Go, Java/Kotlin, JavaScript/TypeScript, Python, Ruby and Rust ([GitHub changelog](https://github.blog/changelog/2026-04-21-codeql-now-supports-sanitizers-and-validators-in-models-as-data/)). With that, all five roles (source, sink, summary, barrier, guard) can be modelled without writing QL.
- **Semgrep.** Pro Engine 1.158.0 and later replace the old two-pass design (one pass to build taint signatures, a second to use them) with a single pass parallelized on OCaml 5 multicore: "up to 75% speedups on full scans", fleet P95 from 10 minutes to 7.5, and some repositories from 9 hours to 5 h 20 min ([Semgrep, June 5, 2026](https://semgrep.dev/blog/2026/how-we-cut-semgreps-taint-analysis-time-by-75-percent)). The 75% is a best case on large repositories; the fleet-wide P95 gain is about 25%. In November 2026 Semgrep released *Mandoline* as a research preview: call graph, dataflow and taint-path queries exposed to AI agents over CLI, MCP and gRPC, reporting its own uncertainty rather than verdicts (vendor figures: interfile taint in 50 languages, 64x faster than the Pro engine on one 34-repository benchmark) ([Semgrep, Nov 12, 2026](https://semgrep.dev/blog/2026/semgrep-mandoline-program-analysis-for-agents/)).
- **FlowDroid.** Still maintained; as of October 2026 the newest GitHub release was 2.15.1, and 2.15 added a backward data flow analysis and a forward alias analysis alongside the original forward-taint, backward-alias design ([releases](https://github.com/secure-software-engineering/FlowDroid/releases)).
- **LLMs write the specifications.** IRIS (ICLR 2025) doubled CodeQL's detections on CWE-Bench-Java by inferring source and sink specs, and found 4 previously unknown vulnerabilities in the latest versions of 30 Java projects ([IRIS](https://arxiv.org/html/2405.17238v3)).
- **LLM output is a source.** TaintP2X (ICSE 2026) builds on Pysa, treating 97 LLM API and gateway calls as sources and 236 sink implementations (code execution, SQL, file access, SSRF) as sinks, with an LLM pruning step. It detected 27 of 35 known prompt-to-anything injection vulnerabilities, reported 101 taint paths across 75 of 4,772 GitHub projects, and 7 of 40 reported issues were confirmed by maintainers ([TaintP2X](https://xinyi-hou.github.io/files/icse26taintp2x.pdf)). A 2026 preprint, AgentSecGraph, argues that for agents "operation identity alone is insufficient": a sink match needs trust-boundary, guard and privilege context before it means anything ([arXiv 2610.03014](https://arxiv.org/html/2610.03014), not peer reviewed).

## ***Trade-offs & Open Problems***
---
*Taint analysis is easy to state and hard to make both quiet and complete. Almost every limitation traces to one of the three models (calls, heap, world) or to the deliberate choice to ignore implicit flows.*

| Tension | What goes wrong | Current mitigations |
|---|---|---|
| **False positives** | Missing sanitizers and infeasible paths flood reports; CodeQL's average false discovery rate on CWE-Bench-Java was about 90% in IRIS's setup | Barrier and guard models, LLM path filtering, triage features (Pysa) |
| **False negatives** | Reflection, native code, dynamic dispatch and unmodelled libraries drop edges | [[Reflection in Static Analysis|Reflection resolution]], library summaries, models-as-data |
| **Heap precision vs cost** | Access-path limits merge distinct fields; whole-program points-to is expensive | k-limited access paths, on-demand alias search |
| **Sanitizer correctness** | A function named `sanitize` that misses a case is treated as perfect | Few tools check sanitizers; Perl's docs already warned about lax regex laundering |
| **Implicit flows** | Control-flow leaks are invisible to taint | Use [[Information-Flow Control]] where secrecy, not injection, is the property |
| **Scale** | Whole-repository taint runs for hours (Semgrep scans had been pinned near a 12-hour limit) | Summaries, parallel solving, [[Incremental Datalog and Differential Dataflow|incremental analysis]] |
| **Specification drift** | Frameworks add new sources and sinks every release | Shared model packs, LLM inference (with its own error rate) |

Open problems worth watching:

- **Checking the specs themselves.** LLM-inferred sources and sinks raise recall but are unverified claims; nobody yet has a cheap way to validate a spec against a library's actual behaviour.
- **Feasibility at scale.** Wu et al.'s numbers say most reachable paths carry constraints, but combining taint with path-sensitive feasibility checking across whole ecosystems is still research.
- **Agents as programs.** For LLM agents the "sink" is a tool call whose danger depends on its arguments and context, and the "program" is partly natural language. Static taint (TaintP2X), dynamic taint ([[Capability-Safe Code for AI Agents|CaMeL]]) and evidence graphs (AgentSecGraph) are three competing answers.
- **Strings.** Whether a sanitizer actually neutralizes an attack is a question about string contents, which needs [[String Analysis]] rather than a single taint bit.

## ***Resources***
---
*Start with the IFDS and FlowDroid papers for the algorithm, the CodeQL and Semgrep docs for how production tools expose it, and the 2025 to 2026 papers for where LLMs fit.*

**Papers**
- Denning, "A Lattice Model of Secure Information Flow," CACM 1976. <https://courses.cs.duke.edu/spring15/cps210/readings/ifc-denning76.pdf>
- Reps, Horwitz, Sagiv, "Precise Interprocedural Dataflow Analysis via Graph Reachability," POPL 1995. <https://www.cs.cornell.edu/courses/cs711/2005fa/papers/rhs-popl95.pdf> (abstract: <https://research.cs.wisc.edu/wpis/abstracts/popl95.abs.html>)
- Sagiv, Reps, Horwitz, "Precise Interprocedural Dataflow Analysis with Applications to Constant Propagation" (IDE). <https://core.ac.uk/display/102714518>
- Livshits, Lam, "Finding Security Vulnerabilities in Java Applications with Static Analysis," USENIX Security 2005. <https://www.doc.ic.ac.uk/~livshits/papers/pdf/usenixsec05.pdf>
- Newsome, Song, "Dynamic Taint Analysis for Automatic Detection, Analysis, and Signature Generation of Exploits on Commodity Software," NDSS 2005. <https://www.ndss-symposium.org/ndss2005/dynamic-taint-analysis-automatic-detection-analysis-and-signaturegeneration-exploits-commodity/>
- Enck et al., "TaintDroid: An Information-Flow Tracking System for Realtime Privacy Monitoring on Smartphones," OSDI 2010. <https://css.csail.mit.edu/6.566/2014/readings/taintdroid.pdf>
- Arzt et al., "FlowDroid: Precise Context, Flow, Field, Object-sensitive and Lifecycle-aware Taint Analysis for Android Apps," PLDI 2014. <https://orbilu.uni.lu/bitstream/10993/20223/1/far+14flowdroid.pdf>
- Wu et al., "Understanding the Threats of Upstream Vulnerabilities to Downstream Projects in the Maven Ecosystem," ICSE 2023. <https://mingwen-cs.github.io/paper/ICSE-Ecosystem-Checked.pdf>
- Li, Dutta, Naik, "IRIS: LLM-Assisted Static Analysis for Detecting Security Vulnerabilities," ICLR 2025. <https://arxiv.org/html/2405.17238v3>
- He et al., "TaintP2X: Detecting Taint-Style Prompt-to-Anything Injection," ICSE 2026. <https://xinyi-hou.github.io/files/icse26taintp2x.pdf>
- Cui, "Beyond Predefined Sinks: Security-Aware Dependency Analysis for LLM Agents," preprint 2026. <https://arxiv.org/html/2610.03014>

**Docs and posts**
- CodeQL, Analyzing data flow in Java and Kotlin. <https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-java>
- CodeQL, Customizing library models for Java and Kotlin. <https://codeql.github.com/docs/codeql-language-guides/customizing-library-models-for-java-and-kotlin>
- GitHub changelog, "CodeQL now supports sanitizers and validators in models-as-data," April 2026. <https://github.blog/changelog/2026-04-21-codeql-now-supports-sanitizers-and-validators-in-models-as-data/>
- Semgrep, Taint mode overview. <https://docs.semgrep.dev/writing-rules/data-flow/taint-mode/overview>
- Semgrep, "Taint mode is now in beta," 2021. <https://semgrep.dev/blog/2021/taint-mode-is-now-in-beta>
- Semgrep, "How We Cut Semgrep's Taint Analysis Time by 75%," June 2026. <https://semgrep.dev/blog/2026/how-we-cut-semgreps-taint-analysis-time-by-75-percent>
- Semgrep, "Introducing Semgrep Mandoline," November 2026. <https://semgrep.dev/blog/2026/semgrep-mandoline-program-analysis-for-agents/>
- Facebook Engineering, "Pysa: An open source static analysis tool," 2020. <https://engineering.fb.com/2020/08/07/security/pysa/>
- Meta Engineering, "Protecting user data through source code analysis," 2025. <https://engineering.fb.com/2025/02/18/security/protecting-user-data-through-source-code-analysis/>
- FlowDroid releases. <https://github.com/secure-software-engineering/FlowDroid/releases>
- perlsec, Perl security and taint mode. <https://perldoc.perl.org/perlsec>

## ***Related Notes***
---
*Taint analysis is a dataflow problem that leans on call graphs and alias analysis, and it is one rung on the ladder from "vulnerable code exists" to "an attacker can exploit it".*

- [[Dataflow Analysis]] — Gen/kill frameworks, IFDS and IDE in general.
- [[Pointer and Alias Analysis]] — The heap model taint needs for fields and aliases.
- [[Call Graph Construction]] — The call model every interprocedural taint engine starts from.
- [[Reflection in Static Analysis]] — The largest source of missing edges, and of missed leaks.
- [[Vulnerability Reachability Analysis]] — The rung below: is the vulnerable function reachable at all?
- [[Vulnerability Databases and VEX]] — Advisory data naming the vulnerable function and parameter that taint should target.
- [[Information-Flow Control]] — The stronger property: implicit flows, label lattices, noninterference.
- [[Capability-Safe Code for AI Agents]] — Dynamic taint and label propagation in CaMeL-style agent planners.
- [[Datalog-Based Program Analysis]] — Livshits and Lam's PQL and CodeQL's evaluator both reduce taint to rules.
- [[Incremental Datalog and Differential Dataflow]] — Keeping whole-repository taint results fresh on each pull request.
- [[Abstract Interpretation]] — The general theory; a taint bit is a two-point abstract domain.
- [[Binary Decision Diagrams]] — How bddbddb stored the context-sensitive points-to facts Livshits and Lam built on.
- [[String Analysis]] — What it takes to check that a sanitizer really neutralizes an attack.
- [[Sanitizers]] — Compiler run-time checkers; MSan's shadow propagation is dynamic taint by another name.
- [[Language Servers and IDE Tooling]] — Where taint findings and traces are shown to developers.
- [[Relational Verification and Hyperproperties]] — Noninterference as a statement about two runs, and how it is proved.
