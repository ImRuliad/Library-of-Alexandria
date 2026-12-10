---
tags:
  - operating-systems
  - virtualization-and-isolation
  - memory-management
  - memory-hotplug
  - virtio
  - cxl
  - linux-kernel
status: complete
sources:
  - https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html
  - https://www.kernel.org/doc/ols/2005/ols2005v2-pages-159-182.pdf
  - https://lwn.net/Articles/813638
  - https://virtio-mem.gitlab.io/user-guide/
  - https://virtio-mem.gitlab.io/developer-guide.html
  - https://www.ce.cit.tum.de/caps/aktuelles/news-single-view/article/accepted-paper-at-vee21-virtio-mem-paravirtualized-memory-hotunplug-by-david-hildenbrand-and-martin-schulz/
  - https://codebrowser.dev/linux/linux/drivers/virtio/virtio_mem.c.html
  - https://lkml.rescloud.iu.edu/2410.1/09799.html
  - https://www.kernel.org/doc/html/next/mm/free_page_reporting.html
  - https://lwn.net/Articles/812248/
  - https://lwn.net/Articles/1072745/
  - https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00798.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2602.0/06164.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2601.0/05829.html
  - https://lkml.iu.edu/2607.1/09147.html
  - https://lkml.iu.edu/2604.1/09534.html
  - https://lwn.net/Articles/1094256/
  - https://www.phoronix.com/news/Linux-7.4-Faster-RAM-Hotplug
  - https://phoronix.com/news/Linux-7.4-CXL
  - https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md
  - https://www.cs.princeton.edu/courses/archive/fall04/cos518/papers/esx.pdf
created: 2026-12-10
updated: 2026-12-10
---

# Memory Hotplug and virtio-mem

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Memory Blocks and the sysfs Interface|Memory Blocks and the sysfs Interface]]
    - [[#Phase One - Adding|Phase One - Adding]]
    - [[#Phase Two - Onlining and the Zone Choice|Phase Two - Onlining and the Zone Choice]]
    - [[#Offlining and Removal|Offlining and Removal]]
    - [[#Balloons - Taking Memory Back Page by Page|Balloons - Taking Memory Back Page by Page]]
    - [[#virtio-mem - Hotplug in Small Blocks|virtio-mem - Hotplug in Small Blocks]]
    - [[#CXL - Hotplug on Real Hardware Again|CXL - Hotplug on Real Hardware Again]]
    - [[#Watching It on a Live System|Watching It on a Live System]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Memory hotplug lets a running kernel gain or lose physical RAM. Adding is easy; removing is hard, because some page in the range is almost always in use by something that cannot move. Everything interesting here (ZONE_MOVABLE, balloons, virtio-mem, CXL policies) is a way to make removal actually work.*

- **Granularity:** Linux adds and removes memory in **memory blocks** (128 MiB on x86-64 by default, 16 MiB sections on ppc64), each visible as `/sys/devices/system/memory/memoryN` ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)).
- **Two phases each way:** *add* (build `struct page` metadata and direct-map page tables) then *online* (give the pages to the buddy allocator); *offline* (migrate everything off) then *remove*.
- **The zone decides removability.** Memory onlined into `ZONE_MOVABLE` only holds pages that can migrate, so it can usually be emptied. Memory onlined into `ZONE_NORMAL` soon holds page tables and slab objects and may never come back out.
- **VMs need it most.** Balloon drivers (VMware 2002, virtio-balloon) reclaim guest memory page by page but leave the guest's view of its RAM size and its `struct page` overhead untouched. DIMM hotplug changes the size but in huge, all-or-nothing units.
- **virtio-mem** (Linux 5.8, 2020, David Hildenbrand) sits between them: the host sets a *requested size*, and the guest driver plugs or unplugs device blocks as small as 2 MiB inside a region it manages ([LWN](https://lwn.net/Articles/813638), [user guide](https://virtio-mem.gitlab.io/user-guide/)).
- **CXL brings hotplug back to bare metal:** CXL memory is onlined through `dax/kmem` as a CPU-less NUMA node, and CXL 3.0 Dynamic Capacity Devices will add and release capacity at runtime.
- **Now (Dec 2026):** Linux 7.4 makes hotplug up to 81% faster in VMs by dropping a zone-wide scan, and merges DCD groundwork (not yet enabled); dax/kmem whole-device onlining, confidential-VM support for virtio-mem and balloon stats push mode are in review; Firecracker shipped virtio-mem in 1.14.

## ***The Problem***
---
*A machine's RAM size was once fixed at boot. Virtual machines, partitioned servers and pooled memory all want it to change while the system runs, and the kernel was built assuming it never would.*

Who wants memory to change size at runtime:

| User | What they need | Example |
|---|---|---|
| Cloud and VM hosts | Shrink idle guests, grow busy ones, without rebooting | Resize a VM from 8 GiB to 32 GiB under load, then back |
| Partitioned servers | Move RAM between logical partitions | IBM POWER LPAR "DLPAR" operations |
| Reliability | Retire a DIMM that is throwing correctable errors | Offline the range, replace the DIMM |
| Capacity on demand | Turn on RAM a customer paid for later | Mainframe and high-end server licensing |
| CXL memory | Attach, detach or re-share memory behind a PCIe-like link | Pool memory between hosts in a rack ([[CXL and Memory Tiering]]) |

The hard direction is removal. The kernel's own data lives in physical memory and is addressed directly: page tables, `struct page` arrays, slab objects, DMA buffers, pages pinned by RDMA or VFIO. None of those can be moved by the generic migration code. If one such page lands in a 128 MiB block, the whole block can't be offlined. On a long-running system with no special care, nearly every block ends up holding one.

So hotplug has a split personality: **adding** memory is a bookkeeping problem, and **removing** it is the same placement problem that [[Memory Compaction and Anti-Fragmentation]] fights, with a much higher bar: not "mostly free" but "completely empty".

## ***Foundations***
---
*Three ideas carry the topic: physical memory is described by sections and `struct page` arrays, pages are only movable if every reference to them goes through a page table, and zones let the kernel promise that a range only ever holds movable pages.*

**Sections and the memory map.** Every 4 KiB physical page has a `struct page` (64 bytes on x86-64) in the **memmap**. Before 2005, Linux kept one contiguous memmap per node, which can't grow. **SPARSEMEM** split physical memory into fixed **sections** (128 MiB on x86-64, 16 MiB on ppc64), each with its own piece of memmap that can be allocated or freed on its own. The 2005 hotplug paper gives the motivating example: a 98 GB hole in the address space would otherwise waste about 1.5 GB of `struct page` storage ([OLS 2005](https://www.kernel.org/doc/ols/2005/ols2005v2-pages-159-182.pdf)). Linux 7.1 made memory hotplug depend on `SPARSEMEM_VMEMMAP`, the variant that maps the memmap into one virtual array ([7.1 MM pull](https://lkml.iu.edu/2604.1/09534.html)).

**Memmap overhead, worked out.** One `struct page` per page means the memmap costs

$$\frac{64\ \text{B}}{4096\ \text{B}} = \frac{1}{64} \approx 1.56\%$$

of the memory it describes. For one 128 MiB block that is $128 / 64 = 2$ MiB, and for 1 TiB of hotplugged RAM it is 16 GiB. That memmap has to live somewhere the kernel can always reach, which matters below.

**Movable versus unmovable.** A user page (anonymous or page cache) is reached only through page tables and the page cache, so the kernel can copy it elsewhere and fix up the references: this is page migration, the same mechanism NUMA balancing and compaction use ([[Virtual Memory and Paging]], [[NUMA]]). Kernel allocations (`kmalloc()`, page tables, the memmap itself) are referenced by raw pointers and cannot move. Pages pinned with `pin_user_pages()` for long-term DMA can't move either.

**Zones.** Linux groups each node's memory into zones (`ZONE_DMA32`, `ZONE_NORMAL`, `ZONE_MOVABLE`, `ZONE_DEVICE`). `ZONE_MOVABLE` (Linux 2.6.23, Mel Gorman) only satisfies allocations flagged movable. Memory placed there can, in principle, always be emptied by migration. The price is that the kernel can never use it for its own data, so a system that is mostly `ZONE_MOVABLE` runs short of kernel memory.

**The ratio limit.** Because the memmap for movable memory must itself sit in kernel memory, there is a hard ceiling. With $K$ GiB of kernel-zone memory and $M$ GiB of movable memory, the movable memmap alone needs $M/64$ GiB of kernel memory. At $M = 63K$ that is $63K/64 \approx 0.98K$: the memmap eats almost all of kernel memory, which is why the docs say "Ratios of 63:1 are definitely impossible" and recommend "MOVABLE:KERNEL ratios of up to 3:1 or even 4:1" ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)).

## ***How We Got Here***
---
*Hotplug was built for big IBM and Fujitsu servers in the mid-2000s, sat mostly unused on x86 for a decade, then became central again twice: first for VMs, then for CXL.*

```mermaid
timeline
    title Memory hotplug and its relatives
    2002 : VMware ESX balloon driver
    2005 : SPARSEMEM and hot-add design (IBM, Fujitsu, Intel, HP)
    2007 : ZONE_MOVABLE (kernelcore=)
    2008 : virtio-balloon
    2014 : QEMU DIMM hotplug (pc-dimm)
    2020 : virtio-mem in Linux 5.8, free page reporting
    2021 : memmap_on_memory, auto-movable online policy
    2024 : virtio-mem for s390
    2025 : Firecracker ships virtio-mem
    2026 : Linux 7.4 faster hot(un)plug and CXL DCD groundwork
```

- **Big iron first (2005).** A cross-company team (IBM, Fujitsu, VA Linux, Intel, HP) laid out the design at OLS 2005: reliability (swap out failing DIMMs), capacity on demand, moving memory between POWER LPARs, virtualization and NUMA node hot-add. Their plan was to merge hot-add first and hot-remove later, through a separate `-mhp` tree split into small pieces ([OLS 2005](https://www.kernel.org/doc/ols/2005/ols2005v2-pages-159-182.pdf)). SPARSEMEM came out of that work.
- **Making removal possible (2007).** Mel Gorman's March 2007 series created `ZONE_MOVABLE` ([patch 2/8](https://lkml.iu.edu/hypermail/linux/kernel/0703.0/0083.html)). Hot-remove needs memory that is guaranteed movable. The same paper had proposed separate free lists for reclaimable and pinned pages; what landed was Gorman's mobility grouping and `ZONE_MOVABLE` sized with `kernelcore=`/`movablecore=` ([[Memory Compaction and Anti-Fragmentation]]).
- **Balloons instead (2002 to 2020).** Hypervisors mostly sidestepped hotplug. VMware's ESX balloon driver allocated pages inside the guest so the guest's own memory manager chose what to give up ([Waldspurger, OSDI 2002](https://www.cs.princeton.edu/courses/archive/fall04/cos518/papers/esx.pdf)). virtio-balloon brought the idea to KVM. Balloons work at page granularity and need no zone tricks, but the guest still thinks it owns all its RAM.
- **DIMM hotplug in VMs (2014).** QEMU learned to hot-add emulated DIMMs through ACPI. Adding worked; unplugging a whole DIMM often failed because a single unmovable page blocked it, and DIMM sizes are tied to section sizes that can be large ([LWN](https://lwn.net/Articles/813638)).
- **virtio-mem (2020).** First shown at KVM Forum 2018, posted as v1 in March 2020 and merged in Linux 5.8, virtio-mem manages its own memory region and plugs it in small device blocks, so unplug only needs to find small empty pieces ([LWN](https://lwn.net/Articles/813638)). The design was published at VEE 2021 by Hildenbrand and Martin Schulz ([TUM](https://www.ce.cit.tum.de/caps/aktuelles/news-single-view/article/accepted-paper-at-vee21-virtio-mem-paravirtualized-memory-hotunplug-by-david-hildenbrand-and-martin-schulz/)).
- **Policy catches up (2021).** `memmap_on_memory` let a hot-added block carry its own memmap, and the `auto-movable` online policy let the kernel decide how much hotplugged memory may go to `ZONE_MOVABLE` while keeping a safe ratio ([auto-movable patch, Hildenbrand, Sep 2021](https://lore.kernel.org/all/20210908025523.g-37Ud4l7%25akpm@linux-foundation.org/); [5.15 hotplug docs](https://docs.kernel.org/5.15/admin-guide/mm/memory-hotplug.html) already list `memmap_on_memory`).
- **Hardware again (2023 onward).** CXL Type 3 memory expanders made hotplug a bare-metal concern again, and CXL 3.0's Dynamic Capacity Devices add capacity changes at runtime ([[CXL and Memory Tiering]]).

## ***How It Works***
---
*Hotplug is four steps (add, online, offline, remove) driven by firmware, a hypervisor device or a CXL driver, with the zone chosen at online time deciding whether the last two will ever succeed.*

### Memory Blocks and the sysfs Interface

Each memory block shows up in sysfs. The block size is the smallest unit Linux can add or remove ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)):

| File | Meaning |
|---|---|
| `/sys/devices/system/memory/block_size_bytes` | Block size in hex (default: section size, 128 MiB on x86-64) |
| `memoryN/state` | `online`, `offline`; write `online`, `online_kernel`, `online_movable` or `offline` |
| `memoryN/valid_zones` | Which zones this block may be onlined into |
| `memoryN/phys_index` | Block index; block N starts at N × block size |
| `auto_online_blocks` | What happens to newly added blocks: `offline`, `online`, `online_kernel`, `online_movable` |

The block ID maps straight to a physical address. With 1 GiB blocks, `memory4` covers `0x100000000` to `0x140000000`: $4 \times 2^{30} = 0x100000000$.

### Phase One - Adding

A driver (ACPI for DIMMs, virtio-mem, `dax/kmem` for CXL and persistent memory, ppc64 DLPAR, Hyper-V's balloon) calls `add_memory()` or `add_memory_driver_managed()`. The kernel then:

1. Allocates the memmap for the new range, and direct-map page tables so the kernel can address it.
2. Creates the memory block devices and their sysfs files.
3. Leaves the pages invisible to the allocator. They don't count in `MemTotal` yet.

**Where the memmap goes.** Normally the new memmap is allocated from memory the system already has. On a machine that is low on memory, adding RAM can fail for lack of RAM. `memory_hotplug.memmap_on_memory` instead carves the memmap out of the start of the block being added. For a 128 MiB block that is the first 2 MiB, so hot-add works even under pressure. The cost: that 2 MiB is unmovable, which breaks up the block for 1 GiB pages, and on some layouts it wastes space (the docs' example is a 1 MiB memmap occupying a whole 2 MiB pageblock) ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)).

### Phase Two - Onlining and the Zone Choice

Onlining hands the pages to the buddy allocator ([[Memory Allocators]]), after which they count as system RAM. The one decision that matters is the zone:

| Online type | Zone | Effect |
|---|---|---|
| `online_kernel` | Default kernel zone (usually `ZONE_NORMAL`) | Anything can go there; removal is unlikely to work later |
| `online_movable` | `ZONE_MOVABLE` | Only movable pages; removal usually works |
| `online` | Kernel picks, by `online_policy` | See below |

Two policies decide what `online` means ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)):

- **`contig-zones`** (the old default): keep zones contiguous. Ambiguous blocks go to `ZONE_MOVABLE` only if the `movable_node` boot option is set.
- **`auto-movable`**: online to `ZONE_MOVABLE` whenever that keeps the MOVABLE:KERNEL ratio under `auto_movable_ratio` (default **301%**), also checked per NUMA node when `auto_movable_numa_aware=Y` (the default). One hotplugged DIMM always goes entirely into one zone, and a block's zone never changes after onlining.

**Worked example.** A VM boots with 8 GiB of kernel-zone memory. With `auto_movable_ratio=301`, up to $8 \times 3.01 \approx 24$ GiB of hot-added memory can go to `ZONE_MOVABLE`. The docs' extra 1% covers pages that are counted but not present. Add 32 GiB and the first ~24 GiB is onlined movable; the rest goes to `ZONE_NORMAL` and will probably never unplug.

Who triggers onlining: the kernel itself if `auto_online_blocks` is set (also via `memhp_default_state=` on the command line), or user space through udev rules. Racing user-space agents are a real problem: one agent can re-online memory that another is trying to take away, into the wrong zone.

### Offlining and Removal

Offlining is where hotplug earns its reputation:

1. Isolate the block's pageblocks so the allocator stops handing them out.
2. Migrate every in-use page elsewhere: page cache, anonymous pages, movable huge pages (dissolving free hugetlb pages along the way).
3. Retry until the block is empty, or until the operation is aborted (for example by a signal).
4. Remove: free the memmap and page tables, delete the sysfs device, tell firmware or the device.

What makes step 2 fail ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)):

- Unmovable allocations: memmap, page tables, `kmalloc()` memory, KASAN metadata.
- Long-term pinned pages (RDMA, VFIO, mdev; see [[Page Migration and Long-Term Pinning]]). Linux migrates pages out of `ZONE_MOVABLE` *before* pinning them, so this mostly bites blocks in kernel zones.
- Gigantic (1 GiB) pages, unless `movable_gigantic_pages` is set and a destination exists; huge pages on architectures that can't migrate them.
- Boot memory with holes, blocks that span zones or nodes, CMA overlaps, and special ranges (arm64 boot memory, the s390 crash kernel area).
- Running out of memory while dissolving huge pages, especially with HugeTLB vmemmap optimization (HVO), which must re-allocate the vmemmap it had freed.

```mermaid
stateDiagram-v2
    [*] --> Added: add_memory()<br/>memmap + page tables
    Added --> Online_Movable: online_movable
    Added --> Online_Kernel: online_kernel
    Online_Movable --> Added: offline<br/>(migrate all pages)
    Online_Kernel --> Added: offline<br/>(often fails)
    Added --> [*]: remove_memory()
```

### Balloons - Taking Memory Back Page by Page

A **balloon driver** is a guest driver that allocates pages and hands their guest-physical addresses to the host, which then frees the backing host memory. "Inflate" takes memory from the guest; "deflate" gives it back.

| Property | Balloon | DIMM hotplug |
|---|---|---|
| Granularity | One page | A DIMM (section-sized, often 128 MiB to GiBs) |
| Guest `MemTotal` | Unchanged; balloon pages just look allocated | Changes |
| Memmap overhead | Stays for all of the VM's maximum size | Only for plugged memory |
| Failure mode | Guest can OOM if the balloon is too big | Unplug fails if one page won't move |
| Who chooses pages | The guest allocator | The hypervisor picks a DIMM, the guest must empty it all |

Two later features changed how balloons are used:

- **Free page hinting** lets the guest tell the host which pages are free during live migration, so they don't need copying.
- **Free page reporting** (Linux 5.7, Alexander Duyck) continuously reports free high-order blocks so the host can discard them, without the guest giving them up. Reporting starts 2 seconds after the driver registers and recurs 2 seconds after a sufficiently high-order page is freed; while a batch is being reported, those pages are pulled from the free lists ([kernel docs](https://www.kernel.org/doc/html/next/mm/free_page_reporting.html), [LWN](https://lwn.net/Articles/812248/)). Linux 7.1 sets a default reporting order for virtio-balloon when the device doesn't specify one ([7.1 MM pull](https://lkml.iu.edu/2604.1/09534.html)).

The deep problem with balloons is that the guest decides. A guest that is under-reporting, buggy or hostile can refuse to inflate, and the host has no way to know how much memory the guest *could* use.

### virtio-mem - Hotplug in Small Blocks

virtio-mem (virtio device ID 24) is a paravirtualized memory device. Each device owns one region of guest-physical address space that the firmware never reports as RAM (no e820 entry on x86-64), so only the virtio-mem driver knows about it ([user guide](https://virtio-mem.gitlab.io/user-guide/), [developer guide](https://virtio-mem.gitlab.io/developer-guide.html)).

**The contract.** The device exposes a few sizes:

| Field | Meaning |
|---|---|
| `region_size` | Maximum memory this device can ever provide |
| `block_size` | Device block size, the plug/unplug unit (e.g. 2 MiB) |
| `requested_size` | What the host wants plugged now |
| `plugged_size` | What the guest has actually plugged |
| `usable_region_size` | The part of the region the guest may currently use |

The host changes `requested_size`. The guest driver sends `PLUG` or `UNPLUG` requests for ranges of device blocks until `plugged_size` matches. On a cold boot or reset, everything starts unplugged; the guest can't plug more once `plugged_size >= requested_size` ([user guide](https://virtio-mem.gitlab.io/user-guide/)).

**Two modes in the Linux driver** ([source](https://codebrowser.dev/linux/linux/drivers/virtio/virtio_mem.c.html)):

- **Subblock Mode (SBM):** a Linux memory block spans 2 or more device-sized *subblocks*. The driver adds whole memory blocks to Linux but plugs subblocks individually. Unplugged subblocks inside an online block are *fake-offline*: the driver keeps them allocated and marked so tools like `makedumpfile` skip them. With 4 MiB subblocks, one 4 KiB bitmap page tracks 128 GiB.
- **Big Block Mode (BBM):** one device "big block" spans 1 or more Linux memory blocks, used when the device block size is bigger than the memory block size. Memory is added and removed in big-block units. `force_bbm` overrides the automatic choice.

**How unplug finds memory.** To shrink, the driver looks for subblocks it can empty. Unplugged memory that was never onlined is trivial. For online memory (`unplug_online=true` by default), it allocates the subblock's pages with a contiguous-range allocation, which migrates whatever was there, then reports the range as unplugged. A memory block whose subblocks are all unplugged is offlined and removed, and its memmap freed. Small units are the whole point: finding a free 2 or 4 MiB run in `ZONE_MOVABLE` is far easier than emptying a 128 MiB block, and an unmovable page only blocks its own subblock ([LWN](https://lwn.net/Articles/813638)).

```mermaid
sequenceDiagram
    participant Admin as Host admin / orchestrator
    participant VMM as VMM (QEMU, Firecracker, Cloud Hypervisor)
    participant Drv as Guest virtio-mem driver
    participant MM as Guest memory manager
    Admin->>VMM: set requested-size 4 GiB to 12 GiB
    VMM->>Drv: config change interrupt
    loop until plugged == requested
        Drv->>VMM: PLUG(block range)
        VMM-->>Drv: ACK (host backs the range)
        Drv->>MM: add_memory_driver_managed() + online (movable)
    end
    Admin->>VMM: set requested-size 12 GiB to 6 GiB
    VMM->>Drv: config change interrupt
    loop until plugged == requested
        Drv->>MM: allocate subblock range (migrates pages away)
        Drv->>VMM: UNPLUG(block range)
        VMM-->>Drv: ACK (host discards the memory)
    end
```

**What it fixes compared with the alternatives.**

| | Balloon | DIMM hotplug | virtio-mem |
|---|---|---|---|
| Unit | 4 KiB page | Section-sized DIMM | Device block (e.g. 2 MiB) |
| Guest RAM size changes | No | Yes | Yes |
| Memmap for unplugged memory | Kept | Freed | Freed once whole blocks go |
| Unplug reliability | High, guest picks pages | Low | Good with `ZONE_MOVABLE`, no guarantee |
| Host knows what is plugged | Only what the balloon holds | Yes | Yes, device state is authoritative |
| Needs guest support | Balloon driver | ACPI hotplug | virtio-mem driver (Linux 5.8+) |

**Recommended setup.** Because virtio-mem memory must be onlined as soon as it is added, guests use `memhp_default_state=online_movable` or the `auto-movable` policy, or udev rules; Hildenbrand's s390 cover letter calls this out and plans a systemd service for it ([s390 series, Oct 2024](https://lkml.rescloud.iu.edu/2410.1/09799.html)).

### CXL - Hotplug on Real Hardware Again

A CXL memory expander is described by firmware tables, assembled into a *region* by the CXL driver, and exposed as a DAX device. The `dax/kmem` driver then hotplugs that range as system RAM: a new NUMA node with no CPUs ([[CXL and Memory Tiering]]). Everything above applies. Administrators online CXL memory into `ZONE_MOVABLE` so the kernel never puts its own allocations there, which both keeps it removable and keeps latency-sensitive kernel data off the slower tier.

CXL 3.0's **Dynamic Capacity Device (DCD)** goes further: a fabric manager adds and releases *extents* to a host at runtime, so the host has to hotplug and hot-unplug memory in response, the same job virtio-mem does in a VM. Pooling and sharing across hosts are covered in [[CXL Memory Pooling and Sharing]].

### Watching It on a Live System

```sh
# Block size and per-block state
cat /sys/devices/system/memory/block_size_bytes     # 8000000 = 128 MiB
grep -H . /sys/devices/system/memory/memory*/state | head

# Online every offline block into ZONE_MOVABLE
for b in /sys/devices/system/memory/memory*; do
  [ "$(cat $b/state)" = offline ] && echo online_movable > $b/state
done

# How much memory sits in each zone
grep -E '^Node|present|managed' /proc/zoneinfo | grep -A2 -E 'Normal|Movable'

# virtio-mem ranges in a guest
grep -i virtio_mem /proc/iomem
```

The first command prints hex: `0x8000000` is $8 \times 16^6 = 134{,}217{,}728$ bytes, or 128 MiB.

## ***Where It Is Now***
---
*As of December 2026, hotplug is getting faster and better behaved for CXL and VMs, confidential VMs are the newest gap, and CXL dynamic capacity is half-merged.*

- **Faster hot(un)plug in Linux 7.4.** Yuan Liu (Intel) replaced a pageblock-by-pageblock scan in the zone contiguity check with a per-zone counter of pages with an online memmap. Phoronix reports up to an 81% cut in VM hotplug time and up to 75% for hot-unplug, with Samsung measuring sizable gains for CXL; a companion patch by David Hildenbrand keeps zone spans correct when a hole ends inside a subsection ([LWN, Sep 2026](https://lwn.net/Articles/1094256/), [Phoronix, Sep 2026](https://www.phoronix.com/news/Linux-7.4-Faster-RAM-Hotplug)).
- **Cleanups in 7.1.** Hildenbrand's 15-patch "memory hot(un)plug and SPARSEMEM cleanups", the removal of `CONFIG_ARCH_ENABLE_MEMORY_HOTREMOVE`, and making `CONFIG_MEMORY_HOTPLUG` depend on `SPARSEMEM_VMEMMAP` ([7.1 MM pull](https://lkml.iu.edu/2604.1/09534.html)).
- **CXL Dynamic Capacity, part one.** Linux 7.4 (merged Oct 26, 2026) adds DCD mailbox support, reading the dynamic capacity configuration, DSMAS data for DCD partitions and DCD interrupts, but "DCD is not enabled yet"; the rest is still in review ([Phoronix](https://phoronix.com/news/Linux-7.4-CXL)).
- **Who controls onlining.** Gregory Price's dax/kmem series (v7, July 2026) adds a per-device `state` file so a whole CXL device can be onlined (kernel, movable or auto) or unplugged atomically, instead of block by block with other agents racing in between ([v7 cover letter](https://lkml.iu.edu/2607.1/09147.html)). An earlier RFC to make blocks "movable only" drew pushback from Hildenbrand, who called restricting zones "the wrong approach" for a user-space problem and suggested re-onlining into the previous zone instead ([Jan 2026 thread](https://lkml.iu.edu/hypermail/linux/kernel/2601.0/05829.html)).
- **Confidential VMs.** In TDX and SEV-SNP guests, hotplugged memory must be *accepted* into the encrypted private state before use and converted back to shared before it is returned. Marc-André Lureau's virtio-mem RFC (April 2026) does that per subblock inside the driver and deliberately leaks memory if it can't be safely re-encrypted after a failed unplug ([RFC](https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00798.html)). A generic "accept memory during hot-add" series is in review; Hildenbrand asked for one path shared with boot-time acceptance ([Feb 2026](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/06164.html)). See [[Confidential Computing]].
- **MicroVMs adopt virtio-mem.** Firecracker added virtio-mem hotplug in 1.14 ([release](https://github.com/firecracker-microvm/firecracker/releases/tag/v1.14.0), Dec 17) and spent 1.15 to 1.17 fixing snapshot and slot-accounting bugs; its unreleased branch adds virtio-mem and balloon reclaim for memfd-backed guest memory shared with vhost-user devices ([changelog](https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md)). See [[MicroVMs and Sandboxing]].
- **Balloons keep evolving.** A May 2026 RFC from Gregory Price adds 11 stats (dirty and writeback pages, refaults, PSI) and a push mode where the guest sends stats on a host-set timer, for better automatic sizing ([LWN, May 2026](https://lwn.net/Articles/1072745/)).

## ***Trade-offs & Open Problems***
---
*Every design here trades the guest's freedom to use its memory against the host's ability to take it back.*

| Choice | Benefit | Cost |
|---|---|---|
| Online hotplugged memory as `ZONE_MOVABLE` | Unplug usually succeeds | Kernel can't use it; ratio caps (3:1 to 4:1); pinned DMA must stay elsewhere |
| Online as `ZONE_NORMAL` | Kernel can use all of it | Unplug probably never works |
| `memmap_on_memory` | Hot-add works under memory pressure | Unmovable memmap inside the block breaks up large pages |
| Balloon | Fine-grained, guest picks victims | Guest size unchanged, memmap kept, guest can refuse |
| DIMM hotplug | Real size change | Coarse; one stuck page blocks a whole DIMM |
| virtio-mem | Size change in small units, host-authoritative state | Needs a modern guest driver; unplug still best effort |
| Free page reporting | Host reclaims idle memory without guest giving it up | Host can overcommit and then be surprised when the guest reuses it |

Open problems:

- **No guarantee.** Even `ZONE_MOVABLE` only makes removal likely. A page pinned at the wrong moment, or a gigantic page with nowhere to go, still blocks it ([kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html)).
- **Policy lives in too many places.** Kernel parameters, udev rules, systemd services, `ndctl`/`daxctl` and VMM agents all decide when and how memory is onlined, and they race.
- **Sizing the guest.** Neither balloons nor virtio-mem know how much memory a guest really needs; that is a control problem for the orchestrator (see [[Overcommit and Vertical Autoscaling]]), not the driver.
- **Confidential VMs and passthrough.** Encrypted memory must be accepted and converted per range, and VFIO devices pin guest memory, which fights with unplug. the virtio-mem user guide says a device passed through to a nested (L2) guest won't work as expected ([user guide](https://virtio-mem.gitlab.io/user-guide/)).
- **CXL dynamic capacity.** DCD needs the kernel to react to capacity arriving and leaving at the fabric manager's pace; the user-visible half is not merged yet.

## ***Resources***
---
*Start with the kernel's hotplug guide for the mechanics, then the virtio-mem patch cover letter and user guide, then the 2026 series for where it is heading.*

**Kernel documentation**
- [Memory Hot(Un)Plug](https://kernel.org/doc/html/latest/admin-guide/mm/memory-hotplug.html): blocks, phases, online policies, `ZONE_MOVABLE` rules and ratios.
- [Free Page Reporting](https://www.kernel.org/doc/html/next/mm/free_page_reporting.html): the API balloons use to hand idle memory to the host.

**Papers and design**
- [Linux Memory Hotplug (OLS 2005)](https://www.kernel.org/doc/ols/2005/ols2005v2-pages-159-182.pdf): Schopp, Hansen, Kravetz, Goto, Kamezawa and others.
- [Memory Resource Management in VMware ESX Server](https://www.cs.princeton.edu/courses/archive/fall04/cos518/papers/esx.pdf): Waldspurger, OSDI 2002 (ballooning).
- [virtio-mem: Paravirtualized Memory Hot(Un)Plug](https://www.ce.cit.tum.de/caps/aktuelles/news-single-view/article/accepted-paper-at-vee21-virtio-mem-paravirtualized-memory-hotunplug-by-david-hildenbrand-and-martin-schulz/): Hildenbrand and Schulz, VEE 2021.

**virtio-mem**
- [virtio-mem v1 cover letter](https://lwn.net/Articles/813638) (Hildenbrand, Mar 2020).
- [virtio-mem user guide](https://virtio-mem.gitlab.io/user-guide/) and [developer guide](https://virtio-mem.gitlab.io/developer-guide.html).
- [Linux driver source](https://codebrowser.dev/linux/linux/drivers/virtio/virtio_mem.c.html): Subblock and Big Block modes.
- [virtio-mem s390 support v2](https://lkml.rescloud.iu.edu/2410.1/09799.html) (Hildenbrand, Oct 2024).

**Recent series and news (2026)**
- [Free page reporting patch series](https://lwn.net/Articles/812248/) (Duyck, 2020).
- [7.1 MM pull request](https://lkml.iu.edu/2604.1/09534.html): hotplug and SPARSEMEM cleanups.
- [Optimize zone contiguous check v9](https://lwn.net/Articles/1094256/) and [Phoronix on 7.4](https://www.phoronix.com/news/Linux-7.4-Faster-RAM-Hotplug).
- [Linux 7.4 CXL changes](https://phoronix.com/news/Linux-7.4-CXL): DCD groundwork.
- [dax/kmem atomic whole-device hotplug v7](https://lkml.iu.edu/2607.1/09147.html) (Price, Jul 2026); [MHP_MOVABLE_ONLY RFC thread](https://lkml.iu.edu/hypermail/linux/kernel/2601.0/05829.html) (Jan 2026).
- [virtio-mem CoCo RFC](https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00798.html) (Lureau, Apr 2026); [accept memory during hot-add](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/06164.html) (Feb 2026).
- [virtio-balloon extended stats and push mode RFC](https://lwn.net/Articles/1072745/) (Price, May 2026).
- [Firecracker changelog](https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md): virtio-mem and balloon support.

## ***Related Notes***
---
*Hotplug touches the physical allocator, migration, virtualization and the new memory tiers.*

- [[Memory Compaction and Anti-Fragmentation]]: `ZONE_MOVABLE`, CMA, migratetypes and page migration, the machinery unplug depends on.
- [[CXL and Memory Tiering]]: CXL memory onlined through `dax/kmem` as a CPU-less NUMA node.
- [[CXL Memory Pooling and Sharing]]: dynamic capacity and memory moving between hosts.
- [[Virtualization and Hypervisors]]: virtio, VMMs and guest memory.
- [[MicroVMs and Sandboxing]]: Firecracker and Cloud Hypervisor sizing guests with balloons and virtio-mem.
- [[Confidential Computing]]: accepting hotplugged memory in TDX and SEV-SNP guests.
- [[Memory Allocators]]: the buddy allocator that onlined pages join.
- [[Virtual Memory and Paging]]: the direct map, page tables and migration.
- [[Page Migration and Long-Term Pinning]]: how offlining moves pages, and the pins that stop it.
- [[NUMA]]: hot-added nodes and per-node ratios.
- [[Huge Pages and Folios]]: gigantic pages and HVO that can block offlining.
- [[Page Cache and Memory Reclaim]]: what balloons and free page reporting compete with.
- [[Swap, zswap and zram]]: the other way to make a guest give memory back.
- [[Device Drivers and the Driver Model]]: virtio device IDs and the memory block device class.
- [[Overcommit and Vertical Autoscaling]]: deciding how much memory each VM or container should get.
