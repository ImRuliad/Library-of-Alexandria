---
tags:
  - operating-systems
  - concurrency
  - rseq
  - restartable-sequences
  - per-cpu
  - tcmalloc
  - glibc
  - linux
status: complete
sources:
  - https://docs.kernel.org/7.2/userspace-api/rseq.html
  - https://www.kernel.org/doc/html/v7.2/_sources/userspace-api/rseq.rst.txt
  - https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/rseq.html
  - https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html
  - https://www.sourceware.org/glibc/manual/2.42/html_node/Restartable-Sequences.html
  - https://google.github.io/tcmalloc/rseq.html
  - https://lwn.net/Articles/650333
  - https://lwn.net/Articles/883104
  - https://lwn.net/Articles/946870/
  - https://lwn.net/Articles/1033955/
  - https://lwn.net/Articles/1042286
  - https://lwn.net/Articles/1070072/
  - https://lwn.net/Articles/1092555/
  - https://developers.redhat.com/articles/2022/12/22/restartable-sequences-support-glibc-rhel-9
  - https://www.phoronix.com/news/RSEQ-Improvements-Linux-6.3
  - https://phoronix.com/news/linux-7.0-scheduler
  - https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00080.html
  - https://lkml.iu.edu/2511.2/00368.html
  - https://lkml.iu.edu/2602.2/07723.html
  - https://lkml.iu.edu/2605.0/05749.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Per-CPU Data and Why User Space Can't Just Disable Preemption|Per-CPU Data and Why User Space Can't Just Disable Preemption]]
    - [[#Restartable Means Commit Last|Restartable Means Commit Last]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The rseq Area|The rseq Area]]
    - [[#Critical Section Descriptors and the Abort Signature|Critical Section Descriptors and the Abort Signature]]
    - [[#What the Kernel Does on the Way Back to User Space|What the Kernel Does on the Way Back to User Space]]
    - [[#Example - A Per-CPU Counter|Example - A Per-CPU Counter]]
    - [[#glibc Registration and Sharing the Area|glibc Registration and Sharing the Area]]
    - [[#TCMalloc's Per-CPU Caches|TCMalloc's Per-CPU Caches]]
    - [[#Concurrency IDs (mm_cid)|Concurrency IDs (mm_cid)]]
    - [[#Reaching Other CPUs - the rseq Fence|Reaching Other CPUs - the rseq Fence]]
    - [[#Time-Slice Extension|Time-Slice Extension]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Restartable sequences (rseq) let user-space code update per-CPU data without locks or atomic instructions. A thread registers a small shared area with the kernel; the kernel keeps the current CPU number in it and, if the thread is preempted, migrated or signalled inside a registered critical section, jumps it to an abort handler so it can retry.*

- **The trick:** split an update into a restartable "prepare" phase and **one final committing store**. If anything interrupts the thread before that store, the kernel moves the instruction pointer to an abort handler; if not, the store makes the update visible. On the thread's own CPU this is as good as atomic, at the cost of plain loads and stores ([LWN, 2015](https://lwn.net/Articles/650333); [man rseq(2)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html)).
- **The shared area** (`struct rseq`) also gives cheap reads of the current CPU, NUMA node and a compact per-process **concurrency ID** (`mm_cid`). glibc has registered it for every thread since 2.35 (Feb 2022) and uses it for `sched_getcpu()` ([LWN, 2022](https://lwn.net/Articles/883104)).
- **Users:** TCMalloc's per-CPU caches are the flagship ([TCMalloc rseq doc](https://google.github.io/tcmalloc/rseq.html)); librseq offers per-CPU counters, lists and spinlocks ([LWN, 2023](https://lwn.net/Articles/946870/)).
- **Where it is now (Dec 2026):** Linux 6.19 rewrote rseq and mm_cid for speed (about +15% on a PostgreSQL benchmark); that broke TCMalloc, which depended on undocumented behaviour; since May 2026 the kernel runs a slow **legacy mode** for old 32-byte registrations and a fast **V2 mode** for registrations of at least the advertised feature size (33 bytes, 64-byte aligned). V2 also carries Linux 7.0's **time-slice extension** ([LWN, Apr 2026](https://lwn.net/Articles/1070072/); [commit, May 2026](https://lkml.iu.edu/2605.0/05749.html)).

## ***The Problem***
---
*Shared data structures in multithreaded programs need synchronisation, and even uncontended atomics cost tens of cycles and bounce cache lines between cores. Per-CPU data avoids sharing, but user space has no way to stop the kernel from preempting or migrating it in the middle of an update.*

Take a per-CPU linked-list push in user space:

1. Read the current CPU number, `cpu`.
2. Read `head[cpu]`.
3. Set `node->next = head[cpu]`.
4. Store `head[cpu] = node`.

If the thread is **preempted** between steps 2 and 4 and another thread on the same CPU pushes, step 4 overwrites that push and an item is lost. If the thread is **migrated** after step 1, it updates another CPU's list while a thread there does the same. The kernel solves this for itself with `preempt_disable()`; user space cannot ([LWN, 2015](https://lwn.net/Articles/650333)).

| Option | Correct? | Fast-path cost |
|---|---|---|
| One global lock | Yes | Lock and unlock, plus contention on one cache line ([[Locks and Synchronization]]) |
| Per-CPU data plus compare-and-swap | Yes | One atomic read-modify-write per operation; still needs a CPU number ([[Lock-Free Data Structures and Memory Ordering]]) |
| Per-thread data ([[Thread-Local Storage]]) | Yes | Plain stores, but memory grows with thread count, not core count |
| Per-CPU data with plain stores | **No**, unless preemption and migration are handled | Plain loads and stores |
| **Per-CPU data with rseq** | Yes | Plain loads and stores, plus registering a descriptor |

The goal: the last row's speed with the correctness of the first. Per-CPU caches are also smaller than per-thread ones when threads outnumber cores, which matters for allocators ([[Memory Allocators]]).

## ***Foundations***
---
*Two ideas: per-CPU data is cheap only if nothing else touches it mid-update, and an update is safe to restart if all its effects before the last store can be thrown away.*

#### **Per-CPU Data and Why User Space Can't Just Disable Preemption**

Inside the kernel, per-CPU variables are the standard tool for scalable counters and caches: code disables preemption, touches `this_cpu`'s copy and re-enables it ([[Read-Copy-Update (RCU)]] and the slab allocator's per-CPU sheaves work the same way, see [[Memory Allocators]]). User space cannot disable preemption; a thread can be descheduled after any instruction by the timer tick, an interrupt or a signal ([[Interrupts and Exceptions]], [[Signals and IPC]], [[CPU Scheduling]]).

rseq turns the problem around. Instead of preventing interruption, it **detects** it: the kernel already knows, every time it returns to user space, whether the thread was preempted, migrated or is about to run a signal handler. rseq asks the kernel to use that knowledge to restart the interrupted operation.

#### **Restartable Means Commit Last**

An operation is restartable if every step before the last can be repeated or abandoned with no visible effect. The last step is a **single store** that publishes the result. TCMalloc's design doc states the rule: everything except the final committing store must be safe to repeat ([TCMalloc rseq doc](https://google.github.io/tcmalloc/rseq.html)).

- **Before the commit:** read the CPU number, read per-CPU state, compute, maybe write scratch data the commit will make visible (TCMalloc writes the freed object into its slot, then commits by bumping the index).
- **The commit:** one store instruction. Because the kernel only interrupts between instructions, the store either happened or it did not.
- **After the commit:** nothing that must be undone.

Critical sections are written in assembly, so the compiler can't move or split the commit, and a thread has at most one active section ([man rseq(2)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html)).

## ***How We Got Here***
---
*Google used restartable per-CPU operations internally for years; Paul Turner and Mathieu Desnoyers turned that into a mainline ABI in 2018. glibc adopted it in 2022, and 2025-2026 brought a big performance rewrite, a compatibility fight with TCMalloc, and time-slice extension on top.*

```mermaid
timeline
    title Restartable sequences
    2013 : Per-CPU atomics discussed at Linux Plumbers (Google)
    2015 : Paul Turner posts restartable sequences; Desnoyers posts a competing series
    2018 : rseq() merged in Linux 4.18 (Desnoyers)
    2020 : membarrier RSEQ fence (5.10); TCMalloc vs glibc registration talks
    2022 : glibc 2.35 registers rseq for every thread; restart-control flags deprecated
    2023 : Linux 6.3 adds node_id, mm_cid and an extensible ABI
    2025 : Gleixner rewrites rseq and mm_cid for 6.19
    2026 : Time-slice extension in 7.0; TCMalloc regression; legacy and V2 modes split
```

| When | What | Why it mattered |
|---|---|---|
| 2013-2015 | Google's per-CPU atomics, discussed at LPC 2013; Paul Turner posts restartable sequences in June 2015 after Desnoyers posts a similar series ([LWN, 2015](https://lwn.net/Articles/650333)) | Google was already running it internally; the upstream question was the interface |
| Aug 2018 | `rseq()` system call in Linux 4.18 ([LWN, 2025](https://lwn.net/Articles/1033955/)) | One registered area per thread, assembly critical sections |
| 2020 | `MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ` in 5.10 ([LWN, 2023](https://lwn.net/Articles/946870/)) | A way for one thread to abort critical sections running on other CPUs |
| Feb 2022 | glibc 2.35 registers rseq for every thread, exports `__rseq_offset`, `__rseq_size`, `__rseq_flags`, and uses it for `sched_getcpu()` ([LWN, 2022](https://lwn.net/Articles/883104)) | rseq goes from niche to "every thread on most distributions"; other users must share glibc's area |
| 2022 | The per-section `RSEQ_CS_FLAG_NO_RESTART_ON_*` flags deprecated (6.0 per [LWN, 2025](https://lwn.net/Articles/1033955/); the man page says 6.1) | Simplified the kernel side |
| 2023 | Linux 6.3: `node_id`, `mm_cid`, and an extensible area sized by `AT_RSEQ_FEATURE_SIZE` ([Phoronix](https://www.phoronix.com/news/RSEQ-Improvements-Linux-6.3); [LWN, 2023](https://lwn.net/Articles/946870/)) | Faster `getcpu()`; per-CPU structures sized to real concurrency |
| 2025 | Jens Axboe measures rseq at "2-3% of overall CPU time"; Gleixner reworks it ([LWN, 2025](https://lwn.net/Articles/1033955/)); merged for 6.19 ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00080.html)) | glibc's always-on registration made rseq's overhead everyone's problem |
| Apr 2026 | Time-slice extension merged for 7.0 ([Phoronix](https://phoronix.com/news/linux-7.0-scheduler)); TCMalloc breakage reported ([LWN](https://lwn.net/Articles/1070072/)) | rseq becomes a channel to the scheduler; Hyrum's Law bites |
| May 2026 | Legacy vs optimized V2 modes, chosen by registration size ([commit](https://lkml.iu.edu/2605.0/05749.html)) | Old binaries keep old behaviour; new glibc gets the speed |

## ***How It Works***
---
*Each thread registers one `struct rseq`. To run a critical section it stores a pointer to a read-only descriptor into that area; on return to user space after preemption or before a signal, the kernel checks the descriptor and, if the thread was inside the section, jumps to the abort handler.*

#### **The rseq Area**

`struct rseq` lives in user memory (inside glibc's thread control block, at `__rseq_offset` from the thread pointer). The kernel writes the ID fields; user space writes `rseq_cs` and, in 7.0+, `slice_ctrl.request` ([man rseq(2)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html); [7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html); [slice_ctrl patch](https://lkml.iu.edu/2511.2/00368.html)).

```mermaid
packet-beta
  title struct rseq (V2 feature size 33 bytes, 64-byte aligned)
  0-31: "cpu_id_start (u32)"
  32-63: "cpu_id (u32)"
  64-127: "rseq_cs (u64 pointer)"
  128-159: "flags (u32)"
  160-191: "node_id (u32, 6.3)"
  192-223: "mm_cid (u32, 6.3)"
  224-255: "slice_ctrl (u32, 7.0)"
  256-263: "reserved (u8)"
```

| Field | Bytes | Written by | Meaning |
|---|---|---|---|
| `cpu_id_start` | 0-3 | Kernel | Current CPU, always a valid number (starts at a possible CPU, typically 0) |
| `cpu_id` | 4-7 | Kernel | Current CPU, or -1 / -2 if not registered |
| `rseq_cs` | 8-15 | User | Pointer to the active critical-section descriptor, or 0 |
| `flags` | 16-19 | Kernel bits | Old restart-control flags (deprecated); slice-extension available/enabled bits |
| `node_id` | 20-23 | Kernel | Current NUMA node ([[NUMA]]) |
| `mm_cid` | 24-27 | Kernel | Concurrency ID, unique among the process's running threads |
| `slice_ctrl` | 28-31 | Both | `request` byte (user), `granted` byte (kernel) |
| reserved | 32 | - | Makes the feature size 33, not 32, so the kernel can tell new registrations from old ones ([commit](https://lkml.iu.edu/2602.2/07723.html)) |

The original area was 32 bytes with only the first 20 active. Size and alignment are advertised through the auxiliary vector: `getauxval(AT_RSEQ_FEATURE_SIZE)` and `getauxval(AT_RSEQ_ALIGN)` ([7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html)).

#### **Critical Section Descriptors and the Abort Signature**

A critical section is described by a read-only `struct rseq_cs` ([man rseq(2)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html)):

```c
struct rseq_cs {
    __u32 version;            /* 0 */
    __u32 flags;              /* deprecated, must be 0 */
    __u64 start_ip;           /* first instruction of the section */
    __u64 post_commit_offset; /* length: start_ip + this = just past the commit */
    __u64 abort_ip;           /* where to go if interrupted */
} __attribute__((aligned(32)));
```

In plain words: the section is the half-open address range `[start_ip, start_ip + post_commit_offset)`. The commit store is the last instruction in that range. If the thread is stopped anywhere inside it, it resumes at `abort_ip` instead.

The `rseq()` call takes a 32-bit **signature**. The 4 bytes just before every abort handler must equal it, or the kernel kills the process. This stops a memory-corruption bug that controls `abort_ip` from redirecting execution to arbitrary code ([TCMalloc rseq doc](https://google.github.io/tcmalloc/rseq.html)). glibc defines `RSEQ_SIG` per architecture; on x86 TCMalloc emits it inside a harmless `nopl` instruction so it never executes as real code.

Rules: no system calls inside a section (the process may get `SIGSEGV`), only the owning thread writes its area, and the area can be freed only after unregistering or thread exit ([man rseq(2)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html)).

#### **What the Kernel Does on the Way Back to User Space**

```mermaid
sequenceDiagram
    participant T as Thread (user space)
    participant K as Kernel
    T->>T: rseq_cs = &desc (start of attempt)
    T->>T: cpu = rseq.cpu_id_start; load per-CPU state
    Note over T,K: timer interrupt, preemption or migration
    K->>K: schedule other tasks; thread later resumes
    K->>K: exit to user mode: event pending?
    K->>T: read rseq_cs; IP in [start_ip, start_ip+len)?
    K->>K: check 4-byte signature before abort_ip
    K->>T: clear rseq_cs, update cpu_id fields, set IP = abort_ip
    T->>T: abort handler jumps back to restart
    T->>T: commit store succeeds uninterrupted
```

- **Events that trigger the check:** preemption, migration and signal delivery. In V2 mode the `rseq_cs` check runs only when user space was interrupted and scheduled out, or before delivering a signal; legacy mode checks after every context switch ([7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html)).
- **ID fields:** legacy mode rewrites `cpu_id_start`, `cpu_id`, `node_id` and `mm_cid` after every context switch and before every signal; V2 writes them only when they change ([commit](https://lkml.iu.edu/2605.0/05749.html)).
- **Invalid descriptors** (bad range, wrong signature) kill the process with `SIGSEGV`.
- **Implementation:** since 6.19 the fast path is inlined into the generic exit-to-user code with its own `TIF_RSEQ` flag; only faults and errors go to the slower `TIF_NOTIFY_RESUME` handler ([6.19 pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00080.html)). See [[System Calls and the User-Kernel Boundary]] for the exit path.

#### **Example - A Per-CPU Counter**

A per-CPU counter in C-flavoured pseudo-code. The real section is assembly, because the compiler must emit exactly one commit store at the end of a known address range:

```c
/* counters: one 64-bit slot per CPU, each on its own cache line */
struct { _Alignas(64) uint64_t v; } counters[NCPUS];

void inc(void) {
restart:
    rseq->rseq_cs = (uintptr_t)&inc_cs;      /* arm the section     */
start:                                        /* inc_cs.start_ip     */
    uint32_t cpu = rseq->cpu_id_start;        /* where am I?         */
    uint64_t n = counters[cpu].v + 1;         /* prepare             */
    counters[cpu].v = n;                      /* COMMIT: one store   */
post_commit:                                  /* start_ip + offset   */
    return;
    /* RSEQ_SIG (4 bytes) */
abort:                                        /* inc_cs.abort_ip     */
    goto restart;
}
```

Reading it line by line: the thread publishes which section it is in, reads its CPU, computes the new value, and writes it with one store. If it is preempted after reading `cpu` and another thread on that CPU increments first, the kernel sends this thread to `abort` before it can store a stale value. To read the total, a reader sums every slot. That is fine for counters that are written often and read rarely ([LWN, 2023](https://lwn.net/Articles/946870/)).

**Worked cost comparison.** A shared atomic counter hit by 64 threads on 64 cores bounces one cache line among 64 cores on every increment. The per-CPU version writes 64 different lines, each staying in one core's cache. With 64-byte slots, the memory cost is $M = N_{\text{slots}} \times 64$ bytes: $64 \times 64 = 4{,}096$ bytes on a 64-CPU box, or $8 \times 64 = 512$ bytes if the process has only 8 threads and indexes by `mm_cid` instead of CPU (see below).

#### **glibc Registration and Sharing the Area**

The kernel allows **one** registered area per thread. Since glibc 2.35, glibc registers it during thread start-up, before user code runs, so programs that call `rseq()` themselves get `EBUSY` and must use glibc's area instead ([Red Hat, 2022](https://developers.redhat.com/articles/2022/12/22/restartable-sequences-support-glibc-rhel-9); [LWN, 2022](https://lwn.net/Articles/883104)):

| Symbol | Meaning |
|---|---|
| `__rseq_offset` | Offset from the thread pointer (`%fs` base on x86-64) to the area; same for all threads ([[Thread-Local Storage]]) |
| `__rseq_size` | Registered size; 0 if registration failed or was disabled. At least 20 on success; older glibc reported 32 even when only 20 bytes were active |
| `__rseq_flags` | Registration flags, currently 0 |
| `RSEQ_SIG` | Per-architecture signature macro for abort handlers |

([glibc manual](https://www.sourceware.org/glibc/manual/2.42/html_node/Restartable-Sequences.html)). The tunable `GLIBC_TUNABLES=glibc.pthread.rseq=0` turns glibc's registration off; RHEL kept it for compatibility with early adopters such as TCMalloc and with checkpoint tools ([Red Hat](https://developers.redhat.com/articles/2022/12/22/restartable-sequences-support-glibc-rhel-9)). glibc's own uses: `sched_getcpu()` reads `cpu_id` instead of making a system call, which on AArch64 (no vDSO `getcpu`) was the main motivation; Red Hat found it "slightly faster" than the vDSO path on other architectures.

#### **TCMalloc's Per-CPU Caches**

TCMalloc's per-CPU mode is the most-cited rseq user ([TCMalloc rseq doc](https://google.github.io/tcmalloc/rseq.html)):

- **Layout:** an array of slabs, one per (virtual) CPU. Each slab starts with one 8-byte header per size class holding two 16-bit offsets, `current` and `end`, followed by arrays of pointers to free objects. The default shift of 18 (256 KiB per CPU) caches "nearly 32K objects per CPU".
- **Pop (malloc):** read the object at `current - 1`, then commit by storing `current - 1`.
- **Push (free):** write the object pointer into slot `current`, then commit by storing `current + 1`. If preempted after the first store, the retry simply overwrites that slot, which is why only the index update counts.
- **Cross-CPU work** (resizing a CPU's cache, draining idle ones) uses the rseq fence below to stop sections on the target CPU first.
- **The undocumented trick:** TCMalloc caches its slab pointer in a thread-local that overlaps `cpu_id_start`, with the top bit set. The kernel's rewrite of `cpu_id_start` after any context switch wiped the cached pointer, which TCMalloc used as an "I was interrupted" signal. Its own doc admits `cpu_id_start` is then "unusable for its original purpose". This is the behaviour 6.19 removed (see Where It Is Now).

#### **Concurrency IDs (mm_cid)**

Indexing per-CPU data by CPU number wastes memory when a process has few threads on a big machine: an 8-thread process on 256 CPUs needs 256 slabs. Linux 6.3 added `mm_cid`, a small integer the scheduler assigns per process so that no two of its **concurrently running** threads share one. Gleixner's 2025 rewrite states the ABI rules ([LKML via LWN](https://lwn.net/Articles/1042286)):

1. The same CID is never used by two tasks running in user space at the same time.
2. The CID space never exceeds the number of possible CPUs.

The ideal space is

$$\text{CIDs} = \min(n_{\text{threads}}, n_{\text{cpus allowed}})$$

In words: a process never needs more IDs than it has threads, or than it has CPUs to run them on. Example: a 12-thread process pinned to 8 CPUs needs at most $\min(12, 8) = 8$ IDs, so per-CID arrays need 8 entries, not 256.

The 6.19 rewrite gives each task its own CID while threads ≤ allowed CPUs, and switches to CPUs owning CIDs (lent to whichever task runs) when threads outnumber CPUs. Mode switches happen at fork and exit, so the context-switch path is nearly free. On a thread create/teardown benchmark it raised throughput 30-35% ([cover letter](https://lwn.net/Articles/1042286)). Gleixner also found that neither glibc nor the community versions of tcmalloc or jemalloc used `mm_cid`, and questioned why it is always on.

#### **Reaching Other CPUs - the rseq Fence**

rseq only protects a CPU from its own threads. To touch another CPU's data (sum counters exactly, resize a cache, swap a whole structure), a manager thread calls `membarrier(MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ, ...)` (5.10+). It issues a memory barrier on the target CPUs **and aborts any rseq section running there**. After it returns, the manager has exclusive access to the old data ([LWN, 2023](https://lwn.net/Articles/946870/)). Desnoyers' per-CPU spinlock uses this: the local CPU takes its lock inside a section with plain stores; a remote taker sets a "remote" bit and fences, after which everyone falls back to compare-and-swap.

#### **Time-Slice Extension**

Linux 7.0 (April 2026) uses the rseq area for a different job: a thread holding a user-space lock can ask the scheduler not to preempt it for a few microseconds ([Phoronix](https://phoronix.com/news/linux-7.0-scheduler); [7.2 docs](https://www.kernel.org/doc/html/v7.2/_sources/userspace-api/rseq.rst.txt)):

1. Opt in once: `prctl(PR_RSEQ_SLICE_EXTENSION, PR_RSEQ_SLICE_EXTENSION_SET, PR_RSEQ_SLICE_EXT_ENABLE, 0, 0)`. This needs a V2 registration.
2. On entering the critical section, set `rseq->slice_ctrl.request = 1`.
3. If a reschedule is due, the kernel may grant extra time instead: it clears `request`, sets `granted = 1` and arms a timer.
4. On leaving, clear `request`; if `granted` is set, call `rseq_slice_yield()` to give the CPU back.

The extension defaults to 5 µs (also the minimum) and can be raised to 50 µs through debugfs (`rseq/slice_ext_nsec`). Any other system call during a grant revokes it; inconsistent flags get `SIGSEGV`. It complements kernel-side proxy execution as a fix for lock-holder preemption ([[CPU Scheduling]], [[Locks and Synchronization]]).

## ***Where It Is Now***
---
*As of December 2026: rseq is everywhere because glibc registers it, it is much cheaper since 6.19, and the kernel now has two behaviours chosen by registration size. The TCMalloc episode is the defining story of the year.*

| Date | Event | Detail |
|---|---|---|
| Aug 2025 | Gleixner's first rseq fixes | Stale event bits caused spurious restarts; removed the deprecated per-section flags; system calls inside a section no longer get special handling outside debug mode ([LWN](https://lwn.net/Articles/1033955/)) |
| Oct 2025 | mm_cid rewrite posted | sysbench PostgreSQL: 89,024 tps on 6.17, 102,124 (+14.7%) with the rseq rework, 105,240 (+3.1% more) with the CID rework ([cover letter](https://lwn.net/Articles/1042286)) |
| Dec 2025 | Both merged for 6.19 | Fixes a 3-4% I/O benchmark regression caused by glibc's registration; adds `rseq_debug=` and debugfs stats ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00080.html)) |
| Feb 2026 | Feature size becomes 33 | A reserved byte so a new registration can never be mistaken for the old 32-byte one ([commit](https://lkml.iu.edu/2602.2/07723.html)) |
| Apr 2026 | 7.0 ships time-slice extension; TCMalloc regression reported | Mathias Stearn reports TCMalloc broken by the 6.19 change to `cpu_id_start`; Torvalds rules it "clearly violates our regression rules" over Gleixner's objection ([LWN](https://lwn.net/Articles/1070072/)) |
| May 2026 | Legacy and V2 modes | Optimizations first reverted, then re-enabled only for registrations larger than 32 bytes; stable backports ([commit](https://lkml.iu.edu/2605.0/05749.html)) |
| Sep 2026 | "RSEQ operations" RFC | Olivier Dion proposes `PR_RSEQ_OP`: up to 2,048 user-defined reset operations the kernel runs on every return to user space, to give TCMalloc its signal without the global cost. Florian Weimer worried it would become "another bytecode interpreter" ([LWN](https://lwn.net/Articles/1092555/)) |
| Dec 2026 | State of docs | The 7.4-rc2 rseq document covers critical sections, IDs, V2 mode and time-slice extension; RSEQ operations are not in it ([7.4-rc2 docs](https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/rseq.html)) |

**The two modes today** ([7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html); [commit](https://lkml.iu.edu/2605.0/05749.html)):

| Behaviour | Legacy (32-byte registration) | Optimized V2 (≥ `AT_RSEQ_FEATURE_SIZE`) |
|---|---|---|
| ID fields | Rewritten after every context switch and before every signal | Written only when they change |
| `rseq_cs` check | After every context switch | Only if interrupted and scheduled out, or before a signal |
| Read-only fields | Enforced only in debug mode | Enforced; writing them kills the process |
| Time-slice extension | No | Yes |
| Who gets it | Old glibc, TCMalloc (its overlay prevents 64-byte alignment) | glibc versions that read the feature size (2.41+ per LWN) on generic-entry architectures |

The irony: the kernel documentation itself says legacy mode stays slow because "some users depend on its behaviour", the same users whose overwriting of `cpu_id_start` "renders RSEQ incompatible with the intended usage" ([7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html)).

## ***Trade-offs & Open Problems***
---
*rseq is very fast but very hard to use directly, and its success made it a shared global resource whose every side effect is now part of the ABI.*

- **Assembly only.** Every critical section is hand-written per architecture; the kernel docs say the ABI is "unfortunately only available in the code and selftests" ([7.2 docs](https://docs.kernel.org/7.2/userspace-api/rseq.html)). Libraries (librseq, TCMalloc's macros) hide this, but there is no compiler support.
- **One area per thread.** glibc owns it by default, so every other user has to cooperate through `__rseq_offset`, or turn glibc's use off and lose its benefits ([Red Hat](https://developers.redhat.com/articles/2022/12/22/restartable-sequences-support-glibc-rhel-9)).
- **Hyrum's Law.** A performance fix that kept the documented ABI still broke a major user; the kernel now carries two behaviours, and new features (time-slice extension) are V2-only ([LWN](https://lwn.net/Articles/1070072/)). Gleixner warned this lets one user hold a shared interface hostage.
- **Cost for everyone vs benefit for a few.** Because glibc registers for every thread, rseq overhead showed up as 2-4% in unrelated workloads until 6.19 ([LWN, 2025](https://lwn.net/Articles/1033955/)).
- **Remote access needs a fence.** Exact reads of per-CPU data or reconfiguration need `membarrier`, which interrupts other CPUs; frequent remote work erodes the win ([LWN, 2023](https://lwn.net/Articles/946870/)).
- **Per-CPU vs per-CID vs per-thread.** CPU indexing wastes memory for small processes on big machines; `mm_cid` fixes that but is little used and constrains the scheduler ([cover letter](https://lwn.net/Articles/1042286)).
- **Debuggers and tools.** Valgrind returns `ENOSYS` (so glibc skips registration) and rr emulates rseq ([LWN, 2022](https://lwn.net/Articles/883104)).
- **Interface growth.** The RSEQ operations proposal shows pressure to turn the area into a general "do this on return to user space" mechanism, close to what BPF does but without needing privilege ([LWN](https://lwn.net/Articles/1092555/)).

## ***Resources***
---
*Kernel docs and the man page for the ABI, TCMalloc's doc for the best worked example, LWN for history and the 2025-2026 changes.*

**ABI and documentation**
- [Restartable Sequences, kernel docs 7.2](https://docs.kernel.org/7.2/userspace-api/rseq.html) and [source text](https://www.kernel.org/doc/html/v7.2/_sources/userspace-api/rseq.rst.txt): V2 mode and time-slice extension.
- [Restartable Sequences, 7.4-rc2](https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/rseq.html).
- [rseq(2) man page (librseq)](https://manpages.opensuse.org/Tumbleweed/librseq-devel/rseq.2.en.html): struct layouts and rules.
- [glibc manual: Restartable Sequences](https://www.sourceware.org/glibc/manual/2.42/html_node/Restartable-Sequences.html).

**Users**
- [TCMalloc: rseq](https://google.github.io/tcmalloc/rseq.html): per-CPU slabs, commit rules, the `cpu_id_start` overlay.
- [Restartable sequences support in glibc for RHEL 9](https://developers.redhat.com/articles/2022/12/22/restartable-sequences-support-glibc-rhel-9): Red Hat.
- [Improving C-library scalability with restartable sequences](https://lwn.net/Articles/946870/): Desnoyers at GNU Cauldron 2023; fence, per-CPU spinlock, librseq.

**History and 2025-2026 changes**
- [Restartable sequences](https://lwn.net/Articles/650333): LWN, July 2015.
- [Restartable sequences and glibc 2.35](https://lwn.net/Articles/883104): LWN, Jan 2022.
- [RSEQ improvements for Linux 6.3](https://www.phoronix.com/news/RSEQ-Improvements-Linux-6.3): Phoronix.
- [Bringing restartable sequences out of the niche](https://lwn.net/Articles/1033955/): LWN, Aug 2025.
- [sched: Rewrite MM CID management](https://lwn.net/Articles/1042286): Gleixner's cover letter with benchmarks.
- [core/rseq for v6.19-rc1](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00080.html): the merged rewrite.
- [rseq: Add fields and constants for time slice extension](https://lkml.iu.edu/2511.2/00368.html) and [Linux 7.0 scheduler updates](https://phoronix.com/news/linux-7.0-scheduler).
- [rseq: slice ext: Ensure rseq feature size differs from original rseq size](https://lkml.iu.edu/2602.2/07723.html).
- [Restartable sequences, TCMalloc, and Hyrum's Law](https://lwn.net/Articles/1070072/): LWN, Apr 2026.
- [rseq: Reenable performance optimizations conditionally](https://lkml.iu.edu/2605.0/05749.html): the legacy/V2 split.
- [Fixing the TCMalloc regression with RSEQ operations](https://lwn.net/Articles/1092555/): LWN, Sep 2026.

## ***Related Notes***
---
*Where the area lives, who schedules the thread, and the data structures rseq makes cheaper.*

- [[Thread-Local Storage]] — The thread pointer and TCB that hold glibc's rseq area at `__rseq_offset`.
- [[CPU Scheduling]] — Preemption and migration trigger aborts; time-slice extension and proxy execution.
- [[Memory Allocators]] — Per-CPU caches in TCMalloc; the kernel's per-CPU sheaves are the in-kernel analogue.
- [[Lock-Free Data Structures and Memory Ordering]] — The atomic-instruction alternative rseq avoids on the fast path.
- [[Locks and Synchronization]] — Lock-holder preemption, which time-slice extension targets; per-CPU spinlocks.
- [[Futexes]] — The kernel-assisted slow path for user-space locks; shares the 2026 robust-unlock IP-range fix-up idea.
- [[System Calls and the User-Kernel Boundary]] — The exit-to-user path where rseq fix-ups and slice grants happen.
- [[Signals and IPC]] — Signal delivery aborts a running section.
- [[Read-Copy-Update (RCU)]] — Per-CPU, preemption-based techniques inside the kernel.
- [[NUMA]] — `node_id` and NUMA-aware per-CPU data.
- [[Processes and Threads]] — Threads, `clone()` and per-thread registration.
