---
tags:
  - gpu-programming
  - tools
  - simulation
  - computer-architecture
  - performance-models
  - accel-sim
  - gpgpu-sim
aliases:
  - GPU Simulators
  - GPU Simulation
  - Accel-Sim
  - GPGPU-Sim
  - Cycle-Level GPU Simulation
status: complete
sources:
  - https://pages.cs.wisc.edu/~chen-han/doc/GPGPU-Sim_Manual.html
  - https://people.ece.ubc.ca/aamodt/publications/papers/bibtex-gpgpusim_ispass09.txt
  - https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf
  - https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf
  - https://accel-sim.github.io/
  - https://github.com/accel-sim/accel-sim-framework
  - https://github.com/accel-sim/accel-sim-framework/releases
  - https://arxiv.org/html/2608.22602v1
  - https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus
  - https://github.com/NVlabs/NVBit/blob/master/README.md
  - https://research.nvidia.com/publication/2021-02_need-speed-experiences-building-trustworthy-system-level-gpu-simulator
  - https://ar5iv.arxiv.org/html/1811.02884
  - https://doi.org/10.1145/3307650.3322230
  - https://www.gem5.org/documentation/general_docs/gpu_models/gpufs
  - https://www.arxiv.org/abs/2501.18113
  - https://arxiv.org/html/2401.10082v1
  - https://arxiv.org/abs/2503.20481v1
  - https://researchr.org/publication/HuertaSC025
  - https://www.arxiv.org/abs/2502.14691
  - https://engineering.purdue.edu/tgrogers/publication/avalos-micro-2021
  - https://www.comp.nus.edu.sg/~tcarlson/pdfs/liu2023pafssmfgw.pdf
  - https://seonjinna.github.io/assets/pdf/MICRO25_stem_root.pdf
  - https://arxiv.org/abs/2603.00551v1
  - https://arxiv.org/pdf/2605.00555
  - https://ejchung0406.github.io/assets/pdf/macsim-ispass26.pdf
  - https://people.ece.ubc.ca/aamodt/papers/lew.ispass2019.pdf
  - https://gainsight.stanford.edu/backend/gpu-sim.html
  - https://en.wikipedia.org/wiki/Hopper_(microarchitecture)
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Functional Versus Timing Simulation|Functional Versus Timing Simulation]]
    - [[#Execution-Driven Versus Trace-Driven|Execution-Driven Versus Trace-Driven]]
    - [[#The Machine Description|The Machine Description]]
    - [[#How Accuracy Is Reported|How Accuracy Is Reported]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Simulators at a Glance|The Simulators at a Glance]]
    - [[#Accel-Sim's Pipeline|Accel-Sim's Pipeline]]
    - [[#Tracing SASS with NVBit|Tracing SASS with NVBit]]
    - [[#Inside the Timing Model|Inside the Timing Model]]
    - [[#Tuning and Correlating Against Hardware|Tuning and Correlating Against Hardware]]
    - [[#Modelling Hopper's Asynchronous Machinery|Modelling Hopper's Asynchronous Machinery]]
    - [[#Worked Example - How Slow Is Slow|Worked Example - How Slow Is Slow]]
    - [[#Making It Tractable - Sampling and Parallelism|Making It Tractable - Sampling and Parallelism]]
    - [[#AMD GPUs - MGPUSim and gem5|AMD GPUs - MGPUSim and gem5]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
    - [[#Why New GPUs Lack Machine Descriptions|Why New GPUs Lack Machine Descriptions]]
    - [[#Other Limits|Other Limits]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A GPU architecture simulator runs a real program on a software model of a GPU, cycle by cycle, so architects can test hardware that does not exist yet and see exactly where every cycle went. It is the most detailed way to predict GPU performance and the slowest by about seven orders of magnitude.*

- **What it is:** a program that models an SM's fetch, issue, register file, execution units and memory pipeline, plus the caches, interconnect and DRAM, and advances them one clock at a time while a workload runs on top.
- **Who uses it:** computer architects (ISCA, MICRO, HPCA papers), GPU vendors' internal teams, and increasingly people studying kernels that real profilers cannot see inside.
- **The open-source standard:** **GPGPU-Sim** (UBC, 2009) provides the cycle-level timing model; **Accel-Sim** (Purdue and UBC, ISCA 2020) wraps it with a SASS tracer built on **[[Binary Instrumentation with NVBit|NVBit]]**, a tuner and a correlator. Accel-Sim 1.x reached 15% mean absolute cycle error on a V100 against 94% for GPGPU-Sim 3.x ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)).
- **Two ways to feed it:** *execution-driven* simulators emulate the program's instructions themselves; *trace-driven* ones replay instructions and addresses recorded on a real GPU. Tracing the real machine ISA (SASS) instead of emulating PTX halved Accel-Sim's error on Volta, 34% to 15%.
- **The cost:** Accel-Sim 2.0 simulates about 27.5 thousand warp instructions per second ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)). An H100 can issue around a trillion. One second of GPU time takes months to simulate, which is why kernel sampling (PKA, Photon, STEM, GCL-Sampler) matters as much as the simulator.
- **Now (Nov 2026):** Accel-Sim 2.0 (Aug 2026) is the first open release with full Hopper support (TMA, WGMMA, `mbarrier`, clusters), at 13.5% error on H100; its paper reports 8.9% on B200, but the public release still lists Blackwell as experimental. gem5 models AMD MI300X. Every new GPU still starts without a public machine description.

## ***The Problem***
---
*Hardware designers must predict performance for chips that do not exist, and software people sometimes need to see inside a chip that does. Real hardware answers neither question.*

| Question | Why hardware cannot answer it | Why a formula is not enough |
|---|---|---|
| Would a bigger L2, a different warp scheduler or a new interconnect help? | The chip is not built yet | Interactions between caches, schedulers and queues are what the question is about |
| Why is this kernel slow, cycle by cycle? | Profilers sample counters; they do not show every warp's state every cycle | A model only knows what it was told to model |
| How would this workload run on a GPU with 2× the SMs? | No such GPU exists | Contention and queueing do not scale linearly |
| Is this new hardware feature worth its area? | Needs a before-and-after on identical software | Needs the feature's timing, not just its peak |

An [[Analytical GPU Performance Models|analytical model]] answers "how long" in microseconds from a few counts, but it can only show effects someone wrote into its formula. A simulator models the mechanism itself, so effects nobody anticipated (bank conflicts in a new cache, a queue that fills under one access pattern) show up on their own. The price is speed, and a second, subtler price: the simulator is only as right as its description of the machine, and GPU vendors publish very little of that.

## ***Foundations***
---
*Four ideas carry the rest of the note: the split between what a program computes and how long it takes, the two ways to feed a simulator, the machine description that makes it a model of one specific GPU, and how its error is measured.*

### Functional Versus Timing Simulation

- **Functional simulation** computes *what* the program does: register values, memory contents, which threads are active, which addresses each load touches. It has no notion of time. GPGPU-Sim's `cuda-sim` module is a functional engine that executes [[PTX and SASS|PTX]] ([GPGPU-Sim manual](https://pages.cs.wisc.edu/~chen-han/doc/GPGPU-Sim_Manual.html)).
- **Timing (performance) simulation** computes *how long*: which warp issues this cycle, which operand collector is busy, whether a cache line is in flight, which DRAM bank is open. GPGPU-Sim's `gpgpu-sim` module is the timing model, and a flag switches between the two modes ([manual](https://pages.cs.wisc.edu/~chen-han/doc/GPGPU-Sim_Manual.html)).
- A **cycle-level** simulator advances every modelled component once per simulated clock. That is the source of both its detail and its slowness.

### Execution-Driven Versus Trace-Driven

| | Execution-driven | Trace-driven |
|---|---|---|
| Input | The program binary (GPGPU-Sim intercepts CUDA calls through a stub `libcudart`) | A record of each warp's instructions, active masks and addresses, captured on a real GPU |
| ISA simulated | Whatever the functional model implements; for NVIDIA in open simulators, usually PTX | The real machine ISA (SASS), exactly as the driver compiled it |
| Needs real hardware? | No | Yes, a GPU of a recent enough generation to capture the trace |
| New instructions | Need a new functional implementation | Just need an opcode-to-unit mapping |
| Data-dependent behaviour under a changed design | Re-executed, so it can change | Frozen at capture time |
| Closed-source libraries (cuBLAS, cuDNN) | Hard when a library ships only SASS | Work, since the trace is of SASS |
| Speed | Slower: must emulate tens of thousands of threads | Faster: skips functional execution |

Accel-Sim's authors moved to SASS traces because keeping a functional model of NVIDIA's machine ISA was unsustainable, and because the virtual ISA's abstraction caused modelling error ([retrospective](https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf)). On Volta, PTX execution mode had 34% mean absolute error and SASS trace mode 15%; on CUTLASS SGEMM, 98% versus 54% ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)). PTX is a portable virtual ISA that `ptxas` rewrites heavily (register allocation, scheduling, instruction selection), so simulating PTX means simulating a program the GPU never runs.

On AMD, the machine ISA is documented, so execution-driven simulation of the real ISA (GCN3, gfx9) is practical; MGPUSim and gem5 both do it.

### The Machine Description

A simulator models *a class* of GPU. A **configuration file** turns it into a model of *one* GPU: SM count, warp schedulers per SM, register-file banks, operand collectors, execution-unit latencies and counts, L1 and L2 sizes, sector sizes, associativity and hashing, MSHRs, interconnect width, DRAM type and timing. Accel-Sim ships "tested configs" such as `SM7_QV100` and, since 2.0, `SM90_H100` and `SM90_H200` ([releases](https://github.com/accel-sim/accel-sim-framework/releases)).

Some of those numbers are public (SM count, clock). Many are not, and are recovered by [[GPU Microbenchmarking]]. Some cannot be measured directly at all (warp scheduling policy, L2 address hashing), and are fit by search. That is the root of the main open problem in [[#Why New GPUs Lack Machine Descriptions]].

### How Accuracy Is Reported

Papers report two numbers per GPU, over hundreds or thousands of kernel instances:

$$
\text{MAPE} = \frac{1}{n}\sum_{i=1}^{n}\frac{|C^{\text{sim}}_i - C^{\text{hw}}_i|}{C^{\text{hw}}_i}
\qquad
r = \text{corr}\big(C^{\text{sim}}, C^{\text{hw}}\big)
$$

In words: **MAPE** (mean absolute percentage error, also called mean absolute cycle error) is how far off the simulated cycle count $C^{\text{sim}}$ is from the measured one $C^{\text{hw}}$, on average, as a fraction of the real time. **Correlation** $r$ says whether the simulator ranks kernels correctly: fast ones fast, slow ones slow.

Small example: three kernels take 1,000, 10,000 and 100,000 cycles on hardware and 1,200, 9,000 and 104,000 in simulation. Errors are 20%, 10% and 4%, so MAPE is 11.3%, while correlation is above 0.99 because the ordering and scale are right. This is why papers can report "0.99 correlation" alongside double-digit error: correlation is dominated by the spread of kernel sizes. For design studies, *relative* accuracy (does the simulator move in the right direction when the design changes?) matters more than either number, and is rarely reported.

## ***How We Got Here***
---
*GPU simulation followed the hardware from graphics to CUDA to AI: an execution-driven PTX simulator in 2009, a decade of growing error as NVIDIA's real ISA drifted from PTX, a switch to SASS traces in 2020, and in 2026 a long-delayed catch-up to Hopper's asynchronous machinery.*

- **2007-2009, GPGPU-Sim.** Built at UBC by Aamodt, Fung, Bakhoda and Yuan. The first version used SimpleScalar's functional model for a MICRO 2007 paper on dynamic warp formation; later versions ran CUDA by executing PTX ([manual](https://pages.cs.wisc.edu/~chen-han/doc/GPGPU-Sim_Manual.html)). The ISPASS 2009 paper "Analyzing CUDA Workloads Using a Detailed GPU Simulator" made it the field's standard tool ([citation](https://people.ece.ubc.ca/aamodt/publications/papers/bibtex-gpgpusim_ispass09.txt)).
- **2010s, the error grows.** GPGPU-Sim 3.x executed PTX on a timing model that had not kept up with NVIDIA's designs. By Volta its mean error was 94% ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)). Studies of ML workloads on a modified GPGPU-Sim reported results within 18% of hardware and 82% correlation on a GTX 1050 ([Lew et al.](https://people.ece.ubc.ca/aamodt/papers/lew.ispass2019.pdf)).
- **2019, NVBit and MGPUSim.** NVIDIA Research's NVBit instruments SASS in pre-compiled binaries at run time ([MICRO 2019](https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus)), which made SASS tracing practical; Accel-Sim's authors say Accel-Sim "would not exist" without it ([retrospective](https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf)). MGPUSim, a Go simulator of AMD's GCN3 for multi-GPU research, appeared at ISCA 2019 ([arXiv](https://ar5iv.arxiv.org/html/1811.02884); [DOI](https://doi.org/10.1145/3307650.3322230)).
- **2020, Accel-Sim.** Khairy, Shen, Aamodt and Rogers (ISCA 2020): SASS traces, GPGPU-Sim 4.0's rebuilt memory system and sub-core model, a microbenchmark-driven tuner, and a correlator. 15% error on Volta at 12.5 thousand warp instructions per second ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)). The paper was rejected four times before an ISPASS 2019 poster ([retrospective](https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf)).
- **2021, scale and power.** Principal Kernel Analysis (MICRO 2021) cut MLPerf-scale simulations "that would take a century" to hours at 27% average error ([PKA](https://engineering.purdue.edu/tgrogers/publication/avalos-micro-2021)). NVIDIA described its internal NVArchSim, which adds fidelity "only when needed" and is "orders of magnitude faster" than public simulators ([HPCA 2021](https://research.nvidia.com/publication/2021-02_need-speed-experiences-building-trustworthy-system-level-gpu-simulator)). AccelWattch (MICRO 2021) added power modelling ([Accel-Sim site](https://accel-sim.github.io/)).
- **2023, finer sampling.** Photon (MICRO 2023) samples at kernel, warp and basic-block level inside MGPUSim; ResNet-152 dropped from 7.05 days to 1.7 hours ([Photon](https://www.comp.nus.edu.sg/~tcarlson/pdfs/liu2023pafssmfgw.pdf)).
- **2023-2025, auditing the model.** UPC Barcelona found Accel-Sim's front end, register file and memory pipeline differ from modern NVIDIA cores ([CAMS 2023](https://arxiv.org/html/2401.10082v1)), parallelized the simulator ([CAMS 2024](https://www.arxiv.org/abs/2502.14691)), and reverse-engineered a new core model with 13.98% MAPE on an RTX A6000 ([MICRO 2025](https://arxiv.org/abs/2503.20481v1)).
- **2025-2026, LLM-scale workloads.** STEM+ROOT (MICRO 2025) and GCL-Sampler (Feb 2026) reach error under 1% with speedups in the hundreds to tens of thousands. Sim-FA (May 2026) models FlashAttention-3's asynchronous pipelines. Accel-Sim 2.0 (Aug 2026) brings full Hopper support.

```mermaid
timeline
    title GPU architecture simulation
    2009 : GPGPU-Sim (ISPASS) executes PTX
    2019 : NVBit SASS instrumentation : MGPUSim for AMD GCN3
    2020 : Accel-Sim, SASS traces, 15% on V100
    2021 : PKA kernel sampling : NVArchSim (NVIDIA) : AccelWattch power
    2023 : Photon warp and block sampling
    2025 : Reverse-engineered NVIDIA cores (MICRO) : STEM+ROOT sampling
    2026 : GCL-Sampler : Sim-FA for FlashAttention-3 : Accel-Sim 2.0 with Hopper
```

## ***How It Works***
---
*Accel-Sim is the reference design, so most of this section follows it: trace SASS on a real GPU, replay the trace through a cycle-level model configured by microbenchmarks, and correlate every counter against hardware. Sampling and AMD's simulators complete the picture.*

### The Simulators at a Glance

| Simulator | Who | Target | Mode | Notes |
|---|---|---|---|---|
| GPGPU-Sim 4.x | UBC, Purdue | NVIDIA-like | PTX execution | The timing model inside Accel-Sim ([site](https://accel-sim.github.io/)) |
| Accel-Sim 2.0 | Purdue | NVIDIA Kepler to Hopper; Blackwell experimental | SASS trace (or PTX execution) | The validated open standard ([releases](https://github.com/accel-sim/accel-sim-framework/releases)) |
| MGPUSim | Sun et al. | AMD GCN3, multi-GPU | Execution-driven, real ISA | Go; 5.5% average error against an R9 Nano ([arXiv](https://ar5iv.arxiv.org/html/1811.02884)) |
| gem5 GPU model | gem5 community | AMD gfx9: Vega10, MI210/MI250X, MI300X | Full-system, real ROCm driver | Simulates the CPU and Linux too ([gem5](https://www.gem5.org/documentation/general_docs/gpu_models/gpufs)) |
| MacSim / MacSim Mini | Georgia Tech | NVIDIA SASS traces | Trace | Mini is 3.8K lines for teaching, "memory in detail, compute simple" ([paper](https://ejchung0406.github.io/assets/pdf/macsim-ispass26.pdf)) |
| NVArchSim (NVAS) | NVIDIA, internal | NVIDIA, single and multi-GPU | Trace | Not public ([HPCA 2021](https://research.nvidia.com/publication/2021-02_need-speed-experiences-building-trustworthy-system-level-gpu-simulator)) |
| Sim-FA | HKUST and others | Hopper async kernels | WarpGroup-level | FA3 and Triton GEMM only ([arXiv 2605.00555](https://arxiv.org/pdf/2605.00555)) |

### Accel-Sim's Pipeline

```mermaid
flowchart LR
    subgraph HW["On a real GPU"]
        APP[CUDA / PyTorch app] --> NVB[NVBit tracer]
        MB[38 microbenchmarks] --> TUN[Tuner]
        PROF[Nsight Compute / GPUVision counters]
    end
    NVB --> TR["SASS traces<br/>kernelslist.g + .tracez"]
    TUN --> CFG["Config files<br/>gpgpusim.config, trace.config"]
    TR --> FE[SASS front end]
    FE --> PM["GPGPU-Sim 4.x<br/>cycle-level timing model"]
    CFG --> PM
    PM --> ST[Simulated statistics]
    ST --> COR[Correlator]
    PROF --> COR
    COR -. fix the model .-> PM
```

1. **Trace.** Run the application on a real GPU under the NVBit tracer, which records each warp's SASS stream.
2. **Configure.** Run microbenchmarks on that GPU; the tuner turns their output into a config file.
3. **Simulate.** Replay the traces through the timing model.
4. **Correlate.** Compare every simulated counter with the hardware profiler's, kernel by kernel, and fix whatever disagrees ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf); [Accel-Sim site](https://accel-sim.github.io/)).

The commands, from the project README for the 2.x release ([README](https://github.com/accel-sim/accel-sim-framework)):

```bash
./util/tracer_nvbit/install_nvbit.sh
make -C ./util/tracer_nvbit/
NVBIT_INSTRUMENTATION_ENABLED=1 TRACES_FOLDER=./my_traces \
    ./util/tracer_nvbit/others/torch_hook/run.sh ./your_cuda_app [args...]
./util/tracer_nvbit/tracer_tool/traces-processing/post-traces-processing ./my_traces -j 8
./gpu-simulator/bin/release/accel-sim.out \
  -trace ./hw_run/traces/device-<n>/<cuda>/<app>/<args>/traces/kernelslist.g \
  -config ./gpu-simulator/gpgpu-sim/configs/tested-cfgs/SM90_H100/gpgpusim.config \
  -config ./gpu-simulator/configs/tested-cfgs/SM90_H100/trace.config
```

- **Lines 1-2** download NVBit and build the tracer tool, a shared library NVBit injects into a CUDA process.
- **Lines 3-4** run any program with tracing on; the wrapper loads the tracer through `CUDA_INJECTION64_PATH`, and traces land in `TRACES_FOLDER`.
- **Line 5** post-processes raw traces into per-warp, zstd-compressed `.tracez` files with 8 threads (`--text` gives the legacy plain `.traceg`).
- **Lines 6-9** run the simulator: `-trace` points at the kernel list for one run, and the two `-config` files describe the H100 (the GPGPU-Sim machine description) and how to interpret its traces.

### Tracing SASS with NVBit

NVBit (Villa, Stephenson, Nellans, Keckler; MICRO 2019) recompiles each kernel's SASS when it is loaded, inserting calls to user-written CUDA device functions before or after chosen instructions, without the application's source ([NVIDIA Research](https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus)). It works on CUDA, OpenACC, OpenCL and CUDA Fortran binaries and on closed libraries. The current release, 1.7, lists compute capability 3.5 to 12.1 and CUDA 12.0 or newer ([README](https://github.com/NVlabs/NVBit/blob/master/README.md)).

Accel-Sim's tracer uses this to record, for every warp instruction: PC, active mask, source and destination registers, opcode, and for memory instructions the addresses, width and scope. The simulator converts these into an ISA-independent form, one entry per SASS instruction, and an "ISA Def" file maps each opcode to an execution unit, so a new GPU generation needs a new mapping file rather than a new functional model ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)).

Traces are large. Accel-Sim 1.0's full suite was 6.2 TB uncompressed (317 GB compressed) per GPU generation and took about 48 hours to generate on one GPU; twelve applications were dropped because their traces were too big ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)). Release 1.3 ran from compressed traces, cutting runtime disk use about 20-30×, and 2.0 rebuilt the tracer around a compressed format ([releases](https://github.com/accel-sim/accel-sim-framework/releases)).

### Inside the Timing Model

GPGPU-Sim 4.0, the model under Accel-Sim, was rebuilt for Volta-era GPUs ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)):

```mermaid
block-beta
    columns 4
    block:SM:4
        columns 4
        S0["Sub-core 0<br/>scheduler, RF, units"] S1["Sub-core 1"] S2["Sub-core 2"] S3["Sub-core 3"]
        IC["Instruction cache (shared)"]:2 L1["Streaming L1 / shared memory<br/>32 B sectors, 8-thread coalescer"]:2
    end
    NOC["Interconnect"]:4
    L2A["L2 slice<br/>IPOLY hash"] L2B["L2 slice"] L2C["L2 slice"] L2D["L2 slice"]
    HBM["HBM / GDDR6 model: dual bus, read/write queues, timing"]:4
```

- **Sub-cores.** Each SM is four partitions, each with its own warp scheduler, register file and execution units, sharing only the instruction cache and memory system. See [[Occupancy and Latency Hiding]] for what the four schedulers do.
- **Sectored caches.** 128-byte lines split into 32-byte sectors in L1 and L2, so a load fetches only the sectors it touches ([[Memory Coalescing]]).
- **Streaming, adaptive L1.** The L1 shares capacity with [[Shared Memory and Bank Conflicts|shared memory]] and can keep many misses in flight; coalescing is modelled per 8-thread sub-warp.
- **Address hashing.** IPOLY (irreducible-polynomial) hashing XORs L2 bank bits with row bits to avoid partition camping.
- **Memory.** A detailed HBM model with a dual-bus interface, separate read and write buffers and DRAM timing; GDDR6 too. Tensor Cores and other simple units are declared in the config file.

What it still got wrong on modern cores, according to UPC's audits: one fetch and decode unit per SM with no per-sub-core L0 instruction cache, operand collectors with unlimited read ports, missing register-file write-back conflicts, a single memory pipeline that lets one sub-core stall the others, and hardware-scoreboard dependence tracking where NVIDIA actually uses compiler-set control information ([CAMS 2023](https://arxiv.org/html/2401.10082v1)). Their reverse-engineered model (issue policy, register file and its cache, a stream-buffer instruction prefetcher, software dependence management) reached 13.98% MAPE on an RTX A6000, 18.24 percentage points below Accel-Sim's 32.22% ([MICRO 2025](https://arxiv.org/abs/2503.20481v1); [venue](https://researchr.org/publication/HuertaSC025)). The compiler's role here is the same scheduling information discussed in [[PTX and SASS]]; the core model itself is laid out in [[Register File, Operand Collectors and Compiler Control Bits]].

### Tuning and Correlating Against Hardware

Accel-Sim's tuner works in three tiers ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)):

| Parameter kind | Example | How it is set |
|---|---|---|
| Public | SM count, warp size | A hardware-definition header |
| Measurable | L1/L2 latency and size, DRAM bandwidth, coalescing, unit latencies | 38 microbenchmarks ([[GPU Microbenchmarking]]) |
| Not directly measurable | Warp scheduling policy, memory scheduling, L2 interleaving, L2 hash | Simulate every combination on bandwidth microbenchmarks; keep the one with the best correlation |

The correlator then plots simulated against measured values for each counter (cycles, L1 and L2 hits, DRAM reads, instructions) across all kernels, so a systematic error shows up as a cloud off the diagonal. Accel-Sim 2.0 adds **GPUVision**, which uses CUPTI PM sampling to collect cycle-level time series on hardware, so phases within a kernel can be compared, not just totals ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)). Hardware counters come from the same profilers described in [[Profiling with Nsight Compute and Nsight Systems]].

### Modelling Hopper's Asynchronous Machinery

Hopper moved much of a fast kernel's work out of the instruction stream: [[TMA and Asynchronous Copies|TMA]] copies tiles without per-thread addresses, WGMMA runs [[Tensor Cores|Tensor Core]] work asynchronously across a warpgroup, `mbarrier` objects track completion, and [[Thread Block Clusters and Distributed Shared Memory|clusters]] let CTAs read each other's shared memory. [[Warp Specialization|Warp-specialized]] kernels such as [[FlashAttention]]-3 rely on all of it. A model that only knows "issue instruction, wait for operands" misses where the time goes.

Accel-Sim 2.0 models TMA and TMA multicast, WGMMA with commit and wait, clusters with distributed shared memory, `mbarrier` with spin-loop handling in both tracer and simulator, chiplet-aware CTA scheduling and a modulo-plus-IPOLY L2 hash ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)). Validation covered over 34,000 kernel instances per GPU across 22 benchmark suites; L2 traffic had the largest error, attributed to the timing sensitivity of the L2 request coalescer.

Sim-FA takes the opposite approach: a new simulator whose unit of execution is the warpgroup, not the instruction, aimed at FlashAttention-3 and Triton GEMMs. It reports 5.7% MAPE on FA3 on an H800 and 3.28% on an H20, and a 7.4× geometric-mean speedup over Accel-Sim 2.0 on 22 of 23 GEMM configurations ([arXiv 2605.00555](https://arxiv.org/pdf/2605.00555)). Its ablations show which hidden mechanisms matter: removing the L2 request coalescer raised error to 16.8%, removing the XOR slice hash to 64.3%, and removing TMA request deduplication to 511.4%. It covers only dense FP16 WGMMA, non-causal attention, a single kernel and a cold L2.

### Worked Example - How Slow Is Slow

How long would Accel-Sim 2.0 take to simulate one millisecond of an H100 at work?

An H100 SXM5 has 132 SMs at a 1,980 MHz boost clock ([Wikipedia](https://en.wikipedia.org/wiki/Hopper_(microarchitecture))), and each SM has four schedulers that can each issue one warp instruction per cycle. The hardware's warp-instruction rate at utilization $u$ is:

$$
R_{\text{hw}} = N_{\text{SM}} \times n_{\text{sched}} \times f \times u
$$

At peak, $132 \times 4 \times 1.98\times10^9 \approx 1.05\times10^{12}$ warp instructions per second. Real kernels stall; assume $u = 0.3$, so $R_{\text{hw}} \approx 3.1\times10^{11}$/s.

The slowdown is the ratio of that rate to the simulator's, $R_{\text{sim}} = 2.75\times10^4$ warp instructions per second (the Accel-Sim 2.0 paper writes "27.5k kilo warp instructions per second" and calls it 2.2× Accel-Sim 1.x; since 1.x ran at 12.5 thousand per second, 27.5 thousand is the consistent reading, [arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)):

$$
\text{slowdown} = \frac{R_{\text{hw}}}{R_{\text{sim}}} = \frac{3.1\times10^{11}}{2.75\times10^{4}} \approx 1.1\times10^{7}
$$

| Simulated GPU time | Warp instructions | Accel-Sim 1.x (12.5 K/s) | Accel-Sim 2.0 (27.5 K/s) |
|---|---|---|---|
| 1 ms | $3.1\times10^{8}$ | about 7 hours | about 3.2 hours |
| 1 s | $3.1\times10^{11}$ | about 290 days | about 132 days |

In plain words: at this utilization the simulator runs about eleven million times slower than the chip, so a second of GPU time is a third of a year. Real workloads vary a lot around this estimate, because memory-bound kernels issue far fewer instructions per second than the 30% assumed here. Published figures are lower but still prohibitive: STEM's authors write that a one-second LLM inference workload can take several days to simulate ([MICRO 2025](https://seonjinna.github.io/assets/pdf/MICRO25_stem_root.pdf)), and Photon reports 7.05 days for a ResNet-152 inference ([Photon](https://www.comp.nus.edu.sg/~tcarlson/pdfs/liu2023pafssmfgw.pdf)). This is also why [[Analytical GPU Performance Models]] exist: a formula answers in microseconds.

### Making It Tractable - Sampling and Parallelism

**Kernel sampling** simulates a few representative kernel launches and extrapolates. An LLM forward pass launches the same few kernels thousands of times, so most launches are redundant.

| Method | Signature used to group launches | Granularity | Reported result |
|---|---|---|---|
| PKA (MICRO 2021) | Profiled kernel metrics | Kernel | MLPerf from "a century" to hours; 27% error vs silicon ([PKA](https://engineering.purdue.edu/tgrogers/publication/avalos-micro-2021)) |
| Photon (MICRO 2023) | GPU basic-block vectors, online | Kernel, warp, basic block | 39.1× on ResNet-152 at 10.7% error; 4.3% average on real apps ([Photon](https://www.comp.nus.edu.sg/~tcarlson/pdfs/liu2023pafssmfgw.pdf)) |
| STEM+ROOT (MICRO 2025) | Per-kernel execution times from Nsight Systems | Kernel, recursive clusters | 31,719× at 0.57% error on HuggingFace models ([STEM](https://seonjinna.github.io/assets/pdf/MICRO25_stem_root.pdf)) |
| GCL-Sampler (Feb 2026) | Learned graph embeddings of kernels | Kernel | 258.94× at 0.37% error vs 56.57×/0.38% for STEM+ROOT ([arXiv 2603.00551](https://arxiv.org/abs/2603.00551v1)) |

STEM's idea is worth knowing in detail: treat the mean execution time of a cluster's sampled launches as normally distributed (central limit theorem), and choose how many to sample per cluster so the total error stays under a bound (5% at 95% confidence) for the least simulation time. On the CASIO ML suite it reported 0.36% error against 9.85% for Photon, 23.75% for Sieve and 29.26% for PKA. Two caveats: several of its speed and error figures were computed from hardware cycle counts because full simulation was infeasible, and it assumes ideal cache warm-up ([STEM](https://seonjinna.github.io/assets/pdf/MICRO25_stem_root.pdf)).

**Parallel simulation** attacks the per-kernel cost. A deterministic multi-threaded Accel-Sim gave 5.8× average (up to 14×) on 16 threads, turning five-day runs into under 12 hours with identical results ([CAMS 2024](https://www.arxiv.org/abs/2502.14691)). Accel-Sim's own speedups come from skipping functional execution and "simulation gating," which ticks only active components ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)).

### AMD GPUs - MGPUSim and gem5

AMD documents its ISA, so simulators can execute it directly ([[ROCm and HIP]]):

- **MGPUSim** (Go) runs unmodified GCN3 binaries, with 5.5% average deviation from an AMD R9 Nano (worst under 15%), parallel simulation (about 2.5× on 4 cores for timing), and multi-GPU features (RDMA engines, unified and discrete configurations) ([arXiv 1811.02884](https://ar5iv.arxiv.org/html/1811.02884)). Photon is built on it.
- **gem5's full-system GPU model** simulates gfx9 GPUs with the real AMD driver and ROCm libraries on a simulated x86 Linux system, with configurations for Vega10, MI210/MI250X and MI300X. The CPU side is fast-forwarded with KVM; checkpoints cannot be taken mid-kernel, and the configs are sized for simulation rather than to match real parts ([gem5 docs](https://www.gem5.org/documentation/general_docs/gpu_models/gpufs)). Matrix Core Engines executing MFMA instructions on its MI200 and MI300 models were added in 2025 ([arXiv 2501.18113](https://www.arxiv.org/abs/2501.18113)).

The strength of full-system simulation is the CPU, driver and memory-management interactions (page faults, [[Unified Memory]], kernel launch); the cost is that everything is simulated, so it is slower still.

## ***Where It Is Now***
---
*As of November 2026, Hopper is fully modelled in open source for the first time, Blackwell is validated in a paper but experimental in the release, and the active research is on asynchronous kernels and on sampling LLM-scale workloads.*

- **Accel-Sim 2.0 (Aug 25, 2026).** "The first release with full NVIDIA Hopper support": TMA, WGMMA, `mbarrier`, clusters; tested `SM90_H100` and `SM90_H200` configs; a rebuilt tracer with PyTorch per-layer hooks for vLLM and Hugging Face; statistics counters from 54 to 11,072; about 2.2× faster than 1.x ([releases](https://github.com/accel-sim/accel-sim-framework/releases)). The paper reports 0.99 correlation and 13.5% MAPE on H100 and 15.4% on A100 ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)); the project site says 13.4% ([site](https://accel-sim.github.io/)).
- **Blackwell: paper ahead of release.** The paper models `tcgen05` (UTCMMA) Tensor Cores and the 2-CTA cooperative mode and reports 8.9% MAPE on B200, but about 20 of roughly 20,000 B200 kernels were dropped for an NVBit bug, and CUTLASS and NCCL results are missing for B200 ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)). The release lists experimental B200 and RTX 5090 support and multi-GPU/NVLink as upcoming ([releases](https://github.com/accel-sim/accel-sim-framework/releases); [site](https://accel-sim.github.io/)). See [[Blackwell Architecture]].
- **Accel-Sim 2.0.1 (Oct 20, 2026).** Pre-collected traces moved to GitHub release assets, starting with an H200 ML suite; the tracer can run one worker per GPU across several GPUs ([releases](https://github.com/accel-sim/accel-sim-framework/releases)).
- **Async-kernel simulators.** Sim-FA (HKUST and others, May 2026) is a simulator built around FlashAttention-3's warp-specialized pipeline rather than individual instructions ([arXiv 2605.00555](https://arxiv.org/pdf/2605.00555)).
- **Sampling.** GCL-Sampler (Feb 2026) edges STEM+ROOT on error at about 4.6× its speedup ([arXiv 2603.00551](https://arxiv.org/abs/2603.00551v1)).
- **AMD.** gem5 is the open path to MI300X-class modelling ([gem5 docs](https://www.gem5.org/documentation/general_docs/gpu_models/gpufs)). In this run's search I found no public validated simulator configuration for MI355X or Blackwell Ultra.
- **Spin-off uses.** Accel-Sim forks are used for questions profilers cannot answer, such as Stanford's GainSight, which records cache-line lifetimes at the SM-L1-L2 boundary on a simulated H100 ([GainSight](https://gainsight.stanford.edu/backend/gpu-sim.html)). Teaching simulators like MacSim Mini have been used by 976 Georgia Tech students since spring 2024 ([paper](https://ejchung0406.github.io/assets/pdf/macsim-ispass26.pdf)).

## ***Trade-offs & Open Problems***
---
*Simulators trade speed for mechanism, and their accuracy rests on undocumented hardware details that someone has to rediscover for every new GPU. That lag, not compute cost, is now the main limit.*

### Why New GPUs Lack Machine Descriptions

- **Vendors do not publish microarchitecture.** Register-file banking, issue rules, cache hashing, coalescer behaviour and dependence handling must be reverse-engineered, as UPC did for Ampere-era cores years after their release ([MICRO 2025](https://arxiv.org/abs/2503.20481v1)), and as [[GPU Microbenchmarking]] does for each generation.
- **Some mechanisms only matter in combination.** Sim-FA's ablations show a missing L2 slice hash or TMA deduplication can change error from 6% to 64% or 511% ([arXiv 2605.00555](https://arxiv.org/pdf/2605.00555)). Such features are invisible to most microbenchmarks.
- **Small changes are quick; new paradigms are slow.** With hardware in hand, Accel-Sim's team modelled Ampere "with reasonable accuracy with just two weeks of engineering effort" ([retrospective](https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf)). Hopper, which shipped in Q3 2022 ([Wikipedia](https://en.wikipedia.org/wiki/Hopper_(microarchitecture))), had to wait for Accel-Sim 2.0 in August 2026, because its asynchronous TMA, WGMMA and barrier machinery needed new models, not new numbers.
- **Tracing needs the tools to keep up.** SASS tracing depends on NVBit, a research prototype; its bug on Blackwell dropped kernels from the B200 validation ([arXiv 2608.22602](https://arxiv.org/html/2608.22602v1)).

### Other Limits

- **Traces freeze the software.** A trace records the SASS one compiler produced and the addresses one run touched. Changing the ISA, the compiler or anything data-dependent needs execution-driven simulation, which for NVIDIA means PTX and its higher error.
- **Averages hide outliers.** A 13.5% MAPE over 34,000 kernels can include kernels far worse; the original Accel-Sim's DeepBench extension sat at 33% ([ISCA 2020](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf)). Check per-suite error for the kernels you care about.
- **Absolute versus relative accuracy.** Validation measures the model of an existing GPU; design studies change the design. Nobody can validate a GPU that does not exist, so architects rely on the simulator moving in the right direction.
- **Sampling assumptions.** Sampled simulation assumes launches in a cluster behave alike and caches are warm, which [[Megakernels]], [[Persistent Kernels and Stream-K|persistent kernels]] and dynamically scheduled work break.
- **Scale.** Multi-GPU and NVLink modelling is still on Accel-Sim's roadmap; MGPUSim and NVIDIA's internal NVAS cover it, but at-scale LLM training remains the domain of higher-level simulators (see [[LLM Inference Performance Simulators]] and [[Multi-GPU Communication - NVLink and NCCL]]).
- **Power.** AccelWattch adds power to Accel-Sim, but power and clock behaviour on modern GPUs ([[GPU Power, Thermals and Power Smoothing]]) are harder to validate than cycles.

## ***Resources***
---
*Start with the Accel-Sim paper and its retrospective for the method, the Accel-Sim 2.0 paper for current hardware, and STEM for sampling. The GPGPU-Sim manual explains the timing model's structure.*

**Simulators and frameworks**
- [Accel-Sim: An Extensible Simulation Framework for Validated GPU Modeling](https://engineering.purdue.edu/tgrogers/papers/khairy.isca2020.pdf): Khairy, Shen, Aamodt, Rogers, ISCA 2020.
- [Accel-Sim retrospective](https://sites.coecis.cornell.edu/isca50retrospective/files/2023/06/Khairy_2020_Accel.pdf): ISCA@50, 2023. Why SASS traces, and how long new GPUs take.
- [Architecting the Next Generation of Asynchronous, Distributed GPUs for the AI Era](https://arxiv.org/html/2608.22602v1): Pan et al. (Purdue), Aug 2026. Accel-Sim 2.0 and GPUVision.
- [Accel-Sim site](https://accel-sim.github.io/), [repository](https://github.com/accel-sim/accel-sim-framework) and [releases](https://github.com/accel-sim/accel-sim-framework/releases).
- [GPGPU-Sim manual](https://pages.cs.wisc.edu/~chen-han/doc/GPGPU-Sim_Manual.html): structure of the functional and timing models.
- [NVBit](https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus): Villa et al., MICRO 2019; [README](https://github.com/NVlabs/NVBit/blob/master/README.md).
- [MGSim + MGMark](https://ar5iv.arxiv.org/html/1811.02884): Sun et al., the MGPUSim paper (ISCA 2019).
- [gem5 full-system AMD GPU model](https://www.gem5.org/documentation/general_docs/gpu_models/gpufs) and [Adding MFMA Support to gem5](https://www.arxiv.org/abs/2501.18113) (Kurzynski and Sinclair, 2025).
- [Need for Speed: Experiences Building a Trustworthy System-Level GPU Simulator](https://research.nvidia.com/publication/2021-02_need-speed-experiences-building-trustworthy-system-level-gpu-simulator): Villa et al. (NVIDIA), HPCA 2021.
- [Sim-FA](https://arxiv.org/pdf/2605.00555): Zhou et al., 2026.
- [Macsim Mini](https://ejchung0406.github.io/assets/pdf/macsim-ispass26.pdf): Chung, Singh et al. (Georgia Tech), 2026.

**Model accuracy**
- [Analyzing and Improving Hardware Modeling of Accel-Sim](https://arxiv.org/html/2401.10082v1): Huerta, Abaie Shoushtary, González (UPC), CAMS 2023.
- [Dissecting and Modeling the Architecture of Modern GPU Cores](https://arxiv.org/abs/2503.20481v1): Huerta et al., MICRO 2025.
- [Analyzing Machine Learning Workloads Using a Detailed GPU Simulator](https://people.ece.ubc.ca/aamodt/papers/lew.ispass2019.pdf): Lew et al. (UBC, Wisconsin, Purdue), 2019.

**Making simulation tractable**
- [Principal Kernel Analysis](https://engineering.purdue.edu/tgrogers/publication/avalos-micro-2021): Avalos Baddouh et al., MICRO 2021.
- [Photon](https://www.comp.nus.edu.sg/~tcarlson/pdfs/liu2023pafssmfgw.pdf): Liu, Sun, Carlson, MICRO 2023.
- [STEM+ROOT: Swift and Trustworthy Large-Scale GPU Simulation](https://seonjinna.github.io/assets/pdf/MICRO25_stem_root.pdf): Chung, Na, Kang, Kim (Georgia Tech), MICRO 2025.
- [GCL-Sampler](https://arxiv.org/abs/2603.00551v1): Wang et al., Feb 2026.
- [Parallelizing a Modern GPU Simulator](https://www.arxiv.org/abs/2502.14691): Huerta and González, CAMS 2024.

**Uses**
- [GainSight GPU simulator backend](https://gainsight.stanford.edu/backend/gpu-sim.html): Stanford, an Accel-Sim fork for cache-lifetime profiling.

## ***Related Notes***
---
*Simulators sit between microbenchmarks, which supply their numbers, and analytical models, which trade their detail for speed.*

- [[Binary Instrumentation with NVBit]] — How the SASS tracer behind Accel-Sim works, what it costs, and its TMA gaps.
- [[Analytical GPU Performance Models]] — The fast alternative; GCoM and others are validated against Accel-Sim.
- [[GPU Microbenchmarking]] — Where a simulator's machine description comes from.
- [[LLM Inference Performance Simulators]] — Higher-level simulators of whole serving systems.
- [[Microarchitectural Performance Models]] — The CPU counterparts: llvm-mca, uiCA and learned models.
- [[PTX and SASS]] — Why simulating PTX misses what the GPU runs.
- [[Profiling with Nsight Compute and Nsight Systems]] — The hardware counters simulators are correlated against.
- [[GPU Architecture Basics]] — SMs, warps and schedulers that the timing model reproduces.
- [[GPU Memory Hierarchy]] — The caches, sectors and DRAM modelled in detail.
- [[Occupancy and Latency Hiding]] — The sub-core schedulers and stalls the simulator steps through.
- [[TMA and Asynchronous Copies]] — Asynchronous copies Accel-Sim 2.0 had to add.
- [[Tensor Cores]] — WGMMA and tcgen05 modelling.
- [[Thread Block Clusters and Distributed Shared Memory]] — Clusters and DSMEM in Hopper models.
- [[Warp Specialization]] — The pipelines Sim-FA was built to simulate.
- [[FlashAttention]] — FA3 as a simulation target.
- [[Blackwell Architecture]] — The generation simulators are catching up to.
- [[ROCm and HIP]] — The AMD stack gem5 runs unmodified.
- [[Multi-GPU Communication - NVLink and NCCL]] — Multi-GPU modelling still on the roadmap.
- [[GPU Power, Thermals and Power Smoothing]] — What AccelWattch tries to model.
- [[Register File, Operand Collectors and Compiler Control Bits]] — The register file, its cache and the control bits UPC's model adds.
