---
tags:
  - compilers
  - toolchains
  - static-analysis
  - real-time
  - embedded
  - safety-critical
  - abstract-interpretation
  - caches
  - integer-linear-programming
  - timing
status: complete
sources:
  - https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf
  - https://cecs.uci.edu/~papers/compendium94-03/papers/1995/dac95/pdffiles/27_1.pdf
  - https://absint.com/ait/analysis.htm
  - https://www.absint.com/releasenotes/ait
  - https://www.absint.com/factsheets/factsheet_ait_tricore_web.pdf
  - https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/DissertationCachesInWCETAnalysis.pdf
  - https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/TimingAnomaliesWCET06.pdf
  - https://personals.ac.upc.edu/equinone/docs/2012/ecrts_2012.pdf
  - https://www.tuhh.de/es/esd/research/wcc
  - https://www.tuhh.de/es/esd/research/wcc/optimizations/register-allocation
  - https://ls12-www.cs.tu-dortmund.de/daes/en/research/wcet-aware-compilation.html
  - https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf
  - https://trustworthy.systems/projects/OLD/wcet
  - https://absint.com/mtu_fh.htm
  - https://rapitasystems.com/amc-20-193
  - https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf
  - https://www.tasking.com/content/worst-case-execution-time-wcet-analysis-for-multicore-systems-part-2-why-multicore-processors-change-everything
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/LIPIcs.ECRTS.2026.14/LIPIcs.ECRTS.2026.14.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECRTS.2025.11
  - https://hal.archives-ouvertes.fr/hal-01055378
  - https://absint.com/timeweaver
  - https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf
  - https://researchr.org/publication/FerdinandHLMSTTW01
  - https://publikationen.sulb.uni-saarland.de/bitstream/20.500.11880/25900/1/SFB124-97-10.pdf
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#WCET, BCET and Bounds|WCET, BCET and Bounds]]
    - [[#Why Testing Cannot Find It|Why Testing Cannot Find It]]
    - [[#Timing Anomalies|Timing Anomalies]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Static Pipeline|The Static Pipeline]]
    - [[#Control-Flow Reconstruction and Value Analysis|Control-Flow Reconstruction and Value Analysis]]
    - [[#Loop Bounds and Flow Facts|Loop Bounds and Flow Facts]]
    - [[#Cache Analysis - Must, May and Persistence|Cache Analysis - Must, May and Persistence]]
    - [[#Pipeline Analysis|Pipeline Analysis]]
    - [[#Path Analysis - IPET With Integer Linear Programming|Path Analysis - IPET With Integer Linear Programming]]
    - [[#Measurement-Based and Hybrid Analysis|Measurement-Based and Hybrid Analysis]]
    - [[#Probabilistic WCET|Probabilistic WCET]]
    - [[#Multicore Interference|Multicore Interference]]
    - [[#Where the Compiler Comes In|Where the Compiler Comes In]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Worst-case execution time (WCET) analysis computes a number that a task's run time is guaranteed never to exceed on a given processor. Static tools get it by modeling the hardware with abstract interpretation and turning the longest path into an integer linear program; measurement tools estimate it from runs. The bound is only as good as the hardware model, which is why modern out-of-order and multicore chips are the hard part.*

- **What it is.** A real-time scheduler needs, for every task, an upper bound on how long it can run. WCET analysis provides it. The static recipe, set out in the field's standard survey ([Wilhelm et al. 2008](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf)), has five phases: rebuild the control-flow graph from the binary, compute register values, bound every loop, classify every cache access and pipeline state with [[Abstract Interpretation]], then find the longest path with integer linear programming (the **implicit path enumeration technique**, IPET).
- **Why it matters.** Flight control, engine control, brakes and airbags have deadlines measured in microseconds to milliseconds, and safety standards (DO-178C, ISO 26262, IEC 61508) ask for evidence that they are met. It is the timing twin of [[Static Stack Usage Analysis]], and the same vendor (AbsInt) sells both.
- **What makes it hard.** Hardware history. A cache miss, a pipeline stall or a branch misprediction depends on everything that ran before, and on modern chips a locally *faster* step can make the whole program *slower* (a **timing anomaly**), so the analysis can't just assume the worst at each step.
- **What this note shows.** An IPET problem solved with `lp_solve` bounds a loop at 3,711 cycles, and one extra fact about an infeasible path tightens it to 1,911; the linear relaxation already gives the integer answer, as Li and Malik observed in 1995. A timing experiment with 100,000 random inputs never touches a 1-in-a-million slow path that costs about 33 times the median.
- **Late 2026:** static analysis is routine on in-order embedded cores (AbsInt's aiT shipped release 26.04i in June 2026), multicore is handled by certification guidance (AMC 20-193, AC 20-193) plus measured interference rather than a full static model, research is automating timing models from hardware descriptions (ECRTS 2026), and seL4's WCET analysis is being revived on RISC-V after Arm stopped publishing the latencies it needs.

---

## ***The Problem***

---

*A hard real-time system is correct only if every task finishes before its deadline every time. That needs a number for each task that is never exceeded, and no amount of testing produces one.*

Schedulability analysis (rate-monotonic, EDF, time-triggered tables; see [[CPU Scheduling]]) takes each task's execution time as an input. If that input is too low, the schedule is wrong and a deadline can be missed in the field. If it is far too high, the system is over-provisioned and needs a faster, costlier, hotter processor.

Execution time depends on three things at once:

| Source of variation | Example | Who can see it |
|---|---|---|
| **Input** | A branch that only runs for one sensor value; a loop whose count comes from a message | The program's semantics |
| **Hardware state** | Whether a load hits in cache, whether the pipeline is stalled, what the branch predictor learned | A model of the microarchitecture |
| **Other activity** | Interrupts, preemption, another core hammering the shared bus | The OS and the platform |

A static WCET tool has to account for all three together. It does so soundly, meaning the bound is never too low, by over-approximating each one, and the art is in losing as little precision as possible along the way.

---

## ***Foundations***

---

*Three ideas carry the rest: WCET is a property of a distribution you can't sample fully, so we compute bounds; measurement only ever sees part of that distribution; and on complex hardware the worst local choice is not the worst global one.*

### WCET, BCET and Bounds

*The real WCET is unknowable in general; what tools produce is an upper bound on it, and the gap to the true value is called pessimism.*

The execution times of a task over all inputs and all initial hardware states form a distribution. Its minimum is the **best-case execution time** (BCET) and its maximum is the **WCET**. The survey insists on not calling an estimate "a WCET": what a sound tool computes is an **upper timing bound**, and its two qualities are *safety* (the bound is never below the real WCET) and *precision* (it's close) ([Wilhelm et al.](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf)).

$$\underbrace{\text{BCET bound}}_{\text{safe lower}} \;\le\; \text{BCET} \;\le\; \underbrace{\text{observed min} \;\cdots\; \text{observed max}}_{\text{what tests see}} \;\le\; \text{WCET} \;\le\; \underbrace{\text{WCET bound}}_{\text{safe upper}}$$

*In plain English: tests sit inside the true range and so underestimate the worst case; a sound analysis sits outside it and so overestimates. The distance between the observed max and the computed bound is either untested behavior or analysis pessimism, and you need more work to know which.* This is the same picture as stack painting versus a static stack bound in [[Static Stack Usage Analysis#Bounds Versus High-Water Marks|Static Stack Usage Analysis]].

Like any non-trivial semantic property, the exact WCET is undecidable in general (it contains the halting problem: a program with no loop bound has no finite WCET). The way out is the same as for [[Dataflow Analysis]]: restrict the programs (bounded loops, no unbounded recursion, known call targets) and accept an over-approximation.

### Why Testing Cannot Find It

*Long paths are often rare, and random or even coverage-driven inputs can miss them entirely; on top of that, measured maxima mix in noise from the platform.*

A small experiment, run December 11, 2026 on a 4-vCPU Xeon VM with GCC 13.3 at `-O2`, timing with `rdtscp`. The function does 64 table reads normally and 4,096 strided reads when the low 20 bits of its input equal one magic value (1 input in 2^20):

```c
int task(uint32_t key) {
    int s = 0;
    if ((key & 0xFFFFF) == 0x12345)          /* 1 in 2^20 inputs */
        for (int i = 0; i < 4096; i++) s += table[(i * 97) % 4096];
    else
        for (int i = 0; i < 64; i++)   s += table[(key + i) % 4096];
    return s;
}
```

| Run (cycles, three repeats) | Median | p99.9 | p99.99 | Max |
|---|---|---|---|---|
| 100,000 random inputs (slow path hit **0** times) | 112 | 184 to 248 | 8,004 to 11,060 | 38,244 to 60,936 |
| The rare input, 1,000 runs | 3,738 to 3,758 | n/a | n/a | 55,584 to 105,054 |

Two lessons come out of it. First, random testing never exercised the slow path, whose typical cost is about 33 times the common one; a test-based "WCET" of the p99.9 figure would be wrong by more than an order of magnitude. Second, the maxima in *both* rows (tens of thousands of cycles) are not the program at all: they are interrupts, hypervisor exits and cache pollution from the VM. On a general-purpose machine the observed maximum measures the platform as much as the code. That is why safety-critical timing work runs on controlled hardware and why static tools model the processor instead of timing it.

### Timing Anomalies

*On processors with out-of-order execution, speculation or some cache policies, a cache hit can lead to a longer run than a cache miss. Then "assume the worst at each step" is not safe, and the analysis must keep several hardware states alive.*

The term comes from Lundqvist and Stenström's RTSS 1999 paper "Timing anomalies in dynamically scheduled microprocessors", which gave an example where a cache miss makes the program finish sooner. Reineke and colleagues later gave a formal definition and a classification ([WCET 2006](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/TimingAnomaliesWCET06.pdf)): "A locally faster execution leads to an increase of the execution time of the whole program."

| Class | What happens | Example |
|---|---|---|
| **Scheduling anomaly** | One instruction's latency changes (hit vs miss), and a greedy out-of-order scheduler then orders later instructions worse | Graham's 1966 multiprocessor scheduling anomalies, applied to functional units |
| **Speculation anomaly** | A miss delays fetch, so a mispredicted branch resolves before wrong-path loads pollute the cache | Motorola ColdFire 5307: an instruction-cache miss makes the task faster ([Wilhelm et al.](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf)) |
| **Cache anomaly** | A hit leaves the cache in a state that is worse for the code that follows | The ColdFire 5307's pseudo-round-robin replacement ([Reineke et al. 2006](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/TimingAnomaliesWCET06.pdf)) |

*The consequence:* if a processor has anomalies, an analysis that cannot tell whether an access hits must follow **both** successor states, not just the "miss" one. The cost is state-space growth, which is the main reason static WCET tools support in-order embedded cores far better than desktop out-of-order ones. A related effect, the **domino effect**, is a hardware state difference that never dies out, so the extra cost repeats every loop iteration instead of once.

---

## ***How We Got Here***

---

*WCET analysis started as source-level "timing schemas", became precise once abstract interpretation could model caches and pipelines, and was industrialized for Airbus; since then the fight has been with multicore chips and hardware nobody documents.*

```mermaid
timeline
    title Worst-case execution time analysis
    1989 : Puschner and Koza, and Shaw's timing schema, compute bounds on source-level syntax trees
    1995 : Li and Malik (DAC) - implicit path enumeration with ILP, the cinderella tool
    1997 : Ferdinand and Wilhelm - cache behavior by abstract interpretation (must and may analysis)
    1999 : Lundqvist and Stenström (RTSS) name timing anomalies
    2001 : Ferdinand, Heckmann, Wilhelm et al. report aiT-style analysis of a real-life processor (EMSOFT)
    2006 : Reineke et al. define and classify timing anomalies
    2008 : Wilhelm et al. survey methods and tools (ACM TECS) · Reineke's thesis ranks LRU as the most predictable cache policy
    2009 : WCC, a WCET-aware C compiler (TU Dortmund, later TUHH)
    2011 : First WCET analysis of the seL4 kernel (RTSS)
    2012 : Measurement-based probabilistic timing analysis with extreme value theory (ECRTS)
    2015 : T-CREST and the Patmos time-predictable processor
    2016 : CAST-32A position paper on multicore processors in avionics
    2017 : MTU qualifies CompCert; aiT bounds show about 28% less processor load
    2022 : EASA AMC 20-193 replaces CAST-32A (FAA AC 20-193 follows in 2024)
    2026 : Timing models extracted from HLS-generated RISC-V cores (ECRTS) · seL4 WCET analysis revived (OSPERT)
```

The first methods walked the program's syntax tree: the time of a sequence is the sum, of an `if` the larger branch, of a loop the bound times the body ([Wilhelm et al.](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf), "structure-based" methods). That is simple but can't express facts that cut across structure, like "these two branches never both run", and it works on source, whereas the compiler decides what actually runs.

Li and Malik's 1995 paper changed the calculation step. Instead of enumerating paths (exponential), they counted how many times each basic block runs and let an ILP solver pick the counts ([DAC 1995](https://cecs.uci.edu/~papers/compendium94-03/papers/1995/dac95/pdffiles/27_1.pdf)). Their tool, cinderella, targeted the Intel i960KB with a 512-byte direct-mapped instruction cache. Path analysis was tight (most benchmarks showed zero pessimism against hand-computed bounds), but against real hardware the bounds were up to 2.91 times the measured worst case, which they put down to their crude cache and pipeline model.

That model was the next problem, and Saarland University solved it for caches by framing hit/miss prediction as [[Abstract Interpretation]]. The work became AbsInt's aiT, which separated "microarchitecture analysis" (per-block times) from "path analysis" (IPET). That split is still the architecture of every static tool.

---

## ***How It Works***

---

*The static tool runs on the final executable, not the source, because only the binary shows what the compiler and linker actually produced. Each phase feeds the next, and each can lose precision.*

### The Static Pipeline

*Five analyses in sequence, each an over-approximation, ending in one ILP.*

```mermaid
flowchart LR
    BIN["executable +<br/>user annotations"] --> CFR["control-flow<br/>reconstruction"]
    CFR --> VAL["value analysis<br/>(registers, addresses)"]
    VAL --> LB["loop-bound and<br/>flow-fact analysis"]
    VAL --> CA["cache analysis<br/>(must / may / persistence)"]
    CA --> PA["pipeline analysis<br/>(cycles per basic block)"]
    LB --> ILP["path analysis:<br/>IPET as ILP"]
    PA --> ILP
    ILP --> OUT["WCET bound +<br/>worst-case path"]
```

This is aiT's documented order ([AbsInt](https://absint.com/ait/analysis.htm)): decode and reconstruct control flow, value analysis, cache analysis, an optional useful-cache-block analysis for preemption costs, pipeline analysis, then path analysis "modeled as an integer linear program". The same phases appear, with different tools at each step, in the open-source OTAWA ([HAL](https://hal.archives-ouvertes.fr/hal-01055378)) and Heptane, and in the academic tools the survey lists (Bound-T, SWEET, Chronos).

### Control-Flow Reconstruction and Value Analysis

*Before anything is timed, the tool has to find the instructions, the jumps and the addresses every load touches, which is binary analysis in its own right.*

Control-flow reconstruction decodes the binary and rebuilds the CFG and call graph. Indirect jumps (switch tables) and indirect calls are the hard part, exactly as in [[Binary Lifting and Decompilation]] and [[Call Graph Construction]]; tools resolve them from value analysis or ask the user.

**Value analysis** is an interval analysis over registers and memory ([[Abstract Interpretation]] with the interval domain). Its main job for timing is to know which *address* a load or store touches, because the cache analysis needs it. A load from `table[i]` with `i ∈ [0, 4095]` touches one of 4,096 words; the cache analysis must assume it could be any of them. Value analysis also feeds loop-bound analysis and detects some infeasible paths.

### Loop Bounds and Flow Facts

*Without a bound on every loop the WCET is infinite, so every tool either finds bounds automatically or demands annotations; facts that rule out impossible paths are optional but tighten the result.*

Simple counted loops are bounded automatically by pattern matching or by abstract interpretation of the induction variable; [[Loop Bound Analysis]] covers these methods and the stronger ones behind them. Everything else (loops over linked lists, loops whose count is in a message) needs a **flow fact** from the user, written in the tool's annotation language. aiT also takes recursion bounds this way ([AbsInt](https://absint.com/ait/analysis.htm)). A second kind of fact excludes **infeasible paths**: "the error branch inside the loop runs at most 10 times" or "these two branches are mutually exclusive". These aren't needed for soundness but can cut the bound sharply, as the [[#Path Analysis - IPET With Integer Linear Programming|IPET demo]] shows.

The verified-kernel world showed how far automation can go. The seL4 team's 2016 RTAS paper (outstanding-paper award) computed loop bounds and infeasible paths for the seL4 binary with no unproved annotations (four kernel facts were added as C assertions and proved in Isabelle), by linking the binary to the kernel's C-level proofs through [[Translation Validation]] ([Trustworthy Systems](https://trustworthy.systems/projects/OLD/wcet); [Sewell, Kam, Heiser 2016](https://www.sel4.systems/Research/pdfs/complete-high-assurance-determination.pdf)). Loop bounds are a special case of the reasoning in [[Loop Invariants and Hoare Logic]].

### Cache Analysis - Must, May and Persistence

*Each memory access is classified as always hit, always miss, or unknown. The abstract cache state tracks, for each block, an upper bound on its age (must) or a lower bound (may).*

For an LRU cache of associativity $k$, a block's **age** is how many other distinct blocks of its set have been touched since it was last used; it is evicted at age $k$. Two analyses run side by side ([Reineke 2008](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/DissertationCachesInWCETAnalysis.pdf)):

| Analysis | Tracks | Join at a merge point | Used to predict |
|---|---|---|---|
| **Must** | Blocks *surely* cached, with an upper bound on age | Keep blocks in both states, take the **older** age (intersection) | **Always hit** |
| **May** | Blocks *possibly* cached, with a lower bound on age | Keep blocks in either state, take the **younger** age (union) | **Always miss** (if absent) |
| **Persistence** | Blocks that, once loaded in a loop, are never evicted | Specialized join | **First miss**, then hits |

A worked example on one set of a 2-way LRU cache (age 0 is newest; a block reaching age 2 is evicted):

| Point | Must state | May state | Access classified as |
|---|---|---|---|
| after `a`, `b` | b:0, a:1 | b:0, a:1 | (cold misses) |
| left branch: access `c` | c:0, b:1 (a evicted) | c:0, b:1 | `c`: miss |
| right branch: access `a` | a:0, b:1 | a:0, b:1 | `a`: **always hit** |
| join | **b:1** only | a:0, c:0, b:1 | |
| access `b` | b:0 | | **always hit** (in must) |
| access `a` instead | | | **not classified**: may says it could be there, must says it might not |

*In plain English: after the merge, the analysis can guarantee only the block both branches kept, at the worse of its two ages. An unclassified access is charged as a miss, unless the processor has timing anomalies, in which case both outcomes have to be explored.*

aiT's real classifications are richer: "always hit, always miss, persistent, unreachable, or not classified" ([AbsInt](https://absint.com/ait/analysis.htm)). Loops get **VIVU** (virtual inlining, virtual unrolling): the first iteration is analyzed separately from the rest, because it usually sees a cold cache. Replacement policy matters a great deal: Reineke's thesis shows LRU is the most predictable, while FIFO, PLRU and MRU need more than twice as many accesses as LRU (for 8-way caches) before the analysis regains full knowledge of a set ([Reineke 2008](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/DissertationCachesInWCETAnalysis.pdf)). Random replacement is worst of all for static analysis: seL4's ARM11 analysis, with a 4-way random-replacement L1, gave bounds "about four times the worst observed time" largely for this reason ([Trustworthy Systems](https://trustworthy.systems/projects/OLD/wcet)).

### Pipeline Analysis

*Given the cache classification, a cycle-level abstract model of the pipeline computes how long each basic block can take, keeping a set of possible pipeline states instead of one.*

The pipeline model knows the stages, the functional units, prefetch queues and instruction grouping ([AbsInt](https://absint.com/ait/analysis.htm)), the same kind of model as in [[Microarchitectural Performance Models]] but with a crucial difference: it must be *sound*, covering every possible behavior, not just the likely one. It walks each basic block cycle by cycle, starting from the set of states that can reach the block's entry, and records the maximum cycles to the block's exit. With timing anomalies, an unclassified access splits a state into a hit successor and a miss successor; state sets are merged where it is safe, to stop them blowing up.

The model is the expensive, hardware-specific part of a WCET tool, and it is built from documentation, by hand. That is why AbsInt sells aiT per processor family (TriCore, Arm Cortex-R and -M, PowerPC, C28x and others) and why vendors who don't publish worst-case latencies effectively shut static analysis out. It is also the target of the 2026 research below.

### Path Analysis - IPET With Integer Linear Programming

*The longest path is found without enumerating paths: one integer variable per block counts how often it runs, flow conservation and loop bounds become linear constraints, and the solver maximizes total time.*

For blocks $i$ with worst-case time $t_i$ (from pipeline analysis) and execution count $x_i$:

$$\text{WCET bound} = \max \sum_i t_i \, x_i \quad\text{subject to}\quad x_{\text{entry}} = 1,\quad \sum_{e \in \text{in}(i)} d_e = x_i = \sum_{e \in \text{out}(i)} d_e,\quad x_{\text{body}} \le n \cdot x_{\text{preheader}}$$

*In plain English: each block runs as many times as control flows into it and out of it (Kirchhoff's rule on the CFG), the program starts once, each loop body runs at most n times per entry, and among all count assignments obeying these rules, pick the one that costs the most time.* Li and Malik called the automatic CFG constraints *structural* and the user's loop bounds and path facts *functionality* constraints ([DAC 1995](https://cecs.uci.edu/~papers/compendium94-03/papers/1995/dac95/pdffiles/27_1.pdf)).

A demo with `lp_solve` 5.5.2.5, for `A; for (100 times) { B; if (c) C else D; E }; F` with block costs 5, 4, 30, 10, 3 and 6 cycles:

```text
/* ipet.lp */
max: 5 xA + 4 xB + 30 xC + 10 xD + 3 xE + 6 xF;
xA = 1;            /* program entry runs once        */
xB = xE;           /* every iteration runs B then E  */
xB = xC + xD;      /* B flows to C or D              */
xF = 1;
xB <= 100 xA;      /* loop bound (flow fact)         */
int xA, xB, xC, xD, xE, xF;
```

| Constraints | WCET bound | Counts chosen |
|---|---|---|
| Structural + loop bound | **3,711** cycles | C runs 100 times, D 0 |
| … plus the flow fact `xC <= 10` ("the expensive branch runs at most 10 times") | **1,911** cycles | C 10, D 90 |
| Same, with the `int` line removed (plain LP) | 1,911 cycles | Same integer counts |

The arithmetic checks out: $5 + 100(4+30+3) + 6 = 3{,}711$ and $5 + 100(4+3) + 10 \cdot 30 + 90 \cdot 10 + 6 = 1{,}911$. One infeasible-path fact halved the bound. The last row shows why IPET is fast despite ILP being NP-hard: the structural constraints form a network-flow problem whose LP relaxation has integer vertices, and Li and Malik reported that "the first call to the linear program package resulted in an integer valued solution". The solve took 0.08 ms. Flow facts that are not of network form can break this property, which is when real ILP search kicks in.

The ILP also hands back the worst-case path (the counts), which is what an engineer reads to see where to optimize, and what a WCET-aware compiler feeds back on (below).

### Measurement-Based and Hybrid Analysis

*Measurement tools time pieces of the program on the real hardware and combine them with a path analysis. They port to new chips easily but can't promise they saw the worst hardware state.*

Instead of modeling the processor, a hybrid tool instruments basic blocks or segments (with cycle counters, or hardware trace such as Arm ETM or Nexus), runs tests on the target, takes the maximum observed time of each segment, and then uses IPET to combine segments along the worst path. That fixes the path-coverage problem of the [[#Why Testing Cannot Find It|demo above]], since the combination covers paths no test took. It doesn't fix the hardware-state problem: a segment's observed maximum depends on the cache and pipeline state it happened to start in, and on hardware with timing anomalies no test campaign can show it hit the worst one ([Wilhelm et al.](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf), the "context-subset problem"). Rapita's RapiTime is the best-known commercial tool of this kind; AbsInt's TimeWeaver, which "combines static path analysis with timing measurements" from non-intrusive hardware traces, is the hybrid companion to aiT ([AbsInt](https://absint.com/timeweaver)).

The same trace hardware is what [[Precise Hardware Sampling]] uses for profiling; for timing evidence it has to be cycle-accurate and non-intrusive.

### Probabilistic WCET

*Instead of a single bound, give a curve: the probability that execution time exceeds each value. Extreme value theory fits that curve's tail from measurements, provided the runs are independent.*

Measurement-based probabilistic timing analysis (MBPTA) collects end-to-end run times on hardware with **time-randomized** caches (random placement and replacement), checks that the samples are independent and identically distributed, and fits a Gumbel distribution to block maxima ([Cucu-Grosjean et al., ECRTS 2012](https://personals.ac.upc.edu/equinone/docs/2012/ecrts_2012.pdf)). The output is a **pWCET** curve read at an exceedance probability, the paper evaluating 10^-13 to 10^-16 per run to match avionics' 10^-9 failures per flight hour. They report bounds "less than 15% pessimistic" against the tightest static probabilistic ones, from at most 650 runs on EEMBC benchmarks.

The catch is that randomization has to be *designed in*: on ordinary deterministic hardware the i.i.d. assumption fails, and the method only covers the paths the tests actually exercised. So pWCET is complementary to static bounds, not a replacement.

### Multicore Interference

*On a multicore chip a task's time depends on what the other cores do to shared caches, buses and memory controllers. No sound static model covers commercial multicores well, so certification asks for interference to be identified, limited and measured.*

Cores that share an L2 or L3 cache, an interconnect and a DRAM controller slow each other down even when their tasks share no data. A 2026 TASKING article (dated 02.10.2026), drawing on a study with US Army DEVCOM, reports no measurable effect when tasks fit in each core's 32 KB L1 but a mean slowdown of up to 40.86% when a 512 KB and a 2 MB task ran together, and notes that "40.86% is not the theoretical maximum" ([TASKING](https://www.tasking.com/content/worst-case-execution-time-wcet-analysis-for-multicore-systems-part-2-why-multicore-processors-change-everything)).

In avionics, EASA's **AMC 20-193** (January 2022) and the FAA's matching **AC 20-193** (January 2024) replaced the CAST-32A position paper ([Rapita](https://rapitasystems.com/amc-20-193); [EASA](https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf)). They ask applicants to identify **interference channels**, mitigate them and verify timing with interference accounted for, rather than prescribing a single analysis. The usual mitigations are architectural, and several are compiler- or OS-side: [[Cache Partitioning and Memory Bandwidth Regulation|cache partitioning by page coloring, memory-bandwidth regulation per core]], time partitioning (ARINC 653), and the **PREM** style of compiling tasks into a memory phase and a compute phase so the memory phases can be scheduled not to overlap ([Pellizzoni et al., RTAS 2011](https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf)).

### Where the Compiler Comes In

*Ordinary compilers optimize the average case and are blind to timing; WCET-aware compilers put the WCET analyzer in the optimization loop, and predictable architectures ask the compiler to generate single-path code.*

Three connections, from loosest to tightest:

- **Optimization helps the bound, if the analyzer can follow it.** MTU's 2017 switch from a non-optimizing qualified compiler to [[Verified Compilers|CompCert]] gave aiT bounds with "a total processor load which is about 28% smaller", alongside about 40% less worst-case stack ([AbsInt](https://absint.com/mtu_fh.htm)). Qualified flows had avoided optimization because they couldn't trust it; a verified compiler plus [[Translation Validation]] (CompCert's Valex) removed that obstacle.
- **WCET-aware compilation.** WCC, from TU Dortmund and later TUHH, describes itself as "the first and currently only fully functional compiler aiming at automated WCET minimization" ([TUHH](https://www.tuhh.de/es/esd/research/wcc)). Its optimizations target the *worst-case* path, which can change as they work. WCET-aware [[Register Allocation]] starts with everything spilled, allocates block by block, and recomputes the worst-case path after each step; over 46 benchmarks it brought bounds to 68.8% of the original on average, from 93.1% (qurt) down to 24.1% (spectral), against Briggs-style graph coloring ([TUHH](https://www.tuhh.de/es/esd/research/wcc/optimizations/register-allocation)). Similar ideas apply to [[Code Layout]] (so hot worst-case code doesn't conflict in the instruction cache), scratchpad allocation and [[Inlining]].
- **Time-predictable architectures.** T-CREST's Patmos processor pairs hardware designed for analysis (a method cache that holds whole functions, so misses happen only at calls and returns; a separate stack cache) with an LLVM-based compiler that can emit **[[Single-Path Code and Time-Predictable Compilation|single-path code]]**: branches turned into [[Predication and Conditional Faulting|predication]] and loops given fixed counts, so every input takes the same path ([Schoeberl et al. 2015](https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf)). The compiler exports loop bounds and machine-code mappings in a PML file, and the `platin` tool turns them into aiT annotations. Single-path code is the timing analogue of [[Constant-Time Code Generation]], where the goal is the same path for every secret rather than for every input; [[Branch Lowering and If-Conversion]] is the everyday version of the transformation.

The compiler can also *lose* information the analyzer needs: loop bounds known in the source vanish in the binary, and aggressive [[Loop Optimizations|loop transformations]] change iteration counts. That is why annotation languages let facts be stated at source level and why WCC and Patmos carry flow facts through compilation.

---

## ***Where It Is Now***

---

*As of December 2026: mature and certified for in-order embedded cores, held together by guidance and measurement for multicore, and blocked on hardware documentation for anything faster.*

- **Static analysis is routine where the hardware is analyzable.** AbsInt's aiT factsheet for TriCore lists release 26.04i, dated June 29, 2026 (title of the factsheet in search results; the PDF itself refused the fetch). Its recent release notes add the STM32F103xx (Cortex-M3) and AURIX TC33x, TC35x and TC36x as targets, a combined pipeline-and-path analysis, and analysis of dynamically linked ELF files ([AbsInt release notes](https://www.absint.com/releasenotes/ait)). Automotive (AURIX), avionics and space are the core markets.
- **Multicore is a process, not a tool.** AMC 20-193 and AC 20-193 are now the basis for certifying multicore avionics, and industry practice is identify-mitigate-measure, as TASKING's 2026 article argues: "WCET is not the longest time observed in testing", but interference has to be characterized per system on the real target ([TASKING](https://www.tasking.com/content/worst-case-execution-time-wcet-analysis-for-multicore-systems-part-2-why-multicore-processors-change-everything)).
- **Timing models from hardware descriptions.** The ECRTS 2026 paper by Feuilletin, Leothaud, Rokicki, Puaut and Derrien extracts an abstract timing model automatically from the Gated-SSA representation inside a high-level synthesis flow, handles timing anomalies with state merging (about 1.6 states per instruction), and matches a hand-built model's bounds exactly on 21 Mälardalen benchmarks, about 3.6% tighter than an earlier automated method, in about 13 seconds per program. It is evaluated only on a simple 5-stage RISC-V core without caches or branch prediction ([LIPIcs ECRTS 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/LIPIcs.ECRTS.2026.14/LIPIcs.ECRTS.2026.14.pdf)). Its premise is the field's main obstacle: "Deriving sound and precise timing models remains one of the main obstacles."
- **New kinds of processors.** ECRTS 2025 included a WCET bound for a GPU thread block using a multi-phase model of warp execution ([LIPIcs ECRTS 2025](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECRTS.2025.11)), part of an effort to give GPU kernels (see [[GPU Kernel Compilers]]) the same guarantees as CPU tasks.
- **seL4 comes back to it.** Trustworthy Systems lists "Resurrecting seL4's WCET analysis" (OSPERT 2026) and an RTAS 2026 award talk on mixed-criticality safety. Their project page explains why it stalled: Arm stopped publishing worst-case instruction latencies for its out-of-order v7 cores, ending analysis on recent Arm cores, and they propose open RISC-V cores such as CVA6 as the way forward ([Trustworthy Systems](https://trustworthy.systems/projects/OLD/wcet); see also [[Microkernels and seL4]]).

---

## ***Trade-offs & Open Problems***

---

*Every choice trades safety, precision, cost and portability; the hardest problems are about hardware nobody built for analysis.*

| Approach | Safe? | Precision | Porting to a new chip | Main weakness |
|---|---|---|---|---|
| End-to-end testing | No | Optimistic | Free | Misses rare paths and rare hardware states |
| Hybrid (segment measurement + IPET) | Paths yes, hardware state no | Good | Cheap: needs trace or counters | Unknown initial state; anomalies |
| Static (abstract interpretation + IPET) | Yes, if the model is right | Good on simple cores, poor on complex ones | Expensive: a hand-built model per core | Hardware model; annotations |
| Probabilistic (MBPTA) | In a probabilistic sense | Good | Needs randomized hardware | i.i.d. assumption; path coverage |

Open problems:

- **Where does the model come from?** A static bound is only as safe as the processor model, which is written from manuals that may be wrong or silent. Automatic extraction (ECRTS 2026) works for simple in-order cores; nothing yet covers an out-of-order core with caches and predictors.
- **Complex cores may be beyond reach.** Out-of-order execution, deep speculation, PLRU or random caches and undocumented prefetchers multiply states and pessimism. Many projects pick processors for analyzability, not speed.
- **Multicore has no sound, precise general answer.** Interference bounds that assume the worst from every other core are usually useless; tighter ones require partitioning hardware or co-scheduling.
- **Annotations are a trust gap.** A wrong loop bound gives an unsafe "safe" bound. seL4's proof-linked approach removes it, but only for a verified kernel.
- **Optimization versus analyzability.** Compilers that ignore timing can make bounds worse (and can erase loop-bound information); WCET-aware compilers exist but remain research tools.
- **Security overlaps.** Predictable timing and [[Spectre Mitigations in Compilers|speculation hardening]] or constant-time code pull in the same direction (fewer data-dependent effects), but the hardware features that cause anomalies are the ones that make CPUs fast.

---

## ***Resources***

---

*The survey first, then the founding papers, then tools, standards and late-2026 work.*

**Survey and foundations**

- Reinhard Wilhelm, Jakob Engblom, Andreas Ermedahl, Niklas Holsti, Stephan Thesing, David Whalley, Guillem Bernat, Christian Ferdinand, Reinhold Heckmann, Tulika Mitra, Frank Mueller, Isabelle Puaut, Peter Puschner, Jan Staschulat, Per Stenström, [The Worst-Case Execution-Time Problem: Overview of Methods and Survey of Tools (ACM TECS 2008)](https://www.cse.chalmers.se/edu/course.2014/EDA421/Documents/Literature/ArtistSurveyPaperAlmostFinalVersion.pdf).
- Yau-Tsun Steven Li, Sharad Malik, [Performance Analysis of Embedded Software Using Implicit Path Enumeration (DAC 1995)](https://cecs.uci.edu/~papers/compendium94-03/papers/1995/dac95/pdffiles/27_1.pdf).
- Jan Reineke, [Caches in WCET Analysis: Predictability, Competitiveness, Sensitivity (PhD thesis, Saarland, 2008)](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/DissertationCachesInWCETAnalysis.pdf).
- Jan Reineke, Björn Wachter, Stephan Thesing, Reinhard Wilhelm, Ilia Polian, Jochen Eisinger, Bernd Becker, [A Definition and Classification of Timing Anomalies (WCET 2006)](https://www.rw.cdl.uni-saarland.de/people/reineke/private/publications/TimingAnomaliesWCET06.pdf). Cites Lundqvist and Stenström, "Timing anomalies in dynamically scheduled microprocessors", RTSS 1999.
- Liliana Cucu-Grosjean et al., [Measurement-Based Probabilistic Timing Analysis for Multi-path Programs (ECRTS 2012)](https://personals.ac.upc.edu/equinone/docs/2012/ecrts_2012.pdf).

**Tools and compilers**

- AbsInt, [aiT analysis phases](https://absint.com/ait/analysis.htm); [aiT release notes](https://www.absint.com/releasenotes/ait); [MTU qualification with CompCert and aiT](https://absint.com/mtu_fh.htm).
- Christian Ferdinand, Reinhold Heckmann et al., [Reliable and Precise WCET Determination for a Real-Life Processor (EMSOFT 2001)](https://researchr.org/publication/FerdinandHLMSTTW01); Ferdinand and Wilhelm's cache analysis report [SFB124-97-10 (1997)](https://publikationen.sulb.uni-saarland.de/bitstream/20.500.11880/25900/1/SFB124-97-10.pdf).
- AbsInt, [TimeWeaver](https://absint.com/timeweaver).
- Rodolfo Pellizzoni et al., [A Predictable Execution Model for COTS-Based Embedded Systems (RTAS 2011)](https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf).
- OTAWA, [An Open Toolbox for Adaptive WCET Analysis](https://hal.archives-ouvertes.fr/hal-01055378).
- WCC, [WCET-aware compilation (TUHH)](https://www.tuhh.de/es/esd/research/wcc); [WCET-aware register allocation](https://www.tuhh.de/es/esd/research/wcc/optimizations/register-allocation); [TU Dortmund project page](https://ls12-www.cs.tu-dortmund.de/daes/en/research/wcet-aware-compilation.html).
- Martin Schoeberl et al., [T-CREST: Time-predictable Multi-core Architecture for Embedded Systems (JSA 2015)](https://cs.york.ac.uk/rts/static/papers/Schoeberl2015.pdf).

**Standards and industry**

- EASA, [AMC 20-193 Use of multi-core processors (2022)](https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf); Rapita, [A(M)C 20-193 explained](https://rapitasystems.com/amc-20-193).
- TASKING, [WCET Analysis for Multicore Systems, Part 2 (2026)](https://www.tasking.com/content/worst-case-execution-time-wcet-analysis-for-multicore-systems-part-2-why-multicore-processors-change-everything).

**Late 2026 research**

- Feuilletin, Leothaud, Rokicki, Puaut, Derrien, [WCET Analysis of HLS-Generated Processors Using Abstract Interpretation (ECRTS 2026)](https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/LIPIcs.ECRTS.2026.14/LIPIcs.ECRTS.2026.14.pdf).
- [Bounding the WCET of a GPU Thread Block with a Multi-Phase Representation of Warps Execution (ECRTS 2025)](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECRTS.2025.11).
- Trustworthy Systems, [WCET analysis of seL4](https://trustworthy.systems/projects/OLD/wcet) (papers 2011 to 2026).

**Demos in this note** were run December 11, 2026 on a 4-vCPU Intel Xeon VM (Linux 6.18) with GCC 13.3.0 at `-O2` and `lp_solve` 5.5.2.5. The timing program is about 30 lines of C using `__rdtscp`; it isn't a published benchmark. The aiT TriCore factsheet and AbsInt's 25.10 release announcement refused the fetch, so the June 2026 release date comes from the factsheet's title in search results, and the per-release details of aiT's new features could not be confirmed. The ECRTS 2025 GPU paper was read by title and abstract only, and the 1989 timing-schema papers (Puschner and Koza; Shaw), Ferdinand's 1997 report and the 2001 EMSOFT paper by title only. The TASKING article's date reads 02.10.2026, which is October 2 if day-first.

---

## ***Related Notes***

---

*The analyses WCET is built from, the compiler passes that change it, and the systems that need it.*

- [[Ehrhart Polynomials and Counting Integer Points]]: closed-form iteration counts for affine loop nests, used by compiler-integrated loop analyzers.
- [[Abstract Interpretation]] and [[Dataflow Analysis]]: the framework for value, cache and pipeline analysis.
- [[Static Stack Usage Analysis]]: the memory twin, with the same longest-path structure and the same vendor.
- [[Call Graph Construction]], [[Binary Lifting and Decompilation]], [[Loop-Nesting Forests]] and [[Irreducible Control Flow]]: rebuilding control flow and loops from binaries.
- [[Loop Bound Analysis]]: how loop and recursion bounds are found automatically.
- [[Loop Invariants and Hoare Logic]] and [[Translation Validation]]: loop bounds and seL4's proof-linked analysis.
- [[Microarchitectural Performance Models]], [[Instruction Scheduling]] and [[CPU Microbenchmarking and Instruction Tables]]: average-case pipeline models and the latencies a sound model needs.
- [[Verified Compilers]]: CompCert's timing and stack gains at MTU.
- [[Register Allocation]], [[Code Layout]], [[Inlining]] and [[Loop Optimizations]]: the passes WCET-aware compilers retarget.
- [[Single-Path Code and Time-Predictable Compilation]], with [[Predication and Conditional Faulting]], [[Branch Lowering and If-Conversion]] and [[Constant-Time Code Generation]]: single-path code.
- [[Spectre Mitigations in Compilers]]: speculation, the source of both attacks and timing anomalies.
- [[Precise Hardware Sampling]] and [[Compiler Benchmarking Methodology]]: measuring time, and why the max of a measurement isn't a bound.
- [[GPU Kernel Compilers]]: the next platform timing analysis is reaching.
- [[Cache Partitioning and Memory Bandwidth Regulation]]: page coloring, Intel CAT and Arm MPAM, MemGuard and PREM, the usual multicore interference mitigations.
- [[Microkernels and seL4]], [[PREEMPT_RT and Real-Time Linux]] and [[CPU Scheduling]]: the systems that consume WCET bounds.
