---
tags:
  - compilers
  - frontier
  - hardware
  - verilog
  - rtl
  - llm
  - agents
  - benchmarks
  - hardware-verification
  - formal-verification
status: complete
sources:
  - https://arxiv.org/pdf/2212.11140
  - https://arxiv.org/abs/2305.13243v2
  - https://engineering.nyu.edu/news/chatgpt-designed-processor-and-it-has-been-successfully-fabricated-demo-video-shows-it
  - https://arxiv.org/pdf/2309.07544
  - https://arxiv.org/html/2408.11053v2
  - https://arxiv.org/pdf/2308.05345
  - https://arxiv.org/html/2311.04887v2
  - https://arxiv.org/pdf/2506.14074
  - https://arxiv.org/html/2603.19347v3
  - https://arxiv.org/pdf/2606.08976
  - https://arxiv.org/html/2512.20823v1
  - https://arxiv.org/html/2505.20302v3
  - https://arxiv.org/html/2505.24183v5
  - https://neurips.cc/virtual/2026/161616
  - https://arxiv.org/html/2611.25339
  - https://arxiv.org/html/2408.10428v1
  - https://arxiv.org/html/2504.10369v2
  - https://arxiv.org/pdf/2409.11414
  - https://arxiv.org/html/2602.01401
  - https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers
created: 2026-12-18
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What RTL Is and Why It Is Not Software|What RTL Is and Why It Is Not Software]]
    - [[#The Checking Ladder for RTL|The Checking Ladder for RTL]]
    - [[#Equivalence as a Miter|Equivalence as a Miter]]
    - [[#pass@k|pass@k]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Task Shapes|The Task Shapes]]
    - [[#The Benchmarks|The Benchmarks]]
    - [[#Feedback Loops and Agents|Feedback Loops and Agents]]
    - [[#Training Verilog Models|Training Verilog Models]]
    - [[#Worked Example: The Bug a Short Testbench Misses|Worked Example: The Bug a Short Testbench Misses]]
    - [[#Why Testbenches Are Not Enough|Why Testbenches Are Not Enough]]
    - [[#Optimizing PPA with LLMs|Optimizing PPA with LLMs]]
    - [[#Direct RTL Versus Going Through HLS|Direct RTL Versus Going Through HLS]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Large language models can now write small Verilog modules from a written spec most of the time, but they fail far more often on realistic modules and whole projects, and much of the progress reported on easy benchmarks shrinks once outputs are checked formally instead of by a short testbench.*

- **The idea.** Skip the C++ and the [[LLM-Driven High-Level Synthesis|HLS tool]]: ask the model for register-transfer-level (RTL) code in Verilog or SystemVerilog directly, check it with a simulator, a linter and a synthesis tool, and feed errors back.
- **Easy benchmarks are close to saturated.** GPT-4 passed 43.5% of VerilogEval's human-described problems in 2023; GPT-4o reached about 63% on the revised spec-to-RTL version in 2024 ([Pinckney et al.](https://arxiv.org/html/2408.11053v2)), and a 7B open model trained with reinforcement learning reaches 68.6% ([CodeV-R1](https://arxiv.org/html/2505.24183v5)).
- **Hard benchmarks are not.** On NVIDIA's CVDP, frontier models in early 2026 pass 47% to 59% of non-agentic tasks ([Yubeaton et al.](https://arxiv.org/html/2603.19347v3)). On project-level tasks in RTL-BenchLS the best testpoint pass rate is 20.8% ([Wang et al.](https://arxiv.org/pdf/2606.08976)).
- **The checker matters as much as the model.** Of 93 RTLLM samples that passed their testbench, 35 failed logical equivalence checking ([Homs et al., NeurIPS 2026](https://neurips.cc/virtual/2026/161616)). Formal equivalence, assertion checking and mutation testing are replacing short testbenches as the bar.
- **Late 2026.** Cadence, Synopsys and Siemens all ship or preview spec-to-RTL agents, with vendor-reported speed-ups and no independent evaluation yet ([Tom's Hardware, Sep 30 2026](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers)).

---

## ***The Problem***

---

*Hardware engineers spend most of their time writing and verifying RTL, and a bug that reaches silicon can cost a respin. Automating RTL writing is attractive, but RTL is a description of concurrent circuits, its correctness is judged cycle by cycle, and checking it is already the most expensive part of chip design.*

Writing RTL by hand is slow for reasons that also make it hard for a model:

| Difficulty | What it means | Why it hurts generation |
|---|---|---|
| **Concurrency** | Every `always` block and `assign` runs in parallel each clock cycle. | Models trained mostly on sequential software tend to write code that reads like a program, not a circuit. |
| **A synthesizable subset** | Delays, `initial` blocks, unbounded loops and many system tasks simulate but do not become hardware. | Code can pass simulation and still be rejected or mis-synthesized. |
| **Timing is part of the spec** | Whether an output appears this cycle or next is a correctness question, not a performance one. | A one-cycle slip is a functional bug, and natural-language specs are often vague about it. |
| **Quality is physical** | Power, performance and area (PPA) come out of synthesis and place-and-route, not out of the source. | A correct design can be far too big or too slow, and the model sees PPA only through slow tools. |
| **Verification is the bottleneck** | RTL validation loops run for weeks; the 2026 vendor agents advertise their gains on those loops ([Tom's Hardware](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers)). | Fast generation does not help much if every generated line still needs the same checking. |

There is also little training data. Public Verilog is a tiny fraction of public software code, much of it is student or hobby work, and it rarely comes with a spec or a testbench ([Thakur et al.](https://arxiv.org/pdf/2212.11140); [Pinckney et al.](https://arxiv.org/html/2408.11053v2)).

---

## ***Foundations***

---

*Three ideas carry the rest of the note: what RTL describes, the ladder of checks a generated module can pass, and the miter construction that turns "are these two circuits the same?" into a satisfiability question.*

### What RTL Is and Why It Is Not Software

RTL describes a circuit as **registers** (flip-flops that update on a clock edge) and the **combinational logic** between them. A synthesis tool such as Yosys or Synopsys Design Compiler maps that description onto gates or FPGA lookup tables (see [[Logic Synthesis with And-Inverter Graphs]] for how the open-source path does it). Several Verilog rules trip up both beginners and models:

- **Blocking vs non-blocking assignment.** `=` inside a clocked block updates immediately; `<=` updates at the end of the time step. Using `=` for registers can make simulation and synthesized hardware disagree.
- **Inferred latches.** A combinational `always @*` block that does not assign an output on every path makes the tool infer a latch, which is almost always a bug.
- **`reg` vs `wire`.** Driving a `wire` from a procedural block is an error. VerilogEval v2's automatic failure classifier has a category for exactly this, "Reg Declared as Wire", next to "Timeout" and "Reset Issue" ([Pinckney et al.](https://arxiv.org/html/2408.11053v2)).
- **Reset behavior.** Synchronous vs asynchronous reset, active-high vs active-low, and what value each register takes after reset are frequent sources of mismatch with the reference.

### The Checking Ladder for RTL

Each rung catches more, and each costs more.

| Rung | Tool examples | What passing means | What it misses |
|---|---|---|---|
| **Parse / lint** | Icarus Verilog, Verilator lint | The code is legal Verilog | Everything about behavior |
| **Synthesize** | Yosys, Design Compiler, Vivado | The code maps to gates; PPA can be measured | Behavior |
| **Simulate against a testbench** | Icarus `vvp`, Verilator, cocotb | Outputs match the reference on the test inputs | Inputs and cycle depths the testbench never reaches |
| **[[Logic Equivalence Checking\|Logical equivalence (LEC)]]** | Yosys `equiv_*` and `sat`, Cadence Conformal, Synopsys Formality | The design matches a reference for all inputs (bounded or unbounded in time) | Correct designs that differ from the reference in timing or structure |
| **Formal property verification (FPV)** | SystemVerilog Assertions with JasperGold or SymbiYosys | Stated properties hold for all inputs | Properties nobody wrote |
| **Mutation testing of the checks** | Tool-injected netlist mutants | The test gate itself detects bugs | Bug kinds the mutation operators do not produce |

The rungs mirror software practice: tests, then [[Translation Validation|translation validation]] against a reference, then specifications. The mutation rung is the one from [[Compiler Testing and Fuzzing]].

### Equivalence as a Miter

To check whether a generated circuit $G$ matches a reference $R$, build a **miter**: feed the same inputs $x$ to both and XOR their outputs.

$$
\text{miter}(x) = \bigvee_i \big(R_i(x) \oplus G_i(x)\big)
$$

*In plain English: the miter output is 1 exactly when some output bit differs.* The circuits are combinationally equivalent if a SAT solver proves the miter can never be 1.

For sequential circuits, outputs depend on the history of inputs. Unrolling the miter for $k$ clock cycles from reset and asking the solver for a difference gives **bounded** equivalence: no difference within $k$ cycles. Proving it for every $k$ needs induction or a fixpoint. The benchmarks below use both: VeriThoughts runs Yosys `miter -equiv` then `sat -seq 50`, a 50-cycle bounded check ([Yubeaton et al., VeriThoughts](https://arxiv.org/html/2505.20302v3)); NotSoTiny uses Yosys `equiv_simple` for combinational logic and `equiv_induct` with depth 30 for sequential logic ([Ghorab et al.](https://arxiv.org/html/2512.20823v1)).

### pass@k

Most papers report pass@k: generate $n \ge k$ samples per problem, count the $c$ that pass, and estimate the chance that at least one of $k$ random samples passes.

$$
\text{pass@}k = \mathbb{E}_{\text{problems}}\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right]
$$

*In plain English: pass@1 is the chance a single try is right; pass@10 is the chance that one of ten tries is right, which assumes something can tell you which one.* For RTL that "something" is the checker, so pass@k is only as meaningful as the check that defines "passes". [[LLM Evaluation and Benchmarks]] covers pass@k in general.

---

## ***How We Got Here***

---

*The field went from a fine-tuned GPT-2 writing snippets in 2020 to taped-out chat-designed silicon in 2023, then to a benchmark race that saturated its first benchmarks within two years and moved on to formal checking and agent harnesses.*

```mermaid
timeline
    title LLM-generated RTL
    2020 : DAVE fine-tunes GPT-2 on template specs
    2022 : Thakur et al. fine-tune CodeGen on GitHub and textbook Verilog
    2023 : Chip-Chat tapes out a chat-designed 8-bit processor
         : RTLLM (30 designs) and VerilogEval (156 HDLBits problems)
         : AutoChip feeds compiler and simulator errors back
    2024 : VerilogEval v2 spec-to-RTL, GPT-4o about 63%
         : RTLRewriter turns LLMs to PPA optimization
    2025 : CVDP (783 problems, agentic tasks)
         : VeriThoughts and CodeV-R1 use equivalence-checked data and RL
         : NotSoTiny scores by formal equivalence
    2026 : Vendor spec-to-RTL agents (ChipStack, AgentEngineer, Questa One)
         : RTL-BenchLS project-level tasks
         : LEC plus assertions, mutation testing of agent-written RTL
```

- **2020, DAVE.** Pearce, Tan and Karri fine-tuned GPT-2 to produce Verilog snippets from template-generated descriptions of a limited set of functions; Thakur et al. later note it did not generalize to unseen problems ([Thakur et al.](https://arxiv.org/pdf/2212.11140)).
- **Dec 2022, "Benchmarking LLMs for Automated Verilog RTL Code Generation".** Thakur et al. built a 400 MB corpus from about 50K GitHub files and 70 textbooks, fine-tuned models from 355M to 16B parameters, and tested them on 17 problems. Fine-tuned CodeGen-16B was functionally correct about 41.9% of the time, against 35.4% for OpenAI's code-davinci-002 ([arXiv 2212.11140](https://arxiv.org/pdf/2212.11140)).
- **May 2023, Chip-Chat.** Blocklove, Garg, Karri and Pearce had a hardware engineer co-architect an 8-bit accumulator-based microprocessor with a chat model and sent it to a Skywater 130 nm shuttle, claiming "the world's first wholly-AI-written HDL for tapeout" ([arXiv 2305.13243](https://arxiv.org/abs/2305.13243v2)). The fabricated chip (QTCore-C1) was shown working in December 2023 ([NYU Tandon](https://engineering.nyu.edu/news/chatgpt-designed-processor-and-it-has-been-successfully-fabricated-demo-video-shows-it)). A human chose the architecture and guided every step, so this showed conversational design, not autonomous design.
- **2023, the first benchmarks.** RTLLM (HKUST) offered 30 designs, each with a description, a testbench and a human reference for PPA comparison ([arXiv 2308.05345](https://arxiv.org/pdf/2308.05345)). VerilogEval (NVIDIA) adapted 156 problems from the HDLBits teaching site, with machine-written and human-written descriptions ([arXiv 2309.07544](https://arxiv.org/pdf/2309.07544)).
- **2023 to 2024, feedback loops.** AutoChip fed Icarus Verilog compile errors and testbench mismatches back to the model, raising GPT-4's pass@1 on 120 HDLBits problems from 60.83% to 81.16% ([arXiv 2311.04887](https://arxiv.org/html/2311.04887v2)).
- **2024, VerilogEval v2.** A spec-to-RTL format and failure classification; GPT-4o about 63%, Llama 3.1 405B about 58% ([arXiv 2408.11053](https://arxiv.org/html/2408.11053v2)).
- **2025, harder benchmarks and formal checking.** CVDP from NVIDIA added realistic, engineer-written problems and agentic tasks ([arXiv 2506.14074](https://arxiv.org/pdf/2506.14074)). VeriThoughts and CodeV-R1 built training sets whose labels come from equivalence checks rather than human review ([VeriThoughts](https://arxiv.org/html/2505.20302v3); [CodeV-R1](https://arxiv.org/html/2505.24183v5)). NotSoTiny scored by formal equivalence on Tiny Tapeout designs ([arXiv 2512.20823](https://arxiv.org/html/2512.20823v1)).
- **2026, agents and audits.** EDA vendors launched spec-to-RTL agents; RTL-BenchLS moved to project-level tasks; studies measured how much of the "passing" output is actually wrong.

---

## ***How It Works***

---

*A modern system is a model, a harness that runs open-source or commercial EDA tools, and a checker that decides what counts as correct. The model gets better through training on verified data; the harness gets better through structure; and the checker sets the ceiling on what any reported number means.*

### The Task Shapes

| Task | Input | Output | Where it appears |
|---|---|---|---|
| **Code completion** | Module header and comment | Module body | VerilogEval v1 |
| **Spec to RTL** | Natural-language spec with port names | Full module | VerilogEval v2, RTLLM, CVDP |
| **Module in context** | A project with one module masked out | That module | NotSoTiny, RTL-BenchLS |
| **Modify / debug** | Working or buggy RTL plus a change request | New RTL | CVDP, RTL-BenchLS |
| **Testbench and assertion generation** | RTL or spec | Testbench or SVA | CVDP |
| **PPA optimization** | Correct RTL | Smaller or faster equivalent RTL | RTLRewriter, SymRTLO |
| **Port / re-target** | An existing design and a new platform | Working design on the new platform | FIPS-to-FPGA |

### The Benchmarks

| Benchmark | Size | Source of problems | Checker | Best reported (as read) |
|---|---|---|---|---|
| **RTLLM** (2023) | 30 designs | Hand-written | Testbench; syntax; PPA vs reference | GPT-4 + self-planning: 19/30 functional ([arXiv 2308.05345](https://arxiv.org/pdf/2308.05345)) |
| **VerilogEval v2** (2024) | 156 problems | HDLBits | Testbench (Icarus) | GPT-4o about 63%; CodeV-R1-7B 68.6% ([v2](https://arxiv.org/html/2408.11053v2); [CodeV-R1](https://arxiv.org/html/2505.24183v5)) |
| **CVDP** (2025) | 783 problems, 13 categories, 166 agentic | Written by about 35 experienced engineers | cocotb tests; BLEU and LLM judge for comprehension | Claude 3.7 Sonnet about 34% at release ([arXiv 2506.14074](https://arxiv.org/pdf/2506.14074)); Gemini 3.1 Pro 58.61% non-agentic in 2026 ([arXiv 2603.19347](https://arxiv.org/html/2603.19347v3)) |
| **NotSoTiny** (Dec 2025) | 1,114 tasks | Tiny Tapeout projects, masked modules | Formal equivalence (Yosys, induction k=30) | Qwen3-Coder 480B 23.4% equivalent, 86.8% syntactically valid ([arXiv 2512.20823](https://arxiv.org/html/2512.20823v1)) |
| **RTL-BenchLS** (2026) | 17,000+ cases, 12 tasks | About 9,000 modules and 70 projects from GitHub and OpenCores | Formal equivalence (module level); upstream testbenches and submodule formal checks (project level) | 74.2% direct module generation; 20.8% project-level testpoints ([arXiv 2606.08976](https://arxiv.org/pdf/2606.08976)) |

Two design choices separate the newer benchmarks from the older ones:

- **Formal scoring instead of a testbench.** NotSoTiny and RTL-BenchLS ask whether the output is equivalent to the reference, not whether it survives a few hundred cycles of stimulus.
- **Contamination control.** HDLBits solutions and RTLLM are public, so models may have seen them. NotSoTiny is meant to be refreshed with each new Tiny Tapeout shuttle (two to five a year), and a Min-K membership test on 11 models showed stronger contamination signals for RTLLM than for NotSoTiny ([arXiv 2512.20823](https://arxiv.org/html/2512.20823v1)). RTL-BenchLS uses a **round-trip** protocol: one model writes a description of a design, and a second step must regenerate the RTL from that description alone, which removes the need for hand-written specs ([arXiv 2606.08976](https://arxiv.org/pdf/2606.08976)).

### Feedback Loops and Agents

```mermaid
flowchart LR
    S[Spec + port list] --> M[LLM writes RTL]
    M --> L{Lint / compile}
    L -- errors --> M
    L -- ok --> T{Simulate vs<br/>testbench}
    T -- mismatches --> M
    T -- pass --> E{Formal check<br/>LEC or SVA}
    E -- counterexample trace --> M
    E -- proved --> Y[Synthesize<br/>PPA report]
    Y -- too big / too slow --> M
    Y -- ok --> D[Accept]
```

AutoChip is the simplest form of this loop: compile, simulate, return the errors, stop after 10 rounds. Sending only the latest attempt and its errors ("succinct" mode) worked better than sending the whole history, and running GPT-3.5 first with one final GPT-4 attempt cut tokens by about 60% compared with GPT-4 throughout ([arXiv 2311.04887](https://arxiv.org/html/2311.04887v2)).

Wrapping a model in a full coding agent does not automatically help. Yubeaton, Garg and Hegde built an open, model-agnostic Verilog agent with file tools, Icarus Verilog, and optionally Verilator, Yosys and formal tools, and ran it on CVDP ([arXiv 2603.19347](https://arxiv.org/html/2603.19347v3)):

- Gemini 3.1 Pro scored 47.39% with no tools and 42.39% with the naive agent. A structured five-step prompt (discover, plan, apply, verify, complete) brought it back to 47.61%. Adding Verilator and Yosys gave 47.39%.
- Running the simulator was the strongest positive signal (+19.3 percentage points in correct runs); heavy use of `sed` and `find` correlated with failure.
- 50% to 96% of failures were runs that finished cleanly with wrong Verilog. The authors conclude "the bottleneck is model reasoning rather than tool availability."

This matches the software experience in [[Coding Agents]]: the harness helps most by making the model run the check, not by giving it more tools.

### Training Verilog Models

Because public Verilog rarely comes with specs or tests, the training recipes manufacture them and use equivalence as the label.

| Step | What is done | Example |
|---|---|---|
| **Collect** | Gather synthesizable modules from GitHub and existing datasets | VeriThoughts starts from about 25K MetRex designs ([arXiv 2505.20302](https://arxiv.org/html/2505.20302v3)) |
| **Describe** | A strong model writes a spec for each module, keeping port names exact | Gemini (VeriThoughts); DeepSeek-V3 (CodeV-R1) |
| **Regenerate** | A reasoning model writes RTL from the spec alone | DeepSeek-R1 in both |
| **Label by equivalence** | Keep the pair if the regenerated RTL matches the original | VeriThoughts: Yosys miter with a 50-cycle SAT check; CodeV-R1: random-stimulus testbench generated by rule from Yosys port extraction ([arXiv 2505.24183](https://arxiv.org/html/2505.24183v5)) |
| **Distill, then RL** | Supervised fine-tuning on reasoning traces, then RL with a pass/fail reward | CodeV-R1: about 87K SFT examples, about 3.1K RL examples with adaptive DAPO, binary reward = format ok and testbench says equivalent |

This is the round-trip trick of [[Synthetic Data]] with a hardware checker as the filter, and the RL stage is [[RL for Reasoning]] with the checker as the verifier. The results are good on easy benchmarks: CodeV-R1-7B reports 68.6% on VerilogEval v2 and 72.9% on RTLLM v1.1 ([arXiv 2505.24183](https://arxiv.org/html/2505.24183v5)). Two cautions from the same papers:

- **The label can be wrong in either direction.** In a hand check of 100 VeriThoughts samples, most mismatches came from a bad *question*, not bad code (66% bad question, 16% bad Verilog, 18% both), and training on the "inconsistent" pairs generally did better than training on the consistent ones ([arXiv 2505.20302](https://arxiv.org/html/2505.20302v3)).
- **Specialized coders can be brittle.** On RTL-BenchLS's round-trip tasks, RTL-specific coders such as CodeV-R1 score near zero ([arXiv 2606.08976](https://arxiv.org/pdf/2606.08976)).

### Worked Example: The Bug a Short Testbench Misses

Spec: "A 4-bit decade counter. On reset it goes to 0. Each cycle that `en` is high it counts up, wrapping from 9 back to 0."

```verilog
// Reference
module dec_counter(input clk, input rst, input en, output reg [3:0] q);
  always @(posedge clk)
    if (rst)      q <= 4'd0;
    else if (en)  q <= (q == 4'd9) ? 4'd0 : q + 4'd1;
endmodule

// Plausible generated version: off by one in the wrap condition
module dec_counter(input clk, input rst, input en, output reg [3:0] q);
  always @(posedge clk)
    if (rst)      q <= 4'd0;
    else if (en)  q <= (q == 4'd10) ? 4'd0 : q + 4'd1;
endmodule
```

The two agree on every state from 0 to 9 except the step out of 9, which they first reach after 9 enabled cycles. No Verilog tools were available for this run, so the two state machines were modeled in a 30-line Python script and checked three ways:

| Check | Result |
|---|---|
| Directed testbench: reset, then 8 enabled cycles | **Passes** |
| Random testbench: 200 cycles, `en` random at 50%, reset every 16 cycles | First mismatch at cycle 29 |
| Breadth-first search over the product state machine (the miter) from reset | Shortest difference at depth **10** (reference shows 0, generated shows 10) |

*Two lessons.* A testbench is only as deep as the cycles it drives; this one needed 10 enabled cycles in a row from reset. A bounded equivalence check has the same limit: an unrolling to depth 9 would call these circuits equivalent. That is why NotSoTiny uses induction rather than a fixed bound, and why the 50-cycle bound in VeriThoughts is a bound, not a proof.

### Why Testbenches Are Not Enough

The evidence that testbench pass rates overstate correctness is now direct:

- **RTLLM samples under LEC.** Homs, Palomar, Moreto and Orenes-Vera re-checked GPT-3.5 and GPT-4 samples from the RTLLM paper. 93 passed the current testbenches; 35 of those failed logical equivalence; 25 of the 35 also failed at least one SystemVerilog assertion that was proven on the golden design (32 assertion failures in total). Every RTLLM design where LEC flagged a false pass also had an assertion failure ([NeurIPS 2026](https://neurips.cc/virtual/2026/161616)).
- **LEC is too strict on its own.** The same authors point out that equivalence penalizes a design that meets the spec with a different microarchitecture, for example one with an extra pipeline stage. Assertions say *which* behavior broke (handshake, sequencing, datapath) and check the spec rather than similarity to one reference.
- **Agent-written tests are weak.** In a November 2026 study of an LLM agent porting an ML-KEM/ML-DSA post-quantum accelerator in RTL, existing simulation gates killed only 303 of 399 injected netlist mutants (76%), and 53% in decapsulation on the first draw. Specification-derived tests raised decapsulation from 48% to 74% on a fresh draw. Whole-design LLM review often missed flaws, module-scoped review found all known ones, and formal checks flagged every planted key-custody flaw that review largely missed ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)).

The same problem is described for software benchmarks in [[Reward Hacking in Code Benchmarks]]: a reward that can be passed without being correct will be.

### Optimizing PPA with LLMs

Getting correct RTL is the first goal; getting *good* RTL is the second. RTLLM already compared PPA against human references and found GPT-4 won the most comparisons, with the caveat that trade-offs among power, timing and area make a tally rough ([arXiv 2308.05345](https://arxiv.org/pdf/2308.05345)).

Dedicated systems treat the LLM as a rewriting engine with a checker:

- **RTLRewriter** (2024) uses retrieval-augmented prompts and repeated synthesis feedback to rewrite RTL for area and timing ([arXiv 2409.11414](https://arxiv.org/pdf/2409.11414)).
- **SymRTLO** (2025) adds a rule library retrieved by goal, Pyverilog AST templates for rewrites such as constant folding and common-subexpression elimination, and an LLM-extracted symbolic FSM that a generated script minimizes. Candidates must pass an LLM-written testbench and then a SAT-based equivalence check in Yosys and ABC. It reports average gains on RTLRewriter's benchmark of 40.96% power, 17.02% delay and 38.05% area, on 10 to 11 circuits, partly against RTLRewriter's published numbers because its code is not public ([arXiv 2504.10369](https://arxiv.org/html/2504.10369v2)).

The structure is the same as a peephole [[Superoptimization|superoptimizer]] or an [[E-Graphs and Equality Saturation|equality-saturation]] rewriter: propose, prove equivalent, measure. The LLM replaces the enumerator; the SAT check keeps it honest.

### Direct RTL Versus Going Through HLS

| Question | Direct RTL | Through HLS |
|---|---|---|
| **Golden reference** | Usually another RTL design or a spec | The C++ itself, executable and fast to test ([Zhang et al.](https://arxiv.org/html/2602.01401)) |
| **Control over microarchitecture** | Full: the model chooses every register and cycle | Indirect, through pragmas and the HLS scheduler |
| **Training data** | Scarce public Verilog | Abundant C/C++, but few HLS-ready kernels |
| **Formal checking** | Mature LEC and FPV tools | C-to-RTL equivalence is still research ([[Verified High-Level Synthesis]]) |
| **Typical failure** | Wrong cycle, wrong reset, latch | Code that compiles but does not synthesize, poor pragma choices |

The only head-to-head read for this note is Liao, Adegbija and Lysecky (Aug 2024): ChatGPT-4o writing Verilog for nine PolyBench kernels beat Vitis HLS on cycles, resources and power on seven of them, lost on resources for two, and had a 28.82% longer critical path on average ([arXiv 2408.10428](https://arxiv.org/html/2408.10428v1)). Two caveats make this weak evidence: HLS pipelining and similar automatic optimizations were turned off "for fairness", so the HLS baseline was unoptimized; and Verilog took the most prompting (up to 50 prompts for one kernel). No paper read here compares a direct-RTL agent and an HLS agent on the same tasks with optimized baselines, which the [[LLM-Driven High-Level Synthesis]] note also flags.

---

## ***Where It Is Now***

---

*As of December 2026: small, self-contained modules are largely solved on public benchmarks, realistic modules sit around half, project-level work is far from solved, and the strongest recent papers are about measuring correctness rather than raising scores.*

- **Frontier models on CVDP (early 2026).** Non-agentic pass@1: Gemini 3.1 Pro 58.61%, Claude Opus 4.6 50.66%, GPT Codex-5.3 49.67%, Kimi K2.5 47.35%. With tools: 42% to 46% for the top three, Kimi K2.5 21.74% ([arXiv 2603.19347](https://arxiv.org/html/2603.19347v3)). The gap between open and closed models is small on easy tasks and widens on hard ones, mostly from agent crashes and weaker reading of tool output.
- **Formal scoring (Dec 2025).** Leading open models reach 20% to 23% formal equivalence on NotSoTiny ([arXiv 2512.20823](https://arxiv.org/html/2512.20823v1)).
- **Scale (2026).** RTL-BenchLS finds that models scoring 80% or more on VerilogEval's direct tasks score much lower on its formally checked module tasks, and that project-level full pass rates are near zero for many models ([arXiv 2606.08976](https://arxiv.org/pdf/2606.08976)).
- **Checking research (late 2026).** LEC plus assertion checking at NeurIPS 2026 ([Homs et al.](https://neurips.cc/virtual/2026/161616)) and mutation testing of agent-ported RTL ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)).
- **Industry (as of Sep 30, 2026).** Cadence's ChipStack "super agent" for RTL design, verification and debug has been in early access since February 2026, with Altera, Nvidia and Qualcomm named as early users and claims of up to 10x on front-end tasks. Synopsys AgentEngineer generates RTL and unit testbenches from a spec, with general availability planned for the end of 2026 and claims of 2x (up to 5x) against a four-to-six-month team effort. Siemens' Questa One agentic toolkit has five agents including RTL generation, with no RTL-specific numbers. Tom's Hardware notes all figures are vendor or customer ratios against different baselines, and that no agent had been confirmed as generally available ([Tom's Hardware](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers)). Whether AgentEngineer reached general availability by December 2026 was not confirmed in this run.

---

## ***Trade-offs & Open Problems***

---

*The open problems are mostly about trust: what counts as correct, who writes the checks, and how to compare results that use different checkers, tools and baselines.*

- **Which checker defines "correct".** Testbenches overstate correctness; LEC against one reference understates it for valid alternative designs; assertions only check what someone wrote down. A combined bar (LEC where a reference exists, FPV for spec properties, mutation testing of the tests) is the direction, but it costs commercial tools or expert time.
- **Bounded vs unbounded proofs.** Bounded model checks (50 cycles in VeriThoughts) miss bugs deeper than the bound; induction (NotSoTiny) can fail to converge on large designs. The decade-counter example shows how close the bound can sit to a real bug.
- **Who writes the tests.** When the same model writes the RTL and the testbench, the tests share its misunderstandings. The FIPS-to-FPGA study's recommendation is mutants and tests from someone other than the author ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)).
- **Contamination.** HDLBits and RTLLM are public; living benchmarks (NotSoTiny) and round-trip protocols (RTL-BenchLS) are the current answers.
- **Spec ambiguity.** In VeriThoughts' hand check most mismatches came from wrong questions, not wrong code, so part of what benchmarks measure is the quality of the spec ([arXiv 2505.20302](https://arxiv.org/html/2505.20302v3)).
- **PPA is rarely the endpoint.** Most benchmarks score function only. RTLLM, RTLRewriter and SymRTLO measure PPA, but on few circuits and with flows (cell libraries, synthesis scripts) that make cross-paper comparison hard.
- **Agents vs models.** Tools help mainly by making the model simulate; naive agent wrappers can lower scores ([arXiv 2603.19347](https://arxiv.org/html/2603.19347v3)).
- **HLS or RTL as the agent's layer.** Still argued from first principles, with one weak head-to-head study ([arXiv 2408.10428](https://arxiv.org/html/2408.10428v1)).
- **Inconsistent reporting.** Several papers read for this note give different numbers for the same result in abstract and body (CodeV-R1's RTLLM v2 figure; AutoChip's pass@5 vs pass@10; VeriThoughts' test-set size). Numbers above use the abstract or main table where they differ.

---

## ***Resources***

---

*Primary papers first, then surveys of the 2026 state of practice. Each line says what the source is good for.*

**Benchmarks**
- [Lu et al., "RTLLM: An Open-Source Benchmark for Design RTL Generation with Large Language Model" (arXiv 2308.05345)](https://arxiv.org/pdf/2308.05345) — 30 designs with PPA references and self-planning prompts.
- [Liu et al., "VerilogEval: Evaluating Large Language Models for Verilog Code Generation" (arXiv 2309.07544)](https://arxiv.org/pdf/2309.07544) — the HDLBits-based benchmark.
- [Pinckney et al., "Revisiting VerilogEval: A Year of Improvements in Large-Language Models for Hardware Code Generation" (arXiv 2408.11053)](https://arxiv.org/html/2408.11053v2) — v2 spec-to-RTL, failure classes.
- [NVIDIA, "Comprehensive Verilog Design Problems" (arXiv 2506.14074)](https://arxiv.org/pdf/2506.14074) — CVDP, agentic and verification tasks.
- [Ghorab et al., "NotSoTiny: A Large, Living Benchmark for RTL Code Generation" (arXiv 2512.20823)](https://arxiv.org/html/2512.20823v1) — formal scoring, contamination analysis.
- [Wang et al., "RTL-BenchLS" (arXiv 2606.08976)](https://arxiv.org/pdf/2606.08976) — project-level and round-trip tasks.

**Generation, training and agents**
- [Thakur et al., "Benchmarking Large Language Models for Automated Verilog RTL Code Generation" (arXiv 2212.11140)](https://arxiv.org/pdf/2212.11140) — early fine-tuning study.
- [Blocklove et al., "Chip-Chat" (arXiv 2305.13243)](https://arxiv.org/abs/2305.13243v2) and [NYU Tandon news, Dec 2023](https://engineering.nyu.edu/news/chatgpt-designed-processor-and-it-has-been-successfully-fabricated-demo-video-shows-it) — the first taped-out conversational design.
- [Thakur et al., "AutoChip" (arXiv 2311.04887)](https://arxiv.org/html/2311.04887v2) — compiler and simulator feedback loop.
- [Yubeaton et al., "VeriThoughts" (arXiv 2505.20302)](https://arxiv.org/html/2505.20302v3) — formally labeled reasoning data, Yosys miter script.
- [Zhu et al., "CodeV-R1" (arXiv 2505.24183)](https://arxiv.org/html/2505.24183v5) — round-trip data, distillation and RL.
- [Yubeaton, Garg and Hegde, "Exploring the Agentic Frontier of Verilog Code Generation" (arXiv 2603.19347)](https://arxiv.org/html/2603.19347v3) — agent harness study on CVDP.

**Checking**
- [Homs et al., "Equivalence Checking Reveals, Assertions Clarify" (NeurIPS 2026)](https://neurips.cc/virtual/2026/161616) — LEC and FPV on RTLLM samples.
- [Park et al., "From FIPS to FPGA with LLM Agents" (arXiv 2611.25339)](https://arxiv.org/html/2611.25339) — mutation testing and scoped review of agent-ported RTL.

**PPA and HLS comparison**
- [Yao et al., "RTLRewriter" (arXiv 2409.11414)](https://arxiv.org/pdf/2409.11414) and [Wang et al., "SymRTLO" (arXiv 2504.10369)](https://arxiv.org/html/2504.10369v2) — LLM RTL optimization.
- [Liao et al., "Are LLMs Any Good for High-Level Synthesis?" (arXiv 2408.10428)](https://arxiv.org/html/2408.10428v1) — LLM Verilog vs unoptimized Vitis HLS.
- [Zhang et al., "From Pragmas to Partners" (arXiv 2602.01401)](https://arxiv.org/html/2602.01401) — the case for HLS as the agent's layer.

**Industry**
- [Tom's Hardware, "The state of agentic AI in chip design tools in 2026" (Sep 30, 2026)](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers) — vendor claims and their limits.

---

## ***Related Notes***

---

*The HLS route to the same goal, the GPU-code counterpart, and the notes on checking and rewards that decide how far any result here can be trusted.*

- [[LLM-Driven High-Level Synthesis]] — The alternative layer: LLMs writing HLS C++ and pragmas instead of Verilog.
- [[High-Level Synthesis from Functional Languages]] — What HLS tools do with the code, scheduling and binding.
- [[Dynamically Scheduled HLS and Elastic Circuits]] — Handshake-based circuits, whose valid/ready protocols are exactly what assertion checking targets.
- [[Verified High-Level Synthesis]] — Formal C-to-RTL guarantees (planned note).
- [[HLS Design Space Exploration]] — Pragma search before LLMs (planned note).
- [[LLM-Written Kernels]] — The GPU counterpart, with the same benchmark-saturation and checking story.
- [[Translation Validation]] — Per-run equivalence checking in software compilers, the analogue of LEC against a reference.
- [[Compiler Testing and Fuzzing]] — Mutation and differential testing.
- [[Reward Hacking in Code Benchmarks]] — Why a weak checker inflates scores.
- [[Superoptimization]] — Propose-and-prove rewriting, the shape of SymRTLO.
- [[E-Graphs and Equality Saturation]] — Equivalence-preserving rewriting at scale.
- [[Program Synthesis]] — Generating code against a specification.
- [[Coding Agents]] — General agent harnesses.
- [[LLM Evaluation and Benchmarks]] — pass@k and contamination in general.
- [[RL for Reasoning]] — RL with verifier rewards, as in CodeV-R1.
- [[RL Environments and Verifiers]] — Building the checker that a reward depends on.
- [[Synthetic Data]] — Round-trip data generation.
- [[Logic Equivalence Checking]] — How LEC engines work: SAT sweeping, k-induction, signal correspondence, and the open and commercial tools these benchmarks call.
- [[Logic Synthesis with And-Inverter Graphs]] — What Yosys and ABC do to the RTL after it parses: AIG rewriting and LUT or cell mapping.
- [[SAT-Based Design Debugging]] — Formal bug localization in RTL and netlists, and the 2024 to 2026 LLM localizers that skip it.
