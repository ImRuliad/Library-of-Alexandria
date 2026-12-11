---
aliases:
  - Pointstamps
  - Dataflow Frontiers
  - Timestamp Tokens
  - Could-Result-In
tags:
  - distributed-systems
  - foundations
  - stream-processing
  - progress-tracking
  - frontiers
  - timely-dataflow
  - naiad
  - materialize
status: draft
sources:
  - https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf
  - https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf
  - https://www.microsoft.com/en-us/research/publication/formal-analysis-of-a-distributed-algorithm-for-tracking-progress/
  - https://www21.in.tum.de/~traytel/papers/itp21-progress_tracking/index.html
  - https://www.isa-afp.org/entries/Progress_Tracking.html
  - https://arxiv.org/pdf/2210.06113
  - https://arxiv.org/pdf/1503.08877
  - https://arxiv.org/pdf/1812.01371
  - https://timelydataflow.github.io/timely-dataflow/chapter_1/chapter_1.html
  - https://timelydataflow.github.io/timely-dataflow/chapter_2/chapter_2_4.html
  - https://dev.materialize.com/api/rust/timely/dataflow/operators/struct.Capability.html
  - https://docs.rs/crate/timely/0.29.0/source/src/progress/reachability.rs
  - https://github.com/TimelyDataflow/timely-dataflow/releases
  - https://crates.io/crates/timely
  - https://materialize.com/blog/speeding-up-timely-dataflow/
  - https://materialize.com/blog/virtual-time-consistency-scalability/
  - https://materialize.com/docs/markdown-docs/reference/system-catalog/mz_internal/index.md
  - https://materialize.com/docs/serve-results/durable-subscriptions/
  - https://dev.materialize.com/api/rust/src/mz_compute_client/as_of_selection.rs.html
  - https://github.com/pathwaycom/pathway
  - https://deepwiki.com/pathwaycom/pathway/2.1-dataflow-engine
  - https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Timestamps That Form a Partial Order|Timestamps That Form a Partial Order]]
    - [[#Pointstamps and Could-Result-In|Pointstamps and Could-Result-In]]
    - [[#The Frontier|The Frontier]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Counting Outstanding Work on One Machine|Counting Outstanding Work on One Machine]]
    - [[#Worked Example: A Loop With Two Epochs|Worked Example: A Loop With Two Epochs]]
    - [[#The Distributed Progress Protocol|The Distributed Progress Protocol]]
    - [[#Making It Cheap: Projection and Accumulation|Making It Cheap: Projection and Accumulation]]
    - [[#From Notifications to Capabilities|From Notifications to Capabilities]]
    - [[#Frontiers as a Database Interface: Materialize|Frontiers as a Database Interface: Materialize]]
    - [[#Other Uses of Frontiers|Other Uses of Frontiers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Progress tracking is how a dataflow system knows that no more data for a given logical time can ever reach a given operator. Naiad derived that fact by counting outstanding work instead of trusting sources to promise it, and that one idea now coordinates timely dataflow, differential dataflow and Materialize.*

- **The question.** An operator that sums "everything in epoch 5" must know when epoch 5 is over. [[Watermarks and Late Data|Watermarks]] answer by having sources *assert* a lower bound. Progress tracking answers by *deriving* it from what is still in flight.
- **Pointstamps (Naiad, 2013).** Every message and every pending notification is tagged with a *pointstamp*: a timestamp plus a location in the graph. The system keeps, per pointstamp, an *occurrence count* (outstanding events there) and a *precursor count* (active pointstamps that *could-result-in* it). A pointstamp with no precursors is in the *frontier*, and only then is it safe to say "time $t$ is done here" ([Murray et al., SOSP 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)).
- **Partial orders and loops.** Timestamps carry an epoch plus one counter per enclosing loop. That lets epochs overlap and lets iterations of a loop finish one by one, which plain watermarks can't express.
- **Distributed without a coordinator in the hot path.** Each worker broadcasts count *deltas* to all workers in FIFO order and computes its own frontier. The safety property is that "no local frontier ever moves ahead of the global frontier"; it was proved mechanically in TLA ([Abadi et al., FORTE 2013](https://www.microsoft.com/en-us/research/publication/formal-analysis-of-a-distributed-algorithm-for-tracking-progress/)) and later in Isabelle/HOL ([Brun et al., ITP 2021](https://www21.in.tum.de/~traytel/papers/itp21-progress_tracking/index.html)).
- **Capabilities.** Timely dataflow (the Rust successor) hands operators *capabilities*, or *timestamp tokens*: objects that grant the right to send at a time. Holding one holds back everyone downstream; dropping or downgrading it lets the frontier advance ([Lattuada and McSherry, 2022](https://arxiv.org/pdf/2210.06113)).
- **Now (Dec 2026).** Materialize exposes frontiers directly as `read_frontier` and `write_frontier` in its catalog and as progress rows in `SUBSCRIBE`; timely dataflow shipped nine releases in 2026 (0.26.0 in February to 0.32.0 in November) with progress-tracking performance work, including a March change that cut one benchmark's step from about 350 ms to about 4 ms ([McSherry, 2026](https://materialize.com/blog/speeding-up-timely-dataflow/)).

## ***The Problem***
---
*Data arrives out of order, on many machines, through graphs that can loop. An operator that must produce a complete answer for a time needs proof that nothing more for that time is coming, and a guess (a timeout, a watermark heuristic) can be wrong.*

Three situations make "is time $t$ finished?" hard:

| Situation | Why it's hard | What goes wrong with a guess |
|---|---|---|
| Parallel workers | Records for epoch 5 are spread across 64 machines and channels | One worker declares epoch 5 done while another still has a record for it in a network buffer |
| Multi-stage graphs | An operator three hops away can still emit epoch-5 data because of an input it hasn't processed yet | Downstream closes the window, then a late record arrives |
| Loops | An iterative algorithm sends data back to its own input | No source can predict how many iterations remain, so no source can assert a watermark for "iteration 7 is done" |

[[Watermarks and Late Data]] covers the first two from the event-time side: a source promises "nothing below $w$", the promise flows downstream as a minimum, and late data is handled by policy. Its own notes flag the gap this note covers: plain watermarks "don't handle iterative dataflows", and the 2026 Dataflow Model retrospective lists cycles among the things the model "missed" ([Akidau et al., PVLDB 19, 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)).

The idea behind progress tracking is to stop asking sources for a promise inside the system. If the system knows every message and every piece of pending work, and knows how the graph can transform timestamps, it can *compute* which times are still possible at each operator. The timely dataflow book puts it as a design principle: "Continual information about the progress of a computation is the only basis of coordination in timely dataflow" ([timely book, ch. 1](https://timelydataflow.github.io/timely-dataflow/chapter_1/chapter_1.html)).

## ***Foundations***
---
*Three definitions do all the work: timestamps that form a partial order, pointstamps with a could-result-in relation, and the frontier of active pointstamps. Read them once and the protocols below are bookkeeping.*

### Timestamps That Form a Partial Order

In Naiad a timestamp is an epoch $e \in \mathbb{N}$ (which input batch it came from) plus a vector of loop counters $\langle c_1, \dots, c_k \rangle$, "one loop counter for each of the k loop contexts that contain the associated edge" ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)). Three special vertices change timestamps:

| Vertex | Effect on $(e, \langle c_1, \dots, c_k\rangle)$ | Where |
|---|---|---|
| Ingress | Append a counter: $\langle c_1, \dots, c_k, 0 \rangle$ | Entering a loop |
| Feedback | Increment the innermost: $c_k \to c_k + 1$ | On the back edge of a loop |
| Egress | Drop the innermost counter | Leaving a loop |

Within a loop context, $t_1 \le t_2$ requires $e_1 \le e_2$ *and* the counter sequences compared lexicographically. So $(1, \langle 3 \rangle)$ and $(2, \langle 0 \rangle)$ are **incomparable**: epoch 2 is later, but its counter is smaller. That incomparability is the point. It lets the system run iteration 0 of epoch 2 while epoch 1 is still on iteration 3, without either blocking the other. [[Incremental Datalog and Differential Dataflow]] explains why differential dataflow needs exactly this partial order to reuse work across input changes *and* iterations.

### Pointstamps and Could-Result-In

A **pointstamp** is a pair $(t, l)$: a timestamp and a location, either an edge (a message in flight on it) or a vertex (a notification the vertex asked for). Naiad's key relation:

$$
(t_1, l_1) \;\text{could-result-in}\; (t_2, l_2) \iff \Psi[l_1, l_2](t_1) \le t_2
$$

*In words: work at time $t_1$ at location $l_1$ could eventually cause work at time $t_2$ at $l_2$ if some path from $l_1$ to $l_2$ turns $t_1$ into a time at or before $t_2$.* $\Psi[l_1, l_2]$ is the *path summary*: the smallest adjustment any path can make (ingress, feedback and egress steps composed). Naiad computes these summaries once from the graph's structure.

Worked example: a loop body vertex $B$ with a feedback edge back to itself, and an egress to $C$ outside the loop. From a message at $(1, \langle 2 \rangle)$ on the edge into the feedback vertex, the minimal path to $B$'s input adds one to the counter, so it could-result-in $(1, \langle 3 \rangle)$ at $B$ (and every later counter). Its minimal path to $C$ drops the counter, so it could-result-in $(1)$ at $C$.

### The Frontier

The system tracks, for every **active** pointstamp (one with outstanding events), two numbers ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)):

- **Occurrence count**: "how many outstanding events bear the pointstamp".
- **Precursor count**: "how many active pointstamps precede it in the could-result-in order".

$$
\text{Frontier} = \{\, p \in \text{Active} \;:\; \text{precursor}(p) = 0 \,\}
$$

*In words: the frontier is the set of active pointstamps that nothing else still active could feed into.* A notification at a pointstamp in the frontier is safe to deliver, because no event anywhere in the system can still produce work at or before it. Because no frontier element could-result-in another, the frontier is an **antichain**: a set of mutually incomparable times. Timely dataflow's API exposes exactly that: an input's frontier is a list of timestamps where "any future time must be greater or equal to some element of the list" ([timely book, ch. 2.4](https://timelydataflow.github.io/timely-dataflow/chapter_2/chapter_2_4.html)).

How this relates to the other "settled below here" markers:

| Mechanism | Who decides | Handles loops | Can be wrong |
|---|---|---|---|
| Punctuations, heartbeats ([[Watermarks and Late Data#Progress Without Order|Watermarks]]) | Sources or operators insert markers | No | Yes, if the source misjudges |
| Watermark (Flink, Dataflow) | Sources assert, operators take the minimum | No | Yes (heuristic watermarks) |
| Frontier (Naiad, timely) | Derived from counts of outstanding work | Yes | No, inside the system; only as good as the timestamps sources assign |
| Resolved timestamp ([[Change Data Capture]]) | The database exports its own frontier | n/a | No, for committed data |

## ***How We Got Here***
---
*Progress tracking came out of one project, Naiad at Microsoft Research in 2013, and has been refined since by the same group of people, through formal proofs, a Rust rewrite, a better operator API and a commercial database.*

```mermaid
timeline
    title Progress tracking in dataflows
    2013 : Naiad (SOSP) pointstamps and frontiers : TLA proof of the distributed protocol (FORTE)
    2015 : Falkirk Wheel, rollback recovery at frontiers (arXiv, later SoCC 2021)
    2016 : Timely dataflow CACM article
    2019 : Megaphone, state migration at frontier boundaries (PVLDB)
    2021 : Isabelle/HOL verification of timely's protocol (ITP)
    2022 : Timestamp tokens paper (arXiv)
    2026 : timely 0.29 to 0.32, progress-tracking speedups
```

| Year | Work | What it added |
|---|---|---|
| 2013 | Murray, McSherry, Isaacs, Isard, Barham, Abadi, "Naiad: A Timely Dataflow System" ([SOSP](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)) | Pointstamps, could-result-in, frontiers, `OnNotify`, and a distributed protocol whose optimizations "reduce the volume of protocol traffic by one or two orders of magnitude" |
| 2013 | Abadi, McSherry, Murray, Rodeheffer ([FORTE](https://www.microsoft.com/en-us/research/publication/formal-analysis-of-a-distributed-algorithm-for-tracking-progress/)) | A specification in the temporal logic TLA "and ... a mechanically verified correctness proof of its main properties"; Naiad cites it as the protocol's safety proof |
| 2015 | Isard and Abadi, "Falkirk Wheel" ([arXiv](https://arxiv.org/pdf/1503.08877)) | Rollback recovery where each processor checkpoints at frontiers it chooses, instead of a global [[Distributed Snapshots|snapshot]] |
| 2016 | Murray et al., "Incremental, Iterative Data Processing with Timely Dataflow" ([CACM](https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf)) | The accessible write-up of the model |
| 2019 | Hoffmann et al., "Megaphone" ([PVLDB 12](https://arxiv.org/pdf/1812.01371)) | Live state migration planned "using the logical timestamps of the stream processor"; cut reconfiguration latency "by orders of magnitude" |
| 2021 | Brun, Decova, Lattuada, Traytel ([ITP](https://www21.in.tum.de/~traytel/papers/itp21-progress_tracking/index.html), [AFP entry](https://www.isa-afp.org/entries/Progress_Tracking.html)) | Timely's protocol modeled as "a combination of two independent transition systems" and its safety verified in Isabelle/HOL, with the program assumptions it relies on made explicit |
| 2022 | Lattuada and McSherry, "Timestamp tokens" ([arXiv](https://arxiv.org/pdf/2210.06113)) | Argues that capabilities beat both Naiad notifications and Flink-style watermarks as the operator-facing primitive |

The thread from Naiad runs through people and code: the Naiad model was reimplemented in Rust as [timely dataflow](https://github.com/TimelyDataflow/timely-dataflow), with differential dataflow on top ([[Incremental Datalog and Differential Dataflow]]), and Naiad co-author Frank McSherry is chief scientist at Materialize, which is built on both ([McSherry, 2026](https://materialize.com/blog/speeding-up-timely-dataflow/)).

## ***How It Works***
---
*First the single-machine counting rules, then a worked trace through a loop, then how many workers keep their counts in sync without a coordinator, and finally how operators and databases consume the result.*

### Counting Outstanding Work on One Machine

Naiad's vertices interact with the system through four calls, and each one adjusts an occurrence count ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)):

| Call | What it means | Count change |
|---|---|---|
| `SendBy(e, m, t)` | Send message $m$ on edge $e$ at time $t$ | $+1$ at $(t, e)$ |
| `OnRecv(e, m, t)` | The system delivers that message | $-1$ at $(t, e)$ |
| `NotifyAt(t)` | Vertex $v$ asks to be told when $t$ is complete | $+1$ at $(t, v)$ |
| `OnNotify(t)` | The system delivers the notification | $-1$ at $(t, v)$ |

A vertex may only send at times at or after the time it is currently handling, so timestamps never go backward along a path. That one-way property is what makes the frontier a safe lower bound: when the occurrence count at a pointstamp reaches zero, the precursor counts of the pointstamps it could-result-in drop, and some of them may enter the frontier.

If you know [[Distributed Snapshots]], this is a cousin of counting-based termination detection: a timestamp is "terminated" at a location when the in-flight messages and pending work that could reach it all reach zero. Progress tracking runs that test continuously, for every timestamp and location at once.

### Worked Example: A Loop With Two Epochs

The graph: input $A$ feeds a loop with body $B$ and feedback vertex $F$; $B$ also sends results out through egress to $C$, which sums each epoch and needs a notification per epoch.

```mermaid
flowchart LR
    A[A: input] -->|ingress, appends counter| B[B: loop body]
    B --> F[F: feedback, counter +1]
    F --> B
    B -->|egress, drops counter| C[C: per-epoch sum]
```

State at some moment (counts are occurrence counts; times inside the loop are $(e, \langle c \rangle)$):

| Pointstamp | Count | What it is |
|---|---|---|
| $((1, \langle 2 \rangle), B \to F)$ | 1 | An epoch-1 message heading into its third iteration |
| $((2, \langle 0 \rangle), \text{into } B)$ | 1 | The first epoch-2 message, just entered the loop |
| $((1), C)$ | 1 | $C$'s request: tell me when epoch 1 is complete |
| $((2), C)$ | 1 | Same for epoch 2 |

Precursor counts, worked out with could-result-in:

1. **$(1, \langle 2 \rangle)$ on $B \to F$.** Nothing active precedes it. Precursors 0: **in the frontier**.
2. **$(2, \langle 0 \rangle)$ into $B$.** Could the epoch-1 message reach it? Through $F$ it becomes $(1, \langle 3 \rangle)$ at $B$, and $(1, \langle 3 \rangle) \le (2, \langle 0 \rangle)$ is false (the counter 3 is not lexicographically $\le$ 0). Precursors 0: **in the frontier**. Epoch 2 can start iterating while epoch 1 is still looping.
3. **$C$'s notification at $(1)$.** The epoch-1 message can leave through egress as $(1)$ at $C$, and $(1) \le (1)$. Precursors at least 1: **blocked**.
4. **$C$'s notification at $(2)$.** Both loop messages can reach $C$ as $(1)$ and $(2)$, both $\le (2)$. **Blocked**.

Now $B$ processes the epoch-1 message and finds nothing left to do for epoch 1 (no message to $F$). The count at $((1, \langle 2 \rangle), B \to F)$ goes from 1 to 0 after delivery and no new epoch-1 pointstamp appears. $C$'s $(1)$ notification loses its last precursor and enters the frontier, so `OnNotify(1)` fires and $C$ emits epoch 1's sum. $C$'s $(2)$ stays blocked by the epoch-2 message. Outside the loop, epochs complete in order; inside, they overlap.

### The Distributed Progress Protocol

With many workers, no one machine sees every event. Naiad's answer ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)):

1. Each worker keeps a *local* copy of occurrence counts, precursor counts and frontier.
2. A worker doesn't apply its own count changes directly. It broadcasts progress updates $(p, \delta)$ to every worker, itself included.
3. A worker that receives $(p, \delta)$ adds $\delta$ to its local count for $p$ and recomputes its local frontier.
4. "The broadcasts from a given worker to another must be delivered in FIFO order."

The guarantee: "no local frontier ever moves ahead of the global frontier". So a worker that sees $p$ in its local frontier may deliver the notification without asking anyone.

Why FIFO and update order matter, as a two-worker trace. Worker $W_1$ receives a message at $(5, X)$ and, in handling it, sends a message at $(5, Y)$. It must report $(5, Y): +1$ and $(5, X): -1$.

| Order $W_2$ sees | $W_2$'s count for time 5 after first update | Safe? |
|---|---|---|
| $+1$ at $Y$, then $-1$ at $X$ | 2, then 1 | Yes: never zero while work at time 5 exists |
| $-1$ at $X$ alone (the $+1$ delayed or reordered) | 0 | **No**: $W_2$ thinks time 5 is finished while a message at time 5 is in flight |

Naiad's accumulation step sends "positive values ... before negative ones", and FIFO channels keep that order per sender ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)). Any worker's view is then the true state minus some updates still in transit, and the missing updates can only *lower* counts that the true state still has, never invent zeros. The full argument is the subject of the TLA proof ([Abadi et al., 2013](https://www.microsoft.com/en-us/research/publication/formal-analysis-of-a-distributed-algorithm-for-tracking-progress/)) and its Isabelle/HOL successor, which verified "the safety of the two components and of the combined protocol" ([Brun et al., 2021](https://www21.in.tum.de/~traytel/papers/itp21-progress_tracking/index.html)). See [[Formal Methods in Practice]] for how such proofs fit into systems work.

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant W2 as Worker 2
    Note over W1: handles msg at (5,X), sends msg at (5,Y)
    W1->>W1: buffer (5,Y)+1, (5,X)-1
    W1->>W2: (5,Y) +1
    W1->>W2: (5,X) -1
    Note over W2: count at time 5 never hits 0 early
    Note over W2: later, (5,Y) -1 arrives, count 0, notify(5) safe
```

### Making It Cheap: Projection and Accumulation

Broadcasting every count change to every worker would swamp the network. Naiad cut it down three ways ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)):

- **Projected pointstamps.** Counts are kept per *stage* and *connector* (the logical operator and edge) rather than per physical vertex and edge. Less state and fewer updates, at some cost in concurrency, since one slow worker's vertex holds back the whole stage.
- **Accumulation.** Updates for the same pointstamp are summed in a local buffer, so a $+1$ and $-1$ for the same pointstamp cancel and are never sent. The buffer is flushed when a buffered pointstamp could otherwise let a frontier move unsafely.
- **Hierarchical accumulation.** By default updates accumulate per process and at a cluster-level accumulator that broadcasts the net effect, sending optimistic UDP packets before retransmitting over TCP.

Results: on a weakly connected components job over 300 million edges, these "reduce the volume of protocol traffic by one or two orders of magnitude", with little running-time difference from global accumulation. In a notification-only loop, "the median time per iteration remains small at 753 µs for 64 computers (512 workers)", with a tail the authors blame on micro-stragglers.

### From Notifications to Capabilities

Naiad's `NotifyAt`/`OnNotify` pair has the *system* decide when to call the operator. Timely dataflow inverts that: operators hold **capabilities**, which the timestamp tokens paper describes as "an in-memory object that can be held by an operator" granting the right to send data at a given time and location ([Lattuada and McSherry, 2022](https://arxiv.org/pdf/2210.06113)).

The rules, from the timely API ([Capability docs](https://dev.materialize.com/api/rust/timely/dataflow/operators/struct.Capability.html)):

- A capability is "the capability to send data with a certain timestamp on a dataflow edge". The system creates them; operators "should eventually" drop them.
- `delayed(new_time)` makes a new capability at a time *greater or equal* to the old one, and `downgrade` moves one forward. Both panic if asked to go backward, which is how the API enforces "timestamps never decrease".
- "Failure to drop a capability (for whatever reason) will cause timely dataflow's progress tracking to stall."

An operator learns it can finish a time by checking its input frontiers. The book's example stashes a capability per time and sends once "neither input can produce data at that time" ([timely book, ch. 2.4](https://timelydataflow.github.io/timely-dataflow/chapter_2/chapter_2_4.html)):

```rust
if frontiers.iter().all(|f| !f.less_equal(time.time())) {
    // emit results for `time`, then drop the stashed capability
}
```

and it drops the stash entry promptly, because "holding a capability holds back the frontier for everyone downstream". Live capabilities are themselves pointstamps in the progress protocol: the frontier downstream is computed from messages in flight *plus* capabilities held.

Why the change. The timestamp tokens paper compares three primitives on the same engine ([Lattuada and McSherry, 2022](https://arxiv.org/pdf/2210.06113)):

| Primitive | Who drives progress | Measured behavior |
|---|---|---|
| Notifications (Naiad) | System calls the operator per time | Fail at fine time granularity: "unable to handle a timestamp granularity below" $2^{13}$ ns; NEXMark Q4 at 4M tuples/s on 4 workers did not finish |
| Watermarks with cross-worker exchange (Flink style) | In-band messages | Latency "degrades linearly with the number of operators in the sequence"; Q4 p50 0.25 ms, max 1.25 ms |
| Timestamp tokens (timely) | Operators hold and drop tokens; system aggregates | Any granularity; Q4 p50 0.62 ms, max 1.9 ms; Q7 p50 0.06 ms; "timestamp tokens do not negatively affect scaling" |

The paper is candid that tokens cost latency against watermarks on simple pipelines (about 2x maximum latency at coarse granularity in its word count) and carry an "ergonomic cost", mitigated by Rust's type system requiring operators to retain tokens explicitly. What they buy is generality: arbitrary partial orders, loops, and operators that can hold back exactly the times they still owe.

### Frontiers as a Database Interface: Materialize

Materialize turns the frontier into a user-visible contract. In McSherry's framing, data are "continually evolving, explicitly timestamped histories", and "independent components coordinate only indirectly, through the availability of virtual times in explicit histories" ([McSherry, 2022](https://materialize.com/blog/virtual-time-consistency-scalability/)). Every collection has two frontiers:

| Frontier | Catalog definition ([`mz_frontiers`](https://materialize.com/docs/markdown-docs/reference/system-catalog/mz_internal/index.md)) | Moves when |
|---|---|---|
| `read_frontier` (often called *since*) | "The earliest timestamp at which the output is still readable" | History is compacted |
| `write_frontier` (often called *upper*) | "The next timestamp at which the output may change" | The producing dataflow's frontier advances |

A query or dataflow picks a timestamp (its **as-of**) that every input can serve. Materialize's own source states the rules: "A collection's as-of _must_ be >= the read frontier of each of its (transitive) storage" inputs, and "_must_ be < the write frontier of the storage collection it exports to" ([as_of_selection.rs](https://dev.materialize.com/api/rust/src/mz_compute_client/as_of_selection.rs.html)).

$$
\max_{i \in \text{inputs}} \text{since}_i \;\le\; t_{\text{as\_of}}
$$

*In words: you can't read a time that any input has already compacted away.* For a fresh answer the query also waits until $t_{\text{as\_of}}$ is below every input's write frontier, which is the point where the frontier says the result at that time is final. Worked example: a view joins `orders` (since 100, upper 250) and `payments` (since 180, upper 240). Valid as-of times start at 180; a query at 239 can answer immediately, one at 245 waits until `payments` reaches upper 246.

Clients see frontiers too. `SUBSCRIBE ... WITH (PROGRESS)` interleaves progress rows whose `mz_timestamp` means the data before it is complete; the durable-subscription pattern buffers until a progress row, processes, persists that timestamp in the same transaction, and on restart resumes `AS OF <last_progress_mz_timestamp - 1>` ([Materialize docs](https://materialize.com/docs/serve-results/durable-subscriptions/)). `RETAIN HISTORY` holds the read frontier back by a guaranteed minimum window (in private preview), and `mz_materialization_lag` reports "the difference between the input frontiers and the output frontier", that is, how stale a view is. [[Materialized Views and Derived Data]] covers the view side; [[Consistency Models]] explains why choosing one timestamp for every input gives a consistent read.

### Other Uses of Frontiers

Once a system knows exactly which times are settled, several hard problems become timestamp arithmetic:

- **Compaction.** Differential dataflow may merge history up to a time once no update at or before it can arrive ([[Incremental Datalog and Differential Dataflow]]); Materialize's read frontier is the user-facing form.
- **Rollback recovery.** Falkirk Wheel lets each processor checkpoint at frontiers it chooses and restore to a *downward-closed* frontier after a failure, so non-failed work for some times can be kept while other times are redone; in Chandy-Lamport, by contrast, "all processes, even non-failed ones, must roll back" ([Isard and Abadi, 2015](https://arxiv.org/pdf/1503.08877)). See [[Distributed Snapshots]] and [[Checkpointing]].
- **Live reconfiguration.** Megaphone moves keyed state between workers at a chosen timestamp, coordinated through frontiers with no global pause, and reports latency during migration lower "by orders of magnitude" than all-at-once moves ([Hoffmann et al., 2019](https://arxiv.org/pdf/1812.01371)). Related to [[Partitioning]].
- **Exported completeness.** CockroachDB changefeed resolved timestamps are a frontier handed to consumers ([[Change Data Capture]]).

## ***Where It Is Now***
---
*As of December 2026, frontier-based progress tracking runs in production inside Materialize and Pathway, and timely dataflow is actively tuned; watermark-based engines remain the majority, and the gap between the two models is about loops and partial orders, not about correctness on simple pipelines.*

- **Timely and differential dataflow keep moving.** Timely published nine versions in 2026, from 0.26.0 (3 Feb) through 0.28.0 (25 Mar), 0.29.0 (13 Apr), 0.30.0 (29 May), 0.31.0 (14 Jul) and 0.32.0 (5 Nov); differential dataflow 0.26.1 followed on 22 Nov 2026 ([crates.io](https://crates.io/crates/timely)). The 0.31.0 notes record removing the last `BTreeMap` and `HashMap` from progress tracking and dropping clones from `Capability::drop`, notificator delivery and progress broadcast receipt ([release notes](https://github.com/TimelyDataflow/timely-dataflow/releases)).
- **A third option for operators (March 2026).** Operators used to choose between "never" and "always" being scheduled when time advances; a new option schedules them only "if I hold a capability". On a benchmark of 1,000 dataflows of about 1,000 operators each on one worker, a step went from about 350 ms to "about ~4ms per iteration" ([McSherry, 20 Mar 2026](https://materialize.com/blog/speeding-up-timely-dataflow/)). The lesson: at a million operators, progress tracking's *scheduling* overhead, not its messages, dominated.
- **Materialize.** Frontiers are first-class catalog data (`mz_frontiers`, `mz_materialization_lag`, hydration status), and the docs' caveat is that "we do not make any guarantees about the freshness of these numbers" ([Materialize docs](https://materialize.com/docs/markdown-docs/reference/system-catalog/mz_internal/index.md)).
- **Pathway.** Its README describes "a scalable Rust engine based on Differential Dataflow" ([Pathway repo](https://github.com/pathwaycom/pathway)), so it inherits timely's frontiers underneath; a repository walkthrough describes its engine as built on both Timely and Differential Dataflow ([DeepWiki](https://deepwiki.com/pathwaycom/pathway/2.1-dataflow-engine)).
- **The watermark camp's own reckoning.** The 2026 Dataflow Model retrospective lists cycles among what it missed and moves toward declared freshness contracts rather than a richer watermark language ([Akidau et al., 2026](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf)); see [[Watermarks and Late Data#Where It Is Now|Watermarks: Where It Is Now]].

## ***Trade-offs & Open Problems***
---
*Frontiers are exact inside the system, but exactness costs broadcast traffic, makes every operator responsible for releasing what it holds, and still depends on how sources assign timestamps at the edge.*

| Trade-off | Detail |
|---|---|
| Broadcast cost | Every worker learns every net count change. Accumulation and projection cut traffic "by one or two orders of magnitude", but the protocol is still all-to-all ([Murray et al., 2013](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf)) |
| Stragglers | One slow worker's outstanding work holds the frontier for everyone; Naiad's 64-machine loop shows a tail from "micro-stragglers" |
| Operator discipline | A capability kept by mistake stalls the whole downstream graph ("will cause ... progress tracking to stall") |
| Latency vs generality | Tokens trail watermarks slightly on simple pipelines (about 2x max latency in one microbenchmark) in exchange for loops and partial orders ([Lattuada and McSherry, 2022](https://arxiv.org/pdf/2210.06113)) |
| Granularity | Per-time callbacks break at fine timestamp granularity; tokens don't, but very fine timestamps still mean more distinct pointstamps to track |
| Edge of the system | The frontier is only as good as the timestamps sources assign. A Kafka source still has to decide when an input time is closed, which is the same problem as a [[Watermarks and Late Data|watermark]] |
| History vs memory | Holding a read frontier back (for time travel or durable subscriptions) keeps uncompacted history in memory or storage |

Open problems:

- **Fault tolerance of the counts themselves.** Naiad's protocol assumes reliable FIFO delivery among live workers; recovery re-derives frontiers from checkpoints, and Falkirk Wheel shows how much bookkeeping exact rollback at frontiers needs.
- **Scale of the graph, not the cluster.** The 2026 scheduling fix shows that a million operators on one worker is a real workload; how far progress tracking scales with graph size, not machine count, is still being engineered.
- **A shared vocabulary.** Watermarks, resolved timestamps, `since`/`upper`, epochs and frontiers name overlapping ideas across systems ([[Streams as Lakehouse Tables]] and [[Shared Logs]] add their own). There is no standard way to pass a frontier between engines.

## ***Resources***
---
*Start with the Naiad paper's section 2 and 3 for the model and protocol, then the timely book for the operator view, then Materialize's docs for the database view.*

- [Naiad: A Timely Dataflow System](https://www.cs.princeton.edu/courses/archive/fall22/cos418/papers/naiad.pdf): Murray et al., SOSP 2013. Pointstamps, could-result-in, the distributed protocol and its optimizations.
- [Incremental, Iterative Data Processing with Timely Dataflow](https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf): Murray et al., CACM 2016.
- [Formal Analysis of a Distributed Algorithm for Tracking Progress](https://www.microsoft.com/en-us/research/publication/formal-analysis-of-a-distributed-algorithm-for-tracking-progress/): Abadi, McSherry, Murray, Rodeheffer, FORTE 2013.
- [Verified Progress Tracking for Timely Dataflow](https://www21.in.tum.de/~traytel/papers/itp21-progress_tracking/index.html): Brun, Decova, Lattuada, Traytel, ITP 2021; [AFP formalization](https://www.isa-afp.org/entries/Progress_Tracking.html).
- [Timestamp tokens: a better coordination primitive for data-processing systems](https://arxiv.org/pdf/2210.06113): Lattuada and McSherry, 2022.
- [Falkirk Wheel: Rollback Recovery for Dataflow Systems](https://arxiv.org/pdf/1503.08877): Isard and Abadi.
- [Megaphone](https://arxiv.org/pdf/1812.01371): Hoffmann et al., PVLDB 2019.
- [Timely dataflow book: Core Concepts](https://timelydataflow.github.io/timely-dataflow/chapter_1/chapter_1.html) and [capabilities and frontiers](https://timelydataflow.github.io/timely-dataflow/chapter_2/chapter_2_4.html).
- [timely `Capability` API](https://dev.materialize.com/api/rust/timely/dataflow/operators/struct.Capability.html) and [reachability tracker source](https://docs.rs/crate/timely/0.29.0/source/src/progress/reachability.rs).
- [Timely dataflow releases](https://github.com/TimelyDataflow/timely-dataflow/releases).
- [Speeding up Timely Dataflow by 100x](https://materialize.com/blog/speeding-up-timely-dataflow/): McSherry, March 2026.
- [Virtual Time for Scalable Performance](https://materialize.com/blog/virtual-time-consistency-scalability/): McSherry, June 2022.
- [Materialize `mz_internal` catalog](https://materialize.com/docs/markdown-docs/reference/system-catalog/mz_internal/index.md), [durable subscriptions](https://materialize.com/docs/serve-results/durable-subscriptions/) and [as-of selection source](https://dev.materialize.com/api/rust/src/mz_compute_client/as_of_selection.rs.html).
- [The Dataflow Model, a retrospective](https://www.vldb.org/pvldb/vol19/p4953-fernandez-moctezuma.pdf): Akidau et al., PVLDB 19, 2026.

## ***Related Notes***
---
*Progress tracking is the exact, derived cousin of watermarks; these notes cover the event-time view, the snapshot and recovery view, and the systems built on frontiers.*

- [[Watermarks and Late Data]] — The asserted, event-time counterpart; punctuations, heartbeats and frontiers compared.
- [[Distributed Snapshots]] — Consistent cuts, termination detection and barrier snapshots; Falkirk Wheel's alternative.
- [[Incremental Datalog and Differential Dataflow]] — Why differential dataflow needs partially ordered time, and how frontiers allow compaction (Compilers).
- [[Stream Processing]] — The engines, most of which use watermarks rather than frontiers.
- [[Materialized Views and Derived Data]] — Materialize and other incremental view engines that expose freshness.
- [[Change Data Capture]] — Resolved timestamps, a frontier exported by a database.
- [[Checkpointing]] — Recovery costs; where frontier-chosen checkpoints fit.
- [[Time and Clocks]] — Logical time and happens-before, the ancestors of pointstamps.
- [[Consistency Models]] — Why reading every input at one as-of time gives a consistent answer.
- [[Formal Methods in Practice]] — TLA and Isabelle proofs like the ones for this protocol.
- [[Partitioning]] — Megaphone's live state migration between workers.
- [[Streaming State Stores]] — Shared arrangements compacted by frontier, and state migration approaches from Megaphone to Koala.
