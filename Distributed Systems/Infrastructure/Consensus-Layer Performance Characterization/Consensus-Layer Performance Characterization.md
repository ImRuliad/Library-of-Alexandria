---
aliases:
  - CL Performance Characterization
  - Consensus Layer Performance Characterization
  - Xatu
  - ethPandaOps Xatu
  - Perf-nets
  - Slot Time Budget Measurement
tags:
  - distributed-systems
  - infrastructure
  - observability
  - measurement
  - ethereum
  - consensus
  - networking
  - latency
status: complete
sources:
  - https://notes.ethereum.org/@CarlBeek/QuickSlots
  - https://notes.ethereum.org/@ethpandaops/xatu-overview
  - https://ethpandaops.io/data/xatu/
  - https://ethpandaops.io/posts/xatu-consensus-layer-p2p/
  - https://ethpandaops.io/posts/contribute-to-xatu-data/
  - https://ethpandaops.io/posts/ethpandaops-in-2026/
  - https://ethpandaops.io/posts/gaslimit-scaling/
  - https://ethpandaops.io/posts/60m-gas-sepolia-hoodi/
  - https://notes.ethereum.org/@ethpandaops/berlinterop-perf
  - https://notes.ethereum.org/@ethpandaops/network-limit-devnets
  - https://cperezz.github.io/bloatnet-website
  - https://investigations.ethpandaops.io/
  - https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation
  - https://investigations.ethpandaops.io/2026-06/self-built-block-timing
  - https://investigations.ethpandaops.io/2026-02/bimodal-aggregate-attestations
  - https://investigations.ethpandaops.io/2026-01/timing-games
  - https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot
  - https://ethresear.ch/t/an-analysis-of-attestation-timings-in-a-6-s-slot/23016
  - https://ethresear.ch/t/deep-diving-attestations-a-quantitative-analysis/20020
  - https://ethresear.ch/t/block-arrivals-home-stakers-bumping-the-blob-count/21096
  - https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018
  - https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801
  - https://ethresear.ch/t/effects-of-latency-reduction-on-staking-revenue/24528
  - https://probelab.io/talks/insights-from-block-propagation-in-the-ethereum-p2p-network/
  - https://hackmd.io/@nixorokish/short-slots-ethp2p
  - https://notes.ethereum.org/@miloss/Prototyping_EIP-7782
  - https://ethereum-magicians.org/t/eip-8198-quick-slots/28057
  - https://katemgrey.substack.com/p/the-slot-is-a-time-budget
  - https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips
  - https://eips.ethereum.org/EIPS/eip-8292
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Slot as a Pipeline|The Slot as a Pipeline]]
    - [[#Release Time Versus Dispersion|Release Time Versus Dispersion]]
    - [[#Tails, Vantage Points and Who Is Late|Tails, Vantage Points and Who Is Late]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Xatu: Sentries, Cannon, Hermes and Contributoor|Xatu: Sentries, Cannon, Hermes and Contributoor]]
    - [[#Block and Blob Arrival|Block and Blob Arrival]]
    - [[#Attestations, Subnets and Aggregation|Attestations, Subnets and Aggregation]]
    - [[#Who Is Late: Entities, Builders and Clients|Who Is Late: Entities, Builders and Clients]]
    - [[#Perf-nets: What the Execution Layer Did|Perf-nets: What the Execution Layer Did]]
    - [[#What a CL Perf-net Would Add|What a CL Perf-net Would Add]]
    - [[#Worked Example: Spending a 4-Second Budget|Worked Example: Spending a 4-Second Budget]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Before Ethereum can shorten its slot or move a deadline, it has to know where each second of the slot actually goes and how close the slowest honest participants are to the edge. That knowledge comes mostly from one public data set (ethPandaOps' Xatu), a handful of research write-ups built on it, and test networks that load one resource at a time. The execution layer did this systematically for gas limits; the consensus layer's version, "phase 2" of quick slots, was planned but never published as a report.*

- **The question.** Carl Beekhuizen's quick-slots plan put it plainly: "We simply don't know where all the CL bottlenecks are or how close we are to them." Phase 2 was meant to map networking, blob propagation, attestation aggregation and local building before any slot cut ([Quick Slots, Feb 2026](https://notes.ethereum.org/@CarlBeek/QuickSlots); [[Quick Slots and Slot Deadlines]]).
- **The instrument.** Xatu captures beacon-node events, canonical chain data and libp2p gossip from ethPandaOps nodes and opted-in community nodes into ClickHouse, at about 1.35 million events per minute, with public Parquet exports ([Xatu overview](https://notes.ethereum.org/@ethpandaops/xatu-overview); [Xatu CL P2P](https://ethpandaops.io/posts/xatu-consensus-layer-p2p/)).
- **What it shows (2025 to 2026).** Blocks *disperse* fast (about 0.2 s at the median for a 73 KB block, under 1.3 s at p99 even for the largest blocks), but they are *released* late, around 1.45 s into the slot for relay blocks, so most of the apparent "propagation" is builder timing ([ethPandaOps, May 2026](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation); [Jun 2026](https://investigations.ethpandaops.io/2026-06/self-built-block-timing)). The tails come from blobs, specific operators and specific client behaviours, not from the median node.
- **The gap (Dec 19, 2026).** No consensus-layer perf-net report or phase 2 write-up turned up in this run's searches. Quick slots left Hegotá on Nov 12, 2026, with the developers' chair having said in October that "we still want some more data to validate the change from twelve to ten" ([Kate M Grey](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)).

## ***The Problem***

---

*A deadline is a bet about the slowest messages an honest node will see. Averages say little about that; you need the tail, broken down by cause, and measured from enough places that the tail you see is the network's and not your probe's.*

Every in-slot deadline in Ethereum (attest at 4 s today, 3 s under [[Enshrined Proposer-Builder Separation|Gloas]]) is a synchrony assumption ([[Failure Models]]). If a block or its blobs reach an attester after the deadline, the attester votes for the parent, loses its head reward, and if enough attesters do so, the block can be reorged ([[Proposer Boost and Reorg Attacks]]). So the operational questions are:

- **Where does the time go?** Building, waiting for bids, gossip, validation, execution, blob or column checks, fork choice, signing, attestation gossip, aggregation.
- **Whose time?** A median node in a data centre and a home staker on a slow uplink live in different slots.
- **What moves the tail?** Block size, blob count, client release, operator setup, geography, time-of-day load.

Without these, every proposal to change the slot (shorter slots, bigger blocks, more blobs, larger post-quantum signatures) is argued from intuition. The execution layer faced the same problem with gas limits and answered it with benchmarks and dedicated performance networks; the consensus layer has a rich public data set but no equivalent systematic campaign ([Quick Slots](https://notes.ethereum.org/@CarlBeek/QuickSlots); [ethPandaOps, Jun 2025](https://ethpandaops.io/posts/gaslimit-scaling/)).

## ***Foundations***

---

*Three ideas make the measurements readable: the slot is a pipeline of dependent steps, "seen at time t" mixes when a block was released with how fast it spread, and a tail measured from a few probes is not automatically the network's tail.*

### The Slot as a Pipeline

For one attester, the time at which it can vote is roughly a sum of stages:

$$
t_{\text{ready}} = t_{\text{release}} + t_{\text{dispersion}}(\text{size}, \text{node}) + t_{\text{import}}(\text{gas}, \text{blobs}, \text{client}) + t_{\text{forkchoice}} + t_{\text{sign}}
$$

**In plain English:** a node can attest once the proposer (or its relay) has published the block, the gossip mesh has carried it to this node, the node has validated and executed it (and has its blobs or data columns), updated its head and got a signature from its validator client. The node is on time if $t_{\text{ready}}$ is before the attestation deadline. **Example:** release 1.45 s, dispersion 0.3 s, import 0.34 s and 0.1 s for fork choice and signing gives about 2.2 s, comfortably before a 4 s deadline but only 0.8 s inside a 3 s one. A full worked budget is in [[#Worked Example: Spending a 4-Second Budget|the worked example]].

After the vote the pipeline continues: attestations gossip on one of 64 subnets, aggregators collect them, and aggregates must reach the next proposer before the slot ends ([[Proof-of-Stake Consensus]]). Each stage has its own deadline and its own tail.

### Release Time Versus Dispersion

The most common metric in Ethereum dashboards is "seen since slot start": when a probe first saw a block, measured from the slot boundary. ethPandaOps' May 2026 investigation showed why that is misleading on its own. Measured from slot start, a 9 KB block arrives at a median of 1,505 ms and a 238 KB block at 2,122 ms, which looks like 3.7 ms per KB. Measured from $t_{\text{first}}$, the first sighting by any sentry, the same blocks disperse in 104 ms and 348 ms at the median, about 0.9 ms per KB ([Block Size vs. Propagation](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation)).

**The point:** most of the apparent size effect is *when large blocks are released* (they come from builders who wait for bids), not how long gossip takes to carry the extra bytes. Any characterization that wants to know whether the network can handle bigger blocks or shorter slots has to separate the two.

### Tails, Vantage Points and Who Is Late

- **Percentiles, not means.** A deadline set at the median fails half the network. Studies here report p95 and p99 ([[Metrics Pipelines and Histograms]] on why percentiles must be computed from full distributions).
- **Vantage points.** A probe sees a block when *it* receives it. ethPandaOps' Hermes-based libp2p capture runs in two regions and warns that it "does not provide a complete picture of the network"; community sentries add home-staker vantage points but "cannot be validated" ([Xatu CL P2P](https://ethpandaops.io/posts/xatu-consensus-layer-p2p/); [RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)).
- **Instrument overhead.** The beacon API event stream has no ordering or delivery guarantees, so ethPandaOps treats its results as worst case; a 2024 analysis notes 50 to 300 ms of recording overhead left in the data ([60M gas post](https://ethpandaops.io/posts/60m-gas-sepolia-hoodi/); [Block Arrivals, Home Stakers](https://ethresear.ch/t/block-arrivals-home-stakers-bumping-the-blob-count/21096)).
- **Attribution is probabilistic.** Entities come from labelling services (ethseer, MigaLabs) and clients from fingerprinting (blockprint), both imperfect ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot); [Deep Diving Attestations](https://ethresear.ch/t/deep-diving-attestations-a-quantitative-analysis/20020)).

This is the same discipline as [[Gray and Fail-Slow Failures|fail-slow detection]] in data centres: the slow minority, not the average, decides whether a deadline holds.

## ***How We Got Here***

---

*Measurement grew alongside each scaling decision: blobs in Dencun, the blob increase in Pectra, the gas-limit climb of 2025, PeerDAS in Fusaka, and then the question of shorter slots in 2026.*

```mermaid
timeline
    title Measuring Ethereum's consensus layer
    2024 : Deep Diving Attestations, one month of votes (Jul)
         : Xatu libp2p tables public as Parquet (Aug)
         : Contributoor and community sentries (Oct)
         : Home-staker block arrivals and the blob count (Nov)
    2025 : Network-limit devnets for the Pectra blob increase
         : 60M gas measured on Sepolia and Hoodi (May)
         : perf-devnets, bloatnet, 45M gas cleared (Jun)
         : RIG 6 s attestation study (Sep)
    2026 : PeerDAS propagation by blob count (Jan)
         : ethPandaOps investigations site (Jan to Jul)
         : Quick slots phase 2 proposed (Feb)
         : Short-slots networking session (May)
         : Quick slots out of Hegota (Nov 12)
```

- **2024: attestations and blobs.** Nero_eth's July 2024 study of one month of mainnet found about 1.56% of head votes missed per slot, and that blocks published after about 1.7 s cost over 4,000 head votes (12.5% of the committee) on average ([Deep Diving Attestations](https://ethresear.ch/t/deep-diving-attestations-a-quantitative-analysis/20020)). In August ethPandaOps published its Hermes-captured gossip tables as Parquet; in October it opened the data set to community nodes through contributoor; in November Sam Calder-Mason used six weeks of mostly home-staker data to argue that locally built blocks could carry up to 14 blobs while keeping 95% of arrivals under 4 s ([Xatu CL P2P](https://ethpandaops.io/posts/xatu-consensus-layer-p2p/); [contribute to Xatu](https://ethpandaops.io/posts/contribute-to-xatu-data/); [Block Arrivals, Home Stakers](https://ethresear.ch/t/block-arrivals-home-stakers-bumping-the-blob-count/21096)).
- **2025: load one resource at a time.** For the Pectra blob increase, ethPandaOps ran network-limit devnets of about 1M validators on 516 hosts in 10 regions with capped bandwidth; performance "starts to only degrade meaningfully" below 30/15 Mbps ([network-limit devnets](https://notes.ethereum.org/@ethpandaops/network-limit-devnets)). For gas limits it ran perf-devnets and bloatnet (below). In September Maria Silva's RIG study measured attestation timing for a hypothetical 6 s slot ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)).
- **2026: the slot itself.** Chainbound measured Fusaka's PeerDAS tails by blob count (Jan). ethPandaOps launched a public investigations site with 27 studies from January to July. Beekhuizen's quick-slots plan made CL characterization an explicit phase (Feb), and a May networking session laid out simulations and test branches for 10, 8 and 6 s (below). Quick slots were moved to Declined for Inclusion on Nov 12 ([[Quick Slots and Slot Deadlines]]).

## ***How It Works***

---

*Follow the measurement chain from probe to conclusion: what Xatu captures and how, what the block, blob and attestation numbers say, who the tails belong to, how the execution layer built perf-nets, and what a consensus-layer equivalent would have to add.*

### Xatu: Sentries, Cannon, Hermes and Contributoor

Xatu is "a distributed monolith": one binary run in several modes that only captures and ships data; storage and analysis are ClickHouse, Vector, Kafka and Grafana downstream ([Xatu overview](https://notes.ethereum.org/@ethpandaops/xatu-overview)).

```mermaid
flowchart LR
    subgraph Probes
        S[Sentry: beacon API event stream]
        C[Cannon: canonical chain data]
        H[Hermes + Xatu: libp2p gossipsub trace]
        M[Mimicry / Discovery: EL p2p]
        K[Community nodes via contributoor]
    end
    S --> X[Xatu server]
    C --> X
    H --> X
    M --> X
    K --> X
    X --> V[Vector -> Kafka]
    V --> CH[(ClickHouse 3 shards x 2 replicas)]
    V --> S3[(S3 / public Parquet)]
    CH --> T[dbt and xatu-cbt models]
    T --> L[Lab dashboards and investigations]
```

| Mode | Captures | Notes |
|---|---|---|
| Sentry | Beacon node events (blocks, attestations, head, reorgs, blobs) | 5 instances per network, one per client family ([overview](https://notes.ethereum.org/@ethpandaops/xatu-overview)) |
| Cannon | Canonical beacon chain data | Ground truth for which blocks and votes made it |
| Hermes + Xatu | Gossipsub messages for blocks, attestations, blob sidecars | Public Parquet since Aug 2024; invalid signatures not filtered ([CL P2P](https://ethpandaops.io/posts/xatu-consensus-layer-p2p/)) |
| Mimicry, Discovery | Execution-layer p2p and mempool | Feeds transaction-flow analysis |
| Contributoor | Head, block, blob sidecar, reorg and finality events from opted-in nodes | Node IDs re-hashed with a private salt; IP and coordinates always redacted; geo by city, country, continent or none ([contribute](https://ethpandaops.io/posts/contribute-to-xatu-data/)) |

Scale, from ethPandaOps' overview: about 1.35 million events per minute; the attestation table alone held 283 billion rows (120 TiB uncompressed, 4.17 TiB compressed) for about nine months of mainnet; mainnet attestations are kept for 40 months. In January 2026 ethPandaOps said its 115 xatu-cbt transformation models power the Lab and would be opened to the community, and that it would move beyond its historical consensus-layer focus toward execution timing and L2 data ([overview](https://notes.ethereum.org/@ethpandaops/xatu-overview); [ethPandaOps in 2026](https://ethpandaops.io/posts/ethpandaops-in-2026/)). ProbeLab runs a separate Hermes-based pipeline and dashboard with the EF and ethPandaOps ([ProbeLab, Devcon SEA](https://probelab.io/talks/insights-from-block-propagation-in-the-ethereum-p2p-network/); [[Gossipsub and Its Successors]]).

### Block and Blob Arrival

| Study | Window | Finding |
|---|---|---|
| ethPandaOps, Block Size vs. Propagation | Apr 25 to May 2, 2026; 50,318 blocks | Pure dispersion: 9 KB p50 104 ms, p99 427 ms; ~238 KB p50 348 ms, p99 1,248 ms. MEV-Boost and local blocks disperse identically; p99 stays under 1.3 s for the largest bin ([link](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation)) |
| ethPandaOps, When Self-Built Blocks Arrive | May 2026; 222,430 blocks | 6.7% self-built. Registered self-builders arrive ~1.45 s (they wait ~1 s for bids, matching relay blocks); unregistered ones ~0.51 s; by operator 0.26 to 3.0 s ([link](https://investigations.ethpandaops.io/2026-06/self-built-block-timing)) |
| RIG, 6 s slot study | ~1 week, Aug 2025; 51,139 slots | p95 from relay publish to arrival ~0.8 s; p95 from slot start ~3.3 s ([link](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)) |
| Decipher (wanify), post-Pectra | Jan 1 to Aug 27, 2025 | Median block propagation 1,887 → 1,832 ms, blob 1,877 → 1,744 ms; reorg rate 0.1224% → 0.1121%; blocks over 500 kB had a 2.05% chance of passing 4 s ([link](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018)) |
| Chainbound, PeerDAS | Nov to Dec 2025 | Under BPO1 the median improved 100 to 200 ms, but p99 passed 5 s at 9+ blobs and reached 12.4 s at 15 ([link](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801)) |

The fitted dispersion lines from the May 2026 investigation are

$$
p_{50} \approx 132 + 0.93\,s \ \text{ms}, \qquad p_{99} \approx 655 + 3.66\,s \ \text{ms}
$$

with $s$ the compressed (post-snappy) size in KB. **In plain English:** every extra KB costs under a millisecond for the typical node but nearly 4 ms for the slowest 1%, and there is a fixed floor of about 0.13 s (median) to 0.66 s (tail) whatever the size. **Example:** a 184 KB block gives $655 + 3.66 \times 184 \approx 1{,}328$ ms at p99; a 73 KB block gives $132 + 0.93 \times 73 \approx 200$ ms at p50, matching the article's own examples. The article warns that per-pair network conditions add much more variance within a size bin than size does ([link](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation)).

Blobs are where the tail lives. A reply to the Chainbound post from StereumLabs, using its own bare-metal fleet rather than Xatu, found Lodestar's data-column gossip verification at 126 ms p95 and 459 ms p99, against 9 to 14 ms p95 for the other clients on the same hardware, and argued that client fixes and network changes must be measured separately so one isn't credited for the other ([PeerDAS thread](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801)). See [[Data Availability Sampling]] for why columns replaced whole blobs.

### Attestations, Subnets and Aggregation

- **Subnet speed.** In missed slots, where every validator attests at 4 s with no block to wait for, every subnet reached a two-thirds supermajority in under 830 ms (mean 640 ms); the per-subnet p95 averaged 1,572 ms ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)). That isolates attestation gossip from block arrival.
- **What makes votes late.** 11.1% of attestations in normal slots arrived after 4.5 s. In a logistic regression, gas used and blob count raised the odds of lateness; a gradient-boosted model found the attester's entity the strongest feature, and the author's conclusion is that entity is the main driver ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)). One operator's misconfiguration, once fixed, cut the overall missed-slot p95 from 2,066 to 1,782 ms.
- **A client artifact in the aggregates.** Aggregate arrivals on mainnet had a second peak 14 to 16 s after slot start, about 28% of observations. 95.2% of those were repeats of earlier messages, the tail tracked the next block's arrival (r = 0.91), and about 51% of Prysm peers' observations sat in the tail versus about 1% for Lighthouse. The hypothesis: Prysm queues an aggregate whose block it lacks and later republishes it as a new message ([Bimodal Aggregate Attestations, Feb 2026](https://investigations.ethpandaops.io/2026-02/bimodal-aggregate-attestations)). Without this, a naive aggregate-latency chart would show a fat tail that isn't network delay.
- **Bandwidth that buys nothing.** At a May 2026 networking session, `IHAVE` gossip was put at about 25 to 33% of bandwidth on attestation subnets and "almost never used", with "strong consensus to remove IHAVE for attestation subnets"; simulations showed a 1,000-member committee reaching aggregators in about the same ~800 ms as mainnet, and an 8,000-node subnet with a 1,000-member committee in about 1.5 s ([session notes, May 1, 2026](https://hackmd.io/@nixorokish/short-slots-ethp2p); [[Gossipsub and Its Successors]]).
- **Revenue sensitivity.** Using Xatu, Rated and relay data, one 2026 study put mainnet head-vote accuracy at about 98.6% and modeled 50 to 150 ms less latency raising it to 98.8 to 99.1% ([Effects of Latency Reduction, Mar 2026](https://ethresear.ch/t/effects-of-latency-reduction-on-staking-revenue/24528)). This is a model from historical data, not a measured change.

### Who Is Late: Entities, Builders and Clients

| Cause | Evidence |
|---|---|
| Proposer timing games | Of 453 entities scored by median block arrival (Jan 13 to 20, 2026), 18 were more than two standard deviations late ([Timing Games](https://investigations.ethpandaops.io/2026-01/timing-games)); see [[Proposer Boost and Reorg Attacks]] |
| Operator setup | Self-built blocks by operator range from ~0.26 to 3.0 s ([Self-Built Blocks](https://investigations.ethpandaops.io/2026-06/self-built-block-timing)); in 2024 some large operators attested 4 to 6 s into the slot ([Deep Diving](https://ethresear.ch/t/deep-diving-attestations-a-quantitative-analysis/20020)) |
| Blob load | Attestation failure p95 rose from 2.4% at 1 blob to 7% at 15 blobs under BPO1 ([Chainbound](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801)) |
| Client behaviour | Prysm aggregate republish; Lodestar column verification ([aggregates](https://investigations.ethpandaops.io/2026-02/bimodal-aggregate-attestations); [StereumLabs reply](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801)) |
| Middleware | A burst of attestations exactly at 4 s, attributed to distributed-validator and signing middleware ([session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p)) |

The pattern matters for slot design: the median node has slack, so shortening the slot mostly pushes *specific* operators, clients and blob-heavy slots over the line. That is a distributional question (who loses rewards) as much as a safety one.

### Perf-nets: What the Execution Layer Did

The execution layer's gas-limit climb in 2025 is the template Beekhuizen pointed to ("bloat-nets, perf-nets, and benchmarks") ([Quick Slots](https://notes.ethereum.org/@CarlBeek/QuickSlots)):

| Tool | What it is | What it answered |
|---|---|---|
| perf-devnet-0 | Fresh network pushed to the largest gas limits | Raw throughput ceiling ([Berlin interop plan](https://notes.ethereum.org/@ethpandaops/berlinterop-perf)) |
| perf-devnet-1 | Mainnet [[Testnet Lifecycle and Shadow Forks\|shadow fork]] at 100M gas with realistic load | Block processing under mainnet state ([gas limit scaling](https://ethpandaops.io/posts/gaslimit-scaling/)) |
| bloatnet | Network with state grown toward 2x mainnet | State-access bottlenecks; the bloatnet site reports a high-severity one near 650 GB ([bloatnet](https://cperezz.github.io/bloatnet-website)) |
| gas-benchmarks, EEST, spamoor | Per-opcode and per-precompile benchmarks; load generator | Worst-case opcodes per client, cached and uncached |

The decision rule was explicit: "20M gas/sec × 4s" gives at most 80M gas per block, and the goal was every client's worst opcode above 20M gas/s (MODEXP excepted). In June 2025 ethPandaOps declared 45M "Ready for deployment!" with MODEXP the main remaining bottleneck ([gas limit scaling](https://ethpandaops.io/posts/gaslimit-scaling/)). For 60M, Xatu data from 16 Sepolia and 21 Hoodi nodes put p90 gossip arrival at 680 and 1,016 ms and extrapolated the 4 s crossing for the new-head event at 151M gas on Sepolia ([60M gas, May 2025](https://ethpandaops.io/posts/60m-gas-sepolia-hoodi/)). This is the same idea as [[Performance Regression Detection]]: a fixed benchmark, a threshold, and a gate.

### What a CL Perf-net Would Add

Nothing in this run's searches documents a perf-net built for consensus-layer timing. The closest pieces exist separately:

- **Bandwidth.** The network-limit devnets (above) and the 1,000-node glamsterdam-devnet-9 with 3M exited validators to inflate state ([[Testnet Lifecycle and Shadow Forks]], [[Non-Finality Resilience Testing]]).
- **Short-slot branches.** A 6 s EIP-7782 prototype in Geth and Prysm on a three-node Kurtosis network, with no published measurements ([Prototyping EIP-7782](https://notes.ethereum.org/@miloss/Prototyping_EIP-7782)); by May 2026 a six-second branch ran on Kurtosis and most clients had parameterized slot times in trunk ([session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p)).
- **Simulation.** Attestation subnet simulations, with a re-run planned using bit lists instead of validator IDs ([session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p), which name Shadow for the ETH-P2P broadcast benchmark but no simulator for the subnet runs; [[Network Simulation for Protocol Design]]).

What a CL equivalent of the EL's 20M gas/s rule would need, judging by the gaps above (my synthesis, not a published plan):

1. **Per-stage benchmarks per client:** block import, column verification, attestation and aggregate validation, fork-choice update, epoch processing at large registry sizes, each with p99 on reference hardware.
2. **A network at the target slot length** with mainnet-like geography, bandwidth tiers and validator count, loaded with realistic blocks and blobs.
3. **A decision rule:** for example, "99% of nodes ready by $X$% of the slot at $N$ blobs", so a slot length or deadline can be accepted or rejected the way 45M gas was.

The May 2026 session notes name the missing real-world reference: "Gnosis chain (5s slots)" as the best live comparison, and ask clients to inventory engineering work for 10, 8 and 6 s ([session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p)).

### Worked Example: Spending a 4-Second Budget

An illustrative mainnet slot today (pre-Gloas, deadline 4 s), stitching medians and tails from the sources above. Mixing percentiles like this overstates any one block; it is a budget, not a measurement.

| Stage | Median block | Slow block, slow node | Source |
|---|---|---|---|
| Release (relay, waiting for bids) | 1.45 s | 2.5 s (a late operator) | [Self-built](https://investigations.ethpandaops.io/2026-06/self-built-block-timing) |
| Dispersion, 184 KB | 0.30 s (p50 fit) | 1.33 s (p99 fit) | [Size vs propagation](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation) |
| Import (Teku fleet average, BPO1) | 0.34 s | 0.47 s (+ Lodestar's 126 ms p95 column check) | [StereumLabs reply](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801) |
| Fork choice, signing | 0.1 s | 0.1 s | assumed |
| **Ready to vote** | **~2.2 s** | **~4.4 s** | my arithmetic |

- **At 4 s:** the median attester has about 1.8 s of slack; the slow case is 0.4 s late and votes for the parent.
- **At 3 s (Gloas attestation deadline):** the median still fits with 0.8 s; under ePBS the execution payload moves out of this window, which is part of why Gloas could afford the earlier deadline ([[Enshrined Proposer-Builder Separation]]).
- **At 2.5 s (Gloas deadlines with 10 s slots):** the median has 0.3 s left, and anything released after about 1.8 s with median dispersion and import misses.

The lesson the data keeps repeating: release timing, not the network, consumes most of the budget, so a shorter slot is first a negotiation with proposers and builders and only then a gossip problem.

## ***Where It Is Now***

---

*As of December 19, 2026: the measurement infrastructure is mature and public, and many single-question studies exist. The systematic phase-2 campaign that quick slots called for did not report, and the slot-time question was deferred behind post-quantum work, which changes the budget again.*

- **Data.** Xatu and the Lab remain the shared source: nearly every 2025 to 2026 study above draws on them. The ethPandaOps investigations site listed 27 studies from January to July 2026, covering timing games, aggregate tails, block size, self-built timing and client CPU use, and none on epoch processing ([investigations](https://investigations.ethpandaops.io/)).
- **Phase 2.** No phase-2 report turned up in this run's searches of the EIP discussion, ethresear.ch and ethPandaOps. The EIP-8198 thread's only performance-related posts are test-suite results for synthetic 12 → 10 → 8 → 6 s eras and a September 24, 2026 call for "further performance data" before activation ([Ethereum Magicians](https://ethereum-magicians.org/t/eip-8198-quick-slots/28057)). The EF's September tier list set four conditions for an A rating (full specs, a prototype, downstream assessment and decoupled-consensus sign-off) without a performance one ([EF blog, Sep 7, 2026](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips)). At ACDC 188 (Oct 1) the chair wanted "some more data to validate the change from twelve to ten" ([Kate M Grey](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)). Quick slots were declined for Hegotá on Nov 12 ([[Quick Slots and Slot Deadlines]]).
- **The budget is moving the other way.** Post-quantum signatures make votes and aggregates much bigger and costlier: EIP-8292 (Jun 2026) cites about 11.0 s to prove a 1,000-signature aggregate on 2 cores, 3.7 s on 8 and 2.6 s on 16, and a target of propagating a roughly 256 KiB proof in under one second ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292); [[Post-Quantum Signature Aggregation]]). Characterizing *that* pipeline is the next version of this problem, and designs like [[Decoupled Consensus and Heartbeat Committees]] change which stages sit on the critical path.

## ***Trade-offs & Open Problems***

---

*The open questions are about methods as much as numbers: how to see the whole network from a few probes, how to separate behaviour from capacity, and how to turn many studies into a rule that can accept or reject a change.*

| Approach | Gains | Costs |
|---|---|---|
| Passive mainnet data (Xatu) | Real load, real operators, long history | Few vantage points, event overhead, can't test a slot length that doesn't exist |
| Devnets and perf-nets | Can try 6 s or 30 blobs; controlled | Synthetic load, homogeneous hardware, no timing games |
| Simulation (Shadow, [[Network Simulation for Protocol Design]]) | Large scale, cheap to sweep | Only as good as its latency and client models; Shadow charges no CPU time |
| Single-question studies | Fast, targeted | Different windows and definitions; hard to combine |

- **No decision rule.** The EL had "20M gas/s × 4 s"; the CL has no agreed equivalent for slot length or deadlines, so studies inform debate without settling it.
- **Behaviour versus capacity.** Release timing is chosen by proposers and builders; shortening the slot shifts their incentives ([[Proposer Boost and Reorg Attacks]]), so passive data cannot predict post-change timing.
- **Home-staker visibility.** Community sentries are opt-in and limited to known members, and bandwidth-limited nodes are exactly the ones a short slot hurts first ([contribute](https://ethpandaops.io/posts/contribute-to-xatu-data/); [network-limit devnets](https://notes.ethereum.org/@ethpandaops/network-limit-devnets)).
- **Separating causes.** Client regressions, network upgrades and operator changes land in the same weeks; StereumLabs' warning about crediting a client fix to a network change applies to every before-and-after study ([PeerDAS thread](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801); [[Performance Regression Detection]]).
- **Privacy of measurement.** Fine-grained gossip timing helps locate validators, which is why contributoor redacts IPs and coarsens geography ([[Validator Network Anonymity]]).

## ***Resources***

---

*Start with Beekhuizen's phase 2 description for the question, the Xatu overview for the instrument, the two ethPandaOps 2026 investigations on block size and self-built timing for the method, and the RIG study for attestations.*

- [Quick Slots plan](https://notes.ethereum.org/@CarlBeek/QuickSlots), Carl Beekhuizen, Feb 2026: the three phases.
- [Xatu overview](https://notes.ethereum.org/@ethpandaops/xatu-overview); [Xatu data](https://ethpandaops.io/data/xatu/); [Xatu CL P2P](https://ethpandaops.io/posts/xatu-consensus-layer-p2p/), Aug 2024; [Contribute to Xatu data](https://ethpandaops.io/posts/contribute-to-xatu-data/), Oct 2024; [ethPandaOps in 2026](https://ethpandaops.io/posts/ethpandaops-in-2026/), Jan 2026.
- [ethPandaOps investigations](https://investigations.ethpandaops.io/): [Block Size vs. Propagation](https://investigations.ethpandaops.io/2026-05/block-size-vs-propagation), [When Self-Built Blocks Arrive](https://investigations.ethpandaops.io/2026-06/self-built-block-timing), [Bimodal Aggregate Attestations](https://investigations.ethpandaops.io/2026-02/bimodal-aggregate-attestations), [Timing Games](https://investigations.ethpandaops.io/2026-01/timing-games), Sam Calder-Mason, 2026.
- [An analysis of attestation timings in a 6-s slot](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot), Maria Silva, RIG, Sep 2025 ([ethresear.ch](https://ethresear.ch/t/an-analysis-of-attestation-timings-in-a-6-s-slot/23016)).
- [Deep Diving Attestations](https://ethresear.ch/t/deep-diving-attestations-a-quantitative-analysis/20020), Nero_eth, Jul 2024.
- [Block Arrivals, Home Stakers & Bumping the blob count](https://ethresear.ch/t/block-arrivals-home-stakers-bumping-the-blob-count/21096), Sam Calder-Mason, Nov 2024.
- [Post-Pectra Effects](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018), wanify (Decipher), Sep 2025.
- [Block & Blob Propagation with PeerDAS](https://ethresear.ch/t/block-blob-propagation-with-peerdas/23801), Chainbound, Jan 2026, with StereumLabs' May 2026 reply.
- [Effects of Latency Reduction on Staking Revenue](https://ethresear.ch/t/effects-of-latency-reduction-on-staking-revenue/24528), Mar 2026.
- [Gas limit scaling](https://ethpandaops.io/posts/gaslimit-scaling/), Jun 2025; [60M gas on Sepolia and Hoodi](https://ethpandaops.io/posts/60m-gas-sepolia-hoodi/), May 2025; [Berlin interop perf track](https://notes.ethereum.org/@ethpandaops/berlinterop-perf); [bloatnet](https://cperezz.github.io/bloatnet-website); [network-limit devnets](https://notes.ethereum.org/@ethpandaops/network-limit-devnets).
- [Shorter slots and ETH-P2P session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p), May 1, 2026; [Prototyping EIP-7782](https://notes.ethereum.org/@miloss/Prototyping_EIP-7782).
- [ProbeLab: Insights from block propagation](https://probelab.io/talks/insights-from-block-propagation-in-the-ethereum-p2p-network/), Devcon SEA, Nov 2024.
- Status: [EIP-8198 discussion](https://ethereum-magicians.org/t/eip-8198-quick-slots/28057); [The Slot Is a Time Budget](https://katemgrey.substack.com/p/the-slot-is-a-time-budget), Kate M Grey; [EF Hegotá tier list](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips); [EIP-8292](https://eips.ethereum.org/EIPS/eip-8292).

## ***Related Notes***

---

*The deadlines being measured, the networks and tests that load them, and the general observability ideas behind the data pipeline.*

- [[Quick Slots and Slot Deadlines]] — the change this characterization was meant to unlock.
- [[Gossipsub and Its Successors]] — the gossip layer whose dispersion and duplicates are measured here.
- [[Testnet Lifecycle and Shadow Forks]] and [[Non-Finality Resilience Testing]] — the networks perf-nets are built from.
- [[Data Availability Sampling]] — why blob and column tails dominate.
- [[Enshrined Proposer-Builder Separation]] and [[Proposer Boost and Reorg Attacks]] — the deadlines and the timing games that consume them.
- [[Proof-of-Stake Consensus]] — slots, committees, subnets and aggregation.
- [[Post-Quantum Signature Aggregation]] and [[Decoupled Consensus and Heartbeat Committees]] — the next budget to characterize.
- [[Performance Regression Detection]], [[Metrics Pipelines and Histograms]] and [[Gray and Fail-Slow Failures]] — the general methods: gates, percentiles and slow minorities.
- [[Differential Testing of Consensus Clients]] — correctness testing alongside performance testing.
- [[Validator Network Anonymity]] — why timing data is redacted.
- [[Network Simulation for Protocol Design]] — testing gossip and slot changes before devnets, and how far simulated timings can be trusted.
