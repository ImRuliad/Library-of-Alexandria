---
tags:
  - distributed-systems
  - data-and-storage
  - crash-consistency
  - durability
  - fsync
  - file-systems
  - storage
  - testing
status: complete
sources:
  - https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf
  - https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan
  - https://blog.acolyer.org/2017/03/08/redundancy-does-not-imply-fault-tolerance-analysis-of-distributed-storage-reactions-to-single-errors-and-corruptions/
  - https://www.usenix.org/conference/fast18/presentation/alagappan
  - https://www.usenix.org/system/files/conference/fast18/fast18-alagappan.pdf
  - https://www.usenix.org/conference/osdi18/presentation/mohan
  - https://www.cs.utexas.edu/~vijay/optfs.htm
  - https://research.cs.wisc.edu/wind/Publications/optfs-sosp13.html
  - https://www.usenix.org/conference/fast13/understanding-robustness-ssds-under-power-fault
  - https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html
  - https://lwn.net/Articles/322823/
  - https://lwn.net/Articles/752063/
  - https://wiki.postgresql.org/wiki/Fsync_Errors
  - https://danluu.com/deconstruct-files/
  - https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf
  - https://jepsen.io/filesystem
  - https://jepsen.io/analyses/nats-2.12.1
  - https://pdos.csail.mit.edu/6.824/notes/l-raft2.txt
  - https://lwn.net/Articles/974578/
  - https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8
  - https://docs.kernel.org/filesystems/ext4/atomic_writes.html
  - https://lwn.net/Articles/1020591
  - https://lwn.net/Articles/1072019/
  - https://lwn.net/Articles/1066981/
  - https://lkml.rescloud.iu.edu/2608.2/04478.html
  - http://www.mail-archive.com/pgsql-hackers@lists.postgresql.org/msg220309.html
  - https://dev.mysql.com/doc/refman/9.7/en/innodb-doublewrite-buffer.html
  - https://homes.cs.washington.edu/~baris/public/crash-consistency-testing.pdf
  - https://www.usenix.org/system/files/fast25-jiao.pdf
  - https://www.usenix.org/conference/osdi25/presentation/leblanc
  - https://www.usenix.org/conference/osdi25/presentation/pan
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Persistence Stack|The Persistence Stack]]
    - [[#Atomicity and Ordering, Separately|Atomicity and Ordering, Separately]]
    - [[#What fsync Promises|What fsync Promises]]
    - [[#Crash States|Crash States]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Update Protocols Applications Use|Update Protocols Applications Use]]
    - [[#Torn Writes and Untorn Writes|Torn Writes and Untorn Writes]]
    - [[#When the Device Lies|When the Device Lies]]
    - [[#Crash Consistency in Replicated Systems|Crash Consistency in Replicated Systems]]
    - [[#Testing for Crash Consistency|Testing for Crash Consistency]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Crash consistency asks what state your data is in after power is cut at the worst possible moment. File systems promise much less than most code assumes, so every durable system needs an explicit update protocol, a way to tell a torn write from corruption, and tests that actually crash it. In a replicated system a single node that forgets what it promised can break safety for the whole cluster.*

- **The contract is thin.** A `write()` reaches only the page cache; `fsync()` asks for durability of one file, not its directory entry, and not ordering against other files. On macOS, plain `fsync()` doesn't even flush the drive's cache; that takes `F_FULLFSYNC` ([Apple man page](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html)).
- **Applications get it wrong, even the careful ones.** ALICE (OSDI 2014) found 60 crash vulnerabilities in 11 widely used applications, including LevelDB, SQLite, PostgreSQL, Git, HDFS and ZooKeeper, depending on which of 16 file-system configurations they ran on ([Pillai et al.](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)).
- **Redundancy doesn't save you automatically.** One corrupted or failed block on one node caused data loss, silent corruption or unavailability in all eight distributed stores CORDS tested, including Kafka, ZooKeeper, Cassandra and Redis ([Ganesan et al., FAST 2017](https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan)). Protocol-aware recovery fixes this by repairing from peers instead of truncating ([[#Crash Consistency in Replicated Systems|below]]).
- **Torn writes are getting a real API.** Linux has `RWF_ATOMIC` untorn writes for direct I/O (block layer 6.11, ext4 6.13, XFS 6.16), which lets databases skip doublewrite buffers on supporting hardware ([Oracle](https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8)).
- **Now (Dec 2026):** LSFMM+BPF 2026 debated atomic *buffered* writes for PostgreSQL, whose full-page writes cost about 1.7x in throughput in Andres Freund's numbers ([LWN, May 2026](https://lwn.net/Articles/1072019/)); a PostgreSQL doublewrite-buffer patch is under review (Feb 2026). Testing has moved from crashing file systems to crashing applications and clusters: LazyFS in Jepsen, Pathfinder (OOPSLA 2025), and verified crash safety in PoWER (OSDI 2025).

## ***The Problem***
---
*A durable system makes a promise ("committed") and then relies on a stack of caches, schedulers and firmware to keep it through a power cut. Every layer reorders, batches or splits writes for speed, and none of them promise to preserve the order or atomicity the application had in mind.*

Take the most ordinary update: replace a config file with a new version. The obvious code opens the file, truncates it, writes the new contents and closes it. A crash after the truncate and before the data reaches disk leaves an empty file. In 2009 Ubuntu users on ext4 found exactly this: after a crash, "pretty much any file written to by any application (during the previous boot) was 0 bytes" ([LWN, March 2009](https://lwn.net/Articles/322823/)).

Databases have the same problem at a larger scale:

| Step the application thinks of as one | What the stack actually does | What a crash can leave |
|---|---|---|
| Append a log record | Copies into page cache; writes data and the file's new size separately | Garbage or zeros at the end of the log ([ALICE](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)) |
| Write a 16 KB database page | Splits into 4 KB blocks or 512 B sectors | Half old, half new (a torn page) |
| Create a new log file and write to it | Writes the file's blocks; the directory entry is separate metadata | Data on disk but no name pointing to it |
| `fsync()` the file | Flushes the file and asks the device to flush its cache | Nothing, if the device or OS ignores the flush |
| Acknowledge a write to a client | Network reply sent before or after the flush | A client told "committed" for data that is gone |

A distributed system multiplies this. Each replica runs the same fragile protocol on its own disk, and the consensus protocol above assumes each node either remembers what it said or is visibly dead. A node that restarts having silently forgotten a vote or an acknowledged log entry is neither: it is a node with **amnesia**, and amnesia is not in the crash-stop or crash-recovery models of [[Failure Models]].

So a crash-consistent system has to answer four questions:

1. **What is the atomic unit?** Which writes survive whole or not at all?
2. **What is the order?** Which writes can reach disk before which others?
3. **What does "durable" mean?** When is it safe to acknowledge, and is that true on this OS, file system and device?
4. **How does recovery tell a crash from corruption?** A torn tail is normal after a crash; the same bytes in the middle of a log mean data was lost.

## ***Foundations***
---
*Four ideas carry the topic: the stack a write passes through, the separation of atomicity from ordering, what fsync actually promises, and the idea of a crash state as the set of things that could be on disk at once.*

### The Persistence Stack

*Every layer between `write()` and the platter is a cache that can lose, reorder or split writes. Durability is a request passed down the stack, and each layer can drop it.*

```mermaid
flowchart TB
    A["Application buffer"] -->|write| B["OS page cache"]
    B -->|writeback or fsync| C["File system: journal, CoW tree or log"]
    C -->|bios, FUA, flush| D["Block layer and IO scheduler"]
    D --> E["Device volatile write cache"]
    E -->|power-loss protection or flush| F["Media: NAND or platter"]
```

- **Page cache.** Holds dirty data until writeback; buffered data may not reach the device until about 30 seconds later or an explicit `fdatasync()` ([LWN, 2024](https://lwn.net/Articles/974578/)). The 2009 ext4 episode turned on delayed allocation keeping unallocated data around for about a minute, versus about five seconds of exposure on ext3 ([LWN, 2009](https://lwn.net/Articles/322823/); [[Page Cache and Memory Reclaim]]).
- **File system.** Decides what is atomic and in what order metadata and data land: journaling modes, copy-on-write trees, or logs ([[File Systems]], [[Copy-on-Write File Systems]], [[Flash and Log-Structured File Systems]]).
- **Block layer.** Can reorder requests; the file system uses flush and FUA (force unit access) requests to pin down order and durability ([[Block Layer and IO Schedulers]]).
- **Device.** Has its own volatile write cache. Enterprise drives with power-loss protection persist that cache on power failure; others may lose or reorder it ([[#When the Device Lies|below]]).

### Atomicity and Ordering, Separately

*Two independent properties decide what a crash leaves: whether one operation can be partly applied, and whether a later operation can persist before an earlier one. Most bugs come from assuming one or both.*

Pillai et al. call these the file system's **persistence properties** and measured them across ext2, ext3, ext4, ReiserFS, Btrfs and XFS in 16 configurations ([ALICE, OSDI 2014](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)):

| Property | What they found |
|---|---|
| Single-sector overwrite | Atomic on every tested file system |
| Append | Atomic only with extra machinery; ext2 and writeback modes can leave garbage |
| Multi-block append | Not atomic, though a prefix usually survives |
| Directory operations (rename, link) | Appeared atomic on journaling and copy-on-write file systems |
| Ordering of operations | Kept in order only by data-journaling modes and ext2 in sync mode; delayed allocation can persist an append after later operations; Btrfs and ext2 can reorder directory operations |

And the applications assumed more than they got: 10 of 11 assumed some file-system update was atomic, and 7 of 11 had trouble recovering when operations persisted out of order.

Optimistic Crash Consistency (SOSP 2013) made the separation explicit: journaling is slow largely because file systems enforce ordering with expensive cache flushes, so OptFS "decoupl[es] ordering and durability" and gives applications two primitives, `osync()` for ordering only and `dsync()` for durability, at up to 10x ext4's performance on some workloads ([Chidambaram et al.](https://www.cs.utexas.edu/~vijay/optfs.htm); [ADSL](https://research.cs.wisc.edu/wind/Publications/optfs-sosp13.html)).

### What fsync Promises

*fsync makes one file's data and metadata durable. It says nothing about the directory entry that names the file, nothing about other files, and on some systems not even the drive's cache.*

- **One file, not its name.** A newly created file's directory entry lives in the parent directory, so the directory needs its own `fsync`. ZooKeeper didn't persist directory entries for new log files, which ALICE flagged as a data-loss bug ([Pillai et al.](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)).
- **Not the drive cache, on macOS.** Apple's man page says `fsync()` "will flush all data from the host to the drive", but the drive "may not physically write the data to the platters for quite some time and it may be written in an out-of-order sequence"; databases that need strict ordering should use `F_FULLFSYNC` ([Apple](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html)).
- **Errors are not retryable.** After a failed writeback, Linux typically marks the pages clean, so a retried `fsync()` can succeed while the data is gone; PostgreSQL now PANICs instead ([LWN, April 2018](https://lwn.net/Articles/752063/); [PostgreSQL wiki](https://wiki.postgresql.org/wiki/Fsync_Errors)). The full fsyncgate story is in [[Write-Ahead Logging#When fsync Lies or Fails|Write-Ahead Logging]].

### Crash States

*A crash state is one possible disk image after a crash. A protocol is crash-consistent if recovery succeeds from every crash state the file system and device are allowed to produce, not just the likely ones.*

Write the sequence of operations an application issues as $o_1, o_2, \ldots, o_n$, and say a crash happens after $o_k$ was issued. A crash state is a set of operations $S$ that made it to disk. The file system's persistence properties decide which $S$ are possible:

$$
S \in \mathcal{C}_{FS}(o_1 \ldots o_k), \qquad \text{correct} \iff \forall S \in \mathcal{C}_{FS}:\ \text{recover}(S) \models \text{Inv}
$$

*In words:* list every disk image the file system could legally leave after a crash at any point, run recovery on each, and check the application's invariant (say, "every acknowledged key is readable"). One bad image is a bug, even if it needs an unlucky reordering to appear.

*Worked example.* An application appends 8 KB to `log` ($o_1$), then renames `tmp` over `current` ($o_2$), then acknowledges. On a file system that keeps order, the possible states are $\{\}$, $\{o_1\}$, $\{o_1, o_2\}$, plus $\{o_1'\}$, a torn prefix of the append. With delayed allocation that may reorder an append after a rename, $\{o_2\}$ is also possible: `current` points to the new version but the log entry it depends on is missing. The ALICE tool computes exactly these sets from an application's system-call trace and an abstract persistence model ([Pillai et al.](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)).

## ***How We Got Here***
---
*The field moved from making file systems consistent (fsck, journaling, copy-on-write), to finding out that applications on top were not, to finding that distributed systems built from those applications weren't either. Each step widened who has to care.*

```mermaid
timeline
    title Crash consistency, from file systems to clusters
    Before 2009 : fsck after every crash, then journaling, soft updates and copy-on-write
    2009 : ext4 delayed allocation empties files written just before crashes
    2013 : OptFS splits ordering from durability; 13 of 15 SSDs misbehave under power faults
    2014 : ALICE finds 60 vulnerabilities in 11 applications
    2017 : CORDS shows single-block faults break 8 distributed stores
    2018 : fsyncgate; protocol-aware recovery (CTRL); CrashMonkey and ACE
    2024 : LazyFS in Jepsen; RWF_ATOMIC merged in Linux 6.11
    2025 : XFS atomic writes (6.16); Jepsen NATS power-failure findings; PoWER verified crash safety
    2026 : LSFMM debates buffered atomic writes; PostgreSQL doublewrite patch
```

- **File systems first.** Early file systems needed fsck after every crash. Journaling, soft updates and copy-on-write made the file system's own metadata consistent; [[File Systems]] and [[Copy-on-Write File Systems]] cover these, with the OSTEP crash-consistency chapter as their source.
- **2009: the contract surfaces.** ext3's default `data=ordered` mode had flushed data before metadata, so applications that skipped `fsync()` usually got away with it. ext4's delayed allocation widened the loss window, and Ted Ts'o's position was that POSIX "never really made any such guarantee". ext4 added heuristics in 2.6.30 that force block allocation on truncate-and-rewrite and on rename-over, but the lasting conclusion was that applications must call `fsync()` themselves ([LWN](https://lwn.net/Articles/322823/)).
- **2013: devices.** Zheng et al. cut power to 15 SSDs from five vendors over 3,000 times; 13 showed bit corruption, shorn writes, unserializable writes, metadata corruption or total device failure ([FAST 2013](https://www.usenix.org/conference/fast13/understanding-robustness-ssds-under-power-fault)).
- **2014: applications.** ALICE turned "is my update protocol right?" into a systematic search ([[#Testing for Crash Consistency|below]]).
- **2017 to 2018: distributed systems.** CORDS (FAST 2017) and protocol-aware recovery (FAST 2018) showed that local storage faults become global bugs in replicated systems. In the same year PostgreSQL discovered fsyncgate ([LWN](https://lwn.net/Articles/752063/)).
- **2018 onward: testing at scale.** CrashMonkey and ACE automated file-system crash testing; LazyFS (2024) and Jepsen brought lost-unsynced-write faults to cluster tests.

## ***How It Works***
---
*A crash-consistent system combines a small set of update protocols (write-ahead, atomic replace, checksummed append), a way to get untorn page writes, defenses against devices that lie, recovery that distinguishes crash from corruption, and tests that enumerate crash states.*

### Update Protocols Applications Use

*There are only a few safe patterns, and each depends on specific flushes in a specific order. Leaving out any one, especially the directory fsync, is the classic bug.*

**Atomic replace (copy, flush, rename, flush directory).** The standard way to replace a whole small file:

```mermaid
sequenceDiagram
    participant App
    participant FS as File system
    App->>FS: write new contents to tmp
    App->>FS: fsync(tmp)
    Note over App,FS: crash here: old file intact, tmp may be partial
    App->>FS: rename(tmp, current)
    Note over App,FS: crash here: either name may survive, depends on FS
    App->>FS: fsync(parent directory)
    Note over App,FS: only now is the new name durable
    App->>App: acknowledge
```

The first `fsync` is what ext4's 2009 heuristics were patching around: without it, the rename can reach disk before the data ([LWN](https://lwn.net/Articles/322823/)). Git's bug in ALICE was exactly this, appends that had to persist before a rename ([Pillai et al.](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)). Even with both flushes, Dan Luu points out that POSIX only calls `rename` atomic "with respect to normal operation", not across crashes, and recommends an undo or redo log with checksums for anything that must be portable ([Luu, "Files are fraught with peril"](https://danluu.com/deconstruct-files/)).

**Write-ahead logging.** Log the change, flush the log, then update in place; recovery replays or undoes from the log. This is the general pattern for databases and covered in [[Write-Ahead Logging]].

**Checksummed append.** A log that only ever appends still faces garbage at the tail: LevelDB's log could contain "garbage" after a crash that its recovery didn't handle ([ALICE](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)). Each record therefore carries a length and checksum, and recovery stops at the first record that fails. That rule is right after a crash and wrong after corruption, which is the problem protocol-aware recovery solves ([[#Crash Consistency in Replicated Systems|below]]).

**Write once, then flip a pointer.** Immutable files plus a small, atomically replaced manifest: [[LSM Trees]] SSTables, [[Lakehouse Table Formats]] commits, and the metadata file of a distributed training checkpoint ([[Checkpointing]]). The data files never need crash consistency; only the pointer does.

### Torn Writes and Untorn Writes

*Databases write pages of 8 to 16 KB, devices guarantee less, so a crash can leave half a page. The old fixes write data twice; the new fix asks the hardware for an untorn write.*

| Approach | How | Cost | Used by |
|---|---|---|---|
| Full-page images in the WAL | First change to a page after a checkpoint logs the whole page | WAL volume; LWN reports about 1.7x lower TPS and 14x more WAL in Freund's benchmark | PostgreSQL `full_page_writes` |
| Doublewrite buffer | Write pages to a separate area first, fsync, then in place | Extra sequential write | InnoDB; proposed for PostgreSQL in 2026 |
| Copy-on-write file system | Never overwrite a block in place | Fragmentation, fsync latency | ZFS (PostgreSQL can turn off full-page writes on it) |
| Immutable files | Never overwrite at all | Compaction | LSM engines |
| Hardware untorn writes | `RWF_ATOMIC` direct I/O, aligned, power-of-two size within device limits | Needs device support (or XFS's software fallback) and direct I/O | MySQL on XFS atomic writes (Oracle UEK8) |

The `RWF_ATOMIC` API, presented by John Garry and Ted Ts'o at LSFMM+BPF 2024, adds a `pwritev2()` flag requesting torn-write protection; applications still need `RWF_SYNC` for persistence, and `statx()` reports the minimum and maximum atomic sizes. NVMe writes are implicitly atomic below a device limit, while SCSI uses a separate atomic-write command ([LWN, May 2024](https://lwn.net/Articles/974578/)). Support landed in the block layer and NVMe and SCSI drivers in Linux 6.11, MD RAID in 6.13, device-mapper in 6.14 and XFS in 6.16, where XFS can also fall back to a software, copy-on-write atomic write when the device has no hardware support ([Oracle, August 2025](https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8)). ext4 supports single-block atomic writes "since v6.13" and multi-block atomic writes with bigalloc, but explicitly not software or copy-on-write emulation ([kernel docs](https://docs.kernel.org/filesystems/ext4/atomic_writes.html); [patch series, May 2025](https://lwn.net/Articles/1020591)).

For InnoDB the payoff is skipping the doublewrite buffer: "a good copy of the page is always available from the InnoDB data files" ([Oracle](https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8)). MySQL's own docs still describe automatic doublewrite disabling only for Fusion-io hardware, and offer a `DETECT_ONLY` mode that writes only metadata to the doublewrite buffer to detect, not repair, torn pages ([MySQL 9.7 docs](https://dev.mysql.com/doc/refman/9.7/en/innodb-doublewrite-buffer.html)).

### When the Device Lies

*Every protocol above assumes a completed flush means the bytes survive power loss. Field tests show that consumer devices often break that assumption, which is why datacenter storage insists on power-loss protection.*

- **Power-fault tests.** 13 of 15 SSDs misbehaved under power faults, with failures including shorn writes (part of a write lost) and unserializable writes (the final state matches no serial order of the writes) ([Zheng et al., FAST 2013](https://www.usenix.org/conference/fast13/understanding-robustness-ssds-under-power-fault)).
- **Power-loss protection claims.** Dan Luu reports a test of six SSDs claiming power-loss protection in which four failed ([Luu](https://danluu.com/deconstruct-files/)).
- **Flushes ignored.** Luu also collects reports that some disks "do not allow the file system to force writes to disk properly" ([Luu](https://danluu.com/deconstruct-files/)).

The practical defenses are devices with power-loss protection, checksums on everything so lies become detected corruption ([[End-to-End Data Integrity]], [[Silent Data Corruption]]), and replicas in separate power domains, so no single power event erases every copy ([[Zonal Isolation and Cell-Based Architecture]]).

### Crash Consistency in Replicated Systems

*Replication should make local storage faults harmless, but only if recovery knows the protocol. Treating every bad entry as a crash, or forgetting persisted protocol state, turns a single bad disk into cluster-wide data loss or split brain.*

**What consensus must remember.** Raft's persistent state is the log, `currentTerm` and `votedFor`, saved before replying to any RPC. Without `votedFor`, a server could vote for one candidate, reboot and vote for another in the same term, which "could lead to two leaders for the same term" ([MIT 6.5840 notes](https://pdos.csail.mit.edu/6.824/notes/l-raft2.txt); [[Raft]]).

*Worked example, 3 nodes.* In term 7, A and B both campaign. C votes for A, but `votedFor` is still in C's page cache. A wins with votes from A and C and starts leading. Power fails on C and it restarts with no vote recorded for term 7. B's vote request arrives, C grants it, and B also wins with votes from B and C. Two leaders now exist in term 7, and each can commit entries the other never sees. One lost `fsync` broke election safety. Ramos et al. found a real etcd split-brain bug by dropping unsynced writes with LazyFS ([VLDB 2024](https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf)).

**Acknowledging before fsync.** Some systems acknowledge writes before flushing and rely on replication. That is safe only while failures are independent. Kafka's protocol was designed for it, with the last-replica-standing gap closed by Eligible Leader Replicas ([[Logs and Streaming]]). NATS JetStream flushes every two minutes by default; Jepsen's simulated power failures lost 131,418 of 930,005 acknowledged messages, and one run ended in "a persistent split-brain which continued after all nodes were restarted" ([Jepsen, December 2025](https://jepsen.io/analyses/nats-2.12.1); [[Message Queues]]). Correlated power loss is the case these designs bet against.

**Single faults, global damage.** CORDS injected one corrupted or failing file-system block on one node of eight three-node systems. All eight misbehaved: Redis propagated undetected corruption from the leader's append-only file to intact replicas, Cassandra verified checksums only with compression enabled, a single write error during ZooKeeper's log initialization made writes unavailable, and Kafka and RethinkDB lost user-visible data. The paper's summary is that "a single file-system fault can induce catastrophic outcomes in most modern distributed storage systems" ([Ganesan et al., FAST 2017](https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan); [Acolyer summary](https://blog.acolyer.org/2017/03/08/redundancy-does-not-imply-fault-tolerance-analysis-of-distributed-storage-reactions-to-single-errors-and-corruptions/)).

**Protocol-aware recovery (PAR).** The root problem is that "most log-based systems conflate these two cases": a checksum mismatch from a crash mid-write and one from later corruption. Truncating at the bad entry is right for the first and can silently lose committed entries in the second ([Alagappan et al., FAST 2018](https://www.usenix.org/system/files/conference/fast18/fast18-alagappan.pdf)). CTRL, their design for replicated state machines, works in two layers:

1. **Local: tell crash from corruption.** After each log entry, write a small persist record holding the entry's identifier (epoch, index), stored apart from the entry. If the record is missing, the node crashed mid-update; if it is present and the entry is bad, the entry was corrupted. Only the last entry is ambiguous.
2. **Distributed: repair from peers.** The leader asks the others about a faulty entry. Any "have" lets it fetch the correct copy; "don't have" from a majority proves the entry was never committed, so it and everything after can be discarded.

CTRL versions of LogCabin and ZooKeeper recovered correctly in all 2,401 targeted corruption cases, against 46 for the originals, at 8 to 10% overhead on disks and at most 4% on SSDs ([Alagappan et al.](https://www.usenix.org/system/files/conference/fast18/fast18-alagappan.pdf)). The same lesson underlies TigerBeetle's storage fault model ([[End-to-End Data Integrity]]).

### Testing for Crash Consistency

*Crash bugs need an unlucky reordering at an unlucky moment, so they almost never show up in ordinary tests. Every effective tool records what the system wrote, generates the disk images a crash could leave, and runs recovery on each.*

| Tool | Level | How it generates crash states | Results |
|---|---|---|---|
| BOB and ALICE (OSDI 2014) | File system; application | BOB reorders recorded block I/O; ALICE replays syscall traces under an abstract persistence model | 60 vulnerabilities in 11 applications ([Pillai et al.](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf)) |
| CORDS (FAST 2017) | Distributed store | errfs FUSE layer corrupts or fails one block on one node | Bugs in all 8 systems ([Ganesan et al.](https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan)) |
| CrashMonkey and ACE (OSDI 2018) | Linux file systems | Bounded workloads, simulated power loss after fsync-family calls | 24 of 26 known bugs reproduced, 10 new, 7 present since 2014 ([Mohan et al.](https://www.usenix.org/conference/osdi18/presentation/mohan)) |
| LazyFS (VLDB 2024) | Application or cluster | FUSE page cache that flushes only on fsync; drop or tear unsynced writes | 8 new bugs in PebblesDB and etcd; integrated into Jepsen ([Ramos et al.](https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf)) |
| Pathfinder (OOPSLA 2025) | Application | Tests representative crash states, since states that differ are often correlated | 18 bugs (7 new) in 8 systems incl. LevelDB, RocksDB, WiredTiger ([Gu et al.](https://homes.cs.washington.edu/~baris/public/crash-consistency-testing.pdf)) |
| Silhouette (FAST 2025) | Persistent-memory file systems | Explores only stores not protected by a correctly implemented journal or log | 15 new bugs in NOVA-fortis, PMFS, WineFS ([Jiao et al.](https://www.usenix.org/system/files/fast25-jiao.pdf)) |

CrashMonkey's key observation shaped the field: "all reported bugs result from crashes after fsync() related system calls", so testing crashes only at persistence points gives a bounded, tractable search ([Mohan et al.](https://www.usenix.org/conference/osdi18/presentation/mohan)). Jepsen asked for LazyFS in the first place "for testing databases which don't call fsync as often as they should" ([Jepsen](https://jepsen.io/filesystem)); [[Fault Injection and Chaos Engineering]] covers how it fits other fault injectors. [[Deterministic Simulation Testing]] reaches the same faults from the other side, by simulating the disk inside the process, and [[Formal Methods in Practice]] by proving recovery correct.

## ***Where It Is Now***
---
*As of December 10, 2026: untorn writes are in mainline Linux for direct I/O and being designed for buffered I/O; databases are working out how to drop double writes; crash testing has become routine in Jepsen-style analyses; and research is moving to verification and to persistent and shared memory.*

- **Buffered atomic writes (May 2026).** At LSFMM+BPF 2026, Andres Freund reported that turning off PostgreSQL's full-page writes gave about 1.7x the transactions per second with 14x less variability. Because PostgreSQL uses buffered I/O, the direct-I/O atomic writes don't help it (see [[Buffered vs Direct IO in Databases]]). Ojaswin Mujoo presented an `RWF_WRITETHROUGH` flag that copies into the page cache and issues I/O at once; Jan Kara and Pankaj Raghav noted it gives neither atomicity nor `RWF_DSYNC` durability by itself. No design was settled; Amir Goldstein favored a well-documented new flag ([LWN, May 2026](https://lwn.net/Articles/1072019/)). Mujoo's buffered writethrough series reached an 11-patch RFC v3 in August 2026, still under review, with `RWF_ATOMIC` support on top listed as future work since v2 ([LWN, Apr 2026](https://lwn.net/Articles/1066981/); [LKML, Aug 2026](https://lkml.rescloud.iu.edu/2608.2/04478.html)).
- **PostgreSQL doublewrite buffer (Feb 2026).** A pgsql-hackers patch set proposes a doublewrite buffer as an alternative to full-page writes, arguing that "FPW and checkpoint frequency are fundamentally at odds". Its sysbench numbers: 53,146 TPS with full-page writes off, 18,116 with them on, 31,460 with the doublewrite buffer. It is early and under review ([pgsql-hackers](http://www.mail-archive.com/pgsql-hackers@lists.postgresql.org/msg220309.html)).
- **Direct-I/O atomic writes in production kernels.** Block layer 6.11 through XFS 6.16 and ext4 6.13 (single block) and bigalloc multi-block; Oracle ships XFS atomic writes in UEK8 for MySQL ([Oracle](https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8)). MySQL 9.7's documentation still describes doublewrite auto-disabling only for Fusion-io ([MySQL docs](https://dev.mysql.com/doc/refman/9.7/en/innodb-doublewrite-buffer.html)), so turning it off on `RWF_ATOMIC` devices remains an operator choice.
- **Power failure as a standard Jepsen fault.** Jepsen's NATS 2.12.1 analysis (December 8, 2025) used LazyFS to drop unflushed writes. NATS documented the two-minute fsync default; Jepsen's page lists the file-corruption and split-brain issues as still under investigation ([Jepsen](https://jepsen.io/analyses/nats-2.12.1)). Ramos et al. report that etcd and MongoDB adopted LazyFS in their own testing ([VLDB 2024](https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf)).
- **Verification.** PoWER (OSDI 2025, Distinguished Artifact) encodes crash-consistency requirements as preconditions on storage writes, checkable in ordinary verifiers, and adds a media-corruption model so corruption detection is proved too; its persistent-memory key-value store CapybaraKV verifies in under a minute ([LeBlanc et al.](https://www.usenix.org/conference/osdi25/presentation/leblanc)).
- **New hardware, same problem.** Persistent-memory file systems are still a research focus: WOFS (OSDI 2025) writes each operation's metadata once as a checksummed package with a single ordering point ([Pan et al.](https://www.usenix.org/conference/osdi25/presentation/pan)), and Silhouette (FAST 2025) finds bugs in their journals. CXL shared memory brings the same questions to loads and stores across hosts ([[Partial Failure in Shared Memory]], [[CXL Memory Pooling and Sharing]]).

## ***Trade-offs & Open Problems***
---
*Every guarantee costs a flush or a second write, and the cheaper designs bet that failures are independent. The open problems are a portable contract, cheap untorn writes for buffered I/O, and recovery that never confuses a crash with corruption.*

| Choice | Buys | Costs |
|---|---|---|
| fsync before every acknowledgement | Survives correlated power loss | Disk latency becomes request latency ([[Write-Ahead Logging]]) |
| Group commit | Amortized flushes | Higher latency for each request |
| Acknowledge before fsync, rely on replicas | Throughput | Data loss when replicas fail together (NATS, Kafka's old gap) |
| Full-page images or doublewrite | Torn-page safety on any hardware | WAL volume or a second write |
| Hardware atomic writes | Torn-page safety with one write | Device support, direct I/O, size and alignment limits |
| Copy-on-write or immutable files | No torn pages, simple recovery | Fragmentation, compaction, fsync latency |
| Truncate log at first bad checksum | Simple recovery after a crash | Silent loss of committed data after corruption |
| Protocol-aware recovery | Safe and available under corruption | Extra persist records; recovery code that knows the protocol |
| Power-loss-protected devices | Flushes that are both fast and true | Hardware cost; claims that need testing |

Open problems:

- **No portable contract.** What is atomic and ordered depends on OS, file system, mount options and device; ALICE's 16 configurations behaved differently, and macOS `fsync` means something weaker than Linux's. Applications still encode file-system folklore.
- **Buffered I/O and atomicity.** The page cache can modify and write back pages at any time, which is "a large window in time where the pages could be modified" ([LWN](https://lwn.net/Articles/1072019/)). Until buffered atomic writes exist, PostgreSQL keeps paying for full-page writes or adopts a doublewrite buffer; moving to direct I/O is the other route ([[Buffered vs Direct IO in Databases]]).
- **Error handling after a failed flush.** Kernel reporting improved after 2018, but the only safe reaction is still to crash and recover or rebuild from a replica ([[Write-Ahead Logging#When fsync Lies or Fails|Write-Ahead Logging]]).
- **Cluster-level crash testing is young.** LazyFS's Jepsen integration handles lost writes; torn writes were left as future work ([Ramos et al.](https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf)), and metadata durability isn't modeled.
- **Correlated power loss.** Designs that rely on replicas instead of flushes assume independent failures; zones and cells make that more likely to hold, never certain ([[Durability Modeling]]).

## ***Resources***
---
*Start with the ALICE paper for the shape of the problem and Dan Luu's talk for how widespread it is. Then CORDS and protocol-aware recovery for the distributed angle, and the LWN atomic-write articles for where Linux is heading.*

**Papers**
- [All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications](https://cs.uwaterloo.ca/~alkiswan/papers/alice-osdi14.pdf): Pillai et al., OSDI 2014. BOB, ALICE, persistence properties.
- [Optimistic Crash Consistency](https://www.cs.utexas.edu/~vijay/optfs.htm): Chidambaram et al., SOSP 2013.
- [Understanding the Robustness of SSDs under Power Fault](https://www.usenix.org/conference/fast13/understanding-robustness-ssds-under-power-fault): Zheng et al., FAST 2013.
- [Redundancy Does Not Imply Fault Tolerance](https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan): Ganesan et al., FAST 2017 (CORDS); [Acolyer summary](https://blog.acolyer.org/2017/03/08/redundancy-does-not-imply-fault-tolerance-analysis-of-distributed-storage-reactions-to-single-errors-and-corruptions/).
- [Protocol-Aware Recovery for Consensus-Based Storage](https://www.usenix.org/conference/fast18/presentation/alagappan): Alagappan et al., FAST 2018 ([PDF](https://www.usenix.org/system/files/conference/fast18/fast18-alagappan.pdf)).
- [Finding Crash-Consistency Bugs with Bounded Black-Box Crash Testing](https://www.usenix.org/conference/osdi18/presentation/mohan): Mohan et al., OSDI 2018 (CrashMonkey, ACE).
- [When Amnesia Strikes: Understanding and Reproducing Data Loss Bugs with Fault Injection](https://www.vldb.org/pvldb/vol17/p3017-ramos.pdf): Ramos et al., VLDB 2024 (LazyFS).
- [Scalable and Accurate Application-Level Crash-Consistency Testing via Representative Testing](https://homes.cs.washington.edu/~baris/public/crash-consistency-testing.pdf): Gu et al., OOPSLA 2025 (Pathfinder).
- [Silhouette](https://www.usenix.org/system/files/fast25-jiao.pdf): Jiao, Goel and Wang, FAST 2025.
- [PoWER Never Corrupts](https://www.usenix.org/conference/osdi25/presentation/leblanc): LeBlanc et al., OSDI 2025.
- [Fast and Synchronous Crash Consistency with Metadata Write-Once File System](https://www.usenix.org/conference/osdi25/presentation/pan): Pan et al., OSDI 2025.

**Articles, docs and analyses**
- [Files are fraught with peril](https://danluu.com/deconstruct-files/): Dan Luu, Deconstruct 2019 talk transcript.
- [ext4 and data loss](https://lwn.net/Articles/322823/): LWN, March 2009.
- [PostgreSQL's fsync() surprise](https://lwn.net/Articles/752063/): LWN, April 2018; [PostgreSQL wiki: Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors).
- [fsync(2) on macOS](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html): Apple man page, `F_FULLFSYNC`.
- [Atomic writes without tears](https://lwn.net/Articles/974578/): LWN, May 2024; [Buffered atomic writes, writethrough, and more](https://lwn.net/Articles/1072019/): LWN, May 2026.
- [XFS block atomic writes in UEK8](https://blogs.oracle.com/linux/xfs-block-atomic-writes-in-uek8): John Garry, Oracle, August 2025.
- [ext4 atomic block writes](https://docs.kernel.org/filesystems/ext4/atomic_writes.html): kernel docs; [multi-fsblock patch series](https://lwn.net/Articles/1020591), May 2025.
- [InnoDB doublewrite buffer](https://dev.mysql.com/doc/refman/9.7/en/innodb-doublewrite-buffer.html): MySQL 9.7 docs.
- [Doublewrite buffer proposal for PostgreSQL](http://www.mail-archive.com/pgsql-hackers@lists.postgresql.org/msg220309.html): pgsql-hackers, February 2026.
- [NATS 2.12.1](https://jepsen.io/analyses/nats-2.12.1): Jepsen, December 2025; [Request for a Lazy Filesystem](https://jepsen.io/filesystem): Jepsen.
- [Raft lecture notes (persistence)](https://pdos.csail.mit.edu/6.824/notes/l-raft2.txt): MIT 6.5840.

## ***Related Notes***
---
*This note is the ordering half of storage correctness: what survives a crash and in what order. Integrity checks, the log itself, and the file-system internals live in the notes below.*

- [[Write-Ahead Logging]] — Log-before-data, group commit, torn pages and fsyncgate in database terms.
- [[End-to-End Data Integrity]] — Checksums, the other half: whether the bytes that survived are the right ones.
- [[Silent Data Corruption]] — Field data on devices that return wrong data.
- [[Failure Models]] — Crash-stop, crash-recovery and the amnesia that breaks both.
- [[Raft]] — The persistent state (log, term, vote) a node must not forget.
- [[Replication]] — The redundant copies protocol-aware recovery repairs from.
- [[Logs and Streaming]] — Kafka's no-fsync design and Eligible Leader Replicas.
- [[Message Queues]] — NATS JetStream's timer-based fsync and Jepsen's power-failure results.
- [[Coordination Services]] — etcd and ZooKeeper, both bitten by local storage faults.
- [[LSM Trees]] — Immutable files and a manifest: crash consistency by never overwriting.
- [[Lakehouse Table Formats]] — Write data, then commit a pointer, on object storage.
- [[Checkpointing]] — Torn checkpoints and the metadata-file commit point.
- [[Fault Injection and Chaos Engineering]] — LazyFS, CharybdeFS and storage fault injection.
- [[Deterministic Simulation Testing]] — Simulated disks that lose and tear writes.
- [[Formal Methods in Practice]] — Proving recovery correct.
- [[Partial Failure in Shared Memory]] — Crash consistency for CXL and RDMA shared memory.
- [[Buffered vs Direct IO in Databases]] — Why untorn writes work for direct I/O but not yet for buffered databases like PostgreSQL.
- [[Persistent Memory Crash Consistency]] — The byte-addressable version: flushes and fences instead of fsync, PM file systems, and the PoWER and Chipmunk work.
- [[Zonal Isolation and Cell-Based Architecture]] — Separate power domains so replicas don't fail together.
- [[Durability Modeling]] — Correlated failures, power outages and copysets, and what they do to durability.
- [[File Systems]] — Journaling, fsck and the OS side of crash consistency.
- [[Copy-on-Write File Systems]] — ZFS, Btrfs and bcachefs, and making fsync fast.
- [[Flash and Log-Structured File Systems]] — Log-structured designs on flash.
- [[Page Cache and Memory Reclaim]] — Where unsynced writes wait.
- [[Block Layer and IO Schedulers]] — Flush, FUA and request ordering.
- [[NVMe and User-Space Storage]] — Device-level atomicity and write caches.
