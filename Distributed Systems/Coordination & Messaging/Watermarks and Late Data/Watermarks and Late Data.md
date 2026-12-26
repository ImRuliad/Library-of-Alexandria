---
aliases:
  - Watermarks
  - Late Data
  - Event-Time Progress
tags:
  - distributed-systems
  - stream-processing
  - watermarks
  - event-time
  - late-data
  - flink
  - spark
  - beam
status: draft
sources:
  - https://vldb.org/pvldb/vol14/p3135-begoli.pdf
  - https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf
  - https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf
  - https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf
  - https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf
  - https://arxiv.org/pdf/2210.06113
  - https://scispace.com/pdf/out-of-order-processing-a-new-architecture-for-high-5ga241as9x.pdf
  - https://ieeexplore.ieee.org/document/1198390
  - https://ci.apache.org/projects/flink/flink-docs-master/docs/dev/datastream/event-time/generating_watermarks/
  - https://nightlies.apache.org/flink/flink-docs-master/docs/dev/datastream/operators/windows/
  - https://flink.apache.org/2022/05/05/announcing-the-release-of-apache-flink-1.15/
  - https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/
  - https://issues.apache.org/jira/browse/FLINK-35886
  - https://cwiki.apache.org/confluence/display/FLINK/FLIP-467:+Introduce+Generalized+Watermarks
  - https://cwiki.apache.org/confluence/display/FLINK/FLIP-499:+Support+Event+Time+by+Generalized+Watermark+in+DataStream+V2
  - https://cwiki.apache.org/confluence/spaces/FLINK/pages/430407801/FLIP-581+Support+Flexible+Watermark+Assignment+via+Built-in+Function
  - https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks
  - https://jira.apache.org/jira/browse/SPARK-40925
  - https://beam.apache.org/releases/pydoc/2.72.0/apache_beam.transforms.trigger.html
  - https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html
  - https://docs.risingwave.com/processing/watermarks
  - https://www.confluent.io/ko-kr/blog/kafka-streams-take-on-watermarks-and-triggers/
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Watermark Promises|What a Watermark Promises]]
    - [[#When Is a Record Late|When Is a Record Late]]
    - [[#Progress Without Order|Progress Without Order]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Making a Watermark at the Source|Making a Watermark at the Source]]
    - [[#Moving It Through the Graph|Moving It Through the Graph]]
    - [[#Idle Inputs|Idle Inputs]]
    - [[#Watermark Alignment|Watermark Alignment]]
    - [[#Lateness Policies|Lateness Policies]]
    - [[#A Window From Open to Purged|A Window From Open to Purged]]
    - [[#Watermarks After a Failure|Watermarks After a Failure]]
    - [[#Other Things Called Watermarks|Other Things Called Watermarks]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A watermark is a stream processor's running guess of how far event time has got: "nothing older than $t$ is still coming". It decides when a window can fire and when its state can be thrown away. Because it is a guess, every engine also needs a policy for the records that prove it wrong.*

- **Definition.** A watermark maps processing time to event time and must be *monotone* (never goes back) and *live* (keeps moving). If it is also *conformant* (no record ever arrives below it) it is "perfect"; almost all real ones are "heuristic" and some records arrive late ([Begoli et al., PVLDB 2021](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)).
- **Making one.** Sources usually take the newest event time seen per partition minus a bound $B$ (Flink's bounded out-of-orderness; Spark's `withWatermark`; RisingWave's `WATERMARK FOR`), or estimate it from a backlog histogram (Dataflow's Pub/Sub source).
- **Moving one.** Every operator's watermark is the minimum over its inputs. Flink sends watermarks in-band with the data and doesn't persist them; Dataflow computes them out-of-band in an aggregator and persists them. Naiad-style systems compute a *frontier* from counts of outstanding work instead.
- **Failure modes.** A silent partition freezes the minimum (fixed with *idleness*); a fast source makes downstream operators buffer its data (fixed with *alignment*, which pauses it). Idleness wrongly declared while a source was blocked by backpressure or alignment could drop records in Flink; the fix is tracked in [FLINK-35886](https://issues.apache.org/jira/browse/FLINK-35886).
- **Late data.** Engines drop it (Flink default, allowed lateness 0), fold it in within an *allowed lateness* or *grace* period and emit corrections (Flink, Beam, Kafka Streams), divert it to a side output or a `$late` table (Flink, Confluent Cloud), or let it through to be handled downstream.
- **Now (Dec 2026).** Flink 2.3 (June 2026) added a buffer to watermark alignment because the old design capped backlog catch-up at about 30 event-time seconds per second; Flink 2.0's DataStream V2 generalizes watermarks to any long or boolean signal (FLIP-467). The Dataflow authors' 2026 retrospective keeps watermarks but says most users should never see them: declare a freshness bound and let the engine decide ([Akidau et al., PVLDB 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)).

## ***The Problem***
---
*A streaming aggregation has to emit a result for "the 09:00 to 09:05 window" at some point, but the input never ends and arrives out of order. Waiting forever gives no answers; answering at once gives wrong ones. A watermark is how a system decides when it has waited long enough.*

Events carry the time they happened (*event time*), but they reach the processor at a different time (*processing time*): a phone uploads yesterday's taps when it gets signal, one Kafka partition lags behind another, a retry re-sends an old batch ([[Stream Processing#Event Time and Processing Time|Stream Processing]], [[Clock Synchronization]]). Four practical problems follow:

| Problem | Example | What it costs |
|---|---|---|
| **When to emit** | A count per 5-minute window | Emit too early and the count is low; too late and the dashboard lags |
| **When to forget** | A session window, an outer join, `distinct()` | Without a cutoff, state grows forever; Spark's docs warn `distinct()` without a watermark grows state "indefinitely" ([Databricks docs](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks)) |
| **Uneven inputs** | Partition P0 is live, P1 is replaying a 6-hour backlog | Either the fast input's data piles up waiting, or the slow input's data arrives "late" |
| **Silent inputs** | A partition with no traffic overnight | The minimum over inputs stops; nothing downstream fires |

The Dataflow Model's answer was to stop pretending completeness can be known: "live and breathe under the assumption that we will never know if or when we have seen all of our data" ([Akidau et al., PVLDB 2015](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)). Its 2026 retrospective puts the lesson in one line: "completeness is a thing to estimate, never to await" ([Akidau et al., 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)). This note is about how that estimate is made, moved, kept honest and overridden.

## ***Foundations***
---
*Three ideas: the formal promise a watermark makes, the exact rule that makes a record "late", and the older idea of explicit progress (punctuations, heartbeats, frontiers) that watermarks are one case of.*

### What a Watermark Promises

*A watermark is a function from processing time to event time with three properties. Only two of them are achievable in practice; the third is the thing you trade away.*

Begoli, Akidau, Knowles and colleagues define a watermark for a dataflow node with processing-time function $p$ and event-time function $e$ over input elements $I$ as a function $w: T \to T$ such that ([Begoli et al., 2021](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)):

$$
\underbrace{t_1 \le t_2 \Rightarrow w(t_1) \le w(t_2)}_{\text{monotonicity}} \qquad \underbrace{\forall i \in I:\ w(p(i)) < e(i)}_{\text{conformance}} \qquad \underbrace{w(t) \text{ has no upper bound}}_{\text{liveness}}
$$

*In plain English:* the watermark never moves back ("must never 'move backwards'"); every record that ever arrives is newer than the watermark at the moment it arrives; and the watermark keeps advancing. The paper notes that liveness says nothing about *how far behind* the watermark may lag; bounding the lag needs a delay bound $b$ with $p(i) - e(i) < b$ for all $i$, which real inputs rarely guarantee.

**Perfect vs heuristic.** A conformant watermark is "perfect"; a non-conformant one is "heuristic" ([Begoli et al.](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)). A perfect watermark is possible only when the source knows its own order (a log of database commits, a single ordered file). For anything with independent producers, the system picks liveness over conformance and accepts some late data.

### When Is a Record Late

*Late is not "old". A record is late only relative to the watermark at the moment it arrives, and whether a late record is dropped depends on the window's end plus the allowed lateness.*

A record $i$ is **late** when it breaks conformance: $e(i) \le w(p(i))$ (Begoli et al. call these elements "late data"). For a window $[s, s+L)$ in Flink:

- it **fires** when the watermark passes its end ([Flink window docs](https://nightlies.apache.org/flink/flink-docs-master/docs/dev/datastream/operators/windows/));
- a late element is **still added** if it arrives before the watermark passes the window end plus the allowed lateness $A$, and may cause a *late firing*;
- otherwise it is **dropped** (or sent to a side output). "By default, late elements are dropped when the watermark is past the end of the window", because $A$ defaults to 0.

$$
\text{fate}(i) = \begin{cases} \text{on time} & w(p(i)) < e(i) \\ \text{late, accepted} & e(i) \le w(p(i)) < s + L + A \\ \text{dropped or side output} & w(p(i)) \ge s + L + A \end{cases}
$$

*In plain English:* compare the watermark *now* with the end of the window the record belongs to, not with the record's own age. A record from 6 hours ago is on time if the watermark is still 7 hours behind.

*Worked example (one key, tumbling 10 s windows, $B$ = 2 s, $A$ = 5 s).* Ignoring Flink's extra 1 ms, the source sets $w = \max e - 2$ s. Records arrive in this order:

| # | Event time | Max seen | Watermark after | Window | Fate |
|---|---|---|---|---|---|
| 1 | 09:00:03 | 09:00:03 | 09:00:01 | [00, 10) | on time |
| 2 | 09:00:08 | 09:00:08 | 09:00:06 | [00, 10) | on time |
| 3 | 09:00:13 | 09:00:13 | 09:00:11 | [10, 20) | on time; watermark passes 09:00:10, so [00, 10) **fires with count 2** |
| 4 | 09:00:07 | 09:00:13 | 09:00:11 | [00, 10) | late (07 ≤ 11), but 11 < 10 + 5: **accepted, late firing, count 3** |
| 5 | 09:00:19 | 09:00:19 | 09:00:17 | [10, 20) | on time; watermark passes 09:00:15, so [00, 10) is **purged** |
| 6 | 09:00:09 | 09:00:19 | 09:00:17 | [00, 10) | 17 ≥ 15: **dropped** (or side output) |

Downstream saw two results for [00, 10): 2, then 3. Whether it should add them, replace the first with the second, or retract the first is the accumulation question in [[#Lateness Policies|Lateness Policies]].

### Progress Without Order

*Before watermarks, streaming systems learned progress from the order of the stream itself. Making progress an explicit signal, separate from order, is what let operators run out of order and still know when to emit and forget.*

- **Punctuations (2003).** Tucker, Maier, Sheard and Fegaras proposed embedding markers in a stream that say a subset of values will not appear again, so blocking operators can emit and stateful ones can purge ([Tucker et al., IEEE TKDE 2003](https://ieeexplore.ieee.org/document/1198390)). A watermark is a punctuation on the timestamp attribute; a *heartbeat* is the same thing sent during a lull.
- **Out-of-order processing (2008).** Li, Tufte, Shkapenyuk, Papadimos, Johnson and Maier argued that in-order systems "rely on the physical order of streams to implicitly provide information on stream progress", conflating a logical property with a physical one; their OOP architecture "explicitly provides stream progress to operators" via punctuations or heartbeats. In Gigascope, OOP used about 30% of in-order memory for a windowed count over a union of two streams at 40 s skew, and sustained 760k to 800k packets/s against 400k ([Li et al., PVLDB 2008](https://scispace.com/pdf/out-of-order-processing-a-new-architecture-for-high-5ga241as9x.pdf)).
- **Low watermarks (2013).** MillWheel defined a computation's low watermark as the minimum of its own oldest pending work and its inputs' low watermarks ([Akidau et al., PVLDB 2013](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf)); see [[Stream Processing#Watermarks and Completeness|Stream Processing]] for the formula.
- **Frontiers (2013).** Naiad tracks *pointstamps* (timestamp plus location), counts outstanding events at each, and computes the *frontier*: the pointstamps no other active pointstamp could-result-in. A vertex's `OnNotify(t)` runs only when no further message at time $t$ can arrive ([Murray et al., SOSP 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)). A frontier is a watermark that the system *derives* from what is in flight rather than one the source *asserts*, and it handles loops (timestamps carry loop counters), which plain watermarks do not. The protocol behind this is in [[Progress Tracking in Dataflows]].

The difference between the last two matters in practice. A heuristic watermark can be wrong; a frontier computed from outstanding work cannot, but it is only as good as the timestamps the sources assign, so at the system's edge someone still has to guess. Materialize and Differential Dataflow run on frontiers ([[Incremental Datalog and Differential Dataflow]]); CockroachDB's changefeed *resolved timestamps* are a frontier exported to consumers ([[Change Data Capture]]).

## ***How We Got Here***
---
*Watermarks moved from a database research idea to the default in every major engine in about a decade; the last five years have been about fixing their failure modes rather than inventing new semantics.*

```mermaid
timeline
    title Watermarks and late data
    2003 : Punctuation semantics (Tucker, Maier et al.)
    2008 : Out-of-order processing with explicit progress (Li et al.)
    2013 : MillWheel low watermarks : Naiad frontiers and notifications
    2015 : Dataflow Model - watermarks, triggers, allowed lateness, accumulation
    2019 : Kafka Streams explains grace and suppress instead of watermarks
    2021 : Watermark semantics paper - Flink vs Dataflow
    2022 : Flink 1.15 source watermark alignment : Timestamp tokens (Lattuada and McSherry)
    2023 : Flink 1.17 split-level alignment : Spark 3.4 chained stateful operators
    2025 : Flink 2.0 generalized watermarks (FLIP-467)
    2026 : Flink 2.3 alignment buffer : Dataflow Model Revisited
```

**Database stream research (2003 to 2008).** Punctuations and out-of-order processing came out of the NiagaraST and Gigascope projects at Portland State and AT&T. The insight that stuck was the separation of *progress* from *order* ([Li et al., 2008](https://scispace.com/pdf/out-of-order-processing-a-new-architecture-for-high-5ga241as9x.pdf)).

**Google and Microsoft (2013).** MillWheel used low watermarks per computation, with injectors at the sources reporting their own estimates; it dropped late records, which "empirically affects about 0.001% of records" in its Zeitgeist pipeline ([Akidau et al., 2013](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf)). Naiad generalized progress to cyclic graphs with frontiers and showed a distributed progress protocol whose buffering cut protocol traffic "by one or two orders of magnitude" ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)).

**The Dataflow Model (2015).** Watermarks became one input to *triggers* (when to emit), alongside *allowed lateness* (how long to keep a window) and *accumulation mode* (how successive results relate) ([Akidau et al., 2015](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)). Flink adopted watermarks the same year, sending them in-band; that is still the most copied design.

**Alternatives and refinements (2019 to 2022).** Kafka Streams rejected watermarks and used *stream time* plus a per-window *grace period* ([Roesler, 2019](https://www.confluent.io/ko-kr/blog/kafka-streams-take-on-watermarks-and-triggers/)). The 2021 semantics paper gave the first formal definition and compared Flink's in-band design with Dataflow's out-of-band one ([Begoli et al., 2021](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)). Lattuada and McSherry's *timestamp tokens* argued that operators should hold a capability to send at a time rather than forward watermark messages, because watermark-based systems keep invoking operators "even when idle" ([Lattuada and McSherry](https://arxiv.org/pdf/2210.06113)).

**Fixing the failure modes (2022 to 2026).** Uneven sources got alignment (Flink 1.15 at source level, 1.17 at split level). Chained stateful operators in Spark got a two-watermark rule (Spark 3.4). Idleness got a correctness fix (FLINK-35886, closed as fixed). Flink 2.3 then had to fix alignment itself. Details below.

## ***How It Works***
---
*Follow one watermark through its life: generated at a source, combined at every operator, held back or released by idleness and alignment, compared against each record to decide lateness, and lost or kept across a failure.*

### Making a Watermark at the Source

*The source is where the guess is made, because it is the only place that knows the partitions and their order. Everything downstream only combines guesses.*

Flink's docs make the point directly: assign the watermark strategy at the source, because that "allows sources to exploit knowledge about shards/partitions/splits"; assigning it later is a fallback ([Flink docs](https://ci.apache.org/projects/flink/flink-docs-master/docs/dev/datastream/event-time/generating_watermarks/)). With Kafka, "watermarks are generated inside the Kafka consumer, per Kafka partition", and merged like any other inputs. If one consumer instance reads several partitions and generates a single watermark after interleaving them, the partitions' disorder adds up and the watermark is worse.

| Generator | Rule | Used by |
|---|---|---|
| **Bounded out-of-orderness** | $w = \max e - B$ (Flink subtracts a further 1 ms) | Flink `forBoundedOutOfOrderness`; Spark `withWatermark(col, B)`; RisingWave `WATERMARK FOR col AS col - INTERVAL` ([RisingWave docs](https://docs.risingwave.com/processing/watermarks)) |
| **Periodic** | Observe events, emit the current $w$ on a timer (Flink's default auto-watermark interval is 200 ms per [Confluent's docs](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html)) | Flink `onPeriodicEmit` |
| **Punctuated** | Emit "a watermark immediately" when a marker event appears in the data | Flink punctuated generators; sources whose producers write their own progress markers |
| **Backlog estimate** | Histogram of buffered event times; watermark from "the smallest non-empty bucket" | Dataflow's "bespoke watermark generator for Google Pub/Sub" ([Begoli et al.](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)) |
| **Managed default** | Max event time per Kafka partition, fixed 180 ms tolerance | Confluent Cloud for Flink's `SOURCE_WATERMARK` ([Confluent docs](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html)) |
| **Exact** | The source knows its order (a single ordered log, a database's commit order) | CDC sources with resolved timestamps; frontier-based systems |

The bound $B$ is the only knob most users ever touch, and it encodes a guess about the worst delay that matters. Spark's docs state the trade honestly: queries "always process records that arrive within the threshold" and "might still process records that arrive outside the threshold, but this isn't guaranteed" ([Databricks docs](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks)).

### Moving It Through the Graph

*Every engine combines input watermarks with a minimum. They differ in where that minimum is computed: inside the data stream, in a central service, or from counts of outstanding work.*

```mermaid
flowchart LR
    P0["P0 max 09:00:40<br/>w = 09:00:35"] --> S1
    P1["P1 max 09:00:22<br/>w = 09:00:17"] --> S1
    P2["P2 max 09:00:31<br/>w = 09:00:26"] --> S2
    S1["source task 1<br/>min = 09:00:17"] --> K1
    S1 --> K2
    S2["source task 2<br/>min = 09:00:26"] --> K1
    S2 --> K2
    K1["window task A<br/>min = 09:00:17"] --> SINK
    K2["window task B<br/>min = 09:00:17"] --> SINK["sink<br/>min = 09:00:17"]
```

After a shuffle every downstream task reads from every upstream task, so one slow partition sets the watermark for the whole job (here P1, $B$ = 5 s). The table compares the three designs.

| | **In-band (Flink)** | **Out-of-band (Dataflow)** | **Derived frontier (Naiad, Timely)** |
|---|---|---|---|
| How it travels | Special metadata messages "alongside regular data output" | Workers report to "a separate aggregator node", which computes each stage's minimum | Workers broadcast count deltas for pointstamps; each computes the frontier locally |
| Persistence | "Flink's processing nodes do not persist watermark metadata" | Histograms "kept in memory and stored persistently" | Recomputed from outstanding work |
| Holding back | An operator forwards a watermark only after fully processing it | *Watermark holds*: "timestamps stored in a node's state that prevent its watermark from advancing" | An operator keeps a capability (timestamp token) until it is done |
| Measured cost | About 100 ms median latency per shuffle stage, growing with depth | About 500 to 1,000 ms per stage, flat with depth | Naiad: 753 µs median per iteration on 64 machines |
| Source | [Begoli et al.](https://vldb.org/pvldb/vol14/p3135-begoli.pdf) | [Begoli et al.](https://vldb.org/pvldb/vol14/p3135-begoli.pdf) | [Murray et al.](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf), [Lattuada and McSherry](https://arxiv.org/pdf/2210.06113) |

The Flink and Dataflow latency figures come from the paper's benchmark (Flink 1.12.1 and Dataflow with Beam 2.27, n1-standard-2 workers, 1-second windows); the authors note Dataflow's defaults were conservative (about 3 s per shuffle and window until tuned). The Naiad figure is a different benchmark (a barrier loop), shown only for scale.

**Spark: one global watermark per micro-batch.** Structured Streaming "individually tracks the maximum event time for each input stream, calculates watermarks based on the corresponding delay, and determines a single global watermark", the minimum by default; setting `spark.sql.streaming.multipleWatermarkPolicy` to `max` lowers latency but "drops data from the slowest streams" ([Databricks docs](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks)). When stateful operators are chained (a window aggregation feeding another), the first one's output is necessarily older than the current watermark, so a single watermark would mark it all late. Spark 3.4 fixed this by giving each stateful operator two values: "use the previous batch watermark for late record filtering and the current batch watermark for state eviction" ([SPARK-40925](https://jira.apache.org/jira/browse/SPARK-40925)).

*Why one watermark fails (our illustration).* Batch 8 advances the global watermark from 10:05 to 10:10. A 5-minute window aggregation therefore closes window [10:00, 10:05) in batch 8 and emits its result downstream in the same batch. If the next stateful operator judged that row against 10:10, it would look five minutes late the moment it was produced, and the pipeline would drop its own output. Splitting the roles (filter late input with the older watermark, evict state with the newer one) is what the JIRA prescribes; how Spark also accounts for each operator's window size when passing the watermark on is not covered by the sources read here.

### Idle Inputs

*A minimum over inputs is only as fast as the slowest input, and an input with no data is infinitely slow. Idleness takes such inputs out of the minimum, but marking a busy input idle loses data.*

Without help, "the overall watermark is held back", since it is "computed as the minimum over all the different parallel watermarks". Flink's `withIdleness(d)` marks an input idle after $d$ without records; idle inputs are excluded until they produce again ([Flink docs](https://ci.apache.org/projects/flink/flink-docs-master/docs/dev/datastream/event-time/generating_watermarks/)). Begoli et al. describe the same thing as a source declaring itself idle, which "temporarily excludes" its channels.

**The bug that showed the danger.** Idleness was measured with wall-clock time. When the runtime stopped polling a source because of backpressure or alignment, the timeout kept running, the source was marked idle while it still had records, the combined watermark jumped ahead, and the blocked source's records were then late and dropped ([FLINK-35886](https://issues.apache.org/jira/browse/FLINK-35886)). FLIP-471's fix is a clock that "does not advance when the respective WatermarkGenerator is blocked" ([FLIP-471](https://cwiki.apache.org/confluence/spaces/FLINK/pages/315493281/FLIP-471+Fixing+watermark+idleness+timeout+accounting)). The JIRA is closed as fixed and lists versions 1.18.1, 1.19.1 and 1.20.0 without a readable field label, so treat them as probable fix versions until checked; upgrade to a current release rather than rely on them.

*Worked example.* Two splits, alignment drift 30 s, idleness 60 s. Split A is at event time 10:00:00, split B at 10:00:45, so B is paused by alignment. After 60 s of wall-clock pause, B is marked idle and leaves the minimum. Nothing changes yet (A is the minimum). Now A races ahead to 10:02:00; with B idle, the job watermark follows A to 10:02:00. When B resumes, its records from 10:00:45 onward are two minutes behind the watermark and, with allowed lateness 0, every one is dropped. With the fixed clock, B's idle timer never ran while it was paused.

Confluent Cloud's defaults show the same trade: a 5-minute default idleness detection timeout and a 5-minute default maximum drift for alignment ([Confluent docs](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html)).

### Watermark Alignment

*When one source runs ahead, operators downstream must buffer its events until the slow sources catch up. Alignment pauses the fast source instead, trading its throughput for bounded state.*

Flink 1.15 added it because "data sources that increase watermarks at different paces could lead to problems with downstream operators", which "might need to buffer excessive amounts of data" ([Flink 1.15 announcement](https://flink.apache.org/2022/05/05/announcing-the-release-of-apache-flink-1.15/)). Sources in an *alignment group* share their watermarks; a source more than a *maximal drift* ahead of the group's minimum is paused; an *update interval* says how often the group's state is refreshed. It works only with FLIP-27 sources; split-level alignment (several splits in one reader) came in Flink 1.17 ([Flink docs](https://ci.apache.org/projects/flink/flink-docs-master/docs/dev/datastream/event-time/generating_watermarks/)).

$$
\text{paused}(s) \iff w_s - \min_{s' \in G} w_{s'} > D
$$

*In plain English:* a source in group $G$ waits whenever it is more than the drift $D$ ahead of the slowest member.

**Alignment's own bottleneck.** The group minimum is announced only every update interval, so a source that catches up must wait for the next announcement before it may go on. Flink 2.3's release notes give the consequence: with a 30 s drift and about 1 s updates, alignment capped backlog processing at "30 'event time' seconds per each 1 'real world' second". The fix (FLINK-37399) adds an alignment buffer, default size 3, that "delays the application of the watermark alignment algorithm by 3 update intervals"; sources pause slightly later, potentially increasing the state of windowed and temporal operators, which the announcement calls negligible in practice. `pipeline.watermark-alignment.buffer-size = 0` restores 2.2 behaviour ([Flink 2.3 announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/)).

*Worked example.* A job replays a 6-hour backlog (21,600 s of event time). At the old cap of 30 event-time seconds per wall-clock second, catching up takes at least 21,600 / 30 = 720 s, 12 minutes, however fast the hardware is. That floor is what the buffer removes. (The announcement gives the cap, not a new figure; the arithmetic is ours.)

### Lateness Policies

*Once a watermark has been passed, every engine must choose what to do with records that arrive behind it. The choices are drop, update, divert, or let downstream decide, and the update choice raises a second question: how should successive results combine?*

| Policy | What happens | Engines |
|---|---|---|
| **Drop** | Records behind the watermark (past end plus lateness) are discarded | Flink default (allowed lateness 0); MillWheel; Spark windows after state eviction |
| **Allowed lateness + late firings** | Window state kept for $A$ more event time; each late record can re-fire the window. In session windows, "late firings can merge windows that were previously separate" | Flink `allowedLateness`; Beam/Dataflow allowed lateness with a late trigger ([Flink window docs](https://nightlies.apache.org/flink/flink-docs-master/docs/dev/datastream/operators/windows/)) |
| **Grace period** | Window open until stream time passes end plus grace; `suppress` holds output until close | Kafka Streams ([Roesler, 2019](https://www.confluent.io/ko-kr/blog/kafka-streams-take-on-watermarks-and-triggers/)) |
| **Side output** | Late records go to a separate stream for inspection or repair | Flink `sideOutputLateData(OutputTag)` |
| **Filter to a table** | Late records filtered "immediately at the source" into `<table>$late` | Confluent Cloud for Flink, `filter` mode (default is `pass-through`, where operators decide) ([Confluent docs](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html)) |
| **Ignore late changes to expired rows** | Rows at or below the watermark expire; late INSERT/UPDATE/DELETE on them are ignored, without deleting results already in downstream views | RisingWave `WATERMARK ... WITH TTL` ([RisingWave docs](https://docs.risingwave.com/processing/watermarks)) |

**Beam's warning.** `AfterWatermark()` fires "exactly once when the watermark passes the end of the window", with optional `early` and `late` triggers; the SDK flags that it "may cause data loss if lateness allowed and no late trigger set" ([Beam trigger docs](https://beam.apache.org/releases/pydoc/2.72.0/apache_beam.transforms.trigger.html)). Allowing lateness keeps the state; only a late trigger turns it into output.

**Accumulation: what a second result means.** If a window fires twice, downstream must know whether the second result *replaces*, *adds to* or *retracts and replaces* the first. Using the worked example above (counts 2, then 3):

| Mode | Second pane emits | Downstream must |
|---|---|---|
| Discarding | 1 (only the new record) | Sum panes |
| Accumulating | 3 | Overwrite by window key (upsert) |
| Accumulating and retracting | −2, then +3 | Apply both; works even through further aggregation |

The Dataflow Model defined all three ([Akidau et al., 2015](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)); Beam's Python SDK exposes discarding and accumulating. Flink's docs warn that late firings put "multiple results for the same window" in the stream, which you "may need to account for or deduplicate". The 2026 retrospective says the retraction mechanism was sound but shown to the wrong audience: "When consistency is the engine's job, the user never needs to see a retraction at all" ([Akidau et al., 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)). That is how changelog-based engines ([[Materialized Views and Derived Data]]) handle it: corrections are ordinary changelog rows.

### A Window From Open to Purged

*The life of one window is a small state machine driven by the watermark; the allowed lateness is the time between "fired" and "gone".*

```mermaid
stateDiagram-v2
    [*] --> Open: first record for window
    Open --> Open: on-time record (early trigger may fire)
    Open --> Fired: watermark passes end
    Fired --> Fired: late record within lateness, late firing
    Fired --> Purged: watermark passes end plus allowed lateness
    Purged --> [*]
    note right of Purged: later records are dropped or side-output
```

Spark's output modes map onto the same machine: in **append** mode a row is written only "after the watermark threshold has passed"; in **update** mode rows are written as computed and overwritten later; in **complete** mode state is never dropped ([Databricks docs](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks)).

### Watermarks After a Failure

*Recovery restores operator state from a snapshot, but not every engine restores the watermark with it. When it is not restored, the job briefly believes it is at the beginning of time.*

- **Flink.** Watermarks are not persisted; after a restart a node's watermark "is set to a low-valued constant" until new ones flow ([Begoli et al.](https://vldb.org/pvldb/vol14/p3135-begoli.pdf)). Timers and window contents come back from the checkpoint, so nothing fires early, but output is delayed until every source has produced a new watermark. With [[Stream Processing#Checkpoints: Aligned and Unaligned|unaligned checkpoints]], restored in-flight data is processed before watermarks are regenerated, so watermark-dependent operators may see records in a different interleaving than before the crash.
- **Dataflow.** Watermark state is persisted with the aggregator's histograms, so a restarted worker resumes from the stored value.
- **Spark.** The watermark is part of the batch metadata in the checkpoint, so a restarted query continues from the last committed batch's watermark (our reading of its per-batch design; the docs cited here do not say it in these words).

The choice matters for exactly-once output: if the watermark after recovery differs from before, the set of records judged late can differ, and a replayed run is no longer deterministic. Consistent snapshots of the state itself are the subject of [[Distributed Snapshots]].

### Other Things Called Watermarks

*Distributed systems reuse the word for any monotone "everything below here is settled" marker. They are cousins of the event-time watermark, not the same thing.*

| Name | Meaning | Note |
|---|---|---|
| Kafka high watermark | Offset up to which all in-sync replicas have a record; consumers read below it | [[Logs and Streaming]] |
| DBLog low and high watermarks | UUID markers written to a table to bracket a chunk read in the change log | [[Change Data Capture]] |
| Resolved timestamp | Changefeed promise that no unseen row with a lower timestamp will be emitted | [[Change Data Capture]] |
| MVCC GC watermark | Oldest snapshot any reader may still use; versions below can be reclaimed | [[MVCC and Version Garbage Collection]] |
| Replay watermark | Point up to which a replica has applied a parallel log | [[Parallel State Machine Replication]] |

What they share with the event-time watermark is the shape (a monotone lower bound computed as a minimum over participants) and the failure mode (one stuck participant stops everyone).

## ***Where It Is Now***
---
*As of December 2026: Flink is turning the watermark into a general signal and fixing alignment's throughput cap; managed services hide the strategy behind defaults; SQL engines want per-query watermarks; and the most-read paper on the topic argues users should declare freshness and never pick a watermark.*

- **Flink 2.3 (June 25, 2026)** added the alignment buffer (FLINK-37399) described above, and checkpoints that can complete while recovering from an unaligned checkpoint (FLIP-547, off by default) ([announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/)).
- **Generalized watermarks (FLIP-467, Flink 2.0).** In the DataStream V2 API a watermark is any declared signal "no longer restricted to event time semantics": a `LongWatermark` combined by MIN or MAX, or a `BoolWatermark` combined by AND or OR, with a choice between default values and waiting for every channel; process functions handle them in `onWatermark` ([FLIP-467](https://cwiki.apache.org/confluence/display/FLINK/FLIP-467:+Introduce+Generalized+Watermarks)). FLIP-499 rebuilds event time on it: event time as a MIN-combined long watermark, idleness as an AND-combined boolean ([FLIP-499](https://cwiki.apache.org/confluence/display/FLINK/FLIP-499:+Support+Event+Time+by+Generalized+Watermark+in+DataStream+V2)). The interfaces are `@Experimental`.
- **Per-query watermarks in Flink SQL (FLIP-581, under discussion).** Flink SQL can set watermarks only in `CREATE TABLE`, so different consumers can't use different lateness tolerances; the proposal adds an `APPLY_WATERMARK` table function on any input, including views and subqueries (created February 2026, last updated May 2026, no target release) ([FLIP-581](https://cwiki.apache.org/confluence/spaces/FLINK/pages/430407801/FLIP-581+Support+Flexible+Watermark+Assignment+via+Built-in+Function)).
- **Managed defaults.** Confluent Cloud's Flink computes a per-partition watermark with a fixed 180 ms tolerance unless told otherwise, and can route late records to a `$late` system table ([Confluent docs](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html)). That moves the "how late is late" decision from user code to a platform default.
- **The retrospective's verdict (PVLDB 19, 2026).** The Dataflow authors say "Watermarks solve completeness at low latency" and "were a deliberate sweetspot choice, not an oversight", but that "not all situations truly need such a completeness signal"; it matters for single conclusive answers and for reasoning about absence (outer joins, anomaly detection). In production the trigger language shrank to "fire when the watermark passes, and fire periodically", and what users wanted "was never a language for when; it was a contract for how fresh". Their rewrite would talk about "declared constraints on change", where "the watermark does not necessarily go away, but a table is free to decide whether to use it for finalization" ([Akidau et al., 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)). The freshness-bound products they cite are in [[Stream Processing#Streaming Becomes Materialized Views|Stream Processing]].

## ***Trade-offs & Open Problems***
---
*Every knob moves the same three things against each other: latency, completeness, and state size. The open problems are about choosing the knobs automatically and making lateness visible.*

| Choice | You gain | You pay |
|---|---|---|
| Small bound $B$ | Low latency | More late records |
| Large bound $B$ or long allowed lateness | Fewer drops | Latency (append mode) or state held longer |
| Short idleness timeout | A silent partition can't stall the job | A slow-but-alive partition can lose data |
| Tight alignment drift | Bounded buffered state | Slower backlog catch-up; fast sources paused |
| Min across inputs (default) | Nothing marked late by mistake | Slowest input sets latency |
| Max across inputs (Spark option) | Latency of the fastest input | Slow inputs' data dropped |
| In-band propagation | Low latency, no central service | Watermarks lost on restart; operators invoked even when idle |
| Out-of-band propagation | Persisted, depth-independent | Central aggregator adds hundreds of ms per stage |
| Accumulating/retracting output | Correct results despite lateness | Every consumer must handle updates |

**Open problems:**

- **Choosing $B$.** It encodes a delay distribution nobody measures. The Pub/Sub histogram approach estimates from backlog, but no mainstream engine adapts $B$ to observed lateness with a stated loss target; dropped-record metrics are often the only feedback.
- **Lateness is silent by default.** With allowed lateness 0 and no side output, Flink drops records without a trace in the result. Side outputs and `$late` tables help, but only if someone reads them.
- **Recovery determinism.** Non-persisted watermarks plus unaligned checkpoints mean a recovered job can classify different records as late than the original run would have.
- **Cycles.** Plain watermarks don't handle iterative dataflows; frontiers with loop counters do, and the 2026 retrospective lists cycles as something the Dataflow Model "missed".
- **One watermark per table.** SQL engines bind lateness to the source table, so two consumers with different freshness needs must duplicate the table (FLIP-581's motivation).
- **Clocks at the edge.** Event time is whatever the producer stamped; a phone with a wrong clock makes perfectly ordered data "late" or far in the future ([[Clock Synchronization]], [[Time and Clocks]]).

## ***Resources***
---
*Primary papers first, then engine docs and proposals with dates.*

**Papers**
- [Watermarks in Stream Processing Systems: Semantics and Comparative Analysis of Apache Flink and Google Cloud Dataflow](https://vldb.org/pvldb/vol14/p3135-begoli.pdf): Begoli, Akidau, Knowles et al., PVLDB 14, 2021. The formal definition and the in-band vs out-of-band benchmark.
- [MillWheel: Fault-Tolerant Stream Processing at Internet Scale](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf): Akidau et al., PVLDB 2013. Low watermarks.
- [The Dataflow Model](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf): Akidau et al., PVLDB 2015. Triggers, allowed lateness, accumulation modes.
- [The Dataflow Model Revisited](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf): Akidau, Fernández-Moctezuma et al., PVLDB 19, 2026.
- [Naiad: A Timely Dataflow System](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf): Murray et al., SOSP 2013. Pointstamps and frontiers.
- [Timestamp Tokens: A Better Coordination Primitive for Data-Processing Systems](https://arxiv.org/pdf/2210.06113): Lattuada and McSherry, about 2022.
- [Out-of-Order Processing: A New Architecture for High-Performance Stream Systems](https://scispace.com/pdf/out-of-order-processing-a-new-architecture-for-high-5ga241as9x.pdf): Li et al., PVLDB 2008.
- [Exploiting Punctuation Semantics in Continuous Data Streams](https://ieeexplore.ieee.org/document/1198390): Tucker, Maier, Sheard and Fegaras, IEEE TKDE 2003.

**Engine docs and proposals**
- [Flink: Generating Watermarks](https://ci.apache.org/projects/flink/flink-docs-master/docs/dev/datastream/event-time/generating_watermarks/) and [Windows](https://nightlies.apache.org/flink/flink-docs-master/docs/dev/datastream/operators/windows/) (allowed lateness, side outputs).
- [Flink 1.15 announcement](https://flink.apache.org/2022/05/05/announcing-the-release-of-apache-flink-1.15/) (May 2022, alignment); [Flink 2.3.0 announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/) (June 2026, alignment buffer).
- [FLINK-35886](https://issues.apache.org/jira/browse/FLINK-35886) and [FLIP-471](https://cwiki.apache.org/confluence/spaces/FLINK/pages/315493281/FLIP-471+Fixing+watermark+idleness+timeout+accounting): idleness while blocked.
- [FLIP-467](https://cwiki.apache.org/confluence/display/FLINK/FLIP-467:+Introduce+Generalized+Watermarks), [FLIP-499](https://cwiki.apache.org/confluence/display/FLINK/FLIP-499:+Support+Event+Time+by+Generalized+Watermark+in+DataStream+V2), [FLIP-581](https://cwiki.apache.org/confluence/spaces/FLINK/pages/430407801/FLIP-581+Support+Flexible+Watermark+Assignment+via+Built-in+Function).
- [Databricks: Apply watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks) and [SPARK-40925](https://jira.apache.org/jira/browse/SPARK-40925) (Spark 3.4).
- [Beam trigger module](https://beam.apache.org/releases/pydoc/2.72.0/apache_beam.transforms.trigger.html).
- [Confluent Cloud: Time and Watermarks](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html).
- [RisingWave: Watermarks](https://docs.risingwave.com/processing/watermarks).
- [Kafka Streams' Take on Watermarks and Triggers](https://www.confluent.io/ko-kr/blog/kafka-streams-take-on-watermarks-and-triggers/): Roesler, 2019.

## ***Related Notes***
---
*Watermarks sit between time, logs and state: these notes cover the engines that use them, the clocks that feed them, and the other "settled below here" markers.*

- [[Stream Processing]] — The engines, windows and checkpoints this note goes deeper on.
- [[Distributed Snapshots]] — Consistent cuts of the operator state that watermarks drive.
- [[Checkpointing]] — Checkpoint intervals and recovery costs.
- [[Time and Clocks]] — Event time, logical time and happens-before.
- [[Clock Synchronization]] — Why producer timestamps disagree.
- [[Logs and Streaming]] — Kafka partitions as watermark sources; the high watermark.
- [[Change Data Capture]] — DBLog watermarks and resolved timestamps.
- [[Materialized Views and Derived Data]] — Freshness bounds and changelog corrections instead of user-facing retractions.
- [[Progress Tracking in Dataflows]] — Pointstamps, could-result-in and the distributed frontier protocol in depth.
- [[Incremental Datalog and Differential Dataflow]] — Frontier-based progress in differential dataflow.
- [[Partitioning]] — Why one slow partition sets the job's watermark.
- [[Reliability Patterns]] — Backpressure, which interacts with idleness and alignment.
- [[MVCC and Version Garbage Collection]] — The GC watermark, the same minimum-over-participants shape.
- [[Parallel State Machine Replication]] — Replay watermarks in parallel log apply.
- [[Streaming State Stores]] — Where window state lives until the watermark purges it, and how old versions are collected.
- [[Prediction Market Resolution]] — The same lateness question with money on it: when can you say something didn't happen?
