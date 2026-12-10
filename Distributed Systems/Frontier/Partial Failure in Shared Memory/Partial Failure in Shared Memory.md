---
tags:
  - distributed-systems
  - frontier
  - partial-failure
  - cxl
  - rdma
  - disaggregated-memory
  - distributed-shared-memory
  - locks
  - crash-recovery
aliases:
  - Partial Failure in CXL Shared Memory
  - Crashed Lock Holders
  - Recoverable Shared Memory
status: complete
sources:
  - https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf
  - https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf
  - https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf
  - https://huilucs.github.io/pubs/aep.pdf
  - https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf
  - https://arxiv.org/html/2407.16300v3
  - https://arxiv.org/html/2405.19626v2
  - https://www.arxiv.org/pdf/2602.08271
  - https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf
  - https://arxiv.org/pdf/2301.09839
  - https://www.usenix.org/conference/fast23/presentation/shen
  - https://arxiv.org/pdf/2308.02501
  - https://arxiv.org/html/2512.16136v1
  - https://ece.uwaterloo.ca/~wgolab/research/RME.pdf
  - https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html
  - https://www.cs.utexas.edu/~vijay/slides/pasha-slides.pdf
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Things Fail Separately|Three Things Fail Separately]]
    - [[#The One-Machine Precedent: Robust Futexes|The One-Machine Precedent: Robust Futexes]]
    - [[#The Theory: Recoverable Mutual Exclusion|The Theory: Recoverable Mutual Exclusion]]
    - [[#Ownership With Generations|Ownership With Generations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#1. Notice the Death|1. Notice the Death]]
    - [[#2. Free the Locks|2. Free the Locks]]
    - [[#3. Finish or Undo the Half-Done Operation|3. Finish or Undo the Half-Done Operation]]
    - [[#4. Don't Hold Anything Worth Recovering|4. Don't Hold Anything Worth Recovering]]
    - [[#5. Don't Lose What Was Only in the Cache|5. Don't Lose What Was Only in the Cache]]
    - [[#Leases on the Load-Store Path|Leases on the Load-Store Path]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

> This note is about **what a crashed host or process leaves behind in memory that other machines keep using**: locks, half-applied updates, references and allocator state in CXL pods and RDMA memory pools. How CXL pods are built and shared is in [[CXL Memory Pooling and Sharing]]; one-sided RDMA, FaRM and Mu are in [[RDMA and Datacenter Transports]]; the general vocabulary of crash, omission and slow failures is in [[Failure Models]].

## ***TL;DR***
---
*When several machines share one memory, a single machine can die while the memory and every other machine keep running. Whatever it was halfway through (a lock it held, a record it was writing, a pointer it handed out) stays there, and nobody's process exit cleans it up. Every design that survives this does the same four things: notice the death, take over its locks, finish or undo its half-done work, and make sure the dead machine can't write again.*

- **The shape of the problem.** In a CXL pod or an RDMA memory pool, the data lives in a separate failure domain from the processes that use it ([Xu et al., 2024](https://arxiv.org/html/2405.19626v2)). A host that crashes while holding a lock blocks everyone else forever; one that crashes mid-update leaves torn data; one that crashes after handing out a reference leaves a choice between a leak and a dangling pointer ([CXL-SHM, SOSP 2023](https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf)).
- **The default answer is still "restart everything."** Most CXL-pod databases assume fail-stop for the whole pod, and an OS restart took **79 s (a VM) to 147 s (a physical server)** in Lupin's measurements ([Lupin, DIMES 2024](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf)), which is why recovering one member in place matters.
- **The recipe.** Put the owner's identity (with a generation number) in the lock; log intent before acting; make every step idempotent so *anyone* can redo it; detect death with heartbeats or leases; and fence the dead owner, by power-cycling it or revoking its access, before handing its work to others.
- **2026 brought tools, not products.** A recoverable allocator ([cxlalloc, ASPLOS 2026](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf)), kernel-deferred process death ([AEP, EuroSys 2026](https://huilucs.github.io/pubs/aep.pdf)), a formal model of CXL with partial crashes ([CXL0, ASPLOS 2026](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)), a hardware proposal for surviving CPU crashes ([DIKTAMO, arXiv 2026](https://www.arxiv.org/pdf/2602.08271)) and a fault-tolerant shared log on a CXL device ([Borges, SOSP 2026](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)). All run on emulated pods, FPGAs or simulators.

## ***The Problem***
---
*Shared memory makes coordination cheap because there is no message to send: you just write a word. The same property makes failure expensive: when a writer dies, there is no message to time out, no connection to drop, and no server process whose death cleans up its state.*

In a shared-nothing system, a server's state dies with the server and clients see a timeout. In a single machine, a crash kills every process at once, so shared memory dies too. Shared memory across machines sits in between: **the memory outlives the writer**. The things it can leave behind:

| Left behind | What goes wrong | Example from the literature |
|---|---|---|
| A held lock | Everyone waiting on it blocks forever | "If the lock holder fails before releasing the lock, future CNs will be blocked without progress" ([rTX](https://arxiv.org/pdf/2308.02501)) |
| A half-applied update | Readers see torn data or a broken index | A client crash midway through a multi-step index update leaves the index inconsistent ([rTX](https://arxiv.org/pdf/2308.02501)) |
| A reference it handed out | Free the object and the receiver has a dangling pointer; don't and it may leak | Reference counting across hosts ([CXL-SHM](https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf)) |
| Allocator metadata mid-change | Corrupted free lists stall every client | "Client crashes during critical, non-atomic memory operations can corrupt metadata and stall the entire system" ([AEP](https://huilucs.github.io/pubs/aep.pdf)) |
| Writes only in its CPU cache | They vanish with the host, so memory holds an older or mixed state | "A node failure leads to the loss of the dirty data in its caches, corrupting application state" ([DIKTAMO](https://www.arxiv.org/pdf/2602.08271)) |

Two things make this worse than ordinary distributed failures:

- **There is no server to ask.** With one-sided RDMA or CXL loads and stores, the memory side has no CPU running your code (see [[RDMA and Datacenter Transports]] and [[Disaggregated Systems]]). Nobody on the memory side can check a lease, roll back a transaction or notice that a client went quiet. As the rTX authors put it, disaggregated memory "decouples each client operation from a single network request to multiple networked DM reads/writes" ([rTX](https://arxiv.org/pdf/2308.02501)).
- **Bigger pods fail more.** More hosts sharing memory means more chances that one dies mid-operation; cxlalloc's authors note partial failure is more likely as the pod grows ([cxlalloc](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf)). Restarting the whole pod for each crash stops scaling quickly.

## ***Foundations***
---
*Know which parts can fail independently, the one-machine trick Linux already uses for locks held by dead threads, the theory of locks that survive crashes, and why every recovery scheme tags ownership with a generation number.*

### Three Things Fail Separately

| Failure | What dies | What survives | Who recovers |
|---|---|---|---|
| **Process failure** | One process's registers and private state | Its host's OS, its caches (until evicted), shared memory | Its OS, or a recovery service |
| **Host (OS or CPU) failure** | Every process on the host *and* its dirty cache lines | Shared memory, other hosts | Other hosts or a fabric manager |
| **Memory (data) failure** | The device or the link to it | Every process | Replication or erasure coding of the memory itself |

Xu et al. call the first and third "process failures" and "data failures" and argue that in CXL "data and processes [are] in separate failure domains and fail independently of each other" ([Xu et al.](https://arxiv.org/html/2405.19626v2)). The middle row is what makes a CXL host crash different from a process crash: **the cache goes with the host**. CXL0's formal model says it directly: "A machine crashes with its caches and the portion of shared memory attached to it" ([CXL0](https://arxiv.org/html/2407.16300v3)). This note is mostly about the first two rows; the third is [[Erasure Coding]] and [[Replication]] applied to memory.

### The One-Machine Precedent: Robust Futexes

Linux already solved a small version of this: threads in different processes share a lock in shared memory, and one thread dies holding it. **Robust futexes** handle it in three moves ([kernel docs](https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html)):

1. **Owner in the lock word.** The 32-bit lock word holds "the thread id (TID) of the thread holding the lock in the bottom 30 bits." Bit 31 says someone is waiting; bit 30 is "set by the kernel to indicate that the lock owner died holding the lock."
2. **A list of held locks the kernel can find.** Each thread registers a per-thread `robust_list` head with `set_robust_list()`. A `list_op_pending` slot holds the lock being added or removed, so a thread that dies mid-acquire or mid-release is still covered.
3. **Cleanup on exit.** When a thread exits, the kernel walks its list; for each lock whose low 30 bits equal the dead TID, it sets the owner-died bit and wakes a waiter. The next owner sees the flag and knows the protected data may be inconsistent.

Every multi-host design below rebuilds these three pieces. What's missing across machines is the third: **there is no shared kernel that sees the death.** Someone else has to notice, and the TID has to become something that stays meaningful across reboots.

### The Theory: Recoverable Mutual Exclusion

Golab and Ramaraju formalised locks for processes that crash and come back ([RME](https://ece.uwaterloo.ca/~wgolab/research/RME.pdf)). Their observation: "a typical mutex lock cannot survive the failure of even one process while it is accessing the lock." A crash resets the process's private variables; shared variables survive. Two things go wrong with an ordinary lock: others wait forever for the dead holder, and if the holder restarts and acquires again without cleanup, the lock's internal state can be corrupted and break mutual exclusion.

The key property is **Critical Section Re-entry (CSR)**: "if $p_i$ crashes inside the CS then no other process may enter the CS before $p_i$ re-enters." The lock stays reserved for the crashed process, which on recovery must finish what it started. Their read/write algorithm costs $O(\log N)$ remote memory references per passage; a transformation of an ordinary lock like MCS gets $O(1)$ when nothing fails.

RME assumes the crashed process **comes back**. Shared-memory systems across machines usually can't wait for that (an OS reboot is minutes), so they replace "the holder re-enters" with **"anyone may re-enter on the holder's behalf,"** which only works if the holder left a log saying what it was doing and every step can safely run twice.

### Ownership With Generations

A host ID alone is not enough to name an owner: a host that crashes and reboots gets the same ID, and its old locks would look like its new ones. So designs pair the ID with a **generation** (also called an era, epoch or incarnation) that increases every time that host is declared dead. Lupin stores this instance ID (fixed ID plus generation) in the lock structure, packed so one 64-bit access reads it atomically, and keeps the current generation per host in CXL memory ([Lupin](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf)).

$$\text{held}(\ell) \iff \ell.\text{owner} = (h, g) \;\wedge\; g = \text{gen}[h]$$

*In words: a lock is really held only if the generation stamped in it is still the owner's current generation. Bumping $\text{gen}[h]$ releases, in one step, every lock host $h$ held before it died, without touching any of those lock words.*

**Worked example (three hosts, Lupin-style; timings from Lupin's settings).** Hosts A, B and C share memory. Lock $\ell$ reads owner $= (B, 4)$ and $\text{gen} = [A{:}7, B{:}4, C{:}2]$.

1. $t = 0$: B's OS crashes inside the critical section. B's heartbeat counter in shared memory, normally bumped every 8 ms, stops.
2. $t \approx 16$ ms: the fabric manager, polling every 16 ms, sees no progress. It **power-cycles B first**, then sets $\text{gen}[B] = 5$ and sends the other hosts an interrupt as a hint.
3. A tries $\ell$, sees owner $(B, 4)$ with $4 \ne \text{gen}[B]$, and compare-and-swaps the owner field from $(B, 4)$ to $(A, 7)$. C tries the same CAS at the same moment and fails, so exactly one host takes over.
4. A reads B's log of held locks and in-progress actions (kept in shared memory) and completes or aborts B's half-done operation, then proceeds normally.
5. When B reboots it runs as generation 5. Anything stamped $(B, 4)$ is now stale, so the rebooted B can't confuse its old locks with new ones.

The power-cycle in step 2 is what makes step 3 safe: B can't be merely slow and still write after A takes over. That is the [[Leases and Fencing|fencing]] step, done at the hardware level.

## ***How We Got Here***
---
*Partial failure in shared memory is an old problem in single-machine form (robust locks, recoverable mutexes) and in RDMA form (FaRM's leases). CXL turned it into a load-store problem with no server in the loop, and 2023 to 2026 produced the first systems that recover one member without restarting the rest.*

```mermaid
timeline
    title Surviving a dead writer in shared memory
    Single machine : Robust futexes, owner TID plus owner-died bit
    2014 : FaRM, leases and precise membership for one-sided RDMA
    2016 : Recoverable mutual exclusion (Golab and Ramaraju)
    2023 : FUSEE (FAST), embedded logs for crashed RDMA clients
         : rTX (arXiv), lease locks repaired by any client
         : CXL-SHM (SOSP), crash-safe reference counting with eras
    2024 : "Barely distributed and almost persistent" position paper
         : Lupin (DIMES), recoverable locks and heartbeats in a CXL pod
    2025 : Lotus (arXiv), locks treated as disposable on recovery
    2026 : cxlalloc and CXL0 (ASPLOS), AEP (EuroSys)
         : DIKTAMO (arXiv), hardware-replicated writes
         : Borges (SOSP), fail-stop shared log on a CXL device
```

- **RDMA came first.** FaRM ran transactions with one-sided RDMA and could not let a server check its own lease, so it relied on 10 ms leases plus precise membership committed in ZooKeeper (details in [[RDMA and Datacenter Transports]]). Fully disaggregated memory removed the server CPU entirely, and FUSEE (2023) and rTX (2023) had to recover *clients* that died mid-operation inside the memory pool.
- **CXL brought it to loads and stores.** CXL-SHM (2023) was the first CXL system built around partial failure. The Xu et al. position paper framed CXL shared memory as "barely distributed and almost persistent": it fails like a distributed system and needs crash consistency like [[Persistent Memory Crash Consistency|persistent memory]] ([Xu et al.](https://arxiv.org/html/2405.19626v2)).
- **Then the pieces.** Lupin (2024) added recoverable locks and failure detection for a whole pod; 2026 added an allocator (cxlalloc), kernel help (AEP), a formal model (CXL0) and a hardware proposal (DIKTAMO).

## ***How It Works***
---
*Every system answers five questions: how is the death noticed, who frees its locks, how is its half-finished work completed or undone, can the design avoid holding anything in the first place, and how are writes that were only in the dead CPU's cache kept from vanishing.*

### 1. Notice the Death

| Method | How | Used by | Detection time reported |
|---|---|---|---|
| Local process exit | The host OS sees its own process die | Lupin, AEP | ~175 µs to detect a process failure in Lupin |
| Heartbeat in shared memory + fabric manager | Each OS bumps a counter every 8 ms; a manager polls every 16 ms, power-cycles a silent host and bumps its generation | Lupin | At least 16 ms for an OS failure |
| Lease-based membership service | A replicated master grants membership leases to clients and memory nodes; a lapsed lease means failed | FUSEE, Lotus, Borges | Set by the lease length |
| Lease inside the lock | The lock word carries the holder ID and an expiry; finding an expired lock *is* the detection | rTX (LLLock) | Found on the next acquisition |

Sources: [Lupin](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf), [FUSEE](https://arxiv.org/pdf/2301.09839), [Lotus](https://arxiv.org/html/2512.16136v1), [Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf), [rTX](https://arxiv.org/pdf/2308.02501).

The lease-in-the-lock approach is the cheapest because detection piggybacks on normal lock traffic: no one watches for deaths, the next client to need the lock finds out. Borges notes the trade-off any lease has: the timeout must sit above the measured high-percentile scheduling jitter, or a slow host is declared dead (see [[Gray and Fail-Slow Failures]]).

### 2. Free the Locks

Three strategies, from most to least work at recovery time:

- **Take over and finish (Lupin).** Recoverable test-and-test-and-set and [[Locks and Synchronization|MCS]] (qspin) locks store the owner's ID and generation in the lock, and each thread and OS keeps a log in CXL memory of the locks it holds. On a failure, survivors CAS the owner field; the single winner completes or aborts the dead owner's action from its log. "Lupin protects the kernel memory allocator with a single recoverable lock." The cost on the happy path is small: on DRAM, 5.50 µs vs 5.43 µs for recoverable vs plain TATAS and 7.86 vs 7.42 µs for MCS; on CXL memory, 5.56 vs 5.42 µs and 8.09 vs 7.49 µs ([Lupin](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf)).
- **Repair whoever you trip over (rTX).** Any client that hits an expired lease lock reads the holder's log and either aborts the holder's transaction or re-runs its commit, with no coordination with other clients: "as long as the commit is idempotent, different clients can correctly commit the same rTX without coordination." The authors put each repair at "a few microseconds" (stated, not separately measured); recovering a failed RaceHashing rehash took 185 ms ([rTX](https://arxiv.org/pdf/2308.02501)).
- **Throw the locks away (Lotus).** Lotus keeps lock tables on compute nodes, not in the memory pool. When one dies, its lock table is "treated as ephemeral and is not rebuilt": survivors finish transactions whose logs show a commit timestamp, abort the rest, release locks held by the dead node, and abort new requests to it until it restarts empty. Three simultaneous compute-node crashes cut throughput 30.6% and recovery finished within 233 ms ([Lotus](https://arxiv.org/html/2512.16136v1)).

### 3. Finish or Undo the Half-Done Operation

The common trick: **log intent first, commit with one atomic step, make everything after it idempotent.** Then recovery only has to answer "did the atomic step happen?" and redo or discard.

```mermaid
sequenceDiagram
    participant C1 as Client 1 (crashes)
    participant M as Memory pool
    participant C2 as Client 2
    C1->>M: lease-lock record (holder = C1, expiry)
    C1->>M: write log: intended write set
    C1--xM: crash before commit
    Note over M: lock held, log complete, data untouched
    C2->>M: try lock, see expired lease
    C2->>M: read C1's log
    alt log complete
        C2->>M: re-run C1's commit (copy-on-write + CAS, idempotent)
    else log incomplete
        C2->>M: abort: discard log
    end
    C2->>M: take the lock, continue own work
```

*The rTX pattern. The same shape appears in every system below; only the log and the commit point differ.*

| System | Log | Commit point | Recovery decides by |
|---|---|---|---|
| CXL-SHM | Per-client intended refcount, plus an era matrix | One CAS on the object's reference count | Object header and era matrix show whether the CAS happened; redo the idempotent pointer step if so |
| FUSEE | 22-byte entry written with the KV pair in the same RDMA write | CAS on the index slot | Used bit unset: reclaim. Old value present and slot still old: finish the update. Otherwise already done |
| rTX | Write-ahead log of the write set | Copy-on-write then CAS | Log complete: re-run commit. Otherwise abort |
| cxlalloc | One 8-byte record per operation, "like a single-element redo log" | A *detectable* CAS | A helper array shows whether the CAS took effect; retry or finish |

Sources: [CXL-SHM](https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf), [FUSEE](https://arxiv.org/pdf/2301.09839), [rTX](https://arxiv.org/pdf/2308.02501), [cxlalloc](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf).

The **detectable CAS** in cxlalloc answers a subtle question: a thread that crashes right after its CAS can't tell, on restart, whether the CAS succeeded, because a plain CAS returns its result only to the caller's register, which is gone. Recording the outcome in shared memory makes it answerable. This is the same idea as [[Write-Ahead Logging]], shrunk to one word.

Recovery costs differ by orders of magnitude, and the slow part is often not the data structure. FUSEE took **177 ms** to recover a client, of which 92% was RDMA memory registration and connection re-establishment; only 3.5 ms was log traversal ([FUSEE](https://arxiv.org/pdf/2301.09839)).

### 4. Don't Hold Anything Worth Recovering

The cheapest recovery is none. Three ways to arrange that:

- **Lock-free shared structures.** cxlalloc's shared structures are lock-free, so "a crashed thread cannot leave live threads waiting on a lock," and recovery never scans the heap. Supporting recovery costs **0.3%** over a non-recoverable build ([cxlalloc](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf)). See [[Lock-Free Data Structures and Memory Ordering]] for why a stalled thread can't block a lock-free one.
- **One writer per word.** Borges, a [[Shared Logs|shared log]] on a CXL device, has no locks on its fast path: because current pods lack cross-host coherence, each shared word has a single writer, and a new state becomes visible only after it is checksummed, fenced and published by swapping one pointer. A crash can leave a half-written cut but never a visible one ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)).
- **Don't die in the middle (AEP).** AEP changes the Linux kernel so a process killed inside a protected allocator routine is not terminated until the routine finishes: a shadow page is unmapped so the process traps back to the kernel right after the critical section. This handles process deaths on one node in under 500 lines of kernel change; it cannot help when the whole host dies, so AEP-DSM still uses an era-based protocol between nodes ([AEP](https://huilucs.github.io/pubs/aep.pdf)).

### 5. Don't Lose What Was Only in the Cache

A host crash destroys dirty cache lines that never reached memory. Two approaches:

- **Software: flush before you call it done.** CXL0 gives this a formal shape. Stores differ in where they complete: an **LStore** at the local cache, an **RStore** at the owner's cache or memory, an **MStore** "only after reaching physical memory." **RFlush** "writes back a cache line to the corresponding main memory." Under partial crashes "a stored value may be lost due to a crash if it has not reached remote persistent memory," so a remote machine's crash can change what a local program observes, something single-machine persistence models (see [[Persistent Memory Crash Consistency]]) never allow. The authors adapt the FliT transformation so any linearizable object becomes durably linearizable under CXL0 by using RFlush for every flush ([CXL0](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)). Today's hosts can't issue RStore or LFlush ([CXL0 full version](https://arxiv.org/html/2407.16300v3)), so the strongest tools are not all available yet.
- **Hardware: replicate the write.** DIKTAMO extends CXL's coherence protocol so each remote write also goes to a few replica nodes' hardware logging units; "the original write cannot commit until the Logging Units in all the replicas are updated." After a CPU crash, a software protocol pauses the cluster, removes the dead node from sharer lists and rebuilds the latest committed value of each line it owned. In simulation (16 compute nodes, 16 memory nodes) it runs about 30% slower than a non-resilient write-back baseline and 2.82x faster than write-through ([DIKTAMO](https://www.arxiv.org/pdf/2602.08271)). The authors note that "the CXL specification does not consider processor failures": CXL's reliability features isolate failed links, switches and devices, not crashed CPUs.

### Leases on the Load-Store Path

The usual answer to a slow-but-alive lock holder is a lease plus a fencing token that the *resource* checks ([[Leases and Fencing]]). In shared memory, the resource is DRAM: it checks nothing. So the check has to move somewhere else:

| Where the check lives | How | Example |
|---|---|---|
| The memory controller's permissions | Revoke the old owner's right to write; its stores fail in hardware | Mu revokes RDMA write permission from deposed leaders ([[RDMA and Datacenter Transports]]); Pond's CXL controller checks a per-slice permission table on every access ([[CXL Memory Pooling and Sharing]]) |
| The power switch | Turn the suspect host off before declaring it dead | Lupin's fabric manager power-cycles a host that missed a heartbeat, then bumps its generation ([Lupin](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf)) |
| Membership | Only current members are allowed to issue operations; replies from outside the new configuration are ignored | FaRM's precise membership |
| The data itself | Idempotent, versioned writes so a late duplicate does no harm | rTX's copy-on-write commit; FUSEE's last-writer-wins slots |
| Waiting it out | Let the stale reader's lease expire before reusing what it might still read | Borges, for a reader holding an old index pointer ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)) |

A lease *alone*, checked only by the holder, is not enough here for the same reason as anywhere else: a paused process doesn't know its lease expired. The designs that are safe pair the lease with one of the rows above.

### The Systems Side by Side

| System | Medium | Failure handled | Mechanism | Evaluation platform |
|---|---|---|---|---|
| CXL-SHM (SOSP 2023) | CXL | Client crash during refcount ops | Eras, logged intent, one CAS | Two hosts, one real CXL 2.0 device |
| FUSEE (FAST 2023) | RDMA | Client crash mid-write | Embedded op log, lease membership | RDMA cluster |
| rTX (arXiv 2023) | RDMA or CXL | Client crash mid-transaction | Lease locks, WAL, idempotent commit | RDMA indexes (Sherman, RaceHashing) |
| Lupin (DIMES 2024) | CXL | Process and OS crash | Recoverable locks, held-lock logs, heartbeats, generations | 16 VMs sharing one CXL 1.1 module |
| Lotus (arXiv 2025) | RDMA | Compute-node crash | Disposable lock tables, log scan | RDMA cluster |
| cxlalloc (ASPLOS 2026) | CXL | Thread crash in allocator | Lock-free, 8-byte redo record, detectable CAS | Emulated pod; mCAS on an FPGA |
| AEP-DSM (EuroSys 2026) | CXL | Client and node crash in allocator | Kernel-deferred termination, eras between nodes | Emulated CXL 1.1 |
| CXL0 (ASPLOS 2026) | CXL | Machine crash losing caches | Formal model, FliT with RFlush | Model plus FPGA latency measurements |
| DIKTAMO (arXiv 2026) | CXL | CPU crash losing dirty lines | Hardware write replication | Simulation |
| Borges (SOSP 2026) | CXL + SSD | Server, sequencer, device (fail-stop) | Leases, checksummed cuts, single writers | 8 VMs, one Samsung CMM-H |

Numbers worth comparing:
- **Recovery throughput.** CXL-SHM recovered about 23.5 million objects per second in its own paper ([CXL-SHM](https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf)); AEP measured CXL-SHM at 17.4 million and AEP-DSM at 253.4 million on its own setup ([AEP](https://huilucs.github.io/pubs/aep.pdf)). Different hardware, so compare within a paper, not across.
- **Running through failures.** With half its processes failing and restarting, Lupin's MapReduce slowed by at most 7.8% ([Lupin](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf)). After a client was killed on the Sherman index, rTX's throughput, sampled every 1 ms, showed no collapse beyond losing that client's share (6.5 to 4.2 million requests per second) ([rTX](https://arxiv.org/pdf/2308.02501)).
- **Price of being recoverable.** cxlalloc: 0.3%; Lupin locks: about 1% to 8%; rTX: "up to 42%" over a non-fault-tolerant index, though 1.2 to 2x faster than distributed transactions on skewed YCSB A and B (and about 7% slower on read-only work); DIKTAMO: about 30% in simulation.

## ***Where It Is Now***
---
*As of November 2026, partial-failure tolerance in shared memory is an active research area with working prototypes for allocators, locks and logs, a formal model, and one hardware proposal. No production CXL deployment shares writable memory across hosts, so none of this has met real fleet failures yet.*

- **Hardware still lacks the pieces.** Cross-host coherent CXL silicon is not shipping and Linux support for shared CXL memory is still landing (see [[CXL Memory Pooling and Sharing]]). Every system here ran on emulation (VMs sharing one CXL card), FPGAs or a simulator. Several primitives the CXL0 model needs, such as RStore from the host, can't be issued on current hardware ([CXL0](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)). cxlalloc had to build its own memory-side CAS on an Intel Agilex 7 FPGA for the no-coherence case; with every remote free needing one, throughput on one benchmark fell to 1% of the coherent version ([cxlalloc](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf)).
- **The spec doesn't cover CPU crashes.** DIKTAMO's authors point out the gap and propose filling it in hardware; it is an arXiv paper with simulated results, not a spec change ([DIKTAMO](https://www.arxiv.org/pdf/2602.08271)).
- **Databases still restart the pod.** Tigon and MEGALON assume fail-stop for the whole pod; Pasha lists recovering one dead process (1 to 15 ms restart, about 10 ms recovery) as future work ([Pasha slides](https://www.cs.utexas.edu/~vijay/slides/pasha-slides.pdf); details in [[CXL Memory Pooling and Sharing]]). Borges (SOSP 2026) handles server, sequencer and device failures but still under a fail-stop model, and reports throughput recovery as a trace rather than a measured recovery time ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)).
- **The memory-management layer is closest to done.** Between CXL-SHM, cxlalloc and AEP-DSM, a crash-safe allocator for a CXL pod exists in three designs with different trade-offs: reference counting (CXL-SHM), lock-free with redo records (cxlalloc) and kernel-assisted (AEP).
- **RDMA disaggregated memory is ahead on recovery.** FUSEE, rTX and Lotus all recover a crashed client in place, from repairs the rTX authors put at microseconds to a measured 177 ms (FUSEE) and 233 ms (Lotus, three nodes at once), because RDMA memory pools exist today and CXL shared pools mostly don't.

## ***Trade-offs & Open Problems***
---
*Making shared memory survive a dead member costs logs, idempotent writes, extra atomics and a fencing mechanism. The open questions are whether hardware will help, how to recover general data structures rather than one allocator at a time, and how to tell a dead host from a slow one at nanosecond scale.*

| Choice | You get | You pay |
|---|---|---|
| Whole-pod fail-stop | Simple: recover everything from logs or disk | One crash stops every host; OS reboot is minutes |
| Recoverable locks with owner logs | Survivors keep going; small happy-path cost | Every lock op updates a log; a takeover must run the dead owner's recovery code |
| Lease locks repaired by anyone | No failure detector process; fast online repair | Lease timing must exceed jitter; up to 42% overhead in rTX's indexes |
| Disposable locks, abort on failure | No lock rebuild; fast restart | Aborts in-flight work; locks must live somewhere other than the shared pool |
| Lock-free and single-writer designs | Nothing to recover | Harder to write; needs atomics the hardware may not provide across hosts |
| Kernel-deferred termination | Process deaths can't tear critical sections | Kernel change; useless when the whole host dies |
| Hardware write replication | Dirty-line loss survives transparently | New hardware; about 30% slowdown in simulation |

**Open problems.**

- **General data structures.** Each system makes one thing recoverable: an allocator, an index, a log. CXL0's FliT transformation is the first claim of a general route (any linearizable object), but it is a model result whose strongest primitives aren't available on today's hardware ([CXL0](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)).
- **Atomics without coherence.** Recovery relies on CAS everywhere, but cross-host atomics need either the small hardware-coherent region or a memory-side CAS, and the latter can be very slow ([cxlalloc](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf)).
- **Slow vs dead.** Heartbeats every 8 ms and leases sized above scheduling jitter are milliseconds; shared-memory operations are hundreds of nanoseconds. A host that stalls briefly gets fenced (or, with Lupin, power-cycled). Fail-slow hardware makes this worse (see [[Gray and Fail-Slow Failures]]).
- **Recovery is often dominated by something else.** FUSEE's 177 ms was 92% reconnecting RDMA, not repairing data ([FUSEE](https://arxiv.org/pdf/2301.09839)). For CXL, rebooting the OS (79 to 147 s in Lupin's measurements) dominates unless the host can be re-admitted without a reboot.
- **Memory failures too.** Most designs assume the shared memory never fails; Borges replicates across two CXL devices, DIKTAMO assumes memory nodes are fault-free, and [[Erasure Coding]] for load-store memory costs CPU on the access path ([Xu et al.](https://arxiv.org/html/2405.19626v2)).
- **Emulation gap.** VMs sharing one CXL card get coherence from one CPU, which is faster and more forgiving than real inter-host hardware would be.

## ***Resources***
---
*Start with the kernel's robust-futex page and the RME paper for the single-machine version, CXL-SHM and Lupin for CXL, rTX and FUSEE for RDMA, then the 2026 papers for where the field is going.*

**Foundations**
- [The robust futex ABI](https://kernel.org/doc/html/latest/locking/robust-futex-ABI.html): Linux kernel documentation.
- [Recoverable Mutual Exclusion](https://ece.uwaterloo.ca/~wgolab/research/RME.pdf): Wojciech Golab and Aditya Ramaraju, University of Waterloo (journal version, accepted 2019; a conference version came first).
- [CXL Shared Memory Programming: Barely Distributed and Almost Persistent](https://arxiv.org/html/2405.19626v2): Xu, Mahar, Liu, Shen and Swanson, UC Berkeley and UC San Diego, arXiv 2024.

**CXL**
- [Partial Failure Resilient Memory Management System for (CXL-based) Distributed Shared Memory](https://madsys.cs.tsinghua.edu.cn/publication/partial-failure-resilient-memory-management-system-for-cxl-based-distributed-shared-memory/SOSP23-zhang.pdf): Zhang et al., Tsinghua, Alibaba, Intel, SOSP 2023.
- [Lupin: Tolerating Partial Failures in a CXL Pod](https://cs.utexas.edu/~witchel/pubs/zhu24dimes-lupin.pdf): Zhu, Ni, Huang, Sun, Kim, Jia and Witchel, UT Austin, UIUC and Google, DIMES 2024 (SOSP workshop).
- [Cxlalloc: Safe and Efficient Memory Allocation for a CXL Pod](https://www.cs.utexas.edu/users/witchel/pubs/ni26asplos-cxlalloc.pdf): Ni, Sun, Zhu and Witchel, ASPLOS 2026.
- [AEP: Achieving Hierarchical Fault Tolerance in DSM Through Atomic Execution Protection](https://huilucs.github.io/pubs/aep.pdf): Wang et al., EuroSys 2026.
- [A Programming Model for Disaggregated Memory over CXL](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf): Assa, Lumme, Bürgi, Friedman and Lahav, ASPLOS 2026; [full version](https://arxiv.org/html/2407.16300v3).
- [DIKTAMO: Extending CXL for Resilience to CPU Failures](https://www.arxiv.org/pdf/2602.08271): Psistakis et al., UIUC, NTUA and FORTH, arXiv 2026.
- [Borges: A Low-Latency Distributed Shared Log on a CXL Memory/SSD Hybrid](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf): Chen, Xiang, Jia, Sun, Kim and Witchel, SOSP 2026.

**RDMA and disaggregated memory**
- [FUSEE: A Fully Memory-Disaggregated Key-Value Store](https://arxiv.org/pdf/2301.09839): Shen, Zuo, Luo, Yang, Su, Zhou and Lyu, FAST 2023 ([USENIX page](https://www.usenix.org/conference/fast23/presentation/shen)).
- [Transactional Indexes on (RDMA or CXL-based) Disaggregated Memory with Repairable Transaction](https://arxiv.org/pdf/2308.02501): Wei, Wang, Wang, Chen, Gu, Zuo and Chen, SJTU, Shanghai AI Lab and Huawei Cloud, arXiv 2023.
- [LOTUS: Optimizing Disaggregated Transactions with Disaggregated Locks](https://arxiv.org/html/2512.16136v1): Hu, Zuo, Hu, Chen, Wang and Yang, CUHK and Huawei, arXiv Dec 2025.

## Related Notes

- [[CXL Memory Pooling and Sharing]] — The pods, coherence limits and databases where these failures happen.
- [[RDMA and Datacenter Transports]] — One-sided RDMA, FaRM's leases and precise membership, Mu's permission fencing.
- [[Failure Models]] — Crash-stop vs crash-recovery vs partial failure, the vocabulary used here.
- [[Leases and Fencing]] — Why a lease needs a fencing check at the resource, and what replaces it when the resource is DRAM.
- [[Disaggregated Systems]] — Memory pools with no CPU on the memory side.
- [[Disaggregated Memory Indexes]] — The B-trees and hash tables (Sherman, RaceHashing) that rTX makes recoverable.
- [[Write-Ahead Logging]] — Log intent, commit atomically, redo idempotently: the same recipe at storage scale.
- [[Distributed Transactions]] — What rTX and Lotus replace or simplify.
- [[Logs and Streaming]] — Borges as a shared log on a CXL device.
- [[Gray and Fail-Slow Failures]] — Why a stalled host looks dead to a millisecond heartbeat.
- [[Erasure Coding]] — Protecting the memory itself, the failure this note mostly sets aside.
- [[Fault Injection and Chaos Engineering]] — How CXL-SHM and others test recovery (100,000+ injected crashes).
- [[Formal Methods in Practice]] — Models like CXL0 for reasoning about crashes in shared memory.
- [[Locks and Synchronization]] — TATAS and MCS locks, and futexes, on one machine (Operating Systems).
- [[Futexes]] — The full robust-futex mechanism and its 2026 unlock-race fix (Operating Systems).
- [[Lock-Free Data Structures and Memory Ordering]] — Why a stalled thread can't block a lock-free structure (Operating Systems).
- [[Memory Allocators]] — The single-machine allocators (mimalloc and others) cxlalloc is measured against (Operating Systems).
- [[Reference Counting and Reuse]] — Reference counting in language runtimes, the single-process cousin of CXL-SHM's crash-safe counts (Compilers).
- [[CXL and Memory Tiering]] — CXL devices and memory tiering on one host (Operating Systems).
- [[Shared Logs]] — Borges beside CORFU, Delos and Scalog, the designs it builds on.
- [[Persistent Memory Crash Consistency]] — The single-machine case: flushes, fences, persistency models and PM bug finders.
