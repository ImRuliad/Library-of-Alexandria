---
tags:
  - distributed-systems
  - caching
  - cache-invalidation
  - consistency
  - read-your-writes
  - change-data-capture
  - infrastructure
status: draft
sources:
  - https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf
  - https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf
  - https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/
  - https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache
  - https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/
  - https://www.usenix.org/conference/osdi20/presentation/shi
  - https://atscaleconference.com/2021/03/15/flighttracker/
  - https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/
  - https://www.vldb.org/pvldb/vol14/p3014-cheng.pdf
  - https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html
  - https://redis.io/docs/latest/develop/reference/client-side-caching/
  - https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html
  - https://docs.hazelcast.com/hazelcast/5.7/mapstore/configuration-guide
  - https://rfc-editor.org/rfc/rfc5861.html
  - https://www.fastly.com/documentation/guides/concepts/edge-state/cache/purging/
  - https://fastly.com/blog/is-purging-still-the-hardest-problem-in-computer-science
  - https://martinfowler.com/bliki/TwoHardThings.html
  - https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html
  - https://www.usenix.org/system/files/osdi26-mao-ziming-writeguards.pdf
  - https://shreesha00.github.io/assets/papers/ldc_eurosys26.pdf
  - https://arxiv.org/pdf/2112.02405
  - https://kubernetes.io/blog/2026/04/28/kubernetes-v1-36-staleness-mitigation-for-controllers/
  - https://dev.to/readyset/october-product-update-2026-2mhm
created: 2026-11-29
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Cache Is Derived Data|A Cache Is Derived Data]]
    - [[#Who Writes the Cache|Who Writes the Cache]]
    - [[#Invalidate, Don't Update|Invalidate, Don't Update]]
    - [[#What Bounds Staleness|What Bounds Staleness]]
    - [[#How Strong a Cache Can Be|How Strong a Cache Can Be]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Look-Aside Race|The Look-Aside Race]]
    - [[#Versions, Tombstones and Markers|Versions, Tombstones and Markers]]
    - [[#Where Invalidations Come From|Where Invalidations Come From]]
    - [[#Write-Through Tiers - TAO|Write-Through Tiers - TAO]]
    - [[#Read-Your-Writes on Top of a Cache|Read-Your-Writes on Top of a Cache]]
    - [[#Server-Assisted Client Caches|Server-Assisted Client Caches]]
    - [[#HTTP and CDN Caches|HTTP and CDN Caches]]
    - [[#Measuring Cache Consistency|Measuring Cache Consistency]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A cache is a copy of data that the source of truth doesn't know about, so every write to the source leaves the copy wrong until something fixes it. Invalidation is that fix, and it is hard because writes, cache fills and invalidation messages race each other across machines; the industry answer is a stack of defenses (delete instead of update, versions, a commit-log invalidation stream, a TTL as the last resort) plus measurement, not one clever trick.*

- **Patterns.** *Cache-aside* (look-aside): the application reads the cache, fills it on a miss and deletes the entry after writing the database. *Read-through / write-through*: the cache layer itself loads misses and applies writes. *Write-behind*: the cache acknowledges writes and flushes them to the store later. Look-aside is the default at web scale; write-through tiers (Meta's TAO, Chubby's client caches) give stronger guarantees at the cost of a smarter cache.
- **The classic bug** is the *stale set*: a reader fetches an old value from the database, a writer updates and invalidates, then the reader's old value lands in the cache after the invalidation and stays there. Fixes: memcache *leases*, version- or timestamp-conditional sets, and *invalidation markers* that remember the newest version even after the value is gone.
- **Where invalidations come from.** The application (a dual write), the database's write path, or the database's **commit log** (Facebook's mcsqueal, TAO's replication stream, Uber's Flux, generally [[Change Data Capture]]). The log is the reliable source because it only carries committed writes and can be replayed.
- **Read-your-writes** is the guarantee users notice. Facebook gets it with local invalidation plus cross-region *remote markers* (memcache), tier stickiness (TAO), and per-user *tickets* of recent writes (FlightTracker, OSDI 2020).
- **Where it is now (Nov 2026).** Meta reports TAO at **ten nines** of cache writes consistent within five minutes (2022); Uber's CacheFront serves **over 150 million rows/s** with write-path invalidation markers (Aug 2025); OSDI 2026's WriteGuards brings fencing tokens into the storage layer so sharded write-through caches can serve **linearizable** reads from memory; and Readyset (Oct 2026) sells incrementally maintained views as "push-based caches."

## ***The Problem***
---
*Two copies of one value can only agree if every change reaches both, in the same order, with nothing lost. Caches give up all three to stay fast and cheap, and the bugs that follow are rare, silent and permanent until a TTL or a human fixes them.*

"There are only two hard things in Computer Science: cache invalidation and naming things" is attributed to Phil Karlton; Martin Fowler traced the earliest online instance to Tim Bray, who first heard it around 1996–97 ([Fowler, TwoHardThings](https://martinfowler.com/bliki/TwoHardThings.html)). The joke survives because the problem is structural, not a matter of care:

| Failure | What happens | Why it's silent |
|---|---|---|
| **Stale set** | A slow cache fill carrying an old value arrives after the invalidation for a newer one ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)) | Both operations "succeeded"; nothing later touches the key |
| **Dual-write reordering** | Two requests update the database in one order and the cache in the other ([Kleppmann, 2015](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html); worked example in [[Change Data Capture#The Problem|CDC]]) | Each write individually succeeded |
| **Lost invalidation** | The invalidation message is dropped, delayed or hits a transient error; "failed Redis invalidations leave entries stale until TTL expiry" ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)) | The cache keeps answering with confidence |
| **Fill from a lagging replica** | A miss is refilled from a [[Replication\|follower]] that hasn't applied the latest write yet ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)) | The stale value is re-cached *after* the invalidation already ran |
| **Negative caching** | A "not found" is cached, then the row is inserted; reads keep saying "not found," a *read-own-inserts* anomaly ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)) | Absence looks like a valid answer |
| **Evicted version** | The cache uses versions to reject old fills, but the entry holding the newest version is evicted, so a late old fill is accepted ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)) | The protection disappeared with the entry |

The scale makes rare bugs common. TAO serves "more than one quadrillion queries a day"; at a 99% hit rate that is still more than 10 trillion cache fills a day, each a chance to race an invalidation ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)). And unlike a [[Hot Keys and Cache Stampedes|stampede]], which is loud, a stale entry produces no error: a user sees an old profile, a permission check passes when it shouldn't, or a balance is wrong.

## ***Foundations***
---
*Five ideas carry the topic: a cache is derived data that may be thrown away, someone has to own writing it, deleting beats updating, staleness is bounded by whichever of invalidation or TTL arrives first, and a cache can only be strongly consistent if writes wait for every copy to be invalidated.*

### A Cache Is Derived Data

*The database is the system of record; the cache is a disposable copy. That one asymmetry justifies most of the design choices that follow.*

"By definition, a cache doesn't hold the source of truth of your data" ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)). Facebook's memcache paper draws the consequence: because memcache is not authoritative, it "is therefore allowed to evict cached data" ([Nishtala et al., NSDI 2013](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)). In Kleppmann's framing a cache is a *materialized view* nobody maintains for you ([[Materialized Views and Derived Data]]): a view whose maintenance is hand-written, best-effort and usually partial.

Two practical rules fall out:

- **Losing an entry is always safe; keeping a wrong one is not.** Every invalidation scheme biases toward deleting.
- **The cache can be rebuilt**, so its durability is optional, but its *hit rate* is load-bearing ([[Hot Keys and Cache Stampedes#The Cache Is Load-Bearing|Hot Keys]]); throwing away too much is an outage of a different kind.

### Who Writes the Cache

*The patterns differ in who loads misses, who applies writes, and when the store sees the write. Each choice moves the staleness window and the failure modes.*

| Pattern | Read miss | Write | Freshness | Main risk |
|---|---|---|---|---|
| **Cache-aside / look-aside** (lazy loading) | App reads DB, then sets cache | App writes DB, then deletes (or sets) the cache key | Stale until invalidation or TTL | Races between fills and invalidations; logic spread across every client |
| **Read-through** | Cache loads from the store itself | (combined with one of the write modes) | As the write mode | Cache layer must know the store |
| **Write-through** | As above | Cache layer writes the store synchronously and updates itself | Fresh on the write path | Write latency; new or restarted nodes start empty |
| **Write-behind** (write-back) | As above | Cache acknowledges, flushes to the store later, possibly coalesced | Fresh in cache, store lags | Writes acknowledged but not yet durable can be lost if the cache dies before flushing |

AWS's caching whitepaper sums up the two common ones: lazy loading caches only what is requested and survives node loss ("Node failures aren't fatal"), but "data in the cache can become stale"; write-through keeps cache data current but leaves "missing data" on new nodes and causes "cache churn," and the advice is to combine them and add a TTL, which "doesn't guarantee that a value isn't stale" but "keeps data from getting too stale" ([AWS](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)). In data grids such as Hazelcast the line is one setting: "If this value [`write-delay-seconds`] is zero, the Mapstore is write-through, otherwise it is write-behind," and write coalescing means "only the latest store operation on a key is written to the data store" ([Hazelcast docs](https://docs.hazelcast.com/hazelcast/5.7/mapstore/configuration-guide)). Write-behind is the same idea as an OS page cache ([[Page Cache and Memory Reclaim]]).

### Invalidate, Don't Update

*After a write, delete the cached copy instead of writing the new value into it. Deletes are idempotent and order-insensitive in the way that matters; sets are neither.*

- **Facebook memcache:** "We choose to delete cached data instead of updating it because deletes are idempotent" ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)). Two deletes in either order leave the same state (empty); two sets of different values in the wrong order leave the wrong one.
- **Chubby:** its client caching protocol "invalidates cached data on a change, and never updates it," because "update-only protocols can be arbitrarily inefficient": a client that once read a file "might receive updates indefinitely" ([Burrows, OSDI 2006](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html)).
- **The exception: expensive entries.** TAO sends a *refill* rather than an invalidation for association lists, since dropping a cached edge list would discard many edges for one change ([Bronson et al., ATC 2013](https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf)). Updating in place is worth it only when the cache can order updates itself, which TAO can because writes pass through it.

### What Bounds Staleness

*How stale an entry can get is set by the faster of two clocks: the invalidation pipeline and the TTL. Invalidation sets the typical case; the TTL caps the bad case.*

$$
\text{staleness}(k) \;\le\;
\begin{cases}
d_{\text{inv}} & \text{if the invalidation for } k \text{ is delivered and applied}\\
T_{\text{TTL}}(k) & \text{if it is lost or fails}
\end{cases}
$$

where $d_{\text{inv}}$ is the delay from commit to the cache applying the invalidation and $T_{\text{TTL}}(k)$ is the time-to-live set at the last fill.

*In words:* a working invalidation stream keeps entries fresh within its delay; when it breaks, only expiry saves you. Uber says it plainly: staleness is "bounded by TTL, but failed invalidations can make it effectively unbounded for a given row" if TTLs are long ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)).

*Worked example (Uber's numbers).* CacheFront's binlog consumer usually invalidates "within a subsecond delay," and the recommended TTL is 5 minutes. A row updated at 12:00:00.000 is fixed in cache by about 12:00:00.5 in the normal case. If that one invalidation fails, the row is stale until up to 12:05:00. For one table Uber raised the TTL to **24 hours** to push the hit rate above 99.9%, which moves the bad case to a full day; it did that only after its Cache Inspector showed stale values over a week were "completely negligible" ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)).

The bound also explains the "nines" Meta reports: "N nines of cache writes are consistent in M minutes" measures how often the first case fails within a window shorter than the TTL ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)). *Illustration:* a system writing 10 billion cache entries a day at six nines leaves about 10,000 entries stale past five minutes each day; at ten nines, about one.

### How Strong a Cache Can Be

*A cache can be linearizable only if a write cannot complete until every cached copy is invalidated. That makes writes wait on the slowest cache holder, which is why strong caches pair invalidation with leases.*

- **Look-aside caches** are eventually consistent at best: memcache aims for "best-effort eventual consistency" and treats "the probability of reading transient stale data as a parameter to be tuned" ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)). See [[Consistency Models]] for the ladder.
- **Invalidate-before-commit** is how hardware cache coherence works and how Chubby keeps "a consistent, write-through cache": "the modification is blocked while the master sends invalidations," and proceeds only once each client has acknowledged *or* "allowed its cache lease to expire." Reads are not blocked meanwhile; the master "treats the node as uncachable" until acknowledgments arrive ([Burrows](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html)). The lease is what stops one dead client from blocking writes forever ([[Leases and Fencing]], [[Coordination Services]]).
- **Replication protocols borrowed the idea.** Katsarakis's invalidation-based protocols adapt multiprocessor coherence, which uses invalidations "to efficiently guarantee strong consistency" but isn't fault tolerant, to replicated datastores; Hermes gives local reads and fast writes from every replica ([Katsarakis, 2021](https://arxiv.org/pdf/2112.02405)). See [[Replication]].

## ***How We Got Here***
---
*Strong caching came first in lock services, web caching added expiry and stale-serving, and the big social networks turned look-aside caches into infrastructure, then spent a decade adding the guarantees look-aside gave up.*

```mermaid
timeline
    title Cache invalidation milestones
    2006 : Chubby - write-through client caches, invalidate before commit
    2010 : RFC 5861 - stale-while-revalidate and stale-if-error
    2013 : Scaling Memcache at Facebook - delete not set, mcsqueal, remote markers
         : TAO - graph-aware write-through cache tiers
    2015 : Turning the database inside out - caches as views over the log
    2020 : Redis 6 client-side caching with server invalidation
         : FlightTracker - read-your-writes tickets across stores
    2021 : RAMP-TAO - atomic visibility on a cache
    2022 : Meta Polaris - measuring cache consistency to ten nines
    2024 : Uber CacheFront - binlog invalidation at 40M req/s
         : Fastly - global purge in about 150 ms
    2025 : Uber - write-path invalidation markers, 150M rows/s
    2026 : WriteGuards (OSDI) - linearizable sharded caches
         : Readyset push-based caches
```

- **Lock services (2006).** Chubby showed a cache could be strongly consistent if the server tracks every cached copy and blocks writes on invalidation, at the cost of a server that knows its clients ([Burrows](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html)).
- **The web went the other way.** HTTP caches accept staleness by design and control it with lifetimes; RFC 5861 (Nottingham, May 2010) let caches keep serving a stale response while revalidating ([RFC 5861](https://rfc-editor.org/rfc/rfc5861.html)).
- **Social networks at scale (2013).** Facebook's memcache paper documented look-aside caching for a read-dominated social network, invalidations from the database commit stream and cross-region markers ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)). The same year TAO explained why Facebook replaced look-aside for its graph: edge lists fit a key-value cache badly, control logic on "non-communicating clients" made thundering herds hard to avoid, and read-after-write across regions required extra communication ([Bronson et al.](https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf)).
- **The log becomes the invalidation source (2015).** Kleppmann argued against dual writes and for caches maintained from the database's change stream: "A materialized view is just a cached subset of the log" ([Kleppmann, 2015](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html); see [[Change Data Capture]] and [[Logs and Streaming]]).
- **Adding guarantees back (2020–2025).** Facebook layered read-your-writes (FlightTracker) and atomic visibility (RAMP-TAO) onto TAO without changing its asynchronous replication, then built Polaris to *measure* consistency; Uber rebuilt the same playbook for Docstore in public, from TTL plus binlog to write-path markers.

## ***How It Works***
---
*The machinery splits into four jobs: stop old values from overwriting new invalidations, get an invalidation for every committed write, give users their own writes back, and measure what still slips through.*

### The Look-Aside Race

*A cache fill is a read of the past delivered in the future. If an invalidation for a newer write lands between the read and the fill, the fill resurrects the old value.*

Meta's example: a fill reads x = 42 from the database; before its reply reaches the cache, x becomes 43 and the invalidation for 43 lands first; then the fill writes 42, and "the database holds 43 and the cache holds 42" indefinitely ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).

```mermaid
sequenceDiagram
    participant R as Reader
    participant C as Cache
    participant DB as Database
    participant W as Writer
    R->>C: get x
    C-->>R: miss
    R->>DB: read x
    DB-->>R: 42 (version 1)
    W->>DB: write x = 43 (version 2)
    W->>C: delete x
    Note over C: x is empty, correctly
    R->>C: set x = 42
    Note over C: stale until TTL. A lease or a version check rejects this set
```

Three defenses, often combined:

1. **Leases.** On a miss, memcache hands out a 64-bit token bound to the key; a delete invalidates outstanding tokens, so the late `set` above is rejected. The paper compares it to "load-link/store-conditional" ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)). The same lease also throttles stampedes; details in [[Hot Keys and Cache Stampedes#Leases|Hot Keys]].
2. **Conditional sets by version.** TAO stores a version number in both the database and the cache, incremented on every update, so a maintenance message that "arrives later" can be ignored ([Bronson et al.](https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf)). Uber's CacheFront runs a Redis Lua script that compares row timestamps and writes only newer values, in one round trip ([Uber, 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)).
3. **Short TTLs** as the backstop for whatever the first two miss.

### Versions, Tombstones and Markers

*A version check needs something to compare against. If the invalidation simply deletes the entry, the newest version is forgotten and the late old fill wins anyway, so mature systems replace entries with markers instead of deleting them.*

- **The hole.** Meta notes that versions help with conflict resolution, but if the entry with the newer version is evicted before the stale fill arrives, the cache "loses track" of the newer data ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).
- **Uber's markers.** Flux, Uber's binlog consumer, "writes special invalidation markers to replace whatever entries are currently cached," and since August 2025 the query engine does the same on the write path, using the storage engine's commit timestamp. Commit timestamps let CacheFront deduplicate fills and markers coming from both paths ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)). Uber doesn't spell out why markers rather than deletes; the effect is that the cache keeps the newest timestamp it has seen for the row, so a fill carrying an older timestamp is dropped by the same Lua check.
- **What it took in storage.** Uber made deletes soft (tombstones cleaned up asynchronously) so a delete has a row and a timestamp to report, and made session timestamps strictly monotonic at microsecond precision ([[Time and Clocks]]). Just before commit, the engine reads back every modified key so the cache knows exactly what changed. It also *removed* an earlier point-write invalidation API, whose artificial clock-based timestamps had made later legitimate fills fail ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)): a version scheme is only as good as the clock that produces the versions.
- **Error paths matter.** Meta's Polaris caught a case where the cache held "metadata=0 @version 4" while the database held "metadata=1 @version 4." A rare transaction updated data and version together, a fill interleaved, the invalidation hit a transient error, and the error handler's "drop if older than version N" did nothing because the stale entry already carried the latest version ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).

### Where Invalidations Come From

*Every committed write needs a matching invalidation. The question is who emits it: the application, the database's write path, or the database's commit log. Large systems use the log for completeness and the write path for speed.*

```mermaid
flowchart LR
    App[Application] -->|dual write, delete key| Cache[(Cache)]
    App -->|write| QE[Query engine / DB front end]
    QE -->|write-path callback with commit ts and changed keys| Cache
    QE --> DB[(Database)]
    DB --> Log[Commit log / binlog]
    Log -->|CDC tailer writes markers or deletes| Cache
```

| Source | Example | Strength | Weakness |
|---|---|---|---|
| **Application dual write** | Memcache web servers delete in their own cluster after writing ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)) | Fastest; gives the writer read-after-write | Crash between the two writes, reordering, every client must get it right |
| **Database write path** | Uber's query-engine callback with commit timestamps (2025) | Fast and knows exactly which rows changed | Must be synchronous for read-your-writes; "if the write succeeds but invalidation fails, the client still gets success" ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)) |
| **Commit log / CDC** | mcsqueal, TAO's replication stream, Uber Flux | Only committed writes ("we don't run the risk of letting uncommitted transactions pollute the cache"), replayable, catches writes no app knows about (conditional updates, backfills) | Lag (seconds or less), and a restart prolongs staleness |

Details per system:

- **mcsqueal (Facebook).** Daemons on every database extract deletes from committed SQL and broadcast them to memcache in every frontend cluster of the region, batched through mcrouter for "an 18× improvement in the median number of deletes per packet." Because invalidations ride the commit stream, mcsqueal can "replay invalidations that may have been lost or misrouted." Only "4% of all deletes issued result in the actual invalidation of cached data": most deletes target keys nobody had cached ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)).
- **Uber Flux.** Tails MySQL binlogs; adding it made the cache consistent "within seconds of the database change, as opposed to minutes," and conditional updates, whose affected rows the query engine can't know in advance, rely on it ([Uber, 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)). The CDC machinery itself (slots, snapshots, ordering) is in [[Change Data Capture]].
- **Cold clusters.** When Facebook warms a new cluster from a warm one, deletes to the cold cluster carry a two-second hold-off, and a failed `add` "indicates that newer data is available on the database," so the client refetches ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)).

### Write-Through Tiers - TAO

*TAO puts the cache on the write path: writes go through a leader cache tier that serializes them per shard, and invalidations travel inside the database's own replication stream so a region's caches never get ahead of its database.*

- **Data model.** Objects ("typed nodes") and associations ("typed directed edges"), each association carrying a time field queries depend on ([Bronson et al.](https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf)).
- **Tiers.** Each region holds "one complete set of databases, one leader cache tier, and at least two follower tiers." Clients talk only to their nearest follower tier; followers forward misses and writes to the leader, which serializes concurrent writes to a shard.
- **Write path.** The leader writes the master database synchronously (a write in a non-master region is forwarded to the master region's leader). The follower that issued the write is updated synchronously from the leader's reply, a *changeset*; other followers get invalidations or refills asynchronously, embedded in the replication stream and delivered after the local replica applies the write.
- **Guarantees.** Eventually consistent overall, with read-after-write within a tier under normal operation; replication lag is "usually under one second"; *critical reads* (for example authentication) are proxied to the master region.
- **Scale (2013).** About a billion reads/s and millions of writes/s, 99.8% reads, a 96.4% read hit rate.
- **Failure handling.** Undeliverable refills and invalidations are queued to disk; after a permanent leader loss, a bulk invalidation clears the affected shards. Two-shard writes for inverse associations are *not* atomic, the gap RAMP-TAO later closed for opted-in data ([Facebook, 2021](https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/)).

```mermaid
architecture-beta
    group master(cloud)[Master region]
    group replica(cloud)[Replica region]
    service fol1(server)[Follower tier] in master
    service lead1(server)[Leader tier] in master
    service db1(database)[MySQL master] in master
    service fol2(server)[Follower tier] in replica
    service lead2(server)[Leader tier] in replica
    service db2(database)[MySQL replica] in replica
    fol1:R --> L:lead1
    lead1:R --> L:db1
    fol2:R --> L:lead2
    lead2:R --> L:db2
    db1:B --> T:db2
```

*Reading the diagram:* writes from the replica region travel follower → leader → (across regions) master leader → master database; the database's replication stream to the replica region carries the invalidations its caches apply, so caches there invalidate only after the local database has the data.

### Read-Your-Writes on Top of a Cache

*Users forgive seeing a friend's update a second late; they don't forgive their own update vanishing on refresh. Read-your-writes is the session guarantee caches most need, and each generation found a cheaper way to give it.*

1. **Invalidate your own cluster synchronously.** Memcache web servers delete in their local cluster after writing, giving "read-after-write semantics for a single user request" ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)).
2. **Remote markers across regions.** A web server in a non-master region updating key *k* (a) sets a marker *rk* in its region, (b) writes to the master database with *k* and *rk* embedded so both are invalidated on commit, and (c) deletes *k* locally. A later miss on *k* checks for *rk*; if present, it reads from the master region. This trades "additional latency when there is a cache miss, for a decreased probability of reading stale data" ([Nishtala et al.](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf)).
3. **Stickiness.** TAO gave read-after-write within a tier by routing a user's reads and writes to the same cluster, which "hurt reliability" ([FlightTracker talk, 2021](https://atscaleconference.com/2021/03/15/flighttracker/)).
4. **Tickets (FlightTracker, OSDI 2020).** Each store mints a *Ticket* describing recent writes with "any available versioning primitive" that is "comparable and increasing." FlightTracker keeps a per-user merged Ticket of "the last 60 seconds worth of writes" (replication factor 3, "a simple single-round quorum protocol," no consensus). A request fetches the user's Ticket at its start and attaches it to reads; a TAO replica that is behind takes a "consistency miss" and fetches upstream. About 0.2% of TAO reads carry a non-empty Ticket and only about 3% of those touch unreplicated writes; FlightTracker handles over 100 million Ticket reads and 20 million writes per second with read availability above 99.9999% ([Shi et al., OSDI 2020](https://www.usenix.org/conference/osdi20/presentation/shi); [@Scale, 2021](https://atscaleconference.com/2021/03/15/flighttracker/)). It also covers cross-shard [[Secondary Indexes]] and views, using client-side read repair or a service that reports whether a write is pending.

*Worked example (tickets, illustrative numbers).* Alice changes her display name at t = 0 in a replica region; TAO's write returns version 8 of her user object, and FlightTracker merges "user:alice ≥ v8" into her Ticket. At t = 0.3 s she reloads; her follower tier still has v7 because the replication stream is 0.6 s behind. The read carries the Ticket, the inclusion check sees v7 < v8, and the follower treats it as a miss and fetches v8 from upstream. Bob's reads carry no Ticket for Alice and may see v7 for another 0.3 s, which is allowed. At t = 60 s the entry ages out of the Ticket, by which point replication has long caught up.

The same idea now appears in Kubernetes: controllers read from informer caches that can lag their own writes, and 1.36 (Apr 2026) turned on stale-cache protection by default in several built-in controllers ([Kubernetes blog, Apr 2026](https://kubernetes.io/blog/2026/04/28/kubernetes-v1-36-staleness-mitigation-for-controllers/); details in [[Reconciliation and Control Loops]]).

### Server-Assisted Client Caches

*An in-process cache is the fastest of all and the hardest to invalidate, because the server doesn't know who holds what. Chubby and Redis solve it by making the server track readers and push invalidations.*

- **Chubby** tracks "what each client may be caching" and pushes invalidations before a write commits (see [[#How Strong a Cache Can Be|above]]).
- **Redis client-side caching** (Redis 6) is the eventually consistent version. With `CLIENT TRACKING ON`, "the server remembers what keys each client requested" in an *Invalidation Table* and sends an invalidation when a key is modified, expires or is evicted. The table is bounded: when full, the server evicts an entry "by pretending that such key was modified" and invalidating clients. *Broadcasting mode* (`BCAST PREFIX user:`) stores nothing per key ("costs no memory at all in the server side") and invalidates every subscriber of a prefix, trading CPU and spurious invalidations for memory. `NOLOOP` skips invalidations for the client's own writes ([Redis docs](https://redis.io/docs/latest/develop/reference/client-side-caching/)).
- **The same race, in miniature.** With separate data and invalidation connections, an invalidation for `foo` can arrive *before* the reply to `GET foo`, and the client caches the stale reply. The fix is to mark the entry "caching-in-progress" before the `GET`, delete it on invalidation, and discard the reply if the entry is gone. On a lost connection the client must flush its cache, and Redis recommends a max TTL "on every key" against "bugs or connection issues" ([Redis docs](https://redis.io/docs/latest/develop/reference/client-side-caching/)).

### HTTP and CDN Caches

*The web caches by lifetime: each response says how long it may be reused and how long it may be served stale. Fast purges let sites set long lifetimes and invalidate on change, which turns a CDN from a TTL cache into an invalidation-driven one.*

- **Lifetimes.** `Cache-Control: max-age=600, stale-while-revalidate=30` means fresh for 600 seconds, then servable stale for 30 more while the cache revalidates in the background; `stale-if-error` allows a stale response when the origin fails ([RFC 5861](https://rfc-editor.org/rfc/rfc5861.html)). Stale-serving as a stampede defense is covered in [[Hot Keys and Cache Stampedes#Serving Stale|Hot Keys]].
- **Purge.** Fastly's *soft purge* marks an object stale (served once more while the update is fetched); a *hard purge* removes it. *Surrogate keys* tag many objects with a shared identifier so one purge clears all of them, for example every page showing a product ([Fastly docs](https://www.fastly.com/documentation/guides/concepts/edge-state/cache/purging/)).
- **Speed changes the design.** Fastly says purges start within 5 ms, every POP "should be done in around 150ms," and are "almost always complete within 250ms," with purge-all taking up to a minute. Its advice for content that changes occasionally: a long edge TTL (even a year) and a purge on every update, because "when you can purge things in 150ms, you can cache more, and not worry about it" ([Fastly, Jul 2024](https://fastly.com/blog/is-purging-still-the-hardest-problem-in-computer-science)).

### Measuring Cache Consistency

*You can't fix inconsistency you can't see, and you can't log every fill at quadrillion-query scale. Both Meta and Uber built a separate consumer of the invalidation stream that checks the cache after a delay.*

- **Polaris (Meta, 2022).** "Pretends to be a cache server and receives cache invalidation events," then queries cache replicas as a client. A stale answer is rechecked at timescales such as one, five or ten minutes and reported only if still stale, and the expensive database check is deferred until then, which bounds database load. A flag shows whether the cache server has processed the invalidation, separating lag from true inconsistency. *Consistency tracing* logs cache mutations only in the short window where writes and fills race, which is how on-call engineers found the version-4 bug in "less than 30 minutes" ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).
- **Uber.** First *Compare Cache*, which shadows reads against the database and reported the cache "99.99% consistent" after Flux invalidation ([Uber, 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)); then *Cache Inspector*, a second Flux pipeline with a one-minute induced delay that compares binlog values to cached values and exports per-table mismatch rates and a staleness histogram ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)).

Both are drift detectors for one kind of derived data; the general problem, and the other detector families, are in [[Drift Detection for Derived Data]].

## ***Where It Is Now***
---
*As of November 2026, the large operators run look-aside or integrated caches with log-driven invalidation and published consistency numbers, research has moved to strongly consistent caches for sharded systems, and the line between a cache and a materialized view is blurring.*

- **Meta (2022, still the reference point).** TAO's measured consistency went from six nines to **ten nines** of cache writes consistent within five minutes, "fewer than 1 in 10 billion" ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)). RAMP-TAO added atomic visibility (no *fractured reads* of a transaction's writes) for opted-in data with 0.42% memory overhead and over 99.9% of reads still one round trip to the local cache ([Facebook, 2021](https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/); [Cheng et al., VLDB 2021](https://www.vldb.org/pvldb/vol14/p3014-cheng.pdf)); see [[Distributed Transactions]].
- **Uber CacheFront (Aug 2025).** Grew "by almost 4 times" to "more than 150 million rows per second" at peak, with write-path invalidation markers plus Flux, commit-timestamp deduplication and Cache Inspector ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)). Its 2024 baseline: a 6M RPS use case that would have needed about 60K storage-engine cores ran on about 3K Redis cores ([Uber, 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)).
- **WriteGuards (OSDI 2026, UC Berkeley and Databricks).** Targets the *delayed-writes* anomaly in sharded write-through caches: during resharding, "the previous owner may still have writes in flight to storage," which can land after the new owner started caching. The fix is a fencing token in storage: the new owner calls `SetGuard` on a key range, storage keeps "a small map from key ranges to opaque tokens checked on each write," and writes with the old guard are rejected. With that, caches "provide linearizable reads entirely from memory without contacting storage" (argued informally, not machine-checked). On a TiDB prototype, the in-process cache serves about a million reads per second per core (22.8M QPS on 24 cores) and cuts P90 read latency "from 10.3ms to 4.2µs"; in a write-only test at 75% storage CPU, "neither throughput nor latency is adversely affected by WriteGuards" ([Mao et al., OSDI 2026](https://www.usenix.org/system/files/osdi26-mao-ziming-writeguards.pdf)). It is [[Leases and Fencing]] applied to cache ownership in an [[Auto-Sharding|auto-sharded]] system.
- **Caches inside replicated stores (EuroSys 2026).** UIUC's Logically Disaggregated Cache finds per-replica caches managed "in silos" duplicate each other (in RethinkDB the combined caches can cover "only 50% of the dataset") and pools them with one-sided RDMA reads, for 2.5–5.9× throughput on YCSB and 1.57× average latency gains over 50 production traces while keeping each store's consistency ([Hombal et al., EuroSys 2026](https://shreesha00.github.io/assets/papers/ldc_eurosys26.pdf); see [[RDMA and Datacenter Transports]]).
- **Caches as views.** Readyset's October 2026 release renamed its modes to pull-based and push-based caches, where "a push-based cache has every write pushed into the cached results as it happens" ([Readyset, Oct 2026](https://dev.to/readyset/october-product-update-2026-2mhm)): an incrementally maintained [[Materialized Views and Derived Data|materialized view]] sold as a cache, which removes invalidation entirely for the queries it supports.
- **Controllers.** Kubernetes 1.36 (Apr 2026) made stale-informer protection default in the DaemonSet, StatefulSet, ReplicaSet and Job controllers ([Kubernetes blog](https://kubernetes.io/blog/2026/04/28/kubernetes-v1-36-staleness-mitigation-for-controllers/)); the rest of that story is in [[Reconciliation and Control Loops]].

## ***Trade-offs & Open Problems***
---
*Every caching design picks a point between fresh, fast and simple. The unsolved parts are the ones that need coordination: atomic views across keys, deletes that must reach every copy, and proving a cache correct rather than measuring it.*

| Approach | Gets you | Costs you |
|---|---|---|
| TTL only | Simplest; bounded staleness | Staleness up to the TTL on every write; short TTLs cut hit rate and cause stampedes |
| Look-aside + app invalidation | Cheap, works with any store | Races, dual-write failures, logic in every client |
| Look-aside + CDC invalidation | Completeness and replay | Pipeline lag and operations; staleness on pipeline restarts |
| Write-through tier (TAO) | Read-after-write in tier, ordered updates, no herds | A stateful cache service that must handle failover and shard moves |
| Write-path markers + CDC (Uber) | Fast, deduplicated, measurable | Storage changes (tombstones, monotonic commit timestamps) |
| Invalidate-before-commit (Chubby, WriteGuards) | Linearizable reads from cache | Write latency, leases or fencing, server-side tracking |
| Server-assisted client cache (Redis) | Microsecond reads in process | Server memory per tracked key or spurious broadcast invalidations; flush on disconnect |
| Incremental views (Readyset) | No invalidation for supported queries | Limited query shapes; maintenance cost on every write |

Open problems:

- **Atomicity across keys.** A cache invalidates keys one at a time, so a reader can see half of a transaction. RAMP-TAO fixes it for opted-in data; most caches still don't ([Facebook, 2021](https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/)).
- **Ownership changes.** Resharding, failover and cold-cluster warmup are where in-flight writes and fills cross owners; WriteGuards (2026) and memcache's two-second hold-off (2013) are two answers a decade apart, one a guarantee and one a heuristic ([[Auto-Sharding]]).
- **Negative and derived entries.** Caching "not found," counts or query results means one write can invalidate entries whose keys it doesn't name; [[Secondary Indexes]] and [[Materialized Views and Derived Data]] face the same mapping problem.
- **Deletes and privacy.** A row deleted at the source must disappear from every cache, CDN and client copy; TTLs give a bound, purges a best effort, and nobody proves completeness ([[Change Data Capture#Trade-offs & Open Problems|CDC]]).
- **Choosing TTLs.** Uber leaves longer TTLs to service owners with justification ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)); there is no standard way to derive a TTL from a staleness budget and a measured invalidation-failure rate.
- **Verification.** Polaris and Cache Inspector measure after the fact. The races are interleavings, which is what [[Deterministic Simulation Testing]] and [[Formal Methods in Practice|model checking]] find, but few cache stacks are tested that way in public.

## ***Resources***
---
*Primary sources first: the Facebook papers define the vocabulary, the Meta and Uber posts show what production looks like now, and the 2026 papers show where research is going.*

**Papers**
- [Scaling Memcache at Facebook](https://pdos.csail.mit.edu/6.824/papers/memcache-fb.pdf): Nishtala et al., NSDI 2013. Look-aside caching, delete-not-set, mcsqueal, leases, remote markers, cold warmup.
- [TAO: Facebook's Distributed Data Store for the Social Graph](https://usenix.org/system/files/conference/atc13/atc13-bronson.pdf): Bronson et al., USENIX ATC 2013. Leader and follower tiers, invalidations in the replication stream, versions.
- [FlightTracker: Consistency across Read-Optimized Online Stores at Facebook](https://www.usenix.org/conference/osdi20/presentation/shi): Shi et al., OSDI 2020. Read-your-writes with tickets; the [@Scale talk write-up](https://atscaleconference.com/2021/03/15/flighttracker/) has the numbers.
- [RAMP-TAO](https://www.vldb.org/pvldb/vol14/p3014-cheng.pdf): Cheng et al., VLDB 2021. Atomic visibility layered on an eventually consistent cache ([blog](https://engineering.fb.com/2021/08/18/core-infra/ramp-tao/)).
- [The Chubby Lock Service](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html): Burrows, OSDI 2006. Consistent write-through client caches with leases.
- [WriteGuards](https://www.usenix.org/system/files/osdi26-mao-ziming-writeguards.pdf): Mao et al., OSDI 2026. Fencing in storage for linearizable sharded caches.
- [A Logically Disaggregated Cache for Replicated Storage Systems](https://shreesha00.github.io/assets/papers/ldc_eurosys26.pdf): Hombal et al., EuroSys 2026.
- [Invalidation-Based Protocols for Replicated Datastores](https://arxiv.org/pdf/2112.02405): Katsarakis, PhD thesis, 2021. Cache-coherence ideas in replication (Hermes).

**Engineering posts and docs**
- [Cache made consistent](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/): Lu Pan, Meta, June 2022. The race, Polaris, consistency tracing, ten nines.
- [How Uber serves over 40 million reads per second](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache) (Feb 2024) and [over 150 million reads per second](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/) (Aug 2025): CacheFront, Flux, markers, Cache Inspector.
- [Turning the database inside out](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html): Kleppmann, 2015. Dual writes and caches as views over the log.
- [Redis client-side caching reference](https://redis.io/docs/latest/develop/reference/client-side-caching/): tracking, broadcasting, the placeholder race fix.
- [AWS: Database caching strategies using Redis](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html): lazy loading vs write-through.
- [Hazelcast MapStore configuration](https://docs.hazelcast.com/hazelcast/5.7/mapstore/configuration-guide): write-through vs write-behind as one setting.
- [RFC 5861](https://rfc-editor.org/rfc/rfc5861.html): stale-while-revalidate and stale-if-error.
- [Fastly purging docs](https://www.fastly.com/documentation/guides/concepts/edge-state/cache/purging/) and [Is purging still the hardest problem in computer science?](https://fastly.com/blog/is-purging-still-the-hardest-problem-in-computer-science) (Andrew Betts, Jul 2024).
- [TwoHardThings](https://martinfowler.com/bliki/TwoHardThings.html): Fowler on the Karlton quote.

## ***Related Notes***
---
*Caching sits between storage and serving; these notes cover the load side, the log side and the consistency side of the same problem.*

- [[Hot Keys and Cache Stampedes]] — The load side: leases, request coalescing, serving stale and what happens when the cache is lost.
- [[Materialized Views and Derived Data]] — Caches as unmanaged views; Noria and Readyset's push-based caches.
- [[Change Data Capture]] — Dual writes, binlog tailing and the pipelines that deliver invalidations.
- [[Logs and Streaming]] — The ordered log that makes replayable invalidation possible.
- [[Consistency Models]] — Eventual, read-your-writes, linearizable: what a cache can promise.
- [[Replication]] — Lagging followers that refill caches with stale data; invalidation-based replication.
- [[Leases and Fencing]] — Chubby's cache leases and WriteGuards' fencing tokens.
- [[Coordination Services]] — Chubby's consistent client caches.
- [[Auto-Sharding]] — Ownership moves that create delayed writes in sharded caches.
- [[Reconciliation and Control Loops]] — Informer caches and read-your-writes for Kubernetes controllers.
- [[Distributed Transactions]] — Why per-key invalidation can expose half a transaction; RAMP.
- [[Secondary Indexes]] — Derived data whose keys a write doesn't name; FlightTracker's index repair.
- [[Time and Clocks]] — Monotonic commit timestamps as cache versions.
- [[Reliability Patterns]] — Look-aside caches in metastable failures.
- [[RDMA and Datacenter Transports]] — One-sided reads that let replicas share one logical cache.
- [[Drift Detection for Derived Data]] — Polaris-style checks alongside snapshot diffs, bisection and scrutiny jobs for views, indexes and migrations.
- [[Deterministic Simulation Testing]] — Finding fill-versus-invalidation interleavings before production.
- [[Page Cache and Memory Reclaim]] — The OS's write-back cache, the same pattern on one machine.
- [[KV Cache]] — Caching in LLM serving, where entries are reused prefixes rather than rows.
- [[KV Cache Serving as a Distributed Cache]] — A cache with no invalidation problem: content-addressed, immutable KV blocks, where placement, retention and admission are the hard parts.
- [[SSD Interference and Data Placement]] — Flash caches on shared SSDs: CacheLib's small and large object engines on NVMe FDP.
