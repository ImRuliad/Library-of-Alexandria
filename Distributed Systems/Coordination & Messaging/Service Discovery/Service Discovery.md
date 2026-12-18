---
tags:
  - distributed-systems
  - service-discovery
  - load-balancing
  - dns
  - xds
  - service-mesh
  - coordination
status: draft
sources:
  - https://www.rfc-editor.org/rfc/rfc1034
  - https://www.rfc-editor.org/rfc/rfc2782.txt
  - https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html
  - https://research.google.com/pubs/archive/43438.pdf
  - https://nerds.airbnb.com/smartstack-service-discovery-cloud/
  - https://github.com/Netflix/eureka/wiki/Understanding-Eureka-Peer-to-Peer-Communication
  - https://developer.hashicorp.com/consul/docs/v1.22.x/architecture/control-plane
  - https://developer.hashicorp.com/consul/docs/concept
  - https://twitter.github.io/finagle/guide/ApertureLoadBalancers.html
  - https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol
  - https://groups.google.com/g/grpc-io/c/GWIH4XhIqHA
  - https://grpc.io/docs/guides/custom-backend-metrics
  - https://groups.google.com/g/grpc-io/c/p18GXTlDapM
  - https://www.usenix.org/system/files/osdi23-saokar.pdf
  - https://www.infoq.com/news/2023/09/zero-config-service-mesh-netflix
  - https://www.uber.com/en-BR/blog/better-load-balancing-real-time-dynamic-subsetting/
  - https://www.uber.com/en-GB/blog/load-balancing-handling-heterogeneous-hardware/
  - https://www.kubernetes.io/blog/2020/09/02/scaling-kubernetes-networking-with-endpointslices/
  - https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/
  - https://www.kubernetes.dev/resources/keps/3015/
  - https://kubernetes.io/blog/2026/11/16/ipvs-removal/
  - https://istio.io/latest/blog/2024/gateway-mesh-ga/
  - https://istio.io/blog/2024/ambient-reaches-ga/
  - https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/
  - https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/java-dg-jvm-ttl.html
  - https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/
  - https://aws.amazon.com/message/101925
  - https://thundergolfer.com/blog/aws-us-east-1-outage-oct20
  - https://arxiv.org/pdf/1905.04648
  - https://kubernetes.io/blog/2026/04/21/gateway-api-v1-5/
  - https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/
created: 2026-12-09
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Registration, Lookup, Health|Registration, Lookup, Health]]
    - [[#The Staleness Window|The Staleness Window]]
    - [[#Where the Balancing Decision Lives|Where the Balancing Decision Lives]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#DNS and SRV Records|DNS and SRV Records]]
    - [[#Registries on a Consensus Store|Registries on a Consensus Store]]
    - [[#Available-First Registries|Available-First Registries]]
    - [[#Kubernetes Services and EndpointSlices|Kubernetes Services and EndpointSlices]]
    - [[#xDS, the Common Discovery Protocol|xDS, the Common Discovery Protocol]]
    - [[#Client-Side Load Balancing and Subsetting|Client-Side Load Balancing and Subsetting]]
    - [[#ServiceRouter, Discovery at Meta's Scale|ServiceRouter, Discovery at Meta's Scale]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Service discovery turns a stable service name into the changing set of healthy instances behind it, and usually also decides which instance gets each request. It is a small, read-heavy, eventually consistent database whose mistakes reach every caller at once.*

- **What it is:** three jobs. Instances *register* (or a scheduler registers them), something *checks health*, and callers *look up* the current set, ideally by subscription rather than polling.
- **The main designs:** [[DNS]] names and SRV records (universal, but pull-based and cached by time); registries on a consensus store (Chubby, ZooKeeper, etcd, Consul's [[Raft]] servers); available-first registries (Netflix Eureka); and the Kubernetes Service plus EndpointSlice model.
- **xDS won the protocol layer:** Envoy's "x Discovery Service" APIs (listeners, routes, clusters, endpoints) are now spoken by Envoy, proxyless gRPC, Istio and many control planes, so discovery and routing policy arrive on one stream.
- **Balancing moved to the caller:** client libraries or sidecars pick an instance with power-of-two-choices and server-reported load (Meta ServiceRouter, Uber, gRPC's ORCA-weighted round robin). Meta routes "tens of billions of requests per second" this way, 99% of it from an in-process library.
- **The danger:** discovery data spreads fast and everywhere, so a wrong entry is a global outage. AWS's October 2025 us-east-1 event began with an empty DNS record for DynamoDB's regional endpoint; Facebook's 2021 outage was finished off by DNS servers that withdrew themselves by design.

## ***The Problem***
---
*Instances come and go every minute, but callers need a name that stays put. Hard-coding addresses breaks on the first reschedule; a central load balancer becomes the thing that fails.*

In a cluster managed by a scheduler (see [[Cluster Scheduling]]), a service is a moving set of processes. They get rescheduled, autoscaled, drained for kernel upgrades and killed by failing hardware. A caller holding last hour's IP list will send traffic to machines that now run something else.

Airbnb's 2013 write-up is a clean list of the three obvious fixes and why each disappointed them ([Airbnb, Oct 2013](https://nerds.airbnb.com/smartstack-service-discovery-cloud/)):

| Approach | What went wrong for them |
|---|---|
| Plain DNS | DNS can't push changes, so consumers poll; caching layers make propagation delay "non-deterministic"; tools like HAProxy and Nginx may resolve once at startup; no control over which backend gets traffic |
| A central load balancer | "A big fat point of failure", which itself still needs discovery (usually DNS) |
| A registry library in every app (ZooKeeper) | Needs a client per language; their Ruby ZooKeeper client caused outages when ZooKeeper was down; off-the-shelf software can't use it |

So discovery is really two questions. *Who is up?* is a membership problem (see [[Gossip and Membership]]). *Who should get this request?* is a load-balancing problem (see [[Load Balancing]] and [[Queueing Theory for Systems]]). Every design below answers both, at different places and with different staleness.

It differs from [[Cluster Metadata and Routing]] in granularity. That note covers *which node owns key range K* inside one storage system; this one covers *which instances of service S exist and are healthy*, across a whole fleet. The two meet in systems like ServiceRouter, which carry shard maps through the discovery path.

## ***Foundations***
---
*Every discovery system has the same three moving parts and the same staleness window. Knowing the window's terms tells you how long a dead instance keeps getting traffic.*

### Registration, Lookup, Health

- **Self-registration:** the instance announces itself, typically as an ephemeral node or a heartbeat-renewed record that disappears when the instance stops renewing it. Airbnb's Nerve created ephemeral ZooKeeper nodes and deleted them when a health check failed ([Airbnb](https://nerds.airbnb.com/smartstack-service-discovery-cloud/)). This is a [[Leases and Fencing|lease]] in all but name.
- **Third-party registration:** the scheduler, which already knows where it placed each task, writes the record. Borg writes each task's hostname and port into a Chubby file under a stable "Borg name service" name, plus job size and task health "so load balancers can see where to route requests to" ([Verma et al., EuroSys 2015](https://research.google.com/pubs/archive/43438.pdf)). Kubernetes does the same with EndpointSlices.
- **Health checking:** active probes from a local agent or the proxy, passive signals (errors, timeouts, outlier detection), or self-reported load (mechanisms, thresholds and floors in [[Health Checking and Capacity Floors]]). Health is a judgment, not a fact; see [[Failure Models]] and [[Gray and Fail-Slow Failures]] for why "up" is slippery.
- **Lookup:** pull (DNS queries, polling a REST registry) or push (watches, xDS streams, gossip). Push gets changes to callers in seconds; pull is bounded by the poll interval or TTL.

### The Staleness Window

The time a dead or drained instance can keep receiving requests is roughly the sum of three delays:

$$
T_{\text{stale}} \;\approx\; T_{\text{detect}} + T_{\text{propagate}} + T_{\text{cache}}
$$

*In words:* the system first has to notice the instance is gone, then tell the registry's readers, then wait for every cached copy at the callers to expire or be replaced.

**Worked example (illustrative numbers, my arithmetic).** A service behind a DNS name with a 60 s TTL, health-checked every 10 s and marked down after 3 failures:

- $T_{\text{detect}} = 3 \times 10 = 30$ s
- $T_{\text{propagate}}$: a few seconds to update the authoritative record
- $T_{\text{cache}}$: up to 60 s in resolvers, **forever** in a JVM configured never to refresh DNS. AWS's SDK guide warns that "on some Java configurations, the JVM default TTL is set so that it will *never* refresh DNS entries until the JVM is restarted," and recommends 5 s ([AWS SDK for Java](https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/java-dg-jvm-ttl.html)).

So the window is about 90 s, or unbounded. Compare a push system: Meta measures update propagation to clients at 400 ms, 900 ms and 1,300 ms at P50, P95 and P99 ([Saokar et al., OSDI 2023](https://www.usenix.org/system/files/osdi23-saokar.pdf)). The window never reaches zero, which is why callers still need timeouts and retries against other instances (Eureka's guidance is exactly that: "timeout quickly and try other servers" ([Eureka wiki](https://github.com/Netflix/eureka/wiki/Understanding-Eureka-Peer-to-Peer-Communication))).

The same window runs in reverse during recovery. In AWS's October 2025 event, DynamoDB's DNS information was restored by 2:25 AM PDT, but full recovery came at 2:40 AM "as cached DNS records expired" ([AWS](https://aws.amazon.com/message/101925)).

### Where the Balancing Decision Lives

```mermaid
flowchart LR
    subgraph A["Server-side balancer"]
        C1[Caller] --> LB[Load balancer] --> S1[Instances]
    end
    subgraph B["Sidecar or node proxy"]
        C2[Caller] --> P[Local proxy] --> S2[Instances]
    end
    subgraph D["Client library"]
        C3["Caller + routing library"] --> S3[Instances]
    end
    CP[(Registry / control plane)] -.-> LB
    CP -.-> P
    CP -.-> C3
```

| Placement | Examples | Gain | Cost |
|---|---|---|---|
| Server-side balancer | Hardware LBs, cloud LBs, Kubernetes ClusterIP via kube-proxy | Callers need only an address | Extra hop; the balancer needs discovery too; a shared failure point |
| Local proxy (sidecar or per node) | SmartStack's HAProxy, Envoy sidecars, Istio ambient's ztunnel | Language-independent; upgradeable apart from apps | CPU and memory per pod or node; another process on the request path |
| Client library | Finagle, Netflix Ribbon, gRPC, Meta's SRLib | No extra hop; cheapest at scale | One library per language; library upgrades need app redeploys |

Meta's numbers make the cost argument concrete: SRLib adds about 36% CPU over a bare Thrift client fleet-wide, while the paper estimates that putting all traffic through proxies would need "hundreds of thousands of extra machines" ([Saokar et al.](https://www.usenix.org/system/files/osdi23-saokar.pdf)).

## ***How We Got Here***
---
*Discovery started as DNS, moved into consensus-backed lock services because DNS caching hurt, split into language libraries and sidecars, and converged on xDS as a shared protocol. Kubernetes made scheduler-driven registration the default.*

```mermaid
timeline
    title Service discovery, from DNS to xDS
    1987 : DNS, names resolved by caching resolvers with TTLs
    2000 : RFC 2782 SRV records add port, priority and weight
    2006 : Chubby, whose most popular use is naming, not locking
    2013 : Airbnb SmartStack, ZooKeeper plus a local HAProxy
    2015 : Borg paper describes BNS names written into Chubby
    2020 : gRPC adopts xDS (gRFC A27) and Kubernetes ships EndpointSlices
    2023 : Meta ServiceRouter at OSDI, Netflix on-demand cluster discovery in Envoy
    2024 : Istio ambient mode GA, Gateway API mesh support stable
    2025 : Endpoints API deprecated, AWS us-east-1 DynamoDB DNS outage
    2026 : PreferSameZone and PreferSameNode GA, kube-proxy IPVS removal scheduled
```

- **DNS (1987).** The original discovery system: hierarchical names, caching resolvers, time-based expiry ([RFC 1034](https://www.rfc-editor.org/rfc/rfc1034)). Good for names that change rarely, weak for instances that change every minute.
- **SRV records (2000).** `_Service._Proto.Name TTL Class SRV Priority Weight Port Target` gave DNS ports and simple load-spreading: try the lowest priority first, then pick among equal-priority records in proportion to weight ([RFC 2782](https://www.rfc-editor.org/rfc/rfc2782.txt)).
- **Chubby as a name server (2006).** Google found that although Chubby "was designed as a lock service... its most popular use was as a name server." DNS's time-based caching was the reason: for a job of 3,000 processes that all talk to each other, a 60 s TTL means 150,000 lookups per second, against roughly 50,000 per second for one DNS server of the day. Chubby's invalidation-based caching avoids the poll ([Burrows, OSDI 2006](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html)). See [[Coordination Services]].
- **ZooKeeper registries and libraries (2010s).** Twitter's Finagle discovered peers through ZooKeeper "serversets" and balanced in the client; Netflix built Eureka plus the Ribbon client library ([InfoQ on Netflix](https://www.infoq.com/news/2023/09/zero-config-service-mesh-netflix)); Airbnb's SmartStack ran registration (Nerve) and discovery (Synapse, driving a local HAProxy) as sidecar processes so that apps just called localhost ([Airbnb](https://nerds.airbnb.com/smartstack-service-discovery-cloud/)).
- **Consul.** Packaged the pattern: Raft servers hold the catalog, every node runs an agent, agents gossip with Serf for membership and failure detection, and anti-entropy syncs agent state into the catalog ([Consul docs](https://developer.hashicorp.com/consul/docs/concept)).
- **Envoy and xDS.** Envoy's control-plane APIs turned discovery into a typed, streaming protocol. In January 2020 gRPC announced it would move "from its original grpclb protocol to the new xDS protocol" ([gRFC A27 announcement](https://groups.google.com/g/grpc-io/c/GWIH4XhIqHA)), making xDS the shared language of sidecars and proxyless clients.
- **Kubernetes.** Services, the cluster DNS and kube-proxy made scheduler-driven registration the default for most new deployments. EndpointSlices (alpha 1.15, GA 1.21) replaced the single Endpoints object, which was deprecated in 1.33 ([Kubernetes, Apr 2025](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/)).

## ***How It Works***
---
*Each design below is a different answer to the staleness window and to who balances. Read them as points on one spectrum: from pull and cached (DNS) to push and in-process (ServiceRouter).*

### DNS and SRV Records

DNS is still the most common discovery mechanism because everything speaks it, and his [[DNS]] note covers the record types. For services it has three specific problems:

1. **Pull only.** Clients learn of changes only when their cached answer expires.
2. **Caches you don't control.** OS resolvers, language runtimes and proxies each cache, sometimes ignoring the TTL (the JVM case above).
3. **Coarse balancing.** Round-robin A records or SRV weights spread *lookups*, not *requests*. A client that resolves once and holds a long-lived connection (HTTP/2, gRPC) pins itself to one instance.

**SRV selection, worked example.** Records at priority 10 with weights 60, 30 and 10. Per RFC 2782 the client computes running sums 60, 90, 100, draws a uniform number in $[0, 100]$ and takes the first record whose running sum reaches it. A draw of 72 picks the second record; over many lookups the split is about 60/30/10. A priority-20 record is used only if all priority-10 targets are unreachable ([RFC 2782](https://www.rfc-editor.org/rfc/rfc2782.txt)).

**DNS as routing metadata.** At cloud scale DNS answers are not static; they are computed from load-balancer health and capacity. DynamoDB's regional endpoint is managed by a *DNS Planner*, which builds plans of load balancers and weights, and three *DNS Enactors*, one per Availability Zone, that apply plans to Route 53 ([AWS](https://aws.amazon.com/message/101925)). That makes DNS a control plane, with a control plane's failure modes (see [[#Where It Is Now|Where It Is Now]]).

### Registries on a Consensus Store

ZooKeeper, etcd, Chubby and Consul's servers keep the registry in a replicated log (see [[Raft]], [[Paxos]]). Writes are linearizable; readers either watch for changes or read from a local cache.

Consul is the clearest packaged example ([Consul control plane](https://developer.hashicorp.com/consul/docs/v1.22.x/architecture/control-plane)):

- **Servers:** "Consul server agents store all state information," and agree on it with Raft. The docs recommend "three or five servers."
- **Agents:** run on every node, run health checks and report to the servers; the docs recommend at most 5,000 client agents per datacenter.
- **Gossip:** a LAN pool (Serf) for membership and failure detection, and a WAN pool between datacenters' servers. Each datacenter keeps its own catalog.
- **Anti-entropy:** "periodically synchronizes the local agent state with the catalog," so a lost update is repaired rather than permanent (see [[Anti-Entropy and Repair]]).
- **Reads:** by default forwarded to the leader for "the most recent authoritative results"; serving from the local agent "can reduce latency but may lead to stale data" ([Consul concepts](https://developer.hashicorp.com/consul/docs/concept)).

The weakness is the one Airbnb hit: the consensus store becomes a dependency of every request path if clients read it directly. Good designs make the store the source of truth but never the per-request dependency: callers keep serving from their last known set when the store is unreachable.

### Available-First Registries

Netflix Eureka chose availability over consistency on purpose, a choice [[CAP and PACELC]] frames well ([Eureka wiki](https://github.com/Netflix/eureka/wiki/Understanding-Eureka-Peer-to-Peer-Communication)):

- Peers replicate every registration to all known peers and reconcile failures "on the next heartbeat."
- In a partition, "registrations may happen in an orphaned server and some clients may reflect new registrations while the others may not."
- **Self-preservation:** if renewals fall below 85% of the expected rate within 15 minutes, the server "stops expiring instances." The reasoning: a sudden mass loss of heartbeats is more likely a network problem between clients and Eureka than hundreds of instances dying, so it keeps the old list rather than emptying it.
- The cost is pushed to callers: they "must make sure they are resilient to eureka server returning an instance that is non-existent."

Self-preservation is the inverse of the AWS failure below. Eureka would rather route some requests to dead instances than route all requests nowhere.

### Kubernetes Services and EndpointSlices

A Service is a stable name and virtual IP; the EndpointSlice controller writes the ready Pod addresses behind it; kube-proxy on every node (iptables, nftables or IPVS) programs the node to rewrite traffic to the virtual IP into a Pod address; cluster DNS maps the Service name to the virtual IP, or to Pod IPs directly for headless Services. Registration is third-party, by the control plane, and readiness probes decide membership.

**Why slices.** The original Endpoints API stored every address of a Service in one object. At 5,000 Pods that object was about 1.5 MB, the default etcd object-size limit. Every change had to be sent whole to every node's kube-proxy: 1.5 MB × 3,000 nodes = 4.5 GB per update, and a rolling update replacing all 5,000 Pods moved more than 22 TB ([Kubernetes, Sep 2020](https://www.kubernetes.io/blog/2020/09/02/scaling-kubernetes-networking-with-endpointslices/)). EndpointSlices hold up to 100 endpoints each by default, so a change rewrites only its slice.

**Worked example (my arithmetic, not the blog's).** With 100 endpoints per slice, one Pod change rewrites roughly $1.5\,\text{MB} \times 100/5000 = 30$ KB, and fanning that out to 3,000 nodes costs about 90 MB instead of 4.5 GB, a 50× cut for that update. It is the same lesson as delta xDS: ship the change, not the world.

**Topology.** `trafficDistribution` on a Service lets proxies prefer nearby endpoints. `PreferSameZone` (the renamed `PreferClose`) and `PreferSameNode` went alpha in 1.33, beta in 1.34 and stable in 1.35. With `PreferSameNode`, the EndpointSlice controller adds a `ForNodes` hint and kube-proxy falls back to same-zone, then all endpoints ([KEP-3015](https://www.kubernetes.dev/resources/keps/3015/)). This is the in-cluster version of the zonal routing in [[Zonal Isolation and Cell-Based Architecture]].

### xDS, the Common Discovery Protocol

xDS is "a suite of APIs with names of the form 'x Discovery Service'" ([gRFC A27](https://groups.google.com/g/grpc-io/c/GWIH4XhIqHA)). The core resources, each fetched by type ([Envoy xDS protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)):

| API | Resource | Answers |
|---|---|---|
| LDS | Listener | What ports and protocols do I accept? |
| RDS | RouteConfiguration | Which cluster does this request go to? |
| CDS | Cluster | How do I talk to that cluster (balancing policy, health checks, TLS)? |
| EDS | ClusterLoadAssignment | Which endpoints are in it, grouped by locality and priority, with weights? |
| SDS | Secret | Which certificates do I use? |

Two protocol choices: **state of the world** (each update resends every subscribed resource) or **incremental/delta** (only changes), and **separate streams per type** or **ADS**, one aggregated stream. The Envoy docs are explicit that "Envoy's xDS APIs are eventually consistent, traffic may drop briefly during updates." A route naming a cluster the proxy doesn't know yet blackholes traffic. ADS exists so one server can order updates *make-before-break*:

```mermaid
sequenceDiagram
    participant CP as Control plane (ADS)
    participant E as Envoy or gRPC client
    CP->>E: CDS: new cluster payments-v2
    E-->>CP: ACK (version_info, nonce)
    CP->>E: EDS: endpoints for payments-v2
    E-->>CP: ACK
    CP->>E: LDS/RDS: route /pay to payments-v2
    E-->>CP: ACK
    CP->>E: CDS: remove payments-v1 (last)
    E-->>CP: ACK
    Note over E: A rejected update returns a NACK with error_detail and the client keeps its last good config
```

Each response is acknowledged with the `version_info` the client is now using and the server's nonce; a NACK carries `error_detail` and means "at least one of the resources in the response were considered invalid" ([Envoy](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)). Keeping the last good config on a NACK is one of the few built-in defenses against a bad push, the theme of [[Safe Configuration Rollout]].

**Proxyless gRPC.** gRPC clients take an `xds:` target, read a bootstrap file naming the control plane, and run LDS → RDS → CDS → EDS over one ADS stream inside the process, with no sidecar ([gRFC A27](https://groups.google.com/g/grpc-io/c/GWIH4XhIqHA)).

**On-demand discovery.** Pushing every cluster to every proxy doesn't scale, and asking owners to declare dependencies goes stale. Netflix, the Envoy community and Kinvolk built On-Demand Cluster Discovery: a request for an unknown cluster is paused while Envoy asks the control plane for it, whose answer is built from Eureka's registrations for that virtual IP ([InfoQ, Sep 2023](https://www.infoq.com/news/2023/09/zero-config-service-mesh-netflix)). This is lazy loading for discovery, trading first-request latency for a much smaller working set.

### Client-Side Load Balancing and Subsetting

Once the caller has the endpoint list, it still has to pick one per request. The algorithms in general (L4 versus L7, consistent hashing, least-request) belong to [[Load Balancing]]; this section covers what changes when the caller does the picking.

- **Power of two choices.** Sample two endpoints, send to the less loaded. The math is in [[Queueing Theory for Systems#Load Balancing, the Power of Two Choices|Queueing Theory for Systems]], and Google's Prequal variant is in [[Tail Latency and Hedging]].
- **Whose load?** A caller sees only its own outstanding requests, a small slice of each server's load. gRPC's weighted round robin therefore "weights backends purely by the CPU utilization and request rate reported by the endpoint," because client-side tracking would give "incorrect weights" ([A58 discussion, Feb 2023](https://groups.google.com/g/grpc-io/c/p18GXTlDapM)). Servers report through ORCA, per query in trailers or out of band on a stream ([gRPC docs](https://grpc.io/docs/guides/custom-backend-metrics)). Uber's Assisted Load Balancing does the same with concurrent-request counts in response headers, and cut P99 CPU utilization by 12% on average, over 30% for some services ([Uber, Mar 2024](https://www.uber.com/en-GB/blog/load-balancing-handling-heterogeneous-hardware/)).
- **Subsetting.** With $C$ clients each connected to all $S$ servers, the mesh has $C \times S$ connections. Each client should talk to a subset, but random subsets produce uneven load. Twitter's *deterministic aperture* puts clients on one ring and servers on another so each client takes an evenly spread slice; in their example of 1,000 clients and 5,000 servers, an aperture of 100 keeps each server near 500 connections with a standard deviation of 22, against 2.5 around a mean of 5 at aperture 1 ([Finagle docs](https://twitter.github.io/finagle/guide/ApertureLoadBalancers.html)). Uber sizes each proxy's subset from its share of global traffic, so heavy callers connect to more backends; 17 of 36 large services saw at least a 10% drop in P99 CPU ([Uber, May 2022](https://www.uber.com/en-BR/blog/better-load-balancing-real-time-dynamic-subsetting/)).

### ServiceRouter, Discovery at Meta's Scale

ServiceRouter (SR) is the most complete published system that merges discovery, routing and sharding ([Saokar et al., OSDI 2023](https://www.usenix.org/system/files/osdi23-saokar.pdf)):

- **Scale:** "millions of L7 routers to route tens of billions of requests per second across tens of thousands of services."
- **Store:** the Routing Information Base (RIB), a Paxos-based key-value store with nine acceptors across five regions and thousands of learners; about 12 GB, about 335 writes per second, about 2,000 replicas. It started on ZooKeeper, which "couldn't scale beyond a few GB."
- **Distribution:** a daemon on each machine keeps a local miniRIB on disk; the in-process library (SRLib) caches in memory and subscribes. Propagation P99 is 1.3 s.
- **Placement of balancing:** "99% of RPC requests at Meta are routed by SRLib"; sidecar or remote proxies cover languages (like Erlang) that can't link it. The old lookaside service is deprecated.
- **Balancing:** power of two choices, plus locality-aware sampling, stable subsets chosen by rendezvous hashing to reuse connections, and adaptive load estimates (77% of RPCs balance on outstanding requests, 18% on CPU).
- **Locality rings:** same region, neighbouring regions, continent, global, with P90 latencies of 12, 83, 201 and 262 ms. A cross-region service sets load thresholds per ring and a PID controller shifts traffic between rings; about 16% of RPCs cross regions.
- **Sharding in the same path:** sharded services are 68% of RPCs excluding memcache (92% including it), so shard maps from the shard manager ride the discovery system ([[Partitioning]], [[Auto-Sharding]]).
- **Staleness is tolerated, not prevented:** a client that reaches a server no longer holding a shard gets an error and retries elsewhere; planned maintenance updates the RIB *before* stopping a server, and shard moves start the new replica before redirecting clients. The same make-before-break rule as xDS.

## ***Where It Is Now***
---
*As of December 2026: xDS and Kubernetes EndpointSlices are the default substrates, sidecars are giving way to node proxies and proxyless clients, and the hardest open lessons come from outages where discovery data emptied a service. Routing for LLM inference is the newest consumer.*

**Kubernetes (2025 to 2026).**
- The Endpoints API is deprecated (1.33); EndpointSlices are the only API new Service features support ([Kubernetes](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/)).
- `PreferSameZone` and `PreferSameNode` traffic distribution are stable as of 1.35 ([KEP-3015](https://www.kubernetes.dev/resources/keps/3015/)).
- kube-proxy's IPVS backend was deprecated in 1.35; on November 16, 2026 SIG Network announced its removal in Kubernetes 1.40, recommending the nftables backend (GA in 1.33), because the kernel IPVS API "has turned out to be a bad match for the Kubernetes Services API" ([Kubernetes, Nov 2026](https://kubernetes.io/blog/2026/11/16/ipvs-removal/)).
- Gateway API mesh support (routes whose parent is a Service rather than a Gateway) has been stable since v1.1 in May 2024 ([Istio](https://istio.io/latest/blog/2024/gateway-mesh-ga/)). Gateway API [v1.5](https://kubernetes.io/blog/2026/04/21/gateway-api-v1-5/) (April 2026) moved more features to stable, and [v1.6](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/) (released June 30, 2026) graduated TCPRoute and UDPRoute to the Standard channel.

**Meshes without sidecars.** Istio's ambient mode went GA in v1.24 on November 7, 2024: a per-node ztunnel for L4 and mTLS, and optional per-namespace or per-service waypoint proxies for L7, with claimed resource savings that "can exceed 90%" in some cases ([Istio](https://istio.io/blog/2024/ambient-reaches-ga/)). With Meta's library-first design and proxyless gRPC, the direction is clear: fewer per-pod proxies, discovery data delivered by xDS either way.

**Inference routing.** LLM serving made "which instance?" depend on state inside the instance (cached prefixes, queue depth, loaded adapters). The Kubernetes Gateway API Inference Extension (introduced June 2025) adds model-aware routing to gateways because traditional balancers "route on HTTP path or round-robin" and ignore model identity and request criticality ([Kubernetes](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)). Its endpoint picker and flow control are covered in [[Fair LLM Serving]], [[KV Cache Serving as a Distributed Cache]] and [[LLM Serving]].

**Gossip-based global discovery.** Fly.io's Corrosion (SWIM plus [[CRDTs]], no consensus) is the 2025 counterexample to "registries need a consensus store"; see [[Gossip and Membership]].

**The outage lessons.**

- **AWS us-east-1, October 19 to 20, 2025.** A delayed DNS Enactor applied an old plan over a newer one, and another Enactor's cleanup then deleted it, leaving "an incorrect empty DNS record" for `dynamodb.us-east-1.amazonaws.com`. DynamoDB DNS failures started at 11:48 PM PDT; full recovery was 2:40 AM. AWS disabled the Planner and Enactor automation worldwide until it fixes the race and adds "protections against applying incorrect DNS plans" ([AWS](https://aws.amazon.com/message/101925)). The same event had a second discovery failure: Network Load Balancer health checks flapped on new instances, which "repeatedly removed nodes from DNS" and triggered zone failovers that took healthy capacity out of service; AWS is adding a velocity control on how much capacity health checks can remove ([AWS](https://aws.amazon.com/message/101925)). The race itself, and the missing version check, are analysed in [[Cluster Metadata and Routing#Metadata Is the Blast Radius|Cluster Metadata and Routing]]; the congestive collapse that followed is in [[Reliability Patterns]].
- **Facebook, October 4, 2021.** Facebook's DNS servers withdraw their BGP announcements "if they themselves can not speak to our data centers," a sensible local health rule. When a backbone change cut every data center off, every DNS server withdrew at once, so the working DNS servers became unreachable from the internet ([Meta Engineering](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)).

Both incidents share a shape with Eureka's self-preservation rule pointing the other way: **a discovery system that can shrink the healthy set to zero eventually will.** My reading, not either company's wording: the fix is a floor on removals (velocity limits, "never publish an empty set", keep last good config on NACK), exactly what Eureka built in and what the AWS write-up now promises. A practitioner analysis of the AWS event asks the same question: why the Enactors couldn't "have fallen back to some useful, non-empty state and restored partial service" ([More Than DNS](https://thundergolfer.com/blog/aws-us-east-1-outage-oct20)).

## ***Trade-offs & Open Problems***
---
*Every design trades freshness against dependency on the registry, and blast radius against convenience. The unsolved parts are bounding removals, keeping discovery data from being a global single point of failure, and balancing on load the caller can't see.*

| Choice | Gain | Cost |
|---|---|---|
| DNS | Universal; no client changes | Pull-based; caching beyond your control; balances lookups, not requests |
| Consensus-store registry (ZooKeeper, etcd, Consul) | Linearizable membership; watches | Store availability matters; write and watch fan-out limits (Meta outgrew ZooKeeper) |
| Available-first registry (Eureka) | Survives partitions; never empties itself by accident | Callers see dead instances and must retry |
| Scheduler-driven registration (Borg, Kubernetes) | No app code; readiness ties to placement | Discovery is only as fresh as the control plane's watch path |
| Push via xDS | Seconds of propagation; routing policy and endpoints in one protocol | Eventually consistent; ordering matters; a bad push reaches everyone fast |
| Client library balancing | No extra hop; cheapest CPU at scale | Per-language libraries; upgrades need redeploys |
| Sidecar or node proxy | Language-independent; upgrade apart from apps | Resources per pod or node; another hop |

**Open problems.**

- **Bounding removals.** Health checks remove instances; flapping checks remove healthy ones. A safe minimum (never drop below X% of last known capacity without a human) conflicts with draining genuinely dead fleets quickly. How to set that floor per service is unsettled; see [[Health Checking and Capacity Floors]] for the floors that exist (Envoy's panic threshold, ELB and Route 53 fail open) and [[Gray and Fail-Slow Failures]] for why health is ambiguous.
- **Discovery as the global dependency.** Every request depends on discovery data, so discovery wants the strictest [[Zonal Isolation and Cell-Based Architecture|cell isolation]] and [[Safe Configuration Rollout|staged rollout]], but its job is to give a global view. Slack's answer, per-AZ Consul clusters under an eventually consistent global xDS layer, is described in [[Zonal Isolation and Cell-Based Architecture]].
- **Versioned writes to discovery state.** The AWS race was an old plan overwriting a new one. Conditioning each write on the version it was computed from is standard in storage ([[Leases and Fencing]]) and still not universal in discovery pipelines.
- **Load the caller can't see.** Server-reported load (ORCA, Uber's headers, Prequal's probes) beats client-side guesses, but it adds metrics traffic and can oscillate if every client reacts to the same report. See [[Reconciliation and Control Loops]] on controllers that fight.
- **Testing discovery failures.** Netflix's FIT injected one error type per injection point, so "no servers registered in service discovery" went untested until an incident ([Basiri et al., 2019](https://arxiv.org/pdf/1905.04648)); see [[Fault Injection and Chaos Engineering]].
- **Stateful routing targets.** Inference servers with KV caches, shard-holding servers and actors (see [[Virtual Actors]]) need discovery that knows *what each instance holds*, not just that it is up. ServiceRouter's shard maps and the Inference Extension's endpoint picker are early answers.

## ***Resources***
---
*Primary sources first, then documentation and incident reports. Where a page carries a date, it is noted.*

**Papers**
- [Saokar et al., "ServiceRouter: Hyperscale and Minimal Cost Service Mesh at Meta", OSDI 2023](https://www.usenix.org/system/files/osdi23-saokar.pdf)
- [Verma et al., "Large-scale cluster management at Google with Borg", EuroSys 2015](https://research.google.com/pubs/archive/43438.pdf), §2.6 on BNS naming
- [Burrows, "The Chubby lock service for loosely-coupled distributed systems", OSDI 2006](https://static.usenix.org/event/osdi06/tech/full_papers/burrows/burrows_html/index.html), §4.3 on Chubby as a name service

**Standards and protocols**
- [RFC 1034, Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 2782, A DNS RR for specifying the location of services (SRV)](https://www.rfc-editor.org/rfc/rfc2782.txt)
- [Envoy, xDS REST and gRPC protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)
- [gRFC A27, xDS-Based Global Load Balancing (announcement, Jan 2020)](https://groups.google.com/g/grpc-io/c/GWIH4XhIqHA)
- [gRFC A58, Weighted Round Robin LB Policy (discussion, Feb 2023)](https://groups.google.com/g/grpc-io/c/p18GXTlDapM)
- [gRPC, Custom Backend Metrics (ORCA)](https://grpc.io/docs/guides/custom-backend-metrics)

**Engineering write-ups**
- [Airbnb, SmartStack: Service Discovery in the Cloud (Oct 2013)](https://nerds.airbnb.com/smartstack-service-discovery-cloud/)
- [Netflix Eureka wiki, Understanding Eureka Peer to Peer Communication](https://github.com/Netflix/eureka/wiki/Understanding-Eureka-Peer-to-Peer-Communication)
- [InfoQ, Zero-Configuration Service Mesh at Netflix (Sep 2023)](https://www.infoq.com/news/2023/09/zero-config-service-mesh-netflix)
- [Twitter Finagle, Aperture Load Balancers](https://twitter.github.io/finagle/guide/ApertureLoadBalancers.html)
- [Uber, Real-Time Dynamic Subsetting (May 2022)](https://www.uber.com/en-BR/blog/better-load-balancing-real-time-dynamic-subsetting/)
- [Uber, Load Balancing: Handling Heterogeneous Hardware (Mar 2024)](https://www.uber.com/en-GB/blog/load-balancing-handling-heterogeneous-hardware/)

**Documentation (read December 2026)**
- [Consul control plane architecture](https://developer.hashicorp.com/consul/docs/v1.22.x/architecture/control-plane), [Consul concepts](https://developer.hashicorp.com/consul/docs/concept)
- [Kubernetes, Scaling networking with EndpointSlices (Sep 2020)](https://www.kubernetes.io/blog/2020/09/02/scaling-kubernetes-networking-with-endpointslices/), [Endpoints deprecation (Apr 2025)](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/), [KEP-3015 traffic distribution](https://www.kubernetes.dev/resources/keps/3015/), [IPVS removal (Nov 2026)](https://kubernetes.io/blog/2026/11/16/ipvs-removal/), [Gateway API Inference Extension (Jun 2025)](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)
- [Istio, ambient mode GA (Nov 2024)](https://istio.io/blog/2024/ambient-reaches-ga/), [Gateway API mesh support stable (May 2024)](https://istio.io/latest/blog/2024/gateway-mesh-ga/)
- [AWS SDK for Java, JVM TTL for DNS lookups](https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/java-dg-jvm-ttl.html)

**Incidents**
- [AWS, DynamoDB and EC2 us-east-1 post-event summary (Oct 2025)](https://aws.amazon.com/message/101925)
- [Meta, More details about the Oct. 4 Facebook outage (Oct 2021)](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)
- [More Than DNS: The 14 hour AWS us-east-1 outage (practitioner analysis)](https://thundergolfer.com/blog/aws-us-east-1-outage-oct20)

## ***Related Notes***
---
*Discovery sits between membership, routing metadata and load balancing; these notes cover each neighbour in depth.*

- [[Cluster Metadata and Routing]] — Shard maps inside storage systems, and the full analysis of the DynamoDB DNS race.
- [[Gossip and Membership]] — SWIM, failure detection and Fly.io's gossip-based global discovery.
- [[Peer Discovery and Kademlia DHTs]] — Discovery with no registry: Kademlia DHTs in open peer-to-peer networks.
- [[Coordination Services]] — Chubby, ZooKeeper and etcd, the stores behind many registries.
- [[Load Balancing]] — The balancing algorithms themselves: L4 versus L7, least-request, consistent hashing.
- [[Queueing Theory for Systems]] — The power of two choices behind most client-side balancers.
- [[Tail Latency and Hedging]] — Prequal, hedging and adaptive replica selection.
- [[Zonal Isolation and Cell-Based Architecture]] — Zone-aware routing, cell isolation and Slack's xDS drains.
- [[Reliability Patterns]] — Retries, backoff and the metastable failure after the AWS DNS event.
- [[Safe Configuration Rollout]] — Staged, validated pushes of config and routing metadata.
- [[Leases and Fencing]] — Ephemeral registrations as leases; versioned writes that stop stale overwrites.
- [[Partitioning]] — How shard maps reach clients through discovery.
- [[Auto-Sharding]] — Shard managers whose assignments ServiceRouter distributes.
- [[Failure Models]] — What "healthy" can and can't mean.
- [[Gray and Fail-Slow Failures]] — Instances that pass health checks and still hurt.
- [[Health Checking and Capacity Floors]] — Active and passive checks, outlier ejection, panic thresholds and limits on removal.
- [[CAP and PACELC]] — Eureka's availability-first choice versus consensus registries.
- [[Anti-Entropy and Repair]] — Consul's agent-to-catalog sync.
- [[Reconciliation and Control Loops]] — Controllers that publish endpoints and can fight.
- [[Fault Injection and Chaos Engineering]] — Testing empty or stale discovery results.
- [[Cluster Scheduling]] — The schedulers that register what they place.
- [[Rate Limiting]] — Envoy's mesh-wide limits, which ride the same proxies.
- [[Fair LLM Serving]] — Inference gateways and flow control.
- [[KV Cache Serving as a Distributed Cache]] — Cache-aware routing to inference instances.
- [[DNS]] — Record types, caching and DNSSEC.
- [[HTTP]] — The protocol most service traffic rides on.
- [[eBPF]] — Kernel packet paths behind Cilium's Kubernetes networking and XDP load balancers.
