---
tags:
  - distributed-systems
  - health-checks
  - outlier-detection
  - load-balancing
  - reliability
  - infrastructure
status: draft
sources:
  - https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks
  - https://www.usenix.org/publications/loginonline/why-health-check-sidewalk
  - https://envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/health_checking
  - https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto
  - https://www.envoyproxy.io/docs/envoy/v1.38.4/_sources/intro/arch_overview/upstream/outlier.rst.txt
  - https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold
  - https://www.envoyproxy.io/docs/envoy/v1.39.0/_sources/version_history/v1.38/v1.38.0.rst.txt
  - https://github.com/grpc/proposal/blob/master/A50-xds-outlier-detection.md
  - https://github.com/grpc/proposal/blob/master/A91-outlier-detection-metrics.md
  - https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html
  - https://aws.amazon.com/blogs/networking-and-content-delivery/using-load-balancer-target-group-health-thresholds-to-improve-availability
  - https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-problems.html
  - https://aws.amazon.com/about-aws/whats-new/2013/02/11/announcing-dns-failover-for-route-53
  - https://aws.amazon.com/message/101925
  - https://surfingcomplexity.blog/2025/10/25/quick-thoughts-on-the-recent-aws-outage/
  - https://sre.google/sre-book/load-balancing-datacenter/
  - https://kubernetes.io/docs/concepts/workloads/pods/probes/
  - https://www.kubernetes.dev/resources/keps/1669/
  - https://www.cncf.io/blog/2017/09/13/cncf-hosts-envoy/
  - https://azure.status.microsoft/status/history
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Health Is a Judgment, Not a Fact|Health Is a Judgment, Not a Fact]]
    - [[#Four Kinds of Check|Four Kinds of Check]]
    - [[#Active and Passive|Active and Passive]]
    - [[#Thresholds and Hysteresis|Thresholds and Hysteresis]]
    - [[#The Floor|The Floor]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Active Health Checking|Active Health Checking]]
    - [[#Passive Outlier Ejection|Passive Outlier Ejection]]
    - [[#Degraded, a Third State|Degraded, a Third State]]
    - [[#Draining and Lame Duck|Draining and Lame Duck]]
    - [[#Capacity Floors in Practice|Capacity Floors in Practice]]
    - [[#Which Check Feeds Which Decision|Which Check Feeds Which Decision]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Health checks decide which servers are allowed to receive traffic. They are the most common way a fleet routes around a bad server, and one of the most common ways a fleet takes itself offline, because a check that fails for a shared reason fails everywhere at once.*

- **What it is:** a load balancer, proxy, DNS service or orchestrator probes servers (active checks) or watches real traffic (passive checks, "outlier detection") and removes the ones that look bad from the eligible set.
- **The core danger:** a false positive that is *correlated* across servers. A shared dependency blips, every server's deep check fails, and the balancer removes the whole fleet. AWS's Builders' Library puts it as: "trouble arises when the health check fails for a non-critical reason and when that failure is correlated across servers" ([AWS, 2019](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks)).
- **The core defence is a floor:** never let health checks shrink the set below some size. Envoy ignores health once fewer than 50% of hosts are available (the **panic threshold**) and by default ejects at most 10% of hosts for outliers; AWS load balancers and Route 53 **fail open** when everything looks unhealthy; Netflix Eureka stops expiring instances when heartbeats drop sharply (see [[Service Discovery]]).
- **The newest defence is a speed limit:** after the October 2025 us-east-1 outage, where flapping health checks repeatedly pulled Network Load Balancer nodes out of DNS, AWS said it is "adding a velocity control mechanism to limit the capacity a single NLB can remove" ([AWS](https://aws.amazon.com/message/101925)).
- **Where it is now (Dec 2026):** Envoy 1.38 (Apr 2026) added passive *degraded* detection, a soft middle state between healthy and ejected; Azure's Sep 30, 2026 gateway incident added a second recent case of instances "marked healthy" before they were ready; the rule of thumb is unchanged since 2019: let balancers use cheap local checks, keep dependency checks for monitoring, and fail open when the whole fleet looks sick.

## ***The Problem***
---
*A health check is a control signal: it moves traffic, restarts processes and triggers failovers. A control signal that is wrong in the same way on every server does more damage than no signal at all.*

Every [[Load Balancing|load balancer]] and [[Service Discovery|discovery system]] answers "who should get this request?" from a list of eligible servers. Health checking maintains that list. It has to catch two different failures:

- **Missed failures (false negatives).** A server that answers its health check and fails real requests stays in rotation. Worse, a server returning fast errors can look *less* loaded and attract more traffic. Google's SRE book calls this "sinkholing": a broken task "might start serving 100% errors," and because errors return quickly, least-loaded balancing sends it more ([Google SRE book](https://sre.google/sre-book/load-balancing-datacenter/)). The Builders' Library describes the same bug: servers that rendered blank error pages did not know they were unhealthy, and their speed drew extra traffic ([AWS](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks)). This is the territory of [[Gray and Fail-Slow Failures]].
- **False alarms (false positives).** A healthy server fails its check, so it is removed. One false alarm is cheap. Many at once are an outage: the remaining servers take the whole load, overload, fail *their* checks, and are removed too. Laura Nolan calls the balancer in that state a "laser of death," aiming all traffic at whoever still passes ([Nolan, ;login: 2022](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk)).

The second failure is the one that makes outages. AWS us-east-1, October 20, 2025: the NLB health checking subsystem brought new EC2 instances into service "while the network state for those instances had not yet fully propagated," so checks failed on healthy nodes, then passed, then failed. That "caused NLB nodes and backend targets to be removed from DNS, only to be returned to service when the next health check succeeded," the extra load degraded the health check subsystem itself, and delayed checks triggered automatic Availability Zone failover. Engineers disabled automatic failover at 9:36 AM PDT and re-enabled it at 2:09 PM ([AWS](https://aws.amazon.com/message/101925)).

So the design problem is not "detect failure." It is: **remove bad servers quickly, without ever letting a shared mistake remove the fleet.**

## ***Foundations***
---
*Four ideas carry the whole topic: health is an inference, checks differ by how deep they look, active probes and passive observation see different things, and every removal mechanism needs a floor under it.*

### Health Is a Judgment, Not a Fact

A checker cannot tell a dead server from a slow one or from a broken network path between them; that is the asynchronous model in [[Failure Models]]. Every health verdict is a guess from timeouts and responses, which is why failure detectors such as phi accrual report a *suspicion level* instead of a yes or no and let each consumer pick its own threshold (see [[Gossip and Membership]]). Health checking in load balancers is the same problem with a different consumer: the verdict feeds a routing table instead of a membership list.

Two consequences follow:

- **The checker is part of the system.** A checker that is overloaded, partitioned, or itself misconfigured produces verdicts about *itself*. In October 2025 the alternating results "increased the load on the health check subsystem, causing it to degrade" ([AWS](https://aws.amazon.com/message/101925)).
- **Checks cost capacity.** Health checking scales as clients times servers. Nolan notes "it is not unheard of for a double-digit percentage of resource usage for a service to be related to health checking," and recommends tracking that share ([Nolan](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk)).

### Four Kinds of Check

David Yanacek's Builders' Library article sorts checks by how much they test ([AWS, Dec 2019](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks)):

| Kind | What it tests | Catches | Risk |
|---|---|---|---|
| **Liveness** | "the basic connectivity to a service and the presence of a server process" | Crashed process, dead host | Misses a server that is up but useless |
| **Local health** | Resources the server does not share with peers (disk, local daemons, ability to write logs) | Full disks, broken local config | Still misses bugs that only real requests hit |
| **Dependency health** | "the ability of an application to interact with its adjacent systems" | Bad credentials, a broken deploy, a lost connection to a database | **Correlated false positives**: one shared dependency failing fails every server's check |
| **Anomaly detection** | Whether a server "is behaving oddly compared to its peers" | Gray failures, bad hardware, slow servers | Needs a fleet of peers; fails when many servers are bad at once |

The deeper the check, the more it catches and the more likely its failures are correlated. That is the central trade-off of the topic.

### Active and Passive

| | Active checks | Passive checks (outlier detection) |
|---|---|---|
| **Signal** | Synthetic probe (HTTP path, gRPC health call, TCP connect, Redis PING) | Results of real requests: errors, resets, timeouts |
| **Works with no traffic** | Yes | No; needs request volume |
| **Sees what users see** | Only what the probe exercises | Yes, by definition |
| **Cost** | Probe traffic, clients times servers | Free; piggybacks on traffic |
| **Typical action** | Mark unhealthy after $U$ failures, healthy after $H$ successes | Eject for a growing time, capped share of hosts |

Envoy runs both and makes them interact: "a successful active health check unejects the host and clears all outlier detection counters," which can bring a host back too early if the probe does not exercise real traffic; `successful_active_health_check_uneject_host: false` turns that off ([Envoy](https://www.envoyproxy.io/docs/envoy/v1.38.4/_sources/intro/arch_overview/upstream/outlier.rst.txt)).

### Thresholds and Hysteresis

Checks run at an interval $I$ and flip state only after several results in a row: $U$ consecutive failures to mark unhealthy, $H$ consecutive successes to mark healthy again.

$$
T_{\text{down}} \approx U \cdot I, \qquad T_{\text{up}} \approx H \cdot I, \qquad H > U
$$

*In words:* it takes about $U$ intervals to notice a failure and about $H$ intervals to trust a recovery. Making $H$ larger than $U$ is deliberate hysteresis: quick to remove, slow to return, so a server that recovers for a moment does not bounce back in and out.

**Worked example (AWS ALB defaults, my arithmetic).** An Application Load Balancer target group defaults to $I = 30$ s for instance targets, $U = 2$ and $H = 5$ ([AWS ELB docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)):

- A server that dies is removed after about $2 \times 30 = 60$ s (less if a check lands just after the failure).
- A server that recovers returns after about $5 \times 30 = 150$ s.
- A check that strictly alternates fail, pass, fail, pass never reaches 2 failures in a row, so the server is never removed. A pattern of fail, fail, pass, fail, fail, pass removes it and never brings it back, because it never gets 5 passes in a row.

So thresholds absorb some flapping but not all, and they cannot help when the flapping comes from the checker or the network path rather than the server, which is what happened at AWS in 2025.

### The Floor

Every removal mechanism needs a rule that stops it when the result would be absurd. Writing $N$ for the number of registered servers and $E$ for the eligible ones:

$$
\frac{|E|}{N} < p \;\Rightarrow\; \text{ignore health and route to all } N \quad(\text{or to none, if configured})
$$

*In words:* if health checks say fewer than a fraction $p$ of servers are fine, the checks are more likely wrong than the fleet, or the survivors could not carry the load anyway, so stop trusting them. Envoy's default $p$ is 50% ([Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold)); AWS load balancers and Route 53 effectively use "all servers unhealthy" as the trigger (details in [[#Capacity Floors in Practice|Capacity Floors in Practice]]).

A second kind of floor limits the *rate* of removal instead of the level: at most $v \cdot N$ removals in any window $W$. That is the "velocity control" AWS promised after October 2025, and what Meta's FBAR repair system does by rate-limiting how many servers it repairs at once so enough capacity stays online (see [[Fleet Health and Hardware Screening]]).

## ***How We Got Here***
---
*Health checking grew from load balancer probes into a layered system of active probes, passive ejection and floors, and each layer was added after a failure of the one before.*

```mermaid
timeline
    title Health checking milestones
    2004 : Phi accrual failure detector
    2013 : Route 53 DNS failover with health checks
    2016 : Envoy open-sourced with outlier detection : Google SRE book describes lame duck and sinkholing
    2019 : AWS Builders' Library on implementing health checks
    2022 : gRPC A50 outlier detection : Nolan on health checks as control signals
    2023 : ALB and NLB target group health thresholds : Kubernetes proxies to terminating endpoints (v1.28)
    2025 : AWS us-east-1 NLB health check flapping
    2026 : Envoy 1.38 passive degraded detection : Azure gateways marked healthy too early
```

| When | Step | Why it mattered |
|---|---|---|
| 2004 | Phi accrual failure detector: suspicion as a number, not a verdict ([[Gossip and Membership]]) | Separated *detecting* from *deciding*; each consumer picks its own threshold |
| Feb 2013 | Route 53 adds DNS failover driven by health checks ([AWS](https://aws.amazon.com/about-aws/whats-new/2013/02/11/announcing-dns-failover-for-route-53)) | Health checks start moving traffic between whole sites, not just hosts |
| Sep 2016 | Lyft open-sources Envoy; outlier detection is among its headline load-balancing features ([CNCF, 2017](https://www.cncf.io/blog/2017/09/13/cncf-hosts-envoy/)) | Passive ejection and a panic threshold reach every service mesh built on Envoy |
| 2016 | Google SRE book: lame duck state, client-side active-request limits, sinkholing ([Google](https://sre.google/sre-book/load-balancing-datacenter/)) | Servers *tell* clients they are leaving instead of being discovered dead |
| Dec 2019 | Builders' Library sorts checks into liveness, local, dependency and anomaly; recommends fail open ([AWS](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks)) | The standard argument against deep checks in balancers |
| Jan 2022 | gRPC A50 brings Envoy-style outlier detection to proxyless gRPC ([gRPC](https://github.com/grpc/proposal/blob/master/A50-xds-outlier-detection.md)) | Ejection moves into client libraries |
| Dec 2022 | Nolan's ";login:" column: health checks as an orchestration signal, the "laser of death," checks that kill warm hosts ([USENIX](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk)) | Frames health checking as a system-level hazard |
| 2023 | Target group health thresholds: minimum healthy count or percentage, then DNS failover or fail-open routing ([AWS, Jun 2023](https://aws.amazon.com/blogs/networking-and-content-delivery/using-load-balancer-target-group-health-thresholds-to-improve-availability)); Kubernetes v1.28 makes kube-proxy fall back to terminating Pods ([KEP-1669](https://www.kubernetes.dev/resources/keps/1669/)) | Floors become configurable products |
| Oct 2025 | NLB health check flapping removes healthy capacity in us-east-1; AWS promises a velocity control ([AWS](https://aws.amazon.com/message/101925)) | Floors on *rate*, not only level |
| Apr 2026 | Envoy 1.38: passive degraded detection ([Envoy](https://www.envoyproxy.io/docs/envoy/v1.39.0/_sources/version_history/v1.38/v1.38.0.rst.txt)) | A soft state between healthy and ejected |

## ***How It Works***
---
*A modern data plane stacks four mechanisms: active probes, passive ejection, a degraded middle state and graceful draining, with caps and floors over all of them so no single signal can empty the set.*

```mermaid
flowchart LR
    A["Active probes"] --> V["Per-host verdict<br/>(thresholds, backoff)"]
    P["Passive: real request results"] --> V
    S["Self-report: lame duck,<br/>degraded header"] --> V
    V --> C{"Cap: ejected share<br/>and removal rate OK?"}
    C -- "no" --> K["Keep host in rotation"]
    C -- "yes" --> F{"Floor: eligible share<br/>above panic threshold?"}
    K --> F
    F -- "yes" --> E["Route to eligible hosts"]
    F -- "no" --> O["Fail open: route to all<br/>(or fail closed: to none)"]
```

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Healthy: H consecutive passes
    Healthy --> Unhealthy: U consecutive active failures
    Unhealthy --> Healthy: H consecutive passes
    Healthy --> Ejected: outlier and under max ejection share
    Ejected --> Healthy: ejection time ends or active check passes
    Healthy --> Degraded: degraded header or passive degraded signal
    Degraded --> Healthy: degradation period ends
    Healthy --> Draining: lame duck or readiness false at shutdown
    Draining --> [*]
```

### Active Health Checking

Envoy supports HTTP, gRPC, L3/L4, Redis and Thrift checks (a Redis check sends PING and expects PONG) and pairs them with endpoint discovery: "Active health checking and the EDS service discovery type go hand in hand" ([Envoy](https://envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/health_checking)). Three details matter at scale:

- **Fast exit.** A server can answer with `x-envoy-immediate-health-check-fail`; Envoy then marks the host failed at once and stops balancing to it. This is how a server announces its own shutdown without waiting for $U$ failures.
- **Caching.** In "pass through with caching" mode the health check filter forwards a check to the local service and caches the answer for a while. Envoy calls it "the recommended mode of operation when operating a large mesh"; the price is "an eventually consistent view of the health state" (ibid.). It directly attacks Nolan's clients-times-servers cost.
- **Event logs.** Envoy can log every ejection and addition as a `HealthCheckEvent`, and AWS load balancers return reason codes such as `Target.Timeout` or `Target.ResponseCodeMismatch`, with `Elb.*` codes for load-balancer-side causes and `Target.*` codes for target-side ones ([AWS ELB docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)). Without them, "why was this host removed?" is unanswerable during an incident.

Kubernetes splits the same idea into three probes ([Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)):

| Probe | On failure | Use for |
|---|---|---|
| Startup | Kill the container; liveness and readiness wait until it passes | Slow initialization |
| Liveness | Restart the container | "unrecoverable application failure, for example a deadlock" |
| Readiness | Remove the Pod's IP from all matching Services' EndpointSlices; no restart | Not ready yet, temporarily overloaded, dependency missing |

The docs warn that "incorrect implementation of liveness probes can lead to cascading failures": containers restarting under high load and more work landing on the survivors. Nolan calls the general pattern the "killer health check": automation that replaces instances failing a dependency check throws away warm, healthy hosts ([Nolan](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk)). The Kubernetes docs put dependency checks in **readiness**, never liveness: "the readiness probe additionally checks that each required back-end service is available" ([Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)).

### Passive Outlier Ejection

Envoy's outlier detector watches real traffic and ejects hosts that look worse than their peers or worse than a fixed bar ([Envoy proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto); [Envoy overview](https://www.envoyproxy.io/docs/envoy/v1.38.4/_sources/intro/arch_overview/upstream/outlier.rst.txt)):

| Detector | Ejects when | Default |
|---|---|---|
| Consecutive 5xx | $n$ errors in a row (local and upstream errors both count unless split) | 5 |
| Consecutive gateway failure | $n$ 502, 503 or 504 responses (or local failures) in a row | 5 |
| Success rate | Host's success rate below $\mu - k\sigma$ of the cluster | $k = 1.9$; needs 5 hosts with 100 requests each per interval |
| Failure percentage | Host's failure rate at or above a fixed bar | 85%; needs 5 hosts with 50 requests each |

The guard rails are what make it safe:

- **Capped share.** `max_ejection_percent` defaults to **10%**: "If the number of ejected hosts is above the threshold, the host is not ejected." `always_eject_one_host` lets small clusters eject one anyway.
- **Growing ejection time.** Each ejection lasts the base time times the number of ejections in a row, capped:

$$
t_{\text{eject}}(n) = \min\big(n \cdot t_{\text{base}},\; t_{\max}\big), \qquad t_{\text{base}} = 30\text{ s},\; t_{\max} = 300\text{ s}
$$

*In words:* a host that keeps getting ejected stays out longer each time, up to five minutes; the multiplier shrinks again while it behaves. With defaults, the first ejection is 30 s, the third 90 s, the tenth and later 300 s.

**Worked example: the success-rate test and where it breaks (illustrative numbers, my arithmetic, population standard deviation).** Ten hosts each serve at least 100 requests in a 10 s interval.

- *One bad host.* Nine at 99.5% success, one at 90%. Then $\mu = 98.55$, $\sigma \approx 2.85$, threshold $= 98.55 - 1.9 \times 2.85 \approx 93.1$. The 90% host is below it and is ejected; 1 of 10 is exactly the 10% cap.
- *Three bad hosts.* Seven at 99.5%, three at 90%. Now $\mu = 96.65$, $\sigma \approx 4.35$, threshold $\approx 88.4$. **No host is ejected**: the bad hosts pulled the mean down and the spread up enough to hide themselves. The failure-percentage detector does not catch them either, since a 10% failure rate is far below the 85% default. And even if both caught them, the 10% cap would allow only one ejection.

That is by design: outlier detection is for the rare bad host. When a large share of the fleet is bad, the problem is probably shared (a deploy, a dependency, a zone), and ejecting is the wrong response. It is also why outlier detection is a poor tool for [[Gray and Fail-Slow Failures]] that hit many machines at once.

**gRPC.** gRPC's A50 design puts an `outlier_detection` policy above the balancing policy and ejects by making an endpoint's subchannel report `TRANSIENT_FAILURE` to its child, so connections are not torn down. It supports only success rate and failure percentage, since the consecutive-error detectors depend on HTTP/1.1 status codes gRPC does not expose, and its `max_ejection_percent` "Defaults to 10% but will eject at least one address regardless of the value" ([gRPC A50](https://github.com/grpc/proposal/blob/master/A50-xds-outlier-detection.md)). A50 describes no panic-threshold equivalent; the cap is the only floor in that design.

### Degraded, a Third State

Binary health forces a choice between "full traffic" and "none." Envoy has a middle state. With HTTP active checks, a host can return `x-envoy-degraded` to say it is degraded ([Envoy](https://envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/health_checking)). Since Envoy 1.38.0 (April 23, 2026), outlier detection can also mark hosts degraded passively: "Degraded hosts are deprioritized in load balancing but remain in rotation (not ejected)" ([Envoy 1.38.0](https://www.envoyproxy.io/docs/envoy/v1.39.0/_sources/version_history/v1.38/v1.38.0.rst.txt)). The degraded state clears with the same backoff as ejection: base time times the number of times marked degraded, capped by the maximum ([Envoy proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto)).

A degraded state is a softer answer to the false-positive problem: if the verdict is wrong, the host still carries some load, and if it is right, users mostly avoid it. It is a coarse version of the weighted, server-reported load that [[Load Balancing]] and [[Tail Latency and Hedging]] use.

### Draining and Lame Duck

The cleanest removal is one the server asks for. Google's balancers distinguish three states: healthy, refusing connections, and **lame duck**, where the task "is listening on its port and can serve, but is explicitly asking clients to stop sending requests." On shutdown the task enters lame duck, clients send new requests elsewhere, in-flight requests finish, and only then does the process exit ([Google SRE book](https://sre.google/sre-book/load-balancing-datacenter/)). Idle clients learn of it through periodic health checks.

Kubernetes reaches the same place in two steps. A failed readiness probe removes a Pod from its Services' endpoints without restarting it. During a rollout, Pods that are terminating but still ready keep serving as a fallback: since Kubernetes v1.28, if every endpoint in scope is terminating, "all traffic should be sent to terminating Pods that are still Ready." kube-proxy prefers ready, non-terminating endpoints first, and terminating Pods that fail readiness get no traffic even if they are all that is left ([KEP-1669](https://www.kubernetes.dev/resources/keps/1669/)). That fallback is a small capacity floor built into the proxy.

Draining connects to [[Safe Configuration Rollout]]: a rollout that replaces every instance in seconds can outrun eventually consistent discovery, so clients still hold addresses of instances that are gone (Nolan). It also connects to [[Service Discovery]], whose staleness window $T_{\text{detect}} + T_{\text{propagate}} + T_{\text{cache}}$ is exactly how long a drained instance keeps getting traffic.

### Capacity Floors in Practice

| System | Floor | What happens below it |
|---|---|---|
| **Envoy panic threshold** | 50% of hosts available (healthy or degraded), per priority level | Ignore health; balance across all hosts, or none if configured to fail traffic. A threshold of 0% disables panic, so an all-unhealthy cluster returns "503 - no healthy upstream" ([Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold)) |
| **Envoy / gRPC outlier cap** | At most 10% of hosts ejected by default | Further outliers stay in rotation |
| **AWS ALB / NLB** | All targets unhealthy in all enabled zones | "the load balancer fails open": traffic to all targets "regardless of their health status" ([AWS ELB docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)) |
| **Target group health thresholds** | Configurable minimum healthy count (default 1) or percentage | DNS failover (Route 53 drops that zone's load balancer IP) or routing failover (fail open to all registered targets) ([AWS, Jun 2023](https://aws.amazon.com/blogs/networking-and-content-delivery/using-load-balancer-target-group-health-thresholds-to-improve-availability)) |
| **Route 53** | All records in a group unhealthy | "the Route 53 algorithm reverts to considering all records healthy" and still answers, instead of returning no answer or NXDOMAIN ([Route 53 docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-problems.html)) |
| **Eureka self-preservation** | Renewals below 85% of expected | Stop expiring instances (see [[Service Discovery]]) |
| **kube-proxy** | No ready, non-terminating endpoints | Use ready terminating endpoints ([KEP-1669](https://www.kubernetes.dev/resources/keps/1669/)) |
| **AWS NLB (promised Oct 2025)** | Rate of capacity removal | "limit the capacity a single NLB can remove" when health check failures cause zone failover ([AWS](https://aws.amazon.com/message/101925)) |

Route 53 also shows a floor for the *checker*: health checkers in many regions report to every DNS location, and "each Route 53 location considers an endpoint healthy when only a portion of reachable health checkers consider it healthy," so a partition that cuts some checkers off does not by itself mark endpoints down ([Route 53 docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-problems.html)). The checker fleet itself runs in constant-work mode, sending fixed-size status tables every few seconds (see [[Reconciliation and Control Loops]]).

**Worked example: why the panic threshold exists (illustrative numbers, my arithmetic).** Ten hosts serve 1,000 requests per second, 100 each; each host saturates at 150.

1. A shared dependency blips and 6 hosts fail their checks. Only 40% are healthy.
2. *Without a floor:* the 4 survivors get 250 each, well past 150. Latency climbs, their checks time out, they are removed. Zero hosts, full outage, and it lasts until the dependency recovers *and* $H$ consecutive passes accumulate on enough hosts (150 s at ALB defaults).
3. *With Envoy's 50% panic threshold:* 40% is below it, so Envoy routes across all 10 again, 100 each. If the 6 were false positives, nothing user-visible happens. If they really are broken, about 60% of requests fail, which is bad but recoverable, and the 4 good hosts stay up instead of collapsing.

The floor trades a guaranteed total outage for a possible partial one. That is the same reasoning as Route 53's mode of last resort: "if the remaining endpoints are unable to handle the additional load and they fail, Route 53 reverts to distributing requests to all three endpoints" ([Route 53 docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-problems.html)).

### Which Check Feeds Which Decision

The Builders' Library rule, which the Kubernetes docs and Nolan echo:

- **Balancers and work producers** (load balancers, queue pollers) use liveness and local checks.
- **Monitoring** uses dependency checks and anomaly detection, where a human or a slower, rate-limited system acts on them.
- **Automation acting on dependency checks** should "stop directing traffic to a single bad server but keep allowing traffic if the entire fleet appears to be having trouble."
- **Servers protect their checks.** "Especially in overload conditions, it is important for servers to prioritize their health checks over their regular work," with resources set aside for them ([AWS](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks)). Otherwise overload looks like death and triggers removal, the loop in the worked example above.
- **Deployment systems** *should* use dependency checks, because "when a deployment system isn't configured to test against a dependency health check, it doesn't realize that it is pushing a bad deployment" (ibid.). This is the health gate in [[Safe Configuration Rollout]].

Nolan adds an operational rule: have a ready process for "quickly disabling your health checking" during major outages, since health checking can hold a system in a [[Reliability Patterns#Metastable Failures|metastable failure]] ([Nolan](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk)). AWS did exactly that on October 20, 2025, by turning off automatic health check failover from 9:36 AM to 2:09 PM PDT, about four and a half hours.

## ***Where It Is Now***
---
*As of December 2026 the mechanisms are mature and widely shipped; the recent work is about softer states, rate limits on removal, better visibility, and the recurring failure of declaring an instance healthy before it really is.*

- **Removal rate limits.** AWS's October 2025 report committed to a velocity control on how much capacity a single NLB can remove ([AWS](https://aws.amazon.com/message/101925)). Lorin Hochstein's comment on it: "this is yet another increase in automation complexity with the goal of improving reliability," and "adding automation complexity to improve reliability always involves a trade-off" ([Hochstein, Oct 2025](https://surfingcomplexity.blog/2025/10/25/quick-thoughts-on-the-recent-aws-outage/)). I found no public AWS announcement saying the control has shipped.
- **Soft states.** Envoy 1.38.0 (Apr 23, 2026) added passive degraded detection: hosts are deprioritized but kept in rotation ([Envoy](https://www.envoyproxy.io/docs/envoy/v1.39.0/_sources/version_history/v1.38/v1.38.0.rst.txt)). The same release fixed a race where active health checks could start before the upstream TLS secrets they needed had arrived (ibid.), a small instance of a checker failing for its own reasons.
- **"Healthy" too early is the recurring bug.** In AWS's 2025 event, checks ran on instances whose network state had not propagated. On Sep 30, 2026, Azure network gateway instances "were marked healthy before their configuration and routing state had been fully restored," so a resumed OS update moved to their redundant partners too soon (PIR 7Q30-010, [Azure status history](https://azure.status.microsoft/status/history); details in [[Safe Configuration Rollout]]). In both, the check answered "is the process up?" when the decision needed "is this instance ready to carry traffic?"
- **Visibility.** gRPC's A91 proposal adds `grpc.lb.outlier_detection.ejections_enforced` and `ejections_unenforced` counters (the second counts outliers left in rotation by the ejection cap or enforcement percentage), aiming for "parity where appropriate" with Envoy's outlier metrics; it was last updated March 5, 2025 and is still marked "In Review" with no implementation listed ([gRPC A91](https://github.com/grpc/proposal/blob/master/A91-outlier-detection-metrics.md)).
- **Theory.** The June 2026 work on metastable *faults* (cycles of individually stable components that push each other into failure), summarized in [[Reliability Patterns]], is a natural frame for health check loops: checker load, removal and overload feed each other in exactly such a cycle.

## ***Trade-offs & Open Problems***
---
*Every knob here trades speed of removing a bad server against the risk of removing good ones, and the right setting depends on whether failures in your fleet tend to be independent or shared.*

| Choice | Gain | Cost |
|---|---|---|
| Deep (dependency) checks in the balancer | Catch broken deploys and lost dependencies | One shared blip removes everyone |
| Shallow checks in the balancer | Failures stay independent | Miss servers that are up but useless; need passive detection too |
| Low $U$, short interval | Fast removal | More false positives, more check traffic |
| High $H$ | Stable, no bouncing | Slow return of recovered capacity after an outage |
| Fail open (panic, ELB, Route 53) | No self-inflicted total outage | Sends some traffic to truly dead servers |
| Fail closed (panic 0%, "no healthy upstream") | Never sends to known-bad hosts | A checker bug becomes an outage |
| Outlier ejection cap (10%) | Bounded damage from bad verdicts | Misses widespread partial failures |
| Liveness restarts | Clear deadlocks | Restart storms under load; lose warm caches |
| Health check caching | Cuts clients-times-servers cost | Stale health for the cache period |

**Open problems.**

- **Choosing the floor.** A fixed 50% panic threshold or "all unhealthy" trigger knows nothing about demand. The right floor is "enough capacity to carry current load," which changes hourly; [[Service Discovery]] notes the same conflict for discovery systems, where a safe minimum slows the draining of a truly dead fleet.
- **Telling shared from independent failure.** The policies above all guess: many failures at once means "probably shared, don't act." Faster, more explicit answers would ask whether the failing checks share a dependency, a zone (see [[Zonal Isolation and Cell-Based Architecture]]), a recent change, or the checker itself.
- **Ready versus alive.** AWS 2025 and Azure 2026 both marked instances healthy before their network or routing state was ready. Readiness that depends on state propagating elsewhere (routes, network programming, routing metadata in [[Cluster Metadata and Routing]]) is hard to probe from the instance itself.
- **Checkers as a failure domain.** Health checking systems have their own load, partitions and config; when they degrade, their verdicts degrade. Constant-work designs and Route 53's "a portion of checkers" rule are partial answers.
- **Many partial failures at once.** The worked example shows success-rate detection hiding a 30% bad minority. Gray failures across many hosts (bad firmware, a noisy neighbor class) need fleet-level comparison against history, not just against peers; see [[Gray and Fail-Slow Failures]] and [[Fleet Health and Hardware Screening]].
- **Testing the floors.** A panic threshold or fail-open path runs only during the worst incidents, so it is rarely exercised. [[Fault Injection and Chaos Engineering]] that fails health checks fleet-wide, not one host at a time, is the way to find out whether the floor works.

## ***Resources***
---
*The Builders' Library article and Nolan's column are the best two readings; Envoy's docs are the reference implementation of every mechanism here.*

**Practice and analysis**
- [Implementing health checks](https://builder.aws.com/content/3Ev53O39izHCtWLzp4XU6t8PC1O/implementing-health-checks): David Yanacek, AWS Builders' Library, Dec 2019. The four kinds of check, fail open, prioritizing checks.
- [Why Health Check The Sidewalk?](https://www.usenix.org/publications/loginonline/why-health-check-sidewalk): Laura Nolan, USENIX ;login:, Dec 2022. Health checks as control signals; laser of death; killer health checks; cost at scale.
- [Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/): Google SRE book, ch. 20. Lame duck, active-request limits, sinkholing.
- [Quick thoughts on the recent AWS outage](https://surfingcomplexity.blog/2025/10/25/quick-thoughts-on-the-recent-aws-outage/): Lorin Hochstein, Oct 2025.

**Reference docs**
- Envoy: [health checking](https://envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/health_checking), [outlier detection overview](https://www.envoyproxy.io/docs/envoy/v1.38.4/_sources/intro/arch_overview/upstream/outlier.rst.txt), [outlier detection proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto), [panic threshold](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/panic_threshold), [1.38.0 release notes](https://www.envoyproxy.io/docs/envoy/v1.39.0/_sources/version_history/v1.38/v1.38.0.rst.txt)
- gRPC: [A50, xDS outlier detection](https://github.com/grpc/proposal/blob/master/A50-xds-outlier-detection.md) (Jan 2022), [A91, outlier detection metrics](https://github.com/grpc/proposal/blob/master/A91-outlier-detection-metrics.md) (in review, Mar 2025)
- AWS: [ALB target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html), [target group health thresholds](https://aws.amazon.com/blogs/networking-and-content-delivery/using-load-balancer-target-group-health-thresholds-to-improve-availability) (Jun 2023), [How Route 53 averts failover problems](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-problems.html), [Route 53 DNS failover launch](https://aws.amazon.com/about-aws/whats-new/2013/02/11/announcing-dns-failover-for-route-53) (Feb 2013)
- Kubernetes: [Liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/), [KEP-1669 proxy terminating endpoints](https://www.kubernetes.dev/resources/keps/1669/)

**Incidents**
- [AWS, DynamoDB and EC2 us-east-1 post-event summary (Oct 2025)](https://aws.amazon.com/message/101925): the NLB health check section.
- [Azure status history](https://azure.status.microsoft/status/history): PIR 7Q30-010, network gateways, Sep 30, 2026.

## ***Related Notes***
---
*Health checking sits between failure detection, discovery and load balancing; these notes cover the neighbours.*

- [[Service Discovery]] — Where health verdicts are published; Eureka self-preservation; the staleness window.
- [[Load Balancing]] — The balancing algorithms that consume the eligible set.
- [[Gray and Fail-Slow Failures]] — Servers that pass health checks and still hurt; peer-comparison detectors.
- [[Reliability Patterns]] — Metastable failures, load shedding and the October 2025 congestive collapse.
- [[Failure Models]] — Why "healthy" is an inference, not a fact.
- [[Gossip and Membership]] — Phi accrual and SWIM: the same problem for membership.
- [[Safe Configuration Rollout]] — Health-gated rollouts and the Azure gateways marked healthy too early.
- [[Fleet Health and Hardware Screening]] — Node health checks, quarantine and rate-limited repair.
- [[Zonal Isolation and Cell-Based Architecture]] — Zone failover, which health checks trigger.
- [[Cluster Metadata and Routing]] — Routing state that must propagate before an instance is really ready.
- [[Reconciliation and Control Loops]] — Constant-work health check aggregation in Route 53.
- [[Tail Latency and Hedging]] — Load-aware replica selection, the soft alternative to ejection.
- [[Queueing Theory for Systems]] — Why the survivors' latency explodes when capacity is removed.
- [[Fault Injection and Chaos Engineering]] — Testing fleet-wide health check failure and the floors.
- [[Rate Limiting]] — Envoy's other data-plane protections.
