---
tags:
  - compilers
  - foundations
  - control-flow
  - cfg
  - dominators
  - post-dominators
  - dominator-tree
  - lengauer-tarjan
  - semi-nca
  - incremental-algorithms
  - llvm
status: complete
sources:
  - https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf
  - https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf
  - https://www.cs.princeton.edu/techreports/2005/737.pdf
  - https://jgaa-v5.cs.brown.edu/index.php/jgaa/article/view/paper119
  - https://arxiv.org/pdf/1604.02711
  - https://arxiv.org/abs/1310.2118v1
  - https://arxiv.org/pdf/1210.8303
  - https://arxiv.org/pdf/cs/0207061
  - https://collaborate.princeton.edu/en/publications/loop-nesting-forests-dominators-and-applications/
  - https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers
  - https://en.wikipedia.org/wiki/Dominator_(graph_theory)
  - https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html
  - https://llvm.org/doxygen/GenericDomTree_8h_source.html
  - https://llvm.org/docs/doxygen/GenericDomTreeUpdater_8h_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170626/464682.html
  - https://lists.llvm.org/pipermail/llvm-dev/2017-July/115530.html
  - https://llvm.org/devmtg/2017-10/slides/Kuderski-Dominator_Trees.pdf
  - https://reviews.llvm.org/D35851?id=108169
  - https://llvm.org/devmtg/2025-04/slides/technical_talk/engelke_faster.pdf
  - https://aengelke.net/llvm23-ct.html
  - https://mlir.llvm.org/doxygen/mlir_2IR_2Dominance_8h_source.html
  - https://codebrowser.dev/gcc/gcc/dominance.cc.html
  - https://go.googlesource.com/go/+/HEAD/src/cmd/compile/internal/ssa/dom.go
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_data_structures/graph/dominators/mod.rs.html
  - https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree.rs.html
  - https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree/simple.rs.html
  - https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20PR.20.239603.20Compute.20dominator.20tree.20using.20semi-NCA.2E.2E.2E.html
  - https://maskray.me/blog/dominator-tree
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Dominance, Immediate Dominators and the Tree|Dominance, Immediate Dominators and the Tree]]
    - [[#Post-Dominance|Post-Dominance]]
    - [[#Semidominators|Semidominators]]
    - [[#A Running Example|A Running Example]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Iterative - Cooper, Harvey and Kennedy|Iterative - Cooper, Harvey and Kennedy]]
    - [[#Lengauer-Tarjan - Semidominators plus Link-Eval|Lengauer-Tarjan - Semidominators plus Link-Eval]]
    - [[#Semi-NCA - Semidominators plus Nearest Common Ancestors|Semi-NCA - Semidominators plus Nearest Common Ancestors]]
    - [[#Acyclic Graphs and Loop-Nesting Forests|Acyclic Graphs and Loop-Nesting Forests]]
    - [[#Answering Queries Fast|Answering Queries Fast]]
    - [[#Incremental Updates - Depth-Based Search|Incremental Updates - Depth-Based Search]]
    - [[#Post-Dominator Trees and Infinite Loops|Post-Dominator Trees and Infinite Loops]]
    - [[#Verifying a Dominator Tree|Verifying a Dominator Tree]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The dominator tree records, for every block, the closest block that every path from the entry must pass through. Almost every optimizer builds it, so how fast it is built, queried and kept up to date after CFG edits matters more than which textbook algorithm is "asymptotically best".*

- **What it is.** Block $d$ *dominates* $n$ if every path from the entry to $n$ goes through $d$. Linking each block to its *immediate dominator* (closest strict dominator) gives a tree. [[SSA Form]] construction, natural-loop detection ([[Loop-Nesting Forests]]), global code motion ([[Sea of Nodes]]), GVN and many checks in [[Classic Optimizations]] all read it.
- **Three algorithms matter in practice.**
  - **Iterative (Cooper, Harvey and Kennedy, ~2001):** solve the dataflow equation in reverse postorder, storing only the `idom` array; about a page of code. Their paper reports it about 2.5x faster than Lengauer-Tarjan on 169 Fortran routines ([CHK](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf)).
  - **Lengauer-Tarjan (1979):** semidominators computed with a link-eval forest; $O(m \log n)$ in its simple form, $O(m\,\alpha(m,n))$ with balanced trees ([LT, TOPLAS 1979](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf)).
  - **Semi-NCA (Georgiadis, 2005):** LT's semidominator pass, then each idom is the nearest common ancestor of the semidominator and the DFS parent. $O(n^2)$ worst case but "usually slightly faster than Simple Lengauer-Tarjan in practice" ([LLVM GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html)).
- **Measured reality.** Georgiadis, Tarjan and Werneck's study found that no algorithm was twice as fast as another on any test series; simple LT and Semi-NCA were the most consistently fast, the iterative method was competitive on small CFGs but fell behind as graphs grew, and each algorithm has adversarial inputs that blow it up ([Georgiadis 2005, ch. 2](https://www.cs.princeton.edu/techreports/2005/737.pdf)).
- **Incremental updates.** LLVM has kept its tree up to date across CFG edits since 2017 with the Depth-Based Search algorithm of Georgiadis, Italiano, Laura and Santaroni, falling back to a full rebuild when a batch has more than about $n/40$ updates.
- **Late 2026.** LLVM, MLIR and (since Jan 2025) Cranelift use Semi-NCA; GCC uses sophisticated LT; Go and rustc use simple LT. LLVM's 2026 work moved the tree to child-sibling nodes in a bump allocator ([Engelke, Aug 2026](https://aengelke.net/llvm23-ct.html)).

## ***The Problem***
---
*Optimizations need to know "is this value guaranteed to be computed before that point?" and "is every path forced through this block?". Answering by walking paths each time is far too slow; the dominator tree answers both in (near) constant time once built.*

Questions a compiler asks constantly:

1. **Can a use see a definition?** In [[SSA Form]], a definition must dominate every use. The verifier, [[Classic Optimizations]] like GVN and LICM, and [[Bounds Check Elimination]] ask "does $a$ dominate $b$?" thousands of times per function.
2. **Where do φ functions go?** Cytron et al.'s construction places φs at iterated dominance frontiers, which are computed from the tree ([Wikipedia](https://en.wikipedia.org/wiki/Dominator_(graph_theory))).
3. **Where are the loops?** A natural loop is a back edge whose target dominates its source ([[Loop-Nesting Forests]], [[Irreducible Control Flow]]).
4. **Where can code move?** Global code motion schedules a value between the deepest dominator of its inputs and the nearest common dominator of its uses ([[Sea of Nodes]]).
5. **What controls what?** Control dependence and the program dependence graph come from *post*-dominators ([[Control Dependence and Program Dependence Graphs]]).

Three engineering problems sit underneath:

- **Construction cost.** Functions in generated or LTO'd code can have tens of thousands of blocks, and an `-O3` LTO build rebuilds trees about a million times (LLVM measured 1,040,000 recalculations in a full-LTO build of clang in Oct 2017, 2.54% of total time) ([Kuderski, LLVM Dev Mtg 2017](https://llvm.org/devmtg/2017-10/slides/Kuderski-Dominator_Trees.pdf)).
- **Staleness.** Passes that split edges, delete dead branches or [[Jump Threading|thread jumps]] change the CFG. A tree that is quietly out of date causes miscompiles ([[LLVM]]); rebuilding after every change is wasteful.
- **Post-dominators are messier.** Functions can have many exits, or none (infinite loops), so the "exit" a post-dominator tree is rooted at has to be invented.

## ***Foundations***
---
*Everything rests on one definition (dominance), its mirror image (post-dominance), and one clever approximation (the semidominator) that makes fast algorithms possible.*

### Dominance, Immediate Dominators and the Tree

*Dominance is a partial order whose Hasse diagram is a tree: the strict dominators of any block form a chain, and the nearest one is its parent.*

Let $G = (V, E, r)$ be a flow graph with entry $r$, every block reachable from $r$.

- $d \;\mathrm{dom}\; n$: every path $r \leadsto n$ contains $d$. Every block dominates itself.
- $d \;\mathrm{sdom}\; n$ (strictly dominates): $d \;\mathrm{dom}\; n$ and $d \neq n$.
- $\mathrm{idom}(n)$: the strict dominator of $n$ that every other strict dominator of $n$ dominates. Linking $n \to \mathrm{idom}(n)$ gives the dominator tree.

As a dataflow problem (see [[Dataflow Analysis]]):

$$
\mathrm{Dom}(r) = \{r\}, \qquad \mathrm{Dom}(n) = \{n\} \;\cup \bigcap_{p \,\in\, \mathrm{pred}(n)} \mathrm{Dom}(p)
$$

*In plain English: a block's dominators are itself plus whatever dominates all of its predecessors. The tree stores this compactly: $\mathrm{Dom}(n)$ is exactly the path from $n$ up to the root.*

Two useful consequences:

- **Nearest common dominator.** For blocks $a, b$, $\mathrm{NCD}(a,b)$ is their lowest common ancestor (LCA) in the tree. If a block has several predecessors, its idom is the NCD of all of them *provided every predecessor's idom is already correct*, which is exactly what the iterative algorithm exploits.
- **Unreachable blocks** have no dominators. Implementations pick a convention: LLVM's `dominates` returns true when $B$ is unreachable ("An unreachable node is dominated by anything") and false when $A$ is ([GenericDomTree.h](https://llvm.org/doxygen/GenericDomTree_8h_source.html)); rustc does the same for an unreachable $b$ ([rustc dominators](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_data_structures/graph/dominators/mod.rs.html)).

### Post-Dominance

*Post-dominance is dominance on the reversed graph: $z$ post-dominates $n$ if every path from $n$ to the exit goes through $z$.*

Formally, "a node z is said to post-dominate a node n if all paths to the exit node of the graph starting at n must go through z" ([Wikipedia](https://en.wikipedia.org/wiki/Dominator_(graph_theory))). Any dominator algorithm computes post-dominators when run on the reversed CFG from the exit. The catch: real functions have several returns, `unreachable` terminators and infinite loops, so there is no single exit. Compilers add a *virtual exit* that every real exit flows into, and must decide how blocks that can never reach an exit attach to it (see [[#Post-Dominator Trees and Infinite Loops|below]]).

Post-dominators drive control dependence (roughly: $y$ is control dependent on branch $x$ when $y$ post-dominates one successor of $x$ but not $x$ itself), aggressive dead code elimination, if-conversion ([[Branch Lowering and If-Conversion]]) and GPU reconvergence points ([[GPU Kernel Compilers]]).

### Semidominators

*A semidominator is a cheap stand-in for the immediate dominator, defined using DFS numbers; it is usually equal to the idom, and the cases where it is not can be fixed up in a second pass.*

Number the blocks $1..n$ in DFS preorder from $r$ and write $v < w$ for "smaller DFS number". Lengauer and Tarjan define:

$$
\mathrm{sdom}(w) = \min\{\, v \mid \exists \text{ path } v = v_0, v_1, \dots, v_k = w \text{ with } v_i > w \text{ for } 1 \le i \le k-1 \,\}
$$

*In plain English: the semidominator of $w$ is the earliest-visited block that can reach $w$ by a path whose interior uses only blocks visited after $w$. Such a path "sneaks around" the DFS tree, so $\mathrm{sdom}(w)$ is an upper bound on how high $w$'s real dominator can be.* ([LT 1979](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf))

Three facts from the paper make it computable:

| Result | Statement (paraphrased) | Why it matters |
|---|---|---|
| Theorem 4 | $\mathrm{sdom}(w) = \min\big(\{v \mid (v,w) \in E,\ v < w\} \cup \{\mathrm{sdom}(u) \mid u > w,\ u \text{ a DFS-tree ancestor of some } v \text{ with } (v,w) \in E\}\big)$ | Semidominators come from the edges plus already-computed semidominators, if you process blocks in *reverse* preorder |
| Theorem 2 | If no block $u$ on the tree path between $\mathrm{sdom}(w)$ and $w$ has a smaller semidominator, then $\mathrm{idom}(w) = \mathrm{sdom}(w)$ | The common case: semidominator is the answer |
| Corollary 1 | Let $u$ have minimum $\mathrm{sdom}$ on that path. Then $\mathrm{idom}(w) = \mathrm{sdom}(w)$ if $\mathrm{sdom}(u) = \mathrm{sdom}(w)$, else $\mathrm{idom}(w) = \mathrm{idom}(u)$ | Fix-up rule for the other case |

### A Running Example

*One six-block CFG with a loop, used through the rest of the note. Its block C is the interesting one: its semidominator is A but its immediate dominator is R.*

```mermaid
flowchart LR
  subgraph CFG
    R((R)) --> A
    R --> B
    A --> B
    A --> C
    B --> C
    C --> D
    D --> C
    D --> E((E))
  end
  subgraph DomTree[Dominator tree]
    tR((R)) --> tA[A]
    tR --> tB[B]
    tR --> tC[C]
    tC --> tD[D]
    tD --> tE((E))
  end
```

DFS from R, visiting successors in the order listed: R, A, B, C, D, E. All values below were checked with a small script (Semi-NCA and CHK agree).

| Block | Preorder # | DFS parent | sdom | idom | Why |
|---|---|---|---|---|---|
| A | 2 | R | R | R | only predecessor is R |
| B | 3 | A | R | R | edge R→B skips A |
| C | 4 | B | **A** | **R** | edges A→C, B→C give candidates A (2), B (3); D→C goes through D > C, contributing sdom(D) = C (4). Minimum is A. But B on the tree path A→B→C has sdom(B) = R < A, so by Corollary 1 idom(C) = idom(B) = R. Indeed R→B→C avoids A. |
| D | 5 | C | C | C | only entered from C |
| E | 6 | D | D | D | only predecessor is D |

Post-dominators of the same CFG, exit E: ipdom(D) = E, ipdom(C) = D, and ipdom(A) = ipdom(B) = ipdom(R) = C, since every path from R, A or B to E passes through C.

## ***How We Got Here***
---
*Sixty years from a definition to linear-time algorithms, followed by a long correction: in compilers the simple algorithms won, and the real engineering moved to incremental updates and memory layout.*

```mermaid
timeline
  title Dominator algorithms
  1959 : Prosser defines dominance for flow diagrams (no algorithm)
  1969 : Lowry and Medlock, first algorithm, in an object code optimizer
  1970s : Aho-Ullman and Purdom-Moore O(mn) algorithms; bit-vector dataflow O(n^2 m)
  1979 : Lengauer-Tarjan, O(m log n) simple and O(m α(m,n)) sophisticated
  ~2001 : Cooper, Harvey and Kennedy argue the iterative method is simpler and faster on real CFGs
  2002 : Ramalingam reduces dominators on any graph to acyclic graphs via loop-nesting forests
  2004-2006 : Georgiadis, Tarjan, Werneck et al. measure everything; Semi-NCA introduced
  2012-2016 : Dynamic dominators study (DBS), dominator certification via low-high orders
  2017 : LLVM switches to Semi-NCA plus incremental DBS updates (Kuderski)
  2025 : Cranelift switches from CHK to Semi-NCA
  2026 : LLVM 23 child-sibling nodes and bump allocation
```

- **Prosser, 1959.** Dominance was "first introduced by Reese T. Prosser in a 1959 paper on analysis of flow diagrams," without an algorithm; Lowry and Medlock gave one ten years later ([Wikipedia](https://en.wikipedia.org/wiki/Dominator_(graph_theory))).
- **The 1970s baselines.** Lengauer and Tarjan list Aho-Ullman's and Purdom-Moore's straightforward $O(mn)$ algorithm and a bit-vector algorithm at $O(n^2 m)$ ([LT 1979](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf)).
- **Lengauer-Tarjan, TOPLAS 1979.** Their sophisticated version beat their simple version by "between 5 and 25 percent" on all tested graphs, and the Purdom-Moore tradeoff point was about $n = 10$ ([LT 1979](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf)). For two decades it was *the* dominator algorithm.
- **Cooper, Harvey and Kennedy, ~2001.** "The aim of this paper is not to present a new algorithm": they engineered Allen-Cocke's iterative method to store only an `idom` array and intersect with two "fingers" walking up the tree, and concluded "it should be the technique of choice for computing dominators on cfgs." On 30,000-node random graphs the two methods took "essentially, the same time" ([CHK](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf)).
- **Ramalingam, TOPLAS 2002.** Showed that "loop nesting forests can be used to transform arbitrary (potentially irreducible) problem instances" of dominator-tree construction and iterated dominance frontiers into "equivalent acylic graph problem instances," giving almost-linear algorithms ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)). See [[Loop-Nesting Forests]].
- **Georgiadis, 2004 to 2006.** Georgiadis, Werneck, Tarjan, Triantafyllis and August compared iterative (DFS and BFS order), simple LT, sophisticated LT and the new Semi-NCA on SPEC CFGs, VLSI circuits and food webs, plus hand-built worst cases for each ([dissertation, 2005](https://www.cs.princeton.edu/techreports/2005/737.pdf); journal version "Finding Dominators in Practice", [JGAA](https://jgaa-v5.cs.brown.edu/index.php/jgaa/article/view/paper119)). The journal abstract adds that simple LT and the hybrid's "advantage increases as the graph gets bigger or more complicated." The same line of work produced linear-time algorithms, e.g. Buchsbaum, Georgiadis, Kaplan, Rogers, Tarjan and Westbrook's [pointer-machine algorithms](https://arxiv.org/pdf/cs/0207061).
- **Dynamic and certified dominators, 2012 to 2018.** Georgiadis, Italiano, Laura and Santaroni studied keeping the tree up to date under edge insertions and deletions ([ESA 2012, arXiv 2016](https://arxiv.org/pdf/1604.02711)). Georgiadis and Tarjan showed how an algorithm can emit a *certificate* (a low-high order) that a simple linear-time checker verifies ([arXiv 1210.8303](https://arxiv.org/pdf/1210.8303)). Fraczak, Georgiadis, Miller and Tarjan found an algorithm using only a static-tree disjoint-set structure that "can be made self-certifying" ([arXiv 1310.2118](https://arxiv.org/abs/1310.2118v1)), and the SEA 2014 paper engineered it with a hybrid of their acyclic algorithm and LT ([Georgiadis, Laura, Parotsidis, Tarjan](https://collaborate.princeton.edu/en/publications/loop-nesting-forests-dominators-and-applications/)).
- **LLVM, 2017.** Jakub Kuderski's Google internship replaced simple LT with Semi-NCA because it "can be extended to perform incremental updates on already constructed dominator trees" ([r306437, Jun 27 2017](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170626/464682.html)), then landed `insertEdge`/`deleteEdge`, an $O(n^3)$ verifier, per-node levels and separate DomTree/PostDomTree types ([llvm-dev, Jul 17 2017](https://lists.llvm.org/pipermail/llvm-dev/2017-July/115530.html)), batch updates, and post-dominator trees that include infinite loops ([D35851](https://reviews.llvm.org/D35851?id=108169)).

## ***How It Works***
---
*All practical algorithms start with a DFS. They differ in what they do next: iterate to a fixed point (CHK), evaluate path minima with a forest (LT), or walk up a partially built tree (Semi-NCA).*

### Iterative - Cooper, Harvey and Kennedy

*Process blocks in reverse postorder; each block's idom is the nearest common ancestor of its already-processed predecessors. Repeat until nothing changes, usually two passes.*

```python
doms = {b: None for b in blocks}; doms[entry] = entry
changed = True
while changed:
    changed = False
    for b in reverse_postorder[1:]:          # skip entry
        preds = [p for p in pred[b] if doms[p] is not None]
        new = preds[0]
        for p in preds[1:]:
            new = intersect(p, new)
        if doms[b] != new:
            doms[b] = new; changed = True

def intersect(a, b):                          # postorder numbers: root is highest
    while a != b:
        while po[a] < po[b]: a = doms[a]
        while po[b] < po[a]: b = doms[b]
    return a
```

*In plain English: two fingers start at two predecessors and climb the current tree; the one with the smaller postorder number is deeper, so it climbs first. They meet at the nearest common ancestor.* ([CHK](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf))

- **On the example.** Reverse postorder is R, A, B, C, D, E. Pass 1 gives every final answer (C: intersect(B, A) = R, since D is not yet processed); pass 2 changes nothing and stops.
- **Cost.** One pass is $O(N + E \cdot D)$ where $D$ is the depth of the tree, and Kam and Ullman bound the number of passes by $d(G) + 3$, where $d(G)$ is the loop connectedness; for real code that is small ([CHK](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf)). Georgiadis measured about 2 iterations on real CFGs ([2005](https://www.cs.princeton.edu/techreports/2005/737.pdf)).
- **Bad cases.** The worst case is quadratic or worse. Georgiadis's *idfsquad* family made the DFS-order iterative algorithm take about 2,700 times as long as a plain BFS ([2005](https://www.cs.princeton.edu/techreports/2005/737.pdf)).
- **Frontiers for free.** The same paper's dominance-frontier loop (walk up from each predecessor of a join until reaching its idom) is the one most compilers use; see [[SSA Form]].

### Lengauer-Tarjan - Semidominators plus Link-Eval

*Compute semidominators in reverse preorder using a forest that answers "minimum semidominator on the path from v up to an already-processed ancestor", then fix up the few idoms that differ from their semidominators.*

1. **DFS**: assign preorder numbers, record each block's DFS parent.
2. **Semidominators**, for $w$ from $n$ down to 2: for each predecessor $v$, take $\mathrm{eval}(v)$, the vertex with the smallest sdom on the forest path from $v$ to its forest root (just $v$ if $v < w$). Take the minimum, then `link(parent(w), w)` and put $w$ in a bucket of $\mathrm{sdom}(w)$.
3. **Implicit idoms**: when the loop reaches a vertex, empty its bucket. For each $w$ there, $u = \mathrm{eval}(w)$ gives the Corollary 1 test: idom is $\mathrm{sdom}(w)$ or "same as $u$'s".
4. **Explicit idoms**: a forward pass resolves the "same as $u$" entries.

The forest is where the versions differ. **Simple LT** uses path compression only: $O(m \log n)$. **Sophisticated LT** also balances the trees (union by size): $O(m\,\alpha(m,n))$ ([LT 1979](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf)). GCC's `dominance.cc` says it "implements the well known algorithm from Lengauer and Tarjan" with "tree balancing and path compression, so it's the O(e*a(e,v)) variant" ([GCC source](https://codebrowser.dev/gcc/gcc/dominance.cc.html)). Go's `dominatorsLTOrig` is "adapted directly from the original TOPLAS article's 'simple' algorithm" ([Go dom.go](https://go.googlesource.com/go/+/HEAD/src/cmd/compile/internal/ssa/dom.go)).

### Semi-NCA - Semidominators plus Nearest Common Ancestors

*Keep LT's first phase. Drop the buckets: in preorder, the idom of $w$ is the nearest common ancestor of $\mathrm{sdom}(w)$ and $w$'s DFS parent in the tree built so far.*

The lemma: $\mathrm{idom}(w) = \mathrm{NCA}_D(\mathrm{sdom}(w), \mathrm{parent}(w))$, the nearest common ancestor in the *dominator* tree $D$. Since every ancestor of $\mathrm{parent}(w)$ that is numbered at most $\mathrm{sdom}(w)$ is an ancestor of $\mathrm{sdom}(w)$ too, the NCA is found by climbing from the parent until the DFS number drops to $\mathrm{sdom}(w)$ or below ([Georgiadis 2005](https://www.cs.princeton.edu/techreports/2005/737.pdf)). LLVM's step 2, verbatim:

```cpp
// Step #2: Explicitly define the immediate dominator of each vertex.
//          IDom[i] = NCA(SDom[i], SpanningTreeParent(i)).
for (unsigned i = 1; i < NextDFSNum; ++i) {
  auto &WInfo = *NumToInfo[i];
  unsigned WIDom = WInfo.IDom;          // starts as the DFS parent
  while (WIDom > WInfo.Semi)
    WIDom = NumToInfo[WIDom]->IDom;
  WInfo.IDom = WIDom;
}
```

([GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html))

- **On the example.** For C: parent B (3), sdom 2. idom(B) was already set to R (1). Climb: 3 > 2, go to R; 1 ≤ 2, stop. idom(C) = R. No bucket, no Corollary 1 bookkeeping.
- **Why it is fast.** No buckets, no final pass, and the climb is short because real dominator trees are shallow. The worst case is $O(n^2)$ when NCA climbs average $O(n)$; Georgiadis's *sncaworst* family made it about 360x BFS while LT stayed at about 12x ([2005](https://www.cs.princeton.edu/techreports/2005/737.pdf)). LLVM's comment: "very unlikely in real world. If this ever turns out to be an issue, consider implementing a hybrid algorithm that uses SLT to perform full constructions and SemiNCA for incremental updates."
- **Why compilers chose it.** The NCA view is exactly what incremental updates need: an inserted edge $(x, y)$ affects $y$ only through $\mathrm{NCA}(x, y)$.

### Acyclic Graphs and Loop-Nesting Forests

*On a DAG, processed in topological order, the idom of a block is simply the NCA of all its predecessors, with no iteration. Loop-nesting forests turn any graph into that easy case.*

In a DAG, every predecessor is finished before its successor, so the CHK update is exact in one pass. Ramalingam's 2002 result is that a [[Loop-Nesting Forests|loop-nesting forest]] lets you rewrite an arbitrary, even [[Irreducible Control Flow|irreducible]], graph into an acyclic one with the same dominators (and the same iterated dominance frontiers), giving almost-linear algorithms for both ([IBM Research](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers)). Fraczak et al.'s disjoint-set algorithm and the SEA 2014 hybrid build on the same acyclic core ([arXiv 1310.2118](https://arxiv.org/abs/1310.2118v1), [SEA 2014](https://collaborate.princeton.edu/en/publications/loop-nesting-forests-dominators-and-applications/)). Production compilers do not use this route; it matters as theory and in graph-algorithm libraries.

### Answering Queries Fast

*Once the tree exists, "does A dominate B?" becomes an interval test on DFS-in and DFS-out numbers of the tree, or a short walk using node depths.*

| Implementation | How `dominates(a, b)` is answered |
|---|---|
| LLVM `DominatorTreeBase` | Trivial checks (same node, unreachable, direct idom, `Level` comparison), then the DFS-number interval test if valid; otherwise a slow tree walk, and after 32 slow queries it recomputes DFS numbers "on the theory that we are going to keep querying" ([GenericDomTree.h](https://llvm.org/doxygen/GenericDomTree_8h_source.html)) |
| rustc | Precomputed `start`/`finish` times on the tree: `a.start <= b.start && b.finish <= a.finish`; 1- and 2-block MIR bodies skip the computation entirely ([rustc](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_data_structures/graph/dominators/mod.rs.html)) |
| MLIR `DominanceInfo` | Wraps LLVM's tree per region, built lazily only for multi-block regions; graph regions report no SSA dominance ([Dominance.h](https://mlir.llvm.org/doxygen/mlir_2IR_2Dominance_8h_source.html)) |

*In plain English: in a preorder walk of the tree, $a$'s subtree occupies a contiguous interval of numbers, so $a$ dominates $b$ exactly when $b$'s interval sits inside $a$'s.* Nearest common dominators use node levels: climb the deeper node until both are at the same depth, then climb together. LLVM keeps a `Level` in every node for this ([GenericDomTree.h](https://llvm.org/doxygen/GenericDomTree_8h_source.html)).

### Incremental Updates - Depth-Based Search

*After a CFG edge is added or removed, only blocks below a certain node can change their idom. Find them by a search bounded by tree depth, recompute that region with Semi-NCA, and fall back to a full rebuild for big batches.*

Depth-Based Search (DBS), from Georgiadis, Italiano, Laura and Santaroni ([arXiv 1604.02711](https://arxiv.org/pdf/1604.02711)), as implemented in LLVM ([GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html)):

- **Insert $(x, y)$, $y$ already reachable.** Let $z = \mathrm{NCA}(x, y)$. If $\mathrm{depth}(z) < \mathrm{depth}(\mathrm{idom}(y))$, $y$ is *affected*. Search from $y$ through blocks deeper than $z$, collecting affected blocks in depth-indexed buckets, deepest first; each affected block's new idom is $z$. The paper bounds $k$ insertions by $O(m \cdot \min\{k, n\} + kn)$.
- **Insert $(x, y)$, $y$ was unreachable.** Run a DFS over the newly reachable blocks only, build their subtree with Semi-NCA, then process the edges from that region into the old tree as reachable insertions.
- **Delete $(x, y)$.** If $y$ dominates $x$, nothing changes. If $y$ still has "support" (some other predecessor whose NCA with $y$ is not $y$ itself), or $x$ was not $y$'s idom, the subtree under $\mathrm{NCD}(x, y)$ is rebuilt with Semi-NCA, and if that subtree starts at the root the whole tree is recalculated. Otherwise the blocks that lost their only path are found by a search and their region is rebuilt; blocks that became unreachable are erased.
- **Batches.** `applyUpdates` takes a list of edge changes. Because the final tree is the same whatever the order, LLVM replays updates against reconstructed "snapshots" of the CFG ([Kuderski 2017](https://llvm.org/devmtg/2017-10/slides/Kuderski-Dominator_Trees.pdf)). If the batch is larger than `DomTreeNodes.size() / 40` (or larger than the tree, for trees of at most 100 nodes) it recalculates from scratch instead.
- **Laziness.** Passes are told not to call these primitives directly but to go through `DomTreeUpdater`, whose `Lazy` strategy queues updates until the tree is next needed so "the incremental updater can reschedule the updates or decide to recalculate" ([GenericDomTreeUpdater.h](https://llvm.org/docs/doxygen/GenericDomTreeUpdater_8h_source.html)).

**Example (from the running CFG).** Delete R→B. Then B's only predecessor is A, so idom(B) becomes A, and C (reached from A, from B, and from D inside its own loop) gets idom A. D and E keep idom C and D. B still has support from A, so this is the "reachable" case; the region to rebuild starts at NCD(R, B) = R, the root, so LLVM just recalculates the whole tree. In a large function the region is usually a small subtree.

The 2017 measurement that justified this: in a full-LTO `-O3` build of clang, 1,040,000 full recalculations took 28.8 s (2.54%) while 163,500 incremental updates took 0.6 s (0.05%) ([Kuderski 2017](https://llvm.org/devmtg/2017-10/slides/Kuderski-Dominator_Trees.pdf)). The paper's own experiments found DBS best overall and both DBS and its simpler cousin DSNCA faster than recomputing with simple LT in nearly all cases ([arXiv 1604.02711](https://arxiv.org/pdf/1604.02711)).

### Post-Dominator Trees and Infinite Loops

*A post-dominator tree needs a single root. LLVM invents a virtual exit, connects every real exit to it, and for infinite loops picks the block "furthest away" along some path as an extra root.*

LLVM's `PostDominatorTree` "always has a virtual root that represents a virtual CFG node that serves as a single exit from the function" ([GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html)). Its roots are found in two steps:

1. **Trivial roots**: blocks with no successors (returns, `unreachable`).
2. **Non-trivial roots**: blocks that cannot reach any exit (inside infinite loops). For each one not yet visited, follow successors forward as far as possible, take the *furthest away* block as a root, then DFS backwards from it. The comment says this "guarantees we get to the farthest away point along *some* path" and "also matches the GCC's behavior"; successor order is fixed by block order so that swapping a branch's successors does not change the tree.

Redundant roots are then removed, and if an incremental update changes the root set, the whole post-dominator tree is rebuilt. Infinite loops were brought into LLVM's post-dominator tree in 2017 ([D35851](https://reviews.llvm.org/D35851?id=108169)); since then every block has a post-dominator, though the choice inside an infinite loop is a convention, not a canonical answer.

### Verifying a Dominator Tree

*A tree is the dominator tree exactly when it has two properties: the parent property and the sibling property. Checking them directly is slow but simple, which is what makes it a good bug catcher.*

- **Parent property:** for every CFG edge $(v, w)$ with $v$ reachable, $v$ is a descendant of $w$'s tree parent.
- **Sibling property:** no two siblings in the tree dominate one another.

Georgiadis et al.'s Theorem 2.2 states that these two properties characterise the dominator tree ([arXiv 1604.02711](https://arxiv.org/pdf/1604.02711)). LLVM's `DT.verify()` first compares against a freshly built tree, then checks roots, reachability, levels and DFS numbers ($O(n \log n)$), then the parent property ($O(n^2)$, `Basic` level) and the sibling property ($O(n^3)$, `Full` level), noting "It is possible to verify the parent and sibling properties in linear time, but the algorithms are complex" ([GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html)). The linear-time route is certification with low-high orders ([Georgiadis and Tarjan](https://arxiv.org/pdf/1210.8303)). Cranelift keeps its old Cooper "simple, fast" implementation "as a baseline i.e. in verification" of the Semi-NCA one ([simple.rs](https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree/simple.rs.html)).

## ***Where It Is Now***
---
*As of December 2026: Semi-NCA has become the default in new and modernised compilers, LT survives in GCC, Go and rustc, and the active work is on memory layout and avoiding the tree when it is not needed.*

| Compiler | Construction | Updates | Notes |
|---|---|---|---|
| LLVM (IR and MIR) | Semi-NCA | DBS incremental + batch, `DomTreeUpdater` | Since 2017; also post-dominators with virtual root ([GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html)) |
| MLIR | LLVM's `DominatorTreeBase<Block>` per region, built lazily | Invalidate per region | Graph regions have no SSA dominance ([Dominance.h](https://mlir.llvm.org/doxygen/mlir_2IR_2Dominance_8h_source.html)) |
| GCC | Sophisticated LT, $O(e\,\alpha(e,v))$ | Manual idom fix-ups | Comment unchanged in current `dominance.cc` ([GCC](https://codebrowser.dev/gcc/gcc/dominance.cc.html)) |
| Go (`cmd/compile`) | Simple LT (`dominatorsLTOrig`) | Recompute | CHK `DominatorsSimple` kept; a TODO still asks to "benchmark and try to find criteria for swapping" ([dom.go](https://go.googlesource.com/go/+/HEAD/src/cmd/compile/internal/ssa/dom.go)) |
| rustc (MIR) | Simple LT, citing Georgiadis | Recompute | Special path for 1- and 2-block bodies ([rustc](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_data_structures/graph/dominators/mod.rs.html)) |
| Cranelift | Semi-NCA since PR #9603 (merged Jan 9 2025) | Recompute | Speedup "minor, but can be noticed on large functions"; old CHK kept for verification ([Zulip archive](https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20PR.20.239603.20Compute.20dominator.20tree.20using.20semi-NCA.2E.2E.2E.html), [dominator_tree.rs](https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree.rs.html)) |

**LLVM's 2024 to 2026 compile-time work.** Alexis Engelke's EuroLLVM 2025 talk listed dense block numbers ("add numbers for IR blocks (#101052) ⇝ faster dominator tree") and "-O0 compilation should not require a dominator tree" ([slides](https://llvm.org/devmtg/2025-04/slides/technical_talk/engelke_faster.pdf)). His Aug 2026 LLVM 23 report adds: the tree moved from per-node child vectors to a child-sibling representation (-0.13% instructions on stage2-O3), nodes now come from a bump allocator (-0.50%), and construction stopped materializing successor lists and stores predecessors as an edge list (-0.21% and -0.11%). He warns that child order must be preserved because "several passes depend on that," and that "the dominator tree representation remains rather inefficient," with much of construction time "purely spent on materializing the result" ([aengelke.net, Aug 21 2026](https://aengelke.net/llvm23-ct.html)). The current header confirms the `FirstChild`/`Sibling` fields, the bump allocator and a `BlockNumberEpoch` assertion that catches trees "used with outdated block numbers" ([GenericDomTree.h](https://llvm.org/doxygen/GenericDomTree_8h_source.html)).

**Other trends.**

- **Dominance beyond CFGs.** MLIR's graph regions and 2026 work on SSA without dominance in higher-order IRs (see [[SSA Form]], [[CPS and ANF]]) question whether a single CFG dominator tree is the right abstraction for every IR.
- **Cheaper loop info.** LLVM's `LoopInfo` and `CycleInfo` are now built by a single DFS rather than a dominator-tree walk ([[Loop-Nesting Forests]]), removing one reason to build dominators early.

## ***Trade-offs & Open Problems***
---
*There is no universally fastest algorithm; the choice is between code size, worst-case guarantees and how easily the algorithm extends to incremental updates.*

| Algorithm | Worst case | In practice | Code | Incremental story |
|---|---|---|---|---|
| Iterative (CHK) | Quadratic or worse | Fast on small CFGs; slower relative to others as graphs grow | About 20 lines | Re-run from scratch; easy to verify against |
| Simple LT | $O(m \log n)$ | Among the most consistently fast; "less sensitive to pathological instances" | Moderate | Hard |
| Sophisticated LT | $O(m\,\alpha(m,n))$ | Slower than simple LT and Semi-NCA in Georgiadis's experiments, despite the best bound | Most complex | Hard |
| Semi-NCA | $O(n^2)$ | Usually slightly faster than simple LT | Simple | Natural fit for DBS |
| Linear-time (pointer machine, DSU-based) | $O(m)$ | Not used in compilers | Complex | Some are self-certifying |

([Georgiadis 2005](https://www.cs.princeton.edu/techreports/2005/737.pdf), [CHK](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf), [LLVM](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html))

Open questions:

- **Hybrid construction.** LLVM's own header suggests "a hybrid algorithm that uses SLT to perform full constructions and SemiNCA for incremental updates" if quadratic cases appear; nobody has needed it yet.
- **Update API discipline.** Every pass that edits the CFG must report edits correctly; a missed update gives a stale tree and possible miscompiles. Expensive verification ($O(n^3)$) is only on in special builds, so [[Compiler Testing and Fuzzing]] is how these bugs are found. Cheap certification (low-high orders) has not been adopted by a production compiler as far as found.
- **Post-dominators in infinite loops.** The "furthest away" root is a heuristic that keeps results stable; a canonical choice would need SCC-style analysis, which the LLVM comment calls "expensive and does not always lead to a minimal set of roots."
- **Representation cost.** In 2026 the remaining cost in LLVM is materialising the tree, not the algorithm, which suggests flat, array-indexed trees keyed by block number.
- **Irreducible graphs.** Dominators are well defined on any CFG, but loops derived from them are not ([[Irreducible Control Flow]]); Ramalingam's acyclic reduction ties the two problems together.

## ***Resources***
---
*Primary papers first, then the source code that shows what compilers actually do.*

**Papers**
- [A Fast Algorithm for Finding Dominators in a Flowgraph](https://www.cs.princeton.edu/courses/archive/spring03/cs423/download/dominators.pdf): Lengauer and Tarjan, TOPLAS 1979.
- [A Simple, Fast Dominance Algorithm](https://www.cs.tufts.edu/comp/150FP/archive/keith-cooper/dom14.pdf): Cooper, Harvey and Kennedy, Rice University.
- [Linear-Time Algorithms for Dominators and Related Problems](https://www.cs.princeton.edu/techreports/2005/737.pdf): Georgiadis, PhD dissertation, Princeton 2005; ch. 2 is the experimental study and Semi-NCA. Journal version: [Finding Dominators in Practice](https://jgaa-v5.cs.brown.edu/index.php/jgaa/article/view/paper119), Georgiadis, Tarjan and Werneck, JGAA 10(1), 2006.
- [An Experimental Study of Dynamic Dominators](https://arxiv.org/pdf/1604.02711): Georgiadis, Italiano, Laura and Santaroni (ESA 2012; 2016 version); DBS.
- [On Loops, Dominators, and Dominance Frontiers](https://research.ibm.com/publications/on-loops-dominators-and-dominance-frontiers): Ramalingam, TOPLAS 2002.
- [Finding Dominators via Disjoint Set Union](https://arxiv.org/abs/1310.2118v1): Fraczak, Georgiadis, Miller and Tarjan, 2013.
- [Dominator Tree Certification and Independent Spanning Trees](https://arxiv.org/pdf/1210.8303): Georgiadis and Tarjan.
- [Loop Nesting Forests, Dominators, and Applications](https://collaborate.princeton.edu/en/publications/loop-nesting-forests-dominators-and-applications/): Georgiadis, Laura, Parotsidis and Tarjan, SEA 2014.
- [Linear-Time Pointer-Machine Algorithms for Path-Evaluation Problems on Trees and Graphs](https://arxiv.org/pdf/cs/0207061): Buchsbaum, Georgiadis, Kaplan, Rogers, Tarjan and Westbrook (arXiv 2002, revised 2006); linear time on a pointer machine for a family of problems that includes dominators.

**Compiler source and design notes**
- [LLVM GenericDomTreeConstruction.h](https://llvm.org/docs/doxygen/GenericDomTreeConstruction_8h_source.html), [GenericDomTree.h](https://llvm.org/doxygen/GenericDomTree_8h_source.html), [GenericDomTreeUpdater.h](https://llvm.org/docs/doxygen/GenericDomTreeUpdater_8h_source.html).
- LLVM history: [Semi-NCA commit r306437](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170626/464682.html), [Kuderski's July 2017 update](https://lists.llvm.org/pipermail/llvm-dev/2017-July/115530.html), [Dominator Trees talk, LLVM Dev Mtg 2017](https://llvm.org/devmtg/2017-10/slides/Kuderski-Dominator_Trees.pdf), [D35851 infinite loops in PostDominatorTree](https://reviews.llvm.org/D35851?id=108169).
- Compile time: [Engelke, Faster Compilation in LLVM 20 and Beyond (EuroLLVM 2025)](https://llvm.org/devmtg/2025-04/slides/technical_talk/engelke_faster.pdf), [Compile-Time Improvements in LLVM 23 (Aug 2026)](https://aengelke.net/llvm23-ct.html).
- [MLIR Dominance.h](https://mlir.llvm.org/doxygen/mlir_2IR_2Dominance_8h_source.html), [GCC dominance.cc](https://codebrowser.dev/gcc/gcc/dominance.cc.html), [Go dom.go](https://go.googlesource.com/go/+/HEAD/src/cmd/compile/internal/ssa/dom.go), [rustc dominators](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_data_structures/graph/dominators/mod.rs.html), [Cranelift dominator_tree.rs](https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree.rs.html) and [simple.rs](https://docs.wasmtime.dev/api/src/cranelift_codegen/dominator_tree/simple.rs.html).

**Explainers**
- [Dominator tree](https://maskray.me/blog/dominator-tree): MaskRay (Fangrui Song), Dec 2020; iterative, LT and Semi-NCA in C++, and LLVM's incremental updates.
- [Dominator (graph theory)](https://en.wikipedia.org/wiki/Dominator_(graph_theory)): Wikipedia, for history and definitions.

## ***Related Notes***
---
*Dominators are an input to most of the optimizer; these notes consume them or explain the graphs they are built on.*

- [[SSA Form]] — Dominance frontiers, φ placement and renaming in dominator-tree order.
- [[Loop-Nesting Forests]] — Natural loops from dominators; Ramalingam's forests reduce dominators to acyclic graphs.
- [[Irreducible Control Flow]] — Where dominator-based loop finding breaks down.
- [[Dataflow Analysis]] — Dominators as the textbook dataflow problem; reverse postorder iteration.
- [[Intermediate Representations]] — Basic blocks, CFGs and where the tree lives in an IR.
- [[Sea of Nodes]] — Global code motion schedules between dominator-tree bounds.
- [[Classic Optimizations]] — GVN, LICM and other passes that query dominance.
- [[Bounds Check Elimination]] — Dominating checks make later checks redundant.
- [[Register Allocation]] — SSA-based allocators color in dominator-tree order.
- [[LLVM]] — `DominatorTreeAnalysis`, pass preservation and the analysis manager.
- [[MLIR]] — Region-aware `DominanceInfo`.
- [[Branch Lowering and If-Conversion]] — Uses post-dominators to find join points.
- [[GPU Kernel Compilers]] — Post-dominators locate reconvergence points.
- [[Control Dependence and Program Dependence Graphs]] — Planned: control dependence from post-dominance frontiers.
- [[Control-Flow Structurization]] — Planned: structurizers walk the dominator and post-dominator trees.
- [[Jump Threading]] — Planned: a CFG-editing pass that must keep the dominator tree up to date.
- [[Compiler Testing and Fuzzing]] — How stale-tree and update bugs get found.
- [[CPS and ANF]] — Contification and dominance in higher-order IRs.
