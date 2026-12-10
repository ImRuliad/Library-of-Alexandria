---
tags:
  - compilers
  - optimization
  - control-flow
  - jump-threading
  - dfa-jump-threading
  - state-machines
  - code-duplication
  - llvm
  - gcc
  - coremark
  - irreducible-loops
status: complete
sources:
  - https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/pldi95.pdf
  - https://static.aminer.org/pdf/20170130/pdfs/pldi/0xzzobvqymligadas9oum1tc5hnpbhjk.pdf
  - https://arcb.csc.ncsu.edu/~mueller/cfopt.html
  - https://bibtex.github.io/PLDI-1997-BodikGS.html
  - https://www.cs.cmu.edu/~15411/slides/s25-25-cfg-opt.pdf
  - https://developers.redhat.com/blog/2019/03/13/intro-jump-threading-optimizations
  - https://llvm.org/docs/Passes.html
  - https://llvm.org/doxygen/JumpThreading_8cpp_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html
  - https://llvm.googlesource.com/llvm-project/+/0ba7bfc34fa292a34b31f6338464744b5cad58a3
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251027/1768597.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251110/1775945.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251117/1783335.html
  - https://github.com/llvm/llvm-project/issues/221391
  - https://github.com/llvm/llvm-project/issues/247035
  - https://github.com/llvm/llvm-project/issues/239409
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241209/1525391.html
  - https://github.com/rust-lang/rust/issues/165528
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://gcc.gnu.org/ml/gcc-patches/2014-11/msg00905.html
  - https://gcc.gnu.org/pipermail/gcc-bugs/2015-March/500743.html
  - https://gcc.gnu.org/pipermail/gcc/2021-June/236334.html
  - https://gcc.gnu.org/pipermail/gcc/2021-September/237398.html
  - https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/tree-ssa-threadbackward.cc
  - https://adamdoupe.com/publications/sailr-usenix2024.md
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol372-ecoop2026/LIPIcs.ECOOP.2026.18/LIPIcs.ECOOP.2026.18.pdf
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Shapes of the Same Idea|Three Shapes of the Same Idea]]
    - [[#When Is an Outcome Known on an Edge|When Is an Outcome Known on an Edge]]
    - [[#The Price - Duplication and Loop Shape|The Price - Duplication and Loop Shape]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#LLVM JumpThreading - Forward, One Block at a Time|LLVM JumpThreading - Forward, One Block at a Time]]
    - [[#DFA Jump Threading - Switch-in-a-Loop State Machines|DFA Jump Threading - Switch-in-a-Loop State Machines]]
    - [[#GCC - Backward Threaders on Ranger|GCC - Backward Threaders on Ranger]]
    - [[#A Measured Example|A Measured Example]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Jump threading removes a branch whose outcome is already decided on some incoming path, by giving that path its own copy of the code in between. It is cheap and common for ordinary branches, and dramatic (and risky) for `switch`-in-a-loop state machines, where the 2025 to 2026 LLVM default-on change is still producing bugs.*

- **What it is.** If a predecessor already fixes the value a branch tests, redirect that predecessor straight to the right successor. When a block sits between them, duplicate that block for the path ([LLVM Passes](https://llvm.org/docs/Passes.html): it looks for "distinct threads of control flow running through a basic block").
- **Why it pays.** A removed branch can't mispredict, and the straight-line path it leaves behind opens more folding. Aldy Hernandez estimates "for each runtime branch removed, two or three other runtime instructions" go too ([Red Hat, 2019](https://developers.redhat.com/blog/2019/03/13/intro-jump-threading-optimizations)).
- **What it costs.** Code size, and loop shape: threading around a loop header gives the loop a second entry, which makes it [[Irreducible Control Flow|irreducible]]. So both LLVM and GCC normally refuse to thread through loop headers.
- **The state-machine exception.** `while (1) switch (state)` loops are the one place where breaking loop shape on purpose wins: each case jumps straight to the next state's case. GCC has done this since its 2014 to 2015 "FSM threading" work (a "30% speedup on coremark", [Pop, 2014](https://gcc.gnu.org/ml/gcc-patches/2014-11/msg00905.html)). LLVM added a separate DFAJumpThreading pass in 2021, off by default ([commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html)).
- **Where it is now (Dec 2026).** LLVM's DFA pass is on by default at `-O2` since LLVM 23.1, citing 13% on CoreMark ([commit](https://llvm.googlesource.com/llvm-project/+/0ba7bfc34fa292a34b31f6338464744b5cad58a3)), and that change has brought open miscompiles (Rust 1.99, [#165528](https://github.com/rust-lang/rust/issues/165528); [#247035](https://github.com/llvm/llvm-project/issues/247035)) and a 90-minute compile hang ([#221391](https://github.com/llvm/llvm-project/issues/221391)). GCC rebuilt its threaders on the Ranger range engine in 2021 ([Hernandez](https://gcc.gnu.org/pipermail/gcc/2021-June/236334.html)).

## ***The Problem***
---
*Source code tests the same fact twice all the time, and the compiler sees both tests as separate branches joined by a merge block. Each extra test costs a branch slot and a chance to mispredict, and it hides facts from later passes.*

Three common sources of redundant branches:

| Source | Example | Why the second test is redundant |
|---|---|---|
| Flags set on one path and tested later | `if (x > 0) { flag = 1; ... } else flag = 0; g(); if (flag) ...` | Each predecessor of the second test already knows `flag` |
| Short-circuit operators | `if (a && b) ...; if (b \|\| c) ...` | Paths that know `b` true can skip the `b \|\| c` test ([Red Hat](https://developers.redhat.com/blog/2019/03/13/intro-jump-threading-optimizations)) |
| State machines | `for (;;) switch (state) { case A: state = B; break; ... }` | Every case knows exactly which case runs next, yet goes back through one shared `switch` |
| Leftovers from other passes | Empty blocks after critical-edge splitting, SSA destruction or code motion | "Jumps to jumps" ([CMU 15-411, 2025](https://www.cs.cmu.edu/~15411/slides/s25-25-cfg-opt.pdf)) |

The state-machine row is the expensive one. The shared `switch` becomes an indirect jump through a table, and one indirect jump that serves every state transition is hard for a branch predictor: its target depends on which state you came from, and the hardware only sees one jump site. Giving each case its own copy of the dispatch turns one unpredictable site into many predictable ones, or into direct jumps. (Interpreters do the same by hand with computed `goto`: see [[Quickening and Interpreter Specialization]].)

## ***Foundations***
---
*Jump threading is path-sensitive constant folding of branches. To do it the compiler needs three things: a branch whose condition depends on which way you arrived, a way to prove the condition on each incoming edge, and a budget for the code it must copy.*

### Three Shapes of the Same Idea

*The textbook forms go from free (retarget a jump) to costly (copy a block per path).*

The CMU compiler course lists them in this order ([15-411, Apr 2025](https://www.cs.cmu.edu/~15411/slides/s25-25-cfg-opt.pdf)):

1. **Jump to an empty jump.** `goto L1; L1: goto L2` becomes `goto L2`. Delete `L1` if nobody else uses it.
2. **Branch to an empty jump.** `if c goto L1 else L3; L1: goto L2` becomes `if c goto L2 else L3`. (Watch out for creating critical edges.)
3. **Jump to a branch whose outcome is known on this path.** The block tests `cond`, but this predecessor set `cond = true`. Redirect this predecessor straight to the true successor. Because the target block has other predecessors, the outcome is known *only along this path*, and any work in the block must be copied onto the new path.

Shapes 1 and 2 are clean-up, usually done by CFG simplification ([[Classic Optimizations]]). Shape 3 is what "jump threading" usually means. It is the branch version of [[Classic Optimizations#Partial Redundancy and Lazy Code Motion|partial redundancy elimination]]: the second test is redundant on some paths but not all, so you split the paths. Mueller and Whalley describe their 1995 algorithm in exactly those terms ([PLDI 1995](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/pldi95.pdf)).

In [[SSA Form]] the pattern is easy to spot: the tested value is a φ (or depends on one), and the φ's input from some predecessor is a constant.

```mermaid
flowchart LR
    subgraph Before
    A1["pred A: c = true"] --> M1["merge: x = φ(...); work(); br c"]
    B1["pred B: c = ?"] --> M1
    M1 --> T1["then"]
    M1 --> E1["else"]
    end
    subgraph After
    A2["pred A"] --> MA["work() copy; br then"]
    MA --> T2["then"]
    B2["pred B"] --> MB["merge: work(); br c"]
    MB --> T2
    MB --> E2["else"]
    end
```

### When Is an Outcome Known on an Edge

*The power of a jump threader is the power of the analysis that tells it a value on an edge. Constants through φs are the floor; value ranges and implied conditions are what modern threaders add.*

| Fact on the incoming edge | Lets you fold | LLVM machinery | GCC machinery |
|---|---|---|---|
| φ input is a constant | `br φ` or `switch φ` | `computeValueKnownInPredecessors` walks φs, casts, `and`/`or`/`xor`, compares, selects ([JumpThreading.cpp](https://llvm.org/doxygen/JumpThreading_8cpp_source.html)) | Backward threader walks PHI arguments ([tree-ssa-threadbackward.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/tree-ssa-threadbackward.cc)) |
| Value range on the edge | `x < 10` when the edge implies `x ∈ [0, 5]` | LazyValueInfo: `getConstantOnEdge`, `getPredicateOnEdge`, `getConstantRangeOnEdge` | Ranger's path solver (`path_range_query`) |
| An earlier dominating condition | `if (a > 5) ... if (a > 3)` | `processImpliedCondition` | Relation oracle in the path solver ([Hernandez, 2021](https://gcc.gnu.org/pipermail/gcc/2021-September/237398.html)) |
| Value of the dispatch variable through a loop | `switch (state)` after `state = 3` | DFAJumpThreading's path search | FSM paths in the backward threader |

These are [[Dataflow Analysis]] facts, but *edge-sensitive* ones: an ordinary analysis merges the two predecessors' facts at the join and loses exactly the information threading needs. That is why threaders query lazily, per edge, instead of reading a merged fixpoint. In [[Abstract Interpretation]] terms, threading is how you recover a little path sensitivity from a path-insensitive domain: you split the merge point so the join never happens.

### The Price - Duplication and Loop Shape

*Every thread copies the blocks between the decision and the redundant branch. That costs size, and if the path crosses a loop header, it costs loop structure too.*

- **Size.** Copies grow the binary and the instruction cache footprint. Mueller and Whalley's 1995 restructuring removed about 20.6% of executed conditional branches for about 16% more static instructions, and 70% more in the restructured loops ([PLDI 1995](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/pldi95.pdf)). Their 1992 companion, which copied code to remove *unconditional* jumps, grew code 49 to 57% on average ([PLDI 1992](https://static.aminer.org/pdf/20170130/pdfs/pldi/0xzzobvqymligadas9oum1tc5hnpbhjk.pdf)). Modern threaders cap copies at a handful of instructions per path.
- **Loop shape.** A loop with one header is a natural loop. Thread an edge *around* that header into the middle of the body and the loop has two entries: it is now [[Irreducible Control Flow|irreducible]], and natural-loop passes (LICM, unrolling, [[Vectorization]]) and loop-based [[Loop-Nesting Forests|loop forests]] stop working on it. LLVM's JumpThreading computes the targets of back edges up front so it won't thread across them: "We do not want jump threading to turn proper loop structures into irreducible loops" ([JumpThreading.cpp](https://llvm.org/doxygen/JumpThreading_8cpp_source.html)).
- **Structure for consumers.** Duplicated paths look like `goto`s to a decompiler. SAILR names jump threading among the GCC transformations that create most of the extra gotos in decompiled code ([SAILR, USENIX Security 2024](https://adamdoupe.com/publications/sailr-usenix2024.md); see [[Binary Lifting and Decompilation]]).

The rest of this note is about how real compilers draw those lines, and the one place (state machines) where both compilers deliberately cross them.

## ***How We Got Here***
---
*The idea came from 1990s back ends that copied code to delete branches, became a staple of SSA optimizers, and then split into two styles: a general per-block threader and a special one for state machines that is allowed to break loops.*

```mermaid
timeline
    1992 : Mueller and Whalley copy code to remove unconditional jumps (PLDI)
    1995 : Mueller and Whalley thread correlated conditional branches by replication (PLDI)
    1997 : Bodik, Gupta and Soffa eliminate correlated branches across procedures (PLDI)
    2014 : GCC FSM threading for PR 54742, "30% speedup on coremark"
    2015 : FSM threading miscompile PR 65177 during GCC 5
    2021 : GCC backward and VRP threaders move onto Ranger
         : LLVM adds DFAJumpThreading, off by default
    2025 : LLVM turns DFA jump threading on, reverts it, reapplies it
    2026 : LLVM 23.1 ships it on at -O2; miscompiles and a compile hang follow
```

- **Code replication in back ends (1992 to 1995).** Frank Mueller and David Whalley's VPO work first replaced unconditional jumps with copies of their targets, cutting executed instructions about 5.7% (SPARC) and 6.9% (68020) ([PLDI 1992](https://static.aminer.org/pdf/20170130/pdfs/pldi/0xzzobvqymligadas9oum1tc5hnpbhjk.pdf)). Their 1995 paper finds "correlations between branches caused by data dependencies" and replicates code so a later branch's outcome is known from an earlier one ([Mueller's summary](https://arcb.csc.ncsu.edu/~mueller/cfopt.html); [PLDI 1995](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/pldi95.pdf)).
- **Correlated branches across calls (1997).** Bodík, Gupta and Soffa extended correlated-branch elimination to work interprocedurally ([PLDI 1997](https://bibtex.github.io/PLDI-1997-BodikGS.html)). The idea that some branches are *correlated* and can be resolved by restructuring paths is the theory jump threading rests on.
- **SSA-era threaders.** Both GCC and LLVM grew general jump threaders. GCC ended up with several: a forward threader embedded in its dominator optimizer (DOM) and in value range propagation (VRP), plus a backward threader that walks definitions back from a branch ([Hernandez, 2021](https://gcc.gnu.org/pipermail/gcc/2021-June/236334.html)). LLVM has a single `-jump-threading` pass that runs twice in the `-O2` function simplification pipeline (see the pipeline listing in [[Classic Optimizations#How the Passes Feed Each Other|Classic Optimizations]]).
- **State machines and CoreMark (2012 to 2015).** GCC bug 54742, "Switch elimination in FSM loop", asked for exactly the CoreMark `core_state_transition` shape. Sebastian Pop adapted James Greenhalgh's earlier patch into an FSM path finder inside the backward threader and reported a "30% speedup on coremark" ([gcc-patches, Nov 2014](https://gcc.gnu.org/ml/gcc-patches/2014-11/msg00905.html)). It shipped in the GCC 5 cycle and promptly produced a miscompile: threading a path containing a diamond broke the "single entry property" the region copier needed ([PR 65177](https://gcc.gnu.org/pipermail/gcc-bugs/2015-March/500743.html)).
- **GCC moves to Ranger (2021).** Aldy Hernandez replaced the backward threader's path discovery with a solver on GCC's on-demand range engine. On his branch the new backward threader found 89.6% more threads and all threaders together 6.7% more, at 1.38% compile time ([gcc list, Jun 2021](https://gcc.gnu.org/pipermail/gcc/2021-June/236334.html)). He then moved VRP's threader onto the same solver ([Sep 2021](https://gcc.gnu.org/pipermail/gcc/2021-September/237398.html)).
- **LLVM's DFA pass (2021).** Because "the current JumpThreading pass does not jump thread loops since it can result in irreducible control flow that harms other optimizations", Alexey Zhikhartsev, Justin Kreiner and Ehsan Amiri added a separate DFAJumpThreading pass for switch-in-a-loop state machines, citing CoreMark's `core_state_transition`. It was off by default (`-enable-dfa-jump-thread`) ([commit 02077da, Jul 2021](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html)).
- **Default on (2025 to 2026).** See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Three implementations cover the design space: LLVM's general threader (forward, guided by LazyValueInfo, never crosses loop headers), LLVM's DFA threader (searches whole loop paths for switch state machines), and GCC's backward threaders (start at a branch and solve ranges backwards along candidate paths).*

### LLVM JumpThreading - Forward, One Block at a Time

*For each block ending in a branch or switch, ask: for which predecessors is the condition already known? Then copy this block into those predecessors' paths, if it is small enough.*

The pass's per-block driver, `processBlock`, tries a fixed list of local rewrites, in order: merge the block into a single predecessor, unfold selects, handle guards, fold constant or `undef` terminators, partial redundancy for loads, thread "threadable" edges, thread branches on φs or `xor`s, and implied conditions ([JumpThreading.cpp](https://llvm.org/doxygen/JumpThreading_8cpp_source.html)). The key query is `computeValueKnownInPredecessors`, which walks use-def chains (through φs, casts, `freeze`, boolean ops, compares and selects) and asks LazyValueInfo for edge facts. Its comment states the goal: "If there are any predecessors whose control can be threaded through to a successor, transform them now."

**Limits** (from the same file, LLVM main, Dec 2026):

| Knob | Value | Meaning |
|---|---|---|
| Default block duplication threshold | 6 | Max cost of the block copied per thread |
| With `minsize` | 3 | Smaller when optimizing for size |
| Block ends in `switch` | cost bonus 6 | "Threading through a switch statement is particularly profitable" |
| Block ends in `indirectbr` | cost bonus 8 | Same idea, more so |
| Non-intrinsic call in the block | +3 each | Calls are expensive to copy |
| Loop headers | never threaded across | Avoid creating irreducible loops |

**Worked example**, run locally with LLVM 18's `opt` (`sroa,instcombine`, then `jump-threading`; metadata trimmed):

```c
void g(void); void hot(void); void cold(void);
void f(int x, int *p) {
  int flag;
  if (x > 0) { flag = 1; *p = 1; } else { flag = 0; }
  g();
  if (flag) hot(); else cold();
}
```

Before. InstCombine has already noticed that `flag` is just `x > 0`, so block `%6` re-tests `%3`, a value its predecessors both decided:

```llvm
  %3 = icmp slt i32 %0, 1
  br i1 %3, label %5, label %4
4:                                   ; x > 0
  store i32 1, ptr %1
  br label %6
5:                                   ; x <= 0
  br label %6
6:                                   ; merge
  call void @g()
  br i1 %3, label %8, label %7      ; same test again
7:
  call void @hot()
  br label %9
8:
  call void @cold()
  br label %9
9:
  ret void
```

After `jump-threading`. Block `%6` (one call plus the branch, under the threshold) is copied into each predecessor, and the second test is gone:

```llvm
  %3 = icmp slt i32 %0, 1
  br i1 %3, label %5, label %4
4:
  store i32 1, ptr %1
  call void @g()
  call void @hot()
  br label %6
5:
  call void @g()
  call void @cold()
  br label %6
6:
  ret void
```

One call to `g` was duplicated to save one conditional branch per execution. In the full `-O2` pipeline SimplifyCFG gets there first on this input (it folds a branch whose value is known in a predecessor when the block in between is small), which is a good reminder that threading is spread across passes, not owned by one.

### DFA Jump Threading - Switch-in-a-Loop State Machines

*Find a `switch` inside a loop whose condition is the state variable, find loop paths along which the next state is a constant, and duplicate each path so it ends with a direct jump to the next state's case. This deliberately makes the loop irreducible.*

The 2021 commit describes the transform: "Each case gets its own latch block, which then branches directly to the correct block for the next state", so a switch-based machine performs like a hand-written `goto` one ([commit 02077da](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html)). Steps, in outline:

1. **Find candidates.** A `switch` in a loop whose condition is a φ in the loop header, whose incoming values are constants or `select`s of constants. A state that comes from anything else (a load, a `zext`) made LLVM 18 give up on the whole switch as "not predictable" (the remark it printed, in a local test, for a 0/1 state variable that InstCombine had turned into a `zext`). Since December 2024 the pass skips such values and still threads the predictable paths, after perlbench in SPEC2006 stopped being threaded ([PR #119774](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241209/1525391.html)).
2. **Unfold selects.** `state = c ? 3 : 4` becomes a branch, so each arm carries a constant. These show up as `si.unfold.*` blocks.
3. **Enumerate threading paths.** For each constant state, the path from where it is set, round the back edge, to the switch. Limits: `-dfa-max-path-length` (20 blocks) and `-dfa-cost-threshold` (50) ([commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html)).
4. **Duplicate and redirect.** Clone the blocks on each path (`.jt<N>` suffixes), make each clone branch directly to the case for its known state, and repair SSA.

Run locally on a 4-state "count characters inside `/* */` comments" scanner (`clang 18 -O2` versus `-O2 -mllvm -enable-dfa-jump-thread`), the pass printed `remark: Switch statement jump-threaded.`, and the IR for the case that sees `*` inside a comment changed from "set state, go back to the switch" to:

```llvm
23:                                   ; case COMMENT
  %25 = add nsw i32 %.014, 1          ; n++
  %26 = icmp eq i8 %24, 42            ; '*' ?
  br i1 %26, label %32, label %si.unfold.false2
32:                                   ; next state is STAR, known
  %.19.jt4 = phi i32 [ 4, %23 ]
  %33 = getelementptr inbounds i8, ptr %.0106, i64 1
  br label %4                         ; copy of the loop header for state 4
4:
  ...
  %.not.jt4 = icmp eq i8 %5, 0        ; end of string?
  br i1 %.not.jt4, label %40, label %13
13:
  br label %27                        ; straight to case STAR, no switch
```

The generated x86 went from one indirect `jmp *` through a jump table to none, with 207 bytes of text instead of 192.

```mermaid
flowchart TB
    subgraph Before["Before: one dispatch"]
    H["loop header"] --> S{"switch state"}
    S --> C1["CODE"] --> L["latch"]
    S --> C2["SLASH"] --> L
    S --> C3["COMMENT"] --> L
    S --> C4["STAR"] --> L
    L --> H
    end
    subgraph After["After: each state jumps to its successor"]
    C3b["COMMENT"] -->|"'*'"| H4["header copy (state=STAR)"] --> C4b["STAR"]
    C3b -->|"else"| H3["header copy (state=COMMENT)"] --> C3b
    C4b -->|"'/'"| H1["header copy (state=CODE)"]
    C4b -->|"else"| H3
    end
```

The copies of the loop header are new entries into the loop body: the result is irreducible on purpose. Where it runs matters. In LLVM 18's `-O2` pipeline with the flag on, `dfa-jump-threading` sits in the function simplification pipeline after the first loop group (LICM, trivial unswitching, `indvars`, full unrolling) and just before the second `jump-threading`, but before the loop vectorizer and runtime unroller (local `opt -print-pipeline-passes` run). So those later loop passes do see the irreducible result; a state-machine loop is rarely a vectorization candidate anyway.

### GCC - Backward Threaders on Ranger

*GCC starts from the branch and walks backwards through definitions and PHIs, collecting candidate paths and asking a range solver whether the branch is decided along each one.*

From `tree-ssa-threadbackward.cc` on GCC trunk ([source](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/tree-ssa-threadbackward.cc)):

- **Discovery.** For each block ending in `GIMPLE_COND`, `GIMPLE_SWITCH` or `GIMPLE_GOTO`, seed a set of "interesting" SSA names (those the branch uses), and recurse into predecessors. When an interesting name is defined by a PHI, the matching PHI argument becomes interesting on that incoming edge. At each step the `path_range_query` solver, built on the Ranger range engine, is asked which outgoing edge the path takes.
- **Passes.** `ethread` (early, optimizing for size), `thread` (speed, does not resolve unknown names) and `threadfull` (speed, fully resolves). In a local GCC 13.3 `-O2` dump the pipeline ran `ethread`, `threadfull1`, `thread1`, `dom2`, `thread2`, `dom3` and `threadfull2`, with DOM still doing some forward threading.
- **Profitability.** Count the instructions a path would copy, minus the jump it removes. Reject when it reaches `max-fsm-thread-path-insns`, or when the scaled count reaches `max-jump-thread-duplication-stmts`, or when optimizing for size and more than one instruction would be copied. A switch or computed goto on the path is only allowed if the thread also removes a multiway branch.
- **Irreducible loops.** The source states the policy plainly: "We avoid creating irreducible inner loops unless we thread through a multiway branch, in which case we have deemed it worth losing other loop optimizations later." A thread that would do so early, without removing a multiway branch, is rejected. That clause is GCC's FSM threading: the same pass, with an exception for switches.

The design difference from LLVM: GCC has *one* backward engine whose cost model includes a state-machine exception, while LLVM keeps the general pass loop-safe and puts state machines in a separate, opt-in (now default) pass.

### A Measured Example

*On one small scanner and one machine, DFA jump threading cut run time by about a quarter for 8% more code. Treat this as an illustration, not a benchmark.*

The 4-state comment scanner above, run 5 times over 200 MB of random text drawn from `ab/*c*/ \n`, best time per binary, on a shared 4-vCPU Intel Xeon cloud VM (Dec 2026, local run):

| Build | Indirect jumps | `.text` bytes | Best time |
|---|---|---|---|
| clang 18 `-O2` | 1 | 192 | 739 ms |
| clang 18 `-O2 -mllvm -enable-dfa-jump-thread` | 0 | 207 | 533 ms |
| GCC 13.3 `-O2` | 0 | 220 | 452 to 577 ms over repeats |

The clang pair is the clean comparison (same compiler, one flag). The GCC row shows that GCC 13 already threads this machine at `-O2`. Repeated GCC runs varied by about 25% on this shared machine, which is why the rule in [[Compiler Benchmarking Methodology]] about quiet machines and repeated runs matters for any claim like this.

## ***Where It Is Now***
---
*As of December 2026, LLVM 23 ships DFA jump threading on at -O2 and is working through the miscompiles and compile-time cliffs that exposed. GCC's Ranger-based threaders are stable; the open GCC work is consolidating its several threaders.*

- **LLVM: on by default since 23.1.** The PR to enable it was approved on 1 November 2025, with the compile-time tracker showing it "essentially free" but some files in llvm-opt-benchmark regressing "up to 20%" ([nikic, llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251027/1768597.html)). It landed on 4 November 2025 citing a 13% CoreMark gain on an Intel i9-11900K and 15% on a KunMingHu FPGA, and saying GCC and Intel's ICX already enable equivalent threading at `-O2` ([commit 0ba7bfc](https://llvm.googlesource.com/llvm-project/+/0ba7bfc34fa292a34b31f6338464744b5cad58a3)). It was reverted on 10 November ([revert PR #167352](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251110/1775945.html); the archived page gives no reason) and a reapply, PR #169183, was approved on 23 November ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251117/1783335.html)). A bisect places the reapply, commit `ebb9d0eecb19`, between LLVM 22.1.8 and 23.1.0 ([#221391](https://github.com/llvm/llvm-project/issues/221391)). The LLVM 23.1 release notes do not mention it ([notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)), so many users will meet it only through its bugs.
- **Miscompiles.** Rust 1.99 (LLVM 23.1.1) miscompiles safe code at `opt-level=2`, including a `BTreeSet::take` returning the wrong element; `-C llvm-args=-enable-dfa-jump-thread=false` fixes it; open, P-high, as of the issue page ([rust#165528](https://github.com/rust-lang/rust/issues/165528), opened 5 Nov 2026). Its likely root cause is tracked as [#239409](https://github.com/llvm/llvm-project/issues/239409) (opened 5 Nov 2026): when two blocks in a row both set the state, threading the path decided by the second definition also redirects copies that still carry the first, so a joined path branches unconditionally to the wrong case. The reporter reproduces it on LLVM 18.1.3, 22.1 and 23.1.1, so the bug is old and the default switch only exposed it; fix PR #241067 is open. A separate wrong-code bug, where "unfolding a chain of selects on the state sends a path to the wrong next state", reproduces with `opt -passes=dfa-jump-threading` on LLVM 20 through trunk, so it predates the default switch but now reaches every `-O2` build; a fix is proposed in PR #247559 ([#247035](https://github.com/llvm/llvm-project/issues/247035), opened 30 Nov 2026, open).
- **Compile-time cliff.** Dovecot's JSON generator test compiles in 0.8 s with clang 22.1.8 and ran over 90 minutes with 23.1.0 at `-O2`. The bisect points at the DFA default, but the time goes into ScalarEvolution from later loop passes on the reshaped IR, not into the DFA pass itself ([#221391](https://github.com/llvm/llvm-project/issues/221391)). This is the classic second-order cost of threading: the duplicated, irreducible CFG is legal but unusual, and later passes were tuned on natural loops.
- **GCC.** The 2021 plan to run one Ranger-based backward threader and shrink threading in DOM and VRP has largely played out: trunk has `ethread`, `thread` and `threadfull` built on `path_range_query` ([source](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/tree-ssa-threadbackward.cc)). DOM still registers forward threads in GCC 13 (local dump above).
- **Other ways to kill branches.** MERIT (ECOOP 2026) attacks the same misprediction cost from the opposite side: instead of duplicating paths, it aligns and merges similar instructions from both arms so one path runs without the branch, with a 1.52x geomean on microbenchmarks but only about 1.01x on SPEC, SQLite and pyperformance with PGO picking functions ([Li et al.](https://drops.dagstuhl.de/storage/00lipics/lipics-vol372-ecoop2026/LIPIcs.ECOOP.2026.18/LIPIcs.ECOOP.2026.18.pdf)). Its related-work section places itself against Mueller and Whalley and Bodík et al., the jump threading lineage. See [[Branch Lowering and If-Conversion]] and [[Predication and Conditional Faulting]].

## ***Trade-offs & Open Problems***
---
*Threading trades code size and loop structure for fewer branches. The general case is well tuned; the state-machine case shows how a big benchmark win can carry correctness and compile-time risk into every program.*

| Decision | Benefit | Cost |
|---|---|---|
| Thread a small block | One fewer branch per execution, more folding downstream | A few copied instructions |
| Thread across a loop header | Can remove a per-iteration branch | Irreducible loop: LICM, unrolling, vectorization and [[Loop-Nesting Forests\|LoopInfo]] give up on it |
| Thread a switch state machine | 13% to 30% on CoreMark-style code | Size, irreducible CFG, new path-sensitive bugs, slow later passes |
| Run threading early | Exposes facts to inlining and GVN | Can hide loop shape from loop passes |
| Run threading late | Loops already optimized | Fewer downstream simplifications |

- **CoreMark pressure.** Both GCC's 2014 FSM work and LLVM's 2021 and 2025 changes name CoreMark's `core_state_transition` as their target. One function in one embedded benchmark has driven a decade of work in two compilers, which is worth knowing when reading CoreMark numbers (see [[Compiler Benchmarking Methodology]]).
- **Correctness.** Path duplication must rename every value along the path and repair SSA at every exit. In both compilers, miscompiles in the state-machine threader surfaced soon after it reached default builds (GCC 5's [PR 65177](https://gcc.gnu.org/pipermail/gcc-bugs/2015-March/500743.html), LLVM 23's [#165528](https://github.com/rust-lang/rust/issues/165528) and [#247035](https://github.com/llvm/llvm-project/issues/247035)). Differential fuzzing found the LLVM ones ([[Compiler Testing and Fuzzing]]); translation validation of CFG-duplicating passes is still harder than for peepholes ([[Translation Validation]]).
- **Side channels.** Duplicating paths so a known condition skips work can create secret-dependent control flow in code that was written to be constant-time ([[Constant-Time Code Generation]]).
- **Decompilers and structured targets.** Threaded code is harder to read back into source shape ([[Binary Lifting and Decompilation]]) and harder to lower to structured targets like [[WebAssembly]], which must undo irreducibility (see [[Control-Flow Structurization]]).
- **Open questions.** Can one engine serve both general and state-machine threading, as GCC's does, without LLVM's separate pass? Can the cost model see branch *predictability* (from [[Profile-Guided Optimization|profiles]] or [[Microarchitectural Performance Models|models]]) rather than counting instructions, so it duplicates only where the hardware actually mispredicts? And can later passes be made robust to irreducible CFGs, rather than everything upstream avoiding them?

## ***Resources***
---
*Start with the CMU slides for the shapes and the Red Hat post for GCC's view, then the LLVM DFA commit message and GCC's backward threader source. The 1995 Mueller and Whalley paper is the clearest statement of the idea.*

**Papers**
- Mueller and Whalley, [Avoiding Unconditional Jumps by Code Replication](https://static.aminer.org/pdf/20170130/pdfs/pldi/0xzzobvqymligadas9oum1tc5hnpbhjk.pdf) (PLDI 1992).
- Mueller and Whalley, [Avoiding Conditional Branches by Code Replication](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/pldi95.pdf) (PLDI 1995); [project summary](https://arcb.csc.ncsu.edu/~mueller/cfopt.html).
- Bodík, Gupta and Soffa, [Interprocedural Conditional Branch Elimination](https://bibtex.github.io/PLDI-1997-BodikGS.html) (PLDI 1997, pp. 146 to 158).
- Li et al., [MERIT: Eliminate Branches by Melding IR Instructions](https://drops.dagstuhl.de/storage/00lipics/lipics-vol372-ecoop2026/LIPIcs.ECOOP.2026.18/LIPIcs.ECOOP.2026.18.pdf) (ECOOP 2026).
- [SAILR](https://adamdoupe.com/publications/sailr-usenix2024.md) (USENIX Security 2024), on which optimizations create gotos for decompilers.

**LLVM**
- [Pass reference](https://llvm.org/docs/Passes.html); [JumpThreading.cpp](https://llvm.org/doxygen/JumpThreading_8cpp_source.html).
- DFAJumpThreading: [original commit (2021)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210726/942312.html); [enable by default (Nov 2025)](https://llvm.googlesource.com/llvm-project/+/0ba7bfc34fa292a34b31f6338464744b5cad58a3); [approval](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251027/1768597.html); [revert](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251110/1775945.html); [reapply](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251117/1783335.html).
- 2026 issues: [#221391 compile hang](https://github.com/llvm/llvm-project/issues/221391); [#239409](https://github.com/llvm/llvm-project/issues/239409) and [#247035](https://github.com/llvm/llvm-project/issues/247035) wrong code; [PR #119774, partial threading](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241209/1525391.html); [rust#165528](https://github.com/rust-lang/rust/issues/165528).

**GCC**
- [tree-ssa-threadbackward.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/tree-ssa-threadbackward.cc) (trunk).
- Aldy Hernandez: [Intro to jump threading optimizations](https://developers.redhat.com/blog/2019/03/13/intro-jump-threading-optimizations) (2019); [replacing the backwards threader](https://gcc.gnu.org/pipermail/gcc/2021-June/236334.html) and [the VRP threader](https://gcc.gnu.org/pipermail/gcc/2021-September/237398.html) (2021).
- FSM threading: [Pop's patch, Nov 2014](https://gcc.gnu.org/ml/gcc-patches/2014-11/msg00905.html); [PR 65177 miscompile](https://gcc.gnu.org/pipermail/gcc-bugs/2015-March/500743.html).

**Courses**
- CMU 15-411, [CF Optimizations and Instruction Scheduling](https://www.cs.cmu.edu/~15411/slides/s25-25-cfg-opt.pdf) (Titzer and Goldstein, Apr 2025).

## ***Related Notes***
---
*The vault notes nearest to Jump Threading: the analyses it relies on, the loop structure it can break, and the other ways compilers remove branches.*

- [[Classic Optimizations]] — CFG simplification, PRE and the pass pipeline that runs jump threading twice.
- [[Irreducible Control Flow]] — What threading across a loop header creates, and how compilers cope.
- [[Loop-Nesting Forests]] — LoopInfo and CycleInfo, which see the loops threading reshapes.
- [[Dominator Tree Algorithms]] — Planned: dominance, which threaders must update after duplicating blocks.
- [[Control-Flow Structurization]] — Planned: turning threaded, irreducible CFGs back into structured control flow.
- [[SSA Form]] — φ nodes, where threading opportunities show up, and the SSA repair duplication needs.
- [[Dataflow Analysis]] — Edge facts versus merged facts, the reason threaders query lazily.
- [[Abstract Interpretation]] — Value ranges, the domain behind LazyValueInfo and Ranger.
- [[Branch Lowering and If-Conversion]] — The other way to remove branches: selects and predication instead of duplication.
- [[Predication and Conditional Faulting]] — Hardware support for running both paths instead.
- [[Loop Optimizations]] — The natural-loop passes that threading must not break.
- [[Vectorization]] — Needs reducible, simple loops.
- [[Code Layout]] — Where the duplicated blocks end up, and their i-cache cost.
- [[Profile-Guided Optimization]] — Profiles that could tell a threader which branches actually mispredict.
- [[Microarchitectural Performance Models]] — Misprediction costs that make threading pay.
- [[Quickening and Interpreter Specialization]] — Planned: interpreters do by hand (computed goto) what DFA threading does for `switch` loops.
- [[Regular Expression Engines]] — DFAs and scanners, the code shape DFA jump threading targets.
- [[Lexing and Parsing]] — Hand-written lexers are switch-in-a-loop state machines.
- [[Compiler Benchmarking Methodology]] — Why a CoreMark win needs care, and why noisy machines mislead.
- [[Compiler Testing and Fuzzing]] — How the DFA miscompiles were found.
- [[Translation Validation]] — Checking CFG-duplicating passes is harder than checking peepholes.
- [[Constant-Time Code Generation]] — Path duplication can introduce secret-dependent branches.
- [[Binary Lifting and Decompilation]] — SAILR undoes jump threading to recover gotos-free code.
- [[WebAssembly]] — A structured target that must undo irreducibility.
- [[LLVM]] — The pass manager and pipelines where both threaders run.
- [[Pattern Matching Compilation]] — rustc's backtracking match lowering leaves redundant re-tests that later MIR passes remove.
