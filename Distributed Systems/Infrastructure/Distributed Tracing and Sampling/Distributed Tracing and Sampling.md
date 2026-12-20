---
tags:
  - distributed-systems
  - infrastructure
  - observability
  - tracing
  - sampling
  - opentelemetry
  - dapper
status: complete
sources:
  - https://research.google/pubs/pub36356/
  - https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf
  - https://cs.brown.edu/people/rfonseca/pubs/xtr-nsdi07.pdf
  - https://blog.x.com/engineering/en_us/a/2012/distributed-systems-tracing-with-zipkin
  - https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf
  - https://people.mpi-sws.org/~jcmace/papers/lascasas2019sifter.pdf
  - https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf
  - https://www.cncf.io/blog/2019/05/21/a-brief-history-of-opentelemetry-so-far/
  - https://www.w3.org/TR/trace-context/all/
  - https://w3.org/TR/trace-context-2
  - https://www.w3.org/TR/2020/REC-trace-context-1-20200206/
  - https://www.w3.org/groups/wg/distributed-tracing/activity/2026/
  - https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/
  - https://opentelemetry.io/blog/2025/sampling-milestones/
  - https://www.elastic.co/observability-labs/blog/how-we-fixed-head-based-sampling-in-opentelemetry
  - https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor
  - https://opentelemetry.io/docs/languages/dotnet/metrics/exemplars/
  - https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html
  - https://jaegertracing.io/docs/sampling
  - https://www.cncf.io/blog/2024/11/12/jaeger-v2-released-opentelemetry-in-the-core/
  - https://cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/
  - https://opentelemetry.io/blog/2026/otel-graduates/
  - https://opentelemetry.io/blog/2026/otel-grad-now-what/
  - https://opentelemetry.io/blog/2026/ottl-v1/
  - https://opentelemetry.io/blog/2026/obi-v1-release/
  - https://grafana.com/blog/opentelemetry-and-grafana-labs-whats-new-and-whats-next-in-2026/
  - https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/
  - https://infoq.com/news/2026/10/grafana-tempo-31
  - https://grafana.com/blog/capture-high-value-traces-without-managing-a-pipeline-tail-sampling-with-adaptive-traces
  - https://arxiv.org/pdf/2604.16810
  - https://arxiv.org/html/2509.13852v1
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Traces, Spans and Causality|Traces, Spans and Causality]]
    - [[#Context Propagation|Context Propagation]]
    - [[#Why Sample at All|Why Sample at All]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Dapper: The Reference Design|Dapper: The Reference Design]]
    - [[#The W3C traceparent Header|The W3C traceparent Header]]
    - [[#Head-Based Sampling|Head-Based Sampling]]
    - [[#Consistent Probability Sampling|Consistent Probability Sampling]]
    - [[#Tail-Based Sampling|Tail-Based Sampling]]
    - [[#Retroactive Sampling|Retroactive Sampling]]
    - [[#Biased and Learned Samplers|Biased and Learned Samplers]]
    - [[#Exemplars: From Histogram Bucket to Trace|Exemplars: From Histogram Bucket to Trace]]
    - [[#Storing and Querying Traces|Storing and Querying Traces]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A distributed trace is the record of one request as it moves through many services: a tree of timed spans tied together by a shared trace ID. Tracing every request costs too much, so every real system samples, and where in the request's life you make the keep-or-drop decision (at the start, at the end, or after a symptom fires) decides what you can find later.*

- **The model.** A trace is a tree of spans; each span has a trace ID, its own span ID and its parent's span ID, plus start and end times and annotations. Google's Dapper (2010) set this model, and OpenTelemetry still uses it ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Propagation is the hard part.** The IDs must travel with the request across threads, callbacks, RPCs and queues. Across the network they travel in the W3C `traceparent` header: version, 16-byte trace ID, 8-byte parent span ID and flag bits ([W3C Trace Context Level 2](https://w3.org/TR/trace-context-2)).
- **Head sampling** decides at the root, before anyone knows whether the request will be slow or fail; it is cheap and keeps whole traces, but misses rare failures. Dapper sampled 1 in 1,024 ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)); Jaeger's default is 0.1% ([Jaeger docs](https://jaegertracing.io/docs/sampling)).
- **Consistent probability sampling** lets every service decide independently yet agree: each compares 56 random bits of the trace ID with a threshold, so a trace kept at 1% is also kept by anyone sampling at 10% ([OTel spec](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/)).
- **Tail sampling** buffers every span and decides once the trace is complete, so it can keep errors and slow requests, but it needs all spans of a trace on one collector and a memory buffer sized by span rate times wait time ([tail sampling processor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor)).
- **Retroactive sampling** (Hindsight, NSDI 2023) keeps every trace in local memory and ships only those a symptom trigger asks for, capturing 99 to 100% of edge cases at under 3.5% throughput cost in its benchmark ([Hindsight](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf)).
- **Where it is now (Dec 2026).** OpenTelemetry graduated in the CNCF on May 21, 2026 ([OTel](https://opentelemetry.io/blog/2026/otel-graduates/)). Consistent probability sampling is implemented in the Java, JavaScript and Python SDKs but its spec is still marked Development; W3C Trace Context Level 2, which adds the random-ID flag it relies on, is still a Candidate Recommendation Draft. Tempo 3.1 (Oct 2026) can scale trace metrics back up using the sampling threshold carried in `tracestate` ([InfoQ](https://infoq.com/news/2026/10/grafana-tempo-31)).

## ***The Problem***
---
*In a system of hundreds of services, a slow or failed request is the product of many hops, and no single service's logs or metrics show the whole path. Tracing gives that path, but the data volume forces you to throw most of it away, ideally without throwing away the requests you will need.*

- **No one sees the whole request.** One user search at Google touched many subsystems owned by different teams, and an engineer looking at overall latency could not tell which one was slow ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)). [[Metrics Pipelines and Histograms|Metrics]] say *that* p99 rose; logs say what one process did; only a trace says which hop on the request's critical path took the time.
- **Instrumentation must be invisible.** Dapper's design goals were low overhead, application-level transparency (developers should not need to do anything) and scalability, because tracing that slows services gets turned off ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Volume.** Meta's Canopy processed 1.3 billion traces per day, with about 160 events per backend trace and more than 7,500 per mobile trace, about 1.16 GB/s of event data ([Canopy, SOSP 2017](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)). Dapper's sampled data alone exceeded 1 TB per day ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **The interesting traces are rare.** Errors and tail-latency outliers are a small fraction of requests (see [[Tail Latency and Hedging]]). Uniform sampling keeps them at the same small rate as boring traces, so the trace you need for an incident is usually not there.
- **The decision is distributed.** Every service on the path decides whether to record its spans. If they decide independently and inconsistently, you get fragments: a trace with the frontend's spans but not the database's.

## ***Foundations***
---
*Three ideas carry the rest of the note: a trace is a causal graph of spans, the IDs that build it have to be carried along explicitly, and sampling is an estimation problem, not only a cost cut.*

### Traces, Spans and Causality

*A span is one unit of work with a start, an end and a parent; a trace is all spans that share a trace ID. Parent links record causality, the same "happened before" order that [[Time and Clocks]] describes, made concrete for one request.*

- **Span fields (Dapper).** Name, span ID, parent ID, trace ID, timestamped records (start, end, RPC timing) and zero or more annotations. IDs were probabilistically unique 64-bit integers. A span with no parent is the root ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Two-host spans.** An RPC span carries annotations from both the client and the server, so the common span covers two machines ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Trees vs DAGs.** Dapper models a tree. Canopy stores raw events as a DAG and builds a "modeled trace" afterwards (how analysis then uses that model is in [[Trace Analysis and Root Cause Localization]]), because fan-in work (one batch serving many requests) and asynchronous continuations do not fit a tree ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Clock skew.** Span timestamps come from different machines' clocks. Dapper bounds server-side timestamps using causality: the client sends before the server receives, and the server replies before the client receives ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)). See [[Clock Synchronization]] for how tight those clocks can be.

$$
t^{client}_{send} \le t^{server}_{recv} \le t^{server}_{send} \le t^{client}_{recv}
$$

*In plain English:* the server's work must fit inside the client's view of the call. **Worked example:** by the client's clock the call is sent at 10.000 s and the reply arrives at 10.050 s. The server, whose clock runs fast, logs receive at 10.040 s and send at 10.075 s, so its send appears after the client already had the reply. To fit the window, the server's timestamps must be shifted back by at least 25 ms and at most 40 ms; a true offset of 30 ms lies in that range. The arithmetic is mine; the rule is Dapper's.

### Context Propagation

*The trace and span IDs are "context" that must follow the request everywhere it goes inside a process and across the network. Any gap (a thread pool, a queue, a library that drops headers) splits the trace in two.*

- **Inside a process.** Dapper kept the current trace context in thread-local storage and made Google's shared control-flow library carry the creator's context into callbacks. Core instrumentation was under 1,000 lines of C++ and under 800 of Java; still, 40 C++ and 33 Java applications needed manual propagation ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Across layers.** X-Trace (NSDI 2007) propagated metadata both to the next hop at the same layer (`pushNext`) and down the stack, HTTP to TCP to IP (`pushDown`), so one trace could join application and network events ([X-Trace](https://cs.brown.edu/people/rfonseca/pubs/xtr-nsdi07.pdf)).
- **Across the network.** Today the context travels in the W3C `traceparent` and `tracestate` HTTP headers (details below). [[Message Queues]] and [[Logs and Streaming]] carry it as message headers, and the consumer's span links back to the producer's.
- **Without code changes.** OpenTelemetry eBPF Instrumentation (OBI), donated by Grafana as Beyla, reached v1.0.0 on October 30, 2026 and improved HTTP/2 and gRPC propagation for multiplexed streams ([OBI v1](https://opentelemetry.io/blog/2026/obi-v1-release/); [Grafana, Jan 2026](https://grafana.com/blog/opentelemetry-and-grafana-labs-whats-new-and-whats-next-in-2026/)). See [[eBPF]] and [[Kernel Observability and Tracing]] for how kernel probes see the traffic.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant C as Cart service
    participant D as Database proxy
    U->>F: GET /cart
    Note over F: root span A<br/>trace 4bf9...4736, sampled
    F->>C: RPC + traceparent 00-4bf9...4736-A-01
    Note over C: span B, parent A
    C->>D: query + traceparent 00-4bf9...4736-B-01
    Note over D: span C, parent B
    D-->>C: rows
    C-->>F: cart
    F-->>U: 200 OK
    Note over F,D: each process writes its spans to a local agent,<br/>out of band, after the work finishes
```

### Why Sample at All

*Sampling trades completeness for cost, and the cost is not only storage: recording a span takes CPU and memory on the hot path. Good sampling also keeps the data statistically usable, which means knowing each kept trace's sampling probability.*

- **Overhead scales with the rate.** On a web search cluster, tracing every request added 16.3% latency and cost 1.48% throughput; at 1/16 the latency cost was 2.12%; at 1/1024 the change was within the 2.5% measurement error ([Dapper, Table 2](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Unsampled spans still cost something.** Creating and destroying a root span took 204 ns and a non-root span 176 ns; an annotation on an unsampled span about 9 ns, against 40 ns on a sampled one ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Estimation.** If each trace is kept with probability $p$, a kept trace stands for $1/p$ traces, its *adjusted count*. Summing adjusted counts gives unbiased totals (request rate, error rate) from the sample; without them, a chart built from ingested traces undercounts traffic by $1/p$, 10x at 10% sampling ([Elastic, Mar 2026](https://www.elastic.co/observability-labs/blog/how-we-fixed-head-based-sampling-in-opentelemetry)). This is the same idea as sampling in [[Probabilistic Sketches]].

$$
\widehat{N} = \sum_{i \in \text{kept}} \frac{1}{p_i}
$$

*In plain English:* to estimate how many requests there were, count each kept trace as many times as it was "worth". **Worked example:** 3 traces kept at 1% and 5 kept at 50% estimate $3 \times 100 + 5 \times 2 = 310$ requests.

## ***How We Got Here***
---
*Tracing went from research prototypes that tagged network packets (2007) to Google's production design (2010), to open-source copies of that design (Zipkin, Jaeger), to one vendor-neutral standard (OpenTelemetry plus W3C headers). Sampling moved the other way: from one fixed rate at the root towards decisions made later and with more information.*

```mermaid
timeline
    title Distributed tracing and sampling
    2007 : X-Trace (NSDI) propagates task IDs across layers and domains
    2010 : Google publishes Dapper, uniform 1 in 1024 head sampling
    2012 : Twitter open-sources Zipkin, a Dapper design for Thrift and Finagle
    2017 : Meta's Canopy, 1.3 billion traces a day, events decoupled from model
    2019 : Sifter (SoCC) biases sampling toward unusual traces
         : OpenTracing and OpenCensus merge into OpenTelemetry (May)
    2020 : W3C Trace Context becomes a Recommendation (Feb)
    2023 : Hindsight (NSDI) retroactive sampling
    2024 : Trace Context Level 2 CR Draft adds the random flag (Mar)
         : Jaeger v2 rebuilt on the OpenTelemetry Collector (Nov)
    2025 : OTel sampling milestones, consistent sampling via tracestate (Oct)
    2026 : SDKs ship composable samplers (Mar), OTel graduates (May)
         : Tempo 3.0 Kafka write path (Jun), OTTL v1 and OBI v1 (Oct)
```

- **Research roots (2007).** X-Trace tagged every operation of a task with one identifier across layers and administrative domains, sent reports out of band and rebuilt the task tree offline ([X-Trace](https://cs.brown.edu/people/rfonseca/pubs/xtr-nsdi07.pdf)).
- **Production at Google (2010).** Dapper's contribution was making it cheap and invisible enough to run everywhere: a daemon on "virtually every Google server", instrumentation hidden in common libraries, and sampling ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Open-source copies (2012 onward).** Zipkin started at Twitter's first Hack Week as "a basic implementation of the Google Dapper paper for Thrift", sampling each request on arrival and storing traces in Cassandra ([Twitter, June 2012](https://blog.x.com/engineering/en_us/a/2012/distributed-systems-tracing-with-zipkin)). Jaeger followed and became one of the first graduated CNCF projects ([CNCF, Nov 2024](https://www.cncf.io/blog/2024/11/12/jaeger-v2-released-opentelemetry-in-the-core/)).
- **Facebook-scale lessons (2017).** Canopy found that baking one trace model into instrumentation makes it impossible to change, because instrumentation lives in legacy code compiled at many versions. It records low-level events and builds the model in the backend; per-tenant sampling policies go through a distributed token bucket with a default of 5 traces per second ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Standards (2019 to 2021).** Two incompatible projects, OpenTracing (APIs) and OpenCensus (from Google), merged into OpenTelemetry in May 2019 ([CNCF](https://www.cncf.io/blog/2019/05/21/a-brief-history-of-opentelemetry-so-far/)). The W3C Trace Context header became a Recommendation in February 2020 ([W3C REC](https://www.w3.org/TR/2020/REC-trace-context-1-20200206/)); the current Level 1 Recommendation is dated November 23, 2021 ([W3C](https://www.w3.org/TR/trace-context/all/)).
- **Smarter sampling (2019 to 2026).** Research moved the decision later: Sifter scored traces by how badly a small model predicts them ([Sifter](https://people.mpi-sws.org/~jcmace/papers/lascasas2019sifter.pdf)), Hindsight kept everything locally until a symptom fired ([Hindsight](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf)). Industry made tail sampling a standard collector component and, in 2025 to 2026, made head sampling consistent across services.

## ***How It Works***
---
*The sections below go from Dapper's original design, through the header that carries context today, to the four places a sampling decision can be made (head, consistent head, tail, retroactive), then to how traces join metrics and get stored.*

### Dapper: The Reference Design

*Dapper's pipeline (write locally, collect out of band, sample twice) is still the shape of most tracing systems.*

1. **Record.** Instrumented libraries write span data to local log files ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
2. **Collect.** Dapper daemons pull the logs from hosts and write them to regional Bigtable repositories: one row per trace, one column per span. Median collection latency was under 15 s; the 98th percentile was bimodal, under two minutes about 75% of the time and up to many hours otherwise.
3. **Second-round sampling.** At collection, the trace ID is hashed to $z \in [0, 1)$ and spans are kept if $z$ is below a collection coefficient. Because the hash depends only on the trace ID, whole traces are kept or dropped together, and one config value controls the global write rate.
4. **Query.** The Dapper Depot API offered lookup by trace ID, bulk MapReduce access, and one composite index (service, host, timestamp). The index was only 26% smaller than the data it indexed.

Design choices worth remembering:

- **Out of band, not in band.** Returning trace data in RPC responses would distort network behavior (traces can have thousands of spans while root responses are often under 10 KB) and assumes perfectly nested calls ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Cheap on the wire.** Average span size was 426 bytes and tracing was under 0.01% of production network traffic; the daemon never used more than 0.3% of a core.
- **No payloads.** Dapper recorded RPC method names, not payload data; teams opted in to annotations ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)).
- **Adaptive sampling.** A newer scheme targeted a number of sampled traces per unit time instead of a fixed probability, and recorded the probability used with each trace so estimates stayed correct.

### The W3C traceparent Header

*One fixed-format header carries the trace ID, the caller's span ID and two flag bits; a second, free-form header carries vendor state such as the sampling threshold.*

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                └ trace-flags
             │  │                                └ parent-id (8 bytes)
             │  └ trace-id (16 bytes)
             └ version
```

| Field | Size | Meaning ([Level 2](https://w3.org/TR/trace-context-2)) |
|---|---|---|
| `version` | 1 byte | `00` today; `ff` forbidden |
| `trace-id` | 16 bytes, 32 hex | Shared by the whole trace; all zeros invalid |
| `parent-id` | 8 bytes, 16 hex | The caller's span ID; all zeros invalid |
| `trace-flags` bit 0 | sampled | The caller may have recorded trace data |
| `trace-flags` bit 1 | random (Level 2) | At least the right-most 7 bytes of the trace ID are uniformly random |

- **Read flags as bits.** `03` and `02` both have the random bit set; reserved bits must be zero ([Level 2](https://w3.org/TR/trace-context-2)).
- **`tracestate`.** A list of vendor `key=value` members, at most 32; vendors should propagate at least 512 characters, and when truncating they drop members longer than 128 characters first, then from the end ([Level 2](https://w3.org/TR/trace-context-2)). OpenTelemetry's sampling state lives in its `ot` member.
- **Why the random flag matters.** With it, any downstream system can use the low 56 bits of the trace ID as a shared random number for sampling or sharding without coordination ([Level 2](https://w3.org/TR/trace-context-2)).

### Head-Based Sampling

*The root decides, the decision travels in the sampled flag, and everyone downstream follows it. It is simple and keeps traces whole, but it decides before knowing whether the request is interesting.*

- **OpenTelemetry's built-ins.** The tracing spec 1.0 shipped AlwaysOn, AlwaysOff, ParentBased and TraceIdRatioBased samplers; a TODO left the ratio sampler's consistency unspecified, so it was only safe at the root ([OTel, Oct 2025](https://opentelemetry.io/blog/2025/sampling-milestones/)). ParentBased means "do what my caller did".
- **Jaeger.** SDKs fetch per-service and per-operation strategies from the backend (probabilistic, or rate limiting at a fixed traces per second); with no config Jaeger hands out probability 0.001. Adaptive sampling recomputes each service and endpoint's probability to hit `target_samples_per_second` ([Jaeger docs](https://jaegertracing.io/docs/sampling)).
- **What it misses.** If 0.1% of requests fail and you sample 1%, you keep 1% of failures. At 10,000 requests per second that is 0.1 failed traces per second, about 6 a minute, and any one customer's failure is kept with probability 0.01 (my arithmetic).

### Consistent Probability Sampling

*Give every trace one random number and let each service compare it with its own threshold. Services can then pick different rates and still agree on which traces to keep, and every kept span records the probability it was kept with.*

- **Randomness $R$.** 56 bits, taken from the low 56 bits of a random trace ID (Level 2 random flag) or from an explicit `rv` value in `tracestate`; only the root may set `rv` ([OTel spec](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/)).
- **Threshold $T$.** Derived from the probability and written as hex with trailing zeros removed in `ot=th:...`. A threshold of 0 (`th:0`) means 100%.

$$
T = (1 - p)\cdot 2^{56}, \qquad \text{keep} \iff R \ge T, \qquad \text{adjusted count} = \frac{2^{56}}{2^{56} - T} = \frac{1}{p}
$$

*In plain English:* a trace whose random number is above the bar is kept, and the bar is lower for higher sampling rates. Because $R$ is the same everywhere, a service sampling at 10% keeps every trace that a service sampling at 1% kept, plus more; nobody keeps a trace that the stricter sampler dropped unless their own rate is higher.

**Worked example.** Take trace ID `4bf92f3577b34da6a3ce929d0e0e4736` with the random flag set. $R$ is its last 14 hex digits, `ce929d0e0e4736`, about $0.807 \times 2^{56}$.

| Service | Rate $p$ | `th` | $T / 2^{56}$ | $R \ge T$? | Adjusted count |
|---|---|---|---|---|---|
| Frontend | 50% | `th:8` | 0.5 | kept | 2 |
| Cart | 25% | `th:c` | 0.75 | kept | 4 |
| Search | 1% | `th:fd70a4` | 0.99 | dropped | — |

The threshold encodings for 50%, 25% and 1% come from the spec ([OTel spec](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/)); the comparison is my arithmetic. Any service sampling at 19.3% or more would keep this trace.

- **Status.** The spec is marked Development. Java, JavaScript and Python gained composable samplers (`ComposableSampler.probability`, `parentThreshold` and equivalents) that write `ot=th:...;rv:...` into `tracestate`, still under incubator or experimental import paths ([Elastic, Mar 2026](https://www.elastic.co/observability-labs/blog/how-we-fixed-head-based-sampling-in-opentelemetry)). The Collector's `probabilisticsampler` processor encodes its probability the same way ([OTel, Oct 2025](https://opentelemetry.io/blog/2025/sampling-milestones/)).
- **Rollout check.** The trace ID is a safe randomness source only if every SDK sets the random flag, so the spec suggests checking that all spans carry it before relying on it ([OTel spec](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/)).

### Tail-Based Sampling

*Wait until the whole trace has arrived, look at it, then decide. It catches errors and slow requests, at the price of buffering everything and routing every span of a trace to the same place.*

```mermaid
flowchart LR
    A[Services + SDKs<br/>sample 100% or high rate] --> B[Collector tier 1<br/>load-balancing exporter]
    B -- all spans of trace X --> C1[Collector tier 2a<br/>tail sampling]
    B -- all spans of trace Y --> C2[Collector tier 2b<br/>tail sampling]
    C1 -- kept traces --> S[(Trace store)]
    C2 -- kept traces --> S
```

- **Routing.** All spans of a trace must reach the same collector instance, so the processor's docs recommend a two-layer deployment with a load-balancing exporter in front ([tail sampling processor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor)). This is [[Partitioning]] by trace ID, and resizing the second tier moves traces mid-flight.
- **Buffer.** Spans wait in memory for `decision_wait` (default 30 s); at most `num_traces` (default 50,000) traces are held, and by default the oldest are evicted when full. `decision_wait_after_root_received` can decide earlier once the root span arrives.
- **Policies.** `latency`, `status_code`, `probabilistic`, `rate_limiting`, `bytes_limiting`, `span_count`, `string_attribute`, `numeric_attribute`, `ottl_condition`, `trace_state` and more, combined with `and`, `not`, `drop` and `composite` ([tail sampling processor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor)).
- **Late spans.** A span that arrives after its trace left the buffer is treated as a new trace and waits another `decision_wait`, unless the optional decision caches (off by default) remember the earlier verdict.

$$
\text{traces in flight} \approx \lambda \cdot W
$$

*In plain English:* this is Little's law (see [[Queueing Theory for Systems]]): the buffer holds new traces per second $\lambda$ times the wait $W$. **Worked example:** at 2,000 new traces per second and the 30 s default wait, about 60,000 traces are in flight, more than the 50,000 default, so the oldest traces get evicted and decided early or lost (my arithmetic on the documented defaults). Either raise `num_traces` and memory, shorten the wait, or add shards.

- **Cost.** In Hindsight's benchmark, Jaeger's tail sampling captured about 100% of edge cases at 1,000 requests per second but only 28% at 3,000, used up to 78 MB/s of network and cut peak throughput by 14% ([Hindsight](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf)).

### Retroactive Sampling

*Record everything, keep it only in local memory, and send it only when something asks. Hindsight compares this to a car dash-cam that keeps the last hour of footage once it feels a jolt.*

1. **Write locally.** Applications write trace data into a shared-memory buffer pool (32 KB buffers by default); a tracepoint costs about 8 ns ([Hindsight](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf)).
2. **Leave breadcrumbs.** Each request carries the address of the previous node, so its path can be followed later.
3. **Trigger.** When code sees a symptom (an error, high latency, a long queue) it fires a trigger; a coordinator follows breadcrumbs to every machine the request touched, and their agents ship their slices of the trace.
4. **Evict.** Untriggered traces are evicted least-recently-used once the index passes 80% of the pool. A 1 GB pool held about a minute of data by default, and only 5.2 s at peak benchmark load.

| | Head (Jaeger 1%) | Tail (Jaeger) | Retroactive (Hindsight) |
|---|---|---|---|
| Edge cases captured | about 1% | 100% → 28% as load rises | 99 to 100% |
| Peak throughput cost | about none | 14% | under 3.5% |
| Peak network | 1.4 MB/s | up to 78 MB/s | 2.6 MB/s |
| Related ("lateral") traces | no | no | yes, e.g. the previous N requests in a queue |

All numbers from the MicroBricks benchmark of 93 services with 1% edge cases ([Hindsight §6.1](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf)). The catch is the time horizon: the trigger must fire before the data is evicted, and with a 10 MB pool fewer than 20% of traces were whole after a 600 ms trigger delay.

### Biased and Learned Samplers

*Instead of rules written by hand, let a model decide how unusual a trace is and keep unusual ones more often, while still hitting an average rate.*

- **Sifter (SoCC 2019)** trains a small model on every trace's event paths and samples in proportion to how badly it predicts them. On HDFS at a 1% target, rare writes were sampled at about 0.33 and common reads at about 0.008 ([Sifter](https://people.mpi-sws.org/~jcmace/papers/lascasas2019sifter.pdf)).
- **Gleaner (arXiv, April 2026)** adds log events to each trace (the root-cause methods it feeds are in [[Trace Analysis and Root Cause Localization]]), gives more budget to API groups with active alarms, and picks a diverse sample; at 1% it improved root-cause-analysis accuracy 42 to 107% over the next best sampler, at about 0.74 ms per trace ([Gleaner](https://arxiv.org/pdf/2604.16810)).
- **Span-level sampling (2025).** Trace Sampling 2.0 keeps every trace but drops redundant spans found by static analysis of call sites, cutting trace size 81.2% while covering 98.1% of faulty spans ([Autoscope](https://arxiv.org/html/2509.13852v1)).
- **Managed tail sampling.** Grafana's Adaptive Traces (Dec 2025) runs the upstream tail sampling processor as a service, creates temporary policies for traces above a predicted P90 latency or error rate, and reports typical volume reductions of 75 to 90% ([Grafana](https://grafana.com/blog/capture-high-value-traces-without-managing-a-pipeline-tail-sampling-with-adaptive-traces)).

### Exemplars: From Histogram Bucket to Trace

*An exemplar is one real measurement attached to an aggregated metric, carrying the trace and span ID that was active when it was recorded. It is the link that lets you click from a latency spike on a histogram to a trace that shows why.*

- **What is kept.** Exemplars are individual measurements that are part of an aggregated metric; they link metrics to the traces active when the measurement was taken ([OTel .NET docs](https://opentelemetry.io/docs/languages/dotnet/metrics/exemplars/)).
- **Which measurements qualify.** OpenTelemetry's exemplar filters are AlwaysOn, AlwaysOff and TraceBased; TraceBased only admits measurements recorded inside a sampled span ([OTel Python SDK](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html)).
- **Which are stored.** The aligned-histogram-bucket reservoir keeps the most recent measurement per histogram bucket; the simple fixed-size reservoir keeps a uniform random sample ([OTel Python SDK](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html)). So a p99 bucket holds a pointer to one real p99 request.
- **Plumbing.** Prometheus stores exemplars behind `--enable-feature=exemplar-storage`, and Grafana links an exemplar's `trace_id` label to a trace backend ([OTel .NET docs](https://opentelemetry.io/docs/languages/dotnet/metrics/exemplars/)); Remote-Write 2.0 carries exemplars natively (see [[Metrics Pipelines and Histograms]] and [[Time-Series Storage Engines]]).
- **Sampling interaction.** With head sampling and the TraceBased filter, an exemplar always points at a trace that was recorded. With tail sampling, the SDK records the exemplar before the collector decides, so an exemplar can point at a trace that was later dropped. That second point is my inference from how the two pieces work, not something the sources state.

### Storing and Querying Traces

*Traces are written once, read rarely, and searched by attributes, so modern stores put them in columnar files on [[Object Storage]] and keep only a short recent window hot.*

- **Grafana Tempo 3.0 (June 2026)** writes through a Kafka-compatible log: block-builders write Parquet blocks to object storage and live-stores serve recent traces, replacing ingesters and storing one copy of trace data instead of the old 3 to 3.5 times. TraceQL metrics went GA ([Grafana](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/)). The design mirrors the log-first write paths in [[Logs and Streaming]].
- **Tempo 3.1 (October 2026)** made vParquet5 the default block format and added an experimental `extrapolate=true` hint that scales TraceQL metrics by the sampling rate in `tracestate`, following OpenTelemetry's probability sampling rules ([InfoQ](https://infoq.com/news/2026/10/grafana-tempo-31)). That is the adjusted count from [[#Consistent Probability Sampling|Consistent Probability Sampling]] used at query time.
- **Jaeger v2** runs on the OpenTelemetry Collector framework, ingests OTLP without translation, and gets tail sampling from the upstream processor while keeping remote and adaptive head sampling ([CNCF](https://www.cncf.io/blog/2024/11/12/jaeger-v2-released-opentelemetry-in-the-core/)).
- **Indexes are expensive.** Dapper's single composite index was only 26% smaller than the traces themselves ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)), which is why trace stores lean on columnar scans over attributes rather than many indexes.

## ***Where It Is Now***
---
*As of December 2026, OpenTelemetry is the graduated standard for producing traces, consistent head sampling is shipping in major SDKs but not yet stable, tail sampling is a standard collector component, and trace stores have moved to object storage with sampling-aware queries. Retroactive and learned sampling remain mostly research.*

| Date | Event |
|---|---|
| Nov 23, 2021 | Current W3C Trace Context Level 1 Recommendation ([W3C](https://www.w3.org/TR/trace-context/all/)). |
| Mar 28, 2024 | Trace Context Level 2 Candidate Recommendation Draft adds the random trace ID flag; still the latest Level 2 version in Dec 2026 ([W3C](https://www.w3.org/TR/trace-context/all/)). |
| Nov 12, 2024 | Jaeger v2 announced, built on the OpenTelemetry Collector ([CNCF](https://www.cncf.io/blog/2024/11/12/jaeger-v2-released-opentelemetry-in-the-core/)). |
| Oct 15, 2025 | OpenTelemetry sampling milestones post: SDKs to set the random flag and use `ot=th` ([OTel](https://opentelemetry.io/blog/2025/sampling-milestones/)). |
| Dec 18, 2025 | Grafana Cloud Adaptive Traces: managed tail sampling ([Grafana](https://grafana.com/blog/capture-high-value-traces-without-managing-a-pipeline-tail-sampling-with-adaptive-traces)). |
| Mar 18, 2026 | Composable consistent samplers in OTel Java, JavaScript and Python ([Elastic](https://www.elastic.co/observability-labs/blog/how-we-fixed-head-based-sampling-in-opentelemetry)). |
| Apr 21, 2026 | W3C working group closes the issue on whether the random flag should change the `traceparent` version ([W3C WG activity](https://www.w3.org/groups/wg/distributed-tracing/activity/2026/)). |
| May 21, 2026 | OpenTelemetry graduates in the CNCF ([OTel](https://opentelemetry.io/blog/2026/otel-graduates/)). Traces, metrics and logs are GA and profiles is a new signal ([OTel, Jul 2026](https://opentelemetry.io/blog/2026/otel-grad-now-what/)). |
| May 26, 2026 | Jaeger maintainers describe AI-agent tracing work; GenAI semantic conventions still draft ([CNCF](https://cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/)). |
| Jun 1, 2026 | Tempo 3.0: Kafka write path, single copy of data, TraceQL metrics GA ([Grafana](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/)). |
| Oct 15, 2026 | Tempo 3.1: sampling-aware `extrapolate=true` ([InfoQ](https://infoq.com/news/2026/10/grafana-tempo-31)). |
| Oct 27, 2026 | OTTL reaches v1; tail sampling and adaptive tail sampling accept OTTL conditions ([OTel](https://opentelemetry.io/blog/2026/ottl-v1/)). |
| Oct 30, 2026 | OpenTelemetry eBPF Instrumentation v1.0.0 ([OTel](https://opentelemetry.io/blog/2026/obi-v1-release/)). |
| Nov 24, 2026 | Tail sampling processor v0.166.0, still beta for traces ([pkg.go.dev](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor)). |

- **The gap to watch.** Consistent sampling depends on the Level 2 random flag, and Level 2 has been a draft since 2024. Until every SDK in a system sets the flag, backends cannot trust the trace ID as randomness.
- **AI agents.** Agentic workloads produce long traces with many tool calls; both OpenTelemetry and Jaeger list agent observability as the next area, with conventions still in draft ([OTel, Jul 2026](https://opentelemetry.io/blog/2026/otel-grad-now-what/); [CNCF](https://cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/)).

## ***Trade-offs & Open Problems***
---
*Every sampling strategy trades what you can find later against cost now, and each adds its own failure modes: fragments, bias, memory pressure or a short time horizon.*

| Strategy | Decides | Keeps rare failures? | Cost | Main failure mode |
|---|---|---|---|---|
| Head (fixed or adaptive) | At the root | At the base rate only | Lowest | Misses what you need |
| Consistent head | At each service | At each service's rate | Low | Needs random IDs everywhere |
| Tail | After the trace completes | Yes, by policy | Buffer all spans, route by trace ID | Memory, late spans, rebalancing |
| Retroactive | When a symptom fires | Yes, if triggered in time | Local memory, triggers in code | Short horizon under load |
| Learned or biased | After features are extracted | Unusual ones, by design | Model per trace | Hard to estimate totals from |

- **Bias vs estimates.** Any sampler that prefers errors makes the stored set unrepresentative; totals stay correct only if each trace carries its probability. Tail policies like "keep all errors" usually do not record one, which is why span metrics are generated before sampling in managed tail samplers ([Grafana](https://grafana.com/blog/capture-high-value-traces-without-managing-a-pipeline-tail-sampling-with-adaptive-traces)).
- **Batching breaks attribution.** Work done for many requests at once (a group commit, a batched write) is charged to the one request whose trace ID it carries; batch jobs may want trace IDs per key range instead ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)). Canopy's DAG model is one answer.
- **Where, not why.** Traces show which hop is slow but not always why; Dapper suggested queue-size annotations and kernel snapshots attached to spans ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf)). Joining traces with profiles ([[Sampling Profilers and Safepoint Bias]], [[eBPF Whole-System Profilers]]) and kernel events ([[Kernel Observability and Tracing]]) is the current answer, and OpenTelemetry's profiles signal is new.
- **Gray failures look normal.** A request that is slow but successful passes status-code policies; latency policies need a threshold that tracks the service (see [[Gray and Fail-Slow Failures]]).
- **Overhead never reaches zero.** Even unsampled spans cost nanoseconds each, and fully traced mobile cold starts rose 10.78% at Meta ([Canopy](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf)).
- **Header limits.** `tracestate` can be truncated to 512 characters by intermediaries, which drops vendor members from the end ([Level 2](https://w3.org/TR/trace-context-2)).
- **Privacy.** Attributes and logs inside spans can hold user data; Dapper avoided payloads by default, and Tempo 3.1 added TraceQL-based redaction of stored traces ([Dapper](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf); [InfoQ](https://infoq.com/news/2026/10/grafana-tempo-31)).
- **Rate limits per tenant.** Canopy's per-tenant token bucket and Jaeger's rate-limiting strategy are the same problem as [[Rate Limiting]]: keep any one team or endpoint from using the whole budget.

## ***Resources***
---
*Start with Dapper, then the W3C header and OpenTelemetry's sampling spec; read Hindsight for the case against head and tail sampling.*

- **Papers:** [Dapper (Google, 2010)](https://static.googleusercontent.com/media/research.google.com/en//archive/papers/dapper-2010-1.pdf) ([Google Research page](https://research.google/pubs/pub36356/)); [X-Trace (NSDI 2007)](https://cs.brown.edu/people/rfonseca/pubs/xtr-nsdi07.pdf); [Canopy (SOSP 2017)](https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf); [Sifter (SoCC 2019)](https://people.mpi-sws.org/~jcmace/papers/lascasas2019sifter.pdf); [Hindsight (NSDI 2023)](https://people.mpi-sws.org/~jcmace/papers/zhang2023hindsight.pdf); [Gleaner (arXiv 2604.16810, 2026)](https://arxiv.org/pdf/2604.16810); [Trace Sampling 2.0 (arXiv 2509.13852)](https://arxiv.org/html/2509.13852v1).
- **Standards:** [W3C Trace Context Level 2](https://w3.org/TR/trace-context-2); [Trace Context versions](https://www.w3.org/TR/trace-context/all/); [W3C working group activity 2026](https://www.w3.org/groups/wg/distributed-tracing/activity/2026/); [OTel TraceState probability sampling](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/).
- **OpenTelemetry:** [Sampling milestones (Oct 2025)](https://opentelemetry.io/blog/2025/sampling-milestones/); [How we fixed head-based sampling (Elastic, Mar 2026)](https://www.elastic.co/observability-labs/blog/how-we-fixed-head-based-sampling-in-opentelemetry); [Tail sampling processor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/tailsamplingprocessor); [Exemplars (.NET)](https://opentelemetry.io/docs/languages/dotnet/metrics/exemplars/); [Python SDK metrics](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html); [Graduation](https://opentelemetry.io/blog/2026/otel-graduates/); [Now what?](https://opentelemetry.io/blog/2026/otel-grad-now-what/); [OTTL v1](https://opentelemetry.io/blog/2026/ottl-v1/); [OBI v1](https://opentelemetry.io/blog/2026/obi-v1-release/); [History of OpenTelemetry (CNCF, 2019)](https://www.cncf.io/blog/2019/05/21/a-brief-history-of-opentelemetry-so-far/).
- **Backends:** [Zipkin announcement (Twitter, 2012)](https://blog.x.com/engineering/en_us/a/2012/distributed-systems-tracing-with-zipkin); [Jaeger sampling docs](https://jaegertracing.io/docs/sampling); [Jaeger v2](https://www.cncf.io/blog/2024/11/12/jaeger-v2-released-opentelemetry-in-the-core/); [Jaeger and AI agents (May 2026)](https://cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/); [Tempo 3.0](https://grafana.com/blog/tempo-3-0-release-all-the-latest-features/); [Tempo 3.1 (InfoQ)](https://infoq.com/news/2026/10/grafana-tempo-31); [Grafana Adaptive Traces](https://grafana.com/blog/capture-high-value-traces-without-managing-a-pipeline-tail-sampling-with-adaptive-traces).

## ***Related Notes***
---
*Where the metrics, storage, failure modes and kernel-level tracing that surround distributed tracing are covered.*

- [[Metrics Pipelines and Histograms]] — Exemplars, native histograms and the metrics side of observability.
- [[Time-Series Storage Engines]] — How metric and exemplar data is stored.
- [[Probabilistic Sketches]] — Sampling, adjusted counts and mergeable summaries.
- [[Tail Latency and Hedging]] — The slow requests traces are used to explain.
- [[Gray and Fail-Slow Failures]] — Slow-but-successful failures that status-code sampling misses.
- [[Trace Analysis and Root Cause Localization]] — What happens after collection: critical paths, service graphs, TraceQL metrics and root-cause ranking.
- [[Performance Regression Detection]] and [[Change Risk and Deployment Analytics]] — Finding and attributing regressions that traces then explain.
- [[Fault Injection and Chaos Engineering]] — Injected faults are verified by following them through traces.
- [[Time and Clocks]] and [[Clock Synchronization]] — Causality and the clock skew between span timestamps.
- [[Message Queues]] and [[Logs and Streaming]] — Carrying context through asynchronous hops, and log-first write paths like Tempo's.
- [[Partitioning]] — Routing spans by trace ID to tail samplers.
- [[Queueing Theory for Systems]] — Little's law for sizing sampling buffers.
- [[Object Storage]] — Where trace blocks live.
- [[Rate Limiting]] and [[Load Balancing]] — Per-tenant sampling budgets and trace-ID-aware routing.
- [[Collective Communication]] — Mycroft's tracing of collective-communication dependencies in LLM training.
- [[Kernel Observability and Tracing]], [[eBPF]], [[eBPF Whole-System Profilers]] and [[Sampling Profilers and Safepoint Bias]] — Tracing and profiling inside one machine (Operating Systems and Compilers areas).
- [[Onchain Threat Monitoring and Shared Blocklists]] — The other kind of trace: EVM execution traces scanned by rule-based theft detectors.
