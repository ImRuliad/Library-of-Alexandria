---
tags:
  - distributed-systems
  - streaming
  - lakehouse
  - iceberg
  - kafka
  - storage-unification
status: complete
sources:
  - https://jack-vanlightly.com/blog/2025/8/21/a-conceptual-model-for-storage-unification
  - https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg
  - https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered
  - https://www.warpstream.com/blog/the-case-for-an-iceberg-native-database-why-spark-jobs-and-zero-copy-kafka-wont-cut-it
  - https://www.warpstream.com/blog/warpstream-tableflow-is-now-generally-available
  - https://docs.confluent.io/cloud/current/topics/tableflow/overview.html
  - https://confluent.io/blog/tableflow-is-now-generally-available
  - https://docs.redpanda.com/streaming/current/manage/iceberg/about-iceberg-topics.md
  - https://www.redpanda.com/blog/redpanda-25-1-iceberg-topics-ga
  - https://www.automq.com/blog/automq-kafka-to-iceberg-table-topic
  - https://aiven.io/blog/iceberg-topics-for-apache-kafka-zero-etl-zero-copy
  - https://streamnative.io/blog/from-streams-to-lakestreams
  - https://www.vldb.org/pvldb/vol18/p5184-guo.pdf
  - https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/
  - https://fluss.apache.org/blog/unified-streaming-lakehouse/
  - https://github.com/tabular-io/iceberg-kafka-connect/blob/main/docs/design.md
  - https://aws.amazon.com/about-aws/whats-new/2026/07/aws-msk-streaming-tables-for-apache-iceberg
  - https://aws.amazon.com/blogs/big-data/deliver-apache-kafka-data-to-streaming-tables-for-apache-iceberg-with-amazon-msk-express-brokers/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Streams and Tables Want Different Shapes|Streams and Tables Want Different Shapes]]
    - [[#Materialization, Shared Tiering and Table-Native Storage|Materialization, Shared Tiering and Table-Native Storage]]
    - [[#Commit Interval, Freshness and Small Files|Commit Interval, Freshness and Small Files]]
    - [[#Exactly Once Across Two Systems|Exactly Once Across Two Systems]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Connector Sinks|Connector Sinks]]
    - [[#Managed Materializers|Managed Materializers]]
    - [[#Broker-Written Tables|Broker-Written Tables]]
    - [[#Shared Tiering - Aiven Iceberg Topics|Shared Tiering - Aiven Iceberg Topics]]
    - [[#Table-Native Streams - Ursa and Lakestream|Table-Native Streams - Ursa and Lakestream]]
    - [[#Streaming Storage With Lake Tiering - Fluss|Streaming Storage With Lake Tiering - Fluss]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*"Streams as lakehouse tables" means a Kafka-style topic is also queryable as an Iceberg or Delta table without a hand-built pipeline. The real choice is whether the table is a second copy kept in step with the log, or the log's own storage.*

- **The goal:** produce once, then read the same data as a stream (Kafka consumers, Flink) and as a table (Spark, Trino, Snowflake), with minutes or less between the two and no team owning a fragile ETL job.
- **Three designs** ([Vanlightly, Aug 2025](https://jack-vanlightly.com/blog/2025/8/21/a-conceptual-model-for-storage-unification)): *materialization* writes a separate table copy (Confluent and WarpStream Tableflow, MSK streaming tables, Redpanda Iceberg Topics); *shared tiering* makes the tiered copy of the log an Iceberg table that brokers also read back (Aiven Iceberg Topics); *table-native* streams commit everything into the table after a short write-ahead log (StreamNative Ursa and Lakestream).
- **The physics:** one commit per interval means freshness and file size move together. Commit every minute and you get small files and many snapshots; commit every five minutes, as Tableflow does, and the table lags five minutes ([[Lakehouse Table Formats#Optimistic Concurrency and Its Ceiling|commit ceiling]]).
- **The core argument against one copy:** streams need offset order and tables need business-key layout, so "you can't have both in a single physical layout"; building Parquet also costs "at least an order of magnitude more CPU" than copying a log segment ([Vanlightly, Nov 2025](https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered), quoting WarpStream).
- **Now (Dec 2026):** every major streaming vendor ships a topic-to-table feature; AWS added one to MSK Express in July 2026; StreamNative launched the table-native Lakestream in April 2026; Apache Kafka itself has no accepted proposal, and Aiven deliberately filed none for its zero-copy design.

## ***The Problem***
---
*Analytics wants event data in tables; operations want it in a log. Keeping two copies by hand costs a pipeline, a second bill and a lag, and the two copies drift.*

The usual setup before 2024: producers write to Kafka, and a Spark job or a Kafka Connect sink copies topics into a lakehouse table every so often. WarpStream's co-founder lists what goes wrong ([WarpStream, Sep 2025](https://www.warpstream.com/blog/the-case-for-an-iceberg-native-database-why-spark-jobs-and-zero-copy-kafka-wont-cut-it)):

| Problem | Why it happens |
|---|---|
| **Latency of hours to days** | Batch jobs run on a schedule |
| **Small files** | Micro-batches shorten the lag but write one small file per partition per batch |
| **Writer conflicts** | Ingestion and compaction both commit to the same table and retry against each other ([[Lakehouse Table Formats#Conflict Detection and Retry\|conflict retry]]) |
| **Maintenance spikes** | Daily compaction concentrates work; WarpStream estimates a one-hour compaction window needs about 24x the ingestion compute |
| **Schema drift** | Producers change a schema in the registry; the job breaks or silently drops a field |
| **Many background jobs** | Snapshot expiry, orphan-file cleanup and compaction each become a separate job |

The deeper issue is that [[Lakehouse Table Formats|Iceberg]] is a specification, not a running service: someone has to be the "database" that writes, commits, compacts and expires. The products in this note are attempts to make the streaming system, or a service next to it, be that database.

## ***Foundations***
---
*Four ideas explain every design: streams and tables want different physical layouts, there are only a few ways to arrange the copies, the commit interval trades freshness for file count, and exactly-once needs the table's commit and the stream's offsets to move together.*

### Streams and Tables Want Different Shapes

---

*A log is ordered by arrival and kept by time; a table is laid out by the columns people filter on and kept by snapshot. Each layout is a bad fit for the other's readers.*

| Property | Stream (Kafka topic) | Table (Iceberg, Delta) |
|---|---|---|
| Order | Offset order per partition | Partitioned and sorted by business fields (date, region, customer) |
| Format | Row-oriented record batches | Columnar Parquet |
| Partitioning | Chosen for throughput and consumer parallelism | Chosen for query pruning |
| Retention | Typically "a few days, or up to a month" ([Vanlightly](https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg)) | Months to years, expired by snapshot |
| Updates | Append, or compaction by key | Row-level deletes and merges |
| Schema | Per record, by registry ID | One table schema with evolution rules |

Vanlightly names the two orders: *stream order* (arrival time), which a Flink job needs when it bootstraps from history and then switches to live data, and *batch order* (by business values), which Spark needs to prune files. A batch-ordered table read as a stream comes back scrambled, and restoring order means a large sort ([Vanlightly, Nov 2025](https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered)). This is the same tension as [[Partitioning]] for writes versus partitioning for reads.

### Materialization, Shared Tiering and Table-Native Storage

---

*There are three ways to get from a log to a table, and they differ in how many copies exist and who owns them.*

Vanlightly's terms ([Aug 2025](https://jack-vanlightly.com/blog/2025/8/21/a-conceptual-model-for-storage-unification)):

- **Internal tiering:** the log's own cold storage (Kafka tiered storage), readable only by the log. Not a table.
- **Materialization:** a second system gets its own copy in its own format; the source never reads it back. Two copies persist.
- **Shared tiering:** one tier serves both systems, a hybrid of tiering and materialization. Tiering Kafka into Iceberg is the example.

To these, StreamNative adds a fourth arrangement, which this note calls **table-native**: a short write-ahead log takes the write, and the table *is* the stream's durable storage from then on ([StreamNative, Apr 2026](https://streamnative.io/blog/from-streams-to-lakestreams)).

```mermaid
flowchart TB
    subgraph M["Materialization (Tableflow, MSK, Redpanda, Connect)"]
        P1[Producer] --> L1[(Log storage)] --> J1[Converter] --> T1[(Iceberg table)]
        L1 --> K1[Kafka consumers]
        T1 --> Q1[SQL engines]
    end
    subgraph S["Shared tiering (Aiven Iceberg Topics)"]
        P2[Producer] --> L2[(Broker disks, recent)] -- "segment closes" --> T2[(Iceberg table = tiered log)]
        L2 --> K2[Kafka consumers]
        T2 -- "rebuild batches" --> K2
        T2 --> Q2[SQL engines]
    end
    subgraph N["Table-native (Ursa, Lakestream)"]
        P3[Producer] --> W3[(Write-ahead log)] -- "commit" --> T3[(Iceberg or Delta table)]
        T3 --> K3[Kafka consumers]
        T3 --> Q3[SQL engines]
    end
```

His conclusion: shared tiering is only sane when the primary system owns the table and everyone else treats it as read-only, and materialization is often easier because "data duplication avoidance is certainly a key consideration, but by no means always the most important" ([Vanlightly, Aug 2025](https://jack-vanlightly.com/blog/2025/8/21/a-conceptual-model-for-storage-unification)).

### Commit Interval, Freshness and Small Files

---

*Every design commits to the table in rounds. The round length sets how stale the table is and how big its files are, and you can't improve one without hurting the other except by compacting afterwards.*

A converter that commits every $T$ seconds, with $W$ writers (or table partitions) each producing one file per commit, at compressed ingest rate $R$ bytes per second:

$$
\text{freshness} \approx T + t_c, \qquad
\text{commits/day} = \frac{86{,}400}{T}, \qquad
\text{files/day} \approx \frac{86{,}400}{T}\, W, \qquad
\bar{s} \approx \frac{R\,T}{W}
$$

*In words:* the table is about one interval plus one commit behind the stream; halving the interval doubles both the snapshots and the files, and halves each file's size.

*Worked example (illustrative arithmetic):* $R = 20$ MB/s of Parquet, $W = 12$ writers.

| Interval $T$ | Freshness | Commits/day | Files/day | Average file |
|---|---|---|---|---|
| 10 s | ~10 s | 8,640 | 103,680 | ~17 MB |
| 60 s | ~1 min | 1,440 | 17,280 | 100 MB |
| 300 s (Tableflow's ~5 min) | ~5 min | 288 | 3,456 | 500 MB |

Query engines prefer files in the hundreds of megabytes, and every snapshot adds metadata, so the 10-second row needs aggressive compaction and snapshot expiry. One commit also costs several object writes plus a catalog swap, which caps a single table at a few to tens of commits per second ([[Lakehouse Table Formats#Optimistic Concurrency and Its Ceiling|Lakehouse Table Formats]]). That is why products land at one to five minutes, and why Ursa batches 100 to 1,000 files into one commit ([Ursa, VLDB 2025](https://www.vldb.org/pvldb/vol18/p5184-guo.pdf), via [[Diskless Streaming]]).

### Exactly Once Across Two Systems

---

*A record must appear in the table once even if the converter crashes. The trick is to store the stream position inside the same atomic step that publishes the files.*

Two writes have to agree: the table commit (new files become visible) and the stream position (how far the converter has read). If they are separate, a crash between them either loses data or duplicates it. The Iceberg Kafka Connect sink, designed at Tabular and now in Apache Iceberg, solves this with a coordinator and a *control topic* ([design doc](https://github.com/tabular-io/iceberg-kafka-connect/blob/main/docs/design.md)):

```mermaid
sequenceDiagram
    participant W as Workers (one per task)
    participant CT as Control topic
    participant C as Coordinator (task with partition 0)
    participant I as Iceberg catalog
    C->>CT: begin commit
    CT->>W: begin commit
    W->>W: close open data files
    W->>CT: data-files event + source offsets<br/>(in one Kafka transaction)
    CT->>C: data-files events (committed reads only)
    C->>I: append / row-delta snapshot,<br/>summary holds control-topic offset
    I-->>C: committed
```

- Workers commit their *source* offsets to a sink-owned consumer group in the same Kafka transaction that publishes their file list, so "files written" and "input consumed" advance together.
- The coordinator stores the control-topic offset it has consumed as a property in the Iceberg snapshot summary. On restart it reads that property and skips events it already committed, so the table commit and the control-topic position also advance together.

*Worked example:* a worker writes files covering partition 0 up to offset 1,000 and sends them with offset 1,000 in one transaction. The coordinator commits snapshot 42 whose summary records control-topic offset 77. It crashes before its next round. On restart it reads "77" from snapshot 42 and ignores the already-committed event at 77; the worker resumes from offset 1,001. Files written after 1,000 but never committed become orphans for table maintenance to delete. The design doc notes that zombie fencing was not yet implemented, so a long GC pause could still duplicate data in rare cases.

Broker-integrated designs do the same thing internally: AutoMQ binds a per-topic coordinator to partition 0 and runs a worker per partition ([AutoMQ, Jul 2025](https://www.automq.com/blog/automq-kafka-to-iceberg-table-topic)), and MSK claims "exactly-once delivery semantics" without publishing the mechanism ([AWS, Jul 2026](https://aws.amazon.com/blogs/big-data/deliver-apache-kafka-data-to-streaming-tables-for-apache-iceberg-with-amazon-msk-express-brokers/)).

## ***How We Got Here***
---
*Copies by batch job came first, then connectors, then managed "topic to table" services from 2024; zero-copy and table-native designs followed in 2025 and 2026, along with a sharp public argument about whether one copy is worth it.*

```mermaid
timeline
    2023-24 : Iceberg Kafka Connect sink (Tabular, later Apache Iceberg)
    2025 : Tableflow GA (Mar 19) : Redpanda Iceberg Topics GA (Apr 7) : AutoMQ Table Topic (Jul) : Aiven Iceberg Topics, zero-copy (Aug 14) : Ursa, VLDB best industry paper
         : Vanlightly argues against zero-copy (Oct)
    2026 : WarpStream Tableflow GA (Feb 2) : Lakestream and Ursa for Kafka (Apr 7) : MSK Express streaming tables (Jul 30) : Fluss graduates (Aug 6)
```

**Connectors.** The Iceberg Kafka Connect sink gave teams exactly-once delivery into Iceberg without Spark, but left compaction, expiry and schema mapping to them.

**Managed materializers (2024 to 2026).** Confluent's Tableflow, GA March 19, 2025, materializes topics as Iceberg and Delta tables inside Confluent Cloud ([Confluent](https://confluent.io/blog/tableflow-is-now-generally-available); [[Change Data Capture]]). WarpStream shipped its own Tableflow, GA February 2, 2026, which reads from "whatever existing Kafka-compatible cluster that you already have" ([WarpStream](https://www.warpstream.com/blog/warpstream-tableflow-is-now-generally-available)). AWS added streaming tables to MSK Express brokers on July 30, 2026 ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-msk-streaming-tables-for-apache-iceberg)).

**Brokers that write tables (2025).** Redpanda made Iceberg Topics GA in 25.1 on April 7, 2025 ([Redpanda](https://www.redpanda.com/blog/redpanda-25-1-iceberg-topics-ga)); AutoMQ added Table Topic in 2025.

**One copy (2025 to 2026).** Aiven put Iceberg into Kafka's tiered-storage plugin in August 2025 ([Aiven](https://aiven.io/blog/iceberg-topics-for-apache-kafka-zero-etl-zero-copy)). StreamNative's Ursa paper won VLDB 2025's best industry paper, and in April 2026 it launched Lakestream ([StreamNative](https://streamnative.io/blog/from-streams-to-lakestreams)). Fluss, a streaming store that tiers into lake formats, became a top-level Apache project on August 6, 2026 ([[Stream Processing]]).

**The argument.** In October 2025 Vanlightly, who works at Confluent, wrote "Why I'm not a fan of zero-copy Apache Kafka-Apache Iceberg" ([post](https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg)); WarpStream, also part of Confluent, made the CPU-cost case a month earlier. Aiven and StreamNative argue the other side by shipping one-copy designs.

## ***How It Works***
---
*Six families, from "a job copies the data" to "the table is the stream". Each answers who writes Parquet, who commits, and whether Kafka consumers ever read the table.*

### Connector Sinks

---

*A Kafka Connect cluster reads topics and commits to Iceberg on a timer. Simple to reason about, but everything around the commit is yours.*

Workers write data files through the Iceberg writer API; a coordinator (the task holding partition 0 of the first topic) commits on an interval, as in [[#Exactly Once Across Two Systems|the protocol above]]. Files a worker wrote that never make it into a commit become orphans ([design doc](https://github.com/tabular-io/iceberg-kafka-connect/blob/main/docs/design.md)). Compaction, snapshot expiry and orphan cleanup are separate jobs, which is the gap the products below fill.

### Managed Materializers

---

*A service outside the brokers reads the topic, writes Parquet, commits and maintains the table. Two copies, one owner per copy.*

**Confluent Tableflow** ([docs](https://docs.confluent.io/cloud/current/topics/tableflow/overview.html)):
- Materializes topics or Flink tables as Iceberg (Confluent-managed or your own bucket) or Delta Lake (your bucket only). Both key and value need a schema; Schema Registry is the source of truth, and schemaless topics aren't supported.
- Publishes "approximately every 5 minutes", sooner for high-throughput topics.
- Compacts small files and keeps between 10 and 100 snapshots, not configurable.
- Handles added columns and widened types automatically; dropped columns aren't supported.
- Ships its own Iceberg REST catalog and syncs to Glue, Unity Catalog, Polaris and Snowflake Open Catalog (custom storage only). Flink can read Tableflow tables only as snapshots, not as streams.
- Vanlightly notes it keeps the stream-ordered copy in Kora and lets the Iceberg copy be batch-ordered, at the cost of storing both ([Nov 2025](https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered)).

**WarpStream Tableflow** ([GA post](https://www.warpstream.com/blog/warpstream-tableflow-is-now-generally-available)): the same stateless Agent binary as WarpStream's Kafka, autoscaling, writing tables into your bucket from any Kafka-compatible cluster. It applies stateless transforms at ingest (Bento), supports flexible partitioning, and runs snapshot expiry, orphan cleanup and compaction itself.

**Amazon MSK streaming tables** ([AWS blog](https://aws.amazon.com/blogs/big-data/deliver-apache-kafka-data-to-streaming-tables-for-apache-iceberg-with-amazon-msk-express-brokers/)): built into MSK Express brokers, writing read-only Iceberg tables to S3 Tables or ordinary S3 buckets, registered in Glue, with schemas from Glue Schema Registry. AWS describes "minute-level data freshness", inline compaction during ingestion, built-in write coordination, exactly-once delivery and up to 10 GB/s, and claims up to 60% lower ingestion and delivery cost than self-managed setups ([announcement](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-msk-streaming-tables-for-apache-iceberg)).

### Broker-Written Tables

---

*The brokers that store the log also write Parquet and commit it, so there's no separate service, but the table is still a second copy with its own retention.*

**Redpanda Iceberg Topics** ([docs](https://docs.redpanda.com/streaming/current/manage/iceberg/about-iceberg-topics.md)):
- Turned on per topic with `redpanda.iceberg.mode`: `key_value` (metadata columns plus a binary value), `value_schema_id_prefix` (table follows the record's registered schema), `value_schema_latest`, or `disabled` (the default). Needs Tiered Storage and an enterprise license.
- Brokers write Parquet to object storage *alongside* the tiered log segments, so this is materialization by the broker.
- Kafka retention and table retention are independent: the table stays queryable after the topic's data expires, until the topic is deleted (`iceberg_delete`, `redpanda.iceberg.delete`) or rows are deleted with a query engine.
- Writes Iceberg v2; supports an external REST catalog or a catalog in the same bucket; has a dead-letter table for records that don't fit; doesn't backfill existing data when turned on. Commit lag (records in Parquet but not yet in the catalog) is visible per partition through `GetIcebergStatus`.

**AutoMQ Table Topic** ([AutoMQ, Jul 2025](https://www.automq.com/blog/automq-kafka-to-iceberg-table-topic)): enabled with `automq.table.topic.enable`. A worker per partition converts records to Parquet and uploads them; one coordinator per topic, bound to partition 0, commits, which limits conflicts and metadata growth. It rejects records that don't match the registered schema, follows schema changes, supports upserts by key using Iceberg delete files, and supports REST, Glue, Nessie and Hive catalogs. The post doesn't say whether stream storage and the table share files.

### Shared Tiering - Aiven Iceberg Topics

---

*Aiven makes Kafka's tiered copy an Iceberg table. Recent data stays on broker disks; once a segment closes, its tiered form is Parquet, and brokers rebuild Kafka batches from Parquet for consumers that read old data.*

How it works ([Aiven, Aug 14, 2025](https://aiven.io/blog/iceberg-topics-for-apache-kafka-zero-etl-zero-copy)):

1. Closed segments are tiered through the existing Remote Storage Manager plugin, but with `rsm.config.segment.format=iceberg` the plugin writes Parquet and commits it to an Iceberg catalog instead of uploading the segment.
2. A manifest in object storage maps each Kafka segment to Parquet files and byte offsets.
3. A consumer reading old offsets gets record batches that the broker rebuilds from those Parquet files; Trino, Spark and Flink read the same files as a table.

About 3,000 lines in the plugin, no client changes. The RSM is the only writer while data is under Kafka retention; compaction and snapshot expiry happen outside Kafka after handoff. Status at launch: beta, S3-compatible storage only, with schema evolution and transactions still to come; it's Apache-2.0 licensed. Aiven chose not to file a KIP, pointing to the stalled KIP-69 as what happens to proposals in this area.

**Why Vanlightly objects** ([Oct 2025](https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg)):

| Objection | Explanation |
|---|---|
| Layout conflict | Lagging consumers want offset-ordered files; analysts want business-key layout. A lagging consumer served from an analytics layout touches many files |
| Compute | Parquet costs far more to build than copying a segment, and brokers must convert back on read; storage savings go to compute |
| Schema | An "uber-schema" keeps every field ever seen and grows sparse; migrating forward changes what Kafka replays, which hurts audit fidelity. CDC topics need a MERGE, which is a copy anyway |
| Retention | Kafka retention is short, so the duplication saved is small, and the two systems' retention gets coupled |
| Ownership | Kafka becomes a lakehouse maintainer; who is on call for compaction is unclear |

### Table-Native Streams - Ursa and Lakestream

---

*StreamNative's engine acknowledges producers from a write-ahead log, then commits the data into Iceberg or Delta tables that are the stream's long-term storage. Kafka consumers and SQL engines read the same table.*

**Ursa** (VLDB 2025 best industry paper) is leaderless: brokers write shared WAL objects, Oxia assigns offsets, and a compaction service turns WAL objects into Parquet files committed to Iceberg or Delta Lake in batches of 100 to 1,000 files per commit. In its two-hour test, 180 GB of compressed input became about 2,597 Parquet files totaling 55 GB ([Ursa, VLDB 2025](https://www.vldb.org/pvldb/vol18/p5184-guo.pdf); details in [[Diskless Streaming]]).

**Lakestream** (April 7, 2026) is the product architecture around it ([StreamNative](https://streamnative.io/blog/from-streams-to-lakestreams)):

- **Data layer:** a leaderless, diskless WAL gives sub-second producer acks; data is then committed to object storage as Parquet in Iceberg or Delta tables.
- **Metadata layer:** a "Lakestream Catalog" with a `catalog.namespace.stream` hierarchy, federating with Unity Catalog and Snowflake Horizon.
- **Protocol layer:** stateless Kafka, Pulsar, REST and gRPC servers over the same storage.

StreamNative states that "every stream is simultaneously a table" and the data "was a lakehouse table from the moment it was committed". The post doesn't give a commit-to-query delay or say how the table's layout serves offset-ordered replay, which is exactly where Vanlightly's layout objection bites. StreamNative says it will open-source Ursa and core Lakestream components "in the coming months".

### Streaming Storage With Lake Tiering - Fluss

---

*Fluss keeps recent data in its own columnar streaming store and tiers older data into a lake format; queries can union the two so readers see fresh and historical data together.*

- A Flink-based tiering service continuously writes Fluss tables into Paimon, Iceberg, Hudi or Lance (`table.datalake.format`); `table.datalake.freshness` sets the maximum lag, default 3 minutes ([Fluss docs](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/)).
- After Fluss expires its own log data, that history stays readable through the lake table.
- Fluss and Paimon bucket data with the same algorithm, so a Fluss bucket maps to one Paimon bucket and tiering needs no shuffle. In Flink, `SELECT * FROM orders` *union-reads* Fluss and the lake together, while `orders$lake` reads only the lake; data is visible in seconds on the Fluss side instead of waiting for a checkpoint-driven lake commit ([Fluss blog, Jan 2025](https://fluss.apache.org/blog/unified-streaming-lakehouse/)).

Vanlightly reads Fluss as the one-copy, stream-ordered choice: cheap streaming bootstrap, weaker pruning for batch queries ([Nov 2025](https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered)).

### The Systems Side by Side

---

*They split on copies, on who commits, and on whether stream readers ever touch the table.*

| System | Design | Who writes the table | Copies | Kafka consumers read the table? | Stated freshness |
|---|---|---|---|---|---|
| Iceberg Kafka Connect sink | Materialization | Connect workers, one coordinator | 2 | No | Commit interval (configurable) |
| Confluent Tableflow | Materialization | Confluent service | 2 | No | ~5 min |
| WarpStream Tableflow | Materialization | WarpStream Agents in your cloud | 2 | No | Not stated |
| MSK streaming tables | Materialization | MSK Express brokers | 2 | No | Minutes |
| Redpanda Iceberg Topics | Materialization by brokers | Brokers | 2 (table beside tiered segments) | No | Not stated; lag visible per partition |
| AutoMQ Table Topic | Broker-integrated | Per-partition workers, coordinator on partition 0 | Not stated | Not stated | Not stated |
| Aiven Iceberg Topics | Shared tiering | Tiered-storage plugin | 1 for tiered data, plus recent segments on disk | Yes, for old offsets | After segment close |
| Ursa / Lakestream | Table-native | Compaction service after WAL | 1 after commit, plus WAL | Yes | Not stated |
| Fluss | Streaming store + lake tiering | Flink tiering service | Overlap until Fluss expires data | Union read in Flink | Lake: 3 min default |

## ***Where It Is Now***
---
*As of December 2026, topic-to-table is a standard feature of every streaming platform, and the market has mostly picked materialization; one-copy designs exist but remain young.*

- **Materialization is the mainstream.** Confluent and WarpStream (both under IBM since it closed its Confluent purchase in March 2026; see [[Logs and Streaming]]), AWS MSK (July 2026) and Redpanda all keep a separate table copy and run its maintenance for you.
- **AWS joined at the platform level.** MSK Express writes straight into S3 Tables, with inline compaction and up to 10 GB/s, so on AWS the "who maintains the table" question can now be answered by the cloud provider ([AWS, Jul 2026](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-msk-streaming-tables-for-apache-iceberg)).
- **One-copy designs are shipping but early.** Aiven's Iceberg Topics launched as a beta in August 2025 with schema evolution and transactions pending; StreamNative launched Lakestream commercially in April 2026 with open-sourcing promised. This note found no independent benchmark or correctness analysis of either.
- **Upstream Apache Kafka has no topic-to-table feature or accepted KIP**; its 2026 storage work went into diskless topics instead ([[Diskless Streaming]]).
- **Fluss graduated** to a top-level Apache project on August 6, 2026 and supports Iceberg, Paimon, Hudi and Lance as lake formats ([[Stream Processing]]).
- **The table side keeps moving.** Iceberg 1.12 (September 30, 2026) made v3 types usable across engines, and v4's one-file commits, which would make frequent streaming commits cheaper, are still a draft ([[Lakehouse Table Formats]]).

## ***Trade-offs & Open Problems***
---
*One copy saves storage and pays in CPU, layout and coupling; two copies pay in storage and in keeping them consistent. Freshness below a minute is still expensive in every design.*

| Choice | Gain | Cost |
|---|---|---|
| Materialization | Each copy gets its ideal layout; clear ownership; stream fidelity kept | Two storage bills; table lags by the commit interval; two retention policies |
| Shared tiering | One copy of tiered data; no connector | Parquet built on brokers; consumers of old data read rebuilt batches; schema and retention coupled; Kafka maintains a lakehouse table |
| Table-native | One durable copy after a short WAL; any protocol can read the table | Offset-ordered replay from an analytics layout; vendor-specific engine; young |
| Short commit interval | Fresher table | More files and snapshots; more compaction; hits the per-table commit ceiling |
| Long commit interval | Big files, few snapshots | Staler table |
| Union read (Fluss) | Fresh plus historical in one query | Only in engines that understand both tiers |

Open problems:

- **Sub-minute freshness at sane file sizes.** Every product commits in rounds of one to five minutes. Getting lower needs cheaper commits (Iceberg v4 one-file commits, catalog-inlined commits) or a union read over a fresh tier.
- **Schema fidelity.** A table has one schema; a topic can carry records under many schema versions. Uber-schemas grow sparse, and migrating forward rewrites history ([Vanlightly](https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg)). Tableflow, for example, can't follow a dropped column.
- **CDC and upserts.** Turning a changelog into a current-state table needs deletes and merges (AutoMQ's upserts, [[Change Data Capture]], [[Materialized Views and Derived Data]]), which turns "zero-copy" into a copy again.
- **Deletes and privacy.** A record deleted from a topic by compaction may live on in the table for years under its own retention; erasure requests must reach both.
- **Who owns maintenance.** Compaction and expiry either run inside the streaming system (shared tiering) or in a second system that must not fight the writer ([[Lakehouse Table Formats#Conflict Detection and Retry|conflict retry]]).
- **Correctness evidence.** None of these products has a public Jepsen-style analysis found by this note; exactly-once rests on designs like the [[#Exactly Once Across Two Systems|control-topic protocol]], whose own doc admits a rare duplicate case without zombie fencing.

## ***Resources***
---
*Read Vanlightly's three posts for the model and the argument, the Iceberg Kafka Connect design for exactly-once, then each vendor's docs for the concrete choices.*

**Analysis**
- [A Conceptual Model for Storage Unification](https://jack-vanlightly.com/blog/2025/8/21/a-conceptual-model-for-storage-unification): Jack Vanlightly, Aug 2025. Internal tiering, shared tiering, materialization.
- [Why I'm not a fan of zero-copy Apache Kafka-Apache Iceberg](https://jack-vanlightly.com/blog/2025/10/15/why-im-not-a-fan-of-zero-copy-apache-kafka-apache-iceberg): Jack Vanlightly, Oct 2025.
- [How Would You Like Your Iceberg Sir? Stream or Batch Ordered?](https://jack-vanlightly.com/blog/2025/11/5/how-would-you-like-your-iceberg-sir-stream-or-batch-ordered): Jack Vanlightly, Nov 2025.
- [The Case for an Iceberg-Native Database](https://www.warpstream.com/blog/the-case-for-an-iceberg-native-database-why-spark-jobs-and-zero-copy-kafka-wont-cut-it): Richard Artoul, WarpStream, Sep 2025 (vendor).

**Papers and design docs**
- [Ursa: A Lakehouse-Native Data Streaming Engine for Kafka](https://www.vldb.org/pvldb/vol18/p5184-guo.pdf): PVLDB 18, VLDB 2025 best industry paper.
- [Iceberg Kafka Connect design](https://github.com/tabular-io/iceberg-kafka-connect/blob/main/docs/design.md): Tabular. Control topic, coordinator, exactly-once.

**From the builders**
- [Tableflow in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/overview.html) and [Tableflow is GA](https://confluent.io/blog/tableflow-is-now-generally-available): Confluent, Mar 2025.
- [WarpStream Tableflow is GA](https://www.warpstream.com/blog/warpstream-tableflow-is-now-generally-available): WarpStream, Feb 2026.
- [About Iceberg Topics](https://docs.redpanda.com/streaming/current/manage/iceberg/about-iceberg-topics.md) and [Redpanda 25.1: Iceberg Topics GA](https://www.redpanda.com/blog/redpanda-25-1-iceberg-topics-ga): Redpanda, Apr 2025.
- [Stream Kafka Topic to the Iceberg Tables with Zero-ETL](https://www.automq.com/blog/automq-kafka-to-iceberg-table-topic): AutoMQ, Jul 2025.
- [Iceberg Topics for Apache Kafka](https://aiven.io/blog/iceberg-topics-for-apache-kafka-zero-etl-zero-copy): Aiven, Aug 2025.
- [From Streams to Lakestreams](https://streamnative.io/blog/from-streams-to-lakestreams): StreamNative, Apr 2026.
- [Fluss lakehouse storage](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/) and [Unified streaming lakehouse](https://fluss.apache.org/blog/unified-streaming-lakehouse/): Apache Fluss, Jan 2025.
- [MSK Express streaming tables announcement](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-msk-streaming-tables-for-apache-iceberg) and [AWS Big Data Blog walkthrough](https://aws.amazon.com/blogs/big-data/deliver-apache-kafka-data-to-streaming-tables-for-apache-iceberg-with-amazon-msk-express-brokers/): AWS, Jul 2026.

## ***Related Notes***
---
*This note sits where the streaming notes meet the lakehouse notes.*

- [[Lakehouse Table Formats]] — Iceberg and Delta commits, compaction and the per-table commit ceiling.
- [[Diskless Streaming]] — Ursa's write path and the other object-storage Kafka designs.
- [[Logs and Streaming]] — Kafka's log, tiered storage and the vendors in this note.
- [[Shared Logs]] — The log-as-source-of-truth idea that table-native streams extend.
- [[Stream Processing]] — Flink and Fluss reading and writing these tables.
- [[Change Data Capture]] — CDC streams landing in tables, and Tableflow's role there.
- [[Materialized Views and Derived Data]] — Tables as derived views of a log.
- [[Object Storage]] — Where both the log and the table live, and its request costs.
- [[Partitioning]] — Partitioning for write throughput versus for query pruning.
- [[Distributed Transactions]] — Kafka transactions used by the exactly-once sink.
- [[Drift Detection for Derived Data]] — Checking that the table still matches the stream.
- [[Columnar File Formats]] — Planned: Parquet layout, the cost the CPU argument is about.
- [[Lakehouse Catalogs]] — Planned: REST catalogs that these products sync to.
