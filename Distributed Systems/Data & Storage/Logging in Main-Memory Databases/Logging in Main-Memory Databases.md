---
tags:
  - distributed-systems
  - data-and-storage
  - storage-engines
  - logging
  - recovery
  - in-memory-databases
  - command-logging
  - durability
status: complete
sources:
  - https://15721.courses.cs.cmu.edu/spring2019/papers/01-inmemory/p1-dewitt.pdf
  - https://dspace.mit.edu/handle/1721.1/75716
  - https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2
  - https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf
  - https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf
  - https://people.csail.mit.edu/stephentu/papers/silo.pdf
  - https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf
  - https://www.comp.nus.edu.sg/~ooibc/alogging-sigmod16.pdf
  - https://arxiv.org/pdf/1604.03226
  - http://www.vldb.org/pvldb/vol10/p2025-qin.pdf
  - https://arxiv.org/pdf/2010.06760
  - https://15721.courses.cs.cmu.edu/spring2018/notes/12-logging.pdf
  - https://docs.voltactivedata.com/UsingVoltDB/ChapCmdLog.php
  - https://docs.voltactivedata.com/UsingVoltDB/CmdLogConfig.php
  - https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
  - https://dragonflydb.io/docs/managing-dragonfly/aof
  - https://www.dragonflydb.io/docs/managing-dragonfly/snapshotting
  - https://www.computerweekly.com/blog/Open-Source-Insider/Valkey-91-grows-up-Its-a-database-says-key-maintainer
  - https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Changes When the Data Lives in Memory|What Changes When the Data Lives in Memory]]
    - [[#Three Things a Log Record Can Hold|Three Things a Log Record Can Hold]]
    - [[#Commit Before the Flush: Early Lock Release|Commit Before the Flush: Early Lock Release]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Command Logging|Command Logging]]
    - [[#Value Logging and Last-Writer-Wins Replay|Value Logging and Last-Writer-Wins Replay]]
    - [[#Many Logs: Epochs and LSN Vectors|Many Logs: Epochs and LSN Vectors]]
    - [[#Checkpoints Without Pages|Checkpoints Without Pages]]
    - [[#Recovery Without Pages|Recovery Without Pages]]
    - [[#Distributed and Replicated Cases|Distributed and Replicated Cases]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When the whole database lives in RAM, the log is the only thing on disk besides checkpoints, so it can be much simpler than an ARIES log: redo only, no page numbers, no undo. The big design choice is what a record holds: the command that ran (small to write, slow and serial to replay) or the values it wrote (bigger to write, fast and parallel to replay).*

- **Why it's different from a disk engine's log:** a main-memory engine never writes uncommitted ("dirty") data to disk, so it needs no undo log on disk and no page bookkeeping. Hekaton states it directly: "No undo information is logged" and "Dirty data is never written to durable storage" ([Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf)). Compare the disk engine's version in [[Write-Ahead Logging]].
- **Command logging** (VoltDB, HyPer, H-Store): log the stored procedure's name and parameters, one record per transaction. In Malviya's VoltDB experiments it gave about 1.5x the throughput of ARIES-style logging on TPC-C, but recovery was 1.5x slower on TPC-C and 5x slower on Voter, because replay re-runs every transaction in its original serial order ([Malviya, MIT 2012](https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2)).
- **Value logging** (Silo, SiloR, Hekaton): log each transaction's commit ID plus the keys and new values it wrote. Replay can then run on every core in any order, because for each key the record with the largest commit ID wins. SiloR recovered a 72 GB TPC-C database from a checkpoint plus 180 GB of log in 211 s on 32 cores ([SiloR, OSDI 2014](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).
- **Many cores need many logs:** a single log becomes the bottleneck. Silo splits the log across devices and decides durability per 40 ms *epoch*; Taurus tracks dependencies between logs with a vector of log positions and makes even command logging parallel ([Silo](https://people.csail.mit.edu/stephentu/papers/silo.pdf), [Taurus](https://arxiv.org/pdf/2010.06760)).
- **Now (Dec 2026):** command logging is still how Volt Active Data persists, with asynchronous logging the default ([Volt docs](https://docs.voltactivedata.com/UsingVoltDB/CmdLogConfig.php)); Redis, Valkey and Dragonfly use an append-only file of write commands that by default reaches disk about once a second; SQL Server's In-Memory OLTP logs memory-optimized tables at commit into the ordinary transaction log ([Microsoft docs](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables)).

## ***The Problem***
---
*A main-memory database can run a transaction in microseconds, but making it durable still means a write to a device that takes far longer. The log has to keep up with millions of commits per second without becoming the bottleneck, and after a crash it has to rebuild the entire database, not just a few dirty pages.*

Three pressures shape the design:

1. **The log is on the critical path.** HyPer runs serial OLTP transactions in about 10 µs each ([HyPer, ICDE 2011](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)). A device flush costs far more, so commits must share flushes ([[Write-Ahead Logging#How We Got Here|group commit]]) and the log must not be a lock that every core fights over.
2. **Bytes matter.** At high throughput, log bandwidth is the limit. On TPC-C in Peloton, physical (value) logging wrote 13.7 GB per minute against 1.2 GB for command logging ([PACMAN, SIGMOD 2017](https://arxiv.org/pdf/1604.03226)).
3. **Recovery rebuilds everything.** A disk engine restarts with most data already on disk. A main-memory engine restarts empty and must load a checkpoint and replay the log for the whole database. SiloR measured that log replay, not checkpoint loading, was the limiting factor ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).

The tension is that the smallest log (commands) is the slowest to replay, and the fastest to replay (values) is the largest to write.

## ***Foundations***
---
*Keeping data in RAM removes the reasons ARIES needs undo records and page bookkeeping. What is left is a choice of what to log, and a way to let transactions stop blocking each other before their log record is on disk.*

### What Changes When the Data Lives in Memory

A disk engine ([[Write-Ahead Logging]]) uses a *steal, no-force* buffer pool: dirty pages of uncommitted transactions may reach disk, so the log needs undo records, and every page carries a log sequence number so recovery knows what to redo. A main-memory engine changes three things:

| Concern | Disk engine (ARIES) | Main-memory engine |
|---|---|---|
| Uncommitted data on disk | Possible (steal) | Never; only checkpoints and the log are on disk |
| Undo log | On disk, for losers after a crash | In memory only, for aborts (HyPer keeps a small ring buffer) |
| When log records are written | As changes happen, before the page | At commit, one record per transaction (Hekaton) |
| Index changes | Logged | Not logged; indexes are rebuilt on recovery (Hekaton) |
| Checkpoint | Fuzzy, flushes dirty pages | A full copy of the data, consistent or fuzzy |
| Recovery passes | Analysis, redo, undo | Load checkpoint, replay redo log |

Sources: [Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf); [HyPer](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf). HyPer still keeps an in-memory undo log, used for aborts and to turn a mid-transaction snapshot into a transaction-consistent one, but it is not needed to undo losers after a crash, because redo records are written only once a commit is certain.

### Three Things a Log Record Can Hold

| Kind | Record holds | Example size | Replay | Used by |
|---|---|---|---|---|
| **Physical / value** | Commit ID, table, key, new value (or after-image) | 81 bytes per Voter transaction in ARIES form | Any order, in parallel, last writer wins | Silo, SiloR, Hekaton |
| **Logical** | The operation on a tuple ("increment column c of row k") | Between the two | Needs order per tuple | Studied in PACMAN as LLR |
| **Command (transaction-level)** | Stored procedure name and parameters | 55 bytes per Voter transaction | Re-execute in the original serial order | VoltDB, H-Store, HyPer |

Sizes from [Malviya](https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2); on TPC-C the gap is larger, with ARIES logging about 10x more data per transaction than command logging. The same split between "what was asked" and "what happened" appears one level up in [[Event Sourcing and CQRS]], where commands may be refused and events are facts. Command logging is the database-internal version of logging commands, which only works because the database guarantees that re-running a command gives the same answer.

### Commit Before the Flush: Early Lock Release

DeWitt and colleagues described the trick in 1984 as *pre-committed transactions*: "The transaction releases all locks without waiting for the commit record to be written to disk," but "the 'user' is not notified that the transaction has committed until this event has occurred" ([DeWitt et al., 1984](https://15721.courses.cs.cmu.edu/spring2019/papers/01-inmemory/p1-dewitt.pdf)). This is safe with one log: a later transaction that read the pre-committed data has its commit record behind the earlier one in the log, so it can never become durable first.

HyPer calls the same idea *early log release* alongside group commit ([HyPer](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)). Silo does it in bulk: workers commit in memory immediately, but results are held back from clients until the whole epoch is durable ([Silo](https://people.csail.mit.edu/stephentu/papers/silo.pdf)). The disk-engine version, with Aether's measured gains, is in [[Write-Ahead Logging]]; [[Actor-Oriented Databases]] shows the same idea with explicit commit dependencies.

The catch arrives with more than one log. Then "behind it in the log" no longer means anything, and the database has to track who depends on whom. That is what epochs and LSN vectors (below) are for.

## ***How We Got Here***
---
*The idea of a main-memory database with a small log dates to 1984. The modern designs arrived together around 2011 to 2014, when multicore servers with hundreds of gigabytes of RAM made whole OLTP databases fit in memory, and the decade since has been about making replay as parallel as execution.*

```mermaid
timeline
    title Logging in main-memory databases
    1984 : DeWitt et al. - group commit, pre-commit, stable memory for the log tail
    2011 : HyPer - fork() snapshots plus logical redo of stored procedures
    2012 : Malviya's VoltDB study - command logging vs ARIES
    2013 : Hekaton - redo-only, one record per transaction, no index logging
         : Silo - 40 ms epochs, value logging on several logger threads
    2014 : SiloR - parallel value logging, fuzzy checkpoints, parallel recovery
    2016 : Adaptive logging - mix command and value logs in a cluster
    2017 : PACMAN - parallel replay of command logs by static analysis
         : Replay-based replication - ship inputs to backups, replay concurrently
    2021 : Taurus - LSN vectors make both kinds of logging parallel
```

- **1984.** DeWitt, Katz, Olken, Shapiro, Stonebraker and Wood laid out group commit, pre-committed transactions, background checkpoints, and a battery-backed "stable portion" of memory for the log tail, where "transactions commit as soon as they write their commit records into the in-memory log" ([DeWitt et al.](https://15721.courses.cs.cmu.edu/spring2019/papers/01-inmemory/p1-dewitt.pdf)).
- **2011, HyPer.** Kemper and Neumann used `fork()` to take transaction-consistent copy-on-write snapshots (7 ms to 344 ms to fork 0.4 GB to 41 GB databases) and paired them with "logical redo logging" of stored-procedure parameters ([HyPer](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)).
- **2012, the VoltDB study.** Nirmesh Malviya's MIT thesis, advised by Samuel Madden and Michael Stonebraker, measured command logging against ARIES-style logging inside VoltDB and argued that slower recovery matters less because failures are rare and replication hides single-node failures ([thesis](https://dspace.mit.edu/handle/1721.1/75716)). The work was published as "Rethinking Main Memory OLTP Recovery" by Malviya, Weisberg, Madden and Stonebraker at ICDE 2014 ([CMU 15-721 notes](https://15721.courses.cs.cmu.edu/spring2018/notes/12-logging.pdf)).
- **2013, Hekaton and Silo.** SQL Server's in-memory engine logged one redo record per transaction at commit and cut log output by 57% in an update test ([Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf)). Silo introduced 40 ms epochs as the unit of durability and spread value logging over several logger threads ([Silo, SOSP 2013](https://people.csail.mit.edu/stephentu/papers/silo.pdf)).
- **2014, SiloR.** Added fuzzy checkpoints and parallel recovery, at about 1.06 to 1.08 seconds of recovery per gigabyte of database ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).
- **2016 and 2017, fixing command-log recovery.** Adaptive logging chose per transaction between command and value records to speed up cluster recovery ([Yao et al., SIGMOD 2016](https://www.comp.nus.edu.sg/~ooibc/alogging-sigmod16.pdf)); PACMAN parallelized command-log replay ([Wu et al., SIGMOD 2017](https://arxiv.org/pdf/1604.03226)); Qin, Brown and Goel replayed shipped transaction inputs concurrently on backups ([PVLDB 10](http://www.vldb.org/pvldb/vol10/p2025-qin.pdf)).
- **2021, Taurus.** Xia, Yu, Pavlo and Devadas generalized multi-log dependency tracking to both data and command logging ([Taurus](https://arxiv.org/pdf/2010.06760)).

## ***How It Works***
---
*Pick a record type, spread the log over devices without losing the commit order that matters, take checkpoints that the chosen record type can replay on top of, and rebuild the database and its indexes from those two pieces.*

### Command Logging

*Log the request, not the result. It is the smallest possible log, but it only works if replaying the requests in order reproduces the same database.*

A VoltDB command log "logs the invocations, not the consequences, of the transactions" ([Volt docs](https://docs.voltactivedata.com/UsingVoltDB/ChapCmdLog.php)). An entry is of the form (transaction-name, parameter-values), for example `NewOrder(w=3, d=7, c=1204, items=[...])`.

Three requirements follow ([Malviya](https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2)):

1. **A transaction-consistent starting point.** Replay must begin from a snapshot with no uncommitted data, because re-running a command on top of half of another transaction's effects would produce something that never existed.
2. **The original order.** Replaying the log in serial order must reproduce the pre-crash commit order. The thesis assumes strict two-phase locking for this, and notes that under snapshot isolation the commit order need not match the equivalent serial order, which it leaves open.
3. **Equivalent re-execution.** Each command must produce the same writes again. CMU's 15-721 notes put it as: "Command logging also only works if the DBMS uses a deterministic concurrency control scheme" ([CMU 15-721](https://15721.courses.cs.cmu.edu/spring2018/notes/12-logging.pdf)). This is the same property [[Deterministic Transactions]] rely on to replicate only inputs.

Costs and benefits measured by Malviya, with the same group-commit interval for both schemes:

| | Command logging | ARIES-style logging |
|---|---|---|
| TPC-C throughput | About 1.5x higher (about 4K tps per core) | Caps at about 66% of the others |
| Voter throughput | About 1.2x higher | Loses about 15% |
| Latency | Baseline | About 15% (Voter) to at least 45% (TPC-C) higher |
| Recovery speed | 1.5x slower (TPC-C), 5x slower (Voter) | About 500K tps replay on Voter |

The thesis recommends a 3 to 5 ms group-commit interval; at 15 ms, Voter throughput dropped about 10%.

### Value Logging and Last-Writer-Wins Replay

*Log the new values with the committing transaction's ID. Then replay doesn't need to know the order transactions ran in, only which write to each key was last.*

Silo's log record holds the transaction's TID plus the table, key and new value for each modified record, with no undo or operation logging ([Silo](https://people.csail.mit.edu/stephentu/papers/silo.pdf)). A TID is a 64-bit number whose high bits are the epoch at commit time, so TIDs order writes to the same key. SiloR chose value over operation logging because operation logging needs replay in the original serial order, and in Silo it would also have to log read sets to respect anti-dependencies; for small transactions the two logs are about the same size anyway ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).

The recovery rule, for every key $k$:

$$
\text{value}(k) = v_j \quad\text{where}\quad j = \arg\max_{\,i \,:\, \text{key}_i = k,\ \text{epoch}(\text{TID}_i) \le e_p} \text{TID}_i
$$

**In plain English:** among all log entries for a key that belong to durable epochs, keep the one with the largest transaction ID. Because "largest" doesn't depend on the order you read the entries in, any number of threads can apply any part of the log in any order.

**Worked example.** Three log entries for key `acct:42`, found by three recovery threads in this order, with durable epoch $e_p = 14$:

| Thread sees | TID (epoch.seq) | Value | Action |
|---|---|---|---|
| 1st | 14.7 | 300 | Install (nothing there yet) |
| 2nd | 14.3 | 250 | Skip: 14.3 < 14.7 |
| 3rd | 15.1 | 900 | Skip: epoch 15 > $e_p$, not durable |

Final value: 300, the same result in any reading order. This is the Thomas write rule used as a recovery algorithm.

### Many Logs: Epochs and LSN Vectors

*With several logs on several devices, no single log order says which transactions are safely durable. Silo answers per epoch; Taurus answers per transaction with a vector of log positions.*

**Epochs (Silo, SiloR).** A thread advances a global epoch every 40 ms. Workers are split into disjoint groups, each feeding one logger thread that writes to its own device; SiloR used one logger per disk and 512 KB worker buffers flushed when full or at an epoch change ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)). Each logger $\ell$ reports the epoch $e_\ell$ it has reached, and one logger computes the *persistent epoch*:

$$
e_p = \min_{\ell} e_\ell - 1
$$

**In plain English:** an epoch is durable only once every logger has moved past it. That value is written to a `pepoch` file and synced; every transaction in an epoch at or below $e_p$ may now be acknowledged.

**Worked example.** Three loggers report $e_1 = 15$, $e_2 = 17$, $e_3 = 16$. Then $e_p = 15 - 1 = 14$. A transaction that committed in memory in epoch 15 on logger 2's worker is held back, even though logger 2 is ahead, because logger 1 may still be writing epoch-15 records that it depends on. If the machine crashes now, recovery ignores everything after epoch 14, because the order inside an epoch is not recorded and replaying part of one could produce an inconsistent state ([Silo](https://people.csail.mit.edu/stephentu/papers/silo.pdf)).

```mermaid
sequenceDiagram
    participant W as Worker (epoch 15)
    participant L1 as Logger 1
    participant L2 as Logger 2
    participant P as pepoch file
    participant C as Client
    W->>W: Commit in memory, TID 15.4, release locks
    W->>L2: Log buffer (TID, key, value)
    L2->>L2: Write and fsync, reached epoch 17
    L1->>L1: Write and fsync, reached epoch 15
    L1->>P: e_p = min(15, 17) - 1 = 14, fsync
    Note over W,C: TID 15.4 is not yet released
    L1->>P: Later, min(16, 17) - 1 = 15, fsync
    P-->>C: Results of epoch 15 released
```

The price is latency. SiloR's commits wait for two fsyncs (the log and `pepoch`) plus up to an epoch, and averaged 90 ms (YCSB) and 110 ms (TPC-C) ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).

**LSN vectors (Taurus).** Taurus gives each transaction a vector with one entry per log, inspired by vector clocks, recording how far into each log the transactions it depends on reach. Writing $\text{PLV}[i]$ for how far log $i$ has been flushed:

$$
T \text{ may commit} \iff \forall i:\ \text{PLV}[i] \ge \text{LV}_T[i]
$$

**In plain English:** a transaction is durable once every log has been flushed at least as far as anything it read from or overwrote. With two logs, if $T$ read data last written at position 120 of log A and its own record is at 95 in log B, then $\text{LV}_T = (120, 95)$; with A flushed to 130 and B to 90, $T$ waits for B to pass 95.

At recovery, the vectors define a partial order, so independent transactions replay in parallel, even with command logging; under high contention Taurus falls back to serial replay. On eight NVMe SSDs, Taurus was up to 9.9x faster at runtime than serial data logging and 2.9x than serial command logging, and recovered up to 22.9x and 75.6x faster; its command logging beat SiloR and Plover by up to 2.8x ([Taurus](https://arxiv.org/pdf/2010.06760)).

### Checkpoints Without Pages

*Checkpoints exist so the log can be truncated and recovery doesn't replay from the beginning of time. The record type decides whether a checkpoint must be consistent.*

- **Transaction-consistent snapshots, for command logs.** HyPer forks the OLTP process between transactions; the OS shares pages and copies a 4 KB page only when the OLTP side writes it ([HyPer](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf)). VoltDB takes snapshots at a broader interval than log writes and truncates the command log once a snapshot completes ([Volt docs](https://docs.voltactivedata.com/UsingVoltDB/ChapCmdLog.php)). Dragonfly takes point-in-time snapshots without `fork()`: each shard thread serializes its own data and a write hook preserves the old value of any entry not yet serialized ([Dragonfly docs](https://www.dragonflydb.io/docs/managing-dragonfly/snapshotting)).
- **Fuzzy checkpoints, for value logs.** SiloR's checkpointers walk the trees in key order without coordinating with transactions, avoiding about 10% throughput cost of consistent snapshots, skip records written in the current epoch (20% or more smaller), and sync every 32 MB because one final fsync caused severe throughput swings ([SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)). Last-writer-wins replay repairs whatever mix of old and new values the checkpoint caught.
- **Checkpoints as a compressed log.** Hekaton writes *data files* (inserted versions for a timestamp range) and matching *delta files* (deleted versions), described as "a compressed representation of the log" ([Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf)). In today's SQL Server each pair is a *checkpoint file pair*, about 128 MB of data and 16 MB of delta on machines with more than 16 GB of memory ([Microsoft docs](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables)).
- **Rewrite the log itself.** Redis's AOF rewrite produces "the minimal set of operations needed to create the current data set"; since 7.0 the AOF is a base file (RDB or AOF format) plus incremental files tracked by a manifest ([Redis docs](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)).

The general version of the consistency question, for many processes rather than one database, is in [[Distributed Snapshots]] and [[Checkpointing]].

### Recovery Without Pages

*Recovery is two steps: load the newest checkpoint, then replay the log written after it. There is no analysis pass, no undo pass, and no index log.*

1. **Load the checkpoint in parallel.** Hekaton uses each delta file as "a filter for rows that need not be loaded" and inserts with one thread per core; SiloR loads with $n \times m$ threads over $n$ disks ([Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf), [SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf)).
2. **Rebuild indexes as rows go in.** "Hekaton tables and their indexes are rebuilt entirely from the latest checkpoint and logs" ([Hekaton](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf)).
3. **Replay the log tail.** Value logs replay in parallel with last-writer-wins; SiloR even reads logs roughly newest first. Command logs re-execute in order, unless something like PACMAN or Taurus extracts parallelism.

How long it takes:

| System, workload | Data recovered | Time | Source |
|---|---|---|---|
| SiloR, YCSB, 32 cores, 4 devices | 43.2 GB database (36 GB checkpoint, 64 GB log) | 106 s (33 s checkpoint, 73 s log) | [SiloR](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf) |
| SiloR, TPC-C | 72.2 GB database (15.7 GB checkpoint, 180 GB log) | 211 s (17 s checkpoint, 194 s log) | same |
| Peloton, TPC-C, single-threaded command replay | Not stated | Over 4,200 s | [PACMAN](https://arxiv.org/pdf/1604.03226) |
| Same, PACMAN with pipelining, 40 threads | Same log | Under 300 s | same |

PACMAN's runtime numbers show why command logging is still attractive: on TPC-C it cost under 6% throughput (93K tps against about 95K with logging off) while tuple-level logging dropped to 71K to 74K ([PACMAN](https://arxiv.org/pdf/1604.03226)).

### Distributed and Replicated Cases

*Spread the database over nodes and command logging gets harder: one node's commands depend on the others'. Replicate it, and the log becomes what you ship.*

- **Cluster recovery.** With command logging, a failed node's transactions often depend on transactions that ran on other nodes, so the logs are merged and replayed one at a time in timestamp order. Adaptive logging writes value records for transactions that many others depend on and command records for the rest, using a dependency graph and an I/O budget; on H-Store over 16 nodes it recovered about 10x faster than command logging with comparable throughput, about 1.5x ARIES logging's ([Yao et al.](https://www.comp.nus.edu.sg/~ooibc/alogging-sigmod16.pdf)).
- **Distributed transactions in VoltDB's model.** The coordinator sends the transaction to participating sites and replicas, and each writes it to its command log before executing, with an agreement protocol fixing one global order ([Malviya](https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2)). This is ordering-before-execution, the core of [[Deterministic Transactions]].
- **Replication by replay.** Shipping value logs can saturate a 10 Gb/s link for a fast in-memory engine. Qin, Brown and Goel ship each transaction's inputs, serial ID and write-set keys instead, using about 15 to 20% of the bandwidth, and let backups replay concurrently over multi-version rows, waiting only for true read-after-write dependencies ([PVLDB 10](http://www.vldb.org/pvldb/vol10/p2025-qin.pdf)). Replaying in parallel without diverging is the problem [[Parallel State Machine Replication]] covers in general, and replicating the log itself is [[Replication]] and [[Raft]].

## ***Where It Is Now***
---
*As of December 2026, the production systems sit at the two ends: command logging in Volt Active Data, command append-only files in the Redis family, and commit-time redo in SQL Server. The research answer to command logging's slow replay, dependency tracking across parallel logs, has not, as far as these sources show, displaced either.*

- **Volt Active Data (VoltDB), V16 docs.** Still command logging plus snapshots. Asynchronous logging is the default, so "any transactions completed since the last write and before the failure would be lost"; synchronous logging holds results until the log write and suggests a 1 to 4 ms frequency, ideally on a dedicated, battery-backed cached device. The default log is 1 GB in three segments ([configuring command logging](https://docs.voltactivedata.com/UsingVoltDB/CmdLogConfig.php), docs read Dec 2026).
- **Redis.** The AOF "logs every write operation received by the server" in the Redis protocol and replays it at startup. `appendfsync everysec` is "the suggested (and default) policy" and may lose one second of data; `always` is "very very slow, very safe". With `always`, commands are appended after a batch from many clients is executed, so one write and one fsync happen "before sending the replies": group commit in the 1984 sense ([Redis docs](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), read Dec 10, 2026).
- **Valkey 9.1 (May 2026).** Creating a replica with AOF enabled now reuses the received RDB file ([Computer Weekly](https://www.computerweekly.com/blog/Open-Source-Insider/Valkey-91-grows-up-Its-a-database-says-key-maintainer)).
- **Dragonfly.** Its docs (as of v2.2, page updated Dec 10, 2026) describe an AOF that is off by default, enabled with `--aof`, Linux-only, with "no fsync policy: written data is flushed to disk once per second" ([Dragonfly AOF](https://dragonflydb.io/docs/managing-dragonfly/aof)).
- **SQL Server In-Memory OLTP.** Log records for memory-optimized tables are written at commit into "the same log stream used by disk-based tables", checkpoint file pairs are loaded in parallel on restart, and the active log tail is then applied ([Microsoft docs](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables), updated 2026).
- **Research.** Taurus (PVLDB volume 14) is the most recent general parallel-logging design among the sources here. Byte-addressable persistent memory changes the question again, since a cache-line flush replaces a device write; see [[Persistent Memory Crash Consistency]].

## ***Trade-offs & Open Problems***
---
*Every choice here moves cost between normal operation and recovery, or between throughput and commit latency. Most systems pick based on how often they expect to recover and whether a replica can take over instead.*

| Choice | Buys | Costs |
|---|---|---|
| Command logging | Smallest log (about 10x smaller on TPC-C), highest throughput | Serial, slow replay; needs consistent snapshots and equivalent re-execution; hard across nodes |
| Value logging | Parallel, order-free replay; fuzzy checkpoints | More log bandwidth; bandwidth-bound on fast engines |
| Epoch-based durability | Many logs with cheap coordination | Commit latency of an epoch plus two fsyncs; whole epochs lost on crash |
| LSN vectors | Per-transaction durability; parallel command replay | Vector bookkeeping (Taurus compresses the vectors, and SIMD cut their overhead by up to 89.5%) |
| Asynchronous commit (Volt default, Redis `everysec`) | Throughput, low latency | Loses acknowledged transactions on a crash |
| Relying on replicas for availability | Recovery time matters less (Malviya's argument) | A correlated failure still means a full replay |

Open problems:
- **Command logging under weaker isolation.** Under snapshot isolation the commit order need not match the equivalent serial order, so replaying commands in commit order may not reproduce the original run; Malviya left this as future work. Hekaton, a multi-version engine (see [[MVCC and Version Garbage Collection|MVCC]]), logs the versions it inserted and deleted rather than commands.
- **Nondeterminism.** Command logging assumes re-running a procedure produces the same writes. Anything that reads the clock, a random number generator or external state breaks that unless the values are logged too; this is the same constraint [[Deterministic Transactions]] face.
- **Ad-hoc SQL.** Command logging fits stored procedures; PACMAN falls back to logical logging for ad-hoc transactions ([PACMAN](https://arxiv.org/pdf/1604.03226)).
- **Recovery time as databases grow.** Extrapolating SiloR's roughly 1 s per GB, a 1 TB in-memory database would take on the order of 15 to 20 minutes to recover on one machine, which is why replicas, not logs, are usually the first line of availability.

## ***Resources***
---
*Start with DeWitt et al. for the original ideas and Malviya's thesis for the clearest command-versus-value comparison. Then Silo and SiloR for the multicore design, and Taurus for the general multi-log answer.*

**Papers**
- [Implementation Techniques for Main Memory Database Systems](https://15721.courses.cs.cmu.edu/spring2019/papers/01-inmemory/p1-dewitt.pdf): DeWitt, Katz, Olken, Shapiro, Stonebraker and Wood, SIGMOD 1984. Pre-commit, group commit, stable memory.
- [Recovery Algorithms for In-Memory OLTP Databases](https://dspace.mit.edu/handle/1721.1/75716): Nirmesh Malviya, MIT S.M. thesis, 2012 ([PDF](https://dspace.mit.edu/bitstream/handle/1721.1/75716/820020348-MIT.pdf?sequence=2)). Command logging vs ARIES in VoltDB.
- [HyPer: A Hybrid OLTP&OLAP Main Memory Database System Based on Virtual Memory Snapshots](https://cs.uwaterloo.ca/~david/cs848/papers/HyPer:%20A%20Hybrid%20OLTP%20and%20OLAP%20Main%20Memory%20Database%20System%20Based%20on%20Virtual%20Memory%20Snapshots.pdf): Kemper and Neumann, ICDE 2011.
- [Hekaton: SQL Server's Memory-Optimized OLTP Engine](https://web.eecs.umich.edu/~mozafari/fall2015/eecs584/papers/hekaton.pdf): Diaconu et al., SIGMOD 2013.
- [Speedy Transactions in Multicore In-Memory Databases](https://people.csail.mit.edu/stephentu/papers/silo.pdf): Tu, Zheng, Kohler, Liskov and Madden, SOSP 2013 (Silo).
- [Fast Databases with Fast Durability and Recovery Through Multicore Parallelism](https://faculty.cc.gatech.edu/~jarulraj/courses/4420-s19/papers/12-logging/zheng-osdi14.pdf): Zheng, Tu, Kohler and Liskov, OSDI 2014 (SiloR).
- [Adaptive Logging: Optimizing Logging and Recovery Costs in Distributed In-memory Databases](https://www.comp.nus.edu.sg/~ooibc/alogging-sigmod16.pdf): Yao, Agrawal, Chen, Ooi and Wu, SIGMOD 2016.
- [Fast Failure Recovery for Main-Memory DBMSs on Multicores](https://arxiv.org/pdf/1604.03226): Wu, Guo, Chan and Tan, SIGMOD 2017 (PACMAN).
- [Scalable Replay-Based Replication for Fast Databases](http://www.vldb.org/pvldb/vol10/p2025-qin.pdf): Qin, Brown and Goel, PVLDB 10, 2017.
- [Taurus: Lightweight Parallel Logging for In-Memory Database Management Systems](https://arxiv.org/pdf/2010.06760): Xia, Yu, Pavlo and Devadas, PVLDB 14 (extended version).

**Courses**
- [CMU 15-721 Logging and Recovery notes](https://15721.courses.cs.cmu.edu/spring2018/notes/12-logging.pdf): Andy Pavlo's advanced database course, spring 2018. Physical, logical and command logging; SiloR.

**Systems documentation**
- [Volt Active Data: Command Logging and Recovery](https://docs.voltactivedata.com/UsingVoltDB/ChapCmdLog.php) and [Configuring Command Logging for Optimal Performance](https://docs.voltactivedata.com/UsingVoltDB/CmdLogConfig.php).
- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/): AOF, fsync policies, multi-part AOF.
- [Dragonfly AOF](https://dragonflydb.io/docs/managing-dragonfly/aof) and [snapshotting](https://www.dragonflydb.io/docs/managing-dragonfly/snapshotting).
- [Valkey 9.1 overview](https://www.computerweekly.com/blog/Open-Source-Insider/Valkey-91-grows-up-Its-a-database-says-key-maintainer): Computer Weekly, May 2026.
- [Durability for Memory-Optimized Tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables): SQL Server In-Memory OLTP.

## ***Related Notes***
---
*The disk-engine log this note contrasts with, the replication and determinism ideas command logging depends on, and the hardware that blurs memory and storage.*

- [[Write-Ahead Logging]] — The disk engine's log: ARIES, steal/no-force, group commit and Aether's early lock release.
- [[Persistent Memory Crash Consistency]] — Logging when memory itself is durable and a flush plus fence replaces fsync.
- [[Crash Consistency]] — What fsync does and doesn't guarantee for log files and checkpoints.
- [[Deterministic Transactions]] — Calvin and Aria replicate and recover from transaction inputs, the same bet as command logging.
- [[Event Sourcing and CQRS]] — Commands versus events at the application level; the same split as command versus value logging.
- [[MVCC and Version Garbage Collection]] — Why multi-version engines log values and what snapshot isolation does to replay order.
- [[Parallel State Machine Replication]] — Replaying an ordered log on many cores without diverging.
- [[Replication]] — Shipping logs or inputs to replicas, the main way in-memory systems avoid long recoveries.
- [[Distributed Snapshots]] — Consistent cuts across processes, the general form of a transaction-consistent checkpoint.
- [[Checkpointing]] — Checkpoint frequency and cost in general.
- [[Actor-Oriented Databases]] — Early lock release with explicit commit dependencies in Orleans.
- [[Distributed Transactions]] — The 2PC and locking that command-logged clusters order around.
- [[Buffered vs Direct IO in Databases]] — How the log and checkpoint writes reach the device.
