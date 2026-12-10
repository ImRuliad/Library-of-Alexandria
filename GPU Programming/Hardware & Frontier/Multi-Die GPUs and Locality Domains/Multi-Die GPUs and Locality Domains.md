---
aliases:
  - Multi-Die GPUs
  - Chiplet GPUs
  - Locality Domains
  - GPU NUMA
  - Die-to-Die
tags:
  - gpu-programming
  - hardware
  - multi-die
  - chiplets
  - numa
  - blackwell
  - amd
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html
  - https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era
  - https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/
  - https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/
  - https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
  - https://arxiv.org/abs/2611.07535
  - https://arxiv.org/abs/2609.24270
  - https://arxiv.org/abs/2607.19922
  - https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor
  - https://research.nvidia.com/publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability
  - https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-3-white-paper.pdf
  - https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html
  - https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-4-architecture-whitepaper.pdf
  - https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi250.html
  - https://rocm.blogs.amd.com/software-tools-optimization/compute-memory-modes/README.html
  - https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/
  - https://arxiv.org/abs/2511.02132
  - https://arxiv.org/abs/2508.20258
  - https://arxiv.org/abs/2606.11718
  - https://arxiv.org/abs/2511.08083
  - https://arxiv.org/abs/2604.15379
  - https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-reportedly-cancels-quad-die-rubin-ultra-gpu-in-favor-of-dual-gpu-design-report-claims-complex-design-purportedly-scrapped-over-manufacturing-execution-concerns
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#NVIDIA B200 and B300 - Two Dies, One Device|NVIDIA B200 and B300: Two Dies, One Device]]
    - [[#AMD MI300X and MI355X - Eight Compute Dies|AMD MI300X and MI355X: Eight Compute Dies]]
    - [[#NUMA Inside a Single Die|NUMA Inside a Single Die]]
    - [[#What Crossing a Die Costs|What Crossing a Die Costs]]
    - [[#Three Ways to Get Locality|Three Ways to Get Locality]]
    - [[#Worked Example - Remote Fraction and Latency|Worked Example: Remote Fraction and Latency]]
    - [[#Code - XCD-Aware Tile Remapping|Code: XCD-Aware Tile Remapping]]
    - [[#Which Kernels Gain and Which Lose|Which Kernels Gain and Which Lose]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*The biggest GPUs are now several pieces of silicon in one package, presented to software as one device. That illusion is cheap for some kernels and expensive for others, and late 2026 is when vendors started letting programmers see through it.*

- **What:** A multi-die (chiplet) GPU splits its SMs or CUs, caches and memory controllers across two or more dies joined by a short, very wide link. NVIDIA's B200, B300 and Rubin use two compute dies; AMD's MI300X and MI355X use eight compute dies (XCDs) stacked on I/O dies.
- **Why it exists:** One die cannot be larger than the lithography reticle, and very large dies yield badly. Splitting is the only way to keep growing a single GPU ([MCM-GPU, ISCA 2017](https://research.nvidia.com/publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability)).
- **The catch:** Memory attached to the other die is further away. On a B300, a dependent HBM read takes about 295 ns on the near die and 489 ns on the far die, and streaming reads across the link reach about 73% of local bandwidth ([Wang et al., Nov 2026](https://arxiv.org/abs/2611.07535)). Even single-die A100 and H100 have two L2 "NUMA nodes" with a 160-175 cycle gap ([DGNA, Jul 2026](https://arxiv.org/abs/2607.19922)).
- **What programmers can do:** keep the illusion and order work so neighbours share a cache (AMD XCD swizzling); split the GPU into one device per die (AMD CPX/NPS4, NVIDIA MLOPart); or, new in CUDA 13.4 (Sep 2026), place both SMs and memory on one die with **locality domains** ([CUDA Programming Guide 4.8](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)).
- **Rule of thumb:** localize compute **and** memory together, for data that is reused; never localize a pure streaming kernel, because one die's memory controllers then carry all the traffic.

## ***The Problem***

---

*A GPU programmer has always been told "memory is flat: any SM reaches any byte at the same cost". On multi-die parts that is false by hundreds of nanoseconds, and the hardware hides which SM sits on which die.*

Consider three symptoms that all trace back to die boundaries:

1. **A GEMM that should be compute-bound runs at different speeds on two identical-looking B300s.** Fan et al. found that topology-oblivious SM allocation causes up to 1.33x performance variation, because floorsweeping leaves each chip with a different number of working SMs per GPC and per die ([arXiv 2609.24270](https://arxiv.org/abs/2609.24270)).
2. **The L2 looks smaller than the spec sheet.** When an SM reads data whose home is the other half of the chip, a copy is kept in the local L2 too, so the effective L2 capacity measured on B200 is only 64.7% of physical (65.8% on H200) ([arXiv 2609.24270](https://arxiv.org/abs/2609.24270)).
3. **A flash-attention kernel on MI300X can drop to about a 1% L2 hit rate.** The hardware deals workgroups round-robin to eight XCDs, each with a private 4 MB L2, so in block-first order the blocks that share a K/V head land on eight different caches ([Choudhary et al.](https://arxiv.org/abs/2511.02132)).

None of these show up in the [[CUDA Programming Model]] or in a [[Roofline Model and Arithmetic Intensity|roofline]], which treat the device as one SM pool and one memory. The question this note answers is: where are the boundaries, what does crossing them cost, and what can software do about it?

## ***Foundations***

---

*Four ideas carry the whole topic: reticle limits, NUMA, interleaving, and first-touch caching. Each is borrowed from CPUs, but GPUs combine them differently.*

| Concept | Plain meaning | Why it matters on a GPU |
|---|---|---|
| **Reticle limit** | A lithography scanner exposes a limited field (about 26 x 33 mm) in one shot, which caps die size | NVIDIA calls each Blackwell and Rubin die "reticle-sized" or "reticle limited", so a bigger GPU must be more than one die ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era), [MCM-GPU](https://research.nvidia.com/sites/default/files/publications/ISCA_2017_MCMGPU.pdf)) |
| **Die-to-die link** | Wires through a silicon interposer or bridge between dies in one package | Far wider and lower latency than NVLink or PCIe, but not free: NVIDIA's NV-HBI provides 10 TB/s ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era)) |
| **NUMA** (non-uniform memory access) | Each processor has "near" memory and reaches the rest through an interconnect | Same idea as a two-socket server ([[NUMA]]), but inside one GPU package, and invisible to `cudaMalloc` |
| **Address interleaving** | Consecutive chunks of an allocation are spread over all memory controllers | Gives full bandwidth to everyone, but means half (or 7/8) of any buffer is remote. NVIDIA's NUMA hash uses 4 KB granularity on every GPU Fan et al. tested ([arXiv 2609.24270](https://arxiv.org/abs/2609.24270)) |
| **First-touch** | The first accessor decides where a page or cache line lives | DGNA found A100 and H100 L2 NUMA nodes "operate under a first-touch mechanism" ([arXiv 2607.19922](https://arxiv.org/abs/2607.19922)) |
| **Floorsweeping** | Defective SMs are fused off, so working SM counts differ per die and per GPC | A B200 may not have the same number of SMs on both dies ([SemiAnalysis](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)) |
| **Locality domain** | CUDA's name for "a portion of a GPU that contains streaming multiprocessors (SMs) and device memory" | The unit you can pin both work and data to ([CUDA guide 4.8](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)) |

The background on caches and HBM is in [[GPU Memory Hierarchy]]; how SMs are grouped into GPCs is in [[GPU Architecture Basics]] and [[Thread Block Clusters and Distributed Shared Memory]].

## ***How We Got Here***

---

*Multi-die GPUs were proposed by NVIDIA Research in 2017, shipped first by AMD (as two GPUs in 2021, then as one in 2023), and reached NVIDIA's flagship with Blackwell. Software exposure came last.*

```mermaid
timeline
    title Multi-die GPUs and how software sees them
    2017 : MCM-GPU paper (NVIDIA Research) : 4 GPU modules, first-touch, grouped CTA scheduling
    2020 : A100 : L2 split in two halves, a NUMA gap inside one die
    2021 : MI250 and MI250X : two GCDs, each its own GPU to software
    2023 : MI300X : 8 XCDs on 4 IODs, one device (SPX) or eight (CPX)
    2024 : B200 : two reticle dies over NV-HBI, one CUDA device
    2025 : MI355X : 8 XCDs on 2 IODs, NPS2
         : CUDA 13.1 (Dec) : MPS MLOPart, one device per die
    2026 : Rubin (Jul) : two reticle dies, 224 SMs
         : CUDA 13.4 (Sep) : locality domains
         : CUDA 13.5 (Nov) : supplemental SMs per domain
```

| When | What happened | Why it mattered | Source |
|---|---|---|---|
| Jun 2017 | MCM-GPU: a simulated 256-SM GPU from four 64-SM modules on a ring of 768 GB/s links. A remote-only "L1.5" cache, distributed CTA scheduling and first-touch page placement together gave 22.8% over the naive MCM design and cut inter-module traffic 5x; the result was 45.5% faster than the largest buildable monolithic GPU and within 10% of an unbuildable one | Showed that locality tricks, not link bandwidth alone, make chiplets viable | [ISCA 2017](https://research.nvidia.com/sites/default/files/publications/ISCA_2017_MCMGPU.pdf) |
| 2020 to 2022 | A100 and H100 each have two L2 NUMA nodes; H100 adds a sub-NUMA layer (measured in 2026) | NUMA was already inside "monolithic" GPUs | [DGNA](https://arxiv.org/abs/2607.19922) |
| 2021 | MI250 and MI250X: two Graphics Compute Dies, where each "constitutes one GPU device in the system", joined by four Infinity Fabric links at 200 GB/s peak (400 GB/s both ways) | Simplest possible exposure: the programmer sees two GPUs and uses multi-GPU code | [ROCm MI250 docs](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi250.html) |
| Dec 2023 | MI300X: eight XCDs (38 active CUs, 4 MB L2 each) on four I/O dies with 256 MB Infinity Cache; partition modes SPX, DPX, QPX, CPX and NPS1/NPS4 | First one-device chiplet GPU in volume, with an opt-out per die | [CDNA 3 white paper](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-3-white-paper.pdf) |
| 2024 to 2025 | B200, then B300: "two reticle-sized dies connected using NVIDIA High-Bandwidth Interface (NV-HBI)", programmed as "a single, NVIDIA CUDA-programmed accelerator" | NVIDIA's flagship becomes multi-die with no API change | [NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era) |
| Jun 2025 | MI355X: eight XCDs (32 of 36 CUs active) on two larger I/O dies; memory modes NPS1 or NPS2 (one 144 GB pool per IOD) | Fewer, bigger hops between I/O dies | [ROCm MI350 docs](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html) |
| Dec 2025 | CUDA 13.1: MPS MLOPart presents each die of a B200 or B300 as its own CUDA device | First per-die placement on NVIDIA, but only through MPS | [NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/) |
| Mar 2026 | SemiAnalysis maps B200's SM-to-L2 distances: two groups "separated by >300 cycles" | First public die map of Blackwell | [SemiAnalysis](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor) |
| Jul 2026 | Rubin: two "reticle limited compute dies" on one package through NV-HBI, 224 SMs, up to 288 GB HBM4 at 22 TB/s (revised to 19.2 TB/s for shipping parts, see [[Vera Rubin Architecture]]) | Two-die design becomes NVIDIA's norm | [NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) |
| Sep to Nov 2026 | CUDA 13.4 locality domains; 13.5 supplemental SMs and discovery mode | Applications can place work and data per die inside one process | [13.4](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/), [13.5](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/) |

## ***How It Works***

---

*Two vendors made opposite choices: NVIDIA uses two huge dies and one shared L2 address space; AMD uses many small compute dies with private L2s over shared I/O dies. The cost of crossing, and the fix, follow from that.*

### NVIDIA B200 and B300 - Two Dies, One Device

```mermaid
block-beta
    columns 5
    h0["HBM3e<br/>(die 0 side)"] d0["Die 0<br/>SMs + L2 half<br/>+ memory controllers"] link["NV-HBI<br/>10 TB/s"] d1["Die 1<br/>SMs + L2 half<br/>+ memory controllers"] h1["HBM3e<br/>(die 1 side)"]
```

- **Layout.** Up to 160 SMs across the two dies; SKUs enable fewer (148 on B200) ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era), [[Blackwell Architecture]]). Each die has its own L2 slices and memory controllers.
- **Coherence.** NVIDIA describes a "shared L2 cache with fully coherent memory accesses": any SM may touch any address, and the hardware keeps the two halves coherent.
- **Default placement.** `cudaMalloc` interleaves pages across both dies and the block scheduler uses SMs on both, so every kernel sees an average of near and far ([[Green Contexts and SM Partitioning]]).
- **Clusters stay on one die.** CTAs of a [[Thread Block Clusters and Distributed Shared Memory|thread block cluster]] "are guaranteed to be co-scheduled on the same GPC" ([SemiAnalysis](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)), and a GPC sits on one die, so DSMEM traffic never crosses NV-HBI.
- **Asymmetry.** SemiAnalysis estimated yielded TPCs per GPC as [10, 10, 10, 9] on one die and [9, 9, 9, 5+3] on the other for one B200, and warns the two dies "may not even be symmetrical" ([SemiAnalysis](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)).

### AMD MI300X and MI355X - Eight Compute Dies

```mermaid
block-beta
    columns 4
    x0["XCD 0<br/>4 MB L2"] x1["XCD 1<br/>4 MB L2"] x2["XCD 2<br/>4 MB L2"] x3["XCD 3<br/>4 MB L2"]
    i0["IOD 0<br/>Infinity Cache"]:2 i1["IOD 1<br/>Infinity Cache"]:2
    m0["HBM x2"] m1["HBM x2"] m2["HBM x2"] m3["HBM x2"]
```

*(Half of an MI300X shown: four of its eight XCDs, two of its four IODs, four of its eight HBM stacks.)*

- **Layout (MI300X).** Eight XCDs, each 38 active CUs and a private 4 MB L2; each IOD "is vertically stacked beneath a pair of XCDs" and fans out to two HBM3 stacks; a 256 MB Infinity Cache sits in the IODs at 17.2 TB/s peak ([CDNA 3 white paper](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-3-white-paper.pdf)).
- **Layout (MI355X).** Eight XCDs of 32 active CUs (256 total), each with 4 MB L2, on two IODs holding the 256 MB Infinity Cache; 288 GB HBM3E at 8 TB/s ([ROCm MI350](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html)). The design is "rebalanced across two massive IODs, rather than four", and the direct IOD-to-IOD link is "roughly 14% faster than in the AMD CDNA 3 architecture" ([CDNA 4 white paper](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-4-architecture-whitepaper.pdf)).
- **L2 is private per XCD.** Each L2 only caches for its own die, so two workgroups on different XCDs never share L2 hits, only Infinity Cache hits ([Chips and Cheese](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).
- **Dispatch.** In the default SPX mode, workgroups are "distributed round-robin to the XCDs in the device" ([ROCm blog, Feb 2025](https://rocm.blogs.amd.com/software-tools-optimization/compute-memory-modes/README.html)): workgroup 0 to XCD 0, 1 to XCD 1, ..., 8 back to XCD 0. AMD researchers note the chunk size is one on current hardware and is set in the driver, so it "may change across GPU generations" ([Choudhary et al.](https://arxiv.org/abs/2511.02132)).
- **Partition modes.**

| Mode | What software sees | Memory |
|---|---|---|
| SPX + NPS1 (default) | One GPU with all 8 XCDs | Interleaved across all HBM stacks |
| DPX / QPX | 2 or 4 GPUs of 4 or 2 XCDs each | NPS1 |
| CPX + NPS1 | 8 GPUs, one per XCD | Still interleaved everywhere |
| CPX + NPS4 (MI300X) | 8 GPUs, each mostly using its quadrant's 2 HBM stacks | Local only; "NPS4 requires CPX mode" |
| DPX, QPX or CPX + NPS2 (MI355X) | 2, 4 or 8 GPUs | Two 144 GB pools; "all memory traffic stays within a single IOD and the associated XCDs" |

Sources: [CDNA 3](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-3-white-paper.pdf), [CDNA 4](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-4-architecture-whitepaper.pdf), [ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/compute-memory-modes/README.html), [ROCm MI350](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html). The APU sibling (MI300A, with TPX and CPX) is covered in [[AMD MI300A and APU Programming]].

### NUMA Inside a Single Die

Non-uniformity is not new with chiplets. DGNA microbenchmarked A100 and H100 ([arXiv 2607.19922](https://arxiv.org/abs/2607.19922)):

| Level | A100 local / remote (cycles) | H100 local / remote (cycles) |
|---|---|---|
| L2 NUMA node | 218 / 379 | 295 / 470 |
| DRAM NUMA node | 385 / 546 | 554 / 728 |
| L2 sub-NUMA (H100 only) | none | 280 / 312 |

The remote gap is about the same for L2 and DRAM (161 cycles on A100, ~175 on H100), which the authors read as remote traffic always crossing the link between the two L2 halves. So a B200 has *three* levels of distance: same L2 sub-partition, other half of the same die, other die.

### What Crossing a Die Costs

| Measurement (B200/B300) | Near | Far | Source |
|---|---|---|---|
| Dependent HBM read, 256 MB buffer (B300) | 295.3 ns | 488.8 ns (+193 ns) | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Repeated read of L2-resident data, 8 MB (B300) | | about +3 ns | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Remote L2 latency (B200) | 364 cycles | 725 cycles | [Fan et al.](https://arxiv.org/abs/2609.24270) |
| Remote HBM latency (B200) | 552 cycles | 920 cycles (+67%) | [Fan et al.](https://arxiv.org/abs/2609.24270) |
| SM-to-L2 distance map (B200) | | ">300 cycles" further | [SemiAnalysis](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor) |
| Streaming read bandwidth, 256 MB (B300) | 3628 GB/s | 2646 GB/s (~73%) | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Write bandwidth, 8 MB (B300) | 3699 GB/s | 2440 GB/s (-34%) | [Wang et al.](https://arxiv.org/abs/2611.07535) |

Why does one study see +3 ns for L2 data and another see nearly 2x? They measure different things. Wang et al. read the same 8 MB repeatedly, so after the first pass the far data has been **replicated into the near L2** and the link is skipped; writes keep crossing because they must reach the home copy. Fan et al. and SemiAnalysis measure the first, uncached trip to the far L2. The replication is also why the effective L2 shrinks to about two thirds of physical ([Fan et al.](https://arxiv.org/abs/2609.24270)).

On MI300X, Chips and Cheese measured core-to-core atomic latency from about 116 ns to 202.5 ns depending on which pair of workgroups talk, with the high end attributed to pairs on different XCDs, and Infinity Cache latency around 218 ns ([Chips and Cheese](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).

### Three Ways to Get Locality

```mermaid
flowchart LR
    A["Kernel suffers from<br/>cross-die traffic"] --> B{"Can you change<br/>the deployment?"}
    B -- "No: one device,<br/>one process" --> C["Order work so neighbours<br/>share a die's cache<br/>(swizzle, grouped CTAs)"]
    B -- "Yes: one job per die" --> D["Split the GPU<br/>CPX/NPS4, MLOPart"]
    B -- "Yes: same process,<br/>CUDA 13.4+" --> E["Locality domains:<br/>green context + pool<br/>on the same die"]
```

| Approach | NVIDIA | AMD | Cost |
|---|---|---|---|
| **Order the work** | Grouped/swizzled tile order, clusters (one GPC, so one die) | Remap program IDs so related tiles land on the same XCD | No API, but relies on undocumented dispatch order |
| **Split the device** | MPS MLOPart (CUDA 13.1+): one CUDA device per die, and it "can transparently localize applications that rely on `cudaMalloc`" | CPX (8 devices) with NPS1 or NPS4; NPS2 on MI355X | Each partition has half or 1/8 of the bandwidth and memory; cross-partition traffic becomes multi-GPU code |
| **Pin inside one process** | Locality domains: SMs via `cudaDevSmResourceSplit` + green context, memory via a pool of type `cudaMemLocationTypeDeviceLocalityDomain` | No in-process equivalent as of Dec 2026 | Only pool and `cuMemCreate` allocations; not `cudaMalloc`, managed memory, MIG, vGPU, NUMA mode or Windows |

The full CUDA API table (discovery attributes, supplemental SMs, placement queries, graph capture) is in [[Green Contexts and SM Partitioning]]; the guide's two key rules are "Localizing only compute or only memory resources typically does not improve performance" and "If a kernel must use memory from several locality domains, measure whether compute localization is beneficial" ([CUDA guide 4.8](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)).

### Worked Example - Remote Fraction and Latency

If a fraction $f$ of a kernel's memory accesses go to the far die, its average miss latency is

$$
L_{\text{avg}} = L_{\text{near}} + f \cdot \Delta L
$$

where $\Delta L = L_{\text{far}} - L_{\text{near}}$.

*Reading:* every percent of traffic you keep on the near die removes one percent of the penalty. With default interleaving on a two-die part, $f \approx 0.5$; on an eight-XCD part where data is spread over all HBM, $f \approx 7/8$.

With the B300 numbers above ($L_{\text{near}} = 295$ ns, $\Delta L = 193$ ns):

$$
L_{\text{interleaved}} = 295 + 0.5 \times 193 \approx 392 \text{ ns}, \qquad L_{\text{localized}} = 295 \text{ ns}
$$

That is about 25% lower latency for a latency-bound access pattern such as a dependent pointer chase, a small-batch GEMV over resident weights, or a decode step. It does nothing for a bandwidth-bound stream: Wang et al. measured 5230 GB/s for a buffer interleaved over both dies against 3628 GB/s confined to one ([arXiv 2611.07535](https://arxiv.org/abs/2611.07535)), so the same localization that saves latency costs 31% of bandwidth for a kernel that streams once.

### Code - XCD-Aware Tile Remapping

On MI300X in SPX mode the hardware puts workgroup `pid` on XCD `pid % 8`. To give each XCD a contiguous block of tiles (so tiles that share an A or B panel share one L2), remap the ID at the top of a [[Triton]] kernel:

```python
NUM_XCDS: tl.constexpr = 8

pid = tl.program_id(0)
num_pids = tl.num_programs(0)             # assume a multiple of NUM_XCDS
pids_per_xcd = num_pids // NUM_XCDS
xcd = pid % NUM_XCDS                       # which die the hardware picked
local = pid // NUM_XCDS                    # this block's turn on that die
tile_id = xcd * pids_per_xcd + local       # contiguous range per die
# ...then map tile_id to (pid_m, pid_n) with the usual grouped ordering
```

Line by line:
- `xcd = pid % NUM_XCDS` recovers the die the round-robin dispatcher chose; the kernel cannot choose it.
- `local = pid // NUM_XCDS` counts how many blocks that die has already been given.
- `tile_id = xcd * pids_per_xcd + local` hands die 0 tiles 0 to `pids_per_xcd - 1`, die 1 the next range, and so on, so each die walks a compact patch of the output and reuses its operand panels in its own L2.
- A real kernel also handles a grid that is not a multiple of 8 and then applies the grouped-M order from [[Tiled Matrix Multiplication (GEMM)]].

This is the "workgroup swizzling used in GEMM libraries" that AMD's attention work builds on ([Choudhary et al.](https://arxiv.org/abs/2511.02132)); HipKittens, which models both L2 and Infinity Cache when ordering blocks, reports that an XCD-aware order raised a 14592³ BF16 GEMM on MI355X from 900 to 1068 TFLOPS: the L2 hit rate went from 36% to 78% while the Infinity Cache hit rate fell from 76% to 55%, a reminder that the two cache levels pull in different directions ([arXiv 2511.08083](https://arxiv.org/abs/2511.08083), see [[ThunderKittens and Tile DSLs]]). The code depends on dispatch order staying round-robin, which AMD does not promise.

### Which Kernels Gain and Which Lose

| Kernel pattern | Effect of die locality | Evidence |
|---|---|---|
| Small-M GEMM on resident weights (decode, MoE experts) | Gains when both compute and memory are localized: DeepGEMM FP8 at M=8 ran 1.37x faster; memory-only 0.75x, compute-only 1.04x, mismatched 1.74x slower | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Same GEMM with L2 flushed each run | Gain shrinks to 1.01-1.05x: the win is mostly L2 reuse | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Small collectives issued by SMs (NCCL All-Gather, 1 MB) | Compute pinned to one die gave 1.44x; an MPS control with the same SM count over both dies gave 0.999x | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Large device-to-device copy, streaming | Loses: 0.53x when localized, because one die's controllers carry everything | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Decode attention | Apparent 1.27x vanishes after re-tuning tiles; only 4 of 30 shapes keep >5% | [Wang et al.](https://arxiv.org/abs/2611.07535) |
| Attention on MI300X (head per XCD) | Up to 50% faster, L2 hit rate 80-97% vs about 1% for block-first order | [Choudhary et al.](https://arxiv.org/abs/2511.02132) |
| Mixed kernels on MI300X (LLM-generated swizzles) | Mean 1.29x over 10 kernels, 2.06x on transpose, 1.03x on GEMM | [SwizzlePerf](https://arxiv.org/abs/2508.20258) |
| Independent jobs, memory-bound, local data (MI300X) | CPX/NPS4 gave about 5% more aggregate stream bandwidth and 10-15% more GEMM throughput than SPX | [ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/compute-memory-modes/README.html) |
| Grouped GEMM with topology-aware SM allocation (B200) | Up to 1.22x | [Fan et al.](https://arxiv.org/abs/2609.24270) |

The pattern: locality pays when data is **reused** from a cache or is latency-critical and small; it hurts when the kernel needs the bandwidth of every HBM stack.

## ***Where It Is Now***

---

*As of December 2026, every flagship datacenter GPU is multi-die, both vendors offer a way to see the dies, and the first independent studies say the benefit is real but narrow and easy to get wrong.*

- **NVIDIA (Dec 2026).** Locality domains shipped in CUDA 13.4 (Sep 2026) and gained supplemental SMs and discovery mode in 13.5 (Nov 4, 2026), so a localized partition can use every SM on its die ([NVIDIA 13.5](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)). MLOPart remains the route for unmodified `cudaMalloc` code ([CUDA guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)).
- **First characterization.** Wang et al. (Nov 2026, eight B300s) found up to 43.5% on NCCL All-Gather with die-aware changes and 37% on DeepGEMM, and a slow path for localized allocations above 32 MiB (about 357 µs extra at 34 MiB) caused by per-2 MiB mappings with full-chip barriers and TLB invalidations; their driver patch cut 1 GiB `cuMemCreate` time about 7x ([arXiv 2611.07535](https://arxiv.org/abs/2611.07535)). Until that lands, allocate localized pools once and reuse them.
- **Die asymmetry as a scheduling problem.** Fan et al. (Sep 2026) showed up to 1.33x variation from topology-oblivious allocation, that clusters larger than 2 cannot use some driver-hidden SMs, and that asymmetry-aware placement lifts multiplexed LLM decode throughput by 10.4% on B200 ([arXiv 2609.24270](https://arxiv.org/abs/2609.24270)). This feeds directly into [[Software GPU Schedulers for Multi-Tenant Inference]], [[Prefill-Decode Multiplexing on One GPU]] and [[MIG and MPS - Sharing a GPU]].
- **Rubin.** NVIDIA's Jul 2026 deep dive describes two reticle-limited compute dies on one package over NV-HBI with 224 SMs and up to 22 TB/s of HBM4 ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)); NVIDIA's shipping spec is 19.2 TB/s ([NVIDIA](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)). Details in [[Vera Rubin Architecture]]. A four-die Rubin Ultra was reportedly cut back to two dies in June 2026; that is a SemiAnalysis report NVIDIA had not confirmed ([Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-reportedly-cancels-quad-die-rubin-ultra-gpu-in-favor-of-dual-gpu-design-report-claims-complex-design-purportedly-scrapped-over-manufacturing-execution-concerns)).
- **AMD.** MI355X halves the number of I/O dies and offers NPS2 ([ROCm MI350](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html)). Chiplet-aware work is moving into runtimes: FLEET (2026) gives each XCD its own scheduler workgroup and an L2-budgeted "chiplet-task" ([arXiv 2604.15379](https://arxiv.org/abs/2604.15379), see [[GPU-Resident Task Schedulers]]), and tritonBLAS models XCD L2 hit rates when picking tiles ([[Analytical GPU Performance Models]]).
- **Layouts, not just schedules.** Chung, Ju and Kim (Georgia Tech, 2026) show that 4 KB page interleaving and tile-shaped data rarely line up; their Chiplet-Contiguous Layout stores each chiplet's data contiguously and, in simulation of an MI300X-like 4-chiplet GPU, cut remote HBM traffic 13-21x against 4 KB interleaving on LLM FFN GEMMs ([arXiv 2606.11718](https://arxiv.org/abs/2606.11718)).

## ***Trade-offs & Open Problems***

---

*Every locality technique trades bandwidth, capacity or portability for latency and cache reuse. The biggest open problem is that the hardware still hides the map the programmer needs.*

- **Latency versus bandwidth.** Localizing memory to one die gives up the other die's controllers. Good for reuse-heavy and latency-bound kernels, bad for streaming ones (0.53x for a large copy).
- **Replication versus capacity.** Caching far data in the near L2 hides link latency but shrinks effective L2 to about 65% of physical, which hurts kernels sized to the full L2 ([Fan et al.](https://arxiv.org/abs/2609.24270)).
- **Hidden topology.** NVIDIA does not document which SMs are on which die (SemiAnalysis: GPC numbering "tells us nothing about which GPC is on each of the two dies"); AMD's round-robin rule is a driver policy that may change. Kernels that depend on either are fragile.
- **Coverage gaps.** Locality domains do not cover `cudaMalloc`, managed memory ([[Unified Memory]]), MIG, vGPU, NUMA mode or Windows, and `cuMemSetAccess` is per device, not per domain ([CUDA guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html)). Most frameworks allocate through caching allocators built on `cudaMalloc`, so they get no benefit without changes.
- **Granularity mismatch.** Interleaving works at 4 KB pages while GEMM tiles need finer, shape-dependent placement; 24 of 36 LLM GEMMs studied were "fine-optimal" ([Chung et al.](https://arxiv.org/abs/2606.11718)).
- **Measurements disagree.** "The die-to-die penalty" is 3 ns, 193 ns, ~300 cycles or ~360 cycles depending on whether data was replicated, which level is measured and under what load. Any number needs "from which SM, to which data, first touched by whom" ([[GPU Microbenchmarking]]).
- **Splitting versus sharing.** CPX, NPS4 and MLOPart give clean locality but turn one GPU into several, so a model that needs the whole GPU's memory pays multi-GPU communication costs ([[Multi-GPU Communication - NVLink and NCCL]]).
- **Tuning masks locality.** On decode attention, re-tuning tile sizes erased most of the locality gain, so a locality "win" measured against an untuned baseline can be illusory ([Wang et al.](https://arxiv.org/abs/2611.07535)).
- **What comes next.** Whether four-die parts arrive, and whether CUDA's locality domains get an AMD equivalent inside one HIP process, is open as of December 2026.

## ***Resources***

---

*Start with the CUDA guide section and the two 2026 measurement papers; the AMD partitioning blog is the clearest single page on the AMD side.*

- [CUDA Programming Guide 4.8: Locality Domains](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/locality-domains.html): NVIDIA, 2026. Definition, APIs, limitations, fork/join and graph examples.
- [Characterizing CUDA Locality Domains on Blackwell GPUs](https://arxiv.org/abs/2611.07535): Wang, Zhou, Jiang, Zhao, Nov 2026. The near/far numbers and per-kernel results.
- [Dissecting How Die Scaling Breaks GPU Fine-grained Scheduling](https://arxiv.org/abs/2609.24270): Fan et al. (SJTU, NUS, NVIDIA), Sep 2026. Floorsweeping asymmetry, remote L2/HBM latency, effective L2 capacity.
- [DGNA: Dissecting GPU NUMA Architecture](https://arxiv.org/abs/2607.19922): Liu, Chen, Carlson, Jul 2026. NUMA inside A100 and H100.
- [Dissecting NVIDIA Blackwell](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor): SemiAnalysis, Mar 2026. SM-to-L2 distance map and GPC estimates.
- [Inside NVIDIA Blackwell Ultra](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era) and [Inside NVIDIA Rubin](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/): NVIDIA, 2025 and Jul 2026.
- [CUDA 13.1](https://developer.nvidia.com/blog/nvidia-cuda-13-1-powers-next-gen-gpu-programming-with-nvidia-cuda-tile-and-performance-gains/), [13.4](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/), [13.5](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/) release blogs: MLOPart, locality domains, supplemental SMs.
- [MCM-GPU: Multi-Chip-Module GPUs for Continued Performance Scalability](https://research.nvidia.com/sites/default/files/publications/ISCA_2017_MCMGPU.pdf): Arunkumar et al., ISCA 2017. The founding paper.
- [AMD CDNA 3 white paper](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/white-papers/amd-cdna-3-white-paper.pdf), [MI350 microarchitecture](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi350.html), [MI250 microarchitecture](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi250.html): AMD.
- [Deep dive into the MI300 compute and memory partition modes](https://rocm.blogs.amd.com/software-tools-optimization/compute-memory-modes/README.html): AMD ROCm blog, Feb 2025.
- [Testing AMD's Giant MI300X](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/): Chips and Cheese, Jun 2024.
- [Optimizing Attention on GPUs by Exploiting GPU Architectural NUMA Effects](https://arxiv.org/abs/2511.02132): Choudhary et al. (Duke, AMD), 2025.
- [SwizzlePerf](https://arxiv.org/abs/2508.20258): Tschand et al. (Harvard, AMD, Stanford), 2025.
- [Making Locality-aware GEMM Compatible with Page-Granularity Placement on Chiplet GPUs](https://arxiv.org/abs/2606.11718): Chung, Ju, Kim (Georgia Tech), 2026.
- [HipKittens](https://arxiv.org/abs/2511.08083) and [FLEET](https://arxiv.org/abs/2604.15379): chiplet-aware grid order and per-XCD scheduling on MI355X/MI350.

## ***Related Notes***

---

*Read these for the API, the hardware generations and the neighbouring scheduling problems.*

- [[Green Contexts and SM Partitioning]] — The CUDA locality-domain API in full, and the green contexts it is built on.
- [[Blackwell Architecture]] — B200 and B300 as a whole: SMs, TMEM, FP4, NVL72.
- [[AMD MI300A and APU Programming]] — The APU version of the XCD story, with TPX/CPX partitioning.
- [[ROCm and HIP]] — Programming the MI300X and MI355X.
- [[MIG and MPS - Sharing a GPU]] — Hardware and software partitioning; MLOPart is an MPS mode.
- [[GPU Microbenchmarking]] — How near/far latencies are measured and why studies disagree.
- [[GPU Memory Hierarchy]] — L2, HBM and Infinity Cache in general.
- [[Thread Block Clusters and Distributed Shared Memory]] — Clusters stay inside one GPC, so inside one die.
- [[Tiled Matrix Multiplication (GEMM)]] — Grouped tile ordering, the base for XCD swizzling.
- [[ThunderKittens and Tile DSLs]] — HipKittens' chiplet-aware grid order.
- [[GPU-Resident Task Schedulers]] — FLEET's per-chiplet scheduling.
- [[Analytical GPU Performance Models]] — tritonBLAS's XCD L2 term.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Where die-aware SM allocation pays off in serving.
- [[Prefill-Decode Multiplexing on One GPU]] — SM splits for serving, which die asymmetry makes uneven.
- [[Unified Memory]] — Managed memory cannot be localized to a die.
- [[Multi-GPU Communication - NVLink and NCCL]] — What a split device turns into.
- [[NUMA]] — The CPU-side version of the same problem.
- [[AI Accelerators]] — Blackwell, MI355X and other accelerators side by side.
