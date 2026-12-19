---
tags:
  - compilers
  - backends
  - hardware-synthesis
  - high-level-synthesis
  - dataflow-circuits
  - elastic-circuits
  - latency-insensitive-design
  - fpga
  - dynamatic
  - circt
status: complete
sources:
  - https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf
  - https://dynamatic.epfl.ch/papers/FPGA_20_Dynamatic_From_C_C_to_Dynamically_Scheduled_Circuits.pdf
  - https://www.cs.upc.edu/~jordicf/gavina/BIB/files/FPGA2020.pdf
  - https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac06_self.pdf
  - https://sld.cs.columbia.edu/pubs/carloni_tcad01_lip.pdf
  - https://johnwickerson.github.io/papers/dss_fpga20.pdf
  - https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf
  - https://arxiv.org/html/2312.16300v1
  - https://www.epfl.ch/labs/lap/wp-content/uploads/2024/02/ElakhrasFeb23-Straight-to-the-Queue-Fast-Load-Store-Queue-Allocation-in-Dataflow-Circuits-FPGA.pdf
  - https://epfl.ch/labs/lap/wp-content/uploads/2024/05/ElakhrasMar24-Survival-of-the-Fastest-Enabling-More-Out-of-Order-Execution-in-Dataflow-Circuits-ISPFGA.pdf
  - https://ethz.ch/content/dam/ethz/special-interest/itet/cen-lab/dynamo-dam/publications/Xu_ASPLOS25_CRUSH.pdf
  - https://www.epfl.ch/labs/lap/wp-content/uploads/2026/03/ElakhrasMar25-ElasticMiter-Formally-Verified-Dataflow-Circuit-Rewrites-ASPLOS25.pdf
  - https://vca.epfl.ch/papers/asplos26_fvo.pdf
  - https://arxiv.org/pdf/2603.19856
  - https://api.crossref.org/works/10.1145%2F3748173.3779196
  - https://dynamo.ethz.ch/publications/
  - https://dynamatic.epfl.ch/
  - https://github.com/EPFL-LAP/dynamatic
  - https://circt.llvm.org/docs/Dialects/Handshake/
  - https://circt.llvm.org/docs/Dialects/DC/RationaleDC/
  - https://ar5iv.labs.arxiv.org/html/2408.08712
  - https://arxiv.org/pdf/2308.15120
  - https://infoscience.epfl.ch/record/232862?ln=en
  - https://researchr.org/publication/JosipovicGI19/bibtex
created: 2026-12-13
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Static Scheduling and Its Worst-Case Assumptions|Static Scheduling and Its Worst-Case Assumptions]]
    - [[#Latency-Insensitive and Elastic Design|Latency-Insensitive and Elastic Design]]
    - [[#Tokens, Bubbles and Marked Graphs|Tokens, Bubbles and Marked Graphs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Component Library|The Component Library]]
    - [[#From SSA to a Dataflow Circuit|From SSA to a Dataflow Circuit]]
    - [[#Worked Example: The Histogram Loop|Worked Example: The Histogram Loop]]
    - [[#Buffer Placement as a MILP|Buffer Placement as a MILP]]
    - [[#Memory: Load-Store Queues Without a Fetch Unit|Memory: Load-Store Queues Without a Fetch Unit]]
    - [[#Speculation: Squash and Replay in Hardware|Speculation: Squash and Replay in Hardware]]
    - [[#Out-of-Order Execution with Tags|Out-of-Order Execution with Tags]]
    - [[#Sharing Units Without Deadlock|Sharing Units Without Deadlock]]
    - [[#Mixing Static and Dynamic Control|Mixing Static and Dynamic Control]]
    - [[#Verifying Elastic Rewrites|Verifying Elastic Rewrites]]
    - [[#Compiler Infrastructure: Dynamatic, Handshake and DC|Compiler Infrastructure: Dynamatic, Handshake and DC]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Classic high-level synthesis fixes every operation's clock cycle at compile time, like a VLIW compiler. Dynamically scheduled HLS instead builds a circuit of small units that pass tokens over valid/ready handshakes, so each operation fires as soon as its data and dependences allow, like an out-of-order core. It wins on irregular code with data-dependent branches and memory accesses, and pays in area, clock speed and harder optimization.*

- **The idea.** Turn a C function into a *dataflow circuit*: every instruction becomes a unit, every value a channel with `valid` and `ready` wires, and control flow becomes token steering through branches, muxes and merges. "Operations start as soon as memory and control dependences allow it"; otherwise data waits on the handshake ([Josipović, Guerrieri and Ienne, IEEE CAS Magazine 2021](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)).
- **Why.** Static HLS can pipeline a loop well only when "memory accesses are provably independent and critical control decisions are determinable during code compilation"; otherwise it assumes the worst case every iteration (same source). On a histogram loop the static initiation interval (II) was 13 cycles and the dynamic one about 2.1.
- **Roots.** Latency-insensitive design (Carloni et al., 2001) and synchronous elastic circuits (Cortadella, Kishinevsky and Grundmann's SELF protocol, 2006) showed that registers and FIFOs can be inserted on handshake channels without changing what a circuit computes ([TCAD 2001](https://sld.cs.columbia.edu/pubs/carloni_tcad01_lip.pdf); [DAC 2006](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac06_self.pdf)). That freedom turns pipelining into a *buffer placement* problem, solved as a mixed-integer linear program over marked-graph models ([FPGA 2020](https://www.cs.upc.edu/~jordicf/gavina/BIB/files/FPGA2020.pdf)).
- **The hard parts** mirror an out-of-order processor: load-store queues for memory accesses that cannot be disambiguated at compile time, speculation with squash and replay, tagging for out-of-order completion, and sharing functional units without deadlock.
- **Late 2026.** [Dynamatic](https://dynamatic.epfl.ch/) 2.0, built on [[MLIR]] by EPFL and ETH Zurich, is the reference open-source compiler; CIRCT carries a Handshake dialect and a control-only DC dialect. The research front has moved to *verified* rewriting of elastic circuits (ElasticMiter, ASPLOS '25; Graphiti in Lean 4, ASPLOS '26) and to hybrids that keep static scheduling where it is cheaper (Piezo, OOPSLA 2024).

---

## ***The Problem***

---

*A compile-time schedule has to be correct for every possible run. When a branch outcome or a memory address is only known at run time, the schedule must assume the slow case every time, and loops that could overlap stay serialized.*

Consider the histogram kernel used throughout the Dynamatic papers ([FPGA '20 tutorial](https://dynamatic.epfl.ch/papers/FPGA_20_Dynamatic_From_C_C_to_Dynamically_Scheduled_Circuits.pdf)):

```c
void histogram(int feature[], float weight[], float hist[], int n) {
  for (int i = 0; i < n; ++i) {
    int   m  = feature[i];
    float wt = weight[i];
    hist[m] = hist[m] + wt;   // 10-cycle floating-point add in the tutorial
  }
}
```

Whether iteration `i+1` depends on iteration `i` depends on whether `feature[i+1] == feature[i]`, which is data. A static scheduler must assume it might, so each iteration waits for the previous floating-point add and store to finish. A dynamic circuit issues the next load immediately and only stalls when the addresses actually collide.

The same story holds for control. In a loop like the one below, a static scheduler "cannot determine whether function g and the addition are performed in a particular iteration", so it reserves time for `g` every iteration ([Cheng et al., FPGA 2020](https://johnwickerson.github.io/papers/dss_fpga20.pdf)):

```c
for (i = 0; i < N; i++)
  if (A[i] >= 0)
    s += g(A[i]);
```

| | Static HLS | Dynamic HLS |
|---|---|---|
| **When each op runs** | Fixed cycle chosen at compile time | When its inputs arrive and its successor is ready |
| **Controller** | One central finite-state machine | Distributed handshakes, no global schedule |
| **Unknown memory dependences** | Assume a dependence (raise II) | Check at run time in a load-store queue |
| **Unknown branch outcomes** | Reserve time for the longest path, or if-convert | Steer tokens; speculate if the condition is slow |
| **Processor analogy** | VLIW | Out-of-order superscalar |

The authors make the processor analogy themselves, noting that general-purpose, irregular workloads have historically favored run-time flexibility over VLIW-style compile-time scheduling ([CAS Magazine 2021](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)). The software side of that analogy is in [[Instruction Scheduling]] and [[Microarchitectural Performance Models]].

---

## ***Foundations***

---

*Three ideas carry the note: what a static HLS schedule is and why it is conservative, the latency-insensitive protocols that let hardware tolerate unknown delays, and the marked-graph model that says how fast a circuit full of tokens can run.*

### Static Scheduling and Its Worst-Case Assumptions

Classic HLS splits the job into scheduling, allocation and binding, and usually solves scheduling with the SDC linear program; the details are in [[High-Level Synthesis from Functional Languages#C-to-RTL HLS: Scheduling as Constraints|High-Level Synthesis from Functional Languages]]. For loops it applies modulo scheduling, the hardware cousin of software pipelining in [[Instruction Scheduling]]: a new iteration starts every II cycles, where II is bounded below by resources and by recurrences.

The recurrence bound is where static HLS hurts. For a loop-carried dependence cycle $c$ with total latency $\mathrm{lat}(c)$ spanning $\mathrm{dist}(c)$ iterations,

$$
\mathit{II} \;\ge\; \mathrm{RecMII} \;=\; \max_{c}\ \left\lceil \frac{\mathrm{lat}(c)}{\mathrm{dist}(c)} \right\rceil
$$

*In plain English: if a value takes 10 cycles to produce and the next iteration needs it, iterations cannot start faster than one every 10 cycles.* A static tool must include every cycle that *might* exist, including the possible `hist[m]` read-after-write above, because [[Pointer and Alias Analysis]] cannot prove it absent. A dynamic circuit pays the recurrence only on iterations where it actually occurs.

### Latency-Insensitive and Elastic Design

The hardware idea predates dynamic HLS by almost two decades and came from wires, not compilers. Carloni, McMillan and Sangiovanni-Vincentelli warned that "we will soon reach a point where more gates can be fit on a chip than can communicate in one cycle" ([TCAD 20(9), 2001](https://sld.cs.columbia.edu/pubs/carloni_tcad01_lip.pdf)). Their fix:

- Design the system as if every channel had zero delay.
- Wrap each module (the *pearl*) in a *shell* that speaks a latency-insensitive protocol, and require modules to be *stallable*.
- After layout, cut long wires with *relay stations*, which act like pipeline latches.
- **Theorem (informally):** two systems are *latency equivalent* when every channel carries the same ordered sequence of informative values, possibly at different times; replacing every process by a *patient* one preserves latency equivalence, so relay stations can be added without changing behavior.

Cortadella, Kishinevsky and Grundmann (UPC and Intel) simplified this into **SELF**, the Synchronous ELastic Flow protocol ([DAC 2006](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac06_self.pdf)). Each channel has a forward `valid` wire and a backward `stop` wire (today's tools call its inverse `ready`), which gives three states:

```mermaid
stateDiagram-v2
    direction LR
    Idle: Idle (valid = 0), a bubble
    Transfer: Transfer (valid = 1, stop = 0), token moves
    Retry: Retry (valid = 1, stop = 1), sender must hold
    Idle --> Transfer
    Idle --> Retry
    Transfer --> Idle
    Transfer --> Transfer
    Transfer --> Retry
    Retry --> Transfer
    Retry --> Retry
```

*Retry never goes straight to Idle: "the sender has a persistent behavior when a Retry cycle is produced", so a token once offered stays offered until taken.*

SELF's building blocks are the **elastic buffer** (EB), a FIFO built like a flip-flop from two latch halves, whose capacity must satisfy $C \ge L_f + L_b$ (forward plus backward latency, so at least 2 slots); the **join**, which fires only when all inputs are valid; and the **eager fork**, which hands each consumer its copy as soon as that consumer is ready and remembers who has been served. The key property: "The insertion of empty EBs in an elastic design preserves flow equivalence" (same source). That is the license every dynamic HLS optimizer relies on.

### Tokens, Bubbles and Marked Graphs

On a dataflow circuit, a *token* is a valid datum on a channel and a *bubble* is an empty slot. When a part of the circuit has no data-dependent choice (no merge that can pick either input), it behaves like a **marked graph**, a [[Petri Net Structural Reductions and Invariants|Petri net]] in which every place has one producer and one consumer. The FPGA '20 buffer paper extracts such choice-free cycles, called CFDFCs, and reasons about them with marked-graph theory ([Josipović et al., FPGA 2020](https://www.cs.upc.edu/~jordicf/gavina/BIB/files/FPGA2020.pdf)).

The standard marked-graph result is that the steady-state throughput of a strongly connected marked graph is set by its worst cycle:

$$
\Theta \;=\; \min_{\text{cycles } c} \frac{\text{tokens}(c)}{\text{latency}(c)}
$$

*In plain English: a loop of hardware that holds 1 token and takes 4 cycles to go around can produce at most one result every 4 cycles, however wide the rest of the circuit is.* Throughput $\Theta$ is the reciprocal of II. Adding registers lengthens cycles (lower $\Theta$) but shortens combinational paths (faster clock); adding FIFO slots adds room for bubbles so a fast path is not stalled by a slow sibling. Buffer placement trades these off.

---

## ***How We Got Here***

---

*Dynamic scheduling in hardware has three ancestors: dataflow machines, latency-insensitive chip design, and spatial compilers that mapped whole programs to hardware. Dynamatic joined them into a C-to-FPGA flow in 2018, and the field has since worked through the out-of-order processor playbook one feature at a time.*

```mermaid
timeline
    title Dynamically scheduled hardware synthesis
    2001 : Theory of latency-insensitive design (Carloni et al., TCAD)
    2006 : SELF synchronous elastic protocol (Cortadella et al., DAC)
    2017 : Out-of-order load-store queue for spatial computing (CASES)
    2018 : Dynamically scheduled HLS, Dynamatic (FPGA)
    2019 : Speculative dataflow circuits (FPGA)
    2020 : MILP buffer placement; DSS static islands (FPGA)
    2023 : Fast LSQ allocation (FPGA)
    2024 : Tagged out-of-order dataflow (FPGA); Piezo (OOPSLA); Dynamatic 2.0 on MLIR
    2025 : ElasticMiter and CRUSH (ASPLOS)
    2026 : Graphiti in Lean 4 (ASPLOS); EagerlyElastic (FPGA); MLIR experience report (LATTE)
```

- **2001-2006, elasticity.** Latency-insensitive design and SELF established that handshake circuits are correct by construction under buffer insertion ([Carloni et al.](https://sld.cs.columbia.edu/pubs/carloni_tcad01_lip.pdf); [SELF](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac06_self.pdf)). SELF claimed lower overhead than Carloni's protocol, which needed extra state and cost "an extra cycle of latency at merges and forks" by the SELF authors' account.
- **2017-2018, Dynamatic.** EPFL's Processor Architecture Laboratory (Josipović and Ienne) published an out-of-order load-store queue for spatial computing (CASES 2017, [record](https://infoscience.epfl.ch/record/232862?ln=en)) and then dynamically scheduled HLS from C (FPGA 2018), built on LLVM and emitting VHDL ([FPGA '20 tutorial](https://dynamatic.epfl.ch/papers/FPGA_20_Dynamatic_From_C_C_to_Dynamically_Scheduled_Circuits.pdf)).
- **2019-2020, making it fast.** Speculation (FPGA 2019, [bibtex](https://researchr.org/publication/JosipovicGI19/bibtex)), MILP buffer placement (FPGA 2020), and Cheng, Josipović, Constantinides, Ienne and Wickerson's *dynamic and static scheduling* (DSS), which wraps statically scheduled islands inside a dynamic circuit ([FPGA 2020](https://johnwickerson.github.io/papers/dss_fpga20.pdf)).
- **2023-2024, more out-of-order.** Faster LSQ allocation ([FPGA 2023](https://www.epfl.ch/labs/lap/wp-content/uploads/2024/02/ElakhrasFeb23-Straight-to-the-Queue-Fast-Load-Store-Queue-Allocation-in-Dataflow-Circuits-FPGA.pdf)) and tagged tokens for out-of-order completion ([FPGA 2024](https://epfl.ch/labs/lap/wp-content/uploads/2024/05/ElakhrasMar24-Survival-of-the-Fastest-Enabling-More-Out-of-Order-Execution-in-Dataflow-Circuits-ISPFGA.pdf)). Dynamatic was rebuilt on [[MLIR]] as version 2.0 under Apache 2.0, and its first user-group workshop was held at ETH Zurich in May 2024 ([Dynamatic](https://dynamatic.epfl.ch/)). On the Calyx side, Piezo unified static and dynamic control in one IL ([OOPSLA 2024](https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf)).
- **2025-2026, correctness.** As the rewrites grew more aggressive, the group turned to proving them: ElasticMiter model-checks rewrites, and Graphiti proves the out-of-order loop rewrite in Lean 4 (both below).

---

## ***How It Works***

---

*A dynamic HLS compiler is a software compiler front end ([[SSA Form]], alias analysis, loop analysis) attached to a back end that emits a network of handshake components instead of instructions. Then come the processor-design problems: buffering, memory ordering, speculation, reordering and sharing.*

### The Component Library

Every channel carries data plus `valid` and `ready`; a transfer happens when both are high on a rising clock edge ([CAS Magazine 2021](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)). CIRCT's [Handshake dialect](https://circt.llvm.org/docs/Dialects/Handshake/) names the same set:

| Component | Inputs → outputs | What it does | Software analogue |
|---|---|---|---|
| **fork** (eager) | 1 → N | Copies a token to each consumer as soon as that one is ready | One SSA value with many uses |
| **lazy fork** | 1 → N | Copies only when all consumers are ready at once | Same, more conservative |
| **join** | N → 1 | Fires when all inputs have tokens | Waiting on all operands |
| **branch** (`cond_br`) | data + cond → 2 | Routes the token to the true or false side | Conditional branch |
| **mux** | data × N + select → 1 | Forwards the input chosen by `select` (deterministic) | φ-node with a known predecessor |
| **merge** | N → 1 | Forwards whichever input arrives (nondeterministic) | φ-node when order cannot matter |
| **control merge** | N → 1 + index | Like merge, also says which input it took | Block entry recording the predecessor |
| **buffer** | 1 → 1 | Opaque (`seq`): breaks combinational paths, adds a cycle. Transparent (`fifo`): adds slots, no latency | Register / queue |
| **source / sink / constant** | | Always offers a token / always accepts and discards / emits a value when triggered | Constants, dead values |
| **load / store / memory** | | Send addresses and data to a memory or memory controller | Memory instructions |

Arithmetic units are joins with a datapath inside: an adder fires when both operands are valid and its consumer is ready. Pipelined units hold several tokens in flight.

### From SSA to a Dataflow Circuit

Dynamatic's translation works per basic block from an [[SSA Form]] IR ([CAS Magazine 2021](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf); [Xu, Murphy and Josipović, LATTE '26](https://arxiv.org/pdf/2603.19856)):

1. **Each instruction becomes a unit.** A value with several uses gets a fork; an unused output goes to a sink.
2. **Live-outs leave through branches.** Every value live at the end of a block goes through a `branch` that sends it to the successor actually taken; the other side gets nothing, which is how a not-taken path is "killed".
3. **Live-ins enter through muxes.** Every φ-node becomes a mux with one input per predecessor block.
4. **A data-less control path** enters each block through a control merge, whose index output drives the block's muxes so values from different iterations stay in program order. Muxes guaranteed to receive ordered inputs can be weakened to merges.
5. **Memory** goes to a memory controller or a load-store queue, chosen by dependence analysis.

A loop therefore becomes a ring: a mux at the header, the body, and a branch at the latch that either sends values back to the mux or out of the loop. A sketch of the loop-carried counter `i` in `for (i = 0; i < n; ++i)`, in Handshake-like notation written for this note:

```mlir
// header: pick the initial value on entry, the incremented value on the back edge
%sel, %idx   = control_merge %entry_ctrl, %back_ctrl
%i           = mux %idx [%zero, %i_next]
%i0, %i1, %i2 = fork [3] %i
%c           = cmpi slt, %i0, %n
%c0, %c1     = fork [2] %c
%inc         = addi %i1, %one
%i_next, %i_exit = cond_br %c0, %inc   // true: back to the mux; false: leave
// %i2 and %c1 feed the loop body and the body's own cond_br units
```

The control path is what makes this a faithful compilation of C: without the `control_merge` index, a merge could let iteration 3's value overtake iteration 2's.

```mermaid
flowchart LR
    entry([entry token]) --> CM{{control merge}}
    CM -- index --> MUX[mux i]
    zero([constant 0]) --> MUX
    MUX --> F[fork]
    F --> CMP[i < n]
    F --> ADD[i + 1]
    F --> BODY[loop body]
    CMP --> BR{branch}
    ADD --> BR
    BR -- true --> BUF[(buffer)] --> MUX
    BR -- false --> EXIT([exit])
```

*The buffer on the back edge is not optional: a ring with no register is a combinational loop. Where and how big that buffer is decides the loop's II, which is the next section's job.*

### Worked Example: The Histogram Loop

For the histogram kernel, the FPGA '20 tutorial describes the generated circuit: three basic blocks, a loop body executed 128 times containing the load, a 10-cycle floating-point adder `fadd_12` and `store_0`; `hist` goes through a load-store queue `LSQ_hist` of depth 16, while `feature` and `weight` go straight to memory controllers ([tutorial](https://dynamatic.epfl.ch/papers/FPGA_20_Dynamatic_From_C_C_to_Dynamically_Scheduled_Circuits.pdf)). At a 5 ns clock target the buffer optimizer put an 11-slot transparent FIFO between the address fork and the store, so addresses wait while the adder works, plus small opaque buffers to break combinational cycles; the main loop then reached throughput 1.00.

Against Vivado HLS with the same arithmetic units and RAMs, the IEEE CAS Magazine article reports ([Table I](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)):

| Benchmark | II static → dynamic | Clock period (ns) | Execution time (µs) | Slices |
|---|---|---|---|---|
| Histogram | 13.0 → 2.1 | 3.5 → 4.9 | 45.5 → 10.1 | 129 → 220 + 1073 (LSQ) |
| If loop add | 10.0 → 1.1 | 3.2 → 5.0 | 32.0 → 5.5 | 141 → 393 |
| Backtrack | 21.0 → 1.0 | 3.7 → 5.1 | 76.2 → 5.1 | 175 → 320 |
| Newton-Raphson | 8.0 → 1.0 | 5.4 → 5.5 | 4.3 → 0.6 | 201 → 348 |
| FIR | 1.0 → 1.0 | 2.9 → 3.6 | 2.9 → 3.6 | 47 → 178 |
| MatVec | 1.0 → 1.0 | 3.2 → 4.0 | 2.9 → 3.6 | 63 → 298 |

The pattern is the whole argument in one table: 4.5× to 15× faster on irregular kernels, about 20% slower and 3 to 5 times larger on regular ones (FIR, MatVec), where static HLS already reaches II = 1 and the handshake logic only costs clock period and area.

### Buffer Placement as a MILP

Buffers are free to insert for correctness but not for performance: opaque buffers cut critical paths and add latency, transparent ones add slack. Josipović, Sheikhha, Guerrieri, Ienne and Cortadella formulate placement as a mixed-integer linear program ([FPGA 2020](https://www.cs.upc.edu/~jordicf/gavina/BIB/files/FPGA2020.pdf)):

1. **Pick the cycles that matter.** A small ILP over the control-flow graph, using profiled edge counts, selects the most frequently executed CFG cycle; it is subtracted and the step repeats. Each selected cycle gives a choice-free subcircuit (CFDFC).
2. **Decide buffers.** Per channel $c$: $R_c \in \{0,1\}$ says whether an opaque buffer sits there; $N_c$ is its slot count.
3. **Timing constraints** propagate arrival times through units and reset them at opaque buffers, so every combinational path fits the target period $P$:
   $$ t^{\text{out}}_c \ge t^{\text{in}}_c - P_{\max} R_c, \qquad P \ge t^{\text{in}}_{c_2} \ge t^{\text{out}}_{c_1} + D_u $$
   *Read: delay accumulates along a path until a register resets it, and no path may exceed the clock period.*
4. **Throughput constraints** use a fluid retiming variable $r_u$ per unit to count tokens on each channel and bound throughput $\Theta$ by every opaque buffer:
   $$ \Theta_c = B_c + r_v - r_u, \qquad \Theta \le \Theta_c - R_c + 1, \qquad N_c = \Theta_c + \Theta^{\circ}_c,\ \ \Theta^{\circ}_c \ge \Theta R_c $$
   *Read: a channel with a register needs enough tokens to keep it busy and enough bubbles to let them move; its slot count is tokens plus bubbles.* $B_c$ marks back edges, which start with one token.
5. **Objective:** maximize $\sum_i w_i \Theta_i - \lambda \sum_c N_c$, throughput weighted by how often each CFDFC runs, minus a small charge for slots.

Results on Kintex-7 against a naive one-buffer-per-cycle heuristic: 1.2× to 33.8× speedups (FIR 6.5×, MatVec 7.1×, Gemver 7.7× at a 4 ns target), LUT overhead from +5% to +68%, mostly from FIFOs. Solve times ranged from 0.1 s to minutes, with three benchmarks hitting the 3,600 s timeout; splitting CFDFCs into disjoint sets recovered most of the quality quickly. This is the dynamic counterpart of modulo scheduling: instead of choosing a start cycle for each operation, the compiler chooses where time is allowed to accumulate.

### Memory: Load-Store Queues Without a Fetch Unit

When [[Pointer and Alias Analysis]] or polyhedral analysis (see [[Loop Optimizations#The Polyhedral Model|Loop Optimizations]]) cannot prove two accesses independent, the circuit sends them to a **load-store queue (LSQ)** that compares addresses at run time and forwards or orders as needed. The catch, unique to dataflow circuits: a processor LSQ learns program order from in-order fetch and decode, but here "an LSQ receiving memory requests out of order would not be able to decide which reorderings are legal" ([CAS Magazine 2021](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)).

- **Group allocation.** The in-order control path forks into the LSQ: when control enters a basic block, all of that block's memory accesses are allocated in the queue at once, recording program order.
- **The cost.** In the histogram row above the LSQ alone was 1,073 slices, roughly five times the rest of the circuit. LSQs are the main area and clock-period cost of the approach.
- **Shrink or shed.** Alias, polyhedral and a dedicated dataflow analysis split LSQs or remove them; in-order load/store pairs need none.
- **Faster allocation.** Allocating through the in-order control network serialized basic blocks; Elakhras et al. instead turn possible memory dependences into ordinary data dependences, with "sequentializer" components sending data-less allocation tokens. One motivating loop went from II 5 to II 2, with up to 74% lower execution time and about 27% geometric-mean reduction versus the original Dynamatic ([FPGA 2023](https://www.epfl.ch/labs/lap/wp-content/uploads/2024/02/ElakhrasFeb23-Straight-to-the-Queue-Fast-Load-Store-Queue-Allocation-in-Dataflow-Circuits-FPGA.pdf)).
- **No central queue at all.** R-HLS (Metz, Reissmann and Själander, NTNU) builds on the RVSDG, a region-based graph IR (compare [[Sea of Nodes]] and [[Intermediate Representations]]), and replaces the LSQ with memory state edges and a small address queue per possibly-aliasing store-load pair. Against the FPGA '23 design it reports about 10% lower execution time and about 79% fewer LUTs, with a 16% longer critical path ([arXiv 2408.08712](https://ar5iv.labs.arxiv.org/html/2408.08712)).

### Speculation: Squash and Replay in Hardware

A loop whose exit condition is slow (a floating-point compare, say) cannot start iteration $i+1$ until iteration $i$ decides whether to continue. Speculative dataflow circuits add three kinds of units ([FPGA 2019](https://researchr.org/publication/JosipovicGI19/bibtex), described in the [CAS Magazine](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf)):

- a **speculator** that injects a predicted condition before the real one arrives, marking tokens with a speculative bit;
- **save** units at region inputs that keep copies of tokens for replay;
- **commit** units at region outputs that pass correct speculative results and discard wrong ones, with a small control network carrying start, commit and squash events.

This is the hardware cousin of software speculation and recovery in [[Deoptimization and Speculation]], and of branch prediction in a core. Speculation added "no significant area overhead" in the reported results, unlike LSQs.

### Out-of-Order Execution with Tags

Dynamatic circuits are dynamically *scheduled* but still execute in order on each channel: "Successive operations must be kept in order since operands are not distinguishable" ([Elakhras et al., FPGA 2024](https://epfl.ch/labs/lap/wp-content/uploads/2024/05/ElakhrasMar24-Survival-of-the-Fastest-Enabling-More-Out-of-Order-Execution-in-Dataflow-Circuits-ISPFGA.pdf)). Matching operands by position is why merges become muxes. Tagging lifts this, borrowing the tagged-token idea of classic dataflow machines:

| Unit | Role |
|---|---|
| **Tagger** | Attaches a tag from a finite pool to each entering token |
| **Aligner** | Waits for tokens with matching tags on all inputs, taking the earliest complete set ("survival of the fastest") |
| **Controlled aligner** | Releases tags in an order given by a control input, for loop-carried or memory dependences |
| **Untagger** | Strips tags and returns them to the pool, which bounds tokens in flight and avoids deadlock |

Results versus Dynamatic: gemm and bicg 4.5×, matvec 4.1×, img-avg 2.1×, with LUT increases from 13% to 246%; one kernel with a loop-carried dependence (gsum_single) got slower, 0.55×, because tagging delayed its fastest paths. Gains are largest for nested loops with independent outer iterations and a high inner-loop II.

### Sharing Units Without Deadlock

Static HLS shares an expensive unit (a floating-point multiplier, a DSP block) by giving its users different cycles. Without a schedule, sharing is risky: "an uncareful sharing strategy leads to performance degradation and circuit deadlock" ([Xu and Josipović, ASPLOS 2025](https://ethz.ch/content/dam/ethz/special-interest/itet/cen-lab/dynamo-dam/publications/Xu_ASPLOS25_CRUSH.pdf)). The classic failure is head-of-line blocking: the shared unit computes operation A twice, A's second result sits in the output buffer behind its first, the join that needs B's result never fires, and nothing drains.

**CRUSH** fixes this with credits, the same idea as credit-based flow control in networks:

- each sharing operation holds credits, spends one per issue, and gets it back when its result leaves the output buffer;
- credits are capped at the output buffer's slots, so a result at the head of the line always has room, which removes head-of-line deadlock;
- a priority arbiter avoids a second deadlock where an absent request blocks others;
- initial credits are set to the operation's occupancy plus one, $N_{CC} = \Phi + 1$, to preserve II.

Against the prior in-order sharing approach: 12% fewer DSPs, 15% fewer flip-flops, 90% less optimization time and 4% lower execution time on average; against no sharing, 66% fewer DSPs.

### Mixing Static and Dynamic Control

Handshakes are pure overhead in regions with fixed latency and simple control, so several lines of work keep both:

- **DSS** (Cheng et al., FPGA 2020): pragma-marked regions are statically scheduled and "treated as black boxes when applying DS on the remainder of the program". A wrapper uses a shift register to track which outputs are valid, gates the island's clock on backpressure, and joins multiple inputs. Across benchmarks DSS saved 43% area versus pure dynamic scheduling and ran 1.75× faster than pure static ([paper](https://johnwickerson.github.io/papers/dss_fpga20.pdf)).
- **Piezo** (Kim, Li, Mohan, Butt, Sampson and Nigam, PACMPL OOPSLA 2024) builds the split into Calyx itself: "Static control is efficient but brittle; dynamic control incurs hardware costs to support compositional reasoning." Static code *refines* dynamic code (it admits a subset of the dynamic version's behaviors), so front ends can emit correct dynamic code and add `static<n>` annotations; the compiler infers latencies freely but promotes to static only where it pays ("We infer freely but promote cautiously"), compacts schedules, and shares cells across static and dynamic code. On 19 Polybench kernels the published version reports 0.82× the cycles and 0.52× the LUTs of Calyx ([paper](https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf)). The 2023 preprint measured a 2.5× geometric-mean speedup from schedule compaction against its own baseline ([arXiv v1](https://arxiv.org/html/2312.16300v1)).
- **Compiler-discovered dynamic scheduling** (Szafarczyk, Nabi and Vanderbauwhede, Glasgow) goes the other way: start from a static modulo-scheduled design and move only the loop parts with control-dependent recurrences or unpredictable memory accesses into dynamically scheduled processing elements connected by latency-insensitive channels. Implemented on Intel's SYCL HLS, it reports up to 3.7× average speedup over Dynamatic at 1.3× the area of static HLS, against 2.7× for Dynamatic, and 0.74× the static clock frequency ([arXiv 2308.15120](https://arxiv.org/pdf/2308.15120)). Its comparison crosses vendors (Quartus versus Vivado), so area figures are normalized to each tool's own static baseline.

### Verifying Elastic Rewrites

The more a compiler rewrites an elastic circuit (removing steering units, introducing tags), the easier it is to break the ordering that made it equivalent to the C program. Two 2025-2026 systems check this:

- **ElasticMiter** (Elakhras, Xu, Erhart, Ienne and Josipović, ASPLOS 2025) is a miter for latency-insensitive circuits: feed both circuits the same symbolic token sequences, decouple them with buffers, inject arbitrary stalls with nondeterministic wires, and model-check (nuXmv, CTL) that they produce the same token sequences. It verified 14 local rewrites of branches, muxes and suppress units, some only under stated contexts on token counts, values or timing, and in Dynamatic the rewrites gave a 24% mean latency reduction and 14% fewer flip-flops ([paper](https://www.epfl.ch/labs/lap/wp-content/uploads/2026/03/ElakhrasMar25-ElasticMiter-Formally-Verified-Dataflow-Circuit-Rewrites-ASPLOS25.pdf)). The rewrite system is not confluent and termination is only checked empirically.
- **Graphiti** (Herklotz, Elakhras, Camaioni, Ienne, Josipović and Bourgeat, ASPLOS 2026, Best Paper Honorable Mention) embeds dataflow circuits in Lean 4, gives components a transition-system semantics, and proves that the core rewrite introducing out-of-order loop execution (mux to tagged merge plus tagger/untagger) preserves refinement as a weak simulation. It matched the unverified out-of-order flow, ran 2.1× faster than in-order HLS and 5.8× faster than the verified static HLS tool Vericert, and the proof effort exposed a bug in the original out-of-order scheme for loops containing stores ([paper](https://vca.epfl.ch/papers/asplos26_fvo.pdf); [DYNAMO publications](https://dynamo.ethz.ch/publications/)). About 20 normalizing rewrites remain unproven, and an e-graph tool (egg, see [[E-Graphs and Equality Saturation]]) guides one step.

Both fit the wider pattern in [[Verified Compilers]] and [[Translation Validation]]: verify the risky transformation, check or trust the rest.

### Compiler Infrastructure: Dynamatic, Handshake and DC

- **Dynamatic 2.0** is "an academic, open-source high-level synthesis compiler" on MLIR, developed at EPFL's Processor Architecture Laboratory with the DYNAMO group at ETH Zurich, emitting RTL for AMD (Xilinx) FPGAs ([site](https://dynamatic.epfl.ch/); [GitHub](https://github.com/EPFL-LAP/dynamatic)). Its own experience report says the front end "is still reliant on the LLVM IR" through clang, that φ-nodes become muxes by MLIR pattern rewriting, that profiling data lives in a CSV because "no attribute can be attached to MLIR values", and that MLIR's block arguments make the φ-to-mux rewrite non-local ([LATTE '26](https://arxiv.org/pdf/2603.19856)). About 30 pull requests merge each month.
- **CIRCT's Handshake dialect** models "independent, unsynchronized processes" over FIFO channels with the operations in the table above ([docs](https://circt.llvm.org/docs/Dialects/Handshake/)). Its successor-or-lower-level **DC** dialect splits control from data: Handshake "assigns control semantics to *all* SSA values", while DC "aims to be strictly a control flow dialect", with data in ordinary `arith` ops, enabling control-only simplifications such as join closure and branch-to-select. DC is fully deterministic, so Handshake's nondeterministic `merge` and `control_merge` have no lowering to it ([DC rationale](https://circt.llvm.org/docs/Dialects/DC/RationaleDC/)). CIRCT's HLS flows are still described as not production-ready (see [[High-Level Synthesis from Functional Languages#Intermediate Languages: Calyx, CIRCT and Timeline Types|High-Level Synthesis from Functional Languages]]).

```mermaid
flowchart LR
    C[C / C++] --> CL[clang] --> LL[LLVM IR + alias and polyhedral analysis]
    LL --> CF[MLIR cf / arith / memref]
    CF --> HS[handshake: units and channels]
    HS --> MEM[memory interfaces: LSQ or controller]
    MEM --> BUF[buffer placement MILP + profiling]
    BUF --> OPT[rewrites: sharing, speculation, tags]
    OPT --> RTL[VHDL / Verilog] --> FPGA[Vivado]
```

*Dynamatic's flow as described in the FPGA '20 tutorial and the LATTE '26 report; exact pass order varies by version and flags.*

---

## ***Where It Is Now***

---

*As of December 2026 dynamic HLS is a mature academic field with one dominant open-source compiler and no mainstream vendor adoption. The active questions are correctness of aggressive rewrites, how much dynamism to keep, and new targets beyond C kernels.*

- **Dynamatic** (read December 2026): about 1,450 commits on `main`, 220 stars, no tagged releases on GitHub, version 2.0 on MLIR under Apache 2.0, AMD FPGA targets ([GitHub](https://github.com/EPFL-LAP/dynamatic); [site](https://dynamatic.epfl.ch/)). Its authors' March 2026 report weighs whether MLIR was the right foundation and lists fragile workarounds rather than a verdict ([LATTE '26](https://arxiv.org/pdf/2603.19856)).
- **2026 papers from the ETH DYNAMO group** ([publications](https://dynamo.ethz.ch/publications/)): *EagerlyElastic: Correct-by-Construction Eager Execution in Dynamically-Scheduled HLS* (Katsumi, Murphy, Josipović; FPGA '26, pp. 103-113, published February 2026, [Crossref](https://api.crossref.org/works/10.1145%2F3748173.3779196)); Graphiti (ASPLOS '26); HACE, HLS-tool-agnostic CDFG extraction from RTL (FPGA '26); and *It's About Time: Detecting Timing Side-Channel Vulnerabilities in High-Level Synthesis Designs* (CCS '26, to appear). 2025 work includes CRUSH and ElasticMiter (ASPLOS '25), PROMISE property mining for sequential synthesis (ICCAD '25), and a poster on dynamic scheduling for faster ML inference in hls4ml (FastML '25).
- **Hybrids are the consensus direction.** DSS, Piezo and the Glasgow compiler-discovered approach all keep static schedules where latency is known; the CAS Magazine article already named "rigidification" (replacing handshakes with fixed-latency schedules where dynamism is not needed) as a perspective.
- **CIRCT** keeps Handshake and DC as dialects, but its own HLS documentation still calls those flows not production-ready ([CIRCT HLS](https://circt.llvm.org/docs/HLS/)).
- **Vendors.** AMD Vitis HLS and its peers remain statically scheduled tools with dataflow regions between functions; none of the sources read describes a commercial tool adopting operation-level dynamic scheduling. The LLM-driven side of HLS is in [[LLM-Driven High-Level Synthesis]].

---

## ***Trade-offs & Open Problems***

---

*Dynamic scheduling buys performance on irregular code with area and clock period, and moves the compiler's hard problem from scheduling to buffering and ordering. Most open problems are about doing less of it, more safely.*

| Dimension | Static HLS | Dynamic HLS |
|---|---|---|
| **Irregular control and memory** | Worst-case II | Pays only for actual dependences: 4.5× to 15× on the CAS Magazine kernels |
| **Regular kernels** | II = 1, smallest, fastest clock | Same II, about 20% slower clock, 3 to 5 times the slices |
| **Area** | Central FSM, shared units | Handshake logic everywhere; LSQs dominate when present |
| **Predictability** | Cycle-exact latency | Latency depends on data; harder for timing analysis (see [[Worst-Case Execution Time Analysis]]) |
| **Optimization problem** | Scheduling (SDC, modulo) | Buffer placement MILP, which can time out on large kernels |
| **Composability** | Brittle: changes in one module's latency break callers | Latency-insensitive by construction |
| **Correctness risk** | Schedule checks | Ordering bugs from merges, tags and rewrites; verification is recent |

Open problems:

- **How much dynamism?** Every hybrid needs a rule for which region gets handshakes. DSS asks the user, Piezo uses a promotion heuristic, the Glasgow work uses modulo-scheduling analysis; none is a settled cost model.
- **LSQ cost.** The queue can dwarf the computation it protects. Better alias analysis, distributed queues (R-HLS) and hard LSQ macros are all candidates; the CAS Magazine authors suggested the last.
- **Buffer placement at scale.** The MILP is exact on small CFDFCs but timed out on three benchmarks in 2020, and the clock-period model is approximate, so achieved periods often missed targets.
- **Out-of-order versus area.** Tagging gave 4× on some kernels but added up to 246% LUTs and slowed kernels with tight recurrences.
- **End-to-end verification.** ElasticMiter verifies local rewrites under bounded sequences; Graphiti proves one key rewrite. A fully verified dynamic HLS flow, comparable to Vericert for static HLS, does not exist yet.
- **Security.** Data-dependent timing is the point of dynamic scheduling and also a side channel, which the CCS '26 paper on HLS designs addresses (title only read). This is the hardware face of [[Constant-Time Code Generation]].
- **Front ends.** Dynamatic still goes through LLVM IR because MLIR C front ends lack its optimizations ([LATTE '26](https://arxiv.org/pdf/2603.19856)).

---

## ***Resources***

---

*Start with the CAS Magazine survey for the whole picture, then SELF for the protocol and the FPGA '20 papers for the compiler.*

- **Overview:** Josipović, Guerrieri and Ienne, ["Synthesizing General-Purpose Code Into Dynamically Scheduled Circuits"](https://www.epfl.ch/labs/lap/wp-content/uploads/2021/10/JosipovicMar21_SynthesizingGeneralPurposeCodeIntoDynamicallyScheduledCircuits_IEEECSM.pdf), IEEE Circuits and Systems Magazine, 2021.
- **Tool tutorial:** Josipović, Guerrieri and Ienne, ["Dynamatic: From C/C++ to Dynamically Scheduled Circuits"](https://dynamatic.epfl.ch/papers/FPGA_20_Dynamatic_From_C_C_to_Dynamically_Scheduled_Circuits.pdf), FPGA 2020.
- **Elastic foundations:** Carloni, McMillan and Sangiovanni-Vincentelli, ["Theory of Latency-Insensitive Design"](https://sld.cs.columbia.edu/pubs/carloni_tcad01_lip.pdf), TCAD 2001; Cortadella, Kishinevsky and Grundmann, ["Synthesis of Synchronous Elastic Architectures"](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac06_self.pdf), DAC 2006.
- **Buffering:** Josipović, Sheikhha, Guerrieri, Ienne and Cortadella, ["Buffer Placement and Sizing for High-Performance Dataflow Circuits"](https://www.cs.upc.edu/~jordicf/gavina/BIB/files/FPGA2020.pdf), FPGA 2020.
- **Memory:** ["An Out-of-Order Load-Store Queue for Spatial Computing"](https://infoscience.epfl.ch/record/232862?ln=en), CASES 2017; Elakhras et al., ["Straight to the Queue"](https://www.epfl.ch/labs/lap/wp-content/uploads/2024/02/ElakhrasFeb23-Straight-to-the-Queue-Fast-Load-Store-Queue-Allocation-in-Dataflow-Circuits-FPGA.pdf), FPGA 2023; Metz, Reissmann and Själander, ["R-HLS"](https://ar5iv.labs.arxiv.org/html/2408.08712), arXiv 2408.08712.
- **Speculation and reordering:** Josipović, Guerrieri and Ienne, "Speculative Dataflow Circuits", FPGA 2019 ([bibtex](https://researchr.org/publication/JosipovicGI19/bibtex)); Elakhras et al., ["Survival of the Fastest"](https://epfl.ch/labs/lap/wp-content/uploads/2024/05/ElakhrasMar24-Survival-of-the-Fastest-Enabling-More-Out-of-Order-Execution-in-Dataflow-Circuits-ISPFGA.pdf), FPGA 2024.
- **Sharing:** Xu and Josipović, ["CRUSH"](https://ethz.ch/content/dam/ethz/special-interest/itet/cen-lab/dynamo-dam/publications/Xu_ASPLOS25_CRUSH.pdf), ASPLOS 2025.
- **Static/dynamic hybrids:** Cheng et al., ["Combining Dynamic & Static Scheduling in High-level Synthesis"](https://johnwickerson.github.io/papers/dss_fpga20.pdf), FPGA 2020; Kim et al., ["Unifying Static and Dynamic Intermediate Languages for Accelerator Generators" (Piezo)](https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf), OOPSLA 2024; Szafarczyk, Nabi and Vanderbauwhede, ["Compiler Discovered Dynamic Scheduling of Irregular Code in High-Level Synthesis"](https://arxiv.org/pdf/2308.15120).
- **Verification:** Elakhras et al., ["ElasticMiter"](https://www.epfl.ch/labs/lap/wp-content/uploads/2026/03/ElakhrasMar25-ElasticMiter-Formally-Verified-Dataflow-Circuit-Rewrites-ASPLOS25.pdf), ASPLOS 2025; Herklotz et al., ["Graphiti"](https://vca.epfl.ch/papers/asplos26_fvo.pdf), ASPLOS 2026.
- **Infrastructure:** [Dynamatic](https://dynamatic.epfl.ch/) and [its repository](https://github.com/EPFL-LAP/dynamatic); Xu, Murphy and Josipović, ["Is It a Good Idea to Build an HLS Tool on Top of MLIR?"](https://arxiv.org/pdf/2603.19856), LATTE 2026; CIRCT [Handshake dialect](https://circt.llvm.org/docs/Dialects/Handshake/) and [DC rationale](https://circt.llvm.org/docs/Dialects/DC/RationaleDC/).
- **Current work:** [ETH Zurich DYNAMO publications](https://dynamo.ethz.ch/publications/); EagerlyElastic metadata on [Crossref](https://api.crossref.org/works/10.1145%2F3748173.3779196).

---

## ***Related Notes***

---

*The static HLS and scheduling background, the software analysis that decides memory interfaces, and the verification work that now checks these circuits.*

- [[High-Level Synthesis from Functional Languages]] — Static HLS, SDC scheduling, Calyx, Filament and the Columbia functional dataflow circuits.
- [[Instruction Scheduling]] — List and modulo scheduling, the static side of the VLIW-versus-out-of-order analogy.
- [[Microarchitectural Performance Models]] — Out-of-order cores, whose LSQs, speculation and reorder logic these circuits rebuild in fabric.
- [[MLIR]] — Dynamatic 2.0 and CIRCT's Handshake and DC dialects.
- [[SSA Form]] — φ-nodes become muxes; block arguments are the MLIR form.
- [[Pointer and Alias Analysis]] — Decides whether an access needs a load-store queue.
- [[Loop Optimizations]] — Polyhedral dependence analysis used to remove LSQs.
- [[Deoptimization and Speculation]] — Software speculation with recovery, the analogue of squash and replay.
- [[Sea of Nodes]] — A graph IR related to the RVSDG behind R-HLS.
- [[Verified Compilers]] — Graphiti and Vericert in the wider verified-compilation picture.
- [[Translation Validation]] — Checking individual transformations, as ElasticMiter does for rewrites.
- [[E-Graphs and Equality Saturation]] — Used by Graphiti to guide a rewrite.
- [[Typestate and Session Types]] — Typed protocols, the software view of valid/ready handshakes.
- [[Constant-Time Code Generation]] — Why data-dependent timing is also a side channel.
- [[Worst-Case Execution Time Analysis]] — What becomes harder when latency depends on data.
- [[LLM-Driven High-Level Synthesis]] — The other active research front in HLS: LLM agents writing and tuning statically scheduled HLS C++.
- [[Logic Equivalence Checking]] — Cycle-accurate miters and sequential equivalence, which ElasticMiter adapts to latency-insensitive circuits.
