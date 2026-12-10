---
tags:
  - operating-systems
  - virtualization
  - memory-management
  - userfaultfd
  - live-migration
  - snapshots
  - kvm
  - linux-kernel
status: complete
sources:
  - https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html
  - https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html
  - https://man7.org/linux/man-pages/./man2/userfaultfd.2.html
  - https://www.usenix.org/legacy/events/nsdi05/tech/clark.html
  - https://kartikgopalan.github.io/projects/postcopy.html
  - https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf
  - https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html
  - https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale
  - https://docs.cloud.google.com/compute/docs/instances/live-migration
  - https://cloud.google.com/blog/products/gcp/lessons-learned-from-a-year-of-using-live-migration-in-production-on-google-cloud
  - https://criu.org/CLI/cmd/lazy-pages
  - https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md
  - https://lwn.net/Articles/845203/
  - https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/
  - https://lwn.net/Articles/940767/
  - https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html
  - https://lkml.iu.edu/2511.2/01954.html
  - https://lkml.iu.edu/2604.0/02489.html
  - https://lkml.iu.edu/2605.2/13860.html
created: 2026-12-10
updated: 2026-12-10
---

# userfaultfd and Post-Copy Live Migration

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The userfaultfd Object|The userfaultfd Object]]
    - [[#Kinds of Fault|Kinds of Fault]]
    - [[#Resolving a Fault|Resolving a Fault]]
    - [[#Pre-Copy, Post-Copy and Hybrids|Pre-Copy, Post-Copy and Hybrids]]
    - [[#Post-Copy in QEMU and KVM|Post-Copy in QEMU and KVM]]
    - [[#Lazy Restore: CRIU and Firecracker|Lazy Restore: CRIU and Firecracker]]
    - [[#guest_memfd Breaks the Model|guest_memfd Breaks the Model]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*userfaultfd lets a user-space program handle page faults for a range of memory: the faulting thread sleeps, the handler gets a message, supplies the page, and the thread carries on. That one trick is what makes post-copy live migration, lazy process restore and demand-paged microVM snapshot restore possible.*

- **What it is:** a file descriptor (Linux 4.3, 2015) that receives page-fault events for registered memory ([man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html)). A monitor thread `read()`s a `struct uffd_msg` and resolves the fault with an ioctl: `UFFDIO_COPY` (fill a missing page), `UFFDIO_ZEROPAGE`, `UFFDIO_CONTINUE` (map a page already in the page cache), `UFFDIO_WRITEPROTECT`, `UFFDIO_POISON` or a move ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)).
- **Modes:** *missing* (no page yet), *write-protect* (5.7), *minor* (page cached but not mapped here, 5.13) and, new in 7.2, *read-write-protect* for tracking a VM's working set.
- **Live migration:** *pre-copy* sends memory while the VM runs, re-sending dirtied pages until little is left ([Clark et al., NSDI 2005](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html)). *Post-copy* moves the CPU state first and fetches memory afterwards, on demand and in the background ([Hines and Gopalan, 2009](https://kartikgopalan.github.io/projects/postcopy.html)). Post-copy always finishes and avoids duplicate sends, but each first touch of a missing page waits for the network, and in QEMU "a failure of *either* side causes the guest to be lost" ([QEMU docs](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html)).
- **Who uses it:** QEMU post-copy, CRIU `--lazy-pages`, Firecracker snapshot restore through an external page-fault handler, Android heap compaction (`UFFDIO_MOVE`) and Windows write-watch emulation (`PAGEMAP_SCAN` with async write-protect).
- **The 2026 problem:** guest memory in **guest_memfd** has no ordinary user mapping for userfaultfd to catch. Two answers are in review: uffd support inside guest_memfd (Mike Rapoport, v4 April 2026, which the Firecracker team plans to use for snapshot restore) and **KVM Userfault**, a per-memslot bitmap that makes a vCPU exit to the VMM on a page that hasn't arrived yet (James Houghton, Google, v3 June 2025).

## ***The Problem***
---
*Moving or restoring a running program means moving gigabytes of memory, and the program wants to run before all of it arrives. The kernel normally owns page faults; to fetch a page from the network or a snapshot file on demand, user space has to be put in charge of the fault.*

**Moving a VM.** A host needs maintenance, a security fix or new hardware, and the VMs on it must move without the customer noticing. Google's VEE 2018 paper puts the scale at "over 1,000,000 migrations monthly" with a 50 ms median blackout ([Ruprecht et al.](https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale)). A VM's state is mostly its RAM ([[Virtualization and Hypervisors]]). Copy it all while paused and the guest freezes for seconds; copy it while running and the guest keeps dirtying pages you already sent.

**Restoring a snapshot.** Serverless platforms and AI-agent sandboxes restore microVMs from snapshots instead of booting them ([[MicroVMs and Sandboxing]]). Reading the whole memory file before resuming wastes time when a short request touches a fraction of it.

**Restoring a process.** CRIU checkpoints a process tree and restores it elsewhere ([[Checkpoint-Restore for Runtimes]]). The same wish applies: run the restored process while its memory streams in.

The common need is **demand paging from a source the kernel doesn't know about**: a TCP connection, a snapshot file with its own layout, a deduplicated store. The kernel's own fault handler can read swap and files ([[Virtual Memory and Paging]], [[Page Cache and Memory Reclaim]]), not a migration stream.

## ***Foundations***
---
*Three ideas: a page fault is a request for a mapping; the faulting thread can sleep while someone else fills the page; and whoever fills it must do so atomically so no thread ever sees a half-written page.*

**Page faults, briefly.** When a thread touches a virtual address whose page-table entry is empty or forbids the access, the CPU traps and the kernel's fault handler runs ([[Interrupts and Exceptions]]). For anonymous memory it allocates a zeroed page; for a file mapping it finds or reads the page in the page cache. userfaultfd hooks into this handler: for registered ranges, instead of filling the page itself, the kernel queues a message to the descriptor and puts the thread to sleep.

| Term | Meaning |
|---|---|
| **userfaultfd (uffd)** | The file descriptor that delivers fault events for registered ranges |
| **Monitor / handler** | The user-space thread or process that reads events and resolves them |
| **Missing fault** | Access to an address with no page behind it |
| **Minor fault** | The page exists in the page cache (shmem, hugetlbfs) but this mapping's page-table entry is empty |
| **Write-protect fault** | A write to a page marked uffd write-protected |
| **Non-cooperative events** | Fork, `mremap`, `madvise(MADV_DONTNEED)`/`MADV_REMOVE` and unmap reported to the monitor, so it can follow a process that doesn't know it is monitored |
| **Pre-copy** | Copy memory to the destination while the source keeps running; repeat for dirtied pages |
| **Post-copy** | Move CPU state first; fetch memory on demand plus a background push |
| **Blackout / downtime** | Time the VM runs nowhere during switchover |
| **Dirty rate** | Bytes per second the guest writes to memory already sent |
| **guest_memfd** | A KVM-owned file for guest memory, the base of confidential VMs ([[Confidential Computing]]) |

**Why atomic fill.** If the monitor wrote into the faulting range with `memcpy()`, it would fault on its own range, and other threads could read a half-filled page. So userfaultfd resolves faults with ioctls that do the work inside the kernel: "UFFDIO_COPY atomically copies some existing page contents from userspace", "UFFDIO_ZEROPAGE atomically zeros the new page", and "UFFDIO_CONTINUE maps an existing, previously-populated page" ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)).

## ***How We Got Here***
---
*Pre-copy came from Xen in 2005. Post-copy was shown in research in 2009 but needed a kernel hook, which arrived as userfaultfd in 2015. Since then the API gained a mode or an ioctl for each new user, and was locked down after attackers used it to stretch kernel race windows.*

```mermaid
timeline
    title Live migration and userfaultfd
    2005 : Pre-copy live migration in Xen (Clark et al.)
    2009 : Post-copy with adaptive pre-paging (Hines and Gopalan)
    2015 : userfaultfd in Linux 4.3
    2017 : Non-cooperative events (4.11) : CRIU lazy pages
    2020 : Write-protect mode (5.7)
    2021 : User-mode-only uffd (5.11) : Minor faults (5.13 hugetlbfs, 5.14 shmem)
    2022 : Write-protect for shmem and hugetlbfs (5.19)
    2023 : PAGEMAP_SCAN with async write-protect : UFFDIO_MOVE v6
    2024 : KVM Userfault RFC for guest_memfd post-copy
    2025 : KVM Userfault v3 : uffd minor faults for guest_memfd RFC
    2026 : guest_memfd uffd v4 : Read-write-protect mode (7.2)
```

| When | Change | Why it mattered | Source |
|---|---|---|---|
| 2005 | **Pre-copy live migration** for Xen: iterative copy of dirtied pages, then a short stop-and-copy; downtime "as low as 60ms" | Made VM moves invisible to most workloads | [Clark et al., NSDI 2005](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html) |
| 2009 | **Post-copy** (Michael Hines, Umesh Deshpande, Kartik Gopalan), implemented in Xen: move CPU state first, then memory; "adaptive prepaging" "eliminates all duplicate page transmissions" and cut network page faults to 17% of the working set | Bounded migration for write-heavy guests | [project page](https://kartikgopalan.github.io/projects/postcopy.html), [OSR paper](https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf) |
| 2015 | **userfaultfd** in Linux 4.3 | Post-copy without a custom kernel; QEMU uses it for post-copy | [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html), [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html) |
| 2017 | **Non-cooperative events** (fork, remap, remove, unmap) in 4.11; the original 4.3 version "lacked" what CRIU needs | CRIU lazy restore of ordinary processes | [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html), [CRIU](https://criu.org/CLI/cmd/lazy-pages) |
| 2020 | **Write-protect mode** for anonymous memory in 5.7; shmem and hugetlbfs followed in 5.19 | Trap writes to pages that already exist | [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html) |
| 2020 to 2021 | **Hardening:** `UFFD_USER_MODE_ONLY` (Lokesh Gidra, Google; 5.11) refuses faults taken in kernel mode, and `vm.unprivileged_userfaultfd = 0` (the default) now lets unprivileged users create only that kind | uffd "has been used in exploits" to stall the kernel at a user-memory access and lengthen race windows | [series](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/), [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html) |
| 2021 | **Minor faults** and `UFFDIO_CONTINUE` (Axel Rasmussen, Google): hugetlbfs in 5.13, shmem in 5.14 | Post-copy for VMs backed by shared memory, where the data arrives through a second mapping | [LWN](https://lwn.net/Articles/845203/), [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html) |
| 2023 | **PAGEMAP_SCAN** (Muhammad Usama Anjum, Collabora) on top of Peter Xu's `UFFD_FEATURE_WP_ASYNC` | Cheap dirty tracking to emulate Windows `GetWriteWatch()`; also wanted by CRIU | [LWN](https://lwn.net/Articles/940767/) |
| 2023 | **UFFDIO_MOVE** v6 (Suren Baghdasaryan, from Andrea Arcangeli's long-kept code): move pages without allocating or copying | Heap compaction: over 40% faster compacting thread on a Pixel 6 than with `UFFDIO_COPY` | [v6](https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html) |
| 2024 to 2026 | **guest_memfd** post-copy: KVM Userfault (2024 to 2025) and uffd inside guest_memfd (2025 to 2026) | See [[#guest_memfd Breaks the Model\|below]] | see below |
| 2026 | **Read-write-protect (RWP)** mode (Kiryl Shutsemau, Meta), in 7.2 per the man page | Track which guest pages a VM still touches | [patch](https://lkml.iu.edu/2605.2/13860.html), [7.3 docs](https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html) |

## ***How It Works***
---
*Register a range, read fault messages, resolve each with an ioctl that fills and maps the page atomically. Post-copy migration is that loop with a network socket behind it; lazy restore is the same loop with a snapshot file behind it.*

### The userfaultfd Object

```c
/* minimal missing-fault handler (error handling omitted) */
int uffd = syscall(SYS_userfaultfd, O_CLOEXEC | UFFD_USER_MODE_ONLY);
struct uffdio_api api = { .api = UFFD_API, .features = 0 };
ioctl(uffd, UFFDIO_API, &api);                     /* handshake: agree on features */

struct uffdio_register reg = {
	.range = { .start = (unsigned long)area, .len = len },
	.mode  = UFFDIO_REGISTER_MODE_MISSING,
};
ioctl(uffd, UFFDIO_REGISTER, &reg);                /* faults in [area, area+len) now come to us */

for (;;) {                                         /* monitor thread */
	struct uffd_msg msg;
	read(uffd, &msg, sizeof msg);                  /* blocks until a thread faults */
	if (msg.event != UFFD_EVENT_PAGEFAULT)
		continue;
	unsigned long addr = msg.arg.pagefault.address & ~(page_size - 1);
	fetch_page_from_source(addr, buf);             /* network, snapshot file, ... */
	struct uffdio_copy copy = {
		.dst = addr, .src = (unsigned long)buf, .len = page_size,
	};
	ioctl(uffd, UFFDIO_COPY, &copy);               /* allocate, copy, map, wake */
}
```

*In plain words: create the descriptor, agree on an API version and features, register a memory range, then loop: wait for a fault message, get the page's contents from wherever they live, and hand them to the kernel, which installs the page and wakes the thread that faulted.*

The same kind of descriptor can be had by "opening /dev/userfaultfd and issuing a USERFAULTFD_IOC_NEW ioctl to it", where access follows file permissions and the sysctl is "not considered" ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)). With `UFFD_USER_MODE_ONLY`, a fault the kernel takes while copying to or from a registered buffer isn't handed to the monitor; the system call fails with `EFAULT` instead ([series](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/)).

### Kinds of Fault

| Mode | Fires when | Resolve with | Memory types | Since |
|---|---|---|---|---|
| `MISSING` | No page exists for the address | `UFFDIO_COPY`, `UFFDIO_ZEROPAGE`, `UFFDIO_POISON`, move | anonymous, shmem, hugetlbfs | 4.3 (anonymous) |
| `WP` (write-protect) | A write hits a page marked uffd-wp | `UFFDIO_WRITEPROTECT` (clear the bit) | anonymous; shmem and hugetlbfs | 5.7; 5.19 |
| `MINOR` | The page is in the page cache but not mapped in this VMA | `UFFDIO_CONTINUE` (map the existing page) | hugetlbfs; shmem | 5.13; 5.14 |
| `RWP` (read-write-protect) | Any access to a present page made inaccessible with the same PROT_NONE trick NUMA balancing uses | `UFFDIO_RWPROTECT` | see docs | 7.2 |

Sources: [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html), [7.3 docs](https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html).

**Minor mode, concretely.** Guest RAM lives in shared memory mapped twice: once for the guest, registered for minor faults, and once as a second, non-uffd mapping. Incoming pages are written through the second mapping, which fills the page cache without touching the guest's page tables. When the guest faults, the handler makes sure the contents are right and issues `UFFDIO_CONTINUE`, which tells the kernel "I have ensured the page contents are correct, carry on setting up the mapping" ([LWN](https://lwn.net/Articles/845203/)). No copy happens on the fault path.

**Async modes.** With `UFFD_FEATURE_WP_ASYNC`, "no message is generated" on a write: the kernel resolves the write-protect fault itself and the written pages show up in `/proc/pid/pagemap` ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)); `PAGEMAP_SCAN` reads them in one ioctl ([LWN](https://lwn.net/Articles/940767/)). `UFFD_FEATURE_RWP_ASYNC` does the same for read-write protection: the thread continues without blocking, and the VMM reads `PAGEMAP_SCAN` to see which pages were not touched again, which is a working-set tracker for deciding what guest memory is cold ([patch](https://lkml.iu.edu/2605.2/13860.html), [7.3 docs](https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html)).

**Poison.** `UFFDIO_POISON` resolves a fault so that "any future faulters" get `SIGBUS` (or an MCE in a KVM guest), emulating hardware memory poisoning, for example for a page that was already bad on the source ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)).

### Resolving a Fault

```mermaid
sequenceDiagram
    participant G as Guest vCPU thread
    participant K as Kernel fault handler
    participant M as Monitor thread (VMM)
    participant S as Source host or snapshot
    G->>K: touches page, PTE empty
    K->>M: uffd_msg PAGEFAULT(addr), thread sleeps
    M->>S: request page addr
    S-->>M: page contents
    M->>K: ioctl UFFDIO_COPY(addr, data)
    K->>K: allocate, copy, install PTE
    K-->>G: wake, retry access, succeeds
```

The ioctls also work with no fault pending, which is how background pushing fills pages before the guest touches them: in QEMU's destination, a migration thread maps arriving pages with `UFFDIO_COPY` or `UFFDIO_ZEROPAGE` while a separate thread polls the userfaultfd and reports fault addresses to the source ([kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)). Non-cooperative events arrive asynchronously, so `UFFDIO_COPY` can fail with `-ENOSPC` or `-ENOENT` if the process exited or changed its layout meanwhile.

### Pre-Copy, Post-Copy and Hybrids

**Pre-copy.** Round 0 sends all of RAM while the guest runs; each later round sends the pages dirtied during the previous round ([Clark et al.](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html)). A simple model, with RAM size $V_0$, link bandwidth $B$ and a steady dirty rate $D$ (pages never re-dirtied twice in a round), says round $i$ sends about

$$V_i \approx V_0 \left(\frac{D}{B}\right)^i$$

*Reading:* each round lasts as long as it takes to send the last round's data, and during that time the guest dirties $D/B$ as much again. *Worked example (illustrative numbers):* a 64 GiB VM on a 25 Gb/s link ($B \approx 3.1$ GB/s) with $D = 1$ GB/s: $D/B \approx 0.32$, so rounds send about 64, 20.5, 6.6, 2.1 and 0.67 GiB. Stopping after that, the final stop-and-copy of about 0.21 GiB takes roughly 0.07 s, and the total moved is about 94 GiB, 1.5 times the RAM. If $D \ge B$ the series never shrinks and pre-copy can't converge: the VMM must slow the guest down or switch to post-copy.

**Post-copy.** Move the CPU and device state (small), resume on the destination, then fetch memory on demand while the source keeps pushing the rest ([Hines and Gopalan](https://kartikgopalan.github.io/projects/postcopy.html)). Pages are not sent twice and the migration ends in bounded time. The cost moves to the guest: each first touch of a missing page costs a network round trip.

| | Pre-copy | Post-copy | Hybrid (pre-copy, then post-copy) |
|---|---|---|---|
| Total data sent | RAM plus re-sent dirty pages | About RAM, once | Between the two |
| Downtime | Final dirty set / bandwidth | CPU and device state | Small |
| Guest slowdown | Dirty tracking, throttling | Remote faults until warm | Fewer remote faults |
| Converges on write-heavy guests | No | Yes | Yes |
| If a host or the network fails mid-way | Guest keeps running on the source | Guest lost if either host fails; QEMU can pause and recover from a network failure | Same as post-copy once switched |

**In practice.** QEMU starts every post-copy migration in pre-copy mode, and `migrate_start_postcopy` switches it over ([QEMU docs](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html)). Google Compute Engine describes its migrations as a "source brownout" while most state is copied and the VM still runs on the source, a "very brief" blackout, and a "target brownout" while the VM runs on the target and the source forwards packets ([Google Cloud docs](https://docs.cloud.google.com/compute/docs/instances/live-migration)); its VEE 2018 paper reports a 50 ms median and 300 ms 99th-percentile blackout ([Ruprecht et al.](https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale)). Neither page says whether Google fetches memory post-copy.

### Post-Copy in QEMU and KVM

QEMU's post-copy ([QEMU docs](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html), [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html)):

1. Run `migrate_set_capability postcopy-ram on` on both sides. Migration starts as ordinary pre-copy.
2. `migrate_start_postcopy` triggers "the transition from precopy to postcopy". The source sends "discard" commands for pages that changed since they were sent; before the first one, the destination turns off huge pages with `madvise` so none form during post-copy.
3. The guest starts on the destination with guest RAM registered with userfaultfd. A postcopy thread polls the descriptor and reports each fault address to the source, which sends those pages first.
4. Meanwhile the source keeps sending pages "without being requested"; after a request it restarts its scan from the requested address, so neighbours arrive soon.
5. Since QEMU 8.0, urgent pages can go on a separate **preempt channel** so they don't queue behind the background stream; "By default, it's not enabled."

**Failure and recovery.** During post-copy "a failure of *either* side causes the guest to be lost". A network failure is different: both sides enter `POSTCOPY_PAUSED`, vCPUs that touch missing pages halt, and the operator runs `migrate-recover` on the destination and `migrate` with resume on the source to carry on.

**Memory types.** Post-copy works for `/dev/shm` memory and hugetlbfs as well as anonymous RAM. Huge pages must be the same size on both sides; "postcopy with 2MB hugepages works well", while 1 GiB pages are likely to be problematic, since each must arrive whole. vhost-user back ends need their own userfaultfd, which QEMU adds to its fault thread.

**Where KVM fits.** For ordinary memory, KVM turns a guest physical address into a host page through the VMM's mapping, so a vCPU touching a missing page causes a host fault that userfaultfd catches. guest_memfd breaks that, because KVM "doesn't use GUP" to translate it ([KVM Userfault RFC](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html)).

### Lazy Restore: CRIU and Firecracker

**CRIU.** `criu restore --lazy-pages` "skips injection of lazy pages into the processes address space", registers the lazy areas with userfaultfd and hands the descriptors to the `lazy-pages` daemon. The daemon fills pages as faults arrive and copies the rest in the background while the task is idle. Across hosts, the dump side runs `criu page-server --lazy-pages` and the daemon requests each missing page from it over TCP. Lazy restore needs the non-cooperative events of 4.11 and for now covers only `MAP_PRIVATE | MAP_ANONYMOUS` memory ([CRIU](https://criu.org/CLI/cmd/lazy-pages)). See [[Checkpoint-Restore for Runtimes]] for how language runtimes use CRIU.

**Firecracker.** A snapshot is a VM state file plus a guest memory file. Restore can rely on the host OS to page the memory file in, or use "a dedicated userspace process for dealing with page faults". In the second case Firecracker "anonymously mmaps memory" from the layout in the state file and passes "the userfault file descriptor and the guest memory layout" to the handler over a Unix socket. The handler privately maps the memory file and answers each fault with `UFFDIO_COPY`. When the balloon device frees memory, Firecracker calls `madvise(MADV_DONTNEED)`, uffd sends `UFFD_EVENT_REMOVE`, and the handler must zero those pages rather than reload them from the file. The docs warn that a compromised balloon driver can flood the handler with these events ([Firecracker docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md)). A platform can put any store behind the handler: local file, network, or deduplicated pages ([[MicroVMs and Sandboxing]]).

### guest_memfd Breaks the Model

userfaultfd catches faults on **user-space mappings**. Private memory of confidential VMs lives in guest_memfd, which KVM reads without going through a user mapping, so "guest_memfd VMs have no mechanism for doing post-copy live migration" ([KVM Userfault v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html)). Two lines of work:

| Proposal | Idea | State (Dec 2026) | Source |
|---|---|---|---|
| **KVM Userfault** (James Houghton, Google; idea first proposed by David Matlack) | The RFC (Jul 2024, "KVM: Post-copy live migration for guest_memfd") used a memory attribute. v3 (Jun 2025, 15 patches) adds a memslot flag `KVM_MEM_USERFAULT` with a `userfault_bitmap`; a vCPU fault on a marked page exits `KVM_RUN` with `KVM_MEMORY_EXIT_FLAG_USERFAULT`, and only 4 KiB mappings are used meanwhile. KVM's own accesses to guest memory are still left to userfaultfd. Also argued as a fix for "userfaultfd-based post-copy doesn't scale very well". | v3 is the latest version this note found | [RFC](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html), [v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html) |
| **userfaultfd for guest_memfd** (Mike Rapoport, Microsoft) | Let guest_memfd's fault handler report minor and missing faults to uffd, by moving anonymous and shmem uffd handling behind a `vm_uffd_ops` interface; hugetlb left out. Nikita Kalyazin said the Firecracker team will use minor faults and `UFFDIO_CONTINUE` for snapshot restore. | RFC (4 patches, minor faults) Nov 2025; new RFC Jan 2026; v2 and v3 Mar 2026; v4 (15 patches) Apr 2, 2026 | [RFC thread](https://lkml.iu.edu/2511.2/01954.html), [v4](https://lkml.iu.edu/2604.0/02489.html) |

## ***Where It Is Now***
---
*As of December 2026, userfaultfd is a settled API with a new working-set mode in 7.2; the open work is making post-copy fit guest_memfd and very large VMs.*

| Area | State | Source |
|---|---|---|
| Mainline modes | Missing, write-protect, minor and read-write-protect; `UFFDIO_MOVE`, `UFFDIO_POISON`, async write-protect and `PAGEMAP_SCAN`; `/dev/userfaultfd` | [7.3 docs](https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html), [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html) |
| Unprivileged use | `vm.unprivileged_userfaultfd` defaults to 0: unprivileged users get user-mode-only descriptors | [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html) |
| Read-write-protect | v3 posted May 2026 by Kiryl Shutsemau (Meta); the man page lists it as added in 7.2 | [patch](https://lkml.iu.edu/2605.2/13860.html), [man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html) |
| uffd in guest_memfd | v4, April 2026 | [v4](https://lkml.iu.edu/2604.0/02489.html) |
| KVM Userfault | v3, June 2025 | [v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html) |
| QEMU | Post-copy with recovery and an opt-in preempt channel | [QEMU docs](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html) |

## ***Trade-offs & Open Problems***
---
*Post-copy trades a bounded migration for a fragile one: the guest depends on the source until the last page arrives. userfaultfd itself trades flexibility for a user-space round trip per fault and a tool attackers like.*

| Choice | Gives | Costs |
|---|---|---|
| Pre-copy only | The source keeps a full copy until the end | May never converge; re-sends pages; dirty-tracking overhead |
| Post-copy | Bounded time; no duplicate sends | Remote-fault latency; guest lost if either host fails |
| Hybrid | Short downtime and bounded time | Two mechanisms and a switch-over policy |
| Missing mode + `UFFDIO_COPY` | Works on anonymous memory | A copy plus a trip through user space per fault |
| Minor mode + `UFFDIO_CONTINUE` | No copy on the fault path | Needs shmem or hugetlbfs backing |
| KVM Userfault | Works with guest_memfd; per-vCPU exits | KVM-specific; userfaultfd still needed for KVM's own accesses |

**Open problems:**
- **Fault cost at scale.** Each fault goes through user space; the KVM Userfault series names poor scaling of userfaultfd-based post-copy as one of its two motivations ([v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html)).
- **Huge pages.** A huge page must arrive whole before any byte of it is usable; QEMU calls 1 GiB pages likely problematic ([QEMU docs](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html)), and KVM Userfault forces 4 KiB mappings while active ([[Huge Pages and Folios]]).
- **guest_memfd.** Neither series had merged by v4 / v3; confidential and other guest_memfd VMs still lack mainline post-copy.
- **Devices.** A passthrough device writes guest memory by DMA without faulting, so that memory has to be present and pinned rather than fetched on demand ([[Page Migration and Long-Term Pinning]]).
- **Security.** Stalling the kernel at a user-memory access lengthens race windows, which is why kernel-mode faults need privilege ([series](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/)); sandbox policies ([[Containers, Namespaces and cgroups]]) decide whether to allow the call at all.

## ***Resources***
---
*Start with the kernel's userfaultfd guide and the man page, then Clark et al. and Hines and Gopalan for the two migration designs, then QEMU's post-copy docs and Firecracker's page-fault handler guide for real implementations.*

**Documentation**
- [userfaultfd admin guide (7.2)](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html) and [7.3](https://docs.kernel.org/7.3/admin-guide/mm/userfaultfd.html), which adds read-write protection.
- [userfaultfd(2) man page](https://man7.org/linux/man-pages/./man2/userfaultfd.2.html): version history of each feature.
- [QEMU post-copy migration](https://qemu.readthedocs.io/en/master/devel/migration/postcopy.html).
- [Firecracker: handling page faults on snapshot resume](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md).
- [CRIU lazy-pages](https://criu.org/CLI/cmd/lazy-pages).
- [Google Compute Engine live migration](https://docs.cloud.google.com/compute/docs/instances/live-migration) and [a year of live migration in production](https://cloud.google.com/blog/products/gcp/lessons-learned-from-a-year-of-using-live-migration-in-production-on-google-cloud).

**Papers**
- [Live Migration of Virtual Machines](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html): Clark et al., NSDI 2005.
- [Post-Copy Live Migration of Virtual Machines](https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf): Hines, Deshpande, Gopalan, SIGOPS OSR 2009; the VEE 2009 version and others on the [project page](https://kartikgopalan.github.io/projects/postcopy.html).
- [VM Live Migration At Scale](https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale): Ruprecht et al. (Google), VEE 2018.

**Kernel series**
- [Minor fault registration mode](https://lwn.net/Articles/845203/) (Axel Rasmussen).
- [Control over userfaultfd kernel-fault handling](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/) (Lokesh Gidra).
- [PAGEMAP_SCAN](https://lwn.net/Articles/940767/) (Muhammad Usama Anjum).
- [userfaultfd move option v6](https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html) (Suren Baghdasaryan).
- [KVM: Post-copy live migration for guest_memfd (RFC)](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html) and [KVM Userfault v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html) (James Houghton).
- [guest_memfd uffd minor faults RFC thread](https://lkml.iu.edu/2511.2/01954.html) and [allow uffd support in guest_memfd v4](https://lkml.iu.edu/2604.0/02489.html) (Mike Rapoport).
- [UFFD_FEATURE_RWP_ASYNC](https://lkml.iu.edu/2605.2/13860.html) (Kiryl Shutsemau).

## ***Related Notes***
---
*userfaultfd is a page-fault hook; live migration and snapshot restore are what it was built for.*

- [[Virtualization and Hypervisors]]: KVM, QEMU and pre-copy live migration.
- [[MicroVMs and Sandboxing]]: Firecracker snapshots and fast restore.
- [[Confidential Computing]]: guest_memfd and private guest memory.
- [[Page Migration and Long-Term Pinning]]: moving pages within a host, and why pinned DMA memory can't be demand-paged.
- [[Virtual Memory and Paging]]: page faults and the page tables uffd hooks into.
- [[Page Cache and Memory Reclaim]]: the page cache that minor faults map from.
- [[Huge Pages and Folios]]: hugetlbfs backing and the cost of huge-page faults.
- [[Interrupts and Exceptions]]: the trap that starts every fault.
- [[NUMA]]: NUMA balancing's PROT_NONE trick, reused by read-write protection.
- [[Checkpoint-Restore for Runtimes]]: CRIU and runtime checkpoint/restore.
- [[Checkpointing]]: checkpointing in distributed systems.
- [[Containers, Namespaces and cgroups]]: sandbox policies for the userfaultfd call.
