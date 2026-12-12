---
tags:
  - distributed-systems
  - infrastructure
  - rdma
  - networking
  - datacenter-transport
  - congestion-control
  - kernel-bypass
aliases:
  - RDMA in Distributed Systems
  - Datacenter Transports
  - One-Sided RDMA
status: complete
sources:
  - https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/pilaf-usenix13.pdf
  - https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf
  - https://pdos.csail.mit.edu/6.824/papers/farm-2015.pdf
  - https://www.usenix.org/conference/atc16/technical-sessions/presentation/kalia
  - https://www.pdl.cmu.edu/ftp/Storage/fasst_osdi.pdf
  - https://pdos.csail.mit.edu/6.824/papers/erpc.pdf
  - https://arxiv.org/pdf/2010.06288
  - https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf
  - https://www.microsoft.com/en-us/research/publication/congestion-control-for-large-scale-rdma-deployments/
  - https://arxiv.org/pdf/1806.08159
  - https://arxiv.org/pdf/1803.09615
  - https://saeed.github.io/CS8803_DNS_Spring2025/assets/srd.pdf
  - https://www.usenix.org/system/files/nsdi23-bai.pdf
  - https://cloud.google.com/blog/topics/systems/introducing-falcon-a-reliable-low-latency-hardware-transport/
  - https://courses.grainger.illinois.edu/ece509/fa2026/papers/falcon.pdf
  - https://arxiv.org/html/2508.08906v1
  - https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html
  - https://www.servethehome.com/broadcom-thor-ultra-ethernet-nic-at-hot-chips-2026/
  - https://engineering.fb.com/2026/08/24/networking-traffic/metaroce-rdma-transport-ai-ethernet/
  - https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/
  - https://lwn.net/Articles/1094511/
  - https://www.usenix.org/conference/usenixsecurity21/presentation/rothenberger
created: 2026-11-28
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One-Sided and Two-Sided Operations|One-Sided and Two-Sided Operations]]
    - [[#Queue Pairs and Their Transport Types|Queue Pairs and Their Transport Types]]
    - [[#The NIC Is a Cache|The NIC Is a Cache]]
    - [[#Lossless Versus Lossy Fabrics|Lossless Versus Lossy Fabrics]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Reads Without the Server: Pilaf and FaRM|Reads Without the Server: Pilaf and FaRM]]
    - [[#Transactions over RDMA: FaRM's Commit|Transactions over RDMA: FaRM's Commit]]
    - [[#The Counter-Argument: RPCs Win|The Counter-Argument: RPCs Win]]
    - [[#Consensus over RDMA: Mu|Consensus over RDMA: Mu]]
    - [[#Choosing One-Sided or RPC|Choosing One-Sided or RPC]]
    - [[#Making RDMA Survive the Network|Making RDMA Survive the Network]]
    - [[#The New Transports|The New Transports]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

> This note is about RDMA and datacenter transports **as a building block for distributed systems**: what one-sided memory access does to key-value stores, transactions and consensus, and how the transport underneath went from lossless fabrics to lossy, multipath designs. The verbs API and how RDMA compares with DPDK and XDP on one host are in [[Kernel Bypass Networking]] (Operating Systems). GPU memory as an RDMA target is in [[GPUDirect RDMA and Storage]]. RDMA fabrics for AI training clusters (rails, Clos layouts, NCCL) are in [[GPU Cluster Infrastructure]].

## ***TL;DR***
---
*RDMA lets a network card read and write another machine's memory without that machine's CPU running any code. That makes a network round trip cost a couple of microseconds instead of tens, and it changes how you design key-value stores, transactions and consensus, but it also moves failure handling, flow control and security into places software used to own.*

- **The speed-up is real.** On FaRM's 40 Gb/s RoCE cluster, unloaded RDMA latency was at least 12x lower than TCP, and at peak load TCP's latency was at least 145x higher than RDMA messaging ([Dragojević et al., NSDI 2014](https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf)). Microsoft measured a 99th-percentile latency of 90 µs for RDMA against 700 µs for TCP in production ([Guo et al., SIGCOMM 2016](https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf)).
- **One-sided versus RPC is the core design choice.** One-sided reads skip the remote CPU (Pilaf, FaRM), but a lookup that needs two dependent reads already loses to one well-built RPC. FaSST (2016) and eRPC (2019) showed that fast RPCs (10 million per core, 2.3 µs median) are often the better tool ([Kalia et al., NSDI 2019](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf)).
- **Protocols get rebuilt around memory.** FaRM commits a transaction with $P_w(f+3)$ one-sided writes and reached 140 million TATP transactions per second on 90 machines ([FaRM, SOSP 2015](https://pdos.csail.mit.edu/6.824/papers/farm-2015.pdf)). Mu replicates a request in about 1.3 µs and fails over in 873 µs by revoking RDMA *write permissions* instead of exchanging messages ([Aguilera et al., OSDI 2020](https://arxiv.org/pdf/2010.06288)).
- **The transport is the hard part.** Classic RoCE assumed a lossless network (PFC) because its NICs recover from loss with go-back-N. PFC brought deadlocks, pause storms and head-of-line blocking. Every newer transport (IRN, AWS SRD, Google Falcon, Ultra Ethernet, MetaRoCE) instead tolerates loss, retransmits selectively and sprays packets across many paths.
- **Now (Nov 2026):** Ultra Ethernet 1.1 shipped on 12 October 2026, 800G NICs that implement its ideas (Broadcom Thor Ultra) were shown at Hot Chips in August, and Meta described MetaRoCE in August. RDMA is mainstream outside AI too: around 70% of Azure's traffic was RDMA in early 2023 ([Bai et al., NSDI 2023](https://www.usenix.org/system/files/nsdi23-bai.pdf)).

## ***The Problem***
---
*Once a datacenter round trip took microseconds rather than milliseconds, the software around it (system calls, copies, interrupts, thread wake-ups) became most of the cost. RDMA removes that software, but only by handing the NIC a job the CPU used to do.*

Classic distributed systems were designed when a network hop cost hundreds of microseconds and a disk write cost milliseconds. [[Raft]] or [[Paxos]] could afford a few messages per decision, and a key-value store could afford a kernel TCP stack on both ends. Three things changed:

- **The wire got fast.** At tens to hundreds of gigabits per second and a couple of microseconds per hop inside a rack, the kernel's per-message work (copies, interrupts, scheduling) costs more than moving the bytes ([[Kernel Bypass Networking]] has the per-packet budget).
- **Memory became the store.** In-memory databases and caches keep the whole dataset in DRAM, so a request's useful work can be a few hundred nanoseconds. Spending 30 µs of network stack on it wastes most of the machine.
- **The remote CPU became the bottleneck.** A server answering small requests spends its cores on networking, not on the work. Pilaf's single core served over 1.3 million operations per second, where Memcached and Redis managed under 60 thousand per core over IP on the same InfiniBand hardware ([Mitchell et al., ATC 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/pilaf-usenix13.pdf)).

RDMA answers all three by letting the NIC move data straight into application memory. The price is that the protocols on top have to be redesigned: a server can no longer check a lease, take a lock or validate a request if it never sees the request.

## ***Foundations***
---
*Four ideas explain almost every RDMA design decision: whether the remote CPU is involved, which transport a queue pair uses, how much state the NIC can hold, and what the network does when it is full.*

### One-Sided and Two-Sided Operations

*One-sided verbs act on remote memory with no remote code; two-sided verbs deliver a message that the remote CPU must handle. The choice decides who does the work and who is in charge of correctness.*

| Kind | Verbs | Remote CPU | Like |
|---|---|---|---|
| **Two-sided** | SEND / RECV | Handles every message (posts receive buffers, polls completions) | A fast message queue |
| **One-sided** | READ, WRITE, atomics (compare-and-swap, fetch-and-add) | Not involved; the NIC serves the request from registered memory | A remote load or store |

A one-sided operation names a remote address and a key for a *registered memory region*. Memory must be registered (pinned, with its address translation given to the NIC) before the NIC may touch it. The verbs code itself is in [[Kernel Bypass Networking]].

### Queue Pairs and Their Transport Types

*Every RDMA endpoint is a queue pair (QP): a send queue and a receive queue. Its transport type decides which verbs work and how much the NIC must remember.*

| Transport | Connected? | Reliable? | Verbs allowed |
|---|---|---|---|
| **RC** (Reliable Connected) | Yes, one QP per peer | Yes | SEND/RECV, WRITE, READ, atomics |
| **UC** (Unreliable Connected) | Yes | No | SEND/RECV, WRITE (no READ) |
| **UD** (Unreliable Datagram) | No, one QP talks to anyone | No | SEND/RECV only |

Source: Table 1 of [Kalia et al., ATC 2016](https://www.usenix.org/conference/atc16/technical-sessions/presentation/kalia). So one-sided READs and atomics need RC, and RC needs a QP per peer. That single fact drives the scalability debate below.

### The NIC Is a Cache

*An RDMA NIC keeps per-connection state, address translations and work requests in a small on-chip memory. When the working set no longer fits, each miss becomes a slow read over PCIe, and throughput falls off a cliff.*

- **Connections.** eRPC measured that each RC connection needs about 375 bytes of NIC SRAM and the NIC caches about 2 MB, so ConnectX-5 RDMA throughput fell by about 50% at 5,000 connections ([Kalia et al., NSDI 2019](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf)).
- **Address translations.** FaRM found that registering ordinary 4 KB pages overflowed the NIC's page-table cache: request rate dropped 4x beyond 16 MB of registered memory. Its fix, a driver that hands out physically contiguous 2 GB regions, kept the rate flat at 100 GB ([FaRM, NSDI 2014](https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf)).
- **Design rules follow.** Kalia et al. measured a 70x throughput gap between the best and worst ways of using the same hardware, and recommend batching doorbells, avoiding completion events (unsignaled verbs), using large pages and keeping the number of QPs small ([ATC 2016](https://www.usenix.org/conference/atc16/technical-sessions/presentation/kalia)).

$$
C_{NIC} \;\ge\; N_{QP} \cdot s_{QP}
$$

*In words:* connection state fits only while the number of QPs times the state per QP stays under the NIC's cache. *Example:* with $s_{QP} \approx 375$ B and $C_{NIC} \approx 2$ MB, at most about $2{,}000{,}000 / 375 \approx 5{,}300$ connections fit, which is where eRPC saw throughput halve. FaRM's way out was to share QPs: with $m$ machines and $t$ threads, one QP per thread pair needs $2mt$ QPs per machine, sharing each among $q$ threads needs $2mt/q$ ([FaRM, NSDI 2014](https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf)). For an illustrative 90 machines and 16 threads, that is 2,880 QPs at $q = 1$ and 720 at $q = 4$.

### Lossless Versus Lossy Fabrics

*InfiniBand was built never to drop packets, and early RDMA NICs were built on that promise. Moving RDMA onto Ethernet (RoCE) meant either making Ethernet lossless or making the NIC good at loss.*

- **InfiniBand** is its own fabric with credit-based link flow control: a sender transmits only when the next hop has buffer space.
- **RoCEv2** carries the same verbs over UDP/IP so they route across ordinary Ethernet. Because its NICs recovered from loss with *go-back-N* (resend everything after the gap), operators made Ethernet lossless with **Priority Flow Control (PFC)**, which pauses an upstream link when a buffer fills ([Mittal et al., IRN, SIGCOMM 2018](https://arxiv.org/pdf/1806.08159)).
- **PFC's costs.** Pausing a link also stops innocent flows sharing it (head-of-line blocking) and pushes congestion back through the network. IRN lists "head-of-the-line blocking, congestion spreading, and occasional deadlocks" (same source).
- **Bandwidth-delay product.** The amount of data a sender can usefully have in flight is

$$
\mathrm{BDP} = B \times \mathrm{RTT}
$$

*In words:* the link's rate times the round-trip time is how much data fills the pipe. *Example (illustrative):* a 25 Gb/s link with a 6 µs round trip has $25 \times 10^9 \times 6 \times 10^{-6} = 150{,}000$ bits, about 19 KB, in flight. eRPC uses this: with about 19 KB of BDP and switch buffers of about 12 MB, capping each flow at one BDP keeps drops rare without PFC ([eRPC](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf)). IRN uses the same cap (BDP-FC) in hardware.

## ***How We Got Here***
---
*RDMA came from HPC interconnects, moved onto Ethernet around 2010 to 2014, and then went through two waves: systems researchers rebuilding storage and transactions around one-sided memory access (2013 to 2020), and operators rebuilding the transport so it survives large, lossy Ethernet fabrics (2016 to now).*

```mermaid
timeline
    title RDMA as a distributed systems building block
    1999 : InfiniBand Trade Association formed
    2010 : RoCE v1, RDMA verbs over Ethernet
    2013 : Pilaf, gets served by one-sided reads
    2014 : RoCEv2, routable over UDP/IP : FaRM at NSDI, a cluster as shared memory
    2015 : FaRM transactions at SOSP : DCQCN congestion control
    2016 : Microsoft RoCE at scale, deadlocks and pause storms : Kalia's design guidelines : FaSST, RPCs beat one-sided
    2018 : IRN, RDMA without PFC : Homa, receiver-driven transport
    2019 : eRPC, fast RPCs on lossy Ethernet
    2020 : Mu, microsecond consensus : AWS SRD, multipath out-of-order transport
    2023 : Azure, about 70% of traffic is RDMA : Google opens Falcon
    2025 : Ultra Ethernet 1.0 : Falcon paper at SIGCOMM
    2026 : MetaRoCE and Thor Ultra (Aug) : Homa upstreaming series (Sep) : Ultra Ethernet 1.1 (Oct)
```

- **The HPC root.** InfiniBand dates from 1999 and gave RDMA its verbs; RoCE (2010) and RoCEv2 (2014) brought them to Ethernet ([Wikipedia, RoCE](https://en.wikipedia.org/wiki/RDMA_over_Converged_Ethernet)).
- **The systems wave.** Pilaf (2013) showed gets could bypass the server. FaRM (2014, 2015) turned a cluster's memory into one transactional store. Then the same group that wrote HERD measured the hardware carefully (2016) and argued, in FaSST (2016) and eRPC (2019), that two-sided RPCs were usually better. Mu (2020) carried one-sided thinking into consensus.
- **The operator wave.** Microsoft deployed RoCEv2 across "hundreds of thousands of servers" and found a PFC deadlock, NIC pause-frame storms and a livelock caused by go-back-0 recovery ([SIGCOMM 2016](https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf)). DCQCN added ECN-based rate control ([SIGCOMM 2015](https://www.microsoft.com/en-us/research/publication/congestion-control-for-large-scale-rdma-deployments/)). IRN (2018) showed that selective retransmission removes the need for PFC. AWS (SRD, 2020) and Google (Falcon, 2023) built their own lossy, multipath transports instead of RoCE, and the industry standardised that direction as Ultra Ethernet (2025).

## ***How It Works***
---
*Five designs show the space: one-sided reads with self-checking data (Pilaf, FaRM), transactions built from one-sided writes (FaRM), RPCs on cheap datagrams (FaSST, eRPC), consensus enforced by memory permissions (Mu), and the transports that make all of it work on big Ethernet fabrics.*

### Reads Without the Server: Pilaf and FaRM

*If clients read server memory directly, the server cannot stop a read from overlapping a write. Both systems detect torn reads on the client side and retry.*

- **Pilaf** keeps writes on the server: "clients send all put requests to the server", so only read-write races remain. Gets read the hash table and value with one-sided reads, and every root object and pointer carries a checksum; a reader that sees a half-written entry fails the check and retries. CRC32 would have collided about once every 54 minutes at Pilaf's put rate, so it uses CRC64. With more than 20,000 keys, under 0.01% of gets needed a retry ([Mitchell et al., ATC 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/pilaf-usenix13.pdf)).
- **FaRM** puts a version number in each object's header *and* at the start of every cache line. A lock-free read is one RDMA read that "checks if the header version is unlocked and matches all the cache line versions"; if not, it backs off and retries ([NSDI 2014](https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf)). This works because the NIC writes and reads memory a cache line at a time, so a torn object shows mismatched versions.
- **Messages as memory.** FaRM's messaging is itself one-sided: each sender owns a ring buffer on the receiver and appends with RDMA writes; the receiver polls the slot at the head. A non-zero trailer means the whole message has arrived, which relies on the NIC performing writes "in increasing address order" (same source).
- **Result.** A 20-machine FaRM cluster did 167 million key-value lookups per second at 31 µs in the abstract; the body's uniform-key run reports 146 million at 35 µs (same source).

### Transactions over RDMA: FaRM's Commit

*FaRM runs optimistic transactions whose commit uses one-sided writes into logs on other machines, so backups never spend CPU on the critical path. The catch is that a server cannot check its own lease before memory is read, so membership has to be precise.*

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P as Primary (written objects)
    participant B as Backup (f copies)
    participant R as Primary (read-only objects)
    C->>P: LOCK record (one-sided write into P's log)
    P-->>C: Locked at expected versions (CAS), reply message
    C->>R: VALIDATE (one-sided read of object versions)
    R-->>C: Versions unchanged
    C->>B: COMMIT-BACKUP record (one-sided write to non-volatile log)
    B-->>C: NIC hardware ack, backup CPU not interrupted
    C->>P: COMMIT-PRIMARY record (one-sided write)
    Note over P: Apply in place, bump version, unlock
    C-->>P: TRUNCATE later, piggybacked on future records
```

Source: §4 of [Dragojević et al., SOSP 2015](https://pdos.csail.mit.edu/6.824/papers/farm-2015.pdf). Validation switches from one-sided reads to an RPC when a primary holds more than four read objects.

$$
W_{commit} = P_w\,(f + 3)
$$

*In words:* the commit phase costs $f + 3$ one-sided writes for each primary holding written objects ($P_w$), where $f$ is the number of backups, plus one one-sided read per remote read-only object ($P_r$). *Example:* a transfer that writes accounts on 2 primaries, each with $f = 2$ backups, costs $2 \times 5 = 10$ one-sided writes, and reading a third account's balance adds 1 read.

**Leases without the server's help.** FaRM used 10 ms leases renewed every fifth of the period. A server can't refuse a one-sided read after its lease expires, because its CPU never sees the read, so FaRM uses *precise membership*: machines only issue one-sided operations to current members and ignore replies from outside the new configuration. A new configuration is committed in ZooKeeper with a compare-and-swap on its ID, after the old leases expire (same source; see [[Leases and Fencing]] and [[Coordination Services]]). FaRM peaked at 140 million TATP transactions per second on 90 machines and recovered from a failure in a median of about 50 ms.

### The Counter-Argument: RPCs Win

*Kalia, Kaminsky and Andersen argued twice that one-sided RDMA is the wrong default: connected QPs don't scale, and data structures that need several dependent reads cost more round trips than one RPC.*

- **FaSST (OSDI 2016)** ran transactions over two-sided RPCs on *unreliable datagram* QPs: one QP per thread instead of one per peer, and one round trip to read and lock a key instead of two. It reached about 3.55 million TATP transactions per second per machine on 50 nodes, "almost 2x" FaRM with about half the hardware. Sharing connected QPs to save NIC cache cut one-sided read throughput per thread by up to 5.4x. UD can drop packets, but the authors saw none in over 50 PB of traffic, so FaSST simply restarts a process on a lost packet ([FaSST](https://www.pdl.cmu.edu/ftp/Storage/fasst_osdi.pdf)).
- **eRPC (NSDI 2019, best paper)** went further: no RDMA requirement and no lossless network. It does up to 10 million small RPCs per second per core, 2.3 µs median latency, 75 Gb/s on one core for large messages, and keeps peak throughput at 20,000 connections per node because connection state lives in host memory, not on the NIC. It tolerates loss with go-back-N on rare drops and gives at-most-once execution. [[Raft]] over eRPC replicated a PUT three ways in 5.5 µs median ([Kalia et al.](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf)).

### Consensus over RDMA: Mu

*Mu replaces most of Paxos's messages with RDMA writes into followers' logs, and replaces leader election's "stop listening to the old leader" step with the NIC itself refusing writes from anyone but the current leader.*

- **Replicated state.** Each replica's log holds a minimum proposal number, a first-undecided offset and an array of `(propNr, value)` slots. The leader writes slots directly into a majority of followers' logs with RDMA writes ([Aguilera et al., OSDI 2020](https://arxiv.org/pdf/2010.06288)).
- **One writer by construction.** "Mu uses RDMA write permissions to guarantee that a replica's log can be written by only one leader." A new leader has followers revoke write permission from old leaders, so a deposed leader's writes fail at the NIC. This is [[Leases and Fencing|fencing]] done in hardware.
- **Failure detection by reading.** Instead of heartbeat timeouts, followers read the leader's counter with RDMA reads and keep a score from 0 to 15 that rises when the counter moved and falls when it didn't; below 2 the leader is suspected, above 6 it is trusted again.
- **Numbers.** About 1.3 µs median to replicate a small request (99th percentile 1.6 µs), at least 2.7x lower than DARE, Hermes or APUS. Fail-over took 873 µs median: about 600 µs to detect and a mean of 244 µs to switch permissions.

*Example, 3 replicas (simplified from the paper's protocol):* leader L writes slot 7 into its own log and into F1's and F2's logs (two RDMA writes, acked by the NICs) and the value is decided once a majority holds it. L then stalls. F1's score for L drops below 2 after roughly 600 µs; F1 asks F2 to revoke L's write permission and grant F1's, and reads F2's log to recover slot 8 if it exists. When L wakes up and writes slot 8 into F2, the NIC rejects it. Total: under a millisecond, against the hundreds of milliseconds of typical [[Raft]] election timeouts.

### Choosing One-Sided or RPC

*The rule of thumb: count dependent round trips. One one-sided read beats an RPC; two usually don't.*

$$
T_{\text{one-sided}} = k \cdot t_{read} \qquad T_{RPC} = t_{rpc} + t_{handler}
$$

*In words:* a lookup that needs $k$ dependent one-sided reads costs $k$ read round trips; an RPC costs one round trip plus the server's handler time. *Example:* on eRPC's ConnectX-4 cluster a small RDMA read took 2.9 µs and an eRPC call 3.7 µs ([eRPC](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf)). A hash lookup that finds the value in one read (FaRM's inline values) takes 2.9 µs and wins. One that reads an index bucket, then follows a pointer, takes $2 \times 2.9 = 5.8$ µs and loses to the 3.7 µs RPC, even before counting retries on torn reads.

| Prefer one-sided when | Prefer RPC when |
|---|---|
| The remote CPU is busy or absent (memory pools, see [[Disaggregated Systems]]) | The operation needs logic: locks, index traversal, validation |
| One read finds the data (inline values, fixed layouts) | Data structures need several dependent hops |
| The peer set is small, so RC QPs fit in the NIC cache | Thousands of peers, so connection state must live in host memory |
| Writers can be confined (single writer, or server-side puts) | Many concurrent writers on shared structures |

### Making RDMA Survive the Network

*Large RoCE deployments taught operators that the transport, not the verbs, decides whether RDMA is safe to run. The industry's answer moved from "make the network lossless" to "make the NIC handle loss".*

- **Microsoft (2016)** ran RoCEv2 with PFC over layer 3 by carrying priority in DSCP rather than VLAN tags, and built watchdogs on NICs and top-of-rack switches to stop a broken NIC's pause storm from halting the network ([Guo et al.](https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf)).
- **Azure storage (2018 to 2023)** put RDMA under both storage backend (2018) and compute-to-storage frontend traffic (2019), and across datacenters in a region (from 2020). It had to tune DCQCN and switch buffers together, run three NIC generations whose DCQCN behaved differently, and keep a PFC watchdog that disables PFC on a queue paused for hundreds of milliseconds. RDMA cut host CPU by up to 34.5% against TCP and 1 MB I/O latency by 23.8% for reads and 15.6% for writes ([Bai et al., NSDI 2023](https://www.usenix.org/system/files/nsdi23-bai.pdf)).
- **IRN (2018)** made two changes to RoCE NICs, selective retransmission and a BDP cap on in-flight packets, and then performed better *without* PFC than RoCE did with it: 2.8 to 3.7x better in the default scenario, for 3 to 10% extra NIC cache ([Mittal et al.](https://arxiv.org/pdf/1806.08159)).

### The New Transports

*Every transport designed since 2018 makes the same three moves: drop the lossless requirement, spray each connection's packets over many paths, and let packets land out of order with selective retransmission. They differ in API and in where congestion control runs.*

```mermaid
flowchart LR
    subgraph Old["RoCEv2 (2014)"]
        A1["One path per flow (ECMP hash)"] --> A2["In-order delivery"] --> A3["Go-back-N on loss"] --> A4["Needs PFC (lossless)"]
    end
    subgraph New["SRD, Falcon, UET, MetaRoCE"]
        B1["Spray packets over many paths"] --> B2["Place out of order in memory"] --> B3["Selective retransmit"] --> B4["Lossy fabric, no PFC"]
    end
    Old -. "deadlocks, pause storms, ECMP collisions" .-> New
```

| Transport | Owner, year | Ordering | Multipath | Congestion control | API |
|---|---|---|---|---|---|
| **RoCEv2 + PFC** | IBTA, 2014 | In order (go-back-N) | No, one ECMP path per flow | DCQCN (ECN) | Verbs |
| **SRD** | AWS, 2020 | Reliable but out of order; order restored above | Sprays over "as many network paths as possible" | Per-connection rate and in-flight limits, BBR-like | EFA, libfabric |
| **Homa** | Stanford, 2018 | Per message | Not its focus | Receiver-driven grants, network priorities, SRPT | Message sockets |
| **Falcon** | Google, 2023 (SIGCOMM 2025) | Flexible per upper layer | Yes, path changes via IPv6 flow labels (PLB) | Swift variant (delay-based), fabric and NIC windows | Verbs and NVMe mappings |
| **Ultra Ethernet (UET)** | UEC, 2025 | Modes: RUD (default), ROD, RUDI, UUD | Per-packet entropy values | NSCC (sender), optional RCCC (receiver credits); programmable in 1.1 | libfabric; verbs mapping in 1.1 |
| **MetaRoCE** | Meta, 2026 | Out-of-order placement | Distinct UDP source port per path | ECN AIMD plus receiver rate hints | Verbs |

Sources: [SRD, IEEE Micro 2020](https://saeed.github.io/CS8803_DNS_Spring2025/assets/srd.pdf); [Homa, SIGCOMM 2018](https://arxiv.org/pdf/1803.09615); [Falcon, SIGCOMM 2025](https://courses.grainger.illinois.edu/ece509/fa2026/papers/falcon.pdf); [UET design paper, 2025](https://arxiv.org/html/2508.08906v1); [UEC 1.1 coverage](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html); [MetaRoCE, Aug 2026](https://engineering.fb.com/2026/08/24/networking-traffic/metaroce-rdma-transport-ai-ethernet/).

- **Why multipath matters.** SRD's authors note that a sender can reroute a retransmission around a failed path immediately, where waiting for routing to converge takes two to three orders of magnitude longer ([SRD](https://saeed.github.io/CS8803_DNS_Spring2025/assets/srd.pdf)). Falcon's rack-level simulation reports up to 180x lower latency with multipath than single-path, and sustained load of 90% of fabric capacity against 60% ([Falcon](https://courses.grainger.illinois.edu/ece509/fa2026/papers/falcon.pdf)). Hashing each flow onto one path is the "entropy problem" in [[GPU Cluster Infrastructure]].
- **Why loss tolerance matters.** Falcon reports up to 65% more goodput than RoCE under loss and says RoCE's go-back-N goodput drops by up to 3.4x; MetaRoCE keeps about 86% throughput at 1% packet loss in Meta's validation (same sources).
- **Connectionless setup.** UET's packet delivery contexts are created on the first packet, without a handshake, and the design targets "millions of network endpoints" ([UET paper](https://arxiv.org/html/2508.08906v1)). That is the NIC-cache problem from [[#The NIC Is a Cache|above]] solved by keeping little long-lived state per peer.
- **Homa's angle** is tail latency for short messages: the receiver grants bandwidth, short messages go first (SRPT, see [[Queueing Theory for Systems]]), and the first round trip's bytes are sent without waiting. It reported 99th-percentile round trips under 15 µs for short messages at 80% load on 10 Gb/s ([Homa](https://arxiv.org/pdf/1803.09615)); see [[Tail Latency and Hedging]].

## ***Where It Is Now***
---
*As of November 2026, the transport question is settling on lossy, multipath, NIC-driven designs, with 800G hardware shipping and two competing open specifications. The systems side is quieter: one-sided designs live on in memory disaggregation and AI data movement, while general services mostly use fast RPCs.*

| Date | Event |
|---|---|
| Jun 2025 | Ultra Ethernet 1.0: a new transport with packet spraying, new congestion control and a libfabric API ([UET paper](https://arxiv.org/html/2508.08906v1)) |
| Sep 2025 | Falcon paper at SIGCOMM; first hardware is an ASIC block in Intel's 200 Gb/s E2100 IPU at 5 to 6% of die area ([Falcon](https://courses.grainger.illinois.edu/ece509/fa2026/papers/falcon.pdf)) |
| Aug 24, 2026 | Meta describes MetaRoCE: verbs API kept, no PFC, out-of-order placement, 256-bit per-path SACK bitmaps. Validated on AMD Pensando NICs in a 64-node cluster; no production rollout described; Meta had planned a spec and DPDK reference implementation for the October 2026 OCP summit ([Meta](https://engineering.fb.com/2026/08/24/networking-traffic/metaroce-rdma-transport-ai-ethernet/)), and there announced open-source MetaRoCE implementations ([Meta, Oct 2026](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)) |
| Aug 25, 2026 | Broadcom's Thor Ultra at Hot Chips: 800 GbE, PCIe Gen6, sprays across up to eight planes, out-of-order placement, selective ACK/NACK, receiver credit-based congestion control, over 64K queue pairs, P4-like programmable congestion control ([ServeTheHome](https://www.servethehome.com/broadcom-thor-ultra-ethernet-nic-at-hot-chips-2026/)) |
| Sep 14, 2026 | John Ousterhout posts a net-next series to begin upstreaming Homa into Linux; I found no sign it has merged ([LWN](https://lwn.net/Articles/1094511/)) |
| Oct 12, 2026 | Ultra Ethernet 1.1: a scale-up profile for short links between accelerators, a smaller forwarding header, in-network collectives, congestion signalling (CSIG) from the bottleneck switch, programmable congestion management, and an RDMA verbs mapping ([Network World, Oct 14, 2026](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html)) |

- **Ordinary cloud traffic is RDMA too.** Azure reported around 70% of its traffic as RDMA, with intra-region RDMA in all public regions, measured in early 2023 ([Bai et al.](https://www.usenix.org/system/files/nsdi23-bai.pdf)); no newer public figure was found.
- **Where one-sided designs live now.** Remote memory pools and buffer pools ([[Disaggregated Systems]]), KV-cache transfer between prefill and decode GPUs ([[Prefill-Decode Disaggregation]], [[GPUDirect RDMA and Storage]]) and [[Collective Communication|collective communication]] ([[Multi-GPU Communication - NVLink and NCCL]]). Inside a rack, [[CXL Memory Pooling and Sharing]] now competes with RDMA: shared CXL beat TCP but not RDMA for messaging on a PCIe 4.0 prototype.
- **The verbs API survives the transport change.** MetaRoCE keeps verbs, UEC 1.1 adds a verbs mapping, and Falcon maps verbs onto its transactions, so existing RDMA software can move to the new transports.

## ***Trade-offs & Open Problems***
---
*RDMA trades CPU time for complexity in three places: the NIC (limited state, firmware bugs), the network (congestion and loss behaviour), and the protocol (correctness when the remote CPU never sees a request).*

| Choice | Gains | Costs |
|---|---|---|
| One-sided reads | No remote CPU; lowest latency for one hop | Torn reads need versions or checksums; multi-hop structures lose; server can't check leases |
| One-sided writes into logs (FaRM, Mu) | Backups and followers spend no CPU | Correctness needs precise membership or NIC permissions; slots must be self-describing |
| Two-sided RPC (FaSST, eRPC) | General, scales to many peers, works on lossy Ethernet | Remote CPU on every request; a few hundred ns more per call |
| RoCE with PFC | Works with existing NICs | Deadlocks, pause storms, head-of-line blocking; heavy tuning |
| Lossy multipath transports | No PFC, survives loss and path failures | New NICs; competing specs (UEC, Falcon, MetaRoCE, SRD) |

- **Failure semantics of shared memory.** A machine can crash between two one-sided writes, leaving a lock held or a half-applied update in another machine's memory, and nothing on the remote side notices. FaRM handles it with leases plus precise membership and log draining; Mu with permissions. Fully disaggregated designs recover a crashed client from logs it left in the pool (FUSEE, rTX, Lotus), but a general answer is open; see [[Partial Failure in Shared Memory]] and [[Failure Models]].
- **Ordering assumptions.** FaRM's ring buffers and lock-free reads rely on how NICs write memory (increasing addresses, cache-line granularity). Out-of-order placement in UET and MetaRoCE changes what a poller can safely assume about partially arrived data; protocols that poll memory need explicit completion signals.
- **Security.** One-sided access means a valid key grants access to memory with no software check. ReDMArk showed packet injection by impersonation, unauthorized memory access and denial-of-service against InfiniBand-style designs and RDMA NICs ([Rothenberger et al., USENIX Security 2021](https://www.usenix.org/conference/usenixsecurity21/presentation/rothenberger)). Falcon adds PSP encryption to its connections ([Google, 2023](https://cloud.google.com/blog/topics/systems/introducing-falcon-a-reliable-low-latency-hardware-transport/)).
- **Gray failures.** A misbehaving NIC can pause a whole network (Microsoft) and NIC generations interact badly (Azure). These are classic [[Gray and Fail-Slow Failures]], and [[Fleet Health and Hardware Screening]] runs multi-node RDMA tests for the same reason.
- **Failovers are expensive.** Azure calls large-scale RDMA failovers serious incidents ([Bai et al.](https://www.usenix.org/system/files/nsdi23-bai.pdf)), because falling back to TCP moves load back onto host CPUs at the worst moment.
- **Which transport wins.** UEC, Falcon, SRD and MetaRoCE solve the same problem in incompatible ways; whether they converge is open as of November 2026.

## ***Resources***
---
*Read FaRM (2015) and eRPC (2019) as the two poles of the design debate, Kalia's 2016 guidelines for why hardware details matter, and IRN plus the Falcon paper for the transport story.*

**Systems built on RDMA**
- [Using One-Sided RDMA Reads to Build a Fast, CPU-Efficient Key-Value Store](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/pilaf-usenix13.pdf): Mitchell, Geng and Li, ATC 2013 (Pilaf).
- [FaRM: Fast Remote Memory](https://rcs.uwaterloo.ca/~ali/cs854-f23/papers/farm.pdf): Dragojević et al., NSDI 2014.
- [No compromises: distributed transactions with consistency, availability, and performance](https://pdos.csail.mit.edu/6.824/papers/farm-2015.pdf): Dragojević et al., SOSP 2015.
- [Design Guidelines for High Performance RDMA Systems](https://www.usenix.org/conference/atc16/technical-sessions/presentation/kalia): Kalia, Kaminsky and Andersen, ATC 2016.
- [FaSST: Fast, Scalable and Simple Distributed Transactions with Two-Sided (RDMA) Datagram RPCs](https://www.pdl.cmu.edu/ftp/Storage/fasst_osdi.pdf): Kalia, Kaminsky and Andersen, OSDI 2016.
- [Datacenter RPCs can be General and Fast](https://pdos.csail.mit.edu/6.824/papers/erpc.pdf): Kalia, Kaminsky and Andersen, NSDI 2019 (eRPC).
- [Microsecond Consensus for Microsecond Applications](https://arxiv.org/pdf/2010.06288): Aguilera et al., OSDI 2020 (Mu).

**Running RDMA at scale**
- [RDMA over Commodity Ethernet at Scale](https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/microsoftrdma.pdf): Guo et al., SIGCOMM 2016.
- [Congestion Control for Large-Scale RDMA Deployments](https://www.microsoft.com/en-us/research/publication/congestion-control-for-large-scale-rdma-deployments/): Zhu et al., SIGCOMM 2015 (DCQCN).
- [Empowering Azure Storage with RDMA](https://www.usenix.org/system/files/nsdi23-bai.pdf): Bai et al., NSDI 2023.
- [ReDMArk: Bypassing RDMA Security Mechanisms](https://www.usenix.org/conference/usenixsecurity21/presentation/rothenberger): Rothenberger et al., USENIX Security 2021.

**Transports**
- [Revisiting Network Support for RDMA](https://arxiv.org/pdf/1806.08159): Mittal et al., SIGCOMM 2018 (IRN).
- [Homa: A Receiver-Driven Low-Latency Transport Protocol Using Network Priorities](https://arxiv.org/pdf/1803.09615): Montazeri et al., SIGCOMM 2018.
- [A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC](https://saeed.github.io/CS8803_DNS_Spring2025/assets/srd.pdf): Shalev et al., IEEE Micro 2020 (AWS SRD).
- [Introducing Falcon](https://cloud.google.com/blog/topics/systems/introducing-falcon-a-reliable-low-latency-hardware-transport/): Google, Oct 2023; [Falcon: A Reliable, Low Latency Hardware Transport](https://courses.grainger.illinois.edu/ece509/fa2026/papers/falcon.pdf), SIGCOMM 2025.
- [Ultra Ethernet's Design Principles and Architectural Innovations](https://arxiv.org/html/2508.08906v1): Hoefler et al., Aug 2025.
- [Ultra Ethernet 1.1](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html): Network World, Oct 2026.
- [MetaRoCE](https://engineering.fb.com/2026/08/24/networking-traffic/metaroce-rdma-transport-ai-ethernet/): Meta Engineering, Aug 2026.
- [Broadcom Thor Ultra at Hot Chips 2026](https://www.servethehome.com/broadcom-thor-ultra-ethernet-nic-at-hot-chips-2026/): ServeTheHome, Aug 2026.
- [Begin upstreaming Homa transport protocol](https://lwn.net/Articles/1094511/): netdev posting via LWN, Sep 2026.

## ***Related Notes***
---
*The OS note explains the verbs API; the GPU notes cover RDMA into GPU memory; the distributed systems notes cover what was built on top.*

- [[Kernel Bypass Networking]] — Verbs, RDMA versus DPDK, XDP and AF_XDP on one host.
- [[GPUDirect RDMA and Storage]] — NICs writing straight into GPU memory.
- [[Multi-GPU Communication - NVLink and NCCL]] — The collective library that drives most RDMA traffic in AI clusters.
- [[GPU Cluster Infrastructure]] — RoCE versus InfiniBand, rail-optimised fabrics, congestion control at AI scale.
- [[Disaggregated Systems]] — Remote memory pools and the latency ladder that RDMA sits on.
- [[CXL Memory Pooling and Sharing]] — The rack-scale load-store alternative measured against RDMA.
- [[Disaggregated Memory Indexes]] — B+trees, radix trees, hash tables and LSMs built from one-sided RDMA on memory pools, and tree tiering on CXL.
- [[Partial Failure in Shared Memory]] — Crashed clients and lock holders in RDMA and CXL shared memory: FUSEE's embedded logs, rTX's repairable lease locks, Lotus's disposable lock tables.
- [[Distributed Transactions]] — FaRM's optimistic commit in the wider family of commit protocols.
- [[Raft]] — Replicated in 5.5 µs over eRPC.
- [[Paxos]] — The protocol Mu runs over RDMA writes.
- [[Synchronous Datacenter Replication]] — Lock-step replication rounds over RDMA and FPGA SmartNICs; Chora v2 benchmarks against Mu.
- [[Leases and Fencing]] — FaRM's leases and precise membership; Mu's permission-based fencing.
- [[Coordination Services]] — ZooKeeper holds FaRM's configuration.
- [[Tail Latency and Hedging]] — Microsecond fabrics and their tails.
- [[Queueing Theory for Systems]] — SRPT, which Homa approximates.
- [[Gray and Fail-Slow Failures]] — Pause storms and misbehaving NICs.
- [[Fleet Health and Hardware Screening]] — Multi-node RDMA tests before nodes take work.
- [[Prefill-Decode Disaggregation]] — KV-cache transfer over RDMA.
- [[Linux Networking Stack]] — The kernel path RDMA bypasses.
- [[Collective Communication]] — The all-reduce and all-to-all algorithms that run over RDMA between nodes.
- [[In-Network Computing]] — Switch and NIC offloads, and MTP, a transport built for messages that offloads answer, hold or drop.
