---
tags:
  - distributed-systems
  - infrastructure
  - observability
  - tracing
  - root-cause-analysis
  - critical-path
  - aiops
status: complete
sources:
  - https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf
  - https://www.usenix.org/conference/osdi14/technical-sessions/presentation/chow
  - https://muratbuffalo.blogspot.com/2015/03/the-mystery-machine-end-to-end.html
  - https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf
  - https://www.usenix.org/conference/atc22/presentation/zhang-zhizhou
  - https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/
  - https://github.com/IntelligentDDS/MicroRank
  - https://api.openalex.org/works/doi:10.1145%2F3442381.3449905
  - https://research.spec.org/icpe_proceedings/2024/companion/p1.pdf
  - https://ieeexplore.ieee.org/abstract/document/9521340
  - https://www.arxiv.org/pdf/2103.01782
  - https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf
  - https://dl.acm.org/doi/10.1145/3623278.3624771
  - https://www.asplos-conference.org/asplos2024/main-program/abstracts/index.html
  - https://arxiv.org/pdf/2604.16810
  - https://arxiv.org/html/2412.17015v5
  - https://arxiv.org/pdf/2606.27154
  - https://arxiv.org/html/2607.13548v1
  - https://arxiv.org/html/2608.21310
  - https://grafana.com/docs/tempo/latest/metrics-from-traces/
  - https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/
  - https://grafana.com/docs/grafana/latest/datasources/tempo/service-graph.md
  - https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/
  - https://grafana.com/docs/tempo/next/solutions-with-traces/solve-problems-metrics-queries/
  - https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/
  - https://docs.honeycomb.io/investigate/analyze/identify-outliers/
  - https://www.honeycomb.io/blog/introducing-ai-bubbleup
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#From Spans to a Model|From Spans to a Model]]
    - [[#The Critical Path|The Critical Path]]
    - [[#Selection Versus Baseline|Selection Versus Baseline]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Extracting the Critical Path|Extracting the Critical Path]]
    - [[#Features and Datasets From Traces|Features and Datasets From Traces]]
    - [[#Aggregating Traces Into Service Graphs|Aggregating Traces Into Service Graphs]]
    - [[#Querying Traces as Metrics With TraceQL|Querying Traces as Metrics With TraceQL]]
    - [[#Spectrum and Graph Ranking: MicroRank and TraceRCA|Spectrum and Graph Ranking: MicroRank and TraceRCA]]
    - [[#Counterfactual Methods: Sage|Counterfactual Methods: Sage]]
    - [[#Shapley Attribution: ShapleyIQ|Shapley Attribution: ShapleyIQ]]
    - [[#How These Methods Are Measured|How These Methods Are Measured]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Collecting traces (see [[Distributed Tracing and Sampling]]) is only half the job; the other half is turning millions of span trees into an answer to "which service, which call, made this slow or broken?". The answer comes from three moves: find the critical path, compare bad requests with good ones, and rank the services that explain the difference.*

- **Critical path first.** A request's latency is set by its longest chain of dependent work, not by its slowest span. Uber's CRISP walks each trace backward from the root's end to extract that chain; across more than 1 million traces the critical path averaged 33 spans against 112 in the full trace ([CRISP, ATC 2022](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)).
- **Model, then extract features.** Meta's Canopy turns raw events into a "modeled trace", then runs per-trace feature functions (critical-path time, country, page piece) into tables that engineers query; it grew to 2,852 columns across 45 queried datasets ([Canopy, SOSP 2017](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Aggregate into graphs and metrics.** Pairing each client span with its server span yields a service dependency graph with request, failure and latency counters per edge ([Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)); TraceQL metrics compute rates, quantiles and selection-versus-baseline comparisons straight from stored spans ([TraceQL functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/)).
- **Rank the suspects.** Research methods split traces into normal and abnormal and score services: by spectrum formulas weighted with PageRank (MicroRank, WWW 2021), by mining sets that abnormal traces share (TraceRCA, 2021), by counterfactual "what if this service were healthy" models (Sage, ASPLOS 2021), or by Shapley values that split the latency increase fairly (ShapleyIQ, ASPLOS 2024).
- **Where it is now (Dec 2026).** Benchmarks show the gap between lab and production: on RCAEval's Train Ticket faults the best trace method, TraceRCA, has 0.66 top-1 accuracy and MicroRank 0.16 ([RCAEval](https://arxiv.org/html/2412.17015v5)); LLM agents now lead the research but name the exact root cause set in only 20.7% of OpenRCA 2.0 cases on average ([OpenRCA 2.0](https://arxiv.org/pdf/2606.27154)).

## ***The Problem***
---
*Traces make the path of one request visible, but an incident is thousands of requests, hundreds of services and many simultaneous symptoms. The engineer's question is causal ("what changed that made this worse?"), while traces only record what happened.*

- **Volume beats eyeballs.** Uber runs about 4,000 microservices with 40,000 endpoints; its Jaeger backend takes roughly 400K to 1M spans per second, about 20 TB per day, and single traces reach 275K spans ([CRISP](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)). Nobody reads one trace at that scale, let alone a thousand.
- **Busy is not guilty.** In a fan-out, many spans run in parallel. Making a parallel span faster changes nothing if another branch finishes later; CRISP's worked example shows an operation that takes a large share of time but is not on the critical path, so optimizing it would not shorten the request ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).
- **Symptoms spread.** A slow database makes its callers slow, their queues fill, and upstream services time out. Every service on the path looks anomalous. Utilization-based heuristics pick the wrong one: Sage's authors found autoscaling-style rules misidentified most root causes, because high utilization often reflects backpressure rather than the culprit ([Sage](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf)). This is the same fan-out effect that makes one [[Gray and Fail-Slow Failures|fail-slow]] node stall a cluster.
- **The interesting data is sampled away.** Root-cause methods need both normal and abnormal traces; uniform sampling keeps few of the abnormal ones. At 1% sampling, ShapleyIQ's top-1 accuracy was 0.41 on unsampled data but 0.27 with the next-best sampler and 0.56 with Gleaner's diagnosis-aware sampler ([Gleaner](https://arxiv.org/pdf/2604.16810)).
- **Labels are rare.** Production incidents seldom come with a verified root cause, so most methods are unsupervised and most evaluations use injected faults on small benchmark apps (see [[#How These Methods Are Measured|How These Methods Are Measured]]).

## ***Foundations***
---
*Three ideas carry the rest of the note: a trace has to be turned into a clean model before you can analyze it, latency is decided by the critical path through that model, and diagnosis is a comparison between a selection of bad requests and a baseline of good ones.*

### From Spans to a Model

*Raw spans are messy: missing ends, skewed clocks, asynchronous hops. Analysis tools first rebuild a consistent graph of who waited for whom.*

- **Canopy's model elements.** Execution units (roughly threads), blocks (segments of computation in a unit), points (instant events) and edges (causal links that are not obvious from nesting, such as a queue hand-off) ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Event handlers build it.** Each event type has a handler that creates or fills model elements; a queue's enqueue, dequeue and complete events can become several blocks in different execution units joined by edges ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Cleanup passes.** Because instrumentation is buggy, builders close blocks missing end events, move points that fall outside their block, infer elements for services that sent no data, and align timestamps across hosts using causal edges. They also check invariants such as "no cycles" and record model errors ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Two kinds of child.** OpenTracing-style spans mark a child as *child-of* (the parent waits for it) or *follows-from* (fire and forget). Only child-of edges can be on the parent's critical path ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).
- **Clocks are the weak link.** Span times come from each host's clock, so only the parent-child relation is trusted; see [[Time and Clocks]] and [[Clock Synchronization]] for why the clocks disagree, and the client-server bounding rule in [[Distributed Tracing and Sampling]].

### The Critical Path

*The critical path is the chain of dependent work that set the request's end-to-end latency. Shrinking work on it shortens the request; shrinking work off it does not, until the path moves.*

$$
\text{CP}(G) = \arg\max_{\pi:\,S \rightsquigarrow F} \sum_{v \in \pi} w(v)
$$

*In plain English:* treat the request as a graph of tasks from a start node $S$ to a finish node $F$, weight each task by its duration, and take the heaviest path. A graph can have more than one critical path ([CRISP, Definition 1](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)).

- **Inclusive vs exclusive time.** If operation S spends 100 ms on the critical path and calls T, which is also on it for 80 ms, S's inclusive time is 100 ms and its exclusive time 20 ms ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)). Exclusive time is what S's own team can fix.
- **Slack.** Facebook's Mystery Machine (OSDI 2014) found that some requests have slack: server time is a small part of the critical path, and network and client time dominate. It proposed giving such requests lower priority, since "connections with considerable slack can be given a lower priority without affecting end-to-end latency" ([Murat Demirbas on the paper](https://muratbuffalo.blogspot.com/2015/03/the-mystery-machine-end-to-end.html)).
- **Why it matters for diagnosis.** CRISP fed only critical-path call paths into its anomaly detector instead of every call path, and the paper reports up to 50% fewer false alerts ([CRISP](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)).

### Selection Versus Baseline

*Almost every diagnosis tool, from a research algorithm to a dashboard button, compares the requests you are worried about (the selection) with the requests you are not (the baseline), and ranks whatever differs most.*

- **In products.** Honeycomb's BubbleUp compares a selection (for example a box drawn on a latency heatmap) with the baseline of everything else and charts, per field, how often each value appears in each group ([Honeycomb docs](https://docs.honeycomb.io/investigate/analyze/identify-outliers/)). TraceQL's `compare()` does the same over spans ([TraceQL functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/)).
- **In research.** MicroRank and TraceRCA split traces into normal and abnormal sets; TraceRCA's key idea is that a microservice with "more abnormal and less normal traces passing through it" is more likely the root cause ([TraceRCA](https://ieeexplore.ieee.org/abstract/document/9521340)). ShapleyIQ compares normal and abnormal executions per endpoint ([Gleaner](https://arxiv.org/pdf/2604.16810)).
- **The baseline must be healthy and comparable.** ShapleyIQ depends on having a healthy baseline for each endpoint ([Gleaner](https://arxiv.org/pdf/2604.16810)); MicroRank needs a "normal window" to learn each operation's average latency and variance, and its README prefers a longer one ([MicroRank](https://github.com/IntelligentDDS/MicroRank)). A baseline taken during a deploy or a traffic shift blames the wrong thing; see [[Change Risk and Deployment Analytics]] for canary-versus-control comparisons that face the same problem.

## ***How We Got Here***
---
*Trace analysis started as offline studies at the two companies with the most requests (Facebook, Google), moved into always-on pipelines and query languages, and then became a research field of its own (often called AIOps) with benchmarks and, since 2025, LLM agents.*

```mermaid
timeline
    title Trace analysis and root cause localization
    2014 : The Mystery Machine (OSDI) infers Facebook's causal model from 1.3M logged requests
    2017 : Canopy (SOSP) modeled traces and feature datasets at Meta
    2019 : Seer (ASPLOS) supervised performance debugging of microservices
    2021 : MicroRank (WWW) PageRank plus spectrum analysis
         : TraceRCA and MicroHECL localize root causes from traces
         : Sage (ASPLOS) counterfactual causal model, unsupervised
    2022 : CRISP (ATC) critical paths over Uber's Jaeger traces
    2024 : ShapleyIQ (ASPLOS) Shapley attribution, run at Alibaba Cloud
    2025 : RCAEval benchmark (WWW Companion), OpenRCA (ICLR)
    2026 : Gleaner diagnosis-aware sampling (Apr), Tempo 3.0 TraceQL metrics GA (Jun)
         : OpenRCA 2.0 labels propagation paths (Jun), AI BubbleUp (Aug)
```

- **Inferring the model (2014).** The Mystery Machine did not have explicit parent links. It required each log record to carry a request ID, host, local timestamp, event name and task name, started from a hypothesized call graph, and refuted relationships whenever a trace was a counterexample. Over 1.3 million home page requests in 30 days, the graph had 80K to 100K relationships and needed about 400K traces to converge ([Murat Demirbas](https://muratbuffalo.blogspot.com/2015/03/the-mystery-machine-end-to-end.html); [OSDI page](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/chow)).
- **Decoupling the model (2017).** Canopy kept instrumentation low level and built the model in the backend, so the model could change without redeploying legacy code: the RPC model went through five revisions, and older instrumentation still worked ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Microservice benchmarks (2019 to 2021).** Open-source apps such as Train Ticket and Sock Shop made it possible to inject faults and score algorithms. Seer used supervised learning and kernel-level queue tracking; Sage removed the labels and the kernel instrumentation ([Sage](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf)).
- **Industrial deployment (2021 to 2024).** Alibaba's MicroHECL handled over 600 issues with top-3 hit rate 68% and cut localization time from over 30 minutes to about 5 ([MicroHECL preprint](https://www.arxiv.org/pdf/2103.01782)); TraceRCA was deployed at a large commercial bank ([TraceRCA](https://ieeexplore.ieee.org/abstract/document/9521340)); ShapleyIQ ran on an Alibaba Cloud system for over a year ([ASPLOS 2024 abstracts](https://www.asplos-conference.org/asplos2024/main-program/abstracts/index.html)).
- **Query languages (2023 to 2026).** Trace stores added metrics over spans, so service graphs, RED metrics and comparisons became queries rather than offline jobs. Tempo 3.0 (June 2026) made TraceQL metrics generally available ([Grafana](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/)).

## ***How It Works***
---
*The pipeline below goes from one trace (critical path) to many traces (features, service graphs, TraceQL metrics) to a ranked list of suspects (spectrum, counterfactual and Shapley methods), then to how those rankings are scored.*

```mermaid
flowchart LR
    T[Raw spans] --> M[Model builder<br/>repair, align clocks]
    M --> CP[Critical path<br/>per trace]
    M --> F[Feature extraction<br/>per trace]
    M --> SG[Service graph<br/>client-server pairs]
    CP --> A[Anomaly detection<br/>abnormal vs normal]
    F --> A
    SG --> R[Ranking<br/>spectrum, counterfactual, Shapley]
    A --> R
    R --> E[Ranked suspects<br/>service, instance, resource]
```

### Extracting the Critical Path

*CRISP walks backward from the end of the root span, each time jumping into the child that the parent was last waiting for. Work that overlapped and finished earlier is skipped, because the parent was waiting on something else.*

1. **Start at the end.** Begin at the end time of the top-level span and step backward through synchronization events (children finishing or being created) ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).
2. **Follow the last-finishing child (LFC).** Sort children by finish time, recurse into the one that finished last, then continue backward from where that child started.
3. **Pick the next late arriver.** From that start time, choose the child that returned just before it. Children that finished after the LFC started (they overlapped it) are ignored, and a child fully enclosed by another child is excluded.
4. **Gaps belong to the parent.** Time between children is the parent's own (exclusive) time on the critical path.
5. **Repair skew.** A child that ends after its parent is truncated to the parent's end, and the shift carries to later siblings; a child entirely outside its parent's time range is dropped with its descendants; small sibling overlaps are tolerated so serial calls do not look concurrent ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).

**Worked example (mine, following CRISP's rules).** Root span R runs 0 to 100 ms. It calls A (5 to 40 ms) and B (10 to 60 ms) in parallel, then C (65 to 95 ms).

```mermaid
gantt
    title Root span R and its children (ms)
    dateFormat x
    axisFormat %L
    section Spans
    R (root)         :r, 0, 100ms
    A                :a, 5, 35ms
    B                :crit, b, 10, 50ms
    C                :crit, c, 65, 30ms
```

- Backward from 100 ms, the last-finishing child is C (95 ms): R's own time 95 to 100 is on the path, then C's 30 ms.
- From C's start (65 ms), the child that returned just before is B (60 ms): R's own 60 to 65, then B's 50 ms.
- From B's start (10 ms), no child finished before 10 ms (A finished at 40, overlapping B), so R's own 0 to 10 closes the path.

| Segment | On critical path | Time |
|---|---|---|
| R exclusive (0 to 10, 60 to 65, 95 to 100) | yes | 20 ms |
| B | yes | 50 ms |
| C | yes | 30 ms |
| A | no | 0 of its 35 ms |

The path sums to 100 ms, the request's latency. Speeding A up saves nothing; cutting B by 15 ms cuts the request by 15 ms, but only until B finishes before A does (at 40 ms), after which A becomes the late arriver and the path moves.

- **Scale at Uber.** CRISP ran as a daily job over the last two weeks of traces, about 200 GB and 18 million spans per day for roughly 256 CPU-hours; a top-down analysis of 10K traces (6.8 GB) took 48 s on 16 cores ([CRISP](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)).
- **Outputs.** An interactive heat map of call paths to the top operations by percentile, flame graphs of critical-path breakdowns and a text summary, aggregated at P50, P95 and P99 so the tail does not swamp the totals ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).
- **A finding.** For one operation, a CPU model with about 9% higher clock speed gave about 15% lower P50 latency, while the slower CPU's tail latency was about 1.5x higher ([Uber, CRISP](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/)).

### Features and Datasets From Traces

*Canopy's lesson is that engineers rarely look at single traces; they query tables of per-trace features. A small language turns each modeled trace into rows, and the rows go to ordinary analytics stores.*

- **The extraction function.** Features come from $f: \text{Trace} \to \text{Collection}\langle\text{Row}\langle\text{Feature}\rangle\rangle$, stateless and one trace at a time. One dataset has a row per trace (latency, country, browser); another a row per page piece keyed by (TraceID, PagePieceID) ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Feature kinds.** Labels from trace elements, aggregations (block counts, counter changes), and structural or critical-path statistics. For example, "resource time on the critical path" filters the critical path's edges by type `resource` and sums their durations; `CriticalPath(Begin->DisplayDone)` computes the path between two points ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Datasets.** Each has an owner, a filter, an extraction expression and an output (Scuba for real-time queries, Hive offline). They grew from 35 in November 2015 to 129 in April 2017; over six months of queries, the most-used column (page load latency) appeared in 23,224 queries and the median column in 70 ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).

**Case studies from Canopy** ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)):

| Symptom | Feature that found it | Cause |
|---|---|---|
| Initial display time up 300 ms (~13%), March 2017 | Group by page piece | UserInput added 10 kB of CSS to the critical path; early flush reconfigured |
| Low-priority "Suggestions" piece on the server critical path in 10.4M requests | Custom critical-path feature | A server bug treated some asynchronous continuations as blocking |
| Global page load up ~50 ms, Dec 2016 to Jan 2017 | Split by extracted country | Internet disruptions to the Indian subcontinent |
| Slow pages, Feb 2017 | Database time on the critical path | Expensive query without an index; fix cut the query 99% and page load 50% |

The third row is the pattern to remember: a global regression that was really a regional one, found by slicing on a feature rather than by reading traces.

### Aggregating Traces Into Service Graphs

*Pair every client span with the server span it called, count the pairs, and you get a live map of which services call which, with request, error and latency metrics on each edge.*

- **Pairing rules.** A `client` span pairs with a `server` span; a `producer` span pairs with a `consumer` span; a `client` span carrying a database attribute (`db.namespace`, `db.name`, `db.system` or `db.system.name`) forms an edge to a database node ([Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)).
- **In-memory store.** The processor "keeps every span that can form a request pair in an in-memory store" until its partner arrives or a wait time passes, then records the edge. All spans of a trace must reach the same processor instance, the same routing constraint as tail sampling in [[Distributed Tracing and Sampling]] and a case of [[Partitioning]] by trace ID ([Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)).
- **Virtual nodes.** A root `server` span with no client gets a virtual client, named from configured peer attributes or `user`; a `client` span with no matching server becomes an edge to a virtual server named by the first peer attribute found (`peer.service`, `db.name`, `db.system`, `db.system.name` by default). This is how uninstrumented databases and third-party APIs still appear on the map ([Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)).
- **Metrics per edge.** `traces_service_graph_request_total`, `traces_service_graph_request_failed_total` and the histograms `traces_service_graph_request_server_seconds` and `traces_service_graph_request_client_seconds`, each labeled `client`, `server` and `connection_type`; `traces_service_graph_unpaired_spans_total` and `..._dropped_spans_total` count what could not be paired ([Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/)). The OpenTelemetry Collector's `servicegraph` connector and Grafana Alloy implement the same idea.

**Worked example (mine).** `checkout` makes 1,000 calls to `payments` in a minute; 12 fail. The client spans measure a median of 180 ms, the server spans 40 ms. The edge's metrics show a 1.2% error rate and about 140 ms between "checkout sent" and "payments received" plus "payments replied" and "checkout got it". That gap points at the network, a proxy or queueing in front of `payments`, not at `payments` itself, which is why the two histograms are kept separately.

- **What a service graph loses.** It is an aggregate: it says the `checkout → payments` edge got slower, not which requests or which path through the graph. Root-cause methods below start from the graph but go back to traces to tell cause from victim.

### Querying Traces as Metrics With TraceQL

*TraceQL metrics compute time series from stored spans at query time, so you can ask a new question about latency or errors without having defined a metric for it beforehand.*

- **What it is.** Prometheus-style time series computed from spans when you query, with a PromQL-inspired syntax that supports a subset of PromQL's features with different semantics, needing no separate time-series database ([Tempo docs](https://grafana.com/docs/tempo/latest/metrics-from-traces/)). The metrics-generator's span metrics, by contrast, are precomputed RED metrics (`traces_spanmetrics_calls_total` and friends) written to a [[Time-Series Storage Engines|time-series store]].
- **Why the two can disagree.** Spans that arrive after the metrics-generator's ingestion slack (default 30 s) are never counted there but TraceQL still finds them, and series over the active-series limit go to an overflow bucket labeled `metric_overflow="true"` ([Tempo docs](https://grafana.com/docs/tempo/latest/metrics-from-traces/)).

Queries, quoted from the docs ([functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/); [solutions](https://grafana.com/docs/tempo/next/solutions-with-traces/solve-problems-metrics-queries/)):

```
{ span:status = error } | rate()
{ span:name = "GET /:endpoint" } | quantile_over_time(span:duration, .99, .9, .5)
{ } | histogram_over_time(span:duration) by (span.http.target)
{ resource.service.namespace="ditl-demo-prod" && kind=server } | rate() by (resource.service.name)
{ resource.service.name = "foo" } | rate() by (span.http.url)  | topk(10)
{ resource.service.name="a" && span.http.path="/myapi" } | compare({span:status=error})
```

| Query | What it answers |
|---|---|
| `rate()` on errors | How many error spans per second, across everything |
| `quantile_over_time(span:duration, .99, .9, .5)` | p99, p90 and median latency of one endpoint over time |
| `histogram_over_time ... by (span.http.target)` | The full latency shape per HTTP target, to see a second mode appear |
| `rate() by (resource.service.name)` | Server-side request rate per service in one namespace |
| `topk(10)` | The 10 busiest URLs at each point in time (the set can change) |
| `compare({span:status=error})` | Which attribute values are over-represented in error spans versus the rest |

- **`compare()` is selection versus baseline.** It splits spans into a selection (matching the filter) and a baseline (all others) and returns a series per attribute and value, labeled `__meta_type` `selection` or `baseline`; an optional second argument sets how many top values per attribute (1 to 1000, default 10). It cannot be combined with `topk`, comparisons or arithmetic, and it drives the Comparison tab in Grafana's Traces Drilldown ([TraceQL functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/)).
- **Sampling-aware queries.** An experimental `with(extrapolate=true)` hint scales results by the sampling rate in `tracestate`; the docs say it should not be enabled in production ([TraceQL functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/)). The estimator behind it is the adjusted count in [[Distributed Tracing and Sampling]].

### Spectrum and Graph Ranking: MicroRank and TraceRCA

*Borrowed from software testing: a line of code that appears in many failing tests and few passing ones is suspicious. Replace "line" with "service" and "test" with "trace", weight by how central the service is, and you get a ranking.*

- **MicroRank (WWW 2021).** Extracts service latency from traces, detects anomalies against a normal window, then combines PageRank with spectrum analysis to rank the service instances most likely to cause the latency issue ([MicroRank](https://github.com/IntelligentDDS/MicroRank); [paper metadata](https://api.openalex.org/works/doi:10.1145%2F3442381.3449905)). Its README warns that accuracy can fall in large systems, with intermittent failures and with broken traces.
- **The spectrum score.** A 2024 extension of MicroRank shows the shape: build service call graphs from normal and abnormal traces separately, weight each service by PageRank, and score it with the Ochiai factor ([ICPE 2024](https://research.spec.org/icpe_proceedings/2024/companion/p1.pdf)).

$$
\text{Ochiai}(s) = \frac{O_{ef}(s)}{\sqrt{\big(O_{ef}(s) + O_{ep}(s)\big)\big(O_{ef}(s) + O_{nf}(s)\big)}}
$$

*In plain English:* $O_{ef}$ counts abnormal traces that pass through service $s$, $O_{ep}$ normal traces that pass through it, and $O_{nf}$ abnormal traces that avoid it, so $O_{ef} + O_{nf}$ is all abnormal traces. A service scores high when it is in most abnormal traces and few normal ones. MicroRank-style methods replace raw counts with PageRank-weighted ones.

**Worked example (mine, raw counts).** 10 abnormal and 20 normal traces:

| Service | In abnormal | In normal | Ochiai |
|---|---|---|---|
| `frontend` | 10 | 20 | $10/\sqrt{30 \cdot 10} = 0.58$ |
| `inventory` | 9 | 4 | $9/\sqrt{13 \cdot 10} = 0.79$ |
| `search` | 3 | 10 | $3/\sqrt{13 \cdot 10} = 0.26$ |

`frontend` sits on every trace, so it cannot separate good from bad; `inventory` appears in 9 of 10 abnormal traces but only 4 of 20 normal ones and ranks first.

- **TraceRCA (2021).** Unsupervised, in three stages: trace anomaly detection, suspicious microservice set mining (finding the sets of services that abnormal traces share and normal ones do not), and ranking. It beat state-of-the-art unsupervised approaches by 44.8% in top-1 accuracy and was deployed at a large commercial bank ([TraceRCA](https://ieeexplore.ieee.org/abstract/document/9521340)).
- **MicroHECL (Alibaba, 2021).** Builds a dynamic service call graph, detects anomalies per type (response time with a one-class SVM, error counts with a random forest, traffic with 3-sigma), follows anomaly propagation chains, prunes branches below a Pearson correlation of 0.7, and ranks candidates by correlation with the entry service's business metric. On 75 availability issues its top-1 hit rate was 0.48 against 0.32 and 0.35 for two earlier methods ([MicroHECL preprint](https://www.arxiv.org/pdf/2103.01782)).

### Counterfactual Methods: Sage

*Ask the model "if this one service had behaved normally, would the request still have missed its latency target?" The service whose repair fixes the outcome is the culprit, even if every service on the path looks slow.*

- **Causal Bayesian network from traces.** Sage (Cornell and Google, ASPLOS 2021) builds a network from the RPC dependency graph whose nodes are resource metrics, client and server latencies, network delays and latent variables. Latency is assumed to flow from back end to front end: an RPC's latency depends on its children's ([Sage](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf)).
- **Counterfactuals with a graphical VAE.** One small conditional VAE per microservice, wired like the network. For each service, Sage resets its metrics to normal values (medians from periods that met the latency target) and generates the counterfactual end-to-end latency; if the target is met, that service is the culprit. A second pass picks the resource (CPU, memory, network) ([Sage](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf)).
- **Results.** Over 93% accuracy identifying the root cause of latency violations; inference about 49 to 62 ms; with 5 to 50% of microservices uninstrumented, Sage stayed around 89 to 94% while the supervised Seer fell from 90% to 34% on the Social Network app. With 1% trace sampling, overhead was about 2.6% at p99 ([Sage](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf)).
- **Why counterfactual beats correlation.** A queue in front of a slow database makes its callers' latency correlate perfectly with the database's; only asking "what if the database were normal" separates cause from victim. This is the mechanism behind the backpressure misdiagnoses in [[#The Problem|The Problem]].

### Shapley Attribution: ShapleyIQ

*When an end-to-end latency increase has several contributing services, Shapley values from cooperative game theory split the increase among them fairly, including when their effects overlap through parallel calls.*

- **ShapleyIQ (Alibaba, ASPLOS 2024).** Uses Shapley values on a causal graph to quantify how each component's anomaly influences end-to-end performance. A new splitting-invariance property decomposes the computation, which otherwise grows exponentially with the number of components. It ran on an Alibaba Cloud infrastructure system for over a year with an 83.3% reduction in system failures, and reached 97.3% top-1 accuracy on Train Ticket ([ASPLOS 2024 abstracts](https://www.asplos-conference.org/asplos2024/main-program/abstracts/index.html); [ACM DL](https://dl.acm.org/doi/10.1145/3623278.3624771)).

$$
\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(|N|-|S|-1)!}{|N|!}\,\big(v(S \cup \{i\}) - v(S)\big)
$$

*In plain English:* add the anomalous services back one at a time in every possible order; a service's share is its average marginal effect on latency. The shares always sum to the total change, which is why Shapley values are a "fair" split.

**Worked example (mine, illustrating the idea rather than ShapleyIQ's exact model).** A frontend does 10 ms of work and calls A and B in parallel, so latency is $10 + \max(A, B)$. Normally A = 40 ms and B = 50 ms (latency 60 ms); during the incident A = 90 ms and B = 70 ms (latency 100 ms). Let $v(S)$ be the latency when only the services in $S$ are anomalous:

| Anomalous set $S$ | Latency $v(S)$ |
|---|---|
| none | $10 + \max(40, 50) = 60$ |
| {A} | $10 + \max(90, 50) = 100$ |
| {B} | $10 + \max(40, 70) = 80$ |
| {A, B} | $10 + \max(90, 70) = 100$ |

$\phi_A = \tfrac12[(100-60) + (100-80)] = 30$ ms and $\phi_B = \tfrac12[(80-60) + (100-100)] = 10$ ms; together they explain the full 40 ms. A naive "how much did each service slow down" says A +50 and B +20, overstating both; "remove one and see" says fixing B alone saves nothing, which is true today but hides that B is next in line.

- **Dependence on sampling.** Because it compares normal and abnormal executions per endpoint, ShapleyIQ is the method most hurt by losing the baseline in sampling: at 1% its top-1 accuracy ranged from 0.27 to 0.56 depending on the sampler ([Gleaner](https://arxiv.org/pdf/2604.16810)).

### How These Methods Are Measured

*Root-cause methods are scored by injecting known faults into benchmark microservice apps and checking whether the injected service appears in the top k of the ranking. The numbers are useful for comparing methods and misleading as a forecast of production accuracy.*

- **Metrics.** $AC@k$ is the share of cases where the true root cause is in the top $k$; $Avg@k$ is the mean of $AC@1$ through $AC@k$ ([RCAEval](https://arxiv.org/html/2412.17015v5)).

$$
Avg@k = \frac{1}{k}\sum_{j=1}^{k} AC@j
$$

*In plain English:* reward finding the culprit early in the list. **Worked example:** a method with $AC@1 = 0.5$, $AC@2 = 0.7$, $AC@3 = 0.8$ has $Avg@3 = 2.0/3 \approx 0.67$.

- **RCAEval (WWW Companion 2025).** 735 failure cases, 11 fault types, 3 systems (Online Boutique 12 services, Sock Shop 15, Train Ticket 64); the RE2 and RE3 sets include traces. On Train Ticket's RE2 faults, TraceRCA averaged Avg@5 0.77 (AC@1 0.66) while MicroRank averaged 0.31 (AC@1 0.16, and 0 on disk faults) ([RCAEval](https://arxiv.org/html/2412.17015v5)).
- **Gleaner's fault set (2026).** 161 fault-injection cases on Train Ticket across 16 fault types and 1,474,537 traces, scored with three RCA methods (MicroRCA, Nezha, ShapleyIQ); two learning-based methods scored under 10% and were dropped ([Gleaner](https://arxiv.org/pdf/2604.16810)).
- **Process, not just outcome.** OpenRCA 2.0 labels the propagation path from cause to symptom, not only the root cause, using known fault injections and admitting a path only if structural, statistical and temporal checks pass: 500 cases from 3 systems, 27 fault kinds, 7.5 causal edges per case on average ([OpenRCA 2.0](https://arxiv.org/pdf/2606.27154)).

## ***Where It Is Now***
---
*As of December 2026, production tooling has settled on critical paths, service graphs and selection-versus-baseline comparisons, while research has moved to LLM agents that read traces, metrics and logs together, and to benchmarks that check whether their reasoning holds up.*

| Date | What happened |
|---|---|
| Apr 18, 2026 | Gleaner (CUHK-Shenzhen) samples traces for diagnosis, not just for storage: at 1% it lifts ShapleyIQ's top-1 accuracy to 0.56 from 0.27 with the next-best sampler, at about 0.74 ms per trace ([Gleaner](https://arxiv.org/pdf/2604.16810)). |
| Jun 2026 | Tempo 3.0 makes TraceQL metrics generally available ([Grafana](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/)); the current docs (v3.1) describe `compare()`, `topk` and the experimental extrapolation hint ([TraceQL functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/)). |
| Jun 30, 2026 | OpenRCA 2.0: across 11 frontier LLM agents, exact root-cause set match averaged 20.7% (best 29.4%), naming at least one correct service 76.0%, and edge F1 on the propagation path only 43.4% ([OpenRCA 2.0](https://arxiv.org/pdf/2606.27154)). |
| Jul 15, 2026 | On OpenRCA's telemetry, classical causal discovery (PC, FCI, Granger, LiNGAM) scored 0 top-1 on one domain and a trace-tree agent 0.00; a structured multi-agent pipeline stayed below 60% full accuracy even with curated domain knowledge ([QPIAI study](https://arxiv.org/html/2607.13548v1)). |
| Aug 5, 2026 | Honeycomb adds AI-generated summaries on top of BubbleUp's selection-versus-baseline ranking, which it calls "an add-on, never a replacement" ([Honeycomb](https://www.honeycomb.io/blog/introducing-ai-bubbleup)). |
| 2026 | A trajectory study of 9 agent frameworks (including Claude Code) over 5,000 runs: top-1 accuracy ranged from 42.6% to 90.0% on RCABench, edge F1 never exceeded 0.67 even when localization succeeded, and accuracy fell with causal-chain depth ([trajectory study](https://arxiv.org/html/2608.21310)). |

- **The agent picture.** Successful agent runs stay on the fault's impact surface and use what they retrieve; failed runs drift to unrelated services and repeat shallow queries. Some models stayed mostly in trace and log loops and rarely checked metrics, while others pivoted to dependency mapping and resource probing in 82.8% of runs ([trajectory study](https://arxiv.org/html/2608.21310)). Agents name the right service more often than they can show the path that connects it to the symptom, which OpenRCA 2.0 calls an "ungrounded diagnosis" ([OpenRCA 2.0](https://arxiv.org/pdf/2606.27154)).
- **The production picture.** The methods that run at scale are the cheap, explainable ones: critical-path breakdowns (CRISP, Canopy), service graphs and RED metrics generated from spans, and comparison views. The ranking algorithms (MicroRank, TraceRCA, ShapleyIQ) appear in vendor and in-house tools, but public evidence of their production accuracy is limited to the deployments their own papers report.
- **Sampling and analysis are converging.** Diagnosis-aware sampling (Gleaner) and retroactive sampling (Hindsight, in [[Distributed Tracing and Sampling]]) both exist because RCA needs the abnormal traces and a healthy baseline, which uniform head sampling throws away.

## ***Trade-offs & Open Problems***
---
*Every method trades cost, explainability and the assumptions it makes about how faults spread. None of them handles the hardest incidents (gray failures, multiple causes, faults outside the traced code) well.*

| Approach | Needs | Strength | Weakness |
|---|---|---|---|
| Critical path (CRISP, Canopy) | Complete, parent-linked traces | Exact, explainable, cheap per trace | Says where time went, not why; clock skew and missing spans distort it |
| Selection vs baseline (BubbleUp, `compare()`) | A healthy, comparable baseline | Fast, human in the loop | Finds correlates, not causes; a busy attribute value can look guilty |
| Spectrum + PageRank (MicroRank) | Many normal and abnormal traces | No labels, simple | Low accuracy on some fault types (AC@1 0.16 in RCAEval) |
| Set mining (TraceRCA) | Normal and abnormal traces | Best trace-only results in RCAEval | Service-level only; no resource-level cause |
| Counterfactual (Sage) | Metrics plus traces, trained model | Separates cause from victim | Model training and retraining; assumes backend-to-frontend latency flow |
| Shapley (ShapleyIQ) | Causal graph and per-endpoint baselines | Fair split of overlapping effects | Sensitive to sampling; exponential cost without its decomposition |
| LLM agents | All telemetry plus tools | Read logs, metrics and traces together | Low exact accuracy, ungrounded reasoning, cost per incident |

- **Cause or victim.** Every service on a slow path looks anomalous. Counterfactual and Shapley methods address this formally; spectrum and comparison methods rely on the baseline to cancel out shared victims like `frontend` in the worked example above.
- **Gray failures defeat thresholds.** A component that is slow but not failing, or failing for only some callers, may never cross an anomaly detector's threshold; see differential observability in [[Gray and Fail-Slow Failures]].
- **The cause is often outside the trace.** A deploy, a config push or a noisy neighbor does not appear as a span. Joining trace analysis with change events is the job of [[Change Risk and Deployment Analytics]] and [[Safe Configuration Rollout]]; resource contention shows up only through metrics ([[Metrics Pipelines and Histograms]]).
- **Asynchronous and batched work.** Queue hand-offs and batched writes break the tree model (one batch serves many traces); Canopy's DAG model handles them, most RCA methods assume a tree or acyclic call graph. The Mystery Machine explicitly assumed an acyclic graph ([Murat Demirbas](https://muratbuffalo.blogspot.com/2015/03/the-mystery-machine-end-to-end.html)).
- **Benchmarks are small and synthetic.** Train Ticket has 64 services; Uber has about 4,000. Injected faults are clean single causes. OpenRCA 2.0's propagation labels and the 2026 trajectory study are attempts to measure reasoning rather than lucky guesses ([OpenRCA 2.0](https://arxiv.org/pdf/2606.27154); [trajectory study](https://arxiv.org/html/2608.21310)).
- **Validation by experiment.** The strongest evidence that a suspect is the cause is to change it and watch the symptom: roll back, shift traffic, or inject the fault again under [[Fault Injection and Chaos Engineering]]. Rankings are hypotheses for that experiment.
- **Cost of analysis.** CRISP's daily job used about 256 CPU-hours ([CRISP](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf)); LLM pipelines make several sequential model calls per time window ([QPIAI study](https://arxiv.org/html/2607.13548v1)). Analysis cost competes with retention cost for the same budget.

## ***Resources***
---
*Primary papers and docs first, then benchmarks and commentary.*

- **Critical path and trace modeling:** [Canopy (SOSP 2017)](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf); [CRISP (USENIX ATC 2022)](https://sites.cs.ucsb.edu/~sherwood/pubs/ATC-22-CRISP.pdf) ([talk page](https://www.usenix.org/conference/atc22/presentation/zhang-zhizhou)); [Uber's CRISP blog post](https://www.uber.com/ae/en/blog/crisp-critical-path-analysis-for-microservice-architectures/); [The Mystery Machine (OSDI 2014)](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/chow) and [Murat Demirbas's summary](https://muratbuffalo.blogspot.com/2015/03/the-mystery-machine-end-to-end.html).
- **Root cause localization:** [MicroRank code](https://github.com/IntelligentDDS/MicroRank) (WWW 2021, [metadata](https://api.openalex.org/works/doi:10.1145%2F3442381.3449905)); [Ochiai and PageRank on traces (ICPE 2024 WIP)](https://research.spec.org/icpe_proceedings/2024/companion/p1.pdf); [TraceRCA (2021)](https://ieeexplore.ieee.org/abstract/document/9521340); [MicroHECL preprint](https://www.arxiv.org/pdf/2103.01782); [Sage (ASPLOS 2021)](https://www.csl.cornell.edu/~delimitrou/papers/2021.asplos.sage.pdf); [ShapleyIQ (ASPLOS 2024)](https://dl.acm.org/doi/10.1145/3623278.3624771) ([abstract](https://www.asplos-conference.org/asplos2024/main-program/abstracts/index.html)).
- **Sampling for diagnosis:** [Gleaner (arXiv, Apr 2026)](https://arxiv.org/pdf/2604.16810).
- **Benchmarks and agents:** [RCAEval (WWW Companion 2025)](https://arxiv.org/html/2412.17015v5); [OpenRCA 2.0 (Jun 2026)](https://arxiv.org/pdf/2606.27154); [How far can RCA go on real-world telemetry (Jul 2026)](https://arxiv.org/html/2607.13548v1); [Trajectory-level study of LLM agents (2026)](https://arxiv.org/html/2608.21310).
- **Tools:** [Tempo metrics from traces](https://grafana.com/docs/tempo/latest/metrics-from-traces/); [Tempo service graphs](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/); [Grafana service graph view](https://grafana.com/docs/grafana/latest/datasources/tempo/service-graph.md); [TraceQL metrics functions](https://grafana.com/docs/tempo/latest/metrics-from-traces/metrics-queries/functions/); [TraceQL metrics in practice](https://grafana.com/docs/tempo/next/solutions-with-traces/solve-problems-metrics-queries/); [Tempo 3.0 release](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/); [Honeycomb BubbleUp](https://docs.honeycomb.io/investigate/analyze/identify-outliers/) and [AI BubbleUp](https://www.honeycomb.io/blog/introducing-ai-bubbleup).

## ***Related Notes***
---
*Where trace collection, the failures being diagnosed, and the change and metrics data that RCA joins with are covered.*

- [[Distributed Tracing and Sampling]] — How traces are collected and sampled; Canopy, Hindsight and Gleaner's sampling side.
- [[Gray and Fail-Slow Failures]] — The partial, slow failures that are hardest to localize, and differential observability.
- [[Change Risk and Deployment Analytics]] — Blaming the change, not the service, after an incident.
- [[Performance Regression Detection]] — Fleet-wide regression detection and root-cause ranking from profiles.
- [[Metrics Pipelines and Histograms]] and [[Time-Series Storage Engines]] — RED metrics, exemplars and where span metrics are stored.
- [[Tail Latency and Hedging]] — The p99 behavior that critical-path analysis explains.
- [[Fault Injection and Chaos Engineering]] — Injected faults are how RCA methods are scored and how hypotheses are tested.
- [[Queueing Theory for Systems]] — Why queueing in front of a slow service makes its callers look guilty.
- [[Partitioning]] — Routing spans by trace ID to service-graph and tail-sampling processors.
- [[Time and Clocks]] and [[Clock Synchronization]] — Clock skew between span timestamps.
- [[Safe Configuration Rollout]] — Config changes as a cause that never appears as a span.
- [[Kernel Observability and Tracing]] — Tracing inside one machine (Operating Systems area).
- [[LLM Agents for Bug Hunting in Distributed Systems]] — DistDebug-Bench: how well agents locate the code behind a distributed-systems bug.
