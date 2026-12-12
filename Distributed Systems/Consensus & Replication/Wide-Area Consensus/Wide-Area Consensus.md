---
tags:
  - distributed-systems
  - consensus
  - replication
  - geo-replication
  - wide-area
status: complete
sources:
  - https://etcd.io/docs/v3.6/tuning
  - https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf
  - https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf
  - https://arxiv.org/pdf/1703.08905
  - https://researchconnect.buffalo.edu/en/publications/wpaxos-wide-area-network-flexible-consensus/
  - https://par.nsf.gov/servlets/purl/10091231
  - https://ar5iv.labs.arxiv.org/html/2003.11789
  - https://docs.cloud.google.com/spanner/docs/replication
  - https://docs.cloud.google.com/spanner/docs/instance-configurations
  - https://docs.cockroachlabs.com/docs/stable/multiregion-survival-goals.md
  - https://docs.cockroachlabs.com/docs/stable/multiregion-overview.md
  - https://docs.cockroachlabs.com/docs/stable/global-tables.md
  - https://muratbuffalo.blogspot.com/2022/06/enabling-next-generation-of-multi.html
  - https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/
  - https://arxiv.org/pdf/2603.10555
  - https://blog.cloudflare.com/meerkat-introduction
  - https://arxiv.org/abs/2604.08914
  - https://arxiv.org/pdf/2606.16740
  - https://arxiv.org/pdf/2609.39715
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where a Wide-Area Commit Spends Its Time|Where a Wide-Area Commit Spends Its Time]]
    - [[#Worked Example: Five Regions, One Leader|Worked Example: Five Regions, One Leader]]
    - [[#Zones, Regions and Survival Goals|Zones, Regions and Survival Goals]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Map of the Design Space|A Map of the Design Space]]
    - [[#Placing One Leader|Placing One Leader]]
    - [[#Many Leaders: Per-Object Stealing (WPaxos)|Many Leaders: Per-Object Stealing (WPaxos)]]
    - [[#Zone Quorums That Expand on Demand (DPaxos)|Zone Quorums That Expand on Demand (DPaxos)]]
    - [[#Domain Leaders Under a Global Leader (CD-Raft)|Domain Leaders Under a Global Leader (CD-Raft)]]
    - [[#No Leader: Planet-Scale Leaderless Protocols|No Leader: Planet-Scale Leaderless Protocols]]
    - [[#Reading Locally|Reading Locally]]
    - [[#Timeouts Across Oceans|Timeouts Across Oceans]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#In Production|In Production]]
    - [[#Research in 2025 and 2026|Research in 2025 and 2026]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Across regions, consensus latency is set by geography: the round trip from the client to whoever orders the write, plus the round trip from that node to the slowest member of its quorum. Every wide-area design is a way to shorten one of those two legs, and each one pays for it in failure tolerance, leader-change cost or read freshness.*

- **The cost.** Continental US round trips are about 130 ms and US to Japan about 350 to 400 ms ([etcd tuning guide](https://etcd.io/docs/v3.6/tuning)). Across seven AWS regions, plain [[Paxos|Multi-Paxos]] commits took from 91 ms (Virginia) to 282 ms (Mumbai) in the DPaxos evaluation ([Nawab, Agrawal, El Abbadi, SIGMOD 2018](https://par.nsf.gov/servlets/purl/10091231)).
- **Three knobs.** Where the leader sits ([[#Placing One Leader|placement]]), who has to acknowledge a write ([[Flexible Quorums|quorum geometry]]), and who may answer a read without asking anyone ([[#Reading Locally|local reads]]).
- **The main families.** One well-placed leader per shard (Spanner, CockroachDB, TiDB); a leader per object that moves toward its users (WPaxos); quorums kept inside one zone and widened only when leadership changes (DPaxos); a local leader per domain under a global one (CD-Raft); and designs where any replica can drive progress ([[Leaderless Consensus|EPaxos, Atlas]], Cloudflare's QuePaxa-based Meerkat).
- **The constant price.** Surviving a whole region means a write must hear from at least one other region. No protocol avoids that hop; they only make sure it is the shortest one available.
- **Where it is now (Nov 2026):** production systems expose placement as configuration (Spanner leader regions and witness regions, CockroachDB v26.4 survival goals and GLOBAL tables, TiDB `PRIMARY_REGION`). Cloudflare announced Meerkat in July 2026, an internal global consensus service built on a leaderless protocol so that progress "is never halted due to a timeout" ([Cloudflare, Jul 2026](https://blog.cloudflare.com/meerkat-introduction)). Research in 2026 focuses on two-level Raft (CD-Raft), DAG-based crash-tolerant consensus for the WAN (Nemo-Nemo) and adaptive quorums for wide-area BFT.

## ***The Problem***
---
*A single-leader protocol tuned in one data center becomes slow, uneven and fragile when its replicas span continents. Distant clients pay an extra wide-area hop, the leader's own commits wait on far-away acknowledgements, and failure detection timeouts that work in a LAN start firing on ordinary latency.*

A [[Replication|replicated]] log built on [[Paxos]] or [[Raft]] funnels every write through one leader. In one data center the round trips are a fraction of a millisecond and nobody cares where the leader is. Spread the same five replicas over five regions and three things go wrong:

| Symptom | Why it happens | Who feels it |
|---|---|---|
| **Remote clients are slow** | A client far from the leader first pays the trip to the leader, then the leader's trip to a quorum, then the trip back | Every client outside the leader's region ([[Leaderless Consensus]]) |
| **Even local clients wait** | A majority of five replicas in five regions always includes at least two other regions, so the leader waits for the nearer of those | Everyone, including clients next to the leader |
| **Failure handling misfires** | Timeouts must be set well above the round trip. etcd advises an election timeout of "at least 10 times the round-trip time," which across the globe can mean many seconds of unavailability after a leader crash ([etcd](https://etcd.io/docs/v3.6/tuning)) | Everyone, during leader changes |
| **One leader carries all the traffic** | Every write and every strong read crosses the WAN into one region | The leader's region and its links ([[Scaling Replicated State Machines]]) |

The numbers are large. In DPaxos's seven-region AWS test, Multi-Paxos averaged 91 ms per decision in Virginia and 282 ms in Mumbai, while zone-local quorums decided in 11 to 13 ms everywhere ([Nawab et al., SIGMOD 2018](https://par.nsf.gov/servlets/purl/10091231)). Megastore, Google's first big wide-area Paxos store, reported that "most users see average write latencies of 100–400 milliseconds" ([Baker et al., CIDR 2011](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf)).

Physics sets the floor: you cannot make Tokyo closer to Virginia. What you can change is *which* round trips a request needs.

## ***Foundations***
---
*Three ideas make every wide-area design legible: a commit's latency splits into a client leg and a quorum leg, the best leader is not always where most clients are, and the failure unit you want to survive (a zone or a region) decides how far a quorum must reach.*

### Where a Wide-Area Commit Spends Its Time

---

*Ignoring disk and CPU, a leader-based commit costs the client's round trip to the leader plus the leader's round trip to the slowest node it must hear from. Each technique in this note attacks one term.*

For a client at site $c$, a leader at $L$, and a commit quorum of $q$ nodes that includes the leader:

$$
T(c) \;=\; \mathrm{RTT}(c, L) \;+\; \mathrm{RTT}_{(q-1)}(L)
$$

where $\mathrm{RTT}_{(q-1)}(L)$ is the $(q-1)$-th smallest round trip from $L$ to the other replicas.

**In plain English:** the client first reaches the leader, and the leader then waits for the fastest $q - 1$ other replicas; the slowest of those sets the commit time. A strong read served under a leader lease costs only the first term.

| Technique | Term it shrinks | Example |
|---|---|---|
| Put the leader near the clients | $\mathrm{RTT}(c, L)$ | Spanner default leader region, TiDB `PRIMARY_REGION` |
| Move the leader per object | $\mathrm{RTT}(c, L)$ for each object's users | WPaxos object stealing |
| Answer the client from a local replica | $\mathrm{RTT}(c, L)$ | CD-Raft domain leaders, leaderless fast paths |
| Make the commit quorum nearer | $\mathrm{RTT}_{(q-1)}(L)$ | [[Flexible Quorums]], WPaxos and DPaxos zone quorums, [[Weighted and Dynamic Quorums|weights]] |
| Put more replicas near the leader | $\mathrm{RTT}_{(q-1)}(L)$ | Spanner's two read-write replicas per region, TiDB `MAJORITY_IN_PRIMARY` |
| Skip the commit for reads | Both, for reads only | Leases, follower reads, GLOBAL tables |

### Worked Example: Five Regions, One Leader

---

*Choosing a leader is an optimization, and its answer is often surprising: the region with most of the traffic can be the worst place for the leader if its acknowledgements have to cross an ocean.*

Five replicas, one each in Virginia (VA), Ohio (OH), California (CA), Ireland (IE) and Tokyo (TK); majority quorum $q = 3$, so the leader waits for its two nearest peers. The round trips below are **illustrative, not measurements**, chosen to be roughly the shape of real inter-region latencies:

| RTT (ms) | VA | OH | CA | IE | TK |
|---|---|---|---|---|---|
| **VA** | – | 12 | 62 | 70 | 150 |
| **OH** | 12 | – | 50 | 80 | 140 |
| **CA** | 62 | 50 | – | 135 | 105 |
| **IE** | 70 | 80 | 135 | – | 210 |
| **TK** | 150 | 140 | 105 | 210 | – |

Commit latency $T(c)$ for a client in each region, by leader location:

| Leader | Quorum leg | VA | OH | CA | IE | TK | Mean (even traffic) | 70% Tokyo traffic |
|---|---|---|---|---|---|---|---|---|
| VA | 62 (OH, CA) | 62 | 74 | 124 | 132 | 212 | 121 | 178 |
| **OH** | 50 (VA, CA) | 62 | 50 | 100 | 130 | 190 | **106** | 159 |
| **CA** | 62 (OH, VA) | 124 | 112 | 62 | 197 | 167 | 132 | **154** |
| IE | 80 (VA, OH) | 150 | 160 | 215 | 80 | 290 | 179 | 248 |
| TK | 140 (CA, OH) | 290 | 280 | 245 | 350 | 140 | 261 | 185 |

The last column weights Tokyo at 70% and splits the other 30% evenly. Reading it: with even traffic, Ohio wins because it sits in the middle and its two nearest peers are close. With 70% of writes from Tokyo, the obvious choice, a Tokyo leader, gives 185 ms, worse than California's 154 ms, because a Tokyo leader still waits 140 ms for its second-nearest peer. Tokyo clients only get fast commits if the *quorum* also moves near Tokyo, which needs more replicas there; that is the move WPaxos, DPaxos and Meta's FlexiRaft make ([[Flexible Quorums#FlexiRaft at Meta|FlexiRaft]]). This calculation, done continuously from live latency and traffic, is what leader-management systems such as GeoLM and CD-Raft automate ([[#Placing One Leader|below]]).

### Zones, Regions and Survival Goals

---

*A quorum that stays inside one region is fast but dies with the region. Surviving a region forces every write to hear from a second region, so the real decision is which failures to pay for.*

Production systems make this an explicit setting. CockroachDB (v26.4 docs):

| Survival goal | What it survives | Layout | Write cost |
|---|---|---|---|
| `ZONE` (default) | Loss of one zone; "the database may not remain fully available if multiple zones in the same region fail" | 3 replicas by default | Local to the home region |
| `REGION` | Loss of a whole region | Needs "at least 3 database regions"; 5 replicas "spread across the 3 regions (2+2+1=5)" | Every write waits at least one round trip to the nearest other region |

Source: [CockroachDB survival goals](https://docs.cockroachlabs.com/docs/stable/multiregion-survival-goals.md).

The 2+2+1 layout is a pattern worth recognizing. With five voters split 2/2/1, any majority of three contains replicas from at least two regions, so losing any one region leaves a majority; and the leader's region holds two of the three votes it needs, so a commit waits only for the *nearest* other region. Spanner's base multi-region configurations use the same shape with a [[Witness Replicas|witness]] as the fifth vote (see [[#In Production|In Production]]). [[Zonal Isolation and Cell-Based Architecture]] explains why zones and regions are the natural failure units.

## ***How We Got Here***
---
*Wide-area consensus moved from "one Paxos group, pay the latency" to protocols that put leadership, quorums and reads where the clients are. Each step traded something: write latency for read latency, failure tolerance for locality, or simplicity for adaptivity.*

```mermaid
timeline
    title Wide-area consensus
    2008 : Mencius rotates leaders across WAN sites
    2011 : Megastore runs Paxos per entity group across datacenters
    2013 : EPaxos commits from the nearest replica
    2014 : Paxos Quorum Leases give local reads without slow writes
    2016 : Flexible Paxos decouples election and commit quorums
    2017 : WPaxos object stealing with zone-aware grids (TPDS 2020)
    2018 : DPaxos zone quorums that expand on leader change
    2020 : Atlas sizes fast quorums by f, not n
    2022 : CockroachDB GLOBAL tables and survival goals (SIGMOD)
    2025 : GeoLM performance-driven leader management (INFOCOM)
    2026 : CD-Raft two-level leaders : Cloudflare Meerkat on QuePaxa : Nemo-Nemo DAG CFT
```

- **Rotating leaders (2008).** Mencius gave each WAN site its own log slots so every site proposes locally; it runs at the speed of the slowest site ([[Leaderless Consensus#Mencius, Rotating Leaders|Mencius]]).
- **Paxos per entity group (2011).** Megastore replicated "a write-ahead log over a group of symmetric peers" across datacenters, one Paxos instance per log position. It picked the next position's leader alongside the current value so writes usually took one wide-area round, chose "the closest replica" as leader since a group's writes usually come from one region, and served most reads locally through a per-datacenter *coordinator* ([Baker et al., CIDR 2011](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf)).
- **Commit from the nearest replica (2013).** EPaxos let any replica lead a command, committing in one wide-area round trip when commands don't conflict ([[Leaderless Consensus#EPaxos|EPaxos]]).
- **Local reads without slow writes (2014).** Paxos Quorum Leases let a chosen set of replicas read locally while writes kept near-optimal latency ([Moraru, Andersen, Kaminsky, SoCC 2014](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf)).
- **Decoupled quorums (2016).** Flexible Paxos showed only election and commit quorums need to intersect, which opened the door to commit quorums inside one zone ([[Flexible Quorums]]).
- **Leadership that follows the data (2017 to 2018).** WPaxos (arXiv 2017; IEEE TPDS vol. 31, no. 1, January 2020, per [University at Buffalo](https://researchconnect.buffalo.edu/en/publications/wpaxos-wide-area-network-flexible-consensus/)) made leadership per object and movable. DPaxos (SIGMOD 2018) kept replication inside zones and expanded election quorums only when needed.
- **Planet scale (2020).** Atlas showed a leaderless protocol whose latency improves as sites are added close to clients ([Enes et al., EuroSys 2020](https://ar5iv.labs.arxiv.org/html/2003.11789)).
- **Productized placement (2022 onward).** CockroachDB's SIGMOD 2022 paper described survival goals, table localities and GLOBAL tables ([Demirbas's review](https://muratbuffalo.blogspot.com/2022/06/enabling-next-generation-of-multi.html)); Spanner and TiDB expose leader regions and placement policies.
- **Adaptive and two-level (2025 to 2026).** GeoLM (INFOCOM 2025) and CD-Raft (arXiv, March 2026) choose leader locations from live traffic and latency; Cloudflare built Meerkat on QuePaxa to avoid leader timeouts altogether.

## ***How It Works***
---
*The techniques combine more than they compete: a real deployment picks a leader placement, a quorum shape and a read strategy. This section walks through each family with its mechanism, its numbers and what it gives up.*

### A Map of the Design Space

---

*Start from the access pattern. Where the writes for a piece of data come from, and whether that changes, decides which family fits.*

```mermaid
flowchart TD
    A[Where do writes to a piece of data come from?] --> B{One region, stable?}
    B -- yes --> C[Single leader in that region<br/>2+2+1 or witness layout<br/>Spanner, CockroachDB, TiDB]
    B -- no --> D{Each object has a home<br/>that drifts over time?}
    D -- yes --> E[Per-object leaders that move<br/>WPaxos, DPaxos handoff,<br/>CockroachDB REGIONAL BY ROW]
    D -- no --> F{Conflicts rare?}
    F -- yes --> G[Leaderless fast path<br/>EPaxos, Atlas, Tempo]
    F -- no --> H[Two-level or adaptive leader<br/>CD-Raft, GeoLM]
    C --> R{Reads dominate and<br/>come from everywhere?}
    E --> R
    R -- yes --> S[Local reads<br/>quorum leases, follower reads,<br/>GLOBAL tables]
```

### Placing One Leader

---

*The simplest and most common answer: keep one leader per shard but put it, and enough voters, in the region that writes the most. Systems differ in whether placement is static configuration or chosen at run time.*

**Static placement, as configuration.**

- **Spanner.** "Within each Paxos replica set, one replica is elected to act as the leader," and "client write requests are always processed at the leader replica first"; a write commits "when a majority of voting replicas" agree ([Spanner replication docs](https://docs.cloud.google.com/spanner/docs/replication)). Each multi-region configuration names a *default leader region*, which is where writes go first ([instance configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations)).
- **TiDB.** A placement policy's `PRIMARY_REGION` places "Raft Leaders on nodes with a `region` label" matching it, and `REGIONS` places followers. `SCHEDULE = MAJORITY_IN_PRIMARY` keeps more followers in the primary region, which lowers transaction latency but gives up automatic failover if that region fails. Leader constraints are a preference, not a fence: after a failure "a new Leader will still be elected from other regions" ([TiDB placement rules, dev docs](https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/)).
- **CockroachDB.** A table's locality "configures one or more home regions at the table or row level"; `REGIONAL BY ROW` gives each row its own home, which is per-object placement chosen by the application rather than by the protocol; policies for choosing and moving such homes are in [[Locality-Aware Data Placement]] ([multi-region overview, v26.4](https://docs.cockroachlabs.com/docs/stable/multiregion-overview.md)).

**Moving the leader cheaply.** A planned move should not cost a full election. DPaxos's *leader handoff* has the current leader send one `relinquish()` message to the new one, skipping the election round; it works only while the old leader is alive, and a crash still needs a normal election ([Nawab et al.](https://par.nsf.gov/servlets/purl/10091231)). Raft's leadership transfer serves the same purpose ([[Raft]]).

**Placement chosen at run time.** GeoLM (INFOCOM 2025) is "a leader management strategy that aims to improve the performance of Raft in cross-domain environments," adapting to network and workload changes; CD-Raft's authors report it performs best when clients sit in the chosen leader's domain, but writes from other domains still pay two cross-domain round trips ([CD-Raft, arXiv 2026](https://arxiv.org/pdf/2603.10555); GeoLM described from that citation, not read directly). For BFT, AWARE and its 2026 successor Beware pick the leader and voting weights from measured latencies ([[Weighted and Dynamic Quorums]]).

### Many Leaders: Per-Object Stealing (WPaxos)

---

*WPaxos gives every object its own log and its own leader, and lets a node in another zone take an object over by running phase 1 on it. Combined with zone-aware quorums, an object accessed mostly from one zone commits within about one short WAN hop of that zone.*

WPaxos is a "multileader Paxos protocol that provides low-latency and high-throughput consensus" across WANs; each object has its own commit log and is linearizable on its own ([Ailijiang, Charapko, Demirbas, Kosar](https://arxiv.org/pdf/1703.08905)).

- **Stealing.** A node takes object $x$ by running phase 1 on a $Q_1$ quorum with a higher ballot for $x$; ballots are (counter, leader ID) pairs kept per object, so stealing one object does not disturb the others. The old leader's next phase 2 fails because some node in its $Q_2$ has seen the higher ballot. Duelling is broken by zone and node ID plus random back-off.
- **Quorums** for $Z$ zones of $l$ nodes, tolerating $f_z$ zone failures and $f_n$ node failures per zone: $Q_1$ is $f_n + 1$ nodes in each of $Z - f_z$ zones; $Q_2$ is $l - f_n$ nodes in each of $f_z + 1$ zones. The derivation is in [[Flexible Quorums#Zone-Aware Grids (WPaxos)|Flexible Quorums]].
- **Migration policy.** The leader counts where requests for each object come from; under the *majority-zone migration policy* it hands the object to a node in the zone sending the most requests, which then runs phase 1. The policy "aims to improve the locality of reference" and can delay or refuse transfers.

**Worked example.** $Z = 5$ zones of $l = 3$ nodes, $f_z = 1$, $f_n = 1$. Commits need 2 nodes in each of 2 zones (4 nodes); stealing needs 2 nodes in each of 4 zones (8 nodes). Object $x$ is led from Ohio. Tokyo clients start writing to it.

```mermaid
sequenceDiagram
    participant TKc as Tokyo client
    participant TK as Tokyo node
    participant OH as Ohio (old leader of x)
    participant Q1 as 2 nodes in each of 4 zones
    participant CA as California zone
    TKc->>OH: write x (one Pacific round trip each time)
    Note over OH: majority-zone policy sees most x requests from Tokyo
    OH->>TK: hand over x
    TK->>Q1: phase 1 for x, ballot (5, TK)
    Q1-->>TK: promises + any accepted values for x
    Note over TK: now leader of x
    TKc->>TK: write x
    TK->>CA: phase 2 to 2 Tokyo nodes + 2 nodes in nearest zone
    CA-->>TK: accepted
    TK-->>TKc: committed (local hop + one short WAN hop)
```

The steal pays a wide-area phase 1 once; afterwards each write pays only Tokyo plus its nearest zone. On five AWS regions the paper reports average latency about 15 times lower than EPaxos in some regions at about 70% locality, and at 10,000 requests/s "9 times faster average request latency and 54 times faster median latency than EPaxos" ([WPaxos](https://arxiv.org/pdf/1703.08905)). The catch is locality: an object written from everywhere gets stolen back and forth, and every steal is a wide-area phase 1 to most zones.

### Zone Quorums That Expand on Demand (DPaxos)

---

*DPaxos keeps the commit quorum inside one zone near the users and avoids WPaxos's huge election quorums by having leaders announce which commit quorum they use. A new leader only widens its election quorum when it finds such an announcement.*

DPaxos targets edge applications such as AR/VR and vehicles, where data should live "closer to users" ([Nawab, Agrawal, El Abbadi, SIGMOD 2018](https://par.nsf.gov/servlets/purl/10091231)).

- **Replication quorum:** $f_d + 1$ nodes in $f_z + 1$ zones. With $f_z = 0$ it stays inside one zone.
- **The problem it solves:** under the Flexible Paxos rule, an election quorum must intersect *every* possible replication quorum, so tiny in-zone replication quorums force elections to touch nearly every zone.
- **Expanding quorums:** leaders publish the replication quorums they intend to use (*intents*). Election quorums need only intersect each other; when a candidate's promises reveal an intent, the candidate expands its quorum to cover it. In the paper's words, "Leader Election quorums in DPaxos are smaller than traditional Paxos and expand only in the presence of conflicts," and DPaxos is "the first Paxos protocol that allows Leader Election to not intersect with all Replication quorums."
- **Variants:** *Delegate quorums* (a majority of nodes in a majority of zones) or *Leader Zone* quorums (a majority of one designated zone, which can migrate).

Results on seven AWS regions with $f_d = 1$, $f_z = 0$ and a 10 ms artificial delay inside each zone: DPaxos and Flexible Paxos decided in 11 to 13 ms everywhere versus 91 to 282 ms for Multi-Paxos, with about 23 times Multi-Paxos's throughput. Leader election from California took 11 ms when the previous leader was in the same zone and 267 ms when it was in Mumbai. The cost of $f_z = 0$ follows from the quorum rule: every commit lives only inside one zone, so if that zone goes down its recent writes cannot be reached elsewhere until it returns. The setting fits data whose users and failure domain are the same place.

### Domain Leaders Under a Global Leader (CD-Raft)

---

*CD-Raft adds a leader per domain that can answer its own clients after one cross-domain round trip, with a global leader whose position is recomputed from traffic and latency.*

In plain Raft a client in another domain pays two cross-domain round trips: to the leader, and the leader's own commit round. CD-Raft introduces a *Domain Leader* in each domain and a *Global Leader* coordinating them; with *Fast Return*, the domain leader replies to its client directly, and "CD-Raft reduces the number of cross-domain RTTs required for write operations to a single RTT." Safety requires data on at least two domains before commit, and the authors give a TLA+ specification. A second mechanism periodically moves the global leader to the domain that minimizes total latency, which is the [[#Worked Example: Five Regions, One Leader|worked example]] above done online ([Wang, Cheng, Dong, Xu, arXiv March 2026](https://arxiv.org/pdf/2603.10555)).

On Huawei Cloud across Beijing, Shanghai, Guangzhou and Guiyang, against Raft: average latency down 32.90% and p99 down 49.24% on a balanced YCSB workload, and 39.81% / 49.44% on write-only loads. Against EPaxos the average-latency gain grew from 14.07% to 57.49% as conflicts rose from 25% to 100%. These are the authors' own measurements on four domains within one country.

### No Leader: Planet-Scale Leaderless Protocols

---

*Leaderless protocols remove the client-to-leader leg entirely: the replica nearest the client proposes. They are covered in depth in their own note; here the wide-area point is that their latency improves as you add sites near clients.*

- **EPaxos and successors** commit non-conflicting commands in one wide-area round trip from the nearest replica, at the price of larger fast quorums and a heavy tail under conflict ([[Leaderless Consensus]]).
- **Atlas (EuroSys 2020)** sizes the fast quorum as $\lfloor n/2 \rfloor + f$, where $f$ is the number of site failures tolerated, so small $f$ keeps quorums near majority size even with many sites. On Google Cloud with 3 to 13 sites, client latency was "almost cut by half" going from 3 to 13 sites, and Atlas was "up to two times faster than Flexible Paxos with identical failure assumptions" ([Enes et al.](https://ar5iv.labs.arxiv.org/html/2003.11789)).
- **Clock-ordered variants** (Tiga, Domino, Accord's reorder buffer) use synchronized clocks to agree on order without a leader ([[Clock-Assisted Consensus]]).

### Reading Locally

---

*Most wide-area workloads read far more than they write, so the biggest win is often letting nearby replicas answer reads. Every local-read scheme makes writes pay to keep those replicas current, or accepts some staleness.*

The mechanics of each scheme, including Bodega's roster leases and Ditto's run-time switching, are in [[Local Reads and Read Leases]].

| Scheme | Who reads locally | What writes pay | Source |
|---|---|---|---|
| Leader lease | Only the leader's region; about 20% of reads were local in the quorum-lease paper's setup | Nothing extra | [Moraru et al., SoCC 2014](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf); [[Leases and Fencing]] |
| Megastore coordinators | Every replica (95% of reads under 10 ms) | Writes must reach every replica: more than 100 ms extra on most writes, and an unresponsive replica blocks updates | Same |
| **Paxos quorum leases** | Lease holders chosen per object by read frequency; over 80% of reads local at every site | The leader must reach every holder of a leased object before committing; 100 to 200 ms faster writes than the Megastore scheme; a failed holder stalls those writes until its lease expires (about 9 s in their setup) | Same |
| Stale / follower reads | Any nearby replica, at a slightly old timestamp | Nothing; reads are not current | [Spanner](https://docs.cloud.google.com/spanner/docs/replication): stale reads "go to the closest available read-only or read-write replica" |
| CockroachDB GLOBAL tables | Any replica, current data: reads "never leave the region" | Writes use future timestamps and a commit wait; Demirbas estimates about 500 to 600 ms with a 250 ms maximum clock offset | [CockroachDB docs](https://docs.cockroachlabs.com/docs/stable/global-tables.md); [Demirbas](https://muratbuffalo.blogspot.com/2022/06/enabling-next-generation-of-multi.html) |

GLOBAL tables are worth a closer look because they flip the usual trade. A write is stamped in the future, far enough ahead that by the time that timestamp arrives it has replicated everywhere and its locks are released; "present time is closed," so any replica can serve a current read without asking the leaseholder. The writer then commit-waits until its clock passes the timestamp, which is why the docs say a lower maximum clock offset is "especially helpful for lowering the write latency of global tables" ([multi-region overview](https://docs.cockroachlabs.com/docs/stable/multiregion-overview.md)). This ties write latency to clock quality ([[Time and Clocks]], [[Clock Synchronization]]).

### Timeouts Across Oceans

---

*Leader-based protocols detect failures with timeouts, and in the WAN the safe timeout is long. That turns every leader crash into seconds of unavailability, which is the argument for protocols that never wait on one leader.*

etcd's guidance: set the heartbeat "around round-trip time between members," and election timeouts "at least 10 times the round-trip time." It gives 130 ms as "a reasonable round-trip time for the continental United States" and 350 to 400 ms between the US and Japan, and caps the election timeout at 50 s for globally distributed clusters ([etcd tuning](https://etcd.io/docs/v3.6/tuning)). With a 400 ms round trip, a 4 s election timeout means at least 4 s without writes after a leader dies, and a too-tight timeout causes elections on ordinary latency spikes ([[Gray and Fail-Slow Failures]]).

Cloudflare's stated reason for building Meerkat on QuePaxa ([[Asynchronous Consensus]]) rather than Raft is exactly this: with Raft, writes stall until a new leader is elected and timeouts are hard to tune when latency varies, whereas QuePaxa is leaderless in the sense that any replica can drive consensus, so "all replicas can perform writes at all times, and progress is never halted due to a timeout." Decisions usually take one to three round trips, and "proposal decision latency is proportional to the latency between some majority of replicas" ([Larisch, Halley, Leite, Cloudflare, Jul 2026](https://blog.cloudflare.com/meerkat-introduction)).

## ***Where It Is Now***
---
*As of November 2026, wide-area consensus in production means a well-placed leader per shard plus configurable quorum layouts and local reads; leader-free designs are reaching industry for small control-plane state, and research is automating placement and borrowing DAG ideas from BFT.*

### In Production

---

*The big distributed databases expose wide-area consensus as placement settings rather than protocol choices. The defaults all follow the same 2+2+1 logic.*

| System | Wide-area knobs (docs read Nov 2026) |
|---|---|
| **Google Spanner** | Base multi-region configurations mostly have two read-write regions, each with two read-write replicas, plus one witness region; e.g. `nam3` puts the default leader in Northern Virginia (2 read-write), South Carolina (2 read-write) and a witness in Iowa. `asia2` has three read-write regions and no witness. Dual-region configurations (Enterprise Plus) use six replicas, three per region ([instance configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations)). |
| **CockroachDB v26.4** | `ZONE` or `REGION` survival goals; table localities `GLOBAL`, `REGIONAL BY TABLE`, `REGIONAL BY ROW`; super regions keep "all replicas (both voting and non-voting)" inside a set of regions for data domiciling; `PLACEMENT RESTRICTED` removes non-voting replicas ([overview](https://docs.cockroachlabs.com/docs/stable/multiregion-overview.md)). |
| **TiDB** | Placement policies with `PRIMARY_REGION`, `REGIONS`, `SCHEDULE` (`EVEN` or `MAJORITY_IN_PRIMARY`), `LEADER_CONSTRAINTS` and `SURVIVAL_PREFERENCES` ([dev docs](https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/)). |
| **etcd** | No geo features; operators tune heartbeat and election timeouts to the round trip ([tuning](https://etcd.io/docs/v3.6/tuning)). |
| **Meta MySQL (FlexiRaft)** | Commit quorums confined to the leader's region ([[Flexible Quorums#FlexiRaft at Meta|FlexiRaft]]). |
| **Cloudflare Meerkat** | Announced July 8, 2026; QuePaxa across Cloudflare's network; replicas placed automatically within data centers the developer allows; proofs of concept with up to 50 globally distributed replicas; "still in development" and internal-only, with no published latency figures ([Cloudflare](https://blog.cloudflare.com/meerkat-introduction)). |

### Research in 2025 and 2026

---

*Recent work automates leader and quorum placement, adds a local tier above Raft, and imports DAG-based dissemination from blockchain BFT into crash-tolerant WAN consensus.*

- **Automated leader placement.** GeoLM (INFOCOM 2025) manages Raft leaders by measured performance; CD-Raft (arXiv, March 2026) adds domain leaders and moves the global leader online ([[#Domain Leaders Under a Global Leader (CD-Raft)|above]]).
- **DAG-based crash-tolerant consensus.** Nemo-Nemo (Kerur, Tennage, Jovanovic, Malkhi, Sonnino, Zablotchi; arXiv April 2026, v3 October 2026) lets all replicas propose through a causally ordered DAG, separates dissemination from ordering so it keeps moving data "even when consensus commits are stalled," defers rather than drops late leader proposals, and commits "in just two network hops" ([arXiv 2604.08914](https://arxiv.org/abs/2604.08914)). The abstract gives no throughput numbers.
- **Adaptive wide-area BFT.** Beware (TU Delft, arXiv June 2026) hardens AWARE-style reconfiguration of leader and voting weights against Byzantine replicas that lie about latency, reporting up to 45% lower PBFT latency than prior work in emulated WAN tests ([arXiv 2606.16740](https://arxiv.org/pdf/2606.16740)). A LADC 2026 paper ran threshold, weighted, grid and committee quorums over 16 AWS regions in simulation: weighted and committee quorums were about 34% faster than threshold at $f = 2$, and a protocol with one fewer step but larger quorums (FaB Paxos) was not reliably faster, leading the authors to conclude "one step less is not always faster" ([Gnan, Kapitza, Berger](https://arxiv.org/pdf/2609.39715)). See [[Byzantine Fault Tolerance]] and [[Weighted and Dynamic Quorums]].
- **Leaderless progress in industry.** Meerkat brings QuePaxa, where any replica can drive consensus, into an industrial service aimed at control-plane state such as choosing which machine leads a replicated database ([Cloudflare](https://blog.cloudflare.com/meerkat-introduction)).

## ***Trade-offs & Open Problems***
---
*Every wide-area design buys locality with something: fewer failures survived, slower leader changes, slower writes for faster reads, or more mechanism to get wrong. The open problems are about doing this automatically and safely as traffic and networks shift.*

| Approach | Gains | Costs |
|---|---|---|
| One leader, well placed | Simple, mature, one order for everything | Remote clients pay a WAN hop; leader crash costs a long timeout |
| 2+2+1 / witness layouts | Survive a region, commit waits only for the nearest other region | One cross-region round trip on every write, always |
| Commit quorum in one zone ($f_z = 0$) | LAN-like commits | A zone outage blocks those objects; leader election must reach far |
| Per-object leaders (WPaxos) | Each object commits near its users | Steals cost wide-area phase 1; poor locality causes ping-pong |
| Expanding election quorums (DPaxos) | Small elections in the common case | Intent bookkeeping and garbage collection; more to verify |
| Two-level leaders (CD-Raft) | One cross-domain RTT for most writes | New protocol, evaluated by its authors on four domains |
| Leaderless (EPaxos, Atlas, QuePaxa) | No client-to-leader hop, no leader timeout | Bigger fast quorums, conflict-driven tails, history of subtle bugs ([[Leaderless Consensus]]) |
| Quorum leases / Megastore reads | Local, current reads | Writes wait for lease holders; a dead holder stalls writes until expiry |
| GLOBAL tables | Current reads everywhere | Writes wait out the clock offset; depends on clock discipline |

**Open problems.**

- **Placement that adapts without thrashing.** WPaxos's migration policy, GeoLM and CD-Raft all move leaders from observed traffic. Choosing how fast to react, and how to avoid ping-pong for objects with no clear home, is unsettled; the same issue arises for data placement in [[Auto-Sharding]] and in [[Locality-Aware Data Placement]], where Akkio caps each µ-shard at one move per 6 hours.
- **Trusting latency measurements.** Adaptive systems decide from measured latencies; Beware shows Byzantine nodes can poison them, and crash-tolerant systems can be misled by [[Gray and Fail-Slow Failures|gray failures]].
- **Verification.** Expanding quorums, per-object ballots and two-level leaders all add state that classic proofs don't cover; CD-Raft ships a TLA+ spec, and [[Formal Methods in Practice]] covers why that matters.
- **Heterogeneous trust and topology.** When sites differ in reliability or ownership, uniform quorums stop fitting; see [[Heterogeneous Quorum Systems]].
- **Published numbers.** Many results come from each paper's own testbed (DPaxos's artificial 10 ms zone delay, CD-Raft's four domains, simulated WANs for Beware and the LADC study), and Meerkat has published none yet.

## ***Resources***
---
*Start with WPaxos and DPaxos for protocol ideas, the Spanner and CockroachDB docs for how production systems expose placement, and Cloudflare's Meerkat post for the case against leader timeouts.*

**Papers**

- [WPaxos: Wide Area Network Flexible Consensus](https://arxiv.org/pdf/1703.08905): Ailijiang, Charapko, Demirbas, Kosar; IEEE TPDS 31(1), 2020 ([publication record](https://researchconnect.buffalo.edu/en/publications/wpaxos-wide-area-network-flexible-consensus/)). Object stealing, zone-aware grids, majority-zone migration.
- [DPaxos: Managing Data Closer to Users for Low-Latency and Mobile Applications](https://par.nsf.gov/servlets/purl/10091231): Nawab, Agrawal, El Abbadi; SIGMOD 2018. Zone quorums, expanding election quorums, leader handoff.
- [Megastore: Providing Scalable, Highly Available Storage for Interactive Services](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf): Baker et al.; CIDR 2011.
- [Paxos Quorum Leases: Fast Reads Without Sacrificing Writes](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf): Moraru, Andersen, Kaminsky; SoCC 2014.
- [State-Machine Replication for Planet-Scale Systems (Atlas)](https://ar5iv.labs.arxiv.org/html/2003.11789): Enes, Baquero, Rezende, Gotsman, Perrin, Sutra; EuroSys 2020.
- [CD-Raft: Reducing the Latency of Distributed Consensus in Cross-Domain Sites](https://arxiv.org/pdf/2603.10555): Wang, Cheng, Dong, Xu; arXiv 2026. Also cites GeoLM (INFOCOM 2025).
- [Finding Nemo-Nemo: CFT DAG-based Consensus in the WAN](https://arxiv.org/abs/2604.08914): Kerur, Tennage, Jovanovic, Malkhi, Sonnino, Zablotchi; arXiv 2026.
- [Robust and Automated Reconfiguration of Byzantine Wide-Area Replication (Beware)](https://arxiv.org/pdf/2606.16740): Chotkan, Nasrulin, Pouwelse, Decouchant; arXiv 2026.
- [Exploring Adaptive Byzantine Quorum Systems to Improve Latency in the WAN](https://arxiv.org/pdf/2609.39715): Gnan, Kapitza, Berger; LADC 2026.

**Production docs and practitioners**

- [Spanner replication](https://docs.cloud.google.com/spanner/docs/replication) and [instance configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations): replica types, leader and witness regions.
- [CockroachDB survival goals](https://docs.cockroachlabs.com/docs/stable/multiregion-survival-goals.md), [multi-region overview](https://docs.cockroachlabs.com/docs/stable/multiregion-overview.md), [GLOBAL tables](https://docs.cockroachlabs.com/docs/stable/global-tables.md) (v26.4).
- [Murat Demirbas on CockroachDB's multi-region paper (SIGMOD 2022)](https://muratbuffalo.blogspot.com/2022/06/enabling-next-generation-of-multi.html): how GLOBAL tables work and where the paper is thin.
- [TiDB Placement Rules in SQL](https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/).
- [etcd tuning guide](https://etcd.io/docs/v3.6/tuning): heartbeat and election timeouts versus round trip.
- [Introducing Meerkat, an experiment in global consensus](https://blog.cloudflare.com/meerkat-introduction): Cloudflare Research, July 2026.

## Related Notes

- [[Paxos]] and [[Raft]] — the single-leader protocols every design here modifies.
- [[Flexible Quorums]] — the quorum-intersection rule behind zone quorums; full WPaxos quorum math and FlexiRaft.
- [[Weighted and Dynamic Quorums]] — votes weighted by latency; AWARE, Cabinet, Orca.
- [[Leaderless Consensus]] — Mencius, EPaxos, Atlas, Tempo, Accord.
- [[Clock-Assisted Consensus]] — using synchronized clocks to skip ordering rounds across regions.
- [[Scaling Replicated State Machines]] — relay groups by region and the leader bottleneck.
- [[Witness Replicas]] — the cheap fifth vote in 2+2+1 layouts.
- [[Reconfiguration]] — changing membership and quorums, which leader moves depend on.
- [[Leases and Fencing]] — the lease machinery behind local reads.
- [[Zonal Isolation and Cell-Based Architecture]] — zones and regions as failure units.
- [[Distributed SQL]] — Spanner, CockroachDB and TiDB as complete systems.
- [[Byzantine Fault Tolerance]] — wide-area BFT and DAG-based protocols.
- [[Time and Clocks]] and [[Clock Synchronization]] — why GLOBAL tables' write latency tracks clock error.
- [[Locality-Aware Data Placement]] — Moving the data itself (Akkio µ-shards, auto-rehoming) toward the region that uses it, and the ping-pong limits.
- [[Heterogeneous Quorum Systems]] — when each site picks its own quorums.
- [[Asynchronous Consensus]] — how QuePaxa, the protocol under Cloudflare's Meerkat, makes progress without leader timeouts.
- [[Local Reads and Read Leases]] — How quorum leases, roster leases and follower reads work, with a 5-node worked example.
