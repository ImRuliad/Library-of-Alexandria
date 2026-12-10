---
tags:
  - distributed-systems
  - databases
  - materialized-views
  - incremental-view-maintenance
  - derived-data
  - streaming
aliases:
  - Incremental View Maintenance
  - Materialized Views
  - IVM
status: complete
sources:
  - https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf
  - https://researchr.org/publication/GuptaMS93
  - https://vldb.org/dblp/db/journals/debu/GuptaM95.html
  - https://oreilly.com/library/view/designing-data-intensive-applications/9781491903063/part03.html
  - https://www.instaclustr.com/blog/apache-cassandra-materialized-view-instaclustr-support/
  - https://issues.apache.org/jira/browse/CASSANDRA-13959
  - https://learn.microsoft.com/en-us/azure/managed-instance-apache-cassandra/materialized-views
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg25775.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg26546.html
  - https://github.com/scylladb/scylladb/wiki/Materialized-Views
  - https://docs.scylladb.com/manual/master/features/materialized-views.md
  - https://www.scylladb.com/2026/01/08/announcing-scylladb-2025-4/
  - https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html
  - https://github.com/sraoss/pg_ivm
  - https://clickhouse.com/docs/materialized-view/incremental-materialized-view
  - https://docs.cloud.google.com/bigquery/docs/materialized-views-intro
  - https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh
  - https://docs.snowflake.com/en/user-guide/dynamic-tables-target-lag
  - https://arxiv.org/pdf/2603.27775
  - https://www.vldb.org/pvldb/vol19/p4818-chen.pdf
  - https://aws.amazon.com/about-aws/whats-new/2026/10/redshift-iceberg-materialized-views
  - https://www.usenix.org/conference/osdi18/presentation/gjengset
  - https://blog.acolyer.org/2018/10/29/noria-dynamic-partially-stateful-data-flow-for-high-performance-web-applications/
  - https://dev.to/readyset/october-product-update-2026-2mhm
  - https://materialize.com/blog/consistency/
  - https://materialize.com/docs/reference/isolation-level/
  - https://scattered-thoughts.net/writing/internal-consistency-in-streaming-systems/
created: 2026-11-29
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Systems of Record and Derived Data|Systems of Record and Derived Data]]
    - [[#The Delta Rule|The Delta Rule]]
    - [[#Counting, and Why Deletes Are Hard|Counting, and Why Deletes Are Hard]]
    - [[#Three Questions for Any View|Three Questions for Any View]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Refresh on Demand|Refresh on Demand]]
    - [[#Maintain in the Writing Transaction|Maintain in the Writing Transaction]]
    - [[#Asynchronous Push: Cassandra and ScyllaDB Views|Asynchronous Push: Cassandra and ScyllaDB Views]]
    - [[#The Cassandra Repair Debate|The Cassandra Repair Debate]]
    - [[#Insert Triggers: ClickHouse|Insert Triggers: ClickHouse]]
    - [[#Declared Freshness: Warehouses and Lakehouses|Declared Freshness: Warehouses and Lakehouses]]
    - [[#Dataflow Engines and Partial State|Dataflow Engines and Partial State]]
    - [[#Consistency of the View Itself|Consistency of the View Itself]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A materialized view is a query result stored and kept up to date as its inputs change. Every cache, index, search index and dashboard table is one, whether or not the system calls it that; the question is who keeps it correct, how fresh it is, and what happens when an update is lost.*

- **Derived data is everywhere.** Kleppmann splits data into systems of record (the authoritative copy) and derived data (anything you could rebuild from it: caches, indexes, views) ([DDIA Part III](https://oreilly.com/library/view/designing-data-intensive-applications/9781491903063/part03.html)). A materialized view is derived data that a database maintains for you.
- **Incremental view maintenance (IVM)** updates the view from the *change* to the inputs instead of recomputing it. For a join, the change to $R \bowtie S$ is $\Delta R \bowtie S + R \bowtie \Delta S + \Delta R \bowtie \Delta S$ ([Blakeley et al., SIGMOD 1986](https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf)). Deletes need a count of how many ways each view row is derived.
- **Systems differ mainly in *when* the view catches up:** in the writing transaction (pg_ivm, transactional indexes), asynchronously right after (Cassandra and ScyllaDB views, DynamoDB GSIs), continuously at consistent timestamps (Materialize, Feldera, RisingWave), within a declared lag (Snowflake Dynamic Tables, Databricks Enzyme, BigQuery `max_staleness`), or only when asked (`REFRESH MATERIALIZED VIEW` in Postgres).
- **Asynchronous views drift, and repairing them is hard.** Base table and view are partitioned by different keys, so you can't compare them range by range. Cassandra's views have been experimental since 3.0.16 and 3.11.2 (2017) for exactly this reason ([Instaclustr, 2017](https://www.instaclustr.com/blog/apache-cassandra-materialized-view-instaclustr-support/)).
- **Now (Nov 2026):** Cassandra's CEP-48 passed its vote in 2025 with repair split out into future work; ScyllaDB 2025.4 (Jan 2026) brought views to tablets; Databricks published Enzyme, its cost-based IVM engine (SIGMOD 2026); Redshift added incrementally refreshed Iceberg materialized views (Oct 2026). The deep math of incremental computation lives in [[Incremental Computation]] and [[Incremental Datalog and Differential Dataflow]].

## ***The Problem***
---
*Reads want data shaped for the query; writes want one authoritative copy. Every system that serves both ends up keeping a second, derived copy, and then has to keep the two in agreement across failures.*

Suppose a ride-sharing app stores trips keyed by `trip_id`, but the rider screen asks "my last 20 trips", the finance dashboard asks "revenue per city per hour", and the search box asks "trips mentioning *airport*". Each wants a different layout. The options:

| Approach | Read cost | Write cost | Who keeps it correct |
|---|---|---|---|
| Compute at read time (plain view, scatter-gather) | High, every read | None | Nobody needs to |
| Application writes two copies (dual write) | Low | Two writes, no atomicity | The application, badly |
| Derive from a change stream ([[Change Data Capture]]) | Low | One write, plus a pipeline | The pipeline |
| Database-maintained materialized view | Low | Extra work on or after each write | The database |

The last two are the subject here. Both run into the same three hard parts:

1. **Cost of keeping up.** Recomputing a revenue-per-city view over a billion trips on every insert is absurd, so the update must be *incremental*. Some operators (median, `EXCEPT`) resist that.
2. **Freshness and consistency.** If the view lags the base, readers see the past. Worse, if parts of the view lag by different amounts, readers see a state that never existed (a transfer debited but not yet credited).
3. **Drift and repair.** In a distributed store the base write and the view write land on different machines. If one is lost, the view is wrong forever unless something notices. In a 3-node cluster, a lost delete leaves an *orphan* row in the view that no base row supports, and no ordinary [[Anti-Entropy and Repair|repair]] of either table will find it.

The distributed-systems twist is point 3. On one machine, the view is updated under the same lock and in the same log as the base. Across machines, it is a [[Distributed Transactions|multi-partition write]] that most systems choose not to make atomic.

## ***Foundations***
---
*Four ideas: derived data as a category, the delta rule that makes maintenance incremental, the counting trick that makes deletes work, and the three questions that classify every real system.*

### Systems of Record and Derived Data

*If you can rebuild it from something else, it's derived. That's the property that makes it safe to keep many copies, and the reason to keep a durable log of the source.*

DDIA's Part III opens with the split: "A system of record, also known as source of truth, holds the authoritative version" of the data, and derived data systems hold transformed copies of it ([DDIA Part III](https://oreilly.com/library/view/designing-data-intensive-applications/9781491903063/part03.html)). Kleppmann's "turning the database inside out" pushes this to its end: if the change log is first-class, then caches and indexes are materialized views over it (see [[Change Data Capture#How We Got Here|Change Data Capture]] and [[Logs and Streaming]]).

Two consequences follow:

- **A derived copy can be thrown away and rebuilt.** That is the ultimate repair: Cassandra's documented fix for a broken view is to drop and recreate it ([Azure docs](https://learn.microsoft.com/en-us/azure/managed-instance-apache-cassandra/materialized-views)).
- **Rebuilding needs the source, or its full history.** A view over a [[Logs and Streaming|log]] with 7-day retention can't be rebuilt from the log alone after day 7; it needs a snapshot plus the tail, which is exactly how [[Change Data Capture]] connectors bootstrap.

### The Delta Rule

*To update a view, push the change through each operator. Filters and projections pass changes straight through; joins combine each side's change with the other side's state.*

Write a table as a multiset of rows with integer weights: $+1$ for each copy present, and a change $\Delta R$ as rows with $+1$ (insert) or $-1$ (delete). An update is a delete plus an insert. Then for a view $V = Q(R, S)$:

$$
\Delta(\sigma_p R) = \sigma_p(\Delta R) \qquad \Delta(R \bowtie S) = \Delta R \bowtie S \;+\; R \bowtie \Delta S \;+\; \Delta R \bowtie \Delta S
$$

where $R$ and $S$ are the *old* versions.

*In words: a filter of the change is the change of the filter. For a join, new results come from new rows on the left meeting old rows on the right, old left meeting new right, and new meeting new. Old meeting old is already in the view.* This is Blakeley, Larson and Tompa's 1986 result, written there as a truth table over "old" and "new" versions of each relation ([SIGMOD 1986](https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf)). DBSP generalizes it: any query built from operators that each have an incremental version is incremental, chained operator by operator ([[Incremental Computation#Incremental Queries over Collections - DBSP|Incremental Computation]]).

**Worked example.** `customers(cid, city)` and `trips(tid, cid, fare)`; view `V = SELECT city, SUM(fare) FROM trips JOIN customers USING (cid) GROUP BY city`.

| State | customers | trips | V |
|---|---|---|---|
| Before | (1, Austin), (2, Boston) | (t1, 1, \$10), (t2, 2, \$20) | Austin \$10, Boston \$20 |

Now one transaction does $\Delta$trips $= +(t3, 1, \$5)$ and $\Delta$customers $= -(2, \text{Boston}) + (2, \text{Austin})$ (customer 2 moved).

- $\Delta T \bowtie C$: t3 meets old customer 1 → $+(\text{Austin}, \$5)$.
- $T \bowtie \Delta C$: old t2 meets the change to customer 2 → $-(\text{Boston}, \$20)$, $+(\text{Austin}, \$20)$.
- $\Delta T \bowtie \Delta C$: t3 is for customer 1, which didn't change → nothing.

Apply the deltas to the sums: Austin $10 + 5 + 20 = \$35$, Boston $20 - 20 = \$0$ (drop the group). Recomputing from scratch gives the same, but touched three rows instead of every trip.

Two operators are awkward. `SUM`, `COUNT` and `AVG` (as sum and count) update by adding the delta; `MIN` and `MAX` don't, because deleting the current minimum forces a look at the remaining rows. pg_ivm documents exactly this: min and max "can be slow to update when a current extreme value is deleted" ([pg_ivm](https://github.com/sraoss/pg_ivm)). Exact medians and set difference need the whole input; Snowflake lists `PERCENTILE_CONT`, `EXCEPT` and `INTERSECT` as reasons incremental refresh is refused ([Snowflake docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh)).

### Counting, and Why Deletes Are Hard

*A row in the view may be produced in several ways. Delete one source and the view row should stay if another source still supports it. So keep a count.*

Take `V = SELECT DISTINCT city FROM customers`. Customers 1 and 2 both live in Austin. Delete customer 1: is Austin still in the view? Only if you know there was a second supporter. Blakeley et al. kept a multiplicity counter per view row, incremented on insert and decremented on delete, removing the row at zero ([SIGMOD 1986](https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf)). Gupta, Mumick and Subrahmanian's "Maintaining Views Incrementally" (SIGMOD 1993) turned this into the *counting* algorithm and added *DRed* (delete and rederive) for recursive views, where counts alone are unsound ([researchr](https://researchr.org/publication/GuptaMS93)); the recursive story continues in [[Incremental Datalog and Differential Dataflow]]. pg_ivm still does it this way, with a hidden `__ivm_count__` column for `DISTINCT` ([pg_ivm](https://github.com/sraoss/pg_ivm)).

The distributed version of the same problem is the *orphan*: a view row whose base support is gone but whose delete never arrived. Counting fixes the logic on one node; it can't fix a message that was lost between two.

### Three Questions for Any View

*Every system in this note is one set of answers to three questions. Ask them first and the differences between products fall into place.*

| Question | Options |
|---|---|
| **When is the view updated?** | In the base write's transaction; asynchronously after it; continuously at a coordinated timestamp; on a schedule or lag target; only on demand |
| **How is it updated?** | Full recompute; incremental by delta rules; a cost-based choice per refresh (Snowflake `ADAPTIVE`, Databricks Enzyme) |
| **What does a reader see?** | The base's exact state; some consistent past state; a mix of states that never existed; an unbounded-lag eventual copy |

The third question is the one product pages answer least clearly. Jamie Brandon's terms help: *eventually consistent* means the output is right once inputs stop; *internally consistent* means "every output is the correct output for some subset of the inputs provided so far" ([Brandon, 2021](https://scattered-thoughts.net/writing/internal-consistency-in-streaming-systems/)). The two are independent, as [[#Consistency of the View Itself]] shows.

## ***How We Got Here***
---
*Forty years of one idea moving outward: from a database optimizing its own queries, to warehouses, to distributed key-value stores, to streaming engines that treat every query as a view.*

```mermaid
timeline
    title Materialized views and incremental maintenance
    1986 : Blakeley, Larson, Tompa - differential update of select-project-join views
    1993 : Gupta, Mumick, Subrahmanian - counting and DRed
    1995 : Gupta and Mumick survey of view maintenance
    2013 : Differential dataflow
    2014 : Kleppmann - turning the database inside out
    2015 : Cassandra 3.0 ships materialized views
    2017 : Cassandra views marked experimental
    2018 : Noria - partially stateful dataflow
    2020 : Materialize argues streaming views must be consistent
    2023 : DBSP and Snowflake Dynamic Tables
    2025 : Cassandra CEP-48 debate and vote
    2026 : Databricks Enzyme, Redshift Iceberg views
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 1986 | Blakeley, Larson, Tompa, "Efficiently Updating Materialized Views" ([SIGMOD 1986](https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf)) | Differential updates for select-project-join views, a test for updates that can't affect the view, counters for deletes |
| 1993 | Gupta, Mumick, Subrahmanian, "Maintaining Views Incrementally" ([SIGMOD 1993](https://researchr.org/publication/GuptaMS93)) | Counting for non-recursive views, DRed for recursive ones |
| 1995 | Gupta and Mumick, "Maintenance of Materialized Views: Problems, Techniques, and Applications" ([IEEE Data Eng. Bulletin](https://vldb.org/dblp/db/journals/debu/GuptaM95.html)) | The survey that framed the field for warehouses |
| 2014–15 | Kleppmann, "turning the database inside out" ([[Change Data Capture#How We Got Here|CDC note]]) | Caches and indexes as views over a log, maintained outside the database |
| 2015–17 | Cassandra 3.0 materialized views, then marked experimental in 3.0.16 and 3.11.2 ([Instaclustr](https://www.instaclustr.com/blog/apache-cassandra-materialized-view-instaclustr-support/)); a yaml flag to disable them ([CASSANDRA-13959](https://issues.apache.org/jira/browse/CASSANDRA-13959)) | The first widely used *distributed* server-maintained view, and the cautionary tale |
| 2018 | Noria ([OSDI 2018](https://www.usenix.org/conference/osdi18/presentation/gjengset)) | Views with partial state, filled on demand and evicted like a cache |
| 2020–21 | Materialize's consistency argument ([McSherry, 2020](https://materialize.com/blog/consistency/)); Brandon's internal-consistency tests ([2021](https://scattered-thoughts.net/writing/internal-consistency-in-streaming-systems/)) | Made "what does a reader see" a first-class requirement |
| 2023 | DBSP (VLDB best paper); Snowflake Dynamic Tables with `TARGET_LAG` ([[Stream Processing#Streaming Becomes Materialized Views|Stream Processing]]) | A general incrementalization theory; declared freshness as the user-facing knob |
| 2025 | Cassandra CEP-48 debate ([dev list](https://go.mail-archive.com/dev@cassandra.apache.org/msg25775.html)) | Repair of distributed views argued in public, then deferred |
| 2026 | Databricks Enzyme ([arXiv](https://arxiv.org/pdf/2603.27775)); Redshift Iceberg views ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/redshift-iceberg-materialized-views)) | Cost-based IVM in production lakehouses; views stored in an open table format |

## ***How It Works***
---
*Seven designs, ordered roughly from simplest to most ambitious, then the question that cuts across all of them: is what the reader sees a state that ever existed?*

### Refresh on Demand

*The simplest view: run the query, store the answer, rerun it when told. Correct and cheap to build, expensive to keep fresh.*

PostgreSQL's `REFRESH MATERIALIZED VIEW` "completely replaces the contents of a materialized view"; nothing refreshes it automatically. A plain refresh can "block other connections which are trying to read". `CONCURRENTLY` keeps readers unblocked by diffing old and new contents, which needs a `UNIQUE` index on plain columns and is only faster "in cases where a small number of rows are affected" ([Postgres 18 docs](https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html)). Redshift's new Iceberg views also refresh manually, but incrementally, "recomputing only what has changed" ([AWS, Oct 2026](https://aws.amazon.com/about-aws/whats-new/2026/10/redshift-iceberg-materialized-views)).

### Maintain in the Writing Transaction

*Update the view inside the same transaction as the base write. Readers always see the exact current state, and writers pay for it.*

pg_ivm's IMMVs are updated "in the same transaction that its base table is modified", by triggers that apply the delta after each statement. The price is locking: under `READ COMMITTED` the view takes an `ExclusiveLock` after a base change, so concurrent writers to the same view serialize; under `REPEATABLE READ` or `SERIALIZABLE` a failed lock is an error. It supports inner and outer joins, `DISTINCT`, count/sum/avg/min/max and simple subqueries, but not window functions, `HAVING`, set operations or partitioned base tables ([pg_ivm](https://github.com/sraoss/pg_ivm)).

In a distributed database the same idea is a transactional global [[Secondary Indexes|secondary index]]: Spanner, CockroachDB and TiDB write the index row in the same [[Distributed Transactions|distributed transaction]] as the base row. An index is just the simplest view (a projection re-keyed by another column), and the cost is a cross-partition commit on every write.

### Asynchronous Push: Cassandra and ScyllaDB Views

*The base replica computes the view change and ships it to a view replica after acknowledging the write. Writes stay fast; the view can lag without bound and can drift.*

A Cassandra-style view repartitions a table by another column. The write path, from the ScyllaDB design wiki ([Materialized Views wiki](https://github.com/scylladb/scylladb/wiki/Materialized-Views)):

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant B as Base replica (1 of RF)
    participant L as Local batchlog
    participant V as Paired view replica
    C->>B: write k=1, v=b
    B->>B: lock partition, read old row (v=a)
    B->>L: log view mutations: delete (a,1), insert (b,1)
    B-->>C: ack base write
    L->>V: send view mutations (async)
    V-->>L: ack, batchlog entry cleared
```

- **Read before write.** To know which view row to delete, the base replica must read the old value under a partition lock; the wiki calls this the biggest performance cost.
- **Pairing.** "Each of the base replicas is paired with one view replica" (first with first in ring order), so with RF=3 each view row is written three times, once per base replica.
- **Durability of the view update** comes from a local batchlog on the base replica, replayed until the view replica acks.
- **Known holes.** The wiki lists unsolved cases: two concurrent updates reaching different base replicas that then fail ("This different will never be reconciled"), and a coordinator plus one base replica failing, leaving view data no living base replica has ([wiki](https://github.com/scylladb/scylladb/wiki/Materialized-Views)).

**Worked failure.** RF=3, base row `k=1` has `v=a`, so the view (keyed by `v`) holds `(a, 1)` on its three replicas. An update sets `v=b`. Each base replica computes "delete `(a,1)`, insert `(b,1)`" and acks. Now suppose the deletes never reach the view replicas (the batchlogs were lost with a rack, or delayed updates were dropped), while the inserts did. All three base replicas agree on `v=b`, so base repair finds nothing to stream and generates no view updates. All three view replicas agree on both `(a,1)` and `(b,1)`, so view repair finds nothing either. A query `WHERE v='a'` keeps returning key 1: an orphan, invisible to every repair the system has.

ScyllaDB's views are asynchronous by default; `WITH synchronous_updates = true` makes a write wait until base and view both reach the consistency level, trading write latency and availability for read-your-writes on the view ([ScyllaDB docs](https://docs.scylladb.com/manual/master/features/materialized-views.md)). DynamoDB global secondary indexes follow the same asynchronous model ([[Secondary Indexes]]).

### The Cassandra Repair Debate

*Comparing two copies of the same data, sorted by different keys, across a cluster, is a distributed join. That is why Cassandra's views stayed experimental for eight years.*

The 2017 decision listed the problems plainly: "There is no in-built method for reconciling the materialized view with the base table", and "no strong guarantees on the time for updates to the base table to be reflected" ([Instaclustr, Nov 2017](https://www.instaclustr.com/blog/apache-cassandra-materialized-view-instaclustr-support/)). Azure's managed Cassandra docs, last updated August 2026, still say views are disabled by default, "experimental", with "no way to determine if a materialized view is out of sync" and no fix but dropping and recreating ([Azure docs](https://learn.microsoft.com/en-us/azure/managed-instance-apache-cassandra/materialized-views)).

In May 2025 Runtian Liu proposed **CEP-48: First-Class Materialized View Support**, adding "a new validation and repair type to Cassandra's repair process" ([dev list, May 6 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25775.html)). The thread is a good map of the hard parts:

- **Entropy runs both ways.** Josh McKenzie: views can be missing data or hold orphaned data, ordinary repair handles only the first, and every base-consistency option discussed (status quo, Paxos v2, [[Leaderless Consensus|Accord]], mutation tracking) is still exposed to orphans ([May 15 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html)).
- **Different sort orders.** The proposal's answer was that base and view are "not two unordered sets, but rather two sets ordered by different keys": snapshot both, build [[Anti-Entropy and Repair|Merkle trees]] over the view's token ranges by scanning both, and rebuild only mismatched ranges, at the cost of temporary disk and more trees ([dev list](https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html)).
- **Outcome.** By July 31 2025 the author had "removed the repair section and added a backfill section", calling repair "a highly complex and still largely theoretical challenge" for a future CEP, and retitled it around consistency, reliability and backfill ([dev list](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html)). A September 2025 dev-list summary reports "The vote for this CEP has passed" ([summary](https://go.mail-archive.com/dev@cassandra.apache.org/msg26546.html)).

So the hot path is being hardened, and the drift detector everyone wanted is still unbuilt ([[Drift Detection for Derived Data]] covers the detectors that do exist elsewhere). The [[Secondary Indexes]] note reaches the same conclusion from the index side.

### Insert Triggers: ClickHouse

*Treat a view as a trigger on each inserted block. Very cheap for append-only analytics; blind to updates on anything but the triggering table.*

"A ClickHouse materialized view is just a trigger that runs a query on blocks of data as they're inserted into a table"; the source table in the view's query is replaced by the inserted block. Aggregations land in a `SummingMergeTree` or `AggregatingMergeTree` that merges partial states in the background, so readers must re-aggregate or use `FINAL`. Only inserts into the left-most table fire the view: "Right-side tables in JOINs don't trigger updates", so a changed user record never reaches views already computed ([ClickHouse docs](https://clickhouse.com/docs/materialized-view/incremental-materialized-view)). This is IVM with $\Delta S = 0$ assumed, which is exactly right for immutable event logs and wrong for dimensions that change.

### Declared Freshness: Warehouses and Lakehouses

*Instead of promising "always current", let the user state how stale the view may be, and let the engine choose when and how to refresh.*

- **Snowflake Dynamic Tables.** `TARGET_LAG` "is a staleness target, not a refresh interval", best effort, minimum 60 seconds. Pipelines refresh upstream first, and within a cycle "Snowflake maintains snapshot consistency across all tables" ([target lag docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-target-lag)). Refresh modes are `INCREMENTAL`, `FULL`, and `ADAPTIVE` (incremental, but reinitialize when a change is big enough); the docs suggest incremental when fewer than about 5% of base rows change per refresh ([refresh docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh)).
- **BigQuery.** Incremental views read "only the changes from the base tables" and merge them with stored results at query time, so answers stay fresh even before a refresh; `max_staleness` (30 minutes to 3 days) lets queries skip that merge. The optimizer can reroute base-table queries to a matching view ([BigQuery docs](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)).
- **Databricks Enzyme.** Enzyme maintains views in Spark Declarative Pipelines from Delta row IDs and the change data feed, chooses incremental or full recompute per refresh from historical execution profiles, and commits provenance metadata in the same Delta transaction. On TPC-DI it incrementalized all eight datasets; its cost model chose correctly in 7 of 8 ([Yadav et al., SIGMOD 2026 companion](https://arxiv.org/pdf/2603.27775)). The VLDB 2026 demo reports roughly 50% less processing time per view on an e-commerce workload ([Chen et al.](https://www.vldb.org/pvldb/vol19/p4818-chen.pdf)). See [[Lakehouse Table Formats]] for the row-tracking and deletion-vector features this relies on.

### Dataflow Engines and Partial State

*Compile the view's query into a dataflow graph whose operators keep state and emit deltas. The view is the graph's output, always being maintained.*

Streaming databases (Materialize on differential dataflow, Feldera on DBSP, RisingWave) treat every view this way; their engines are covered in [[Stream Processing]] and their theory in [[Incremental Datalog and Differential Dataflow]]. The distributed-systems wrinkle is state size: a join view holds both inputs' state.

**Noria** (Gjengset et al., OSDI 2018) made state *partial*: operators start empty, fill on demand by sending "upqueries" to their ancestors, and evict entries under memory pressure like a cache. Partial state is used only where an upquery can be answered by an index lookup. On a real web application (Lobsters) it reached "5× higher load than a hand-optimized MySQL baseline", with eventual consistency once writes stop ([OSDI 2018](https://www.usenix.org/conference/osdi18/presentation/gjengset); [Morning Paper](https://blog.acolyer.org/2018/10/29/noria-dynamic-partially-stateful-data-flow-for-high-performance-web-applications/)). Its commercial descendant Readyset sits in front of Postgres and MySQL; its October 2026 release renamed its modes to pull-based and push-based caches, where "a push-based cache has every write pushed into the cached results as it happens" ([Readyset, Nov 2026](https://dev.to/readyset/october-product-update-2026-2mhm)). That is a materialized view marketed as a cache, the bridge to [[Caching and Invalidation]].

### Consistency of the View Itself

*A view can be eventually right and still show nonsense in between. Whether intermediate outputs are real states is the property to check before trusting a dashboard.*

Brandon's 2021 test moved $1 at a time between 10 accounts, 10 million times, and watched a view of the total balance, which should always be 0 ([Brandon, 2021](https://scattered-thoughts.net/writing/internal-consistency-in-streaming-systems/)):

| System | Final answer | Intermediate outputs |
|---|---|---|
| Differential dataflow / Materialize | Correct | Internally consistent: a single output of 0 |
| Flink Table API | Correct | 37,978,385 updates to the total, only 13,325 correct |
| ksqlDB | Correct | "None of the outputs are correct until the last" |
| Flink DataStream, hand-written | Correct | Internally consistent |

The cause is that a join or aggregate receives the debit and the credit of one transfer as separate events and emits after each. Fixing it means processing changes in timestamp order and only emitting once a timestamp is complete, which is what differential dataflow's frontiers do ([[Progress Tracking in Dataflows]]). Materialize states the goal as views that "can never go back in time" ([McSherry, 2020](https://materialize.com/blog/consistency/)) and now defaults to strict serializable reads, with serializable and bounded-staleness options and a preview of "real-time recency" that includes all upstream data visible when the query arrives ([Materialize docs](https://materialize.com/docs/reference/isolation-level/)). Snowflake's per-cycle snapshot consistency across a pipeline is the batch version of the same promise. See [[Consistency Models]] for the vocabulary and [[Isolation Testing]] for how such claims get checked.

## ***Where It Is Now***
---
*As of November 2026: incremental views are standard in warehouses and lakehouses, streaming databases sell views as their core product, and distributed key-value stores are still working out how to make server-side views trustworthy.*

- **Cassandra.** Views remain disabled by default and labelled experimental by vendors (Azure docs updated Aug 2026). CEP-48 passed its vote in 2025 with hot-path and backfill work in scope and repair deferred ([dev summary, Sep 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg26546.html)); it was one of the year's "big discussion threads" in the project's 2025 review. I found no release shipping it as of this note.
- **ScyllaDB.** 2025.4 (announced January 8 2026) says "Tablets now support Materialized Views", closing the last gap between tablets and vNodes ([ScyllaDB](https://www.scylladb.com/2026/01/08/announcing-scylladb-2025-4/)); synchronous view updates remain opt-in.
- **Postgres.** Core still refreshes only on demand; pg_ivm supports PostgreSQL 13 through 19 for in-transaction maintenance ([pg_ivm](https://github.com/sraoss/pg_ivm)).
- **Lakehouses.** Databricks published Enzyme at SIGMOD 2026 with a VLDB 2026 demo; Redshift added `CREATE MATERIALIZED VIEW ... USING ICEBERG` with manual incremental refresh, readable by Athena, Spark, Trino and Snowflake (Oct 5 2026). Views stored in an open format are a new kind of derived data: produced by one engine, consumed by many.
- **Streaming.** The Dataflow authors' 2026 retrospective argues streaming is becoming declared-freshness views ([[Stream Processing#Streaming Becomes Materialized Views|Stream Processing]]); Materialize offers strict serializable views by default.
- **Caches as views.** Readyset's push-based caches (Oct 2026) are incrementally maintained query results in front of Postgres and MySQL.

## ***Trade-offs & Open Problems***
---
*Every design trades write cost against freshness against the risk of silent drift, and the hardest open problem is detecting that drift cheaply.*

| Design | Write cost | Reader sees | Drift risk |
|---|---|---|---|
| Refresh on demand | None | Snapshot from last refresh | None, but stale |
| In-transaction (pg_ivm, transactional index) | High; serializes writers on the view | Exact current state | None |
| Async push (Cassandra, ScyllaDB, DynamoDB GSI) | Low; read-before-write on the base | Unbounded lag, per-row eventual | Real, and hard to detect |
| Dataflow engine | Engine-side, off the write path | Consistent timestamps (Materialize, Feldera) or eventual (many stream processors) | Low if the engine is deterministic and replays from a log |
| Declared lag (Snowflake, BigQuery, Enzyme) | Batch, scheduled | Consistent snapshot within the lag | Low; full refresh is the fallback |

- **Detecting drift across key orders.** Comparing base and view needs either a full scan of both or a hash structure that can be maintained under two partitionings. CEP-48's Merkle-over-view-ranges design is the most concrete public attempt, and it was deferred ([[Drift Detection for Derived Data#Comparing Across Key Orders|Comparing Across Key Orders]]). [[Set Reconciliation]] techniques that work on unordered sets are a possible direction; nobody has shown them on views at Cassandra scale.
- **Operators that don't incrementalize.** Median, `EXCEPT`, `MIN` under deletes and non-deterministic functions push engines back to full recompute. Cost-based switching (Snowflake `ADAPTIVE`, Enzyme) hides this but doesn't remove it; a large backfill still costs a full rebuild.
- **State size.** A join view keeps both inputs. Noria-style partial state, and RisingWave keeping its state in object storage ([[Stream Processing]]), bound memory at the cost of slow first reads.
- **Schema changes to views.** BigQuery won't let you change a view's query after creation ([docs](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)); most engines rebuild. Changing a view without a full backfill is the view-side version of [[Online Schema Change]].
- **Cross-system derived data.** A view stored as an Iceberg table and read by other engines has no shared notion of freshness or transaction boundaries beyond the table's snapshot; consumers must check snapshot metadata themselves ([[Lakehouse Table Formats]]).
- **Privacy and deletes.** Every derived copy must honor a delete in the source. Views maintained by delta rules do this automatically; caches, async views with orphans and exported snapshots don't ([[Change Data Capture#Trade-offs & Open Problems|CDC]]).

## ***Resources***
---
*Primary sources first: the founding papers, then each system's own docs or design notes, then analysis.*

**Papers**
- Blakeley, Larson, Tompa, [Efficiently Updating Materialized Views](https://dsf.berkeley.edu/cs286/papers/mvupdate-sigmod1986.pdf), SIGMOD 1986.
- Gupta, Mumick, Subrahmanian, [Maintaining Views Incrementally](https://researchr.org/publication/GuptaMS93), SIGMOD 1993.
- Gupta, Mumick, [Maintenance of Materialized Views: Problems, Techniques, and Applications](https://vldb.org/dblp/db/journals/debu/GuptaM95.html), IEEE Data Engineering Bulletin, 1995.
- Gjengset et al., [Noria: dynamic, partially-stateful data-flow for high-performance web applications](https://www.usenix.org/conference/osdi18/presentation/gjengset), OSDI 2018; [Morning Paper summary](https://blog.acolyer.org/2018/10/29/noria-dynamic-partially-stateful-data-flow-for-high-performance-web-applications/).
- Yadav et al., [Enzyme: Incremental View Maintenance for Data Engineering](https://arxiv.org/pdf/2603.27775), SIGMOD 2026 companion; Chen et al., [Enzyme demo](https://www.vldb.org/pvldb/vol19/p4818-chen.pdf), PVLDB 19.
- DBSP and differential dataflow: see [[Incremental Datalog and Differential Dataflow]] and [[Stream Processing]].

**Cassandra and ScyllaDB**
- Ben Slater, [Apache Cassandra Materialized View and Instaclustr Support](https://www.instaclustr.com/blog/apache-cassandra-materialized-view-instaclustr-support/), Nov 2017; [CASSANDRA-13959](https://issues.apache.org/jira/browse/CASSANDRA-13959).
- Microsoft, [Materialized views in Azure Managed Instance for Apache Cassandra](https://learn.microsoft.com/en-us/azure/managed-instance-apache-cassandra/materialized-views), updated Aug 2026.
- Cassandra dev list, CEP-48: [proposal](https://go.mail-archive.com/dev@cassandra.apache.org/msg25775.html), [McKenzie on bi-directional entropy](https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html), [repair via Merkle trees](https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html), [repair split out](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html), [vote passed summary](https://go.mail-archive.com/dev@cassandra.apache.org/msg26546.html).
- ScyllaDB, [Materialized Views design wiki](https://github.com/scylladb/scylladb/wiki/Materialized-Views), [docs](https://docs.scylladb.com/manual/master/features/materialized-views.md), [2025.4 announcement](https://www.scylladb.com/2026/01/08/announcing-scylladb-2025-4/).

**Databases and warehouses**
- PostgreSQL, [REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html); [pg_ivm](https://github.com/sraoss/pg_ivm).
- ClickHouse, [Incremental materialized views](https://clickhouse.com/docs/materialized-view/incremental-materialized-view).
- Google, [BigQuery materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro).
- Snowflake, [Dynamic table refresh modes](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh), [Target lag](https://docs.snowflake.com/en/user-guide/dynamic-tables-target-lag).
- AWS, [Redshift Iceberg materialized views](https://aws.amazon.com/about-aws/whats-new/2026/10/redshift-iceberg-materialized-views), Oct 2026.
- Readyset, [October 2026 product update](https://dev.to/readyset/october-product-update-2026-2mhm).

**Consistency of derived views**
- Martin Kleppmann, [Designing Data-Intensive Applications, Part III: Derived Data](https://oreilly.com/library/view/designing-data-intensive-applications/9781491903063/part03.html).
- Frank McSherry, [Consistency Guarantees in Data Streaming](https://materialize.com/blog/consistency/), Mar 2020; Materialize, [Isolation levels](https://materialize.com/docs/reference/isolation-level/).
- Jamie Brandon, [Internal consistency in streaming systems](https://scattered-thoughts.net/writing/internal-consistency-in-streaming-systems/), Apr 2021.

## ***Related Notes***
---
*Where views meet change streams, indexes, repair and the incremental-computation theory in the Compilers area.*

- [[Progress Tracking in Dataflows]] — How a frontier proves a timestamp is complete; Materialize's read and write frontiers.
- [[Event Sourcing and CQRS]] — Projections in event sourcing are materialized views over the event log, rebuilt by replay.
- [[Change Data Capture]] — Deriving views outside the database from a change stream; the table/log duality.
- [[Stream Processing]] — Streaming engines as view maintainers; declared freshness.
- [[Secondary Indexes]] — A global index is the simplest view; same async-drift problem.
- [[Logs and Streaming]] — The log that derived data is rebuilt from.
- [[Anti-Entropy and Repair]] — Merkle-tree repair, and why it doesn't see orphaned view rows.
- [[Leaderless Consensus]] — Accord, one candidate for consistent Cassandra views.
- [[Online Schema Change]] — Backfilling a new index or view while writes continue.
- [[Lakehouse Table Formats]] — Row tracking, change feeds and Iceberg-stored views.
- [[Consistency Models]] — Vocabulary for what a view reader is promised.
- [[Isolation Testing]] — Checking consistency claims like those above.
- [[Distributed Transactions]] — What in-transaction view maintenance costs across shards.
- [[Set Reconciliation]] — Efficient set comparison, a possible route to view repair.
- [[Drift Detection for Derived Data]] — How to notice a view, index or cache has drifted: snapshot diffs, two-way scrutiny, sampling.
- [[Caching and Invalidation]] — Caches as unmanaged materialized views: look-aside races, CDC invalidation, markers and read-your-writes.
- [[Incremental Computation]] — The general theory, including DBSP.
- [[Incremental Datalog and Differential Dataflow]] — Recursive views: DRed, differential dataflow, DBSP.
- [[Watermarks and Late Data]] — When a streaming view's window is final, and how late corrections reach it.
- [[Probabilistic Sketches]] — Storing HLL, theta and KLL sketches as partial results so distinct counts and percentiles roll up.
- [[HTAP and Workload Isolation]] — Columnar copies of operational tables, kept fresh from the log for analytics.
