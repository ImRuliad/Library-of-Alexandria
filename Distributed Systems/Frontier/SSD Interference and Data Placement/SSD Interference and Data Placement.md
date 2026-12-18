---
tags:
  - distributed-systems
  - frontier
  - storage
  - ssd
  - multi-tenancy
  - data-placement
  - write-amplification
status: draft
sources:
  - https://arxiv.org/html/2503.11665v1
  - https://arxiv.org/html/2610.02676v1
  - https://www.usenix.org/conference/fast26/presentation/song
  - https://www.usenix.org/conference/fast26/presentation/kim-jeeyun
  - https://www.usenix.org/conference/fast22/presentation/wang
  - https://arxiv.org/pdf/2104.12425
  - https://www.usenix.org/conference/fast17/technical-sessions/presentation/huang
  - https://www.pdl.cmu.edu/PDL-FTP/Storage/USENIX_ATC_2021_ZNS_abs.shtml
  - https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf
  - https://usenix.org/conference/fast16/technical-sessions/presentation/hao
  - https://usenix.org/conference/hotstorage14/workshop-program/presentation/kang
  - https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies
  - https://semiconductor.samsung.com/news-events/tech-blog/what-hyperscalers-need-to-know-about-flexible-data-placement-fdp/
  - https://www.snia.org/sites/default/files/technical-work/whitepapers/IntroductiontoStorageDataPlacementwithFDP.pdf
  - https://www.phoronix.com/news/NVMe-FDP-Block-Linux-6.16
  - https://lists.infradead.org/pipermail/linux-nvme/2025-May/056053.html
  - https://ratatoskr.run/linux-fsdevel/2026/02/340727/t
  - https://ratatoskr.run/ceph-devel/2025/12/12451177/t
  - https://github.com/LMCache/LMCache/issues/7274
  - https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why an SSD Has Garbage Collection|Why an SSD Has Garbage Collection]]
    - [[#Write Amplification and the Lifetime of Data|Write Amplification and the Lifetime of Data]]
    - [[#What Tenants Share Inside One Drive|What Tenants Share Inside One Drive]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Placement Interfaces Compared|The Placement Interfaces Compared]]
    - [[#Flexible Data Placement in Detail|Flexible Data Placement in Detail]]
    - [[#Case - Meta's CacheLib Flash Cache|Case - Meta's CacheLib Flash Cache]]
    - [[#Case - Several Tenants on One Drive|Case - Several Tenants on One Drive]]
    - [[#Case - Log-Structured Cloud Block Storage|Case - Log-Structured Cloud Block Storage]]
    - [[#Carrying Hints Through a Distributed Stack|Carrying Hints Through a Distributed Stack]]
    - [[#Placement and Scheduling Together|Placement and Scheduling Together]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When many tenants or data types share one SSD, the drive's own garbage collection mixes their data and copies one tenant's bytes to make room for another's. Data placement interfaces let the host say which writes belong together, so data that dies together is erased together, and one tenant's churn stops taxing everyone else.*

- **The tax.** An SSD can't overwrite in place, so it garbage-collects: it copies still-valid pages out of a block before erasing it. The copying is **device-level write amplification (DLWA)**. It eats bandwidth, adds tail latency and wears the flash ([[Flash and Log-Structured File Systems]]).
- **Why sharing makes it worse.** When short-lived and long-lived data land in the same erase block, every cleaning pass drags the long-lived data along. Meta's CacheLib saw DLWA climb from 1.3 at 50% utilization to 3.5 at full utilization when its two cache engines' writes were mixed, and production deployments held about 50% of flash back as spare space to keep it down ([Allison et al., EuroSys '25](https://arxiv.org/html/2503.11665v1)).
- **The fix.** Tag writes by expected lifetime and let the drive keep each tag in its own erase units. NVMe **Flexible Data Placement (FDP)** does this with placement handles on the ordinary block interface. With it, CacheLib's DLWA stayed at about 1.03 at every utilization, and the change is upstream and "deployed at scale" ([Allison et al.](https://arxiv.org/html/2503.11665v1)).
- **The limits.** Placement cuts one source of interference, not all. Tenants still share the drive's spare space, channels and dies: "under heavy GC pressure from random write workloads, shared OP space can lead to noisy neighbor interference" ([Lan et al., Oct 2026](https://arxiv.org/html/2610.02676v1)). Results also vary widely by device and by how well the host guesses lifetimes ([Song et al., FAST '26](https://www.usenix.org/conference/fast26/presentation/song)).
- **As of December 2026:** Linux has had block-level write streams for FDP since 6.16; file-level streams for XFS are still under review; Meta, Microsoft, Google, HPE and Dell's OCP datacenter SSD spec v2.8 (Nov 2026) carries an FDP section; ZNS is standardized but has little uptake on NVMe.

## ***The Problem***
---
*Distributed storage puts many unrelated workloads on the same drives, and a drive's internal cleaning is shared by all of them. You can schedule IO fairly at every layer above and still lose isolation inside the device.*

- **Many writers, one log.** A storage node in a [[Cloud-Native Database Storage|cloud database]], a Ceph OSD, a cache server or a cloud block store puts logs, indexes, cache objects and several customers' data on the same NVMe drives. Each has very different data lifetimes: a cache's small objects are overwritten in seconds, a write-ahead log segment dies in bulk after a checkpoint, cold blobs live for months.
- **The device can't tell them apart.** With the plain block interface the SSD sees only logical block addresses. It appends whatever arrives into the open erase block, so lifetimes get mixed.
- **Mixing costs everyone.** When a block holding mostly long-lived data is cleaned, the drive copies that data even though its owner wrote nothing new. The cleaning competes with reads, so one tenant's random overwrites show up as another tenant's tail latency ([[Tail Latency and Hedging]]). Across 7 million SSD drive-hours in NetApp's fleet, an SSD ran more than twice as slow as its RAID-group peers about 0.6% of the time, mostly from causes internal to the drive ([Hao et al., FAST '16](https://usenix.org/conference/fast16/technical-sessions/presentation/hao); [[Gray and Fail-Slow Failures]]).
- **The bill is capacity, carbon and money.** Operators buy headroom: CacheLib deployments overprovisioned about half the flash, and the EuroSys '25 paper estimates that placement could give "a 2x reduction in SSD device costs and a 4x reduction in embodied carbon footprint" at scale ([Allison et al.](https://arxiv.org/html/2503.11665v1)).
- **Schedulers above can't see it.** Token buckets and cost models in [[Multi-Tenant Storage QoS]] price an IO before it reaches the drive. Garbage collection happens later, depends on what else is on the drive, and changes as the drive fills.

## ***Foundations***
---
*Three ideas carry the rest of the note: flash erases in big blocks, so the drive must clean; how much it copies depends on whether data in a block dies together; and tenants share more inside a drive than just bandwidth.*

### Why an SSD Has Garbage Collection

Flash programs small pages but erases only large blocks, and can't overwrite a page in place. So the drive's flash translation layer (FTL) writes every update to a fresh page, marks the old copy invalid, and later reclaims blocks by copying their still-valid pages elsewhere and erasing them. The full device-side story, including the "log on log" problem when a log-structured file system runs above the FTL, is in [[Flash and Log-Structured File Systems]]; how the host talks to the drive over NVMe queues is in [[NVMe and User-Space Storage]].

### Write Amplification and the Lifetime of Data

Write amplification is how many bytes the flash programs per byte the host asked to write. For greedy cleaning, if a victim block still holds a fraction $u$ of valid pages:

$$
\text{WA} \approx \frac{1}{1-u}
$$

*In words:* to free $(1-u)$ of a block for new data, the drive first rewrites the $u$ that is still live. If the victim is half live, every new byte costs two. If it is 80% live, every new byte costs five. (Derivation and the steady-state version are in [[Flash and Log-Structured File Systems]].)

The lever is $u$. If the pages in a block all become invalid at about the same time, the victim is nearly empty when it's cleaned, $u \approx 0$, and WA approaches 1. That is the whole idea of data placement: **group data by when it will die**. SepBIT made this precise for log-structured storage, showing that an optimal placement uses future knowledge of each block's invalidation time, then approximating it from past behavior ([Wang et al., FAST '22](https://arxiv.org/pdf/2104.12425)).

**Worked example: two tenants, one erase block of 8 pages.**

| | Mixed placement | Separated placement |
|---|---|---|
| Layout | Each block holds 4 pages from tenant A (a log, deleted together after an hour) and 4 from tenant B (hot keys, overwritten within minutes) | A's pages fill A-only blocks; B's pages fill B-only blocks |
| B overwrites its 4 pages | Block is 50% invalid, $u = 0.5$ | B's block is 100% invalid, $u = 0$ |
| Cleaning that block | Copy A's 4 live pages, erase, gain 4 free pages: 8 page writes for 4 new pages, WA = 2 | Erase directly: WA = 1 |
| Who pays | A's data is moved by B's churn, and A's reads queue behind the copies | Nobody else; A's blocks are erased whole an hour later |

Tenant A did nothing different in the two columns. In the mixed column its data is copied, its flash wears faster and its reads wait. That is the noisy neighbour inside the drive.

### What Tenants Share Inside One Drive

| Shared resource | How it couples tenants | Fixed by placement? |
|---|---|---|
| Erase blocks | Mixed lifetimes force copies of other tenants' live data | Yes, if writes are tagged and the device keeps tags apart |
| Overprovisioned (spare) space | One tenant's random writes use up free blocks; GC then runs for everyone | No; Lan et al. found shared spare space still lets heavy random writers interfere ([arXiv 2610.02676](https://arxiv.org/html/2610.02676v1)) |
| Channels and dies | A die busy erasing or programming blocks reads to it | Only by physical partitioning, as in FlashBlox ([FAST '17](https://www.usenix.org/conference/fast17/technical-sessions/presentation/huang)); the OCP spec's FDP "die placement configuration" may aim at this, but its text wasn't read for this note |
| Wear budget | Hot tenants burn erase cycles that the drive levels across all blocks | Partly; FlashBlox lets wear diverge short-term and rebalances it later |
| Controller queues and bandwidth | Plain contention | No; that is the scheduler's job ([[Multi-Tenant Storage QoS]], [[Block Layer and IO Schedulers]]) |

## ***How We Got Here***
---
*The industry has tried roughly every split of work between host and drive: hints, full host control, append-only zones and now hints with feedback. Each step traded how much software must change against how much control the host gets.*

```mermaid
timeline
    title Data placement for shared SSDs
    2014 : Multi-streamed SSD prototype (Samsung, HotStorage)
    2016 : NVMe Directives with Streams; NetApp "Tail at Store" fleet study
    2017 : FlashBlox hardware isolation (FAST); Open-Channel SSDs via LightNVM
    2020-2021 : NVMe Zoned Namespaces; ZNS paper at ATC
    2022 : SepBIT placement in Alibaba Cloud block storage (FAST)
    2022-2023 : Flexible Data Placement (TP4146), driven by Meta, Google and Samsung
    2025 : CacheLib on FDP (EuroSys); Linux 6.16 block write streams
    2026 : WARP and DOGI (FAST); FDP isolation study; OCP SSD spec v2.8
```

- **Streams (2014-2016).** Samsung's multi-streamed SSD let the host label writes with an expected lifetime; on Cassandra it raised worst-case update throughput by "nearly 56%" ([Kang et al., HotStorage '14](https://usenix.org/conference/hotstorage14/workshop-program/presentation/kang)). It became NVMe Streams (Directives, NVMe 1.3), but Samsung's own history calls it "Standardized. But, dropped due to lack of traction", and Linux removed its support ([Samsung, Sep 2026](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies)).
- **Physical isolation (2017).** Microsoft and Georgia Tech's FlashBlox gave each virtual SSD its own channels and dies, let their wear diverge over short periods and rebalanced it over long ones, cutting p99 latency by up to 3.1x against software-isolated virtual SSDs ([Huang et al., FAST '17](https://www.usenix.org/conference/fast17/technical-sessions/presentation/huang)).
- **Full host control (2017 on).** Open-Channel SSDs moved the whole FTL to the host. Samsung's history says growing NAND complexity made that a burden and it "was never standardized and was eventually dropped" ([Samsung](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies)).
- **Zones (2020-2021).** ZNS exposes append-only zones and makes the host do the cleaning by resetting zones. The ATC '21 paper reported about 2x write throughput and 2-4x lower p99.9 random-read latency for a zone-aware RocksDB, removing what it called the "block interface tax" of on-device mapping, spare space and GC ([Bjørling et al.](https://www.pdl.cmu.edu/PDL-FTP/Storage/USENIX_ATC_2021_ZNS_abs.shtml)). The catch is that software must write sequentially, which Samsung calls "a real hindrance" to adoption.
- **Placement in the cloud storage layer (2022).** Alibaba Cloud's log-structured block storage separates blocks by inferred invalidation time in software (SepBIT), with no device support at all ([Wang et al.](https://arxiv.org/pdf/2104.12425)).
- **FDP (2022-2023).** Google's "Smart FTL" and Meta's "Direct Placement Mode" were close enough that the companies standardized one design together; the result keeps the block interface, like Streams, and adds feedback so the host can see what the drive did ([Samsung](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies); [Samsung FDP blog](https://semiconductor.samsung.com/news-events/tech-blog/what-hyperscalers-need-to-know-about-flexible-data-placement-fdp/)).

## ***How It Works***
---
*The host groups data by expected lifetime and passes a tag down to the drive; the drive keeps each tag's writes in separate erase units. The hard parts are choosing the groups, carrying the tag through every layer, and living with what the device still shares.*

### The Placement Interfaces Compared

| Interface | Who maps and cleans | What the host must change | Isolation it can give |
|---|---|---|---|
| Plain block SSD | Drive | Nothing | None; drive mixes everything |
| Streams | Drive, guided by stream IDs | Tag writes | Separate erase blocks per stream (deprecated) |
| Open-Channel | Host | Host runs the FTL | Full, at the cost of owning NAND quirks |
| ZNS | Host resets zones; drive manages media | Write sequentially per zone; host GC | Per-zone; zones can map to separate dies |
| FDP | Drive, guided by placement handles | Tag writes; optionally read event logs | Separate reclaim units per handle; spare space still shared |
| FlashBlox-style partitioning | Drive, per partition | Choose a partition | Separate channels and dies |

ZNS is not free either: a PVLDB 2026 study found that finishing half-written zones forces dummy writes, and concurrent zone FINISH operations raised mean write latency 1.6x at concurrency 7, measured on emulators ([Bagashvili et al.](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)).

### Flexible Data Placement in Detail

The EuroSys '25 paper gives the vocabulary ([Allison et al.](https://arxiv.org/html/2503.11665v1); see also the [SNIA introduction](https://www.snia.org/sites/default/files/technical-work/whitepapers/IntroductiontoStorageDataPlacementwithFDP.pdf)):

- **Reclaim unit (RU):** a set of NAND blocks the drive fills and reclaims as a unit; its size is fixed by the manufacturer (about 6 GB on the paper's prototype).
- **Reclaim group (RG):** a set of reclaim units, for example a set of dies.
- **Reclaim unit handle (RUH):** a pointer the host names in a write to say "put this in the RU you're currently filling for this handle". The host never addresses RUs directly, so the drive keeps its mapping table and GC.
- **Initially isolated vs persistently isolated:** with initially isolated handles, data from different handles starts separate but GC may later mix it; persistently isolated handles keep it apart through GC too, which costs the controller more. CacheLib's authors found initially isolated handles enough for their workload.
- **Feedback:** the drive reports placement events in a log, so the host can check whether its grouping works ([Lan et al.](https://arxiv.org/html/2610.02676v1)).

```mermaid
flowchart LR
    A["Application<br/>cache engine, LSM, OSD"] -->|"lifetime class"| B["File system or raw block<br/>write stream / write hint"]
    B --> C["Linux block layer<br/>write streams (6.16+)"]
    C --> D["NVMe write command<br/>placement handle"]
    D --> E["SSD controller<br/>RUH to open RU"]
    E --> F["Reclaim units<br/>one per handle"]
    A -. "io_uring passthru (no FS)" .-> D
```

The dotted path is how early adopters used FDP before kernel support: NVMe commands sent straight from user space over [[io_uring]] passthrough ([[NVMe and User-Space Storage]]).

Devices offer few handles. The Samsung PM9D3a drives in the 2026 study expose 8, so a host must share handles and group by invalidation behavior rather than by tenant one-to-one ([Lan et al.](https://arxiv.org/html/2610.02676v1)).

### Case - Meta's CacheLib Flash Cache

CacheLib, Meta's caching library, has two flash engines ([Allison et al.](https://arxiv.org/html/2503.11665v1); [[Caching and Invalidation]]):

- **Small Object Cache (SOC):** set-associative buckets, so small objects cause frequent random overwrites.
- **Large Object Cache (LOC):** log-structured regions written sequentially and evicted whole.

Mixed, the LOC's clean sequential data ended up in the same erase blocks as SOC's churn, and DLWA rose from 1.3 at 50% utilization to 3.5 at 100%. Giving the two engines different placement handles kept LOC data in its own reclaim units, where it invalidates cleanly, so the drive's spare space serves only the SOC. Results reported:

| Metric | Without placement | With FDP |
|---|---|---|
| DLWA, 50% utilization | 1.3 | about 1.03 |
| DLWA, 100% utilization | 3.5 | about 1.03 |
| p99 read / write latency at 100% | baseline | 1.75x / 10x better |
| GC events per host byte | baseline | about 3.6x fewer |
| Two tenants, no host overprovisioning | baseline | 3.5x lower DLWA |

The gain fades when the SOC outgrows the drive's spare space: at a 64% SOC share DLWA rose to 2.5. The change kept CacheLib's API, was merged upstream and is deployed at scale ([Allison et al.](https://arxiv.org/html/2503.11665v1)).

### Case - Several Tenants on One Drive

The Penn State and Samsung study ran FIO, RocksDB and MySQL tenants on PM9D3a FDP drives ([Lan et al., arXiv Oct 2026](https://arxiv.org/html/2610.02676v1)):

- **Uneven sequential writers:** conventional WAF rose to about 3 while FDP stayed at about 1; average latency fell 70%, tail latency about 77%, IOPS rose 3.3x.
- **Handles shared 8 ways (64 jobs):** WAF 4.60 conventional vs 1.83 FDP, still 1.9x the IOPS.
- **All-random tenants:** the gap shrank to about 9% (3.95 vs 3.60), because random writers have no clean lifetimes to separate.
- **Near full:** past about 90% utilization the gap narrowed to 12-13% in RocksDB; with no free blocks, GC pressure dominates whatever placement does.
- **Databases:** multi-tenant RocksDB WAF 1.07-1.08 vs 1.40-1.48; two-tenant MySQL TPC-C 1.13 vs 1.58.

The FAST '26 WARP study, which built the first open FDP emulator, sums up the pattern: WAF stays near 1 when handle isolation matches object lifetimes, and degrades when data is misclassified, when handles interfere with each other, or when invalidations are adversarial ([Song et al.](https://www.usenix.org/conference/fast26/presentation/song)).

### Case - Log-Structured Cloud Block Storage

Cloud block stores often write each virtual disk as a log over shared storage, so they face the same problem one layer up, with the cloud provider's own GC instead of the drive's. SepBIT, deployed in Alibaba Cloud's log-structured block storage, sorts writes into six classes ([Wang et al.](https://arxiv.org/pdf/2104.12425)):

- User writes go to a short-lived class if the block they overwrite lived less than $\ell$ (the recent average lifespan of short-lived segments), otherwise to a long-lived class.
- Blocks rewritten by GC go to classes by age, with cut-offs at $4\ell$ and $16\ell$.

On 186 Alibaba volumes from January 2020, SepBIT cut overall WA by 28.5% (greedy) and 39.8% (cost-benefit) against no separation, and by 8.6-20.2% against eight earlier schemes. DOGI (FAST '26) adds lightweight learning to predict invalidation times and tunes group sizes online, reporting up to 23.2% lower WAF than the best baseline on a zoned-device prototype ([Kim et al.](https://www.usenix.org/conference/fast26/presentation/kim-jeeyun)). The same grouping logic feeds device handles when a drive has them.

### Carrying Hints Through a Distributed Stack

A lifetime hint is easy to set at the application and easy to lose on the way down. Ceph is the clearest example:

- **The proposal (Dec 2025).** A patch passed each CephFS inode's write-lifetime hint through the kernel client into OSD requests, so BlueStore could map it to FDP handles; the author reported WAF 1.01-1.09 on FDP drives against up to 1.91 conventional, on an 8 TB drive filled past 90% ([ceph-devel thread](https://ratatoskr.run/ceph-devel/2025/12/12451177/t)).
- **The objection.** A reviewer argued that per-file hints lose meaning once RADOS stripes files into ~4 MB objects, places them by CRUSH, replicates and rebalances them, and suggested deciding placement on the OSD instead. As of the thread's last message (Jan 21, 2026) it was unresolved.

Our reading, which generalizes the reviewer's point: every layer that re-packs data ([[Erasure Coding]] stripes, [[LSM Trees|LSM compaction]], [[Object Storage]] chunking, replication and rebalancing) changes lifetimes, so the layer that writes to the drive is usually the one that should choose the handle. CacheLib, RocksDB's TorFS plug-in and SepBIT all decide at the layer that owns the log.

### Placement and Scheduling Together

Placement and QoS solve different halves of the problem and need each other ([[Multi-Tenant Storage QoS]]):

- **Placement** lowers the cleaning work one tenant creates for others, so each IO costs closer to its face value (our reading).
- **Scheduling** decides whose IO goes next and charges writes more than reads, because GC makes writes expensive. Placement makes those cost models more stable, but shared spare space and dies still let a heavy random writer slow everyone, so a scheduler is still needed.
- **Physical partitioning** (FlashBlox) is the only one of the three that separates die time, at the cost of flexibility and per-partition wear management ([Huang et al.](https://www.usenix.org/conference/fast17/technical-sessions/presentation/huang)).

## ***Where It Is Now***
---
*As of December 2026: FDP is the placement interface with momentum, with kernel support at the block layer, a production deployment at Meta and an OCP spec section, but file-level support is unmerged and device behavior varies a lot. ZNS is standardized and studied but rarely deployed on NVMe.*

| Where | What | Status (Dec 2026) |
|---|---|---|
| **Linux block layer** | Block write streams mapped to FDP, per-IO streams from io_uring | In mainline since 6.16 (queued May 2025) ([Phoronix](https://www.phoronix.com/news/NVMe-FDP-Block-Linux-6.16); [patch v16](https://lists.infradead.org/pipermail/linux-nvme/2025-May/056053.html)) |
| **Linux files (XFS)** | VFS stream interface plus XFS support, moved from fcntl to ioctl after review | Discussed for LSF/MM/BPF in Feb 2026, naming disputed; an LMCache RFC on Dec 8, 2026 still describes it as not merged ([linux-fsdevel](https://ratatoskr.run/linux-fsdevel/2026/02/340727/t); [LMCache #7274](https://github.com/LMCache/LMCache/issues/7274)) |
| **CacheLib** | Separate handles for small and large object engines | Upstream, deployed at Meta ([EuroSys '25](https://arxiv.org/html/2503.11665v1)) |
| **KV cache tiers** | LMCache RFC to tag each KV object file with a write stream; prototype WAF about 1.34 to 1.04 on one device | RFC, waiting on the kernel interface ([LMCache #7274](https://github.com/LMCache/LMCache/issues/7274); [[KV Cache Serving as a Distributed Cache]]) |
| **Ceph** | Lifetime hints from CephFS to BlueStore FDP handles | Patch under debate since Dec 2025 ([ceph-devel](https://ratatoskr.run/ceph-devel/2025/12/12451177/t)) |
| **Hardware spec** | OCP Datacenter NVMe SSD Specification v2.8, Nov 17, 2026, by Meta, Microsoft, Google, HPE and Dell, has an FDP section with two single-reclaim-group configurations and a die placement configuration | Published ([OCP PDF](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)); the requirement text itself was not read for this note |
| **Research** | WARP open FDP emulator; DOGI learned placement; FDP benchmark study | FAST '26 and arXiv Oct 2026 ([WARP](https://www.usenix.org/conference/fast26/presentation/song); [DOGI](https://www.usenix.org/conference/fast26/presentation/kim-jeeyun); [Lan et al.](https://arxiv.org/html/2610.02676v1)) |
| **ZNS** | Standardized; SMR hard disks adopted the zoned model | Samsung, an FDP vendor, says ZNS has "low traction" on NVMe because of the host rewrite it needs; research continues on its hidden costs ([Samsung](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies); [PVLDB 2026](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)) |

## ***Trade-offs & Open Problems***
---
*Placement only helps as much as the host's guess about lifetimes, and it can't fix what tenants share below the reclaim unit. The open work is about better guesses, fewer layers that scramble them, and devices that behave the same way.*

- **Guessing lifetimes.** WAF stays near 1 only when groups match real invalidation times; misclassified data or adversarial invalidation patterns undo the gain ([WARP](https://www.usenix.org/conference/fast26/presentation/song)). Learned predictors (DOGI) help, but a wrong guess costs a copy later.
- **Few handles, many tenants.** With 8 handles per drive, a node with dozens of tenants must share them; grouping by lifetime rather than by owner keeps WA down but gives up per-tenant accounting ([Lan et al.](https://arxiv.org/html/2610.02676v1)).
- **Shared spare space.** FDP separates where data is written, not the pool of free blocks; heavy random writers still trigger GC that everyone waits on. Partitioning spare space or dies (FlashBlox) isolates more and wastes more.
- **Full drives.** Past about 90% utilization, placement's advantage shrinks to low double digits in percentage terms. The cheapest isolation is still free space, which is what operators are trying to buy back.
- **Hints lost in the stack.** File-level hints don't survive striping, replication and compaction intact (the Ceph debate). The owning layer must decide, and kernel file-level support is still unmerged.
- **Device variance.** WARP's authors found FDP results vary widely across drives, and the firmware policy that decides when to mix handles during GC is hidden ([Song et al.](https://www.usenix.org/conference/fast26/presentation/song)). Fleet operators need per-model characterization, like the per-model cost profiles in [[Multi-Tenant Storage QoS]].
- **ZNS vs FDP.** ZNS gives the host full control and removes on-device GC, at the price of rewriting software and handling zone-finish costs ([PVLDB 2026](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf)). FDP is an easy start but leaves GC in firmware. Samsung's own history suggests the search for one winner "might be a futile exercise".

## ***Resources***
---
*Start with the CacheLib paper for a production case, the 2026 FDP study for multi-tenant numbers, and SepBIT for the theory of grouping by invalidation time.*

**Papers**
- Allison et al. (Samsung), [Towards Efficient Flash Caches with Emerging NVMe Flexible Data Placement SSDs](https://arxiv.org/html/2503.11665v1), EuroSys '25.
- Lan, Kandemir et al. (Penn State, Samsung), [FDP: The Data Placement Promise of Modern NVMe SSDs](https://arxiv.org/html/2610.02676v1), arXiv, Oct 2026.
- Song et al. (Virginia Tech, Samsung, Western Digital), [Characterizing and Emulating FDP SSDs with WARP](https://www.usenix.org/conference/fast26/presentation/song), FAST '26.
- Kim et al., [DOGI: Data Placement with Oracle-Guided Insights for Log-Structured Systems](https://www.usenix.org/conference/fast26/presentation/kim-jeeyun), FAST '26.
- Wang et al. (CUHK, Alibaba), [Separating Data via Block Invalidation Time Inference (SepBIT)](https://www.usenix.org/conference/fast22/presentation/wang), FAST '22 ([extended version](https://arxiv.org/pdf/2104.12425)).
- Huang et al. (Georgia Tech, Microsoft), [FlashBlox](https://www.usenix.org/conference/fast17/technical-sessions/presentation/huang), FAST '17.
- Bjørling et al., [ZNS: Avoiding the Block Interface Tax for Flash-based SSDs](https://www.pdl.cmu.edu/PDL-FTP/Storage/USENIX_ATC_2021_ZNS_abs.shtml), USENIX ATC '21.
- Bagashvili et al., [Eliminating the Hidden Cost of Zone Management in ZNS SSDs](https://www.vldb.org/pvldb/vol20/p270-bagashvili.pdf), PVLDB 20(2), 2026.
- Hao et al. (UChicago, NetApp), [The Tail at Store](https://usenix.org/conference/fast16/technical-sessions/presentation/hao), FAST '16.
- Kang et al. (Samsung), [The Multi-streamed Solid-State Drive](https://usenix.org/conference/hotstorage14/workshop-program/presentation/kang), HotStorage '14.

**Specs and vendor material**
- [OCP Datacenter NVMe SSD Specification v2.8](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf), Nov 2026.
- [SNIA: Introduction to Storage Data Placement with FDP](https://www.snia.org/sites/default/files/technical-work/whitepapers/IntroductiontoStorageDataPlacementwithFDP.pdf).
- Samsung, [A Brief History of Data Placement Technologies](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies) and [What Hyperscalers Need to Know About FDP](https://semiconductor.samsung.com/news-events/tech-blog/what-hyperscalers-need-to-know-about-flexible-data-placement-fdp/) (vendor view, favors FDP).

**Kernel and project threads**
- [Block write streams with NVMe FDP, v16](https://lists.infradead.org/pipermail/linux-nvme/2025-May/056053.html) and [Phoronix on Linux 6.16](https://www.phoronix.com/news/NVMe-FDP-Block-Linux-6.16).
- [LSF/MM/BPF topic: FDP file I/O via write-streams](https://ratatoskr.run/linux-fsdevel/2026/02/340727/t), Feb 2026.
- [ceph: add support for multi-stream SSDs](https://ratatoskr.run/ceph-devel/2025/12/12451177/t), Dec 2025 to Jan 2026.
- [LMCache RFC #7274: filesystem write streams for FDP](https://github.com/LMCache/LMCache/issues/7274), Dec 2026.

## ***Related Notes***
---
*The device internals live in the Operating Systems notes; this note is about what sharing those devices does to distributed storage.*

- [[Flash and Log-Structured File Systems]] — FTLs, write amplification math, ZNS zones and the FDP vs ZNS table.
- [[NVMe and User-Space Storage]] — NVMe queues, I/O passthru and how Linux passes FDP hints.
- [[io_uring]] — The per-IO path for write streams and NVMe passthrough.
- [[Block Layer and IO Schedulers]] — Host-side scheduling that can't see device GC.
- [[Multi-Tenant Storage QoS]] — Cost models and schedulers; placement makes their IO costs steadier.
- [[Buffered vs Direct IO in Databases]] — Whether the database or the kernel's writeback decides when and how big writes reach the drive.
- [[Gray and Fail-Slow Failures]] — Drives that run slow without failing, often from internal GC.
- [[Tail Latency and Hedging]] — Where GC-induced stalls show up and how callers work around them.
- [[LSM Trees]] — Compaction's own write amplification on top of the drive's, and RocksDB placement plug-ins.
- [[Caching and Invalidation]] — Flash caches like CacheLib, a production FDP user.
- [[KV Cache Serving as a Distributed Cache]] — KV cache tiers on local flash, where the LMCache RFC applies.
- [[Cloud-Native Database Storage]] — Shared storage nodes that host many tenants' logs and pages.
- [[Object Storage]] — Chunking and rebalancing that scramble per-file lifetime hints.
- [[Erasure Coding]] — Stripes that mix data from many writers before it reaches a drive.
- [[End-to-End Data Integrity]] — The integrity side of the same drives: latent errors and scrub cost.
- [[Block-Layer Data Protection]] — Per-block PI metadata on the same drives, and how keeping file system checksums there cut Btrfs device writes by half.
- [[Resource Fairness]] — Fair sharing of the other resources tenants contend for.
- [[SSD Failure Modes and Telemetry]] — How the same drives fail, and the telemetry (including NAND-side bytes written for write amplification) that reports it.
