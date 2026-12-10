---
tags:
  - distributed-systems
  - databases
  - replication
  - postgres
  - mysql
  - migrations
  - upgrades
aliases:
  - Logical Replication
  - Online Migrations
  - Zero-Downtime Upgrades
status: draft
sources:
  - https://www.postgresql.org/docs/current/logical-replication.html
  - https://www.postgresql.org/docs/19/logical-replication-architecture.html
  - https://www.postgresql.org/docs/19/logical-replication-conflicts.html
  - https://www.postgresql.org/docs/19/logical-replication-restrictions.html
  - https://www.postgresql.org/docs/current/logical-replication-sequences.html
  - https://www.postgresql.org/docs/18/release-14.html
  - https://www.postgresql.org/docs/18/release-15.html
  - https://www.postgresql.org/about/news/postgresql-16-released-2715/
  - https://www.postgresql.org/docs/17/release-17.html
  - https://www.postgresql.org/docs/current/release-18.html
  - https://www.postgresql.org/docs/19/release-19.html
  - https://postgresql.org/about/news/postgresql-19-released-3449
  - https://www.snowflake.com/content/snowflake-site/global/en/blog/engineering/postgresql-19-release-delay-feature-reverts
  - https://dev.mysql.com/doc/refman/8.4/en/replication-formats.html
  - https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-concepts.html
  - https://vitess.io/docs/reference/vreplication/movetables/
  - https://vitess.io/docs/reference/vreplication/internal/cutover/
  - https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html
  - https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-replication-type.html
  - https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html
  - https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers
  - https://knock.app/blog/zero-downtime-postgres-upgrades
  - https://notion.com/blog/the-great-re-shard
  - https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/18747
  - https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/22363
  - https://fosdem.org/2026/schedule/event/zero-downtime-postgresql-upgrades
  - https://retool.com/blog/how-we-upgraded-postgresql-database
  - https://pgcopydb.readthedocs.io/en/latest/_sources/ref/pgcopydb_clone.rst.txt
  - https://raw.githubusercontent.com/pgEdge/spock/main/README.md
  - https://github.com/2ndQuadrant/pglogical
  - https://debezium.io/documentation/reference/stable/connectors/postgresql.html
  - https://aws.amazon.com/about-aws/whats-new/2026/08/postgresql-19-beta-3-amazon-rds-database-preview-environment/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Physical vs Logical Replication|Physical vs Logical Replication]]
    - [[#Copy, Then Catch Up|Copy, Then Catch Up]]
    - [[#What the Stream Leaves Out|What the Stream Leaves Out]]
    - [[#The Cut-Over Invariant|The Cut-Over Invariant]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Postgres: Publications, Subscriptions and Workers|Postgres: Publications, Subscriptions and Workers]]
    - [[#Faster Initial Sync|Faster Initial Sync]]
    - [[#Conflicts and Getting Unstuck|Conflicts and Getting Unstuck]]
    - [[#Sequences and DDL|Sequences and DDL]]
    - [[#The Cut-Over Runbook|The Cut-Over Runbook]]
    - [[#Reverse Replication and Rollback|Reverse Replication and Rollback]]
    - [[#MySQL and Vitess|MySQL and Vitess]]
    - [[#Managed Services: Blue-Green and DMS|Managed Services: Blue-Green and DMS]]
    - [[#Case Studies|Case Studies]]
    - [[#Bidirectional and Multi-Master|Bidirectional and Multi-Master]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Logical replication ships row changes (insert this row, update that key) instead of disk blocks, so the copy can run a different major version, a different schema subset or a different shard layout. That freedom is what makes near-zero-downtime upgrades, re-shards and cluster moves possible, at the price of everything the row stream doesn't carry.*

- **Rows, not bytes.** Physical replication copies "exact block addresses" byte for byte; logical replication sends changes "based upon their replication identity (usually a primary key)", which is why Postgres lists "replicating between different major versions" as a core use ([Postgres docs](https://www.postgresql.org/docs/current/logical-replication.html)).
- **Every online migration has the same three steps:** copy existing rows from a consistent snapshot, catch up from the log position where that snapshot was taken, then cut over in a short write pause. The same shape appears in [[Online Schema Change]] (shadow tables) and [[Partitioning]] (moving shards).
- **The stream leaves things out.** Postgres does not replicate DDL, sequence increments or large objects, and only tables can be published ([restrictions](https://www.postgresql.org/docs/19/logical-replication-restrictions.html)). Most cut-over incidents trace back to one of these.
- **Cut-over is a fencing problem.** Stop writes on the old side, wait until the new side has applied everything up to that point, bump sequences past the old values, start reverse replication for rollback, then move traffic. Done this way, Instacart's cut-overs take "5 to 10 seconds" ([Instacart, 2023](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers)).
- **Postgres closed most of the old gaps between 2021 and 2026.** It added streaming of large transactions (14), row and column filters (15), parallel apply and replication from standbys (16), failover slots and upgrade-safe slots (17), conflict logging (18), and sequence sync plus `update_deleted` detection (19, released Nov 19, 2026).

## ***The Problem***
---
*You need to move a live database somewhere it can't simply be copied to: a newer major version, a different host or cloud, or a new shard layout. Dump-and-restore costs downtime that grows with the data, and physical replication can't cross the version or layout boundary.*

Three common jobs share this problem:

| Job | Why physical replication or dump/restore fails |
|---|---|
| **Major-version upgrade** (e.g. Postgres 14 → 16) | Physical replicas must run the same major version; `pg_upgrade` works in place and needs the primary down during the run |
| **Re-shard or split** (Notion's 32 → 96 machines) | Physical replication copies a whole cluster; you need each row to go to the shard that now owns it |
| **Move between providers or engines** | Different on-disk formats, different extensions, sometimes a different database entirely |

Dump and restore is simple, but the outage grows with data size. Retool's 4 TB upgrade (Postgres 9.6 → 13) was planned around a one-hour window, and only because logical replication did the bulk of the copy ahead of time ([Retool, 2022](https://retool.com/blog/how-we-upgraded-postgresql-database)). The goal of everything in this note is to make the outage proportional to the *cut-over*, not to the data.

## ***Foundations***
---
*Four ideas carry the topic: logical replication is a decoded view of the [[Write-Ahead Logging|WAL]]; a copy is a snapshot glued exactly onto a stream position; the stream has blind spots; and cut-over is safe only when one invariant holds.*

### Physical vs Logical Replication

*Physical replication replays the primary's storage changes; logical replication replays its row changes. The first is exact and cheap, the second is flexible and selective.*

| | Physical (streaming) | Logical |
|---|---|---|
| What is shipped | WAL records: page and block changes | Decoded row changes keyed by replica identity |
| Version and platform | Same major version and architecture | Can cross major versions and platforms |
| Scope | Whole cluster | Chosen tables, rows (`WHERE`) and columns |
| Replica writable? | No (read-only standby) | Yes; it is an independent database |
| DDL, sequences | Carried, since they are WAL too | Not carried (see below) |
| Typical use | HA standbys, read replicas | Upgrades, re-shards, CDC feeds, partial copies |

Logical replication is the same machinery as [[Change Data Capture]]: a replication slot holds the WAL a consumer still needs, a decoding plugin (`pgoutput` for built-in replication) turns it into row changes, and the consumer applies them. Built-in replication and Debezium read the same stream from Postgres's side; one writes into tables, the other into Kafka ([Postgres architecture](https://www.postgresql.org/docs/19/logical-replication-architecture.html); [Debezium Postgres connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)).

**Replica identity.** To apply an `UPDATE` or `DELETE`, the subscriber must find the row. Postgres sends the replica identity, normally the primary key. Tables without one need `REPLICA IDENTITY FULL` (the whole old row is sent and matched), which is slow and has caveats for types without a btree or hash operator class ([restrictions](https://www.postgresql.org/docs/19/logical-replication-restrictions.html)).

### Copy, Then Catch Up

*The copy must start at exactly the log position the snapshot represents. Start the stream earlier and changes apply twice; start it later and they are lost.*

In Postgres each table sync worker "will create its own replication slot and copy the existing data", then enters a synchronization mode that streams "any changes that happened during the initial data copy", and finally hands the table back to the main apply worker ([architecture](https://www.postgresql.org/docs/19/logical-replication-architecture.html)). The slot is created with an exported snapshot, so the copy and the stream meet at one LSN with no gap and no overlap. pgcopydb does the same at database scale: "The replication slot is created using the same snapshot as the main database copy operation" ([pgcopydb docs](https://pgcopydb.readthedocs.io/en/latest/_sources/ref/pgcopydb_clone.rst.txt)). This is the snapshot-plus-stream problem from [[Change Data Capture]], solved with [[MVCC and Version Garbage Collection|MVCC]] snapshots.

### What the Stream Leaves Out

*Anything that isn't a row change in a published table doesn't arrive. These gaps are the checklist for every migration.*

From the Postgres 19 restrictions page ([source](https://www.postgresql.org/docs/19/logical-replication-restrictions.html)):

- **DDL:** "The database schema and DDL commands are not replicated." Schema changes must be applied to both sides by hand, additive ones on the subscriber first.
- **Sequences:** "Incremental sequence changes are not replicated." Postgres 19 adds a one-shot sync (below), but nothing keeps them continuously in step.
- **Large objects:** "not replicated. There is no workaround."
- **Only tables:** views, materialized views and foreign tables can't be published. A materialized view on the target must be refreshed there ([[Materialized Views and Derived Data]]).
- **TRUNCATE** is replicated, but fails if foreign keys point to tables outside the subscription.

### The Cut-Over Invariant

*Moving writes from old to new is safe only if no write is lost, none is applied twice, and nothing on the new side can collide with what the old side already handed out.*

Let $L_{\text{stop}}$ be the WAL position at which writes on the old primary $O$ are stopped. Let $A_N$ be the last position the new primary $N$ has applied, and $s_X(q)$ the next value sequence $q$ would hand out on side $X$. Writes may move to $N$ only when

$$
\underbrace{\text{writes}(O) = \varnothing \text{ after } L_{\text{stop}}}_{\text{fenced}} \;\wedge\; \underbrace{A_N \ge L_{\text{stop}}}_{\text{caught up}} \;\wedge\; \underbrace{\forall q:\ s_N(q) > s_O(q)}_{\text{no ID reuse}}
$$

**In plain English:** the old side must be unable to accept new writes (otherwise they land on a database nobody reads any more); the new side must have applied everything the old side accepted (otherwise those writes are lost); and every sequence on the new side must be ahead of the old one (otherwise the next insert reuses an ID that already exists). This is the same rule as [[Leases and Fencing]]: the old owner must be fenced before the new owner acts.

**Worked example.** An `orders` table on Postgres 14 replicates to a new Postgres 16 primary.

| Time | Old (v14) | New (v16) | Note |
|---|---|---|---|
| 12:00:00.0 | Accepting writes; WAL at `3/A000` | Applied `3/9F80` | Lag 128 bytes |
| 12:00:00.2 | PgBouncer paused; last commit at `3/A040`; `orders_id_seq` = 98,201 | Applied `3/A000` | Fenced: $L_{\text{stop}}$ = `3/A040` |
| 12:00:00.9 | Marker row written, ends at `3/A0C8` | Applied `3/A0C8`; marker row visible | Caught up |
| 12:00:01.1 | | `setval('orders_id_seq', 198201)` | Old + 100,000 buffer (Knock's choice) |
| 12:00:01.3 | Subscribes to new (reverse replication) | Publishes | Rollback path ready |
| 12:00:01.5 | | PgBouncer points here and resumes | Writes move |

Skip the `setval`, and the first insert on v16 gets `id = 1` from its never-advanced sequence. Within minutes it collides with existing rows, which is the "primary key collisions" Instacart warns about ([Instacart](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers)). Knock bumped each sequence to the old value plus 100,000 ([Knock](https://knock.app/blog/zero-downtime-postgres-upgrades)). The buffer is cheap insurance for writes that might slip through after the value was read.

## ***How We Got Here***
---
*Row-level replication started as trigger-based add-ons, moved into the WAL with logical decoding, became a built-in feature in Postgres 10, and spent 2021 to 2026 closing the gaps that made upgrades painful. MySQL took the binlog route from the start.*

```mermaid
timeline
    title Logical replication and online migration milestones
    2000s : Trigger-based replication (Slony-I, Londiste) copies rows via triggers and queue tables
    2014 : Postgres 9.4 adds logical decoding and replication slots
    2016 : pglogical extension (2ndQuadrant) brings publish and subscribe to Postgres
    2017 : Postgres 10 ships built-in publications and subscriptions
    2021 : Postgres 14 streams large in-progress transactions; binary mode
    2022 : Postgres 15 adds row filters, column lists, disable_on_error, SKIP
    2023 : Postgres 16 adds parallel apply, replication from standbys, origin filtering
         : Instacart, Notion and Knock publish logical-replication cut-overs
    2024 : Postgres 17 adds failover slots, upgrade-safe slots and pg_createsubscriber
         : GitLab.com moves its main cluster from Postgres 14 to 16 with reverse replication
    2025 : Postgres 18 logs conflicts and defaults to parallel streaming
    2026 : Postgres 19 (Nov 19) syncs sequences and detects update_deleted
```

The trigger-based era, the 9.4 and 10 dates and the pglogical year come from general knowledge and were not re-checked in this run; the 14 to 19 items are from the release notes linked in each section.

Three shifts matter more than the dates:

1. **From triggers to the log.** Triggers add write cost to every transaction and break on DDL. Decoding the [[Write-Ahead Logging|WAL]] costs the primary almost nothing beyond keeping WAL until the slot has consumed it.
2. **From "copy the data" to "keep the slot alive".** Through Postgres 16, a failover or a `pg_upgrade` lost logical slots, so every subscriber needed a full resync. Postgres 17 fixed both: "pg_upgrade now preserves logical replication slots on publishers and full subscription state on subscribers", for clusters already on 17 or later, and slots can now fail over to a standby ([Postgres 17 notes](https://www.postgresql.org/docs/17/release-17.html)).
3. **From hand-built runbooks to products.** RDS Blue/Green, Vitess MoveTables and AWS DMS package the copy, catch-up and cut-over steps that Instacart and Notion built by hand.

## ***How It Works***
---
*The Postgres pieces first: who decodes, who applies, how a table gets its first copy, and what stops replication. Then the cut-over and rollback steps that every migration shares, MySQL and Vitess, managed services, and what real migrations measured.*

### Postgres: Publications, Subscriptions and Workers

*A publication says what to send; a subscription says where to pull it from and owns the slot. One walsender per subscription decodes; one apply worker writes, optionally with parallel helpers.*

```mermaid
sequenceDiagram
    participant App as App (writes)
    participant P as Publisher (WAL + slot)
    participant WS as walsender (pgoutput)
    participant AW as Apply worker
    participant S as Subscriber tables
    App->>P: INSERT/UPDATE/DELETE, COMMIT at LSN L
    P->>WS: WAL from slot's confirmed position
    WS->>WS: decode, filter by publication (tables, rows, columns)
    WS->>AW: BEGIN, row changes, COMMIT L
    AW->>S: apply in commit order (session_replication_role = replica)
    AW-->>WS: feedback: flushed up to L
    WS-->>P: advance slot, WAL before L can be recycled
```

- **Publication:** `CREATE PUBLICATION p FOR TABLE ...`, `FOR TABLES IN SCHEMA` (15), or `FOR ALL TABLES`, with an `EXCEPT` list from Postgres 19. Row filters mean "Rows not satisfying the `WHERE` clause are not published" (15) ([15 notes](https://www.postgresql.org/docs/18/release-15.html); [19 notes](https://www.postgresql.org/docs/19/release-19.html)).
- **Apply:** the apply worker "maps the data to local tables and applies the individual changes as they are received, in correct transactional order". It runs with `session_replication_role = replica`, so ordinary triggers don't fire unless marked `ENABLE REPLICA` or `ALWAYS` ([architecture](https://www.postgresql.org/docs/19/logical-replication-architecture.html)).
- **Large transactions:** before 14, a transaction bigger than `logical_decoding_work_mem` was spilled to disk and sent only after commit. Postgres 14 streams it while it runs, 16 lets "parallel workers" apply such transactions, and 18 changed the default `streaming` option "from off to parallel" ([14 notes](https://www.postgresql.org/docs/18/release-14.html); [PG16](https://www.postgresql.org/about/news/postgresql-16-released-2715/); [18 notes](https://www.postgresql.org/docs/current/release-18.html)). Ordinary small transactions still go through one apply worker, which is why a busy publisher can outrun a subscriber.
- **Cascading:** a subscriber can re-publish what it receives, and from 16 a physical standby can be the publisher ([PG16](https://www.postgresql.org/about/news/postgresql-16-released-2715/)).

### Faster Initial Sync

*Copying rows through SQL rebuilds every index as it goes and can take days at terabyte scale. Each faster method starts the stream from a snapshot taken some other way.*

| Method | How it gets the first copy | Used by |
|---|---|---|
| Built-in `copy_data = true` | Per-table `COPY` from a slot snapshot, then catch-up | Default |
| Copy without indexes | Create tables bare, sync, then build indexes | Notion: 3 days → 12 hours ([Notion](https://notion.com/blog/the-great-re-shard)) |
| Storage snapshot + slot advance | Restore an RDS snapshot, advance the slot to the snapshot's LSN, subscribe with `copy_data = false` | Instacart ([Instacart](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers)) |
| Physical standby → logical replica | `pg_createsubscriber` turns a streaming standby into a subscriber at its current LSN (17) | Postgres 17+ ([17 notes](https://www.postgresql.org/docs/17/release-17.html)) |
| Parallel dump + follow | `pgcopydb clone --follow`: parallel copy, then CDC from the same snapshot to a chosen end LSN | pgcopydb ([docs](https://pgcopydb.readthedocs.io/en/latest/_sources/ref/pgcopydb_clone.rst.txt)) |
| Split publications | Small tables via normal copy; huge append-only tables in a `_nocopy` publication plus a separate backfill | Knock ([Knock](https://knock.app/blog/zero-downtime-postgres-upgrades)) |

The slot-advance trick works because a snapshot of storage is itself a consistent point in the WAL. If the slot is moved to exactly that LSN, the copy and the stream meet with no gap.

### Conflicts and Getting Unstuck

*Built-in logical replication doesn't resolve conflicts. An error stops the apply worker until a human fixes the data or skips the transaction, and skipping can leave the copy wrong.*

"A conflict that produces an error will stop the replication; it must be resolved manually by the user." Postgres 19 names these conflict types ([conflicts](https://www.postgresql.org/docs/19/logical-replication-conflicts.html)):

| Conflict | Meaning |
|---|---|
| `insert_exists` | Incoming insert hits an existing unique key (error) |
| `update_exists` | Update would create a unique-key duplicate (error) |
| `multiple_unique_conflicts` | Several unique constraints violated at once (error) |
| `update_missing`, `delete_missing` | Target row not found (logged and skipped) |
| `update_origin_differs`, `delete_origin_differs` | Row was last changed by a different origin (logged) |
| `update_deleted` | Row was deleted locally by a concurrent change; needs `track_commit_timestamp` and `retain_dead_tuples` (19) |

To unstick an error, fix the subscriber's data, or skip the whole remote transaction with `ALTER SUBSCRIPTION ... SKIP (lsn = ...)` (15), or disable the subscription and call `pg_replication_origin_advance`. The docs warn skipping "can easily make the subscriber inconsistent". `disable_on_error` (15) "avoids possible infinite error loops" by stopping instead of retrying ([conflicts](https://www.postgresql.org/docs/19/logical-replication-conflicts.html); [15 notes](https://www.postgresql.org/docs/18/release-15.html)). Postgres 18 began logging conflicts and counting them in `pg_stat_subscription_stats` ([18 notes](https://www.postgresql.org/docs/current/release-18.html)). After any skip, check the copy against the source ([[Drift Detection for Derived Data]]).

For a one-way migration, conflicts usually mean someone wrote to the target early, or a cut-over ran twice. For two-way setups they are routine, which is why multi-master tools add resolution rules (below).

### Sequences and DDL

*Sequences and schema are the two things you must carry across yourself. Postgres 19 helps with sequences once; DDL is still manual in core.*

**Sequences.** Postgres 19 adds `CREATE PUBLICATION ... FOR ALL SEQUENCES` and `ALTER SUBSCRIPTION ... REFRESH SEQUENCES`. A dedicated sequence synchronization worker copies the current values and exits, so the sync is a snapshot, not a stream. You run it during cut-over. Drift is checked by comparing each sequence's synced LSN with its page LSN, and changes inside a cached block of about 32 values can't be seen that way. The publisher must also run Postgres 19 ([sequence docs](https://www.postgresql.org/docs/current/logical-replication-sequences.html)). An upgrade *from* 18 or older therefore still needs the manual `setval` from the worked example.

**DDL.** Core Postgres replicates none. The docs suggest applying additive changes (new column, new table) to the subscriber first, so incoming rows always fit ([restrictions](https://www.postgresql.org/docs/19/logical-replication-restrictions.html)). That is the expand step of expand/migrate/contract in [[Online Schema Change]], applied across two clusters. Most teams freeze schema changes for the migration window. Spock offers automatic DDL replication as an extension ([Spock README](https://raw.githubusercontent.com/pgEdge/spock/main/README.md)).

### The Cut-Over Runbook

*Every write-up converges on the same seven steps. The only real choices are how you pause writes and how you prove the new side caught up.*

1. **Build and sync the target** (any method above) and let lag settle near zero.
2. **Pause writes on the source.** Instacart revokes `LOGIN` and cancels running queries; Notion and Knock pause PgBouncer. Knock gives in-flight queries 500 ms, then pauses for 1 s ([Instacart](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers); [Knock](https://knock.app/blog/zero-downtime-postgres-upgrades); [Notion](https://notion.com/blog/the-great-re-shard)).
3. **Prove catch-up.** Write a marker row on the source after the pause and wait until it appears on the target. This is cheaper and more direct than comparing LSNs.
4. **Advance sequences** on the target past the source's values.
5. **Start reverse replication** (target publishes, source subscribes) so the old side stays current.
6. **Repoint traffic** by reloading the proxy, flipping DNS or a Consul service, or updating a routing map.
7. **Watch, then retire.** Keep the old side warm until you trust the new one.

```mermaid
sequenceDiagram
    participant Px as Proxy (PgBouncer)
    participant O as Old primary
    participant N as New primary
    Note over O,N: Forward logical replication O to N, lag near 0
    Px->>Px: PAUSE (queue new queries)
    Px->>O: drain in-flight queries
    O->>O: INSERT marker row (last write)
    O-->>N: marker row via replication
    N->>N: marker visible: caught up
    N->>N: setval each sequence past old values
    N->>O: reverse replication: N publishes, O subscribes
    Px->>Px: point at N, RESUME
    Note over Px,N: Writes now land on N; O follows for rollback
```

### Reverse Replication and Rollback

*Replicating new back to old makes rollback another cut-over instead of a restore. It works only while both sides speak a common schema and nothing new-only is in use.*

Every case study starts reverse replication at cut-over. GitLab's runbook says "Enable reverse replication (new v16 -> old v14)" and kept a rollback window of a day or two; the issue cites both 48 hours and 33 hours in different places ([GitLab issue](https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/18747)). Vitess builds this in: `SwitchTraffic` "starts a reverse replication stream with the current target as the source", and `ReverseTraffic` uses it ([MoveTables](https://vitess.io/docs/reference/vreplication/movetables/)). The rollback lasts only while the new side writes nothing the old one can't hold. A new column, a new extension or a version-only type ends it, so teams hold schema changes until the window closes.

### MySQL and Vitess

*MySQL's row-based binlog plus GTIDs gives the same building blocks: a decoded row stream and a position that is the same on every server. Vitess wraps them into a managed copy, catch-up and cut-over.*

- **Row-based binlog:** "the source writes events to the binary log that indicate how individual table rows are changed", and it is the default format ([MySQL formats](https://dev.mysql.com/doc/refman/8.4/en/replication-formats.html)).
- **GTIDs:** `source_id:transaction_id`, "unique across all servers in a given replication topology", and a transaction "can be applied no more than once on the replica" thanks to `gtid_executed` ([GTID concepts](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-concepts.html)). A GTID set is the MySQL version of $A_N$ in the cut-over invariant, and it survives failover, unlike a file and offset.
- **Vitess MoveTables (docs v24):** copies tables into a Vitess keyspace with VReplication. `SwitchTraffic` checks lag against `--max-replication-lag-allowed`, stops writes on the source, waits for catch-up and fails if that takes longer than `--timeout` (default 30 s). Cut-over is done with routing rules plus a denylist on the source. `Complete` "is a destructive command" that drops the source tables ([MoveTables](https://vitess.io/docs/reference/vreplication/movetables/); [cut-over internals](https://vitess.io/docs/reference/vreplication/internal/cutover/)). The same engine runs Vitess's online DDL ([[Online Schema Change]]) and re-sharding ([[Partitioning]]).

### Managed Services: Blue-Green and DMS

*Cloud blue-green deployments run this playbook for you. Their limits are exactly the gaps in the stream, plus a single-threaded applier.*

**RDS Blue/Green for Postgres.** RDS "primarily uses physical replication", but for a major-version upgrade it "uses logical replication instead" (sources from 11.21, 12.16, 13.12, 14.9, 15.4 or 16.1 up) ([replication type](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-replication-type.html)). Its documented limits ([considerations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html)):

- DDL and `GRANT`/`REVOKE` aren't replicated; detecting them puts green into "Replication degraded" and the deployment must be recreated.
- "During switchover, Amazon RDS increments sequence values in the green environment"; with "several hundred thousand" sequences the switchover can time out.
- Large objects created after setup, unlogged tables and materialized-view refreshes don't carry over; `UPDATE`/`DELETE` need a primary key or `REPLICA IDENTITY FULL`; new partitions can't be created meanwhile.
- "The logical replication apply process in the green environment is single-threaded"; AWS points heavy-write workloads at DMS instead.

**AWS DMS.** "Full load plus CDC" migrates existing data and then applies changes. On Postgres it creates logical slots with the `test_decoding` plugin; on MySQL it reads "the row-based binary logs" ([DMS CDC](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html)). It is the cross-engine option, at the cost of type mapping and its own validation step.

### Case Studies

*Four published migrations show the playbook at different scales. None of them reports user-visible downtime beyond a few seconds of paused writes, except the oldest.*

| Who, when | Move | Copy method | Cut-over | Result |
|---|---|---|---|---|
| Retool, Apr 2022 | 4 TB, Azure PG 9.6 → 13 | Warp (Citus) logical replication; pglogical unavailable on Azure Single Server | Planned window | ~1 h target downtime ([Retool](https://retool.com/blog/how-we-upgraded-postgresql-database)) |
| Notion, Jul 2023 | Re-shard 32 → 96 machines | 3 publications per old DB, one per new DB; indexes built after sync | PgBouncer pause, catch-up check, mapping update, reverse replication | "no report or observation… of perceived user downtime" ([Notion](https://notion.com/blog/the-great-re-shard)) |
| Instacart, Jul 2023 | Repeated cluster swaps | RDS snapshot + slot advance | Revoke LOGIN, marker row, sequences +1, reverse replication, PgBouncer/PgCat reload | "5 to 10 seconds" vs "close to an hour"; "dozens of cutovers" ([Instacart](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers)) |
| Knock, 2023 | Aurora PG 11.9 → 15.3 | Tables added one by one; `_nocopy` publication + backfill for huge tables | 500 ms drain, 1 s pause, sequences +100,000 | "within a few seconds… zero errors" ([Knock](https://knock.app/blog/zero-downtime-postgres-upgrades)) |
| GitLab.com, Nov 2024 | Main cluster PG 14 → 16 | New standby cluster upgraded, then fed by logical replication | Consul switchover, reverse replication, rollback window of 1 to 2 days | Planned "a few seconds", risk up to 5 min ([GitLab](https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/18747)) |

None of Instacart, Knock or GitLab gives a data size in these write-ups.

### Bidirectional and Multi-Master

*Run logical replication both ways and you get multi-master writes, along with every conflict the one-way setup avoided. Origins stop loops; conflict rules decide winners. [[Multi-Master Replication and Conflict Resolution]] covers this in depth.*

A naive two-way setup loops forever: A sends a change to B, B sends it back to A. **Replication origins** tag each applied change with where it came from, and Postgres 16 began native support for bidirectional replication by letting a subscription skip changes from other origins ([PG16](https://www.postgresql.org/about/news/postgresql-16-released-2715/)). Core Postgres still stops on errors instead of resolving them. Postgres 19's `retain_dead_tuples` and `update_deleted` detection are groundwork for that ([19 notes](https://www.postgresql.org/docs/19/release-19.html)).

pgEdge's Spock "provides multi-master replication for PostgreSQL versions 15, 16, 17, 18, and 19". It needs `track_commit_timestamp = on` "for conflict resolution" (by default, the last commit timestamp wins) and can replicate DDL ([Spock README](https://raw.githubusercontent.com/pgEdge/spock/main/README.md)). Last-writer-wins quietly drops one of two concurrent updates. That is why [[CRDTs]] and [[Time and Clocks|clock]] quality matter as soon as two sites accept writes to the same rows.

## ***Where It Is Now***
---
*As of December 2026: Postgres 19 is out with sequence sync and better conflict detection, upgrade-safe slots from 17 are now old enough to rely on, and the managed services still trail the latest version.*

- **Postgres 19 released Nov 19, 2026**, later than the usual September slot after a round of feature reverts ([announcement](https://postgresql.org/about/news/postgresql-19-released-3449); [Snowflake, Sep 2026](https://www.snowflake.com/content/snowflake-site/global/en/blog/engineering/postgresql-19-release-delay-feature-reverts)). Logical replication items ([19 notes](https://www.postgresql.org/docs/19/release-19.html)):
    - `FOR ALL SEQUENCES` publications and `REFRESH SEQUENCES`.
    - `EXCEPT` for `FOR ALL TABLES`.
    - `retain_dead_tuples` with `max_retention_duration`, enabling `update_deleted` detection.
    - New stats columns. `sync_error_count` is renamed `sync_table_error_count`, which breaks monitoring queries.
    - Logical replication without a restart when `wal_level = replica` (the effective level rises automatically).
    - `CREATE SUBSCRIPTION ... SERVER` reuses a postgres_fdw server's connection settings.
    - Per-subscription `wal_receiver_timeout`.
    - `pg_sync_replication_slots()` waits for completion.
    - `WAIT FOR LSN` for read-your-writes on standbys.
    - A Snowflake post lists "logical replication database-specific snapshots" among the reverts.
- **Postgres 18 (Sep 25, 2025)** made parallel streaming the default, logs conflicts, invalidates idle slots via `idle_replication_slot_timeout`, and can replicate generated columns ([18 notes](https://www.postgresql.org/docs/current/release-18.html)).
- **Upgrades from 17 onward keep their slots.** For the first time, a fleet on 17+ can `pg_upgrade` a subscriber or publisher without a full resync ([17 notes](https://www.postgresql.org/docs/17/release-17.html)). Anything older still pays for a fresh copy.
- **GitLab.com ran Postgres 18 upgrades in 2026** (e.g. a June 2026 change for one of its clusters), and a FOSDEM 2026 talk covered zero-downtime Postgres plus glibc upgrades with reverse-replication rollback ([GitLab issue](https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/22363); [FOSDEM 2026](https://fosdem.org/2026/schedule/event/zero-downtime-postgresql-upgrades)).
- **Managed services:** RDS offered Postgres 19 betas in its preview environment through August 2026 ([AWS, Aug 2026](https://aws.amazon.com/about-aws/whats-new/2026/08/postgresql-19-beta-3-amazon-rds-database-preview-environment/)); I found no general availability of 19 on RDS, Aurora, Cloud SQL or Azure as of Dec 10, 2026. RDS Blue/Green still documents a single-threaded applier and no DDL replication.
- **Vitess** docs are at v24 stable, with v25 in development ([MoveTables](https://vitess.io/docs/reference/vreplication/movetables/)). **Spock** already lists Postgres 19 support.

## ***Trade-offs & Open Problems***
---
*Logical replication trades exactness for flexibility. You gain cross-version, cross-layout copies and pay in blind spots, apply throughput and a fragile rollback window.*

| Choice | Gains | Costs |
|---|---|---|
| Logical vs physical | Crosses versions, layouts, subsets; replica is writable | No DDL, sequences or large objects; replica identity needed; slower apply |
| Built-in copy vs snapshot + slot advance | Built-in is simple and correct by construction | Snapshot methods are much faster but need exact LSN handling; get it wrong and rows are lost or doubled |
| Pause writes vs dual writes | A short pause makes the invariant easy to prove | A few seconds of queued or failed writes; dual writes avoid the pause but bring their own consistency bugs ([[Distributed Transactions]]) |
| Reverse replication | Rollback is a second cut-over | Schema frozen until the window closes; doubles slot and WAL retention |
| Managed blue-green vs hand-built | Packaged runbook, one button | Inherits every limit (DDL detection kills the run, single-threaded apply) and hides the details |

Open problems:

- **Apply throughput.** One apply worker per subscription for ordinary transactions limits how fast a busy primary can be mirrored. Notion split work across three publications per database, and AWS sends heavy writers to DMS.
- **DDL in core.** Without DDL replication, every migration needs a schema freeze or a careful two-sided procedure.
- **Slots that hold WAL forever.** A stuck or forgotten subscriber keeps its slot's WAL on the publisher until the disk fills. Postgres 18's `idle_replication_slot_timeout` caps it, but by invalidating the slot, which then needs a resync.
- **Sequences remain a one-shot sync** even in 19, with blind spots inside cached blocks.
- **Proving the copy is right.** Replication reports lag, not correctness. A skipped transaction or a bad initial copy shows up only if you compare data ([[Drift Detection for Derived Data]]).
- **Conflict resolution in core** is still missing; `update_deleted` detection is a step toward it.

## ***Resources***
---
*Postgres docs and release notes for mechanics; cloud and Vitess docs for packaged versions; engineering write-ups for real cut-overs.*

**Postgres (primary)**
- [Logical Replication overview](https://www.postgresql.org/docs/current/logical-replication.html), [Architecture](https://www.postgresql.org/docs/19/logical-replication-architecture.html), [Conflicts](https://www.postgresql.org/docs/19/logical-replication-conflicts.html), [Restrictions](https://www.postgresql.org/docs/19/logical-replication-restrictions.html), [Sequences](https://www.postgresql.org/docs/current/logical-replication-sequences.html).
- Release notes: [14](https://www.postgresql.org/docs/18/release-14.html), [15](https://www.postgresql.org/docs/18/release-15.html), [16 announcement](https://www.postgresql.org/about/news/postgresql-16-released-2715/), [17](https://www.postgresql.org/docs/17/release-17.html), [18](https://www.postgresql.org/docs/current/release-18.html), [19](https://www.postgresql.org/docs/19/release-19.html); [Postgres 19 released](https://postgresql.org/about/news/postgresql-19-released-3449) (Nov 19, 2026).
- Snowflake Engineering, [PostgreSQL 19 release delay and feature reverts](https://www.snowflake.com/content/snowflake-site/global/en/blog/engineering/postgresql-19-release-delay-feature-reverts) (Sep 2026).

**MySQL and Vitess**
- MySQL 8.4, [Replication formats](https://dev.mysql.com/doc/refman/8.4/en/replication-formats.html) and [GTID concepts](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-concepts.html).
- Vitess, [MoveTables](https://vitess.io/docs/reference/vreplication/movetables/) and [cut-over internals](https://vitess.io/docs/reference/vreplication/internal/cutover/).

**Managed services**
- AWS, [Blue/Green replication type](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-replication-type.html), [Blue/Green considerations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html), [DMS CDC](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html), [Postgres 19 Beta 3 preview](https://aws.amazon.com/about-aws/whats-new/2026/08/postgresql-19-beta-3-amazon-rds-database-preview-environment/) (Aug 2026).

**Case studies**
- Instacart, [Zero-Downtime PostgreSQL Cutovers](https://company.instacart.com/tech-innovation/zero-downtime-postgresql-cutovers) (Jul 2023).
- Knock, [Zero-downtime Postgres upgrades](https://knock.app/blog/zero-downtime-postgres-upgrades) (2023).
- Notion, [The Great Re-shard](https://notion.com/blog/the-great-re-shard) (Jul 2023).
- GitLab, [PG14 → PG16 main cluster change](https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/18747) (Nov 2024) and [a 2026 PG18 upgrade](https://gitlab.com/gitlab-com/gl-infra/production/-/work_items/22363); [FOSDEM 2026 talk](https://fosdem.org/2026/schedule/event/zero-downtime-postgresql-upgrades).
- Retool, [How we upgraded our 4 TB Postgres database](https://retool.com/blog/how-we-upgraded-postgresql-database) (Apr 2022).

**Tools**
- [pgcopydb clone](https://pgcopydb.readthedocs.io/en/latest/_sources/ref/pgcopydb_clone.rst.txt); [Spock README](https://raw.githubusercontent.com/pgEdge/spock/main/README.md); [pglogical](https://github.com/2ndQuadrant/pglogical); [Debezium Postgres connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html).

## ***Related Notes***
---
*Where logical replication meets the log, schema changes, sharding and verification.*

- [[Change Data Capture]] — The same slots and decoding, feeding Kafka instead of tables; failover slots in detail.
- [[Replication]] — Physical and logical replication in the wider picture of leaders, followers and lag.
- [[Write-Ahead Logging]] — The log that logical decoding reads.
- [[Online Schema Change]] — Copy, catch up, cut over inside one database; expand/migrate/contract across the migration.
- [[Partitioning]] — Moving data between shards with the same three steps.
- [[Sharded Postgres]] — Re-sharding Postgres, where Notion's approach applies.
- [[Leases and Fencing]] — The cut-over invariant is a fencing rule.
- [[Drift Detection for Derived Data]] — Checking the copy before and after cut-over.
- [[Global ID Generation]] — Why sequences collide after cut-over, and IDs that don't depend on one sequence.
- [[MVCC and Version Garbage Collection]] — Snapshots behind the initial copy; slots holding back cleanup.
- [[CRDTs]] — What multi-master needs instead of last-writer-wins.
- [[Database Branching and Zero-Copy Clones]] — Rehearsing an upgrade on a clone first.
- [[Materialized Views and Derived Data]] — Views aren't replicated and must be rebuilt on the target.
- [[Event Sourcing and CQRS]] — The other direction: tables derived from a log you own.
- [[Multi-Master Replication and Conflict Resolution]] — Two-way replication, conflict detection and resolvers in depth.
