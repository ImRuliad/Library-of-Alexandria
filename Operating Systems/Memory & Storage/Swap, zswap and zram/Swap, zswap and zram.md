---
tags:
  - operating-systems
  - memory-and-storage
  - memory-management
  - swap
  - zswap
  - zram
  - compression
  - linux-kernel
status: complete
sources:
  - https://lwn.net/Articles/1056405/
  - https://lkml.iu.edu/hypermail/linux/kernel/2512.2/08117.html
  - https://phoronix.com/news/linux-7.0-mm
  - https://lkml.iu.edu/2602.2/02283.html
  - https://lkml.iu.edu/2604.1/09534.html
  - https://lwn.net/Articles/1072657/
  - https://lkml.iu.edu/2604.2/06550.html
  - https://lkml.iu.edu/2606.1/11896.html
  - https://lwn.net/Articles/1098399/
  - https://lkml.iu.edu/hypermail/linux/kernel/2605.1/01621.html
  - https://lwn.net/Articles/1085596/
  - https://lwn.net/Articles/1103365/
  - https://lkml.iu.edu/2512.0/00293.html
  - https://phoronix.com/news/Linux-ZRAM-Rework-Savings
  - https://phoronix.com/news/Linux-7.3-MM
  - https://windowsforum.com/news/linux-7-3-cuts-zram-and-ksm-memory-pressure-stalls.443192/
  - https://lwn.net/Articles/1084406/
  - https://docs.kernel.org/admin-guide/mm/zswap.html
  - https://docs.kernel.org/admin-guide/blockdev/zram.html
  - https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf
  - https://www.kernel.org/doc/ols/2005/ols2005v2-pages-159-182.pdf
created: 2026-12-10
updated: 2026-12-10
---

# Swap, zswap and zram

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Life of a Swapped Page|The Life of a Swapped Page]]
    - [[#Swap Entries in Page Tables|Swap Entries in Page Tables]]
    - [[#Slots, Clusters and the Swap Table|Slots, Clusters and the Swap Table]]
    - [[#The Swap Cache|The Swap Cache]]
    - [[#Swap-In, Readahead and Large Folios|Swap-In, Readahead and Large Folios]]
    - [[#zswap - A Compressed Cache in Front of Swap|zswap - A Compressed Cache in Front of Swap]]
    - [[#zram - A Compressed Block Device|zram - A Compressed Block Device]]
    - [[#Choosing and Sizing|Choosing and Sizing]]
    - [[#Watching It on a Live System|Watching It on a Live System]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Swap is where anonymous memory goes when RAM is short: it has no file to fall back on, so the kernel must write it somewhere before it can reuse the page. Linux now has three ways to do that (a swap device, zswap's compressed RAM cache in front of it, and zram, a compressed RAM disk used as the swap device), and the code underneath was rebuilt between 6.18 and 7.1.*

- **Mechanism:** reclaim picks a cold anonymous folio, gives it a **swap slot**, replaces every PTE that maps it with a **swap entry** (device number plus slot offset), writes it out, and frees the RAM. A later access faults, and the kernel reads it back ([[Virtual Memory and Paging]], [[Page Cache and Memory Reclaim]]).
- **The swap cache** keeps a folio findable by its slot while it is in flight in either direction, so two processes faulting on the same entry share one copy.
- **zswap** (Linux 3.11, 2013) compresses pages on their way out and keeps them in a RAM pool; only cold or incompressible pages are written to the real swap device. It needs a backing swap device today.
- **zram** (staging 2010, mainline 3.14 in 2014) is a block device whose sectors are compressed in RAM; `mkswap` it and it becomes swap with no disk at all. Android and ChromeOS run on it.
- **Swap table rework:** 6.18 replaced per-64 MiB XArrays with a per-cluster table (5 to 20% faster), 7.0 sent all swap-in through the swap cache (about 20% on a Redis test), and 7.1 removed the old `swap_map`, saving 256 MB of metadata per 1 TB of swap ([LWN](https://lwn.net/Articles/1056405/), [Phoronix](https://phoronix.com/news/linux-7.0-mm), [7.1 pull](https://lkml.iu.edu/2604.1/09534.html)).
- **Now (Dec 2026):** large folios increasingly stay whole through swap (mTHP swap-out and zram swap-in exist; zswap swap-in and PMD swap entries are in review), and the big fight is how to stop zswap needing a disk slot for every page: Nhat Pham's **vswap** versus Baoquan He and Chris Li's **xswap**, with no decision yet ([LWN, Oct 2026](https://lwn.net/Articles/1098399/)).

## ***The Problem***
---
*A file page can be dropped and re-read from its file; an anonymous page (heap, stack, `MAP_ANONYMOUS`) has nowhere to go. Without swap, the only way to free that memory is to kill the process that owns it.*

When memory runs low, reclaim has two kinds of pages to choose from ([[Page Cache and Memory Reclaim]]):

| Page kind | Backed by | How it leaves RAM |
|---|---|---|
| File page, clean | Its file | Just drop it |
| File page, dirty | Its file | Write it back, then drop it |
| Anonymous page | Nothing | Write to swap, compress into zswap/zram, or OOM-kill |

Without swap, every anonymous page is effectively pinned. Idle memory (a browser tab nobody looks at, startup data a daemon never touches again) sits in RAM forever while reclaim is forced to throw out page cache that is actually in use. That is the case for swap even on big machines: it lets the kernel evict the *coldest* page regardless of kind.

The costs are just as real:

- **Latency.** A major fault on swapped memory waits for storage: tens of microseconds on NVMe, milliseconds on a disk, versus about a microsecond or two to decompress a page from RAM.
- **Thrashing.** If the working set doesn't fit, pages bounce in and out and the machine spends its time on I/O. Swap delays the OOM killer, which can be worse than dying quickly.
- **Wear and power.** Writing to flash wears it and burns battery, which is why phones compress in RAM instead.
- **Overhead.** Every swap slot needs metadata in RAM, whether or not it is used.

Compression changes the trade: CPU time instead of I/O, and RAM instead of disk. Pages typically compress 2:1 to 4:1, so a gigabyte of RAM given to a compressed pool can hold two to four gigabytes of cold pages.

## ***Foundations***
---
*Swap rests on three ideas: a page table entry can say "this page is somewhere else", a slot number is enough to find it, and a cache keyed by slot keeps concurrent faults consistent.*

**Non-present PTEs.** A page table entry with the present bit clear makes the CPU fault on access. The kernel uses the other bits of such an entry for its own purposes: a **swap entry** packs a swap device index (the "type") and a slot offset. On a fault, the handler decodes the entry and knows where the data is. The same encoding is reused for other non-present markers (page migration in progress, hardware-poisoned pages, device-private memory), which is why only a few dozen "types" are available for real swap devices ([LWN](https://lwn.net/Articles/1056405/)).

**Slots.** A swap device (partition or file) is divided into page-sized **slots**. Slot 0 holds the header written by `mkswap`. Each slot needs a small amount of RAM-side state: is it free, how many PTEs reference it, is a folio for it currently in memory.

**Metadata cost, worked out.** A 1 TiB swap device with 4 KiB slots has

$$\frac{2^{40}}{2^{12}} = 2^{28} \approx 268 \text{ million slots}.$$

At one byte of reference count per slot (the old `swap_map`), that is $2^{28}$ bytes = 256 MiB of RAM just to describe the swap device, which is exactly the saving Kairui Song reported for removing `swap_map` in 7.1 ([phase III](https://lkml.iu.edu/2602.2/02283.html)).

**Compression ratio.** If a compressed pool holds pages with original size $O$ in $C$ bytes of RAM, the ratio is $r = O / C$. A machine with $R$ bytes of RAM that dedicates $P$ of it to a compressed pool behaves roughly as if it had

$$R_{\text{eff}} = (R - P) + r \cdot P$$

bytes, ignoring metadata and the CPU cost. With $R = 8$ GiB, $P = 2$ GiB and $r = 3$: $R_{\text{eff}} = 6 + 6 = 12$ GiB. In plain words: two gigabytes of RAM now hold six gigabytes of cold data, so the machine acts like it has four more gigabytes, as long as the cold data really is cold.

## ***How We Got Here***
---
*Swapping is older than paging; Linux's version spent twenty years as a disk-oriented design, then compression and SSDs forced a rethink, and since 2025 the data structures have been rebuilt from the inside.*

```mermaid
timeline
    title Swap in Linux
    1990s : Swap partitions and files, swap_map reference counts
    2010 : compcache becomes zram in staging
    2013 : zswap in 3.11 on frontswap
    2014 : zram leaves staging (3.14)
    2017 : zram writeback to a backing device
    2022 : Meta TMO paper - zswap-based offloading at fleet scale
    2024 : mTHP swap-out without splitting
    2025 : Swap table phase I (6.18)
    2026 : Phase II (7.0), swap_map removed (7.1), vswap vs xswap
```

- **The classic design.** Each swap area had a `swap_map` byte array of per-slot reference counts, and the swap cache lived in radix trees (later XArrays), one per 64 MiB chunk of each device, so a 1 GB swap file needed 16 of them. Separately, **swap clusters** (usually 2 MB) gave each CPU its own run of slots to allocate from, so Linux ran two overlapping clustering schemes ([LWN](https://lwn.net/Articles/1056405/)).
- **Compression arrives (2010 to 2014).** Nitin Gupta's *compcache* became **zram** in staging and graduated in 3.14. **zswap** (Seth Jennings, IBM) landed in 3.11 on top of *frontswap*, a hook from the Transcendent Memory project that let a backend intercept pages before they hit the swap device. zswap later absorbed frontswap's job and frontswap was removed.
- **Phones and laptops (2010s).** Android and ChromeOS standardized on zram, and Fedora switched to zram swap by default in Fedora 33 (2020). zram grew writeback of idle or incompressible pages to a backing device and **recompression** with a second, stronger algorithm.
- **Data centers (2020s).** Meta's **Transparent Memory Offloading (TMO)** used zswap plus a pressure-driven agent (Senpai) to push cold memory out, saving 20 to 32% of memory per server ([Weiner et al., ASPLOS 2022](https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf)). That made zswap's design limits (a disk slot per page, single-page granularity) matter at scale.
- **Large folios (2024 onward).** As anonymous memory moved to multi-size THPs ([[Huge Pages and Folios]]), swap had to stop splitting them: mTHP folios can be swapped out whole, and zram-like synchronous devices can swap them back in whole.
- **The swap table (2025 to 2026).** Kairui Song (Tencent), with Chris Li, rebuilt the core: one per-cluster table for all slot state, merged in phases ([LWN](https://lwn.net/Articles/1056405/), [7.1 pull](https://lkml.iu.edu/2604.1/09534.html)).

## ***How It Works***
---
*Swapping out is "allocate a slot, park the folio in the swap cache, rewrite the PTEs, write it, free it"; swapping in is the reverse, with the swap cache as the meeting point. zswap and zram change only where the bytes end up.*

### The Life of a Swapped Page

```mermaid
flowchart TD
    A[Reclaim picks cold anonymous folio] --> B[Allocate slot in a swap cluster]
    B --> C[Add folio to swap cache under that slot]
    C --> D[Unmap: replace each PTE with swap entry]
    D --> E{zswap enabled?}
    E -- yes, compresses well --> F[Store compressed copy in zswap pool]
    E -- no, or rejected --> G[Block I/O to swap device<br/>disk, NVMe, or zram]
    F --> H[Drop folio from swap cache, free RAM]
    G --> H
    H --> I[Later access: page fault on swap entry]
    I --> J{Folio still in swap cache?}
    J -- yes --> K[Map it again: minor fault]
    J -- no --> L[Allocate folio, add to swap cache,<br/>load from zswap or read from device]
    L --> K
```

### Swap Entries in Page Tables

After unmap, each PTE that pointed at the folio now holds a swap entry. In kernel code the entry is a `swp_entry_t`, built and taken apart with helpers:

```c
/* Simplified from include/linux/swapops.h */
swp_entry_t entry = swp_entry(type, offset);   /* device index + slot */
pte_t pte = swp_entry_to_pte(entry);           /* arch-specific encoding, present bit clear */

/* In the fault handler */
swp_entry_t e = pte_to_swp_entry(orig_pte);
unsigned type = swp_type(e);      /* which swap area */
pgoff_t offset = swp_offset(e);   /* which slot in it */
```

Read it as: the PTE stops being a pointer to RAM and becomes a pointer into swap. Because the slot's reference count says how many PTEs hold the entry, the slot is freed only when the last one is gone (process exit, `munmap`, or swap-in to every mapper).

### Slots, Clusters and the Swap Table

Slots are handed out from **clusters** of 512 slots (2 MiB with 4 KiB pages). Each CPU allocates from its own cluster to avoid contention, and a whole free cluster can hold a PMD-sized folio in one contiguous run.

Since the rework, each cluster carries a **swap table**: a dynamically allocated array, usually one page, with one entry per slot ([LWN](https://lwn.net/Articles/1056405/), [phase III](https://lkml.iu.edu/2602.2/02283.html)):

| Phase | Kernel | What changed | Measured effect |
|---|---|---|---|
| I | 6.18 | Per-cluster table replaces per-64 MiB `address_space` XArrays; one clustering scheme instead of two | "up to ~5-20%" throughput, RPS or build time |
| II | 7.0 | All swap-in goes through the swap cache (no more bypass for `SWP_SYNCHRONOUS_IO` devices like zram); `SWAP_HAS_CACHE` flag dropped | About 19 to 22% on Redis/Valkey with persistence |
| III | 7.1 | Swap count moved into the table; static `swap_map` removed; bad slots and zero pages marked in the table | ~30% less static metadata (256 MB per 1 TB); 1.5 to 2.4% faster in tests |
| IV | Posted Apr 2026 | Unify folio allocation with the swap cache, cut remaining static metadata (swap cgroup array) | In review |

Sources: [phase II v5](https://lkml.iu.edu/hypermail/linux/kernel/2512.2/08117.html), [Phoronix on 7.0](https://phoronix.com/news/linux-7.0-mm), [7.1 pull](https://lkml.iu.edu/2604.1/09534.html), [phase IV v3](https://lkml.iu.edu/2604.2/06550.html).

The point of putting everything in one table: one lock and one lookup per slot instead of an XArray walk plus a separate byte array, and metadata that only exists for clusters in use.

### The Swap Cache

The swap cache is an index from slot to in-memory folio. It exists because swap I/O takes time and pages can be shared:

- **During swap-out**, the folio sits in the swap cache while its write is in flight. A process that touches the page meanwhile finds it there and maps it straight back, with no I/O.
- **During swap-in**, the first faulting process allocates a folio and adds it under the slot before reading. A second process faulting on the same entry (after `fork()`, both share it) finds the folio and waits for the same read instead of reading a second copy.
- **After swap-in**, the folio can stay in the swap cache with its slot still allocated. If it is reclaimed again unmodified, the kernel skips the write because the slot already holds the data.

Before 7.0, synchronous devices (zram, pmem) bypassed the swap cache on swap-in to save time, which needed its own synchronization and flags. Phase II removed the bypass so the swap cache is the single synchronization point ([phase II](https://lkml.iu.edu/hypermail/linux/kernel/2512.2/08117.html)).

### Swap-In, Readahead and Large Folios

Disk swap-in reads ahead, guessing that neighbouring slots or neighbouring virtual addresses will be needed next (`vm.page-cluster`, default 3, means up to $2^3 = 8$ pages per readahead). For fast devices, readahead is mostly wasted work, so zram and similar devices read only what was asked for.

Large folios are where swap is still catching up ([[Huge Pages and Folios]]):

| Step | State (Dec 2026) |
|---|---|
| Swap out an mTHP folio without splitting it | Supported: it gets a contiguous run of slots in one cluster |
| Swap in a large folio from zram-like synchronous devices | Supported; phase II extended it to all folio types, still synchronous devices only |
| Swap in a large folio that sits in zswap | RFC (May 2026): decompress an all-zswap range into one large folio, fall back to small pages for mixed zswap/disk ranges ([RFC](https://lkml.iu.edu/hypermail/linux/kernel/2605.1/01621.html)) |
| Swap a PMD-mapped THP as one PMD-level entry | v5 in `mm-new` (Jul 2026) ([LWN](https://lwn.net/Articles/1084406/)) |

### zswap - A Compressed Cache in Front of Swap

zswap intercepts each page on its way to the swap device, compresses it, and stores it in a RAM pool managed by **zsmalloc** (which packs variable-size objects densely). The page never reaches the disk unless it is later written back ([kernel docs](https://docs.kernel.org/admin-guide/mm/zswap.html)).

- **Store:** compress; if the result is too large (incompressible), reject it and let it go to disk; pages full of zeroes are recorded without storing data.
- **Load:** on a fault, look the slot up in zswap's index, decompress into a new folio, free the compressed copy.
- **Limits:** the pool may use at most `max_pool_percent` of RAM (default 20%); once full, it refuses stores until usage falls below `accept_threshold_percent` of the limit, to avoid flapping.
- **Writeback:** a shrinker walks zswap's LRU and writes the coldest compressed pages to the real swap device, decompressing them first. Per-cgroup knobs `memory.zswap.max` and `memory.zswap.writeback` cap a container's pool and can forbid its pages from ever reaching disk.

zswap's structural quirk: because each stored page is keyed by a real swap slot, **every page in zswap reserves a slot on a disk swap device it may never touch**. A server with 64 GiB in zswap needs at least 64 GiB of swap space allocated, mostly empty. That is the problem vswap and xswap fight over.

### zram - A Compressed Block Device

zram creates `/dev/zramN`, a block device whose sectors are kept compressed in RAM. Used as swap, it replaces the disk entirely ([kernel docs](https://docs.kernel.org/admin-guide/blockdev/zram.html)).

```sh
modprobe zram
echo zstd > /sys/block/zram0/comp_algorithm   # pick a compressor
echo 8G   > /sys/block/zram0/disksize         # uncompressed capacity
mkswap /dev/zram0
swapon -p 100 /dev/zram0                       # higher priority than any disk swap
```

`disksize` is the *uncompressed* capacity. Real RAM use is what the data compresses to, plus metadata. With the 8 GiB above at 3:1, a full device costs about $8/3 \approx 2.7$ GiB of RAM.

zram has accumulated features zswap doesn't have:

| Feature | What it does |
|---|---|
| `mem_limit` | Hard cap on RAM the device may use |
| Writeback to `backing_dev` | Move idle, huge (incompressible) or chosen pages to a real disk; since 7.0 it can write them **compressed**, saving CPU and battery ([Phoronix](https://phoronix.com/news/linux-7.0-mm), [series](https://lkml.iu.edu/2512.0/00293.html)) |
| Recompression | Re-compress idle or large pages with a slower, stronger algorithm (e.g. LZ4 first, zstd later) |
| Same-page handling | Pages filled with one value cost only metadata |
| `mm_stat` | Original vs compressed size, total RAM used, same and huge page counts |

### Choosing and Sizing

| | Disk swap only | zswap + disk swap | zram as swap |
|---|---|---|---|
| Where cold pages live | Disk | Compressed RAM, coldest on disk | Compressed RAM (optional writeback) |
| Needs a disk swap device | Yes | Yes (today) | No |
| Overflow when RAM pool is full | n/a | Writes back the coldest pages to disk (LRU order) | Device fills; optional writeback; otherwise OOM |
| Per-cgroup control | `memory.swap.max` | Plus `memory.zswap.max`, `memory.zswap.writeback` | Only through swap limits |
| Typical users | Older servers, hibernation | Data centers (Meta, Google), some desktops | Android, ChromeOS, Fedora and other desktops |

Rules of thumb that follow from the mechanisms:

- **zram on devices without good storage** (phones, small VMs, eMMC laptops): no I/O, no flash wear.
- **zswap when there is a disk** and memory is truly over-committed: warm pages stay compressed in RAM, the coldest go to disk in LRU order, which zram alone can't do well.
- **Don't stack them.** zswap in front of zram compresses twice.
- **`vm.swappiness`** (0 to 200, default 60) sets how readily reclaim takes anonymous pages instead of file pages; compressed swap makes swapping cheap, so values above 100 are common with zram.

### Watching It on a Live System

```sh
swapon --show                          # devices, sizes, priorities
grep -E 'Swap|Zswap' /proc/meminfo     # SwapTotal, SwapFree, Zswap, Zswapped
grep -E 'pswp|zswp' /proc/vmstat       # pages swapped in/out, zswap stores/loads/writebacks
cat /sys/block/zram0/mm_stat           # orig_data_size compr_data_size mem_used_total ...
cat /sys/fs/cgroup/<grp>/memory.stat | grep -E 'zswap|swap'
```

`Zswapped / Zswap` in `/proc/meminfo` is zswap's live compression ratio: 3 GiB of pages held in 1 GiB of pool reads as `Zswapped: 3145728 kB`, `Zswap: 1048576 kB`, a ratio of 3.

## ***Where It Is Now***
---
*As of December 2026, the swap core has been rebuilt, compression paths are getting faster and large-folio aware, and the open design question is whether swap should become virtual.*

- **Swap table merged through phase III.** 6.18 (table), 7.0 (one swap-in path, about 20% on Redis per Phoronix) and 7.1 (no more `swap_map`) are released. At LSFMM+BPF in May 2026, Song said most swap helpers are now folio-based and per-slot overhead fell from 3 to 11 bytes before 7.0 to 2 to 10 after; the next step aims at zero static overhead with at most 10 bytes per used slot, and the long-term maximum is 3. The same session also discussed `swap_ops` and flash-friendly swap ([LWN, Corbet, May 18, 2026](https://lwn.net/Articles/1072657/)). Phase IV (unified allocation, less static metadata) was posted in April 2026 ([v3](https://lkml.iu.edu/2604.2/06550.html)).
- **vswap versus xswap.** Nhat Pham's *virtual swap space* gives each swapped folio a virtual slot whose backend (disk slot, zswap entry, or nothing for zero pages) is recorded per slot and can change without walking page tables; RFC v2 (June 2026, built on the swap table) matched baseline performance and freed memory 15% faster in one test ([RFC v2](https://lkml.iu.edu/2606.1/11896.html)). Baoquan He and Chris Li's *xswap* is a backing-less virtual swap device that gives zswap pages a slot without a disk, but must reserve its whole address range up front. In October 2026 neither side had prevailed; Johannes Weiner argued that admins can't size swap correctly when zswap's effectiveness depends on the workload ([LWN, Oct 8 2026](https://lwn.net/Articles/1098399/)).
- **Faster zswap.** A batched `zswap_store()` for large folios compresses 8 pages per batch with software compressors, raising throughput 17% and cutting time to free memory 30% in a Chromebook VM test (v2, Oct 2026) ([LWN](https://lwn.net/Articles/1103365/)). Another series frees zswap's writeback folios as soon as the write completes instead of leaving them on the LRU: 99.4% fewer rotated pages on a kernel build and 6.1% more MySQL transactions (v2, Jul 2026) ([LWN](https://lwn.net/Articles/1085596/)). 7.1 added a per-cgroup counter of incompressible pages ([7.1 pull](https://lkml.iu.edu/2604.1/09534.html)).
- **zram.** 7.0 added compressed writeback; 7.1 cleaned up recompression (chained recompression removed) and sped up LZ4 dictionary compression; 7.3 cut `zs_free()` lock contention in zsmalloc, up to 1.83x faster on a Raspberry Pi 4 and 1.39x on a 16-process Intel test (Wenchao Hao, Xiaomi) ([Phoronix](https://phoronix.com/news/Linux-7.3-MM), [WindowsForum](https://windowsforum.com/news/linux-7-3-cuts-zram-and-ksm-memory-pressure-stalls.443192/)). In October 2026 Sergey Senozhatsky posted a rework splitting per-CPU compression streams into read and write streams to fix priority inversion ([Phoronix, Oct 2026](https://phoronix.com/news/Linux-ZRAM-Rework-Savings)).
- **Large folios through swap.** zswap large-folio swap-in (RFC, May 2026) and PMD-level swap entries (v5, Jul 2026) are the next steps toward swapping 2 MiB pages without splitting them ([RFC](https://lkml.iu.edu/hypermail/linux/kernel/2605.1/01621.html), [LWN](https://lwn.net/Articles/1084406/)).

## ***Trade-offs & Open Problems***
---
*Swap trades latency for capacity, compression trades CPU for I/O, and every layer of indirection that makes swap more flexible costs memory per page.*

| Choice | Benefit | Cost |
|---|---|---|
| No swap | No swap latency, no metadata | Anonymous memory can't be reclaimed; earlier OOMs; more page cache thrashing |
| Disk swap | Large, cheap capacity | Slow major faults; flash wear; thrashing risk |
| zswap | Most faults served from RAM; LRU writeback to disk | Needs (and wastes) disk slots; CPU for compression; extra layer |
| zram | No disk at all; simple | Fixed size; no natural LRU overflow; can fill and OOM |
| Large folios in swap | Fewer faults and allocations, keeps huge pages intact | Must find contiguous slots; one hot 4 KiB piece drags in 2 MiB |
| Virtual swap layer | Backends can change, no wasted disk slots | Extra lookup and metadata per page; unresolved design dispute |

Open problems:

- **Sizing.** How much swap, and how much zswap pool, a machine needs depends on how compressible and how cold its memory is, which changes with the workload ([LWN](https://lwn.net/Articles/1098399/)).
- **Accounting.** Should a cgroup's swap limit count virtual swap use or physical disk use? The vswap debate exposed that the kernel has no agreed answer.
- **Fragmentation.** Contiguous slot runs for large folios get scarce as swap fills, forcing folios to split ([[Memory Compaction and Anti-Fragmentation]] has the same problem in RAM).
- **Metadata floor.** Even at a few bytes per slot, terabyte-scale swap costs gigabytes of RAM.
- **Thrashing detection.** Swap delays the OOM killer; user-space killers (systemd-oomd, Android's lmkd) watch pressure stall information instead of free memory ([[OOM Handling and Pressure Stall Information]], [[Containers, Namespaces and cgroups]]).

## ***Resources***
---
*Read LWN's swap table article for today's data structures, the zswap and zram admin guides for the knobs, then the 2026 series for where it is going.*

**Kernel documentation**
- [zswap admin guide](https://docs.kernel.org/admin-guide/mm/zswap.html): pool limits, shrinker, cgroup controls.
- [zram admin guide](https://docs.kernel.org/admin-guide/blockdev/zram.html): `disksize`, algorithms, writeback, recompression, `mm_stat`.

**Explainers and papers**
- [Modernizing swapping: introducing the swap table](https://lwn.net/Articles/1056405/) (Corbet, LWN, Feb 2026).
- [The [vx]swap showdown](https://lwn.net/Articles/1098399/) (Corbet, LWN, Oct 2026).
- [TMO: Transparent Memory Offloading in Datacenters](https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf) (Weiner et al., ASPLOS 2022).

**Swap table series**
- [Phase II v5](https://lkml.iu.edu/hypermail/linux/kernel/2512.2/08117.html) (Dec 2025), [phase III v3](https://lkml.iu.edu/2602.2/02283.html) (Feb 2026), [phase IV v3](https://lkml.iu.edu/2604.2/06550.html) (Apr 2026), all by Kairui Song.
- [MM updates for 7.1-rc1](https://lkml.iu.edu/2604.1/09534.html): phase III, zswap and zram changes.
- [Linux 7.0 MM changes](https://phoronix.com/news/linux-7.0-mm) (Phoronix).
- LSFMM+BPF 2026 "Swap tables, flash-friendly swap, swap_ops, and more" ([LWN, May 18, 2026](https://lwn.net/Articles/1072657/)).

**zswap and zram series (2025 to 2026)**
- [Virtual Swap Space RFC v2](https://lkml.iu.edu/2606.1/11896.html) (Pham, Jun 2026).
- [zswap-backed large folio swap-in RFC](https://lkml.iu.edu/hypermail/linux/kernel/2605.1/01621.html) (May 2026).
- [Free cold zswap writeback folios promptly v2](https://lwn.net/Articles/1085596/) (Ghiti, Jul 2026).
- [Batched zswap_store() v2](https://lwn.net/Articles/1103365/) (Sridhar, Oct 2026).
- [zram compressed writeback v2](https://lkml.iu.edu/2512.0/00293.html) (Senozhatsky, Dec 2025).
- [zram per-CPU stream rework](https://phoronix.com/news/Linux-ZRAM-Rework-Savings) (Phoronix, Oct 2026).
- [Linux 7.3 MM](https://phoronix.com/news/Linux-7.3-MM): zsmalloc `zs_free()` contention.
- [PMD-level swap entries v5](https://lwn.net/Articles/1084406/) (Arif, Jul 2026).

## ***Related Notes***
---
*Swap is the anonymous-memory half of reclaim, and it is being reshaped by large folios and memory tiers.*

- [[Page Cache and Memory Reclaim]]: LRU aging, kswapd and the file-page half of reclaim.
- [[Virtual Memory and Paging]]: page tables, non-present PTEs and major faults.
- [[Huge Pages and Folios]]: mTHP and PMD swap entries.
- [[Memory Compaction and Anti-Fragmentation]]: contiguity, which large folio swap-in needs too.
- [[Memory Allocators]]: zsmalloc's cousins, slab and the buddy allocator.
- [[CXL and Memory Tiering]]: demotion to slower memory as an alternative to swapping, and zswap placing its pool on CXL.
- [[Containers, Namespaces and cgroups]]: `memory.swap.max`, `memory.zswap.*` and pressure stall information.
- [[Block Layer and IO Schedulers]]: the I/O path disk swap and zram sit on.
- [[NVMe and User-Space Storage]]: the fast devices that made swap-in latency tolerable.
- [[Flash and Log-Structured File Systems]]: flash wear, the reason phones avoid disk swap.
- [[Memory Hotplug and virtio-mem]]: the other way to take memory away from a VM.
- [[Power Management]]: hibernation writes the RAM image to swap.
- [[OOM Handling and Pressure Stall Information]]: what happens when swap can't keep up.
- [[Overcommit and Vertical Autoscaling]]: TMO and offloading cold memory at fleet scale.
