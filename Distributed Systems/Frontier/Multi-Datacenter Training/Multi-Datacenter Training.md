---
aliases:
  - Scale-Across Training
  - Cross-Datacenter Training
  - Geo-Distributed Training
tags:
  - distributed-systems
  - frontier
  - gpu-clusters
  - ml-training
  - networking
  - wide-area-networks
  - collective-communication
status: complete
sources:
  - https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/hsieh
  - https://arxiv.org/pdf/2312.11805
  - https://arxiv.org/abs/2311.08105
  - https://newsletter.semianalysis.com/p/multi-datacenter-training-openais
  - https://arxiv.org/html/2411.14458v2
  - https://arxiv.org/abs/2501.18512
  - https://arxiv.org/html/2507.00217v1
  - https://developer.nvidia.com/blog/nccl-deep-dive-cross-data-center-communication-and-network-topology-awareness
  - https://www.theregister.com/2025/08/06/broadcom_jericho_4/
  - https://nvidianews.nvidia.com/news/nvidia-introduces-spectrum-xgs-ethernet-to-connect-distributed-data-centers-into-giga-scale-ai-super-factories
  - https://developer.nvidia.com/blog/how-to-connect-distributed-data-centers-into-large-ai-factories-with-scale-across-networking/
  - https://blogs.cisco.com/sp/cisco-silicon-one-p200-powers-the-first-51-2t-scale-across-routing-systems
  - https://epoch.ai/blog/could-decentralized-training-solve-ais-power-problem
  - https://blogs.microsoft.com/blog/2025/11/12/infinite-scale-the-architecture-behind-the-azure-ai-superfactory/
  - https://engineering.fb.com/2026/02/09/data-center-engineering/building-prometheus-how-backend-aggregation-enables-gigawatt-scale-ai-clusters/
  - https://deepmind.google/blog/decoupled-diloco
  - https://arxiv.org/abs/2604.21428
  - https://arxiv.org/pdf/2605.24326
  - https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/
  - https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/
created: 2026-11-28
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Third Network Tier|The Third Network Tier]]
    - [[#Distance Becomes Data in Flight|Distance Becomes Data in Flight]]
    - [[#How Much Traffic Has to Cross|How Much Traffic Has to Cross]]
    - [[#Which Parallelism Crosses the Gap|Which Parallelism Crosses the Gap]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Aggregation Layer Between Sites|The Aggregation Layer Between Sites]]
    - [[#Collectives That Know About Sites|Collectives That Know About Sites]]
    - [[#Placing Pipeline or Data Parallelism Outermost|Placing Pipeline or Data Parallelism Outermost]]
    - [[#Transport and Congestion Control Over Distance|Transport and Congestion Control Over Distance]]
    - [[#Synchronizing Less Often|Synchronizing Less Often]]
    - [[#Failures, Spares and Power|Failures, Spares and Power]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Multi-datacenter ("scale-across") training runs one training job on GPUs in several buildings or regions. It exists because one site cannot get enough power, and it works by keeping chatty traffic inside a site and sending only the least frequent, most overlappable traffic across the long links.*

- **What it is:** a third network tier on top of scale-up (NVLink, inside a rack) and scale-out (InfiniBand or RoCE, inside a building): long-haul optical links joining sites from about 2 km to 100+ km apart, and research systems that go across regions ([[GPU Cluster Infrastructure#Scale-Up, Scale-Out, Scale-Across|GPU Cluster Infrastructure]]; [Meta, Oct 2026](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/)).
- **Why it is hard:** light in fiber takes about 5 µs per km ([NVIDIA, Sep 2025](https://developer.nvidia.com/blog/how-to-connect-distributed-data-centers-into-large-ai-factories-with-scale-across-networking/)), so a 100 km link has a round trip near 1 ms, and cross-site links are oversubscribed by roughly 3:1 to 8:1 or more ([Li et al., May 2026](https://arxiv.org/pdf/2605.24326)). Synchronous training waits for its slowest link every step.
- **The standard recipe:** tensor, expert and context parallelism stay inside a building; data parallelism (or sometimes pipeline parallelism) crosses buildings; collectives are built hierarchically so each site reduces locally first ([NVIDIA NCCL, Jul 2025](https://developer.nvidia.com/blog/nccl-deep-dive-cross-data-center-communication-and-network-topology-awareness)).
- **Two network camps:** deep-buffer routers that absorb bursts and keep lossless Ethernet working over distance (Broadcom Jericho4, Cisco Silicon One P200, Meta's Jericho3-based aggregation layer), versus shallow buffers plus distance-aware, telemetry-driven congestion control (NVIDIA Spectrum-XGS).
- **The algorithmic escape hatch:** synchronize less. DiLoCo-style training cuts cross-site bandwidth by orders of magnitude; Google DeepMind trained a 12B model across four US regions on 2 to 5 Gbps this way ([DeepMind, Apr 2026](https://deepmind.google/blog/decoupled-diloco)). See [[Distributed Training#Decentralized and Low-Communication Training|Distributed Training]].
- **Now (Nov 2026):** Meta's Prometheus spans buildings 2 km to over 100 km apart and trained the Muse models with over 85% pre-training goodput; Microsoft runs a dedicated AI WAN between Fairwater sites; switch vendors ship purpose-built scale-across silicon. Frontier labs still do not publish how their multi-region runs are laid out.

## ***The Problem***
---
*Frontier training wants more chips than any one building can power. Spreading them out trades a power problem for a networking problem, because a synchronous job runs at the speed of its slowest link.*

**Power is the binding constraint.** Leading clusters reached 100,000 GPUs in 2024, and a single Google campus was about 300 MW ramping toward 500 MW ([SemiAnalysis, Sep 2024](https://newsletter.semianalysis.com/p/multi-datacenter-training-openais)). Epoch AI expects single sites to top out around 1 GW while multi-site clusters go past 10 GW ([Epoch AI, Oct 2025](https://epoch.ai/blog/could-decentralized-training-solve-ais-power-problem)). Meta's Prometheus targets roughly 1 GW and Meta describes a path toward 5 GW for Hyperion ([Meta, Oct 2026](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)).

**Synchronous training is unforgiving.** Every step ends in a gradient all-reduce that every GPU waits for ([[Collective Communication]]). A link 10x slower, or a round trip 100x longer, stretches every step unless the transfer hides behind computation. Microsoft's measurements make the point bluntly: over a cloud WAN at 40 ms, plain data-parallel training ran more than 15x slower than in one data center, with communication taking 93 to 95% of each iteration ([Palak et al., Nov 2024](https://arxiv.org/html/2411.14458v2)).

**Failures get bigger, not just more frequent.** A building is a power and cooling failure domain. Spanning several ties one job's fate to several utility feeds, several fabrics and the long links between them ([[Zonal Isolation and Cell-Based Architecture]]).

So the systems question is: which bytes must cross the gap, how often, and how do you make the network between sites behave predictably enough that lockstep training survives it?

## ***Foundations***
---
*Four ideas carry the rest: the long links are a separate tier with different physics, distance turns into bytes in flight, a step's cross-site traffic can be estimated, and parallelism types differ in how much distance they tolerate.*

### The Third Network Tier

*Each tier is an order of magnitude or more slower than the one inside it. Distance adds latency that no amount of bandwidth removes.*

| Tier | Reach | Typical latency | Bandwidth picture | Source |
|---|---|---|---|---|
| Scale-up (NVLink, ICI) | Rack or pod | Sub-µs | 1.8 TB/s per Blackwell GPU | [[GPU Cluster Infrastructure]] |
| Scale-out (one building) | Up to about 20,736 GPUs per Meta building fabric | Few µs | 400 to 800 Gbps per GPU | [[GPU Cluster Infrastructure]]; [Meta, Oct 2026](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/) |
| Cross-zone (same campus) | About 5 km | 20 to 30 µs | 1:2 to 1:4 oversubscribed | [Li et al.](https://arxiv.org/pdf/2605.24326) |
| Cross-building | 10s to 100s of km | 50 µs and up | 1:3 or worse | [Li et al.](https://arxiv.org/pdf/2605.24326) |
| Multi-region | Over 200 km | 100 µs to several ms | 1:8 or worse | [Li et al.](https://arxiv.org/pdf/2605.24326) |
| Cross-region cloud (no dedicated fiber) | Hundreds to thousands of km | 30 to 100 ms | 1.4 to 5 Gb/s per path | [Chen et al., Jun 2025](https://arxiv.org/html/2507.00217v1) |

"Oversubscribed 1:4" means the long links carry a quarter of the bandwidth the GPUs on one side could inject. Dedicated private fiber (Meta, Microsoft, Google) lives in the middle rows; research on training over ordinary cloud WANs or the internet lives in the last.

### Distance Becomes Data in Flight

*A long link holds a lot of data that has been sent but not yet acknowledged. That number sets how big buffers, windows and lossless-Ethernet headroom must be.*

The amount of data "in the pipe" is the bandwidth-delay product (see [[RDMA and Datacenter Transports]]):

$$W = B \cdot RTT, \qquad RTT \approx 2 \cdot d \cdot 5\,\mu\text{s/km}$$

*Plain English:* a sender must keep $W$ bytes in flight to fill a link of bandwidth $B$ whose round trip is $RTT$, and the round trip grows by about 10 µs for every km of separation, before any switch or optic delay.

*Worked example.* One 800 Gbps port (100 GB/s):

| Separation $d$ | $RTT$ (propagation only) | $W$ |
|---|---|---|
| 300 m inside a building | 3 µs | 300 KB |
| 10 km campus | 100 µs | 10 MB |
| 100 km metro | 1 ms | 100 MB |

Three consequences follow:

- **Lossless Ethernet headroom scales with cable length.** Priority Flow Control (PFC) must buffer everything already on the wire when it says "pause", so the headroom per port grows with distance. Meta measures each cable's real length in place by timing probe packets, then sizes headroom to match instead of provisioning for the worst case ([Meta, Oct 2026](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)).
- **A fixed window caps one flow.** Microsoft measured a single TCP connection across a cloud WAN at about 1,220 Mb/s at 10 ms, 600 at 20 ms, 396 at 30 ms and 293 at 40 ms ([Palak et al.](https://arxiv.org/html/2411.14458v2)). Throughput falling as $1/RTT$ is the signature of a fixed window: $1{,}220\text{ Mb/s} \times 10\text{ ms} \approx 293\text{ Mb/s} \times 40\text{ ms} \approx 1.5\text{ MB}$ (our arithmetic, not the paper's). The fix is more parallel connections or bigger windows, which is what Atlas does.
- **Congestion signals arrive late.** A sender 100 km away learns about a full queue a millisecond after it formed, by which time another 100 MB may be heading into it. Hence the split between "buffer it" and "predict it" designs below.

```mermaid
xychart-beta
    title "One TCP flow over a cloud WAN (Palak et al., 2024)"
    x-axis "Round-trip latency (ms)" [10, 20, 30, 40]
    y-axis "Throughput (Mb/s)" 0 --> 1300
    bar [1220, 600, 396, 293]
```

### How Much Traffic Has to Cross

*A back-of-envelope model tells you whether a link is big enough: the gradient bytes that must cross per step, divided by the cross-site bandwidth, against the time you can hide it behind.*

With hierarchical data parallelism over $k$ sites, each site first reduces gradients internally, then the sites exchange shards so every site ends with the global sum. For gradient size $S$ bytes and cross-site bandwidth $B_x$ per site, the classic ring cost (see [[Collective Communication]]) gives:

$$T_{x} \approx 2\,\frac{k-1}{k}\cdot\frac{S}{B_x} \;+\; 2(k-1)\,\alpha$$

*Plain English:* each site sends and receives just under two copies of the gradient over its long links, plus a latency term $\alpha$ per ring hop between sites.

*Worked example (illustrative numbers).* Two sites 100 km apart ($k = 2$, one-way $\alpha \approx 0.5$ ms), a 70B-parameter dense model with BF16 gradients ($S = 140$ GB):

| Cross-site bandwidth $B_x$ | Bandwidth term | Latency term | $T_x$ |
|---|---|---|---|
| 10 Tb/s (1.25 TB/s) | 112 ms | 1 ms | about 113 ms |
| 1 Tb/s (125 GB/s) | 1.12 s | 1 ms | about 1.12 s |

If a step takes about 5 s and the transfer overlaps the backward pass, 113 ms is invisible and 1.12 s is a 22% tax when it cannot overlap. At this distance latency is noise; bandwidth decides. Across a continent (43.2 ms round trip coast to coast in fiber, [SemiAnalysis](https://newsletter.semianalysis.com/p/multi-datacenter-training-openais)) the latency term starts to matter, especially for pipeline traffic that crosses many times per step.

Epoch AI ran the same kind of budget for a hypothetical 10 GW run: 23 sites on a 4,800 km fiber ring, about 6 Pb/s per link, roughly 190 ms of gradient transfer plus 24 ms of propagation against a 4.8 s step, for at most about 5% added training time, with the network costing about \$410M, under 1% of the roughly \$90B data center build ([Epoch AI, Oct 2025](https://epoch.ai/blog/could-decentralized-training-solve-ais-power-problem)).

### Which Parallelism Crosses the Gap

*Parallelism types differ by how many bytes they move, how often, and whether the move sits on the critical path. Only the tolerant ones go long-haul.*

| Parallelism | Traffic pattern | Crosses sites? |
|---|---|---|
| Tensor (TP) | All-reduce or all-gather inside every layer | Never: needs NVLink |
| Expert (EP) | All-to-all dispatch and combine per MoE layer | No: bisection-hungry ([[GPU Cluster Infrastructure]]) |
| Context / sequence (CP) | Ring exchange of key-value blocks per layer | No |
| Pipeline (PP) | Point-to-point activations per microbatch | Sometimes: small messages, but on the critical path and many per step |
| Data (DP, FSDP, HSDP) | One big gradient reduction per step | Usually: large but once per step and overlappable |

Meta's production layout puts DP on the outermost cross-building layer and PP on the cross-zone layer, keeping TP, CP and EP inside an AI zone ([Li et al., May 2026](https://arxiv.org/pdf/2605.24326)). Google's Gemini Ultra did the same in 2023: model parallelism inside each 4,096-chip TPUv4 SuperPod and synchronous data parallelism across SuperPods in multiple datacenters ([Gemini Team](https://arxiv.org/pdf/2312.11805)). Which of DP or PP should be outermost is not settled; see [[#Placing Pipeline or Data Parallelism Outermost|below]].

## ***How We Got Here***
---
*Geo-distributed ML started as a research problem about data that could not move. It became an infrastructure problem when power, not data, became the reason to spread out, and since 2025 switch vendors and NCCL have built for it directly.*

```mermaid
timeline
    title Training across data centers
    2017 : Gaia (NSDI) separates intra- and inter-DC sync, 1.8 to 53.5x faster over 11 EC2 regions
    2023 : Gemini Ultra trains across multiple datacenters : DiLoCo cuts communication about 500x
    2024 : SemiAnalysis maps multi-campus plans : Atlas runs pipelines across DCs
    2025 : Streaming DiLoCo : CrossPipe : NCCL cross-DC support : Jericho4 and Spectrum-XGS : Cisco P200 : Microsoft AI WAN
    2026 : Meta Prometheus backend aggregation : Decoupled DiLoCo across 4 regions : ScaleAcross Explorer : Muse trained on Prometheus
```

- **Data that could not move (2017).** Gaia came from geo-distributed data, not power: WAN communication slowed ML by up to 53.7x in its study, so it split communication into intra-DC and inter-DC tiers and dropped "insignificant" inter-DC updates under a model it called Approximate Synchronous Parallel, reaching 0.94 to 1.40x of LAN speed ([Hsieh et al., NSDI 2017](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/hsieh)).
- **Synchronous across sites works if your network is good (2023).** Google reported that its "network latencies and bandwidths are sufficient to support the commonly used synchronous training paradigm" for Gemini Ultra across datacenters ([Gemini Team](https://arxiv.org/pdf/2312.11805)).
- **Or synchronize less (2023).** DiLoCo let worker groups take many local steps between rare outer synchronizations, communicating about 500x less ([Douillard et al.](https://arxiv.org/abs/2311.08105)).
- **Power becomes the story (2024).** SemiAnalysis laid out multi-campus gigawatt plans for Google and Microsoft/OpenAI, assuming about 5 Pb/s between campuses in a region and 1 Pb/s between regions, and predicted a move to hierarchical sync: often within a campus, less within a region, least across regions ([SemiAnalysis](https://newsletter.semianalysis.com/p/multi-datacenter-training-openais)).
- **Systems research on placement (2024 to 2025).** Microsoft's Atlas ran pipeline stages across DCs, opened multiple TCP connections per node pair, and time-shared WAN bandwidth among pipelines; it reported up to 17x over Varuna, and with BubbleTea filling bubbles with inference prefill, up to 94% GPU utilization ([Palak et al.](https://arxiv.org/html/2411.14458v2)). ETH Zürich's CrossPipe solved for pipeline schedules under latency and bandwidth limits, up to 33.6% faster than standard schedules ([Chen et al.](https://arxiv.org/html/2507.00217v1)).
- **Vendors build the tier (2025).** NCCL published cross-DC support (Jul), Broadcom announced Jericho4 for DCs up to 100 km apart (Aug), NVIDIA announced Spectrum-XGS (Aug), Cisco shipped the 8223 on Silicon One P200 (Oct), and Microsoft described a dedicated AI WAN joining Fairwater sites (Nov).
- **Production write-ups (2026).** Meta described Prometheus's backend aggregation network (Feb), published the placement study behind it (May) and reported the Muse runs on it (Oct). Google DeepMind's Decoupled DiLoCo trained across four regions (Apr).

## ***How It Works***
---
*A multi-site cluster is a hierarchy at every layer: network fabrics joined by an aggregation tier, collectives that reduce locally before crossing, parallelism mapped so the outermost dimension is the most tolerant, and fault handling that drops a replica instead of the job.*

### The Aggregation Layer Between Sites

*Each building keeps its own non-blocking fabric. A super-spine joins those fabrics, deliberately oversubscribed, with routing that respects unequal capacity.*

Meta's Backend Aggregation (BAG) is the most detailed public example ([Meta, Feb 2026](https://engineering.fb.com/2026/02/09/data-center-engineering/building-prometheus-how-backend-aggregation-enables-gigawatt-scale-ai-clusters/); [Meta, Oct 2026](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/)):

- **Shape:** a hub-and-spoke, Ethernet super-spine above each building's spine layer, linking building fabrics 2 km to over 100 km apart. Inter-BAG capacity is 16 to 48 Pb/s per region pair.
- **Oversubscription:** about 4.5:1 from a building's L2 spine to BAG (4.98:1 in one example).
- **Hardware and optics:** modular Arista 7800-series chassis on Broadcom Jericho3, up to 432 × 800G ports per line card; 800G-ZR coherent optics beyond about 10 km.
- **Routing:** eBGP with link-bandwidth attributes for unequal-cost multipath, so traffic follows each path's remaining capacity even when degraded; damping limits churn after one link fails. BAG-to-BAG links are encrypted with MACsec.
- **Buffers:** shallow-buffer switches near the building edge, deep-buffer switches on long BAG-to-BAG runs, sized so PFC (lossless) still works.

```mermaid
architecture-beta
    group siteA(cloud)[Building A fabric]
    group siteB(cloud)[Building B fabric]
    service gpusA(server)[GPU racks and spines] in siteA
    service gpusB(server)[GPU racks and spines] in siteB
    service bagA(internet)[BAG deep buffer] in siteA
    service bagB(internet)[BAG deep buffer] in siteB
    gpusA:R -- L:bagA
    bagA:R -- L:bagB
    bagB:R -- L:gpusB
```

*Reading it:* each building is a full fabric; only the BAG hop crosses the long fiber, at roughly a quarter of the bandwidth the building could inject.

### Collectives That Know About Sites

*A topology-blind ring that zig-zags between sites crosses the long link many times. A site-aware ring crosses it the minimum number of times and spreads those crossings over many NICs.*

NCCL's cross-DC support, published in July 2025 ([Gillis, Mubarak and Nicely, NVIDIA](https://developer.nvidia.com/blog/nccl-deep-dive-cross-data-center-communication-and-network-topology-awareness)), works like this:

- **Fabric IDs:** the network plugin labels each NIC with an opaque 64-bit fabric ID; for InfiniBand it is encoded as `DC_ID * MAX_RAILS + RAIL_ID`. A new `getNetPath()` call reports whether two NICs are in the same DC, in different DCs, or disconnected. `NCCL_ALLNET_ENABLE=1` lets NCCL load several network plugins at once (say, RDMA inside a DC and TCP between).
- **Rings:** ranks are reordered within each DC, each DC's ring is cut open, and the loose ends are joined across DCs, giving $2(n_{DC}-1)$ cross-DC connections per ring. With `NCCL_SCATTER_XDC=1` each ring crosses through different nodes so one NIC does not carry it all; NVIDIA's simplified example: four 400 Gb/s NICs per node would need 1.6 Tb/s on one cross-DC link unscattered, 400 Gb/s scattered.
- **Trees:** a tree is built within each DC and the roots are chained, for depth $(n_{DC}-1) + \log_2 n_{nodes}$, with roots scattered across nodes.
- **Tuning knobs** for long links: more queue pairs per connection for RDMA, more sockets and threads per connection for TCP, larger buffers.

The post gives no measured benchmarks. The same hierarchy appears in frameworks as HSDP (shard inside a group, replicate across groups); Meta found hierarchical HSDP 6.83% faster at 1:16 oversubscription ([Li et al.](https://arxiv.org/pdf/2605.24326)). See [[Multi-GPU Communication - NVLink and NCCL]] for NCCL's internals.

### Placing Pipeline or Data Parallelism Outermost

*Data parallelism across sites sends a lot once per step; pipeline parallelism across sites sends little many times per step. Which wins depends on the model and the link.*

```mermaid
flowchart LR
    subgraph A[Site A]
        A1[TP and EP inside racks] --> A2[PP stages 1 to 4]
    end
    subgraph B[Site B]
        B1[TP and EP inside racks] --> B2[PP stages 1 to 4]
    end
    A2 <-->|DP-out: one gradient sync per step| B2
```

*DP-out (above):* each site holds whole model replicas and only gradients cross. *PP-out:* each site holds some pipeline stages and activations cross for every microbatch.

Meta's ScaleAcross Explorer (Harvard and Meta, May 2026) measured both on a testbed with fiber spools up to 500 km and in simulation at 100K GPUs ([Li et al.](https://arxiv.org/pdf/2605.24326)):

| Finding | Number |
|---|---|
| Dense models: DP-out usually wins | 28.47% faster for a 17B model at 1:16 |
| PP-out wins with few microbatches, and for MoE as experts and oversubscription grow | 49.4% faster at 1:16 with 128 experts |
| PP-out suffers more from latency | At 1,000 µs, iteration time ×1.30 for DP-out vs ×1.93 for PP-out |
| Fewer, larger microbatches cut cross-site point-to-point traffic | Part of the optimizer's changes |
| Explorer vs production config | Testbed up to 64.62% faster (17B dense) and 54.39% (40B MoE); 1.04 to 8.10% in 100K-GPU simulation |

Over slow cloud WANs the answer flips: Atlas puts PP across DCs and DP inside them, because one gradient sync of a whole replica over a few Gb/s is hopeless while activations are small ([Palak et al.](https://arxiv.org/html/2411.14458v2)). The rule of thumb: the scarcer the bandwidth, the more attractive it is to send activations instead of gradients, until latency per microbatch dominates.

### Transport and Congestion Control Over Distance

*Long links break assumptions built for microsecond fabrics. Vendors split on whether to absorb the problem with memory or avoid it with better signalling.*

| Approach | Example | Idea | Claim (vendor unless noted) |
|---|---|---|---|
| Deep-buffer router | Broadcom Jericho4 (Aug 2025) | HBM-backed buffers, 51.2 Tb/s, 3.2 Tb/s "hyper ports", DCs up to 100 km apart | Hyper ports 70% better link utilization than ECMP-bundled 800GbE ([The Register](https://www.theregister.com/2025/08/06/broadcom_jericho_4/)) |
| Deep-buffer router | Cisco 8223 on Silicon One P200 (Oct 2025) | Fully shared deep buffer absorbs surges and outage-driven traffic shifts | Shipping to unnamed hyperscalers; 65% less power than prior generation ([Cisco](https://blogs.cisco.com/sp/cisco-silicon-one-p200-powers-the-first-51-2t-scale-across-routing-systems)) |
| Shallow buffer, distance-aware | NVIDIA Spectrum-XGS (Aug 2025) | Network learns at connection setup whether peers share a DC; the switch picks routing and the SuperNIC sets injection rate accordingly; telemetry-based congestion control | Up to 1.9x NCCL all-reduce bandwidth vs off-the-shelf Ethernet in a 10 km test ([NVIDIA](https://developer.nvidia.com/blog/how-to-connect-distributed-data-centers-into-large-ai-factories-with-scale-across-networking/)) |
| Lossless with measured headroom | Meta BAG | Deep buffers on long runs, PFC headroom sized from measured cable length | In production ([Meta](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)) |

NVIDIA's argument against deep buffers is that draining them adds latency and jitter; Cisco's argument for them is that congestion control alone cannot prevent all buildup and "even minor packet loss" disrupts training. Neither side has published an independent head-to-head.

Two measured transport details from Meta's study ([Li et al.](https://arxiv.org/pdf/2605.24326)): per-packet spraying helps at 50 µs, but at 1,000 µs its per-queue-pair throughput capped at 16 Gb/s, making it slightly slower than plain ECMP with up to four queue pairs; and on an 8x-oversubscribed link, turning congestion control off was 0.89 to 1.52% faster, a hint that today's algorithms are tuned for short paths. See [[RDMA and Datacenter Transports]] for the transports themselves.

### Synchronizing Less Often

*When the network cannot be made fast enough, change the algorithm so it talks less. This is an optimization method, covered in depth in the AI and ML area; here is only its systems effect.*

- **DiLoCo:** each site trains independently for $H$ inner steps, then sites average their parameter changes with an outer optimizer step, so cross-site traffic drops by roughly $H$ ([Douillard et al.](https://arxiv.org/abs/2311.08105)).
- **Streaming DiLoCo (Jan 2025):** synchronizes parameter fragments in turn instead of all at once, overlaps sync with training and quantizes what is exchanged, reducing required bandwidth by two orders of magnitude at billion-parameter scale ([Douillard et al.](https://arxiv.org/abs/2501.18512)).
- **Decoupled DiLoCo (Apr 2026):** asynchronous learners and a synchronizer that tolerates stragglers and failures; in simulation 0.84 Gb/s vs 198 Gb/s across 8 data centers and 88% vs 27% goodput under high failure rates; a real 12B run across four US regions over 2 to 5 Gb/s, mixing TPU generations ([DeepMind](https://deepmind.google/blog/decoupled-diloco); [Douillard et al.](https://arxiv.org/abs/2604.21428)).

The systems trade: synchronous training gives one well-defined model state per step (easy [[Checkpointing]], reproducibility, debugging); DiLoCo-style training gives replicas that drift between syncs, which is closer to the eventual-consistency world of [[Replication]] than to lockstep.

### Failures, Spares and Power

*More sites mean more things to fail. The working pattern is to make the replica, not the job, the unit of failure, to keep spare capacity on hand, and to smooth the power draw that synchronous steps cause.*

- **Drop a replica, keep training.** When a data-parallel replica fails, Meta excludes it automatically and the rest keep synchronizing across BAG ([Meta OCP, Oct 2026](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)). DP-outermost layouts make this natural: a whole site can be a replica group. See [[Collective Communication]] on shrink and grow.
- **Provision spares.** Prometheus runs 64 of 72 GPUs per NVL72 rack, keeps 8 as in-rack spares and holds about 2% extra racks; a 32,768-GPU run is provisioned 523 racks (37,656 GPUs), about 13% over the active footprint ([Meta, Oct 2026](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/)).
- **Checkpoints across sites.** Asynchronous, delta and in-memory staged checkpoints go to multi-tier storage (ibid.); with several sites, where the durable copy lives becomes a placement decision. See [[Checkpointing]].
- **Power swings.** Synchronized steps swing cluster load by 30 to 40%, and starting or pausing a big job moves tens of megawatts in seconds. Meta's Dynamo Dimmer lowers GPU power caps as the cluster nears its electrical ceiling instead of stopping jobs, backed by rack batteries, capacitor trays and site battery storage (ibid.). Spreading a job across several grid regions is one of Epoch's arguments for multi-site training ([Epoch AI](https://epoch.ai/blog/could-decentralized-training-solve-ais-power-problem)).
- **Slow, not dead.** A degraded long link or a fail-slow optic stalls every step without tripping a failure detector; UCMP routing and plane draining are the network's answer ([[Gray and Fail-Slow Failures]]).

## ***Where It Is Now***
---
*As of November 2026, synchronous training across buildings tens of km apart is in production at Meta and Microsoft, purpose-built hardware is shipping, and cross-region training at frontier scale is still mostly research or unpublished.*

- **Meta Prometheus (Oct 2026):** hundreds of thousands of GPUs across interconnected buildings in New Albany, Ohio, heading to about 1 million; building fabrics joined 2 km to over 100 km apart; first phase trained the Muse models, including Muse Wonder, with goodput above 85% for pre-training and above 90% for RL; interruptions fell 99% from a mid-2025 peak near 1,000 per 8K GPUs per day ([Meta](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/)). Meta says the direction is jobs spanning regions "tens, hundreds, or thousands of kilometers" apart, and it is working on scheduling that sends less collective traffic across BAG ([Meta OCP](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)).
- **Microsoft Fairwater (Nov 2025):** a dedicated AI WAN joins the Atlanta and Wisconsin sites and older supercomputers, built on "over 120,000 new fiber miles", letting pre-training, fine-tuning, RL and synthetic data work be placed across sites; Microsoft calls the speed of light "now a key bottleneck" ([Microsoft](https://blogs.microsoft.com/blog/2025/11/12/infinite-scale-the-architecture-behind-the-azure-ai-superfactory/)). It gives no cross-site bandwidth or latency figures.
- **Google DeepMind (Apr 2026):** Decoupled DiLoCo trained 12B across four US regions on 2 to 5 Gb/s ([DeepMind](https://deepmind.google/blog/decoupled-diloco)). Google has not published how its frontier runs since Gemini 1 span sites.
- **Hardware:** Jericho4 (sampling Aug 2025), Cisco 8223 (shipping Oct 2025) and Spectrum-XGS (CoreWeave among the first named users, [NVIDIA, Aug 2025](https://nvidianews.nvidia.com/news/nvidia-introduces-spectrum-xgs-ethernet-to-connect-distributed-data-centers-into-giga-scale-ai-super-factories)) all target this tier. Meta announced open-source MetaRoCE implementations at OCP in October 2026, though it does not tie MetaRoCE to scale-across ([Meta OCP](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/)).
- **Software:** NCCL's cross-DC topology awareness is public; placement optimizers like ScaleAcross Explorer and CrossPipe are research code.
- **What is not public:** OpenAI, Anthropic, xAI and Google do not publish per-run multi-site layouts. Claims about Spectrum-XGS, Jericho4 and P200 performance are vendor numbers from single configurations.

## ***Trade-offs & Open Problems***
---
*Every choice here moves cost between the network, the algorithm and operations. The biggest open question is whether synchronous training stays viable as sites move from tens to thousands of km apart.*

| Choice | Gains | Costs |
|---|---|---|
| One giant campus | Simplest, fastest network, one failure domain to reason about | Power and grid interconnection queues cap it near 1 GW |
| Several nearby buildings (≤100 km, private fiber) | Synchronous training still works with DP-out | Oversubscribed links, deep-buffer or smart-NIC gear, bigger blast radius |
| Regions apart | Access to more power, grid diversity | Latency forces low-communication algorithms or heavy pipelining |
| DP across sites | Few, large, overlappable transfers; replica-level fault handling | Needs high bandwidth; whole gradient crosses each step |
| PP across sites | Small transfers, works on thin WANs | Latency on the critical path, more bubbles, more loss-sensitive |
| Deep buffers | Absorb bursts and failovers, keep PFC lossless | Cost, power, queueing delay and jitter |
| Shallow buffers plus smart congestion control | Low, predictable latency | Depends on fast telemetry and vendor-specific NICs |
| Synchronous | One model state, simple checkpoints | Every step waits for the slowest link |
| DiLoCo family | Orders of magnitude less bandwidth, failure tolerance | Replica drift, new hyperparameters, unproven at frontier scale |

**Open problems:**

- **Synchronous at continental distance.** No public report shows synchronous frontier training across sites thousands of km apart; Meta's stated direction implies it is coming.
- **Low-communication at frontier scale.** Decoupled DiLoCo reached 12B and Covenant-72B reached 72B, but frontier-size evidence is missing (see [[Distributed Training]]).
- **Congestion control for long, oversubscribed links.** Meta's finding that disabling congestion control helped slightly on an 8x-oversubscribed long link suggests the algorithms are not yet designed for this tier.
- **Independent benchmarks.** The deep-buffer versus shallow-buffer argument is fought with vendor numbers.
- **Correlated failures.** Sites can share software, configuration and control-plane dependencies, the same trap [[Zonal Isolation and Cell-Based Architecture]] describes for cloud zones.
- **Scheduling across generations.** Microsoft and Google both mix hardware generations across sites; gang scheduling a job over heterogeneous sites is open ([[Gang and Topology-Aware Scheduling]]).

## ***Resources***
---
*Primary sources first: Meta's Prometheus papers and posts are the most detailed public account of a production multi-building cluster, and NVIDIA's NCCL post is the clearest description of site-aware collectives.*

**Papers**
- [ScaleAcross Explorer: Exploring Communication Optimization for Scale-Across AI Model Training](https://arxiv.org/pdf/2605.24326): Li et al. (Harvard and Meta), May 2026. DP-out vs PP-out, transport over distance.
- [Decoupled DiLoCo for Resilient Distributed Pre-training](https://arxiv.org/abs/2604.21428): Douillard et al. (Google DeepMind), Apr 2026.
- [CrossPipe: Towards Optimal Pipeline Schedules for Cross-Datacenter Training](https://arxiv.org/html/2507.00217v1): Chen, Kubicek, Huang and Hoefler (ETH Zürich), Jun 2025.
- [Streaming DiLoCo with overlapping communication](https://arxiv.org/abs/2501.18512): Douillard et al., Jan 2025.
- [Improving training time and GPU utilization in geo-distributed language model training (Atlas and BubbleTea)](https://arxiv.org/html/2411.14458v2): Palak et al. (Microsoft Research India), Nov 2024.
- [DiLoCo: Distributed Low-Communication Training of Language Models](https://arxiv.org/abs/2311.08105): Douillard et al., Nov 2023.
- [Gemini: A Family of Highly Capable Multimodal Models](https://arxiv.org/pdf/2312.11805): Gemini Team, Dec 2023. Training infrastructure section.
- [Gaia: Geo-Distributed Machine Learning Approaching LAN Speeds](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/hsieh): Hsieh et al., NSDI 2017.

**Engineering posts**
- [Inside Prometheus, Meta's gigawatt-scale supercluster](https://engineering.fb.com/2026/10/19/data-center-engineering/inside-prometheus-meta-gigawatt-scale-supercluster/): Meta, Oct 2026.
- [OCP Summit 2026: scale-up, scale-out and scale-across networks](https://engineering.fb.com/2026/10/12/open-source/ocp-summit-2026-powering-ai-with-open-innovations-in-scale-up-scale-out-and-scale-across-networks/): Meta, Oct 2026.
- [Building Prometheus: backend aggregation](https://engineering.fb.com/2026/02/09/data-center-engineering/building-prometheus-how-backend-aggregation-enables-gigawatt-scale-ai-clusters/): Meta, Feb 2026.
- [Infinite scale: the architecture behind the Azure AI superfactory](https://blogs.microsoft.com/blog/2025/11/12/infinite-scale-the-architecture-behind-the-azure-ai-superfactory/): Microsoft, Nov 2025.
- [NCCL Deep Dive: Cross Data Center Communication and Network Topology Awareness](https://developer.nvidia.com/blog/nccl-deep-dive-cross-data-center-communication-and-network-topology-awareness): NVIDIA, Jul 2025.
- [Decoupled DiLoCo](https://deepmind.google/blog/decoupled-diloco): Google DeepMind, Apr 2026.

**Vendor material (claims, not benchmarks)**
- [How to connect distributed data centers with scale-across networking](https://developer.nvidia.com/blog/how-to-connect-distributed-data-centers-into-large-ai-factories-with-scale-across-networking/) and [Spectrum-XGS announcement](https://nvidianews.nvidia.com/news/nvidia-introduces-spectrum-xgs-ethernet-to-connect-distributed-data-centers-into-giga-scale-ai-super-factories): NVIDIA, Aug and Sep 2025.
- [Cisco Silicon One P200 powers the first 51.2T scale-across routing systems](https://blogs.cisco.com/sp/cisco-silicon-one-p200-powers-the-first-51-2t-scale-across-routing-systems): Cisco, Oct 2025.
- [Broadcom's Jericho4 ASICs just opened the door to multi-datacenter AI training](https://www.theregister.com/2025/08/06/broadcom_jericho_4/): The Register, Aug 2025.

**Analysis**
- [Could decentralized training solve AI's power problem?](https://epoch.ai/blog/could-decentralized-training-solve-ais-power-problem): Sevilla and Troynikov, Epoch AI, Oct 2025.
- [Multi-Datacenter Training: OpenAI's Ambitious Plan To Beat Google's Infrastructure](https://newsletter.semianalysis.com/p/multi-datacenter-training-openais): SemiAnalysis, Sep 2024 (partly paywalled).

## ***Related Notes***
---
*GPU Cluster Infrastructure and Collective Communication explain the single-site machinery this note stretches across sites; Distributed Training covers the optimizer side of training with less communication.*

- [[GPU Cluster Infrastructure]] — The scale-up and scale-out tiers, ring all-reduce math, and the first summary of training across data centers.
- [[Collective Communication]] — Ring, tree and hierarchical algorithms, and shrink/grow fault tolerance.
- [[Distributed Training]] — Parallelism types, DiLoCo, Decoupled DiLoCo and Covenant-72B in depth (AI & ML area).
- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL internals from the GPU programmer's side (GPU Programming area).
- [[RDMA and Datacenter Transports]] — RoCE, PFC, the bandwidth-delay product and new lossy transports.
- [[Checkpointing]] — Where state goes when a multi-site job fails.
- [[Zonal Isolation and Cell-Based Architecture]] — Sites as failure domains and the correlated-failure trap.
- [[Gang and Topology-Aware Scheduling]] — Placing a job's ranks so traffic stays on the right tier.
- [[Gray and Fail-Slow Failures]] — Slow links and optics that stall lockstep training.
- [[Tail Latency and Hedging]] — Stragglers, and why hedging does not rescue a lockstep step.
- [[Replication]] — The consistency trade that low-communication training makes.
- [[Hardware-Enabled Compute Governance]] — Why low-bandwidth training matters to rules that count compute per site or cap cluster size.
