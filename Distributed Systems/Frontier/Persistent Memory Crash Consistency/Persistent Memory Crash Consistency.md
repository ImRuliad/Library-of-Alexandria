---
tags:
  - distributed-systems
  - frontier
  - persistent-memory
  - crash-consistency
  - durability
  - cxl
  - file-systems
  - testing
  - verification
status: complete
sources:
  - https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html
  - https://intel.com/content/www/us/en/developer/articles/technical/deprecate-pcommit-instruction.html
  - https://plv.mpi-sws.org/pmem/popl2020-px86.pdf
  - https://web.eecs.umich.edu/~pmchen/papers/pelley14.pdf
  - https://www.cs.rochester.edu/u/scott/papers/2016_DISC_persistence.pdf
  - https://www.microsoft.com/en-us/research/publication/better-io-through-byte-addressable-persistent-memory/
  - https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf
  - https://www.usenix.org/conference/fast16/technical-sessions/presentation/xu
  - https://blog.acolyer.org/2016/05/06/nova-a-log-structured-file-system-for-hybrid-volatilenon-volatile-main-memories/
  - https://pdl.cmu.edu/PDL-FTP/NVM/wine-sosp21_abs.shtml
  - https://www.cs.utexas.edu/~rak/papers/sosp19-splitfs-slides.pdf
  - https://www.usenix.org/conference/osdi24/presentation/leblanc
  - https://arxiv.org/html/2406.09649v1
  - https://www.usenix.org/conference/osdi25/presentation/pan
  - https://www.cs.utexas.edu/~isil/chipmunk.pdf
  - https://ar5iv.labs.arxiv.org/html/2204.06066
  - https://www.usenix.org/conference/atc22/presentation/werling
  - https://www3.cs.stonybrook.edu/~dongyoon/papers/SOSP-21-Witcher.pdf
  - https://www.dpss.inesc-id.pt/~rodrigo/joao-mumak-eurosys23.pdf
  - https://www.usenix.org/conference/fast25/presentation/jiao
  - https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf
  - https://www.usenix.org/conference/osdi25/presentation/leblanc
  - https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/
  - https://www.tomshardware.com/pc-components/ssds/intel-schedules-the-end-of-its-200-series-optane-memory-dimms-shipments-to-draw-to-an-end-in-late-2025
  - https://arxiv.org/html/2504.17554v1
  - https://patchwork.kernel.org/project/cxl/patch/20250124233533.910535-1-dave@stgolabs.net
  - https://tangled.org/tjh.dev/kernel/commit/01ecadbe09b6c685de413ada8ba6688e9467c4b3
  - https://arxiv.org/pdf/2606.07159
  - https://arxiv.org/pdf/2611.29335
  - https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Persistence Domain|The Persistence Domain]]
    - [[#Visible Is Not Persistent|Visible Is Not Persistent]]
    - [[#Flushes and Fences on x86|Flushes and Fences on x86]]
    - [[#Persistency Models|Persistency Models]]
    - [[#Durable Linearizability|Durable Linearizability]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Persist Idiom, With a Worked Example|The Persist Idiom, With a Worked Example]]
    - [[#Update Protocols on PM|Update Protocols on PM]]
    - [[#PM File Systems|PM File Systems]]
    - [[#Making Concurrent Objects Durable|Making Concurrent Objects Durable]]
    - [[#Finding PM Crash Bugs|Finding PM Crash Bugs]]
    - [[#Proving PM Code Correct|Proving PM Code Correct]]
    - [[#CXL Persistence Domains|CXL Persistence Domains]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Persistent memory (PM) lets a program make data durable with ordinary CPU stores, with no `write()` and no `fsync()`. That removes the file system's safety net, so the program itself must decide which cache lines reach the persistence domain, in what order, and what a half-finished update looks like after power loss. Most real bugs turned out to be logic errors in recovery and in-place shortcuts, not forgotten flushes.*

- **The rule on x86 with ADR:** a store is durable only after the cache line is written back (`CLWB` or `CLFLUSHOPT`) and a fence (`SFENCE`) orders that write-back before what comes next. With eADR the caches themselves are in the power-fail domain and "no flushing is necessary" ([Intel](https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html)).
- **Visible is not persistent.** x86 follows "a relaxed, buffered persistency model": another thread can read your store before it is durable, and writes to different lines may persist in any order ([Px86, POPL 2020](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf)). Racing on unpersisted data is its own bug class; Vardalith (ECOOP 2026) found 26 such bugs in 12 PM programs, 9 of which ordinary race detectors would miss ([Gonçalves et al.](https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf)).
- **Bug hunts say the hard part is logic.** Chipmunk found 23 bugs in five PM file systems, and 19 of them "cannot be fixed by adding cache line flushes or store fences" ([EuroSys 2023](https://www.cs.utexas.edu/~isil/chipmunk.pdf)). Witcher found 47 correctness bugs (36 new) in 20 PMDK-based key-value stores ([SOSP 2021](https://www3.cs.stonybrook.edu/~dongyoon/papers/SOSP-21-Witcher.pdf)).
- **Correctness by construction is arriving.** SquirrelFS makes the Rust compiler reject out-of-order persists (OSDI 2024); PoWER verifies crash consistency in Verus and Dafny, with the CapybaraKV store verifying "in under a minute" (OSDI 2025).
- **Now (Dec 2026):** Intel Optane, the only mainstream PM DIMM, shipped its last modules by Dec 31, 2025, and PMDK has been in maintenance since Nov 2022. Persistence is moving to CXL memory devices, where Linux 6.15 added Global Persistent Flush (GPF) and dirty-shutdown accounting, and research has turned to persistence domains that span hosts and switches.

## ***The Problem***
---
*Block storage gave programmers a clear commit point: the `fsync()` returns. Byte-addressable PM has no such call. A store lands in a CPU cache that the hardware evicts whenever it likes, so the order and atomicity in which data reaches durable media is decided by the cache hierarchy unless the program steps in.*

[[Crash Consistency]] on disks is about the gap between what an application writes and what the file system, page cache and drive actually persist. PM shrinks that stack to CPU caches and the memory controller, which sounds simpler, but it moves every decision into user code:

- **No barrier by default.** Caches write lines back in whatever order eviction picks. A pointer can reach PM before the record it points to.
- **Small atomic units.** PMFS could count on atomic 8-byte stores, 16 bytes with `cmpxchg16b` and 64 bytes inside an RTM transaction, and on writes within one cache line not being reordered ([Dulloor et al., EuroSys 2014](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf)). Anything larger needs a log, a copy or a carefully ordered sequence.
- **Concurrency mixes with durability.** Another thread sees your store as soon as it is in the cache. If it acts on that value and then the machine crashes before your store persists, the post-crash state reflects an effect whose cause was never durable.
- **Recovery code is ordinary, under-tested code.** PM systems keep indexes in DRAM and rebuild them at mount or restart. Chipmunk traced 9 of its 23 file-system bugs to that rebuild code (its introduction says 7) ([Chipmunk](https://www.cs.utexas.edu/~isil/chipmunk.pdf)).
- **The crash-state space is huge.** Every set of in-flight, unordered writes is a possible state after a crash, and the number of sets grows exponentially with the writes between two fences.

The reward is latency: a durable update can cost a few cache-line write-backs instead of a system call and a device round trip. That is why databases, file systems and key-value stores spent a decade learning to use it.

## ***Foundations***
---
*Four ideas carry the whole topic: where the persistence domain ends, the gap between visibility and persistence, what each flush and fence orders, and what "correct after a crash" should mean for a concurrent object.*

### The Persistence Domain

The **persistence domain** is the part of the machine whose contents survive power loss. A store is durable once it is inside it.

```mermaid
flowchart LR
    S["Store buffer<br/>(per core)"] --> C["L1 / L2 / LLC<br/>CPU caches"]
    C -->|"CLWB / CLFLUSHOPT<br/>or eviction"| W["Write pending queue<br/>in memory controller"]
    W --> M["PM media"]
    subgraph ADR["ADR domain: WPQ + media"]
        W
        M
    end
    subgraph EADR["eADR domain: adds the caches"]
        C
    end
```

| Platform feature | What survives power loss | What software must do |
|---|---|---|
| **ADR** (Asynchronous DRAM Refresh) | Memory controller write pending queues and media; "ADR protects the memory controller but leaves out the CPU caches" | Write back each line (`CLWB`, `CLFLUSHOPT` or `CLFLUSH`) and fence before depending on it ([Intel](https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html)) |
| **eADR** (extended ADR, 3rd gen Xeon Scalable) | The CPU caches too | No flushes; "visibility is equalized with persistence," so a globally visible store is durable. Ordering and atomicity bugs remain ([Intel](https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html); [Oliveira et al.](https://arxiv.org/html/2504.17554v1)) |
| **CXL GPF** (Global Persistent Flush) | Host and device caches, then device buffers, flushed in two phases on a power event | Treat it as a layer of protection, not a full guarantee; it covers "a limited set of scenarios" ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)) |

Intel once planned a `PCOMMIT` instruction to push the write pending queues into media. It was deprecated in 2016 "before ever shipping on an Intel CPU," because every platform that supported the PM DIMM also supported ADR, which made the queues part of the domain ([Intel](https://intel.com/content/www/us/en/developer/articles/technical/deprecate-pcommit-instruction.html)).

### Visible Is Not Persistent

Px86 formalised what x86 actually does: stores go from a per-core store buffer into a **persistent buffer** that "is volatile and its contents are lost upon a crash," and only later into memory. Becoming visible to other threads and becoming durable are two separate events. Writes to the same location persist in store order; writes to distinct locations may persist in any order ([Raad et al., POPL 2020](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf)).

That gap creates **persistency-induced races**: thread B reads A's unpersisted store, acts on it, and then a crash erases A's store but keeps B's effect ([Vardalith](https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf)). They are close cousins of the bugs in [[Lock-Free Data Structures and Memory Ordering]], with power loss playing the role of an adversarial scheduler.

### Flushes and Fences on x86

| Instruction | Orders against | Effect on the line | Note |
|---|---|---|---|
| `CLFLUSH` | All writes, on any line, plus fences and flushes on its own line | Invalidates | Strongest and slowest; PMFS measured an emulated weakly ordered flush up to 8x faster ([PMFS](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf)) |
| `CLFLUSHOPT` | Only earlier writes to the same cache line | Invalidates | Needs an `SFENCE` to order it against later stores ([Px86](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf)) |
| `CLWB` | Same specification as `CLFLUSHOPT` | May keep the line cached | Preferred when the data will be read again; on 3rd gen Xeon it no longer invalidates local lines ([Intel](https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html)) |
| `SFENCE` | Stores and flushes; may be reordered only with reads | none | The ordering point in the persist idiom |
| `MFENCE` | Every memory instruction | none | Stronger than needed for most persist code |

Px86 also found that Intel's manual was "under-specified in that it allows for more behaviours than intended," so the authors gave two models, one faithful to the manual and one matching what Intel engineers intended ([Px86](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf)). Their litmus test shows why the flavour matters. With `x` and `x'` on the same line and `y` on another:

```text
x := 1;
flushopt x';   // or flush x'
y := 1;
```

With `CLFLUSH`, recovery guarantees $y = 1 \Rightarrow x = 1$. With `CLFLUSHOPT` the flush can drift past `y := 1`, so a crash can leave $x = 0, y = 1$, a state no normal execution ever shows.

### Persistency Models

Pelley, Chen and Wenisch named the problem in 2014: **memory persistency** is to the order of persists what [[Concurrency Memory Models|memory consistency]] is to the order of visible stores, judged by a "recovery observer" that reads PM at the instant of failure ([ISCA 2014](https://web.eecs.umich.edu/~pmchen/papers/pelley14.pdf)).

| Model | Persist order | Cost in the paper's analysis |
|---|---|---|
| **Strict** | Follows volatile memory order exactly | Nearly 30x slowdown for a single-threaded log at 500 ns persist latency |
| **Epoch** | Persists inside an epoch may reorder; persist barriers order epochs (BPFS's idea) | 5.9x slowdown for the same case |
| **Strand** | A strand barrier clears dependences, so independent work on one thread persists concurrently | Compute-bound even with one thread |

The headline claim is that relaxed persistency "accelerate[s] system throughput 30-fold"; the numbers come from critical-path analysis of traces, not a full simulator ([Pelley et al.](https://web.eecs.umich.edu/~pmchen/papers/pelley14.pdf)). x86 with `CLWB` + `SFENCE` behaves like an epoch model whose barrier is the fence.

### Durable Linearizability

What should a concurrent object guarantee after a crash? Izraelevitz, Mendes and Scott assume a **full-system crash**: every thread dies at once and transient state is lost ([DISC 2016](https://www.cs.rochester.edu/u/scott/papers/2016_DISC_persistence.pdf)).

- **Durably linearizable:** the history with crash events removed is linearizable. Each operation is persistent before it returns; one pending at the crash may or may not take effect.
- **Buffered durably linearizable:** after a crash the state reflects a happens-before-consistent cut of each era. Recovery may lose recent operations but never shows an inconsistent mix; a `sync` call makes earlier operations durable.

Written as invariants, with $H$ a history and $\text{ops}(H)$ its non-crash events:

$$\text{DurLin}(H) \iff H \text{ well formed} \;\wedge\; \text{ops}(H) \text{ is linearizable}$$

$$\text{BufDurLin}(H) \iff \forall \text{ eras } E_i,\ \exists \text{ a } \prec\text{-consistent cut } P_i \subseteq E_i : P_0 \cdots P_n \text{ is linearizable}$$

*Plain English:* durable linearizability means "it's as if the crash happened between operations." The buffered version allows the crash to roll the clock back a little, but only to a moment that really could have existed.

*Worked example:* an empty durable queue. Thread 1 runs `enqueue(A)` and it returns. Thread 2 then starts `enqueue(B)`, which is still in flight when power fails. Durably linearizable recovery must show `[A]` or `[A, B]`. Buffered durable linearizability also allows `[]`, because the cut may stop before thread 1's enqueue, but never `[B]` alone: B happened after A, so no consistent cut keeps B and drops A.

The partial-crash generalisation, where one host on a CXL pod dies and others keep running, lives in [[Partial Failure in Shared Memory]] and the planned [[Recoverable Concurrent Objects]].

## ***How We Got Here***
---
*PM research began with simulated phase-change memory, became practical with Intel Optane in 2019, matured its tools just as Optane was cancelled, and is now being re-aimed at CXL memory.*

```mermaid
timeline
    title Persistent memory crash consistency
    2009 : BPFS - short-circuit shadow paging, epoch barriers in proposed hardware
    2014 : PMFS - undo journaling, CoW data, pm_wbarrier proposal
         : Memory persistency - strict, epoch, strand models
    2016 : NOVA - per-inode logs, FAST 2016
         : PCOMMIT deprecated, ADR required
         : Durable linearizability, DISC 2016
    2019 : Optane persistent memory arrives
    2020 : Px86 formal model, POPL 2020
    2021 : Witcher, WineFS at SOSP
    2022 : Optane wind-down announced, PMDK to maintenance
         : Vinter full-system testing
    2023 : Chipmunk and Mumak at EuroSys
    2024 : SquirrelFS - compiler-checked ordering
         : Optane 200 series last orders
    2025 : PoWER and WOFS at OSDI, Silhouette at FAST
         : Linux 6.15 CXL GPF support
         : Last Optane modules ship
    2026 : CXL0, Vardalith, distributed persistence domains
```

- **2009, BPFS.** Condit et al. built a file system for byte-addressable memory using "short-circuit shadow paging to provide atomic, fine-grained updates," and proposed hardware to enforce its ordering. On DRAM it ran about twice as fast as NTFS on a RAM disk ([SOSP 2009](https://www.microsoft.com/en-us/research/publication/better-io-through-byte-addressable-persistent-memory/)). Pelley et al. credit BPFS with introducing persist epochs ([ISCA 2014](https://web.eecs.umich.edu/~pmchen/papers/pelley14.pdf)).
- **2014, PMFS and the flush problem.** Intel Labs' PMFS mixed 8-, 16- and 64-byte atomic in-place updates, fine-grained undo journaling for metadata and copy-on-write for data. It noted that `clflush` alone does not guarantee data "actually reached the durability point" and proposed `pm_wbarrier` ([EuroSys 2014](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf)). That idea became `PCOMMIT`, which ADR then made unnecessary.
- **2016, NOVA.** Per-inode logs in PM, indexes in DRAM, copy-on-write file data, and commits by atomically moving a log tail. NOVA reported 3.1x to 13.5x the write throughput of file systems with the same guarantees ([Xu and Swanson, FAST 2016](https://www.usenix.org/conference/fast16/technical-sessions/presentation/xu); [The Morning Paper](https://blog.acolyer.org/2016/05/06/nova-a-log-structured-file-system-for-hybrid-volatilenon-volatile-main-memories/)).
- **2019 to 2022, real hardware.** Optane persistent memory arrived around 2019 (see [[CXL and Memory Tiering]]), and testing tools multiplied: Witcher at SOSP 2021 checked 20 key-value stores, and WineFS showed aged PM file systems lose huge pages. Intel announced the Optane wind-down at its Q2 2022 earnings call, and in November 2022 it stopped new PMDK feature work ([pmem.io](https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/)).
- **2023 to 2025, tools mature.** Chipmunk, Vinter, Mumak and Silhouette made crash testing practical; SquirrelFS, WOFS and PoWER moved toward designs that are correct by construction.

## ***How It Works***
---
*Every PM system is built from the same few moves: a store, a write-back, a fence, and an 8-byte commit. The rest is how you arrange them into logs, copies and recovery code, then how you check you arranged them right.*

### The Persist Idiom, With a Worked Example

The core pattern is "write the payload, persist it, then publish a pointer to it":

```c
rec[k] = r;            // 1. store payload (may span lines)
clwb(&rec[k]);         // 2. write back each payload line
sfence();              // 3. order: payload durable before what follows
tail = k + 1;          // 4. 8-byte commit store
clwb(&tail);
sfence();              // 5. commit durable before returning
```

The invariant recovery depends on:

$$\text{persisted}(\textit{tail} = k) \;\Rightarrow\; \forall i < k:\ \text{persisted}(\textit{rec}_i)$$

*Plain English:* if recovery sees a tail of $k$, every record before $k$ is really there.

*Worked example.* An empty log appends one record. `rec[0]` lives on line A and `tail` on line B. Between two fences, writes to different lines may persist in any order ([Px86](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf)), so the possible post-crash states are:

| Crash state | Without step 3 (no fence) | With step 3 |
|---|---|---|
| Neither A nor B persisted | OK: empty log | OK: empty log |
| Only A persisted | OK: record ignored, tail = 0 | OK: record ignored, tail = 0 |
| Only B persisted | **Bug:** tail = 1 points at garbage | Impossible: B cannot persist before the fence completes A |
| Both persisted | OK | OK |

Drop step 3 and one of four states breaks the invariant. Drop step 5 and nothing is corrupted, but `append()` can return before the record is durable, which breaks durable linearizability. Under eADR the `CLWB`s can go, because a visible store is already durable; the payload still has to be stored before the tail, and atomicity bugs remain ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)). Intel's eADR page doesn't say whether fences can be dropped too, so keep them unless your platform documentation says otherwise.

```mermaid
sequenceDiagram
    participant App
    participant Cache as CPU cache
    participant PM as PM (ADR domain)
    App->>Cache: store rec[0]
    App->>Cache: CLWB rec[0]
    Cache-->>PM: write back line A
    App->>App: SFENCE (wait for A)
    App->>Cache: store tail = 1
    App->>Cache: CLWB tail
    Cache-->>PM: write back line B
    App->>App: SFENCE (commit is durable)
    Note over PM: crash anywhere: tail=1 implies rec[0] durable
```

### Update Protocols on PM

| Protocol | How it commits | Who uses it | Cost |
|---|---|---|---|
| **Atomic in-place** | One aligned 8-byte store (16-byte with `cmpxchg16b`) | PMFS for small fields; NOVA for log tails and atime | Only works for tiny updates |
| **Undo logging** | Persist old values, update in place, then a commit record | PMFS metadata, with 64-byte log entries and a generation field written last ([PMFS](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf)) | Two persists per word; easy rollback |
| **Redo logging** | Persist new values in a log, commit, then apply | Common in PM transaction libraries; see [[Write-Ahead Logging]] | Reads must check the log until applied |
| **Copy-on-write / shadow paging** | Write a new copy, then swing one pointer | BPFS; PMFS and NOVA for file data | Write amplification on large pages |
| **Log-structured** | Append to a per-object log, then move its tail | NOVA's per-inode logs | Garbage collection of old entries |
| **Synchronous soft updates** | Order dependent persists so every intermediate state is safe; no journal | SquirrelFS ([OSDI 2024](https://arxiv.org/html/2406.09649v1)) | Careful ordering design; rename needs a special pointer |
| **Write-once metadata** | Each operation writes one checksum-protected metadata package with a single ordering point | WOFS / WOLVES ([OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/pan)) | A translation layer to present files from packages |

The trend is fewer ordering points per operation. WOFS's motivation is that journaling and log-structured designs issue "many small, random, ordered metadata I/Os" that waste PM bandwidth, so it collapses each operation's metadata into one ordered write ([Pan et al.](https://www.usenix.org/conference/osdi25/presentation/pan)).

### PM File Systems

PM file systems map files with DAX, so applications can `mmap` PM and skip the page cache entirely; the file system still owns metadata and its own crash consistency (see [[File Systems]]).

| File system | Year | Key idea | Crash-consistency mechanism |
|---|---|---|---|
| **BPFS** | 2009 | First byte-addressable FS | Short-circuit shadow paging |
| **PMFS** | 2014 | Intel's research FS | Atomic in-place + undo journal + CoW data |
| **NOVA** | 2016 | Per-inode logs, DRAM indexes | Log append + atomic tail; lightweight journal across inodes |
| **SplitFS** | 2019 | Data operations in a user-space library, metadata in ext4-DAX in the kernel ([SOSP 2019 slides](https://www.cs.utexas.edu/~rak/papers/sosp19-splitfs-slides.pdf)) | Relies on ext4-DAX for metadata; Chipmunk found 5 bugs ([Chipmunk](https://www.cs.utexas.edu/~isil/chipmunk.pdf)) |
| **WineFS** | 2021 | Keeps 2 MB huge pages usable after aging; 2x NOVA's LMDB write throughput when aged ([SOSP 2021](https://pdl.cmu.edu/PDL-FTP/NVM/wine-sosp21_abs.shtml)) | "Fragmentation-avoiding approaches to consistency"; see [[Huge Pages and Folios]] |
| **SquirrelFS** | 2024 | Rust typestate checks persist order at compile time | Synchronous soft updates |
| **WOFS** | 2025 | One metadata package per operation | Single ordering point per operation |

These file systems promise **synchronous crash consistency**: once a system call returns, its effect is durable, with no `fsync` needed. Chipmunk's first lesson is that this "simplifies the user experience but makes implementation and testing harder," because the optimizations that make it fast are where the bugs hide ([arXiv version](https://ar5iv.labs.arxiv.org/html/2204.06066)).

### Making Concurrent Objects Durable

Izraelevitz et al. gave a mechanical transform that turns any nonblocking, data-race-free, release-consistent object into a buffered durably linearizable one ([DISC 2016](https://www.cs.rochester.edu/u/scott/papers/2016_DISC_persistence.pdf)):

| Rule | Where | What to add |
|---|---|---|
| T1 | After a plain store | Write back the location |
| T2 | Around a store-release | Fence before; write back after |
| T3 | After a load-acquire | Write back the loaded location, then fence |
| T4 | A CAS | Treat as acquire + release: fence, CAS, write back, fence |
| T6 | Before each response | `psync`, for full (not buffered) durable linearizability |

T3 is the subtle one: a thread that reads a value and then publishes something that depends on it must first make sure the value it read is durable. That is exactly the persistency-induced race from [[#Visible Is Not Persistent|Foundations]], fixed at the reader. CXL0 adapts the later FliT transformation to partial crashes ([CXL0](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)).

### Finding PM Crash Bugs

Every tool answers two questions: which crash states to try, and how to tell a bad one.

| Tool | Venue | Targets | How it picks states / judges them | Result |
|---|---|---|---|---|
| **Witcher** | SOSP 2021 | PMDK key-value stores | Infers likely-correctness conditions from data and control dependences; compares outputs with and without a crash | 47 correctness bugs (36 new), 25 ordering and 22 atomicity; 158 performance bugs ([paper](https://www3.cs.stonybrook.edu/~dongyoon/papers/SOSP-21-Witcher.pdf)) |
| **Vinter** | ATC 2022 | Full systems, incl. kernel FS | Traces PM accesses by dynamic binary translation; heuristics pick relevant locations; semantic state comparison | Previously unknown bugs in NOVA and NOVA-Fortis ([paper](https://www.usenix.org/conference/atc22/presentation/werling)) |
| **Chipmunk** | EuroSys 2023 | Kernel PM file systems | Logs persist functions with Kprobes, replays subsets of in-flight writes; ACE and Syzkaller workloads | 23 bugs in NOVA, NOVA-Fortis, PMFS, WineFS, SplitFS ([paper](https://www.cs.utexas.edu/~isil/chipmunk.pdf)) |
| **Mumak** | EuroSys 2023 | PM applications, black box | Fault injection at chosen points plus single-pass trace heuristics; the app's recovery is the oracle | 90% of Witcher's bug list, up to 25x faster; 4 new bugs in PMDK and Montage ([paper](https://www.dpss.inesc-id.pt/~rodrigo/joao-mumak-eurosys23.pdf)) |
| **Silhouette** | FAST 2025 | PM file systems | Checks journaling and replication are implemented right, then only reorders the unprotected stores | Finds known bugs 10x faster, plus new ones ([paper](https://www.usenix.org/conference/fast25/presentation/jiao)) |
| **Vardalith** | ECOOP 2026 | Concurrent PM apps | Static + dynamic detection of overlapping "persistent interference-free regions" | 26 bugs (7 new) in 12 apps; 9 are not classic data races ([paper](https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf)) |

Chipmunk's breakdown is the most useful single result for anyone building on PM:

- 19 of 23 bugs are logic or design errors; only 4 are missing flushes or fences.
- 6 come from in-place metadata updates that bypass the journal or transaction.
- 9 come from code that rebuilds DRAM state at mount (the paper's introduction says 7).
- 4 come from NOVA-Fortis's resilience features (checksums and replicas not updated atomically with data).
- 11 need a crash in the middle of a system call, and 10 of those show up after replaying a single write onto the last persistent state, so small crash states find most bugs.

The same lesson shows up in block-storage testing in [[Crash Consistency]] and in simulator-based testing in [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]].

### Proving PM Code Correct

- **SquirrelFS** encodes persistence state (Dirty, InFlight, Clean) and operation state in Rust types, so calling functions out of order fails to compile. The authors say "SquirrelFS is not fully verified": it checks ordering invariants, and its design was bounded-checked in Alloy, which found a rename-then-deallocate flaw during development ([arXiv](https://arxiv.org/html/2406.09649v1); [OSDI 2024](https://www.usenix.org/conference/osdi24/presentation/leblanc)). See [[Rust in the Linux Kernel]] for the language side.
- **PoWER** ("Preconditions on Writes Enforcing Recoverability") puts crash-consistency obligations into the preconditions of the storage API, using only Hoare logic, ghost state and quantifiers, so any mainstream verifier can check them. The authors built **CapybaraKV**, a PM key-value store in Verus, and a notary server in Dafny; both "verify in under a minute," and CapybaraKV is "competitive with similar unverified PM KV stores." PoWER also adds a corruption-detecting Boolean for atomic checksum updates and a media-corruption model ([OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/leblanc)). See [[Formal Methods in Practice]] and [[End-to-End Data Integrity]].

### CXL Persistence Domains

CXL Type 3 memory devices are byte-addressable and cacheable, so a battery- or capacitor-backed device can act like PM over the link (see [[CXL Memory Pooling and Sharing]] and [[CXL and Memory Tiering]]).

- **GPF in two phases.** Phase 1 flushes host and device caches to the persistent device; phase 2 drains the device's own volatile buffers to media. Its goal resembles eADR, but its guarantees are weaker, and the platform must budget enough energy to finish it ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)).
- **Linux support.** The cxl-for-6.15 merge added "support for Global Persistent Flush (GPF)" and a dirty shutdown count in sysfs ([merge](https://tangled.org/tjh.dev/kernel/commit/01ecadbe09b6c685de413ada8ba6688e9467c4b3)). The driver sets phase timeouts to the maximum and marks a PMEM device dirty at probe, "expecting that the device clear it upon a successful GPF event"; if it doesn't, an administrator sees the counter rise ([patch](https://patchwork.kernel.org/project/cxl/patch/20250124233533.910535-1-dave@stgolabs.net)).
- **No `CLWB` equivalent for shared lines.** In CXL 3.2 coherent sharing (HDM-DB), a device "cannot explicitly flush a cache-line without invalidating it" ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)).
- **A domain that spans failures.** With pooling, the persistence domain may cross devices and switches, which can produce "inconsistent ordering guarantees across a distributed persistence domain" ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)). That is where PM crash consistency meets [[Partial Failure in Shared Memory]].

## ***Where It Is Now***
---
*As of December 2026, the hardware that started this field is gone, the software stack is in maintenance, and the ideas are being carried into CXL memory, where crashes are partial and the persistence domain is spread across a fabric.*

- **Optane is over.** Intel announced the wind-down at its Q2 2022 earnings call ([pmem.io](https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/)). For the 200 series, last orders were due Dec 31, 2024 and Intel said it "will ship these modules by December 31, 2025" ([Tom's Hardware](https://www.tomshardware.com/pc-components/ssds/intel-schedules-the-end-of-its-200-series-optane-memory-dimms-shipments-to-draw-to-an-end-in-late-2025)). No other mainstream byte-addressable persistent DIMM replaced it.
- **PMDK is in maintenance.** Since Nov 2022 Intel gives only "critical security and bug fixes" to libpmem, libpmem2, libpmemobj, pmreorder and pmemcheck until Optane products reach end of life, and dropped libpmemkv, libpmemobj-cpp and others ([pmem.io](https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/)). Oliveira et al. note PMDK's abstractions "are not designed for" multi-host shared PM ([2025](https://arxiv.org/html/2504.17554v1)).
- **The kernel side moved to CXL.** Linux 6.15 brought GPF and dirty-shutdown accounting for CXL PMEM devices ([merge](https://tangled.org/tjh.dev/kernel/commit/01ecadbe09b6c685de413ada8ba6688e9467c4b3)).
- **Research in 2026 is about the fabric:**
  - **Formal models.** CXL0 (ASPLOS 2026) distinguishes local, remote and memory stores and flushes, and shows a remote machine's crash can change what a local program observes ([CXL0](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)).
  - **Persistent switches.** The Distributed Persistence Domain proposal lets CXL switches hold persisted data and reports a 33% average speedup over volatile switches in simulation on SPLASH-4 and YCSB ([Hadi et al., 2026](https://arxiv.org/pdf/2606.07159)).
  - **Fewer flushes.** Dam and Gopalakrishnan argue that because CXL writes back a modified line before another host can access it, surviving hosts only need *ordering* flushes, not *durability* flushes, under a relaxed "observation-durable" condition. Their results come from proofs for single-store operations and model exploration of three published designs, not hardware ([2026](https://arxiv.org/pdf/2611.29335)).
  - **Concurrency bugs.** Vardalith (ECOOP 2026) targets the visibility-persistence gap in concurrent code ([paper](https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf)).
- **Verified and compiler-checked storage is the strongest trend.** PoWER won a Distinguished Artifact award at OSDI 2025 ([USENIX](https://www.usenix.org/conference/osdi25/presentation/leblanc)), and SquirrelFS showed ordering bugs can be ruled out by the type checker.

## ***Trade-offs & Open Problems***
---
*PM makes durability cheap per operation but expensive to get right. The open questions are about hardware that may not exist at scale, crash states too numerous to test, and persistence that now spans machines.*

| Trade-off | One side | Other side |
|---|---|---|
| ADR vs eADR | Explicit flushes cost latency and code | eADR needs "specialized hardware and batteries," so code must still work without it ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)) |
| Durable vs buffered durable linearizability | Each operation durable on return | Fewer `psync`s, but recent operations can vanish |
| Synchronous file-system semantics | No `fsync` needed | Complex optimizations; Chipmunk's bugs cluster there |
| In-place updates | Fewer writes | 6 of Chipmunk's 23 bugs |
| Exhaustive crash testing | Finds everything in scope | Exponential states; tools cap in-flight writes (the Chipmunk preprint replays at most two) or trust consistency mechanisms (Silhouette) |
| Verification | Rules out whole bug classes | Proof effort; SquirrelFS checks ordering, not full functional correctness |

Open problems:

- **Testing without hardware.** With Optane gone, most new results run on emulated PM or simulation, so performance claims (and some ordering behaviour) are harder to check.
- **Recovery code.** The code that rebuilds DRAM state is where the most bugs live and is rarely the focus of tools.
- **Multi-host persistence.** CXL has no write-back-without-invalidate for shared lines, GPF covers only some failures, and the domain can span devices and switches. Tools and libraries for this setting are early ([Oliveira et al.](https://arxiv.org/html/2504.17554v1)).
- **Partial crash semantics.** Whether to require full durable linearizability or something weaker, like observation-durable linearizability, decides how many flushes are needed; this is unsettled ([Dam and Gopalakrishnan](https://arxiv.org/pdf/2611.29335)).
- **Media corruption.** Crash consistency assumes bytes come back as written; PoWER's corruption model is a first step toward proving detection, as [[Silent Data Corruption]] shows devices do not always cooperate.

## ***Resources***
---
*Start with the Intel ADR/eADR page and Px86 for the hardware rules, then Chipmunk for what goes wrong in practice and PoWER for how to prevent it.*

**Hardware and models**
- [Intel: eADR, new opportunities for PM applications](https://www.intel.com/content/www/us/en/develop/articles/eadr-new-opportunities-for-persistent-memory-applications.html) — ADR vs eADR and the flush rules.
- [Intel: deprecating PCOMMIT (2016)](https://intel.com/content/www/us/en/developer/articles/technical/deprecate-pcommit-instruction.html) — Why ADR became mandatory.
- [Raad, Wickerson, Neiger, Vafeiadis: Persistency Semantics of the Intel-x86 Architecture (POPL 2020)](https://plv.mpi-sws.org/pmem/popl2020-px86.pdf) — Px86, the formal model.
- [Pelley, Chen, Wenisch: Memory Persistency (ISCA 2014)](https://web.eecs.umich.edu/~pmchen/papers/pelley14.pdf) — Strict, epoch and strand persistency.
- [Izraelevitz, Mendes, Scott: Linearizability of Persistent Memory Objects (DISC 2016)](https://www.cs.rochester.edu/u/scott/papers/2016_DISC_persistence.pdf) — Durable linearizability and the transform.

**Systems**
- [Condit et al.: BPFS (SOSP 2009)](https://www.microsoft.com/en-us/research/publication/better-io-through-byte-addressable-persistent-memory/)
- [Dulloor et al.: System Software for Persistent Memory, PMFS (EuroSys 2014)](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper45.pdf)
- [Xu and Swanson: NOVA (FAST 2016)](https://www.usenix.org/conference/fast16/technical-sessions/presentation/xu) and [Adrian Colyer's summary](https://blog.acolyer.org/2016/05/06/nova-a-log-structured-file-system-for-hybrid-volatilenon-volatile-main-memories/)
- [Kadekodi et al.: WineFS (SOSP 2021)](https://pdl.cmu.edu/PDL-FTP/NVM/wine-sosp21_abs.shtml)
- [LeBlanc et al.: SquirrelFS (OSDI 2024)](https://www.usenix.org/conference/osdi24/presentation/leblanc) ([arXiv](https://arxiv.org/html/2406.09649v1))
- [Pan et al.: Metadata Write-Once File System (OSDI 2025)](https://www.usenix.org/conference/osdi25/presentation/pan)

**Testing and verification**
- [Fu et al.: Witcher (SOSP 2021)](https://www3.cs.stonybrook.edu/~dongyoon/papers/SOSP-21-Witcher.pdf)
- [Kalbfleisch, Werling, Bellosa: Vinter (USENIX ATC 2022)](https://www.usenix.org/conference/atc22/presentation/werling)
- [LeBlanc et al.: Chipmunk (EuroSys 2023)](https://www.cs.utexas.edu/~isil/chipmunk.pdf)
- [Gonçalves, Matos, Rodrigues: Mumak (EuroSys 2023)](https://www.dpss.inesc-id.pt/~rodrigo/joao-mumak-eurosys23.pdf)
- [Jiao, Goel, Wang: Silhouette (FAST 2025)](https://www.usenix.org/conference/fast25/presentation/jiao)
- [Gonçalves et al.: Vardalith (ECOOP 2026)](https://www.dpss.inesc-id.pt/~rodrigo/vardalith-ecoop26.pdf)
- [LeBlanc et al.: PoWER Never Corrupts (OSDI 2025)](https://www.usenix.org/conference/osdi25/presentation/leblanc)

**CXL and the post-Optane era**
- [Oliveira, Gonçalves, Matos: Rethinking PM Crash Consistency in the CXL Era (2025)](https://arxiv.org/html/2504.17554v1)
- [CXL GPF driver patch](https://patchwork.kernel.org/project/cxl/patch/20250124233533.910535-1-dave@stgolabs.net) and [cxl-for-6.15 merge](https://tangled.org/tjh.dev/kernel/commit/01ecadbe09b6c685de413ada8ba6688e9467c4b3)
- [CXL0: A Programming Model for Disaggregated Memory (ASPLOS 2026)](https://www.cs.tau.ac.il/~orilahav/papers/asplos26.pdf)
- [Hadi et al.: Distributed Persistence Domain for PM Pooling (2026)](https://arxiv.org/pdf/2606.07159)
- [Dam and Gopalakrishnan: CXL Coherence Writes Back What Surviving Hosts See (2026)](https://arxiv.org/pdf/2611.29335)
- [pmem.io: PMDK long-term support (2022)](https://pmem.io/blog/2022/11/update-on-pmdk-and-our-long-term-support-strategy/) and [Tom's Hardware on the last Optane DIMMs](https://www.tomshardware.com/pc-components/ssds/intel-schedules-the-end-of-its-200-series-optane-memory-dimms-shipments-to-draw-to-an-end-in-late-2025)

## ***Related Notes***
---
*This note is the single-machine, byte-addressable half of crash consistency. Block storage, multi-host shared memory and the theory of recoverable objects live beside it.*

- [[Crash Consistency]] — The same question for block storage, `fsync` and file systems.
- [[Partial Failure in Shared Memory]] — When one host on a CXL pod crashes and the others keep going.
- [[Recoverable Concurrent Objects]] — Planned: recoverable mutual exclusion, durable and detectable linearizability.
- [[CXL Memory Pooling and Sharing]] — The fabric where persistence is heading.
- [[CXL and Memory Tiering]] — Optane's afterlife as a memory tier in Linux.
- [[Disaggregated Systems]] — Memory and storage split from compute.
- [[Write-Ahead Logging]] — Redo and undo logging, the block-storage originals.
- [[Logging in Main-Memory Databases]] — Logging when data lives in volatile memory: command vs value logs, epochs and parallel recovery.
- [[End-to-End Data Integrity]] — Checksums that PoWER updates atomically.
- [[Silent Data Corruption]] — When media returns the wrong bytes.
- [[Failure Models]] — Full-system crash versus partial crash.
- [[Consistency Models]] — Linearizability, which durable linearizability extends.
- [[Concurrency Memory Models]] — Consistency models, the template for persistency models.
- [[Lock-Free Data Structures and Memory Ordering]] — Fences and orderings that PM code builds on.
- [[File Systems]] — Journaling, DAX and the OS side.
- [[Huge Pages and Folios]] — Why WineFS fights fragmentation.
- [[Formal Methods in Practice]] — Verus, Dafny and verified storage.
- [[Rust in the Linux Kernel]] — The language behind SquirrelFS's typestate checks.
- [[Fault Injection and Chaos Engineering]] — Crash injection outside PM.
- [[Deterministic Simulation Testing]] — Simulated crashes for whole systems.
