---
tags:
  - distributed-systems
  - frontier
  - disaggregated-memory
  - indexing
  - rdma
  - cxl
  - b-tree
  - hashing
status: complete
sources:
  - https://www.usenix.org/conference/atc21/presentation/zuo
  - https://arxiv.org/abs/2112.07320v2
  - https://cacm.acm.org/research-highlights/designing-an-efficient-tree-index-on-disaggregated-memory
  - https://www.usenix.org/system/files/osdi23-luo.pdf
  - https://usenix.org/conference/fast23/presentation/li-pengfei
  - https://www.cs.purdue.edu/homes/csjgwang/pubs/ICDE23_dLSM.pdf
  - https://river861.github.io/publication/2024-11-04-CHIME
  - https://arxiv.org/pdf/2405.14502
  - https://api.crossref.org/works/10.1145%2F3689031.3696062
  - https://cseweb.ucsd.edu/~snoeren/papers/cuckoo-atc25.pdf
  - https://www.cs.purdue.edu/homes/csjgwang/pubs/VLDB25_SELCC.pdf
  - https://www.vldb.org/pvldb/vol19/p684-zha.pdf
  - https://www.usenix.org/system/files/fast26-wei.pdf
  - https://cs.purdue.edu/homes/csjgwang/pubs/SIGMOD26_DART.pdf
  - https://www.vldb.org/pvldb/vol19/p1701-du.pdf
  - https://arxiv.org/pdf/2607.26227
  - https://arxiv.org/pdf/2606.24073
  - https://www.vldb.org/pvldb/vol19/p1499-zhao.pdf
  - https://vldb.org/cidrdb/papers/2025/p8-huang.pdf
  - https://arxiv.org/pdf/2610.09414
  - https://github.com/dmemsys/awesome-disaggregated-memory
  - https://arxiv.org/html/2507.17647v1
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ceilings: Round Trips, Bandwidth, IOPS|Three Ceilings: Round Trips, Bandwidth, IOPS]]
    - [[#Synchronizing Without a Server|Synchronizing Without a Server]]
    - [[#The Compute-Side Cache|The Compute-Side Cache]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Hash Indexes: RACE, RCuckoo, SHARD|Hash Indexes: RACE, RCuckoo, SHARD]]
    - [[#B+Trees: Sherman|B+Trees: Sherman]]
    - [[#Radix Trees: SMART and DART|Radix Trees: SMART and DART]]
    - [[#Hybrids: CHIME and DMTree|Hybrids: CHIME and DMTree]]
    - [[#Avoiding Coherence: DEX and SELCC|Avoiding Coherence: DEX and SELCC]]
    - [[#Learned Indexes and LSMs on Disaggregated Memory|Learned Indexes and LSMs on Disaggregated Memory]]
    - [[#On CXL Memory|On CXL Memory]]
    - [[#Comparing the Families|Comparing the Families]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An index on disaggregated memory lives in a memory pool whose CPU can't run your code, so every lookup, insert and lock is a sequence of one-sided reads, writes and atomics from the compute side. The whole field is about spending as few round trips, bytes and NIC operations as possible per request, and about keeping compute-side caches correct without a server to ask.*

- **Setting.** Compute servers with little memory and many cores; memory servers with lots of DRAM and one or two weak cores; a 100 to 200 Gb/s [[RDMA and Datacenter Transports|RDMA]] network between them (see [[Disaggregated Systems]]). Index logic runs on the compute side.
- **Three ceilings.** Each dependent remote access costs a 2 to 3 µs round trip; fat nodes waste link bandwidth (read amplification); small accesses hit the memory NIC's operation rate (IOPS). Sherman's B+tree saturates the 100 Gb/s link at about 4.2 million ops/s, while an adaptive radix tree is capped near the NIC's ~45 million ops/s ([SMART, §3.1.2](https://www.usenix.org/system/files/osdi23-luo.pdf)).
- **Hash indexes** (RACE 2021, RCuckoo 2025, SHARD 2025) aim for one round trip per lookup with lock-free or NIC-memory locks. **Tree indexes** go from Sherman's write-optimized B+tree (SIGMOD 2022) to SMART's radix tree (OSDI 2023), CHIME's B+tree with hashed leaves (SOSP 2024), DEX's partitioned B+tree (VLDB 2024), Deft (EuroSys 2025), and DMTree and DART (FAST and SIGMOD 2026).
- **On CXL** the cost is a 2 to 2.5x slower load, not a network round trip, so the question shifts to which tree levels live in local DRAM (SIDLE, PVLDB 2026) and how hosts in a CXL pod share an index without full hardware coherence (Pasha, MEGALON).
- **Where it is now (Dec 2026).** Still research prototypes on RDMA testbeds; the live debates are pessimistic vs optimistic synchronization (CIDER, PVLDB 2026), and whether one-sided RDMA is the right primitive at all (a 2026 paper argues two-sided RPC with caching and batching wins by up to 8.2x).

## ***The Problem***
---
*Moving an in-memory index into a memory pool removes the one thing every in-memory index assumed: a CPU next to the data that can traverse, lock and fix things up. What used to be a pointer chase in nanoseconds becomes a chain of network round trips in microseconds, and concurrency control has to be built from NIC atomics.*

[[Disaggregated Systems|Memory disaggregation]] splits servers into compute pools and memory pools so each can scale and fail on its own. For an index that means:

| What changes | Monolithic server | Disaggregated memory |
|---|---|---|
| Who runs index code | A local CPU | Only compute servers; memory servers have one or two weak cores and serve one-sided RDMA |
| Cost of following a pointer | ~0.1 µs (DRAM) | ~2 to 3 µs (one RDMA read round trip) |
| What a read fetches | A cache line | Whatever byte range you ask for, so node layout decides traffic |
| Locks | CPU atomics on local memory | RDMA compare-and-swap (CAS) over the network; "every lock and unlock costs a remote round trip" ([She et al., §3.3](https://arxiv.org/pdf/2606.24073)) |
| Caching | Hardware cache coherence | Each compute server caches privately; nobody invalidates stale copies |

Put concretely: a textbook B+tree of height 4 on remote memory needs four dependent RDMA reads per lookup (about 10 µs), and an insert needs a lock CAS, a read, a write and an unlock. Meanwhile many compute threads on many servers compete for the same nodes, and when a client crashes holding a lock, no server notices (see [[Partial Failure in Shared Memory]]).

## ***Foundations***
---
*Three hardware limits shape every design, two synchronization tools (atomics and versions) replace the server CPU, and a compute-side cache decides whether a lookup is one round trip or four.*

### Three Ceilings: Round Trips, Bandwidth, IOPS

*Latency is set by how many dependent round trips a request needs; throughput is capped by whichever runs out first, the link's bytes or the memory NIC's operations per second.*

$$
\text{Latency} \approx k \cdot \text{RTT}, \qquad
\text{Throughput} \le \min\!\left(\frac{B_{\text{link}}}{A \cdot s},\ \frac{\text{IOPS}_{\text{NIC}}}{r}\right)
$$

*In words:* $k$ is the number of dependent remote accesses; $B_{\text{link}}$ the memory server's link bandwidth; $s$ the bytes the request actually needs; $A$ the read amplification (bytes fetched divided by bytes needed); $r$ the RDMA operations per request.

*Worked example (idealized, ignoring headers and retries).* A 100 Gb/s link moves 12.5 GB/s.
- **Sherman-style B+tree**, 1 KB leaf nodes ([CACM](https://cacm.acm.org/research-highlights/designing-an-efficient-tree-index-on-disaggregated-memory)), one leaf read per cached lookup: bandwidth bound $12.5\text{ GB/s} \div 1\text{ KB} \approx 12$ M lookups/s, well under a NIC IOPS bound of ~45 M ops/s. **Bandwidth-bound.** SMART's authors model Sherman's read amplification at about 33x and measured it saturating at about 4.17 M ops/s ([SMART, Table 1, §3.1.2](https://www.usenix.org/system/files/osdi23-luo.pdf)).
- **Radix-tree leaf**, about 1.1x amplification on a small key-value pair ([SMART, Table 1](https://www.usenix.org/system/files/osdi23-luo.pdf)): the bandwidth bound is hundreds of millions per second, so the ~45 M IOPS of the NIC binds first. **IOPS-bound**, which is why SMART then spends its effort removing redundant reads and writes.
- **Latency:** with upper levels cached, a lookup is $k = 1$ (about 2.5 µs); with nothing cached and a height-4 tree, $k = 4$ (about 10 µs).

### Synchronizing Without a Server

*With no remote CPU, concurrency control is built from RDMA atomics (CAS, fetch-and-add) for locks and pointer swaps, plus versions or checksums so readers can detect a torn node.*

- **Locks via CAS.** A client writes its ID into a lock word with RDMA CAS and spins on failure. Retries waste NIC operations: under optimistic schemes, $n$ threads updating one item in lockstep need $n$ rounds and generate $n(n-1)/2$ retries, so 10 threads waste 45 ([CIDER, §2.2](https://www.vldb.org/pvldb/vol19/p1701-du.pdf)).
- **Lock-free pointer swaps.** Write a new node out of place, then CAS the parent's 8-byte pointer to it (RACE, SMART's inner nodes, DART). A crash leaves either the old or the new pointer, never half of each.
- **Versions and checksums** let a one-sided reader detect that it read a node mid-write: matching front and rear versions (Sherman) or a CRC over the row (RCuckoo), and retry if not.
- **Client failures** need lease-style locks that any other client can break (RCuckoo uses a 100 ms timeout, [§4](https://cseweb.ucsd.edu/~snoeren/papers/cuckoo-atc25.pdf)); the general recovery story is in [[Partial Failure in Shared Memory]] and [[Leases and Fencing]].

### The Compute-Side Cache

*Compute servers cache index nodes to skip round trips, but nothing keeps those copies coherent, so systems cache only what can be validated cheaply or partition data so caches never conflict.*

- **Cache inner nodes only** (Sherman, SMART): inner nodes change rarely, and a stale one is caught by checking the leaf's key range or version after the read. Every lookup still pays at least one leaf read; Sherman averaged 3.02 RDMA reads per read-only operation in DEX's measurements ([DEX, §8.2](https://arxiv.org/pdf/2405.14502)).
- **Cache leaves too** and either partition so one compute server owns each key range (DEX), or build software coherence from RDMA atomics (SELCC).
- **Cache size matters**: a compute server may have only 1 GB of local DRAM in these testbeds ([Sherman testbed](https://cacm.acm.org/research-highlights/designing-an-efficient-tree-index-on-disaggregated-memory)), which is why CHIME and DMTree count cache bytes as a first-class cost. Broader invalidation patterns are in [[Caching and Invalidation]].

## ***How We Got Here***
---
*RDMA key-value stores (2014 to 2015) still used a server CPU; once memory pools were assumed passive, hash tables came first (2020 to 2021), then a fast B+tree (2022), then a wave of radix, hybrid, learned and LSM designs (2023 to 2026), with CXL bringing a second, load-store version of the same problem.*

```mermaid
timeline
    title Indexes on disaggregated memory
    2015 : FaRM, RDMA store with server CPUs
    2019 : HotOS "far memory data structures"
    2021 : RACE hashing (ATC), one-sided only
    2022 : Sherman (SIGMOD), write-optimized B+tree
    2023 : SMART radix tree (OSDI)
         : ROLEX learned index (FAST)
         : FUSEE KV store (FAST), dLSM (ICDE)
    2024 : CHIME hybrid (SOSP), DEX (VLDB)
    2025 : Deft (EuroSys), RCuckoo (ATC)
         : SELCC coherence (VLDB), Pasha CXL pods (CIDR)
    2026 : DMTree (FAST), DART (SIGMOD)
         : CIDER (VLDB), SIDLE CXL tiering (VLDB)
```

- **Server-assisted first.** Early RDMA stores (FaRM and its peers) still had a CPU beside the memory for writes and recovery; see [[RDMA and Datacenter Transports]]. A 2026 survey groups Pilaf, FaRM and DrTM as "remote-CPU-dependent" designs not meant for memory pools with little compute ([She et al., §2.3](https://arxiv.org/pdf/2606.24073)).
- **Passive memory, hash first (2021).** RACE hashing used "one-sided RDMA verbs" only, with lock-free concurrency and an extendible resize that lets requests proceed, beating prior distributed hashing by 1.4 to 13.7x on YCSB ([Zuo et al., ATC 2021](https://www.usenix.org/conference/atc21/presentation/zuo)). FUSEE (FAST 2023) later built a fully memory-disaggregated KV store with a client-side hash index ([She et al., Table 1](https://arxiv.org/pdf/2606.24073)).
- **Ordered indexes (2022 to 2023).** Sherman made a B+tree fast for writes using NIC on-chip locks and combined commands, an order of magnitude better than prior designs on write-intensive workloads ([Wang, Lu, Shu](https://arxiv.org/abs/2112.07320v2)); it was later a CACM Research Highlight (May 2025). SMART then showed that B+tree read amplification caps throughput and switched to a radix tree.
- **Caches, coherence and hybrids (2024 to 2026).** CHIME, DEX, Deft, DMTree and DART each attack a different ceiling: cache bytes, coherence, contention, or round trips per inner node.

## ***How It Works***
---
*Hash indexes buy one-round-trip point lookups; trees pay more round trips for ordered scans. Within each family, designs differ in node layout (to cut bytes), lock placement (to cut retries) and caching (to cut round trips).*

### Hash Indexes: RACE, RCuckoo, SHARD

*A hash index can find a key in one read if the key's candidate buckets are known and close together. The hard parts are concurrent inserts and resizing without a server.*

| System | Layout and lookup | Concurrency | Reported result |
|---|---|---|---|
| **RACE** (ATC 2021) | Extendible hashing; client caches the directory; one-sided reads only | Lock-free, CAS on slots; extendible remote resize that lets requests proceed | 1.4 to 13.7x prior distributed hashing on YCSB hybrid workloads ([Zuo et al.](https://www.usenix.org/conference/atc21/presentation/zuo)) |
| **RCuckoo** (ATC 2025) | Cuckoo hashing with *dependent* hashing: the second bucket is a bounded distance from the first, so cuckoo paths stay local | Locks in a bit vector in NIC memory, taken with masked CAS; lock-free reads validated by CRC; inlined reads in one round trip | Up to 2.5x on YCSB-B and 7.1x on YCSB-A vs FUSEE, Clover and Sherman with 320 clients; inserts fall from 11.5 to 4.5 M ops/s as the table fills to 90% ([Grant and Snoeren](https://cseweb.ucsd.edu/~snoeren/papers/cuckoo-atc25.pdf)) |
| **SHARD** (PVLDB 19, 2025) | Iceberg hashing: each key maps to few buckets, most lookups touch one | "Ordered-CAS" avoids duplicate keys without extra round trips; lazy bucket-by-bucket resize; adaptive metadata sync | Up to 6.7x RACE, 3.6x SepHash, 1.8x Outback; over 15.5 M read-only requests/s ([Zha et al.](https://www.vldb.org/pvldb/vol19/p684-zha.pdf)) |

The survey of RDMA hash tables sums up the design pressure: chained hashing is worst because "the address of the next access becomes known only after the previous remote read returns" ([She et al., §3.1](https://arxiv.org/pdf/2606.24073)). Client-side filters (see [[Bloom and Range Filters]]) can skip remote lookups for absent keys entirely.

### B+Trees: Sherman

*Sherman keeps a classic B+tree but changes where locks live, how many writes an update sends, and how much of a node a write touches, all to cut round trips and retries on writes.*

From the paper and its CACM write-up ([CACM](https://cacm.acm.org/research-highlights/designing-an-efficient-tree-index-on-disaggregated-memory); [arXiv](https://arxiv.org/abs/2112.07320v2)):

- **Hierarchical on-chip lock.** Global lock tables sit in the memory NIC's on-chip memory (256 KB on ConnectX-5); a 16-bit masked CAS writes the compute server's ID, giving 131,072 locks per memory server. Each compute server also keeps a local lock table with a wait queue, so threads on the same server hand a lock to each other (up to four times in a row) instead of all spinning over the network.
- **Command combination.** A node and its lock live on the same memory server, so the write-back and the unlock go back to back on one queue pair, and RDMA's in-order delivery means the unlock needn't wait for the write's acknowledgement. A split on the same server combines three writes.
- **Two-level versions.** Leaf entries are unsorted and carry 4-bit front and rear versions, so an insert writes back one entry instead of the 1 KB node; node-level versions guard splits. Overhead is about one byte per pair.
- **Caching.** Compute servers cache the top levels; a cache hit reads the leaf directly in one RDMA read.
- **Result.** On skewed (Zipfian 0.99) write-only workloads: 24.7x the throughput and 35.8x lower p99 latency than the FG+ baseline; on read-intensive workloads, roughly equal throughput.

```mermaid
sequenceDiagram
    participant T as Thread on compute server
    participant L as Local lock table (same server)
    participant N as Memory server NIC (on-chip locks)
    participant M as Memory server DRAM
    T->>L: acquire local lock for leaf X
    T->>N: RDMA CAS lock[hash(X)] := my server ID
    N-->>T: success
    T->>M: RDMA READ leaf X (1 KB)
    M-->>T: leaf X, versions match
    Note over T: insert into a free slot, bump entry versions
    T->>M: RDMA WRITE one entry (no wait)
    T->>N: RDMA WRITE unlock (same queue pair, in order)
    T->>L: hand lock to next local waiter
```

*A Sherman insert without a split: two round trips (lock, read) plus one combined write-back and unlock.*

### Radix Trees: SMART and DART

*A radix tree's leaves hold one key each, so reads fetch almost nothing extra; the cost moves to more, smaller operations, and the designs work to remove redundant ones.*

- **SMART (OSDI 2023)** uses an adaptive radix tree. Inner nodes are lock-free: each slot packs a partial key and child pointer so one CAS changes both. Leaves are updated in place under fine-grained locks released by the same RDMA write. *Read delegation and write combining* let clients on one compute server share a single remote read or write for the same key in non-overlapping time windows. A *reverse check* (a parent pointer and node type in the header) detects stale cache entries ([Luo et al., §4](https://www.usenix.org/system/files/osdi23-luo.pdf)). Versus Sherman: up to 6.1x on YCSB A and 2.8x on YCSB C, but slower on 8-byte-value scans. Read delegation pushed it to 96 M requests/s, above the two memory NICs' ~90 M ops/s combined, because some requests never reached the network (§5.2).
- **DART (SIGMOD 2026)** adds a hash-based "Express Skip Table" that jumps to lower inner nodes, splits each inner node into 128-byte hashed buckets so a search reads one bucket, and packs metadata into an 8-byte pointer swapped by CAS for lock-free, crash-atomic updates. It reports up to 3.2x over SMART and up to 5.8x over Sherman, CHIME and DEX, with a 0.86 GB index against SMART's 17.86 GB on the same data ([Zhang et al.](https://cs.purdue.edu/homes/csjgwang/pubs/SIGMOD26_DART.pdf)).

### Hybrids: CHIME and DMTree

*B+trees scan well but read whole leaves; hashing finds one entry but can't scan. Hybrids keep a B+tree's order between leaves and use hashing or fingerprints inside them.*

- **CHIME (SOSP 2024)** combines B+tree inner nodes with *hopscotch hashing* inside leaves, so a lookup reads a small neighborhood, not the whole leaf. It needed three-level optimistic synchronization, metadata piggybacked and replicated to avoid extra reads, and hotness-aware speculative reads. It reports up to 5.1x prior range indexes at equal cache size, or the same performance with up to 8.7x less cache ([Luo et al.](https://river861.github.io/publication/2024-11-04-CHIME)).
- **DMTree (FAST 2026)** argues that private caches force each design to waste either bandwidth (Sherman, ROLEX: 16.3 to 18.8% of expected search performance) or IOPS (SMART). It keeps leaf fingerprint tables as primary copies on one compute server, cached by others (placed by consistent hashing), and puts leaf locks beside them so unlocking rides on the fingerprint write-back. It reports 3.8 to 9.7x Sherman and ROLEX on YCSB and 5.4 GB of compute memory per server against SMART's 22.5 GB ([Wei et al.](https://www.usenix.org/system/files/fast26-wei.pdf)).
- **Deft (EuroSys 2025)**, from Sherman's group, extends Sherman by segmenting nodes to cut network amplification and adds shared-exclusive latching ([as described in Cha et al., §7.3.2](https://arxiv.org/pdf/2607.26227); [ACM record](https://api.crossref.org/works/10.1145%2F3689031.3696062)).

### Avoiding Coherence: DEX and SELCC

*If compute servers could safely cache leaves, most lookups would cost zero round trips. DEX makes that safe by partitioning; SELCC by building a coherence protocol out of RDMA latches.*

- **DEX (VLDB 2024)** gives each compute server a disjoint key range (*logical partitioning*), so most leaves need no cross-server coherence or RDMA locks; repartitioning moves boundaries, not data, in about two seconds. It caches inner and leaf nodes with a sharded FIFO "cooling map" (SMART's single FIFO spent 49% of CPU cycles on admission and eviction), and pushes a traversal to the memory server as an RPC only when its estimated cost beats the RDMA reads. Result: 1.7 to 56.3x the state of the art, and 0.33 RDMA reads per read-only operation against Sherman's 3.02 ([Lu et al.](https://arxiv.org/pdf/2405.14502)). The idea is the same one behind [[Partitioning]] in shared-nothing systems, applied to cache ownership instead of data.
- **SELCC (PVLDB 18, 2025)** embeds cache ownership (an exclusive holder ID and a bitmap of sharers) in a 64-bit RDMA latch word, maps latch states to MSI cache states, and gives sequential consistency using only one-sided RDMA. A B-link tree on it beat Sherman by up to 1.76x (uniform) and 4.00x (skewed); DEX was still faster under skew because it avoids coherence altogether ([Wang, Wang, Aref](https://www.cs.purdue.edu/homes/csjgwang/pubs/VLDB25_SELCC.pdf)).

### Learned Indexes and LSMs on Disaggregated Memory

*Two other families are covered in their own notes; here is how they fit.*

- **Learned indexes.** XStore (OSDI 2020) and ROLEX (FAST 2023) cache a small model on the client that predicts where a key sits in remote memory, so a lookup goes straight to the right range; ROLEX decouples retraining so writes don't force it ([[Learned Indexes]]). DMTree's measurements put ROLEX in the same bandwidth-bound group as Sherman ([Wei et al., §2.2.1](https://www.usenix.org/system/files/fast26-wei.pdf)).
- **LSMs.** dLSM (ICDE 2023) keeps memtables on a compute node with a few GB and SSTables on a memory node, runs compaction on the memory node to avoid moving data, and reads single key-value pairs instead of blocks over RDMA ([[Disaggregated LSMs and Compaction Offload]]; [Wang et al.](https://www.cs.purdue.edu/homes/csjgwang/pubs/ICDE23_dLSM.pdf)). An LSM fits write-heavy data larger than the memory pool; the tree and hash indexes above assume the data fits in pooled DRAM.

### On CXL Memory

*CXL turns remote memory into ordinary, slower memory reached with loads and stores, so there is no round trip to save; instead the questions are which index levels to keep in fast local DRAM, and how several hosts share an index when only a small region is hardware-coherent.*

- **The cost is a slower load.** Measured on real CXL 1.1 expanders: 111 ns DRAM vs 277 ns CXL, with CXL at about 60% of DRAM bandwidth ([SIDLE, Fig. 1c](https://www.vldb.org/pvldb/vol19/p1499-zhao.pdf)); another testbed measured 115 ns vs 287 ns ([Cao et al., §5.1](https://arxiv.org/pdf/2610.09414)). See [[CXL Memory Pooling and Sharing]] and [[CXL and Memory Tiering]].
- **Tier by tree level, not by page.** SIDLE places upper tree nodes and hot root-to-leaf paths in DRAM and cold lower nodes in CXL, keeping the rule that a node in DRAM has all its ancestors in DRAM. Applied to Masstree and an ART with 50 to 150 lines of change, it beat MEMTIS page tiering by up to 71% throughput and cut p99 by up to 81% ([Zhao et al., PVLDB 19, 2026](https://www.vldb.org/pvldb/vol19/p1499-zhao.pdf)). A skiplist study found that managing index objects separately from tuples gave up to 1.59x ([Cao et al., §5.7](https://arxiv.org/pdf/2610.09414)).
- **Sharing across hosts.** A CXL pod connects a small number of hosts to shared memory, but only a region of perhaps "hundreds of MBs" may be hardware-coherent; the rest needs software coherence ([Pasha, §1](https://vldb.org/cidrdb/papers/2025/p8-huang.pdf)). Pasha keeps data in host-owned partitions and moves only shared tuples into CXL, and lists a B-tree over the shared region as future work. MEGALON (OSDI 2026) replicates the index in each host's DRAM and keeps it in sync with a [[Shared Logs|shared log]], putting only tiny lock and counter records in coherent memory; details in [[CXL Memory Pooling and Sharing]].

### Comparing the Families

*Read this as "which ceiling does each design hit first" rather than a ranking; every number comes from the authors' own testbeds.*

| Family | Point lookup | Range scan | First ceiling | Coherence approach | Examples |
|---|---|---|---|---|---|
| Hash | 1 round trip (inlined) | None | IOPS; resize cost | Lock-free or NIC-memory locks | RACE, RCuckoo, SHARD |
| B+tree | 1 RT with cached inner nodes | Good | Link bandwidth (whole-node reads) | Cache inner nodes only; NIC locks | Sherman, Deft |
| Radix tree | Several small reads | Weak on small values | NIC IOPS | Lock-free inner nodes; combining | SMART, DART |
| Hybrid | 1 RT, small read | Good | Extra metadata and lock ops | Optimistic, or locks on compute side | CHIME, DMTree |
| Partitioned tree | Often 0 RT (cached leaf) | Good | Skew across partitions | Ownership, no coherence | DEX |
| Learned | 1 RT to predicted range | Good | Bandwidth; retraining | Validate prediction, fallback | XStore, ROLEX |
| LSM | Memtable, then SSTables | Good | Compaction traffic | Single writer per tree | dLSM |
| CXL tiered tree | Local or CXL load | Good | DRAM capacity for upper levels | Hardware (single host) | SIDLE |

## ***Where It Is Now***
---
*As of December 2026, disaggregated-memory indexes are an active research area with open-source prototypes and no publicly documented production deployment; the frontier has moved from single-structure tricks to how compute servers cooperate, how they synchronize, and whether CXL changes the problem.*

- **Prototypes, not products (Dec 2026).** Every system above was evaluated on research RDMA clusters (Sherman on 8 servers with ConnectX-5 NICs; RCuckoo on a 9-node, 100 Gb/s testbed; SELCC on a 16-node CloudLab cluster). I found no public report of a production database using one of these indexes on pooled memory; production memory disaggregation is page-level caching and CXL expansion (see [[Disaggregated Systems]]).
- **2026 papers move work back to compute servers.** DMTree (FAST 2026) shares fingerprints and locks across compute servers; CIDER (PVLDB 19, 2026) argues that optimistic synchronization wastes the memory NICs on retries and switches to pessimistic locking with global write combining, improving RACE by up to 5.1x and SMART by up to 6.6x on write-intensive YCSB, with 12 to 14x lower p99 ([Du et al., §5.3](https://www.vldb.org/pvldb/vol19/p1701-du.pdf)).
- **One-sided RDMA questioned (2026).** Cha, Akella and Yu argue one-sided RDMA's "limited APIs" can't express starvation prevention, priorities or preemption, and that caching records plus batching over two-sided RDMA gives up to 8.2x the throughput and 42.9x lower p999 latency than one-sided designs on YCSB. They also note that Deft relies on extended CAS and masked fetch-and-add operations that NVIDIA deprecated in 2020, so they emulated it rather than running it ([Cha et al., §7.3.2](https://arxiv.org/pdf/2607.26227)).
- **Synchronization is its own subfield.** RDMA lock papers (ShiftLock at FAST 2025, FARLock at OSDI 2026, DecLock) now target index workloads directly ([awesome-disaggregated-memory list](https://github.com/dmemsys/awesome-disaggregated-memory)).
- **CXL work is about tiering and sharing.** Real-CXL evaluations (SIDLE, the DDR-CXL skiplist study) show 2 to 2.5x latency on a slow tier; multi-host sharing designs (Pasha, MEGALON) assume only a small hardware-coherent window, so they bring back partitioning and logs rather than one shared tree.
- **Beyond key-value.** The same pools now hold vector indexes ([SHINE](https://arxiv.org/html/2507.17647v1), an HNSW index on disaggregated memory, and CMANNS at SIGMOD 2026) and LLM [[KV Cache Serving as a Distributed Cache|KV caches]] (Beluga, on CXL, SIGMOD 2026), the last two per the [community paper list](https://github.com/dmemsys/awesome-disaggregated-memory).

## ***Trade-offs & Open Problems***
---
*Every design trades round trips against bytes against NIC operations, and every cache trades round trips against coherence. The open problems are the ones the testbeds don't stress: failures, skew, vendor-specific NIC features, and multi-tenant pools.*

| Choice | Gains | Costs |
|---|---|---|
| Fat nodes (B+tree) | Few round trips, good scans | Read amplification; bandwidth-bound |
| Thin nodes (radix) | Little wasted data | More operations; IOPS-bound; big index (SMART 17.86 GB vs DART 0.86 GB on one dataset) |
| Optimistic sync | No lock round trips when uncontended | Retries burn NIC IOPS under contention ($n(n-1)/2$) |
| Pessimistic sync | Bounded work per update | Lock round trips; lock holder crashes block others |
| Private caches | Simple, no coherence | Stale entries; at least one leaf read per op; duplicated memory |
| Partitioned ownership (DEX) | Cached leaves, no coherence | Skew and rebalancing; a compute server crash makes its range unowned |
| Software coherence (SELCC) | Shared caching with sequential consistency | Invalidation traffic: 33 to 38% throughput drop from 0% to 100% sharing |
| NIC on-chip memory and extended atomics | Fast locks (Sherman, RCuckoo) | Small (256 KB); vendor-specific; some operations deprecated |

Open problems:

- **Failures.** Most papers assume fail-stop clients and reliable memory servers; recovery of half-done splits and held locks is only partly solved ([[Partial Failure in Shared Memory]]), and memory server replication is usually out of scope (RCuckoo defers it to client-driven replication).
- **Skew and hot keys.** Combining and delegation help on one compute server; cross-server hotspots still collide on the same lock words ([[Hot Keys and Cache Stampedes]]).
- **Is one-sided the right primitive?** If memory servers get even a few cores or a SmartNIC, pushdown (DEX's offloading, Lotus's two-sided design) may win; the survey suggests hybrid access with "lightweight remote assistance" for resizing and migration ([She et al.](https://arxiv.org/pdf/2606.24073)).
- **CXL multi-host.** With a coherent window of hundreds of MB and terabytes of non-coherent memory, no published design yet shares one large mutable tree across hosts; current answers replicate or partition.
- **Isolation in shared pools.** These designs assume trusted clients; a buggy or malicious client with write access to the pool can corrupt the index for everyone (compare [[Adversarial Inputs to Data Structures]]).
- **Evaluation.** Each paper uses its own testbed and baselines (for example, DMTree doesn't evaluate DEX); a common benchmark on the same hardware is missing.

## ***Resources***
---
*Start with Sherman's CACM write-up and SMART's §3 for the cost model, then DEX for caching and partitioning, then the 2026 papers (DMTree, DART, CIDER) for where the field is.*

**Foundational designs**
- [One-sided RDMA-Conscious Extendible Hashing for Disaggregated Memory (RACE)](https://www.usenix.org/conference/atc21/presentation/zuo): Zuo, Sun, Yang, Zhang, Hua, ATC 2021.
- [Sherman: A Write-Optimized Distributed B+Tree Index on Disaggregated Memory](https://arxiv.org/abs/2112.07320v2): Wang, Lu, Shu, SIGMOD 2022. [CACM Research Highlight, May 2025](https://cacm.acm.org/research-highlights/designing-an-efficient-tree-index-on-disaggregated-memory).
- [SMART: A High-Performance Adaptive Radix Tree for Disaggregated Memory](https://www.usenix.org/system/files/osdi23-luo.pdf): Luo et al., OSDI 2023.
- [ROLEX](https://usenix.org/conference/fast23/presentation/li-pengfei): Li et al., FAST 2023.
- [dLSM: An LSM-Based Index for Memory Disaggregation](https://www.cs.purdue.edu/homes/csjgwang/pubs/ICDE23_dLSM.pdf): Wang et al., ICDE 2023.

**Caching, coherence and hybrids**
- [CHIME](https://river861.github.io/publication/2024-11-04-CHIME): Luo et al., SOSP 2024.
- [DEX: Scalable Range Indexing on Disaggregated Memory](https://arxiv.org/pdf/2405.14502): Lu, Huang, Wang, Liang, Lo, VLDB 2024.
- [Deft: A Scalable Tree Index for Disaggregated Memory](https://api.crossref.org/works/10.1145%2F3689031.3696062): Wang, Wang, Zhang, Shu, EuroSys 2025 (bibliographic record; full text not fetched).
- [SELCC: Shared-Exclusive Latch Cache Coherence over Disaggregated Memory](https://www.cs.purdue.edu/homes/csjgwang/pubs/VLDB25_SELCC.pdf): Wang, Wang, Aref, PVLDB 2025.
- [Cuckoo for Clients: Disaggregated Cuckoo Hashing (RCuckoo)](https://cseweb.ucsd.edu/~snoeren/papers/cuckoo-atc25.pdf): Grant, Snoeren, ATC 2025.
- [SHARD: A Scalable and Resize-optimized Hash Index on Disaggregated Memory](https://www.vldb.org/pvldb/vol19/p684-zha.pdf): Zha et al., PVLDB 19, 2025.

**2026 frontier**
- [DMTree](https://www.usenix.org/system/files/fast26-wei.pdf): Wei et al., FAST 2026.
- [DART: A Lock-free Two-layer Hashed ART Index for Disaggregated Memory](https://cs.purdue.edu/homes/csjgwang/pubs/SIGMOD26_DART.pdf): Zhang et al., SIGMOD 2026.
- [CIDER: Boosting Memory-Disaggregated Key-Value Stores with Pessimistic Synchronization](https://www.vldb.org/pvldb/vol19/p1701-du.pdf): Du et al., PVLDB 19, 2026.
- [Two-sided RDMA Striking Back for Disaggregated Memory Databases (Lotus)](https://arxiv.org/pdf/2607.26227): Cha, Akella, Yu, 2026.
- [Hash Table Design for RDMA: Challenges and Opportunities](https://arxiv.org/pdf/2606.24073): She et al., 2026 survey.

**CXL**
- [SIDLE: Tree-structure Aware Indexes for CXL-based Heterogeneous Memory](https://www.vldb.org/pvldb/vol19/p1499-zhao.pdf): Zhao, Dong, Wu, Chen, PVLDB 19, 2026.
- [Pasha: An Efficient, Scalable Database Architecture for CXL Pods](https://vldb.org/cidrdb/papers/2025/p8-huang.pdf): Huang et al., CIDR 2025.
- [Indexing Designs and Adaptive Data Distribution Optimization for In-Memory Databases on Hybrid DDR-CXL Memory](https://arxiv.org/pdf/2610.09414): Cao et al., 2026 manuscript.

**Lists**
- [awesome-disaggregated-memory](https://github.com/dmemsys/awesome-disaggregated-memory): community paper list kept by the SMART and CHIME authors' group.

## Related Notes
---
- [[Disaggregated Systems]] — The broader split of compute, memory and storage that puts these indexes in a passive memory pool.
- [[RDMA and Datacenter Transports]] — One-sided reads, writes and atomics, the only operations these indexes can use.
- [[CXL Memory Pooling and Sharing]] — Load-store memory pools, coherent windows and MEGALON's replicated index.
- [[CXL and Memory Tiering]] — The operating-system view of the DRAM and CXL tiers SIDLE places tree levels across.
- [[Partial Failure in Shared Memory]] — Recovering locks and half-done updates when a client dies inside the pool.
- [[Learned Indexes]] — XStore and ROLEX, client-side models that predict where a key lives.
- [[Disaggregated LSMs and Compaction Offload]] — dLSM and near-data compaction on memory nodes.
- [[LSM Trees]] — The write-optimized structure dLSM adapts.
- [[Caching and Invalidation]] — The general problem behind compute-side index caches.
- [[Partitioning]] — The idea DEX uses to give each compute server sole ownership of a key range.
- [[Leases and Fencing]] — Lease-based locks that let other clients break a crashed holder's lock.
- [[Hot Keys and Cache Stampedes]] — Skew that concentrates contention on a few lock words.
- [[Bloom and Range Filters]] — Client-side filters that skip remote lookups for absent keys.
- [[Lock-Free Data Structures and Memory Ordering]] — The single-machine lock-free techniques these designs rebuild with RDMA CAS.
- [[Secondary Indexes]] — Where indexes sit in a distributed database more generally.
