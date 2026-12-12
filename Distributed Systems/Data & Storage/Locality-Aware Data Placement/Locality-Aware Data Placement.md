---
tags:
  - distributed-systems
  - data-placement
  - geo-distribution
  - locality
  - data-migration
  - data-and-storage
status: complete
sources:
  - https://www.usenix.org/system/files/osdi18-annamalai.pdf
  - https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf
  - https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2013_2014/papers/pujol_sigcomm_2010.pdf
  - https://cse.buffalo.edu/~demirbas/publications/migration.pdf
  - https://tianyin.github.io/pub/taiji.pdf
  - https://blog.acolyer.org/2019/11/15/facebook-taiji/
  - https://www.cockroachlabs.com/blog/data-homing-in-cockroachdb/
  - https://docs.cockroachlabs.com/docs/stable/regional-tables.md
  - https://docs.cloud.google.com/spanner/docs/geo-partitioning
  - https://www.infoq.com/news/2024/07/spanner-geo-partitioning-preview
  - https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/
  - https://developers.cloudflare.com/durable-objects/reference/data-location/
  - https://developers.cloudflare.com/workers/configuration/placement/
  - https://arxiv.org/abs/2605.30156
  - https://developers.cloudflare.com/changelog/post/2026-06-19-apac-ne-apac-se-location-hints/
  - https://developers.cloudflare.com/changelog/post/2026-01-22-explicit-placement-hints/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Unit of Placement|The Unit of Placement]]
    - [[#Three Ways to Be Local|Three Ways to Be Local]]
    - [[#Placement Is a Three-Way Trade|Placement Is a Three-Way Trade]]
    - [[#Scoring a Home and Not Thrashing|Scoring a Home and Not Thrashing]]
    - [[#Worked Example: One User, Four Datacenters|Worked Example: One User, Four Datacenters]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Akkio's Architecture|Akkio's Architecture]]
    - [[#Choosing Where a µ-Shard Lives|Choosing Where a µ-Shard Lives]]
    - [[#Moving a µ-Shard|Moving a µ-Shard]]
    - [[#Migration Policies Compared|Migration Policies Compared]]
    - [[#Homing Inside the Database|Homing Inside the Database]]
    - [[#Moving the Reader Instead|Moving the Reader Instead]]
    - [[#Residency as a Hard Constraint|Residency as a Hard Constraint]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Locality-aware data placement puts each piece of data in the region that reads and writes it most, and moves it when that changes. It is the cheaper middle path between keeping every byte in one region (slow for everyone far away) and copying every byte to every region (expensive, and writes still pay wide-area consensus).*

- **The idea.** Instead of placing data by hash or by a fixed home, watch where accesses come from and place each small unit of data (a row, an object, a *µ-shard*) so that most accesses are local. Facebook's Akkio does this for over 100 PB across several hundred services, using application-defined µ-shards that average about **200 KB** ([Annamalai et al., OSDI 2018](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).
- **Why it pays.** Inside a datacenter a round trip is about 1 ms; across regions it is about 100 ms. Akkio reported up to **50% lower latency, 50% less cross-datacenter traffic and 40% less storage** than replicating more widely ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).
- **The core risk.** An object used from two places at once gets moved back and forth (*ping-pong*), and every move costs a wide-area copy and a pause. Every design here adds hysteresis: a minimum history before moving, a minimum gap between moves (Akkio's example policy allows one move per µ-shard every **6 hours**), or a margin a new home must beat.
- **Three answers to "where".** Move the data to the reader (Akkio, CockroachDB auto-rehoming), move the reader to the data (Facebook's Taiji, Cloudflare Smart Placement), or let the application pin data by key (CockroachDB `REGIONAL BY ROW`, Spanner geo-partitioning, TiDB placement policies).
- **Late 2026.** The database features are mainstream but mostly manual or update-triggered; Spanner geo-partitioning is still in Preview; Cloudflare Durable Objects still never move after creation; and a May 2026 benchmark paper argues that geo-distributed database evaluations rarely even model where data and clients sit ([Mraz et al.](https://arxiv.org/abs/2605.30156)).

## ***The Problem***
---
*Users are spread across the planet, but each piece of their data is mostly used from one place. Placing data by hash ignores that, and replicating everything everywhere pays for it many times over.*

A service running in ten datacenters has three naive options for a user's data, and each fails:

| Option | What happens | Why it fails |
|---|---|---|
| **One region** | Every access from elsewhere crosses an ocean | ~100 ms per round trip versus ~1 ms locally ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)) |
| **Hash across regions** | Data lands wherever its key hashes | In Volley's Live Mesh trace, 79.3% of messages crossed datacenters under hash placement ([Agarwal et al., NSDI 2010](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)) |
| **Replicate everywhere** | Every region has a copy | At about two cents per GB-month, 100 PB costs about $2M a month per copy; Akkio calls full replication to all ten of its datacenters hard to justify, and writes still need [[Wide-Area Consensus]] |

The data that suffers most is data that is both large and write-heavy. Akkio counted about 100 PB of Facebook data with a read-to-write ratio below 5, and its ViewState service has a ratio of 1, so caching reads near users doesn't help ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).

Locality is real but not total, which is what makes the problem hard:

- **Most data has a home.** In Volley's trace, one shared object was accessed from five devices and eight IP addresses, but 96% of its accesses came from one device ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)).
- **Many users span regions.** Akkio found 46% of users had data accessed from one region, 42% from two, 10% from three and 2% from four.
- **Traffic itself moves.** During busy periods Facebook shifts load between regions, and up to 50% of a region's requests can be served by remote datacenters ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).
- **Homes drift.** In Volley's data, 10% of objects were already in a different datacenter from the original placement immediately, 16% after one week, 26% after one month and 51% after three months ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)).

## ***Foundations***
---
*Three ideas carry the whole topic: what unit you place, which of three locality strategies you use, and how you pick a home without flip-flopping. Everything else is mechanism.*

### The Unit of Placement

*Smaller units follow their readers more precisely but cost more metadata to track. Akkio's insight was that the shard is the wrong unit for locality.*

Classic [[Partitioning]] produces shards of a few GB, sized for balancing load and recovery. Akkio measured Facebook's shards at about 1 to 10 GB (2 GB on average), while a user's working set is often under 1 MB. A shard holds thousands of users from all over the world, so it has no single best region, and moving it is about ten times costlier than moving the data that actually matters ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).

Akkio's answer is the **µ-shard**: an application-defined group of related data with access locality, "a few hundred bytes to a few megabytes", that always lives inside exactly one shard and never spans two. A typical µ-shard is one user's data for one service.

| Unit | Typical size | Who defines it | Example |
|---|---|---|---|
| Table or database | GB to TB | Operator | CockroachDB `REGIONAL BY TABLE` |
| Shard / range | 1 to 10 GB | System | [[Auto-Sharding]], Spanner splits |
| Row | Bytes to KB | Application via a column | CockroachDB `REGIONAL BY ROW`, Spanner placement key |
| µ-shard | ~200 KB average | Application via an ID | Akkio |
| Object / actor | Whatever it holds | Application via a name | Cloudflare Durable Objects, [[Virtual Actors]] |

### Three Ways to Be Local

*You can bring the data to the reader, bring the reader to the data, or copy the data. Real systems mix all three.*

```mermaid
flowchart TD
    Q{Who accesses this data?} -->|Mostly one region| H{Is the home stable?}
    Q -->|Everywhere, read-mostly| R[Replicate widely<br/>global tables, caches]
    Q -->|Everywhere, write-heavy| X[No good home:<br/>pick a central region<br/>or use CRDTs]
    H -->|Yes, known ahead| P[Pin by key<br/>REGIONAL BY ROW, geo-partitioning]
    H -->|Drifts over time| M[Move data to reader<br/>Akkio, auto-rehoming]
    H -->|Data is single-homed| C[Move compute to data<br/>Taiji, Smart Placement]
```

- **Move the data.** Track accesses, migrate the unit to the busiest region. Precise, but every move costs a copy and a write pause.
- **Move the reader.** Route requests (or run the code) where the data already is. Facebook's Taiji routes users to datacenters by social-graph bucket so friends hit the same backend data ([Chou et al., SOSP 2019](https://tianyin.github.io/pub/taiji.pdf)); Cloudflare Smart Placement runs a Worker near its backend when that is "significantly faster" ([Cloudflare docs](https://developers.cloudflare.com/workers/configuration/placement/)).
- **Copy the data.** Keep read replicas in many regions so reads are local; writes still go to the leader. This is the [[Replication]] and follower-read path, and it is what `GLOBAL` tables do. It works for read-mostly data, not for Akkio's write-heavy workloads.

### Placement Is a Three-Way Trade

*Latency, wide-area bandwidth and datacenter capacity pull in different directions. Optimizing one alone gives a bad answer for the others.*

Volley framed placement as balancing user latency, WAN bandwidth cost and capacity skew across datacenters ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)). Its Live Mesh comparison shows why all three matter:

| Strategy | Cross-datacenter messages | Capacity | Latency |
|---|---|---|---|
| oneDC (everything in one place) | 0.0% | Very skewed | Bad for far users |
| hash | 79.3% | Balanced | Bad |
| commonIP (place near the most common client IP) | 20.6% | Skewed | Good |
| Volley | 11.1% | Over 2× less skew than commonIP | 75th percentile over 30% better than commonIP |

Capacity is not a side constraint. Akkio's ViewState storage saving stopped at 40% because CPU in the popular datacenters became the bottleneck ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)). Placing everything where users are concentrates load where users are concentrated.

### Scoring a Home and Not Thrashing

*A placement policy turns an access history into a score per candidate home, then moves only when the winner is clearly and durably better. The "clearly and durably" part is what prevents ping-pong.*

Akkio places a µ-shard on a *replica set collection* (a group of replicas across a few datacenters) and scores each candidate collection $C$ by summing recent access counts from the datacenters that hold its replicas:

$$\text{score}(C) = \sum_{d \in \text{DCs}(C)} \; \sum_{t \,\in\, \text{last } X \text{ days}} w(t)\, a_{d,t}$$

*In plain English:* add up how often the µ-shard was accessed from each datacenter that would hold a replica, counting recent days more than old ones. Here $a_{d,t}$ is the access count from datacenter $d$ in time window $t$ and $w(t)$ grows with recency. The paper says recent accesses are weighted more over a configurable $X$ days but gives no formula for $w$ ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).

The decision then picks the best-scoring collection, skipping datacenters with "exceptionally high disk usage or exceptionally high computing loads", and breaks ties by resource usage, then randomly. Ping-pong is held back by rules around the score:

$$\text{move } u \text{ to } C^* \iff C^* \neq C_{\text{now}} \;\wedge\; \text{now} - t_{\text{last}}(u) \geq T_{\min}$$

*In plain English:* move the µ-shard only if a different collection wins and enough time has passed since its last move. Akkio's example policy sets $T_{\min}$ to 6 hours, records each µ-shard's last-migration time, and only re-evaluates when a remote access is noticed.

A second common guard is a margin: require $\text{score}(C^*) \geq (1+h)\,\text{score}(C_{\text{now}})$ for some $h > 0$. This is the same hysteresis idea as the $\varepsilon$ band in Charapko, Ailijiang and Demirbas's EMA policy ([Charapko et al.](https://cse.buffalo.edu/~demirbas/publications/migration.pdf)); the $(1+h)$ form is this note's illustration, not Akkio's rule.

### Worked Example: One User, Four Datacenters

*A small scenario shows why the time gap and the margin both matter. The numbers are illustrative.*

Datacenters: Virginia (VA), Oregon (OR), Ireland (IE), Sweden (SE). Two collections, shaped like ViewState's "two replicas local, one nearby": $C_1 = \{VA, VA, OR\}$ and $C_2 = \{IE, IE, SE\}$. Alice's ViewState µ-shard lives in $C_1$.

| Phase | Weighted accesses (VA, OR, IE, SE) | score($C_1$) | score($C_2$) | Decision |
|---|---|---|---|---|
| Normal week | 900, 50, 120, 0 | 950 | 120 | Stay in $C_1$ |
| Day 3 of a trip to Dublin | 500, 30, 450, 0 | 530 | 450 | Stay: $C_2$ does not win |
| Day 6 of the trip | 250, 20, 800, 10 | 270 | 810 | Move to $C_2$ at 09:00 |
| Back home, 10:30 same day, a burst from VA | 400, 20, 780, 10 | 420 | 790 | Stay: $C_1$ does not win, and 6 h has not passed anyway |
| Two days after return | 820, 30, 300, 0 | 850 | 300 | Move back to $C_1$ |

Without the 6-hour gap, a user on a VPN that exits alternately in Virginia and Ireland could flip the winner several times a day; each flip is a wide-area copy plus a write pause. With a gap and recency weighting, Alice costs two moves for a week-long trip.

## ***How We Got Here***
---
*Placement started as an offline optimization over logs, became an online service at Facebook, and then moved into databases as a per-row setting. Along the way a parallel line learned to move requests instead of data.*

```mermaid
timeline
    title Locality-aware placement
    2010 : Volley, NSDI (Microsoft, offline placement from logs)
         : SPAR, SIGCOMM (social partitioning and replication)
    2014 : Akkio enters production at Facebook
    2017 : WPaxos, per-object leaders that migrate
    2018 : Akkio paper, OSDI
         : Charapko, Ailijiang, Demirbas compare migration policies
    2019 : Taiji, SOSP (route users to their data)
    2021 : CockroachDB 21.1 REGIONAL BY ROW, 21.2 auto-rehoming (experimental)
    2024 : Spanner geo-partitioning in Preview (July)
    2026 : Cloudflare Workers placement hints
         : Gaia benchmark asks for locality settings (May)
```

- **Volley (NSDI 2010).** Microsoft Research's system, which called itself "the first research system to address placement of user data and other dynamic application data" across datacenters. It ran offline over request logs: place each object at the weighted spherical mean of its clients' locations, pull it toward the objects it talks to, then collapse to the nearest datacenter with room. Processing a month of logs took about 14 hours and over 400 machine-hours, and the output was migration *proposals* for the application to carry out ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)).
- **SPAR (SIGCOMM 2010).** Telefonica Research's social partitioning and replication middleware went the other way: it replicates so that every user's direct neighbors' data is on the same server, guaranteeing one-hop locality inside a cluster. It cut replication overhead versus random partitioning by between 12% and 315% depending on graph and cluster size, and with Cassandra reduced network traffic by a factor of 8 ([Pujol et al.](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2013_2014/papers/pujol_sigcomm_2010.pdf)). It is about servers rather than regions, but it set up the idea that graph structure, not keys, should drive placement.
- **Akkio (production 2014, OSDI 2018).** Facebook built a live service that tracks accesses per µ-shard per datacenter and migrates continuously, on top of ZippyDB, Cassandra and three internal databases. By publication it served several hundred services and tens of millions of accesses per second ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).
- **Policy studies (around 2018).** Charapko, Ailijiang and Demirbas, who also built WPaxos, simulated migration policies over 15 AWS-like regions and found that up to about 70% latency improvement was available in medium-locality workloads, and that naive policies jitter on shared objects ([Charapko et al.](https://cse.buffalo.edu/~demirbas/publications/migration.pdf)). Their WPaxos protocol moves *leadership* per object the same way, covered in [[Wide-Area Consensus#Many Leaders: Per-Object Stealing (WPaxos)|Wide-Area Consensus]].
- **Taiji (SOSP 2019).** Facebook's edge-to-datacenter router showed the inverse approach: steer users who share data to the same datacenter. Connection-aware routing raised connection locality from 55% to 75% and cut backend query load by 17% ([Chou et al.](https://tianyin.github.io/pub/taiji.pdf); [Adrian Colyer](https://blog.acolyer.org/2019/11/15/facebook-taiji/)).
- **Databases adopt row homes (2021 onward).** CockroachDB added `REGIONAL BY ROW` in 21.1 and experimental auto-rehoming in 21.2 ([Cockroach Labs blog, May 2023](https://www.cockroachlabs.com/blog/data-homing-in-cockroachdb/)); Spanner announced geo-partitioning in Preview in mid-2024 ([InfoQ, July 2024](https://www.infoq.com/news/2024/07/spanner-geo-partitioning-preview)).

## ***How It Works***
---
*Akkio is the reference design for moving data, so it gets the most detail. Then come the policy families, the database-native versions, the move-the-reader alternative and residency rules.*

### Akkio's Architecture

*A thin client library asks "where is this µ-shard?" on every access and reports where the access came from; three back-end services answer, count and move.*

```mermaid
flowchart LR
    App[Application] --> CL[Akkio client library<br/>inside datastore client]
    CL -->|getLocation| ALS[Akkio Location Service<br/>µ-shard → replica set collection]
    CL -->|async access notice| ACS[Access Counter Service<br/>counts per µ-shard per DC]
    CL -->|remote access notice| DPS[Data Placement Service<br/>decides and migrates]
    DPS --> ACS
    DPS --> ALS
    DPS --> DS[(ZippyDB / Cassandra / ...)]
    CL --> DS
```

- **Client library.** Embedded in the datastore's own client library. On each access it calls `getLocation(µ-shard-id)` and sends asynchronous access and placement notifications.
- **Location Service (ALS).** Maps each µ-shard to a *location handle*, a replica set collection ID. It keeps an eventually consistent replica in each datacenter plus an in-memory cache with a 98% hit rate. For AccessState alone the location database was about 200 GB before replication.
- **Access Counter Service (ACS).** Time-windowed counters per µ-shard per datacenter, in a dedicated ZippyDB instance with 3× replication. Counters can be shared between services with similar access patterns; the extra network bandwidth is about 0.001%.
- **Data Placement Service (DPS).** One instance per datastore type. It creates µ-shards, evaluates placement and runs migrations, with per-µ-shard locks so two migrations never overlap.

All figures from [Annamalai et al.](https://www.usenix.org/system/files/osdi18-annamalai.pdf).

### Choosing Where a µ-Shard Lives

*New µ-shards start local; existing ones are reconsidered only when a remote access is seen, and moved only within the policy's limits.*

- **Creation.** A new µ-shard goes to a collection with its primary in the local datacenter and secondaries in lightly loaded datacenters.
- **Trigger.** The client library tells DPS when an access was served remotely. That notification, not a periodic scan, starts an evaluation, so data that is already well placed costs nothing.
- **Decision.** Score candidate collections as in [[#Scoring a Home and Not Thrashing|Scoring a Home]], excluding overloaded datacenters.
- **Limits.** One move per µ-shard per 6 hours in the example policy; some services also wait hundreds of milliseconds after the first suboptimal access before moving, so a single stray request does not trigger a migration.
- **Replication shapes differ by service.** ViewState keeps two replicas local and one nearby with the primary local; AccessState keeps three replicas in three datacenters; Instagram Direct keeps a local primary and secondary plus two remote replicas ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).

### Moving a µ-Shard

*Akkio has two migration protocols because datastores offer different hooks: one blocks writes briefly using access control lists, the other never blocks using double writes and timestamps.*

**ZippyDB (ACLs and transactions).** Writes pause for the duration; the client library retries them.

```mermaid
sequenceDiagram
    participant DPS as Data Placement Service
    participant Src as Source collection (VA)
    participant Dst as Destination collection (IE)
    participant ALS as Location Service
    DPS->>DPS: take per-µ-shard lock
    DPS->>Src: set ACL read-only
    DPS->>Src: read µ-shard
    DPS->>Dst: write µ-shard
    DPS->>Dst: set ACL read-only
    DPS->>ALS: location := IE collection
    DPS->>Src: delete µ-shard
    DPS->>Dst: set ACL read-write
    DPS->>DPS: release lock
    Note over Src,Dst: clients writing during the move get rejected and retry
```

**Cassandra (timestamps and double writes).** Take the lock, double-write to source and destination, copy the existing data, switch reads, switch writes, remove the source, release the lock. Writes never block, but each location switch waits out the location cache's TTL, and the destination is written first to avoid a race.

**Recovery.** Each migration carries a monotonically increasing sequence number from ZooKeeper, so an interrupted migration can be resumed or rolled forward safely ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)). The pattern is the same copy, cut over and fence sequence as in [[Partitioning]] and [[Leases and Fencing]], at a much smaller grain.

**Scale.** ViewState ran about 20,000 migrations per second, Instagram Direct about 3,000 and AccessState about 1,000.

### Migration Policies Compared

*How quickly a policy reacts decides whether it follows real moves or chases noise. Charapko, Ailijiang and Demirbas simulated four families.*

Their model gives each object one owning region (like a Spanner Paxos leader or a CockroachDB leaseholder), counts a migration as one inter-region round trip, and makes requests that arrive mid-migration wait for it to finish ([Charapko et al.](https://cse.buffalo.edu/~demirbas/publications/migration.pdf)).

| Policy | Rule | Ping-pong behavior | Where it did well |
|---|---|---|---|
| **n-consecutive** | Move after $n$ requests in a row from one region ($n$ = 2, 3, 5, 10 tested) | Jitters when neighboring regions share an object; many unnecessary moves under drift | Adapts fastest |
| **Majority access** | Over a window $\Delta t$, move to the region with most requests, after at least $n$ requests | Minimum history stops single-request moves | Tied best in medium locality and drift |
| **EMA** | Exponential moving average of region IDs; move when within $\varepsilon$ of an ID | $\varepsilon$ acts as hysteresis, but IDs must encode geography | Good on 5 regions; worst when 3 regions share an object (overshoots) |
| **Center of gravity** | Pick the region minimizing access-weighted latency to all requesters | Conservative early; the continuous variant moves eagerly at first | Best overall, and with no locality moves objects to a central region |

Two results stand out. First, the gains: up to about 70% lower latency for medium-locality workloads and nearly 95% where locality is strongly single-region. Second, the load trap: an unbalanced center-of-gravity policy could cut latency several-fold but overloaded one region; a balanced variant that falls back to the nearest non-overloaded region still improved latency about 25% over static placement.

### Homing Inside the Database

*Distributed SQL databases expose placement as schema: a per-row or per-partition region, chosen by the application, with an optional automatic rule.*

- **CockroachDB `REGIONAL BY ROW`.** Each row has a hidden `crdb_region` column that decides its home region; by default an insert takes the gateway's region. Reads use *locality-optimized search*: look in the local region first and only then in all remote regions ([Cockroach Labs blog, May 2023](https://www.cockroachlabs.com/blog/data-homing-in-cockroachdb/)). The consequences for unique indexes are in [[Secondary Indexes]].
- **Auto-rehoming.** An `ON UPDATE` expression on `crdb_region` sets the row's home to "the gateway region of any UPDATE or UPSERT statements" that write it ([CockroachDB docs, stable](https://docs.cockroachlabs.com/docs/stable/regional-tables.md)). It has no time gap or margin. Cockroach Labs' own post warns that if "the row is being updated from multiple different regions, it will be thrashed around", and that under high cross-region contention auto-rehoming "will have little value", while with no contention it "vastly improved performance" ([blog](https://www.cockroachlabs.com/blog/data-homing-in-cockroachdb/)).
- **Spanner geo-partitioning.** A table with a placement key column; each row's key names a *placement* backed by an instance partition with its own regions and node count, or `default`. Moving rows means updating their placement keys with partitioned DML, at roughly **10 placement rows per second per node** in the destination partition. In Preview, an `INSERT` or `DELETE` on a placement table must be the only statement in its transaction ([Spanner docs](https://docs.cloud.google.com/spanner/docs/geo-partitioning)). Placement here is a deliberate decision, not a reaction to traffic.
- **TiDB placement policies.** `PRIMARY_REGION` places Raft leaders and `REGIONS` places followers; a policy attaches to a table or to individual partitions, so a table partitioned by region can put each partition's leaders in that region ([TiDB docs](https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/)).

These features move the *home* of a row, which in a consensus-replicated database means its leaseholder or leader. The protocol view of the same idea, including leader stealing and handoff, is in [[Wide-Area Consensus]]; how routing tables learn the new home is in [[Cluster Metadata and Routing]].

### Moving the Reader Instead

*When data is big, shared or single-homed, it is cheaper to send the request or the code to it.*

- **Taiji.** A weekly offline job builds a tree of user buckets (each leaf holds 0.01% of users) from the social graph; an online step assigns whole subtrees to datacenters, splitting as few as possible so assignments stay stable. A solver recomputes edge traffic fractions every 5 minutes, and safety guards cap how fast load can shift ([Chou et al.](https://tianyin.github.io/pub/taiji.pdf); [Adrian Colyer](https://blog.acolyer.org/2019/11/15/facebook-taiji/)). Facebook reported the infrastructure footprint shrank by more than one datacenter.
- **Cloudflare Durable Objects.** An object is created near the region of its first `get()` and does "not currently change locations after they are created"; a `locationHint` on the first `get()` is "a best effort and not a guarantee" ([Cloudflare docs](https://developers.cloudflare.com/durable-objects/reference/data-location/)). Placement is chosen once, then requests travel to the object. The single-activation side is covered in [[Virtual Actors]].
- **Cloudflare Smart Placement and placement hints.** Smart Placement measures a Worker's request duration in candidate locations and forwards requests to a location that is "significantly faster", which usually means near a database it calls several times. It only considers locations where the Worker has already run, and keeps 1% of requests unplaced as a baseline. Explicit hints (`region = "aws:us-east-1"` and similar) serve a known, single-homed backend ([Cloudflare docs](https://developers.cloudflare.com/workers/configuration/placement/)).

### Residency as a Hard Constraint

*Law and contracts can forbid the placement that latency prefers, so placement systems treat residency as a constraint, not a score.*

- Volley accepted optional placement constraints such as legal or replica-separation rules as inputs to its optimizer ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)).
- Spanner states that it "provides data residency commitments at the placement level" ([Spanner docs](https://docs.cloud.google.com/spanner/docs/geo-partitioning)).
- Cloudflare's `eu`, `us` and `fedramp` jurisdictions restrict where an object runs and stores data, though not who can reach it, and the object's ID is still logged outside the jurisdiction ([Cloudflare docs](https://developers.cloudflare.com/durable-objects/reference/data-location/)).
- CockroachDB's super regions keep all replicas of a row inside a set of regions (see [[Wide-Area Consensus#In Production|Wide-Area Consensus]]).

An automatic mover must check residency before every migration: following a user abroad can be illegal for their data.

## ***Where It Is Now***
---
*As of late November 2026, row and object homing is a standard database and edge-platform feature, but automatic movement is either update-triggered without hysteresis or still absent. The well-tuned movers remain inside large companies.*

- **Spanner.** Geo-partitioning is still documented as Preview, requires the Enterprise Plus edition, and allows up to 20 instance partitions per instance and 100 million placement rows per node ([Spanner docs, read Nov 2026](https://docs.cloud.google.com/spanner/docs/geo-partitioning)). More than two years after the 2024 announcement it has not reached general availability.
- **CockroachDB.** The stable docs describe auto-rehoming on UPDATE and UPSERT without a preview label, and note that secondary regions are not compatible with databases containing `REGIONAL BY ROW` tables ([docs, read Nov 2026](https://docs.cockroachlabs.com/docs/stable/regional-tables.md)). The policy is still "last writer's region", so the thrashing caveat stands.
- **Cloudflare.** Durable Objects still do not relocate; the docs list dynamic relocation as planned. Location hints gained narrower `apac-ne` and `apac-se` regions in June 2026 ([changelog](https://developers.cloudflare.com/changelog/post/2026-06-19-apac-ne-apac-se-location-hints/)), and Workers gained explicit placement hints for single-homed backends in January 2026 ([changelog](https://developers.cloudflare.com/changelog/post/2026-01-22-explicit-placement-hints/)), with the placement page last updated in October 2026 ([Durable Objects docs](https://developers.cloudflare.com/durable-objects/reference/data-location/); [Workers placement](https://developers.cloudflare.com/workers/configuration/placement/)). The two changelog dates are taken from the entries' addresses; the entries themselves were not opened.
- **Evaluation.** Mraz, Psarakis, Christodoulou, Carbone and Katsifodimos (arXiv, May 2026) argue existing geo-distributed OLTP benchmarks "lack explicit settings for data and client locality" and propose Gaia, which varies the share of geo-distributed transactions. They report that network costs dominate cloud deployment expenses ([arXiv 2605.30156](https://arxiv.org/abs/2605.30156)); see [[Evaluating Geo-Distributed Databases]]. Without such workloads, a placement policy's effect is hard to compare across systems.
- **What is missing in the open.** No open-source datastore ships an Akkio-style mover with per-unit access counters, recency weighting and anti-oscillation limits. The open auto-sharders of 2026 (Dicer, Uber's Shard Manager) balance load within a cluster; see [[Auto-Sharding#Where It Is Now|Auto-Sharding]].

## ***Trade-offs & Open Problems***
---
*Every lever here trades precision against overhead or stability. The hardest unsolved part is data with no single home.*

- **Granularity versus metadata.** Smaller units follow users better but need a location entry and counters each. Akkio's AccessState needed about 200 GB of location data and about 400 GB of counters before replication ([Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf)).
- **Ping-pong for shared data.** An object used equally from two regions has no right home. Time gaps and margins stop the flapping but leave one side slow; the alternatives are a central region (what center-of-gravity converges to), wider replication, or mergeable state such as [[CRDTs]].
- **Reaction speed.** React fast and you chase VPN hops and noise; react slow and data stays remote after a real move. Volley's placements went stale measurably within two weeks ([Volley](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf)), while Akkio's 6-hour gap accepts a few hours of remote access to stay stable. This is the same damping problem as in [[Reconciliation and Control Loops]].
- **Capacity coupling.** Following users concentrates storage and CPU where users are. Akkio's ViewState saving was capped by CPU, and its authors note capacity planning becomes harder because locality adds a dimension.
- **Migration cost on the request path.** ZippyDB-style moves block writes; Cassandra-style moves wait out cache TTLs. At 20,000 migrations per second, those windows add up to a tail-latency source (see [[Tail Latency and Hedging]]).
- **Transactions across units.** Akkio offers no transactions across µ-shards unless the client builds them. Databases that home rows keep transactions, but a transaction that touches rows homed in two regions pays [[Distributed Transactions]] across the WAN.
- **Interaction with failover.** If a region fails, its µ-shards or rows must fail over elsewhere, and the placement policy must not immediately move them back into a recovering region. How movers coordinate with [[Zonal Isolation and Cell-Based Architecture]] and traffic shifts is rarely described publicly.
- **Residency versus latency.** A mover that follows users can break residency rules; residency must be a hard filter, checked per move.
- **Data or compute?** Moving compute (Taiji, Smart Placement) avoids migrations entirely but only works when data has one home or is grouped by social structure. Combining the two, deciding per request whether to ship data or code, is open.

## ***Resources***
---
*Akkio is the one paper to read; Volley and the Buffalo policy study explain the optimization and the ping-pong problem; the database docs show what is shipping.*

**Papers**
- [Sharding the Shards: Managing Datastore Locality at Scale with Akkio](https://www.usenix.org/system/files/osdi18-annamalai.pdf): Annamalai et al., OSDI 2018.
- [Volley: Automated Data Placement for Geo-Distributed Cloud Services](https://usenix.org/legacy/event/nsdi10/tech/full_papers/agarwal.pdf): Agarwal et al., NSDI 2010.
- [The Little Engine(s) That Could: Scaling Online Social Networks](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R212_2013_2014/papers/pujol_sigcomm_2010.pdf): Pujol et al., SIGCOMM 2010 (SPAR).
- [Adapting to Access Locality via Live Data Migration in Globally Distributed Datastores](https://cse.buffalo.edu/~demirbas/publications/migration.pdf): Charapko, Ailijiang, Demirbas.
- [Taiji: Managing Global User Traffic for Large-Scale Internet Services at the Edge](https://tianyin.github.io/pub/taiji.pdf): Chou et al., SOSP 2019; summary by [Adrian Colyer](https://blog.acolyer.org/2019/11/15/facebook-taiji/).
- [The Missing Dimensions in Geo-Distributed Database Evaluation](https://arxiv.org/abs/2605.30156): Mraz et al., arXiv, May 2026.

**Engineering posts and docs**
- [REGIONAL BY ROW: Let the database home the data](https://www.cockroachlabs.com/blog/data-homing-in-cockroachdb/): Cockroach Labs, May 2023.
- [CockroachDB regional tables](https://docs.cockroachlabs.com/docs/stable/regional-tables.md).
- [Spanner geo-partitioning overview](https://docs.cloud.google.com/spanner/docs/geo-partitioning); [InfoQ on the Preview](https://www.infoq.com/news/2024/07/spanner-geo-partitioning-preview), July 2024.
- [TiDB Placement Rules in SQL](https://docs.pingcap.com/tidb/dev/placement-rules-in-sql/).
- [Durable Objects data location](https://developers.cloudflare.com/durable-objects/reference/data-location/); [Workers placement](https://developers.cloudflare.com/workers/configuration/placement/).

## Related Notes

- [[Auto-Sharding]] — Load-driven shard placement within a cluster; Akkio is its locality-driven cousin.
- [[Partitioning]] — How keys become shards, and the copy, cut over, fence sequence every move uses.
- [[Wide-Area Consensus]] — Leader placement, WPaxos object stealing and survival goals, the protocol side of homing.
- [[Replication]] — Replica sets, follower reads and global tables, the copy-it-everywhere alternative.
- [[Cluster Metadata and Routing]] — How clients learn a unit's new home.
- [[Distributed SQL]] — Databases that expose row homes as schema.
- [[Secondary Indexes]] — Why per-row homes complicate unique constraints.
- [[Leases and Fencing]] — Keeping a moved unit from being written in two places.
- [[Virtual Actors]] — Durable Objects, Orleans and Dapr: placement plus single activation.
- [[Heterogeneous Quorum Systems]] — When each site chooses its own quorums.
- [[Zonal Isolation and Cell-Based Architecture]] — Failover and traffic shifts that placement must cooperate with.
- [[Reconciliation and Control Loops]] — Damping and hysteresis in control loops.
- [[CRDTs]] — Mergeable state for data with no single home.
- [[Distributed Transactions]] — The cost when one transaction touches two homes.
- [[Tail Latency and Hedging]] — Migration pauses as a tail-latency source.
- [[Hot Keys and Cache Stampedes]] — Data so popular that no single home works.
- [[KV Cache Serving as a Distributed Cache]] — Routing LLM requests to the GPU that holds their prefix, traded against load.
- [[Evaluating Geo-Distributed Databases]] — How the share of local, foreign and multi-home transactions changes benchmark results and cost.
