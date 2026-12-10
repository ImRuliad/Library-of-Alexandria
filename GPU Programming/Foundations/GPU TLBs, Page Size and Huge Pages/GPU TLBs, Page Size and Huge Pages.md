---
tags:
  - gpu-programming
  - foundations
  - memory
  - virtual-memory
  - tlb
status: complete
sources:
  - https://arxiv.org/abs/1804.06826
  - https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/
  - https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf
  - https://grok.dragonflybsd.org/xref/open-nvidia-gpu/kernel-open/nvidia-uvm/uvm_hopper_mmu.c?r=f59818b7
  - https://lkml.iu.edu/2605.2/03807.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html
  - https://docs.nvidia.com/grace-perf-tuning-guide/os-settings.html
  - https://docs.kernel.org/gpu/amdgpu/module-parameters.html
  - https://arxiv.org/html/2508.12743v1
  - https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf
  - https://arxiv.org/html/2407.07850v1
  - https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300-mi200-performance-counters.html
  - https://arch.cs.ucdavis.edu/gpu/memory/2014/02/15/gpummu.html
  - https://scholarship.libraries.rutgers.edu/esploro/outputs/technicalDocumentation/Architectural-Support-for-Address-Translation-on/991031549979704646
  - https://bibtex.github.io/ASPLOS-2014-PichaiHB.html
  - https://arxiv.org/abs/1804.11265
  - https://www.pdl.cmu.edu/PDL-FTP/PowerMgmt/mask-asplos18.pdf
  - https://zoon17.github.io/pdfs/CLAP_micro25.pdf
  - https://api.crossref.org/works/10.1145%2F3725843.3756069
  - https://arxiv.org/html/2606.00486
  - https://research.nvidia.com/publication/2026-09_sharemmu-supporting-secure-address-translation-sharing-among-untrusted
  - https://forums.developer.nvidia.com/t/virtual-memory-management-minimum-granularity/268699
  - https://forums.developer.nvidia.com/t/inquiry-about-gpu-on-device-tlb-behavior/345240
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Virtual Addresses on a GPU|Virtual Addresses on a GPU]]
    - [[#TLB Reach|TLB Reach]]
    - [[#Why GPUs Feel TLB Misses Differently|Why GPUs Feel TLB Misses Differently]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Translation Path of One Load|The Translation Path of One Load]]
    - [[#NVIDIA Page Sizes and Page Tables|NVIDIA Page Sizes and Page Tables]]
    - [[#AMD PTE Fragments|AMD PTE Fragments]]
    - [[#Measured TLB Reach|Measured TLB Reach]]
    - [[#Worked Example, What a Miss Costs|Worked Example, What a Miss Costs]]
    - [[#Host Memory the GPU Touches - THP and HugeTLB|Host Memory the GPU Touches - THP and HugeTLB]]
    - [[#Code - Huge Pages for a Buffer the GPU Reads|Code - Huge Pages for a Buffer the GPU Reads]]
    - [[#Measuring TLB Effects|Measuring TLB Effects]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every GPU load to global memory uses a virtual address that must be translated to a physical one, and the TLBs that cache those translations are small. Page size decides how much memory each TLB entry covers, so it quietly decides whether a big kernel streams at full speed or stalls on page-table walks.*

- **Translation is a hidden level of the memory hierarchy.** On a V100, an access that misses L2 takes about 375 cycles if the TLB hits and about 1,029 cycles if it also misses ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)).
- **NVIDIA uses big pages by default.** `cudaMalloc` memory uses 2 MB GPU pages, and "NVIDIA GPUs support multiple physical page sizes, but prefer 2MiB physical pages or larger" ([CUDA Programming Guide 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)). The page-table format supports 4 KiB, 64 KiB, 2 MiB and, in Hopper's driver code, 512 MiB pages.
- **AMD uses "fragments" instead.** Each 4 KiB page-table entry carries a 5-bit fragment field; when the driver finds physically contiguous runs, the GPU's L1 TLB can cache one entry for the whole run ([Wahlgren et al., 2025](https://arxiv.org/html/2508.12743v1)).
- **Reach is what matters:** entries times page size. V100's L1 TLB reaches about 32 MiB and its L2 TLB about 8 GiB ([Jia et al.](https://arxiv.org/abs/1804.06826)); MI300X in Chips and Cheese's tests behaves like 4 KB pages with about 64 MB of reach per XCD and a 47.1 ns miss penalty ([Chips and Cheese, 2024](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).
- **The danger zone is CPU-allocated memory.** On coherent and unified systems (Grace Hopper, MI300A, HMM), the GPU can use the CPU's 4 or 64 KiB pages, and "accesses to large virtual memory areas will cause significant TLB misses" ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)). Huge pages (THP or HugeTLB) on the host fix most of it.
- **Where it is now (Dec 2026):** NVIDIA recommends 64K-page kernels and 2 MB multi-size THP on Grace; LLNL calls huge pages "a best practice" on El Capitan's MI300A; research has moved to chiplet-aware page sizes and TLB prefetching (MICRO 2025) and shared-TLB security (MICRO 2026).

## ***The Problem***
---
*A GPU keeps tens of thousands of memory requests in flight across gigabytes of HBM, but it can only cache a few thousand address translations. When the working set outgrows what the TLBs cover, many warps stall on the same slow page-table walks at once.*

GPUs, like CPUs, give each process a virtual address space. That buys isolation between processes, pointer sharing with the CPU ([[Unified Memory]]), and on-demand paging. The price is that every access that leaves the core's virtually indexed caches needs a translation.

The numbers do not line up well. A 32 GB V100 has 32 GB of HBM, but its L2 TLB covers about 8 GiB ([Jia et al.](https://arxiv.org/abs/1804.06826)). An MI300X has 192 GB of HBM, but Chips and Cheese measured about 64 MB of TLB reach per XCD at 4 KB granularity ([Chips and Cheese](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)). A kernel that streams across the whole memory, or chases pointers through a big graph or hash table, keeps falling out of the TLB.

Two things make it worse on a GPU than on a CPU:

1. **Many misses at once.** A warp's 32 loads, after [[Memory Coalescing]], can still touch several pages, and thousands of warps run together. The CUDA guide says plainly that "TLB misses are generally significantly more expensive on the GPU compared to the CPU" ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)).
2. **Memory the GPU did not allocate.** When the GPU reads memory that the CPU allocated, through a shared page table, it inherits the CPU's small pages. LLNL found that default 4 KB pages "can cause a 15% performance overhead on the GPU (due to the GPU TLB size)" on MI300A (see [[AMD MI300A and APU Programming]]).

## ***Foundations***
---
*Three ideas carry the whole note: how a GPU address is translated, how far one TLB entry reaches, and why a GPU's latency hiding only partly covers a miss.*

### Virtual Addresses on a GPU

- **Page table:** a tree in memory that maps virtual pages to physical frames. A walk reads one entry per level. See [[Virtual Memory and Paging]] for the CPU version.
- **TLB (translation lookaside buffer):** a small cache of recent translations. GPUs have a private L1 TLB near each SM (NVIDIA) or compute unit (AMD's "unified translation cache L1", UTCL1), a larger shared L2 TLB, and a page-walk unit with its own caches.
- **GMMU:** the GPU's memory management unit. On a discrete GPU it walks the GPU's own page tables, which the driver builds. On a coherent system it can also use the CPU's tables through ATS ([[Coherent CPU-GPU Superchips]]).
- **Where translation happens:** on Volta, "the L1 data cache is indexed by virtual addresses, and the L2 data cache by physical addresses", so L1 hits need no translation and only L1 misses go through the TLBs ([Jia et al.](https://arxiv.org/abs/1804.06826)).
- **Page fault:** if the walk finds no valid entry, the GPU raises a replayable fault that the driver services, which is how [[Unified Memory]] migrates pages on demand.

### TLB Reach

The amount of memory a TLB can cover without missing is its reach:

$$
R = N_{\text{entries}} \times P_{\text{page}}
$$

*In plain English: a TLB with N entries can map N pages, so reach grows in direct proportion to page size.* A small example with real numbers: Chips and Cheese's estimate of about 16,384 entries per MI300X XCD at 4 KiB gives

$$
R = 16{,}384 \times 4\ \text{KiB} = 64\ \text{MiB}
$$

The same entry count at 2 MiB per entry would reach 32 GiB, 512 times as far. That ratio is the whole case for huge pages.

### Why GPUs Feel TLB Misses Differently

| | CPU core | GPU SM or CU |
|---|---|---|
| Requests in flight | A few dozen | Thousands across warps |
| Effect of one miss | One thread waits; out-of-order core keeps going | Every warp that touches the page waits on the same walk |
| Default page for its own allocations | 4 KiB (x86), 4 to 64 KiB (Arm) | 2 MiB (NVIDIA `cudaMalloc`), 2 MB fragments (AMD `hipMalloc`) |
| Hides a miss by | Out-of-order execution, prefetch | Switching to other warps, if any are ready |

GPUs are built to hide latency ([[Occupancy and Latency Hiding]]), so a bulk streaming kernel with 2 MiB pages often shows no measurable TLB cost. In an NVIDIA forum thread on H100, pre-touching pages before a memory-bound GEMV did not change its run time, and Robert Crovella called the GPU "a latency hiding machine" ([NVIDIA forums](https://forums.developer.nvidia.com/t/inquiry-about-gpu-on-device-tlb-behavior/345240)). The cost shows up with small pages, random access, pointer chasing, or too few warps to hide a walk.

## ***How We Got Here***
---
*GPU virtual memory went from a private driver detail to a shared, CPU-compatible system in about a decade. Each step added either bigger pages or more ways for the CPU's small pages to reach the GPU.*

```mermaid
timeline
    title GPU address translation
    2012-2014 : Kepler and Maxwell, 128 KiB big pages, three TLB levels
              : Research shows GPUs can use x86 page tables (HPCA and ASPLOS 2014)
    2016 : Pascal, 49-bit VA, 5-level tables, 4K / 64K / 2M pages, page faulting
    2017-2018 : Volta, 8 GiB L2 TLB reach; Mosaic and MASK papers
    2022-2023 : Hopper, 57-bit VA, 6 levels, 512 MiB PTEs; Grace Hopper shares CPU page tables via ATS
    2023-2024 : MI300A one HBM pool for CPU and GPU; fragments decide TLB reach
    2025-2026 : Huge pages as standard practice on El Capitan and Grace; chiplet-aware paging research
```

- **Kepler and Maxwell.** Microbenchmarks found an L1 TLB covering about 2 MiB at 128 KiB granularity, an L2 TLB covering about 128 MiB and a third level covering about 2 GiB ([Jia et al.](https://arxiv.org/abs/1804.06826)).
- **2014, GPUs on CPU page tables.** Power, Hill and Wood showed a GPU MMU for x86-64 page tables with "per-compute unit TLBs, a shared highly-threaded page table walker" and a page-walk cache. TLBs placed after the coalescer and scratchpad cut translation requests 6.8x, and the design cost "less than 2% over ideal address translation" with 4 KB pages ([HPCA 2014](https://arch.cs.ucdavis.edu/gpu/memory/2014/02/15/gpummu.html)). Bharath Pichai, Lisa Hsu and Abhishek Bhattacharjee ([ASPLOS 2014, pp. 743-758](https://bibtex.github.io/ASPLOS-2014-PichaiHB.html)) showed that "modestly TLB-aware designs" bring overhead into the 5 to 15% range accepted on CPUs ([Rutgers report](https://scholarship.libraries.rutgers.edu/esploro/outputs/technicalDocumentation/Architectural-Support-for-Address-Translation-on/991031549979704646)).
- **2016, Pascal.** A new format with "Upto 49 Bits of VA", five levels, 4 KiB small, 64 KiB big and 2 MiB pages, and "Dropped support for 128KB Big Pages" ([Pascal MMU format](https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf)). Pascal also brought GPU page faulting, which made [[Unified Memory]] demand paging possible.
- **2017-2018, page size as a research problem.** Mosaic (MICRO 2017) noted GPUs "face a trade-off on how the page size used for memory management affects address translation and demand paging", and kept base pages contiguous so they could be promoted to large pages without migration ([Ausavarungnirun et al.](https://arxiv.org/abs/1804.11265)). MASK (ASPLOS 2018) showed that applications sharing a GPU fight over the shared L2 TLB, and improved system throughput 57.8% over a baseline GPU TLB ([MASK](https://www.pdl.cmu.edu/PDL-FTP/PowerMgmt/mask-asplos18.pdf)).
- **2018, Volta.** L1 TLB reach of 32 MiB with 2 MiB entries and L2 TLB reach of about 8 GiB, "larger than previous architectures" ([Jia et al.](https://arxiv.org/abs/1804.06826)).
- **2022-2023, Hopper and Grace.** Hopper's MMU (version 3) uses a 57-bit virtual address and six levels, with 2 MiB PTEs at PDE0 and 512 MiB PTEs at PDE1 ([UVM Hopper code](https://grok.dragonflybsd.org/xref/open-nvidia-gpu/kernel-open/nvidia-uvm/uvm_hopper_mmu.c?r=f59818b7)). Grace Hopper gave CPU and GPU "a logically combined page table", which is where small CPU pages started to hurt GPU kernels ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)).
- **2023-2025, MI300A.** CPU and GPU share one HBM pool but keep two page tables; the GPU's speed on a buffer depends on how contiguous the driver could make it ([[AMD MI300A and APU Programming]]).

## ***How It Works***
---
*A load misses L1, looks up the SM's TLB, then the shared TLB, then walks the page table, and only then reaches L2 with a physical address. Page size and contiguity decide how often each step happens.*

### The Translation Path of One Load

```mermaid
flowchart TD
    A[Warp issues global load<br>virtual address] --> B{L1 data cache hit?<br>virtually indexed}
    B -- yes --> Z[Data returned, no translation]
    B -- no --> C{L1 TLB hit?<br>per SM or CU}
    C -- yes --> H[Physical address to L2]
    C -- no --> D{L2 TLB hit?<br>shared}
    D -- yes --> H
    D -- no --> E[Page-table walk<br>walk caches, then memory]
    E --> F{Valid PTE?}
    F -- yes --> G[Fill L2 and L1 TLB] --> H
    F -- no --> I[Replayable fault<br>driver maps or migrates page]
    I --> E
    H --> J{L2 hit?}
    J -- yes --> K[Data]
    J -- no --> L[HBM] --> K
```

Every level is shared by many warps. When one warp misses, the hardware merges later requests for the same page into the same walk (miss-status registers), which is why a stream of misses costs less than the single-miss latency times their number.

### NVIDIA Page Sizes and Page Tables

| Generation | VA bits | Levels | Page sizes in the format |
|---|---|---|---|
| Kepler, Maxwell | | | 4 KiB small, 128 KiB big (microbenchmarks also see 2 MiB entries) |
| Pascal to Ampere | 49 | 5 (PD3, PD2, PD1, PD0, PT) | 4 KiB, 64 KiB, 2 MiB |
| Hopper and later (MMU v3) | 57 | 6 (PDE4 to PTE) | 4 KiB, 64 KiB, 2 MiB, 512 MiB |

Sources: [Pascal MMU format](https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf), [UVM Hopper code](https://grok.dragonflybsd.org/xref/open-nvidia-gpu/kernel-open/nvidia-uvm/uvm_hopper_mmu.c?r=f59818b7), [nova-core MMU v3 patch](https://lkml.iu.edu/2605.2/03807.html).

How the tree picks a size:

- **Dual PDE.** The lowest directory entry "has two pointers, one to map small pages and one to map big pages" ([Pascal format](https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf)), so 4 KiB and 64 KiB pages can be mixed inside one 2 MiB region. Hopper keeps this as a 128-bit entry with "both big (64KB) and small (4KB) page table pointers" ([nova-core patch](https://lkml.iu.edu/2605.2/03807.html)).
- **Large leaves.** A PDE0 entry marked valid "is a 2MB PTE" ([Pascal format](https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf)); on Hopper a PDE1 entry can be a 512 MiB PTE ([UVM code](https://grok.dragonflybsd.org/xref/open-nvidia-gpu/kernel-open/nvidia-uvm/uvm_hopper_mmu.c?r=f59818b7)).
- **What you get by default.** `cudaMalloc` uses a 2 MB GPU page; `cudaMallocManaged` uses 2 MB once GPU-resident and the system page size while CPU-resident ([CUDA guide, Table 7](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)). The [[CUDA Virtual Memory Management and Memory Ballooning|virtual memory management API]] reports a minimum granularity of 2 MB (seen on an RTX 3090 with CUDA 12; [NVIDIA forums](https://forums.developer.nvidia.com/t/virtual-memory-management-minimum-granularity/268699)).

NVIDIA does not publish TLB sizes. Everything known about entry counts comes from microbenchmarks ([[GPU Microbenchmarking]]).

### AMD PTE Fragments

AMD's GPU page tables are built from 4 KiB entries, but "each PTE has a 5-bit fragment field", the driver "sets the fragment field opportunistically by scanning for maximal contiguous page ranges", and "the GPU L1 TLB can store a single entry for a whole fragment, greatly increasing its reach" ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).

- **Size is a power of two in pages:** a fragment value of 4 means 64 KiB and 9 means 2 MiB; the `amdgpu.vm_fragment_size` module parameter overrides the default ("4 = 64K, 9 = 2M"; [kernel docs](https://docs.kernel.org/gpu/amdgpu/module-parameters.html)).
- **It is invisible to user code.** "The size of fragments in the page table cannot be read directly from userspace", so researchers count TLB misses as a proxy ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).
- **Contiguity decides reach.** On MI300A STREAM TRIAD, `hipMalloc` buffers had about 158K GPU TLB misses and every other allocator 1.0 to 1.2 million, because "up-front allocators can more easily ensure high contiguity"; `hipMalloc` reached 3.5 to 3.6 TB/s against about 1.8 to 1.9 TB/s for `malloc` ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).

| | NVIDIA large pages | AMD fragments |
|---|---|---|
| Unit in the table | A distinct 64 KiB, 2 MiB or 512 MiB entry | Many 4 KiB entries tagged as one run |
| Who decides | Driver picks page size at map time | Driver tags runs it finds contiguous |
| Mixing sizes | Dual PDE for 4 KiB and 64 KiB inside 2 MiB | Any power-of-two run, per PTE |
| Failure mode | Small CPU pages on shared tables | Fragmented physical memory gives short runs |

### Measured TLB Reach

| GPU | L1 TLB reach (entry) | L2 TLB reach (entry) | Source |
|---|---|---|---|
| Kepler K80, Maxwell M60 | ~2 MiB (128 KiB) | ~128 MiB (2 MiB), plus L3 ~2 GiB | [Jia et al., 2018](https://arxiv.org/abs/1804.06826) |
| Pascal P100, P4 | ~32 MiB (2 MiB) | ~2 GiB (32 MiB) | [Jia et al., 2018](https://arxiv.org/abs/1804.06826) |
| Volta V100 | 32 MiB (2 MiB) | ~8 GiB (32 MiB) | [Jia et al., 2018](https://arxiv.org/abs/1804.06826) |
| MI300X (CDNA 3) | ~64 MB per XCD at 4 KB (estimated 16,384 entries) | Not separated; 47.1 ns miss | [Chips and Cheese, 2024](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/) |

Reading the table:

- **Entry counts are derived, not published.** 32 MiB reach at 2 MiB per entry implies about 16 L1 TLB entries on Volta; 8 GiB at 32 MiB implies about 256 L2 TLB entries. Jia et al. report coverage and entry granularity, not counts.
- **No public Hopper or Blackwell TLB study turned up.** The 2025-2026 Blackwell microbenchmark papers this vault cites measure caches and bandwidth but not translation (see [[GPU Microbenchmarking]]).
- **MI300X's 4 KB result is a test condition.** Chips and Cheese split the pointer chase across workgroups to use more TLB instances, which revealed the full 256 MB Infinity Cache at about 218 ns, and noted that with misses reduced, MI300X's VRAM latency was comparable to H100's ([Chips and Cheese](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).

### Worked Example, What a Miss Costs

Average latency of an access that misses L2, with TLB miss rate $m$:

$$
t_{\text{avg}} = t_{\text{TLB hit}} + m \cdot (t_{\text{TLB miss}} - t_{\text{TLB hit}})
$$

*In plain English: each TLB miss adds the walk time on top of the normal memory access, weighted by how often it happens.* With V100's numbers (375 cycles with a TLB hit, 1,029 with a miss; [Jia et al.](https://arxiv.org/abs/1804.06826)) and 10% of accesses missing:

$$
t_{\text{avg}} = 375 + 0.10 \times (1{,}029 - 375) = 375 + 65.4 \approx 440\ \text{cycles}
$$

That is 17% slower per access. A kernel with enough warps hides much of it; a pointer chase with one dependent load per step does not.

Now the reach side, for a 32 GB V100. With 2 MiB pages the whole memory needs

$$
\frac{32 \times 2^{30}}{2^{21}} = 16{,}384\ \text{translations}
$$

but the L2 TLB holds about 8 GiB worth, a quarter of it. With 4 KiB pages the same memory needs 8.4 million translations, and an L1 TLB of about 16 entries would cover only 64 KiB. This is why random access over CPU-allocated 4 KiB memory is the worst case on any GPU.

The simulation literature shows how large the gap can be. In an Accel-Sim model of an Ampere RTX 3070-class GPU with 4 KB pages and a 1,024-entry L2 TLB, 9 of 24 workloads were TLB-sensitive, and switching to 2 MB pages sped up the capacity-bound ones 2.2x to 128x ([Anik et al., 2026 preprint](https://arxiv.org/html/2606.00486)). Real NVIDIA GPUs avoid most of this by using 2 MiB pages for device memory, which is the point.

### Host Memory the GPU Touches - THP and HugeTLB

On a discrete GPU, `cudaMalloc` memory is already on big pages. The page-size question is about memory the CPU allocated that the GPU then reads in place: system-allocated memory on Grace Hopper and Grace Blackwell, `malloc` memory on MI300A, and HMM on x86 ([[Heterogeneous Memory and GPU Drivers]]).

Linux offers two ways to back it with huge pages (details in [[Huge Pages and Folios]]):

- **Transparent huge pages (THP):** the kernel uses huge pages when an aligned region of at least that size is faulted in, and khugepaged collapses small pages later. Easy, but not guaranteed, and it depends on free contiguous memory ([[Memory Compaction and Anti-Fragmentation]]).
- **HugeTLB (hugetlbfs):** a reserved pool of huge pages, guaranteed but set up by the administrator and requested explicitly by the program.

What vendors and sites recommend, as of late 2026:

| Platform | Recommendation | Source |
|---|---|---|
| Grace (NVIDIA) | 64K-page kernel; 2 MB multi-size THP set to `madvise`, 512 MB THP set to `never` "Unless you have measured a benefit"; glibc 2.43+ requests THP for `malloc` on AArch64 by default | [Grace tuning guide](https://docs.nvidia.com/grace-perf-tuning-guide/os-settings.html) |
| Grace Hopper (measured) | 64 KB pages: allocation and freeing 4.6x to 38x faster, Qiskit up to 2.5x (managed) and 4x (system) faster, but some Rodinia codes 1.1x to 2.1x slower | [Schieffer et al., 2024](https://arxiv.org/html/2407.07850v1) |
| MI300A (LLNL El Capitan) | Huge pages "a best practice"; THP via `--setattr=thp=always`; HugeTLB via libhugetlbfs and `HUGETLB_MORECORE=yes`; "Do not use Cray huge pages modules"; `hipMalloc` "already requests 2MB huge pages" | [LLNL huge-pages guide, Oct 2025](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf) |

One caveat from NVIDIA: "huge page sizes may not be kept when migrating memory to the GPU or placing it through first-touch on the GPU" ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)). Huge pages help most for data that stays where the CPU put it.

Huge pages also help outside the GPU. On El Capitan, MARBL's network memory-registration cache overflowed with 4 KB pages, and 2 MB pages meant "O(100) fewer entries" and stable performance ([LLNL](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf)); see [[GPUDirect RDMA and Storage]].

### Code - Huge Pages for a Buffer the GPU Reads

On a system where the GPU can read `malloc` memory directly (Grace Hopper, MI300A, or HMM), ask for huge pages on a large host buffer before anyone touches it:

```cpp
#include <sys/mman.h>
#include <cstdlib>

constexpr size_t HUGE = 2ull << 20;                       // 2 MiB
size_t bytes = ((n * sizeof(float)) + HUGE - 1) & ~(HUGE - 1);
float* x = static_cast<float*>(std::aligned_alloc(HUGE, bytes));
madvise(x, bytes, MADV_HUGEPAGE);                         // hint: back with THP
for (size_t i = 0; i < n; ++i) x[i] = 1.0f;               // CPU first touch
scale<<<blocks, threads>>>(x, n, 2.0f);                   // GPU reads x in place
```

- **Line 4:** round the size up to a multiple of 2 MiB, because THP only uses huge pages for aligned regions at least that large ([LLNL](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf)).
- **Line 5:** allocate on a 2 MiB boundary so each 2 MiB of virtual space can map one huge page.
- **Line 6:** mark the range as wanting THP. This matters when THP is set to `madvise`, which is NVIDIA's suggested 2 MB setting on Grace.
- **Line 7:** the CPU touches the pages first, so they are created as huge pages in CPU memory. If the GPU touched them first, the size might not be kept, per the caveat above.
- **Line 8:** the kernel reads the same pointer. With one translation per 2 MiB instead of per 4 or 64 KiB, the GPU's TLBs cover 32 to 512 times more of the array.

On HIP, the MI300A answer is simpler: allocate with `hipMalloc`, which gets 2 MB-sized fragments regardless of host settings ([[AMD MI300A and APU Programming]]).

### Measuring TLB Effects

- **AMD counters.** MI200 and MI300 expose `TCP_UTCL1_REQUEST`, `TCP_UTCL1_TRANSLATION_HIT`, `TCP_UTCL1_TRANSLATION_MISS` and `TCP_UTCL1_PERMISSION_MISS` per L1 cache instance, and busy and stall counters for the UTCL2 ([ROCm counters](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300-mi200-performance-counters.html)). A high translation-miss count on a streaming kernel points to short fragments.
- **Microbenchmarks.** A pointer chase with a page-sized stride, swept over array size, shows each TLB level as a latency step ([[GPU Microbenchmarking]]). Split the chase across blocks to separate TLB reach from cache capacity, as Chips and Cheese did.
- **A/B the allocator or page size.** Run the same kernel on `cudaMalloc`/`hipMalloc` memory and on system memory with and without THP. If the gap closes with huge pages, translation was the cost.
- **Warm-up in benchmarks.** TLB state is one more thing a warm-up loop settles ([[Benchmarking GPU Kernels Correctly]]).

## ***Where It Is Now***
---
*As of December 2026, device memory on both vendors uses 2 MB-class translations by default, and the practical problem has moved to CPU-allocated memory on coherent and unified systems. Research has moved to multi-chiplet GPUs and shared accelerators.*

- **NVIDIA guidance (CUDA 13.4, 2026):** GPUs "prefer 2MiB physical pages or larger"; small pages give "less (virtual) memory fragmentation but more TLB misses"; and "applications should not tune their performance to the physical page size of a given processor" ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)).
- **Grace systems (2026):** 64K base pages are "the recommended default", 2 MB mTHP via `madvise` for most workloads, and glibc 2.43 turns THP on for `malloc` on AArch64 unless `GLIBC_TUNABLES=glibc.malloc.hugetlb=0` ([Grace tuning guide](https://docs.nvidia.com/grace-perf-tuning-guide/os-settings.html)).
- **El Capitan (2025-2026):** LLNL's MI300A guidance treats huge pages as standard practice and `hipMalloc` as the TLB-friendly allocator ([[AMD MI300A and APU Programming]]).
- **Open drivers (2026):** the Rust nova-core driver for NVIDIA GPUs is adding MMU v2 and v3 page-table types upstream (patch series through v12 in 2026), which documents Hopper's 57-bit, six-level layout in public kernel code ([nova-core patch](https://lkml.iu.edu/2605.2/03807.html)).
- **Research (2025-2026):**
    - **CLAP (MICRO 2025):** on multi-chip-module GPUs, picks a page-like placement size per data structure so data stays on the chiplet that uses it; 19.2% over 2 MB pages and 17.5% over 64 KB pages on average, in simulation ([Park et al.](https://zoon17.github.io/pdfs/CLAP_micro25.pdf)). See [[Multi-Die GPUs and Locality Domains]].
    - **LATPC (MICRO 2025):** locality-aware TLB prefetching and miss-register compression for GPU translation ([Ha et al.](https://api.crossref.org/works/10.1145%2F3725843.3756069)).
    - **Dead-entry TLB misses (2026 preprint):** in simulation, over 99% of L2 TLB misses in the most TLB-sensitive workloads hit entries that were evicted before reuse ([Anik et al.](https://arxiv.org/html/2606.00486)).
    - **ShareMMU (MICRO 2026):** lets untrusted accelerators share pre-translated addresses safely, at 1.66% overhead against an unsecured baseline ([NVIDIA Research](https://research.nvidia.com/publication/2026-09_sharemmu-supporting-secure-address-translation-sharing-among-untrusted)).

## ***Trade-offs & Open Problems***
---
*Bigger pages buy reach and cost flexibility. Every place a page has to move, split or be shared makes the trade harder.*

| Choice | Gains | Costs |
|---|---|---|
| 4 KiB pages | Fine-grained migration, little internal fragmentation | Tiny reach, many walks on GPU |
| 64 KiB pages | Middle ground; Grace's recommended base page | 16x more translations than 2 MiB |
| 2 MiB pages | Default for device memory; good reach | Costlier migration and faults; needs contiguous memory |
| 512 MiB pages (Hopper) or 512 MB THP (64K Arm kernels) | Enormous reach | Very coarse; NVIDIA says 512 MB THP "might be too large for many workloads" |

- **Migration vs translation.** "Memory migration is generally more expensive with larger page sizes" ([CUDA guide](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html)). Mosaic's answer, keep base pages physically contiguous so they can be promoted later, has not visibly shipped in a public driver.
- **Huge pages do not survive every path.** GPU first touch or migration can drop them, and THP depends on the kernel finding contiguous memory, which fragments over long jobs.
- **Page placement on multi-die GPUs.** A 2 MiB page lives on one die's memory; if two dies share it, one pays remote access. CLAP-style per-structure sizing is still research ([[Chiplet-Aware Data Layouts for GEMM]] is a planned note on the data-layout side).
- **Shared TLBs leak and contend.** Tenants that share a GPU share its L2 TLB, which MASK showed costs throughput and ShareMMU shows can leak information ([[MIG and MPS - Sharing a GPU]], [[Confidential Computing on GPUs]]).
- **No vendor documentation of TLB sizes.** Programmers infer reach from 2018-era Volta numbers and one MI300X article. A public Hopper or Blackwell TLB study would be useful.
- **Reach is falling behind capacity.** HBM grew from 32 GB (V100) to 288 GB-class parts, while measured L2 TLB reach stayed in the gigabytes. Random-access kernels over a full GPU's memory will keep missing even on 2 MiB pages.

## ***Resources***
---
*Start with the CUDA guide's page-size paragraphs and the Volta dissection; use the MI300A paper and the LLNL and Grace guides for practice.*

**Primary sources**
- [CUDA Programming Guide 13.4, Unified Memory](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/unified-memory.html): page sizes per allocator, the TLB vs migration trade-off.
- [NVIDIA Pascal MMU format](https://nvidia.github.io/open-gpu-doc/pascal/gp100-mmu-format.pdf): 49-bit VA, five levels, dual PDE, 2 MiB PTEs.
- [UVM Hopper MMU code](https://grok.dragonflybsd.org/xref/open-nvidia-gpu/kernel-open/nvidia-uvm/uvm_hopper_mmu.c?r=f59818b7) and [nova-core MMU v3 patch](https://lkml.iu.edu/2605.2/03807.html): 57-bit VA, six levels, 512 MiB PTEs.
- [NVIDIA Grace tuning guide, OS settings](https://docs.nvidia.com/grace-perf-tuning-guide/os-settings.html): 64K pages, mTHP, glibc THP.
- [amdgpu module parameters](https://docs.kernel.org/gpu/amdgpu/module-parameters.html): `vm_fragment_size`.
- [ROCm MI300/MI200 performance counters](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300-mi200-performance-counters.html): UTCL1 and UTCL2 counters.
- [LLNL MI300A huge-pages guide (Oct 2025)](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf).

**Measurements**
- [Jia et al., Dissecting Volta via Microbenchmarking (2018)](https://arxiv.org/abs/1804.06826): TLB reach from Kepler to Volta, TLB-miss latency.
- [Chips and Cheese, Testing AMD's Giant MI300X (2024)](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/): 4 KB reach and 47.1 ns miss.
- [Wahlgren et al., Dissecting CPU-GPU Unified Physical Memory on MI300A (2025)](https://arxiv.org/html/2508.12743v1): fragments and TLB misses by allocator.
- [Schieffer et al., Grace Hopper first look (2024)](https://arxiv.org/html/2407.07850v1): 4 KB vs 64 KB system pages.

**Research**
- [Power, Hill and Wood, HPCA 2014](https://arch.cs.ucdavis.edu/gpu/memory/2014/02/15/gpummu.html); [Pichai, Hsu and Bhattacharjee, ASPLOS 2014](https://bibtex.github.io/ASPLOS-2014-PichaiHB.html) ([abstract](https://scholarship.libraries.rutgers.edu/esploro/outputs/technicalDocumentation/Architectural-Support-for-Address-Translation-on/991031549979704646)).
- [Mosaic, MICRO 2017](https://arxiv.org/abs/1804.11265); [MASK, ASPLOS 2018](https://www.pdl.cmu.edu/PDL-FTP/PowerMgmt/mask-asplos18.pdf).
- [CLAP, MICRO 2025](https://zoon17.github.io/pdfs/CLAP_micro25.pdf); [LATPC, MICRO 2025](https://api.crossref.org/works/10.1145%2F3725843.3756069); [ShareMMU, MICRO 2026](https://research.nvidia.com/publication/2026-09_sharemmu-supporting-secure-address-translation-sharing-among-untrusted); [Dead-entry TLB misses (2026 preprint)](https://arxiv.org/html/2606.00486).

## ***Related Notes***
---
*The CPU side of paging lives in the Operating Systems notes; the GPU notes below are where page size changes real results.*

- [[GPU Memory Hierarchy]] — The caches that sit in front of and behind the TLBs.
- [[Virtual Memory and Paging]] — Page tables and TLBs in general.
- [[Huge Pages and Folios]] — THP, hugetlbfs, mTHP and folios on the Linux side.
- [[Memory Compaction and Anti-Fragmentation]] — Why the kernel sometimes cannot find a huge page.
- [[Heterogeneous Memory and GPU Drivers]] — HMM and how drivers mirror CPU page tables.
- [[Unified Memory]] — Demand paging, faults and migration, where page size trades against migration cost.
- [[Coherent CPU-GPU Superchips]] — Grace Hopper's shared page table and ATS.
- [[AMD MI300A and APU Programming]] — Fragments and allocator choice on one HBM pool.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — EGM's 2 MB mappings and TLB reach on large allocations.
- [[OpenMP Target Offload and Zero-Copy]] — Zero-copy moves page faults and TLB costs into kernels.
- [[GPU Microbenchmarking]] — Pointer chases that measure TLB reach.
- [[Benchmarking GPU Kernels Correctly]] — Warm-up that settles TLB state.
- [[Memory Coalescing]] — Fewer, wider transactions also mean fewer translations.
- [[Occupancy and Latency Hiding]] — Why enough warps hide most walks.
- [[Multi-Die GPUs and Locality Domains]] — Page placement across dies.
- [[MIG and MPS - Sharing a GPU]] — Tenants sharing translation hardware.
- [[GPUDirect RDMA and Storage]] — Registration caches that also grow with small pages.
- [[CUDA Virtual Memory Management and Memory Ballooning]] — `cuMemCreate` and 2 MB granularity (planned).
- [[Pinned Host Memory and Transfer Pools]] — Page-locked host buffers (planned).
- [[Chiplet-Aware Data Layouts for GEMM]] — Page-granularity interleaving on multi-die GPUs (planned).
- [[Confidential Computing on GPUs]] — Isolation on shared GPUs (planned).
- [[Memory Allocators]] — Pooling, which keeps memory contiguous and fragments long.
