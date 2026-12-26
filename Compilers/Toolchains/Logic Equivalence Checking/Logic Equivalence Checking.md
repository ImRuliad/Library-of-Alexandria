---
tags:
  - compilers
  - toolchains
  - hardware
  - eda
  - formal-verification
  - equivalence-checking
  - sat
  - model-checking
  - hardware-verification
status: complete
sources:
  - https://researcher.watson.ibm.com/publications/verification-of-large-synthesized-designs
  - https://research.ibm.com/publications/equivalence-checking-using-cuts-and-heaps
  - https://khoury.northeastern.edu/~pete/courses/Decision-Procedures/2007-Fall/readings/Kuehlmann-et-al_Robust_Equivalence_Checking.pdf
  - https://people.eecs.berkeley.edu/~alanmi/research/fraigs/index.htm
  - https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf
  - https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf
  - https://www.di.ens.fr/~pouzet/cours/mpri/sheeran-FMCAD00.pdf
  - https://arxiv.org/pdf/2607.27498
  - https://arxiv.org/html/2512.06643v1
  - https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_equiv.html
  - https://yosyshq.readthedocs.io/projects/eqy/en/latest/quickstart.html
  - https://yosyshq.readthedocs.io/projects/eqy/en/latest/strategies.html
  - https://yosyshq.readthedocs.io/projects/eqy/en/latest/config.html
  - https://yosyshq.readthedocs.io/projects/eqy/en/latest/xprop.html
  - https://circt.llvm.org/docs/Tools/circt-lec/
  - https://www.synopsys.com/content/dam/synopsys/implementation%26signoff/datasheets/formality-and-formality-ultra-ds.pdf
  - https://www.synopsys.com/implementation-and-signoff/signoff/formality.html
  - https://origin-www.synopsys.com/blogs/chip-design/datapath-validation-artificial-intelligence-mathematical-cores.html
  - https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html
  - https://community.cadence.com/cadence_blogs_8/b/corporate-news/posts/conformal-ai-studio-improves-soc-designer-productivity-by-10x
  - https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution
  - https://neurips.cc/virtual/2026/161616
  - https://neurips.cc/virtual/2026/161622
  - https://arxiv.org/pdf/2608.21962
  - https://arxiv.org/pdf/2611.12712
  - https://arxiv.org/html/2512.20823v1
  - https://arxiv.org/html/2505.20302v3
created: 2026-12-18
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Gold, Gate and Compare Points|Gold, Gate and Compare Points]]
    - [[#The Miter|The Miter]]
    - [[#And-Inverter Graphs|And-Inverter Graphs]]
    - [[#Combinational vs Sequential Equivalence|Combinational vs Sequential Equivalence]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Industrial Flow|The Industrial Flow]]
    - [[#SAT Sweeping and Fraiging|SAT Sweeping and Fraiging]]
    - [[#Worked Example: One Sweep|Worked Example: One Sweep]]
    - [[#Bounded Checks and k-Induction|Bounded Checks and k-Induction]]
    - [[#Signal Correspondence|Signal Correspondence]]
    - [[#Retiming and State Mapping|Retiming and State Mapping]]
    - [[#Worked Example: A Retimed Register|Worked Example: A Retimed Register]]
    - [[#Don't-Cares and X Values|Don't-Cares and X Values]]
    - [[#Open-Source Tools: Yosys, EQY, ABC and circt-lec|Open-Source Tools: Yosys, EQY, ABC and circt-lec]]
    - [[#Beyond Gate-Level: C++ to RTL|Beyond Gate-Level: C++ to RTL]]
    - [[#The Parallel With Translation Validation|The Parallel With Translation Validation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Logic equivalence checking (LEC) proves that two versions of a circuit, usually the RTL a designer wrote and the netlist a synthesis tool produced, compute the same outputs for every input. It is the hardware world's oldest production use of formal methods, and it works for the same reason [[Translation Validation]] works for software compilers: the two sides are structurally similar, so the proof can be broken into many small pieces.*

- **What it checks.** Each version of a design between RTL and the final netlist can be checked against the one before, including late hand edits (ECOs). Cadence describes coverage from "RTL to the final LVS netlist", with no test vectors, because a solver covers every input ([Cadence Conformal](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html)).
- **How.** Pair up the registers and outputs of the two designs (the *compare points*), then prove that the combinational logic feeding each pair is the same. Each proof is a **miter**: XOR the two outputs and ask a [[CDCL SAT Solving|SAT solver]] whether the XOR can ever be 1.
- **Why it scales.** Engines don't prove the outputs equal in one shot. They find the many internal signals that are already equal, by random simulation, prove those with small SAT calls and merge them. This is **SAT sweeping**, or **fraiging** in Berkeley's ABC ([Mishchenko et al., ICCAD 2006](https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf)).
- **Where it gets hard.** If synthesis moves registers (retiming) or re-encodes state machines, the register pairing breaks. Then you need **sequential** equivalence: bounded checks, k-induction, signal correspondence or IC3 ([van Eijk, 2000](https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf); [Seufert & Scholl, 2026](https://arxiv.org/pdf/2607.27498)).
- **Late 2026.** Cadence's Conformal AI Studio and Synopsys Formality both market ML-guided, distributed engines with "up to 5X" runtime claims. Academic work has moved to *certified* sequential proofs, and LEC has become the bar for grading [[LLM-Generated RTL]]: in one study, 35 of 93 LLM designs that passed their testbench failed LEC ([Homs et al., NeurIPS 2026 workshop](https://neurips.cc/virtual/2026/161616)).

---

## ***The Problem***

---

*Synthesis, placement and routing tools are huge, aggressive compilers, and nobody can afford to resimulate a billion-gate netlist after every step. LEC exists so that only the RTL needs deep simulation, and every later version is proven to match it.*

A modern flow rewrites the design many times:

| Step | What changes | Why it could break behaviour |
|---|---|---|
| Logic synthesis | RTL becomes gates from a cell library; logic is restructured for timing and area | Optimizer bugs; RTL constructs that simulate one way and synthesize another |
| Sequential optimization | Constant registers removed, duplicate registers merged, state machines re-encoded, registers moved (retiming) | Register-by-register correspondence is lost |
| Test insertion | Scan chains threaded through every flip-flop | Must be functionally invisible when test mode is off |
| Physical implementation | Buffers, clock gating, gate resizing, hold fixes | Small local edits across millions of cells |
| [[Functional ECO and Patch Generation\|Functional ECO]] | A late RTL fix is patched directly into the netlist with spare gates | The patch is written by hand or by a tool, not by synthesis |

Simulation can't close this gap. A 64-bit adder alone has $2^{128}$ input pairs, and gate-level simulation of a full chip runs orders of magnitude slower than RTL simulation. Equivalence checking replaces "run the same tests again" with "prove the new version can't differ". It is also why designers can turn on aggressive synthesis: Synopsys's datasheet says Formality supports synthesis optimizations "without requiring users to disable them" to pass ([Formality datasheet, 2019](https://www.synopsys.com/content/dam/synopsys/implementation%26signoff/datasheets/formality-and-formality-ultra-ds.pdf)).

The same problem now appears in a new form. When an LLM writes RTL, a short testbench is a weak check. Formal equivalence against a reference finds far more bugs, as [[#Where It Is Now|Where It Is Now]] shows.

---

## ***Foundations***

---

*Four ideas carry the note: the two designs and the points where they are compared, the miter that turns equality into satisfiability, the and-inverter graph every engine works on, and the line between combinational and sequential equivalence.*

### Gold, Gate and Compare Points

The two designs have conventional names. The **golden** (or *reference*, or *gold*) design is the one you trust, usually the RTL. The **revised** (or *implementation*, or *gate*) design is the one under check, usually a netlist. Commercial tools use golden/revised; Yosys's EQY uses gold/gate ([EQY quickstart](https://yosyshq.readthedocs.io/projects/eqy/en/latest/quickstart.html)).

A **key point** is a place where the two designs should agree: a primary input or output, a flip-flop, a latch, or a black-boxed submodule's pins. **Mapping** pairs each golden key point with a revised one. Each paired output or register input then becomes a **compare point**: a proof obligation that the logic cones feeding the pair compute the same function of the mapped key points. Cadence's 2026 debug guide puts mapping first for this reason: "Correct mapping ensures that corresponding key points between golden and revised designs are paired accurately" ([Cadence, Jun 30 2026](https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution)).

Each compare point ends in one of three verdicts:

| Verdict | Meaning | Typical cause |
|---|---|---|
| **EQ** | Proven equal | Normal case |
| **NEQ** | A distinguishing input was found | A real bug, or a false NEQ from bad setup, constraints or mapping |
| **Abort** | Neither proven nor refuted within the time limit | Large cones, multipliers, resource sharing, X assignments |

The definitions of NEQ and abort above follow the same Cadence guide.

### The Miter

To prove two cones $f$ (golden) and $g$ (revised) equal, build one circuit that feeds the same inputs to both and XORs the outputs. This construction is a **miter**:

$$
M(x) \;=\; \bigvee_{i} \big( f_i(x) \oplus g_i(x) \big)
$$

*In plain English: $M$ is 1 exactly when some output bit differs for input $x$.* The designs are equivalent if and only if $M$ is unsatisfiable, so the question becomes a SAT problem. A satisfying assignment is a counterexample: a concrete input that shows the bug. This is the shape every engine below shares, from Brand's 1993 IBM work ([Brand, ICCAD 1993](https://researcher.watson.ibm.com/publications/verification-of-large-synthesized-designs)) to CIRCT's `circt-lec`, which asserts that the two outputs are distinct and reads unsat as "equivalent" and sat as "here is a counterexample" ([circt-lec docs](https://circt.llvm.org/docs/Tools/circt-lec/)).

The vault's [[LLM-Generated RTL]] note introduces the same construction from the benchmark side.

### And-Inverter Graphs

Engines don't work on Verilog or on cell netlists. They convert both sides into an **and-inverter graph (AIG)**: a DAG of two-input AND nodes whose edges may be complemented. Any Boolean function can be written this way, and the uniformity makes three tricks cheap ([Kuehlmann et al., TCAD 2002](https://khoury.northeastern.edu/~pete/courses/Decision-Procedures/2007-Fall/readings/Kuehlmann-et-al_Robust_Equivalence_Checking.pdf)):

- **Structural hashing.** When building a node, look up its (ordered) pair of inputs in a hash table; if that AND already exists, reuse it. Isomorphic logic in the two designs collapses into one node as the miter is built. This is hash-consing, the same idea as value numbering in a compiler.
- **Bit-parallel simulation.** Each node stores a 64-bit word of simulation values, so one pass over the graph evaluates 64 random input vectors.
- **Direct CNF encoding.** Each AND node becomes three clauses, so handing any cone to a SAT solver is mechanical.

AIGs are not canonical, unlike BDDs: one function has many AIGs. A **functionally reduced AIG (FRAIG)** adds the rule that no two nodes compute the same function. In a FRAIG built over both designs, two outputs are equivalent exactly when they land on the same node ([Mishchenko et al., FRAIGs](https://people.eecs.berkeley.edu/~alanmi/research/fraigs/index.htm)).

The same IR is what synthesis optimizes in the first place: ABC's rewriting, refactoring and technology mapping are in [[Logic Synthesis with And-Inverter Graphs]].

### Combinational vs Sequential Equivalence

**Combinational equivalence checking (CEC)** cuts the design at every flip-flop. Register outputs become free inputs and register inputs become outputs, so only the logic between registers is compared. This works only when the registers of the two designs correspond one to one, and it is sound but stricter than necessary: two designs can behave identically from reset while their logic differs in states that reset never reaches.

**Sequential equivalence checking (SEC)** compares behaviour over time. Build the *product machine* (both designs side by side, same inputs, both starting from reset) and prove that the miter output stays 0 in every reachable state:

$$
\forall n.\;\; \forall x_0 \dots x_n.\;\; \text{out}_G(s^G_0, x_0 \dots x_n) = \text{out}_R(s^R_0, x_0 \dots x_n)
$$

*In plain English: from reset, any input sequence of any length gives the same outputs on both sides.* This is a safety property ("the miter never fires"), so the whole toolbox of hardware model checking applies to it, from BDD reachability ([[Symbolic Model Checking]]) to SAT-based induction. It is also much harder, because it needs reasoning about reachable states, not one cycle of logic.

Production LEC is CEC plus enough sequential tricks to restore the register correspondence. Full SEC is used where the designs really differ in their state, as with retiming, or when comparing two independently written RTL designs, as in LLM benchmarks.

---

## ***How We Got Here***

---

*LEC went from BDDs on small blocks in the early 1990s, to structural engines that exploit similarity, to SAT sweeping on AIGs, to today's distributed and ML-tuned commercial tools. Sequential equivalence grew alongside it out of model checking.*

```mermaid
timeline
    title Equivalence checking lineage
    1993 : Brand at IBM, internal equivalences found by test generation, divide and conquer
    1997 : Kuehlmann and Krohm, cuts and heaps, BDDs on cut frontiers
    2000 : van Eijk, signal correspondence for sequential checking
         : Sheeran, Singh and Stalmarck, k-induction with a SAT solver
    2002 : Kuehlmann et al., AIG with hashing, BDD sweeping, SAT and simulation together (IBM Verity)
    2005 : FRAIGs at Berkeley
    2006 : ABC's improved CEC, SAT sweeping with counterexample-guided simulation
    2020s : Yosys equiv passes and EQY, CIRCT circt-lec
    2025 : Conformal AI Studio
    2026 : Certified sequential sweeps, LEC as the LLM-RTL benchmark bar
```

- **Early 1990s, BDDs.** [[Binary Decision Diagrams|Binary decision diagrams]] are canonical, so two circuits are equal if their BDDs are the same object. They blow up on multipliers and on some wide datapaths, which made pure BDD checking fragile.
- **1993, exploit similarity.** Brand's IBM paper extended the range of equivalence checking by combining a test generator with a divide-and-conquer approach ([IBM Research](https://researcher.watson.ibm.com/publications/verification-of-large-synthesized-designs)). The key observation, still central, is that a synthesized netlist shares many internal equivalences with its source, and proving those first splits one hard problem into many easy ones.
- **1997, cuts and heaps.** Kuehlmann and Krohm built BDDs for internal nets on automatically inserted *cut frontiers*, propagated the smallest BDDs first from a heap, stopped at a size limit, and controlled the **false negatives** that cuts create ([DAC 1997](https://research.ibm.com/publications/equivalence-checking-using-cuts-and-heaps)). A false negative here is a cut variable treated as free when in fact it can't take some values, so the check fails although the circuits agree.
- **2000, sequential.** van Eijk showed how to find equivalent signal pairs across two sequential circuits by a fixpoint that uses only combinational checks, including through retiming ([TCAD 2000](https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf)). The same year Sheeran, Singh and Stålmarck showed SAT-based induction for safety properties, with a Xilinx equivalence-checking case study ([paper](https://www.di.ens.fr/~pouzet/cours/mpri/sheeran-FMCAD00.pdf)).
- **2002, one graph, four engines.** Kuehlmann, Paruthi, Krohm and Ganai put structural hashing, BDD sweeping, a circuit SAT solver and random simulation on one AIG, interleaved with growing resource limits. On a 55,096-gate design this took 246 s and 82 MB against 8.3 hours and 357 MB for plain BDD sweeping ([TCAD 2002](https://khoury.northeastern.edu/~pete/courses/Decision-Procedures/2007-Fall/readings/Kuehlmann-et-al_Robust_Equivalence_Checking.pdf)).
- **2005 to 2006, SAT sweeping wins.** Berkeley's FRAIGs and then ABC's improved CEC replaced BDD sweeping with SAT, alternating rewriting, fraiging and a final miter call ([ICCAD 2006](https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf)). ABC became the open engine underneath academic flows and Yosys.
- **2020s, open tools and compiler IRs.** Yosys grew a family of `equiv_*` passes and the EQY driver; CIRCT added `circt-lec` on its SMT dialect.
- **2025 to 2026, ML-tuned engines and LLM benchmarks.** See [[#Where It Is Now|Where It Is Now]].

---

## ***How It Works***

---

*A production run reads both designs, maps key points, builds one AIG miter per compare point, kills most of the work with hashing and simulation, sweeps the rest with small SAT calls, and only then attacks the outputs. Sequential tricks restore the register mapping when synthesis broke it.*

### The Industrial Flow

```mermaid
flowchart TD
    A[Read golden RTL and revised netlist] --> B[Setup: constraints, black boxes, scan off, guidance from synthesis]
    B --> C[Map key points: names first, then function]
    C --> D{Unmapped points?}
    D -- yes --> C2[Fix naming, recode FSMs, sequential mapping]
    C2 --> C
    D -- no --> E[Build AIG miter per compare point]
    E --> F[Structural hashing and rewriting]
    F --> G[Random simulation: candidate equal nodes]
    G --> H[SAT sweep: prove and merge candidates]
    H --> I[SAT on miter output]
    I --> EQ[EQ]
    I --> NEQ[NEQ with counterexample]
    I --> AB[Abort: retry with partitioning, more effort, other engines]
```

Three practical points shape real runs:

- **Guidance from the synthesis tool.** The synthesis tool knows what it did, so it writes it down. Formality's guided setup reads a file from Design Compiler or Fusion Compiler (SVF) that records name changes, register optimizations and multiplier architectures ([Formality datasheet](https://www.synopsys.com/content/dam/synopsys/implementation%26signoff/datasheets/formality-and-formality-ultra-ds.pdf)). Guidance raises a trust question: a checker that takes it on faith inherits the synthesis tool's mistakes (see [[#Trade-offs & Open Problems|Trade-offs]]).
- **Triage order.** Cadence's guide fixes mapping first, then NEQs (split into false NEQs from setup and true NEQs from real differences), and only then aborts ([Cadence, 2026](https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution)). An abort on a block that is actually broken wastes the most time.
- **Hierarchy.** Large designs are usually checked block by block, with checked blocks black-boxed at the next level up; Formality's customer papers describe both full-chip flat runs and a hybrid hierarchical and flat approach for a 25M+ gate design ([Formality page](https://www.synopsys.com/implementation-and-signoff/signoff/formality.html)).

### SAT Sweeping and Fraiging

The output miter of two large cones is often too hard for SAT directly. But synthesized logic keeps most of the source's internal signals, possibly negated or restructured. SAT sweeping exploits this ([Mishchenko et al., ICCAD 2006](https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf)):

1. **Simulate.** Run random input words through the combined AIG until the partition of nodes by simulation signature stops changing. Nodes with equal (or complementary) signatures form *candidate classes*.
2. **Sweep in topological order.** For each candidate pair $(u, v)$, ask SAT whether $u \oplus v$ is satisfiable, with a small conflict limit.
    - **Unsat:** $u \equiv v$. Merge $v$ into $u$. Every node above now sees a smaller, more shared graph, so later calls get easier.
    - **Sat:** the model is a counterexample. Simulate it, which splits this class and usually several others. ABC's "intelligent simulation" also flips one input bit at a time around the counterexample to split more classes per SAT call.
    - **Out of budget:** leave the pair for later.
3. **Rewrite.** Apply DAG-aware AIG rewriting, which can merge equal logic without any SAT call.
4. **Miter.** Try the outputs with a growing budget; if they don't resolve, repeat from step 2 with larger limits.

The ablations in the 2006 paper show why each part matters. On industrial unsatisfiable miters, turning off rewriting made the total about 9.8 times slower, and running MiniSat on the plain CNF was more than 25 times slower. On one IWLS benchmark, `simple_spi`, the full method took 16.46 s and plain SAT took 981.31 s ([ICCAD 2006](https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf)).

The parallel to compilers is direct: random simulation proposes equalities, SAT confirms them, and merging is the same "find equal values and share them" step as global value numbering, except that the equalities are semantic, not syntactic. [[E-Graphs and Equality Saturation]] keeps all equal forms instead of merging to one; SAT sweeping proves equalities that no rewrite rule produced.

### Worked Example: One Sweep

The golden RTL and a resynthesized version:

```verilog
// golden
assign y = (a & b) | (a & c);

// revised: factored by synthesis
assign y = a & (b | c);
```

As AIG nodes (`!` is a complemented edge, and OR is built from AND and NOT):

```text
golden:  n1 = a & b
         n2 = a & c
         y_g = !( !n1 & !n2 )        // n1 | n2

revised: m1 = !( !b & !c )           // b | c
         y_r = a & m1

miter:   M = y_g XOR y_r
```

Simulation with eight random vectors gives `y_g` and `y_r` the same signature, so they become a candidate pair. `n1`, `n2` and `m1` each have signatures that match nothing on the other side, so they stay alone. One SAT call on `y_g XOR y_r` returns unsat; the two nodes merge, and $M$ becomes the constant 0. For three inputs, an exhaustive check (run as a small Python script for this note, December 18 2026) agrees: the two outputs match on all eight input combinations.

On a real netlist the same thing happens a million times, mostly on internal nodes, and the final output check is cheap because almost everything below it has already merged.

### Bounded Checks and k-Induction

When registers don't correspond, the tool must reason about time. Two methods sit at the base.

**Bounded equivalence (BMC).** Unroll the product machine $k$ cycles from reset and ask SAT for any $k$-cycle input sequence where the outputs differ. It finds bugs fast and gives a waveform, but "no difference in $k$ cycles" is not a proof. LLM-RTL benchmarks use exactly this: VeriThoughts runs Yosys `miter -equiv` and then `sat -seq 50`, a 50-cycle bounded check ([VeriThoughts](https://arxiv.org/html/2505.20302v3)).

**k-induction** turns the bounded check into a proof ([Sheeran, Singh & Stålmarck, 2000](https://www.di.ens.fr/~pouzet/cours/mpri/sheeran-FMCAD00.pdf)). With $P$ meaning "the outputs are equal in this state" and $T$ the transition relation:

$$
\begin{aligned}
\textbf{base:}\;& I(s_0) \wedge \textstyle\bigwedge_{j<k} T(s_j, s_{j+1}) \;\Rightarrow\; \bigwedge_{j\le k} P(s_j) \\
\textbf{step:}\;& \textstyle\bigwedge_{j\le k} \big(P(s_j)\big) \wedge \bigwedge_{j\le k} T(s_j, s_{j+1}) \;\Rightarrow\; P(s_{k+1})
\end{aligned}
$$

*In plain English: no difference in the first $k+1$ states from reset, and from any $k+1$ consecutive agreeing states (not necessarily reachable), the next state also agrees.* Plain induction can fail on a correct design because the step may start from an unreachable state. The paper's fix is to require the path in the step to be **loop-free** (all states distinct), which makes the method complete at the cost of about $n^2$ state-inequality constraints for a path of length $n$.

Yosys's `equiv_induct` uses a weak form of this: it proves the circuits can't diverge after producing equal outputs for at least $N$ cycles ([Yosys equiv passes](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_equiv.html)), and NotSoTiny grades sequential LLM outputs with `equiv_induct` at depth 30 ([Ghorab et al.](https://arxiv.org/html/2512.20823v1)). EQY's `sat` strategy is k-induction with default depth 5; its `sby` strategy can instead run PDR, also called IC3, through ABC ([EQY strategies](https://yosyshq.readthedocs.io/projects/eqy/en/latest/strategies.html)). IC3 learns an inductive invariant clause by clause instead of unrolling, and it is the same algorithm behind Spacer in [[Loop Invariants and Hoare Logic]].

### Signal Correspondence

Induction on the outputs alone usually fails, because "outputs are equal" is not inductive: two machines can agree now and still be in states that will diverge. The fix is to strengthen the hypothesis with **internal** equalities. van Eijk's *signal correspondence* looks for the largest equivalence relation on signals of both circuits (with polarity, so $u \equiv \neg v$ counts) such that ([TCAD 2000](https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf)):

1. corresponding signals agree in the initial state, and
2. if all corresponding signals agree in the current state, they agree in the next state.

Start with every pair that agrees at reset, then repeatedly split any class that condition 2 refutes, until nothing changes. This greatest fixpoint takes at most $|F|+1$ rounds for $|F|$ signals, and each round needs only combinational checks, which is why it scales. Condition 2 is one-step induction with all the equalities as the hypothesis. If the outputs end up in the relation, the designs are equivalent. The method does not need the two state encodings to match, because it relates signals by function, not by name; on retimed and optimized ISCAS'89 circuits it found equivalents for 54% of specification signals on average, and it is sound but not complete in general.

ABC's `scorr` generalizes this to $k$-step induction; a July 2026 paper notes that `scorr` switches off the loop-free constraint, which can make it miss provable equivalences ([Seufert & Scholl](https://arxiv.org/pdf/2607.27498)).

### Retiming and State Mapping

**Retiming** moves registers across combinational logic to balance path delays. After forward retiming across a gate, one register before the gate becomes registers after it, so there is no register in the revised design that holds the same value as any golden register. Two consequences follow:

- **Mapping fails.** Name-based and function-based register matching find nothing to pair.
- **Initial states must be translated.** The moved register's reset value has to be the old value pushed through the gate. If no such value exists, as when backward retiming would need a preimage that doesn't exist, the retimed design may be unreachable from any equivalent reset.

van Eijk handles retiming inside the fixpoint by adding the functions a lag-1 forward retiming would create, without moving latches, and proves the method complete for retimed circuits ([TCAD 2000](https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf)). Commercial flows mostly rely on the synthesis tool telling the checker which registers it retimed. Re-encoded state machines are the other common case: EQY's `[recode]` section lets you give the gold-to-gate mapping of FSM state codes when synthesis changes them ([EQY config](https://yosyshq.readthedocs.io/projects/eqy/en/latest/config.html)).

### Worked Example: A Retimed Register

A register moved forward across an inverter:

```verilog
// golden: register, then inverter
always @(posedge clk) if (rst) q <= 1'b0; else q <= d;
assign y = ~q;

// revised: inverter moved before the register
always @(posedge clk) if (rst) r <= 1'b1; else r <= ~d;
assign y = r;
```

There is no pair of registers with equal values, so combinational mapping fails. But the relation $r = \neg q$ holds at reset ($q=0$, $r=1$) and is preserved by every step ($q' = d$, $r' = \neg d$). Signal correspondence finds it at once, and with it the outputs $\neg q$ and $r$ are equal in every reachable state.

Now suppose a careless retiming copies the reset value instead of translating it:

```verilog
always @(posedge clk) if (rst) r <= 1'b0; else r <= ~d;   // wrong reset value
```

A bounded check of depth 1 already finds the difference: in the first cycle after reset, golden $y = \neg 0 = 1$ and revised $y = 0$. A small Python simulation of both versions for this note (December 18 2026) found no mismatch for any input sequence up to length 3 with the translated reset value, and a mismatch at cycle 0 with the copied one. Retiming bugs are often exactly this: the logic is right and the initial state is wrong.

### Don't-Cares and X Values

RTL often says "I don't care": `default: y = 'x;` in a case statement, or a register with no reset. Synthesis may pick any value for those bits. So equivalence must be one-directional: the netlist is allowed to be *more defined* than the RTL, never different where the RTL is defined. These are external don't-cares in the synthesis sense; how optimizers derive and use internal ones is in [[Don't-Cares and Boolean Relations]].

EQY makes this explicit. It reads the gold design with three-valued semantics (0, 1, X), reads the gate design with two-valued semantics where every X becomes an unconstrained value, and calls the result "a form of safe-replacement equivalence": every behaviour the gate can show must be one the gold allows, so properties proven on gold hold on gate ([EQY x-propagation](https://yosyshq.readthedocs.io/projects/eqy/en/latest/xprop.html)). This is the hardware form of *refinement*, the same notion [[Translation Validation]] uses when an LLVM optimization may replace `undef` or poison with any value. Cadence lists X-assignments among the typical causes of aborts ([Cadence, 2026](https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution)).

### Open-Source Tools: Yosys, EQY, ABC and circt-lec

| Tool | What it does | Notes |
|---|---|---|
| **Yosys `equiv_*`** | `equiv_make` builds a module with `$equiv` cells joining gold and gate signals; `equiv_simple` proves them with direct SAT; `equiv_induct` with temporal induction; `equiv_status` reports; `equiv_opt` checks a design before and after one optimization pass | `equiv_struct` assumes structural equivalence and can create bad `$equiv` cells when netlists differ, for example with swapped commutative inputs ([Yosys docs](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_equiv.html)) |
| **EQY** | Front end that reads gold and gate, matches nets by name or pattern, groups them into *fragments* and *partitions*, and proves each partition with a chosen strategy (`sat`, `sby`, `dummy`) | A failing partition yields a VCD trace; the quickstart example finds a shifter bug in one of 44 partitions of the NERV RISC-V core ([quickstart](https://yosyshq.readthedocs.io/projects/eqy/en/latest/quickstart.html)) |
| **ABC** | Berkeley's AIG engine: combinational (`cec`) and sequential (`scorr`, `dprove`) checking, fraiging, rewriting, PDR | The engine underneath most academic work and much of Yosys's formal flow; also Yosys's synthesis engine ([[Logic Synthesis with And-Inverter Graphs]]) |
| **circt-lec** | Compares two modules in CIRCT's `hw`, `comb` and `seq` dialects: wraps them in a `verif.lec` op, lowers to the SMT dialect, and runs Z3 or emits SMT-LIB | Equivalence is checked with bit-vector SMT instead of bit-blasting to an AIG ([circt-lec docs](https://circt.llvm.org/docs/Tools/circt-lec/)) |

A minimal EQY config, from its quickstart:

```ini
[gold]
read_verilog -sv nerv.sv
prep -top nerv
memory_map

[gate]
read_verilog -sv -DSHIFTER_BUG nerv_change.sv
prep -top nerv
memory_map

[collect *]
group regfile*

[strategy sby]
use sby
depth 2
engine smtbmc bitwuzla
```

`circt-lec` is the compiler-infrastructure route: because CIRCT is built on [[MLIR]], equivalence checking is one more lowering, into the same verification dialects that MLIR translation validation uses.

### Beyond Gate-Level: C++ to RTL

LEC needs the two designs to have the same timing: cycle $n$ of one is cycle $n$ of the other. That fails when the golden model is untimed C++ and the revised design is pipelined RTL, the usual situation after [[LLM-Driven High-Level Synthesis|high-level synthesis]] or hand-written datapaths. **Transaction-level equivalence** compares one call of the C++ function with one transaction of the RTL, whatever its latency. Synopsys's VC Formal DPV, descended from the HECTOR technology, proves "transactional equivalence between a golden specification in C/C++ and the RTL designs"; Synopsys reports Intel's most complex compression blocks converging in 20 to 30 hours with case splitting and assume-guarantee reasoning ([Synopsys blog, 2023](https://origin-www.synopsys.com/blogs/chip-design/datapath-validation-artificial-intelligence-mathematical-cores.html)). Arithmetic is the hard case, which is why the convergence story above leans on case splits and abstraction rather than raw solver power.

For latency-insensitive dataflow circuits the vault already covers a specialized miter: ElasticMiter model-checks that two elastic circuits produce the same token sequences under arbitrary stalls ([[Dynamically Scheduled HLS and Elastic Circuits]]).

### The Parallel With Translation Validation

LEC is [[Translation Validation]] for the synthesis compiler, invented earlier and deployed far more widely.

| | Software translation validation | Hardware LEC |
|---|---|---|
| Unit checked | One function or pass, per compilation | One block, per tool run |
| Correspondence | Simulation relation between source and target states | Key-point mapping between registers |
| Hints from the compiler | Credible compilation: the compiler emits the relation | SVF guidance from synthesis |
| Inferring the relation | Necula's validator infers branch correspondence | Function-based mapping, signal correspondence |
| Engine | SMT on bit-vectors and memory (Alive2) | SAT sweeping on AIGs; SMT in circt-lec |
| Undefined values | `undef`, poison; refinement | X, don't-cares; safe replacement |
| Status in the industry | Research and CI bots | Mandatory signoff for every chip |

Two reasons explain the gap in adoption. Hardware has no unbounded memory, pointers or loops in a single clock cycle, so each compare point is a finite Boolean problem. And a bug that reaches silicon can mean a respin, so the industry paid for the tooling decades before software compilers did.

---

## ***Where It Is Now***

---

*As of December 2026 the commercial engines compete on distributed runtime and ML-tuned abort resolution, the research front is certified sequential proofs and faster unrolling, and LEC has become the measuring stick for LLM-written hardware.*

**Commercial tools (vendor claims, not independently measured)**

- **Cadence Conformal AI Studio** (launched March 13 2025) bundles Conformal AI Equivalence, AI ECO (see [[Functional ECO and Patch Generation]]) and AI Low Power. Cadence claims up to 5X runtime from fully distributed engines, and 5X to 10X speedups for LEC abort resolution ([launch post](https://community.cadence.com/cadence_blogs_8/b/corporate-news/posts/conformal-ai-studio-improves-soc-designer-productivity-by-10x); [product page, updated Dec 2026](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html)). Its Conformal Abort Resolution reuses the Cerebrus reinforcement-learning setup to explore many solver recipes in parallel on aborting modules ([Cadence, Jun 30 2026](https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution)).
- **Synopsys Formality** markets "5X faster with ML-driven adaptive distributed verification", choosing a verification strategy from design characteristics ([Formality page, Apr 2026](https://www.synopsys.com/implementation-and-signoff/signoff/formality.html)).
- Neither vendor publishes the designs behind these figures.

**Research**

- **Certified sequential sweeping (July 2026).** Seufert and Scholl replace unrolling with IC3, use simulation to guess signal correspondences as invariant candidates, and emit certificates checked by Certifaiger, so the "equivalent" verdict does not depend on trusting the checker. On the 6s22-sec benchmarks their `ic3-sim` solved 310 of 310 within 20 s, against 302 for rIC3 and 294 for standard IC3; on `b15` it found 100% of signal correspondences where ABC's `scorr` found 6.16%. ABC's non-certifying `dprove` is still faster on many instances ([arXiv 2607.27498](https://arxiv.org/pdf/2607.27498)).
- **Fraiging inside BMC (December 2025).** FRAIG-BMC merges equivalent nodes as each frame is unrolled. On sequential-equivalence miters it reached much deeper bounds in an hour than ABC's BMC3 on most designs (for example `sasc` 654 vs 39, `i2c` 243 vs 20), though it was worse on `des3_area` and `dft` ([arXiv 2512.06643](https://arxiv.org/html/2512.06643v1)).

**LEC as the bar for LLM-written RTL**

- **Testbenches miss bugs.** On public GPT-3.5 and GPT-4 samples from RTLLM, 35 of the 93 that passed their testbench failed LEC, and 25 of those 35 also failed an assertion proven on the reference ([Homs et al., NeurIPS 2026 AI for Chip Design workshop](https://neurips.cc/virtual/2026/161616)). A separate audit of 690 outputs found 14.5% of testbench-accepted candidates functionally incorrect ([Huang, NeurIPS 2026 workshop](https://neurips.cc/virtual/2026/161622)).
- **But LEC is too strict for specs.** The same Homs et al. paper argues LEC penalizes valid microarchitectural differences and pairs it with formal property checking to say *which* behaviour broke. Their DAC 2026 work-in-progress SVApshot makes LLM-written assertions a regression "snapshot" for AI edits ([arXiv 2611.12712](https://arxiv.org/pdf/2611.12712)).
- **Equivalence without a reference.** NoTB (MLCAD 2026) runs pairwise sequential equivalence checks in JasperGold between designs from four LLM families and accepts a spec when a large cluster of equivalent designs spans several families: 94.7% precision at 27% coverage with four-family agreement on CVDP tasks ([arXiv 2608.21962](https://arxiv.org/pdf/2608.21962)).

See [[LLM-Generated RTL]] for the benchmarks themselves and [[Reward Hacking in Code Benchmarks]] for why the checker decides what a score means.

---

## ***Trade-offs & Open Problems***

---

*LEC is cheap and complete when the designs are structurally close, and it degrades quickly as they drift apart. Most open problems are about that drift: sequential changes, arithmetic, and the question of whether "equal to the reference" is even the right goal.*

- **Structural similarity is the whole trick.** SAT sweeping works because internal equivalences exist. Aggressive resynthesis, resource sharing and re-architected datapaths remove them, and the miter falls back to one hard SAT call. Aborts are the result.
- **Arithmetic.** Multipliers and other wide datapaths are a known hard case for bit-level engines ([[Bit-Vector Solving and Bit-Blasting#Why Multipliers Are Hard for SAT|why]], and what computer algebra can do about it). Production flows use guidance from the synthesis tool about the chosen multiplier architecture ([Formality datasheet](https://www.synopsys.com/content/dam/synopsys/implementation%26signoff/datasheets/formality-and-formality-ultra-ds.pdf)), or word-level datapath checkers such as DPV.
- **Sequential checks don't scale like combinational ones.** k-induction may need a large $k$ or strengthening invariants; IC3 can stall; signal correspondence is incomplete in general. Tools therefore restrict which sequential optimizations synthesis may do, or rely on synthesis guidance, which moves trust back onto the tool being checked unless the checker re-verifies it.
- **Setup is part of the proof.** Constraints, black boxes, scan-mode settings and X handling all change what is proven. A wrong constraint can make a real bug look equivalent. Cadence's guide puts mapping and false NEQs before solving for this reason.
- **Trusting the checker.** An "EQ" verdict is only as good as the checker. Certified proofs, as in the 2026 IC3 work, are the hardware answer to the same question [[Verified Compilers]] answers for software.
- **Reference-equivalence vs spec-correctness.** For LLM-generated designs, a correct design with a different pipeline depth fails LEC. Cross-model consensus and assertion checking are 2026 attempts to judge against the spec instead of against one reference.
- **Bounded is not proven.** Several LLM benchmarks use fixed-depth bounded checks (50 cycles in VeriThoughts, induction depth 30 in NotSoTiny). A bug that needs a longer warm-up passes.

---

## ***Resources***

---

*Founding papers first, then the engines and open tools, then vendors and late-2026 work.*

**Founding papers**

- Daniel Brand, [Verification of Large Synthesized Designs (ICCAD 1993)](https://researcher.watson.ibm.com/publications/verification-of-large-synthesized-designs).
- Andreas Kuehlmann and Florian Krohm, [Equivalence Checking Using Cuts and Heaps (DAC 1997)](https://research.ibm.com/publications/equivalence-checking-using-cuts-and-heaps).
- Andreas Kuehlmann, Viresh Paruthi, Florian Krohm and Malay K. Ganai, [Robust Boolean Reasoning for Equivalence Checking and Functional Property Verification (IEEE TCAD 2002)](https://khoury.northeastern.edu/~pete/courses/Decision-Procedures/2007-Fall/readings/Kuehlmann-et-al_Robust_Equivalence_Checking.pdf).
- C. A. J. van Eijk, [Sequential Equivalence Checking Based on Structural Similarities (IEEE TCAD 2000)](https://people.eecs.berkeley.edu/~alanmi/courses/2008_290A/papers/vaneijk_tcad00.pdf).
- Mary Sheeran, Satnam Singh and Gunnar Stålmarck, [Checking Safety Properties Using Induction and a SAT-Solver (FMCAD 2000)](https://www.di.ens.fr/~pouzet/cours/mpri/sheeran-FMCAD00.pdf).

**Engines and open tools**

- Alan Mishchenko, Jie-Hong Jiang, Satrajit Chatterjee and Robert Brayton, [FRAIGs: Functionally Reduced AND-INV Graphs](https://people.eecs.berkeley.edu/~alanmi/research/fraigs/index.htm).
- Alan Mishchenko, Satrajit Chatterjee, Robert Brayton and Niklas Een, [Improvements to Combinational Equivalence Checking (ICCAD 2006)](https://websrv.cecs.uci.edu/~papers/iccad06/papers/11B_1.pdf).
- YosysHQ, [Yosys equivalence-checking passes](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_equiv.html); EQY [quickstart](https://yosyshq.readthedocs.io/projects/eqy/en/latest/quickstart.html), [strategies](https://yosyshq.readthedocs.io/projects/eqy/en/latest/strategies.html), [config reference](https://yosyshq.readthedocs.io/projects/eqy/en/latest/config.html) and [x-propagation](https://yosyshq.readthedocs.io/projects/eqy/en/latest/xprop.html).
- CIRCT, [circt-lec](https://circt.llvm.org/docs/Tools/circt-lec/).

**Vendors**

- Cadence, [Conformal AI Studio product page](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html); [launch post (Mar 2025)](https://community.cadence.com/cadence_blogs_8/b/corporate-news/posts/conformal-ai-studio-improves-soc-designer-productivity-by-10x); [Mastering Advanced Debug in Conformal LEC (Jun 2026)](https://community.cadence.com/cadence_blogs_8/b/di/posts/mastering-advanced-debug-in-conformal-lec-mapping-to-ai-driven-abort-resolution).
- Synopsys, [Formality datasheet (2019)](https://www.synopsys.com/content/dam/synopsys/implementation%26signoff/datasheets/formality-and-formality-ultra-ds.pdf); [Formality product page (2026)](https://www.synopsys.com/implementation-and-signoff/signoff/formality.html); [VC Formal DPV and datapath validation (2023)](https://origin-www.synopsys.com/blogs/chip-design/datapath-validation-artificial-intelligence-mathematical-cores.html).

**Late 2026 research**

- Tobias Seufert and Christoph Scholl, [Certified Sequential Sweep Without Unrolling (arXiv, Jul 2026)](https://arxiv.org/pdf/2607.27498).
- Changyuan Yu, Wenbin Che and Hongce Zhang, [FRAIG-BMC: Functional Reduction to Speed Up Bounded Model Checking (arXiv, Dec 2025)](https://arxiv.org/html/2512.06643v1).
- Bernat Homs, Oscar Palomar, Miquel Moreto and Marcelo Orenes-Vera, [Equivalence Checking Reveals, Assertions Clarify (NeurIPS 2026 workshop)](https://neurips.cc/virtual/2026/161616), and [Will AI Mess My RTL? (DAC 2026 WIP)](https://arxiv.org/pdf/2611.12712).
- Yu-Hui Huang, [Beyond Mutation Coverage: Auditing Verdict Reliability in RTL Generation Benchmarks (NeurIPS 2026 workshop)](https://neurips.cc/virtual/2026/161622).
- Elisavet Lydia Alvanaki, Je Yang, Biruk Seyoum and Luca P. Carloni, [NoTB: Oracle-Free Triage of LLM-Generated RTL via Cross-Model Formal Consensus (MLCAD 2026)](https://arxiv.org/pdf/2608.21962).
- [NotSoTiny](https://arxiv.org/html/2512.20823v1) and [VeriThoughts](https://arxiv.org/html/2505.20302v3): LLM-RTL benchmarks graded by Yosys equivalence checks.

**Demos in this note** are pen-and-paper worked examples, checked with a short pure-Python script (Python 3.13) on December 18 2026. No hardware tools were run: this environment can't install Yosys, ABC or a SAT solver.

---

## ***Related Notes***

---

*The software twin of LEC, the hardware flows it checks, and the solvers and proof ideas it shares with the rest of the vault.*

- [[CDCL SAT Solving]]: the engine for each miter, now with congruence closure of its own.
- [[Translation Validation]]: the same per-run equivalence idea for software compilers, including refinement with undefined values.
- [[Bit-Vector Solving and Bit-Blasting]]: word-level queries turned into the same and-inverter graphs.
- [[Verified Compilers]]: proving the tool once instead of checking every output.
- [[LLM-Generated RTL]]: where LEC now grades model output, and the miter from the benchmark side.
- [[LLM-Generated Testbenches and Assertions]]: assertions as the complement to equivalence when judging against a spec.
- [[LLM-Driven High-Level Synthesis]] and [[High-Level Synthesis from Functional Languages]]: flows whose output needs transaction-level, not cycle-level, equivalence.
- [[Dynamically Scheduled HLS and Elastic Circuits]]: ElasticMiter, a miter for latency-insensitive circuits.
- [[Verified High-Level Synthesis]]: proving the HLS compiler instead of checking its output.
- [[E-Graphs and Equality Saturation]] and [[Superoptimization]]: other ways compilers find and prove equal expressions.
- [[Loop Invariants and Hoare Logic]]: IC3/PDR and inductive invariants on the software side.
- [[MLIR]]: the infrastructure under CIRCT's `circt-lec`.
- [[Reward Hacking in Code Benchmarks]]: why the checker defines what a benchmark score means.
- [[Symbolic Model Checking]]: BDD reachability on product machines, the first way sequential equivalence was checked.
- [[Formal Methods in Practice]]: model checking in industry, from the Distributed Systems side of the vault.
- [[Logic Synthesis with And-Inverter Graphs]]: the optimizer LEC checks, on the same AIG IR, with `&fraig` reused as a synthesis pass.
- [[Craig Interpolation in Synthesis and Verification]]: two-copy SAT encodings whose proofs yield ECO patches and interpolation-based model checking for sequential equivalence.
- [[Functional ECO and Patch Generation]]: patching a signed-off netlist to a changed spec, with LEC localizing the change and signing off the patch.
- [[Exact Logic Synthesis]]: SAT-based resynthesis of small windows, whose results the checker re-verifies on the whole design.
- [[Binary Decision Diagrams]]: the canonical representation early LEC relied on, and why variable order made it fragile.
- [[Don't-Cares and Boolean Relations]]: the same miter, simulation and SAT machinery used to find care sets instead of to prove equivalence.
- [[SAT-Based Design Debugging]]: finding which gates or statements explain a counterexample, once a true NEQ is confirmed.
- [[Proof Complexity for Solver Builders]]: which circuit identities have short proofs, and why finding matching nodes matters.
- [[XOR and Algebraic Reasoning in Solvers]]: how multipliers are checked with polynomials when SAT sweeping finds no matching nodes.
- [[Relational Verification and Hyperproperties]]: the software version of comparing two designs, where matching up the steps is the hard part.
