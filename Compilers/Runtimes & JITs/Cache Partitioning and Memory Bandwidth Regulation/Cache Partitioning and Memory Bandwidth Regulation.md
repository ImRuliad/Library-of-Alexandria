---
tags:
  - compilers
  - runtimes
  - real-time
  - embedded
  - caches
  - memory-bandwidth
  - page-coloring
  - interference
  - wcet
  - safety-critical
status: complete
sources:
  - https://en.wikipedia.org/wiki/Cache_coloring
  - https://www.scilit.com/publications/65ff624254712f9915715e3642416f9f
  - https://www.springerprofessional.de/doi/10.1145/216636.216677
  - https://www.tuhh.de/es/esd/research/wcc/optimizations/cache-partitioning
  - https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf
  - https://rtime.ciirc.cvut.cz/publications/public/PMAM2018.pdf
  - https://iris.unimore.it/bitstream/11380/1236916/3/tc.2020.2980520.pdf
  - https://arxiv.org/pdf/2102.09673
  - https://ittc.ku.edu/~heechul/papers/memguard-rtas13-slides.pdf
  - https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf
  - https://arxiv.org/pdf/2609.04547
  - https://arxiv.org/pdf/2603.16490
  - https://rtsl.cps.mw.tum.de/personal_page/mcaccamo/papers/sce_rtas15.pdf
  - https://ittc.ku.edu/~heechul/papers/taming-rtsj17.pdf
  - https://www.ittc.ku.edu/%7Eheechul/papers/understanding-rage2024-paper.pdf
  - https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-cache-allocation-technology.html
  - https://kernel.org/doc/html/latest/filesystems/resctrl.html
  - https://lwn.net/Articles/1048869/
  - https://lkml.iu.edu/hypermail/linux/kernel/2512.0/03301.html
  - https://ratatoskr.run/linux-arm-kernel/2026/03/8861217/t
  - https://ratatoskr.run/lkml/2026/04/3513260/t
  - https://docs.kernel.org/7.1/arch/arm64/mpam.html
  - https://rtsl.cps.mw.tum.de/media/publication/125/2025_rtss_wip_mpam.pdf
  - https://xenbits.xen.org/docs/latest/misc/cache-coloring.html
  - https://linuxiac.com/xen-4-20-hypervisor-brings-amd-zen-5-support/
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/html/LIPIcs.ECRTS.2026.18/LIPIcs.ECRTS.2026.18.html
  - https://trustworthy.systems/projects/timeprotection/
  - https://arxiv.org/abs/1508.03767
  - https://www.arxiv.org/pdf/2511.09956
  - https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Interference Channels|Interference Channels]]
    - [[#Page Colors|Page Colors]]
    - [[#Way Partitioning|Way Partitioning]]
    - [[#Bandwidth as a Budget|Bandwidth as a Budget]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Page Coloring in the OS and Hypervisor|Page Coloring in the OS and Hypervisor]]
    - [[#Page Coloring Measured|Page Coloring Measured]]
    - [[#Coloring From the Compiler and Linker|Coloring From the Compiler and Linker]]
    - [[#Hardware Partitioning - Intel RDT and Arm MPAM|Hardware Partitioning - Intel RDT and Arm MPAM]]
    - [[#MemGuard and Its Descendants|MemGuard and Its Descendants]]
    - [[#Bandwidth Regulation Measured|Bandwidth Regulation Measured]]
    - [[#PREM - Compiling Tasks Into Memory and Compute Phases|PREM - Compiling Tasks Into Memory and Compute Phases]]
    - [[#Putting It Together - Single Core Equivalence|Putting It Together - Single Core Equivalence]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*On a multicore chip, tasks on different cores slow each other down through the shared last-level cache and the shared memory controller. Cache partitioning gives each task its own slice of the cache; bandwidth regulation caps how fast each core may use memory. Together, and with compilers that restructure code into predictable memory and compute phases, they are how real-time systems make a multicore behave like several single cores.*

- **What it is.** A family of techniques that turn shared hardware into private hardware, at least approximately. **Page coloring** (software) picks physical pages so a task only maps to some cache sets. **Way partitioning** (hardware: Intel CAT, Arm MPAM) lets a task fill only some cache ways. **Bandwidth regulation** (software: MemGuard; hardware: Intel MBA, MPAM bandwidth controls) gives each core a budget of memory traffic per period and stalls it when the budget runs out. **PREM** (a compiler transformation) splits a task into a *memory phase* that loads its data and a *compute phase* that only touches cache, so memory phases can be scheduled not to overlap.
- **Why it matters.** [[Worst-Case Execution Time Analysis]] is sound on one core and hopeless on a shared multicore: a co-runner can make a task several times slower without touching its data. Avionics guidance (EASA AMC 20-193, FAA AC 20-193) asks for interference channels to be identified and mitigated, and these techniques are the usual mitigations. The same tools fight "noisy neighbours" in clouds and close cache timing side channels in secure kernels.
- **Where compilers come in.** Compilers place code and data so it lands in a task's partition (Mueller 1995; WCC's ILP-sized I-cache partitions), tell the OS which pages conflict (Bugnion et al. 1996), insert hints for when to resize partitions (Com-CAS), and above all generate PREM code automatically with LLVM passes that tile loops to fit the cache and outline prefetch, compute and write-back functions.
- **What this note shows.** On a 4-vCPU Xeon VM, a 1 MiB working set built from pages of one L2 color ran at 36 to 55 ns per load; the same size spread over all 32 colors ran at 5.7 to 5.9 ns, and the cliff sits exactly where the colored partition gets smaller than the working set. A user-space MemGuard (budgets per 1 ms) cut three memory hogs from about 23 to 29 GB/s to 11 GB/s and brought a victim's latency back to its solo level. A PREM-style stencil spent about 27% of its time in memory phases.
- **Late 2026:** Linux exposes Intel and AMD controls through resctrl (7.4-rc6 docs list CAT, CDP, MBA, SMBA, io_alloc and per-group bandwidth counters); Arm MPAM reached user space through resctrl in the 7.1 cycle after a driver-only merge in 6.19; Xen 4.20 (March 2025) colors the LLC on Arm64; MemGuard was re-measured in September 2026 and found much cheaper than earlier reports; and ECRTS 2026 work shows how hard choosing a coloring actually is.

---

## ***The Problem***

---

*A real-time task's time bound is computed as if it ran alone. On a multicore it doesn't run alone, and the other cores can steal cache lines, memory bandwidth and queue slots it was counting on.*

A static WCET tool models one core's caches and pipeline with [[Abstract Interpretation]] and adds up the worst path. It can't see what the other cores do. Three things go wrong when they run:

| Shared resource | What a co-runner does to you | Typical effect |
|---|---|---|
| **Last-level cache (capacity)** | Evicts your lines, so a hit in the analysis becomes a miss | A task that fit in cache now goes to DRAM on every reuse |
| **Memory controller and DRAM banks** | Queues ahead of you, opens other rows in your bank | Each miss takes longer; worst case grows with the number of cores |
| **Cache internals (MSHRs, write-back buffers, banks)** | Fills the slots that track outstanding misses | You stall even on a *hit* in your own partition |

The numbers are large. The original MemGuard work saw a 53% slowdown of SPEC's libquantum from memory hogs on a quad-core ([MemGuard slides](https://ittc.ku.edu/~heechul/papers/memguard-rtas13-slides.pdf)). A 2026 hypervisor study measured a 2.22× rise in mean time for an image benchmark sharing the LLC with a write-heavy co-runner ([DAAT-MCS, ECRTS 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/html/LIPIcs.ECRTS.2026.18/LIPIcs.ECRTS.2026.18.html)). And Valsan, Yun and Farshchi showed WCET increases "up to 21X" on a Cortex-A15 *even though* each task had its own core and its own cache partition, because the cores were fighting over miss-tracking registers ([Valsan et al.](https://ittc.ku.edu/~heechul/papers/taming-rtsj17.pdf)).

So "buy a quad-core and run four single-core workloads on it" isn't sound unless something stops the cores from interfering. Assuming the worst from every co-runner gives bounds so loose that a single core would have been faster. The goal of everything below is to make each core's timing depend only on its own work, so a single-core analysis still holds. The Single Core Equivalence work calls this exporting "a set of equivalent single-core virtual machines from a multi-core platform" ([Mancuso et al.](https://rtsl.cps.mw.tum.de/personal_page/mcaccamo/papers/sce_rtas15.pdf)).

---

## ***Foundations***

---

*Four ideas carry the rest: interference comes through specific channels; a physical page's address decides which cache sets it can use (its color); hardware can instead restrict which ways a task may fill; and memory bandwidth can be rationed like CPU time.*

### Interference Channels

*Certification thinks in channels: every shared resource through which one core can change another's timing. Each mitigation closes some channels and not others.*

EASA's AMC 20-193 asks applicants to identify the multicore processor's interference channels, mitigate them, and verify timing with interference included ([EASA AMC 20-193](https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf)). The map below shows which technique covers which channel.

```mermaid
flowchart LR
    subgraph Channels
        LLC[LLC capacity]
        INT[Cache internals: MSHRs, banks, write-back buffers]
        BUS[Interconnect and memory controller bandwidth]
        BANK[DRAM banks and row buffers]
    end
    COL[Page coloring] --> LLC
    COL -.->|bank bits too, e.g. PALLOC| BANK
    WAY[Way partitioning: CAT, MPAM CPOR] --> LLC
    MG[Bandwidth regulation: MemGuard, MBA, MPAM MBW] --> BUS
    PREM[PREM phases + scheduling] --> BUS
    PREM --> LLC
    TP[Time protection: flush on switch] --> INT
    INT -.->|not closed by partitioning alone| MSHR[MSHR partitioning or L2 throttling]
```

### Page Colors

*A physically indexed cache picks a set from bits of the physical address. Some of those bits are above the page offset, so the OS decides them when it chooses a physical page. Those bits are the page's color.*

A cache with total size $S$, associativity $W$ and line size $L$ has $S/(W \cdot L)$ sets. The set index is the address bits just above the line offset. If one way ($S/W$ bytes) is bigger than a page ($P$ bytes), the top bits of the index come from the physical page number, and the number of colors is

$$
C = \frac{S}{W \cdot P}
$$

*In plain English:* divide the cache into ways, divide one way into pages; that's how many different page-sized "stripes" of the cache exist. Every physical page belongs to exactly one stripe. Xen's documentation gives the same rule: "Dividing the cache size by the number of its ways we obtain the size of a way. Dividing this number by the page size, the number of total cache colors is found", with a 1 MiB 16-way Cortex-A53 L2 giving 16 colors ([Xen cache coloring guide](https://xenbits.xen.org/docs/latest/misc/cache-coloring.html)).

*Example:* the VM used for this note reports a 2 MiB, 16-way L2 with 64-byte lines. That's 2048 sets, index bits 6 to 16; the page offset covers bits 0 to 11, so bits 12 to 16 are the color, giving $2\,\text{MiB} / (16 \times 4\,\text{KiB}) = 32$ colors. A task given 8 colors can only ever occupy a quarter of L2, no matter how much it touches, and no other task given different colors can evict it.

Two consequences matter later. First, a **2 MiB huge page** spans address bits 0 to 20, so it contains every color; a system that colors can't hand out huge pages (Xen's colored allocator "makes use only of such pages", meaning order-0). See [[Huge Pages and Folios]]. Second, Intel's LLCs are split into slices chosen by an undocumented hash of the address, which is why one 2015 paper said that without knowing the hash "it is impossible to implement cache partition based on page coloring", before reverse-engineering it for Sandy Bridge ([Wei, Cui, Chen](https://arxiv.org/abs/1508.03767)).

### Way Partitioning

*Hardware can tag each core's requests with a class and let each class allocate only into some ways of each set. Unlike coloring, it needs no control over physical addresses.*

Intel's Cache Allocation Technology (CAT) gives each class of service (CLOS) a capacity bitmask; CAT provides "software control of where data is allocated into the last-level cache" ([Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-cache-allocation-technology.html)). It controls *allocation* (where fills go), not lookup, so a task still hits on lines another class brought in. Arm's MPAM does the same with a partition ID (PARTID) on every memory transaction and a cache-portion bitmap per PARTID ([LWN](https://lwn.net/Articles/1048869/)).

| | Page coloring | Way partitioning |
|---|---|---|
| Granularity | Sets (one color = $1/C$ of every way) | Ways (one way = $1/W$ of every set) |
| Needs hardware support | No | Yes (CAT, MPAM) |
| Repartitioning cost | Copy pages to new frames | Write a bitmask |
| Works with huge pages | No | Yes |
| Associativity left to each task | Full $W$ ways | Only its ways, so more conflict misses |
| Typical number of partitions | Up to $C$ (16 to 64) | Up to $W$ ways, shared among a limited number of classes |

### Bandwidth as a Budget

*Memory bandwidth can be reserved like CPU time: give each core a number of memory requests per period, and stop the core when it has used them. If the budgets add up to no more than what the memory system can always deliver, each core gets its share regardless of what the others do.*

MemGuard defines $r_{min}$, the worst-case rate the DRAM system sustains (all requests to one bank, every one a row miss). On its Core2Quad that was estimated at about 1.3 GB/s and measured at 1.2 GB/s ([MemGuard slides](https://ittc.ku.edu/~heechul/papers/memguard-rtas13-slides.pdf)). With $Q_i$ the budget of core $i$ in bytes per period $P$, the admission rule is

$$
\sum_{i=1}^{m} Q_i \;\le\; r_{min}\cdot P
$$

*In plain English:* the total traffic you promise all cores per period must fit in what memory can deliver per period on its worst day. Then no core can be starved by the others, and each core's worst-case time to get its traffic through is bounded. The price is that budgets are sized for the worst case, so most of the time bandwidth goes unused unless it's redistributed.

---

## ***How We Got Here***

---

*Page coloring began as a way to make caches perform better, was taken up by real-time kernels to make them predictable, met compilers in the 1990s, and was joined by bandwidth regulation and hardware partitioning once multicores reached safety-critical systems.*

```mermaid
timeline
    title Partitioning shared caches and memory
    1992 : Kessler and Hill, page placement for real-indexed caches
    1995 : Mueller, compiler support for software cache partitioning (LCTES)
    1996 : Bugnion et al., compiler-directed page coloring (ASPLOS)
    1997 : Liedtke, Härtig and Hohmuth, OS-controlled cache predictability (RTAS)
    2011 : PREM - predictable intervals compiled with an LLVM pass (RTAS)
    2013 : MemGuard bandwidth reservation (RTAS)
    2014 : Intel CAT on selected Xeon E5 v3 parts, all E5 v4 SKUs from 2016
    2015 : Single Core Equivalence combines coloring, MemGuard and bank partitioning
    2016 : MSHR contention shown to defeat cache partitioning
    2017 : Linux resctrl filesystem for Intel RDT
    2018 : PREM compilation plus ILP scheduling on Jetson TX1
    2019 : seL4 time protection colors kernel and user memory (EuroSys best paper)
    2022 : EASA AMC 20-193 on multicore interference
    2023 : MemPol polices bandwidth from outside the cores
    2025 : Xen 4.20 LLC coloring on Arm64; Arm MPAM driver in Linux 6.19
    2026 : MPAM resctrl interface in Linux 7.1; ETM-based regulation; MemGuard overhead re-measured
```

- **Performance first.** Kessler and Hill's 1992 work on page placement for large real-indexed caches, and later OS support in Solaris, FreeBSD, NetBSD and Windows NT, used colors to *spread* a process across the cache and avoid conflict misses ([Wikipedia](https://en.wikipedia.org/wiki/Cache_coloring)).
- **Compilers join.** Mueller's 1995 LCTES paper argued that software cache partitioning for real-time tasks needs the compiler: "Instruction partitioning involves non-linear control-flow transformations" and "data partitioning involves code transformations of data references" ([LCTES '95](https://www.springerprofessional.de/doi/10.1145/216636.216677)). Bugnion, Anderson, Mowry, Rosenblum and Lam (ASPLOS 1996) used the SUIF parallelizing compiler's knowledge of array access patterns to tell the OS how to map pages, improving SPEC95fp on eight processors by 8% over Digital UNIX's policy and 20% over standard page coloring ([abstract](https://www.scilit.com/publications/65ff624254712f9915715e3642416f9f)).
- **Predictability.** Liedtke, Härtig and Hohmuth's "OS-controlled cache predictability for real-time systems" (RTAS 1997) turned coloring toward real-time guarantees; the Wikipedia entry also cites Liedtke's 1996 "Colorable Memory" report.
- **Multicore and certification.** Once multicores entered avionics, the problem became bandwidth as well as capacity. PREM (2011), MemGuard (2013) and the SCE framework (2015) came out of the same Illinois, Waterloo and Kansas group, and AMC 20-193 (2022) made interference mitigation a certification topic.
- **Hardware catches up.** Intel shipped CAT first on "a limited set of communications processors" in the Xeon E5-2600 v3 family and on all SKUs from E5 v4 ([Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-cache-allocation-technology.html)); Arm defined MPAM, which took until 2025 and 2026 to reach Linux.

---

## ***How It Works***

---

*Page coloring is a physical-memory allocator policy; way partitioning and bandwidth caps are hardware knobs written through resctrl; MemGuard is a kernel module driven by performance counters; and PREM is an LLVM transformation plus a scheduler. The compiler's job differs in each.*

### Page Coloring in the OS and Hypervisor

*The allocator keeps a free list per color and gives each partition only frames of its colors. Everything else, including the kernel's own memory, must be colored too, or it becomes a shared channel.*

The mechanism is simple: compute each free frame's color from its physical frame number, keep per-color free lists, and satisfy a task's page faults only from its assigned colors. The hard parts are everywhere around it:

- **The kernel and hypervisor are tenants too.** Xen colors its own image (`xen-llc-colors`), Dom0 (`dom0-llc-colors`) and each DomU (`llc-colors`), and still keeps a buddy-allocator reserve because "the Xen heap isn't colored yet" ([Xen guide](https://xenbits.xen.org/docs/latest/misc/cache-coloring.html)). seL4's time protection goes further: cache coloring "extends to kernel code and data", and a **kernel clone** gives each security domain its own kernel image so nothing but a few carefully accessed structures is shared ([Trustworthy Systems](https://trustworthy.systems/projects/timeprotection/)). See [[Microkernels and seL4]].
- **Colors cost memory.** A partition with $k$ of $C$ colors can use only $k/C$ of physical memory as well as $k/C$ of the cache, unless frames of other colors are lent to non-critical tenants.
- **Recoloring is a copy.** Moving a task to new colors means copying its pages to new frames, which is why most real-time systems color statically at boot.
- **Virtual machines hide colors.** Inside a guest, guest-physical colors equal host-physical colors only if the host backs guest memory with pages at least as large as one cache way. A 2025 cloud study found guest-derived colors drifting (color overlap fell to 43% after 12 hours) and built colors from eviction-set probes instead ([CacheX, arXiv 2511.09956](https://www.arxiv.org/pdf/2511.09956)).

### Page Coloring Measured

*A pointer chase over 1 MiB of memory, built from pages chosen by color. When the pages' colors cover less L2 than the working set needs, latency jumps by about 6 to 10 times.*

The demo reads each page's physical frame number from `/proc/self/pagemap` (as root), computes `color = PFN mod 32` for the 2 MiB 16-way L2 above, and builds a random pointer chase over every 64-byte line of 256 pages (1 MiB) chosen by color:

```c
#define NCOLORS 32   /* L2: 2 MiB / 16 ways / 4 KiB = 32 colors */
uint64_t pfn(int fd, void *va) {
    uint64_t e; pread(fd, &e, 8, ((uintptr_t)va / 4096) * 8);
    return e & ((1ULL << 55) - 1);          /* bits 0-54 = frame number */
}
/* ... allocate 64 MiB, then pick 256 pages whose pfn % 32 < k ... */
```

| Pages used for the 1 MiB working set | L2 the colors cover | ns per load (run 3) |
|---|---|---|
| 1 color | 64 KiB | 54.9 |
| 2 colors | 128 KiB | 55.8 |
| 4 colors | 256 KiB | 53.4 |
| 8 colors | 512 KiB | 53.2 |
| 16 colors | 1024 KiB | 19.5 |
| all 32 colors | 2048 KiB | 5.7 |
| (32 KiB working set, L1 reference) | | 1.3 |

Two earlier runs gave 35.6 and 40.4 ns for one color against 5.8 and 5.9 ns for all colors; the one-color number moves with the shared L3, the all-color number doesn't. Three things show up:

- **Colors are real even in a VM.** Linux's buddy allocator spreads pages evenly (495 to 533 pages per color out of 16,384, against 512 expected) and in no particular order (the first sixteen virtual pages had colors 6, 21, 13, 23, 21, 22, 23, 24, …). The low physical bits survived virtualization here, which means the host backs this guest with large pages; that isn't guaranteed elsewhere.
- **The cliff is at the partition size.** With 16 colors the partition is exactly 1 MiB, the same as the working set, and it's already 3.4 times slower than 32 colors, because the chase's lines conflict with the stack, page tables and the program itself in those sets. Real partitions need headroom.
- **This is the isolation property, used backwards.** Here the task was squeezed into few colors; in a partitioned system the point is that *other* tasks can't touch its colors, so its misses depend only on itself.

### Coloring From the Compiler and Linker

*Without OS help, a compiler and linker can still confine a task to part of the cache by choosing where its code and data live. With OS help, the compiler can tell the allocator which data would conflict.*

- **Code placement into partitions.** WCC's software cache partitioning gives each task its own instruction-cache partition with no hardware changes: "a task's executable code is split into many chunks which are stored in non-consecutive regions in main memory", jump instructions are inserted between chunks, and generated linker scripts place them. Partition sizes come from an ILP that minimizes total WCET over a hyperperiod, using a WCET for each task at each candidate size. Against a standard heuristic it cut WCETs by "up to 36%", with larger savings for small caches and many tasks ([TUHH WCC](https://www.tuhh.de/es/esd/research/wcc/optimizations/cache-partitioning)). It is the real-time cousin of [[Code Layout]], driven by [[Linking and LTO]]-style whole-program placement.
- **Data placement.** Mueller's 1995 scheme rewrote data references so arrays fall into a task's partition ([LCTES '95](https://www.springerprofessional.de/doi/10.1145/216636.216677)); [[Data Layout Optimization]] covers the general version of choosing addresses to avoid conflicts.
- **Compiler hints to the OS.** Bugnion et al. passed the compiler's knowledge of which arrays each processor accesses so the OS could color pages to avoid conflicts across the multiprocessor's combined cache ([abstract](https://www.scilit.com/publications/65ff624254712f9915715e3642416f9f)).
- **Compiler-timed repartitioning.** Com-CAS (Georgia Tech) inserts LLVM "probes" at outermost loop nests that report each nest's footprint (from polyhedral analysis), cache sensitivity and expected duration to a user-level scheduler, which resizes Intel CAT allocations at phase changes rather than after the fact. Its paper reports 15% average weighted-throughput gain over an unpartitioned cache, up to 35% ([Com-CAS](https://arxiv.org/pdf/2102.09673)).

### Hardware Partitioning - Intel RDT and Arm MPAM

*On x86 and newer Arm servers, partitioning is a few files in /sys/fs/resctrl. Groups of tasks get a schemata line per resource, and the kernel writes the class ID into a per-CPU register on every context switch.*

Linux's resctrl filesystem (x86 under `CONFIG_X86_CPU_RESCTRL`) creates one directory per control group; tasks or CPUs are assigned to it, and its `schemata` file holds one line per resource ([kernel docs, 7.4-rc6](https://kernel.org/doc/html/latest/filesystems/resctrl.html)):

```bash
# Group p0 gets ways 0-1 of L3 cache 0, ways 2-3 of cache 1, and half of memory bandwidth
mkdir /sys/fs/resctrl/p0
echo "L3:0=3;1=c\nMB:0=50;1=50" > /sys/fs/resctrl/p0/schemata
echo $PID > /sys/fs/resctrl/p0/tasks
```

| Feature | What it controls | Notes from the kernel docs |
|---|---|---|
| CAT (`cat_l3`, `cat_l2`) | Which ways a group may allocate into | Some Intel parts require contiguous masks (`sparse_masks` says whether not), with a minimum width (`min_cbm_bits`) |
| CDP (`cdp`, `cdpl2` mount options) | Separate masks for code and data | Splits `L3:` into `L3CODE:` and `L3DATA:` |
| MBA (`MB:` in percent) | Caps a group's memory bandwidth | `mba_MBps` mount option uses MiB/s with a software controller fed by bandwidth counters |
| SMBA (AMD) | Bandwidth to slow memory | CXL.memory is the only supported device |
| io_alloc | Which ways device writes (DMA) may fill | On AMD uses SDCIAE and reserves the highest CLOSID |
| Monitoring | `llc_occupancy`, `mbm_total_bytes`, `mbm_local_bytes` | `mbm_event` mode assigns limited hardware counters per group |

Arm MPAM labels every transaction with a PARTID and a monitoring group (PMG); caches, interconnects and memory controllers each decide what to do with it ([LWN](https://lwn.net/Articles/1048869/)). The Linux 7.1 documentation exposes **cache portion bitmaps** on L2 or L3 (only if every CPU has a matching cache with the feature, so mismatched big.LITTLE systems are out), **memory bandwidth maximum** as the `MB` schema (only where the controls' topology matches the L3's), and cache storage usage counters as `llc_occupancy` ([kernel docs 7.1](https://docs.kernel.org/7.1/arch/arm64/mpam.html)).

What these controls *don't* give is a timing guarantee. MBA is a throttle set as a percentage, not a reservation of bandwidth; CAT limits fills, not lookups, so shared code and data still interact; and neither touches MSHRs. A TUM work-in-progress study of the first MPAM board it could get (CIX CD8180) found only a "Proportional Stride" bandwidth scheme implemented, cache partitioning that helped a lot on Cortex-A720 cores (one benchmark's slowdown fell from 8× to 3×), and bandwidth behaviour that "often diverges from the specification" ([Pradhan et al., RTSS 2025 WiP](https://rtsl.cps.mw.tum.de/media/publication/125/2025_rtss_wip_mpam.pdf)).

### MemGuard and Its Descendants

*MemGuard counts each core's cache refills with a performance counter, interrupts the core when its budget for the period is spent, and idles it until the next period. Later work moved the policing outside the cores to make short periods affordable.*

```mermaid
stateDiagram-v2
    [*] --> Running: period starts, budget = Q
    Running --> Running: memory request, budget -= 1 line
    Running --> Throttled: PMU counter overflows (budget spent)
    Throttled --> Running: timer interrupt at period end, budget refilled
    Running --> Running: period end, unused budget donated or reclaimed
```

- **MemGuard (RTAS 2013).** A Linux kernel module. Each core gets a budget per period (typically 1 ms); a PMU counter of refills is set to overflow when the budget is spent, and the interrupt handler throttles the core until a periodic timer refills it. Two refinements recover the bandwidth reservation wastes: predictive *donation and reclaiming* of budget a core won't use (misprediction "less than 5%"), and *spare sharing* once every core has used its budget. On a Core2Quad with prefetchers off, reservation alone isolated libquantum from hogs that otherwise cost it 53%; reclaiming and sharing raised background throughput by 368% across SPEC2006 and foreground throughput by 6% ([MemGuard slides](https://ittc.ku.edu/~heechul/papers/memguard-rtas13-slides.pdf)).
- **The cost of short periods.** Every period is two interrupts per core. The MemPol authors measured MemGuard at up to a 2.4× slowdown at 32 µs on a Zynq UltraScale+ (Cortex-A53) ([MemPol](https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf)). A 2026 reproduction by Chen, Yun and Mancuso traced the worst number to pinning the benchmark on the core that also handles the global timer: the old MemGuard gave 1.79× there but 1.05× on another core, and the current decentralized MemGuard gives 1.09× at 32 µs ([arXiv 2609.04547](https://arxiv.org/pdf/2609.04547)).
- **MemPol (RTAS 2023).** Polices from outside: a Cortex-R5 real-time core polls the application cores' memory-mapped PMU registers every 6.25 µs and halts and resumes them through the CoreSight debug interface, so the regulated cores take no interrupts. It can combine refills and write-backs in one cost model (MemGuard counts one event), but it detects overruns late; the worst overshoot was 15.1× the sustainable bandwidth over a period ([MemPol](https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf)).
- **ETM² (2026).** Uses Arm's Embedded Trace Macrocell as a per-core counter-and-trigger so no replenishment interrupt is needed; interrupt latency was about a quarter of a microsecond, but event counting differed by core (accurate on A53, about 75% over-counted reads on A72, about 7% missed on A76), and it worked on about 10 of 15 boards ([arXiv 2603.16490](https://arxiv.org/pdf/2603.16490)).
- **Bandwidth isn't only DRAM.** A cache-bank denial-of-service attack on a shared L2 slowed a SLAM task on a Jetson Nano even with a dedicated cache partition, and MemGuard-style throttling did nothing because the attack never reached DRAM; Yun's RT-Gang++ adds L2 bandwidth throttling, GPU throttling and gang scheduling ([Yun, RAGE 2024](https://www.ittc.ku.edu/%7Eheechul/papers/understanding-rage2024-paper.pdf)).

### Bandwidth Regulation Measured

*A user-space imitation of MemGuard: three streaming "hogs" each get a byte budget per 1 ms period and sleep when it's spent. A victim's random pointer chase over 256 MiB goes back to its solo speed once the hogs are capped.*

The hogs write one word per 64-byte line through a 256 MiB buffer in 16 KiB chunks, counting bytes touched (each line is read and later written back, so real DRAM traffic is about twice that). When `used + chunk > budget` a hog sleeps until the period ends. The victim runs on CPU 0, best of five rounds of 3 million dependent loads.

```c
while (!stop) {
    if (budget >= 0 && used + chunk > budget)        /* budget spent: throttle */
        sleep_until(period_end);
    if (now() >= period_end) { used = 0; period_end = now() + 1e6; }  /* replenish */
    touch(a + off, chunk); off = (off + chunk) % N; used += chunk;
}
```

| Hogs on CPUs 1-3 | Victim ns/load, three runs | Hogs' total rate (lines touched × 64 B) |
|---|---|---|
| none | 186.0 / 179.3 / 180.4 | 0 |
| unlimited | 244.8 / 274.6 / 205.9 | 23 to 29 GB/s |
| 4 MiB per ms each | 190.1 / 187.6 / 174.9 | 11.1 GB/s |
| 1 MiB per ms each | 184.0 / 182.2 / 156.1 | 2.8 GB/s |
| 256 KiB per ms each | 176.2 / 180.6 / 147.5 | 0.70 GB/s |
| 64 KiB per ms each | 179.9 / 179.6 / 149.8 | 0.18 GB/s |

- Unregulated hogs slowed the victim by 14% to 53% across runs; at 4 MiB per ms per hog the victim was within about 5% of solo, and the hogs still got 11 GB/s.
- The hogs' measured rate matches the budget (3 × 4 MiB per ms ≈ 12.6 GB/s ceiling, 11.1 measured), which is the whole point: a core's bandwidth becomes a number you choose.
- The VM shares a server whose L3 reports 504 MiB, so other tenants add noise (run 3's regulated numbers fall *below* solo). A user-space sleep also has far coarser control than MemGuard's interrupt, and it only works because these hogs cooperate; MemGuard's counter interrupt doesn't need their cooperation.

### PREM - Compiling Tasks Into Memory and Compute Phases

*PREM rewrites a task so all its memory traffic happens in short, known phases, and its computation runs from cache. A scheduler then makes sure no two cores' memory phases overlap, so the computation never sees interference and the memory phases see none either.*

The 2011 paper divides jobs into "a sequence of non-preemptive scheduling intervals". **Predictable** intervals prefetch everything they need at the start and then run without misses; **compatible** intervals are ordinary code. The programmer marked interval boundaries and data regions, and "a compiler pass (using LLVM Compiler Infrastructure)" inserted the prefetches and scheduler messages. Predictable intervals can't use linked data structures, system calls, recursion or unresolved indirect calls, and their data must fit in cache. On synthetic tests the predictable version was up to 60% faster than the compatible one under I/O traffic and insensitive to it ([PREM slides](https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf)).

Later compilers made it automatic:

- **PREM compilation plus ILP scheduling (PMAM 2018).** An LLVM-based compiler uses scalar evolution to find regions whose footprint fits core-local memory, tiles loops that don't, and outlines each region into a *prefetch* function (address arithmetic only, loads replaced by prefetches), the unchanged *compute* function, and a *write-back* function (flush and invalidate). It also emits the DAG of intervals for an ILP scheduler. On a Jetson TX1, variance of completion times improved "by a factor of 9", PREM's variance was at most 3.8% against up to 52.4%, and its WCET was 25.1% to 44.7% lower than uncontrolled execution ([Matějka et al.](https://rtime.ciirc.cvut.cz/publications/public/PMAM2018.pdf)). It needs constant loop bounds and static or stack allocation, which is where [[Loop Bound Analysis]] comes in.
- **HePREM (IEEE TC 2021).** Brings PREM to GPU kernels with LLVM transformations triggered from the OpenMP front end: tile so each tile fits the 48 KB shared scratchpad, and generate a separate coalesced load loop ("SoftDMA") rather than stripping the compute loop of arithmetic. Under heavy CPU memory interference SoftDMA kernels varied by about 3.5%, while unmodified kernels could degrade by orders of magnitude ([Forsberg, Benini, Marongiu](https://iris.unimore.it/bitstream/11380/1236916/3/tc.2020.2980520.pdf)). See [[GPU Kernel Compilers]].

What the transformation looks like on a stencil, simplified from this note's demo:

```c
/* Before: four sweeps over the whole 512 MiB array */
for (int p = 0; p < 4; p++) {
    for (long i = 1; i < N - 1; i++)
        out[i] = 0.25f*in[i-1] + 0.5f*in[i] + 0.25f*in[i+1];
    swap(&in, &out);
}

/* After: one PREM interval per 256 KiB tile (plus a 4-element halo) */
for (long base = 4; base + T + 4 <= N; base += T) {
    mem_phase_begin();  memcpy(x, A + base - 4, (T + 8) * 4);  mem_phase_end();  /* memory phase */
    for (int p = 0; p < 4; p++) stencil(x, y, T + 8), swap(&x, &y);              /* compute phase: L2 only */
    mem_phase_begin();  memcpy(B + base, x + 4, T * 4);        mem_phase_end();  /* write-back phase */
}
```

Measured on the VM (GCC 13.3, `-O2`, best of three), the PREM version took 375 to 383 ms, of which 103 to 105 ms (about 27%) was memory phases; only that 27% needs arbitration with other cores. The original took about 2.7 to 2.8 seconds, but that gap is mostly [[Loop Optimizations|tiling and fusing the four sweeps]], which a non-real-time compiler could also do, not PREM's isolation. With three hog threads on the other vCPUs, neither version slowed reliably on this host (its memory system is far larger than three vCPUs can saturate), so the demo doesn't show PREM's isolation itself; the papers above do.

### Putting It Together - Single Core Equivalence

*SCE stacks three mechanisms so each core can be analysed alone: colored lockdown for the LLC, MemGuard for bandwidth, and private DRAM banks. What remains of interference becomes a bounded inflation of each task's WCET.*

Mancuso, Pellizzoni, Caccamo, Sha and Yun combine **Colored Lockdown** (profile a task's hot pages, color them and lock them into the LLC), **MemGuard** (period $P$, per-core budget $K_q$) and **PALLOC** (each core gets its own DRAM banks). A task's single-core WCET $C$ is then inflated for its remaining $\hat\mu$ misses ([SCE](https://rtsl.cps.mw.tum.de/personal_page/mcaccamo/papers/sce_rtas15.pdf)):

$$
C_{sce} = C + \hat{\mu}\cdot \frac{L_{size}\cdot m}{BW_{min}}
$$

*In plain English:* each residual miss is charged as if all $m$ cores were sharing the guaranteed bandwidth equally, so the memory system looks $m$ times slower but no longer unpredictable. On an 8-core Freescale P4080 with $P$ = 1 ms, $K_q$ = 2520 requests, 1.2 GB/s guaranteed and 2.5 GB/s peak, the paper describes "an m = 8 times slower DRAM subsystem"; for its tracking benchmark the solo time was 108.1 ms, the measured time under MemGuard 212.9 ms and the bound 335.9 ms, which "always upper-bounds the experimentally produced samples".

---

## ***Where It Is Now***

---

*As of December 2026: x86 partitioning is mature and scriptable, Arm MPAM has just reached user space and its silicon is uneven, coloring lives in embedded hypervisors rather than general-purpose kernels, and bandwidth regulation research is about cheaper, finer-grained policing.*

- **Linux resctrl on x86.** The 7.4-rc6 documentation lists CAT and CDP for L2 and L3, MBA in percent or MiB/s, AMD's SMBA for CXL memory, `io_alloc` for steering device writes, assignable bandwidth counters (`mbm_event` mode) and package telemetry events ([kernel docs](https://kernel.org/doc/html/latest/filesystems/resctrl.html)). Mainline Linux still has no page-coloring allocator.
- **Arm MPAM in Linux.** The driver was merged for 6.19 in December 2025 as plumbing only ("you can't actually drive it from user-space yet", per the [LWN](https://lwn.net/Articles/1048869/) comment thread; [arm64 6.19 pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/03301.html)). James Morse's resctrl glue was pulled into arm64 `for-next/mpam` on March 27, 2026 ([pull](https://ratatoskr.run/linux-arm-kernel/2026/03/8861217/t)), and the 7.1 arm64 pull of April 14, 2026 called "MPAM enablement in drivers/resctrl" its biggest change ([7.1 pull](https://ratatoskr.run/lkml/2026/04/3513260/t)). The 7.1 docs describe cache-portion bitmaps, bandwidth maximum and occupancy monitoring through resctrl ([MPAM docs](https://docs.kernel.org/7.1/arch/arm64/mpam.html)). Early hardware implements only parts of the spec ([TUM WiP](https://rtsl.cps.mw.tum.de/media/publication/125/2025_rtss_wip_mpam.pdf)).
- **Hypervisors color.** Xen 4.20 (March 2025) added LLC coloring on Arm64, documented as "intended only for embedded systems" and known to work on Cortex-A53, A57 and A72 ([Linuxiac](https://linuxiac.com/xen-4-20-hypervisor-brings-amd-zen-5-support/); [Xen guide](https://xenbits.xen.org/docs/latest/misc/cache-coloring.html)). Bao, a static partitioning hypervisor, is the platform for most recent coloring research.
- **Choosing colors is the new problem.** DAAT-MCS (ECRTS 2026) profiled 1,848 setups on a ZCU104 under Bao over 60 hours and found that across 154 consolidations its tuner "finds no acceptable cache partition in 84.53% of cases" for the tolerances set, and that more colors for a critical task didn't always help: one write-heavy configuration was 11.36% *slower* than not partitioning at all ([DAAT-MCS](https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/html/LIPIcs.ECRTS.2026.18/LIPIcs.ECRTS.2026.18.html)).
- **Regulation got cheaper.** The September 2026 MemGuard reproduction puts its 32 µs overhead at 1.09× when configured properly, "highly comparable to MemPol's overhead", and shows reclaiming and spare sharing helping memory-heavy benchmarks ([arXiv 2609.04547](https://arxiv.org/pdf/2609.04547)); ETM² offers a third, trace-hardware route ([arXiv 2603.16490](https://arxiv.org/pdf/2603.16490)).
- **Security.** seL4's time-protection work restarted in January 2025 under the PISTIs-V project; the team says complete time protection is "not possible on present hardware" and points to ETH's `fence.t` instruction, which a RISC-V task group is considering ([Trustworthy Systems](https://trustworthy.systems/projects/timeprotection/)). See [[Transient Execution Attacks and Mitigations]] and [[Constant-Time Code Generation]].
- **Certification.** AMC 20-193 and AC 20-193 remain the basis for multicore avionics, and coloring, bandwidth regulation and PREM-style scheduling are the standard answers for the cache and memory channels (see [[Worst-Case Execution Time Analysis#Multicore Interference|WCET: Multicore Interference]]).

---

## ***Trade-offs & Open Problems***

---

*Every partition wastes something, no single mechanism closes every channel, and the compiler-side techniques work only for code regular enough to have known footprints.*

- **Isolation costs average performance.** A task limited to $k/C$ of the cache, or to a worst-case bandwidth budget, is slower on average than one sharing freely. Reclaiming and sharing claw some back at the cost of weaker guarantees: MemGuard's own reclaiming "offers no guarantees that a donating core can reclaim its budget when needed" ([MemPol](https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf)).
- **Coloring fights huge pages and memory size.** Coloring needs 4 KiB granularity, which costs TLB reach ([[Huge Pages and Folios]], [[Virtual Memory and Paging]]), and $k$ colors also means $k/C$ of physical memory. Hashed LLC slices and virtualization can hide the color bits entirely.
- **Partitioning space doesn't partition time.** MSHRs, write-back buffers, cache banks and the interconnect remain shared after both cache and DRAM are partitioned, which is how a 21× slowdown survived partitioning ([Valsan et al.](https://ittc.ku.edu/~heechul/papers/taming-rtsj17.pdf)) and why L2 bank attacks beat MemGuard ([Yun 2024](https://www.ittc.ku.edu/%7Eheechul/papers/understanding-rage2024-paper.pdf)).
- **Counters are imprecise.** Regulation is only as good as the events it counts; refills alone miss write-heavy phases, and ETM²'s measurements show event accuracy varying by core design ([MemPol](https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf); [ETM²](https://arxiv.org/pdf/2603.16490)).
- **Hardware controls are best effort.** CAT, MBA and MPAM were designed for cloud quality of service, not bounds; the specifications leave much IMPLEMENTATION DEFINED and early MPAM silicon behaves differently from the spec.
- **PREM needs regular code.** Predictable intervals need statically known footprints: constant loop bounds, no pointer chasing, no recursion. Synchronization between phases can dominate small kernels (HePREM calls it the "synchronization wall"), and tiling to fit the cache can change numerical results if the code isn't written for it. Irregular code stays in compatible intervals, with the old interference.
- **Who chooses the partition?** Sizing partitions is an optimization problem over all tasks (WCC solves an ILP; DAAT-MCS profiles for days), and the answer changes when the task set changes. A compiler can estimate footprints and phases ([Com-CAS](https://arxiv.org/pdf/2102.09673)), but no mainstream compiler emits partitioning metadata a real-time OS consumes.

---

## ***Resources***

---

*Papers and documentation used for this note, grouped by mechanism, with notes on what was and wasn't confirmed.*

**Page coloring and compiler placement**
- Edouard Bugnion, Jennifer Anderson, Todd Mowry, Mendel Rosenblum, Monica Lam, [Compiler-Directed Page Coloring for Multiprocessors (ASPLOS 1996)](https://www.scilit.com/publications/65ff624254712f9915715e3642416f9f), abstract.
- Frank Mueller, [Compiler Support for Software-Based Cache Partitioning (LCTES 1995)](https://www.springerprofessional.de/doi/10.1145/216636.216677), abstract.
- TUHH, [WCET-aware software cache partitioning in WCC](https://www.tuhh.de/es/esd/research/wcc/optimizations/cache-partitioning) (WCET workshop 2009).
- Chatterjee, Khan, Pande, [Com-CAS: Effective Cache Apportioning Under Compiler Guidance](https://arxiv.org/pdf/2102.09673).
- Wikipedia, [Cache coloring](https://en.wikipedia.org/wiki/Cache_coloring) (history and references, including Kessler and Hill 1992).
- Wei, Cui, Chen, [Cracking Intel Sandy Bridge's Cache Hash Function (2015)](https://arxiv.org/abs/1508.03767).
- Tofigh et al., [Optimizing CPU Cache Utilization in Cloud VMs with Accurate Cache Abstraction (2025)](https://www.arxiv.org/pdf/2511.09956).
- Xen Project, [Cache coloring user guide](https://xenbits.xen.org/docs/latest/misc/cache-coloring.html).
- Trustworthy Systems, [Time Protection project](https://trustworthy.systems/projects/timeprotection/) (Ge, Yarom, Chothia, Heiser, EuroSys 2019).
- Costa and Pinto, [DAAT-MCS (ECRTS 2026)](https://drops.dagstuhl.de/storage/00lipics/lipics-vol375-ecrts2026/html/LIPIcs.ECRTS.2026.18/LIPIcs.ECRTS.2026.18.html).

**Hardware partitioning**
- Intel, [Introduction to Cache Allocation Technology](https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-cache-allocation-technology.html).
- Linux kernel, [resctrl user interface](https://kernel.org/doc/html/latest/filesystems/resctrl.html) and [arm64 MPAM](https://docs.kernel.org/7.1/arch/arm64/mpam.html).
- LWN, [6.19 merge window part 2 (MPAM)](https://lwn.net/Articles/1048869/); [arm64 6.19 pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/03301.html); [MPAM resctrl glue pull](https://ratatoskr.run/linux-arm-kernel/2026/03/8861217/t); [arm64 7.1 pull](https://ratatoskr.run/lkml/2026/04/3513260/t).
- Pradhan, Ottaviano, Zuepke, Bastoni, Caccamo, [A First Practical Look at Arm's MPAM for Real-Time Systems (WiP)](https://rtsl.cps.mw.tum.de/media/publication/125/2025_rtss_wip_mpam.pdf).

**Bandwidth regulation**
- Heechul Yun et al., [MemGuard (RTAS 2013) slides](https://ittc.ku.edu/~heechul/papers/memguard-rtas13-slides.pdf).
- Zuepke, Bastoni, Chen, Caccamo, Mancuso, [MemPol (RTAS 2023)](https://rtsl.cps.mw.tum.de/media/publication/62/mempol_rtas2023.pdf).
- Chen, Yun, Mancuso, [Revisiting MemGuard Overhead: A Reproduction Report (2026)](https://arxiv.org/pdf/2609.04547).
- Zuepke, Pradhan, Ottaviano, Bastoni, Caccamo, [ETM²](https://arxiv.org/pdf/2603.16490).
- Valsan, Yun, Farshchi, [Addressing Isolation Challenges of Non-blocking Caches](https://ittc.ku.edu/~heechul/papers/taming-rtsj17.pdf) (extends RTAS 2016).
- Heechul Yun, [Understanding and Mitigating Hardware Interference Channels on Heterogeneous Multicore (RAGE 2024)](https://www.ittc.ku.edu/%7Eheechul/papers/understanding-rage2024-paper.pdf).

**PREM and SCE**
- Pellizzoni et al., [A Predictable Execution Model for COTS-Based Embedded Systems (RTAS 2011) slides](https://ece.uwaterloo.ca/%7Erpellizz/courses/PREM2011.pdf).
- Matějka, Forsberg, Sojka, Hanzálek, Benini, Marongiu, [Combining PREM Compilation and ILP Scheduling (PMAM 2018)](https://rtime.ciirc.cvut.cz/publications/public/PMAM2018.pdf).
- Forsberg, Benini, Marongiu, [HePREM (IEEE TC 2021)](https://iris.unimore.it/bitstream/11380/1236916/3/tc.2020.2980520.pdf).
- Mancuso, Pellizzoni, Caccamo, Sha, Yun, [Response-Time Analysis for Single Core Equivalence](https://rtsl.cps.mw.tum.de/personal_page/mcaccamo/papers/sce_rtas15.pdf).
- EASA, [AMC 20-193](https://easa.europa.eu/sites/default/files/dfu/annex_i_to_ed_decision_2022-001-r_amc_20-193_use_of_multi-core_processors_mcps.pdf).

**Demos in this note** were run December 12, 2026 on a 4-vCPU Intel Xeon VM (Linux 6.18, 2 MiB 16-way L2 per vCPU, a shared L3 reporting 504 MiB) with GCC 13.3 at `-O2`, as root for `/proc/self/pagemap`. The programs are about 40 to 60 lines of C each and aren't published benchmarks; the host is shared, so absolute numbers moved between runs and all runs are shown. The VM had no resctrl, so CAT and MBA weren't tried. **Not confirmed:** the Liedtke, Härtig and Hohmuth (RTAS 1997), Kessler and Hill (1992) and Ge et al. (EuroSys 2019) papers were read through citations and project pages only; Mueller's and Bugnion's papers by abstract; MemGuard and PREM from their authors' slides; the ETM² paper's venue (its artifact is named for RTAS 2026) and the MemGuard reproduction's exact date (its arXiv number points to September 2026) aren't stated in the texts; whether the 7.1 merge included every patch of the MPAM glue series wasn't visible in the truncated pull message, though the 7.1 documentation describes the resctrl interface.

---

## ***Related Notes***

---

*The analysis this serves, the compiler passes it reuses, and the operating-system and GPU notes on the same problem.*

- [[Worst-Case Execution Time Analysis]]: what partitioning protects; its Multicore Interference section is the short version of this note.
- [[Single-Path Code and Time-Predictable Compilation]] and [[Loop Bound Analysis]]: the other compiler work for predictable timing, and the bounds PREM compilation needs.
- [[Code Layout]], [[Data Layout Optimization]] and [[Linking and LTO]]: placing code and data so it lands in a partition.
- [[Loop Optimizations]]: the tiling PREM compilers use to make a footprint fit.
- [[Abstract Interpretation]]: the cache analysis that partitioning keeps valid.
- [[Constant-Time Code Generation]], [[Spectre Mitigations in Compilers]] and [[Transient Execution Attacks and Mitigations]]: the security side of the same shared caches.
- [[Microkernels and seL4]]: time protection, colored kernels and kernel clones.
- [[Virtualization and Hypervisors]], [[PREEMPT_RT and Real-Time Linux]] and [[CPU Scheduling]]: where partitions are enforced and scheduled.
- [[Huge Pages and Folios]], [[Virtual Memory and Paging]] and [[NUMA]]: the memory-management trade-offs coloring forces.
- [[Containers, Namespaces and cgroups]] and [[Overcommit and Vertical Autoscaling]]: noisy neighbours in clusters, where Intel CAT appears as one of Heracles's controllers.
- [[GPU Kernel Compilers]], [[Green Contexts and SM Partitioning]] and [[MIG and MPS - Sharing a GPU]]: partitioning and PREM on GPUs.
- [[Software Fault Isolation]]: isolating memory *access*, where this note isolates memory *timing*.
