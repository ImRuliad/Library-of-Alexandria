---
tags:
  - operating-systems
  - memory-and-storage
  - memory-management
  - page-migration
  - gup
  - pinning
  - dma
  - linux-kernel
status: complete
sources:
  - https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt
  - https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html
  - https://lwn.net/Articles/167264
  - https://lore.kernel.org/20190220053040.10831-1-ira.weiny@intel.com/
  - https://lore.kernel.org/bpf/20191211135737.581add2f@lwn.net/T/
  - https://lwn.net/Articles/843326/
  - https://lore.kernel.org/all/20210508225043._qvwxwmfq%25akpm@linux-foundation.org/T/
  - https://lwn.net/Articles/886018/
  - https://lwn.net/Articles/895439/
  - https://lkml.iu.edu/hypermail/linux/kernel/2302.1/05476.html
  - https://lkml.iu.edu/2305.0/01584.html
  - https://lwn.net/Articles/969491/
  - https://lwn.net/Articles/876716/
  - https://lkml.indiana.edu/2506.3/09968.html
  - https://docs.kernel.org/7.2/_sources/userspace-api/iommufd.rst.txt
  - https://ar5iv.labs.arxiv.org/html/2310.11062
  - https://lkml.iu.edu/2602.2/06859.html
  - https://lkml.indiana.edu/2602.3/02333.html
  - https://patchew.org/linux/20260410032333.400406-1-jhubbard@nvidia.com/
  - https://lkml.iu.edu/2604.1/04128.html
  - https://lkml.iu.edu/2604.2/09823.html
  - https://lkml.iu.edu/2606.3/10552.html
created: 2026-12-10
updated: 2026-12-10
---

# Page Migration and Long-Term Pinning

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Who Asks for a Migration|Who Asks for a Migration]]
    - [[#The Migration Path, Step by Step|The Migration Path, Step by Step]]
    - [[#Why Migration Fails|Why Migration Fails]]
    - [[#Two Kinds of Reference: FOLL_GET and FOLL_PIN|Two Kinds of Reference: FOLL_GET and FOLL_PIN]]
    - [[#FOLL_LONGTERM: Move First, Then Pin|FOLL_LONGTERM: Move First, Then Pin]]
    - [[#Who Pins for the Long Term|Who Pins for the Long Term]]
    - [[#Watching It on a Live System|Watching It on a Live System]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Linux can move a page that a process is using to a different physical frame without the process noticing: it swaps the page-table entries for "migration entries", copies the data, and points the entries at the new frame. A long-term DMA pin is the one thing that breaks this, because a device holds the physical address and nobody can update it.*

- **Migration** is the shared engine behind [[NUMA]] balancing, [[Memory Compaction and Anti-Fragmentation|compaction]], CMA allocations, memory hot-unplug, tiering ([[CXL and Memory Tiering]]) and GPU memory ([[Heterogeneous Memory and GPU Drivers]]). One function, `migrate_pages()`, does the work for all of them.
- **The trick:** the reverse map ([[Virtual Memory and Paging]]) finds every page-table entry that maps the page; each is replaced by a migration entry so any access waits; the data is copied; the entries are pointed at the new page. Migration only succeeds if every reference to the page can be accounted for.
- **Pins** are references the kernel cannot account for. `get_user_pages()` (GUP) hands a driver the `struct page` behind a user address so a device can DMA into it. Since 2020, DMA users call `pin_user_pages()` (`FOLL_PIN`), which adds a bias of 1024 to the refcount, so the kernel can at least *tell* a page is "maybe DMA-pinned".
- **`FOLL_LONGTERM`** marks pins that may last minutes or forever (RDMA memory regions, vfio device assignment, io_uring fixed buffers, GPU buffers). Since Linux 5.13 (2021) the kernel migrates such pages *out of* CMA and `ZONE_MOVABLE` before pinning them, and refuses the pin if it can't, so movable memory stays movable.
- **The cost:** long-term pins can't be swapped, compacted or offlined, and they are charged against `RLIMIT_MEMLOCK`. Alternatives that avoid pinning (RDMA on-demand paging, mmu notifiers, HMM) trade it for page-fault latency.
- **Now (Dec 2026):** RFCs to wait (up to one second) for transient references during long-term-pin migration (NVIDIA, Apr 2026), to offload migration copies to DMA engines (AMD, RFC v6, Jun 2026), "private memory nodes" that refuse long-term pins by default (Feb 2026), and iommufd mapping of guest_memfd for confidential VMs (Feb 2026) are in review; the movable_ops rework that untangles balloon and zsmalloc pages from folios landed in 2025.

## ***The Problem***
---
*Physical placement matters (NUMA distance, contiguity, which DIMM can be unplugged), but the physical address of a page is baked into page tables, TLBs, caches and sometimes into devices. Moving a page means finding and fixing every one of those, while threads keep running.*

A process sees virtual addresses. The kernel can, in principle, put the data behind them anywhere. Several subsystems want to change that placement after the fact:

| Who wants a page moved | Why | Note |
|---|---|---|
| Automatic NUMA balancing | The page lives on a node far from the CPU that uses it | [[NUMA]] |
| Compaction, kcompactd | Free a 2 MiB or larger aligned run for a huge page | [[Memory Compaction and Anti-Fragmentation]], [[Huge Pages and Folios]] |
| CMA, `alloc_contig_range()` | A driver needs a big physically contiguous buffer back | [[Device Drivers and the Driver Model]] |
| Memory hot-unplug, virtio-mem | A memory block must be empty before it goes offline | [[Virtualization and Hypervisors]] |
| Tiering (demotion and promotion) | Cold pages to slow memory, hot pages to fast memory | [[CXL and Memory Tiering]] |
| GPU and accelerator drivers | Move data into device memory near the compute | [[Heterogeneous Memory and GPU Drivers]] |
| Memory failure handling | Move data off a frame that reports correctable errors | [[Page Cache and Memory Reclaim]] |

The catch is **references the kernel can't rewrite**. Page-table entries can be found through the reverse map and fixed. A device that was given the physical address of the page for DMA can't be told to use another one; it will keep writing to the old frame. If the kernel moved the page anyway, the device would scribble on memory that now belongs to someone else, and the process would never see the device's writes.

So a pin turns a movable page into an unmovable one. One pinned 4 KiB page inside a 2 MiB block ruins that block for compaction; one pinned page inside a hot-pluggable memory block stops the whole block from going offline ([LWN, Jan 2021](https://lwn.net/Articles/843326/)). And pins are not rare: an RDMA application registers its whole buffer pool, and a VM with an assigned device has *all* of its guest memory pinned ([iommufd docs](https://docs.kernel.org/7.2/_sources/userspace-api/iommufd.rst.txt)).

## ***Foundations***
---
*Three facts carry the topic: a `struct page` has a reference count and a map count; the reverse map can find every PTE that maps a page; and only references the kernel can explain (page tables, page cache, its own temporary holds) can be moved away.*

**References and mappings.** Every page frame has a `struct page` (grouped into folios for multi-page allocations, see [[Huge Pages and Folios]]). Two counters matter:

| Counter | Counts | Who changes it |
|---|---|---|
| `_mapcount` | How many page-table entries map the page | Fault handler, `munmap`, fork, migration |
| `_refcount` | Every holder: the mappings, the page cache, the LRU isolation, plus anyone who called `get_page()` / GUP | Everyone |

Migration knows exactly how many references it *expects* (one per mapping, one for the page cache slot, one for its own isolation). If `_refcount` is higher, someone else holds the page, and migration backs off.

**The reverse map (rmap).** For anonymous pages, a page points to an `anon_vma` that lists the VMAs that might map it; for file pages, the `address_space` has an interval tree of VMAs. Walking these finds each PTE that maps the page ([[Virtual Memory and Paging]]). Migration, reclaim and KSM all use the same walk.

**Key terms.**

| Term | Meaning |
|---|---|
| **Migration entry** | A non-present PTE (a kind of swap entry) that says "this page is being moved; wait" |
| **Isolation** | Taking a folio off the LRU so reclaim doesn't touch it mid-move (`folio_isolate_lru()`) |
| **movable_ops page** | A non-folio page type that brings its own migrate callbacks (balloon pages, zsmalloc) |
| **GUP** | `get_user_pages()` and friends: turn user virtual addresses into `struct page` pointers for kernel or device use |
| **`FOLL_GET`** | Plain GUP reference: "I'm looking at the struct page" |
| **`FOLL_PIN`** | DMA pin: "I'll read or write the page's *contents*, maybe from a device" |
| **`FOLL_LONGTERM`** | The pin may last indefinitely; implies `FOLL_PIN` semantics in `pin_user_pages()` |
| **`ZONE_MOVABLE`, CMA** | Physical ranges promised to hold only movable pages ([[Memory Compaction and Anti-Fragmentation]]) |
| **mmu notifier** | Callback that tells a driver "these virtual addresses are about to change" so it can drop its device mapping instead of pinning |

## ***How We Got Here***
---
*Migration came first, for big NUMA machines; pinning was an afterthought of raw `get_user_pages()` until filesystem crashes, COW bugs and compaction failures forced the kernel to distinguish and police pins.*

```mermaid
timeline
    title Page migration and pinning in Linux
    2006 : Direct page migration (Lameter, 2.6.16)
    2010 : Compaction reuses migration (2.6.35)
    2013 : Automatic NUMA balancing (3.8)
    2019 : FOLL_LONGTERM for GUP-fast (Weiny, 5.2)
    2020 : pin_user_pages and FOLL_PIN (Hubbard, 5.6)
    2021 : Long-term pins evicted from ZONE_MOVABLE (Tatashin, 5.13)
    2022 : PageAnonExclusive makes pins reliable (Hildenbrand, 5.19)
    2023 : Batched TLB flush in migrate_pages (Huang Ying, 6.3) : No long-term writes to file mappings (Stoakes)
    2024 : memfd_pin_folios (Kasireddy)
    2025 : movable_ops rework (Hildenbrand)
    2026 : Refcount waits, DMA-offloaded copies, private nodes (RFCs)
```

| Year | Change | Why it mattered | Source |
|---|---|---|---|
| 2006 | **Direct migration** (Christoph Lameter, SGI): pages move straight to the target node instead of going out to swap and faulting back in. No swap space used, dirty pages moved without writeback. | NUMA machines with hundreds of nodes needed `migrate_pages(2)` and cpuset moves to actually relocate memory. | [V9 overview](https://lwn.net/Articles/167264) |
| 2010 | Compaction builds on the same `migrate_pages()` | One engine, many users | [[Memory Compaction and Anti-Fragmentation]] |
| 2013 | Automatic NUMA balancing migrates on hinting faults | Migration becomes a hot path, not an admin tool | [[NUMA]] |
| 2018 | "The trouble with `get_user_pages()`": RDMA and direct I/O hold file pages while writeback cleans them; Jan Kara traced file system crashes to it | Showed GUP needs to know who is writing page contents | [LWN thread](https://lwn.net/Articles/753146), [Stoakes patch](https://lkml.iu.edu/2305.0/01584.html) |
| 2019 | **`FOLL_LONGTERM`** (Ira Weiny, Intel) replaces `get_user_pages_longterm()` and adds it to GUP-fast, so InfiniBand drivers (hfi1, qib, mthca) get the fsdax checks without losing speed | Long-held pins get a name | [cover letter](https://lore.kernel.org/20190220053040.10831-1-ira.weiny@intel.com/) |
| 2020 | **`pin_user_pages()` / `FOLL_PIN`** (John Hubbard, NVIDIA): pins counted separately with a 1024 bias; ~25-patch series converted callers | The kernel can ask "is this page maybe pinned?" | [v9 thread](https://lore.kernel.org/bpf/20191211135737.581add2f@lwn.net/T/), [docs](https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html) |
| 2021 | **Prohibit pinning in `ZONE_MOVABLE`** (Pavel Tatashin, Microsoft): migrate long-term-pinned pages out of movable memory first, and fail the pin if that fails; merged May 2021 | Hot-unplug and CMA promises hold again, at the price of pins that can now fail | [LWN](https://lwn.net/Articles/843326/), [merge notice](https://lore.kernel.org/all/20210508225043._qvwxwmfq%25akpm@linux-foundation.org/T/) |
| 2022 | **PageAnonExclusive** (David Hildenbrand, Red Hat): only anonymous pages known to be exclusive to one process can be pinned, so a COW fault can never swap a pinned page out from under the pin | Fixed silent corruption reproducible with io_uring fixed buffers; followed CVE-2020-29374 (`vmsplice`) | [series](https://lwn.net/Articles/886018/), [LWN LSFMM](https://lwn.net/Articles/895439/) |
| 2023 | **Batched TLB flushing** in `migrate_pages()` (Huang Ying, Intel): unmap a batch, flush once | 99.1% fewer flush IPIs and 291.7% more pages migrated per second in his 2-socket test | [patch](https://lkml.iu.edu/hypermail/linux/kernel/2302.1/05476.html) |
| 2023 | **No long-term write pins on file mappings that need dirty tracking** (Lorenzo Stoakes); shmem and hugetlb still allowed | Closes the 2018 writeback bug for `FOLL_LONGTERM` | [patch](https://lkml.iu.edu/2305.0/01584.html) |
| 2024 | **`memfd_pin_folios()`** (Vivek Kasireddy, Intel) for udmabuf: pin memfd and hugetlb folios by file offset | GPU and virtio-gpu buffers shared with VMs | [LWN](https://lwn.net/Articles/969491/) |
| 2025 | **movable_ops rework, part 1** (Hildenbrand): non-folio movable pages (virtio-balloon, zsmalloc) get their own page flags and stop pretending to be folios | Prepares migration for struct page / folio separation | [v1](https://lkml.indiana.edu/2506.3/09968.html) |

## ***How It Works***
---
*A caller isolates folios and gives `migrate_pages()` an allocator for targets. For each folio the core unmaps it with migration entries, checks that only expected references remain, copies, and remaps. GUP sits on the other side: a long-term pin first migrates the page somewhere it may stay, then pins it.*

### Who Asks for a Migration

Every caller does the same three things ([page_migration docs](https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt)): isolate folios from the LRU with `folio_isolate_lru()` (which also takes a reference), provide a `new_folio_t` callback that allocates the right target, and call `migrate_pages()` with a **reason** code. The reason shows up in tracepoints and changes some policy:

| Reason (`MR_*`) | Caller |
|---|---|
| `MR_COMPACTION` | kcompactd, direct compaction |
| `MR_NUMA_MISPLACED` | NUMA balancing hinting faults |
| `MR_SYSCALL` | `migrate_pages(2)`, `move_pages(2)`, `mbind(MPOL_MF_MOVE)` |
| `MR_MEMORY_HOTPLUG` | offlining a memory block |
| `MR_CONTIG_RANGE` | CMA, gigantic hugetlb allocation |
| `MR_DEMOTION` | reclaim demoting to a slower tier |
| `MR_LONGTERM_PIN` | GUP moving pages out of movable memory before a long-term pin |
| `MR_MEMORY_FAILURE` | soft-offlining a page with errors |

User space has three entry points: `mbind()` with `MPOL_MF_MOVE`, `migrate_pages(pid, old_nodes, new_nodes)` for a whole process, and `move_pages()` for chosen pages (used by NUMA profilers). Moving a task to another cpuset moves its memory too. `/proc/<pid>/numa_maps` shows where pages ended up.

### The Migration Path, Step by Step

```mermaid
sequenceDiagram
    participant C as Caller (compaction, NUMA, GUP)
    participant M as migrate_pages()
    participant R as rmap walk
    participant T as Thread touching the page
    C->>M: isolated folios + target allocator
    M->>M: lock old folio, wait for writeback
    M->>M: allocate and lock new folio
    M->>R: try_to_migrate(): PTEs → migration entries
    T-->>M: access faults, sees migration entry, waits
    M->>M: refcount == expected? else back off (-EAGAIN)
    M->>M: swap page-cache slot to new folio
    M->>M: copy data and flags
    M->>R: remove_migration_ptes(): entries → new PTEs
    M-->>T: wake waiters, access proceeds on new frame
    M->>C: old folio freed, new folio on LRU
```

The kernel docs list eighteen steps; the essential ones ([docs](https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt)):

1. **Lock** the old page, **wait for writeback** to finish, lock the new page.
2. **Unmap:** "All the page table references to the page are converted to migration entries." This is the rmap walk (`try_to_migrate()`). If the map count is still non-zero afterwards, the page is not migrated. TLB entries are flushed; since 6.3 the flush is batched across many folios.
3. **Check references:** take the `i_pages` lock (for page-cache pages), compare the refcount with what is expected, and "back out if references remain".
4. **Switch the page cache** slot to the new page, drop the old page's cache reference.
5. **Copy** contents and the remaining flags (dirty, referenced, mlocked, the anon-exclusive bit) to the new page.
6. **Remap:** replace migration entries with real PTEs to the new page; release locks; put the new page on the LRU.

A thread that touches the page between steps 2 and 6 takes a fault, finds a migration entry, and sleeps until the entry is gone. That is why migration is invisible to the process except as a short stall.

**Non-folio pages.** Balloon pages and zsmalloc pages aren't on the LRU and have no PTEs. They register a `struct movable_operations` with isolate, migrate and putback callbacks; once a page has movable_ops it keeps them until it returns to the buddy allocator. "Arbitrary drivers cannot currently make use of this framework" ([docs](https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt)).

**Device memory.** Migration to and from GPU memory uses a separate API (`migrate_vma_setup()` / `migrate_vma_pages()` / `migrate_vma_finalize()`) with device-private `struct page`s; see [[Heterogeneous Memory and GPU Drivers]].

### Why Migration Fails

| Cause | What happens |
|---|---|
| Extra reference (GUP, a driver's `get_page()`, a racing lookup) | Refcount check fails, `-EAGAIN`, retried up to 10 times, then given up |
| Long-term pin | Same check, but it will never succeed |
| Page under writeback, or locked for I/O | Async modes skip it; sync modes wait |
| Unmovable or reclaimable kernel page | Never isolated in the first place |
| THP that can't be moved whole | Split and migrate the pieces, or fail (`thp_migration_split`, `thp_migration_fail`) |
| No free target on the wanted node | Allocation callback fails |

Each 4 KiB page migrated costs on the order of microseconds (about 5 µs in the Illuminator measurements quoted in [[Memory Compaction and Anti-Fragmentation]]): rmap walk, TLB shootdown and a 4 KiB copy. Throughput numbers from 2026 give the scale: `move_pages()` between two sockets of an AMD EPYC 7713 moved 1 GB at **3.28 GB/s with 4 KiB folios** and **10.80 GB/s with 2 MiB folios** on stock 7.2-rc1 ([Garg, Jun 2026](https://lkml.iu.edu/2606.3/10552.html)).

*Worked example:* at 3.28 GB/s, emptying an 8 GiB hot-pluggable memory block of 4 KiB pages takes about $8.6 \times 10^9 / 3.28 \times 10^9 \approx 2.6$ s of copying, before any retries. *In words: the copy is not the problem; a single page that never stops being referenced is, because it makes the whole offline fail.*

### Two Kinds of Reference: FOLL_GET and FOLL_PIN

Before 2020, a page handed to a device and a page someone merely looked at both just had `_refcount` raised. Nothing could tell them apart. `pin_user_pages()` fixed that by making a pin count for a lot ([pin_user_pages docs](https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html)):

- For a small page, a pin adds **`GUP_PIN_COUNTING_BIAS` = 1024** to `_refcount` ("10 bits"), leaving 21 bits for ordinary references.
- For a large folio, the pin count is stored directly in the folio (`_pincount`), which avoids overflow and false positives.
- The question the kernel can now ask is `folio_maybe_dma_pinned()`:

```c
/* include/linux/mm.h (simplified) */
static inline bool folio_maybe_dma_pinned(struct folio *folio)
{
	if (folio_has_pincount(folio))           /* large folio: exact count */
		return atomic_read(&folio->_pincount) > 0;
	/* small page: pins add 1024 each, so a huge refcount means "probably pinned" */
	return ((unsigned int)folio_ref_count(folio)) >= GUP_PIN_COUNTING_BIAS;
}
```

*In plain words: if a small page has a thousand or more references, assume a device might be writing into it. There can be false positives, never false negatives.*

$$\text{refcount} = 1024 \cdot p + r$$

*Reading:* the refcount of a small page is 1024 times the number of pins $p$, plus the ordinary references $r$. *Example:* a refcount of 1,027 reads as one pin plus three ordinary references (say, one mapping, the LRU isolation and a racing lookup). It could also, in theory, be 1,027 plain references; that is the accepted false positive.

Typical driver usage:

```c
/* pin a user buffer for long-lived device DMA, e.g. an RDMA memory region */
long n = pin_user_pages_fast(uaddr, npages,
                             FOLL_WRITE | FOLL_LONGTERM, pages);
if (n < 0)
	return n;          /* may fail: e.g. pages couldn't be moved out of ZONE_MOVABLE */
/* ... program the device with page_to_phys(pages[i]) ... */
unpin_user_pages_dirty_lock(pages, n, true);   /* release, marking pages dirty */
```

*In plain words: ask for the pages behind `uaddr` with a long-term write pin, hand their physical addresses to the device, and when the device is done, drop the pins and mark the pages dirty so the data isn't lost.*

The docs sort callers into cases: short-lived direct I/O uses `FOLL_PIN`; RDMA and other long-lived DMA uses `FOLL_PIN | FOLL_LONGTERM`; drivers that unpin on an mmu-notifier invalidation use neither; code that only touches `struct page` fields uses plain `get_user_pages()`. `/proc/vmstat` counts `nr_foll_pin_acquired` and `nr_foll_pin_released`; "these two values will be equal unless there are any long-term [R]DMA pins in place."

**Pins and copy-on-write.** A pinned anonymous page must stay *the* page the process sees. Since 5.19 the kernel tracks `PageAnonExclusive`: GUP may pin only pages known to belong to one process, a shared COW page is unshared (copied) before it is pinned, and fork copies a pinned page immediately rather than sharing it ([LWN, LSFMM 2022](https://lwn.net/Articles/895439/)). Migration carries the exclusive bit over to the new page.

### FOLL_LONGTERM: Move First, Then Pin

```mermaid
flowchart TD
    A["pin_user_pages(FOLL_LONGTERM)"] --> B["fault in and pin the pages"]
    B --> C{"every folio long-term pinnable?<br/>(not CMA, not ZONE_MOVABLE,<br/>not device-coherent, not fsdax)"}
    C -- yes --> OK["return the pinned pages"]
    C -- no --> D["unpin the bad folios"]
    D --> E["migrate_pages(MR_LONGTERM_PIN)<br/>target excludes movable memory"]
    E -- moved --> B
    E -- failed --> F["return error (-ENOMEM / -EAGAIN)"]
```

Tatashin's 2021 series added the `ZONE_MOVABLE` check to the existing CMA logic: the kernel "tries to migrate pages first, and if that fails, the pin is refused" ([LWN](https://lwn.net/Articles/843326/)). The target allocation runs with movable zones masked out, so the page lands in ordinary kernel-usable memory, where an unmovable page does the least harm. Two more rules apply to long-term pins:

- **No fsdax pages:** DAX files have no separate page cache, so pinning one would pin file system blocks ([docs](https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html)).
- **No writable long-term pins on file mappings that need dirty tracking** (ext4, XFS and other disk file systems). GUP writes don't trigger write-notify, so writeback could clean a page that the device then dirties behind its back, which is "a fundamentally broken operation" ([Stoakes, 2023](https://lkml.iu.edu/2305.0/01584.html)). Anonymous memory, shmem, hugetlb and memfd are fine.

**Accounting.** Long-term pins are charged against `RLIMIT_MEMLOCK` (`locked_vm` or `pinned_vm`), because their effect is at least as bad as `mlock()`: the pages can't be swapped or moved ([LWN, 2021](https://lwn.net/Articles/876716/)). iommufd shares one `iopt_pages` between I/O page tables so that "a page is pinned only once", avoiding double pinning and double accounting ([iommufd docs](https://docs.kernel.org/7.2/_sources/userspace-api/iommufd.rst.txt)).

### Who Pins for the Long Term

| User | What gets pinned | Alternative that avoids pinning |
|---|---|---|
| **RDMA** memory regions (`ibv_reg_mr`) | Whole registered buffers, for the life of the region ([[RDMA and Datacenter Transports]]) | On-demand paging (ODP): NIC takes page faults, driver uses mmu notifiers. Costs: needs NIC support on both sides; a remote minor fault took over 16 ms on ConnectX-6 in one study ([NP-RDMA](https://ar5iv.labs.arxiv.org/html/2310.11062)) |
| **vfio / iommufd** device assignment | All guest RAM of a VM with a passed-through device ([[Virtualization and Hypervisors]]) | IOMMU page faults (PRI), which few assignable devices support; guest_memfd already-pinned memory for confidential VMs |
| **io_uring** fixed buffers | Registered buffers until unregistered ([[io_uring]]) | Plain (non-fixed) reads and writes, which pin briefly per I/O |
| **GPU** drivers, GPUDirect, udmabuf | Host staging buffers, peer-to-peer BARs ([[GPUDirect RDMA and Storage]]) | HMM mirroring with mmu notifiers ([[Heterogeneous Memory and GPU Drivers]]) |
| **Kernel-bypass** networking and storage (DPDK, SPDK, AF_XDP UMEM) | Hugepage-backed DMA pools ([[Kernel Bypass Networking]], [[NVMe and User-Space Storage]]) | None in practice; pools are sized up front |

The cost of pinning is also time: registering about 300 GB for RDMA took roughly 120 seconds in the NP-RDMA measurements, several times the transfer it was for ([NP-RDMA](https://ar5iv.labs.arxiv.org/html/2310.11062)). *In words: about 2.5 GB/s, mostly faulting in and pinning pages one by one.*

### Watching It on a Live System

```sh
grep -E 'pgmigrate|thp_migration|numa_pages_migrated|compact_' /proc/vmstat
grep -E 'nr_foll_pin_(acquired|released)' /proc/vmstat   # difference ≈ live pins
cat /proc/<pid>/numa_maps                  # where each VMA's pages are
grep -E 'VmLck|VmPin' /proc/<pid>/status   # locked and pinned memory of a process
perf trace -e 'migrate:*'                  # mm_migrate_pages tracepoint: reason, succeeded, failed
```

`pgmigrate_success` and `pgmigrate_fail` count base pages, so a 2 MiB THP adds 512 ([docs](https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt)). See [[Kernel Observability and Tracing]] for the tracepoint tooling.

## ***Where It Is Now***
---
*As of December 2026 the mechanism is mature; the work is on making migration faster (batching, DMA offload), making long-term pin migration fail less, and fencing pins away from memory that must stay movable.*

**Upstream (mainline is at 7.4-rc, Dec 2026):**
- `pin_user_pages()`, `FOLL_LONGTERM` migration out of `ZONE_MOVABLE` and CMA, PageAnonExclusive and the file-mapping restriction are all long settled; the [7.4-rc2 pin_user_pages docs](https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html) still list the policy for what to do when writeback meets a pinned folio as a TODO.
- The movable_ops rework (part 1, 2025) gave balloon and zsmalloc pages their own `PG_movable_ops` flags; the 7.2 docs now call the framework "movable_ops page migration" ([series](https://lkml.indiana.edu/2506.3/09968.html)).

**In review:**

| Work | State | Source |
|---|---|---|
| **Wait for transient refcounts during long-term pin migration** (John Hubbard, NVIDIA) | RFC Apr 10, 2026. The 10-try busy retry gives up when, for example, a GPU `cuMemset` holds a reference a little longer. The fix sleeps up to one second on the folio's refcount, woken from `folio_put()` through a static key that is on only during `MR_LONGTERM_PIN` migration. Alistair Popple liked a bounded wait; Huang Ying asked whether some users want to fail fast; Hildenbrand opposed a new FOLL flag. Hubbard said he would answer before LSF/MM; no v2 seen by this run. | [RFC](https://patchew.org/linux/20260410032333.400406-1-jhubbard@nvidia.com/), [patch 2](https://lkml.iu.edu/2604.1/04128.html), [reply](https://lkml.iu.edu/2604.2/09823.html) |
| **Batch-copy and DMA-offloaded migration** (Shivank Garg) | RFC v6, Jun 30, 2026, on 7.2-rc1. Copies for a batch of folios go to a pluggable engine; the reference `dcbm` driver uses DMA channels. With 16 channels, 2 MiB folios moved at 65.06 GB/s vs 10.80 GB/s baseline; 4 KiB gains are small and one channel is slower than the CPU. Bigger batches raise first-folio latency (about 13.8 ms at the largest size). Multithreaded CPU copy left for later. | [RFC v6](https://lkml.iu.edu/2606.3/10552.html) |
| **Private memory nodes** (Gregory Price) | RFC v4, Feb 2026, an LSF/MM/BPF topic. Folios on `N_MEMORY_PRIVATE` nodes are not long-term pinnable unless the owning service opts in with `NP_OPS_LONGTERM_PIN`; otherwise `pin_user_pages(FOLL_LONGTERM)` migrates or returns -ENOMEM. | [patch 20/27](https://lkml.iu.edu/2602.2/06859.html) |
| **iommufd mapping of guest_memfd** (Alexey Kardashevskiy) | RFC Feb 25, 2026, for Trusted I/O (TDISP). Skips iommufd's own pinning because guest_memfd already keeps the pages pinned. | [RFC](https://lkml.indiana.edu/2602.3/02333.html) |

**In the field:**
- **Hosts with device passthrough** pin all guest memory, so they size `ZONE_MOVABLE` (or skip it) with that in mind; memory hot-unplug of a VM with an assigned device isn't possible without IOMMU faulting.
- **RDMA and AI clusters** pin registration pools up front and cache registrations; ODP exists on newer NICs but is avoided for latency-critical paths.
- **Tiered-memory servers** run migration continuously (promotion and demotion), which is why throughput work like batching and DMA offload is getting attention ([[CXL and Memory Tiering]]).

## ***Trade-offs & Open Problems***
---
*Pinning buys simple, fast, fault-free DMA. It costs memory the rest of the system can't touch, failed huge pages, failed offlines and, since 2021, pins that can themselves fail.*

| Approach | Gives | Costs |
|---|---|---|
| Plain long-term pin | Simple; device never faults | Unswappable, unmovable memory; `RLIMIT_MEMLOCK` limits; slow registration |
| Pin with move-out-of-movable (default since 5.13) | Keeps `ZONE_MOVABLE` and CMA promises | Pins can fail and the failure reaches user space; unmovable pages concentrate in kernel zones |
| mmu notifier / HMM | Pages stay movable and swappable | Driver complexity; device must handle invalidation |
| RDMA ODP, IOMMU PRI | Pages fault in on demand | Needs hardware support; fault latency from microseconds to milliseconds |
| Bounce buffers / copy | No pins on user memory | CPU copies, lost zero-copy |

**Open problems:**
- **Transient vs. permanent references.** Migration can't tell a reference that will drop in a millisecond from one that never will. The 2026 bounded-wait RFC is the latest attempt; how long to wait, and whether anyone wants fail-fast, is open.
- **Writeback vs. pins.** What to do when writeback meets a pinned file page is still listed as a TODO in the kernel docs; the 2023 rule simply forbids the risky case.
- **Pinning and confidential VMs.** guest_memfd memory is pinned by design today; making private memory migratable (for compaction, NUMA, live migration) needs the hardware vendors' page-move primitives and is not upstream.
- **Faster migration.** Copy cost dominates for large folios; DMA engines help there but hurt latency for small pages, and who pays for the offload (CPU time, cgroups) is unresolved.
- **Hardware help.** Contiguitas proposed cache-level hardware that can migrate even pinned pages ([[Memory Compaction and Anti-Fragmentation]]); no shipping CPU does this.

## ***Resources***
---
*Read the kernel's page_migration and pin_user_pages docs first, then Tatashin's LWN coverage for why long-term pins migrate, then Hildenbrand's COW work for why pins must be exclusive.*

**Kernel documentation**
- [Page migration (7.2)](https://kernel.org/doc/html/v7.2/_sources/mm/page_migration.rst.txt): the eighteen steps, movable_ops, counters.
- [pin_user_pages() and related calls (7.4-rc2)](https://www.kernel.org/doc/html/v7.4-rc2/core-api/pin_user_pages.html): FOLL_PIN, FOLL_LONGTERM, the caller cases, pin accounting.
- [IOMMUFD](https://docs.kernel.org/7.2/_sources/userspace-api/iommufd.rst.txt): how VFIO's replacement pins and shares pages.

**LWN and history**
- [Direct Migration V9](https://lwn.net/Articles/167264) (Lameter, 2006).
- [The trouble with get_user_pages()](https://lwn.net/Articles/753146) (2018; the linked page is a reader comment on it).
- [Add FOLL_LONGTERM to GUP fast](https://lore.kernel.org/20190220053040.10831-1-ira.weiny@intel.com/) (Weiny, 2019).
- [mm/gup: track dma-pinned pages: FOLL_PIN v9](https://lore.kernel.org/bpf/20191211135737.581add2f@lwn.net/T/) (Hubbard, 2019).
- [Preserving the mobility of ZONE_MOVABLE](https://lwn.net/Articles/843326/) (LWN, Jan 2021).
- [COW fixes part 2: reliable GUP pins of anonymous pages](https://lwn.net/Articles/886018/) and [get_user_pages() and COW, 2022 edition](https://lwn.net/Articles/895439/).
- [migrate_pages: batch flushing TLB](https://lkml.iu.edu/hypermail/linux/kernel/2302.1/05476.html) (Huang Ying, 2023).
- [disallow FOLL_LONGTERM GUP-nonfast writing to file-backed mappings](https://lkml.iu.edu/2305.0/01584.html) (Stoakes, 2023).
- [memfd_pin_folios()](https://lwn.net/Articles/969491/) (Kasireddy, 2024).
- [In search of an appropriate RLIMIT_MEMLOCK default](https://lwn.net/Articles/876716/) (LWN, 2021): io_uring pins and accounting.
- [rework movable_ops page migration (part 1)](https://lkml.indiana.edu/2506.3/09968.html) (Hildenbrand, 2025).

**Papers**
- [NP-RDMA: Using Commodity RDMA without Pinning Memory](https://ar5iv.labs.arxiv.org/html/2310.11062) (Shen et al., Hunan University and Huawei, arXiv 2023): pinning cost and ODP latency numbers.

**2026 series**
- [wait for folio refcount during longterm pin migration](https://patchew.org/linux/20260410032333.400406-1-jhubbard@nvidia.com/) (Hubbard, Apr 2026).
- [Accelerate page migration with batch copying and hardware offload, RFC v6](https://lkml.iu.edu/2606.3/10552.html) (Garg, Jun 2026).
- [Private memory nodes: longterm pin support](https://lkml.iu.edu/2602.2/06859.html) (Price, Feb 2026).
- [iommufd: Allow mapping from KVM's guest_memfd](https://lkml.indiana.edu/2602.3/02333.html) (Kardashevskiy, Feb 2026).

## ***Related Notes***
---
*Migration is the tool; compaction, NUMA, tiering and hot-unplug are its users; pins are what stop it.*

- [[Virtual Memory and Paging]]: page tables and the reverse map that migration rewrites.
- [[Memory Compaction and Anti-Fragmentation]]: the biggest user of migration, and the main victim of pins.
- [[NUMA]]: automatic NUMA balancing and the `migrate_pages`/`move_pages` system calls.
- [[Huge Pages and Folios]]: folio migration, THP splitting, hugetlb.
- [[CXL and Memory Tiering]]: promotion and demotion between tiers.
- [[Heterogeneous Memory and GPU Drivers]]: device-private pages, `migrate_vma`, HMM instead of pinning.
- [[Page Cache and Memory Reclaim]]: LRU isolation, writeback and memory failure.
- [[Virtualization and Hypervisors]]: vfio device assignment and balloon pages.
- [[userfaultfd and Post-Copy Live Migration]]: moving a whole VM's memory between hosts.
- [[io_uring]]: fixed buffers as long-term pins.
- [[Kernel Bypass Networking]] and [[NVMe and User-Space Storage]]: pinned hugepage DMA pools.
- [[Device Drivers and the Driver Model]]: DMA, CMA and IOMMU mappings.
- [[RDMA and Datacenter Transports]]: memory registration.
- [[GPUDirect RDMA and Storage]]: pinning GPU and host memory for peer-to-peer DMA.
- [[Kernel Observability and Tracing]]: migration tracepoints and vmstat counters.
