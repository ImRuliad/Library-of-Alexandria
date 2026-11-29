---
tags:
  - distributed-systems
  - databases
  - copy-on-write
  - branching
  - garbage-collection
  - lakehouse
status: complete
sources:
  - https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf
  - https://github.com/neondatabase/neon/blob/main/docs/pageserver-storage.md
  - https://neon.com/blog/get-page-at-lsn
  - https://neon.com/blog/pitr-deep-dive
  - https://neon.com/docs/introduction/branching
  - https://github.com/neondatabase/neon/pull/7996
  - https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html
  - https://aws.amazon.com/blogs/aws/amazon-aurora-fast-database-cloning
  - https://www.snowflake.com/en/blog/snowflake-fast-clone/
  - https://docs.snowflake.com/en/user-guide/tables-storage-considerations
  - https://docs.databricks.com/aws/en/tables/operations/clone-unity-catalog
  - https://apache.googlesource.com/iceberg/+/refs/tags/apache-iceberg-1.3.0/docs/branching-and-tagging.md
  - https://dremio.com/blog/project-nessie-transactional-catalog-for-data-lakes-with-git-like-semantics
  - https://projectnessie.org/nessie-0-102-4/gc
  - https://docs.lakefs.io/v0.86/reference/garbage-collection.html
  - https://www.businesswire.com/news/home/20260610833771/en/lakeFS-for-Agentic-AI-Isolated-Reproducible-Enterprise-Data-for-Every-Agent
  - https://www.dolthub.com/docs/architecture/storage-engine/prolly-tree/
  - https://dolthub.com/blog/2025-05-16-millions-of-versions
  - https://www.dolthub.com/blog/2023-07-19-three-way-diff-merge
  - https://www.tigerdata.com/blog/fast-zero-copy-database-forks
  - https://dev.to/xata/inside-xatastor-zfs-nvme-of-for-millions-of-postgres-databases-3h3p
  - https://xata.io/postgres-storage
  - https://xata.io/blog/xata-postgres-with-data-branching-and-pii-anonymization
  - https://www.dolthub.com/blog/2020-07-15-three-way-merge
  - https://www.securities.io/clickhouse-buys-xata-to-add-branching-to-managed-postgres/
  - https://github.com/postgres-ai/database-lab-engine
  - https://planetscale.com/docs/postgres/branching
  - https://news.sap.com/2026/05/sap-to-acquire-dremio/
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Snapshot, Clone, Branch, Tag|Snapshot, Clone, Branch, Tag]]
    - [[#Never Overwrite, Then Point|Never Overwrite, Then Point]]
    - [[#Where the Sharing Happens|Where the Sharing Happens]]
    - [[#Garbage Collection Is Reachability|Garbage Collection Is Reachability]]
    - [[#Merging Needs Logical Diffs|Merging Needs Logical Diffs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Volume Clones: Aurora, ZFS and Block Stores|Volume Clones: Aurora, ZFS and Block Stores]]
    - [[#Branches as LSN Pointers: Neon and Lakebase|Branches as LSN Pointers: Neon and Lakebase]]
    - [[#File Clones in Warehouses and Table Formats|File Clones in Warehouses and Table Formats]]
    - [[#Catalog Branches: Nessie and lakeFS|Catalog Branches: Nessie and lakeFS]]
    - [[#Mergeable Branches: Dolt and Prolly Trees|Mergeable Branches: Dolt and Prolly Trees]]
    - [[#Reference-Tracking GC Side by Side|Reference-Tracking GC Side by Side]]
    - [[#What a Branch Does Not Copy|What a Branch Does Not Copy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A zero-copy clone or branch is a new name for an existing version of the data, not a new copy of it. Creation costs a metadata write; storage grows only as the two sides diverge; and the hard part moves to garbage collection, which must now keep anything any branch, clone, tag or restore window can still reach.*

- **The trick:** storage that never overwrites data in place ([[Copy-on-Write File Systems|copy-on-write]], an LSN-versioned page store, immutable files) can describe "the database as of point X" with a pointer. A clone is that pointer made writable. Aurora's clone "points to the same set of pages as the source" and copies a page only when one side writes it ([AWS docs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)); in Lakebase "creating a branch is an O(1) metadata operation" ([Lakebase, PVLDB 2026, §3.1.4](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)).
- **Four levels to share at:** disk blocks or pages (Aurora, ZFS-based stores like Xata and DBLab, Tiger Data's Fluid Storage), a page-version log addressed by LSN (Neon, Lakebase), immutable data files under a manifest (Snowflake, Delta shallow clones, Iceberg branches), or a whole catalog of tables (Nessie, lakeFS). Dolt adds content-addressed trees so branches can also be merged.
- **The cost moves to GC.** Every branch point, tag, retention window and reader lease pins old versions. A file or page is garbage only when no live reference reaches it, the same reachability rule as a tracing [[Garbage Collection|garbage collector]] and the same horizon problem as [[MVCC and Version Garbage Collection#The Horizon|MVCC]].
- **Most database branches can't merge.** Lakebase "currently does not support merging two branches" because "reconciling divergent physical data is not well-defined" (§4.2). Merge exists where the system keeps logical diffs: Dolt (rows), Nessie and lakeFS (table pointers and objects), Iceberg (fast-forward only).
- **Now (Nov 2026):** branching is the feature agent platforms buy. Lakebase "creates and manages more than 10 million databases daily," with agents creating about 4x more than people and some hierarchies "exceeding 500 branches" (§2); ClickHouse bought Xata for its copy-on-write Postgres branching on 9 November 2026 ([Securities.io](https://www.securities.io/clickhouse-buys-xata-to-add-branching-to-managed-postgres/)).

## ***The Problem***
---
*People need many copies of a database: for tests, migrations, debugging, analytics, recovery and now for every agent run. Real copies cost time and storage in proportion to the database's size, so teams either wait hours, pay for N full copies, or test against fake data.*

| Need | With a full copy | With a zero-copy branch |
|---|---|---|
| Test a migration on production data | Restore a snapshot: an hour for 2 TB on RDS before Aurora cloning ([AWS, 2017](https://aws.amazon.com/blogs/aws/amazon-aurora-fast-database-cloning)) | A clone of any size in about the same time |
| A preview environment per pull request | N copies of the database, N times the storage | N pointers; pay only for each branch's writes |
| Recover from a bad `DELETE` at 14:02 | Restore a backup, replay logs, compare | Branch at 14:01 and read from it; Neon calls restore "less than a second, regardless of how much data is stored" ([Soto, Mar 2025](https://neon.com/blog/pitr-deep-dive)) |
| Give each AI agent a sandbox | Impossible at thousands per week | A branch per agent, discarded after seconds |
| Publish a table only after checks pass | Write to staging, then copy | Write to a branch, validate, fast-forward ([[#File Clones in Warehouses and Table Formats|Iceberg WAP]]) |

The billing difference is stark. Xata's pitch: 50 branches of a 1 TB database bill closer to 1 TB than 50 TB, because you pay for differences ([Securities.io, Nov 2026](https://www.securities.io/clickhouse-buys-xata-to-add-branching-to-managed-postgres/)). The catch is that "free" copies make old data hard to delete: every branch is a reason to keep something.

## ***Foundations***
---
*Five ideas carry the topic: the vocabulary, the never-overwrite rule that makes pointers enough, the layer at which data is shared, garbage collection as reachability, and why merging needs a logical diff.*

### Snapshot, Clone, Branch, Tag

*Products use these words loosely. The useful distinction is whether the reference can be written and whether it moves.*

| Term | Writable? | Moves? | Example |
|---|---|---|---|
| **Snapshot** | No | No | A ZFS snapshot; a Snowflake Time Travel point; an Iceberg snapshot |
| **Clone** | Yes | Its own head moves; no lineage tracked afterwards | Aurora clone; Snowflake `CREATE ... CLONE`; Delta shallow clone |
| **Branch** | Yes | Head moves; system remembers the parent and the branch point | Neon/Lakebase branch; Iceberg, Nessie, lakeFS, Dolt branches |
| **Tag** | No | No, but named and retained | Iceberg tag `EOY-2023`; Nessie tag ("an immutable branch", [Nielsen](https://dremio.com/blog/project-nessie-transactional-catalog-for-data-lakes-with-git-like-semantics)) |
| **Restore (PITR)** | Yes | A new branch at an old point | Neon and Lakebase implement PITR as branching ([Lakebase §3.5](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf); [[Backup and Point-in-Time Recovery]]) |

### Never Overwrite, Then Point

*If no write ever destroys old data, then "the database at point X" is just a root pointer to the versions that were current at X. Copying it means copying the pointer.*

[[Copy-on-Write File Systems]] show the idea at the file-system level: a snapshot is an extra root, and a block is free only when no root reaches it. Databases get the same property from three designs:

- **Copy-on-write pages:** a write allocates a new page and updates pointers (Aurora's storage, ZFS zvols).
- **A versioned log:** every change is appended with an LSN and pages are rebuilt "as of" any LSN ([[Write-Ahead Logging]], [[Cloud-Native Database Storage]]). Neon "follows a non-overwriting, copy-on-write model" where past versions stay readable ([Soto](https://neon.com/blog/pitr-deep-dive)).
- **Immutable files plus a manifest:** data files are never edited; a commit writes a new manifest ([[LSM Trees]], [[Lakehouse Table Formats]], [[Databases on Object Storage]]). Snowflake "stores data in files that are immutable," so a clone is "a new entry in the metadata store" ([Graziano, 2016](https://www.snowflake.com/en/blog/snowflake-fast-clone/)).

Branching is cheap only in systems that already pay for immutability. A classic update-in-place engine (stock PostgreSQL on a plain disk) has to copy, or borrow the property from the volume underneath it.

### Where the Sharing Happens

*The level at which two versions share storage decides what a branch can cover (one database, one table, many tables), how fine its divergence is, and whether merging is possible.*

```mermaid
flowchart TB
    subgraph L1["Catalog level (many tables)"]
        N["Nessie, lakeFS: commit = pointers to table metadata or objects"]
    end
    subgraph L2["File / manifest level (one table)"]
        F["Snowflake micro-partitions, Delta shallow clone, Iceberg refs, SlateDB"]
    end
    subgraph L3["Page-version log (one database)"]
        P["Neon / Lakebase: timeline + ancestor LSN"]
    end
    subgraph L4["Block / volume level (one database)"]
        B["Aurora pages, ZFS zvols (Xata, DBLab), Tiger Fluid Storage"]
    end
    subgraph L5["Content-addressed rows (one database, mergeable)"]
        D["Dolt prolly trees"]
    end
```

| Level | Unit shared | Divergence cost | Engine changes needed |
|---|---|---|---|
| Block / volume | Disk block or database page | One block per first write after the fork | None; Postgres "just look[s] like normal disk storage" to Fluid ([Tiger Data](https://www.tigerdata.com/blog/fast-zero-copy-database-forks)) |
| Page-version log | Layer files of page versions by key and LSN range | Only the branch's own WAL | A storage engine built around GetPage@LSN |
| Data file | Immutable file of rows (MB-sized) | Rewrite of each touched file | A table format with manifests |
| Catalog | Pointer to a table's metadata, or an object | One pointer per table changed | A catalog that versions pointers |
| Content-addressed tree | ~4 KB chunk of a sorted tree | Changed chunks plus their ancestors | A whole new storage engine (Dolt) |

### Garbage Collection Is Reachability

*Once versions are shared, nothing can be deleted just because it is old. It can be deleted only when no reference that the system promised to honour can reach it.*

Define the set of roots $R$: every branch head together with its retention window, every tag, every child branch point, and every lease held by a reader or replica. Then

$$\text{garbage}(v) \iff \forall\, r \in R:\ v \notin \text{needed}(r)$$

*In plain words: a page, layer, file or object may be deleted only if no branch, tag, retention window, child branch or reader still needs it to answer a read it is allowed to make.*

**Worked example (lakeFS-style retention, run on 31 March).** Branch `main` keeps 21 days, branch `dev` keeps 7 days ([lakeFS docs](https://docs.lakefs.io/v0.86/reference/garbage-collection.html)).

| Object | Last seen in | Reachable from a retained commit? | Result |
|---|---|---|---|
| `a.parquet` | Added on `dev` 18 Mar, deleted there 21 Mar | No (dev keeps its head as of 24 Mar and newer) | Deleted |
| `b.parquet` | Added on `main` 12 Mar, deleted 13 Mar | Yes (main keeps its head as of 10 Mar and every newer commit) | Kept |
| `c.parquet` | Deleted on `dev` 21 Mar; on `main` until 12 Mar | Yes, via `main`; "the rule with the largest number of days" wins | Kept |

The same rule hides in every system below; they differ in what counts as a root and how the "needed" set is computed: by walking pointers (lakeFS, Nessie), by LSN ranges (Neon), by ownership hand-offs (Snowflake, Aurora), or by reference counts (Btrfs, see [[Copy-on-Write File Systems#Snapshots and Clones by Reference Counting|Copy-on-Write File Systems]]).

### Merging Needs Logical Diffs

*Creating a branch is cheap everywhere. Merging two branches back is only possible where the system can say what changed in terms a user can resolve.*

A three-way merge needs a common ancestor and the two diffs from it; Dolt puts the cost at "diff(ancestor, from) + diff(ancestor, to)" ([Hoffman, Jul 2023](https://www.dolthub.com/blog/2023-07-19-three-way-diff-merge)). A page-level store has diffs, but in physical terms: page 4 changed on both sides, with different B-tree splits, index entries and MVCC headers. Lakebase draws the conclusion: merging is unsupported because "reconciling divergent physical data is not well-defined and often requires application to resolve conflicts" ([§4.2](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)). So database platforms "merge" by replaying migrations on the parent, while table catalogs merge at the granularity they version (whole tables or objects), and only Dolt merges rows and cells. Contrast [[CRDTs]], which make merges automatic by restricting the data types.

## ***How We Got Here***
---
*The idea came from file systems, reached data warehouses and cloud databases in the mid-2010s, spread to table formats and catalogs around 2021–2023, and became a headline product feature when AI agents started creating databases by the million.*

```mermaid
timeline
    title Zero-copy clones and branches
    File systems : Shadow paging, WAFL, ZFS and Btrfs snapshots and clones (see Copy-on-Write File Systems)
    2016 : Snowflake fast clone on immutable files (Mar 2016)
    2017 : Aurora fast database cloning, copy-on-write pages (Aug 2017)
    2020 : Dolt cell-level three-way merge on prolly trees (Jul 2020 post)
    2021 : Nessie Git-like catalog for data lakes (Sep 2021 write-up)
    2023 : Iceberg branches and tags in Spark SQL; Neon branches on its pageserver
    2025 : Tiger Data zero-copy forks on Fluid Storage (Oct)
    2026 : Lakebase GA (Feb) and PVLDB paper; lakeFS for Agentic AI (Jun); ClickHouse buys Xata and its ZFS-based branching (Nov)
```

- **Warehouses first.** Snowflake's 2016 post already describes clones as metadata entries over immutable files, independent once created, and clonable "as of" a past time ([Graziano](https://www.snowflake.com/en/blog/snowflake-fast-clone/)).
- **Cloud OLTP next.** Aurora's 2017 fast cloning made a clone of a 2 TB database usable in about 5 minutes, mostly instance provisioning, against about an hour for a snapshot restore, because "the time it takes to create the clone is independent of the size of the database" ([Hunt, Aug 2017](https://aws.amazon.com/blogs/aws/amazon-aurora-fast-database-cloning)).
- **Git semantics for data.** Dolt applied Git's model (branches as "named pointers to roots") to SQL tables via prolly trees ([Sehn, May 2025](https://dolthub.com/blog/2025-05-16-millions-of-versions)); Nessie and lakeFS applied it to whole data lakes; Iceberg added per-table refs and the write-audit-publish pattern.
- **Branches as the default unit of a database.** Neon built Postgres storage where "the incoming WAL on the branch is stored separately from the parent branch" and reads fall through to the parent ([Linnakangas, 2023](https://neon.com/blog/get-page-at-lsn)). With [[Serverless Databases|scale-to-zero compute]], an idle branch costs only its deltas, which is what made per-agent databases affordable.

## ***How It Works***
---
*Five families, from the simplest (share disk blocks under an unmodified engine) to the richest (content-addressed rows that can be merged). Each section gives the mechanism, then what it does to garbage collection.*

### Volume Clones: Aurora, ZFS and Block Stores

*Share pages below the database engine. The engine needs no changes, a clone covers the whole database, and nothing can be merged back.*

**Aurora.** At creation "no data is copied. Rather, the clone points to the same set of pages as the source." A write to page 1 on the source creates page 1[A] for the source only; a write to page 4 on the clone creates 4[B] for the clone only ([AWS docs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)).

```mermaid
sequenceDiagram
    participant S as Source cluster
    participant V as Shared storage volume
    participant C as Clone cluster
    Note over V: pages 1..1000 shared by S and C
    S->>V: write page 1
    V-->>S: new page 1[A] (S only); C still reads old page 1
    C->>V: write page 4
    V-->>C: new page 4[B] (C only); S still reads old page 4
    Note over V: storage grew by 2 pages; shared pages stay billed to S
```

- **Billing is ownership.** Shared pages are charged to the original. Worked example from the docs: clone a 1,000-page volume and change 100 pages on the clone; the source is billed 1,000 pages, the clone 100. Delete the source and "Aurora preserves the pages that were previously owned by the source," moving their billing to the clone, which is now billed 1,000 (100 changed + 900 shared).
- **Limits.** Up to 15 copy-on-write clones per source; the 16th is a full copy that "acts like a point-in-time recovery". Clones of clones are allowed; clones can't cross Regions.

**ZFS under Postgres.** The same idea with an open-source file system underneath an unmodified engine:

- **DBLab Engine** snapshots a Postgres data directory on ZFS (or LVM) and hands out thin clones; "cloning a 1 TiB PostgreSQL database takes just about 10 seconds," with "dozens of independent clones" per machine ([README](https://github.com/postgres-ai/database-lab-engine)).
- **Xata** exports ZFS zvols over NVMe-oF from a user-space Rust daemon, with XFS on the client so Postgres never sees ZFS; the goal was "over 100K volumes per storage node" ([Dascalescu](https://dev.to/xata/inside-xatastor-zfs-nvme-of-for-millions-of-postgres-databases-3h3p)). A new branch copies only the index of blocks and claims "about three seconds, no matter how large the parent database is" ([Xata](https://xata.io/postgres-storage)).
- **Tiger Data's Fluid Storage** is "a copy-on-write block-storage architecture" where "only pages modified after the fork-point get stored separately"; forks can start from now (minutes on busy databases), the last snapshot (up to an hour old, faster) or a timestamp ([Stratton, Beste and Hein, Oct 2025](https://www.tigerdata.com/blog/fast-zero-copy-database-forks)).

A block-level fork of a running database captures a crash-consistent image: the clone starts by running ordinary crash recovery from its [[Write-Ahead Logging|WAL]], which is why these systems need no engine changes.

### Branches as LSN Pointers: Neon and Lakebase

*Neon's storage keeps every page version keyed by LSN. A branch is a new timeline holding only a parent timeline ID and a branch LSN; reads that miss on the child fall through to the parent as of that LSN.*

**Structure.** Each project is one storage tenant; "a project starts with a root timeline, and branching or point-in-time restore (PITR) creates a new timeline under the same tenant," with all of a tenant's timelines on the same pageservers ([Lakebase §3.5](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)). The pageserver stores page versions as *image layers* ("a snapshot of all key-value pairs in a key-range at one LSN") and *delta layers* ("all changes in a key and LSN range") ([Linnakangas](https://neon.com/blog/get-page-at-lsn); layers are covered in [[Cloud-Native Database Storage]]).

```mermaid
gitGraph
    commit id: "main 100"
    commit id: "main 200"
    commit id: "main 250"
    branch child
    checkout child
    commit id: "child 260"
    commit id: "child 300"
    checkout main
    commit id: "main 300"
    commit id: "main 400"
```

**Reading on a branch (worked example from Neon's design doc).** A child branch is created at LSN 250, and the child later writes the `orders` table. A read of an `orders` page at LSN 275 on the child ([pageserver-storage.md](https://github.com/neondatabase/neon/blob/main/docs/pageserver-storage.md)):

1. Look in the child's own layers: `child/orders_250_300` holds the child's changes after the fork.
2. Replaying them needs the page as of LSN 250, which the child doesn't have, so the pageserver "will recurse to look into the parent 'main' branch".
3. On `main` it reads `main/orders_200` (image at 200) and `main/orders_200_300` (deltas). "The page versions between 250-300 in the 'main/orders_200_300' file are ignored when operating on the child branch."
4. A table the child never touched (`customers`) has no child file at all; every read goes to the parent.

The lookup must cap its LSN at the branch point when it descends; a bug fix set "the current search lsn to the min between the requested LSN and the ancestor lsn" because the old code could return a parent page newer than the fork ([PR #7412](https://github.com/neondatabase/neon/pull/7412)).

**Creating a branch.** It is "an O(1) metadata operation" that writes one remote file with the new timeline IDs (§3.1.4, §7.1). The branch LSN must lie inside the parent's PITR window, at a point where every page can be rebuilt; any transaction not committed by then "is treated identically to an in-flight transaction during crash recovery," so its changes don't appear in the child (§4.2). Neon also copies sequences at their current values, so parent and child can hand out the same IDs ([Neon docs](https://neon.com/docs/introduction/branching); [[Global ID Generation]]).

**GC with children (worked example).** Retention is an LSN horizon behind each branch tip, plus whatever children need. In the doc's example, `main` ends at LSN 525 with a horizon of 150, so the GC horizon is 375; a child was branched at LSN 150 ([pageserver-storage.md](https://github.com/neondatabase/neon/blob/main/docs/pageserver-storage.md)).

| `main` file | Older than horizon 375? | Needed by | Result |
|---|---|---|---|
| `orders_100`, `orders_100_200` | Yes | Child at LSN 150 (image 100 + deltas to 150) | **Kept** |
| `orders_200`, `orders_200_300` | Yes | Nobody: `main` rebuilds from `orders_300` onward | Deleted |
| `orders_300` … `orders_500` | No | `main`'s window | Kept |
| `customers_200` | Yes | Last version of that table | Kept |

The doc marks an optimization as unimplemented: once the child writes its own newer image of `orders`, the parent's old files aren't needed, but GC "will currently keep the file on the 'main' branch anyway, for as long as the child branch exists." Readers that aren't branches pin history with *leases*: a pageserver keeps "a in-memory mapping of LSN to lease expiration time" and blocks GC past it, "similar to how we use `retain_lsns`" (the branch points) ([PR #7996](https://github.com/neondatabase/neon/pull/7996)); Lakebase's static replicas use the same lease mechanism (§4.7.2; compare [[Leases and Fencing]]).

**What deep trees cost.** "Deep branch hierarchies therefore hurt read performance, since a read spans more timelines" (§4.3). The remedy is *detach*: "instantaneous and a metadata operation," after which the pageserver copies the ancestor's data into the branch in the background and the branch can become a root (§4.2). Across production, Lakebase reports "≈7x space amplification", which the authors call "inherently an overestimate" (§4.3.1). Branches can't be merged; Neon offers "reset from parent" instead, which brings a child back to its parent's latest state ([Neon docs](https://neon.com/docs/introduction/branching)).

### File Clones in Warehouses and Table Formats

*When a table is a list of immutable files, a clone is a second list pointing at the same files. The interesting engineering is who is billed for shared files and how vacuum avoids deleting a file another table still lists.*

**Snowflake clones.** A new clone "utilizes no data storage because it shares all the existing micro-partitions of the original table"; later DML on either side creates micro-partitions "owned exclusively" by that table ([Snowflake docs](https://docs.snowflake.com/en/user-guide/tables-storage-considerations)).

- **Clone groups.** Every table has an `ID` and a `CLONE_GROUP_ID` (equal when it has no clones). Shared micro-partitions are "owned by the oldest table in the clone group"; bytes a table owns only for its clones show up as `RETAINED_FOR_CLONE_BYTES`.
- **Worked example.** T1 is cloned to T2, T2 to T3. If T2 is dropped while T2 and T3 share micro-partitions, "the micro-partitions that were previously owned by T2 are transferred to T3 when the Time Travel retention period expires," before T2's data would enter Fail-safe. Storage is charged in Active, Time Travel and Fail-safe alike, so a forgotten clone keeps paying for data its source deleted long ago.

**Delta shallow clones.** A shallow clone gets its own Delta log pointing at the source's data files, "without copying the underlying data files" ([Databricks docs](https://docs.databricks.com/aws/en/tables/operations/clone-unity-catalog)). Plain `VACUUM` reads only one table's log, so a shallow clone outside a catalog can lose files when its source is vacuumed. Unity Catalog makes vacuum clone-aware: Databricks "reads the shallow clone's Delta log to verify which base table data files the clone still references," and "running VACUUM on the source of a shallow clone doesn't break the cloned table". A dropped clone keeps its link for 7 days for `UNDROP`; dropping a base table with clones may be refused, and `DROP TABLE ... FORCE` leaves the clones failing on reads.

**Iceberg branches and tags.** "Iceberg supports branches and tags which are named references to snapshots with their own independent lifecycles" ([Iceberg docs](https://apache.googlesource.com/iceberg/+/refs/tags/apache-iceberg-1.3.0/docs/branching-and-tagging.md)). Refs live in the table metadata file ([[Lakehouse Table Formats]]), and `expireSnapshots` honours each ref's retention:

```sql
-- keep year-end forever, month-ends 6 months
ALTER TABLE prod.db.table CREATE TAG 'EOY-2023' AS OF VERSION 365;
ALTER TABLE prod.db.table CREATE TAG 'EOM-01' AS OF VERSION 30 RETAIN 180 DAYS;
-- a scratch branch kept 7 days with its latest 2 snapshots
ALTER TABLE prod.db.table CREATE BRANCH test-branch RETAIN 7 DAYS WITH RETENTION 2 SNAPSHOTS;
```

Write-audit-publish (WAP) uses a branch as a staging area: enable `write.wap.enabled`, write to `audit-branch` (writes are "independent from the main table history"), validate, then `fastForward("main", "audit-branch")`; the branch ref goes away when `expireSnapshots` runs after its retention (ibid.). Fast-forward is the only merge: it works only if `main` hasn't moved.

**Engines on object storage.** SlateDB clones and checkpoints and RocksDB-Cloud's zero-copy clones use the same manifest-over-immutable-files approach at the key-value level ([[Databases on Object Storage#Readers, Checkpoints, Clones and Branches|Databases on Object Storage]]).

### Catalog Branches: Nessie and lakeFS

*A branch over a whole lake: one commit can change many tables or files at once, merges move whole pointers, and GC has to walk every reference in the repository because no single table knows who else uses its files.*

**Nessie** versions the catalog: a commit atomically moves one or more tables' metadata pointers, so "all tables and rows will appear or none of them will appear"; a branch is "an ordered list of commits," a tag is immutable, and work on an `etl` branch reaches `main` by merge or cherry-pick ([Nielsen, Sep 2021](https://dremio.com/blog/project-nessie-transactional-catalog-for-data-lakes-with-git-like-semantics)). Because a data file may be listed by a table's snapshots on several branches, deleting it needs a repository-wide view. Nessie GC is "a tool to clean up orphaned files in a Nessie repository" with two phases ([Nessie docs](https://projectnessie.org/nessie-0-102-4/gc)):

1. **Mark live** walks every Nessie reference (in parallel) and records the live content set in a JDBC database. Cutoff policies per reference say how much history is live: a number of commits, a duration, an instant, or `NONE` (everything live).
2. **Sweep** ("expire-files + delete-orphan-files") checks candidates against the live set via a Bloom filter (configurable false-positive rate, so errors fall on the side of keeping a file), never deletes files newer than the live set's creation, and can defer deletes for inspection.

**lakeFS** versions objects under a repository like Git: commits, branches and merges over files in [[Object Storage]]. GC uses per-branch retention ([lakeFS docs](https://docs.lakefs.io/v0.86/reference/garbage-collection.html)):

```json
{
  "default_retention_days": 14,
  "branches": [
    {"branch_id": "main", "retention_days": 21},
    {"branch_id": "dev", "retention_days": 7}
  ]
}
```

- For each branch, GC keeps the head as of *retention days ago* and every newer commit; anything reachable from them stays. An object on several branches follows "the rule with the largest number of days" and is hard-deleted "only after the retention period has ended for all relevant branches" ([[#Garbage Collection Is Reachability|worked example above]]).
- "The GC job does not remove any commits": old commits remain, but reading a collected object returns HTTP 410 Gone. An old, forgotten branch blocks deletion everywhere it reaches, which is why lakeFS tells users to delete stale branches.

### Mergeable Branches: Dolt and Prolly Trees

*Dolt stores each table as a content-addressed tree whose shape depends only on its contents. Two versions then share every unchanged chunk, diffs cost time proportional to the change, and three-way merges become practical.*

A prolly ("probabilistic B-") tree sorts rows by key and cuts chunk boundaries where a rolling hash falls below a target, so "no matter which order you insert, update, or delete values, the Prolly tree is the same" ([Dolt docs](https://www.dolthub.com/docs/architecture/storage-engine/prolly-tree/)). Chunks are addressed by hash, so identical chunks are stored once; "if the hash of the root chunk is the same the entire subtree is the same", so diff walks down only where hashes differ.

**Worked example.** Dolt targets chunks of about 4 KB, so a one-byte change moves a chunk boundary with probability about $1/4096 \approx 0.02\%$ (ibid.). Updating one row in a 10-million-row table therefore rewrites one leaf chunk and the few chunks on its path to the root; the other version still shares every other chunk, and a diff between the two touches only that path.

- **Branches** are "named pointers to roots," and "branch diff and merge do not scale with the number of branches" ([Sehn](https://dolthub.com/blog/2025-05-16-millions-of-versions)).
- **Merge** is three-way from the common ancestor at cost $|\text{diff}(a, \text{from})| + |\text{diff}(a, \text{to})|$. Some schema changes auto-merge (adding an enum value), "but conflicting type changes in both branches are not auto-mergeable"; constraint violations land in a system table, and foreign-key validation can force extra reads of lookup tables ([Hoffman](https://www.dolthub.com/blog/2023-07-19-three-way-diff-merge)).

The price is a storage engine built for versioning rather than OLTP speed: you adopt Dolt, you don't bolt it onto Postgres.

### Reference-Tracking GC Side by Side

*Every system answers the same question, "what still needs this?", with a different root set and a different way of computing reachability.*

| System | Roots that pin data | How "needed" is computed | Known sharp edge |
|---|---|---|---|
| Aurora | Every cluster volume sharing a page | Page ownership, reassigned on delete | Deleting a source can raise clones' bills |
| Neon / Lakebase | Branch tips + PITR window, child branch LSNs, leases | LSN ranges per layer file | Parent keeps old layers as long as the child exists; ≈7x space amplification |
| Snowflake | Tables in a clone group, Time Travel, Fail-safe | Ownership by oldest table, transferred after Time Travel | `RETAINED_FOR_CLONE_BYTES` grows silently |
| Delta (Unity Catalog) | Source log and all shallow clones' logs | Clone-aware VACUUM reads every clone's log | Outside the catalog, vacuum can break clones |
| Iceberg | Branches and tags with per-ref retention | `expireSnapshots` per table | Files shared across tables or catalog branches are invisible to it |
| Nessie | Every reference with cutoff policies | Mark live across all refs, then sweep with a Bloom filter | Needs its own GC, not per-table maintenance |
| lakeFS | Each branch's head N days ago and newer | Reachability from retained commits | Stale branches block deletion |
| Dolt | Branch and tag roots, working sets | Chunk reachability from roots | A whole new engine |

### What a Branch Does Not Copy

*A branch copies data, not the world around it. Several products called "branching" copy less than the word suggests.*

- **Not always data.** A PlanetScale Postgres branch made from the Branches page is an empty database: "This method does not include schema or data." Restoring from a backup copies both, at the parent's size and cost, and "there's currently no automated way to merge schema changes between PlanetScale Postgres branches" ([PlanetScale docs](https://planetscale.com/docs/postgres/branching)). It is a separate database, not a zero-copy fork.
- **Not identity.** Copied sequences mean parent and child can mint the same IDs; data written in both and later combined will collide ([[Global ID Generation]]).
- **Not side effects.** A branch of production carries production's personal data; Neon offers schema-only branches and Xata pairs branching with PII anonymization for that reason ([Neon docs](https://neon.com/docs/introduction/branching); [Xata](https://xata.io/blog/xata-postgres-with-data-branching-and-pii-anonymization)). Outbound integrations ([[Change Data Capture]] slots, cron jobs, webhooks) are not part of the data and must be thought about separately.
- **Not compute.** The branch needs its own compute and caches; on Neon, "creating a branch does not increase load on the parent branch" ([Neon docs](https://neon.com/docs/introduction/branching)), but the first queries on a new branch read from the page tier with cold caches ([[Serverless Databases]]).

## ***Where It Is Now***
---
*As of late November 2026, zero-copy branching is table stakes for Postgres platforms aimed at agents, the vendors who build it are being bought, and lake-level branching has repositioned around agent sandboxes and governance.*

- **Agents are the workload.** Lakebase creates and manages "more than 10 million databases daily," agents create about 4x more databases than people, many instances live under 10 seconds, and "many production databases have deep branching hierarchies, some exceeding 500 branches" ([Lakebase, PVLDB 19(12), 2026, §2](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)). Neon's history window runs from 6 hours (Free) to 30 days (Scale) ([Neon docs](https://neon.com/docs/introduction/branching)).
- **Consolidation around branching.** ClickHouse announced it had acquired Xata and made its Managed Postgres GA on 9 November 2026; Xata branches multi-terabyte databases "in around three seconds", wakes idle ones in about a second, and customers create thousands of branches a week ([Securities.io, 10 Nov 2026](https://www.securities.io/clickhouse-buys-xata-to-add-branching-to-managed-postgres/)). This follows Databricks–Neon (Lakebase) and Tiger Data's agent-oriented forks ([[Serverless Databases#Where It Is Now|Serverless Databases]]).
- **Lakes pivot to agent sandboxes.** lakeFS for Agentic AI (June 2026) gives "every agent ... its own zero-copy data branch" with branch-scoped credentials, and merges into production "only after pre-merge validations pass" ([Business Wire](https://www.businesswire.com/news/home/20260610833771/en/lakeFS-for-Agentic-AI-Isolated-Reproducible-Enterprise-Data-for-Every-Agent)).
- **Catalog gravity moves to Polaris.** SAP agreed in May 2026 to buy Dremio, the company behind Nessie, and plans "a universal, open catalog built on Apache Polaris"; the announcement doesn't mention Nessie ([SAP](https://news.sap.com/2026/05/sap-to-acquire-dremio/)). Catalog-level branching for Iceberg is likely to follow whatever the REST catalog ecosystem standardizes, rather than Nessie's own API (inference, not announced).
- **The open research questions are GC and depth, not creation.** The Lakebase paper names deep hierarchies as a read-performance problem, recommends detaching a branch and "promoting it to the root" after an agent finishes, and reports ≈7x space amplification (§4.3). Merging database branches remains unsupported in every Postgres branching product checked here.

## ***Trade-offs & Open Problems***
---
*Branches make copies free and deletion hard. The open questions are how to garbage-collect at agent scale, how to keep deep branch trees fast, and whether database branches can ever merge.*

| Choice | Gains | Costs |
|---|---|---|
| Block-level CoW under an unmodified engine | Any engine, no code changes; whole-database clones | No merge; crash-consistent images; storage tier must handle millions of volumes |
| LSN-pointer branches | O(1) creation; PITR and branching are one mechanism | Reads recurse through ancestors; parent keeps layers for children; ≈7x space amplification |
| File-level clones | Simple; matches immutable-file formats | GC must read every clone's manifest; ownership and billing get subtle |
| Catalog branches | Multi-table atomic commits and merges | Repository-wide GC; per-table maintenance becomes unsafe |
| Content-addressed trees | Real three-way merges; diffs proportional to change | A specialized engine; OLTP performance below mainstream engines |

**Open problems**

- **GC at agent scale.** Every abandoned agent branch pins its parent's history. Expiry policies (Neon's branch expiration, lakeFS's retention, Iceberg's `RETAIN`) help, but deciding safely that nobody still needs a branch is a liveness question about people and agents, not just pointers ([[MVCC and Version Garbage Collection]]).
- **Deep hierarchies.** A read on a branch 500 levels deep may consult many timelines. Detach-and-promote fixes one branch at the price of copying data; flattening policies that run automatically are not described publicly.
- **Parent pins the child's past.** Neon's unimplemented optimization (drop parent layers once the child has its own image) shows how coarse branch-aware GC still is; per-key tracking is more precise but more metadata.
- **Merge for real databases.** Physical diffs can't be merged; logical diffs need either a versioned engine (Dolt) or reconstructing changes from the WAL as in [[Change Data Capture]]. Today teams merge schema by replaying migrations and rarely merge data at all.
- **Side effects and secrets.** A branch of production copies personal data, credentials embedded in tables and pending jobs. Masking at branch time and branch-scoped credentials (lakeFS) are early answers.
- **Cross-system consistency.** A branch of the database does not branch the object store, the queue or the cache that hold the rest of the application's state. Agent sandboxes want a branch of the whole system; nothing does that yet.

## ***Resources***
---
*Read the Lakebase paper for the most complete design of LSN-pointer branches and their costs, Neon's pageserver doc for the GC worked example, the Aurora and Snowflake docs for ownership-based billing, and the Nessie, lakeFS and Dolt docs for branches you can merge.*

**Papers**
- [Lakebase: Serverless Postgres over Open Lake Storage](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf): Dange, Dragus, Ghodsi, …, Pandis, Shamgunov, …, Xin, Zaharia (Databricks), PVLDB 19(12), 2026.

**Design docs and engineering posts**
- [Neon pageserver storage design](https://github.com/neondatabase/neon/blob/main/docs/pageserver-storage.md): branch read path and branch-aware GC with worked examples.
- [Deep dive into Neon storage engine](https://neon.com/blog/get-page-at-lsn): Heikki Linnakangas, 2023.
- [A Deep Dive Into Neon's Instant PITR](https://neon.com/blog/pitr-deep-dive): Carlota Soto, Mar 2025.
- [Neon branching](https://neon.com/docs/introduction/branching): Neon docs, checked Nov 2026.
- [Neon PR #7996 (LSN leases)](https://github.com/neondatabase/neon/pull/7996) and [PR #7412 (ancestor LSN cap)](https://github.com/neondatabase/neon/pull/7412).
- [Cloning a volume for an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html): AWS docs; [Amazon Aurora fast database cloning](https://aws.amazon.com/blogs/aws/amazon-aurora-fast-database-cloning), Randall Hunt, Aug 2017.
- [Snowflake Fast Clone](https://www.snowflake.com/en/blog/snowflake-fast-clone/): Kent Graziano, Mar 2016; [Data storage considerations](https://docs.snowflake.com/en/user-guide/tables-storage-considerations): Snowflake docs.
- [Shallow clone for Unity Catalog tables](https://docs.databricks.com/aws/en/tables/operations/clone-unity-catalog): Databricks docs.
- [Branching and Tagging](https://apache.googlesource.com/iceberg/+/refs/tags/apache-iceberg-1.3.0/docs/branching-and-tagging.md): Apache Iceberg docs (1.3.0).
- [Project Nessie: Transactional Catalog for Data Lakes with Git-like semantics](https://dremio.com/blog/project-nessie-transactional-catalog-for-data-lakes-with-git-like-semantics): Dave Nielsen, Sep 2021; [Nessie GC](https://projectnessie.org/nessie-0-102-4/gc): Nessie docs.
- [lakeFS garbage collection](https://docs.lakefs.io/v0.86/reference/garbage-collection.html): lakeFS docs (v0.86).
- [Prolly Trees](https://www.dolthub.com/docs/architecture/storage-engine/prolly-tree/): Dolt docs; [How Dolt Scales to Millions of Versions, Branches, and Rows](https://dolthub.com/blog/2025-05-16-millions-of-versions), Tim Sehn, May 2025; [Data Merge is Different](https://www.dolthub.com/blog/2023-07-19-three-way-diff-merge), Max Hoffman, Jul 2023; [Cell-level Three-way Merge in Dolt](https://www.dolthub.com/blog/2020-07-15-three-way-merge), Jul 2020.
- [Fast, Zero-Copy Database Forks](https://www.tigerdata.com/blog/fast-zero-copy-database-forks): Tiger Data, Oct 2025.
- [Inside Xatastor: ZFS + NVMe-oF for millions of Postgres databases](https://dev.to/xata/inside-xatastor-zfs-nvme-of-for-millions-of-postgres-databases-3h3p): Claudiu Dascalescu; [Xata Postgres storage](https://xata.io/postgres-storage).
- [DBLab Engine](https://github.com/postgres-ai/database-lab-engine): Postgres.ai, thin clones on ZFS or LVM.
- [PlanetScale Postgres branching](https://planetscale.com/docs/postgres/branching): PlanetScale docs, a contrast case.

**News**
- [ClickHouse buys Xata to add branching to managed Postgres](https://www.securities.io/clickhouse-buys-xata-to-add-branching-to-managed-postgres/): Nov 2026.
- [lakeFS for Agentic AI](https://www.businesswire.com/news/home/20260610833771/en/lakeFS-for-Agentic-AI-Isolated-Reproducible-Enterprise-Data-for-Every-Agent): Jun 2026.
- [SAP to acquire Dremio](https://news.sap.com/2026/05/sap-to-acquire-dremio/): May 2026.

## ***Related Notes***
---
*The notes this one builds on (storage that never overwrites) and the ones that share its garbage-collection problem.*

- [[Serverless Databases]] — Scale-to-zero compute that makes an idle branch cost only its deltas; branching for agents.
- [[Cloud-Native Database Storage]] — The log and page tiers, and Neon's image and delta layers, that branches point into.
- [[Databases on Object Storage]] — SlateDB and RocksDB-Cloud clones and checkpoints as manifests over immutable files.
- [[Lakehouse Table Formats]] — Iceberg and Delta metadata where refs and shallow clones live.
- [[MVCC and Version Garbage Collection]] — The same horizon problem: old versions held alive by the oldest reader.
- [[Copy-on-Write File Systems]] — Snapshots and clones by reference counting and birth times (Operating Systems area).
- [[Garbage Collection]] — Tracing reachability from roots, the model behind every branch-aware GC (Compilers area).
- [[Write-Ahead Logging]] — LSNs, and why a block-level fork starts with crash recovery.
- [[LSM Trees]] — Immutable files and compaction under most of these stores.
- [[Object Storage]] — Where lakeFS, Nessie-managed tables and Lakebase layers live.
- [[Leases and Fencing]] — Leases that pin history for readers and replicas.
- [[CRDTs]] — Merging made automatic by restricting data types, the opposite bet from Dolt.
- [[Change Data Capture]] — Logical change streams, a possible route to merging database branches.
- [[Backup and Point-in-Time Recovery]] — Planned: PITR windows and restore, which Neon and Lakebase implement as branches.
- [[Global ID Generation]] — Why copied sequences collide across branches, and which ID schemes survive a copy.
- [[Online Schema Change]] — Running the migration you tested on a branch against production without downtime.
