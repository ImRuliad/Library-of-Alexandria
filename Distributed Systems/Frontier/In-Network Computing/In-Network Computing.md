---
tags:
  - distributed-systems
  - in-network-computing
  - programmable-switches
  - p4
  - caching
  - coordination
  - smartnic
  - frontier
status: complete
sources:
  - https://homes.cs.washington.edu/~drkp/papers/innetwork-hotos19.pdf
  - https://arxiv.org/pdf/1312.1719
  - https://en.wikipedia.org/wiki/P4_(programming_language)
  - https://www.cs.princeton.edu/~mfreed/docs/switchkv-nsdi16.pdf
  - https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf
  - https://arxiv.org/pdf/1802.08236
  - https://www.drkp.net/papers/nopaxos-osdi16.pdf
  - https://par.nsf.gov/servlets/purl/10184464
  - https://homes.cs.washington.edu/~drkp/papers/pegasus-osdi20.pdf
  - https://www.usenix.org/conference/osdi24/presentation/zhang-hanze
  - https://www.usenix.org/conference/nsdi25/presentation/kim
  - https://arxiv.org/html/2407.21324v3
  - https://www.usenix.org/system/files/nsdi25-ji.pdf
  - https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program
  - https://systemsapproach.substack.com/p/the-future-of-p4-one-perspective
  - https://p4.org/?p=24298
  - https://arxiv.org/html/2601.19132v1
  - https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html
  - https://conferences.sigcomm.org/sigcomm/2026/accepted/
  - https://www.comp.nus.edu.sg/~lijl/papers/turbo_sigcomm26.pdf
  - https://www.usenix.org/conference/nsdi26/technical-sessions
created: 2026-12-09
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Programmable Switch Can Do|What a Programmable Switch Can Do]]
    - [[#Why the Switch Is a Good Place|Why the Switch Is a Good Place]]
    - [[#Five Rules for Putting Work in the Network|Five Rules for Putting Work in the Network]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Common Pattern|The Common Pattern]]
    - [[#Caching Hot Keys - SwitchKV and NetCache|Caching Hot Keys - SwitchKV and NetCache]]
    - [[#Directing Instead of Storing - Pegasus|Directing Instead of Storing - Pegasus]]
    - [[#Coordination in the Switch - NetChain|Coordination in the Switch - NetChain]]
    - [[#Locks in the Switch - NetLock|Locks in the Switch - NetLock]]
    - [[#Ordering in the Switch - NOPaxos|Ordering in the Switch - NOPaxos]]
    - [[#Aggregation in the Switch|Aggregation in the Switch]]
    - [[#Transport That Survives Offloads - MTP|Transport That Survives Offloads - MTP]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*In-network computing (INC) moves a small, hot piece of a distributed system into the switch or NIC that every request already passes through. It works when the piece needs little state and simple arithmetic, and it can turn a rack-wide bottleneck into a line-rate operation.*

- **The idea.** A programmable switch ASIC parses custom headers and runs a few simple operations per packet at billions of packets per second. Give it a small job (answer reads for hot keys, stamp sequence numbers, grant locks, add up gradients) and that job runs at line rate with sub-RTT latency.
- **The landmark systems.** [NetCache](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf) (SOSP 2017) caches hot key-value items in a Tofino switch: 2+ billion queries per second for 64K items and 3.6x to 10x higher throughput under skew. [NetChain](https://arxiv.org/pdf/1802.08236) (NSDI 2018) runs chain replication across switches with 9.7 µs latency against ZooKeeper's 170 µs reads. [NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf) (OSDI 2016) lets the network order requests so replication runs within 2% of an unreplicated system's throughput. [NetLock](https://par.nsf.gov/servlets/purl/10184464) (SIGCOMM 2020) grants locks in the switch.
- **The rule of thumb.** Ports and Nelson's HotOS 2019 guidelines: *offload primitives, not applications*; keep state out of the network; preserve fate sharing ([HotOS 2019](https://homes.cs.washington.edu/~drkp/papers/innetwork-hotos19.pdf)).
- **The limits.** About 10 MB of SRAM, 10 to 20 pipeline stages, no integer multiply, small fixed-size values, write-heavy skew defeats caches, and the switch is now part of your failure model.
- **Where it is now (Dec 2026).** Intel ended investment in Tofino switches in January 2023 and open-sourced the Tofino P4 software in January 2025, so research still runs on Tofino 2 but there is no new merchant P4 switch line. The deployed form of INC is **in-network collectives** for AI training: NVIDIA SHARP today, and Ultra Ethernet 1.1 (12 Oct 2026) now specifies in-network collectives for Ethernet. Research is moving toward DPUs and SmartNICs, verification of INC programs, and LLM-specific offloads.

## ***The Problem***
---
*Some jobs in a cluster are tiny per request but huge in aggregate, and they all funnel through one server: a hot key, a lock manager, a sequencer, a reduction. Servers handle these at millions of operations per second; the switch in front of them handles billions.*

Distributed systems keep running into the same shape of bottleneck:

| Bottleneck | Why one server struggles | Vault note on the software fix |
|---|---|---|
| A few hot keys get most reads | One shard holds the key; other shards idle | [[Hot Keys and Cache Stampedes]] |
| Coordination (locks, config, leader leases) | Consensus round trips per write; ZooKeeper writes cost milliseconds | [[Coordination Services]] |
| Lock managers for transactions | Every transaction asks the same server | [[Distributed Transactions]] |
| Ordering requests for replication | The leader serializes everything | [[Paxos]], [[Clock-Assisted Consensus]] |
| Adding up gradients across GPUs | Each GPU sends about twice the data size in a ring all-reduce | [[Collective Communication]] |

Software answers each of these: caches, sharding, batching, better consensus. But every software answer adds at least one server hop, and that server tops out at millions of operations per second. NetCache's authors measured a storage rack's throughput falling to **15.6%** of its uniform-workload level at Zipf 0.99 skew, because one server was saturated while the rest waited ([NetCache](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf)).

The switch at the top of the rack already sees every one of those packets, and it processes them at terabits per second. The question INC asks: can a tiny part of the job be done there, as the packet passes?

## ***Foundations***
---
*A programmable switch is a fixed pipeline of match-action stages with a few megabytes of SRAM. Everything in INC follows from what that pipeline can and cannot do.*

### What a Programmable Switch Can Do

P4 ("Programming Protocol-Independent Packet Processors", SIGCOMM CCR 2014) is the language most of this work uses ([P4 paper](https://arxiv.org/pdf/1312.1719)). A P4 program describes three things ([Wikipedia](https://en.wikipedia.org/wiki/P4_(programming_language))):

- **A parser.** A state machine that reads the packet's bytes and pulls out headers, including your own custom headers (say, an `OP` and a `KEY` field after a UDP header).
- **Match-action tables.** Lookups on header fields; the control plane fills in the rules, and each matching rule runs an action.
- **Stateful elements.** Registers, counters and meters that persist across packets. This is where a switch can keep a cache value, a lock queue or a sequence number.

The HotOS 2019 paper lays out the constraints of the switch ASICs of that time ([Ports & Nelson](https://homes.cs.washington.edu/~drkp/papers/innetwork-hotos19.pdf)):

| Resource | Typical limit (2019 ASICs) |
|---|---|
| Pipeline | Roughly 10 to 20 match-action stages; each packet visits each stage once |
| Per-stage work | A few simple ALU operations and a small slice of memory |
| Arithmetic | Simple integer and logic ops; no integer multiplication |
| Memory | About 10 MB of on-die SRAM, nothing persistent at line rate |
| Bandwidth | Up to 12.8 Tbit/s per switch |

Two consequences shape every design below:

1. **State lives in stage-local arrays.** A value bigger than one stage's slot has to be split across stages. NetCache stores 128-byte values as eight 16-byte slices in eight stages ([NetCache](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf)).
2. **The control plane is slow.** Data-plane register writes happen per packet, but inserting a new table rule goes through the switch CPU. NetCache cites table updates at around **10K entries per second**; SwitchKV's OpenFlow switch managed about **400 rule updates per second** ([SwitchKV](https://www.cs.princeton.edu/~mfreed/docs/switchkv-nsdi16.pdf)). So designs keep *which* keys are special in the control plane and *the values* in the data plane.

### Why the Switch Is a Good Place

- **It is already on the path.** A request from client to server crosses the top-of-rack switch anyway. Answering there saves the server hop: NetCache cache hits see about 7 µs of latency, mostly client software.
- **It is fast in aggregate.** NetCache's Tofino ran at over 2 billion queries per second, where one storage server handles tens of millions ([NetCache](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf)).
- **It sees everything for its rack.** A switch can count which keys are hot, or which lock is contended, across all clients at once, without a separate monitoring service.
- **A small cache is enough.** For $n$ servers, caching the $O(n \log n)$ hottest items balances load no matter how many items exist (the Fan et al. result explained in [[Hot Keys and Cache Stampedes]]). A few thousand items fit in a switch; NetCache found that a few thousand suffice for a 128-server rack.

### Five Rules for Putting Work in the Network

Dan Ports and Jacob Nelson's HotOS 2019 paper "When Should The Network Be The Computer?" is the best short statement of the design rules ([HotOS 2019](https://homes.cs.washington.edu/~drkp/papers/innetwork-hotos19.pdf)):

| Principle (their words) | Meaning | Example |
|---|---|---|
| "Offload primitives, not applications." | Move one common-case piece; leave the rest in software | NetCache answers reads; servers still own the data |
| "Make primitives reusable." | Small primitives with standard interfaces | A network timestamp or sequence number serves consensus, transactions and debugging |
| "Preserve fate sharing." | The system must survive a switch or NIC failure, unless that device was already a single point of failure for those nodes | A ToR switch failing takes its rack down anyway |
| "Keep state out of the network." | Only soft state on devices; servers can rebuild it | NetLock's restarted switch resyncs from lock servers |
| "Minimal interference." | Don't change routing or other network functions unless you must | NetCache uses a reserved port; other switches forward it as normal traffic |

The paper also sorts candidate offloads by what dominates them. Sequencing and aggregation are *gain-dominated* (little state, big payoff) and suit switches. Caching and virtual networking are *state-dominated* (need lots of memory) and suit SmartNICs or FPGAs with DRAM better. DNN inference is *operations-dominated* and fits an FPGA at best.

## ***How We Got Here***
---
*INC went from "switches can route by key" (2016) to "switches can serve keys, order requests, grant locks and replicate state" (2016 to 2020), then narrowed to what deployed hardware supports: in-network reduction for AI.*

```mermaid
timeline
    title In-network computing, 2014 to 2026
    2014 : P4 language paper (SIGCOMM CCR)
    2016 : SwitchKV routes reads to cache nodes with OpenFlow rules
         : NOPaxos orders requests with a network sequencer
         : Mellanox SHArP reduces inside InfiniBand switches
    2017 : NetCache serves hot items from a Tofino switch
    2018 : NetChain runs chain replication in switches
    2019 : HotOS "When Should The Network Be The Computer?"
    2020 : NetLock (SIGCOMM) and Pegasus (OSDI)
    2021 : SwitchML in-network aggregation (NSDI)
    2023 : Intel ends investment in its switch line (Jan)
    2024 : FISSLOCK splits lock grants from holder lists (OSDI)
    2025 : Tofino P4 software open-sourced (Jan) : OrbitCache and MTP (NSDI)
    2026 : In-network collectives overview (Jan) : Ultra Ethernet 1.1 adds in-network collectives (Oct) : SIGCOMM papers on DPUs, INC verification and LLM aggregation
```

**Steering, not serving (2016).** SwitchKV put fast cache nodes in front of slow backends and had OpenFlow switches route each request by a key hash written into the destination MAC address. Hot keys got exact-match rules pointing at a cache node; everything else hit a wildcard rule per backend. With a 10,000-item cache it raised throughput about 7x at Zipf 0.99 on 128 emulated backends, but the switch's rule-update rate (about 200 cache updates per second on their switch) limited how fast the hot set could change ([SwitchKV](https://www.cs.princeton.edu/~mfreed/docs/switchkv-nsdi16.pdf)).

**Ordering from the network (2016).** NOPaxos asked the network for one cheap guarantee, *ordered unreliable multicast*, and showed that replication then needs no consensus round in the common case ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)). This line is covered in [[Network-Ordered Replication]] and [[Clock-Assisted Consensus]].

**Serving from the switch (2017 to 2018).** Barefoot's Tofino ran P4 programs at line rate on a merchant switch ASIC. NetCache put the cache values themselves in a Tofino switch, and a year later NetChain, from the same lead author, put a whole replicated key-value store for coordination there.

**Principles and generalizing (2019 to 2021).** The HotOS paper argued for primitives over applications. NetLock moved lock management into the switch with servers as overflow; Pegasus kept only a *directory* in the switch and left values on servers, which fixed NetCache's value-size and write problems. SwitchML did gradient aggregation on Tofino, joining the InfiniBand SHArP line covered in [[Collective Communication]].

**The hardware turn (2023 to 2025).** In January 2023 Intel said it would "end future investments in our network switching product line", while still supporting existing customers ([Tom's Hardware](https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program)); Tofino 3 development ended with it. Larry Peterson, chairing that year's P4 Workshop, wrote of Intel "cancelling development of the Tofino 3 switching chip" and argued the language matters beyond one chip and that "Tofino is just one of many interesting backend targets for P4 programs", pointing to SmartNICs and IPUs ([Systems Approach, May 2023](https://systemsapproach.substack.com/p/the-future-of-p4-one-perspective)). On 15 January 2025 Intel published the Tofino compiler backend in p4c and the rest of P4 Studio as `open-p4studio` under the p4lang organization ([P4.org](https://p4.org/?p=24298)).

## ***How It Works***
---
*Almost every INC system has the same three parts: a custom header the switch can parse, a small data-plane state machine that handles the common case at line rate, and servers plus a controller that handle everything else, including failures.*

### The Common Pattern

```mermaid
flowchart LR
    C[Client] -->|request with custom header on reserved port| S{ToR switch data plane}
    S -->|common case: answer, stamp or grant| C
    S -->|miss, write, overflow| B[(Servers)]
    B -->|reply, plus updates to switch state| S
    CP[Switch control plane] -.->|insert and evict entries, failover| S
    B -.->|hot-key reports, recovery| CP
```

- **Data plane** handles the fast path in one pass through the pipeline: a cache hit, a sequence stamp, a lock grant, a partial sum.
- **Servers** stay the source of truth. Anything the switch can't handle (big values, writes, overflow, rare keys) goes to them.
- **Control plane** (the switch CPU or a controller) decides *which* keys or locks the switch handles, at its slow update rate, and runs failover.

### Caching Hot Keys - SwitchKV and NetCache

NetCache (Jin et al., SOSP 2017) is the reference design ([paper](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf)).

**Packet format.** A reserved TCP/UDP port marks NetCache traffic; other switches just forward it. The header carries `OP` (Get, Put, Delete), `SEQ`, `KEY` (16 bytes) and `VALUE` (up to 128 bytes). Reads use UDP; writes use TCP.

**Data-plane state.**

| Structure | Size in the paper | Job |
|---|---|---|
| Lookup table | 64K entries | Key to (bitmap, index) of its value slices |
| Value arrays | 8 stages x 64K slots x 16 B, about 8 MB | The cached values |
| Per-key hit counters | One per cached key | Find cached keys that went cold |
| Count-Min sketch | 4 arrays x 64K 16-bit counters | Estimate how often uncached keys are asked for |
| Bloom filter | 3 arrays x 256K bits | Report each newly hot key once, not on every packet |

The sketch and filter are the same structures explained in [[Bloom and Range Filters]] and [[Probabilistic Sketches]].

**Coherence.** NetCache is write-through with invalidation. A `Put` to a cached key marks the switch copy invalid and goes to the server; the server writes, then pushes the new value back into the switch and blocks further writes to that key until the switch confirms. Reads never see a value older than the last acknowledged write. See [[Caching and Invalidation]] for how this compares with software caches.

**Worked example (one rack, four servers).** Key `k7` lives on server S2 and is cached in the switch.

1. Client A sends `Get k7`. The switch matches `k7`, reads its slices from stages 1 to 8, rewrites the packet as a reply and sends it back. S2 never sees it.
2. Client B sends `Put k7 = v2`. The switch marks `k7` invalid and forwards the write to S2.
3. Client A sends `Get k7` again. The entry is invalid, so the switch forwards it to S2, which answers `v2`.
4. S2 sends an update packet carrying `v2`; the switch writes the slices, marks `k7` valid and acknowledges. From here `Get k7` is served by the switch again.
5. Meanwhile, key `k9` (uncached) passes the switch 50,000 times in a second. Its Count-Min estimate crosses the threshold, the Bloom filter lets one report through, the controller compares it with the coldest cached key and swaps them.

**Results.** One 6.5 Tbps Tofino processed over 2 billion queries per second for 64K items. Throughput rose 3.6x, 6.5x and 10x over no cache at Zipf 0.9, 0.95 and 0.99. Average latency was 11 to 12 µs against 15 µs without the cache.

**Limits the paper states.** One rack only; 16-byte keys and values up to 128 bytes; and with skewed writes above a 0.2 write ratio, NetCache does no better than no cache, or worse.

**Getting past the size limit (OrbitCache, NSDI 2025).** OrbitCache keeps hot items *in packets that circulate through the switch* instead of in registers. When a request for a hot key is pending, the switch clones the circulating cache packet toward the client. That allows variable-length items up to about an MTU. On a Tofino 1 testbed it reached 3.59x the throughput of no cache and 1.95x NetCache at Zipf 0.99, though the cache must stay small (throughput saturates around 128 items), median latency is about 1 µs worse than NetCache, and it targets one rack ([NSDI 2025](https://www.usenix.org/conference/nsdi25/presentation/kim), [arXiv](https://arxiv.org/html/2407.21324v3)).

### Directing Instead of Storing - Pegasus

Pegasus (Li et al., OSDI 2020) keeps no values in the switch at all. The switch is a **coherence directory**: for each of a few hot keys it tracks which servers hold the current version, and it spreads reads across them ([Pegasus](https://homes.cs.washington.edu/~drkp/papers/pegasus-osdi20.pdf)).

- **Reads** go to one server in the key's replica set.
- **Writes** get a version number from the switch and go to one or more servers. When a reply with a newer version comes back, the replica set shrinks to that server; replies with the same version add servers back. This gives linearizability (see [[Consistency Models]]).
- **Cost.** Under 3.5% of switch SRAM, and value size doesn't matter (tested 64 B to 1 KB).

On a 16-server testbed at Zipf 1.2, Pegasus got about 10x the throughput of plain consistent hashing, and up to 11.8x NetCache on write-heavy workloads, where 10% writes cut NetCache's throughput by more than 80%. NetCache still wins on read-only extreme skew because it skips the server entirely. This is the HotOS rule in action: Pegasus keeps the state (values) out of the network and offloads only the primitive (routing by version).

### Coordination in the Switch - NetChain

NetChain (Jin et al., NSDI 2018) is a strongly consistent key-value store for [[Coordination Services]] (locks, configuration, barriers) that runs entirely in switch data planes ([NetChain](https://arxiv.org/pdf/1802.08236)).

- **Protocol.** A variant of chain replication (see [[Replication]]): writes enter at the head switch and pass down the chain; reads go to the tail; the tail's reply means committed.
- **Ordering over UDP.** The head stamps each write with an increasing sequence number, and the other switches apply a write only if its number is higher than the one they hold. Out-of-order or duplicate packets do no harm, and clients simply retry on timeout because writes are idempotent.
- **Placement.** Consistent hashing with virtual nodes puts each key range on $f+1$ switches, so $f$ switch failures are tolerated.
- **Failover.** A controller patches the failed switch's neighbors with new forwarding rules (no client changes), then copies state from a live switch to a replacement with a two-phase switch-over. This follows Vertical Paxos: a fast data plane plus a separate configuration master (see [[Reconfiguration]]).

**Worked example (chain S1 to S2 to S3, $f = 2$).**

```mermaid
sequenceDiagram
    participant C as Client
    participant S1 as Switch S1 (head)
    participant S2 as Switch S2
    participant S3 as Switch S3 (tail)
    C->>S1: write lock/a = owner7
    Note over S1: seq 41 to 42, store
    S1->>S2: write lock/a, seq 42
    Note over S2: 42 > 41, store
    S2->>S3: write lock/a, seq 42
    Note over S3: 42 > 41, store
    S3-->>C: ack (committed)
    C->>S3: read lock/a
    S3-->>C: owner7
```

If the packet from S2 to S3 is lost, the client times out and resends; S1 stamps seq 43, and S2 and S3 apply it because 43 is higher than anything they hold. The result is the same value at all three switches.

**Results.** On four Tofino switches, query latency was 9.7 µs against ZooKeeper's 170 µs for reads and 2,350 µs for writes; four servers drove 82 million queries per second, limited by the servers, against ZooKeeper's 27K writes per second. The authors call the ZooKeeper comparison "slightly unfair" because NetChain has no watches, hierarchy or ACLs, supports only per-key operations, holds small values, and assumes fail-stop switches and a reliable controller. Recovering a tail switch stopped reads and writes for that chain; spreading keys over 100 virtual groups confined the dip to 0.5% of throughput.

### Locks in the Switch - NetLock

NetLock (Yu et al., SIGCOMM 2020) splits a lock manager between the ToR switch and lock servers ([NetLock](https://par.nsf.gov/servlets/purl/10184464)). The switch holds a shared queue of 100K slots (20 bytes each, about 2 MB) for the most popular locks; servers handle the rest and absorb overflow. Locks are given switch slots in order of request rate over maximum contention, an allocation the paper proves optimal.

Each slot holds one waiting or granted request. If a lock holder keeps the lock for think time $T$, a switch with $S$ slots can grant at most

$$
\text{grants per second} \;\le\; \frac{S}{T}
$$

*In words:* every slot is busy for one hold time per grant, so the slot count divided by the hold time caps throughput. *Example:* $S = 100{,}000$ slots and $T = 20\ \mu s$ give $100{,}000 / 0.00002 = 5 \times 10^9$, about 5 billion grants per second, which is the paper's analytical bound. With $T = 100\ \mu s$ the bound drops to 1 billion. The measured numbers sit far below the bound (8.6 million requests per second with zero think time) because the paper's 12 client servers could not saturate the switch.

- **Policies in the pipeline.** A circular queue per lock gives first-come-first-served and so no starvation; one queue per pipeline stage gives roughly 10 to 20 priority levels; switch meters enforce per-tenant quotas.
- **Failures.** Locks carry lease timestamps, and the control plane clears expired ones (see [[Leases and Fencing]]). A restarted switch starts empty and resyncs with the servers before granting again: soft state, per the HotOS rules.
- **Results.** Median grant latency 8 µs (99th percentile 12 µs) on shared locks; against the DSLR lock manager on TPC-C, 14.0x to 18.4x throughput and 4.7x to 20.3x lower average latency.
- **Lock fission (FISSLOCK, OSDI 2024).** The follow-up from Shanghai Jiao Tong University splits a lock into the *grant decision*, made synchronously in the switch, and the *list of holders and waiters*, kept asynchronously on servers. Keeping only the decision in SRAM lets it support over a million locks and migrate them on demand; it reports 1.76x (TATP) and 2.28x (TPC-C) transaction throughput over NetLock ([OSDI 2024](https://www.usenix.org/conference/osdi24/presentation/zhang-hanze)). It is the same move Pegasus made for caching: less state in the switch.

### Ordering in the Switch - NOPaxos

NOPaxos (Li et al., OSDI 2016) needs only a sequence number from the network ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)). A switch (or a middlebox) stamps every request for a replica group with an increasing number, giving **ordered unreliable multicast**: all replicas that receive two messages receive them in the same order, and a gap in sequence numbers tells a replica that something was dropped.

- **Common case.** Replicas execute requests in sequence order with no coordination; a client waits for replies from a quorum including the leader.
- **Gaps.** A replica that sees a gap asks the others for the missing request; if no one has it, the leader commits a no-op in that slot.
- **Sequencer failure.** Each new sequencer gets a higher session number; order is (session, sequence), and a view change settles what the old session delivered. In the failover test, throughput was back in about 110 ms, mostly waiting for the route update.

With five replicas NOPaxos ran at 4.7x Paxos throughput and within 2% of an unreplicated server, with 111 µs latency against Paxos's 240 µs. The middlebox sequencer added 8 µs at the median; the paper expected no measurable cost from a P4 switch sequencer but couldn't test one yet. The replication side, including Speculative Paxos, Eris, Hydra's many-sequencer design and NeoBFT, is covered in [[Network-Ordered Replication]]; the clock-based successor is [[Clock-Assisted Consensus]].

### Aggregation in the Switch

Here the switch *adds* numbers as packets pass, which is the one INC idea that shipped widely. In a ring all-reduce each endpoint sends about

$$
2 \cdot \frac{p-1}{p} \cdot n \quad \text{bytes, versus } n \text{ bytes with in-network reduction}
$$

*In words:* in a ring, each of the $p$ endpoints sends its share twice (once while summing, once while spreading the result); with a switch that sums, each endpoint sends its data once and receives the result once. *Example:* $p = 8$ GPUs and $n = 1$ GB: the ring sends $2 \cdot 7/8 \cdot 1 = 1.75$ GB per GPU; the switch version sends 1 GB. Ultra Ethernet's own example is the limit case, 2 GB down to 1 GB ([Network World](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html)).

The systems (SHArP, NVLink SHARP, SwitchML) and their numbers are in [[Collective Communication]] and [[GPU Cluster Infrastructure]]; the GPU-side view is in [[Multi-GPU Communication - NVLink and NCCL]] and the training view in [[Distributed Training]].

### Transport That Survives Offloads - MTP

Offloads break transports. A switch that answers a request, drops a message on purpose, or holds it in a lock queue looks to TCP or RDMA like loss or reordering. MTP (NSDI 2025) is "the first INC-compatible transport protocol": it makes the *message* the unit of reliability, has offload points ("pathlets") acknowledge messages they are holding or processing so the sender doesn't retransmit them, and feeds back buffer occupancy for congestion control ([MTP](https://www.usenix.org/system/files/nsdi25-ji.pdf)). With NetCache as the application, an MTP client raised throughput by over 15% and kept up with offered load where a UDP client fell behind at 80%. Background on the transports it replaces is in [[RDMA and Datacenter Transports]] and his [[HOMA]] note.

## ***Where It Is Now***
---
*As of December 2026: no new merchant P4 switch silicon, deployed INC is mostly in-network reduction for AI, and research has moved to DPUs, SmartNICs, verification and LLM workloads. Caching and coordination in switches remain research results rather than common production practice.*

**Hardware.**
- Intel stopped investing in its switch line in January 2023 and open-sourced the Tofino software stack on 15 January 2025 ([P4.org](https://p4.org/?p=24298)). Tofino 2 remains the research workhorse: the SIGCOMM 2026 paper Turbo, for example, is built on Tofino2 ([Turbo](https://www.comp.nus.edu.sg/~lijl/papers/turbo_sigcomm26.pdf)).
- The programmable-device action is in DPUs and SmartNICs. SIGCOMM 2026's accepted list includes Gryphon (DPU-assisted multi-tenant gateways), Dorado (SmartNIC session tables in DDR memory), Spillway (DPU plus host vSwitching) and DistDPU (a disaggregated DPU design for AI clouds) ([SIGCOMM 2026](https://conferences.sigcomm.org/sigcomm/2026/accepted/)). NSDI 2026 has IPU-hosted sketches for microservice metrics ([NSDI 2026](https://www.usenix.org/conference/nsdi26/technical-sessions)). This matches the HotOS prediction that state-heavy offloads belong on devices with DRAM.

**In-network collectives (the deployed case).**
- **Standards.** Ultra Ethernet 1.1 (released 12 October 2026) specifies in-network collectives: an INC manager daemon groups endpoints into a communicator, each endpoint sends its data to the switch, and "the switch waits until every endpoint has contributed, then returns the results." No vendor had announced support as of the 14 October report; UEC's technical chair expects firmware and software updates on existing hardware ([Network World](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html)).
- **Honest expectations.** A January 2026 overview by authors from ETH Zürich, Microsoft, AMD, Broadcom and HPE names NVIDIA SHARP as the only existing switch-based (Core-INC) product. It models an 8 GiB all-reduce dropping from 352 ms (ring) to 151 ms, but with 20% of iteration time spent in non-overlapped communication that is only about an **11% end-to-end speedup**. It expects gradual adoption, single-switch INC first ([Hoefler et al.](https://arxiv.org/html/2601.19132v1)).
- **Research.** SIGCOMM 2026 has EPIC (abstractions for in-network collectives on Ethernet) and PReCCL (collectives with in-band telemetry) ([SIGCOMM 2026](https://conferences.sigcomm.org/sigcomm/2026/accepted/)).

**LLM serving.** Turbo (SIGCOMM 2026) has Tofino2 switches multicast the query and merge partial attention results from workers holding slices of a long KV cache, using a pairwise log-sum-exp merge with lookup-table approximations and INT8 values. On a 4-node, 8-GPU testbed it cut time per output token by up to 37% against a ring baseline; its simulated speedups are larger, and the paper's own headline figures vary with the baseline ([Turbo](https://www.comp.nus.edu.sg/~lijl/papers/turbo_sigcomm26.pdf)). The KV cache side of this is the planned [[KV Cache Serving as a Distributed Cache]].

**Correctness tooling.** SIGCOMM 2026 also accepted "Towards Efficient Verification of Distributed In-Network Computing Programs" and VeriLucid, a verification-aware data-plane language ([SIGCOMM 2026](https://conferences.sigcomm.org/sigcomm/2026/accepted/)). My reading: INC programs spread over many switches are starting to be treated as distributed protocols that need checking (see [[Formal Methods in Practice]]).

**Caching and coordination.** The line continues in papers (OrbitCache and MTP at NSDI 2025), but the sources read for this note show no public production deployment of switch-resident key-value caching or switch-resident coordination. The software defenses in [[Hot Keys and Cache Stampedes]] and [[Coordination Services]] remain the norm.

## ***Trade-offs & Open Problems***
---
*INC trades generality, capacity and a simple failure model for speed. The open questions are about hardware availability, failure handling at scale, and whether the gain survives Amdahl's law.*

| Approach | What you gain | What it costs |
|---|---|---|
| Values in switch (NetCache) | Hot reads never reach a server; billions of queries per second | Tiny fixed-size values; one rack; poor under write-heavy skew |
| Values in circulating packets (OrbitCache) | Variable-length items | Very small cache; slightly higher latency |
| Directory in switch (Pegasus) | Any value size, handles writes, little SRAM | Reads still hit a server |
| Replicated state in switches (NetChain) | Sub-10 µs strongly consistent coordination | No rich API; controller-driven recovery stalls a chain |
| Locks in switch (NetLock, FISSLOCK) | Up to 18x throughput over server lock managers | Limited priorities; switch restart empties the queue; holder lists must move to servers to scale |
| Ordering in switch (NOPaxos) | Replication near unreplicated speed | Needs switch control; not available to cloud tenants |
| Reduction in switch (SHARP, UEC INC) | Up to half the traffic for big reductions | Limited number types, per-group switch state, vendor lock-in |

Open problems:

- **No hardware to buy.** Most of the caching and coordination results are tied to Tofino, which has no successor. Whether DPUs, SmartNICs or Ultra Ethernet switches pick up these primitives is open.
- **Beyond one rack.** NetCache, OrbitCache and NetLock are ToR-scoped; spine caching and multi-switch write-back are listed as future work. Pegasus and NetChain go further but lean on a controller.
- **The switch joins the failure model.** A buggy P4 program, a silent register corruption or a controller bug now affects correctness, not only reachability. Fail-stop assumptions (NetChain) ignore the [[Gray and Fail-Slow Failures]] that hit real devices, and [[Silent Data Corruption]] applies to switch state too.
- **Numbers and determinism for AI.** Low-precision and block-scaled formats (MX), sparse reductions and bitwise reproducibility all complicate in-switch summing ([Hoefler et al.](https://arxiv.org/html/2601.19132v1)).
- **Security and multi-tenancy.** A switch that adds or caches data must be inside the trust domain, and per-tenant aggregation trees or cache slots compete for a few megabytes of SRAM. Enforcing fair shares in the pipeline (NetLock's meters) is a start; see [[Resource Fairness]] and [[Multi-Tenant Storage QoS]].
- **Transport fit.** Offloads that answer, hold or drop messages break end-to-end transport assumptions; MTP is one answer, and Ultra Ethernet will need its own.
- **Is it worth it end to end?** The collective-communication overview's 11% estimate is a useful check: a big speedup on one step shrinks once you count everything else.

## ***Resources***
---
*Start with the HotOS paper for the design rules, then NetCache for the canonical system, then the Hoefler et al. overview for where the deployed form stands.*

**Principles and hardware**
- [When Should The Network Be The Computer?](https://homes.cs.washington.edu/~drkp/papers/innetwork-hotos19.pdf): Dan R. K. Ports and Jacob Nelson, HotOS 2019. The five design rules and the device comparison.
- [P4: Programming Protocol-Independent Packet Processors](https://arxiv.org/pdf/1312.1719): Bosshart et al., SIGCOMM CCR 2014.
- [The Future of P4, Revisited](https://systemsapproach.substack.com/p/the-future-of-p4-one-perspective): Larry Peterson, May 2023, on P4 after Tofino.
- [Intel open-sources Tofino P4 software](https://p4.org/?p=24298): P4.org, January 2025.
- [Intel sunsets network switch business](https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program): Tom's Hardware, January 2023.

**Caching and load balancing**
- [Be Fast, Cheap and in Control with SwitchKV](https://www.cs.princeton.edu/~mfreed/docs/switchkv-nsdi16.pdf): Li et al., NSDI 2016.
- [NetCache: Balancing Key-Value Stores with Fast In-Network Caching](https://www.cs.yale.edu/homes/soule/pubs/sosp2017.pdf): Jin et al., SOSP 2017.
- [Pegasus: Tolerating Skewed Workloads in Distributed Storage with In-Network Coherence Directories](https://homes.cs.washington.edu/~drkp/papers/pegasus-osdi20.pdf): Li et al., OSDI 2020.
- [Pushing the Limits of In-Network Caching for Key-Value Stores (OrbitCache)](https://www.usenix.org/conference/nsdi25/presentation/kim): Gyuyeong Kim, NSDI 2025 ([arXiv](https://arxiv.org/html/2407.21324v3)).

**Coordination, locks and ordering**
- [NetChain: Scale-Free Sub-RTT Coordination](https://arxiv.org/pdf/1802.08236): Jin et al., NSDI 2018 (extended version).
- [NetLock: Fast, Centralized Lock Management Using Programmable Switches](https://par.nsf.gov/servlets/purl/10184464): Yu et al., SIGCOMM 2020.
- [Fast and Scalable In-network Lock Management Using Lock Fission (FISSLOCK)](https://www.usenix.org/conference/osdi24/presentation/zhang-hanze): Zhang et al., OSDI 2024.
- [Just Say NO to Paxos Overhead](https://www.drkp.net/papers/nopaxos-osdi16.pdf): Li et al., OSDI 2016.

**Transport, collectives and 2026**
- [MTP: Transport for In-Network Computing](https://www.usenix.org/system/files/nsdi25-ji.pdf): Ji et al., NSDI 2025.
- [In-Network Collective Operations: Game Changer or Challenge for AI Workloads?](https://arxiv.org/html/2601.19132v1): Hoefler et al., January 2026.
- [Ultra Ethernet 1.1](https://www.networkworld.com/article/4235340/ultra-ethernet-1-1-extends-the-specification-to-scale-up-networks-and-adds-programmable-congestion-control.html): Network World, October 2026.
- [Turbo: Efficiently Serving Long-Context LLMs with In-Network Aggregation](https://www.comp.nus.edu.sg/~lijl/papers/turbo_sigcomm26.pdf): Wan et al., SIGCOMM 2026.
- [SIGCOMM 2026 accepted papers](https://conferences.sigcomm.org/sigcomm/2026/accepted/) and [NSDI 2026 technical sessions](https://www.usenix.org/conference/nsdi26/technical-sessions).

## ***Related Notes***
---
*The software versions of the jobs INC offloads, and the hardware and transport notes around it.*

- [[Hot Keys and Cache Stampedes]] — The skew problem NetCache attacks, and the O(n log n) small-cache result.
- [[Caching and Invalidation]] — Write-through, invalidation and lease designs in software caches.
- [[Coordination Services]] — ZooKeeper, etcd and Chubby, the baseline NetChain compares against.
- [[Replication]] — Chain replication, which NetChain runs in switches.
- [[Paxos]] — The consensus NOPaxos avoids in the common case.
- [[Clock-Assisted Consensus]] — The successor idea: order from synchronized clocks instead of switches.
- [[Network-Ordered Replication]] — Speculative Paxos, NOPaxos, Eris, Hydra and NeoBFT in depth.
- [[Reconfiguration]] — Vertical Paxos-style configuration masters, as in NetChain's controller.
- [[Leases and Fencing]] — Lease timeouts that let NetLock recover from dead lock holders.
- [[Distributed Transactions]] — Where lock managers like NetLock sit.
- [[Consistency Models]] — Linearizability, which NetChain and Pegasus provide.
- [[Collective Communication]] — In-network reduction (SHArP, SwitchML, NVLS) and its cost models.
- [[GPU Cluster Infrastructure]] — SHARP, NVLink switches and Ultra Ethernet in AI clusters.
- [[RDMA and Datacenter Transports]] — Ultra Ethernet and the transports INC must coexist with.
- [[HOMA]] — His note on Homa, one of the transports MTP says in-network offloads break.
- [[Kernel Bypass Networking]] — The host-side way to cut per-request cost.
- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL's use of NVLink SHARP.
- [[Distributed Training]] — Why all-reduce bandwidth matters for training.
- [[Bloom and Range Filters]] — The Bloom filter in NetCache's hot-key detector.
- [[Probabilistic Sketches]] — Count-Min and heavy-hitter summaries, as used by NetCache.
- [[Multi-Tenant Storage QoS]] — Gimbal, a SmartNIC storage switch, and per-tenant fairness.
- [[Resource Fairness]] — Sharing scarce switch slots between tenants.
- [[Gray and Fail-Slow Failures]] — Failures switch designs that assume fail-stop don't model.
- [[Silent Data Corruption]] — Bad state that no one notices, now possible in switch registers.
- [[Formal Methods in Practice]] — Verifying protocols, now including distributed INC programs.
- [[Tail Latency and Hedging]] — Why cutting a server hop matters for the tail.
- [[KV Cache Serving as a Distributed Cache]] — Planned: the LLM KV cache as a cluster-wide cache, where Turbo's aggregation fits.
- [[Rate Limiting]] — Planned: token buckets and quotas in software, the job NetLock gives switch meters.
- [[Database Admission Control]] — Planned: admission and quotas in software, next to NetLock's per-tenant meters.
- [[Drive Failure Prediction]] — IAPRepair aggregates erasure-code reconstruction traffic in a Tofino switch during proactive repair.
