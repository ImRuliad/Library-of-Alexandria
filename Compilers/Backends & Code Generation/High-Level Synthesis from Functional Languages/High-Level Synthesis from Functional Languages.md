---
tags:
  - compilers
  - backends
  - hardware-synthesis
  - high-level-synthesis
  - fpga
  - functional-programming
  - hardware-description-languages
  - scheduling
  - circt
status: complete
sources:
  - https://docs.amd.com/r/en-US/ug1399-vitis-hls/Recursive-Functions
  - https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs
  - https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf
  - https://cgi.cse.unsw.edu.au/~cs4601/refs/papers/tcad-hls.pdf
  - https://web.csl.cornell.edu/courses/ece6775/pdf/lecture13.pdf
  - https://www.cse.chalmers.se/edu/year/2012/course/TDA956/Papers/Lava98.pdf
  - https://researchr.org/publication/BjesseCSS98/bibtex
  - https://www.cl.cam.ac.uk/~am21/research/sa
  - https://www.cl.cam.ac.uk/~am21/papers/hicss_2003.pdf
  - https://www.cs.ox.ac.uk/people/bernard.sufrin/personal/HANDEL/Operation-centric_hardware_description_and_synthesis.pdf
  - https://en.wikipedia.org/wiki/Bluespec
  - https://raw.githubusercontent.com/B-Lang-org/bsc/main/README.md
  - https://people.csail.mit.edu/bthom/pldi20.pdf
  - https://bibtex.github.io/DAC-2012-BachrachVRLWAWA.html
  - https://raw.githubusercontent.com/chipsalliance/chisel/main/README.md
  - https://github.com/freechipsproject/chisel3/releases
  - https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html
  - https://research.utwente.nl/en/publications/using-rewriting-to-synthesize-functional-languages-to-digital-cir/
  - https://jeapostrophe.github.io/conferences/2013-tfp/proceedings/tfp2013_submission_22.pdf
  - https://clash-lang.org/blog/2026-04-28-clash110/
  - https://clash-lang.org/blog/2026-08-31-clash-v1.10.1/
  - https://www.cs.princeton.edu/~ad4048/pdfs/latte-2026-submission-14.pdf
  - https://www.cs.columbia.edu/~sedwards/papers/zhai2015hardware-tr.pdf
  - https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf
  - https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf
  - https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf
  - https://google.github.io/xls/
  - https://google.github.io/xls/dslx_reference
  - https://arxiv.org/abs/2102.09713
  - https://arxiv.org/html/2312.16300v1
  - https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf
  - https://arxiv.org/abs/2304.10646
  - https://dynamatic.epfl.ch/
  - https://circt.llvm.org/docs/HLS/
  - https://www.arxiv.org/abs/2404.04815
  - https://www.arxiv.org/pdf/2602.01401
  - https://arxiv.org/pdf/2601.19941
created: 2026-12-13
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Circuit Can and Cannot Be|What a Circuit Can and Cannot Be]]
    - [[#Scheduling, Allocation and Binding|Scheduling, Allocation and Binding]]
    - [[#Three Ways to Get There|Three Ways to Get There]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#C-to-RTL HLS: Scheduling as Constraints|C-to-RTL HLS: Scheduling as Constraints]]
    - [[#Loop Pipelining and the Initiation Interval|Loop Pipelining and the Initiation Interval]]
    - [[#Embedded Generators: Chisel and Lava|Embedded Generators: Chisel and Lava]]
    - [[#Clash: Haskell Functions as Components|Clash: Haskell Functions as Components]]
    - [[#Bluespec: Guarded Atomic Rules|Bluespec: Guarded Atomic Rules]]
    - [[#Turning Recursion into a State Machine|Turning Recursion into a State Machine]]
    - [[#Dataflow Circuits from Functional Code|Dataflow Circuits from Functional Code]]
    - [[#Geometry of Synthesis: Recursion Unfolded in Time|Geometry of Synthesis: Recursion Unfolded in Time]]
    - [[#Intermediate Languages: Calyx, CIRCT and Timeline Types|Intermediate Languages: Calyx, CIRCT and Timeline Types]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*High-level synthesis (HLS) compiles a program into a circuit instead of into instructions. Mainstream HLS starts from restricted C++ and spends its effort on scheduling; functional approaches start from Haskell, Scala or a typed calculus and spend theirs on getting rid of the things circuits cannot have, above all unbounded recursion and functions passed as values. Each approach gives up something different: performance control, generality, or the stack.*

- **The target is fixed hardware.** A circuit has a finite number of wires and registers chosen before it runs, so anything whose size is decided at run time (a call stack, a heap, a closure) has to be eliminated, bounded or built explicitly. AMD's Vitis HLS 2026.2 still says plainly that "Recursive functions cannot be synthesized" and that constructs "must be of a fixed or bounded size" ([UG1399 Recursive Functions](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Recursive-Functions); [Unsupported Constructs](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs)).
- **C-to-RTL HLS** (Vitis HLS, the academic Dynamatic covered in [[Dynamically Scheduled HLS and Elastic Circuits]], Calyx-based compilers) takes loops and arrays and decides which operation runs in which clock cycle on which hardware unit. The classic formulation turns this into a linear program over a *system of difference constraints* that solves to integers ([Cong and Zhang, DAC 2006](https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf)).
- **Embedded generators** (Lava, Chisel) use a functional host language only at *elaboration time*: Haskell or Scala code runs once to build a netlist, so higher-order functions and recursion are free because they vanish before hardware exists ([Lava, ICFP 1998](https://www.cse.chalmers.se/edu/year/2012/course/TDA956/Papers/Lava98.pdf); [Chisel, DAC 2012](https://bibtex.github.io/DAC-2012-BachrachVRLWAWA.html)).
- **Functional HDLs** treat the program *as* the circuit. In Clash "every function denotes a component and every function application denotes an instantiation", and a rewrite system specializes away polymorphic and function-typed binders; recursive functions are handled "poorly" because they would denote an "infinitely deep" component ([Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html); [Baaij and Kuper, TFP 2013](https://research.utwente.nl/en/publications/using-rewriting-to-synthesize-functional-languages-to-digital-cir/)). Bluespec describes hardware as guarded atomic rules and lets the compiler build the scheduler ([bsc README](https://raw.githubusercontent.com/B-Lang-org/bsc/main/README.md)).
- **Recursion and higher-order code do compile**, by the same moves as a software back end: monomorphize, CPS-convert, defunctionalize, and make the stack an explicit RAM ([Zhai et al. 2015](https://www.cs.columbia.edu/~sedwards/papers/zhai2015hardware-tr.pdf)); or unfold recursion in time with indexed memories, as [[Geometry of Interaction and Token Machines|Geometry of Synthesis]] does.
- **Late 2026:** Clash 1.10 (April 2026) and 1.10.1 (August 31, 2026) are current; Chisel 7 ships through CIRCT's `firtool`; a LATTE '26 paper builds a Clash back end on CIRCT and argues CIRCT "struggles to natively encode purely functional languages" ([Clash 1.10](https://clash-lang.org/blog/2026-04-28-clash110/); [LATTE '26](https://www.cs.princeton.edu/~ad4048/pdfs/latte-2026-submission-14.pdf)). [[LLM-Driven High-Level Synthesis|Agentic and LLM-driven HLS]] is the loudest new research direction, with HLS C++ rather than Haskell as its target ([Zhang et al., 2026](https://www.arxiv.org/pdf/2602.01401)).

---

## ***The Problem***

---

*A software compiler can lean on a stack, a heap and a program counter that the hardware already provides. A hardware compiler has to build all three out of the program, so every language feature becomes a question of how many gates it costs and whether its size is known in advance.*

Take three small programs and ask what circuit each one is:

| Program | Software meaning | Circuit meaning | Problem |
|---|---|---|---|
| `y = a*b + c` | Three instructions | One multiplier, one adder, wires | None: this is the easy case |
| `for i in 0..N: acc += x[i]*w[i]` | A loop | Either N copies of the multiply-add (unrolled) or one copy reused over N cycles (sequential), or a pipeline that starts a new iteration every few cycles | *Which* one, and how fast the clock can run, is the whole design |
| `fib n = if n<2 then n else fib (n-1) + fib (n-2)` | A recursive function using the call stack | A component containing two copies of itself, forever | No finite circuit; needs a stack the compiler must invent |
| `map f xs` with `f` passed at run time | A closure call | A wire carrying "a function" | Wires carry bits; a function has no fixed bit width |

Two further pressures shape the field:

- **Time is explicit.** In software, how long an add takes is the CPU's business. In hardware the compiler chooses the clock cycle each operation runs in, how many operations chain combinationally within one cycle, and how many copies of each unit to build. That is a scheduling problem much closer to [[Instruction Scheduling]] for VLIW machines than to anything a CPU back end does.
- **Designers want control.** Hardware engineers care about every register. Clash promises that "the compiler will *never* infer / invent more logic than what is specified in the circuit description" ([Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html)); C-to-RTL tools promise the opposite, to invent the datapath for you. The functional approaches in this note sit at different points between those two promises.

---

## ***Foundations***

---

*Three ideas carry the rest of the note: what a synchronous circuit is in programming-language terms, the scheduling-allocation-binding split at the heart of every HLS tool, and the three architectural routes from a high-level program to register-transfer level (RTL) code.*

### What a Circuit Can and Cannot Be

A synchronous digital circuit is combinational logic (a pure function from bits to bits) plus registers that update on each clock tick. In programming terms:

- **Combinational logic = a pure, first-order, non-recursive function on fixed-width values.** It has no time; its output follows its inputs after some delay.
- **A register = a delay by one tick.** Clash models a signal as "an (infinite) list of samples", and `register` as a value "that only changes state at the tick of the global *clock*" ([Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html)).
- **Feedback must pass through a register.** Clash's tutorial puts it neatly: "value-recursion corresponds directly to a feedback loop", while "a recursively defined function would denote an *infinitely* deep / structured component, something that cannot be turned into an actual circuit" (same source).
- **Every value has a fixed width.** Baaij and Kuper call such a type *representable*: "a type whose values can be encoded by a fixed number of bits" ([TFP 2013](https://jeapostrophe.github.io/conferences/2013-tfp/proceedings/tfp2013_submission_22.pdf)). Functions, polymorphic values and recursive data types are not representable.

So the gap between a functional program and a circuit is exactly the gap between full lambda calculus and a first-order, monomorphic, non-recursive language of fixed-size data with a delay operator. Every system below closes that gap a different way.

### Scheduling, Allocation and Binding

C-to-RTL HLS decomposes the job into three decisions, usually made on a control-data flow graph built from a compiler IR:

| Step | Question | Example decision |
|---|---|---|
| **Scheduling** | In which clock cycle (control step) does each operation run? | The two multiplies run in cycle 0, the add in cycle 2 |
| **Allocation** | How many of each functional unit (multiplier, adder, memory port) to build? | One multiplier, one adder |
| **Binding** | Which unit runs which operation, and which register holds which value? | Both multiplies share multiplier 0 |

The result is a *finite-state machine with datapath*: a controller that steps through the schedule and steers multiplexers in front of shared units. Scheduling is the hard part, and the dominant formulation (SDC) is in [[#C-to-RTL HLS: Scheduling as Constraints|How It Works]].

### Three Ways to Get There

```mermaid
flowchart LR
    subgraph HLS["C-to-RTL HLS"]
        C["C/C++ with pragmas"] --> IR1["LLVM / MLIR IR"] --> SCH["schedule, allocate, bind"] --> FSMD["FSM + datapath"]
    end
    subgraph GEN["Embedded generator"]
        S["Scala / Haskell program"] --> ELAB["run it once<br/>(elaboration)"] --> NET["netlist / FIRRTL"]
    end
    subgraph FHDL["Functional HDL / compiler"]
        H["Haskell / BSV / typed calculus"] --> NORM["specialize, inline,<br/>remove recursion"] --> NET2["first-order netlist"]
    end
    FSMD --> V["Verilog / VHDL"]
    NET --> V
    NET2 --> V
    V --> SYN["vendor synthesis,<br/>place and route"]
```

- **C-to-RTL HLS** infers the architecture. You write an algorithm; the tool picks the cycle-by-cycle hardware. Control comes through pragmas (unroll, pipeline, partition).
- **Embedded generators** are *staged* programs in the sense of [[Multi-Stage Programming]]: the host language computes a circuit, then disappears. The circuit is exactly what you built; the host language only makes building it easier.
- **Functional HDLs and compilers** give the language a hardware meaning directly. Clash, Bluespec and the Columbia FHW compiler all take a high-level program and *compile* it, which means they must handle (or reject) recursion and higher-order functions themselves.

---

## ***How We Got Here***

---

*Two traditions grew in parallel: the CAD community's behavioural synthesis from C, built around scheduling algorithms, and the functional programming community's view of circuits as functions, built around embedding and rewriting. They meet in MLIR-based infrastructure like CIRCT.*

```mermaid
timeline
    title Functional and high-level hardware synthesis
    1998 : Lava, circuits as Haskell functions (ICFP)
    2000-2001 : SAFL, statically allocated functional language (Cambridge)
    2003 : Bluespec Inc. founded
    2004 : Hoe and Arvind, operation-centric synthesis (TCAD)
    2006 : SDC scheduling (DAC)
    2007 : Geometry of Synthesis (POPL)
    2012 : Chisel (DAC)
    2013 : Clash rewriting to netlists (TFP)
    2015-2019 : Columbia FHW, recursion to stack machines and dataflow
    2020 : Koika (PLDI); bsc open-sourced
    2021 : Calyx IL (ASPLOS)
    2023 : Filament timeline types (PLDI)
    2024 : Allo (PLDI); Dynamatic 2.0 on MLIR
    2026 : Clash 1.10; Clash on CIRCT (LATTE)
```

- **1998, Lava.** Bjesse, Claessen, Sheeran and Singh embedded circuit descriptions in Haskell, with one description given several interpretations: simulation, formulas for formal verification, and VHDL or layout generation ([ICFP 1998, pp. 174-184](https://researchr.org/publication/BjesseCSS98/bibtex); [paper](https://www.cse.chalmers.se/edu/year/2012/course/TDA956/Papers/Lava98.pdf)). Wiring patterns were Haskell combinators such as composition (`>->`) and `row`.
- **2000-2001, SAFL.** Mycroft and Sharp's *Statically Allocated Functional Language* went the other way: compile the functional program itself, but forbid general recursion so that all storage is fixed at compile time. A later stream extension states the rule directly: "To achieve static allocation general recursion is dis-allowed (as in SAFL)", only tail recursion is allowed, and "Functions become modules that provide call and return buses" ([Frankau and Mycroft, HICSS 2003](https://www.cl.cam.ac.uk/~am21/papers/hicss_2003.pdf); [Statically Allocated Systems](https://www.cl.cam.ac.uk/~am21/research/sa)).
- **2003-2004, Bluespec.** Arvind (MIT) and Joe Stoy founded Bluespec Inc. in June 2003; Lennart Augustsson was the main designer and implementer of the language ([Wikipedia](https://en.wikipedia.org/wiki/Bluespec)). Hoe and Arvind's TCAD paper described hardware as guarded rules executed atomically, with a five-stage MIPS-subset processor written in eight hours that was "competitive in size and speed" with nearly five days of hand-written Verilog ([TCAD 23(9), 2004](https://www.cs.ox.ac.uk/people/bernard.sufrin/personal/HANDEL/Operation-centric_hardware_description_and_synthesis.pdf)).
- **2006, SDC.** Cong and Zhang reduced most HLS scheduling constraints to difference constraints solvable as a linear program ([DAC 2006](https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf)). The same group's commercial tool, AutoESL's AutoPilot, "originated from UCLA xPilot project", and their 2011 survey with Xilinx engineers presents SDC as the scalable scheduling formulation for FPGA HLS ([Cong et al., TCAD 30(4), 2011](https://cgi.cse.unsw.edu.au/~cs4601/refs/papers/tcad-hls.pdf)). That survey does not say outright which scheduler AutoPilot ships.
- **2007-2011, Geometry of Synthesis.** Ghica compiled a higher-order language straight into circuits via game semantics and the geometry of interaction, later adding affine recursion ([POPL 2007](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/); [ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)). Details are in [[Geometry of Interaction and Token Machines]].
- **2012, Chisel.** Berkeley's *Constructing Hardware in a Scala Embedded Language* brought the generator approach to processor design at scale ([DAC 2012, pp. 1216-1225](https://bibtex.github.io/DAC-2012-BachrachVRLWAWA.html)).
- **2013, Clash.** Baaij and Kuper showed that a term rewrite system can eliminate polymorphic and function-typed binders from Haskell with "minor and reasonable restrictions on the input" ([TFP 2013](https://research.utwente.nl/en/publications/using-rewriting-to-synthesize-functional-languages-to-digital-cir/)).
- **2015-2019, recursion for real.** Edwards's group at Columbia compiled recursive Haskell through CPS and defunctionalization into stack machines ([Zhai et al. 2015](https://www.cs.columbia.edu/~sedwards/papers/zhai2015hardware-tr.pdf)), then into latency-insensitive dataflow circuits ([Townsend, Kim and Edwards, CC 2017](https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf); [FHW report, 2019](https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf)).
- **2020, Kôika and open-source Bluespec.** Bourgeat, Pit-Claudel, Chlipala and Arvind distilled Bluespec into a core language with a Coq-verified compiler to circuits ([PLDI 2020](https://people.csail.mit.edu/bthom/pldi20.pdf)); the same year Bluespec's `bsc` was released under a BSD licence ([Wikipedia](https://en.wikipedia.org/wiki/Bluespec)).
- **2021-2024, intermediate languages.** Calyx gave HLS front ends a shared IL mixing structure and control ([arXiv 2102.09713](https://arxiv.org/abs/2102.09713)); Filament put cycle-level timing in types ([PLDI 2023](https://arxiv.org/abs/2304.10646)); Allo separated hardware customizations from algorithms ([PLDI 2024](https://www.arxiv.org/abs/2404.04815)); Dynamatic moved its dynamically scheduled HLS to MLIR ([Dynamatic](https://dynamatic.epfl.ch/)).

---

## ***How It Works***

---

*Each subsection takes one route and shows, with a small example, what the compiler does to turn source into hardware and where recursion and higher-order functions go. The C-to-RTL pieces come first because the functional systems either reuse them (scheduling, pipelining) or deliberately avoid them.*

### C-to-RTL HLS: Scheduling as Constraints

*SDC scheduling gives each operation an integer start cycle and expresses dependencies, timing and latency limits as differences between those integers. Because the constraint matrix is totally unimodular, an ordinary LP solver returns integer schedules.*

Give each operation $v$ a start cycle $s_v$. Cong and Zhang restrict every constraint to the form

$$
s_u - s_v \le d \qquad (d \text{ a constant})
$$

which is a *system of difference constraints* ([DAC 2006](https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf)). In plain English: every rule is of the form "this operation must start at most (or at least) so many cycles after that one". Such systems form a weighted graph, feasibility is a negative-cycle check, and the constraint matrix is totally unimodular, so the LP relaxation already has an integer optimum.

Typical constraints, for an edge $u \to v$ in the dataflow graph with $u$ taking $\ell_u$ cycles:

$$
s_v - s_u \ge \ell_u \quad\text{(data dependence)} \qquad
s_{\text{sink}} - s_{\text{source}} \le L \quad\text{(latency bound)}
$$

The first says $v$ cannot start until $u$'s result exists; the second caps total latency at $L$ cycles. Clock period enters as a chaining constraint: if the combinational delay from $u$ to $v$ is longer than one clock period, they must be at least one cycle apart (a simplified reading of the paper's cycle-time constraints, which also cover multicycle paths). Resource limits are *not* difference constraints; the paper models them "heuristically" by adding precedence edges from a linear order of operations.

**Worked example.** $y = a\cdot b + c\cdot d + e$, multipliers with 2-cycle latency (pipelined, accepting one input per cycle), adders with 1:

| Op | Two multipliers | One multiplier (extra edge $s_{m_2} - s_{m_1} \ge 1$) |
|---|---|---|
| $m_1 = a\cdot b$ | cycle 0 | cycle 0 |
| $m_2 = c\cdot d$ | cycle 0 | cycle 1 |
| $t = m_1 + m_2$ | cycle 2 | cycle 3 |
| $y = t + e$ | cycle 3 | cycle 4 |
| Total | 4 cycles | 5 cycles |

The resource edge is the heuristic part: it serializes $m_1$ before $m_2$, and binding then maps both onto the one multiplier with a multiplexer in front. The SDC paper reported schedules on average 16% better than the SPARK HLS tool in estimated worst-case cycles, solved in typically under two seconds ([DAC 2006](https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf)).

### Loop Pipelining and the Initiation Interval

*Loop pipelining is modulo scheduling applied to hardware: start a new iteration every II cycles. Two lower bounds, one from resources and one from loop-carried dependences, decide how small II can be.*

A pipelined loop "allows a new iteration to begin processing, II cycles after the start of the previous iteration", and II = 1 is fully pipelined ([Cornell ECE 6775, Pipelining](https://web.csl.cornell.edu/courses/ece6775/pdf/lecture13.pdf)):

$$
\text{ResMII} = \max_r \left\lceil \frac{\text{ops}(r)}{\text{units}(r)} \right\rceil \qquad
\text{RecMII} = \max_{c} \left\lceil \frac{\text{latency}(c)}{\text{distance}(c)} \right\rceil \qquad
\text{MII} = \max(\text{ResMII}, \text{RecMII})
$$

ResMII says you cannot start iterations faster than your busiest resource can serve them. RecMII says that a value fed back from one iteration to the next (a dependence cycle $c$ with total latency and iteration distance) limits the rate. MII is "a lower bound, not necessarily achievable" (same source). This is the same mathematics as software pipelining in [[Instruction Scheduling#Software Pipelining and Modulo Scheduling|Instruction Scheduling]], with the difference that the hardware compiler also chooses `units(r)`.

**Example.** A floating-point dot product:

```c
float acc = 0;
for (int i = 0; i < N; i++)
#pragma HLS pipeline II=1
    acc += x[i] * w[i];
```

If the floating-point adder takes, say, 4 cycles, the `acc → add → acc` cycle has latency 4 and distance 1, so RecMII = 4 and the tool cannot honour II = 1. The usual fix keeps four partial sums and adds them at the end, which reassociates floating-point addition and therefore changes rounding ([[Floating-Point Semantics]]). The same restructuring problem appears in [[Loop Optimizations]] and [[Vectorization]].

### Embedded Generators: Chisel and Lava

*In an embedded HDL the functional language runs at elaboration time and produces a circuit. Recursion, higher-order functions and polymorphism are all allowed because none of them survive into the circuit; the price is that you design the hardware yourself.*

Chisel "adds hardware construction primitives to Scala" so designers write "parameterizable circuit generators" that emit synthesizable Verilog via FIRRTL and CIRCT's `firtool` ([Chisel README](https://raw.githubusercontent.com/chipsalliance/chisel/main/README.md)). A sketch of a generator for an FIR filter with any coefficient list:

```scala
class Fir(coeffs: Seq[Int], w: Int) extends Module {
  val io = IO(new Bundle {
    val in  = Input(SInt(w.W))
    val out = Output(SInt())          // width inferred
  })
  // Scala builds a shift register: in, RegNext(in), RegNext(RegNext(in)), ...
  val taps = Seq.iterate(io.in, coeffs.length)(RegNext(_, 0.S))
  // Scala's map and reduce run once, now; they build multipliers and an adder chain
  io.out := taps.zip(coeffs).map { case (t, c) => t * c.S }.reduce(_ +& _)
}
```

`Seq.iterate`, `map` and `reduce` are ordinary higher-order Scala functions. They execute when the generator runs and leave behind `coeffs.length` registers, multipliers by constants and an adder chain; no function value or loop exists in the hardware. This is [[Multi-Stage Programming]] with Scala as the first stage and hardware as the second, and [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]] by construction. Lava did the same in Haskell, and its multiple interpretations (simulate, verify, emit VHDL) are the embedded-DSL equivalent of running one program through several back ends ([Lava 1998](https://www.cse.chalmers.se/edu/year/2012/course/TDA956/Papers/Lava98.pdf)).

What generators give up: there is no scheduling, no inference of pipelines, and no compilation of a *runtime* recursive algorithm. A recursive Scala function can build a recursive *structure* (a tree of adders of known depth), but it cannot make hardware that recurses on data it sees at run time.

### Clash: Haskell Functions as Components

*Clash compiles a subset of Haskell through GHC's front end, then rewrites GHC Core until every binder has a fixed bit width, then emits VHDL, Verilog or SystemVerilog. Higher-order functions and polymorphism disappear by specialization and inlining; general recursion mostly does not compile.*

Clash "transforms these high-level descriptions to low-level synthesizable VHDL, Verilog, or SystemVerilog", with the reading that "every function denotes a component and every function application denotes an instantiation of said component" ([Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html)). The tutorial's multiply-accumulate:

```haskell
ma acc (x, y) = acc + x * y

macT acc (x, y) = (acc', o)
  where
    acc' = ma acc (x, y)
    o    = acc

mac xy = mealy macT 0 xy

topEntity
  :: Clock System -> Reset System -> Enable System
  -> Signal System (Signed 9, Signed 9) -> Signal System (Signed 9)
topEntity = exposeClockResetEnable mac
```

`macT` is a pure function from (state, input) to (new state, output). `mealy` "creates a sequential circuit from a combinational circuit that has the same Mealy machine type": a register holds `acc`, and `macT` becomes a multiplier and an adder feeding it (same source). `ma` and `macT` are polymorphic in the number type, but the top entity "must be completely monomorphic" and "completely first-order", which forces every type to a fixed width.

**How function types disappear.** Baaij and Kuper's rewrite system works on Core and aims for a program in which "polymorphic and function-type binders can be completely eliminated" ([TFP 2013](https://research.utwente.nl/en/publications/using-rewriting-to-synthesize-functional-languages-to-digital-cir/)). Its rules include type specialisation (`TypeSpec`), specialisation on non-representable arguments (`NonRepSpec`, i.e. make a copy of `map` for each function argument it is called with), case-of-known-constructor (`CaseCon`), and inlining of non-representable bindings. It deliberately uses a rule called `LamApp` rather than plain β-reduction, "to preserve sharing", because duplicating a subterm in hardware duplicates gates ([paper](https://jeapostrophe.github.io/conferences/2013-tfp/proceedings/tfp2013_submission_22.pdf)). The result is the hardware version of [[Monomorphization]] plus [[Closure Conversion and Defunctionalization|defunctionalization by specialization]]: every call site gets its own concrete component.

**Why recursion is the limit.** The paper notes that the unconstrained rewrite system can fail to terminate on recursive functions, so the compiler caps how many times some rules fire (an inlining rule fires once per caller-callee pair; others have user-set limits). The tutorial is blunter: "the Clash compiler handles recursive function definitions poorly." In practice Clash code uses `Vec` and its higher-order combinators (`map`, `foldr`, `zipWith`, `iterate`), whose lengths are type-level naturals, so the unrolled structure has a size known at compile time ([Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html)). Recursion over *time* is fine, through `register` and `mealy`; recursion over *data at run time* is not.

### Bluespec: Guarded Atomic Rules

*Bluespec describes hardware as a set of rules, each a guard plus a set of state updates that happen atomically. The compiler, not the designer, builds the scheduler that decides which rules fire together in each cycle, while keeping the illusion that rules run one at a time.*

In Hoe and Arvind's formulation each operation is "specified as a predicate and a set of simultaneous state-element updates", and "the legal behaviors of the system constitute some sequential interleaving of the operations". Synthesis fires several applicable rules in one cycle when they are pairwise conflict-free, so the combined effect matches some sequential order ([TCAD 2004](https://www.cs.ox.ac.uk/people/bernard.sufrin/personal/HANDEL/Operation-centric_hardware_description_and_synthesis.pdf)). A sketch of Euclid's GCD in Bluespec SystemVerilog:

```bsv
module mkGCD (GCD_ifc);
  Reg#(UInt#(32)) x <- mkReg(0);
  Reg#(UInt#(32)) y <- mkReg(0);

  rule swap (x > y && y != 0);       // guard
    x <= y; y <= x;                  // both writes happen together
  endrule

  rule subtract (x <= y && y != 0);
    y <= y - x;
  endrule

  method Action start(UInt#(32) a, UInt#(32) b) if (y == 0);
    x <= a; y <= b;
  endmethod

  method UInt#(32) result() if (y == 0);
    return x;
  endmethod
endmodule
```

The guards of `swap` and `subtract` are mutually exclusive, so at most one fires per cycle; methods carry guards too, so a caller cannot call `start` while a computation is running. The compiler generates the enable logic and muxes. `bsc` "emits standard Verilog", ships the Bluesim simulator, and accepts two interchangeable syntaxes, BSV and Bluespec Haskell ("Bluespec Classic") ([bsc README](https://raw.githubusercontent.com/B-Lang-org/bsc/main/README.md)). The Haskell lineage shows at elaboration time: modules are parameterized and built by functional code, much as in Chisel, while the rule semantics governs run time.

**Kôika** keeps the rules but changes how concurrency is decided. The commercial compiler "relies on a static analysis to do ORAAT-preserving concurrent scheduling" (ORAAT: one rule at a time); Kôika's semantics "uses dynamic analysis to avoid concurrency anomalies", gives the designer direct control of per-cycle scheduling, and comes with a Coq-verified compiler to circuits. A 4-stage RISC-V core took the same cycle counts as the BSV version, with critical path and area within about 15-18% ([PLDI 2020](https://people.csail.mit.edu/bthom/pldi20.pdf)). See [[Verified Compilers]] for the software analogue.

### Turning Recursion into a State Machine

*To compile general recursion into a finite circuit, apply the classic functional back-end pipeline: monomorphize, CPS-convert, defunctionalize the continuations into a data type, and push that data type onto an explicit stack held in RAM. What remains is one tail-recursive step function, which is a state machine.*

Zhai, Townsend, Lairmore, Kim and Edwards take Haskell through GHC and apply, in order: monomorphization; merging mutually recursive groups into one function using a sum type and an "apply" function "in the style of defunctionalization"; A-normal form for recursive calls; CPS and lambda lifting; defunctionalization of continuations into a data type `Cont`; and finally making the stack explicit so `call` and `ret` merge into one tail-recursive state machine ([Columbia TR CUCS-007-15, 2015](https://www.cs.columbia.edu/~sedwards/papers/zhai2015hardware-tr.pdf)). These are the passes in [[CPS and ANF]] and [[Closure Conversion and Defunctionalization]], used for a new target. Here is the idea on Fibonacci (written for this note, following the paper's steps):

```haskell
-- 1. Source: two recursive calls, needs a call stack
fib :: Int -> Int
fib n = if n < 2 then n else fib (n-1) + fib (n-2)

-- 2. After CPS + defunctionalization: continuations are data
data Cont = Done
          | K1 Int Cont   -- have n; waiting for fib (n-1)
          | K2 Int Cont   -- have a = fib (n-1); waiting for fib (n-2)

call :: Int -> Cont -> Int
call n k | n < 2     = ret k n
         | otherwise = call (n-1) (K1 n k)

ret :: Cont -> Int -> Int
ret Done     r = r
ret (K1 n k) a = call (n-2) (K2 a k)
ret (K2 a k) b = ret k (a + b)

-- 3. Explicit stack: one step per clock cycle
data Frame = F1 Int | F2 Int
data St    = Call Int [Frame] | Ret Int [Frame] | Halt Int

step :: St -> St
step (Call n s) | n < 2     = Ret n s
                | otherwise = Call (n-1) (F1 n : s)
step (Ret r [])            = Halt r
step (Ret a (F1 n : s))    = Call (n-2) (F2 a : s)
step (Ret b (F2 a : s))    = Ret (a + b) s
step h                     = h
```

`Cont` is a recursive type, so it is not representable, but its values are only ever used in stack order. Step 3 exploits that: the list of frames becomes a RAM plus a stack-pointer register, each frame is a fixed-width tagged word, and `step` is combinational logic between the state register and the RAM. In the paper's output, each `case` becomes a multiplexer, stream delays become registers, and "the stack is a RAM block that the synthesis tool infers". On a Stratix V FPGA the designs ran at 147 to 650 MHz, generally slower than C++ on a desktop CPU but faster than compiled Haskell; a Fib(30) circuit used "much less than 1%" of the FPGA, from a compiler the authors call non-optimizing (same source).

What this gives up: the stack has a fixed depth in hardware, so deep recursion overflows a RAM rather than growing a heap. The same trade appears in [[Tail Recursion Modulo Cons]] and in every system that compiles away a call stack.

### Dataflow Circuits from Functional Code

*A state machine runs one step at a time. Townsend, Kim and Edwards instead turn functional code into a network of small handshaking nodes connected by FIFOs, so independent work overlaps automatically and non-strict functions pipeline.*

Their intermediate language Floh, based on GHC Core, allows only tail recursion (general recursion is first converted with an explicit stack) and is translated into a dataflow network of primitive, fork, case, mux, merge and lock nodes joined by channels ([CC 2017](https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf)):

- **Algebraic data types:** a case node splits a tagged token into its fields and emits a choice token that steers the alternatives. Recursive types live in a heap as pointers; only writes create pointers, keeping the program deterministic.
- **Non-strictness buys parallelism:** functions are strict only in their first argument: "Our functions can begin execution immediately after their first argument arrives." On six benchmarks (Append, DFS, Filter, Map, MergeSort, TreeMap) this gave about 1.3× to 2× over strict versions.
- **Latency-insensitive:** valid/ready handshakes mean "arbitrary delays do not change circuit functionality", and a heuristic inserts buffers to break cycles and avoid deadlock, sometimes more than needed.

The 2019 project report adds an immutable "coat check" memory, where "Write ... behaves more like the C++ new operator", and names the unsolved part plainly: "Garbage collection remains the elephant in the room." Its largest example is K-means clustering, and the compiler was not released because it depends on GHC 7.6.3 ([FHW report](https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf)). Compare the Reduceron in [[Graph Reduction and Combinator Compilation]], which builds a graph-reduction processor rather than compiling each program into its own circuit.

### Geometry of Synthesis: Recursion Unfolded in Time

*Ghica's approach starts from semantics rather than from a compiler pipeline: each type becomes a circuit interface, each term a circuit, and the geometry of interaction says how to wire them. Affine typing keeps sharing physical, and recursion is unfolded in time with indexed memories instead of a global stack.*

The full treatment is in [[Geometry of Interaction and Token Machines#How It Works|Geometry of Interaction and Token Machines]]. The parts that matter for HLS ([POPL 2007](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/); [ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)):

- **Higher-order functions without closures.** A function-typed value is a set of ports, and passing a function means wiring its interface. The type system (Syntactic Control of Interference) restricts contraction, which is what decides whether a component may be shared.
- **Recursion without a stack.** Known-depth recursion is unfolded in space; run-time recursion is unfolded in time, with registers replaced by indexed memories and a counter selecting the active instance; "no global stack is used in the implementation", and the fixed-point operator takes an overflow handler.
- **Cost.** A Fibonacci example on an Altera Stratix III ran at about 137 MHz in about 2% of the device, and in wall-clock time was slower than a 2.4 GHz CPU; the authors called the results preliminary.

Compared with the Columbia pipeline, GoS distributes the stack across the components that need it rather than keeping one stack RAM, and gets compositionality from the semantics rather than from rewriting.

### Intermediate Languages: Calyx, CIRCT and Timeline Types

*Modern HLS front ends rarely emit Verilog directly. They lower to an IL that separates structure from control, and the main design question is whether timing is fixed at compile time (static) or negotiated by handshakes (dynamic).*

- **Calyx** pairs "a hardware-like structural language with a software-like control flow representation with loops and conditionals", compiled to FSMs. A systolic-array generator on Calyx averaged 4.6× faster and 1.1× larger than equivalent HLS designs ([arXiv 2102.09713](https://arxiv.org/abs/2102.09713)). Its follow-up, Piezo, adds static (fixed-latency) constructs that *refine* dynamic ones, because "Static control is efficient but brittle; dynamic control incurs hardware costs to support compositional reasoning"; the 2023 preprint reported a 2.5× geomean speedup from schedule compaction on Polybench kernels ([arXiv 2312.16300](https://arxiv.org/html/2312.16300v1)), and the published version (PACMPL OOPSLA 2024) reports 0.82× the cycles and 0.52× the LUTs of Calyx on 19 Polybench kernels ([paper](https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf)).
- **Dynamatic** is the dynamic end: C/C++ to circuits whose components "exchange data as soon as all conditions for execution are satisfied", now on MLIR as Dynamatic 2.0 ([Dynamatic](https://dynamatic.epfl.ch/)). This is the C-world cousin of the Columbia dataflow circuits; its components, buffer placement, load-store queues and speculation are in [[Dynamically Scheduled HLS and Elastic Circuits]].
- **CIRCT** hosts both styles: a dynamically scheduled flow through the Handshake dialect and a statically scheduled one through Calyx, driven by `hlstool`, with the warning that the flows "should not be considered production-ready" ([CIRCT HLS](https://circt.llvm.org/docs/HLS/)). Chisel's FIRRTL also lowers here ([[MLIR]]).
- **Filament** moves the static/dynamic question into types: timeline types "describe the intervals of clock-cycle time when a given signal is available", so the checker can verify that modules compose and are correctly pipelined ([PLDI 2023](https://arxiv.org/abs/2304.10646)). It is to pipelines what [[Typestate and Session Types]] are to protocols.
- **XLS** (Google) is a C-to-RTL-style flow with a functional front end: DSLX "mimics Rust" but is "an immutable expression-language dataflow DSL", has counted `for` loops that the compiler unrolls when building a pipeline, parametric functions evaluated at compile time, and procs communicating over channels for state across time. It aims for a "fully analyzeable call graph" and is labelled "experimental" ([XLS](https://google.github.io/xls/); [DSLX reference](https://google.github.io/xls/dslx_reference)).

### Side by Side

| System | Input | What happens to higher-order functions | What happens to recursion | Who schedules | Source |
|---|---|---|---|---|---|
| Vitis HLS | C/C++ + pragmas | Function pointers and virtual calls restricted | Not synthesizable; templates can encode bounded tail recursion | Tool | [UG1399](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Recursive-Functions) |
| Chisel, Lava | Scala, Haskell (generator) | Run at elaboration, gone | Builds fixed structures only | Designer | [Chisel](https://raw.githubusercontent.com/chipsalliance/chisel/main/README.md) |
| Clash | Haskell subset | Specialized and inlined away | Over time via registers; over data handled poorly | Designer (cycle-accurate) | [Clash tutorial](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html) |
| Bluespec, Kôika | BSV / BH rules | Elaboration-time only | Elaboration-time only | Compiler builds rule scheduler | [TCAD 2004](https://www.cs.ox.ac.uk/people/bernard.sufrin/personal/HANDEL/Operation-centric_hardware_description_and_synthesis.pdf) |
| SAFL | First-order functional | Not in the language | Tail calls only | Compiler, static allocation | [HICSS 2003](https://www.cl.cam.ac.uk/~am21/papers/hicss_2003.pdf) |
| Columbia FHW | Haskell via GHC Core | Monomorphized, defunctionalized | CPS + explicit stack RAM, or dataflow with heap | Dynamic (handshakes) | [CC 2017](https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf) |
| Geometry of Synthesis | Affine higher-order language | Wired as interfaces | Unfolded in time, indexed memories | Fixed by semantics | [ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf) |
| XLS | DSLX | Parametric, resolved at compile time | Not supported in the reference; counted loops unrolled | Tool | [DSLX](https://google.github.io/xls/dslx_reference) |

```mermaid
quadrantChart
    title Who decides the hardware, and how much the language allows
    x-axis Designer controls cycles --> Compiler controls cycles
    y-axis First-order only --> Full higher-order and recursion
    quadrant-1 Compiled functional
    quadrant-2 Staged generators
    quadrant-3 Classic RTL
    quadrant-4 C-to-RTL HLS
    Verilog: [0.08, 0.08]
    Chisel: [0.2, 0.62]
    Clash: [0.28, 0.5]
    Bluespec: [0.55, 0.42]
    Vitis HLS: [0.85, 0.2]
    XLS: [0.75, 0.3]
    Columbia FHW: [0.82, 0.85]
    Geometry of Synthesis: [0.7, 0.78]
```

The placements are this note's judgement from the sources above, not measurements. Generators score high on the vertical axis only because their higher-order code runs before the hardware exists.

---

## ***Where It Is Now***

---

*As of December 2026, functional hardware design is a healthy niche built on Chisel, Clash and Bluespec, while C++ HLS dominates FPGA accelerator work and is becoming the target of choice for LLM agents. Compiling run-time recursion into circuits remains research.*

- **Clash 1.10 (April 2026) and 1.10.1 (August 31, 2026).** 1.10 adds GHC 9.12 support, drops GHC 9.4 and older, adds a `NumConvert` API for safe numeric conversion (because `fromIntegral` goes through 64-bit `Integer`/`Natural` in generated HDL), and removes `Clash.Prelude.DataFlow` in favour of `clash-protocols` ([Clash 1.10](https://clash-lang.org/blog/2026-04-28-clash110/)). 1.10.1 brings "significant performance improvements" to the compiler and support for the `checked-literals` plugin, which rejects literals that do not fit their type at compile time ([Clash 1.10.1](https://clash-lang.org/blog/2026-08-31-clash-v1.10.1/)). Neither release changes the recursion story.
- **Clash meets CIRCT (LATTE '26, March 2026).** Dobis, Huang and Milano build a CIRCT-based Clash compiler and propose an `lc` (lambda calculus) dialect that keeps algebraic data types, pattern matching and higher-order functions, lowering Clash's recursive value bindings (its FSMs) to CIRCT's `fsm.machine`. They argue CIRCT "has specialized itself in HLS and RTL-like paradigms" and that Clash's normalization "flattens the design", which blocks optimizations such as function sharing and hierarchical retiming ([LATTE '26](https://www.cs.princeton.edu/~ad4048/pdfs/latte-2026-submission-14.pdf)).
- **Chisel 7.** Releases continue monthly; v7.16.0 (dated October 1 on the releases page, year not shown, read in October 2026) followed v7.14.0, which deprecated implicit truncation so that `firtool` now warns about it, and v7.15.0 moved to `firtool-1.158.0` ([Chisel releases](https://github.com/freechipsproject/chisel3/releases)).
- **Vitis HLS 2026.2 (November 11, 2026)** still rejects recursion outright and also "does not support tail recursion"; the documented workaround is C++ templates, which unroll a bounded recursion at compile time, the C++ version of Clash's type-level `Vec` lengths ([UG1399](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Recursive-Functions)).
- **Agentic HLS.** Zhang, Kim, Zhang and Srinath's position paper argues HLS, not direct RTL, is the right layer for AI agents and places current systems at levels L1-L2 of a six-level autonomy scale ([arXiv 2602.01401, Feb 2026](https://www.arxiv.org/pdf/2602.01401)). Bench4HLS measures LLMs writing Vitis HLS code: GPT-5 at Pass@10 compiles 97.65% of 170 tasks but only 71.76% synthesize, and hand-written references still beat it on power, performance and area ([arXiv 2601.19941](https://arxiv.org/pdf/2601.19941)). This run found no comparable benchmark for LLMs writing Clash or Bluespec. The LLM side is covered in [[LLM-Driven High-Level Synthesis]].
- **Open infrastructure.** Dynamatic 2.0 is open source on MLIR ([Dynamatic](https://dynamatic.epfl.ch/)); CIRCT's HLS flows remain explicitly not production-ready ([CIRCT HLS](https://circt.llvm.org/docs/HLS/)); XLS remains "experimental, undergoing rapid development" ([XLS](https://google.github.io/xls/)).
- **Recursion in hardware.** This run found no 2025-2026 successor to the Columbia FHW compiler or to Geometry of Synthesis, and no production tool that compiles unbounded run-time recursion. Treat that as "not found", not "does not exist".

---

## ***Trade-offs & Open Problems***

---

*Every route trades among three things: how much of the language survives, how much the designer controls, and how good the hardware is. No system has all three.*

| Trade-off | One side | Other side |
|---|---|---|
| **Inference vs control** | C-to-RTL HLS invents the datapath and pipeline; quick exploration, but results hinge on pragmas and tool heuristics | Generators and Clash produce exactly what you wrote; no surprises, but you design every register |
| **Static vs dynamic scheduling** | Static schedules are small and fast but "brittle" | Handshakes compose and tolerate variable latency but cost area ([Piezo](https://arxiv.org/html/2312.16300v1)) |
| **Recursion** | Forbid it (Vitis HLS, SAFL, XLS) or allow it only at elaboration (Chisel, Bluespec) | Compile it to a stack RAM (FHW) or unfold it in time (GoS): general but bounded and slower |
| **Higher-order functions** | Specialize every use (Clash, FHW): no run-time cost, but code size grows like [[Monomorphization]] | Keep them as interfaces (GoS) or shared components (the LATTE `lc` proposal): smaller, but needs arbitration |
| **Sharing** | Inlining copies hardware; one component per call site | Sharing a component needs muxes and arbiters, and can deadlock under non-strict calls ([FHW](https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf)) |

Open problems named by the sources:

- **Garbage collection in hardware.** FHW's heap of immutable objects has no collector: "the elephant in the room" ([FHW 2019](https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf)).
- **Keeping structure through the pipeline.** Normalization flattens Clash designs before any hardware-aware optimization can see function boundaries ([LATTE '26](https://www.cs.princeton.edu/~ad4048/pdfs/latte-2026-submission-14.pdf)); MLIR's dialect approach is the proposed fix.
- **Termination of specialization.** Clash's rewrite system needs fuel limits because specialization on recursive functions may not terminate ([TFP 2013](https://jeapostrophe.github.io/conferences/2013-tfp/proceedings/tfp2013_submission_22.pdf)), the same problem as in [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]] and [[Function Specialization]].
- **Buffer sizing for dataflow.** Latency-insensitive circuits need buffers to avoid deadlock and balance paths, and the FHW heuristic over-inserts them ([CC 2017](https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf)).
- **Performance feedback.** Current HLS tools give weak feedback that is hard to tie back to source, rigid interfaces and limited end-to-end verification ([Zhang et al. 2026](https://www.arxiv.org/pdf/2602.01401)).
- **Verified hardware compilation.** Kôika shows a verified compiler for a rule language; nothing comparable exists yet for a scheduling HLS tool or for Clash ([PLDI 2020](https://people.csail.mit.edu/bthom/pldi20.pdf)).

---

## ***Resources***

---

*Primary papers and docs first, then the tools' own documentation.*

**Scheduling and C-to-RTL HLS**
- [Cong and Zhang, "An Efficient and Versatile Scheduling Algorithm Based On SDC Formulation" (DAC 2006)](https://www.csl.cornell.edu/%7Ezhiruz/pdfs/sdc-dac2006.pdf).
- [Cong, Liu, Neuendorffer, Noguera, Vissers and Zhang, "High-Level Synthesis for FPGAs: From Prototyping to Deployment" (IEEE TCAD 30(4), 2011)](https://cgi.cse.unsw.edu.au/~cs4601/refs/papers/tcad-hls.pdf).
- [Cornell ECE 6775 (Fall 2025), lecture on pipelining: II, ResMII, RecMII](https://web.csl.cornell.edu/courses/ece6775/pdf/lecture13.pdf).
- [AMD Vitis HLS User Guide UG1399 (2026.2): Recursive Functions](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Recursive-Functions) and [Unsupported C/C++ Constructs](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs).
- [Dynamatic (EPFL)](https://dynamatic.epfl.ch/); [CIRCT HLS docs](https://circt.llvm.org/docs/HLS/).
- [Nigam, Thomas, Li and Sampson, Calyx (ASPLOS 2021; arXiv 2102.09713)](https://arxiv.org/abs/2102.09713); [Kim et al., Piezo (PACMPL OOPSLA 2024; arXiv 2312.16300)](https://people.csail.mit.edu/rachit/files/pubs/piezo.pdf); [Nigam et al., Filament: Modular Hardware Design with Timeline Types (PLDI 2023)](https://arxiv.org/abs/2304.10646); [Chen et al., Allo (PLDI 2024)](https://www.arxiv.org/abs/2404.04815).
- [Google XLS](https://google.github.io/xls/) and the [DSLX reference](https://google.github.io/xls/dslx_reference).

**Functional hardware languages**
- [Bjesse, Claessen, Sheeran and Singh, "Lava: Hardware Design in Haskell" (ICFP 1998)](https://www.cse.chalmers.se/edu/year/2012/course/TDA956/Papers/Lava98.pdf).
- [Mycroft, Statically Allocated Systems (SAFL papers)](https://www.cl.cam.ac.uk/~am21/research/sa); [Frankau and Mycroft, "Stream Processing Hardware from Functional Language Specifications" (HICSS 2003)](https://www.cl.cam.ac.uk/~am21/papers/hicss_2003.pdf).
- [Hoe and Arvind, "Operation-Centric Hardware Description and Synthesis" (IEEE TCAD 23(9), 2004)](https://www.cs.ox.ac.uk/people/bernard.sufrin/personal/HANDEL/Operation-centric_hardware_description_and_synthesis.pdf); [bsc on GitHub](https://raw.githubusercontent.com/B-Lang-org/bsc/main/README.md).
- [Bourgeat, Pit-Claudel, Chlipala and Arvind, "The Essence of Bluespec" (PLDI 2020)](https://people.csail.mit.edu/bthom/pldi20.pdf).
- [Bachrach et al., "Chisel: Constructing Hardware in a Scala Embedded Language" (DAC 2012)](https://bibtex.github.io/DAC-2012-BachrachVRLWAWA.html); [Chisel README](https://raw.githubusercontent.com/chipsalliance/chisel/main/README.md); [Chisel releases](https://github.com/freechipsproject/chisel3/releases).
- [Clash tutorial (clash-prelude 1.8.1)](https://hackage-content-origin.haskell.org/package/clash-prelude-1.8.1/docs/Clash-Tutorial.html); [Baaij and Kuper, "Using Rewriting to Synthesize Functional Languages to Digital Circuits" (TFP 2013)](https://jeapostrophe.github.io/conferences/2013-tfp/proceedings/tfp2013_submission_22.pdf); [Clash 1.10](https://clash-lang.org/blog/2026-04-28-clash110/) and [1.10.1](https://clash-lang.org/blog/2026-08-31-clash-v1.10.1/) release posts.
- [Dobis, Huang and Milano, "Encoding Purely Functional Languages in an RTL-based Compiler" (LATTE '26)](https://www.cs.princeton.edu/~ad4048/pdfs/latte-2026-submission-14.pdf).

**Compiling recursion and higher-order code to hardware**
- [Zhai, Townsend, Lairmore, Kim and Edwards, "Hardware Synthesis from a Recursive Functional Language" (Columbia TR CUCS-007-15, 2015)](https://www.cs.columbia.edu/~sedwards/papers/zhai2015hardware-tr.pdf).
- [Townsend, Kim and Edwards, "From Functional Programs to Pipelined Dataflow Circuits" (CC 2017)](https://www.cs.columbia.edu/~sedwards/papers/townsend2017functional.pdf).
- [Edwards et al., "FHW Project: High-Level Hardware Synthesis from Haskell Programs" (CUCS-003-19, 2019)](https://www.cs.columbia.edu/~sedwards/papers/edwards2019fhw.pdf).
- [Ghica, "Geometry of Synthesis" (POPL 2007)](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/) and [Ghica, Smith and Singh, "Geometry of Synthesis IV: Compiling Affine Recursion into Static Hardware" (ICFP 2011)](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf).

**LLMs and HLS (2026)**
- [Zhang, Kim, Zhang and Srinath, "From Pragmas to Partners: A Symbiotic Evolution of Agentic High-Level Synthesis" (arXiv 2602.01401)](https://www.arxiv.org/pdf/2602.01401).
- [Khan, Azar and Kamali, "Bench4HLS" (arXiv 2601.19941)](https://arxiv.org/pdf/2601.19941).

---

## ***Related Notes***

---

*The software compilation passes that hardware synthesis reuses, the semantics behind Geometry of Synthesis, and the infrastructure HLS tools now share.*

- [[Geometry of Interaction and Token Machines]] — The semantics behind Geometry of Synthesis, with its FPGA results.
- [[Closure Conversion and Defunctionalization]] — How continuations and function values become data, the key step before a stack RAM.
- [[CPS and ANF]] — The CPS and A-normal-form passes in the recursion-removal pipeline.
- [[Monomorphization]] — Clash and FHW specialize every polymorphic and higher-order use, at the same code-size cost.
- [[Multi-Stage Programming]] — Chisel and Lava as staged programs whose second stage is hardware.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Elaboration as partial evaluation; fuel limits on specialization.
- [[Instruction Scheduling]] — List and modulo scheduling, the software side of HLS scheduling and II.
- [[Loop Optimizations]] — Unrolling, reassociation and the loop restructuring HLS pragmas ask for.
- [[Graph Reduction and Combinator Compilation]] — The Reduceron, a graph-reduction processor on an FPGA.
- [[MLIR]] — The home of CIRCT, Calyx, Handshake and FIRRTL lowering.
- [[Dynamically Scheduled HLS and Elastic Circuits]] — Dynamatic's handshake circuits, buffer placement, load-store queues and static/dynamic hybrids.
- [[Typestate and Session Types]] — Protocol typing, the cousin of Filament's timeline types.
- [[Verified Compilers]] — Kôika's Coq-verified rule compiler in context.
- [[Linear and Uniqueness Types]] — Affine typing, which Geometry of Synthesis uses to make sharing physical.
- [[Tail Recursion Modulo Cons]] — Another way of turning recursion into loops with bounded state.
- [[LLM-Driven High-Level Synthesis]] — LLMs and agents writing, converting and tuning C++ HLS code, and how their results are checked.
- [[LLM-Generated RTL]] — LLMs skipping HLS and writing Verilog directly, and how that output is checked.
- [[Logic Equivalence Checking]] — Proving generated or synthesized hardware equal to a reference design.
- [[Logic Synthesis with And-Inverter Graphs]] — The gate-level optimization and LUT or cell mapping that runs after RTL generation.
