---
tags:
  - distributed-systems
  - databases
  - identifiers
  - uuid
  - sharding
  - sequences
status: complete
sources:
  - https://www.rfc-editor.org/rfc/rfc9562.html
  - https://datatracker.ietf.org/doc/rfc9562/
  - https://en.wikipedia.org/wiki/Snowflake_ID
  - https://github.com/twitter-archive/snowflake/blob/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala
  - https://docs.x.com/fundamentals/x-ids
  - https://docs.discord.com/developers/reference
  - https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/
  - https://instagram-engineering.com/1cf5a71e5a5c
  - https://www.postgresql.org/docs/18/sql-createsequence.html
  - https://postgresql.org/about/news/postgresql-18-released-3142/
  - https://www.thenile.dev/blog/uuidv7
  - https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview
  - https://docs.cockroachlabs.com/docs/v25.2/create-sequence
  - https://docs.pingcap.com/tidb/stable/auto-increment
  - https://docs.pingcap.com/tidb/dev/auto-random
  - https://docs.cloud.google.com/spanner/docs/primary-key-default-value
  - https://docs.cloud.google.com/spanner/docs/primary-keys-overview
  - https://vitess.io/docs/reference/features/vitess-sequences
  - https://aws.amazon.com/blogs/database/working-with-identity-columns-and-sequences-in-aurora-dsql
  - https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-aurora-dsql-adds-identity-columns-sequence
  - https://besthub.dev/articles/design-and-implementation-of-meituan-s-distributed-id-generation-system-leaf-0eb3ad97c68b
  - https://github.com/zhaoyb/Leaf
  - https://pkg.go.dev/github.com/sony/sonyflake/v2@v2.2.0
  - https://www.mongodb.com/docs/manual/reference/method/objectid/
  - https://github.com/ulid/spec
  - https://github.com/segmentio/ksuid
  - https://buildkite.engineering/goodbye-integers-hello-uuids
  - https://docs.python.org/3.14/library/uuid.html
  - https://mariadb.org/always-use-the-right-uuid/
  - https://bugs.mysql.com/bug.php?id=119729
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What "Unique" Has to Mean|What "Unique" Has to Mean]]
    - [[#Three Ways to Be Unique|Three Ways to Be Unique]]
    - [[#Order and Why Indexes Care|Order and Why Indexes Care]]
    - [[#The Birthday Bound|The Birthday Bound]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Central Counters and Ticket Servers|Central Counters and Ticket Servers]]
    - [[#Block Allocation: Caching a Sequence per Node or Shard|Block Allocation: Caching a Sequence per Node or Shard]]
    - [[#Snowflake-Style IDs|Snowflake-Style IDs]]
    - [[#Random IDs: UUIDv4|Random IDs: UUIDv4]]
    - [[#Time-Ordered Random IDs: UUIDv7, ULID, KSUID, ObjectId|Time-Ordered Random IDs: UUIDv7, ULID, KSUID, ObjectId]]
    - [[#Spreading Writes on Purpose|Spreading Writes on Purpose]]
    - [[#Choosing a Scheme|Choosing a Scheme]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Once data lives on many machines, "give me the next ID" stops being free. Every scheme buys uniqueness one of three ways (a shared counter, a split-up ID space, or enough randomness), and each one then pays in coordination, clock trust or index locality.*

- **Three ways to be unique.** Ask one authority (a sequence, a ticket server); give each generator its own slice of the space (Flickr's odd/even servers, Snowflake's worker ID, a cached block of a sequence); or draw so many random bits that a clash is negligible (UUIDv4's 122 bits).
- **Order is a separate choice, and it cuts both ways.** Time-ordered IDs (Snowflake, UUIDv7, ULID) keep B-tree inserts at the right edge of the index, which single-node databases love: Buildkite saw a "50% reduction" in its primary's WAL rate after moving to time-ordered UUIDs alongside other changes ([Buildkite, 2023](https://buildkite.engineering/goodbye-integers-hello-uuids)). In a range-partitioned store the same property sends every insert to the last range, so Spanner's "default recommendation" is UUIDv4 and CockroachDB "strongly recommends" it ([Spanner](https://docs.cloud.google.com/spanner/docs/primary-keys-overview); [CockroachDB](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview)). See [[Partitioning]].
- **Sequence caching is the workhorse.** A node reserves a block of a shared counter and hands it out from memory: Postgres `CACHE`, CockroachDB `PER NODE CACHE` (default 256), TiDB's 30,000-ID batches, Vitess sequence tables, Meituan's Leaf. You trade gaps and loss of global order for one coordinated write per block instead of per row.
- **Snowflake-style IDs trust the clock.** 41 bits of milliseconds, 10 bits of worker, 12 bits of sequence in 64 bits. Twitter's generator refuses to issue IDs when the clock goes backwards, and worker IDs need an owner ([[Coordination Services]], [[Leases and Fencing]]).
- **Now (Nov 2026):** UUIDv7 is standard ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html), May 2024) and native in PostgreSQL 18 (September 25, 2025), Python 3.14 and MariaDB 11.7; MySQL still has only an open feature request. Distributed SQL engines still default to random or deliberately scattered keys (UUIDv4, Spanner's bit-reversed sequences, TiDB `AUTO_RANDOM`), and Aurora DSQL added sequences in February 2026 while saying "UUIDs remain the recommended choice for primary keys."

## ***The Problem***
---
*A single database makes IDs with a counter, and nobody thinks about it. Shard the data, replicate it across regions, or let clients create records offline, and that counter becomes a bottleneck, a single point of failure, or simply unreachable.*

On one Postgres server, `id BIGSERIAL` draws from one sequence. It is unique, compact, roughly in insert order, and costs almost nothing. That stops being true when:

- **Data is sharded.** Each shard's own counter starts at 1, so shard 3's row 42 and shard 7's row 42 collide when merged, moved or referenced together ([[Sharded Postgres#IDs Without a Single Sequence|Sharded Postgres]]). Vitess puts it plainly: "when a table is sharded across multiple instances, maintaining the same feature is a lot more tricky" ([Vitess](https://vitess.io/docs/reference/features/vitess-sequences)).
- **Writes come from many places at once.** A shared counter is a replicated write per ID. CockroachDB notes that incrementing a sequence "requires a replicated write to persistent storage", which adds cross-region latency and becomes a throughput bottleneck ([CockroachDB docs](https://docs.cockroachlabs.com/docs/v25.2/create-sequence)).
- **The ID is needed before the database sees the row.** Clients that build object graphs offline, message producers that need an idempotency key, or services that write to a queue and a database together all need an ID up front.
- **Copies diverge.** A branched or cloned database carries a copy of the sequence, so both sides mint the same numbers ([[Database Branching and Zero-Copy Clones#What a Branch Does Not Copy|Database Branching]]).

What people want from an ID is a list of properties that pull against each other:

| Property | Why it matters | What it costs |
|---|---|---|
| Unique | Correctness; a duplicate key is lost or overwritten data | Coordination, or bits |
| Small (64 bits) | Smaller indexes, foreign keys, cache keys; fits a `BIGINT` | Fewer bits for randomness or worker IDs |
| Roughly time-ordered | Cheap B-tree inserts, "newest first" lists without a second index | Leaks creation time; hot last range in range-partitioned stores |
| Generated without a round trip | Latency, availability, offline creation | Must trust local clock or randomness |
| Unguessable | IDs in URLs can't be enumerated | Needs real randomness, so no tight packing |
| Gapless | Invoices, legal numbering | Almost impossible at scale; sequences explicitly don't promise it |

## ***Foundations***
---
*Four ideas carry the whole topic: what uniqueness has to cover, the three ways to get it, why order changes index cost, and how to reason about random collisions.*

### What "Unique" Has to Mean

*"Unique" always has a scope: per table, per shard, per tenant, or forever. Name the scope first, because the cheapest scheme that covers it wins.*

RFC 9562 makes this point itself: "true global uniqueness is impossible to guarantee without a shared knowledge scheme," and a UUID offers uniqueness that is good enough in practice without one (§6.8, [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html)). In practice the scopes are:

- **Per table on one node.** A plain sequence or `AUTO_INCREMENT`.
- **Per table across shards.** The common case for [[Sharded Postgres]] and Vitess; also where foreign keys between shards point.
- **Across systems.** IDs that appear in logs, events ([[Change Data Capture]] outbox rows carry an event UUID for deduplication), URLs and other companies' databases. These need to survive merging, copying and re-sharding.

### Three Ways to Be Unique

*Every scheme in this note is one of these three, or a mix. The mix is usually "split the space between generators, then count locally."*

| Approach | How uniqueness is guaranteed | Examples | Failure mode |
|---|---|---|---|
| **One authority** | A single counter hands out each number | Postgres sequence with `CACHE 1`, Flickr ticket server | Bottleneck; unavailable if the authority is |
| **Partition the space** | Each generator owns a disjoint slice | Flickr odd/even servers, Snowflake worker bits, cached sequence blocks | Two generators believe they own the same slice (worker ID reuse, restored backup) |
| **Randomness** | Enough random bits that a clash is negligible | UUIDv4, ULID/UUIDv7 random tail, KSUID payload | Bad random source, or too few bits for the volume |

Partitioning the space is the same move as [[Partitioning]] data, applied to the number line. And just like data partitioning it needs a map of who owns what, which is why Snowflake-style systems end up next to a [[Coordination Services|coordination service]].

### Order and Why Indexes Care

*Whether new IDs arrive in order decides where inserts land. In one B-tree, in-order is cheap; across range partitions, in-order is a hotspot.*

- **Single-node B-tree.** Monotonic keys append at the rightmost leaf, which stays in memory. Random keys land on any leaf, so the working set is the whole index. RFC 9562 says non-time-ordered versions such as UUIDv4 "have poor database-index locality" (§2.1). Flickr rejected GUIDs in 2010 because "GUIDs are big, and they index badly in MySQL" ([Flickr](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)). In Postgres the cost also shows up as write-ahead log volume, since each newly touched page gets a full-page image after a checkpoint ([[Write-Ahead Logging]]).
- **Range-partitioned cluster.** Bigtable, Spanner, CockroachDB and TiKV keep keys sorted and split them into ranges. Monotonic keys all go to the last range: Spanner says rows with keys "such as monotonic auto-incrementing keys" "tend to land in the same split" and "can create a hotspot" ([Spanner](https://docs.cloud.google.com/spanner/docs/primary-keys-overview)); TiDB warns that `AUTO_INCREMENT` "might cause hotspot in production environments" ([TiDB](https://docs.pingcap.com/tidb/stable/auto-increment)). See [[Hot Keys and Cache Stampedes]].
- **Hash-partitioned cluster.** Order doesn't matter for placement (the hash scatters it), but it still matters for each node's local index.

A time-prefixed ID such as UUIDv7 or Snowflake behaves like a monotonic key for placement in a range-partitioned store, since its leading bits grow with the clock. That is an inference from how range partitioning works rather than a vendor statement; Spanner and CockroachDB recommend UUIDv4 and CockroachDB calls other UUID variants "largely untested" ([CockroachDB](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview)).

### The Birthday Bound

*Random IDs collide far sooner than intuition says: around the square root of the space. That is why 64 random bits are not enough and 122 are.*

If you draw $n$ IDs uniformly from $N = 2^b$ possible values, the chance that any two are equal is approximately

$$
p \approx 1 - e^{-n^2 / (2N)} \approx \frac{n^2}{2^{b+1}} \quad (n \ll \sqrt{N})
$$

**In plain English:** collisions become likely once you've made about $\sqrt{N} = 2^{b/2}$ IDs, not $N$ of them.

**Worked example.**

| Scheme | Random bits $b$ | IDs made $n$ | Collision chance |
|---|---|---|---|
| Random 64-bit integer | 64 | $2^{32} \approx 4.3$ billion | $1 - e^{-0.5} \approx$ **39%** |
| UUIDv4 | 122 | $2^{36} \approx 69$ billion | $2^{72}/2^{123} = 2^{-51} \approx 4.4 \times 10^{-16}$ |

Four billion rows is an ordinary table size, so a random 64-bit key is a coin flip. That is why 64-bit schemes (Snowflake, Instagram) partition the space instead of drawing it randomly, and why random schemes use 122 (UUIDv4), 80 (ULID, per millisecond) or 128 (KSUID, per second) random bits. RFC 9562 adds that distributed generators "MUST be willing to rely on the random number source at all hosts" (§6.4): the bound only holds if the randomness is real.

## ***How We Got Here***
---
*The story runs from "one counter in one database" through ticket servers and Snowflake (2010) to a standardized time-ordered UUID (2024) that databases now generate natively.*

| Year | Development | What it added |
|---|---|---|
| 2005 | RFC 4122 standardizes UUIDs (from the earlier DCE design): v1 (time + node address), v3/v5 (name hash), v4 (random) | 128-bit IDs any machine can make; v1's timestamp fields are not stored most-significant-first, so it sorts badly |
| Jan 2006 | Flickr ticket servers in production | Two MySQL servers, odd and even, as a cheap ID service |
| Jun 2010 | Twitter announces Snowflake (rolled out later that year) for the move off MySQL | 64-bit time + worker + sequence IDs with no per-ID coordination ([Wikipedia](https://en.wikipedia.org/wiki/Snowflake_ID)) |
| c. 2011–2012 | Instagram's in-Postgres Snowflake variant (its code's epoch is 24 Aug 2011) | Shard ID inside the ID; no extra service |
| 2010s | ULID, Segment's KSUID (epoch May 2014), MongoDB's time + random + counter ObjectId; Discord's snowflakes (2015 epoch) | Sortable IDs without a worker registry; snowflakes as public API IDs, served as strings |
| 2017 | Meituan's Leaf: database segment mode and ZooKeeper-backed Snowflake mode | Productized sequence caching with double buffering |
| 2010s | Distributed SQL picks scattering defaults: CockroachDB `unique_rowid()` and UUIDv4, TiDB `AUTO_RANDOM` (v3.1.0), later Spanner bit-reversed sequences | Avoid the last-range hotspot |
| May 2024 | RFC 9562 obsoletes RFC 4122; adds UUIDv6, v7, v8 | A standard sortable UUID; says to use v7 instead of v1 and v6 where possible |
| 2024–2025 | MariaDB 11.7 `UUID_v7()`; PostgreSQL 18 `uuidv7()` (25 Sep 2025); Python 3.14 `uuid.uuid7()` | Native time-ordered UUIDs |
| Feb 2026 | Aurora DSQL adds identity columns and sequences | Cached sequences on a distributed SQL engine, with UUIDs still recommended |

## ***How It Works***
---
*Six families of scheme, from the most coordinated to the least. Most production systems combine two: a cached sequence or Snowflake for internal keys, a random UUID for anything exposed.*

### Central Counters and Ticket Servers

*One server owns the counter. It is simple and gives small, ordered IDs, and it is the thing that falls over.*

Flickr's 2010 post is the classic. Each ticket server holds one table:

```sql
CREATE TABLE Tickets64 (
  id   bigint(20) unsigned NOT NULL auto_increment,
  stub char(1) NOT NULL default '',
  PRIMARY KEY (id),
  UNIQUE KEY stub (stub)
);
-- get an ID:
REPLACE INTO Tickets64 (stub) VALUES ('a');
SELECT LAST_INSERT_ID();
```

`REPLACE` deletes the old row "before the new row is inserted", so the table stays one row long while `id` keeps climbing. To avoid a single point of failure without replication or locking, Flickr ran two servers with `auto-increment-increment = 2`, one at offset 1 (odd IDs) and one at offset 2 (even), with clients round-robining between them. The halves drift apart (a few hundred thousand more odd IDs than even), which "harms no one". In production since January 2006, it "works shockingly well for us" ([Flickr](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)).

Two lessons carry forward. Splitting by parity is partitioning the space, generalized as "offset $k$ of $n$." And once there are two servers, IDs are no longer in creation order across them, which Instagram later listed as the reason not to use this design: multiple ticket databases "can't guarantee time-sortability" ([Instagram](https://instagram-engineering.com/1cf5a71e5a5c)).

### Block Allocation: Caching a Sequence per Node or Shard

*Keep one shared counter, but have each node take a block of numbers at a time and hand them out from memory. One coordinated write now covers a thousand rows.*

```mermaid
sequenceDiagram
    participant A as Node A
    participant C as Shared counter (replicated row)
    participant B as Node B
    A->>C: reserve 100 (next_id 1 → 101)
    C-->>A: block 1..100
    B->>C: reserve 100 (next_id 101 → 201)
    C-->>B: block 101..200
    Note over A: inserts get 1, 2, 3 ...
    Note over B: inserts get 101, 102 ...
    Note over A: crashes after using 1..40
    A->>C: on restart, reserve 100 (201 → 301)
    Note over A,C: 41..100 are never used (a gap)
```

**Worked example (3 events, block size 100).** Node A inserts first (ID 1), then node B (ID 101), then node A again (ID 2). The IDs are unique but out of commit order: 1, 101, 2. If A crashes after ID 40, IDs 41 to 100 are gone. Postgres's docs describe exactly this: with a cache greater than one, "any numbers allocated but not used within a session will be lost", and "you should only assume that the `nextval` values are all distinct, not that they are generated purely sequentially." Separately, `nextval` is "never rolled back", so sequences "cannot be used if 'gapless' assignment of sequence numbers is needed" ([PostgreSQL 18](https://www.postgresql.org/docs/18/sql-createsequence.html)).

**Cost model.** If each of $k$ nodes issues $r$ IDs per second with block size $B$, the shared counter sees

$$
\text{counter writes/s} = \frac{k \cdot r}{B}
$$

**In plain English:** a bigger block divides the coordinated work by the block size, and makes gaps and reordering bigger by the same factor. With 20 nodes at 50,000 IDs/s each, a block of 1,000 means 1,000 counter writes a second; TiDB's default block of 30,000 means about 33.

How systems apply it:

| System | Where the block lives | Default block | Notes |
|---|---|---|---|
| PostgreSQL `CACHE n` | Per session | 1 (no cache) | Unused values lost at session end ([docs](https://www.postgresql.org/docs/18/sql-createsequence.html)) |
| CockroachDB `CACHE` / `PER NODE CACHE` | Per session / per node | 1 / 256 | Node cache shared by all sessions "reduces the chance of creating large gaps" ([docs](https://docs.cockroachlabs.com/docs/v25.2/create-sequence)) |
| TiDB `AUTO_INCREMENT` | Per TiDB server | 30,000 | Unique, increasing per server only; `AUTO_ID_CACHE 1` switches to a centralized in-memory allocator (v6.4.0) for "strictly increasing IDs with minimal gaps" ([docs](https://docs.pingcap.com/tidb/stable/auto-increment)) |
| Vitess sequences | Primary tablet of an unsharded keyspace | `cache` column | Table row holds `id` (always 0), `next_id`, `cache`; a crash loses the reserved chunk ([docs](https://vitess.io/docs/reference/features/vitess-sequences)) |
| Aurora DSQL | Per session | Configurable | `CACHE >= 65536` suggested for high rates, `CACHE 1` for "hundreds per second or less"; "Gaps are inevitable" ([AWS](https://aws.amazon.com/blogs/database/working-with-identity-columns-and-sequences-in-aurora-dsql)) |
| Meituan Leaf (segment) | ID service in front of a DB table | `step` per business tag | Preloads the next segment once the current one is 10% used (double buffer) so callers never wait on the database ([Leaf write-up](https://besthub.dev/articles/design-and-implementation-of-meituan-s-distributed-id-generation-system-leaf-0eb3ad97c68b)) |

Leaf reported about 50,000 QPS with 1 ms TP999 on a 4-core, 8 GB machine ([Leaf](https://github.com/zhaoyb/Leaf)). Its double buffer is the general fix for the tail-latency spike when a block runs out: fetch the next block in the background before you need it.

### Snowflake-Style IDs

*Pack a timestamp, a generator ID and a per-generator counter into 64 bits. No per-ID coordination at all, at the price of trusting the clock and assigning generator IDs carefully.*

Twitter's layout, from its 2010 source ([IdWorker.scala](https://github.com/twitter-archive/snowflake/blob/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)):

```mermaid
packet-beta
  0-0: "sign (0)"
  1-41: "ms since 2010-11-04 01:42:54.657 UTC (41 bits)"
  42-46: "datacenter (5)"
  47-51: "worker (5)"
  52-63: "sequence (12)"
```

$$
\text{id} = (t_{ms} - \text{epoch}) \ll 22 \;\;|\;\; \text{dc} \ll 17 \;\;|\;\; \text{worker} \ll 12 \;\;|\;\; \text{seq}
$$

**In plain English:** the top bits are time, so IDs sort by creation time to the millisecond; the middle bits say which of 1,024 workers made it; the bottom bits count up to 4,096 IDs within one millisecond on that worker.

**Worked example.** A tweet created at 2026-11-29 17:30:00.000 UTC by datacenter 3, worker 7, sequence 5:

1. $t - \text{epoch} = 1{,}795{,}973{,}400{,}000 - 1{,}288{,}834{,}974{,}657 = 507{,}138{,}425{,}343$ ms.
2. $507{,}138{,}425{,}343 \ll 22 \;|\; 3 \ll 17 \;|\; 7 \ll 12 \;|\; 5 = $ **2127092725970268165**.
3. Decoding reverses it: `id >> 22` gives the time, `(id >> 17) & 31` gives 3, `(id >> 12) & 31` gives 7, `id & 4095` gives 5.

That ID is larger than $2^{53}$. A JavaScript number rounds it to 2127092725970268160, **a different ID, 5 lower**. This is why X's docs say "In JavaScript, integers are limited to 53 bits" and "Always use string IDs in your code" (`id_str`) ([X docs](https://docs.x.com/fundamentals/x-ids)), and why Discord's API returns snowflakes as strings to avoid "integer overflows in some languages" ([Discord](https://docs.discord.com/developers/reference)).

**Capacity.** $2^{41}$ ms is about 69.7 years, so Twitter's epoch runs out around 2080. Each worker can make 4,096 IDs per millisecond (about 4.1 million per second); when the 12-bit sequence wraps inside one millisecond, the worker busy-waits for the next one (`tilNextMillis`).

**The clock rule.** If the clock reads earlier than the last ID's timestamp, Twitter's worker throws "Clock moved backwards. Refusing to generate id for %d milliseconds." Waiting is the only safe choice: issuing IDs for a millisecond already used could repeat a sequence number. Leaf waits out small rollbacks (5 ms or less) and fails on larger ones ([Leaf write-up](https://besthub.dev/articles/design-and-implementation-of-meituan-s-distributed-id-generation-system-leaf-0eb3ad97c68b)). The hard case is a restart: a worker that comes back with a clock behind its last run has no memory of what it issued. Keeping time sane is [[Clock Synchronization]]'s job; [[Time and Clocks]] explains why wall clocks can't be fully trusted.

**Who owns a worker ID.** Ten bits is only 1,024 owners, and two live processes with the same worker ID will collide. Options in use:

- **Static config** per host. Simple; breaks with autoscaling and container reuse.
- **[[Coordination Services|ZooKeeper]] sequential nodes.** Twitter's Snowflake used ZooKeeper (Instagram named ZooKeeper and the Snowflake servers as the moving parts it wanted to avoid). Leaf registers each service under a persistent sequential node and caches the number locally so a restart works while ZooKeeper is down.
- **Leases.** A worker ID held under a lease, renewed while alive and not reused until well after it expires, is the safe general form; see [[Leases and Fencing]].

**Variants.**

| Scheme | Layout | Epoch | Notes |
|---|---|---|---|
| Twitter Snowflake | 1 + 41 ms + 5 dc + 5 worker + 12 seq | 2010-11-04 | Strings in the API |
| Discord | 42 ms + 5 worker + 5 process + 12 increment | 2015-01-01 | 42 time bits, about 139 years |
| Instagram | 41 ms + 13 logical shard + 10 seq | Custom (code: Aug 2011) | Made in Postgres by PL/pgSQL; shard in the ID ([[Sharded Postgres#IDs Without a Single Sequence|Sharded Postgres]]) |
| Sonyflake v2 | 39 time (10 ms units) + 8 seq + 16 machine, configurable | 2025-01-01 default | About 174 years, about 25,600 IDs/s per machine by default ([pkg.go.dev](https://pkg.go.dev/github.com/sony/sonyflake/v2@v2.2.0)) |
| CockroachDB `unique_rowid()` | Timestamp + node ID | n/a | "likely to be globally unique" unless a node makes 100,000+ IDs a second; gaps, no strict order ([docs](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview)) |

Instagram's twist matters for sharding: the 13 bits are a *logical* shard (several thousand of them, mapped onto fewer Postgres servers), so an ID still routes correctly after its logical shard moves to another machine ([Instagram](https://instagram-engineering.com/1cf5a71e5a5c)).

### Random IDs: UUIDv4

*Draw 122 random bits and stop worrying. No clocks, no registry, safe to expose, and in a range-partitioned database the scatter is a feature.*

A version-4 UUID is 128 bits with 4 version bits and 2 variant bits fixed, leaving 122 random. By [[#The Birthday Bound|the birthday bound]], collisions are negligible at any realistic volume as long as the generator uses a good random source. Its strengths and weaknesses are the mirror image of Snowflake's:

- **Placement.** Spanner: UUIDv4 values are "roughly uniformly distributed across the key space which prevents hotspots at scale" and "effectively unique regardless of where they are generated" ([Spanner](https://docs.cloud.google.com/spanner/docs/primary-key-default-value)). CockroachDB's `gen_random_uuid()` spreads new rows across ranges so "multiple nodes share the load."
- **Locality.** On one B-tree, recent rows are scattered: Buildkite noted "the most recent data will be randomly dispersed within an index," lowering the cache hit ratio ([Buildkite](https://buildkite.engineering/goodbye-integers-hello-uuids)).
- **Size.** 16 bytes against 8, in every index and foreign key.
- **Security.** Unguessable, and RFC 9562 recommends v4 where that matters, but adds that no UUID may be used as a "security capability" (an ID whose mere possession grants access) (§8).

### Time-Ordered Random IDs: UUIDv7, ULID, KSUID, ObjectId

*Put a timestamp in front of random bits. You get UUID-style independence with Snowflake-style index locality, and no worker registry, at 96 to 160 bits.*

UUIDv7 ([RFC 9562 §5.7](https://www.rfc-editor.org/rfc/rfc9562.html)):

```mermaid
packet-beta
  0-47: "unix_ts_ms (48 bits)"
  48-51: "ver (0111)"
  52-63: "rand_a (12)"
  64-65: "var (10)"
  66-127: "rand_b (62 bits)"
```

Example: a UUIDv7 made at 2026-11-29 17:30:00.000 UTC starts with the 48-bit millisecond count `0x01a2285b45c0`, so it reads `01a2285b-45c0-7…-…`, and every UUIDv7 from later that day sorts after it.

Within one millisecond, ordering is up to the generator. RFC 9562 §6.2 gives three methods:

1. **Fixed-length counter** right after the timestamp, randomly reseeded each new millisecond.
2. **Monotonic random:** treat the random bits as a counter and increment by a random amount, which keeps them unguessable.
3. **Extra clock precision:** use up to 12 bits of sub-millisecond time in `rand_a`.

If a counter overflows, the generator should wait for the next tick or borrow from the future, and "must not knowingly return duplicates." Implementations differ: PostgreSQL 18 uses method 3 (12 bits of sub-millisecond fraction) and guarantees monotonicity "for all UUIDv7 values generated by the same Postgres session" ([Nile](https://www.thenile.dev/blog/uuidv7)); Python 3.14's `uuid7()` uses "a 42-bit counter to guarantee monotonicity within a millisecond" ([Python docs](https://docs.python.org/3.14/library/uuid.html)). Neither orders IDs made by different processes in the same millisecond.

| Format | Size | Time part | Rest | Text form | Order within a tick |
|---|---|---|---|---|---|
| UUIDv7 | 128 bits | 48-bit Unix ms (lasts to about year 10889) | 74 bits random or counter | 36-char UUID | Generator's choice (§6.2) |
| ULID | 128 bits | 48-bit Unix ms | 80 random | 26 chars Crockford Base32 | Increment random part; error on overflow ([spec](https://github.com/ulid/spec)) |
| KSUID | 160 bits | 32-bit seconds since 2014-05-13 (about 136 years) | 128 random | 27 chars base62 | None (seconds only) ([Segment](https://github.com/segmentio/ksuid)) |
| MongoDB ObjectId | 96 bits | 32-bit Unix seconds | 5-byte per-process random + 3-byte counter (random start) | 24 hex | Per process via counter ([docs](https://www.mongodb.com/docs/manual/reference/method/objectid/)) |
| UUIDv6 | 128 bits | UUIDv1's 60-bit time, reordered big-endian | Clock seq + node | 36 chars | For UUIDv1 users; RFC says prefer v7 |

**Worked example (5 inserts, 2 app servers, one Postgres B-tree).** Servers P and Q each insert at 12:00:00.000 to .002. With UUIDv4, the five keys land on five random leaves of a 10 GB index; with UUIDv7 they share the leading 48 bits up to the last few, so all five land on the rightmost leaf (or two), which is already cached. P's and Q's keys within the same millisecond interleave by their random bits, so "sorted by key" is only "sorted by millisecond." That's the locality Buildkite and Flickr wanted, and also exactly the pattern that makes one range hot in a range-partitioned store.

### Spreading Writes on Purpose

*Distributed SQL engines that range-partition keys often want the opposite of time order. They keep the convenience of an integer and scramble where it lands.*

- **Bit-reversed sequences (Spanner).** A private counter is incremented normally, and its output is bit-reversed so consecutive values are "evenly distributed across the key space so that they don't cause hotspots." `AUTO_INCREMENT` and `SERIAL` work only after setting `default_sequence_kind` to `bit_reversed_positive`; tables without a primary key get a hidden `rowid` backed by such a sequence ([Spanner](https://docs.cloud.google.com/spanner/docs/primary-key-default-value)). Example with 4-bit values: 1 (`0001`), 2 (`0010`), 3 (`0011`) become 8 (`1000`), 4 (`0100`), 12 (`1100`), spread across the range instead of adjacent.
- **`AUTO_RANDOM` (TiDB, since v3.1.0).** A 64-bit key whose top shard bits (default 5) come from "the hash value of the starting time of the current transaction", above an auto-increment part, so concurrent inserts fan out across up to 32 key prefixes instead of one hot range, while staying unique ([TiDB](https://docs.pingcap.com/tidb/dev/auto-random)).
- **Hash-sharded indexes (CockroachDB).** Keep the sequential key but prefix the index with a hash bucket, which will "distribute sequential traffic uniformly across ranges" at "a small cost to read performance" ([CockroachDB](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview)).
- **Composite keys.** Spanner and CockroachDB both suggest a leading well-distributed column (tenant, shard ID or hash) with the sequential part after it, so order exists within a prefix but not globally. This is the same salting idea as in [[Hot Keys and Cache Stampedes]] and the local-vs-global choice in [[Secondary Indexes]].

### Choosing a Scheme

*Pick by where the key lands and who sees it. Most of the decision follows from two questions.*

```mermaid
flowchart TD
    A[Need an ID] --> B{Where does the primary key live?}
    B -->|One node or hash-partitioned shards with local B-trees| C{Exposed outside the system?}
    B -->|Range-partitioned store: Spanner, CockroachDB, TiDB| D[UUIDv4, bit-reversed sequence, AUTO_RANDOM or hash-sharded index]
    C -->|No, internal only| E{Must fit 64 bits?}
    C -->|Yes, in URLs or APIs| F[UUIDv7 or ULID; UUIDv4 if creation time must not leak]
    E -->|Yes| G[Cached sequence per shard, or Snowflake with leased worker IDs]
    E -->|No| H[UUIDv7]
    D --> I[Optional: a separate cached sequence for human-facing numbers]
```

A common production pattern is two IDs: an internal key chosen for the storage engine and an external one chosen for the API. Aurora DSQL's guidance is a UUID primary key plus a sequence-based display number ([AWS](https://aws.amazon.com/blogs/database/working-with-identity-columns-and-sequences-in-aurora-dsql)).

## ***Where It Is Now***
---
*As of late November 2026, UUIDv7 has become the default suggestion for single-node and sharded-Postgres primary keys, while distributed SQL engines still steer away from time-ordered keys. Native support is spreading but uneven.*

- **The standard.** RFC 9562 (May 2024) obsoleted RFC 4122 and says implementations should use UUIDv7 instead of v1 and v6 where possible ([datatracker](https://datatracker.ietf.org/doc/rfc9562/)).
- **PostgreSQL.** PostgreSQL 18 (25 September 2025) "adds UUIDv7 generation through the uuidv7() function" ([release](https://postgresql.org/about/news/postgresql-18-released-3142/)), with `uuidv4()` as an alias for `gen_random_uuid()`, an optional interval argument to shift the timestamp, and `uuid_extract_timestamp()` support ([Nile](https://www.thenile.dev/blog/uuidv7)).
- **MySQL family.** MariaDB has had `UUID_v4()` and `UUID_v7()` since 11.7 ([MariaDB](https://mariadb.org/always-use-the-right-uuid/)). MySQL's `UUID()` still makes version 1; native UUIDv7 is a verified but open feature request filed in January 2026, with a third-party component as the workaround ([MySQL bug 119729](https://bugs.mysql.com/bug.php?id=119729)).
- **Languages.** Python 3.14 added `uuid6()`, `uuid7()` and `uuid8()` to the standard library ([Python docs](https://docs.python.org/3.14/library/uuid.html)).
- **Distributed SQL.** Spanner's "default recommendation" remains UUIDv4, with bit-reversed sequences for integer keys ([Spanner](https://docs.cloud.google.com/spanner/docs/primary-keys-overview)); CockroachDB still "strongly recommends" UUIDv4 and discourages sequences ([CockroachDB](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview)); TiDB recommends `AUTO_RANDOM` over `AUTO_INCREMENT` ([TiDB](https://docs.pingcap.com/tidb/stable/auto-increment)). Aurora DSQL added identity columns and sequences in February 2026 ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-aurora-dsql-adds-identity-columns-sequence)), with a 5,000-sequence limit per cluster and the advice that "UUIDs remain the recommended choice for primary keys" ([AWS blog, Apr 2026](https://aws.amazon.com/blogs/database/working-with-identity-columns-and-sequences-in-aurora-dsql)).
- **Sharded MySQL and Postgres.** Vitess and PlanetScale's Vitess product generate sharded `auto_increment` values from sequence tables in an unsharded keyspace ([Vitess](https://vitess.io/docs/reference/features/vitess-sequences)); sharded Postgres systems lean on UUIDv7 or Instagram-style IDs ([[Sharded Postgres]]).
- **Snowflake libraries keep evolving.** Sonyflake v2 (v2.2.0) has a configurable bit split and time unit and defaults to a 2025-01-01 start time ([pkg.go.dev](https://pkg.go.dev/github.com/sony/sonyflake/v2@v2.2.0)).
- **A migration gotcha.** Buildkite found that setting the version nibble to 7 broke downstream customer systems that validated UUIDs without knowing v7 ([Buildkite](https://buildkite.engineering/goodbye-integers-hello-uuids)). Validators written against RFC 4122 still turn up.

## ***Trade-offs & Open Problems***
---
*No scheme wins on every axis. The live questions are about clocks, ownership, privacy and what "ordered" can honestly promise.*

| Scheme | Coordination per ID | Size | Order | Clock trust | Main risk |
|---|---|---|---|---|---|
| Single sequence | Every ID | 64 | Strict (cache 1) | None | Bottleneck, SPOF |
| Cached sequence blocks | Every $B$ IDs | 64 | Per node only | None | Gaps; reorder across nodes |
| Snowflake | None (worker ID once) | 64 | By ms, k-sorted | High | Clock rollback; duplicate worker IDs |
| UUIDv4 | None | 128 | None | None | Index locality, size |
| UUIDv7 / ULID | None | 128 | By ms | Moderate | Hot last range in range-partitioned stores; leaks time |
| Bit-reversed / `AUTO_RANDOM` | Counter (cached) | 64 | None by design | None | No time order for range scans |

- **Clocks are a correctness input for Snowflake.** A worker that restarts with its clock behind its last-issued timestamp can repeat IDs, and refusing to serve during a rollback turns clock trouble into an outage. VM snapshots and restores make it worse: a restored guest can come back with an old clock and an already-used worker ID ([[Time in Virtual Machines]]). Time-ordered UUIDs only degrade ordering in that case, since their random tail still keeps them unique.
- **Generator identity is a lease problem.** A worker ID is a resource that two processes must never hold at once; container rescheduling and network partitions make that hard without [[Leases and Fencing|leases]] and a gap before reuse.
- **Copies break partition-the-space schemes.** Restoring a backup ([[Backup and Point-in-Time Recovery]]), branching a database or cloning a VM copies the sequence position or worker state, so both copies mint the same IDs ([[Database Branching and Zero-Copy Clones]]). Random IDs survive copying; counters don't.
- **Time leaks.** RFC 9562 calls embedded timestamps "a very small attack surface," but they do reveal when a record was made and, with a counter, creation order (§8). Sequential integers leak more: row counts and growth rate. Exposing UUIDv4 externally and keeping an ordered key internally is the usual answer.
- **"Ordered" rarely means ordered.** Snowflake IDs are ordered by millisecond and worker, cached sequences per node, UUIDv7 per process. None gives commit order across a cluster; X's docs say only "roughly time-ordered." Anything needing real order (pagination cursors that must not skip rows, change feeds) should order by commit timestamp or log position instead ([[Time and Clocks]], [[Change Data Capture]]).
- **Gapless numbering is a different problem.** Invoices and legal sequences need a transactional counter (a row updated in the same transaction), which serializes every insert. Sequences, by design, never promise it.
- **Open:** no standard says how UUIDv7 should behave across processes in the same millisecond, and distributed SQL vendors have not published guidance on time-ordered UUID keys; CockroachDB only calls them "largely untested". Whether engines will offer a built-in "time-ordered but scattered" key (time order within a prefix bucket) remains open.

## ***Resources***
---
*Primary sources first: the RFC, the original posts and source code, and each database's own documentation.*

**Standards and specs**
- [RFC 9562: Universally Unique IDentifiers](https://www.rfc-editor.org/rfc/rfc9562.html) (May 2024), §5.7 UUIDv7, §6.2 monotonicity, §8 security. [Datatracker](https://datatracker.ietf.org/doc/rfc9562/).
- [ULID spec](https://github.com/ulid/spec); [Segment KSUID](https://github.com/segmentio/ksuid); [MongoDB ObjectId](https://www.mongodb.com/docs/manual/reference/method/objectid/).

**Original designs**
- Flickr, [Ticket Servers: Distributed Unique Primary Keys on the Cheap](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/) (Feb 2010).
- Twitter Snowflake, [IdWorker.scala](https://github.com/twitter-archive/snowflake/blob/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala); history in [Wikipedia: Snowflake ID](https://en.wikipedia.org/wiki/Snowflake_ID); [X IDs docs](https://docs.x.com/fundamentals/x-ids).
- Instagram, [Sharding & IDs at Instagram](https://instagram-engineering.com/1cf5a71e5a5c). Note the post's stated epoch (Jan 1, 2011), its code's epoch constant (24 Aug 2011) and its "41 years" (really about 69.7) disagree.
- [Discord API: Snowflakes](https://docs.discord.com/developers/reference).
- Meituan Leaf: [design write-up (2017 repost)](https://besthub.dev/articles/design-and-implementation-of-meituan-s-distributed-id-generation-system-leaf-0eb3ad97c68b) and [README](https://github.com/zhaoyb/Leaf).
- [Sonyflake v2](https://pkg.go.dev/github.com/sony/sonyflake/v2@v2.2.0).

**Database documentation**
- PostgreSQL: [CREATE SEQUENCE](https://www.postgresql.org/docs/18/sql-createsequence.html), [PostgreSQL 18 release](https://postgresql.org/about/news/postgresql-18-released-3142/), [Nile on uuidv7()](https://www.thenile.dev/blog/uuidv7).
- CockroachDB: [performance best practices (unique IDs)](https://docs.cockroachlabs.com/docs/v26.1/performance-best-practices-overview), [CREATE SEQUENCE](https://docs.cockroachlabs.com/docs/v25.2/create-sequence).
- TiDB: [AUTO_INCREMENT](https://docs.pingcap.com/tidb/stable/auto-increment), [AUTO_RANDOM](https://docs.pingcap.com/tidb/dev/auto-random).
- Spanner: [primary keys overview](https://docs.cloud.google.com/spanner/docs/primary-keys-overview), [primary key default values](https://docs.cloud.google.com/spanner/docs/primary-key-default-value).
- [Vitess sequences](https://vitess.io/docs/reference/features/vitess-sequences).
- Aurora DSQL: [identity columns and sequences (Apr 2026)](https://aws.amazon.com/blogs/database/working-with-identity-columns-and-sequences-in-aurora-dsql), [launch note (Feb 2026)](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-aurora-dsql-adds-identity-columns-sequence).
- MariaDB: [Always use the right UUID](https://mariadb.org/always-use-the-right-uuid/); MySQL: [bug 119729](https://bugs.mysql.com/bug.php?id=119729); [Python uuid](https://docs.python.org/3.14/library/uuid.html).

**Practitioner experience**
- Buildkite, [Goodbye to sequential integers, hello UUIDv7!](https://buildkite.engineering/goodbye-integers-hello-uuids) (Sep 2023).

## ***Related Notes***
---
*Where ID choice meets placement, clocks and copies.*

- [[Partitioning]] — Range vs hash placement, and why monotonic keys pile onto the last range.
- [[Sharded Postgres]] — Instagram's in-database Snowflake variant and IDs without a single sequence.
- [[Secondary Indexes]] — Local vs global indexes; the same scatter-vs-locality trade for index keys.
- [[Hot Keys and Cache Stampedes]] — Salting and splitting when sequential keys make a hot range.
- [[Distributed SQL]] — Spanner, CockroachDB and TiDB, whose key defaults this note compares.
- [[Time and Clocks]] — Why wall-clock time is a weak basis for order.
- [[Clock Synchronization]] — Keeping the clocks Snowflake-style IDs depend on in line.
- [[Time in Virtual Machines]] — Restored VMs, stale clocks and regenerating unique state.
- [[Coordination Services]] — ZooKeeper and etcd as registries for worker IDs.
- [[Leases and Fencing]] — Holding a worker ID safely, and not reusing it too soon.
- [[Database Branching and Zero-Copy Clones]] — Why copied sequences collide across branches.
- [[Backup and Point-in-Time Recovery]] — Restored sequences reissue IDs; GitLab's 2017 bump of every sequence by 100,000.
- [[Stateful Signature Key Management for Validators]] — The same never-reissue rule for one-time signing keys, where a repeat allows forgery.
- [[Write-Ahead Logging]] — Where random-key inserts show up as extra log volume.
- [[Change Data Capture]] — Event UUIDs for deduplication, and ordering by log position instead of ID.
- [[Auto-Sharding]] — Shard Manager's and Slicer's choice of app keys vs UUID keys.
