---
tags:
  - compilers
  - toolchains
  - microbenchmarking
  - instruction-tables
  - uops-info
  - llvm-exegesis
  - nanobench
  - performance-models
  - scheduling-models
status: complete
sources:
  - https://ar5iv.labs.arxiv.org/html/1810.04610
  - https://uops.info/background.html
  - https://uops.info/html-instr/POPCNT_R64_R64.html
  - https://ar5iv.labs.arxiv.org/html/1911.03282
  - https://researchr.org/publication/0002R20-1/bibtex
  - https://www.agner.org/optimize/
  - https://www.agner.org/optimize/instruction_tables.pdf
  - https://agner.org/forum/viewtopic.php?f=1&p=499
  - https://gmplib.org/%7Etege/x86-timing.pdf
  - https://llvm.org/docs/CommandGuide/llvm-exegesis.html
  - https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html
  - https://llvm.org/devmtg/2024-10/slides/techtalk/Hsu-RVV-Exegesis.pdf
  - https://llvm.org/devmtg/2025-10/slides/lightning_talks/meijer.pdf
  - https://ar5iv.labs.arxiv.org/html/2004.10044
  - https://arxiv.org/abs/2012.11473
  - https://api.crossref.org/works/10.1109%2FCGO53902.2022.9741289
  - https://arxiv.org/abs/2611.13978
  - https://arxiv.org/html/2611.13978
  - https://arxiv.org/pdf/2409.08108
  - https://dougallj.github.io/applecpu/firestorm.html
  - https://github.com/camel-cdr/rvv-bench
  - https://blogs.igalia.com/compilers/2025/11/22/unlocking-15-more-performance-a-case-study-in-llvm-optimization-for-risc-v/
  - https://numberworld.org/blogs/2024_8_7_zen5_avx512_teardown/
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1706148.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180122/518116.html
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Why Vendor Manuals Are Not Enough|Why Vendor Manuals Are Not Enough]]
    - [[#Who Consumes the Tables|Who Consumes the Tables]]
- [[#Foundations|Foundations]]
    - [[#Three Numbers and Their Clashing Definitions|Three Numbers and Their Clashing Definitions]]
    - [[#Latency Belongs to an Operand Pair|Latency Belongs to an Operand Pair]]
    - [[#The Two Basic Experiments|The Two Basic Experiments]]
    - [[#Port Mappings and the Bottleneck Bound|Port Mappings and the Bottleneck Bound]]
    - [[#Clocks and Counters|Clocks and Counters]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Harness: nanoBench|Anatomy of a Harness: nanoBench]]
    - [[#Worked Example: POPCNT's False Dependency|Worked Example: POPCNT's False Dependency]]
    - [[#Finding Ports with Blocking Instructions|Finding Ports with Blocking Instructions]]
    - [[#Without Per-Port Counters: PMEvo and PALMED|Without Per-Port Counters: PMEvo and PALMED]]
    - [[#Inside LLVM: llvm-exegesis|Inside LLVM: llvm-exegesis]]
    - [[#Counter-Free and Cross-ISA: WINIC|Counter-Free and Cross-ISA: WINIC]]
    - [[#Hand-Curated Tables|Hand-Curated Tables]]
    - [[#From Table to Compiler|From Table to Compiler]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every cost a compiler or a performance model assigns to an instruction (its latency, how many can run per cycle, which execution ports it uses) is a number somebody measured, because vendors publish only part of it. This note is about how those numbers are measured and where the tables live.*

- **What gets measured.** For each instruction *form* (opcode plus operand kinds, such as `ADD r64, m64`): latency per input-to-output operand pair, throughput as cycles per instruction for an independent stream, the number of micro-ops (µops), and which execution ports those µops may use.
- **How.** Two basic experiments: a *dependency chain* (each copy reads the previous result) measures latency, and an *independent stream* measures throughput. Ports are found by saturating known ports with **blocking instructions** and watching per-port counters (uops.info), or, where no per-port counters exist, by solving for a port mapping that explains many throughput measurements (PMEvo, PALMED).
- **The tools.** **uops.info** (Abel & Reineke, ASPLOS 2019) built on the **nanoBench** harness (ISPASS 2020) covers Intel from Conroe to Arrow Lake and AMD Zen+ to Zen 5. **llvm-exegesis** (Google, 2018) measures inside LLVM to check its scheduling models, now for x86-64, AArch64, PowerPC, MIPS and RISC-V including the vector extension. **WINIC** (FAU Erlangen, November 2026) measures throughput and per-operand latency without performance counters or root on x86, AArch64 and RISC-V. **Agner Fog's tables** (last updated 2025-09-20) remain the hand-curated reference.
- **Why it matters for compilers.** These measurements become the TableGen scheduling models of [[Instruction Scheduling]], the cost tables of [[Microarchitectural Performance Models]] and tuning flags. In August 2025, uops.info data was cited to drop a 2016-era POPCNT workaround for Alder Lake from LLVM; in 2025, Igalia measured every instruction of the SpacemiT X60 to build its LLVM model and got up to 16.8% on SPEC CPU 2017.
- **As of November 2026.** x86 is well measured; AArch64 and RISC-V are catching up through llvm-exegesis work, vendor optimization guides and campaigns like WINIC and rvv-bench. No tool yet infers full port mappings automatically across all three ISAs.

## ***The Problem***
---
*A modern core overlaps hundreds of instructions, and the compiler's decisions depend on knowing, per instruction, how long it takes and what hardware it competes for. Those facts are mostly undocumented, sometimes wrong in vendor manuals, and different on every core.*

### Why Vendor Manuals Are Not Enough

*Vendors publish partial tables, the tables have errors, and the most useful facts (port assignment, per-operand latency, register-dependent behaviour) are rarely documented at all.*

- **Partial coverage.** Intel's optimization manual lists latency and throughput only for "commonly-used instructions," and IACA, Intel's analyzer, dropped latency analysis in version 2.2 and lagged new cores ([uops.info paper](https://ar5iv.labs.arxiv.org/html/1810.04610)).
- **Errors.** Google's 2018 llvm-exegesis RFC opened with "vendors usually release only partial (and sometimes incorrect) information" ([RFC](https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html)). FAU Erlangen's 2024 study of Grace, Sapphire Rapids and Genoa found backend documentation "often is incomplete or insufficient to build a useful performance model" ([Laukemann et al.](https://arxiv.org/pdf/2409.08108)).
- **Hidden behaviour.** The same opcode can behave differently depending on which registers it uses. The RFC found `shld rax, rax, 0x1` takes one cycle on ports 0 and 6, while `shld rbx, rax, 0x1` takes three cycles on port 1, which its authors believed had not been described before ([RFC](https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html)). Zeroing idioms like `xor eax, eax` are the famous case: the hardware recognises them and breaks the dependency.
- **Every core is new.** A table for Skylake says little about Zen 5 or Neoverse V2, and the most interesting cores (Apple's, new RISC-V parts) come with no public table at all.

### Who Consumes the Tables

*The same few numbers feed several very different consumers, each with its own tolerance for error.*

| Consumer | What it reads | What a wrong number does |
|---|---|---|
| Machine scheduler ([[Instruction Scheduling]]) | TableGen scheduling model: latency, ports, µops | Bad orderings, stalls the scheduler thought it hid |
| Vectorizer and other IR passes ([[Vectorization]]) | `TargetTransformInfo` cost tables | Wrong vector width, unprofitable transformations |
| Static analyzers ([[Microarchitectural Performance Models]]) | llvm-mca, uiCA, OSACA databases | Wrong bottleneck diagnosis |
| Tuning flags in the backend | Per-CPU features such as "this instruction has a false dependency" | Extra instructions emitted, or a stall left in |
| Superoptimizers ([[Superoptimization]]) | Per-instruction costs | A "faster" sequence that is slower |
| Humans writing hand-tuned kernels | Agner Fog, uops.info, Dougall Johnson's pages | Wasted effort on the wrong bottleneck |

## ***Foundations***
---
*Three numbers describe an instruction to a first approximation, but each has subtleties: throughput has two incompatible definitions, latency is really a matrix over operands, and ports can only be seen indirectly.*

### Three Numbers and Their Clashing Definitions

*Latency, throughput and port usage are the standard trio, and the literature uses "throughput" for things that are inverses of each other.*

| Quantity | Meaning | Unit |
|---|---|---|
| **Latency** | Time from when an input is ready to when an output is ready; "the delay that the instruction generates in a dependency chain" ([Agner Fog](https://www.agner.org/optimize/instruction_tables.pdf)) | cycles |
| **Throughput (Intel)** | "The number of clock cycles required to wait before the issue ports are free to accept the same instruction again" | cycles per instruction |
| **Reciprocal throughput (Agner Fog, uops.info)** | Average cycles per instruction in a long series of independent copies | cycles per instruction |
| **Throughput (Granlund)** | Instructions per cycle that can be sustained; he notes Intel uses the term for the opposite ([x86-timing](https://gmplib.org/%7Etege/x86-timing.pdf)) | instructions per cycle |
| **Port usage** | Written like `3*p015+1*p23`: three µops that may each go to port 0, 1 or 5, plus one µop on port 2 or 3 ([uops.info background](https://uops.info/background.html)) | µops per port set |

The uops.info authors point out that Intel's and Fog's definitions "are not equivalent": a stream of independent copies can be slowed by the front end, the memory system, or implicit dependencies (flags, fixed registers) that make the copies not truly independent, so Fog's measured number can be higher ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)). uops.info therefore reports both a *measured* throughput and one *computed* from the port usage.

### Latency Belongs to an Operand Pair

*One latency number per instruction is a simplification that misleads whenever different inputs feed different internal µops.*

uops.info defines latency per pair: $\text{lat}(s_i, d_j)$ is the time from source $s_i$ being ready to destination $d_j$ being ready ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)). The pairs differ in practice:

- **Fused multiply-add on Neoverse V2.** Common tables give `FMADD` a latency of 4. WINIC measured 4 cycles from the two multiplicands but only 2 from the addend, so a loop that accumulates into the addend runs at 2 cycles per iteration, which a single-number model predicts as 4 ([WINIC](https://arxiv.org/html/2611.13978)).
- **Divide on Neoverse V2.** WINIC measured about 7 cycles from one operand and 14.5 from the other ([WINIC](https://arxiv.org/html/2611.13978)).
- **How common.** Across WINIC's campaigns about 40% of x86 instruction forms had differing operand latencies, 14% on Arm and 10% on RISC-V ([WINIC](https://arxiv.org/html/2611.13978)).
- **Flags and false outputs.** An instruction that writes a register without reading it should have no latency from that register's old value. When hardware waits anyway, the table shows a non-zero latency from the destination to itself: a *false dependency* (see the worked example below).

### The Two Basic Experiments

*Latency comes from a chain where each instruction waits for the last; throughput comes from a stream where none waits for any other.*

```asm
; Latency: a dependency chain. Each copy reads the previous copy's result.
add  rax, rbx
add  rax, rbx
add  rax, rbx        ; cycles / copies = lat(rax -> rax)

; Throughput: independent copies. Destinations rotate, sources are read-only.
add  r8,  rbx
add  r9,  rbx
add  r10, rbx
add  r11, rbx        ; cycles / copies = reciprocal throughput
```

*(Illustrative: real harnesses unroll hundreds of copies and generate the snippets automatically.)*

Complications appear immediately:

- **Mixed types.** If an instruction reads a vector register and writes a general-purpose one, no chain of copies alone can be built. A *chain instruction* $C$ converts back, and the result is $\frac{\text{runtime}}{\text{copies}} - \text{lat}_C$. uops.info measures with several chain instructions and takes the minimum minus 1 as an upper bound, because the conversion's own latency is not known exactly ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)).
- **Move elimination.** A `MOV` chain cannot calibrate anything, because the renamer removes some moves outright; uops.info found "about one third of the instructions were actually eliminated" in a MOV-only chain and used `MOVSX` instead ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)).
- **Memory.** Load latency comes from a pointer chase such as `mov rax, [rax]`; a store's latency can only be seen through a store followed by a reload, so store-to-load forwarding is folded in.
- **Value-dependent instructions.** Division latency depends on the operands, so harnesses test both fast and slow values.
- **Breaking dependencies on purpose.** Throughput streams need extra instructions that overwrite unwanted inputs (flags for `ADC`, for example), and those helpers compete for ports themselves. WINIC reports a *range* when helpers may overlap with the instruction under test ([WINIC](https://arxiv.org/html/2611.13978)).

### Port Mappings and the Bottleneck Bound

*If you know which ports each µop may use, you can compute a lower bound on cycles for any mix of independent instructions; inferring the mapping is the inverse problem.*

Model each port as able to start one µop per cycle. Let an instruction mix contain $n_u$ µops of kind $u$, each allowed on port set $P_u$. For any set of ports $Q$, the µops that can run *only* on $Q$ must share its $|Q|$ ports, so

$$
\text{cycles} \;\ge\; \max_{Q \subseteq \text{Ports}} \frac{\sum_{u \,:\, P_u \subseteq Q} n_u}{|Q|}.
$$

*In words: find the group of ports that is most oversubscribed by µops that have nowhere else to go; that group sets the pace.* PMEvo computes throughput exactly this way instead of solving a linear program, which it reports is about two orders of magnitude faster for realistic port counts (up to about 10) ([PMEvo](https://ar5iv.labs.arxiv.org/html/2004.10044)).

Two model shapes recur:

| Model | Shape | Used by |
|---|---|---|
| Two-level | instruction → set of ports | simple tables |
| Three-level | instruction → µops → ports per µop | uops.info, LLVM scheduling models, PMEvo |
| Resource mapping (dual) | instruction → abstract resources, each standing for a port combination | PALMED |

### Clocks and Counters

*A cycle count is only meaningful if you count core cycles on an unshared core, with the overhead of the measurement itself removed.*

- **Core cycles versus reference cycles.** `rdtsc` ticks at a fixed rate whatever the core's actual clock, so frequency scaling distorts it. Harnesses read the core-cycle performance counter instead, or calibrate against a chain of known 1-cycle instructions.
- **Programmable counters.** µops issued, executed and retired, and on Intel µops per port, are what make port inference direct. AMD Zen+ and Arm Cortex-A72 had no per-port counters, which is the gap PMEvo set out to fill ([PMEvo](https://ar5iv.labs.arxiv.org/html/2004.10044)).
- **Undocumented counters.** Dougall Johnson's Apple Firestorm tables rely on three undocumented counters that count issues to the integer, load/store and SIMD units separately ([Firestorm](https://dougallj.github.io/applecpu/firestorm.html)).
- **Isolation.** Interrupts, preemption and other tenants add noise; kernel-mode harnesses disable interrupts during the measurement.

## ***How We Got Here***
---
*Instruction tables moved from vendor manuals to one person's hand-run tests, then to automated generators, and are now spreading to Arm and RISC-V.*

```mermaid
timeline
    title Measuring instructions
    1996 : Agner Fog starts his optimization manuals, later including instruction tables
    2005 : Granlund's x86 integer latency and throughput tables for GMP begin
    2018 : llvm-exegesis RFC (Google) automates Fog-style measurement inside LLVM
    2019 : uops.info (ASPLOS) measures ports with blocking instructions and per-operand latency
    2020 : nanoBench (ISPASS) published; PMEvo (PLDI) infers ports without per-port counters
    2022 : PALMED (CGO) builds resource mappings from runtime measurements alone
    2024 : llvm-exegesis gains RISC-V vector support; FAU models Grace, Sapphire Rapids, Genoa
    2025 : AArch64 llvm-exegesis coverage jumps; Igalia measures every SpacemiT X60 instruction
    2026 : WINIC measures x86, AArch64 and RISC-V without counters or root
```

- **The hand era.** Agner Fog's manuals (copyright from 1996) gave practitioners latency and reciprocal throughput "measured in a long dependency chain of identical instructions" and "a long sequence of instructions of the same kind" ([tables](https://www.agner.org/optimize/instruction_tables.pdf)). Torbjörn Granlund kept a parallel set of integer tables for GMP's assembly kernels from 2005 to at least 2019 ([x86-timing](https://gmplib.org/%7Etege/x86-timing.pdf)).
- **Automation inside the compiler (2018).** Google's Guillaume Chatelet and Clement Courbet described llvm-exegesis as "essentially an automation" of Fog's process, aimed at "automatically (in)validat[ing]" LLVM's scheduling models. Its first results included `IMUL16rri8` on Sandy Bridge measuring about 4 cycles against the model's 3 ([RFC](https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html)).
- **Measuring ports precisely (2019).** uops.info replaced "run alone and read the counters" with blocking instructions, which removes ambiguity when different port combinations give the same isolated reading, and introduced per-operand latency. It initially covered Intel from Nehalem to Coffee Lake ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)).
- **Beyond Intel's counters (2020 to 2022).** PMEvo (PLDI 2020) and PALMED (CGO 2022) showed port or resource mappings can be inferred from throughput measurements alone, which opened AMD and Arm cores ([PMEvo](https://ar5iv.labs.arxiv.org/html/2004.10044), [PALMED](https://arxiv.org/abs/2012.11473)).
- **Arm and RISC-V (2024 to 2026).** Compiler teams extended llvm-exegesis to the RISC-V vector extension and to AArch64, and FAU Erlangen built WINIC to measure all three ISAs the same way.

## ***How It Works***
---
*The pieces are a low-noise harness, generators that build chains and streams for thousands of instruction forms, an inference step for ports, and a pipeline that turns measurements into compiler models.*

### Anatomy of a Harness: nanoBench

*nanoBench, the harness behind uops.info, shows the tricks every serious harness uses to make a few cycles measurable.*

General tools are far too heavy: an empty C `main` under gcc executes over 500,000 instructions and about 100,000 branches, and a PAPI start/stop pair involves several hundred memory accesses and more than 150 branches ([nanoBench](https://ar5iv.labs.arxiv.org/html/1911.03282)). nanoBench instead generates one function per benchmark:

- **Counter reads with no calls or branches** around them, serialized with `LFENCE` rather than `CPUID`, whose own latency and µop count vary.
- **Differencing.** It runs the code unrolled $n$ times and $2n$ times and reports the difference, which cancels the cost of the measurement instructions:

$$
\text{cost per copy} = \frac{C(2n) - C(n)}{n}.
$$

*In words: whatever fixed overhead surrounds the code appears in both runs and subtracts away.*
- **Loop or unroll.** Loops keep code small (good for cache experiments); unrolling avoids loop-counter µops competing for ports (good for port measurements).
- **Warm-up runs** are discarded, to warm caches and branch predictors and to power up AVX units.
- **Aggregation** by minimum, median or a trimmed mean that drops the top and bottom 20%.
- **Kernel mode.** The kernel-space version disables interrupts and preemption, can benchmark privileged instructions, and can read counters user space cannot; the authors recommend it "only on dedicated test machines." Counter definitions live in per-CPU configuration files, so a new core needs a new file, not new code.

On Skylake, `mov r14, [r14]` measured 4 core cycles, matching Intel's documented L1 load latency ([nanoBench](https://ar5iv.labs.arxiv.org/html/1911.03282)).

### Worked Example: POPCNT's False Dependency

*A single instruction shows why per-operand latency matters, how a table entry turns into a compiler workaround, and how a later table entry turns the workaround off.*

`POPCNT dst, src` counts set bits in `src` and writes `dst`. Logically it does not read `dst`. Consider two loops:

```asm
; (a) true chain: each popcnt reads the previous result
popcnt rax, rax
popcnt rax, rax
...
; (b) logically independent: src never changes, dst is only written
popcnt rax, rbx
popcnt rax, rbx
...
; (c) the compiler workaround: a zero idiom before each popcnt
xor    eax, eax
popcnt rax, rbx
```

*(Illustrative loops; the expected results below come from uops.info's tables, not from a run in this note.)*

uops.info's POPCNT page gives, per microarchitecture ([uops.info](https://uops.info/html-instr/POPCNT_R64_R64.html)):

| Core | lat(src → dst) | lat(dst → dst) | Ports | Expected cycles per copy: (a) / (b) |
|---|---|---|---|---|
| Haswell, Skylake | 3 | **3** | 1*p1 | 3 / 3 |
| Ice Lake, Alder Lake-P | 3 | 0 | 1*p1 | 3 / 1 |
| Zen 2, Zen 4, Zen 5 | 1 | 0 | ALU | 1 / 0.17 to 0.33 measured |

On Haswell and Skylake, loop (b) is as slow as the true chain because the hardware waits for the old value of `rax`: the 3-cycle latency from the destination to itself is the false dependency. Loop (c) breaks it with `xor eax, eax`, which the renamer handles without using a port, so (c) should be bound only by port 1 at one per cycle.

That table entry became compiler behaviour. In January 2018 LLVM added `POPCNT`, `LZCNT` and `TZCNT` to the instructions its BreakFalseDeps pass handles, turning the POPCNT case on for Sandy Bridge through Skylake ([r323096](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180122/518116.html)); today it is the per-CPU tuning flag `TuningPOPCNTFalseDeps`. In August 2025 that flag was removed from Alder Lake: the patch says the issue "was fixed in CannonLake looking at the data from uops.info," confirmed by benchmarking, and that the flag only added `xor` instructions costing front-end and rename bandwidth ([PR #154004](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1706148.html)).

### Finding Ports with Blocking Instructions

*uops.info finds which ports an instruction's µops may use by first filling some ports with instructions that can run nowhere else, then seeing where the target's µops land.*

Measuring an instruction alone and reading per-port counters is ambiguous: different port combinations can produce exactly the same isolated reading ([paper](https://ar5iv.labs.arxiv.org/html/1810.04610)). The fix:

1. **Pick blocking instructions.** For each port combination $P$, choose a cheap single-µop instruction that uses exactly the ports in $P$ (and no other port with the same functional unit), preferring the highest throughput. System, serializing, zero-latency and register-dependent control-flow instructions are excluded; SSE and AVX blockers are kept separate to avoid transition penalties.
2. **Order combinations by size**, so smaller sets are resolved before the sets that contain them.
3. **For each combination**, run `blockRep` copies of the blocker (8 times the target's maximum latency) followed by the target, and read the per-port counters.
4. **Attribute µops.** µops counted on $P$'s ports minus `blockRep`, minus µops already attributed to strict subsets of $P$, are the target's µops that must use exactly $P$.
5. **Stop early** once all the target's µops are attributed.

```mermaid
flowchart LR
    A[Instruction form<br/>from XED config] --> B[Isolated run:<br/>total µops,<br/>candidate ports]
    B --> C{Next port set P,<br/>smallest first}
    C --> D[Run blockRep blockers on P<br/>then the target]
    D --> E[µops on P minus blockRep<br/>minus µops on subsets of P]
    E --> F{All µops<br/>attributed?}
    F -- no --> C
    F -- yes --> G[Port usage, e.g.<br/>1*p06 + 1*p0156]
```

The same harness measures every operand-pair latency and both throughputs, and the results are published as one HTML page per instruction form and microarchitecture plus a machine-readable XML file ([uops.info](https://uops.info/background.html)). This data is what uiCA and parts of OSACA build on (see [[Microarchitectural Performance Models]]).

### Without Per-Port Counters: PMEvo and PALMED

*When the hardware will not say which port ran a µop, a mapping can still be inferred by finding the one that best explains how mixes of instructions slow each other down.*

- **PMEvo (Ritter & Hack, PLDI 2020).** Measures only the throughput of short instruction pairs in steady-state loops. Instructions that behave identically in every experiment are grouped (cutting the set by 53% to 69%), then an evolutionary algorithm searches three-level mappings, scoring candidates by prediction error and compactness with the bottleneck bound above. On Zen+, its mean absolute percentage error was 13.5% against llvm-mca's 50.8%; on Cortex-A72, 21.4% against 65.3%. On Skylake, where per-port counters exist, uops.info (9.3%), IACA (8.0%) and llvm-mca (9.7%) were more accurate than PMEvo (14.7%) ([PMEvo](https://ar5iv.labs.arxiv.org/html/2004.10044)).
- **PALMED (Derumigny et al., CGO 2022).** Builds the dual of a port mapping, a *resource mapping* in which each abstract resource stands for a port combination, which the authors call "a more tractable problem" while remaining an equivalent model. It "relies solely on runtime measurements," and on basic blocks from SPEC CPU 2017 reported accuracy comparable to state-of-the-art tools, with under 10% mean square error on Skylake ([PALMED](https://arxiv.org/abs/2012.11473), [CGO 2022](https://api.crossref.org/works/10.1109%2FCGO53902.2022.9741289)).

The catch is that both produce mappings that predict throughput well without necessarily matching the physical ports, so they suit cost models better than hardware documentation.

### Inside LLVM: llvm-exegesis

*llvm-exegesis generates, runs and measures snippets from LLVM's own instruction descriptions, so its output can be compared directly with the scheduling model the compiler uses.*

It reads `MCInstrInfo` to build a snippet that is "as serial (resp. as parallel) as possible," JIT-compiles it, runs it under libpfm4 performance counters and prints YAML ([docs](https://llvm.org/docs/CommandGuide/llvm-exegesis.html)):

```bash
# Latency of one opcode
llvm-exegesis --mode=latency --opcode-name=ADD64rr
# All opcodes
llvm-exegesis --mode=latency --opcode-index=-1
# µop decomposition of a hand-written snippet
echo "vzeroupper" | llvm-exegesis --mode=uops --snippets-file=-
```

| Feature | What it does |
|---|---|
| Modes | `latency`, `uops`, `inverse_throughput`, and `analysis` |
| Repetition modes | `duplicate` (straight-line copies), `loop` (hides front-end effects but uses a counter register), `min` of both, and `middle-half-*` (two lengths subtracted, the nanoBench trick) |
| Execution modes | `inprocess`, or `subprocess` (x86-64 Linux) to allow memory annotations |
| Snippet annotations | `LLVM-EXEGESIS-LIVEIN`, `-DEFREG`, `-MEM-DEF`, `-MEM-MAP`, `-SNIPPET-ADDRESS`, `-LOOP-REGISTER` |
| Validation counters | Count instructions retired, cache and TLB misses alongside the main counter to catch disturbed runs |
| Analysis | Clusters results (DBSCAN by default) and writes an HTML report of clusters that disagree with LLVM's scheduling data |

Supported for benchmarking on Linux: x86-64, AArch64 ("snippet generation is sparse"), MIPS, PowerPC64LE and RISC-V ([docs](https://llvm.org/docs/CommandGuide/llvm-exegesis.html)). Two recent extensions:

- **RISC-V vector (Min Hsu, LLVM Dev Meeting 2024).** The latency of an RVV instruction depends on runtime state (element width SEW, register grouping LMUL, vector length), so a custom generator enumerates every legal combination of SEW, VL, rounding mode and tail/mask policy, then inserts the needed `vsetvli` setup. The talk cites 32K latency and 131K inverse-throughput snippets, with pre-silicon FPGA runs about 20 times slower than real time. On the SiFive P470, measurements showed `vslideup.vx` at about 12 cycles and `vslidedown.vx` at about 14 where the model had one shared class at 8, so the class was split ([slides](https://llvm.org/devmtg/2024-10/slides/techtalk/Hsu-RVV-Exegesis.pdf)).
- **AArch64 (LLVM Dev Meeting 2025).** Of 6,045 AArch64 opcodes in latency mode, 112 worked cleanly before the work and 4,297 after; uninitialized operands (1,339 opcodes) had been the largest cause of failure; loads, stores and throughput mode remain to do ([slides](https://llvm.org/devmtg/2025-10/slides/lightning_talks/meijer.pdf)).

### Counter-Free and Cross-ISA: WINIC

*WINIC trades port inference for portability: it measures throughput and per-operand latency from wall-clock loop time, in user space, on x86, AArch64 and RISC-V alike.*

WINIC (Rühl, Laukemann, Hager & Wellein, FAU Erlangen, arXiv November 2026) builds on FAU's `ibench` and uses LLVM to generate kernels ([WINIC](https://arxiv.org/html/2611.13978)):

- No performance counters and no root: it times whole loops and subtracts a twice-unrolled run to remove loop overhead, running each benchmark in a subprocess.
- Reuses registers for read-only operands so it can fit more independent copies (12 per loop by default), and inserts dependency breakers where needed, reporting a range when they might overlap.
- Measures latency through read-after-write chains and pairs instruction forms to pin down asymmetric operand latencies.

| Core | Instruction forms measured (throughput / latency) |
|---|---|
| AMD Zen 4 | 13,605 / 13,689 |
| Intel Sunny Cove | 13,489 / 13,528 |
| NVIDIA Grace (Neoverse V2) | 3,715 / 3,612 |
| SpacemiT X60 (RISC-V) | 707 / 712 |

Against uops.info it matched 95% of Zen 4 forms in both latency and throughput, and 94% (latency) and 87% (throughput) on Sunny Cove; against llvm-exegesis 93% to 99%. Arm's Neoverse V2 optimization guide matched 91% of forms, AMD's Zen 4 guide 82% for latency and 87% for throughput. About 29% of Zen 4 latencies remained ranges, mostly AVX-512 mask instructions. Port usage is future work ([WINIC](https://arxiv.org/html/2611.13978)).

### Hand-Curated Tables

*Automated tools have not replaced the hand-built references, which still cover cores and quirks the generators miss.*

| Table | Scope | How it is made |
|---|---|---|
| [Agner Fog's instruction tables](https://www.agner.org/optimize/instruction_tables.pdf) | Intel, AMD, VIA; newest tested include Zen 4 (Ryzen 9 7900X), Zen 5 (9800X3D) and Tiger Lake | His own test scripts and a driver for counters; "the results of my measurements" |
| [uops.info](https://uops.info/) | Intel Conroe to Arrow Lake including Atom cores, AMD Zen+ to Zen 5; over 800,000 pages | Automated, nanoBench |
| [Granlund's x86-timing](https://gmplib.org/%7Etege/x86-timing.pdf) | Integer instructions from Pentium 4 and K7 to Skylake and Zen 2 (2019) | Loops of repeated instructions |
| [Dougall Johnson's Apple pages](https://dougallj.github.io/applecpu/firestorm.html) | Apple M1 Firestorm and Icestorm | "Black-box reverse engineering," about 35k tables of counter values |
| Vendor software optimization guides | One core each (Arm Neoverse, AMD Zen) | Vendor data, partial |
| [rvv-bench](https://github.com/camel-cdr/rvv-bench) | RISC-V vector instructions on boards submitted by users | Unrolled loops of one instruction |

Fog's page lists the instruction tables as last modified 2025-09-20 and the microarchitecture manual 2026-05-23 ([agner.org](https://www.agner.org/optimize/)). In 2025 he said on his forum "I cannot afford to buy every new microprocessor on the market" and asked owners of new CPUs to run his scripts and email the results ([forum](https://agner.org/forum/viewtopic.php?f=1&p=499)), which is why his coverage lags. Third-party teardowns fill gaps; Alexander Yee's Zen 5 AVX-512 teardown found that formerly 1-cycle SIMD instructions now take 2 cycles, and that some AIDA64 latency dumps were wrong ([numberworld](https://numberworld.org/blogs/2024_8_7_zen5_avx512_teardown/)).

### From Table to Compiler

*Measurements reach the compiler as scheduling-model entries and tuning flags, and the payoff can be large on cores nobody had modelled.*

```mermaid
flowchart LR
    M[Measurements<br/>uops.info, exegesis,<br/>custom benches] --> S[TableGen scheduling model<br/>latency, ports, µops]
    M --> T[Tuning flags<br/>false deps, fusion,<br/>slow instructions]
    M --> C[TTI cost tables]
    S --> MS[Machine scheduler,<br/>MachinePipeliner]
    S --> MCA[llvm-mca]
    C --> V[Vectorizers,<br/>unroller, inliner]
    T --> ISel[Instruction selection<br/>and peepholes]
```

The SpacemiT X60 shows the whole loop. The core had no usable LLVM model, so Igalia's compiler team "wrote custom microbenchmarks to measure latency for every instruction," took throughput from rvv-bench results, and built a model covering 201 scalar, 82 floating-point and 9,185 RVV instruction variants (each LMUL and SEW combination counted). The patches landed upstream; SPEC CPU 2017 ran up to 16.8% faster (538.imagick_r) for scalar code and up to 16% faster (508.namd_r) with vectors, with geometric means of -4.75% and -3.28% execution time and no regressions. The author wrote that "the biggest piece of the work was to actually collect the data on every single instruction supported by the board" ([Igalia, Nov 22 2025](https://blogs.igalia.com/compilers/2025/11/22/unlocking-15-more-performance-a-case-study-in-llvm-optimization-for-risc-v/)). LLVM 23 then made `-mtune=generic` on RISC-V use the X60 model (see [[Microarchitectural Performance Models]]).

## ***Where It Is Now***
---
*As of November 2026, x86 measurement is mature and automated, Arm and RISC-V are partly covered by tools that are still filling gaps, and the hand-built references continue alongside.*

- **x86.** uops.info covers Intel through Arrow Lake (both P and E cores) and AMD through Zen 5 ([POPCNT page](https://uops.info/html-instr/POPCNT_R64_R64.html)). Agner Fog's tables (2025-09-20) include Zen 5 but not Alder Lake or Arrow Lake.
- **llvm-exegesis.** Runs on x86-64, AArch64, PowerPC64LE, MIPS and RISC-V, with RVV snippet generation since 2024 and most AArch64 opcodes working in latency mode since 2025; AArch64 loads, stores and throughput, and RVV memory instructions, are still open ([docs](https://llvm.org/docs/CommandGuide/llvm-exegesis.html), [RVV](https://llvm.org/devmtg/2024-10/slides/techtalk/Hsu-RVV-Exegesis.pdf), [AArch64](https://llvm.org/devmtg/2025-10/slides/lightning_talks/meijer.pdf)).
- **WINIC (arXiv, Nov 11 2026)** is the newest cross-ISA campaign, with tens of thousands of measured forms across Zen 4, Sunny Cove, Neoverse V2 and the X60, but no port inference yet ([WINIC](https://arxiv.org/abs/2611.13978)).
- **Arm.** Vendor optimization guides are the main public source for Neoverse cores, and WINIC found Arm's V2 guide matched 91% of its measurements; Apple cores rely on independent reverse engineering ([Firestorm](https://dougallj.github.io/applecpu/firestorm.html)).
- **RISC-V.** Per-core models are being built by measurement, core by core (SiFive P400 and P600 updates, SpacemiT X60), helped by rvv-bench's public results ([Igalia](https://blogs.igalia.com/compilers/2025/11/22/unlocking-15-more-performance-a-case-study-in-llvm-optimization-for-risc-v/)).
- **Compiler hygiene.** Tables are being used to *remove* stale workarounds as well as add new ones, as with the 2025 Alder Lake POPCNT change ([PR #154004](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1706148.html)).

## ***Trade-offs & Open Problems***
---
*Every table is a projection of a complex machine onto a few numbers per instruction, and the projection loses exactly the effects that matter when code is not a clean loop of one instruction.*

| Choice | Gains | Costs |
|---|---|---|
| Per-port counters and blocking (uops.info) | Exact port sets | Needs per-port counters; mostly Intel |
| Inference from throughput (PMEvo, PALMED) | Works on any core | Mappings explain timing, not necessarily the real ports |
| Counter-free timing (WINIC) | No root, any ISA | No port usage; more results come out as ranges |
| Kernel-mode harness (nanoBench) | Least noise, privileged instructions | Needs a dedicated machine |
| Inside the compiler (llvm-exegesis) | Directly comparable to the model | Coverage tied to LLVM's instruction descriptions |

- **Context dependence.** Latency depends on bypass networks (Zen 5's `FADD` is 2 cycles only when forwarding from another `FADD`, 3 otherwise; [numberworld](https://numberworld.org/blogs/2024_8_7_zen5_avx512_teardown/)), on operand values (division), on register choice (`SHLD`), and on neighbours. A per-instruction table cannot express all of this, and scheduling models express even less.
- **What the table leaves out.** Front-end limits, µop cache and alignment effects, memory dependencies and branch behaviour sit outside instruction tables; uiCA and similar models add some of them back ([[Microarchitectural Performance Models]], [[Code Layout]]).
- **Coverage lag.** New cores ship before anyone has measured them, and volunteer projects depend on access to hardware, as Fog's appeal for test machines shows.
- **Virtualised machines mislead.** Cloud VMs may hide counters, share cores, or translate instructions; in this run's sandbox a simple `rdtsc` POPCNT test gave ratios that matched no table, so no measurement from it is reported here. Reliable tables come from bare metal.
- **Inference without ground truth.** PMEvo-style mappings can fit timing data while disagreeing with the hardware, and nothing checks them against silicon.
- **From data to model is manual.** Even with llvm-exegesis reporting inconsistencies, someone must decide how to change a scheduling class; automatic generation of scheduling models from measurements was the 2018 RFC's long-term goal and is still listed as future work in 2025 ([RFC](https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html), [AArch64 slides](https://llvm.org/devmtg/2025-10/slides/lightning_talks/meijer.pdf)).

## ***Resources***
---
*Start with the uops.info paper and the llvm-exegesis docs, then the tables themselves.*

**Tables and tools**
- [uops.info](https://uops.info/) and its [background page](https://uops.info/background.html): definitions, notation, coverage.
- [llvm-exegesis](https://llvm.org/docs/CommandGuide/llvm-exegesis.html): LLVM documentation.
- [Agner Fog: Software optimization resources](https://www.agner.org/optimize/) and the [instruction tables](https://www.agner.org/optimize/instruction_tables.pdf).
- [Granlund: Instruction latencies and throughput for AMD and Intel x86 processors](https://gmplib.org/%7Etege/x86-timing.pdf).
- [Dougall Johnson: Apple Firestorm microarchitecture](https://dougallj.github.io/applecpu/firestorm.html).
- [rvv-bench](https://github.com/camel-cdr/rvv-bench): RISC-V vector instruction cycle counts.

**Primary papers**
- [uops.info: Characterizing Latency, Throughput, and Port Usage of Instructions on Intel Microarchitectures](https://ar5iv.labs.arxiv.org/html/1810.04610): Abel & Reineke, ASPLOS 2019.
- [nanoBench: A Low-Overhead Tool for Running Microbenchmarks on x86 Systems](https://ar5iv.labs.arxiv.org/html/1911.03282): Abel & Reineke, ISPASS 2020 ([bibtex](https://researchr.org/publication/0002R20-1/bibtex)).
- [PMEvo: Portable Inference of Port Mappings for Out-of-Order Processors by Evolutionary Optimization](https://ar5iv.labs.arxiv.org/html/2004.10044): Ritter & Hack, PLDI 2020.
- [PALMED: Throughput Characterization for Superscalar Architectures](https://arxiv.org/abs/2012.11473): Derumigny et al., CGO 2022.
- [WINIC: An Automatic Cycle-Accurate Multi-Platform Microbenchmarking Tool for Instruction Performance Metrics](https://arxiv.org/abs/2611.13978): Rühl, Laukemann, Hager & Wellein, arXiv, November 2026.
- [Microarchitectural comparison and in-core modeling of state-of-the-art CPUs: Grace, Sapphire Rapids, and Genoa](https://arxiv.org/pdf/2409.08108): Laukemann, Hager & Wellein, 2024.

**Compiler side**
- [RFC: llvm-exegesis](https://lists.llvm.org/pipermail/llvm-dev/2018-March/121814.html): Chatelet and Courbet (Google), March 2018.
- [New llvm-exegesis Support for RISC-V Vector Extension](https://llvm.org/devmtg/2024-10/slides/techtalk/Hsu-RVV-Exegesis.pdf): Min Hsu, LLVM Dev Meeting 2024.
- [AArch64 Support for llvm-exegesis](https://llvm.org/devmtg/2025-10/slides/lightning_talks/meijer.pdf): Kumar, Shinde & Meijer, LLVM Dev Meeting 2025.
- [Unlocking 15% More Performance: A Case Study in LLVM Optimization for RISC-V](https://blogs.igalia.com/compilers/2025/11/22/unlocking-15-more-performance-a-case-study-in-llvm-optimization-for-risc-v/): Igalia, November 2025.
- [Remove TuningPOPCNTFalseDeps from AlderLake (PR #154004)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1706148.html) and [Break false dependencies for POPCNT, LZCNT, TZCNT (r323096)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180122/518116.html).

**Teardowns**
- [Zen5's AVX512 Teardown + More](https://numberworld.org/blogs/2024_8_7_zen5_avx512_teardown/): Alexander Yee, updated March 2025.

## ***Related Notes***
---
*The vault notes nearest to CPU Microbenchmarking and Instruction Tables: the ideas it builds on and the ones that build on it.*

- [[Microarchitectural Performance Models]] — llvm-mca, uiCA, OSACA and learned models that consume these tables.
- [[Instruction Scheduling]] — The TableGen scheduling models that measurements validate and fill.
- [[LLVM]] — Where llvm-exegesis, llvm-mca and the per-CPU tuning flags live.
- [[GPU Microbenchmarking]] — The same craft on GPUs, where almost nothing is documented.
- [[PTX and SASS]] — Reverse-engineered GPU instruction latencies.
- [[Compiler Benchmarking Methodology]] — Measuring whole programs rather than single instructions, with the same noise problems.
- [[Precise Hardware Sampling]] — The performance-counter machinery these harnesses read, used for sampling instead.
- [[Sampling Profilers and Safepoint Bias]] — Counter-based profiling at program scale.
- [[Vectorization]] — The biggest consumer of per-instruction cost tables.
- [[Code Layout]] — Front-end and alignment effects that per-instruction tables leave out.
- [[Superoptimization]] — Searches whose cost function is only as good as the table behind it.
- [[Instruction Selection]] — Where tuning flags such as false-dependency breaking take effect.
- [[Floating-Point Semantics]] — Why per-operand FMA latency matters for accumulator loops.
- [[Spectre Mitigations in Compilers]] — Another place where undocumented microarchitectural behaviour drives code generation.
- [[Constant-Time Code Generation]] — Why value-dependent latency (division, some multipliers) matters for cryptography, and the DIT, DOIT and Zkt instruction lists.
- [[Division by Constants and Strength Reduction]] — What divider latencies mean for compilers, from Skylake to Zen 5.
- [[Bit Permutation Code Generation]] — `PEXT` as a case where the feature flag says yes and the measurement says no: 3 cycles on most chips, microcode on AMD before Zen 3.
