---
tags:
  - compilers
  - backends
  - profiling
  - performance-counters
  - pebs
  - amd-ibs
  - arm-spe
  - lbr
  - brbe
  - out-of-order
  - linux-perf
status: complete
sources:
  - https://www.man7.org/linux/man-pages/man2/perf_event_open.2.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1005.0/02481.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/1003.1/01091.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1803.3/01577.html
  - https://lore.kernel.org/lkml/tip-4576ceaa56a86bd0c041c204d51c3f3ca582a49c@git.kernel.org/
  - https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf
  - https://easyperf.net/blog/2018/08/29/Understanding-performance-events-skid
  - https://easyperf.net/blog/2018/06/08/Advanced-profiling-topics-PEBS-and-LBR
  - https://easyperf.net/blog/2019/04/03/Precise-timing-of-machine-code-with-Linux-perf
  - https://research.google/pubs/profileme-hardware-support-for-instruction-level-profiling-on-out-of-order-processors/
  - https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf
  - https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a
  - https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html
  - https://arxiv.org/pdf/2410.01514
  - https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf
  - https://api.crossref.org/works/10.1145%2F3579371.3589058
  - https://research.hub.ku.edu.tr/items/0c756b73-9012-4e4c-8971-8fa5033dfa5d
  - https://lkml.iu.edu/hypermail/linux/kernel/2007.0/03524.html
  - https://lore.kernel.org/lkml/20211111084415.663951-3-eranian@google.com/T/
  - https://lore.kernel.org/lkml/cover.1660211399.git.sandipan.das@amd.com/T/
  - https://lkml.iu.edu/2310.3/04871.html
  - https://phoronix.com/news/Linux-6.12-Perf-Tools
  - https://www.intel.com/content/www/us/en/developer/articles/technical/timed-process-event-based-sampling-tpebs.html
  - https://intel.com/content/www/us/en/developer/articles/technical/hwpgo.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02400.html
  - https://tangled.org/tjh.dev/kernel/commit/58074a0fce66c6c97b35ce8a28ed4e7b780f9a8f
  - https://lkml.iu.edu/2603.1/03010.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2502.0/04238.html
  - https://lkml.iu.edu/2602.1/08608.html
  - https://lkml.iu.edu/2602.3/08820.html
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://learn.arm.com/learning-paths/servers-and-cloud-computing/bolt-demo/brbe
  - https://docs.cloud.google.com/compute/docs/pmu-overview
  - https://lkml.iu.edu/hypermail/linux/kernel/2504.1/11497.html
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Counter-Overflow Sampling and Where Skid Comes From|Counter-Overflow Sampling and Where Skid Comes From]]
    - [[#What a Pc Means on an Out-of-Order Core|What a Pc Means on an Out-of-Order Core]]
    - [[#Event-Proportional, Instruction-Proportional and Time-Proportional|Event-Proportional, Instruction-Proportional and Time-Proportional]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Linux precise_ip Ladder|The Linux precise_ip Ladder]]
    - [[#Intel PEBS - Arm, Assist, Record|Intel PEBS - Arm, Assist, Record]]
    - [[#AMD IBS - Tag One Op and Follow It|AMD IBS - Tag One Op and Follow It]]
    - [[#Arm SPE - Tagging With a Memory Buffer|Arm SPE - Tagging With a Memory Buffer]]
    - [[#PEBS vs IBS vs SPE|PEBS vs IBS vs SPE]]
    - [[#Branch Records - LBR, BRS, LbrExtV2 and BRBE|Branch Records - LBR, BRS, LbrExtV2 and BRBE]]
    - [[#Worked Example - From Branch Records to Block Counts and Timings|Worked Example - From Branch Records to Block Counts and Timings]]
    - [[#Reading a Sampled Pc in Practice|Reading a Sampled Pc in Practice]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A hardware sample says "the program was here when the counter overflowed." On an out-of-order core, "here" is ambiguous and usually late. Precise sampling is the family of hardware tricks (PEBS, IBS, SPE, branch records) that make the recorded instruction the one that actually caused the event, or that capture enough context to reconstruct it.*

- **Skid.** Ordinary counter sampling raises an interrupt when a counter overflows, and the pc saved is wherever execution resumes. That can be several to dozens of instructions past the culprit: AMD's IBS paper says "up to 72 instructions away" ([Drongowski, 2007](https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf)), Arm's SPE announcement says it can be hundreds ([Arm, 2017](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a)).
- **Two fixes.** *Event-record* hardware (Intel PEBS) has the CPU itself write a record at the next qualifying event, with register state, into a memory buffer, so no interrupt latency sits between the event and the pc. *Instruction tagging* (AMD IBS, Arm SPE, after DEC's ProfileMe) picks one in-flight operation, follows it through the pipeline, and reports its own pc, latencies, cache and TLB outcomes and data address.
- **Branch records.** Intel LBR, AMD BRS and LbrExtV2, and Arm BRBE keep a ring of the last taken branches (from, to, mispredict bit, often cycles). They turn each sample into a short exact path, which is what AutoFDO, BOLT and Propeller consume, and Linux uses LBR to repair PEBS's off-by-one pc.
- **What the pc means.** No mechanism gives "the instruction that cost this cycle" directly. Gottschall, Eeckhout and Jahre measured average instruction-level error of 61.8% for interrupt sampling, 53.1% for dispatch tagging (IBS/SPE style) and 9.3% for PEBS-style next-committing attribution, against 1.6% for their proposed time-proportional TIP ([MICRO 2021](https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf)).
- **As of December 2026.** Linux 6.17 added Arm BRBE, Linux 6.19 added Intel *architectural* PEBS, AMD's Zen 6 IBS filters were queued in early 2026, and LLVM 23.1's BOLT takes AArch64 profiles from SPE and BRBE. Sampling hardware is now the input pipe for production [[Profile-Guided Optimization]].

## ***The Problem***
---
*Compilers and performance engineers want "which instruction is slow?" The PMU answers a different question, "what was retiring when I happened to look?", and on a wide out-of-order core the two answers drift apart.*

Take a loop whose cost is one cache-missing load:

```asm
.loop:
    mov   rax, [rsi + rcx*8]   ; index load, cheap
    mov   rdx, [rdi + rax*8]   ; gather load, misses in cache  <- the real cost
    add   rbx, rdx             ; consumer, waits for the miss
    inc   rcx
    cmp   rcx, r8
    jne   .loop
```

Ask `perf record -e cycles` where the time goes and, with a plain overflow interrupt, many samples will typically land on `add`, `inc` or further on, not on the gather. The counter overflows, the interrupt is signalled, and the core takes it at a later instruction boundary, after the stalled load finally retires and several younger instructions retire with it. Bakhvalov's experiment shows the effect with a branch event: every non-precise sample for `BR_INST_RETIRED.ALL_BRANCHES` landed on a NOP well before the branch, and with `:pp` (PEBS) every sample landed on the branch itself ([easyperf, 2018](https://easyperf.net/blog/2018/08/29/Understanding-performance-events-skid)).

For a compiler this matters in three places:

1. **Hand tuning and `perf annotate`.** A developer reading annotated assembly will "fix" the `add`.
2. **Sample-based [[Profile-Guided Optimization]].** AutoFDO-style profiles map sampled addresses to source lines and blocks. Misattributed samples skew block counts, and with them inlining, [[Code Layout]] and [[Branch Lowering and If-Conversion|if-conversion]] decisions.
3. **Memory and data-layout feedback.** Knowing *which* load misses, and its data address, drives [[Data Layout Optimization]], prefetch insertion and NUMA placement. Skid makes that impossible without help.

## ***Foundations***
---
*Three ideas carry the topic: why overflow interrupts skid, what "the instruction at this cycle" can even mean when 200 instructions are in flight, and what a sampler is proportional to.*

### Counter-Overflow Sampling and Where Skid Comes From

*A counter counts an event, overflows after N occurrences, and raises an interrupt. Everything between the overflow and the moment the handler reads the pc is skid.*

The performance monitoring unit (PMU) has a few programmable counters. In sampling mode the kernel preloads a counter so it overflows after the chosen period $P$ (every 1,000,003 taken branches, say). On overflow the PMU raises a performance monitoring interrupt (PMI). An interrupt is taken only at an instruction boundary, after in-flight work either retires or is flushed, so the saved pc is "the next instruction to run after the interrupt," not "the instruction that bumped the counter." Bakhvalov puts it simply: "there is a delay between performance monitoring interrupt issued and capture of instruction pointer (IP)" ([easyperf](https://easyperf.net/blog/2018/08/29/Understanding-performance-events-skid)).

Skid has three properties that matter:

- **It is forward.** The reported pc is after the culprit, often in the consumer of a slow result.
- **It is variable.** It depends on how many instructions were in flight and how fast they retired, so it smears one hot instruction across a neighbourhood. AMD's paper notes that "Inaccuracies due to skid accumulate as the program profile is built up" ([Drongowski](https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf)).
- **It has blind spots.** Code that runs with interrupts masked cannot be the reported pc at all, so its cost lands right after it is unmasked ([Arm, 2017](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a)).

### What a Pc Means on an Out-of-Order Core

*An out-of-order core fetches, executes and retires different instructions at the same instant. "Where was the program?" has at least four defensible answers, and they blame different instructions.*

A modern core holds a reorder buffer (ROB) of a few hundred instructions. They execute out of order but commit (retire) in order, a few per cycle. [[Microarchitectural Performance Models]] covers the machine; for profiling the key point is that at any cycle the commit stage is in one of four states, which Gottschall et al. use to define a ground truth ([TIP, MICRO 2021](https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf)):

| Commit state | What is happening | Who should be charged for the cycle |
|---|---|---|
| **Computing** | $n$ instructions commit this cycle | Each of them, $1/n$ of the cycle |
| **Stalled** | ROB not empty, nothing commits | The instruction at the ROB head, "as it is blocking commit" |
| **Flushed** | ROB empty after a misprediction | The instruction that caused the flush (the mispredicted branch) |
| **Drained** | ROB empty because the front end delivered nothing (I-cache or I-TLB miss) | The first instruction to enter the ROB afterwards |

In symbols, the time charged to static instruction $i$ over a run is

$$
T(i) = \sum_{c \,\in\, \text{cycles}} w_c(i), \qquad
w_c(i) = \begin{cases}
1/n_c & \text{if } i \text{ is one of the } n_c \text{ instructions committing in } c\\
1 & \text{if } c \text{ is stalled and } i \text{ is at the ROB head}\\
1 & \text{if } c \text{ is flushed and } i \text{ caused the flush}\\
1 & \text{if } c \text{ is drained and } i \text{ is the next to enter the ROB}\\
0 & \text{otherwise}
\end{cases}
$$

In plain English: every cycle is handed to whichever instruction is *responsible for commit not going faster* in that cycle. Summed over the run, the shares add to the total cycle count, so a profile built this way answers "if this instruction were free, how much time would I save?"

Real hardware picks a simpler rule. The TIP paper sorts them:

| Policy | Example hardware | Which instruction a sample names |
|---|---|---|
| Software (interrupt) | Plain `perf` overflow sampling | Wherever execution resumes after the interrupt |
| Last committed (LCI) | Some external debug monitors | The instruction that committed *before* the stall |
| Next committing (NCI) | Intel PEBS | The instruction that commits *next* |
| Dispatch tagging | AMD IBS, Arm SPE, ProfileMe | An instruction chosen when dispatched (or decoded), reported when it completes |

NCI does well on stalls: the instruction at the ROB head is the next to commit, so a PEBS cycles sample lands on the slow load. It does worse on flushes and drains, where the next instruction to commit is a victim, not the cause.

### Event-Proportional, Instruction-Proportional and Time-Proportional

*What a sampler counts decides what its histogram means. Mixing up the three is the most common way to misread a precise profile.*

- **Event-proportional.** Sampling every $P$-th cache miss gives a histogram proportional to *misses*, not to time lost to them. A miss that overlaps other work and one that stalls the core count the same.
- **Instruction-proportional.** Tagging every $P$-th dispatched or decoded operation (IBS op mode, SPE) gives a histogram proportional to *how often* an instruction runs. Each sample carries that instruction's own latencies, so time has to be inferred from them. That is why the TIP study scores dispatch tagging at 53.1% error for *time* attribution, even though each sample is exact about *its* instruction.
- **Time-proportional.** Sampling on cycles and charging by the commit-state rules above gives a histogram proportional to time. NCI on cycles approximates it; TIP is a proposed design that achieves it at 57 bytes of state and two multiplexers on a 4-wide BOOM core, with 1.1% runtime overhead measured against PEBS's 1.0% ([TIP](https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf)).

## ***How We Got Here***
---
*Precise sampling grew from one research idea (tag an instruction and follow it) and one industrial patch (let the CPU write the record), then spread from x86 servers to Arm and became the feedback channel for compilers.*

```mermaid
timeline
    title Precise sampling and branch records
    1997 : ProfileMe (DEC) samples single instructions on an out-of-order Alpha
    2007 : AMD IBS on Family 10h (fetch and op sampling)
    2010 : Linux precise_ip ABI and LBR-based PEBS IP fixup
    2013 : Haswell PEBS records the eventing IP; LBR gains a mispredict bit
    2015 : cycles ppp uses INST_RETIRED.PREC_DIST to avoid shadowing
         : Skylake LBR adds cycle counts
    2017 : Arm details SPE for Armv8.2
    2020 : Architectural LBR support in Linux
    2021 : AMD Zen 3 BRS patches posted
         : TIP time-proportional profiling (MICRO)
    2022 : AMD Zen 4 LbrExtV2
    2023 : LBR branch counters (Sierra Forest)
         : TEA time-proportional event analysis (ISCA)
         : PEBS vs IBS measured side by side
    2024 : Intel HWPGO and TPEBS retire latency
    2025 : Linux 6.17 adds Arm BRBE
         : Zen 5 IBS load-latency filter
         : Linux 6.19 pull adds architectural PEBS
    2026 : Zen 6 IBS filters queued
         : LLVM 23.1 BOLT reads SPE and BRBE profiles
```

- **ProfileMe (1997).** Dean, Hicks, Waldspurger, Weihl and Chrysos argued that event counters "struggle to attribute" events to instructions on out-of-order processors, and proposed sampling *individual instructions* and recording events and per-stage timing as each one moves down the pipeline, plus *paired sampling* of two nearby instructions to measure concurrency ([MICRO-30](https://research.google/pubs/profileme-hardware-support-for-instruction-level-profiling-on-out-of-order-processors/)). IBS and SPE are its descendants.
- **AMD IBS (2007).** Drongowski's white paper introduced fetch and op sampling on Family 10h, with the claim that IBS "eliminates inaccuracies due to skid" because "Events are precisely attributed to the instruction that caused them" ([AMD](https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf)).
- **Linux makes precision an API (2010).** Peter Zijlstra widened `precise_ip` to two bits with four levels, from "arbitrary skid" to "must have 0 skid," and implemented level 2 on Intel by using LBR to undo PEBS's off-by-one pc ([perf ABI commit](https://lkml.iu.edu/hypermail/linux/kernel/1005.0/02481.html); [IP+1 fixup](https://lkml.indiana.edu/hypermail/linux/kernel/1003.1/01091.html)).
- **Hardware closes the gap (2013 to 2015).** Haswell's PEBS records add the eventing IP, "where the event occurred," as opposed to the PEBS interrupt IP "which is always off by one" ([Eranian, 2018](https://lkml.iu.edu/hypermail/linux/kernel/1803.3/01577.html)). Andi Kleen moved `cycles:ppp` to `INST_RETIRED.PREC_DIST`, which "has special support for avoiding shadow effects" ([Kleen, 2015](https://lore.kernel.org/lkml/tip-4576ceaa56a86bd0c041c204d51c3f3ca582a49c@git.kernel.org/)). Skylake's LBR began timing basic blocks ([easyperf, 2019](https://easyperf.net/blog/2019/04/03/Precise-timing-of-machine-code-with-Linux-perf)).
- **Arm and AMD catch up on branch records (2017 to 2025).** SPE arrived as an optional Armv8.2 feature ([Arm, 2017](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a)); AMD's Zen 3 BRS and Zen 4 LbrExtV2 gave x86 parity with LBR ([BRS](https://lore.kernel.org/lkml/20211111084415.663951-3-eranian@google.com/T/), [LbrExtV2](https://lore.kernel.org/lkml/cover.1660211399.git.sandipan.das@amd.com/T/)); Arm's BRBE landed in Linux 6.17 ([arm64 pull, July 2025](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02400.html)).
- **The accuracy question gets measured (2021 to 2023).** TIP and its sequel TEA ([ISCA 2023](https://api.crossref.org/works/10.1145%2F3579371.3589058)) gave a ground truth for "time per instruction," and Sasongko, Unat, Chabbi and Kelly compared PEBS and IBS directly ([2023](https://research.hub.ku.edu.tr/items/0c756b73-9012-4e4c-8971-8fa5033dfa5d)).

## ***How It Works***
---
*Every mechanism answers the same three questions differently: when to take a sample, which instruction to name, and how to get the data out without an interrupt per sample.*

### The Linux precise_ip Ladder

*Linux exposes precision as `:p`, `:pp`, `:ppp` event suffixes, and each vendor maps the levels to whatever its hardware can do.*

| Level | Man-page promise ([perf_event_open(2)](https://www.man7.org/linux/man-pages/man2/perf_event_open.2.html)) | Intel | AMD |
|---|---|---|---|
| 0 | "SAMPLE_IP can have arbitrary skid" | Plain overflow interrupt | Plain overflow interrupt |
| 1 `:p` | "must have constant skid" | PEBS (pc is the next instruction) | IBS |
| 2 `:pp` | "requested to have 0 skid" | PEBS + LBR fixup, or eventing IP on Haswell+ | IBS |
| 3 `:ppp` | "must have 0 skid" | `INST_RETIRED.PREC_DIST` (PDIR) | — |

The Intel and AMD columns follow Weaver's survey ([UMaine TR, 2016](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf)). On Arm, SPE is its own perf PMU (`arm_spe`) rather than a `precise_ip` level ([perf-arm-spe(1)](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html)). Two related sample fields carry the extra data precise hardware provides: `PERF_SAMPLE_WEIGHT`, "how costly the sampled event was" (for example a load's latency), and `PERF_SAMPLE_DATA_SRC`, where in the memory hierarchy the data came from.

### Intel PEBS - Arm, Assist, Record

*PEBS moves the record-taking into the CPU: the counter overflow only arms it, and the next qualifying event writes a record straight to memory.*

```mermaid
sequenceDiagram
    participant Core
    participant Counter as PMU counter
    participant DS as DS buffer (memory)
    participant Kernel
    Counter->>Counter: count events, overflow after P
    Counter->>Core: arm PEBS
    Core->>Core: next qualifying event retires
    Core->>DS: microcode assist writes record (pc, registers, eventing IP, data address, latency)
    Note over Core,DS: no interrupt yet, execution continues
    DS->>Kernel: PMI only when the buffer passes its threshold
    Kernel->>Kernel: decode records, fix up pc if needed
```

- **Arm and record.** "When the overflow happens, PEBS is armed." The next instruction that triggers the event is logged into the Debug Store buffer, with registers, flags and optional latency, timestamp and counter values ([Weaver](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf)). The kernel only gets involved when the buffer fills, so overhead is low ([easyperf](https://easyperf.net/blog/2018/06/08/Advanced-profiling-topics-PEBS-and-LBR)).
- **Off by one.** The record's pc is trap-like: "PEBS reports the next instruction." Before Haswell, Linux repaired it by reading LBR: take the last branch's target as the start of the current basic block and decode forward to the instruction before the reported pc. The fix fails if LBR holds stale data or the code is paged out ([Zijlstra, 2010](https://lkml.indiana.edu/hypermail/linux/kernel/1003.1/01091.html)). From Haswell on, the record carries the eventing IP directly ([Eranian](https://lkml.iu.edu/hypermail/linux/kernel/1803.3/01577.html)).
- **Shadowing.** Because PEBS records the *next* event after arming, an instruction that sits right after a long-latency one, or right after a taken jump, is systematically undersampled. Kleen: with the old method the instruction after a jump was underestimated, while with `PREC_DIST` "all instructions show up roughly evenly," though "there is still sampling skid and the result is not completely even." `PREC_DIST` is limited to one counter ([Kleen, 2015](https://lore.kernel.org/lkml/tip-4576ceaa56a86bd0c041c204d51c3f3ca582a49c@git.kernel.org/)).
- **Memory data.** Load-latency and precise-store events add the data linear address and whether it hit in the nearest cache ([Weaver](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf)). Weaver warns that these weights can mislead, citing a cache hit reported as slower than an L3 miss.
- **Retire latency (TPEBS).** Newer cores add a 16-bit retire-latency field: core cycles from the previous instruction's retirement to the sampled one's. `perf stat -M` uses it to replace static per-family constants in Top-down metrics ([Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/timed-process-event-based-sampling-tpebs.html)). It is close in spirit to the next-committing view in the TIP table, turned into a per-sample number.

### AMD IBS - Tag One Op and Follow It

*IBS does not count the event you care about. It counts cycles or ops, tags one, and reports everything that happened to it.*

- **Two modes.** *Fetch sampling* "counts completed fetches and periodically selects a fetch to be tagged": it reports the fetch address, I-cache and I-TLB misses, page size and fetch latency. *Op sampling* "counts processor cycles and periodically selects an op to be tagged" and reports tag-to-retire and completion-to-retire times, branch taken and mispredicted, load/store type, D-cache and D-TLB misses with miss latency, virtual and physical data address, and local or remote memory ([Drongowski](https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf)).
- **No buffer.** IBS results sit in MSRs, not a memory buffer, so only one sample can be pending and every sample costs an interrupt ([Weaver](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf)).
- **What it is proportional to.** Op sampling picks ops at dispatch, so the histogram follows instruction frequency (cycles mode still tags an op at dispatch). Time spent stalled must be read off the latency fields.
- **Measured.** Sasongko et al. found "PEBS samples hardware events with finer granularity and greater accuracy," IBS "is less stable and less accurate, but each sample carries more information," both show sampling bias, and OS signal delivery adds substantial overhead on top of either ([2023](https://research.hub.ku.edu.tr/items/0c756b73-9012-4e4c-8971-8fa5033dfa5d)).
- **Recent filters.** Zen 5 added load-latency filtering ([Bangoria, Feb 2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.0/04238.html)). Zen 6 work adds a fetch-latency threshold, a streaming-store filter, a remote-socket bit, RIP bit-63 filtering as "hardware assisted privilege filtering," and race-free control MSRs ([Bangoria, Feb 2026](https://lkml.iu.edu/2602.1/08608.html)); fetch-latency filtering was in the perf/core tree by late February 2026 ([tip commit](https://lkml.iu.edu/2602.3/08820.html)).

### Arm SPE - Tagging With a Memory Buffer

*SPE is ProfileMe-style tagging with PEBS-style delivery: one tagged op at a time, records written to a buffer, interrupt only when the buffer fills.*

- **Selection.** A counter decrements on each decoded operation (instruction or micro-op), with optional random jitter so a hot loop is not hit at the same point every time. "When the counter hits zero, an operation is chosen for profiling" and followed to completion ([Arm, 2017](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a)).
- **Records.** Self-describing packets, typically about 64 bytes: pc, operation type, issue and execute cycle counts, branch target and mispredict, data virtual and physical address, translation latency, data source, timestamp.
- **Filtering before writing.** Records can be dropped unless they match an operation type (load, store, branch), an event set (L1D refill, TLB refill, mispredict) or a minimum latency (`min_latency=`). Filtering is what keeps the data rate bearable ([perf-arm-spe(1)](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html)).
- **Collisions.** Only one sampled op is tracked at a time. "When an operation is sampled while a previous sampled operation has not finished, a collision occurs" and the new sample is dropped, which biases against short intervals ([perf-arm-spe(1)](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html)). A KTH and LLNL study on Neoverse cores found accuracy above 94% at 0.2% to 3.3% overhead with periods of 3,000 to 4,000, significant drops below 2,000, and skipped branch sampling because of known bias on Neoverse N1 ([Miksits et al.](https://arxiv.org/pdf/2410.01514)).

### PEBS vs IBS vs SPE

*The three look alike from `perf report`, but they sample different populations and spend their overhead differently.*

| | Intel PEBS | AMD IBS | Arm SPE |
|---|---|---|---|
| What triggers a sample | Overflow of the chosen event, then the next such event | Every $P$ cycles or dispatched ops | Every $P$ decoded ops, with jitter |
| Instruction named | The eventing instruction (Haswell+) | The tagged op | The tagged op |
| Proportional to | The chosen event | Instructions executed | Instructions executed |
| Per-sample payload | Registers, data address, latency weight, retire latency | Latencies, cache/TLB, data addresses, branch outcome | Latencies, data source, addresses, branch outcome |
| Delivery | Memory buffer, PMI when full | MSRs, interrupt per sample | Memory buffer, interrupt when full |
| Known biases | Shadowing (eased by PDIR), event-proportional | Dispatch-proportional, less stable | Collisions at short periods |

### Branch Records - LBR, BRS, LbrExtV2 and BRBE

*A branch record is a ring buffer of the last N taken branches. One sample becomes a short exact trace, which is worth far more to a compiler than a lone pc.*

| Feature | Intel LBR / Arch LBR | AMD BRS (Zen 3) | AMD LbrExtV2 (Zen 4+) | Arm BRBE (Armv9.x) |
|---|---|---|---|---|
| Entry | From, to, metadata | From, to | From, to, mispredict, speculative, valid | Taken branch with type and exception level |
| Depth | 16 or 32 on recent cores; CPUID-enumerated with Arch LBR | 16, saturating | From CPUID | 32 or 64, implementation-defined |
| Mispredict bit | Since Haswell | No | Yes | Not covered by the sources read |
| Cycle counts | Since Skylake (`LBR_INFO`) | No | No | Not covered by the sources read |
| Hardware type filter | Yes | No, captures all control flow | Yes | Yes, by exception level and type |
| Call-stack mode | Yes (Haswell+) | No | Not described in the patches | No |

Sources: [perf_event_open(2)](https://www.man7.org/linux/man-pages/man2/perf_event_open.2.html), [easyperf on LBR](https://easyperf.net/blog/2018/06/08/Advanced-profiling-topics-PEBS-and-LBR), [Skylake LBR timing](https://easyperf.net/blog/2019/04/03/Precise-timing-of-machine-code-with-Linux-perf), [Arch LBR series](https://lkml.iu.edu/hypermail/linux/kernel/2007.0/03524.html), [BRS cover letter](https://lore.kernel.org/lkml/20211111084415.663951-3-eranian@google.com/T/), [LbrExtV2 cover letter](https://lore.kernel.org/lkml/cover.1660211399.git.sandipan.das@amd.com/T/) and [commit](https://lkml.indiana.edu/hypermail/linux/kernel/2208.3/04132.html), [BRBE commit](https://tangled.org/tjh.dev/kernel/commit/58074a0fce66c6c97b35ce8a28ed4e7b780f9a8f), [Arm BRBE learning path](https://learn.arm.com/learning-paths/servers-and-cloud-computing/bolt-demo/brbe).

Notes on the table:

- **BRS is not an LBR.** Because enabling it "is expensive, it is only activated after P event occurrences," so it captures the 16 branches *after* the overflow rather than before, has "no prediction or latency information," and is "not an architected AMD feature" ([Eranian, 2021](https://lore.kernel.org/lkml/20211111084415.663951-3-eranian@google.com/T/)). LbrExtV2 replaces it on Zen 4 with a real LBR that freezes on PMI, and the two are mutually exclusive.
- **Architectural LBR.** Intel's later cores enumerate LBR through CPUID, save and restore it with XSAVES, and report the branch type directly, so the kernel no longer needs a model check ([Liang, 2020](https://lkml.iu.edu/hypermail/linux/kernel/2007.0/03524.html)).
- **Branch counters.** On Sierra Forest and later, each LBR entry can also carry 2-bit counts of up to four precise events that occurred in that block ([Liang, 2023](https://lkml.iu.edu/2310.3/04871.html)), with perf tool support in Linux 6.12 ([Phoronix](https://phoronix.com/news/Linux-6.12-Perf-Tools)). That ties events like cache misses to a basic block without a second sampling pass.
- **BRBE.** Arm's branch record buffer is "a circular buffer that captures the most recent 32 or 64 taken branches" and needs Linux 6.17 or later ([Arm learning path](https://learn.arm.com/learning-paths/servers-and-cloud-computing/bolt-demo/brbe)). It can be filtered by exception level, and entries are invalidated on reconfiguration and context switch ([commit](https://tangled.org/tjh.dev/kernel/commit/58074a0fce66c6c97b35ce8a28ed4e7b780f9a8f)). The kernel commit calls it an Armv9.2 feature; Arm's learning path says Armv9.1.

### Worked Example - From Branch Records to Block Counts and Timings

*Two adjacent records bracket a straight-line run of code. Summing those runs over many samples is how sample-based PGO rebuilds block and edge counts.*

A sample's LBR, newest first, as `perf script -F brstack` would print it (illustrative values):

```text
#  FROM      TO        PRED  CYCLES
0  0x401230  0x401200  P     7      ; jne back to loop head
1  0x4011f8  0x401210  M     41     ; mispredicted jump into the loop body
2  0x4011c4  0x4011e0  P     3
```

Read them pairwise, older to newer:

1. Entry 1 jumped *to* `0x401210`; entry 0 jumped *from* `0x401230`. With no taken branch in between, every instruction in `[0x401210, 0x401230]` executed once, in order. That is one count for each block in that range and one for the fall-through edges inside it.
2. Entry 0's own pair is a taken edge `0x401230 -> 0x401200`: one count on that CFG edge.
3. On Skylake and later the cycle field on an entry is "elapsed core clocks since last update to the LBR stack," that is, the time from the previous taken branch to this one ([easyperf, 2019](https://easyperf.net/blog/2019/04/03/Precise-timing-of-machine-code-with-Linux-perf)). Entry 0's 7 cycles is the cost of the run `[0x401210, 0x401230]`; entry 1's 41 cycles includes the misprediction it ends on.

Tools such as `llvm-profgen` and AutoFDO aggregate millions of such ranges, map them to source lines through debug info, and emit a sample profile ([[Profile-Guided Optimization]]). Intel's HWPGO adds a second stream: precise `BR_MISP_RETIRED.ALL_BRANCHES` samples read with `--leading-ip-only` (no LBR needed), which tell the compiler which branches are unpredictable and so should become `cmov` ([Intel HWPGO, 2024](https://intel.com/content/www/us/en/developer/articles/technical/hwpgo.html)). Its recommended command collects both at once:

```bash
perf record -b -e BR_INST_RETIRED.NEAR_TAKEN:uppp,BR_MISP_RETIRED.ALL_BRANCHES:upp \
    -c 1000003 -- ./app
```

The prime period is deliberate: "A prime sampling period is recommended in order to avoid aliasing with execution patterns in the program" ([Intel](https://intel.com/content/www/us/en/developer/articles/technical/hwpgo.html)).

### Reading a Sampled Pc in Practice

*Treat each mechanism's pc as an answer to its own question, and check the neighbourhood before changing code.*

- **Non-precise `cycles`.** Look *backwards* from a hot instruction for the slow producer: a load, a divide, a mispredicted branch. Bakhvalov's advice is to use non-precise events to find the area, then precise events to find the instruction ([easyperf](https://easyperf.net/blog/2018/08/29/Understanding-performance-events-skid)).
- **PEBS `cycles:ppp`.** Close to "next committing": good for stalls, so a hot load usually is the slow load. After a misprediction or front-end stall, the blamed instruction is a bystander; check branch-miss and I-cache events.
- **IBS / SPE.** The pc is exact, but sample counts follow execution frequency. Rank by the latency fields (`perf mem`-style reports, SPE `min_latency`), not by raw sample counts.
- **Event samples.** A histogram of `L1D_MISS:pp` says where misses are, not where time is. Overlapped misses cost little.
- **JIT and inlined code.** Precision in hardware does not fix naming. A precise pc in JIT code still needs a perf map or jitdump, and inlined frames still collapse ([[Sampling Profilers and Safepoint Bias]]).

## ***Where It Is Now***
---
*As of December 2026: every major server ISA has both instruction-level sampling and a branch-record buffer, Linux supports them all, and the compiler toolchains have started treating them as standard PGO inputs.*

- **Intel.** Linux 6.19 (pull of December 1, 2025) brought a "large series to prepare for and implement architectural PEBS," developed for Clearwater Forest and Panther Lake ([patch series](https://lkml.iu.edu/hypermail/linux/kernel/2504.1/11497.html); [6.19 perf pull, as quoted in a reply](https://lkml.iu.edu/2603.1/03010.html)). TPEBS retire latency and LBR branch counters are in perf tools since 6.12 ([Phoronix](https://phoronix.com/news/Linux-6.12-Perf-Tools)). HWPGO ships in the oneAPI compiler from 2024.0 ([Intel](https://intel.com/content/www/us/en/developer/articles/technical/hwpgo.html)).
- **AMD.** Zen 5 IBS gained load-latency filtering ([2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.0/04238.html)); Zen 6 IBS filters (fetch latency, streaming stores, remote socket, hardware privilege filtering) were posted and partly queued in February 2026 ([series](https://lkml.iu.edu/2602.1/08608.html), [tip](https://lkml.iu.edu/2602.3/08820.html)). The Operating Systems notes [[CXL and Memory Tiering]] and [[NUMA]] cover IBS as a page-hotness sensor for the kernel.
- **Arm.** BRBE support merged for Linux 6.17 ([arm64 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02400.html)). LLVM 23.1 (August 2026) lets BOLT read AArch64 profiles from SPE and BRBE ([release notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)), which brings post-link [[Code Layout]] to Arm servers on par with LBR on x86.
- **Research.** TIP and TEA show that time-proportional attribution is cheap in hardware (57 bytes for TIP on BOOM), but no shipping CPU offers it. Production profilers still pick between event-proportional PEBS and instruction-proportional tagging.
- **Fleet profiling.** Whole-host continuous profilers mostly sample with timers and unwind in eBPF rather than use precise events; see [[eBPF Whole-System Profilers]].

## ***Trade-offs & Open Problems***
---
*Precision costs counters, overhead and portability, and none of today's mechanisms answers the time question exactly.*

| Choice | Gains | Costs |
|---|---|---|
| Plain overflow sampling | Any event, any CPU, VMs | Skid, interrupt per sample |
| PEBS / arch-PEBS | Exact eventing pc, buffered, rich records | Limited events and counters; shadowing; event-proportional |
| IBS | Rich per-op data, exact pc | Interrupt per sample; dispatch-proportional; less stable |
| SPE | Rich per-op data, buffered, filtered | Collisions; implementation-defined fields (data source) |
| LBR / BRBE | Exact short paths, block timing | 16 to 32 entries deep; no full stacks ([[Stack Unwinding and Exception Tables]]); vendor-specific |

**Open problems.**

- **Time attribution.** Shipping hardware either names the next committing instruction (fine for stalls, wrong for flushes and drains) or samples by instruction count. TIP's error drops from 9.3% (NCI) to 1.6% with commit-state tracking ([TIP](https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf)), but no vendor has adopted it.
- **Portability of profiles.** LBR, BRS, LbrExtV2, SPE and BRBE differ in depth, fields and filters; a profile pipeline must special-case each ([[Profile-Guided Optimization]]).
- **Virtualization.** A guest sees only what the hypervisor's virtual PMU exposes. Google Cloud, for example, enables a guest PMU only on certain machine series (A4X, C4A, C4, M4) ([GCP PMU overview](https://docs.cloud.google.com/compute/docs/pmu-overview)), and passing Arch LBR through to KVM guests took its own multi-year patch series ([vPMU Arch LBR](https://lkml.iu.edu/hypermail/linux/kernel/2208.3/10416.html)). Tenants without precise events fall back to skidding samples.
- **Trusting weights.** Latency and data-source fields are model-specific and sometimes counter-intuitive ([Weaver](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf)); SPE's data source meaning is implementation defined ([perf-arm-spe(1)](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html)).
- **Sampling bias remains.** Both PEBS and IBS showed location bias in controlled tests ([Sasongko et al.](https://research.hub.ku.edu.tr/items/0c756b73-9012-4e4c-8971-8fa5033dfa5d)); SPE drops colliding samples; prime periods and jitter only reduce aliasing.
- **Security.** Precise records leak addresses and timing, so privilege filtering matters; AMD's Zen 6 RIP filtering exists to let unprivileged users use IBS safely ([Bangoria](https://lkml.iu.edu/2602.1/08608.html)). See [[Spectre Mitigations in Compilers]] for the wider side-channel story.

## ***Resources***
---
*Start with Bakhvalov's skid post for the intuition, the TIP paper for what a pc should mean, then the vendor documents and kernel commits for each mechanism.*

**Papers**
- [ProfileMe](https://research.google/pubs/profileme-hardware-support-for-instruction-level-profiling-on-out-of-order-processors/): Dean, Hicks, Waldspurger, Weihl and Chrysos, MICRO 1997.
- [TIP: Time-Proportional Instruction Profiling](https://folk.idi.ntnu.no/jahre/papers/tip-micro21-postprint.pdf): Gottschall, Eeckhout and Jahre, MICRO 2021; sequel [TEA](https://api.crossref.org/works/10.1145%2F3579371.3589058), ISCA 2023.
- [Precise Event Sampling on AMD versus Intel](https://research.hub.ku.edu.tr/items/0c756b73-9012-4e4c-8971-8fa5033dfa5d): Sasongko, Unat, Chabbi and Kelly, 2023.
- [Multi-level Memory-Centric Profiling on ARM Processors with ARM SPE](https://arxiv.org/pdf/2410.01514): Miksits et al.
- [Advanced Hardware Profiling and Sampling (PEBS, IBS, etc.)](https://web.eece.maine.edu/~vweaver/projects/perf_events/sampling/pebs_ibs_sampling.pdf): Vince Weaver, UMaine tech report, 2016.

**Vendor documents**
- [Instruction-Based Sampling](https://www.amd.com/content/dam/amd/en/documents/archived-tech-docs/white-papers/AMD_IBS_paper_EN.pdf): Paul Drongowski, AMD, 2007.
- [Statistical Profiling Extension for ARMv8-A](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/statistical-profiling-extension-for-armv8-a): Michael Williams, Arm, 2017.
- [Timed PEBS (TPEBS)](https://www.intel.com/content/www/us/en/developer/articles/technical/timed-process-event-based-sampling-tpebs.html) and [HWPGO](https://intel.com/content/www/us/en/developer/articles/technical/hwpgo.html): Intel, 2024.

**Explainers**
- Denis Bakhvalov (easyperf): [Understanding performance events skid](https://easyperf.net/blog/2018/08/29/Understanding-performance-events-skid), [PEBS and LBR](https://easyperf.net/blog/2018/06/08/Advanced-profiling-topics-PEBS-and-LBR), [Precise timing of machine code](https://easyperf.net/blog/2019/04/03/Precise-timing-of-machine-code-with-Linux-perf).

**Linux**
- [perf_event_open(2)](https://www.man7.org/linux/man-pages/man2/perf_event_open.2.html) and [perf-arm-spe(1)](https://man7.org/linux/man-pages/man1/perf-arm-spe.1.html).
- Commits: [precise_ip ABI](https://lkml.iu.edu/hypermail/linux/kernel/1005.0/02481.html), [LBR IP+1 fixup](https://lkml.indiana.edu/hypermail/linux/kernel/1003.1/01091.html), [PREC_DIST for cycles:ppp](https://lore.kernel.org/lkml/tip-4576ceaa56a86bd0c041c204d51c3f3ca582a49c@git.kernel.org/), [PEBS eventing IP](https://lkml.iu.edu/hypermail/linux/kernel/1803.3/01577.html), [Arch LBR](https://lkml.iu.edu/hypermail/linux/kernel/2007.0/03524.html), [AMD BRS](https://lore.kernel.org/lkml/20211111084415.663951-3-eranian@google.com/T/), [AMD LbrExtV2](https://lore.kernel.org/lkml/cover.1660211399.git.sandipan.das@amd.com/T/), [LBR branch counters](https://lkml.iu.edu/2310.3/04871.html), [Arm BRBE](https://tangled.org/tjh.dev/kernel/commit/58074a0fce66c6c97b35ce8a28ed4e7b780f9a8f), [Zen 5 IBS](https://lkml.iu.edu/hypermail/linux/kernel/2502.0/04238.html), [Zen 6 IBS](https://lkml.iu.edu/2602.1/08608.html).

## ***Related Notes***
---
*The compiler passes that consume these samples, the runtime-side profiling story, and the OS notes that use the same hardware.*

- [[Sampling Profilers and Safepoint Bias]] — The software side: when a runtime lets a profiler look, and how JIT code gets names.
- [[eBPF Whole-System Profilers]] — Fleet-wide, agentless profiling built on timer samples and in-kernel unwinding.
- [[Profile-Guided Optimization]] — AutoFDO, CSSPGO and HWPGO turn branch records into compiler profiles.
- [[Code Layout]] — BOLT and Propeller order blocks and functions from LBR, SPE and BRBE profiles.
- [[Branch Lowering and If-Conversion]] — Mispredict samples decide where `cmov` beats a branch.
- [[Microarchitectural Performance Models]] — The out-of-order machine that makes a sampled pc ambiguous.
- [[Instruction Scheduling]] — How the compiler orders a slow instruction and its consumers, which shapes where skid lands.
- [[Data Layout Optimization]] — Data addresses from PEBS, IBS and SPE show which structures miss.
- [[Stack Unwinding and Exception Tables]] — Frame pointers, unwind tables and LBR call-stack mode for call graphs.
- [[CPU Microbenchmarking and Instruction Tables]] — The same counters read in counting mode.
- [[Compiler Benchmarking Methodology]] — Statistics and bias when measuring whole-program timing.
- [[Spectre Mitigations in Compilers]] — Side channels, the flip side of fine-grained timing data.
- [[Kernel Observability and Tracing]] — The Linux perf_events and tracing stack that delivers these samples.
- [[NUMA]] and [[CXL and Memory Tiering]] — IBS and PEBS as page-hotness sensors for memory placement.
