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
status: draft
sources:
  - https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html
  - https://www.usenix.org/legacy/events/nsdi05/tech/clark.html
  - https://kartikgopalan.github.io/projects/postcopy.html
  - https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf
  - https://qemu.googlesource.com/qemu/+/refs/heads/master/migration/postcopy-ram.c
  - https://sources.debian.org/src/qemu/1%3A10.0.3%2Bds-2/docs/devel/migration/postcopy.rst
  - https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale
  - https://cloud.google.com/blog/products/gcp/lessons-learned-from-a-year-of-using-live-migration-in-production-on-google-cloud
  - https://criu.org/CLI/cmd/lazy-pages
  - https://criu.org/UFFD
  - https://lisas.de/~adrian/lazy-process-migration.pdf
  - https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md
  - https://lore.kernel.org/lkml/20190624074250.GF6279@xz-x1/T/
  - https://lkml.iu.edu/hypermail/linux/kernel/2102.2/02886.html
  - https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/
  - https://lwn.net/Articles/940767/
  - https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html
  - https://lkml.iu.edu/2511.2/01954.html
  - https://lkml.iu.edu/2601.3/04499.html
  - https://lkml.iu.edu/2604.0/02489.html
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
    - [[#Three Kinds of Fault|Three Kinds of Fault]]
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
*userfaultfd lets a user-space program handle page faults for a range of another thread's memory: the faulting thread sleeps, the handler gets a message, supplies the page, and wakes it. That one trick is what makes post-copy live migration, lazy process restore and millisecond microVM snapshot restore possible.*

- **What it is:** a file descriptor (since Linux 4.3, 2015, Andrea Arcangeli) that receives page-fault events for registered memory. A monitor thread `read()`s a `struct uffd_msg` and resolves it with an ioctl: `UFFDIO_COPY` (fill a missing page), `UFFDIO_CONTINUE` (map a page already in the page cache), `UFFDIO_WRITEPROTECT`, `UFFDIO_MOVE`, `UFFDIO_POISON`.
- **Three modes:** *missing* (no page yet), *write-protect* (page exists but writes are trapped, 5.7) and *minor* (page is in the page cache but not mapped here, 5.13).
- **Live migration:** *pre-copy* sends memory while the VM runs, re-sending dirtied pages until little is left ([Clark et al., NSDI 2005](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html)). *Post-copy* switches the VM to the destination first and pulls each page over the network when the guest touches it ([Hines and Gopalan, VEE 2009](https://kartikgopalan.github.io/projects/postcopy.html)). Post-copy always finishes and sends each page once, but every first touch of a page waits for the network, and losing the source mid-migration loses the VM.
- **Who uses it:** QEMU post-copy (since 2015), Google Cloud's hybrid live migration, CRIU `--lazy-pages`, Firecracker snapshot restore through an external page-fault handler, Android's ART garbage collector (`UFFDIO_MOVE`), and Wine/Proton write-tracking through `PAGEMAP_SCAN`.
- **The 2026 problem:** confidential and newer VMs keep guest memory in **guest_memfd**, which user space can't map, so userfaultfd can't see its faults. Two answers are in review: uffd support inside guest_memfd (2025 to 2026, v4 in April 2026, for Firecracker) and **KVM Userfault**, a per-memslot bitmap that makes KVM exit to the VMM on a not-yet-arrived page (Google, v3 June 2025).

## ***The Problem***
---
*Moving or restoring a running program means moving gigabytes of memory, and the program wants to run before all of it arrives. The kernel normally owns page faults; to fetch a page from the network or a snapshot file on demand, user space has to be put in charge of the fault.*

**Moving a VM.** A host needs maintenance, a kernel patch, or load balancing; the VMs on it must move to another host without the customer noticing. A VM's state is mostly its RAM, tens to hundreds of gigabytes ([[Virtualization and Hypervisors]]). Copy it all while paused and the guest freezes for seconds. Copy it while running and the guest keeps dirtying pages you already sent.

**Restoring a snapshot.** Serverless platforms and AI-agent sandboxes restore microVMs from snapshots instead of booting them ([[MicroVMs and Sandboxing]]). Reading a 2 GiB memory file before resuming wastes most of the time, because a short request touches a small fraction of it.

**Restoring a process.** CRIU checkpoints a process tree and restores it elsewhere ([[Checkpoint-Restore for Runtimes]]). Same issue: the restored process should run while its memory streams in.

The common need is **demand paging from a source the kernel doesn't know about**: a TCP connection, a snapshot file with a custom layout, a compressed or deduplicated store. The kernel's fault handler can read swap and files ([[Virtual Memory and Paging]], [[Page Cache and Memory Reclaim]]), not a migration stream. The options before userfaultfd were poor: `SIGSEGV` plus `mprotect()` tricks (slow, one VMA per range, and broken when the kernel itself touches the memory in a system call), or custom kernel modules.

## ***Foundations***
---
*Three ideas: a page fault is a request for a mapping; the faulting thread can be put to sleep while someone else fills the page; and whoever fills it must do so atomically so no thread ever sees a half-written page.*

**Page faults, briefly.** When a thread touches a virtual address whose page-table entry is empty or forbids the access, the CPU traps and the kernel's fault handler runs ([[Interrupts and Exceptions]]). For anonymous memory it allocates a zeroed page; for a file mapping it finds or reads the page in the page cache; for write-protected copy-on-write it copies. userfaultfd hooks into this handler: for registered ranges, instead of filling the page itself, the kernel queues a message and sleeps the thread.

**Key terms.**

| Term | Meaning |
|---|---|
| **userfaultfd (uffd)** | The file descriptor that delivers fault events for registered ranges |
| **Monitor / handler** | The user-space thread (or process) that reads events and resolves them |
| **Missing fault** | Access to a page with no backing page at all |
| **Minor fault** | The backing page exists in the page cache (shmem, hugetlbfs) but this mapping's PTE is empty |
| **Write-protect fault** | Write to a page marked uffd-write-protected |
| **Non-cooperative events** | Fork, `mremap`, `madvise(DONTNEED)`, `munmap` reported to the monitor so it can track a process that doesn't know it is being monitored |
| **Pre-copy** | Copy memory to the destination while the source keeps running; iterate over dirtied pages |
| **Post-copy** | Start the destination first; fetch pages on demand plus a background push |
| **Downtime / blackout** | Time the guest is paused during switchover |
| **Dirty rate** | Bytes per second the guest writes to memory already sent |
| **guest_memfd** | A KVM-owned file for guest memory that user space doesn't (or can't) map; base of confidential VMs |

**Why atomic fill.** If the monitor wrote data into the faulting range with `memcpy()`, the write itself would fault into the monitor's own handler, and other threads could read the page half-filled. So userfaultfd resolves faults with ioctls that allocate the page, copy the data in the kernel and install the PTE in one step, then wake the waiters.

## ***How We Got Here***
---
*Pre-copy came from Xen in 2005; post-copy was proven in research in 2009 but needed a kernel mechanism, which Red Hat built as userfaultfd for QEMU in 2015. Since then the API grew modes and ioctls for each new user, and tightened after attackers used it to win kernel races.*

```mermaid
timeline
    title Live migration and userfaultfd
    2005 : Pre-copy live migration in Xen (Clark et al.)
    2009 : Post-copy with pre-paging (Hines and Gopalan)
    2015 : userfaultfd in Linux 4.3 : QEMU post-copy
    2017 : Events, shmem and hugetlbfs (4.11) : CRIU lazy pages
    2020 : Write-protect mode (5.7) : sysctl limits unprivileged use
    2021 : Minor faults and UFFDIO_CONTINUE (5.13) : user-mode-only uffd
    2022 : /dev/userfaultfd (6.1)
    2023 : UFFDIO_POISON (6.6) : PAGEMAP_SCAN and async WP (6.7)
    2024 : UFFDIO_MOVE (6.8) : guest_memfd (6.8)
    2025 : KVM Userfault series : uffd for guest_memfd RFCs
    2026 : guest_memfd uffd v4
```

| Year | Change | Why it mattered | Source |
|---|---|---|---|
| 2005 | **Pre-copy live migration** for Xen: iterative copy of dirtied pages, then a short stop-and-copy; downtime "as low as 60ms" | Made VM moves invisible to most workloads | [Clark et al., NSDI 2005](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html) |
| 2009 | **Post-copy** (Michael Hines, Kartik Gopalan): resume at the destination first, fetch pages on fault, push the rest in the background with adaptive pre-paging; each page sent once | Fixed pre-copy's failure to converge on write-heavy guests | [project page](https://kartikgopalan.github.io/projects/postcopy.html), [paper](https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf) |
| 2015 | **userfaultfd** merged in Linux 4.3 (Andrea Arcangeli, Red Hat): missing faults on anonymous memory, `UFFDIO_COPY` and `UFFDIO_ZEROPAGE`; QEMU 2.5 ships post-copy RAM migration (David Gilbert) | Post-copy without a custom kernel | [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html), [QEMU postcopy docs](https://sources.debian.org/src/qemu/1%3A10.0.3%2Bds-2/docs/devel/migration/postcopy.rst) |
| 2017 | Linux 4.11: hugetlbfs and shmem support, and non-cooperative events (fork, remap, remove, unmap; Mike Rapoport) for monitoring processes that don't cooperate | CRIU's lazy restore of ordinary processes | [CRIU UFFD](https://criu.org/UFFD) |
| 2020 | **Write-protect mode** (Peter Xu, Red Hat) for anonymous memory, 5.7: trap writes to pages that exist | Live snapshots of a running VM (copy a page before the guest changes it) | [WP series](https://lore.kernel.org/lkml/20190624074250.GF6279@xz-x1/T/) |
| 2020 to 2021 | **Hardening:** `vm.unprivileged_userfaultfd` sysctl, then `UFFD_USER_MODE_ONLY` (Lokesh Gidra, Google), which lets unprivileged users handle only user-mode faults | Exploits used uffd to stall `copy_from_user()` inside the kernel and widen race windows | [series](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/) |
| 2021 | **Minor faults** and `UFFDIO_CONTINUE` (Axel Rasmussen, Google), 5.13 for hugetlbfs, then shmem | Post-copy for VMs backed by shared memory: data lands in the page cache by another path, the fault only installs the PTE | [v7 patch](https://lkml.iu.edu/hypermail/linux/kernel/2102.2/02886.html) |
| 2022 | `/dev/userfaultfd`: access controlled by file permissions instead of a capability | Lets a VMM get uffd without `CAP_SYS_PTRACE` | [kernel docs](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html) |
| 2023 | `UFFDIO_POISON` (mark a page lost so access gets `SIGBUS`, for post-copy of hardware-poisoned pages); `PAGEMAP_SCAN` with async write-protect (Muhammad Usama Anjum, Collabora) | Cheap dirty tracking for Windows-API emulation and CRIU | [LWN](https://lwn.net/Articles/940767/) |
| 2024 | `UFFDIO_MOVE` (Andrea Arcangeli, Suren Baghdasaryan, Lokesh Gidra) moves pages between ranges without copying, for Android's ART concurrent compacting GC; KVM **guest_memfd** merged (6.8) | uffd outside migration; guest memory that user space can't map | [v6](https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html) |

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

*In plain words: create the descriptor, agree on an API version, register a memory range, then loop: wait for a fault message, get the page's contents from wherever they live, and hand them to the kernel, which installs the page and wakes the thread that faulted.* Opening `/dev/userfaultfd` and issuing `USERFAULTFD_IOC_NEW` gives the same kind of descriptor.

The descriptor supports `poll()`/`epoll`, so one monitor can serve many ranges and processes. A fault from the kernel itself (a `read()` system call writing into a registered buffer) also goes to the monitor unless `UFFD_USER_MODE_ONLY` was set, in which case such faults fail.

### Three Kinds of Fault

| Mode | Fires when | Resolve with | Memory types |
|---|---|---|---|
| `MISSING` | No page exists for the address | `UFFDIO_COPY`, `UFFDIO_ZEROPAGE`, `UFFDIO_MOVE`, `UFFDIO_POISON` | anonymous, shmem, hugetlbfs |
| `WP` (write-protect) | A write hits a page marked uffd-wp | `UFFDIO_WRITEPROTECT` (clear the bit) | anonymous (5.7), shmem and hugetlbfs later |
| `MINOR` | The page is in the page cache but not mapped in this VMA | `UFFDIO_CONTINUE` (map the existing page) | shmem, hugetlbfs |

**Minor mode, concretely.** A VM's RAM is a shmem file mapped twice in the VMM: once for the guest (registered for minor faults) and once as a private "staging" alias. Incoming pages are written through the alias, which puts them in the page cache without touching the guest mapping. When the guest faults on one, the monitor checks that it has arrived and calls `UFFDIO_CONTINUE`, which only installs the PTE: no copy on the fault path ([v7 patch](https://lkml.iu.edu/hypermail/linux/kernel/2102.2/02886.html)).

**Async write-protect.** With `UFFD_FEATURE_WP_ASYNC`, the kernel resolves WP faults itself (clears the bit and lets the write proceed) and just remembers that the page was written; `PAGEMAP_SCAN` on `/proc/pid/pagemap` then reports and re-protects written pages in one ioctl. That is a dirty-page tracker without a monitor thread ([LWN](https://lwn.net/Articles/940767/)).

### Resolving a Fault

```mermaid
sequenceDiagram
    participant G as Guest vCPU thread
    participant K as Kernel fault handler
    participant M as Monitor thread (VMM)
    participant S as Source host / snapshot
    G->>K: touches page, PTE empty
    K->>M: uffd_msg PAGEFAULT(addr), thread sleeps
    M->>S: request page addr
    S-->>M: 4 KiB (or 2 MiB) of data
    M->>K: ioctl UFFDIO_COPY(addr, data)
    K->>K: allocate, copy, install PTE
    K-->>G: wake, retry access, succeeds
```

The ioctls fail with `-EEXIST` if a page is already there, which happens when the background push and a fault race; the monitor treats that as success. `UFFDIO_COPY` can also be called without a pending fault, which is how background pre-paging fills pages before the guest touches them.

### Pre-Copy, Post-Copy and Hybrids

**Pre-copy.** Round 0 sends all of RAM while the guest runs. Each later round sends the pages dirtied during the previous round. With RAM size $V_0$, link bandwidth $B$ and dirty rate $D$, round $i$ sends roughly

$$V_i \approx V_0 \left(\frac{D}{B}\right)^i$$

*Reading:* each round lasts as long as it takes to send the last round's data, and during that time the guest dirties $D/B$ as much again. *Worked example (illustrative):* a 64 GiB VM on a 25 Gb/s link ($B \approx 3.1$ GB/s) with $D = 1$ GB/s: $D/B \approx 0.32$, so rounds send 64, 20.5, 6.6, 2.1, 0.67 GiB. Stopping after the 0.67 GiB round, the final stop-and-copy takes about $0.67 \times 1.07 / 3.1 \approx 0.23$ s of downtime, and the total moved is about 94 GiB, 1.5 times the RAM. If $D \ge B$ the series never shrinks: pre-copy can't converge, and the VMM must either throttle the guest's vCPUs ("auto-converge") or switch to post-copy.

**Post-copy.** Pause the guest, send the vCPU and device state (small), resume on the destination with no RAM, and fetch pages on demand while a background thread pushes the rest in order ([Hines and Gopalan](https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf)). Each page crosses the network exactly once and the migration ends in bounded time. The cost moves to the guest: each first touch of a remote page costs a network round trip plus transfer.

| | Pre-copy | Post-copy | Hybrid (pre-copy, then post-copy) |
|---|---|---|---|
| Total data sent | RAM × (1 + resend factor) | RAM, once | Between the two |
| Downtime | Final dirty set / bandwidth | vCPU and device state only | Small |
| Guest slowdown | Dirty tracking overhead, throttling | Remote faults until warm | Fewer remote faults |
| Converges on write-heavy guests | No | Yes | Yes |
| If source or network dies mid-way | Guest keeps running on source | Guest's memory is split across two hosts; it is lost unless recovery reconnects | Same as post-copy once switched |

**In practice, hybrids win.** QEMU runs some pre-copy rounds and lets the operator (or management stack) switch to post-copy with `migrate_start_postcopy`. Google's production live migration, in use since 2015, moves VMs with a pre-copy "brownout", a short blackout and a post-copy phase for what's left ([Google Cloud blog](https://cloud.google.com/blog/products/gcp/lessons-learned-from-a-year-of-using-live-migration-in-production-on-google-cloud), [VEE 2018](https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale)).

### Post-Copy in QEMU and KVM

QEMU's post-copy ([docs](https://sources.debian.org/src/qemu/1%3A10.0.3%2Bds-2/docs/devel/migration/postcopy.rst), [code](https://qemu.googlesource.com/qemu/+/refs/heads/master/migration/postcopy-ram.c)):

1. Both sides advertise the `postcopy-ram` capability; the destination checks the kernel supports userfaultfd for its memory type.
2. Pre-copy rounds run as usual.
3. On `migrate_start_postcopy`, the source stops the guest, sends device state and the list of pages it already sent ("discard" the ones dirtied since), and the destination registers guest RAM with userfaultfd and starts the vCPUs.
4. A fault thread on the destination reads uffd messages and sends page requests on a return path; pages arriving from the source are placed with `UFFDIO_COPY` (anonymous) or `UFFDIO_CONTINUE` (shared memory, hugepages).
5. Meanwhile the source streams remaining pages in the background. When all have arrived, the destination unregisters and the source's copy is freed.

KVM needs nothing special: a vCPU that touches a missing page faults in the host while KVM resolves the guest-physical address through the host mapping (with GUP), and that host fault is what userfaultfd catches. Huge pages raise the cost of each fault (a 2 MiB hugetlbfs page must arrive whole) unless the VMM uses smaller units, which is one reason Google proposed finer-grained mapping of hugetlb pages and later KVM Userfault.

**Failure handling.** Once post-copy starts, neither host has the whole guest. QEMU added **postcopy recovery**: if the connection drops, both sides pause the guest and wait for a new channel instead of failing ([QEMU docs](https://sources.debian.org/src/qemu/1%3A10.0.3%2Bds-2/docs/devel/migration/postcopy.rst)). A dead source host is still fatal.

### Lazy Restore: CRIU and Firecracker

**CRIU.** `criu restore --lazy-pages` restores the process tree with its memory registered to userfaultfd and hands the descriptors to a `criu lazy-pages` daemon, which serves faults from the image files or, across hosts, from `criu page-server --lazy-pages` on the source. Non-cooperative events (fork, `mremap`, `madvise`) keep the daemon's view of the restored process right ([CRIU lazy-pages](https://criu.org/CLI/cmd/lazy-pages), [CRIU UFFD](https://criu.org/UFFD), [Reber's talk](https://lisas.de/~adrian/lazy-process-migration.pdf)). See [[Checkpoint-Restore for Runtimes]] for how JVMs use CRIU.

**Firecracker.** A snapshot is a VM state file plus a guest memory file. Restore can map the memory file directly (the kernel pages it in), or use the `Uffd` memory backend: Firecracker creates the guest memory, registers it with userfaultfd and sends the descriptor and the memory layout over a Unix socket to an external **page-fault handler** process, which serves faults from the snapshot however it likes (local file, network, deduplicated store) and handles `UFFD_EVENT_REMOVE` when the balloon device frees pages ([Firecracker docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md)). That separation lets a platform prefetch the pages a function usually touches, which is how serverless restores reach tens of milliseconds ([[MicroVMs and Sandboxing]]).

### guest_memfd Breaks the Model

userfaultfd catches faults on **user-space mappings**. Confidential VMs ([[Confidential Computing]]) keep private guest memory in guest_memfd, a file owned by KVM that the VMM can't map, so there is no mapping for userfaultfd to register. Even for non-confidential VMs, KVM increasingly wants guest_memfd for all guest memory (removing guest RAM from the host's direct map hardens against speculative leaks, [[Address Space Isolation]]). Two lines of work:

| Proposal | Idea | State (Dec 2026, to confirm) | Source |
|---|---|---|---|
| **KVM Userfault** (James Houghton, Google) | A memslot flag plus a bitmap of "not yet present" guest pages; a vCPU touching one exits to the VMM with a memory-fault exit, the VMM fetches the page and clears the bit. Works for guest_memfd and avoids host-side uffd contention on very large VMs. | RFC Jul 2024 ("post-copy live migration for guest_memfd"), v3 Jun 2025 | [RFC](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html), [v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html) |
| **userfaultfd for guest_memfd** | Let guest_memfd provide uffd hooks (a `vm_uffd_ops`-style interface) so VMMs that map shared guest_memfd keep using minor and missing faults; motivated by Firecracker snapshot restore | RFC Nov 2025, RFC 17 patches Jan 2026, v2 Mar 2026, v4 Apr 2026 | [RFC 2025](https://lkml.iu.edu/2511.2/01954.html), [RFC 2026](https://lkml.iu.edu/2601.3/04499.html), [v4](https://lkml.iu.edu/2604.0/02489.html) |

## ***Where It Is Now***
---
*As of December 2026, userfaultfd is a mature, widely used API; the open work is making it fit guest_memfd and confidential VMs, and scaling post-copy to very large VMs. (Draft: this section is being checked against primary sources.)*

- **Mainline:** missing, write-protect and minor modes on anonymous, shmem and hugetlbfs memory; `UFFDIO_MOVE`, `UFFDIO_POISON`, `PAGEMAP_SCAN`; `/dev/userfaultfd`. Unprivileged use is limited by `vm.unprivileged_userfaultfd` and `UFFD_USER_MODE_ONLY`.
- **guest_memfd + uffd:** the series reached v4 in April 2026 (see table above).
- **KVM Userfault:** v3 in June 2025.
- **Users:** QEMU post-copy with recovery and a preempt channel; Google Cloud live migration; Firecracker and other microVM snapshot restore; CRIU; Android ART's GC.

## ***Trade-offs & Open Problems***
---
*Post-copy trades a bounded migration for a fragile one: the guest runs at the mercy of the network until the last page arrives. userfaultfd itself trades flexibility for a context switch per fault and a tool attackers like.*

| Choice | Gives | Costs |
|---|---|---|
| Pre-copy only | Safe: source keeps a full copy until the end | May never converge; resends pages; dirty tracking overhead |
| Post-copy | Bounded time; each page sent once | Remote-fault latency; guest lost if source dies |
| Hybrid | Short downtime and bounded time | Both mechanisms to maintain; switch-over policy |
| uffd missing mode + `UFFDIO_COPY` | Works on any anonymous memory | A copy and two context switches per fault |
| uffd minor mode + `UFFDIO_CONTINUE` | No copy on the fault path | Needs shmem or hugetlbfs backing |
| KVM Userfault | Works with guest_memfd; per-vCPU exits scale | KVM-specific; VMM must handle every exit |

**Open problems:**
- **Fault cost at scale.** Every uffd fault is a sleep, a wakeup and a user-space round trip; with hundreds of vCPUs faulting at once, the single wait queue and monitor become the bottleneck (one motivation for KVM Userfault).
- **Huge pages.** A 1 GiB or 2 MiB page has to arrive whole before the guest can use any byte of it; splitting mappings is hard for hugetlb ([[Huge Pages and Folios]]).
- **Confidential VMs.** Private memory is encrypted with a per-VM key; migrating it needs the CPU vendor's firmware to re-encrypt for the target, and post-copy for private pages needs those firmware calls on the fault path.
- **Devices.** Passthrough devices DMA into guest memory without faulting, so their memory must be present (pinned) before the guest resumes ([[Page Migration and Long-Term Pinning]]); post-copy and vfio don't mix without IOMMU page faults.
- **Security.** uffd lets an attacker freeze a kernel thread at a chosen `copy_from_user()`; distributions disable unprivileged use, and sandboxes ([[MicroVMs and Sandboxing]], seccomp in [[Containers, Namespaces and cgroups]]) often block the syscall.

## ***Resources***
---
*Start with the kernel's userfaultfd admin guide, then Clark et al. and Hines and Gopalan for the migration designs, then QEMU's postcopy docs and Firecracker's page-fault handler guide for real implementations.*

**Kernel and project documentation**
- [userfaultfd admin guide (7.2)](https://kernel.org/doc/html/v7.2/admin-guide/mm/userfaultfd.html).
- [QEMU post-copy migration docs](https://sources.debian.org/src/qemu/1%3A10.0.3%2Bds-2/docs/devel/migration/postcopy.rst) and [postcopy-ram.c](https://qemu.googlesource.com/qemu/+/refs/heads/master/migration/postcopy-ram.c).
- [Firecracker: handling page faults on snapshot resume](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md).
- [CRIU lazy-pages](https://criu.org/CLI/cmd/lazy-pages) and [CRIU UFFD](https://criu.org/UFFD).

**Papers and talks**
- [Live Migration of Virtual Machines](https://www.usenix.org/legacy/events/nsdi05/tech/clark.html): Clark et al., NSDI 2005.
- [Post-Copy Live Migration of Virtual Machines](https://none.cs.umass.edu/~shenoy/courses/spring18/readings/hines09postcopy_osr.pdf): Hines, Deshpande, Gopalan; [project page](https://kartikgopalan.github.io/projects/postcopy.html).
- [VM Live Migration At Scale](https://conf.researchr.org/event/vee-2018/vee-2018-research-papers-vm-live-migration-at-scale): Ruprecht et al. (Google), VEE 2018; [Google Cloud blog](https://cloud.google.com/blog/products/gcp/lessons-learned-from-a-year-of-using-live-migration-in-production-on-google-cloud).
- [Lazy process migration](https://lisas.de/~adrian/lazy-process-migration.pdf): Adrian Reber.

**Kernel series**
- [userfaultfd: write protection support v5](https://lore.kernel.org/lkml/20190624074250.GF6279@xz-x1/T/) (Peter Xu).
- [userfaultfd: add minor fault registration mode](https://lkml.iu.edu/hypermail/linux/kernel/2102.2/02886.html) (Axel Rasmussen).
- [Control over userfaultfd kernel-fault handling](https://lore.kernel.org/lkml/20201026210052.3775167-2-lokeshgidra@google.com/t/) (Lokesh Gidra).
- [PAGEMAP_SCAN (LWN)](https://lwn.net/Articles/940767/).
- [userfaultfd move option v6](https://lkml.iu.edu/hypermail/linux/kernel/2312.0/06350.html).
- [KVM: Post-copy live migration for guest_memfd (RFC)](https://lkml.iu.edu/hypermail/linux/kernel/2407.1/04583.html) and [KVM Userfault v3](https://lkml.indiana.edu/hypermail/linux/kernel/2506.2/03663.html) (James Houghton).
- [mm, kvm: allow uffd support in guest_memfd v4](https://lkml.iu.edu/2604.0/02489.html).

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
- [[Checkpoint-Restore for Runtimes]]: CRIU and JVM checkpoint/restore.
- [[Checkpointing]]: checkpointing in distributed systems.
- [[Containers, Namespaces and cgroups]]: seccomp policies that block userfaultfd.
- [[Address Space Isolation]]: removing guest memory from the host direct map.
