---
tags:
  - distributed-systems
  - databases
  - event-sourcing
  - cqrs
  - schema-evolution
  - event-driven
aliases:
  - Event Sourcing
  - CQRS
  - Command Query Responsibility Segregation
status: complete
sources:
  - https://martinfowler.com/eaaDev/EventSourcing.html
  - https://martinfowler.com/bliki/CQRS.html
  - https://issuu.com/tszeven/docs/cqrs02
  - https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing
  - https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs
  - https://microservices.io/patterns/data/event-sourcing.html
  - https://api.crossref.org/works/10.1109%2FSANER.2017.7884621
  - https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf
  - https://leanpub.com/esversioning/read
  - https://leanpub.com/read/esversioning/leanpub-auto-weak-schema
  - https://leanpub.com/read/esversioning/leanpub-auto-general-versioning-concerns
  - https://docs.axoniq.io/axon-framework-reference/5.3/events/event-versioning/
  - https://www.axoniq.io/concepts/dynamic-consistency-boundary
  - https://dcb.events/
  - https://docs.kurrent.io/server/v26.1/quick-start/whatsnew
  - https://kurrent.io/releases/kurrentdb/25-1
  - https://martendb.io/events/projections/async-daemon
  - https://queue.acm.org/detail.cfm?id=2884038
  - https://kurrent.io/press/event-store-changes-name-to-kurrent-raises-12m-to-unify-streams-and-databases
  - https://zenodo.org/records/21157057
  - https://learn.microsoft.com/en-us/dotnet/orleans/grains/event-sourcing
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#State as a Fold Over Events|State as a Fold Over Events]]
    - [[#Commands, Events and Aggregates|Commands, Events and Aggregates]]
    - [[#CQRS: Separate Write and Read Models|CQRS: Separate Write and Read Models]]
    - [[#Optimistic Concurrency on a Stream|Optimistic Concurrency on a Stream]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Event Store|The Event Store]]
    - [[#Appending a Command, Step by Step|Appending a Command, Step by Step]]
    - [[#Projections and Read Models|Projections and Read Models]]
    - [[#Snapshots|Snapshots]]
    - [[#Event Schema Evolution and Upcasting|Event Schema Evolution and Upcasting]]
    - [[#Replay and Side Effects|Replay and Side Effects]]
    - [[#Consistency Across Streams: Sagas and Dynamic Consistency Boundaries|Consistency Across Streams: Sagas and Dynamic Consistency Boundaries]]
    - [[#Deleting Data From an Immutable Log|Deleting Data From an Immutable Log]]
    - [[#Event Sourcing vs CDC vs Outbox|Event Sourcing vs CDC vs Outbox]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Event sourcing stores every change as an immutable event and derives current state by replaying them; CQRS splits the model that accepts writes from the models that serve reads. Together they buy a full audit history and freedom to build any read view later, and they pay for it in schema evolution, eventual consistency and replay hazards.*

- **The log is the database.** "All changes to application state are stored as a sequence of events", so state can be thrown away and rebuilt, and asked for "at any point in time" ([Fowler, 2005](https://martinfowler.com/eaaDev/EventSourcing.html)). Tables become disposable projections of the log, which is the [[Logs and Streaming|table/log duality]] read from the log side.
- **CQRS is a separate, smaller idea.** It means using one model to change data and another to read it ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)). It is often paired with event sourcing, because events are a natural feed for read models, but either works without the other.
- **Writes are guarded per stream.** An append says "I expect this stream to be at version N". If someone else appended first, it fails and the command retries. That is optimistic concurrency, and it is why each consistency boundary (an aggregate, usually) gets its own stream.
- **Reads are eventually consistent.** Projections lag the log. The UI must handle "I just saved and can't see it yet", the same read-your-writes problem as in [[Replication]] and [[Caching and Invalidation]].
- **The hard parts arrive after launch.** You can't edit old events, so changing an event's shape needs upcasting or a copy-and-transform migration. Replaying must not resend emails or charge cards again. Deleting personal data from an immutable log needs a plan up front.

## ***The Problem***
---
*An ordinary table keeps only the latest value of each row, so the reasons, order and history of changes are lost unless someone logs them separately. And one table schema has to serve both the writer's rules and every reader's query, which pulls the design in opposite directions.*

Two separate problems lead here:

1. **Lost history.** A bank account table that says "balance = 120" can't say how it got there. Audit logs bolted on beside the table drift from it, because nothing forces them to agree. Accounting solved this centuries ago by never erasing: entries are appended, and corrections are new entries. Pat Helland's "Immutability Changes Everything" makes the same case for computing: "Accountants don't use erasers; otherwise they may go to jail", and "The truth is the log. The database is a cache of a subset of the log" ([Helland, ACM Queue 2015, first printed in CIDR 2015](https://queue.acm.org/detail.cfm?id=2884038)).
2. **One model, two jobs.** The write side needs invariants: "don't ship an order that isn't paid", "don't overdraw". Read sides want denormalized shapes: an order list per customer, a search index, a monthly revenue report. Forcing both through one normalized schema makes the writes complex and the reads slow. CQRS lets each side have its own model ([Microsoft, CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)).

In a distributed system there is a third pull. Other services want to react to what happened. If events are the source of truth, publishing them is no longer a second write that can disagree with the first, which is the dual-write problem the [[Change Data Capture|outbox]] exists to solve.

## ***Foundations***
---
*Four ideas carry the topic: state is a left fold over events; commands are requests that may be refused while events are facts; reads and writes can use different models; and concurrent writers are kept apart by checking the stream's version on append.*

### State as a Fold Over Events

*Current state is what you get by applying every event in order to an empty starting state. Everything else in event sourcing follows from this one equation.*

$$
S_n = \text{apply}(\ldots\text{apply}(\text{apply}(S_0, e_1), e_2)\ldots, e_n) = \text{foldl}(\text{apply}, S_0, [e_1, \ldots, e_n])
$$

**In plain English:** start from nothing ($S_0$), apply the first event, then the second, and so on; the result is the state now. `apply` must be a pure function of the old state and the event, with no clock reads, no random numbers and no calls to other services, or replays will give different answers.

**Worked example.** A bank account stream `account-42`:

| Version | Event | State after |
|---|---|---|
| 0 | (none) | not opened |
| 1 | `AccountOpened {owner: "Ana"}` | open, balance 0 |
| 2 | `MoneyDeposited {amount: 200}` | balance 200 |
| 3 | `MoneyWithdrawn {amount: 50}` | balance 150 |
| 4 | `MoneyWithdrawn {amount: 30}` | balance 120 |

The table says only "120". The stream also answers "what was the balance after version 2?" (200), "when did it drop below 150?" and "replay this account with a fixed fee rule". These are Fowler's complete rebuild, temporal query and event replay ([Fowler, 2005](https://martinfowler.com/eaaDev/EventSourcing.html)).

### Commands, Events and Aggregates

*A command asks for a change and can be refused; an event records a change that already happened and can't be. The aggregate is the unit that checks commands against its own history.*

| | Command | Event |
|---|---|---|
| Tense | Imperative: `WithdrawMoney` | Past: `MoneyWithdrawn` |
| Can be refused? | Yes, if it breaks a rule | No, it's a fact |
| Stored? | Usually not | Yes, forever |
| Who handles it | One aggregate | Any number of projections and subscribers |

The **aggregate** comes from domain-driven design: a cluster of objects treated as one unit for changes, with one root that enforces its invariants. In event sourcing, each aggregate instance is usually one stream. To handle a command, load the stream, fold it into state, check the rule, and append new events. "Don't overdraw" can be checked against the stream's own history without locking anything else.

### CQRS: Separate Write and Read Models

*Command Query Responsibility Segregation splits the code and storage that change data from the code and storage that read it. It grew out of Bertrand Meyer's rule that a method should either change state or return data, never both.*

Meyer's command-query separation (CQS) applies to methods (that attribution is general knowledge; Fowler's article links CQRS to CQS's vocabulary without naming him). Greg Young applied the idea to whole architectures around 2010, in what he called CQRS ([Young, CQRS Documents](https://issuu.com/tszeven/docs/cqrs02)). Fowler, who first heard the pattern from Young, puts the core in one line: you "can use a different model to update information than the model you use to read information". He also warns: "For some situations, this separation can be valuable, but beware that for most systems CQRS adds risky complexity" ([Fowler, Jul 2011](https://martinfowler.com/bliki/CQRS.html)).

```mermaid
flowchart LR
    C[Client] -- command --> H[Command handler]
    H -- load + fold --> ES[(Event store)]
    H -- append events, expected version --> ES
    ES -- subscription --> P1[Projection: order list]
    ES -- subscription --> P2[Projection: search index]
    ES -- subscription --> P3[Projection: revenue report]
    P1 --> R1[(Read DB)]
    P2 --> R2[(Search)]
    P3 --> R3[(Warehouse)]
    C -- query --> R1
```

The read side is a set of [[Materialized Views and Derived Data|materialized views]] kept up to date by consuming the log. Each can live in whatever store fits its queries, and each can be dropped and rebuilt by replaying from the start.

### Optimistic Concurrency on a Stream

*Two commands for the same aggregate must not both succeed on the same old state. The store makes the second one fail by checking the stream's version at append time.*

An append carries an expected version $v$. The store accepts it only if the stream's current version equals $v$:

$$
\text{append}(s, v, E) \text{ succeeds} \iff \text{version}(s) = v, \quad \text{then } \text{version}(s) \leftarrow v + |E|
$$

**In plain English:** "add these events only if nobody else has added anything since I read the stream at version $v$". It is compare-and-swap on the end of the stream.

**Worked example.** `account-42` is at version 4, balance 120. Two withdrawals of 100 arrive at the same moment on two servers:

1. Server A loads the stream (version 4, balance 120). 120 ≥ 100, so it prepares `MoneyWithdrawn {100}` with expected version 4.
2. Server B does the same: version 4, balance 120, prepares `MoneyWithdrawn {100}` with expected version 4.
3. A's append arrives first: version 4 = 4, accepted; stream is now version 5, balance 20.
4. B's append arrives: version 5 ≠ 4, rejected with a wrong-expected-version error.
5. B reloads (version 5, balance 20), finds 20 < 100, and refuses the command.

Without the check, both would succeed and the account would end at −80. The check works only inside one stream, which is why the stream boundary is a design decision: an invariant that spans two streams can't be enforced this way (see [[#Consistency Across Streams: Sagas and Dynamic Consistency Boundaries|below]]).

## ***How We Got Here***
---
*The idea is as old as double-entry bookkeeping and database logs. The software pattern was named in the mid-2000s, paired with CQRS around 2010, and given its own databases and frameworks in the decade after.*

```mermaid
timeline
    title Event sourcing and CQRS milestones
    1988 : Bertrand Meyer's command-query separation (CQS)
    2003 : Eric Evans' Domain-Driven Design defines aggregates
    2005 : Martin Fowler describes Event Sourcing
    2010 : Greg Young's CQRS Documents
    2011 : Fowler's CQRS article
    2012 : Microsoft patterns and practices CQRS Journey
    2015 : Helland's Immutability Changes Everything (CIDR)
    2017 : Overeem et al. on event store data conversion (SANER)
         : Young's Versioning in an Event Sourced System
    2021 : Empirical study of event-sourced systems in industry (JSS)
    2023 : Sara Pellegrini and Milan Savić conceive Dynamic Consistency Boundaries
    2024 : Event Store renames itself Kurrent (Dec 18); EventStoreDB becomes KurrentDB
    2025 : KurrentDB 25.1 (Oct 21) adds secondary indexes and multi-stream appends
         : Axon Framework 5 and Axon Server 2025.1 implement DCB
    2026 : KurrentDB 26.0 and 26.1 add user-defined indexes, a SQL API and parallel projections
```

The 1988, 2003, 2010 and 2012 dates are from general knowledge; the rest are from the sources in each section. AxonIQ's own page dates DCB's origin to 2023 in one place and 2024 in another ([AxonIQ](https://www.axoniq.io/concepts/dynamic-consistency-boundary)).

Three shifts stand out:

1. **From pattern to product.** Early systems stored events in a relational table with a unique `(stream_id, version)` index, which gives optimistic concurrency for free. Purpose-built stores (EventStoreDB, now KurrentDB; Axon Server) added subscriptions, projections and per-stream reads. PostgreSQL-backed libraries such as Marten kept the relational route.
2. **From "it's a log, use Kafka" to "it isn't just a log".** Kafka gives ordered, replayable topics, but no per-entity check of an expected version on append, and reading one entity's history means scanning a partition. Most practitioners keep the event store separate and publish to Kafka for integration ([[Logs and Streaming]]).
3. **From aggregates as fixed boundaries to dynamic ones.** Fixed aggregate streams make cross-entity rules awkward. Dynamic Consistency Boundaries, introduced by Sara Pellegrini's "Killing the Aggregate", let one append be guarded by a query over events tagged with several entities ([dcb.events](https://dcb.events/)).

## ***How It Works***
---
*An event store appends and reads streams with version checks; projections tail it to build read models; snapshots cut load time; upcasters let old events be read in new shapes; and care at the edges keeps replays from repeating side effects.*

### The Event Store

*An event store is an append-only log with three essential operations: append to a stream with an expected version, read a stream from a version, and subscribe to everything from a global position.*

| Operation | Purpose | Typical implementation |
|---|---|---|
| `append(stream, expectedVersion, events)` | Write new facts atomically, with the concurrency check | Unique index on `(stream_id, version)` in SQL; native check in KurrentDB |
| `read(stream, fromVersion)` | Rebuild one aggregate | Index scan by stream |
| `subscribe(fromGlobalPosition)` | Feed projections and integrations, in order | Global sequence or commit position; catch-up then live |

**The global order trap.** Projections read "all events after position P". In a SQL store with an auto-increment `global_position`, a transaction that got position 101 can commit *after* one that got 102. A reader that saw 102 and moved its checkpoint past 101 skips that event forever. This is the same problem as cursor pagination over IDs that are not commit order (see [[Global ID Generation]]). Stores avoid it by assigning positions at commit (a single log writer, as in KurrentDB), or by making readers stop at gaps. Marten's async daemon does the latter on PostgreSQL ([Marten async daemon](https://martendb.io/events/projections/async-daemon)):

- Its **high water mark** is "the point below which the daemon knows every event is committed and safely ordered", and it "advances contiguously, so it stops under any hole in the event sequence".
- Most holes fill within milliseconds. But rolled-back saves and optimistic-concurrency losers "burn" sequence numbers forever, because PostgreSQL sequences are not transactional.
- So before skipping a hole that has stayed open for `StaleSequenceThreshold` (default 3 s), the daemon checks whether any live transaction could still fill it. "While the answer is yes, the mark holds."
- Events that commit into a skipped range anyway are logged, and single-stream projections are rebuilt. Other projections are not repaired automatically.

**Worked example.** Transactions T1 and T2 take positions 101 and 102. T2 commits first; T1 is still running. The daemon sees 100 and 102 but not 101, so its mark stays at 100 and no projection advances past it. If T1 commits, the mark moves to 102. If T1 rolls back, 101 never fills; once no live transaction could hold it, the daemon records the skip and moves to 102. A naive reader that jumped to 102 would have lost T1's event in the commit case.

### Appending a Command, Step by Step

*The write path is load, fold, decide, append. The version check at the end is what makes it safe without locks.*

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Command handler
    participant ES as Event store
    participant P as Projection
    C->>H: WithdrawMoney(account-42, 30)
    H->>ES: read(account-42, from 0)
    ES-->>H: events v1..v3
    H->>H: fold: balance 150; 150 >= 30, OK
    H->>ES: append(account-42, expected 3, [MoneyWithdrawn 30])
    ES-->>H: ok, now v4 (global pos 9001)
    H-->>C: accepted
    ES-->>P: event at 9001
    P->>P: update read model, checkpoint 9001
    Note over C,P: A query right after "accepted" may still see 150 until the projection catches up
```

Client-supplied command IDs, stored in event metadata, make retries safe: if the append succeeded but the reply was lost, the retried command finds its own ID in the stream and returns success instead of withdrawing twice ([[Reliability Patterns]]).

### Projections and Read Models

*A projection is a function from events to a read model, run continuously with a checkpoint. It can be inline (same transaction as the append) or asynchronous (tails the log), and either way it can be rebuilt from scratch.*

| Style | Consistency | Cost |
|---|---|---|
| **Inline** | Read model updated in the same transaction as the append; read-your-writes holds | Slows every write; ties read store to the event store's database |
| **Async** | Lags by milliseconds to seconds; needs a checkpoint and idempotent handlers | Write path stays fast; read models can live anywhere |
| **Live (on demand)** | Fold the stream at query time | Fine for one aggregate, too slow for lists or reports |

Rules that keep async projections correct:

- **Store the checkpoint with the read model**, in the same transaction where possible, so a crash can't leave one ahead of the other. Otherwise handlers must be idempotent, keyed by event ID or stream version, because events will be seen twice ([[Change Data Capture]] has the same at-least-once rule).
- **Rebuild instead of migrate.** To change a read model's shape, build a new one beside the old by replaying from position 0, then switch reads. That is blue-green for read models. A full rebuild of a large store can take hours, which is a real operational cost.
- **Handle the lag in the UI.** Return the new version to the client and let queries wait until the projection's checkpoint passes it, or update the UI optimistically.

### Snapshots

*A snapshot saves an aggregate's folded state at some version, so loading it means reading the snapshot plus only the events after it. It is a cache: losing it costs time, not data.*

$$
S_n = \text{foldl}(\text{apply}, S_k, [e_{k+1}, \ldots, e_n]) \quad \text{where } S_k \text{ is a snapshot taken at version } k
$$

**In plain English:** start from the saved state at version $k$ instead of from nothing, then apply just the newer events. With a snapshot every 100 events, an aggregate with 10,050 events loads 1 snapshot and 50 events instead of 10,050 events. Microsoft's guidance says the same: snapshot "every *N* events", and "Snapshots are an optimization, not a replacement for the eventstream" ([Microsoft, Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)).

Snapshots have their own versioning problem. When the aggregate's code changes shape, old snapshots no longer fit. Because snapshots are only caches, the usual answer is to drop them and let them be rebuilt. A common practitioner view (not from the sources above) is that a stream that needs snapshots is a sign the aggregate lives too long. The "closing the books" pattern ends a stream (an accounting period, a shift) and starts a fresh one carrying forward a summary.

### Event Schema Evolution and Upcasting

*Events are stored forever but the code that reads them changes every week. Every event-sourced system needs a strategy for reading old shapes, and the choices trade runtime cost against rewriting history.*

Overeem, Spoor and Jansen first catalogued the techniques in "The Dark Side of Event Sourcing: Managing Data Conversion" ([SANER 2017](https://api.crossref.org/works/10.1109%2FSANER.2017.7884621)). Their 2021 industry study gives this list, with these definitions ([Overeem et al., JSS 2021](https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf)):

| Technique | How (paper's wording where quoted) | Cost |
|---|---|---|
| **Versioned events** | Code handles `OrderPlaced_v1` and `OrderPlaced_v2` side by side | Every consumer carries every version forever |
| **Weak schema** | "events are described in a minimalistic manner"; readers tolerate missing and extra fields | Only works for additive changes; renames break it |
| **Upcasting** | Streams are transformed to the latest schema "by a new function: the upcast function", as they are read | Runtime cost on every read; chains of upcasters grow |
| **In-place transformation** | "updates events to resemble the new schema, and thus forces ESSs to forgo of immutability" | Rewrites history on a live store |
| **Copy-and-transform** | "existing streams are processed and new streams are created from transformed events" | Safest for large changes; needs time and space for a full copy |

The 2017 paper also discussed **lazy transformation** (upcast on read, write the new form back), but "The technique lazy transformations was not mentioned by any of the engineers" in the 2021 study.

Greg Young's book gives the weak-schema mapping rules: fields present in both the JSON and the type take the JSON value, fields only in the JSON are ignored, and fields only on the type get a default ([Young, weak schema chapter](https://leanpub.com/read/esversioning/leanpub-auto-weak-schema)). On meaning changes he is blunt: "semantic meaning cannot change between versions of software". A sensor that switches from Celsius to Fahrenheit in the same field can't be detected by consumers, and the escalation is a copy-replace of the store ([Young, general versioning concerns](https://leanpub.com/read/esversioning/leanpub-auto-general-versioning-concerns)).

Frameworks are moving from hand-written upcasters to declarative conversion. Axon Framework 5 converts a stored payload "to the handler's expected type" at handling time and offers "event transformation, the declarative successor to the Axon Framework 4 upcaster" ([Axon 5.3 docs](https://docs.axoniq.io/axon-framework-reference/5.3/events/event-versioning/)).

**Worked example.** `CustomerRegistered_v1 {name: "Ana Silva"}` must become `v2 {firstName, lastName}`. An upcaster splits `name` on the first space when it reads a v1 event: "Ana Silva" becomes `{firstName: "Ana", lastName: "Silva"}`. A name with no space gets an empty last name. That is a lossy guess the team must accept, because the original information isn't there. That is why events should carry as much as the producer knew at the time.

The 2021 study interviewed 25 engineers in 22 interviews and found "five challenges that practitioners experience: event system evolution, the steep learning curve, lack of available technology, rebuilding projections, and data privacy" ([Overeem et al., JSS 2021](https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf)).

### Replay and Side Effects

*Replaying events to rebuild state must not repeat what the events caused in the outside world. The rule is to separate deciding from doing, and to record anything read from outside as an event.*

Fowler named both traps in 2005 ([Fowler, 2005](https://martinfowler.com/eaaDev/EventSourcing.html)):

- **External updates.** Replaying would resend emails or payments, because "those external systems don't know the difference between real processing and replays". Put side effects in separate subscribers (process managers or reactors) that keep their own checkpoint and are never rewound during a rebuild. Projections rebuild; reactors don't.
- **External queries.** If handling an event read an exchange rate, a replay may get a different answer, because "the data that they return has an effect on the results on handling an event". Record the answer in the event (`PaymentConverted {rate: 1.0832}`), so `apply` stays pure.

The same split shows up in [[Stream Processing]]: exactly-once inside the system stops at the boundary, and side effects outside need idempotency keys.

### Consistency Across Streams: Sagas and Dynamic Consistency Boundaries

*An append is atomic within one stream. A rule that spans streams (unique usernames, a course with limited seats and students with limited courses) needs either a saga with compensations or a store that can check a condition across streams.*

**Sagas and process managers.** A process manager listens for events from one aggregate and sends commands to another, recording its progress as its own events. If a later step fails, it issues compensating commands. This is the saga pattern from [[Distributed Transactions#Sagas: Giving Up Atomic Isolation|Distributed Transactions]], with the log as its memory. Uniqueness across streams is the classic awkward case. It is usually solved with a reservation stream per unique value, or a separate unique index outside the event store.

**Dynamic Consistency Boundaries (DCB).** Instead of one stream per aggregate, events carry tags (`student:7`, `course:42`), and "A DCB compliant Event Store allows to filter Events by their Type and/or Tags". To write, the client sends the same query it used to build its decision model, "along with the position of the last Event the client was aware of", and the store checks that "no new Events matching the same query were added in the meantime" ([dcb.events](https://dcb.events/)). It is optimistic concurrency generalized from "this stream's version" to "this query's result". The idea comes from Sara Pellegrini's "Killing the Aggregate" with Milan Savić, and AxonIQ implemented it in Axon Server and Axon Framework 5 ([AxonIQ, DCB](https://www.axoniq.io/concepts/dynamic-consistency-boundary)).

**Worked example.** A course allows 30 students, and a student may take at most 5 courses. To subscribe student 7 to course 42, the handler queries events tagged `course:42` or `student:7`, finds 29 subscriptions to the course and 4 for the student, and appends `StudentSubscribed {student: 7, course: 42}` with the condition "no new events for these tags after position 9000". If another student took the last seat at position 9003, the append fails and the handler retries with fresh data. With fixed aggregates, this rule needs either one aggregate holding both (a contention hotspot) or a saga that can briefly overbook.

KurrentDB takes a stream-based route to the same goal. Its 25.1 client libraries "append events to multiple streams atomically", "allowing users to specify expected versions for each stream involved" ([KurrentDB 25.1](https://kurrent.io/releases/kurrentdb/25-1)). 26.1 lets an append also set expected versions for streams it doesn't write to ([What's new in 26.1](https://docs.kurrent.io/server/v26.1/quick-start/whatsnew)). That makes the guard cover facts the decision read but didn't change, which is DCB's core idea expressed with streams.

### Deleting Data From an Immutable Log

*Privacy law gives people a right to erasure, and an append-only log doesn't erase. The workable answers keep personal data out of events or make it unreadable on demand.*

- **Crypto-shredding:** encrypt each person's fields with a key per person and delete the key on request. The events stay, and the data becomes noise. Backups and projections that stored plaintext still need cleaning.
- **Reference instead of copy:** events carry a person ID and personal data lives in a separate deletable store.
- **Stream deletion or truncation:** stores can delete or truncate a whole stream, which works when one person maps to one stream (KurrentDB 26.1 even adds a `SoftDeleted` expected-version state, per its release notes).

None of these is free, and adding one after launch means touching every event type that carries personal data. The 2021 industry study lists data privacy among its five challenges: "Personal information should not be kept in a system for all eternity", and two of its systems used "some form of anonymization and removal of information to comply" ([Overeem et al.](https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf)). Crypto-shredding is common practitioner advice; that paper does not discuss it.

### Event Sourcing vs CDC vs Outbox

*All three put a log of changes at the centre. They differ in whether the log or the table is the truth, and whether events are designed or derived.*

The comparison table lives in [[Change Data Capture#CDC, Outbox and Event Sourcing|Change Data Capture]]. In short, CDC derives a log from tables, and the outbox writes designed events beside tables. Event sourcing makes designed events the truth and derives the tables. CDC and the outbox add history to a table-first system; event sourcing commits the whole design to it. A common hybrid keeps a conventional database and uses the outbox for integration events, getting most of the integration benefits without event-sourcing the domain.

## ***Where It Is Now***
---
*As of December 2026, event sourcing is a settled niche: dedicated stores have matured, Dynamic Consistency Boundaries are the main new idea, and practitioners still name schema evolution and projection rebuilds as the costs.*

- **KurrentDB (formerly EventStoreDB).** Event Store renamed itself Kurrent on Dec 18, 2024 ([Kurrent press release](https://kurrent.io/press/event-store-changes-name-to-kurrent-raises-12m-to-unify-streams-and-databases)). KurrentDB 25.1 (Oct 21, 2025) added built-in category and event-type indexes and multi-stream appends ([25.1](https://kurrent.io/releases/kurrentdb/25-1)). The 2026 releases go further ([What's new](https://docs.kurrent.io/server/v26.1/quick-start/whatsnew)):
    - 26.0: user-defined secondary indexes "from record content", archiving to GCP and Azure, a Kafka source connector, and the .NET 10 runtime.
    - 26.1: an Arrow Flight SQL API over the indexed log, an experimental Projections V2 engine with "partition-based parallel processing", and expected versions on streams an append doesn't write.

  The page gives no dates for 26.0 and 26.1. The direction is clear: event stores are adding the query and indexing features people used to build as projections.
- **Dynamic Consistency Boundaries.** There is a public specification at dcb.events, AxonIQ ships it in Axon Server and Axon Framework 5, and community libraries exist (for example a PHP DCB event store). A July 2026 working paper (Antonio Lucca, for the F# framework Sharpino) implements DCB-style checks by tracking the versions of every external stream consulted during validation ([dcb.events](https://dcb.events/); [AxonIQ](https://www.axoniq.io/concepts/dynamic-consistency-boundary); [Zenodo](https://zenodo.org/records/21157057)).
- **Axon Framework 5.3** replaces Axon 4's upcasters with payload conversion at handling time plus declarative event transformation ([Axon 5.3 docs](https://docs.axoniq.io/axon-framework-reference/5.3/events/event-versioning/)).
- **Postgres as the event store** remains the common route for teams that don't want another database. Marten's daemon documents a careful high-water-mark and gap-skipping design for doing it safely ([Marten](https://martendb.io/events/projections/async-daemon)).
- **The guidance is unchanged.** Microsoft's pattern page says event sourcing might not suit "straightforward CRUD operations that don't require auditability, replay, or historical reconstruction of state", short-lived MVPs, or systems that need "consistency and real-time updates to the views of the data" ([Microsoft, Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)).

## ***Trade-offs & Open Problems***
---
*Event sourcing moves complexity from "what is the current state?" to "how do we evolve, replay and query history safely?". That is a good trade where history is the product, and a bad one where it isn't.*

| Choice | Gains | Costs |
|---|---|---|
| Event sourcing vs state-oriented tables | Full history, temporal queries, rebuildable read models, events as integration feed | Schema evolution forever, eventual consistency, harder ad hoc queries, team learning curve |
| CQRS | Read and write models each fit their job; read side scales independently | Two models to keep in sync; lag; more moving parts |
| Inline vs async projections | Inline: read-your-writes | Inline: slower writes. Async: lag and idempotency to handle |
| Snapshots | Fast loads of long streams | Snapshot versioning; can hide a badly chosen boundary |
| Upcasting vs copy-and-transform | Upcasting: no rewrite | Upcasting: runtime cost and growing chains; copy: full replay time and space |
| Fixed aggregates vs DCB | Aggregates: simple, one stream per entity | Cross-entity rules need sagas; DCB is newer with fewer stores supporting it |

Open problems:

- **Schema evolution tooling** is still mostly hand-written; the 2021 industry study lists "lack of available technology" and "event system evolution" among its five challenges ([Overeem et al.](https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf)). Declarative transformation in Axon 5 is one attempt to change that.
- **Rebuild time** grows with history (the same study's "rebuilding projections" challenge). Replaying years of events to add one read model can take hours or days, which limits how freely read models can actually change.
- **Global ordering at scale.** A single global position is simple for projections but a bottleneck for writes; partitioned stores give up a total order, and projections across partitions must merge.
- **Erasure** in an immutable log is a design commitment, not a feature you can add later.
- **Choosing boundaries.** Wrong aggregate boundaries are expensive to fix after launch; DCB is one answer, still young in production.

## ***Resources***
---
*Fowler and Young for the original ideas; Overeem's papers for evolution; store and framework docs for how it is built today.*

**Foundational**
- Martin Fowler, [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) (Dec 2005) and [CQRS](https://martinfowler.com/bliki/CQRS.html) (2011).
- Greg Young, [CQRS Documents](https://issuu.com/tszeven/docs/cqrs02) (2010) and [Versioning in an Event Sourced System](https://leanpub.com/esversioning/read) (2017).
- Pat Helland, [Immutability Changes Everything](https://queue.acm.org/detail.cfm?id=2884038) (ACM Queue 2015; first printed in CIDR 2015).

**Patterns and guidance**
- Microsoft Azure Architecture Center, [Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) and [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs).
- Chris Richardson, [Event sourcing pattern](https://microservices.io/patterns/data/event-sourcing.html).

**Research**
- Michiel Overeem, Marten Spoor, Slinger Jansen, [The Dark Side of Event Sourcing: Managing Data Conversion](https://api.crossref.org/works/10.1109%2FSANER.2017.7884621) (SANER 2017).
- Overeem et al., [An empirical characterization of event sourced systems and their schema evolution: lessons from industry](https://dspace.library.uu.nl/bitstream/1874/412217/1/1_s2.0_S0164121221000674_main.pdf) (Journal of Systems and Software, 2021).

**Stores and frameworks**
- Kurrent, [rename announcement](https://kurrent.io/press/event-store-changes-name-to-kurrent-raises-12m-to-unify-streams-and-databases) (Dec 2024), [KurrentDB 25.1](https://kurrent.io/releases/kurrentdb/25-1) and [What's new in 26.0 and 26.1](https://docs.kurrent.io/server/v26.1/quick-start/whatsnew).
- AxonIQ, [Event versioning (Axon 5.3)](https://docs.axoniq.io/axon-framework-reference/5.3/events/event-versioning/) and [Dynamic Consistency Boundary](https://www.axoniq.io/concepts/dynamic-consistency-boundary); [dcb.events](https://dcb.events/); [Lucca, DCB via multi-stream optimistic concurrency control](https://zenodo.org/records/21157057) (Zenodo working paper, Jul 2026).
- Microsoft, [Orleans event sourcing (JournaledGrain)](https://learn.microsoft.com/en-us/dotnet/orleans/grains/event-sourcing).
- Marten, [Async daemon](https://martendb.io/events/projections/async-daemon).

## ***Related Notes***
---
*Where event sourcing meets logs, derived data, transactions and replication.*

- [[Change Data Capture]] — The table-first cousin; outbox and the three-way comparison.
- [[Logs and Streaming]] — The table/log duality, and why Kafka is a transport rather than an event store.
- [[Materialized Views and Derived Data]] — Projections are materialized views over the event log.
- [[Stream Processing]] — Running projections as stream jobs; exactly-once and its boundary.
- [[Distributed Transactions]] — Sagas and process managers for rules that cross streams.
- [[Reliability Patterns]] — Idempotent handlers and command IDs for safe retries.
- [[Global ID Generation]] — Why ID order isn't commit order, and how that bites projection checkpoints.
- [[Caching and Invalidation]] — Read-your-writes when the read side lags.
- [[Write-Ahead Logging]] — The database's own internal event log.
- [[Replication]] — State machine replication is event sourcing for servers.
- [[Drift Detection for Derived Data]] — Checking that read models still match the log.
- [[Logical Replication and Online Migrations]] — Copy-and-transform migrations for databases, the same move as rebuilding an event store.
- [[Virtual Actors]] — Orleans grains can keep event-sourced state through `JournaledGrain`.
- [[Logging in Main-Memory Databases]] — Command versus value logging inside a database, the same split as commands versus events.
