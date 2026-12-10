---
tags:
  - distributed-systems
  - data-and-storage
  - probabilistic-data-structures
  - sketches
  - hyperloglog
  - count-min
  - quantiles
  - approximate-query-processing
status: complete
sources:
  - https://dmtcs.episciences.org/3545/pdf
  - https://research.google/pubs/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/
  - https://blog.acolyer.org/2016/03/17/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/
  - https://www.cs.tufts.edu/~nr/cs257/archive/graham-cormode/count-min.pdf
  - https://cse.hkust.edu.hk/~yike/pods12-mergeable.pdf
  - https://arxiv.org/pdf/1510.01455
  - https://arxiv.org/abs/1603.05346v2
  - https://arxiv.org/abs/1902.04023
  - https://www.vldb.org/pvldb/vol12/p2195-masson.pdf
  - https://arxiv.org/abs/2308.16862v4
  - https://arxiv.org/abs/2402.13726v2
  - https://eprint.iacr.org/2021/1139
  - https://arxiv.org/pdf/2607.22063
  - https://www.antirez.com/news/75
  - https://redis.io/docs/data-types/hyperloglogs
  - https://redis.io/blog/redis-8-ga/
  - https://docs.cloud.google.com/bigquery/docs/sketches
  - https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html
  - https://spark.apache.org/releases/spark-release-4.1.0.html
  - https://www.databricks.com/blog/approximate-answers-exact-decisions-new-sketch-functions-analytics
  - https://docs.snowflake.com/release-notes/2026/other/2026-01-29-datasketches-functions-ga
  - https://iceberg.apache.org/puffin-spec/
  - https://druid.apache.org/docs/latest/development/extensions-core/datasketches-theta
  - https://blogsarchive.apache.org/foundation/entry/the-apache-software-foundation-announces72
  - https://datasketches.apache.org/docs/pdf/ThreePowerfulSketches_13Jan2026.pdf
  - https://prometheus.io/docs/specs/native_histograms/
  - https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Makes a Sketch Mergeable|What Makes a Sketch Mergeable]]
    - [[#Hashing as the Shared Coin|Hashing as the Shared Coin]]
    - [[#Four Questions, Four Families|Four Questions, Four Families]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Distinct Counts: HyperLogLog|Distinct Counts: HyperLogLog]]
    - [[#Distinct Counts with Set Algebra: Theta Sketches|Distinct Counts with Set Algebra: Theta Sketches]]
    - [[#Frequencies: Count-Min and Heavy Hitters|Frequencies: Count-Min and Heavy Hitters]]
    - [[#Quantiles: KLL, t-digest and DDSketch|Quantiles: KLL, t-digest and DDSketch]]
    - [[#Shipping Sketches Between Nodes|Shipping Sketches Between Nodes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A sketch is a small, fixed-size summary of a huge stream that answers one kind of question approximately, with a known error bound. What makes sketches a distributed-systems tool rather than just a clever data structure is that most of them merge: each node sketches its own slice, and the sketches combine into the sketch of the whole, so you ship kilobytes instead of raw data.*

- **Four questions, four families.** How many distinct things? (HyperLogLog, theta sketches.) How often did this thing occur, and what are the most frequent? (Count-Min, Misra-Gries, Space-Saving.) What is the p50 or p99? (KLL, t-digest, DDSketch, exponential histograms.) Is this thing in the set? (Filters, covered in [[Bloom and Range Filters]].)
- **Merge is the point.** HyperLogLog merges by taking the maximum of each register; Count-Min merges by adding counters; theta sketches merge by keeping hashes below the smaller threshold; DDSketch merges by adding bucket counts. A merged sketch is as accurate as one built over all the data at once ([Agarwal et al., PODS 2012](https://cse.hkust.edu.hk/~yike/pods12-mergeable.pdf)).
- **Concrete sizes.** Redis's HyperLogLog uses about 12 KB and has 0.81% standard error for up to $2^{64}$ distinct items ([Redis docs](https://redis.io/docs/data-types/hyperloglogs)). A KLL quantile sketch with Spark's default $k = 200$ gives about 1.65% rank error ([Spark docs](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html)).
- **The one rule that bites.** You cannot average percentiles or add distinct counts across nodes. You can merge their sketches. Storing sketches instead of final numbers is what makes roll-ups, dashboards and fleet-wide percentiles correct.
- **Late 2026.** Apache DataSketches is the de facto interchange format: Snowflake made its functions GA in January 2026, Spark's 4.1 line added theta, KLL and top-k functions, Iceberg stores theta sketches for column statistics, and Prometheus native histograms (mergeable exponential buckets) are stable.

## ***The Problem***
---
*Exact answers to "how many distinct", "how often" and "what percentile" need memory that grows with the data, and they do not combine across machines. That breaks every design that computes per shard, per node or per hour and combines later.*

Three everyday questions look like simple aggregates but are not:

| Question | Exact method | Why it breaks at scale | Why it breaks across nodes |
|---|---|---|---|
| Distinct users today | Keep a hash set of every user ID | Memory grows with the number of distinct IDs | Node A's count of 5M and node B's count of 4M can mean anything from 5M to 9M users together |
| Requests for key `k` | A hash map from key to count | Memory grows with the number of distinct keys | Counts add, but you need every key on every node |
| p99 latency | Keep every sample and sort | Memory grows with the number of requests | Two hosts' p99s cannot be averaged into the fleet's p99 |

The cross-node column is the distributed-systems problem. A query engine scans [[Partitioning|partitions]] in parallel, a [[Stream Processing|stream processor]] aggregates per window and per worker, a [[Metrics Pipelines and Histograms|metrics pipeline]] collects per-host data, and a [[Materialized Views and Derived Data|materialized view]] stores per-day results to be rolled up into per-week ones. Each of these computes partial results somewhere and combines them elsewhere. Sums and counts combine; distinct counts and percentiles do not.

Google's PowerDrill team described the cost of doing this exactly: some count-distinct queries "historically could not be computed" because they ran out of memory, and about 100 queries a day had answers above one billion ([Heule et al., EDBT 2013, via The Morning Paper](https://blog.acolyer.org/2016/03/17/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/)).

## ***Foundations***
---
*Three ideas carry the whole topic: what it means for a summary to merge, why every node must hash with the same function, and which question each sketch family answers.*

### What Makes a Sketch Mergeable

*A summary is mergeable if two summaries can be combined into a summary of the union without the size or the error growing. That property is what lets a sketch travel.*

Agarwal, Cormode, Huang, Phillips, Wei and Yi defined it formally: a summary $S$ is **mergeable** if there is an algorithm that takes $S(D_1, \varepsilon)$ and $S(D_2, \varepsilon)$ and produces $S(D_1 \uplus D_2, \varepsilon)$, with the size bound and the error guarantee holding after any number of merges, in any order ([PODS 2012](https://cse.hkust.edu.hk/~yike/pods12-mergeable.pdf)).

$$
\text{merge}\big(S(D_1),\, S(D_2)\big) = S(D_1 \uplus D_2), \qquad |S| \le f(\varepsilon), \qquad \text{error} \le \varepsilon
$$

**In plain English:** merging two sketches gives you the same thing as sketching all the data in one place, and doing it a thousand times does not make the sketch bigger or worse.

Their results draw a line that still matters:

- **Fully mergeable:** Misra-Gries and Space-Saving heavy-hitter summaries ($O(1/\varepsilon)$ counters, error $\varepsilon n$), and a randomized quantile summary. HyperLogLog, Count-Min and theta sketches are mergeable by construction (shown below).
- **Only one-way mergeable:** the deterministic Greenwald-Khanna quantile summary. You can merge a fresh summary into an accumulated one, but not two accumulated ones, so it does not suit a tree of aggregators.
- **Conjectured impossible:** a deterministic, fully mergeable quantile summary of sublinear size. This is why the good mergeable quantile sketches (KLL) are randomized.

Mergeability is close to the algebra behind [[CRDTs]]: merge is associative and commutative, so the order and grouping of merges does not matter. Some merges are also idempotent (merging a sketch with itself changes nothing), which matters when messages can be redelivered. See [[#Shipping Sketches Between Nodes|Shipping Sketches Between Nodes]].

### Hashing as the Shared Coin

*Every sketch here starts by hashing each item. If two nodes use different hash functions or seeds, their sketches describe different random experiments and cannot be merged.*

Hashing does two jobs. It turns arbitrary items into uniform random bits, so a sketch's error analysis can treat the input as random even when it is not. And it makes the same item land in the same place on every node: the same register in HyperLogLog, the same counter in Count-Min, the same hash value in a theta sketch. That second property is what makes merging exact rather than approximate: an item seen on both nodes is counted once ([antirez](https://www.antirez.com/news/75)).

The practical consequences:

- Sketches built with different hash functions, seeds or parameters are incompatible. Spark's `hll_union` refuses different `lgConfigK` values unless you pass `allowDifferentLgConfigK` ([Spark docs](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html)); Iceberg's theta blob is defined as built "with the default seed" ([Puffin spec](https://iceberg.apache.org/puffin-spec/)).
- Hashing also creates the main attack: if an adversary knows the hash, they can choose inputs that land wherever they want (see [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]).

### Four Questions, Four Families

*Each family answers one question and has its own error model. Picking a sketch means picking which kind of error you can live with.*

| Question | Families | Error is relative to | Typical size |
|---|---|---|---|
| How many distinct items? | HyperLogLog, HLL++, UltraLogLog, theta (KMV), CPC | The true count (relative error, about $1/\sqrt{m}$) | 1 to 16 KB |
| How often did item $x$ occur? | Count-Min | The total stream size ($\varepsilon N$, one-sided overestimate) | Tens of KB |
| Which items are most frequent? | Misra-Gries, Space-Saving, top-k | The total stream size ($\varepsilon N$) | $O(1/\varepsilon)$ counters |
| What is the $q$-th quantile? | KLL, GK, t-digest | The rank ($\pm\varepsilon N$ positions) | A few KB |
| | DDSketch, HdrHistogram, exponential histograms | The value ($\pm\alpha \cdot x$) | A few KB |
| Is $x$ in the set? | Bloom, cuckoo, xor, range filters | One-sided false positives | About 10 bits per item |

Set membership is in [[Bloom and Range Filters]]. Finding the *difference* between two replicas' sets (IBLTs, minisketch) is in [[Set Reconciliation]]. This note covers the first four rows.

## ***How We Got Here***
---
*The ideas are from the 1980s streaming-algorithms literature; what changed in the 2010s is that big-data systems needed summaries that could be stored, shipped and re-aggregated, so mergeability and a shared library became the goal.*

```mermaid
timeline
    title Probabilistic sketches, from papers to SQL functions
    1980s : Misra-Gries frequent items
          : Flajolet-Martin probabilistic counting
    2001-2005 : Greenwald-Khanna quantiles (one-way mergeable)
              : Count-Min sketch (Cormode and Muthukrishnan)
              : Space-Saving top-k
    2007 : HyperLogLog (Flajolet, Fusy, Gandouet, Meunier)
    2012-2013 : Mergeable Summaries (PODS 2012)
              : DataSketches started at Yahoo (2012)
              : HLL++ at Google (EDBT 2013)
    2014-2016 : Redis HyperLogLog (PFADD, PFMERGE)
              : DataSketches open-sourced (2015)
              : Theta sketch framework (ICDT 2016)
              : KLL optimal quantiles
    2019 : DDSketch (Datadog, VLDB 2019)
         : t-digest paper
         : DataSketches enters the Apache Incubator
    2021-2022 : DataSketches becomes a top-level Apache project
              : HyperLogLog adversarial attacks (EuroS&P 2022)
              : Prometheus native histograms (experimental)
    2024-2025 : UltraLogLog (PVLDB 17), ExaLogLog
              : Redis 8 bundles Count-Min, top-k, t-digest
    2026 : Snowflake DataSketches functions GA (Jan)
         : Databricks theta, KLL, tuple and top-k functions (Apr)
         : Kubernetes 1.37 native histograms beta (Sep)
```

- **Counting distinct items with a few bits (1985 to 2007).** Flajolet and Martin noticed that the longest run of leading zeros among hashed items says something about how many distinct items there are. LogLog and then HyperLogLog (2007) refined this into an estimator that "estimate[s] cardinalities well beyond $10^9$ with a typical accuracy of 2%" using 1.5 KB ([Flajolet et al., AofA 2007](https://dmtcs.episciences.org/3545/pdf)).
- **Sketches for frequencies (2003 to 2005).** Count-Min gave a tiny, linear summary that answers point queries with a one-sided error bound ([Cormode and Muthukrishnan](https://www.cs.tufts.edu/~nr/cs257/archive/graham-cormode/count-min.pdf)). Space-Saving gave a fixed-memory top-k ([[Hot Keys and Cache Stampedes]] uses it).
- **From papers to production (2012 to 2016).** Google's HLL++ added a 64-bit hash, empirical bias correction for mid-range counts and a sparse encoding for small sets, and was deployed in PowerDrill ([The Morning Paper](https://blog.acolyer.org/2016/03/17/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/)). Redis shipped HLL as a 12 KB string that can be moved between instances and merged with `PFMERGE` ([antirez](https://www.antirez.com/news/75)). Yahoo started DataSketches in 2012 and open-sourced it in 2015 ([ASF, Feb 2021](https://blogsarchive.apache.org/foundation/entry/the-apache-software-foundation-announces72)).
- **Mergeability becomes the design goal (2012 to 2019).** The PODS 2012 paper made mergeability a first-class property. The theta framework (2016) gave unbiased union and intersection over distinct counts ([Dasgupta et al.](https://arxiv.org/pdf/1510.01455)). KLL (2016) gave optimal randomized quantiles ([Karnin, Lang, Liberty](https://arxiv.org/abs/1603.05346v2)). DDSketch (2019) gave relative-error quantiles that merge by adding counts ([Masson, Rim, Lee](https://www.vldb.org/pvldb/vol12/p2195-masson.pdf)).
- **Standard formats (2021 to 2026).** DataSketches became a top-level Apache project in February 2021, already used by Druid and Pinot ([ASF](https://blogsarchive.apache.org/foundation/entry/the-apache-software-foundation-announces72)). Its binary formats are now what Iceberg, Spark, Snowflake and Druid read and write.

## ***How It Works***
---
*Each sketch below is shown the same way: what it stores, how it updates, how it merges, and how big the error is.*

### Distinct Counts: HyperLogLog

*HyperLogLog keeps $m$ small registers, each remembering the longest run of leading zeros seen among the hashes routed to it. Merging is a register-wise maximum, which is exact, idempotent and cheap.*

**Update.** Hash item $v$ to $x = h(v)$. The first $b$ bits pick a register $j$ (so $m = 2^b$). In the remaining bits $w$, find $\rho(w)$, the position of the leftmost 1-bit. Set $M[j] \leftarrow \max(M[j], \rho(w))$ ([Flajolet et al.](https://dmtcs.episciences.org/3545/pdf)).

**Estimate.**

$$
E = \alpha_m \, m^2 \left( \sum_{j=1}^{m} 2^{-M[j]} \right)^{-1}, \qquad \text{standard error} \approx \frac{1.04}{\sqrt{m}}
$$

**In plain English:** a hash with $k$ leading zeros turns up about once every $2^k$ distinct items, so each register's maximum is a rough $\log_2$ of how many distinct items reached it. A harmonic mean over all registers tames the outliers, and $\alpha_m$ (about 0.7213 for large $m$) removes the bias. When many registers are still zero (estimate at most $5m/2$), the algorithm switches to linear counting, $m \ln(m/V)$, where $V$ is the number of empty registers.

**Error by size.** The error depends only on $m$, not on how many items you add:

| Setting | $m$ | Standard error | Memory |
|---|---|---|---|
| Spark `hll_sketch_agg` default (`lgConfigK` 12) | 4,096 | 1.63% | A few KB |
| Redis | 16,384 | 0.81% | 12 KB (6-bit registers) |
| BigQuery `HLL_COUNT.INIT` default (precision 15) | 32,768 | 0.57% | Up to about 32 KB |

Sources: [Spark](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html), [antirez](https://www.antirez.com/news/75), [BigQuery](https://docs.cloud.google.com/bigquery/docs/sketches). The error column is $1.04/\sqrt{m}$ computed for each $m$.

**Merge.** `PFMERGE` takes the maximum of each register across the inputs. Because the same item always lands in the same register with the same $\rho$, an item seen on several nodes contributes once ([antirez](https://www.antirez.com/news/75)).

**Worked example (merge only).** Two web servers each keep a toy 4-register HLL of visitor IDs. (Real sketches use thousands of registers; the estimator's constants are only defined from $m = 16$ up, so this example shows the merge, not the estimate.)

| Register | Server A | Server B | Merged = max |
|---|---|---|---|
| 0 | 2 | 1 | 2 |
| 1 | 0 | 4 | 4 |
| 2 | 3 | 0 | 3 |
| 3 | 1 | 1 | 1 |

A visitor who hit both servers hashed to the same register with the same $\rho$ on both, so the max counts them once. Merging A with the merged result again gives the same registers: the merge is idempotent. Adding A's count to B's count, by contrast, would count that visitor twice.

**Beyond HLL.** Ertl's **UltraLogLog** uses 8-bit registers that remember more than the maximum and "requires 28% less space to encode the same amount of distinct count information" with a maximum-likelihood estimator, or 24% less with a simpler one ([PVLDB 17, 2024](https://arxiv.org/abs/2308.16862v4)). **ExaLogLog** claims 43% less space than HyperLogLog for the same error ([arXiv 2024/2025](https://arxiv.org/abs/2402.13726v2)). Both keep HLL's register-wise merge.

### Distinct Counts with Set Algebra: Theta Sketches

*A theta sketch keeps the actual hash values below a threshold $\theta$. Because it keeps real samples rather than a summary statistic, it can intersect and subtract sets, which HyperLogLog cannot do well.*

**What it stores.** A pair $(\theta, S)$: a threshold $\theta \in (0, 1]$ and the set $S$ of distinct hash values (scaled to $[0,1)$) seen that fall below $\theta$. With the K Minimum Values (KMV) rule, $\theta$ is the $(k+1)$-th smallest hash, so $S$ holds $k$ values. The estimate is $|S| / \theta$ ([Dasgupta et al.](https://arxiv.org/pdf/1510.01455)).

**Set operations.**

$$
\theta_U = \min_j \theta_j, \qquad \widehat{|A \cup B|} = \frac{|\{h \in S_A \cup S_B : h < \theta_U\}|}{\theta_U}, \qquad \widehat{|A \cap B|} = \frac{|\{h \in S_A \cap S_B : h < \theta_U\}|}{\theta_U}
$$

**In plain English:** uniform hashes below $\theta$ are a random sample of rate $\theta$. To combine two sketches, cut both to the stricter threshold so they are samples at the same rate, then do the set operation on the samples and scale back up. The paper proves these estimates unbiased; KMV's variance is at most $n^2/(k-1)$, so the relative error is about $1/\sqrt{k}$.

**Worked example.** Two ad servers each sketch the users who saw a campaign.

- A: $\theta_A = 0.5$, kept hashes $\{0.05, 0.20, 0.41, 0.48\}$.
- B: $\theta_B = 0.4$, kept hashes $\{0.05, 0.11, 0.33, 0.39\}$.

1. $\theta_U = \min(0.5, 0.4) = 0.4$. Drop A's 0.41 and 0.48.
2. Union of what is left: $\{0.05, 0.11, 0.20, 0.33, 0.39\}$, 5 hashes, estimate $5 / 0.4 = 12.5$ users.
3. Intersection: only $0.05$ is in both, estimate $1 / 0.4 = 2.5$ users saw the campaign on both servers.

With 4 hashes per sketch the error is huge; at Druid's default size of 16,384 it is under 1%. Intersections are noisier than unions, because they rest on the few hashes the two sets share; DataSketches' own material says intersection error is worse than union error but can be "orders of magnitude better" than computing $|A| + |B| - |A \cup B|$ from separate counts ([Rhodes, Jan 2026](https://datasketches.apache.org/docs/pdf/ThreePowerfulSketches_13Jan2026.pdf)).

**Tuple sketches** attach a value (a sum, min or max) to each kept hash, so one sketch answers "distinct users, and their total spend" with the same set algebra ([Spark docs](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html)).

### Frequencies: Count-Min and Heavy Hitters

*Count-Min is a small grid of counters hashed by row; it overestimates every count by a bounded amount and merges by plain addition. Heavy-hitter summaries keep only the likely-frequent keys.*

**Construction.** Choose an error $\varepsilon$ and failure probability $\delta$. Build a $d \times w$ array of counters with $w = \lceil e/\varepsilon \rceil$ and $d = \lceil \ln(1/\delta) \rceil$, and $d$ pairwise-independent hash functions. To add $c$ to item $i$, add $c$ to `count[j, h_j(i)]` in every row. To query, take the minimum over rows ([Cormode and Muthukrishnan](https://www.cs.tufts.edu/~nr/cs257/archive/graham-cormode/count-min.pdf)).

$$
a_i \;\le\; \hat{a}_i \;\le\; a_i + \varepsilon \lVert a \rVert_1 \quad \text{with probability at least } 1 - \delta
$$

**In plain English:** collisions only ever add to a counter, so every row overestimates; the minimum row is the one with the least collision noise. The noise is at most a fraction $\varepsilon$ of the whole stream, so the sketch is accurate for frequent items and useless for rare ones.

**Worked example.** A cache tier wants per-key request counts to spot hot keys.

- $\varepsilon = 0.001$, $\delta = 0.01$ gives $w = \lceil 2.718 / 0.001 \rceil = 2{,}719$ and $d = \lceil \ln 100 \rceil = 5$: 13,595 counters, about 54 KB at 4 bytes each.
- After $N = 10$ million requests, any key's estimate is at most 10,000 too high, with 99% confidence.
- A key with 200,000 requests (2% of traffic) reads between 200,000 and 210,000: clearly hot. A key with 50 requests may read up to 10,050: Count-Min cannot tell it from noise.

**Merge.** Two Count-Min sketches with the same $w$, $d$ and hash functions merge by adding the arrays cell by cell. The result is exactly the sketch of the combined stream, because the sketch is a linear function of the counts.

**Heavy hitters.** To list the top keys, not just count a given one, use a counter-based summary. Misra-Gries and Space-Saving keep $O(1/\varepsilon)$ (key, count) pairs; they merge by adding matching counters, subtracting the $(k+1)$-th largest and dropping non-positive ones ([Agarwal et al.](https://cse.hkust.edu.hk/~yike/pods12-mergeable.pdf)). This is what Spark's `approx_top_k` family and Redis's `TOPK` do, and what [[In-Network Computing|NetCache]] approximates in a switch with a Count-Min plus a Bloom filter.

### Quantiles: KLL, t-digest and DDSketch

*Quantile sketches differ in what "1% error" means. Rank-error sketches (KLL) can be badly wrong on long-tailed latency; relative-error sketches (DDSketch, exponential histograms) guarantee the returned value is within a percentage of the true one.*

**Rank error (KLL).** KLL keeps a hierarchy of buffers; when one fills, it sorts and keeps every other item at random, promoting them to the next level with double weight. It uses $O\!\left(\frac{1}{\varepsilon}\log\log\frac{1}{\delta}\right)$ space, with a matching lower bound ([Karnin, Lang, Liberty](https://arxiv.org/abs/1603.05346v2)). The guarantee is on rank: the returned p99 is some sample whose true rank is within $\pm\varepsilon N$ of the 99th percentile. Spark's default $k = 200$ gives about 1.65% rank error; BigQuery's KLL default precision is 1,000, about $\pm n/1000$ ranks ([Spark](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html), [BigQuery](https://docs.cloud.google.com/bigquery/docs/sketches)).

**Why rank error hurts on latency.** On a long tail, the 98.5th and 99th percentiles can be 50 ms and 400 ms. A 1.65% rank error at p99 can therefore return a value off by a factor of several. DDSketch's authors make exactly this point against GK and t-digest ([Masson et al.](https://www.vldb.org/pvldb/vol12/p2195-masson.pdf)).

**Tail-weighted rank error (t-digest).** t-digest clusters values into centroids that are small near $q = 0$ and $q = 1$ and large in the middle, so its error is relative to $\max(q, 1-q)$: very accurate at p99.9, looser at the median ([Dunning and Ertl, 2019](https://arxiv.org/abs/1902.04023)). Digests merge by combining and re-clustering centroids, but DDSketch's paper classes t-digest as only one-way mergeable in its formal sense.

**Relative error (DDSketch).** Fix $\alpha$ and let $\gamma = \frac{1+\alpha}{1-\alpha}$. Put value $x$ in bucket $i = \lceil \log_\gamma x \rceil$, which covers $(\gamma^{i-1}, \gamma^i]$, and report $\frac{2\gamma^i}{\gamma+1}$ for that bucket ([Masson et al.](https://www.vldb.org/pvldb/vol12/p2195-masson.pdf)).

$$
\left| \hat{x}_q - x_q \right| \le \alpha \, x_q
$$

**In plain English:** buckets grow geometrically, so every bucket is about $2\alpha$ wide relative to its own values. Whatever value is at the requested quantile, the answer is within $\alpha$ of it.

**Worked example.** $\alpha = 1\%$ gives $\gamma = 1.0202$.

| Latency | Bucket $\lceil \log_\gamma x \rceil$ | Reported value |
|---|---|---|
| 100 ms | 231 | 100.49 ms |
| 101 ms | 231 | 100.49 ms |
| 1,000 ms | 346 | 1,002.4 ms |

Both 100 ms and 101 ms come back as 100.49 ms, within 1% of each. Bucket boundaries depend only on $\gamma$, so two hosts' sketches merge by adding counts per bucket index. The paper reports that 2,048 buckets at $\alpha = 1\%$ cover 80 microseconds to one year, and merges take about 10 µs or less.

**Exponential histograms in metrics.** Prometheus native histograms and OpenTelemetry exponential histograms use the same idea: bucket boundaries at powers of $2^{2^{-n}}$ for a schema (OpenTelemetry: scale) $n$ from $-4$ to $8$. Schema $n+1$ has twice the resolution of $n$, so two histograms with different schemas merge by coarsening the finer one to the common schema ([Prometheus spec](https://prometheus.io/docs/specs/native_histograms/)). This is the fix for the "average of p99s" error in [[Tail Latency and Hedging]]; how these histograms are bounded, shipped and stored is in [[Metrics Pipelines and Histograms]].

### Shipping Sketches Between Nodes

*The distributed pattern is always the same: sketch locally, ship the sketch, merge centrally or up a tree, query the merged sketch. What differs is whether the merge tolerates duplicates and whether parameters match.*

```mermaid
flowchart LR
    subgraph Shards
        S1["Shard 1: build sketch"]
        S2["Shard 2: build sketch"]
        S3["Shard 3: build sketch"]
    end
    S1 -->|"KB, not rows"| A1["Aggregator: merge"]
    S2 --> A1
    S3 -->|"KB, not rows"| A2["Aggregator: merge"]
    A1 --> R["Root: merge, then estimate"]
    A2 --> R
    R --> Q["Answer: distinct count, p99, top-k"]
    R --> St[("Store merged sketch per hour/day")]
    St -->|"merge 7 daily sketches"| W["Weekly answer without rescanning"]
```

| Sketch | Merge operation | Idempotent? | What must match |
|---|---|---|---|
| HyperLogLog / HLL++ | Register-wise max | Yes | Hash, precision (or downsample) |
| Theta | Min threshold, union of kept hashes | Yes | Hash seed; result size is the smaller $k$ |
| Count-Min | Cell-wise add | No | $w$, $d$, hash functions |
| Misra-Gries / Space-Saving | Add counters, then trim | No | Number of counters |
| KLL | Combine buffers level by level, compact | No | Nothing strict; result uses the merge's $k$ |
| DDSketch / exponential histogram | Add bucket counts | No | $\gamma$ or schema (coarsen to match) |

The idempotence column is the one distributed systems care about. HLL and theta merges are join-semilattice operations like a state-based [[CRDTs|CRDT]]: if a [[Gossip and Membership|gossip]] round or a retried message delivers the same sketch twice, nothing changes. Count-Min, KLL and DDSketch merges are additive, so a duplicate delivery double-counts; they need the exactly-once machinery of [[Stream Processing]] or a deduplicated [[Logs and Streaming|log]].

Where systems put this:

- **Re-aggregation without rescans.** BigQuery's guidance is to store daily HLL++ sketches and merge seven of them for a weekly distinct count, because "true distinct counts can't be rolled up" ([BigQuery](https://docs.cloud.google.com/bigquery/docs/sketches)). This is the sketch version of [[Materialized Views and Derived Data]].
- **Ingestion-time rollup.** Druid's `thetaSketch` aggregator stores a sketch per row of a rolled-up segment and unions them at query time; query size must be at least the ingestion size, which defaults to 16,384 ([Druid docs](https://druid.apache.org/docs/latest/development/extensions-core/datasketches-theta)).
- **Table statistics.** Iceberg's Puffin files hold `apache-datasketches-theta-v1` blobs, compact theta sketches of a column's values with an optional `ndv` (number of distinct values) property, for query planners ([Puffin spec](https://iceberg.apache.org/puffin-spec/); see [[Lakehouse Table Formats]]).
- **Cross-engine exchange.** BigQuery's HLL++ sketches can be built in Dataflow, Spark or ZetaSketch and read back in GoogleSQL ([BigQuery](https://docs.cloud.google.com/bigquery/docs/sketches)); Databricks says its Spark sketches are "interoperable with other systems in the Apache DataSketches ecosystem" ([Databricks, Apr 2026](https://www.databricks.com/blog/approximate-answers-exact-decisions-new-sketch-functions-analytics)).
- **Working-set sizing.** Neon estimates a database's working set with a timestamped HyperLogLog to size its cache ([[Serverless Databases]]).

## ***Where It Is Now***
---
*As of December 2026, sketches are ordinary SQL functions in every major engine, DataSketches' binary formats are the common currency, and mergeable exponential histograms have replaced fixed buckets in metrics. Research has moved to smaller registers, tighter tail bounds and adversarial robustness.*

| Date | What changed |
|---|---|
| Jan 29, 2026 | Snowflake made its Apache DataSketches functions generally available ([release note](https://docs.snowflake.com/release-notes/2026/other/2026-01-29-datasketches-functions-ga)). |
| Jan 2026 | DataSketches' Lee Rhodes presented the Theta to Tuple to Frequent Distinct Tuples progression, a multi-dimensional sketch queried repeatedly after one scan ([slides](https://datasketches.apache.org/docs/pdf/ThreePowerfulSketches_13Jan2026.pdf)). |
| Spark 4.1 line (patch 4.1.4 out by Oct 27, 2026) | Spark 4.1 added theta sketch support, KLL quantile functions and `approx_top_k` (accumulate, combine, estimate), and upgraded datasketches-java to 6.2.0 ([release notes](https://spark.apache.org/releases/spark-release-4.1.0.html)). Spark 4.2 docs also list tuple sketches ([docs](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html)). |
| Apr 29, 2026 | Databricks announced KLL, theta, tuple and top-k functions, quoting KLL's 1 to 2% typical error and millisecond dashboard merges ([blog](https://www.databricks.com/blog/approximate-answers-exact-decisions-new-sketch-functions-analytics)). |
| Jul 2026 | A probabilistic re-analysis of HyperLogLog gave explicit, non-asymptotic exponential tail bounds and a one-sided confidence interval, useful for alarms on unusually high cardinality ([arXiv 2607.22063](https://arxiv.org/pdf/2607.22063)). |
| Sep 11, 2026 | Kubernetes 1.37 turned native histograms for its own latency metrics on by default (beta), after alpha in 1.36 ([Kubernetes blog](https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/)). |
| Since Prometheus 3.8 | Native histograms are a stable Prometheus feature; scraping them still needs `scrape_native_histograms` ([spec](https://prometheus.io/docs/specs/native_histograms/)). |

The longer-running state of play:

- **Redis 8** (GA May 1, 2025) ships Bloom, cuckoo, Count-Min, top-k and t-digest in the open-source server alongside HyperLogLog ([Redis](https://redis.io/blog/redis-8-ga/)).
- **Space keeps shrinking.** UltraLogLog (PVLDB 2024) and ExaLogLog are drop-in HLL alternatives with 24 to 43% less space for the same error ([UltraLogLog](https://arxiv.org/abs/2308.16862v4), [ExaLogLog](https://arxiv.org/abs/2402.13726v2)). None of the engine docs read for this note (Spark, BigQuery, Druid, Redis) offer them yet; switching would mean a new register layout that cannot merge with years of stored HLL sketches.
- **Two HLL formats coexist.** Google's HLL++ (BigQuery, ZetaSketch, Dataflow) and DataSketches' HLL (Spark's `hll_sketch_*`, Druid, Snowflake) are separate binary families. Inside each family sketches move between engines; the docs read for this note describe no conversion between the two.

## ***Trade-offs & Open Problems***
---
*Sketches trade exactness for size and mergeability. The costs show up as error you must explain to users, formats you must keep compatible forever, and inputs an adversary can choose.*

- **Which error do you want?** Rank error (KLL) suits "the median order size"; relative value error (DDSketch, exponential histograms) suits latency SLOs. Count-Min's error is a fraction of the whole stream, so it is only meaningful for heavy items.
- **Intersections are expensive.** HLL has no good intersection; inclusion-exclusion over HLL counts amplifies error. Theta sketches support intersection and difference, but the error grows as the overlap shrinks ([Rhodes](https://datasketches.apache.org/docs/pdf/ThreePowerfulSketches_13Jan2026.pdf)).
- **No deletes.** HLL and theta sketches cannot remove items. BigQuery notes that HLL++ sketches "don't support deleting values" ([BigQuery](https://docs.cloud.google.com/bigquery/docs/sketches)). For GDPR erasure or retractions in [[Change Data Capture|CDC]] streams, you rebuild from source or keep sketches per partition small enough to rebuild.
- **Formats are forever.** Stored sketches must merge with sketches written years later. Changing hash seed, precision or algorithm (HLL to UltraLogLog) means a migration of every stored sketch, the same problem as [[Online Schema Change]].
- **Adversarial inputs.** Paterson and Raynal showed that an attacker who knows the internals and can choose which inputs get recorded can make HLL's estimate "exponentially smaller than the true cardinality," for both the original algorithm and the Ertl variant used in Redis; they also give a simple modification that provably prevents it ([ePrint 2021/1139, EuroS&P 2022](https://eprint.iacr.org/2021/1139)). Robust streaming constructions and the wider attack class are in [[Adversarial Inputs to Data Structures]]. Keyed or secret hashes help, but they make sketches unmergeable across parties who do not share the key.
- **Duplicate delivery.** Additive merges (Count-Min, KLL, DDSketch) double-count on retry. HLL and theta do not. Pick the sketch or the delivery guarantee together.
- **Explaining approximate numbers.** A dashboard showing 1,000,317 users when finance's exact query says 1,003,902 costs trust. Show error bars, or keep exact counts where the number is contractual.
- **Open questions.** Whether engines will adopt the newer register formats; how to compose sketches with differential privacy; mergeable quantile sketches with both small size and relative-error guarantees under bounded memory (DDSketch's bucket cap can drop accuracy for the lowest quantiles).

## ***Resources***
---
*Primary papers first, then the systems documentation that shows how each sketch is stored and merged in practice.*

**Papers**
- Flajolet, Fusy, Gandouet, Meunier, [HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm](https://dmtcs.episciences.org/3545/pdf), AofA 2007.
- Heule, Nunkesser, Hall, [HyperLogLog in Practice](https://research.google/pubs/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/), EDBT 2013 ([summary](https://blog.acolyer.org/2016/03/17/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/)).
- Cormode, Muthukrishnan, [An Improved Data Stream Summary: The Count-Min Sketch and its Applications](https://www.cs.tufts.edu/~nr/cs257/archive/graham-cormode/count-min.pdf).
- Agarwal, Cormode, Huang, Phillips, Wei, Yi, [Mergeable Summaries](https://cse.hkust.edu.hk/~yike/pods12-mergeable.pdf), PODS 2012.
- Dasgupta, Lang, Rhodes, Thaler, [A Framework for Estimating Stream Expression Cardinalities](https://arxiv.org/pdf/1510.01455), ICDT 2016.
- Karnin, Lang, Liberty, [Optimal Quantile Approximation in Streams](https://arxiv.org/abs/1603.05346v2), 2016.
- Dunning, Ertl, [Computing Extremely Accurate Quantiles Using t-Digests](https://arxiv.org/abs/1902.04023), 2019.
- Masson, Rim, Lee, [DDSketch](https://www.vldb.org/pvldb/vol12/p2195-masson.pdf), PVLDB 12, 2019.
- Ertl, [UltraLogLog](https://arxiv.org/abs/2308.16862v4) (PVLDB 17, 2024) and [ExaLogLog](https://arxiv.org/abs/2402.13726v2).
- Paterson, Raynal, [HyperLogLog: Exponentially Bad in Adversarial Settings](https://eprint.iacr.org/2021/1139).
- [HyperLogLog for probabilists](https://arxiv.org/pdf/2607.22063), arXiv, July 2026.

**Systems**
- [antirez: Redis new data structure, the HyperLogLog](https://www.antirez.com/news/75); [Redis HyperLogLog docs](https://redis.io/docs/data-types/hyperloglogs); [Redis 8 GA](https://redis.io/blog/redis-8-ga/).
- [BigQuery sketches](https://docs.cloud.google.com/bigquery/docs/sketches).
- [Spark sketch-based approximate functions](https://spark.apache.org/docs/4.2.0/sql-ref-sketch-aggregates.html); [Spark 4.1.0 release notes](https://spark.apache.org/releases/spark-release-4.1.0.html); [Databricks sketch functions](https://www.databricks.com/blog/approximate-answers-exact-decisions-new-sketch-functions-analytics).
- [Snowflake DataSketches GA](https://docs.snowflake.com/release-notes/2026/other/2026-01-29-datasketches-functions-ga).
- [Iceberg Puffin spec](https://iceberg.apache.org/puffin-spec/); [Druid theta sketch module](https://druid.apache.org/docs/latest/development/extensions-core/datasketches-theta).
- [Apache DataSketches top-level announcement](https://blogsarchive.apache.org/foundation/entry/the-apache-software-foundation-announces72); [Three Powerful Sketches (Jan 2026)](https://datasketches.apache.org/docs/pdf/ThreePowerfulSketches_13Jan2026.pdf).
- [Prometheus native histograms spec](https://prometheus.io/docs/specs/native_histograms/); [Kubernetes 1.37 native histograms beta](https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/).

## ***Related Notes***
---
*Neighbouring summaries, and the systems that compute partial results on many nodes and combine them.*

- [[Bloom and Range Filters]] — The set-membership member of the family: one-sided "maybe here" summaries.
- [[Set Reconciliation]] — IBLTs and minisketch: sketches whose difference reveals what two replicas disagree on.
- [[CRDTs]] — The same merge algebra; HLL and theta merges are semilattice joins.
- [[In-Network Computing]] — Count-Min and Bloom filters in switch memory for hot-key detection.
- [[Hot Keys and Cache Stampedes]] — Space-Saving and top-k counters for finding hot keys.
- [[Tail Latency and Hedging]] — Why percentiles must be merged as sketches, and live percentile sketches for hedging delays.
- [[Materialized Views and Derived Data]] — Storing sketches as re-aggregatable partial results.
- [[Stream Processing]] — Windowed approximate aggregates and the exactly-once delivery additive merges need.
- [[Lakehouse Table Formats]] — Iceberg Puffin files and their theta-sketch column statistics.
- [[Serverless Databases]] — Neon's HyperLogLog working-set estimate.
- [[Gossip and Membership]] — Idempotent merges survive duplicate gossip rounds.
- [[Partitioning]] — Why every scan produces partial results that must be combined.
- [[Performance Regression Detection]] — Comparing latency distributions across builds, where mergeable histograms help.
- [[Metrics Pipelines and Histograms]] — Native and exponential histograms in Prometheus and OpenTelemetry pipelines.
- [[Adversarial Inputs to Data Structures]] — The HLL attack alongside hash flooding, and robust streaming via sketch switching and differential privacy.
