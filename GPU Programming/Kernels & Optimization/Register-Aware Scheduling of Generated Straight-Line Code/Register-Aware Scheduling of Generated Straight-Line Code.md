---
tags:
  - gpu-programming
  - kernels-optimization
  - registers
  - register-pressure
  - instruction-scheduling
  - rematerialization
  - code-generation
  - compilers
  - chemical-kinetics
aliases:
  - Live-Range Shortening in Generated Kernels
  - Min-Register Scheduling for GPU Code Generators
  - Scheduling Generated Code for Register Pressure
status: complete
sources:
  - https://arxiv.org/html/2411.02640v2
  - https://imap.fftw.org/pldi99.pdf
  - https://doi.org/10.1145/301618.301661
  - https://arxiv.org/pdf/2406.14920
  - https://arxiv.org/pdf/2605.30583
  - https://www.doi.org/10.1137/0204020
  - https://pages.cs.wisc.edu/~fischer/cs701/lectures/Lecture05.pdf
  - https://par.nsf.gov/servlets/purl/10379551
  - https://par.nsf.gov/servlets/purl/10504318
  - https://arxiv.org/pdf/2303.06855
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AMDGPU/GCNSchedStrategy.h
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Live Values and the Register Budget|Live Values and the Register Budget]]
    - [[#Order Changes the Peak - A Tiny Example|Order Changes the Peak - A Tiny Example]]
    - [[#Why Optimal Ordering Is Hard|Why Optimal Ordering Is Hard]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Who Schedules What - Generator, LLVM, ptxas|Who Schedules What - Generator, LLVM, ptxas]]
    - [[#Technique 1 - Stream Results Out As Soon As They Exist|Technique 1 - Stream Results Out As Soon As They Exist]]
    - [[#Technique 2 - Reuse by Adjacency, Not by Storage|Technique 2 - Reuse by Adjacency, Not by Storage]]
    - [[#Technique 3 - Rematerialize or Reload Instead of Keeping|Technique 3 - Rematerialize or Reload Instead of Keeping]]
    - [[#Technique 4 - Raise the CSE Threshold|Technique 4 - Raise the CSE Threshold]]
    - [[#Technique 5 - Split the Kernel|Technique 5 - Split the Kernel]]
    - [[#Technique 6 - Cap Registers and Accept Some Spills|Technique 6 - Cap Registers and Accept Some Spills]]
    - [[#Worked Example - A 325-Reaction Toy Mechanism|Worked Example - A 325-Reaction Toy Mechanism]]
    - [[#What the Compiler Does With Your Order|What the Compiler Does With Your Order]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Code generators for chemistry, quantum-chemistry integrals, FFTs and symbolic solvers emit thousands of lines of straight-line arithmetic. On a GPU the limit is rarely the arithmetic: it is how many values must be alive at once, because a thread has at most 255 registers and everything beyond that spills to slow local memory. The order in which the generator emits statements decides that peak, and the compiler does not always fix a bad order.*

- **The budget.** A CUDA thread gets at most 255 32-bit registers, about **127 doubles** ([[Register Pressure and Spilling]]). KinetiX's unrolled GRI-Mech 3.0 rate kernel keeps **178** doubles live and spills **404 bytes** even at 255 registers; its ethanol kernel needs **401** doubles and spills **2,288 bytes** ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **Order matters more than operation count.** The same sum of eight products needs 10, 6 or 4 live values depending only on order ([[#Order Changes the Peak - A Tiny Example|example]]). In a 325-reaction toy mechanism, computing all rates first peaks at **341** live doubles, scattering each rate into species as soon as it exists peaks at **108**, and re-reading inputs at use drops it to **56** ([[#Worked Example - A 325-Reaction Toy Mechanism|worked below]], a simulation).
- **Six levers**, in rough order of preference: stream results out early, reuse by putting related work next to each other, rematerialize or reload instead of keeping, store fewer common subexpressions, split the kernel, and cap registers.
- **Finding the best order is NP-complete** for code with shared subexpressions ([Sethi 1975](https://www.doi.org/10.1137/0204020)), so generators use heuristics: FFTW's recursive halving (1999), KinetiX's adjacency trick (2024), Caspar's greedy topological sort (May 2026).
- **The compiler may undo you.** FFTW found a C compiler's first scheduling pass undid its schedule; turning that pass off made code "between 50% and 100% faster" ([Frigo, PLDI 1999](https://imap.fftw.org/pldi99.pdf)). On NVIDIA, the final order and allocation are made by `ptxas`, whose scheduler is not documented; upstream LLVM's NVPTX backend keeps source order by default ([NVPTXISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp)).

## ***The Problem***
---
*Generated code is long, branch-free and full of shared intermediate values. A CPU spills a few values to a fast, cached stack; a GPU thread that spills sends every extra value to local memory, which lives in device memory, and every resident thread competes for the same caches.*

A chemistry generator turns a reaction mechanism into a function that computes each reaction's rate and adds it into the production rate of each species it touches ([[Chemical Kinetics Code Generation for GPUs]]). A quantum-chemistry generator turns integral recurrences into tens of thousands of equations ([Wang et al., 2024](https://arxiv.org/pdf/2406.14920)). An FFT generator unrolls a whole transform into a codelet of hundreds of operations ([Frigo 1999](https://imap.fftw.org/pldi99.pdf)). A symbolic-solver generator turns residuals and Jacobians into CUDA ([Caspar, 2026](https://arxiv.org/pdf/2605.30583)).

All four produce the same shape of code: one long basic block, no loops, no branches, every value a named scalar. That is good for the compiler (everything is constant-folded and visible) and bad for registers, because:

- **Every intermediate is a candidate for a register.** A loop reuses one register per iteration; an unrolled body has a fresh name for every value.
- **Reuse lengthens lives.** A common subexpression used at statement 10 and statement 9,000 must stay alive in between.
- **The GPU cost of running out is steep.** Spills go to local memory, which is cached in L1 and L2 but backed by device memory, and with thousands of threads per SM the caches thrash ([[Register Pressure and Spilling]], [[GPU Memory Hierarchy]]). KinetiX says it plainly: the register pressure "should remain low so that global memory access is avoided" ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **And registers set occupancy.** More registers per thread means fewer resident warps to hide latency ([[Occupancy and Latency Hiding]]). Even without spills, a 255-register kernel runs at most 8 warps on an SM that can hold 64.

So the generator faces a scheduling problem the CPU world mostly leaves to the compiler: in what order should these statements run so that the fewest values are alive at once, without throwing away the reuse that made the code cheap?

## ***Foundations***
---
*Three ideas carry the topic: what "live" means and how big the register budget is, why order changes the peak even when the work is identical, and why the best order cannot be computed exactly for large code.*

### Live Values and the Register Budget

A value is **live** from the instruction that creates it to its last use. **Register pressure** at a point is the number of live values there; the kernel's need is the peak over all points ([[Register Allocation]]).

For FP64 code, each double takes two 32-bit registers. With the per-thread cap of 255 registers:

$$
D_{\max} = \left\lfloor \frac{255}{2} \right\rfloor = 127 \text{ doubles}
$$

*In words: a thread can hold about 127 doubles, minus whatever addresses, indices and loop counters it also needs.*

Registers per thread also set how many warps fit on an SM with a 65,536-entry register file:

$$
W = \min\left(64,\ \left\lfloor \frac{65{,}536}{32 \cdot R} \right\rfloor\right)
$$

*In words: each warp needs 32 × R registers, and the SM fits as many warps as the register file allows, up to its 64-warp limit (allocation granularity ignored).*

| Registers per thread $R$ | Warps per SM $W$ | Occupancy |
|---|---|---|
| 64 | 32 | 50% |
| 128 | 16 | 25% |
| 255 | 8 | 12.5% |

*Worked example: KinetiX's H2 kernel keeps "up to 46 double precision variables" live, "requiring 92 32-bit registers" ([KinetiX](https://arxiv.org/html/2411.02640v2)). At 92 registers, $\lfloor 65{,}536 / (32 \cdot 92) \rfloor = 22$ warps fit, about 34% occupancy. GRI-Mech 3.0's 178 live doubles would need 356 registers, which no thread can have, so it runs at the 255 cap with 8 warps and spills the rest.*

### Order Changes the Peak - A Tiny Example

Take $y = \sum_{i=0}^{7} x_i y_i$, eight loads of $x$, eight of $y$, eight products, seven adds. Three orders, same 15 arithmetic operations, counted with a small live-range simulator (this note's):

| Order | What it does | Peak live values |
|---|---|---|
| Products first, then a pairwise tree | All eight $p_i = x_i y_i$, then add pairs | 10 |
| Depth-first pairwise tree | Finish each subtree before starting the next | 6 |
| Running sum | $acc \leftarrow acc + x_i y_i$, one term at a time | 4 |

*Reading it: products-first holds all eight products at once. The depth-first tree holds one partial sum per tree level, about $\log_2 8 + 1$ values plus the operands being loaded. The running sum holds one accumulator, but its adds form a chain of seven dependent steps, so it has the least parallelism.*

That last point is the whole tension in one line: the order with the fewest live values is often the one with the least instruction-level parallelism. A good schedule sits between them.

For expression **trees** (no value used twice) the optimum is classical: the Sethi-Ullman algorithm labels each node with the registers it needs and evaluates the more demanding subtree first. Its label for an operator node is "if ERN(Left) = ERN(Right)" then "ERN(Left) + 1", "else Max(ERN(Left), ERN(Right))", and it "minimizes register usage, without regard to code scheduling" ([Fischer, CS 701 lecture](https://pages.cs.wisc.edu/~fischer/cs701/lectures/Lecture05.pdf)).

### Why Optimal Ordering Is Hard

Generated code is not a tree: CSE turns it into a **DAG**, where one value feeds many uses. Once values "may be shared and reused, optimal code generation becomes NP-Complete" ([Fischer lecture](https://pages.cs.wisc.edu/~fischer/cs701/lectures/Lecture05.pdf), citing [Sethi, SIAM J. Computing 1975](https://www.doi.org/10.1137/0204020)). Intel's 2023 study restates it for GPU basic blocks: "The min-reg scheduling for DAG is NP-complete" ([Chen, 2023](https://arxiv.org/pdf/2303.06855)), and Shobaki et al. note that "Optimizing either ILP or RP alone is NP-hard" ([CC '22](https://par.nsf.gov/servlets/purl/10379551)).

Exact solvers do exist, but they scale to hundreds of instructions, not the tens of thousands a chemistry or integral generator emits. Chen's CP-SAT runs used DAGs of "about 90 nodes" on average (48 to 511) with a two-hour limit per case ([Chen](https://arxiv.org/pdf/2303.06855)). So generators rely on structure they know about (which reactions touch which species, which integrals share recurrences) and on simple heuristics.

## ***How We Got Here***
---
*The idea is old; GPUs made it urgent again because their spill cost is so much higher than a CPU's and because domain generators now emit far more code than hand-written kernels ever did.*

| Year | Event | Why it mattered |
|---|---|---|
| 1970s | Sethi-Ullman labeling for trees; Sethi proves the DAG case NP-complete (1975) | Set the theory: trees are easy, shared values are hard ([Sethi 1975](https://www.doi.org/10.1137/0204020)) |
| 1999 | FFTW's `genfft` schedules codelets by recursive halving | A generator taking responsibility for register pressure; "provably minimizes the asymptotic number of register spills, no matter how many registers the target machine has" for power-of-two sizes ([Frigo, PLDI 1999](https://imap.fftw.org/pldi99.pdf)) |
| 2012 | LLVM `MachineScheduler`, pre-RA and pressure-aware | Register pressure ranks ahead of latency in LLVM's generic strategy ([[Instruction Scheduling]]) |
| 2022 | Shobaki et al., graph transformations for pressure-aware scheduling, tested on AMD GPUs | Two-pass exact scheduling: pressure first, ILP second; 8% geometric-mean speedup on AMD GPUs ([CC '22](https://par.nsf.gov/servlets/purl/10379551)) |
| 2023 | Intel IGC min-reg scheduling prepass | Production GPU compiler with a pressure-minimizing prepass and fallback to the original order ([Chen](https://arxiv.org/pdf/2303.06855)) |
| 2024 | Ant-colony scheduling run on the GPU (CGO) | Exact-ish search cheap enough to use: up to 74% faster rocPRIM kernels ([CGO 2024](https://par.nsf.gov/servlets/purl/10504318)) |
| 2024 | KinetiX GPU chemistry generator | Explicit goal "to minimize the number of live variables within GPU execution" ([KinetiX](https://arxiv.org/html/2411.02640v2)) |
| 2024 | TeraChem f-orbital integrals | Splits generated kernels per output element and caps equations per kernel ([Wang et al.](https://arxiv.org/pdf/2406.14920)) |
| May 2026 | Caspar, symbolic expressions to CUDA | A greedy topological ordering "to reduce register requirements" in generated solver kernels ([Caspar](https://arxiv.org/pdf/2605.30583)) |

## ***How It Works***
---
*A generator controls the order and grouping of statements; LLVM and the assembler control the final schedule and registers. The techniques below are what generators actually do, followed by a worked example and the catch: what the compiler does with the order it is given.*

### Who Schedules What - Generator, LLVM, ptxas

```mermaid
flowchart LR
    G["Generator<br/>order, grouping,<br/>CSE threshold, splits"] --> C["CUDA C++<br/>straight-line source"]
    C --> L["LLVM / NVVM<br/>optimizations;<br/>NVPTX keeps source order<br/>by default"]
    L --> P["PTX<br/>unlimited virtual<br/>registers"]
    P --> X["ptxas<br/>scheduling and<br/>register allocation<br/>cap from launch bounds"]
    X --> S["SASS<br/>+ spill report<br/>(-Xptxas -v)"]
    S -. "too many spills" .-> G
```

*Reading it: the generator decides the order it emits; LLVM may reorder during optimization; the PTX it emits has as many registers as it likes; `ptxas` makes the final schedule and fits it into at most 255 registers. The spill report closes the loop back to the generator.*

Two facts from upstream LLVM (checked on `main`, December 2026):

- **NVPTX keeps source order.** The NVPTX backend's SelectionDAG scheduler defaults to `Sched::Source`, with `Sched::RegPressure` only behind the `nvptx-sched4reg` option ("schedule for register pressure", default false) ([NVPTXISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp), [NVPTXOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXOptions.td)).
- **NVPTX runs a machine scheduler but no real allocator.** Its `addOptimizedRegAlloc` adds the pre-RA `MachineScheduler` but no register-allocation pass, because PTX registers are virtual ([NVPTXTargetMachine.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp), [[PTX and SASS]]).

NVIDIA's own `nvcc` uses its NVVM front end, and NVIDIA's documentation does not describe how `ptxas` schedules or allocates. In practice that means a generator's order is a strong hint, not a contract.

### Technique 1 - Stream Results Out As Soon As They Exist

The biggest single lever. If a value is computed only to be added into an accumulator, add it immediately so it dies.

```cpp
// A: rates first (CPU-friendly, vectorizable, GPU-hostile)
double q0 = kf0 * c[H2]  * c[O];      // reaction 0 rate
double q1 = kf1 * c[O2]  * c[H];      // reaction 1 rate
double q2 = kf2 * c[OH]  * c[H2];     // ... 325 of these, all live
wdot[H2] = -q0 - q2;                  // accumulate at the end
wdot[O]  = -q0 + q1;

// B: scatter as you go (GPU-friendly)
double q;
q = kf0 * c[H2] * c[O];   wdot_H2 -= q; wdot_O += -q;  // q dies here
q = kf1 * c[O2] * c[H];   wdot_O  += q;                // reuse the name
q = kf2 * c[OH] * c[H2];  wdot_H2 -= q;
```

- In **A**, every `q` is created early and read only at the end, so all reaction rates are live at once. For 325 reactions that is 325 doubles before counting anything else.
- In **B**, each rate is added into the species it touches right away. After its last `+=` it is dead and its register is free. The live set is now the concentrations, the species accumulators (`wdot_*`) and one rate at a time.
- The `wdot_*` scalars are still live from their first touch to the final store, so B's floor is roughly "inputs plus outputs".

This is what KinetiX means when it says "the progress rates of each reaction is computed separately" on the GPU, and that grouping forward rate constants "requires storing many intermediate values, which can significantly increase register pressure" ([KinetiX](https://arxiv.org/html/2411.02640v2)).

### Technique 2 - Reuse by Adjacency, Not by Storage

Reuse is still worth having; the trick is to make the reuse distance short. KinetiX's GPU path reorders reactions so that those with the same β and $E_a$ sit next to each other, so that "the k_f from reaction 2 is reused in reaction 1177, which is computed immediately afterwards." The reused value lives for one statement instead of across the whole kernel ([KinetiX](https://arxiv.org/html/2411.02640v2)).

The payoff is that the GPU loses none of the CPU's savings. On the ethanol mechanism (129 species, 1,231 reactions) the CPU code evaluates "only 650 of the 1268 exponential functions". The GPU code gets to 914 with the cheap cases (trivial exponents), then "further reduces the exponential evaluations by 264" through adjacency, which is also 650 ([KinetiX](https://arxiv.org/html/2411.02640v2)). Same arithmetic, no stored table of rate constants.

The general recipe: cluster consumers of a shared value next to its producer. When the sharing structure is a known key (equal parameters, the same species pair, the same integral class), sort by that key.

### Technique 3 - Rematerialize or Reload Instead of Keeping

**Rematerialization** recomputes a value at its use instead of keeping it live ([[Register Allocation]]). It pays when the value is cheap: constants, address arithmetic, $1/T$ from $T$. AMD's production LLVM scheduler has a stage for exactly this: `PreRARematStage` "attempts to reduce function spilling or, if there is no spilling, to increase function occupancy by one ... by sinking rematerializable instructions to their use", rematerializing "as few registers as possible" ([GCNSchedStrategy.h](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AMDGPU/GCNSchedStrategy.h)).

A generator can do a coarser version itself: **reload inputs at use**. A concentration read once at the top and used by 40 reactions is live for the whole kernel. Read it from the input array at each use and it is live for one statement. That load goes through L1 just like a spill reload would, but it needs no store and no local-memory slot, and the input is usually already cached. (This is this note's reasoning, measured only in the toy below.)

### Technique 4 - Raise the CSE Threshold

Common subexpression elimination trades arithmetic for storage: one stored product used three times saves two multiplies and costs one live value. On a GPU thread the storage is the scarce side ([[Classic Optimizations]]).

TeraChem's integral generator measured this directly by varying how many intermediates it kept. On an A100 the nuclear-attraction DF and FF kernels used "up all registers", and the run-time curves showed "a shallow local minimum": "In such cases, fewer intermediates and more repeated computation is more time efficient." On an RTX 4090 the same kernels kept getting faster as the operation count fell, so the best setting depended on the GPU ([Wang et al., 2024](https://arxiv.org/pdf/2406.14920)). The chemistry generators expose the same choice as user knobs, such as CEPTR's GPU output format that inlines intermediates instead of storing them ([[Chemical Kinetics Code Generation for GPUs]]).

CSE can also help registers when it is done the right way. Caspar "eliminates partial subexpressions from commutative function calls such as sums and products"; on its example sum, `nvcc` brought the original kernel "from 7 to 6 FADD instructions" while Caspar's version "compiles to exactly 4 FADD instructions" ([Caspar](https://arxiv.org/pdf/2605.30583)). Fewer operations and fewer temporaries can go together; it is long-distance reuse that costs.

### Technique 5 - Split the Kernel

When no order fits, cut the work into kernels whose live sets fit, and pass results through global memory. TeraChem's f-orbital code does this: "We split each output element into a separate kernel function", 100 kernels for one FF-type output, "limiting the number of equations for each kernel to at most 4000" as a rough guide on an RTX 4090, because "This splitting decreases the register requirements and thus register spills for each of the kernels", at the cost of "increasing the number of floating point operations" ([Wang et al., 2024](https://arxiv.org/pdf/2406.14920)).

For chemistry the natural cut is by reaction groups: one kernel computes rates for a block of reactions and adds them into species production rates in global memory, the next takes the next block. That swaps register spills for planned global traffic and extra launches ([[Kernel Launch Internals and Launch Overhead]]); it is the opposite move to [[Kernel Fusion]] and [[Megakernels]]. A split also helps code size, since one giant kernel can outgrow the instruction cache ([[Instruction Cache and Code Size on GPUs]]). TeraChem adds a practical warning: "It is difficult to suggest well-defined criteria for kernel splitting", because the best split depends on the GPU's registers and caches ([Wang et al.](https://arxiv.org/pdf/2406.14920)).

### Technique 6 - Cap Registers and Accept Some Spills

`__launch_bounds__`, `__maxnreg__` and `-maxrregcount` make `ptxas` fit a register cap, spilling what does not fit ([[Register Pressure and Spilling]]). For one-cell-per-thread chemistry with millions of cells, a lower cap buys occupancy, and some spills to L1 may be cheaper than running 8 warps per SM. The cap does not change the generator's order; it changes how much of a bad order `ptxas` must spill. Use it after techniques 1 to 4, and measure both ways.

### Worked Example - A 325-Reaction Toy Mechanism

To see the size of these effects, this note simulated a random toy mechanism with GRI-Mech 3.0's size: 53 species and 325 reactions, each reaction reading two species concentrations and adding into three species' production rates. A live-range counter measured the peak live values for three emission orders. This is a simulation of straight-line order only, not GRI-Mech itself and not compiled code.

| Order | Peak live doubles | vs ≈127-double budget |
|---|---|---|
| All rates first, then accumulate (A above) | 341 | 214 over, ≈1.7 KB to spill |
| Scatter each rate as you go (B above), concentrations loaded once | 108 | fits, 19 to spare |
| Scatter as you go, concentrations reloaded at each use | 56 | fits with room for temporaries |

```mermaid
xychart-beta
    title "Peak live doubles, 325-reaction toy (simulation)"
    x-axis ["Rates first", "Scatter", "Scatter + reload"]
    y-axis "Live doubles" 0 --> 360
    bar [341, 108, 56]
    line [127, 127, 127]
```

*Reading it: the bars are the three orders; the line is the 127-double register budget. Only the emission order changed; every order does the same 325 rate products and the same additions.*

*Reading the numbers against the real thing: the streamed order's floor is 53 concentrations plus 53 accumulators plus a couple of temporaries. KinetiX's measured 178 live doubles for GRI-Mech 3.0 sit above that floor because real kernels also carry temperatures, thermodynamic values per species, third-body sums and falloff terms ([KinetiX](https://arxiv.org/html/2411.02640v2)). The toy says which lever is big (streaming), not what a real mechanism will need.*

### What the Compiler Does With Your Order

The generator's order is only an input. Three things can happen to it:

1. **It survives.** Upstream LLVM's NVPTX backend schedules SelectionDAGs in source order by default ([NVPTXISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp)), and a well-ordered straight-line kernel often compiles close to its emitted order.
2. **It is improved.** Pressure-aware schedulers can do better than a naive generator. AMD's LLVM scheduler runs stages in turn: an occupancy-first schedule ("maximize kernel occupancy"), reschedules for high-pressure regions, the rematerialization stage, an ILP schedule ("maximize ILP for a single wave"), and, on `main` in December 2026, a `LiveIntervalRPStage` that "estimates register pressure accounting for live interval interference" ([GCNSchedStrategy.h](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AMDGPU/GCNSchedStrategy.h)).
3. **It is undone.** A latency-oriented pass hoists loads and stretches lives. FFTW's paper reports a C compiler whose first scheduling pass did this; with it turned off, "the compiled code is between 50% and 100% faster and about half the size", which the paper puts down to spills ([Frigo 1999](https://imap.fftw.org/pldi99.pdf)).

Since `ptxas` is a black box, the only reliable check is the output: the spill line from `-Xptxas -v` (or `--resource-usage`), local-memory traffic in Nsight Compute, and the SASS itself ([[Profiling with Nsight Compute and Nsight Systems]], [[PTX and SASS]]).

## ***Where It Is Now***
---
*As of December 2026: production GPU compilers schedule for register pressure first, research has made near-exact scheduling affordable on AMD, and domain generators still do most of the work themselves with simple ordering rules.*

- **AMD (LLVM, December 2026).** The AMDGPU scheduler on `main` has eight stage IDs: `OccInitialSchedule`, `RewriteMFMAForm`, `UnclusteredHighRPReschedule`, `ClusteredLowOccupancyReschedule`, `PreRARematerialize`, `ILPInitialSchedule`, `MemoryClauseInitialSchedule` and `LiveIntervalRPReschedule` ([GCNSchedStrategy.h](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AMDGPU/GCNSchedStrategy.h)). Occupancy comes first; ILP is a later, opt-in goal.
- **NVIDIA.** Upstream NVPTX keeps source order unless `nvptx-sched4reg` is set; `ptxas` does the final scheduling and allocation and does not document how ([NVPTXOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXOptions.td)). Generators targeting NVIDIA should treat their order as the main thing they control.
- **Research schedulers.** Ant-colony search mapped "each ant to a GPU thread" runs "up to 27 times faster than sequential ACO-based scheduling on the CPU", improves compiled rocPRIM benchmarks by up to 74% (13.2% geometric mean) over AMD's production scheduler, and cut total compile time by 21% versus sequential ACO ([Shobaki et al., CGO 2024](https://par.nsf.gov/servlets/purl/10504318)). Intel's IGC heuristic min-reg prepass lands about 17% above optimal on average, with "near 6% cases" 50% worse, and falls back to the original order when it raises pressure ([Chen](https://arxiv.org/pdf/2303.06855)).
- **Generators.** KinetiX (H100, MI250X; 2024) minimizes live variables by streaming and adjacency ([KinetiX](https://arxiv.org/html/2411.02640v2)). TeraChem splits integral kernels and tunes intermediates per GPU (2024) ([Wang et al.](https://arxiv.org/pdf/2406.14920)). Caspar (May 2026, part of SymForce) sorts calls greedily, favouring calls that free registers or use values already loaded, and reports bundle-adjustment solves "5 to 20 times faster than the best alternative" on an RTX 4090; it gives operation counts, not register counts ([Caspar](https://arxiv.org/pdf/2605.30583)).
- **What is missing.** No published GPU generator in this note's sources feeds `ptxas` spill counts back to choose its own order, CSE threshold or split points automatically; each tunes by hand or by rules.

## ***Trade-offs & Open Problems***
---
*Every lever here trades registers for something else: parallelism, arithmetic, memory traffic, launches or compile time. The right balance moves with the GPU.*

- **Fewer live values vs less parallelism.** The running-sum order is the most frugal and the most serial. Schedulers handle this with two passes, pressure first and ILP second ([CC '22](https://par.nsf.gov/servlets/purl/10379551)); generators usually just stream and let `ptxas` find ILP across independent reactions.
- **Recompute vs store.** TeraChem's best intermediate count differed between A100 and RTX 4090 ([Wang et al.](https://arxiv.org/pdf/2406.14920)). A generator tuned on one GPU can be wrong on the next.
- **Split vs fuse.** Splitting removes spills but adds launches and global round trips, and "It is difficult to suggest well-defined criteria" for where to cut ([Wang et al.](https://arxiv.org/pdf/2406.14920)). [[CUDA Graphs]] and [[Programmatic Dependent Launch]] lower the launch cost but not the traffic.
- **Generator order vs compiler order.** The generator cannot pin its schedule in CUDA C++, and `ptxas` is undocumented. FFTW's 1999 result shows how much a compiler can undo ([Frigo](https://imap.fftw.org/pldi99.pdf)).
- **Compile time and code size.** Huge straight-line kernels strain the toolchain: TeraChem's (ff|ff) kernel could not be compiled with CUDA 12.2.1 even on 2 TB memory machines, and fully expanded equations were "too long to be handled by SymPy functions or the CUDA compiler" ([Wang et al.](https://arxiv.org/pdf/2406.14920)). See also [[Instruction Cache and Code Size on GPUs]].
- **One thread per cell has a ceiling.** For mechanisms like ethanol (401 live doubles), no order may fit one thread. Spreading a cell's reactions across a warp is the next step ([[Warp-Cooperative Rate Evaluation for Large Mechanisms]]).
- **Exact scheduling at generator scale.** Exact methods handle hundreds of instructions ([Chen](https://arxiv.org/pdf/2303.06855)); generated kernels have tens of thousands. Domain structure (species, integral classes) is the only scalable guide so far.

## ***Resources***
---
*Primary sources first, then the compiler code and background.*

- [KinetiX: A performance portable code generator for chemical kinetics and transport properties (arXiv 2411.02640)](https://arxiv.org/html/2411.02640v2) — Live-variable counts, spills, streaming and adjacency reuse.
- [Frigo, A Fast Fourier Transform Compiler, PLDI 1999](https://imap.fftw.org/pldi99.pdf) ([DOI](https://doi.org/10.1145/301618.301661)) — `genfft`'s cache-oblivious schedule and the compiler that undid it.
- [Wang et al., Extending GPU-Accelerated Gaussian Integrals in TeraChem to f Type Orbitals (arXiv 2406.14920)](https://arxiv.org/pdf/2406.14920) — Kernel splitting and intermediate counts on A100 vs RTX 4090.
- [Martens et al., Caspar: CUDA Accelerator for Symbolic Programming with Adaptive Reordering (arXiv 2605.30583, May 2026)](https://arxiv.org/pdf/2605.30583) — Greedy reordering and commutative CSE in generated CUDA.
- [Sethi, Complete Register Allocation Problems, SIAM J. Computing 1975](https://www.doi.org/10.1137/0204020) — NP-completeness for shared values.
- [Fischer, CS 701 Lecture 5 (Wisconsin)](https://pages.cs.wisc.edu/~fischer/cs701/lectures/Lecture05.pdf) — Sethi-Ullman labeling and its extension.
- [Shobaki et al., Graph Transformations for Register-Pressure-Aware Instruction Scheduling, CC 2022](https://par.nsf.gov/servlets/purl/10379551) — Two-pass pressure-then-ILP scheduling on AMD GPUs.
- [Shobaki et al., Instruction Scheduling for the GPU on the GPU, CGO 2024](https://par.nsf.gov/servlets/purl/10504318) — Parallel ant-colony scheduling.
- [Chen, Optimal and Heuristic Min-Reg Scheduling Algorithms for GPU Programs (arXiv 2303.06855)](https://arxiv.org/pdf/2303.06855) — CP-SAT optimum vs IGC heuristics.
- [LLVM GCNSchedStrategy.h](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AMDGPU/GCNSchedStrategy.h) — AMDGPU scheduling stages, including rematerialization.
- [LLVM NVPTXISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp), [NVPTXOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXOptions.td), [NVPTXTargetMachine.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp) — NVPTX's source-order default and its missing allocator.

## ***Related Notes***
---
*The register notes explain the budget; the chemistry and code-size notes are where generated code meets it; the Compilers notes give the general theory.*

- [[Register Pressure and Spilling]] — The 255-register cap, local memory and the register-cap knobs.
- [[Chemical Kinetics Code Generation for GPUs]] — The generators whose output this note schedules.
- [[Batched Stiff Chemistry Integration on GPUs]] — Where the generated rate and Jacobian code runs.
- [[Block-per-Cell Implicit Integrators on GPUs]] — Giving one cell a whole block when one thread is not enough.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — Splitting reactions across a warp, with the reduction into species and the H100 occupancy arithmetic.
- [[Automatic Differentiation in GPU Scientific Kernels]] — Planned: the register cost of dual numbers vs generated Jacobians.
- [[Instruction Cache and Code Size on GPUs]] — The other cost of huge straight-line kernels.
- [[Occupancy and Latency Hiding]] — Registers per thread vs resident warps.
- [[PTX and SASS]] — Virtual PTX registers and where `ptxas` allocates them.
- [[Profiling with Nsight Compute and Nsight Systems]] — Finding spills and local-memory traffic.
- [[Kernel Fusion]] — The opposite trade to kernel splitting.
- [[Megakernels]] — One kernel for everything, and its register cost.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — Another straight-line schedule generated per problem.
- [[FFT on GPUs]] — Where generated FFT codelets run on GPUs.
- [[ROCm and HIP]] — The AMD toolchain whose LLVM scheduler is described above.
- [[Register Allocation]] — Graph coloring, spill placement and rematerialization in general.
- [[Instruction Scheduling]] — List scheduling and the pressure-vs-latency tension.
- [[Classic Optimizations]] — CSE and its storage cost.
