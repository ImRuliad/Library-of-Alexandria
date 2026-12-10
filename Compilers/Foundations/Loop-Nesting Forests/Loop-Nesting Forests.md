---
tags:
  - compilers
  - foundations
  - control-flow
  - cfg
  - loops
  - loop-nesting-forest
  - dominators
  - reducibility
  - llvm
  - decompilation
status: complete
sources:
  - https://api.crossref.org/works/10.1016%2FS0022-0000%2874%2980049-8
  - https://compilers.iecc.com/comparch/article/94-01-106
  - https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/toplas2184.pdf
  - https://www.microsoft.com/en-us/research/?p=324440
  - https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers
  - https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf
  - https://bibtex.github.io/SAS-2007-WeiMZC.html
  - https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316
  - https://maskray.me/blog/2026-07-12-irreducible-loops
  - https://llvm.org/docs/LoopTerminology.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html
  - https://cs6340.cc.gatech.edu/LLVM8Doxygen/LoopInfoImpl_8h_source.html
  - https://llvm.org/doxygen/GenericLoopInfoImpl_8h_source.html
  - https://llvm.org/docs/doxygen/GenericCycleImpl_8h_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20211206/986539.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240729/1417904.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260316/1878434.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260316/1879596.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260323/1883423.html
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316171.html
  - https://lists.llvm.org/pipermail/mlir-commits/2026-July/176152.html
  - https://lists.llvm.org/pipermail/mlir-commits/2026-July/176241.html
  - https://gcc.gnu.org/onlinedocs/gccint/Loop-representation.html
  - https://chromium.googlesource.com/external/github.com/kripken/emscripten/+/HEAD/test/third_party/havlak.cpp
  - https://research.google/pubs/loop-recognition-in-cjavagoscala/
  - https://arxiv.org/pdf/2009.05865
  - https://arxiv.org/pdf/2604.13664
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cycles, Entries and Headers|Cycles, Entries and Headers]]
    - [[#One Recipe, Many Forests|One Recipe, Many Forests]]
    - [[#A Worked Example Where the Definitions Disagree|A Worked Example Where the Definitions Disagree]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Natural Loops from Dominators|Natural Loops from Dominators]]
    - [[#Tarjan and Havlak - Reverse Preorder plus Union-Find|Tarjan and Havlak - Reverse Preorder plus Union-Find]]
    - [[#Sreedhar, Gao and Lee - Walking the DJ-Graph|Sreedhar, Gao and Lee - Walking the DJ-Graph]]
    - [[#Wei et al. - One DFS, Header Chains|Wei et al. - One DFS, Header Chains]]
    - [[#Storing the Forest|Storing the Forest]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A loop-nesting forest is the tree (one per outermost loop) that says which blocks of a control-flow graph form loops and how those loops nest. For reducible graphs everybody agrees on the answer; for irreducible graphs there are at least four standard definitions, and which one you pick, and which DFS order you happen to use, changes how many loops you see.*

- **What it is.** Outermost loops are the maximal strongly connected regions of the CFG that contain at least one edge; each loop picks one or more *headers*, and inner loops are found by recursing inside the loop with the header(s) taken out ([LLVM Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html), [MaskRay, Jul 2026](https://maskray.me/blog/2026-07-12-irreducible-loops)).
- **Why it matters.** Every loop pass in [[Loop Optimizations]], loop-depth heuristics in register allocation and code placement, iteration order in [[Dataflow Analysis]] and [[Abstract Interpretation]], and structuring in decompilers ([[Binary Lifting and Decompilation]]) start from this forest.
- **Reducible graphs.** The forest is unique and equals the classic *natural loops* found from dominators and back edges. LLVM's docs: "If the CFG is reducible, the cycles are exactly the natural loops and every cycle has exactly one entry block" ([Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html)).
- **Irreducible graphs.** Steensgaard, Sreedhar-Gao-Lee, Havlak and Ramalingam each define a different forest; on one example from Wei et al. they report two, one, three and one loops ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)). Ramalingam (TOPLAS 2002) gave an axiomatic framework that covers the family ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)).
- **Algorithms.** Tarjan (1974) tests reducibility in near-linear time with DFS plus union-find; Havlak (1997) extends it to build the forest for any CFG; Ramalingam (1999) showed Havlak is quadratic in the worst case and fixed it; Wei, Mao, Zou and Chen (SAS 2007) do it in one DFS with no union-find, 2 to 5 times faster than Havlak-Tarjan on 11,526 real binary CFGs ([Wei et al. abstract](https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316)).
- **LLVM, late 2026.** Two analyses: `LoopInfo` (natural loops only) and `CycleInfo` (Havlak's forest, introduced Dec 2021). On LLVM main both are now built with Wei et al.'s single DFS and stored as contiguous slices of one flat block array ([GenericLoopInfoImpl.h](https://llvm.org/doxygen/GenericLoopInfoImpl_8h_source.html), [GenericCycleImpl.h](https://llvm.org/docs/doxygen/GenericCycleImpl_8h_source.html)).

## ***The Problem***
---
*A compiler sees a function as a soup of basic blocks and branches. Before it can hoist code out of a loop, unroll it, or iterate an analysis "inside-out", it has to rediscover the loops, and for code with `goto`s or optimized jumps the answer is not obvious.*

Source languages have `for` and `while`, but by the time code reaches an optimizer, or a decompiler reading machine code, those keywords are gone. What remains is a directed graph. The compiler must answer:

1. **Which sets of blocks are loops?** Not every cycle-shaped set is a sensible loop: a loop should be a strongly connected region, and nested loops must be nested sets.
2. **Where does each loop begin?** Loop passes need a *header* to hang a preheader off, to count trips from, or to place an OSR entry at.
3. **How do the loops nest?** Unroll-and-jam, interchange, profile estimates ("inner loops run 10x more") and spill-cost weights ("a spill at depth 3 costs more than at depth 1") all need depth.

For structured code the classic textbook answer works: find edges whose target dominates their source and collect each such edge's *natural loop*. But natural loops only see single-entry cycles. A cycle that can be entered at two different blocks (see [[Irreducible Control Flow]]) has no dominating header, so a natural-loop analysis simply does not report it. LLVM's own docs warn: "A cycle in the CFG does not imply there is a loop," and `LoopInfo` "does not contain information about non-loop cycles" ([LLVM Loop Terminology](https://llvm.org/docs/LoopTerminology.html)).

Any client that must see *every* cycle, such as a GPU divergence analysis deciding where threads reconverge, a [[Control-Flow Structurization|structurizer]] emitting `loop` scopes, a fixpoint engine choosing where to widen, or a decompiler choosing where to print `while`, needs a forest that also covers irreducible cycles. That raises a second problem: once there is no dominating header, *there is no canonical choice*, and different reasonable definitions give different forests.

## ***Foundations***
---
*Everything rests on three ideas: strongly connected regions, entries, and the choice of headers. Fix those and the forest falls out by recursion.*

### Cycles, Entries and Headers

*A loop is a strongly connected set of blocks; an entry is a block reachable from outside without passing through the rest of the loop; the header is the entry the analysis chooses to treat as "the top".*

Let $G = (V, E, s)$ be a CFG with entry block $s$.

- **Strongly connected region.** A set $L \subseteq V$ where every block in $L$ can reach every other block of $L$ using only edges inside $L$. A *maximal* one is a strongly connected component (SCC). It counts as a loop only if it has at least one internal edge (so a lone block needs a self edge).
- **Entries.** LLVM defines an entry as a block in the cycle "reachable from the function entry without passing through any other block of that cycle" ([Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html)). Equivalently:

$$
\mathrm{Entries}(L) = \{\, v \in L \mid \exists\, u \notin L,\ (u, v) \in E \,\} \;\cup\; (\{s\} \cap L)
$$

*In plain English: an entry is a block of the loop that has a predecessor outside the loop (or is the function entry itself).*

- **Reducible vs irreducible.** "A cycle is *irreducible* if it has multiple entries and it is *reducible* otherwise" ([Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html)). A single-entry cycle's entry dominates the whole cycle, so it is a natural loop.
- **Header.** For a reducible cycle the header is forced: the one entry. For an irreducible cycle it is a choice. LLVM and Havlak pick "the first node of a cycle to be visited ... with respect to this particular DFS," which is always an entry ([Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html)). Steensgaard instead makes *every* entry a header ([Zaparanuks and Hauswirth](https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf)).
- **Back edge vs retreating edge.** In a DFS from $s$, an edge $u \to v$ is *retreating* if $v$ is an ancestor of $u$ on the DFS tree. It is a *back edge* (in the dominance sense) if $v$ dominates $u$. A CFG is reducible exactly when every retreating edge is a back edge (see [[Irreducible Control Flow]]).

### One Recipe, Many Forests

*All the standard definitions share one recursive shape: take the maximal SCCs, pick headers, cut the edges that close each loop back to its headers, and recurse. They differ only in which headers they pick.*

Ramalingam's TOPLAS 2002 paper gives "axiomatic and constructive characterizations of a family of loop nesting forests that includes several previously defined ones" and defines a new member of the family with an almost-linear algorithm ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)). Zaparanuks and Hauswirth summarize the constructive side as an algorithm that "iteratively removes specific edges from the graph until the graph contains no more cycles": find SCCs, choose each SCC's headers, remove its *loopback edges*, recompute SCCs ([ECOOP 2011 preprint](https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf)). Written out:

$$
\begin{aligned}
\mathrm{Loops}_0 &= \{\, C \mid C \text{ a maximal SCC of } G \text{ with an internal edge} \,\}\\
H(L) &\subseteq \mathrm{Entries}(L),\quad H(L) \neq \emptyset\\
G_L &= \big(L,\ \{(u,v) \in E \mid u, v \in L,\ v \notin H(L)\}\big)\\
\mathrm{Children}(L) &= \{\, C \mid C \text{ a maximal SCC of } G_L \text{ with an internal edge} \,\}
\end{aligned}
$$

*In plain English: the outermost loops are the big strongly connected chunks. Inside each one, choose which entry block(s) count as headers, delete every edge that jumps back to a header, and whatever cycles survive are the loops nested one level down. Repeat until nothing cycles.*

How the classic definitions fill in $H(L)$:

| Definition | Headers $H(L)$ | Consequence |
|---|---|---|
| **Natural loops** (Aho et al.; LLVM `LoopInfo`, GCC) | Only defined when $\lvert\mathrm{Entries}(L)\rvert = 1$; that entry | Irreducible cycles are not loops at all |
| **Steensgaard** (MSR-TR-93-14, 1993) | All entries ("loop entry nodes"; edges into them are "loop closing edges") | Independent of DFS order; matches intuition about multi-entry regions ([comp.compilers 1994](https://compilers.iecc.com/comparch/article/94-01-106), [Zaparanuks and Hauswirth](https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf)) |
| **Havlak** (TOPLAS 1997; LLVM `CycleInfo`) | One entry: the block with the smallest DFS preorder number | Forest depends on DFS order; "Different DFSTs can yield different headers" (Havlak, [comp.compilers 1994](https://compilers.iecc.com/comparch/article/94-01-106)) |
| **Sreedhar-Gao-Lee** (TOPLAS 1996) | Found level by level on the dominator tree; reducible loops collapse first, then the remaining SCCs at that level form one irreducible loop ([Unger and Mueller](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/toplas2184.pdf)) | Ties loops to dominator-tree levels |
| **Ramalingam** (TOPLAS 2002) | His own member of the family, chosen so the forest can turn dominator and iterated-dominance-frontier problems on irreducible graphs into acyclic ones | Almost-linear construction ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)) |

For a reducible CFG every SCC at every level has one entry, so every row produces the same forest: the natural loops.

### A Worked Example Where the Definitions Disagree

*Five blocks are enough to make the natural-loop view, Steensgaard's view and two DFS orders of Havlak's view all report different loops.*

```mermaid
flowchart TD
    S["S (entry)"] --> A
    S --> B
    A --> B
    B --> A
    B --> C
    C --> B
    C --> X["X (exit)"]
```

Facts about this graph: the only nontrivial SCC is $\{A, B, C\}$. Its entries are $A$ and $B$ (both have $S$ as a predecessor), so it is irreducible. $C$ is reachable only through $B$, so $B$ dominates $C$, and $C \to B$ is a genuine back edge.

| Analysis | Loops reported | Why |
|---|---|---|
| **Natural loops** (`LoopInfo`) | $\{B, C\}$, header $B$ | Only $C \to B$ has a dominating target; $A \to B$ and $B \to A$ are not back edges, so the $A$-$B$ cycle is invisible |
| **Steensgaard** | $\{A, B, C\}$ with headers $\{A, B\}$; no inner loop | Cutting every edge into $A$ or $B$ leaves only $B \to C$, which does not cycle |
| **Havlak, DFS visits $A$ first** | $\{A, B, C\}$ header $A$, containing $\{B, C\}$ header $B$ | Preorder $S, A, B, C, X$; cut edges into $A$ ($B \to A$), and $B \leftrightarrow C$ still cycles |
| **Havlak, DFS visits $B$ first** | $\{A, B, C\}$ header $B$; no inner loop | Preorder $S, B, A, C, X$; cutting edges into $B$ removes both $A \to B$ and $C \to B$ |

Two lessons. First, the irreducible cycle and the natural loop $\{B, C\}$ can share a header (the last row), so "one header, one loop" breaks down; LLVM's 2024 `FixIrreducible` rewrite on top of `CycleInfo` had to keep natural loops whose header is also an irreducible entry (see [[Irreducible Control Flow]], [PR #101386](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240729/1417904.html)). Second, the *set of outermost cycles* never changes, only the inside: LLVM notes that "In any depth-first search starting from the entry, the set of cycles found in the CFG is the same," while the hierarchy below them "depends on the DFS chosen" ([Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html)).

## ***How We Got Here***
---
*Interval analysis in the early 1970s found loops only in reducible graphs. Through the 1990s, compilers for Fortran and C that met real `goto`s needed forests for irreducible code; then decompilers and GPU compilers, which meet irreducible code all the time, pushed for faster and more general algorithms.*

```mermaid
timeline
    title Finding loops in arbitrary CFGs
    1970-1974 : Allen and Cocke interval analysis
              : Hecht and Ullman characterize reducibility (1972)
              : Tarjan, Testing Flow Graph Reducibility (JCSS 1974)
    1993-1994 : Steensgaard, loop entry nodes and loop closing edges
              : Bourdoncle's weak topological ordering for abstract interpretation
              : comp.compilers thread on irreducible loops
    1996-1997 : Sreedhar, Gao and Lee, loops via DJ-graphs (TOPLAS)
              : Havlak, Nesting of Reducible and Irreducible Loops (TOPLAS)
    1999-2002 : Ramalingam shows Havlak is quadratic, gives almost-linear fix
              : Ramalingam's axiomatic framework for loop nesting forests
    2007-2011 : Wei, Mao, Zou and Chen single-DFS algorithm (SAS 2007)
              : Hundt's Havlak loop-recognition benchmark (Scala Days 2011)
    2021-2024 : LLVM CycleInfo, cycles as a generalization of loops
              : FixIrreducible moves onto CycleInfo
    2026 : CycleInfo and LoopInfo move to Wei's DFS and a flat layout
         : Dynamic maintenance of loop nesting forests (arXiv)
```

- **Tarjan, 1974.** "Testing flow graph reducibility," *JCSS* 9(3), pp. 355 to 365 ([Crossref](https://api.crossref.org/works/10.1016%2FS0022-0000%2874%2980049-8)). Visit blocks in reverse DFS preorder, gather each candidate header's loop body by walking predecessors backwards, collapse finished loops with union-find, and declare the graph irreducible the moment the backward walk escapes the header's DFS subtree. This "interval-finding algorithm" became the classical loop finder, "restricted to reducible graphs" ([Wei et al. abstract](https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316)).
- **The 1994 thread.** When V. C. Sreedhar asked comp.compilers how people find loops in irreducible graphs, Cliff Click pointed to Tarjan's paper, Paul Havlak described treating loops as "nested strongly connected regions" whose header is the DFS common ancestor, and Bjarne Steensgaard described "loop closing edges" and "loop entry nodes" from his MSR report ([comp.compilers](https://compilers.iecc.com/comparch/article/94-01-106)). The competing definitions were all on the table.
- **Formalized, 1996 to 1997.** Sreedhar, Gao and Lee's "Identifying loops using DJ graphs" (*TOPLAS* 18(6), 649 to 658) and Havlak's "Nesting of reducible and irreducible loops" (*TOPLAS* 19(4), 557 to 567) gave the two most-cited algorithms ([Unger and Mueller references](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/toplas2184.pdf)).
- **Ramalingam, 1999 and 2002.** "Identifying loops in almost linear time" (*TOPLAS* 21(2), 175 to 188) showed Havlak's running time is quadratic in the worst case, not almost linear as claimed, modified it to run in almost linear time, and did the same for Sreedhar-Gao-Lee's quadratic algorithm and for Steensgaard's ([Microsoft Research](https://www.microsoft.com/en-us/research/?p=324440)). "On loops, dominators, and dominance frontiers" (PLDI 2000, *TOPLAS* Sept 2002) unified the definitions and used forests to compute dominators and iterated dominance frontiers on irreducible graphs ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)).
- **Decompilation, 2007.** Wei, Mao, Zou and Chen ("A New Algorithm for Identifying Loops in Decompilation," SAS 2007, LNCS 4634, pp. 170 to 183) needed loop finding on raw binaries, where irreducible code is common, and found Ramalingam's version "performs not quite well on 'real' control flow graphs" ([abstract](https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316), [BibTeX](https://bibtex.github.io/SAS-2007-WeiMZC.html)).
- **A famous benchmark, 2011.** Robert Hundt's Google paper "Loop Recognition in C++/Java/Go/Scala" (Scala Days 2011) implemented Havlak's algorithm in four languages as a language benchmark ([Google Research](https://research.google/pubs/loop-recognition-in-cjavagoscala/)); the C++ version, citing "Paul Havlak, Nesting of Reducible and Irreducible Loops," still lives in Emscripten's test suite ([havlak.cpp](https://chromium.googlesource.com/external/github.com/kripken/emscripten/+/HEAD/test/third_party/havlak.cpp)). See [[Compiler Benchmarking Methodology]].
- **LLVM cycles, 2021.** Natural-loop-only `LoopInfo` could not serve AMDGPU's needs, because "LLVM loops cannot represent irreducible structures in the CFG." Nicolai Hähnle and Sameer Sahasrabuddhe added `CycleInfo`, "based on Havlak (1997)," on Dec 7, 2021 ([commit 0fe61ec](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20211206/986539.html)).

## ***How It Works***
---
*Four algorithm families: dominator-based natural loops, Tarjan-Havlak's reverse-preorder sweep with union-find, Sreedhar-Gao-Lee's bottom-up walk of the dominator tree, and Wei et al.'s single DFS. After that comes the less glamorous question of how to store the result.*

### Natural Loops from Dominators

*Find edges that jump to a block that dominates them, then walk backwards from each to collect the loop. Linear after dominators, but blind to irreducible cycles.*

```text
compute dominator tree
for each block h in postorder of the dominator tree:      # inner loops first
    latches = [t for t in preds(h) if h dominates t and t is reachable]
    if latches is empty: continue
    worklist = latches
    while worklist:                                        # backward walk
        b = pop(worklist)
        if b already belongs to some loop L': b = outermost header of L'   # skip inner loop
        if b is not yet in a loop and b != h:
            add b to loop(h); push preds(b) onto worklist
```

This is how LLVM's `LoopInfo` worked for over a decade: "Analyze LoopInfo discovers loops during a postorder DominatorTree traversal interleaved with backward CFG traversals within each subloop (discoverAndMapSubloop). The backward traversal skips inner subloops, so this part of the algorithm is linear in the number of CFG edges," with the back-edge test `DomTree.dominates(Header, Backedge) && DomTree.isReachableFromEntry(Backedge)` ([LLVM 8 LoopInfoImpl.h](https://cs6340.cc.gatech.edu/LLVM8Doxygen/LoopInfoImpl_8h_source.html)). GCC's loop tree is the same idea: "a natural loop has one entry block (header) and possibly several back edges (latches)," loops form a tree whose root "is a fake loop that contains all blocks in the function," and blocks of non-natural SCCs can be flagged `BB_IRREDUCIBLE_LOOP` instead of being given loops ([GCC Internals](https://gcc.gnu.org/onlinedocs/gccint/Loop-representation.html)).

### Tarjan and Havlak - Reverse Preorder plus Union-Find

*Process candidate headers from the bottom of the DFS tree up, so inner loops are finished and collapsed before outer ones look at them. Havlak's one change: when the backward walk escapes the header's subtree, record an irreducible entry instead of giving up.*

```text
DFS from entry, numbering blocks in preorder; last[w] = largest number in w's subtree
for each edge v -> w:
    if w is an ancestor of v: backPreds[w] += v          # retreating edge
    else:                    nonBackPreds[w] += v
for w in reverse preorder:                               # inner headers first
    P = { FIND(v) for v in backPreds[w] if v != w }      # loop tails, collapsed
    worklist = copy(P)
    while worklist:
        x = pop(worklist)
        for y in nonBackPreds[x]:
            y2 = FIND(y)
            if not isAncestor(w, y2):                    # escaped w's subtree
                # Tarjan: graph is irreducible, stop.
                # Havlak: w heads an irreducible loop; remember the entry
                type[w] = irreducible
                nonBackPreds[w] += y2
            elif y2 not in P and y2 != w:
                P += y2; push(worklist, y2)
    for x in P: header[x] = w; UNION(x, w)               # collapse loop into w
```

The Emscripten copy of Hundt's C++ implementation labels the escape test "Step e represents the main difference from Tarjan's method," because when the predecessor is not a descendant "there is another entry into this loop that avoids w" ([havlak.cpp](https://chromium.googlesource.com/external/github.com/kripken/emscripten/+/HEAD/test/third_party/havlak.cpp)). Reverse preorder matters: "By running through the nodes in reverse of the DFST preorder, we ensure that inner loop headers will be processed before the headers for surrounding loops" (same file).

**Why it can be quadratic.** Moving an escaped predecessor into `nonBackPreds[w]` means the outer header will scan it again, and again at every enclosing level. MaskRay sums up Ramalingam's critique: the "backward flood re-scans an absorbed subloop's entry set. A deeply nested multi-entry loop costs `O(E*depth)`," while on reducible deep nests union-find keeps the method near-linear ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops), [Ramalingam 1999](https://www.microsoft.com/en-us/research/?p=324440)).

### Sreedhar, Gao and Lee - Walking the DJ-Graph

*Overlay the dominator tree ("D" edges) with the remaining CFG edges ("J" edges), then sweep dominator-tree levels from the bottom up, collapsing natural loops first and leftover cycles second.*

As Unger and Mueller describe it, an edge $x \to y$ is "sp-back" when $x = y$ or $y$ is an ancestor of $x$ in a DFS spanning tree. Starting at the deepest dominator-tree level and moving up: if a back edge (dominance sense) targets the current level, its natural loop is collapsed into one node; if a cross edge at the current level is sp-back, "all strongly connected components at that level or below represent an irreducible loop" and are collapsed before going up a level ([Unger and Mueller, TOPLAS 2002](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/toplas2184.pdf)). The appeal is that loop structure lines up with dominator-tree levels, which suits dominator-based clients such as SSA construction and elimination-style dataflow. The original algorithm is quadratic; Ramalingam gave an almost-linear version ([Microsoft Research](https://www.microsoft.com/en-us/research/?p=324440)).

### Wei et al. - One DFS, Header Chains

*Instead of a second bottom-up pass, tag every block with its innermost loop header during the DFS itself, splicing header chains together as cycles are discovered.*

Each block gets a DFS-path position (nonzero only while the block is on the current DFS path) and a pointer `iloop_header` to its innermost header. The DFS classifies each successor edge into five cases, matching MaskRay's summary of "(A) tree edges, (B) back edges, (C) forward/cross edges to non-loop nodes, (D) edges into a loop whose header is still on the path, and (E) re-entry edges, which mark a loop as irreducible" ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)):

```text
dfs(b0, pos):
    b0.visited = true; b0.pathPos = pos
    for b in succs(b0):
        if not b.visited:                       # (A) tree edge
            tag(b0, dfs(b, pos + 1))
        elif b.pathPos > 0:                     # (B) b is on the path: b heads a loop
            b.isHeader = true; tag(b0, b)
        elif b.iloop_header is null:            # (C) b is in no loop
            continue
        else:
            h = b.iloop_header
            if h.pathPos > 0: tag(b0, h)        # (D) b's loop is still open
            else:                               # (E) re-entry: b is an extra entry
                b.isReentry = true; h.irreducible = true
                while h.iloop_header is not null:
                    h = h.iloop_header
                    if h.pathPos > 0: tag(b0, h); break
                    h.irreducible = true
    b0.pathPos = 0                              # leave the path
    return b0.iloop_header

tag(b, h):                                      # splice h into b's header chain
    if h is null or b == h: return
    cur1, cur2 = b, h
    while cur1.iloop_header is not null:
        ih = cur1.iloop_header
        if ih == cur2: return
        if ih.pathPos < cur2.pathPos:           # cur2 is deeper: insert it here
            cur1.iloop_header = cur2; cur1, cur2 = cur2, ih
        else:
            cur1 = ih
    cur1.iloop_header = cur2
```

The header chain replaces union-find: LLVM's implementation says "Building this chain on the fly is why the algorithm needs no union-find (used in the Havlak algorithm) at all" ([GenericCycleImpl.h](https://llvm.org/docs/doxygen/GenericCycleImpl_8h_source.html)).

**Trace on the worked example** (DFS visits $A$ first). $S \to A \to B$: $B \to A$ hits $A$ on the path, case (B), so $A$ is a header and $B$'s chain is $[A]$. $B \to C$, then $C \to B$ hits $B$ on the path, case (B): $B$ is a header and $C$'s chain is $[B]$; $C \to X$ is a tree edge to a loop-free exit. Returning, $B$ keeps chain $[A]$, giving $C \subset \text{loop}(B) \subset \text{loop}(A)$. Back at $S$, the edge $S \to B$ finds $B$ already visited and off the path with header $A$ also off the path: case (E). $B$ is marked a re-entry and $A$'s loop irreducible. Result: exactly Havlak's forest from the table above, $\{A, B, C\}$ (entries $A, B$) containing $\{B, C\}$.

**Complexity.** Wei et al. state $O(N + kE)$ with an "unstructuredness coefficient" $k$ that is "usually small (<1.5)" on real executables, and measured 2 to 5 times faster than Havlak-Tarjan and 2 to 8 times faster than Ramalingam-Havlak-Tarjan on 11,526 CFGs from six Linux and Windows binaries ([abstract](https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316)). The catch is the splice: each costs $O(\text{depth})$, so a spine of $d$ nested loops costs $O(d \cdot E)$. MaskRay's summary: "Wei is quadratic on any deep nest. Havlak–Tarjan is quadratic only on irreducible ones" ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)).

$$
T_{\text{Wei}} = O(N + k\,E), \qquad k \lesssim 1.5 \text{ in practice},\quad k = O(\text{nesting depth}) \text{ worst case}
$$

*In plain English: the algorithm touches each block once and each edge about $k$ times, where $k$ grows with how deeply loops nest and how tangled they are. Real code keeps $k$ small; an adversarial tower of nested loops does not.*

### Storing the Forest

*Once found, the forest has to be stored so that "which loop is this block in?" and "is loop A inside loop B?" are cheap, and so that passes can edit the CFG without recomputing everything.*

- **Pointer trees with inclusive block lists.** Classic `LoopInfo` gave each loop its own vector of every block it contains, including blocks of subloops, so "step 3 requires loop-depth number of insertions per block" ([LLVM 8 LoopInfoImpl.h](https://cs6340.cc.gatech.edu/LLVM8Doxygen/LoopInfoImpl_8h_source.html)).
- **Flat, nested slices.** The 2026 LLVM layout stores every block once in a shared array in which "each cycle occupies a contiguous slice nested in its parent's, so containment and nesting checks are interval tests," dropping memory from $O(N \cdot \text{depth})$ to $O(N)$ ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)). The header is the first block of its slice, and an irreducible cycle's extra entries are listed right after it.
- **Copy on write.** `LoopInfo`, unlike `CycleInfo`, must survive in-place CFG edits by loop passes, so its slices are "borrowed" and a mutation first copies the slice into private storage. In LLVM's measurements over `default<O2>` on dagcombiner and sqlite3, only 12 to 14% of loops were ever mutated ([commit 571a1de](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176152.html)).

```text
Flat layout for the worked example (DFS visits A first):

index:      0     1     2
block:      A     B     C
cycle A:  [0 ................ 3)   entries: A, B   (irreducible)
cycle B:        [1 .......... 3)   entries: B
```

## ***Where It Is Now***
---
*As of December 2026, LLVM has just rebuilt both of its loop analyses around Wei et al.'s single DFS and a flat layout, GCC keeps a natural-loop tree with irreducible regions flagged, and researchers have started on keeping forests up to date as the CFG changes.*

- **LLVM `CycleInfo` on main.** `GenericCycleInfoCompute` now runs one iterative DFS described as "a single-pass DFS algorithm of 'A New Algorithm for Identifying Loops in Decompilation' (SAS 2007)," records re-entries as "a non-header entry," numbers cycles "by their header's preorder rank," and lays the forest "out into Info's flat preorder array" ([GenericCycleImpl.h, LLVM 24.0.0git](https://llvm.org/docs/doxygen/GenericCycleImpl_8h_source.html)). The flat-array change was in review in mid-July 2026 ([branch notice, Jul 16, 2026](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316171.html)). Earlier in 2026, `CycleInfo` switched to indexing by block numbers ([PR #187500](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260316/1878434.html)), became preserved by passes that preserve the CFG ([PR #188443](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260323/1883423.html)), and became usable by `isPotentiallyReachable()` ([#187681](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260316/1879596.html)).
- **LLVM `LoopInfo` on main.** Its doc comment now reads "Analyze LoopInfo identifies the loops during a single forward depth-first search of the CFG," with an inline comment "Identify loops with the algorithm of Wei et al." Dominance is consulted only for headers that the DFS saw re-entered: "A re-entered loop has more than one entry, so it is not a natural loop," so the code keeps just the predecessors the header dominates as latches, and "Without a backedge the header forms no loop at all" ([GenericLoopInfoImpl.h](https://llvm.org/doxygen/GenericLoopInfoImpl_8h_source.html)). The block lists moved to an Euler-tour slice layout in commit 571a1de (PR #211485, Jul 25, 2026) ([mlir-commits](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176152.html)). A follow-up, PR #212098, builds the dominator tree only "when an edge re-enters a loop," letting clients such as InlineCost compute `LoopInfo` without one; it was still being updated on Jul 26, 2026, and whether it has merged is unconfirmed here ([mlir-commits](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176241.html)).
- **Consumers of irreducible-aware forests.** LLVM's `FixIrreducible` has used `CycleInfo` since Aug 2024, which finds every cycle in one pass and handles each irreducible cycle separately ([PR #101386](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240729/1417904.html)); see [[Irreducible Control Flow]] and [[GPU Kernel Compilers]]. Abstract interpreters (IKOS, Crab, SPARTA) iterate over Bourdoncle's weak topological ordering, whose nesting relation "is closely related to the notion of Loop Nesting Forest"; Kim et al. build it with an adaptation of Ramalingam's almost-linear construction ([Kim, Venet and Thakur, SAS 2020](https://arxiv.org/pdf/2009.05865)). See [[Abstract Interpretation]].
- **GCC.** Still a tree of natural loops under a fake root loop; strongly connected regions that are not natural loops get `BB_IRREDUCIBLE_LOOP` / `EDGE_IRREDUCIBLE_LOOP` flags when a pass asks for `LOOPS_HAVE_MARKED_IRREDUCIBLE_REGIONS` ([GCC Internals](https://gcc.gnu.org/onlinedocs/gccint/Loop-representation.html)).
- **Research: forests that keep up with edits.** Morse and Kozsik's April 2026 arXiv paper claims "the first fully dynamic algorithm" for loop nesting forests, built on dynamic DFS maintenance, but only for reducible graphs, with update cost bounded by the size of the affected region rather than a worst-case bound ([arXiv 2604.13664](https://arxiv.org/pdf/2604.13664)).

| Compiler / tool (late 2026) | Forest | Irreducible cycles | Construction |
|---|---|---|---|
| LLVM `LoopInfo` | Natural loops | Not represented | Wei-style DFS + dominance check on re-entered headers (main) |
| LLVM `CycleInfo` | Havlak forest ("cycles") | First-class, with entry lists | Wei-style DFS, flat preorder array (main) |
| GCC `cfgloop` | Natural loops under a root loop | Flagged on blocks and edges | Dominator based |
| Abstract interpreters (IKOS family) | Bourdoncle WTO components | Handled (component heads) | Almost-linear, Ramalingam-style |
| Decompilers | Varies; Wei et al. was designed for them | Must be printed somehow, often as `goto` | See [[Binary Lifting and Decompilation]] |

## ***Trade-offs & Open Problems***
---
*There is no single right forest for irreducible graphs, the fastest algorithm in practice has a bad worst case, and keeping the forest valid while optimizations rewrite the CFG is still mostly done by recomputing it.*

| Choice | Gains | Costs |
|---|---|---|
| Natural loops only | Every loop has a dominating header and (after simplification) a preheader; simple invariants for loop passes | Irreducible cycles are invisible, so clients that must see all cycles need a second analysis |
| Steensgaard (all entries are headers) | Independent of DFS order | Fewer, coarser inner loops; multi-header loops complicate clients |
| Havlak / `CycleInfo` (one header by DFS order) | One header per loop, nests natural loops inside irreducible regions | Forest changes with DFS order, so results can shift when successor order changes |
| Sreedhar-Gao-Lee | Loops align with dominator-tree levels | Needs dominators; quadratic unless using Ramalingam's version |
| Wei et al. construction | One pass, no union-find, fast on real code | $O(d \cdot E)$ on deep nests |
| Havlak-Tarjan construction | Near-linear on reducible code of any depth | Quadratic on deeply nested irreducible code unless fixed per Ramalingam |

- **No canonical answer.** "There is no agreed definition of the loop-nesting forest for irreducible CFGs" ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)). Two compilers, or two versions of one compiler with different successor orders, can disagree about loop depth inside irreducible regions, which feeds through to spill weights, block placement and profile estimates.
- **Worst-case versus typical speed.** Wei's algorithm wins on real CFGs (2 to 5 times over Havlak-Tarjan in the original paper) but MaskRay reports it "blows up on adversarial deep nests" ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)). Machine-generated code, such as big state machines or fuzzed IR, is where the worst case shows up; see [[Compiler Testing and Fuzzing]]. A construction that is both single-pass and near-linear on deep nests remains open.
- **Incremental maintenance.** Loop passes (unswitching, rotation, unrolling) edit the CFG constantly, and LLVM's `LoopInfo` patches itself through an update API that is easy to get wrong. Fully dynamic forests exist only for reducible graphs so far, without worst-case bounds ([Morse and Kozsik](https://arxiv.org/pdf/2604.13664)).
- **Which forest for which client?** Ramalingam showed some forests let you solve dominator and dominance-frontier problems on irreducible graphs by reducing them to acyclic ones ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)); Zaparanuks and Hauswirth picked Steensgaard's because it matched the intuitive structure of recursion better than Havlak's or Sreedhar's for their purpose ([ECOOP 2011 preprint](https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf)). There is no guidance yet on which forest is best for, say, GPU reconvergence or widening placement; each system picks one.
- **Two analyses or one?** LLVM now runs essentially the same DFS for `LoopInfo` and `CycleInfo` but keeps two data structures with different mutability rules. Whether they should merge, with natural loops as a filtered view of cycles, is an open design question; MaskRay notes the two "compute the same forest yet store it differently" ([MaskRay](https://maskray.me/blog/2026-07-12-irreducible-loops)).

## ***Resources***
---
*The papers in order of age, then the implementations that are easiest to read today.*

**Papers**
- [Testing flow graph reducibility](https://api.crossref.org/works/10.1016%2FS0022-0000%2874%2980049-8): R. E. Tarjan, *JCSS* 9(3), 355 to 365, Dec 1974.
- Identifying loops using DJ graphs: Sreedhar, Gao and Lee, *TOPLAS* 18(6), 649 to 658, 1996 (cited and summarized in [Unger and Mueller, TOPLAS 2002](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/toplas2184.pdf)).
- Nesting of reducible and irreducible loops: P. Havlak, *TOPLAS* 19(4), 557 to 567, 1997.
- [Identifying loops in almost linear time](https://www.microsoft.com/en-us/research/?p=324440): G. Ramalingam, *TOPLAS* 21(2), 175 to 188, 1999.
- [On loops, dominators, and dominance frontiers](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers): G. Ramalingam, *TOPLAS*, Sept 2002 (PLDI 2000 version).
- [A New Algorithm for Identifying Loops in Decompilation](https://bibtex.github.io/SAS-2007-WeiMZC.html): Wei, Mao, Zou and Chen, SAS 2007, LNCS 4634, 170 to 183 ([abstract](https://www.springerprofessional.de/en/a-new-algorithm-for-identifying-loops-in-decompilation/2847316)).
- [The Beauty and the Beast: Separating Design from Algorithm](https://sape.inf.usi.ch/sites/default/files/publication/ecoop11-preprint.pdf): Zaparanuks and Hauswirth; a readable summary of Ramalingam's generic loop-finding algorithm.
- [Memory-Efficient Fixpoint Computation](https://arxiv.org/pdf/2009.05865): Kim, Venet and Thakur, SAS 2020; weak topological orderings and their link to loop nesting forests.
- [Fully Dynamic Maintenance of Loop Nesting Forests in Reducible Flow Graphs](https://arxiv.org/pdf/2604.13664): Morse and Kozsik, 2026.

**Implementations and docs**
- [LLVM Loop Terminology](https://llvm.org/docs/LoopTerminology.html) and [LLVM Cycle Terminology](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/CycleTerminology.html).
- [GenericCycleImpl.h](https://llvm.org/docs/doxygen/GenericCycleImpl_8h_source.html) and [GenericLoopInfoImpl.h](https://llvm.org/doxygen/GenericLoopInfoImpl_8h_source.html) on LLVM main; [LoopInfoImpl.h in LLVM 8](https://cs6340.cc.gatech.edu/LLVM8Doxygen/LoopInfoImpl_8h_source.html) for the older dominator-tree algorithm.
- LLVM history: [CycleInfo introduced (2021)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20211206/986539.html), [FixIrreducible on CycleInfo (2024)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240729/1417904.html), [LoopInfo Euler-tour layout (2026)](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176152.html), [lazy dominator tree for LoopInfo (2026)](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176241.html).
- [GCC Internals: Loop representation](https://gcc.gnu.org/onlinedocs/gccint/Loop-representation.html).
- [havlak.cpp](https://chromium.googlesource.com/external/github.com/kripken/emscripten/+/HEAD/test/third_party/havlak.cpp): Hundt's Havlak implementation, with step-by-step comments; paper: [Loop Recognition in C++/Java/Go/Scala](https://research.google/pubs/loop-recognition-in-cjavagoscala/).

**Explainers**
- [Irreducible loops](https://maskray.me/blog/2026-07-12-irreducible-loops): MaskRay (Fangrui Song), Jul 2026; the four definitions, Havlak-Tarjan versus Wei, and LLVM CycleInfo internals.
- [comp.compilers, "Irreducible loops (summary)"](https://compilers.iecc.com/comparch/article/94-01-106): Jan 1994, Havlak, Steensgaard and Click describing their approaches in their own words.

## ***Related Notes***
---
*The forest is a building block: other analyses consume it, and irreducible control flow is what makes it hard.*

- [[Irreducible Control Flow]] — Multi-entry cycles, why they break header-based analyses, and how compilers rewrite them.
- [[Loop Optimizations]] — The natural loops, preheaders and loop passes that start from `LoopInfo`.
- [[Dataflow Analysis]] — Dominators and iteration orders; loop structure decides how fast iteration converges.
- [[SSA Form]] — Dominance frontiers, which Ramalingam computes on irreducible graphs via loop nesting forests.
- [[Abstract Interpretation]] — Bourdoncle's weak topological ordering, a loop nesting forest used to place widening.
- [[Binary Lifting and Decompilation]] — Where Wei et al.'s algorithm came from, and where loops must be recovered from raw jumps.
- [[LLVM]] — `LoopInfo`, `CycleInfo` and the passes that consume them.
- [[GPU Kernel Compilers]] — GPU backends need every cycle, reducible or not, for divergence and structurization.
- [[Control-Flow Structurization]] — Structurizers that consume cycle forests after irreducibility is fixed.
- [[Control Dependence and Program Dependence Graphs]] — Planned: Steensgaard's loop definition came from sequentializing PDGs.
- [[Jump Threading]] — The optimization that most often creates irreducible cycles.
- [[Sea of Nodes]] — Click's global code motion uses loop nesting depth to place nodes.
- [[Translation Validation]] — Alive2 unrolls loops found by Tarjan-Havlak loop analysis.
- [[Compiler Benchmarking Methodology]] — Hundt's Havlak benchmark as a cross-language performance test.
- [[Compiler Testing and Fuzzing]] — Generated and fuzzed CFGs are where worst-case loop-finding behavior shows up.
- [[Dominator Tree Algorithms]] — The dominator tree natural loops are found from; Ramalingam's forests reduce dominators to acyclic graphs.
