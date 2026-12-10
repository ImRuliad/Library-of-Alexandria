---
tags:
  - operating-systems
  - concurrency
  - futex
  - locking
  - pthreads
  - numa
  - linux
status: complete
sources:
  - https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf
  - https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf
  - https://man7.org/linux/man-pages/man2/futex.2.html
  - https://man7.org/linux/man-pages/man2/futex_waitv.2.html
  - https://man7.org/linux/man-pages/man2/PR_FUTEX_HASH.2const.html
  - https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html
  - https://lore.kernel.org/lkml/ZTzwTaf1iTnCHwJM@gmail.com/
  - https://lkml.indiana.edu/hypermail/linux/kernel/2505.3/00381.html
  - https://patchew.org/linux/174670042954.406.3326605042998207322.tip-bot2@tip-bot2/
  - https://lkml.rescloud.iu.edu/2503.3/03487.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/05615.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2603.0/03226.html
  - https://lkml.iu.edu/2603.3/12422.html
  - https://lwn.net/Articles/1064827/
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html
  - https://lkml.iu.edu/2607.3/10153.html
  - https://lwn.net/Articles/1102988/
  - https://www.collabora.com/news-and-blog/blog/2023/02/17/the-futex-waitv-syscall-gaming-on-linux/
  - https://en.wikipedia.org/wiki/Futex
  - https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/futex2.html
  - https://www.man7.org/linux/man-pages/man2/get_robust_list.2.html
  - https://man7.org/linux/man-pages/man2/FUTEX_LOCK_PI.2const.html
  - https://man7.org/linux/man-pages/man2/FUTEX_CMP_REQUEUE_PI.2const.html
  - https://man7.org/linux/man-pages/man2/FUTEX_FD.2const.html
  - https://doc.rust-lang.org/src/std/sys/sync/mutex/futex.rs.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Futex Word|The Futex Word]]
    - [[#Compare-and-Block|Compare-and-Block]]
    - [[#Keys - Private and Shared Futexes|Keys - Private and Shared Futexes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Hash Table|The Hash Table]]
    - [[#FUTEX_WAIT and FUTEX_WAKE Step by Step|FUTEX_WAIT and FUTEX_WAKE Step by Step]]
    - [[#Worked Example - Sizing the Hash|Worked Example - Sizing the Hash]]
    - [[#The Operation Zoo|The Operation Zoo]]
    - [[#How pthread Mutexes and Condition Variables Use Futexes|How pthread Mutexes and Condition Variables Use Futexes]]
    - [[#Priority-Inheritance Futexes|Priority-Inheritance Futexes]]
    - [[#Robust Futexes|Robust Futexes]]
    - [[#futex2 - futex_waitv and the New System Calls|futex2 - futex_waitv and the New System Calls]]
    - [[#NUMA-Aware Futexes and Private Hashes|NUMA-Aware Futexes and Private Hashes]]
    - [[#Futexes Outside Linux|Futexes Outside Linux]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A futex is a 32-bit integer in user memory plus a kernel wait queue keyed by its address. User space takes and releases locks with atomic instructions on the integer, and only calls the kernel to sleep or to wake sleepers, so an uncontended lock costs no system call at all.*

- **Two operations do most of the work.** `FUTEX_WAIT(addr, val)` sleeps only if `*addr` still equals `val`, checked atomically against wakers; `FUTEX_WAKE(addr, n)` wakes up to `n` sleepers ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)). Everything else (mutexes, condition variables, semaphores, barriers, `std::atomic::wait`) is built in user space on top.
- **The kernel side** is a hash table of buckets; each futex address hashes to a bucket holding its waiters. Sizing and locking of that table is where most kernel futex work has gone since 2014 ([Bueso, 2014](https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html)).
- **Extensions:** requeue for condition variables, priority inheritance (PI) for real-time, robust futexes for locks shared across processes that may die, `futex_waitv` (5.16) for waiting on many, separate futex2 system calls (6.7), and per-process and NUMA-aware hashes (6.16) ([6.16 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2505.3/00381.html)).
- **Where it is now (Dec 2026):** Linux 7.2 fixed a long-standing robust-futex unlock race with a new `FUTEX_ROBUST_UNLOCK` flag and x86 vDSO unlock helpers ([7.2 locking pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html)); the hash hot path moved to runtime constants ([tip, Jul 2026](https://lkml.iu.edu/2607.3/10153.html)); a "PI next generation" (PING) futex with lock stealing and proxy execution was proposed in November ([LWN, Nov 2026](https://lwn.net/Articles/1102988/)).

## ***The Problem***
---
*Threads that can't get a lock need to sleep, and only the kernel can put a thread to sleep. The old answer was to make every lock operation a system call; the futex answer is to call the kernel only when someone actually has to wait, without losing wake-ups in the gap between "I see the lock is taken" and "I am asleep".*

| Approach | Uncontended cost | Contended behaviour | Problem |
|---|---|---|---|
| Pure spinlock in user space | One atomic | Burns CPU while waiting; terrible if the holder is preempted | Wastes cores; no sleeping ([[Locks and Synchronization]]) |
| System V semaphore | A system call every time | Kernel queues and wakes | Kernel entry even when nobody waits ([[System Calls and the User-Kernel Boundary]]) |
| Atomic, then "sleep" and "wakeup" calls | One atomic | Works most of the time | **Lost wake-up**: the holder can release and wake between the waiter's check and its sleep, and the waiter sleeps forever |
| **Futex** | One atomic | Kernel queues and wakes, with the check done inside the kernel | Fiddly to use correctly ([Drepper](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf)) |

The 2002 futex paper measured the gap on a lock microbenchmark: with one task, System V semaphores reached 25.1% efficiency versus 84.6-87.9% for futex-based user locks ([Franke, Russell, Kirkwood, OLS 2002](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)).

## ***Foundations***
---
*Three ideas: the lock state lives in an ordinary integer that user space owns, the kernel's only job is a conditional sleep that cannot miss a wake-up, and the kernel finds the right wait queue by turning the integer's address into a key.*

#### **The Futex Word**

A futex is an aligned 32-bit integer ("the futex word"). Its meaning is entirely up to user space: 0/1/2 for a mutex, a sequence number for a condition variable, a count for a semaphore. The kernel never interprets it, except for PI and robust futexes, where the kernel and user space agree on a layout ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)). Futexes sit in ordinary memory, so they can be inside a struct, in a heap object, or in a shared memory segment used by several processes ([[Signals and IPC]]).

#### **Compare-and-Block**

`FUTEX_WAIT(uaddr, val, timeout)` loads `*uaddr`, compares it with `val`, and blocks only if they match. The man page stresses that load, compare and block happen atomically and are totally ordered with respect to other futex operations on the same word ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)). That closes the lost-wake-up gap: if the lock holder changes the word and calls `FUTEX_WAKE` before the waiter is queued, the waiter's comparison fails and `FUTEX_WAIT` returns `EAGAIN` at once, so the waiter re-checks instead of sleeping.

In plain words: "put me to sleep, but only if the thing I'm waiting on still looks the way I last saw it."

#### **Keys - Private and Shared Futexes**

The kernel identifies a futex by a **key** derived from its address:

| Kind | Key | When |
|---|---|---|
| **Private** (`FUTEX_PRIVATE_FLAG`, since 2.6.22) | Process's address space (`mm`) plus virtual address | Threads of one process; no page-table walk needed |
| **Shared** | The backing object (inode or page) plus offset | Futexes in shared memory mapped at different addresses in different processes |

([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html); [Franke et al.](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)). glibc uses private futexes for process-private pthread objects, which is the common case and avoids the shared-key lookup.

## ***How We Got Here***
---
*Futexes replaced LinuxThreads' signal-based locking when NPTL arrived in 2002-2003, then grew features one problem at a time: condition variables, real-time, crashed owners, Windows emulation, and finally NUMA and scalability.*

```mermaid
timeline
    title Linux futexes
    2002 : Futexes in 2.5.7 (Franke, Russell, Kirkwood) : NPTL builds pthreads on them
    2004-2006 : Requeue for condvars (2.6.7) : FUTEX_WAKE_OP : robust futexes (2.6.17) : PI futexes (2.6.18)
    2007-2009 : Private futexes (2.6.22) : bitset waits (2.6.25) : requeue-PI (2.6.31)
    2014 : Hash table sized to 256 buckets per CPU
    2021 : futex_waitv (5.16) for Wine and Proton
    2023 : futex2 wake, wait, requeue system calls (6.7)
    2025 : Per-process private hashes, FUTEX2_NUMA, FUTEX2_MPOL (6.16)
    2026 : Robust unlock race fixed with vDSO helpers (7.2) : PING futex proposal
```

| When | What | Why |
|---|---|---|
| 2002 | Futexes, by Hubertus Franke, Rusty Russell, Matthew Kirkwood and Ingo Molnár, first in Linux 2.5.7; today's four-argument semantics from 2.5.40 ([OLS 2002](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf); [futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html); [Wikipedia](https://en.wikipedia.org/wiki/Futex)) | Fast user-level locks, also usable between processes |
| 2002-2003 | NPTL replaces LinuxThreads, futex-based ([[Processes and Threads]]) | POSIX-correct, scalable threads |
| 2004-2005 | `FUTEX_CMP_REQUEUE` (2.6.7), `FUTEX_WAKE_OP` (2.6.14); Drepper's "Futexes Are Tricky" catalogues the races ([Drepper](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf)) | Efficient condition variables; correct mutexes |
| 2006 | Robust futexes (2.6.17) and PI futexes with `rt_mutex` (2.6.18), both from the real-time tree ([set_robust_list(2)](https://www.man7.org/linux/man-pages/man2/get_robust_list.2.html); [FUTEX_LOCK_PI(2const)](https://man7.org/linux/man-pages/man2/FUTEX_LOCK_PI.2const.html); [[PREEMPT_RT and Real-Time Linux]]) | Locks held by dead processes; priority inversion |
| 2007-2009 | `FUTEX_PRIVATE_FLAG` (2.6.22), bitset waits (2.6.25), requeue-PI (2.6.31) ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html); [FUTEX_CMP_REQUEUE_PI(2const)](https://man7.org/linux/man-pages/man2/FUTEX_CMP_REQUEUE_PI.2const.html)) | Speed for the common private case; PI-safe condvars |
| 2014 | Global hash grows from 256 buckets to 256 per CPU ([Bueso](https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html)) | Bucket collisions on big machines |
| 2021 | `futex_waitv` in 5.16, up to 128 futexes ([man page](https://man7.org/linux/man-pages/man2/futex_waitv.2.html)) | Windows `WaitForMultipleObjects` for Wine and Proton ([Collabora](https://www.collabora.com/news-and-blog/blog/2023/02/17/the-futex-waitv-syscall-gaming-on-linux/)) |
| 2023 | `futex_wake()`, `futex_wait()`, `futex_requeue()` in 6.7 ([6.7 pull](https://lore.kernel.org/lkml/ZTzwTaf1iTnCHwJM@gmail.com/)) | Move away from the multiplexed `futex()` call; room for sizes and NUMA |
| 2025 | Private hashes, `FUTEX2_NUMA`, `FUTEX2_MPOL` in 6.16 ([6.16 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2505.3/00381.html)); immutable option removed in 6.17 ([6.17 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/05615.html)) | Real-time isolation and NUMA locality |
| 2026 | Robust unlock race fix in 7.2 ([pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html)) | Use-after-free when a thread dies mid-unlock |

## ***How It Works***
---
*Every futex call hashes its key to a bucket, takes the bucket's spinlock, and either checks the word and queues itself (wait) or dequeues and wakes waiters (wake). The variants add requeueing between futexes, kernel-managed lock words for PI, and exit-time cleanup for robust locks.*

#### **The Hash Table**

The kernel keeps no per-futex object. Waiters sit in **hash buckets**; each bucket has a spinlock and a priority-sorted list of waiters, and any number of futexes may share a bucket ([Bueso, 2014](https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html)).

- **Global table:** since 2014, $256 \times n_{\text{possible CPUs}}$ buckets rounded up to a power of two (16 on tiny `CONFIG_BASE_SMALL` builds), allocated across NUMA nodes. With 6.16's NUMA support the size is divided among the nodes, giving one table per node ([FUTEX2_NUMA review](https://lkml.rescloud.iu.edu/2503.3/03487.html)).
- **Private table (merged in 6.16; the man page lists the `prctl` as Linux 6.17):** a process gets its own hash, starting at 16 slots once it creates its first thread and growing (never shrinking) with thread and CPU count, but never beyond the global table's size. `prctl(PR_FUTEX_HASH, ...)` sets the size by hand, which turns automatic resizing off ([PR_FUTEX_HASH](https://man7.org/linux/man-pages/man2/PR_FUTEX_HASH.2const.html)). The point: unrelated processes no longer collide in a bucket, which matters for real-time latency.

#### **FUTEX_WAIT and FUTEX_WAKE Step by Step**

```mermaid
sequenceDiagram
    participant W as Waiter thread
    participant B as Hash bucket (spinlock + list)
    participant O as Owner thread
    W->>W: CAS fails, word = 2 ("waiters")
    W->>B: futex_wait(addr, 2): hash key, lock bucket
    B->>B: read *addr: still 2? yes
    B->>B: enqueue waiter, unlock bucket
    W->>W: sleep
    O->>O: unlock: word 2 -> 0
    O->>B: futex_wake(addr, 1): hash key, lock bucket
    B->>B: find waiter with matching key, dequeue
    B->>W: wake up
    W->>W: retry CAS in user space
```

The bucket lock is what makes compare-and-block atomic: the waker must take the same lock, so it either runs before the waiter's check (and the check fails with `EAGAIN`) or after the waiter is queued (and finds it). The user-space side of the classic three-state mutex is in [[Locks and Synchronization]]; Drepper's paper shows why the simpler two-state version makes a system call on every unlock and why naive versions deadlock ([Drepper](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf)).

#### **Worked Example - Sizing the Hash**

On a 128-CPU, 2-node server:

$$\text{buckets} = \text{roundup}_{2^k}(256 \times 128) = 32{,}768, \quad \text{per node} = 32{,}768 / 2 = 16{,}384$$

In words: about 256 buckets per CPU, split evenly across the nodes. A process with 1,000 busy futexes spread over 16,384 buckets rarely has two in the same bucket, while the pre-2014 table of 256 buckets would have put about 4 in each. Bueso's 2014 benchmark on an 80-core, 8-socket machine with 512 threads went from 32,426 to 292,553 operations per second (+802%) with the larger, cache-aligned table ([Bueso](https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html)).

#### **The Operation Zoo**

The original `futex()` system call multiplexes many operations through one `op` argument ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)):

| Operation | What it does | Used for |
|---|---|---|
| `FUTEX_WAIT` / `FUTEX_WAKE` | Conditional sleep; wake up to *n* | Everything |
| `FUTEX_WAIT_BITSET` / `FUTEX_WAKE_BITSET` (2.6.25) | Waiters carry a 32-bit mask; wakers wake only matching masks; absolute timeouts | Reader-writer locks, `CLOCK_REALTIME` deadlines |
| `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE` (2.6.7) | Wake some waiters, move the rest to another futex's queue without waking them | Condition-variable broadcast without a thundering herd |
| `FUTEX_WAKE_OP` (2.6.14) | Atomically modify a second futex word and conditionally wake on both | Signal a condvar and release its mutex in one call |
| `FUTEX_LOCK_PI`, `FUTEX_LOCK_PI2`, `FUTEX_TRYLOCK_PI`, `FUTEX_UNLOCK_PI` | Kernel-managed lock with priority inheritance | PI mutexes |
| `FUTEX_CMP_REQUEUE_PI`, `FUTEX_WAIT_REQUEUE_PI` (2.6.31) | Requeue from a condvar onto a PI mutex | PI-safe condition variables |
| `FUTEX_FD` | Get a file descriptor for a futex | Removed in 2.6.26 as "inherently racy" ([FUTEX_FD(2const)](https://man7.org/linux/man-pages/man2/FUTEX_FD.2const.html)) |

Flags: `FUTEX_PRIVATE_FLAG` (2.6.22) for process-private futexes, and `FUTEX_CLOCK_REALTIME` (2.6.28) to measure timeouts against the wall clock ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html); [[Timekeeping and Timers]]).

#### **How pthread Mutexes and Condition Variables Use Futexes**

- **Mutexes.** A default `pthread_mutex_t` in glibc contains a futex word and follows the "0 free, 1 locked, 2 locked with waiters" pattern: `pthread_mutex_lock` does a compare-and-swap and returns with no system call when the lock is free, and `pthread_mutex_unlock` calls `FUTEX_WAKE` only if the word said someone might be waiting ([Drepper](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf); [[Locks and Synchronization]]). Robust and PI mutex attributes switch to the kernel-defined word layouts below.
- **Condition variables.** `pthread_cond_wait` must atomically release the mutex and sleep. With futexes this becomes: read the condvar's sequence word, unlock the mutex, `FUTEX_WAIT` on the sequence word with the value read. A signal that slips in between changes the word, so the wait returns immediately instead of missing it. Broadcast can use `FUTEX_CMP_REQUEUE` to wake one waiter and move the rest straight onto the mutex's futex, so they don't all wake up and fight for the mutex ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)).
- **Other libraries.** Semaphores, barriers, `pthread_once`, thread join (the kernel clears the thread ID and wakes a futex at exit via `CLONE_CHILD_CLEARTID`, see [[Processes and Threads]]), C++20 `std::atomic<T>::wait`/`notify` ([Wikipedia](https://en.wikipedia.org/wiki/Futex)), and Rust's standard-library `Mutex`, whose futex version uses the same 0 unlocked, 1 locked, 2 contended states and spins up to 100 times before `futex_wait` ([Rust std source](https://doc.rust-lang.org/src/std/sys/sync/mutex/futex.rs.html)), are all thin layers over wait and wake.

#### **Priority-Inheritance Futexes**

For PI futexes the kernel owns the word's format: the top two bits are flags and the bottom 30 hold the owner's TID ([futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html); [robust futex ABI](https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html)):

```mermaid
packet-beta
  title PI / robust futex word (32 bits)
  0-29: "owner TID (FUTEX_TID_MASK)"
  30: "OWNER_DIED"
  31: "WAITERS"
```

- **Unlocked:** 0. **Locked:** the owner's thread ID. **Contended:** `FUTEX_WAITERS | TID`.
- **Locking** is still a user-space compare-and-swap from 0 to your TID. If that fails, `FUTEX_LOCK_PI` asks the kernel, which sets `FUTEX_WAITERS`, attaches an `rt_mutex` to the futex and **boosts the owner** to the waiter's priority until it unlocks ([[CPU Scheduling]]; [[PREEMPT_RT and Real-Time Linux]]).
- **Unlocking** is a compare-and-swap from TID to 0; if `FUTEX_WAITERS` is set that fails, and `FUTEX_UNLOCK_PI` hands the lock directly to the top waiter.
- **Cost:** PI futexes are fair hand-off locks, so the lock sits idle while the next owner wakes and runs, often with a cold cache ([LWN, Nov 2026](https://lwn.net/Articles/1102988/)).

#### **Robust Futexes**

A process can die while holding a lock in shared memory; ordinary futexes would leave every other process blocked forever. Robust futexes let the kernel release such locks ([robust futex ABI](https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html)):

1. Each thread registers a **robust list head** with `set_robust_list()` (glibc does this for every thread). The head points to a user-space linked list of the robust locks the thread holds, a `futex_offset` from each list entry to its futex word, and a **`list_op_pending`** slot for a lock being taken or released right now.
2. When the thread exits for any reason, the kernel walks the list. For each futex still owned by the dead thread's TID it sets `FUTEX_OWNER_DIED` and wakes a waiter.
3. The next `pthread_mutex_lock` returns `EOWNERDEAD`; the new owner repairs the shared state and calls `pthread_mutex_consistent()`.

**The unlock race (fixed in 2026).** Releasing a robust lock takes two steps in user space: set the futex word to 0, then clear `list_op_pending`. If the thread is killed in between, the exit-time walk follows the stale pending pointer. If another thread has unmapped that memory meanwhile, this is a use-after-free that can corrupt unrelated data mapped at the same address. Gleixner's cover letter puts it simply: "unlock and clearing the pointer are not atomic", and "User space can't solve this problem without help from the kernel" ([patch V3](https://lkml.iu.edu/2603.3/12422.html)). The fix, merged for 7.2 ([pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html)):

- **Contended unlock:** a new `FUTEX_ROBUST_UNLOCK` flag, combined with `FUTEX_WAKE`, `FUTEX_WAKE_BITSET` or `FUTEX_UNLOCK_PI`, makes the kernel zero the word, clear `list_op_pending` and wake waiters in one call.
- **Uncontended unlock:** vDSO helpers (`__vdso_futex_robust_list64_try_unlock()` and a 32-bit variant on x86-64) do the compare-and-swap and the clear together. The kernel records the helpers' address range per process; if an interrupt lands inside it, the exit-to-user path finishes clearing the pending pointer. This is the same "fix up the interrupted instruction range" idea as [[Restartable Sequences and Per-CPU Data in User Space|restartable sequences]]. x86 only so far.

#### **futex2 - futex_waitv and the New System Calls**

- **`futex_waitv()`** (5.16) takes an array of 1 to 128 `{uaddr, val, flags}` entries and sleeps until any of them is woken, returning its index. Wine and Proton use it to implement Windows' wait-on-many-objects, replacing an eventfd-based approach ([man page](https://man7.org/linux/man-pages/man2/futex_waitv.2.html); [futex2 docs](https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/futex2.html); [Collabora](https://www.collabora.com/news-and-blog/blog/2023/02/17/the-futex-waitv-syscall-gaming-on-linux/)).
- **`futex_wake()`, `futex_wait()`, `futex_requeue()`** (6.7) split the multiplexed call into separate system calls with a new `FUTEX2_*` flag set: a size field (the ABI names 8, 16, 32 and 64 bits, but the kernel docs say "Currently, the only supported one is 32 bit sized futex"), a private flag, a check of the value against the size, and later `FUTEX2_NUMA` and `FUTEX2_MPOL` ([6.7 pull](https://lore.kernel.org/lkml/ZTzwTaf1iTnCHwJM@gmail.com/); [futex2 docs](https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/futex2.html)).

#### **NUMA-Aware Futexes and Private Hashes**

On a multi-socket machine, a futex's bucket may live on a different NUMA node from both the waiter and the waker, so every operation crosses the interconnect ([[NUMA]]). Linux 6.16 added ([FUTEX2_NUMA commit](https://patchew.org/linux/174670042954.406.3326605042998207322.tip-bot2@tip-bot2/); [6.16 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2505.3/00381.html)):

- **`FUTEX2_NUMA`:** the futex becomes two words of the same size, `{val, node}`. Each node has its own hash table and the node is part of the lookup. If `node` holds `FUTEX_NO_NODE` (-1), the first `FUTEX_WAIT` writes in the current CPU's node "such that WAKE knows where to find it". If user space changes the node between wait and wake, "the futex will not be found and no wakeup will happen". Ordinary futexes are spread across the per-node tables using spare hash bits.
- **`FUTEX2_MPOL`:** choose the node from the memory policy of the page holding the futex.
- **Private hashes:** see The Hash Table above; the immutable-hash option added in 6.16 was dropped in 6.17, which also switched the private hash's reference counting to per-CPU counters ([6.17 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/05615.html)).

#### **Futexes Outside Linux**

The idea, "atomically sleep if this word still has this value", spread to other systems ([Wikipedia](https://en.wikipedia.org/wiki/Futex)):

| System | Interface |
|---|---|
| Windows | `WaitOnAddress` / `WakeByAddressSingle` / `WakeByAddressAll`, since Windows 8 and Server 2012 |
| Apple platforms | Futex support since macOS 14.4 and iOS 17.4 (`os_sync_wait_on_address`) |
| OpenBSD | `futex(2)`, since 2016 |
| C++20 | `std::atomic::wait`, `notify_one`, `notify_all` |
| Rust | Standard-library `Mutex` built on futexes where the OS has them ([source](https://doc.rust-lang.org/src/std/sys/sync/mutex/futex.rs.html)) |

## ***Where It Is Now***
---
*As of December 2026: the 2026 work is about correctness for robust locks, squeezing the hash hot path, and rethinking PI futexes around proxy execution.*

| Date | Change | Detail |
|---|---|---|
| 6.16-6.17 (2025) | Private hashes on by default, NUMA futexes | Per-process hashes grow automatically; `FUTEX_PRIVATE_HASH` defaults to on from 6.17 ([6.17 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/05615.html)) |
| Mar 2026 | NUMA node publication race | `get_futex_key()` published the node hint with a non-atomic read-compute-write, so concurrent first waiters on different nodes could disagree and miss wake-ups; the fix uses compare-and-exchange from "no node" to the computed node ([patch](https://lkml.iu.edu/hypermail/linux/kernel/2603.0/03226.html)) |
| Mar-Jun 2026 | Robust unlock race fixed | `FUTEX_ROBUST_UNLOCK`, x86 vDSO try-unlock helpers, docs and selftests (André Almeida); merged for 7.2 together with Peter Zijlstra's hash bucket access optimizations ([7.2 pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html); [docs and tests](https://lwn.net/Articles/1064827/)) |
| Jul 2026 | Hash parameters as runtime constants | `__futex_shift`, `__futex_mask`, `__futex_queues` patched into the code at boot; queues sized by `nr_node_ids`. On a 2×64-core EPYC: wake-parallel 0.01614 → 0.00456 ms (+71.75%), lock-PI 34.0 → 57.2 ops/s ([tip commit](https://lkml.iu.edu/2607.3/10153.html)) |
| Nov 2026 | PING futexes proposed | Suleiman Souhlal's "priority inheritance next generation": a running thread may **steal** a released lock (the kernel then hands the next release to the first waiter so nobody starves), **proxy execution** replaces PI boosting, and brief user-space spinning. Peter Zijlstra called it "way premature" ([LWN](https://lwn.net/Articles/1102988/)) |

## ***Trade-offs & Open Problems***
---
*Futexes make the fast path free and push all the subtlety into user space; the kernel side keeps trading memory and complexity for fewer collisions and better locality.*

- **Hard to use correctly.** Drepper's paper exists because obvious futex mutexes are wrong or slow; most code should use pthreads, C++ or Rust primitives instead ([Drepper](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf)).
- **Shared buckets.** Unrelated futexes that hash together contend on one spinlock and one list; private hashes fix this between processes but not within one ([PR_FUTEX_HASH](https://man7.org/linux/man-pages/man2/PR_FUTEX_HASH.2const.html)).
- **Fair hand-off vs throughput.** PI futexes hand the lock to the woken waiter, leaving it idle; ordinary futex mutexes allow stealing but give no priority guarantees. PING tries to get both ([LWN](https://lwn.net/Articles/1102988/)).
- **Lock-holder preemption.** If the owner is preempted, waiters sleep for its whole time slice. Time-slice extension ([[Restartable Sequences and Per-CPU Data in User Space]]) and proxy execution ([[CPU Scheduling]]) attack it from both sides.
- **Robust locks are still x86-first.** The 2026 unlock fix ships vDSO helpers for x86 only; other architectures and libc adoption are still to come ([patch V3](https://lkml.iu.edu/2603.3/12422.html)).
- **NUMA hints are user-visible state.** `FUTEX2_NUMA` adds a second word that user space must not change; getting it wrong loses wake-ups, and the 2026 publication race showed the kernel side is subtle too ([commit](https://patchew.org/linux/174670042954.406.3326605042998207322.tip-bot2@tip-bot2/); [patch](https://lkml.iu.edu/hypermail/linux/kernel/2603.0/03226.html)).
- **Spinning policy lives in user space.** Whether to spin before sleeping depends on whether the owner is running, which only the kernel knows cheaply; adaptive schemes need rseq-style help ([[Restartable Sequences and Per-CPU Data in User Space]]).

## ***Resources***
---
*The 2002 paper and Drepper for the ideas, the man pages and kernel docs for the ABI, and LKML pulls for the 2025-2026 changes.*

**Papers and explainers**
- [Fuss, Futexes and Furwocks: Fast Userlevel Locking in Linux](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf): Franke, Russell, Kirkwood, OLS 2002.
- [Futexes Are Tricky](https://www.ic.unicamp.br/~islene/2s2013-mo806/futex/futex-are-tricky.pdf): Ulrich Drepper.
- [Futex (Wikipedia)](https://en.wikipedia.org/wiki/Futex): cross-platform overview.

**ABI**
- [futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html) and its per-operation `2const` pages, [futex_waitv(2)](https://man7.org/linux/man-pages/man2/futex_waitv.2.html), [PR_FUTEX_HASH(2const)](https://man7.org/linux/man-pages/man2/PR_FUTEX_HASH.2const.html).
- [The robust futex ABI](https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html): kernel documentation, including the word's bit layout.
- [futex2 userspace API](https://www.kernel.org/doc/html/v7.4-rc2/userspace-api/futex2.html): kernel documentation for `futex_waitv` and sizes.

**Kernel history**
- [futexes: Increase hash table size for better performance](https://lkml.iu.edu/hypermail/linux/kernel/1401.1/02942.html): Bueso, 2014.
- [Locking pull for 6.7](https://lore.kernel.org/lkml/ZTzwTaf1iTnCHwJM@gmail.com/): futex2 system calls.
- [Locking pull for 6.16](https://lkml.indiana.edu/hypermail/linux/kernel/2505.3/00381.html) and [futex: Implement FUTEX2_NUMA](https://patchew.org/linux/174670042954.406.3326605042998207322.tip-bot2@tip-bot2/).
- [Hash sizing review discussion](https://lkml.rescloud.iu.edu/2503.3/03487.html).
- [locking/futex pull for 6.17](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/05615.html).
- [The futex_waitv() syscall and gaming on Linux](https://www.collabora.com/news-and-blog/blog/2023/02/17/the-futex-waitv-syscall-gaming-on-linux/): Collabora.

**2026**
- [futex: fix NUMA node publication race](https://lkml.iu.edu/hypermail/linux/kernel/2603.0/03226.html).
- [futex: Address the robust futex unlock race for real (V3)](https://lkml.iu.edu/2603.3/12422.html) and [docs and tests](https://lwn.net/Articles/1064827/).
- [Locking updates for 7.2](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/13172.html).
- [futex: Use runtime constants for __futex_hash()](https://lkml.iu.edu/2607.3/10153.html).
- [A new generation of futexes](https://lwn.net/Articles/1102988/): LWN, Nov 2026 (PING).

## ***Related Notes***
---
*The locks built on futexes, the kernel paths they cross, and the scheduling and memory topics that shape their cost.*

- [[Locks and Synchronization]] — The three-state futex mutex, spinlocks, `rt_mutex` and priority inversion.
- [[System Calls and the User-Kernel Boundary]] — The cost futexes avoid on the fast path; vDSO helpers.
- [[Processes and Threads]] — NPTL, `CLONE_CHILD_CLEARTID` and thread join.
- [[Signals and IPC]] — Futexes in shared memory between processes.
- [[CPU Scheduling]] — Sleeping, waking, priority inheritance and proxy execution.
- [[PREEMPT_RT and Real-Time Linux]] — Where `rt_mutex` and PI futexes came from.
- [[Restartable Sequences and Per-CPU Data in User Space]] — Time-slice extension for lock holders; IP-range fix-ups.
- [[NUMA]] — Why per-node hash tables matter.
- [[Lock-Free Data Structures and Memory Ordering]] — The atomics and memory ordering behind futex words.
- [[Timekeeping and Timers]] — Futex timeouts and `FUTEX_CLOCK_REALTIME`.
- [[Partial Failure in Shared Memory]] — Robust futexes as the one-machine version of surviving a dead lock holder (Distributed Systems).
