---
tags:
  - distributed-systems
  - virtual-actors
  - actor-model
  - orleans
  - durable-objects
  - auto-sharding
  - infrastructure
status: complete
sources:
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf
  - https://www.microsoft.com/research/publication/orleans-distributed-virtual-actors-for-programmability-and-scalability/
  - https://microsoft.com/en-us/research/wp-content/uploads/2011/10/socc125-print.pdf
  - https://www.microsoft.com/en-us/research/publication/optimizing-distributed-actor-systems-for-dynamic-interactive-services/
  - https://learn.microsoft.com/dotnet/orleans/host/grain-directory
  - https://learn.microsoft.com/dotnet/orleans/grains/grain-persistence
  - https://learn.microsoft.com/dotnet/orleans/migration-guide
  - https://github.com/dotnet/orleans/pull/8877
  - https://github.com/dotnet/orleans/releases
  - https://en.wikipedia.org/wiki/Orleans_(software_framework)
  - https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/
  - https://docs.dapr.io/developing-applications/building-blocks/actors/_print/
  - https://docs.dapr.io/concepts/dapr-services/placement/
  - https://pkg.go.dev/github.com/dapr/dapr/pkg/placement/raft
  - https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/index.md
  - https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three
  - https://blog.cloudflare.com/sqlite-in-durable-objects
  - https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/index.md
  - https://developers.cloudflare.com/durable-objects/release-notes/index.md
  - https://developers.cloudflare.com/changelog/post/2026-07-09-restrict-new-kv-backed-namespaces/
  - https://doc.akka.io/libraries/akka-core/current/typed/cluster-sharding.html
  - https://www.infoq.com/news/2022/09/akka-no-longer-open-source/
  - https://docs.restate.dev/foundations/services
  - https://arxiv.org/pdf/1008.1459
  - https://blog.cloudflare.com/durable-objects-open-beta/
  - https://pekko.apache.org/docs/pekko/1.1/typed/index-cluster.html
  - https://endoflife.ai/dapr/1.19
  - https://newreleases.io/project/github/dotnet/orleans/release/v10.4.0
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Actors in One Paragraph|Actors in One Paragraph]]
    - [[#What Makes an Actor Virtual|What Makes an Actor Virtual]]
    - [[#Single Activation Is a Lease Problem|Single Activation Is a Lease Problem]]
    - [[#Worked Example: A Duplicate Grain and a Stale Write|Worked Example: A Duplicate Grain and a Stale Write]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Life of One Call|The Life of One Call]]
    - [[#Finding an Actor: Directory vs Hash Table|Finding an Actor: Directory vs Hash Table]]
    - [[#Placement and Moving Actors|Placement and Moving Actors]]
    - [[#Turns, Reentrancy and Gates|Turns, Reentrancy and Gates]]
    - [[#State, Timers and Reminders|State, Timers and Reminders]]
    - [[#Durable Objects: Single Activation by Quorum|Durable Objects: Single Activation by Quorum]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A virtual actor is a named, stateful object that always "exists" logically; the runtime creates an in-memory copy on first use, routes every call for that name to it, and removes it when idle. That makes it auto-sharding at the granularity of one object: placement, failover and load spreading come free, and the hard part moves into keeping exactly one copy alive.*

- **The idea.** Orleans (Microsoft Research, paper 2014) named the abstraction: an actor is "purely logical" and "always exist[s], virtually"; the runtime makes in-memory instances, called *activations*, on demand and may put them in "different locations at different times" ([Bernstein et al., MSR-TR-2014-41](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)).
- **Why people use it.** It is the shortest path to a stateful middle tier: one object per player, cart, chat room or device, each single-threaded, each addressed by name, with no shard map in application code. Halo 4's presence and statistics services ran on it ([Orleans paper §4](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)).
- **Three families in late 2026.**
    - *Directory-based* ([[#Finding an Actor: Directory vs Hash Table|Orleans]]): a distributed directory records where each activation lives, so placement is free-form and actors can be moved one at a time.
    - *Hash-based* (Dapr actors, Akka Cluster Sharding): a control plane publishes a hash table or shard map; an actor lives wherever its key hashes.
    - *Platform objects* (Cloudflare Durable Objects): one globally named object per key with storage attached, and single-instance enforced by a storage quorum.
- **The catch.** "Exactly one activation" is a [[Leases and Fencing|lease]] problem. Orleans' default directory chose availability and "allows occasional duplicate activations during cluster instability" ([grain directory docs](https://learn.microsoft.com/dotnet/orleans/host/grain-directory)); safety then rests on storage-level fencing (ETags). Durable Objects instead refuses to start a replacement until a 3-of-5 follower quorum has stopped confirming the old instance's writes ([Cloudflare, Sept 2024](https://blog.cloudflare.com/sqlite-in-durable-objects)).

## ***The Problem***
---
*Interactive services want state in memory next to the code, but a cluster of machines that fail and restart makes "which server holds user 42?" a distributed systems question. Virtual actors answer it once, in the runtime.*

The classic web stack keeps the middle tier stateless and pushes every read and write to a database or cache. That is simple, but for chatty, per-entity workloads (a game session, a device twin, a shopping cart, a collaborative document) every request pays a storage round trip and the database absorbs all the contention. The Orleans authors framed it as needing "high throughput, low latency, and high availability," which a stateless three-tier design makes hard ([MSR-TR-2014-41 abstract](https://www.microsoft.com/research/publication/orleans-distributed-virtual-actors-for-programmability-and-scalability/)).

Keeping the state in memory in the middle tier raises four questions every team otherwise answers by hand:

| Question | Hand-rolled answer | What goes wrong |
|---|---|---|
| Which server owns entity *k*? | Static [[Partitioning\|hash partitioning]] or a shard map | Hot entities, rebalancing on every deploy ([[Auto-Sharding]]) |
| What if that server dies? | Failure detector plus reassignment | Two servers think they own *k* (split brain) |
| How do concurrent requests to *k* not corrupt it? | Locks | Deadlocks, lock contention |
| When is in-memory state dropped? | LRU, TTLs | Memory leaks or cold-cache storms ([[Hot Keys and Cache Stampedes]]) |

Classic actor frameworks (Erlang, early Akka) solved the third question, one mailbox per actor, but left the first two to the developer, who had to create, place, supervise and kill actors explicitly. Orleans' complaint was exactly this: popular actor platforms "leave many distributed systems problems to developers" ([MSR-TR-2014-41](https://www.microsoft.com/research/publication/orleans-distributed-virtual-actors-for-programmability-and-scalability/)).

## ***Foundations***
---
*Three ideas carry the rest of the note: actors serialize access to their own state, virtual actors make lifecycle and location the runtime's job, and the single-activation promise is only as strong as the ownership protocol and fencing underneath it.*

### Actors in One Paragraph

An actor is a unit of computation with private state and a mailbox. It reacts to one message at a time: it can change its own state, send messages to actors it knows, and create new actors. Nothing else can touch its state, so there are no locks. Carl Hewitt introduced the model in 1973 and summarizes it in [Actor Model of Computation (arXiv 1008.1459)](https://arxiv.org/pdf/1008.1459). Cloudflare describes each Durable Object in the same terms: it receives messages, runs logic single-threaded, and sends messages out ([Cloudflare docs](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/index.md)).

### What Makes an Actor Virtual

The Orleans paper lists four properties ([§2.1](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)):

| Property | Paper's words | Plain meaning |
|---|---|---|
| Perpetual existence | actors "always exist, virtually" | You never create or destroy one; you just call `GetGrain<IPlayer>(42)` |
| Automatic instantiation | the runtime "automatically creates in-memory instances … called activations" | First call activates it; idle ones are collected |
| Location transparency | "may be instantiated in different locations at different times" | Callers hold a name, not an address |
| Automatic scale-out | single activation by default, or "stateless worker" with "many independent activations … on-demand" | Stateful actors get one copy; stateless helpers get as many as load needs |

The consequence: a virtual-actor runtime is an [[Auto-Sharding|auto-sharder]] whose shard is one object. Its two maps are the same two maps every auto-sharder has: membership (which servers are alive) and assignment (which server holds which key).

### Single Activation Is a Lease Problem

The promise users want is:

$$
\forall\, k,\ \forall\, t:\quad \big|\{\, s \in \text{Servers} : s \text{ hosts an activation of } k \text{ at } t \,\}\big| \le 1
$$

*Reading:* at no instant do two servers both run actor $k$. This is the same invariant as "at most one lease holder", and the same impossibility applies: a server that is paused or cut off cannot know it has lost ownership, so the invariant cannot hold in real time under asynchrony without bounded clocks ([[Leases and Fencing]], [[Failure Models]]).

Real systems therefore pick one of two weaker promises:

1. **Eventual single activation plus fencing.** Allow brief duplicates; make every durable write carry a version (an ETag), so the stale copy's writes fail. Orleans' default. In the paper's words: "In failure-free times, Orleans guarantees that an actor only has a single activation," and under failures "two activations of the same actor [may be] registered in two different directory partitions"; once membership settles, one is dropped. "We made this tradeoff in favor of availability over consistency" ([§3.9](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)).
2. **Strict single activation by quorum.** Do not start a new copy until a quorum has promised to reject the old one. Durable Objects (see [[#Durable Objects: Single Activation by Quorum|below]]) and Orleans' newer strongly consistent directory take this route, paying availability during failures.

What callers actually observe is the *durable* invariant: every committed state change for $k$ comes from a single linear history. Duplicates that cannot commit are harmless to state, though they can still send duplicate messages to the outside world.

### Worked Example: A Duplicate Grain and a Stale Write

Three Orleans silos, A, B, C. Grain `Cart/7` is active on A with stored ETag `e5`.

1. **t = 0 s.** A partition isolates A. B and C stop hearing A's heartbeats.
2. **t = 0 to 90 s.** A keeps serving `Cart/7` to clients still connected to it. Orleans 9 lowered default failure detection from 10 minutes to 90 seconds ([migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide)), so this window is no longer long, but it exists.
3. **t = 30 s.** `Cart/7`'s directory entry lived in A's directory partition. B and C, no longer hearing A, hash that partition to C, which has no entry. A client connected to B calls `Cart/7`, so B activates a second copy, registers it with C, and reads state with ETag `e5`. Two activations now sit in two different directory partitions, the case the paper describes.
4. **t = 31 s.** B adds an item and writes: `UPDATE … WHERE etag = 'e5'` succeeds, new ETag `e6`.
5. **t = 40 s.** A (still isolated from silos but able to reach storage) removes an item and writes with ETag `e5`. Storage rejects it; Orleans surfaces `InconsistentStateException`, which the docs define as the fault for "an `Etag` constraint violation" ([grain persistence](https://learn.microsoft.com/dotnet/orleans/grains/grain-persistence)).
6. **t ≈ 90 s.** Membership declares A dead; a silo declared dead "will shut itself down even if the failure was just a temporary network issue" ([paper §3.8](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)). One copy remains.

Stored history is `e5 → e6`, a single line. But A's client saw "item removed" succeed in memory before the failed write, unless the grain awaited `WriteStateAsync` before replying. Fencing protects storage; only write-before-reply (or Durable Objects' output gates) protects what clients are told.

## ***How We Got Here***
---
*Actors date to 1973, cluster actors to Erlang and Akka, and the "virtual" step to Orleans at Microsoft Research around 2010 to 2014. Since 2020 the idea has spread into sidecars (Dapr), edge platforms (Durable Objects) and durable-execution engines (Restate).*

```mermaid
timeline
    title From actors to virtual actors
    1973 : Hewitt's actor model
    2011 : "Orleans - Cloud Computing for Everyone" (SoCC) : Halo services in production
    2014 : Orleans virtual-actors tech report (MSR-TR-2014-41)
    2015 : Orleans open-sourced (MIT)
    2016 : ActOp - communication-aware actor placement (EuroSys)
    2020 : Cloudflare Durable Objects announced
    2021 : Durable Objects input and output gates
    2022 : Akka moves to BSL 1.1
    2024 : SQLite storage in Durable Objects
    2025 : Durable Objects SQLite GA and free tier
    2026 : Orleans 10.x strongly consistent directory (preview) : Dapr 1.19 (October)
```

- **2011, Orleans at SoCC.** Bykov et al. introduced Orleans as a programming model for cloud services ([SoCC 2011 paper](https://microsoft.com/en-us/research/wp-content/uploads/2011/10/socc125-print.pdf)); production use in the Halo franchise's cloud services began around then ([Wikipedia](https://en.wikipedia.org/wiki/Orleans_(software_framework))).
- **2014, the virtual-actor paper.** Bernstein, Bykov, Geller, Kliot and Thelin named the abstraction and reported Halo 4 results: about 130,000 heartbeats per second on 25 servers, scaling almost linearly to 125 servers, with median latency about 6.5 ms at up to 19% CPU ([MSR-TR-2014-41 §5](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)).
- **2015, open source.** Orleans was released under the MIT license in January 2015 ([Wikipedia](https://en.wikipedia.org/wiki/Orleans_(software_framework))).
- **2016, placement gets smart.** ActOp (Newell et al., EuroSys 2016) moved Orleans actors to cut cross-server messages, reporting up to 75% lower p99 latency and up to 2× peak throughput ([MSR page](https://www.microsoft.com/en-us/research/publication/optimizing-distributed-actor-systems-for-dynamic-interactive-services/)). The same idea shipped in Orleans 8.2 as activation repartitioning ([PR #8877](https://github.com/dotnet/orleans/pull/8877)).
- **2020 to 2021, actors at the edge.** Cloudflare announced Durable Objects in September 2020 and opened the beta to all Workers subscribers in March 2021 ([open beta post](https://blog.cloudflare.com/durable-objects-open-beta/)); each name gets one object with attached storage. Kenton Varda's August 2021 post added input and output gates to make naive code correct ([Cloudflare blog](https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three)).
- **2022, licensing splits Akka.** Lightbend moved Akka from Apache 2.0 to the Business Source License 1.1, with production use paid above $25M revenue and a reversion to Apache 2.0 after three years ([InfoQ, Sept 2022](https://www.infoq.com/news/2022/09/akka-no-longer-open-source/)); the community fork is [Apache Pekko](https://pekko.apache.org/docs/pekko/1.1/typed/index-cluster.html).
- **2024 to 2026, storage moves into the actor.** Durable Objects embedded SQLite in the object's own thread (Sept 2024), made it GA with a free tier (April 2025), and stopped most accounts creating key-value-backed classes (July 2026) ([release notes](https://developers.cloudflare.com/durable-objects/release-notes/index.md); [changelog](https://developers.cloudflare.com/changelog/post/2026-07-09-restrict-new-kv-backed-namespaces/)).

## ***How It Works***
---
*Every runtime does the same five jobs: map a name to a server, activate on first call, run one turn at a time, persist and fence state, and deactivate or move idle actors. They differ mainly in how the name-to-server map is kept consistent.*

### The Life of One Call

```mermaid
sequenceDiagram
    participant C as Caller
    participant S1 as Silo 1 (caller's silo)
    participant D as Directory partition (hash of key)
    participant S2 as Silo 2
    participant DB as State store
    C->>S1: Player/42.Join()
    S1->>S1: local directory cache miss
    S1->>D: lookup Player/42
    D-->>S1: not registered
    S1->>S2: place on Silo 2 (placement strategy)
    S2->>D: register Player/42 at Silo 2
    D-->>S2: ok (or "already at X": forward there)
    S2->>DB: read state (ETag e1)
    S2->>S2: OnActivateAsync, then run turn
    S2-->>C: result
    Note over S1,S2: later calls hit S1's cache and go straight to S2
```

Orleans' directory cache matters more than the diagram suggests: the paper reports "cache hit rates of well over 90% in our production services" ([§1](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)), so most calls are one hop.

### Finding an Actor: Directory vs Hash Table

| | Orleans (directory) | Dapr (hash table) | Akka Cluster Sharding (shard map) |
|---|---|---|---|
| What is stored | Actor → silo, per activation | Actor type → hosts, as a consistent hash ring | Shard → node; actor → shard by hash |
| Where | One-hop DHT partitioned across silos ([paper §3.2](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)); pluggable Redis, Azure Table or ADO.NET since 3.2 ([docs](https://learn.microsoft.com/dotnet/orleans/host/grain-directory)) | Computed by the Placement service, kept in a Raft-replicated state machine ([dapr/pkg/placement/raft](https://pkg.go.dev/github.com/dapr/dapr/pkg/placement/raft)), pushed to every sidecar ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)) | Coordinator state in a state store; regions host shards ([Akka docs](https://doc.akka.io/libraries/akka-core/current/typed/cluster-sharding.html)) |
| Placement freedom | Any silo, per actor | Fixed by hash | Per shard (guidance: about 10× as many shards as nodes; default 1000 shards) |
| Move one actor | Yes (live grain migration) | No; it moves when the ring changes | Only its whole shard |
| Cost | A directory entry per active actor | Tiny table; no per-actor metadata | Per-shard metadata |

The trade mirrors the one in [[Partitioning]] and [[Cluster Metadata and Routing]]: a per-object directory buys placement freedom with metadata and a lookup; hashing buys zero metadata with no freedom.

**Dapr in more detail.** The calling sidecar "hashes the actor type and id" and looks up the host in its cached partition table, so "the same partition (or service instance) is always called for any given actor id" ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)). When the table changes, "affected actors are deactivated and reactivated on their new hosts with their state intact" ([placement service](https://docs.dapr.io/concepts/dapr-services/placement/)). During a table update, a draining sidecar "delays its acknowledgement" (default deadline 30 s for the sidecar, 8 s for Placement), which is how Dapr stops old and new owners overlapping.

### Placement and Moving Actors

- **Where the first activation goes.** Orleans ships strategies such as random, prefer-local and resource-optimized; resource-optimized placement ("based on CPU and memory utilization") arrived in 8.0 and became the default in 9.2 ([migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide)). In Halo 4, stateless router actors were always local to the receiving server, while stateful actors were spread randomly ([paper §4.1](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)). Dapr places actors randomly by default for a uniform spread ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)). Durable Objects are created near where they are first requested ([Cloudflare docs](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/index.md)) and do not relocate afterwards ([[Locality-Aware Data Placement]]).
- **Moving actors that talk to each other.** Orleans' activation repartitioner (experimental, opt-in, 8.2+) samples which grains message which, keeps only the heaviest edges with a modified Space-Saving sketch, and has pairs of silos swap activations to cut cross-silo edges while a sigmoid rule bounds imbalance. Minimum edge cut is NP-hard, so it is approximate; the release notes report 30% to 110% throughput gains in initial tests ([PR #8877](https://github.com/dotnet/orleans/pull/8877)).
- **Moving actors for memory.** Orleans 9 added memory-based activation shedding, deactivating grains under memory pressure ([migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide)).

### Turns, Reentrancy and Gates

"Actor activations are single threaded and do work in chunks, called turns" ([paper §2.5](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)). By default a request runs to completion, including its `await`s, before the next starts; that is what removes locks, and it is also how two actors that call each other deadlock.

- **Reentrancy.** Orleans' `[Reentrant]` lets turns of different requests interleave at `await` points. Dapr turns reentrancy off by default and caps reentrant call depth at 32 ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)).
- **Durable Objects' gates.** Durable Objects are "single-threaded and cooperatively multi-tasked" ([docs](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/index.md)), so interleaving at `await` is the default. Two rules make that safe ([Varda, Aug 2021](https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three)):
    - *Input gate:* "While a storage operation is executing, no events shall be delivered to the object except for storage completion events." This stops the classic read-increment-write race.
    - *Output gate:* new outgoing messages "will be held back until the write has completed"; if the write fails, they become errors and the object restarts. This is the fix for step 5 of the [[#Worked Example: A Duplicate Grain and a Stale Write|worked example]]: no client hears "done" before the write is durable.

### State, Timers and Reminders

| | Orleans | Dapr | Durable Objects |
|---|---|---|---|
| State lives in | A storage provider; the grain decides when to call `WriteStateAsync` ([docs](https://learn.microsoft.com/dotnet/orleans/grains/grain-persistence)) | One transactional state store per app, flagged `actorStateStore: true` ([Dapr overview](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/)) | A private SQLite database inside the object, up to 10 GB ([release notes](https://developers.cloudflare.com/durable-objects/release-notes/index.md)) |
| Conflict guard | ETag; violation raises `InconsistentStateException` | Store-dependent | Single writer enforced by follower quorum |
| Idle removal | Activation collection | `actorIdleTimeout` 60 min, scanned every 30 s | Hibernates seconds after going idle; memory is reset |
| Wake later | Timers (in memory), reminders (persistent) | Timers (lost on deactivation), reminders (persisted via the Scheduler service) | Alarms API |

A long-standing duplicate-activation symptom showed up in timers: before Dapr 1.19, an actor's old host kept firing its timers after the actor moved, so "the actor ran twice once the timer was registered again on the new host"; from 1.19 the old host deletes them ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)).

### Durable Objects: Single Activation by Quorum

Durable Objects promise "there will only be one instance" per name ([2021 post](https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three)). The 2024 SQLite post explains how they hold that promise across failures ([Varda, Sept 2024](https://blog.cloudflare.com/sqlite-in-durable-objects)):

- On every commit, the Storage Relay Service sends the write-ahead log to **5 followers in 5 different data centers**; the write is confirmed, and the output gate opens, once **3** acknowledge.
- If the host becomes unreachable, Cloudflare "cannot start up a new instance … until we know for sure that the previous instance is dead". It asks the followers to stop confirming the old instance's writes; once **3 of 5** agree, the new instance may start.

$$
W + S > N \quad\text{with } N = 5,\ W = 3,\ S = 3
$$

*Reading:* any set of 3 followers that confirms a write and any set of 3 that has promised to refuse the old instance share at least one follower, so after the switch the old instance can never again get a write confirmed. This is quorum intersection from [[Flexible Quorums]] used as a fence, and it works without trusting clocks. *Example:* followers F1 to F5. The old instance's last write was acked by F1, F2, F3. The replacement collects stop-promises from F3, F4, F5. A further old write reaches F1 and F2 (2 acks), but F3 refuses, so it never reaches 3 and its output stays gated.

The price is availability: while a quorum of followers is unreachable, the object can neither confirm writes nor be replaced.

### The Systems Side by Side

| System | Unit | Location map | Single activation | Moves | Notes |
|---|---|---|---|---|---|
| Orleans | Grain | Per-grain DHT directory (or Redis, Azure Table, SQL); strongly consistent directory in preview | Eventual by default; strict with the new directory | Live migration, repartitioning, rebalancing | .NET; MIT licensed |
| Dapr actors | Actor (sidecar) | Raft-backed placement service, consistent hash ring | Turn-based per actor; drain handshake on table change | When the ring changes | Language-neutral via HTTP/gRPC; Dapr Workflow "builds on Dapr Actors" ([docs](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/)) |
| Akka / Pekko Cluster Sharding | Entity in a shard | Shard coordinator | "Each entity actor runs only at one place," but a downing strategy that splits the cluster can start duplicates ([docs](https://doc.akka.io/libraries/akka-core/current/typed/cluster-sharding.html)) | Whole shards | Not "virtual" by default; "remember entities" restarts them after moves |
| Cloudflare Durable Objects | Object | Platform-managed, by name | Strict, via 3-of-5 follower fence | Never after creation | Soft limit about 1,000 requests/s per object ([rules](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/index.md)) |
| Restate Virtual Objects | Keyed handler set | Restate's own log and partitions | "At most one handler with write access can run at a time per object key" ([docs](https://docs.restate.dev/foundations/services)) | Engine-managed | Durable execution plus K/V state; read-only "shared" handlers run concurrently |

## ***Where It Is Now***
---
*As of late November 2026, Orleans is on its 10.x line with a strongly consistent directory in preview, Dapr is at 1.19, and Durable Objects has standardized on SQLite storage. The direction everywhere is stronger single-activation guarantees and smarter placement.*

- **Orleans.** Orleans 10.0 shipped with a built-in dashboard and requires a fresh cluster rather than a rolling upgrade from 7.x ([migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide)). The strongly consistent in-cluster directory ("versioned range locks", 30 virtual nodes per silo) "prevents duplicate grain activations even during cluster instability" and is a preview "available starting with Orleans 10.0" ([grain directory docs, read Nov 2026](https://learn.microsoft.com/dotnet/orleans/host/grain-directory)); the migration guide lists stronger directory consistency under 9.0, so the feature appears to have been experimental since 9.0. Releases 10.2 (June 2026) and 10.3 (August 2026) added durable handoffs for distributed-directory rolling upgrades and journaling-based Durable Jobs ([releases](https://github.com/dotnet/orleans/releases)); 10.4, released about a month before this note, strengthened membership consistency across providers and added an S3 Express One Zone journal store ([v10.4.0 notes](https://newreleases.io/project/github/dotnet/orleans/release/v10.4.0)).
- **Dapr.** Dapr 1.19 was released on October 22, 2026, with patch 1.19.2 on November 19 ([endoflife.ai](https://endoflife.ai/dapr/1.19)); the docs show v1.20 in preview. 1.19 fixed duplicate timer firing after an actor moves ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/)). A Placement service that restarts or is briefly unreachable now "keeps the placement authority" when the Scheduler is in use ([placement docs](https://docs.dapr.io/concepts/dapr-services/placement/)).
- **Durable Objects.** SQLite-backed objects are GA (April 2025) with 10 GB per object and point-in-time recovery over 30 days; SQLite storage billing began January 2026; since July 9, 2026 accounts without existing key-value-backed classes cannot create them, as Cloudflare moves to SQLite as the single backend ([release notes](https://developers.cloudflare.com/durable-objects/release-notes/index.md); [changelog](https://developers.cloudflare.com/changelog/post/2026-07-09-restrict-new-kv-backed-namespaces/)). Objects still do not move after creation ([[Locality-Aware Data Placement#Where It Is Now|Locality-Aware Data Placement]]).
- **Akka.** Akka remains under BSL; the open-source line continues as Apache Pekko ([Pekko docs](https://pekko.apache.org/docs/pekko/1.1/typed/index-cluster.html)).
- **Pattern spread.** "Virtual object" keyed single-writer state is now a feature of [[Durable Execution|durable-execution]] engines (Restate) and workflow engines built on actors (Dapr Workflow), so many teams meet virtual actors without choosing an actor framework.

## ***Trade-offs & Open Problems***
---
*Virtual actors make the common case trivial and push the hard cases into four places: duplicate copies, hot actors, cross-actor consistency, and placement churn.*

- **Availability vs strict single activation.** Orleans' original choice was availability; Durable Objects chose consistency. Neither is free: duplicates need fencing on every write path (and some side effects, like a sent email, cannot be fenced), while a quorum fence blocks the object when the quorum is unreachable. See [[CAP and PACELC]].
- **One actor is one thread.** A hot actor (a global counter, a celebrity's feed) is capped by one core: Durable Objects documents a soft limit of about 1,000 requests per second per object and warns against "a single 'global' Durable Object" ([rules](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/index.md)). Remedies are the ones in [[Hot Keys and Cache Stampedes]]: shard the actor, use stateless workers for reads, or use mergeable state ([[CRDTs]]).
- **Transactions across actors.** Single-actor operations are atomic by construction; anything spanning two actors (move money between accounts) needs a protocol. Orleans offers transactions through `ITransactionClient` ([migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide)); otherwise it is sagas or [[Distributed Transactions]]. How those transactions work, and the indexing and query features built on top, are in [[Actor-Oriented Databases]].
- **Deadlocks and reentrancy.** Non-reentrant actors calling each other in a cycle deadlock until a timeout; making them reentrant reintroduces interleaving bugs at every `await`. Durable Objects' input gates are the cleanest middle ground so far, but they still allow interleaving between events started by the same request ([2021 post](https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three)).
- **Placement churn vs locality.** Moving actors to cut network hops (ActOp, repartitioning) loses warm state each move, the same churn budget trade as [[Auto-Sharding]]. Durable Objects avoid churn entirely by never moving, and pay with objects stranded far from users who moved ([[Locality-Aware Data Placement]]).
- **Membership speed.** Duplicate windows are as long as failure detection. Orleans cut default detection from 10 minutes to 90 seconds in 9.0; the 2014 production numbers were 30 to 60 seconds to converge ([paper §3.8](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf)). Faster detection means more false suspicions, and a silo declared dead kills itself ([[Gray and Fail-Slow Failures]], [[Gossip and Membership]]).
- **Testing.** Duplicate activations, handoffs and timer races appear only under partitions and restarts, which is what [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]] are for.

## ***Resources***
---
*Read the Orleans tech report first, then Varda's two Durable Objects posts for the strict-single-instance design; the Orleans and Dapr docs show how the guarantees read today.*

**Papers**
- [Orleans: Distributed Virtual Actors for Programmability and Scalability](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Orleans-MSR-TR-2014-41.pdf): Bernstein, Bykov, Geller, Kliot, Thelin, MSR-TR-2014-41, March 2014.
- [Orleans: Cloud Computing for Everyone](https://microsoft.com/en-us/research/wp-content/uploads/2011/10/socc125-print.pdf): Bykov et al., SoCC 2011.
- [Optimizing Distributed Actor Systems for Dynamic Interactive Services](https://www.microsoft.com/en-us/research/publication/optimizing-distributed-actor-systems-for-dynamic-interactive-services/): Newell et al., EuroSys 2016 (ActOp).
- [Actor Model of Computation: Scalable Robust Information Systems](https://arxiv.org/pdf/1008.1459): Carl Hewitt.

**Engineering posts**
- [Durable Objects: Easy, Fast, Correct — Choose three](https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three): Kenton Varda, Cloudflare, Aug 2021 (input and output gates).
- [Zero-latency SQLite storage in every Durable Object](https://blog.cloudflare.com/sqlite-in-durable-objects): Kenton Varda, Cloudflare, Sept 2024 (Storage Relay Service, 3-of-5 fence).
- [Orleans activation repartitioning, PR #8877](https://github.com/dotnet/orleans/pull/8877).
- [Akka no longer open source](https://www.infoq.com/news/2022/09/akka-no-longer-open-source/): InfoQ, Sept 2022.

**Docs**
- Orleans: [grain directory](https://learn.microsoft.com/dotnet/orleans/host/grain-directory), [grain persistence](https://learn.microsoft.com/dotnet/orleans/grains/grain-persistence), [migration guide](https://learn.microsoft.com/dotnet/orleans/migration-guide), [releases](https://github.com/dotnet/orleans/releases).
- Dapr: [actors overview](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/), [actors (all pages)](https://docs.dapr.io/developing-applications/building-blocks/actors/_print/), [placement service](https://docs.dapr.io/concepts/dapr-services/placement/), [placement Raft package](https://pkg.go.dev/github.com/dapr/dapr/pkg/placement/raft).
- Cloudflare: [What are Durable Objects?](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/index.md), [Rules of Durable Objects](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/index.md), [release notes](https://developers.cloudflare.com/durable-objects/release-notes/index.md).
- [Akka Cluster Sharding](https://doc.akka.io/libraries/akka-core/current/typed/cluster-sharding.html); [Restate services and Virtual Objects](https://docs.restate.dev/foundations/services).

## ***Related Notes***
---
*Virtual actors sit on top of the ownership, membership and placement machinery covered in these notes.*

- [[Auto-Sharding]] — The same two maps (membership and assignment) at shard rather than object granularity.
- [[Leases and Fencing]] — Why single activation needs a fence: ETags here, epochs and fencing tokens there.
- [[Locality-Aware Data Placement]] — Durable Objects' create-near-first-caller placement and why objects never move.
- [[Coordination Services]] — Where membership and assignment state often lives; Dapr's placement service is a small Raft-backed one.
- [[Cluster Metadata and Routing]] — Caching the name-to-server map at clients, the job of Orleans' directory cache.
- [[Partitioning]] — Hashing versus directories, the core choice between Dapr and Orleans.
- [[Gossip and Membership]] — Failure detection whose speed sets the duplicate-activation window.
- [[Flexible Quorums]] — The quorum intersection behind Durable Objects' 3-of-5 fence.
- [[Raft]] — The consensus under Dapr's placement tables.
- [[Hot Keys and Cache Stampedes]] — What to do when one actor is too hot for one thread.
- [[Distributed Transactions]] — Operations that span more than one actor.
- [[CAP and PACELC]] — Orleans' availability-first choice versus Durable Objects' consistency-first one.
- [[Gray and Fail-Slow Failures]] — Slow silos that look dead and trigger duplicates.
- [[Deterministic Simulation Testing]] — Finding handoff and duplicate-activation bugs before production.
- [[Durable Execution]] — Restate Virtual Objects and Dapr Workflow combine keyed single-writer actors with a durable journal.
- [[Actor-Oriented Databases]] — Transactions, indexes and geo-replication built on virtual actors.
