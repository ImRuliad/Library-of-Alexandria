---
tags:
  - distributed-systems
  - storage
  - htap
  - olap
  - oltp
  - workload-isolation
  - columnar
status: draft
sources:
  - https://arxiv.org/pdf/2404.15670
  - https://en.wikipedia.org/wiki/Hybrid_transactional/analytical_processing
  - https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf
  - https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf
  - https://research.google/pubs/f1-lightning-htap-as-a-service/
  - https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L22-2-F1-Lightning.pdf
  - https://arxiv.org/pdf/2004.05437v2.pdf
  - https://proteus.epfl.ch/publications/SIGMOD2020-htap
  - https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf
  - https://arxiv.org/pdf/2305.08468
  - https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf
  - https://arxiv.org/pdf/2610.15793
  - https://docs.oracle.com/en/database/oracle/oracle-database/21/inmem/in-memory-column-store-architecture.html
  - https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/62/9d41934c0744ef9a8f21fa4c70baa3/content.htm
  - https://docs.cloud.google.com/alloydb/docs/columnar-engine/maintain-content-freshness?hl=en
  - https://cloud.google.com/blog/products/databases/spanners-columnar-engine-unites-oltp-and-analytics?hl=en
  - https://docs.cloud.google.com/spanner/docs/release-notes?hl=en
  - https://docs.pingcap.com/tidb/dev/tiflash-disaggregated-and-s3/
  - https://aws.amazon.com/blogs/aws/amazon-aurora-mysql-zero-etl-integration-with-amazon-redshift-is-now-generally-available/
  - https://docs.snowflake.com/en/user-guide/tables-hybrid
  - https://www.databricks.com/en/blog/lakebase-ltap-rethinking-database-storage
  - https://neon.com/blog/pg-mooncake-is-gone-long-live-mooncake
  - https://www.cs.cmu.edu/%7Epavlo/blog/2026/01/2025-databases-retrospective.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Workloads, Two Layouts|Two Workloads, Two Layouts]]
    - [[#Freshness and Isolation|Freshness and Isolation]]
    - [[#Three Ways to Give Analytics a Snapshot|Three Ways to Give Analytics a Snapshot]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Four Storage Architectures|The Four Storage Architectures]]
    - [[#One Engine, Two Formats: Delta Stores and Journals|One Engine, Two Formats: Delta Stores and Journals]]
    - [[#Column Replicas on Raft Learners: TiFlash|Column Replicas on Raft Learners: TiFlash]]
    - [[#A Separate Service Fed by CDC: F1 Lightning|A Separate Service Fed by CDC: F1 Lightning]]
    - [[#Read-Only Nodes on Shared Storage|Read-Only Nodes on Shared Storage]]
    - [[#When Both Share One MVCC Store: Watermarks and the Graveyard|When Both Share One MVCC Store: Watermarks and the Graveyard]]
    - [[#Scheduling the Two Workloads|Scheduling the Two Workloads]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*HTAP (hybrid transactional/analytical processing) means running reports and dashboards on live operational data without an overnight copy. Every design trades two things: how fresh the data analytics sees is, and how well analytics is kept from slowing transactions.*

- **The term:** Gartner coined HTAP in a January 2014 report, describing an architecture that "breaks the wall" between transaction processing and analytics ([Wikipedia: HTAP](https://en.wikipedia.org/wiki/Hybrid_transactional/analytical_processing)).
- **The core tension:** the 2024 HTAP survey frames every design as a balance between **freshness** ("the lag time between the analytics and transactions") and **isolation** (how little the mixed workload degrades performance) ([Zhang et al.](https://arxiv.org/pdf/2404.15670)).
- **One engine, shared memory** (Oracle In-Memory, SAP HANA, HyPer, SQL Server): analytics sees the newest data, but both workloads fight over the same CPUs, memory and version chains.
- **Separate column replicas** (TiDB's TiFlash, Google F1 Lightning, PolarDB-IMCI, SingleStore read-only workspaces): analytics runs on other machines fed from the log, so transactions barely notice, but data arrives milliseconds to about a second late.
- **The late-2026 direction:** unify at the *storage* layer and keep separate engines. Databricks' LTAP (Jun 2026) writes Postgres data into the lake as Parquet, and a CIDR 2027 paper argues the primary no longer needs [[MVCC and Version Garbage Collection|MVCC]] at all because analytics has moved off it ([Xin](https://www.databricks.com/en/blog/lakebase-ltap-rethinking-database-storage); [Nguyen et al.](https://arxiv.org/pdf/2610.15793)).

## ***The Problem***
---
*Operational systems need fast small writes; analytics needs fast big scans. Running both on one copy of the data makes each worse; running them on two copies makes analytics stale and adds a pipeline to keep in sync.*

The classic answer was two systems: an OLTP database for orders and payments, and a warehouse loaded by a nightly ETL job. That works until someone wants to see fraud, stock levels or ad spend *now*. Three things go wrong when you try:

| Approach | What breaks | Example from the sources |
|---|---|---|
| Run the report on the OLTP database | Big scans eat CPU and buffer pool, and a long snapshot stops [[MVCC and Version Garbage Collection|version cleanup]] | One sleeping OLAP snapshot makes TPC-C throughput collapse in WiredTiger, PostgreSQL and LeanStore ([Alhomssi and Leis](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf), Fig. 1) |
| Share one engine without care | Analytical threads steal cores from transactions | In the TiDB paper's CH-benCHmark runs, MemSQL's transaction throughput dropped by more than five times as analytical clients increased ([Huang et al.](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)) |
| Copy to a warehouse with batch ETL | Hours of lag, a pipeline to own, and a second schema to keep matching | Google's motivation for F1 Lightning: offline ETL "suffers from high lag" ([F1 Lightning](https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L22-2-F1-Lightning.pdf)) |

HTAP is the family of designs that try to get analytics on fresh data without paying one of these three bills in full.

## ***Foundations***
---
*Three ideas carry the whole topic: row and column layouts suit different work, freshness and isolation pull against each other, and analytics needs a consistent snapshot from somewhere.*

### Two Workloads, Two Layouts

- **Row layout** keeps all of a row's fields together. Inserting an order or reading one customer touches one place. This is what OLTP wants.
- **Column layout** keeps each column together, compressed. `SUM(amount)` over a billion rows reads only the `amount` column, often with SIMD and vectorized execution. This is what OLAP wants ([Zhang et al.](https://arxiv.org/pdf/2404.15670)).
- Columns are bad at small updates: changing one row means touching every column's compressed block. So nearly every HTAP design writes new data into a small **write-optimized** area (a row store, delta, or in-memory buffer) and merges it into the column store in the background. This is the same idea as an [[LSM Trees|LSM tree]].

### Freshness and Isolation

Freshness can be stated as a lag. At wall-clock time $t$, let $\text{ts}_{\text{vis}}(t)$ be the newest commit timestamp whose effects analytics can see:

$$\text{lag}(t) = t - \text{ts}_{\text{vis}}(t)$$

*In plain English: how far behind the analytical view is right now.* A system can also be "fresh" by making the analytical read *wait* until it catches up (TiFlash does this), which turns lag into extra query latency instead.

**Worked example.** In the TiDB paper's CH-benCHmark run at 100 warehouses with 64 transactional and 2 analytical clients, 98.64% of replications finished within 1,000 ms. With 32 analytical clients, only 84.82% did ([Huang et al.](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf), Table 4). The analytical load that isolation keeps away from transactions still lands somewhere: here it slows the replica, so freshness worsens.

The survey's verdict on the four main storage architectures ([Zhang et al.](https://arxiv.org/pdf/2404.15670)):

| Architecture | Freshness | Isolation | Examples |
|---|---|---|---|
| Primary row store + in-memory column store | High | Low | Oracle, SQL Server, DB2 BLU |
| Distributed row store + column store replica | Low | High | TiDB, F1 Lightning |
| Primary row store + distributed in-memory column store | Medium to low | High | MySQL HeatWave |
| Primary column store + delta row store | High | Low | SAP HANA, HyPer |

```mermaid
quadrantChart
    title Survey ratings of HTAP storage architectures
    x-axis Low isolation --> High isolation
    y-axis Low freshness --> High freshness
    quadrant-1 Rare, the goal
    quadrant-2 One engine
    quadrant-3 Batch ETL
    quadrant-4 Separate replicas
    Row plus in-memory column: [0.2, 0.85]
    Column plus delta row: [0.25, 0.9]
    Row plus distributed column: [0.8, 0.45]
    Distributed row plus column replica: [0.85, 0.3]
```

*Placement is from the survey's High/Medium/Low ratings, not from measurements.*

### Three Ways to Give Analytics a Snapshot

A report summing a whole table must see one consistent point in time, or the totals won't add up. The survey names three mechanisms ([Zhang et al.](https://arxiv.org/pdf/2404.15670)):

| Mechanism | How | Freshness | Isolation | Cost |
|---|---|---|---|---|
| **MVCC** | Read old versions in the same store | High | Low | Long version chains; one old snapshot holds back GC ([[MVCC and Version Garbage Collection]]) |
| **Copy-on-write snapshot** | `fork()` the process; the OS copies pages only when OLTP writes them (HyPer) | High | Low | Memory for copied pages; up to about 40% slowdown reported |
| **Dual store** | A second, columnar copy fed by the log | Lower | High | Keeping the copy in sync |

## ***How We Got Here***
---
*HTAP began as a main-memory research idea around 2011, got a name in 2014, went distributed around 2020, and by 2026 is turning into "one storage layer, several engines".*

```mermaid
timeline
    title HTAP milestones
    2011 : HyPer fork-based snapshots (ICDE)
    2014 : Gartner names HTAP
    2020 : TiDB Raft-based HTAP (VLDB) : F1 Lightning (VLDB) : Adaptive HTAP scheduling (SIGMOD)
    2022 : SingleStore unified storage (SIGMOD)
    2023 : Graveyard index (PVLDB) : PolarDB-IMCI (SIGMOD) : Aurora MySQL zero-ETL GA
    2025 : Spanner columnar engine preview : Databricks buys Neon
    2026 : Spanner columnar GA : Databricks LTAP : CIDR 2027 single-version paper
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 2011 | **HyPer** runs OLAP on `fork()` snapshots of an in-memory OLTP database ([Kemper and Neumann](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)) | Showed one engine could do both; benchmarked with a mix of TPC-C and TPC-H, the idea behind the later CH-benCHmark |
| 2014 | Gartner coins **HTAP** ([Wikipedia](https://en.wikipedia.org/wiki/Hybrid_transactional/analytical_processing)) | Gave vendors a name; Forrester's word is "translytical" |
| 2020 | **TiDB** adds TiFlash column replicas as Raft learners ([Huang et al.](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)); Google publishes **F1 Lightning** ([Yang et al.](https://research.google/pubs/f1-lightning-htap-as-a-service/)); EPFL treats HTAP as runtime resource scheduling ([Raza et al.](https://arxiv.org/pdf/2004.05437v2.pdf)) | Distributed HTAP with physical isolation became the mainstream design |
| 2022 | **SingleStore** describes one table type that is both rowstore and columnstore, plus read-only workspaces for isolation ([Prout et al.](https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf)) | One engine, but isolation by compute separation |
| 2023 | **Graveyard index** and separate OLTP/OLAP watermarks ([Alhomssi and Leis](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf)); **PolarDB-IMCI** puts column indexes on read-only nodes ([Wang et al.](https://arxiv.org/pdf/2305.08468)); Aurora MySQL zero-ETL to Redshift GA ([AWS](https://aws.amazon.com/blogs/aws/amazon-aurora-mysql-zero-etl-integration-with-amazon-redshift-is-now-generally-available/)) | Fixes for the shared-store case; managed log-fed copies in the cloud |
| 2025 | Spanner columnar engine preview ([Google Cloud](https://cloud.google.com/blog/products/databases/spanners-columnar-engine-unites-oltp-and-analytics?hl=en)); Databricks buys Neon for about $1b and then Mooncake ([Pavlo](https://www.cs.cmu.edu/%7Epavlo/blog/2026/01/2025-databases-retrospective.html)) | Warehouse vendors buying Postgres to own the operational side |
| 2026 | Spanner columnar GA (Apr 17); Databricks LTAP (Jun 30); CIDR 2027 single-version paper (Oct) | See [[#Where It Is Now|Where It Is Now]] |

## ***How It Works***
---
*Each design answers four questions: where the column copy lives, how changes reach it, how a query gets a consistent snapshot across both, and how the two workloads are kept off each other's resources.*

### The Four Storage Architectures

```mermaid
flowchart LR
    subgraph A["1. Row + in-memory column (one node)"]
        A1[Row store / buffer cache] -->|journal, repopulate| A2[In-memory columns]
    end
    subgraph B["2. Distributed row + column replica"]
        B1[Row replicas, Raft] -->|async log| B2[Column replica nodes]
    end
    subgraph C["3. Row primary + distributed column cluster"]
        C1[Row primary] -->|change propagation| C2[Column cluster in memory]
    end
    subgraph D["4. Column main + delta row"]
        D1[Delta, write-optimized] -->|merge| D2[Main, compressed columns]
    end
```

Designs 1 and 4 live inside one engine on one machine; designs 2 and 3 put analytics on other machines and pay for it in lag ([Zhang et al.](https://arxiv.org/pdf/2404.15670)).

### One Engine, Two Formats: Delta Stores and Journals

- **SAP HANA (column main + delta).** Writes go to a delta storage "optimized for write access"; a background **delta merge** folds them into the compressed main storage when a threshold is exceeded. Reads combine main and delta ([SAP Help](https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/62/9d41934c0744ef9a8f21fa4c70baa3/content.htm)).
- **Oracle Database In-Memory (dual format).** The buffer cache keeps rows; the In-Memory Area keeps read-only columnar units (IMCUs). DML updates only the row side and records the changed rowid as stale in the IMCU's **transaction journal**. A query that needs a stale row gets it from the buffer cache, so read consistency comes from merging "the column, transaction journal, and buffer cache". Background workers repopulate an IMCU when it passes a staleness threshold, or trickle-repopulate every two minutes ([Oracle docs](https://docs.oracle.com/en/database/oracle/oracle-database/21/inmem/in-memory-column-store-architecture.html)).
- **AlloyDB columnar engine.** Same idea for PostgreSQL: writes mark column-store blocks invalid; queries fill in from row data; a block is refreshed once 50% of it is invalid by default (`google_columnar_engine.refresh_threshold_percentage`) ([AlloyDB docs](https://docs.cloud.google.com/alloydb/docs/columnar-engine/maintain-content-freshness?hl=en)).
- **HyPer (fork).** OLTP runs serial transactions in memory; each OLAP session is a `fork()`ed child whose pages are copied only when OLTP writes them. Forking a 40,960 MB database took about 344 ms with 4 KB pages, and each copied page about 2 µs. With five OLTP threads and three OLAP sessions it ran 380,868 TPC-C transactions/s ([Kemper and Neumann](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)).
- **SingleStore (one table, LSM inside).** A small in-memory rowstore is the top level of a columnstore LSM; a flusher turns rows into column segments; deletes are bit vectors in segment metadata; updates first move the row back into the rowstore, whose primary key acts as the row lock ([Prout et al.](https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf)).

All of these are fresh because the query reads the newest row data directly. None of them, on its own, keeps a heavy report from competing with transactions for the same cores.

### Column Replicas on Raft Learners: TiFlash

TiDB stores rows in TiKV, split into Regions, each a [[Raft]] group. TiFlash nodes join each group as **learners**: they receive the log but don't vote and don't count toward the commit quorum, so the leader never waits for them ([Huang et al.](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)).

- **Applying the log.** TiFlash drops rolled-back and invalid prewrite entries, decodes rows, and converts them to columns using a cached schema that is refreshed when a mismatch is seen.
- **DeltaTree storage.** New changes append to a delta space (with a B+ tree by key and timestamp); a background merge folds them into column chunks in a stable space. In the paper's micro-benchmark DeltaTree reads were about twice as fast as an LSM tree, at higher write amplification (16.11 vs 4.74).
- **Fresh reads by waiting.** At query time the learner asks the leader for a **read index**, waits until it has applied the log that far, then reads its MVCC snapshot at the query's timestamp. Consistency "is enforced during the read time".
- **The optimizer can use both stores in one plan**, for example an index lookup on TiKV joined with a column scan on TiFlash. For TPC-H Q8 that took 0.55 s versus 1.13 s (TiKV only) and 1.64 s (TiFlash only).

```mermaid
sequenceDiagram
    participant Q as TiDB query (ts = T)
    participant L as TiKV Region leader
    participant F as TiFlash learner
    L-->>F: Raft log entries, async (no vote, no quorum)
    Q->>F: Read Region at timestamp T
    F->>L: ReadIndex request
    L-->>F: commit index 1050
    Note over F: applied index is 1040, wait for 1041 to 1050
    L-->>F: entries 1041 to 1050
    F->>F: apply into DeltaTree
    F-->>Q: column scan of MVCC snapshot at T
```

**Worked example.** A Region's leader has committed log index 1050; the learner has applied 1040. A report at timestamp $T$ asks the learner. The learner gets read index 1050, waits for ten more entries to arrive and apply, then scans its snapshot at $T$. If writes are light the wait is milliseconds; under heavy analytical load the learner falls behind and the same report waits longer (the 84.82%-within-a-second figure above). In the CH-benCHmark tests, analytical clients cut transactional throughput by at most about 10% ([Huang et al.](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)). More on TiDB's row side is in [[Distributed SQL]].

Since v7.0, TiFlash can also run **disaggregated**: write nodes apply the Raft log, keep recent data on local NVMe and upload column files to S3; stateless compute nodes run queries, reading recent data from a write node and the rest from S3 through a local cache ([TiDB docs](https://docs.pingcap.com/tidb/dev/tiflash-disaggregated-and-s3/)). That separates analytical *compute* from analytical *storage* as well.

### A Separate Service Fed by CDC: F1 Lightning

Google took the most loosely coupled route: it did not touch the OLTP storage of F1 DB or Spanner at all ([F1 Lightning](https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L22-2-F1-Lightning.pdf); [Yang et al.](https://research.google/pubs/f1-lightning-htap-as-a-service/)).

- A **Changepump** reads [[Change Data Capture|change data capture]] streams from each source and converts them to one format.
- Lightning servers keep LSM-style storage: recent changes in a memory-resident row-wise B-tree, older ones in on-disk columnar deltas (PAX layout with a sparse primary-key index), merged and compacted in the background.
- Reads are snapshot reads at a timestamp and return what the OLTP database would have returned at that timestamp. Lightning keeps a queryable window between a minimum and a maximum safe timestamp.
- F1 Query rewrites queries to use Lightning transparently, and it can be turned on per table or per database.

The reasons given are organizational as much as technical: no wholesale migration, and the OLTP storage team stays free to change its design. Aurora's zero-ETL to Redshift is the managed-cloud version of the same shape; AWS cites a p50 lag under 15 seconds at GA in Nov 2023 ([AWS](https://aws.amazon.com/blogs/aws/amazon-aurora-mysql-zero-etl-integration-with-amazon-redshift-is-now-generally-available/)).

### Read-Only Nodes on Shared Storage

Cloud databases that already separate compute from storage ([[Cloud-Native Database Storage]]) have a cheaper option: put the column copy on read-only nodes that read the same shared storage and replay the same redo log.

- **PolarDB-IMCI** (Alibaba, SIGMOD 2023) builds in-memory column indexes on read-only nodes from the row store's REDO log, shipping DML before commit (commit-ahead log shipping) and replaying in two conflict-free parallel phases. Visibility delay is under 5 ms on typical workloads and under 30 ms under heavy ones; OLTP slows by under 5% (under 1% in their CH-benCHmark test); TPC-H at 100 GB runs about 5.56× faster (geometric mean) than row-based PolarDB. Read-only nodes keep the row engine too, for point lookups, and new ones start from shared-storage checkpoints in tens of seconds ([Wang et al.](https://arxiv.org/pdf/2305.08468)).
- **SingleStore read-only workspaces** replicate recent writes asynchronously and read older files straight from blob storage. In their CH-benCHmark run, giving analytics its own workspace kept transactions at about 7,454 tpmC versus 3,950 when both shared one workspace, with average replication lag under 1 ms ([Prout et al.](https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf)).

**Worked example.** SingleStore's numbers in one line: separating compute almost doubled transactional throughput (7,454 / 3,950 ≈ 1.89×) while the analytical copy stayed under a millisecond behind. That is the case for physical isolation when the log is cheap to replay.

### When Both Share One MVCC Store: Watermarks and the Graveyard

If OLTP and OLAP do share one MVCC store, the problem moves into the index. A long report holds an old snapshot, so tombstones of deleted rows can't be removed, and every OLTP index scan steps over them. TPC-C's `new_order` table acts like a queue, so the pile in front of each delivery transaction grows and throughput keeps falling ([Alhomssi and Leis](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf)).

The fix tracks horizons per workload type: **oldest_tx** (oldest active transaction of either kind) and **oldest_oltp** (oldest active OLTP transaction, which keeps advancing while a report runs). A tombstone whose delete committed between the two is invisible to every OLTP transaction but may be needed by a report:

$$\text{oldest\_tx} \le \text{ts}_{\text{del}} < \text{oldest\_oltp} \;\Rightarrow\; \text{move the tombstone to the graveyard index}$$

*In plain English: if only reports could still care about a deleted row, move it to a side index that only reports read.* OLTP "never queries the Graveyard Index"; OLAP scans both and merges by key. With this, LeanStore sustained about 2 million TPC-C transactions/s on 64 cores alongside a long OLAP scan.

**Worked example.** One report started at timestamp 100; the active OLTP transactions started between 950 and 1,000.

| Tombstone deleted at | Who could still see the old row | Action |
|---|---|---|
| 80 | Nobody (older than every snapshot) | Garbage-collect |
| 500 | Only the report at 100 | Move to graveyard |
| 980 | OLTP transaction that started at 950, and the report | Keep in main index |

The broader GC picture, including why one long reader stops cleanup everywhere, is in [[MVCC and Version Garbage Collection]].

### Scheduling the Two Workloads

Isolation is also a resource-allocation problem, separate from storage layout:

- **Elastic scheduling (Raza et al., EPFL, 2020).** An OLTP engine and an OLAP engine share a multi-socket server, and a scheduler moves cores and memory between them. It chooses per query between reading the OLTP engine's inactive twin instance (fresh, some interference), borrowing OLTP cores, or first copying the delta into OLAP's own columns (isolated, ETL-style), based on how much fresh data the query needs. Adaptive scheduling beat any fixed state by up to 50% over a 100-query sequence on CH-benCHmark ([Raza et al.](https://arxiv.org/pdf/2004.05437v2.pdf)).
- **Admission and resource groups.** Engines that share nodes cap analytical work with quotas: TiDB resource groups cover TiKV and, since v7.4, TiFlash (see [[Multi-Tenant Storage QoS]] and [[Database Admission Control]]).
- **Compute offload.** Spanner's Data Boost runs BigQuery federated queries on separate managed compute and uses the columnar engine automatically, so analytical work stays off the primary's servers ([Google Cloud](https://cloud.google.com/blog/products/databases/spanners-columnar-engine-unites-oltp-and-analytics?hl=en)).

## ***Where It Is Now***
---
*As of December 2026 the products have mostly converged on "row primary, columnar copy, separate compute", and the argument has moved to where that copy lives: in a replica, in the lake, or in the storage layer itself.*

| System | State (Dec 2026) | Source |
|---|---|---|
| Spanner columnar engine | GA since Apr 17, 2026, now also for PostgreSQL-interface databases; Google claims scans "up to 200 times faster" on live data | [Spanner release notes](https://docs.cloud.google.com/spanner/docs/release-notes?hl=en) |
| Databricks LTAP (Lakebase) | Announced Jun 30, 2026: the PageServer transcodes Postgres pages to Parquet in the lake; an analytical query gets one LSN from Postgres, then reads the lake plus the small unmaterialized tail. Rollout "in the coming months" | [Xin, Databricks](https://www.databricks.com/en/blog/lakebase-ltap-rethinking-database-storage) |
| Neon | Dec 1, 2026: pg_mooncake and pg_duckdb deprecated for new projects; the team concluded CDC was the wrong bridge between OLTP and OLAP; LTAP "is coming to Neon" | [Neon blog](https://neon.com/blog/pg-mooncake-is-gone-long-live-mooncake) |
| Snowflake hybrid tables | GA in AWS, Azure and Google Cloud commercial regions: row store primary, data copied asynchronously to object storage in columns for scans; no freshness figure published | [Snowflake docs](https://docs.snowflake.com/en/user-guide/tables-hybrid) |
| TiDB TiFlash | Disaggregated mode on S3 available since v7.0; resource groups cover TiFlash | [TiDB docs](https://docs.pingcap.com/tidb/dev/tiflash-disaggregated-and-s3/) |
| Aurora zero-ETL | GA since Nov 2023; p50 lag under 15 s at launch | [AWS](https://aws.amazon.com/blogs/aws/amazon-aurora-mysql-zero-etl-integration-with-amazon-redshift-is-now-generally-available/) |

- **Postgres is the battleground.** Databricks bought Neon (about $1b) and Mooncake; Snowflake bought Crunchy Data (about $250m) and previewed its own Postgres service in Dec 2025 ([Pavlo](https://www.cs.cmu.edu/%7Epavlo/blog/2026/01/2025-databases-retrospective.html)). Each warehouse vendor now wants to own the operational side and feed its lake directly. LTAP explicitly says it is not HTAP: "LTAP unifies at the storage layer and keeps the best engine for each job" ([Xin](https://www.databricks.com/en/blog/lakebase-ltap-rethinking-database-storage)). See [[Lakehouse Table Formats]] and [[Databases on Object Storage]].
- **The single-version argument (CIDR 2027, arXiv Oct 2026).** Nguyen, Haas, El-Hindi, Leis and Bernstein argue that since cloud analytics now runs on replicas or separate engines (replica freshness "typically within milliseconds"), the single-writer primary of Aurora, Socrates, Taurus or PolarDB pays MVCC's costs without its main benefit. They estimate MVCC at about 2 to 3× the engineering effort in their prototypes and propose single-version control with lightweight snapshots for the rare long reader. They also flag the weak spot of storage-layer snapshots: if the log gap is gigabytes, "the analytical engine must merge all accumulated logs before answering queries" ([Nguyen et al.](https://arxiv.org/pdf/2610.15793)). A position paper, not a measured system.
- **Benchmarks are catching up.** End-to-end HTAP benchmarks now include CH-benCHmark, HTAPBench, OLxPBench, HATtrick (with a freshness score) and HyBench ([Zhang et al.](https://arxiv.org/pdf/2404.15670)).

## ***Trade-offs & Open Problems***
---
*There is no free HTAP: every gain in isolation is bought with lag or a second copy, and every gain in freshness is bought with contention.*

| Choice | You gain | You pay |
|---|---|---|
| One engine, shared memory | Newest data, one copy, simple consistency | Analytics competes for CPU, memory and version chains |
| Column replicas fed by the log | Transactions barely notice (≤ about 10% in TiDB's tests) | Lag grows with analytical load; two copies to store |
| Read-only nodes on shared storage | Millisecond lag, fast elasticity | Tied to one cloud storage layer; still a second in-memory copy |
| Separate service via CDC | OLTP team untouched; per-table opt-in | A pipeline to run; schema changes must flow through |
| Storage-layer unification (LTAP) | One durable copy, no pipeline | Unproven at scale; big log tails must be merged at read time |

Open problems:
- **Freshness under load.** Every log-fed design shows lag growing as analytical load rises (TiDB Table 4). Few systems publish tail freshness numbers; Snowflake and LTAP publish none.
- **Is MVCC still needed on the primary?** The CIDR 2027 case is argued from engineering cost and metadata size, not from production HTAP measurements ([Nguyen et al.](https://arxiv.org/pdf/2610.15793)).
- **Schema changes across two formats.** TiFlash refreshes a cached schema on mismatch; LTAP keeps Postgres values with no columnar equivalent in an overflow field. How [[Online Schema Change]] interacts with column copies is little documented.
- **Choosing the store per query.** Optimizers must cost row, column and mixed plans; TiDB's mixed plans won on TPC-H Q8, but cost models for freshness (wait vs read stale) are still simple.
- **Where workload management belongs.** Resource groups, admission control and compute offload overlap; see the planned [[Workload Management in Analytic Databases]].

## ***Resources***
---
*Start with the 2024 survey for the map, then the TiDB paper for the most complete distributed design, and Alhomssi and Leis for what goes wrong inside a shared MVCC store.*

**Papers**
- [HTAP Databases: A Survey](https://arxiv.org/pdf/2404.15670): Zhang, Li, Zhang, Zhang, Feng, arXiv 2024.
- [HyPer: A Hybrid OLTP&OLAP Main Memory Database System Based on Virtual Memory Snapshots](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf): Kemper and Neumann, ICDE 2011.
- [TiDB: A Raft-based HTAP Database](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf): Huang et al., VLDB 2020.
- [F1 Lightning: HTAP as a Service](https://research.google/pubs/f1-lightning-htap-as-a-service/): Yang et al., VLDB 2020 ([lecture slides](https://pages.cs.wisc.edu/~yxy/cs839-f23/slides/L22-2-F1-Lightning.pdf)).
- [Adaptive HTAP through Elastic Resource Scheduling](https://arxiv.org/pdf/2004.05437v2.pdf): Raza et al. (EPFL), SIGMOD 2020 ([project page](https://proteus.epfl.ch/publications/SIGMOD2020-htap)).
- [Cloud-Native Transactions and Analytics in SingleStore](https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf): Prout et al., SIGMOD 2022.
- [PolarDB-IMCI: A Cloud-Native HTAP Database System at Alibaba](https://arxiv.org/pdf/2305.08468): Wang et al., SIGMOD 2023.
- [Scalable and Robust Snapshot Isolation for High-Performance Storage Engines](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf): Alhomssi and Leis, PVLDB 16(6), 2023.
- [The Case for Single-Version Concurrency Control in the Cloud](https://arxiv.org/pdf/2610.15793): Nguyen, Haas, El-Hindi, Leis, Bernstein, CIDR 2027.

**Practitioner and vendor write-ups**
- [Lakebase LTAP: rethinking database storage](https://www.databricks.com/en/blog/lakebase-ltap-rethinking-database-storage): Reynold Xin, Databricks, Jun 2026.
- [pg_mooncake is gone, long live Mooncake](https://neon.com/blog/pg-mooncake-is-gone-long-live-mooncake): Sun, Aurora, Chen, Neon, Dec 2026.
- [Spanner's columnar engine unites OLTP and analytics](https://cloud.google.com/blog/products/databases/spanners-columnar-engine-unites-oltp-and-analytics?hl=en): Athreya and Jin, Google Cloud, Aug 2025.
- [Aurora MySQL zero-ETL integration with Redshift is GA](https://aws.amazon.com/blogs/aws/amazon-aurora-mysql-zero-etl-integration-with-amazon-redshift-is-now-generally-available/): AWS News Blog, Nov 2023.
- [Databases in 2025: A Year in Review](https://www.cs.cmu.edu/%7Epavlo/blog/2026/01/2025-databases-retrospective.html): Andy Pavlo, Jan 2026.

**Docs**
- [Oracle In-Memory column store architecture](https://docs.oracle.com/en/database/oracle/oracle-database/21/inmem/in-memory-column-store-architecture.html); [SAP HANA delta merge](https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/62/9d41934c0744ef9a8f21fa4c70baa3/content.htm); [AlloyDB columnar freshness](https://docs.cloud.google.com/alloydb/docs/columnar-engine/maintain-content-freshness?hl=en); [Spanner release notes](https://docs.cloud.google.com/spanner/docs/release-notes?hl=en); [TiFlash disaggregated on S3](https://docs.pingcap.com/tidb/dev/tiflash-disaggregated-and-s3/); [Snowflake hybrid tables](https://docs.snowflake.com/en/user-guide/tables-hybrid).
- Background: [Wikipedia: HTAP](https://en.wikipedia.org/wiki/Hybrid_transactional/analytical_processing).

## ***Related Notes***
---
*Notes on the storage, replication and resource controls that HTAP designs are built from.*

- [[MVCC and Version Garbage Collection]] — Why one long report stops version cleanup, and the GC side of the graveyard index.
- [[Distributed SQL]] — TiDB, Spanner and the row side of distributed HTAP.
- [[Raft]] — Learners: replicas that receive the log without voting.
- [[Replication]] — Read replicas and the lag they introduce.
- [[Change Data Capture]] — The log-fed pipelines behind F1 Lightning and zero-ETL.
- [[Materialized Views and Derived Data]] — Column copies as one more kind of derived data.
- [[Cloud-Native Database Storage]] — Shared storage that makes read-only column nodes cheap.
- [[Lakehouse Table Formats]] — Where LTAP writes its columnar copy.
- [[Databases on Object Storage]] — Object-store-backed engines like disaggregated TiFlash.
- [[LSM Trees]] — Delta plus main is an LSM in disguise.
- [[Multi-Tenant Storage QoS]] — Resource groups and bandwidth control across workloads.
- [[Database Admission Control]] — Keeping heavy queries from overloading a shared node.
- [[Consistency Models]] — Snapshot isolation across row and column stores.
- [[Online Schema Change]] — Schema changes that must reach both formats.
- [[Columnar File Formats]] — Parquet and friends (planned).
- [[Workload Management in Analytic Databases]] — Queues and memory admission for analytics (planned).
- [[Snapshots in In-Memory Stores]] — fork and copy-on-write snapshots like HyPer's, and forkless alternatives (planned).
- [[Column Store Updates]] — Delta stores, journals and delete vectors in more depth (planned).
