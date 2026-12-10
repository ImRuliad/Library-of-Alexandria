---
tags:
  - operating-systems
  - memory-and-storage
  - memory-management
  - compaction
  - fragmentation
  - page-allocator
  - linux-kernel
status: complete
sources:
  - https://lwn.net/Articles/224254
  - https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html
  - https://lwn.net/Articles/378452/
  - https://lkml.rescloud.iu.edu/1004.2/01235.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1205.2/03390.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1602.1/00299.html
  - https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf
  - https://lkml.iu.edu/hypermail/linux/kernel/1810.3/05152.html
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2006.2/01510.html
  - https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/
  - https://www.pdl.cmu.edu/ftp/associated/KZhao-Contiguitas.pdf
  - https://lkml.iu.edu/hypermail/linux/kernel/2403.2/04203.html
  - https://lkml.indiana.edu/2503.1/08043.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2503.1/08046.html
  - https://lwn.net/Articles/1014220/
  - https://lkml.rescloud.iu.edu/2506.0/01887.html
  - https://patchew.org/linux/20250915195153.462039-1-fvdl@google.com
  - https://lkml.iu.edu/2604.0/05978.html
  - https://ratatoskr.run/lkml/2026/04/3539393/t
  - https://lkml.iu.edu/2605.2/08694.html
  - https://lkml.iu.edu/2605.2/13327.html
  - https://lkml.iu.edu/2605.3/04860.html
  - https://ratatoskr.run/lkml/2026/08/17456761/t
  - https://ratatoskr.run/linux-mm/2026/09/17493769/t
  - https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html
  - https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html
  - https://lwn.net/Articles/1071716/
created: 2026-12-09
updated: 2026-12-09
---

# Memory Compaction and Anti-Fragmentation

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Pageblocks and Migratetypes|Pageblocks and Migratetypes]]
    - [[#Fallback and Stealing|Fallback and Stealing]]
    - [[#Compaction: Two Scanners|Compaction: Two Scanners]]
    - [[#Who Runs Compaction, and When|Who Runs Compaction, and When]]
    - [[#Measuring Fragmentation|Measuring Fragmentation]]
    - [[#Walled-Off Memory: ZONE_MOVABLE and CMA|Walled-Off Memory: ZONE_MOVABLE and CMA]]
    - [[#Watching It on a Live System|Watching It on a Live System]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Huge pages, DMA buffers and large folios all need long runs of physically adjacent free memory, and a long-running system naturally breaks free memory into scattered 4 KiB holes. Linux fights this in two ways: it sorts allocations by whether they can move (anti-fragmentation), and it moves the movable ones to glue holes back together (compaction).*

- **Anti-fragmentation (2007):** memory is cut into **pageblocks** (2 MiB on x86) tagged with a **migratetype**: movable (user pages), reclaimable (caches) or unmovable (kernel objects). Each type allocates from its own blocks, so one stray kernel page doesn't spoil a block full of user pages.
- **Compaction (2010):** two scanners walk a zone from opposite ends. One collects movable pages from the bottom, the other collects free pages from the top, and pages are migrated upward until the scanners meet, leaving free blocks at the bottom.
- **Who compacts:** the allocating thread (direct compaction, the source of THP latency spikes), **kcompactd** per node in the background (2016), and **proactive compaction** that keeps a fragmentation score under a target (2020, `vm.compaction_proactiveness`).
- **Walls:** `ZONE_MOVABLE` and **CMA** reserve memory that only movable pages may use, which guarantees it can be emptied, at the price of memory the kernel itself can never use.
- **The weak spot:** when a type's own blocks run out, the allocator "falls back" into another type's block. Every fallback mixes a block, and mixed blocks pile up for good. Meta found 23% of sampled servers had no free 2 MiB region at all ([Contiguitas](https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/)).
- **Now (Dec 2026):** `vm.defrag_mode` (2025) makes the allocator reclaim and compact before mixing blocks and is in production at Meta; RFCs for 1 GiB "superpageblocks", a per-CPU pageblock allocator, CMA balancing and mTHP-aware compaction are in review, and arm64's 512 MiB pageblocks with 64 KiB pages are a live argument.

## ***The Problem***
---
*Free memory is useless for a large allocation if it is scattered. After hours of uptime, a server can have gigabytes free and still fail to find one aligned 2 MiB run, because a single unmovable page anywhere in a block ruins the whole block.*

The buddy allocator ([[Memory Allocators]]) hands out blocks of $2^n$ pages. Small requests split big blocks; freed blocks merge only when their buddy is also free. Long-lived small allocations sitting in the middle of otherwise free regions stop merges forever. This is **external fragmentation**: enough free memory in total, none of it in one piece.

Who needs one piece:

| Consumer | Size | Why contiguity is required |
|---|---|---|
| Transparent huge pages ([[Huge Pages and Folios]]) | 2 MiB, 1 GiB | One page-table entry maps one physical run |
| mTHP and large page-cache folios | 16 KiB to 2 MiB | A folio is physically contiguous |
| Devices without an IOMMU, cameras, video decoders ([[Device Drivers and the Driver Model]]) | up to hundreds of MiB | DMA engines want one physical buffer |
| Kernel stacks, network buffers, slab caches with high orders ([[Linux Networking Stack]]) | 8 to 64 KiB | Allocated with `kmalloc` / page orders above 0 |
| Memory hot-unplug, CXL capacity ([[CXL and Memory Tiering]]) | whole memory blocks | A block can go offline only once it is empty |

**One unmovable page is enough to lose a block.** A 2 MiB block is 512 frames. If unmovable pages land one per block, only $1/512 \approx 0.19\%$ of memory needs to be unmovable to poison every block, which Panwar et al. call "fragmentation via pollution" ([Illuminator, ASPLOS 2018](https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf)).

**How bad it gets in production.** Meta sampled its fleet and found ([Contiguitas](https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/)):

| Contiguous region needed | Servers that could not provide it |
|---|---|
| 2 MiB | 23% |
| 32 MiB | about 60% |
| 1 GiB (allocated at run time) | over 90% |

The unmovable culprits were networking buffers, file system metadata and page tables.

**Moving pages is not free either.** Migrating one 4 KiB page costs around 5 µs in Illuminator's measurements. Compacting a block that holds one unmovable page still migrates its other 511 pages for nothing, about 2.5 ms of wasted work per failed huge page ([Illuminator](https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf)). Done in the faulting thread, that becomes the tail-latency spike databases complain about.

## ***Foundations***
---
*Three ideas carry the whole topic: an allocation's mobility is decided by its GFP flags, the kernel can only move a page it can find and remap through page tables, and physical memory is managed in zones and pageblocks.*

**What makes a page movable.** A user page is reached through page tables ([[Virtual Memory and Paging]]), so the kernel can copy it elsewhere and fix the page-table entries via the reverse map. Most kernel memory is reached by raw pointers (a `struct inode *`, a slab object, a page table itself), and nobody can find all the pointers to update them. Those pages are unmovable for life. Caches like dentries and inodes are **reclaimable**: they can't move, but the shrinkers can free them.

The caller declares this up front through GFP flags, and the allocator turns the flags into a migratetype:

```c
/* include/linux/gfp.h (simplified) */
static inline int gfp_migratetype(const gfp_t gfp_flags)
{
	if (gfp_flags & __GFP_MOVABLE)      /* e.g. GFP_HIGHUSER_MOVABLE for user pages */
		return MIGRATE_MOVABLE;
	if (gfp_flags & __GFP_RECLAIMABLE)  /* e.g. slab caches made with SLAB_RECLAIM_ACCOUNT */
		return MIGRATE_RECLAIMABLE;
	return MIGRATE_UNMOVABLE;           /* plain GFP_KERNEL */
}
```

*In plain words: a user page fault asks for "movable", a dentry cache asks for "reclaimable", and everything else the kernel allocates is assumed to be stuck where it lands.*

**Key terms.**

| Term | Meaning |
|---|---|
| **Zone** | A range of physical memory with its own free lists: `ZONE_DMA`, `ZONE_DMA32`, `ZONE_NORMAL`, `ZONE_MOVABLE` ... |
| **Order** | Block size as a power of two: order 9 is 512 pages (2 MiB with 4 KiB pages) |
| **Pageblock** | An aligned chunk of `pageblock_order` pages (order 9, 2 MiB, on x86-64 with 4 KiB pages) that carries one migratetype tag |
| **Migratetype** | Movable, reclaimable, unmovable, plus special types (highatomic, CMA, isolate) |
| **Fallback / steal** | Taking pages from a block of another type when your own type has none; stealing retags the whole block |
| **Mixed (polluted) block** | A pageblock holding pages of more than one mobility class |
| **Watermarks** | Per-zone free-page levels (min, low, high) that wake kswapd or force reclaim ([[Page Cache and Memory Reclaim]]) |
| **Compaction** | Migrating movable pages to create free high-order blocks |
| **Direct compaction** | Compaction done synchronously by the thread whose allocation failed |
| **kcompactd** | Per-node kernel thread that compacts in the background |

## ***How We Got Here***
---
*Linux first tried to reclaim its way to contiguity, then sorted pages by mobility, then learned to move them. Each later step (background threads, watermark boosts, proactive compaction, defrag mode) attacks the same leak: allocations of one type landing in blocks of another.*

```mermaid
timeline
    title Compaction and anti-fragmentation in Linux
    2007 : Grouping pages by mobility, ZONE_MOVABLE (Gorman)
    2010 : Memory compaction (Gorman)
    2012 : CMA for device buffers (Samsung, 3.5)
    2016 : kcompactd background compaction (Babka, 4.6)
    2018 : Illuminator (ASPLOS) : Watermark boosting (Gorman)
    2020 : Proactive compaction (Gupta, 5.9)
    2023 : Contiguitas (ISCA, Meta and CMU)
    2024 : Freelist migratetype hygiene (Weiner)
    2025 : vm.defrag_mode (Weiner) : CMA balancing RFC (Google)
    2026 : PCP buddy RFC : 1 GiB superpageblock RFCs (van Riel) : mTHP-aware compaction RFC
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| 2007 | **Grouping pages by mobility** (Mel Gorman): separate free lists per migratetype inside pageblocks. On ppc64, memory usable for huge pages went from 1% to 40%. `ZONE_MOVABLE` arrived in the same period as a hard wall for movable-only memory. | The first defense: keep the types apart so most blocks stay "clean". | [v28](https://lwn.net/Articles/224254), [v30](https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html) |
| 2010 | **Memory compaction** (Gorman): migrate scanner from the bottom, free scanner from the top, triggered by `/proc/sys/vm/compact_memory` or a failed high-order allocation. In the v4 stress test, x86-64 high-order success went from 93% to 99% and ppc64 from 59% to 76%, with far less reclaim. | Replaced "lumpy reclaim" (throwing pages away to make holes) with moving them. | [LWN](https://lwn.net/Articles/378452/), [v8](https://lkml.rescloud.iu.edu/1004.2/01235.html) |
| 2012 | **Contiguous Memory Allocator** (Marek Szyprowski, Michal Nazarewicz, Samsung) merged for 3.5: a boot-time region movable pages may borrow, emptied by migration when a driver needs a big buffer. | Phones could drop dedicated camera and video carve-outs. | [3.5 pull](https://lkml.iu.edu/hypermail/linux/kernel/1205.2/03390.html) |
| 2016 | **kcompactd** (Vlastimil Babka): per-node background compaction threads, woken from the allocation slow path after kswapd, replacing compaction inside kswapd, whose logic the author called "complex, fragile". | Moves compaction work off allocating threads. | [patch v2](https://lkml.iu.edu/hypermail/linux/kernel/1602.1/00299.html) |
| 2018 | **Illuminator** (Panwar, Prasad, Gopinath): track mixed blocks explicitly and skip them during compaction. Mixed blocks in a kernel build fell from 664 to 34; compaction cost fell 10 to 99%; MySQL max latency about 30x lower. | Showed that unmovable "pollution", not compaction speed, is the root cause. | [ASPLOS 2018](https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf) |
| 2018 | **Fragmentation avoidance improvements** (Gorman): on a fallback event, temporarily **boost the watermarks** so kswapd reclaims a little and wakes kcompactd. Patches 1 to 3 cut fragmentation-causing events by 94 to 97%. | Turns each mixing event into a trigger to clean up. | [cover letter](https://lkml.iu.edu/hypermail/linux/kernel/1810.3/05152.html) |
| 2020 | **Proactive compaction** (Nitin Gupta, NVIDIA): kcompactd keeps a per-node fragmentation score below a target. A 700 GiB Java heap with THP pre-touch went from 27 min 38 s to 3 min 20 s. | Compaction before anyone asks, not after an allocation fails. | [v8](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2006.2/01510.html) |
| 2023 | **Contiguitas** (Kaiyang Zhao et al., CMU and Meta, ISCA 2023): confine unmovable pages to a resizable region and add cache-level hardware to migrate even pinned pages. 2 to 9% gains on partly fragmented servers, 7 to 18% on fully fragmented ones. | Fleet data showing how much contiguity production servers actually lose. | [blog](https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/), [paper](https://www.pdl.cmu.edu/ftp/associated/KZhao-Contiguitas.pdf) |
| 2024 | **Freelist migratetype hygiene** (Johannes Weiner, Meta): fix the places where an allocation silently got the wrong type. Type mismatches went from 181,009 to 0 and the THP fault failure rate from 54.5% to 39.2% in his test. | Anti-fragmentation only works if the bookkeeping is exact. | [v4](https://lkml.iu.edu/hypermail/linux/kernel/2403.2/04203.html) |
| 2025 | **`vm.defrag_mode`** (Weiner): reclaim and compact before falling back to another type's block. THP fault fallbacks down 75%, allocation latency roughly halved. | The first mode that stops mixing instead of cleaning up after it. | [series](https://lkml.indiana.edu/2503.1/08043.html), [LWN](https://lwn.net/Articles/1014220/) |
| 2026 | 1 GiB superpageblocks, PCP buddy, CMA balancing, mTHP-aware compaction, arm64 pageblock size | See [[#Where It Is Now\|Where It Is Now]]. | below |

## ***How It Works***
---
*The allocator steers each allocation to a block of its own type and only reluctantly mixes types. Compaction then migrates movable pages to rebuild free blocks, run by the allocating thread, by kcompactd, or proactively against a fragmentation score. Reserved regions (ZONE_MOVABLE, CMA) trade usable memory for a guarantee.*

#### **Pageblocks and Migratetypes**

Every zone is divided into pageblocks, and each pageblock carries a few bits of type in a bitmap (not in `struct page`). Free pages sit on per-order, per-type lists: `zone->free_area[order].free_list[migratetype]`.

| Migratetype | Who uses it | Notes |
|---|---|---|
| `MIGRATE_UNMOVABLE` | Most kernel allocations, page tables, `GFP_KERNEL` slab | Can never move |
| `MIGRATE_MOVABLE` | User pages, page cache | Can be migrated by compaction |
| `MIGRATE_RECLAIMABLE` | Reclaimable slab (dentries, inodes) | Can't move but can be freed by shrinkers |
| `MIGRATE_HIGHATOMIC` | Reserve for high-order atomic allocations (e.g. network drivers in interrupt context) | Small, created on demand (Gorman, 2015) |
| `MIGRATE_CMA` | CMA regions | Movable allocations may borrow; unmovable may not |
| `MIGRATE_ISOLATE` | Blocks being emptied for offlining or `alloc_contig_range()` | Temporarily off limits. A 2025 series (Zi Yan, v8) makes it a separate bit so a block's real type isn't lost when isolation fails ([v8](https://lkml.rescloud.iu.edu/2506.0/01887.html)) |

**Pageblock size follows the huge page size**: order 9 (2 MiB) on x86-64 and on arm64 with 4 KiB pages. On arm64 with 64 KiB base pages the PMD is 512 MiB, so pageblocks are 512 MiB too, which is a problem discussed below ([min_free_kbytes thread](https://ratatoskr.run/linux-mm/2026/09/17493769/t)).

#### **Fallback and Stealing**

When a type's own lists are empty at every order, the allocator falls back to another type's free list, starting from the largest free block it can find (so that it takes as few blocks as possible):

| Wanted | Falls back to, in order |
|---|---|
| Unmovable | Reclaimable, then movable |
| Reclaimable | Unmovable, then movable |
| Movable | Reclaimable, then unmovable |

If the stolen chunk is big (a large share of a pageblock) or the block is mostly free, the allocator **claims the whole block** and retags it to its own type. Otherwise it takes just the pages it needs and leaves a **mixed block**: a movable block with a few unmovable pages in it, now unfit for a huge page until those pages are freed, which for a page table or a long-lived socket buffer may be never.

```mermaid
flowchart TD
    R["Allocation of type T, order n"] --> A{"Free block of type T<br/>at order n or larger?"}
    A -- yes --> OK["Split and return it"]
    A -- no --> DM{"vm.defrag_mode = 1?"}
    DM -- no --> FB["Fall back to another type's block<br/>(steal whole block if large enough)"]
    FB --> MIX["Block may now be mixed:<br/>fragmentation that may never heal"]
    DM -- yes --> RC["Direct reclaim and compaction<br/>first; kswapd and kcompactd<br/>aim for whole free pageblocks"]
    RC --> A2{"Free block of type T now?"}
    A2 -- yes --> OK
    A2 -- no --> LAST["Last-ditch fallback<br/>(avoid OOM)"] --> MIX
```

*In plain words: the default kernel mixes types early to stay fast; `defrag_mode` pays for reclaim and compaction first and mixes only when it must.*

**Watermark boosting** (2018) sits in the default path: each fallback that mixes a block temporarily raises the zone's high watermark, so kswapd reclaims a little and then wakes kcompactd to clean up. `vm.watermark_boost_factor` (default 15,000, i.e. up to 150% of the high watermark) controls it ([vm sysctl docs](https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html)).

#### **Compaction: Two Scanners**

```mermaid
block-beta
    columns 8
    m1["M"] f1["free"] m2["M"] u1["U"] f2["free"] m3["M"] f3["free"] f4["free"]
    space:8
    a1["migrate scanner →<br/>isolates M pages"]:4 a2["← free scanner<br/>collects free pages"]:4
```

Compaction works one zone at a time ([Gorman, LWN 2010](https://lwn.net/Articles/378452/)):

1. The **migrate scanner** starts at the low end of the zone and isolates movable pages, one pageblock-sized window at a time.
2. The **free scanner** starts at the high end and collects free pages to act as targets.
3. Each isolated page is copied to a target and its page-table entries are updated (the same machinery as NUMA migration, see [[NUMA]]).
4. When the scanners meet, the run ends. Ideally the low end is now a run of whole free blocks.

Unmovable pages (`U` above) are skipped, so a block holding one is never freed. Some movable pages can't be moved right now either: pages locked for I/O, under writeback, or **pinned** for DMA with `FOLL_LONGTERM` (RDMA, vfio, io_uring fixed buffers in [[io_uring]]). `vm.compact_unevictable_allowed` decides whether mlocked pages may be moved; it defaults to 0 on PREEMPT_RT so a real-time task never faults on a migrating page ([vm sysctl docs](https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html), [[PREEMPT_RT and Real-Time Linux]]).

Modes: **async** compaction (used first in the fault path) skips pages that would block; **sync-light** waits for some locks but not writeback; **sync** waits for everything. kcompactd uses the synchronous modes (no allocation is waiting on it), and so does `echo 1 > /proc/sys/vm/compact_memory`. To avoid burning CPU on a zone where compaction keeps failing, the kernel **defers** further attempts for that order, backing off exponentially.

#### **Who Runs Compaction, and When**

| Runner | Trigger | Cost lands on |
|---|---|---|
| **Direct compaction** | A high-order allocation fails its watermark check and the GFP flags allow blocking | The allocating thread: the classic THP fault stall. The THP `defrag` setting (`madvise` by default) limits this to regions that asked for it ([[Huge Pages and Folios]]) |
| **kcompactd** (per node) | Woken from the allocation slow path (not while kswapd is still reclaiming; kswapd hands it the order it was working toward) or after a watermark boost | A kernel thread; synchronous compaction |
| **Proactive compaction** | kcompactd checks every 500 ms whether the node's fragmentation score is above a target | Background CPU; skipped while kswapd runs |
| **khugepaged** | Before collapsing a range into a huge page | khugepaged's own allocation |
| **Manual** | `/proc/sys/vm/compact_memory`, `/sys/devices/system/node/nodeN/compact` | Whoever writes the file |
| **`alloc_contig_range()`** | CMA allocation, gigantic hugetlb pages, memory offlining | The caller, who isolates a range and migrates everything out |

**Proactive compaction's score** ([Gupta, v8](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2006.2/01510.html)). For each zone, the share of free memory that is *not* in blocks of the huge page order:

$$
\text{extfrag}(z) = \frac{\text{free}(z) - \text{free in blocks} \ge 2^{9}}{\text{free}(z)} \times 100
$$

The node score is the average of zone scores weighted by each zone's size. With `vm.compaction_proactiveness` $p$ (0 to 100, default 20, 0 disables it):

$$
\text{low} = \max(100 - p,\ 5), \qquad \text{high} = \min(\text{low} + 10,\ 100)
$$

*In plain words: kcompactd starts compacting when more than "high" percent of free memory is in pieces too small for a huge page, and stops once it is down to "low".*

*Worked example:* a node with one zone has 1,000,000 free pages (about 3.8 GiB). At the default $p = 20$, low is 80 and high is 90.
- With 1,500 free order-9 blocks (768,000 pages), the score is $(1{,}000{,}000 - 768{,}000) / 1{,}000{,}000 \times 100 = 23$. Nothing happens.
- After a day of churn only 150 such blocks remain (76,800 pages): score $= 92.3 > 90$, so kcompactd compacts. It stops at 80, which means at least 200,000 free pages in whole blocks, i.e. $\lceil 200{,}000 / 512 \rceil = 391$ free 2 MiB blocks.

Gupta's test on a 1 TiB, 80-thread machine fragmented memory by freeing three quarters of every 2 MiB region. Median huge page allocation latency fell from 21,229 µs to 4 µs, and the 95th percentile from 33,799 µs to 429 µs ([v8](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2006.2/01510.html)).

#### **Measuring Fragmentation**

Before direct compaction runs, the kernel asks: did this allocation fail because memory is fragmented, or because memory is simply short? The **fragmentation index** answers it (computed in `mm/vmstat.c`). For a request of order $n$, with $F$ free pages in $B$ free blocks of any size and none large enough:

$$
\text{index} = 1000 - \left\lfloor \frac{1000 + \left\lfloor \frac{1000\,F}{2^{n}} \right\rfloor}{B} \right\rfloor
$$

*In plain words: if the free memory is spread over many tiny blocks, the index is near 1000 (fragmentation, so compact). If there are few blocks and little memory, it is near 0 (shortage, so reclaim). If a suitable block already exists, the index is -1000.* Compaction is skipped when the index is at or below `vm.extfrag_threshold` (default 500) ([vm sysctl docs](https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html)).

*Worked example, order 9 (512 pages):*
- 200 MiB free ($F = 51{,}200$) in $B = 10{,}000$ small blocks: $\lfloor 1000 \cdot 51{,}200 / 512 \rfloor = 100{,}000$; $(1000 + 100{,}000) / 10{,}000 = 10$; index $= 990$. Plenty of memory, badly scattered: compact.
- 4 MiB free ($F = 1{,}024$) in $B = 4$ blocks of 1 MiB: $1000 \cdot 1{,}024 / 512 = 2{,}000$; $(1000 + 2{,}000) / 4 = 750$; index $= 250$. Too little memory to make 2 MiB even if perfectly packed: reclaim instead.

#### **Walled-Off Memory: ZONE_MOVABLE and CMA**

Sorting by type is best effort. For a guarantee, the kernel can reserve memory that unmovable allocations may never use.

| | `ZONE_MOVABLE` | CMA |
|---|---|---|
| Set up by | `kernelcore=` / `movablecore=` at boot, or onlining hotplugged memory as movable (`movable_node`, `online_movable`) | `cma=` at boot, device tree reserved regions, `hugetlb_cma=` |
| Who may allocate | Movable allocations only | Movable allocations borrow it; the owner reclaims it with `cma_alloc()` |
| Main use | [[Memory Hotplug and virtio-mem\|Memory hot-unplug]], CXL and virtio-mem capacity, more room for THP | Camera, display and codec buffers on phones; 1 GiB hugetlb pages on servers |
| Risk | Kernel runs out of unmovable memory while movable memory is free; the docs say MOVABLE:KERNEL ratios "of up to 3:1 or even 4:1 are fine" | Unmovable allocations starve if CMA is large; `cma_alloc()` fails if a borrowed page is pinned |

Source: [memory hotplug docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html). Pinned pages can't live in `ZONE_MOVABLE`, because pinning would make them unmovable, so long-term pins move the page out first. That is also why balloon drivers ([[Virtualization and Hypervisors]]) and GPU drivers that pin memory ([[Heterogeneous Memory and GPU Drivers]]) care about which zone their pages come from.

**CMA balancing** ([RFC, Sep 2025](https://patchew.org/linux/20250915195153.462039-1-fvdl@google.com)). Frank van der Linden (Google) showed the opposite failure on hosts with big `hugetlb_cma` areas: movable allocations are steered into CMA only once CMA holds more than 50% of a zone's free memory, so after the 1 GiB pool shrinks, CMA sits idle while unmovable allocations run out of room elsewhere and the machine can OOM. The RFC makes the 50% a sysctl (`vm.cma_first_limit`) and migrates movable pages into CMA when hugetlb pages are freed.

#### **Watching It on a Live System**

```sh
cat /proc/buddyinfo                # free blocks per zone and order (0..10)
cat /proc/pagetypeinfo             # the same, split by migratetype; pageblock counts per type
grep -E 'compact|thp_fault' /proc/vmstat
#   compact_stall      direct compaction attempts
#   compact_fail       ... that did not produce the block
#   compact_daemon_wake, compact_daemon_migrate_scanned, ...
#   thp_fault_fallback huge page faults that got small pages instead
cat /sys/kernel/debug/extfrag/extfrag_index   # fragmentation index per order (needs debugfs)
sysctl vm.compaction_proactiveness vm.extfrag_threshold vm.watermark_boost_factor
```

*In plain words: buddyinfo shows whether big blocks exist, pagetypeinfo shows which types own them, and the vmstat counters show how often allocations had to compact or gave up.* A rising `compact_fail` with a steady `thp_fault_fallback` means compaction is working hard on blocks it can't free, usually mixed ones. For deeper digging, the `compaction:` and `kmem:mm_page_alloc_extfrag` tracepoints work with bpftrace ([[Kernel Observability and Tracing]], [[eBPF]]).

## ***Where It Is Now***
---
*As of December 2026, mainline has background and proactive compaction, exact migratetype bookkeeping and an opt-in defrag mode that Meta runs in production. The active work is about the next size up: keeping 1 GiB regions clean at run time, and making compaction and pageblocks fit mTHP sizes and 64 KiB base pages.*

**Mainline:**
- **`vm.defrag_mode`** (Johannes Weiner, merged 2025; in the 6.16 sysctl docs). With `defrag_mode=1`, "the page allocator tries harder to avoid fragmentation and maintain the ability to produce huge pages"; the docs advise turning it on right after boot, since fragmentation already done can be permanent ([vm sysctl docs](https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html)). The full series also has kswapd and kcompactd target whole free pageblocks. In Weiner's kernel-build test with bursts of THP allocations ([cover letter](https://lkml.indiana.edu/2503.1/08043.html)):

| Metric (15 runs) | Before | After |
|---|---|---|
| THP fault fallbacks | 21,911 | 5,412 (-75%) |
| Mean huge page allocation time | 52,739 | 28,904 (-45%) |
| Allocation stalls | 2,371 | 639 (-73%) |
| Pages swapped out | 47,960 | 110,084 (+130%) |

  *The last row is the price: more reclaim and swap to keep blocks clean.* In May 2026 Weiner said the mode is deployed in Meta's production, still "optional for the time being" while over-reclaim bugs are fixed, and that he hopes to make it the default because higher-order requests need guarantees like order-0 pages get from watermarks ([LKML, May 2026](https://lkml.iu.edu/2605.3/04860.html)).
- **Freelist hygiene** (2024) is upstream; the defrag_mode cover letter builds on it ([cover letter](https://lkml.indiana.edu/2503.1/08043.html)).

**In review, Dec 2026:**

| Work | State | Source |
|---|---|---|
| **1 GiB superpageblocks** (Rik van Riel, Meta) | RFCs Apr 30 (45 patches) and May 20, 2026 (40 patches, "reliable 1GB page allocation"). Memory is grouped into 1 GiB superpageblocks; unmovable, reclaimable and highatomic allocations go to blocks already "tainted"; movable ones fill clean blocks fullest-first; a tainted block below a free threshold is evacuated. On a 256 GiB test box, 50 × 1 GiB pages were allocated without pushing the workload out of memory, and fewer than 20 of 238 superpageblocks held unmovable memory under syzkaller load. The series removes watermark boosting. Open issue: compaction "always" succeeds (99.96% in traces), so it is never throttled and keeps draining per-CPU lists. Usama Arif asked whether it hurts 2 MiB THP rates. Last activity on the thread: late June 2026. | [Apr RFC](https://ratatoskr.run/lkml/2026/04/3539393/t), [May RFC](https://lkml.iu.edu/2605.2/08694.html), [reply](https://lkml.iu.edu/2605.2/13327.html) |
| **PCP buddy allocator** (Weiner, RFC Apr 2026) | Per-CPU lists claim whole pageblocks and split them outside the zone lock; frees go back to the owning CPU. 3 to 4% less system time on kernel builds. Fragmentation from partly drained blocks is the main worry. The superpageblock series builds on it. | [RFC](https://lkml.iu.edu/2604.0/05978.html) |
| **CMA balancing** (van der Linden, Google, RFC Sep 2025) | Reviewers (Roman Gushchin) suggested steering through compaction direction or generic reclaim instead. | [RFC](https://patchew.org/linux/20250915195153.462039-1-fvdl@google.com) |
| **mTHP-friendly compaction** (Bo Zhang, RFC Aug 25, v2 Oct 1, 2026) | Proactive compaction targets order 9 even when only 16 KiB mTHP is enabled; the RFC scores fragmentation at the smallest enabled mTHP order and skips folios already large enough. Zi Yan asked about the effect on THP and direct compaction. | [thread](https://ratatoskr.run/lkml/2026/08/17456761/t) |
| **arm64 64 KiB pages: 512 MiB pageblocks** | A patch to drop THP's `min_free_kbytes` boost (v3, Sep 2026) showed the boost reaching gigabytes per zone with 512 MiB pageblocks; on a 16 KiB arm64 box it fell from 360,448 KiB to 11,472 KiB. Weiner NACKed it and argued for smaller pageblocks; Usama Arif said Meta moved to 2 MiB pageblocks on 64 KiB arm64 after problems. Unresolved in what this run could see. | [thread](https://ratatoskr.run/linux-mm/2026/09/17493769/t) |

**In the field:**
- **Servers** run THP with `defrag=madvise` and rely on kcompactd; Meta adds `defrag_mode` and is pushing for 1 GiB THP, which needs the superpageblock work ([[Huge Pages and Folios]], [LWN on 1 GiB THP](https://lwn.net/Articles/1071716/)).
- **Phones** depend on CMA for media buffers and are adding lightweight compaction for 16 KiB folios (Xiaomi at LPC 2026, covered in [[Huge Pages and Folios]]).
- **VM and CXL hosts** put hot-pluggable memory in `ZONE_MOVABLE` so it can be unplugged later ([[CXL and Memory Tiering]]).

## ***Trade-offs & Open Problems***
---
*Every anti-fragmentation tool spends something (reclaim, CPU, reserved memory or allocator speed) to keep large blocks possible later. The hard part is that the pages that do the damage are kernel pages nobody can move.*

| Approach | Gives | Costs |
|---|---|---|
| Mobility grouping (default) | Cheap, always on | Leaks: every fallback can mix a block permanently |
| Direct compaction | Huge pages on demand | Latency spikes in the faulting thread |
| kcompactd / proactive compaction | Moves work off the fast path | Background CPU (up to a full core while catching up in Gupta's test); migrations disturb caches and NUMA placement |
| Watermark boosting | Cleans up after each mixing event | Extra reclaim; dropped by the superpageblock series |
| `defrag_mode` | Fallbacks down 75%, success holds over time | More reclaim and swap (+130% swap-out in its test); opt-in |
| `ZONE_MOVABLE` | Guaranteed offlining and contiguity | Kernel can OOM with movable memory free; pinned pages excluded |
| CMA | Guaranteed big buffers for devices or 1 GiB pages | Idle or underused memory; slow `cma_alloc()` when borrowed pages must move out |
| Superpageblocks (RFC) | Reliable 1 GiB at run time | Allocator complexity; unthrottled compaction; possible 2 MiB regressions |

**Open problems:**
- **Unmovable kernel memory.** Page tables, network buffers and file system metadata can't move. Contiguitas confines them in a resizable region and proposes hardware to migrate pinned pages; software-only Linux can only steer them better ([Contiguitas](https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/)).
- **Which order to defend?** Compaction and the fragmentation score are built around order 9. mTHP wants small orders cheaply, 1 GiB THP wants order 18; one target can't serve both (the mTHP compaction RFC and the superpageblock RFC pull in opposite directions).
- **Pageblock size with big base pages.** With 64 KiB pages a 512 MiB pageblock turns unmovable too easily and inflates reserves; shrinking it breaks the "pageblock = huge page" assumption.
- **When to give up.** `defrag_mode` trades reclaim for contiguity, superpageblocks trade allocator speed for it, and Weiner wants it as a default. How much reclaim is fair to spend on a huge page that might only gain a few percent is still workload-dependent.
- **Pinning.** Long-term DMA pins (RDMA, vfio, io_uring fixed buffers, GPUs) block migration exactly where compaction needs it ([[Page Migration and Long-Term Pinning]]).

## ***Resources***
---
*Start with the vm sysctl docs for the knobs and Gorman's 2010 compaction post for the mechanism, then Illuminator and Contiguitas for why fragmentation persists, then Weiner's and van Riel's series for where Linux is heading.*

**Kernel documentation**
- [Documentation for /proc/sys/vm (6.16)](https://docs.kernel.org/6.16/admin-guide/sysctl/vm.html): `compact_memory`, `compaction_proactiveness`, `defrag_mode`, `extfrag_threshold`, `watermark_boost_factor`.
- [Memory Hot(Un)Plug](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html): `ZONE_MOVABLE`, what can't go there, sizing ratios.

**Papers**
- [Making Huge Pages Actually Useful (Illuminator)](https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf): Panwar, Prasad, Gopinath, ASPLOS 2018.
- [Contiguitas: The Pursuit of Physical Memory Contiguity in Data Centers](https://www.pdl.cmu.edu/ftp/associated/KZhao-Contiguitas.pdf): Zhao et al., ISCA 2023; [author's summary](https://www.cs.cmu.edu/~csd-phd-blog/2024/contiguitas/).

**History (LKML and LWN)**
- [Grouping pages by mobility v28](https://lwn.net/Articles/224254) and [v30](https://lkml.iu.edu/hypermail/linux/kernel/0709.1/0382.html) (Gorman, 2007).
- [Memory Compaction v4](https://lwn.net/Articles/378452/) and [v8](https://lkml.rescloud.iu.edu/1004.2/01235.html) (Gorman, 2010).
- [CMA and ARM DMA-mapping updates for v3.5](https://lkml.iu.edu/hypermail/linux/kernel/1205.2/03390.html) (Szyprowski, 2012).
- [mm, compaction: introduce kcompactd](https://lkml.iu.edu/hypermail/linux/kernel/1602.1/00299.html) (Babka, 2016).
- [Fragmentation avoidance improvements](https://lkml.iu.edu/hypermail/linux/kernel/1810.3/05152.html) (Gorman, 2018).
- [mm: Proactive compaction v8](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2006.2/01510.html) (Gupta, 2020).
- [mm: page_alloc: freelist migratetype hygiene v4](https://lkml.iu.edu/hypermail/linux/kernel/2403.2/04203.html) (Weiner, 2024).

**Recent series and discussion**
- [mm: reliable huge page allocator](https://lkml.indiana.edu/2503.1/08043.html) and [defrag_mode patch](https://lkml.iu.edu/hypermail/linux/kernel/2503.1/08046.html) (Weiner, Mar 2025); [LWN preview](https://lwn.net/Articles/1014220/); [defrag_mode fix thread](https://lkml.iu.edu/2605.3/04860.html) (May 2026).
- [Make MIGRATE_ISOLATE a standalone bit v8](https://lkml.rescloud.iu.edu/2506.0/01887.html) (Zi Yan, Jun 2025).
- [CMA balancing RFC](https://patchew.org/linux/20250915195153.462039-1-fvdl@google.com) (van der Linden, Sep 2025).
- [pcp buddy allocator RFC](https://lkml.iu.edu/2604.0/05978.html) (Weiner, Apr 2026).
- [1GB superpageblock RFC](https://ratatoskr.run/lkml/2026/04/3539393/t) and [reliable 1GB page allocation RFC](https://lkml.iu.edu/2605.2/08694.html) (van Riel, Apr and May 2026).
- [mTHP-friendly memory compaction RFC](https://ratatoskr.run/lkml/2026/08/17456761/t) (Bo Zhang, Aug 2026).
- [remove min_free_kbytes adjustment for THP v3](https://ratatoskr.run/linux-mm/2026/09/17493769/t) (Nimrod Oren, Sep 2026): the 512 MiB pageblock debate.
- [Scaling transparent huge pages to 1GB](https://lwn.net/Articles/1071716/) (LWN, May 2026).

## ***Related Notes***
---
*Compaction sits between the physical allocator, the page tables that let pages move, and the users who need big contiguous blocks.*

- [[Memory Allocators]]: the buddy allocator, orders, external fragmentation and per-CPU page lists.
- [[Huge Pages and Folios]]: the main consumer: THP faults, defrag modes, mTHP, 1 GiB pages.
- [[Virtual Memory and Paging]]: page tables and the reverse map that make migration possible.
- [[Page Cache and Memory Reclaim]]: kswapd, watermarks and shrinkers that run alongside compaction.
- [[NUMA]]: per-node kcompactd and page migration between nodes.
- [[CXL and Memory Tiering]]: hotplugged memory in `ZONE_MOVABLE`, migration between tiers.
- [[Device Drivers and the Driver Model]]: DMA buffers and CMA.
- [[Heterogeneous Memory and GPU Drivers]]: pinned and device memory that blocks migration.
- [[Linux Networking Stack]]: high-order and unmovable network buffers.
- [[Virtualization and Hypervisors]]: balloon drivers and guest memory backed by huge pages.
- [[Memory Hotplug and virtio-mem]]: onlining memory into `ZONE_MOVABLE` so it can be unplugged again.
- [[PREEMPT_RT and Real-Time Linux]]: why mlocked pages are not compacted on RT kernels.
- [[Kernel Observability and Tracing]]: compaction tracepoints and vmstat counters.
- [[Page Migration and Long-Term Pinning]]: the migration engine compaction uses, and the long-term pins that defeat it.
