---
tags:
  - operating-systems
  - memory-and-storage
  - huge-pages
  - folios
  - memory-management
  - linux-kernel
status: complete
sources:
  - https://www.usenix.org/legacy/events/osdi02/tech/full_papers/navarro/navarro_html/index.html
  - https://lkml.iu.edu/hypermail/linux/kernel/0208.1/0483.html
  - https://lwn.net/Articles/12159
  - https://lwn.net/Articles/224254
  - https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html
  - https://lkml.rescloud.iu.edu/1004.2/01235.html
  - https://lwn.net/Articles/422857/
  - https://www.usenix.org/conference/osdi16/technical-sessions/presentation/kwon
  - https://redis.antirez.com/production/kernel-tuning.html
  - https://blogs.oracle.com/linux/intro-to-folios
  - https://lwn.net/Articles/874684
  - https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html
  - https://docs.kernel.org/admin-guide/mm/hugetlbpage.html
  - https://docs.kernel.org/7.3/mm/vmemmap_dedup.html
  - https://lkml.rescloud.iu.edu/2408.3/08646.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2409.2/03398.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2503.0/11440.html
  - https://lkml.rescloud.iu.edu/2505.2/02875.html
  - https://lpc.events/event/18/contributions/1705/
  - https://lpc.events/event/20/contributions/2593/
  - https://lkml.iu.edu/hypermail/linux/kernel/2602.0/00442.html
  - https://lwn.net/Articles/1071716/
  - https://lwn.net/Articles/1077208/
  - https://lwn.net/Articles/1084406/
  - https://lwn.net/Articles/1089791/
  - https://phoronix.com/news/Linux-7.4-MM
  - https://phoronix.com/news/Linux-7.4-EXT4
  - https://www.usenix.org/conference/osdi21/presentation/hunter
created: 2026-12-09
updated: 2026-12-09
---

# Huge Pages and Folios

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Ways to Get a Huge Page|Two Ways to Get a Huge Page]]
    - [[#hugetlbfs: Reserved Pools|hugetlbfs: Reserved Pools]]
    - [[#Transparent Huge Pages: Fault, Collapse, Split|Transparent Huge Pages: Fault, Collapse, Split]]
    - [[#Multi-Size THP|Multi-Size THP]]
    - [[#Folios: One Name for a Group of Pages|Folios: One Name for a Group of Pages]]
    - [[#Keeping Memory Contiguous|Keeping Memory Contiguous]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A huge page lets one TLB entry cover 2 MiB or 1 GiB instead of 4 KiB, and a folio lets the kernel treat a group of pages as one object. Together they are how Linux is moving from "memory is 4 KiB pages" to "memory comes in many sizes".*

- **Why bigger pages:** the TLB holds a fixed number of entries, so its reach grows only with page size. Bigger pages also mean fewer page faults, fewer LRU entries and shorter page-table walks. See [[Virtual Memory and Paging]] for the walk itself.
- **Two old mechanisms:** **hugetlbfs** (2002) gives guaranteed 2 MiB or 1 GiB pages from a pool an admin reserves; **transparent huge pages (THP)** (Linux 2.6.38, 2011) hand out 2 MiB pages on fault when they can and fall back to 4 KiB when they can't.
- **The catch:** a huge page needs physically contiguous, aligned memory, wastes RAM when only part of it is used, and makes copy-on-write and reclaim coarser. For a decade many databases told users to turn THP off.
- **Folios (5.16, 2022):** a type that always means "a single page, or the head of a group of pages", so the page cache, reclaim and file systems can work on large units without guessing. The page cache conversion alone gave 24 to 241% throughput gains in its benchmarks ([Oracle](https://blogs.oracle.com/linux/intro-to-folios)).
- **Multi-size THP (6.8, 2024):** anonymous memory in folios of 16 to 64 KiB and up, mapped with ordinary page-table entries that some CPUs merge into one TLB entry. Running on millions of Android phones since 2024 ([LPC 2024](https://lpc.events/event/18/contributions/1705/)).
- **Now (Dec 2026):** khugepaged builds mTHPs by itself (7.2), DAMON can tune huge-page collapse (7.4), PMD-level swap entries and 1 GiB transparent pages are in review, and the next step after folios, memdescs, is years out.

## ***The Problem***
---
*Memory grew by orders of magnitude while TLBs stayed at a few thousand entries. With 4 KiB pages, a modern working set spends a real share of its time on address translation and on per-page bookkeeping.*

**TLB reach** is how much memory the TLB can translate without a page walk:

$$
\text{reach} = \text{entries} \times \text{page size}
$$

*In plain words: the TLB covers only as much memory as it has slots times the size each slot maps.* Take a TLB with 1,536 entries (an illustrative round number):

| Page size | Reach | Fraction of a 512 GiB server |
|---|---|---|
| 4 KiB | 6 MiB | about 0.001% |
| 64 KiB (mTHP with merged entries) | 96 MiB | about 0.02% |
| 2 MiB | 3 GiB | about 0.6% |
| 1 GiB | 1.5 TiB | all of it |

Navarro et al. already measured the gap in 2002: TLB coverage had fallen by about 100x relative to memory in ten years, and TLB miss overhead had grown from 4 to 5% in the 1980s to 30 to 60% for many applications ([OSDI 2002](https://www.usenix.org/legacy/events/osdi02/tech/full_papers/navarro/navarro_html/index.html)). Inside a VM every miss walks two page tables, up to 24 memory references instead of 4, so the gap is worse there ([[Virtualization and Hypervisors]]).

TLB misses are only half of it. Linux keeps a 64-byte `struct page` for every 4 KiB frame, so a 64 GiB machine spends about 1 GiB (1.6%) on page metadata ([Oracle](https://blogs.oracle.com/linux/intro-to-folios)). Every fault, LRU move, reference count and page-cache lookup happens per 4 KiB. A 1 GiB file read through the page cache is 262,144 objects.

Bigger units fight back in three ways:

- **Contiguity.** A 2 MiB page needs 512 free, adjacent, aligned frames. After hours of uptime, free memory is scattered ([[Memory Allocators]] calls this external fragmentation).
- **Bloat.** Touch one byte and the whole huge page is resident. Ingens measured up to 69% extra memory for Redis and a web stack under Linux THP ([OSDI 2016](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/kwon)).
- **Coarse operations.** After `fork()`, writing one byte to a shared 2 MiB page copies 2 MiB, which Redis's tuning guide calls a "500x amplification" (2 MiB / 4 KiB = 512) ([Redis](https://redis.antirez.com/production/kernel-tuning.html)). Reclaim, swap and migration move the whole unit or must split it first.

## ***Foundations***
---
*A huge page is a page-table entry at a higher level that points straight at a large block of memory. Everything else in this note is about getting such blocks, using them safely and naming them in kernel code.*

**Page sizes come from the page-table levels.** On x86-64 with 4-level tables, a PTE maps 4 KiB, a PMD entry can map 2 MiB (512 × 4 KiB) and a PUD entry can map 1 GiB (512 × 2 MiB). A huge page is just a leaf at a higher level: the walk stops early, and one TLB entry covers the whole block. arm64 and RISC-V add a middle option: a run of 16 aligned 4 KiB PTEs marked contiguous can share one TLB entry (64 KiB). The table in [[Virtual Memory and Paging]] lists the per-architecture details.

**Orders.** The kernel's buddy allocator hands out blocks of $2^n$ pages, called order $n$. With 4 KiB pages:

| Order | Pages | Size | Typical use |
|---|---|---|---|
| 0 | 1 | 4 KiB | Base page |
| 2 | 4 | 16 KiB | mTHP, Android 16 KiB folios |
| 4 | 16 | 64 KiB | mTHP, arm64 contiguous PTEs |
| 9 | 512 | 2 MiB | PMD huge page |
| 18 | 262,144 | 1 GiB | PUD huge page (gigantic; beyond the buddy allocator's normal limit) |

**Key terms.**

| Term | Meaning |
|---|---|
| **Compound page** | A group of `struct page`s for one multi-page allocation: a head page plus tail pages that point back to it |
| **hugetlbfs** | A RAM file system whose files are backed by pages from a reserved huge-page pool |
| **THP** | Transparent huge pages: the kernel picks huge pages for ordinary memory with no app changes |
| **mTHP** | Multi-size THP: anonymous THPs smaller than a PMD, mapped by PTEs |
| **Folio** | A pointer type that is always a single page or the head of a compound page |
| **PMD-mapped / PTE-mapped** | A large folio mapped by one PMD entry (full TLB benefit) or by 512 PTEs (still one folio, but no PMD TLB entry) |
| **Collapse** | Copying a range of small pages into one new huge page (khugepaged, `MADV_COLLAPSE`) |
| **Split** | Breaking a large folio or its PMD mapping back into smaller pieces |
| **Pageblock** | An aligned chunk (2 MiB on x86) the allocator tags with a mobility type to fight fragmentation |

## ***How We Got Here***
---
*Hardware had superpages long before operating systems used them well. Linux went from explicit pools (2002) to transparent 2 MiB pages (2011), then spent a decade making them less harmful, and since 2021 has been rebuilding its memory model around variable-size folios.*

```mermaid
timeline
    title Huge pages and folios in Linux
    2002 : Navarro et al. superpages on FreeBSD : hugetlb pages and hugetlbfs (2.5)
    2007 : Grouping pages by mobility (Gorman)
    2010 : Memory compaction
    2011 : Transparent huge pages (2.6.38)
    2016 : Ingens shows THP bloat and unfairness
    2022 : Folios (5.16) and folio page cache (5.18)
    2024 : mTHP (6.8), block size above page size (6.12), underused-THP shrinker
    2025 : Non-uniform folio split, ext4 large folios
    2026 : khugepaged builds mTHPs (7.2), 1 GiB THP RFC, DAMON collapse (7.4)
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| 2002 | **Navarro, Iyer, Druschel, Cox** add superpages to FreeBSD 4.3 on Alpha: reserve an aligned physical region at the first fault, promote it to a superpage once fully populated, demote under pressure, and teach the page daemon to restore contiguity. 18 of 35 benchmarks gained over 5%, 10 gained over 25%; overhead about 1%. | The design every later system borrowed: reservations, incremental promotion, demotion, contiguity recovery. | [OSDI 2002](https://www.usenix.org/legacy/events/osdi02/tech/full_papers/navarro/navarro_html/index.html) |
| Aug 2002 | **Rohit Seth (Intel)** ports a 2.4 "large page" patch to 2.5 as **hugetlb**: two system calls, a pool sized by `/proc/sys/kernel/numhugepages`. | Databases on big x86 and Itanium boxes wanted fewer TLB misses for shared memory. | [LKML](https://lkml.iu.edu/hypermail/linux/kernel/0208.1/0483.html) |
| Oct 2002 | **William Lee Irwin III** replaces the system calls with **hugetlbfs** (2.5.40 patch): huge pages as files you `mmap()`, plus `SHM_HUGETLB` for SysV shared memory. | The interface still in use today. | [LWN](https://lwn.net/Articles/12159) |
| 2007 | **Mel Gorman's grouping pages by mobility**: separate free lists for movable, reclaimable and unmovable allocations. On ppc64, allocatable huge pages went from 1% of memory to 40%. | Without it, a few unmovable kernel pages pin every 2 MiB region. | [v28](https://lwn.net/Articles/224254), [v30](https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html) |
| 2010 | **Memory compaction** (Gorman): migrate movable pages to one end of a zone to make free blocks at the other. | Makes high-order allocations possible on a busy system. | [v8](https://lkml.rescloud.iu.edu/1004.2/01235.html) |
| Jan 2011 | **Transparent huge pages** in 2.6.38 (Andrea Arcangeli): 2 MiB anonymous pages on fault with fallback, `khugepaged` to collapse later, splitting for reclaim, `mprotect()` and `mlock()`. Mel Gorman measured up to about 10%. | Huge pages "just happen" without app changes or admin pools. | [LWN](https://lwn.net/Articles/422857/) |
| 2010s | **The backlash.** Compaction stalls at fault time, memory bloat and fork amplification led Redis and many databases to recommend `never`; Linux added `madvise` and `defer` defrag modes so only opted-in regions stall. | THP's defaults were tuned for throughput, not tail latency. | [Redis](https://redis.antirez.com/production/kernel-tuning.html), [THP docs](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html) |
| 2016 | **Ingens** (Kwon et al.) tracks utilization and access frequency per huge region: up to 18% faster, 41% lower tail latency, bloat from 69% to under 1%. | Showed THP needed policy, not just mechanism. | [OSDI 2016](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/kwon) |
| 2021 | **Temeraire** (Google's hugepage-aware TCMalloc): 7.7% more requests per second across eight applications, 6% fewer TLB miss stalls fleet-wide. | User-space allocators must cooperate or they shatter huge pages. | [OSDI 2021](https://www.usenix.org/conference/osdi21/presentation/hunter) |
| 2021 to 2022 | **Folios** (Matthew Wilcox) merged for 5.16; the page cache and reclaim conversion in 5.18 reported 24 to 241% throughput gains. | Removed head/tail ambiguity and opened the page cache to large units. | [LWN](https://lwn.net/Articles/874684), [Oracle](https://blogs.oracle.com/linux/intro-to-folios) |
| 2024 | **mTHP** (Ryan Roberts, 6.8); **block size larger than page size** for XFS (6.12) via a minimum folio order in the page cache; **underused-THP shrinker** (Usama Arif, Meta). OPPO ships contiguous-PTE mTHP on millions of phones. | Sizes between 4 KiB and 2 MiB; THP=always without the bloat. | [6.12 pull](https://lkml.iu.edu/hypermail/linux/kernel/2409.2/03398.html), [shrinker](https://lkml.rescloud.iu.edu/2408.3/08646.html), [LPC 2024](https://lpc.events/event/18/contributions/1705/) |
| 2025 | **Non-uniform folio split** (Zi Yan); **ext4 large folios** (Zhang Yi, up to 82 to 86% faster buffered writes in his tests). | Splits keep most of a folio large; the default Linux file system joins XFS. | [split v10](https://lkml.iu.edu/hypermail/linux/kernel/2503.0/11440.html), [ext4](https://lkml.rescloud.iu.edu/2505.2/02875.html) |
| 2026 | khugepaged builds mTHPs (7.2); 1 GiB THP RFC and LSFMM debate; PMD swap entries; DAMON auto-tuned collapse (7.4). | See [[#Where It Is Now\|Where It Is Now]]. | below |

## ***How It Works***
---
*hugetlbfs and THP are two front ends to the same page-table trick. THP adds a lifecycle (fault, collapse, split, shrink), mTHP adds sizes, folios give the kernel a type for the whole unit, and anti-fragmentation keeps contiguous memory available.*

#### **Two Ways to Get a Huge Page**

| | hugetlbfs | THP / mTHP |
|---|---|---|
| Who decides | Admin reserves, app asks | Kernel, guided by sysfs and `madvise()` |
| Guarantee | Yes, once reserved | Best effort; falls back to smaller pages |
| Sizes (x86) | 2 MiB, 1 GiB | 2 MiB PMD; 16 KiB to 1 MiB mTHP for anonymous memory |
| Swap, reclaim, migration | Not swapped; pool is set aside | Yes, as a unit or after a split |
| Memory waste | Unused pool pages idle | Partly used huge pages (bloat) |
| Typical users | Databases' shared buffers, DPDK/SPDK, VM guest RAM | General-purpose servers, JVMs, phones |

The basics (sysfs paths, `MAP_HUGETLB`, `MADV_HUGEPAGE`) are also summarized in [[Virtual Memory and Paging]]; this section goes into the machinery.

#### **hugetlbfs: Reserved Pools**

The admin sets the pool with `vm.nr_hugepages` (default size) or per size under `/sys/kernel/mm/hugepages/hugepages-<size>kB/`, or at boot with `hugepagesz=1G hugepages=16`. Boot time is the reliable way to get 1 GiB pages, before memory fragments ([hugetlbpage docs](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)). Pages are **reserved at `mmap()` time**, so a mapping that succeeds will not fail at fault time for lack of huge pages; `nr_overcommit_hugepages` lets the pool grow on demand beyond the persistent size.

```c
#include <sys/mman.h>
/* 1 GiB of anonymous memory backed by 2 MiB hugetlb pages (default size). */
void *p = mmap(NULL, 1UL << 30, PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB, -1, 0);
if (p == MAP_FAILED) { /* pool too small: no fallback, unlike THP */ }
```

*In plain words: the call either gets 512 pages from the pool or fails at once. Add `MAP_HUGE_1GB` to the flags to ask for 1 GiB pages instead.*

**HugeTLB vmemmap optimization (HVO).** A 2 MiB page still has 512 `struct page`s (32 KiB of metadata), but only the first few carry unique data; the rest are identical tails. HVO remaps the tail metadata to one shared page and frees the rest ([vmemmap_dedup](https://docs.kernel.org/7.3/mm/vmemmap_dedup.html)):

| Huge page | Metadata | Freed by HVO |
|---|---|---|
| 2 MiB | 8 pages (32 KiB) | 7 pages (28 KiB) |
| 1 GiB | 4,096 pages (16 MiB) | 4,095 pages (16 MiB − 4 KiB) |

*Worked example: a VM host with 100 × 1 GiB pages for guest RAM gets back $100 \times (16\,\text{MiB} - 4\,\text{KiB}) \approx 1.56\,\text{GiB}$ of metadata.*

#### **Transparent Huge Pages: Fault, Collapse, Split**

```mermaid
flowchart TD
    F["Anonymous page fault"] --> E{"THP allowed for this VMA?<br/>(sysfs mode, MADV_HUGEPAGE,<br/>prctl, alignment)"}
    E -- no --> S["Map one 4 KiB page"]
    E -- yes --> O["Try the largest enabled order<br/>that fits and is aligned"]
    O --> A{"Free block of that order?"}
    A -- yes --> M["Zero it, map with one PMD<br/>(or a run of PTEs for mTHP)"]
    A -- no --> D{"defrag says stall?"}
    D -- yes --> C["Direct reclaim / compaction,<br/>then retry"] --> A
    D -- no --> N["Try next smaller order"] --> A
    N -. "all orders failed" .-> S
    S -.-> K["khugepaged scans later<br/>and may collapse the range"]
```

**Modes** ([transhuge docs, 7.2](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html)):

| Knob | Values | Effect |
|---|---|---|
| `transparent_hugepage/enabled` | `always`, `madvise`, `never` | Which VMAs get THP at fault |
| `transparent_hugepage/defrag` | `always`, `defer`, `defer+madvise`, `madvise` (default), `never` | Whether a failed fault stalls for reclaim/compaction or wakes background threads instead |
| `khugepaged/max_ptes_none` | 0 to 511 | How many empty slots a collapse may fill with zeroes |
| `khugepaged/max_ptes_swap`, `max_ptes_shared` | counts | How many swapped-out or shared pages a collapse may pull in |
| `shrink_underused` | 0 or 1 | Split partly-zero THPs under memory pressure |
| `use_zero_page` | 0 or 1 | Map the huge zero page on read faults |
| `prctl(PR_SET_THP_DISABLE, ...)` | off, or except-advised | Per-process opt-out, inherited across `fork()` and `execve()` |

**Collapse.** `khugepaged` walks address spaces in the background. For each aligned 2 MiB range it counts present, empty, swapped and shared PTEs; if they are within the `max_ptes_*` limits it allocates a fresh huge page, copies the small pages in, and replaces 512 PTEs with one PMD. `MADV_COLLAPSE` does the same synchronously for a range, regardless of sysfs settings (but not for `MADV_NOHUGEPAGE` ranges), which is how JVMs and allocators ask for huge pages on hot memory they already populated.

**Split.** A huge page has to break when an operation covers only part of it: `munmap()` or `mprotect()` of half the range, a partial `madvise(MADV_DONTNEED)`, swap without PMD swap support, or migration to a node without a free huge page. Splitting the **mapping** (PMD to 512 PTEs) is cheap and keeps the folio; splitting the **folio** frees its parts individually. Partly unmapped folios go on a **deferred split queue** and are split later by a shrinker, so `munmap()` stays fast.

**The underused-THP shrinker.** Meta runs production with `madvise` because `always` put huge pages into sparse memory and caused early OOM kills (see [[OOM Handling and Pressure Stall Information]]). Usama Arif's change adds every new THP to that queue; under reclaim, a THP whose zero-filled subpages exceed `max_ptes_none` is split and its zero pages remapped to the shared zero page ([cover letter](https://lkml.rescloud.iu.edu/2408.3/08646.html)). With `max_ptes_none = 409`, a THP is split once more than $409/512 \approx 80\%$ of it is zeroes:

| Meta CPU-bound workload, 2 hours | Throughput vs `madvise` | Memory |
|---|---|---|
| `madvise` | baseline | 54.6 GB |
| `always` | +1.8% | 58.8 GB (+7.7%) |
| `always` + shrinker | +1.7% | 55.9 GB (+2.4%) |

*In plain words: almost all of the speed of `always`, for a third of its memory cost.*

```mermaid
stateDiagram-v2
    [*] --> SmallPages: fault, no THP
    [*] --> PMDMapped: fault gets huge page
    SmallPages --> PMDMapped: khugepaged or MADV_COLLAPSE
    PMDMapped --> PTEMapped: partial mprotect, munmap, split of mapping
    PTEMapped --> DeferredQueue: partly unmapped or underused
    PMDMapped --> DeferredQueue: underused (shrinker on)
    DeferredQueue --> SmallPages: shrinker splits under pressure
    PTEMapped --> PMDMapped: collapse again
    PMDMapped --> [*]: freed
```

#### **Multi-Size THP**

mTHP extends THP to every power-of-two order between 4 KiB and the PMD size for anonymous memory (and shmem). Each size has its own directory, `hugepages-<size>kB/`, with `enabled` (`always`, `madvise`, `never`, `inherit`) and `shmem_enabled`. The PMD size defaults to `inherit`; all others default to `never`, so mTHP is opt-in. When several sizes are on, the fault path tries the largest that fits and falls back step by step. A boot parameter sets it all at once ([transhuge docs](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html)):

```text
thp_anon=16K-64K:always;128K,512K:inherit;256K:madvise;1M-2M:never
```

*In plain words: use 16, 32 and 64 KiB folios everywhere, follow the global setting for 128 and 512 KiB, use 256 KiB only where advised, and never 1 to 2 MiB.*

mTHPs are still mapped with ordinary PTEs. The TLB gain comes from hardware that merges aligned, contiguous PTEs (arm64's contiguous bit, RISC-V Svnapot, AMD's coalescing; see [[Virtual Memory and Paging]]). Even without merging there is a software gain: one folio, one LRU entry, one reference count and one fault per 64 KiB instead of 16. Per-size counters under `hugepages-<size>kB/stats/` (`anon_fault_alloc`, `anon_fault_fallback`, `swpout`, `split`...) show whether the sizes you enabled are actually being allocated.

#### **Folios: One Name for a Group of Pages**

Before folios, a function given a `struct page *` couldn't know whether it held a base page, the head of a compound page or a tail, so it called `compound_head()` defensively, and many paths simply assumed 4 KiB. A **folio** is a type with the same layout as `struct page` that is guaranteed to be either a single page or a head page (the "Ottawa interpretation"); the longer-term "New York interpretation" makes it a separate descriptor for user memory so that `struct page` can shrink ([Oracle](https://blogs.oracle.com/linux/intro-to-folios)).

```c
/* Kernel style: work on the whole folio, not one 4 KiB piece of it. */
struct folio *folio = page_folio(page);   /* from any page to its folio  */
long n     = folio_nr_pages(folio);       /* 1, 4, 16, 512 ...           */
size_t len = folio_size(folio);           /* bytes: PAGE_SIZE << order   */
unsigned order = folio_order(folio);
folio_lock(folio);                        /* one lock for the whole unit */
folio_mark_dirty(folio);                  /* one dirty bit, one writeback */
folio_unlock(folio);
```

*In plain words: once code takes a folio, the type system says "this is the whole thing", so locking, dirtying, LRU aging and I/O all happen once per folio. An early, untuned conversion already built the kernel about 7% faster.*

**Large folios in the page cache.** The page cache stores folios in an XArray indexed by file offset, and readahead allocates large folios when the file system supports them. That gives bigger I/O, fewer objects and, since 6.12, a **minimum folio order** so XFS can use blocks larger than the page size (8 to 64 KiB tested), aimed at QLC SSDs with large internal units and atomic writes above 4 KiB ([6.12 pull](https://lkml.iu.edu/hypermail/linux/kernel/2409.2/03398.html)). ext4 gained large folios for regular files in 2025: in Zhang Yi's fio runs, 1 MiB buffered writes went from 2,143 to 3,901 MB/s and 64 KiB reads of holes from 3,043 to 4,767 MB/s, with small 4 KiB cases flat ([cover letter](https://lkml.rescloud.iu.edu/2505.2/02875.html)). See [[File Systems]] and [[Page Cache and Memory Reclaim]].

**Non-uniform split.** Splitting an order-9 folio uniformly makes 512 order-0 folios. Zi Yan's buddy-style split halves the folio repeatedly, keeping only the half with the target page small ([v10](https://lkml.iu.edu/hypermail/linux/kernel/2503.0/11440.html)):

$$
\text{folios after split from order } n \text{ to } m = n - m + 1 \quad\text{instead of}\quad 2^{\,n-m}
$$

*Worked example: punching out one 4 KiB page from a 2 MiB file folio ($n = 9$, $m = 0$) leaves 10 folios (orders 0, 0, 1, 2 ... 8) instead of 512, and needs one XArray node instead of eight.*

#### **Keeping Memory Contiguous**

A huge page is only possible if 512 (or 262,144) adjacent frames are free at once. Linux keeps that possible with three tools (covered in depth, with fallback rules, the fragmentation score and current work, in [[Memory Compaction and Anti-Fragmentation]]):

1. **Grouping by mobility.** Each pageblock (2 MiB on x86) is tagged movable, reclaimable or unmovable, and allocations of one type are steered to blocks of that type, so a stray kernel allocation doesn't pin a block full of user pages ([Gorman, v30](https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html)).
2. **Compaction.** `kcompactd` (background) or direct compaction (in the faulting thread, which is where THP latency spikes come from) migrates movable pages to free whole blocks ([compaction v8](https://lkml.rescloud.iu.edu/1004.2/01235.html)).
3. **Reserved movable regions.** `ZONE_MOVABLE` and CMA set aside memory that only movable pages may use. Rik van Riel's plan for 1 GiB THPs is to reserve half or more of memory for movable allocations with CMA balancing so 1 GiB blocks can be built at run time ([LKML, Feb 2026](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/00442.html)).

## ***Where It Is Now***
---
*As of December 2026, Linux builds small and medium huge pages automatically, is close to keeping 2 MiB pages intact through swap, and is still arguing about how 1 GiB transparent pages should work. Phones are standardizing on 16 to 64 KiB units.*

**Mainline, 2026:**
- **Linux 7.2** (summer 2026): **khugepaged can collapse to mTHP sizes**, not just 2 MiB. It records which PTEs in a PMD range are present and picks the best sizes; `max_ptes_none` is limited to 0 or 511 for mTHP to stop "creep" toward ever larger sizes; file and shmem collapse stay PMD-only ([LWN](https://lwn.net/Articles/1077208/), [7.2 docs](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html)). `MADV_COLLAPSE` still only builds PMD-sized pages.
- **Linux 7.3** (released Oct 2026): kexec handover (see [[Live Patching, kexec and Crash Dumps]]) now allocates boot-time huge pages outside its scratch area, a prerequisite for keeping 1 GiB HugeTLB pages across a live kernel update; actual HugeTLB preservation is not there yet ([LWN, Aug 31](https://lwn.net/Articles/1089791/)).
- **Linux 7.4** (merged Oct 2026, release candidates now): DAMON gains access monitoring for HugeTLB memory and an **auto-tuned huge-page collapse** mechanism, plus more page-to-folio conversions in swap I/O ([Phoronix, Oct 24](https://phoronix.com/news/Linux-7.4-MM)). ext4 adds an opt-in `buffered_iomap` mount option, moving its buffered I/O onto the iomap path the large-folio file systems share ([Phoronix, Oct 26](https://phoronix.com/news/Linux-7.4-EXT4)).

**In review:**

| Work | State, Dec 2026 | Source |
|---|---|---|
| **PMD-level swap entries** (Usama Arif) | v5 (Jul 22 2026) in `mm-new`: a PMD-mapped THP is swapped out as one entry and swapped back in as a PMD, without waiting for khugepaged; zswap still stores it as 512 small entries. Not yet in a release as far as this run could see. | [LWN patch posting](https://lwn.net/Articles/1084406/) |
| **1 GiB THP** (Usama Arif, RFC Feb 2026) | At LSFMM+BPF (May 2026) khugepaged creation was rejected; allocation at mmap time and maybe `MADV_COLLAPSE` are preferred. David Hildenbrand suggested shmem-only first; migration and the split strategy are unresolved; Wilcox (in comments): the MM still assumes folios no larger than a PMD. | [LWN, May 12](https://lwn.net/Articles/1071716/), [LKML](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/00442.html) |
| **Mapcount removal and memdescs** | Experimental `NO_PAGE_MAPCOUNT` since 6.15; memdescs (8-byte `struct page`) still "a distant goal". Covered, with sources, in [[Virtual Memory and Paging]]. | [[Virtual Memory and Paging]] |

**In the field:**
- **Servers:** Meta's numbers make the case for `always` + shrinker over `madvise`; Johannes Weiner reported his employer rolling out 1 GiB pages with gains ([LWN](https://lwn.net/Articles/1071716/)). Hugepage-aware allocation is standard practice at that scale (Temeraire at Google; Meta is adding a hugepage allocator to jemalloc); see [[Memory Allocators]].
- **Latency-sensitive stores** still often run THP `never` or `madvise` (Redis's guide recommends `never` because of fork amplification) ([Redis](https://redis.antirez.com/production/kernel-tuning.html)).
- **Android:** OPPO shipped contiguous-PTE mTHP on millions of phones (LPC 2024); at LPC 2026 (Oct 5, Prague) Xiaomi presented 16 KiB large folios for both the page cache and anonymous memory, with an F2FS large-folio RFC and lightweight compaction for 16 KiB blocks ([LPC 2024](https://lpc.events/event/18/contributions/1705/), [LPC 2026](https://lpc.events/event/20/contributions/2593/)).
- **Kernel bypass and VMs** keep using hugetlbfs: DPDK/SPDK buffer pools ([[Kernel Bypass Networking]], [[NVMe and User-Space Storage]]) and guest RAM, where HVO and 1 GiB pages pay most.

**A practical starting point, late 2026:**

| Workload | Suggested setting | Why |
|---|---|---|
| General server, JVM | `enabled=always` or `madvise` + `shrink_underused=1`, `defrag=defer+madvise` | Most of the TLB win, bounded bloat, no fault-time stalls for un-advised memory |
| fork-heavy in-memory store | `madvise` or `never`; or `PR_SET_THP_DISABLE` for that process | Avoids 2 MiB copy-on-write during snapshots |
| arm64 or phone | mTHP 16 to 64 KiB `always` | Contiguous-PTE TLB merging, smaller waste than 2 MiB |
| Database shared buffers, DPDK, VM RAM | hugetlbfs, reserved at boot, 1 GiB where possible | Guaranteed, no compaction, HVO saves metadata |

## ***Trade-offs & Open Problems***
---
*Every size choice trades TLB reach and per-page overhead against waste, contiguity and the cost of partial operations. The open problems are mostly about making large units first-class all the way through swap, migration and splitting.*

| Choice | Gains | Costs |
|---|---|---|
| 4 KiB only | Least waste, cheapest COW and reclaim | TLB misses, per-page overhead, 1.6% metadata |
| mTHP (16 to 64 KiB) | Fewer faults and LRU entries; TLB merge on arm64/RISC-V | Partial `madvise`, COW and swap force splits; benefit varies by CPU |
| 2 MiB THP | Big TLB reach, shorter walks | Bloat, compaction stalls, fork amplification |
| 1 GiB pages | Reach for terabyte machines and VMs | Hard to allocate after boot; no good split or migration story for THP |
| hugetlbfs | Guaranteed and predictable | Static pool, idle memory, admin work, no swap |
| Large page-cache folios | Bigger I/O, fewer objects, block size above page size | Coarser eviction: one hot 4 KiB keeps the whole folio resident |

**Open problems:**
- **Who gets the scarce big blocks?** Hildenbrand calls 1 GiB pages a scarce resource that must stay intact; Weiner wants to hand them out widely and fix misuse later ([LWN](https://lwn.net/Articles/1071716/)). The same policy question Ingens raised in 2016 for 2 MiB.
- **Folios bigger than a PMD.** 1 GiB THP, efficient logarithmic splits and memdescs all need MM code that stops assuming PMD is the largest unit.
- **Swap and compression for large folios.** PMD swap entries are in review; native large-folio zswap is a follow-up ([LWN](https://lwn.net/Articles/1084406/)).
- **Policy without hints.** khugepaged, the shrinker and DAMON each guess hotness differently; auto-tuning (7.4) is the newest attempt to make the kernel pick sizes from access data instead of `madvise()`.
- **Fragmentation over long uptimes.** Pageblock steering leaks; how much memory to wall off as movable (CMA, `ZONE_MOVABLE`) is a guess per workload.

## ***Resources***
---
*Start with the kernel's THP and HugeTLB admin guides for the knobs, Navarro 2002 for the design ideas, the Oracle folio intro for why folios exist, and LWN's LSFMM coverage for where it is going.*

**Kernel documentation**
- [Transparent Hugepage Support (7.2)](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html): modes, defrag, khugepaged, mTHP, shrinker, stats.
- [HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html): pools, reservations, boot parameters.
- [A vmemmap diet for HugeTLB and Device DAX](https://docs.kernel.org/7.3/mm/vmemmap_dedup.html): HVO.

**Papers**
- [Practical, transparent operating system support for superpages](https://www.usenix.org/legacy/events/osdi02/tech/full_papers/navarro/navarro_html/index.html): Navarro, Iyer, Druschel, Cox, OSDI 2002.
- [Coordinated and Efficient Huge Page Management with Ingens](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/kwon): Kwon et al., OSDI 2016.
- [Beyond malloc efficiency to fleet efficiency](https://www.usenix.org/conference/osdi21/presentation/hunter): Hunter et al. (Temeraire), OSDI 2021.

**History (mailing lists and LWN)**
- [hugetlb page patch](https://lkml.iu.edu/hypermail/linux/kernel/0208.1/0483.html) (Rohit Seth, Aug 2002) and [hugetlbfs-2.5.40](https://lwn.net/Articles/12159) (William Lee Irwin III, Oct 2002).
- [Grouping pages by mobility v28](https://lwn.net/Articles/224254) and [v30](https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html) (Mel Gorman, 2007); [Memory Compaction v8](https://lkml.rescloud.iu.edu/1004.2/01235.html) (2010).
- [Transparent huge pages in 2.6.38](https://lwn.net/Articles/422857/) (LWN, Jan 2011) and [Folios merged for 5.16](https://lwn.net/Articles/874684) (LWN, Nov 2021).
- [Intro to folios](https://blogs.oracle.com/linux/intro-to-folios) (Oracle Linux blog).

**Recent series and talks**
- [Split underused THPs v5](https://lkml.rescloud.iu.edu/2408.3/08646.html) (Usama Arif, Aug 2024).
- [vfs blocksize pull for 6.12](https://lkml.iu.edu/hypermail/linux/kernel/2409.2/03398.html) (Christian Brauner, Sep 2024).
- [Buddy-allocator-like folio split v10](https://lkml.iu.edu/hypermail/linux/kernel/2503.0/11440.html) (Zi Yan, Mar 2025).
- [ext4: enable large folio for regular files](https://lkml.rescloud.iu.edu/2505.2/02875.html) (Zhang Yi, May 2025).
- [PUD (1GB) THP RFC thread](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/00442.html) (Feb 2026) and [Scaling transparent huge pages to 1GB](https://lwn.net/Articles/1071716/) (LWN, May 2026).
- [Automatic mTHP creation in 7.2](https://lwn.net/Articles/1077208/) (LWN, Jun 2026), [PMD-level swap entries v5](https://lwn.net/Articles/1084406/) (Jul 2026), [The rest of the 7.3 merge window](https://lwn.net/Articles/1089791/) (LWN, Aug 2026).
- [Linux 7.4 MM merge](https://phoronix.com/news/Linux-7.4-MM) and [ext4 buffered iomap](https://phoronix.com/news/Linux-7.4-EXT4) (Phoronix, Oct 2026).
- [Product practices of large folios on millions of OPPO Android phones](https://lpc.events/event/18/contributions/1705/) (LPC 2024) and [16KB page cache and mTHP on Android](https://lpc.events/event/20/contributions/2593/) (LPC 2026).
- [Linux kernel tuning for Redis](https://redis.antirez.com/production/kernel-tuning.html): why fork-heavy stores turn THP off.

## ***Related Notes***
---
*Huge pages sit between the page tables, the physical allocator and the page cache; these notes cover each side.*

- [[Virtual Memory and Paging]]: page-table levels, TLBs, contiguous PTEs per architecture, memdescs and 64 KiB base pages.
- [[Memory Allocators]]: the buddy allocator, external fragmentation, and hugepage-aware user-space allocators.
- [[Memory Compaction and Anti-Fragmentation]]: pageblock migratetypes, kcompactd, proactive compaction, defrag_mode, ZONE_MOVABLE and CMA.
- [[Page Cache and Memory Reclaim]]: large folios in the page cache, LRU aging and swap.
- [[File Systems]]: which file systems support large folios and block sizes above the page size.
- [[NUMA]]: huge pages per node and NUMA balancing migrations.
- [[CXL and Memory Tiering]]: the cost of migrating or splitting huge folios between tiers.
- [[Virtualization and Hypervisors]]: nested paging, where huge pages matter most.
- [[Kernel Bypass Networking]]: hugetlbfs-backed packet buffer pools.
- [[NVMe and User-Space Storage]]: pinned, hugepage-backed DMA buffers.
- [[Processes and Threads]]: `fork()` and copy-on-write, where huge pages amplify copies.
- [[OOM Handling and Pressure Stall Information]]: OOM kills and memory pressure that THP bloat can cause.
- [[Live Patching, kexec and Crash Dumps]]: kexec handover and live update, which must preserve HugeTLB guest memory.
- [[Swap, zswap and zram]]: mTHP swap-out and swap-in, PMD swap entries and large folios in zswap.
