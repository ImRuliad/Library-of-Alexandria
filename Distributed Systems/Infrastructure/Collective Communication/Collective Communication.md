---
aliases:
  - Collectives
  - All-Reduce Algorithms
tags:
  - distributed-systems
  - collectives
  - all-reduce
  - cost-models
  - gpu-clusters
  - fault-tolerance
status: complete
sources:
  - https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf
  - https://www.cs.utexas.edu/ftp/techreports/tr06-44.pdf
  - https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf
  - https://people.eecs.berkeley.edu/~kubitron/cs258/handouts/papers/logp.pdf
  - https://api.crossref.org/works/10.1016%2FS0167-8191%2806%2980021-9
  - https://eprints.cs.univie.ac.at/210
  - https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4
  - https://network.nvidia.com/pdf/solutions/hpc/paperieee_copyright.pdf
  - https://www.usenix.org/conference/nsdi21/presentation/sapio
  - https://ar5iv.labs.arxiv.org/html/1802.05799
  - https://www.usenix.org/conference/nsdi23/presentation/shah
  - https://www.microsoft.com/en-us/research/publication/rethinking-machine-learning-collective-communication-as-a-multi-commodity-flow-problem/
  - https://arxiv.org/html/2510.20171v4
  - https://arxiv.org/abs/2509.03018
  - https://www.usenix.org/conference/osdi25/presentation/lin-jinkun
  - https://arxiv.org/html/2505.05713v2
  - https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/
  - https://github.com/deepseek-ai/DeepEP
  - https://developer.nvidia.com/blog/improved-performance-and-monitoring-capabilities-with-nvidia-collective-communications-library-2-26/
  - https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27
  - https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/
  - https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Collective Is a Group Contract|A Collective Is a Group Contract]]
    - [[#The Alpha-Beta-Gamma Model|The Alpha-Beta-Gamma Model]]
    - [[#Lower Bounds|Lower Bounds]]
    - [[#Composition|Composition]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Algorithm Catalogue|The Algorithm Catalogue]]
    - [[#Choosing by Message Size|Choosing by Message Size]]
    - [[#Hierarchy and Topology|Hierarchy and Topology]]
    - [[#Synthesized Schedules|Synthesized Schedules]]
    - [[#Reducing in the Network|Reducing in the Network]]
    - [[#All-to-All|All-to-All]]
    - [[#Communicators, Bootstrap and Ordering|Communicators, Bootstrap and Ordering]]
    - [[#When a Rank Fails or Slows Down|When a Rank Fails or Slows Down]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A collective is one operation that a whole group of processes performs together: sum everyone's vectors, give everyone everyone's data, swap a piece with every peer. How fast it runs comes down to two numbers per message (a fixed start-up cost and a per-byte cost), and how safely it runs comes down to one awkward fact: nobody finishes until everybody arrives.*

- **What it is:** the group operations (all-reduce, all-gather, reduce-scatter, broadcast, all-to-all) that carry gradients, activations and tokens in [[Distributed Training]] and in HPC before it. This note covers them as distributed algorithms and protocols. The NVIDIA-specific wiring and library internals are in [[Multi-GPU Communication - NVLink and NCCL]]; the cluster around them is in [[GPU Cluster Infrastructure]].
- **The cost model:** a message of $n$ bytes costs $\alpha + n\beta$; a reduction adds $n\gamma$ ([Thakur, Rabenseifner and Gropp, 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)). Every algorithm trades latency terms ($\alpha$ times a step count) against bandwidth terms ($\beta$ times bytes moved).
- **The bounds:** any collective needs at least $\lceil \log_2 p \rceil$ steps, and an all-reduce must move at least $2\frac{p-1}{p}n$ bytes per process ([Chan et al., 2007](https://www.cs.utexas.edu/ftp/techreports/tr06-44.pdf)). No single algorithm hits both, so libraries pick per call: trees or recursive doubling for small messages, rings or Rabenseifner's algorithm for large ones.
- **The protocol problem:** a collective is all-or-nothing. Every rank must call the same collectives in the same order; one dead or slow rank stalls the group. Fault tolerance therefore means detection (timeouts, tracing), membership change (abort, shrink, grow) and agreement on the new group.
- **Now (Nov 2026):** collectives run at 100,000+ GPUs (Meta's NCCLX), move into GPU kernels (NCCL's device API and 2.32's experimental Flow API), are reduced inside switches (NVLink SHARP, InfiniBand SHARP), and are synthesized by solvers for odd topologies. The open problems are mostly operational: finding the one bad rank, recovering without a full restart, and stragglers.

## ***The Problem***
---
*Synchronous parallel programs end each step by combining data from every process. The combine has to be fast at both tiny and huge sizes, on networks with very uneven links, and it has to fail in a way someone can diagnose.*

A collective has three jobs that pull in different directions:

| Job | What makes it hard | Example |
|---|---|---|
| **Move data at link speed** | Large messages need every link busy at once | 10 GB of gradients per step in data parallelism |
| **Finish small operations fast** | Each sequential step pays a fixed start-up cost, so step count matters more than bytes | A 16 KB all-reduce per layer in tensor-parallel decoding |
| **Stay correct and diagnosable** | Every rank waits for every other, so one fault looks like a global hang | One flapping NIC stalls an 8,000-GPU job |

The first two are the classic HPC problem of the 1990s and 2000s, solved by a cost model and a catalogue of algorithms (below). The third became the hard part once groups grew to tens of thousands of GPUs: at 96,000 ranks, just setting up an NCCL communicator took "over 4 minutes" before Meta rewrote the bootstrap ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)), and engineers could spend "hours or even days" isolating the machine behind a hang (same source).

*Worked example of why size changes everything.* Take $p = 1024$ ranks, $\alpha = 5\,\mu s$, and links at 50 GB/s ($\beta = 20$ ps/byte). A ring all-reduce of 1 GB costs $2 \cdot 1023 \cdot 5\,\mu s \approx 10$ ms of latency plus $2 \cdot \frac{1023}{1024} \cdot 1\text{ GB} \cdot 20\text{ ps} \approx 40$ ms of transfer: bandwidth dominates, and the ring is near optimal. The same ring on a 16 KB message still pays the 10 ms latency but under 1 µs of transfer, so a tree-shaped algorithm with about $2\log_2 p = 20$ steps (about $20 \cdot 5\,\mu s = 0.1$ ms) is about 100x faster.

## ***Foundations***
---
*Four ideas carry the rest: the contract a collective imposes on a group, the alpha-beta-gamma cost model, the lower bounds it gives, and the fact that the big collectives are built from smaller ones.*

### A Collective Is a Group Contract

*Unlike a request-response RPC, a collective has no client and no server. It is a small distributed protocol that every member runs in lockstep, inside a fixed group.*

- **Fixed membership.** A collective runs over a *communicator*: an ordered set of ranks fixed at creation. Changing membership means building a new communicator, which is itself a collective over the survivors.
- **Matching order.** Every rank must issue the same collectives, on the same communicator, in the same order, with compatible sizes, or they deadlock: a mismatch is not an error message but a hang (see [[Multi-GPU Communication - NVLink and NCCL#An All-Reduce in Code|the NCCL example]]).
- **All-or-nothing completion.** A rank's call returns (or its stream event fires) only when its part is done, and its part depends on data from others. So the latency of a collective is set by the *last* rank to arrive. That is the root of the straggler problem in [[Tail Latency and Hedging]] and [[Gray and Fail-Slow Failures]].
- **Why it maps to scheduling.** Because no rank can make progress alone, the whole group must be running at once, which is why training jobs are gang-scheduled ([[Gang and Topology-Aware Scheduling]]).

### The Alpha-Beta-Gamma Model

*Treat every message as a fixed start-up cost plus a per-byte cost, and every reduction as a per-byte compute cost. It ignores contention and topology, but it predicts which algorithm wins, and where the crossovers are.*

The model goes back to Hockney's latency-bandwidth characterisation of message passing ([Hockney, Parallel Computing, 1994](https://api.crossref.org/works/10.1016%2FS0167-8191%2806%2980021-9)) and is the one MPICH's collective work used ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)):

$$
T_{\text{message}}(n) = \alpha + n\beta, \qquad T_{\text{reduce}}(n) = n\gamma
$$

*In words:* $\alpha$ is the per-message start-up time (software, NIC, switch and wire latency), $\beta$ is seconds per byte (one over bandwidth), and $\gamma$ is the time to add one byte's worth of data locally. MPICH's version assumes links are bidirectional, each node can send one message and receive one message at the same time ("single-ported"), and distance does not matter (same source). *Worked example:* with $\alpha = 5\,\mu s$ and a 50 GB/s link, a 4 KB message costs $5 + 0.08 = 5.08\,\mu s$ (latency-bound) and a 100 MB message costs $5\,\mu s + 2$ ms (bandwidth-bound). The size where both terms are equal, $n_{1/2} = \alpha/\beta = 250$ KB here, is the rough line between "small" and "large".

Richer models exist. **LogP** splits the cost into latency $L$, per-message processor overhead $o$, a minimum gap $g$ between messages and processor count $P$ ([Culler et al., PPoPP 1993](https://people.eecs.berkeley.edu/~kubitron/cs258/handouts/papers/logp.pdf)), which matters when a CPU or GPU is busy sending and cannot overlap. GPU libraries in practice use alpha-beta-style tables per algorithm and protocol, now pipeline-aware: NCCL 2.32.6 "added a pipeline-based cost model with Vera Rubin tuning data for Ring, Tree, NVLS, and NVLSTree" ([NCCL 2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)).

### Lower Bounds

*Two simple arguments give floors that no algorithm can beat. Each step can at most double the number of processes that know something, and every process must receive every other process's contribution in some form.*

Chan, Heimlich, Purkayastha and van de Geijn tabulate the floors under the same model (one send and one receive at a time, any node can reach any other) ([Chan et al., 2007, Table 1](https://www.cs.utexas.edu/ftp/techreports/tr06-44.pdf)):

| Operation | Latency floor | Bandwidth floor | Compute floor |
|---|---|---|---|
| Broadcast | $\lceil \log_2 p \rceil \alpha$ | $n\beta$ | none |
| Reduce | $\lceil \log_2 p \rceil \alpha$ | $n\beta$ | $\frac{p-1}{p} n\gamma$ |
| Scatter, Gather | $\lceil \log_2 p \rceil \alpha$ | $\frac{p-1}{p} n\beta$ | none |
| All-gather | $\lceil \log_2 p \rceil \alpha$ | $\frac{p-1}{p} n\beta$ | none |
| Reduce-scatter | $\lceil \log_2 p \rceil \alpha$ | $\frac{p-1}{p} n\beta$ | $\frac{p-1}{p} n\gamma$ |
| All-reduce | $\lceil \log_2 p \rceil \alpha$ | $2\frac{p-1}{p} n\beta$ | $\frac{p-1}{p} n\gamma$ |

*In words:* the latency floor comes from doubling (after $k$ steps at most $2^k$ processes can hold information that started at one), and the all-reduce bandwidth floor of $2\frac{p-1}{p}n$ bytes was proved tight for any tree-connected network by Patarasuk and Yuan ([2009](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf)); its ring algorithm is worked step by step in [[GPU Cluster Infrastructure#Ring All-Reduce and Its Cost|GPU Cluster Infrastructure]]. *Worked example:* with $p = 8$ and $n = 1$ GB, any all-reduce needs at least 3 sequential steps and at least 1.75 GB sent per process. The ring meets the byte floor with 14 steps; recursive doubling meets the step floor with 3 GB per process. Neither meets both, which is why the next section exists.

These bounds assume the network only forwards bytes. A switch that adds bytes in flight changes the accounting (each process sends $n$ once), which is the idea behind [[#Reducing in the Network|in-network reduction]].

### Composition

*The two expensive collectives are built from cheaper halves, which is why most algorithm work targets reduce-scatter and all-gather.*

- **All-reduce = reduce-scatter + all-gather.** Rabenseifner's algorithm and the ring both have this shape ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)). Sharded data parallelism (ZeRO, FSDP) uses the halves directly: reduce-scatter the gradients so each rank owns a shard, all-gather the weights before use, which is [[Partitioning]] applied to model state.
- **Broadcast = scatter + all-gather** for long messages (van de Geijn's broadcast), instead of a binomial tree that sends the whole message $\log_2 p$ times (same source).
- **Reduce = reduce-scatter + gather** (Rabenseifner's reduce, same source).

## ***How We Got Here***
---
*The algorithms are thirty years old and came from MPI on supercomputers. Deep learning adopted them around 2017, pushed them to 100,000 GPUs, and added two new ideas: letting switches do the arithmetic, and letting solvers design the schedule.*

```mermaid
timeline
    title Collective communication
    1993 : LogP cost model (Culler et al.)
    1994 : Hockney latency-bandwidth model
    2005 : MPICH collectives paper (Thakur, Rabenseifner, Gropp) : size-based algorithm switching
    2007 : Chan et al. lower bounds and practice
    2009 : Patarasuk and Yuan prove the ring bandwidth-optimal : Two-tree algorithms (Sanders, Speck, Traff)
    2016 : Mellanox SHArP reduces inside InfiniBand switches
    2017 : Baidu brings ring all-reduce to deep learning
    2018 : Horovod
    2019 : NCCL 2.4 double binary trees, 24,576 GPUs
    2021 : SwitchML in-network aggregation (NSDI)
    2023 : TACCL synthesizes schedules (NSDI)
    2024 : TE-CCL as multi-commodity flow (SIGCOMM)
    2025 : NCCLX at 100k+ GPUs : NCCL 2.27 shrink, 2.28 device API : DeepEP all-to-all
    2026 : NCCL 2.32 pipeline cost model and Flow API
```

**MPI (1990s to 2009).** MPI standardised the operations; implementations then competed on algorithms. MPICH's 2005 paper is the reference point: it swapped in recursive doubling, recursive halving, Rabenseifner's reduce and van de Geijn's broadcast, chosen by message size, with thresholds such as recursive doubling for all-gathers under 512 KB and the ring above ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)). Chan et al. pinned down the lower bounds ([2007](https://www.cs.utexas.edu/ftp/techreports/tr06-44.pdf)); Patarasuk and Yuan proved the ring all-reduce bandwidth-optimal ([2009](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf)); and Sanders, Speck and Träff showed two complementary binary trees give full bandwidth for broadcast and reduction with logarithmic latency ([Parallel Computing, 2009](https://eprints.cs.univie.ac.at/210)).

**Deep learning arrives (2017 to 2019).** Distributed TensorFlow's standard approach was parameter servers, which Horovod's authors found hard to scale. In early 2017 Baidu published an article "evangelizing" ring all-reduce for gradients; Uber's Horovod started from Baidu's code and reported 88% scaling efficiency on Inception V3 and ResNet-101 ([Sergeev and Del Balso, 2018](https://ar5iv.labs.arxiv.org/html/1802.05799)). NCCL hit the ring's latency wall ("latency scales linearly with the number of GPUs") and in 2.4 adopted the 2009 two-tree idea as double binary trees, reporting "up to 180x improvement at 24k GPUs" on Summit ([Jeaugey, Feb 2019](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4)).

**Switches that add (2016 to 2021).** Mellanox's SHArP put aggregation nodes into InfiniBand switch ASICs, cutting an 8-byte MPI all-reduce on 128 hosts from 6.01 to 2.83 µs ([Graham et al., 2016](https://network.nvidia.com/pdf/solutions/hpc/paperieee_copyright.pdf)). SwitchML did the same on programmable Ethernet switches for training and reported "up to 5.5 times" faster training ([Sapio et al., NSDI 2021](https://www.usenix.org/conference/nsdi21/presentation/sapio)). NVIDIA later built the idea into NVSwitch (NVLink SHARP, "NVLS").

**Solvers design the schedule (2021 to 2024).** Hand-built rings and trees assume uniform links. TACCL encodes a topology "sketch" and synthesizes schedules up to 6.7x faster than NCCL ([Shah et al., NSDI 2023](https://www.usenix.org/conference/nsdi23/presentation/shah)); TE-CCL recasts the problem as multi-commodity flow and reaches about 2x TACCL's performance ([Liu et al., SIGCOMM 2024](https://www.microsoft.com/en-us/research/publication/rethinking-machine-learning-collective-communication-as-a-multi-commodity-flow-problem/)).

**Operations at 100k GPUs (2024 to 2026).** The frontier moved to scale and failure: Meta's NCCLX for 100,000+ GPUs ([2025](https://arxiv.org/html/2510.20171v4)), NCCL's communicator shrink and device API ([2.27](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27), [2.28](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)), and tracing systems that find the rank behind a hang ([Mycroft, 2025](https://arxiv.org/abs/2509.03018)).

## ***How It Works***
---
*A library holds a catalogue of algorithms with known costs, picks one per call from message size and topology, arranges it hierarchically over fast and slow links, and wraps it in a protocol for setup, ordering and failure.*

### The Algorithm Catalogue

*Each algorithm sits at a different point on the latency-versus-bandwidth line. The table is the core of the note: read across a row to see what an algorithm pays.*

Costs for $p$ processes (power of two) and an $n$-byte vector, from MPICH's analysis unless noted ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)):

| Collective | Algorithm | Cost | Good for |
|---|---|---|---|
| All-gather | Ring | $(p-1)\alpha + \frac{p-1}{p}n\beta$ | Large messages |
| All-gather | Recursive doubling | $\log_2 p\,\alpha + \frac{p-1}{p}n\beta$ | Small messages, power-of-two $p$ |
| Broadcast | Binomial tree | $\lceil\log_2 p\rceil(\alpha + n\beta)$ | Small messages |
| Broadcast | Scatter + ring all-gather (van de Geijn) | $(\log_2 p + p - 1)\alpha + 2\frac{p-1}{p}n\beta$ | Large messages |
| Reduce-scatter | Recursive halving | $\log_2 p\,\alpha + \frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$ | Commutative ops, up to 512 KB in MPICH |
| Reduce-scatter | Pairwise exchange | $(p-1)\alpha + \frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$ | Large messages |
| All-reduce | Recursive doubling | $\log_2 p\,\alpha + n\log_2 p\,\beta + n\log_2 p\,\gamma$ | Small messages |
| All-reduce | Rabenseifner (halving RS + doubling AG) | $2\log_2 p\,\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$ | Large messages |
| All-reduce | Ring (RS + AG) | $2(p-1)\alpha + 2\frac{p-1}{p}n\beta + \frac{p-1}{p}n\gamma$ | Large messages on rings of links ([Patarasuk and Yuan](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf)) |
| All-reduce | Double binary tree | Logarithmic latency, full bandwidth | Small and medium at large $p$ ([Jeaugey, 2019](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4)) |
| All-to-all | Bruck | $\log_2 p\,\alpha + \frac{n}{2}\log_2 p\,\beta$ | Tiny per-peer messages (MPICH: up to 256 bytes) |
| All-to-all | Pairwise exchange | $(p-1)\alpha + n\beta$ | Large per-peer messages |

How the main shapes work, in a line each:

- **Recursive doubling:** in round $k$, rank $r$ exchanges with rank $r \oplus 2^k$ (XOR). After $\log_2 p$ rounds everyone has everything. For all-gather the message doubles each round; for all-reduce the *whole* vector goes every round, which is why its byte term is $n\log_2 p$.
- **Recursive halving:** the mirror image for reduce-scatter. Each round, partners swap half of what they still hold and keep summing the other half, so data shrinks by half per round.
- **Ring:** $p-1$ neighbour-to-neighbour steps, each moving $n/p$ bytes; every link is busy every step.
- **Double binary tree:** two binary trees where every rank is an inner node in at most one, each carrying half the data, so no rank is a bandwidth bottleneck and depth stays logarithmic ([Sanders, Speck and Träff, 2009](https://eprints.cs.univie.ac.at/210); [Jeaugey, 2019](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4)).

```mermaid
sequenceDiagram
    participant R0 as Rank 0
    participant R1 as Rank 1
    participant R2 as Rank 2
    participant R3 as Rank 3
    Note over R0,R3: Recursive doubling all-reduce for p = 4, round 1 pairs r with r XOR 1
    R0->>R1: v0
    R1->>R0: v1
    R2->>R3: v2
    R3->>R2: v3
    Note over R0,R3: Each holds v0+v1 or v2+v3. Round 2 pairs r with r XOR 2
    R0->>R2: v0+v1
    R2->>R0: v2+v3
    R1->>R3: v0+v1
    R3->>R1: v2+v3
    Note over R0,R3: Every rank holds v0+v1+v2+v3 after log2(4) = 2 rounds
```

### Choosing by Message Size

*Libraries keep several algorithms and switch at crossover points the cost model predicts and benchmarks confirm. The crossover depends on the ratio $\alpha/\beta$ and on $p$.*

Recursive doubling and Rabenseifner's all-reduce have equal cost when

$$
\log_2 p\,\alpha = n\beta\left(\log_2 p - 2\tfrac{p-1}{p}\right)
\quad\Longrightarrow\quad
n^* = \frac{\log_2 p}{\log_2 p - 2\frac{p-1}{p}}\cdot\frac{\alpha}{\beta}
$$

(ignoring $\gamma$, which is small next to $\beta$ on GPUs). *In words:* below $n^*$ the extra $\log_2 p\,\alpha$ that Rabenseifner pays is worth more than the bytes recursive doubling wastes; above it, the bytes win. *Worked example:* $p = 8$, $\alpha = 5\,\mu s$, 50 GB/s links so $\alpha/\beta = 250$ KB. Then $n^* = \frac{3}{3 - 1.75} \cdot 250$ KB $= 600$ KB. Check at 600 KB: recursive doubling costs $15\,\mu s + 3 \cdot 600\text{ KB} \cdot 20\text{ ps} = 15 + 36 = 51\,\mu s$; Rabenseifner costs $30\,\mu s + 1.75 \cdot 600\text{ KB} \cdot 20\text{ ps} = 30 + 21 = 51\,\mu s$. At 64 KB recursive doubling wins (19 µs vs 32 µs); at 64 MB Rabenseifner wins (about 2.3 ms vs 3.9 ms).

Real switch points differ from the model because of contention, protocol overheads and pipelining. MPICH used measured thresholds (for example, binomial broadcast under 12 KB, van de Geijn above; Bruck all-to-all up to 256 bytes per message, then isend/irecv up to 32 KB, then pairwise exchange) ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)). NCCL makes the same choice per call across algorithm (ring, tree, NVLS, PAT, collnet) *and* wire protocol (Simple, LL, LL128), from a tuning table that a plugin can replace ([[Multi-GPU Communication - NVLink and NCCL#Algorithms and Protocols|details]]).

### Hierarchy and Topology

*Real clusters have two or three tiers of links that differ by 10x or more. Collectives that reduce on the fast tier first and send only the reduced data across the slow tier beat any flat algorithm.*

A typical hierarchical all-reduce for $m$ nodes of $k$ GPUs, each GPU with its own NIC ("rail"):

1. **Reduce-scatter inside each node** over NVLink. Each GPU ends with the node's sum for one $1/k$ shard.
2. **All-reduce across nodes** among GPUs with the same local index (one rail each), on $S/k$ bytes.
3. **All-gather inside each node** over NVLink.

Per NIC, step 2 sends $2\frac{m-1}{m}\cdot\frac{S}{k}$ bytes. *Worked example (simple model, no overlap):* $S = 10$ GB, $k = 8$, $m = 128$. Each NIC sends $2 \cdot \frac{127}{128} \cdot 1.25 \approx 2.48$ GB, about 50 ms at 50 GB/s. Steps 1 and 3 each move $\frac{7}{8} \cdot 10 = 8.75$ GB per GPU over NVLink at 900 GB/s per direction, about 10 ms each. The slow tier carries an eighth of the data, and it does so on all eight rails at once.

Topology also decides which *shape* fits. Patarasuk and Yuan's ring is bandwidth-optimal on any tree-connected network ([2009](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf)), while double binary trees keep latency logarithmic when $p$ is large ([Jeaugey, 2019](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4)). Placement is part of the algorithm: a job split across racks or across the oversubscribed spine pays for it on every collective, which is why [[Gang and Topology-Aware Scheduling]] packs jobs into NVLink domains and blocks. Meta's multi-building fabric cut cross-zone oversubscription "from 1:7 to 1:2.8" and NCCLX raised outstanding-data limits for cross-zone and cross-DC connections ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)).

### Synthesized Schedules

*When links are uneven (NVLink inside, NICs outside, some pairs missing), a solver can find a schedule that no textbook shape gives.*

- **The problem:** given a graph of links with latencies and bandwidths and a collective's demand (who must end with which chunks), choose which chunk goes over which link at which time step.
- **TACCL** asks the user for a "communication sketch" (logical topology, symmetry, chunk sizes) to shrink the search, then solves it; synthesized algorithms beat NCCL "by up to 6.7x" on DGX-2 and NDv2 and sped up Transformer-XL and BERT training by 11% to 2.3x ([Shah et al., NSDI 2023](https://www.usenix.org/conference/nsdi23/presentation/shah)).
- **TE-CCL** treats it as traffic engineering (multi-commodity flow over time), scales "to larger topologies than TACCL," and reports about 2x TACCL's schedule quality and 2.14x TACCL's algorithm bandwidth on a GPU testbed ([Liu et al., SIGCOMM 2024](https://www.microsoft.com/en-us/research/publication/rethinking-machine-learning-collective-communication-as-a-multi-commodity-flow-problem/)).
- **Execution:** TE-CCL emits its schedule as JSON for a runtime to execute (same source); Microsoft's MSCCL++ is one such runtime layer ([[Multi-GPU Communication - NVLink and NCCL#Trade-offs & Open Problems|NCCL note]]).

### Reducing in the Network

*If switches add the data as it passes, each GPU sends its vector once instead of about twice, and the GPU does no adding. This breaks the bandwidth floor above, which assumed the network only forwards.*

$$
\text{bytes sent per rank: } \underbrace{2\tfrac{p-1}{p}\,n}_{\text{ring, end hosts reduce}} \;\longrightarrow\; \underbrace{n}_{\text{switch reduces}}
$$

*In words:* each rank sends $n$ bytes up an aggregation tree of switches and receives the reduced $n$ bytes back. *Worked example:* 8 GPUs and 1 GB: a ring sends 1.75 GB per GPU, in-switch reduction sends 1 GB, so up to 1.75x less traffic, plus the freed GPU cores.

| System | Where the adding happens | Reported result |
|---|---|---|
| **SHArP** (Mellanox, 2016) | Aggregation nodes in SwitchIB-2 InfiniBand ASICs forming a logical tree | 8-byte all-reduce on 128 hosts: 6.01 µs to 2.83 µs; latency nearly flat from 32 hosts (2.66 µs) to 128 (2.79 µs) ([Graham et al.](https://network.nvidia.com/pdf/solutions/hpc/paperieee_copyright.pdf)) |
| **SwitchML** (NSDI 2021) | Programmable Ethernet switch dataplane | Training "up to 5.5 times" faster ([Sapio et al.](https://www.usenix.org/conference/nsdi21/presentation/sapio)) |
| **NVLink SHARP / NVLS** (Hopper and later) | NVSwitch, inside the NVLink domain | Fewer SMs for all-gather and reduce-scatter: "16 or more" down to "6 SMs or fewer" ([NCCL 2.27](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27)) |

The catches are switch memory (aggregation needs buffers per in-flight chunk), number formats (switches handle a limited set of types), multi-tenancy (how many jobs can hold aggregation trees at once) and packet loss on Ethernet. These belong to the wider topic of [[In-Network Computing]].

### All-to-All

*All-to-all is the odd one out: no reduction, every pair exchanges a distinct piece, and the total bytes cannot be reduced by clever routing. It carries [[Mixture of Experts]] token routing and distributed shuffles.*

- **Cost structure:** each rank must send $\frac{p-1}{p}$ of its data to others no matter what. Bruck's algorithm cuts the step count to $\log_2 p$ by forwarding through intermediaries, at the price of sending each byte about $\frac{1}{2}\log_2 p$ times; pairwise exchange sends each byte once in $p-1$ steps ([Thakur et al., 2005](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf)).
- **Skew:** in expert parallelism the per-peer sizes vary per step with the router's choices, so the collective is really a variable-size all-to-all (MPI's alltoallv), and the slowest receiver (a hot expert) sets the time, the same shape as a hot key in [[Hot Keys and Cache Stampedes]].
- **Specialised libraries:** DeepSeek's DeepEP provides dispatch and combine kernels for MoE. Its V2 moved from an NVSHMEM backend to NCCL's GPU-initiated networking (GIN), supports "scale-up and scale-out support up to EP2048," and reports up to 1.3x V1's peak while using up to 4x fewer SMs; on 8 Blackwell GPUs over NVLink it lists 726 GB/s dispatch and 740 GB/s combine logical bandwidth ([DeepEP README](https://github.com/deepseek-ai/DeepEP)). Database shuffles over the same primitives are in [[Distributed GPU Shuffles]].

### Communicators, Bootstrap and Ordering

*Before any data moves, every rank has to find every other rank and agree on the group. At 100,000 ranks that setup is itself a scaling problem.*

- **Bootstrap.** NCCL does not discover peers on its own: one rank creates a unique ID and an out-of-band channel (MPI, a TCP key-value store, PyTorch's rendezvous) hands it to everyone. That store is a small [[Coordination Services|coordination service]] on the job's critical path.
- **Scaling the setup.** Meta found that NCCL initialization at 96K ranks took over 4 minutes. NCCLX replaced the centralized bootstrap with TCPStore-based peer discovery, moved some setup algorithms from $O(N^2)$ to $O(N)$, connects lazily, and reports "up to 11× faster training startup time at 96K scale"; topology formation at 16K ranks fell from 18.45 s to 4.1 s ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)).
- **Testing at scale without the hardware.** NCCLX runs unmodified NCCL on CPU clusters, 32 processes per host, to emulate 96K ranks on 3,072 servers. It found a busy loop and an $O(N^2)$ path, and that beyond 64K ranks TCP connections were silently dropped when listen queues overflowed, fixed with reconnect retries and exponential back-off (same source). It is the collective-library version of [[Deterministic Simulation Testing]]: find scale bugs before a real run does.
- **Ordering as a correctness condition.** Because every rank must issue the same sequence, a code path that skips one collective on one rank produces a hang rather than an error, as in NCCLX's case of a tensor-parallel rank that hung on a code bug before issuing its collective ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)).

### When a Rank Fails or Slows Down

*In a collective, a crash and a slowdown look identical from outside: everyone else waits. Handling them takes the usual distributed-systems pieces (failure detection, membership change, agreement) applied to a lockstep group.*

```mermaid
sequenceDiagram
    participant A as Rank 0
    participant B as Rank 1
    participant C as Rank 2 (faulty NIC)
    participant Co as Coordinator
    A->>B: all-reduce step k
    B->>C: chunk
    Note over C: stops sending
    Note over A,B: blocked waiting on the ring
    A->>A: watchdog timeout fires
    A->>Co: report stuck collective (trace state)
    Co->>Co: localize first failed collective and rank
    Co->>A: abort communicator, shrink to ranks 0 and 1
    Co->>B: abort communicator, shrink to ranks 0 and 1
    Note over A,B: continue on fewer ranks, or roll back step k
    Co->>C: evict, replace, later grow group
```

1. **Detect.** A watchdog timeout is the default detector, and it has the timeout dilemma from [[Reliability Patterns]]: too short trips on a flapping link, too long idles the whole cluster (see [[GPU Cluster Infrastructure#Detection and Recovery|GPU Cluster Infrastructure]] for MegaScale's choice).
2. **Localize.** A timeout says *that* something hung, not *where*. Cascades make it worse: once one rank stops, every collective downstream stalls too. NCCL's RAS subsystem (since 2.24, per [NCCLX](https://arxiv.org/html/2510.20171v4)) reports mismatched collective counts and tells unreachable ranks apart from ranks that left ([NVIDIA, Jun 2025](https://developer.nvidia.com/blog/improved-performance-and-monitoring-capabilities-with-nvidia-collective-communications-library-2-26/)). Meta found RAS could not separate original from cascaded failures and added CollTrace, which records per-collective and RDMA-level state; rules then find the collective that failed first and the rank that never joined. In one 8K-GPU case it traced repeated restarts to a host whose NIC had stopped sending; in another it showed one tensor-parallel rank had hung on a code bug before issuing its collective ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)). ByteDance's Mycroft traces collective state the same way and, deployed for over six months, detected anomalies within 15 seconds in 90% of cases and found the root cause within 20 seconds in 60% ([Deng et al., 2025](https://arxiv.org/abs/2509.03018)).
3. **Change membership.** `ncclCommAbort` cancels in-flight work; `ncclCommShrink` (2.27) builds a communicator without the failed ranks ([NVIDIA, Jul 2025](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27)); 2.32.6 relaxed `ncclCommGrow` for re-adding ranks and let abort interrupt blocking network setup ([NCCL 2.32.6 notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)).
4. **Agree and recover.** Someone must decide the new group and make every survivor use the same one, which is a membership problem ([[Gossip and Membership]], [[Coordination Services]]). Meta trains with hybrid sharded data parallelism so a fault only takes down its replica group: "the coordinator is responsible for fault detection and dynamic group management," the faulty group shuts down while others continue, and after repair "a new 4K-GPU group is formed and re-integrated into training" ([NCCLX, 2025](https://arxiv.org/html/2510.20171v4)). PyTorch's torchft does the same with a Lighthouse server, heartbeats and a quorum that "enforce[s] no split-brain conditions"; each step commits only if every participating group succeeded, otherwise all discard the gradients, and a restarted group copies weights from a live peer instead of a checkpoint ([PyTorch, Jun 2025](https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/)).

*Worked example (torchft's test).* 30 replica groups of 10 L40S GPUs trained a 1B Llama 3 with checkpointing disabled while one group was killed every 60 s. Over about 19 hours, 5,145 of 6,249 steps committed (82.3% step efficiency) with an average of 29.6 groups taking part. With a failure every ~15 s on average, only 18.9 of 30 groups took part per step and 30.2% of steps committed, yet the model still converged (same source). The step is a transaction; the membership changes underneath it.

**Stragglers are the common case.** In ByteDance's five-month trace of 3,079 jobs on at least 128 GPUs, "42.5% of the jobs are at least 10% slower due to stragglers," and at the tail stragglers wasted 45% of a job's allocation. The causes were mostly not bad hardware: uneven pipeline-stage partitioning, uneven sequence lengths across microbatches, and Python garbage-collection pauses, with slow computation more often to blame than slow communication ([Lin et al., OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/lin-jinkun); [arXiv](https://arxiv.org/html/2505.05713v2)). Hedging tricks from [[Tail Latency and Hedging]] do not transfer directly, because a collective cannot proceed without every rank's contribution; the fixes are balancing work and evicting persistently slow nodes ([[Gray and Fail-Slow Failures]], [[Fleet Health and Hardware Screening]]).

## ***Where It Is Now***
---
*As of November 2026: the algorithm catalogue is stable, and the work is in four places: communication moving into GPU kernels and off the cores, cost models for new hardware, collectives at 100,000+ GPUs, and recovering from faults without restarting.*

- **NCCL 2.32.6 (docs updated Nov 2026).** A pipeline-based cost model with Vera Rubin tuning for Ring, Tree, NVLS and NVLSTree; faster topology search for 32-to-40-GPU NVLink domains; an experimental latency-oriented `AlltoAll_LL` kernel; an experimental Flow device API "for pipelined collective kernels over LSA and GIN connections"; a RAS check that network devices are consistent across nodes and a DIAG debug subsystem; and fixes to shrink, grow and abort ([release notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html)).
- **Device-side collectives.** Since NCCL 2.28 (Nov 2025) kernels can start communication over NVLink load/store, NVLink SHARP multicast or GPU-initiated networking, and copy-engine collectives move some traffic off the SMs ([NVIDIA, Nov 2025](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)). The library is becoming a set of primitives fused into model kernels; see [[GPU-Initiated Communication with NVSHMEM]] for the one-sided alternative.
- **Hyperscaler forks.** Meta's NCCLX (paper first posted Oct 2025, v4 dated Nov 2025) adds a host-driven, zero-copy CTran transport beside NCCL's kernels and reports Llama 4 per-step latency cut "by up to 12%" and 15% to 80% better decoding latency for Llama 4 Maverick ([NCCLX](https://arxiv.org/html/2510.20171v4)).
- **MoE all-to-all as a first-class collective.** DeepEP V2 runs on NCCL's GIN backend up to EP2048 ([DeepEP](https://github.com/deepseek-ai/DeepEP)), and NCCL itself added a latency-oriented all-to-all.
- **Fault tolerance moved from restart to shrink.** NCCL shrink/grow, NCCLX's replica-group shrink and grow, and torchft's per-step quorum all keep healthy ranks training. Semi-synchronous methods such as DiLoCo go further and cut how often the cross-group collective happens: torchft measured about 4,000 tokens/s syncing every 40 steps versus about 1,200 for HSDP2 in its test ([PyTorch, Jun 2025](https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/)). The same pressure drives training across sites ([[Multi-Datacenter Training]]).
- **In-network collectives on Ethernet.** Ultra Ethernet's 1.1 specification (Oct 2026) lists in-network collectives among its additions ([[GPU Cluster Infrastructure#Ethernet Took Over Scale-Out|GPU Cluster Infrastructure]]); the sources read for this note did not show shipping switch support or NCCL integration yet.

## ***Trade-offs & Open Problems***
---
*Every collective design chooses where to pay: in start-up latency or in bytes, in GPU cores or in switch memory, in a rigid group that is easy to reason about or an elastic one that is hard to agree on.*

| Choice | Gains | Costs |
|---|---|---|
| Ring | Bandwidth-optimal, simple, any network with a cycle | Latency grows linearly in $p$ |
| Trees, recursive doubling | Logarithmic latency | Extra bytes (recursive doubling) or bandwidth loss across switch tiers |
| In-network reduction | Half the traffic, no GPU cores spent adding | Switch buffers, limited types, one more vendor-specific layer |
| Synthesized schedules | Fit uneven topologies | Solver time, per-topology artifacts, harder to debug |
| Kernel-side communication | Overlap, fewer launches, small-message speed | Competes for SMs and HBM; ties code to one vendor's API |
| Elastic groups | Survive faults without restart | Need agreement on membership; the math changes with group size |

- **Cost models drift.** Alpha-beta tables ignore contention, congestion control and pipelining, and NCCL's tuner sometimes guesses wrong, which is why it is a plugin and why operators fork it.
- **Determinism.** Different algorithms add numbers in different orders, and floating-point addition is not associative, so switching ring for tree (or changing $p$) changes results bit for bit. Reproducible training needs a fixed reduction order ([[Deterministic and Batch-Invariant Kernels]]).
- **Fault semantics are still ad hoc.** Each stack (NCCL shrink and grow, NCCLX's replica groups, torchft's quorum) defines its own detection, agreement and rollback, with no common contract. Cascaded hangs still need specialised tracing to localize.
- **Stragglers are mostly not the network.** The OSDI 2025 study points at work imbalance and runtime pauses, so the fix often lives in the training framework, not the collective library.
- **Two-tier cliff.** The gap between NVLink-domain and NIC bandwidth keeps growing with each NVLink generation, so hierarchy and placement matter more each year.
- **Lock-in.** NVLS, multimem and the NCCL device API are NVIDIA-only; AMD's RCCL mirrors the API ([[ROCm and HIP]]), but schedules and kernels written against NVIDIA hardware do not port.

## ***Resources***
---
*Read the MPICH paper for the algorithm catalogue with costs, Chan et al. for the bounds, then NCCLX and Mycroft for what operating collectives at scale looks like today.*

**Theory and classic algorithms**
- [Optimization of Collective Communication Operations in MPICH](https://web.cels.anl.gov/~thakur/papers/mpi-coll.pdf): Rajeev Thakur, Rolf Rabenseifner, William Gropp, IJHPCA 2005. The cost table and size thresholds.
- [Collective Communication: Theory, Practice, and Experience](https://www.cs.utexas.edu/ftp/techreports/tr06-44.pdf): Ernie Chan, Marcel Heimlich, Avi Purkayastha, Robert van de Geijn, CCPE 2007 (FLAME Working Note #22). Lower bounds.
- [Bandwidth Optimal All-reduce Algorithms for Clusters of Workstations](https://www.cs.fsu.edu/~xyuan/paper/09jpdc.pdf): Pitch Patarasuk, Xin Yuan, JPDC 2009.
- [Two-Tree Algorithms for Full Bandwidth Broadcast, Reduction and Scan](https://eprints.cs.univie.ac.at/210): Peter Sanders, Jochen Speck, Jesper Larsson Träff, Parallel Computing 2009.
- [LogP: Towards a Realistic Model of Parallel Computation](https://people.eecs.berkeley.edu/~kubitron/cs258/handouts/papers/logp.pdf): David Culler et al., PPoPP 1993.
- [The communication challenge for MPP: Intel Paragon and Meiko CS-2](https://api.crossref.org/works/10.1016%2FS0167-8191%2806%2980021-9): Roger Hockney, Parallel Computing 1994. The latency-bandwidth model.

**In-network reduction and synthesis**
- [Scalable Hierarchical Aggregation Protocol (SHArP)](https://network.nvidia.com/pdf/solutions/hpc/paperieee_copyright.pdf): Richard Graham et al., Mellanox, 2016.
- [Scaling Distributed Machine Learning with In-Network Aggregation](https://www.usenix.org/conference/nsdi21/presentation/sapio): Amedeo Sapio et al., NSDI 2021.
- [TACCL](https://www.usenix.org/conference/nsdi23/presentation/shah): Aashaka Shah et al., NSDI 2023.
- [TE-CCL](https://www.microsoft.com/en-us/research/publication/rethinking-machine-learning-collective-communication-as-a-multi-commodity-flow-problem/): Xuting Liu, Behnaz Arzani et al., SIGCOMM 2024.

**Deep learning practice**
- [Horovod](https://ar5iv.labs.arxiv.org/html/1802.05799): Alexander Sergeev, Mike Del Balso, Uber, 2018. Ring all-reduce enters deep learning via Baidu.
- [Massively Scale Your Deep Learning Training with NCCL 2.4](https://developer.nvidia.com/blog/massively-scale-deep-learning-training-nccl-2-4): Sylvain Jeaugey, NVIDIA, Feb 2019.
- [Collective Communication for 100k+ GPUs (NCCLX)](https://arxiv.org/html/2510.20171v4): Min Si, Pavan Balaji, James Hongyi Zeng et al., Meta, first posted Oct 2025 (v4 dated Nov 2025).
- [DeepEP](https://github.com/deepseek-ai/DeepEP): DeepSeek, expert-parallel all-to-all kernels.
- NCCL posts: [2.26 (RAS, PAT)](https://developer.nvidia.com/blog/improved-performance-and-monitoring-capabilities-with-nvidia-collective-communications-library-2-26/), [2.27 (shrink, symmetric memory)](https://developer.nvidia.com/blog/enabling-fast-inference-and-resilient-training-with-nccl-2-27), [2.28 (device API)](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/), [2.32.6 release notes](https://docs.nvidia.com/deeplearning/nccl/release-notes/rel_2-32-6.html).

**Failures and stragglers**
- [Mycroft: Tracing Dependencies in Collective Communication Towards Reliable LLM Training](https://arxiv.org/abs/2509.03018): Yangtao Deng et al., ByteDance, Sep 2025.
- [Understanding Stragglers in Large Model Training Using What-if Analysis](https://www.usenix.org/conference/osdi25/presentation/lin-jinkun): Jinkun Lin et al., NYU and ByteDance, OSDI 2025.
- [Fault Tolerant Llama Training with torchft](https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/): Tristan Rice, Howard Huang, PyTorch, Jun 2025.

## ***Related Notes***
---
*Start with GPU Cluster Infrastructure for the cluster these collectives run on and the NVLink and NCCL note for the library's internals; the failure-handling notes explain the detection and membership pieces this note borrows.*

- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch, NCCL's channels, protocols and API from the GPU programmer's side (GPU Programming area).
- [[GPU Cluster Infrastructure]] — The ring all-reduce derivation, fabrics, failure statistics and recovery loops at thousands of GPUs.
- [[RDMA and Datacenter Transports]] — The NIC transports that carry inter-node collective traffic.
- [[Gang and Topology-Aware Scheduling]] — Why collectives force all-or-nothing placement, and how placement sets their cost.
- [[Tail Latency and Hedging]] — Stragglers in fan-out systems, and why hedging does not carry over to lockstep collectives.
- [[Gray and Fail-Slow Failures]] — Slow ranks that stall every collective.
- [[Fleet Health and Hardware Screening]] — Keeping bad nodes out of collective groups.
- [[Failure Models]] — Crash, omission and slow failures, and why job failure rates grow with group size.
- [[Reliability Patterns]] — Timeouts and their trade-offs, as with collective watchdogs.
- [[Coordination Services]] — Rendezvous stores and coordinators that bootstrap and re-form communicators.
- [[Gossip and Membership]] — Heartbeats and agreeing on who is in the group.
- [[Deterministic Simulation Testing]] — Testing at scale without hardware, like NCCLX's CPU emulation.
- [[Partitioning]] — Reduce-scatter and all-gather as sharding of model state.
- [[Hot Keys and Cache Stampedes]] — Skewed load, the same shape as a hot expert in all-to-all.
- [[Distributed Training]] — Which parallelism produces which collective (AI & ML area).
- [[Mixture of Experts]] — All-to-all token routing (AI & ML area).
- [[GPU-Initiated Communication with NVSHMEM]] — One-sided, kernel-initiated communication (GPU Programming area).
- [[GPUDirect RDMA and Storage]] — How GPUs reach NICs without host copies (GPU Programming area).
- [[Distributed GPU Shuffles]] — Variable-size all-to-all for database operators (GPU Programming area).
- [[Deterministic and Batch-Invariant Kernels]] — Why reduction order changes results (GPU Programming area).
- [[GPU Fault Tolerance in Production]] — NCCL timeouts and Xid errors from the device side (GPU Programming area).
- [[ROCm and HIP]] — RCCL on AMD GPUs.
- [[In-Network Computing]] — Programmable switches for aggregation, caching, locks and ordering, and where in-network collectives stand in late 2026.
- [[Checkpointing]] — The fallback when a group cannot shrink and continue.
- [[Multi-Datacenter Training]] — Site-aware rings and trees, and collectives across WANs.
- [[Elastic Training and Job Migration]] — Planned: growing and shrinking whole jobs.
- [[Distributed Tracing and Sampling]] — Request tracing, context propagation and sampling in services; the general form of what Mycroft does for collectives.
