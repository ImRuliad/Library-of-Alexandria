---
aliases:
  - Shadow Simulator
  - Shadow Network Simulator
  - Protocol Network Simulation
  - Gossip Simulation
  - ethp2p Simulation
tags:
  - distributed-systems
  - infrastructure
  - simulation
  - networking
  - testing
  - ethereum
  - gossip
status: complete
sources:
  - https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/floyd01.pdf
  - https://www-users.cse.umn.edu/~hoppernj/shadow-ndss2012.pdf
  - https://par.nsf.gov//servlets/purl/10355855
  - https://www.usenix.org/node/280767
  - https://github.com/shadow/shadow/blob/main/docs/design_2x.md
  - https://shadow.github.io/docs/guide/shadow_config_spec.html
  - https://shadow.github.io/docs/guide/network_graph_spec.html
  - https://shadow.github.io/docs/guide/limitations.html
  - https://arxiv.org/pdf/2102.05196
  - https://arxiv.org/pdf/2007.02754
  - https://ethereum.github.io/ethshadow/print.html
  - https://pkg.go.dev/github.com/ethp2p/ethp2p/sim
  - https://pkg.go.dev/github.com/marcopolo/simnet
  - https://hackmd.io/@nixorokish/short-slots-ethp2p
  - https://hackmd.io/@kamilsa/rJl-K-WeQ-g
  - https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893
  - https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370/47
  - https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017
  - https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025
  - https://ethresear.ch/t/eip-8411-payload-segmentation-under-the-shadow-simulator/26070
  - https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check
  - https://ethresear.ch/t/seacast-fast-lean-sampled-broadcast-for-ethereum-with-an-executable-spec-and-a-formal-model/26167
  - https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514
  - https://arxiv.org/html/2504.10365v1
  - https://arxiv.org/pdf/2507.00824
  - https://arxiv.org/pdf/2610.21526
  - https://pub.tik.ee.ethz.ch/students/2025-FS/MA-2025-18.pdf
  - https://probelab.io/publications/bandwidth-availability-in-ethereum-regional-differences-and-network-impacts/
  - https://ethpandaops.io/posts/fcr-simulator/
  - https://raw.githubusercontent.com/ethpandaops/ethereum-package/main/README.md
  - https://notes.ethereum.org/@parithosh/H11OzhRAK
  - https://ethereum-magicians.org/t/p2p-networking-9-october-07-2026/29902
  - https://ethereum-magicians.org/t/p2p-networking-10-october-21-2026/29970
  - https://etherworld.co/ethereum-protocol-update-acdc-190/
  - https://etherworld.co/ethereum-protocol-update-acdc-193/
  - https://eips.ethereum.org/EIPS/eip-8411
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Model, Simulator, Emulator, Devnet|Model, Simulator, Emulator, Devnet]]
    - [[#Virtual Time and Lookahead|Virtual Time and Lookahead]]
    - [[#One Run Is One Sample|One Run Is One Sample]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Shadow: Real Binaries, Fake Kernel|Shadow: Real Binaries, Fake Kernel]]
    - [[#In-Process Harnesses: simnet, ethp2p and Wavetank|In-Process Harnesses: simnet, ethp2p and Wavetank]]
    - [[#Kurtosis: Real Clients at Small Scale|Kurtosis: Real Clients at Small Scale]]
    - [[#Building the Network: Latency, Bandwidth, Topology|Building the Network: Latency, Bandwidth, Topology]]
    - [[#Case Study: Attestation Subnets|Case Study: Attestation Subnets]]
    - [[#Case Study: One Protocol, Two Simulators and a Kernel|Case Study: One Protocol, Two Simulators and a Kernel]]
    - [[#Worked Example: Why Queue Order Changes the Answer|Worked Example: Why Queue Order Changes the Answer]]
    - [[#Calibration and Validation|Calibration and Validation]]
    - [[#Where Simulation and Reality Disagreed|Where Simulation and Reality Disagreed]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Before a gossip or consensus change reaches a devnet, protocol teams run it on a simulated network with hundreds or thousands of nodes. It is the only cheap way to ask "what happens at 2,000 validators per committee?" The answers are good for ranking designs and bad for predicting exact milliseconds, and knowing which kind of answer you have is most of the skill.*

- **The main tool.** Shadow runs real, unmodified Linux programs as ordinary processes, but intercepts their system calls and connects them through a simulated network on a virtual clock ([Shadow design](https://github.com/shadow/shadow/blob/main/docs/design_2x.md)). Ethereum teams also use in-process harnesses that run real Go gossip code on a fake network ([ethp2p sim](https://pkg.go.dev/github.com/ethp2p/ethp2p/sim)).
- **What it buys.** Repeatable runs at sizes nobody can deploy casually, with one variable changed at a time. A 2026 set of runs suggested that [[Gossipsub and Its Successors|gossipsub]] breaks down at 2,000-member attestation committees (about 2 s) while a batched design stays under 1 s ([session notes, May 2026](https://hackmd.io/@nixorokish/short-slots-ethp2p)).
- **What it leaves out.** Today's Shadow charges nothing for CPU time, and its network has per-host bandwidth but no congestion between other people's links. In a September 2026 cross-check, two simulators running the same protocol differed by a third on the baseline, because one queued packets first-come-first-served and the other shared the link fairly. On the Linux kernel's own network stack, that baseline took about two thirds longer than in Shadow ([cross-check](https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check)).
- **The rule of thumb.** Trust a ranking that survives different simulators, seeds and bandwidth mixes. Don't trust an absolute number until something real has confirmed it. Floyd and Paxson said much the same about the whole Internet in 2001 ([paper](https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/floyd01.pdf)).

## ***The Problem***

---

*Network protocols change behaviour with scale, and scale is exactly what a small test can't show. The real network can show it, but you can't experiment there.*

Suppose you want to double the size of an Ethereum attestation committee, or cut a 1 MiB block into 64 pieces. You have four places to try it:

- **On paper.** Hop counts and duplicate counts are easy to estimate ([[Gossip and Membership]]). Queues, timeouts and retransmissions interacting on slow home links are not.
- **On a laptop network.** An ethPandaOps guide says most systems handle 3 to 4 client pairs locally ([guide](https://notes.ethereum.org/@parithosh/H11OzhRAK)). With four nodes, gossip has no hops to speak of.
- **On a devnet.** Real machines, but usually well-connected cloud servers. When a developer said in October 2026 that devnets had shown no trouble with large payloads, the proposal's author answered that testnets say little here, because few home builders are under stress on them ([P2P call 9](https://ethereum-magicians.org/t/p2p-networking-9-october-07-2026/29902)).
- **On mainnet.** You can measure what exists ([[Consensus-Layer Performance Characterization]]), but not a protocol that hasn't shipped.

Simulation fills that gap. Its risk is the reverse: it always produces a number, whether or not the model behind it resembles the network you care about.

## ***Foundations***

---

*Three ideas make simulation results readable: what each kind of tool keeps real, how virtual time works, and why a single run proves very little.*

### Model, Simulator, Emulator, Devnet

| Kind | Protocol code | Network | Clock | Typical size | Example |
|---|---|---|---|---|---|
| Abstract model | Rewritten and simplified | Random delays | Virtual | 1,000s of nodes | The [PeerSim model](https://arxiv.org/pdf/2507.00824) of PANDAS, up to 20,000 nodes; an extended [SimBlock](https://arxiv.org/pdf/2610.21526), up to 5,000 in its main runs |
| In-process harness | Real library code | Simulated packets | Virtual | 100s to 1,000s | Prysm and go-libp2p-pubsub on simnet |
| Direct-execution simulator | Real binaries | Simulated kernel and links | Virtual | 100s to 1,000s | Shadow |
| Emulator | Real binaries | Real kernel with artificial limits | Real | As many as the hosts can run on time | Linux namespaces with `netem`; [Testground](https://arxiv.org/pdf/2007.02754), about 5,000 containers |
| Local devnet | Full clients | Real, mostly loopback | Real | A few to tens | Kurtosis |
| Public devnet or shadow fork | Full clients | Real internet | Real | 100s or more | [[Testnet Lifecycle and Shadow Forks]] |

The key split is the clock. An **emulator** runs in real time, so if the host machine is overloaded, packets go out late and the results are silently wrong. A **simulator** owns the clock, so an overloaded host only makes the run take longer. The Shadow team showed this against Mininet: the emulator's forwarding rate dropped as the host got busier, while the simulator's stayed at the expected rate in simulated time ([Jansen et al., USENIX ATC 2022](https://par.nsf.gov//servlets/purl/10355855)).

Two names that sound alike: the **Shadow simulator** has nothing to do with a **shadow fork**, which is a live copy of mainnet run by real clients.

This is also a different goal from [[Deterministic Simulation Testing]]. DST uses the same trick (own the clock, the network and the randomness) to find *bugs*, so it makes faults far more common than in real life. Performance simulation wants *representative* conditions, so it needs realistic delays and loads.

### Virtual Time and Lookahead

A discrete-event simulator keeps a list of future events ("packet 17 arrives at node 4 at t = 132.4 ms"), takes the earliest, runs it, and adds any events it causes. Nothing happens between events, so the clock jumps.

To use many CPU cores, the simulator must run different nodes at the same time without one receiving a message from its own past. The standard conservative answer uses the smallest network delay as a safety margin:

$$
W = \min_{i \ne j} \ell_{ij}
$$

where $\ell_{ij}$ is the one-way latency from host $i$ to host $j$. All events in the window $[T,\, T + W)$ on different hosts can run in parallel.

**In plain English:** if no message can cross the network in under $W$, then nothing another host does in this window can affect me until the next one. **Example (illustrative):** if the closest pair is 8 ms apart, each window covers 8 ms, so a 12-second slot takes at least 1,500 rounds. Put two nodes 1 ms apart and it takes 12,000 rounds, with less work to share in each. Shadow's docs state the same dependency: each worker "can only advance according to the propagation delay to avoid dependency violations" ([config spec](https://shadow.github.io/docs/guide/shadow_config_spec.html)). It is the same logic as bounded message delay in [[Time and Clocks]], run in reverse: a known minimum delay buys safe parallelism.

### One Run Is One Sample

A simulated network is drawn at random: which nodes are slow, who peers with whom, where the builder sits. Run it once and you have measured that draw, not the protocol. Jansen, Tracey and Goldberg made this precise for Tor in *Once is Never Enough*: run several independently sampled networks and report a confidence interval ([paper](https://arxiv.org/pdf/2102.05196)). The simplest version, for a statistic $x_i$ (say, p95 delivery time) from each of $n$ networks:

$$
\bar{x} \pm t_{n-1,\,0.975}\,\frac{s}{\sqrt{n}}
$$

**In plain English:** the average across networks, plus or minus a margin that shrinks with more networks and grows with how much they disagree. **Example (made-up numbers):** three networks give p95 of 2.0, 2.4 and 3.1 s. The mean is 2.5 s and $s \approx 0.56$ s, so the interval is $2.5 \pm 4.30 \times 0.56/\sqrt{3} \approx 2.5 \pm 1.4$ s. You can't tell a 1.5 s protocol from a 3.5 s one. Ten networks with the same spread give about $\pm 0.4$ s.

Their Tor results show the effect at real scale:

- **Size matters.** At 1% of Tor's size, even 100 runs per setting could not separate download times under 20% extra load. At 10%, 100 runs could. At 30%, five runs were enough.
- **Fresh networks beat repeats.** Differences between sampled networks were far larger than between repeated runs of one network, so spend the budget on new networks.
- **Their advice:** at least 10% scale where possible, and at least 10 runs per experiment.

## ***How We Got Here***

---

*Network simulation started with rewritten protocol models, moved to running the real program inside the simulator because Tor researchers needed it, and reached blockchain teams once gossip became the bottleneck.*

```mermaid
timeline
    title From modelling the Internet to testing gossip
    2001 : Floyd and Paxson, Difficulties in Simulating the Internet
    2012 : Shadow runs real Tor code as plug-ins (NDSS)
    2020 : Gossipsub v1.1 attacked on Testground, about 5,000 containers
    2021 : Once is Never Enough, 420 Tor runs and a 100% scale network
    2022 : Shadow redesigned around real Linux processes (USENIX ATC)
    2024-25 : Vac and Ethereum researchers run gossipsub variants in Shadow
    2025 : simnet and Go synctest, partial messages on Kurtosis
    2026 : ethp2p, 2,000-validator subnets, EIP-8411 cross-check, Wavetank
```

- **2001: the warning.** Floyd and Paxson argued that the Internet is too varied and changes too fast for any one simulation to represent it. Their remedies still apply: look for invariants, sweep parameters instead of picking one, prefer relative to absolute conclusions, and publish the scripts ([paper](https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/floyd01.pdf)).
- **2012: real code in the loop.** Testing changes on live Tor risks users' privacy. Shadow ran the actual Tor program as a plug-in inside a simulator. Against live Tor, median download times were nearly identical for 50 KiB and 1 MiB files and within about 10% for 5 MiB. That version *did* model CPU: it delayed each node's events by a per-byte processing cost ([Shadow, NDSS 2012](https://www-users.cse.umn.edu/~hoppernj/shadow-ndss2012.pdf)).
- **2020: attacks at scale.** Protocol Labs tested gossipsub v1.1 on Testground with 1,000 honest nodes and 4,000 Sybils, containers on AWS rather than a simulator ([paper](https://arxiv.org/pdf/2007.02754)).
- **2022: processes, not plug-ins.** The redesign (called Phantom in the paper, now Shadow's core) starts each program as a normal Linux process. In a peer-to-peer benchmark it was up to 2.2 times faster than the old Shadow and 3.4 times faster than ns-3 ([USENIX](https://www.usenix.org/node/280767)).
- **2024 to 2026: Ethereum's gossip.** Vac studied `IDONTWANT`, staggering and fragmentation in Shadow. Pop, Nishant and Chirag used it for gossipsub v2.0. By 2026 most networking proposals came with a simulation attached. The protocol results themselves are in [[Gossipsub and Its Successors]] and [[Network Coding for Data Availability]].

## ***How It Works***

---

*Three families of tools cover most protocol work today. What separates a useful result from a misleading one is how the network was built, whether anyone checked it against something real, and what the simulator quietly left out.*

### Shadow: Real Binaries, Fake Kernel

```mermaid
flowchart LR
    subgraph P1[Process: client A]
        A[Real program] --> SA[Preloaded shim]
    end
    subgraph P2[Process: client B]
        B[Real program] --> SB[Preloaded shim]
    end
    SA <-->|shared memory| K[Simulated kernel: sockets, timers, TCP, UDP]
    SB <-->|shared memory| K
    K <--> N[Network graph: latency, loss, per-host bandwidth]
    K --> C[Virtual clock and event queue]
```

- **Interception.** Shadow preloads a small library into each program with `LD_PRELOAD`, which catches most system calls. A `seccomp` filter traps the rest. Cheap calls such as reading the time are answered on the spot; the others go to Shadow, which plays the role of the kernel ([design](https://github.com/shadow/shadow/blob/main/docs/design_2x.md)).
- **Determinism.** Random bytes come from a seeded generator, so the same inputs and seed should give the same run.
- **The network.** A graph file lists nodes, and edges with latency and packet loss. Packets take the lowest-latency path. Bandwidth is set *per host*, not for the links in between, and the `jitter` field is accepted but does nothing yet ([graph spec](https://shadow.github.io/docs/guide/network_graph_spec.html)). So a crowded transatlantic cable can't appear unless you fake it.
- **CPU is free.** A thread runs until it blocks, and simulated time only moves on blocking calls. Verifying 1,000 signatures takes zero simulated time unless the program sleeps to stand in for it. The old CPU model was dropped in favour of reproducibility, according to researcher Csaba Kiraly, who warned that the gap from testbed results can be large ([thread, Jul 2025](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370/47)). Busy loops that never block can hang the run ([limitations](https://shadow.github.io/docs/guide/limitations.html)).
- **Practical limits.** No IPv6 and no statically linked programs, which catches out many Go builds ([limitations](https://shadow.github.io/docs/guide/limitations.html)). Everything lives on one machine: 100%-scale Tor needed 3.9 TiB of RAM and more than eight days ([paper](https://arxiv.org/pdf/2102.05196)).

**Ethshadow** wraps this for Ethereum: it generates a Shadow network of Geth with Lighthouse or Prysm across eight world regions, and says it has been tested up to 1,000 nodes ([docs](https://ethereum.github.io/ethshadow/print.html)).

### In-Process Harnesses: simnet, ethp2p and Wavetank

Go's `testing/synctest` package gives a test its own fake clock. Combine it with a fake packet network and you can run many real libp2p nodes inside one test process.

- **simnet** (Marco Munizaga) provides the fake links: token-bucket rate limits per direction, latency per packet, and FQ-CoDel queues ([package docs](https://pkg.go.dev/github.com/marcopolo/simnet)). Token buckets are the same device as in [[Rate Limiting]].
- **ethp2p** compares coded broadcast strategies (Reed-Solomon and RLNC, see [[Erasure Coding]]) with a gossipsub baseline. It has both backends: simnet for quick deterministic tests, reliable to about 16 nodes, and Shadow for 100 or more ([sim docs, Apr 2026](https://pkg.go.dev/github.com/ethp2p/ethp2p/sim)).
- **The EIP-8411 harness and Wavetank** (Csaba Kiraly) run Prysm's real gossip stack in virtual time. The scale tests for EIP-8411, which splits an execution payload into chunks, ran from 250 to 4,000 nodes ([harness post](https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025)).

Compared with Shadow, a harness is easier to instrument and debug, and can skip parts of the client. The price is that it also replaces the operating system's network stack, and only works for code you can compile into the test.

### Kurtosis: Real Clients at Small Scale

The `ethereum-package` for Kurtosis starts a private network of full clients in Docker or Kubernetes ([README](https://raw.githubusercontent.com/ethpandaops/ethereum-package/main/README.md)). It answers "do these clients work together?", not "does this scale?".

Its network is nearly instant by default, which can hide or distort effects. In the September 2025 partial-messages tests, `IDONTWANT` was ineffective because local latency was so low. The tests still showed about 10 times less column data sent, a question about *what* is sent rather than *when* ([post](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)). The package can now add delay, jitter, loss, bandwidth caps and partitions through a component called Disruptoor, on Docker only ([README](https://raw.githubusercontent.com/ethpandaops/ethereum-package/main/README.md)).

### Building the Network: Latency, Bandwidth, Topology

Every result depends on these inputs, and studies choose them very differently.

| Input | Choices seen in practice | Why it matters |
|---|---|---|
| **Latency** | Constant 100 ms on every link ([Vac](https://arxiv.org/html/2504.10365v1)); country-to-country round-trip matrix ([ethp2p](https://pkg.go.dev/github.com/ethp2p/ethp2p/sim)); RIPE Atlas probes ([Tor](https://arxiv.org/pdf/2102.05196)); measured IPFS pairs ([PANDAS](https://arxiv.org/pdf/2507.00824)) | Constant latency removes the slow regions that make the tail |
| **Bandwidth** | All nodes at 50 Mbps up; or 80% home at 50 Mbps and 20% at 1 Gbps ([gossipsub v2.0](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893)); one 95/5 mix ([ethp2p benchmark](https://hackmd.io/@nixorokish/short-slots-ethp2p)) | A few fast nodes near the source change large-message results several-fold |
| **Topology** | Degree 16, 20 or about 70 peers | More peers means more copies competing for one uplink |
| **Background traffic** | Almost always none | Real nodes are also moving transactions, blobs and sync data |

Real bandwidth is messier than "50 Mbps". A November 2024 ProbeLab study filled the uplinks of 9,179 nodes and found about 60% of those in Europe and North America above 20 Mbps of available upload, but only about 20% in Australia. Available bandwidth fell 9 to 13% in the first four seconds of each slot ([ProbeLab](https://probelab.io/publications/bandwidth-availability-in-ethereum-regional-differences-and-network-impacts/)). A uniform 50 Mbps network contains none of that.

### Case Study: Attestation Subnets

At a May 2026 developer session, Sukun presented subnet simulations meant to show how big a committee gossip can support ([session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p)). Each committee's votes spread over one subnet ([[Proof-of-Stake Consensus]]).

| Setup | Result |
|---|---|
| Baseline, today's protocol | Matches mainnet "reasonably", per the notes |
| 500 nodes, 500 validators, batched design, D = 8 | p95 reception 30 to 40% lower |
| 1,000 validators per committee | About 800 ms, comparable to mainnet now |
| 2,000 validators per committee | Gossipsub fails at about 2 s; batched partial messages with D = 4 stay under 1 s |
| 8,000 nodes, 1,000-member committee | All votes reach the aggregators in about 1.5 s |

Three things to learn from it:

- **It explains, not just measures.** `IHAVE` and `IWANT` gossip used 25 to 33% of bandwidth and was rarely useful, because a mesh of 8 already delivers first. A thinner mesh (D = 4) does better at large committees, since 8 copies queue behind each other. That gave the group a design change to argue about.
- **Encoding details matter at this size.** An attestation is small, so *saying which ones you have or are sending* costs real bandwidth. The notes suggest replacing 20-byte message hashes with bit lists (one bit per committee member) or validator indices. The runs had moved to validator IDs after a reviewer's concern, and a rerun with bit lists was planned.
- **The evidence is thin in public.** The notes don't say which simulator was used, which mainnet data the baseline was compared with, or how many seeds were run. For the mainnet side, see the attestation timing studies in [[Consensus-Layer Performance Characterization]].

By October the work had moved to a 500-node cloud cluster testing [[Decoupled Consensus and Heartbeat Committees|decoupled consensus]] loads, where a bug in the aggregation logic slowed propagation ([P2P call 9](https://ethereum-magicians.org/t/p2p-networking-9-october-07-2026/29902); [call 10](https://ethereum-magicians.org/t/p2p-networking-10-october-21-2026/29970)). That is the ladder working as intended: simulate, then run the survivors on real machines.

### Case Study: One Protocol, Two Simulators and a Kernel

In September 2026 Kiraly did something unusual: he ran the same EIP-8411 experiment on his in-process harness, on Shadow, and on the Linux kernel's own network stack ([post](https://ethresear.ch/t/eip-8411-payload-segmentation-under-the-shadow-simulator/26070); [technical report](https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check)). The first comparison used 500 nodes, about 70 connections each, 50 Mbps up, a 1 MiB payload from a home builder, and ten seeds:

| Design (median delivery, QUIC) | Harness | Shadow | Gap |
|---|---|---|---|
| Whole message (today's gossipsub) | 4.9 s | 3.2 s | Shadow 34% faster |
| Segmented and tuned ("A-tuned") | 0.75 s | 0.79 s | Shadow about 6% slower |

The second used the real kernel, limited to 100 nodes because that is what one 40-thread machine could carry honestly:

| Design (100 nodes, QUIC, p50 / p99) | Shadow | Linux kernel |
|---|---|---|
| Whole message | 2.20 / 2.95 s | 3.61 / 4.78 s |
| A-tuned | 0.76 / 1.00 s | 0.78 / 1.07 s |
| Variant C | 0.71 / 0.93 s | 0.85 / 1.06 s |

- **The ranking held.** Every segmented design beat the whole message in every configuration tested.
- **The size of the win did not.** The same change is worth 6.5 times on the harness and 4.1 times on Shadow, because the *baseline* moved.
- **Robust designs are less sensitive to the simulator.** A-tuned sends 32 KiB at a time, so queues stay short and the queueing rule hardly matters. Its kernel result over TCP was further off (0.97 s against 0.75 s), which the author puts down to how faithfully Shadow imitates Linux TCP.
- **Agreement has limits.** Kiraly notes that both simulators share the same bandwidth model and neither charges CPU, so their agreement "adds no evidence about hashing cost or the bandwidth model". He also says the two queue setups "are not bounds on reality".

### Worked Example: Why Queue Order Changes the Answer

The 34% gap comes from one modelling choice: how a node's uplink orders packets when it sends to several peers at once. Shadow's network interface is first-in-first-out by default; the harness used FQ-CoDel, which gives each connection a turn. ([[Resource Fairness]] covers fair queueing in general.)

Take a node sending a 1 MiB block to 8 peers at 50 Mbps (my arithmetic, ignoring protocol overhead). One copy takes

$$
\frac{8 \times 2^{20}\ \text{bits}}{50 \times 10^{6}\ \text{bits/s}} \approx 0.17\ \text{s}
$$

and all eight take about 1.34 s.

| | First peer done | Last peer done |
|---|---|---|
| **First-in-first-out** | 0.17 s | 1.34 s |
| **Fair sharing** | about 1.34 s | 1.34 s |

**In plain English:** the last peer finishes at the same moment either way. But under first-in-first-out, the first peer has the whole block after 0.17 s and can start forwarding it, while under fair sharing nobody can forward anything until 1.34 s. A second hop at 80 ms per link could start finishing around 0.5 s in the first case and 2.8 s in the second. That head start repeats at every hop.

Now send a 32 KiB segment instead. All eight copies clear in about 42 ms, so the order barely matters. That is why the segmented design gave the same answer in both simulators, and it is a general lesson from [[Queueing Theory for Systems]]: work in small batches and the scheduling policy stops dominating.

Which queue is right? Both exist in the real world, and the report says it has no measured basis for choosing.

### Calibration and Validation

**Calibration** sets the inputs from measurements. **Validation** checks the outputs against measurements that weren't used as inputs. Many studies do the first and skip the second.

- **Against a real deployment.** The strongest pattern. PANDAS ran 1,000 real instances on an 80-server cluster, fed the same measured latencies to a simulator, found the curves nearly indistinguishable, and only then simulated 20,000 nodes, where about 10% missed the 4-second deadline ([paper](https://arxiv.org/pdf/2507.00824)). The cluster still used artificial latency and a flat 25 Mbps cap, so this validates the simulator's code more than its picture of the internet.
- **Against mainnet traces.** Li et al. (Oct 2026) compared simulated Ethereum block arrival with one month of Xatu data and reported a correlation of 0.95. They had to shift the simulated nodes toward Europe to match where Xatu's sentries are, and to time each block from its first sighting ([paper](https://arxiv.org/pdf/2610.21526)).
- **By replaying history.** For a rule that only consumes messages, skip the network model and feed real clients recorded mainnet data. ethPandaOps ran the Fast Confirmation Rule over about 5.15 million slot evaluations this way with no false confirmations ([post, May 2026](https://ethpandaops.io/posts/fcr-simulator/); [[Fast Confirmation Rules]]). This can't test a change to the network itself, because the recorded timings came from the old protocol.

**Be careful with correlation as a score.** Any two arrival curves rise from 0 to 1, so they correlate strongly even when one is badly off. A made-up check: let "reality" be log-normal with median 200 ms, and a "simulation" with the same shape but a median of 300 ms. Sampled every 10 ms up to 2 s, the two cumulative curves have a Pearson correlation of about 0.96. Yet the simulation's median and p99 are both 50% too slow (960 ms against 640 ms at p99), and at the worst point the curves disagree about 31% of the nodes. Report the error at p50, p95 and p99 instead.

### Where Simulation and Reality Disagreed

| Case | Simulation said | The other evidence said | Likely reason |
|---|---|---|---|
| Whole-message gossip, 1 MiB ([cross-check](https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check)) | 2.2 s median (Shadow, 100 nodes) | 3.6 s on the Linux stack | Kernel and CPU cost are missing from Shadow; some of it is the shared test host |
| Gossipsub v2.0 doubling blobs ([thread, Mar 2025](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893)) | Twice as many 128 KB messages in 4 s | A Lighthouse developer's real 50 Mbps nodes "never really saturated" during block propagation; a Prysm developer replied that arrival does slow at high blob counts | The gain only appears when uplinks are full; people disagreed on how often they are |
| DOG vs gossipsub ([ETH Zürich thesis, 2026](https://pub.tik.ee.ethz.ch/students/2025-FS/MA-2025-18.pdf)) | No significant latency difference | An earlier 32-machine testbed found DOG faster | Different scale and setup; the thesis argues its own is more representative |
| Tor, 2018 model at 31% scale ([paper](https://arxiv.org/pdf/2102.05196)) | High error rates, very slow downloads | Tor's public metrics were much better | Connection limits and network-stack limits in the old Shadow, since fixed |

One result shows how hard surprises are to read. A December 2025 Shadow study of a lean Ethereum client found the median block arriving in 52 ms with 128 nodes and 2.9 s with 256, and doubling bandwidth made the median slightly *worse* ([report](https://hackmd.io/@kamilsa/rJl-K-WeQ-g)). That may be a real tipping point or an artifact. With one slot and one publisher per setup, the data can't say. Floyd and Paxson warned that dramatic results can turn out to be artifacts of the simulation.

## ***Where It Is Now***

---

*As of December 25, 2026: simulation is the normal first step for Ethereum networking proposals and has carried some of them into fork planning. The tools multiplied this year, cross-checks are still rare, and the newest runs target post-quantum traffic.*

- **Simulations now move decisions, up to a point.** On October 29, developers moved EIP-8411 (chunked payloads, about three times faster in simulation) and EIP-8334 (bundled attestations, about 50% less bandwidth for home nodes in simulation) to Considered for Inclusion in Hegotá. The report on that call mentions no devnet results for either ([ACDC 190](https://etherworld.co/ethereum-protocol-update-acdc-190/)). On December 10 both were declined when the fork was cut down in scope ([ACDC 193](https://etherworld.co/ethereum-protocol-update-acdc-193/)). The EIP itself says its 64-chunk value is "not derived from measurement" ([EIP-8411](https://eips.ethereum.org/EIPS/eip-8411)).
- **Cross-checking is spreading, slowly.** Kiraly's SEACAST broadcast protocol was measured first on his harness, then rerun under Shadow and on the Linux stack in a later update ([post, Oct to Nov 2026](https://ethresear.ch/t/seacast-fast-lean-sampled-broadcast-for-ethereum-with-an-executable-spec-and-a-formal-model/26167)).
- **Post-quantum slots.** A December 22 study ran 1,000 nodes in five bandwidth tiers from 10 Gbps down to home links of 50/25 Mbps, with signatures of about 2.4 KB. Plain gossipsub fell behind on home links from the second slot ([post](https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514); [[Post-Quantum Signature Aggregation]]). Its caveats are a good model for others: three seeds, four slots from a cold start, every node honest, no other traffic, and results that shifted with the simulator build even at the same seed.
- **CPU is creeping back in.** That study charges simulated time for checking votes, though not for coding or control messages. For post-quantum designs, where proving and verifying take seconds, a simulator with free CPU would answer the wrong question.
- **Method shift.** At the October 21 networking call the group agreed to focus on how performance *scales* rather than on results at particular large sizes ([call 10](https://ethereum-magicians.org/t/p2p-networking-10-october-21-2026/29970)). That fits Floyd and Paxson's advice to explore parameters rather than quote one run.

## ***Trade-offs & Open Problems***

---

*Each tool gives up a different piece of reality. The open problems are mostly about proving which pieces mattered.*

| Question | Best tool | Weakest point |
|---|---|---|
| Which of five designs is worth building? | Harness or abstract model | No kernel, no CPU, simplified client |
| How does real client code behave at 1,000 nodes? | Shadow | Free CPU, no shared-link congestion, one big machine |
| Do the clients interoperate? | Kurtosis | Too small and too fast to show gossip effects |
| What does CPU and kernel cost add? | Emulation or a cluster | Host overload distorts timing |
| What happens with real operators? | Devnet, then mainnet measurement | Slow, expensive, hard to repeat |

- **No shared baseline.** Studies use different peer counts, bandwidth mixes, payloads and percentiles, so their numbers can't be put in one table. A public reference scenario, with one mainnet data set to match first, would fix much of this (my suggestion, not a published plan).
- **The CPU gap.** Adding CPU costs back by hand works for known steps. It misses contention: in the cross-check, simply keeping other cores busy raised delivery time 20 to 30% ([report](https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check)).
- **Behaviour isn't simulated.** Mainnet blocks are late mostly because builders *choose* to wait ([[Consensus-Layer Performance Characterization]]). No packet model predicts that.
- **Adversaries.** Most runs assume honest nodes. Attack results come from separate studies with their own setups, such as the gossipsub v1.1 evaluation. See [[Fault Injection and Chaos Engineering]] for the live-system version.
- **Tails need big samples.** In a 500-node run, p99 is five nodes. A claim about the slowest 1% needs many seeds, and those are the runs most often cut to save time.

**A checklist for reading a simulation result** (my synthesis of the sources above):

1. Is the protocol real code or a rewrite?
2. Where do latency and bandwidth come from, and is there a slow tier?
3. How many independent networks, and what is the spread?
4. Does today's protocol, in the same setup, match a mainnet measurement?
5. What is free: CPU, disk, background traffic?
6. Does the ranking survive a different queue, transport or simulator?

## ***Resources***

---

*Read the EIP-8411 cross-check for how to test a simulator, Once is Never Enough for how to report results, and Floyd and Paxson for the mindset.*

- [Difficulties in Simulating the Internet](https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/floyd01.pdf), Floyd and Paxson, IEEE/ACM ToN, 2001.
- [Shadow: Running Tor in a Box](https://www-users.cse.umn.edu/~hoppernj/shadow-ndss2012.pdf), Jansen and Hopper, NDSS 2012; [Co-opting Linux Processes](https://par.nsf.gov//servlets/purl/10355855), Jansen, Newsome and Wails, USENIX ATC 2022.
- Shadow docs: [design](https://github.com/shadow/shadow/blob/main/docs/design_2x.md), [config](https://shadow.github.io/docs/guide/shadow_config_spec.html), [network graph](https://shadow.github.io/docs/guide/network_graph_spec.html), [limitations](https://shadow.github.io/docs/guide/limitations.html).
- [Once is Never Enough](https://arxiv.org/pdf/2102.05196), Jansen, Tracey and Goldberg, USENIX Security 2021.
- [EIP-8411 under the Shadow simulator](https://ethresear.ch/t/eip-8411-payload-segmentation-under-the-shadow-simulator/26070) and its [technical report](https://notes.ethereum.org/@cskiraly/EIP-8411-shadow-cross-check), Csaba Kiraly, Sep 2026; [the original harness study](https://ethresear.ch/t/eip-8411-what-segmented-payload-diffusion-is-made-of/26025).
- [Shorter slots and ETH-P2P session notes](https://hackmd.io/@nixorokish/short-slots-ethp2p), May 1, 2026; [ethp2p sim package](https://pkg.go.dev/github.com/ethp2p/ethp2p/sim); [simnet](https://pkg.go.dev/github.com/marcopolo/simnet).
- [Ethshadow](https://ethereum.github.io/ethshadow/print.html); [ethereum-package for Kurtosis](https://raw.githubusercontent.com/ethpandaops/ethereum-package/main/README.md).
- [PANDAS](https://arxiv.org/pdf/2507.00824), a simulator validated against a 1,000-node cluster; [On the Robustness of Gossip Protocols in Modern Blockchains](https://arxiv.org/pdf/2610.21526), Li et al., Oct 2026, validated against Xatu.
- [Evaluating Gossip Protocols Under Adversarial Conditions](https://pub.tik.ee.ethz.ch/students/2025-FS/MA-2025-18.pdf), Lucas Weitzendorf, ETH Zürich, 2026; [Vac on staggering and fragmentation](https://arxiv.org/html/2504.10365v1), 2025.

## ***Related Notes***

---

*The measurements that simulations should match, the protocols they test, and the other kinds of simulation in this vault.*

- [[Consensus-Layer Performance Characterization]]: the mainnet timing data a simulation has to reproduce first.
- [[Gossipsub and Its Successors]]: the protocol most of these simulations are about, with their results.
- [[Testnet Lifecycle and Shadow Forks]]: the next rungs of the ladder, on real machines.
- [[Deterministic Simulation Testing]]: the same virtual-time trick, used to find bugs instead of measuring speed.
- [[Decoupled Consensus and Heartbeat Committees]], [[Quick Slots and Slot Deadlines]] and [[Post-Quantum Signature Aggregation]]: the changes now being sized in simulation.
- [[Network Coding for Data Availability]], [[Erasure Coding]] and [[Data Availability Sampling]]: coded broadcast and the column traffic it targets.
- [[Queueing Theory for Systems]] and [[Resource Fairness]]: why queue order changed the answer.
- [[Performance Regression Detection]]: comparing noisy runs and deciding whether a difference is real.
- [[Fast Confirmation Rules]]: a rule tested by replaying mainnet history.
- [[Differential Testing of Consensus Clients]] and [[Non-Finality Resilience Testing]]: testing correctness and degraded operation rather than speed.
- [[LLM Inference Performance Simulators]] and [[GPU Architecture Simulators]]: the same calibration problem for GPUs and model serving.
- [[Evaluating Geo-Distributed Databases]]: another field where the latency setup decides the result.
- [[Load Testing and Benchmarking]]: (planned) generating load against a real system.
