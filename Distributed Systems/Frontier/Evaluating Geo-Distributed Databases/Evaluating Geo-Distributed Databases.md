---
aliases:
  - Geo-Distributed Database Evaluation
  - Gaia Benchmark
  - Benchmarking Geo-Distributed Databases
tags:
  - distributed-systems
  - frontier
  - benchmarking
  - geo-distribution
  - transactions
  - cloud-cost
status: complete
sources:
  - https://arxiv.org/abs/2605.30156
  - https://arxiv.org/pdf/2605.30156
  - https://github.com/delftdata/gaia
  - https://dbdbd2025.uantwerpen.be/wp-content/uploads/2025/12/dbdbd25_07.pdf
  - https://repository.tudelft.nl/record/uuid:d65e7c0b-45eb-4304-bd9b-619e98d57360
  - https://www.tpc.org/TPC_Documents_Current_Versions/pdf/tpc-c_v5.11.0.pdf
  - https://www.vldb.org/pvldb/vol10/p553-harding.pdf
  - https://emptysqua.re/blog/review-detock/
  - https://www.usenix.org/conference/nsdi20/presentation/uta
  - https://t1mm3.github.io/assets/papers/dbtest18.pdf
  - https://aws.amazon.com/blogs/architecture/exploring-data-transfer-costs-for-aws-managed-databases
  - https://aws.amazon.com/message/101925
  - https://arxiv.org/pdf/2602.21566
  - https://arxiv.org/pdf/2511.22444
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where a Transaction's Data Lives, LSH, FSH and MH|Where a Transaction's Data Lives, LSH, FSH and MH]]
    - [[#Worked Example, The Mix Decides the Latency|Worked Example, The Mix Decides the Latency]]
    - [[#What the Cloud Charges For|What the Cloud Charges For]]
    - [[#Real Regions vs Emulated Delay|Real Regions vs Emulated Delay]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Gaia's Setup|Gaia's Setup]]
    - [[#The Eight Dimensions|The Eight Dimensions]]
    - [[#Cost per Transaction|Cost per Transaction]]
    - [[#Worked Example, When Bytes Outweigh Machines|Worked Example, When Bytes Outweigh Machines]]
    - [[#What Gaia Found|What Gaia Found]]
    - [[#A Checklist for Reading a Geo-Distributed Evaluation|A Checklist for Reading a Geo-Distributed Evaluation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most published results for geo-distributed transactional databases come from tidy setups: stable networks, workloads where almost nothing crosses regions, no failures and no bill. Gaia (TU Delft, KTH and Ververica, 2026) re-ran five systems with those missing dimensions added, and many of the published wins shrank or vanished.*

- **The gap:** evaluations of geo-distributed OLTP systems mostly measure throughput, scalability and skew. Almost none vary network instability, failures, VM types or data and client locality, and none of the 17 prior papers Gaia surveyed reports monetary cost ([Mraz et al., 2026](https://arxiv.org/pdf/2605.30156)).
- **The benchmarks hide the hard case:** TPC-C picks a remote supplying warehouse for 1% of order lines and a remote customer for 15% of Payments ([TPC-C 5.11, Clauses 2.4.1.5 and 2.5.1.2](https://www.tpc.org/TPC_Documents_Current_Versions/pdf/tpc-c_v5.11.0.pdf)). Measured over 2 million transactions, Gaia found only 0.44% were "foreign single-home", transactions whose data all lives in one region other than the client's ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).
- **What Gaia found:** SLOG and Detock broke at about 150 ms average cross-region delay on TPC-C, losing about 90% of throughput; at 2% packet loss Calvin, SLOG and Detock lost 35–60% of throughput; cross-region data transfer dominated the bill for the four research prototypes; and only CockroachDB survived node and region failures without a manual restart ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).
- **The lesson:** a protocol's speed-up means little until it is measured with fault tolerance on the critical path, under realistic delay and loss, with a cost per transaction next to the throughput. Gaia's authors argue for optimizing performance, fault tolerance and cost together rather than any one alone.
- **Where it is now (Dec 2026):** Gaia is an arXiv preprint (May 28, 2026) with MIT-licensed code; we found no peer-reviewed venue yet. New protocol papers in 2026 still often emulate wide-area delay with `tc`/`netem` on a LAN (Minerva, SIGMOD 2026).

## ***The Problem***
---
*A geo-distributed database is sold on two promises, low latency for users near their data and survival when a region fails. The usual evaluation tests neither promise under the conditions that make them hard.*

Systems such as [[Deterministic Transactions|Calvin, SLOG and Detock]], [[Leaderless Consensus#Leaderless Transactions, Janus and Accord|Janus]] and [[Distributed SQL|CockroachDB]] all claim to make transactions across regions cheaper. Their papers back those claims with experiments, but the experiments tend to share blind spots. Gaia's survey of 17 papers (Calvin, SLOG, Detock, Caerus, Aria, CockroachDB, Spanner, Aurora, TAPIR, Janus, Mako, MaaT, EC, Q-Store, Deneva, CockroachDB multi-region and one sensitivity study) checked eight dimensions and found ([Mraz et al., Table I](https://arxiv.org/pdf/2605.30156)):

| Dimension | Papers that covered it (of 17) | Why it matters |
| --- | --- | --- |
| Scalability | all 17 | The one thing everyone measures |
| Access skew | 8 to 10 | Hot keys cause aborts and lock waits |
| Access patterns (locality) | 8 | Decides how many transactions cross regions |
| Fault tolerance | 4 (CockroachDB, TAPIR, Mako, MaaT) | Replication and recovery add critical-path work |
| Network conditions | 3 (Detock, Deneva, sensitivity study) | Real wide-area links jitter and drop packets |
| Resource allocation (VM types) | 1 (Aurora) | A bigger VM can lower or raise cost per transaction |
| Data transfers | 0 | Cross-region bytes are what the cloud bills |
| Monetary cost | 0 | "monetary costs are not considered at all" |

The skew count is a range because two cells of the table were unreadable in the copy we read.

Three consequences follow:

1. **Workloads under-represent the expensive case.** If 95% of transactions stay in the client's region, a protocol that is slow for the other 5% still looks fast.
2. **Prototypes skip work production systems must do.** Gaia's authors write that "the academic research prototypes evaluated here lack support for comparable fault-tolerance guarantees" and that fault tolerance adds "measurable critical-path overhead that is often overlooked in prior evaluations" ([Mraz et al.](https://arxiv.org/pdf/2605.30156)). Comparing such a prototype with a production database is the "apples vs oranges" pitfall that Raasveldt et al. warned about for database benchmarks in general ([DBTest 2018](https://t1mm3.github.io/assets/papers/dbtest18.pdf)).
3. **No one reports the bill.** In the cloud, bytes crossing regions are charged and bytes inside a region mostly are not, so a protocol that trades round trips for extra replication traffic can look better on latency and worse on cost.

## ***Foundations***
---
*Three ideas carry the rest of the note: classifying a transaction by where its data lives relative to its client, knowing what a cloud bill counts, and knowing what an emulated network leaves out.*

### Where a Transaction's Data Lives, LSH, FSH and MH

*Gaia borrows SLOG's idea of a "home" region for each item and classifies every transaction by how many home regions it touches and whether its client is in one of them.*

Each data item has a **home region** holding its primary copy (see [[Locality-Aware Data Placement]]). For a transaction $t$, let $R(t)$ be the set of home regions of the items it touches and $O(t)$ the region where it was submitted. Gaia defines ([Mraz et al.](https://arxiv.org/pdf/2605.30156)):

$$
\text{LSH: } |R(t)| = 1 \wedge O(t) \in R(t) \qquad
\text{FSH: } |R(t)| = 1 \wedge O(t) \notin R(t) \qquad
\text{MH: } |R(t)| \ge 2
$$

*In plain English:* a **local single-home** (LSH) transaction touches data homed only in the client's own region and needs no cross-region round trip. A **foreign single-home** (FSH) transaction touches data homed in one other region and needs at least one round trip there. A **multi-home** (MH) transaction touches data homed in two or more regions and needs at least one round trip, often more to resolve conflicts.

This is a separate axis from **single-partition vs multi-partition** (SP vs MP), which asks how many shards a transaction touches regardless of region. A transaction can be multi-partition yet LSH if all its shards are homed locally.

```mermaid
flowchart TD
    T["Transaction t submitted in region O(t)"] --> Q1{"How many home regions<br/>does t touch? |R(t)|"}
    Q1 -->|"2 or more"| MH["MH: multi-home<br/>≥ 1 cross-region round trip,<br/>often more for conflicts"]
    Q1 -->|"exactly 1"| Q2{"Is that region O(t)?"}
    Q2 -->|"yes"| LSH["LSH: local single-home<br/>no cross-region round trip"]
    Q2 -->|"no"| FSH["FSH: foreign single-home<br/>≥ 1 cross-region round trip"]
```

**Three-region illustration.** Accounts for Alice are homed in us-west, Bob in eu-west, Chen in ap-northeast. A client in us-west running `transfer(Alice → Alice-savings)` is LSH; the same client running `read(Bob)` is FSH; `transfer(Alice → Bob)` is MH.

### Worked Example, The Mix Decides the Latency

*The same system can look fast or slow depending only on the share of FSH and MH transactions in the benchmark.*

The expected latency of a workload is a weighted average over the three classes:

$$
E[L] = p_{\text{LSH}} \, L_{\text{LSH}} + p_{\text{FSH}} \, L_{\text{FSH}} + p_{\text{MH}} \, L_{\text{MH}}
$$

*In plain English:* multiply each class's typical latency by how often it occurs and add them up.

Take illustrative latencies of 10 ms (LSH), 120 ms (FSH, roughly one round trip at Gaia's 111 ms average cross-region delay) and 250 ms (MH). Gaia measured TPC-C's default mix and built a more geo-distributed variant ([Mraz et al.](https://arxiv.org/pdf/2605.30156)):

| Mix | $p_{\text{LSH}}$ | $p_{\text{FSH}}$ | $p_{\text{MH}}$ | $E[L]$ |
| --- | --- | --- | --- | --- |
| TPC-C default (measured over 2M txns) | 95.36% | 0.44% | 4.21% | 9.5 + 0.5 + 10.5 ≈ **21 ms** |
| Gaia's 88% geo-distributed TPC-C | 12% | 44% | 44% | 1.2 + 52.8 + 110 = **164 ms** |

The latencies are made up for the example; the mixes are Gaia's. The point is that the benchmark's mix, not the protocol, can move the average by 8×. A protocol optimized for LSH (SLOG, Detock) shines on the first row; a protocol whose cost doesn't depend on homes (Calvin, Janus) looks relatively better on the second.

### What the Cloud Charges For

*Clouds bill compute by the hour and network by the byte, and the network bill depends on which boundary the byte crosses.*

From AWS's own guide to database data-transfer costs (US East prices, Nov 2021) ([AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exploring-data-transfer-costs-for-aws-managed-databases)):

| Path | Price |
| --- | --- |
| Inside one Availability Zone (EC2 to database, same VPC) | free |
| Across Availability Zones in one region | $0.01/GB in and $0.01/GB out (service-dependent) |
| Across regions (replicas, snapshot copies, DynamoDB global tables) | $0.02/GB out |

Gaia uses a range of 1–9¢/GB for inter-region transfer, depending on the region pair, and treats intra-region traffic as free ([Mraz et al.](https://arxiv.org/pdf/2605.30156)). Because only egress is billed, a protocol that ships every transaction's input to every region (full replication, as in Calvin and Janus) pays per byte per extra region.

### Real Regions vs Emulated Delay

*Emulating a wide-area network on one LAN is cheap and repeatable, but it only adds the impairments you tell it to add.*

Linux `tc`/`netem` can delay, jitter and drop packets between machines in one datacenter. That makes experiments reproducible and cheap, and Gaia itself uses it for its delay, jitter and loss sweeps. What emulation leaves out is everything you did not model: real per-pair latency asymmetry, bandwidth limits, egress cost, and the variability of shared cloud networks. Uta et al. moved over 9 petabytes across commercial and research clouds and found that network performance varies enough to make big-data experiments hard to reproduce, that provider QoS mechanisms can make it worse, and that systems papers often ignore this ([NSDI 2020](https://www.usenix.org/conference/nsdi20/presentation/uta)). An evaluation that runs only on emulated delay therefore tests the protocol, not the deployment.

## ***How We Got Here***
---
*Benchmarks built for one machine room were stretched to cover continents, and evaluation practice lagged behind the systems.*

```mermaid
timeline
    title Evaluating geo-distributed transactions
    2010 : TPC-C v5.11 keeps 1% remote order lines and 15% remote payments
    2012 : Calvin, deterministic ordering with a sequencer
    2017 : Deneva compares six concurrency-control protocols in one EC2 region
    2018 : DBTest paper lists common benchmarking pitfalls
    2019 : SLOG adds home regions and single-home fast paths
    2020 : NSDI study shows cloud network variability hurts reproducibility
    2023 : Detock removes SLOG's global ordering for multi-home transactions
    2025 : TU Delft PPS thesis (Jun), DBDBD extended abstract (Dec)
    2026 : Gaia preprint (May), Minerva at SIGMOD (Jun) still uses netem on a LAN
```

**Single-datacenter roots.** TPC-C models a wholesale supplier whose warehouses are the unit of distribution; its remote fractions (1% of order lines, 15% of Payments) were set for a single system, and its metrics are tpmC plus price per tpmC ([TPC-C 5.11, Clause 0.1](https://www.tpc.org/TPC_Documents_Current_Versions/pdf/tpc-c_v5.11.0.pdf)). TPC did think about cost, in other words, but as hardware and licence price, not per-byte cloud egress.

**Deneva (VLDB 2017).** Harding, Van Aken, Pavlo and Stonebraker compared six concurrency-control protocols (two 2PL variants, timestamp ordering, MVCC, OCC and Calvin) on m4.2xlarge EC2 instances in US East, with about 1 ms round trips. To study latency they ran two servers on one machine and buffered each server-to-server message in software for 0.1–10 ms. Throughput fell sharply beyond about 1 ms, mainly because [[Distributed Transactions|two-phase commit]] holds locks longer; Calvin was unaffected because its YCSB transactions skip 2PC. Their conclusion was that WAN deployments "will remain expensive" for commit protocols ([Harding et al.](https://www.vldb.org/pvldb/vol10/p553-harding.pdf)). That study topped out at 10 ms, an order of magnitude below cross-continent delays.

**The deterministic line.** Calvin, SLOG and Detock (see [[Deterministic Transactions]] and [[Interactive Transactions in Deterministic Databases]]) each pushed geo-distributed throughput higher. Detock's evaluation varied skew, network latency, the multi-home ratio and the multi-partition ratio, and reimplemented Calvin, SLOG and Janus in its own codebase for fairness; reviewer A. Jesse Jiryu Davis praised the honesty but noted the paper can only claim better trade-offs in realistic scenarios, not a universally best protocol ([Davis, May 2024](https://emptysqua.re/blog/review-detock/)). Gaia is built on that same Detock codebase ([Gaia repo](https://github.com/delftdata/gaia)).

**General benchmarking hygiene.** Raasveldt, Holanda, Gubner and Mühleisen catalogued pitfalls such as non-reproducible setups, untuned baselines, comparing systems with different functionality, cold vs hot runs and unchecked correctness, and proposed a checklist ([DBTest 2018](https://t1mm3.github.io/assets/papers/dbtest18.pdf)).

**The TU Delft line.** A June 2025 bachelor's thesis supervised by Katsifodimos and Mráz argued that TPC-C and YCSB+T reveal little about wide-area coordination cost and proposed a configurable Product-Parts-Supplier benchmark, run against Calvin, SLOG, Detock and Janus with varied load, contention, regional bias, latency and loss ([Mihai, 2025](https://repository.tudelft.nl/record/uuid:d65e7c0b-45eb-4304-bd9b-619e98d57360)). An extended abstract titled *The Missing Dimensions in Geo-Distributed Database Evaluation* appeared on the DBDBD 2025 site in December 2025, already naming transfer cost as the dominant cloud expense ([extended abstract](https://dbdbd2025.uantwerpen.be/wp-content/uploads/2025/12/dbdbd25_07.pdf)), and the full Gaia paper followed on arXiv on May 28, 2026 ([arXiv 2605.30156](https://arxiv.org/abs/2605.30156)).

## ***How It Works***
---
*Gaia is a harness, not a database: it deploys existing systems across real cloud regions, sweeps the dimensions the survey found missing, and reports cost per transaction next to throughput and latency.*

### Gaia's Setup

*Everything below comes from the paper's evaluation section ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).*

| Item | Setting |
| --- | --- |
| Systems | Calvin, SLOG, Detock, Janus (shared Detock codebase) and CockroachDB; versions not stated |
| Replication | Calvin and Janus fully replicate; SLOG and Detock keep data in a primary region; CockroachDB uses multi-region replication |
| Regions | 8 AWS regions on 3 continents: us-west-1/2, us-east-1/2, eu-west-1/2, ap-northeast-1/2 |
| Machines | r5.4xlarge (16 vCPU, 128 GB, up to 10 Gb/s), $1.008–1.216/h; 4 servers per region (32 total) plus 1 client VM per region |
| Default network | average cross-region latency 111 ms, from measured RTTs |
| Delay, jitter and loss sweeps | all VMs in one region, impairments injected with NetEm; jitter set to 10% of the mean delay |
| Transfer accounting | egress bytes measured with an adjusted iftop |
| YCSB default | 50% LSH, 25% FSH, 25% MH, uniform keys ($\theta = 0$), 50% multi-partition; each txn touches 2 hot and 8 cold keys |
| TPC-C | 1,200 warehouses, 1% remote items; remote-warehouse probability raised to reach 88% geo-distributed (44% FSH + 44% MH) |
| Load | input rate swept up to 200k txn/s (YCSB) and 60k txn/s (TPC-C); data in memory |

Gaia also varies where servers sit. With the default uniform placement each of the four region groups gets 25% of the servers; skewed settings put up to 62.5% in US West ("usw++") or split 50/50 between US West and EU West ("usw++ eu++").

### The Eight Dimensions

*Each dimension is one knob the harness turns while holding the others at their defaults.*

| Dimension | What Gaia varies | Question it answers |
| --- | --- | --- |
| Scalability | input rate | Where does p99 latency blow up? |
| Access patterns | LSH 0–100%, FSH 0–50%, MH 0–50% (YCSB); remote warehouse share (TPC-C) | How does the protocol cope as more work crosses regions? |
| Access skew | Zipfian $\theta$ 0 to 1; limited TPC-C item and customer pools | Does contention cause aborts or stalls? |
| Network | delay 0 to over 600 ms with 10% jitter; loss 0–10% | Where is the breaking point? |
| Fault tolerance | one node of 32, or a whole region, killed after ~15 s warm-up, restarted ~30 s later | Does it keep serving, and does it come back by itself? |
| Resource allocation | VM families (r5 vs m5) and sizes | Does a bigger box lower cost per transaction? |
| Data transfers | egress bytes per transaction | How much does the protocol ship between regions? |
| Monetary cost | dollars per 10,000 transactions | What does a transaction cost to run? |

The public repository lists YCSB, TPC-C, PPS, SmallBank, MovR and DeathStar (Hotels and Movie) as workloads and carries tracing tools for CockroachDB and Spanner ([Gaia repo](https://github.com/delftdata/gaia)).

### Cost per Transaction

*Gaia turns a deployment into one number: total spend divided by work done.*

$$
C = \frac{n_s c_s + n_b c_b + n_d c_d}{t}
$$

*In plain English:* add up VM rental ($n_s$ servers at $c_s$ each), inter-region bytes ($n_b$ at $c_b$ per byte) and durable backup storage ($n_d$ at $c_d$), then divide by the transactions completed in that time ($t$). Intra-region traffic counts as free, and VMs are on-demand and always on, so the VM term is fixed per hour and only throughput can shrink its share ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).

### Worked Example, When Bytes Outweigh Machines

*An illustrative calculation, with our numbers, showing why the transfer term can dominate and why throughput loss makes everything dearer.*

A 4-region cluster runs 16 VMs at $1.10/h, so $n_s c_s = \$17.60$ per hour. At 20,000 txn/s it completes 72 million transactions an hour, or 7,200 blocks of 10,000.

- **VM cost per 10k transactions:** $17.60 / 7{,}200 ≈ \$0.0024$, about **0.24¢**.
- **Transfer, lean protocol (4 KB per txn crosses regions):** 10,000 × 4 KB = 0.04 GB; at $0.02/GB that is $0.0008, about **0.08¢**. Machines dominate.
- **Transfer, full replication to 3 other regions plus protocol messages (40 KB per txn):** 0.4 GB → **0.8¢** at $0.02/GB, or **3.6¢** at $0.09/GB. Bytes now cost 3 to 15 times the machines.
- **Same cluster under heavy delay, throughput halves to 10,000 txn/s:** the VM term doubles to about **0.49¢** per 10k while the bytes per transaction stay the same, so cost per transaction rises even though nothing got more expensive per hour.

That last line is the effect Gaia saw at high latency, where cost per transaction "rose sharply" as throughput fell. For scale, Gaia measured about 1.5¢ (Janus, Calvin) to 2.5¢ (SLOG, Detock, CockroachDB) per 10k YCSB transactions at stabilized maximum throughput, and about 1.6¢ for the four prototypes versus about 20¢ for CockroachDB on TPC-C ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).

### What Gaia Found

*Results by dimension, as reported; the authors stress they are exposing evaluation gaps, not ranking systems ([Mraz et al.](https://arxiv.org/pdf/2605.30156)).*

**Network delay.**
- Janus was almost unaffected from 0 to 111 ms average delay, then degraded linearly.
- SLOG and Detock hit a breaking point around 150 ms on TPC-C: about 90% of throughput lost and latency up roughly tenfold. Most systems other than Janus also dropped quickly on YCSB.
- CockroachDB roughly doubled its YCSB throughput when run in a single region instead of the default geo layout.

**Packet loss.** At 2% loss, Calvin, SLOG and Detock lost 35–60% of throughput. CockroachDB was the most resilient and Janus partly so.

**Access patterns.** As the geo-distributed share grew, SLOG and Detock lost throughput steadily (with CPU use falling about 40%; our reading is that servers were waiting on remote regions rather than working), while Calvin, Janus and CockroachDB stayed flat. FSH latency rose from about 20 ms to 250 ms as geo-distribution and MH conflicts grew. SLOG and Detock were an order of magnitude faster for reads and LSH transactions, which is exactly the case they were designed for. CockroachDB reads beat its writes because writes replicate synchronously to a foreign region.

**Throughput ceilings.** SLOG and Detock sustained about 100k YCSB txn/s before p99 latency passed 10 s; CockroachDB peaked around 4k (YCSB) and 500 (TPC-C).

**Cost.** Data transfer dominated cost for Calvin, SLOG, Detock and Janus; CockroachDB spent more on compute. SLOG and Detock nearly doubled transfers on YCSB and used about 25% more on TPC-C. Larger VMs lowered cost per transaction despite higher hourly prices, an m5.4xlarge sometimes beat the r5.4xlarge, and the skewed "usw++ eu++" placement cut cost per transaction by up to 2× versus uniform placement.

**Skew.** The deterministic systems were not greatly affected by skew in the chosen multi-partition setting; CockroachDB aborted frequently under extreme contention.

**Failures.** Only CockroachDB "was actually able to sustain such failures and recover correctly"; the others needed manual intervention and a restart. Losing one node of 32 cost CockroachDB about 40% of throughput, with recovery in about 10 s. In the region-failure run, clients in other regions kept working on unaffected data for about 15 s, then all clients blocked and the cluster stalled; it recovered with no data loss once the region came back.

```mermaid
sequenceDiagram
    participant H as Harness
    participant C as Clients (8 regions)
    participant DB as Database (32 servers)
    H->>C: start load at fixed input rate
    Note over C,DB: ~15 s warm-up
    H->>DB: kill one node, or every node in one region
    C->>DB: keep submitting transactions
    Note over DB: CockroachDB: throughput dips, recovers ~10 s (node)<br/>prototypes: stop until manually restarted
    Note over H: ~30 s later
    H->>DB: restart failed node(s)
    Note over C,DB: measure throughput, latency, aborts, bytes, cost
```

**Design implications the authors draw:** treat data transfer as the new bottleneck; evaluate protocols inside systems where fault tolerance is first-class; consider hybrids, since SLOG and Detock win on LSH but degrade with geo-distribution while CockroachDB's synchronous writes are costly; optimize across a Pareto frontier of performance, cost and availability; and build a configurable TPC-C-like benchmark with real FSH traffic, bursts and diurnal cycles. In their setup Janus gave the best performance-to-cost balance.

### A Checklist for Reading a Geo-Distributed Evaluation

*Questions to ask of any paper or vendor benchmark, assembled from Gaia, the DBTest pitfalls and the cloud-variability study.*

- [ ] **Locality:** what share of transactions is LSH, FSH and MH? Is the workload's FSH share near zero, as in default TPC-C?
- [ ] **Network:** real regions or emulated delay? What delay, jitter and loss? Was there a sweep to find the breaking point?
- [ ] **Fault tolerance:** is replication and recovery on the critical path, as in production? Were node and region failures tested, and did the system recover without a restart?
- [ ] **Cost:** bytes crossing regions per transaction, and dollars per transaction, not only throughput.
- [ ] **Hardware:** more than one VM type? Same hardware for every system?
- [ ] **Fair comparison:** prototypes compared with prototypes, or a prototype against a production system with features the prototype lacks ([DBTest 2018](https://t1mm3.github.io/assets/papers/dbtest18.pdf))?
- [ ] **Variability:** repeated runs with variance reported, given how much cloud networks vary ([NSDI 2020](https://www.usenix.org/conference/nsdi20/presentation/uta))?
- [ ] **Correctness:** were isolation guarantees checked under the same faults ([[Isolation Testing]])?

## ***Where It Is Now***
---
*As of December 2026, the critique is published and its harness is public, but most new protocol papers still evaluate on emulated or small testbeds.*

- **Gaia.** arXiv preprint v1, May 28, 2026, by Mraz, Psarakis, Christodoulou, Carbone and Katsifodimos (TU Delft, Ververica, KTH) ([arXiv](https://arxiv.org/abs/2605.30156)). The code is on GitHub under MIT, built on the Detock codebase, with AWS provisioning scripts and an appendix of extra metrics ([repo](https://github.com/delftdata/gaia)). We found no peer-reviewed venue for it as of December 2026. It is already cited across this vault in [[Deterministic Transactions]] and [[Locality-Aware Data Placement]].
- **2026 protocol papers still lean on emulation.** Minerva, an epoch-based OCC protocol for multi-leader geo-replication (SIGMOD 2026, PACMMOD vol. 4 no. 2, June), ran on Compute Canada VMs over a 3 Gbps LAN and emulated 50–200 ms delays with 5–40 ms jitter using `tc`/`netem`. It did include a crash test: with 5 replicas on TPC-C, a coordinator failure disrupted throughput for about 1 second ([Mao et al.](https://arxiv.org/pdf/2602.21566)). It reports no monetary cost.
- **Small real testbeds.** GeoCoCo, a middleware that groups replicas and filters redundant updates before they cross the WAN (Renmin, Tsinghua and Northeastern, arXiv Nov 2025), reports up to 40.3% less synchronization traffic. Its real deployment was 5 nodes in three Chinese cities on Alibaba Cloud; the rest used netem-replayed AWS latency matrices; it measured bytes but not dollars, and ran no fault-injection experiments ([Xu et al.](https://arxiv.org/pdf/2511.22444)). It does name WAN bandwidth cost as a motivation, a sign the cost framing is spreading.
- **Region failures are real.** On October 19–20, 2025, a race in DynamoDB's DNS automation left the us-east-1 regional endpoint with an empty DNS record, and knock-on failures in EC2 launches, Network Load Balancer, Lambda and other services lasted until 2:20 PM PDT on Oct 20 ([AWS post-event summary](https://aws.amazon.com/message/101925)). It was a regional service failure rather than a whole region going dark, but it is the kind of event that "region survival" claims (see [[Distributed SQL#Going Multi-Region|survival goals]] and [[Zonal Isolation and Cell-Based Architecture]]) are meant to cover, and that only 4 of 17 surveyed papers test for.
- **Production is where fault tolerance lives.** Of the five systems Gaia ran, only CockroachDB recovered by itself. Deterministic ordering is entering production through Accord in pre-release Cassandra 6.0 (see [[Deterministic Transactions]]), which would be the first large-scale data point for that line under real faults.

## ***Trade-offs & Open Problems***
---
*Better evaluation costs money and time, and every cost model and workload still embeds choices someone could argue with.*

- **Real regions vs emulation.** Real multi-region runs pay for VMs and egress and inherit cloud variability ([NSDI 2020](https://www.usenix.org/conference/nsdi20/presentation/uta)); emulation is cheap and repeatable but leaves out asymmetric links, bandwidth caps and the bill. Gaia mixes both: real regions for locality and cost, netem in one region for delay and loss sweeps.
- **The cost model's assumptions.** Gaia counts intra-region traffic as free and VMs as on-demand and always on. Our reading: AWS bills cross-AZ traffic at about $0.01/GB each way ([AWS](https://aws.amazon.com/blogs/architecture/exploring-data-transfer-costs-for-aws-managed-databases)), so a deployment spread over zones within each region would pay more than the model shows, and reserved or spot pricing would shrink the VM term. Results are only comparable within one pricing model.
- **Prototype vs production.** Adding replication, durability and recovery to a prototype would change its numbers, so Gaia's comparisons are best read as "what the paper's evaluation left out" rather than a ranking. The authors say so themselves.
- **Workload realism.** Gaia's own TPC-C variant sets FSH and MH by hand. The proposed benchmark with bursts, diurnal cycles and realistic FSH shares does not exist yet. Real traces of where users and data actually sit are rarely public.
- **Failure scenarios.** Crash-stop of a node or region is the easy case. Partial partitions, asymmetric links and slow-but-alive nodes ([[Gray and Fail-Slow Failures]]) and failures of the clock or DNS layer are not in Gaia's suite; [[Fault Injection and Chaos Engineering]] and [[Deterministic Simulation Testing]] cover those for single systems.
- **Correctness under the same conditions.** Gaia measures performance and cost, not whether isolation held during the faults. [[Isolation Testing]] (Jepsen-style histories) is a separate discipline that could share the same harness.
- **Many objectives.** Performance, cost and availability pull in different directions; the authors call for Pareto frontiers, but no shared way to report or compare such frontiers exists.

## ***Resources***
---
*Read the Gaia paper first; Deneva shows where single-region evaluation started, and the DBTest and NSDI papers give the general methodology.*

**Papers**
- [The Missing Dimensions in Geo-Distributed Database Evaluation (Gaia)](https://arxiv.org/pdf/2605.30156): Mraz, Psarakis, Christodoulou, Carbone, Katsifodimos, arXiv, May 2026.
- [Extended abstract of the same title](https://dbdbd2025.uantwerpen.be/wp-content/uploads/2025/12/dbdbd25_07.pdf): DBDBD 2025 site, Dec 2025.
- [Benchmarking Geo-distributed Databases: the Product-Parts-Supplier Workload](https://repository.tudelft.nl/record/uuid:d65e7c0b-45eb-4304-bd9b-619e98d57360): E. Mihai, TU Delft bachelor's thesis, Jun 2025.
- [An Evaluation of Distributed Concurrency Control (Deneva)](https://www.vldb.org/pvldb/vol10/p553-harding.pdf): Harding, Van Aken, Pavlo, Stonebraker, VLDB 2017.
- [Fair Benchmarking Considered Difficult](https://t1mm3.github.io/assets/papers/dbtest18.pdf): Raasveldt, Holanda, Gubner, Mühleisen, DBTest 2018.
- [Is Big Data Performance Reproducible in Modern Cloud Networks?](https://www.usenix.org/conference/nsdi20/presentation/uta): Uta et al., NSDI 2020.
- [Epoch-based Optimistic Concurrency Control in Geo-replicated Databases (Minerva)](https://arxiv.org/pdf/2602.21566): Mao et al., SIGMOD 2026.
- [Performant Synchronization in Geo-Distributed Databases (GeoCoCo)](https://arxiv.org/pdf/2511.22444): Xu et al., arXiv 2025.

**Analysis**
- [Review: Detock](https://emptysqua.re/blog/review-detock/): A. Jesse Jiryu Davis, May 2024.

**Specs, docs and code**
- [Gaia on GitHub](https://github.com/delftdata/gaia): harness, workloads, AWS scripts, appendix.
- [TPC-C Standard Specification, Revision 5.11](https://www.tpc.org/TPC_Documents_Current_Versions/pdf/tpc-c_v5.11.0.pdf): TPC, Feb 2010.
- [Exploring Data Transfer Costs for AWS Managed Databases](https://aws.amazon.com/blogs/architecture/exploring-data-transfer-costs-for-aws-managed-databases): AWS Architecture Blog, Nov 2021.
- [Summary of the Amazon DynamoDB Service Disruption in us-east-1](https://aws.amazon.com/message/101925): AWS, Oct 2025.

## ***Related Notes***
---
*The systems Gaia measured and the ideas its dimensions test each have their own note.*

- [[Deterministic Transactions]]: Calvin, SLOG and Detock, the bulk of the systems Gaia ran.
- [[Interactive Transactions in Deterministic Databases]]: the one-shot limit those systems share.
- [[Leaderless Consensus]]: Janus, which held up best on delay and cost.
- [[Distributed SQL]]: CockroachDB, the only system that recovered from failures by itself.
- [[Locality-Aware Data Placement]]: home regions, the basis of the LSH, FSH and MH classes.
- [[Wide-Area Consensus]]: the round trips that make cross-region delay hurt.
- [[Distributed Transactions]]: two-phase commit, the bottleneck Deneva found.
- [[Multi-Master Replication and Conflict Resolution]]: the multi-leader setting Minerva and GeoCoCo target.
- [[CAP and PACELC]]: the latency-consistency trade-off every geo design pays.
- [[Zonal Isolation and Cell-Based Architecture]]: what region-survival claims are for.
- [[Fault Injection and Chaos Engineering]] and [[Gray and Fail-Slow Failures]]: failure modes beyond crash-stop.
- [[Isolation Testing]] and [[Deterministic Simulation Testing]]: checking correctness under the same faults.
- [[Tail Latency and Hedging]]: why p99, not the mean, sets the throughput ceiling.
- [[Performance Regression Detection]]: handling noisy measurements in practice.
