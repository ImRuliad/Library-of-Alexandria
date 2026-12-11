---
tags:
  - distributed-systems
  - stream-processing
  - state-management
  - lsm-tree
  - flink
  - kafka-streams
  - risingwave
status: draft
sources:
  - https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf
  - https://www.vldb.org/pvldb/vol18/p4846-mei.pdf
  - https://www.alibabacloud.com/blog/flink-state-management-a-journey-from-core-primitives-to-next-generation-incremental-computation_602503
  - https://cwiki.apache.org/confluence/display/FLINK/FLIP-427%3A+ForSt+-+Disaggregated+state+Store
  - https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/
  - https://ci.apache.org/projects/flink/flink-docs-stable/docs/ops/state/state_backends
  - https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf
  - https://risingwavelabs.github.io/risingwave/design/state-store-overview.html
  - https://risingwavelabs.github.io/risingwave/design/shared-buffer.html
  - https://www.risingwave.com/blog/hummock-a-storage-engine-designed-for-stream-processing/
  - https://risingwave.com/blog/state-management-for-cloud-native-streaming-getting-to-the-core/
  - https://www.risingwave.com/blog/sub-100ms-stream-processing-s3-cloud-native
  - https://kafka.apache.org/44/streams/architecture/
  - https://cwiki.apache.org/confluence/display/KAFKA/KIP-892:+Transactional+Semantics+for+StateStores
  - https://cwiki.apache.org/confluence/display/KAFKA/KIP-1035:+StateStore+managed+changelog+offsets
  - https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/
  - https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md
  - https://issues.apache.org/jira/browse/SPARK-49374
  - https://arxiv.org/pdf/1812.02639
  - https://arxiv.org/pdf/1812.01371
  - https://www.doi.org/10.1145/3318464.3389723
  - https://arxiv.org/pdf/2610.28939
  - https://arxiv.org/pdf/2603.19890
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Streaming State Is|What Streaming State Is]]
    - [[#Why an LSM Tree Fits|Why an LSM Tree Fits]]
    - [[#Checkpoints Are Versions|Checkpoints Are Versions]]
    - [[#Key Groups and Virtual Nodes|Key Groups and Virtual Nodes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Designs|Four Designs]]
    - [[#Embedded Store with Snapshot Upload|Embedded Store with Snapshot Upload]]
    - [[#Embedded Store with a Changelog|Embedded Store with a Changelog]]
    - [[#Remote Primary: Flink ForSt|Remote Primary: Flink ForSt]]
    - [[#Remote Primary: RisingWave Hummock|Remote Primary: RisingWave Hummock]]
    - [[#Shared Arrangements|Shared Arrangements]]
    - [[#Version Garbage Collection|Version Garbage Collection]]
    - [[#Moving State When You Rescale|Moving State When You Rescale]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A streaming state store is the key-value engine underneath every stateful operator: it holds counts, join buffers and windows for months, and it has to produce a consistent snapshot at every checkpoint. The design question of the last decade has been where the primary copy lives: on the worker's local disk, or in remote storage with the worker as a cache.*

- **What it stores.** Per-key operator state (aggregates, join sides, window contents, dedup sets), partitioned so each parallel task owns a slice. In Flink the slice unit is the *key group*, "the atomic unit for re-allocation" ([Carbone et al., 2017](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)).
- **Why LSM trees.** Immutable sorted files make a checkpoint cheap: mark a version, upload only new files. RocksDB ([[LSM Trees]]) became the default engine for Flink, Kafka Streams and Spark for this reason.
- **The four designs.** (1) Embedded store plus snapshot upload (Flink's RocksDB backend). (2) Embedded store plus a replayed changelog (Kafka Streams; Spark's changelog checkpointing). (3) Remote primary with a local cache (Flink 2.0's ForSt, RisingWave's Hummock). (4) Shared, multiversioned indexes that several queries read (Differential Dataflow's arrangements, used by Materialize).
- **What remote-primary buys.** In Alibaba's tests ForSt made recovery 16×, scale-in 12× and scale-out 49× faster than Flink 1.20, at about 30% more CPU for stateful operators ([Mei et al., VLDB 2025](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)). The cost moves to read latency, which caches, asynchronous execution and prefetching try to hide.
- **Now (December 2026):** Flink's disaggregated state is still documented as experimental; Kafka 4.4 (October 2026) added transactional state stores so exactly-once jobs no longer wipe and rebuild state after an error ([announcement](https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/)); Databricks made RocksDB plus changelog checkpointing the default in DBR 17.3 LTS ([docs](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md)); 2026 research is about hiding remote latency (keyed prefetching) and lazy, per-key state migration (Koala).

## ***The Problem***
---
*State in a streaming job grows for as long as the job runs, yet it must be readable at memory speed on every event and recoverable in seconds after a crash. Those three demands pull the store in different directions, and each design picks which one to compromise.*

[[Stream Processing]] covers the dataflow model; this note zooms in on the storage engine. The demands it has to meet:

| Demand | Why it is hard |
|---|---|
| **Every event touches state** | A join or aggregate does a read and a write per record. A remote round trip on that path caps throughput and inflates tail latency ([[Tail Latency and Hedging]]). |
| **State is large and keeps growing** | Alibaba reported about 20 GB of disk per CPU core and 35% of logistics jobs bound by local disk before Flink 2.0 ([Mei et al.](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)). |
| **Checkpoints must be consistent and frequent** | A checkpoint is a [[Distributed Snapshots|distributed snapshot]] across every task; slow checkpoints mean long replays after a crash ([[Checkpointing]]). |
| **Recovery and rescaling must be fast** | If state lives on local disk, a new worker must download its slice before it processes anything. |
| **Old data must go away** | Window state should vanish once the watermark passes ([[Watermarks and Late Data]]); old versions kept for snapshots must be collected ([[MVCC and Version Garbage Collection]]). |

A back-of-envelope shows why local state hurts recovery. Downloading state before resuming takes roughly

$$
T_{\text{restore}} \approx \frac{S}{B_{\text{net}}}
$$

*In words:* a worker can't start until it has pulled its whole slice of state $S$ at the bandwidth $B_{\text{net}}$ it gets from durable storage. *Example (illustrative arithmetic, not a measurement):* a 290 GB state spread over 8 new tasks is about 36 GB each; at 125 MB/s (1 Gbit/s) per task that is close to 5 minutes before processing resumes. Alibaba reported that rescaling a 290 GB state took over five minutes on Flink 1.x ([Mei et al.](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)), which is the scale of number this formula predicts. Remote-primary designs remove the download entirely; the new worker reads what it needs on demand.

## ***Foundations***
---
*Four ideas carry the topic: streaming state is keyed and private to a task, an LSM tree makes snapshots almost free, a checkpoint is just a version of the store, and state is partitioned into many small fixed units so it can be reassigned without rehashing.*

### What Streaming State Is

*Unlike a database, a streaming state store has exactly one writer per key range: the task that owns it. That removes the need for locking and lets the store be tuned for one access pattern.*

RisingWave's design doc states the assumptions plainly: each streaming executor "reads and writes only its own data", writes on one node are immediately readable on that node, cross-node reads wait for an epoch, and "streaming commits happen serially, epoch by epoch" ([Hummock design doc](https://risingwavelabs.github.io/risingwave/design/state-store-overview.html)). Flink and Kafka Streams make the same bet: each task embeds its own store instance ([Kafka Streams architecture](https://kafka.apache.org/44/streams/architecture/)).

Typical state by operator:

| Operator | State held per key |
|---|---|
| Aggregation (`COUNT`, `SUM`) | One running value |
| Top-N | A sorted set of the current top rows |
| Stream-stream join | Every row of both sides still inside the join window |
| Window | The window's partial aggregate or buffered rows until it fires |
| Deduplication | The set of keys seen within a time bound |

### Why an LSM Tree Fits

*Streaming writes are small, random and constant, and checkpoints need a stable point-in-time view. An [[LSM Trees|LSM tree]] turns the writes into sequential flushes and its immutable files make that view cheap.*

In Flink's RocksDB backend the synchronous part of a snapshot "simply marks the current version" and a background thread materializes it; because only changed files need uploading, the LSM structure "lends itself to incremental snapshots" ([Carbone et al., §4.2](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)). The same property is what later let ForSt and Hummock share files between live state and checkpoints by reference: a file that never changes can belong to both.

### Checkpoints Are Versions

*If every write carries the checkpoint epoch it belongs to, the store itself is multiversioned, and a checkpoint is simply "the version at epoch N". This is the idea that connects stream processing to [[MVCC and Version Garbage Collection|MVCC]].*

Hummock appends an 8-byte epoch to every user key; within a file keys sort by user key ascending, then by epoch descending, and a read at epoch $e$ returns, for each key, "the first full key whose epoch is at or below the read epoch" ([design doc](https://risingwavelabs.github.io/risingwave/design/state-store-overview.html)). The read rule as an invariant:

$$
\mathrm{read}(k, e) = v_{k,e^{*}} \quad\text{where}\quad e^{*} = \max\{\, e_i : (k, e_i) \in \text{store},\ e_i \le e \,\}
$$

*In words:* to read key $k$ as of epoch $e$, take the newest version of $k$ written at or before $e$. *Example:* key `user:42` has versions written at epochs 100 (`count=3`), 105 (`count=4`) and 110 (`count=6`). A query pinned to epoch 107 sees `count=4`; a query at 112 sees `count=6`; the checkpoint at epoch 105 is exactly the set of versions a reader at 105 would see.

### Key Groups and Virtual Nodes

*To rescale without rehashing every key, systems hash keys into a fixed, large number of buckets and move whole buckets between workers. Flink calls them key groups; RisingWave calls them virtual nodes (vnodes).*

In Flink, keys map to a fixed number of key groups set by the job's maximum parallelism, and each parallel instance receives "an equal-sized key-group range allocation", a contiguous range recomputed from the new parallelism ([Carbone et al., §3.1.2](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)). *Example:* with maximum parallelism 128 and 4 tasks, task 0 owns groups 0 to 31, task 1 owns 32 to 63 and so on. Scaling to 8 tasks gives task 0 groups 0 to 15 and a new task 1 groups 16 to 31; only half of task 0's state moves, and no key is rehashed. The same idea underlies [[Partitioning|partitioning]] with fixed partition counts in databases.

## ***How We Got Here***
---
*Streaming state went from JVM heap, to an embedded RocksDB per task with checkpoint uploads, to remote storage as the primary copy. Each step was forced by state outgrowing the place it lived.*

```mermaid
timeline
    title Streaming state stores
    2013 : MillWheel keeps per-key state in Bigtable (external store)
    2017 : Flink paper describes key groups and incremental RocksDB snapshots (PVLDB)
    2019 : Megaphone, fine-grained live state migration (PVLDB)
    2020 : Rhino, TB-scale state handover (SIGMOD) : Shared Arrangements (PVLDB)
    2022 : RisingWave's Hummock, an S3-native LSM with epoch versions
    2025 : Flink 2.0 ships ForSt disaggregated state (March) : ForSt paper (VLDB)
    2026 : Kafka 4.4 transactional state stores (October) : Koala lazy migration and keyed prefetching (arXiv)
```

| Year | Development | Why it mattered |
|---|---|---|
| 2013 | MillWheel ([Akidau et al., VLDB](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf)) | Per-key state, timers and pending outputs in one row of a replicated store (Bigtable or Spanner), committed in a single atomic write. The external-store starting point. |
| 2017 | Flink's state paper ([Carbone et al.](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)) | Key groups as the unit of reassignment; asynchronous, incremental snapshots from RocksDB. Also noted that external stores need no I/O on rollback, the trade-off the field later revisited. |
| 2019 | Megaphone ([Hoffmann et al., PVLDB 12](https://arxiv.org/pdf/1812.01371)) | Showed that moving state "all-at-once" causes multi-second latency spikes and that fine-grained migration avoids them. |
| 2020 | Rhino ([Del Monte et al., SIGMOD](https://www.doi.org/10.1145/3318464.3389723)) | Reconfigured TB-scale queries "15 times faster than the state-of-the-art" with three orders of magnitude lower latency during reconfiguration. |
| 2020 | Shared Arrangements ([McSherry et al., PVLDB 13](https://arxiv.org/pdf/1812.02639)) | State as a shared, multiversioned index that many queries read, not private to one operator. |
| 2022 | Hummock ([Huang, 2022](https://risingwave.com/blog/state-management-for-cloud-native-streaming-getting-to-the-core/)) | Remote-first state on object storage, with the admission that "RisingWave requires a lot more remote lookup" than Flink's local design. |
| 2025 | Flink 2.0 and ForSt ([Mei et al., VLDB](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)) | The most widely used engine made remote storage the primary copy, after over two years in Alibaba production. |
| 2026 | Kafka 4.4 KIP-892 ([announcement](https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/)) | Fixed the long-standing "wipe and restore" behavior of exactly-once Kafka Streams. |

## ***How It Works***
---
*The four designs differ in where the primary copy lives and how a checkpoint is made durable; the rest (caching, GC, rescaling) follows from that choice.*

### Four Designs

*Read the table by asking: on a crash, what does the replacement worker have to fetch before it can process the next record?*

| Design | Primary copy | Checkpoint | Before processing after a failure | Examples |
|---|---|---|---|---|
| **Embedded + snapshot upload** | Local disk (RocksDB) | Upload new SST files to [[Object Storage]] or HDFS | Download the slice (unless local copy survives) | Flink RocksDB backend; Spark RocksDB provider |
| **Embedded + changelog** | Local disk, mirrored to a log | Write each change to a log (Kafka topic or delta file) | Replay the log into a fresh store, or use a standby replica | Kafka Streams; Spark changelog checkpointing |
| **Remote primary + cache** | Remote file system or object storage | Mostly metadata: files are already durable | Read metadata, then fetch on demand | Flink ForSt; RisingWave Hummock |
| **Shared arrangements** | In memory (Differential Dataflow) | Engine-specific | Rebuild or restore the index | Differential Dataflow, Materialize |

A fifth option, a separate external key-value cluster, is the old MillWheel approach; the 2026 Koala paper uses one (a PebbleDB cluster) as a baseline and measured its own embedded design at 34% lower per-batch latency on average ([Huang et al., 2026](https://arxiv.org/pdf/2610.28939)).

### Embedded Store with Snapshot Upload

*Fast in steady state, because every read is local. Slow to recover and rescale, because the local copy has to be rebuilt somewhere else.*

Flink's RocksDB backend keeps state on the TaskManager's local disk. At a checkpoint barrier the task marks the current RocksDB version and a background thread uploads new SST files ([Carbone et al.](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf); see [[Stream Processing#Checkpoints: Aligned and Unaligned|aligned and unaligned checkpoints]]). Spark's RocksDB provider works the same way by default, snapshotting and uploading data files per micro-batch ([Databricks docs](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md)).

Two operational costs come with many embedded stores on one machine: memory, because each RocksDB instance has its own write buffers, and compaction I/O, which competes with processing. Databricks caps RocksDB memory per node with RocksDB's write buffer manager, which "enforces a per-node memory limit across all RocksDB instances running on the node"; before DBR 17.3 LTS this needed manual configuration to avoid out-of-memory errors ([docs](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md)).

### Embedded Store with a Changelog

*Instead of shipping files, ship every change to a durable log, the same trick as a database's [[Write-Ahead Logging|write-ahead log]]. Checkpoints become small and steady; recovery becomes a replay.*

**Kafka Streams.** "For each state store, it maintains a replicated changelog Kafka topic in which it tracks any state updates." On failure the task restarts on another instance, which replays the changelog before resuming. The changelog topics are log-compacted "so that old data can be purged safely", and `num.standby.replicas` keeps warm copies on other instances; on reassignment Kafka Streams "will assign a task to an application instance where such a standby replica already exists" ([architecture docs](https://kafka.apache.org/44/streams/architecture/)). See [[Logs and Streaming]] for the log itself.

**The exactly-once problem and KIP-892.** Under exactly-once, writes reached the local store before the Kafka transaction committed, so the store could be ahead of its changelog. Kafka Streams' answer was blunt: "under EOS, crash failures cause all Task state to be wiped out on restart", and restores have been reported to "span *multiple days*" ([KIP-892](https://cwiki.apache.org/confluence/display/KAFKA/KIP-892:+Transactional+Semantics+for+StateStores)). KIP-892 buffers each task's writes in a RocksDB `WriteBatch` (with a skip-list read buffer) until the changelog commit succeeds, and commits the input offsets in the same batch. That needed KIP-1035 first, which moves changelog offsets out of a separate `.checkpoint` file into a RocksDB column family so that offsets and data reach disk atomically ([KIP-1035](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1035:+StateStore+managed+changelog+offsets)).

| KIP-892 setting | Default | Effect |
|---|---|---|
| `enable.transactional.statestores` | `false` | Turns on buffering; state survives errors under exactly-once |
| `statestore.uncommitted.max.bytes` | 64 MB | When exceeded, "a task commit will be requested" |
| `default.interactive.query.isolation.level` | `READ_UNCOMMITTED` | `READ_COMMITTED` hides uncommitted writes, so they may take up to `commit.interval.ms` to appear |

*Example:* a task processes offsets 1,000 to 1,499 and writes 500 updates into its buffer, then crashes before the transaction commits. Before KIP-892 the replacement wipes the store and replays the whole changelog. With it, the store on disk holds only data up to the last commit together with that commit's offset (say 999), so the task resumes from offset 1,000 with no rebuild ([KIP-892](https://cwiki.apache.org/confluence/display/KAFKA/KIP-892:+Transactional+Semantics+for+StateStores)).

**Spark changelog checkpointing.** Databricks' RocksDB provider can write "only the changes since the last checkpoint" instead of snapshotting data files, lowering checkpoint duration and end-to-end latency; it is available from DBR 13.3 LTS and on by default from 17.3 LTS ([docs](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md)). Mixing changelogs and snapshots exposed a correctness bug: when a batch runs twice (speculation, `foreachBatch` reruns), two lineages of files can exist and replaying the wrong changelog can lose state. Apache Spark's open epic SPARK-49374 ("checkpoint structure V2") fixes this by never overwriting a checkpoint file, naming each with a unique ID recorded in the commit log, and writing the lineage into the files themselves ([SPARK-49374](https://issues.apache.org/jira/browse/SPARK-49374)).

### Remote Primary: Flink ForSt

*ForSt ("For Streaming") is a RocksDB fork whose live files sit in remote storage. Because checkpoint files and live files are the same files, a checkpoint is a set of hard links, and recovery needs no download.*

```mermaid
sequenceDiagram
    participant T as Flink task (ForSt)
    participant C as Local cache
    participant D as Remote FS / object store
    participant J as JobManager
    T->>D: Flush memtable as new SST (primary copy)
    T->>C: Keep hot SST copy
    J->>T: Checkpoint barrier n
    T->>D: Hard-link live SSTs into checkpoint n (metadata only)
    T->>J: Ack checkpoint n
    Note over T,D: Crash
    J->>T: Restore new task from checkpoint n
    T->>D: Load metadata, read SSTs on demand
    T->>C: Warm cache from accessed files
```

The pieces, from the paper ([Mei et al., VLDB 2025](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)):

- **Shared files.** A unified file system layer tracks logical-to-physical mappings and reference counts; "state backends create hard-links for state files to be checkpointed", turning checkpointing "from a data-intensive operation to a lightweight reference creation" (§5.2). The JobManager delegates deletion, and files are removed only when their reference count reaches zero.
- **Cache.** An in-memory block cache plus "a file-based secondary cache on local disks" that replicates SST files, evicted LRU, with files whose access frequency passes a threshold periodically loaded back (§5.4).
- **Asynchronous execution.** Remote reads are about 100× slower than local ones ([Mei, 2025](https://www.alibabacloud.com/blog/flink-state-management-a-journey-from-core-primitives-to-next-generation-incremental-computation_602503)), so the asynchronous execution controller keeps processing other keys while a read is in flight. It "enforces a single active in-flight computation per key" and parks conflicting records in a blocking buffer; watermarks and checkpoint epochs are queued and emitted only when they reach the head of the queue, preserving event-time order (§4.3, §4.5).
- **Remote compaction.** Stateless compactor workers run compactions as a service, assigned round-robin; the paper calls it experimental (§3.3, §5.3). See [[Disaggregated LSMs and Compaction Offload]].

Results against Flink 1.20: 16× faster recovery, 12× faster scale-in, 49× faster scale-out; without a cache, I/O-heavy queries lost 48% throughput; stateful operators used about 30% more CPU (§6). In Flink's own configuration, ForSt is enabled with `state.backend.type: forst`, and DataStream jobs have to use the new asynchronous State V2 APIs to benefit ([FLIP-427](https://cwiki.apache.org/confluence/display/FLINK/FLIP-427%3A+ForSt+-+Disaggregated+state+Store); [Mei, 2025](https://www.alibabacloud.com/blog/flink-state-management-a-journey-from-core-primitives-to-next-generation-incremental-computation_602503)).

### Remote Primary: RisingWave Hummock

*Hummock is one shared LSM tree on S3 for a whole cluster, versioned by barrier epoch. Compute nodes write SSTs per epoch, a manager on the meta node commits versions, and separate compactor nodes merge files.*

```mermaid
sequenceDiagram
    participant M as Meta node (Hummock manager)
    participant E as Compute node executors
    participant B as Shared buffer
    participant S as S3
    M->>E: Inject barrier (epoch N)
    E->>B: Seal epoch N-1 memtables (immutable)
    B->>S: Build and upload SSTs tagged epoch N-1
    B->>M: Report uploaded SSTs
    M->>M: All nodes reported: commit epoch N-1, new version
    Note over E,M: Readers use version plus read epoch
```

- **Write path.** Executors write into a per-executor mutable memtable; when an epoch ends it becomes immutable in the node's *shared buffer*, whose purpose is to "batch writes on worker node level, so as to reduce SST number" ([shared buffer doc](https://risingwavelabs.github.io/risingwave/design/shared-buffer.html)). The client builds SSTs (about 64 KB data blocks plus a meta file), uploads them and notifies the manager; once every node has flushed, the epoch is committed and a new **version** (file list plus `max_committed_epoch`) is installed. Only one checkpoint runs at a time ([design doc](https://risingwavelabs.github.io/risingwave/design/state-store-overview.html)).
- **Reads during a checkpoint.** A read combines all SSTs, including uncommitted ones, read at the previous checkpoint's epoch, with the memtable of the epoch being checkpointed, which together give a consistent view ([shared buffer doc](https://risingwavelabs.github.io/risingwave/design/shared-buffer.html)).
- **Cadence.** Checkpoints run every 10 seconds by default, so recovery replays about ten seconds of input, while data can appear in query results in about one second ([Xiao, 2023, updated June 2026](https://www.risingwave.com/blog/hummock-a-storage-engine-designed-for-stream-processing/)).
- **Keeping S3 off the hot path.** "S3 is the durable layer - not the query path": reads go to memory, then a per-node disk cache managed by Foyer, and only then to S3; RisingWave states sub-100 ms latency as a design goal, with no benchmark in the post ([Wu, July 2025](https://www.risingwave.com/blog/sub-100ms-stream-processing-s3-cloud-native)). Hot operator state stays in memory after a barrier and is evicted only under pressure ([Huang, 2022](https://risingwave.com/blog/state-management-for-cloud-native-streaming-getting-to-the-core/)).
- **Compaction.** Leveled, run by standalone compactor nodes; files from one barrier form an overlapping sub-level in L0, and intra-L0 merges are limited to write amplification of about 3 ([Xiao](https://www.risingwave.com/blog/hummock-a-storage-engine-designed-for-stream-processing/)). Serverless compactor pools are covered in [[Disaggregated LSMs and Compaction Offload]].

The difference from ForSt: ForSt is still one LSM per task that happens to live remotely, while Hummock is a single store shared by every operator and every materialized view in the cluster, with the meta node as the one owner of the version history. That shared-ownership model is what [[Disaggregated LSMs and Compaction Offload#Who Owns the Tree|"who owns the tree"]] discusses.

### Shared Arrangements

*Differential Dataflow treats state as an index other queries can attach to. One operator maintains a sharded, multiversioned trace of updates; many readers use it at their own logical times.*

An arrangement is a trace, "an append-only list of immutable batches of update triples" (data, time, diff), indexed by key, with background merging that keeps the number of batches logarithmic ([McSherry et al., PVLDB 2020](https://arxiv.org/pdf/1812.02639)). Readers hold handles with a frontier; when every reader has advanced past a time, the arrangement can merge older updates together, keeping memory bounded (the paper proves this compaction correct and optimal). A new query that needs the same key can attach and produce correct results at once. On TPC-H, sharing cut query installation from 1 to 2 seconds to milliseconds, update latency about 2×, and memory 2 to 3× (about 4× on a graph workload), but only "in the cases where actual sharing occurs". This is the frontier machinery of [[Progress Tracking in Dataflows]] applied to storage, and it is how [[Materialized Views and Derived Data|materialized views]] in Materialize share indexes.

### Version Garbage Collection

*A multiversioned store needs a rule for which versions are safe to drop. Every design uses the same shape of rule: keep everything newer than the oldest epoch anyone might still read, plus one version at or below it.*

Hummock keeps a key-value pair "if it is the latest version or if its epoch is above the epoch low watermark" ([design doc](https://risingwavelabs.github.io/risingwave/design/state-store-overview.html)); the low watermark (a "safe epoch") is the minimum of the epochs pinned by unfinished queries and the committed barrier ([Xiao](https://www.risingwave.com/blog/hummock-a-storage-engine-designed-for-stream-processing/)). Snapshot pins keep versions from compaction; version pins keep files from the vacuum task.

$$
\mathrm{keep}(k, e_i) \iff e_i > e_{\text{safe}} \;\lor\; e_i = \max\{\, e_j : (k, e_j) \in \text{store},\ e_j \le e_{\text{safe}} \,\}
$$

*In words:* keep every version a pinned reader might need, which is everything after the safe epoch plus the one version each such reader would see at the safe epoch itself. *Example:* `user:42` has versions at epochs 100, 105, 110 and 115, and the oldest pinned query reads at 112, so $e_{\text{safe}} = 112$. Compaction keeps 110 (what a reader at 112 sees) and 115, and drops 100 and 105. If a slow ad-hoc query pins epoch 101, the safe epoch falls to 101 and 100 must stay until it finishes, which is how a long query bloats a streaming store just as a long transaction bloats a database ([[MVCC and Version Garbage Collection]]).

This is separate from *logical* expiry: window and join state should be deleted once the [[Watermarks and Late Data|watermark]] passes, which is an operator decision that issues deletes; version GC then reclaims the space.

### Moving State When You Rescale

*Rescaling an embedded store means moving bytes; the research question is how to move them without stalling the job. Remote stores move ownership instead of bytes, and the newest work does the same for embedded stores.*

| Approach | What moves | Reported result |
|---|---|---|
| Stop, download, restart | Whole slice, before resuming | Over 5 minutes for 290 GB at Alibaba ([Mei et al.](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)) |
| Megaphone (fluid migration) | Bins of keys at chosen timestamps, coordinated by frontiers | NEXMark Q4 spike above 2 s all-at-once versus about 100 ms batched; avoids about 30 GiB of temporary memory ([Hoffmann et al.](https://arxiv.org/pdf/1812.01371)) |
| Rhino (handover) | State replicated ahead, then handed over | 15× faster reconfiguration than the state of the art ([Del Monte et al.](https://www.doi.org/10.1145/3318464.3389723)) |
| Remote primary (ForSt, Hummock) | Metadata and ownership; data read on demand | 49× faster scale-out than Flink 1.20 ([Mei et al.](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)) |
| Koala (lazy per-key) | Ownership first; each key fetched from the old owner on first use; cold state stays put | Backlog cleared up to 23× faster than DRRS, 8.7× less state moved ([Huang et al., 2026](https://arxiv.org/pdf/2610.28939)) |

## ***Where It Is Now***
---
*As of December 2026, remote-primary state is shipping but still marked experimental in Flink, Kafka Streams has closed its biggest exactly-once gap, and research has moved to hiding remote latency and moving less state.*

- **Flink.** ForSt arrived in Flink 2.0 (March 2025). Flink's state backends page says the ForSt backend "is still in the experimental stage and is not fully available for production"; it always takes asynchronous incremental snapshots and does not support canonical savepoints, full snapshots, the changelog backend or file-merging checkpoints ([Flink docs](https://ci.apache.org/projects/flink/flink-docs-stable/docs/ops/state/state_backends)). The copy I read showed 2.0.0 dependencies, so I couldn't confirm the wording is unchanged in 2.3. In SQL, not every operator supports asynchronous state yet, and unsupported ones fall back to synchronous access (from a preview copy of the disaggregated-state docs; unconfirmed on the official site). The Flink 2.3 announcement (June 25, 2026) says nothing about ForSt; its state-related changes are checkpoints that can complete while a job is still recovering from an unaligned checkpoint (off by default) and a rescale history for the adaptive scheduler ([announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/)). Alibaba reports, for one logistics workload, recovery and rescale under 10 seconds and checkpoints in 3 to 4 seconds regardless of state size; these are vendor numbers from one setup ([Mei, 2025](https://www.alibabacloud.com/blog/flink-state-management-a-journey-from-core-primitives-to-next-generation-incremental-computation_602503)).
- **Kafka Streams.** Kafka 4.4.0 (October 22, 2026) added transactional state stores (KIP-892, off by default): "state stores are no longer wiped and rebuilt on error under exactly-once processing", plus IQv2 queries that return record headers from headers-aware stores (KIP-1356) ([announcement](https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/)). KIP-1035 (offsets inside the store) is a prerequisite and shows as accepted; I couldn't confirm which release first shipped it.
- **Spark.** On Databricks, RocksDB is the default state store and changelog checkpointing is on by default from DBR 17.3 LTS, with automatic per-node memory caps ([docs](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md)). In Apache Spark, the checkpoint-structure V2 epic is still open ([SPARK-49374](https://issues.apache.org/jira/browse/SPARK-49374)).
- **RisingWave.** Hummock remains S3-primary with memory and Foyer disk caches and elastic compaction ([Wu, 2025](https://www.risingwave.com/blog/sub-100ms-stream-processing-s3-cloud-native)).
- **Research, 2026.**
  - *Keyed prefetching* (Zapridou and Ailamaki, EPFL, arXiv March 2026): upstream "lookahead" operators already know the keys a downstream stateful operator will need, so they send exact (key, event-time) hints over a side channel; a timestamp-aware cache holds the prefetched entries. Built on Flink 2.0 (tested with RocksDB and with Redis as remote state), it cut p999 latency 1.34 to 11× against LRU, Clock and Async I/O baselines without losing throughput ([arXiv 2603.19890](https://arxiv.org/pdf/2603.19890)).
  - *Koala* (Huang et al., Northeastern and Boston University, arXiv October 2026): separates key ownership from state location, so a reconfiguration finishes once routing changes and state follows lazily per key ([arXiv 2610.28939](https://arxiv.org/pdf/2610.28939)). Neither paper names a venue yet.

## ***Trade-offs & Open Problems***
---
*Every design trades read latency against recovery speed and cost. The open problems are about making remote state as fast as local state, and about bounding what old versions and long queries cost.*

| Choice | Wins | Costs |
|---|---|---|
| Embedded + snapshot | Local reads; mature (RocksDB) | Disk-bound state size; slow recovery and rescale; upload spikes at checkpoints |
| Embedded + changelog | Small steady checkpoints; standby replicas | Replay time; log storage; exactly-once needed KIP-892 to stop rebuilding |
| Remote primary + cache | State size bounded by object storage; near-instant recovery and rescale | Remote reads (about 100× slower), cache misses on new workers, about 30% more CPU, more object-store requests |
| Shared arrangements | Memory and latency savings when queries share keys | Benefits only with real sharing; in-memory by design |

Open problems:

- **Hiding remote latency.** Asynchronous execution helps only when there is other work to do; workloads with little I/O don't benefit ([Mei et al., §6.2](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)). Prefetching needs keys known upstream, which not every plan has ([arXiv 2603.19890](https://arxiv.org/pdf/2603.19890)). See [[Caching and Invalidation]] and [[Hot Keys and Cache Stampedes]] for the cache side.
- **Metadata on recovery.** ForSt still has to load metadata to rebuild its instance, slower on object storage; the authors plan to merge metadata reads at startup ([Mei et al., §6.1](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf)).
- **Object-store request costs.** RisingWave reports that in some setups S3 request costs exceeded compute costs ([Wu, 2025](https://www.risingwave.com/blog/sub-100ms-stream-processing-s3-cloud-native)); batching per epoch and caching are the levers. See [[Object Storage]].
- **Lineage correctness.** Retried or speculative tasks can fork a store's history; Spark's V2 work shows that changelog replay needs unique, never-overwritten files and recorded lineage ([SPARK-49374](https://issues.apache.org/jira/browse/SPARK-49374)). The same lesson applies to any [[Idempotency and Exactly-Once Effects|exactly-once]] pipeline.
- **Long readers.** Ad-hoc queries on a streaming database pin old epochs and hold back version GC, the streaming version of a long transaction.
- **State that leaves the engine.** Some systems now expose state or results as tables in open formats ([[Streams as Lakehouse Tables]]); whether operator state itself should be queryable that way is unsettled.

## ***Resources***
---
*Start with the ForSt paper and the Hummock design doc for the two remote-primary designs, then KIP-892 for the changelog design's exactly-once fix.*

**Papers**
- [Disaggregated State Management in Apache Flink 2.0](https://www.vldb.org/pvldb/vol18/p4846-mei.pdf): Mei et al., VLDB 2025. ForSt, asynchronous execution, remote compaction, measurements.
- [State Management in Apache Flink](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf): Carbone et al., PVLDB 2017. Key groups, incremental snapshots.
- [Shared Arrangements](https://arxiv.org/pdf/1812.02639): McSherry, Lattuada, Schwarzkopf, Roscoe, PVLDB 2020.
- [Megaphone](https://arxiv.org/pdf/1812.01371): Hoffmann et al., PVLDB 2019. Fluid state migration.
- [Rhino](https://www.doi.org/10.1145/3318464.3389723): Del Monte et al., SIGMOD 2020. TB-scale state handover.
- [MillWheel](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2015_2016/papers/akidau_vldb_2013.pdf): Akidau et al., VLDB 2013. Per-key state in an external replicated store.
- [Koala](https://arxiv.org/pdf/2610.28939): Huang et al., arXiv 2026. Lazy per-key reconfiguration.
- [Keyed Prefetching](https://arxiv.org/pdf/2603.19890): Zapridou and Ailamaki, arXiv 2026. Hiding state I/O with upstream key hints.

**Design docs and proposals**
- [Hummock state store overview](https://risingwavelabs.github.io/risingwave/design/state-store-overview.html) and [shared buffer](https://risingwavelabs.github.io/risingwave/design/shared-buffer.html): RisingWave design docs.
- [FLIP-427: ForSt](https://cwiki.apache.org/confluence/display/FLINK/FLIP-427%3A+ForSt+-+Disaggregated+state+Store): Flink proposal.
- [KIP-892](https://cwiki.apache.org/confluence/display/KAFKA/KIP-892:+Transactional+Semantics+for+StateStores) and [KIP-1035](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1035:+StateStore+managed+changelog+offsets): Kafka Streams transactional stores and in-store offsets.
- [SPARK-49374](https://issues.apache.org/jira/browse/SPARK-49374): Spark state store checkpoint structure V2.

**Docs and engineering posts**
- [Kafka Streams architecture](https://kafka.apache.org/44/streams/architecture/): state stores, changelogs, standby replicas.
- [Flink state backends](https://ci.apache.org/projects/flink/flink-docs-stable/docs/ops/state/state_backends): HashMap, RocksDB and ForSt backends.
- [Kafka 4.4.0 announcement](https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/) and [Flink 2.3.0 announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/).
- [Databricks RocksDB state store](https://docs.databricks.com/aws/en/structured-streaming/rocksdb-state-store.md): changelog checkpointing, memory caps.
- [Hummock: A Storage Engine Designed for Stream Processing](https://www.risingwave.com/blog/hummock-a-storage-engine-designed-for-stream-processing/) (Xiao), [State Management for Cloud Native Streaming](https://risingwave.com/blog/state-management-for-cloud-native-streaming-getting-to-the-core/) (Huang) and [Sub-100ms on S3](https://www.risingwave.com/blog/sub-100ms-stream-processing-s3-cloud-native) (Wu): RisingWave posts.
- [Flink State Management: from core primitives to incremental computation](https://www.alibabacloud.com/blog/flink-state-management-a-journey-from-core-primitives-to-next-generation-incremental-computation_602503): Yuan Mei, Alibaba Cloud, August 2025.

## ***Related Notes***
---
*The dataflow model above this store, the LSM and snapshot machinery below it, and the neighbors that solve the same problems for databases.*

- [[Stream Processing]] — The engines and checkpoint protocols that use these stores.
- [[Watermarks and Late Data]] — When window state can be purged.
- [[Distributed Snapshots]] — Consistent checkpoints across tasks.
- [[Checkpointing]] — Checkpoint cadence and recovery cost in general.
- [[Progress Tracking in Dataflows]] — Frontiers, which drive arrangement compaction and Megaphone's migrations.
- [[LSM Trees]] — RocksDB, ForSt and Hummock are all LSM trees.
- [[Disaggregated LSMs and Compaction Offload]] — Remote compaction for ForSt and Hummock.
- [[Disaggregated Systems]] — Separating compute from state.
- [[Object Storage]] — Where remote-primary state lives.
- [[MVCC and Version Garbage Collection]] — Epoch versions and the safe-epoch rule.
- [[Write-Ahead Logging]] — The changelog design is a WAL by another name.
- [[Logs and Streaming]] — Kafka changelog topics and transactions.
- [[Idempotency and Exactly-Once Effects]] — What exactly-once state requires end to end.
- [[Materialized Views and Derived Data]] — Shared arrangements and streaming views.
- [[Streams as Lakehouse Tables]] — Exposing streaming data as open tables.
- [[Partitioning]] — Key groups and vnodes as fixed partitions.
- [[Caching and Invalidation]] — The cache tier in front of remote state.
- [[Tail Latency and Hedging]] — Why remote state reads hurt p99.
