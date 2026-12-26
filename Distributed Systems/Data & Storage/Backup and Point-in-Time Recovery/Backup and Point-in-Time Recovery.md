---
tags:
  - distributed-systems
  - data-and-storage
  - backup
  - point-in-time-recovery
  - disaster-recovery
  - write-ahead-logging
  - mvcc
  - durability
status: complete
sources:
  - https://www.postgresql.org/docs/18/continuous-archiving.html
  - https://www.postgresql.org/docs/08/backup-online.html
  - https://www.postgresql.org/docs/release/8.0.0/
  - https://www.postgresql.org/about/news/postgresql-17-released-2936/
  - https://www.postgresql.org/docs/release/18.7.0/
  - https://www.postgresql.org/message-id/E1xNXSs-00000001fhK-3w59%40gemulon.postgresql.org
  - https://www.postgresql.org/docs/19/release-19.html
  - https://www.postgresql.org/message-id/8690.1016033495@sss.pgh.pa.us
  - https://www.postgresql.org/about/news/pgbackrest-246-released-2655
  - https://www.postgresql.org/about/news/pgbackrest-2600-released-3416/
  - https://pgbackrest.org/
  - https://pgbackrest.org/user-guide.html
  - https://cs.uwaterloo.ca/%7Edavid/cs448/aries-mohan.pdf
  - https://sigmodrecord.org/publications/sigmodRecord/1506/pdfs/07_vision_Graefe.pdf
  - https://docs.cockroachlabs.com/docs/stable/take-backups-with-revision-history-and-restore-from-a-point-in-time.md
  - https://docs.cockroachlabs.com/docs/stable/backup-and-restore-overview.md
  - https://docs.cockroachlabs.com/docs/stable/backup-architecture.md
  - https://docs.cockroachlabs.com/docs/v26.3/take-full-and-incremental-backups.md
  - https://docs.cockroachlabs.com/docs/v26.3/restore.md
  - https://docs.cockroachlabs.com/docs/releases/v26.2
  - https://docs.cloud.google.com/spanner/docs/backup
  - https://docs.cloud.google.com/spanner/docs/pitr
  - https://cloud.google.com/blog/products/databases/continuous-data-protection-here-for-spanner-with-pitr
  - https://docs.pingcap.com/tidb/dev/br-pitr-guide
  - https://docs.pingcap.com/tidb/dev/br-log-architecture/
  - https://docs.pingcap.com/tidb/stable/br-compact-log-backup/
  - https://apple.github.io/foundationdb/backups.html
  - https://www.mongodb.com/docs/atlas/recover-pit-continuous-cloud-backup.md
  - https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html
  - https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html
  - https://aws.amazon.com/about-aws/whats-new/2025/01/amazon-dynamodb-configurable-point-in-time-recovery-periods
  - https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html
  - https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
  - https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html
  - https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
  - https://www.cisa.gov/stopransomware/ransomware-guide
created: 2026-12-10
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Replicas Are Not Backups|Replicas Are Not Backups]]
    - [[#RPO and RTO|RPO and RTO]]
    - [[#Physical and Logical, Full and Incremental|Physical and Logical, Full and Incremental]]
    - [[#Base Copy Plus Log|Base Copy Plus Log]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Node: PostgreSQL Continuous Archiving|One Node: PostgreSQL Continuous Archiving]]
    - [[#Incremental Backups and Their Chains|Incremental Backups and Their Chains]]
    - [[#Many Nodes: One Timestamp Instead of a Cut|Many Nodes: One Timestamp Instead of a Cut]]
    - [[#Snapshot Plus Change Log: TiDB, FoundationDB, MongoDB|Snapshot Plus Change Log: TiDB, FoundationDB, MongoDB]]
    - [[#PITR as a Storage Feature|PITR as a Storage Feature]]
    - [[#What a Restore Brings Back That You Did Not Want|What a Restore Brings Back That You Did Not Want]]
    - [[#Protecting and Testing the Backups Themselves|Protecting and Testing the Backups Themselves]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Replication keeps a database up when a machine dies; backups bring it back when the data itself is wrong. Point-in-time recovery (PITR) is a backup plus every change since, so you can rewind to the second before the mistake.*

- **Replicas copy mistakes.** A bad `DELETE`, a buggy migration or ransomware reaches every replica within milliseconds, because that is what replicas are for ([[Replication]]). Only a copy kept apart in time, and ideally in a different trust domain, can undo it.
- **The recipe is old and universal:** take a base copy (allowed to be *fuzzy*, i.e. taken while writes continue), keep the log of every change since, and replay the log up to the chosen moment. PostgreSQL has done this since 8.0 in January 2005 ([release notes](https://www.postgresql.org/docs/release/8.0.0/)); ARIES described the fuzzy copy and its "media recovery redo point" in 1992 ([Mohan et al.](https://cs.uwaterloo.ca/%7Edavid/cs448/aries-mohan.pdf)).
- **Distributed databases swap the log for timestamps.** CockroachDB, Spanner and TiDB keep old [[MVCC and Version Garbage Collection|MVCC versions]], so a backup "as of" one timestamp is a consistent cut across every node without stopping writes ([[Distributed Snapshots]]). TiDB and FoundationDB add a continuous change log on top; MongoDB Atlas replays the oplog.
- **Two numbers drive every design:** RPO, how much data you may lose, and RTO, how long the restore may take ([AWS](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)). Log shipping sets RPO; log *replay* usually dominates RTO, which is why systems compact logs and incremental chains.
- **A restore is not the end.** The restored database has forgotten IDs it already handed out ([[Global ID Generation]]), and downstream systems still hold the lost writes. GitLab bumped every sequence by 100,000 after its 2017 restore ([postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)).
- **Now (Dec 2026):** PostgreSQL 18.7 (Nov 12, 2026) fixed several ways incremental backups could restore stale data and told users not to trust existing incremental backups ([release notes](https://www.postgresql.org/docs/release/18.7.0/)); CockroachDB 26.2 previews restores up to 4x faster; TiDB v8.5.5 can compact log backups into SSTs; DynamoDB PITR windows are configurable from 1 to 35 days.

## ***The Problem***
---
*Most data loss in practice is not a disk failing, which replicas handle, but a person, a program or an attacker writing the wrong thing. The defense is a copy that the mistake cannot reach, and a tested way to get back to a moment before it.*

What can destroy data, and what saves you:

| Failure | Replicas help? | What recovers it |
|---|---|---|
| Disk or node dies | Yes | Failover, re-replication |
| Whole region lost | Only if replicas are in other regions | Cross-region replicas or backups ([[Multi-Region Active-Active and Region Failover]]) |
| Operator runs a destructive command | No, it replicates | PITR to just before it |
| Application bug corrupts rows over days | No | PITR window longer than detection time, or a backup from before the bug |
| Ransomware or a compromised admin account | No, and backups in the same account may be deleted too | Immutable or air-gapped copies ([CISA](https://www.cisa.gov/stopransomware/ransomware-guide)) |
| Silent corruption in storage | Sometimes copies it | Checksums plus an older clean copy ([[Silent Data Corruption]], [[End-to-End Data Integrity]]) |

**The canonical case: GitLab, January 31, 2017.** During a replication resync, an engineer ran a data-directory wipe meant for the secondary on the primary and removed about 300 GB before stopping it. Every backup mechanism then failed in its own way ([GitLab postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)):

- The daily `pg_dump` to S3 had been producing an empty bucket: it ran PostgreSQL 9.2 binaries against a 9.6 database, and the failure emails were rejected because DMARC was not set up, so nobody saw them.
- Azure disk snapshots were enabled for NFS servers but not database servers.
- The replica had just been wiped as part of the resync.
- What worked was a staging LVM snapshot, taken manually about 6 hours earlier. Copying it from throttled staging disks took about 18 hours, and roughly 6 hours of changes (about 5,000 projects, 5,000 comments and 700 accounts) were lost.

The lesson GitLab drew was ownership and testing: a named owner for data durability, automated restore tests, and an environment where mistakes can be recovered from quickly rather than only prevented.

## ***Foundations***
---
*Four ideas: why a replica is not a backup, the two numbers (RPO, RTO) that size a design, the kinds of backup, and the one recipe every PITR system uses.*

### Replicas Are Not Backups

A replica is a copy kept **in step** with the primary; a backup is a copy kept **out of step**. The first protects availability, the second protects history. Two properties make a copy useful as a backup:

1. **Separation in time.** It reflects an earlier state that the mistake has not touched yet. A delayed replica partly does this; a log archive does it fully.
2. **Separation in trust.** Whoever (or whatever) can damage the primary cannot also delete the copy. CISA's guidance is to "maintain offline, encrypted backups" because "many ransomware variants attempt to find and subsequently delete or encrypt accessible backups" ([CISA](https://www.cisa.gov/stopransomware/ransomware-guide)).

### RPO and RTO

AWS's definitions ([Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)):

- **Recovery Point Objective (RPO):** "the maximum acceptable amount of time since the last data recovery point", i.e. how much recent data you may lose.
- **Recovery Time Objective (RTO):** "the maximum acceptable delay between the interruption of service and restoration of service". It is a target for one incident, unlike MTTR, which is an average over many.

For a base-plus-log system both can be estimated:

$$
\text{RPO} \approx \Delta_{\text{ship}}, \qquad
\text{RTO} \approx T_{\text{detect}} + T_{\text{fetch}} + \frac{S}{n \cdot r_{\text{base}}} + \frac{L}{n \cdot r_{\text{log}}} + T_{\text{verify}}
$$

**In plain English:** you lose whatever had not yet left the machine ($\Delta_{\text{ship}}$, the log shipping delay). Restoring costs noticing, fetching, loading the base copy of size $S$ and replaying $L$ bytes of log, each at a per-node rate over $n$ nodes, then checking the result. $T_{\text{detect}}$ is often the largest term for logical corruption, and nothing below reduces it.

*Worked example (TiDB's published rates):* TiDB measured about 2 TiB/h per TiKV node for snapshot restore and about 30 GiB/h per node for log restore ([TiDB PITR guide](https://docs.pingcap.com/tidb/dev/br-pitr-guide)). A 6-node cluster restoring a 12 TiB snapshot plus one day of changes (360 GiB of log):

| Step | Calculation | Time |
|---|---|---|
| Snapshot | 12 TiB ÷ (6 × 2 TiB/h) | 1 h |
| Log replay | 360 GiB ÷ (6 × 30 GiB/h) | 2 h |
| Total (before detection and checks) | | 3 h |

A day of log costs twice as long as the whole snapshot. That ratio (about 68x faster per byte for snapshots here) is why systems take fresh full backups often, compact incremental chains and turn logs into SSTs (see [[#Where It Is Now|Where It Is Now]]).

### Physical and Logical, Full and Incremental

| Kind | What is copied | Restores to | Example |
|---|---|---|---|
| **Logical** | Rows or statements (`INSERT`s, CSV, Avro) | Any version or engine; slow, rebuilds indexes | `pg_dump`, Spanner export |
| **Physical** | Data files or key-value SSTs as stored | Same engine and major version; fast | `pg_basebackup`, CockroachDB `BACKUP`, TiDB BR snapshot |
| **Full** | Everything | On its own | — |
| **Incremental** | Changes since the previous backup of any kind | Needs the whole chain back to a full | PostgreSQL 17 `--incremental`, Spanner incremental, pgBackRest block incremental |
| **Differential** | Changes since the last *full* | Needs the full plus this one | pgBackRest `--type=diff` ([user guide](https://pgbackrest.org/user-guide.html)) |
| **Continuous (log)** | Every change, as it happens | Any moment in the window | WAL archive, TiDB log backup, oplog |

A logical dump alone gives one restore point per dump. PITR needs a continuous component.

### Base Copy Plus Log

Every PITR system in this note is one recipe: a base copy taken at some point, plus a log of every change from (at or before) that point onward. Recovery loads the base and replays the log, stopping at the target.

The base copy does not have to be consistent. ARIES calls it a **fuzzy image copy**: it "can be performed concurrently with modifications to the entity by other transactions", so it "might contain some uncommitted updates" ([ARIES §8](https://cs.uwaterloo.ca/%7Edavid/cs448/aries-mohan.pdf)). What makes it usable is recording where log replay must start: the **media recovery redo point**, the minimum of the recovery LSNs of dirty pages in the last checkpoint and that checkpoint's start. FoundationDB says the same in its own words: a backup is "an *inconsistent* copy of the data with a log of database changes that took place during the creation of that inconsistent copy", combined on restore into "a consistent, point-in-time snapshot" ([FoundationDB](https://apple.github.io/foundationdb/backups.html)).

That gives the restorable window:

$$
t \in \big[\, t_{\text{base end}},\; t_{\text{log end}} \,\big] \quad\text{and the log must be unbroken from } t_{\text{redo}} \text{ to } t
$$

**In plain English:** you can stop at any moment after the base copy finished and before the last log that safely left the machine, provided no log piece is missing in between. PostgreSQL states both halves: the stop point "must be after the ending time of the base backup", and you need "a continuous sequence of archived WAL files that extends back at least as far as the start time of your backup" ([PostgreSQL docs](https://www.postgresql.org/docs/18/continuous-archiving.html)).

*Worked example:* a base backup runs from 02:00 to 02:40 and WAL is archived continuously. At 14:07 someone drops a table. Valid targets are 02:40 to the last archived segment; the useful one is 14:06:59. If one WAL segment from 09:00 is missing, every target after 09:00 is lost: the window collapses to 02:40 to 09:00 even though later segments exist.

## ***How We Got Here***
---
*From tape dumps plus redo logs, to ARIES's formal fuzzy copies, to open-source PITR in 2005, to timestamp-based backups in distributed SQL and storage-level continuous backup in the cloud.*

```mermaid
timeline
    title Backup and point-in-time recovery
    1992 : ARIES - fuzzy image copies and the media recovery redo point
    2005 : PostgreSQL 8.0 - continuous WAL archiving and PITR
    2015 : Graefe - instant restore and single-pass restore
    2017 : GitLab outage - five backup mechanisms, none tested
    2021 : Spanner PITR - up to 7 days of versions, microsecond granularity
    2022 : CockroachDB protected timestamps decouple backups from GC TTL
    2023 : pgBackRest 2.46 block incremental backup
    2024 : PostgreSQL 17 - incremental pg_basebackup and pg_combinebackup
    2025 : DynamoDB PITR window configurable 1 to 35 days
    2026 : PostgreSQL 18.7 incremental-backup fixes : CockroachDB 26.2 faster restore : TiDB 8.5.5 log backup compaction
```

- **1992, ARIES.** Mohan and colleagues formalized media recovery: page-oriented redo "makes media recovery very simple", objects can be image-copied "independently and at different frequencies", and the copy can be fuzzy ([ARIES](https://cs.uwaterloo.ca/%7Edavid/cs448/aries-mohan.pdf)). See [[Write-Ahead Logging]] for the rest of ARIES.
- **2005, PostgreSQL 8.0.** "In previous releases there was no way to recover from disk drive failure except to restore from a previous backup or use a standby replication server. Point-in-time recovery allows continuous backup of the server" ([8.0 release notes](https://www.postgresql.org/docs/release/8.0.0/), Jan 19, 2005). The 8.0 manual already put it the way every later system does: "There is nothing that says we have to replay the WAL entries all the way to the end" ([8.0 docs](https://www.postgresql.org/docs/08/backup-online.html)).
- **2015, instant restore.** Graefe argued that replaying an unsorted log archive "requires many random accesses in the replacement database". His fix: sort log records by page during archiving so restore is one merge pass, and restore segments on first access so "queries and updates" run "practically immediately" on a blank device ([SIGMOD Record, June 2015](https://sigmodrecord.org/publications/sigmodRecord/1506/pdfs/07_vision_Graefe.pdf)).
- **2017, GitLab.** The industry's reference story for untested backups (see [[#The Problem|The Problem]]).
- **2021, Spanner PITR** (announced Mar 17, 2021): set a database's version retention period from one hour to seven days and read or back up any past version at microsecond granularity ([Google Cloud blog](https://cloud.google.com/blog/products/databases/continuous-data-protection-here-for-spanner-with-pitr)).
- **2022, CockroachDB protected timestamps** let scheduled backups hold old versions explicitly instead of forcing a long GC TTL (covered in [[MVCC and Version Garbage Collection#Holding the Horizon: Protected Timestamps and Service Safe Points|MVCC and Version Garbage Collection]]).
- **2023, pgBackRest 2.46** (Jun 12, 2023) added block incremental backup: store only the parts of files that changed ([announcement](https://www.postgresql.org/about/news/pgbackrest-246-released-2655)).
- **2024, PostgreSQL 17** (Sep 26, 2024): `pg_basebackup` "now supports incremental backups and adds the `pg_combinebackup` utility to reconstruct a full backup" ([release](https://www.postgresql.org/about/news/postgresql-17-released-2936/)).
- **2025, DynamoDB** made the PITR recovery period configurable, "any number between 1 and 35 days" ([docs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html), [What's New, Jan 2025](https://aws.amazon.com/about-aws/whats-new/2025/01/amazon-dynamodb-configurable-point-in-time-recovery-periods)).

## ***How It Works***
---
*The same recipe at three scales: one PostgreSQL server shipping WAL, distributed SQL backing up "as of" a timestamp, and cloud storage layers that make PITR a checkbox. Then the parts people forget: what a restore breaks, and keeping the backups themselves safe.*

### One Node: PostgreSQL Continuous Archiving

*PostgreSQL writes WAL in 16 MB segments and hands each finished segment to an archive command. A base backup plus an unbroken run of archived segments can be replayed to any moment after the backup ended.*

**The pieces** ([PostgreSQL 18 docs](https://www.postgresql.org/docs/18/continuous-archiving.html)):

1. **WAL segments.** The log is divided into "*segment files*, which are normally 16MB apiece".
2. **`archive_command` (or an archive library).** Called once per finished segment. Its contract has two rules that matter: it should "refuse to overwrite any pre-existing archive file", and it must "return zero exit status if and only if it succeeds". The docs' example is `test ! -f /mnt/server/archivedir/%f && cp %p /mnt/server/archivedir/%f`. A command that returns 0 without making the file durable breaks the chain silently; see [[Crash Consistency]] for why `cp` alone does not make a file durable.
3. **Base backup.** `pg_basebackup`, or `pg_backup_start` / `pg_backup_stop` around a file copy. The copy is fuzzy; WAL from the start makes it consistent.
4. **Recovery target.** By time, named restore point or transaction ID; the stop point "must be after the ending time of the base backup".
5. **Timelines.** "Whenever an archive recovery completes, a new timeline is created to identify the series of WAL records generated after that recovery." The timeline ID is the first 8 hex digits of every WAL file name, so a restored server never overwrites the WAL of the history it branched from.

```mermaid
gitGraph
    commit id: "base backup 02:00-02:40"
    commit id: "WAL 09:00"
    commit id: "WAL 14:06"
    branch timeline-2
    checkout timeline-2
    commit id: "recovered to 14:06:59"
    commit id: "new writes on timeline 2"
    checkout main
    commit id: "WAL 14:07 DROP TABLE"
    commit id: "WAL 14:30 (abandoned)"
```

*The old history (timeline 1) keeps its archived WAL, including the `DROP TABLE`. Recovery creates timeline 2 from 14:06:59. A second recovery could still choose either timeline with `recovery_target_timeline`.*

**RPO is the archive delay.** A segment is archived only when full. `archive_timeout` forces a switch "at least that often", but "archived files that are archived early due to a forced switch are still the same length as completely full files", so the docs suggest "a minute or so".

*Worked example:* a quiet database writes 1 KB/s of WAL. A 16 MB segment takes about 16,400 s (4.5 hours) to fill, so without `archive_timeout` the last 4.5 hours could be lost with the server's disk. With `archive_timeout = 60`, at most about a minute plus copy time is at risk, but the archive grows by 1,440 segments of 16 MB per day, about 22.5 GiB, almost all padding. Tools such as pgBackRest compress and push segments asynchronously in parallel ([pgbackrest.org](https://pgbackrest.org/)); streaming WAL to a receiver instead of archiving files is the other way to get RPO near zero.

**Two caveats from the docs** worth knowing: modifying a template database during a base backup propagates those changes into databases created from it during recovery, and `CREATE TABLESPACE` is "WAL-logged with the literal absolute path", so take a new base backup after creating or dropping tablespaces.

### Incremental Backups and Their Chains

*Incrementals copy only what changed, which makes backups cheap and restores more fragile: every link in the chain must be present and correct. PostgreSQL's 2026 bug fixes show how subtle "what changed" is.*

**PostgreSQL 17+.** `pg_basebackup --incremental=<previous manifest>` copies only blocks changed since the earlier backup. The server learns which blocks changed from **WAL summaries** kept in `pg_wal/summaries`. To restore, `pg_combinebackup` reads the full backup and each incremental and "write[s] out a synthetic full backup". The docs warn that PostgreSQL "has no built-in mechanism to figure out which backups are still needed as a basis for restoring later incremental backups" ([docs](https://www.postgresql.org/docs/18/continuous-archiving.html)): expiring the wrong full backup breaks every incremental after it.

**Why it is hard: the truncate-then-extend bug.** Bug #19774, fixed on Nov 1, 2026 and backpatched to 17 ([commit message](https://www.postgresql.org/message-id/E1xNXSs-00000001fhK-3w59%40gemulon.postgresql.org)): if a table was truncated and then extended again, the incremental backup could omit modified blocks, and after combining, "live rows disappear and deleted rows reappear". The cause was merging WAL summaries out of LSN order, so an older summary's "limit block" (everything past this block was truncated) was applied after a newer summary's record of later changes, erasing them. The fix sorts summaries by start LSN before merging.

*Worked example:* table `t` has blocks 0 to 9. Summary A (LSN 100 to 200) records "truncated to 5 blocks". Summary B (LSN 200 to 300) records "blocks 6 and 7 modified" after the table grew again. Applied in order A then B, the backup copies blocks 6 and 7. Applied B then A, the truncation drops the references to 6 and 7, the incremental skips them, and the combined backup keeps their *pre-truncation* contents: old, deleted rows reappear.

PostgreSQL 18.7 (Nov 12, 2026) shipped this fix along with others: stale visibility-map bits after `VACUUM` truncation, accepting a prior backup whose WAL range ran past a failover's timeline switch, and WAL summary inclusion edge cases. The release notes say existing incremental backup files should not be trusted, and recommend a new full backup after updating ([18.7 notes](https://www.postgresql.org/docs/release/18.7.0/)).

**Chain limits elsewhere:**

| System | Chain rule | Source |
|---|---|---|
| CockroachDB | Supports "up to 48 incremental backups between full backups"; more "increases the risk of performance issues" | [docs v26.3](https://docs.cockroachlabs.com/docs/v26.3/take-full-and-incremental-backups.md) |
| Spanner | A full backup plus up to 13 incrementals; a new chain starts when the oldest full is 28+ days old. Incrementals only via schedules, Enterprise editions | [docs](https://docs.cloud.google.com/spanner/docs/backup) |
| pgBackRest | File- or block-level incrementals; checksums checked on restore and by `verify` | [pgbackrest.org](https://pgbackrest.org/) |

### Many Nodes: One Timestamp Instead of a Cut

*A sharded database cannot pause every node to copy it. If every node keeps old versions, a backup "as of" one timestamp is already a consistent cut, and PITR is just "back up as of an earlier timestamp".*

In general, a consistent snapshot of many processes needs a protocol like Chandy-Lamport ([[Distributed Snapshots]]). Databases with [[MVCC and Version Garbage Collection|MVCC]] and a cluster-wide timestamp order ([[Time and Clocks]], [[Distributed SQL]]) avoid it: every node reads its keys as of the same timestamp $t$, and because writes after $t$ have larger timestamps, the union is exactly the committed state at $t$.

$$
\text{Backup}(t) = \bigcup_{\text{ranges } r} \{\, (k, v) : v \text{ newest version of } k \text{ in } r \text{ with } ts(v) \le t \,\}
$$

**In plain English:** each node exports the newest version at or before $t$ of each key it holds; nobody coordinates beyond agreeing on $t$. The only requirement is that versions at $t$ still exist when each node gets to them, which is a [[MVCC and Version Garbage Collection|garbage-collection]] question.

**CockroachDB.** A `BACKUP` job is a durable job: a coordinator node plans key spans and time ranges and finds leaseholders, then each node exports its spans to storage, and the coordinator writes metadata last; "a backup without metadata files" did not complete ([backup architecture](https://docs.cockroachlabs.com/docs/stable/backup-architecture.md)). Locality-aware backups have each node write to the bucket nearest its locality ([overview](https://docs.cockroachlabs.com/docs/stable/backup-and-restore-overview.md)).

- `WITH revision_history` captures "every change made within the garbage collection period" up to the backup time, and `RESTORE ... AS OF SYSTEM TIME` picks any moment in that history. Scheduled backups use protected timestamps so "the backup revision data is not garbage collected", which lets the GC TTL stay short ([docs](https://docs.cockroachlabs.com/docs/stable/take-backups-with-revision-history-and-restore-from-a-point-in-time.md)).
- The restored data has no history of its own: "A restore will not include historical data even if you ran your backup with `revision_history`", so `AS OF SYSTEM TIME` queries on restored tables may fail or be wrong.
- Online restore makes restored tables queryable while data downloads in the background ([overview](https://docs.cockroachlabs.com/docs/stable/backup-and-restore-overview.md)).

**Spanner.** A backup is "transactionally and externally consistent" as of its `versionTime`. The version retention period is 1 hour by default and up to 7 days, at microsecond granularity, and `earliest_version_time` says how far back you can go ([PITR docs](https://docs.cloud.google.com/spanner/docs/pitr)). Three recovery methods, by scope:

| Scope | Method | Note |
|---|---|---|
| Some rows | Stale read at a past timestamp, write results back | Fastest; you choose what to overwrite |
| One table | Export as of a past time, import | Import overwrites matching keys but does not delete rows added since |
| Whole database | Back up at a past `versionTime`, restore to a **new** database | Can take hours; can't restore over an existing database |

PITR "does not protect against deleting the whole database"; Spanner points to deletion protection and restricted drop permissions instead. Longer retention raises storage, CPU and latency, and can throttle schema changes ([PITR docs](https://docs.cloud.google.com/spanner/docs/pitr)).

### Snapshot Plus Change Log: TiDB, FoundationDB, MongoDB

*Keeping days of MVCC versions in the live database is expensive, so these systems keep a snapshot and stream every change to object storage instead. The live cluster only holds versions until they are shipped.*

**TiDB BR log backup** ([architecture](https://docs.pingcap.com/tidb/dev/br-log-architecture/), [PITR guide](https://docs.pingcap.com/tidb/dev/br-pitr-guide)):

1. A log backup observer on each TiKV node backs up key-value change logs continuously and uploads them periodically, in files named by date, hour, store and minimum timestamp.
2. Each node tracks a local checkpoint; a coordinator computes the **global checkpoint ts**, meaning "all logs generated before global checkpoint ts in all TiKV nodes have been backed up". That is the newest restorable moment, and its lag is the RPO.
3. The observer asks PD to keep GC from removing data newer than its local checkpoint, so nothing is collected before it ships (the same idea as protected timestamps).
4. `br restore point` restores the newest snapshot before the target, then replays log files: TiKV workers download them, **rewrite table and index IDs** to the new cluster's IDs, and apply them through Raft.

```mermaid
sequenceDiagram
    participant K as TiKV nodes
    participant C as Coordinator / PD
    participant S as Object storage
    K->>S: Change-log files, uploaded periodically
    K->>C: Local checkpoint ts per region
    C->>C: Global checkpoint ts = minimum
    C->>K: Hold GC above local checkpoints
    Note over S: Snapshot backups taken separately
    rect rgb(240,240,240)
    Note over K,S: Restore to time t
    S->>K: Snapshot before t
    S->>K: Log files up to t, IDs rewritten
    K->>K: Apply through Raft
    end
```

Limits: one log backup task per cluster; tables being restored allow no reads or writes; deleting old logs (`br log truncate`) runs at about 600 GB/h; many regions with a short flush interval produce many small files ([PITR guide](https://docs.pingcap.com/tidb/dev/br-pitr-guide)).

**FoundationDB.** Backup agents, several machines cooperating, copy key ranges over time (inconsistently) while recording the mutation log. A continuous backup keeps "pushing multiple inconsistent snapshots and logs of changes over time" to keep the restorable point "very close to now"; the default snapshot length is 864,000 s (10 days). Restore goes to the latest restorable version, a given version (`-v`), or approximately a timestamp. Two sharp edges: the restore "does not clear the target key ranges", and "during the restore process the database is in an inconsistent state", so clients must stay away ([FoundationDB](https://apple.github.io/foundationdb/backups.html)).

**MongoDB Atlas.** Continuous Cloud Backup stores the oplog in object storage and replays it on top of a snapshot to restore "from a particular point in time" in a window no longer than the hourly snapshot retention. Granularity is one minute by date and one second by oplog timestamp; recent writes not yet in the oplog "may fall outside the recoverable window" ([Atlas docs](https://www.mongodb.com/docs/atlas/recover-pit-continuous-cloud-backup.md)).

### PITR as a Storage Feature

*Cloud databases that own their storage layer make continuous backup invisible: the log is already in durable shared storage, so "restore to 14:06" is a storage operation that creates a new database.*

| Service | Window | Newest restorable point | Restore target | Source |
|---|---|---|---|---|
| Aurora | 1 to 35 days, can't be disabled | Typically within 5 minutes of now | New cluster; "no performance impact" from backup | [AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html) |
| Aurora MySQL Backtrack | Rewinds in place | — | Same cluster, no restore from backup | same |
| DynamoDB | 1 to 35 days, configurable | Typically 5 minutes before now | "always restores to a new table" | [AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html) |
| Spanner | 1 hour to 7 days of versions | Now | New database | [Google](https://docs.cloud.google.com/spanner/docs/pitr) |
| Neon, Lakebase | PITR window of retained layers | Now | A new branch at an old LSN | [[Database Branching and Zero-Copy Clones]] |

Two details matter. DynamoDB charges by table size, and "changing the recovery window (for example, from 35 days to 1 day) doesn't reduce the price"; shortening the window drops older restore points immediately, while lengthening it does not bring old ones back. And log-structured page stores ([[Cloud-Native Database Storage]], [[Databases on Object Storage]]) turn PITR into a pointer to an older LSN, so restore time no longer grows with database size.

### What a Restore Brings Back That You Did Not Want

*A restored database is a copy of the past, but the rest of the world kept going. Anything it handed out after the restore point (IDs, events, emails) still exists outside it.*

**IDs get reissued.** Sequences, cached ID blocks and Snowflake worker state are rewound with the data ([[Global ID Generation]]). New rows then receive IDs that already appear in emails, URLs, caches, logs and other services, now pointing at different records. GitLab's fix after its 2017 restore: "Database sequences were incremented by 100,000 to avoid reusing IDs" ([postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)).

*Worked example:* at the 14:06:59 restore point `orders_id_seq` is at 1,000. Between then and the incident at 16:00, orders 1,001 to 1,450 were created, confirmation emails went out, and a payment service stored those IDs. After restore, the next order gets 1,001: a customer clicking an old email link sees a stranger's order, and the payment service attaches a refund to the wrong one. Bumping the sequence past the highest ID that could have been issued (here at least to 1,451, with margin) prevents this. Note that PostgreSQL logs sequence advances in batches (32 values in Tom Lane's 2002 description, [pgsql-hackers](https://www.postgresql.org/message-id/8690.1016033495@sss.pgh.pa.us)), so replay may jump a little ahead, but never past values issued after the restore point.

**Identifiers inside the database change too.** TiDB's log restore rewrites table and index IDs to fit the new cluster ([architecture](https://docs.pingcap.com/tidb/dev/br-log-architecture/)), and CockroachDB's restore "uses the data stored in the backup to create entirely new tables, views, and sequences", restoring sequences only if backed up with their tables; `setval` puts a sequence back ([restore docs](https://docs.cockroachlabs.com/docs/v26.3/restore.md)). Anything that stored internal IDs (changefeed cursors, external tools) has to be re-pointed; CockroachDB changefeeds "don't resume automatically and must be recreated", and restored backup schedules come back paused.

**Downstream systems saw the lost writes.** Consumers of [[Change Data Capture]] feeds, caches, search indexes and [[Materialized Views and Derived Data|derived stores]] processed changes the restored database no longer has. They must be rewound or rebuilt; [[Drift Detection for Derived Data]] is how you find what still disagrees. Messages already sent cannot be unsent, which is why [[Idempotency and Exactly-Once Effects|idempotency keys]] that might be reissued after a restore are dangerous.

**No single timestamp spans systems.** Restoring the database, the object store holding its blobs and the queue between services to the "same" moment needs a consistent cut across all of them ([[Distributed Snapshots]]), and most stacks have no shared clock or barrier to make one. In practice teams restore one system and reconcile the rest.

### Protecting and Testing the Backups Themselves

*A backup that can be deleted by the same credentials as the database protects against accidents but not attackers, and a backup that has never been restored is a hope, not a backup.*

**Immutability.** S3 Object Lock in compliance mode means a protected object version "can't be overwritten or deleted by any user, including the root user", and the retention period can't be shortened; governance mode can be bypassed with a special permission and is meant for testing ([S3 docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)). AWS Backup's logically air-gapped vault "is always locked with a vault lock in compliance mode", can be shared to individual recovery accounts, and with multi-party approval its backups can still be restored "even if the vault-owning account is inaccessible" ([AWS Backup docs](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)). CISA adds a caution: "Use immutable storage with caution as it does not meet compliance criteria for certain regulations" ([CISA](https://www.cisa.gov/stopransomware/ransomware-guide)). See [[Object Storage]] for how versioned buckets work.

**Checking integrity.** pgBackRest checksums every file and re-checks on restore and `verify`; since 2.60.0 (Oct 18, 2026) a restore stops with an error if a restored file has an invalid page checksum, and `expire` refuses to expire backups if the oldest retained one would then contain checksum errors ([2.60.0 release](https://www.postgresql.org/about/news/pgbackrest-2600-released-3416/)). Checksums prove the copy matches what was read, not that what was read was right; see [[End-to-End Data Integrity]] and [[Lost-Write Detection]].

**Testing restores.** CISA: "regularly test the availability and integrity of backups in a disaster recovery scenario" ([CISA](https://www.cisa.gov/stopransomware/ransomware-guide)). GitLab's follow-ups were automated restore testing and a named owner ([postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)). A useful restore test measures the real RTO (including fetch time from cold storage), checks row counts or checksums against the source at the restore point, and runs the application's own consistency checks; [[Fault Injection and Chaos Engineering]] covers making that routine.

## ***Where It Is Now***
---
*As of December 2026, the big themes are correctness of incremental backups (PostgreSQL's fixes), faster restores of long chains and logs (CockroachDB, TiDB), and backups that an attacker in the same account cannot delete.*

- **PostgreSQL 18.7 (Nov 12, 2026)** fixed four incremental-backup bugs that could leave stale data in a combined backup (merge order, visibility maps after truncation, a prior backup crossing a failover's timeline switch, summary inclusion edge cases), plus base-backup fixes for torn `pg_control` reads and concurrent renames of non-relation files. Its advice: treat existing incremental backups as untrusted and take a new full backup ([release notes](https://www.postgresql.org/docs/release/18.7.0/)).
- **PostgreSQL 19 (Nov 19, 2026)**: `pg_verifybackup` and `pg_waldump` read WAL inside tar archives, `pg_stat_progress_basebackup` reports `full` or `incremental`, a new `pg_stat_recovery` view reports recovery status, and sequences can now be logically replicated, which helps keep a logical copy's IDs ahead of the source ([release notes](https://www.postgresql.org/docs/19/release-19.html)).
- **pgBackRest** 2.60.0 (Oct 18, 2026) made invalid page checksums fail restores by default; 2.60.1 (Nov 16, 2026) is the current stable release ([pgbackrest.org](https://pgbackrest.org/)).
- **CockroachDB v26.2 (Apr 27, 2026)**: `RESTORE ... WITH EXPERIMENTAL COPY` in preview, "up to four times faster"; backup IDs and `NEWER THAN` / `OLDER THAN` filters; `incremental_location` removed (incrementals now live under the collection root, and backups made with it can't be restored in 26.2); a `STRICT` locality option; `revision_history` on schedules now applies only to incrementals ([release notes](https://docs.cockroachlabs.com/docs/releases/v26.2)). The faster restore needs backup compactions (`backup.compaction.threshold` set to 4), otherwise long chains fail with "too many incremental layers", and does not support encrypted backups ([restore docs](https://docs.cockroachlabs.com/docs/v26.3/restore.md)). Current docs are v26.4.
- **TiDB v8.5.5** added compaction of log backups into SSTs, run offline with `tikv-ctl compact-log-backup`, to speed restores and allow longer gaps between full backups. It is manual for now, and the docs recommend waiting for TiDB Operator support in production ([docs](https://docs.pingcap.com/tidb/stable/br-compact-log-backup/)). This is the same idea as Graefe's sorted log archive.
- **Spanner** offers incremental backups (chains of up to 14 backups, schedule-only, Enterprise editions), retention from 6 hours to 366 days, and instances can get a default full backup every 24 hours kept for 7 days ([docs](https://docs.cloud.google.com/spanner/docs/backup), read Dec 2026).
- **AWS**: DynamoDB PITR windows from 1 to 35 days; AWS Backup logically air-gapped vaults with multi-party approval for recovery when the owning account is lost ([DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html), [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)).

## ***Trade-offs & Open Problems***
---
*Every PITR design spends storage, write work or restore time to buy a smaller RPO or a longer window. The open problems are restore speed for long logs, trusting incrementals, and recovering more than one system to the same moment.*

| Choice | Buys | Costs |
|---|---|---|
| Long MVCC window (Spanner, CockroachDB revision history) | PITR and stale reads without a separate log | Storage, compaction CPU and latency in the live cluster |
| Snapshot plus shipped log (TiDB, FoundationDB, PostgreSQL) | Long windows off the live cluster | Log replay dominates RTO; needs an unbroken log |
| Frequent full backups | Short restores, short chains | Storage and backup I/O |
| Long incremental chains | Cheap backups | Fragile, slower restores; chain bookkeeping |
| Logical dumps | Portable across versions | One point in time; slow restore; easy to fail silently (GitLab) |
| Storage-level PITR (Aurora, DynamoDB, branches) | No operational work, fast restore | Same provider and account; needs a separate copy for ransomware |
| Immutable / air-gapped copies | Survives compromised credentials | Can't delete mistakes either; regulatory fit varies |

Open problems:

- **Restore time for long logs.** Log replay ran about 68x slower per byte than snapshot load in TiDB's figures. Sorting or compacting logs (Graefe 2015, TiDB 8.5.5) and serving restored data before it is fully loaded (instant restore, CockroachDB online restore) attack this; neither is yet the default in the systems above.
- **Trusting incrementals.** PostgreSQL's 2026 bugs came from the gap between "what changed" as tracked and as needed for truncations, visibility maps and timeline switches. Verification (`pg_verifybackup`, pgBackRest `verify`) checks files against manifests, not whether the incremental captured every changed block; only a restore compared with the source shows that.
- **Detection time.** A 1-hour Spanner window or a 1-day DynamoDB window is useless if corruption is noticed after a week. The window has to exceed the time to *notice*, not the time to restore.
- **Cross-system consistency.** No common mechanism restores a database, its object storage and its queues to one moment ([[Distributed Snapshots]]), so after any restore other systems hold writes the database lost. Related: [[Whole-System Branching for Agent Sandboxes]] tries the same thing for branches.
- **Whole-database deletion.** Several PITR features, Spanner's included, live inside the database they protect and vanish with it; a separate backup with its own lifetime is still needed.

## ***Resources***
---
*Start with the PostgreSQL continuous-archiving chapter for the recipe, GitLab's postmortem for why testing matters, and the TiDB log backup architecture for the distributed version. ARIES §8 and Graefe 2015 are the theory.*

**Papers**
- [ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging](https://cs.uwaterloo.ca/%7Edavid/cs448/aries-mohan.pdf): Mohan, Haderle, Lindsay, Pirahesh and Schwarz, ACM TODS 17(1), March 1992. Section 8: fuzzy image copies and media recovery.
- [Instant recovery for data center savings](https://sigmodrecord.org/publications/sigmodRecord/1506/pdfs/07_vision_Graefe.pdf): Goetz Graefe, SIGMOD Record 44(2), June 2015. Single-pass and instant restore.

**Postmortems and guidance**
- [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/): GitLab, Feb 10, 2017.
- [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide): offline, encrypted, tested backups.
- [AWS Well-Architected: Disaster recovery objectives](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html): RPO and RTO definitions.

**PostgreSQL**
- [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/18/continuous-archiving.html): PostgreSQL 18 docs; incremental backups included.
- [PostgreSQL 18.7 release notes](https://www.postgresql.org/docs/release/18.7.0/) and [the WAL summary merge-order fix](https://www.postgresql.org/message-id/E1xNXSs-00000001fhK-3w59%40gemulon.postgresql.org).
- [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html).
- [pgBackRest](https://pgbackrest.org/) and its [user guide](https://pgbackrest.org/user-guide.html), [2.46 (block incremental)](https://www.postgresql.org/about/news/pgbackrest-246-released-2655), [2.60.0](https://www.postgresql.org/about/news/pgbackrest-2600-released-3416/).

**Distributed databases**
- CockroachDB: [revision history and PITR](https://docs.cockroachlabs.com/docs/stable/take-backups-with-revision-history-and-restore-from-a-point-in-time.md), [backup architecture](https://docs.cockroachlabs.com/docs/stable/backup-architecture.md), [full and incremental backups](https://docs.cockroachlabs.com/docs/v26.3/take-full-and-incremental-backups.md), [RESTORE](https://docs.cockroachlabs.com/docs/v26.3/restore.md), [v26.2 release notes](https://docs.cockroachlabs.com/docs/releases/v26.2).
- Spanner: [backups](https://docs.cloud.google.com/spanner/docs/backup), [PITR](https://docs.cloud.google.com/spanner/docs/pitr), [2021 launch post](https://cloud.google.com/blog/products/databases/continuous-data-protection-here-for-spanner-with-pitr).
- TiDB: [log backup and PITR guide](https://docs.pingcap.com/tidb/dev/br-pitr-guide), [log backup architecture](https://docs.pingcap.com/tidb/dev/br-log-architecture/), [compact log backup](https://docs.pingcap.com/tidb/stable/br-compact-log-backup/).
- [FoundationDB backup, restore and DR](https://apple.github.io/foundationdb/backups.html).
- [MongoDB Atlas point-in-time restore](https://www.mongodb.com/docs/atlas/recover-pit-continuous-cloud-backup.md).

**Cloud storage**
- [Aurora backups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html), [DynamoDB PITR](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html), [AWS Backup logically air-gapped vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html), [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html).

## ***Related Notes***
---
*The log and versioning machinery PITR is built from, the systems that turn restore into a pointer, and what breaks around a restored database.*

- [[Write-Ahead Logging]] — ARIES, redo and the log that continuous archiving ships.
- [[MVCC and Version Garbage Collection]] — Version windows and protected timestamps that make timestamp backups possible.
- [[Distributed Snapshots]] — Consistent cuts; backups "as of" a timestamp are the timestamp form.
- [[Global ID Generation]] — Why restored sequences and worker IDs reissue IDs.
- [[Stateful Signature Key Management for Validators]] — A key whose old backup is dangerous: restoring its counter reuses a one-time key.
- [[Database Branching and Zero-Copy Clones]] — PITR implemented as a branch at an old LSN.
- [[Cloud-Native Database Storage]] — Log-as-database storage that makes continuous backup free.
- [[Databases on Object Storage]] — Immutable files and manifests: restore as another pointer.
- [[Distributed SQL]] — The CockroachDB, Spanner and TiDB designs these backups rely on.
- [[Replication]] — What replicas protect against, and what they copy.
- [[Change Data Capture]] — Downstream consumers that saw writes a restore removes.
- [[Drift Detection for Derived Data]] — Finding what disagrees after a restore.
- [[Idempotency and Exactly-Once Effects]] — Reissued keys after a restore.
- [[Crash Consistency]] — Making archived files actually durable.
- [[End-to-End Data Integrity]] — Checksums from write to restore.
- [[Silent Data Corruption]] — Corruption a backup can preserve.
- [[Lost-Write Detection]] — Planned: writes acknowledged but never stored.
- [[Object Storage]] — Where backups live; versioning and locks.
- [[Checkpointing]] — Checkpoints as the in-process cousin of backups.
- [[Fault Injection and Chaos Engineering]] — Making restore tests routine.
- [[Multi-Region Active-Active and Region Failover]] — Planned: surviving region loss without a restore.
- [[Region Recovery and Dependency Cycles]] — Planned: cold-starting a region, where restores sit on the critical path.
- [[Durability Modeling]] — What durability numbers mean, and the bug, deletion and operator risks they leave to backups.
