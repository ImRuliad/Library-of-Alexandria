---
tags:
  - gpu-programming
  - hardware
  - amd
  - mi300a
  - apu
  - unified-memory
  - rocm
  - hpc
status: complete
sources:
  - https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf
  - https://www.amd.com/en/blogs/2023/introducing-the-amd-instinct-mi300-series-acceler.html
  - https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html
  - https://rocm.docs.amd.com/projects/HIP/en/docs-6.3.3/how-to/hip_runtime_api/memory_management/unified_memory.html
  - https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/gpu-partitioning/mi300a/index.html
  - https://arxiv.org/html/2508.12743v1
  - https://arxiv.org/html/2508.11298v2
  - https://arxiv.org/abs/2405.00436
  - https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf
  - https://arxiv.org/html/2602.10262v1
  - https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management
  - https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-gpu-programming
  - https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf
  - https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf
  - https://www.top500.org/resources/top-systems/el-capitan-doennsallnl
  - https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/
  - https://top500.org/lists/top500/2026/11/highs/
  - https://www.hlrs.de/news/detail/first-benchmark-study-of-the-amd-mi300a-apu-for-training-large-language-models
  - https://www.techradar.com/pro/amd-unveils-puzzling-new-mi355x-ai-gpu-as-it-acknowledges-there-wont-be-any-ai-apu-for-now
  - https://www.tomshardware.com/pc-components/gpus/amd-to-split-flagship-ai-gpus-into-specialized-lineups-for-for-ai-and-hpc-add-ualink-instinct-mi400-series-models-takes-a-different-path
  - https://www.amd.com/en/blogs/2026/amd-powers-4-of-10-most-powerful-supercomputers.html
  - https://www.theregister.com/2013/05/01/amd_huma/
  - https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html
  - https://fs.hlrs.de/projects/par/events/2025/GPU-AMD/day1/02.APU_Programming_Model.pdf
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Package, One Pool of HBM|One Package, One Pool of HBM]]
    - [[#Two Page Tables Kept in Sync by HMM|Two Page Tables Kept in Sync by HMM]]
    - [[#XNACK - Letting the GPU Take a Page Fault|XNACK - Letting the GPU Take a Page Fault]]
    - [[#Up-Front vs On-Demand Allocators|Up-Front vs On-Demand Allocators]]
    - [[#Fragments, TLB Reach and Huge Pages|Fragments, TLB Reach and Huge Pages]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Inside the Package|Inside the Package]]
    - [[#What a GPU Page Fault Costs|What a GPU Page Fault Costs]]
    - [[#Allocator Choice and Bandwidth|Allocator Choice and Bandwidth]]
    - [[#Code: One Buffer, No Copies|Code: One Buffer, No Copies]]
    - [[#OpenMP Zero-Copy|OpenMP Zero-Copy]]
    - [[#Worked Example: What the Allocator Costs a Solver|Worked Example: What the Allocator Costs a Solver]]
    - [[#Partition Modes and the Four-APU Node|Partition Modes and the Four-APU Node]]
    - [[#El Capitan Practice|El Capitan Practice]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*MI300A puts 24 CPU cores and a 228-CU GPU on one package over a single 128 GB pool of HBM3, so a pointer from `malloc` and a pointer from `hipMalloc` name the same physical memory and nothing ever has to be copied. The catch is that "can access" is not "accesses fast": which allocator you use, whether XNACK is on, and how big the pages are decide whether the GPU sees 3.6 TB/s or half that.*

- **What it is:** AMD Instinct MI300A, an APU (accelerated processing unit) with three "Zen 4" CPU dies (24 cores) and six CDNA 3 GPU dies (228 compute units) sharing 128 GB of HBM3 at 5.3 TB/s peak and a 256 MB Infinity Cache ([data sheet](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf)). It is the chip in El Capitan.
- **How it differs from NVIDIA's superchips:** [[Coherent CPU-GPU Superchips]] join two memories with a fast link; MI300A has no link and no second memory. There is one physical pool, but still two page tables (CPU and GPU) kept in sync by Linux HMM ([Wahlgren et al., 2025](https://arxiv.org/html/2508.12743v1)).
- **The programming model:** with `HSA_XNACK=1`, a GPU kernel can dereference any CPU pointer; the GPU takes a recoverable page fault the first time it touches a page. Without XNACK (the default), only memory from HIP allocators is GPU-visible ([ROCm blog, Feb 2025](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html)).
- **What it costs:** in STREAM TRIAD the GPU reaches 3.5 to 3.6 TB/s on `hipMalloc` memory but 1.8 to 1.9 TB/s on `malloc` memory, because `hipMalloc` gets large physically contiguous fragments and about 7x fewer TLB misses. A GPU page fault takes 16 to 18 µs. The CPU gets only about 3% of peak HBM bandwidth ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).
- **What it buys:** unified-memory ports of Rodinia codes matched or beat the explicit versions while using up to 44% less memory, and OpenFOAM ran about 4x faster than an H100 node with roughly 100 lines of OpenMP ([Tandon et al., 2024](https://arxiv.org/abs/2405.00436)).
- **Where it is now (Nov 2026):** El Capitan is No. 2 on the November 2026 TOP500 at about 1.8 EFLOP/s ([HPCwire](https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/)). LLNL's advice is settled: `hipMalloc` for anything the GPU touches, 2 MB pages everywhere else. AMD's following parts (MI355X, MI430X) are GPU-only, so MI300A remains AMD's only data-center APU in these sources.

## ***The Problem***
---
*A discrete GPU keeps its own memory, so every array lives twice and every phase boundary is a copy. MI300A was built to delete both, which matters most for big HPC codes where porting the data movement is the hard part.*

On a discrete GPU ([[GPU Memory Hierarchy]]), the host and the device each hold a copy of the data and the program shuttles bytes across PCIe or a CPU-GPU link. That costs three things:

| Cost on a discrete GPU | What it looks like | What MI300A changes |
|---|---|---|
| **Duplication** | Each array exists in host DRAM and in HBM; peak memory is roughly the sum | One copy in HBM; Rodinia ports cut peak memory by 10 to 44% ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)) |
| **Transfer time** | `hipMemcpy` across the bus, or page migration under [[Unified Memory]] | No physical migration: "physical page migration is neither needed nor useful" ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html)) |
| **Porting effort** | Every data structure needs a device mirror and copy points | Map host pointers straight into kernels; OpenFOAM's port touched about 100 lines ([Tandon et al.](https://arxiv.org/abs/2405.00436)) |

The OpenFOAM case shows the scale of the problem. With unified memory on discrete GPUs, more than 65% of run time went to page migrations, and the HPC_motorbike case needed more than 80 GB of GPU memory. On MI300A the migrations simply do not exist, because there is nowhere to migrate to ([Tandon et al.](https://arxiv.org/abs/2405.00436)).

The remaining problem is subtler. The GPU can reach every byte, but it does not reach every byte equally fast, and the reasons (page tables, page size, physical placement) are invisible in the source code.

## ***Foundations***
---
*Five ideas explain almost all MI300A performance surprises: one physical pool, two page tables, XNACK, the up-front versus on-demand split, and TLB fragments. Each is a piece of ordinary virtual memory that a discrete GPU let you ignore.*

### One Package, One Pool of HBM

MI300A is a chiplet package: three CCDs (CPU complex dies), six XCDs (accelerator complex dies) and four IODs (I/O dies). "Every two XCDs or three CCDs share an IO die", and the four IODs hold the Infinity Fabric and the HBM3 interface to eight 16 GiB stacks. Physical pages "are interleaved among the eight memory stacks at a 4 KiB granularity" ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)). So there is no "CPU memory" and "GPU memory": the CPU and GPU issue loads into the same HBM through the same fabric.

The 256 MB Infinity Cache is a memory-side cache in front of HBM, shared by both sides, and it "does not participate in coherency" because it sits beside memory rather than beside a processor; it has no snoop traffic to absorb. GPU atomics run in dedicated units in the shared L2, while the CPU takes exclusive ownership of a line in its L1 ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)). See [[CUDA Memory Model and Atomics]] for why scopes still matter when two processors share a line.

### Two Page Tables Kept in Sync by HMM

Sharing physical memory does not mean sharing translations. "Two page tables are used for managing address translation on MI300A — a system page table on the CPU and a GPU page table on the GPU", "the GPU on MI300A can only access its own page table", and "the two copies are kept in sync using the Linux kernel's heterogeneous memory management (HMM) subsystem" ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)). This is the software path described in [[Heterogeneous Memory and GPU Drivers]], not the ATS hardware walk that Grace Hopper uses (see [[Coherent CPU-GPU Superchips]]).

The practical consequence: a virtual address is only usable by the GPU once the driver has written a GPU page-table entry for it. HIP allocators do that at allocation time. Plain `malloc` does not.

### XNACK - Letting the GPU Take a Page Fault

XNACK is "the AMD GPU's ability to retry memory accesses that fail due to a page fault" ([HLRS APU course, 2025](https://fs.hlrs.de/projects/par/events/2025/GPU-AMD/day1/02.APU_Programming_Model.pdf)). With it on, a wavefront that misses in the GPU page table stalls, the driver asks HMM for the CPU's mapping (creating the page if needed), writes the GPU entry, and the access is replayed.

- **Default:** off. `rocminfo | grep xnack` shows `xnack-` on MI300A, "xnack- means that XNACK is available but is disabled by default" ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html)). "By default, the MI300A GPU does not resolve page faults, i.e., it cannot access on-demand mapped pages" ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).
- **Turn it on:** `HSA_XNACK=1` per process, or the `noretry` kernel boot parameter system-wide ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html)).
- **Compile for it:** `--offload-arch=gfx942` produces code that runs either way; `gfx942:xnack+` requires XNACK on and `gfx942:xnack-` requires it off (same source). See [[ROCm and HIP]] for the target-ID scheme.

LLNL states the user-facing rule plainly: "CPU-based memory allocations will not automatically map onto the GPU"; set `HSA_XNACK=1` to let CPU pages fault onto the GPU, "with slight overhead" ([LLNL memory guide](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management)).

### Up-Front vs On-Demand Allocators

The most useful classification on MI300A is not host versus device but *when physical pages appear* ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)):

| Allocator | Physical allocation | GPU can touch it | Notes |
|---|---|---|---|
| `malloc`, `new`, `std::vector` | On demand (first touch) | Only with XNACK on | Cheapest to allocate; faults later |
| `malloc` + `hipHostRegister` | Up front | Yes | Pins existing pages |
| `hipMalloc` | Up front | Yes (CPU can also read and write it directly) | Gets 2 MB-sized contiguous fragments |
| `hipHostMalloc` | Up front | Yes | |
| `hipMallocManaged`, XNACK off | Up front | Yes | |
| `hipMallocManaged`, XNACK on | On demand | Yes | Becomes slower, like `malloc` |
| `__managed__` static variables | | Yes | Measured at only 103 GB/s on the GPU |

The ROCm blog's table says the same thing in access terms: `hipMalloc` memory is "zero-copy" for the host, and on the APU "all types of memory allocations are pinned in the same memory space" ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html)). The KTH/LLNL authors summarize: "the recommended interface is malloc for on-demand memory and hipMalloc for up-front memory."

### Fragments, TLB Reach and Huge Pages

GPU translation caches are small, so large mappings matter. On AMD GPUs "each PTE has a 5-bit fragment field", and "the amdgpu driver sets the fragment field opportunistically by scanning for maximal contiguous page ranges"; "the GPU L1 TLB can store a single entry for a whole fragment, greatly increasing its reach" ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)). In plain English: if the driver finds 512 physically contiguous 4 KiB pages, the GPU can cover all 2 MiB with one TLB entry instead of 512.

`hipMalloc` "already requests 2MB huge pages regardless if these mechanisms are enabled" ([LLNL huge-pages guide, Oct 2025](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf)), so its memory is contiguous and fragment-friendly. `malloc` memory comes from the CPU's default 4 KB pages, which LLNL says "can cause a 15% performance overhead on the GPU (due to the GPU TLB size)" ([LLNL memory guide](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management)). See [[Virtual Memory and Paging]] for TLBs and huge pages in general, and [[GPU TLBs, Page Size and Huge Pages]] for how fragments compare with NVIDIA's large pages.

A rough sense of scale for a 64 GB array:

$$
N_{\text{4 KiB}} = \frac{64 \times 10^9}{4096} \approx 15.6 \text{ million entries}, \qquad N_{\text{2 MiB}} = \frac{64 \times 10^9}{2{,}097{,}152} \approx 30{,}500 \text{ entries}
$$

*In plain English: 2 MiB mappings need 512 times fewer translations, so far more of a streaming kernel's working set stays inside what the TLBs can cover.*

## ***How We Got Here***
---
*AMD has pitched one memory for CPU and GPU since 2013; MI300A is the first time the idea was built at supercomputer scale. The software side (HMM, XNACK, OpenMP zero-copy) matured in the same window.*

- **2013, hUMA.** AMD announced heterogeneous Uniform Memory Access for the Kaveri APU: CPU and GPU share one memory pool, "hUMA is cache-coherent, as well", and the GPU can use pageable virtual memory "with no need for special APIs" ([The Register, May 2013](https://www.theregister.com/2013/05/01/amd_huma/)). Those were small client chips on DDR3.
- **MI200 era.** Discrete Instinct GPUs gained XNACK and HMM-backed managed memory, which is where page migration became the dominant cost in codes like OpenFOAM ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html); [Tandon et al.](https://arxiv.org/abs/2405.00436)).
- **Dec 6, 2023, MI300 launch.** AMD introduced MI300A as "the world's first high-performance, hyper-scale class APU", three Zen 4 dies and six CDNA 3 dies on one memory pool, "powering the future two-exaflop El Capitan" ([AMD, Dec 2023](https://www.amd.com/en/blogs/2023/introducing-the-amd-instinct-mi300-series-acceler.html)).
- **Jan 2024, OpenMP zero-copy.** LLVM's OpenMP runtime gained automatic unified shared memory on MI300A ([LLVM commit #77512](https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html)); AMD's SC'24 workshop paper measured zero-copy at 1.2x to 2.3x faster than copy mode for QMCPack ([Bertolli et al., 2024](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)).
- **Nov 2024, El Capitan No. 1.** 1.742 EFLOP/s HPL, 11,039,616 combined CPU and GPU cores ([TOP500](https://www.top500.org/resources/top-systems/el-capitan-doennsallnl)).
- **2025, measurement.** KTH and LLNL published the first full characterization of MI300A's unified physical memory and of its inter-APU Infinity Fabric ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1); [Schieffer et al.](https://arxiv.org/html/2508.11298v2)). HLRS's Hunter (MI300A) ran the first LLM-training benchmark on the part ([HLRS, May 2025](https://www.hlrs.de/news/detail/first-benchmark-study-of-the-amd-mi300a-apu-for-training-large-language-models)).
- **Jun 2025, no follow-on APU.** MI355X "is a GPU-only design, dropping the CPU-GPU APU approach used in the MI300A" ([TechRadar, Jun 2025](https://www.techradar.com/pro/amd-unveils-puzzling-new-mi355x-ai-gpu-as-it-acknowledges-there-wont-be-any-ai-apu-for-now)).

```mermaid
timeline
    title One memory for CPU and GPU at AMD
    2013 : hUMA announced for Kaveri client APUs
    MI200 era : discrete GPUs with XNACK and HMM-backed managed memory
    Dec 2023 : MI300A launched, 24 Zen 4 cores + 228 CDNA 3 CUs on 128 GB HBM3
    Jan 2024 : LLVM OpenMP automatic zero-copy on MI300A
    Nov 2024 : El Capitan No. 1 on TOP500 at 1.742 EFLOP/s
    2025 : KTH/LLNL characterization, Hunter at HLRS, MI355X goes GPU-only
    2026 : El Capitan No. 2 behind LineShine, ROCm 7.2 on El Capitan
```

## ***How It Works***
---
*Three mechanisms do the work: the chiplet fabric that makes HBM equally reachable, the fault path that lets the GPU adopt CPU pages, and the allocator that decides page size and placement. Get the allocator right and most of the rest takes care of itself.*

### Inside the Package

```mermaid
block-beta
    columns 6
    CCD1["CCD 0: 8 Zen 4 cores"] CCD2["CCD 1: 8 Zen 4 cores"] CCD3["CCD 2: 8 Zen 4 cores"] X1["XCD 0: 38 CUs"] X2["XCD 1-4: 38 CUs each"] X6["XCD 5: 38 CUs"]
    IOD["4 IODs: Infinity Fabric, 256 MB Infinity Cache (memory-side, not coherent)"]:6
    HBM["8 HBM3 stacks x 16 GiB = 128 GiB, 5.3 TB/s peak, pages interleaved at 4 KiB"]:6
```

The numbers that set the performance envelope ([data sheet](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf); [Wahlgren et al.](https://arxiv.org/html/2508.12743v1)):

| Quantity | Value |
|---|---|
| CPU | 24 Zen 4 cores, 96 MiB L3 |
| GPU | 228 CDNA 3 CUs (6 XCDs x 38), 912 matrix cores, 2,100 MHz peak |
| FP64 | 61.3 TFLOP/s vector, 122.6 TFLOP/s matrix |
| HBM3 | 128 GB, 8,192-bit at 5.2 GT/s, 5.3 TB/s peak |
| Infinity Cache | 256 MB, 17.2 TB/s peak |
| Latency to HBM | GPU 333 to 350 ns, CPU 236 to 241 ns |
| Latency to Infinity Cache (GPU) | 205 to 218 ns |
| Off-package | 8 x16 links (4 Infinity Fabric, 4 Infinity Fabric or PCIe Gen5), 1 TB/s bidirectional total |
| Power | 550 W to 760 W |

### What a GPU Page Fault Costs

With XNACK on, the first GPU touch of a `malloc` page goes through the driver:

```mermaid
sequenceDiagram
    participant W as GPU wavefront
    participant G as GPU page table / TLB
    participant D as amdgpu driver
    participant H as Linux HMM + CPU page table
    W->>G: load from malloc'd address
    G-->>W: miss, no GPU entry (fault, wave stalls)
    G->>D: recoverable fault (XNACK)
    D->>H: look up CPU mapping for the range
    alt page already exists (CPU touched it)
        H-->>D: physical page (minor fault)
    else never touched
        H->>H: allocate and zero a page (major fault)
        H-->>D: new physical page
    end
    D->>G: write GPU PTE (fragment field if contiguous)
    G-->>W: replay the access
```

Measured costs ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)):

| Event | Latency | Throughput |
|---|---|---|
| CPU page fault | 9 µs average (11 µs p95) | 872K pages/s on one core, 3.7M pages/s on 12 cores |
| GPU minor fault | about 16 µs | up to 9.0M pages/s (at 10M pages) |
| GPU major fault | about 18 µs | about 1.1M pages/s |

**Worked example.** A 40 GiB array is about 10 million 4 KiB pages. If the GPU touches it first, every fault is major:

$$
T_{\text{GPU major}} \approx \frac{10^7}{1.1 \times 10^6 \text{ pages/s}} \approx 9.1 \text{ s}
$$

If 12 CPU threads pre-fault it first, the GPU then sees only minor faults:

$$
T \approx \frac{10^7}{3.7 \times 10^6} + \frac{10^7}{9.0 \times 10^6} \approx 2.7 + 1.1 = 3.8 \text{ s}
$$

*In plain English: page creation is the expensive part, and the CPU does it faster than the GPU's fault path, so let the CPU create pages and let the GPU only map them.* The paper measured up to a 2.2x end-to-end gain from CPU pre-faulting at 10M pages, close to this back-of-envelope 2.4x. The bigger lesson is that 9 seconds of faulting is a disaster next to the 11 ms it takes to stream 40 GiB at 3.6 TB/s, which is why up-front allocation wins for anything big. AMD's OpenMP runtime offers "eager maps", which prefault the GPU page table when memory is mapped, for the same reason ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)).

### Allocator Choice and Bandwidth

Once mapped, the allocator still decides bandwidth. GPU STREAM TRIAD by allocator ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)):

```mermaid
xychart-beta
    title "MI300A GPU TRIAD bandwidth by allocator (GB/s, midpoints of measured ranges)"
    x-axis ["hipMalloc", "hipHostMalloc", "Managed XNACK off", "malloc+hipHostRegister", "malloc", "Managed XNACK on", "__managed__"]
    y-axis "GB/s" 0 --> 4000
    bar [3550, 2150, 2150, 2150, 1850, 1850, 103]
```

Two separate effects explain the gaps:

1. **TLB reach.** In STREAM, `hipMalloc` produced about 158K GPU TLB misses against 1.0 to 1.2 million for the other allocators, because "up-front allocators can more easily ensure high contiguity by allocating all pages at once" and so get larger fragments.
2. **Infinity Cache placement.** CPU-initialized `malloc` memory uses the Infinity Cache poorly (at 512 MiB its GPU latency is already about 230 ns instead of cache-like). The authors note that "any bias in the physical address mapping would result in less effective utilization of the Infinity Cache", suspect such a bias in CPU-initialized `malloc` memory, and recommend "up-front memory allocation (e.g. hipMalloc) or first-touch data on the GPU."

The CPU side is a different story: 181 GB/s with `malloc` and 208 GB/s with HIP allocators, about 3% of the HBM peak. MI300A's HBM is a GPU-class memory that the 24 cores can only sip from.

Allocation itself also costs differently: `malloc` takes about 6 µs for 1 GiB (it reserves address space only), `hipMalloc` about 37 ms, and `hipHostMalloc` or non-XNACK managed memory 200 to 400 ms; freeing `hipMalloc` memory above 2 MiB is up to 22x slower than freeing `malloc` memory. Allocate once and pool, as OpenFOAM did with Umpire ([Tandon et al.](https://arxiv.org/abs/2405.00436)); see [[Memory Allocators]].

### Code: One Buffer, No Copies

A HIP program that runs correctly with XNACK on or off and picks the faster path when it can:

```cpp
#include <hip/hip_runtime.h>
#include <cstdio>
#include <cstdlib>

__global__ void scale(double* x, size_t n, double a) {
    size_t i = blockIdx.x * (size_t)blockDim.x + threadIdx.x;
    if (i < n) x[i] *= a;
}

int main() {
    const size_t n = 1ull << 28;                      // 2^28 doubles = 2 GiB
    const size_t bytes = n * sizeof(double);
    int pageable = 0;
    hipDeviceGetAttribute(&pageable, hipDeviceAttributePageableMemoryAccess, 0);

    double* x = nullptr;
    bool hip = !pageable;
    if (hip) hipMalloc(&x, bytes);                    // up-front, 2 MB fragments
    else     x = (double*)aligned_alloc(2u << 20, bytes); // on-demand, 2 MiB aligned for THP

    for (size_t i = 0; i < n; ++i) x[i] = 1.0;        // CPU writes directly, no hipMemcpy
    scale<<<(n + 255) / 256, 256>>>(x, n, 2.0);
    hipDeviceSynchronize();
    printf("x[0] = %f\n", x[0]);                      // CPU reads the GPU's result in place

    if (hip) hipFree(x); else free(x);
}
```

Line by line:

- `hipDeviceAttributePageableMemoryAccess` reports whether the "device supports coherently accessing pageable memory without calling hipHostRegister() on it" ([HIP unified memory docs](https://rocm.docs.amd.com/projects/HIP/en/docs-6.3.3/how-to/hip_runtime_api/memory_management/unified_memory.html)). On MI300A, expect it to follow the XNACK setting; check it rather than assume.
- With XNACK off, `hipMalloc` is the only safe choice for GPU-touched data. On MI300A it is still ordinary HBM, so the CPU loop writes it directly, which is impossible on a discrete GPU.
- With XNACK on, `aligned_alloc` to 2 MiB lets transparent huge pages back the buffer, which LLNL recommends whenever the GPU will touch CPU-allocated memory ([LLNL memory guide](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management)).
- The CPU initialization loop is the first touch. For `malloc` memory that means CPU faults now (good: cheaper than GPU major faults) but a physical placement the Infinity Cache likes less. If bandwidth matters more than fault cost, initialize on the GPU instead.
- The kernel launch passes the raw pointer; there is no device copy and no `hipMemcpy` anywhere.
- After `hipDeviceSynchronize`, the GPU's writes are visible to the CPU; the `printf` reads the same physical bytes.
- Build with `hipcc -O3 --offload-arch=gfx942`; run with `HSA_XNACK=1` to take the `malloc` path.

### OpenMP Zero-Copy

Most El Capitan codes use OpenMP or a C++ portability layer rather than raw HIP (the full data-mapping model, discrete-GPU modes and costs are in [[OpenMP Target Offload and Zero-Copy]]). AMD's OpenMP runtime decides per run whether `map` clauses copy or alias ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)):

| MI300A | `requires unified_shared_memory` absent | present |
|---|---|---|
| XNACK on | implicit zero-copy | zero-copy |
| XNACK off | copy | runtime warning (error with `OMPX_STRICT_SANITY_CHECKS=true`) |

"Zero-copy is the implementation of OpenMP data mapping that does not result in GPU memory allocations." So the same binary that copies on a discrete MI300X aliases on MI300A when XNACK is on; the `unified_shared_memory` pragma "makes the map clause on target constructs optional." AMD measured zero-copy at 7.8x faster than copy mode for SPECaccel 2023's 457.spC and 4.9x for 470.bt, and 11% slower for 452.ep because of first-touch faults, a gap that eager maps narrow ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)).

```c
#pragma omp requires unified_shared_memory
double *x = malloc(n * sizeof(double));      // ordinary heap memory
#pragma omp target teams distribute parallel for
for (size_t i = 0; i < n; ++i) x[i] *= 2.0;  // no map clause; the GPU uses x directly
```

- The `requires` directive promises the compiler that host pointers are valid on the device.
- The loop's `x` is passed by value to the GPU kernel, which dereferences it in place ([Tandon et al.](https://arxiv.org/abs/2405.00436)).
- Build with `clang -fopenmp --offload-arch=gfx942` and run with `HSA_XNACK=1`.

### Worked Example: What the Allocator Costs a Solver

A memory-bound solver step streams $B$ bytes, so on the [[Roofline Model and Arithmetic Intensity|roofline]] its time is

$$
T = \frac{B}{BW_{\text{achieved}}}
$$

Take a sparse solver iteration that streams 64 GB (matrix plus vectors) on one MI300A:

| Allocation | Measured GPU bandwidth | Time per iteration |
|---|---|---|
| `hipMalloc` | about 3,550 GB/s | 64 / 3550 = 18.0 ms |
| `malloc` + XNACK | about 1,850 GB/s | 64 / 1850 = 34.6 ms |

*In plain English: the same kernel on the same bytes runs 1.9x slower purely because of how the pages were mapped.* Over 10,000 iterations that is 3 minutes against 6. The 1.9x is the worst case for a pure stream; LLNL's 15% overhead for 4 KB pages is the kind of figure whole applications see, since they mix streaming with compute. (Bandwidths are the measured TRIAD midpoints above, not a solver benchmark.)

### Partition Modes and the Four-APU Node

One MI300A can appear as one, three or six GPUs. El Capitan defaults to SPX, and since March 2026 `flux alloc --amd-gpumode=TPX|CPX` selects the others ([LLNL GPU programming guide](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-gpu-programming)):

| Mode | GPUs per APU | CUs per GPU (228 / count) | LLNL's safe memory limit |
|---|---|---|---|
| SPX | 1 | 228 | 118 GB |
| TPX | 3 | 76 | not stated |
| CPX | 6 | 38 (one XCD) | 18 GB per GPU |

Memory limits are from the [LLNL memory guide](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management); LLNL notes that an "SC25 study found better L2 cache hit rate in CPX mode due to higher data locality in stencil loops" ([LLNL, Mar 2026](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)). CPX is the APU's version of the per-die locality problem in [[Multi-Die GPUs and Locality Domains]], and a cousin of [[MIG and MPS - Sharing a GPU]].

An El Capitan node holds four MI300As as four NUMA domains: "Each node has 4 GPUs, 84 user cores and 12 system cores and 512GB HBM3 memory", with four Slingshot-11 NICs ([LLNL, Mar 2026](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)). The APUs talk over Infinity Fabric ([Schieffer et al.](https://arxiv.org/html/2508.11298v2)):

- Two 64 GB/s-per-direction links per APU pair, 128 GB/s per direction; in-kernel copies reach 103 to 104 GB/s (about 81%).
- Remote HBM latency is 690 ns from the GPU (346 ns local) and 500 ns from the CPU (240 ns local). LLNL warns that "microbenchmarks run up to 30X slower if GPU accessing memory from different socket" ([LLNL](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)); see [[NUMA]].
- `hipMalloc` is the only allocator that consistently reached full link bandwidth for MPI and `hipMemcpy`: MPI moved 82 GB/s between `hipMalloc` buffers but about 11.7 GB/s from a `malloc` source. RCCL reached 88 GB/s with any allocator. For collectives above 4 KB, RCCL was 5 to 38x faster than MPI ([Schieffer et al.](https://arxiv.org/html/2508.11298v2)); see [[Collective Communication]] and [[Multi-GPU Communication - NVLink and NCCL]].
- Legacy `hipMemcpy` within one APU peaks at only 58 GB/s through the SDMA engines (850 GB/s with SDMA disabled), so on MI300A an explicit copy is often slower than not copying at all ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).

### El Capitan Practice

LLNL's guidance, consolidated from its user guides ([memory guide, updated Jun 2026](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management); [huge-pages guide](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf); [getting started, Mar 2026](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)):

| Situation | What LLNL says to do |
|---|---|
| Memory the GPU touches (C/C++) | Device allocators "to maximize performance": `hipMalloc`, then `hipFree` and null the pointer |
| Fortran with OpenMP | `omp_target_alloc` (backed by `hipMalloc`) and `omp_target_free` |
| CPU allocations the GPU will touch | `HSA_XNACK=1` plus transparent huge pages: `flux alloc --setattr=thp=always`; allocate more than 2 MB, 2 MB aligned |
| Many CPU allocations | HugeTLB via libhugetlbfs (`HUGETLB_MORECORE=yes`, 2M pages); do not load `craype-hugepages2M` |
| GPU-aware MPI with XNACK on | MPI buffers GPU-allocated with 2 MB huge pages |
| Rank layout | 4 MPI ranks per node, each bound to one GPU with same-socket cores and memory |
| Memory budget | about 118 GB per APU in SPX; OS, runtime and RAM disks share the same HBM |

The huge-pages guide's production example is MARBL, a radiation-diffusion code: with 4 KB pages the network's memory-registration cache filled up on long runs and performance degraded; with 2 MB pages the cache stayed manageable. The COE "considers the use of huge pages as a best practice on MI300A systems."

The KTH/LLNL porting checklist adds ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)):

- Double-buffer data that CPU and GPU touch concurrently; shared memory means shared races.
- Replace `hipMemGetInfo` and `rocm-smi` free-memory checks with `/proc/meminfo` or libnuma, because the HIP queries miss `malloc` allocations.
- Delete chunked transfer pipelines; merged buffers removed dwt2d's data movement and cut its compute time by 86%.
- Replace `__managed__` statics with dynamic allocation (heartwall lost 18% until restructured).
- Watch hidden allocators: `std::vector` data touched by the GPU made nn's compute time rise significantly through GPU page faults.

## ***Where It Is Now***
---
*As of late November 2026, MI300A is a mature, well-measured platform anchored by El Capitan, with settled best practices. It is also a one-generation design: AMD's newer Instinct parts went back to separate GPUs.*

- **El Capitan is No. 2.** The November 2026 TOP500 (SC26) kept the same top five: LineShine at 2.2 EFLOP/s, then El Capitan at 1.8 (1.809 EFLOP/s measured, 2.821 EFLOP/s Rpeak), Frontier at 1.4, Aurora and JUPITER Booster at 1.0 ([HPCwire, Nov 16, 2026](https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/); [TOP500](https://top500.org/lists/top500/2026/11/highs/)). El Capitan has 11,104 compute nodes, 2.8 EFLOP/s DP peak and 34.8 MW peak power ([LLNL, Mar 2026](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)).
- **It still leads mixed precision.** El Capitan tops the November 2026 HPL-MxP list at 16.7 EFLOP/s, 9.2x its FP64 HPL score ([TOP500, Nov 2026](https://top500.org/lists/top500/2026/11/highs/)), and is second on [[HPCG and HPG-MxP Optimization|HPCG]] at 17.41 PFLOP/s behind LineShine's 22.00 (same source). See [[Mixed-Precision Iterative Refinement and HPL-MxP]] and [[Krylov Solvers on GPUs]].
- **Software is on ROCm 7.** LLNL installed rocm/7.2.1 on Mar 31, 2026 alongside the still-recommended rocm/6.4.3, added `--amd-gpumode` for TPX/CPX, and made `HSA_ENABLE_IPC_MODE_LEGACY=1` the default for cray-mpich 9.1.0 ([LLNL, Mar 2026](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf)). "Running out of memory now kills user tasks first" instead of breaking nodes (same source), a reminder that the OS and the GPU share one budget.
- **Upstream Linux is converging.** AMD's amdgpu SVM rewrite on the kernel's shared GPU-SVM helpers is in review, starting with XNACK-on, single-GPU support; see [[Heterogeneous Memory and GPU Drivers]].
- **The measurement record is deep.** Beyond the 2025 memory and Infinity Fabric studies, Delaware's Feb 2026 paper characterized MI300A's FP8 matrix cores and concurrent streams: 8 streams overlapped 64 to 65% for a 2.8x speedup, but fairness collapsed ([Jarmusch et al., 2026](https://arxiv.org/html/2602.10262v1)). HLRS's Hunter showed LLM training scaling "almost linearly on up to 64 nodes (256 APUs)" once memory contention between pipeline stages in the shared pool was fixed ([HLRS](https://www.hlrs.de/news/detail/first-benchmark-study-of-the-amd-mi300a-apu-for-training-large-language-models)).
- **No successor APU in sight.** MI355X dropped the APU approach in favor of "modular deployment and rack-scale flexibility" ([TechRadar, Jun 2025](https://www.techradar.com/pro/amd-unveils-puzzling-new-mi355x-ai-gpu-as-it-acknowledges-there-wont-be-any-ai-apu-for-now)); the HPC-focused MI430X is a GPU for FP32/FP64 work in the second half of 2026 ([Tom's Hardware, May 2025](https://www.tomshardware.com/pc-components/gpus/amd-to-split-flagship-ai-gpus-into-specialized-lineups-for-for-ai-and-hpc-add-ualink-instinct-mi400-series-models-takes-a-different-path)), slated for France's Alice Recoque exascale system ([AMD, Jun 2026](https://www.amd.com/en/blogs/2026/amd-powers-4-of-10-most-powerful-supercomputers.html)). Code written for MI300A's zero-copy model will run on those parts only through HMM page migration.

How MI300A compares with NVIDIA's coherent superchips (GH200 numbers from [[Coherent CPU-GPU Superchips]]):

| | MI300A | GH200 |
|---|---|---|
| Physical memory | One 128 GB HBM3 pool | 96 GB HBM3 + up to 512 GB LPDDR5X |
| CPU-GPU path | Same fabric, same DRAM | NVLink-C2C, 450 GB/s each way |
| Translation | Two page tables synced by HMM | One page table via ATS |
| GPU reading "CPU" data | Full HBM speed if pages are mapped well (1.8 to 3.6 TB/s) | About 419 GB/s over C2C |
| Capacity ceiling | 128 GB per APU | Hundreds of GB per superchip |
| Main pitfall | Page size, allocator, first touch | Bytes that live on the wrong side of the link |

## ***Trade-offs & Open Problems***
---
*MI300A trades capacity and CPU bandwidth for the removal of copies, and it moves the performance hazard from explicit transfers to invisible page-table state. Most open questions are about making that state visible and portable.*

- **Capacity is HBM only.** 128 GB per APU, about 118 GB usable, shared with the OS, runtimes and RAM disks; there is no DDR tier to spill into ([LLNL](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management)). Superchips trade bandwidth for capacity the other way.
- **CPU bandwidth is low.** About 208 GB/s, 3% of peak; serial CPU phases run no faster from HBM than from DDR5.
- **Convenience and speed pull apart.** The easiest code (`malloc` + XNACK) is the slowest GPU path (about half of `hipMalloc` bandwidth); the fastest (`hipMalloc`) is slow to allocate and free. Pools hide the second cost but not the first.
- **Placement is invisible.** The Infinity Cache bias from CPU first touch is an inference from measurements, not a documented policy, and nothing in the source code shows which pages are fragment-friendly ([Wahlgren et al.](https://arxiv.org/html/2508.12743v1)).
- **Tools undercount.** `hipMemGetInfo` and `rocm-smi` miss `malloc` memory, so memory reports and schedulers can be wrong about what is free.
- **Shared memory means shared races and atomics.** CPU FP64 atomics use CAS loops (about 3x slower than integer); under heavy contention CPU throughput fell to 11 to 25% of baseline and GPU to 79% (same source). See [[CUDA Memory Model and Atomics]] and [[Lock-Free Data Structures and Memory Ordering]].
- **Communication still prefers device allocators.** MPI from `malloc` buffers ran about 7x slower than from `hipMalloc` buffers; RCCL hides this ([Schieffer et al.](https://arxiv.org/html/2508.11298v2)).
- **Portability.** A code that relies on zero-copy runs on discrete GPUs only through page migration, the exact overhead (65% of OpenFOAM's time) that MI300A removed ([Tandon et al.](https://arxiv.org/abs/2405.00436)). With no APU successor announced, teams must keep both paths alive.
- **Fault cost.** 16 to 18 µs GPU faults make first-touch-on-GPU of large `malloc` buffers expensive; eager maps and CPU pre-faulting are workarounds, not fixes.

## ***Resources***
---
*Start with AMD's ROCm blog for the model, then read the KTH/LLNL "Dissecting" paper for the numbers and LLNL's El Capitan guides for practice. The OpenMP docs and AMD's SC'24 paper cover the directive path.*

**Official documentation**
- [AMD Instinct MI300A data sheet](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf): AMD. Specs, links, power.
- [Introducing the AMD Instinct MI300 Series](https://www.amd.com/en/blogs/2023/introducing-the-amd-instinct-mi300-series-acceler.html): AMD, Dec 6, 2023.
- [MI300A - Exploring the APU advantage](https://rocm.blogs.amd.com/software-tools-optimization/mi300a-programming/README.html): Tandon & Chang, ROCm Blogs, Feb 2025. Allocators, XNACK, OpenMP and HIP examples.
- [ROCm OpenMP support](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html): AMD, ROCm 7.2.4. Zero-copy modes, `HSA_XNACK`, `OMPX_APU_MAPS`.
- [HIP unified memory management](https://rocm.docs.amd.com/projects/HIP/en/docs-6.3.3/how-to/hip_runtime_api/memory_management/unified_memory.html): AMD. Allocator support, device attributes.
- [APU Programming Model](https://fs.hlrs.de/projects/par/events/2025/GPU-AMD/day1/02.APU_Programming_Model.pdf): AMD course slides at HLRS, 2025. XNACK modes, porting HIP and OpenMP codes.
- [AMD Instinct MI300A partitioning](https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/gpu-partitioning/mi300a/index.html): AMD. SPX and CPX.

**El Capitan user guides (LLNL)**
- [Using El Capitan Systems: Memory Management](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-memory-management): updated Jun 2026.
- [Using El Capitan Systems: GPU Programming](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/using-el-capitan-systems-gpu-programming): updated Jun 2026. Partition modes.
- [Configuring Huge Pages on LLNL MI300A Systems](https://hpc.llnl.gov/sites/default/files/2025-10/MI300A_HugePages.pdf): Ponce (HPE), El Capitan COE, Oct 2025.
- [Getting started on El Capitan systems](https://hpc.llnl.gov/sites/default/files/2026-03/Getting-started-March-2026.pdf): LLNL, Mar 2026. Node layout, ROCm versions, binding.

**Papers**
- [Dissecting CPU-GPU Unified Physical Memory on AMD MI300A APUs](https://arxiv.org/html/2508.12743v1): Wahlgren, Schieffer, Shi, Peng, León, Pearce & Gokhale, Aug 2025.
- [Inter-APU Communication on AMD MI300A Systems via Infinity Fabric: a Deep Dive](https://arxiv.org/html/2508.11298v2): Schieffer, Wahlgren, Shi, León, Pearce, Gokhale & Peng, 2025.
- [Porting HPC Applications to AMD Instinct MI300A Using Unified Memory and OpenMP](https://arxiv.org/abs/2405.00436): Tandon et al. (AMD, OpenCFD, CINECA), 2024.
- [Performance Analysis of Runtime Handling of Zero-Copy for OpenMP Programs on MI300A APUs](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf): Bertolli et al. (AMD), SC'24 workshops.
- [Execution-Centric Characterization of FP8 Matrix Cores, Asynchronous Execution, and Structured Sparsity on AMD MI300A](https://arxiv.org/html/2602.10262v1): Jarmusch, Vitz & Chandrasekaran, Feb 2026.

**History and news**
- [AMD hUMA](https://www.theregister.com/2013/05/01/amd_huma/): The Register, May 2013.
- [LLVM: Enable automatic unified shared memory on MI300A](https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html): Jan 2024.
- [El Capitan TOP500 page](https://www.top500.org/resources/top-systems/el-capitan-doennsallnl): TOP500.
- [TOP500 highlights, November 2026](https://top500.org/lists/top500/2026/11/highs/): TOP500. HPL, HPL-MxP and HPCG leaders.
- [No change at the top of TOP500, LineShine still No. 1](https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/): HPCwire, Nov 16, 2026.
- [First benchmark study of the MI300A for training LLMs](https://www.hlrs.de/news/detail/first-benchmark-study-of-the-amd-mi300a-apu-for-training-large-language-models): HLRS, May 2025.
- [MI355X drops the APU approach](https://www.techradar.com/pro/amd-unveils-puzzling-new-mi355x-ai-gpu-as-it-acknowledges-there-wont-be-any-ai-apu-for-now): TechRadar, Jun 2025.
- [AMD splits MI400 into AI and HPC lineups](https://www.tomshardware.com/pc-components/gpus/amd-to-split-flagship-ai-gpus-into-specialized-lineups-for-for-ai-and-hpc-add-ualink-instinct-mi400-series-models-takes-a-different-path): Tom's Hardware, May 2025.
- [AMD powers 4 of 10 most powerful supercomputers](https://www.amd.com/en/blogs/2026/amd-powers-4-of-10-most-powerful-supercomputers.html): AMD, Jun 2026.

## ***Related Notes***
---
*The NVIDIA counterpart is Coherent CPU-GPU Superchips; the programming model it simplifies is Unified Memory; the software underneath is ROCm and HIP plus Linux HMM.*

- [[Coherent CPU-GPU Superchips]] — NVIDIA's link-based answer to the same problem: Grace Hopper, Grace Blackwell, Vera Rubin.
- [[Unified Memory]] — Managed and system-allocated memory, page migration and hints on discrete GPUs.
- [[ROCm and HIP]] — AMD's stack, `gfx942` targets, `hipcc` and the ROCm releases MI300A runs on.
- [[Heterogeneous Memory and GPU Drivers]] — HMM, GPU page faults and the amdgpu SVM rewrite.
- [[Virtual Memory and Paging]] — Page tables, TLBs and huge pages.
- [[NUMA]] — Why the four APUs in a node are four NUMA domains.
- [[Memory Allocators]] — Pooling and why allocation cost matters.
- [[GPU Memory Hierarchy]] — HBM, L2 and caches on the GPU side.
- [[Roofline Model and Arithmetic Intensity]] — The bandwidth arithmetic behind the solver example.
- [[CUDA Memory Model and Atomics]] — Scopes and ordering when CPU and GPU share lines.
- [[Collective Communication]] — The MPI and RCCL collectives measured across APUs.
- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL, whose AMD counterpart RCCL runs El Capitan's GPU collectives.
- [[Multi-Die GPUs and Locality Domains]] — XCDs as locality domains, and CPX partitioning.
- [[MIG and MPS - Sharing a GPU]] — NVIDIA's partitioning, the analogue of TPX and CPX.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — The HPL-MxP benchmark El Capitan leads.
- [[Krylov Solvers on GPUs]] — HPCG and memory-bound solvers, where MI300A's bandwidth decides speed.
- [[Batched Small-Matrix Linear Algebra]] — MAGMA and rocSOLVER results on MI300A.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — The NVIDIA route to more GPU-reachable capacity.
- [[GPU Cluster Infrastructure]] — Where APU nodes sit among cluster designs.
- [[HPCG and HPG-MxP Optimization]] — How HPCG is tuned for GPUs, and why El Capitan and HPC7 land at about 1% of HPL.
- [[OpenMP Target Offload and Zero-Copy]] — OpenMP map clauses, reference counts and the copy, USM, implicit zero-copy and eager-maps runtime modes.
- [[GPU TLBs, Page Size and Huge Pages]] — Fragments next to NVIDIA's large pages, measured TLB reach and host huge-page settings in general.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — hipstdpar, Kokkos `SharedSpace` and Umpire pools, which lean on the APU's unified memory.
