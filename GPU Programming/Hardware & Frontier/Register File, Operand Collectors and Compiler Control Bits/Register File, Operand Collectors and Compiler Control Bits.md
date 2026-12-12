---
tags:
  - gpu-programming
  - hardware
  - microarchitecture
  - register-file
  - sass
  - compilers
  - reverse-engineering
aliases:
  - GPU Register File
  - Operand Collectors
  - Register File Cache
  - Operand Reuse Cache
  - SASS Control Bits
  - Stall Counts and Dependence Barriers
  - Software Dependence Management
status: complete
sources:
  - https://arxiv.org/pdf/2503.20481
  - https://arxiv.org/abs/2503.20481v1
  - https://researchr.org/publication/HuertaSC025
  - https://arxiv.org/pdf/1804.06826v1
  - https://arxiv.org/html/2611.24437v1
  - https://www.cs.utexas.edu/~skeckler/pubs/RF_ISCA_11.pdf
  - https://gpgpu-sim.org/manual/index.php
  - https://arxiv.org/pdf/2401.10082
  - https://arxiv.org/html/2608.19628v1
  - https://www.llvm.org/docs/_sources/AMDGPU/gfx11_delay.rst.txt
  - https://reviews.llvm.org/D128270?id=441061
  - https://gpuopen.com/download/RDNA_Architecture_public.pdf
  - https://www.nvidia.com/content/dam/en-zz/Solutions/products/workstations/nvidia-rtx-a6000-datasheet.pdf
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Warp Registers, Sub-Cores and Banks|Warp Registers, Sub-Cores and Banks]]
    - [[#Hazards and Two Kinds of Latency|Hazards and Two Kinds of Latency]]
    - [[#How Much Operand Bandwidth an FFMA Needs|How Much Operand Bandwidth an FFMA Needs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Control Field in a 128-Bit Instruction|The Control Field in a 128-Bit Instruction]]
    - [[#Stall Counts and Yield|Stall Counts and Yield]]
    - [[#Dependence Counters Instead of a Scoreboard|Dependence Counters Instead of a Scoreboard]]
    - [[#Banks, Read Ports and the Allocate Stage|Banks, Read Ports and the Allocate Stage]]
    - [[#The Register File Cache and Reuse Flags|The Register File Cache and Reuse Flags]]
    - [[#Write-Back Conflicts|Write-Back Conflicts]]
    - [[#Why Software Dependence Management Wins|Why Software Dependence Management Wins]]
    - [[#Reading Control Bits Yourself|Reading Control Bits Yourself]]
    - [[#The Hidden Mark Field - Barrier Exemption and Warp Priority|The Hidden Mark Field: Barrier Exemption and Warp Priority]]
    - [[#AMD's Different Split|AMD's Different Split]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Modern NVIDIA cores feed their math units from a small, banked register file, and the compiler, not a hardware scoreboard, plans when each instruction may issue. Knowing this explains bank-conflict stalls, `.reuse` flags in SASS and why simulators built on designs over 15 years old miss real timing by 27–32%.*

- **The register file is huge and slow to port.** Each SM holds 65,536 32-bit registers (256 KiB), split across four sub-cores; each sub-core's share sits in **two banks**, each with one 1024-bit read port and one 1024-bit write port ([Huerta et al., MICRO 2025](https://arxiv.org/pdf/2503.20481)).
- **No operand collector on modern NVIDIA cores.** The textbook design (collector units that buffer operands while an arbiter dodges bank conflicts) is what [[GPU Architecture Simulators|GPGPU-Sim]] models. UPC's reverse engineering of Ampere found instead an **Allocate** stage that reserves read ports for three cycles, plus a tiny **register file cache** steered by compiler **reuse bits** ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).
- **The compiler manages hazards.** Every SASS instruction carries a 4-bit **stall count**, a **yield** bit and fields for six per-warp **dependence counters** (SB0–SB5) that track loads and other variable-latency work; `ptxas` fills them in ([[PTX and SASS]]; [Jia et al., 2018](https://arxiv.org/pdf/1804.06826v1)).
- **It is cheaper and faster than a hardware scoreboard.** Control bits cost 41 bits of state per warp versus 2,324 for a scoreboard, and modelled performance is 3% better ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).
- **Where it is now (Dec 2026):** a Nov 2026 study decoded a 3-bit field that NVIDIA's own libraries set hundreds of thousands of times but `nvcc` never emits: it lets loads run past a pending barrier and sets warp priority, worth up to 31.9% on one kernel and 3.6% end-to-end on H20 ([Wang et al., Nov 2026](https://arxiv.org/html/2611.24437v1)).

## ***The Problem***

---

*A GPU core must read three 1024-bit operands per instruction every cycle, and building a register file with that many ports would cost too much area and energy. Something has to give: banks, a cache, or the compiler's planning.*

A GPU sub-core keeps the registers of many resident warps on chip at once, which is how it hides latency ([[Occupancy and Latency Hiding]]). That makes the register file large (256 KiB per SM), and a multi-ported SRAM of that size is expensive. So the file is built from **banks** with one read port each, and any instruction whose sources collide in one bank waits.

The second half of the problem is **hazards**. A warp that issues `FFMA R10, R2, R11, R12` right after a load into `R2` must not read `R2` before the load writes it. CPUs and early GPUs track this in hardware with a **scoreboard**: a table of pending writes checked at issue. With dozens of warps per SM, each owning up to 255 registers, a full scoreboard is big, and it sits on the issue path where every cycle counts.

NVIDIA's answer, which it has never documented, splits the work: the hardware keeps only small counters and a two-bank file, and `ptxas` encodes in each instruction how long to wait, which counters to watch and which operands to keep cached. The cost is that performance depends on details a programmer cannot see without decoding the machine code ([[PTX and SASS]]).

## ***Foundations***

---

*Three ideas carry the rest of the note: a warp register is 32 lanes wide, hazards come in fixed-latency and variable-latency kinds, and operand demand outruns read ports.*

### Warp Registers, Sub-Cores and Banks

| Term | Meaning | Ampere numbers ([Huerta et al.](https://arxiv.org/pdf/2503.20481)) |
|---|---|---|
| Register (per thread) | One 32-bit value a thread names as `R7` | Up to 255 per thread ([[Register Pressure and Spilling]]) |
| Warp register | `R7` for all 32 threads at once: 32 × 32 = 1024 bits | 2,048 per SM |
| Sub-core | One of four SM partitions with its own scheduler, register file and units | 512 warp registers (64 KiB) each |
| Bank | A slice of a sub-core's file with its own ports | 2 per sub-core, one 1024-bit read and one 1024-bit write port each |
| Bank mapping | Which bank holds `Rn` | Not stated by the paper; its tests fit "register index mod 2", as Citadel found on Volta ([Jia et al.](https://arxiv.org/pdf/1804.06826v1)) |

In plain words: when a warp reads `R7`, one bank delivers all 32 lanes' copies of `R7` in one wide access. Two operands in the same bank need two accesses, one per cycle.

Older generations were banked differently. Citadel's microbenchmarks found **four 32-bit-wide banks** on Kepler, Maxwell and Pascal and **two 64-bit-wide banks** on Volta, where "the bank of a register is the register's index modulo 2" ([Jia et al., 2018](https://arxiv.org/pdf/1804.06826v1)).

### Hazards and Two Kinds of Latency

| Hazard | Example | Danger |
|---|---|---|
| RAW (read after write) | `LDG R2` then `FFMA …, R2, …` | Consumer reads the old `R2` |
| WAW (write after write) | Two writes to `R2` that finish out of order | Final value is the older one |
| WAR (write after read) | `STG [R4], R2` then `MOV R2, 0` | The store sends the new `R2` |

Instructions split cleanly by how predictable their latency is:

- **Fixed latency:** integer and FP math, `MOV`, uniform-datapath ops. The compiler knows how many cycles they take, so it can count cycles itself.
- **Variable latency:** global, shared and texture memory and special-function (SFU) work. Timing depends on caches and contention, so the compiler cannot count; it needs a signal from the hardware ([Huerta et al.](https://arxiv.org/pdf/2503.20481); [Wang et al.](https://arxiv.org/html/2611.24437v1)).

### How Much Operand Bandwidth an FFMA Needs

A fused multiply-add reads three warp registers. If a sub-core issues one warp-wide FFMA per cycle, the bytes it must read per cycle are:

$$
B_{\text{need}} = 3 \times 32 \times 4\ \text{B} = 384\ \text{B/cycle}
$$

Two banks with one 1024-bit (128 B) read port each supply:

$$
B_{\text{supply}} = 2 \times 128\ \text{B} = 256\ \text{B/cycle}
$$

In plain words: the file alone falls one operand short every cycle. The gap is closed by the register file cache (an operand served from it needs no port) and by instructions with fewer sources.

**Worked example, RTX A6000.** The datasheet gives 10,752 FP32 lanes and 38.7 TFLOPS, so the boost clock is $38.7 \times 10^{12} / (2 \times 10{,}752) \approx 1.80$ GHz ([datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/products/workstations/nvidia-rtx-a6000-datasheet.pdf)). At peak that is $10{,}752 / 32 = 336$ warp-FFMAs per cycle across the chip:

$$
336 \times 384\ \text{B} \times 1.80 \times 10^{9}\ \text{s}^{-1} \approx 232\ \text{TB/s}
$$

That is about **300×** the card's 768 GB/s of DRAM bandwidth. Registers are by far the fastest memory on the chip, and still the file must be banked and cached to keep up.

## ***How We Got Here***

---

*NVIDIA moved hazard tracking from hardware to the compiler over a decade, while academic simulators kept modelling the older hardware-heavy design.*

```mermaid
timeline
    title Register file and scheduling control on NVIDIA GPUs
    Late 2000s : Operand collector designs in NVIDIA patents, modelled by GPGPU-Sim
    2011 : Gebhart et al. propose a compiler-visible register file cache and two-level scheduling
    2012 : Kepler puts a control word before every 7 instructions
    2014-2016 : Maxwell and Pascal, 4 x 32-bit banks, reuse flags, a control word per 3 instructions
    2017 : Volta, 2 x 64-bit banks, control bits inside each 128-bit instruction
    2018 : Citadel decodes Volta and gains 15.4% by hand-fixing bank conflicts
    2023 : UPC shows Accel-Sim's core model differs from real hardware
    2025 : UPC reverse-engineers Ampere cores at MICRO
    2026 : A hidden 3-bit mark field decoded; thread-register decoupling proposed
```

- **Operand collectors (around 2009).** GPGPU-Sim's register file follows "various NVIDIA patents": collector units buffer each instruction's operands, and an arbiter grants up to four non-conflicting bank reads per cycle, with write-back taking priority, to provide "the appearance of a multiported register file" from single-ported banks ([GPGPU-Sim manual](https://gpgpu-sim.org/manual/index.php)).
- **2011, register file caching.** NVIDIA Research and UT Austin measured that "up to 70% of values are read only once" and up to 40% are read once within three instructions of being produced. A six-entry-per-thread register file cache with a two-level warp scheduler cut register file energy by 36% with negligible slowdown; the file was then about 15% of SM power ([Gebhart et al., ISCA 2011](https://www.cs.utexas.edu/~skeckler/pubs/RF_ISCA_11.pdf)).
- **2012-2016, control words.** Kepler bundled one control word with 7 instructions; Maxwell and Pascal bundled one with 3, holding 21 bits per instruction: 4 reuse flags, a 6-bit wait mask, 3-bit read and write barrier indices, a yield flag and 4 stall bits ([Jia et al., 2018](https://arxiv.org/pdf/1804.06826v1)).
- **2017, Volta.** Control bits moved inside each 128-bit instruction with the same 21-bit layout. Citadel rewrote a small matrix-multiply kernel's SASS to avoid bank conflicts and use the reuse cache, raising it from 132.05 to 152.43 GFLOP/s per SM (+15.4%) over `nvcc` 9.0 ([Jia et al.](https://arxiv.org/pdf/1804.06826v1); worked in [[PTX and SASS#Inside a SASS Instruction|PTX and SASS]]).
- **2023-2025, UPC's audit.** Huerta, Abaie Shoushtary, Cruz and González showed Accel-Sim's front end, register file and dependence model differ from modern NVIDIA cores ([CAMS 2023](https://arxiv.org/pdf/2401.10082)), then reverse-engineered Ampere's issue logic, register file and cache, published at MICRO 2025 as "Dissecting and Modeling the Architecture of Modern GPU Cores" ([researchr](https://researchr.org/publication/HuertaSC025); [arXiv](https://arxiv.org/pdf/2503.20481)).

## ***How It Works***

---

*This section follows one instruction from issue to write-back on an Ampere sub-core, as UPC and Citadel reconstructed it, and ends with what 2026 work added and how AMD differs.*

```mermaid
flowchart LR
    subgraph Issue["Issue (per sub-core)"]
        F["Fetch / decode<br/>instruction buffer"] --> S{"Eligible?<br/>stall count = 0<br/>waited SB counters clear"}
    end
    S -- "fixed latency" --> C["Control"] --> A["Allocate<br/>reserve RF read ports<br/>for 3 cycles"]
    A --> R["Read 2 banks<br/>+ register file cache"]
    R --> X["Execute"]
    S -- "variable latency" --> Q["Memory / SFU queue"] --> R2["Read operands"] --> M["LSU, SFU, TEX"]
    X --> W["Write-back<br/>(result queue, bypass)"]
    M -- "decrement SB counter" --> W
```

### The Control Field in a 128-Bit Instruction

Since Volta every SASS instruction is one 128-bit word. A Nov 2026 study gives the bit positions ([Wang et al.](https://arxiv.org/html/2611.24437v1)):

```mermaid
packet-beta
  0-31: "Opcode and operands"
  32-63: "Opcode and operands"
  64-95: "Opcode and operands"
  96-104: "Operands (end)"
  105-108: "Stall"
  109: "Y"
  110-112: "Write SB"
  113-115: "Read SB"
  116-121: "Wait mask"
  122-124: "Reuse / mark"
  125-127: "?"
```

| Field | Bits | Width | Job |
|---|---|---|---|
| Stall count | 108:105 | 4 | Cycles before this warp may issue again (0–15) |
| Yield | 109 | 1 | Whether the scheduler should switch warps after this instruction |
| Write SB | 112:110 | 3 | Counter to increment at issue and decrement at write-back (RAW/WAW) |
| Read SB | 115:113 | 3 | Counter to increment at issue and decrement once sources are read (WAR) |
| Wait mask | 121:116 | 6 | Which of SB0–SB5 must be zero before this instruction issues |
| Reuse flags / mark | 124:122 | 3 | Cache these source operands (arithmetic, yield unset), otherwise a scheduling mark |

Citadel counted **four** reuse flags, one per source slot, in the same 21-bit section ([Jia et al.](https://arxiv.org/pdf/1804.06826v1)). Wang et al. describe three at bits 124:122 and leave bits 125–127 undescribed, so the fourth flag most likely sits at bit 125; neither paper states that directly.

### Stall Counts and Yield

For fixed-latency work the compiler simply counts. Huerta et al. describe the stall count as the producer's latency minus the instructions placed between producer and first consumer. Each warp has a counter loaded from the field at issue that drops by one per cycle, and the warp cannot issue until it reaches zero ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

Suppose a math instruction takes 4 cycles to produce its result and the compiler places one independent instruction after it, before the consumer:

$$
\text{stall}_{\text{producer}} + \text{stall}_{\text{middle}} \ge 4
$$

In plain words: the stall counts on the instructions in between must add up to at least the producer's latency. If the middle instruction issues 1 cycle after the producer and the consumer 3 cycles after that, the consumer sees the result just in time, with no checking hardware at all. If `ptxas` got the latency wrong, the program would read stale data; Citadel used exactly that to measure latencies, lowering a stall count until results broke ([[GPU Microbenchmarking]]).

The **yield** bit tells the scheduler to switch to another warp next cycle. UPC found the issue scheduler is "greedy then youngest": it keeps issuing from the same warp while it is eligible and, on a switch, picks the youngest eligible warp, a policy they name CGGTY (compiler-guided greedy then youngest). A yield with no other warp ready costs a one-cycle bubble ([Huerta et al.](https://arxiv.org/pdf/2503.20481)). Citadel adds that once the scheduler switches warps, the next instruction's reuse flags no longer work ([Jia et al.](https://arxiv.org/pdf/1804.06826v1)).

### Dependence Counters Instead of a Scoreboard

Variable-latency work needs a signal, and NVIDIA uses six small per-warp counters, SB0–SB5, each up to 63 ([Huerta et al.](https://arxiv.org/pdf/2503.20481)):

1. At issue, an instruction increments the counter named in its write field, its read field, or both.
2. When a load's data is written to the register file, its write counter drops by one; when a store has read its source registers, its read counter drops by one.
3. A consumer lists the counters it needs in its wait mask and cannot issue until each is zero.

A short illustrative sequence (hand-written, not compiler output):

```text
LDG.E  R2, [R4.64]        ; write SB0: SB0 = 1 until the load returns
IMAD   R6, R7, R8, R9     ; independent, waits on nothing, issues at once
FFMA   R10, R2, R11, R12  ; wait mask {SB0}: holds until SB0 = 0
```

- Line 1: the load issues and bumps SB0. The warp keeps going.
- Line 2: independent work hides some of the load's latency ([[Occupancy and Latency Hiding]]).
- Line 3: needs `R2`, so it waits for SB0 to drain. In Nsight Compute this wait shows up as a "Long Scoreboard" stall.

Two details matter in practice. The increment lands "the cycle after issuing the producer", so a producer whose consumer sits right after it needs a stall count of 2. And because a counter counts, several loads can share one: `DEPBAR.LE SB1, 0x3` waits until at most 3 of the loads tracked by SB1 are still outstanding, the pattern a multi-stage software pipeline in a [[Tiled Matrix Multiplication (GEMM)|GEMM]] kernel needs to wait for only the oldest of several in-flight loads ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

### Banks, Read Ports and the Allocate Stage

The textbook operand collector lets an instruction wait in a collector unit until all its operands trickle in. UPC argue Ampere has none, because collector units would make fixed latency impossible to guarantee, and the compiler's stall counts depend on fixed latency ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

Instead, after **Control**, a fixed-latency instruction enters **Allocate**, which reserves register-file read ports for the next three cycles. Every fixed-latency instruction takes three read cycles, even an `FADD` with two sources. If the ports are not free, the instruction holds and the pipeline inserts bubbles: two back-to-back instructions see 0 to 2 bubbles depending on which banks their operands sit in. Variable-latency instructions skip Allocate and wait in a queue; fixed-latency instructions win port conflicts ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

| Design | Who handles bank conflicts | Latency fixed? | Modelled by |
|---|---|---|---|
| Operand collector | Hardware arbiter; instruction waits in a collector | No | GPGPU-Sim, Accel-Sim |
| Allocate stage (Ampere, per UPC) | Compiler places operands; hardware stalls issue a few cycles | Yes | UPC's model |

### The Register File Cache and Reuse Flags

The **register file cache** (RFC, called the reuse cache in Citadel's work) holds recently read operands so a later instruction can skip the bank read. On Ampere it has one entry per bank per sub-core, each holding three 1024-bit values, one per source position: six warp-wide values, 768 bytes per sub-core ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

The rules are strict, which is why the compiler, not the hardware, decides:

- A value is cached only if the operand's **reuse bit** is set in the instruction that reads it.
- A later instruction hits only if it is from the **same warp**, names the **same register** and uses it in the **same operand position** (first, second or third source).
- A cached value "is unavailable after a read request arrives to the same bank and operand position, regardless of whether it hits."
- A warp switch makes the next instruction's reuse flags ineffective ([Jia et al.](https://arxiv.org/pdf/1804.06826v1)).

In SASS the flags appear as a `.reuse` suffix on operands. A register-tiled matrix-multiply inner loop is the classic case: one `A` fragment register feeds several FFMAs in a row in the same position, so only the first reads the bank.

How much it matters, from UPC's model of the RTX A6000:

| Configuration | MAPE vs hardware | Speed-up vs baseline |
|---|---|---|
| 1 read port per bank, RFC on (real design) | 13.98% | 1.00× |
| 1 read port, RFC off | 16.05% | 0.984× |
| 2 read ports, RFC off | 13.38% | 1.012× |
| Ideal register file | 13.57% | 1.013× |

On average the RFC is worth under 2%, but compute-dense kernels feel it: a CUTLASS SGEMM runs at 0.79× without it, and a peak-FLOPS microbenchmark would run 1.44× faster with two read ports per bank and no RFC ([Huerta et al.](https://arxiv.org/pdf/2503.20481)).

### Write-Back Conflicts

Each bank also has one write port. When a load and a fixed-latency instruction finish in the same cycle on the same bank, the load is delayed one cycle. Two fixed-latency results that collide are not delayed, which implies a small result queue and bypassing ([Huerta et al.](https://arxiv.org/pdf/2503.20481)). Accel-Sim did not model write-back conflicts at all ([CAMS 2023](https://arxiv.org/pdf/2401.10082)).

### Why Software Dependence Management Wins

UPC modelled a hardware scoreboard in place of control bits and compared ([Huerta et al.](https://arxiv.org/pdf/2503.20481)):

| Scheme | State per warp | State per SM | Area overhead | Speed-up |
|---|---|---|---|---|
| Control bits (NVIDIA) | 41 bits | 1,968 bits | 0.09% | 1.00× |
| Scoreboard, 63 consumers | 2,324 bits | 111,552 bits | 5.32% | 0.97× |

In plain words: the scoreboard needs about 57× more state per warp, ran 3% slower in the model, and matched the real GPU less well (14.87% vs 13.98% MAPE).

```mermaid
xychart-beta
    title "Cycle error vs real GPUs (MAPE %, lower is better)"
    x-axis ["RTX 3080", "3080 Ti", "3090", "A6000", "2080 Ti"]
    y-axis "MAPE %" 0 --> 35
    bar [27.95, 28.19, 28.5, 32.22, 26.67]
    line [17.15, 18.0, 17.93, 13.98, 19.73]
```

Bars are Accel-Sim, the line is UPC's model with the register file, RFC, issue policy and control bits above ([Huerta et al., Table 4](https://arxiv.org/pdf/2503.20481)). On the A6000 the gap is 18.24 percentage points.

### Reading Control Bits Yourself

`cuobjdump -sass` prints each instruction's two 64-bit words in hex. Bits 127:105 are the top 23 bits of the second word, so a few shifts decode them:

```python
hi = 0x000fc40000000f00          # second (high) 64-bit word of one instruction
c = hi >> 41                     # bits 127:105 of the instruction
stall = c & 0xF                  # bits 108:105
yld   = (c >> 4) & 1             # bit 109
wsb   = (c >> 5) & 7             # bits 112:110, write counter
rsb   = (c >> 8) & 7             # bits 115:113, read counter
wait  = (c >> 11) & 0x3F         # bits 121:116, wait mask
reuse = (c >> 17) & 0x7          # bits 124:122
print(stall, yld, wsb, rsb, bin(wait), bin(reuse))   # 2 0 7 7 0b0 0b0
```

- Line 1: an example high word; paste one from your own `cuobjdump` output.
- Line 2: shifting right by 41 (105 − 64) drops the operand bits and leaves the control field.
- Lines 3–8: mask out each field at the positions in [[#The Control Field in a 128-Bit Instruction|the table above]].
- Output: stall 2, no reuse, no wait, and both counter fields set to 7. Only SB0–SB5 exist, so 7 reads as "no counter" (an inference from the six-counter design).

Tools that disassemble with control codes shown, and rewrite them, are covered in [[PTX and SASS]] and [[Binary Instrumentation with NVBit]].

### The Hidden Mark Field - Barrier Exemption and Warp Priority

Only arithmetic instructions with the yield bit unset use bits 124:122 as reuse flags; every other instruction holds a **mark** there. Wang et al. found four ([Wang et al., Nov 2026](https://arxiv.org/html/2611.24437v1)):

| Mark | Bits | Effect |
|---|---|---|
| exempt | 101 | May issue while a deferred `BAR.SYNC.DEFER_BLOCKING` is pending, "a hardware realization of the fuzzy barrier" |
| start | 001 | Raise this warp to high priority |
| tile | 010 | Drop to low priority after the tile |
| end | 100 | Return to normal priority (low after tile) |

- **What exempt frees:** instructions on blocked pipelines (LSU, SFU, TEX, TMA, `wgmma` and others) can start early. It does not bypass stall counts or counter waits, and `MEMBAR` can never be released. On H20, marking two loads moved a dependent shared-memory store 733 cycles earlier.
- **Who uses it:** exempt appears 503,175 times in NVIDIA's libraries, including cuBLAS GEMMs; start/end appear 2,085 times in cuDNN convolutions; across 25,806 cubins, `nvcc`-compiled code never contains a mark.
- **Payoff:** up to 31.9% on an imbalanced EmbeddingBag kernel, 21% on BlackScholes with tile and end, up to 5.4% on vLLM Marlin MoE kernels and up to 3.6% end-to-end decode on H20 with llama.cpp. Tested on Ampere, Ada, Hopper and Blackwell (H20, H100, A800, RTX 4090, RTX PRO 6000, GB10).

### AMD's Different Split

AMD GPUs keep hardware dependency checks: RDNA exposes "5 cycles of latency … (automatic dependency check in hardware)" that other waves can fill ([RDNA architecture, 2019](https://gpuopen.com/download/RDNA_Architecture_public.pdf)). From RDNA 3 (GFX11) the compiler adds `s_delay_alu` hints naming which earlier VALU, transcendental or scalar instruction the next one depends on, "to avoid stalls" ([LLVM gfx11 docs](https://www.llvm.org/docs/_sources/AMDGPU/gfx11_delay.rst.txt); [LLVM D128270](https://reviews.llvm.org/D128270?id=441061)). GPGPU-Sim's manual notes AMD's register files are banked too, with the compiler responsible for avoiding bank conflicts ([manual](https://gpgpu-sim.org/manual/index.php)). See [[ROCm and HIP]].

| | NVIDIA (Volta–Blackwell) | AMD RDNA 3+ |
|---|---|---|
| Fixed-latency hazards | Compiler stall counts; no hardware check | Hardware check; compiler adds `s_delay_alu` hints |
| Register bank conflicts | Compiler placement plus reuse flags | Compiler responsibility (per GPGPU-Sim's manual) |

## ***Where It Is Now***

---

*As of December 2026 everything known here comes from reverse engineering, and each new study still finds fields and behaviours nobody had modelled.*

- **No vendor documentation.** NVIDIA does not publish SASS encodings, register banking or the issue policy. The Ampere picture comes from UPC's 2025 study of Ampere and Turing ([Huerta et al.](https://arxiv.org/pdf/2503.20481)); this run's searches (Dec 2026) found no study of Hopper or Blackwell cores at the same depth.
- **The control field is not fully decoded.** Wang et al.'s Nov 2026 paper decoded the mark field across four generations and released an optimizer that inserts marks after `ptxas`; they leave 3 of the 23 control bits undescribed ([Wang et al.](https://arxiv.org/html/2611.24437v1)).
- **Simulators are adopting the new model.** UPC's core model (Allocate stage, RFC, CGGTY issue, control bits) cut A6000 error from 32.22% to 13.98% and carried over to Turing; see [[GPU Architecture Simulators]] for where Accel-Sim and newer simulators stand.
- **Register files under pressure from tensor cores.** Hopper's `setmaxnreg` moves registers between warpgroups at run time, and Blackwell moves tensor-core accumulators into separate tensor memory ([[Register Pressure and Spilling]]; [[Blackwell Architecture]]). An Aug 2026 proposal, FIBER, goes further: it lets lightweight execution contexts share the SM's register file instead of owning private registers, using 13 unused SASS bits for extra operand addressing. In simulation it reports 1.8× on Hopper and 2.09× on Blackwell for W4A16 LLM serving at about 0.07% area ([Liu et al., 2026](https://arxiv.org/html/2608.19628v1)); it is a research design, not hardware.

## ***Trade-offs & Open Problems***

---

*Moving hazard tracking into the compiler buys area and speed but ties correctness to undocumented latencies and leaves performance on the table that only binary rewriting can recover.*

| Choice | Gains | Costs |
|---|---|---|
| Compiler stall counts | No hazard hardware on the issue path; 57× less state than a scoreboard | Binary must match the chip's exact latencies; one reason SASS is not portable across generations ([[PTX and SASS]]) |
| Counters shared by many loads | Express "wait for all but the newest N" | Only six per warp; too few forces false waits |
| Two banks, one read port each | Small, low-energy file | Operand placement matters; 0–2 bubbles per conflict |
| Tiny RFC, compiler-steered | Closes the operand bandwidth gap cheaply | Same-position, same-warp rule; any warp switch loses it |
| Fixed 3-cycle read (no collector) | Fixed latency the compiler can count | Two-source instructions pay as much as three-source ones |

Open problems:

- **Hidden performance.** NVIDIA's libraries set the mark field; user code compiled with `nvcc` does not. Anyone outside NVIDIA can only add it by post-`ptxas` binary rewriting, with correctness checked by test suites ([Wang et al.](https://arxiv.org/html/2611.24437v1)).
- **Simulation fidelity on new cores.** Hopper and Blackwell add TMA, `wgmma` and tensor memory; how they interact with the counters and read ports is not covered by UPC's Ampere study.
- **Instrumentation and tracing.** Tools that insert code must keep stall counts and counters valid around the inserted code, and trace-driven simulators need the control bits to replay timing ([[Binary Instrumentation with NVBit]]).
- **Energy.** Register file energy (about 15% of SM power in 2011's estimate) motivated the RFC; modern figures are not public ([Gebhart et al.](https://www.cs.utexas.edu/~skeckler/pubs/RF_ISCA_11.pdf)).

## ***Resources***

---

*Read UPC's paper first for the modern core, Citadel's for the encoding history, and Wang et al. for the newest field.*

- [Dissecting and Modeling the Architecture of Modern GPU Cores](https://arxiv.org/pdf/2503.20481): Huerta, Abaie Shoushtary, Cruz, González (UPC), MICRO 2025, pp. 369–384 ([venue](https://researchr.org/publication/HuertaSC025); arXiv title "Analyzing Modern NVIDIA GPU cores"). Issue policy, Allocate stage, register file and its cache, control bits, scoreboard comparison.
- [Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking](https://arxiv.org/pdf/1804.06826v1): Jia, Maggioni, Staiger, Scarpazza (Citadel), 2018. Register banks across generations, reuse cache, control-word layouts.
- [Dissecting an Unexplored SASS Control-Code Field](https://arxiv.org/html/2611.24437v1): Wang, Luo, Li, Liu, Wang, Chen (HKUST Guangzhou, Tsinghua), Nov 2026. Bit layout, barrier exemption and warp-priority marks.
- [Energy-efficient Mechanisms for Managing Thread Context in Throughput Processors](https://www.cs.utexas.edu/~skeckler/pubs/RF_ISCA_11.pdf): Gebhart et al., ISCA 2011. Register value lifetimes, the register file cache idea.
- [GPGPU-Sim manual](https://gpgpu-sim.org/manual/index.php): the operand collector model most academic work still assumes.
- [Analyzing and Improving Hardware Modeling of Accel-Sim](https://arxiv.org/pdf/2401.10082): Huerta et al., CAMS 2023. Where the old model diverges.
- [A Thread-Register Decoupled GPU Execution Model (FIBER)](https://arxiv.org/html/2608.19628v1): Liu et al., 2026. A research design for shared register files.
- [LLVM AMDGPU gfx11 `s_delay_alu`](https://www.llvm.org/docs/_sources/AMDGPU/gfx11_delay.rst.txt): AMD's compiler-hint approach.
- [RTX A6000 datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/products/workstations/nvidia-rtx-a6000-datasheet.pdf): figures for the worked example.

## ***Related Notes***

---

*The notes that explain the instruction encoding, the tools that read it and the kernels it shapes.*

- [[PTX and SASS]] — The ISA layers; the control field and Citadel's bank-conflict rewrite.
- [[GPU Architecture Basics]] — SMs, sub-cores and warp schedulers.
- [[Occupancy and Latency Hiding]] — Why the file holds so many warps, and the "Long Scoreboard" stall reason.
- [[Register Pressure and Spilling]] — How many registers a thread gets and `setmaxnreg`.
- [[Uniform Registers and the Uniform Datapath]] — The second, warp-wide register file beside this one.
- [[GPU Architecture Simulators]] — Operand-collector models and UPC's corrected core.
- [[GPU Microbenchmarking]] — How latencies, banks and fields are measured.
- [[Binary Instrumentation with NVBit]] — Tools that must preserve control bits.
- [[Profiling with Nsight Compute and Nsight Systems]] — Stall reasons that map onto these mechanisms.
- [[Tiled Matrix Multiplication (GEMM)]] — The kernel where reuse flags and bank placement matter most.
- [[Shared Memory and Bank Conflicts]] — The other kind of bank conflict, in shared memory.
- [[Tensor Cores]] and [[Blackwell Architecture]] — Operand supply moving out of the register file.
- [[Warp Specialization]] — Producer and consumer warps that trade registers.
- [[ROCm and HIP]] — AMD's hardware-checked alternative.
- [[Register Allocation]] and [[Instruction Scheduling]] — The compiler passes that set these bits, in general form.
