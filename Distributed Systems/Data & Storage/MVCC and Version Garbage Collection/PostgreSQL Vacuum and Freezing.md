---
tags:
  - distributed-systems
  - storage
  - postgresql
  - mvcc
  - garbage-collection
  - vacuum
  - wraparound
status: complete
sources:
  - https://www.postgresql.org/docs/19/routine-vacuuming.html
  - https://www.postgresql.org/docs/19/runtime-config-vacuum.html
  - https://www.postgresql.org/docs/19/progress-reporting.html
  - https://www.postgresql.org/docs/19/storage-hot.html
  - https://www.postgresql.org/docs/19/storage-vm.html
  - https://www.postgresql.org/docs/19/sql-repack.html
  - https://www.postgresql.org/docs/19/release-19.html
  - https://www.postgresql.org/docs/release/18.0/
  - https://www.postgresql.org/docs/release/17.0/
  - https://www.postgresql.org/docs/release/16.0/
  - https://www.postgresql.org/docs/release/14.0/
  - https://www.postgresql.org/docs/release/13.0/
  - https://www.postgresql.org/docs/release/9.6.0/
  - https://www.postgresql.org/docs/release/8.1.0/
  - https://www.postgresql.org/message-id/E1pAZdz-000qdG-RL%40gemulon.postgresql.org
  - https://www.postgresql.org/message-id/E1thvPs-006b6z-5H@gemulon.postgresql.org
  - https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf
  - https://pganalyze.com/blog/5mins-postgres-17-faster-vacuum-adaptive-radix-trees
  - https://pgedge.com/blog/looking-forward-to-postgres-19-autovacuum-tweaks
  - https://thebuild.com/blog/eight-bytes-is-the-easy-part/
  - https://supabase.com/blog/orioledb-public-beta
  - https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/
  - https://console.tritondatacenter.com/blog/manta-postmortem-7-27-2015
  - https://runbooks.gitlab-static.net/patroni/pg_xid_wraparound_alert/index.html
created: 2026-12-11
updated: 2026-12-11
---

# PostgreSQL Vacuum and Freezing

## Table Of Contents
- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Tuples, Line Pointers and Dead Items|Tuples, Line Pointers and Dead Items]]
    - [[#The Visibility Map|The Visibility Map]]
    - [[#Transaction IDs Are a Circle|Transaction IDs Are a Circle]]
    - [[#Multixacts|Multixacts]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One VACUUM, Phase by Phase|One VACUUM, Phase by Phase]]
    - [[#Pruning and HOT Between Vacuums|Pruning and HOT Between Vacuums]]
    - [[#Freezing: Normal, Eager, Aggressive, Failsafe|Freezing: Normal, Eager, Aggressive, Failsafe]]
    - [[#Autovacuum: When, Which Table, How Fast|Autovacuum: When, Which Table, How Fast]]
    - [[#Rewriting Instead of Vacuuming: REPACK|Rewriting Instead of Vacuuming: REPACK]]
    - [[#What a Wraparound Emergency Looks Like|What a Wraparound Emergency Looks Like]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*PostgreSQL's VACUUM does two unrelated jobs, cleaning up dead row versions and freezing old ones before 32-bit transaction IDs wrap, and most production pain comes from the second. This note is the deep dive on PostgreSQL's collector; the cross-database picture is in [[MVCC and Version Garbage Collection]].*

- **Two jobs, one tool.** VACUUM removes dead tuples and their index entries (space), and freezes old tuples so their transaction IDs can be reused (correctness). A table with no dead rows at all still needs the second job ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)).
- **The visibility map is the shortcut.** Two bits per heap page, *all-visible* and *all-frozen*, let vacuum skip pages and let index-only scans skip the heap ([docs](https://www.postgresql.org/docs/19/storage-vm.html)).
- **Freezing has escalating modes.** Normal vacuum freezes what it happens to touch; since PostgreSQL 18 it also eagerly scans some all-visible pages to freeze them early; an *aggressive* vacuum must visit every page not yet all-frozen; the *failsafe* drops everything but freezing ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)).
- **Autovacuum decides when and which table.** Triggers are thresholds on dead, inserted and changed tuples and on XID age; PostgreSQL 19 replaces catalog order with a **score** per table ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html); [release notes](https://www.postgresql.org/docs/19/release-19.html)).
- **When it goes wrong,** the database stops assigning XIDs 3 million short of wraparound and only read-only work runs. Mandrill (2019) was down about 40 hours this way ([Mailchimp](https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/)).
- **Now (Dec 2026):** PostgreSQL 19 (Nov 19, 2026) adds autovacuum scoring, parallel autovacuum, `REPACK (CONCURRENTLY)`, query-time all-visible marking and 64-bit multixact members. 64-bit XIDs themselves are not expected in PostgreSQL 20 ([Pettus, May 2026](https://thebuild.com/blog/eight-bytes-is-the-easy-part/)); OrioleDB, an undo-based table engine with 64-bit XIDs, entered public beta on Supabase (Oct 28, 2026) ([Supabase](https://supabase.com/blog/orioledb-public-beta)).

## ***The Problem***
---
*PostgreSQL never overwrites a row in place, so every UPDATE and DELETE leaves a dead version behind, and every row carries 32-bit transaction IDs that will eventually be ambiguous. Something has to clean up the first and stamp out the second, without stopping the workload.*

What goes wrong when vacuum falls behind, and what the user sees:

| Behind on | What happens | What users see | Source |
|---|---|---|---|
| Removing dead tuples | Table and indexes grow; pages hold fewer live rows | Slower scans and index lookups, disk growth (bloat) | [docs](https://www.postgresql.org/docs/19/routine-vacuuming.html) |
| Setting all-visible bits | Index-only scans must fetch heap pages anyway | Queries that "should" be index-only read the table | [docs](https://www.postgresql.org/docs/19/routine-vacuuming.html) |
| Updating statistics (ANALYZE) | Planner works from stale row counts | Bad plans | [docs](https://www.postgresql.org/docs/19/routine-vacuuming.html) |
| Freezing | Oldest unfrozen XID approaches $2^{31}$ transactions old | Warnings, then the database refuses new XIDs | [docs](https://www.postgresql.org/docs/19/routine-vacuuming.html) |

The cruel part is timing. The Joyent Manta team wrote after their 2015 outage that "a database can go years without seeing any symptoms" ([Joyent](https://console.tritondatacenter.com/blog/manta-postmortem-7-27-2015)), and then an anti-wraparound vacuum on a big, busy table arrives all at once. Notion's 2021 move to sharding was driven partly by vacuum stalling and the risk of wraparound (see [[Sharded Postgres]]).

## ***Foundations***
---
*Four building blocks: how a heap page stores versions and what "dead" means, the visibility map, why 32-bit XIDs form a circle, and multixacts, the second ID space that also needs freezing.*

### Tuples, Line Pointers and Dead Items

- **A tuple header carries `xmin` and `xmax`,** the inserting and deleting transaction IDs, both 32-bit ([Pettus](https://thebuild.com/blog/eight-bytes-is-the-easy-part/)). Whether a version is visible to a snapshot is decided by comparing those IDs with the snapshot (see [[MVCC and Version Garbage Collection]] and [[Consistency Models]]).
- **Indexes point at line pointers (item IDs),** not at tuples directly. When a HOT chain is pruned, "its item identifier is converted to a redirect" to the oldest still-needed version, and dead intermediate versions are removed outright ([HOT docs](https://www.postgresql.org/docs/19/storage-hot.html)).
- **A dead tuple** is a version no running or future snapshot can see: its deleter committed before the *xmin horizon*, the oldest XID any snapshot still needs. What holds the horizon back (long transactions, prepared transactions, replication slots, standby feedback) is covered in [[MVCC and Version Garbage Collection#PostgreSQL: The xmin Horizon and Wraparound|MVCC and Version Garbage Collection]].
- **A dead item** is a line pointer whose tuple data is gone but which indexes may still reference. Vacuum collects these item IDs (the "dead item identifiers" in `pg_stat_progress_vacuum`), deletes the matching index entries, and only then can it mark the line pointers unused ([progress docs](https://www.postgresql.org/docs/19/progress-reporting.html)). That ordering is why index vacuuming is the expensive middle of every vacuum.

### The Visibility Map

The visibility map (VM) is a separate fork of each table (`<filenode>_vm`) with "two bits per heap page" ([docs](https://www.postgresql.org/docs/19/storage-vm.html)):

| Bit | Meaning | Who benefits |
|---|---|---|
| **all-visible** | "the page does not contain any tuples that need to be vacuumed" | Vacuum skips the page; index-only scans skip the heap fetch |
| **all-frozen** | "all tuples on the page have been frozen", so "even an anti-wraparound vacuum need not revisit the page" | Aggressive vacuums skip the page |

The map is conservative: a set bit is always true, a clear bit "might or might not be true". Bits "are cleared by any data-modifying operations on a page" ([docs](https://www.postgresql.org/docs/19/storage-vm.html)).

```mermaid
stateDiagram-v2
    [*] --> NotAllVisible: insert or update lands on page
    NotAllVisible --> AllVisible: vacuum (or, since PG 19, a query scan) finds every tuple visible to all
    AllVisible --> AllFrozen: vacuum freezes every tuple on the page
    NotAllVisible --> AllFrozen: vacuum prunes and freezes in one visit
    AllVisible --> NotAllVisible: any insert, update, delete or lock on the page
    AllFrozen --> NotAllVisible: any insert, update, delete or lock on the page
```

*The debt that matters:* pages sitting in **AllVisible but not AllFrozen**. Normal vacuums used to skip them (they have nothing to clean), so they piled up until an aggressive vacuum had to read them all, often from disk ([commit, Feb 2025](https://www.postgresql.org/message-id/E1thvPs-006b6z-5H@gemulon.postgresql.org)).

The storage page still says bits "are only set by vacuum"; PostgreSQL 19's release notes say query table scans can now mark pages all-visible too ([release notes](https://www.postgresql.org/docs/19/release-19.html)). The diagram follows the release notes.

### Transaction IDs Are a Circle

XIDs are 32 bits and "compared using modulo-$2^{32}$ arithmetic", so "for every normal XID, there are two billion XIDs that are 'older' and two billion that are 'newer'" ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)). Comparison is by signed distance:

$$
a \text{ precedes } b \iff \big((a - b) \bmod 2^{32}\big) \ge 2^{31}
$$

*In plain English:* walk forward from $a$; if you reach $b$ within about 2.1 billion steps, $a$ is older. Everything is relative to the current XID, so an unfrozen tuple that gets more than $2^{31}$ transactions old would suddenly look like it was written in the future and vanish.

*Worked example:* the counter is near the top of the range. $a = 4{,}294{,}967{,}000$ and $b = 100$ (the counter wrapped). $(a - b) \bmod 2^{32} = 4{,}294{,}966{,}900 \ge 2^{31}$, so $a$ precedes $b$: the row written at 4.29 billion is correctly older than the one written at 100. Now leave a tuple with $x_{min} = 100$ unfrozen while the counter reaches $100 + 2^{31} + 1$: the distance flips sign and the old row is treated as newer than every snapshot, so it disappears. Freezing prevents that.

**Freezing** marks a tuple as visible to everyone forever. Modern versions "just set a flag bit, preserving the row's original `xmin` for possible forensic use"; before 9.4 the `xmin` was overwritten with `FrozenTransactionId` (2) ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)). Each table records `pg_class.relfrozenxid`, the oldest unfrozen XID left after the last vacuum that advanced it, and each database's `datfrozenxid` is the minimum of its tables' values. `age(datfrozenxid)` is the number to watch.

### Multixacts

When several transactions lock the same row (for example, two `SELECT ... FOR SHARE`), the row's `xmax` holds a **multixact ID** that maps to a list of member XIDs. Multixact IDs are also 32-bit and wrap, so they need freezing too, tracked by `relminmxid` ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)).

There are two limits. The ID space behaves like the XID space. The **member** space is separate: once members exceed "approximately 2 billion entries (occupying roughly 10GB in the `pg_multixact/members` directory), aggressive vacuum scans will occur more often for all tables" ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)). PostgreSQL 19 made members 64-bit ([release notes](https://www.postgresql.org/docs/19/release-19.html)) and added `pg_get_multixact_stats()` to watch them.

## ***How We Got Here***
---
*Autovacuum has existed in the server for twenty years; most of the last decade's work has been about making freezing cheaper and less bursty, and making vacuum use memory and I/O more sensibly.*

```mermaid
timeline
    title PostgreSQL vacuum and freezing
    2005 : 8.1 autovacuum moves into the server
    2014 : 9.4 freezing sets a flag bit, keeps xmin
    2016 : 9.6 all-frozen pages skipped even by anti-wraparound vacuum
    2020 : 13 insert-triggered autovacuum, parallel index vacuum
    2021 : 14 failsafe, index vacuum bypass
    2023 : 16 page-level freezing, BUFFER_USAGE_LIMIT
    2024 : 17 TidStore, no 1 GB limit, combined prune and freeze WAL
    2025 : 18 eager freezing, dead-tuple cap, worker slots
    2026 : 19 scoring, parallel autovacuum, REPACK, 64-bit multixact members
```

| Version (release date) | Change | Why it mattered |
|---|---|---|
| 8.1 (Nov 8, 2005) | `contrib/pg_autovacuum` moved into the server (Alvaro Herrera) ([notes](https://www.postgresql.org/docs/release/8.1.0/)) | Vacuuming became something the database did for itself |
| 9.4 (2014) | Freezing sets a flag instead of overwriting `xmin` ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)) | Frozen rows keep their history for forensics |
| 9.6 (Sep 29, 2016) | "Avoid re-vacuuming pages containing only frozen tuples" (Sawada, Haas, Freund) ([notes](https://www.postgresql.org/docs/release/9.6.0/)) | Before this, anti-wraparound vacuum "had to visit every page of a table"; the all-frozen bit made big, cold tables cheap |
| 13 (Sep 24, 2020) | Inserts trigger autovacuum (Albe, Praliaskouski); `PARALLEL` index vacuuming (Sawada, Kapila) ([notes](https://www.postgresql.org/docs/release/13.0/)) | Insert-only tables stopped building a freezing backlog that all came due "at once" |
| 14 (Sep 30, 2021) | Failsafe (`vacuum_failsafe_age`) (Sawada, Geoghegan); skip index vacuuming when removable entries are "insignificant" ([notes](https://www.postgresql.org/docs/release/14.0/)) | A last-resort mode that finishes freezing fast |
| 16 (Sep 14, 2023) | Page-level freezing during normal vacuums (Geoghegan); `BUFFER_USAGE_LIMIT` (Plageman) ([notes](https://www.postgresql.org/docs/release/16.0/); [commit](https://www.postgresql.org/message-id/E1pAZdz-000qdG-RL%40gemulon.postgresql.org)) | Freeze whole pages at once to save WAL; "full-table freeze vacuums less necessary" |
| 17 (Sep 26, 2024) | TidStore for dead items (Sawada, Naylor); more compact prune/freeze WAL (Plageman, Linnakangas) ([notes](https://www.postgresql.org/docs/release/17.0/)) | No more silent 1 GB cap on vacuum memory; fewer index passes |
| 18 (Sep 25, 2025) | Eager scanning of all-visible pages (Plageman); `autovacuum_vacuum_max_threshold` (Bossart, Yhuel); `autovacuum_worker_slots`; `relallfrozen` ([notes](https://www.postgresql.org/docs/release/18.0/)) | Spreads aggressive-vacuum work over normal vacuums; big tables vacuum sooner |
| 19 (Nov 19, 2026) | Autovacuum scoring (Bossart); parallel autovacuum (Davydov); `REPACK` (Houska et al.); query scans set all-visible (Plageman); 64-bit multixact members (Orlov) ([notes](https://www.postgresql.org/docs/19/release-19.html)) | Urgent tables first; bloat fixed without downtime |

## ***How It Works***
---
*Follow one vacuum through its phases, then the cleanup that happens between vacuums, then the freezing modes, then how autovacuum picks and paces work, then the rewrite path and what an emergency looks like.*

### One VACUUM, Phase by Phase

*A plain (lazy) VACUUM never blocks reads or writes. It scans the heap, collects dead item IDs in memory, and every time memory fills it must sweep every index and then revisit the heap.*

The phases, as `pg_stat_progress_vacuum` reports them ([progress docs](https://www.postgresql.org/docs/19/progress-reporting.html)):

```mermaid
flowchart TD
    A[initializing] --> B[scanning heap<br/>prune, defragment, freeze,<br/>collect dead item IDs]
    B -->|dead-item memory full| C[vacuuming indexes<br/>delete entries for collected IDs]
    C --> D[vacuuming heap<br/>mark those line pointers unused]
    D -->|more heap left| B
    B -->|heap finished| C2[vacuuming indexes]
    C2 --> D2[vacuuming heap]
    D2 --> E[cleaning up indexes]
    E --> F[truncating heap<br/>return empty tail pages to OS]
    F --> G[performing final cleanup<br/>free space map, pg_class stats]
```

- **Scanning heap** prunes and defragments each page "if required, and possibly perform[s] freezing activity". Pages that the VM marks all-visible are skipped unless this is an aggressive or eager scan.
- **Vacuuming indexes** "will happen at least once per vacuum" if the table has indexes, and "may happen multiple times" if `maintenance_work_mem` (or `autovacuum_work_mem`) "is insufficient to store the number of dead tuples found" ([progress docs](https://www.postgresql.org/docs/19/progress-reporting.html)). Every extra pass reads every index again. Since 14, vacuum may skip index vacuuming when the removable entries are insignificant (`INDEX_CLEANUP auto`) ([14 notes](https://www.postgresql.org/docs/release/14.0/)).
- **Truncating heap** needs an `ACCESS EXCLUSIVE` lock briefly; `vacuum_truncate` (default on) controls it ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)).
- **Plain VACUUM doesn't shrink files** except for that tail truncation; freed space goes to the free space map for reuse ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)).

**Dead-item memory.** Before 17, dead item IDs lived in "a simple array" with a 1 GB limit; 17 replaced it with TidStore on an adaptive radix tree (John Naylor, Masahiko Sawada), and vacuum "is no longer silently limited to one gigabyte" ([pganalyze](https://pganalyze.com/blog/5mins-postgres-17-faster-vacuum-adaptive-radix-trees); [17 notes](https://www.postgresql.org/docs/release/17.0/)).

*Worked example ([pganalyze](https://pganalyze.com/blog/5mins-postgres-17-faster-vacuum-adaptive-radix-trees), 100 million rows, one index, 64 MB memory limit):*

| Version | Index vacuum passes | Memory used | Elapsed |
|---|---|---|---|
| PostgreSQL 16 | 9 | Full 64 MB each pass | about 773 s |
| PostgreSQL 17 | 1 | 13 MB early, 37 MB at the index phase | about 619 s |

With five large indexes instead of one, the PG 16 run would have read each of them nine times; the saving grows with the number of indexes.

### Pruning and HOT Between Vacuums

*Not every dead version waits for VACUUM. Ordinary queries can prune a page, and HOT updates avoid new index entries entirely, which is the cheapest garbage there is.*

- **HOT (heap-only tuple) updates** happen when the update "does not modify any columns referenced by the table's indexes" (BRIN, a summarizing index, excepted) and "there is sufficient free space on the page" ([HOT docs](https://www.postgresql.org/docs/19/storage-hot.html)). Then no new index entries are written.
- **Pruning** removes intermediate versions of a HOT chain "during normal operation, including `SELECT`s, instead of requiring periodic vacuum operations" ([HOT docs](https://www.postgresql.org/docs/19/storage-hot.html)).
- **Fillfactor** leaves room for HOT: `ALTER TABLE my_table SET (fillfactor = 70)`. Watch `n_tup_hot_upd` against `n_tup_upd` in `pg_stat_all_tables`.

This is why the same workload can bloat on one schema and not another: an extra index on a frequently updated column turns every update into a non-HOT update and a future index-vacuum job. Postgres-backed job queues are the classic case ([[Message Queues]]); see also [[Secondary Indexes]].

### Freezing: Normal, Eager, Aggressive, Failsafe

*Freezing is cheapest when a page is already in memory and already being written. The history of freezing is a search for that moment without wasting WAL on pages that will change again.*

| Mode | Trigger (defaults) | What it scans | What it freezes |
|---|---|---|---|
| **Normal** | Any vacuum | Pages not all-visible | Whole pages, once any XID on them is older than `vacuum_freeze_min_age` (50M), or when pruning already wrote a full-page image |
| **Eager** (PG 18+) | Part of a normal vacuum | Also some all-visible, not all-frozen pages | Those pages, if it can set them all-frozen |
| **Aggressive** | `relfrozenxid` age > `vacuum_freeze_table_age` (150M) | Every page not all-frozen | "all eligible unfrozen XID and MXID values" |
| **Anti-wraparound autovacuum** | Age > `autovacuum_freeze_max_age` (200M) | As aggressive | Runs even if autovacuum is off; not cancelled by lock conflicts |
| **Failsafe** | Age > `vacuum_failsafe_age` (1.6B) | As aggressive | Drops cost delay, skips index vacuuming, stops using a ring buffer |

(Sources: [routine vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html), [config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html), [progress docs](https://www.postgresql.org/docs/19/progress-reporting.html) for `started_by = autovacuum_wraparound` not being "interrupted due to lock conflicts".) The effective values are clamped: `vacuum_freeze_table_age` to 95% of `autovacuum_freeze_max_age`, `vacuum_freeze_min_age` to half of it, and `vacuum_failsafe_age` to at least 105% of it ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)). The full warning ladder (100 million left, then 3 million left) is in [[MVCC and Version Garbage Collection#PostgreSQL: The xmin Horizon and Wraparound|MVCC and Version Garbage Collection]].

**Page-level freezing (PG 16).** Peter Geoghegan's change made XIDs on a page "trigger freezing of whole pages, rather than independently triggering freezing of each individual tuple header field", because "the overall amount of WAL written is the single most important freezing related cost". It also freezes a page whenever pruning already generated a full-page image (FPI): "We'll have already written a large amount of WAL just to do that much", but only "where it will directly lead to marking the page all-frozen" ([commit, Dec 2022](https://www.postgresql.org/message-id/E1pAZdz-000qdG-RL%40gemulon.postgresql.org)). Why FPIs are expensive is in [[Write-Ahead Logging]].

**Eager scanning (PG 18).** The problem, in Melanie Plageman's commit: relations "build up a large backlog of pages that are set all-visible but not all-frozen", and when an aggressive vacuum comes "all of these pages must be scanned", often after they've been "evicted from shared buffers and even from the kernel buffer cache" ([commit, Feb 11, 2025](https://www.postgresql.org/message-id/E1thvPs-006b6z-5H@gemulon.postgresql.org)). The fix scans some of those pages during normal vacuums:

- **Success cap:** at most 20% of the all-visible-but-not-all-frozen pages are frozen eagerly per vacuum, which "spreads the overhead across several normal vacuums" and limits waste on pages modified again soon ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)).
- **Failure cap:** `vacuum_max_eager_freeze_failure_rate` (default 0.03, also a per-table option); "If too many eager scans fail in a row, eager scanning is temporarily suspended until a later portion of the relation" ([commit](https://www.postgresql.org/message-id/E1thvPs-006b6z-5H@gemulon.postgresql.org)). Per Plageman's PGConf.EU 2025 talk, the check runs per 4,096-block (32 MB) region ([slides](https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf)).

$$
\text{eager freezes per vacuum} \le 0.2 \times N_{\text{AV}\setminus\text{AF}}
$$

*In plain English:* each normal vacuum may freeze up to a fifth of the all-visible-but-unfrozen backlog, so a stable backlog shrinks over about five normal vacuums instead of all landing on one aggressive one.

*Worked example (illustrative numbers):* a 100 GiB table has $100 \times 2^{30} / 8192 = 13{,}107{,}200$ pages; 60% of them, 7,864,320 pages, are all-visible but not all-frozen. One normal vacuum can freeze up to 1,572,864 of them (12 GiB of reads if they're cold). If the rest stays untouched, the backlog after successive vacuums is 6.29M, 5.03M, 4.03M, 3.22M pages (each run takes 20% of what's left), so the aggressive vacuum that eventually runs inherits roughly 40% of the original debt rather than all of it. In a 4,096-block region full of recently updated pages that keep failing to freeze, about $0.03 \times 4096 \approx 123$ failures move eager scanning on to the next region.

Plageman's team first tried a model of page "quiescence" (how likely a page is to stay unmodified long enough to be worth freezing). It worked, especially for insert-only tables, but was "highly complex" and broke across failover and crashes, so the simpler capped scan shipped ([slides](https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf)).

**Failsafe (PG 14+).** Past 1.6 billion, "any cost-based delay that is in effect will no longer be applied, further non-essential maintenance tasks (such as index vacuuming) are bypassed, and any Buffer Access Strategy in use will be disabled" ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)). A running vacuum can switch into failsafe mid-way; PG 19's progress view shows it as `mode = failsafe` ([progress docs](https://www.postgresql.org/docs/19/progress-reporting.html)).

### Autovacuum: When, Which Table, How Fast

*Three separate decisions: whether a table needs work (thresholds), which eligible table goes first (scoring, new in 19), and how hard each worker may hit the disks (cost-based delay).*

A launcher wakes each database at least every `autovacuum_naptime` (1 min) and starts up to `autovacuum_max_workers` (3) workers; since 18, `autovacuum_worker_slots` (16) lets that number change without a restart ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html); [18 notes](https://www.postgresql.org/docs/release/18.0/)). The launcher "prioritizes databases at risk of transaction ID or multixact ID wraparound, else it chooses the database processed least recently" ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)).

**Whether.** From the PostgreSQL 19 docs ([routine vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html)):

$$
\text{vacuum if } \; n_{\text{dead}} > \min\big(T_{\max},\; T_{\text{base}} + s \cdot \text{reltuples}\big)
$$

$$
\text{vacuum if } \; n_{\text{ins}} > T_{\text{ins}} + s_{\text{ins}} \cdot \text{reltuples} \cdot \Big(1 - \frac{\text{relallfrozen}}{\text{relpages}}\Big)
$$

with defaults $T_{\max} = 100{,}000{,}000$, $T_{\text{base}} = 50$, $s = 0.2$, $T_{\text{ins}} = 1000$, $s_{\text{ins}} = 0.2$; any table older than `autovacuum_freeze_max_age` is always vacuumed ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)).

*In plain English:* vacuum after a fifth of the table is dead (capped at 100 million rows), and vacuum an append-mostly table after it grows by a fifth of its *unfrozen* part, so a mostly frozen table gets vacuumed (and its new pages frozen) sooner.

*Worked example:* a 10-million-row event table, 90% of whose pages are all-frozen, gets only inserts. Insert trigger: $1000 + 0.2 \times 10^7 \times 0.1 = 201{,}000$ inserts. Without the unfrozen factor it would wait for $1000 + 0.2 \times 10^7 = 2{,}001{,}000$, ten times longer, and each of those vacuums would find a much larger pile of new pages to set all-visible and freeze.

**Which first (PG 19).** Before 19, workers went through eligible tables roughly in `pg_class` order, so "a table one transaction away from triggering a wraparound shutdown got the same treatment as a table that crossed a statistical update threshold" ([Thomas, pgEdge, Jul 2026](https://pgedge.com/blog/looking-forward-to-postgres-19-autovacuum-tweaks)). Now each table's score is "the maximum value of several component scores" ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)):

| Component | Measures | Compared with | Weight setting (default 1.0) |
|---|---|---|---|
| Transaction ID | Age of `relfrozenxid` | `autovacuum_freeze_max_age`; "increases greatly" past `vacuum_failsafe_age` | `autovacuum_freeze_score_weight` |
| Multixact ID | Age of `relminmxid` | `autovacuum_multixact_freeze_max_age`; also jumps past ~2B members | `autovacuum_multixact_freeze_score_weight` |
| Vacuum | Updated or deleted tuples | Vacuum threshold | `autovacuum_vacuum_score_weight` |
| Vacuum insert | Inserted tuples | Insert threshold | `autovacuum_vacuum_insert_score_weight` |
| Analyze | Changed tuples | Analyze threshold | `autovacuum_analyze_score_weight` |

Weights multiply their component; for the two age components, a weight above 1.0 also divides the age at which aggressive scaling begins. Setting all five to 0.0 restores pre-19 catalog order ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)). `pg_stat_autovacuum_scores` shows `score`, the five component scores, and `do_vacuum`, `do_analyze`, `for_wraparound` per table ([pgEdge](https://pgedge.com/blog/looking-forward-to-postgres-19-autovacuum-tweaks)).

*Worked example ([pgEdge](https://pgedge.com/blog/looking-forward-to-postgres-19-autovacuum-tweaks)):* a churning queue table showed a vacuum score of 2800 with 140,000 dead tuples; doubling `autovacuum_vacuum_score_weight` doubled it to 5600. An analyze-heavy table in the same example scored 6800 from 340,000 changed tuples, so it still went first. The component scores behave as ratios of "how far past its trigger threshold the table has drifted"; the docs don't publish the exact formulas.

**How fast.** Cost-based delay charges each page: 1 for a buffer hit, 2 for a read, 20 for dirtying a clean page; once the running total reaches `vacuum_cost_limit` (200), the worker sleeps `autovacuum_vacuum_cost_delay` (2 ms) ([config](https://www.postgresql.org/docs/19/runtime-config-vacuum.html)). The limit is "balanced" across running workers, "so that the total I/O impact on the system is the same regardless of the number of workers" ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)).

*Worked example (upper bounds, ignoring the time the work itself takes):* one 2 ms sleep per 200 cost units means at most 500 budget refills a second, 100,000 units/s. All-hits: 100,000 pages/s (about 780 MiB/s scanned). All-misses: 50,000 pages/s (about 390 MiB/s read). Pages that each get dirtied (miss + dirty = 22): about 4,500 pages/s, roughly 36 MiB/s of pages written. Three workers share that same budget, so adding workers alone doesn't make autovacuum faster; raising the cost limit does. Since 19, parallel vacuum workers share the leader's cost limit too, so some parallel vacuums run slower than before ([19 notes](https://www.postgresql.org/docs/19/release-19.html)). Manual `VACUUM` has `vacuum_cost_delay = 0`, no throttling, by default.

### Rewriting Instead of Vacuuming: REPACK

*Plain VACUUM makes space reusable but doesn't give it back. To shrink a bloated table you rewrite it; PostgreSQL 19 finally made that possible without a long outage.*

- **`REPACK`** "reclaims space from dead tuples by rewriting the table into a new file" and, with `USING INDEX`, reorders rows like `CLUSTER`. It "replaces `VACUUM FULL` and `CLUSTER`", which remain as compatibility commands ([REPACK docs](https://www.postgresql.org/docs/19/sql-repack.html); [19 notes](https://www.postgresql.org/docs/19/release-19.html)).
- **Plain `REPACK`** holds `ACCESS EXCLUSIVE` for the whole rewrite and needs free disk "at least equal to the sum of the table size and the index sizes".
- **`REPACK (CONCURRENTLY)`** runs mostly under `SHARE UPDATE EXCLUSIVE`; changes made meanwhile "are captured using logical decoding and applied before the `ACCESS EXCLUSIVE` lock is requested", and the exclusive lock is held only to swap files. It needs a free slot under `max_repack_replication_slots`, a primary key or index-based replica identity, a non-partitioned, logged heap table, and it fails if "more than about 104 million rows are concurrently updated or deleted" during the run ([REPACK docs](https://www.postgresql.org/docs/19/sql-repack.html)).

```mermaid
sequenceDiagram
    participant R as REPACK (CONCURRENTLY)
    participant T as Old table
    participant S as Logical decoding slot
    participant N as New table files
    R->>S: create slot, wait for XID-holding transactions
    R->>T: copy live rows (SHARE UPDATE EXCLUSIVE)
    T-->>S: concurrent inserts, updates, deletes decoded
    R->>N: write new heap, build indexes
    R->>S: catch-up: apply decoded changes to N
    R->>T: take ACCESS EXCLUSIVE briefly
    R->>N: final catch-up, swap relation files
```

The docs still recommend plain `VACUUM`, not `REPACK`, against wraparound: a rewrite is slower "and can fail late" ([REPACK docs](https://www.postgresql.org/docs/19/sql-repack.html)). This is the same decode-and-catch-up pattern that external tools and [[Logical Replication and Online Migrations]] use; [[Online Schema Change]] covers the wider family.

### What a Wraparound Emergency Looks Like

*Two public outages show the same shape: a hot table, a freezing job that couldn't finish, and recovery measured in hours or days.*

**Mandrill, February 2019** ([Mailchimp](https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/)):

| Time (UTC) | Event |
|---|---|
| Nov 2018 | Engineers note XIDs reaching about half the limit at peak; a monitoring ticket goes to the backlog |
| Feb 4, 05:35 | Shard4, hotter than the others because of the hash distribution, hits the limit; "the database went into safety shutdown mode" |
| 12:56 | Wraparound identified (first error was buried in unrelated alerts) |
| 14:16 | Vacuum starts; full VACUUM estimated at up to 40 days |
| Feb 5, 19:12 | Terabyte-scale Search and Url tables truncated to drop their XIDs; vacuum finishes about an hour later |
| 22:09 | Main issue resolved, about 40.5 hours after it began |

**Joyent Manta, July 27, 2015** ([Joyent](https://console.tritondatacenter.com/blog/manta-postmortem-7-27-2015)): an anti-wraparound autovacuum ran for hours holding a shared lock; a routine `DROP TRIGGER` queued for an exclusive lock behind it, and every new query queued behind *that*. About 22% of requests failed (peak about 27%) for roughly 10 hours. The service came back when they raised the wraparound threshold so the autovacuum wouldn't start; they never found out why the first completed autovacuum didn't clear the condition.

**The docs' recovery order** ([docs](https://www.postgresql.org/docs/19/routine-vacuuming.html)): resolve old prepared transactions, end long-running transactions, drop stale replication slots, then run plain `VACUUM` in the affected database. Don't use `VACUUM FULL` or `VACUUM FREEZE` here, and "it is not necessary or desirable to stop the postmaster or enter single user-mode".

**What to watch:** `age(datfrozenxid)` per database and `age(relfrozenxid)` per table; `pg_get_multixact_stats()` for members; `pg_stat_progress_vacuum.mode` and `started_by`; `pg_stat_autovacuum_scores` (19); and the xmin-horizon holders from [[MVCC and Version Garbage Collection]]. GitLab's on-call runbook for its XID-wraparound saturation metric puts the same steps in order: terminate very old transactions (including on replicas with `hot_standby_feedback`), run unthrottled manual `VACUUM` on the tables with the oldest `relfrozenxid`, then add autovacuum capacity while watching disk I/O ([runbook](https://runbooks.gitlab-static.net/patroni/pg_xid_wraparound_alert/index.html)).

## ***Where It Is Now***
---
*As of December 11, 2026: PostgreSQL 19 has shipped the biggest vacuum release in years, freezing work is moving toward "freeze when you're already touching the page", and the real fix for wraparound (64-bit XIDs) is still years out in core while table engines route around it.*

- **PostgreSQL 19 (released Nov 19, 2026)** ([release notes](https://www.postgresql.org/docs/19/release-19.html)):
  - Autovacuum **scoring** with five weights and `pg_stat_autovacuum_scores` (Nathan Bossart, Sami Imseih).
  - **Parallel autovacuum** of indexes: `autovacuum_max_parallel_workers` (default 0, off) and a per-table `autovacuum_parallel_workers` (Daniil Davydov).
  - **`REPACK`** and **`REPACK (CONCURRENTLY)`**, with `pg_stat_progress_repack`.
  - **Query scans set all-visible** in the VM, previously only vacuum and `COPY ... FREEZE` could (Melanie Plageman).
  - `pg_stat_progress_vacuum` gains `started_by` and `mode`; `log_autovacuum_min_duration` now covers only vacuum, with a new `log_autoanalyze_min_duration`.
  - Wraparound **warnings at 100 million** (was 40 million); **64-bit multixact members**; `pg_get_multixact_stats()`.
  - Parallel vacuum workers share one cost limit (a behaviour change).
- **PostgreSQL 18 (Sep 25, 2025)** brought eager scanning, the 100-million dead-tuple cap, runtime-adjustable workers, `relallfrozen`, `vacuum_truncate` as a server setting, and cost-delay time reporting (`track_cost_delay_timing`) ([18 notes](https://www.postgresql.org/docs/release/18.0/)).
- **Next for freezing.** Plageman's 2025 talk names freezing on access (when a `SELECT` already sets hints and the VM) and freezing on flush (in the checkpointer or background writer) as future work ([slides](https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf)). The first half, query scans setting all-visible, is in 19.
- **64-bit XIDs.** Christophe Pettus (May 2026): "Do not expect 64-bit XIDs in PostgreSQL 20." Widening `xmin`/`xmax` adds eight bytes per tuple and breaks `pg_upgrade --link` and byte-identical physical replication; the likely path is an epoch that supplies the high bits while storage stays 32-bit, landing piecemeal. Anti-wraparound vacuum "doesn't go away; its character just changes" ([The Build](https://thebuild.com/blog/eight-bytes-is-the-easy-part/)).
- **Engines that avoid vacuum.** OrioleDB, a table access method with an undo log and index-organized tables, has 64-bit transaction IDs for its own tables, so they don't wrap; system catalogs and heap tables still do. Supabase put it in public beta on every plan on Oct 28, 2026 (OrioleDB beta19 on Postgres 17.11), explicitly "not ready for production", without PITR, and without `CLUSTER` or `VACUUM FULL` ([Supabase](https://supabase.com/blog/orioledb-public-beta)).
- **Recent fix worth knowing:** PostgreSQL 18.7 (Nov 12, 2026) fixed stale visibility-map bits after `VACUUM` truncation (see [[Backup and Point-in-Time Recovery]]).

## ***Trade-offs & Open Problems***
---
*Every vacuum knob trades foreground I/O now against a bigger, burstier bill later. The hard problems are predicting which pages are worth freezing and getting rid of the 32-bit clock entirely.*

| Choice | You get | You pay |
|---|---|---|
| Freeze early (low `vacuum_freeze_min_age`, eager scanning) | Small, steady aggressive vacuums | WAL and full-page images for pages that may change again |
| Freeze late | Less wasted freezing | Large aggressive vacuums over cold pages, often from disk |
| Low cost limit / long delay | Vacuum barely touches foreground latency | Vacuum can fall behind on a hot table, then the failsafe removes the throttle anyway |
| High `maintenance_work_mem` | Fewer index passes | Memory per worker (now actually used past 1 GB since 17) |
| Lower fillfactor | More HOT updates, less index bloat | Larger table on disk |
| Many indexes | Faster reads | Fewer HOT updates; every index read on each index pass |
| `REPACK (CONCURRENTLY)` | Reclaim bloat without downtime | Double the disk, a replication slot, a primary key, a 104M-change ceiling |
| Undo-based engine (OrioleDB) | No dead tuples in the table, no wraparound for its tables | Beta, missing features, a different storage engine to trust |

**Open problems:**

- **Which pages to freeze.** The quiescence model worked but was too complex to ship; eager scanning is a capped heuristic. Freezing on access and on flush are proposed, not built ([slides](https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf)).
- **Scoring transparency.** PostgreSQL 19 exposes the scores but not the formulas in its docs; tuning weights is empirical until practitioners publish more.
- **The horizon problem is outside vacuum.** No vacuum setting helps while a forgotten transaction, prepared transaction or replication slot pins the xmin horizon ([[MVCC and Version Garbage Collection]], [[Change Data Capture]]).
- **64-bit XIDs.** The epoch design keeps wraparound logic in visibility checks and freezing; how it handles upgrades and physical replicas is unsettled ([Pettus](https://thebuild.com/blog/eight-bytes-is-the-easy-part/)).
- **Bloat at fleet scale.** Managed and serverless Postgres often pause or cancel autovacuum to save compute (Aurora cancels it at pause; see [[Serverless Databases]]), which shifts freezing debt to the next wake-up.

## ***Resources***
---
*Start with the Routine Vacuuming chapter, then Plageman's talk for why freezing is hard, then the outage write-ups for what failure looks like.*

**Official docs (PostgreSQL 19)**
- [Routine Vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html): freezing, multixacts, autovacuum thresholds and prioritization, wraparound recovery.
- [Vacuuming settings](https://www.postgresql.org/docs/19/runtime-config-vacuum.html): every default used in this note.
- [Progress reporting](https://www.postgresql.org/docs/19/progress-reporting.html): vacuum phases, `mode`, `started_by`.
- [Heap-only tuples](https://www.postgresql.org/docs/19/storage-hot.html) and [visibility map](https://www.postgresql.org/docs/19/storage-vm.html).
- [REPACK](https://www.postgresql.org/docs/19/sql-repack.html).
- Release notes: [19](https://www.postgresql.org/docs/19/release-19.html), [18](https://www.postgresql.org/docs/release/18.0/), [17](https://www.postgresql.org/docs/release/17.0/), [16](https://www.postgresql.org/docs/release/16.0/), [14](https://www.postgresql.org/docs/release/14.0/), [13](https://www.postgresql.org/docs/release/13.0/), [9.6](https://www.postgresql.org/docs/release/9.6.0/), [8.1](https://www.postgresql.org/docs/release/8.1.0/).

**Commits and talks**
- [Add page-level freezing to VACUUM](https://www.postgresql.org/message-id/E1pAZdz-000qdG-RL%40gemulon.postgresql.org): Peter Geoghegan, Dec 2022.
- [Eagerly scan all-visible pages to amortize aggressive vacuum](https://www.postgresql.org/message-id/E1thvPs-006b6z-5H@gemulon.postgresql.org): Melanie Plageman, Feb 2025.
- [Improved Freezing in Vacuum](https://www.postgresql.eu/events/pgconfeu2025/sessions/session/6952/slides/802/EU_melanie_slides.pdf): Melanie Plageman, PGConf.EU 2025 slides.

**Practitioner write-ups**
- [Faster VACUUM with Adaptive Radix Trees](https://pganalyze.com/blog/5mins-postgres-17-faster-vacuum-adaptive-radix-trees): Lukas Fittl, pganalyze, Apr 2024.
- [Looking forward to Postgres 19 autovacuum tweaks](https://pgedge.com/blog/looking-forward-to-postgres-19-autovacuum-tweaks): Shaun Thomas, pgEdge, Jul 2026.
- [Eight Bytes Is the Easy Part](https://thebuild.com/blog/eight-bytes-is-the-easy-part/): Christophe Pettus, May 2026 (64-bit XIDs).
- [OrioleDB public beta](https://supabase.com/blog/orioledb-public-beta): Supabase, Oct 2026.

**Incidents**
- [What we learned from the recent Mandrill outage](https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/): Mailchimp, Feb 2019.
- [Manta postmortem 7/27/2015](https://console.tritondatacenter.com/blog/manta-postmortem-7-27-2015): Joyent, Aug 2015.
- [pg_xid_wraparound alert runbook](https://runbooks.gitlab-static.net/patroni/pg_xid_wraparound_alert/index.html): GitLab.

## ***Related Notes***
---
*Notes that explain the horizon vacuum depends on, the WAL it writes, and the systems that make or suffer from dead tuples.*

- [[MVCC and Version Garbage Collection]] — The cross-database view: version storage layouts, the xmin horizon and its holders, the wraparound ladder, and how distributed databases bound history.
- [[Write-Ahead Logging]] — Full-page images, the WAL cost that page-level freezing tries to reuse.
- [[Secondary Indexes]] — Why each index makes non-HOT updates and index-vacuum passes more expensive.
- [[Message Queues]] — Postgres-backed queues, the classic dead-tuple factory.
- [[Change Data Capture]] — Replication slots that pin the horizon and block cleanup.
- [[Logical Replication and Online Migrations]] — The decode-and-catch-up pattern `REPACK (CONCURRENTLY)` uses.
- [[Online Schema Change]] — Rewriting tables without long locks, including `REPACK`.
- [[Sharded Postgres]] — Vacuum time and wraparound risk as reasons to shard.
- [[Serverless Databases]] — Paused instances and cancelled autovacuum.
- [[Backup and Point-in-Time Recovery]] — Where the 18.7 fix for stale visibility-map bits after `VACUUM` truncation is recorded.
- [[Buffered vs Direct IO in Databases]] — How vacuum's reads and writes reach the disk, and PostgreSQL's async I/O work.
- [[HTAP and Workload Isolation]] — Long analytic snapshots as horizon holders on a primary.
