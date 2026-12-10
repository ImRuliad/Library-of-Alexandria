---
tags:
  - distributed-systems
  - infrastructure
  - observability
  - metrics
  - time-series
  - histograms
  - prometheus
  - opentelemetry
status: complete
sources:
  - https://prometheus.io/docs/specs/native_histograms/
  - https://opentelemetry.io/blog/2023/exponential-histograms/
  - https://opentelemetry.io/docs/specs/otel/metrics/data-model/
  - https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/
  - https://prometheus.io/docs/specs/prw/
  - https://prometheus.io/docs/operating/configuration/
  - https://next.prometheus.io/docs/guides/opentelemetry/
  - https://groups.google.com/g/prometheus-announce/c/NqC1FhcgA-s
  - https://groups.google.com/g/prometheus-announce/c/Axt7kSjkJLs
  - https://github.com/prometheus/prometheus/releases/
  - https://prometheus.io/blog/2024/11/14/prometheus-3-0/
  - https://research.google/pubs/pub50652/
  - https://www.vldb.org/pvldb/vol13/p3181-adams.pdf
  - https://www.vldb.org/pvldb/vol8/p1816-teller.pdf
  - https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/
  - https://thanos.io/tip/components/compact.md/
  - https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/
  - https://grafana.com/blog/grafana-mimir-3-0-release-all-the-latest-updates/
  - https://docs.victoriametrics.com/victoriametrics/stream-aggregation
  - https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Time Series Is|What a Time Series Is]]
    - [[#Cumulative vs Delta|Cumulative vs Delta]]
    - [[#Cardinality|Cardinality]]
    - [[#Why Histograms Must Merge|Why Histograms Must Merge]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline End to End|The Pipeline End to End]]
    - [[#Exponential Bucket Histograms|Exponential Bucket Histograms]]
    - [[#Keeping Bucket Counts Bounded|Keeping Bucket Counts Bounded]]
    - [[#Shipping Samples: Remote Write and OTLP|Shipping Samples: Remote Write and OTLP]]
    - [[#Aggregating in the Stream|Aggregating in the Stream]]
    - [[#Cardinality Limits|Cardinality Limits]]
    - [[#Storing Samples: Compression and Blocks|Storing Samples: Compression and Blocks]]
    - [[#Downsampling and Retention|Downsampling and Retention]]
    - [[#Planet Scale: Monarch|Planet Scale: Monarch]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A metrics pipeline turns billions of counter bumps and timer readings into time series that can be stored, merged and queried for dashboards and alerts. The two things that decide whether it works at scale are how many distinct series you create (cardinality) and whether your latency data can be merged across machines (mergeable histograms).*

- **What flows through it.** Each series is a metric name plus a set of labels, sampled over time. Collection is either pull (Prometheus scrapes targets) or push (OpenTelemetry exporters, Google's Monarch). Samples are shipped over Prometheus Remote-Write or OTLP, often through an aggregation tier, into a time-series database that compresses them in blocks.
- **Cardinality is the bill.** Series count is the product of each label's distinct values, so one unbounded label (a user ID, a request path) multiplies everything. Scrapers fail a whole scrape that breaks `sample_limit` or `label_limit` ([Prometheus config](https://prometheus.io/docs/operating/configuration/)); OpenTelemetry SDKs cap each metric at 2,000 attribute combinations by default and fold the rest into one overflow point ([OTel, Aug 2026](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/)).
- **Histograms fixed.** Classic Prometheus histograms need hand-picked bucket boundaries and one series per bucket. Prometheus native histograms and OpenTelemetry exponential histograms put buckets at powers of $2^{2^{-n}}$, store only non-empty buckets in one series, keep a constant relative error, and merge across schemas by coarsening ([Prometheus spec](https://prometheus.io/docs/specs/native_histograms/)). The default 160-bucket OTel histogram covers 1 ms to 10 s with under 5% relative error ([OTel](https://opentelemetry.io/blog/2023/exponential-histograms/)).
- **Storage is cheap per point, not per series.** Gorilla's delta-of-delta and XOR encoding got Facebook's points down to 1.37 bytes from 16 ([Gorilla, VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)); what costs money is the number of live series held in memory.
- **Where it is now (Dec 2026).** Native histograms have been stable in Prometheus since 3.8 (Dec 2025) but are still opt-in; Remote-Write 2.0 is still marked experimental; Prometheus 3.17.0-rc.0 (Nov 30, 2026) moves OTLP delta ingestion toward native support; Mimir 3.0 runs its write path through Kafka.

## ***The Problem***
---
*Operators want to see every service, every pod and every endpoint, with real tail latencies, for months, and alert on it within seconds. Each of those wishes multiplies the data, and the naive ways to cut it (averaging, dropping, downsampling) give wrong answers.*

- **Volume.** Facebook's Gorilla took about 12 million data points per second across more than 2 billion unique series in 2015 ([Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)). Google's Monarch held about 950 billion series in about 750 TB of memory, ingested about 2.2 TB/s and served over 6 million queries per second in July 2019 ([Monarch, VLDB 2020](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)).
- **The monitoring system cannot depend on what it monitors.** Monarch keeps data in memory and avoids Bigtable, Colossus and Spanner on its data path because those systems are monitored by Monarch; it "readily trades consistency for high availability" ([Monarch](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)).
- **Percentiles do not add up.** A fleet's p99 is not the average of each pod's p99 (worked example below). Fixed classic buckets also give coarse answers when the boundaries do not match the latency you care about.
- **Label explosions.** A single new label with thousands of values can multiply series count overnight and take down the ingesters, so every layer needs limits, and limits change the data you see.
- **Long ranges.** A dashboard over a year at 15-second resolution reads about 2 million points per series; long-range queries need pre-aggregated, lower-resolution copies.

## ***Foundations***
---
*Four ideas make the rest readable: what identifies a series, how counters report over time, why cardinality multiplies, and why only some summaries can be combined.*

### What a Time Series Is

A series is identified by its metric name and its full label set, for example `http_request_duration_seconds{method="GET", route="/cart", pod="web-7"}`. Each sample is a timestamp and a value. In OpenTelemetry the same thing is a metric plus attributes, with resource attributes (service, host, cluster) describing who sent it.

| Kind | What it records | Safe operations |
|---|---|---|
| Counter | Monotonic total (requests served) | `rate`, sum across series |
| Gauge | Current level (queue depth) | Average, max, sum where meaningful |
| Histogram | Count of observations per value bucket, plus sum and count | Add bucket counts, then compute quantiles |
| Summary | Quantiles precomputed on the client | Cannot be merged across instances (see [[Probabilistic Sketches]]) |

### Cumulative vs Delta

*How a counter reports over time decides who must keep state and what happens when a point is lost.*

- **Cumulative:** every point repeats the same start time and reports the total since then, covering $(T_0, T_n]$. A lost sample costs nothing, because the next one still carries the total. Prometheus works this way ([OTel data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)).
- **Delta:** each point covers only $(T_{n-1}, T_n]$. The sender can forget state after each export, but a lost point is a lost count. Converting deltas to cumulative needs a stateful step that sees every point for that series, so all deltas must reach one destination (ibid.).
- **Why Monarch chose delta:** cumulative values with different start times cannot be summed meaningfully, so Monarch clients write deltas and the leaves add them into time buckets ([Monarch](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)).

### Cardinality

The number of live series for one metric is the product of the distinct values of each label:

$$
\text{series} = \prod_{\ell \in \text{labels}} |\text{values}(\ell)| \times \text{series per label set}
$$

*In plain English: each label multiplies, it never adds.* A latency metric with 5 methods, 100 routes, 10 status codes and 200 pods has $5 \times 100 \times 10 \times 200 = 1{,}000{,}000$ label sets. As a classic Prometheus histogram with 12 buckets, each label set is 12 bucket series plus `_sum` and `_count`, so 14 million series. As a native histogram it is 1 million series, each carrying all its buckets in one sample. Add a `user_id` label with 50,000 active users and the same metric could reach $5 \times 10^{10}$ label sets, which no single backend holds.

### Why Histograms Must Merge

*The only correct way to get a fleet percentile is to add the histograms and then take the percentile.*

Two pods each serve 1,000 requests. Pod A: 990 at 10 ms and 10 at 100 ms, so its p99 is 10 ms. Pod B: 900 at 10 ms and 100 at 1 s, so its p99 is 1 s.

- Averaging the two p99s gives 505 ms, a latency no request had.
- Adding the histograms gives 2,000 requests: 1,890 at 10 ms, 10 at 100 ms, 100 at 1 s. The 1,980th request is in the 1 s group, so the fleet p99 is 1 s.

This is the error that [[Tail Latency and Hedging]] warns about, and the reason histogram buckets must line up across sources. Mergeable summaries in general are covered in [[Probabilistic Sketches]].

## ***How We Got Here***
---
*Large companies built in-memory monitoring stores first; the open-source world then standardized on Prometheus's pull model and labels, and spent the 2020s fixing histograms, wire formats and cardinality.*

```mermaid
timeline
    title Metrics pipelines, from in-house stores to open standards
    2015 : Gorilla (Facebook, VLDB) - 1.37 bytes per point, 26 hours in memory
    2019-2020 : Monarch at Google - 950 billion series (VLDB 2020)
              : DDSketch relative-error quantiles (VLDB 2019)
    2022 : Prometheus native histograms experimental (v2.40, Nov)
    2023 : OpenTelemetry exponential histograms explained, 160-bucket default
    2024 : Remote-Write 2.0-rc.4 (May)
         : Prometheus 3.0 with OTLP receiver and Remote-Write 2.0 (Nov)
    2025 : Mimir 3.0 - Kafka ingest storage, new query engine (Nov)
         : Prometheus 3.8 - native histograms stable, opt-in (Dec)
    2026 : Prometheus 3.11 - histogram trim operators, start-timestamp storage (Apr)
         : OpenTelemetry cardinality-limits guide (Aug)
         : Kubernetes 1.37 native histograms beta (Sep)
         : Prometheus 3.17 rc - native OTLP delta ingestion flag (Nov)
```

- **In-memory stores at hyperscalers (2015 to 2020).** Gorilla was a write-through cache in front of Facebook's HBase-backed store; keeping 26 hours in memory cut query latency 73x and raised query throughput 14x ([Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)). Monarch went further and made memory the primary store, with best-effort recovery logs ([Monarch](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)).
- **Fixing histograms (2022 to 2025).** Native histograms arrived as an experiment in Prometheus v2.40 in November 2022 and became stable in v3.8 ([spec](https://prometheus.io/docs/specs/native_histograms/); [3.8 announcement](https://groups.google.com/g/prometheus-announce/c/NqC1FhcgA-s)). OpenTelemetry's exponential histogram uses the same bucket formula ([OTel](https://opentelemetry.io/blog/2023/exponential-histograms/)).
- **Meeting OpenTelemetry (2024 to 2026).** Prometheus 3.0 added a native OTLP receiver and Remote-Write 2.0 support ([Prometheus 3.0](https://prometheus.io/blog/2024/11/14/prometheus-3-0/)); later releases added start-timestamp handling and delta ingestion ([releases](https://github.com/prometheus/prometheus/releases/)).

## ***How It Works***
---
*A sample is produced by a client library, collected by a scraper or agent, optionally aggregated, shipped over a remote-write protocol, buffered, stored in compressed blocks, downsampled, and finally queried. Each stage has its own limit and its own way to lose or distort data.*

### The Pipeline End to End

```mermaid
flowchart LR
    subgraph Hosts["Services and hosts"]
        A[Client library<br/>counters, native histograms]
        B[OTel SDK<br/>cardinality cap 2000]
    end
    subgraph Collect["Collection tier"]
        S[Prometheus / agent<br/>scrape limits]
        G[Stream aggregator<br/>drop labels, downsample]
    end
    subgraph Backend["Storage backend"]
        D[Distributor<br/>per-tenant limits]
        K[(Kafka partitions)]
        I[Ingesters<br/>head block + WAL]
        O[(Object storage<br/>2h blocks)]
        C[Compactor<br/>merge, downsample]
    end
    Q[Query engine<br/>PromQL]
    A -->|pull /metrics| S
    B -->|OTLP push| S
    S -->|Remote-Write| G
    G -->|Remote-Write| D
    D --> K --> I --> O --> C --> O
    I --> Q
    O --> Q
```

The Kafka hop is Mimir's ingest-storage design: distributors shard series across partitions of one topic and a write is acknowledged once Kafka persists it, so no ingester quorum is needed ([Mimir](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/)). See [[Logs and Streaming]] for the log underneath.

### Exponential Bucket Histograms

*Instead of user-chosen boundaries, a single integer (the schema, or scale in OpenTelemetry) fixes all boundaries, so any two histograms can be lined up and added.*

For schema $n$ the growth factor between buckets and the bucket of a positive value $x$ are:

$$
\gamma = 2^{2^{-n}}, \qquad i(x) = \lceil \log_\gamma x \rceil, \qquad \text{bucket } i = (\gamma^{i-1}, \gamma^{i}]
$$

$$
\text{max relative error} = \frac{\gamma - 1}{\gamma + 1}
$$

*In plain English: schema $n$ splits every power of two into $2^n$ buckets of equal ratio, and any value is reported to within a fixed percentage of itself, whether it is 2 ms or 20 s.*

**Worked example (schema 3).** $\gamma = 2^{1/8} \approx 1.0905$. A request that took 0.25 s: $\log_2 0.25 = -2$, so $i = \lceil -2 \times 8 \rceil = -16$, and the bucket is $(2^{-17/8}, 2^{-16/8}] \approx (0.229, 0.25]$. The value sits on the upper boundary, which belongs to the bucket because positive buckets are upper-inclusive. The worst relative error is $0.0905 / 2.0905 \approx 4.33\%$, matching the OTel figure for scale 3 ([OTel](https://opentelemetry.io/blog/2023/exponential-histograms/)). Coarsening to schema 2 merges neighbours: index $-16$ becomes $\lceil -16/2 \rceil = -8$, bucket $(2^{-9/4}, 2^{-2}]$, the same upper edge.

Key rules from the spec ([Prometheus](https://prometheus.io/docs/specs/native_histograms/)):

| Rule | Detail |
|---|---|
| Schemas | $-4$ to $8$; schema $-53$ means custom buckets (NHCB). Prometheus stores up to 8 and reduces 9 to 52 to 8 on ingest. |
| Sparse layout | Spans of (offset, length) plus bucket counts; integer histograms store each bucket as a delta from the previous one. |
| Zero bucket | Holds values in $[-t, t]$ for a zero threshold $t$; on merge the larger threshold wins. |
| Merging | Standard schemas always merge (coarsen the finer); custom-bucket histograms generally do not. |
| Counter resets | A drop in count or any bucket is a reset; a drop in sum alone is not. Lowering resolution is not a reset. |
| Quantiles | PromQL interpolates exponentially inside standard-schema buckets, linearly inside the zero bucket and custom buckets. |

OpenTelemetry's exponential histogram uses the same base and the same upper-inclusive positive buckets, with a dense offset-plus-counts layout ([OTel data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)), so OTel scales $-4$ to $8$ map onto Prometheus schemas directly and finer scales are coarsened on ingest.

### Keeping Bucket Counts Bounded

*A histogram that sees values over many orders of magnitude needs many buckets; both producers and scrapers cap that by giving up resolution.*

- **In the client.** OpenTelemetry SDKs start at scale 20 with at most 160 buckets and rescale down as data spreads; 160 buckets at scale 3 span about 1 to 1 million, while scale 4 needs 320 buckets for that range ([OTel](https://opentelemetry.io/blog/2023/exponential-histograms/)). Prometheus's Go client can limit buckets (160 is typical) and, when over, first resets the histogram if a minimum interval (about an hour suggested) has passed, then widens the zero bucket, then lowers the schema down to $-4$ ([spec](https://prometheus.io/docs/specs/native_histograms/)).
- **At the scraper.** `native_histogram_bucket_limit` lowers the schema until the histogram fits and fails the scrape if it cannot; `native_histogram_min_bucket_factor` caps resolution (factor 1.1 means at most schema 2) (ibid.).

### Shipping Samples: Remote Write and OTLP

*Remote-Write is Prometheus's push protocol between tiers; its retry rules decide whether a backend outage loses data or duplicates it.*

| | Remote-Write 1.0 | Remote-Write 2.0 (2.0-rc.4, experimental) |
|---|---|---|
| Message | `prometheus.WriteRequest` | `io.prometheus.write.v2.Request` with a string-interning symbols table |
| Carries | Float samples | Also native histograms, metadata, exemplars, start (created) timestamps |
| Encoding | Protobuf, Snappy block format | Same |
| Acknowledgement | HTTP status | Status plus `X-Prometheus-Remote-Write-{Samples,Histograms,Exemplars}-Written` counts |

Retry rules ([PRW spec](https://prometheus.io/docs/specs/prw/)): 5xx must be retried with backoff; 429 may be retried, honouring `Retry-After`; other 4xx must not be retried; a receiver may answer 5xx to a partial write to ask for the whole batch again, so receivers must handle repeats idempotently. This is the at-least-once pattern from [[Message Queues]] and [[Reliability Patterns]].

OTLP is the OpenTelemetry push protocol. Prometheus accepts it at `/api/v1/otlp/v1/metrics` behind `--web.enable-otlp-receiver`; it recommends a 30-minute out-of-order window because batching collectors send samples late, and copies non-promoted resource attributes onto a `target_info` series for query-time joins ([Prometheus OTel guide](https://next.prometheus.io/docs/guides/opentelemetry/)).

### Aggregating in the Stream

*Dropping a label before storage turns many series into one, which is the cheapest cardinality cut, but it only gives correct sums if every input for an output series reaches the same aggregator.*

VictoriaMetrics' stream aggregation is a representative design: a rule matches series, keeps or drops labels (`by` / `without`), sums over an `interval`, and emits outputs such as `total`, `rate_sum`, `quantiles(0.5, 0.99)` or `histogram_bucket` ([VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/stream-aggregation)).

- **State is in memory**, so a restart loses the current interval, and the first and last intervals after a restart or reload are dropped by default (ibid.).
- **Sharding must follow the output labels.** A plain load balancer splits one output series across aggregators, each emitting a partial sum. The docs require sharding on a subset of the `by` labels, never on histogram bucket labels such as `le`, and a unique label per aggregator so outputs do not collide (ibid.). This is the [[Partitioning]] problem applied to aggregation keys.
- **Late samples** are dropped or counted into the wrong interval, the same problem [[Watermarks and Late Data]] treats for stream processors. Monarch handles it with an explicit admission window (below).

### Cardinality Limits

*Limits exist at every tier, and they fail in different ways: whole scrapes fail, combinations fold into an overflow bucket, or tenants are throttled.*

| Where | Limit | What happens when exceeded |
|---|---|---|
| Prometheus scrape | `sample_limit`, `label_limit`, label name and value length limits | The whole scrape is treated as failed ([config](https://prometheus.io/docs/operating/configuration/)) |
| Prometheus scrape | `target_limit` | The targets are marked failed without being scraped (ibid.) |
| OTel SDK | 2,000 attribute combinations per metric stream (default) | Extra combinations merge into one point tagged `otel.metric.overflow=true`; totals stay right but filtered queries undercount ([OTel](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/)) |
| Multi-tenant backend | Per-tenant series and rate limits | Writes rejected with 4xx or 429, see [[Rate Limiting]] and [[Multi-Tenant Storage QoS]] |

The OTel guide's sizing rules: with cumulative temporality the SDK keeps every combination it has ever seen, so a high-cardinality attribute eventually overflows; with delta only the combinations active in one export cycle count, but a fleet of 1,000 pods at 2,000 each can still send 2 million series to the backend ([OTel](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/)).

### Storing Samples: Compression and Blocks

*Points compress to about a byte each because consecutive timestamps are evenly spaced and consecutive values are usually equal or close.* The full encoding tables, Prometheus's block and index layout, and newer codecs (Chimp, ALP, XOR2) are in [[Time-Series Storage Engines]].

Gorilla's encoding ([Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf); [Colyer's summary](https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/)):

- **Timestamps:** store the delta of deltas, $D = (t_n - t_{n-1}) - (t_{n-1} - t_{n-2})$. For a 15-second scrape at 0, 15, 30, 45 s, $D = 0$ from the third point on, and a zero costs one bit. About 96% of timestamps took one bit.
- **Values:** XOR each float with the previous one and store only the meaningful bits; an identical value costs one bit, which happened for about 51% of values.
- **Blocks:** two-hour blocks, after which compression gains flatten; result 1.37 bytes per point instead of 16.

Prometheus's [[Time-Series Storage Engines|TSDB]] uses the same family: an in-memory head block protected by a [[Write-Ahead Logging|WAL]], two-hour blocks, float chunks of at most 1,024 bytes, and varbit delta encodings for native histograms ([spec](https://prometheus.io/docs/specs/native_histograms/)). Mimir's ingesters cut blocks every two hours and upload them to [[Object Storage]] ([Mimir](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/)), the pattern of [[Databases on Object Storage]].

### Downsampling and Retention

*Downsampling exists to make year-long queries fast, not to save space, and it must keep enough per-interval aggregates for counters and histograms to still be correct.*

Thanos's compactor is the reference ([Thanos](https://thanos.io/tip/components/compact.md/)):

- Raw blocks older than 40 hours get a 5-minute copy; 5-minute blocks older than 10 days get a 1-hour copy.
- Each interval keeps count, sum, min, max and a counter aggregate, so `rate` still sees resets; native histograms keep only counter, count and sum.
- Keeping all three resolutions can roughly triple storage. Retention is set per resolution, and a raw retention shorter than 40 hours deletes data before it is ever downsampled.

Downsampled data is a [[Materialized Views and Derived Data|derived view]] of the raw data, so the same freshness and backfill questions apply.

### Planet Scale: Monarch

*Monarch shows what changes when one system serves a whole company: push instead of pull, memory instead of disk, zones instead of one cluster, and aggregation at ingest instead of at query time.* All facts here are from the paper ([Monarch, VLDB 2020](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)).

- **Zones.** 38 zones across five continents in 2019, each autonomous; each target's location field picks its zone. Leaves hold data in memory; ingestion routers and leaf routers place it; range assigners move key ranges between leaves; root and zone mixers split and merge queries; a field-hints index of trigram-style fragments cuts query fanout.
- **Push, not pull.** Early Monarch pulled, which needed discovery services and proxies that hurt scale.
- **Lexicographic sharding.** All of a target's series land on one leaf, so many queries finish on one leaf; the paper lists this as its main lesson. See [[Partitioning]] and [[Auto-Sharding]].
- **Collection aggregation.** Clients write deltas; leaves bucket them by end time and reduce them (for example, sum). An admission window $T_W = T_D + (\text{TT.now.latest} - \text{TT.now.earliest})$ with $T_D = 10$ s rejects late deltas, using TrueTime bounds ([[Time and Clocks]], [[Clock Synchronization]]). On average 36 input series collapse into one, sometimes over a million, at about 25% of the CPU of the alternative.
- **Standing queries.** About 95% of queries are standing (alerting and recording); up to 95% of those run entirely inside one zone, which keeps alerting up during partitions.
- **Distributions with exemplars.** Histogram values can carry an exemplar, such as a trace ID, per bucket, the idea Remote-Write 2.0 now carries (see [[Distributed Tracing and Sampling]]).

## ***Where It Is Now***
---
*As of December 2026, exponential histograms are stable in Prometheus and becoming default in Kubernetes, OpenTelemetry and Prometheus are converging on start timestamps and delta ingestion, and the big backends have moved their write paths onto durable logs.*

| Date | What happened |
|---|---|
| Nov 3, 2025 | Grafana Mimir 3.0: ingest storage through Kafka is the preferred architecture; its new query engine cuts peak memory by up to 92% ([Grafana](https://grafana.com/blog/grafana-mimir-3-0-release-all-the-latest-updates/); [Mimir docs](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/)). |
| Dec 2, 2025 | Prometheus 3.8.0: native histograms stable but opt-in via `scrape_native_histograms`; from 3.9 the old feature flag does nothing ([announcement](https://groups.google.com/g/prometheus-announce/c/NqC1FhcgA-s)). The spec says both scraping and sending them default to on in v4 ([spec](https://prometheus.io/docs/specs/native_histograms/)). |
| Apr 2, 2026 | Prometheus 3.11.0: `</` and `>/` operators trim native histograms; experimental `histogram_quantiles`, start-timestamp storage (`st-storage`) and `xor2-encoding` ([announcement](https://groups.google.com/g/prometheus-announce/c/Axt7kSjkJLs)). |
| Aug 6, 2026 | OpenTelemetry publishes its cardinality-limits guide (2,000-combination default, overflow point) ([OTel](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/)). |
| Sep 11, 2026 | Kubernetes 1.37 turns native histograms on by default for its own latency metrics (beta) ([Kubernetes](https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/)). |
| Sep 24, 2026 | Prometheus 3.15.0: `st-storage` enables the XOR2 float chunk encoding automatically ([releases](https://github.com/prometheus/prometheus/releases/)). |
| Nov 30, 2026 | Prometheus 3.17.0-rc.0: deprecates `otlp-deltatocumulative` in favour of `otlp-native-delta-ingestion`; lets PromQL read custom-bucket native histograms as classic ones; adds experimental stateless Remote-Write modes (ibid.). |
| Dec 2026 | The Remote-Write 2.0 spec is still 2.0-rc.4 and marked experimental ([PRW spec](https://prometheus.io/docs/specs/prw/)). |

## ***Trade-offs & Open Problems***
---
*Most choices here trade accuracy for cost or availability; the hard open problems are cardinality that users actually need, and making delta and cumulative worlds agree.*

- **Cumulative vs delta.** Cumulative survives lost samples and needs no server state, but makes the SDK remember every series it has seen; delta lets senders forget, but a lost point is lost data and conversion needs one stateful owner per series ([OTel data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)).
- **Resolution vs buckets.** Halving relative error doubles the buckets for the same range ([OTel](https://opentelemetry.io/blog/2023/exponential-histograms/)). Limits silently lower resolution, which a dashboard does not show.
- **Custom buckets.** Classic histograms converted to custom-bucket native histograms only keep boundaries that match exactly; a layout change with no matches can leave only the overflow bucket ([spec](https://prometheus.io/docs/specs/native_histograms/)).
- **Boundary conventions.** Formats that use lower-inclusive buckets convert with worst-case error at every boundary ([OTel data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)).
- **Cardinality limits change answers.** OTel's overflow point keeps totals right but makes per-label queries undercount, and it strips every attribute of the overflowed combination, not only the high-cardinality one ([OTel](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/)). Prometheus's limits drop a whole scrape, so one bad label hides a healthy target's other metrics.
- **Availability over consistency.** Monarch returns partial data and drops late writes, and memory-resident storage is expensive ([Monarch](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf)). Mimir's ingest storage reads are asynchronous by default, with a strong-read header that waits up to 20 s ([Mimir](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/)).
- **Downsampling costs space.** It speeds long queries but can triple storage ([Thanos](https://thanos.io/tip/components/compact.md/)).
- **Aggregators are a correctness hazard.** Wrong sharding or restarts produce partial sums and spikes ([VictoriaMetrics](https://docs.victoriametrics.com/victoriametrics/stream-aggregation)).
- **Alerting on metrics.** Pipelines feed [[Health Checking and Capacity Floors]], [[Change Risk and Deployment Analytics]] and [[Performance Regression Detection]]; a pipeline outage blinds them at the worst moment, which is why Monarch avoids depending on what it monitors.

## ***Resources***
---
*Specs first, then the two hyperscaler papers, then the open-source backends' design docs.*

- **Specs:** [Prometheus native histograms](https://prometheus.io/docs/specs/native_histograms/); [Remote-Write specs](https://prometheus.io/docs/specs/prw/); [OpenTelemetry metrics data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/); [Prometheus configuration](https://prometheus.io/docs/operating/configuration/); [Using Prometheus as an OTel backend](https://next.prometheus.io/docs/guides/opentelemetry/).
- **OpenTelemetry:** [Exponential histograms (2023)](https://opentelemetry.io/blog/2023/exponential-histograms/); [Cardinality limits guide (Aug 2026)](https://opentelemetry.io/blog/2026/cardinality-limits-in-opentelemetry/).
- **Papers:** [Monarch, VLDB 2020](https://www.vldb.org/pvldb/vol13/p3181-adams.pdf) ([Google Research page](https://research.google/pubs/pub50652/)); [Gorilla, VLDB 2015](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) and [Adrian Colyer's summary](https://blog.acolyer.org/2016/05/03/gorilla-a-fast-scalable-in-memory-time-series-database/).
- **Backends:** [Thanos compactor and downsampling](https://thanos.io/tip/components/compact.md/); [Mimir ingest storage](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/about-ingest-storage-architecture/); [Mimir 3.0 release](https://grafana.com/blog/grafana-mimir-3-0-release-all-the-latest-updates/); [VictoriaMetrics stream aggregation](https://docs.victoriametrics.com/victoriametrics/stream-aggregation).
- **Releases:** [Prometheus 3.0](https://prometheus.io/blog/2024/11/14/prometheus-3-0/); [3.8.0](https://groups.google.com/g/prometheus-announce/c/NqC1FhcgA-s); [3.11.0](https://groups.google.com/g/prometheus-announce/c/Axt7kSjkJLs); [all releases](https://github.com/prometheus/prometheus/releases/); [Kubernetes 1.37 native histograms](https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/).

## ***Related Notes***
---
*Where the histogram math, the transport and the consumers of metrics are covered.*

- [[Probabilistic Sketches]] — Mergeable quantile sketches (DDSketch, KLL) and the theory behind exponential histograms.
- [[Tail Latency and Hedging]] — Why fleet percentiles need merged histograms.
- [[Performance Regression Detection]] — Finding small, lasting shifts in these series.
- [[Change Risk and Deployment Analytics]] — Tying metric shifts to deployments.
- [[Health Checking and Capacity Floors]] — Alerting and health signals built on metrics.
- [[Logs and Streaming]] and [[Message Queues]] — The durable log and at-least-once delivery under remote write.
- [[Watermarks and Late Data]] — Late samples and admission windows.
- [[Partitioning]] and [[Auto-Sharding]] — Sharding series by key, as Monarch does.
- [[Rate Limiting]] and [[Multi-Tenant Storage QoS]] — Per-tenant ingest limits.
- [[Time-Series Storage Engines]] — Inside the TSDB: Gorilla and XOR2 encodings, head and blocks, inverted index, compaction, columnar engines.
- [[Write-Ahead Logging]], [[Object Storage]] and [[Databases on Object Storage]] — How TSDBs persist blocks.
- [[Materialized Views and Derived Data]] — Recording rules and downsampled data as derived views.
- [[Time and Clocks]] and [[Clock Synchronization]] — TrueTime bounds in Monarch's admission window.
- [[Reliability Patterns]] — Retries with backoff and idempotent receivers.
- [[Distributed Tracing and Sampling]] — Exemplars that link a histogram bucket to a trace, and how trace sampling decides which traces exist to link to.
