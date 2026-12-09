---
tags:
  - distributed-systems
  - databases
  - admission-control
  - overload
  - load-shedding
  - multi-tenancy
  - scheduling
status: complete
sources:
  - https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/
  - https://www.cockroachlabs.com/blog/rubbing-control-theory/
  - https://cockroachlabs.com/blog/goroutine-scheduling-elastic-admission-control-cockroachdb
  - https://www.cockroachlabs.com/blog/admission-control-unexpected-overload/
  - https://docs.cockroachlabs.com/docs/v26.3/admission-control
  - https://docs.cockroachlabs.com/docs/releases/v26.2
  - https://www.mongodb.com/docs/manual/core/wiredtiger.md
  - https://www.percona.com/blog/customizing-the-new-mongodb-concurrency-algorithm/
  - https://jira.mongodb.org/browse/SERVER-73460
  - https://jira.mongodb.org/browse/SERVER-110397
  - https://mongodb.com/docs/v8.0/release-notes/8.0
  - https://www.mongodb.com/docs/manual/release-notes/8.3.md
  - https://www.mongodb.com/docs/manual/release-notes/9.0.md
  - https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/
  - https://docs.pingcap.com/tidb/dev/tidb-resource-control-ru-groups/
  - https://vitess.io/docs/reference/features/tablet-throttler/
  - https://docs.snowflake.com/en/user-guide/performance-query-warehouse-max-concurrency
  - https://www.pgbouncer.org/config
  - https://arxiv.org/html/2312.15123v1
  - https://www.vldb.org/conf/1992/P432.PDF
  - https://minds.wisc.edu/items/613d9d5c-c4e1-47ea-b5db-373893faffb1/full
  - https://www.cs.cmu.edu/~harchol/Papers/icde06.pdf
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Multiprogramming Level|Multiprogramming Level]]
    - [[#Data-Contention Thrashing|Data-Contention Thrashing]]
    - [[#Slots and Tokens|Slots and Tokens]]
    - [[#Signals a Database Can Admit On|Signals a Database Can Admit On]]
    - [[#Who Goes First|Who Goes First]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Layers of Admission|The Layers of Admission]]
    - [[#CockroachDB CPU Slots and Queue Ordering|CockroachDB CPU Slots and Queue Ordering]]
    - [[#Write Tokens From LSM Health|Write Tokens From LSM Health]]
    - [[#Epoch-LIFO|Epoch-LIFO]]
    - [[#Elastic CPU for Background Work|Elastic CPU for Background Work]]
    - [[#Replication Admission Control|Replication Admission Control]]
    - [[#MongoDB Tickets and Throughput Probing|MongoDB Tickets and Throughput Probing]]
    - [[#TiDB Runaway Queries|TiDB Runaway Queries]]
    - [[#Vitess Tablet Throttler|Vitess Tablet Throttler]]
    - [[#Predicting Response Time, LinkedIn's Bouncer|Predicting Response Time, LinkedIn's Bouncer]]
    - [[#Connections, Pools and Warehouse Queues|Connections, Pools and Warehouse Queues]]
    - [[#Comparing the Designs|Comparing the Designs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Database admission control decides, inside the database, which piece of work may use CPU, disk writes, replication bandwidth or memory right now, and which must wait. It exists because a database pushed past saturation does not just slow down; it collapses, and the operating system's scheduler cannot tell a lock-holding commit from a backup.*

- **Why the database must do it itself.** Generic load shedding at a proxy ([[Reliability Patterns]], [[Queueing Theory for Systems]]) counts requests. A database knows things the proxy cannot: that a write's real cost (flushes, compactions) arrives later, that a transaction holding locks blocks others, that a backup can wait and a commit cannot, and that one tenant is hogging a node.
- **Two old lessons.** More concurrency stops helping long before the database is "full": Schroeder et al. found maximum throughput with only about 5 concurrent transactions on one CPU and about 20 on 4 disks plus 2 CPUs ([ICDE 2006](https://www.cs.cmu.edu/~harchol/Papers/icde06.pdf)). And lock contention can collapse throughput on its own; Mönkeberg and Weikum stop admitting when the *conflict ratio* (all locks held divided by locks held by unblocked transactions) passes 1.3 ([VLDB 1992](https://www.vldb.org/conf/1992/P432.PDF)).
- **Modern designs** queue work per resource and per node. CockroachDB uses CPU *slots* (sized from runnable goroutines per CPU), store-write *tokens* (sized from [[LSM Trees|LSM]] level-0 health), *epoch-LIFO* ordering under deep queues, an *elastic CPU* budget for background jobs and *replication flow control* ([Cockroach Labs](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)). MongoDB sizes its read and write *tickets* by probing for peak throughput ([MongoDB docs](https://www.mongodb.com/docs/manual/core/wiredtiger.md)). TiDB prices work in Request Units and demotes or kills *runaway queries* ([TiDB docs](https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/)). Vitess pauses background jobs when replica lag passes 5 seconds ([Vitess docs](https://vitess.io/docs/reference/features/tablet-throttler/)).
- **The payoff is large.** On TPC-C with 3,000 warehouses, CockroachDB held about 1,050 txn/s with admission control and collapsed from 1,200 to about 400 txn/s within 10 minutes without it ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)).
- **Where it is now (Dec 2026):** CockroachDB v26.2 put imports, index backfills and bulk ingestion under elastic CPU control by default; MongoDB 8.3 added automatic deprioritization of long-running operations and overload-aware retries, and 9.0 caps open multi-document transactions at 10,000 by default. The open problem is still the same one: every system decides per node, so nothing rejects work early on behalf of the whole cluster.

## ***The Problem***
---
*A database past saturation loses throughput instead of holding it, and the losses come from places a generic scheduler cannot see: lock waits, deferred storage debt, background jobs and slow replicas.*

Think of a database node as a set of nested resources: CPU, the disk's write bandwidth, the storage engine's ability to keep up with compaction, memory for sorts and hashes, locks on hot rows, and for a replicated database the followers that must acknowledge each write. Overload any one of them and the symptoms show up somewhere else.

- **The OS or language scheduler is priority-blind.** CockroachDB is written in Go, and Go's goroutine scheduler cannot be modified, so a backup's goroutines and a commit's goroutines wait in the same run queue. Cockroach Labs' answer was to move queueing out of the scheduler and into admission queues that can tell work apart ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)). See [[CPU Scheduling]] for the OS side.
- **Write cost is deferred.** A write to an [[LSM Trees|LSM tree]] finishes when it reaches the memtable and the [[Write-Ahead Logging|WAL]]. The flushes and compactions it causes come later. If writes are admitted at the rate the memtable accepts them, level 0 piles up, read amplification climbs, and reads slow down: CockroachDB has seen read amplification reach 1,000 under overload, against a healthy threshold of 20.
- **Locks turn waiting into more waiting.** Each extra transaction holds locks that block others; past a point, adding transactions lowers throughput ([[#Data-Contention Thrashing|Data-Contention Thrashing]]).
- **Background work competes with foreground work.** Backups, changefeeds ([[Change Data Capture]]), index backfills ([[Online Schema Change]]), TTL deletes and snapshot rebalancing all use the same CPU and disk as user queries.
- **Replication spreads the overload.** In a [[Raft]] group the leader is fine but a follower that also leads other ranges may be swamped by incoming replicated writes ([St. John, 2024](https://www.cockroachlabs.com/blog/admission-control-unexpected-overload/)).
- **Deadlines make FIFO fatal.** If every client gives up after 1 second and the queue is 2 seconds long, the database finishes only work nobody is waiting for any more. Goodput falls to zero while the CPU is busy.

Admission control is the layer that holds work at the door of each resource, decides the order it goes in, and keeps the resource just below the point where it starts to lose throughput.

## ***Foundations***
---
*Five ideas carry the whole topic: limit how much runs at once, watch for lock thrashing, choose between slots and tokens, pick a signal that really means "overloaded", and decide who goes first.*

### Multiprogramming Level

*The multiprogramming level (MPL) is how many transactions may run inside the database at once. Set it too high and the database thrashes; set it too low and resources sit idle. The surprise is how low it can go.*

Little's law ($L = \lambda W$, see [[Queueing Theory for Systems]]) says that if throughput $\lambda$ has hit its ceiling, raising the number in the system $L$ can only raise the time each one spends, $W$. Everything above the MPL that saturates the bottleneck just queues *inside* the database, where it holds memory and locks while it waits, instead of queueing outside, where it costs nothing.

Schroeder, Harchol-Balter, Wierman, Iyengar and Nahum measured how low the MPL can be set before throughput or mean response time suffers ([ICDE 2006](https://www.cs.cmu.edu/~harchol/Papers/icde06.pdf)):

| Workload | MPL that reached maximum throughput |
|---|---|
| CPU-bound, 1 CPU | about 5 |
| CPU-bound, 2 CPUs | about 7 to 10 |
| I/O-bound (TPC-C based), 1 / 2 / 3 / 4 disks | about 2 / 5 / 7 / 10 |
| I/O-bound (TPC-W based), 1 to 4 disks | about 13 to 20 |
| Balanced, 4 disks and 2 CPUs | about 20 |

*Reading it:* throughput depends mostly on **how many resources** the workload keeps busy, roughly a few transactions per CPU or disk. Mean response time depends mostly on **how variable** transaction sizes are: low-variability workloads needed an MPL of about 4, high-variability ones 8 to 15, because a low MPL lets one huge transaction block small ones behind it.

Why it matters: once the MPL is low, the queue outside is where priorities can be applied. With throughput loss capped at 5%, external prioritization gave high-priority transactions 4.2 to 21.6 times lower mean response time than low-priority ones (12.1 times on average), while low-priority ones slowed by about 16%.

### Data-Contention Thrashing

*Locks can collapse throughput even when CPU and disk are idle. The fix is to watch the share of locks held by blocked transactions and stop admitting before that share explodes.*

Under two-phase locking, every admitted transaction holds locks. If it blocks, its locks block others, which hold more locks, and so on. Past a point, more transactions mean fewer commits per second: **data-contention (DC) thrashing**. Carey, Krishnamurthi and Livny's *Half-and-Half* algorithm (Wisconsin TR 880, 1989; PODS 1990) controlled the MPL by monitoring how many transactions were blocked ([abstract](https://minds.wisc.edu/items/613d9d5c-c4e1-47ea-b5db-373893faffb1/full)). Mönkeberg and Weikum turned this into a single number ([VLDB 1992](https://www.vldb.org/conf/1992/P432.PDF)):

$$\text{conflict ratio} = \frac{L}{A} = \frac{\text{locks held by all transactions}}{\text{locks held by non-blocked transactions}}, \qquad \text{admit only while } \frac{L}{A} < 1.3$$

*In words:* if every lock belongs to a running transaction, the ratio is 1.0 and all is well. When blocked transactions hold more than about a quarter of all locks (ratio 1.3), the system is about to thrash, and in their simulations that threshold barely depended on transaction length or access pattern.

The algorithm has two halves:

- **Admission.** A new transaction starts at once if the ratio is below 1.3; otherwise it waits, and waiting transactions are reconsidered at every commit or abort.
- **Cancellation.** At each lock wait, if the ratio is above 1.3, cancel transactions that are blocked *and* block others, cheapest first by (locks held × prior restarts), until the ratio falls below 1.3. Admission alone, without cancellation, did no better than a fixed MPL.

*Worked example.* Eight transactions are in the system. Five are running and hold 60 locks; three are blocked and hold 24.

$$\frac{L}{A} = \frac{60 + 24}{60} = 1.40 > 1.3$$

New arrivals wait. One blocked transaction holds 12 locks, blocks two others and has never restarted; cancelling it gives $\frac{72}{60} = 1.20$, so admission resumes. On a stock-trading trace from Union Bank of Switzerland, this adaptive method beat the best fixed MPL (45) by about 1.5 times on mean response time and 1.8 times at the 90th percentile; the effective MPL wandered between 1 and 50 during the run.

Modern distributed SQL databases mostly use [[MVCC and Version Garbage Collection|MVCC]] and optimistic or wound-wait schemes rather than plain 2PL, but the lesson survives: CockroachDB bumps the priority of transactions that hold locks so they finish and release them sooner ([[#Who Goes First|Who Goes First]]).

### Slots and Tokens

*There are two ways to meter a resource: cap how many things use it at once (slots), or cap how fast work is let in (tokens). Which one fits depends on whether you can see when the work is finished.*

| | **Slots** (concurrency limit) | **Tokens** (rate limit) |
|---|---|---|
| Rule | At most $k$ in flight; one leaves, one enters | Admit while tokens remain; tokens refill at rate $r$ |
| Needs | A clear moment when the work ends | An estimate of what each unit costs |
| Self-correcting? | Yes: slow work holds its slot longer, so fewer start | Only if $r$ is fed back from a health signal |
| Fits | CPU work on a KV request; MongoDB storage transactions | LSM writes whose cost comes later; responses whose end is not observable |
| Examples | CockroachDB KV CPU slots, MongoDB tickets, Snowflake `MAX_CONCURRENCY_LEVEL`, PgBouncer pool size | CockroachDB store-write tokens and elastic CPU tokens, TiDB RU buckets |

CockroachDB uses both on purpose: CPU slots for KV work, tokens for responses from KV and from distributed SQL "because the end of DistSQL processing is not observable", and rate-shaping tokens for writes "because compaction and flushing continue after a write completes" ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)). Token buckets themselves, and request-rate limiting at the edge, are covered in [[Rate Limiting]] and [[Multi-Tenant Storage QoS#Token Buckets and Burst Credits|Token Buckets and Burst Credits]].

### Signals a Database Can Admit On

*The hard part is not the queue; it is knowing when the resource behind it is actually full. Each system picked a signal that means "overloaded" for its bottleneck.*

| Signal | What it reveals | Used by |
|---|---|---|
| Runnable goroutines per CPU | CPU run queue is backing up | CockroachDB KV slots (threshold 32 per CPU) |
| Goroutine scheduling latency (p99) | Foreground work is waiting to be scheduled, even when the run queue looks short | CockroachDB elastic CPU (target 1 ms) |
| LSM level-0 file count, sub-levels, read amplification, flush throughput | Storage engine is falling behind on compaction | CockroachDB store-write tokens |
| Follower flow tokens | A replica cannot absorb writes as fast as the leader sends them | CockroachDB replication admission control |
| Measured throughput as concurrency changes | Whether more concurrency still buys more work | MongoDB throughput probing |
| Replication lag, threads running, load average | A shard or its replicas are struggling | Vitess tablet throttler |
| Conflict ratio | Lock thrashing is near | Mönkeberg and Weikum |
| Predicted response time vs SLO | An admitted query will miss its objective anyway | LinkedIn Bouncer |
| Elapsed time, keys processed, RUs used by one query | One query is a runaway | TiDB runaway queries |

Signals can mislead. Cockroach Labs found that runnable goroutines per processor stayed low and noisy while foreground latency was high during backups, so that signal could not protect against them; scheduling latency could ([Sharif, 2022](https://www.cockroachlabs.com/blog/rubbing-control-theory/)). MongoDB warns that a low count of available tickets "does not indicate a cluster overload"; the number of queued operations does ([MongoDB docs](https://www.mongodb.com/docs/manual/core/wiredtiger.md)).

### Who Goes First

*Once work queues, order matters as much as the limit. Databases order by tenant, then priority, then age, and they patch the gaps where that order causes priority inversion.*

CockroachDB orders each queue by the tuple **(tenant, priority, transaction start time)** ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)):

1. **Tenant.** A top-level heap orders tenants by how many slots or tokens they currently hold, so a quiet tenant goes ahead of a busy one; each tenant has its own heap. This is coarse fair sharing; the general theory is in [[Resource Fairness]].
2. **Priority.** Within a tenant, higher priority goes first. Users set it per session with `default_transaction_quality_of_service` (`critical`, `regular` or `background`); `COPY` defaults to `background` ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)).
3. **Transaction start time.** Ties go to the older transaction, so one transaction's work on many nodes moves forward together instead of being shuffled on each.

**Priority inversion** is the classic trap: a low-priority transaction holds a lock that a high-priority one needs, then waits behind a medium-priority stream at admission, so the high-priority one waits indefinitely. CockroachDB bumps transactions that hold locks to high priority, and the docs note that critical cluster operations are always high priority. The cost is starvation: "lower-priority work can wait until it times out if higher-priority work consumes all resources."

## ***How We Got Here***
---
*Admission control began as multiprogramming limits in mainframe-era transaction processing, became a research question about lock thrashing in the late 1980s, and was rebuilt for distributed, multi-tenant, LSM-based databases from 2021 on.*

```mermaid
timeline
    title Database admission control
    1989-1992 : Half-and-Half load control for locking (Carey, Krishnamurthi, Livny)
              : Conflict-ratio load control, threshold 1.3 (Mönkeberg and Weikum)
    2006 : How low can the MPL go (Schroeder et al., ICDE)
    2021-2022 : CockroachDB admission control (v21.2), epoch-LIFO and tenant fairness (v22.1)
              : Elastic CPU tokens for backups (Dec 2022)
    2023 : MongoDB 7.0 throughput-probing tickets
         : TiDB v7.2 runaway queries
         : LinkedIn Bouncer, response-time admission
    2024 : CockroachDB 23.2 replication flow control
         : MongoDB 8.0 ingress admission queue
    2025-2026 : CockroachDB v25.1 paced catch-up, v26.2 elastic imports and backfills
              : MongoDB 8.3 heuristic deprioritization, 9.0 transaction cap
```

- **1980s to 1992, thrashing theory.** Database researchers showed that a fixed MPL is either too low for light workloads or too high for contended ones, and proposed adaptive load control driven by blocking (Half-and-Half) and by the conflict ratio ([Mönkeberg and Weikum](https://www.vldb.org/conf/1992/P432.PDF)), which credits Tay's earlier analytical work with first suggesting a universal threshold.
- **2006, external scheduling.** Schroeder et al. showed a low MPL costs little throughput and lets an external queue enforce priorities ([ICDE 2006](https://www.cs.cmu.edu/~harchol/Papers/icde06.pdf)).
- **2010s, the front door.** Most production systems relied on connection limits and poolers ([[#Connections, Pools and Warehouse Queues|Connections, Pools and Warehouse Queues]]) plus fixed concurrency: MongoDB's WiredTiger gave out a fixed number of read and write tickets, 128 each by default before 7.0 ([Percona, 2025](https://www.percona.com/blog/customizing-the-new-mongodb-concurrency-algorithm/)). GitHub's *freno* throttled background jobs on MySQL replica lag; Vitess's tablet throttler grew out of it ([Vitess docs](https://vitess.io/docs/reference/features/tablet-throttler/)).
- **2021 to 2022, admission control inside a distributed SQL database.** CockroachDB added per-node admission queues for CPU and store writes in v21.2 and tenant fairness, epoch-LIFO and more in v22.1 ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)), then a feedback-controlled CPU budget for elastic work ([Sharif, Dec 2022](https://www.cockroachlabs.com/blog/rubbing-control-theory/)). Its serverless offering needed this for tenant isolation ([[Serverless Databases]]).
- **2023 to 2024, everyone else.** MongoDB 7.0 made ticket counts dynamic ([SERVER-73460](https://jira.mongodb.org/browse/SERVER-73460)); TiDB added runaway-query handling to its resource groups ([TiDB docs](https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/)); CockroachDB 23.2 added replication flow control; MongoDB 8.0 added an ingress queue ([8.0 release notes](https://mongodb.com/docs/v8.0/release-notes/8.0)).
- **2025 to 2026, background work and retries.** The focus shifted to keeping bulk jobs from hurting foreground latency and to stopping clients from retrying into an overloaded node ([[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*A modern database stacks several admission points, from connection limits at the front to replication flow control at the back. Each one guards a different resource with a different signal.*

### The Layers of Admission

*Work passes several gates on the way in. Each gate is cheap to pass when healthy and each one protects the next.*

```mermaid
flowchart TD
    C[Client connections] --> P["Connection cap or pooler<br/>PgBouncer pool size, max connections per gateway"]
    P --> I["Ingress queue<br/>MongoDB 8.0+ ingress admission, request rate limiter"]
    I --> G["Statement and tenant budget<br/>TiDB RU groups and runaway-query rules, Snowflake concurrency level"]
    G --> CPU["CPU admission<br/>CockroachDB KV slots, MongoDB tickets, elastic CPU tokens"]
    CPU --> W["Storage write admission<br/>tokens from LSM level-0 health, disk bandwidth"]
    W --> R["Replication admission<br/>flow tokens per follower, Vitess lag throttler"]
    R --> D[(Storage engine and replicas)]
```

The outer gates are cheap but blind: a connection cap does not know which connection is running a 10-minute scan. The inner gates know the cost of each unit of work but sit after the database has already parsed and planned it. Real systems need both.

### CockroachDB CPU Slots and Queue Ordering

*KV work gets a slot before it may run. The number of slots rises and falls with how crowded the Go run queue is, so queueing happens in admission control, where order can be chosen, instead of in the scheduler.*

From [Bhola (2022)](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/):

- **Slot count is adaptive, not the CPU count.** KV work can block on I/O, locks or latches, so a fixed slot-per-core count would leave CPU idle. Every millisecond, CockroachDB checks runnable goroutines per CPU against a threshold $R$; slots grow additively while below it and shrink additively while above it. $R = 32$ "works acceptably for most workloads". A higher $R$ keeps CPU busier but leaves more queueing in the Go scheduler, where it cannot be prioritized.
- **Grant chaining.** Rather than waking many waiters at once, each admitted goroutine, once it starts running, grants the next waiter. The Go scheduler thus paces admissions itself and bursts are avoided.
- **A hierarchy of queues.** KV-storage CPU sits below queues for responses from KV and from DistSQL. A higher-level queue admits only when the one below it is empty, which pushes back on SQL processing when KV is the bottleneck.
- **Cost.** Heap operations are $O(\log N)$ and admission control costs under 1% of CPU.

Admission is per node. The v26.3 docs list what goes through it: SQL queries (CPU, and storage writes on leaseholders and followers), bulk imports, `COPY` and deletes including row-level TTL, backups and restores, schema-change backfills, follower replication, Raft log writes, changefeeds and intent resolution. Client connections themselves are not admission-controlled ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)).

### Write Tokens From LSM Health

*Writes are let in at the rate the storage engine is actually able to compact them, not the rate the memtable can swallow them.*

Each store has its own write queue, because one disk may be overloaded while another on the same node is idle. The overload signal is LSM health: the file count and number of sub-levels in level 0 of the Pebble engine, plus flush throughput from memory to L0 ([St. John, 2024](https://www.cockroachlabs.com/blog/admission-control-unexpected-overload/)). The target is to keep read amplification at or below a threshold that defaults to 20; when limiting is needed, byte tokens are computed from "bytes added to the system and bytes compacted out of L0" ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)). How LSMs accumulate L0 debt is in [[LSM Trees]].

*Illustration (our simplification, not CockroachDB's exact formula):* suppose L0 is above its sub-level threshold, and over the last interval compactions moved 300 MiB out of L0 while writes added 450 MiB. Admitting writes at the drain rate, about 300 MiB per interval, stops L0 from growing; admitting a little less lets it shrink. Once L0 is healthy again, tokens become effectively unlimited, so bursts pass freely when there is no debt. The point of tokens rather than slots: the 450 MiB of writes had all *finished* from the client's point of view, so a concurrency limit would never have noticed the debt.

v26.3 adds disk-bandwidth controls on top, all in Preview: `kvadmission.store.provisioned_bandwidth` paces background writes within a disk's provisioned bandwidth, and snapshot-ingest bandwidth control limits rebalancing snapshots, with a guaranteed minimum rate so other elastic work cannot starve them ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control); [v26.2 release notes](https://docs.cockroachlabs.com/docs/releases/v26.2)). Per-tenant IO cost models are covered in [[Multi-Tenant Storage QoS]].

### Epoch-LIFO

*Under deep queues FIFO serves only expired work, but plain LIFO breaks transactions that span nodes. Epoch-LIFO groups transactions by start-time epochs, so every node agrees on which transactions are "newest" without talking to each other.*

Two failures to avoid:

- **FIFO under overload.** If the queue is longer than client deadlines, every request reaches the front after its client has given up. Goodput goes to zero. (Facebook's adaptive LIFO for RPC queues is the single-server version of the fix; see [[Queueing Theory for Systems#Admission Control and Queue Management|Admission Control and Queue Management]].)
- **LIFO in a distributed database.** A transaction touches several nodes over its lifetime. On each node, its *later* requests are never the newest arrivals, so each node keeps preferring other, newer transactions. Every transaction gets partly done and few finish.

**Epoch-LIFO** ([Bhola, 2022](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/)): cut time into epochs by *transaction start time*. Work from the open epoch waits; once an epoch closes (its end plus a grace period has passed), it becomes eligible, and closed epochs are served in LIFO order, newest first. Because every node uses the transaction's own start timestamp, all nodes put a given transaction in the same epoch and favour the same set of transactions, with no coordination beyond partly synchronized clocks ([[Time and Clocks]], [[Clock Synchronization]]).

$$\text{epoch}(T) = \left\lfloor \frac{\text{start}(T)}{100\ \text{ms}} \right\rfloor, \qquad \text{epoch } e \text{ eligible once } \text{now} \ge (e+1) \cdot 100\ \text{ms} + 5\ \text{ms}$$

*Worked example* (our illustration, using the post's parameters: 100 ms epochs, 5 ms grace, 1 s client deadlines, about 10 ms of work per transaction when idle). A backlog has built up on nodes A and B. Transaction T7 starts at 1,230 ms and needs work on both nodes; T3 started at 410 ms and also needs both.

| | T3 | T7 |
|---|---|---|
| Epoch | 4 | 12 |
| Eligible from | 505 ms | 1,305 ms |
| Under plain FIFO at time 1,310 ms | first in line on A and B, but 900 ms old: likely to miss its 1 s deadline mid-flight | waits behind the whole backlog and expires too |
| Under epoch-LIFO at time 1,310 ms | waits (older epoch) | epoch 12 is the newest closed epoch on **both** A and B, so both serve T7 next and it finishes about 1,320 ms |

T3 may now time out, but the system finishes a steady stream of whole transactions instead of starting many and finishing none. Worst-case added latency in the post's example is about 115 ms (one epoch plus grace plus the work). CockroachDB switches each (tenant, priority) queue between FIFO and epoch-LIFO based on its observed maximum queueing delay, so the scheme only applies under overload. The measured effect: p50 latency fell from 671 ms to 96 ms and p75 from 1 s to 184 ms, while p99 rose, a deliberate trade.

### Elastic CPU for Background Work

*Backups and imports are allowed only a share of CPU, handed out as 100 ms grants of CPU time. A controller shrinks that share whenever foreground work starts waiting to be scheduled.*

Why slots did not work for bulk work: latency impact appeared with just three concurrent backup requests, static per-node rate limits were impossible to set for every machine and load, and runnable goroutines per CPU stayed low while foreground latency suffered ([Sharif, 2022](https://www.cockroachlabs.com/blog/rubbing-control-theory/)). The fix, in three parts:

- **CPU-time tokens.** Elastic work must acquire CPU time before running and blocks when none is left. Grants are 100 ms; larger grants mean fewer interruptions but let one request hold a core too long (2 s was "too much"). Work yields itself when its slice is used up.
- **A utilization limit.** The token bucket refills at the elastic share of total CPU, with no burst capacity.
- **A feedback controller on scheduling latency.** The controller computes p99 goroutine scheduling latency over a 2.5 s window against a 1 ms target. Above target, the limit drops by two steps; below target with elastic work waiting, it rises by one step; otherwise it decays toward a baseline. Each step is 0.1% per second, so it backs off twice as fast as it grows, with a floor to prevent starvation ([Taylor, Apr 2026](https://cockroachlabs.com/blog/goroutine-scheduling-elastic-admission-control-cockroachdb)).

$$\text{CPU-seconds of elastic work per second} = \text{share} \times \text{vCPUs}$$

*Worked example.* On an 8-vCPU node with the elastic share at 50%, elastic work may use at most $0.5 \times 8 = 4$ CPU-seconds per wall-clock second, that is 40 grants of 100 ms. If p99 scheduling latency then exceeds 1 ms, the share falls by 0.2 percentage points per second; after 10 seconds over target it is 48%, or 38.4 grants per second. If latency stays under target and a backup is waiting, it climbs back by 0.1 points per second.

Results: rangefeed catch-up scans that had pushed foreground p99 above 10 s brought it down to 60 ms ([Sharif, 2022](https://www.cockroachlabs.com/blog/rubbing-control-theory/)). For imports, adding cooperative yields kept scheduling delay under 200 µs at about 95% CPU, where it had been 30 to 50 ms, and a YCSB workload running beside the import peaked at 4 ms instead of rising from under 2 ms to several seconds, with under 1% overhead ([Taylor, 2026](https://cockroachlabs.com/blog/goroutine-scheduling-elastic-admission-control-cockroachdb)).

### Replication Admission Control

*A leader must not write faster than its followers can absorb. Foreground writes are paced to the quorum, background writes to the slowest replica.*

Before CockroachDB 23.2, replicated writes arriving at a follower counted against its write budget without being throttled, so a node that held follower replicas for many ranges could starve the writes of ranges it led ([St. John, 2024](https://www.cockroachlabs.com/blog/admission-control-unexpected-overload/)). Replication flow control gives the leader a budget of flow tokens per follower; when a follower falls behind and its tokens run out, the leader slows writes headed to it.

```mermaid
sequenceDiagram
    participant L as Leaseholder (leader)
    participant F1 as Follower 1 (healthy)
    participant F2 as Follower 2 (overloaded store)
    L->>F1: Raft entries (flow tokens deducted)
    L->>F2: Raft entries (flow tokens deducted)
    F1-->>L: admitted to storage, tokens returned
    Note over F2: store queue backed up, tokens not returned
    L->>L: F2 out of elastic tokens: pause elastic writes (backfill)
    L->>F1: regular writes continue at quorum pace (L + F1)
    F2-->>L: admitted later, tokens returned
```

The v26.3 docs give the policy: regular SQL writes are "paced at the rate of replica quorum", so one slow follower does not slow users; elastic (background) replication is paced at the slowest replica, so bulk work cannot bury it. From v25.1, when a follower returns after a disconnect, "the leader paces the entries it sends to the follower" instead of flooding it with every missed entry ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)). Slow-but-alive followers are a [[Gray and Fail-Slow Failures|fail-slow]] problem; how quorums tolerate them is in [[Replication]].

### MongoDB Tickets and Throughput Probing

*MongoDB limits how many storage-engine transactions run at once with read and write tickets, and since 7.0 it searches for the ticket count that gives the most throughput instead of using a fixed 128.*

- **Tickets.** Each operation needs a read or write ticket to enter the WiredTiger storage engine. Until 7.0 the counts were fixed, 128 each by default ([Percona, 2025](https://www.percona.com/blog/customizing-the-new-mongodb-concurrency-algorithm/)).
- **Throughput probing (7.0+).** The server probes the ticket count "in order to maximize throughput" ([SERVER-73460](https://jira.mongodb.org/browse/SERVER-73460)), starting from a much lower baseline than before, never exceeding 128 read and 128 write tickets, keeping reads and writes equal on a node, and allowing different nodes to settle on different values ([MongoDB docs](https://www.mongodb.com/docs/manual/core/wiredtiger.md)). The undocumented bounds `throughputProbingMinConcurrency` (default 4) and `throughputProbingMaxConcurrency` (default 128) exist; setting `storageEngineConcurrentReadTransactions` or `...WriteTransactions` caps the dynamic maximum. Public docs do not give the step sizes or probing interval.
- **Why lower is better under overload.** In Percona's test on a 4-CPU server with a cache-missing query storm, the default (max 128) held CPU at 100% with disk spikes above 10,000 IOPS; capping at 8 kept CPU under 50% and disks under 10,000 IOPS, with operations queued instead of running ([Percona, 2025](https://www.percona.com/blog/customizing-the-new-mongodb-concurrency-algorithm/)). This is Schroeder's low-MPL lesson again.
- **What to watch.** `serverStatus().queues.execution` reports `available`, `out` and `totalTickets` per read and write queue; queued operations, not low availability, signal overload.

MongoDB has since added an ingress queue at the network edge (8.0), automatic deprioritization of long-running operations and overload-aware retries (8.3), and transaction and memory caps (9.0); see [[#Where It Is Now|Where It Is Now]].

### TiDB Runaway Queries

*A resource group's RU budget limits a tenant on average. Runaway-query rules catch the single query that is about to eat that budget, and a watch list stops its repeats on sight.*

TiDB prices work in Request Units and gives each resource group a refill rate, a priority and optional burst mode; the RU model and its worked example are in [[Multi-Tenant Storage QoS#Databases, Admission Control and Request Units|Multi-Tenant Storage QoS]]. A *runaway query* is one that "consumes more time or resources than expected" ([TiDB docs](https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/)).

| Part | Options | Since |
|---|---|---|
| `QUERY_LIMIT` trigger | `EXEC_ELAPSED` (wall time; reads and writes), `PROCESSED_KEYS` (coprocessor keys; reads), `RU` (total RUs; reads) | v7.2.0 |
| `ACTION` | `DRYRUN` (log only), `COOLDOWN` (drop to lowest priority), `KILL`, `SWITCH_GROUP(name)` (v8.4.0+) | v7.2.0 |
| `WATCH` | `EXACT` (same SQL text), `SIMILAR` (same SQL digest), `PLAN` (same plan digest), with a `DURATION` | v7.3.0 |

```sql
CREATE RESOURCE GROUP IF NOT EXISTS rg1 RU_PER_SEC = 500
  QUERY_LIMIT=(EXEC_ELAPSED='60s', ACTION=COOLDOWN);
ALTER RESOURCE GROUP rg1
  QUERY_LIMIT=(EXEC_ELAPSED='60s', ACTION=KILL, WATCH=SIMILAR DURATION='10m');
```

*Worked example.* A dashboard sends `SELECT ... WHERE created_at > ?` that scans a whole table. At second 60 the first copy hits `EXEC_ELAPSED` and is killed with "Query execution was interrupted, identified as runaway query." Its SQL digest goes on the watch list for 10 minutes, so the next 200 refreshes with different literals are killed at admission instead of each burning 60 seconds of coprocessor time. Matches are kept for 7 days in `mysql.tidb_runaway_queries`.

The trigger is reactive: a query is only flagged after crossing a limit, which is why the docs suggest pairing `SWITCH_GROUP` with an explicit `QUERY WATCH` to confine known-bad queries from the start.

### Vitess Tablet Throttler

*In sharded MySQL, the thing to protect is often replica lag. Background jobs ask the throttler before each chunk of work and back off when lag passes 5 seconds.*

Vitess's throttler runs on each tablet and watches shard health ([Vitess docs](https://vitess.io/docs/reference/features/tablet-throttler/)):

- **Metrics and factory defaults.** Replication lag (`lag`, 5 s, measured across the shard), `threads_running` (100), `loadavg` per core (1.0), plus mysqld load, data-directory fill, InnoDB history list length and a custom query.
- **Cooperative checks.** A job identifies itself by name (`vreplication`, `online-ddl`, `tablegc`) and asks for advice before each batch; the throttler compares that app's metrics with their thresholds and answers OK or not. Operators can assign metrics per app, reject a set ratio of an app's checks, or exempt an app.
- **Users.** VReplication workflows such as MoveTables and Materialize, and Online DDL ([[Online Schema Change]]), the background jobs most likely to flood replicas.

Unlike CockroachDB's replication flow control, this throttles only cooperating background jobs; user traffic is not slowed. It is admission control for the *elastic* class only.

### Predicting Response Time, LinkedIn's Bouncer

*Instead of asking whether the server is busy, ask whether this query, admitted now, would meet its latency objective. If not, reject it now, while the client can still try elsewhere.*

Bouncer guards LIquid, LinkedIn's in-memory distributed graph database, where queries take milliseconds ([Xu and Colmenares, arXiv 2023](https://arxiv.org/html/2312.15123v1)). For each arriving query it estimates the mean queue wait from the queries already queued and their mean processing times, adds the p50 and p90 processing times for that query's *type* (from per-type histograms), and rejects the query if either estimate exceeds that type's SLO.

*Illustration (simplified; we assume 8 workers share the queue).* 40 queries are queued with mean processing time 2 ms, so the expected wait is about $40 \times 2 / 8 = 10$ ms. A query of type Q arrives whose histogram says p50 = 6 ms and p90 = 15 ms, and whose SLOs are 20 ms and 20 ms. Predicted p50 is 16 ms (fine) but predicted p90 is 25 ms, above its SLO, so Q is rejected at once. A cheap type with p90 = 4 ms would still be admitted, since 14 ms fits.

This lets cheap queries through while expensive ones are turned away, which risks starving the expensive types. Bouncer adds an *acceptance allowance* (each type is guaranteed a small share of admissions, 5% in the experiments) and probabilistic help for types with below-average acceptance; each adds only about 1 to 2% to total rejections. In experiments on LIquid, Bouncer rejected about 15 to 30% fewer queries than queue-length, queue-wait or accept-fraction policies, kept one query type near its SLOs at 108K QPS and above where queue-length and accept-fraction policies let its median run past 4 times its SLO, and cost 18 µs per decision on average.

### Connections, Pools and Warehouse Queues

*The oldest admission control is the cheapest: cap connections, and queue clients outside the database.*

- **Connection caps.** PostgreSQL-family databases dedicate a backend process per connection, so a pooler such as PgBouncer is the usual admission point: by default at most 20 server connections per user and database pair (`default_pool_size`) behind up to 100 client connections (`max_client_conn`), with clients waiting up to 120 s (`query_wait_timeout`) for a server connection before being disconnected ([PgBouncer docs](https://www.pgbouncer.org/config)). In transaction mode a server connection returns to the pool after each transaction, so the pool size is literally the MPL. How sharded Postgres deployments layer poolers and routers is in [[Sharded Postgres]].
- **CockroachDB** caps non-superuser connections per gateway with `server.max_connections_per_gateway`; past it clients get "sorry, too many clients already" (SQLSTATE 53300). Connections themselves are outside admission control ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)).
- **Analytic warehouses** admit whole queries against memory and compute. Snowflake's default `MAX_CONCURRENCY_LEVEL` is 8 per warehouse; lowering it gives each running query more resources but "can lead to more queries being placed in a queue", and `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` cancels queries that wait too long ([Snowflake docs](https://docs.snowflake.com/en/user-guide/performance-query-warehouse-max-concurrency)).

### Comparing the Designs

| System | Unit admitted | Resource | Signal | Order | Rejects early? |
|---|---|---|---|---|---|
| CockroachDB | KV request, write bytes, CPU time, Raft entries | CPU, store writes, elastic CPU, follower capacity | Runnable goroutines, L0 health, scheduling latency, flow tokens | Tenant, priority, start time; epoch-LIFO when deep | No: queues until the client's timeout |
| MongoDB | Storage-engine transaction (ticket), ingress request | Storage engine concurrency, network ingress | Measured throughput | Priority classes, deprioritization of long runners (8.3) | Yes for ingress limits and 9.0 transaction cap |
| TiDB | RU, single query | Tenant budget, runaway queries | RU bucket, per-query elapsed time, keys, RUs | Group priority | Kill, cooldown or watch-list rejection |
| Vitess | Background job batch | Replica lag, shard load | Lag, threads running, load average | Per app | Job pauses itself |
| LIquid (Bouncer) | Query | Latency SLO | Predicted response time per query type | Per type with allowance | Yes, on arrival |
| PgBouncer, Snowflake | Connection or query | Backends, warehouse slots | Pool or concurrency limit | FIFO | After a wait timeout |

## ***Where It Is Now***
---
*As of December 2026: admission control is on by default in the major distributed databases, the effort has moved to background jobs and to retries during overload, and cluster-wide early rejection is still missing.*

- **CockroachDB v26.2 (Apr 27, 2026) and v26.3.** Imports, index backfills and SST batching now integrate with elastic CPU control by default (`bulkio.import.elastic_control.enabled` and two siblings default to true); background jobs "more actively yield to foreground work"; snapshot ingestion gets a guaranteed minimum rate when disk-bandwidth admission is on; admission duration metrics switched to nanoseconds (a breaking change); v26.2.1 (May 2026) added disk-bandwidth token metrics to the Overload dashboard ([v26.2 release notes](https://docs.cockroachlabs.com/docs/releases/v26.2)). Disk-bandwidth controls remain in Preview in v26.3 ([docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)).
- **MongoDB 8.3 (May 4, 2026).** Execution control gained deprioritization: a heuristic, `heuristicDeprioritizationEnabled` (default true), demotes long-running operations by how often they have yielded ([SERVER-110397](https://jira.mongodb.org/browse/SERVER-110397)), with new `queues.execution` metrics for deprioritized and background tasks. Servers label overload errors `SystemOverloadedError`; `overloadAwareServerSelectionEnabled` lets retries avoid members that just returned one; internal mongos-to-mongod retries get configurable backoff and a retry token bucket (`shardRetryTokenBucketCapacity`); applications can be exempted from the ingress request rate limiter ([8.3 release notes](https://www.mongodb.com/docs/manual/release-notes/8.3.md)). This is the [[Reliability Patterns#Metastable Failures|metastable-failure]] lesson (retries sustain overload) built into the database.
- **MongoDB 9.0 (Sep 28, 2026).** The server caps concurrently open multi-document transactions from external clients at `maxConcurrentMultiDocumentTransactions` (default 10,000) and rejects more with `TooManyOpenTransactions`; a single query operation may now use at most 1 GB or 20% of server memory, whichever is greater ([9.0 release notes](https://www.mongodb.com/docs/manual/release-notes/9.0.md)). Earlier, 8.0 patch 8.0.30 (Sep 2026) had also limited active multi-document transactions ([8.0 release notes](https://mongodb.com/docs/v8.0/release-notes/8.0)).
- **TiDB.** Runaway queries and `SWITCH_GROUP` are mature; v9.0 added `QUERY WATCH REMOVE RESOURCE GROUP` to clear a group's watch list ([TiDB docs](https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/)). Runaway handling is not available on TiDB Cloud Starter or Essential.
- **Vitess v24** (current stable docs) keeps the lag-based throttler as the guard for VReplication and Online DDL and is retiring its HTTP check endpoint in favour of `vtctldclient CheckThrottler` ([Vitess docs](https://vitess.io/docs/reference/features/tablet-throttler/)).
- **Beyond databases.** LLM serving systems are rediscovering the same ideas, with KV-cache memory as the scarce resource and tokens as the unit ([[Fair LLM Serving]], [[Agent-Level Scheduling for LLM Workloads]]).

## ***Trade-offs & Open Problems***
---
*Each mechanism trades some throughput, tail latency or fairness for stability. The unsolved parts are cluster-wide decisions, cost estimation and the interaction with client timeouts and retries.*

| Choice | Gains | Costs |
|---|---|---|
| Low concurrency limit | Stable throughput, room to prioritize | Idle resources when work blocks on I/O or locks; long transactions block short ones |
| Adaptive limit from a health signal | Tracks changing capacity | Signal may lag or mislead (runnable goroutines during backups, MongoDB's "available" tickets) |
| Tokens for deferred cost | Catches LSM debt before reads suffer | Needs a cost model; delays writes that have already been "paid for" by clients |
| Strict priority | Critical work always runs | Starvation of low priority, until timeouts kill it |
| Epoch-LIFO | Median latency and goodput under overload | Higher p99; depends on synchronized clocks and bounded deadlines |
| Pacing to quorum | One slow follower doesn't slow users | That follower falls further behind and needs catch-up later |
| Early rejection (Bouncer, ingress caps) | Clients fail fast and retry elsewhere | Must predict cost; risks starving expensive query types |

Open problems:

- **Per-node decisions, cluster-wide work.** CockroachDB's docs list as a known limitation that there is "no mechanism to preemptively reject requests when work queues are long", and admission happens per node. A transaction admitted on its gateway can still queue for seconds on a hot follower. Epoch-LIFO coordinates ordering across nodes, not rejection.
- **Timeouts fight admission control.** Aggressive statement timeouts "can lead to low throughput" because work is abandoned partway through, after it has consumed resources on several nodes ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/admission-control)). Deadline propagation ([[Tail Latency and Hedging]]) would let queues drop work that cannot finish in time, but databases rarely receive client deadlines.
- **Retries feed overload.** A rejected or timed-out request is often retried immediately. MongoDB 8.3's overload labels, retry token buckets and server selection that avoids overloaded members are one answer; the general patterns are in [[Reliability Patterns]] and [[Rate Limiting]].
- **Knowing what work costs.** Slots ignore cost differences; RUs and token models need calibration per hardware generation; Bouncer needs per-type histograms that shift with data. [[Multi-Tenant Storage QoS]] covers the IO side of this problem.
- **Hidden queues.** Work still queues in places admission control does not see: the OS run queue, the network, lock wait queues and the storage engine's own write stalls. Each hidden queue is a place where priorities are lost.
- **Hot keys.** Admission control limits a node's total load; it cannot help when one row or range is the bottleneck. That needs splitting or caching ([[Hot Keys and Cache Stampedes]], [[Partitioning]]).
- **Fairness vs efficiency across tenants.** CockroachDB's tenant heap is coarse; strong isolation in a shared database needs fair queuing at every resource, which [[Resource Fairness]] and [[Serverless Databases]] discuss.

## ***Resources***
---
*Primary sources first: the Cockroach Labs engineering posts and docs, MongoDB and TiDB documentation, and the classic papers on multiprogramming levels and lock thrashing.*

**CockroachDB**
- Sumeer Bhola, [Here's how CockroachDB keeps your database from collapsing under load](https://www.cockroachlabs.com/blog/admission-control-in-cockroachdb/), June 2022: slots, tokens, queue ordering, epoch-LIFO, TPC-C results.
- Irfan Sharif, [Rubbing control theory on the Go scheduler](https://www.cockroachlabs.com/blog/rubbing-control-theory/), December 2022: elastic CPU tokens and the scheduling-latency controller.
- David Taylor, [Goroutine scheduling and elastic admission control](https://cockroachlabs.com/blog/goroutine-scheduling-elastic-admission-control-cockroachdb), April 2026: controller parameters and cooperative yielding for imports.
- Jon St. John, [Admission control in CockroachDB: how it protects against unexpected overload](https://www.cockroachlabs.com/blog/admission-control-unexpected-overload/), May 2024: CPU, storage and replication overload.
- [Admission control docs, v26.3](https://docs.cockroachlabs.com/docs/v26.3/admission-control); [What's new in v26.2](https://docs.cockroachlabs.com/docs/releases/v26.2).

**MongoDB**
- [WiredTiger storage engine: transaction concurrency](https://www.mongodb.com/docs/manual/core/wiredtiger.md).
- Pablo Claudino, [Customizing the new MongoDB concurrency algorithm](https://www.percona.com/blog/customizing-the-new-mongodb-concurrency-algorithm/), Percona, October 2025.
- [SERVER-73460](https://jira.mongodb.org/browse/SERVER-73460) (throughput probing), [SERVER-110397](https://jira.mongodb.org/browse/SERVER-110397) (heuristic deprioritization).
- Release notes: [8.0](https://mongodb.com/docs/v8.0/release-notes/8.0), [8.3](https://www.mongodb.com/docs/manual/release-notes/8.3.md), [9.0](https://www.mongodb.com/docs/manual/release-notes/9.0.md).

**TiDB, Vitess, others**
- [TiDB: manage runaway queries](https://docs.pingcap.com/tidb/dev/tidb-resource-control-runaway-queries/); [TiDB resource control with Request Units](https://docs.pingcap.com/tidb/dev/tidb-resource-control-ru-groups/).
- [Vitess tablet throttler](https://vitess.io/docs/reference/features/tablet-throttler/).
- [Snowflake: limiting concurrently running queries](https://docs.snowflake.com/en/user-guide/performance-query-warehouse-max-concurrency); [PgBouncer configuration](https://www.pgbouncer.org/config).

**Papers**
- Hao Xu and Juan A. Colmenares, [Admission Control with Response Time Objectives for Low-latency Online Data Systems](https://arxiv.org/html/2312.15123v1), LinkedIn, arXiv 2023: Bouncer.
- Axel Mönkeberg and Gerhard Weikum, [Performance Evaluation of an Adaptive and Robust Load Control Method for the Avoidance of Data-Contention Thrashing](https://www.vldb.org/conf/1992/P432.PDF), VLDB 1992: the conflict ratio.
- Michael Carey, Sanjay Krishnamurthi, Miron Livny, [Load Control for Locking: The "Half-and-Half" Approach](https://minds.wisc.edu/items/613d9d5c-c4e1-47ea-b5db-373893faffb1/full), Wisconsin TR 880, 1989 (PODS 1990).
- Bianca Schroeder, Mor Harchol-Balter, Arun Iyengar, Erich Nahum, Adam Wierman, [How to Determine a Good Multi-Programming Level for External Scheduling](https://www.cs.cmu.edu/~harchol/Papers/icde06.pdf), ICDE 2006.

## ***Related Notes***
---
*Admission control inside the database sits between generic overload handling, per-tenant fairness and the storage engine whose health it watches.*

- [[Queueing Theory for Systems]] — Little's law, goodput, CoDel, adaptive LIFO and concurrency limits in general form.
- [[Reliability Patterns]] — Load shedding, priorities, retries and metastable failures at the service level.
- [[Rate Limiting]] — Token buckets and request-rate limits at the edge, the outer layer before database admission.
- [[Multi-Tenant Storage QoS]] — IO cost models, mClock, IOCost and the TiDB RU worked example.
- [[Resource Fairness]] — Fair queuing and fair shares among tenants and jobs.
- [[LSM Trees]] — Level-0 debt, read amplification and write stalls that store-write tokens watch.
- [[Write-Ahead Logging]] — Where a write is acknowledged before its storage cost is paid.
- [[Serverless Databases]] — Tenant isolation through admission control and CPU limits in shared clusters.
- [[Distributed SQL]] — The systems (CockroachDB, TiDB, Spanner-style designs) that need per-node admission.
- [[Raft]] — The replication protocol whose followers replication flow control protects.
- [[Replication]] — Quorums and how slow replicas are tolerated.
- [[Gray and Fail-Slow Failures]] — Slow-but-alive nodes, the failure mode flow control contains.
- [[Online Schema Change]] — Backfills and copy jobs that Vitess and CockroachDB throttle.
- [[Change Data Capture]] — Changefeeds and rangefeeds, elastic work under CPU control.
- [[Tail Latency and Hedging]] — Deadlines, hedged requests and the tail cost of queueing.
- [[Time and Clocks]] — The partly synchronized clocks epoch-LIFO relies on.
- [[Hot Keys and Cache Stampedes]] — Single-key overload that admission control cannot fix.
- [[Fair LLM Serving]] — The same admission and fairness problems with KV cache and tokens.
- [[KV Cache Serving as a Distributed Cache]] — Admitting by the scarce resource (KV-cache budget) to break a metastable eviction loop in agent serving.
- [[Agent-Level Scheduling for LLM Workloads]] — Scheduling whole programs of dependent calls, the LLM analog of epoch-LIFO's whole-transaction ordering.
- [[CPU Scheduling]] — The OS scheduler that admission control works around.
