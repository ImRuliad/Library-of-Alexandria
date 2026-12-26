---
aliases:
  - GossipSub
  - meshsub
tags:
  - distributed-systems
  - coordination
  - gossip
  - pubsub
  - peer-to-peer
  - blockchain
status: complete
sources:
  - https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.0.md
  - https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md
  - https://py-libp2p.readthedocs.io/en/stable/gossipsub-1.2.html
  - https://py-libp2p.readthedocs.io/en/latest/gossipsub-1.3.html
  - https://roadmap.vac.dev/p2p/ift/2026q1-nimlibp2p-gossipsub-extensions
  - https://arxiv.org/abs/2007.02754
  - https://asc.di.fct.unl.pt/~jleitao/pdf/srds07-leitao.pdf
  - https://ethresear.ch/t/ethereum-node-message-propagation-bandwidth-consumption/19952
  - https://ethresear.ch/t/gossipsub-message-propagation-latency/19982
  - https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652
  - https://research.logos.co/rlog/gsub-idontwant-perf-eval
  - https://arxiv.org/html/2504.10365v1
  - https://arxiv.org/abs/2505.17337
  - https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118
  - https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893
  - https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017
  - https://ethereum.github.io/consensus-specs/fulu/partial-columns/p2p-interface/
  - https://ethereum.github.io/consensus-specs/gloas/partial-columns/p2p-interface/
  - https://notes.ethereum.org/@ethpandaops/blob-scaling-2026
  - https://ethereum-magicians.org/t/p2p-networking-6-august-12-2026/29404
  - https://hackmd.io/@sukunrt/rkaAZAeUfx
  - https://arxiv.org/pdf/2610.21526
  - https://specs.optimism.io/protocol/rollup-node-p2p.html
  - https://etherworld.co/ethereum-protocol-update-acdc-190/
  - https://etherworld.co/ethereum-protocol-update-acdc-193/
  - https://coinranking.com/news/ethereum-targets-january-26-glamsterdam-mainnet-hoodi-test-december
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Push, Pull and the Duplicate Tax|Push, Pull and the Duplicate Tax]]
    - [[#Plumtree: Eager Links and Lazy Links|Plumtree: Eager Links and Lazy Links]]
    - [[#Sybils and Eclipses|Sybils and Eclipses]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#v1.0: A Mesh Plus Gossip|v1.0: A Mesh Plus Gossip]]
    - [[#v1.1: Peer Scoring and Hardening|v1.1: Peer Scoring and Hardening]]
    - [[#v1.2: IDONTWANT and Why It Underdelivers|v1.2: IDONTWANT and Why It Underdelivers]]
    - [[#Large Messages: Staggering, Fragments and IMRECEIVING|Large Messages: Staggering, Fragments and IMRECEIVING]]
    - [[#Announce Then Pull: v2.0 and PPPT|Announce Then Pull: v2.0 and PPPT]]
    - [[#v1.3 Extensions and Partial Messages|v1.3 Extensions and Partial Messages]]
    - [[#Beyond the Mesh: Coded Gossip and Waggle|Beyond the Mesh: Coded Gossip and Waggle]]
    - [[#The Variants Side by Side|The Variants Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Gossipsub is the libp2p publish-subscribe protocol that moves blocks, votes and data through Ethereum, Filecoin and other open peer-to-peer networks. Each node pushes full messages to a small mesh of peers and tells everyone else only the message IDs; since 2020 it also scores peers to survive Sybil and eclipse attacks. Almost every change since then is a fight against duplicates: the same large message arriving several times over and eating the bandwidth that more blobs would need.*

- **The core (v1.0):** per topic, keep a mesh of about $D$ peers (6 by default, 4 to 12 allowed) and push every new message to them; every heartbeat, send `IHAVE` lists of recent IDs to some non-mesh peers, who can pull with `IWANT` ([spec v1.0](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.0.md)).
- **Hardening (v1.1):** a per-peer score built from time in mesh, first deliveries, delivery shortfall, invalid messages, IP colocation and misbehaviour decides who stays in the mesh, who gets gossip and whose messages are ignored; plus flood publishing, outbound quotas, opportunistic grafting and prune backoff ([spec v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md); [Vyzovitis et al., 2020](https://arxiv.org/abs/2007.02754)).
- **Duplicate control (v1.2 on):** `IDONTWANT` tells mesh peers "I already have it". On Ethereum it cut the mean duplicates per large message from 3 to 2 and the tail from 34-40 to 6-8, less than hoped, because most duplicates are already in flight ([ProbeLab, Jun 2025](https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652)).
- **Successors:** announce-then-pull (v2.0 proposal, PPPT), large-message tricks (staggering, fragments, `IMRECEIVING`), and the *partial messages* extension, which lets peers swap only the blob cells they lack; it cut column traffic about 10x in a two-node devnet ([MarcoPolo, Sep 2025](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)).
- **As of December 12, 2026:** Ethereum runs gossipsub v1.2; partial columns are specified for Fulu and Gloas and were near merge in Lighthouse and Prysm for Glamsterdam devnets in August 2026; an opt-in [[Network Coding for Data Availability|RLNC]] sidecar carries some mainnet blocks; and a "Waggle" proposal would drop the fixed mesh altogether.

## ***The Problem***

---

*An open network has to get a block to thousands of nodes within a few seconds, over home links, with an unknown fraction of the peers lying, idle or trying to isolate someone. Trees are fast but brittle, flooding is robust but wasteful, and an attacker can fake as many identities as they like.*

Ethereum's beacon chain gives each block a 4-second window: ProbeLab measured about 98% of block arrivals inside it across five clients and three continents, with most 50-150 KB blocks arriving in 1 to 3 seconds and a tail out to almost 12 seconds ([ProbeLab, Jul 2024](https://ethresear.ch/t/gossipsub-message-propagation-latency/19982)). Missing it raises fork risk. At the same time each node also relays attestations, aggregates and, since PeerDAS, data columns (see [[Data Availability Sampling]]). Post-quantum votes make the first two much larger: about 2.2 to 3 KB per signature and hundreds of KiB per aggregate proof ([[Post-Quantum Signature Aggregation]]).

Three requirements pull against each other:

| Requirement | Pushes toward | Why that hurts |
|---|---|---|
| Low latency | Push full messages, many hops in parallel | Every extra push is a duplicate for someone |
| Low bandwidth | Send IDs, pull bodies on demand | Each pull adds a round trip per hop |
| Attack resistance | Many independent paths, untrusted peers checked | More paths mean more duplicates; checks need state |

Classical [[Reliable Broadcast]] assumes a known membership and gives deterministic guarantees; [[Gossip and Membership|epidemic gossip]] drops both for probabilistic delivery. Gossipsub lives in between: open membership, no global view, but a per-topic overlay that is deliberately kept small and well connected, with local judgement of each neighbour.

## ***Foundations***

---

*Three ideas carry the whole design: pushing is fast but sends roughly one copy per mesh link, a tree of "eager" links with "lazy" announcements on the rest removes the duplicates, and in an open network the hard adversary is the one that controls who you are connected to.*

### Push, Pull and the Duplicate Tax

In pure push over a random overlay where every node forwards to its $D$ neighbours except the one it heard from, each node ends up receiving close to one copy per neighbour. Cskiraly's simulations measure about $D-1$ copies per node for pure push and about 1 for pure pull, which instead has the highest latency ([PPPT, Apr 2025](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118)).

$$
T_{\text{push}} \approx n\,(D-1), \qquad \text{wasted fraction} \approx 1 - \frac{1}{D-1}, \qquad \text{hops} \approx \log_{D-1} n
$$

*In plain English:* the network sends about $D-1$ copies of every message for each node that needed one, so most bytes are duplicates, but the message also fans out $D-1$ ways per hop, so it reaches everyone in a few hops.

*Worked example (idealized):* $n = 1{,}000$ nodes, $D = 8$, a 128 KB block. Push sends about $1{,}000 \times 7 = 7{,}000$ copies, roughly 0.9 GB network-wide, where 1,000 copies (about 128 MB) would do, so about 6 in 7 bytes are duplicates. Hops: $\log_7 1000 \approx 3.6$, so about 4. Real networks do better than this bound because peers that already have a message are often skipped, and worse because large messages are still in flight when the next copy starts: before `IDONTWANT`, a mainnet listener saw a mean of 3 duplicates per large message and a tail of 34 to 40 ([ProbeLab, Jun 2025](https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652)).

Pull flips the costs: one copy per node, but each hop costs an announce, a request and a response, about 1.5 round trips instead of 0.5.

### Plumtree: Eager Links and Lazy Links

Leitão, Pereira and Rodrigues's *epidemic broadcast trees* (Plumtree, Lisbon technical report, May 2007) is the direct ancestor of gossipsub's split ([report](https://asc.di.fct.unl.pt/~jleitao/pdf/srds07-leitao.pdf)):

- Each node keeps **eagerPushPeers** (get the full message at once) and **lazyPushPeers** (get only `IHAVE` with the ID). All links start eager.
- On a **duplicate**, the receiver moves that sender to lazy and sends `PRUNE`. After the first broadcast, the eager links form a spanning tree that favours the lowest-latency paths from that source.
- On an `IHAVE` whose body does not arrive before a timer, the node sends `GRAFT`, which fetches the message and turns the link eager again, healing the tree.
- Peer sampling comes from HyParView (active view of 5, fanout 4 in their runs).

In PeerSim with 10,000 nodes, Plumtree kept relative message redundancy near 0 against about 3 for eager gossip, with 100% reliability under 50 failures per cycle; its overhead is the small `IHAVE` messages ([report](https://asc.di.fct.unl.pt/~jleitao/pdf/srds07-leitao.pdf)). Gossipsub keeps the vocabulary (`GRAFT`, `PRUNE`, `IHAVE`) but not the per-source tree: its mesh is per topic and shared by every publisher, which is simpler with many publishers and costs duplicates.

### Sybils and Eclipses

In an open network, identities are free. An attacker can spin up many peers (a **Sybil** attack) and try to fill a victim's mesh (an **eclipse**), then drop, delay or censor what the victim sees. Crash-fault gossip analysis, as in [[Gossip and Membership]], does not cover this; the [[Failure Models|failure model]] is closer to [[Byzantine Fault Tolerance|Byzantine]] relays that cannot forge signatures but can choose what to forward. Gossipsub's answer is not consensus but local reputation: each node scores each peer from what it can observe, and keeps some connections the attacker cannot choose (outbound dials, explicit peers) ([Vyzovitis et al., 2020](https://arxiv.org/abs/2007.02754)). Who the candidates are in the first place comes from discovery (discv5 in Ethereum, the Kad-DHT in IPFS), covered with the eclipse attacks on it in [[Peer Discovery and Kademlia DHTs]].

## ***How We Got Here***

---

*Gossipsub started as a bandwidth fix for flooding pub/sub, was hardened for Filecoin and Ethereum's launch in 2020, and since 2024 has been reworked almost entirely around large messages, because blobs made duplicates the bottleneck.*

```mermaid
timeline
    title Gossip broadcast to gossipsub's successors
    1987 : Demers et al., epidemic algorithms
    2007 : Plumtree, eager and lazy push over a tree
    2020 : Gossipsub v1.1 paper, peer scoring for Filecoin and ETH2
    2021 : v1.1 spec revision r8 (Dec)
    2024 : ProbeLab measures IHAVE and duplicate bandwidth (Jul)
         : IDONTWANT performance study (Oct)
    2025 : v2.0 announce-and-pull proposal (Mar)
         : PPPT push-pull phase transition, staggering and fragmentation paper (Apr)
         : PREAMBLE and IMRECEIVING paper (May)
         : IDONTWANT impact measured on mainnet (Jun)
         : Partial messages extension (Sep)
    2026 : Partial columns in Glamsterdam devnet work, Waggle proposal (Aug)
         : Robustness study of blockchain gossip (Oct)
         : RLNC sidecar on Ethereum mainnet (Oct)
```

- **Epidemic roots.** Random pairwise exchange (Demers et al., 1987) gives eventual delivery with no coordinator; see [[Gossip and Membership]].
- **Mesh plus gossip.** Gossipsub v1.0 bounded the cost of flooding with a per-topic mesh of about $D$ peers and moved everything else to ID-only gossip ([spec v1.0](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.0.md)).
- **Adversarial hardening.** v1.1 added scoring and the mitigations described below; the paper evaluated it on more than 5,000 VMs on AWS and reported it resisted every attack considered ([arXiv 2007.02754](https://arxiv.org/abs/2007.02754)). The spec is at "Candidate Recommendation", revision r8 of December 14, 2021 ([spec v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md)).
- **Bandwidth becomes the story.** A 2024 ProbeLab trace on Holesky found `IHAVE` gossip at about 30% of outbound and 42.5% of inbound bandwidth, and recommended v1.2's duplicate suppression ([ProbeLab, Jul 2024](https://ethresear.ch/t/ethereum-node-message-propagation-bandwidth-consumption/19952)). Blobs, then PeerDAS columns, then the push for more blobs per block turned that into a hard limit.

## ***How It Works***

---

*Read the versions as layers: v1.0 is the routing, v1.1 the defence, v1.2 the first duplicate fix, and everything after is about large messages, either by not pushing bodies that are probably redundant, or by not sending whole messages at all.*

### v1.0: A Mesh Plus Gossip

Per topic each node keeps a **mesh** (full-message peers) and, for topics it publishes to without subscribing, a **fanout** set. Four control messages ride on the same stream as data ([spec v1.0](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.0.md)):

| Message | Meaning |
|---|---|
| `GRAFT` | Add me to your mesh for this topic (answered with `PRUNE` if not subscribed) |
| `PRUNE` | Remove the mesh link |
| `IHAVE` | IDs of messages I saw recently (sent to non-mesh peers) |
| `IWANT` | Send me these full messages (from your message cache) |

| Parameter | Purpose | Default |
|---|---|---|
| $D$ / $D_{low}$ / $D_{high}$ | Target / refill below / trim above mesh size | 6 / 4 / 12 |
| $D_{lazy}$ | Peers to gossip `IHAVE` to | $D$ |
| `heartbeat_interval` | Mesh repair and gossip emission | 1 s |
| `mcache_len` / `mcache_gossip` | History windows kept / advertised | 5 / 3 |
| `seen_ttl` | How long seen IDs are remembered | 2 min |
| `fanout_ttl` | Fanout state lifetime without publishing | 60 s |

Each heartbeat a node grafts random topic peers if its mesh fell below $D_{low}$, prunes down to $D$ if above $D_{high}$, refreshes fanout, and sends `IHAVE` for the last `mcache_gossip` windows to $D_{lazy}$ non-mesh peers. Deployments tune these: the OP Stack rollup node uses $D = 8$, $D_{low} = 6$, $D_{high} = 12$, $D_{lazy} = 6$ and a 0.5 s heartbeat for its unsafe-block topics ([OP Stack spec](https://specs.optimism.io/protocol/rollup-node-p2p.html)); Ethereum's beacon network heartbeat is 0.7 s, and each `IHAVE` may list up to 5,000 IDs of 40 bytes, up to about 200 KB per heartbeat ([ProbeLab, Jul 2024](https://ethresear.ch/t/ethereum-node-message-propagation-bandwidth-consumption/19952)).

```mermaid
sequenceDiagram
    participant P as Publisher
    participant A as Mesh peer A
    participant B as Mesh peer B
    participant C as Non-mesh peer C
    P->>A: message m (eager push)
    P->>B: message m (eager push)
    A->>B: message m (duplicate for B)
    Note over A,C: next heartbeat
    A->>C: IHAVE [id(m)]
    C->>A: IWANT [id(m)]
    A->>C: message m (pulled)
```

### v1.1: Peer Scoring and Hardening

v1.1 (`/meshsub/1.1.0`) is backward compatible and adds a score per peer, kept locally and never shared ([spec v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md)):

$$
\text{Score}(p) = \text{TopicCap}\Big(\sum_{i} t_i\,\big(w_1 P_1 + w_2 P_2 + w_3 P_3 + w_{3b} P_{3b} + w_4 P_4\big)\Big) + w_5 P_5 + w_6 P_6 + w_7 P_7
$$

| Term | Measures | Sign of weight | Shape |
|---|---|---|---|
| $P_1$ | Time in mesh | + | Capped linear |
| $P_2$ | First message deliveries | + | Capped count, decays |
| $P_3$ | Mesh delivery shortfall below a threshold | − | Deficit squared, after an activation period |
| $P_{3b}$ | Shortfall at the moment of prune | − | Sticky, added on prune |
| $P_4$ | Invalid messages | − | Count squared |
| $P_5$ | Application-specific | + | Any |
| $P_6$ | Peers sharing one IP beyond a threshold | − | Surplus squared |
| $P_7$ | Behaviour (broken `GRAFT`s, unanswered `IWANT`s) | − | Counter squared, decays |

*In plain English:* a peer earns points for staying in your mesh and for being first to bring you new valid messages, and loses points, quadratically, for under-delivering, sending junk, sharing an IP with many peers, or breaking protocol rules. Counters decay at each interval so old behaviour fades.

The score drives everything through thresholds, from mild to severe: below **0** a peer is pruned and never grafted or exchanged; below **GossipThreshold** no gossip goes to or comes from it; below **PublishThreshold** your own messages are not flood-published to it; below **GraylistThreshold** its RPCs are ignored. **AcceptPXThreshold** (positive) gates whose peer lists you trust, and **OpportunisticGraftThreshold** triggers mesh repair.

*Worked example (illustrative weights, not any network's real ones):* one topic with weight 1, $P_3$ threshold of 4 mesh deliveries per window, $w_3 = -2$, GossipThreshold $= -10$. A peer delivering 4 or more contributes 0; one delivering only 1 has deficit 3, so $P_3 = 9$ and its contribution is $-18$, which drops it below the gossip threshold until it recovers or decays out. A peer with 5 invalid messages and $w_4 = -10$ gets $P_4 = 25$, contribution $-250$, enough to graylist it. The squares make small lapses cheap and persistent abuse expensive.

The other v1.1 mitigations ([spec v1.1](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md)):

- **Flood publishing.** Your own messages go to *all* connected topic peers above the publish threshold, not just the mesh, so an attacker who captured your mesh cannot hide your publications. On by default.
- **Adaptive gossip.** `IHAVE` goes to a fraction $g$ of eligible peers (recommended 0.25), at least $D_{lazy}$.
- **Outbound quota $D_{out}$.** At least $D_{out}$ mesh peers (default 2 for $D = 6$, below $D_{low}$ and at most $D/2$) must be connections *you* dialled, which an attacker flooding you with inbound connections cannot fill. When pruning, keep the top $D_{score}$ (4 or 5) by score and pick the rest at random.
- **Opportunistic grafting.** About every minute, if the median mesh score falls below the threshold, graft at least two peers scoring above the median, which breaks a slow takeover by mediocre Sybils.
- **Prune backoff and peer exchange.** A pruned peer must wait (1 minute by default) before regrafting; a `PRUNE` can carry other peers so the pruned node can rebuild its mesh. Explicit peering lets operators pin trusted links outside the mesh.

$$
P(\text{a peer hears of a message via gossip}) = 1 - (1 - g)^{r}
$$

*In plain English and numbers:* with $g = 0.25$ and the message advertised over $r = 3$ heartbeats, $1 - 0.75^3 \approx 0.578$, the spec's own estimate. Gossip is a safety net, not the main path.

### v1.2: IDONTWANT and Why It Underdelivers

v1.2 (`/meshsub/1.2.0`) adds one control message: after receiving a message, a node sends `IDONTWANT [id]` to its mesh peers, which then skip sending it. It pays off for messages above about 1 KB, and implementations cap how many IDs they track per peer ([py-libp2p docs](https://py-libp2p.readthedocs.io/en/stable/gossipsub-1.2.html)).

The catch is timing. The notice helps only if it reaches a peer *before* that peer starts sending. For a large message, by the time you have it all, your other mesh peers have often queued their copies, and transports make queued sends hard to cancel ([Vac, staggering paper](https://arxiv.org/html/2504.10365v1)).

What it achieved:

| Study | Setup | Result |
|---|---|---|
| Logos/Vac, Oct 2024 | Shadow, 2,000 nim-libp2p nodes, 1 KB to 1 MB | Bandwidth down up to 21% (12-20% at 1 MB); latency about unchanged ([post](https://research.logos.co/rlog/gsub-idontwant-perf-eval)) |
| ProbeLab, Jun 2025 | Mainnet listener in Sydney, block and blob topics | Mean duplicates 3 → 2; tail 34-40 → 6-8; messages with no duplicate 2% → 9%; ~95% of nodes on 1.2 ([post](https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652)) |

ProbeLab's breakdown explains the gap: about 70% of remaining duplicates came from peers that had *already been sent* an `IDONTWANT`, and about 29% came back as answers to the node's own `IWANT`s; about 60% of `IWANT`s went out roughly 4 ms before the block arrived by push anyway. Their recommendations: rate-limit redundant `IWANT`s, delay the first one, and cancel `IWANT` replies when an `IDONTWANT` arrives.

### Large Messages: Staggering, Fragments and IMRECEIVING

Vac's researchers attacked the in-flight problem directly, all in the Shadow simulator ([[Network Simulation for Protocol Design]]) with nim-libp2p:

- **Staggering:** send to mesh peers one at a time or in small groups, so `IDONTWANT`s have time to land. With `IDONTWANT`, bandwidth fell up to 60% (sequential) or 38% (three parallel sends), but staggering alone can add latency ([arXiv 2504.10365](https://arxiv.org/html/2504.10365v1)).
- **Fragmentation:** split a message into pieces and relay each as soon as it arrives, pipelining hops; four fragments cut 1 MB latency up to about 55%, and all three techniques together over 64% ([same paper](https://arxiv.org/html/2504.10365v1)).
- **PREAMBLE / IMRECEIVING:** announce a large message's ID and length *before* its body; receivers tell their other mesh peers "I'm receiving it", cancelling duplicates a whole transfer time earlier than `IDONTWANT`. Their "v1.4" variant cut bandwidth up to 61% above 1 MB, latency up to 23%, and held duplicates to about two per peer above 400 KB ([arXiv 2505.17337](https://arxiv.org/abs/2505.17337)).

### Announce Then Pull: v2.0 and PPPT

If most pushes late in a broadcast are duplicates, push less and announce more, which is Plumtree's idea applied per message.

- **Gossipsub v2.0 (proposal, Mar 2025).** Push the body to $D - D_{announce}$ mesh peers and send `IANNOUNCE` (ID only) to the other $D_{announce}$, who reply `INEED`; if the body does not come within a timeout (1 s in their runs), ask someone else and down-score the silent peer. In Shadow with 1,000 nodes and $D = 8$, a 4-second deadline fit 16 messages of 128 KB with pure push and 32 with $D_{announce} = 7$ or 8, hence the post's title claim of doubling the blob count; duplicates for one message fell from 4.5 to 0.6 ($D_{announce} = 7$). Single messages saw no latency gain, and for 1 KB messages pure push reached the network in about a quarter of the time ([ethresear.ch](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893)). Reviewers asked for per-topic settings and adversarial tests, and questioned whether mainnet links are actually saturated.
- **PPPT (Apr 2025).** A node that first received a message at hop $h$ pushes to $\max(0, d - h)$ peers and sends `IHAVE` to the rest: early hops push for speed, late hops pull to avoid duplicates. It removed almost all duplicates for a small latency increase in 1,000-node Shadow runs, but needs a hop counter that gossipsub messages do not carry, and a lying node can skew its own subtree ([ethresear.ch](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118)).

*Worked example:* $d = 8$. The publisher ($h = 0$) pushes to 8; first-hop receivers ($h = 1$) push to 7; at $h = 4$ a node pushes to 4 and announces to the rest; from $h = 8$ on, nodes only announce. With about 4 hops needed for 1,000 nodes, the last, most duplicate-heavy hops are the ones that switch to pull.

### v1.3 Extensions and Partial Messages

v1.3 adds an **Extensions** control message: peers on `/meshsub/1.3.0` advertise which extensions they support, and peers on 1.1 or 1.2 never see the new fields. One documented extension is *topic observation* (`OBSERVE` / `UNOBSERVE`), which lets a node receive `IHAVE`s for a topic without subscribing ([py-libp2p docs](https://py-libp2p.readthedocs.io/en/latest/gossipsub-1.3.html)).

The extension Ethereum cares about is **partial messages**, drafted in libp2p specs PR #685 in September 2025 and implemented by Vac alongside v1.3's extension support ([Vac roadmap](https://roadmap.vac.dev/p2p/ift/2026q1-nimlibp2p-gossipsub-extensions)). A message is named by an application-chosen **group ID** rather than its hash, and is made of parts; peers exchange bitmaps of parts they have and want, so they can ask for and send only the missing parts, often in one round trip ([MarcoPolo, Sep 2025](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)).

Ethereum's use: a PeerDAS data column is all or nothing as a normal gossipsub message, even when a node already holds most of its blobs from the mempool. With partial columns ([Fulu spec](https://ethereum.github.io/consensus-specs/fulu/partial-columns/p2p-interface/)):

- The group ID is a version byte plus the block root (Gloas adds the slot and takes commitments from the builder's bid instead of a header) ([Gloas spec](https://ethereum.github.io/consensus-specs/gloas/partial-columns/p2p-interface/)).
- Each cell gets two bits in the parts metadata: `00` don't have, don't want; `01` want; `1X` have and will provide.
- Cells are validated with batch KZG checks once a matching header (or bid) is known; clients should push eagerly only when fairly sure the peer lacks the cells, such as private blobs, and not by default when proposing.
- Partial support rides the same mesh, requested via a `partial` flag on subscribe; once a node can rebuild a full column it forwards the full message to peers that don't do partials. Scoring rewards first delivery of useful cells, rate-limited so peers can't farm points one cell at a time.

```mermaid
sequenceDiagram
    participant X as Node X (has cells 0,2,3 from mempool)
    participant Y as Node Y (has all 6 cells)
    X->>Y: parts metadata: have {0,2,3}, want {1,4,5}
    Y->>X: partial column: cells 1,4,5 + proofs
    Note over X: batch-verify against commitments
    X->>X: column complete, forward full sidecar to non-partial peers
```

*Worked example:* a column over 6 blobs, 3 of which X already has. A full-column push sends 6 cells; partial exchange sends 3, half. When nodes already hold most blobs, as is typical for public mempool blobs, the saving grows: the devnet test cut `DataColumnSidecar` bytes about 10x, partly because Prysm's implementation never eagerly pushed ([MarcoPolo](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)).

### Beyond the Mesh: Coded Gossip and Waggle

Two directions question the mesh itself:

- **Coded propagation.** If relays forward fresh random linear combinations, almost every piece a node receives is useful, and duplicates vanish by construction; the cost is verifying pieces nobody signed. Optimum's mump2p sidecar does this for Ethereum blocks with gossipsub as fallback; details and contested numbers are in [[Network Coding for Data Availability]], and fixed-code chunked propagation in the planned [[Erasure-Coded Block Propagation]] and [[Erasure-Coded Consensus]].
- **Waggle (proposal, 2026).** A gossip library "designed specifically for Ethereum with first-class support for partial messages", presented on the August 12, 2026 P2P call ([Ethereum Magicians](https://ethereum-magicians.org/t/p2p-networking-6-august-12-2026/29404)). Its notes propose forwarding to random peers instead of a fixed mesh, moving peer scoring and message identity into the application (16 aggregators may send only 2 or 3 distinct aggregates that hash-based IDs count as 16), easy chunking of large messages, and dropping backward compatibility; no benchmarks yet ([design notes](https://hackmd.io/@sukunrt/rkaAZAeUfx)).

### The Variants Side by Side

| Variant | Duplicate control | Latency cost | Needs | Status (Dec 2026) |
|---|---|---|---|---|
| v1.0 mesh + gossip | None beyond seen cache | Lowest per hop | Nothing | Base layer |
| v1.1 scoring | None (adds flood publish) | None | Score tuning per network | Deployed widely |
| v1.2 `IDONTWANT` | After full receipt | None | Timely cancellation | Ethereum mainnet |
| Staggering / fragments | Gives notices time | Can add or cut latency | Implementation only | Research (Vac) |
| `IMRECEIVING` ("v1.4") | Before receipt finishes | Cuts latency | New control message | Proposal |
| v2.0 announce-pull | Per-peer pull | +1 round trip on pulled links | Timeouts, scoring | Proposal |
| PPPT | Pull on late hops | Small | Hop count in messages | Research |
| Partial messages extension | Send only missing parts | Can cut | App-defined parts, group IDs | Specified; Glamsterdam devnets |
| RLNC coded gossip | Every piece useful | Fewer hops | Homomorphic verification | Opt-in sidecar |

## ***Where It Is Now***

---

*As of December 2026: gossipsub v1.2 is what Ethereum mainnet runs, partial messages are specified and being merged into consensus clients for Glamsterdam-era devnets, the announce-and-pull and IMRECEIVING ideas remain proposals, and new work questions both the fixed mesh and the scoring model.*

- **Ethereum.** About 95% of discovered nodes advertised `/meshsub/1.2.0` by May 2025 ([ProbeLab](https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652)). Partial columns: every execution client merged its side and Prysm runs it behind `--partial-data-columns` in test configs ([ethpandaops tracker](https://notes.ethereum.org/@ethpandaops/blob-scaling-2026)); on the August 12, 2026 call Lighthouse was in final review for partial messages in Gloas and Prysm was close to merging Gloas partial columns for Glamsterdam devnet 7 ([Ethereum Magicians](https://ethereum-magicians.org/t/p2p-networking-6-august-12-2026/29404)). The extension needs no hard fork ([MarcoPolo](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)); Glamsterdam itself forks Hoodi on December 15, 2026, with January 26, 2027 as the tentative mainnet date ([Coinranking, Dec 8, 2026](https://coinranking.com/news/ethereum-targets-january-26-glamsterdam-mainnet-hoodi-test-december)). I found no source saying partial columns are on by default on mainnet yet.
- **Alternatives in production.** Optimum's RLNC sidecar went live on mainnet October 20, 2026 as an opt-in path beside gossipsub (see [[Network Coding for Data Availability]]).
- **Robustness.** An October 2026 study of four blockchain gossip designs found gossipsub the most bandwidth-efficient under mobile adversaries but fragile elsewhere: at very low message rates (0.01 msg/s) scoring prunes honest peers and coverage in small networks can drop to about 10%; with 33% of peers selectively dropping messages, coverage for 100 to 200 nodes sat around 65-66%, at the edge of a BFT quorum. Their reading: the score assumes a steady message rate and predictable latency ([Li, Albrecht, Armknecht, Karame, arXiv 2610.21526](https://arxiv.org/pdf/2610.21526)).
- **Chunked payloads and bundled votes, declined for Hegotá.** EIP-8411 (split the execution payload into gossip chunks, about three times faster in simulation) and EIP-8334 (bundle attestations, about half the bandwidth for home nodes in simulation) reached Considered for Inclusion on October 29, 2026 ([ACDC 190](https://etherworld.co/ethereum-protocol-update-acdc-190/)) and were declined on December 10 when the fork's scope was cut ([ACDC 193](https://etherworld.co/ethereum-protocol-update-acdc-193/)). [[Network Simulation for Protocol Design]] covers how far those simulated gains can be trusted.
- **Security bugs.** In July 2026 Ethereum Foundation agents found CVE-2026-34219, a remotely triggerable panic in libp2p's gossipsub (see [[LLM Agents for Bug Hunting in Distributed Systems]]).
- **Beyond Ethereum.** Filecoin runs gossipsub ([Vyzovitis et al.](https://arxiv.org/abs/2007.02754)); the OP Stack uses gossipsub v1.1 to spread L2 blocks ahead of L1, though its per-topic scoring section is still a TODO ([OP Stack spec](https://specs.optimism.io/protocol/rollup-node-p2p.html)).

## ***Trade-offs & Open Problems***

---

*Every gossipsub variant trades duplicates for round trips, and every defence trades robustness for tuning. The open questions are how to cut duplicates without a hop of extra latency, and how to score peers in a way that holds when traffic is bursty or adversarial.*

| Choice | Gain | Cost |
|---|---|---|
| Larger $D$ | Fewer hops, more paths around attackers | About $D-1$ copies per node ([PPPT](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118)) |
| Flood publishing | Own messages escape an eclipsed mesh | Publisher sends to every peer |
| Peer scoring | Sybils and junk pushed out | Parameters per topic; can prune honest peers at low rates ([arXiv 2610.21526](https://arxiv.org/pdf/2610.21526)) |
| `IHAVE` gossip | Recovery for missed messages | 30-42% of bandwidth in the 2024 trace ([ProbeLab](https://ethresear.ch/t/ethereum-node-message-propagation-bandwidth-consumption/19952)) |
| Announce/pull | Few duplicates | Extra round trip; slower for small messages ([v2.0 thread](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893)) |
| Partial messages | Send only missing cells | App must define parts and validate partial data; more state per group |
| Coded gossip | No useless pieces | Verifying recoded pieces; not post-quantum today ([[Network Coding for Data Availability]]) |

Open problems:

- **In-flight duplicates.** Cancelling a send that already started remains the main leak; `IMRECEIVING` and staggering attack it from two sides, neither standardized ([arXiv 2505.17337](https://arxiv.org/abs/2505.17337)).
- **Is bandwidth even the bottleneck?** In the v2.0 thread AgeManning reported little saturation on real 50 Mbps nodes, while fradamt argued PeerDAS asymmetry could saturate even high-bandwidth nodes ([ethresear.ch](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893)).
- **Scoring under adversaries.** Selective droppers can stay just under penalties; low-rate topics starve the score ([arXiv 2610.21526](https://arxiv.org/pdf/2610.21526)).
- **Hop counts and privacy.** PPPT needs a hop count, which also leaks how close a node is to the publisher ([PPPT](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118)).
- **Mesh or no mesh.** Waggle's random forwarding and coded gossip both drop the fixed mesh that v1.1's defences are built around; how scoring and eclipse resistance carry over is unanswered ([Waggle notes](https://hackmd.io/@sukunrt/rkaAZAeUfx)).
- **Message identity.** Hash-of-content IDs miss semantic duplicates (aggregates), while application IDs move validation burden up a layer ([Waggle notes](https://hackmd.io/@sukunrt/rkaAZAeUfx)). [[Recursive Proof Aggregation]] shows why overlapping aggregate proofs are a growing case of this.

## ***Resources***

---

*Start with the v1.0 and v1.1 specs, then ProbeLab's two 2024 measurement posts for why bandwidth matters, then the partial messages post for where Ethereum is going.*

**Specs and core papers**
- [Gossipsub v1.0 spec](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.0.md) and [v1.1 spec](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/gossipsub-v1.1.md): libp2p.
- [py-libp2p notes on v1.2](https://py-libp2p.readthedocs.io/en/stable/gossipsub-1.2.html) and [v1.3](https://py-libp2p.readthedocs.io/en/latest/gossipsub-1.3.html).
- [GossipSub: Attack-Resilient Message Propagation in the Filecoin and ETH2.0 Networks](https://arxiv.org/abs/2007.02754): Vyzovitis, Napora, McCormick, Dias, Psaras, 2020.
- [Epidemic Broadcast Trees (Plumtree)](https://asc.di.fct.unl.pt/~jleitao/pdf/srds07-leitao.pdf): Leitão, Pereira, Rodrigues, 2007.

**Measurements**
- [Ethereum Node Message Propagation Bandwidth Consumption](https://ethresear.ch/t/ethereum-node-message-propagation-bandwidth-consumption/19952) and [Gossipsub Message Propagation Latency](https://ethresear.ch/t/gossipsub-message-propagation-latency/19982): ProbeLab, Jul 2024.
- [Impact of IDONTWANT in the Number of Duplicates](https://ethresear.ch/t/impact-of-idontwant-in-the-number-of-duplicates/22652): ProbeLab, Jun 2025.
- [IDONTWANT performance evaluation](https://research.logos.co/rlog/gsub-idontwant-perf-eval): Farooq, Oct 2024.
- [On the Robustness of Gossip Protocols in Modern Blockchains](https://arxiv.org/pdf/2610.21526): Li, Albrecht, Armknecht, Karame, Oct 2026.

**Successors**
- [Staggering and Fragmentation for Large Messages](https://arxiv.org/html/2504.10365v1) and [PREAMBLE and IMRECEIVING](https://arxiv.org/abs/2505.17337): Vac/IFT, 2025.
- [Doubling the Blob Count with Gossipsub v2.0](https://ethresear.ch/t/doubling-the-blob-count-with-gossipsub-v2-0/21893): Pop, Nishant, Chirag, Mar 2025.
- [PPPT](https://ethresear.ch/t/pppt-fighting-the-gossipsub-overhead-with-push-pull-phase-transition/22118): Kiraly, Apr 2025.
- [Partial Messages Extension and Cell Level Dissemination](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017): MarcoPolo, Sep 2025; consensus specs for [Fulu](https://ethereum.github.io/consensus-specs/fulu/partial-columns/p2p-interface/) and [Gloas](https://ethereum.github.io/consensus-specs/gloas/partial-columns/p2p-interface/).
- [Waggle design notes](https://hackmd.io/@sukunrt/rkaAZAeUfx) and [P2P networking call #6](https://ethereum-magicians.org/t/p2p-networking-6-august-12-2026/29404), Aug 2026.

## ***Related Notes***

---

*Membership and epidemic basics are one note back; coded alternatives and the data they carry are in the data availability notes.*

- [[Gossip and Membership]]: epidemic spreading and failure detection, the crash-fault foundations.
- [[Peer Discovery and Kademlia DHTs]]: how nodes find the peers a mesh is built from, and eclipse attacks on that step.
- [[Reliable Broadcast]]: deterministic broadcast guarantees that gossip gives up.
- [[Network Coding for Data Availability]]: RLNC propagation and the mump2p sidecar that runs beside gossipsub.
- [[Data Availability Sampling]]: PeerDAS columns and cells, the traffic partial messages were built for.
- [[Erasure Code Commitments]]: why a cell can be checked on its own.
- [[Erasure Coding]] and [[Erasure-Coded Consensus]]: chunked, coded dissemination under consensus.
- [[Set Reconciliation]]: another way to send only what the peer lacks.
- [[Proof-of-Stake Consensus]] and [[Byzantine Fault Tolerance]]: the protocols whose votes and blocks ride on gossipsub.
- [[Recursive Proof Aggregation]]: aggregate proofs merged up a tree across subnets, and what that costs in gossip bandwidth.
- [[Secret Leader Election]]: attestation traffic on the P2P layer lets observers map validators to IPs, which is what makes a public proposer schedule a DoS target.
- [[Validator Network Anonymity]]: how attestation subnets reveal a message's origin, and anonymous-publishing add-ons (Tor-push, Dandelion++, SPREAD).
- [[LLM Agents for Bug Hunting in Distributed Systems]]: the 2026 gossipsub CVE.
- [[Tail Latency and Hedging]]: the same latency-versus-redundant-work trade in request serving.
- Planned: [[Erasure-Coded Block Propagation]].
- [[Network Simulation for Protocol Design]]: the simulators behind most numbers in this note, what they leave out, and how they compare with real networks.
- [[Consensus-Layer Performance Characterization]]: how block, blob and attestation gossip timing is measured on mainnet (Xatu, Hermes) and what the 2026 dispersion numbers show.
