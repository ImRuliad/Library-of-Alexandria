---
tags:
  - distributed-systems
  - data-and-storage
  - storage-engines
  - time-series
  - compression
  - prometheus
  - columnar
status: complete
sources:
  - https://www.vldb.org/pvldb/vol8/p1816-teller.pdf
  - https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/
  - https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/
  - https://ganeshvernekar.com/blog/prometheus-tsdb-persistent-block-and-its-index
  - https://ganeshvernekar.com/blog/prometheus-tsdb-compaction-and-retention/
  - https://grafana.com/blog/2020/06/10/new-in-prometheus-v2.19.0-memory-mapping-of-full-chunks-of-the-head-block-reduces-memory-usage-by-as-much-as-40
  - https://github.com/prometheus/prometheus/blob/main/tsdb/docs/format/chunks.md
  - https://github.com/prometheus/prometheus/blob/main/tsdb/chunkenc/xor.go
  - https://prometheus.io/docs/operating/storage
  - https://prometheus.io/docs/prometheus/3.14/feature_flags/
  - https://github.com/prometheus/prometheus/releases/
  - https://prometheus.io/blog/2017/11/08/announcing-prometheus-2-0/
  - https://promlabs.com/blog/2022/10/05/whats-new-in-prometheus-2-39/
  - https://docs.influxdata.com/influxdb/v1/concepts/storage_engine/
  - https://docs.influxdata.com/influxdb3/clustered/reference/internals/storage-engine/
  - https://docs.influxdata.com/influxdb3/enterprise/reference/internals/storage-engine/
  - https://docs.influxdata.com/influxdb3/enterprise/release-notes/
  - https://www.influxdata.com/blog/influxdb-3-10
  - https://www.influxdata.com/blog/influxdb-3-oss-ga/
  - https://vldb.org/pvldb/vol15/p3058-liakos.pdf
  - https://ir.cwi.nl/pub/33334/33334.pdf
  - https://parquet.apache.org/blog/2026/09/22/alp-adaptive-lossless-floating-point-encoding-in-apache-parquet/
  - https://victoriametrics.com/blog/vmstorage-retention-merging-deduplication/
  - https://questdb.com/docs/architecture/storage-engine/
  - https://questdb.com/blog/questdb-enterprise-4-0-release/
  - https://www.tigerdata.com/docs/use-timescale/latest/hypercore
  - https://clickhouse.com/docs/reference/statements/create/table/codec
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Shape of the Data|The Shape of the Data]]
    - [[#Two Indexes, Not One|Two Indexes, Not One]]
    - [[#Why Compression Works So Well|Why Compression Works So Well]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Gorilla Timestamp Encoding|Gorilla Timestamp Encoding]]
    - [[#Gorilla Value Encoding|Gorilla Value Encoding]]
    - [[#Better Float Codecs - Chimp and ALP|Better Float Codecs - Chimp and ALP]]
    - [[#The Prometheus TSDB Write Path|The Prometheus TSDB Write Path]]
    - [[#Blocks and the Inverted Index|Blocks and the Inverted Index]]
    - [[#Compaction and Retention|Compaction and Retention]]
    - [[#Out-of-Order Samples|Out-of-Order Samples]]
    - [[#XOR2 and Start Timestamps|XOR2 and Start Timestamps]]
    - [[#Column Stores for Time Series|Column Stores for Time Series]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A time-series storage engine exploits three facts about its data: writes arrive almost in time order, old data is never updated, and consecutive points look alike. Those facts let it compress a 16-byte point to about one byte, keep recent data in memory, cut the rest into immutable time-bounded blocks, and delete old data by dropping whole files.*

- **Compression.** Facebook's Gorilla stores each timestamp as a *delta of deltas* and each float as an XOR with the previous one; about 96% of timestamps and 51% of values cost one bit, for an average of 1.37 bytes per point instead of 16 ([Gorilla, VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)). Prometheus, InfluxDB, TimescaleDB and ClickHouse all use the same two ideas.
- **Layout.** Prometheus's TSDB keeps the newest data in a *head* protected by a [[Write-Ahead Logging|WAL]], cuts it into immutable two-hour blocks, each with its own inverted index of labels, and merges blocks up to 31 days or 10% of retention ([Vernekar](https://ganeshvernekar.com/blog/prometheus-tsdb-compaction-and-retention/); [Prometheus docs](https://prometheus.io/docs/operating/storage)). Retention is deleting directories.
- **Two indexes.** Time is the easy index (blocks and chunks know their min and max time). The hard one is the label index: finding the series that match `{job="api", status="500"}`, which is an inverted index of sorted postings lists, intersected at query time.
- **Columnar turn.** Newer engines store series as columns in Parquet or Parquet-like files, often on [[Object Storage]]: InfluxDB 3 (Arrow, DataFusion, Parquet, and since 3.11 Enterprise its own `.pt` format), QuestDB's Parquet cold tier, TimescaleDB's columnstore, ClickHouse codecs.
- **Where it is now (Dec 2026).** Float codecs moved past Gorilla: ALP is in parquet-format 2.14.0 (Sep 2026). Prometheus is rolling out an XOR2 chunk encoding that stores start timestamps; it is still behind feature flags in 3.17.0-rc.0 (Nov 30, 2026).

## ***The Problem***
---
*Monitoring and sensor workloads write millions of tiny points per second, read them back mostly as recent ranges of many series at once, and must forget them on schedule. A general-purpose database pays for features this workload never uses.*

- **Write volume.** Gorilla took about 12 million points per second across more than 2 billion series in 2015 (see [[Metrics Pipelines and Histograms]]). A raw point is a 64-bit timestamp and a 64-bit float, so 16 bytes, which at that rate is about 190 MB/s before any index.
- **Read pattern.** At least 85% of queries to Facebook's older monitoring store asked for data from the past 26 hours ([Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)). Queries select many series by labels and scan a time range; point lookups are rare.
- **Deletes are bulk and constant.** Retention deletes everything older than a cutoff, every day. In a general [[LSM Trees|LSM tree]] a delete is a tombstone that costs as much as a write; InfluxData's notes estimate that 200 servers reporting 100 measurements every 10 seconds produce 172,800,000 points a day that retention must later remove ([InfluxDB TSM docs](https://docs.influxdata.com/influxdb/v1/concepts/storage_engine/)).
- **Series churn.** In Kubernetes, every pod restart creates new label sets. Series appear and vanish constantly, so the label index, not the samples, is often what runs out of memory.

## ***Foundations***
---
*Three ideas carry the whole field: the data is a set of append-only sequences keyed by a label set; it needs one index over labels and one over time; and sequences compress well because they change slowly.*

### The Shape of the Data

*A series is a label set plus an append-only list of (timestamp, value) pairs; the label set is the key and is written once, while samples are written millions of times.*

| Concept | Prometheus | InfluxDB | Relational TSDB (TimescaleDB, QuestDB) |
|---|---|---|---|
| Series key | Metric name plus labels | Measurement plus tag set plus field | Row's tag columns |
| Sample | (int64 ms timestamp, float64 or native histogram) | (timestamp, typed field value) | A row with a designated timestamp column |
| Unit of storage | Chunk of up to 120 samples ([Vernekar](https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/)) | TSM block, or Parquet row group | Column batch (TimescaleDB up to 1,000 values per column, [docs](https://www.tigerdata.com/docs/use-timescale/latest/hypercore)) |
| Time partition | Two-hour block | Shard (TSM) or day partition (3.x) | Chunk or partition |

### Two Indexes, Not One

*Time is indexed for free by partitioning; labels need a real inverted index, and that index is where cardinality hurts.*

- **Time.** Each block, file and chunk records its min and max time, so a query skips everything outside its range without reading it. This is [[Partitioning]] by time.
- **Labels.** An inverted index maps each label pair to a sorted list of series IDs (a *postings list*). A selector with several matchers intersects the lists. This is a [[Secondary Indexes|secondary index]] that happens to be write-once per block.

*Worked example.* Query `http_errors{job="api", status="500"}` against one block:

| Postings list | Series IDs |
|---|---|
| `__name__="http_errors"` | 1, 4, 7, 9, 12, 15 |
| `job="api"` | 1, 4, 9, 12 |
| `status="500"` | 4, 9, 15 |
| Intersection | **4, 9** |

Because each list is sorted, the intersection is a linear merge; the engine then reads only the chunks of series 4 and 9 whose time range overlaps the query.

### Why Compression Works So Well

*Timestamps from a scraper are nearly evenly spaced, and values from a gauge or counter change little from one point to the next; both turn into long runs of zero bits once you subtract or XOR the previous point.*

- **Timestamps.** If points arrive every 15 s, the delta is always 15 and the delta of deltas is 0. Only jitter costs bits.
- **Values.** Two nearby doubles share their sign, exponent and leading mantissa bits, so their XOR starts with many zeros. An unchanged value XORs to all zeros.
- **Decimals.** Many doubles began life as short decimals (0.1, 25.5, 99.95). ALP turns them back into small integers and bit-packs those, which beats XOR on most real data ([ALP, SIGMOD 2024](https://ir.cwi.nl/pub/33334/33334.pdf)).

## ***How We Got Here***
---
*The field moved from general key-value stores, to custom engines built around Gorilla's codec and time-bounded blocks, to columnar files on object storage, while the codec itself kept improving.*

```mermaid
timeline
    title Time-series storage engines
    2015 : Gorilla (Facebook, VLDB) - delta-of-delta + XOR, 1.37 bytes per point
    2017 : Prometheus 2.0 - new TSDB with head block, 2h blocks, inverted index
    2020 : Prometheus 2.19 - full head chunks memory-mapped from disk
    2022 : Prometheus 2.39 - out-of-order ingestion window
         : Chimp (VLDB) - XOR against best of last 128 values
    2024 : ALP (SIGMOD) - floats as decimal-scaled integers
    2025 : InfluxDB 3 Core and Enterprise GA - Arrow, DataFusion, Parquet (Apr)
    2026 : InfluxDB 3.10 beta and 3.11 default - .pt columnar files
         : QuestDB Enterprise 4.0 - Parquet cold tier on object storage
         : parquet-format 2.14.0 adds ALP
         : Prometheus XOR2 and start-timestamp storage (experimental)
```

- **General stores first.** InfluxDB tried LevelDB, an LSM tree, and dropped it because deletes were expensive and per-shard databases ran out of file handles; it then tried BoltDB, a memory-mapped B+tree, whose write throughput fell once the database passed a few GB. TSM, a *time-structured merge tree*, shipped in 0.9.5 with up to 45x less disk use than the B+tree setup ([InfluxDB TSM docs](https://docs.influxdata.com/influxdb/v1/concepts/storage_engine/)). TSM keeps a WAL, an in-memory cache and compressed, memory-mapped TSM files, and its float encoding is Gorilla's XOR.
- **Gorilla (2015).** Facebook built an in-memory, write-through cache of the last 26 hours in front of its HBase-backed store, sharded by series key, with each point written to two regions. It cut query latency 73x and introduced the codec everyone copied ([Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)).
- **Prometheus 2.0 (2017).** A from-scratch TSDB replaced the 1.x storage, which needed careful tuning and hit hard limits. The new one used 20% to 40% of 1.8's CPU and 33% to 50% of its disk, kept disk I/O usually under 1% without query load, and handled series churn better ([Prometheus 2.0](https://prometheus.io/blog/2017/11/08/announcing-prometheus-2-0/)).
- **Columnar and object storage (2025 to 2026).** InfluxDB 3 rebuilt on Flight, DataFusion, Arrow and Parquet with data on [[Object Storage]]; its open-source Core and commercial Enterprise editions went GA on April 15, 2025 ([InfluxData](https://www.influxdata.com/blog/influxdb-3-oss-ga/); [InfluxDB 3 docs](https://docs.influxdata.com/influxdb3/clustered/reference/internals/storage-engine/)), the pattern of [[Databases on Object Storage]]; QuestDB and TimescaleDB grew columnar tiers. See [[#Column Stores for Time Series]].

## ***How It Works***
---
*First the codecs, which every engine shares; then Prometheus's TSDB as the reference row-oriented engine; then the columnar engines.*

### Gorilla Timestamp Encoding

*Each timestamp is stored as the change in the gap since the previous one, in a variable-length code sized for how often each range of changes occurs in practice.*

$$
D_n = (t_n - t_{n-1}) - (t_{n-1} - t_{n-2})
$$

*In plain English:* $D_n$ is how much the gap between points changed. For a perfectly regular scrape it is always 0.

Gorilla's buckets (timestamps in seconds; the block header holds a start aligned to two hours, and the first point is a 14-bit delta from it) ([Gorilla §4.1.1](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)):

| $D$ | Prefix | Payload | Total bits |
|---|---|---|---|
| 0 | `0` | none | 1 |
| $[-63, 64]$ | `10` | 7 bits | 9 |
| $[-255, 256]$ | `110` | 9 bits | 12 |
| $[-2047, 2048]$ | `1110` | 12 bits | 16 |
| otherwise | `1111` | 32 bits | 36 |

Prometheus uses the same scheme with millisecond timestamps and wider buckets: the first timestamp is a varint, the second a uvarint delta, then delta-of-deltas in buckets of 14, 17 and 20 bits, with a 64-bit fallback ([chunks format](https://github.com/prometheus/prometheus/blob/main/tsdb/docs/format/chunks.md); [xor.go](https://github.com/prometheus/prometheus/blob/main/tsdb/chunkenc/xor.go)).

*Worked example (Gorilla, seconds).* A 15 s scrape lands at 1000, 1015, 1030, 1045, 1061, 1075. The gaps are 15, 15, 15, 16, 14, so $D$ is 0, 0, 1, −2. The two zeros cost 1 bit each; the 1 and the −2 fall in $[-63, 64]$ and cost 9 bits each, so these four timestamps take 20 bits instead of 256.

### Gorilla Value Encoding

*Each float is XORed with the previous one; the encoder stores only the run of bits that differ, and reuses the previous run's position when the new difference fits inside it.*

| Case | Prefix | Then | Share in Gorilla's data |
|---|---|---|---|
| XOR is 0 (same value) | `0` | nothing | about 51% |
| Meaningful bits fit the previous window | `10` | the bits inside the window | about 30%, average 26.6 bits |
| New window | `11` | 5 bits leading-zero count, 6 bits length, then the bits | about 19%, average 36.9 bits |

(Shares from [Colyer's summary](https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/) of the paper.)

*Worked example.* Values 12.0, 24.0, 24.0, 25.5 as IEEE-754 doubles:

| Step | Bits | XOR with previous | Leading zeros, meaningful, trailing | Encoded as | Cost |
|---|---|---|---|---|---|
| 12.0 | `0x4028000000000000` | first value | n/a | raw | 64 bits |
| 24.0 | `0x4038000000000000` | `0x0010000000000000` | 11, 1, 52 | `11` + 5 + 6 + 1 | 14 bits |
| 24.0 | same | 0 | n/a | `0` | 1 bit |
| 25.5 | `0x4039800000000000` | `0x0001800000000000` | 15, 2, 47 | `11` (47 trailing zeros < 52, so the old window doesn't fit) + 5 + 6 + 2 | 15 bits |

Four values cost 94 bits instead of 256. A counter that rises steadily, though, flips low mantissa bits every time, which is why counters compress worse than gauges that sit still.

### Better Float Codecs - Chimp and ALP

*Gorilla's XOR leaves easy gains on the table: real data rarely has long trailing-zero runs, and most doubles are really decimals.*

- **Chimp (VLDB 2022).** Liakos, Papakonstantinopoulou and Kotidis observed that when neighbouring values differ, their XOR rarely has many trailing zeros, yet Gorilla spends 6 bits describing them. Chimp re-encodes that case, and Chimp128 XORs against whichever of the previous 128 values gives the most trailing zeros, found through a $2^{14}$-entry lookup table keyed on low-order bits. On time series it averaged 26.44 bits per value against Gorilla's 47.79, and decompressed a 1,000-value block in 28.47 µs against 31.79 µs ([Chimp](https://vldb.org/pvldb/vol15/p3058-liakos.pdf)).
- **ALP (SIGMOD 2024).** Afroozeh, Kuffó and Boncz pick, per 1,024-value vector, a power of ten that turns each double into an integer that decodes back exactly; failures become stored exceptions; the integers are frame-of-reference encoded and bit-packed. Parameters are chosen by two-level sampling rather than search. For high-precision doubles that are not decimals, ALP_rd splits each value's bits and dictionary-encodes the high part. Across the paper's datasets ALP averaged 21.7 bits per value (Gorilla 42.2, Chimp128 28.7, Elf 23.1, Zstd 20.6) and decompressed 55x faster than Gorilla ([ALP](https://ir.cwi.nl/pub/33334/33334.pdf)).

*Worked example (ALP).* The vector 12.5, 24.0, 25.5, 24.0 times $10^1$ gives 125, 240, 255, 240, and each decodes back exactly. Frame of reference subtracts the minimum (125) to give 0, 115, 130, 115, which fits in 8 bits each, so four doubles take 32 bits plus a per-vector header. Not every decimal survives the round trip: 0.3 becomes 3, but $3 \times 0.1$ in double arithmetic is 0.30000000000000004, so ALP would store 0.3 as an exception with its position (checked in Python, not from the paper).

ALP also decodes well on GPUs ([[GPU-Native Columnar Encodings]]).

### The Prometheus TSDB Write Path

*New samples go to an in-memory chunk and the WAL at the same time; full chunks are written out and memory-mapped; every two hours the oldest part of the head becomes an immutable block.*

```mermaid
flowchart LR
    S[Scraped sample] --> W[WAL segment<br/>128 MB files]
    S --> A[Head: active chunk<br/>per series]
    A -->|120 samples or 2h| M[Full chunk on disk,<br/>memory-mapped]
    M -->|head spans 3h| B[2h persistent block<br/>chunks + index + meta.json]
    B -->|compaction| C[Bigger blocks<br/>up to 31d or 10% of retention]
    C -->|past retention| X[Delete directory]
    W -->|after head compaction| K[Checkpoint, truncate WAL]
```

- **Head and chunks.** Each sample is appended to its series' *active chunk*, the only writable unit, and to the [[Write-Ahead Logging|WAL]]. A chunk is cut at 120 samples (30 minutes at a 15 s scrape) or at the end of the two-hour range. Since v2.19.0 full chunks are flushed and memory-mapped, keeping only a reference in memory ([Vernekar, head block](https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/)); Grafana reported up to 40% less memory ([Grafana, 2020](https://grafana.com/blog/2020/06/10/new-in-prometheus-v2.19.0-memory-mapping-of-full-chunks-of-the-head-block-reduces-memory-usage-by-as-much-as-40)). Memory-mapping trades control over I/O for simplicity, as [[Buffered vs Direct IO in Databases]] discusses.
- **WAL.** 128 MB segments; at least three are kept ([Prometheus storage](https://prometheus.io/docs/operating/storage)). On restart the TSDB replays the memory-mapped chunks and the WAL to rebuild the head. The guarantees are those of [[Crash Consistency]]: a sample is durable once its WAL record is.
- **Cutting a block.** When the head spans `chunkRange * 3/2` (3 hours by default), the first two hours become a persistent block, the WAL is truncated and a checkpoint keeps the series records still needed ([Vernekar](https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/)). The extra hour leaves room for slightly late samples.

### Blocks and the Inverted Index

*A block is a directory that never changes, except for one small file of deletions; its index lets a query go from label matchers to chunk offsets without scanning.*

Each block is a directory named by a ULID with `meta.json` (time range, counts, compaction level and sources), `chunks/` (segment files up to 512 MiB, each chunk addressed by a 4-byte file number and 4-byte offset), `index` and `tombstones` ([Vernekar, block and index](https://ganeshvernekar.com/blog/prometheus-tsdb-persistent-block-and-its-index); [chunks format](https://github.com/prometheus/prometheus/blob/main/tsdb/docs/format/chunks.md)). Every chunk carries a CRC-32C of its encoding and data.

The `index` file has a symbol table of deduplicated label strings, a series section (series sorted by label set, 16-byte aligned so a series ID is its offset divided by 16, each listing its chunks' time ranges and references), one postings list per label pair, and a postings offset table sorted by name and value for binary search ([Vernekar](https://ganeshvernekar.com/blog/prometheus-tsdb-persistent-block-and-its-index)). The query in [[#Two Indexes, Not One]] reads three postings lists, intersects them, then jumps straight to the chunks.

Deletes through the API do not rewrite the block. They add a tombstone (series ref, min time, max time), and reads skip those ranges until compaction removes them.

### Compaction and Retention

*Compaction merges adjacent small blocks into larger ones so that the index is not repeated in every two-hour slice, and retention deletes whole blocks once they fall entirely outside the window.*

From [Vernekar, compaction and retention](https://ganeshvernekar.com/blog/prometheus-tsdb-compaction-and-retention/) and [Prometheus storage](https://prometheus.io/docs/operating/storage):

- **Plan, in priority order.** (1) Overlapping blocks, which normal ingestion does not create but backfilling can. (2) Preset ranges of 2h, 6h, 18h, 54h, 162h and 486h, each 3x the last; blocks that fill a bucket are merged. (3) A block whose tombstones cover more than 5% of its series is rewritten alone.
- **Maximum block span.** 31 days or a tenth of the retention time, whichever is lower.
- **Merging.** Non-overlapping chunks are copied as they are; overlapping samples are deduplicated and re-encoded at up to 120 samples per chunk. The new block's level is the highest source level plus one.
- **Retention.** Time retention (default 15 days) is measured from the newest block's max time, and a block goes only once it lies wholly beyond the window. Size retention counts WAL, checkpoints, mmapped chunks and blocks but deletes only blocks; the docs suggest at most 80% to 85% of the disk. Whichever limit triggers first wins.
- **Sizing.** Prometheus averages 1 to 2 bytes per sample, so disk ≈ retention seconds × samples per second × bytes per sample.

*Worked example.* 1 million samples per second, 15 days, 1.5 bytes per sample: $1{,}296{,}000 \times 10^6 \times 1.5 \approx 1.9$ TB. With 15 days of retention the largest block may span $1.5$ days (36h), so by these rules the 54h step is out of reach and the biggest blocks are 18h.

This is the [[LSM Trees]] idea with time as the key: immutable sorted runs merged in the background, except that the runs are partitioned by time, so merging never rewrites old data with new and retention never needs tombstones.

### Out-of-Order Samples

*The head assumes per-series time order; late data needs its own path, which costs memory and a second log.*

Normally a sample older than the newest one in its series is rejected, and the whole TSDB rejects samples more than an hour older than its newest sample. Prometheus 2.39 (Oct 2022) added `out_of_order_time_window` under `storage.tsdb`, for example `1d`, which accepts late samples within that window; they are merged with in-order data at query time, and the TSDB creates blocks holding out-of-order data when needed ([PromLabs, 2.39](https://promlabs.com/blog/2022/10/05/whats-new-in-prometheus-2-39/)). Late samples are logged in a write-behind log (the `wbl/` directory beside `wal/`, [Prometheus storage](https://prometheus.io/docs/operating/storage)); 3.16.0 (Nov 2026) fixed a case where a WAL checkpoint dropped a series record that log still needed, losing out-of-order samples ([releases](https://github.com/prometheus/prometheus/releases/)). Late data in push pipelines is the subject of [[Watermarks and Late Data]].

### XOR2 and Start Timestamps

*XOR2 rearranges the chunk so the common cases are cheaper and byte-aligned, and makes room for a per-sample start timestamp, which counters need to compute rates correctly.*

From the [chunks format](https://github.com/prometheus/prometheus/blob/main/tsdb/docs/format/chunks.md): from the third sample on, one control prefix encodes both the timestamp delta-of-delta and whether the value changed.

| Prefix | Timestamp | Value |
|---|---|---|
| `0` | regular ($D = 0$) | unchanged, no value bits |
| `10` | regular | changed; XOR follows, with the "unchanged" case skipped |
| `110` + 13 bits | $D \in [-4096, 4095]$ | XOR follows |
| `1110` + 20 bits | $D \in [-524288, 524287]$ | XOR follows |
| `11110` + 64 bits | any | XOR follows |
| `11111` | regular | stale marker, no value bits |

So a regular sample with an unchanged value costs 1 bit for both fields, where XOR costs 2. The optional start timestamp (the time a cumulative counter last reset, see [[Metrics Pipelines and Histograms#What a Time Series Is|cumulative series]]) is stored as a delta of deltas only from the sample where it first changes. Status in late 2026 ([feature flags](https://prometheus.io/docs/prometheus/3.14/feature_flags/); [releases](https://github.com/prometheus/prometheus/releases/)): `xor2-encoding` is highly experimental and older Prometheus versions cannot read its chunks; since 3.15.0 `st-storage` turns it on automatically; 3.16.0 picks value windows by encoding cost; 3.17.0-rc.0 says writing start-timestamp zero samples at their own time keeps XOR2 chunks about three times smaller.

### Column Stores for Time Series

*The newer engines treat a time series table as a columnar table sorted by series and time, so the same delta and XOR codecs run per column, and analytics engines can read the files directly.*

| Engine | Recent data | Older data | Notes |
|---|---|---|---|
| InfluxDB 3 (Clustered) | Ingesters with a short WAL; routers write to at least two | Parquet on object storage, one partition per day by default; compactor merges files; catalog in a Postgres-compatible DB | Queries via DataFusion, deduplicated and merged at read time ([docs](https://docs.influxdata.com/influxdb3/clustered/reference/internals/storage-engine/)) |
| InfluxDB 3 Enterprise, 3.11+ | Same write path | `.pt` columnar files sorted by column family, series key and time: delta-delta RLE timestamps, Gorilla floats, dictionary strings; bounded-memory compaction | Default for new clusters since 3.11; 3.10 had it as opt-in beta (June 2026) ([docs](https://docs.influxdata.com/influxdb3/enterprise/reference/internals/storage-engine/); [3.10](https://www.influxdata.com/blog/influxdb-3-10); [release notes](https://docs.influxdata.com/influxdb3/enterprise/release-notes/)) |
| QuestDB | Per-table WAL, then native column files per time partition; the writer resolves out-of-order rows and deduplicates | Parquet partitions, locally or (Enterprise 4.0, Aug 2026) moved to S3, GCS, Azure or NFS by storage policy | Policies like `TO REMOTE 1h, DROP LOCAL 30d, DROP REMOTE 5y` ([docs](https://questdb.com/docs/architecture/storage-engine/); [4.0](https://questdb.com/blog/questdb-enterprise-4-0-release/)) |
| TimescaleDB (hypercore) | Rowstore chunks for inserts, updates and late rows | Columnstore batches of up to 1,000 values per column with min/max and bloom sparse indexes | Vendor cites 90% to 98% compression; updates work on the columnstore ([docs](https://www.tigerdata.com/docs/use-timescale/latest/hypercore)) |
| VictoriaMetrics | Up to 60 in-memory parts, flushed every 5 s | Small and big parts merged LSM-style in monthly partitions | Optional deduplication during merges; retention drops parts and partitions ([VictoriaMetrics](https://victoriametrics.com/blog/vmstorage-retention-merging-deduplication/)) |
| ClickHouse | MergeTree parts | Same | Per-column codecs: `DoubleDelta` for constant-stride timestamps, `Gorilla` or `FPC` for slowly changing floats, `T64` for integers, chained before ZSTD or LZ4 ([docs](https://clickhouse.com/docs/reference/statements/create/table/codec)) |

Two patterns repeat. Recent data lives in a write-optimized form (WAL plus row store or memory) and is converted to compressed columns once it stops changing, as in [[Materialized Views and Derived Data|derived data]] pipelines. And the cold tier increasingly sits on object storage in Parquet, so the same files serve the TSDB and [[Lakehouse Table Formats|lakehouse]] tools.

## ***Where It Is Now***
---
*As of December 2026, the codec frontier is ALP rather than XOR, the reference open-source TSDB is mid-way through a chunk format change, and the commercial engines have converged on columnar files on object storage.*

| Date | Event |
|---|---|
| Jun 17, 2026 | InfluxDB 3.10: new `.pt` columnar engine as opt-in beta ([InfluxData](https://www.influxdata.com/blog/influxdb-3-10)). |
| 2026 (3.11) | InfluxDB 3 Enterprise makes the upgraded engine the default for new clusters ([release notes](https://docs.influxdata.com/influxdb3/enterprise/release-notes/)). 3.12 adds distributed compaction in beta, compare [[Disaggregated LSMs and Compaction Offload]]. |
| Aug 25, 2026 | QuestDB Enterprise 4.0: Parquet cold storage on object stores with per-table storage policies ([QuestDB](https://questdb.com/blog/questdb-enterprise-4-0-release/)). |
| Sep 2026 | parquet-format 2.14.0 includes ALP; the Rust `parquet` 60.0.0 crate supports it, and Parquet reports about 10x faster decoding than PLAIN or BYTE_STREAM_SPLIT plus ZSTD at a slightly lower ratio ([Parquet blog](https://parquet.apache.org/blog/2026/09/22/alp-adaptive-lossless-floating-point-encoding-in-apache-parquet/)). |
| Sep 24, 2026 | Prometheus 3.15.0: `st-storage` enables XOR2 automatically ([releases](https://github.com/prometheus/prometheus/releases/)). |
| Nov 4, 2026 | Prometheus 3.16.0: cheaper XOR2 window choice; fix for lost out-of-order samples after WAL checkpoints (ibid.). |
| Nov 30, 2026 | Prometheus 3.17.0-rc.0: smaller XOR2 chunks with start-timestamp zero samples; faster XOR and histogram writes (ibid.). |

The practical picture: Prometheus and the systems built on its block format (Mimir, Thanos, see [[Metrics Pipelines and Histograms]]) still use Gorilla-family chunks in time-bounded blocks, and VictoriaMetrics uses its own LSM-style parts; SQL-first engines (InfluxDB 3, QuestDB, TimescaleDB, ClickHouse) use columnar layouts with per-column codecs, and the Parquet ones can now pick up ALP as readers add it.

## ***Trade-offs & Open Problems***
---
*Every engine is choosing between write speed, compression, query flexibility and how much late or changing data it tolerates.*

- **XOR codecs are sequential.** Each value depends on the one before, so decoding is a serial bit-walk and random access means decoding from the chunk start. ALP works on fixed 1,024-value vectors, and Parquet's announcement cites both much faster decoding and individual-value access "thousands of times faster" than its existing float paths.
- **Cardinality, not samples, is the limit.** Compression makes samples cheap; each new series still costs an index entry, a postings entry and an open chunk in the head. Churn fills the head with short-lived series until the next block cut. See [[Metrics Pipelines and Histograms]] for the limits pipelines put in front of storage.
- **Late and out-of-order data.** Time-ordered chunks are what make compression and block cutting simple. Accepting late data needs a second path (Prometheus's out-of-order chunks and log, QuestDB's merge of out-of-order rows), and the bugs cluster there, as the 3.16.0 fix shows.
- **Updates and deletes.** Immutable blocks make retention free but individual deletes awkward (tombstones until the next compaction). TimescaleDB pays for in-place updates on its columnstore with a more complex engine.
- **Memory-mapping.** Prometheus relies on mmapped chunks and the page cache, so a read of a chunk that is not cached blocks on a page fault rather than an explicit I/O call the engine can schedule or time out; this is the general mmap caveat in [[Buffered vs Direct IO in Databases]].
- **Format churn.** XOR2 chunks cannot be read by older Prometheus versions, and InfluxDB's `downgrade-to-parquet` deletes all `.pt` files, including data written after the upgrade ([InfluxDB](https://docs.influxdata.com/influxdb3/enterprise/reference/internals/storage-engine/)). Rolling a new on-disk format out safely is its own problem.
- **Durability defaults vary.** QuestDB's default `nosync` mode survives a process crash but can lose recent commits on power loss ([QuestDB](https://questdb.com/docs/architecture/storage-engine/)); know your engine's fsync policy before relying on it ([[Crash Consistency]]).

## ***Resources***
---
*Start with the Gorilla paper and Ganesh Vernekar's Prometheus TSDB series; the format docs and release notes give current details.*

- **Papers:** [Gorilla, VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) and [Adrian Colyer's summary](https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/); [Chimp, VLDB 2022](https://vldb.org/pvldb/vol15/p3058-liakos.pdf); [ALP, SIGMOD 2024](https://ir.cwi.nl/pub/33334/33334.pdf).
- **Prometheus internals:** Ganesh Vernekar on [the head block](https://ganeshvernekar.com/blog/prometheus-tsdb-the-head-block/), [persistent blocks and the index](https://ganeshvernekar.com/blog/prometheus-tsdb-persistent-block-and-its-index) and [compaction and retention](https://ganeshvernekar.com/blog/prometheus-tsdb-compaction-and-retention/); [chunks format](https://github.com/prometheus/prometheus/blob/main/tsdb/docs/format/chunks.md); [xor.go](https://github.com/prometheus/prometheus/blob/main/tsdb/chunkenc/xor.go); [storage docs](https://prometheus.io/docs/operating/storage); [feature flags](https://prometheus.io/docs/prometheus/3.14/feature_flags/); [releases](https://github.com/prometheus/prometheus/releases/); [Prometheus 2.0](https://prometheus.io/blog/2017/11/08/announcing-prometheus-2-0/); [What's new in 2.39](https://promlabs.com/blog/2022/10/05/whats-new-in-prometheus-2-39/).
- **InfluxDB:** [TSM storage engine](https://docs.influxdata.com/influxdb/v1/concepts/storage_engine/); [InfluxDB 3 Clustered storage engine](https://docs.influxdata.com/influxdb3/clustered/reference/internals/storage-engine/); [InfluxDB 3 Enterprise storage engine](https://docs.influxdata.com/influxdb3/enterprise/reference/internals/storage-engine/); [3.10 post](https://www.influxdata.com/blog/influxdb-3-10); [InfluxDB 3 GA](https://www.influxdata.com/blog/influxdb-3-oss-ga/).
- **Other engines:** [VictoriaMetrics storage internals](https://victoriametrics.com/blog/vmstorage-retention-merging-deduplication/); [QuestDB storage engine](https://questdb.com/docs/architecture/storage-engine/) and [Enterprise 4.0](https://questdb.com/blog/questdb-enterprise-4-0-release/); [TimescaleDB hypercore](https://www.tigerdata.com/docs/use-timescale/latest/hypercore); [ClickHouse codecs](https://clickhouse.com/docs/reference/statements/create/table/codec).
- **Parquet:** [ALP in Apache Parquet](https://parquet.apache.org/blog/2026/09/22/alp-adaptive-lossless-floating-point-encoding-in-apache-parquet/).

## ***Related Notes***
---
*Where the pipeline in front of the engine, the general storage structures it borrows from, and the columnar formats it now writes are covered.*

- [[Metrics Pipelines and Histograms]] — What feeds a TSDB: scraping, remote write, cardinality limits, native histograms, Monarch.
- [[LSM Trees]] — Immutable runs and background merging, the general form of time-partitioned compaction.
- [[Write-Ahead Logging]] and [[Crash Consistency]] — How the head survives a crash.
- [[Buffered vs Direct IO in Databases]] — The mmap trade-off behind head chunks.
- [[Secondary Indexes]] and [[Partitioning]] — The label inverted index and time partitioning.
- [[Bloom and Range Filters]] — Sparse indexes that skip column batches.
- [[Object Storage]], [[Databases on Object Storage]] and [[Lakehouse Table Formats]] — Where columnar TSDBs put cold data.
- [[Disaggregated LSMs and Compaction Offload]] — Moving compaction off the write path.
- [[Watermarks and Late Data]] — Late samples in streaming systems.
- [[Materialized Views and Derived Data]] — Downsampled data and recording rules as derived views.
- [[Probabilistic Sketches]] — Mergeable histograms stored inside series.
- [[GPU-Native Columnar Encodings]] — ALP and lightweight encodings decoded on GPUs.
- [[Distributed Tracing and Sampling]] — Traces linked from metric exemplars (planned).
