---
tags:
  - compilers
  - frontier
  - high-level-synthesis
  - fpga
  - llm
  - agents
  - design-space-exploration
  - benchmarks
  - hardware-verification
status: complete
sources:
  - https://arxiv.org/html/2602.01401
  - https://arxiv.org/html/2601.19941
  - https://arxiv.org/pdf/2504.12268
  - https://arxiv.org/pdf/2609.09526
  - https://arxiv.org/pdf/2603.25719
  - https://arxiv.org/pdf/2503.12721
  - https://arxiv.org/pdf/2505.12188v3
  - https://arxiv.org/html/2605.13536v1
  - https://arxiv.org/pdf/2609.38601
  - https://arxiv.org/html/2408.06810v1
  - https://arxiv.org/html/2412.00214v2
  - https://arxiv.org/pdf/2606.28409
  - https://arxiv.org/html/2611.25351v1
  - https://arxiv.org/html/2611.25339
  - https://www.amd.com/en/developer/resources/technical-articles/2026/llm-aided-hls-dataflow-optimization-a-sha-256.html
  - https://arxiv.org/pdf/2009.14381
  - https://arxiv.org/pdf/2111.08848
  - https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs
created: 2026-12-18
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What HLS Asks of Source Code|What HLS Asks of Source Code]]
    - [[#The Checking Ladder|The Checking Ladder]]
    - [[#Design Space Exploration Before LLMs|Design Space Exploration Before LLMs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Jobs an LLM Can Do in HLS|Four Jobs an LLM Can Do in HLS]]
    - [[#The L0 to L5 Autonomy Scale|The L0 to L5 Autonomy Scale]]
    - [[#The Agent Loop|The Agent Loop]]
    - [[#Worked Example: Making C Synthesizable|Worked Example: Making C Synthesizable]]
    - [[#Pragma Search with LLM Agents|Pragma Search with LLM Agents]]
    - [[#Whole-Design Optimization and the ILP Step|Whole-Design Optimization and the ILP Step]]
    - [[#Training for Quality of Results|Training for Quality of Results]]
    - [[#How Results Are Checked|How Results Are Checked]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Large language models now write, repair and tune the C++ that high-level synthesis (HLS) tools turn into FPGA hardware. They are good at getting code to compile and fair at getting it to synthesize, but hand-tuned designs still beat them on speed and area, and every claim rests on how well the result was checked.*

- **The idea.** Instead of asking an LLM to [[LLM-Generated RTL|write Verilog directly]], give it the HLS layer: a C++ kernel plus pragmas (`PIPELINE`, `UNROLL`, `ARRAY_PARTITION`, `DATAFLOW`) that a tool such as AMD Vitis HLS compiles to RTL. Zhang, Kim, Zhang and Srinath argue this is the right layer for agents because the C++ is an executable golden reference, it simulates fast, and its transformations are easier to keep correct than RTL edits ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)).
- **The gap.** On Bench4HLS's 170 tasks, GPT-5 at Pass@10 compiles 97.65% but only 71.76% synthesize, and the hand-written reference designs "consistently outperform" it on power, performance and area ([arXiv 2601.19941](https://arxiv.org/html/2601.19941)).
- **Four jobs.** Converting plain C into synthesizable HLS C (C2HLSC and its successors), generating HLS code from a description (HLS-Eval, Bench4HLS, HLS-Seek), searching pragma settings (LLM-DSE, PRISM), and optimizing whole multi-function designs with teams of coding agents (IBM's "agent factory").
- **Autonomy scale.** A six-level L0 to L5 scale modeled on the SAE driving levels places current systems at L1 (copilot) to L2 (autotuning agent), with research pushing toward L3 (guardrailed agents with real verification) ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)).
- **Late 2026.** Agent loops with tool feedback have largely solved the easy benchmarks (gpt-oss-120b reaches 100% pass@10 on HLS-Eval's 85 designs in an agent harness, [arXiv 2609.09526](https://arxiv.org/pdf/2609.09526)). The frontier has moved to quality of results, harder whole-accelerator tasks and checking: a November 2026 study found simulation tests killed only 76% of injected netlist mutants in an agent-ported crypto accelerator ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)).

---

## ***The Problem***

---

*HLS lets software engineers describe hardware in C++, but getting good hardware out of it takes expert knowledge of which code is synthesizable and which pragmas to apply where. That expertise is scarce, the search space is enormous, and each tool run takes minutes to hours, so automating it is attractive and hard.*

[[High-Level Synthesis from Functional Languages|High-level synthesis]] compiles a C or C++ function into a register-transfer-level (RTL) circuit. The C++ says *what* to compute; the pragmas say *how much hardware* to spend on it. Three things make this hard for a person, and for a model:

| Difficulty | What it means | Scale |
|---|---|---|
| **A restricted language** | HLS tools reject constructs with no fixed hardware size, such as dynamic memory allocation and unbounded recursion ([AMD UG1399](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs)). Code that compiles with `g++` may not synthesize. | Bench4HLS: GPT-5 at Pass@1 compiles 85.29% of tasks but synthesizes 50.00% ([arXiv 2601.19941](https://arxiv.org/html/2601.19941)). |
| **A huge design space** | Each loop and array can take several pragma settings, and settings interact. | AutoDSE counts about 10^20 points for one CNN kernel using only pipeline, unroll and array-partition pragmas ([arXiv 2009.14381](https://arxiv.org/pdf/2009.14381)). |
| **Slow, opaque feedback** | One synthesis run takes minutes to hours, and its report is hard to map back to source lines. | HLS-Seek's authors note RL training would need over 12,500 evaluations at minutes to hours each ([arXiv 2605.13536](https://arxiv.org/html/2605.13536v1)); Zhang et al. list unreadable reports as the first open problem ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)). |

LLMs look like a fit because they read C++ well and can read tool logs. But "the code compiles" is the weakest of several bars, and hardware quality (latency, area, power) is a number the model cannot see without running the tools.

---

## ***Foundations***

---

*Three pieces of background make the rest readable: what HLS code looks like, the ladder of checks a design passes on the way to hardware, and the automated search methods that existed before LLMs.*

### What HLS Asks of Source Code

A small Vitis HLS kernel looks like ordinary C++ plus directives. This sketch (written for this note, not taken from a paper) sums a product of two arrays:

```cpp
// Before: correct C++, synthesizes to a slow, sequential circuit
int dot(const int a[64], const int b[64]) {
    int acc = 0;
    for (int i = 0; i < 64; i++)
        acc += a[i] * b[i];
    return acc;
}
```

```cpp
// After: same function, with directives asking for more hardware
int dot(const int a[64], const int b[64]) {
#pragma HLS ARRAY_PARTITION variable=a cyclic factor=4
#pragma HLS ARRAY_PARTITION variable=b cyclic factor=4
    int acc = 0;
    for (int i = 0; i < 64; i++) {
#pragma HLS PIPELINE II=1
#pragma HLS UNROLL factor=4
        acc += a[i] * b[i];
    }
    return acc;
}
```

- `PIPELINE II=1` asks the tool to start a new loop iteration every cycle (initiation interval 1).
- `UNROLL factor=4` copies the loop body four times so four multiplies can run at once.
- `ARRAY_PARTITION` splits each array across several memories so the four copies can read in the same cycle. Without it, the array's limited memory ports become the bottleneck and the unroll buys little.

That last interaction is exactly what LLMs miss. In IBM's agent experiments, agents learned that "`PIPELINE` alone is often ineffective" until memory bandwidth and loop-carried dependences are fixed, and found `ARRAY_PARTITION` to be the highest-impact directive on memory-bound kernels such as AES, DES and PRESENT ([arXiv 2603.25719](https://arxiv.org/pdf/2603.25719)). The accumulation into `acc` is also a loop-carried dependence, so a real design may need a reduction tree; see [[Loop Optimizations]] and [[Instruction Scheduling]] for the scheduling side.

### The Checking Ladder

Every paper in this area scores a design by how far up this ladder it gets. Each rung is slower and catches more:

```mermaid
flowchart LR
    P[Parse] --> C[Compile<br/>g++ / csim build]
    C --> S[C simulation<br/>testbench passes]
    S --> Y[HLS synthesis<br/>RTL + report]
    Y --> CO[C/RTL co-simulation<br/>RTL matches C]
    CO --> I[Place and route<br/>timing, power]
    I --> B[Board run]
```

- **Parse and compile** check only that the text is C++.
- **C simulation** runs the testbench on the C++ itself: functional correctness on the tested inputs.
- **Synthesis** checks that the code is in the synthesizable subset and produces latency and resource estimates.
- **Co-simulation** runs the generated RTL against the C++ testbench, so it catches tool-level or interface mismatches.
- **Implementation** (Vivado place and route) gives real timing and power; Bench4HLS goes this far on an Artix-7 part ([arXiv 2601.19941](https://arxiv.org/html/2601.19941)).

Results are reported as pass@k at each rung. With $n$ samples per task, of which $c$ pass, the unbiased estimator used by HLS-Eval ([arXiv 2504.12268](https://arxiv.org/pdf/2504.12268)) is the one introduced for Codex:

$$
\text{pass@}k = \mathbb{E}_{\text{tasks}}\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right]
$$

*In plain English: the chance that at least one of $k$ random samples passes, estimated without bias from $n \ge k$ samples.* A big gap between pass@1 and pass@10 means the model can solve the task but is unreliable; an agent that can run the tools and retry closes much of that gap.

### Design Space Exploration Before LLMs

Automated pragma search predates LLMs by years, and today's agents are measured against it; the planned [[HLS Design Space Exploration]] note covers it in depth.

- **AutoDSE** (Sohrabizadeh, Yu, Gao and Cong, UCLA; [arXiv 2009.14381](https://arxiv.org/pdf/2009.14381)) works on the Merlin compiler's three high-level pragmas (`parallel`, `pipeline`, `tiling`). A *bottleneck-guided coordinate optimizer* reads the cycle breakdown, finds the most critical loop, decides whether it is memory- or compute-bound, and tunes only the parameters that matter for that bottleneck. It reached 0.93× the performance of manual Merlin designs on MachSuite, Rodinia and an AlexNet layer, with a geometric-mean search time of 1.1 hours, and matched Vitis vision library kernels (1.04×) with about 26× fewer pragmas.
- **GNN-DSE** (Sohrabizadeh, Bai, Sun and Cong; [arXiv 2111.08848](https://arxiv.org/pdf/2111.08848)) trains a graph neural network on the program graph to predict whether a pragma configuration is valid and what its latency and resource use will be. It screens configurations in software and sends only the top 10 by predicted latency to the real HLS tool. Its successor HARP is a baseline in the LLM papers below.

These are the [[ML-Guided Optimization]] ideas of surrogate models and guided search, applied to hardware.

---

## ***How We Got Here***

---

*The field moved from classical search, to LLMs as code converters and assistants in 2024, to benchmarks in 2025, to multi-agent optimization and RL-trained models in 2026. Dates below come from arXiv identifiers unless a venue is named.*

```mermaid
timeline
    title LLMs and HLS
    2020 : AutoDSE, bottleneck-guided pragma search
    2021 : GNN-DSE, learned QoR prediction
    2024 : C2HLSC, LLMs make C synthesizable
         : HLSPilot, LLM-driven C-to-FPGA flow
         : Agentic-HLS
    2025 : Can reasoning models reason about hardware
         : HLS-Eval benchmark and framework
         : LLM-DSE multi-agent pragma search
    2026 : Bench4HLS, end-to-end to place and route
         : From Pragmas to Partners, L0-L5 scale
         : Agent Factories with Claude Code
         : AMD LLM-aided SHA-256 article
         : HLS-Seek, RL with a proxy reward
         : PRISM at MLCAD 2026
         : FPGA-GEN and FIPS-to-FPGA checking studies
```

- **2024: conversion and assistance.** C2HLSC (Collini, Garg and Karri, NYU; first version June 2024, journal version in ACM TODAES, DOI 10.1145/3734524) showed LLMs can refactor ordinary C into HLS-synthesizable C, one function at a time, checked by unit tests ([arXiv 2412.00214](https://arxiv.org/html/2412.00214v2)). HLSPilot (Xiong, Liu, Li and Li, ICT CAS; August 2024) built a full flow: profile with gprof, pick hotspots, rewrite them with optimization strategies retrieved from Xilinx documentation, tune pragmas with a DSE tool, and generate host code for an Alveo U280 ([arXiv 2408.06810](https://arxiv.org/html/2408.06810v1)).
- **2025: measuring.** HLS-Eval (Abi-Karam and Hao, Georgia Tech) gave the field a shared benchmark of 94 designs with descriptions and testbenches, plus a parallel evaluation engine around Vitis HLS 2024.1 ([arXiv 2504.12268](https://arxiv.org/pdf/2504.12268)). NYU's follow-up asked whether reasoning models help and found they are "broadly comparable" to non-reasoning models ([arXiv 2503.12721](https://arxiv.org/pdf/2503.12721)). LLM-DSE (Wang et al., UCLA and CUHK) beat AutoDSE and HARP at pragma search with four cooperating agent roles ([arXiv 2505.12188](https://arxiv.org/pdf/2505.12188v3)).
- **2026: agents and training.** Bench4HLS extended scoring through place and route; the "From Pragmas to Partners" position paper gave the autonomy scale; IBM ran teams of Claude Code agents on whole designs; NUS trained a 7B model with RL for quality of results; and several late-2026 papers turned to what tests miss.

---

## ***How It Works***

---

*The systems differ in what they ask the model to produce and in how much tool feedback the model gets. The common shape is a loop: the model proposes code or pragmas, the HLS tools check and measure, and the results go back to the model.*

### Four Jobs an LLM Can Do in HLS

| Job | Input → output | Representative systems | What "good" means |
|---|---|---|---|
| **Conversion** | Plain C → synthesizable HLS C | C2HLSC; Evidence-Driven agent; FPGA-GEN | Passes synthesis and co-simulation against the original C |
| **Generation** | Natural-language spec → HLS C++ | HLS-Eval; Bench4HLS; HLS-Seek | Passes the testbench and synthesizes; then PPA vs a reference |
| **Pragma search** | Fixed code → pragma values | LLM-DSE; PRISM | Lower latency within resource limits, in fewer tool runs |
| **Whole-design optimization** | Multi-function design → faster design | Agent Factories; NYU agentic flow; AMD SHA-256 case | End-to-end latency under an area budget, still correct |

### The L0 to L5 Autonomy Scale

Zhang, Kim, Zhang and Srinath (Cornell and Cerebras) borrow the SAE J3016 driving-automation levels ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)):

| Level | Name | Who does the work | What the AI does |
|---|---|---|---|
| L0 | Manual DSE | Human | Nothing; designers iterate from HLS reports by hand |
| L1 | HLS Copilot | Mostly human | Explains reports with source attribution, suggests local edits, triages failures |
| L2 | Autotuning Agent | Shared | Closed-loop search over a predefined space, replayable traces, basic differential testing |
| L3 | Guardrailed Agents | Mostly AI | Multi-step tool use under guardrails, [[Logic Equivalence Checking\|equivalence checking]] and assertion synthesis, mixed-fidelity performance models |
| L4 | Domain Architect | AI, human reviews | System-level optimization and custom interfaces, validated on full workloads |
| L5 | Silicon Partner | AI | End-to-end autonomy, learning across projects, improving the HLS compiler itself |

The paper says "current systems operate primarily at L1–L2, with research pushing toward L3." It does not place individual systems on the scale, so the levels are best read as a map of missing pieces: actionable performance feedback, flexible interfaces, and verification that goes beyond a testbench.

### The Agent Loop

Most 2026 systems wrap a coding model in the checking ladder:

```mermaid
flowchart TD
    Spec[Spec or reference C<br/>+ testbench + budgets] --> Gen[LLM proposes code / pragmas]
    Gen --> Comp{Compiles?}
    Comp -- no --> Fix[Feed compiler errors back]
    Fix --> Gen
    Comp -- yes --> Sim{C simulation passes?}
    Sim -- no --> Loc[Localize first divergence]
    Loc --> Gen
    Sim -- yes --> Syn{Synthesizes within budget?}
    Syn -- no --> Rep[Feed HLS report back]
    Rep --> Gen
    Syn -- yes --> Co{Co-simulation passes?}
    Co -- no --> Loc
    Co -- yes --> QoR[Record latency and area<br/>keep or explore further]
```

The tool feedback is what makes agents beat one-shot prompting. In HLS-Eval's agentic study, a plain shell-using agent (mini-swe-agent) let gpt-oss-120b exceed 90% pass@1 at every rung and reach 100% pass@10 on 85 designs; the authors credit "compiler self-verification at inference time" ([arXiv 2609.09526](https://arxiv.org/pdf/2609.09526)). The Tsinghua conversion agent splits the loop across four small roles (planner, programmer, failure analyst, reviewer), and its failure analyst slices the AST backward and probes runtime traces of both the original C and the HLS C to find where they first disagree. With gpt-5-mini it passed all four rungs (compile, C simulation, synthesis, co-simulation) on 94 of 107 designs (87.85%), against 37 of 107 for a reimplementation of C2HLSC ([arXiv 2606.28409](https://arxiv.org/pdf/2606.28409)).

### Worked Example: Making C Synthesizable

C2HLSC's case study rewrote recursion into iteration with a fixed-size stack, and pointer-based helpers into array notation; for dynamic memory, the engineer must pick an upper bound and use a fixed array ([arXiv 2412.00214](https://arxiv.org/html/2412.00214v2)). The shape of the recursion rewrite looks like this (illustrative code for this note):

```c
// Before: recursive QuickSort. HLS rejects unbounded recursion.
void qsort_r(int *a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    qsort_r(a, lo, p - 1);
    qsort_r(a, p + 1, hi);
}
```

```c
// After: explicit stack with a fixed bound, so the hardware size is known.
#define N 64
#define STACK_MAX N
void qsort_hls(int a[N]) {
    int lo_s[STACK_MAX], hi_s[STACK_MAX];
    int top = 0;
    lo_s[top] = 0; hi_s[top] = N - 1; top++;
    while (top > 0) {
        top--;
        int lo = lo_s[top], hi = hi_s[top];
        if (lo >= hi) continue;
        int p = partition(a, lo, hi);
        lo_s[top] = lo;    hi_s[top] = p - 1; top++;
        lo_s[top] = p + 1; hi_s[top] = hi;    top++;
    }
}
```

The bound is a design decision the model must get right: too small and the circuit silently overflows on inputs the testbench never tried. This is why the papers below insist on checking against the original C over a broad input set, and why passing tests is not proof. It is the same transformation as making recursion explicit in [[Closure Conversion and Defunctionalization]], with the extra constraint that every buffer needs a static size.

C2HLSC's automated flow captured each child function's inputs with gdb to build unit tests, refactored bottom-up, switched from GPT-4o-mini to GPT-4o after three failed tries, and added pragmas last. Both GPT and Claude Sonnet 3.5 runs failed on DES in all ten tries, and hand-written designs still had much lower latency on PRESENT (37 vs 954 cycles) and SHA-256 (48 vs 83 cycles) ([arXiv 2412.00214](https://arxiv.org/html/2412.00214v2)).

### Pragma Search with LLM Agents

**LLM-DSE** (UCLA and CUHK) runs a tree search over Merlin pragma values with four agent roles ([arXiv 2505.12188](https://arxiv.org/pdf/2505.12188v3)):

- a **Router** picks which design to refine next, with a history curator keeping context short;
- **Specialists** (performance-oriented and resource-oriented) propose parameter changes;
- an **Arbitrator** filters proposals, weighing exploration against the remaining budget;
- a **Critic** runs the tools, compares each child to its parent (one parameter changed), prunes weak branches and explains why.

On ten HLSyn kernels it averaged 2.55× over AutoDSE given 8 hours, 1.60× over AutoDSE given 24 hours, and 1.16× over the GNN-based HARP given 24 hours (geomeans 1.87×, 1.30× and 1.04×). It tunes only parameters, not code structure, and an 8-hour run cost roughly 1 to 7 US dollars of GPT-4o tokens.

**PRISM** (UC Irvine and HPE Labs, MLCAD 2026) tries to give a small model the program structure that GNN-DSE used: it encodes the kernel's AST, control-flow graph and data-flow graph with graph attention encoders and feeds them into Llama-3.1-8B through gated cross-attention ([arXiv 2609.38601](https://arxiv.org/pdf/2609.38601)). It lifted the base model's zero-shot synthesis rate from 7.7% to 26.9%, still well below GPT-5-mini's 52.6%; its best agentic result paired a GPT-5-mini planner with PRISM generating code.

### Whole-Design Optimization and the ILP Step

Real accelerators have several sub-kernels, and the best choice for each depends on the others. Two groups split the problem the same way: optimize each function separately into a menu of variants, then pick one variant per function with an integer linear program (ILP).

Let $x_{k,v} \in \{0,1\}$ select variant $v$ of kernel $k$, with latency $\ell_{k,v}$ and area $a_{k,v}$, and let $\ell_k = \sum_v \ell_{k,v} x_{k,v}$ be the latency of whichever variant is chosen. Under an area budget $A$:

$$
\min \; L \quad \text{s.t.} \quad \sum_{v} x_{k,v} = 1 \;\;\forall k, \qquad \sum_{k,v} a_{k,v}\,x_{k,v} \le A
$$

$$
L_{\text{sequential}} = \sum_{k} \ell_k, \qquad L_{\text{parallel}} = \max_{k} \ell_k \;\;(\text{written in an ILP as } L \ge \ell_k \;\forall k)
$$

*In plain English: choose exactly one version of each kernel, stay within the area budget, and minimize total latency, where kernels that run one after another add up and kernels that run side by side cost only as much as the slowest one.*

That last distinction is where models stumbled. In NYU's study, all three models (DeepSeek-V3, DeepSeek-R1, o3-mini) wrote the one-hot constraints correctly, but most assumed sequential execution instead of taking the maximum over parallel modules, and DeepSeek-R1 "never inspected code," so it could not see the dependences ([arXiv 2503.12721](https://arxiv.org/pdf/2503.12721)). A year later, IBM's agents built on Claude Code (Opus 4.5 and 4.6) derived the parallel and sequential latency models correctly ([arXiv 2603.25719](https://arxiv.org/pdf/2603.25719)).

IBM's **agent factory** runs two stages:

1. A coordinator spawns one optimizer agent per sub-function; each explores 7 variants mixing pragma and code changes. Surviving variants are synthesized and the ILP picks one per kernel.
2. The coordinator spawns N exploration agents (N from 1 to 10), each starting from a top ILP solution and searching across function boundaries.

Across six Rodinia-HLS kernels, latency improved 1.4× to 14.5×; going from 1 to 10 agents gave a mean 7.07× speedup by the abstract's count (the introduction says 8.27×). Many curves flattened after about four agents, and the best final designs often came from ILP choices that were *not* top-ranked, because the ILP ignores cross-function effects such as memory reuse. Token use had a median of 5.82M per run and reached 45.33M. The study used one model family, one toolchain and one target, and did not compare against AutoDSE.

### Training for Quality of Results

Prompting a general model gives functionally correct code that is often slow. **HLS-Seek** (NUS, May 2026) trains Qwen2.5-Coder-7B with supervised fine-tuning on Pareto-good designs and then GRPO reinforcement learning ([arXiv 2605.13536](https://arxiv.org/html/2605.13536v1)). Running synthesis for every RL sample is too slow, so it uses a *comparative proxy reward*: a Siamese model predicts which of two designs is better (99.53% Pareto-dominance accuracy on held-out pairs), and low-confidence pairs fall back to real synthesis, whose results update the proxy online. RL only needs relative rankings, not absolute cycle counts, which is what makes the proxy work.

Results on 30 kernels (Alveo U280, 10 ns clock): lowest latency on 16 of 30, against 9 for GPT-5.1; functional pass@1 of 68.9% on HLS-Eval, slightly below GPT-5.1's 71.7%. Latency gains often cost extra LUTs and flip-flops, and the fallback synthesis still added about 42 hours to training. This is the same reward design question covered in [[RL for Reasoning]], with a hardware simulator as the verifier.

### How Results Are Checked

Every number above rests on a check, and the checks have known holes:

| Check | What it guards against | Hole |
|---|---|---|
| **Testbench integrity** | An agent editing the testbench or header to make it pass | HLS-Eval's agentic study verifies those files are unchanged after a run and saw no cheating ([arXiv 2609.09526](https://arxiv.org/pdf/2609.09526)); see [[Reward Hacking in Code Benchmarks]] |
| **Hidden golden reference** | Hard-coding expected outputs | The Tsinghua agent never sees golden outputs and runs the original C as the oracle ([arXiv 2606.28409](https://arxiv.org/pdf/2606.28409)) |
| **Co-simulation + device fit** | RTL that differs from the C, or does not fit the part | FPGA-GEN admits a design only after held-out co-simulation and Vivado synthesis on the same RTL; it still notes finite tests are not equivalence and "fit" excludes place and route ([arXiv 2611.25351](https://arxiv.org/html/2611.25351v1)) |
| **HLS report numbers** | Speed and area claims | Reports are estimates. IBM checked HLS area against open-source ABC [[Logic Synthesis with And-Inverter Graphs\|logic synthesis]]: correlation was strong for SHA256 (r = 0.992) but weak for PRESENT (r = 0.277) ([arXiv 2603.25719](https://arxiv.org/pdf/2603.25719)) |
| **Mutation testing** | Tests too weak to notice bugs | In an agent-ported ML-KEM/ML-DSA accelerator, existing simulation tests killed only 76% of 399 netlist mutants, 53% in decapsulation ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)) |
| **LLM review + formal checks** | Flaws no test exercises | Whole-design LLM review found two verifier flaws in only 3 of 6 and 1 of 6 sessions; module-scoped review found all known flaws in 54 of 54; planted key-custody flaws were found by scoped review in 3 of 20 sessions, and by formal checks every time (same source) |

The FIPS-to-FPGA study ported RTL, not HLS, but its lesson carries over directly: agent-written hardware needs tests the agent did not write, review scoped to one module at a time, and formal checks for the properties that matter. Formal equivalence between C and RTL is the planned [[Verified High-Level Synthesis]] note; [[Translation Validation]] covers the per-run checking idea in software compilers.

---

## ***Where It Is Now***

---

*As of December 2026, LLMs reliably produce synthesizable HLS code for benchmark-sized kernels when they can run the tools, and agent teams find real speedups on mid-sized designs. Hand-tuned designs still win on PPA, and nobody has shown an agent at L3 with formal guarantees.*

- **Benchmarks are saturating.** gpt-oss-120b in a simple agent harness reaches 100% pass@10 on HLS-Eval's 85 designs; the authors say the benchmark now needs harder, end-to-end accelerator tasks ([arXiv 2609.09526](https://arxiv.org/pdf/2609.09526)). Bench4HLS (January 2026) is harder because it scores through place and route, and most models fall furthest from the reference designs on its larger tasks (#150 and up) ([arXiv 2601.19941](https://arxiv.org/html/2601.19941)).
- **Conversion is close to solved on benchmarks.** FPGA-GEN (Tsinghua, late 2026) reports 190 of 208 conversion tasks admitted to the device and 407 of 425 HLS-Eval candidates passing the public testbench ([arXiv 2611.25351](https://arxiv.org/html/2611.25351v1)). Control-heavy code remains the weak spot: 3 of 8 in the Tsinghua conversion agent's control-heavy subset ([arXiv 2606.28409](https://arxiv.org/pdf/2606.28409)).
- **Vendors and education.** An AMD technical article (April 6, 2026) describes a student team using chat models (the article names gpt-5-turbo and claude-sonnet-4) as design advisors on HMAC-SHA-256 in Vitis HLS 2025.2: latency fell from 880 to 426 cycles (2.22× faster execution) while LUTs rose from 8,119 to 19,256. About 20% of first-attempt LLM code needed fixes, and the model "repeatedly broke pragma interaction rules," such as placing `PIPELINE` and `DATAFLOW` at the same hierarchy level ([AMD](https://www.amd.com/en/developer/resources/technical-articles/2026/llm-aided-hls-dataflow-optimization-a-sha-256.html)). The work came from an FPGA design competition's LLM-aided Vitis HLS track. This run found no shipping vendor HLS tool with a built-in agent described in a primary source.
- **Small trained models are competitive on QoR.** HLS-Seek's 7B model beats GPT-5.1 on lowest latency for more kernels (16 vs 9 of 30) while trailing slightly on pass@1 ([arXiv 2605.13536](https://arxiv.org/html/2605.13536v1)).
- **Focus has shifted to checking.** The November 2026 papers (FPGA-GEN, FIPS-to-FPGA) spend most of their length on what their evidence does and does not prove, which is where the L3 level of the autonomy scale sits.

---

## ***Trade-offs & Open Problems***

---

*The open problems are the same ones human HLS designers have, made sharper: feedback is slow and coarse, correctness is checked by tests, and the numbers being optimized are estimates.*

- **Compiles, synthesizes, fast: three different bars.** Bench4HLS's 97.65% → 71.76% drop from compilation to synthesis, and the persistent PPA gap to references, show that most remaining difficulty is in hardware knowledge, not C++ ([arXiv 2601.19941](https://arxiv.org/html/2601.19941)). The AMD case suggests pragma interaction rules are "underrepresented in LLM training data" and proposes retrieval from an HLS knowledge base, as HLSPilot already did.
- **Feedback is expensive.** Each tool run costs minutes to hours, so agents trade tokens for tool calls (IBM: median 5.82M tokens per run) and trainers use proxies (HLS-Seek). The same tension appears in [[LLM-Written Kernels]], where GPU profiling is cheap by comparison.
- **Report estimates vs silicon.** Optimizing HLS-reported latency and area can mislead where reports disagree with downstream synthesis (IBM's PRESENT, r = 0.277) ([arXiv 2603.25719](https://arxiv.org/pdf/2603.25719)). Few studies go to place and route, and almost none to a board.
- **Tests are not equivalence.** Every system here checks behavior on finite inputs. Bounds chosen during conversion (stack depths, buffer sizes) are exactly where untested inputs break circuits. Mutation testing and formal checks expose this ([arXiv 2611.25339](https://arxiv.org/html/2611.25339)); C-to-RTL equivalence for agent output is still a research goal.
- **Comparisons across papers are weak.** Task sets, budgets, tools (Vitis 2022.1 to 2025.2, Catapult, Merlin), targets and endpoints all differ; FPGA-GEN's authors explicitly warn that cross-paper numbers "are not a controlled ranking" ([arXiv 2611.25351](https://arxiv.org/html/2611.25351v1)). Several papers also report inconsistent headline numbers between abstract and body (IBM's 7.07× vs 8.27×).
- **HLS vs direct RTL.** The case for HLS as the agent's layer rests on fast simulation and an executable reference ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)). No paper read in this run compares an HLS agent and a direct-Verilog agent on the same tasks and PPA endpoints; [[LLM-Generated RTL]] covers the direct route and the one weak head-to-head found so far (ChatGPT-4o Verilog against Vitis HLS with pipelining turned off).
- **Interfaces and systems.** Vitis HLS's AXI-only interfaces force hand-written adapters for frameworks such as LiteX ([arXiv 2602.01401](https://arxiv.org/html/2602.01401)); L4 "domain architect" work needs agents that write that glue and test it on full workloads.
- **Beyond static HLS.** Every system here targets statically scheduled tools. Whether agents can tune [[Dynamically Scheduled HLS and Elastic Circuits|dynamically scheduled]] circuits, or coarse-grained arrays (planned [[CGRA Compilation]] note), is untested.

---

## ***Resources***

---

*Primary papers first, grouped by job; the AMD article is the one vendor-published case study found.*

**Position and benchmarks**
- [Zhang, Kim, Zhang and Srinath, "From Pragmas to Partners: A Symbiotic Evolution of Agentic High-Level Synthesis" (arXiv 2602.01401)](https://arxiv.org/html/2602.01401) — the L0 to L5 scale and the case for HLS.
- [Khan, Azar and Kamali, "Bench4HLS" (arXiv 2601.19941)](https://arxiv.org/html/2601.19941) — 170 tasks scored through place and route.
- [Abi-Karam and Hao, "HLS-Eval" (arXiv 2504.12268)](https://arxiv.org/pdf/2504.12268) — benchmark, framework and code at github.com/stefanpie/hls-eval.
- [Abi-Karam and Hao, "Benchmarking Agentic HLS Design Tasks With HLS-Eval" (arXiv 2609.09526)](https://arxiv.org/pdf/2609.09526).

**Conversion**
- [Collini, Garg and Karri, "C2HLSC" (arXiv 2412.00214; ACM TODAES)](https://arxiv.org/html/2412.00214v2).
- [Zhao et al., "Evidence-Driven LLM Agent for C-to-Synthesizable-C Conversion and Verification" (arXiv 2606.28409)](https://arxiv.org/pdf/2606.28409).
- [Hu et al., "FPGA-GEN: Target-Aware RTL Generation via HLS" (arXiv 2611.25351)](https://arxiv.org/html/2611.25351v1).
- [Xiong, Liu, Li and Li, "HLSPilot" (arXiv 2408.06810)](https://arxiv.org/html/2408.06810v1).

**Search and optimization**
- [Wang et al., "LLM-DSE: Searching Accelerator Parameters with LLM Agents" (arXiv 2505.12188)](https://arxiv.org/pdf/2505.12188v3).
- [Xu et al., "Structure-augmented LLMs for High-Level Synthesis Pragma Optimization" (PRISM, MLCAD 2026; arXiv 2609.38601)](https://arxiv.org/pdf/2609.38601).
- [Bhandwaldar, Choudhury, Puri and Srivastava, "Agent Factories for High Level Synthesis" (arXiv 2603.25719)](https://arxiv.org/pdf/2603.25719).
- [Collini, Hennessee, Karri and Garg, "Can Reasoning Models Reason about Hardware? An Agentic HLS Perspective" (arXiv 2503.12721)](https://arxiv.org/pdf/2503.12721).
- [Zou et al., "HLS-Seek" (arXiv 2605.13536)](https://arxiv.org/html/2605.13536v1).
- [Chen, Lavagno, Zhou and Lu, "LLM-Aided HLS Dataflow Optimization: a SHA-256 Case Study" (AMD, April 2026)](https://www.amd.com/en/developer/resources/technical-articles/2026/llm-aided-hls-dataflow-optimization-a-sha-256.html).

**Checking**
- [Park et al., "From FIPS to FPGA with LLM Agents: Measuring What Tests and Reviews Miss in Post-Quantum Cryptographic Hardware" (arXiv 2611.25339)](https://arxiv.org/html/2611.25339).

**Background (pre-LLM)**
- [Sohrabizadeh, Yu, Gao and Cong, "AutoDSE: Enabling Software Programmers to Design Efficient FPGA Accelerators" (arXiv 2009.14381)](https://arxiv.org/pdf/2009.14381).
- [Sohrabizadeh, Bai, Sun and Cong, "Enabling Automated FPGA Accelerator Optimization Using Graph Neural Networks" (GNN-DSE, arXiv 2111.08848)](https://arxiv.org/pdf/2111.08848).
- [AMD Vitis HLS User Guide (UG1399), Unsupported C/C++ Constructs](https://docs.amd.com/r/en-US/ug1399-vitis-hls/Unsupported-C/C-Constructs).

---

## ***Related Notes***

---

*The HLS background, the sibling work on LLM-written GPU code, and the verification and reward-design notes that decide how far any of these results can be trusted.*

- [[High-Level Synthesis from Functional Languages]] — Static HLS, SDC scheduling and the C++ HLS tools these agents drive.
- [[Dynamically Scheduled HLS and Elastic Circuits]] — The other active HLS research front, so far untouched by LLM agents.
- [[Verified High-Level Synthesis]] — Formal C-to-RTL guarantees, the missing piece for L3 (planned note).
- [[CGRA Compilation]] — Mapping loops onto coarse-grained arrays (planned note).
- [[HLS Design Space Exploration]] — AutoDSE, GNN-DSE, HARP and pragma search before LLMs (planned note).
- [[LLM-Generated RTL]] — LLMs writing Verilog directly, the alternative to the HLS layer: benchmarks, formal checking and agent harnesses.
- [[LLM-Written Kernels]] — The GPU counterpart: KernelBench, fast_p and reward hacking in kernel generation.
- [[ML-Guided Optimization]] — Learned cost models and search in software compilers, the lineage of GNN-DSE.
- [[Program Synthesis]] — Generating programs against a specification, which HLS agents do with testbenches.
- [[Reward Hacking in Code Benchmarks]] — Why testbench integrity checks matter.
- [[Translation Validation]] — Checking each compiler run, the software analogue of co-simulation against the C.
- [[Compiler Testing and Fuzzing]] — Mutation and differential testing ideas behind the FIPS-to-FPGA study.
- [[Loop Optimizations]] — Unrolling, tiling and pipelining, the transformations HLS pragmas request.
- [[Instruction Scheduling]] — Modulo scheduling, which `PIPELINE` invokes.
- [[Closure Conversion and Defunctionalization]] — Making control explicit, as recursion-to-stack conversion does.
- [[Coding Agents]] — The general agent harnesses (Claude Code, mini-swe-agent) these systems build on.
- [[LLM Evaluation and Benchmarks]] — pass@k and benchmark saturation in general.
- [[RL for Reasoning]] — GRPO and verifier-based rewards, used by HLS-Seek.
- [[Logic Equivalence Checking]] — Gate-level and sequential equivalence, and why C++-to-RTL needs transaction-level checking instead.
- [[Logic Synthesis with And-Inverter Graphs]] — What ABC does to the RTL after HLS, and the AIG and LUT counts used as area yardsticks.
