---
tags:
  - distributed-systems
  - databases
  - schema-change
  - ddl
  - migrations
  - sharding
aliases:
  - Distributed Schema Changes
  - Online DDL
status: complete
sources:
  - https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf
  - https://research.google/pubs/online-asynchronous-schema-change-in-f1/
  - https://blog.acolyer.org/2015/01/07/online-aysnchronous-schema-change-in-f1
  - https://buttondown.com/jaffray/archive/online-asynchronous-schema-change-in-f1
  - https://www.cockroachlabs.com/blog/how-online-schema-changes-are-possible-in-cockroachdb/
  - https://docs.cockroachlabs.com/docs/stable/online-schema-changes.md
  - https://docs.cockroachlabs.com/docs/releases/v26.2
  - https://docs.pingcap.com/best-practices/ddl-introduction/
  - https://www.pingcap.com/?p=32503
  - https://docs.cloud.google.com/spanner/docs/schema-updates
  - https://github.blog/2016-08-01-gh-ost-github-s-online-migration-tool-for-mysql
  - https://GitHub.com/github/gh-ost/blob/master/doc/triggerless-design.md
  - https://github.com/github/gh-ost/releases
  - https://docs.percona.com/percona-toolkit/pt-online-schema-change.html
  - https://code.cash.app/introducing-spirit
  - https://vitess.io/docs/user-guides/schema-changes/ddl-strategies
  - https://planetscale.com/blog/gated-deployments-addressing-the-complexity-of-schema-deployments-at-scale
  - https://planetscale.com/blog/revert-a-migration-without-losing-data
  - https://docs.citusdata.com/en/v12.1/develop/reference_ddl.html
  - https://blogs.oracle.com/mysql/post/mysql-80-instant-add-drop-columns
  - https://bugs.mysql.com/bug.php?id=106480
  - https://www.bytebase.com/blog/postgres-schema-migration-evolution.md
  - https://postgresql.org/about/news/postgresql-19-released-3449
  - https://xata.io/blog/migrations-and-exclusive-locks
  - https://cdn.jsdelivr.net/gh/xataio/pgroll@main/README.md
  - https://www.martinfowler.com/bliki/ParallelChange.html
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Costs: Locks, Rewrites, Backfills|Three Costs: Locks, Rewrites, Backfills]]
    - [[#The Lock Queue|The Lock Queue]]
    - [[#Schema Versions and the Two-Version Rule|Schema Versions and the Two-Version Rule]]
    - [[#Expand, Migrate, Contract|Expand, Migrate, Contract]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#In-Place Online DDL on One Node|In-Place Online DDL on One Node]]
    - [[#Shadow Tables: Copy, Catch Up, Cut Over|Shadow Tables: Copy, Catch Up, Cut Over]]
    - [[#F1: Intermediate States and Schema Leases|F1: Intermediate States and Schema Leases]]
    - [[#F1's Descendants: CockroachDB, TiDB, Spanner|F1's Descendants: CockroachDB, TiDB, Spanner]]
    - [[#DDL Across Shards|DDL Across Shards]]
    - [[#Keeping the Application Compatible|Keeping the Application Compatible]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Changing a table's shape while it serves traffic is hard for four separate reasons: locks, data rewrites, many servers that switch schema at different moments, and application code that ships on its own schedule. Every online schema change technique is an answer to one or more of those four.*

- **Make it metadata-only when you can.** Many changes (adding a nullable column, a column with a constant default, dropping a column in MySQL 8.0.29+) now touch only the catalog. MySQL's `ALGORITHM=INSTANT` stamps rows with a row version so old rows are read in the new shape; Postgres 11 made `ADD COLUMN ... DEFAULT` "a metadata-only change" for non-volatile defaults ([Oracle MySQL blog](https://blogs.oracle.com/mysql/post/mysql-80-instant-add-drop-columns); [Bytebase, Aug 2026](https://www.bytebase.com/blog/postgres-schema-migration-evolution.md)).
- **Even "instant" DDL needs a brief exclusive lock,** and a DDL waiting for it blocks every query behind it. Always set a short lock timeout and retry ([Xata](https://xata.io/blog/migrations-and-exclusive-locks); [MySQL bug 106480](https://bugs.mysql.com/bug.php?id=106480)).
- **When data must be rewritten, copy to a shadow table.** pt-online-schema-change uses triggers, gh-ost and Spirit tail the binary log, Vitess uses VReplication. All three steps are the same: copy rows in chunks, apply the changes that arrive meanwhile, then swap tables under a short lock.
- **In a distributed database the hard part is that servers don't switch schema at once.** F1's protocol (Rae et al., VLDB 2013) moves each change through intermediate states (absent, delete-only, write-only, public) and uses schema leases so that at most two adjacent versions are ever live. CockroachDB, TiDB and Spanner all follow this shape.
- **Across shards there is no atomic DDL.** Citus propagates DDL from the coordinator; Vitess runs one migration per shard and PlanetScale holds every shard's cut-over until all are ready, which narrows but doesn't remove the mixed-schema window ([PlanetScale, 2022](https://planetscale.com/blog/gated-deployments-addressing-the-complexity-of-schema-deployments-at-scale)).
- **Now (Nov 2026):** PostgreSQL 19 (November 19, 2026) adds `REPACK (CONCURRENTLY)` to rebuild a table "without blocking reads or writes"; gh-ost gained checkpoints, experimental reverts and MariaDB support in its 2026 releases; TiDB X builds indexes on a separate worker pool through object storage at up to 5.5M rows/s; CockroachDB 26.2 keeps moving statements onto its declarative schema changer.

## ***The Problem***
---
*A schema change is a change to the meaning of every row, applied to a live system by many processes that can't all be told at the same instant. Do it naively and you either stop the world or corrupt data.*

The textbook `ALTER TABLE` takes an exclusive lock, rewrites the table and releases the lock. On a laptop that is a second. On a busy 2 TB production table it is hours of downtime. Four separate problems stack up:

| Problem | What goes wrong | Typical fix |
|---|---|---|
| **Locks** | DDL needs exclusive access to the table's definition; while it waits, every other query queues behind it | Metadata-only changes, short lock timeouts with retries |
| **Rewrites** | Changing a column type or the primary key means rewriting every row | Shadow table plus change capture, or a background backfill |
| **Many servers** | In a cluster, some servers run the new schema while others still run the old one; their writes can contradict each other | Intermediate states with at most two versions live ([[#F1: Intermediate States and Schema Leases|F1]]) |
| **Many shards** | The same DDL must land on every shard; a failure on shard 17 of 32 leaves a mixed schema ([[Sharded Postgres]]) | Coordinated propagation, gated cut-over, revert windows |
| **Application code** | Old app versions still run during a deploy and read or write the old shape | [[#Expand, Migrate, Contract|Expand, migrate, contract]] |

The third row is what makes this a distributed-systems problem rather than a database tuning problem. F1's paper states the setting directly: a globally distributed database "with shared data", stateless servers and no global membership, where servers switch to a new schema at different times ([Rae et al., VLDB 2013](https://research.google/pubs/online-asynchronous-schema-change-in-f1/)). You can't send a message to "all servers" because you don't know who they are.

## ***Foundations***
---
*Four ideas carry the topic: which changes are cheap and which are expensive, why a waiting DDL is as bad as a running one, why two schema versions can be live but not three, and how application deploys line up with schema deploys.*

### Three Costs: Locks, Rewrites, Backfills

*Classify any change by what it must touch: only the catalog, every existing row, or a new derived structure that must be filled. The cost differs by orders of magnitude.*

| Kind | Examples | Cost |
|---|---|---|
| **Catalog only** | Add a nullable column; add a column with a constant default (Postgres 11+, MySQL `INSTANT`); rename; drop a column (MySQL 8.0.29+ `INSTANT`, Postgres marks it dropped) | Milliseconds, but still a brief exclusive lock |
| **Validate** | Add `NOT NULL`, a `CHECK` or a foreign key to existing data | A full scan, but no rewrite; can often run under a weak lock (`NOT VALID` then `VALIDATE`) |
| **Backfill** | Create an index; add a stored computed column | A full scan plus new writes, while new rows keep arriving |
| **Rewrite** | Change a column's type; change the primary key or shard key | Every row copied |

Spanner's own estimates follow the same split: `ADD COLUMN` and `DROP COLUMN` take minutes, while `CREATE INDEX` on an existing table and an `ALTER COLUMN` that needs validation take "minutes to hours" ([Spanner docs](https://docs.cloud.google.com/spanner/docs/schema-updates)).

### The Lock Queue

*Most outages blamed on schema changes are not caused by the DDL running; they are caused by the DDL waiting. A queued exclusive lock blocks everything behind it.*

In Postgres an `ALTER TABLE` asks for `ACCESS EXCLUSIVE`, which conflicts with every other lock. If a long `SELECT` already holds a lock on the table, the `ALTER` waits, and then "any other statements that require a lock on the `users` table are now queued behind this ALTER TABLE statement" ([Farries, Xata, 2024](https://xata.io/blog/migrations-and-exclusive-locks)). A one-millisecond catalog change has turned into a full outage that lasts as long as the slowest open query.

MySQL has the same shape with metadata locks. Its docs once said `ALGORITHM=INSTANT` takes no metadata locks; a 2022 bug report showed it waits for an exclusive one behind open transactions, and MySQL called this "a missing piece in our documentation" and revised the docs ([bug 106480](https://bugs.mysql.com/bug.php?id=106480)).

The fix is the same everywhere:

1. Set a short lock timeout on the migration session (Xata notes values under 2 seconds are common).
2. On timeout, back off and retry, because "Postgres does not provide any mechanism by which such statements can be automatically retried" ([Xata](https://xata.io/blog/migrations-and-exclusive-locks)).
3. Keep long transactions off the table while migrating.

Worked example: a reporting query has held `users` for 40 s. At $t = 0$ a migration runs `ALTER TABLE users ADD COLUMN nickname text` with no timeout. Every login query that arrives from $t = 0$ to $t = 40$ s queues behind it; at 2,000 logins/s that is 80,000 stalled requests and a pile of timeouts. With `lock_timeout = '1s'`, the `ALTER` gives up at $t = 1$ s, about 2,000 requests saw a one-second blip, and the migration retries after the report finishes.

### Schema Versions and the Two-Version Rule

*In a cluster, "the schema" is really a sequence of versions, and different servers hold different ones at the same moment. Correctness comes from making sure only two adjacent versions are ever in use, and that those two are compatible.*

F1 gives each server a **schema lease**: a server may use a schema version only while its lease is valid, leases are "typical values of multiple minutes", and "if a server is unable to renew its lease, it terminates" ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)). The change process publishes each new version and then waits at least one lease period before publishing the next. Write fencing closes the last gap: "no write operation can commit if the schema it is based on has an expired lease."

Let $L$ be the lease period and $t_k$ the time version $v_k$ is published. Once $v_k$ is out, no new lease on $v_{k-1}$ is granted, so every lease on $v_{k-1}$ ends by $t_k + L$. If the process waits

$$
t_{k+1} - t_k \;\ge\; L
$$

then at any moment $t$ with $t_k \le t < t_{k+1}$:

$$
\{\text{versions in use at } t\} \;\subseteq\; \{v_{k-1}, v_k\}, \qquad \text{and for } t \ge t_k + L:\; \subseteq \{v_k\}
$$

**In plain English:** wait one lease before every step, and nobody can be more than one step behind. So you only ever need to prove that each *pair of neighbors* is safe, never an arbitrary mix.

**Worked example** (3 servers, $L = 5$ min). $v_1$ (index in delete-only) is published at 10:00. Server A picks it up at 10:00:05, B at 10:01, C is partitioned and its $v_0$ lease runs out at 10:04, so C terminates (and its in-flight writes are fenced). At 10:05 the process publishes $v_2$ (write-only). From 10:05 to 10:10 the cluster may hold $v_1$ and $v_2$, never $v_0$ and $v_2$. Each step costs about one lease, which is why F1 reports a typical change without data reorganization takes 10 to 20 minutes ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)).

The same idea appears in [[Leases and Fencing]] (a lease bounds how long a stale holder can act) and in [[Cluster Metadata and Routing]] (who serves which version of the metadata).

### Expand, Migrate, Contract

*The database is not the only thing with two versions live. During a rolling deploy, old and new application code run side by side, so the schema must suit both.*

Danilo Sato's "parallel change" is "a pattern to implement backward-incompatible changes to an interface in a safe manner" in three phases ([Fowler bliki, 2014](https://www.martinfowler.com/bliki/ParallelChange.html)):

1. **Expand:** add the new shape beside the old (a new column, a new table, a view).
2. **Migrate:** dual-write, backfill, switch readers, then switch writers.
3. **Contract:** drop the old shape once nothing uses it.

It is the two-version rule again, applied to application code instead of database servers. Renaming `users.name` to `users.full_name` becomes: add `full_name`; write both; backfill; read `full_name`; stop writing `name`; drop `name`. Six steps for one rename, but each one is compatible with its neighbor.

## ***How We Got Here***
---
*Online schema change grew up in two places at once: MySQL operators building external copy tools because the database couldn't do it, and Google's F1 team proving how to do it inside a distributed database. The two lines are now converging.*

```mermaid
timeline
    title Online schema change
    2006 : Postgres 8.2 CREATE INDEX CONCURRENTLY
    2011-2014 : Postgres NOT VALID constraints and weaker VALIDATE lock
    2013 : F1 paper - intermediate states and schema leases
    2014 : Parallel change (expand, migrate, contract) named
    Before 2016 : Trigger-based copy tools (Facebook OSC, pt-online-schema-change)
    2016 : gh-ost - triggerless copy from the binlog
    2018 : MySQL 8.0.12 INSTANT ADD COLUMN
         : Postgres 11 fast ADD COLUMN DEFAULT
    2022 : MySQL 8.0.29 INSTANT add/drop anywhere
         : PlanetScale gated deployments and 30-minute reverts
    2023 : Spirit - parallel, resumable binlog copy
    2025 : Postgres 18 NOT VALID not-null constraints
    2026 : TiDB X global-sort index builds
         : gh-ost checkpoints, reverts, MariaDB
         : Postgres 19 REPACK CONCURRENTLY
```

**Postgres chips away at the lock (2006–2026).** Bytebase's history lists the steps: `CREATE INDEX CONCURRENTLY` in 8.2 (2006), `NOT VALID` foreign keys in 9.1 and CHECK constraints in 9.2, a weaker lock for `VALIDATE CONSTRAINT` in 9.4 "so the validation scan proceeds while normal reads and writes continue", fast `ADD COLUMN ... DEFAULT` in 11, `REINDEX CONCURRENTLY` in 12, `DETACH PARTITION CONCURRENTLY` in 14, `NOT VALID` not-null constraints in 18 ([Bytebase, Aug 2026](https://www.bytebase.com/blog/postgres-schema-migration-evolution.md)).

**MySQL operators build copy tools.** MySQL long rebuilt tables for most `ALTER`s, so operators built tools that rebuild a copy instead: Facebook's OSC and Percona's pt-online-schema-change use triggers on the original table to forward writes to the copy ([pt-osc docs](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html)). GitHub's gh-ost (August 2016) dropped the triggers and read the binary log instead, because trigger-based tools add writes inside every user transaction ([GitHub blog](https://github.blog/2016-08-01-gh-ost-github-s-online-migration-tool-for-mysql); [design doc](https://GitHub.com/github/gh-ost/blob/master/doc/triggerless-design.md)).

**Google formalizes it (2013).** F1, the database behind AdWords, ran on about 1,500 servers across five datacenters and applied schema changes twice a week. Its paper gave a formal model of when a schema change corrupts data, showed many common changes do, and replaced each with a sequence of safe steps. The model "found two subtle bugs in our production system" ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)). CockroachDB and TiDB later adopted the same states.

**Databases absorb the tools (2018–2026).** MySQL's `INSTANT` algorithm (8.0.12, then redesigned in 8.0.29) removed the need for a copy for many column changes. Vitess built online DDL into the database proxy on top of VReplication and dropped its gh-ost and pt-osc strategies ("not supported as of v22") ([Vitess docs](https://vitess.io/docs/user-guides/schema-changes/ddl-strategies)). Cash App's Spirit (October 2023) tries `INSTANT` first and only copies when it must ([Cash App](https://code.cash.app/introducing-spirit)).

## ***How It Works***
---
*Six mechanisms, from cheapest to most involved: change only metadata, copy into a shadow table, step a cluster through intermediate states, scale that up in distributed SQL, push DDL to many shards, and keep the app compatible throughout.*

### In-Place Online DDL on One Node

*The cheapest change never touches the rows. Databases now record enough metadata to read old rows in the new shape.*

**MySQL `ALGORITHM=INSTANT`.** Since 8.0.29, InnoDB can add or drop a column at any position instantly. Each row records the table's row version at insert time in a previously unused bit of the record header, and rows are converted to the latest version when read. The limit is "at max 64 ALTER TABLE operations to ADD/DROP columns" per table; past that a rebuild is needed, and `OPTIMIZE TABLE` or `TRUNCATE` reset the count ([Oracle MySQL blog](https://blogs.oracle.com/mysql/post/mysql-80-instant-add-drop-columns)). Tables with full-text indexes or `ROW_FORMAT=COMPRESSED` can't use it.

**Postgres.** The safe patterns are:

| Change | Safe recipe |
|---|---|
| Add column with default | Plain `ADD COLUMN ... DEFAULT const` (Postgres 11+, no rewrite) |
| Add index | `CREATE INDEX CONCURRENTLY` (slower, two scans, no write block) |
| Add FK or CHECK | `ADD CONSTRAINT ... NOT VALID`, then `VALIDATE CONSTRAINT` under a weaker lock |
| Add NOT NULL | Postgres 18: `NOT VALID` not-null constraint, then validate |
| Rebuild a bloated table | Postgres 19: `REPACK (CONCURRENTLY)` |
| Change column type | No in-place path for most types; use expand/contract or a shadow table |

Every row of that table still needs `lock_timeout` and a retry loop for the brief exclusive lock at the start or end ([[#The Lock Queue|above]]).

### Shadow Tables: Copy, Catch Up, Cut Over

*When rows must be rewritten, build a new table beside the old one, keep it in sync, then swap. It is the same copy, catch up, cut over pattern used to move shards in [[Partitioning]].*

1. **Create** an empty shadow table with the new schema.
2. **Copy** existing rows in chunks, throttled on replica lag and load.
3. **Capture** writes that arrive during the copy and apply them to the shadow.
4. **Cut over:** briefly block writes, drain the last changes, swap names.

Tools differ mainly in step 3 and in how they cut over:

| Tool | Change capture | Cut-over | Notable |
|---|---|---|---|
| **pt-online-schema-change** (Percona) | Triggers on the original table | Atomic `RENAME TABLE` | Foreign keys need special handling: "the technique of atomically renaming ... does not work when foreign keys refer to the table" ([docs](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html)) |
| **gh-ost** (GitHub, 2016) | Reads the binlog as a replica | Lock, drain backlog, swap with latches; on failure returns to the pre-cut-over state | Writes from one connection; can be paused, throttled, tested on a replica ([design](https://GitHub.com/github/gh-ost/blob/master/doc/triggerless-design.md)) |
| **Spirit** (Cash App, 2023) | Binlog, with de-duplicated parallel apply | MySQL 8.0 `RENAME TABLES` under `LOCK TABLE` | Tries `INSTANT` first; multi-threaded copy; resumable; tolerates "small 'blips' of replica delay in exchange for faster schema changes" ([Cash App](https://code.cash.app/introducing-spirit)) |
| **Vitess `vitess` strategy** | VReplication | Queries "momentarily blocked, but not lost"; retries at growing intervals up to 30 min apart | Revertible and recoverable after failover; `INSTANT` migrations skip the shadow table and can't be reverted ([Vitess docs](https://vitess.io/docs/user-guides/schema-changes/ddl-strategies)) |

Why triggerless? A trigger runs inside the user's transaction, so every write to the hot table pays for a second write and holds locks longer. gh-ost's design doc adds that "MySQL does not perform well on multiple concurrent massive writes to a specific table", which is exactly what triggers plus a chunk copy produce. Reading the binlog moves the extra write out of band, at the cost of the tool now owning correctness: "The responsibility for applying data to the ghost table is completely `gh-ost`'s" ([design doc](https://GitHub.com/github/gh-ost/blob/master/doc/triggerless-design.md)).

```mermaid
sequenceDiagram
    participant App
    participant Orig as orders (original)
    participant Bin as binlog
    participant Tool as gh-ost
    participant Ghost as _orders_gho
    Tool->>Ghost: CREATE + ALTER (empty)
    loop row copy, chunk by unique key
        Tool->>Orig: SELECT next chunk
        Tool->>Ghost: INSERT chunk
    end
    App->>Orig: UPDATE id=42
    Orig->>Bin: row event
    Bin->>Tool: stream event
    Tool->>Ghost: apply UPDATE id=42
    Note over Tool,Orig: cut-over
    Tool->>Orig: lock for writes
    Tool->>Ghost: drain remaining events
    Tool->>Orig: rename orders -> _orders_del, _orders_gho -> orders
    App->>Ghost: writes resume on new table
```

Space and time: the shadow doubles the table's storage until cut-over, and copy speed is bounded by how hard you may push the primary. Spirit reports that doubling RAM on an Aurora instance often sped a migration up more than twofold because the copy stopped being I/O bound ([Cash App](https://code.cash.app/introducing-spirit)).

### F1: Intermediate States and Schema Leases

*Inside a distributed database there is no single table to swap. F1's answer is to change the schema in small steps, each safe to overlap with its neighbor, and to wait one lease between steps.*

F1 defines consistency relative to a schema. A database representation is broken by **orphan data** (key-value pairs the schema doesn't allow, such as an index entry with no row) or an **integrity anomaly** (a required pair is missing, or a public constraint is violated) ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)).

Why one step is not enough: Jaffray's example has node 1 on the new schema insert `(1, 2)`, writing both the row and the index entry, while node 2, still on the old schema, runs `DELETE FROM xy WHERE x = 1` and removes only the row. That leaves "the secondary index write that the first node performed orphaned, leading to corrupt data" ([Jaffray, Jan 2026](https://buttondown.com/jaffray/archive/online-asynchronous-schema-change-in-f1)).

Each schema element (table, column, index, constraint) has a state:

| State | Reads use it | Deletes maintain it | Inserts/updates maintain it |
|---|---|---|---|
| **Absent** | no | no | no |
| **Delete-only** | no | yes | no (updates may remove old entries) |
| **Write-only** | no | yes | yes |
| **Public** | yes | yes | yes |

The paper gives a path for each kind of element ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)):

- **Optional element** (e.g. a nullable column): absent → delete-only → public.
- **Required element** (e.g. an index, which needs an entry for every row): absent → delete-only → write-only → *reorganization* → public.
- **Constraint:** absent → write-only → (verify existing data) → public. A write-only constraint is enforced on "all new insert, delete, and update operations" but existing data isn't yet guaranteed to satisfy it.
- **Drops** run the path in reverse.

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> DeleteOnly: wait 1 lease
    DeleteOnly --> WriteOnly: wait 1 lease
    WriteOnly --> Reorg: every server now writes entries
    Reorg --> Public: backfill done, wait 1 lease
    Public --> [*]
    note right of DeleteOnly
        neighbours absent/delete-only:
        nobody adds entries, so nothing orphaned
    end note
    note right of Reorg
        snapshot scan adds entries for old rows;
        rows changed since are left alone
    end note
```

**Why each neighbor pair is safe.** Absent and delete-only: neither adds index entries, so none can be orphaned. Delete-only and write-only: a write-only server adds an entry; any server that deletes the row is at least delete-only and removes it. Write-only and public: both maintain the index, and the public server's reads are correct only once the reorganization has filled old rows, which is why reorganization sits between them.

**Reorganization.** MapReduce tasks scan every row at a snapshot timestamp taken at the start of the step and add or remove key-value pairs as needed. A row that a user transaction has changed since the snapshot is left alone, following the Thomas write rule, because the live write path (now write-only) already maintained it ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)). It depends on [[MVCC and Version Garbage Collection|MVCC]] snapshots and Spanner's [[Distributed Transactions|transactions]].

**Worked example: adding an index on `orders(customer_id)` with 3 servers.**

| Time | Published | A | B | C | What a write does |
|---|---|---|---|---|---|
| 10:00 | v1 delete-only | v1 | v0 | v1 | B inserts row 7 with no entry; fine, no reader uses the index |
| 10:05 | v2 write-only | v2 | v1 | v2 | A inserts row 8 + entry; B deletes row 8 and its entry (delete-only) |
| 10:10 | reorg starts at snapshot $T$ | v2 | v2 | v2 | Backfill adds entry for row 7 (older than $T$); row 9 inserted at $T+1$ already has one |
| 10:40 | v3 public | v3 | v2 | v3 | A's query uses the index; B still maintains it |
| 10:45 | done | v3 | v3 | v3 | |

At no point did any server on v0 coexist with one on v2.

**In production.** F1's logs covered 19 schema changes over about 10 weeks, with over 50 million operations running during a change and over one billion outside one ([Rae et al.](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)). The cost is latency: a schema change is a sequence of lease-length waits, not a single statement.

### F1's Descendants: CockroachDB, TiDB, Spanner

*Distributed SQL databases adopted F1's states and its two-version limit, then spent a decade on the parts the paper skipped: making DDL fit SQL transactions, running backfills fast, and limiting their impact.*

**CockroachDB.** Before running DML, a node takes a lease on the table's schema version. "New leases are granted only on the latest schema version" and "valid leases are only on the two latest schema versions"; a stuck node delays the change until its lease expires. An index goes delete-only (`DELETE_ONLY`), write-only (`WRITEANDDELETE_ONLY`), backfill, public, and "the index backfill runs only once the entire cluster is capable of writing." Each schema change runs as a resumable job, and a node takes an exclusive lease on the table before driving it ([Cockroach Labs blog, Nov 2023](https://www.cockroachlabs.com/blog/how-online-schema-changes-are-possible-in-cockroachdb/)). The current docs (v26.4) add the operational costs:

- Adding or dropping columns, altering primary keys or adding indexes can temporarily need up to three times the range size in free space.
- "We do not recommend doing more than one schema change at a time while in production."
- Most schema changes are not atomic inside explicit transactions; DDL in a multi-statement transaction can fail at `COMMIT` after other statements succeeded (error `XXA00`), and "manual inspection may be required to determine the actual state of the database" ([CockroachDB docs](https://docs.cockroachlabs.com/docs/stable/online-schema-changes.md)).

The declarative schema changer plans each statement as a graph of these state transitions; v26.2 (April 27, 2026) moved `ALTER TABLE ... SET LOCALITY` fully onto it, and fixed an `ALTER COLUMN TYPE` case that skipped validating existing rows ([v26.2 release notes](https://docs.cockroachlabs.com/docs/releases/v26.2)).

**TiDB.** One TiDB node at a time is elected DDL owner through etcd and runs all DDL. `ADD INDEX` moves through absent, delete only, write only, write reorg, public, and nodes stay within two schema versions of each other. Logical (metadata-only) DDL finishes in tens of milliseconds to seconds; reorg DDL scans data. Since v6.2.0 DDLs on different tables can run concurrently, and since v8.2.0 logical DDL on different tables runs in parallel ([TiDB docs](https://docs.pingcap.com/best-practices/ddl-introduction/)). TiDB's Distributed eXecution Framework (DXF) then splits an index build across nodes: in TiDB X, workers sort locally, upload to S3, a global sort computes non-overlapping key ranges, and production TiKV nodes download finished SST files. PingCAP reports a 1-billion-row index in about 10 minutes on three nodes versus 12 h 21 m with single-node transactional backfill, and a 200 TB, 8-billion-row table in 19 m 10 s on 25 nodes ([PingCAP, Mar 2026](https://www.pingcap.com/?p=32503)). The same SST-ingest trick appears in [[LSM Trees]] and [[Disaggregated LSMs and Compaction Offload]].

**Spanner.** Schema updates "don't require downtime" and run as long-running operations. Spanner keeps the old schema for reads and creates one or more new versions; validation (adding `NOT NULL`, shrinking a column) runs in the background below production priority and "can take from several minutes to many hours". Some effects land early: adding `NOT NULL` rejects new `NULL` writes almost at once, even if the update later fails ([Spanner docs](https://docs.cloud.google.com/spanner/docs/schema-updates)). That early rejection behaves like F1's write-only constraint state (an inference from the docs, which don't name F1).

### DDL Across Shards

*A sharded database built from independent databases has no shared schema lease. The best it can do is push the same DDL everywhere, keep shards close together in time, and make failures easy to undo.*

- **Citus** propagates "most ALTER TABLE commands automatically" from the coordinator to every shard; statements it can't propagate "raise an error and leave tables on the coordinator node unchanged", and changing the distribution column's type is refused ([Citus docs](https://docs.citusdata.com/en/v12.1/develop/reference_ddl.html)). The docs don't describe how a partly failed `CREATE INDEX CONCURRENTLY` across shards is cleaned up.
- **Vitess / PlanetScale** run one online migration per shard. Shards are independent and "may run a schema migration to completion minutes to possibly hours apart", so PlanetScale's gated deployments hold every shard's cut-over until all are ready, then cut over "nearly simultaneously", not atomically ([PlanetScale, Sep 2022](https://planetscale.com/blog/gated-deployments-addressing-the-complexity-of-schema-deployments-at-scale)). Because the old table is kept in sync by VReplication after cut-over, a deploy can be reverted for 30 minutes without losing writes made in between ([PlanetScale, Mar 2022](https://planetscale.com/blog/revert-a-migration-without-losing-data)).
- **Cassandra** historically spread schema through gossip; Cassandra 6.0's Transactional Cluster Metadata makes a metadata log the source of truth for schema instead, and blocks schema changes until it is initialized ([[Cluster Metadata and Routing]]).

The mixed-schema window this leaves is exactly F1's two-version problem without F1's guarantee, so the app must tolerate both shapes ([[#Keeping the Application Compatible|next]]).

### Keeping the Application Compatible

*The database can be online through a change and the application can still break, because old code is running against the new schema. Expand/contract and versioned schemas fix that side.*

A safe deploy order for "rename a column":

| Step | Schema | App | Both versions OK? |
|---|---|---|---|
| 1 | Add `full_name` | Old app writes `name` | Yes |
| 2 | Trigger or dual-write copies `name` → `full_name`; backfill | New app writes both, reads `name` | Yes |
| 3 | | New app reads `full_name` | Yes |
| 4 | | App stops writing `name` | Yes |
| 5 | Drop `name` | | Yes |

**pgroll** automates this for Postgres. It creates "virtual schemas by using views on top of the physical tables", applies additive changes first, and for a breaking column change it "will create a new column in the physical schema, and backfill it from the old column", with triggers keeping both columns in sync. Old and new clients use different view schemas until `complete` drops the old one; `rollback` removes the new one ([pgroll README](https://cdn.jsdelivr.net/gh/xataio/pgroll@main/README.md)). Schema changes also flow downstream: every [[Change Data Capture]] consumer sees the new shape, so the contract step should wait for them too.

## ***Where It Is Now***
---
*As of late November 2026: databases do more changes in place, copy tools are becoming resumable and revertible, and distributed SQL engines are pushing backfills off the serving path.*

- **PostgreSQL 19 (released November 19, 2026)** adds `REPACK`, which "replaces the VACUUM FULL and CLUSTER commands", and with `REPACK (CONCURRENTLY)` can rebuild a table "without blocking reads or writes" (how it works: [[PostgreSQL Vacuum and Freezing]]). It also adds a `pg_stat_lock` view with "per-lock-type statistics", useful for spotting DDL lock waits ([PostgreSQL release](https://postgresql.org/about/news/postgresql-19-released-3449)). Postgres 18 (2025) made not-null constraints first-class with `NOT VALID` support ([Bytebase](https://www.bytebase.com/blog/postgres-schema-migration-evolution.md)).
- **gh-ost** is actively maintained. v1.1.8 (March) added GTID streaming, MySQL 8.4 support, checkpoints with `--resume`, and experimental `--revert`; v1.1.9 (May) retries `INSTANT` DDL on lock-wait timeouts; v1.1.10 (June) added a `GET_LOCK` guard against two migrations on one table; v1.1.11 (August 17) added MariaDB support and an `ANALYZE TABLE` check before cut-over ([releases](https://github.com/github/gh-ost/releases)). Resumability and reverts, which Spirit and Vitess had, are now standard expectations.
- **Vitess** (v24 docs) treats its own VReplication-based `vitess` strategy as "the preferred strategy" and no longer supports gh-ost or pt-osc strategies ([Vitess docs](https://vitess.io/docs/user-guides/schema-changes/ddl-strategies)).
- **TiDB X** (March 2026) builds indexes on elastic worker pools through S3 global sort at up to 5.5M rows/s peak, claiming "online QPS and P99 latency remain stable", with a caveat that very large indexes can still cause minor I/O contention on production nodes during SST download ([PingCAP](https://www.pingcap.com/?p=32503)).
- **CockroachDB** v26.1+ creates tables `schema_locked` by default (helps changefeeds), and v26.2 adds `sql.schema.auto_unlock.enabled` so DDL unlocks them automatically unless an operator turns that off ([docs](https://docs.cockroachlabs.com/docs/stable/online-schema-changes.md); [v26.2 notes](https://docs.cockroachlabs.com/docs/releases/v26.2)). The same release fixed a partial-index creation bug "that could cause data loss or invalid indexes under concurrent updates", a reminder that online DDL remains a source of subtle bugs.
- **Agents and branches.** Serverless Postgres platforms now let an agent branch production, run a migration against the branch and throw it away ([[Serverless Databases]], [[Database Branching and Zero-Copy Clones]]). Branches test the migration's correctness; they don't remove the need for an online path when it runs on production.

## ***Trade-offs & Open Problems***
---
*Every approach trades time, space or atomicity for availability. The unsolved parts are atomic DDL across independent shards, DDL inside transactions, and proving that each new kind of change is safe.*

| Approach | Blocks writes? | Extra space | Duration | Atomic across cluster? | Undo |
|---|---|---|---|---|---|
| Catalog-only (`INSTANT`, PG fast default) | Brief exclusive lock | None | Milliseconds | Single node only | Another DDL |
| Shadow table (gh-ost, Spirit, pt-osc) | Brief lock at cut-over | ~1x table | Hours on big tables | Single node only | Keep old table; Vitess-style revert |
| F1-style states (CockroachDB, TiDB, Spanner) | No | Index size; up to 3x range size during some changes in CockroachDB | Several lease periods plus backfill | Yes, by construction | Reverse the states (drop path) |
| Per-shard propagation (Citus, Vitess) | Depends on per-shard method | Per shard | Slowest shard | No; mixed window | Revert window (PlanetScale: 30 min) |
| Expand/contract (pgroll, manual) | No | Duplicate columns for a while | Days, across deploys | n/a; app-level | Rollback before contract |

Open problems:

- **Atomic DDL across shards.** Independent shards have no shared lease, so DDL lands at different times. Gated cut-over narrows the window; two-phase DDL ([[Distributed Transactions]]) would close it at the cost of blocking on the slowest shard. No widely used sharded MySQL or Postgres system documents a fully atomic path.
- **DDL inside transactions.** Users expect Postgres semantics (DDL rolls back with the transaction). F1-style changes are multi-step jobs that can't be undone with a rollback, which is why CockroachDB warns of partial results at `COMMIT` and even of `DROP COLUMN` rollbacks that can lose data ([CockroachDB docs](https://docs.cockroachlabs.com/docs/stable/online-schema-changes.md)).
- **Correctness of each new change type.** F1's formal model caught two production bugs; CockroachDB's 2026 fixes (a partial-index bug that could lose data, a type change that skipped validation) show the state machines keep growing. This is a natural target for [[Formal Methods in Practice]] and [[Deterministic Simulation Testing]].
- **Backfill impact.** A backfill competes with production for I/O. Offloading it to separate workers and ingesting SSTs (TiDB X) helps, but final ingest still touches serving nodes.
- **Changing the shard key.** Still a full rewrite of every table that carries it ([[Sharded Postgres]], [[Partitioning]]).
- **Downstream consumers.** CDC pipelines, caches and lakehouse tables all have their own schema evolution rules; an online change in the database can still break a consumer ([[Change Data Capture]], [[Lakehouse Table Formats]]).

## ***Resources***
---
*Read the F1 paper for the model, the gh-ost design doc for the copy approach, and the CockroachDB and TiDB docs for how the model behaves in production today.*

**Papers and explainers**
- Rae, Rollins, Shute, Sodhi, Vingralek, [Online, Asynchronous Schema Change in F1](https://research.google/pubs/online-asynchronous-schema-change-in-f1/), VLDB 2013 ([PDF](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/41376.pdf)).
- Adrian Colyer, [the morning paper on F1 schema change](https://blog.acolyer.org/2015/01/07/online-aysnchronous-schema-change-in-f1) (Jan 2015).
- Justin Jaffray, [NULL BITMAP: Online, Asynchronous Schema Change in F1](https://buttondown.com/jaffray/archive/online-asynchronous-schema-change-in-f1) (Jan 2026).
- Danilo Sato, [Parallel Change](https://www.martinfowler.com/bliki/ParallelChange.html) (May 2014).

**Distributed SQL**
- Cockroach Labs, [How online schema changes are possible in CockroachDB](https://www.cockroachlabs.com/blog/how-online-schema-changes-are-possible-in-cockroachdb/) (Nov 2023); [Online Schema Changes docs](https://docs.cockroachlabs.com/docs/stable/online-schema-changes.md); [v26.2 release notes](https://docs.cockroachlabs.com/docs/releases/v26.2).
- PingCAP, [DDL execution principles](https://docs.pingcap.com/best-practices/ddl-introduction/); [How TiDB X creates indexes at 5.5M rows/s](https://www.pingcap.com/?p=32503) (Mar 2026).
- Google Cloud, [Spanner: make schema updates](https://docs.cloud.google.com/spanner/docs/schema-updates).

**MySQL tools and sharded systems**
- GitHub, [gh-ost announcement](https://github.blog/2016-08-01-gh-ost-github-s-online-migration-tool-for-mysql) (Aug 2016), [triggerless design](https://GitHub.com/github/gh-ost/blob/master/doc/triggerless-design.md), [releases](https://github.com/github/gh-ost/releases).
- Percona, [pt-online-schema-change](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html).
- Morgan Tocker, [Introducing Spirit](https://code.cash.app/introducing-spirit) (Oct 2023).
- Vitess, [Online DDL strategies](https://vitess.io/docs/user-guides/schema-changes/ddl-strategies); Shlomi Noach, [Gated schema deployments](https://planetscale.com/blog/gated-deployments-addressing-the-complexity-of-schema-deployments-at-scale) (Sep 2022); [Revert a migration without losing data](https://planetscale.com/blog/revert-a-migration-without-losing-data) (Mar 2022).
- Citus, [Creating and modifying distributed objects (DDL)](https://docs.citusdata.com/en/v12.1/develop/reference_ddl.html).

**Single-node engines**
- Oracle, [MySQL 8.0 INSTANT ADD and DROP columns](https://blogs.oracle.com/mysql/post/mysql-80-instant-add-drop-columns); [MySQL bug 106480](https://bugs.mysql.com/bug.php?id=106480) on metadata locks.
- Bytebase, [The evolution of PostgreSQL schema migrations](https://www.bytebase.com/blog/postgres-schema-migration-evolution.md) (Aug 2026); [PostgreSQL 19 release](https://postgresql.org/about/news/postgresql-19-released-3449).
- Andrew Farries, [Schema changes and the Postgres lock queue](https://xata.io/blog/migrations-and-exclusive-locks) (2024); [pgroll README](https://cdn.jsdelivr.net/gh/xataio/pgroll@main/README.md).

## ***Related Notes***
---
*Where schema changes meet indexes, sharding, leases and the systems downstream.*

- [[Secondary Indexes]] — The F1 index build in context, and why global indexes need it.
- [[Sharded Postgres]] — Why DDL on every shard is one of the six hard cases.
- [[Distributed SQL]] — Spanner, CockroachDB and TiDB, which all use F1-style schema changes.
- [[Partitioning]] — Copy, catch up, cut over for moving data, the same shape as shadow tables.
- [[Leases and Fencing]] — Schema leases and write fencing are a direct application.
- [[Cluster Metadata and Routing]] — Who holds which version of the metadata; Cassandra's schema agreement and TCM.
- [[MVCC and Version Garbage Collection]] — Snapshots that make a backfill consistent.
- [[Distributed Transactions]] — What atomic multi-shard DDL would need.
- [[Change Data Capture]] — Binlog-based copy tools and schema evolution in event streams.
- [[Database Branching and Zero-Copy Clones]] — Testing a migration on a branch first.
- [[Serverless Databases]] — Agents branching production to try schema changes.
- [[Formal Methods in Practice]] — F1's model found two production bugs.
- [[LSM Trees]] — Why ingesting pre-sorted SSTs is the fast path for index backfills.
- [[Lakehouse Table Formats]] — Schema evolution in table formats downstream.
- [[Materialized Views and Derived Data]] — Backfilling views, and why changing a view's query usually means a rebuild.
- [[Logical Replication and Online Migrations]] — Copy, catch up and cut over between clusters, for major-version upgrades and re-shards; DDL must be applied to both sides.
- [[Drift Detection for Derived Data]] — Verifying a copy before cut-over: VDiff, Ghostferry's verifiers, pt-table-checksum.
- [[Upgradeable Contracts and Admin Keys]] — the same hazard with no schema at all: new contract code reading old storage by position, where only appending is safe.
- [[PostgreSQL Vacuum and Freezing]] — `REPACK (CONCURRENTLY)`: rewriting a bloated table with logical decoding and a brief lock to swap files.
