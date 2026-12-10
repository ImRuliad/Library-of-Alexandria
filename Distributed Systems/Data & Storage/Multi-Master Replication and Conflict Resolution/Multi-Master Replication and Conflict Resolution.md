---
tags:
  - distributed-systems
  - databases
  - replication
  - multi-master
  - conflict-resolution
  - postgres
  - mysql
aliases:
  - Multi-Master Replication
  - Multi-Leader Replication
  - Active-Active Replication
  - Conflict Resolution
status: complete
sources:
  - https://cs.uwaterloo.ca/~kdaudjee/courses/cs848/papers/gray96.pdf
  - https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/bayou.pdf
  - https://www.postgresql.org/about/news/postgresql-16-released-2715/
  - https://www.crunchydata.com/blog/active-active-postgres-16
  - https://www.postgresql.org/docs/19/logical-replication-conflicts.html
  - https://www.postgresql.org/docs/19/release-19.html
  - https://www.postgresql.org/docs/current/release-18.html
  - https://www.postgresql.org/message-id/E1ueQG2-000IEd-0c@gemulon.postgresql.org
  - https://wiki.postgresql.org/wiki/Conflict_Detection_and_Resolution
  - https://www.enterprisedb.com/docs/pgd/latest/reference/conflicts/
  - https://www.enterprisedb.com/docs/pgd/latest/conflict-management/column-level-conflicts/01_overview_clcd/
  - https://www.enterprisedb.com/docs/pgd/latest/reference/commit-scopes/
  - https://raw.githubusercontent.com/pgEdge/spock/main/README.md
  - https://docs.pgedge.com/spock-v5/conflicts
  - https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgactive.actact.replication.html
  - https://aws.amazon.com/about-aws/whats-new/2025/06/open-sourcing-pgactive-active-active-replication-extension-postgresql
  - https://dev.mysql.com/doc/refman/8.4/en/group-replication-summary.html
  - https://dev.mysql.com/doc/refman/8.4/en/group-replication-limitations.html
  - https://dev.mysql.com/blog-archive/mysql-group-replication-its-in-5-7-17-ga/
  - https://aws.amazon.com/about-aws/whats-new/2017/11/aws-launches-amazon-dynamodb-global-tables
  - https://mariadb.com/docs/galera-cluster/galera-architecture/certification-based-replication
  - https://jepsen.io/analyses/mariadb-galera-cluster-12.1.2
  - https://aphyr.com/posts/327-jepsen-mariadb-galera-cluster
  - https://learn.microsoft.com/en-us/azure/cosmos-db/conflict-resolution-policies
  - https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html
  - https://aws.amazon.com/blogs/aws/build-the-highest-resilience-apps-with-multi-region-strong-consistency-in-amazon-dynamodb-global-tables
  - https://docs.couchdb.org/en/latest/replication/conflicts.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Counts as a Conflict|What Counts as a Conflict]]
    - [[#Why Update-Anywhere Gets Worse With Scale|Why Update-Anywhere Gets Worse With Scale]]
    - [[#Three Ways to Live With Conflicts|Three Ways to Live With Conflicts]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Loop Prevention With Replication Origins|Loop Prevention With Replication Origins]]
    - [[#Detecting Conflicts: Origins, Timestamps and Tombstones|Detecting Conflicts: Origins, Timestamps and Tombstones]]
    - [[#Resolution Rules|Resolution Rules]]
    - [[#Row-Level vs Column-Level Merges|Row-Level vs Column-Level Merges]]
    - [[#Certification: Synchronous Multi-Primary|Certification: Synchronous Multi-Primary]]
    - [[#Cloud Multi-Region Tables|Cloud Multi-Region Tables]]
    - [[#Designing to Avoid Conflicts|Designing to Avoid Conflicts]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Multi-master (multi-leader, active-active) replication lets more than one node accept writes to the same data and ships each node's changes to the others. You gain local writes and failover without promotion; you pay with conflicts, which every system must detect and then either prevent, abort or resolve by a rule that usually throws one write away.*

- **Two concurrent writes to one row is the whole problem.** Everything else (loops, ordering, deletes) follows from it. [[Replication]] covers where multi-leader sits among the replication families; this note is about how real systems handle the conflicts.
- **Gray et al. (1996) showed it scales badly.** With update-anywhere replication, "a ten-fold increase in nodes and traffic gives a thousand fold increase in deadlocks or reconciliations" ([Gray, Helland, O'Neil, Shasha](https://cs.uwaterloo.ca/~kdaudjee/courses/cs848/papers/gray96.pdf)).
- **Two kinds of multi-master exist.** *Synchronous certification* (MySQL Group Replication, Galera) orders every transaction through group communication and aborts the loser before commit. *Asynchronous replication* (Postgres bidirectional, Spock, EDB PGD, pgactive, Cosmos DB, DynamoDB global tables) commits locally and resolves afterwards, usually by last-writer-wins.
- **Last-writer-wins is the default almost everywhere, and it silently loses writes.** PGD's `update_if_newer`, Spock's `last_update_wins`, pgactive, Cosmos DB and DynamoDB's eventual mode all keep the newer timestamp and drop the other change. [[CRDTs]], column-level merges and delta-apply exist to lose less.
- **Core Postgres detects but doesn't resolve.** Postgres 16 added origin filtering so two-way replication doesn't loop, 18 logs conflicts, and 19 (Nov 2026) detects `update_deleted` with `retain_dead_tuples`; resolution is still left to extensions or to a human ([Postgres 19 docs](https://www.postgresql.org/docs/19/logical-replication-conflicts.html)).
- **The best conflict is one you never create.** Every vendor's own advice is to route writes for a row to one node, split keys by node, and generate IDs that can't collide ([[Global ID Generation]]).

## ***The Problem***
---
*Teams want writes accepted close to users and on whichever node is up. Single-leader replication can't give both: remote users pay a round trip to the leader, and a leader failure needs a promotion. Letting every node write fixes that and creates a new problem.*

Typical reasons teams reach for multi-master:

| Goal | Why single-leader falls short |
|---|---|
| **Low write latency in several regions** | Every write crosses an ocean to the leader |
| **Writes during a region outage** | The surviving region must promote a replica, which takes time and risks split brain ([[Leases and Fencing]]) |
| **Rolling upgrades and migrations** | Writers move from old to new cluster; for a while both take writes ([[Logical Replication and Online Migrations]]) |
| **Offline or edge clients** | Devices write while disconnected and sync later ([[CRDTs]]) |

The cost: two nodes can change the same row before either hears about the other. Both commits succeeded locally, both clients got "OK", and now the replicas disagree. The system must notice, and then pick an outcome that every node agrees on. If the rule is "newest timestamp wins", one client's acknowledged write disappears without an error.

## ***Foundations***
---
*Three ideas carry the topic: what a conflict is, why conflicts grow much faster than the cluster, and the three broad strategies (prevent, abort, resolve) every system uses some mix of.*

### What Counts as a Conflict

*A conflict is two changes to overlapping data where neither node saw the other's change first. Concurrency, not timing, is what matters.*

Two writes conflict when they are *concurrent* in the [[Time and Clocks|happens-before]] sense and touch the same item. Systems name the common shapes the same way:

| Shape | Example | Typical default |
|---|---|---|
| **insert / insert** | Two nodes insert the same primary key or unique value | Keep the newer row, or error |
| **update / update** | Two nodes change the same row | Keep the newer row (LWW) |
| **update / delete** | One node updates a row the other deleted | Skip the update (delete wins) |
| **delete / delete** | Both delete it | Harmless |
| **constraint** | Each change is valid alone, but together they break a `CHECK`, `UNIQUE` or foreign key | Usually not detected, or replication stops |

The last row is the dangerous one. PGD's docs give `CHECK (a > b)`: two individually valid updates on different nodes can break it, and replication stops until a human fixes it ([PGD column-level docs](https://www.enterprisedb.com/docs/pgd/latest/conflict-management/column-level-conflicts/01_overview_clcd/)). Bayou's insight from 1995 is that only the application knows its real notion of conflict: "storage systems must provide means for an application to specify its notion of a conflict" ([Terry et al., §4.1](https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/bayou.pdf)).

### Why Update-Anywhere Gets Worse With Scale

*Gray, Helland, O'Neil and Shasha modelled replication in 1996 and found that letting every node update every object makes reconciliations grow with the cube of the node count.*

The paper splits replication along two axes: *eager* ("Updates are applied to all replicas of an object as part of the original transaction") vs *lazy* (updates "propagate asynchronously"), and *group* ("Any node with a copy of a data item can update it") vs *master* ("Only the master can update the primary copy") ([Gray et al., §2](https://cs.uwaterloo.ca/~kdaudjee/courses/cs848/papers/gray96.pdf)). Lazy group is what this note calls asynchronous multi-master. Its rate of conflicts needing reconciliation (Equation 14):

$$
\text{Reconciliation rate} \approx \frac{\text{TPS}^2 \times \text{Action\_Time} \times (\text{Actions} \times \text{Nodes})^3}{2 \times \text{DB\_Size}}
$$

*In words:* each node runs TPS transactions per second of Actions updates each, every node replicates every object, and a conflict happens when two updates to the same object overlap in the replication window. More nodes means more writers *and* a longer window, so the rate grows as $\text{Nodes}^3$.

*Worked example:* 10 transactions per second per node, 5 updates each, 10 ms per update, 1 million objects.

| Nodes | $(\text{Actions} \times \text{Nodes})^3$ | Reconciliations per second | Per hour |
|---|---|---|---|
| 2 | $10^3$ | $\frac{100 \times 0.01 \times 10^3}{2 \times 10^6} = 0.0005$ | about 2 |
| 20 | $100^3 = 10^6$ | $\frac{100 \times 0.01 \times 10^6}{2 \times 10^6} = 0.5$ | about 1,800 |

Ten times the nodes gave a thousand times the conflicts, which is the paper's headline. The model is simple (uniform access, full replication), but it explains why every production system below works hard to keep the same row from being written in two places. Eager group replication has the same cubic growth in deadlocks instead of reconciliations ("Deadlocks rise as the third power of the number of nodes"). The paper's fix, two-tier replication, sends tentative updates from disconnected nodes to a master tier, which is the shape Bayou then built.

### Three Ways to Live With Conflicts

*Every multi-master system prevents some conflicts, aborts some, and resolves the rest after the fact. Which mix it picks decides what the application has to handle.*

```mermaid
flowchart TD
    W[Two nodes write the same row] --> Q{When is it handled?}
    Q -->|Before writing| P[Prevent: route each key to one writer,<br/>split ID ranges, per-node schemas]
    Q -->|Before commit| A[Abort: certification orders all<br/>transactions; loser rolls back<br/>Group Replication, Galera, DynamoDB MRSC]
    Q -->|After commit| R[Resolve: apply a rule on every replica]
    R --> R1[Last-writer-wins by timestamp<br/>loses a write]
    R --> R2[Merge: column-level, delta-apply,<br/>CRDT, custom procedure]
    R --> R3[Keep both: siblings, conflicts feed,<br/>CouchDB _conflicts]
    R --> R4[Stop: error until a human fixes it<br/>core Postgres]
```

- **Prevent** is free at runtime but needs application discipline.
- **Abort** keeps replicas identical and turns conflicts into client errors that must be retried. It needs a group-wide order, so it only works where nodes are close ([[Wide-Area Consensus]] explains the cost across regions).
- **Resolve** keeps writes local and fast, and pushes the cost into data quality: some acknowledged writes vanish or get merged in ways nobody asked for.

## ***How We Got Here***
---
*Multi-master went from research on disconnected systems in the 1990s, to synchronous MySQL clusters in the 2010s, to cloud multi-region tables and a slow build-out in core Postgres in the 2020s.*

```mermaid
timeline
    1995 : Bayou adds dependency checks and merge procedures
    1996 : Gray et al. publish The Dangers of Replication
    2015 : Jepsen shows Galera does not enforce first-committer-wins
    2016 : MySQL Group Replication goes GA in 5.7.17
    2017 : DynamoDB global tables launch with last-writer-wins
    2023 : Postgres 16 adds origin filtering for two-way replication
    2025 : Postgres 18 logs conflicts; AWS open-sources pgactive; DynamoDB MRSC launches
    2026 : Jepsen finds lost updates in healthy Galera clusters; Postgres 19 detects update_deleted
```

**Bayou (1995).** Xerox PARC's weakly connected storage system attached a *dependency check* ("an application-supplied query and its expected result") and a *merge procedure* to every write. The meeting-room example: two people book the same room offline; on sync the check fails, and the merge procedure tries another slot. One primary server fixed the final commit order; until then writes were shown as tentative ([Terry et al., §2, §4, §6](https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/bayou.pdf)). Today's CRDTs and custom resolvers are descendants.

**Dangers of Replication (1996).** The cubic result above made "update anywhere" a known trap in database circles, and pushed commercial systems toward master-based designs with update-anywhere as an option ([Gray et al.](https://cs.uwaterloo.ca/~kdaudjee/courses/cs848/papers/gray96.pdf)).

**Synchronous MySQL clusters (2010s).** Galera and later MySQL Group Replication (GA in 5.7.17, Dec 2016, [MySQL blog](https://dev.mysql.com/blog-archive/mysql-group-replication-its-in-5-7-17-ga/)) avoided after-the-fact resolution by certifying every transaction against a global order. Jepsen's 2015 analysis found Galera's claimed snapshot isolation was not delivered, because the team "does not honor first-committer-wins for performance reasons" ([Kingsbury](https://aphyr.com/posts/327-jepsen-mariadb-galera-cluster)).

**Postgres extensions (2010s to now).** 2ndQuadrant's BDR (now EDB Postgres Distributed), pglogical, pgEdge's Spock and AWS's pgactive built multi-master on top of logical decoding, each with its own resolver set. Core Postgres began catching up in 2023 (see [[#Where It Is Now|Where It Is Now]]).

**Cloud multi-region (2017 to now).** DynamoDB global tables (Nov 2017, [AWS](https://aws.amazon.com/about-aws/whats-new/2017/11/aws-launches-amazon-dynamodb-global-tables)) and Cosmos DB multi-region writes made multi-master a checkbox, both defaulting to last-writer-wins. DynamoDB added a strongly consistent mode in 2025 that aborts conflicting writes instead ([AWS, Jun 30, 2025](https://aws.amazon.com/blogs/aws/build-the-highest-resilience-apps-with-multi-region-strong-consistency-in-amazon-dynamodb-global-tables)).

## ***How It Works***
---
*An asynchronous multi-master system needs four parts: a way to stop changes echoing forever, a way to notice that a change collides with a local one, a rule to pick the outcome, and enough metadata (origins, commit timestamps, tombstones) to apply that rule the same way everywhere.*

### Loop Prevention With Replication Origins

*Run replication both ways and every change bounces back to where it came from. Tagging each change with its origin and filtering on that tag breaks the loop.*

Without filtering, "an update performed on pg1 would be replicated to pg2", then "captured and sent back to pg1, and so forth" ([Pace, Crunchy Data, Sep 2023](https://www.crunchydata.com/blog/active-active-postgres-16)). Postgres records a *replication origin* for each change applied by a subscription. Postgres 16 added the subscription option `origin = none`, with which "the subscriber will request the publisher to only send changes that do not have an origin", i.e. only changes made locally by clients ([PG16 release](https://www.postgresql.org/about/news/postgresql-16-released-2715/); [Pace](https://www.crunchydata.com/blog/active-active-postgres-16)).

```mermaid
sequenceDiagram
    participant C as Client
    participant A as pg1
    participant B as pg2
    C->>A: UPDATE t SET x = 5 WHERE id = 1
    Note over A: local change, origin = none
    A->>B: change (origin none)
    Note over B: applied by subscription,<br/>tagged origin = pg1
    B--xA: not sent: pg1's subscription<br/>asks only for origin none
```

Two set-up details from the same walkthrough: copy the initial data one way only (`copy_data = false` on the reverse subscription), and keep primary keys from colliding, e.g. odd sequence values on pg1 and even on pg2 ([Pace](https://www.crunchydata.com/blog/active-active-postgres-16)). With three or more nodes in a full mesh, each node subscribes to every other with `origin = none`, so each change travels one hop.

### Detecting Conflicts: Origins, Timestamps and Tombstones

*To call something a conflict the subscriber needs to know who last changed the local row and when, and it needs to remember rows that were deleted. Those three pieces of metadata are what Postgres added between 16 and 19.*

When a remote change arrives, the apply worker looks up the local row by its replica identity and compares. Postgres 19 reports these cases ([conflict docs](https://www.postgresql.org/docs/19/logical-replication-conflicts.html)):

| Conflict | What happened | What core Postgres does |
|---|---|---|
| `insert_exists`, `update_exists`, `multiple_unique_conflicts` | Incoming row breaks a unique constraint | **Error**: replication stops until fixed |
| `update_origin_differs`, `delete_origin_differs` | Local row was last changed by another origin | **Applies** the change anyway ("always applied regardless of the origin"), and logs it |
| `update_deleted` | Row was concurrently deleted by another origin | Skips the update |
| `update_missing`, `delete_missing` | Row isn't there | Skips |

`*_origin_differs` needs `track_commit_timestamp` on the subscriber, since that's where Postgres keeps each row's origin and commit time.

**Why deletes are hard.** After a delete, the row is gone; a later remote update finds nothing and can't tell "deleted concurrently" from "never existed". Treat it as missing and a resolver might turn the update into an insert, resurrecting the row. The Postgres 19 groundwork commit (Jul 2025) says exactly this: retaining deleted tuples "allows us to correctly ignore concurrent updates to the same tuple. Without this, an UPDATE might be misinterpreted as an INSERT". It keeps them by creating a `pg_conflict_detection` slot whose xmin holds back [[MVCC and Version Garbage Collection|VACUUM]] ([commit message](https://www.postgresql.org/message-id/E1ueQG2-000IEd-0c@gemulon.postgresql.org)). The shipped option is `retain_dead_tuples`, with `max_retention_duration` to cap how much bloat it may cause ([PG19 notes](https://www.postgresql.org/docs/19/release-19.html)). These retained dead rows play the role of tombstones in [[Anti-Entropy and Repair|Dynamo-style systems]].

### Resolution Rules

*Once a conflict is found, a resolver picks the winner. The menu is the same across products; the defaults almost always pick the newer commit timestamp.*

| Resolver | Meaning | Who uses it |
|---|---|---|
| **Newer commit timestamp wins** | Keep the row with the later commit time; ties broken by node ID | PGD `update_if_newer` (default for insert/update conflicts; "higher nodeid wins" ties), Spock `last_update_wins`, pgactive, Cosmos DB, DynamoDB MREC |
| **Apply remote / keep local** | Always take the incoming row, or always keep ours | Core Postgres for `origin_differs` (apply remote), proposed core resolvers |
| **Skip** | Drop the incoming change | PGD for `update_recently_deleted`, `delete_missing` |
| **Error** | Stop and wait for a human | Core Postgres for unique violations; PGD for DDL apply errors |
| **Custom** | Application code merges | Cosmos DB merge stored procedure, pgactive conflict handler, PGD conflict triggers |
| **Keep both** | Store every version and let the app choose | CouchDB `_conflicts`, Cosmos DB conflicts feed, Dynamo siblings ([[Replication]]) |

Sources: [PGD conflict reference (v6.5.1)](https://www.enterprisedb.com/docs/pgd/latest/reference/conflicts/), [Spock conflicts](https://docs.pgedge.com/spock-v5/conflicts), [pgactive](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgactive.actact.replication.html), [Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/conflict-resolution-policies), [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html), [CouchDB](https://docs.couchdb.org/en/latest/replication/conflicts.html), [Postgres CDR design](https://wiki.postgresql.org/wiki/Conflict_Detection_and_Resolution).

**Deletes usually win.** Cosmos DB: "the deleted version always wins over either insert or replace conflicts. This outcome occurs no matter what the value of the conflict resolution path is." pgactive discards "any UPDATE that arrives after a DELETE". PGD skips `update_recently_deleted`.

**Last-writer-wins only converges if everyone breaks ties the same way.** Timestamps from different machines can be equal or skewed, so each system adds a deterministic tiebreak (node ID in PGD; a system choice in Cosmos DB; CouchDB uses "a deterministic algorithm so that the same choice will be made on all peers"). Convergence is guaranteed; keeping the write the user meant is not, since clock skew decides the winner ([[Time and Clocks]], [[Clock Synchronization]]).

**Worked example (LWW losing an acknowledged write).** Nodes A and B, clocks 30 ms apart. Account row `balance = 100`.

| Real time | A (clock +30 ms) | B | Note |
|---|---|---|---|
| 10:00:00.000 | client deposits 50 → `150`, commit ts 10:00:00.030 | | A says OK |
| 10:00:00.010 | | client withdraws 20 → `80`, commit ts 10:00:00.010 | B says OK |
| 10:00:00.200 | receives B's row (ts .010 < .030): keep local `150` | receives A's row (ts .030 > .010): apply `150` | both converge on 150 |

Both clients were told OK; the right answer is 130; the withdrawal is gone. Note that the withdrawal really happened *later*, but A's fast clock made its write "newer". Delta-apply (below) or a [[CRDTs|PN-counter]] gets 130.

### Row-Level vs Column-Level Merges

*Shipping whole rows means a change to one column overwrites a concurrent change to another. Tracking columns separately, or shipping deltas, keeps both.*

Logical replication sends the full row, so concurrent edits to *different* columns still collide. Crunchy's Postgres 16 walkthrough shows the worst case with no resolver at all: pg1 changes `email`, pg2 changes `last_name`, both commit; each node then applies the other's full row, so pg1 ends with the new last name and the old email, and pg2 with the new email and the old last name. "This happens because the entire row is sent over during logical replication and not just the fields that were updated... In such cases, even eventual consistency is not possible" ([Pace](https://www.crunchydata.com/blog/active-active-postgres-16)). Plain apply-remote doesn't even converge; LWW at least converges, but drops one edit.

Three fixes:

- **Column-level conflict detection (PGD).** "PGD tracks the timestamp of the last change for each column separately." For a row `(1,1)` where one node sets `a = 100` and another sets `b = 100`, column-level resolution gives `(100,100)` on both nodes, while row-level `update_if_newer` gives `(1,100)`. It needs `REPLICA IDENTITY FULL` and makes cross-column constraint violations easier ([PGD](https://www.enterprisedb.com/docs/pgd/latest/conflict-management/column-level-conflicts/01_overview_clcd/)).
- **Delta-apply (Spock).** For counters and balances, mark a column `log_old_value=true, delta_apply_function=spock.delta_apply`; the subscriber applies `local_value + (new_value - old_value)` instead of overwriting ([Spock](https://docs.pgedge.com/spock-v5/conflicts)). In the worked example above, B's change arrives at A as "100 → 80", so A computes $150 + (80 - 100) = 130$, and B does $80 + (150 - 100) = 130$.
- **CRDT column types.** PGD can merge values "without discarding any information" using CRDT types instead of picking a winner. The trade-offs are the usual [[CRDTs]] ones: counters merge cleanly, but invariants like "balance ≥ 0" don't.

### Certification: Synchronous Multi-Primary

*Group Replication and Galera don't resolve conflicts at all. They put every commit through a total order, and the second of two conflicting transactions aborts on its own node before the client hears OK.*

At commit, the originating server "atomically broadcasts the write values (the rows that were changed) and the corresponding write set (the unique identifiers of the rows that were updated)". Every member checks each transaction against concurrent ones in the same order: "if two concurrent transactions, that executed on different servers, update the same row, then there is a conflict... the transaction that was ordered first commits on all servers, and the transaction ordered second aborts... This is in fact a distributed first commit wins rule" ([MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/group-replication-summary.html)). Galera does the same with a "deterministic certification test, using the primary keys" run on every node, and the losing origin "returns a deadlock error" ([MariaDB docs](https://mariadb.com/docs/galera-cluster/galera-architecture/certification-based-replication)).

```mermaid
sequenceDiagram
    participant A as Member A
    participant G as Group order (total order broadcast)
    participant B as Member B
    Note over A: t1: UPDATE row 42 (executes locally)
    Note over B: t2: UPDATE row 42 (executes locally)
    B->>G: write set {row 42} for t2
    A->>G: write set {row 42} for t1
    G->>A: deliver t2, then t1
    G->>B: deliver t2, then t1
    Note over A,B: everyone certifies t2: no conflict, commit
    Note over A,B: everyone certifies t1: overlaps t2, abort
    A-->>A: roll back t1, client gets an error and retries
```

Because certification checks only rows written, its guarantees have holes the docs list for multi-primary mode ([limitations](https://dev.mysql.com/doc/refman/8.4/en/group-replication-limitations.html)):

- `SERIALIZABLE` is refused, and gap locks aren't certified (InnoDB can't export them), so read-dependent anomalies slip through.
- `SELECT ... FOR UPDATE` locks are local only: "the lock is not shared across the members of the group".
- Cascading foreign keys "can result in undetected conflicts and lead to inconsistent data".
- Concurrent DDL and DML on the same object from different servers isn't supported.
- At most 9 members per group.

MySQL's own advice is to send transactions that tend to conflict to the same server, "where they have a chance to synchronize on the local lock manager instead of being rolled back". Certification is [[Paxos|consensus]] on a log of write sets (the same idea as [[Shared Logs]]), which is why it works in one region and gets expensive across several.

### Cloud Multi-Region Tables

*The managed databases give you multi-master with LWW by default, plus a few escape hatches. DynamoDB now also offers an abort-style mode.*

| | Cosmos DB multi-region writes | DynamoDB global tables (MREC) | DynamoDB global tables (MRSC) |
|---|---|---|---|
| Replication | Asynchronous | Asynchronous | Synchronous to at least one other region |
| Conflict handling | LWW on `_ts` or a custom numeric path; or a merge stored procedure; failures go to a conflicts feed | LWW per item on "the latest internal timestamp" | Concurrent write fails with `ReplicatedWriteConflictException`; retry |
| Delete vs update | Delete always wins | LWW | n/a |
| Limits | Custom policy only on the NoSQL API, set at container creation | Transactions atomic only within the region; conditional writes see only the local copy | Exactly 3 regions (or 2 + witness); empty table at creation; no transactions, TTL or LSIs |

Sources: [Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/conflict-resolution-policies); [DynamoDB global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html).

DynamoDB's MREC note is the one most worth reading twice: a conditional write ("only if version = 7") is checked "against the version of the item in the Region", so two regions can both pass the check and LWW then drops one. Optimistic locking doesn't survive asynchronous multi-master.

### Designing to Avoid Conflicts

*Every vendor's guidance boils down to "don't write the same row in two places at once". These patterns keep the benefits of multi-master while making conflicts rare or impossible.*

| Pattern | How it avoids conflicts | Cost |
|---|---|---|
| **Home node per key** (route each user or tenant's writes to one node) | Each row has one writer; other nodes are failover only | Need routing ([[Cluster Metadata and Routing]]); failover re-homes keys |
| **Disjoint data per node** ("assign each node a separate schema", pgactive) | Nodes never touch the same rows | Cross-node queries see stale data |
| **Collision-free IDs** (odd/even sequences, UUIDv7, global sequences) | No insert/insert conflicts | See [[Global ID Generation]] |
| **Append-only tables** (insert events, never update) | Inserts with unique IDs don't conflict | Readers must fold events ([[Event Sourcing and CQRS]]) |
| **Mergeable types** (counters, sets) | Concurrent changes combine | [[CRDTs]]; invariants still need coordination |
| **Never update primary keys** | Avoids conflicts LWW can't resolve (pgactive) | Schema discipline |

pgactive's documentation says it directly: "Write to only one node. Write to independent database subsets on each node" ([pgactive](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgactive.actact.replication.html)). When a workload truly needs one row written in many regions with no loss, the answer is consensus per row or range instead of multi-master: [[Distributed SQL]] (Spanner, CockroachDB) and [[Wide-Area Consensus]].

## ***Where It Is Now***
---
*As of December 2026: core Postgres detects nearly every conflict type but still resolves none, extensions fill the gap with last-update-wins, Jepsen's March 2026 report shows synchronous multi-master still loses updates, and the clouds now offer both LWW and abort-style modes.*

- **Postgres 19 (released Nov 19, 2026)** added `retain_dead_tuples` and `max_retention_duration`, the `update_deleted` counter in `pg_stat_subscription_stats`, and sequence synchronization, which removes one of the old reasons for odd/even sequences ([PG19 notes](https://www.postgresql.org/docs/19/release-19.html)). Built-in resolvers (`apply_remote`, `keep_local`, `last_update_wins`) were designed on the wiki in 2024 ([CDR wiki](https://wiki.postgresql.org/wiki/Conflict_Detection_and_Resolution)) but are not in 19; core still applies `origin_differs` changes and stops on unique violations.
- **Postgres 18 (Sep 2025)** logs conflicts and counts them in `pg_stat_subscription_stats` ([18 notes](https://www.postgresql.org/docs/current/release-18.html)).
- **Extensions.** EDB PGD is at 6.5.1 with 13 detected conflict types and `update_if_newer` as the default for most ([PGD](https://www.enterprisedb.com/docs/pgd/latest/reference/conflicts/)); its commit scopes add Quorum Commit, which commits "together or roll back together", so conflicts can be prevented "before they occur" for chosen transactions, plus Lag Control and CAMO ([commit scopes](https://www.enterprisedb.com/docs/pgd/latest/reference/commit-scopes/)). Spock "provides multi-master replication for PostgreSQL versions 15, 16, 17, 18, and 19" ([README](https://raw.githubusercontent.com/pgEdge/spock/main/README.md)). AWS open-sourced pgactive on Jun 9, 2025, building on Postgres 16's bidirectional replication ([AWS](https://aws.amazon.com/about-aws/whats-new/2025/06/open-sourcing-pgactive-active-active-replication-extension-postgresql)); it still doesn't replicate DDL.
- **Galera (Jepsen, Mar 16, 2026).** On MariaDB 12.1.2 to 12.2.2 with Galera 26.4.x, Jepsen found Lost Update (P4) and stale reads in healthy clusters with no faults injected, and lost acknowledged writes under crashes and partitions. It concludes read-modify-write patterns "are likely unsafe"; all four issues were unresolved at publication ([Jepsen](https://jepsen.io/analyses/mariadb-galera-cluster-12.1.2)). Use [[Isolation Testing]] tools before trusting any multi-primary isolation claim.
- **DynamoDB MRSC** launched Jun 30, 2025 (preview at re:Invent 2024), giving zero-RPO multi-region writes by aborting concurrent writers rather than resolving them ([AWS](https://aws.amazon.com/blogs/aws/build-the-highest-resilience-apps-with-multi-region-strong-consistency-in-amazon-dynamodb-global-tables)).

## ***Trade-offs & Open Problems***
---
*Multi-master trades write locality and availability for either aborts (synchronous) or silent data loss and merge surprises (asynchronous). The unsolved parts are invariants, deletes, schema changes and knowing how much you lost.*

| Approach | Gains | Costs |
|---|---|---|
| Synchronous certification | Replicas never diverge; conflicts surface as errors | Group-wide round trip per commit; retries; gaps (gap locks, cascades, `SELECT FOR UPDATE`); 9-node limit |
| Async + LWW | Local commits, simplest operation, always converges | Loses acknowledged writes; clock skew picks winners; constraint violations go undetected |
| Async + column-level / delta / CRDT | Loses much less | More metadata (`REPLICA IDENTITY FULL`, old values); still can't keep cross-row invariants |
| Async + error (core Postgres) | Nothing lost silently | Replication stops; a human must fix it; skipping can desynchronize |
| Avoid conflicts by design | No conflicts at all | Routing and schema discipline; failover must re-home writers |

Open problems:

- **Invariants across rows.** Uniqueness of non-key columns, foreign keys and "balance ≥ 0" need coordination; resolvers can only pick or merge single rows. pgactive notes "dangling foreign keys can occur because pgactive doesn't support cross-node row locking".
- **Delete tombstones vs storage.** Detecting `update_deleted` means keeping dead rows; `max_retention_duration` caps the bloat but then the detection window has a hole.
- **DDL.** Core Postgres and pgactive don't replicate it; Group Replication forbids concurrent DDL and DML on one object; Spock and PGD replicate it but must order it carefully. See [[Online Schema Change]].
- **Measuring loss.** LWW systems rarely tell the application its write lost. Conflict logs (Postgres 18, `spock.resolutions`, `pgactive_conflict_history`) help; comparing replicas afterwards is [[Drift Detection for Derived Data]] territory.
- **Clock quality.** Every LWW rule is only as good as commit timestamps; better clocks ([[Clock Synchronization]]) shrink the window where skew picks the wrong winner but can't remove true concurrency.

## ***Resources***
---
*Papers explain why update-anywhere is hard; vendor docs give the exact conflict types and defaults; Jepsen shows what actually happens.*

**Papers**
- [The Dangers of Replication and a Solution](https://cs.uwaterloo.ca/~kdaudjee/courses/cs848/papers/gray96.pdf): Gray, Helland, O'Neil, Shasha, SIGMOD 1996. Eager/lazy × group/master and the cubic growth.
- [Managing Update Conflicts in Bayou](https://www.cs.princeton.edu/courses/archive/fall15/cos518/papers/bayou.pdf): Terry et al., SOSP 1995. Dependency checks and merge procedures.

**PostgreSQL**
- [Logical replication conflicts (19)](https://www.postgresql.org/docs/19/logical-replication-conflicts.html); [Postgres 19 release notes](https://www.postgresql.org/docs/19/release-19.html); [18 release notes](https://www.postgresql.org/docs/current/release-18.html); [Postgres 16 release](https://www.postgresql.org/about/news/postgresql-16-released-2715/).
- [Conflict-data retention commit](https://www.postgresql.org/message-id/E1ueQG2-000IEd-0c@gemulon.postgresql.org) (Zhijie Hou, committed by Amit Kapila, Jul 2025); [Conflict Detection and Resolution design (wiki)](https://wiki.postgresql.org/wiki/Conflict_Detection_and_Resolution).
- [Active Active in Postgres 16](https://www.crunchydata.com/blog/active-active-postgres-16): Brian Pace, Crunchy Data, Sep 2023. Origin filtering and the full-row overwrite example.
- [EDB PGD conflict reference](https://www.enterprisedb.com/docs/pgd/latest/reference/conflicts/), [column-level detection](https://www.enterprisedb.com/docs/pgd/latest/conflict-management/column-level-conflicts/01_overview_clcd/), [commit scopes](https://www.enterprisedb.com/docs/pgd/latest/reference/commit-scopes/).
- [Spock README](https://raw.githubusercontent.com/pgEdge/spock/main/README.md); [Spock conflicts](https://docs.pgedge.com/spock-v5/conflicts).
- [pgactive conflicts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgactive.actact.replication.html); [pgactive open-source announcement](https://aws.amazon.com/about-aws/whats-new/2025/06/open-sourcing-pgactive-active-active-replication-extension-postgresql).

**MySQL and MariaDB**
- [Group Replication summary](https://dev.mysql.com/doc/refman/8.4/en/group-replication-summary.html) and [limitations](https://dev.mysql.com/doc/refman/8.4/en/group-replication-limitations.html) (MySQL 8.4).
- [Galera certification-based replication](https://mariadb.com/docs/galera-cluster/galera-architecture/certification-based-replication).
- [Jepsen: MariaDB Galera Cluster 12.1.2](https://jepsen.io/analyses/mariadb-galera-cluster-12.1.2) (Mar 2026); [Jepsen: MariaDB Galera Cluster](https://aphyr.com/posts/327-jepsen-mariadb-galera-cluster) (2015).

**Cloud and document stores**
- [Cosmos DB conflict resolution policies](https://learn.microsoft.com/en-us/azure/cosmos-db/conflict-resolution-policies).
- [DynamoDB global tables: how it works](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html); [MRSC launch post](https://aws.amazon.com/blogs/aws/build-the-highest-resilience-apps-with-multi-region-strong-consistency-in-amazon-dynamodb-global-tables).
- [CouchDB replication and conflict model](https://docs.couchdb.org/en/latest/replication/conflicts.html).

## ***Related Notes***
---
*Where to go next: the replication families, the mergeable data types, the Postgres machinery underneath, and the strongly consistent alternatives.*

- [[Replication]] — Where multi-leader sits next to primary-backup, chain, quorum and leaderless replication.
- [[CRDTs]] — Data types whose concurrent updates merge without losing writes.
- [[Logical Replication and Online Migrations]] — The Postgres and MySQL row-change stream that multi-master is built on, and its bidirectional section.
- [[Change Data Capture]] — The same decoding machinery, feeding other systems.
- [[Leaderless Consensus]] — Ordering commands without a single leader, the consensus-based route to multi-writer.
- [[Anti-Entropy and Repair]] — Tombstones and repair in Dynamo-style systems.
- [[Time and Clocks]] — Happens-before, version vectors and why last-writer-wins depends on clocks.
- [[Clock Synchronization]] — How good commit timestamps can be.
- [[Global ID Generation]] — IDs that can't collide across writers.
- [[Distributed SQL]] — Consensus per range instead of conflict resolution.
- [[Wide-Area Consensus]] — What strong multi-region writes cost.
- [[Isolation Testing]] — Checking whether a multi-primary database keeps its isolation claims.
- [[Online Schema Change]] — DDL in a world where several nodes take writes.
- [[Drift Detection for Derived Data]] — Finding replicas that silently diverged.
