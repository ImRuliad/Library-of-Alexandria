---
tags:
  - distributed-systems
  - derived-data
  - drift-detection
  - verification
  - materialized-views
  - secondary-indexes
  - data-migration
status: draft
sources:
  - https://docs.percona.com/percona-toolkit/pt-table-checksum.html
  - https://vitess.io/docs/reference/vreplication/vdiff/
  - https://vitess.io/blog/2022-11-22-vdiff-v2
  - https://reladiff.readthedocs.io/en/latest/technical-explanation.html
  - https://data-diff.readthedocs.io/en/latest/technical-explanation.html
  - https://shopify.github.io/ghostferry/main/verifiers.html
  - https://phoenix.apache.org/secondary_indexing.html
  - https://issues.apache.org/jira/browse/PHOENIX-5658
  - https://phoenix.apache.org/docs/features/phoenix-sync-table
  - https://release-catalog.apache.org/phoenix/5.3.1/index.html
  - https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html
  - https://github.com/datastax/cassandra-data-migrator
  - https://apache.googlesource.com/cassandra-diff
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html
  - https://www.mail-archive.com/dev@cassandra.apache.org/msg25888.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html
  - https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html
  - https://www.mail-archive.com/commits@cassandra.apache.org/msg326592.html
  - https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/
  - https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache
  - https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/
  - https://stripe.com/se/blog/online-migrations
  - https://dspace.mit.edu/handle/1721.1/149987
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Missing Rows and Orphans|Missing Rows and Orphans]]
    - [[#Comparing a Moving Target|Comparing a Moving Target]]
    - [[#Hashing Instead of Shipping Rows|Hashing Instead of Shipping Rows]]
    - [[#Comparing Across Key Orders|Comparing Across Key Orders]]
    - [[#How Many Samples Are Enough|How Many Samples Are Enough]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Replicated Chunk Checksums|Replicated Chunk Checksums]]
    - [[#Snapshot-Aligned Merge Diff|Snapshot-Aligned Merge Diff]]
    - [[#Bisection Across Systems|Bisection Across Systems]]
    - [[#Verify While You Copy|Verify While You Copy]]
    - [[#Two-Way Scrutiny for Indexes and Views|Two-Way Scrutiny for Indexes and Views]]
    - [[#Event-Driven Sampling With a Delay|Event-Driven Sampling With a Delay]]
    - [[#Shadow Reads|Shadow Reads]]
    - [[#Choosing a Detector|Choosing a Detector]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every cache, index, view, search index or migrated copy is a function of some source data, and every one of them can silently stop matching it. Drift detection is the job of noticing that, cheaply and without false alarms, before a reader does.*

- **It is not ordinary repair.** [[Anti-Entropy and Repair]] compares replicas of the *same* data in the *same* key order, so a Merkle tree over token ranges works. A derived copy is usually keyed, shaped or even stored differently from its source, so the comparison is a transform plus a join, not a range-by-range hash match ([[Materialized Views and Derived Data]], [[Secondary Indexes]]).
- **Drift runs both ways.** A copy can be *missing* something the source has, or hold an *orphan* the source no longer supports. Tools that only scan the source side find the first kind and miss the second ([Cassandra dev list, May 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html)).
- **Seven families of detector** cover most practice: replicated chunk checksums (pt-table-checksum), snapshot-aligned merge diffs (Vitess VDiff), bisection checksums across systems (data-diff, reladiff), verify-while-copy (Shopify Ghostferry), two-way scrutiny jobs (Phoenix, Spark tools), event-driven sampling with a delayed recheck (Meta Polaris, Uber Cache Inspector, AWS DMS) and shadow reads (GitHub Scientist at Stripe, Uber Compare Cache).
- **The hard parts** are comparing a moving target without false alarms, finding orphans without scanning the whole copy, and comparing two datasets partitioned by different keys without a cluster-wide shuffle.
- **Where it is now (Dec 2026):** migration and replication tools ship detection as a standard step (VDiff in Vitess 24, DMS validation-only and resync, Phoenix 5.3.1's PhoenixSyncTable from May 2026). Inside databases that maintain views asynchronously, built-in drift detection is still missing: Cassandra split view repair out of CEP-48 in 2025 and pointed users at external Spark tools.

## ***The Problem***
---
*Derived data is written by a separate path from its source, and separate paths fail separately. The question is not whether a copy will drift but whether anyone will notice.*

Take one table and four things built from it: a cache in front of it, a global index on `email`, a search index fed by [[Change Data Capture]], and a copy being built on new shards during a migration. Each is updated by a second write that happens after the first: an invalidation, an index write on another partition, a Kafka event, a replication stream. If the second write is lost, reordered or applied twice, the copy is wrong, and nothing on the normal read or write path will tell you.

The ways this happens are familiar from other notes:

- **Lost or reordered asynchronous updates.** A view update shipped after the base write acknowledges can vanish with a failed node, which is the core reason Cassandra's materialized views have been experimental since 2017 ([[Materialized Views and Derived Data#The Cassandra Repair Debate|The Cassandra Repair Debate]]).
- **Races between fills and invalidations.** Meta's Polaris caught a cache holding "metadata=0 @version 4" while the database held "metadata=1 @version 4" after an error-handling path did nothing ([[Caching and Invalidation]]; [Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).
- **Bugs in the transform.** The function that turns a source row into a copy row (an index key, a denormalized document, a schema change backfill) can simply be wrong for some inputs ([[Online Schema Change]]).
- **Writers you forgot about.** Something other than the sync process writes to the copy. Shopify's Ghostferry has a verifier whose only job is to catch that ([Ghostferry docs](https://shopify.github.io/ghostferry/main/verifiers.html)).
- **Hardware.** Bits flip on disk and in memory, which is a separate problem with its own tools ([[Silent Data Corruption]], [[End-to-End Data Integrity]]).

Detecting drift is different from preventing it. Prevention means transactions, ordered writes or idempotent replay. Detection is the backstop for when prevention was skipped for speed, or was assumed and turned out wrong. It is also what turns "we think the copy is right" into a number someone can put on a dashboard, as Meta did with ten nines of cache consistency.

## ***Foundations***
---
*Five ideas do most of the work: define drift as a set difference in both directions, compare at one logical moment, compare hashes instead of rows, use order-independent hashes when key orders differ, and know how many samples it takes to see rare drift.*

### Missing Rows and Orphans

Write the copy as $V$ and its definition as a function $f$ of the source $S$. At a logical time $t$ the copy is correct when $V_t = f(S_t)$. Drift is everything in the symmetric difference, which splits into two kinds:

$$
\text{Missing}_t = f(S_t) \setminus V_t \qquad \text{Orphans}_t = V_t \setminus f(S_t)
$$

*In plain English:* missing rows are things the copy should have and doesn't; orphans are things the copy has that nothing in the source justifies. A stale value counts as both: the right version is missing and the wrong version is an orphan.

*Worked example.* Source table `users` holds `{1: alice@x, 2: bob@x}`. A view keyed by email should be $f(S) = \{(\text{alice@x}, 1), (\text{bob@x}, 2)\}$. User 2 changed their email from `carol@x` to `bob@x`, and both the view's delete of `(carol@x, 2)` and its insert of `(bob@x, 2)` were lost. So $V = \{(\text{alice@x}, 1), (\text{carol@x}, 2)\}$, and:

- Missing $= \{(\text{bob@x}, 2)\}$. A scan of `users` that looks up each row in the view finds this.
- Orphans $= \{(\text{carol@x}, 2)\}$. Only a scan of the *view* that checks each entry against `users` finds this.

Most migration validators read the source and look up the target, so they find the first kind. DataStax's Cassandra Data Migrator says outright that its validation "will never delete records from target" and "only adds or updates data on target" ([CDM README](https://github.com/datastax/cassandra-data-migrator)): it can fill in missing rows but cannot clear orphans. Phoenix's IndexScrutinyTool, by contrast, launches two jobs by default, one with the data table as the source and one with the index as the source ([Phoenix docs](https://phoenix.apache.org/secondary_indexing.html)), which is what finding both kinds takes.

### Comparing a Moving Target

Source and copy both change while you compare them, and the copy is behind by design. A naive diff of a live system reports every in-flight write as drift. There are three ways out:

1. **Freeze both sides at the same logical point.** Read a consistent snapshot of the source at some log position, let the copy catch up to exactly that position, snapshot it too, then compare. Vitess VDiff does this with MySQL GTIDs (see [[#Snapshot-Aligned Merge Diff|below]]); CEP-48's proposed view repair started with "Take a snapshot to 'freeze' the current state of both the base table and its MV" ([Liu, May 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html)). This needs [[MVCC and Version Garbage Collection|snapshots]] and a shared position, which a single database has and two unrelated systems usually don't.
2. **Recheck after a delay.** Treat a mismatch as a suspect, wait longer than the normal lag, and look again. Polaris reports only mismatches that last past a window such as one, five or ten minutes ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)); AWS DMS "delays re-validation for each changed row based on average source and target latency" ([AWS DMS docs](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)).
3. **Accept some noise and filter it.** Phoenix warns that rows updated during a scrutiny run can show up as false positives ([Phoenix docs](https://phoenix.apache.org/secondary_indexing.html)); DMS marks rows that keep changing as suspended rather than failed.

The delay approach has one honest limit: a row that changes faster than the recheck window can never be validated. DMS says so directly: "If one or more rows are being continuously modified during validation, then AWS DMS can't validate those rows."

### Hashing Instead of Shipping Rows

Moving every row from both sides to a comparer costs as much network as copying the data again. Instead each side computes a small digest per chunk, the digests are compared, and rows are only moved for chunks that disagree. This is the same idea as Merkle-tree repair ([[Anti-Entropy and Repair#Merkle Trees|Merkle Trees]]), usually without a stored tree:

- **Chunk checksums.** pt-table-checksum computes a row count and a `CRC32` per chunk of rows ([Percona docs](https://docs.percona.com/percona-toolkit/pt-table-checksum.html)).
- **Recursive bisection.** reladiff splits a key range into segments, asks each database for `count(*)` and a checksum per segment, and splits only the segments that disagree ([reladiff docs](https://reladiff.readthedocs.io/en/latest/technical-explanation.html)).
- **Per-row fingerprints.** Ghostferry appends an MD5 of each row to the `SELECT` it already runs while copying, so verification adds little extra reading ([Ghostferry docs](https://shopify.github.io/ghostferry/main/verifiers.html)).

Two cautions. Fast checksums collide: Percona notes `CRC32` is "not a cryptographic algorithm" and "prone to have collisions", and offers MD5, SHA1 or a UDF instead. And a digest has to be computed the same way on both sides, which breaks quietly when collations, float formatting or time zones differ; Vitess warns VDiff results may be inaccurate when source and target use different collations ([VDiff docs](https://vitess.io/docs/reference/vreplication/vdiff/)).

### Comparing Across Key Orders

Range-by-range comparison only works when both sides are sorted by the same key. A view keyed by `email` holds the rows for one email range on one node, while the base rows that produce them are spread over every node by `user_id`. Jon Haddad put the problem as "comparing two massive unordered sets" and noted that "Merkle trees make sense when you're comparing tables with the same partition key" ([Cassandra dev list, May 2025](https://www.mail-archive.com/dev@cassandra.apache.org/msg25888.html)).

One way around it is to make the digest independent of order. An *incremental multiset hash* maps a set or multiset of any size to a fixed-length hash that depends only on which members are present, and can be updated "in time proportional to the change" ([Clarke et al., MIT-LCS-TR-899, 2003](https://dspace.mit.edu/handle/1721.1/149987)). The simplest construction, MSet-Add-Hash, adds member hashes modulo a large number:

$$
\mathcal{H}(M) = \sum_{x \in M} h(x) \bmod 2^{k}
$$

*In plain English:* the digest of a bag of rows is the sum of the rows' hashes, so it doesn't matter which node computed which part or in what order, and partial sums from many nodes add up to the digest of the whole.

*Worked example (toy 2-node cluster, toy hash values).* Base node A holds users 1 and 2; base node B holds users 3 and 4. The email view is split into two ranges, R1 on view node X and R2 on view node Y. Each base node computes the view row for each of its rows, finds which view range it falls in, and adds its hash to that range's bucket:

| View row | Falls in | $h$ | Computed by |
|---|---|---|---|
| `(alice@x, 1)` | R1 | 17 | A |
| `(bob@x, 2)` | R2 | 5 | A |
| `(carol@x, 3)` | R1 | 11 | B |
| `(dave@x, 4)` | R2 | 8 | B |

Expected digests: R1 = 17 + 11 = 28, R2 = 5 + 8 = 13. View node X actually holds `(alice@x, 1)`, `(carol@x, 3)` and an orphan `(zed@x, 9)` with $h = 6$, so it reports 34. Y reports 13. Only R1 disagrees, so only R1 needs a row-level comparison, and the base side knows which of its rows map into R1.

This is my illustration of the bucketing idea behind CEP-48's proposal to build comparable trees for "two sets ordered by different keys", not its exact design. It shows the cost Haddad objected to: every base node must read all its data to fill every view range's bucket, so splitting repair into 10 subranges does "10x the IO of a normal repair" if each subrange is a separate pass. Clarke et al. also note that the cheap XOR and Add constructions need a secret key to resist deliberate collisions; for catching accidental drift that matters less, but a wide hash is still needed so that unrelated rows don't cancel out.

### How Many Samples Are Enough

Full comparisons are expensive, so many detectors sample. If a fraction $p$ of rows have drifted and you check $n$ independently chosen rows, the chance of seeing at least one bad row is:

$$
P(\text{detect}) = 1 - (1-p)^{n} \approx 1 - e^{-np}
$$

*In plain English:* to have a good chance of catching drift you need roughly $1/p$ samples, and about $3/p$ for 95% confidence.

*Worked example.* With 1 bad row in 10,000 ($p = 10^{-4}$): 10,000 samples catch it about 63% of the time, 30,000 samples about 95% of the time. At Meta's measured rate for TAO (fewer than 1 in $10^{10}$ cache writes still inconsistent after five minutes), random sampling of stored rows would be hopeless. That is why Polaris samples *events* instead: it checks keys right after they were written, where the races happen ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)).

Sampling also inherits the direction problem. Sampling source rows estimates missing rows; estimating orphans means sampling from the copy.

## ***How We Got Here***
---
*Drift detection grew out of three separate places: MySQL replication checking, live data migrations, and large cache fleets. The tools converged on the same few ideas, and asynchronous views and indexes are where the problem is still open.*

```mermaid
timeline
    title Drift detection milestones
    2003 : Incremental multiset hash functions (Clarke et al., MIT)
    2017 : Stripe migrates subscriptions with Scientist experiments and offline checks
         : Cassandra marks materialized views experimental
    2019-2020 : Phoenix 4.15 and 5.1 rewrite global indexes to be strongly consistent
    2022 : Vitess VDiff v2 runs on target shards, resumable
         : Meta Polaris measures TAO cache consistency to ten nines
    2024 : Uber Compare Cache reports 99.99 percent cache consistency
    2025 : Uber Cache Inspector
         : Cassandra CEP-48 splits view repair out to a future CEP
    2026 : Phoenix 5.3.1 adds PhoenixSyncTable (May)
```

**Replication checking.** MySQL statement-based replication made it easy for a replica to drift from its source without an error, and Percona's pt-table-checksum is the long-standing check: run a checksum *statement* on the source and let replication re-run it on every replica against the replica's own data ([Percona docs](https://docs.percona.com/percona-toolkit/pt-table-checksum.html)). Its companion pt-table-sync fixes what it finds.

**Live migrations.** When companies moved data between schemas or shards without downtime, verification became part of the cut-over. Stripe's 2017 subscription migration used GitHub's Scientist to read from both old and new tables and "raise an error alerting our engineers to the inconsistency" when they disagreed, and ran offline jobs to confirm "there are no existing subscriptions missing from the Subscriptions table" ([Stripe, 2017](https://stripe.com/se/blog/online-migrations)). Vitess built VDiff into its VReplication workflows and rebuilt it in 2022 (v2) because a single coordinator diffing more than 1 TiB "could take a week to complete" ([Vitess blog, 2022](https://vitess.io/blog/2022-11-22-vdiff-v2)). Shopify's Ghostferry moved from verifying at cut-over to verifying inline during the copy ([Ghostferry docs](https://shopify.github.io/ghostferry/main/verifiers.html)). Cross-system diffing tools such as data-diff and reladiff took the bisection idea to pairs of different databases ([data-diff docs](https://data-diff.readthedocs.io/en/latest/technical-explanation.html), [reladiff docs](https://reladiff.readthedocs.io/en/latest/technical-explanation.html)).

**Cache fleets.** At Meta and Uber scale, caches are the largest derived datasets, and both companies built always-on detectors: Polaris (2022) and Uber's Compare Cache (2024) and Cache Inspector (2025) ([[Caching and Invalidation#Measuring Cache Consistency|Measuring Cache Consistency]]).

**Indexes and views.** Apache Phoenix shipped IndexScrutinyTool to compare data and index tables in both directions; when Phoenix 4.15 and 5.1 rewrote global indexes to be strongly consistent, PHOENIX-5658 added inline verification to IndexTool because the scrutiny tool "runs 5-10 times slower" ([PHOENIX-5658](https://issues.apache.org/jira/browse/PHOENIX-5658)). Cassandra's 2025 CEP-48 debate was, in large part, an argument about how to detect drift between a base table and its view, and ended with repair deferred ([Liu, Jul 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html)).

## ***How It Works***
---
*Each detector below answers the same three questions differently: how it lines up the two sides in time, what it compares (rows, digests or events), and which direction of drift it can see.*

### Replicated Chunk Checksums

*Best for physical replicas of the same table. Cheap and simple, but it rides on statement-based replication and only checks copies that replication reaches.*

pt-table-checksum "divides each table into chunks of rows, and checksums each chunk with a single REPLACE..SELECT query", sizing chunks so each query takes about 0.5 seconds by default and pausing when replicas lag ([Percona docs](https://docs.percona.com/percona-toolkit/pt-table-checksum.html)). It sets `binlog_format=STATEMENT`, so every replica re-executes the same query against its own rows and stores its own count and CRC in the same row of the `percona.checksums` table. After a table finishes, the tool waits for replicas to catch up and compares the stored values.

The time alignment comes for free: a replica runs the checksum at the same point in the replication stream as the source did. The limits come from the same place. "Checksums will not replicate past any replicas using row-based replication", the tool "cannot detect diffs on replicas that it cannot discover", and it assumes identical schemas. It checks copies of the same table, not derived structures.

### Snapshot-Aligned Merge Diff

*Best for a copy built by a replication workflow you control. It gives an exact row-by-row answer at one logical moment, at the cost of reading everything once.*

VDiff "does a row by row comparison of all tables associated with the workflow" and reports missing, extra and mismatched rows; Vitess recommends running it before `SwitchTraffic` and `complete` ([VDiff docs](https://vitess.io/docs/reference/vreplication/vdiff/)). The alignment works on MySQL GTID positions ([Vitess blog, 2022](https://vitess.io/blog/2022-11-22-vdiff-v2)):

```mermaid
sequenceDiagram
    participant T as Target shard primary
    participant W as VReplication workflow
    participant S as Source tablet
    T->>W: stop workflow (freeze target)
    T->>S: request snapshot
    S->>S: wait until at or past the target's position
    S->>S: lock table, read GTID_EXECUTED = P
    S->>S: START TRANSACTION WITH CONSISTENT SNAPSHOT, unlock
    T->>W: resume until position P, then stop
    T->>T: open consistent snapshot at P
    par stream both sides
        S-->>T: SELECT cols ORDER BY pk
    and
        T->>T: SELECT cols ORDER BY pk
    end
    T->>T: merge-compare, record missing / extra / mismatched
    T->>W: restart workflow
```

Both sides are read in primary-key order "for deterministic ordering and to avoid a filesort", so the comparison is a streaming merge with constant memory. Tables without a primary key or a non-null unique equivalent force a full scan and a filesort. Version 2 moved the work from one coordinator to the primary of each target shard, running "in parallel", made runs resumable from the last compared row, and restarts automatically after failovers and crashes. Progress estimates come from table statistics and "can be significantly off (up to 50-60+%)".

Because the target is a complete copy in the source's own key order (per shard), VDiff sees both directions: extra rows on the target are orphans.

### Bisection Across Systems

*Best for two different database systems holding tables with a shared key, when few rows differ. Cost scales with the number of differences rather than the table size.*

reladiff, like data-diff before it, reads `min` and `max` of the key on both sides, splits the range into `--bisection-factor` segments, and has each database compute `count(*)` and a checksum per segment. Matching segments are done. Mismatched segments are split again until a segment is smaller than `--bisection-threshold`, at which point the tool "will pull down every row in the segment and compare them in memory" ([reladiff docs](https://reladiff.readthedocs.io/en/latest/technical-explanation.html)).

```mermaid
flowchart TD
    A[Key range 1..1,000,000] --> B[10 segments of ~100k]
    B -->|9 checksums match| Z[done]
    B -->|segment 100k..200k differs| C[10 sub-segments of ~10k]
    C -->|below threshold| D[download ~10k rows from each side, compare in memory]
    D --> E["report differing (id, updated_at)"]
```

*Worked example (the docs' own numbers).* A 1M-row table with factor 10 needs 10 checksum queries per side at the first level. If only one row differs, one segment fails, it splits into 10 sub-segments of about 10K keys, and since those are under the threshold the tool downloads that one segment's rows. Total: about 20 aggregate queries per side and 10K rows moved, instead of 1M. The docs claim "performance within an order of magnitude of count(*) when there are few/no changes", and an index on the key (and `updated_at`) is "highly recommended".

The algorithm assumes both sides can be ranged by the same key and are mostly similar; many differences push it towards downloading everything. The docs don't discuss rows changing during the run, so time alignment is the user's problem, usually solved by diffing at a quiet point or filtering by `updated_at`.

### Verify While You Copy

*Best for migrations where cut-over downtime must be short. Moves verification work into the copy so that only recently changed rows are left to check at the end.*

Ghostferry offers several verifiers with different cost profiles ([Ghostferry docs](https://shopify.github.io/ghostferry/main/verifiers.html)):

| Verifier | How it detects drift | When the work happens | Cost grows with |
|---|---|---|---|
| ChecksumTableVerifier | `CHECKSUM TABLE` on each copied table | All at cut-over | Data size (cut-over downtime) |
| IterativeVerifier (deprecated) | Row hashes, mismatches queued for recheck | After copy, rest at cut-over | Changed rows |
| InlineVerifier | MD5 fingerprint added to each copy `SELECT`, target read back in the same transaction; binlog-changed rows rechecked every second | During copy, final pass at cut-over | Copy time with data size, cut-over with change rate |
| TargetVerifier | Reads the target's binlog; fails if a write lacks Ghostferry's annotation | Continuously | Needs `binlog_rows_query_log_events=ON` |

The InlineVerifier is the general pattern: verify each batch as it is written, put every key the change stream touches into a recheck set, and at cut-over check only that set. It can fall behind if it is "slower than the change rate of the DB". The TargetVerifier is a reminder that some drift has a cause you can detect directly: an unexpected writer on the copy. It does not compare contents and "does not protect against a writer that deliberately uses the same annotation".

### Two-Way Scrutiny for Indexes and Views

*Best for derived structures with a different key from the source. The only way to find orphans is to read the copy and check each entry back against the source, which costs random reads.*

The shape of the job is always the same: scan side A, compute what side B should hold, look it up in B; then do the reverse. Phoenix's IndexScrutinyTool runs two MapReduce jobs, data-table-as-source and index-as-source, and writes invalid rows to `PHOENIX_INDEX_SCRUTINY` with counters in `PHOENIX_INDEX_SCRUTINY_METADATA`; it doesn't support snapshot reads, so concurrent updates show up as false positives ([Phoenix docs](https://phoenix.apache.org/secondary_indexing.html)). Phoenix later added verification inline to IndexTool, the job that builds and rebuilds indexes, because moving rows between clients and servers made scrutiny "5-10 times slower" ([PHOENIX-5658](https://issues.apache.org/jira/browse/PHOENIX-5658)). Strongly consistent Phoenix indexes also repair on read: an index row still marked *unverified* is checked against the data table when someone reads it ([[Secondary Indexes#Ordered Writes Without Two-Phase Commit|Ordered Writes Without Two-Phase Commit]]).

Cassandra has no built-in version of this. In the CEP-48 discussion:

- Runtian Liu proposed snapshotting base and view, building Merkle trees on both, finding mismatched token ranges and rebuilding only those, at extra cost of O(n·d) tree building instead of O(n) and O(2·r²) trees instead of O(2·r) ([May 15 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html)).
- Jon Haddad answered that view ranges don't map to known base SSTables, so each subrange pass rereads all base data, and preferred local views as a first step ([May 14 2025](https://www.mail-archive.com/dev@cassandra.apache.org/msg25888.html)).
- Josh McKenzie pointed out the two directions of entropy, missing and orphaned view data ([May 15 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html)).

In July 2025 repair was removed from CEP-48, to be addressed by "a future CEP", with users told they may evaluate an external Spark-based repair tool or build their own ([Liu, Jul 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html)). The JIRA epic was retitled "Cassandra Materialized View Consistency, Reliability & Backfill Enhancement" in August 2025 ([CASSANDRA-20631](https://www.mail-archive.com/commits@cassandra.apache.org/msg326592.html)).

The Spark tools that exist today compare *same-key* datasets, not base against view. Apache's cassandra-diff compares two clusters (for example two restores of one snapshot, one upgraded) and reports matched, mismatched and only-in-source or only-in-target partitions, with a commit adding probabilistic partition sampling ([cassandra-diff](https://apache.googlesource.com/cassandra-diff)). DataStax's Cassandra Data Migrator runs `DiffData` over token ranges, logs missing and mismatched rows by primary key, and can autocorrect them, but never deletes, and reruns include "any token-ranges that had differences in the previous run" ([CDM README](https://github.com/datastax/cassandra-data-migrator)). Using either for a view means writing the transform yourself.

### Event-Driven Sampling With a Delay

*Best for always-on measurement of a copy that is updated from a change stream, such as a cache. It checks keys where drift is likely, right after writes, and waits out normal lag before calling anything drift.*

Polaris "pretends to be a cache server and receives cache invalidation events", then queries cache replicas as a client. A stale answer is requeued against the same host and reported only if it is still stale at a timescale such as one, five or ten minutes. A flag in the query says whether the cache has processed the invalidation, which separates lag from real inconsistency, and the expensive database check is delayed until a sample crosses the window ([Meta, 2022](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/)). Its output is a service-level number: "N nines of cache writes are consistent in M minutes". With it, Meta reported TAO's cache consistency going from six nines to ten nines at the five-minute timescale.

Uber's Cache Inspector runs a second change-stream consumer with a one-minute induced delay that compares the binlog value to the cached value and exports per-table mismatch rates and a staleness histogram ([Uber, 2025](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/)). AWS DMS applies the same idea to database migration: after a full-load comparison, a CDC task "compares the incremental changes ... as they occur" and delays each re-validation by the average source and target latency; a CDC validation-only task defaults `ValidationQueryCdcDelaySeconds` to 180 ([AWS DMS docs](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)).

Event-driven checks only look at keys that changed, so they miss drift in keys nobody writes (for example, a row whose invalidation was never generated at all). They complement a periodic full or sampled scan rather than replace it.

### Shadow Reads

*Best when the copy is about to take over reads. Compare what the old and new path return for real requests, and alert on any difference.*

GitHub's Scientist runs both code paths and alerts "if two expressions ever yield different results in production"; Stripe used it on both read and write paths during its 2017 migration and moved reads only once comparisons matched ([Stripe, 2017](https://stripe.com/se/blog/online-migrations)). Uber's Compare Cache shadowed cache reads against the database and reported the cache "99.99% consistent" after its invalidation pipeline went in ([Uber, 2024](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)).

Shadow reads weight the check by traffic, which is what users feel, and need no separate scan. They double read load on the path being tested, see only rows people read, and report lag as drift unless the comparison waits or checks versions.

### Choosing a Detector

| Detector | Time alignment | Finds missing | Finds orphans | Cost driver | Example |
|---|---|---|---|---|---|
| Replicated chunk checksums | Replication position | Yes | Yes (same table) | Full scan per replica | pt-table-checksum |
| Snapshot-aligned merge diff | Shared GTID snapshot | Yes | Yes | Full scan, both sides | Vitess VDiff |
| Bisection across systems | User's problem | Yes | Yes (shared key) | Number of differences | data-diff, reladiff |
| Verify while copying | Recheck set from change stream | Yes | Partly | Copy size plus change rate | Ghostferry InlineVerifier |
| Two-way scrutiny | Snapshot or none (false positives) | Yes | Yes, if the reverse job runs | Random lookups across keys | Phoenix scrutiny, CDM (one way) |
| Event-driven sampling | Delayed recheck | Yes, for changed keys | Stale values only | Change rate | Polaris, Cache Inspector, DMS CDC |
| Shadow reads | None, or version check | For rows read | For rows read | Read traffic | Scientist, Compare Cache |

A practical setup usually combines two: an exact diff at a few moments that matter (before cut-over, after a backfill) and a sampled or event-driven check that runs all the time.

## ***Where It Is Now***
---
*As of December 2026: detection is a routine, documented step in migration and replication tools, and an always-on metric at the largest cache operators. Databases with asynchronous views and indexes still mostly leave it to external jobs.*

- **Vitess.** VDiff is the documented gate before `SwitchTraffic` in MoveTables and Reshard workflows; the current stable docs (v24, with v25 in development) cover create, resume, stop, show and delete, and an `--update-table-stats` flag to make progress estimates less wrong ([VDiff docs](https://vitess.io/docs/reference/vreplication/vdiff/)).
- **Apache Phoenix.** Phoenix 5.3.1 (released May 13 2026) added PhoenixSyncTable ([PHOENIX-7751](https://issues.apache.org/jira/browse/PHOENIX-7751)), a MapReduce job that hashes region-aligned chunks with SHA-256 on both clusters so "full rows never leave their cluster", records `VERIFIED` or `MISMATCHED` per chunk in a checkpoint table with a 90-day TTL, and can validate an index by its physical table name. It detects only; it does not modify the target ([Phoenix docs](https://phoenix.apache.org/docs/features/phoenix-sync-table); [release catalog](https://release-catalog.apache.org/phoenix/5.3.1/index.html)).
- **AWS DMS.** Validation compares rows after full load and then validates CDC changes as they happen; validation-only tasks run full-load or CDC checks without moving data; from 3.6.1, a data resync feature records `UPSERT` or `DELETE` fixes in `awsdms_validation_failures_v2`, so DMS can now act on orphans as well as missing rows. Validation stops after more than 10,000 failed or suspended records ([AWS DMS docs](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)).
- **Cassandra.** Built-in view repair is still unscheduled: CEP-48 continues as a hot-path and backfill epic, and the project's guidance for detecting drift is an external Spark-based tool or your own ([Liu, Jul 2025](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html)). For cluster-to-cluster checks, DataStax's Cassandra Data Migrator 6.x (Java 17, Spark 4.2.0) and Apache cassandra-diff remain the tools ([CDM README](https://github.com/datastax/cassandra-data-migrator); [cassandra-diff](https://apache.googlesource.com/cassandra-diff)). I found no release shipping view repair as of this note.
- **Caches.** Polaris and Cache Inspector are the public reference designs; the details and numbers are in [[Caching and Invalidation#Measuring Cache Consistency|Measuring Cache Consistency]].
- **Ghostferry.** Shopify's docs recommend the InlineVerifier and mark the IterativeVerifier deprecated ([Ghostferry docs](https://shopify.github.io/ghostferry/main/verifiers.html)).

## ***Trade-offs & Open Problems***
---
*Every detector trades how much it reads against how fresh its answer is against which kinds of drift it can see. The open problems are cross-key comparison at scale, telling lag from drift, and deciding which side is right once you find a difference.*

| Choice | Gain | Cost |
|---|---|---|
| Full diff vs sampling | Exact answer, both directions | Reads everything; slow on large data |
| Snapshot alignment vs delayed recheck | No false positives | Needs a shared log position; holds snapshots open |
| Digests vs shipping rows | Little network | Collisions; must hash identically on both sides |
| Event-driven vs scan-driven | Catches drift where writes happen | Misses keys nobody writes |
| Inline (during copy) vs at cut-over | Short cut-over | Ongoing overhead; can fall behind the change rate |

- **Cross-key comparison at scale.** Comparing a base table with a view or index partitioned differently needs either a cluster-wide shuffle or digests that every base node computes for every view range. CEP-48's design and the objections to it show that nobody has made this cheap in a large Cassandra-style system ([[Materialized Views and Derived Data]]). Order-independent hashing and [[Set Reconciliation]] techniques are plausible building blocks; I found no production system that documents using them for base-to-view checks.
- **Orphans are expensive to find.** Finding them means scanning the copy, which for a cache or search index may be larger, less scannable or less trusted than the source.
- **Lag versus drift.** A copy updated asynchronously is always somewhat behind. Without a version or a processed-up-to marker (Polaris's flag), a detector can only guess from time, and rows that change constantly can't be checked at all.
- **Which side is right?** Detection finds a difference; repair needs to know whose value wins. For derived data the source is normally right, but a lost delete on the source side (see [[Anti-Entropy and Repair#Repair and Tombstones|Repair and Tombstones]]) makes "copy the source" resurrect data in the copy. CDM's never-delete rule is one conservative answer; DMS's resync, which can delete, is the other.
- **Checking the transform, not just the data.** If $f$ itself is buggy, recomputing $f(S)$ to compare with $V$ reproduces the bug. An independent implementation of $f$, or a comparison against the old system (as Stripe did), is the only way out; this mirrors [[Translation Validation]] in compilers, which checks each output against its input instead of trusting the transformer.
- **Cost of always-on checking.** Polaris defers database reads until a mismatch persists, so its load on the source stays small. Most homegrown detectors read the source directly and compete with production traffic; pt-table-checksum's pacing (0.5-second chunks, pause on lag) is the same concern handled by throttling.

## ***Resources***
---
*Tool documentation first, since that is where the mechanisms are written down, then the design discussions and engineering posts.*

**Tools and docs**
- Percona, [pt-table-checksum](https://docs.percona.com/percona-toolkit/pt-table-checksum.html): chunked replicated checksums and their limits.
- Vitess, [VDiff reference](https://vitess.io/docs/reference/vreplication/vdiff/) and [Introducing VDiff V2](https://vitess.io/blog/2022-11-22-vdiff-v2) (Nov 2022): snapshot alignment, per-shard parallel diffs, resume.
- reladiff, [Technical explanation](https://reladiff.readthedocs.io/en/latest/technical-explanation.html); data-diff, [Technical explanation](https://data-diff.readthedocs.io/en/latest/technical-explanation.html): cross-database bisection.
- Shopify, [Ghostferry verifiers](https://shopify.github.io/ghostferry/main/verifiers.html): checksum, iterative, inline and target verifiers.
- Apache Phoenix, [Secondary indexing](https://phoenix.apache.org/secondary_indexing.html) (Index Scrutiny Tool, read repair), [PHOENIX-5658](https://issues.apache.org/jira/browse/PHOENIX-5658) (inline IndexTool verification), [PhoenixSyncTable](https://phoenix.apache.org/docs/features/phoenix-sync-table) (5.3.1).
- AWS, [DMS data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html).
- DataStax, [Cassandra Data Migrator](https://github.com/datastax/cassandra-data-migrator); Apache, [cassandra-diff](https://apache.googlesource.com/cassandra-diff).

**Design discussions**
- Cassandra dev list, CEP-48: [Liu on MV repair via Merkle trees](https://go.mail-archive.com/dev@cassandra.apache.org/msg25900.html), [Haddad's objections](https://www.mail-archive.com/dev@cassandra.apache.org/msg25888.html), [McKenzie on bi-directional entropy](https://go.mail-archive.com/dev@cassandra.apache.org/msg25895.html), [repair split out](https://go.mail-archive.com/dev@cassandra.apache.org/msg26320.html), [CASSANDRA-20631 retitled](https://www.mail-archive.com/commits@cassandra.apache.org/msg326592.html).

**Papers**
- Clarke, Devadas, van Dijk, Gassend, Suh, [Incremental Multiset Hash Functions and their Application to Memory Integrity Checking](https://dspace.mit.edu/handle/1721.1/149987), MIT-LCS-TR-899, 2003.

**Engineering posts**
- Lu Pan, [Cache made consistent](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/), Meta, June 2022: Polaris.
- Uber, [How Uber serves over 40 million reads per second](https://www.uber.com/us/en/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache) (Feb 2024, Compare Cache) and [over 150 million reads per second](https://www.uber.com/us/en/blog/how-uber-serves-over-150-million-reads/) (Aug 2025, Cache Inspector).
- Jacqueline Xu, [Online migrations at scale](https://stripe.com/se/blog/online-migrations), Stripe, Feb 2017: Scientist and offline verification.

## ***Related Notes***
---
*Drift detection sits between the notes that create derived data and the notes that repair replicas; these are the closest neighbours.*

- [[Logical Replication and Online Migrations]] — Verifying a logically replicated copy before and after an upgrade cut-over.
- [[Anti-Entropy and Repair]] — Merkle-tree repair between same-key replicas, the machinery this note builds on.
- [[Materialized Views and Derived Data]] — Where asynchronous views drift and the CEP-48 repair debate.
- [[Secondary Indexes]] — Global indexes, Phoenix's verified/unverified rows and Vitess lookup orphans.
- [[Caching and Invalidation]] — Polaris, Compare Cache and Cache Inspector in detail.
- [[Change Data Capture]] — The dual-write problem and the change streams detectors replay.
- [[Online Schema Change]] — Backfills and cut-overs that need a diff before switching.
- [[Set Reconciliation]] — Efficient set comparison without a shared order.
- [[Replication]] — Physical replicas, the simplest copies to check.
- [[MVCC and Version Garbage Collection]] — Snapshots that make a point-in-time diff possible.
- [[Silent Data Corruption]] — Drift caused by hardware rather than lost messages.
- [[End-to-End Data Integrity]] — Checksums carried with the data rather than computed after the fact.
- [[Reconciliation and Control Loops]] — Continuously driving actual state toward desired state.
- [[Translation Validation]] — Checking each output against its input instead of trusting the transformer.
