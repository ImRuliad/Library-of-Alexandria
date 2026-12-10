---
tags:
  - distributed-systems
  - cloud-databases
  - disaggregation
  - storage
  - write-ahead-logging
status: draft
sources:
  - https://pdos.csail.mit.edu/6.824/papers/aurora.pdf
  - https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf
  - https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf
  - https://learn.microsoft.com/en-us/azure/azure-sql/database/hyperscale-architecture
  - https://arxiv.org/abs/2412.02792
  - https://arxiv.org/abs/2506.20010
  - https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/
  - https://neon.com/docs/introduction/architecture-overview
  - https://neon.com/blog/get-page-at-lsn
  - https://neon.com/blog/how-we-scale-an-open-source-multi-tenant-storage-engine-for-postgres-written-rust
  - https://github.com/neondatabase/neon/pull/7708
  - https://neon.com/blog/turning-off-fpw-for-faster-writes
  - https://neon.com/blog/improving-lakebase-compute-cache-part-1
  - https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage
  - https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era
  - https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351
  - https://learn.microsoft.com/azure/horizondb/overview
  - https://www.theregister.com/2025/11/19/microsoft_azure_horizondb/
  - https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-aurora-postgresql-database-clusters-256-tib-storage-volume/
  - https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf
  - https://arxiv.org/abs/2610.33306
  - https://planetscale.com/blog/io-devices-and-latency
  - https://github.com/neondatabase/neon/blob/main/docs/core_changes.md
  - https://jepsen.io/analyses
  - https://support.huaweicloud.com/intl/en-us/productdesc-taurusdb/introduction.html
  - https://muratbuffalo.blogspot.com/2022/03/amazon-aurora-design-considerations-and.html
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Pages, LSNs and the Page LSN|Pages, LSNs and the Page LSN]]
    - [[#Redo Is a Function|Redo Is a Function]]
    - [[#Three Jobs a Storage Tier Can Take Over|Three Jobs a Storage Tier Can Take Over]]
    - [[#Durability Is Not Availability|Durability Is Not Availability]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
    - [[#The Write Path: Making the Log Durable|The Write Path: Making the Log Durable]]
    - [[#Aurora's Consistency Points, Worked Through|Aurora's Consistency Points, Worked Through]]
    - [[#The Read Path: GetPage@LSN|The Read Path: GetPage@LSN]]
    - [[#Which LSN to Ask For|Which LSN to Ask For]]
    - [[#Materializing Pages|Materializing Pages]]
    - [[#Partitioning the Page Tier|Partitioning the Page Tier]]
    - [[#Read Replicas Without Copies|Read Replicas Without Copies]]
    - [[#Recovery and Membership Without Consensus|Recovery and Membership Without Consensus]]
    - [[#Caches Decide the Performance|Caches Decide the Performance]]
    - [[#Pushing Work Down to Storage|Pushing Work Down to Storage]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Cloud-native OLTP databases keep the familiar single-writer engine (MySQL, PostgreSQL, SQL Server) but replace its local disk with a storage service that understands the write-ahead log. Compute sends only log records; storage makes them durable, turns them into pages, and hands any page back "as of" a log position. This note goes inside that storage tier; the broader compute/storage split is in [[Disaggregated Systems]].*

- **The move:** the engine stops writing data pages. It writes [[Write-Ahead Logging|WAL]] (redo) records to a durable log tier and, on a buffer-pool miss, asks a page tier for page $p$ at log position $L$, a call usually written **GetPage@LSN**. Aurora put it as "the log is the database" ([Verbitski et al., SIGMOD 2017, §3.2](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)).
- **Two families:** Aurora keeps log and pages on the same storage nodes, six copies per 10 GB segment with 4-of-6 write quorums. Socrates (Azure SQL Hyperscale), Taurus (Huawei), Neon/Lakebase, AlloyDB and Azure HorizonDB split a small, fast **log tier** for durability from a large **page tier** for serving pages, which Socrates calls separating "availability from durability" ([Antonopoulos et al., SIGMOD 2019, §6](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **What it buys:** fewer full copies, no checkpoints or full-page writes on the primary, crash recovery in seconds, read replicas that share one copy of the data, and storage that grows independently of compute (to 128 TB in Hyperscale and 256 TiB in Aurora).
- **What it costs:** every cache miss is a network round trip, which may also wait for log replay; a SIGMOD 2024 study measured 16.4x slower reads and 17.9x slower writes for a naive remote-disk design before log shipping and caching won most of it back ([Pang and Wang, §5.1](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf)). Writes still go through one primary.
- **Now (Nov 2026):** Azure HorizonDB (in preview) brings the Socrates design to PostgreSQL with WAL servers, page servers and a WAL filtering service ([Prout, Sep 2026](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351)); Lakebase (Neon under Databricks) reports that only about 1 in 28 million page reads reaches object storage ([Soto, Nov 2026](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage)) and turned off PostgreSQL full-page writes fleet-wide, cutting WAL per transaction by 94% ([Wein and Lazar, May 2026](https://neon.com/blog/turning-off-fpw-for-faster-writes)); research is pushing index traversal into storage (Nemo, SIGMOD Dec 2026).

## ***The Problem***
---
*A traditional database on network-attached disks writes the same change several times, across the network, and then copies it again for every replica. The page, not the change, is what crosses the wire.*

Take MySQL on network block storage with a synchronous standby in another zone, the setup Aurora's paper uses as its baseline. For one update the primary writes a redo log record, a binlog record, the modified data page, a second copy of that page to the doublewrite buffer (to survive [[Write-Ahead Logging#Torn Pages|torn pages]]), and metadata files, and each of those is mirrored by the block storage and again by the standby ([Verbitski et al., §3.1, Figure 2](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)). Much of that is the same information in different forms, and several of the steps are sequential and synchronous, so latencies add up and one slow disk stalls the commit.

Four problems follow:

| Problem | Why it hurts in a cloud | Where the cloud-native design answers it |
|---|---|---|
| **Write amplification over the network** | Network bandwidth and per-I/O latency, not disk speed, become the limit ([Verbitski et al., §1](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)) | [[#The Write Path: Making the Log Durable|Ship only log records]] |
| **Every replica is a full copy** | Adding a read replica means copying terabytes and paying for them again | [[#Read Replicas Without Copies|Replicas share the storage]] |
| **Recovery replays from a checkpoint** | Checkpoints trade foreground I/O for recovery time; a crash still means minutes of replay | [[#Recovery and Membership Without Consensus|Storage replays continuously]] |
| **Storage size is tied to one machine** | A single instance's disks cap database size; resizing means migration | [[#Partitioning the Page Tier|Partition pages across many servers]] |

The page-based engine on top doesn't change: B-trees, buffer pool, MVCC, query execution all stay. What changes is the contract below the buffer pool.

## ***Foundations***
---
*Four ideas make the whole design work: every page carries the log position of its last change, redo is deterministic so storage can apply it without the engine, a storage service can take over up to three separate jobs, and durability and availability can be bought separately.*

### Pages, LSNs and the Page LSN

*The log sequence number (LSN) is a position in the WAL. Each page remembers the LSN of the last record that changed it, which is what lets anyone decide whether a page is up to date.*

- **LSN:** a monotonically increasing position in the log (in PostgreSQL, a byte offset). See [[Write-Ahead Logging#LSNs|Write-Ahead Logging]].
- **Page LSN:** stored in each page's header; the LSN of the newest log record already applied to it.
- **Page version:** "page 42 as of LSN 1050" means page 42 with every log record for page 42 up to LSN 1050 applied, and none after.

A page with page LSN 900, plus all log records for that page with LSNs in $(900, 1050]$, determines page 42 at LSN 1050 exactly. That is the only fact a page server needs.

### Redo Is a Function

*A redo record says exactly what to do to one page. Applying the same records in the same order to the same starting page always gives the same result, so any machine that understands the record format can build pages.*

$$
\text{page}_{L}(p) \;=\; \text{apply}\big(\text{page}_{L_0}(p),\; \langle r \in \text{log} : r.\text{page} = p,\; L_0 < r.\text{lsn} \le L \rangle\big)
$$

*In words:* the version of page $p$ at LSN $L$ is an older image of $p$ (at $L_0$) with every later redo record for $p$, up to $L$, applied in LSN order. *Example:* page 42's last image is at LSN 900; records 930 (insert key 17), 1010 (update key 17) and 1100 (delete key 9) touch it. Page 42 at LSN 1050 is the image plus 930 and 1010; record 1100 is ignored because it is after 1050.

This is why storage can be "database-aware": the Aurora, Taurus and AlloyDB storage nodes run the engine's redo code, and Neon's pageservers run a special PostgreSQL "WAL redo process" ([Neon core changes doc](https://github.com/neondatabase/neon/blob/main/docs/core_changes.md)). It is also why each design ties its storage service to one engine's log format.

### Three Jobs a Storage Tier Can Take Over

*A conventional storage device does one job: keep bytes. A cloud-native storage service can take three jobs off the database server, and the designs differ mainly in how they divide them.*

1. **Make the log durable.** Commit means the log record is safely replicated.
2. **Materialize pages.** Apply log records to pages in the background, keep enough history to serve old versions, and garbage-collect the rest (see [[MVCC and Version Garbage Collection]]).
3. **Serve pages at a version.** Answer GetPage@LSN quickly, from a cache close to the data.

Aurora's storage nodes do all three on the same machines. Socrates, Taurus, Neon, AlloyDB and HorizonDB give job 1 to a log tier and jobs 2 and 3 to a page tier. Moving checkpoints, backups and crash recovery out of the engine falls out of jobs 1 and 2: Aurora lists "redo logging, durable storage, crash recovery, and backup/restore" as what moved out ([Verbitski et al., §1](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)).

### Durability Is Not Availability

*Durability means a committed change can never be lost. Availability means a page can be served right now. A log can be small, fast and highly durable; pages need lots of space but can be rebuilt from the log, so they need fewer, cheaper copies.*

- **The log** is small (a sliding window of recent changes) and on the commit path, so it deserves the fastest, most replicated storage.
- **Pages** are big (the whole database), but any page can be rebuilt from an older image plus the log, so losing a page server costs time, not data.

Socrates states it as the novel feature: "it separates availability from durability" (§6); its result was 2 copies of data plus backup instead of 4, with sub-0.5 ms commits (Table 1). Taurus "takes these ideas further by using different replication and consistency techniques for logs and pages" ([Depoutovitch et al., SIGMOD 2020, §2](https://arxiv.org/abs/2412.02792)): logs need three acknowledgements from any three log stores, pages are eventually consistent among their three replicas. Aurora, by contrast, puts both on the same quorum-replicated segment and pays six copies for it.

## ***How We Got Here***
---
*Aurora showed the log could replace the page on the wire; the next wave split the log into its own tier and brought the design to PostgreSQL, open source and object storage. The 2025 and 2026 work is about cutting what remains: full-page writes, cache misses and page-sized transfers.*

```mermaid
timeline
    title Cloud-native database storage
    2017 : Aurora at SIGMOD, the log is the database
    2018 : Aurora avoids consensus for I/O, commits and membership
    2019 : Socrates at SIGMOD, separate log tier and page servers
    2020 : Taurus at SIGMOD, log stores and page stores replicated differently
    2022 : AlloyDB announced, log processing service
         : Neon pageservers on object storage
    2024 : Neon shards pageservers into 256 MiB stripes
         : SIGMOD study measures each design principle
    2025 : Aurora volumes to 256 TiB
         : Databricks agrees to buy Neon
         : Azure HorizonDB announced
    2026 : Lakebase turns off full-page writes fleet-wide
         : HorizonDB storage design published
         : Nemo pushes index traversal into storage
```

- **Aurora (2017).** Built from MySQL; only redo crosses the network, storage nodes apply it, and the instance has no checkpoints ([Verbitski et al.](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)). The 2018 follow-up explained how commits, reads, recovery and membership changes work without running a consensus protocol on each I/O ([Verbitski et al., SIGMOD 2018](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)); Murat Demirbas's review covers both ([Demirbas, Mar 2022](https://muratbuffalo.blogspot.com/2022/03/amazon-aurora-design-considerations-and.html)).
- **Socrates (2019).** SQL Server's cloud rewrite: a landing zone for log durability, XLOG to spread the log, page servers per partition, and Azure Storage for long-term pages and log ([Antonopoulos et al.](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)). It ships as Azure SQL Database Hyperscale.
- **Taurus (2020).** Huawei's MySQL-based design with log stores and page stores, three copies each, and a storage abstraction layer (SAL) linked into the engine ([Depoutovitch et al.](https://arxiv.org/abs/2412.02792)).
- **AlloyDB and Neon (2022).** Two PostgreSQL versions. AlloyDB writes WAL to regional log storage and a log processing service builds blocks in each of three zones ([Murthy and Goindi, May 2022](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/)). Neon, open source, puts WAL on Paxos-replicated safekeepers and builds an LSM of page versions on pageservers backed by object storage ([Neon docs](https://neon.com/docs/introduction/architecture-overview)).
- **Scale and measurement (2024 to 2025).** Neon sharded its pageservers ([Spray and Chebri, Apr 2024](https://neon.com/blog/how-we-scale-an-open-source-multi-tenant-storage-engine-for-postgres-written-rust)); Pang and Wang built an open-source testbed to measure each principle on its own ([SIGMOD 2024](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf)); Aurora doubled its volume limit to 256 TiB ([AWS, Jul 2025](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-aurora-postgresql-database-clusters-256-tib-storage-volume/)); Microsoft announced Azure HorizonDB ([The Register, Nov 2025](https://www.theregister.com/2025/11/19/microsoft_azure_horizondb/)).

## ***How It Works***
---
*Follow one transaction: its log records are made durable by a log tier, a page tier turns them into page versions, and later reads ask for a page at a log position. The interesting parts are how each system avoids consensus on the hot path, which LSN a reader asks for, and how the page tier is partitioned and cached.*

### The Systems Side by Side

*All six systems keep one writer and page-based storage. They differ in where the log lives, how many copies of pages exist, and what the page tier is built from.*

| System | Engine | Log tier (job 1) | Page tier (jobs 2 and 3) | Copies of pages |
|---|---|---|---|---|
| **Aurora** | MySQL, PostgreSQL | Same storage nodes; 4-of-6 quorum per 10 GB segment | Same nodes apply redo, gossip to fill gaps | 6 (2 per AZ, 3 AZs) |
| **Socrates / Hyperscale** | SQL Server | Landing zone on premium storage (3 replicas), then XLOG | Page servers, up to 128 GB each, plus Azure Storage | Page server and its replica, plus Azure Storage |
| **Taurus** | MySQL | Any 3 log stores from a pool; all 3 must ack | Page stores, 3 per 10 GB slice, eventually consistent | 3 |
| **AlloyDB** | PostgreSQL | Regional low-latency log storage | Log processing service per zone; sharded block storage | 3 (one per zone) |
| **Neon / Lakebase** | PostgreSQL | 3 safekeepers, Paxos quorum | Pageservers: LSM of delta and image layers on NVMe, copied to object storage | Pageserver NVMe plus object storage |
| **HorizonDB (preview)** | PostgreSQL | WAL servers | Page servers; a WAL filtering service splits WAL per shard | Multiple zone copies of each shard, backed by Blob storage |

Sources: [Verbitski et al., 2017](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf); [Antonopoulos et al.](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf) and [Hyperscale architecture](https://learn.microsoft.com/en-us/azure/azure-sql/database/hyperscale-architecture); [Depoutovitch et al.](https://arxiv.org/abs/2412.02792); [Murthy and Goindi](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/); [Soto](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage); [Prout](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351) and [HorizonDB overview](https://learn.microsoft.com/azure/horizondb/overview).

### The Write Path: Making the Log Durable

*A commit waits only for its log records to be durable in the log tier. How the log tier replicates decides the commit latency, and none of these systems runs a full consensus round per write: a single writer orders the log, and the log tier only has to store it.*

- **Aurora: quorum writes, asynchronous commit.** The instance sends each batch of redo records to all six copies of the segment's protection group and counts a record durable once four acknowledge. Storage nodes do eight steps per record, but "only steps (1) and (2) are in the foreground path": queue the record, persist it and acknowledge. Sorting, gossiping to fill gaps, coalescing into pages, staging to S3, garbage collection and CRC scrubbing all happen in the background ([§3.3, Figure 4](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)). Commits are "completed asynchronously": the worker thread moves on, and a commit is acknowledged "if and only if, the latest VDL is greater than or equal to the transaction's commit LSN" (§4.2.2). The quorum arithmetic is in [[Replication#Quorum Replication|Replication]].
- **Back-pressure.** Aurora won't allocate an LSN more than the *LSN Allocation Limit* (10 million) ahead of the durable point, so a slow storage tier throttles the writer instead of letting the gap grow (§4.2.1).
- **Socrates: landing zone, then fan-out.** The primary writes log blocks "synchronously and directly" to the landing zone, a small circular buffer on Azure Premium Storage that keeps three replicas, and also sends them, fire-and-forget, to the XLOG process. "XLOG only disseminates hardened log blocks", so page servers and secondaries never see log that might be lost; XLOG then destages it to local SSD and Azure Storage, kept 30 days by default ([§4.3](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **Taurus: any three log stores.** Log records go into append-only *PLogs*, each on three log stores; a write succeeds when all three acknowledge. Because any three healthy stores from a large pool will do, a failed store means opening a new PLog elsewhere, not waiting for repair, which is how Taurus aims for near-100% write availability with three copies instead of six ([§3.3, §4.1](https://arxiv.org/abs/2412.02792)).
- **Neon / Lakebase: safekeepers.** PostgreSQL streams WAL to three safekeepers that replicate it with a Paxos-based protocol, and a transaction commits once a quorum has it; Lakebase states that "Commits do not write object storage" ([Murray and Soto, Aug 2026](https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era); [[Paxos]]). The writer is still a single PostgreSQL primary, so Paxos here is about surviving safekeeper and compute failover, not ordering concurrent writers.
- **AlloyDB and HorizonDB.** AlloyDB writes WAL to "a low-latency, regional log storage service" at commit ([Murthy and Goindi](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/)). In HorizonDB the WAL "is the sole mechanism used to persist writes to storage"; WAL servers are tuned for low-latency appends at the tail and also feed replicas and archive to Blob storage ([Prout](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351)).

Why no per-write consensus: the single primary already decides the order (it assigns LSNs). The log tier only has to make each record durable and report which prefix is complete, which a quorum or a fixed set of replicas can do without agreeing on anything else. Consensus-like machinery appears only for the rare events: choosing a new primary, changing membership, recovery.

### Aurora's Consistency Points, Worked Through

*Records land on different segments in different orders, so the instance has to compute which prefix of the whole log is complete. Aurora names a series of points for this, and the commit rule and the crash rule both follow from them.*

The 2018 paper names the points ([§2.3, §3.3](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)):

| Point | Kept by | Meaning |
|---|---|---|
| **SCL** (Segment Complete LSN) | Each storage node | The highest LSN up to which this segment has every record, with no gaps |
| **PGCL** (Protection Group Complete LSN) | The instance | The point that 4 of 6 segments of a protection group have reached |
| **VCL** (Volume Complete LSN) | The instance | The highest LSN below which no protection group has a pending write |
| **VDL** (Volume Durable LSN) | The instance | The last LSN at or below VCL that ends a mini-transaction (a *consistency point*) |

A *mini-transaction* (MTR) is a group of log records that must be applied together, for example the records for a B-tree page split. Its last record is a consistency point; VDL never stops in the middle of one.

*Worked example.* The volume has two protection groups. MTR A writes LSNs 101 to 103 and MTR B writes 104 to 105; transaction T's commit record is LSN 105. Records 101, 103 and 105 belong to group 1; 102 and 104 to group 2.

1. Group 1 gets 101, 103, 105 onto four of six segments. Group 2 gets 102 onto four segments, but 104 is only on three so far.
2. Every record up to 103 is durable, but 104 is not, so VCL = 103. VDL = 103, the end of MTR A.
3. T's commit LSN (105) is above VDL, so T waits. Its worker thread is already serving other requests.
4. A fourth segment in group 2 acknowledges 104. VCL = VDL = 105. The commit thread acknowledges T to the client.
5. *If the instance crashed after step 3 instead:* recovery reads SCLs from a read quorum of each group, recomputes VCL = 103, and writes a truncation range that annuls everything above it, so the half-written MTR B disappears. "No redo replay is required as part of crash recovery since segments are able to generate data blocks on their own" ([2018, §2.4](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)).

The 2017 paper states the commit rule against VDL; the 2018 paper describes waiting for VCL to pass the commit record. Since a commit record ends its MTR, the two coincide for commits.

```mermaid
sequenceDiagram
    participant I as Aurora instance
    participant G1 as Group 1 (6 segments)
    participant G2 as Group 2 (6 segments)
    participant C as Client
    I->>G1: records 101, 103, 105
    I->>G2: records 102, 104
    G1-->>I: 4 acks for 101, 103, 105
    G2-->>I: 4 acks for 102, 3 acks for 104
    Note over I: VCL = VDL = 103, commit LSN 105 waits
    G2-->>I: 4th ack for 104
    Note over I: VCL = VDL = 105
    I-->>C: COMMIT ok
```

### The Read Path: GetPage@LSN

*On a buffer-pool miss, compute asks for one page at one log position. The page server waits until it has applied the log up to that position, then rebuilds and returns the page. Normal reads go to one replica, not a quorum.*

- **The call.** Socrates's primary calls `getPage(pageId, LSN)`; the page server "waits until it has applied all log up to the requested LSN" and returns the page ([§4.4](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)). AlloyDB's request specifies "a log-sequence number (LSN) at which to read the data," which "ensures that the database server always sees a consistent state" ([Murthy and Goindi](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/)). Neon's pageserver walks its layers from newest to oldest collecting WAL records for the page until it finds an image, then applies them ([Linnakangas, Mar 2023](https://neon.com/blog/get-page-at-lsn)). The generic flow is drawn in [[Disaggregated Systems#Socrates, Neon and AlloyDB: The Log Becomes Its Own Tier|Disaggregated Systems]].
- **No quorum reads.** "Aurora does not do quorum reads." The instance tracks which segments are complete up to the read point (the VDL when the request was issued) and reads from one, normally the one with the lowest measured latency; if a read is slow it sends a second one to another segment and takes whichever answers first ([2018, §3.1](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf); [[Tail Latency and Hedging]]). Taurus does the same: the SAL sends the read, with the LSN it needs, to the page store with the lowest known latency and tries the next if that one is down or behind ([§4.2](https://arxiv.org/abs/2412.02792)). Quorum reads are only for recovery.
- **The wait.** If the page server hasn't applied the log up to the requested LSN, the read stalls. This is the cost the [[#Which LSN to Ask For|next section]] is about.

### Which LSN to Ask For

*Asking for the newest LSN is always correct but forces the page server to catch up on the newest log first. Asking for an older LSN is fast but returns a stale page if the page changed since. Each system finds the oldest LSN that is still safe.*

$$
\text{pageLSN}_{\text{latest}}(p) \;\le\; L_{\text{req}} \;\le\; L_{\text{durable}}
$$

*In words:* the requested LSN must be at least the LSN of the last change to page $p$ (or the reply could be missing a change the primary already made), and at most the durable end of the log (the page server can't know anything later). Any value in between returns the same page, and smaller values are faster because the page server is less likely to be behind.

The primary knows a page's LSN while the page is in its buffer pool, but not after evicting it, and it can't keep an entry for every page it ever evicted. Two answers:

- **Socrates: a lossy hash map.** The primary keeps a hash map keyed by page ID where each bucket holds the highest LSN of any page evicted into it. That LSN is always at least the page's own last LSN, "though possibly higher," so it is safe ([§4.4](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **Neon: a last-written LSN cache.** Compute records a page's LSN when it is evicted and uses it when reading the page back; using the last-inserted LSN "would also be correct" but would make the pageserver wait for recent WAL ([Neon core changes doc](https://github.com/neondatabase/neon/blob/main/docs/core_changes.md)). Since May 2024 a primary's request says "give me the latest version" and sends the cached LSN as a *not_modified_since* hint, so the pageserver only needs WAL up to the hint ([neon PR 7708](https://github.com/neondatabase/neon/pull/7708)).

*Worked example (Socrates-style, 4 buckets, bucket = page ID mod 4).*

| Event | Bucket 2 holds | Request for page 6 uses |
|---|---|---|
| Page 2 (last changed at LSN 700) evicted | 700 | |
| Page 6 (last changed at LSN 940) evicted | max(700, 940) = 940 | |
| Page 10 (last changed at LSN 1200) evicted | 1200 | |
| Page 6 read back; log is durable to 1500 | 1200 | LSN 1200 |

The request for page 6 asks for LSN 1200. That is later than page 6 needs (940) but still correct, and earlier than the durable end (1500), so the page server only has to have applied the log up to 1200. Reading with 1500 would also be correct, but might wait.

**Replicas and versions.** A read replica asks for pages at its own replay position, which can be older than the primary's. Because a conservative LSN can be newer than what the replica has replayed, a Socrates secondary can be handed "a page from the future" during a B-tree traversal; it detects the inconsistency, pauses until its log apply catches up, and restarts the traversal ([§4.5](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)). The page tier must therefore keep old page versions long enough for the slowest reader; Aurora tracks the minimum read point of every instance (PGMRPL) and storage can only garbage-collect below it ([2018, §3.4](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)).

### Materializing Pages

*Somewhere, log records must be folded into page images, or every read would replay an ever-longer chain. When and where that happens decides read latency, storage cost and how much history is kept.*

- **Aurora** coalesces log records into new page versions in the background on each storage node and stages log and pages to S3 (steps 5 and 6 above).
- **Socrates** page servers keep every page of their partition in a local SSD cache (RBPEX, a recoverable buffer pool extension), apply the log to it, and regularly checkpoint modified pages to Azure Storage; backups are constant-time Azure Storage snapshots, so they cost the compute tier nothing ([§3.3, §3.5, §4.6](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **Neon / Lakebase** pageservers build an [[LSM Trees|LSM tree]] of page versions on local NVMe: incoming WAL becomes *delta layers* (records over a key and LSN range), background work writes *image layers* (all pages in a key range at one LSN), compaction keeps lookups short, and layers are uploaded to object storage asynchronously ([Linnakangas](https://neon.com/blog/get-page-at-lsn); [Soto](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage)). A read applies a p90 of under one delta and a p99 of about six after a change that creates images more eagerly ([Soto](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage)). The same keep-history-cheaply structure is what makes branches LSN pointers ([[Databases on Object Storage]]; [[Database Branching and Zero-Copy Clones]]).
- **AlloyDB** has a log processing service (LPS) that "continuously replay[s]" WAL into blocks; blocks are grouped into shards, "Every shard is assigned to exactly one LPS at any time," and shards move between LPS instances without copying data ([Murthy and Goindi](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/)).

**Full-page writes disappear.** Stock PostgreSQL logs a full 8 KB copy of a page the first time it changes after a checkpoint, so recovery can repair a torn page ([[Write-Ahead Logging#Torn Pages|Torn Pages]]). Compute in these systems never writes pages, so nothing can tear. AlloyDB says there is no "reason to send complete database blocks to the storage layer"; HorizonDB's page servers handle torn-page protection so "full page writes are no longer needed" ([Prout](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351)). Neon ran with them on for years and switched them off fleet-wide from late March 2026: the catch was that full-page images had been resetting delta chains, so the pageserver now creates a new image once a page passes a delta threshold. WAL per HammerDB transaction fell from about 58 KB to under 4 KB, and throughput on 32 vCPUs went from 95,686 to 439,300 new orders per minute ([Wein and Lazar, May 2026](https://neon.com/blog/turning-off-fpw-for-faster-writes)).

### Partitioning the Page Tier

*One page server can't hold or apply a 100 TB database, so the page space is cut into pieces, each with its own servers. The piece size trades failure blast radius and repair time against metadata and log fan-out.*

| System | Unit | Size | Routing |
|---|---|---|---|
| Aurora | Segment in a protection group | 10 GB | Volume map; 38,400 segments for a 64 TB volume ([2018, §4](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)) |
| Taurus | Slice | 10 GB | SAL maps slices to page stores |
| Socrates / Hyperscale | Page server partition | Up to 128 GB | Up to 128 TB per database ([Hyperscale architecture](https://learn.microsoft.com/en-us/azure/azure-sql/database/hyperscale-architecture)) |
| Neon | Stripe | 256 MiB (32k pages), hashed to a shard | Compute computes the shard from the block number |
| AlloyDB | Shard of blocks | Not published | Dynamic shard-to-LPS map |

Aurora's 10 GB segments exist for repair speed: a segment can be re-replicated in about 10 seconds on a 10 Gbps link, which keeps the window for a second failure short ([2017, §2.2](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf)). See [[Partitioning]] for the general trade.

*Neon striping, worked.* PostgreSQL relations are runs of 8 KiB blocks. With a 256 MiB stripe (32,768 blocks) and 8 shards:

$$
\text{shard}(b) = h\!\left(\left\lfloor b / 32768 \right\rfloor\right) \bmod 8
$$

Block 100,000 is in stripe $\lfloor 100000 / 32768 \rfloor = 3$, so it lives on shard $h(3) \bmod 8$. A table under 256 MiB stays on one shard; one over $256\text{ MiB} \times 8 = 2\text{ GiB}$ uses all eight. Small projects start with one shard and split past a threshold ([Spray and Chebri](https://neon.com/blog/how-we-scale-an-open-source-multi-tenant-storage-engine-for-postgres-written-rust)).

**The WAL fan-out problem.** The log is one stream, but each page partition only needs the records for its pages. In Neon's 2024 design "every shard subscribes to the Safekeepers, downloads the full WAL, and filters it," with shard-aware safekeepers planned (ibid.). HorizonDB adds a *WAL filtering service* that "splits the WAL stream into per-shard streams" so each page server gets only its own ([Prout](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351)). Aurora's instance sends each record only to its segment's protection group in the first place.

### Read Replicas Without Copies

*Because pages live in shared storage, a read replica is just another compute node attached to the same volume. It replays the primary's log only for pages it already has in memory and fetches everything else from storage.*

- **Aurora:** up to 15 replicas on one volume, typically lagging 20 ms or less. A replica applies a log record only if the page is in its buffer cache, and only up to the writer's VDL; "Redo records for uncached blocks can be discarded" ([2017, §4.2.4](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf); [2018, §3.2](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)). Promotion loses no acknowledged commits; the replica just runs local crash recovery.
- **Socrates:** secondaries also ignore log for uncached pages. To avoid a race where a page arrives from storage just after the log record for it went by, a secondary registers each GetPage request first, and the apply thread holds back records for pages with pending requests until they arrive ([§4.5](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **AlloyDB, Lakebase, HorizonDB:** read pools and replicas attach to the same storage, so creating one is "very fast as data can be incrementally loaded from the storage layer on demand" ([Murthy and Goindi](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/)); in HorizonDB the primary and replicas "share one copy of the data" ([HorizonDB overview](https://learn.microsoft.com/azure/horizondb/overview)).

Replicas still serve [[Consistency Models|stale reads]]: they see the primary's state as of their replay point, not as of the latest commit.

### Recovery and Membership Without Consensus

*Aurora avoids a consensus round for crash recovery and for replacing failed storage nodes. It uses epochs to fence out the old writer and quorum sets that overlap during a change, both of which can be rolled forward or back.*

- **Fencing the old writer.** On recovery a *volume epoch* is incremented in the metadata service, recorded on a write quorum of every protection group, and sent with every request; storage nodes reject requests with an older epoch. "Aurora, rather than waiting for a lease to expire, just changes the locks on the door" ([2018, §2.4](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf)). This is fencing as in [[Leases and Fencing]].
- **Replacing a segment.** Each protection group has a membership epoch too. To replace a suspect segment F with a new G, the group moves through epochs where both old and new quorums count: writes need 4 of 6 of ABCDEF *and* 4 of 6 of ABCDEG, reads need 3 of 6 of either. Reads and writes are not blocked, and each step can be reversed if F comes back (§4.1).
- **Cheaper copies.** Aurora can hold full pages on only three of the six segments and log on the rest: writes then need 4 of 6 of any segments *or* 3 of 3 full ones, reads 3 of 6 *and* 1 of 3 full ones (§4.2).

```mermaid
stateDiagram-v2
    E1: Epoch 1, quorum on ABCDEF
    E2: Epoch 2, F suspect, quorums on ABCDEF and ABCDEG
    E3: Epoch 3, quorum on ABCDEG
    E1 --> E2: F slow or unreachable, add G
    E2 --> E3: F confirmed failed, G hydrated
    E2 --> E1: F recovers, drop G
```

The split-log systems lean on simpler roles: page servers are rebuildable from the log and long-term storage, so Socrates calls compute nodes and page servers "stateless" ([§4.2](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)), and only the log tier needs careful replication.

### Caches Decide the Performance

*A remote page read takes hundreds of microseconds; a local one takes tens. Every design hides storage behind two or three cache levels, and how big and how warm those caches are matters more than anything in the storage tier.*

Pang and Wang's testbed isolates each step ([SIGMOD 2024, §5](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf)):

| Design on top of a PostgreSQL engine | Effect they measured |
|---|---|
| Remote disk only (pages over the network) | 16.4x slower reads and 17.9x slower writes than a monolithic database |
| Plus a large buffer (8 GB, about 80% hits) | Read gap shrinks to 1.8x; writes stay slow, since each commit still crosses the network |
| Plus log-as-the-database | Heavy-write throughput 2.5x better at 8 GB; reads right after a bulk insert about 20% slower, waiting for replay |
| Plus multi-version pages (shared storage) | Read throughput scales with compute nodes up to 16 |
| Plus smarter replay (only records the page needs) | About 1.6x the write throughput of filtered replay; bulk insert plus index build 7x faster |

Production cache tiers:

- **Socrates** compute nodes cache hot pages in memory and RBPEX on local SSD, but the cache is sparse: hit rates were 52% for a 1 TB benchmark and 32% for a 30 TB one. Page servers keep a *covering* cache of their whole partition, so scans that read up to 128 pages become one I/O ([§4.6, §7.3](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf)).
- **Lakebase** reports, fleet-wide, about 1.1 billion page accesses per second served by compute caches (99.46%), about 6 million per second by pageserver NVMe (0.54%) and about 39 per second from object storage ([Soto, Nov 2026](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage)). In September 2026 it stopped capping shared buffers at about 1 GB with the rest in a local file cache on NVMe, and gave fixed-size computes 75% of DRAM as shared buffers; in one of its examples the storage GetPage rate fell from about 8,000 to 1,500 per second ([Kamath, Huang and Wein, Sep 2026](https://neon.com/blog/improving-lakebase-compute-cache-part-1)).
- **AlloyDB** adds an "ultra-fast block cache" in the database layer to extend the buffer cache; **HorizonDB** gives every replica a local NVMe cache.

*Why it matters, roughly.* A local NVMe read is about 50 µs and a network block-storage read about 250 µs ([Dicken, Mar 2025](https://planetscale.com/blog/io-devices-and-latency)); call a GetPage round trip 0.5 ms with no replay wait. With a 99% hit rate and a 100 ns memory hit, a page access averages $0.99 \times 0.0001 + 0.01 \times 0.5 \approx 0.005$ ms; at 90% it is about 0.05 ms, ten times worse. The miss rate, not the storage latency, sets the number. The same reasoning applies in [[Hot Keys and Cache Stampedes]].

### Pushing Work Down to Storage

*If storage can apply redo, it can also filter rows. Pushing scans, predicates and index lookups into the page tier sends results instead of pages over the network.*

- **Taurus near-data processing.** Page stores apply column projection, single-table predicates (compiled to LLVM IR on compute and JIT-compiled on storage) and partial aggregates per page, best-effort: a busy page store returns raw pages instead. On TPC-H at 100 GB, network traffic fell 63%, SQL-node CPU 50% and total run time 28%, though one query (Q4) got 12% slower because fewer pages stayed in the buffer pool for later lookups ([Lin et al., arXiv Jun 2025](https://arxiv.org/abs/2506.20010)).
- **Nemo (SIGMOD, Dec 2026).** Page-based B-tree traversal over a network costs one round trip per level and ships whole pages. Nemo pushes the index into storage and keeps only hot *records* in a compute-side B+tree that is both cache and write buffer, caches "key does not exist" results, and uses the buffer as a lock table for phantom protection; point lookups were up to 11.42x faster than a page-based B+tree ([Hu et al.](https://arxiv.org/abs/2610.33306)). It moves the boundary from pages to records, and away from the stock engine.
- **Aurora's storage-side merging** of redo into pages is the original instance of the idea; [[Disaggregated LSMs and Compaction Offload]] does the same for compaction.

## ***Where It Is Now***
---
*As of November 2026, every major cloud runs at least one engine on a log-aware storage tier, PostgreSQL is where the new designs land, and the work is in removing the remaining costs: full-page writes, page-sized transfers, and caches that can't resize.*

- **Every cloud has one (Nov 2026).** Aurora (MySQL and PostgreSQL, volumes up to 256 TiB since Jul 2025, [AWS](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-aurora-postgresql-database-clusters-256-tib-storage-volume/)); Azure SQL Hyperscale (up to 128 TB, docs updated May 2026, [Microsoft](https://learn.microsoft.com/en-us/azure/azure-sql/database/hyperscale-architecture)); AlloyDB (Google); TaurusDB (Huawei Cloud's product on the Taurus design, up to 128 TB and 15 read replicas, [Huawei Cloud](https://support.huaweicloud.com/intl/en-us/productdesc-taurusdb/introduction.html)); PolarDB (Alibaba, see [[Disaggregated Systems]]); Lakebase (Databricks, from Neon).
- **Azure HorizonDB is the newest.** Announced November 2025 with claims of storage autoscaling to 128 TB, scale-out to 3,072 vCores and multi-zone commits under 1 ms ([The Register, Nov 2025](https://www.theregister.com/2025/11/19/microsoft_azure_horizondb/)), it runs PostgreSQL on separate WAL and data storage fleets, both on Blob storage, zone-resilient by default; the docs still list it as preview with nine regions ([overview, updated Jun 2026](https://learn.microsoft.com/azure/horizondb/overview)). The September 2026 storage post describes WAL servers, page servers and per-shard WAL filtering, and names Socrates as the model ([Prout](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351)).
- **Lakebase is tuning, not redesigning.** Full-page writes off fleet-wide (May 2026), DRAM-sized shared buffers on fixed computes (Sep 2026) with dynamic shared buffers planned to replace the local file cache, and a public breakdown showing object storage almost never on the read path (Nov 2026). Commits still stop at the safekeeper quorum ([Murray and Soto, Aug 2026](https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era)).
- **Writes scale elsewhere.** All of these keep one writer per database. Write scale-out comes from sharding on top (Aurora Limitless; see [[Sharded Postgres]]) or from a different transaction design (Aurora DSQL; see [[Distributed SQL]]).
- **The counter-current.** PlanetScale Metal runs MySQL and PostgreSQL on local NVMe with replicas for durability, arguing that network storage is roughly an order of magnitude slower per I/O (about 250 µs against 50 µs) and is IOPS-capped ([Dicken, Mar 2025](https://planetscale.com/blog/io-devices-and-latency)). The cloud-native answer is that the log, not the page, crosses the network, and caches absorb most reads; which wins depends on working-set size and write rate.
- **Research (2024 to 2026)** measures and trims: the cost of each principle ([Pang and Wang, 2024](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf)), record-level caching with index pushdown ([Nemo, Dec 2026](https://arxiv.org/abs/2610.33306)), and near-data processing in page stores ([Taurus NDP](https://arxiv.org/abs/2506.20010)).

## ***Trade-offs & Open Problems***
---
*The design trades local I/O for network round trips and shifts complexity from the engine into a storage service only one vendor can run. The unsolved parts are a single writer, tail latency on misses, and coupling storage to one engine's log format.*

| Choice | Gains | Costs |
|---|---|---|
| Ship log, not pages | Far less network write traffic; no checkpoints or full-page writes on compute | Storage must understand the engine's redo format; reads may wait for replay |
| Log and pages on the same nodes (Aurora) | One tier to run; quorum covers both | Six copies of everything; every node must be fast enough for commits |
| Separate log tier (Socrates, Taurus, Neon, AlloyDB, HorizonDB) | Small fast log for commits, fewer page copies, page servers are rebuildable | More services and hops; WAL must fan out to page partitions |
| Small partitions (10 GB segments, 256 MiB stripes) | Fast repair, even load | More metadata; scans cross partitions; WAL filtering per partition |
| Multi-version page store | Replicas, branches and point-in-time reads at any LSN | Storage and GC of old versions, bounded by the slowest reader |
| Large compute caches | Most reads never leave the node | Cold starts and failovers are slow until caches warm; hard to resize |

Open problems:

- **One writer.** Each database still has a single primary ordering the log. Multi-primary designs on shared storage and transaction-level disaggregation (DSQL) are the alternatives, each with its own cost ([[Disaggregated Systems]]).
- **Miss latency and the replay wait.** A miss is a network round trip plus, sometimes, a wait for the page server to apply the log to the requested LSN. Read-after-bulk-write workloads hit this hardest ([Pang and Wang](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf)). Hedged reads help the round trip, not the replay.
- **WAL fan-out at scale.** As databases shard into hundreds of page partitions, sending or filtering the whole log for each becomes a cost of its own; HorizonDB's filtering service and Neon's planned shard-aware safekeepers are two answers.
- **Engine coupling.** Storage that replays redo is tied to one engine and version. PostgreSQL extensions that write custom WAL, or engine upgrades that change record formats, have to be supported by the storage service.
- **Elastic memory.** Compute caches are the main performance lever, but PostgreSQL's shared buffers can't resize without a restart, which is why Lakebase is building dynamic shared buffers for autoscaling computes ([Kamath et al.](https://neon.com/blog/improving-lakebase-compute-cache-part-1)). Scale-to-zero makes it worse: the first queries after waking run cold ([[Serverless Databases]]).
- **Opacity.** Except for Neon's open-source storage, these tiers are proprietary, so their failure behavior is known from papers and vendor posts, not independent testing. Jepsen's list of analyses (checked Nov 2026) covers none of them; its 2025 RDS for PostgreSQL analysis is of ordinary Multi-AZ clusters ([Jepsen](https://jepsen.io/analyses)).

## ***Resources***
---
*Read the 2017 Aurora paper, then its 2018 follow-up for the consistency points; Socrates next for the separate log tier, then Taurus for replicating logs and pages differently. Pang and Wang's study is the best single source on what each idea costs.*

**Papers**
- [Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases](https://pdos.csail.mit.edu/6.824/papers/aurora.pdf): Verbitski et al., SIGMOD 2017.
- [Amazon Aurora: On Avoiding Distributed Consensus for I/Os, Commits, and Membership Changes](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/impl/sigmod-18-amazon-aurora-avoiding-consensus.pdf): Verbitski et al., SIGMOD 2018.
- [Socrates: The New SQL Server in the Cloud](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/socrates.pdf): Antonopoulos et al., SIGMOD 2019.
- [Taurus Database: How to be Fast, Available, and Frugal in the Cloud](https://arxiv.org/abs/2412.02792): Depoutovitch et al., SIGMOD 2020.
- [Near Data Processing in Taurus Database](https://arxiv.org/abs/2506.20010): Lin et al., Huawei (arXiv, Jun 2025).
- [Understanding the Performance Implications of the Design Principles in Storage-Disaggregated Databases](https://www.cs.purdue.edu/homes/csjgwang/pubs/SIGMOD24_OpenAurora.pdf): Xi Pang and Jianguo Wang, SIGMOD 2024.
- [Nemo: Efficient Caching with Index Pushdown for Disaggregated OLTP Databases](https://arxiv.org/abs/2610.33306): Hu et al., SIGMOD (PACMMOD), Dec 2026.

**Engineering posts and docs**
- [AlloyDB for PostgreSQL under the hood: intelligent, database-aware storage](https://cloud.google.com/blog/products/databases/alloydb-for-postgresql-intelligent-scalable-storage/): Ravi Murthy and Gurmeet Goindi, May 2022.
- [Neon architecture overview](https://neon.com/docs/introduction/architecture-overview) and [Deep dive into Neon storage: GetPage@LSN](https://neon.com/blog/get-page-at-lsn): Heikki Linnakangas, Mar 2023.
- [How we scale an open source, multi-tenant storage engine for Postgres written in Rust](https://neon.com/blog/how-we-scale-an-open-source-multi-tenant-storage-engine-for-postgres-written-rust): John Spray and Raouf Chebri, Apr 2024.
- [Neon core changes: last-written LSN cache](https://github.com/neondatabase/neon/blob/main/docs/core_changes.md) and [PR 7708, latest-version GetPage requests](https://github.com/neondatabase/neon/pull/7708): May 2024.
- [Turning off full-page writes for faster writes](https://neon.com/blog/turning-off-fpw-for-faster-writes): David Wein and Vlad Lazar, May 2026.
- [Object Storage + WAL: Lakebase Postgres for the agentic era](https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era): Cassie Murray and Carlota Soto, Aug 2026.
- [Improving the Lakebase compute cache, part 1](https://neon.com/blog/improving-lakebase-compute-cache-part-1): Sunil Kamath, Haoyu Huang and David Wein, Sep 2026.
- [Lakebase Postgres reads never touch object storage](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage): Carlota Soto, Nov 2026.
- [Hyperscale service tier architecture](https://learn.microsoft.com/en-us/azure/azure-sql/database/hyperscale-architecture): Microsoft Learn, updated May 2026.
- [Smarter storage for Azure HorizonDB](https://techcommunity.microsoft.com/blog/ADforPostgreSQL/smarter-storage-for-azure-horizondb/4551351): Adam Prout, Sep 2026; [What is Azure HorizonDB (Preview)?](https://learn.microsoft.com/azure/horizondb/overview).

**Analysis**
- [Amazon Aurora: Design Considerations + On Avoiding Distributed Consensus](https://muratbuffalo.blogspot.com/2022/03/amazon-aurora-design-considerations-and.html): Murat Demirbas, Mar 2022.
- [IO devices and latency](https://planetscale.com/blog/io-devices-and-latency): Ben Dicken, PlanetScale, Mar 2025. The case for local NVMe.

## Related Notes

- [[Disaggregated Systems]] — The compute/storage split in general; Aurora, Socrates, Neon, AlloyDB, Snowflake, PolarDB and memory pools.
- [[Write-Ahead Logging]] — The log these systems make into the database; LSNs, torn pages and full-page writes.
- [[Replication]] — Aurora's 4-of-6 write and 3-of-6 read quorums and why they survive an AZ plus one.
- [[Paxos]] — Neon and Lakebase safekeepers replicate WAL with a Paxos-based protocol.
- [[Databases on Object Storage]] — Lakebase's commit point, cache tiers and branches on object storage.
- [[Disaggregated LSMs and Compaction Offload]] — Background merge work moved next to the data, as Aurora's storage nodes do with redo.
- [[LSM Trees]] — The structure inside Neon's pageservers: delta and image layers.
- [[Object Storage]] — Long-term home for pages and log in Neon, Socrates and HorizonDB.
- [[Partitioning]] — Segments, slices and stripes; hashing pages to page servers.
- [[MVCC and Version Garbage Collection]] — Keeping old page versions until the slowest reader moves on.
- [[Leases and Fencing]] — Aurora fences an old writer with volume epochs instead of waiting out a lease.
- [[Gossip and Membership]] — Aurora and Taurus storage nodes gossip to fill log gaps.
- [[Anti-Entropy and Repair]] — Filling missing log records between replicas in the background.
- [[Tail Latency and Hedging]] — Aurora's second read to another segment when the first is slow.
- [[Consistency Models]] — Read replicas serve reads as of their replay point.
- [[Distributed SQL]] — Aurora DSQL, where writes scale out instead of going through one primary.
- [[Sharded Postgres]] — Aurora Limitless and other ways to get more than one writer.
- [[Hot Keys and Cache Stampedes]] — Cache hit rate as the lever on average latency.
- [[Serverless Databases]] — Scale to zero, in-place autoscaling and the cold-cache cost of waking up.
- [[Database Branching and Zero-Copy Clones]] — Branches as LSN pointers into a versioned page store.
- [[Backup and Point-in-Time Recovery]] — Continuous backup and PITR, which a log-as-database storage tier provides almost for free.
- [[HTAP and Workload Isolation]] — Column indexes on read-only nodes (PolarDB-IMCI) and LTAP's Parquet-writing page server.
