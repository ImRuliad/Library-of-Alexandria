---
tags:
  - distributed-systems
  - rate-limiting
  - token-bucket
  - gcra
  - quotas
  - overload
  - infrastructure
status: draft
sources:
  - https://en.wikipedia.org/wiki/Leaky_bucket
  - https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm
  - https://www.rfc-editor.org/rfc/rfc2697.html
  - https://www.rfc-editor.org/rfc/rfc6585.html
  - https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/
  - https://www.cs.princeton.edu/courses/archive/fall12/cos561/papers/drl-sigcomm07.pdf
  - https://brandur.org/rate-limiting
  - https://stripe.com/blog/rate-limiters
  - https://docs.stripe.com/rate-limits
  - https://blog.cloudflare.com/counting-things-a-lot-of-different-things/
  - https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/
  - https://github.com/codemartial/doorman/blob/master/doc/design.md
  - https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems
  - https://monzo.com/blog/enabling-horizontal-autoscaling-with-co-operative-distributed-rate-limiting
  - https://letsencrypt.org/2025/01/30/scaling-rate-limits/
  - https://databricks.com/blog/high-performance-ratelimiting-databricks
  - https://www.uber.com/blog/ubers-rate-limiting-system/
  - https://openai.com/index/beyond-rate-limits
  - https://www.infoq.com/news/2026/02/uber-openai-rate-limiting
  - https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter
  - https://redis.io/docs/latest/develop/use-cases/rate-limiter/
  - https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
  - https://platform.claude.com/docs/en/api/rate-limits
  - https://www.scs.stanford.edu/26wi-cs244c/proj/dag_sched_agent.pdf
  - https://arxiv.org/abs/2602.11741
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Rate, Burst and the Arrival Curve|Rate, Burst and the Arrival Curve]]
    - [[#Policing Versus Shaping|Policing Versus Shaping]]
    - [[#Rate Limits Versus Load Shedding|Rate Limits Versus Load Shedding]]
    - [[#Rate Limits Versus Concurrency Limits|Rate Limits Versus Concurrency Limits]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Fixed Windows|Fixed Windows]]
    - [[#Sliding Logs and Sliding Counters|Sliding Logs and Sliding Counters]]
    - [[#Token Bucket|Token Bucket]]
    - [[#GCRA, One Timestamp per Key|GCRA, One Timestamp per Key]]
    - [[#Choosing an Algorithm|Choosing an Algorithm]]
    - [[#Making It Distributed|Making It Distributed]]
    - [[#Variable-Cost Requests|Variable-Cost Requests]]
    - [[#Telling the Client|Telling the Client]]
    - [[#The Client's Side|The Client's Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A rate limiter decides, per key, whether one more request fits inside a promised rate and burst. The algorithms are small; the hard parts are counting across many servers, pricing requests that cost different amounts, and telling clients how to back off.*

- **What it is:** a per-key budget (per account, API key, IP, route or tenant) that admits a request only if it fits a rate $r$ and a burst $b$. It is a contract about one client, not a reading of the server's health. That second job belongs to load shedding in [[Reliability Patterns]].
- **The algorithms:** fixed windows (cheap, but allow 2× bursts at window edges), sliding logs (exact, but store every timestamp), sliding counters (two counters, about 0.003% wrong at Cloudflare), token buckets (rate plus burst, the industry default) and GCRA (a token bucket stored as one timestamp).
- **Distributed is the real problem:** a central store (Redis) adds a network hop to every request; dividing the quota by server count breaks under skew; production systems in 2025 to 2026 moved to local decisions plus periodic sync (Databricks, Uber, Monzo, Cloudflare Workers) and accept a few percent of overshoot.
- **Cost, not count:** modern limits charge per unit of work: GitHub's points, Stripe's concurrency limits, LLM APIs' input and output tokens with cache reads exempt, and ramp limits on how fast usage may grow.
- **The contract with the client:** HTTP 429 with `Retry-After`; the IETF `RateLimit` and `RateLimit-Policy` header draft reached version 12 in November 2026 and is still a working-group draft. Clients should run their own token bucket and back off with jitter.

## ***The Problem***
---
*Shared services have finite capacity and many callers. Without per-caller budgets, one buggy script or one big customer can use the capacity everyone else needs.*

A service sized for its normal mix of callers fails when one caller's demand jumps. Amazon's Builders' Library puts the case plainly: tenants' loads are usually uncorrelated, so a sudden spike usually comes from one tenant, and the fair response is to reject that tenant's unplanned excess rather than "failing some number of requests across all tenants" ([Yanacek, AWS, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)). Autoscaling does not remove the need: non-serverless capacity takes minutes to add, and a spike can arrive in seconds.

Rate limits answer four different needs at once, and confusing them causes most design mistakes:

| Need | Example | What the limit protects |
|---|---|---|
| Abuse and cost control | Unauthenticated GitHub calls at 60 per hour per IP | The provider's money and capacity |
| Fairness between tenants | Stripe's 100 requests/s per account in live mode | Other customers' latency |
| Protecting a fragile dependency | Doorman limiting queries to a MySQL shard | A backend that cannot scale quickly |
| Commercial tiers | LLM API tiers with tokens per minute | The product's pricing |

Sources: [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Stripe](https://docs.stripe.com/rate-limits), [Doorman design](https://github.com/codemartial/doorman/blob/master/doc/design.md), [Anthropic](https://platform.claude.com/docs/en/api/rate-limits).

The engineering problem then has three parts. **Accuracy:** admit what the contract allows and nothing more, even at window edges. **Cost:** the check runs on every request, so it must add microseconds, not a cross-zone round trip. **Distribution:** the same key's requests land on many servers in many regions, and the limit is global.

## ***Foundations***
---
*Four ideas make the rest readable: the rate-plus-burst envelope, the difference between dropping and delaying, the difference between per-client limits and server-health shedding, and the link between a rate and the number of requests in flight.*

### Rate, Burst and the Arrival Curve
---
*Every bucket algorithm enforces the same promise: over any interval, a key gets at most a fixed burst plus the rate times the interval's length.*

The token bucket's contract is an *arrival curve*. With refill rate $r$ and capacity $b$, the requests $A(s, s+t)$ admitted in any window of length $t$ satisfy

$$
A(s, s+t) \le b + r\,t \quad \text{for all } s,\ t \ge 0
$$

*In words:* a client can always send a burst of up to $b$ at once, and after that, no faster than $r$ on average. A window-based limit of "$L$ per $W$" is a different, weaker promise: it bounds what happens inside each fixed window but says nothing about windows that straddle a boundary.

*Worked example:* with $r = 10$ requests/s and $b = 20$, an idle client can send 20 requests instantly. Over the next 3 seconds it can send at most $20 + 10 \times 3 = 50$ in total, so after the burst it gets about 10 more per second. A client that spreads evenly at 10/s never notices the limit.

### Policing Versus Shaping
---
*A limiter can reject the excess (policing) or hold it until it fits (shaping). APIs mostly police; networks, queues and clients often shape.*

The leaky bucket has two readings ([Wikipedia: Leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket)):

- **As a meter:** a counter that rises with each arrival and drains at a fixed rate; an arrival that would overflow it is non-conforming. As a meter, the leaky bucket is the mirror image of the token bucket (adding water is removing tokens), and with matching parameters the two classify the same traffic identically.
- **As a queue:** a FIFO in the traffic path that releases at a fixed rate. The output is smooth, with no bursts at all.

Policing returns an error immediately (HTTP 429), which keeps the server's queue short. Shaping adds delay instead of errors, which suits a client sending to someone else's API or a consumer pulling from a [[Message Queues|queue]]. The DiffServ markers of 1999 add a third option, *marking*: RFC 2697's single rate three color marker runs two token buckets, committed (size CBS) and excess (size EBS), both filled at the committed rate, and colors each packet green, yellow or red so the network can drop red first ([RFC 2697](https://www.rfc-editor.org/rfc/rfc2697.html)). Stripe's and Uber's soft limits (below) are the same idea applied to RPCs.

### Rate Limits Versus Load Shedding
---
*A rate limiter judges one caller against its own budget; a load shedder judges the whole system's state. Production systems need both, layered.*

Stripe's 2017 write-up draws the line cleanly: rate limiters cap how fast each user sends, while a load shedder "makes its decisions based on the whole state of the system" and drops low-priority work in emergencies ([Tarjan, Stripe, 2017](https://stripe.com/blog/rate-limiters)). A rate limit can reject a client while the server is idle; a load shedder can reject a well-behaved client while the server is drowning. The mechanics of shedding, priorities and goodput are in [[Reliability Patterns#Load Shedding and Priorities|Reliability Patterns]]; admission control inside a database (CPU slots, LSM write tokens) is in [[Database Admission Control]]; dividing spare capacity fairly when everyone wants more is [[Resource Fairness]].

### Rate Limits Versus Concurrency Limits
---
*A rate counts arrivals per second; a concurrency limit counts requests in flight. Little's Law links them through latency, which is why slow requests trip concurrency limits first.*

By [[Queueing Theory for Systems|Little's Law]], requests in flight equal arrival rate times time in system:

$$
N = \lambda \cdot W
$$

*In words:* a rate limit fixes $\lambda$, but if the requests get slower, the same rate holds more requests open at once.

*Worked example (our arithmetic on Stripe's published limits):* Stripe allows 100 requests/s and 50 concurrent requests per account in live mode ([Stripe docs](https://docs.stripe.com/rate-limits)). At 100 requests/s with 0.2 s latency the client holds $100 \times 0.2 = 20$ open, well within 50. If it switches to list calls with expansions that take 0.8 s, the same 100 requests/s holds 80 open and the concurrency limiter rejects them, though the rate is unchanged. Stripe notes that concurrency limits are typically hit by "long-lived or resource-intensive" requests such as lists and expansions. Concurrency limits protect the server from work that rates cannot see; adaptive versions that tune the limit from latency are covered in [[Queueing Theory for Systems]] and [[Reliability Patterns]].

## ***How We Got Here***
---
*Rate limiting began as traffic policing in ATM and IP networks, moved into web APIs in the 2000s and 2010s, and in 2025 to 2026 shifted toward cost-based, adaptive and locally enforced limits.*

```mermaid
timeline
    title Rate limiting
    1986 : Turner describes the leaky bucket as a policer
    1995 : ATM Forum UNI 3.1 specifies GCRA
    1999 : RFC 2697 and 2698 token bucket color markers
    2007 : Distributed Rate Limiting, SIGCOMM
    2012 : RFC 6585 defines HTTP 429
    2015 : Brandur popularizes GCRA for APIs, redis-cell
    2016 : Doorman, leases for global client-side limits
    2017 : Stripe's four limiters, Cloudflare sliding counters
    2025 : Let's Encrypt moves to GCRA, Databricks drops Redis
    2026 : Uber GRL, OpenAI credit waterfall, IETF headers draft 12
```

- **1986, the leaky bucket.** Jonathan Turner's "New directions in communications" (IEEE Communications Magazine 24(10), 1986) described a metering bucket that polices traffic, the first leaky bucket on record ([Wikipedia](https://en.wikipedia.org/wiki/Leaky_bucket)).
- **1995, GCRA.** The ATM Forum's UNI 3.1 and ITU-T I.371 defined the Generic Cell Rate Algorithm in two equivalent forms, virtual scheduling and a continuous-state leaky bucket. A dual GCRA (one bucket for peak rate, one for sustained rate and maximum burst) policed variable bitrate circuits ([Wikipedia: GCRA](https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm)).
- **1999, DiffServ markers.** RFC 2697 and RFC 2698 standardized token-bucket meters that mark rather than drop ([RFC 2697](https://www.rfc-editor.org/rfc/rfc2697.html)).
- **2007, global limits across sites.** Raghavan et al. asked how many limiters can enforce one global bandwidth cap. Their Flow Proportional Share held the limit across up to 490 limiters with under 3% control overhead, using gossip to exchange rates ([DRL, SIGCOMM 2007](https://www.cs.princeton.edu/courses/archive/fall12/cos561/papers/drl-sigcomm07.pdf)).
- **2012, HTTP 429.** RFC 6585 gave "too many requests" its own status code and an optional `Retry-After`, deliberately leaving how to identify and count requests to the server ([RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html)).
- **2015 to 2017, APIs adopt the network algorithms.** Brandur Leach brought GCRA to API limits, arguing that time-bucketed counters are "unforgiving" to users and wasteful for servers ([Brandur, 2015](https://brandur.org/rate-limiting)). Google's Doorman (2016) handed out capacity as leases from a hierarchy of servers ([design doc](https://github.com/codemartial/doorman/blob/master/doc/design.md)). Stripe published its four limiters and Cloudflare its sliding-counter approximation, both in 2017.
- **2025 to 2026, local and cost-based.** Let's Encrypt replaced database row counting with GCRA in Redis; Databricks, Uber and Monzo removed Redis from the hot path entirely; LLM APIs moved limits from requests to tokens and added ramp limits; OpenAI turned a hard rate limit into a waterfall that spills into paid credits (all in [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*First the single-node algorithms, from cheapest to most precise, then how to make them work across a fleet, how to charge for requests of different cost, and what the client should see and do.*

### Fixed Windows
---
*Count requests per key per clock window and reset at the boundary. One atomic increment per request, but a client can get twice the limit across a boundary.*

The simplest limiter keys a counter by (client, window start), increments it, and sets it to expire at the window's end. In Redis this is `INCR` plus `EXPIRE` ([Redis](https://redis.io/docs/latest/develop/use-cases/rate-limiter/)).

*Worked example:* a limit of 100 per minute. A client sends 100 requests at 12:00:59 and 100 more at 12:01:00. Both windows are within their limit, so 200 requests pass in about one second. Brandur's complaint runs the other way too: a client that spends the whole hour's budget in a burst must wait for the window to expire, as when he was locked out of GitHub for 51 minutes after 5,000 requests ([Brandur, 2015](https://brandur.org/rate-limiting)).

### Sliding Logs and Sliding Counters
---
*A sliding log keeps every timestamp and is exact; a sliding counter keeps two counters and interpolates. Cloudflare measured the approximation as wrong on 0.003% of requests.*

**Sliding log.** Store each request's timestamp (a Redis sorted set is the usual shape), drop entries older than the window, and admit if the count is below the limit. It is exact, but memory grows with the limit, which Cloudflare rejected for its processing and memory cost ([Cloudflare, 2017](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)). A February 2026 arXiv paper still argues for this design with Lua scripts for atomicity on Redis Cluster ([Guan, 2026](https://arxiv.org/abs/2602.11741)).

**Sliding counter.** Keep the previous and current window counts, and assume the previous window's requests were spread evenly:

$$
\text{rate} \approx c_{\text{prev}} \cdot \frac{W - e}{W} + c_{\text{curr}}
$$

where $W$ is the window length and $e$ is the time elapsed in the current window. *In words:* count the part of the previous window that still overlaps the last $W$ seconds, pro rata, plus everything so far in this one.

*Worked example (Cloudflare's):* limit 50 per minute, current minute started 15 s ago with 18 requests, previous minute had 42. Estimated rate $= 42 \times \frac{60-15}{60} + 18 = 31.5 + 18 = 49.5$, so the next request is still allowed. On 400 million requests from 270,000 sources, Cloudflare found 0.003% wrongly allowed or limited, an average 6% gap between real and estimated rate, and no false positives ([Cloudflare, 2017](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)). Its counters live in memcache per data center, use only `GET`, `SET` and `INCR`, are incremented asynchronously, and once a client is over the line a "mitigation flag" is cached in memory so later requests skip the counter.

### Token Bucket
---
*A bucket of capacity $b$ refills at rate $r$; each request takes a token. It gives exactly the rate-plus-burst contract and is the default at Stripe, AWS, Envoy, Databricks and the LLM APIs.*

Implementations do not run a refill timer. They store `(tokens, last_refill)` per key and, on each request, add $r \cdot (t - t_{\text{last}})$ tokens (capped at $b$) before deciding. Stripe runs a bucket per user in Redis ([Stripe, 2017](https://stripe.com/blog/rate-limiters)). AWS composes two buckets, one low-rate and high-burst plus one high-rate and low-burst, to bound burst size from both sides ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)). Envoy's local rate limit filter takes `max_tokens`, `tokens_per_fill` and `fill_interval`, shares one bucket across worker threads by default, and returns 429 with an `x-envoy-ratelimited` header ([Envoy docs](https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter)).

Two properties matter in practice:

- **Bursts are bounded by $b$, not by the window.** Idle time refills the bucket only up to $b$, so a client cannot bank a day's quota. Storage products learned this the hard way with burst credits ([[Multi-Tenant Storage QoS#Token Buckets and Burst Credits|Multi-Tenant Storage QoS]]).
- **The rate is advertised per minute but enforced continuously.** Anthropic notes that "60 RPM might be enforced as 1 request per second", so a burst of 60 in one second can get 429s even though the minute's total is fine ([Anthropic](https://platform.claude.com/docs/en/api/rate-limits)).

### GCRA, One Timestamp per Key
---
*GCRA is a token bucket expressed as a single "theoretical arrival time." It needs no refill process and stores one number per key, which makes it cheap and easy to update atomically.*

Parameters: the emission interval $T = 1/r$ and a tolerance $\tau$. To allow bursts of $b$ requests, set $\tau = (b - 1)\,T$. State: one timestamp, TAT. For a request arriving at time $t$ ([Wikipedia: GCRA](https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm); [Brandur, 2015](https://brandur.org/rate-limiting)):

$$
\text{allow iff } t \ge \text{TAT} - \tau, \qquad \text{then } \text{TAT} \leftarrow \max(\text{TAT}, t) + T
$$

*In words:* TAT is when the client would next be "on schedule" if it had always sent at exactly rate $r$. A request may run at most $\tau$ ahead of that schedule. Rejected requests leave TAT unchanged, and the wait until the next allowed request is $\text{TAT} - \tau - t$, which is exactly the `Retry-After` to send.

*Worked example:* $r = 5$ requests/s, so $T = 200$ ms; burst $b = 3$, so $\tau = 400$ ms. The client is idle (TAT in the past) and sends four requests at $t = 0$:

| Request | Test $t \ge \text{TAT} - \tau$ | Result | New TAT |
|---|---|---|---|
| 1 at 0 ms | TAT ≤ 0, passes | allow | 200 ms |
| 2 at 0 ms | 0 ≥ 200 − 400 | allow | 400 ms |
| 3 at 0 ms | 0 ≥ 400 − 400 | allow | 600 ms |
| 4 at 0 ms | 0 ≥ 600 − 400? no | reject, retry after 200 ms | 600 ms |
| 5 at 200 ms | 200 ≥ 600 − 400 | allow | 800 ms |

The burst of 3 passes, the fourth is told to wait 200 ms, and after that the client gets one request per 200 ms, the token bucket's behavior with one stored value. Because the algorithm reads the clock, all servers sharing a key should use one time source; Brandur suggests the store's own clock (Redis `TIME`) to avoid false positives from skew ([Brandur, 2015](https://brandur.org/rate-limiting); see [[Clock Synchronization]]).

### Choosing an Algorithm
---
*All five fit in a few lines; the choice is about memory, edge accuracy and what the store can do atomically.*

| Algorithm | State per key | Boundary behavior | Gives a retry time? | Used by |
|---|---|---|---|---|
| Fixed window | 1 counter | Up to 2× limit across an edge | Window end only | GitHub primary limits (hourly window with a reset time), Cloudflare Workers binding (10 s or 60 s periods) |
| Sliding log | One entry per request | Exact | Yes, from oldest entry | Small limits, audit-grade counting |
| Sliding counter | 2 counters | Approximate (assumes even spread) | Roughly | Cloudflare edge (2017) |
| Token bucket | Tokens + timestamp | Exact rate-plus-burst | Yes | Stripe, AWS, Envoy, Databricks, Anthropic |
| GCRA | 1 timestamp | Same as token bucket | Yes, directly | Let's Encrypt, redis-cell |

Sources: [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Cloudflare Workers](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/), [Cloudflare, 2017](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/), [Let's Encrypt, 2025](https://letsencrypt.org/2025/01/30/scaling-rate-limits/), [Databricks, 2025](https://databricks.com/blog/high-performance-ratelimiting-databricks).

Cloudflare rejected the leaky bucket partly because it needed several operations that memcached could not do atomically ([Cloudflare, 2017](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)); Redis-based limiters solve the same problem with a Lua script run by `EVAL`, which makes read, decide and update one atomic step ([Redis](https://redis.io/docs/latest/develop/use-cases/rate-limiter/)).

### Making It Distributed
---
*A key's requests hit many servers. There are four ways to share one budget among them, and since 2025 the large deployments have moved from a central counter to local decisions with periodic sync.*

```mermaid
flowchart LR
    subgraph A[Central store]
        A1[Server] -->|check every request| A2[(Redis or memcache)]
    end
    subgraph B[Static split]
        B1[Server: limit divided by N]
    end
    subgraph C[Leases from a coordinator]
        C1[Server: local bucket] -->|ask for share| C2[Quota server]
        C2 -->|lease: capacity, expiry| C1
    end
    subgraph D[Report and broadcast]
        D1[Server: local decision] -->|batched counts| D2[Aggregator]
        D2 -->|drop ratio or rejections| D1
    end
```

**1. Central store.** Every check is a round trip to a shared counter, sharded by key with consistent hashing ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)). Accurate, but it puts a network hop and a dependency on every request, and a hot key becomes a hot shard ([[Hot Keys and Cache Stampedes]]). Stripe tells implementers to fail open if Redis is down ([Stripe, 2017](https://stripe.com/blog/rate-limiters)).

**2. Static split.** Give each of $N$ servers $L/N$. This assumes load spreads evenly, which round-robin balancing gives but connection-level balancing and DNS caching do not ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)). Envoy's `local_cluster_rate_limit` automates it by scaling each request's token cost by the number of cluster members ([Envoy](https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter)). Per-replica limits also break autoscaling: at Monzo, a setting like `eventsPerSecondPerReplica` raised a service's total limit every time a replica was added, so teams had to opt out of horizontal autoscaling ([Monzo, 2024](https://monzo.com/blog/enabling-horizontal-autoscaling-with-co-operative-distributed-rate-limiting)).

*Worked example (illustrative):* a 300 requests/s limit across 3 gateways gives 100 each. If connection pinning sends 80% of a client's traffic to gateway A, A rejects once that client's total passes $100 / 0.8 = 125$ requests/s, so the client gets 125 of its 300.

**3. Leases from a coordinator.** Each server enforces a local bucket whose size a quota server hands out as a lease. Doorman's clients renew leases (default 60 s lease, 16 s refresh); under overload it divides capacity by `FAIR_SHARE` (equal shares, unused share redistributed) or `PROPORTIONAL_SHARE`; and when a lease expires without renewal the client falls back to pessimistic (zero), optimistic (full request) or a configured "safe" capacity. Server state lives only in memory; a newly elected master spends up to one lease duration in "learning mode" rebuilding it from client refreshes. During rebalancing the total handed out briefly exceeded the limit, peaking at 106.05% in simulation ([Doorman design](https://github.com/codemartial/doorman/blob/master/doc/design.md)). Monzo's `service.distrate` (2024) copies the design with an EvenShare split, a 5-minute lease and 10 s polling in their example, and uses the config-read timestamp as a fencing token so a stale value cannot override a newer one ([Monzo, 2024](https://monzo.com/blog/enabling-horizontal-autoscaling-with-co-operative-distributed-rate-limiting); see [[Leases and Fencing]]).

**4. Report and broadcast.** Servers decide locally with no remote call, report counts in batches, and get back a correction. Two production versions:

```mermaid
sequenceDiagram
    participant C as Client host (mesh sidecar)
    participant Z as Zone aggregator
    participant G as Regional controller
    C->>C: admit or drop with current drop ratio p
    C->>Z: per-host RPS for each bucket (every second)
    Z->>G: zone usage
    G->>G: global RPS vs limit, p = (RPS - limit) / RPS
    G-->>Z: new drop ratios
    Z-->>C: new drop ratios (about every second)
```

- **Uber's Global Rate Limiter (Feb 2026)** has no per-request token accounting at all. Clients in the service mesh report per-host rates each second; aggregators per zone and controllers per region compute global use and push back a drop ratio $p = (\lambda - L)/\lambda$. At 1.5× the limit, about 33% of matching requests are dropped. Enforcement lags traffic by 2 to 3 seconds in short extreme bursts, and clients fail open if the control plane is unreachable ([Uber, 2026](https://www.uber.com/blog/ubers-rate-limiting-system/)).
- **Databricks (Sep 2025)** replaced an Envoy rate limit service on a single Redis with in-memory counting sharded by its auto-sharder Dicer ([[Auto-Sharding]]). Clients count allowed and rejected hits locally, report every 100 ms or so, and receive rejection data; each server gets at most one batched call per cycle instead of 500 or more. It accepts some overshoot, roughly 5% over the limit in their example, in exchange for up to 10× better tail latency ([Databricks, 2025](https://databricks.com/blog/high-performance-ratelimiting-databricks)).

The ancestor of both is DRL's *Global Random Drop*, which drops with probability proportional to the excess global demand. Raghavan et al. found it matches a central limiter in the long run but loses short-term accuracy when estimates update slowly and failed past about 50 limiters, while Flow Proportional Share, which sets each local bucket's rate from its share of flows, scaled to 490 ([DRL, SIGCOMM 2007](https://www.cs.princeton.edu/courses/archive/fall12/cos561/papers/drl-sigcomm07.pdf); gossip mechanics in [[Gossip and Membership]]).

Some systems simply give up global accuracy. Cloudflare's Workers rate limit binding keeps a separate count in each Cloudflare location, is "approximate and eventually consistent", and points users who need a strict global limit to a Durable Object instead ([Cloudflare docs](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)). Redis Enterprise offers CRDT-based Active-Active replication for multi-region limits ([Redis](https://redis.io/docs/latest/develop/use-cases/rate-limiter/); see [[CRDTs]]). This is the [[CAP and PACELC]] trade in miniature: a limiter that waits for global agreement is slow or unavailable; one that does not will sometimes admit too much.

### Variable-Cost Requests
---
*Counting requests treats a list call with expansions like a health check. Modern limits charge by estimated or measured cost, which raises the problem of charging before the cost is known.*

| System | Unit | Notes |
|---|---|---|
| GitHub secondary limits | Points: 1 for GET/HEAD/OPTIONS, 5 for POST/PATCH/PUT/DELETE | 900 points/min REST, 2,000 GraphQL; 100 concurrent; 90 s CPU per 60 s |
| Stripe | Requests, plus concurrency | 25 requests/s per endpoint by default; 50 concurrent globally |
| Anthropic API | Input and output tokens per minute | Cache reads do not count toward input tokens; output counts tokens generated, not `max_tokens` |
| Envoy | Any response header value | `apply_on_stream_done` charges after the response, e.g. from an `x-usage` header |
| AWS (Builders' Library) | Estimated cost | Charge the cheapest cost up front, then debit the true cost, letting the bucket go negative |

Sources: [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Stripe](https://docs.stripe.com/rate-limits), [Anthropic](https://platform.claude.com/docs/en/api/rate-limits), [Envoy](https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter), [Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems).

The "charge cheap, settle later" pattern is what makes LLM output limits workable: nobody knows how many tokens a response will produce until it ends. Admitting on an estimate and debiting the actual count afterward means a key can briefly overdraw, so the bucket must allow negative balances (Envoy caps the overdraft at `max_tokens`). [[Fair LLM Serving]] covers the four token meters and why fairness inside the serving engine needs more than an edge bucket.

**Ramp limits** limit the *derivative*. Anthropic's ramp limit is the organization's highest recent per-minute usage of a model plus a step; it rises as usage succeeds, caps at the rate limit, and decays after quiet periods. A sudden jump can get a 429 with error code `ramp_limit_exceeded` while under the per-minute limit, and the advice is to increase by at most one step per minute ([Anthropic](https://platform.claude.com/docs/en/api/rate-limits)). Our reading: the reason is capacity planning rather than fairness, since a serving fleet can only add replicas at some rate, and a limit on growth keeps demand within it. Monzo lists ramp-up limits as future work for the same reason ([Monzo, 2024](https://monzo.com/blog/enabling-horizontal-autoscaling-with-co-operative-distributed-rate-limiting)).

### Telling the Client
---
*The server's half of the contract is a status code, a reason and a time to come back. Headers are still vendor-specific; the IETF draft that would standardize them is at version 12.*

- **Status.** 429 means the client exceeded its quota; 503 or another 5xx means the service is overloaded regardless of who is calling. AWS uses 429 for quota and 5xx for overload, with some older services keeping 503 for compatibility ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)). Stripe's fleet load shedder returns 503 ([Stripe, 2017](https://stripe.com/blog/rate-limiters)).
- **Reason.** Stripe's `Stripe-Rate-Limited-Reason` header says which of `global-rate`, `endpoint-rate`, `global-concurrency`, `endpoint-concurrency` or `resource-specific` fired; a 429 without it is something else, such as a lock timeout ([Stripe docs](https://docs.stripe.com/rate-limits)). Anthropic distinguishes `ramp_limit_exceeded` and `enforced_spend_limit_reached` in the error body ([Anthropic](https://platform.claude.com/docs/en/api/rate-limits)).
- **When.** `Retry-After` is optional in RFC 6585 ([RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html)). GCRA computes it directly; Let's Encrypt returns it on every denial ([Let's Encrypt, 2025](https://letsencrypt.org/2025/01/30/scaling-rate-limits/)). Anthropic's spend-cap 429 never carries it, because retrying cannot help until the month resets.
- **Budget headers.** Today they are vendor prefixes: GitHub's `x-ratelimit-limit`, `-remaining`, `-used`, `-reset`, `-resource`; Anthropic's `anthropic-ratelimit-{requests,tokens,input-tokens,output-tokens}-{limit,remaining,reset}`. GitHub warns that values can differ between responses because requests are served from several regions ([GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)), which is the distributed counting problem showing through.

The IETF HTTPAPI working group's draft defines two fields ([draft-ietf-httpapi-ratelimit-headers-12, Nov 2026](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)):

```
RateLimit-Policy: burst;q=100;w=60,"daily";q=1000;w=86400
RateLimit: "burst";a=50;w=30
```

`RateLimit-Policy` advertises quotas (`q` the quota, `w` the window in seconds, `qu` the unit: requests, content bytes or concurrent requests, `pk` a partition key). `RateLimit` reports the current state (`a` the available quota, `w` the effective window, `c` the cost of this request). Earlier drafts' remaining and reset parameters (`r`, `t`) are gone. If both `RateLimit` and `Retry-After` are present, `Retry-After` wins.

### The Client's Side
---
*A rate limit is half a protocol. Clients that retry immediately turn 429s into more load; clients that pace themselves rarely see them.*

- **Back off with jitter, or wait as told.** GitHub's order: honor `retry-after`; else if remaining is 0 wait for reset; else wait at least a minute, then back off exponentially and give up after a fixed number of attempts; continuing while limited "may get your integration banned" ([GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)). Stripe recommends exponential backoff with randomness to avoid a thundering herd ([Stripe docs](https://docs.stripe.com/rate-limits)). The math of why retries multiply load is in [[Reliability Patterns#Retries with Backoff, Jitter and Budgets|Reliability Patterns]].
- **Run your own bucket.** Stripe suggests a client-side token bucket to "control traffic to Stripe at a global level" ([Stripe docs](https://docs.stripe.com/rate-limits)); Anthropic suggests spreading bulk jobs evenly and ramping one step per minute.
- **Queue instead of retrying blindly.** A winter 2026 Stanford course project put a scheduling proxy in front of a shared OpenAI key used by many agent sessions. Independent exponential backoff caused about 6× more throttle events (1,798 vs. roughly 300) than queue-based dispatch, and prioritizing sessions closest to finishing their current fan-out cut mean session time by about 34% under request-limited settings ([Yalcinkaya et al., Stanford CS244c](https://www.scs.stanford.edu/26wi-cs244c/proj/dag_sched_agent.pdf); a student project, not peer reviewed). This is the client-side half of [[Agent-Level Scheduling for LLM Workloads]].

## ***Where It Is Now***
---
*As of December 2026, the trend is away from a central counter on every request and away from hard stops: local decisions with periodic sync, soft drop ratios, cost-based units, and limits that hand off to paid credits.*

- **Uber, February 2026.** The Global Rate Limiter enforces limits for about 80 million requests/s across more than 1,100 services, replacing per-service Redis-backed token buckets that added a round trip, needed redeploys to change thresholds, and left small services unprotected. After migrating one critical service, P99.5 latency fell from several hundred ms to tens of ms, and the service absorbed a 15× surge (22K to 367K requests/s). A separate Rate Limit Configurator tunes the limits ([Uber, 2026](https://www.uber.com/blog/ubers-rate-limiting-system/); [InfoQ, Feb 2026](https://www.infoq.com/news/2026/02/uber-openai-rate-limiting)). Uber's database tier went further, replacing static limits with CoDel-based load management ([[Queueing Theory for Systems]]).
- **OpenAI, February 2026.** For Codex and Sora, a rate limit no longer ends the session: a single "decision waterfall" consumes rate-limit capacity first and then, in the same request, checks a credit balance. Debits settle asynchronously with idempotency keys so retries cannot double-charge, overshoots are refunded automatically, and per-account updates are serialized so concurrent requests cannot spend the same credits. OpenAI built it in-house because third-party metering was not real-time or reconcilable enough ([OpenAI, Feb 2026](https://openai.com/index/beyond-rate-limits)). This merges rate limiting with billing; see [[Reliability Patterns#Idempotency Tokens|idempotency tokens]].
- **Databricks, September 2025.** Redis removed from the rate-limit path; in-memory counts sharded by Dicer, batch reporting, token buckets for every limit ([Databricks, 2025](https://databricks.com/blog/high-performance-ratelimiting-databricks)).
- **Let's Encrypt, January 2025.** Moved from counting issuance rows in MariaDB to GCRA in Redis, one TAT per key: MariaDB operations fell 80% and reads of the authorizations table fell over 99%, and the store grew from about 12.6 million to over 30 million TATs when "zombie client" limits launched, with no visible slowdown ([Let's Encrypt, 2025](https://letsencrypt.org/2025/01/30/scaling-rate-limits/)).
- **LLM APIs, late 2026.** Anthropic limits requests, input tokens and output tokens per minute per model class with a continuously replenished token bucket, exempts cache reads, adds ramp limits, separate batch and fast-mode limits, and monthly spend caps per tier ([Anthropic](https://platform.claude.com/docs/en/api/rate-limits)). Gateways for agent traffic now put dual RPM and TPM buckets in front of shared keys ([Stanford CS244c project](https://www.scs.stanford.edu/26wi-cs244c/proj/dag_sched_agent.pdf)).
- **Standards.** The `RateLimit` header draft reached version 12 on 20 November 2026, still a working-group document with no intended RFC status set ([IETF datatracker](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)).
- **Proxies.** Envoy's local rate limit filter (1.41-dev docs) supports per-descriptor buckets with a bounded cache for wildcard descriptors, post-response charging, cluster-wide splitting, and an opt-in `Retry-After` ([Envoy](https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter)).

## ***Trade-offs & Open Problems***
---
*Every distributed limiter trades accuracy against latency and availability; every unit of cost trades fairness against predictability for the client.*

| Trade-off | One side | Other side |
|---|---|---|
| Accuracy vs latency | Central counter: exact, one round trip per request | Local plus sync: no hop, 5% overshoot or 2 to 3 s lag (Databricks, Uber) |
| Fail open vs fail closed | Open keeps serving when the limiter breaks (Stripe, Uber) | Closed protects the backend but turns a limiter outage into a full outage |
| Hard vs soft limits | Hard 429 at the quota is predictable | Drop ratios and credit waterfalls degrade gracefully but are harder to reason about |
| Request vs cost units | Requests are easy to explain | Tokens, points and CPU seconds are fairer but unknowable before the request runs |
| Static vs adaptive limits | Static numbers are auditable | Adaptive limits follow capacity but can oscillate ([[Reconciliation and Control Loops]]) |
| Burst size | Large $b$ forgives bursty clients | Large $b$ lets many clients burst at once and defeats the limit ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)) |

Open problems:

- **Choosing the key.** Cloudflare advises against IP addresses and countries as keys because many users share them ([Cloudflare docs](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)); per-account keys miss abuse spread across many accounts; per-replica keys break autoscaling (Monzo). High-cardinality keys need sketches such as counting Bloom filters or heavy-hitter detection to bound memory ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)).
- **Setting the number.** Limits are usually set once and drift away from both capacity and customer growth. Stripe's advice is to dark-launch each limiter and watch what it would block before enforcing ([Stripe, 2017](https://stripe.com/blog/rate-limiters)); Uber now tunes limits automatically. How to set limits that track capacity without the oscillation of a control loop is open.
- **Rate limits are not work-conserving.** A tenant can be rejected while the server is idle. [[Resource Fairness]] records VTC's requests-per-minute baseline losing over half its throughput compared with fair queuing. Borrowing unused capacity helps, but borrowed capacity must be returned quickly when its owner needs it.
- **Agents change the traffic shape.** Agent sessions fan out many parallel calls and block on the slowest; a per-key bucket treats them like independent requests. Scheduling under someone else's limit is barely studied ([[Agent-Level Scheduling for LLM Workloads]]).
- **Measuring correctness.** Few systems publish false-positive and false-negative rates. AWS checks by logging throttle decisions per request and comparing them with fleet-wide rates offline ([Yanacek, 2020](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems)); Cloudflare's 0.003% (2017) is still the most cited number.

## ***Resources***
---
*Primary sources first, then explainers and current provider documentation.*

**Papers and standards**
- Turner, New directions in communications (or which way to the information age?), IEEE Communications Magazine 24(10): 8 to 15, 1986 (cited via [Wikipedia](https://en.wikipedia.org/wiki/Leaky_bucket); not read directly).
- Raghavan et al., [Cloud Control with Distributed Rate Limiting](https://www.cs.princeton.edu/courses/archive/fall12/cos561/papers/drl-sigcomm07.pdf), SIGCOMM 2007.
- [RFC 2697: A Single Rate Three Color Marker](https://www.rfc-editor.org/rfc/rfc2697.html), 1999.
- [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html) (429), 2012.
- [draft-ietf-httpapi-ratelimit-headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/), version 12, Nov 2026.
- Guan, [Designing Scalable Rate Limiting Systems](https://arxiv.org/abs/2602.11741), arXiv, Feb 2026 (Redis sorted-set sliding windows).
- Yalcinkaya, Henriksson, De, [DAG-Aware Request Scheduling for LLM Agent Workloads Under External Rate Limits](https://www.scs.stanford.edu/26wi-cs244c/proj/dag_sched_agent.pdf), Stanford CS244c project, 2026.

**Engineering write-ups**
- Tarjan, [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters), Stripe, 2017.
- Desgats, [How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/), Cloudflare, 2017.
- Visser and Szopa, [Doorman design](https://github.com/codemartial/doorman/blob/master/doc/design.md), Google/YouTube.
- Yanacek, [Fairness in multi-tenant systems](https://builder.aws.com/content/3Eupj3d2bo4fEvlzYbICMZNhQ3B/fairness-in-multi-tenant-systems), Amazon Builders' Library, 2020.
- [Enabling horizontal autoscaling with co-operative distributed rate limiting](https://monzo.com/blog/enabling-horizontal-autoscaling-with-co-operative-distributed-rate-limiting), Monzo, 2024.
- [Scaling rate limits](https://letsencrypt.org/2025/01/30/scaling-rate-limits/), Let's Encrypt, 2025.
- [High Performance Ratelimiting at Databricks](https://databricks.com/blog/high-performance-ratelimiting-databricks), 2025.
- Liao, Gutal, Sheth, [Uber's rate limiting system](https://www.uber.com/blog/ubers-rate-limiting-system/), Feb 2026.
- Cohen, [Beyond rate limits](https://openai.com/index/beyond-rate-limits), OpenAI, Feb 2026; [InfoQ summary of both](https://www.infoq.com/news/2026/02/uber-openai-rate-limiting).

**Explainers**
- Leach, [Rate Limiting, Cells, and GCRA](https://brandur.org/rate-limiting), 2015.
- [Generic cell rate algorithm](https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm) and [Leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket), Wikipedia.
- [Redis rate limiter use case](https://redis.io/docs/latest/develop/use-cases/rate-limiter/).

**Provider documentation (read December 2026)**
- [Stripe rate limits](https://docs.stripe.com/rate-limits), [GitHub REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Anthropic API rate limits](https://platform.claude.com/docs/en/api/rate-limits), [Cloudflare Workers rate limit binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/), [Envoy local rate limit filter](https://envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/local_rate_limit_filter).

## ***Related Notes***
---
*Rate limiting is the per-client edge of overload control; these notes cover the server-side edge, the fairness theory and the places where buckets reappear.*

- [[Reliability Patterns]] — Load shedding, retries, retry budgets and circuit breakers, the server-health side of overload.
- [[Database Admission Control]] — Admission inside the database: CPU slots, LSM write tokens, Request Units.
- [[Resource Fairness]] — Max-min fairness, fair queuing and Kubernetes API Priority and Fairness, for when limits should share rather than cap.
- [[Queueing Theory for Systems]] — Little's Law linking rate and concurrency limits; CoDel and adaptive concurrency limits.
- [[Fair LLM Serving]] — Token meters, edge token buckets and fair scheduling inside LLM serving engines.
- [[Agent-Level Scheduling for LLM Workloads]] — Scheduling agent fan-out under provider rate limits.
- [[Multi-Tenant Storage QoS]] — Burst credits, IOPS caps and token buckets in storage.
- [[Partitioning]] — DynamoDB's per-partition token buckets and global admission control.
- [[Serverless Databases]] — Per-tenant CPU token buckets in a shared KV layer.
- [[Auto-Sharding]] — Dicer, which shards Databricks' in-memory rate-limit counters.
- [[Hot Keys and Cache Stampedes]] — Why one hot key overloads a central counter shard.
- [[Leases and Fencing]] — Doorman's capacity leases and Monzo's fencing timestamp.
- [[Gossip and Membership]] — How DRL's limiters exchange rate estimates.
- [[Clock Synchronization]] — Why GCRA wants one clock per key.
- [[CRDTs]] — Counters that merge across regions without coordination.
- [[CAP and PACELC]] — Exact global limits versus available local ones.
- [[Zonal Isolation and Cell-Based Architecture]] — Cells, which bound blast radius structurally where quotas bound it per tenant.
- [[Tail Latency and Hedging]] — Throttling hedged and retried requests.
- [[Reconciliation and Control Loops]] — Rate-limited workqueues and the oscillation risk of adaptive limits.
- [[HTTP]] — Status codes, including 429.
- [[LLM Serving]] — The serving systems behind token-based API limits.
- [[Adversarial Inputs to Data Structures]] — Hash tables and sketches keyed by the clients they police, and how to keep them from being flooded.
