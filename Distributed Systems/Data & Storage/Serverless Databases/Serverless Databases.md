---
tags:
  - distributed-systems
  - cloud-databases
  - serverless
  - autoscaling
  - multi-tenancy
status: complete
sources:
  - https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf
  - https://brooker.co.za/blog/2024/07/29/aurora-serverless/
  - https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html
  - https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-aurora-serverless-v2-scaling-zero-capacity
  - https://www.vldb.org/pvldb/vol15/p1279-poppe.pdf
  - https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview?view=azuresql
  - https://techcommunity.microsoft.com/t5/azure-sql-blog/reduce-costs-by-lowering-the-auto-pause-delay-for-serverless/ba-p/4244978
  - https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf
  - https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/
  - https://www.cockroachlabs.com/blog/academic-paper-cockroachdb-cloud-affordable-resilient-scalable/
  - https://neon.com/docs/introduction/scale-to-zero
  - https://neon.com/docs/introduction/compute-lifecycle
  - https://neon.com/docs/introduction/autoscaling-architecture
  - https://neon.com/blog/autoscaling-lakebase-postgres
  - https://neon.com/docs/introduction/branching
  - https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era
  - https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems
  - https://www.databricks.com/blog/how-agentic-software-development-will-change-databases
  - https://databricks.com/blog/databricks-lakebase-generally-available
  - https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html
  - https://aws.amazon.com/about-aws/whats-new/2018/11/announcing-amazon-dynamodb-on-demand
  - https://users.cs.utah.edu/~lifeifei/papers/polardbserverless-sigmod21.pdf
  - https://supabase.com/blog/supabase-is-acquiring-turso
  - https://mongodb.com/docs/atlas/flex-migration/
  - https://docs.fauna.com/fauna/current/eol-faq
  - https://www.cs.cmu.edu/~pavlo/blog/2026/01/2025-databases-retrospective.html
  - https://docs.snowflake.com/en/release-notes/2026/other/2026-02-24-snowflake-postgres-ga
created: 2026-11-28
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What "Serverless" Promises|What "Serverless" Promises]]
    - [[#Why the Compute/Storage Split Comes First|Why the Compute/Storage Split Comes First]]
    - [[#Statistical Multiplexing and the Cost Break-Even|Statistical Multiplexing and the Cost Break-Even]]
    - [[#The Three Levers: Up, Out and to Zero|The Three Levers: Up, Out and to Zero]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
    - [[#Scaling in Place: Aurora Serverless v2|Scaling in Place: Aurora Serverless v2]]
    - [[#Scaling in Place: Neon and Lakebase|Scaling in Place: Neon and Lakebase]]
    - [[#Scaling Out: CockroachDB's Virtual Clusters|Scaling Out: CockroachDB's Virtual Clusters]]
    - [[#Scale to Zero and the Cold Start|Scale to Zero and the Cold Start]]
    - [[#Predicting When to Wake: Moneyball|Predicting When to Wake: Moneyball]]
    - [[#Keeping Tenants Apart|Keeping Tenants Apart]]
    - [[#Branching: Databases as Cheap as Files|Branching: Databases as Cheap as Files]]
    - [[#Billing Units|Billing Units]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A serverless database hides the server: you don't pick an instance size, capacity follows load second by second, you pay for what you use, and many products drop to zero cost when idle. It is built on the compute/storage split from [[Cloud-Native Database Storage]], plus a fleet that packs thousands of small, bursty databases onto shared machines.*

- **The promise:** no capacity planning, per-second billing, scaling without dropping connections, and (in most products) scale to zero. Azure SQL serverless bills compute per second and charges nothing for compute while paused ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview?view=azuresql)); Aurora Serverless v2 bills ACU-hours at 1-second granularity ([Barnhart et al., VLDB 2024, §1](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)).
- **Three ways to scale:** grow a running VM in place (Aurora Serverless v2, Neon/Lakebase, Azure SQL serverless), add stateless SQL processes over shared storage (CockroachDB's virtual clusters, Aurora DSQL), or suspend compute entirely and resume on the next connection.
- **What makes it work:** state lives in a shared, replicated storage tier, so compute is cheap to resize, move or throw away. Aurora handled 99.98% of 16.4 million scale-ups in one region in place, with no migration ([§6](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)).
- **What it costs:** cold starts (a few hundred ms on Neon and CockroachDB, about 15 s on Aurora), cold caches after any resize down or resume, lost session state on suspend, a per-unit price premium, and noisy neighbors to police.
- **Now (Nov 2026):** agents, not people, are the main creators of new databases. Neon reported over 80% agent-created in May 2025 ([Databricks](https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems)); on Lakebase about half of agentic apps have a database compute lifetime under 10 seconds ([Pandis, Shamgunov and Xin, Mar 2026](https://www.databricks.com/blog/how-agentic-software-development-will-change-databases)); Supabase says it launches over a million databases a week and is buying Turso to build databases "as easily as creating a file" ([Copplestone, Oct 2026](https://supabase.com/blog/supabase-is-acquiring-turso)).

## ***The Problem***
---
*A provisioned database is sized for its peak and paid for around the clock. Most databases are small, idle most of the time, and spiky when they are not, so most provisioned capacity is wasted.*

You run a database for an internal tool. It sees bursts during working hours and almost nothing at night. On a provisioned instance you must:

| Pain | What it looks like | What serverless changes |
|---|---|---|
| **Sizing for peak** | You buy 16 vCPUs for a 10-minute daily spike and pay for them 24 hours a day | Capacity tracks load; you pay for the area under the curve |
| **Resizing is an outage** | Changing instance class means a failover or restart, so people avoid it | Resize in place without dropping connections ([[#Scaling in Place: Aurora Serverless v2|Aurora v2]]) |
| **Idle databases cost the same** | Dev, test, preview and demo databases sit idle 95% of the time | Scale to zero; pay only for storage |
| **Creating a database is slow** | Minutes to provision; a Dedicated CockroachDB cluster took about 30 minutes ([Swenson et al., SIGMOD 2025, §4.2.1](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)) | Seconds, or a branch in milliseconds of metadata work |

The data says the waste is real. In Azure SQL Database serverless, 74% of databases were "stable" (in the same paused or resumed state) at least 90% of the time, and half of idle periods last a few hours or less ([Poppe et al., VLDB 2022, §3.2 and §4.2](https://www.vldb.org/pvldb/vol15/p1279-poppe.pdf)). CockroachDB found that most of its serverless clusters see "little or no usage" ([Swenson et al., §6.2](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). A design that charges such databases for a full machine is charging for nothing.

The hard part is that a database is not a stateless function. It holds gigabytes of hot pages in memory, long-lived connections with session state, and on-disk data that must survive. You can't kill and restart it the way Lambda restarts a function without paying for all three.

## ***Foundations***
---
*Four ideas carry the whole design: what serverless actually promises, why moving state into a storage service is the precondition, why packing many tenants together saves money, and the three levers a system can pull to follow load.*

### What "Serverless" Promises

*"Serverless" is a contract about what the user doesn't have to think about, not an architecture. Different products keep different parts of the contract.*

| Promise | Meaning | Who keeps it (Nov 2026) |
|---|---|---|
| **No sizing** | You set at most a range, not an instance class | All of the systems below |
| **Elastic** | Capacity follows load within seconds | Aurora v2, Neon/Lakebase, CockroachDB, Azure SQL serverless, DynamoDB on-demand |
| **Pay per use** | Billing follows consumed capacity or requests | All; units differ ([[#Billing Units|Billing Units]]) |
| **Scale to zero** | Idle compute costs nothing | Neon/Lakebase, CockroachDB Basic, Azure SQL serverless, Aurora v2 since Nov 2024 |
| **Instant create** | A new database in seconds or less | Neon (≤500 ms, per [Databricks](https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems)), CockroachDB (a few seconds) |

Two products that both say "serverless" can therefore behave very differently. Aurora Serverless v2 shipped in 2022 without scale to zero, and its designers considered a minimum of 0 and rejected it at the time because resuming would be slow ([Barnhart et al., §2.2](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)).

### Why the Compute/Storage Split Comes First

*If the data lives on the compute machine, every resize or suspend means copying data. If it lives in a shared, replicated storage service, compute holds only caches and can be resized, moved or discarded cheaply.*

This is the design in [[Cloud-Native Database Storage]] and [[Disaggregated Systems]]: compute sends [[Write-Ahead Logging|WAL]] records to a durable log tier and reads pages back from a page tier. Serverless depends on three consequences:

1. **Suspend is safe.** Shutting compute down loses nothing durable; only caches and sessions go.
2. **Moving is cheap.** Neon live-migrates a compute VM in about 100 ms, fast "because VMs usually use little disk space, since storage is separate" ([Neon autoscaling architecture](https://neon.com/docs/introduction/autoscaling-architecture)).
3. **Many computes can share storage.** CockroachDB runs one shared, multi-tenant KV cluster under per-tenant SQL processes ([Kimball](https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/)); Neon's pageservers and safekeepers are multi-tenant too.

DynamoDB is the other route: there was never a server to hide, because it was a partitioned, multi-tenant service from the start ([[Partitioning]]). Its on-demand mode (Nov 2018) is serverless billing over an already-shared system ([AWS](https://aws.amazon.com/about-aws/whats-new/2018/11/announcing-amazon-dynamodb-on-demand)).

### Statistical Multiplexing and the Cost Break-Even

*A provider can charge less than a dedicated instance only because tenants don't peak together. For the user, serverless is cheaper exactly when average use is well below peak.*

**Provider side.** If $n$ independent tenants each have mean demand $\mu$ and standard deviation $\sigma$, their total has mean $n\mu$ and standard deviation $\sqrt{n}\,\sigma$. Capacity for "mean plus three standard deviations" grows like

$$C(n) = n\mu + 3\sqrt{n}\,\sigma$$

*In plain English:* the headroom each tenant needs shrinks as $1/\sqrt{n}$, so packing more tenants onto one machine needs less spare capacity per tenant. This is the general effect behind [[Overcommit and Vertical Autoscaling|overcommit]], and the assumption of independence is exactly what breaks when tenants spike together.

*Worked example.* Tenants average 1 ACU with $\sigma = 2$ ACU (spiky). One tenant alone needs $1 + 3 \cdot 2 = 7$ ACU. On a 256-ACU host (Aurora's host size, [§4.2](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)), 100 tenants need $100 + 3 \cdot 10 \cdot 2 = 160$ ACU, or 1.6 per tenant instead of 7. Aurora adds placement that mixes workloads "that peak at different times" ([Brooker, 2024](https://brooker.co.za/blog/2024/07/29/aurora-serverless/)) so the independence assumption holds better.

**User side.** Let a provisioned instance cost $p$ per unit of capacity per hour, sized for peak $P$, and serverless cost $k \cdot p$ per unit-hour of capacity actually used, where $k > 1$ is the serverless premium. Over a period with average used capacity $\bar{c}$:

$$\frac{\text{serverless cost}}{\text{provisioned cost}} = \frac{k\,\bar{c}}{P} \qquad\Rightarrow\qquad \text{serverless wins when } \frac{\bar{c}}{P} < \frac{1}{k}$$

*In plain English:* if serverless costs twice as much per unit, it wins whenever you use on average less than half of your peak.

*Worked example (illustrative numbers).* A tool peaks at 16 units for an hour a day and idles at 0.5 units otherwise. Average use is $(16 \cdot 1 + 0.5 \cdot 23)/24 \approx 1.15$ units, so $\bar{c}/P \approx 0.07$. With $k = 2$, serverless costs about $2 \cdot 0.07 = 14\%$ of the provisioned bill. A steady OLTP service at 80% of peak all day has $\bar{c}/P = 0.8 > 0.5$, and provisioned wins. CockroachDB found the same in practice: many customers prefer fixed bills, so provisioned pricing became the default for its larger virtual clusters ([Swenson et al., §7](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)).

### The Three Levers: Up, Out and to Zero

*Every serverless database follows load with some mix of three moves. Which ones it can make depends on whether its engine can have more than one writer.*

| Lever | What changes | Needs | Used by |
|---|---|---|---|
| **Scale up/down (vertical)** | CPU and memory of a running instance | Hot-plug CPU/memory, a buffer pool that can shrink, live migration when the host is full | Aurora v2, Neon/Lakebase, Azure SQL serverless |
| **Scale out/in (horizontal)** | Number of stateless query processes | An engine whose SQL layer is stateless over shared storage | CockroachDB virtual clusters, Aurora DSQL, read replicas everywhere |
| **Scale to zero** | Compute disappears; storage stays | A front door that holds the connection and wakes compute | Neon/Lakebase, CockroachDB, Azure SQL, Aurora v2 (since Nov 2024) |

Single-writer engines (PostgreSQL, MySQL, SQL Server) can only scale writes up, so their serverless versions live or die on vertical scaling. Engines whose SQL tier is already stateless, like [[Distributed SQL|CockroachDB]], scale out instead.

## ***How We Got Here***
---
*Serverless billing came first to systems that were multi-tenant already (DynamoDB). Relational serverless needed the compute/storage split; its first version restarted the database to resize it, and the second learned to resize a live VM.*

```mermaid
timeline
    title Serverless databases
    2018 : Aurora Serverless v1 (Aug), resizes by relaunching behind a proxy
         : DynamoDB on-demand (Nov)
    2021 : PolarDB Serverless pools compute, memory and storage
    2022 : Aurora Serverless v2 resizes in place (Apr)
         : CockroachDB Serverless GA
         : Neon launches serverless Postgres
    2024 : Azure SQL serverless auto-pause minimum drops to 15 min (Oct)
         : Aurora Serverless v2 scales to zero (Nov)
    2025 : Fauna shuts down its service (May)
         : Databricks agrees to buy Neon (May)
         : MongoDB retires Atlas Serverless for Flex
    2026 : Lakebase GA on AWS (Feb)
         : Supabase agrees to buy Turso (Oct)
```

- **Restart to resize (2018).** Aurora Serverless v1 resized by relaunching the database and moving sessions through a multi-tenant proxy. It needed quiet points with no open transactions, couldn't carry some session state, and moved only in 2x steps, which caused a "see-saw" between too big and too small ([Barnhart et al., §2.3](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)). DynamoDB on-demand launched the same year as pay-per-request with no capacity planning ([AWS, Nov 2018](https://aws.amazon.com/about-aws/whats-new/2018/11/announcing-amazon-dynamodb-on-demand)).
- **Pools of resources (2021).** PolarDB Serverless (Alibaba, SIGMOD 2021) split compute, memory and storage into separate pools connected by RDMA, so each could scale on its own ([Alibaba, SIGMOD 2021](https://users.cs.utah.edu/~lifeifei/papers/polardbserverless-sigmod21.pdf); see [[Disaggregated Systems]]).
- **Resize a live VM (2022).** Aurora Serverless v2 replaced the restart with CPU and memory hot-plug plus live migration, in 0.5-ACU steps, with no pause and no proxy ([§2.3](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)). Neon built the same idea for open-source PostgreSQL on Kubernetes with its own VM controller ([Neon](https://neon.com/docs/introduction/autoscaling-architecture)). CockroachDB went GA with stateless SQL pods per tenant over shared KV ([Swenson et al., §7](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)).
- **Shakeout and consolidation (2024 to 2026).** Aurora added scale to zero; Azure cut its minimum auto-pause delay from 1 hour to 15 minutes ([Microsoft, Oct 2024](https://techcommunity.microsoft.com/t5/azure-sql-blog/reduce-costs-by-lowering-the-auto-pause-delay-for-serverless/ba-p/4244978)). Fauna ended its service on 30 May 2025 ([Fauna EOL FAQ](https://docs.fauna.com/fauna/current/eol-faq)); MongoDB stopped new Atlas Serverless instances in February 2025 and moved them to Flex, Free or Dedicated clusters ([MongoDB](https://mongodb.com/docs/atlas/flex-migration/)). Databricks bought Neon for about $1 billion and Snowflake bought Crunchy Data for about $250 million ([Pavlo, Jan 2026](https://www.cs.cmu.edu/~pavlo/blog/2026/01/2025-databases-retrospective.html)). Neon's product became Lakebase inside Databricks, GA on AWS from 3 February 2026 ([Databricks](https://databricks.com/blog/databricks-lakebase-generally-available)).

## ***How It Works***
---
*Look at the four parts every system has: a front door that holds connections, compute that resizes or disappears, a controller deciding how much compute to give each tenant, and a shared storage tier that holds the truth.*

```mermaid
architecture-beta
    group fleet(cloud)[Serverless fleet]
    service client(internet)[Clients]
    service proxy(server)[Proxy and router] in fleet
    service ctl(server)[Autoscaler and placement] in fleet
    service c1(server)[Tenant A compute] in fleet
    service c2(server)[Tenant B compute] in fleet
    service pool(server)[Prewarmed pool] in fleet
    service store(database)[Shared storage] in fleet

    client:R --> L:proxy
    proxy:R --> L:c1
    proxy:B --> T:c2
    ctl:B --> T:pool
    c1:R --> L:store
    c2:R --> B:store
```

### The Systems Side by Side

*The main relational systems differ in which lever they lean on and how far down they can go.*

| System | Scaling lever | Range and step | Scale to zero | Wake time | Storage under it |
|---|---|---|---|---|---|
| **Aurora Serverless v2** | Vertical, in place; live migration when the host is full | 0.5 to 128 ACU in 0.5-ACU steps (1 ACU ≈ 2 GB memory, ~0.25 vCPU) ([§1, §3.2](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)) | Yes, min 0 ACU after 5 min to 1 day idle | ~15 s; 30 s+ after a day paused ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)) | Aurora storage (log and pages together) |
| **Neon / Lakebase** | Vertical, in place in a VM; live migration in ~100 ms | User-set min/max CU; resizes about every 81 s on average ([Soto, Aug 2026](https://neon.com/blog/autoscaling-lakebase-postgres)) | Yes, after 5 min idle, computes up to 16 CU ([Neon](https://neon.com/docs/introduction/scale-to-zero)) | A few hundred ms | Safekeepers plus pageservers on object storage |
| **CockroachDB Basic/Standard** | Horizontal: stateless SQL nodes per tenant | 4-vCPU, 12 GB SQL nodes added or drained ([§4.2.3](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)) | Yes | p99 650 ms | Shared multi-tenant KV cluster |
| **Azure SQL serverless** | Vertical within a vCore range | Min from 0.5 vCores up to a configured max | Yes, after 15 min (General Purpose) or 60 min (Hyperscale, preview) | Not published | General Purpose storage, or Socrates log and page servers (Hyperscale) |

### Scaling in Place: Aurora Serverless v2

*Aurora grows a running database inside its VM by hot-plugging CPU and memory, shrinks it by getting the engine and the Linux guest to give memory back, and moves it to another host only when the current one is full.*

**Per-instance deciders.** Once a second, an agent looks at up to a few minutes of per-second history ([§5.2.2](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)):

- The **buffer pool decider** reads the engine's own buffer-pool estimate and wants the maximum usage of the last minute.
- The **CPU decider** uses P50 CPU over 30 s and P70 over 60 s, converted into memory units. Scale up if the 30 s value exceeds current memory; scale down only if both are below, using the 60 s value.
- Network, storage bandwidth and IOPS deciders work the same way.

All are converted to buffer-pool units and combined as

$$\text{target} = \max_i d_i, \qquad \text{scale down only if } d_i < \text{current for every } i$$

*In plain English:* any one signal can make the database bigger; all of them must agree to make it smaller. Growth is eager, shrinking is cautious, because shrinking a cache you still need costs latency.

**Giving memory back.** Databases and Linux both use all the memory they can, so shrinking needs help at every layer ([Brooker](https://brooker.co.za/blog/2024/07/29/aurora-serverless/)):

- The engine estimates its working set so it knows how much buffer pool it can release.
- The guest kernel uses DAMON-based reclaim to find cold pages (cold file pages are freed, cold anonymous pages swapped), **free page reporting** to tell the hypervisor about free 2 MB blocks, compaction to build those 2 MB blocks out of 4 KB pages, and memory offlining to drop page metadata, which alone is about 2 GB on a db.serverless instance ([§5.1.4](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)). This is descendant of hypervisor ballooning (see [[Overcommit and Vertical Autoscaling]]), co-designed with the database.

**Growth limits.** Each instance has a reserved size a little above its use, a "scaling band." Growth inside the band is instant; growth past it is rate-limited by a token bucket (as in [[Multi-Tenant Storage QoS]]) whose rate and size grow with the instance's size ([§5.2.1](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)). The team chose this on purpose: "Designing for a predictable resource elasticity experience has been a second central tenet" ([Brooker](https://brooker.co.za/blog/2024/07/29/aurora-serverless/)).

**Fleet control.** A host is "hot" when the sum of its instances' reserved ACUs, at high percentiles over a few minutes, passes a threshold. A fleet manager runs every second, picks an instance on a hot host and a destination, and live-migrates it; at a higher threshold it freezes instances at their current size until the heat clears ([§4.1](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)). The fleet is kept deliberately "unbalanced" so some hosts stay light as migration targets. Brooker's summary of the three levels: placement is "diet and exercise," live migration is "statins," and local limits are "surgery."

**How often each level fires.** In 17 days in us-east-1, 33,792 PostgreSQL instances made 16,440,024 scale-ups; 2,923 needed live migration, so 99.98% were in place. A pure best-fit placement without the balancing score caused 82% more migrations ([§6.1, §6.3](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)).

### Scaling in Place: Neon and Lakebase

*Neon runs each PostgreSQL compute in its own QEMU VM on Kubernetes and resizes the VM, guarded by a scheduler that refuses to overcommit memory.*

The parts ([Neon autoscaling architecture](https://neon.com/docs/introduction/autoscaling-architecture)):

- **NeonVM:** a Kubernetes custom resource and controller that adds or removes CPUs and memory from a QEMU/KVM VM, and live-migrates it (keeping its IP, so connections survive) when a node fills up.
- **autoscaler-agent:** one per node; collects metrics and decides sizes.
- **Modified scheduler:** the source of truth for allocation. Every upscale needs its approval, which prevents memory overcommit; a full node denies requests.
- **vm-monitor:** inside the VM next to PostgreSQL; checks that a downscale leaves enough free memory, and resizes the compute's local cache.

**The decision** ([Soto, Aug 2026](https://neon.com/blog/autoscaling-lakebase-postgres)):

$$\text{goalCU} = \text{clamp}\big(\max(\text{cpuGoal},\ \text{memGoal},\ \text{cacheGoal}),\ \text{min},\ \text{max}\big)$$

- **CPU:** every 5 s, keep the one-minute load average at or below 90% of CPU capacity.
- **Memory:** the vm-monitor checks PostgreSQL memory every 100 ms and aims to stay below 75% of RAM.
- **Working set:** every 20 s, estimate the working set over windows of 1 to 60 minutes with a timestamped HyperLogLog ([[Probabilistic Sketches]]), project it forward one interval, and size the cache to hold it within 75% of RAM.

*Worked example.* A compute at 4 CU has a load average of 3.9 over the last minute (97% of 4), memory at 60% and a working set that fits. cpuGoal asks for about $3.9 / 0.9 \approx 4.3$, rounded up to the next allowed size; memGoal and cacheGoal are lower; the max picks CPU, and the agent asks the scheduler to grow the VM. Lakebase's own example shows a live resize from 4 to 8 CU (ibid.). The average production database on Neon changes size 32,016 times a month, about once every 81 seconds.

Memory is the hard dimension here too. PostgreSQL can't resize shared buffers without a restart, so Neon kept shared buffers small and put a resizable, disk-backed cache sized to fit the kernel page cache beside it; Lakebase is now building dynamic shared buffers for autoscaling computes ([[Cloud-Native Database Storage#Caches Decide the Performance|Cloud-Native Database Storage]]).

### Scaling Out: CockroachDB's Virtual Clusters

*CockroachDB splits itself in two: a shared, multi-tenant KV storage cluster, and per-tenant SQL processes that hold no data. Scaling a tenant means adding or draining SQL processes.*

**Isolation by key prefix.** Every key carries its tenant's ID as a prefix, so each tenant's data lives in its own ranges; storage nodes authenticate SQL nodes and reject keys outside the caller's prefix ([Kimball](https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/)). Storage is [[LSM Trees|Pebble]] with tenant-prefixed keys, replicated three ways across zones.

**The proxy.** One IP serves many tenants. The proxy reads the tenant from the PostgreSQL startup message, balances across the tenant's SQL nodes by least connections, wakes suspended tenants, and migrates idle sessions off draining nodes by serializing them and handing the new node a revival token, so clients don't re-authenticate ([Swenson et al., §4.2.2, §4.2.4](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). Under 1% of proxied connections are migrated per day.

**The autoscaler.** Metrics are scraped directly every 3 seconds, which replaced a [[Metrics Pipelines and Histograms|Prometheus pipeline]] with 20 to 30 s reaction times ([§4.2.3](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). The target is

$$\text{target vCPU} = \max\big(4 \times \text{avg}_{5\text{min}},\ 1.33 \times \text{peak}_{5\text{min}}\big)$$

*Worked example (from the paper).* A tenant averaging 2.5 vCPU targets $4 \times 2.5 = 10$ vCPU, so three 4-vCPU nodes. A spike to 11 vCPU raises the target to $1.33 \times 11 \approx 14.6$, adding a fourth. When load falls, extra nodes drain and stop when their connections close or after 10 minutes; at zero load the tenant is suspended.

**The cost of the split.** Every SQL operation now crosses a process boundary to KV. On TPC-C at 10,000 warehouses, CPU and latency matched a normal deployment; on TPC-H Q1, which scans and ships many rows, it took 2.3x the CPU ([§6.1](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). Packing many small SQL servers per VM cut hardware 2 to 10x (§4.2.1).

### Scale to Zero and the Cold Start

*Scaling to zero means the first query after idling must wait for compute to come back. The engineering is in making that wait short and in hiding what was lost.*

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Proxy
    participant Ctl as Controller
    participant N as Compute (from warm pool)
    participant S as Shared storage
    C->>P: connect (tenant in SNI or startup message)
    P->>Ctl: tenant suspended, resume
    Ctl->>N: assign prewarmed process, deliver tenant certs
    N->>S: connect, read catalog pages
    N-->>P: ready
    P->>N: forward connection
    C->>N: first query (cold cache, page reads from storage)
    N->>S: GetPage requests
    S-->>N: pages
    N-->>C: result
```

**Where the time goes.** Creating a Kubernetes container from scratch takes 20 to 30 seconds ([Kimball](https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/)), and starting a process in one can take up to a second. So every fast system keeps a **warm pool** of generic, already-running processes and "stamps" one with the tenant's identity on demand. CockroachDB found that starting the SQL process before assigning a tenant more than halved p50 and p99 cold starts: the node opens its TCP listener early, so the proxy's connection waits in the accept queue instead of getting a reset and backing off, which had roughly doubled client-visible time ([Swenson et al., §6.5.1](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). The result is a p99 of 650 ms to the first query, and p50 at or under 0.73 s in every tested region once system tables were made region-aware (§6.5.2).

| System | Idle before suspend | Wake time | Notes |
|---|---|---|---|
| Neon / Lakebase | 5 min (fixed on Free) | A few hundred ms; a bit longer after 7+ days idle ([Neon](https://neon.com/docs/introduction/compute-lifecycle)) | Not offered above 16 CU |
| CockroachDB Basic | Load reaches zero, after drain | p99 650 ms | Suspended tenant costs ~262 KiB memory |
| Aurora Serverless v2 | 5 min to 1 day (default 5 min) | ~15 s; 30 s+ after 24 h ("deeper sleep") | Advises client timeouts above 15 to 30 s |
| Azure SQL serverless | 15 min to 7 days (default 60 min) | Not published | Hyperscale auto-pause in preview |

**What resuming loses.** Durable data is safe, but anything held in compute is not:

- **Caches:** "memory buffers start cold, so the first queries run slower until the cache warms up" ([Neon](https://neon.com/docs/introduction/compute-lifecycle)). Aurora also resumes at "a relatively small capacity" and scales up, even if it ran larger before pausing ([AWS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)).
- **Session state:** session parameters, temporary tables, prepared statements, advisory locks and LISTEN/NOTIFY subscriptions are gone on Neon.
- **Background work:** Aurora cancels autovacuum, MySQL purge and in-flight `pg_cron` jobs at pause, and jobs scheduled during a pause are skipped, not queued.

**What keeps it awake.** Suspending needs a definition of idle, and anything holding a connection breaks it. On Aurora, any open user connection (even an idle one), logical or binlog replication, RDS Proxy, Global Database primaries and zero-ETL integrations all prevent pausing; on Neon an active logical replication subscriber does. Neon counts idle-in-transaction connections as activity and closes only truly inactive ones.

*Worked example: expected cost of a cold start.* A dashboard is opened at random times, about 20 times a day, and each visit is a burst of queries. With a 5-minute suspend timeout and visits usually hours apart, nearly every visit wakes the database. On Neon that adds a few hundred ms to the first query of each visit; on Aurora about 15 s, which is why Aurora tells clients to raise their connect timeouts. If the visits instead come every 3 minutes, the database never sleeps and you pay for compute all day.

### Predicting When to Wake: Moneyball

*If resume is slow, resume early. Azure SQL serverless learned each database's pause/resume pattern and wakes many of them before the first connection arrives.*

Azure studied half a year of telemetry from tens of thousands of serverless databases across tens of regions ([Poppe et al., VLDB 2022](https://www.vldb.org/pvldb/vol15/p1279-poppe.pdf)):

- **How predictable:** 74% of databases are stable at least 90% of the time, 3% follow a pattern within 15 minutes at least 90% of the time, and 23% are unpredictable (§3.2).
- **Proactive resume:** trained on three weeks of history to predict the next day, in 5-hour windows that slide every 10 minutes; resume when the predicted probability of activity passes a threshold (0.9 by default). Up to 80% of resumes were proactive and correct (§4.2, §6).
- **Logical pause:** keep a newly idle database's resources for a while before really pausing. At a 4-hour logical pause, 53% of pauses were avoided (§6).

The cost is spelled out as a "cost index": waking early or staying up costs compute nobody bills for. The combined policy reached a cost index of 0.26 (§6, Figure 12). This is the database version of keeping functions warm, with a model instead of a fixed timer.

### Keeping Tenants Apart

*Packing thousands of tenants onto shared storage only works if one tenant's burst can't ruin everyone else's latency. That needs admission control in the storage tier and quotas per tenant.*

CockroachDB's shared KV layer shows the full stack ([Swenson et al., §5](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)):

- **Fair queues on each KV node.** A CPU queue and a write queue, each a heap ordered by recent consumption, so the tenant that has used least goes next; work yields after a bounded amount (§5.1.2).
- **Capacity estimation.** CPU slots adjust by additive increase/decrease from runnable-queue sampling at 1,000 Hz; write capacity is re-estimated every 15 seconds into a token bucket (§5.1.3).
- **Per-tenant CPU quota.** A distributed token bucket refills at 1,000 tokens per second per vCPU purchased, one token per estimated millisecond of CPU; when it runs dry, "trickle grants" slow the tenant smoothly instead of stopping it (§5.2.2).

The effect: with no limits, a well-behaved tenant next to a noisy one had a p99 of 24.8 seconds; with admission control and CPU limits, 0.037 seconds (§6.6, Table 1). The general patterns are in [[Multi-Tenant Storage QoS]] and [[Resource Fairness]]. The weakness is that isolation in the shared KV layer is enforced in software (tenant key prefixes checked by authenticated storage nodes, [Kimball](https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/)), not by hardware, so a KV-layer bug has a wide blast radius. Neon and Aurora isolate compute in VMs instead (see [[MicroVMs and Sandboxing]]), but their storage tiers are shared too.

### Branching: Databases as Cheap as Files

*When storage keeps history and shares immutable data, a new database can be a pointer into an existing one. That turns "create a database" from minutes of copying into a metadata operation, which is what agents need.*

- **How it works.** In Lakebase, "Creating a branch does not copy pages, it creates a pointer to a specific LSN"; a 2 TB database branches in seconds, the branch's writes are deltas against the parent, and point-in-time restore is the same operation at an older LSN ([Murray and Soto, Aug 2026](https://www.databricks.com/blog/object-storage-wal-lakebase-postgres-agentic-era)). Neon describes a branch as "a copy-on-write clone of your data," isolated from its parent from the moment it is created, with sequences copied at their current values, so parent and branch can hand out the same IDs ([Neon](https://neon.com/docs/introduction/branching)).
- **Why it fits serverless.** A branch with its own compute that scales to zero costs only its deltas when idle. Branching from the past depends on a "history window" of retained WAL: 6 hours on Neon's Free plan, 1 day by default on paid plans, up to 30 days, and longer windows cost more storage (ibid.).
- **The catch.** Every branch and every restore point holds old data alive, so garbage collection needs to track references, the same horizon problem as in [[MVCC and Version Garbage Collection#The Horizon|MVCC]]. The storage side, other engines (SlateDB, RocksDB-Cloud) and table-format branches (lakeFS, Nessie) are in [[Databases on Object Storage#Readers, Checkpoints, Clones and Branches|Databases on Object Storage]] and [[Database Branching and Zero-Copy Clones]].

**How agents use it.** On Lakebase, agents create about four times as many databases as people; projects average about 10 branches, some nested over 500 deep; and about half of agentic apps have a database compute lifetime under 10 seconds ([Pandis, Shamgunov and Xin, Mar 2026](https://www.databricks.com/blog/how-agentic-software-development-will-change-databases)). An agent trying a [[Online Schema Change|schema change]] branches production, runs its migration and tests against the branch's own compute, and discards the branch, paying for seconds of compute and a few megabytes of deltas.

### Billing Units

*Serverless replaces "instance hours" with a unit of consumed capacity. Each system's unit says what it thinks the scarce resource is.*

| System | Unit | Definition |
|---|---|---|
| Aurora Serverless v2 | ACU-hour, per second | 1 ACU ≈ 2 GB memory with ~0.25 vCPU, network and I/O ([§1](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf)) |
| Azure SQL serverless | vCore-seconds and memory, per second, floored at the minimum | Zero compute charge while paused ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview?view=azuresql)) |
| DynamoDB on-demand | Request units | 1 read unit = one strongly consistent read of up to 4 KB; 1 write unit = one write of up to 1 KB ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)) |
| CockroachDB | Was Request Units, now estimated vCPU | 1 RU was a prepared point read of a 64-byte row; replaced by measured SQL CPU plus modeled KV CPU ([§5.2.1, §7](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)) |

CockroachDB's switch is instructive: customers found RUs "opaque," so it moved to a CPU-based unit that about 80% of 23 test workloads estimated within 20% of real CPU (§6.7). Even request-based systems have capacity under them: DynamoDB on-demand absorbs up to double a table's previous peak instantly but may throttle if traffic passes double within 30 minutes ([AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)).

## ***Where It Is Now***
---
*As of late November 2026, every major cloud and most Postgres vendors sell a serverless database, scale to zero is standard, the business has consolidated, and AI agents have become the main customers for new databases.*

- **Agents are the users.** Neon reported over 80% of its databases created by agents in May 2025 ([Databricks](https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems)); Lakebase sees agents creating about 4x as many as humans (Mar 2026). Supabase says it launches "over one million databases per week" and, on 2 October 2026, agreed to buy Turso, whose SQLite rewrite lets one server manage millions of databases, loading them on demand and suspending them when idle ([Copplestone](https://supabase.com/blog/supabase-is-acquiring-turso)).
- **Consolidation.** Neon is Lakebase inside Databricks (GA on AWS February 2026; up to 8 TB per instance, scale to zero, branching, restore to the millisecond, [Databricks](https://databricks.com/blog/databricks-lakebase-generally-available)) and still runs as a standalone service; Snowflake Postgres, from the Crunchy Data purchase, went GA on 24 February 2026 ([Snowflake](https://docs.snowflake.com/en/release-notes/2026/other/2026-02-24-snowflake-postgres-ga)). Fauna and MongoDB Atlas Serverless are gone.
- **Hyperscalers.** Aurora Serverless v2 scales to zero (resume ~15 s); Azure SQL serverless covers General Purpose and Hyperscale, with Hyperscale auto-pause in preview (docs updated Sep 2026); Aurora DSQL is serverless distributed SQL ([[Distributed SQL]]).
- **Tuning, not redesign.** Lakebase's 2026 work is on autoscaling signals (working-set estimation, Aug 2026) and memory (dynamic shared buffers), not architecture ([Soto](https://neon.com/blog/autoscaling-lakebase-postgres); [[Cloud-Native Database Storage]]).
- **Pricing drifts back toward provisioned for big users.** CockroachDB now defaults larger virtual clusters to provisioned pricing because customers want predictable bills ([Swenson et al., §7](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf)). Serverless wins at the small, bursty end and for creating huge numbers of databases.

## ***Trade-offs & Open Problems***
---
*Serverless moves cost from idle capacity to latency surprises and to the provider's fleet engineering. The open questions are about memory, predictability and what isolation means at a million databases a week.*

| Choice | Gains | Costs |
|---|---|---|
| Vertical in-place scaling | Works for single-writer engines; keeps connections | Bounded by one host; memory is slow to reclaim; migration when hosts fill |
| Horizontal stateless SQL | Scales past one machine; easy to drain and suspend | Extra process hop (2.3x CPU on scans in CockroachDB) |
| Scale to zero | No idle compute cost | Cold start, cold cache, lost sessions, skipped jobs |
| Warm pools and prediction | Faster wake | Capacity paid for but not billed |
| Software isolation in shared storage | Dense packing, tiny per-tenant cost | A storage-layer bug can cross tenants |
| Per-use billing | Fair for spiky load | Unpredictable bills; premium per unit for steady load |

**Open problems**

- **Elastic memory.** CPU can be hot-plugged in seconds; a warm buffer pool can't. Every system's shrink path is cautious because shrinking evicts working set that took minutes to load. Better working-set estimation (Neon's HyperLogLog windows, Aurora's engine estimates) helps, but resizable shared buffers in PostgreSQL are still being built.
- **Cold caches after waking.** Resume time is now sub-second on some systems, but the first queries still read from the page tier. Prefetching the last working set on resume, or keeping it on the pageserver's NVMe, is the obvious next step.
- **Correlated tenants.** The $\sqrt{n}$ savings assume tenants don't spike together. Agents launched by one platform, or every database waking at 9 a.m., break that; Aurora's heat thresholds and freezes are the backstop.
- **Predictability versus elasticity.** Aurora chose to rate-limit growth for predictability; CockroachDB over-provisions by 4x average. Neither is optimal; the right answer depends on how expensive a slow query is versus an idle vCPU.
- **Isolation at agent scale.** A million databases a week means a million sets of credentials, connection strings and branches. Software isolation is dense but risky; VM-per-compute is safer but heavier. How to garbage-collect abandoned agent databases and branches safely is not settled.
- **Benchmarks.** There is no standard benchmark for elasticity or cold start, so vendor numbers aren't comparable: "a few hundred ms" to the first connection, "p99 650 ms" to the first query and "~15 s" to resume measure different things.

## ***Resources***
---
*Read the Aurora Serverless paper for vertical scaling and fleet control, the CockroachDB Serverless paper for horizontal scaling, isolation and cold starts, and Moneyball for predicting idleness. Neon's docs and blog show an open-source version of each idea.*

**Papers**
- [Resource Management in Aurora Serverless](https://vldb.org/pvldb/vol17/p4038-urgaonkar.pdf): Barnhart, Brooker, Terry, Urgaonkar et al., PVLDB 17(12), 2024.
- [CockroachDB Serverless: Sub-second Scaling from Zero with Multi-region Cluster Virtualization](https://upenn.ferric.systems/dbscholar/sigmod_papers/2025/3722212.3724432.pdf): Swenson, Kimball, Poss, Taft et al., SIGMOD 2025.
- [Moneyball: Proactive Auto-Scaling in Microsoft Azure SQL Database Serverless](https://www.vldb.org/pvldb/vol15/p1279-poppe.pdf): Poppe et al., PVLDB 15(6), 2022.
- [PolarDB Serverless: A Cloud Native Database for Disaggregated Data Centers](https://users.cs.utah.edu/~lifeifei/papers/polardbserverless-sigmod21.pdf): Alibaba, SIGMOD 2021.

**Engineering posts and docs**
- [Resource management in Aurora Serverless](https://brooker.co.za/blog/2024/07/29/aurora-serverless/): Marc Brooker, Jul 2024.
- [Scaling to zero ACUs with automatic pause and resume](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html): AWS docs; [announcement](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-aurora-serverless-v2-scaling-zero-capacity), Nov 2024.
- [How we built CockroachDB Serverless](https://www.cockroachlabs.com/blog/how-we-built-cockroachdb-serverless/): Andy Kimball, updated Aug 2025.
- [Neon autoscaling architecture](https://neon.com/docs/introduction/autoscaling-architecture), [scale to zero](https://neon.com/docs/introduction/scale-to-zero), [compute lifecycle](https://neon.com/docs/introduction/compute-lifecycle) and [branching](https://neon.com/docs/introduction/branching): Neon docs, checked Nov 2026.
- [Autoscaling Lakebase Postgres](https://neon.com/blog/autoscaling-lakebase-postgres): Carlota Soto, Aug 2026.
- [How agentic software development will change databases](https://www.databricks.com/blog/how-agentic-software-development-will-change-databases): Ippokratis Pandis, Nikita Shamgunov and Reynold Xin, Mar 2026.
- [Serverless compute tier for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview?view=azuresql): Microsoft Learn, updated Sep 2026.
- [DynamoDB on-demand capacity mode](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html): AWS docs.

**Analysis**
- [Databases in 2025: A Year in Review](https://www.cs.cmu.edu/~pavlo/blog/2026/01/2025-databases-retrospective.html): Andy Pavlo, Jan 2026. Acquisitions, Fauna's end, agents and branching.
- [Supabase is acquiring Turso](https://supabase.com/blog/supabase-is-acquiring-turso): Paul Copplestone, Oct 2026. The database-per-agent argument.

## Related Notes

- [[Cloud-Native Database Storage]] — The log and page tiers that let compute be resized, moved and suspended.
- [[Disaggregated Systems]] — The compute/storage split in general; PolarDB Serverless's resource pools.
- [[Databases on Object Storage]] — Lakebase's commit point and branches as manifests over immutable files.
- [[Database Branching and Zero-Copy Clones]] — Branch mechanics and reference-tracking GC in depth.
- [[Overcommit and Vertical Autoscaling]] — Ballooning, overcommit and in-place resizing in cluster schedulers.
- [[Multi-Tenant Storage QoS]] — Admission control and fair queues in shared storage.
- [[Resource Fairness]] — Fair sharing among tenants with different demands.
- [[Distributed SQL]] — CockroachDB and Aurora DSQL, the stateless-SQL-over-shared-storage designs.
- [[Partitioning]] — How DynamoDB and shared KV layers spread tenants across nodes.
- [[LSM Trees]] — Pebble under CockroachDB's shared KV; Neon's layered page store.
- [[MVCC and Version Garbage Collection]] — Old versions held alive by branches and restore windows.
- [[Queueing Theory for Systems]] — Why headroom shrinks with more tenants and why utilization near 100% hurts.
- [[Tail Latency and Hedging]] — Cold starts as a source of tail latency.
- [[MicroVMs and Sandboxing]] — VM-grade isolation for per-tenant compute (Operating Systems area).
- [[Online Schema Change]] — Applying a schema change to production online once it has been tried on a branch.
- [[Database Admission Control]] — How CockroachDB's per-node admission queues order tenants, priorities and background work.
- [[Probabilistic Sketches]] — HyperLogLog and the other mergeable summaries behind working-set estimates.
