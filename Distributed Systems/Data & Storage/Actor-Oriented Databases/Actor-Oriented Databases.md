---
tags:
  - distributed-systems
  - actor-model
  - orleans
  - durable-objects
  - transactions
  - secondary-indexes
  - data-and-storage
status: complete
sources:
  - https://www.microsoft.com/en-us/research/publication/actor-oriented-database-systems/
  - https://microsoft.com:443/en-us/research/uploads/prod/2018/04/ICDE2018keynote.pdf
  - https://www.microsoft.com/en-us/research/project/actor-oriented-databases/
  - https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf
  - https://www.microsoft.com/en-us/research/publication/transactions-distributed-actors-cloud-2/
  - https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf
  - https://microsoft.com/en-us/research/wp-content/uploads/2017/10/Geo-Orleans-OOPSLA17.pdf
  - https://learn.microsoft.com/dotnet/orleans/grains/transactions
  - https://learn.microsoft.com/dotnet/orleans/grains/event-sourcing/
  - https://arxiv.org/pdf/1701.05397
  - https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf
  - https://arxiv.org/html/2410.15831v1
  - https://developers.cloudflare.com/durable-objects/api/sql-storage/
  - https://developers.cloudflare.com/durable-objects/api/storage-api
  - https://blog.cloudflare.com/sqlite-in-durable-objects
  - https://developers.cloudflare.com/durable-objects/release-notes/index.md
  - https://arxiv.org/html/2511.10063
  - https://www.researchgate.net/publication/391120174_Transactional_Cloud_Applications_Status_Quo_Challenges_and_Opportunities
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Actor-Oriented Database Adds|What an Actor-Oriented Database Adds]]
    - [[#Why 2PC Is Painful on Actors|Why 2PC Is Painful on Actors]]
    - [[#Worked Example: Two Transfers Through One Hot Account|Worked Example: Two Transfers Through One Hot Account]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Orleans Transactions|Orleans Transactions]]
    - [[#Indexing Actors by Their State|Indexing Actors by Their State]]
    - [[#Deterministic Actor Transactions (Snapper)|Deterministic Actor Transactions (Snapper)]]
    - [[#Relations Inside Actors (Reactors, Durable Objects)|Relations Inside Actors (Reactors, Durable Objects)]]
    - [[#Geo-Distribution and Event Sourcing|Geo-Distribution and Event Sourcing]]
    - [[#Cross-Actor Transactions vs Sagas|Cross-Actor Transactions vs Sagas]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An actor-oriented database is an actor runtime that grows database features: transactions across actors, indexes over actor state, queries, streams and geo-replication. It keeps the actor model's scale-out and single-writer simplicity, and has to solve the classic database problems again on top of cloud storage with 20 ms writes.*

- **Definition.** Phil Bernstein's ICDE 2018 keynote defines an actor-oriented database (AODB) as "an actor framework that incorporates database abstractions", which scales out elastically, treats storage as a plug-in, and stays compatible with the actor programming model ([keynote](https://microsoft.com:443/en-us/research/uploads/prod/2018/04/ICDE2018keynote.pdf)). Orleans ([[Virtual Actors]]) is the reference implementation.
- **Transactions.** Orleans ships distributed ACID transactions over grain state, built from grain-level two-phase locking, two-phase commit with a participant grain as coordinator, and **early lock release** with commit dependencies, which lifts a write-hot grain past the 25 transactions per second that 20 ms storage writes would otherwise allow ([Eldeeb et al., PVLDB 2024](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)).
- **Indexes.** Orleans indexing finds actors by property, not only by ID, and keeps indexes consistent with actor state without distributed transactions, using an idempotent workflow per update ([Bernstein et al., CIDR 2017](https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf)).
- **Other designs.** Snapper runs pre-declared multi-actor transactions deterministically for up to 2x Orleans throughput; Reactors put relations and SQL inside each actor with serializable calls between them; Cloudflare Durable Objects gives each object its own transactional SQLite but no transactions across objects.
- **The catch.** Cross-actor transactions are still expensive and contention-sensitive, so most production actor systems still use sagas or [[Durable Execution]] between actors; a 2025 tutorial calls serializable multi-service transactions "an open problem" ([Laigner et al., SIGMOD-Companion 2025](https://www.researchgate.net/publication/391120174_Transactional_Cloud_Applications_Status_Quo_Challenges_and_Opportunities)).

## ***The Problem***
---
*Actors make each object easy and fast, but applications care about relationships between objects: money moves between two accounts, a cart refers to products, players need to be found by skill. Plain actor runtimes leave all of that to the developer.*

A [[Virtual Actors|virtual actor]] owns its state and processes one message at a time, so single-actor operations are atomic by construction. Everything that spans actors is not:

| Need | Plain actor runtime | Failure mode |
|---|---|---|
| Move $10 from account A to account B | Two calls, `A.Withdraw` then `B.Deposit` | Crash between them loses or creates money |
| Find all players with skill 1200 to 1300 | Call every player actor, or keep a hand-built directory actor | Full scan, or a directory that drifts from the real state |
| A cart line must reference an existing product | Check on write | Product deleted concurrently; dangling reference |
| Read a consistent total across 1,000 accounts | Call each one | Totals mix states from different moments |

The SoCC 2024 study of Orleans applications puts it directly: a virtual actor's state is "modeled as an opaque transactional object", so cross-actor relationships such as foreign keys and replicated data must be enforced in application code, where it is error-prone and causes isolation anomalies ([Liu, Laigner, Zhou, SoCC 2024](https://arxiv.org/html/2410.15831v1)). This is the gap between a key-value store and a database, reopened one level up.

## ***Foundations***
---
*The AODB agenda is a list of classic database features re-derived for actors; the hardest one is transactions, because each actor's state lives in cloud storage where a write takes tens of milliseconds, and classic two-phase commit holds locks across those writes.*

### What an Actor-Oriented Database Adds

From Bernstein's keynote ([ICDE 2018](https://microsoft.com:443/en-us/research/uploads/prod/2018/04/ICDE2018keynote.pdf)):

| Feature | What it means for actors | Where it went |
|---|---|---|
| Identity and location transparency | Actors addressed by a long-lived ID, like a primary key | Virtual actors ([[Virtual Actors]]) |
| Transactions | Atomic, durable updates spanning actors on different servers, so 2PC | Orleans transactions; Snapper |
| Replication and geo-distribution | Primary-copy (one live instance) or multi-master across datacenters | Geo-Orleans; event-sourced grains |
| Indexing | Find actors by member variables, possibly only running ones | Orleans indexing (CIDR 2017) |
| Streams | Reactive computation over event streams with at-least-once, at-most-once or exactly-once processing | Orleans streams; [[Stream Processing]] |
| Queries | Actors as graph nodes, references as edges; path queries | Mostly open |

Open problems listed in the keynote: geo-distributed transactions, query optimization when the freshest state is in memory on every server, and maintaining materialized views when updates can come from any server ([[Materialized Views and Derived Data]]).

### Why 2PC Is Painful on Actors

Under classic strict two-phase locking with [[Distributed Transactions#Two-Phase Commit|two-phase commit]], a transaction holds its locks from first access until the commit decision is durable. On cloud storage, Eldeeb et al. measure "a write to cloud storage takes on average around 20 milliseconds (ms) within a single region", so a prepare write plus a commit write keeps locks for about 40 ms extra ([PVLDB 2024](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)). For one write-hot actor $h$:

$$
\text{throughput}(h) \;\le\; \frac{1}{t_{\text{lock}}} \;\approx\; \frac{1}{2 \cdot t_{\text{write}}} \;=\; \frac{1}{40\ \text{ms}} \;=\; 25\ \text{tps}
$$

*Reading:* only one transaction can hold the hot actor's lock at a time, so the lock hold time caps the actor's transaction rate, and with 2PC that hold time is dominated by two storage round trips, not by the code. 25 transactions per second for a popular account, a global counter or a game lobby is far too low. Both the keynote and the paper name this number as the motivating problem.

**Early lock release** breaks the bound. A participant releases its lock at the start of phase one (prepare), leaving the transaction *pending* there. Later transactions may read the pending, uncommitted value, but then take a **commit dependency**: they may not commit until every transaction they read from has committed, and if one aborts they abort too.

$$
T_j \text{ reads a write of pending } T_i \;\Rightarrow\; \text{commit}(T_j) \text{ only after } \text{commit}(T_i);\quad \text{abort}(T_i) \Rightarrow \text{abort}(T_j)
$$

*Reading:* serializability is kept by ordering commits instead of holding locks. The lock hold time shrinks to the execution time (microseconds in memory), and storage writes overlap and can be batched ("a distributed form of group commit"). The price is cascading aborts, which in Orleans happen only after server failures ([PVLDB 2024](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)).

### Worked Example: Two Transfers Through One Hot Account

Account grains A ($100), B ($50), C ($0). Storage write takes 20 ms.

- $T_1$: move $30 from A to B. $T_2$: move $20 from B to C. Invariant: $A + B + C = 150$ in every committed state.

**Classic 2PL plus 2PC:**

| Time | Event |
|---|---|
| t=0 ms | $T_1$ locks A, B; A=70, B=80 in memory |
| t=0 to 20 ms | Participants write prepare records |
| t=20 to 40 ms | Coordinator writes commit; locks released at t≈40 ms |
| t=0 to 40 ms | $T_2$ waits for B's lock |
| t=40 ms | $T_2$ locks B, C; B=60, C=20; commits at t≈80 ms |

Two transactions on B take about 80 ms: B sustains about 25 tps.

**Orleans with early lock release:**

| Time | Event |
|---|---|
| t=0.0 ms | $T_1$ locks A, B; A=70, B=80; validates; releases both locks at the start of prepare; $T_1$ pending at A and B |
| t=0.1 ms | $T_2$ locks B (reads B=80 written by pending $T_1$, so takes a commit dependency on $T_1$) and C; B=60, C=20; releases locks; pending |
| t=0 to 20 ms | Prepare writes for $T_1$ and $T_2$ go to storage, batched where they share a grain |
| t≈20 ms | $T_1$'s TM (a participant grain) logs commit; $T_1$ commits |
| t≈20+ ms | B reports $T_2$ prepared only now that its earlier pending $T_1$ committed; $T_2$ commits |

Both commit in roughly one storage write's time plus a little. If A's server had crashed before $T_1$ prepared, $T_1$ would abort for a lost lock, and $T_2$, having read $T_1$'s uncommitted B=80, would abort with it: a cascading abort, which is the trade.

## ***How We Got Here***
---
*The AODB line runs from Orleans' virtual actors (2014) through a Microsoft Research program that added transactions, indexing and geo-distribution (2016 to 2018), to academic follow-ups at Copenhagen (Reactors, Snapper) and a production write-up of Orleans transactions in 2024.*

```mermaid
timeline
    2014 : Orleans virtual actors tech report
    2016 : Transactions for Distributed Actors in the Cloud (MSR tech report)
    2017 : Indexing in an Actor-Oriented Database (CIDR) : Geo-Distribution of Actor-Based Services (OOPSLA)
    2018 : Actor-Oriented Database Systems keynote (ICDE) : Reactors (SIGMOD)
    2022 : Snapper deterministic actor transactions (SIGMOD)
    2024 : Orleans transactions in production (PVLDB) : SmSa state management (SoCC)
    2025 : Durable Objects SQLite GA : Transactional cloud apps tutorial (SIGMOD)
```

- **Virtual actors (2014).** Orleans made actors location-transparent and always addressable; see [[Virtual Actors]].
- **MSR's AODB program (2016 to 2018).** Eldeeb and Bernstein's transactions report ([MSR](https://www.microsoft.com/en-us/research/publication/transactions-distributed-actors-cloud-2/)), Bernstein, Dashti, Kiefer and Maier on indexing ([CIDR 2017](https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf)), and Bernstein, Burckhardt et al. on geo-distribution ([OOPSLA 2017](https://microsoft.com/en-us/research/wp-content/uploads/2017/10/Geo-Orleans-OOPSLA17.pdf)) culminated in the ICDE 2018 keynote ([MSR project page](https://www.microsoft.com/en-us/research/project/actor-oriented-databases/)).
- **Actor database systems (2018).** Shah and Vaz Salles' Reactors encapsulate relations in actors and give serializable cross-reactor calls ([SIGMOD 2018](https://arxiv.org/pdf/1701.05397)).
- **Deterministic and data-aware actors (2022 to 2025).** At Copenhagen, Snapper added deterministic multi-actor transactions over Orleans, and SnapperD and SnapperX extended it to distribution and key-level state ([Liu thesis, 2025](https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf); [SoCC 2024](https://arxiv.org/html/2410.15831v1)).
- **Production (2024).** The PVLDB industry paper reports that Orleans transactions were taken "all the way to production" ([Eldeeb et al.](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)).

## ***How It Works***
---
*Five designs cover the space: lock-based distributed transactions over per-actor storage (Orleans), workflow-maintained indexes (Orleans indexing), deterministic scheduling of pre-declared transactions (Snapper), a database inside each actor (Reactors, Durable Objects), and replicated or event-sourced actors for geo-distribution.*

### Orleans Transactions

**Programming model** ([Orleans docs](https://learn.microsoft.com/dotnet/orleans/grains/transactions)):

- Opt-in: silo and client both call `UseTransactions()`; otherwise calls throw `OrleansTransactionsDisabledException`.
- Methods declare a `TransactionOption`: `Create` (always a new transaction), `Join` (must be inside one), `CreateOrJoin`, `Supported`, `Suppress`, `NotAllowed`.
- State lives in an `ITransactionalState<T>` facet, read and written only through synchronous lambdas passed to `PerformRead` and `PerformUpdate`, "This allows the transaction system to perform or cancel these operations transactionally." Transactional grains must be `[Reentrant]`.
- Clients run `transactionClient.RunTransaction(TransactionOption.Create, async () => { await from.Withdraw(x); await to.Deposit(x); })`; it commits unless the delegate throws.
- An `OrleansTransactionAbortedException` means safe to retry; any other failure means "the transaction terminated with an unknown state", so wait for the system response timeout before checking.
- Storage is an `ITransactionalStateStorage<T>` (for example Azure Table); falling back to plain grain storage through a bridge is "less efficient" and meant only for development.

**Protocol** ([PVLDB 2024](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)):

```mermaid
sequenceDiagram
    participant TA as Transaction Agent (caller's silo)
    participant A as Grain A (also TM)
    participant B as Grain B
    participant S as Cloud storage
    TA->>A: Withdraw (lock A)
    TA->>B: Deposit (lock B)
    Note over A,B: execute; locks released at start of phase one
    TA->>B: Prepare (TM = A)
    TA->>A: Commit request (parallel)
    B->>S: write prepare record (async, batched)
    B-->>A: prepared (after write and earlier pending txns commit)
    A->>S: write commit record (async, batched)
    A-->>TA: committed
    A->>B: commit notification
```

- **Locks** at grain granularity; any access to a grain's transactional state counts as access to all of it.
- **No central transaction manager or shared log.** The Transaction Agent on the caller's server picks one participant grain as the transaction manager (TM); the prepare RPC carries the TM's identity. Single-grain transactions need one commit RPC.
- **Storage needs only conditional writes** on an ETag, so any store that supports compare-and-swap works, the same fencing as in [[Leases and Fencing]].
- **Failures.** Locks are not persisted, so a crashed server loses them; prepare checks the lock is still valid and aborts if not. If a transaction sees two versions of one grain (duplicate activations, see [[Virtual Actors#Single Activation Is a Lease Problem|Virtual Actors]]) it aborts. Otherwise recovery is standard 2PC.
- **Deadlocks.** Timeouts are the general mechanism. Reconnaissance queries predict a transaction's read and write sets so locks can be taken in a fixed order, falling back to timeouts if the prediction is wrong.

**Measured cost** (single silo, in-memory storage, Orleans 7, 8-core VM):

| Workload | Single grain | Two grains |
|---|---|---|
| Plain writes | 430K tps | 212K tps |
| Persistent writes | 126K tps | 61K tps |
| Transactions | 46K tps | 11K tps |

Transactions cost roughly 3x to 6x versus persistent writes. On a single hot grain the paper reports the transactional version beating both a 2PL/2PC baseline and plain persistent writes, thanks to batching; on Smallbank under Zipfian skew, reconnaissance queries eliminated deadlock aborts, while the baseline wins at low contention ([PVLDB 2024](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf)).

### Indexing Actors by Their State

Bernstein, Dashti, Kiefer and Maier built indexing into Orleans ([CIDR 2017](https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf)):

| Choice | Options |
|---|---|
| What is indexed | **A-index**: active (in-memory) actors only. **I-index**: initialized actors, i.e. with persistent state |
| How it is distributed | One bucket; partitioned by key ("per-key"); or one bucket per server ("per-silo") |
| Who stores it | The AODB itself, or the storage system's own indexes |

The design avoids distributed transactions. An update appends a workflow record to a queue actor, writes the actor's state, and a dispatcher later applies the index changes. Two invariants guide it:

$$
\text{(causality)}\ \ (k \mapsto a) \in \text{Index} \Rightarrow \text{state}(a) \text{ with } \text{key}=k \text{ was written};\qquad
\text{(convergence)}\ \ \Diamond\, \text{Index} = \{(\text{key}(a), a)\}
$$

*Reading:* the index never points at a state that was not written, and once updates stop it eventually matches the actors exactly. Because steps can repeat, the paper requires "index updates and their inverses (i.e., undo operations) to be idempotent", the same discipline as [[Durable Execution]] steps. Unique indexes insert *tentative* entries first; "Subsequent lookup operations should ignore entries flagged as tentative" until the dispatcher makes them permanent or undoes them.

*Example.* Player 7 changes skill from 1180 to 1250. (1) Append `{player 7: remove 1180, add 1250}` to its queue actor. (2) Write player 7's state. (3) The dispatcher removes `1180 → 7` and adds `1250 → 7`. A crash after (2) replays (3) from the queue; a crash before (2) undoes the record. A lookup during the gap may miss player 7, but never returns a value player 7 never had.

Preliminary numbers: no-index throughput grew from 38K to 84K requests/s going from 5 to 20 servers; one index cut peak throughput by 33% on non-persistent actors, each extra index 6 to 13%; persisting actors dropped throughput 82% (35K to 6K), after which an A-index cost only about 10% ([CIDR 2017](https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf)). Transactional indexes were left as future work. Compare [[Secondary Indexes]] for the same problem in partitioned databases.

### Deterministic Actor Transactions (Snapper)

Snapper (Liu et al., SIGMOD 2022) is a transaction library on Orleans that offers two kinds of transaction side by side ([Liu thesis](https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf)):

| | PACT (pre-declared actor transaction) | ACT (actor transaction) |
|---|---|---|
| Declared up front | First method, input, and which actors it touches and how often | First method and input only |
| Concurrency control | Deterministic scheduling | Conventional nondeterministic, e.g. strict 2PL, with 2PC |
| Aborts from conflicts | None: "Snapper guarantees no PACTs abort due to concurrency conflicts" | Deadlocks and conflicts possible |

PACTs reach up to 2x the throughput of ACTs and of Orleans transactions on Smallbank and TPC-C under skew, and a hybrid mix stays close to pure-PACT throughput when ACTs are a small share. This is the [[Deterministic Transactions|Calvin]] idea (agree on order first, then execute without aborts) applied to actors. Follow-ons: SnapperD distributes it with hierarchical coordination and live actor migration; SnapperX models actor state as key-value pairs with declared cross-actor dependencies ([thesis](https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf)), the basis of SmSa, which enforces foreign-key-like dependencies transactionally, logs incrementally instead of whole-state snapshots, and claims up to 2x over prior deterministic scheduling ([SoCC 2024](https://arxiv.org/html/2410.15831v1)).

### Relations Inside Actors (Reactors, Durable Objects)

The other direction: instead of adding a database around actors, put a database inside each one.

- **Reactors** ([Shah and Vaz Salles, SIGMOD 2018](https://arxiv.org/pdf/1701.05397)). Each reactor encapsulates a set of relations; "Declarative queries are supported only on a single reactor"; cross-reactor calls are asynchronous and return futures; and the system guarantees "serializability of application-level function calls" spanning reactors (OCC from Silo, 2PC across containers). The deployment (shared-nothing to shared-everything) is configuration, not code, and rewriting a transaction with more asynchronous calls cut its latency from 86 μs to 25 μs. ReactDB, the prototype, is an in-memory engine.
- **Durable Objects with SQLite** (Cloudflare). Each object has an embedded SQLite database: `sql.exec` for queries, `transactionSync` for explicit transactions, and each storage call implicitly atomic; writes without an intervening `await` are coalesced and committed together ([SQL storage API](https://developers.cloudflare.com/durable-objects/api/sql-storage/)). Point-in-time recovery restores an object's database to any point in the past 30 days. Each object's storage "is private to its unique instance and cannot be accessed by other objects", so transactions never span objects. SQLite-backed objects are GA since April 2025 with 10 GB per object ([release notes](https://developers.cloudflare.com/durable-objects/release-notes/index.md)), and durability comes from the 3-of-5 follower WAL replication described in [[Virtual Actors#Durable Objects: Single Activation by Quorum|Virtual Actors]] ([Cloudflare, Sept 2024](https://blog.cloudflare.com/sqlite-in-durable-objects)).

The design choice is the same in both: make the common transaction single-actor and fully local (a SQL transaction in one SQLite file costs no network), and make the cross-actor case explicit and rarer. It is [[Partitioning]] with the partition boundary chosen by the programmer.

### Geo-Distribution and Event Sourcing

Geo-Orleans ([OOPSLA 2017](https://microsoft.com/en-us/research/wp-content/uploads/2017/10/Geo-Orleans-OOPSLA17.pdf)) offers two models per actor:

| Model | State | Consistency | Latency (California to Netherlands, about 145 ms RTT) |
|---|---|---|---|
| Single instance | One copy in one cluster, found through a global directory (GSI protocol, pessimistic or optimistic) | Linearizable; optimistic mode allows temporary duplicates | About 2 ms near the instance; a cross-datacenter round trip from the other |
| Multi-instance | A copy in every cluster with a queue of unconfirmed updates, ordered by a variant of the Global Sequence Protocol | Per operation: linearizable (`confirm_updates`, `refresh_now`) or local with causality and read-your-writes | Local operations stay local in either datacenter |

Batching linearizable operations at a single instance raised throughput about 7x (4.1K to 29K) on a TPC-W-style benchmark. The multi-instance model is the actor version of the trade in [[Wide-Area Consensus]] and [[CRDTs]].

Orleans also offers **event-sourced grains** (`JournaledGrain<TState, TEvent>`), which separate the state object from update events, work with many storage configurations, and support geo-replication across clusters; replicated instances must handle racing events and conflicts ([event sourcing docs](https://learn.microsoft.com/dotnet/orleans/grains/event-sourcing/)). Compare [[Change Data Capture]] and [[Logs and Streaming]].

### Cross-Actor Transactions vs Sagas

| Approach | Isolation | Cost | Use when |
|---|---|---|---|
| Orleans transactions (2PL + 2PC + early release) | Serializable ACID | 3x to 6x vs persistent writes; contention-sensitive | Money, inventory, anything with an invariant across actors |
| Snapper PACTs | Serializable, no conflict aborts | Must declare actors up front | Known, repetitive access patterns |
| Single-actor redesign (Reactors, Durable Objects) | Serializable inside one actor only | Free locally; cross-actor is your problem | You can group related data into one actor |
| Saga via [[Durable Execution]] | None between steps; compensations | One durable write per step | Long-running, cross-service, human steps |

## ***Where It Is Now***
---
*As of December 2026 the AODB features exist but unevenly: Orleans has production transactions and an indexing design, Durable Objects has a real database per object, and research has moved to deterministic and dependency-aware state management. Cross-actor serializability at low cost is still open.*

- **Orleans.** Distributed ACID transactions are documented and opt-in ([docs](https://learn.microsoft.com/dotnet/orleans/grains/transactions)); the PVLDB 2024 paper describes the production protocol. The Orleans 10.x line (late 2026) focuses on directory consistency and journaling-based features ([[Virtual Actors#Where It Is Now|Virtual Actors]]), which matter because transactions abort when duplicate activations show up.
- **Durable Objects.** Since July 9, 2026, accounts without existing key-value-backed classes cannot create them, so nearly every new object is a small transactional database with 30-day point-in-time recovery ([changelog](https://developers.cloudflare.com/changelog/post/2026-07-09-restrict-new-kv-backed-namespaces/); [SQL storage API](https://developers.cloudflare.com/durable-objects/api/sql-storage/); [[Virtual Actors#Where It Is Now|Virtual Actors]]).
- **Research.** The Copenhagen group's line (Snapper, SnapperD, SnapperX, SmSa) culminated in Yijian Liu's 2025 thesis ([PDF](https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf)). The SIGMOD 2025 tutorial on transactional cloud applications notes that Orleans' Transactions API "introduce[s] a significant performance penalty", discouraging adoption, and that serializable multi-service transactions remain open ([Laigner et al.](https://www.researchgate.net/publication/391120174_Transactional_Cloud_Applications_Status_Quo_Challenges_and_Opportunities)). Domain AODBs keep appearing, for example Dolphin, a moving-object AODB on Orleans that offers freshness or snapshot semantics per query (arXiv, November 2025) ([paper](https://arxiv.org/html/2511.10063)).
- **Practice.** Most teams that use actors pair single-actor transactions with sagas or [[Durable Execution]] engines between actors; Restate Virtual Objects and Dapr Workflow on actors are the common 2026 shapes.

## ***Trade-offs & Open Problems***
---
*Every AODB design picks where to put the transaction boundary. Bigger actors make transactions local and cheap but concentrate load; smaller actors scale but push work into expensive cross-actor protocols.*

- **Hot actors.** A single-threaded actor caps throughput; early lock release raises the cap from storage latency to execution time, but cascading aborts grow with failure rates. See [[Hot Keys and Cache Stampedes]].
- **Contention.** 2PL-based actor transactions lose throughput and hit deadlocks under skew; deterministic schemes avoid conflict aborts but need pre-declared access sets.
- **Duplicate activations.** Transactions abort when a grain shows two versions; strong single activation ([[Virtual Actors]]) and ETag fencing ([[Leases and Fencing]]) are prerequisites, not extras.
- **Opaque state.** Whole-actor locks and whole-state logging waste work when only one key changed; SnapperX and SmSa move to key-level state and incremental logging.
- **Queries across actors.** Cross-actor queries over in-memory state, and materialized views fed from every server, are open per Bernstein's keynote; indexes are eventually consistent unless made transactional.
- **Geo-distribution.** Single-instance actors pay a WAN round trip from far regions; multi-instance actors need conflict handling, and geo-distributed actor transactions remain research ([[Wide-Area Consensus]], [[Locality-Aware Data Placement]]).

## ***Resources***
---
*Read Bernstein's keynote for the agenda, the PVLDB 2024 paper for how Orleans transactions actually work, and the SoCC 2024 paper for what is still missing.*

**Papers**
- [Cloud Actor-Oriented Database Transactions in Orleans](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf): Eldeeb, Burckhardt, Bond, Bernstein, Cidon, Yang, PVLDB 17(12), 2024.
- [Indexing in an Actor-Oriented Database](https://www.cidrdb.org/cidr2017/papers/p29-bernstein-cidr17.pdf): Bernstein, Dashti, Kiefer, Maier, CIDR 2017.
- [Transactions for Distributed Actors in the Cloud](https://www.microsoft.com/en-us/research/publication/transactions-distributed-actors-cloud-2/): Eldeeb and Bernstein, MSR tech report, 2016.
- [Geo-Distribution of Actor-Based Services](https://microsoft.com/en-us/research/wp-content/uploads/2017/10/Geo-Orleans-OOPSLA17.pdf): Bernstein, Burckhardt et al., OOPSLA 2017.
- [Reactors: A Case for Predictable, Virtualized Actor Database Systems](https://arxiv.org/pdf/1701.05397): Shah and Vaz Salles, SIGMOD 2018.
- [Rethinking State Management in Actor Systems for Cloud-Native Applications](https://arxiv.org/html/2410.15831v1): Liu, Laigner, Zhou, SoCC 2024.
- [Yijian Liu, PhD thesis (Snapper, SnapperD, SnapperX)](https://di.ku.dk/english/research/phd/phd-theses/2025/PhD_Thesis_-_Yijian_Liu.pdf): University of Copenhagen, 2025.
- [Transactional Cloud Applications: Status Quo, Challenges, and Opportunities](https://www.researchgate.net/publication/391120174_Transactional_Cloud_Applications_Status_Quo_Challenges_and_Opportunities): Laigner et al., SIGMOD-Companion 2025 tutorial.
- [Dolphin](https://arxiv.org/html/2511.10063): a moving-object actor-oriented database on Orleans, arXiv 2511.10063, 2025.

**Talks and project pages**
- [Actor-Oriented Database Systems](https://microsoft.com:443/en-us/research/uploads/prod/2018/04/ICDE2018keynote.pdf): Bernstein, ICDE 2018 keynote slides ([publication page](https://www.microsoft.com/en-us/research/publication/actor-oriented-database-systems/)).
- [MSR Actor-Oriented Databases project](https://www.microsoft.com/en-us/research/project/actor-oriented-databases/).

**Docs**
- Orleans: [transactions](https://learn.microsoft.com/dotnet/orleans/grains/transactions), [event sourcing](https://learn.microsoft.com/dotnet/orleans/grains/event-sourcing/).
- Cloudflare: [SQL storage API](https://developers.cloudflare.com/durable-objects/api/sql-storage/), [storage API](https://developers.cloudflare.com/durable-objects/api/storage-api), [Zero-latency SQLite storage in every Durable Object](https://blog.cloudflare.com/sqlite-in-durable-objects).

## ***Related Notes***
---
*Actor-oriented databases sit where virtual actors meet classic transaction processing; these notes cover both halves.*

- [[Virtual Actors]] — The runtime underneath: single activation, placement and Durable Objects' storage fence.
- [[Distributed Transactions]] — 2PL, 2PC and sagas, which Orleans transactions adapt with early lock release.
- [[Deterministic Transactions]] — Calvin-style ordering that Snapper's PACTs bring to actors.
- [[Durable Execution]] — The saga alternative most actor systems use between actors.
- [[Secondary Indexes]] — The same index-consistency problem in partitioned databases.
- [[Leases and Fencing]] — ETag-conditional writes that Orleans transactional storage relies on.
- [[Materialized Views and Derived Data]] — Views over actor state, an open AODB problem.
- [[Hot Keys and Cache Stampedes]] — Why one hot actor caps throughput.
- [[Partitioning]] — Choosing actor boundaries is choosing partition boundaries.
- [[Wide-Area Consensus]] — The cost model behind geo-distributed actors.
- [[CRDTs]] — Conflict-free state for multi-instance actors.
- [[Locality-Aware Data Placement]] — Where Durable Objects and geo-actors live.
- [[Stream Processing]] — Actor streams and exactly-once processing.
- [[Interactive Transactions in Deterministic Databases]] — Snapper's PACT and ACT split next to other hybrids of deterministic and ordinary transactions.
