---
tags:
  - distributed-systems
  - data-and-storage
  - storage-engines
  - buffer-management
  - direct-io
  - page-cache
  - postgresql
  - atomic-writes
status: complete
sources:
  - https://www.postgresql.org/docs/18/runtime-config-resource.html
  - https://www.postgresql.org/docs/current/runtime-config-developer.html
  - https://www.postgresql.org/docs/16/release-16.html
  - https://www.postgresql.org/about/featurematrix/detail/asynchronous-io-aio
  - https://www.postgresql.org/docs/19/release-19.html
  - https://wiki.postgresql.org/wiki/AIO
  - https://thebuild.com/blog/async-io-in-postgresql-19-the-year-after/
  - https://www.postgresql.org/message-id/CAAKRu_b=roA_nntHxV3POk06b0JPhT5N3HDDSNRBV+2FgLcUBQ@mail.gmail.com
  - https://lwn.net/Articles/1016505/
  - https://lwn.net/Articles/1060063/
  - https://lwn.net/Articles/1072019/
  - https://lwn.net/Articles/1066981/
  - https://lkml.rescloud.iu.edu/2608.2/04478.html
  - https://lwn.net/Articles/1003083
  - https://man7.org/linux/man-pages/man2/open.2.html
  - https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysql-nutshell.html
  - https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-diskio.html
  - https://db.cs.cmu.edu/mmap-cidr2022/
  - https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf
  - https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf
  - https://scylladb.com/2017/10/05/io-access-methods-scylla/
  - https://www.scylladb.com/2024/11/25/database-internals-working-with-io/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Ways to Reach a File|Four Ways to Reach a File]]
    - [[#Double Buffering|Double Buffering]]
    - [[#What Direct IO Does and Does Not Promise|What Direct IO Does and Does Not Promise]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Two Write Paths|The Two Write Paths]]
    - [[#Why Atomic Writes Favor Direct IO|Why Atomic Writes Favor Direct IO]]
    - [[#What a Database Must Rebuild Without the Page Cache|What a Database Must Rebuild Without the Page Cache]]
    - [[#PostgreSQL's Path: AIO First, Direct IO Later|PostgreSQL's Path: AIO First, Direct IO Later]]
    - [[#Middle Grounds|Middle Grounds]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A database either lets the kernel's page cache sit between its buffer pool and the disk (buffered I/O) or bypasses it with `O_DIRECT` and does all caching, read-ahead and write scheduling itself. Buffered I/O is easier and forgiving on shared machines but caches pages twice and can't give untorn writes; direct I/O gives control and is where Linux's atomic writes work, but only pays off once the database has rebuilt what the kernel did for it.*

- **Buffered** (PostgreSQL's default): every read and write goes through the [[Page Cache and Memory Reclaim|page cache]]. The kernel does read-ahead and writeback, and it uses spare RAM even when the buffer pool is small. The cost is double buffering, unpredictable writeback, and pages that can be torn because the kernel writes them back on its own schedule.
- **Direct** (`O_DIRECT`; MySQL InnoDB's default on Linux since 8.4, ScyllaDB's design): data moves between the device and the database's own memory. The database must size a big buffer pool, issue its own read-ahead, use asynchronous I/O, and keep buffers aligned.
- **Why it matters now:** Linux's untorn `RWF_ATOMIC` writes work for direct I/O, so a direct-I/O database can drop its torn-page defense ([[Write-Ahead Logging|full-page writes]] or a doublewrite buffer). PostgreSQL, which is buffered, can't use them yet. In late 2026 the kernel side is a buffered "writethrough" path still in RFC, and the PostgreSQL side has asynchronous reads (18, 19) while asynchronous writes and usable direct I/O are still in development.

## ***The Problem***
---
*A database already has a cache, its buffer pool, that knows which pages matter, when a page is safe to write, and what to prefetch. The kernel's page cache knows none of this, yet by default sits under it. Whether to keep it there decides memory efficiency, write latency, and whether pages can be written atomically.*

- **Two caches, one RAM.** With buffered I/O a hot page often sits in both the database's buffer pool and the page cache. PostgreSQL documents the result: start `shared_buffers` at 25% of RAM, and "because PostgreSQL also relies on the operating system cache, it is unlikely that an allocation of more than 40% of RAM to `shared_buffers` will work better than a smaller amount" ([PostgreSQL 18 docs](https://www.postgresql.org/docs/18/runtime-config-resource.html)). InnoDB, which uses direct I/O, recommends 50 to 75% of memory for its buffer pool ([MySQL 8.4 docs](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-diskio.html)).
- **The kernel schedules your writes.** Dirty pages wait in the page cache until writeback, and the kernel "cannot tell important I/O from background I/O", so write storms can slow foreground reads ([ScyllaDB, Nov 2024](https://www.scylladb.com/2024/11/25/database-internals-working-with-io/)).
- **Torn pages.** A page left in the page cache has "a large window in time where the pages could be modified", and memory pressure or reclaim can produce a torn write ([LWN, May 2026](https://lwn.net/Articles/1072019/)). PostgreSQL defends with full-page images in the WAL, which in Andres Freund's benchmark cost about 1.7x in transactions per second and 14x more WAL ([LWN, May 2026](https://lwn.net/Articles/1072019/)); see [[Crash Consistency]].
- **But direct I/O is not a free switch.** PostgreSQL's direct-I/O setting exists, but its docs say "Currently this feature reduces performance, and is intended for developer testing only" ([PostgreSQL 19 docs](https://www.postgresql.org/docs/current/runtime-config-developer.html)). Freund: "To be sane to use DIO requires a much larger buffer pool than using buffered IO would", which rules it out on shared machines ([LWN comment, Apr 2025](https://lwn.net/Articles/1016505/)), and "well over 50% of users" could not benefit ([LWN, Mar 2026](https://lwn.net/Articles/1060063/)).

## ***Foundations***
---
*Four access methods differ in who owns caching, read-ahead and scheduling. Double buffering is the arithmetic of two caches sharing memory. Direct I/O removes the cache but does not by itself make data durable.*

### Four Ways to Reach a File

*Avi Kivity's 2017 comparison is still the clearest map: moving down the table, the application takes over more of what the kernel did, and gets more control and more work.*

| | `read`/`write` (buffered) | `mmap` | Direct I/O (`O_DIRECT`) | Async direct I/O |
|---|---|---|---|---|
| Who controls the cache | Kernel | Kernel | Application | Application |
| Extra copy | Yes | No | No | No |
| MMU (page table) activity | Low | High | None | None |
| I/O scheduling | Kernel | Kernel | Mixed | Application |
| Thread blocks on a miss | Yes | Yes (page fault) | Yes, on every I/O | No |
| Alignment | Automatic | Automatic | Manual | Manual |
| Application complexity | Low | Low | Moderate | High |

Source: [ScyllaDB, Oct 2017](https://scylladb.com/2017/10/05/io-access-methods-scylla/). "Async" originally meant Linux AIO (`io_submit`/`io_getevents`); today it usually means [[io_uring]], which also makes buffered I/O asynchronous (see that note).

- **`mmap` is the tempting outlier.** It avoids the copy and lets the DBMS skip tracking which pages are in memory. The CIDR 2022 paper by Crotty, Leis and Pavlo found it unsafe and slow for databases: the OS can flush a dirty page before the transaction commits; a miss is a blocking page fault; errors and checksums are hard to handle; and eviction does not scale on fast SSDs (single-threaded kswapd, page-table contention, TLB shootdowns). Against `fio` with `O_DIRECT`, mmap was 2 to 20x worse once eviction started or with multiple SSDs, about 20x on a 10-SSD scan. MongoDB, InfluxDB and SingleStore moved off mmap; LMDB still relies on it ([paper](https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf); [CMU page](https://db.cs.cmu.edu/mmap-cidr2022/)). The paper's prescription: mmap only for read-only data that fits in memory, otherwise "never". Kernel details are in [[Virtual Memory and Paging]].

### Double Buffering

*With buffered I/O a page read into the buffer pool passed through the page cache and may stay there, so the same bytes occupy RAM twice. What counts is how many distinct pages are cached.*

$$
C_{\text{unique}} = B + P - O, \qquad 0 \le O \le \min(B, P)
$$

**In plain English:** the distinct data cached ($C_{\text{unique}}$) is the buffer pool ($B$) plus the page cache ($P$) minus the overlap ($O$), the pages held in both. With direct I/O, relation data does not enter the page cache, so $O \approx 0$ and nearly all of RAM can be $B$.

**Worked example (illustrative numbers, not a benchmark).** A 64 GiB database server with 4 GiB for the OS and processes:

| Setup | $B$ | $P$ | $O$ (assumed) | $C_{\text{unique}}$ |
|---|---|---|---|---|
| Buffered, `shared_buffers` at the documented 25% | 16 GiB | 44 GiB | 12 GiB (the hot set, cached twice) | 48 GiB |
| Buffered, `shared_buffers` at 75% | 48 GiB | 12 GiB | 10 GiB | 50 GiB |
| Direct I/O, `shared_buffers` at 56 GiB | 56 GiB | ~0 | ~0 | 56 GiB |

The middle row shows why PostgreSQL's docs cap the useful size near 40%: making $B$ large while still buffered mostly shrinks $P$ and grows the overlap. The third row is the payoff direct I/O promises, but only if the database is the only big memory user on the machine and can size $B$ correctly, which is Freund's point about shared hardware.

### What Direct IO Does and Does Not Promise

*`O_DIRECT` changes where data is cached, not whether it is durable. It also brings alignment rules and a warning against mixing it with buffered access to the same file.*

- **Not durability.** `O_DIRECT` makes "an effort to transfer data synchronously" but doesn't guarantee that data and needed metadata are written; for that, combine it with `O_SYNC` or call `fdatasync()` ([open(2)](https://man7.org/linux/man-pages/man2/open.2.html)). The device's own write cache still needs a flush or FUA ([[Block Layer and IO Schedulers]], [[Crash Consistency]]).
- **Alignment.** Buffer address, file offset and length may need alignment, and misaligned I/O either fails with `EINVAL` or silently falls back to buffered I/O. Since Linux 6.1, `statx()` with `STATX_DIOALIGN` reports the requirements per file ([open(2)](https://man7.org/linux/man-pages/man2/open.2.html)). Self-aligned applications can issue 512-byte reads where the kernel would over-align to 4096 ([ScyllaDB, 2024](https://www.scylladb.com/2024/11/25/database-internals-working-with-io/)).
- **Don't mix.** The man page warns against mixing `O_DIRECT` and normal I/O, or `mmap`, on overlapping ranges of the same file ([open(2)](https://man7.org/linux/man-pages/man2/open.2.html)). That is why a database tends to choose one mode per file type (data files, WAL).

## ***How We Got Here***
---
*Databases have used their own buffer pools since System R. What changed is that SSDs got fast enough for the kernel's general-purpose paths to become the bottleneck, and atomic writes arrived only for direct I/O, turning an old tuning choice into a correctness and cost question.*

```mermaid
timeline
    title Buffered vs direct I/O in databases
    2011 : LMDB and LevelDB built on mmap
    2015 : MongoDB makes WiredTiger the default, leaving MMAPv1
    2017 : ScyllaDB explains its async direct I/O design (Seastar)
    2018 : fsyncgate shows buffered writeback errors can be lost
    2022 : CIDR mmap paper (Crotty, Leis, Pavlo)
    2023 : PostgreSQL 16 adds debug_io_direct; vmcache and exmap (SIGMOD)
    2024 : MySQL 8.4 defaults InnoDB to O_DIRECT on Linux; RWF_ATOMIC for direct I/O; uncached buffered I/O patches
    2025 : PostgreSQL 18 ships asynchronous reads (worker, io_uring)
    2026 : Buffered atomic writes debated; RWF_WRITETHROUGH RFCs; PostgreSQL 19 self-tuning I/O workers
```

- **mmap's rise and retreat.** LMDB and LevelDB (2011) used mmap; RocksDB forked LevelDB "partly due to performance bottlenecks for reads caused by" mmap; MongoDB's MMAPv1 was deprecated after WiredTiger became the default in 2015 and removed in 2019 ([CIDR 2022](https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf)).
- **2017: going all the way.** ScyllaDB chose asynchronous direct I/O "to achieve top performance and control", wrapping the complexity in Seastar ([ScyllaDB](https://scylladb.com/2017/10/05/io-access-methods-scylla/)).
- **2018: the buffered contract bites.** PostgreSQL learned that a failed writeback could be reported once and then forgotten, so retrying `fsync()` could falsely succeed; details are in [[Write-Ahead Logging]] and [[Crash Consistency]].
- **2023: a direct-I/O switch, for developers.** PostgreSQL 16 (Sep 14, 2023) added `debug_io_direct` "for developer usage" ([release notes](https://www.postgresql.org/docs/16/release-16.html)). The same year, vmcache (SIGMOD 2023) showed a buffer manager can use virtual-memory tricks without mmap's problems ([paper](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)).
- **2024: MySQL flips its default.** In MySQL 8.4 `innodb_flush_method` on Linux became "`O_DIRECT` if supported, otherwise `fsync`" (previously `fsync`) ([MySQL 8.4 docs](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysql-nutshell.html)). Linux merged `RWF_ATOMIC` untorn writes for direct I/O in 6.11 ([[Crash Consistency]]).
- **2025 to 2026: PostgreSQL goes asynchronous first.** PostgreSQL 18 (Sep 25, 2025) shipped AIO for reads; PostgreSQL 19 (Nov 19, 2026) made the worker pool self-tuning. Meanwhile the kernel debated how to give buffered writers like PostgreSQL atomicity ([[#Where It Is Now|below]]).

## ***How It Works***
---
*The difference shows most on the write path: buffered writes are copied and written back later on the kernel's schedule, direct writes go to the device when the database says. That timing is what makes untorn writes possible, and what forces the database to rebuild read-ahead, asynchrony and memory sizing.*

### The Two Write Paths

*A buffered write returns after a memory copy; durability and the actual device I/O come later. A direct write is the device I/O, so the database chooses its size, timing and atomicity.*

```mermaid
flowchart LR
    subgraph Buffered
        BP1["Buffer pool page (8 KiB)"] -->|"write(): copy"| PC["Page cache: two 4 KiB pages, dirty"]
        PC -->|"writeback, kernel's timing, page by page"| D1[("Device")]
        CK1["Checkpoint: fsync()"] -.->|"forces remaining writeback + cache flush"| D1
    end
    subgraph Direct
        BP2["Buffer pool page (8 KiB, aligned)"] -->|"pwrite / io_uring, one 8 KiB I/O"| D2[("Device")]
        CK2["Checkpoint: fdatasync() or O_DSYNC"] -.->|"device cache flush"| D2
    end
```

- **Buffered:** `write()` copies the page into the page cache and returns. The kernel writes it back later (or at `fsync()`), and is free to write the two 4 KiB halves of an 8 KiB database page separately. Reads that miss the buffer pool may hit the page cache, which is why a small buffer pool still performs.
- **Direct:** the I/O is issued from the database's own memory. The database decides how many pages to combine into one write and when, which matters for latency and for the device ([[SSD Interference and Data Placement]], [[Multi-Tenant Storage QoS]]).

### Why Atomic Writes Favor Direct IO

*Untorn writes need one I/O that carries the whole page and a buffer nobody changes mid-flight. Direct I/O gives both naturally; the page cache gives neither.*

The torn-page defense costs extra bytes per page per checkpoint cycle. With PostgreSQL's full-page writes on, the first change to a page after a checkpoint logs the whole page ([[Write-Ahead Logging]]):

$$
W_{\text{cycle}} \approx N_{\text{pages}} \times \left( S_{\text{page}} + S_{\text{FPI}} \right) + W_{\text{records}}
$$

**In plain English:** in each checkpoint cycle, every distinct page touched ($N_{\text{pages}}$) is written once to the data file ($S_{\text{page}}$) and once more as a full-page image in the WAL ($S_{\text{FPI}}$, up to a page), on top of the ordinary WAL records. Untorn writes remove the $S_{\text{FPI}}$ term.

**Worked example.** A checkpoint cycle dirties 100,000 distinct 8 KiB pages. Data-file writes: 100,000 x 8 KiB ≈ 781 MiB. Full-page images: up to another ≈ 781 MiB of WAL (less if compressed or if the page has a "hole"), also shipped to replicas and archived. Freund's benchmark measured the overall effect as about 14x more WAL and about 1.7x lower throughput ([LWN, May 2026](https://lwn.net/Articles/1072019/)).

Why the kernel can drop that term only for direct I/O today:

1. **One I/O per page.** `RWF_ATOMIC` asks the block layer to write a buffer untorn, within device-reported size and alignment limits ([[Crash Consistency]]). A direct write is one bio built from the caller's buffer, so the flag applies to exactly the database page.
2. **Writeback doesn't know page boundaries.** In the page cache, an 8 KiB page is two 4 KiB pages (or part of a larger folio) that writeback, reclaim or a fault can touch at different times. Earlier buffered-atomic designs "struggled to tell the writeback path to treat a write atomically" ([LWN, May 2026](https://lwn.net/Articles/1072019/)).
3. **Stable buffers.** The bytes must not change while the I/O is in flight, or checksums break. Christoph Hellwig noted the writeback lock can give that; for direct I/O it is the database's own discipline ([LWN, May 2026](https://lwn.net/Articles/1072019/)).

Ted Ts'o's account is that atomic guarantees started with cloud vendors' software-defined storage for direct-I/O databases, where gains of about 2x were common, and buffered databases now want the same ([LWN, May 2026](https://lwn.net/Articles/1072019/)). Freund also flagged a conflict on the database side: PostgreSQL's write combining merges up to 32 neighboring 8 KiB buffers into one vectored write, which sits awkwardly with per-page atomic semantics ([LWN comment, Apr 2025](https://lwn.net/Articles/1016505/)).

### What a Database Must Rebuild Without the Page Cache

*Turning on `O_DIRECT` removes four things the kernel did silently. Until the database does them itself, direct I/O is slower, which is exactly PostgreSQL's warning.*

| Kernel did, under buffered I/O | Database must do, under direct I/O | Who has it |
|---|---|---|
| Read-ahead for sequential and nearby reads | Its own prefetching, including for index scans | PostgreSQL read streams (17 onward); the AIO wiki warns that without readahead for ordered index scans "common queries will be slower by orders of magnitude" ([wiki](https://wiki.postgresql.org/wiki/AIO)) |
| Use all free RAM as cache | Size the buffer pool to most of RAM, and resize it | InnoDB's 50 to 75% guidance ([MySQL docs](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-diskio.html)); resizing is the planned [[Elastic Database Memory]] topic |
| Absorb writes; flush in the background | Asynchronous, combined writes with its own scheduler | ScyllaDB's I/O scheduler; PostgreSQL write combining (in review, 2026) |
| Hide synchronous I/O latency behind other processes | Asynchronous I/O so one backend can keep many I/Os in flight | [[io_uring]] or worker-based AIO |

ScyllaDB's view of the same list: the application gains control of caching, read-ahead, I/O scheduling and thread count, but "Using asynchronous I/O requires that the application is written using callbacks, coroutines, or a similar method" ([ScyllaDB, 2017](https://scylladb.com/2017/10/05/io-access-methods-scylla/)). The scheduling side links to [[Database Admission Control]] and [[Tail Latency and Hedging]].

**Lighter buffer managers.** The mmap paper recommends "lightweight buffer management techniques" such as pointer swizzling instead of mmap ([CIDR 2022](https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf)). vmcache maps storage into *anonymous* virtual memory, reads pages in with `pread` and evicts with `madvise(MADV_DONTNEED)`, so the page table replaces the buffer-pool hash table. Stock Linux then spent 79% of CPU in TLB shootdowns, so the authors added a kernel module, exmap, which improved random out-of-memory lookups by about 60% and reached 6 GiB/s with four threads and io_uring ([vmcache, SIGMOD 2023](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)).

### PostgreSQL's Path: AIO First, Direct IO Later

*PostgreSQL's AIO project aims at "asynchronous I/O, vectored/multiblock I/O and optional direct I/O", in that order: asynchronous reads shipped first, writes are in review, and direct I/O stays a developer switch until both are done.*

```mermaid
stateDiagram-v2
    [*] --> Buffered_sync: before 17
    Buffered_sync --> Read_streams: 17, streaming reads
    Read_streams --> AIO_reads: 18, io_method worker or io_uring
    AIO_reads --> Self_tuning: 19, scaling workers, EXPLAIN (IO)
    Self_tuning --> AIO_writes: in review 2026, write combining
    AIO_writes --> Direct_IO_usable: goal, debug_io_direct becomes practical
```

- **PostgreSQL 18:** `io_method` = `worker` (default), `io_uring` (Linux, needs a liburing build) or `sync`; `io_workers` default 3; `effective_io_concurrency` default 16; `io_combine_limit` default 128 kB ([PostgreSQL 18 docs](https://www.postgresql.org/docs/18/runtime-config-resource.html)). AIO covers sequential scans, bitmap heap scans and vacuum ([feature matrix](https://www.postgresql.org/about/featurematrix/detail/asynchronous-io-aio)).
- **PostgreSQL 19 (Nov 19, 2026):** `io_workers` is replaced by `io_min_workers`, `io_max_workers`, `io_worker_idle_timeout` and `io_worker_launch_interval`, so the pool scales with I/O wait; read-ahead scheduling improves for large requests; `EXPLAIN ANALYZE (IO)` reports per-node asynchronous I/O; full-page-image bytes are now reported in `pg_stat_wal`, VACUUM logs and `EXPLAIN (ANALYZE, WAL)` ([release notes](https://www.postgresql.org/docs/19/release-19.html); [Pettus, Apr 2026](https://thebuild.com/blog/async-io-in-postgresql-19-the-year-after/)).
- **Writes:** write streams for the checkpointer, bgwriter, COPY and VACUUM are listed as to-do or in progress ([wiki](https://wiki.postgresql.org/wiki/AIO)). Melanie Plageman's write-combining series (v16, Aug 2026) groups adjacent dirty buffers into one write for the checkpointer, bgwriter and evicting backends; she reports p99 latency improving "by 80%+" in IOPS-constrained environments, with occasional p999 spikes when many backends contend for one combined write ([pgsql-hackers, Aug 19, 2026](https://www.postgresql.org/message-id/CAAKRu_b=roA_nntHxV3POk06b0JPhT5N3HDDSNRBV+2FgLcUBQ@mail.gmail.com)).
- **Direct I/O:** `debug_io_direct` takes `data`, `wal` and `wal_init`; it is still documented in PostgreSQL 19 as reducing performance and "intended for developer testing only" ([docs](https://www.postgresql.org/docs/current/runtime-config-developer.html)).

### Middle Grounds

*Two kernel features sit between the extremes: keep buffered semantics but stop polluting the cache, or keep buffered semantics but issue the write at once so it can be atomic.*

| Mode | What happens | Gets you | Doesn't get you | Status |
|---|---|---|---|---|
| Buffered | Copy into page cache, write back later | Simplicity, free-RAM caching | Untorn writes, write timing | Default everywhere |
| `RWF_DONTCACHE` (uncached buffered) | Uses the page cache, then drops the range after the read copy or after writeback completes | Cache control without `O_DIRECT`'s alignment rules; about 65% better throughput and no kswapd activity on Axboe's streaming tests | Atomicity | Merged in 2025 ([LWN, Dec 2024](https://lwn.net/Articles/1003083); [[Page Cache and Memory Reclaim]]) |
| `RWF_WRITETHROUGH` | Copy into page cache, then immediately submit the I/O (direct-I/O back end) | A base for `RWF_ATOMIC` on buffered files | Durability: it "simply indicates that the write has been issued", unlike `RWF_DSYNC`; not atomic by itself | RFC, v3 in Aug 2026 |
| `O_DIRECT` | Device to user buffer | Control, `RWF_ATOMIC` today | Kernel read-ahead and free-RAM caching | Mainline |

Sources for the writethrough row: [LWN, Mar 2026](https://lwn.net/Articles/1060063/), [LWN, May 2026](https://lwn.net/Articles/1072019/), [RFC v2, Apr 2026](https://lwn.net/Articles/1066981/), [RFC v3 review, Aug 2026](https://lkml.rescloud.iu.edu/2608.2/04478.html).

## ***Where It Is Now***
---
*As of December 10, 2026: MySQL defaults to direct I/O and Linux's atomic writes serve it; PostgreSQL has asynchronous reads in two releases, asynchronous writes in review and direct I/O still a developer switch; the kernel is building buffered writethrough as the route to buffered atomic writes, and no design has merged.*

- **The kernel debate (Feb to May 2026).** Pankaj Raghav restarted the buffered-atomic-writes discussion in February 2026. Hellwig argued for helping PostgreSQL "move off buffered I/O instead of adding more special cases"; Freund answered that direct I/O is still slower for PostgreSQL and suits only larger installations; Dave Chinner said writethrough is inherently synchronous and should behave like direct I/O. Raghav's plan: writethrough with immediate initiation, stable pages, then single-I/O atomic writes over aligned ranges ([LWN, Mar 2, 2026](https://lwn.net/Articles/1060063/)). At LSFMM+BPF 2026, Ojaswin Mujoo's writethrough prototype gave 35 to 60% faster random writes to separate files but up to 65% slower writes when threads share a file (inode-lock contention); Josef Bacik proposed decomposed io_uring operations instead; Amir Goldstein favored a well-documented new flag. No decision ([LWN, May 14, 2026](https://lwn.net/Articles/1072019/)).
- **Kernel patches.** Mujoo's "buffered write-through support to iomap & xfs" went from RFC v1 (March 2026) to v2 (Apr 9, 2026: synchronous and AIO variants, DSYNC support; `RWF_ATOMIC` listed as future work) ([LWN](https://lwn.net/Articles/1066981/)) to an 11-patch RFC v3 under review in August 2026 ([LKML](https://lkml.rescloud.iu.edu/2608.2/04478.html)). I found no merge into a released kernel.
- **PostgreSQL.** 19 is out (Nov 19, 2026) with self-scaling I/O workers and I/O visibility; write combining is at v16 in review; `debug_io_direct` is still developer-only ([release notes](https://www.postgresql.org/docs/19/release-19.html); [pgsql-hackers](https://www.postgresql.org/message-id/CAAKRu_b=roA_nntHxV3POk06b0JPhT5N3HDDSNRBV+2FgLcUBQ@mail.gmail.com); [docs](https://www.postgresql.org/docs/current/runtime-config-developer.html)). The doublewrite-buffer alternative to full-page writes is covered in [[Crash Consistency]].
- **MySQL.** `O_DIRECT` by default on Linux since 8.4, with a larger doublewrite batch (`innodb_doublewrite_pages` 128) and `innodb_use_fdatasync` on ([MySQL 8.4](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysql-nutshell.html)). Whether doublewrite turns off on `RWF_ATOMIC` devices is an operator choice ([[Crash Consistency]]).
- **Lower-level direct-I/O speedups.** Linux 7.3 (Oct 2026) streamlined small direct reads, and per-core direct-I/O overhead is being cut after an SPDK comparison ([[Block Layer and IO Schedulers]]), which narrows the gap that pushes engines to [[NVMe and User-Space Storage|user-space storage]].

## ***Trade-offs & Open Problems***
---
*Buffered I/O is the right default for a database that shares a machine and wants to be easy; direct I/O is right for one that owns the machine and has the engineering to replace the kernel's help. The open problems are atomicity for buffered writers and making direct I/O safe to recommend for ordinary deployments.*

| | Buffered | Direct |
|---|---|---|
| Memory | Uses spare RAM automatically; pays for double buffering | Every byte cached once; buffer pool must be sized to the box |
| Shared or small hosts | Degrades gracefully | Poor: an undersized pool means real I/O for every miss |
| Read-ahead | Free from the kernel | Must be built (sequential and index scans) |
| Write timing | Kernel's writeback; storms possible | Database's own scheduler |
| Torn pages | Need full-page writes or doublewrite | `RWF_ATOMIC` within device limits |
| Errors | Writeback errors surface late, at `fsync()` ([[Write-Ahead Logging]]) | Reported on the I/O itself |
| Complexity | Low | High: alignment, async I/O, no mixing with buffered access |

Open problems:

- **A buffered atomic-write contract.** Writethrough is not atomic or durable by itself; stable pages, folio sizes and same-file lock contention are unresolved, and Corbet expected "another half-dozen or so" LSFMM sessions ([LWN, Mar 2026](https://lwn.net/Articles/1060063/); [LWN, May 2026](https://lwn.net/Articles/1072019/)).
- **Write combining vs atomicity.** Combining many pages into one write is good for latency and devices; atomic writes are per page and bounded by device limits (16 KiB on NVMe in one example) ([LWN comment, Apr 2025](https://lwn.net/Articles/1016505/)).
- **Making direct I/O the safe choice** for the majority who run databases on shared or small machines, which needs elastic buffer pools ([[Elastic Database Memory]]) and good default sizing.
- **Buffer managers on fast storage.** mmap's eviction and TLB costs and vmcache's need for a kernel module show the OS memory path is still the bottleneck at millions of IOPS ([CIDR 2022](https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf); [vmcache](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)).

## ***Resources***
---
*Start with the ScyllaDB access-methods post for the map and the CIDR mmap paper for why databases manage their own memory. Then the two 2026 LWN articles for the atomic-write debate, and the PostgreSQL AIO wiki and release notes for where one major engine stands.*

**Papers**
- [Are You Sure You Want to Use MMAP in Your Database Management System?](https://www.pdl.cmu.edu/ftp/Database/p13-crotty.pdf): Crotty, Leis and Pavlo, CIDR 2022 ([project page](https://db.cs.cmu.edu/mmap-cidr2022/)).
- [Virtual-Memory Assisted Buffer Management](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf): Leis, Alhomssi, Ziegler, Loeck and Dietrich, SIGMOD 2023 (vmcache, exmap).

**Kernel**
- [The ongoing quest for atomic buffered writes](https://lwn.net/Articles/1060063/): Jonathan Corbet, LWN, Mar 2, 2026.
- [Buffered atomic writes, writethrough, and more](https://lwn.net/Articles/1072019/): Jake Edge, LWN, May 14, 2026 (LSFMM+BPF 2026).
- [Add buffered write-through support to iomap & xfs (RFC v2)](https://lwn.net/Articles/1066981/), Apr 2026; [RFC v3 patch 4 review](https://lkml.rescloud.iu.edu/2608.2/04478.html), Aug 2026.
- [Uncached buffered IO](https://lwn.net/Articles/1003083): Jens Axboe, Dec 2024.
- [Postgres, FPW=off and DIO](https://lwn.net/Articles/1016505/): Andres Freund's LWN comment, Apr 2025.
- [open(2)](https://man7.org/linux/man-pages/man2/open.2.html): `O_DIRECT` semantics, alignment, `STATX_DIOALIGN`.

**Databases**
- [PostgreSQL AIO wiki](https://wiki.postgresql.org/wiki/AIO); [resource settings (18)](https://www.postgresql.org/docs/18/runtime-config-resource.html); [developer options (19)](https://www.postgresql.org/docs/current/runtime-config-developer.html); [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html); [PostgreSQL 16 release notes](https://www.postgresql.org/docs/16/release-16.html).
- [Async IO in PostgreSQL 19: the year after](https://thebuild.com/blog/async-io-in-postgresql-19-the-year-after/): Christophe Pettus, Apr 2026.
- [Checkpointer write combining discussion](https://www.postgresql.org/message-id/CAAKRu_b=roA_nntHxV3POk06b0JPhT5N3HDDSNRBV+2FgLcUBQ@mail.gmail.com): Melanie Plageman, Aug 2026.
- [MySQL 8.4 changed defaults](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysql-nutshell.html); [Optimizing InnoDB disk I/O](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-diskio.html).
- [Different I/O Access Methods for Linux, What We Chose for ScyllaDB, and Why](https://scylladb.com/2017/10/05/io-access-methods-scylla/): Avi Kivity, 2017; [Database Internals: Working with IO](https://www.scylladb.com/2024/11/25/database-internals-working-with-io/): Pavel Emelyanov, 2024.

## ***Related Notes***
---
*This note is the database's side of the I/O path. The torn-page and durability mechanics, and the kernel's own caching and submission paths, live in the notes below.*

- [[Crash Consistency]] — `RWF_ATOMIC` untorn writes, doublewrite buffers and the buffered-atomic-write debate.
- [[Write-Ahead Logging]] — Full-page writes, fsyncgate, and why the log is flushed before pages.
- [[SSD Interference and Data Placement]] — What the device does with the writes a direct-I/O engine schedules.
- [[Multi-Tenant Storage QoS]] — Scheduling I/O between tenants once the database owns it.
- [[Database Admission Control]] — Limiting work when I/O and memory are the bottleneck.
- [[Tail Latency and Hedging]] — Why write storms show up at p99.
- [[LSM Trees]] — Engines whose compaction I/O is often run with direct I/O.
- [[Cloud-Native Database Storage]] — Page stores where the local page cache matters less.
- [[Elastic Database Memory]] — Planned: resizing buffer pools, the prerequisite for direct I/O on shared hosts.
- [[Checkpointing]] — When dirty pages must reach the device.
- [[Page Cache and Memory Reclaim]] — The kernel cache this note is about bypassing, and `RWF_DONTCACHE`.
- [[io_uring]] — Asynchronous I/O for both buffered and direct paths.
- [[Block Layer and IO Schedulers]] — Bios, flush and FUA, and recent direct-I/O speedups.
- [[NVMe and User-Space Storage]] — Device atomicity limits and bypassing the kernel entirely.
- [[Virtual Memory and Paging]] — Page tables and TLB shootdowns behind mmap's costs.
- [[File Systems]] — How ext4 and XFS implement direct and buffered paths.
- [[Block-Layer Data Protection]] — Application-supplied T10 PI through io_uring, which works only with direct I/O.
