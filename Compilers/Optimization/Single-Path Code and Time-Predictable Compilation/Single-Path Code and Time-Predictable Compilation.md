---
tags:
  - compilers
  - optimization
  - real-time
  - embedded
  - timing
  - predication
  - wcet
  - patmos
  - side-channels
status: complete
sources:
  - https://www.cs.york.ac.uk/rts/publications/Puschner2002.html
  - https://link.springer.com/chapter/10.1007/978-0-387-35599-3_17
  - https://core.ac.uk/download/62918963.pdf
  - https://researchr.org/publication/ProkeschHP15/bibtex
  - https://bibtex.github.io/LCTES-2013-HuberPP.html
  - https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf
  - https://repositum.tuwien.at/handle/20.500.12708/219941
  - https://drops.dagstuhl.de/opus/volltexte/2017/7310/pdf/OASIcs-WCET-2017-6.pdf
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/175647/1/Platzer%20Michael%20-%202023%20-%20Predictable%20and%20Performant%20Computer%20Architectures%20for...pdf
  - https://www.tuhh.de/es/esd/research/wcc/optimizations/scratchpad-allocation
  - https://www.tuhh.de/es/esd/research/wcc
  - https://arxiv.org/abs/2104.10749v1
  - https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf
  - https://arxiv.org/html/2504.05718v1
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Execution Time as a Sum Over Blocks|Execution Time as a Sum Over Blocks]]
    - [[#Predicates From Control Dependence|Predicates From Control Dependence]]
    - [[#What One Path Does Not Fix|What One Path Does Not Fix]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Conditionals - If-Conversion Everywhere|Conditionals - If-Conversion Everywhere]]
    - [[#Loops - Always Run to the Bound|Loops - Always Run to the Bound]]
    - [[#Calls - Always Call, Pass the Predicate|Calls - Always Call, Pass the Predicate]]
    - [[#A Worked Example on x86|A Worked Example on x86]]
    - [[#Constant Execution Time - Compensating Memory Accesses|Constant Execution Time - Compensating Memory Accesses]]
    - [[#Making Single-Path Code Fast|Making Single-Path Code Fast]]
    - [[#Flow Facts Through the Compiler - PML and platin|Flow Facts Through the Compiler - PML and platin]]
    - [[#The Other Road - WCET-Aware Optimization and Scratchpads|The Other Road - WCET-Aware Optimization and Scratchpads]]
    - [[#Same Machinery, Other Goals - Constant Time and SIMD|Same Machinery, Other Goals - Constant Time and SIMD]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Single-path code is a compiler transformation that gives a program exactly one execution path: every branch becomes predicated straight-line code, every loop runs to its bound, every call always happens. On hardware whose instruction timing doesn't depend on data, that makes the run time the same for every input, so one measurement is the worst case.*

- **What it is.** Peter Puschner and Alan Burns proposed in 2002 that real-time code be written, or compiled, so that it has only one possible path; then path analysis disappears and the [[Worst-Case Execution Time Analysis|WCET]] can be found by running the code once and timing it ([Puschner and Burns, WORDS 2002](https://www.cs.york.ac.uk/rts/publications/Puschner2002.html)). Puschner argued the same year that any code a WCET analyzer can bound can be converted this way ([Puschner, DIPES 2002](https://link.springer.com/chapter/10.1007/978-0-387-35599-3_17)).
- **How a compiler does it.** Three conversions, all built on [[Predication and Conditional Faulting|predication]]: *if-conversion* puts both arms of every branch in sequence, each guarded by a predicate; *loop conversion* makes every loop run its maximum iteration count, with surplus iterations disabled; *function conversion* always makes the call and passes a predicate that switches the body on or off ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)). The reference implementation is the LLVM-based compiler for the **Patmos** processor from the T-CREST project.
- **Why it isn't free.** Every input now pays for the longest path, plus predicate bookkeeping. One path is also not yet constant time: a disabled load that skips memory still makes timing vary, so the compiler must add **compensating accesses** to reach true constant execution time.
- **What this note shows.** A 64-element search compiled by GCC 13 at `-O2`: the early-exit version takes 38 to 86 timestamp ticks depending on where the key is; the hand-converted single-path version takes 156 to 164 ticks for every input, the same instructions every time, and is about two to four times slower.
- **Late 2026:** the single-path line has its summary paper ([Maroun, Schoeberl, Puschner, ISORC 2025](https://repositum.tuwien.at/handle/20.500.12708/219941)): with predicate-aware register allocation, repetition dominance and dual-issue scheduling, constant-time code is "mostly competitive" with conventionally WCET-analyzed code and sometimes faster. The same authors' 2025 survey still finds it slower than analyzed code for all but two application benchmarks and the compiler immature ([Schoeberl et al. 2025](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf)). The transformation's closest living relative is in security: compilers that linearize secret-dependent control flow for [[Constant-Time Code Generation|constant-time crypto]].

---

## ***The Problem***

---

*A hard real-time task is only safe if its worst case fits the deadline, and finding the worst case of branchy code on real hardware is the hardest part of timing analysis. Single-path code attacks the problem at its root: remove the choice of paths.*

A control task in a car or an aircraft runs every few milliseconds and must finish before its deadline every time. [[Worst-Case Execution Time Analysis]] produces the bound that proves it, and its hardest steps are the ones that deal with *which path runs*: rebuilding the control-flow graph, bounding loops, pruning infeasible paths, and finding the longest path with integer linear programming. The path also drives the hardware state (what's in the cache, what the pipeline holds), so path uncertainty and hardware uncertainty multiply.

Measurement can't replace analysis for branchy code: a rare input that takes a slow path may never show up in tests. The [[Worst-Case Execution Time Analysis|WCET note]] shows a 1-in-a-million slow path that 100,000 random runs never hit.

Puschner's idea was to stop analyzing paths and instead **remove them**. If every input executes the same instruction sequence, there is nothing to search: the worst case is the only case. The cost moves from the analyzer to the compiler and the run time.

| Approach | Where the work goes | What you get |
|---|---|---|
| Ordinary code + static WCET analysis | Analyzer models paths and hardware | A safe but often pessimistic bound |
| Ordinary code + measurement | Test campaign | An estimate, not a bound |
| [[#The Other Road - WCET-Aware Optimization and Scratchpads|WCET-aware compilation]] | Compiler shortens the worst-case path | A lower bound, still analyzed |
| **Single-path code** | Compiler removes input-dependent control flow | One path; with predictable hardware, a measured constant time |

---

## ***Foundations***

---

*Three ideas carry the whole technique: run time is a sum of block costs times block counts, predicates are computed from control dependence, and a single path fixes the counts but not the costs.*

### Execution Time as a Sum Over Blocks

*Single-path code makes every block's execution count independent of the input; constant-time hardware makes every block's cost independent too.*

For a program with basic blocks $B$, an input $x$, a per-execution cost $c_b(x)$ for block $b$ and an execution count $n_b(x)$:

$$T(x) = \sum_{b \in B} c_b(x)\, n_b(x)$$

*In words: total time is how often each block runs times how long it takes each time.* WCET analysis has to maximize this over all inputs, which means bounding both factors. Single-path code makes $n_b(x) = n_b$ for every block, a constant set by the loop bounds. If the processor also makes $c_b(x) = c_b$ (no data-dependent instruction latency, no cache that the path could warm differently), then $T(x)$ is the same for every $x$, and one run measures it. This is the same sum the IPET formulation in [[Worst-Case Execution Time Analysis]] maximizes; single-path code makes the maximization trivial.

### Predicates From Control Dependence

*A block's predicate is the condition under which the original program would have run it, and control dependence says what that condition is.*

A block $b$ is control dependent on an edge $a \to s$ if taking that edge decides whether $b$ runs (formally: $b$ post-dominates $s$ but not $a$). Blocks with the same control dependences run under the same condition, so they share one predicate. If $a$ ends in a branch on condition $c$ and $s$ is its true successor, then

$$p_b = p_a \wedge c$$

*In words: b runs exactly when its controlling branch ran and went the right way.* Prokesch, Huber and Puschner built their converter on the classic RK algorithm of Park and Schlansker for predicated execution: group blocks into classes by control dependence, give each class a predicate, set predicates to false at an artificial entry, then lay the guarded blocks out in topological order as one linear sequence ([Prokesch, Huber, Puschner, WCET 2014](https://core.ac.uk/download/62918963.pdf)). Computing this needs the post-dominator tree from [[Dominator Tree Algorithms]]; the same predicates appear in [[Predication and Conditional Faulting]] (hyperblocks) and in SSA form as Psi-functions ([[SSA Form]]).

### What One Path Does Not Fix

*One instruction sequence is necessary for constant time but not sufficient: the hardware must give every instruction, enabled or disabled, an input-independent cost.*

The 2014 converter states the hardware assumptions plainly: every instruction can be predicated, a disabled instruction changes no register or memory state, and instruction latency must not depend on operand values, the predicate included ([WCET 2014](https://core.ac.uk/download/62918963.pdf)). Three things break that on ordinary chips:

- **Memory.** A disabled load that doesn't go to memory is faster than an enabled one; a cache makes an access fast or slow depending on what ran before.
- **Variable-latency instructions.** Division and some multipliers finish early on small operands (the same problem [[Constant-Time Code Generation]] faces with secret-dependent operands).
- **Speculation and out-of-order execution.** Timing depends on overlap with neighbors; on such cores a locally faster step can make the whole run slower (a timing anomaly).

That is why single-path code was developed together with a processor, Patmos, designed so the remaining variation is small and known. Platzer's dissertation showed the gap on real hardware: the same controller's run time on a Cortex-A53 occasionally reached about ten times its average, while single-path code on Patmos ran in a fixed time ([Platzer 2022](https://repositum.tuwien.at/bitstream/20.500.12708/175647/1/Platzer%20Michael%20-%202023%20-%20Predictable%20and%20Performant%20Computer%20Architectures%20for...pdf)).

---

## ***How We Got Here***

---

*Predicated execution came from VLIW compilers chasing parallelism; twenty years later the real-time community reused it to chase predictability, and the security community to hide secrets.*

```mermaid
timeline
    title From if-conversion to constant execution time
    1983 : Allen, Kennedy, Porterfield and Warren - if-conversion to vectorize loops with branches
    1991 : Park and Schlansker - RK algorithm assigns predicates from control dependence
    2002 : Puschner and Burns - Writing Temporally Predictable Code (single-path paradigm)
         : Puschner - any WCET-boundable code can be made single-path
    2005 : Molnar et al. - program-counter security model for side channels
    2015 : T-CREST - Patmos processor and LLVM compiler, designed for single-path code
    2013 : Huber, Prokesch, Puschner - control-flow relation graphs for flow facts (platin)
    2014-2015 : Prokesch, Huber, Hepp, Puschner - automatic single-path code generator
    2018 : Moll and Hack - partial control-flow linearization for SIMD
    2021 : Constantine - control- and data-flow linearization against side channels
    2023-2024 : Maroun - constant execution time, loop dominators, two-step register allocation
    2025 : ISORC 2025 summary - optimized constant execution time code
```

- **Predication for performance (1980s-1990s).** If-conversion was invented to let vectorizers handle loops with branches, and predicated VLIW processors used it to fill issue slots. Park and Schlansker's RK algorithm (1991) is the predicate-assignment method the single-path converter later reused ([WCET 2014](https://core.ac.uk/download/62918963.pdf)). See [[Branch Lowering and If-Conversion]] and [[Predication and Conditional Faulting]].
- **The single-path paradigm (2002-2003).** Puschner and Burns argued that code with one possible path needs no path analysis ([WORDS 2002](https://www.cs.york.ac.uk/rts/publications/Puschner2002.html)); Puschner's DIPES paper the same year argued that every WCET-analyzable program can be transformed this way ([DIPES 2002](https://link.springer.com/chapter/10.1007/978-0-387-35599-3_17)), and a 2003 IEEE paper titled "The single-path approach towards WCET-analysable software" developed it further.
- **A processor built for it (2011-2015).** The EU T-CREST project built Patmos, a dual-issue processor where every instruction is predicated, with a method cache that holds whole functions and a separate stack cache, plus an LLVM-based compiler ([Schoeberl et al., JSA 2015](https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf)). Patmos was designed with single-path code in mind ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)).
- **Automatic generation (2014-2015).** Prokesch, Huber and Puschner turned the paradigm into a control-flow graph transformation ([WCET 2014](https://core.ac.uk/download/62918963.pdf)), and Prokesch, Hepp and Puschner's generator in the Patmos compiler made it a compiler pass ([ISORC 2015](https://researchr.org/publication/ProkeschHP15/bibtex)).
- **From one path to one time (2020-2025).** Maroun's dissertation (TU Wien, 2024) closed the gap between single-path and constant execution time on Patmos and attacked the performance cost; its results are summarized in an ISORC 2025 paper ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf); [ISORC 2025](https://repositum.tuwien.at/handle/20.500.12708/219941)).

---

## ***How It Works***

---

*The transformation works region by region: acyclic code is if-converted, each loop is converted to its bound, calls are made unconditional, and then later passes fight the overhead.*

### Conditionals - If-Conversion Everywhere

*Unlike ordinary if-conversion, which a cost model applies only when it pays, single-path if-conversion applies to every input-dependent branch, whatever it costs.*

The 2014 paper's own example, paraphrased ([WCET 2014](https://core.ac.uk/download/62918963.pdf)):

```text
; branching form: two paths
        br   !cond, ELSE
        x = a + 1
        jmp  END
ELSE:   x = b - 2
END:

; single-path form: one path, two guarded instructions
        p1 = cond
        p2 = !cond
  (p1)  x = a + 1
  (p2)  x = b - 2
```

Both assignments are fetched and issued every time; the one whose predicate is false does nothing. The converter requires reducible control flow ([[Irreducible Control Flow]] has to be fixed first) and at most two successors per block, so jump tables are rewritten as cascades of two-way branches. That rewrite is where serialization hurts most: in the 2014 experiments a `switch` in `lcdnum` made single-path code 5.28 times slower than the longest original path, against a ratio mostly below 1.9 for other functions.

```mermaid
flowchart LR
    subgraph Before["Original CFG: input picks a path"]
        A1["cond?"] -->|true| B1["x = a + 1"]
        A1 -->|false| C1["x = b - 2"]
        B1 --> D1["join"]
        C1 --> D1
    end
    subgraph After["Single-path: one sequence"]
        A2["p1 = cond; p2 = !cond"] --> B2["(p1) x = a + 1"]
        B2 --> C2["(p2) x = b - 2"]
        C2 --> D2["join"]
    end
```

### Loops - Always Run to the Bound

*A loop whose trip count depends on input becomes a loop that always runs its maximum count, so the compiler must know that maximum.*

Each loop gets a header predicate. The back edge is taken $N-1$ times, where $N$ is the local loop bound, and an exit edge of the original loop doesn't leave the loop anymore: it clears the header predicate, so the remaining iterations run disabled ([WCET 2014](https://core.ac.uk/download/62918963.pdf)). Inner loops are converted first and treated as single nodes when the outer region is converted, following the loop nesting tree ([[Loop-Nesting Forests]]).

The bound comes from the same place WCET analysis gets it: source annotations or an automatic [[Loop Bound Analysis]]. That makes the bound a *correctness* input, not just a timing one: if the real trip count can exceed $N$, the single-path loop computes a wrong result. A loop that the compiler can prove runs a constant number of times ($\min = \max$) needs no conversion at all, which later optimizations exploit.

### Calls - Always Call, Pass the Predicate

*A conditional call becomes an unconditional call to a copy of the function that takes its caller's predicate as an extra argument.*

The call instruction itself is never predicated, so the callee always runs; its body is guarded by the incoming predicate, so a call that the original program would have skipped runs entirely disabled ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)). Functions reached from both single-path and ordinary code are duplicated. Recursion has no static bound on its paths, so recursive programs were among those excluded from the evaluations.

Patmos has eight predicate registers. Nested conditions and loops can need more live predicates than that, so predicates must be spilled to general registers or the stack, which a generic register allocator doesn't understand (see [[#Making Single-Path Code Fast|below]]).

### A Worked Example on x86

*A hand-converted search shows the trade: one fixed instruction sequence and nearly flat timing, at two to four times the cost of the early-exit loop.*

Two versions of a search over a 64-element array, compiled with GCC 13.3.0 at `-O2 -fno-tree-vectorize`:

```c
#define N 64
int find_branchy(const int *a, int key) {      /* path depends on key */
  for (int i = 0; i < N; i++)
    if (a[i] == key) return i;
  return -1;
}
int find_single(const int *a, int key) {       /* one path for every key */
  int pos = -1, done = 0;                      /* done: a predicate */
  for (int i = 0; i < N; i++) {                /* always N iterations */
    int hit = (a[i] == key) & !done;
    pos  = hit ? i : pos;                      /* predicated assignment */
    done = done | hit;
  }
  return pos;
}
```

GCC keeps the single-path version branch-free apart from the loop back edge, whose trip count is a constant 64; the "found" decision becomes a `cmovne`:

```asm
find_single:                         ; loop body, 12 instructions, runs 64 times
  .L:  cmp    %esi,(%rdi,%rax,4)
       mov    %ecx,%r9d
       sete   %dl
       xor    $0x1,%r9d
       and    %r9d,%edx
       test   %dl,%dl
       movzbl %dl,%r9d
       cmovne %eax,%r8d              ; pos = hit ? i : pos
       add    $0x1,%rax
       or     %r9d,%ecx              ; done |= hit
       cmp    $0x40,%rax
       jne    .L                     ; fixed trip count

find_branchy:                        ; exits as soon as it finds the key
  .L1: add    $0x1,%rax
       cmp    $0x40,%rax
       je     .Lmiss
  .L0: cmp    %esi,(%rdi,%rax,4)
       jne    .L1
       ret
```

Minimum `rdtscp` ticks over 20,000 calls per input:

| Input | Branchy | Single-path |
|---|---|---|
| Key at index 0 | 38 | 162 |
| Key at index 8 | 42 | 162 |
| Key at index 32 | 62 | 162 to 164 |
| Key at index 63 | 78 to 86 | 156 to 160 |
| Key absent | 76 to 78 | 162 to 164 |

*Reading it:* the branchy search's time tracks the key's position, so its worst case is the "index 63" or "absent" input, which a test campaign has to find. The single-path search executes the same 775 instructions for every key (12 per iteration times 64, plus 7 outside the loop); what's left is a few ticks of noise from an out-of-order Xeon and its timer, the kind of variation [[#What One Path Does Not Fix]] predicts on hardware that wasn't designed for this. It costs about 2 to 4 times the branchy version's typical run, and about twice its worst.

### Constant Execution Time - Compensating Memory Accesses

*On Patmos a disabled load skips main memory, so two inputs that enable different numbers of loads still take different times; the compiler fixes this by making the number of memory accesses constant.*

Maroun studied this on a flat memory configuration (no caches or scratchpads), where every enabled access costs 21 cycles on the T-CREST DE2-115 setup ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf), chapter 2, ISORC 2023). Two compensation schemes:

| Scheme | How it works | Cost |
|---|---|---|
| **Opposite-predicate compensation (OPC)** | For every predicated access, add a dummy access under the negated predicate, so exactly one of the two always goes to memory | Doubles access instructions in converted regions |
| **Decrementing-counter compensation (DCC)** | Count the accesses each path makes, and at function end call a compensation routine that issues the missing ones | Less code; the dissertation notes it may be less secure than OPC where an attacker can watch memory contention |
| **Hybrid** | Pick OPC or DCC per function with an instruction-count heuristic | `cjpeg_wrbmp` ran 21% faster than with OPC alone |

On 24 TACLeBench programs, constant-execution-time code was mostly 10 to 40% slower than the static WCET bound platin computed for ordinary code; `fmref` was about four times slower, and `test3` beat its bound. One telling case: `binarysearch` had a platin bound of 262 cycles but an actual run of 337, a reminder that analyzers can be wrong and that a measured constant time is a useful cross-check. The work requires a fixed memory latency, so it does not cover multicore T-CREST configurations, caches or scratchpads.

### Making Single-Path Code Fast

*Most of the cost of single-path code is executing work that is disabled; the recent optimizations find work that never needs a predicate and fill the second issue slot with the rest.*

The pieces of Maroun's dissertation, each published separately ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf); [ISORC 2025](https://repositum.tuwien.at/handle/20.500.12708/219941)):

- **Constant-loop dominators (WCET workshop 2023).** A loop with equal lower and upper bounds runs a fixed number of times; extending [[Dominator Tree Algorithms|dominance]] to such loops finds blocks that execute a fixed number of times on every input, which need no predicate and no redundant execution. The abstract reports gains of up to 90% on one example; on `cubic` this kind of optimization alone gave 98%.
- **Repetition dominance and scheduling (JSA 2024).** A proved generalization of the above, plus a predicate-aware list scheduler run after the transformation. Single-path basic blocks are long and full of independent work, which suits [[Instruction Scheduling]].
- **Dual-issue bundling (ISORC 2020, JSA 2021).** Patmos issues two instructions per cycle. Pairs of blocks whose predicates are mutually exclusive can share bundles, since only one is ever enabled. Synthetic benchmarks showed large potential; standard benchmarks improved only slightly.
- **Two-step register allocation (ISORC 2024).** Allocate general-purpose registers, run the single-path transformation, then allocate predicate registers with a predicate-aware allocator. Examples showed "several orders of magnitude less data movement" between registers and the stack frame. See [[Register Allocation]].

End to end, against an unoptimized constant-time baseline: most programs improved by under 25%, `cubic` by 145%; with main-memory stalls ignored, most improved by 50% or more, up to 210% on `h264_dec`. Code size mostly shrank, by up to 28%, but grew by up to 40% for some programs.

### Flow Facts Through the Compiler - PML and platin

*Loop bounds and path constraints are known in the source or the IR but needed at the machine-code level, and optimizations in between change the control flow; the Patmos toolchain carries them across.*

Single-path conversion needs loop bounds, and so does conventional WCET analysis of the ordinary code it is compared against. Huber, Prokesch and Puschner's **control-flow relation graphs** relate the bitcode-level CFG to the machine-code CFG, so facts found on LLVM IR (where loop bounds are easier to compute) can be mapped onto the final binary ([LCTES 2013](https://bibtex.github.io/LCTES-2013-HuberPP.html)). The Patmos compiler writes these facts to a PML file, and the `platin` tool consumes them, computes WCET bounds itself or exports annotations for AbsInt's aiT ([Schoeberl et al., JSA 2015](https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf)). The same problem, a compiler losing facts the analyzer needs, comes up in [[Worst-Case Execution Time Analysis]] and [[Static Stack Usage Analysis]].

platin has limits: it has no data-cache analysis, so every data access counts as a 21-cycle miss, and on TACLeBench seven programs got no bound at all ([Schoeberl et al. 2025](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf)). Maroun also reports that platin often fails on single-path code itself ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)).

### The Other Road - WCET-Aware Optimization and Scratchpads

*Instead of removing paths, a WCET-aware compiler keeps ordinary code and optimizes the longest path, with the analyzer inside the loop; scratchpad allocation is its clearest win.*

WCC (TU Dortmund, later TUHH) calls itself "the first and currently only fully functional compiler aiming at automated WCET minimization" ([TUHH](https://www.tuhh.de/es/esd/research/wcc)). Its passes repeatedly ask aiT for the worst-case path, which can switch to a different path as optimization shortens the old one. The [[Worst-Case Execution Time Analysis]] note covers its register allocator; the scratchpad allocator shows the method most plainly ([TUHH](https://www.tuhh.de/es/esd/research/wcc/optimizations/scratchpad-allocation)):

- A **scratchpad** is a small on-chip memory the program manages itself, with fixed access time, unlike a cache whose hits depend on history.
- The allocator is an **integer linear program**: a binary variable $x_i$ per basic block (1 = move to the scratchpad), a capacity constraint, and constraints that follow the CFG so each block's WCET is at least its successor's WCET plus its own cost, minus the gain if it moves. The objective minimizes the WCET at the program's entry. Data allocation works the same way for globals and static locals, using alias analysis and aiT access data.

$$\min\; w_{\text{entry}} \quad \text{s.t.} \quad w_b \ge w_{s} + c_b - g_b\, x_b \;\; \forall\, b \to s, \qquad \sum_b \text{size}_b\, x_b \le S$$

*In words: pick the blocks to move so the longest path through the program is as short as possible, without overfilling a scratchpad of size S.* (Loops multiply the body's WCET by the annotated bound; the page describes this but the formula above shows only the acyclic part.)

| Scratchpad | Benchmarks | Average WCET reduction |
|---|---|---|
| Data, 64 bytes | 14 | about 6.5% |
| Data, 40 kB (TC1796's real size) | 14 | 20.2% |
| Code, 10% of program size | 73 | about 7.4% |
| Code, whole program fits | 73 | about 40% |

The baselines are 6-cycle main-memory data accesses and 20-cycle flash fetches against 1-cycle scratchpad accesses; code gains are larger because instruction fetches are more frequent ([TUHH](https://www.tuhh.de/es/esd/research/wcc/optimizations/scratchpad-allocation); Falk and Kleinsorge, DAC 2009). Scratchpads also fit single-path code naturally, since a scratchpad access costs the same whether or not it was preceded by anything else; Maroun lists treating scratchpads as another memory area as future work for the constant-time scheme.

### Same Machinery, Other Goals - Constant Time and SIMD

*Linearizing control flow so every input takes one path is the same transformation whether the goal is a timing bound, a hidden secret or full SIMD lanes; the three fields differ in which branches they convert and what they do with disabled memory accesses.*

| Field | Converts | Disabled memory access | Loops |
|---|---|---|---|
| Single-path (real-time) | Every input-dependent branch | Compensated so the access count is constant (OPC, DCC) | Run to the static bound |
| Side-channel hardening (Constantine) | Only secret-dependent branches | Touches every location the access could reach | Bounded "just in time" from observed behavior |
| SIMD / SPMD vectorization | Only divergent branches (partial linearization) | Masked off | Run until all lanes are done |

- **Security.** Molnar et al.'s program-counter security model (2005) asks that the trace of secret-dependent instructions be the same for every secret, exactly the single-path condition restricted to secrets. **Constantine** (CCS 2021) linearizes secret-dependent control flow with a "taken" predicate per region and arithmetic selects, and linearizes data flow by having each load and store touch every location it could reference; it reports overheads as low as 16% and a geometric mean of 33% on Raccoon's benchmarks, where Raccoon's ORAM-based approach reported slowdowns up to 432x ([Borrello et al. 2021](https://arxiv.org/abs/2104.10749v1)). The everyday version, hand-written branch-free crypto and the compiler passes that break it, is in [[Constant-Time Code Generation]].
- **SIMD.** Vectorizers if-convert divergent branches because lanes must move in lockstep. Moll and Hack's partial linearization if-converts only branches that can diverge and keeps uniform ones, giving up to 146% over ICC, GCC and Clang `-O3` on XSBench with AVX-512 ([PLDI 2018](https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf)). Single-path code is the opposite choice: keep *no* input-dependent branch, even a cheap one. GPUs make the same choice per warp ([[Warp Divergence and Warp-Level Primitives]], [[Control-Flow Structurization]]).

---

## ***Where It Is Now***

---

*As of December 2026, single-path compilation is a mature research toolchain on one purpose-built processor, with recent work making it competitive in speed; industry still bounds ordinary code with analyzers, and the transformation's broadest use is in side-channel hardening.*

- **The research toolchain.** The Patmos compiler (an LLVM fork with the single-path transformation in its backend) and platin are open source under T-CREST; Maroun's dissertation used `patmos-llvm-project` at `-O2` ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)). The ISORC 2025 summary reports constant execution time on Patmos with up to 145% better performance and up to 28% smaller code than the earlier transformation, and results "mostly competitive" with WCET-analyzed code, sometimes better, with "some pathological cases" still slow ([ISORC 2025](https://repositum.tuwien.at/handle/20.500.12708/219941)).
- **Honest numbers from the same group.** Schoeberl, Maroun, Lee and others (2025) evaluated Patmos at 80 MHz on a Cyclone IV FPGA with a 4 KB method cache, 2 KB stack cache and 4 KB data cache: single-path code "is longer-running than traditional, analyzed code for all but the two application programs", and they call the compiler immature, failing on some benchmarks. Their proposal for the field is a SPEC-like **worst-case performance** score, the geometric mean of WCET bounds over TACLeBench, with more input sets per program ([Schoeberl et al. 2025](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf)).
- **Beyond Patmos.** Platzer's "single-path filter" adds full predication to existing cores such as LEON3 and Cortex-M0 so single-path code can run there, and his quadcopter's state estimation and control ran in 202.8 µs as single-path code on Patmos at 80 MHz, well within a 2 ms period. Single-path cost him 63.6 µs against a 57.7 µs mean for ordinary code in state estimation, and 139.2 µs against 87.3 µs in control ([Platzer 2022](https://repositum.tuwien.at/bitstream/20.500.12708/175647/1/Platzer%20Michael%20-%202023%20-%20Predictable%20and%20Performant%20Computer%20Architectures%20for...pdf)). Mainstream RISC-V real-time work leans the other way: the CVA6-VMRT authors (CF 2025) argue that single-path code, prefetching and cache locking don't fit "modern applications and execution environments" and favor software-managed scratchpads, while noting that moving code into a separate scratchpad section raised mean execution time 8 to 19% by limiting compiler optimizations ([Reinwardt et al. 2025](https://arxiv.org/html/2504.05718v1)).
- **In industry**, certified avionics and automotive code is still compiled normally and bounded with static analyzers and measurement (see [[Worst-Case Execution Time Analysis]]); the multicore interference mitigations in [[Cache Partitioning and Memory Bandwidth Regulation]] are where deployed systems put their predictability effort.
- **In security**, branch-free code is mainstream: constant-time crypto libraries, compiler support for constant-time selects and research linearizers like Constantine all apply the single-path idea to secret-dependent code ([[Constant-Time Code Generation]]).

---

## ***Trade-offs & Open Problems***

---

*Single-path code trades average-case speed and code size for a timing guarantee that only holds on cooperative hardware; the open problems are cost, memory hierarchies and multicore.*

- **Everyone pays for the worst case.** The demo above runs 2 to 4 times slower than the early-exit search for typical inputs. That's the point (the worst case is what the schedule reserves anyway), but it wastes energy and slack that a mixed-criticality system could use.
- **Code that is WCET-unfriendly stays bad.** A loop whose bound is far above its typical count (Dijkstra's queue "can be up to 1000 nodes long, but most often, it is not") becomes a loop that always runs to 1000 ([Schoeberl et al. 2025](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf)). Switches serialize into chains (5.28x in `lcdnum`).
- **Bounds become correctness facts.** An underestimated loop bound gives a wrong answer, not just a wrong timing estimate, which raises the bar for [[Loop Bound Analysis]] and annotations.
- **Memory hierarchies.** Constant execution time is shown for flat memory only; caches make the cost of an access depend on history, and scratchpads, data caches and multicore arbitration are listed as future work ([Maroun 2024](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf)).
- **Hardware support.** Full predication with predicate-independent latency is rare. Conditional moves cover simple cases (as the x86 demo shows), but not predicated stores, calls and divisions; APX's conditional faulting and SVE/AVX-512 masks ([[Predication and Conditional Faulting]]) help, while speculation and out-of-order execution undo the timing guarantee ([[Spectre Mitigations in Compilers]]).
- **Optimizers fight it.** A general-purpose optimizer turns selects back into branches when they look cheaper, the same hazard [[Constant-Time Code Generation]] faces with LLVM's SimplifyCFG and GCC's jump threading. Single-path conversion therefore runs late, in the backend.
- **Tooling maturity.** Compiler bugs excluded benchmarks from the 2023 and 2025 evaluations, and platin fails on some single-path code, so there is no independent analyzer to check the constant time against.
- **Recursion and dynamic data.** Recursion, unbounded loops and data-dependent memory footprints have no single-path form without a programmer-supplied bound.

---

## ***Resources***

---

*The founding papers, the Patmos toolchain papers, and the neighboring work on WCET-aware compilation and control-flow linearization.*

**Founding papers**

- Peter Puschner and Alan Burns, [Writing Temporally Predictable Code (WORDS 2002)](https://www.cs.york.ac.uk/rts/publications/Puschner2002.html).
- Peter Puschner, [Transforming Execution-Time Boundable Code into Temporally Predictable Code (DIPES 2002)](https://link.springer.com/chapter/10.1007/978-0-387-35599-3_17).

**Single-path compilation for Patmos**

- Daniel Prokesch, Benedikt Huber, Peter Puschner, [Towards Automated Generation of Time-Predictable Code (WCET 2014)](https://core.ac.uk/download/62918963.pdf).
- Daniel Prokesch, Stefan Hepp, Peter Puschner, [A Generator for Time-Predictable Code (ISORC 2015)](https://researchr.org/publication/ProkeschHP15/bibtex).
- Benedikt Huber, Daniel Prokesch, Peter Puschner, [Combined WCET Analysis of Bitcode and Machine Code Using Control-Flow Relation Graphs (LCTES 2013)](https://bibtex.github.io/LCTES-2013-HuberPP.html).
- Martin Schoeberl et al., [T-CREST: Time-predictable Multi-core Architecture for Embedded Systems (JSA 2015)](https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf).
- Emad Jacob Maroun, [Compiling for Time-Predictability and Performance (PhD, TU Wien, 2024)](https://repositum.tuwien.at/bitstream/20.500.12708/205925/1/Maroun%20Emad%20Jacob%20-%202024%20-%20Compiling%20for%20Time-Predictability%20and%20Performance.pdf).
- Emad Jacob Maroun, Martin Schoeberl, Peter Puschner, [Optimized Constant Execution Time Code (ISORC 2025)](https://repositum.tuwien.at/handle/20.500.12708/219941).
- Florian Brandner and Amine Naji, [Worst-Case Execution Time Analysis of Predicated Architectures (WCET 2017)](https://drops.dagstuhl.de/opus/volltexte/2017/7310/pdf/OASIcs-WCET-2017-6.pdf).
- Michael Platzer, [Predictable and Performant Computer Architectures for Time-Critical Systems (PhD, TU Wien, 2022)](https://repositum.tuwien.at/bitstream/20.500.12708/175647/1/Platzer%20Michael%20-%202023%20-%20Predictable%20and%20Performant%20Computer%20Architectures%20for...pdf).
- Martin Schoeberl et al., [Worst-Case Performance for Real-Time Systems (Research Directions: Cyber-Physical Systems, 2025)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/844AC661DCC9F87148107C24411E6EC3/S2753851625000019a.pdf/worstcase_performance_for_realtime_systems.pdf).

**WCET-aware compilation**

- WCC, [WCET-aware compilation (TUHH)](https://www.tuhh.de/es/esd/research/wcc); [WCET-aware scratchpad allocation](https://www.tuhh.de/es/esd/research/wcc/optimizations/scratchpad-allocation) (summarizing Falk and Kleinsorge, DAC 2009, and Falk, Real-Time Systems 2010).
- Christopher Reinwardt et al., [CVA6-VMRT: Time-Predictable Virtual Memory in a 64-bit RISC-V Processor (CF 2025)](https://arxiv.org/html/2504.05718v1).

**Linearization elsewhere**

- Pietro Borrello, Daniele Cono D'Elia, Leonardo Querzoni, Cristiano Giuffrida, [Constantine: Automatic Side-Channel Resistance Using Efficient Control and Data Flow Linearization (CCS 2021)](https://arxiv.org/abs/2104.10749v1).
- Simon Moll and Sebastian Hack, [Partial Control-Flow Linearization (PLDI 2018)](https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf).

**Demo in this note** was run December 12, 2026 on a 4-vCPU Intel Xeon VM at 2.3 GHz (Linux 6.18) with GCC 13.3.0 at `-O2 -fno-tree-vectorize`; timings are minimum `rdtscp` ticks over 20,000 calls per input, from a 40-line program written for this note, not a published benchmark. Two runs gave the ranges shown. The Puschner and Burns and DIPES 2002 papers were read by abstract only; the 2003 IEEE single-path paper by title only; the 1983 if-conversion paper (Allen, Kennedy, Porterfield and Warren) and the 1991 date of Park and Schlansker's RK algorithm come from background knowledge, not a source read in this run, and Molnar et al. (2005) was read only as described in the Constantine paper; Falk and Kleinsorge (DAC 2009) through the TUHH summary. Maroun's dissertation was read up to about 100,000 of its 120,000 characters of text. Patmos's open-source repositories could not be checked for 2026 activity from here.

---

## ***Related Notes***

---

*The analysis single-path code replaces, the branch-free code generation it extends, and the hardware and systems it depends on.*

- [[Worst-Case Execution Time Analysis]]: the static analysis single-path code makes unnecessary, and the WCC and Patmos background.
- [[Loop Bound Analysis]]: the bounds every converted loop runs to.
- [[Predication and Conditional Faulting]] and [[Branch Lowering and If-Conversion]]: the instruction-level machinery, used here without a cost model.
- [[Constant-Time Code Generation]] and [[Spectre Mitigations in Compilers]]: the same linearization for secrets, and what speculation does to it.
- [[Vectorization]], [[Warp Divergence and Warp-Level Primitives]] and [[Control-Flow Structurization]]: linearization for SIMD lanes and GPU warps.
- [[Dominator Tree Algorithms]], [[SSA Form]], [[Loop-Nesting Forests]] and [[Irreducible Control Flow]]: control dependence, predicates and the loop structure the transformation walks.
- [[Register Allocation]] and [[Instruction Scheduling]]: the two backend passes Maroun reworked for predicates and dual issue.
- [[Static Stack Usage Analysis]]: the memory twin of WCET, with the same flow-fact problem.
- [[Cache Partitioning and Memory Bandwidth Regulation]]: the multicore interference mitigations deployed systems use instead.
- [[Microarchitectural Performance Models]] and [[CPU Microbenchmarking and Instruction Tables]]: where data-dependent latencies are measured.
- [[Microkernels and seL4]] and [[PREEMPT_RT and Real-Time Linux]]: the real-time systems that consume timing bounds.
